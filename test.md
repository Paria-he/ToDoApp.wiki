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



Error: Import sources within a group must be alphabetized.
sudo yarn global add tslint typescript


