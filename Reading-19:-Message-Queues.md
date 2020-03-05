#### Message Queues
* Runs independently
* Tasked with routing events and messaging between clients
* Any connected client can publish a message into the server and can subscribe to receive messages by type.
* The queue server responsibility is to receive published messages and distribute them out to all connected and subscribed clients.

#### What is a message?
* A package of information, categorized by queue and event
  - queue: which bucket does this message belong
  - event: what event has happened (delete, add, update, etc)
  - payload: data associated with the event (record id, error text, etc)

#### Real Time vs Queued Messaging
* Real Time: must be connected to the server to receive messages being broadcast
* Queued: keep track of the delivery status of every event/message. Any message not receive by user will go to a queue until it can be delivered.


  

