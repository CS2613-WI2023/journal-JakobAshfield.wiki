## Intro
Racket is dynamic programming language. This makes Racket a versatile language, but also increases the risk and frequency of bugs and errors. Especially to those who are new to Racket (me). Some developers (me) find its syntax to be torturous and unintuitive. Racket is a dialect of the Lisp programming language, which means that it relies heavily on brackets (parentheses) (double textual pun-intended) and is difficult for newcomers to learn. All the while making code unreadable to those who are not familiar with its syntax. Despite its challenges, Racket is a powerful language that can be used for a wide range of tasks, from web development to scientific computing.

![Intro image](https://racket-lang.org/logo-and-text-1-2.png)

## Syntax and Semantics

### Operators
In Racket, an operator is a symbol that represents a built-in function or a user-defined function. Common operators in Racket include +, -, *, /, eq?, equal?, eqv?, and not. Operators can be used to perform arithmetic operations, comparisons, and logical operations.

#### Arithmetic Operators
Racket supports the basic arithmetic operators such as +, -, *, and /. These operators work as expected with numbers in Racket. Not in there syntax the operator precedes the numbers to be operated on. 2 + 2 = (+ 2 2).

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
(set! x 20);x is now 20 (was 10)
```
### Keywords
In addition to the define and set! keywords, Racket has several other keywords that are used to control program flow. Some common keywords in Racket include:

if: used to execute code based on a condition
cond: used to evaluate multiple conditions
and and or: used for logical operations
lambda: used to define anon functions
Here are some examples of how these keywords are used:

```rkt
; Example using if
(define (is-positive x)
  (if (> x 0)
      #t
      #f))

(is-positive 10) ; Returns #t
(is-positive -5) ; Returns #f

; Example using cond
(define (get-grade percentage)
  (cond ((>= percentage 90) "A")
        ((>= percentage 80) "B")
        ((>= percentage 70) "C")
        ((>= percentage 60) "D")
        (else "F")))

(get-grade 85) ; Returns "B"

; Example using and and or
(define (is-even-and-positive x)
  (and (> x 0) (even? x)))

(is-even-and-positive 4)  ; Returns #t
(is-even-and-positive -4) ; Returns #f

; Example using lambda
(define add-two (lambda (x) (+ x 2)))

(add-two 3) ; Returns 5
```

### File I/O
In Racket, the open-input-file and open-output-file functions can be used to read from and write to files, respectively. Here's an example of how to read a file in Racket:

```rkt
(define input-file (open-input-file "input.txt"))

(let loop ()
  (let ((line (read-line input-file)))
    (if (eof-object? line) ;end of file 
        (close-input-port input-file)
        (begin
          (display line)
          (newline)
          (loop)))))
```
This code opens a file named input.txt and reads the contents line by line. The loop function is defined using a let expression to recursively read each line until the end of the file is reached.

To write to a file, you can use the write or display functions along with the open-output-file function.

### String Formatting
In Racket, you can format strings using the format function. The format function uses a format string that contains placeholders for values to be substituted into the string. Here's an example of how to use the format function in Racket:

```rkt
(define name "Jakob")
(define age 19)

(format "My name is ~a and I am ~a years old." name age)
```
This code defines a variable name with the value "Jakob" and a variable age with the value 19. The output of this code would be the string "My name is Jakob and I am 19 years old." This has some similarities to .format in python.

### Loops and Recursion
Racket provides several ways to implement loops and recursion. The for loop can be used to iterate over a range of values, like this:

```rkt
(for ([i (in-range 10)])
  (println i))
```
This code uses the for loop to iterate over the range of values from 0 to 9 and print each value to the console using the println function.

example of a recursive function in Racket that calculates the factorial of a number:

```rkt
(define (factorial n)
  (if (= n 0)
      1
      (* n (factorial (sub1 n)))));sub1 is equivalent to n--

(factorial 5) ; Returns 120
```
This code defines a function factorial that takes a number n as input and recursively calculates the factorial of n. The function returns 1 when n is 0, The output of this code is 120.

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
In Racket, basic arithmetic operations, such as addition (+), subtraction (-), multiplication (*), and division (/), can be performed on these numeric data types using the operators.

### String Data Types
Racket provides a built-in string data type for working with strings. Here are some examples of how to use the string data type in Racket:

```rkt
(define name "Jakob") ; string
(define greeting (string-append "Hello, " name)) ; string

(string-length name)  ; 5
(string-ref name 1)   ; #\l (second character place)
(string-append "Hi, " name "!") ; "Hi, Jakob!"
```
In Racket, strings are represented using the string data type. The string-length function returns the length of a string, and the string-ref function returns the character at a given position in the string (indexing from 0). The string-append function can be used to concatenate two or more strings together.

### Boolean Data Types and Comparison Operators
Racket provides several comparison operators for comparing values, including =, <, >, <=, and >=. Here are some examples of how to use boolean data types and comparison operators in Racket:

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
Lists can contain any combination of data types, including other lists. Here are some examples of how to use lists in Racket:

```rkt
(define numbers (list 1 2 3 4 5))   ; list of integers
(define names (list "Alice" "Bob" "Charlie"))   ; list of strings

(car numbers)          ; 1
(cdr numbers)          ; '(2 3 4 5)
(cons 0 numbers)       ; '(0 1 2 3 4 5)
(length names)         ; 3
(append numbers names) ; '(1 2 3 4 5 "Alice" "Bob" "Charlie")
```
Car returns the first element of a list, cdr returns the rest of the list, Cons combine two things into a list or pair, length gets list length, append adds two lists.

### Libraries

Racket Library
The Racket library is a large collection of built-in functions and data types that are provided with the Racket programming language. Such as map, filter, and foldl. These functions can be used to perform operations on lists, such as applying a function to each element (map), filtering elements based on a condition (filter), and reducing a list to a single value (ex: summing the digits). The Racket library includes many useful functions for working with data types, as well as functions for interacting with the file system.

Slideshow Library
The Slideshow library is a built-in library for creating slideshows in Racket. The Slideshow library provides a simple and flexible way to create slideshows that can include images, text, and code snippets. Such as shapes.


## Supported Paradigms
### Imperative Programming
In imperative programming, the focus is on describing the steps that the computer should take to solve a problem. 
Racket supports imperative programming through its support for mutable data types and assignment operations, such as set!.


### Functional Programming
In functional programming, the focus is on functions and their relationships to data. 
Racket supports functional programming through its support for higher-order functions, lambda expressions, and closures. 


### Object-Oriented Programming
In object-oriented programming, the focus is on objects and their interactions. Object-oriented programming languages typically use classes to define objects and methods to describe the behaviours of those objects.
Racket supports object-oriented programming through its support for classes, objects, and inheritance.



## Under the Hood
Racket is a programming language that can be compiled or interpreted. The Racket interpreter reads Racket source code, evaluates it, and executes the resulting instructions. Racket supports garbage collection (like JS), which means that it automatically manages the memory used by programs by deallocating objects that are no longer used.

In Racket, all data is stored as objects. Racket automatically allocates memory for these objects and frees it when it is no longer needed. Racket uses a mark-and-sweep garbage collection algorithm to reclaim memory that is no longer needed.

## Summary/Thoughts
![Image](https://i.redd.it/ah6uta6n6h141.jpg) pretend it says CS2613 and is specific to CS2613

Racket was certainly different. I do not enjoy programming with racket. I don't like the syntax or all of the brackets. It is frustrating and time consuming to debug, and the DrRacket IDE is very displeasing. Although, I like slideshow because of the shapes.

## References
### Racket Syntax and Semantics: 
[Arithmetic](https://docs.racket-lang.org/reference/generic-numbers.html)

[General](https://cs.uwaterloo.ca/~plragde/flane/FICS/Syntax_and_semantics.html)

[Define](https://docs.racket-lang.org/guide/define.html)

[Set!](https://docs.racket-lang.org/guide/set_.html)

### File I/O and String Formatting: 
[File Ports](https://docs.racket-lang.org/reference/file-ports.html)

[Strings](https://docs.racket-lang.org/reference/strings.html)

### Loops and Recursion
[Loops](https://beautifulracket.com/explainer/loops.html)

[Iteration](https://docs.racket-lang.org/guide/for.html)

[Recursion](https://beautifulracket.com/explainer/recursion.html)

### Data Types and Libraries: 
[Built-In-DataTypes](https://docs.racket-lang.org/guide/datatypes.html)

[Pairs and Lists](https://docs.racket-lang.org/reference/pairs.html)

[Slideshow](https://docs.racket-lang.org/slideshow/)

[#Lang](https://beautifulracket.com/explainer/lang-line.html)


### Supported Paradigms: 
[GitHub](https://github.com/topics/racket?l=haskell)

[Wiki on multi-paradigm comparison](https://en.wikipedia.org/wiki/Comparison_of_multi-paradigm_programming_languages)

### Under the Hood and some Intro
[Blanked racket](https://en.wikipedia.org/wiki/Racket_(programming_language))
***

![End image](https://i.pinimg.com/736x/b0/0d/6d/b00d6dc71445ff75f4b57d8328bd9bd4.jpg)

(I don't like the racket documentation. Although beautiful racket is bearable)