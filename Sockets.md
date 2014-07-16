## Description

The authoring tool has an open sockets connection that enables both the backend server and the browser to transfer data without the need to make another http request. For more information on socket.io please visit 
[socket.io](http://www.socket.io)

## API

### On the server

To use sockets on the server require Origin and use like below:

```
Origin.on('socketsConnectionStarted', function(socket) {
    // Listen to the client
    socket.on('clientToServerEvent', function(data) {
        logger.log('info', data.update);
        // Should log out 'info - true'
    });
    // Trigger an event to the client
    socket.emit('myServerEvent');
});
```

### On the client

To use sockets on the client require Origin and use like below:

```
// Listen to the server
Origin.socket.on('myServerEvent', function() {
    console.log('Will be received when the server triggers myServerEvent');
});
// Trigger an event to the server
Origin.socket.emit('clientToServerEvent', {update:true});
```