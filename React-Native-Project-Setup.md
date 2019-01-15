# Overview

React Native lets you build mobile apps using only JavaScript. It uses the same design as React, letting you compose a rich mobile UI from declarative components. With React Native, you don't build a mobile web app, an HTML5 app, or a hybrid app; you build a real mobile app that's indistinguishable from an app built using Objective-C or Java. React Native uses the same fundamental UI building blocks as regular iOS and Android apps. You just put those building blocks together using JavaScript and React.

***

# React Native Features

Following are the features of React Native −

React − This is a Framework for building web and mobile apps using JavaScript.

Native − You can use native components controlled by JavaScript.

Platforms − React Native supports IOS and Android platform.

# React Native Advantages
Follow are the advantages of React Native −

JavaScript − You can use the existing JavaScript knowledge to build native mobile apps.

Code sharing − You can share most of your code on different platforms.

Community − The community around React and React Native is large, and you will be able to find any answer you need.

# React Native Limitations
Following are the limitations of React Native −

Native Components − If you want to create native functionality which is not created yet, you will need to write some platform specific code.

***

# **Getting Started**

[Expo](https://expo.io/) is the easiest way to start building a new React Native application. It allows you to start a project without installing or configuring any tools to build native code - no Xcode or Android Studio installation required.

**IMPORTANT**: Because you don't build any native code when using Expo to create a project, it's not possible to include custom native modules beyond the React Native APIs and components that are available in the Expo client app.

If you know that you'll eventually need to include your own native code, Expo is still a good way to get started. In that case you'll just need to ["eject"](https://docs.expo.io/versions/latest/expokit/eject) eventually to create your own native builds. If you do eject, the "Building Projects with Native Code" instructions will be required to continue working on your project.

Expo CLI configures your project to use the most recent React Native version that is supported by the Expo client app. The Expo client app usually gains support for a given React Native version about a week after the React Native version is released as stable. You can check [this document](https://docs.expo.io/versions/latest/sdk/#sdk-version) to find out what versions are supported.

If you're integrating React Native into an existing project, you'll want to skip Expo CLI and go directly to setting up the native build environment. Select "Building Projects with Native Code" above for instructions on configuring a native build environment for React Native.


***


Assuming that you have Node installed, you can use npm to install the Expo CLI command line utility:

`npm install -g expo-cli`

Then run the following commands to create a new React Native project called "MyProject":

`expo init MyProject`\
`cd MyProject`\
`npm start`

This will start a development server for you.

### Running your React Native application

Install the Expo client app on your iOS or Android phone and connect to the same wireless network as your computer. On Android, use the Expo app to scan the QR code from your terminal to open your project. On iOS, open system camera and do the same.

## Modifying your app

Now that you have successfully run the app, let's modify it. Open App.js in your text editor of choice and edit some lines. The application should reload automatically once you save your changes.

## That's it !


### Now what?

Expo also has [docs](https://docs.expo.io/versions/latest/) you can reference if you have questions specific to the tool. You can also ask for help at Expo forums.

## Running your app on a simulator or virtual device

Expo CLI makes it really easy to run your React Native app on a physical device without setting up a development environment. If you want to run your app on the iOS Simulator or an Android Virtual Device, read the text below.

### Building Projects with native code

## Linux:

- Dependencies: JDK8, node (v >= 8.3.0 preferred), npm or yarn (Facebook prefers yarn), watchman, react-native-cli, Android Studio.

**NOTE**: Once you installed Android Studio, it will download and install all necessary dependencies regarding native Android tools.

Android Studio installs the latest Android SDK by default. Building a React Native app with native code, however, requires the Android 8.1 (Oreo) SDK in particular. Additional Android SDKs can be installed through the SDK Manager in Android Studio.

The SDK Manager can be accessed from the "Welcome to Android Studio" screen. Click on "Configure", then select "SDK Manager".

### Create new application with native code (without Expo)

`react-native init MyProject`

### Preparing the Android device

You will need an Android device to run your React Native Android app. This can be either a physical Android device, or more commonly, you can use an Android Virtual Device which allows you to emulate an Android device on your computer.

Either way, you will need to prepare the device to run Android apps for development.

### Using a physical device
If you have a physical Android device, you can use it for development in place of an AVD by plugging it in to your computer using a USB cable and following the instructions [here](https://facebook.github.io/react-native/docs/running-on-device).

### Using a virtual device
If you use Android Studio to open ./MyProject/android, you can see the list of available Android Virtual Devices (AVDs) by opening the "AVD Manager" from within Android Studio. Look for an icon that looks like this:
![avd](https://facebook.github.io/react-native/docs/assets/GettingStartedAndroidStudioAVD.png)

If you have just installed Android Studio, you will likely need to [create a new AVD](https://developer.android.com/studio/run/managing-avds). Select "Create Virtual Device...", then pick any Phone from the list and click "Next", then select the Oreo API Level 27 image.

Click "Next" then "Finish" to create your AVD. At this point you should be able to click on the green triangle button next to your AVD to launch it, then proceed to the next step.

Now run the app inside your React Native project folder:

`cd AwesomeProject`\
`react-native run-android`

If everything is set up correctly, you should see your new app running in your Android emulator shortly.

`react-native run-android` is just one way to run your app - you can also run it directly from within Android Studio.

***

# Debugging

### In App Developer Menu
You can open the developer menu on the IOS simulator by pressing command + D.

On Android emulator, you need to press command + M.

(If you're testing the app on real device, shake it to open debugging menu)

![menu](https://www.tutorialspoint.com/react_native/images/react-native-debugging-developer-menu.jpg)

* **Reload** − Used for reloading simulator. You can use shortcut command + R
* **Debug JS Remotely** − Used for activating debugging inside browser developer console.
* **Enable Live Reload** − Used for enabling live reloading whenever your code is saved. The debugger will open at localhost:8081/debugger-ui. (It opens random IP address sometimes, be sure to change it to localhost)
* **Start Systrace** − Used for starting Android marker based profiling tool.
* **Show Inspector** − Used for opening inspector where you can find info about your components. You can use shortcut command + I
* **Show Perf Monitor** − Perf monitor is used for keeping track of the performance of your app.

