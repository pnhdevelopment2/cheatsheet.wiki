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
<ul>
  <li><a href="#">About</a></li>
  <li><a href="#">Portfolio</a></li>
  <li><a href="#">Blog</a></li>
  <li><a href="#">Contact</a></li>
</ul>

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
      display: inline-block;
      float: left;
      margin-left: 0;
      margin-right: 20px;
      color: chocolate;
    }

    @media only screen and (min-width: 960px) {
      h1{
          margin-left: 60px;
        }
        p{
          margin-left: 60px;
          margin-right: 60px;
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
<div class="list-wrap">

  <div class="list">
    <div>My first item</div>
    <div>My second item</div>
    <div>My third item</div>
  </div>
  
</div>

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
  counter-reset: muffins;
  list-style: none;
  padding: 0;
}
ol li{ 
  counter-increment: muffins;
  display: inline-block;
  margin-right: 0.5rem;
}

ol li::before {
  content: "(" counter(muffins) ") ";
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
<ul>
  <li>First item</li>
  <li>Second item</li>
</ul>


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
For example: ```div + p { background-color: yellow; }``` will select the ```<p>``` tags that come AFTER the div (and not at a higher or lower nesting than that div)

## '@' symbol in CSS

@ is used to define a rule.
```
@import
@page
@media
@font-face
@charset
@namespace
```
The above are called at-rules.


## Breadcrumbs #1

```

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>

  <style>
a{
  text-decoration: none;
  user-select: none;
  color: #fff;
  font-family: "Calibri";
}

.crumb li{
  display: inline-block;
  padding: 15px;
  background: #3399ff;
  transform: skew(-20deg);
  cursor: pointer;
  opacity: 0.8;
  margin-bottom: 4px;
}

.crumb li:hover{   
  opacity: 1; 
}

.crumb li a{
  display: block;
  transform: skew(20deg);
}

  </style>

</head>
<body>
  
  <ul class="crumb">
  <li><a href="#">Level 1</a></li>
  <li><a href="#">Level 2</a></li>
  <li><a href="#">Level 3</a></li>
  <li><a href="#">Level 4</a></li>
  <li><a href="#">Level 5</a></li>

</ul>


</body>
</html>

```

## Breadcrumbs #2

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>

  <style>
    .breadcrumbs {
  border: 1px solid #cbd2d9;
  border-radius: 0.3rem;
  display: inline-flex;
  overflow: hidden;
  font-family: "Calibri";
}

.breadcrumbs__item {
  background: #fff;
  color: #333;
  outline: none;
  padding: 0.75em 0.75em 0.75em 1.25em;
  position: relative;
  text-decoration: none;
  transition: background 0.2s linear;
}

.breadcrumbs__item:hover:after,
.breadcrumbs__item:hover {
  background: #edf1f5;
}

.breadcrumbs__item:focus:after,
.breadcrumbs__item:focus,
.breadcrumbs__item.is-active:focus {
  background: #323f4a;
  color: #fff;
}

.breadcrumbs__item:after,
.breadcrumbs__item:before {
  background: white;
  bottom: 0;
  clip-path: polygon(50% 50%, -50% -50%, 0 100%);
  content: "";
  left: 100%;
  position: absolute;
  top: 0;
  transition: background 0.2s linear;
  width: 1em;
  z-index: 1;
}

.breadcrumbs__item:before {
  background: #cbd2d9;
  margin-left: 1px;
}

.breadcrumbs__item:last-child {
  border-right: none;
}

.breadcrumbs__item.is-active {
  background: #edf1f5;
}

  </style>

</head>
<body>
  
 
<nav class="breadcrumbs">
  <a href="#home" class="breadcrumbs__item">Home</a>
  <a href="#shop" class="breadcrumbs__item">Shop</a> 
  <a href="#cart" class="breadcrumbs__item">Cart</a>
  <a href="#checkout" class="breadcrumbs__item is-active">Checkout</a> 
</nav>

</body>
</html>
```


## Breadcrumbs #3

```
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
  body{
    font-family: "Calibri";
  }
ul.breadcrumb {
  padding: 10px 16px;
  list-style: none;
  background-color: #eee;
}
ul.breadcrumb li {
  display: inline;
  font-size: 18px;
}
ul.breadcrumb li+li:before {
  padding: 8px;
  color: black;
  content: "/\00a0";
    /*content: ' \02F2';*/
  /*content: ' \279C';*/
}
ul.breadcrumb li a {
  color: #0275d8;
  text-decoration: none;
}

</style>
</head>
<body>

<h2>Breadcrumb Pagination</h2>
<ul class="breadcrumb">
  <li><a href="#">Home</a></li>
  <li><a href="#">Pictures</a></li>
  <li><a href="#">Summer 15</a></li>
  <li>Italy</li>
</ul>

</body>
</html>
```

## Stylish First Letter

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  
  <style>
    article{
      font-family: "Calibri";
      max-width: 650px;
      margin: auto;
    }
article p:first-child::first-letter {
  color: hotpink;
  padding: 0.5rem;
  margin: 0 .3rem 0 0;
  border: 2px solid;
  border-radius: 8px;
  font-size: 4rem;
  float: left;
  line-height: 1;
}

  </style>
</head>
<body>
 
  <article>
    <p>Lorem, ipsum dolor sit amet, consectetur adipisicing elit. Non eligendi possimus necessitatibus mollitia em doloribus autem ex amet perspiciatis unde, beatae aliquid architecto porro dolorem rerum libero, quas praesentium reprehenderit.Non eligendi possimus necessitatibus mollitia voluptatem doloribus autem ex amet perspiciatis unde, beatae aliquid architecto porro dolorem rerum libero, quas praesevoluptatem doloribus autem ex amet perspiciatis unde, beatae aliquid architecto porro dolorem rerum libero, quas praesentium reprehenderit.Non eligendi possimus necessitatibus mollitia voluptatem doloribus autem ex amet perspiciatis unde, beatae aliquid architecto porro dolorem rerum libero, quas praesentium reprehenderit.</p>
    <p>Lorem, ipsum dolor sit amet, consectetur adipisicing elit. Non eligendi possimus necessitat  rerum libero, quas praesevoluptatem doloribus autem ex amet perspiciatis unde, beatae aliquid aibus mollitia voluptatem doloribus autem ex amet perspiciatis unde, beatae aliquid architecto porro dolorem rerum libero, quas praesentium reprehenderit.uptatem doloribus autem ex amet perspiciatis unde, beatae aliquid architecto porro dolorem rerum liber utem ex amet perspm doloribus autem ex amet perspiciatis unde, beatae aliquid architecto porro dolorem rerum uas praesevoluptatem doloribus autem ex amet perspiciatis unde, beatae aliquid aibus mollitia voluptatem doloribus autem ex amet perspiciatis unde, beatae aliquid architecto porro dolor</p>
  </article>
  
  
</body>
</html>
```

## Columns of Lazy-loaded posts
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <style>
    body{
      font-family: 'Calibri';
    }

    h1{     
      margin-top: 0.5rem;
      margin-bottom: 0; 
    }
    
    p{
      margin-top: 0.5rem;
    }

    section{
      column-count: 3;
      max-width: 1080px;
      margin: auto;
    }

    @media (max-width: 650px) {
      section{
        column-count: 1;
      }
    }

    .item{
      break-inside: avoid-column;
      margin-bottom: 1rem;
      width: 100%;
      border-bottom: 3px solid;
    }


    .img-wrapper{
      width: 100%; 
      max-width: 650px; 
      background: #F8F8F8; 
      position: relative;
    }

    .img-wrapper img{
      position: absolute; 
      opacity: 0.6; width: 100%; 
      transition: 0.2s;
    }

  </style>
</head>
<body>
  <section>
   
    <div class="item">
      <!-- Image -->
      <div class="img-wrapper">
        <div style="padding-bottom: calc(338 / 600 * 100%);">
          <img src="https://loremflickr.com/600/338" alt="">
        </div>
      </div> <!-- END Image -->

      <!-- Text -->
      <div>
        <h1>Sample Title One</h1>
        <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Ducimus, vel quae voluptatum perferendis ut voluptas...</p>
      </div> <!-- END Text -->     
    </div>


    <div class="item">
      <!-- Image -->
      <div class="img-wrapper">
        <div style="padding-bottom: calc(338 / 500 * 100%);">
          <img src="https://loremflickr.com/500/338" alt="">
        </div>
      </div> <!-- END Image -->

      <!-- Text -->
      <div>
        <h1>Sample Title Two</h1>
        <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Ducimus, vel quae voluptatum perferendis ut voluptas...</p>
      </div> <!-- END Text -->     
    </div>
    

    <div class="item">
      <!-- Image -->
      <div class="img-wrapper">
        <div style="padding-bottom: calc(538 / 600 * 100%);">
          <img src="https://loremflickr.com/600/538" alt="">
        </div>
      </div> <!-- END Image -->

      <!-- Text -->
      <div>
        <h1>Sample Title Three</h1>
        <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Ducimus, vel quae voluptatum perferendis ut voluptas...</p>
      </div> <!-- END Text -->     
    </div>


    <div class="item">
      <!-- Image -->
      <div class="img-wrapper">
        <div style="padding-bottom: calc(680 / 738 * 100%);">
          <img src="https://loremflickr.com/738/680" alt="">
        </div>
      </div> <!-- END Image -->

      <!-- Text -->
      <div>
        <h1>Sample Title Four</h1>
        <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Ducimus, vel quae voluptatum perferendis ut voluptas...</p>
      </div> <!-- END Text -->     
    </div>

    <div class="item">
      <!-- Image -->
      <div class="img-wrapper">
        <div style="padding-bottom: calc(380 / 438 * 100%);">
          <img src="https://loremflickr.com/438/380" alt="">
        </div>
      </div> <!-- END Image -->

      <!-- Text -->
      <div>
        <h1>Sample Title Five</h1>
        <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Ducimus, vel quae voluptatum perferendis ut voluptas...</p>
      </div> <!-- END Text -->     
    </div>

    <div class="item">
      <!-- Image -->
      <div class="img-wrapper">
        <div style="padding-bottom: calc(480 / 668 * 100%);">
          <img src="https://loremflickr.com/668/480" alt="">
        </div>
      </div> <!-- END Image -->

      <!-- Text -->
      <div>
        <h1>Sample Title Six</h1>
        <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Ducimus, vel quae voluptatum perferendis ut voluptas...</p>
      </div> <!-- END Text -->     
    </div>
  
    
  </section>
  
</body>
</html>

```

## Separators between links
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <style>
    body{
      margin: 1rem;
    }
    ul{
      padding: 0;
      line-height: 1.9;
    }
    ul li{ 
      display: inline-block; 
    }

    ul li:not(:last-child){
      border-right: 1px dotted black;
      padding-right: 5px;
    }
  ul li a{
    margin: 0.3rem;
  }

  </style>
</head>
<body>
  
  <ul>
    <li><a href="#">Contact Us</a></li>
    <li><a href="#">Emergency Help</a></li>
    <li><a href="#">Right to Information</a></li>
    <li><a href="#">Copyright</a></li>
    <li><a href="#">Privacy</a></li>
    <li><a href="#">DisclaimerComplaints</a></li>
    <li><a href="#">Unit Accessibility</a></li>
    <li><a href="#">Feedback</a></li>
    <li><a href="#">Compliance</a></li>
    <li><a href="#">Program</a></li>
    <li><a href="#">Admissions</a></li>
    <li><a href="#">Transparency</a></li>
  </ul>
  
  
</body>
</html>
```


## Elements on extreme left and right of page

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <style>
.container {
  display: flex;
}

.menu-one{
  margin-right: auto;
}
  </style>
</head>
<body>
  
  <div class="container">
    <div class="menu-one">Menu One</div>
    <div class="menu-two">Menu Two</div>
  </div>
  
</body>
</html>
```

## Good looking table

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>

  body{ 
    margin: 2rem; 
    font-family: 'Calibri';
  }

  table{
    text-align: left;
    border-collapse: collapse;
    font-size: 0.8rem;
    line-height: 1.6;
  }

  tr:first-child {
    border-bottom: 3px solid;
    font-size: 1rem;
  }

  tr {
    border-bottom: 1px solid;
  }

  td{
      padding-right: 3rem;
  }

  </style>
  <title>Document</title>
</head>
<body>

<h1 style="font-size: 1.5rem; margin-bottom: 0.1rem;">An Example of A Table</h1>
<table>
  <tr>
    <th>Company</th>
    <th>Contact</th>
    <th>Country</th>
  </tr>
  <tr>
    <td>Alfreds Futterkiste</td>
    <td>Maria Anders</td>
    <td>Germany</td>
  </tr>
  <tr>
    <td>Centro comercial Moctezuma</td>
    <td>Francisco Chang</td>
    <td>Mexico</td>
  </tr>
    <tr>
    <td>Some Scam</td>
    <td>Mr Gilespe</td>
    <td>Australia</td>
  </tr>
</table>
<p style="font-size: 0.6rem;"><i>Source:</i> Commonwealth Government of Australia, 2019</p>

</body>
</html>

```
## Image background while lazy-loading 

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <style>
    .wrapper{
    width: 100%;
    max-width: 600px;
    background: #F8F8F8;
    position: relative; 
  }
  .inner-wrapper{
    padding-bottom: calc(900% / 16);
  }
  .wrapper img{
     position: absolute; 
     opacity: 0.6; 
     width: 100%; 
     transition: 0.2s;
  }
  </style>
</head>
<body>
  <div class="wrapper">
    <div class="inner-wrapper">
      <img src="https://loremflickr.com/600/338" alt="">
    </div>
  </div>
</body>
</html>
```

