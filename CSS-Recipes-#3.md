## Centering things

```
<!DOCTYPE html>
<html>
<head>
<style>
.horizontally-centered-squared {
  margin: auto;
  width: 60px;
  height:60px;
  border: 3px solid #73AD21;
}
</style>
</head>
<body>
<div class="horizontally-centered-squared"></div>
</body>
</html>
```

```
<!DOCTYPE html>
<html>
<head>
<style>
.center {
  text-align: center;
  border: 3px solid green;
  max-width: 300px;
}
</style>
</head>
<body>

<h2>Center Text</h2>

<div class="center">
  <p>This text is centered.</p>
</div>

</body>
</html>
```

```
<!DOCTYPE html>
<html>
<head>
<style>
img {
  display: block;
  margin: auto;
}
</style>
</head>
<body>

<img src="http://placekitten.com/200/300" alt="Paris" style="width:40%">

</body>
</html>
```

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

## Some Flexbox examples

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

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Document</title>
  <style>
  ul {
  list-style-type: none;
  display: flex;
}

li {
  background: lightblue;
  border: 1px solid blue;
  width: 100%;
}
  </style>
</head>
<body>
  
<ul>
  <li>I am small</li>
  <li>I have more content than the very small item.</li>
  <li>I have lots of content. So much content that I don't know where it is all going to go. I'm glad that CSS is pretty good at dealing with situations where we end up with more words than expected!</li>
</ul>
  
</body>
</html>
```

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
