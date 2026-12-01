1. What is React js
2. What is difference between virtual dom and shallow
3. What is controlled and uncontrolled component in React js
4. hooks
5. What is jsx, babel, webpack
6. What is Redux
7. What is reducer , action, store in Redux
8. What is middleware in Redux
9. Explain data flow in Redux
10. What is Redux-Thunk
11. What is Redux-Saga, Difference between
12. Difference between class component and function component
13. How can we implement componentWillUnmount in FN comp
14. useEffect,UseState,useMemo.useCallback hooks in
15. Explain lifecycle method in React js
16. What is difference between export default and export
17. What is portal in React js
18. What is reconciliation in React js
19. What is useRef in React js
20. What is server side render in React js
21. What is useStrict in React js
22. What is fragment in React js
23. What is react router in React js
24. What is node module in React js
25. What is the default localhost server port in react js. how can we change the local server port
26. What is high order component in React js
27. What is pure component in React js
28. What is difference state and props in React js
29. How to optimize React js app
30. What is difference between React js and Angular js
31. What is prop drilling in React js how to overcome it
32. What is context api in React js
33. What is super, constructor , render function in React js
34. React 18 features
35. useReducer hook
36. What is JSX? How is it different from HTML?

-------------------------------------
Explain props & state in react.
What is package.json?
Differenece between dependencies & devdependencies.
Composition vs Inheritance
What is side effects in react?
What is PureComponent & memo?
Controlled Vs Un-Controlled Component
What is JSX?
Explain HOC & it's usage.
What is middlewares
Explain hooks in react.
Difference between useMemo & useCallback?
Difference between Real DOM & Virtual DOM?
What is reconcilation?
Explain constructor & super in class.
What is reusuable components in react & how to use that?
Explain life cycle events in class component.
How many of phases available in life cycle & explain that?
What is code splitting in react?
Explain refs & forwardRef.
What are the performance optimaztions you did in react?
What is redux & why we need to use that?
Have you used redux-thunk or redux-saga?
How you can display huge amount ( for say 10000 ) of data in DOM effectively?
Why we need to use innerHTML & how we can set it securely?
Refer the above questions.
---------------------------------------------

1. What is React js
    SPA
    https://www.freecodecamp.org/news/the-react-handbook- /

    * React is a JavaScript library that aims to simplify development of visual interfaces.

    * Developed at Facebook and released to the world in 2013, it drives some of the most widely used apps, powering Facebook and Instagram among countless other applications.

    * Its primary goal is to make it easy to reason about an interface and its state at any point in time, by dividing the UI into a collection of components.

    Why is React so popular?
    - Less complex than the other alternatives

2. What is difference between virtual dom and shallow
    https://www.geeksforgeeks.org/what-is-the-difference-between-shadowdom-and-virtualdom/
    
    Virtual DOM
    * Virtual DOM, in simple terms, is nothing but the complete and full representation of an actual DOM.
    * Since any changes to the DOM causes the page to re-render more often than not, Virtual DOM primarily attempts to avoid any unnecessary and expensive changes to the DOM.
    * This is achieved by grouping changes and doing a single re-render instead of several small ones.
    * A copy of the DOM is saved in the memory and is used to compare any changes being done anywhere in the DOM, it’s compared to find differences. Thus, only those parts of the application are re-rendered which are updated instead of re-rendering the entire DOM.
    * It revolves around solving performance issues.

    Shallow DOM
    * It revolves around the concept of encapsulation.
    * It adds a subtree of DOM elements into the rendering of a document, instead of adding it to the main document’s DOM tree.
    * It creates small pieces of the DOM object having their own, isolated scope.
    * It isolates the DOM.
    * It helps with CSS scoping.

