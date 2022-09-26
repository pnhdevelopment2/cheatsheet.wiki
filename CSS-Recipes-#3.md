## Learn CSS grid

- https://learncssgrid.com/
- http://cssgridgarden.com/
- https://gridbyexample.com/
- https://gridbyexample.com/learn/
- https://cssgrid-generator.netlify.app/

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>

.parent {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-template-rows: repeat(3, 1fr);
    gap: 0.3rem;
    width: 100%;
    max-width: 800px;
    margin: auto;
}
    /*.parent div { width: 100%; }*/
.div1 { grid-area: 1 / 1 / 2 / 3; }
.div2 { grid-area: 1 / 3 / 3 / 4; }
.div3 { grid-area: 3 / 2 / 4 / 4; }
.div4 { grid-area: 2 / 1 / 4 / 2; }
.div5 { grid-area: 2 / 2 / 3 / 3; }

img{ width:100%; height: 100% }
  </style>
</head>
<body>
 
 <div class="parent">
    <div class="div1">
        <img src="http://placekitten.com/600/300" alt="">
    </div>
   
    <div class="div2">
        <img src="http://placekitten.com/200/400" alt="">
    </div>
   
    <div class="div3">
        <img src="http://placekitten.com/400/200" alt="">
    </div>
   
    <div class="div4">
        <img src="http://placekitten.com/250/500" alt="">
    </div>
   
    <div class="div5">
        <img src="http://placekitten.com/200/200" alt="">
    </div>   
</div> 

</body>
</html>
```

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>

@media only screen and (min-width: 600px) {
  .parent{
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-template-rows: repeat(3, 1fr);
    gap: 0.3rem;
  }
}
    
.parent {
  font-family: 'Calibri';
    width: 100%;
    max-width: 800px;
    margin: auto;
}
    .parent div{   padding-bottom: 0.5rem;   }
    
h1, p{     padding: 0rem 1rem; }
    
.div1 { grid-area: 1 / 1 / 2 / 3; background-color: #87cefa; }
.div2 { grid-area: 1 / 3 / 3 / 4; background-color: #77b5fe; }
.div3 { grid-area: 3 / 2 / 4 / 4; background-color: #7cb9e8; }
.div4 { grid-area: 2 / 1 / 4 / 2; background-color: #1e90ff; }
.div5 { grid-area: 2 / 2 / 3 / 3; background-color: #4997d0; }


  </style>
</head>
<body>
 
 <div class="parent">
    <div class="div1">
      <h1>Div One</h1>
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Asperiores eos, maiores cumque consequuntur nulla facilis accusamus tempore voluptatum quis laborum magnam id numquam illo molestias quisquam ipsam dolorum hic repellat.</p>
    </div>
   
    <div class="div2">
      <h1>Div Two</h1>
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Asperiores eos, maiores cumque consequuntur nulla facilis accusamus tempore voluptatum quis laborum magnam id numquam illo molestias quisquam ipsam dolorum hic repellat.</p>
    </div>
   
    <div class="div3">
      <h1>Div Three</h1>
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Asperiores eos, maiores cumque consequuntur nulla facilis accusamus tempore voluptatum quis laborum magnam id numquam illo molestias quisquam ipsam dolorum hic repellat.</p>
 
    </div>
   
    <div class="div4">
      <h1>Div Four</h1>
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Asperiores eos, maiores cumque consequuntur nulla facilis accusamus tempore voluptatum quis laborum magnam id numquam illo molestias quisquam ipsam dolorum hic repellat.</p>
 
    </div>
   
    <div class="div5">
      <h1>Div Five </h1>
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Asperiores eos, maiores cumque consequuntur nulla facilis accusamus tempore voluptatum quis laborum magnam id numquam illo molestias quisquam ipsam dolorum hic repellat.</p>
    </div>   
</div> 

</body>
</html>
```

## CSS Variables [var()]

Custom property names are case sensitive — --my-color will be treated as a separate custom property to --My-color.

CSS variables can have a global or local scope.

- To create a variable with global scope, declare it inside the :root selector. The :root selector matches the document's root element.
- To create a variable with local scope, declare it inside the selector that is going to use it.

Global scope example:
```
:root {
  --blue: #1e90ff;
  --white: #ffffff;
}

body { background-color: var(--blue); }

h2 { border-bottom: 2px solid var(--blue); }

.container {
  color: var(--blue);
  background-color: var(--white);
  padding: 15px;
}

button {
  background-color: var(--white);
  color: var(--blue);
  border: 1px solid var(--blue);
  padding: 5px;
}
```

