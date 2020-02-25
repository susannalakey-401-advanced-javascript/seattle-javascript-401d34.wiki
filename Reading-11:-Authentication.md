### User Modeling
* Some information can be stored in a password protected database or behind a firewall:
  - emails, user names, addresses
* Some information should be encrypted using a hashing algorithm
  - passwords
* User models that have sensitive data should **never** be sent to client applications

### Hash Algorithms
* Takes a piece of data and produces a hash that is difficult to reverse

### Cypher Algorithms
* Takes a piece of data and a key and produces encrypted data.  
* The encrypted data can be reversed into the original data by decrypting it with the same key

### Basic Authorization
* Common method for sending a username and password over an HTTP request
* They are joined with a ':' then base64 encoded and placed after the string 'Basic'
* Resulting string is set to the value of an Authorization header.
* In the browser you can use ```.atob``` and ```.btoa``` to convert to and from Base64 encoding
* In node we can use a node module to do this looking something like this:
```javascript
let base64 = require('base-64');

let string = 'someusername:P@55w0rD!';
let encoded = base64.encode(string); // c29tZXVzZXJuYW1lOlBANTV3MHJEIQ==
let decoded = base64.decode(encoded); // someusername:P@55w0rD!
```