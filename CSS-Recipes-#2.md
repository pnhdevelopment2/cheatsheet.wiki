## Popup box
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <style>

.overlay {
  position: fixed;
  top: 0;
  bottom: 0;
  left: 0;
  right: 0;
  background: rgba(0, 0, 0, 0.7);
  visibility: hidden;
  opacity: 0;
}
.overlay:target {
  visibility: visible;
  opacity: 1;
}

.popup {
  margin: 70px auto;
  padding: 20px;
  background: #fff;
  position: relative;
  width: 70%;
  border-radius: 10px;
}

.popup h2 {
  margin-top: 0;
}
.popup .close {
  position: absolute;
  top: 20px;
  right: 30px;
  font-size: 30px;
  font-weight: bold;
  text-decoration: none;
}

.popup .content {
  max-height: 30%;
  overflow: auto;
}

  </style>
</head>
<body>

  <h1>Popup/Modal Windows without JavaScript</h1>
  <a class="button" href="#popup1">Let me Pop up</a>


<div id="popup1" class="overlay">
  <div class="popup">
    <h2>Here i am</h2>
    <a class="close" href="#">&times;</a>
    <div class="content">
      Thank to pop me out of that button, but now i'm done so you can close this window.
    </div>
  </div>
</div>

</body>
</html>
```

## Fontawesome Icons
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <link rel="stylesheet" type="text/css" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.1.2/css/all.min.css">
  <style>
    .fa-ul i{
      color: red;
    }
  </style> 
</head>
<body>
  
  <ul class="fa-ul">
    <li><span class="fa-li"><i class="fa-solid fa-check-square"></i></span>List icons can</li>
    <li><span class="fa-li"><i class="fa-solid fa-check-square"></i></span>be used to</li>
    <li><span class="fa-li"><i class="fa-solid fa-spinner fa-pulse"></i></span>replace bullets</li>
    <li><span class="fa-li"><i class="fa-regular fa-square"></i></span>in lists</li>
  </ul>
</body>
</html>
```

## Underline Hover
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Document</title>
  <style>
  body,html {
  margin: 0;
  font: bold 14px/1.4 'Open Sans', arial, sans-serif;
  background: #000;
}
ul { 
  margin: 150px auto 0; 
  padding: 0; 
  list-style: none; 
  display: table;
  width: 600px;
  text-align: center;
}
li { 
  display: table-cell; 
  position: relative; 
  padding: 15px 0;
}
a {
  color: #fff;
  text-transform: uppercase;
  text-decoration: none;
  letter-spacing: 0.15em;
  
  display: inline-block;
  padding: 15px 20px;
  position: relative;
}
a:after {    
  background: none repeat scroll 0 0 transparent;
  bottom: 0;
  content: "";
  display: block;
  height: 2px;
  left: 50%;
  position: absolute;
  background: #fff;
  transition: width 0.3s ease 0s, left 0.3s ease 0s;
  width: 0;
}
a:hover:after { 
  width: 100%; 
  left: 0; 
}
@media screen and (max-height: 300px) {
	ul {
		margin-top: 40px;
	}
}
  </style>
</head>
<body>
  
<ul>
  <li><a href="#">About</a></li>
  <li><a href="#">Portfolio</a></li>
  <li><a href="#">Blog</a></li>
  <li><a href="#">Contact</a></li>
</ul>
  
</body>
</html>
```


## Sticky Footer #1

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <style>
    body {
      display: flex;
      flex-direction: column;
      min-height: 100vh;
      margin: 0;
    }

    header, footer {
      flex-grow: 0;
      flex-shrink: 0;
      flex-basis: auto;
      background: lightblue;
    }

    main {
      flex-grow: 1;
      flex-shrink: 0;
      flex-basis: auto;
    }
  </style>
</head>


<body>
  <header><h2>Header</h2></header>
  <main>
    <p>Content goes here...</p>
  </main>
  <footer><h2>Sticky Footer</h2></footer>
</body>


</html>
```

