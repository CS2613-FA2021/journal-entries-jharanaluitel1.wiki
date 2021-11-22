Racket

Racket is a general-purpose, multi-paradigm programming language based on the Scheme dialect of Lisp. It is designed as a platform for programming language design and implementation. In addition to the core Racket language, Racket is also used to refer to the family of programming languages and a set of tools supporting development on and with Racket. Racket is also used for scripting, computer science education, and research. It is a lexically scoped language, which means that whenever an identifier is used as an expression, something in the textual environment of the expression determines the identifier’s binding.

# Syntax & Semantics

````racket
#lang racket
"Hello, World!"
````
```
definition -->  < def > = (define (< var > < var > ... < var >) < exp >))

expression --> < exp > =	 < var >
			| < con >
			|( < prm >  < exp > ... < exp > )
			|( < var > <exp > ... < exp > )	|(cond ( < exp > < exp < ) ... ( < exp > < exp > ))
			|(cond ( < exp > < exp > ) .. else < exp > ))

``` 
Expression examples
	Symbol	---> 'all 
	variable --->	x
	program application ---> (x x)

	
_ The following are not expressions (even if they look like expressions):_
(f define)	- uses define like a variable

(cond x)	- cond without a pair of expressions

( )		- nothing in the parentheses

## Operators

Some of the operators are: `*` , `-` ,  `+`, `< `, `<=`, `=`, `/`, `>`,  `>=`, `abs`,  `add1`, `complex?`,  `conjugate` .

## Data Type

1. Basic Type: 

The most basic types in Typed Racket are those for primitive data, such as `True` and `False` for booleans, String for strings, and Char for characters. 

2. Function Types:

Function types are constructed using ->, where the last type is the result type and the others are the argument types.

```racket
(-> Number Number)
(-> String String Boolean)
(-> Char (Values String Natural))
```
3. Union Types

Sometimes a value can be one of several types. To specify this, we can use a union type, written with the type constructor U.

```
> (let ([a-number 37])
    (if (even? a-number)
        'yes
        'no))
- : (U 'no 'yes)

'no
```

4. Recursive Types

Recursive types are types whose definitions refer to themselves. This allows a type to describe an infinite family of data. For example, this is the type of binary tree of numbers.

```racket
(define-type BinaryTree (U Number (Pair BinaryTree BinaryTree)))
```

5. To annotate a new structure type property created by make-struct-type-property, it must be defined via define-values at the top level or module level:

```racket
> (: prop:foo (Struct-Property (-> Self Number)))
> (: foo-pred (-> Any Boolean : (Has-Struct-Property prop:foo)))
> (: foo-accessor (-> (Has-Struct-Property prop:foo)
                      (Some (X) (-> X Number) : #:+ X)))
> (define-values (prop:foo foo-pred foo-accessor)
                 (make-struct-type-property 'foo))
```

## Iterations and Comprehensions

The for family of syntactic forms support iteration over sequences. Lists, vectors, strings, byte strings, input ports, and hash tables can all be used as sequences, and constructors like in-range offer even more kinds of sequences.
A for loop iterates through the sequence produced by the sequence-expr. For each element of the sequence, for binds the element to id, and then it evaluates the bodys for side effects.

```
Examples:
> (for ([i '(1 2 3)])
    (display i))
123

> (for ([i "abc"])
    (printf "~a..." i))
a...b...c...

> (for ([i 4])
    (display i))
0123

```




# Supported Paradigms

The supported paradigms of Racket are:
 - Functional programming

Racket is what is called a functional programming language. It treats functions, variables and numbers in a way very similar to math, which makes comprehending program behavior easier for students with little to no programming background. Functional languages reinforce - rather than undermine - the math that students already need to learn in school.

```racket
x = 0       // Create a variable called x and set it to 0 
x = x + 1   // Increase x by 1

```

- Functional Reactive Programming (FRP)

Functional reactive programming (FRP) is a programming paradigm for reactive programming (asynchronous dataflow programming) using the building blocks of functional programming (e.g. map, reduce, filter). FRP has been used for programming graphical user interfaces (GUIs), robotics, games, and music, aiming to simplify these problems by explicitly modeling time.

