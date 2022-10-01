## Fetch API Examples
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
</head>
<body>
  <h1>Authors</h1>
  <ul id="authors"></ul>
  
  <script>
 function createNode(element) {
      return document.createElement(element);
  }

  function append(parent, el) {
    return parent.appendChild(el);
  }

  const ul = document.getElementById('authors');
  const url = 'https://randomuser.me/api/?results=10';
  fetch(url)
  .then((resp) => resp.json())
  .then(function(data) {
    let authors = data.results;
    return authors.map(function(author) {
      let li = createNode('li'),
          img = createNode('img'),
          span = createNode('span');
      img.src = author.picture.medium;
      span.innerHTML = `${author.name.first} ${author.name.last}`;
      append(li, img);
      append(li, span);
      append(ul, li);
    })
  })
  .catch(function(error) {
    console.log(error);
  });   
  </script>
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
</head>
<body>
  <h1>Authors</h1>
  <ul id="authors"></ul>
</body>
</html>

 function createNode(element) {
      return document.createElement(element);
  }

  function append(parent, el) {
    return parent.appendChild(el);
  }

  const ul = document.getElementById('authors');
  const url = 'https://randomuser.me/api/?results=10';
  fetch(url)
  .then((resp) => resp.json())
  .then(function(data) {
    let authors = data.results;
    return authors.map(function(author) {
      let li = createNode('li'),
          img = createNode('img'),
          span = createNode('span');
      img.src = author.picture.medium;
      span.innerHTML = `${author.name.first} ${author.name.last}`;
      append(li, img);
      append(li, span);
      append(ul, li);
    })
  })
  .catch(function(error) {
    console.log(error);
  });   
```

## Fetch API Notes

```
// url (required), options (optional)
fetch('https://davidwalsh.name/some/url', {
  method: 'get'
}).then(function(response) {
  
}).catch(function(err) {
  // Error :(
});
```

```
  function reqListener() {
  var data = JSON.parse(this.responseText);
  console.log(data);
}

function reqError(err) {
  console.log('Fetch Error :-S', err);
}

var oReq = new XMLHttpRequest();
oReq.onload = reqListener;
oReq.onerror = reqError;
oReq.open('get', './api/some.json', true);
oReq.send();



fetch('./api/some.json')
  .then(
    function(response) {
      if (response.status !== 200) {
        console.log('Looks like there was a problem. Status Code: ' +
          response.status);
        return;
      }

      // Examine the text in the response
      response.json().then(function(data) {
        console.log(data);
      });
    }
  )
  .catch(function(err) {
    console.log('Fetch Error :-S', err);
  });



  fetch('users.json').then(function(response) {
    console.log(response.headers.get('Content-Type'));
    console.log(response.headers.get('Date'));

    console.log(response.status);
    console.log(response.statusText);
    console.log(response.type);
    console.log(response.url);
});
```

## XMLHttpRequest Example
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
</head>
<body>
  <h1>Authors</h1>
  <ul id="authors"></ul>
</body>
</html>

<script>
 function createNode(element) { return document.createElement(element); }
 function append(parent, el) { return parent.appendChild(el); }
  
  
 /* (1). Create a new XMLHttpRequest object */
let xhr = new XMLHttpRequest();

/* (2). Make a GET-request for a URL, then send the request over the network */
xhr.open('GET', 'https://randomuser.me/api/?results=10');
xhr.send();

/* (3). This will be called after the response is received */
xhr.onload = function() {
  if (xhr.status != 200) { // analyze HTTP status of the response
    console.log(`Error ${xhr.status}: ${xhr.statusText}`); // e.g. 404: Not Found
  } else { // show the result
    const obj = JSON.parse(xhr.response);
    console.log(obj.results);
    const ul = document.getElementById('authors');
    
    obj.results.map(function(author) {
      let li = createNode('li'),
          img = createNode('img'),
          span = createNode('span');
      img.src = author.picture.medium;
      span.innerHTML = `${author.name.first} ${author.name.last}`;
      append(li, img);
      append(li, span);
      append(ul, li);
    })
    
  }
};

  </script>
```

## XMLHttpRequest Notes
```
// Just getting XHR is a mess!
if (window.XMLHttpRequest) { // Mozilla, Safari, ...
  request = new XMLHttpRequest();
} else if (window.ActiveXObject) { // IE
  try {
    request = new ActiveXObject('Msxml2.XMLHTTP');
  } 
  catch (e) {
    try {
      request = new ActiveXObject('Microsoft.XMLHTTP');
    } 
    catch (e) {}
  }
}

// Open, send.
request.open('GET', 'https://davidwalsh.name/ajax-endpoint', true);
request.send(null);
```

