## Animate width of search input

```
<!DOCTYPE html>
<html>
<head>
    <link href="https://stackpath.bootstrapcdn.com/font-awesome/4.7.0/css/font-awesome.min.css" rel="stylesheet">
<style> 

.search-wrapper{
  position: relative;
}
.search-wrapper i{
  position: absolute;
  top: 0.8rem;
  left: 0.8rem;
  font-size: 1.4rem;
}

input[type=text] {
  width: 130px;
  box-sizing: border-box;
  border: 2px solid #ccc;
  border-radius: 4px;
  font-size: 16px;
  background-color: white;
  background-image: url('searchicon.png');
  background-position: 10px 10px; 
  background-repeat: no-repeat;
  padding: 12px 20px 12px 40px;
  transition: width 0.4s ease-in-out;
}

input[type=text]:focus {
  width: 100%;
}
</style>
</head>
<body>

<h2>Animate width of search input</h2>

<div class="search-wrapper">
  <i class="fa fa-search" style="color: gray;"></i>
  <input type="text" name="search" placeholder="Search...">
</div>

</body>
</html>
```


## Form with Icons

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <link href="https://stackpath.bootstrapcdn.com/font-awesome/4.7.0/css/font-awesome.min.css" rel="stylesheet">

  <style>
    body{
      font-family: 'Calibri';
    }
    .form-wrapper{
      width: 100%;
      max-width: 600px;
      margin: auto;
    }
    .input-wrapper{
      position:relative;
      margin-bottom: 0.5rem;
    }
    .input-wrapper i{
      position: absolute;
      top: 6px;
      left: 11px;
      font-size: 1.3rem;
    }
    .input-wrapper input{
      padding: 0.6rem 1.8rem;
      width: 100%;
    }
    .input-wrapper input::placeholder{
      padding: 0.6rem 1.8rem;
      width: 100%;
      font-family: 'Calibri';
    }
  </style>

</head>
<body>

  <div class="form-wrapper">
      <h1>Form with Icons</h1>
      <div class="input-wrapper">
        <i class="fa fa-user" style="color: deepskyblue;"></i>
        <input type="text" name="" id="" style="" placeholder="Name">
      </div>

      <div class="input-wrapper">
        <i class="fa fa-instagram" style="color: darkorange;"></i>
        <input type="text" name="" id="" style="" placeholder="Name">
      </div>

      <div class="input-wrapper">
        <i class="fa fa-envelope" style="color:hotpink;"></i>
        <input type="text" name="" id="" style="" placeholder="Name">
      </div>

      <div class="input-wrapper">
        <i class="fa fa-youtube" style="color:crimson;"></i>
        <input type="text" name="" id="" style="" placeholder="Name">
      </div>

      <div class="input-wrapper">
        <i class="fa fa-facebook" style="color:dodgerblue;"></i>
        <input type="text" name="" id="" style="" placeholder="Name">
      </div>
  </div>

</body>
</html>
```

## Form transition

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>
  body {
  margin:40px;
}
* {
  box-sizing: border-box;
}
input {
  display:block;
  width:100%;
  margin:10px 0;
  padding:10px;
}
.type-1 {
  border-radius:10px;
  border: 1px solid #eee;
  transition: .3s border-color;
}
.type-1:hover {
  border: 1px solid #aaa;
}

.type-2 {
  background-color: #fafafa;
  border:0;
  box-shadow:0 0 4px rgba(0,0,0,0.3);
  transition: .3s box-shadow;
}
.type-2:hover {
  box-shadow:0 0 4px rgba(0,0,0,0.5);
}
.type-3 {
  border:1px solid #111;
  transition: .3s background-color;
}
.type-3:hover {
  background-color: #fafafa;
}
  </style>
</head>
<body>

  <input type="text" class="type-1" />
  <input type="text" class="type-2" />
  <input type="text" class="type-3" />
  
  
</body>
</html>

```