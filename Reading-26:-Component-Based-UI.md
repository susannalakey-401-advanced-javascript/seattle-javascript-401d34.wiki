* Component based UI systems operate on the following architectural principles:
  - The application is a composition of components that work together
  - Classes and Functions are used to classify functionality
  - We require what we need
  - We render where we want it 
  - We pay attention to state and react as it changes

* JSX
  - A syntax extension to JavaScript
  - Recommended to be used with React to describe what the UI should look like
  - It's like a templating language, but with the power of JavaScript
  - React doesn't require the use of JSX, but most people find it useful as a visual aid when working with the UI inside of JavaScript code

* Using React
  - Applications built in React usually have a single root DOM node in which everything inside of will be managed by React
  - To render a React element into the root DOM node, pass them both to ```ReactDOM.render()```

```javascript
const element = <h1>Hello, world</h1>;
ReactDOM.render(element, document.getElementById('root'));
```

  - React elements are immutable
  - The only way to update the UI is to create a new element and pass again to ```ReactDOM.render()```


Sources: https://reactjs.org/docs/introducing-jsx.html
https://reactjs.org/docs/rendering-elements.html

