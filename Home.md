Welcome to the ToDoApp wiki!
# Mobile ToDo App _ React-Native

Get started and build a mobile ToDo application with React Native.it is a mobile application framework that is used to develop applications for Android, iOS by using JavaScript.

Requirments:

* [Installing dependencies](#Installing-dependencies)
* [Installing XCode and Editor](#Installing-XCode-and-Editor)
* [Creating an application](#Creating-an-application)
* [Debugging react-native code](#Debugging-react-native-code)
* [Steps](#Steps)
* [Creating Mobile ToDo App](#Creating-Mobile-ToDo-App)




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

<img width="300" alt="Debugging" src="https://github.com/Paria-he/ToDoApp/blob/master/img/Debugging.png">


By selecting  “debug JS Remotely” that a new tab will open in the chrome at "http://localhost:8081/debugger-ui".

More information

> https://github.com/jhen0409/react-native-debugger


# Steps


* User enters the Task/ Note
* pressing "+" Add button to add them to the displaying list
* Tasks will be added in the list with date 
* Delete the task from the list by pressing on "Delete" button


# Creating Mobile ToDo App

First of all, a folder is created "components" that stores all the components that this folder contains "Main.js" and "Track.js" that will hold every note that we make. The important parts are import our Main component in "App.js", import Trak in "Main.js" as well.

We need to import some components from React such as "TouchableOpacity, TextInput", ... 

In general, the StyleSheet API of React Native is used to create styles that help to make an awesome app. besides, Material-U React UI component libraries can be used.

Then in "Main.js", the inputText is needed to get the Note/Tasks and those will be added by a button that created with "TouchableOpacity" tag, besides, the "ScrollView" is used to show all the notes.

I have tried to test the Add button with "Alert".<br/>

<img width="300" alt="Screen1" src="https://github.com/Paria-he/ToDoApp/blob/master/img/TestButton.png">


In addition, a constructor and a state are needed that will hold a note list and note Text from the TextInput. In this part, I have spent a lot of time to know what is the following error!

<img width="900" alt="constructor-Error" src="https://github.com/Paria-he/ToDoApp/blob/master/img/Error3.png">


Next step, In "Track.js", it is necessary to track which element has been changed so the key attribute is used in the "View" tag that will be passed down from the parent(Main.js) with props.


> `<View key={this.props.keyval} style={styles.note}>`

>    `<Text style={styles.noteText}>{this.props.val.note}</Text>`

>    `<Text style={styles.noteText}>{this.props.val.date}</Text>`


The following image shows "TextInput" and "Add button".


<img width="400" alt="Screen1" src="https://github.com/Paria-he/ToDoApp/blob/master/img/screen1.png">


Then map all the notes from note array is necessary to return the note component that we created, as well as delete method is added and the key of the note is passed as an argument.

<img width="400" alt="Screen1" src="https://github.com/Paria-he/ToDoApp/blob/master/img/map.png">


* To Delete tasks:

A button is needed to delete a task and as it mentioned there is a delete method. 

<img width="400" alt="Screen1" src="https://github.com/Paria-he/ToDoApp/blob/master/img/Screen2.png">


* After Delete some notes 

<img width="400" alt="Screen1" src="https://github.com/Paria-he/ToDoApp/blob/master/img/Screen3.png">


Finally,

an app that User enters the todo item and adds the item to the displaying list by pressing “Add” button. 
an app that User could delete the added item.

A user can enter a note and press on add button to add the note into the displaying list with the current date, then the user can delete the added note by pressing the "Delete" button. 
During implementing, I have faced some issues, the following images show some of them.

* Some of the Errors

<p align="left">
  <img width="300" src="https://github.com/Paria-he/ToDoApp/blob/master/img/Error1.png" alt="Error"/> 
  <img width="300" src="https://github.com/Paria-he/ToDoApp/blob/master/img/Error2.png" alt=Error"/>
<p>