3. What is controlled and uncontrolled component in React js
    https://www.geeksforgeeks.org/controlled-vs-uncontrolled-components-in-reactjs/
    https://reactjs.org/docs/forms.html#controlled-components
    https://reactjs.org/docs/uncontrolled-components.html

    Controlled  Component
    * The component is under control of the component’s state.
    * These components are predictable as are controlled by the state of the component.
    * Internal state is not maintained
    * It accepts the current value as props --> and makes changes through callbacks like onClick, onChange, etc. 
    * Controlled by the parent component.
    * Have better control on the form data and values
    * It accepts the current value as props


    Uncontrolled Components:  (refs)
    * Uncontrolled Components Does not maintain its internal state. rolled Components are the components that are 
        --->  not controlled by the React state and 
        --> are handled by the DOM (Document Object Model). So in order to access any value that has been entered we take the help of refs.
    * Components are under the control of DOM.
    * 	Are Uncontrolled because ---> during the life cycle methods the data may loss
    * Internal state is maintained
    * We access the values using refs
    * Controlled by the DOM itself.


4. hooks
    https://www.w3schools.com/react/react_hooks.asp
    https://reactjs.org/docs/hooks-overview.html#:~:text=Hooks%20are%20functions%20that%20let,if%20you'd%20like.)
    https://www.freecodecamp.org/news/react-hooks-fundamentals/
    * Hooks were added to React in version 16.8.
    * Hooks allow function components to have access to state and other React features. Because of this, class components are generally no longer needed
    * Hooks allow us to "hook" into React features such as state and lifecycle methods.
    
    There are 3 rules for hooks:
    - Hooks can only be called inside React function components.
    - Hooks can only be called at the top level of a component.
    - Hooks cannot be conditional

    * Types -->
        - useState Hook 
        - useEffect Hook 
        - useRef Hook 
        - useCallback Hook 
        - useMemo Hook 
        - useContext Hook 
        - useReducer Hook    
        - custom hooks 
    
    * The useEffect Hook allows you to perform side effects in your components.
     -  side effects are: fetching data, directly updating the DOM, and timers.
     -  useEffect(<function>, <dependency>)
     -  useEffect(() => {
            //Runs on every render
        });

     -  Effect Cleanup
        Some effects require cleanup to reduce memory leaks.
        --> Timeouts, subscriptions, event listeners, and other effects that are no longer needed should be disposed.
        --> We do this by including a return function at the end of the useEffect Hook. 
        -->ex. return () => clearTimeout(timer)

5. What is jsx, babel, webpack
    https://www.tutorialspoint.com/babeljs/babeljs_working_babel_with_jsx.htm
    https://dev.to/deadwing7x/setup-a-react-app-with-webpack-and-babel-4o3k
    https://www.freecodecamp.org/news/how-to-use-reactjs-with-webpack-4-babel-7-and-material-design-ff754586f618/

    JSX
    * JSX is a JavaScript code with a combination of xml syntax in it. JSX tag has tag name, attributes and children which make it look like xml.

    * React uses JSX for templating instead of regular JavaScript. It is not necessary to use it, however, following are some pros that come with it.

        - It is faster because it performs optimization while compiling code to JavaScript.
        - It is also type-safe and most of the errors can be caught during compilation.
        - It makes it easier and faster to write templates, if you are familiar with HTML.

    * JS is simply a scripting language, adding functionality into your website. JSX is an addition to the JavaScript syntax which is a mixture of both HTML and JavaScript. Both JS and JSX are interchangeable but JSX makes the code easier to understand for users. 

    Webpack
     webpack.config.js file, 
      - which will have all the details to bundle the js files and compile it into es5 using babel.
      - Install these packages through npm or yarn, whichever you prefer.
        npm install webpack webpack-cli webpack-dev-server --save-dev
      - webpack allows us to configure our app, 
        webpack-cli helps us to use webpack on command line,
        webpack-dev-server is used to live reload the webpage so that we can view our changes without refreshing the page manually.

    Babel 
    - Babel will tell Webpack how to compile our React code.
        a. @babel /core: used to compile ES6 and above to ES5.
        b. @babel /preset-env: determines which transformations or plugins to use and polyfills (i.e it provides modern functionality on older browsers that do not natively support it) based on the browser matrix you want to support.
        c. @babel /preset-react: compiles the React code into ES5 code.
        d. babel-loader: a Webpack helper that transforms your JavaScript dependencies with Babel (i.e. will transform the import statements into require ones)

