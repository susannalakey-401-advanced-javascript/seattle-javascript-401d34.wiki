#### Express Router
* A mini express application that only has the routing components of express.

An example of how to use it:
```javascript
const router = express.Router();

router.get('/', function(req, res) {
    res.send('welcome to the home page!');

});

// apply the routes to the application
app.use('/', router);

```
* This allows us to create multiple express.Router()s and then apply them to the application.


#### Routes Middleware
* Allows for the ability to do something before a request is processed.
* This can be things like authentication, analytics, or anything else that we deem necessary to do before sending information to the user.

#### Route with Parameters
If we want to create a route with a users name like ```/hello/:name``` we will need to use params. You would achieve this by doing something like the following:
```javascript
router.get('/hello/:name', function(req, res) {
    res.send('hello ' + req.params.name + '!');
});

app.use('/', router);
```
If we visit http://localhost:8080/hello/holly the output will be 'hello holly!'

#### Route middleware for params
* Let's say we want to validate just the name in the example given above.  We would need to use middleware for params.  This would look something like this:
```javascript
router.param('name', function(req, res, next, name) {
    // do the work that you want to here
    console.log('doing name validations on ' + name);

    // once validation is done save the new item in the req
    req.name = name;
    // go to the next thing
    next(); 
});
```

Source: https://scotch.io/tutorials/learn-to-use-the-new-router-in-expressjs-4