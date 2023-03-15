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
### Number Data Types
Racket provides several built-in data types for working with numbers, including integers, floats, and complex numbers. Here are some examples of how to use these data types in Racket:

```rkt
(define a 42)         ; integer
(define b 3.14)       ; float
(define c 1+2i)       ; complex number

(+ a 1)               ; 43
(- b 0.14)            ; 3.0
(* c 2)               ; 2+4i
(/ a 3)               ; 14/3
```
In Racket, integers are represented using the integer data type, floats are represented using the float data type, and complex numbers are represented using the complex data type. Basic arithmetic operations, such as addition (+), subtraction (-), multiplication (*), and division (/), can be performed on these data types using the standard mathematical operators.

### String Data Types
Racket provides a built-in string data type for working with strings. Here are some examples of how to use the string data type in Racket:

```rkt
(define name "Alice") ; string
(define greeting (string-append "Hello, " name)) ; string

(string-length name)  ; 5
(string-ref name 1)   ; #\l
(string-append "Hi, " name "!") ; "Hi, Alice!"
```
In Racket, strings are represented using the string data type. The string-length function returns the length of a string, and the string-ref function returns the character at a given position in the string. The string-append function can be used to concatenate two or more strings together.

### Boolean Data Types and Comparison Operators
Racket provides a built-in boolean data type for working with boolean values. Boolean values can have one of two possible values: #t (true) or #f (false). Racket also provides several comparison operators for comparing values, including =, <, >, <=, and >=. Here are some examples of how to use boolean data types and comparison operators in Racket:

```rkt
(define a 5)
(define b 7)

(< a b)      ; #t
(> a b)      ; #f
(= a 5)      ; #t
(<= a b)     ; #t
(>= b 10)    ; #f
```
In Racket, comparison operators return a boolean value indicating whether the comparison is true or false.

### List Data Types
Racket provides a built-in list data type for working with lists. Lists can contain any combination of data types, including other lists. Here are some examples of how to use lists in Racket:

```rkt
(define numbers (list 1 2 3 4 5))   ; list of integers
(define names (list "Alice" "Bob" "Charlie"))   ; list of strings

(car numbers)          ; 1
(cdr numbers)          ; '(2 3 4 5)
(cons 0 numbers)       ; '(0 1 2 3 4 5)
(length names)         ; 3
(append numbers names) ; '(1 2 3 4 5 "Alice" "Bob" "Charlie")
```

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
