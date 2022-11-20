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

## Stylish first letter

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
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>
p:first-child:first-letter {
  color: #903;
  float: left;
  font-family: Georgia;
  font-size: 75px;
  line-height: 60px;
  padding-top: 4px;
  padding-right: 8px;
  padding-left: 3px;
}
  </style>
</head>
<body>

  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Expedita, modi corporis voluptates, distinctio nemo animi voluptatem! Maxime facere tempora, eveniet ducimus enim nam in accusamus, possimus consectetur nulla animi asperiores!</p>
  
</body>
</html>
```
See also:

- https://alligator.io/css/drop-caps

## Columns of lazy-loaded posts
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
## Good looking table (with responsive design)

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

  #table-wrapper{
    overflow-x:auto;
  }

  #table-wrapper table{
    text-align: left;
    border-collapse: collapse;
    font-size: 0.8rem;
    line-height: 1.6;
  }

  #table-wrapper tr:first-child {
    border-bottom: 3px solid;
    font-size: 1rem;
  }

  #table-wrapper tr {
    border-bottom: 1px solid;
  }

  #table-wrapper td{
      padding-right: 3rem;
  }

  #table-wrapper h1{
    font-size: 1.5rem;
    margin-bottom: 0.1rem;
  }

  #table-wrapper p{
    font-size: 0.6rem;
  }

  </style>
  <title>Document</title>
</head>
<body>

<p>Lorem ipsum dolor sit amet consectetur adipisicing, elit. Tempora, ex! Odio labore, numquam ipsum blanditiis sit placeat corporis, vitae! Culpa, nihil aut sapiente, voluptas commodi esse veniam enim eius dolor.ditiis sit placeat corporis, vitae! Culpa, nihil aut sapiente, voluptas commodi esse veniam enim eius dolor</p>
<p>Lorem ipsum dolor sit amet consectetur adipisicing, elit. Tempora, ex! Odio labore, numquam ipsum blanditiis Lorem ipsum dolor sit amet consectetur adipisicing, elit. Tempora, ex! Odio labore, numquam ipsum blanditiis sit placeat corporis, Lorem ipsum dolor sit amet consectetur adipisicing, elit. Tempora, ex! Odio labore, numquam ipsum blanditiisvitae! Culpa, nihil aut sapiente, voluptas commodi esse veniam enim eius dolor.</p>

<h1>An Example of A Table</h1>
<div id="table-wrapper">
  <table>
    <tr>
      <th>Company</th>
      <th>Revenue</th>
      <th>Contact</th>
      <th>Country</th>
    </tr>
    <tr>
      <td>Alfreds Futterkiste</td>
      <td>$12,500,000</td>
      <td>Maria Anders</td>
      <td>Germany</td>
    </tr>
    <tr>
      <td>Centro comercial Moctezuma</td>
      <td>$7,500,000</td>
      <td>Francisco Chang</td>
      <td>Mexico</td>
    </tr>
      <tr>
      <td>Some Scam</td>
      <td>$17,500,000</td>
      <td>Mr Gilespe</td>
      <td>Australia</td>
    </tr>
  </table>
  <p><i>Source:</i> Commonwealth of Australia, 2019</p>
</div>

<p>Lorem ipsum dolor sit amet consectetur adipisicing, elit. Tempora, ex! Odio labore, numquam ipsum blanditiis sit placeat corporis, vitae! Culpa, nihil aut sapiente, voluptas commodi esse veniam enim eius dolor. dolor sit amet consectetur adipisicing, elit. Tempora, amet consectetur adipisicing, elit. Tempora, ex! Odio labore, numquam ipsum blanditiis sit placeat corporis, vi</p>
<p>um dolor sit amet consectetur adipisicing, elit. Tempora, ex! Odio labore, numquam ipsum blanditiis sit placeat corporis, vitae! Culpa, nihil aut sapiente, voluptas commodi esse veniam enim eius dolor. dolor sit amet conseLorem ipsum dolor sit amet consectetur adipisicing, elit. Tempora, ex! Odio labore, numquam ipsum blanditiis sit placeat corporis, vitae! Culpa, nihil aut sapiente, voluptas commodi esse veniam enim eius dolor.</p>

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

## Different stylesheets for different Media

You can have different stylesheets for different media, like this:
```
<link rel="stylesheet" media="screen and (min-width: 900px)" href="widescreen.css">
<link rel="stylesheet" media="screen and (max-width: 600px)" href="smallscreen.css">
```

## Image Tiles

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
  section{
    column-count: 3;
    max-width: 1080px;
    margin: auto;
  }

  @media (max-width: 650px) {
      section{
        column-count: 2;
      }
    }

  .wrapper{
    width: 100%;
    max-width: 600px;
    background: #F8F8F8;
    position: relative; 
    break-inside: avoid-column;
    margin-bottom: 1rem;
    display: block;
    text-decoration: none;
    color: black;
  }
  .inner-wrapper{
    padding-bottom: calc(900% / 16);
  }
  .inner-wrapper span{
    position: absolute;
    bottom: 0.3rem;
    margin: 0.3rem 1rem;
  }
  .wrapper img{
     position: absolute; 
     opacity: 0; 
     width: 100%; 
     transition: 0.2s;
  }
  .wrapper:hover img{
    opacity: 1; 
  }
  h1, p{
    margin: 0;
  }
  </style>
</head>
<body>

<section>
  
  <a href="#" class="wrapper" style="background: red;">
    <div class="inner-wrapper">
      <img src="https://loremflickr.com/600/338" alt="">
      <span>
        <h1>Sample Title</h1>
        <p>Lorem ipsum dolor sit amet, consectetur...</p>
      </span>
    </div>
  </a>

  <a href="#" class="wrapper" style="background: orange;">
    <div class="inner-wrapper">
      <img src="https://loremflickr.com/900/507" alt="">
      <span>
        <h1>Another Title</h1>
        <p>Lorem ipsum dolor sit amet, dolor consectetur...</p>
      </span>
    </div>
  </a>

  <a href="#" class="wrapper" style="background: #fbf85c;">
    <div class="inner-wrapper">
      <img src="https://loremflickr.com/720/406" alt="">
      <span>
        <h1>Third Title</h1>
        <p>Lorem ipsum dolor sit amet, consectetur...</p>
      </span>
    </div>
  </a>

</section>

</body>
</html>
```

