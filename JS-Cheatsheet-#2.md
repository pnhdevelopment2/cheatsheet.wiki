## Always use local variables (never global) and declare them at the top of the script

- Always Declare Local Variables: Local variables must be declared with the var, the let, or the const keyword, otherwise they will become global variables. 
- Strict mode does not allow undeclared variables.


## Work with integers, never decimals

All numbers in JavaScript are stored as 64-bits Floating point numbers (Floats). But all programming languages, including JavaScript, have difficulties with precise floating point values.

```
let x = 0.1;
let y = 0.2;
let z = x + y // the result in z will not be 0.3 
```
Fixed by:
```
let z = (x * 10 + y * 10) / 10; // z will be 0.3 

```

## Undefined is Not Null

Therefore, to test if an object is empty, do this:
```
if (typeof myObj !== "undefined" && myObj !== null)  
```

Puts all js scripts at bottom of page
Putting your scripts at the bottom of the page (between ```<body>``` and ```<html>```) lets the browser load the page first.

While a script is downloading, the browser will not start any other downloads. In addition all parsing and rendering activity might be blocked.



## Javascript loops

### For loop
```
for (i = 0; i < 5; i++) {
  console.log(i)
}
```
```
let n = 2;
for (; n < 5; n++) {
  console.log(n)
}
```
```
let i = 0;
for (; i < 5; ) {
	console.log(i)	
	i++
} 
```

### For-in Loop
Loops through the properties of an Object

```
const person = {fname:"John", lname:"Doe", age:25};
for (key in object) {
  // code block to be executed
}
```
```
for (x in person) {
  console.log(person[x])
} 
```
```
for (variable in array) {
  // code block to be executed
}
```

```
const numbers = [45, 4, 9, 16, 25];

for (x in numbers) {
  console.log(numbers[x])
}
```

When index order is important, it is better to use a for loop, a for-of loop, or Array.forEach() instead of a for-in loop

### Array.forEach()

The forEach() method calls a function (a callback function) once for each array element.

```
const numbers = [45, 4, 9, 16, 25];
numbers.forEach(myFunction);
function myFunction(value, index, array) {
  console.log(value)
  console.log(index)
  console.log(array)
}
```

## For-of loop

A for-of loop loops through the values of an iterable object, such as Arrays, Strings, Maps and NodeLists.
```
for (variable of iterable) {
  // code block to be executed
}
```
```
const cars = ["BMW", "Volvo", "Mini"]
for (x of cars) {
  console.log(x)
}
```
```
let language = "JavaScript"
for (x of language) {
	console.log(x)
}
```

### While loop
```
while (condition) {
  // code block to be executed
}
```
```
while (i < 10) {
  console.log(i)
  i++ // If you forget to increase the variable used in the condition, the loop will never end. This will crash your browser.
}
```
The while loop loops through a block of code as long as a specified condition is true.

### do while loop

do while loop is a variant of the while loop. This loop will alway execute the code block once, before checking if the condition is true, then it will repeat the loop as long as the condition is true.
```
do {
  text += "The number is " + i;
  i++;
}
while (i < 10); 
```
```
const cars = ["BMW", "Volvo", "Saab", "Ford"];
let i = 0;
let text = "";

while (cars[i]) {
  text += cars[i];
  i++;
}
```

In summary:
-- while loop – The condition is checked before each iteration.
-- do..while loop – The condition is checked after each iteration.
-- for (;;) loop– The condition is checked before each iteration, additional settings available.


###  How do decide between a for loop or a while loop

- Use a for loop when you know how many times the loop should run. 
- Use a while loop when you do not know how many times the loop should run. 
- Use a while loop if you want the loop to break based on a condition other than the number of times it runs.

Use a for loop:
- to iterate over an array.
- when you know the loop should execute n times.

Use a while loop:
- for reading a file into a variable,
- when asking for user input,
- when the increment value is nonstandard.


## .map() method

map() calls a function once for each element in an array.

```
const numbers = [4, 9, 16, 25];
const newArr = numbers.map(Math.sqrt)

const numbers = [65, 44, 12, 4];
const newArr = numbers.map(myFunction)

function myFunction(num) {
  return num * 10;
}

const persons = [
  {firstname : "Malcom", lastname: "Reynolds"},
  {firstname : "Kaylee", lastname: "Frye"},
  {firstname : "Jayne", lastname: "Cobb"}
];

persons.map(getFullName);

function getFullName(item) {
  return [item.firstname,item.lastname].join(" ");
}
```

```
const materials = [
  'Hydrogen',
  'Helium',
  'Lithium',
  'Beryllium'
];

console.log(materials.map(material => material.length));
// expected output: Array [8, 6, 7, 9]
```

## Arrow functions vs. traditional functions

There are two main differences between an arrow function and a traditional function.

- First, in the arrow function, the this, arguments, super, new.target are lexical. It means that the arrow function uses these variables (or constructs) from the enclosing lexical scope.
- Second, an arrow function cannot be used as a function constructor. If you use the new keyword to create a new object from an arrow function, you will get an error.

There are differences between arrow functions and traditional functions, as well as some limitations:
- Arrow functions don't have their own bindings to this, arguments or super, and should not be used as methods.
- Arrow functions don't have access to the new.target keyword.
- Arrow functions aren't suitable for call, apply and bind methods, which generally rely on establishing a scope.
- Arrow functions cannot be used as constructors.
- Arrow functions cannot use yield, within its body.


```
let age = prompt("What is your age?", 18);

let welcome = (age < 18) ?
  () => alert('Hello!') :
  () => alert("Greetings!");

welcome();
```

