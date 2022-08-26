## HTML Data-* attribute

```
<div data-category="cars">BMW</div>
<div data-category="cars">Merc</div>
<div data-category="cars">VW</div>

const items = document.querySelectorAll('[data-category]');
console.log(items);

items.forEach(item => {
	console.log(item.dataset.category);
});
```

## The Switch Conditional

It can be a much cleaner, more legible alternative to a long if-else if-else:

```
switch (expression) {
 
  case value1:
  // Execute these statements.
  break;
  
  case value2:
  // Execute these statements instead.
  break;
  
  default:
  // No, execute these statements.
  break;

}
```

A fallthrough is where multiple cases have the same resulting statements, made possible by not using a break for every case:

```
switch (weekday) {

  case 'Monday':
  case 'Wednesday':
  case 'Friday':
  // Execute these statements.
  break;
  
  case 'Tuesday':
  case 'Thursday':
  // Execute these statements instead.
  break;
  
  default:
  // The default statements.
  break;

}
```

In that code, if the weekday variable has a value of Monday, Wednesday, or Friday, the first set of statements will be executed. If it has a value of Tuesday or Thursday, the second set will apply. If weekday has any other value, including but not limited to Saturday and Sunday, the default statements will be executed.

(To be clear, however, when you only have two cases, you shouldn’t be using a switch.)



## Ternary or trinary operator 

It has three components. Its syntax is:

```
(condition) ? return_if_true : return_if_false;

var even = ( (n % 2) === 0) ? true : false;

alert(((myVar !== undefined) ? 'Has a value' : 'Does not have a value'));
var msg = 'The number ' + n + ' is ' + (( (n % 2) == 0) ? 'even' : 'odd');
```

## The while Loop

The second primary type of loop in JavaScript is a while loop. Its syntax is much more straightforward:

```
while (condition) {
  // Statements to be executed.
}
```

A counterpart to the while loop is do...while:

```
do {
  // Statements to be executed.
} while (condition);
```

Unlike the while loop, the do...while loop will always be executed at least once, as its condition is not checked until after the first, and every subsequent, execution. Do note that there’s a semicolon that terminates the construct, after the condition.


Along with the conditionals and loops, there are a couple of useful control statements to be familiar with. You’ve already seen one: break, used to exit a switch conditional. It can also be used to exit a loop:

```
while (condition) {
  if (some_other_condition) break;
}
```

## Creating Arrays

```
var myList = new Array(1, 2, 3);
var people = new Array('Fred', 'Daphne', 'Velma', 'Shaggy');
var options = new Array(true, false);

var myVar = [];
var myList = [1, 2, 3];
var people = ['Fred', 'Daphne', 'Velma', 'Shaggy'];

var collection = [1, 'Fred', 'Daphne', 2, false];

var people = ['Fred', 'Daphne', 'Velma', 'Shaggy']; // Then try console.log(people); alert(people); alert(people[0]);
```

## Removing Array Elements

```
delete people[0];
```

## Adding Array Elements

### push()
```
var primes = [];
primes.push(1); // [1]
primes.push(3, 5, 7); // [1, 3, 5, 7]
```

When using push(), if a value being pushed onto an array is itself an array, the new value will be a multidimensional array.

### unshift()
unshift() forces new items onto the front of the array, pushing the array’s existing elements back as needed:

```
var primes = [3, 5, 7]; // [3, 5, 7]
primes.unshift(1); // [1, 3, 5, 7]
```

## Removing elements from an array

### pop()

`pop()` removes the last item from the array and returns it:

```
var primes = [1, 3, 5, 7]; // [1, 3, 5, 7]
primes.pop(); // [1, 3, 5]
```

Because this method also returns the element being removed, that value can be assigned to another variable or used in other ways:

```
var primes = [1, 3, 5, 7]; // [1, 3, 5, 7]
var n = primes.pop(); // n == 7; primes == [1, 3, 5];
```

### shift()

`shift()` removes the first element from the array and returns it. `shift()` is the opposite of `unshift()`.

### splice()

`splice()` lets you cut out elements from the middle of an array, or add new elements there.

`splice()` allows you both cut elements out of an array and insert new ones at the same time. 

For example, this code removes the first element:

```
var people = ['Fred', 'Daphne', 'Velma', 'Shaggy'];
people.splice(0,1); // ['Daphne', 'Velma', 'Shaggy']
```

Note that this method returns the element(s) being removed from the array. Moreover, splice() returns the element(s) as an array, regardless of how many elements are spliced from the original:

```
var people = ['Fred', 'Daphne', 'Velma', 'Shaggy'];
var person = people.splice(0,1); // person == ['Fred']
```

This next bit of code does not remove any elements, but adds two new values as the third and fourth items in the array:
```
var people = ['Fred', 'Daphne', 'Velma', 'Shaggy'];
people.splice(2, 0, 'Charlie', 'Mac');
```

