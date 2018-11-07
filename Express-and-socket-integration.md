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


Ok, now what's left? Well, we still have to think about what a 'room' is. Furthermore, we have to think about what a room has to do with the front end of our game. At the basic level, a 'room' is merely a collection of specific user connections. However, it is also a localized space in which many events happen. As stated earlier, we will have to emit events inside of our particular game room. 

How do we establish which connections get to a specific room? That is where the link code comes in. The link code is randomly generated and displayed when the create game button is pressed. When we press the create game button, we will also want to initialize the creation of the room people will join. Therefore, when the /gameboard component is loaded, we want to create a server-side express route that will trigger the first connection to our socket. This will designate that connection as the host, and then open the room through socket. When other players join, using some simple if statement, we will designate them as a player.

This is an example of how a room is created:

`app.post('/create', CreateSession.createSession, function(req, res, next) {`
		`res.json({ session: req.body.session });`
	`});`

When the user controlling the gameboard clicks the "Create Game" button, the /create post is triggered. This triggers the above express code to use the CreateSession function to generate a session. The session code is shown above as the req.body.session object. It is useful to study the create session file listed below.

https://github.com/potentPotables/potentPotables/blob/dev/server/controllers/createsession.js

The way the session is stored in the database can be observed here. This session code is referred by all session handling "controllers"

https://github.com/potentPotables/potentPotables/blob/dev/server/models/session.js

Essentially a session is a database object that consists of two fields, the session code and a boolean value which designates if a hosts exists or not.

The following action code describes how redux is used upon clicking the "create game" button, which is triggered from the component:

    export function createSession() {
  
      return function(dispatch){
    
        axios.post('/create')
      
        .then( response => {
        
            dispatch({type: CREATE_SESSION, payload: response.data.session.code});
       
            browserHistory.push('/linklanding');
         })

      }

    }

A difference here is that we are not using Axios. Axios is being used here to control some of the front-end routing. The CREATE_SESSION action is dispatched to the reducer, the payload going to the reducer is the session code. This is how the session code is created inside of the store.

The following link describes how a session code is generated on the database:

https://github.com/potentPotables/potentPotables/blob/dev/server/controllers/createsession.js

Once the game code and session are generated, the component to display the link code is pushed to the game board. When the link code component is loaded, the session ID of that particular room is pulled from the redux store and displayed on the game board.

This is essentially how the front-end and back-end of the game tie in to each other. Express routes are triggered by the manipulation of front-end components, although the data on the server is deliberately separate from the store. The database stores the link code which users will use to join the specific room, and it is the same information stored in the redux store. However, the two are used for very separate things. The link code in the database is for sessions, for verifying a session or creating a session. The link code found in the redux store is specifically being used for display purposes, so that users will see the link code displayed on the join game component.

If you have been paying close attention to the source code mentioned in this page, you will notice that redux is not mentioned at all from a server side perspective.

I will use another example to drive point home. This line of code demonstrates how express can be used to verify a link code a user has entered, and also sends that user to the correct session:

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

Hosts are generated, or req.body.user is set, from the following action:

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


This is the front-end code which checks for a host.

From these examples it looks like socket isn't being used at all. The routing and joining of rooms is realistically done by express and react, which is somewhat true. But remember that **each connection to the express server is being passed into socket as a parameter**. Remembering and understanding this concept will help out significantly when developing socket events, which are heavily used elsewhere in the source.