Welcome to the react-router wiki!

## Basics
React Router is a popular open-source routing library for React applications. 
* It enables developers to define the navigation structure of their web application 
* and map the application's URLs to their respective React components.

## Setup
* Setup a react project `npm create vite@latest react-router-project -- --template react`
* Then change to the directory `cd react-router-project`
* Install the npm dependencies `npm install`
* Install react router `npm install react-router-dom@6` 

## Add Browser Router
* Go to `src\main.jsx`
* Bring the browser router `import { BrowserRouter } from 'react-router-dom'`
* Wrap BrowserRouter with the app component.
```console
<React.StrictMode>
    <BrowserRouter>
    <App />
    </BrowserRouter>
  </React.StrictMode>
```

Home Page - https://reactrouter.com/en/main

