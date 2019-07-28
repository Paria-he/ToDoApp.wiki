Welcome to the ToDoApp wiki!
# Mobile ToDo App _ React-Native

Get started and build a mobile ToDo application with React Native.it is a mobile application framework that is used to develop applications for Android, iOS by using JavaScript.

Requirments:

* [Installing dependencies and Creating an application](#Installing-dependencies-and-Creating-an-application)
* [Start Coding](#Start-Coding.)
* [Steps](#Steps)
* [Creating Mobile ToDo App](#Creating-Mobile-ToDo-App)




# Installing dependencies and Creating an application
* To install Node

> `brew install node`

* To install atom-typescript

> `apm install atom-typescript`

* For Creating an application
The aim is to create a ReactJS project with TypeScript support. 

There are two ways to create react app.
1 . Creating React apps (without Typescript) and then adding TypeScript support to a create-react-app project.
According to this link " https://github.com/facebook/create-react-app " we setup react project with Create React App.
2. Creating React apps (with Typescript) that is published 10 months ago. more information is in the link "https://www.npmjs.com/package/react-scripts-ts".

* Install the latest create-react-app
> `npm i -g create-react-app`

* Create React apps (with Typescript) with no build configuration.
> `npx create-react-app "Name of your project" --scripts-version=react-scripts-ts`
npx create-react-app ts-react-picker-app --scripts-version=react-scripts-ts
* Run your created project
> `npm init -y`

Go to the project directory
> `npm start`

Runs the app in development mode.
Open http://localhost:3000 to view it in the browser.
> `npm install -g typescript --save`

* To expose the configuration files
> ` npm run eject `
* Error with run “npm run eject”
> ` npm uninstall react-scripts `

> ` npm install react-scripts-cssmodules `

> ` git init `

> ` git add . `
s
> ` git commit -am "ejecting" `

* Add TypeScript to Babel

> `npm install --save-dev @babel/core @babel/preset-env @babel/cli`

> `npm install --save-dev babel-loader`

> `npm install --save-dev @babel/preset-typescript @babel/plugin-proposal-class-properties @babel/plugin-proposal-object-rest-spread @babel/preset-react`

> ` touch .babelrc `
Edit .babelrc
> `{
  "presets": [
    "@babel/preset-env",
    "@babel/preset-react"
  ]
}`

* Setting up Jest for TypeScript
> `npm install --save-dev jest`

* Install the Jest command-line interface (Jest CLI)
> `npm install --save-dev jest-cli`
* Change package.json file

* Check, if they are not install, do it 
> `npm install @types/react @types/node @types/react-dom @types/jest --save `

> `npm install @types/node --save `

> `npm install @types/react-dom  --save `

> `npm install @types/jest  --save `

For date calculation
> `npm install --save moment `

# Start Coding

Download library from the following link 
https://fontawesome.com/download

After downloading the file, create 'css' folder and then copy the file in that directory 
> `/"Name of your project"/public/css/fontawesome `
 
The next step is to add the following link to the 'index.html' file in the public folder. 
> `<link rel='stylesheet' href="css/fontawesome/css/fontawesome.min.css ">`
Finally, In inspect> Network tab in the browser to see fontawesome is loaded correctly.
###IMG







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



