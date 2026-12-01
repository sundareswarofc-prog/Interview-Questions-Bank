```

-- React life cycles from class and functions and explain the order of lifecycle execution(list all).
-- What is setState is it function Or callback.
-- useMemo vs useCallback.
-- pure component vs shouldcomponentupdate and which is better perfomance.
-- context provider and consumer and useContext.
-- React limitations.
-- Challenges you faced in react while develop.
-- Explain the lifecycle of redux store execution.
-- What is middleware and how it's used in store. Explain about which middleware you used(thunk Or Saga Or other middleware).
-- Explain about performance monitoring in react application and how it can be achived.
-- How do you handle the lacks of data from table.
-- Explain react routers and how do you handle the non-authenticated users.
-- Explain the known features of ES6(arrow, new variable scopes,etc...).
-- What is closure and did you you used in react application.
-- Explain about some CSS preprocessers like SCSS.
-- What is use of DOCtype in html tag.
-- Which one is your difficult project and wxplin why.
-- Advanced es6 JS techniques.
-- Why we need react and why don you choose other js frameworks like angular, vue.
-- Explain about react virtual DOM.```

https://www.digitalocean.com/community/tutorials/a-practical-graphql-getting-started-guide-with-nodejs




DocType
p inside p
can have multiple header and footer
What if header and footer order change
num swap using destructue [a,b] = [b,a]
arr.length = 0
3 time loop -> result [a,b,c] => b will be condition based (if true)
text box --> alpabet only --> plain js
----------------------------------------
<div>
  <h1>one</h1>
  <div>Two</div>
  <pre>Three</pre>
  <div>Four</div>
  <div>Five</div>
</div>
div:nth-last-of-type(3) {
  background-color: blue;
}


var a = 10;
var b = 20;
[a, b] = [b, a]

------------------------------------------
Edge browser specific CSS
accessing parent element with child element class name in css



https://github.com/lydiahallie/javascript-questions



status codes
restful methods
diff bw PUT and PATCH
Disadvantages of Hoisting
types or errors in JS
local stroage - sessio storage
What type of values can store in local storage - data type



How fa-icons works
how to show a banner when the browser JS enables is false - noscript tag
scss - partials
useImperative Hook
inbuild Higher Order Functions in JS
alert & window.alert
Can we restrict the alert
usage of yarn.lock file - what if we removed it?



hoc
babel
Webback
sdlc
pure function/ component
hooks
useMemo/ memo
agile method
let, const

1. function components
2. class Components
3. Pure Components in class 
4. Pure Components in function react.memo()
5. HOC
6. babel
7. Webback
8. What are the limitations of React.js ? 
9. ReactJS setState()


1. function components
  https://www.geeksforgeeks.org/reactjs-functional-components/
  * These are simply JavaScript functions. 
  * In the functional Components, the return value is the JSX code to render to the DOM tree.
  * Different ways of calling the functional component:
   - Calling the function by using name of the function followed by the Parentheses. ]ex comp()
   - Calling the function using the functional component. ex <Comp/>
 
3. Pure Components
  https://www.geeksforgeeks.org/reactjs-pure-components/
  * Pure components have some performance improvements and render optimizations because React implements the shouldComponentUpdate() method for them with a shallow comparison for props and state.
  * Generally, In ReactJS, we use shouldComponentUpdate() Lifecycle method to customize the default behavior and implement it when the React component should re-render or update itself.
  * Now, ReactJS has provided us a Pure Component. If we extend a class with Pure Component, there is no need for shouldComponentUpdate() Lifecycle Method. ReactJS Pure Component Class compares current state and props with new props and states to decide whether the React component should re-render itself or  Not.
  * In simple words, If the previous value of state or props and the new value of state or props is the same, the component will not re-render itself. Since Pure Components restricts the re-rendering when there is no use of re-rendering of the component. Pure Components are Class Components which extends React.PureComponent.

4. Pure Components in function react.memo()
  https://blog.logrocket.com/what-are-react-pure-functional-components/
  https://www.geeksforgeeks.org/what-is-a-pure-functional-component-in-reactjs/


5. HOC
  https://reactjs.org/docs/higher-order-components.html#:~:text=A%20higher%2Dorder%20component%20(HOC,and%20returns%20a%20new%20component.
  
  https://www.robinwieruch.de/react-higher-order-components/

  * A HOC is a pure function with zero side-effects.
  * Don’t Use HOCs inside the render method
  * one use case, the conditional rendering with Higher-Order Components
  
  6. babel
  https://www.geeksforgeeks.org/reactjs-introduction-to-babel/#:~:text=Babel%20is%20a%20very%20famous,one%20that%20the%20browser%20understands.
  https://www.geeksforgeeks.org/reactjs-using-babel/
  * Babel is a very famous transpiler that basically allows us to use future JavaScript in today’s browsers. In simple words, it can convert the latest version of JavaScript code into the one that the browser understands. 

  7. Webback
  https://www.fullstack.cafe/blog/basic-webpack-interview-questions-and-answers-2019
  https://www.freecodecamp.org/news/learn-webpack-for-react-a36d4cac5060/

8. What are the limitations of React.js ? 
  https://www.geeksforgeeks.org/what-are-the-limitations-of-react-js/
  - Lack of Proper Documentation
  - Development Speed
  - JSX
  - Problems With SEO

9. ReactJS setState()
  https://www.geeksforgeeks.org/reactjs-setstate/

