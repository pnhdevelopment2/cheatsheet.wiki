## Pills

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <style>
.content-wrapper{
  border: 1px solid black;
  margin-bottom: 1px;
}

.content-one, .content-two, .content-three{
  display: none;
}

.visible{
  display: block;
}

ul{
  padding: 0;
  margin: 0;
} 

ul li{
  display: inline-block;
  padding: 0;
  margin: 0;
  padding: 0.2rem 0.5rem;
  border-color: black;
  border-style: solid;
  border-width: 1px 1px 0px 1px;
}
  </style>
</head>
<body>

<ul>
  <li>
    <a id="content-one" data-target-class="content-one">Title 1</a>
  </li>
  <li>
    <a id="content-two" data-target-class="content-two">Title 2</a>
  </li>
  <li>
    <a id="content-three" data-target-class="content-three">Title 3</a>
  </li>
</ul>

<div class="content-wrapper">
  
  <div class="content-one visible">
    <h1>Title 1</h1>
    <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Dolorum accusantium doloremque fugiat reiciendis sint tempora quas necessitatibus excepturi recusandae nulla quos odio beatae molestias minima vero quis, labore quasi atque.</p>
  </div>

  <div class="content-two">
    <h1>Title 2</h1>
    <p>Ut enim ad minima veniam, quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur? Quis autem vel eum iure reprehenderit qui in ea voluptate velit esse quam nihil molestiae consequatur, vel illum qui dolorem eum fugiat quo voluptas nulla pariatur?</p>
  </div>

  <div class="content-three">
    <h1>Title 3</h1>
    <p>At vero eos et accusamus et iusto odio dignissimos ducimus qui blanditiis praesentium voluptatum deleniti atque corrupti quos dolores et quas molestias excepturi sint occaecati cupiditate non provident, similique sunt in culpa qui officia deserunt mollitia animi, id est laborum et dolorum fuga. Et harum quidem rerum facilis est et expedita distinctio.</p>
  </div>

</div>

</body>
  <script>
     
const links = document.getElementsByTagName("a");

function linkClicked(event){
  console.log(event.target.getAttribute('data-target-class'));  
}

for (let link of links) {
  link.addEventListener("click", linkClicked);
}
    
    
  </script>
</html>
```

## Accordion

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <style>

  body{
    font-family: 'Calibri';
  }
  .accordion {
    max-width: 30rem;
    counter-reset: list-number;
  }
  .step{
    border: 1px solid black;
    margin-bottom: 0.2rem;
    padding-left: 1rem;
    padding-right: 1rem;
  }

  .instructions{
    max-height: 0;
    overflow: hidden;
    transition: 1s;
    opacity: 0;
    margin-left: 48px;
  }
  .active{
    max-height: 600px;
    opacity: 1;
    transition: all 1s;
  }
  .step h1:before {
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
    background-color: black;
    color: white;
    border: 1px solid black;
  }
  h1{
    font-size: 1rem;
  }
  p{
    margin-top: 0;
  }
  
  </style>

</head>
<body>
  
  <div class="accordion">
    <div class="step">
      <h1>Eat Da PooPoo</h1>
      <div class="instructions active">
        <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Ducimus adipisci reprehenderit perspiciatis, reiciendis nam quod ipsum sapiente in. Voluptate ab laboriosam ipsam ad molestiae sunt optio soluta est explicabo architecto!</p>
      </div>
    </div>
    <div class="step">
      <h1>Drink Da PooPoo</h1>
      <div class="instructions active">
        <p>Amet consectetur adipisicing elit. Ducimus adipisci reprehenderit perspiciatis, reiciendis nam quod ipsum sapient!met consectetur adoluptate ab laboriosam ipsam ad molestiae sunt optio soluta est explicabo archite</p>
      </div>
    </div>
     <div class="step">
      <h1>Vomit Da PooPoo</h1>
      <div class="instructions active">
        <p>Od ipsum sapiente in. Voluptate ab laboriosam ipsam ad molestiae sunt optio soluta est explicabo ar ipsum dolor sit amet consectette in. Voluptate ab laboriosam ipsam ad molestiae sunt optio soluta est explicabo architecto!elit. Ducimus adipisci reprehenderit perspiciatis, reiciendis nam quod ipsum sapiente in. Volupt</p>
      </div>
    </div>
  </div>

</body>
</html>
```


