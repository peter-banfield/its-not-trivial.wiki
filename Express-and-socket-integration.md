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

    `app.post('/create', CreateSession.createSession, function(req, res, next) {`
	`res.json({ session: req.body.session });`
    `});`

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

## Second example. Under construction.

I will use another example to drive point home. This is a very holistic example and will easily demonstrate how the entire system works together. 

`app.post('/linkcode', VerifyCode.verifyCode, function(req, res, next) {`	
        `res.json({ room: req.body.room , host: req.body.host});`
	`});`

In this example express receives a post from the /linkcode page
The res.json portion "requests", in the form of a json object, the room and host.
The VerifyCode.verifyCode object is triggered, which is shown here:

https://github.com/potentPotables/potentPotables/blob/dev/server/controllers/verifycode.js

The code which connects a user to a session is given here as well:
                 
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

The line (user == 'host'), host is a string found in object req.body.user. From this we can tell that this is one of the first lines of code triggered during session creation. However, the host has already been set.

    checkBox(e){
        e.target.checked === true ? this.props.setUserType('host') : this.props.setUserType('player');
      }

The above line of code is found in the following component:
https://github.com/potentPotables/potentPotables/blob/dev/src/components/linkcode/link_verification.js

The checkbox refers to either a boolean form that sets the user type based on if it is checked or not.
When that check box is triggered it updates the store with 

    export function setUserType(value) {
      return {
        type: SET_USER_TYPE,
        payload: value
      }
    }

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


    socket.on('host', function(data) {
        ioAccess.in(data.room).emit('host');
      });

from: https://github.com/potentPotables/potentPotables/blob/dev/server/sockets_server.js

The important line is seen with the if statement "if(currentState.user.userType != 'host'"
This is saying the host joins the game

From these examples it looks like socket isn't being used at all. The routing and joining of rooms is realistically done by express and react, which is somewhat true. But remember that **each connection to the express server is being passed into socket as a parameter**. Remembering and understanding this concept will help out significantly when developing socket events, which are heavily used elsewhere in the source.