## Pure Javascript popup windows
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>
.modal {
    position: fixed;
    left: 0;
    top: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(0, 0, 0, 0.5);
    opacity: 0;
    visibility: hidden;
    transform: scale(1.1);
    transition: visibility 0s linear 0.25s, opacity 0.25s 0s, transform 0.25s;
}
.modal-content {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    background-color: white;
    padding: 1rem 1.5rem;
    width: 24rem;
    border-radius: 0.5rem;
}
.close-button {
    float: right;
    width: 1.5rem;
    line-height: 1.5rem;
    text-align: center;
    cursor: pointer;
    border-radius: 0.25rem;
    background-color: lightgray;
}
.close-button:hover {
    background-color: darkgray;
}
.show-modal {
    opacity: 1;
    visibility: visible;
    transform: scale(1.0);
    transition: visibility 0s linear 0s, opacity 0.25s 0s, transform 0.25s;
}
</style>
</head>
<body>
<button class="trigger">Click here to trigger the modal!</button>
<div class="modal">
    <div class="modal-content">
        <span class="close-button">×</span>
        <h1>Hello, I am a modal!</h1>
    </div>
</div>
</body>
  <script>
var modal = document.querySelector(".modal");
var trigger = document.querySelector(".trigger");
var closeButton = document.querySelector(".close-button");

function toggleModal() {
    modal.classList.toggle("show-modal");
}

function windowOnClick(event) {
    if (event.target === modal) {
        toggleModal();
    }
}

trigger.addEventListener("click", toggleModal);
closeButton.addEventListener("click", toggleModal);
window.addEventListener("click", windowOnClick);
  
  </script>
</html>