## Dot points using '::before'
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <style>
ul{
  list-style-type: none;
  padding: 0;
}
li::before {
  content: "»";
  color: red;
  padding-right: 0.5rem;
}
  </style>
</head>
<body>
  
  <ul>
    <li>Home</li>
    <li>About Us</li>
    <li>Read More</li>
    <li>Contact Us</li>
  </ul>
</body>
</html>
```

## Simple menu

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <style>
    ul{
      list-style-type: none;
      padding-left: 0;
      width:  200px;
      display: block;
      float: right;
          
    }
    ul li{
      border-left: 2px solid lightgray;
      padding: 0.5rem;
    }
    ul li:hover{
      border-left: 2px solid black;
      background: lightgray;
      cursor: pointer;
    }
    ul li.active{
      border-left: 2px solid black;
      background: lightgray; 
    }
  </style>  
</head>
<body>

<ul>
  <li>Try it</li>
  <li class="active">Syntax</li>
  <li>Examples</li>
  <li>See also</li>
</ul>

</body>
</html>
```

## Flexbox side menu

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.2.0/css/all.min.css">
  <title>Document</title>
  <style>
    body{
      margin: 0;
    }
    .sidebar{
      display: flex;
      flex-direction: column;
      height: 100vh;
      width: 200px;
      background-color: bisque;
    }
    
    .sidebar__logo{
      text-align: center;
    }
    .sidebar__nav{
      flex-grow: 1;
      list-style: none;
      padding: 0;
    }

    .sidebar__nav li{
      margin-left: 1rem;
    }

    .sidebar__nav li i{
      color: lightseagreen;
      margin-right: 0.4rem;
    }
    


    .sidebar__profile{
      text-align: center;
    }
    .sidebar__profile img{
      border-radius: 50%;
    }
  </style>
</head>
<body>

