![](https://github.com/CS2613-FA2021/journal-entries-jharanaluitel1/blob/main/Javascript.png)

JavaScript is a scripting or programming language that allows you to implement complex features on web pages. JavaScript is probably involved every time a web page does more than just sit there and display static information for you to look at like displaying timely content updates, interactive maps, animated 2D/3D graphics, scrolling video jukeboxes, etc. It is the third layer of the layer cake of standard web technologies.


***

# Syntax & Semantics
![](https://github.com/CS2613-FA2021/journal-entries-jharanaluitel1/blob/main/java%20syntax.jpeg)


***

There are two types of values in JavaScript syntax:

**a) Fixed Values:** It is also known as Literals. Here, the numbers can be written both with decimal and without decimal. Strings are written with double/single quotes.
Example:

NUMBER
```
1.5
200

```

STRING

Strings are used to represent text. We can use single quotes, double quotes, or backticks for strings. For newline, you can use '\n\ . The backslash (\) is also known as escaping character.

```
"Jharana Luitel" / 'Jharana Luitel'
```

**B) Variable Values:** It is also known as variables. Variables are declared dynamically. JavaScript uses variables to store data and it uses keywords like const, var, and let to declare variables. It uses '=' sign to assign values.

Examples:
```
let a;

a = 100;
```

Objects

Objects, in JavaScript, are it’s the most important data type and forms the building blocks for modern JavaScript. These objects are quite different from JavaScript’s primitive data-types(Number, String, Boolean, null, undefined, and symbol) in the sense that while these primitive data-types all store a single value each (depending on their types).

- Null: A null value represents a reference that points, generally intentionally, to a nonexistent or invalid object or address. The meaning of a null reference varies among language implementations.

```
typeof null === 'object' 

```
- Undefined: Undefined is a primitive value automatically assigned to variables that have just been declared, or to formal arguments for which there are no actual arguments.

```
var x;
console.log("x's value is", x) 

```

- Boolean: The Boolean object is an object wrapper for a boolean value. The value passed as the first parameter is converted to a boolean value, if necessary. If the value is omitted or is 0, -0, null, false, NaN, undefined, or the empty string (""), the object has an initial value of false. All other values, including any object, an empty array ([]), or the string "false", create an object with an initial value of true.

- Symbol: A symbol is a built-in object whose constructor returns a symbol primitive — also called a Symbol value or just a Symbol — that’s guaranteed to be unique.

```
let sym1 = Symbol()
let sym2 = Symbol('foo')
let sym3 = Symbol('foo')

```

