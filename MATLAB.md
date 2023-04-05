## Intro
MATLAB is a programming language that is widely used in science, engineering, and finance. It is a powerful tool for data analysis, visualization, and algorithm development. MATLAB stands for Matrix Laboratory and was originally designed for numerical computing. It is pretty easy to use and learn (almost as easy as python IMO)

![ML logo](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTcYjT0u3UeC9JcOE1K56xVeIDc5w9h6F13ow&usqp=CAU)

## Syntax and Semantics

![is this loss?!](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSmSHGGGIxs0s8QauXLNH0IcBb40gGf-n7FfQ&usqp=CAU)

MATLAB has a syntax that is optimized for matrix operations and numerical computations. It has a simple syntax. In MATLAB, semicolons are used to end a line (like java), and parentheses are used to define the order of operations. 

### Operators
MATLAB supports a variety of operators.

#### Arithmetic Operators
Arithmetic operators in MATLAB perform basic mathematical operations on numeric values. Some common arithmetic operators in MATLAB are:

Addition: +

Subtraction: -

Multiplication: *

Division: /

Exponentiation: ^

For example:

```MATLAB
x = 5;
y = 2;

disp(x + y); % Output: 7
disp(x - y); % Output: 3
disp(x * y); % Output: 10
disp(x / y); % Output: 2.5
disp(x ^ y); % Output: 25
```

#### Assignment Operators
Assignment operators in MATLAB are used to assign values to variables. Some common assignment operators in MATLAB are:

Assignment: =

Addition assignment: +=

Subtraction assignment: -=

Multiplication assignment: *=

Division assignment: /=

For example:

```MATLAB
x = 5;
x += 2; % Same as x = x + 2

disp(x); % Output: 7
```

#### Logical Operators
Logical operators in MATLAB perform logical operations on values. Some common logical operators in MATLAB are:

AND: &

OR: |

NOT: ~

For example:

```MATLAB
x = 5;
y = 2;

disp(x > 3 & y < 5); % Output: true
disp(x < 3 | y > 5); % Output: false
disp(~(x > 3)); % Output: false
```

### Keywords
MATLAB has a few keywords used to define variables:

function: Used to define a function in MATLAB

for: Used for loops

while: Used for loops

if: Used for conditional statements

end: ends functions, loops, conditionals, etc...

MATLAB also has several built-in functions and libraries, such as plot for creating plots, and solve for solving equations.

![Unfunny image](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTwgKxyIgkPLRUbn4BYnrV_BHAc9DAtZh_lbQ&usqp=CAU)

### File I/O
In MATLAB, file I/O is handled through the use of file functions, such as:

fopen(): This function is used to open a file for reading or writing.

fprintf(): This function is used to write data to a file.

fread(): This function is used to read data from a file.

There are a ton, but the one I used the most was, readMatrix

readmatrix(): This function reads a matrix from a file and returns as a numeric array. Supports, excel, csv, delimited text.

For Example:

```MATLAB
matrix = readmatrix('mydata.csv');
```

### String Formatting

MATLAB supports string arrays and string manipulation. Strings can be concatenated using + and can be indexed using parentheses. Here's an example:

disp(): prints/outputs strings

```MATLAB
name = 'John';
age = 25;

disp(['My name is ', name, ' and I am ', num2str(age), ' years old.']); % Output: My name is John and I am 25 years old.
```

## Data Structures and Libraries
![image](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS__HgiRL7aPSHDOfNnJbTbdB8hvFqnaxLm4Q&usqp=CAU)
MATLAB provides a variety of data structures for storing and manipulating data. These include matrices, arrays, and tables. It also comes with built-in libraries and functions for performing mathematical operations, plotting data, and working with different file formats.

### Matrix Data Type:
A matrix is a two-dimensional array of numbers that can be manipulated using mathematical operations such as addition, subtraction, and multiplication. Matrices are one of the most commonly used data structures in MATLAB.
For Example:

```MATLAB
x = [1, 2, 3; 4, 5, 6; 7, 8, 9];
```

### Array Data Type:
An array is a collection of elements of the same data type. Arrays can be one-dimensional or multi-dimensional and can contain numbers, characters, or logical values.
For Example:

```MATLAB
y = [1 2 3 4 5];
```

