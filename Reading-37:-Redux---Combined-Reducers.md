#### Combined Reducers
* The process of pulling in more than one reducer from source and creating a keyed object from them

```javascript
let reducers = combineReducers({
  todo: todoReducer,
  item: itemReducer,
});
```

* This allows you to grab either one or all the reducers by referring to their key

* This follows the single responsibility rule.  Each reducer will manage one part of state

* How do actions fit in?
  - Each reducer will technically have it's own actions and creators
  - But sometimes they can cross over and both be dispatched upon a single action
  - This can be very powerful, however, it needs to be well understood because it can carry unintended consequences with it
  - But they can cross over and both be dispatched