Local scope example:

```
header{
  --yellow: #ffff66;
}

ul{
	background-color: var(--yellow);
}
```

### Using CSS variables with responsive design
```
:root {
  --font-size-small: 1.2em;
  --font-size-large: 2em;            
}
.example {
  font-size: var(--font-size-small);
}
@media screen and (min-width: 800px) {
  .example {
    font-size: var(--font-size-large);
  }
}
```
```
.example {
  --example-font-size: 1.2em;
}
@media screen and (min-width: 800px) {                             
  .example {
    --example-font-size: 2em;            
  }
}
```
### Using Javascript to change the values of CSS variables

```
const elm = document.documentElement;
elm.style.setProperty('--USER-THEME-COLOR', 'tomato');
```

### Adding fallbacks

- We could either put in a default icon by setting it as the fallback (e.g. var(--icon, "/f1cb")), or, since we’re using the content property, we could even put in an error message var(--icon, "no icon set").
- Fallbacks can be useful when working with Custom Elements and Shadow DOM.
- The function only accepts two parameters, assigning everything following the first comma as the second parameter. If that second parameter is invalid, the fallback will fail.

## Form styling

- https://codepen.io/diegoleme/pen/cJyjF
- https://jonathan-harrell.com/advanced-css-form-styling/

## Responsive image columns
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>
    img{
      width:100%;
      margin-bottom: 1rem;
    }
    @media (max-width: 500px) {
        .wrapper {
            column-count: 2;
            -webkit-column-count: 2; /* Chrome, Safari, Opera */
            -moz-column-count: 2; /* Firefox */
        }
    }

    @media (min-width: 500px) {
        .wrapper {
            column-count: 3;
            -webkit-column-count: 3; /* Chrome, Safari, Opera */
            -moz-column-count: 3; /* Firefox */
        }
    }
    @media (min-width: 800px) {
        .wrapper {
            column-count: 4;
            -webkit-column-count: 4; /* Chrome, Safari, Opera */
            -moz-column-count: 4; /* Firefox */
        }
    }
  </style>
</head>
<body>  
  <div class="wrapper">
    <img src="https://www.w3schools.com/w3images/wedding.jpg">
    <img src="https://www.w3schools.com/w3images/rocks.jpg">
    <img src="https://www.w3schools.com/w3images/falls2.jpg">
    <img src="https://www.w3schools.com/w3images/paris.jpg">
    <img src="https://www.w3schools.com/w3images/nature.jpg">
    <img src="https://www.w3schools.com/w3images/mist.jpg">
    <img src="https://www.w3schools.com/w3images/paris.jpg">
    <img src="https://www.w3schools.com/w3images/rocks.jpg">
    <img src="https://www.w3schools.com/w3images/falls2.jpg">
    <img src="https://www.w3schools.com/w3images/paris.jpg">
    <img src="https://www.w3schools.com/w3images/nature.jpg">
    <img src="https://www.w3schools.com/w3images/mist.jpg">
    <img src="https://www.w3schools.com/w3images/paris.jpg">
    <img src="https://www.w3schools.com/w3images/underwater.jpg">
    <img src="https://www.w3schools.com/w3images/ocean.jpg">
    <img src="https://www.w3schools.com/w3images/wedding.jpg">
    <img src="https://www.w3schools.com/w3images/mountainskies.jpg">
    <img src="https://www.w3schools.com/w3images/rocks.jpg">
    <img src="https://www.w3schools.com/w3images/underwater.jpg">
  </div>
</body>
</html>
```

## Sticky footer
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>
    body{
      margin: 0;
    }
    .Site {
      display: flex;
      min-height: 100vh;
      flex-direction: column;
    }

    .Site-content {
      flex: 1;
    }
    footer{
      background: grey;
      padding: 1rem;
    }
  </style>
</head>

  <body class="Site">
  <header>Header</header>
  <main class="Site-content">Site content</main>
  <footer>Footer</footer>
</body>
</html>
```

## Sticky footer Angular

styles.scss
```
html, 
body {
  height: 100%;
}
```
app.component.scss
```
:host {
  display: flex;
  height: 100%; // used percent instead of vh due to safari bug.
  flex-direction: column;
}

.Site-content {
  flex: 1;
}
```
app.component.html
```
<header>...</header>
<main class="Site-content">..</main>
<footer>...</footer>
```
For sass, replace ```:host``` with ```\:host```

