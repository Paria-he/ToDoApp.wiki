Welcome to the ToDoApp wiki!
# Mobile ToDo App _ React-Native

Get started and build a mobile ToDo application with React Native.it is a mobile application framework that is used to develop applications for Android, iOS by using JavaScript.

Requirments:

* [Installing dependencies](#Installing-dependencies)
* [Installing XCode and Editor](#Installing-XCode-and-Editor)
* [Creating an application](#Creating-an-application)
* [Debugging react-native code](#Debugging-react-native-code)


* [New OpenAir LTE Emulation without S1](#New-OpenAir-LTE-Emulation-without-S1)
* [Openairinterface5g Structure](#Openairinterface5g-Structure)



# Installing dependencies
Node, Watchman, the React Native command line interface should be installed.

* To install Node

> `brew install node`

* To install Watchman
To watch changes in the filesystem. It is highly recommended for better performance.

> `brew install watchman`

* To install the React Native CLI

> `npm install -g react-native-cli`

# Installing XCode and Editor

It is iOS Simulator that is required and should be installed as well as all the necessary tools that necessary to build the iOS application.

* To install the Xcode Command Line Tools

To making IOS simulator ready: Go to the Locations panel in "Preferences" from the Xcode menu and install the tools by selecting the last version in the Command Line Tools dropdown.
 
An Atom editor also is installed.

# Creating an application

> `react-native init "Name of your project"`

* Run your created project

Go to the project directory

> `react-native run-ios`

# Debugging react-native code

There are several ways to debug react-native code, As the following image shows you can choose "enabling live reload" or “debug JS Remotely” from the developer menu. as well as, React Native Debugger application can be used.

<img width="200" hight= "400" alt="Debugging" src="https://github.com/Paria-he/ToDoApp/blob/master/img/Debugging.png">

By selecting  “debug JS Remotely” that a new tab will open in the chrome at "http://localhost:8081/debugger-ui".

> https://github.com/jhen0409/react-native-debugger



