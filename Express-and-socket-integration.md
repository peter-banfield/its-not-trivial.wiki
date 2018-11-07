# Basics

Express creates a server, and that server is passed as a parameter to socket. This is what allows users to connect to the socket, which is shared between users. Anything that happens to one user is rendered to all users connected to the socket in this way. 

# Using express

## Initial setup of express

1.) We must tell create an app variable.

`var app = express();`

2.) We must also create a server

`var server = app.listen(*any port number*, function){
    //server functions
}`

3.) Finally, we must direct express to load our page on the server.

We do this using `app.use(express.static('public'))`

## Initial setup of socket.io

1.) We must import socket.io as a var, using require

`var socket = require('socket.io');`

2.) Create a variable called io which will be our socket

`var io = socket(server)`

**Here we are passing our express server as a parameter to the socket function**

3.) Prepare the newly created variable to trigger an action.

`io.on('connection', function(socket)){
    //actions
}`

This line of code tells our sockets that on event 'connection' perform a pre-defined action.

## Socket is now ready to use.

In order to make use of the newly created socket, which is handling connections,
the socket must be loaded into the html. This can be done several ways.

In the documentation the specified way is to use `<script src="/socket.io/socket.io.js"></script>`
in the index.html body.

# All of the sockets

Now that we have created and effectively "activated" our socket by including it in the index.html file,
we can use the io.on and io.emit functions to change the state of the game for **all users**. 

This raises a question that was brought up previously. How do we control a specific game instance if **all users** connected to the socket will be effected by socket events? The solution is actually fairly simple and it is what you would expect. Each game instance is unique, as we have specified, and we can use the following code to specify which game room gets what event:

` // sending to all clients in 'game' room, including sender`
    `io.in('game').emit('big-announcement', 'the game will start soon');`

So, that is how events are handled. That's cool and all, but how to we route sockets to a room? That is fairly straight forward as well. We will use the following code to push a connection to a specific room.

`io.on('connection', function(socket){`

`socket.join('some room');`

`});`

## createSession Example from PotentPotables

How do we establish which connections get to a specific room? That is where the link code comes in. In PotentPotables the link code is generated through a rather complicated and tedious series of events.

The website is loaded, and the first component that users will see in PotentPotables is the "landing" component, referenced here:

https://github.com/potentPotables/potentPotables/blob/dev/src/components/landing.js

On this component there is a button which says "Create Game". When that button is pushed it triggers the createSession action, shown here (from the component):

    <a className="create a" onClick={this.props.createSession}>Create a Game</a>

The action that is triggered is shown in the following code segment:

    export function createSession() {
      return function(dispatch){
        axios.post('/create')
        .then( response => {
            dispatch({type: CREATE_SESSION, payload: response.data.session.code});
            browserHistory.push('/linklanding');
         })
      }
    }

Inside of the PotentPotables routes.js there is no "/create" route. What is happening here is that when the component triggers this createSession action, Axios is used to create a POST for the /create page. This POST triggers an express event to do all of the server side session creation.

    app.post('/create', CreateSession.createSession, function(req, res, next) {
	res.json({ session: req.body.session });
    });

This is the express route that is triggered by the Axios POST. app is the express variable, and /create is the post that triggers the event. When the event is triggered, the CreateSession.createSession function is called, which tells the database to create a session. The session creation and database schema can be viewed in the following files:

https://github.com/potentPotables/potentPotables/blob/dev/server/controllers/createsession.js
https://github.com/potentPotables/potentPotables/blob/dev/server/models/session.js

Essentially a session is a database object that consists of two fields, the session code and a boolean value which designates if a hosts exists or not. By default, the host is set to false. The link code and default host value is stored in the database, the database cursor is moved to the next position, to store the next session code in the database.

After all of the database operations are performed by the createSession function, the session value is returned to express in JSON format:

	`res.json({ session: req.body.session });`