This next bit of code does not remove any elements, but adds two new values as the third and fourth items in the array:

```
var people = ['Fred', 'Daphne', 'Velma', 'Shaggy'];
people.splice(2, 0, 'Charlie', 'Mac');
```

If you provide a negative starting point, the alteration will begin counting backward from the end of the array (Figure 6.19):

```
var people = ['Fred', 'Daphne', 'Velma', 'Shaggy'];
people.splice(-1, 1);
```

### slice()

`slice()` never affects the original array and always returns an array, even if it’s an array of only one element.


`slice()` takes a starting point (an indexed position in the array) and an optional ending point and returns the corresponding element(s):

```
var primes = [1, 3, 5, 7]; // [1, 3, 5, 7]
var twoPrimes = primes.slice(0,2);
// primes == [1, 3, 5, 7]; twoPrimes == [1, 3];

var primes = [1, 3, 5, 7]; // [1, 3, 5, 7]
var aPrime = primes.slice(-2);  // [5, 7]
var bPrime = primes.slice(-2, -1); // [5]
```


## Multidimensional Arrays

```
var grid = [[2, 4, 6, 8], [1, 3, 5]];
Each subarray has its own length property, too:
grid.length; // 2
grid[0].length; // 4
grid[1].length; // 3
```

To reference an element in an inner array, follow the primary array name, plus the appropriate index, followed by the inner array’s index:
```
grid[0][0]; // 2, first item in the first subarray
grid[1][2]; // 5, third item in the second subarray
```
Another alternative to push() is concat(), which performs concatenation for arrays. It also takes one or more values, but unlike push(), arrays present in the values to be added will be expanded to separate elements and then added:

var primes = [];
primes.concat(1, [3, 5, 7]); // [1, 3, 5, 7]
In this regard, the concat() method can be used to flatten multidimensional arrays into a one-dimensional array.


### Loop through a multidimensional array

Use nested for loops:

```
for (var i = 0, count1 = grid.length; i < count; i++) {

  for (var j = 0, count2 = grid[i].length; j < count2; j++) {
    // Use grid[i][j].
  } // End of inner for loop.

} // End of outer for loop.
```


## Prototypes

```
function Person(name,age) {
  this.name = name;
  this.age = age;
}

Person.prototype.greet = function(){
  console.log("Hello, my name is " + this.name);
}

const alberto = new Person("Alberto", 26);
const caroline = new Person("Caroline",26);

alberto.greet();
// Hello, my name is Alberto
caroline.greet();
// Hello, my name is Caroline
```

We added a new method to the prototype in order to make it accessible to all the new instances of Person that we created.


## Create a class

There are two ways of creating a class: 
1. class declaration  
2. class expression

```
// class declaration
class Person {

}

// class expression
const person = class Person {
}
```

We only need a method called constructor:

```
class Person {
  constructor(name,age){
    this.name = name;
    this.age = age;
  }
  greet(){
    console.log(`Hello, my name is ${this.name} and I am ${this.age} years old` );
  } // no commas in between methods
  farewell(){
    console.log("goodbye friend");
  }
}

const alberto = new Person("Alberto",26);

alberto.greet(); // Hello, my name is Alberto and I am 26 years old
alberto.farewell(); // goodbye friend
```

But what if we want a method that can only be accessed by the class itself?

```
class Person {
  constructor(name,age){
    this.name = name;
    this.age = age;
  }
  static info(){

 console.log("I am a Person class, nice to meet you");
  }
}
const alberto = new Person("Alberto",26);

alberto.info(); // TypeError: alberto.info is not a function

Person.info(); // I am a Person class, nice to meet you
```

## set and get

We can use setter and getter methods to set and get values inside our class:

```
class Person {
  constructor(name,surname) {
    this.name = name;
    this.surname = surname;
    this.nickname = "";
  }
  set nicknames(value){
    this.nickname = value;
    console.log(this.nickname);
  }
  get nicknames(){
     console.log(`Your nickname is ${this.nickname}`);
  }
}

const alberto = new Person("Alberto","Montalesi");

// first we call the setter
alberto.nicknames = "Albi";
// "Albi"

// then we call the getter
alberto.nicknames;
// "Your nickname is Albi"
```


## Extending our class

What if we want to have a new class that inherits from our previous one? We use extends keyword for this purpose.

```
// our initial class
class Person {
  constructor(name,age){
    this.name = name;
    this.age = age;
  }
  greet(){
    console.log(`Hello, my name is ${this.name} and I am ${this.age} years old` );
  }
}

// our new class
class Adult extends Person {
  constructor(name,age,work){
    super(name,age); 
    // we basically have to create a new Person before we create a new Adult and the super() 
    // constructor will do exactly that. Why did we set super(name,age) ? Because our Adult class 
    // inherits name and age from the Person therefore we don't need to redeclare them.
    // Super will simply create a new Person for us.
    this.work = work;
  }
}

const alberto = new Adult("Alberto",26,"software developer");
```