6. What is Redux
    https://blog.logrocket.com/why-use-redux-reasons-with-clear-examples-d21bffd5835/#:~:text=subscribe%20for%20later-,What%20is%20Redux%3F,other%20JavaScript%20framework%20or%20library.
 
    * Redux is a predictable state container designed to help you write JavaScript apps that behave consistently across client, server, and native environments and are easy to test.
    * While it’s mostly used as a state management tool with React, you can use it with any other JavaScript framework or library. It’s lightweight at KB size (including dependencies), so you don’t have to worry about it making your application’s asset size bigger.

7. What is reducer , action, store in Redux
    https://blog.logrocket.com/why-use-redux-reasons-with-clear-examples-d21bffd5835/#:~:text=subscribe%20for%20later-,What%20is%20Redux%3F,other%20JavaScript%20framework%20or%20library.
    https://redux.js.org/tutorials/fundamentals/part-3-state-actions-reducers

    Actions in Redux
    * Simply put, actions are events. They are the only way you can send data from your application to your Redux store. The data can be from user interactions, API calls, or even form submissions.
    * Actions are sent using the store.dispatch() method. Actions are plain JavaScript objects, and they must have  - a type property to indicate the type of action to be carried out. They must also have 
    - a payload that contains the information that should be worked on by the action. Actions are created via an action creator.

    Reducers in Redux
    * Reducers are pure functions that take the current state of an application, perform an action, and return a new state. These states are stored as objects, and they specify how the state of an application changes in response to an action sent to the store.
    * It is based on the reduce function in JavaScript, where a single value is calculated from multiple values after a callback function has been carried out.
    * Reducers take the previous state of the app and return a new state based on the action passed to it.

    Store in Redux
    * The store holds the application state. It is highly recommended to keep only one store in any Redux application. You can access the state stored, update the state, and register or unregister listeners via helper methods.
    * Actions performed on the state always return a new state. Thus, the state is very easy and predictable.

8.  What is middleware in Redux
    https://redux.js.org/understanding/history-and-design/middleware
    https://www.geeksforgeeks.org/what-is-the-use-of-middleware-redux-thunk/
    * Redux allows developers to intercept all actions dispatched from components before they are passed to the reducer function. This interception is done via middlewares.
    * Building on the example Login component discussed in the last section, we might want to sanitize the user’s input before it reaches our store for further processing. This can be achieved via Redux middleware.
    * Technically, middlewares are functions that call the next method received in an argument after processing the current action. These are called after every dispatch.

9. Explain data flow in Redux
    https://redux.js.org/tutorials/fundamentals/part-2-concepts-data-flow
    https://www.tutorialspoint.com/redux/redux_data_flow.htm#:~:text=Redux%20follows%20the%20unidirectional%20data,the%20state%20of%20your%20application.

10. What is Redux-Thunk
    - https://www.geeksforgeeks.org/what-is-the-use-of-middleware-redux-thunk/

    - Redux supports middleware, and middleware functions run between 
        dispatching an action and the moment it reaches the reducer. 
    - Redux middlewares can be used for logging, routing, asynchronous actions, etc.

 
11. What is Redux-Saga, Difference between
Redux-thunk and Redux-saga
   https://www.loginradius.com/blog/engineering/introduction-to-redux-saga/#:~:text=Redux%20Saga%20is%20a%20middleware,also%20known%20as%20side%20effects.
   * Redux Saga is a middleware library used to allow a Redux store to interact with resources outside of itself asynchronously. 
   * This includes making HTTP requests to external services, accessing browser storage, and executing I/O operations. These operations are also known as side effects

   * if you are working on a small or a medium scale project, you can choose Redux-Thunk. It will work like a charm. But on the other hand, for bigger projects, Redux-Thunk may sometimes get you in trouble, as it can be hard to scale if your side effect or asynchronous logic increases, whereas in the case of Redux-Saga, it comes power-packed with some amazing things such as concurrent side effects, canceling side effects, debouncing and is easy to scale.