```racket
planNow :: Event (IO a) -> IO (Event a)

```

- Object-oriented programming

Racket supports Object Oriented programming where there is a class. A class specifies a collection of fields; a collection of methods; initial value expressions for the fields; and initialization variables that are bound to initialization arguments. The class system allows a program to define a new class (a derived class) in terms of an existing class (the superclass) using inheritance, overriding and augmenting. All fields in the newly created object are initially bound to the special #<undefined> value

```racket
(define book-class%
  (class object%
    (field (pages 5))
    (define/public (letters)
      (* pages 500))
    (super-new)))
```


- Language Oriented Programming 

Language-oriented program­ming (aka LOP) is the idea of solving a program­ming problem by making a new program­ming language, and then writing a program with the new language. Often, these “little languages” are known as domain-specific languages or DSLs. The racket supports a large spectrum of LOP in a reasonably friction-free and productive manner. The key is its API for the front-end of its implementation, that is, the syntax system, the ability to write compile-time functions, and the possibility to hook such functions into the compiler.

```racket
(define (bigger-string x)
  (number->string (add1 x)))
 
(provide
 (contract-out
  [bigger-string (-> number? string?)]))

```





- Imperative Programming

Racket supports imperative programming with a mutable state. Typed Racket allows mutable variables, but does not use them.

a) Mutable Vectors  

```racket
(: vector-set! : (All (a) (Vectorof a) Integer a -> Void))
``` 
b) Sequencing operations

```racket
(begin exp1 exp2 ... expn)
```

c) Mutable structs

```
(define-struct Pt
  ([x : Real] [y : Real])
  #:mutable)
```

d) Input/Output

```
(: read-line : -> (U String EOF))
(: eof-object? : Any -> Boolean : EOF)
```





# Data Structure and Libraries

  1. Equality
Equality is the concept of whether two values are “the same.” Racket supports a few different kinds of equality by default, though equal? is preferred for most use cases.

```` racket
(equal? v1 v2) → boolean?

  v1 : any/c
  v2 : any/c
````

  2. Booleans
True and false booleans are represented by the values #t and #f, respectively, though operations that depend on a boolean value typically treat anything other than #f as true. The #t value is always eq? to itself, and #f is always eq? to itself.

```
(boolean? v) → boolean?

  v : any/c

```

  3. Numbers

All numbers are complex numbers. Some of them are real numbers, and all of the real numbers that can be represented are also rational numbers, except for +inf.0 (positive infinity), +inf.f (single-precision variant, when enabled via read-single-flonum), -inf.0 (negative infinity), -inf.f (single-precision variant, when enabled), +nan.0 (not-a-number), and +nan.f (single-precision variant, when enabled). Among the rational numbers, some are integers, because the round applied to the number produces the same number.

  4. Strings

A string can be mutable or immutable. When an immutable string is provided to a procedure like string-set!, the exn:fail:contract exception is raised. String constants generated by the default reader (see Reading Strings) are immutable, and they are interned in read-syntax mode. Use immutable? to check whether a string is immutable.

  5. Characters

Characters range over Unicode scalar values, which includes characters whose values range from #x0 to #x10FFFF, but not including #xD800 to #xDFFF. The scalar values are a subset of the Unicode code points.

```
(char? v) → boolean?

  v : any/c

```

  6. Symbols

The two procedures string->uninterned-symbol and gensym generate uninterned symbols, i.e., symbols that are not eq?, eqv?, or equal? to any other symbol, although they may print the same as other symbols.

```` python
(symbol? v) → boolean?

  v: any/c
````

  
# Under the Hood

# Why Racket

Racket is Language- Oriented Program. Racket is ideal for LOP because of its macro system. Macros are indis­pens­able for making languages because they make compiler-style code trans­for­ma­tions easy. Racket’s macro system is better than any other.

# References
- https://en.wikipedia.org/wiki/Racket_(programming_language)
- https://home.adelphi.edu/~siegfried/cs270/270rl6.html
- https://bootstrapworld.org/blog/software/FunctionalLanguages.shtml
- https://en.wikipedia.org/wiki/Functional_reactive_programming
- https://docs.racket-lang.org/reference/symbols.html
- https://docs.racket-lang.org/guide/for.html