### Table Data Type:
A table is a data type that can store data in rows and columns, similar to a spreadsheet. Tables can contain a mix of data types and can be sorted, filtered, and manipulated using various functions.
For Example:

```MATLAB
t = table([1;2;3], {'M';'F';'F'}, [30;25;40], 'VariableNames', {'ID', 'Gender', 'Age'});
```

### Libraries
MATLAB has a variety of built-in libraries for performing mathematical operations, plotting data, and working with different file formats. Some commonly used libraries include:

MATLAB Math Library: Provides functions for performing mathematical operations such as trigonometry, logarithms, and matrix operations.

MATLAB Plotting Library: Provides functions for creating 2D and 3D plots, histograms, and other visualizations.

MATLAB File Input/Output Library: Provides functions for working with different file formats such as CSV, Excel, and MAT files.

Overall, MATLAB provides a wide range of data structures and libraries that make it a powerful tool for scientific computing, data analysis, and visualization.

## Supported Paradigms
MATLAB is a high-level programming language that is designed specifically for numerical computing. It is widely used in scientific research, engineering, and finance. MATLAB supports a variety of programming paradigms, including procedural, object-oriented, and functional programming.

### Procedural Programming
Procedural programming is a programming paradigm that involves writing a sequence of instructions for the computer to follow. It is a straightforward way of solving problems and is commonly used for small programs or scripts. MATLAB supports procedural programming and provides many built-in functions for performing mathematical operations.

### Object-Oriented Programming
Object-oriented programming is a programming paradigm that revolves around objects. Objects have properties and methods that define their behavior. MATLAB supports object-oriented programming, allowing you to create classes and objects that can be reused across multiple projects.

### Functional Programming
Functional programming is a programming paradigm that focuses on using functions to solve problems. It emphasizes higher-order functions and recursion. MATLAB provides many built-in functions for performing numerical computations, and also supports functional programming constructs like anonymous functions and function handles.

## Under the Hood
MATLAB is an interpreted language, which means that the code is executed by the MATLAB interpreter rather than being compiled into machine code. MATLAB uses a just-in-time (JIT) compiler to improve performance by compiling frequently used code. MATLAB automatically manages memory allocation and deallocation, and also provides tools for memory profiling and optimization.

## Summary/Thoughts
I enjoyed the MATLAB section, the assignments were enjoyable and cool to learn and implement new concepts and algorithms (like kNN). Although I sold on the test and did each speed from the origin and not the previous point, the whole unit was pretty good. Data interpretation can be fun.

## References
### Intro/Under the Hood

[MathWorks](https://www.mathworks.com/discovery/what-is-matlab.html#:~:text=MATLAB%C2%AE%20is%20a%20programming,natural%20expression%20of%20computational%20mathematics.)

[MathWorks/DataAnalysis](https://www.mathworks.com/products/matlab/data-analysis.html)

[NorthWestern Uni](https://www.mccormick.northwestern.edu/documents/students/undergraduate/introduction-to-matlab.pdf)

[TutorialsPoint](https://www.tutorialspoint.com/matlab/index.htm)

### S & S

[TutorialSprint](https://www.tutorialspoint.com/matlab/matlab_syntax.htm)

[Geeks4Geeks](https://www.geeksforgeeks.org/matlab-syntax/)

[MathWorks Basic Function reference](https://www.mathworks.com/content/dam/mathworks/fact-sheet/matlab-basic-functions-reference.pdf)

### Data Structures and libs

[MathWorks Matrices/arrays](https://www.mathworks.com/help/matlab/learn_matlab/matrices-and-arrays.html)

[MathWorks tables](https://www.mathworks.com/help/matlab/tables.html)

[MathWorks plotting](https://www.mathworks.com/products/matlab/plot-gallery.html)

[MathWorks Datatypes](https://www.mathworks.com/help/matlab/data-types.html)

[TutorialSprint Datatypes](https://www.tutorialspoint.com/matlab/matlab_data_types.htm)

### Paradigms

[CDSlab](https://www.cdslab.org/matlab/notes/preliminary-foundations/matlab-for-beginners/index.html)

[MathWorks OOP](https://www.mathworks.com/products/matlab/object-oriented-programming.html)

[MAthWorks Functional](https://blogs.mathworks.com/loren/2013/01/24/introduction-to-functional-programming-with-anonymous-functions-part-2/)
