Welcome to the ToDoApp wiki!
# Mobile ToDo App _ React-Native

Get started and build a mobile ToDo application with React Native.it is a mobile application framework that is used to develop applications for Android, iOS by using JavaScript.

Requirments:

* [Installing dependencies](#Installing-dependencies)
* [Creating an application](#Creating-an-application)
* [Runs the app in development mode](#Runs-the-app-in-development-mode.)
* [Steps](#Steps)
* [Creating Mobile ToDo App](#Creating-Mobile-ToDo-App)




# Installing dependencies
Node, Watchman, the React Native command line interface should be installed.

* To install atom-typescript

> `apm install atom-typescript`



* To install the React Native CLI

> `n`



# Creating an application
The aim is to create a ReactJS project with TypeScript support. 

According to this link " https://github.com/facebook/create-react-app " we setup react project with Create React App.

* Install the latest create-react-app
> `npm i -g create-react-app`

* Create React apps (with Typescript) with no build configuration.
> `npx create-react-app "Name of your project" --scripts-version=react-scripts-ts`

* Run your created project

Go to the project directory

> `npm start`

Runs the app in development mode.
Open http://localhost:3000 to view it in the browser.


* To expose the configuration files
> ` npm run eject `


* Adding TypeScript and babel

> `npm install --save-dev typescript @babel/core @babel/cli @babel/plugin-proposal-class-properties @babel/plugin-proposal-object-rest-spread @babel/preset-env @babel/preset-typescript @babel/plugin-proposal-numeric-separator
`


Install babel loader
> `npm install --save-dev @babel/preset-typescript @babel/preset-env @babel/plugin-proposal-class-properties @babel/plugin-proposal-object-rest-spread
`
> ` touch .babelrc `
> `{
    "presets": [
        "@babel/env",
        "@babel/preset-typescript"
    ],
    "plugins": [
        "@babel/proposal-class-properties",
        "@babel/proposal-object-rest-spread"
    ]
}`



* To expose the configuration files.
> `npm run eject`







# Debugging react-native code

There are several ways to debug react-native code, as the following image shows you can choose "enabling live reload" or “debug JS Remotely” from the developer menu. Moreover, React Native Debugger application can be used.

<img width="300" alt="Debugging" src="https://github.com/Paria-he/ToDoApp/blob/master/img/Debugging.png">


By selecting  “debug JS Remotely”, a new tab will open in the chrome at "http://localhost:8081/debugger-ui".

More information

> https://github.com/jhen0409/react-native-debugger


# Steps


* User enters the Task/ Note.
* Pressing add button "+" to add the task to the displaying list.
* Tasks will be added in the list with date.
* Delete the task from the list by pressing on "Delete" button.


# Creating Mobile ToDo App

First of all, the "components" folder is created that stores all the components, This folder contains "Main.js" and "Track.js", 'Track' will hold every note that we make. The important parts are to import our Main component in "App.js", import Trak in "Main.js" as well.

Moreover, some components are needed to import from React such as "TouchableOpacity, TextInput", ... 

In general, the StyleSheet API of React Native is used to create styles that help to make an awesome app. besides, Material-U React UI component libraries can be used.

In "Main.js", the inputText is needed to get the Note/Tasks and those will be added by a button that created with "TouchableOpacity", besides, the "ScrollView" is used to show all the notes.

I have tried to test the Add button with "Alert".

<img width="300" alt="Screen1" src="https://github.com/Paria-he/ToDoApp/blob/master/img/TestButton.png">


In addition, a constructor and a state are needed that will hold a note list and note Text from the TextInput. In this part, I have spent a lot of time to know what is the following error!

<img width="900" alt="constructor-Error" src="https://github.com/Paria-he/ToDoApp/blob/master/img/Error.png">


Next step, In "Track.js", it is necessary to track which element has been changed so the key attribute is used in the "View" tag that will be passed down from the parent(Main.js) with props.


> `<View key={this.props.keyval} style={styles.note}>`

>    `<Text style={styles.noteText}>{this.props.val.note}</Text>`

>    `<Text style={styles.noteText}>{this.props.val.date}</Text>`


The following image shows "TextInput" and "Add button".


<img width="400" alt="Screen1" src="https://github.com/Paria-he/ToDoApp/blob/master/img/screen1.png">


Then map all the notes from note-array is necessary to return the Track component that we created, as well as delete method is added and the key of the note is passed as an argument.

<img width="600" alt="Screen1" src="https://github.com/Paria-he/ToDoApp/blob/master/img/map.png">


* To Delete tasks:

A button is needed to delete a task by using the delete method. 

<img width="400" alt="Screen1" src="https://github.com/Paria-he/ToDoApp/blob/master/img/Screen2.png">


* After Delete some notes 

<img width="400" alt="Screen1" src="https://github.com/Paria-he/ToDoApp/blob/master/img/Screen3.png">


Finally,

A user can enter a note and press on add button to add the note into the displaying list with the current date, then the user can delete the added note by pressing the "Delete" button. 
During implementing, I have faced some issues, the following images show some of them.

* Some of the Errors

<p align="left">
  <img width="300" src="https://github.com/Paria-he/ToDoApp/blob/master/img/Error1.png" alt="Error"/> 
  <img width="300" src="https://github.com/Paria-he/ToDoApp/blob/master/img/Error2.png" alt=Error"/>
<p>



