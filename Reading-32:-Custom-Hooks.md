#### What are custom hooks?
* Extract duplicated logic from components
* Share common functionality, but not state
* Take advantage of useEffect
* They don't have a specific signature that must be followed.  We get to decide what arguments they take and what they should return, if anything.

#### Some common uses for custom hooks
* Handle forms more easily
* Pre-fetch API data
* Connect to services like socket.io

#### How to write a custom hook
* Export them as a function, with the name starting with 'use'
* Return data or behaviors that are required to reuse their internal functionality
* Imported as components
* They can be reused as needed
* They do not render

An example:
```javascript
export default function useFoodHook(hungry) {
  let food = 'cookies';
  return hungry ? food : null;
}
```


