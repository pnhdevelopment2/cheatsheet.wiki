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
    }
article p:first-child::first-letter {
  color: hotpink;
  padding: 0 .3rem;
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
    <p>Lorem, ipsum dolor sit amet, consectetur adipisicing elit. Non eligendi possimus necessitatibus mollitia voluptatem doloribus autem ex amet perspiciatis unde, beatae aliquid architecto porro dolorem rerum libero, quas praesentium reprehenderit.</p>
    <p>Lorem, ipsum dolor sit amet, consectetur adipisicing elit. Non eligendi possimus necessitatibus mollitia voluptatem doloribus autem ex amet perspiciatis unde, beatae aliquid architecto porro dolorem rerum libero, quas praesentium reprehenderit.</p>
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

    @media (max-width: 700px) {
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
      max-width: 600px; 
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
    <li><a href="#">Home</a></li>
    <li><a href="#">About</a></li>
    <li><a href="#">Contact</a></li>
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

