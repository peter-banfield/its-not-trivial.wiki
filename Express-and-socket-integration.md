# Using express

## Initial setup of express

1.) We must tell create an app variable.

`var app = express();`

2.) We must also create a server

`var server = app.listen(*any port number*, function){
    //server functions
}`

3.) finally we must direct express to load our page on the server.

We do this using `app.use(express.static('public'))`

## Initial setup of socket.io

1.) We must import socket.io as a var, using require

`var socket = require('socket.io');

2.) Create a variable called io which will be our socket

`var io = socket(server)`

3.) Prepare the newly created variable to accept incoming connections.

`io.on('connection', function(socket)){
    //handle connections
}`