```

## Slide in images as you scroll down
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  
  <style>
    
    html{
      box-sizing: border-box;
    }
    
    body{
      margin: 0;
    }
    
    *, *:before, *:after{
      box-sizing: inherit;
    }
    
    .align-left{
      float:left;
      margin-right: 20px;
    }
    
    .align-right{
      float: right;
      margin-left: 20px;
    }
    
    .slide-in{
      opacity: 0;
      transition: all 0.5s;
    }
    
    .align-left.slide-in{
      transform: translateX(-30%) scale(0.95);
    }
    
    .align-right.slide-in{
      transform: translateX(30%) scale(0.95);
    }
    
    .slide-in.active{
      opacity: 1;
      transform: translate(0%) scale(1);
    }
    
    
  </style>
  
</head>
<body>
   
  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Quisquam architecto veniam laudantium commodi atque. Nam enim, eligendi nobis, adipisci quis, beatae accusantium tenetur perspiciatis quia iste cum, dolor nemo ipsum perferendis aut voluptatum facere rerum totam culpa. Nulla, nihil, omnis!</p>
   
  <img src="http://via.placeholder.com/440x260" class="align-left slide-in">
  
  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Similique quo qui molestiae laboriosam temporibus possimus quaerat commodi explicabo obcaecati, itaque iusto aliquam cupiditate a nesciunt, ad corporis minima quam, earum pariatur deleniti iste corrupti. Ad laborum perspiciatis omnis, ipsa in, voluptas dolorum beatae, commodi ipsum quibusdam est officia. Mollitia eius dolore quo necessitatibus ad pariatur dolor repellat delectus quae beatae officiis at facere, maiores commodi quos nam distinctio tenetur, placeat fugit dignissimos impedit doloribus soluta molestiae! Aliquam quisquam, reprehenderit error numquam, quas voluptates ab. Doloribus, deserunt maiores. Officia, laudantium molestias sint blanditiis corrupti, ea, minus, cupiditate veritatis quia error eos!</p>
  
  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Quisquam architecto veniam laudantium commodi atque. Nam enim, eligendi nobis, adipisci quis, beatae accusantium tenetur perspiciatis quia iste cum, dolor nemo ipsum perferendis aut voluptatum facere rerum totam culpa. Nulla, nihil, omnis!</p>
   
  <img src="http://via.placeholder.com/440x260" class="align-right slide-in">
  
  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Similique quo qui molestiae laboriosam temporibus possimus quaerat commodi explicabo obcaecati, itaque iusto aliquam cupiditate a nesciunt, ad corporis minima quam, earum pariatur deleniti iste corrupti. Ad laborum perspiciatis omnis, ipsa in, voluptas dolorum beatae, commodi ipsum quibusdam est officia. Mollitia eius dolore quo necessitatibus ad pariatur dolor repellat delectus quae beatae officiis at facere, maiores commodi quos nam distinctio tenetur, placeat fugit dignissimos impedit doloribus soluta molestiae! Aliquam quisquam, reprehenderit error numquam, quas voluptates ab. Doloribus, deserunt maiores. Officia, laudantium molestias sint blanditiis corrupti, ea, minus, cupiditate veritatis quia error eos!</p>
  
  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Quisquam architecto veniam laudantium commodi atque. Nam enim, eligendi nobis, adipisci quis, beatae accusantium tenetur perspiciatis quia iste cum, dolor nemo ipsum perferendis aut voluptatum facere rerum totam culpa. Nulla, nihil, omnis!</p>
   
  <img src="http://via.placeholder.com/440x260" class="align-left slide-in">
  
  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Similique quo qui molestiae laboriosam temporibus possimus quaerat commodi explicabo obcaecati, itaque iusto aliquam cupiditate a nesciunt, ad corporis minima quam, earum pariatur deleniti iste corrupti. Ad laborum perspiciatis omnis, ipsa in, voluptas dolorum beatae, commodi ipsum quibusdam est officia. Mollitia eius dolore quo necessitatibus ad pariatur dolor repellat delectus quae beatae officiis at facere, maiores commodi quos nam distinctio tenetur, placeat fugit dignissimos impedit doloribus soluta molestiae! Aliquam quisquam, reprehenderit error numquam, quas voluptates ab. Doloribus, deserunt maiores. Officia, laudantium molestias sint blanditiis corrupti, ea, minus, cupiditate veritatis quia error eos!</p>
  

  <script>
    const sliderImages = document.querySelectorAll('.slide-in');
            
    function debounce(func, wait = 10, immediate = true){
      
      var timeout;
      
      return function(){
        
        var context = this, args = arguments;
        
        var later = function(){
          timeout = null;
          if(!immediate) func.apply(context, args);
        };
        
        var callNow = immediate && !timeout;
        clearTimeout(timeout);
        timeout = setTimeout(later, wait);
        if(callNow) func.apply(context, args);
        
      }
      
    }
    
    
    function checkSlide(e){
            
      sliderImages.forEach(sliderImage => {
        
        const slideInAt = (window.scrollY + window.innerHeight) - sliderImage.height/2;
        
        const imageBottom = sliderImage.offsetTop + sliderImage.height;
        
        const isHalfShown = slideInAt > sliderImage.offsetTop;
        
        const isNotScrolledPast = window.scrollY < imageBottom;
        
        
        if(isHalfShown && isNotScrolledPast){
          sliderImage.classList.add('active');
        }else{
          sliderImage.classList.remove('active');
        }
        
      });
      
    }
    
   
   
    //window.addEventListener('scroll', checkSlide);
    window.addEventListener('scroll', debounce(checkSlide));
    
  </script>
  
  
</body>
</html>
```

## Fade in images as you scroll
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Document</title>
  
  <style>
  img {
      opacity: 1;
      transition: opacity 0.6s;
    }

    img[data-src] {
        opacity: 0;
    }
  </style>
  