## Sticky Footer #2
```
<!doctype html>

<html lang="en">

<head>
    <meta charset="utf-8">
    <!-- this is an example from the MDN Layout Cookbook -->
    <title>CSS Cookbook: sticky footer</title>
    <style>

        * {
            box-sizing: inherit;
        }

        html {
            height:100%;
            box-sizing: border-box;
        }

        body {
            height:100%;
            background-color: #fff;
            color: #333;
            font: 1.2em / 1.5 Helvetica Neue, Helvetica, Arial, sans-serif; /*font-size: 1.2em; line-height:  1.5; */
            padding: 0;
            margin: 0;
        }

        

        section {
            height: 100%
        }

        .wrapper {
            min-height: 100%;
            display: grid;
            grid-template-rows: auto 1fr auto;
        }

        .page-header, .page-footer {
            background-color: rgb(75, 70, 74);
            color: #fff;
            padding: 20px;
        }

        .page-body {
            padding: 20px;
        }
        
    </style>



</head>

<body>
    <section>
        <div class="wrapper">
            <header class="page-header">This is the header</header>
            <main class="page-body">
                <p>Main page content here, add more if you want to see the footer push down.</p>
            </main>
            <footer class="page-footer">Sticky footer</footer>
        </div>
    </section>
</body>
</html>
```


## Sticky Footer #3
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <style>
        html, body {
    box-sizing: border-box;
    height: 100%;
    padding: 0;
    margin: 0;
}
.wrapper {
    box-sizing: border-box;
    min-height: 100%;
    display: flex;
    flex-direction: column;
}
.page-header, .page-footer {
    flex-grow: 0;
    flex-shrink: 0;
}
.page-body {
    flex-grow: 1;
}
    </style>
</head>
<body>
    <div class="wrapper">
    <header class="page-header">This is the header</header>
    <main class="page-body">
        <p>Main page content here, add more if you want to see the footer push down.</p>
    </main>
    <footer class="page-footer">Sticky footer</footer>
