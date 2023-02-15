## Syntax and Semantics
JavaScript is a high-level, dynamic, weakly typed, and interpreted language. It is widely used for developing web applications and is the primary scripting language for web browsers. It has syntax with curly braces and semicolons to terminate statements. It supports variables, operators, control structures, functions, and objects.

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

### keywords

const, var, and let are keywords used in JavaScript to declare variables. They differ in their scope and mutability.

var: This keyword has been used to declare variables in JavaScript for a long time, but it has some quirks that can cause issues. The main issue is that var has function scope, which means that a variable declared with var inside a function is only accessible inside that function. Additionally, var allows for redeclaration and can be hoisted, which can lead to unexpected behavior. It's generally recommended to use let or const instead of var.

let: Introduced in ES6, let allows for block scope, which means that a variable declared with let inside a block (e.g. inside an if statement or loop) is only accessible inside that block. This can help prevent unintended variable reuse or modification. Additionally, let does not allow for redeclaration within the same scope, which can help catch errors early.

const: Also introduced in ES6, const is similar to let in that it allows for block scope and does not allow for redeclaration within the same scope. However, const also has the added feature of being a constant - once a value is assigned to a variable declared with const, it cannot be reassigned. This can be useful for values that should never change, such as mathematical constants or configuration settings.

## Data Structures and Libraries
JavaScript has built-in data types such as numbers, strings, booleans, arrays, and objects. It also has a standard library that provides various methods for manipulating these types. For example, the Array object has methods for sorting, filtering, and mapping.

There are also many third-party libraries and frameworks available for JavaScript, such as React, Angular, and jQuery. These libraries provide additional functionality and make it easier to develop complex web applications.

## Supported Paradigms
JavaScript is a multi-paradigm language that supports object-oriented, functional, and imperative programming. It supports prototypal inheritance and dynamic typing. It also has features for functional programming, such as higher-order functions, anonymous functions, and closures.

## Under the Hood
JavaScript is an interpreted language, which means that the code is executed directly by the browser or a JavaScript engine. The JavaScript engine parses the code, compiles it into byte code, and executes it.

JavaScript has a garbage collector that automatically manages memory allocation and deallocation. It uses a mark-and-sweep algorithm to identify and remove unused objects.

JavaScript can also interact with other languages through its ability to make HTTP requests and manipulate the Document Object Model (DOM) of an HTML document.

## Summary
JavaScript is a versatile language that can be used for a variety of purposes, including web development, server-side scripting, and desktop application development. It supports multiple programming paradigms and has a wide range of libraries and frameworks available. JavaScript is an essential language for anyone interested in web development.

## References
[Mozilla Developer Network](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[W3Schools](https://www.w3schools.com/js/)


## DataTypes

### Variables

### Arrays

### Dictionaries

### Tuples

## Control Flow 

### If-Else

### Loops

### Functions

## Input/Output

### File Input

### File Output

### Command Line Input

### Command Line Output

### String formatting

### Operators

### Datatypes

### Control Flow

### Input/Output
