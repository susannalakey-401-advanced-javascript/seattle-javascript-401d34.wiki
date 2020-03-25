#### Context
* A way of passing state down to the component tree via a provider/consumer relationship
* A provider makes it's state available as well as with a way of altering it


At a high level:
```javascript
render() {
    return (
      <SettingsContext.Provider value={this.state}>
        {this.props.children}
      </SettingsContext.Provider>
    );
  }
```

At the app level:

```javascript
<SettingsContext>
  <Content />
</SettingsContext>
```
* At the low level any component can become a consumer and receive the state from context


* When working a class style component you can attach to context 2 ways:
1. Wrap the component and use a function to get the context object. 
2. Statically declare a connection to the context provider and use this.context
* In a functional component: 
1. You can use the useContext() hook.