## Centering things

### Vertically and horizontally
```
<!DOCTYPE html>
<html>
<head>
<style>
.center {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 200px;
  border: 3px solid green; 
}
</style>
</head>
<body>

<h2>Flexbox Centering</h2>

<p>A container with both the justify-content and the align-items properties set to <em>center</em> will align the item(s) in the center (in both axis).</p>

<div class="center">
  <p>I am vertically and horizontally centered.</p>
</div>

</body>
</html>
```

```
  <style>
    section {
        position: absolute;
        top: 50%;
        left: 50%;
        margin-right: -50%;
        transform: translate(-50%, -50%);
        border: 1px solid black;
    }
  </style>
  <section>
    <h1>Nicely centered</h1>
    <p>This text block is vertically centered.
    <p>Horizontally, too, if the window is wide enough.
  </section>
```
### Horizontally centering a block element
```
<style>
.center {
  margin: auto;
  width: 60%;
  border: 3px solid #73AD21;
  padding: 10px;
}
</style>
<div class="center">
  <p>Using margin:auto will not work in IE8, unless a !DOCTYPE is declared.</p>
</div>
```
### Horizontally centering an inline-block element
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Document</title>
  <style>
    body{
      text-align: center;
    }
  .container {
    border: 1px solid black;
    width: 500px;
    display: inline-block;
  }
  </style>
  
</head>
<body>
  
<div class="container">
  <P>This small paragraph...
</div>
    
</body>
</html>
```
### Horizontally centering a block element
```
<!DOCTYPE html>
<html>
<head>
<style>
img {
  display: block;
  margin-left: auto;
  margin-right: auto;
  width:40%;
}
</style>
</head>
<body>

<h2>Center an Image</h2>
<p>To center an image, set left and right margin to auto, and make it into a block element.</p>

<img src="https://www.w3schools.com/css/paris.jpg" alt="Paris" >

</body>
</html>
```

### Horizontally centred

```
<!DOCTYPE html>
<html>
<head>
<style>
.horizontally-centered {
  margin: auto;
  max-width: 100px;
  /* height:60px; */
  border: 3px solid #73AD21;
  text-align: center;
}
</style>
</head>
<body>
<div class="horizontally-centered">
  test
</div>
</body>
</html>
```

## CSS Resets

The goal of a reset stylesheet is to reduce browser inconsistencies in things like default line heights, margins and font sizes of headings, and so on.

Some examples:

- https://github.com/necolas/normalize.css
- https://getbootstrap.com/docs/4.0/content/reboot
- http://tantek.com/log/2004/undohtml.css
- https://meyerweb.com/eric/tools/css/reset/reset.css
- https://github.com/jgthms/minireset.css
- https://cssdeck.com/blog/scripts/vanilla-css-un-reset

## CSS columns
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>
  #columns-3 {
    font-family: 'Calibri';
   text-align: justify;
   column-count: 3;
   column-gap: 12px;
   column-rule: 1px solid #c4c8cc;
   max-width: 800px;
   margin: auto;

   
}
    .post{ 
      break-inside: avoid-column;
      display:inline-block;
 }
    h1{ margin-top: 0 }
    
  </style>
</head>
<body>

  <div id="columns-3">
    <div class="post">
      <h1>Sample</h1>
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Est necessitatibus mollitia officiis atque. Fuga harum pariatur necessitatibus, error quo aliquid aut recusandae, aperiam earum ad delectus maiores quibusdam molestiae sequi.</p>
    </div>

    <div class="post">
      <h1>Sample</h1>
      <p>Lorem ipsum dolor sit amet, consectetur adipllitia officiis atque. Fuga harum pariatur necessitatibus, error quo aliquid aut recusandae, aperiam earum ad delectus maiores quibusdam molestiae sequi.</p>
    </div>
  
    <div class="post">
      <h1>Sample</h1>
      <p>Lorem ipsum dolor sit amet, consectetur adipllitia officiis atque. Fuga harum pariatur necessitatibus, error quo aliquid aut recusandae, aperiam earum ad delectus maiores quibusdam molestiae sequi.</p>
    </div>

    <div class="post">
      <h1>Sample</h1>
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Est necessitatibus mollitia officiis atque. Fuga harum pariatur necessitatibus, error quo aliquid aut recusandae, aperiam earum ad delectus maiores quibusdam molestiae sequi.</p>
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Est necessitatibus mollitia officiis atque. Fuga harum pariatur necessitatibus, error quo aliquid aut recusandae, aperiam earum ad delectus maiores quibusdam molestiae sequi.</p>

    </div>
    
    <div class="post">
      <h1>Sample</h1>
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Est necessitatibus mollitia officiis atque. Fuga harum pariatur necessitatibus, error quo aliquid aut recusandae, aperiam earum ad delectus maiores quibusdam molestiae sequi.</p>
    </div>
    
    <div class="post">
      <h1>Sample</h1>
      <p>Lorem ipsum dolor sit amet, conecessitatibus rum pariatur necessitatibus, error quo aliquid aut recusandae, aperiam earum ad delectus maiores quibusdam molestiae sequi.</p>
      <p>Lorem ipsum dolor sit amet, conecessitatibus rum pariatur necessitatibus, error quo aliquid aut recusandae, aperiam earum ad delectus maiores quibusdam molestiae sequi.</p>
    </div>
    
  </div>
  
</body>
</html>
```
See also:

