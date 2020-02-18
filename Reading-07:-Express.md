### Express Routing
* it is event driven
```javascript
app.get('/thing', (req,res) => {})
```
    - In other words, when an event happens on the server at /thing, run the following function
* The Request Object
* Has 2 pieces:
  - Header: status, version, etc.
  - Body: business end of things
```javascript
(req,...)
```
* The Response Object
```javascript
(...,res)
```
    - Sends data back to the server

### Express Middleware
* Series of functions that the request goes through
* Each function has a request, response, and next as their parameters
* There are 2 types of Middleware
  1. Application Middleware
      - handles errors
      - brings in other routes
      - applies defaults
      - JSON parsing
      - runs on every single request
  2. Route Middleware
      - deals with specific things for a route (are you logged in, what's your IP, etc)
 

### What crud operations look like with REST and Express
* Create
```javascript
app.post('resource)

```
* Read
```javascript
app.get('/resource')
```
* Update
 ```javascript
app.put('/resource/:id')
```
* Delete
 ```javascript
app.delete('/resource/:id')
```

### Server Testing
* Avoid actually running the server for your tests
* Instead you can export it as a module in a library
* Then use supertest
  - It will hit your routes as if the server were running
* You can also wrap superagent in a module