Arrow functions allow us to write shorter function syntax:
```
hello = function() { return "Hello World!" } 
```
becomes
```
hello = () => { return "Hello World!" }
```
Also, we can have  
```
hello = (param) => {
  return "Hello " + param + "!";
}
```

```
hello1 = function() {
  console.log(this)
}
//hello1() //logs 'Window' Object, because the 'Window' Object called the function

hello2 = () => {
  console.log(this)
}
hello2() //logs 'Window' Object, because the 'Window' Object owns the function
```


## Closures

Variables created without a declaration keyword (var, let, or const) are always global, even if they are created inside a function.


function myFunction() {
  let a = 4; //a is in the local scope
  return a * a;
}

let a = 4; //a is in the global scope
function myFunction() {
  return a * a;
}

A closure is a function that has access to the parent scope, even when the parent function has closed.
```
const add = (function () {
  let counter = 0;
  return function () {
    counter += 1; console.log(counter); 
  }
})();

add();
add();
add();
```
This is called a JavaScript closure. It makes it possible for a function to have "private" variables.

The counter is protected by the scope of the anonymous function, and can only be changed using the add function.



## Closures

JavaScript variables can belong to the local or global scope.

Global variables can be made local (private) with closures.

Variables created without the keyword var, are always global, even if they are created inside a function.

## var, let and const

var declarations are globally scoped or function/locally scoped. It is globally scoped when a var variable is declared outside a function.

let is preferred for variable declaration now. let is block scoped, not function scoped

Just like var, a variable declared with let can be updated within its scope. Unlikevar, a let variable cannot be re-declared within its scope. So while this will work,
```
let greeting = "say Hi";
greeting = "say Hello instead";
```
this will return an error.
```
let greeting = "say Hi";
let greeting = "say Hello instead";//error: Identifier 'greeting' has already been declared
```
However, if the same variable is defined in different scopes, there will be no error.
```
let greeting = "say Hi";
if (true) {
    let greeting = "say Hello instead";
    console.log(greeting);//"say Hello instead"
}
console.log(greeting);//"say Hi"
```
Why is there no error? This is because both instances are treated as different variables since they have different scopes.

See also: https://dev.to/sarah_chima/var-let-and-const--whats-the-difference-69e

## Primitive data types

JavaScript has only three primitive data types: String, Number, and Boolean. Everything else (if it’s not null or undefined) can have properties added to it. Note: Even though String is a primitive type ("hi"), there is another incarnation of String in JavaScript which is an object (new String("hi"))
```
var a = {}; // create a new object a.b = 'hello';
```
## Using XML with Javascript

- https://www.w3schools.com/xml/dom_intro.asp
- https://www.w3schools.com/xml/xml_parser.asp
- https://www.w3schools.com/xml/dom_examples.asp
- https://developer.mozilla.org/en-US/docs/Web/Guide/Parsing_and_serializing_XML
- https://www.dummies.com/web-design-development/html/how-to-load-xml-with-javascript-on-an-html5-page/

The W3C Document Object Model (DOM) is a platform and language-neutral interface that allows programs and scripts to dynamically access and update the content, structure, and style of a document.

The HTML DOM defines a standard way for accessing and manipulating HTML documents. It presents an HTML document as a tree-structure.

The XML DOM defines a standard way for accessing and manipulating XML documents. It presents an XML document as a tree-structure. All major browsers have a built-in XML parser to access and manipulate XML. The XML DOM (Document Object Model) defines the properties and methods for accessing and editing XML. However, before an XML document can be accessed, it must be loaded into an XML DOM object. All modern browsers have a built-in XML parser that can convert text into an XML DOM object.

Example:
```
<!DOCTYPE html>
<html>
<body>

<p id="demo"></p>

<script>
var parser, xmlDoc;
var text = "<bookstore><book>" +
"<title>Everyday Italian</title>" +
"<author>Giada De Laurentiis</author>" +
"<year>2005</year>" +
"</book></bookstore>";

parser = new DOMParser();
xmlDoc = parser.parseFromString(text,"text/xml");

document.getElementById("demo").innerHTML =
xmlDoc.getElementsByTagName("title")[0].childNodes[0].nodeValue;
</script>

</body>
</html>
```

## Multiple event listeners attached to the same element

- https://dev.to/ferdunt/multiple-events-to-a-listener-with-javascript-2bj8

## Advantages of createElement over innerHTML?

innerHTML is the worst option for appending elements to the DOM, no matter the use case. The various "append" methods are all faster, and should be preferred when adding single elements. If adding multiple elements at once, use a DocumentFragment and append all of the elements in one go. This is used to minimize the expensive recalculate, layout, & paint cycles that must be performed every time the DOM changes.

There are several advantages to using createElement instead of modifying innerHTML (as opposed to just throwing away what's already there and replacing it) besides safety, like Pekka already mentioned:
Preserves existing references to DOM elements when appending elements

When you append to (or otherwise modify) innerHTML, all the DOM nodes inside that element have to be re-parsed and recreated. If you saved any references to nodes, they will be essentially useless, because they aren't the ones that show up anymore.
Preserves event handlers attached to any DOM elements

This is really just a special case (although common) of the last one. Setting innerHTML will not automatically reattach event handlers to the new elements it creates, so you would have to keep track of them yourself and add them manually. Event delegation can eliminate this problem in some cases.
Could be simpler/faster in some cases

If you are doing lots of additions, you definitely don't want to keep resetting innerHTML because, although faster for simple changes, repeatedly re-parsing and creating elements would be slower. The way to get around that is to build up the HTML in a string and set innerHTML once when you are done. Depending on the situation, the string manipulation could be slower than just creating elements and appending them.