12. Difference between class component and function component
    https://www.geeksforgeeks.org/differences-between-functional-components-and-class-components-in-react/

    FC
    *  A functional component is just a plain JavaScript pure function that accepts props as an argument and returns a React element(JSX).   
    * There is no render method used in functional components.
    * Also known as Stateless components as they simply accept data and display them in some form, that they are mainly responsible for rendering UI.
    * React lifecycle methods (for example, componentDidMount) cannot be used in functional components.
    * Hooks can be easily used in functional components to make them Stateful.
    * Constructors are not used.

    CC
    *  A class component requires you to extend from React. Component and create a render function which returns a React element.
    *  It must have the render() method returning JSX (which is syntactically similar to HTML)
    *  Class component is instantiated and different life cycle method is kept alive and being run and invoked depending on phase of class component.
    *   Also known as Stateful components because they implement logic and state.
    * React lifecycle methods can be used inside class components (for example, componentDidMount).
    *  It requires different syntax inside a class component to implement hooks.
    * Constructor are used as it needs to store state. 

13. How can we implement componentWillUnmount in FN comp
    https://www.geeksforgeeks.org/reactjs-componentwillunmount-method/

    * The componentWillUnmount() method allows us to execute the React code when the component gets destroyed or unmounted from the DOM (Document Object Model). This method is called during the Unmounting phase of the React Life-cycle i.e before the component gets unmounted.
    * All the cleanups such as invalidating timers, canceling network requests, or cleaning up any subscriptions that were created in componentDidMount() should be coded in the componentWillUnmount() method block.
    * Never call setState() in componentWillUnmount() method

14. useEffect,UseState,useMemo.useCallback hooks in
Details
    https://www.w3schools.com/react/react_usememo.asp#:~:text=The%20useMemo%20Hook%20only%20runs,useCallback%20returns%20a%20memoized%20function.
    https://www.w3schools.com/react/react_usecallback.asp
    https://www.geeksforgeeks.org/when-to-use-usecallback-usememo-and-useeffect/

   * The useMemo and useCallback Hooks are similar. The main difference is that useMemo returns a memoized value and useCallback returns a memoized function. 

   * One reason to use useCallback is to prevent a component from re-rendering unless its props have changed.

15. Explain lifecycle method in React js

    https://www.w3schools.com/react/react_lifecycle.asp#:~:text=Lifecycle%20of%20Components,Mounting%2C%20Updating%2C%20and%20Unmounting.
    https://www.geeksforgeeks.org/reactjs-lifecycle-components/

16. What is difference between export default and export
in React js
    https://www.geeksforgeeks.org/what-is-export-default-in-javascript/
    https://medium.com/@etherealm/named-export-vs-default-export-in-es6-affb483a0910

17. What is portal in React js
    https://www.geeksforgeeks.org/reactjs-hooks-complete-reference/
    https://reactjs.org/docs/portals.html#:~:text=Portals%20provide%20a%20first%2Dclass,element%2C%20string%2C%20or%20fragment.
    https://www.javatpoint.com/react-portals

18. What is reconciliation in React js
    https://www.geeksforgeeks.org/reactjs-reconciliation/
    https://css-tricks.com/how-react-reconciliation-works/#:~:text=Reconciliation%20is%20the%20process%20through,new%20state%20of%20the%20component.
    https://reactjs.org/docs/reconciliation.html
    * Reconciliation is the process through which React updates the DOM. When a component’s state changes, React has to calculate if it is necessary to update the DOM. It does this by creating a virtual DOM and comparing it with the current DOM. In this context, the virtual DOM will contain the new state of the component.

19. What is useRef in React js
    https://www.w3schools.com/react/react_useref.asp#:~:text=The%20useRef%20Hook%20allows%20you,access%20a%20DOM%20element%20directly.
    https://www.geeksforgeeks.org/react-js-useref-hook/

20. What is server side render in React js
    https://asperbrothers.com/blog/server-side-rendering-in-react/#:~:text=What%20is%20Server%2DSide%20Rendering,with%20all%20the%20static%20elements.
    https://flaviocopes.com/react-server-side-rendering/