## Image carousel


## Multistep form


```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <style>
    body{
      font-family: 'Calibri';
    }

    form{
      max-width: 750px;
      width: 100%;
      margin: auto;
    }
    .step-wrapper{
      border: 1px solid black;
      padding: 1rem;
      display: none;
      margin-bottom: 0.5rem;
    }
    .active{
      display: block;
    }

    input[type=text] {
      width: 100%;
      padding: 12px 20px;
      margin: 8px 0;
      box-sizing: border-box;
      border: 1px solid black;
    }

    select{
      width: 100%;
      padding: 6px 17px;
      margin: 8px 0;
      border: 1px solid black;
    }

    .button {
      background-color: lightgrey;
      border: none;
      color: white;
      padding: 15px 32px;
      text-align: center;
      text-decoration: none;
      display: inline-block;
      font-size: 16px;
      margin: 4px 2px;
      cursor: pointer;
      transition: 0.3s;
    }

    .button:hover{
      background-color: #a4a4a4;
    }

    h2{
      margin: 0;
      margin-bottom: 1rem;
    }

    textarea {
      width: 100%;
      height: 150px;
      padding: 12px 20px;
      box-sizing: border-box;
      border: 1px solid black;
    }

  </style>
</head>
<body>


<form action="#sample-url">

  <h1>Multi-step Form</h1>

  <!-- Step One -->
  <div class="step-wrapper step-one active">
    <h2>Step One</h2>
    <label for="fname">First Name</label>
    <input type="text" id="fname" name="firstname" placeholder="First name">

    <label for="lname">Last Name</label>
    <input type="text" id="lname" name="lastname" placeholder="Last name">

    <label for="country">Country</label>
    <select id="country" name="country">
      <option value="australia">Australia</option>
      <option value="canada">Canada</option>
      <option value="usa">USA</option>
    </select>
  </div> <!-- END OF Step One -->

  <!-- Step Two -->
  <div class="step-wrapper step-two">
    <h2>Step Two</h2>
    <label for="email">Email</label>
    <input type="text" id="email" name="email" placeholder="Email">

    <label for="password">Password</label>
    <input type="text" id="password" name="password" placeholder="Password">
  </div> <!-- END OF Step Two -->

  <!-- Step Three -->
  <div class="step-wrapper step-three">
    <h2>Step Three</h2>

    Gender
    <div>
      <input type="radio" id="female" name="gender" value="female">
      <label for="female">Female</label>
    </div>
    <div>
      <input type="radio" id="male" name="gender" value="male">
      <label for="male">Male</label>
    </div><br>

    What would you like to learn?
    <div>
      <input type="checkbox" id="html" name="desired-course" value="HTML">
      <label for="html">HTML</label>
    </div>
    <div>
      <input type="checkbox" id="css" name="desired-course" value="CSS">
      <label for="css">CSS</label>
    </div>
    <div>
      <input type="checkbox" id="javascript" name="desired-course" value="Javascript">
      <label for="javascript">Javascript</label>
    </div>

  </div> <!-- END OF Step Three -->

  <!-- Step Four -->
  <div class="step-wrapper step-four">
    <h2>Step Four</h2>
    
    Leave a message
    <textarea name="" id=""></textarea>

  </div> <!-- END OF Step Four -->

  <!-- Navigation buttons -->
  <button class="button">Previous</button>
  <button class="button">Next</button> <!-- END OF Navigation buttons -->
  
</form>

</body>
</html>
```