</head>
<body>
  
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Quisquam architecto veniam laudantium commodi atque. Nam enim, eligendi nobis, adipisci quis, beatae accusantium tenetur perspiciatis quia iste cum, dolor nemo ipsum perferendis aut voluptatum facere rerum totam culpa. Nulla, nihil, omnis!</p> 
  <img data-src="http://via.placeholder.com/440x260">
  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Similique quo qui molestiae laboriosam temporibus possimus quaerat commodi explicabo obcaecati, itaque iusto aliquam cupiditate a nesciunt, ad corporis minima quam, earum pariatur deleniti iste corrupti. Ad laborum perspiciatis omnis, ipsa in, voluptas dolorum beatae, commodi ipsum quibusdam est officia. Mollitia eius dolore quo necessitatibus ad pariatur dolor repellat delectus quae beatae officiis at facere, maiores commodi quos nam distinctio tenetur, placeat fugit dignissimos impedit doloribus soluta molestiae! Aliquam quisquam, reprehenderit error numquam, quas voluptates ab. Doloribus, deserunt maiores. Officia, laudantium molestias sint blanditiis corrupti, ea, minus, cupiditate veritatis quia error eos!</p>
  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Quisquam architecto veniam laudantium commodi atque. Nam enim, eligendi nobis, adipisci quis, beatae accusantium tenetur perspiciatis quia iste cum, dolor nemo ipsum perferendis aut voluptatum facere rerum totam culpa. Nulla, nihil, omnis!</p>
  <img data-src="http://via.placeholder.com/640x260">
  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Similique quo qui molestiae laboriosam temporibus possimus quaerat commodi explicabo obcaecati, itaque iusto aliquam cupiditate a nesciunt, ad corporis minima quam, earum pariatur deleniti iste corrupti. Ad laborum perspiciatis omnis, ipsa in, voluptas dolorum beatae, commodi ipsum quibusdam est officia. Mollitia eius dolore quo necessitatibus ad pariatur dolor repellat delectus quae beatae officiis at facere, maiores commodi quos nam distinctio tenetur, placeat fugit dignissimos impedit doloribus soluta molestiae! Aliquam quisquam, reprehenderit error numquam, quas voluptates ab. Doloribus, deserunt maiores. Officia, laudantium molestias sint blanditiis corrupti, ea, minus, cupiditate veritatis quia error eos!</p>
  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Quisquam architecto veniam laudantium commodi atque. Nam enim, eligendi nobis, adipisci quis, beatae accusantium tenetur perspiciatis quia iste cum, dolor nemo ipsum perferendis aut voluptatum facere rerum totam culpa. Nulla, nihil, omnis!</p>
  <img data-src="http://via.placeholder.com/940x260">
  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Similique quo qui molestiae laboriosam temporibus possimus quaerat commodi explicabo obcaecati, itaque iusto aliquam cupiditate a nesciunt, ad corporis minima quam, earum pariatur deleniti iste corrupti. Ad laborum perspiciatis omnis, ipsa in, voluptas dolorum beatae, commodi ipsum quibusdam est officia. Mollitia eius dolore quo necessitatibus ad pariatur dolor repellat delectus quae beatae officiis at facere, maiores commodi quos nam distinctio tenetur, placeat fugit dignissimos impedit doloribus soluta molestiae! Aliquam quisquam, reprehenderit error numquam, quas voluptates ab. Doloribus, deserunt maiores. Officia, laudantium molestias sint blanditiis corrupti, ea, minus, cupiditate veritatis quia error eos!</p>
  
  
    <script>
const sliderImages = document.querySelectorAll('img');

           
function debounce(func, wait = 10, immediate = true){
  
  var timeout;
  
  return function(){
    
    var context = this, args = arguments;
    
    var later = function(){
      timeout = null;
      if(!immediate) func.apply(context, args);
    };
    
    var callNow = immediate && !timeout;
    clearTimeout(timeout);
    timeout = setTimeout(later, wait);
    if(callNow) func.apply(context, args);
    
  }
  
}

var isInViewport = function (elem) {
  var bounding = elem.getBoundingClientRect();
    return (
        bounding.top >= 0 &&
        bounding.left >= 0 &&
        bounding.bottom <= (window.innerHeight || document.documentElement.clientHeight) &&
        bounding.right <= (window.innerWidth || document.documentElement.clientWidth)
    );
};
    
    
function checkSlide(e){
  sliderImages.forEach(sliderImage => {

  if(isInViewport(sliderImage) && !sliderImage.getAttribute('src')){
    sliderImage.setAttribute('src', sliderImage.getAttribute('data-src') );
    sliderImage.onload = function() {
      sliderImage.removeAttribute('data-src');
    };
  }
  });
}
window.addEventListener('load', debounce(checkSlide));
window.addEventListener('scroll', debounce(checkSlide));
    
  </script>
  
</body>
</html>
```

## Accordion menu

```
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>

.accordion {
  background-color: #eee;
  color: #444;
  cursor: pointer;
  padding: 18px;
  width: 100%;
  border: none;
  text-align: left;
  outline: none;
  font-size: 15px;
  transition: 0.4s;
}

.active, .accordion:hover {
  background-color: #ccc;
}

.accordion:after {
  content: '\002B';
  color: #777;
  font-weight: bold;
  float: right;
  margin-left: 5px;
}

.active:after {
  content: "\2212";
}

.panel {
  padding: 0 18px;
  background-color: white;
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.2s ease-out;
}
</style>
</head>
<body>

<h2>Accordion with symbols</h2>
<p>In this example we have added a "plus" sign to each button. When the user clicks on the button, the "plus" sign is replaced with a "minus" sign.</p>