21. What is useStrict in React js
    https://reactjs.org/docs/strict-mode.html
    https://www.geeksforgeeks.org/what-is-strictmode-in-react/
    
    StrictMode currently helps with:
    * Identifying unsafe lifecycles 
     - certain legacy lifecycle methods are unsafe for use in async React applications. However, if your application uses third party libraries, it can be difficult to ensure that these lifecycles aren’t being used. Fortunately, strict mode can help with this!

     - When strict mode is enabled, React compiles a list of all class components using the unsafe lifecycles, and logs a warning message with information about these components, like so:
     - Addressing the issues identified by strict mode now will make it easier for you to take advantage of concurrent rendering in future releases of React.
    * Warning about legacy string ref API usage
     - 
    * Warning about deprecated findDOMNode usage
    * Detecting unexpected side effects
     - The render phase determines what changes need to be made to e.g. the DOM. During this phase, React calls render and then compares the result to the previous render.
     - The commit phase is when React applies any changes. (In the case of React DOM, this is when React inserts, updates, and removes DOM nodes.) React also calls lifecycle s like componentDidMount and componentDidUpdate during this phase.
    * Detecting legacy context API
    * Ensuring reusable state

22. What is fragment in React js
    https://reactjs.org/docs/fragments.html
    https://www.geeksforgeeks.org/reactjs-fragments/
    * A common pattern in React is for a component to return multiple elements. Fragments let you group a list of children without adding extra nodes to the DOM.

23. What is react router in React js
    https://www.geeksforgeeks.org/reactjs-router/#:~:text=React%20Router%20is%20a%20standard,in%20sync%20with%20the%20URL.
    https://v5.reactrouter.com/web/guides/quick-start
    https://www.w3schools.com/react/react_router.asp

24. What is node module in React js
    https://www.geeksforgeeks.org/node-js-modules/#:~:text=06%20Dec%2C%202021-,In%20Node.,collection%20of%20multiples%20files%2Ffolders.

25. What is the default localhost server port in react js. how can we change the local server port
    https://www.geeksforgeeks.org/how-to-specify-a-port-to-run-a-create-react-app-based-project/#:~:text=When%20we%20create%20a%20new,app%20from%20the%20localhost%3A3000.
    https://tech.amikelive.com/node-830/reactjs-changing-default-port-3000-in-create-react-app/

26. What is high order component in React js
    https://www.geeksforgeeks.org/react-js-higher-order-components/
    https://reactjs.org/docs/higher-order-components.html#:~:text=A%20higher%2Dorder%20component%20(HOC,and%20returns%20a%20new%20component.
    * a higher-order component is a function that takes a component and returns a new component.
    * Higher-order components or HOC is the advanced method of reusing the component functionality logic. It simply takes the original component and returns the enhanced component.
    * const EnhancedComponent = higherOrderComponent(OriginalComponent);

    Reason to use Higher-Order component:
    * Easy to handle
    * Get rid of copying the same logic in every component
    * Makes code more readable

27. What is pure component in React js
    https://www.geeksforgeeks.org/reactjs-pure-components/
    * Generally, In ReactJS, we use shouldComponentUpdate() Lifecycle method to customize the default behavior and implement it when the React component should re-render or update itself. Now, ReactJS has provided us a Pure Component. If we extend a class with Pure Component, there is no need for shouldComponentUpdate() Lifecycle Method. ReactJS Pure Component Class compares current state and props with new props and states to decide whether the React component should re-render itself or  Not.
    * In simple words, If the previous value of state or props and the new value of state or props is the same, the component will not re-render itself. Since Pure Components restricts the re-rendering when there is no use of re-rendering of the component. Pure Components are Class Components which extends React.PureComponent. 

28. What is difference state and props in React js
    https://www.geeksforgeeks.org/what-are-the-differences-between-props-and-state/
    https://www.javatpoint.com/react-state-vs-props
    * Props: Props are known as properties it can be used to pass data from one component to another. Props cannot be modified, read-only, and Immutable.
    * State: The state represents parts of an Application that can change. Each component can have its State. The state is Mutable and It is local to the component only.

