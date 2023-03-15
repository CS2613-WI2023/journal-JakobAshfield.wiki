## Intro
Racket is dynamically typed programming language. This makes Racket a versatile language, but also increases the risk of bugs and errors. Some developers find its syntax to be convoluted and unintuitive. Racket is a dialect of the Lisp programming language, which means that it relies heavily on parentheses and can be difficult for newcomers to learn while also making code unreadable to those who are not familiar. Despite its challenges, Racket is a powerful language that can be used for a wide range of tasks, from web development to scientific computing.

![Intro image](https://racket-lang.org/logo-and-text-1-2.png)

## Syntax and Semantics

Racket is a functional programming language that has a clear and consistent syntax and semantics.

### Operators
In Racket, an operator is a symbol that represents a built-in function or a user-defined function. Some common operators in Racket include +, -, *, /, eq?, equal?, eqv?, and not. Operators can be used to perform arithmetic operations, comparisons, and logical operations.

#### Arithmetic Operators
Racket supports the basic arithmetic operators such as +, -, *, and /. These operators work as expected with numbers in Racket.

```rkt
(+ 1 2 3) ; Returns 6
(- 5 3)   ; Returns 2
(* 2 3)   ; Returns 6
(/ 10 2)  ; Returns 5
```
#### Assignment Operators
In Racket, the define keyword is used to assign values to variables. For example:

```rkt
(define x 10)
```
The set! keyword is used to change the value of an existing variable. For example:

```rkt
(set! x 20)
```
### Keywords
In addition to the define and set! keywords, Racket has several other keywords that are used to control program flow and perform other tasks. Some of the most common keywords in Racket include:

if: used to execute code based on a condition
cond: used to evaluate multiple conditions
and and or: used for logical operations
lambda: used to define anonymous functions
Here are some examples of how these keywords are used:

```rkt
; Example using 'if'
(define (is-positive x)
  (if (> x 0)
      #t
      #f))

(is-positive 10) ; Returns #t
(is-positive -5) ; Returns #f

; Example using 'cond'
(define (get-grade percentage)
  (cond ((>= percentage 90) "A")
        ((>= percentage 80) "B")
        ((>= percentage 70) "C")
        ((>= percentage 60) "D")
        (else "F")))

(get-grade 85) ; Returns "B"

; Example using 'and' and 'or'
(define (is-even-and-positive x)
  (and (> x 0) (even? x)))

(is-even-and-positive 4)  ; Returns #t
(is-even-and-positive -4) ; Returns #f

; Example using 'lambda'
(define add-two (lambda (x) (+ x 2)))

(add-two 3) ; Returns 5
```

### File I/O
In Racket, the open-input-file and open-output-file functions can be used to read from and write to files, respectively. Here's an example of how to read a file in Racket:

```rkt
(define input-file (open-input-file "input.txt"))

(let loop ()
  (let ((line (read-line input-file)))
    (if (eof-object? line)
        (close-input-port input-file)
        (begin
          (display line)
          (newline)
          (loop)))))
```
This code opens a file named input.txt and reads the contents line by line. The loop function is defined using a let expression to recursively read each line until the end of the file is reached.

To write to a file, you can use the write or display functions along with the open-output-file function. Here's an example of how to write to a file in Racket:

```rkt
(define output-file (open-output-file "output.txt"))

(write "Hello, world!" output-file)
(newline output-file)
(close-output-port output-file)
```
This code opens a file named output.txt and writes the string "Hello, world!" to the file. The newline function is used to add a new line after the string, and the close-output-port function is used to close the file.

### String Formatting
In Racket, you can format strings using the format function. The format function uses a format string that contains placeholders for values to be substituted into the string. Here's an example of how to use the format function in Racket:

```rkt
(define name "Alice")
(define age 30)

(format "My name is ~a and I am ~a years old." name age)
```
This code defines a variable name with the value "Alice" and a variable age with the value 30. The format function is used to format a string that includes the values of these variables using placeholders ~a. The output of this code would be the string "My name is Alice and I am 30 years old."

### Loops and Recursion
Racket provides several ways to implement loops and recursion. The for loop can be used to iterate over a range of values, like this:

```rkt
(for ([i (in-range 10)])
  (displayln i))
```
This code uses the for loop to iterate over the range of values from 0 to 9 and print each value to the console using the displayln function.

Recursion is a common technique used in functional programming to solve problems by breaking them down into smaller sub-problems. Here's an example of a recursive function in Racket that calculates the factorial of a number:

```rkt
(define (factorial n)
  (if (= n 0)
      1
      (* n (factorial (- n 1)))))

(factorial 5) ; Returns 120
```
This code defines a function factorial that takes a number n as input and recursively calculates the factorial of n. The function returns 1 when n is 0, and otherwise multiplies n by the factorial of n - 1. The output of this code would be the value 120, which is the factorial of 5.

## Data Structures and Libraries
JavaScript has built-in (primitive) data types such as numbers, strings, booleans, arrays, and objects. It also has a standard library that provides various methods for manipulating these types. For example, the Array object has methods for sorting, filtering, and mapping.

There are also many libraries and frameworks available for JavaScript, such as Node Js, React, Angular, and jQuery. These libraries provide additional functionality and make it easier to develop complex web applications. I'm not going to go into frameworks as we only used Node Js.

### Number Data Type:
Numbers can be integers or floating-point values. Basic math operations can be performed on numbers.
For Example:
```javascript
let x = 5;
let y = 3.14;
```

### String Data Type:
Strings are used to represent text in JavaScript. They are enclosed in single, double quotes, and back ticks. Various string manipulation functions and operators are available to work with strings.
For Example:
```javascript
let name = "John Smith";
let name2 = 'John Smith';
let name3 = `John Smith`;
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
Arrays are used to store collections of data in JavaScript. They can contain values of any data type and can be accessed using index. Various array manipulation functions and methods are available to work with arrays.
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
JavaScript is a multi-paradigm language that supports object-oriented, functional, and ansynchronous (and more prob). It also has a few features for functional programming.

### Asynchronous Programming
Asynchronous programming is a programming technique that allows multiple tasks to run simultaneously without waiting for each other to complete. This is done using asynchronous callbacks or promises. It is commonly used in web development to improve the performance of web applications.

### Object-Oriented Programming
OOP is a programming paradigm that revolves around objects. Objects have properties and methods that define their behaviour. OOP allows you to create modular and reusable code.

### Functional Programming
Functional programming is a programming paradigm that focuses on using functions to solve problems. It emphasizes higher-order functions. It is commonly used for data processing and analysis.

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

### Programming paradigms
[Mozilla](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Introducing)

[W3](https://www.w3schools.com/js/js_asynchronous.asp)

[FreeCodeCamp](https://www.freecodecamp.org/news/how-javascript-implements-oop/#:~:text=a%20style%20of%20Object%2Doriented,is%20a%20prototype%2Dbased%20langauge.)

[OpenSource.com](https://opensource.com/article/17/6/functional-javascript)

![LAUGH!!!](https://devs.lol/uploads/2022/06/meme-dev-humor-you-cant-learn-javascript-in-30-days-295.jpg)

***