<button class="accordion">Section 1</button>
<div class="panel">
  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.</p>
</div>

<button class="accordion">Section 2</button>
<div class="panel">
  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.</p>
</div>

<button class="accordion">Section 3</button>
<div class="panel">
  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.</p>
</div>

<script>
var accordion = document.getElementsByClassName("accordion");
var i;

for (i = 0; i < accordion.length; i++) {
  accordion[i].addEventListener("click", function() {
    this.classList.toggle("active");
    var panel = this.nextElementSibling;
    if (panel.style.maxHeight) {
      panel.style.maxHeight = null;
    } else {
      panel.style.maxHeight = panel.scrollHeight + "px";
    } 
  });
}
</script>

</body>
</html>
```

## Toggling classes
```
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
.mystyle {
  width: 100%;
  padding: 25px;
  background-color: coral;
  color: white;
  font-size: 25px;
  box-sizing: border-box;
}
</style>
</head>
<body>

<p>Click the "Try it" button to toggle between adding and removing the "mystyle" class name of the DIV element:</p>

<button>Try it</button>

<div id="myDIV">
This is a DIV element.
</div>

<script>

document.querySelectorAll("button")[0].addEventListener("click", myFunction);

function myFunction() {
   var element = document.getElementById("myDIV");
   element.classList.toggle("mystyle");
}
</script>

</body>
</html>
```

## Fade in images on load
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>
  img {
      opacity: 1;
      transition: opacity 0.3s;
  }

  img[data-src] {
      opacity: 0;
  }
  </style>
</head>
<body>

  <img data-src="https://via.placeholder.com/300/09f" alt="">
  <img data-src="https://via.placeholder.com/300/0000FF" alt="">
  <img data-src="https://via.placeholder.com/300/008000" alt="">
  <img data-src="https://via.placeholder.com/300/ff0000" alt="">
  
  <script>
  [].forEach.call(document.querySelectorAll('img[data-src]'), function(img) {
    img.setAttribute('src', img.getAttribute('data-src'));
    img.onload = function() {
      img.removeAttribute('data-src');
    };
  });
  </script>

  
</body>
</html>
```

## Sequential image fade in
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>
    body { 
      background: #000;
      margin: 0;
    }
    
    div#cars{
      font-size: 0;
      background: #000;
    }
    
    div#cars img {
      width: 50%;
      height: auto; 
      opacity: 0;
      transition: 0.8s opacity;
    }
    
    div#cars img.visible {
      opacity: 1;
    }
    
  </style>
</head>
<body>

<div id="cars">
  <img src="https://s3-us-west-2.amazonaws.com/s.cdpn.io/4273/talbot-lago-t23-teardrop-coupé.jpg" alt="Photograph of black Talbot Lago T23 Teardrop Coupé">
  <img src="https://s3-us-west-2.amazonaws.com/s.cdpn.io/4273/alfa-romeo-bat-7.jpg" alt="Photograph of blue Alfa Romeo BAT-7">
  <img src="https://s3-us-west-2.amazonaws.com/s.cdpn.io/4273/hispano-suiza-dubonnet-xenia-top.jpg" alt="Photograoh of Hispano-Suiza Dubonnet Xenia from above">
  <img src="https://s3-us-west-2.amazonaws.com/s.cdpn.io/4273/hispano-suiza-dubonnet-xenia-back.jpg" alt="Photograoh of Hispano-Suiza Dubonnet Xenia from behind">
</div>
  
  
  <script>
    window.onload = function() {
      var cars = document.querySelectorAll("#cars img"), i = 1;
      Array.prototype.forEach.call(cars, function(car) { 
        setTimeout(function(){ car.classList.add("visible") }, 250*i)
        i++;
      })
    };
  </script>
