# Application development best tools

* [Reactotron](https://github.com/infinitered/reactotron) - great for inspecting HTTP request, AsyncStorage and etc.
* [React Native Debugger](https://github.com/jhen0409/react-native-debugger) - a must have for any React Native developer.

# Libraries
Considering you already know React, these libraries are a **must to know**:
1. [redux](https://redux.js.org/) (learning Redux is best from their own [docs](https://redux.js.org/basics/basic-tutorial))
2. [react-redux](https://github.com/reduxjs/react-redux) (library for easier binding of React components with Redux)
3. [redux-saga](https://github.com/redux-saga/redux-saga) (alternative: [redux-thunk](https://github.com/reduxjs/redux-thunk) is the easiest, but saga is really great for  testing and uses generator functions instead of Promises. Complex async operations may become even harder due to `callback hell` with redux-thunk).
4. [redux-logger](https://github.com/LogRocket/redux-logger) (carefully setup your store using logger only in development mode)
5. [redux-persist](https://github.com/rt2zz/redux-persist)
6. [reselect](https://github.com/reduxjs/reselect) (boost general application performance and make the code cleaner by writing selectors)
7. [react-native-firebase](https://github.com/invertase/react-native-firebase) (the main thing to get familiar with is how to setup a Firebase project, and how to use Push Notifications from Firebase. This library provides really good [docs](https://rnfirebase.io/docs/v5.x.x/getting-started) for all Firebase service)
8. [react-native-router-flux](https://github.com/aksonov/react-native-router-flux) (probably the most used Routing library for React Native out there. It's based on also a popular alternative called [react-navigation](https://reactnavigation.org/))
9. [native-base](https://docs.nativebase.io/Components.html#Components) (most used UI library. Provides really fast development with great [documentation](https://docs.nativebase.io/Components.html#Components))
10. [jest](https://github.com/facebook/jest)
11. [enzyme](https://github.com/airbnb/enzyme) (great tool for testing React components. Read [this](https://airbnb.io/enzyme/docs/installation/) guide in order to configure enzyme with React 16+)
12. [react-native-i18n](https://github.com/AlexanderZaytsev/react-native-i18n)