* Managing state with Redux requires the combination of 3 aspects in a "Store" which all components can access:
  - Store
  - Reducers
  - Actions

#### Redux Store
* The store is where your application state is stored
* The store's job is to identify the reducers and middleware that need to be made available globally
* Reducers hold and manage state. They typically manage just one part of a larger application state.
* Reducers "hear" that an action was dispatched and use the payload they receive to do their work
* An action creator function always returns an action object with the action type to perform and the data to perform it with
* We use a store to bring it all together
* In the store you will declare the middleware you may ned and the reducers that you'll need to manage your state data
* Components subscribe to the store allowing them use of actions
* To get use of the store, an entire application needs to be given access to it. The components will use redux's ```connect()``` method to attach to the store.  To be able to use this the ```<Provider>``` wrapper needs to be used. This allows child components access to higher level content.