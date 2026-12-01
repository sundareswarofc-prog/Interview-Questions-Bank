# Self Intro

 Hi, I'm Muthukumar. I've around one plus years of experience in software development.
Basically, I'm react native developer. I've worked on two different projects in react-native.
apart from the react native I've familiar in react, node js with mongo as well as postrgres db.
In my free time I learn some new things or unaware concepts about react, react-native and nodejs.
In holidays and leave days my hobbies are playing cricket and watching movies.

# JavaScript Interview Questions:
--------------------------------

js sync
how to handle async

generator function and syntax
self invoke function and syntax
call by value and ref


What is Javascript?

     Javascript is a high level interpreted programming language it's used to make a web pages interactivity. 
It's runs on client side and allows dynamic content and interactive webpages.

What is hoisting in Js?

     Hoisting is a javascript behaviour where variable and functions can be used before declaration.
The Hoisting are moved to top of their containing scope during the compilation phase. 

What are the different data types in Js?

    Primitive data types     : String, Number, Boolean, null, undefined, and symbols. 
    Non-Primitive data types : Array and Objects.

What is Closure in Js?

    A closure gives you access to an outer function's scope from an inner function.

What is IIFE in Js?

   An Immediately Invoked Function ( known as IIFE and pronounced as IIFY) is a function that runs when
it is defined.

What are the difference between Shallow Copy and Deep copy?

 * Shallow copy:
       It means that only the first level of the object is copied. Deeper levels are referenced.
 * Deep copy   :
       It means that all level of object is copied. It is a true copy of object and it's create a new reference or address.
     
What is Call by value and call by reference in Js?

 * Call by value:
      Call by value where 2 variables become the same by copying the value but in 2 separate memory allocation. 
 * Call by reference:
      When a variable's reference or address and not its vaue. It's only applicable for non primitive values like array and obj.
    
What is Currying in Js?

    Currying is a function that takes multiple arguments into a sequence
of functions that each takes a single argument.

What is generator function in js?
  the generator function is special function in js. we can pause and resume the execution using the yield keyword in this function.

  function* gen(){
    yield 'red';
    yield 'blue';
  }

  const func = gen()
  func.next() -- 'red'
  func.next() -- 'blue'

What is ECMA script?
   ECMA script is javascript standard. It is a second major version update in js. In that ES6 newer version of js was introduced in 2015. 

ES6 features -> let, const, arrow func, spread, rest, string template, string methods, promise, Set, Map, import, and exports.
ES7 features -> Array includes.
ES8 features -> Object.entries, Object.values, async/await.

What are the difference between arrow and normal functions.
   Normal Function:
      In this function must we use in function keyword.
 If you return one line value means must you write the three line code and must use return keyword.
 This is a self-reference.
   Arrow function:
      In this function don't need to use function keyword. It is used to reduce the code and user readable.
It have a immediate return. this is non-reference.

What is promise, callback, async, and await in js?

Promise:
   It is used to handle the asynchronous operations. Like If you get the data from the end point means 
you get a some delay from server side at that time we use promise.

Callback:
   A callback function, also known as a higher-order function, is a function that is passed as an argument to another function 
and is executed within that function. Using callback function to you can control the asynchoronus operations.

Async/Await:
   It is also used to handle the asynchronous operations.It avoids the need for nested callbacks or chaining. 
you can write asynchronous code that appears sequential and easier to understand, 
improving the readability and maintainability of your code.

What is call, apply, and bind method in js?

Call  :
  The call method is used to invoke the function and set the value explicitly. It allows to pass the argument as comma separated.
Apply :
  The apply method is aslo used to invoke the function and set the value explicitly. It allows to pass the argument as an array.
Bind  :
  Bind creates a new function with the bound context and optional arguments, but it does not immediately invoke the function.

What is temporal Dead Zone?

  A temporal dead zone (TDZ) is the block where a variable is inaccessible until the variable will initializes it with a value.

What is coercion in js?

  It is a process of the convertion one datatype to another. Its have two data type conversation
   1. Implicit type convertion.
   2. Explicit type convertion.

What is BOM?

 The Browser Object Model (BOM) in JavaScript includes the properties and methods for JavaScript to interact with the web browser.
BOM provides you with a window objects, for example, to show width and height, navigator, history, and location.

What is spread and rest?

Spread:
  Spread is used to we can spread an array and objects into another array or objects.0
Rest :
  Rest is used to we can get the rest of the elements on an array and objects. 
For example: If you want the first 2 elements in an array or object means a reminder all elements we can get
one variable that's called the rest operator.

What is higer order function in js?
    A higher order function is a function that takes one or more functions as arguments, or returns a function as its result. 
There are several different types of higher order functions like map and reduce.

What is map, filter, forEach and reduce?

map:
  Creates a new array and we can modify the each element of the original array.
filter:
  Creates a new array with elements that pass a given condition or predicate function.
forEach: 
  Iterates over the array and performs an operation on each element, typically for side effects and not for creating a new array.
reduce:
  It is used to we can reduce more than elements into single value. 

What is use of json.stringify and json parse() method in Javascript?

JSON.stringify() is used to convert a JavaScript object or value into a JSON-formatted string.
JSON.parse() is used to parse a JSON-formatted string and convert it back into a JavaScript object or value.

What is named and anonymous function in js?

Named Functions:
    A named function is a function that is defined with a name identifier.
The function can be referred to using this name throughout the code.
Anonymous Functions:
   An anonymous function is a function that is defined without a name. Instead of having a specific name, 
anonymous functions are typically assigned to variables or used as arguments to other functions.

What is Null and Undefined in js?

Null:
  We going to set empty value in variable means that time we can use Null.
It means that the variable is explicitly set to nothing.
Undefined:
  We declare the variable without initialize means that variable will be undefined.

What is throttling and debouncing in js?

Throttling:
   It means for example : we going to search something means that time what we typed in search box like 'data'
means 4 times Its called whenever we typed a one characted at all time its called. This is throttling.
  eg:(setInterval)
Debouncing:
   It means for example : we going to search something means that time what we typed in search box like 'data'
means after 3 or 4 seconds its called one time then whenever we typed after 3 seconds its called. this is debouncing.
  eg:(setTimeout)

What is use strict in js?
   When we use "use strict" that time JavaScript that enables a strict mode of code execution.
This helps in avoiding common programming errors, making the code more secure, and enhancing overall code quality.