- https://www.w3schools.com/css/css3_multiple_columns.asp
- https://css-tricks.com/guide-responsive-friendly-css-columns/

## Backgrounds
```
.header {
  background-color: #fff;
  background-image: url(image.gif);
  background-repeat: no-repeat;
  background-position: top left; 
}

It can be short-handed into the following:

.header {
      background: #fff url(image.gif) no-repeat top left
    }

background-size: 100%;

html,body {
    background: url(images/bg.jpg) no-repeat center center fixed;
    -webkit-background-size: cover; /* For WebKit*/
    -moz-background-size: cover;    /* Mozilla*/
    -o-background-size: cover;      /* Opera*/
    background-size: cover;         /* Generic*/
}

background-size: 100% 100%; 

background: url('img.png') no-repeat; 
background-size: 100%;

.stretch {
            background: url(images/bg.jpg) no-repeat center center fixed;
            -webkit-background-size: cover;
            -moz-background-size: cover;
            -o-background-size: cover;
            background-size: cover;
}
```

- https://css-tricks.com/perfect-full-page-background-image/
- https://www.w3schools.com/css/tryit.asp?filename=trycss_background-image_attachment
- https://www.w3schools.com/csSref/css3_pr_background-size.asp
- https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Backgrounds_and_Borders/Scaling_background_images
- https://www.lifewire.com/stretch-background-image-3466979

## Loading images as backgrounds
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Document</title>
  <style>
div {
  background-image: url('https://upload.wikimedia.org/wikipedia/commons/9/92/Loading_icon_cropped.gif');
  max-width: 400px;
  width: 100%;
  padding-bottom: 50%;
  background-repeat: no-repeat;
  border: 1px solid black;
  background-position: center;
}
  </style>
</head>
<body>
  
  <div></div>

  
</body>
</html>
```

## CSS sliding button icon

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Document</title>
  <link href="https://maxcdn.bootstrapcdn.com/font-awesome/4.1.0/css/font-awesome.min.css" rel="stylesheet">
  <style>
  .btn{
  font-family: 'Montserrat', sans-serif;
  color: white;
  text-transform: uppercase;
  text-decoration: none;
  letter-spacing: 2px;
  line-height: 45px;
  border: 2px solid #fff;
  border-radius: 3px;
  box-shadow: 0 -3px rgba(0, 0, 0, 0.1) inset;
  padding: 0 42px;
  position: relative;
  transition: opacity 0.3s linear 0s;
}

.btn span{
  left: 0;
  position: relative;
  transition: all 0.2s ease-out 0s;
}

.btn i{
  width: 18px;
  position: absolute;
  right: 30px;
  top: 50%;
  margin-top: -9px;
  line-height: 18px;
  opacity: 0;
  transition: all 0.2s ease-out 0s;
}

.btn:hover span{
  left: -18px;
}

.btn:hover i{
  opacity: 1;
  right: 24px;
}


/* CONTAINER - centering content and setting bg color
======================================================== */
html{ height: 100%; }

body{
  height: 95%;
  background-color: #222;
  display: flex;
  align-items: center;
  justify-content: center;
}
  </style>
</head>
<body>
  
  <a href="#" class="btn">
  <span>Fly Away Ass</span>
  <i class="fa fa-send"></i>
</a>

  
</body>
</html>
```

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Document</title>
  <style>
  body {
    font:1em/1.4 sans-serif;
}
li {
    overflow: hidden;
    background: #ddd;
    list-style: none;
    white-space:nowrap;
    margin-right: 10px;
    border-radius: 25px;
    display: inline-block;
}
    li a {
        opacity: 0;
        color: #666;
        max-width: 0;
        display: inline-block;
        text-decoration: none;
        transition: max-width 1s ease-out .1s, opacity 1s ease-out .1s, color;
    }
        li a:hover {
            color: #c33;
        }
        li a i {
            float:right;
            display: block;
            padding-right: 1em;
            font:1em/1 'rokkitt', sans-serif;
        }
    li b {
        color: #c33;
        line-height:1;
        font-size: 25px;
        display: inline-block;
        padding:.125em .375em;
    }
    li:hover {}
        li:hover a {
            opacity: 1;
            max-width: 150px;
            transition: max-width 1s ease-out .1s, opacity 1s ease-out .1s, color .2s;
        }

  </style>