</body>
</html>
```

## Responsive image slider (with lazy loading) - pure JS

To be continued...

## Form validation

When an element is valid:

The element matches the :valid CSS pseudo-class; this will let you apply a specific style to valid elements. If the user tries to send the data, the browser will submit the form, provided there is nothing else stopping it from doing so (e.g., JavaS

When an element is invalid:

The element matches the :invalid CSS pseudo-class; this will let you apply a specific style to invalid elements. If the user tries to send the data, the browser will block the form and display an error message

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>
  input:invalid {
  border: 2px dashed red;
}

input:valid {
  border: 2px solid black;
}
  </style>
</head>
<body>

  
  <form>
  <label for="choose">Would you prefer a banana or cherry?</label>
  <input id="choose" name="i_like" required>
  <button>Submit</button>
</form>
  
  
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

input:invalid {
  border: 2px dashed red;
}

input:valid {
  border: 2px solid black;
}
    
  </style>
</head>
<body>
  
  
<form>
  <label for="choose">Would you prefer a banana or a cherry?</label>
  <input id="choose" name="i_like" required pattern="banana|cherry">
  <button>Submit</button>
</form>
  
  
</body>
</html>

<form>
  <div>
    <label for="choose">Would you prefer a banana or a cherry?</label>
    <input id="choose" name="i_like" required minlength="6" maxlength="6">
  </div>
  <div>
    <label for="number">How many would you like?</label>
    <input type="number" id="number" name="amount" value="1" min="1" max="10">
  </div>
  <div>
    <button>Submit</button>
  </div>
</form>
```

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
</head>
<body>

 
<form>
  <label for="mail">I would like you to provide me an e-mail</label>
  <input type="email" id="mail" name="mail">
  <button>Submit</button>
</form>
  
  
  <script>

    
var email = document.getElementById("mail");

email.addEventListener("input", function (event) {
  if (email.validity.typeMismatch) {
    email.setCustomValidity("I expect an e-mail, darling!");
  } else {
    email.setCustomValidity("");
  }
});
    
    
  </script>
  
</body>
</html>
```

```
<!-- Learn about this code on MDN: https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/Form_validation -->

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Document</title>
</head>
  <style>
  /* This is just to make the example nicer */
body {
  font: 1em sans-serif;
  padding: 0;
  margin : 0;
}

form {
  max-width: 200px;
}

p * {
  display: block;
}

input[type=email]{
  -webkit-appearance: none;

  width: 100%;
  border: 1px solid #333;
  margin: 0;

  font-family: inherit;
  font-size: 90%;

  -moz-box-sizing: border-box;
  box-sizing: border-box;
}

/* This is our style for the invalid fields */
input:invalid{
  border-color: #900;
  background-color: #FDD;
}

input:focus:invalid {
  outline: none;
}

/* This is the style of our error messages */
.error {
  width  : 100%;
  padding: 0;
 
  font-size: 80%;
  color: white;
  background-color: #900;
  border-radius: 0 0 5px 5px;
 
  -moz-box-sizing: border-box;
  box-sizing: border-box;
}

.error.active {
  padding: 0.3em;
}

  </style>

<body>
  
  <form novalidate>
  <p>
    <label for="mail">
      <span>Please enter an email address:</span>
      <input type="email" id="mail" name="mail">
      <span class="error" aria-live="polite"></span>
    </label>
  </p>
  <button>Submit</button>
</form>

  
</body>
  
    <script>
// There are many ways to pick a DOM node; here we get the form itself and the email
// input box, as well as the span element into which we will place the error message.

var form  = document.getElementsByTagName('form')[0];
var email = document.getElementById('mail');
var error = document.querySelector('.error');

email.addEventListener("input", function (event) {
  // Each time the user types something, we check if the
  // email field is valid.
  if (email.validity.valid) {
    // In case there is an error message visible, if the field
    // is valid, we remove the error message.
    error.innerHTML = ""; // Reset the content of the message
    error.className = "error"; // Reset the visual state of the message
  }
}, false);
form.addEventListener("submit", function (event) {
  // Each time the user tries to send the data, we check
  // if the email field is valid.
  if (!email.validity.valid) {
    
    // If the field is not valid, we display a custom
    // error message.
    error.innerHTML = "I expect an e-mail, darling!";
    error.className = "error active";
    // And we prevent the form from being sent by canceling the event
    event.preventDefault();
  }
}, false);
  </script>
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
  .email-field:valid {
  border-color: black;
}
.email-field:invalid {
  border-color: red;
}

</style>
  
  
</head>
<body>

  
<form id="signUpForm">
  <input type="email" id="emailField" required>
  <button id="okButton" disabled>OK</button>
</form>

 
  
</body>
  
<script>
const signUpForm = document.getElementById('signUpForm');
const emailField = document.getElementById('emailField');
const okButton = document.getElementById('okButton');
  
emailField.addEventListener('keyup', function (event) {
  isValidEmail = emailField.checkValidity();
  
  if ( isValidEmail ) {
    okButton.disabled = false;
  } else {
    okButton.disabled = true;
  }
});
  
okButton.addEventListener('click', function (event) {
  signUpForm.submit();
});
</script>
  
  
</html>
```
