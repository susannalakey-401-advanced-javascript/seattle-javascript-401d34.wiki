#### React Native
* Like React, but has native components instead of web components to use as building blocks.
* Just state and components
* No HTML or CSS
* You can style using the framework guidelines

* An example of React Native "hello world" taken from the official docs:
```javascript
import React from 'react';
import { Text, View } from 'react-native';

function HelloWorldApp() {
  return (
    <View
      style={{
        flex: 1,
        justifyContent: "center",
        alignItems: "center"
      }}>
      <Text>Hello, world!</Text>
    </View>
  )
}
export default HelloWorldApp
```

* As you can see, the View and Text components are imported from React Native.
* View renders a container.  Text is what allows us to render Text in React Native.
* Within View, several styles are applied.

##### Expo
* The dev environment used
* Snack is an online sandbox
* Expo-cli is the equivalent of create-react-app
* When running locally, you can use your own device to be the simulator.  
* Only apple users can test iPhones.  Anyone can test android, but need to use an ADB from the Android Studio IDE

Source: https://reactnative.dev/docs/tutorial