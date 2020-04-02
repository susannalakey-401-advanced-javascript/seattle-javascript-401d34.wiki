* Redux has a lot of boilerplate code to manage
* Each company will have their own pattern for organizing it
* There are some tools available to organize it all
#### Redux Toolkit
* Specifies some different ways of building a reducer and action set that work well together and are easier to understand

#### configureStore()
```javascript
// configureStore() provides a simplified way to create your store

// import configureStore
import { configureStore } from '@reduxjs/toolkit'

// pass your reducers to configureStore,  
const store = configureStore({
    reducer: {
      categories: categoryReducer,
      products: productReducer,
      cartCount: cartCountReducer,
      cartContents: cartContentsReducer
    }
   })

export default store;

```
* By default, configure store comes with the thunk middleware and composeWithDevTools() set to true.

#### createReducer()
* By default, a reducer typically looks like this
```javascript
const categoryReducer = (state = initialState, action) => {
  switch (action.type) {
    case 'FETCH_ALL_CATEGORIES':
      return { ...state, categories: action.payload };
    case 'SELECT_ACTIVE_CATEGORY':
      return { ...state, activeCategory: action.payload };
    default:
      return state;
  }
}
```

* createReducer() is written like this:

```javascript
const counterReducer = createReducer(initialState, {
  FETCH_ALL_CATEGORIES: (state, action) => { ...state, categories: action.payload },
  SELECT_ACTIVE_CATEGORY: (state, action) => { ...state, activeCategory: action.payload }
})
```

* It's much cleaner and easier to read

Source: https://redux-toolkit.js.org/introduction/quick-start