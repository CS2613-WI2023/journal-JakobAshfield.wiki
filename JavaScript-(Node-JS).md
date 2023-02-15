## Syntax and Semantics
![you may laugh now](https://programmercave0.github.io/blog/2019/12/26/Best-Memes-on-Javascript)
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
![laugh now!](data:image/jpeg;base64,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)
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
n JavaScript, the map data type is a collection of key-value pairs where each key can be of any type. It allows you to store and retrieve data based on the keys associated with it. One of the main advantages of using a map is that it provides fast access to its elements, as it uses a hash table internally for storing key-value pairs.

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

### Object-Oriented Programming

### Functional Programming

### Imperative Programming

## Under the Hood
JavaScript is an interpreted language, which means that the code is executed directly by the browser or a JavaScript engine. The JavaScript engine parses the code, compiles it into byte code, and executes it.

JavaScript can also interact with other languages through its ability to make HTTP requests and manipulate the Document Object Model (DOM) of an HTML document.

## Summary/Thoughts
JavaScript is a versatile language that can be used for a variety of purposes, including web development, server-side scripting, and desktop application development. It supports multiple programming paradigms and has a wide range of libraries and frameworks available. JavaScript is an essential language for anyone interested in web development.

## References
[Mozilla Developer Network](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[W3Schools](https://www.w3schools.com/js/)
[Axios](https://axios-http.com/docs/intro)
