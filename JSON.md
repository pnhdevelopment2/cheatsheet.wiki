JSON names require double quotes. JavaScript names do not.
JSON is a text format for storing and transporting data

The JSON syntax is derived from JavaScript object notation, but the JSON format is text only.
Since the format is text only, JSON data can easily be sent between computers, and used by any programming language.

You can receive pure text from a server and use it as a JavaScript object.
You can send a JavaScript object to a server in pure text format.
You can work with data as JavaScript objects, with no complicated parsing and translations.

JSON syntax is derived from JavaScript object notation syntax:
- Data is in name/value pairs
- Data is separated by commas
- Curly braces hold objects
- Square brackets hold arrays

In JSON, keys must be strings, written with double quotes: ```{"name":"John"}```

In JSON, values must be one of the following data types: a string, a number, an object, an array, a boolean, null
In JSON, values cannot be of the following data types: function, date, undefined

Why JSON is Better Than XML:
- XML is much more difficult to parse than JSON.
- JSON is parsed into a ready-to-use JavaScript object.

For AJAX applications, JSON is faster and easier than XML:
- Using XML: (1) Fetch an XML document, (2) Use the XML DOM to loop through the document, (3) Extract values and store in variables
- Using JSON: (1) Fetch a JSON string, (2) JSON.Parse the JSON string

In JavaScript, you can write string values with double or single quotes. JSON only allows double quotes.



```
Example1 = {"firstName":"John", "lastName":"Doe"};
```

```
Example 2 = 
{
	"employees":[
	  {"firstName":"John", "lastName":"Doe"},
	  {"firstName":"Anna", "lastName":"Smith"},
	  {"firstName":"Peter", "lastName":"Jones"}
	]
};
```
Example2 = 
{
    "employee":{"name":"John", "age":30, "city":"New York"}
};

Example3 = 
{
    "employees":["John", "Anna", "Peter"]
};

Example4 = 
{"employees":[
  { "firstName":"John", "lastName":"Doe" },
  { "firstName":"Anna", "lastName":"Smith" },
  { "firstName":"Peter", "lastName":"Jones" }
]}

This example is a JSON string: ``` '{"name":"John", "age":30, "car":null}' ```
It defines an object with 3 properties: name, age, car. Each property has a value.


## JSON.parse()

JavaScript has a built in function for converting JSON strings into JavaScript objects:


## JSON.stringify()

JavaScript also has a built in function for converting an object into a JSON string:


## Converting JSON Text to a JavaScript Object
```
//A Javascript string:
let text = '{ "employees" : [' +
'{ "firstName":"John" , "lastName":"Doe" },' +
'{ "firstName":"Anna" , "lastName":"Smith" },' +
'{ "firstName":"Peter" , "lastName":"Jones" } ]}'; 

//Convert the string into a JavaScript object:
const obj = JSON.parse(text);

console.log(obj.employees[1].firstName);
console.log(obj.employees[1].lastName);
```