</head>
<body>
  <ul>
    <li><b>♥</b><a href="#"><i>29 Likes</i></a></li>
    <li><b>♫</b><a href="#"><i>2 Comments</i></a></li>
    <li><b>♡</b><a href="#"><i>design, link</i></a></li>
</ul>
</body>
</html>
```

## Basic Link Rollover as CSS Sprite
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>
  a {
       display: block;
       background: url("https://www.w3schools.com/css/img_navsprites.gif") no-repeat;
       height: 44px;
       width: 46px;
}

a:hover {
       background-position: -47px 0px;
       width: 43px;
}
    
  </style>
</head>
<body>

  <a href="#"></a>
</body>
</html>
```

## Hamburger menu
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>

    body{
      background: grey;
    }
    
#wrapper {
  /* background:#0D6FBA; */
  display:inline-block;
  /* border-radius:500px; */
  margin:10px;
  position: relative;
    padding:50px;
  cursor:pointer;
}
.circle {
  width:100px;
  height:100px;
  position:relative;
}
.line {
  position: absolute;
  height: 12px;
  width:100%;
  background:white;
  border-radius:8px;
  transition: all cubic-bezier(0.26, 0.1, 0.27, 1.55) 0.35s;
}
.top {
  top:18%;
}
.middle {
  top:48%;
}
.bottom {
  top:78%;
}
.icon.close .top {
  transform:rotate(45deg);
  top:48%;
}
.icon.close .middle, .icon.close .bottom {
  transform:rotate(-45deg);
  top:48%;
}
  </style>
</head>
<body>
   
<div id="wrapper">
  <div class="circle icon">
    <span class="line top"></span>
    <span class="line middle"></span>
    <span class="line bottom"></span>
  </div>
</div>

<script>
  wrapper = document.getElementById('wrapper');
  icon = document.getElementsByClassName('icon')[0];

  wrapper.addEventListener('click', function(){
    icon.classList.toggle("close");
  });
</script>

</body>
</html>
```

## Some Flexbox examples

### Horizontally spread items evenly 

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Document</title>
  <style>
    ul{
      display: flex;
      list-style-type:none;
      justify-content: space-between;
      padding: 0;
    }

ul li{
  background: lightblue;
  padding: 1rem;
  border-radius: 0.7rem;
}
  </style>
</head>
<body>
  <ul>
    <li>Home</li>
    <li>About Us</li>
    <li>Our Products</li>
    <li>Contact Us</li>
  </ul>
</body>
</html>
```

### Centering item vertically and horizontally in container

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <style>
.parent {
 width: 200px;
 height: 200px;
  border: 1px solid #2d2d2d;
  display: flex;
  justify-content: center;
  align-items: center;

}

.child {
  color: #fff;
  background: #2d2d2d;
  padding: 12px;
}
  </style>
</head>
<body>
  
<div class="parent">
  <div class="child">1</div>
</div>

</body>
</html>
```
### Grid system with flexbox

- https://philipwalton.github.io/solved-by-flexbox/demos/holy-grail/
- https://philipwalton.github.io/solved-by-flexbox/demos/input-add-ons/
- https://philipwalton.github.io/solved-by-flexbox/demos/media-object/
- https://philipwalton.github.io/solved-by-flexbox/demos/vertical-centering/

