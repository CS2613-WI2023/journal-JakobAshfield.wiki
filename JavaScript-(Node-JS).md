## Intro
JavaScript is a popular programming language that is widely used for creating dynamic and interactive websites. It is a scripting language that is executed by web browsers. JavaScript is a versatile language that can be used for a wide range of tasks. It is an essential skill for web developers and is a great language for beginners to learn due to its ease of use and flexibility.

<p align="center">
 ![Intro image](https://www.iplocation.net/assets/images/blog/featured/javascript.jpg)
p>

## Syntax and Semantics

![you may laugh now](https://programmercave0.github.io/assets/JS-Memes/jsmeme.jpg)

JavaScript has similar syntax rules to Java. It is widely used for developing web applications and is the primary scripting language for web browsers. It has syntax with curly braces and semicolons to terminate statements. It supports variables, operators, control structures, functions, and objects.

### Operators
Operators are symbols or keywords that perform certain operations on values. JavaScript has several types of operators, including arithmetic, assignment, and logic operators.

#### Arithmetic Operators
Arithmetic operators are used to perform basic math operations on numeric values. Some of the most common arithmetic operators in JavaScript are:

Addition: +
Subtraction: -
Multiplication: *
Division: /
Modulus: %
For example:
```javascript
let x = 5;
let y = 2;

console.log(x + y); // Output: 7
console.log(x - y); // Output: 3
console.log(x * y); // Output: 10
console.log(x / y); // Output: 2.5
console.log(x % y); // Output: 1
```
Assignment Operators
Assignment operators are used to assign values to variables. Some of the most common assignment operators in JavaScript are:

Assignment: =
Addition assignment: +=
Subtraction assignment: -=
Multiplication assignment: *=
Division assignment: /=
For example:

```javascript
let x = 5;
x += 2; // Same as x = x + 2

console.log(x); // Output: 7
```
Logical Operators
Logical operators are used to perform logical operations on values. Some of the most common logical operators in JavaScript are:

AND: &&
OR: ||
NOT: !
For example:

```javascript
let x = 5;
let y = 2;

console.log(x > 3 && y < 5); // Output: true
console.log(x < 3 || y > 5); // Output: false
console.log(!(x > 3)); // Output: false
```

### Keywords

const, var, and let are keywords used in JavaScript to declare variables. They differ in their scope and mutability.

var: This keyword has been used to declare variables in JavaScript for a long time, but it has some quirks that can cause issues. The main issue is that var has function scope, which means that a variable declared with var inside a function is only accessible inside that function. Additionally, var allows for redeclaration and can be hoisted, which can lead to unexpected behavior. It's generally recommended to use let or const instead of var.

let: Introduced in ES6, let allows for block scope, which means that a variable declared with let inside a block (e.g. inside an if statement or loop) is only accessible inside that block. This can help prevent unintended variable reuse or modification. Additionally, let does not allow for redeclaration within the same scope, which can help catch errors early.

const: Also introduced in ES6, const is similar to let in that it allows for block scope and does not allow for redeclaration within the same scope. However, const also has the added feature of being a constant - once a value is assigned to a variable declared with const, it cannot be reassigned. This can be useful for values that should never change, such as mathematical constants or configuration settings.

### File I/O
File I/O uses a module called fs for file handling. Methods
* fs.writeFile(): This method is used to write data to a file. It creates a new file if it does not exist, and overwrites the file if it already exists.
* fs.appendFile(): This method is used to append data to a file. It adds new data to the end of the existing file.
* fs.readFile(): This method is used to read data from a file.
* fs.rename(): This method is used to rename a file or move a file to a new location.
* fs.open(): This method is used to open a file in a specific mode.

### String formatting
"", '', and \`\` are used for strings in JavaScript, although, \`\` allows for better user formatting and allows ${variable} to write a variable into a string.

### Other
* console.log('string') is used to print values to the terminal
* when creating Objects you use the constructor() function

## Data Structures and Libraries
JavaScript has built-in data types such as numbers, strings, booleans, arrays, and objects. It also has a standard library that provides various methods for manipulating these types. For example, the Array object has methods for sorting, filtering, and mapping.

There are also many third-party libraries and frameworks available for JavaScript, such as React, Angular, and jQuery. These libraries provide additional functionality and make it easier to develop complex web applications.

### Number Data Type:
Numbers are used to represent numerical values in JavaScript. They can be integers or floating-point values. Basic mathematical operations such as addition, subtraction, multiplication, and division can be performed on numbers.
For Example:
```javascript
let x = 5;
let y = 3.14;
```

### String Data Type:
Strings are used to represent text in JavaScript. They are enclosed in single or double quotes. Various string manipulation functions and operators are available to work with strings.
For Example:
```javascript
let name = "John Smith";
```

### Boolean Data Type:
Booleans are used to represent true/false values in JavaScript. They are often used in conditional statements to control the flow of a program.
For Example:
```javascript
let isStudent = true;
```

### Boolean comparison
![laugh now!](https://www.freecodecamp.org/news/content/images/2019/07/panel-1-1.png)

Boolean comparison using **==** and **===** are a it special in js. **==** is a loose equality, which does datatype conversion before comparison, allowing "0" == 0 or 0 == [] to be true. **===** does not to type conversion.

### Array Data Type:
Arrays are used to store collections of data in JavaScript. They can contain values of any data type and can be accessed using an index. Various array manipulation functions and methods are available to work with arrays.
For Example:
```javascript
let numbers = [1, 2, 3, 4, 5];
```

### Object Data Type:
Objects are used to represent complex data structures in JavaScript, Similar to Java and Python OOP. They consist of key-value pairs and can contain other objects, arrays, and functions. Objects are commonly used to represent real-world entities such as people, products, and events.
Classes in javascript are are templates for objects.
For Example:
```javascript
let person = {
name: "John Smith",
age: 30,
address: {
street: "123 Main St",
city: "Anytown",
state: "CA"
}
};
```

### Map Data Type:
JavaScript, the map data type is a collection of key-value pairs where each key can be of any type. It allows you to store and retrieve data based on the keys associated with it. One of the main advantages of using a map is that it provides fast access to its elements, as it uses a hash table internally for storing key-value pairs.

Here's an example code snippet that demonstrates how to create a map and perform basic operations on it:

```javascript
// Creating a new Map object
let myMap = new Map();

// Adding key-value pairs to the map
myMap.set('name', 'John');

//iterating to print
for (let [key, value] of myMap) {
  console.log(key + ' = ' + value);
}
```

### Libraries
Some Libraries I used in the JavaScript assignments are 
* fs: fs library was used for file handling in JS, as described earlier in the journal
* Axios: Axios is a promise-based HTTP for node.js and the browser. Primarily used for:
  * Make XMLHttpRequests from the browser
  * Make [http](http://nodejs.org/api/http.html) requests from node.js
* readline: The readline module provides an interface for reading data from the terminal one line at a time.

## Supported Paradigms
JavaScript is a multi-paradigm language that supports object-oriented, functional, and imperative programming. It also has a few features for functional programming.

### Asynchronous Programming
Asynchronous programming is a programming technique that allows multiple tasks to run concurrently without waiting for each other to complete. This is done using asynchronous callbacks or promises. It is commonly used in web development to improve the performance of web applications.

### Object-Oriented Programming
OOP is a programming paradigm that revolves around objects. Objects have properties and methods that define their behaviour. OOP allows you to create modular and reusable code, as well as encapsulate data and functionality.

### Functional Programming
Functional programming is a programming paradigm that focuses on using functions to solve problems. It emphasizes immutability, pure functions, and higher-order functions. It is commonly used for data processing and analysis.

### Imperative Programming
Imperative Programming: Imperative programming is a programming paradigm that focuses on describing how a program should accomplish a task. It is based on giving the computer a set of commands to execute in order. It is commonly used for low-level programming, such as system programming and device drivers.

## Under the Hood
JavaScript is a scripting language, which means that the code is executed directly by the browser or a JavaScript engine.
JavaScript automatically allocates memory when objects are created and frees it when they are assumed to not used anymore (garbage collection). From my understanding only objects I create are stored in memory and can be accessed, but that is the extent of it.
JavaScript interacts with other languages through HTTP requests.

## Summary/Thoughts
I enjoyed working with one of the worlds most popular languages, in the Node.js Framework. I got to try out a new programming paradigm with asynchronous programming. As well as one of the cooler things I've done in my programming career using the google translate API. It's nice to add a language to my stack, especially if I want to do web dev.

## References
### Intro/Under The Hood
[Mozilla Developer Network](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

[W3Schools](https://www.w3schools.com/js/js_intro.asp)
### Syntax & Semantics
[EloquentJS](https://eloquentjavascript.net)

[W3Schools](https://www.w3schools.com/js/js_syntax.asp)

[FreeCodeCamp](https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference)
### Data Structures & Libraries
[Mozilla Developer Network](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures)

[W3Schools](https://www.w3schools.com/js/js_datatypes.asp)

[JavaScript.info](https://javascript.info/types)

[Node Js](https://nodejs.org/api/fs.html)

[Axios](https://axios-http.com/docs/intro)

[Node Js](https://nodejs.org/api/readline.html)


![LAUGH!!!](https://devs.lol/uploads/2022/06/meme-dev-humor-you-cant-learn-javascript-in-30-days-295.jpg)

***
