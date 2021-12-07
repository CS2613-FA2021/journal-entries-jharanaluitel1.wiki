
MATLAB (an abbreviation of "MATrix LABoratory") is a proprietary multi-paradigm programming language and numeric computing environment developed by MathWorks. MATLAB allows matrix manipulations, plotting of functions and data, implementation of algorithms, creation of user interfaces, and interfacing with programs written in other languages.


## Syntax & Semantics
![](https://github.com/CS2613-FA2021/journal-entries-jharanaluitel1/blob/main/ms.png)

### 1. Operators

a) Logical Operators: `&`, `|`,`&&`,`||`, `~`

b) Arithmetic Operators: `+`,`-`,`*`,`/`,`.*`,`./`,`^`

c) Relational Operators: `==`, `~=`,`>`,`>=`,`<`,`<=`

### 2. Variables
In the MATLAB environment, every variable is an array or matrix. Variables must have values before they are used. When an expression returns a result that is not assigned to any variable, the system assigns it to a variable named ans, which can be used later. The data type should no be assigned.

Assigning a variable:

```matlab 
a = 5	       % defining a and initializing it with a value
```

The who command displays all the variable names you have used.

``` who ```
MATLAB will execute the above statement and return the following result 

```matlab
Your variables are:
a    ans  b    c   

```

### 3. Comments
To add comments to MATLAB code, use the percent (%) symbol. Comment lines can appear anywhere in a code file, and you can append comments to the end of a line of code.

For example:

```matlab
% Add up all the vector elements.
a = sum(b)           % Use the sum function.

```
To comment out multiple lines of code, use the block comment operators, %{ and %}. The %{ and %} operators must appear alone on the lines that immediately precede and follow the block of help text.

```matlab
a = magic(3);
%{
sum(a)
diag(a)
sum(diag(a))
%}
sum(diag(fliplr(a)))
```

### 4. Graphing

a) Plotting

Create a two-dimensional line plot using the plot function. For example, plot the value of the sine function from 0 to 2π.

```matlab
x = linspace(0,2*pi,100);
y = sin(x);
plot(x,y)
```
Label the axes and add a title.

```matlab
xlabel('x')
ylabel('sin(x)')
title('Plot of the Sine Function')
```
![](https://github.com/CS2613-FA2021/journal-entries-jharanaluitel1/blob/main/Screen%20Shot%202021-12-07%20at%201.54.51%20PM.png)

b) Bar Graph

```matlab
y = [75 91 105 123.5 131 150 179 203 226 249 281.5];
bar(y)
```
![](https://github.com/CS2613-FA2021/journal-entries-jharanaluitel1/blob/main/barGraph.png)

c) Pie Chart

