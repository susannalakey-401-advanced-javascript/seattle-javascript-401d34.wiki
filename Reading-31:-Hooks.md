#### Hooks
* JavaScript functions that have additional Rules
* They can only be called at the top level.  Don't call them inside of loops, conditions, or nested functions.
* You should only call them from React function components. 

#### Built in Hooks
* ```useState()```
  - returns a stateVariable and setterFunction to manage state in a functional component
  - takes a single param which is the initial value that is assigned to the state variable
  - Declaration:
  
```javascript
const [age, setAge] = useState(42);
```


Source: https://reactjs.org/docs/hooks-overview.html
