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