</div>
</body>
</html>
```

## Quotes and Images in Text
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <style>
    body{
      margin: 1rem;
    }

    article{
      max-width: 960px;
      margin: auto;
      text-align: justify;
    }

    blockquote{
      font-style: italic;
      font-size: 1.5rem;
      width: 12rem;
      text-align: left;
      color: chocolate;
      display: block;
    	margin: auto;
    }
    img{
    	display: block;
    	margin: auto;
    }

    @media only screen and (min-width: 960px) {
      h1{
        margin-left: 60px;
      }
      p{
        margin-left: 60px;
        margin-right: 60px;
      }
      blockquote{
	    	text-align: left;
	      display: inline-block;
	      float: left;
	      margin-left: 0;
      	margin-right: 20px;
	    }
      .cat-one{
        float:left; margin-right: 20px;
      }
      .cat-two{
        float:right; margin-left: 20px;
      }

    }

  </style>
</head>
<body>

<article>
  <h1>Hello world</h1>
  <p>Lorem ipsum dolor, sit amet, consectetur adipisicing elit. Porro libero mollitia quam quis maiores dolores quo molestias exercitationem repudiandae totam ex aut laborum optio perferendis officia id placeat consequuntur, voluptates!Lorem ipsum dolor, sit amet, consectetur adipisicing elit. Porro libero mollitia quam quis maiores dolores quo molestias exercitationem repudiandae totam ex aut laborum optio perferendis officia id placeat consequuntur, voluptates!</p>
  <img src="http://placekitten.com/200/300" alt="" class="cat-one">
  <p>Lorem ipsum dolor, sit ames officia id placeat consequuntur, voluptates!</p>
  <p>Lorem ipsum dolor, sit amet, consectetur adipisicing elit. Porro libero mollitia quam quis maiores dolores quo molestias exercitationem repudiandae totam ex aut laborum optio perferendis officia id placeat consequuntur, voluptates!Lorem ipsum dolor, sit amet, consectetur adipisicing elit. Porro libero mollitia quam quis maiores dolores quo molestias exercitationem repudiandae totam ex aut laborum optio perferendis officia id placeat consequuntur, voluptates!</p>
  <img src="http://placekitten.com/400/200" alt="" class="cat-two">
  <p>Lorem ipsum dolorexercitationem repudiandae totam ex aut laborum optio perferendis officia id placeat consequuntur, voluptates!</p>
  <p>Lorem ipsum dolor, sit amet, consectetur adipisicing elit. Porro libero mollitia quam quis maiores dolores quo molestias exercitationem repudiandae totam ex aut laborum optio perferendis officia id placeat consequuntur, voluptates!Lorem ipsum dolor, sit amet, consectetur adipisicing elit. Porro libero mollitia quam quis maiores dolores quo molestias exercitationem repudiandae totam ex aut laborum optio perferendis officia id placeat consequuntur, voluptates!</p>
  <blockquote>
    "But web browsers aren’t like web servers." <br>
    &mdash; Jeremy Keith, <cite>Mental models</cite> 
  </blockquote>
  <p>Lorem ipsum dolorexercitationem repudiandae totam ex aut laborum optio perferendis officia id placeat consequuntur, voluptates!</p>
  <p>Lorem ipsum dolor, sit amet, consectetur adipisicing elit. Porro libero mollitia quam quis maiores dolores quo molestias exercitationem repudiandae totam ex aut laborum optio perferendis officia id placeat consequuntur, voluptates!Lorem ipsum dolor, sit amet, consectetur adipisicing elit. Porro libero mollitia quam quis maiores dolores quo molestias exercitationem repudiandae totam ex aut laborum optio perferendis officia id placeat consequuntur, voluptates!</p>
  <p>Lorem ipsum dolor, sit amet, consectetur adipisicing elit. Porro libero mollitia quam quis maiores dolores quo molestias exercitationem repudiandae totam ex aut laborum optio perferendis officia id placeat consequuntur, voluptates!</p>
</article>

</body>
</html>
```

## Counter #1

```
<!DOCTYPE html>
<html>
<head>
<style>
ol {
  counter-reset: section;
  list-style-type: none;
}

li::before {
  counter-increment: section;
  content: counters(section,".") " ";
}
</style>
</head>
<body>

<ol>
  <li>item</li>
  <li>item   
  <ol>
    <li>item</li>
    <li>item</li>
    <li>item
    <ol>
      <li>item</li>
      <li>item</li>
      <li>item</li>
    </ol>
    </li>
    <li>item</li>
  </ol>
  </li>
  <li>item</li>
  <li>item</li>
</ol>

<ol>
  <li>item</li>
  <li>item</li>
</ol>

</body>
</html>
```
## Counter #2

```
<!DOCTYPE html>
<html>
<head>
<style>
body {
  counter-reset: section;
}

h1 {
  counter-reset: subsection;
}

h1::before {
  counter-increment: section;
  content: "Section " counter(section) ". ";
}

h2::before {
  counter-increment: subsection;
  content: counter(section) "." counter(subsection) " ";
}
</style>
</head>
<body>


<h1>HTML/CSS Tutorials</h1>
<h2>HTML</h2>
<h2>CSS</h2>
<h2>Bootstrap</h2>
<h2>W3.CSS</h2>

<h1>Scripting Tutorials</h1>
<h2>JavaScript</h2>
<h2>jQuery</h2>
<h2>React</h2>

<h1>Programming Tutorials</h1>
<h2>Python</h2>
<h2>Java</h2>
<h2>C++</h2>

</body>
</html>
```
## Counter #3

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Document</title>
  <style>
  div.list {
  counter-reset: list-number;
}
div.list div:before {
  counter-increment: list-number;
  content: counter(list-number);
  
  margin-right: 10px;
  margin-bottom:10px;
  width:35px;
  height:35px;
  display:inline-flex;
  align-items:center;
  justify-content: center;
  font-size:16px;
  background-color: white;
  border-radius:50%;
  color: black;
  border: 1px solid black;
}
  </style>
