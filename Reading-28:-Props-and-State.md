### Props
* Props are passed into a component with syntax that looks like an html attribute.  It looks something like this:
```javascript
const element = (
  <h1 className="greeting">
    Hello, world!
  </h1>
);
```
* In reality, props is the name of the object passed into the component constructor and any prop added to a component will be accessible as a property on props .  What it looks like under the hood is something like this:
```javascript
const element = React.createElement(
  'h1',
  {className: 'greeting'},
  'Hello, world!'
);

```

* Props can be data or functions
* State can only be passed from a parent to a child component through props.  This helps to enforce one way data flow.
* This means that data can only be passed down and not back up.
* If we want a child to pass data to a parent, the parent can pass a function to the child with the use of props and the child can then invoke that function and pass that data to the parent.
 