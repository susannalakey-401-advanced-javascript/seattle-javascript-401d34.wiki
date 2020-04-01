* Thunking Data, using Redux action to connect to remote APIs via Thunk middleware

* This might normally look something like this:
```javascript
const get = (payload) => {
  return {
    type: 'GET',
    payload: payload
  }
}
```
#### Thunk
- A redux middleware that inspects every dispatched action and either lets it go through or it processes the function and then dispatches what it returns
- How this might look
```javascript
let api = 'https://api.mockable.io/api/v1/stuff';

export const get = () => dispatch => {
  return utils.fetchData(api).then(records => {
    dispatch(getAction(records));
  });
};

const getAction = payload => {
  return {
    type: 'GET',
    payload: payload,
  };
};
```
* You create a function fetchs from the api url and dispatches the GET action by passing in the records retrieved via the fetch.
* Thunk inspects every dispatched action, lets any "normal" action pass through, and processes any action with a function.
* The way that redux middle ware works is that it is a curried function that evaluates the action and determines if it is a function. If it is, it gets invoked with the store's dispatch() and getState() methods.