</head>
<body>
  
<div class="list-wrap">
  <div class="list">
    <div>My first item</div>
    <div>My second item</div>
    <div>My third item</div>
  </div>
</div>
 
</body>
</html>
```
## Counter #4
```
<!DOCTYPE html>
<html>

  <head>
    <meta charset="utf-8">
    <title>Introduction to CSS Counters</title>
    <style>
      body{
        font-family: "Calibri";
      }
    
ol {
  counter-reset: footnote;
  list-style: none;
  padding: 0;
}
ol li{ 
  counter-increment: footnote;
  display: inline-block;
  margin-right: 0.5rem;
}

ol li::before {
  content: "(" counter(footnote) ") ";
  font-weight: bold;
}
</style> 

</head>

  <body>

    <footer>
      <h1>Footnotes</h1>
      <ol>
        <li>Or <i>Lorem ipsum dolor</i></li>
        <li>Possibly <i>Sdd ipsffum dolor</i></li>
        <li>Or <i>Dsdf ipsum dolor</i></li>
      </ol>
    </footer>
    
  </body>

</html>
```
## Counter #5
```
<!DOCTYPE html>
<html>

  <head>
    <meta charset="utf-8">
    <title>Introduction to CSS Counters</title>
<style>
body {
  counter-reset: sectionCounter;
}  
section {
  counter-increment: sectionCounter;
}
h2::before {
  content: counter(sectionCounter) ". ";
}
</style> 

</head>

  <body>
    <section>
      <h2>Ratings</h2>
      Insert a table with reptile ratings on it...
    </section>

    <section>
      <h2>Alligators</h2>
      Insert facts about alligators here...
    </section>

    <section>
      <h2>Turtles</h2>
      Insert facts about turtles here...
    </section>

    <section>
      <h2>Snakes</h2>
      Insert facts about snakes here...
    </section>
  </body>

