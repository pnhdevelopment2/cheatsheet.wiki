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