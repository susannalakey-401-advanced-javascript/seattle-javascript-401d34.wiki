### React Testing
* Snapshots: Make assertions on the exact rendered markup at any state of the application
* Render Testing: Like snapshots, but they allow jQuery-like inspection of the virtual DOM tree
* Shallow Testing: executes and renders the called/container component, but do not compose children
* Mounting: execute the full component and children. Allows for inspection of rendered virtual DOM as well as the current state

### Deployment
* When using React in development mode it uses a node serve to create a live website that refreshes as you write code.  This is not what gets deployed when your React website goes live
```
npm run build
```
* When executed from your root folder of your React app, it iwll output a static website that contains the index.html, .js files, and .css files that are required to open your app. 