</html>
```
## Counter #6
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <style>
    
    .number-circle-list {
   list-style: none;
   padding-left: 1rem;
   counter-reset: circle-counter;
}
 .number-circle-list--list-item {
   counter-increment: circle-counter;
   margin-bottom: 0.25rem;
}
 .number-circle-list--list-item:before {
   content: counter(circle-counter);
   background-color: #e1e1e1;
   width: 1.5rem;
   height: 1.5rem;
   border-radius: 50%;
   display: inline-block;
   font-size: 0.75rem;
   line-height: 1.5rem;
   color: black;
   text-align: center;
   margin-right: 0.5rem;
   position: relative;
   top: -2px;
}
 .number-circle-list--list-item:last-child {
   margin-bottom: 0;
}
 .number-circle-list--list-item .number-circle-list--list-item {
   margin-left: 0.25rem;
}
 .number-circle-list--primary-color .number-circle-list--list-item:before {
   background-color: #0d5cab;
   color: white;
}
 .number-circle-list--secondary-color .number-circle-list--list-item:before {
   background-color: #72c267;
   color: white;
}
 .number-circle-list--tertiary-color .number-circle-list--list-item:before {
   background-color: #168dde;
   color: white;
}
 html {
   font-size: 16px;
}
 body {
   margin: 1rem;
}
 

  </style>
</head>
<body>
  
  <div class="band band--white">
    <div class="inner band--inner">
        <div class="row">
            <div class="col">
                <h2>Default</h2>
                <h3>Unordered</h3>
                <ul class="number-circle-list">
                    <li class="number-circle-list--list-item">Unordered list - first list item</li>
                    <li class="number-circle-list--list-item">Unordered list - second list item</li>
                    <li class="number-circle-list--list-item">Unordered list - third list item</li>
                </ul>
                <h3>Ordered</h3>
                <ol class="number-circle-list">
                    <li class="number-circle-list--list-item">Ordered list - first list item</li>
                    <li class="number-circle-list--list-item">Ordered list - second list item</li>
                    <li class="number-circle-list--list-item">Ordered list - third list item</li>
                </ol>
            </div>
            <div class="col">
                <h2>Primary Color</h2>
                <h3>Unordered</h3>
                <ul class="number-circle-list number-circle-list--primary-color">
                    <li class="number-circle-list--list-item">Unordered list - first list item</li>
                    <li class="number-circle-list--list-item">Unordered list - second list item</li>
                    <li class="number-circle-list--list-item">Unordered list - third list item</li>
                </ul>
                <h3>Ordered</h3>
                <ol class="number-circle-list number-circle-list--primary-color">
                    <li class="number-circle-list--list-item">Ordered list - first list item</li>
                    <li class="number-circle-list--list-item">Ordered list - second list item</li>
                    <li class="number-circle-list--list-item">Ordered list - third list item</li>
                </ol>
            </div>
            <div class="col">
                <h2>Secondary Color</h2>
                <h3>Unordered</h3>
                <ul class="number-circle-list number-circle-list--secondary-color">
                    <li class="number-circle-list--list-item">Unordered list - first list item</li>
                    <li class="number-circle-list--list-item">Unordered list - second list item</li>
                    <li class="number-circle-list--list-item">Unordered list - third list item</li>
                </ul>
                <h3>Ordered</h3>
                <ol class="number-circle-list number-circle-list--secondary-color">
                    <li class="number-circle-list--list-item">Ordered list - first list item</li>
                    <li class="number-circle-list--list-item">Ordered list - second list item</li>
                    <li class="number-circle-list--list-item">Ordered list - third list item</li>
                </ol>
            </div>
            <div class="col">
                <h2>Tertiary Color</h2>
                <h3>Unordered</h3>
                <ul class="number-circle-list number-circle-list--tertiary-color">
                    <li class="number-circle-list--list-item">Unordered list - first list item</li>
                    <li class="number-circle-list--list-item">Unordered list - second list item</li>
                    <li class="number-circle-list--list-item">Unordered list - third list item</li>
                </ul>
                <h3>Ordered</h3>
                <ol class="number-circle-list number-circle-list--tertiary-color">
                    <li class="number-circle-list--list-item">Ordered list - first list item</li>
                    <li class="number-circle-list--list-item">Ordered list - second list item</li>
                    <li class="number-circle-list--list-item">Ordered list - third list item</li>
                </ol>
            </div>
        </div>
    </div>
</div>

</body>
</html>
```


## Counter #7

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Document</title>
  <style>
  
ul {
  counter-reset: section;
  list-style: none;
}

li {
  margin: 0 0 10px 0;
  line-height: 40px;
}

li:before {
  content: counter(section);
  counter-increment: section;
  display: inline-block;
  width: 40px;
  height: 40px;
  margin: 0 20px 0 0;
  border: 1px solid black;
  border-radius: 100%;
  text-align: center;
}
  </style>
</head>
<body>
  <ul>
    <li>First item</li>
    <li>Second item</li>
  </ul>