## Extending Arrays

```
/ we create a new `class`room
const my`class` = new `class`room('1A',[
  {name: "Tim", mark: 6},
  {name: "Tom", mark: 3},
  {name: "Jim", mark: 8},
  {name: "Jon", mark: 10},]
);

class `class`room extends Array {
  // we use rest operator to grab all the students
  constructor(name, ...students){
    // we use spread to place all the students in the array individually otherwise we would push an array into an array
    super(...students);
    this.name = name;
    // we create a new method to add students
  }
  add(student){
    this.push(student);
  }
}
const my`class` = new `class`room('1A',
  {name: "Tim", mark: 6},
{name: "Tom", mark: 3},
  {name: "Jim", mark: 8},
  {name: "Jon", mark: 10},
);

// now we can call
my`class`.add({name: "Timmy", mark:7});
my`class`[4];
// Object { name: "Timmy", mark: 7 }

// we can also loop over with for of
for(const student of my`class`) {
  console.log(student);
  }
// Object { name: "Tim", grade: 6 }
// Object { name: "Tom", grade: 3 }
// Object { name: "Jim", grade: 8 }
// Object { name: "Jon", grade: 10 }
// Object { name: "Timmy", grade: 7 }
```

## Synchronous Javascript 

JavaScript works synchronously which means that each block of code will be executed after the previous one.

const data = fetch(‘your-api-url-goes-here’);
console.log(“Finished”);
console.log(data);

In case of synchronous code we would expect the subsequent line to be called only after the fetch has been complete, but in reality, what is going to happen is that fetch will be called and straight away and the subsequent two console.log will also be called, resulting in the last one console.log(data) to return undefined.

This happens because fetch performs asynchronously, which means that the code won't stop running once it hits that line but, instead, will continue executing.

What we need, is a way of waiting until fetch returns us something before we continue executing our code.

To avoid this we would use callbacks or promises.

You may have heard of something called callback hell, which is something that happens when we try to write asynchronous code as if it was synchronous, meaning that we try to chain each block of code after the other. In simple words it would something like: do A, If A do B, if B do C and so on and so forth.

## Promises

Promises will help us escape callback "hell" and improve our code.

A Promise is an object representing the eventual completion or failure of an asynchronous operation.

```
const myPromise = new Promise((resolve, reject) => {
  resolve("The value we get from the promise");
});

myPromise.then(
  data => {
    console.log(data);
  });
// The value we get from the promise
```

We immediately resolved our promise and can see the result in the console.

```
const myPromise = new Promise((resolve, reject) => {
  setTimeout(() => {
      resolve("The value we get from the promise");
    }, 2000);
});

myPromise.then(
  data => {
    console.log(data);
  });
// after 2 seconds ...
// The value we get from the promise

const myPromise = new Promise((resolve, reject) => {
  resolve();
});

myPromise
  .then(data => {
    throw new Error("ooops");
    console.log("first value");
  })
  .catch(() => {
    console.log("catch an error");
  })
  .then(data => {
  console.log("second value");
  });
  // catch an error
  // second value
```

## Generator

A generator function is a function that we can start and stop, for an indefinite amount of time - and restart, with the possibility of passing additional data later on.

```
function* fruitList(){
  yield 'Banana';
  yield 'Apple';
  yield 'Orange';
}

const fruits = fruitList();

fruits; // Generator
fruits.next(); // Object { value: "Banana", done: false }
fruits.next(); // Object { value: "Apple", done: false }
fruits.next(); // Object { value: "Orange", done: false }
fruits.next(); // Object { value: undefined, done: true }


// create an array of fruits
const fruitList = ['Banana','Apple','Orange','Melon','Cherry','Mango'];

// create our looping generator
function* loop(arr) {
  for (const item of arr) {
    yield `I like to eat ${item}s`;
  }
}

const fruitGenerator = loop(fruitList);
fruitGenerator.next(); // Object { value: "I like to eat Bananas", done: false }
fruitGenerator.next(); // Object { value: "I like to eat Apples", done: false }
fruitGenerator.next().value; // "I like to eat Oranges"
```

## Set

A Set is an Object where we can store unique values of any type.

We have two ways of iterating over a Set: 
1. using .next()
2. using a for of loop.

We can use a Set to remove duplicates from an Array, since we know it can only hold unique values.

A Map is similar to a Set, but they have key/value pairs.


includes() will return true if our array includes a certain element, or false if it doesn't:

```
let array = [1,2,4,5];

array.includes(2); // true

array.includes(3); // false
```
