# Basics

Express creates a server, socket and that server is passed as a parameter to socket. This is what allows users to connect to the socket, which is shared between users. Anything that happens to one user is rendered to all users connected to the socket in this way. 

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

## Handling events with socket

Now that we have created and effectively "activated" our socket by including it in the index.html file,
we can use the io.on function to activate based on a given action. When a client connects to the socket, an action will be triggered on the server because of the io.on.

Specifically, for this project, when a game room is created, we need to handle many events.

The logical flow of a connection to our express server will be

`server starts -> socket is open to handle all connections -> index.html is loaded -> gameboard is visited -> socket ‘on’ connection is loaded -> create game is pressed -> link code is generated -> link code is stored in database 