</body>
</html>
```

## Counter #8
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <style>
    body { font-family: Helvetica; }

div {
  width: 300px;
  margin: auto;
}

p {
  border-top: 2px dashed;
  border-color: blue !important;
  margin:0; padding: 30px;
  counter-increment: section;
  position: relative;
}



p:nth-child(even):before {
  content: counter(section);
  right: 100%; 
  margin-right: -20px;
  position: absolute;
  border-radius: 50%;
  padding: 10px;
  height: 20px;
  width: 20px;
  background-color: blue;
  text-align:center;
  color: white;
  font-size: 110%;
}

p:nth-child(odd):before {
  content: counter(section);
  left: 100%; 
  margin-left: -20px;
  position: absolute;
  border-radius: 50%;
  padding: 10px;
  height: 20px;
  width: 20px;
  background-color: blue;
  text-align:center;
  color: white;
  font-size: 110%;
}



p:nth-child(even) {
  border-left: 2px dashed;
  border-top-left-radius: 30px;
  border-bottom-left-radius: 30px;
  margin-right: 30px; 
  padding-right: 0;
}

p:nth-child(odd) {
  border-right: 2px dashed;
  border-top-right-radius: 30px;
  border-bottom-right-radius: 30px;
  margin-left: 30px; 
  padding-left: 0;
}

p:first-child {
  border-top: 0;
  border-top-right-radius:0;
  border-top-left-radius:0;
}

p:last-child {
  border-bottom-right-radius:0;
  border-bottom-left-radius:0;
}

  </style>
</head>
<body>
  
<div>
  <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Adipisci, iste iusto quas eligendi corporis id eius corrupti temporibus velit? Molestias harum voluptatibus veritatis explicabo ut velit deserunt, saepe sit commodi?</p>
<p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Adipisci, iste iusto quas eligendi corporis id eius corrupti temporibus velit? Molestias harum voluptatibus veritatis explicabo ut velit deserunt, saepe sit commodi?</p>
<p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Adipisci, iste iusto quas eligendi corporis id eius corrupti temporibus velit? Molestias harum voluptatibus veritatis explicabo ut velit deserunt, saepe sit commodi?</p>
<p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Adipisci, iste iusto quas eligendi corporis id eius corrupti temporibus velit? Molestias harum voluptatibus veritatis explicabo ut velit deserunt, saepe sit commodi?</p>
<p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Adipisci, iste iusto quas eligendi corporis id eius corrupti temporibus velit? Molestias harum voluptatibus veritatis explicabo ut velit deserunt, saepe sit commodi?</p>
  
</div>


</body>
</html>
```

## Combinators

A combinator is something that explains the relationship between the selectors.

There are four different combinators in CSS:

1. Descendant Selector (space)
2. Child Selector (>)
3. Adjacent Sibling Selector (+)
4. General Sibling Selector (~)

* Descendant Selector (space)
For example: ```div.container p {  font-size: 20px; }``` will target all ```<p>``` tags within container div

* Child Selector (>)
For example: ```div.container > p {  font-size: 20px; }``` will only target ```<p>``` tags that are direct children of container div

* Adjacent Sibling Selector (+)
For example: ```div + p { background-color: yellow; }``` will select the ```<p>``` tag that is directly next to the div (and not at a higher or lower nesting than that div)

* General Sibling Selector (~)
For example: ```div ~ p { background-color: yellow; }``` will select all the ```<p>``` tags that come AFTER the div (and not at a higher or lower nesting than that div)

## '@' symbol in CSS

@ is used to define a rule.

- @import
 * ``` @import "navigation.css"; /* Using a string */ ```
 * ``` @import url("navigation.css"); /* Using a url */ ```
 * ``` @import "printstyle.css" print;  /* Import the "printstyle.css" style sheet ONLY if the media is print */ ```
 * ``` @import "mobstyle.css" screen and (max-width: 768px); //Import the "mobstyle.css" style sheet ONLY if the media is screen and the viewport is maximum 768 pixels```

The above is an at-rule. Other at-rules include:
- @page
- @media
- @font-face
- @charset
- @namespace



## Some CSS Selectors
- ```[attribute*=value]``` Example: ```a[href*="w3schools"]``` Action: Selects every <a> element whose href attribute value contains the substring "w3schools"
- ```[attribute=value]```  Example: ```[target=_blank]```      Action: Selects all elements with target="_blank"
- ```[attribute~=value]``` Example: ```[title~=flower]```      Action: Selects all elements with a title attribute containing the word "flower"
- ```[attribute|=value]``` Example: ```[lang|=en]```           Action: Selects all elements with a lang attribute value equal to "en" or starting with "en-"
- ```[attribute^=value]``` Example: ```a[href^="https"]```     Action: Selects every <a> element whose href attribute value begins with "https"
- ```[attribute$=value]``` Example: ```a[href$=".pdf"]```      Action: Selects every <a> element whose href attribute value ends with ".pdf"

