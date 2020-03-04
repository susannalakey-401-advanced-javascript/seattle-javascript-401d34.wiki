#### Web Sockets
* A communication protocol that provides communication between the client and server over a TCP connection. 
* When a client triggers a request to the server, it does not close the connection when the response is received.

#### Socket.io
* A library the enables real-time communication between the client and web servers.
* Generally divided into two parts:
  - Client side: library that runs inside the browser
  - Server side: library for node.js

#### Connections
* with TCP, you connect directly to a server
* With socket.io, you connect a server over HTTP, the session is kept alive through the use of WebSocket Protocol.

#### Messaging
* Socket.io uses the same terminology as standard node events, with emit() and on()
* The entire app is in memory.  All parts of the app can emit and hear events.
* With socket.io, events are shared between disconnected participants.