This is a standard HTML response, and the response is sent to.... Axios. Remember the action code segment above? When Axios created that post, it also had the following line to get the response: .then( response => {
The response Axios was waiting for is the req.body.session. I will show the action code again so you don't have to scroll up.

    export function createSession() {
      return function(dispatch){
        axios.post('/create')
        .then( response => {
            dispatch({type: CREATE_SESSION, payload: response.data.session.code});
            browserHistory.push('/linklanding');
         })
      }
    }

Once Axios receives the response, it triggers the CREATE_SESSION action, which is pushed to a reducer. The reducer then stores the session code in the redux store.

This can be seen here:

https://github.com/potentPotables/potentPotables/blob/dev/src/reducers/sessionID_reducer.js

This is essentially how the front-end and back-end of the game tie in to each other. Express routes are triggered by the manipulation of front-end components, although the data on the server is deliberately separate from the store. The database stores the link code which users will use to join the specific room, and it is the same information stored in the redux store. However, the two are used for very separate things. The link code in the database is for sessions, for verifying a session or creating a session. The link code found in the redux store is specifically being used for display purposes, so that users will see the link code displayed on the join game component.

If you have been paying close attention to the source code mentioned in this page, you will notice that redux is not mentioned at all from a server side perspective. The data created server-side is passed to the front end explicitly through Axios.

This concept is called CORS, and is very important in web development. This prevents malicious users from executing cross-site attacks, and keeping data separate is generally good practice. We wouldn't want game users to be able to access. You can read more about it at the following page: https://en.wikipedia.org/wiki/Cross-origin_resource_sharing

Obviously the method is very convoluted, and tedious. With effort, however, it shouldn't be difficult to implement a similar mechanism.

## joinRoom Example from PotentPotables

I will use another example to drive point home. This is a very holistic example and will easily demonstrate how the entire system works together. I decided to name this example after the joinRoom function because this is where we will begin to see the majority of the socket.io integration... and most of the mess.

**This example is very involved and will be very complex. The PotentPotables code for how they handle room creation is extremely messy and difficult.**

As we saw in the previous example, the createSession action will push the browser to the /linklanding route automatically once all of the session creation has been handled. This is if the user, at the landing page, pressed the "Create a Game" button.

On the default landing page, there was also a "Join Game" button. When the Join Game button is pressed, players are routed to the "link_verification" component. The "gameboard", if we are referring to our project, created the link, and will be routed to the "link_landing" component.

The link_verification must be discussed first because it will designate which user is the host, and which users are players. In order to join a room, there has to be one and only one host, so it makes sense to dissect first. The link_verification component can be seen here:

https://github.com/potentPotables/potentPotables/blob/dev/src/components/linkcode/link_verification.js

The two actions exported from this component are linkCodeVerification and setUserType.

Set user type is fairly straight forward. The following code is self-explanatory:

    checkBox(e){
        e.target.checked === true ? this.props.setUserType('host') : this.props.setUserType('player');
      }

If the "Join as Host" checkbox is marked, the user will be set as a host, and if it is not, the user will be designated as a player. Here is the action for reference:

 export function setUserType(value) {
      return {
        type: SET_USER_TYPE,
        payload: value
      }
    }

This gets passed to a reducer which stores the user type in Redux.

The next action is triggered when the user has filled in the "link code" form, and also clicked the "submit" button. You can see that from the handleFormSubmit function that the "linkCodeVerification" action will be triggered once the button is pressed.

So, to recap up to this point... The user type for the player has been set by the checkbox, and the user type is saved in the store for that user. As stated previously, the game splits off at the landing page when you pick either "create game" or "join game". Currently we are going down the join game path.

Now we will look at the linkCodeVerification action.

    export function linkCodeVerification({linkcode}) {
      return function(dispatch, getState){
        const currentState= getState();
        axios.post('/linkcode', {linkcode, user: currentState.user.userType})
          .then(response => {
            if(response.data.host){
              currentState.user.userType = 'player';
            }
            if(currentState.user.userType !== 'host') {
              browserHistory.push('/userconfig');
            } else {
              hostJoins(response.data.room);
              browserHistory.push('/hostgameplay');
            }
            joinRoom(response.data.room);
            dispatch({type: LINK_CODE_AUTH, payload: response.data.room});
          })
          .catch(response => {
            dispatch({type: LINK_CODE_ERROR, payload: response});
          })
      }
    }

As we can see there is quite a lot going on here, and there is enough going on behind this code to make you cry blood. Unfortunate. I will do my best to explain all of the inner workings.

Immediately upon the action being triggered, Axios creates a POST statement which triggers an express route. This pattern is used throughout the majority of the actions, relating to the CORS concept discussed earlier.

There are two major differences in this example from the previous one. The first difference is that there are two parameters in the return function line, dispatch and getState. getState is used so that we may use the store and pull information from it. The second difference is that Axios is now taking in two arguments. The linkcode and user type. If you go back to the component you will see that the linkcode object is being generated from the component, and is not in the store. We are using the store to retrieve the currentState.user.userType, which is our first example of how Redux will keep everyone's data separate automagically.

Going sort of off topic... If you hadn't been thinking about it already, the website is loaded per browser, and the store is contained locally on each browser connected to the website. This is why we haven't had to hard code each browser to have a different unique identifier. That is pretty nifty.

Anyway, once Axios creates the POST, the express code shown below is triggered:

	app.post('/linkcode', VerifyCode.verifyCode, function(req, res, next) {
		res.json({ room: req.body.room , host: req.body.host});
	});

This calls the verifyCode controller, which is an exported function related to the database. The code can be found here:

https://github.com/potentPotables/potentPotables/blob/dev/server/controllers/verifycode.js

The important parts of this code is that is queries the database using the "findOne" function, and uses the link code that was sent with the POST information to look up a matching field. If a field with the matching code is not found, then database triggers an error stating the code cannot be found. This error code is sent back to action as a response, and the action catches the error using .catch.

Along with the linkcode, we also sent the currentState.user.userType in the POST. The database controller will use this value to set the boolean hostExists value to true. Otherwise, the host exists, and it will return the room code and host to Axios:
                 
                if(user === 'host') {
			if(!existingSession.hostExists){
				existingSession.hostExists = true;
				existingSession.save();
			} else {
				req.body.room = existingSession.code;
				req.body.host = existingSession.hostExists;
				next();
			}
		}

I am going to go ahead and re-paste the linkCodeVerifcation action so we can check out what happens after Axios receives a response from express.

    export function linkCodeVerification({linkcode}) {
      return function(dispatch, getState){
        const currentState= getState();
        axios.post('/linkcode', {linkcode, user: currentState.user.userType})
          .then(response => {
            if(response.data.host){
              currentState.user.userType = 'player';
            }
            if(currentState.user.userType !== 'host') {
              browserHistory.push('/userconfig');
            } else {
              hostJoins(response.data.room);
              browserHistory.push('/hostgameplay');
            }
            joinRoom(response.data.room);
            dispatch({type: LINK_CODE_AUTH, payload: response.data.room});
          })
          .catch(response => {
            dispatch({type: LINK_CODE_ERROR, payload: response});
          })
      }
    }

In the above if statements, response.data.host is a boolean value, as it exists in the database. If the response.data.host = true, then that means that a host already exists, and we need to set the current user to a "player".

That if statement gets triggered, sets the userType to 'player', and then the next if statement is also triggered, which pushes the user to set up their profile.

It is important to note that the session code has been translated into a room. The session code that was stored in the database has changed names to room, and room is what is sent back to Axios.

So now we get into the **really** hairy part of this code base. But we also get to finally see how sockets are used... Huzzah... If you look very closely you can see the joinRoom function being called, and the joinRoom function is being imported from sockets_client.js

Here is the exported function from sockets_client.js:

    export function joinRoom(room){
      socket.emit('joinRoom', {room: room});
    }

So, what is happening here? They are using a socket emit to trigger a socket function. The joinRoom function is traced to sockets_server.js, which is in the server folder.

Here is the... basic... function:

socket.on('joinRoom', function(data){

This socket.on function is going to perform a bunch of actions when the joinRoom emit is triggered. The parameter being passed is the room code, or sessionID from the database. I don't really know where to start with this thing, so I'll let you have a gander at it. If you can decipher what is going on there is definitely a big cash reward involved, and probably some kind of job at the NSA.

https://github.com/potentPotables/potentPotables/blob/dev/server/sockets_server.js