#### Authentication and Role Based Authorization
* What problems do we need to solve for?
  - Is it a valid user
  - What are they authorized to do
    - Where in the application do we care about this?
    - How do we determine this?
  - How do we make it easy to use?

* ```<Auth />``` component
  - Based on your permissions when you login, it will either give you access to a component or jsx or it it will hide it.
  - Can't use Redux. Don't want to force the users into a specific state management system.

Example:
```javascript
<Auth>
    <div />
  </Auth>
```
* The above ```<div>``` will only appear if you are logged in.

```javscript 
 <Auth capability="read">
    <div />
  </Auth>

```

* This ```<div>``` will only show if you are logged in and have read permissions.
      