***
# Supported Paradigms
![](https://github.com/CS2613-FA2021/journal-entries-jharanaluitel1/blob/main/support.png)

***


JavaScript is a multi-paradigm scripting language, which means that it is very dynamic in nature and supports various types of programming styles, such as object-oriented, imperative, and functional programming. It supports both object-oriented programming with inheritance as well as functional programming.
In functional programming, we declare what we want to happen and there are no loops or conditional statements. There are filters and operations on data as a whole. One example of declarative programming is SQL.

Object-oriented Programming: Object-Oriented Programming is a way of writing code that allows you to create different objects from a common object. The common object is usually called a blueprint while the created objects are called instances. is about structuring code when you have multiple levels of blueprints. Examples can be inheritance. It also uses encapsulation, which is where you hide certain pieces of information within the object so they’re not accessible.

```
//constructor function

function Human (firstName, lastName) {
  this.firstName = firstName
  this.lastName = lastName
}

```


Functional Programming: Functional Programming is a programming paradigm where you mostly construct and structure your code using functions. These functions take input which is called as arguments then show the output based on the inputs being taken which, given the same input always results in the same output.

Example: 

```
function executeFunctions(x, y) {
   const add = (x, y) => x + y;
   const subtract = (x, y) => x — y;
   console.log(`sum: ${add(x,y)}`);
   console.log(`difference: ${subtract(x,y)}`);
}

```

***

# Data Structure and Libraries

![](https://github.com/CS2613-FA2021/journal-entries-jharanaluitel1/blob/main/DataStructure.png)

***


Primitive data structures and data types are native to the programming language. 
These include boolean, null, number, string, etc.
Non-primitive data structures are not defined by the programming language but rather by the programmer. These include linear data structures, static data structures, and dynamic data structures, like queue and linked lists. There are 
the different type to data types like:

1. Array: The JavaScript Array class is a global object that is used in the construction of arrays; which are high-level, list-like objects. An array's length can change at any time, and data can be stored at non-contiguous locations in the array, JavaScript arrays are not guaranteed to be dense; this depends on how the programmer chooses to use them.

![](https://github.com/CS2613-FA2021/journal-entries-jharanaluitel1/blob/main/array.gif)

```
let fruits = ['Apple', 'Banana']

console.log(fruits.length)
```

2. Queues: A queue is an ordered list of elements where an element is inserted at the end of the queue and is removed from the front of the queue. A queue has two main operations involving inserting a new element and removing an existing element. Enqueue means insertion, whereas dequeue means deletion. The enqueue operation inserts an element at the end of the queue, whereas the dequeue operation removes an element from the front of a queue.

![](https://github.com/CS2613-FA2021/journal-entries-jharanaluitel1/blob/main/Queue.png)

```
function Queue() {
   this.elements = [];
}
```
Enqueue():

```
Queue.prototype.enqueue = function (e) {
   this.elements.push(e);
};
```

Dequeue():

```
Queue.prototype.dequeue = function () {
    return this.elements.shift();
};
```

3. Linked List: The LinkedList class is a collection that can contain many objects of the same type, just like the ArrayList. It is a dynamic data structure. In the simplest form, each node is composed of data and references to the next node in the sequence. In other words, there is a link to the next node. Linked List allocates and deallocates memory at run-time itself so memory is well utilized. It is easier to do insertion function and deletion function. It is easier to implement linear data structures using the linked list like a stack, queue.

![](https://github.com/CS2613-FA2021/journal-entries-jharanaluitel1/blob/main/linkedlist.png)
```
node addNode(node head, int value) {
    node temp, p; // declare two nodes temp and p
    temp = createNode(); // assume createNode creates a new node with data = 0 and next pointing to NULL.
    temp->data = value; // add element's value to data part of node
    if (head == NULL) {
        head = temp;     // when linked list is empty
    }
    else {
        p = head; // assign head to p 
        while (p->next != NULL) {
            p = p->next; // traverse the list until p is the last node. The last node always points to NULL.
        }
        p->next = temp; // Point the previous last node to the new node created.
    }
    return head;
}
```

4. Trees: A tree data structure can be defined recursively (locally) as a collection of nodes (starting at a root node), where each node is a data structure consisting of a value, together with a list of references to nodes (the "children"), with the constraints that no reference is duplicated, and none points to the root.

![](https://github.com/CS2613-FA2021/journal-entries-jharanaluitel1/blob/main/dom-tree.png)

Here are some properties of trees:

The top-most node is called the root.
- A node without children is called a leaf node or terminal node.
- The height (h) of the tree is the distance (edge count) between the farthest leaf to the root.
- Depth or level of a node is the distance between the root and the node in question.

Example:

```
class TreeNode {
  constructor(value) {
    this.value = value;
    this.descendants = [];
  }
}

```

5. Graphs: A graph data structure consists of a finite (and possibly mutable) set of vertices or nodes or points, together with a set of unordered pairs of these vertices for an undirected graph or a set of ordered pairs for a directed graph. These pairs are known as edges, arcs, or lines for an undirected graph and as arrows, directed edges directed arcs or directed lines for a directed graph. The vertices may be part of the graph structure or may be external entities represented by integer indices or references.

![](https://github.com/CS2613-FA2021/journal-entries-jharanaluitel1/blob/main/graph1.png)

```
class Graph {
  constructor() {
    this.adjacencyList = {};
  }
  addVertex(vertex) {
    if (!this.adjacencyList[vertex]) {
      this.adjacencyList[vertex] = [];
    }
  }

```

6. Hash Tables/ Map: A hash table (hash map) is a data structure that implements an associative array abstract data type, a structure that can map keys to values. A hash table uses a hash function to compute an index into an array of buckets or slots, from which the desired value can be found.

![](https://github.com/CS2613-FA2021/journal-entries-jharanaluitel1/blob/main/hashtable.png)

JavaScript's Object type is a special kind of Hash Table implementation for two reasons:

- It has properties added by the Object class. Keys you input may conflict and overwrite default properties inherited from the class.
- The size of the Hash Table is not tracked. You need to manually count how many properties are defined by the programmer instead of inherited from the prototype.

```
let obj = {
  Nathan: "555-0182",
  Jane: "315-0322"
}


```

Some javascript libraries:

- Lodash library.
- Algolia Places library.
- Anime.js library.
- Animate On Scroll library.
- jQuery library.
- React library.
- D3.js library.
- Underscore library.

***

# Under the Hood

![](https://github.com/CS2613-FA2021/journal-entries-jharanaluitel1/blob/main/UnderTheHood.png)

***


JavaScript takes in the code and converts it into a machine-readable language. A JavaScript Engine is the one that takes in our code and converts it into a machine-readable language. It does more of a translator work, it simply translates our JS code to a language that a computer can understand. Without a JS Engine, the code you write is simply gibberish to a computer. And this is not only specific to JS, but every other programming language will also have an engine to make that gibberish meaningful to a computer.
a current scenario that is being single-threaded. That means it can only execute one code at a time. This means any part of code that takes longer or forever to execute will block everything that needs to be executed after that.

![](https://github.com/CS2613-FA2021/journal-entries-jharanaluitel1/blob/main/JS%20Engine.png)

Javascript Engine:

![](https://github.com/CS2613-FA2021/journal-entries-jharanaluitel1/blob/main/engine.png)

# Why Node.js?
 Node.js is a runtime environment for executing JavaScript code
- It is great for prototyping and agile development
- Superfast and highly scalable
- It cleaner and more consistent codebase
- Large ecosystem of open-source libs

# Asynchronous and Synchronous
-> Asynchronous is also known as non-blocking architecture. A single thread is used to handle multiple requests. Node applications are asynchronous by default.

-> Synchronous is also known as blocking architecture. One thread will only handle one database due to this reason there might be a delay in services. This architecture does not utilize the resources efficiently.

# Classes 

Classes are special functions. We can define a class using a class declaration. Example:

``
class Square {
  constructor(height, width) {
    this.height = height;
    this.width = width;
  }
}
``

Class body and method definitions: The body of a class is the part that is in curly brackets `` {} ``. This is where you define class members, such as methods or constructors.

Strict mode: The body of a class is executed in strict mode, i.e., code written here is subject to the stricter syntax for increased performance, some otherwise silent errors will be thrown, and certain keywords are reserved for future versions of ECMAScript.

Constructor: The constructor method is a special method for creating and initializing an object created with a class. There can only be one special method with the name "constructor" in a class. A SyntaxError will be thrown if the class contains more than one occurrence of a constructor method. A constructor can use the super keyword to call the constructor of the superclass.

# Difference between Java and Javascript

***

1.  Java code must be compiled whereas JavaScript code is all-text.
2.  It creates applications that run in a virtual machine or browser whereas JavaScript code is run on a browser only
3.  Java is an object-oriented programming language whereas JavaScript is specifically an OOP scripting language.
4.  Java is typically used for all server-side development whereas Javascript is reserved for developing client-side scripts for functions like validation and interactivity.
5.  Java requires semi-colons ';' whereas in JavaScript semi-colon is not mandatory, it is only used for readable purposes.

***

# Https Request

XMLHttpRequest (XHR) is an API in the form of an object whose methods transfer data between a web browser and a web server. The full form of API is Application Programming Interface. Websites need to obtain data by making API calls from JavaScript. This typically requires passing an API key with each request. Calling an API from JavaScript means that any API key needs to be in the JavaScript code. API keys are used to prevent malicious use or abuse of the API. A return value of an HTTP request will be in the form of a JSON object. The JSON object contains methods for parsing JavaScript Object Notation (JSON) and converting values to JSON. JSON is used to read data from a web server and display the data on a web page. A request made via `XMLHttpRequest` can fetch the data in two ways: asynchronously or synchronously. If the argument has 'async' true or not specified, the XMLHttpRequest is processed asynchronously, otherwise, the process is handled synchronously. The XMLHttpRequest object is useful for the following reason:

1. Update a web page without reloading the page
2. Request data from a server - after the page has loaded
3. Receive data from a server  - after the page has loaded
4. Send data to a server - in the background

In order to **create** XMLHttpRequest object:

```
var xhttp = new XMLHttpRequest();
```

The responseText property returns the server response as a text string. The text string can be used to update a web page:

```
document.getElementById("test").innerHTML = xhttp.responseText;
```

# Conclusion & My final thoughts

It was my first time using javascript. Initially, when I started the assignment I was quite intimidated by the new algorithms. I found it challenging to grasp asynchronous and synchronous, Https Request concepts. But, javascript syntax is really similar to java's syntax so it was not that bad. I found javascript quite useful as it is one of the popular languages and I can use it in the future.

In conclusion, javascript is a popular, versatile language. It is mostly used for web development and if you can to get into front-end development. JavaScript allows us to build highly responsive user interfaces, prevent frustrating page reloads, and even fix support issues for CSS. It gives the ability to create rich interfaces. It plays nicely with other languages and can be used in a huge variety of applications. One of the disadvantages is javascript code executes on the users’ computer, in some cases, it can be exploited for malicious purposes. It also only supports single inheritance


***
# References

![](https://github.com/CS2613-FA2021/journal-entries-jharanaluitel1/blob/main/References.png)

***


- https://www.w3schools.com/js/js_syntax.asp
- https://www.educative.io/blog/javascript-data-structures
- https://blog.bitsrc.io/javascript-under-the-hood-632ccae06b27
- https://developer.mozilla.org/en-US/docs/Learn/JavaScript/First_steps/What_is_JavaScript
- https://www.freecodecamp.org/news/javascript-hash-table-associative-array-hashing-in-js/
- https://css-tricks.com/the-flavors-of-object-oriented-programming-in-javascript/1. 