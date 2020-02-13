### In-memory database pros and cons:
- Pros
    - No need for mocks.  An in-memory database is used instead.
    - Faster development because there is no need to create mocks.
    - Tests are more reliable
    - Tests are easier to build
- Cons 
    - In-memory database will probably need seeding
    - Uses more memory
    - Tests take longer to run

### Getting Started
1. Install:
```
npm install --save mongoose
npm install --save-dev jest mongodb-memory-server
```
2. Write a mongoose schema
3. Configure jest in your package.json:
```
"scripts": {
    "test": "jest --runInBand ./test"
}
```
4. Write a module that will execute basic operations to handle the in-memory database

Example of connecting to the in-memory database:
```javascript
module.exports.connect = async () => {
    const uri = await mongod.getConnectionString();

    const mongooseOpts = {
        useNewUrlParser: true,
        autoReconnect: true,
        reconnectTries: Number.MAX_VALUE,
        reconnectInterval: 1000
    };

    await mongoose.connect(uri, mongooseOpts);
}
```

Example of dropping the database, closing the connection and stopping mongod:
```javascript
module.exports.closeDatabase = async () => {
    await mongoose.connection.dropDatabase();
    await mongoose.connection.close();
    await mongod.stop();
}
```
5. Write your tests
    1. Connect to the in-memory database before running your tests
    ```javascript
    beforeAll(async () => await dbHandler.connect());
    ```
    2. Clear all test data after every test
    ```javascript
    afterEach(async () => await dbHandler.clearDatabase());
    ```
    3. Remove and close the db server
    ```javascript
    afterAll(async () => await dbHandler.closeDatabase());
    ```
    4. Write your tests then run them.



Source: https://dev.to/paulasantamaria/testing-node-js-mongoose-with-an-in-memory-database-32np