```matlab
X = [1 3 0.5 2.5 2];
pie(X)
```
![](https://github.com/CS2613-FA2021/journal-entries-jharanaluitel1/blob/main/pieChart.png)

## Data Structure and Libraries
![](https://github.com/CS2613-FA2021/journal-entries-jharanaluitel1/blob/main/md.png)

### 1. Cell Array

A cell array is a data type with indexed data containers called cells, where each cell can contain any type of data. Cell arrays commonly contain either list of text, combinations of text and numbers, or numeric arrays of different sizes. Refer to sets of cells by enclosing indices in smooth parentheses, (). Access the contents of cells by indexing with curly braces, {}.

```matlab
C = {1,2,3;
     'text',rand(5,10,2),{11; 22; 33}}
```
```matlab
C=2×3 cell array
    {[   1]}    {[          2]}    {[     3]}
    {'text'}    {5x10x2 double}    {3x1 cell}
```

### 2. Vectors

In MATLAB a vector is a matrix with either one row or one column. The distinction between row vectors and column vectors is essential. Many programming errors are caused by using a row vector where a column vector is required, and vice versa.
MATLAB vectors are used in many situations, e.g., creating x-y plots, that do not fall under the rubric of linear algebra. In these contexts, a vector is just a convenient data structure. MATLAB still enforces the rules of linear algebra so paying attention to the details of vector creation and manipulation is always important.


### 3. Structures

A Structure is one of the 5 data types in programming. A structure is used to represent information about something more complicated than a single number, character, or boolean can do (and more complicated than an array of the above data types can do). For example, a student can be defined by his or her name, GPA, age, uid, etc. Each of these pieces of information should be labeled with an easily understood descriptive title, and then combined to form a whole (the structure). A structure array is a data type that groups related data using data containers called fields. Each field can contain any type of data. Access data in a structure using dot notation of the form struct name.fieldName. 

```matlab 
 student.name = 'Jharana'; 
 student.gpa  = 4.0; 
```

### 4. Matrices

The most basic MATLAB data structure is the matrix. A matrix is a two-dimensional, rectangular array of data elements arranged in rows and columns. The elements can be numbers, logical values (true or false), dates and times, strings, or some other MATLAB data type.
Even a single number is stored as a matrix. 

Example:

```matlab
A = 100;
whos A
```


## Supported Paradigms
![](https://github.com/CS2613-FA2021/journal-entries-jharanaluitel1/blob/main/ms1.png)

### 1. Functional Programming

Functional programming is a programming paradigm where programs are constructed by applying and composing functions. It is a declarative programming paradigm in which function definitions are trees of expressions that map values to other values, rather than a sequence of imperative statements which update the running state of the program. In functional programming, functions are treated as first-class citizens, meaning that they can be bound to names, passed as arguments, and returned from other functions, just as any other data type can.

```matlab
%Anonymous Function Recursion
fib = @(f, n) iif(n <= 2, 1, ...                      % First two numbers
                  true,   @() f(f, n-1) + f(f, n-2)); % All later numbers

```

### 2. Object-Oriented Programming

Object-oriented programming (OOP) allows you to group the solver’s configuration parameters (properties) with its functions (methods) into a single definition, or class. Everything a user will need to properly execute this solver is defined in this class.
An object is an instance of a class. When a program executes, the object is created based on its class definition and behaves in the way defined by the class. In MATLAB, you can create objects that model the behavior of devices and systems in the real world.

Example:

```matlab
>> a = sads;
```

```matlab
>> a.NumSensors = 16;
```

### 3. Procedural Programming

Procedural programming is a programming paradigm built around the idea that programs are sequences of instructions to be executed. They focus heavily on splitting up programs into named sets of instructions called procedures, analogous to functions. Procedural programs pass data to functions, which perform the necessary operations on the data. In MATLAB programs usually call a sequence of functions, each one of which is passed data, and then returns modified data. Each function performs an operation or many operations on the data.


## Under the Hood
![](https://github.com/CS2613-FA2021/journal-entries-jharanaluitel1/blob/main/mU.png)

MATLAB works with fixed-size memory chunks. When you create a new matrix, say with the zeros function, you allocate just enough for the matrix and its meta-data. MATLAB works with matrices. Matrices normally do not change much, but they do often get used to creating new matrices. Having fixed-size arrays and a good allocation mechanism is therefore much more important than anticipating a user's desire to expand arrays. The MATLAB profiler will tell you as much if you try putting a matrix concatenation into a loop. Experimenting will show you that the profiler is not lying. It is simply not the purpose of the language.

Vectorization is one of the core concepts of MATLAB. With one command it lets you process all elements of an array, avoiding loops and making your code more readable and efficient.
For data stored in numerical arrays, most MATLAB functions are inherently vectorized. Often, however, your data may not be stored in a simple numerical array. Instead, it could be stored in cell arrays, structures, or structure arrays.


## Why Matlab?
Matlab helps in exploring, modeling, and analyzing data. It helps to visualize and explore data. It helps in designing algorithms for desktop and embedded applications. It is useful to perform large-scale computations and parallelize simulations using multicore desktops, GPUs, clusters, and clouds.  MATLAB can be used with Python, C/C++, Fortran, Java, and other languages.

## My Opinion

This was my first time using MATLAB. I found it quite interesting and similar to python. It was easy to wrap my head around different concepts. MATLAB is very useful for graphing and for mathematical calculation. More than CS students, I think it will be more useful to Engineering students. Unlike java and python, you will have to pay to use MATLAB so this is one of the downsides. Personally, I don't think I will use MATLAB in the future but it was a very good learning experience.

## References
![](https://github.com/CS2613-FA2021/journal-entries-jharanaluitel1/blob/main/mR.png)

- https://www.mathworks.com/help/symbolic/create-symbolic-numbers-variables-and-expressions.html
- https://www.mathworks.com/support/search.html?q=operators&page=1
- https://www.mathworks.com/help/matlab/creating_plots/using-high-level-plotting-functions.htmlhttps://en.wikipedia.org/wiki/MATLAB
- https://www.mathworks.com/help/matlab/matlab_oop/why-use-object-oriented-design.html#:~:text=Approaches%20to%20Writing%20MATLAB%20Programs,-Creating%20software%20applications&text=Procedural%20programs%20pass%20data%20to,other%20via%20the%20object's%20interface.
- https://www.mathworks.com/company/newsletters/articles/new-functions-for-vectorizing-operations-on-any-data-type.html