<!--Sidebar Component-->
<div class="sidebar">
    <div class="sidebar__logo">
        <h3> Sidebar </h3>
    </div>
    <ul class="sidebar__nav">
        <li><i class="fa-solid fa-list"></i> Home </li>
        <li><i class="fa fa-university"></i> About Me</li>
        <li><i class="fa fa-area-chart"></i> Contact Me</li>
    </ul>
    <div class="sidebar__profile">
        <img src="http://placekitten.com/75/75" alt="Profile Photo">
        <h4>Gina Rinehart</h4>
    </div>
</div>

</body>
</html>
```
## Reveal link icon on hover

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <style>
a{ 
  font-family: 'Calibri';
  font-size: 1.3rem;
  border: 3px solid salmon;
  background: white;
  text-decoration: none;
  display: inline-block;
  overflow: hidden;
  text-overflow: clip;
  white-space: nowrap;
  width: 76px;
  transition: 0.3s;
  color: salmon;
  padding: 0.5rem 1rem;
  padding-top: 0.5rem;
  padding-bottom: 0.5rem;
  padding-left: 1rem;
  padding-right: 1rem;
}

.icon{
  opacity: 0;
  transition: 0.4s;
}

a:hover{
  width: 97px;
}
a:hover .icon{
  opacity: 1;
}


  </style>
</head>
<body>
  
<a href="#">
  <span>Say Hello </span>
  <span class="icon">&#9829;</span>
</a>

</body>
</html>
```

## Responsive columns of posts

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

## Bootstrap homework

### Display classes:
- .d-{value} for xs
- .d-{breakpoint}-{value} for sm, md, lg, xl, and xxl.
- .d-flex comes with .flex-row, .flex-row-reverse
  flex-column-reverse, flex-column, and their responsive alternatives (eg., flex-sm-* etc.)  
- d-flex justify-content-start etc. Responsive variations also exist for align-items.
- Display in print: .d-print-* 
  
### Centering:
- .mx-auto class for horizontally centering fixed-width block level content
  

### Toggle Visibility:
- Apply .visible or .invisible as needed.

### Containers:
- .container, .container-{breakpoint}, .container-fluid
- .container-sm, .container-md, etc.

### Rows and columns:
- .row, .col, .col-sm-4, etc applies to sm, md, lg, xl, xxl
- Using .col with .col-md-4, etc.
- Using col-md-auto, etc.
- Using .row-cols-auto
- Using .row with .align-items-start, align-items-center, - align-items-end
- Using .col with .align-self-start, .align-self-center, .align-self-end
- Using .row with justify-content-start, justify-content-between, etc.
- Column breaks with <div class="w-100"></div> or     <div class="w-100 d-none d-md-block"></div>
- Responsively change item order with .order-*

### Clearfix:
- .clearfix

### Gutters:
- Gutters are the padding between your columns
- eg., row gx-5, .g-* 
- The container or .container-fluid parent may need to be adjusted if larger gutters are used too to avoid unwanted overflow, using a matching padding utility. An alternative solution is to add a wrapper around the .row with the .overflow-hidden - class:
- .gy-* classes can be used to control the vertical gutter widths within a row when columns wrap to new lines. Like the horizontal gutters, the vertical gutters can cause some overflow below the .row at the end of a page. If this occurs, you add a -wrapper around .row with the .overflow-hidden class
- Gutter classes can also be added to row columns: row row-cols-2 row-cols-lg-5 g-2 -g-lg-3
- The gutters between columns in our predefined grid classes can be removed with .g-0. This removes the negative margins from .row and the horizontal padding from -all immediate children columns.
- Need an edge-to-edge design? Drop the parent .container or .container-fluid and add .mx-0 to the .row to prevent overflow.

### Margins:
- ms-auto, ms-md-auto, .me-auto

### Vertical align
- vertical-align of inline and table elements
- Choose from .align-baseline, .align-top, .align-middle, .align-bottom, .align-text-bottom, and .align-text-top as needed.
- To vertically center non-inline content (like <div>s and more), use our flex box utilities.

### Stacking
- eg., hstack with gap-3

### Vertical separator line
- ```<div class="vr"></div>```
