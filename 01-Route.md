React Router is used to define multiple routes in the application. 
* Routes is the wrapper that contains multiple routes
* Route helps us to navigate to the path

## Example
* The path holds the path for the route
* Means if we put this in the browser `http://127.0.0.1:5173/about` it will go to element `I am at about page`
* `/` takes us to the home page.
```js
import { useState } from 'react'
import './App.css'
import { Routes, Route } from 'react-router-dom'

function App() {

  return (
   <Routes>
    <Route path='/' element={<div>I am at homepage</div>} />
    <Route path='/contacts' element={<div>I am at contactuspage</div>} />
    <Route path='/about' element={<div>I am at aboutpage</div>} />
   </Routes>

  )
}

export default App

```

## Navigate to Components
We will never return html content, we will return components so lets look into it.

```js
//Home.jsx
const Home = () => {
    return ( <h1>Home Page</h1> );
}
 
export default Home;

//About.jsx
const About = () => {
    return ( <h1>About Us</h1> );
}
 
export default About;

//Contact.jsx
const Contact = () => {
    return ( <h1>Contact Us Page</h1> );
}
 
export default Contact;
```
Then we can return components for the specific path
```js
import { useState } from 'react'
import './App.css'
import { Routes, Route } from 'react-router-dom'
import Home from './basic/Home'
import About from './basic/About'
import Contact from './basic/Contact'

function App() {

  return (
   <Routes>
    <Route path='/' element={<Home />} />
    <Route path='/contact' element={<Contact />} />
    <Route path='/about' element={<About />} />
   </Routes>

  )
}

export default App
```
In the browser go to the path e.g `http://127.0.0.1:5173/about` will render About component.