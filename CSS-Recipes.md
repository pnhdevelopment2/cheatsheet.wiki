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