29. How to optimize React js app

    https://blog.logrocket.com/optimizing-performance-react-application/
    https://www.codementor.io/blog/react-optimization-5wiwjnf9hj
    https://reactjs.org/docs/optimizing-performance.html
    1. Keeping component state local where necessary
    2. Memoizing React components to prevent unnecessary re-renders
     - Using React.memo()
     - Using the useCallback Hook
     - Using the useMemo Hook
    3. Code-splitting in React using dynamic import()
    4. Windowing or list virtualization in React applications
    5. Lazy loading images in React
    1. Using Immutable Data Structures
    2. Function/Stateless Components and React.PureComponent
    3. Multiple Chunk Files
    4. Using Production Mode Flag in Webpack
    5. Dependency optimization
    6. Use React.Fragments to Avoid Additional HTML Element Wrappers
    7. Avoid Inline Function Definition in the Render Function.
    8. Throttling and Debouncing Event Action in JavaScript
    9. Avoid using Index as Key for map
    10. Avoiding Props in Initial States
    11. Spreading props on DOM elements
    12. Use Reselect in Redux to Avoid Frequent Re-render
    13. Avoid Async Initialization in componentWillMount()
    14. Memoize React Components
    15. CSS Animations Instead of JS Animations
    16. Using a CDN
    17. Using Web Workers for CPU Extensive Tasks
    18. Virtualize Long Lists
    19. Analyzing and Optimizing Your Webpack Bundle Bloat
    20. Consider Server-side Rendering
    21. Enable Gzip Compression on Web Server

30. What is difference between React js and Angular js
    https://www.geeksforgeeks.org/difference-between-react-js-and-angular-js/
    https://www.interviewbit.com/blog/angular-vs-react/#:~:text=React%20is%20a%20library%2C%20but,React%20works%20a%20bit%20faster).

31. What is prop drilling in React js how to overcome it
    geeksforgeeks.org/what-is-prop-drilling-and-how-to-avoid-it/#:~:text=Anyone%20who%20has%20worked%20in,sent%20from%20Parent%20to%20ChildC.

32. What is context api in React js
    https://reactjs.org/docs/context.html
    https://www.loginradius.com/blog/engineering/react-context-api/#:~:text=What%20is%20Context%20API%3F,to%20parent%2C%20and%20so%20on.

33. What is super, constructor , render function in React js
    https://www.geeksforgeeks.org/explain-the-purpose-of-render-in-reactjs/
    https://www.geeksforgeeks.org/what-is-the-use-of-superprops/
    https://www.geeksforgeeks.org/react-js-constructor-method/
    https://www.w3schools.com/react/react_render.asp#:~:text=The%20Render%20Function,inside%20the%20specified%20HTML%20element.
    *  super(props) - allows accessing this.props in a Constructor function. In fact, what the super() function does is, calls the constructor of the parent class. 
     - Syntax: There’s nothing complex in using super(props), we just have to call super(props) in the constructor method of our child class component
     * A constructor is a method that is called automatically when we created an object from that class. It can manage initial initialization tasks such as defaulting certain object properties or sanity testing the arguments passed in. Simply placed, the constructor is a method that helps in the creation of objects. 


34. React 18 features
    https://www.freecodecamp.org/news/react-18-new-features/

35. useReducer hook
    - https://www.w3schools.com/react/react_usereducer.asp

    * The useReducer Hook is similar to the useState Hook.
    * It allows for custom state logic.

    * Syntax : useReducer(<reducer>, <initialState>)
        - The reducer function contains your custom state logic and the initialState can be a simple value but generally will contain an object.
        - The useReducer Hook returns the current state and a dispatch method.

36. What is JSX? How is it different from HTML?
https://www.freecodecamp.org/news/html-vs-jsx-whats-the-difference/#:~:text=HTML%20is%20a%20very%20important,a%20syntactic%20sugar%20for%20React.