#### Event Driven Programming
* A pattern we can choose to confine our programming within to avoid issues of complexity and collision.

* Event driven programming uses the following concepts:
  - an event handler which is a callback function that is called when an event is triggered
  - A main loop hat listens for event triggers and calls the associated event handler for that event

#### EventEmitter
* EE is a module provided by Node that allows us to incorporate event-driven-programming into our project.
* Accessed through the events module:
```javascript
const EventEmitter = require('events').EventEmitter;
const myEventEmitter = new EventEmitter;

```

To use EE, first write a function that acts as the event listener:
```javascript
function userJoined(username){
  alertAllUsers('User ' + username + ' has joined the chat.');
}

```

Then we want to use the on method to set the listener:
```javascript
chatRoomEvents.on('userJoined', userJoined);

```

Next, we make sure that our event is triggered using the emit method.

```javascript
function login(username){
  chatRoomEvents.emit('userJoined', username);
}

```
#### Removing event listeners
* This can be done by using remove-Listener or removeAllListeners methods




Source: https://alligator.io/nodejs/event-driven-programming/