## HTML Custom Elements with Javascript

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>
    h3{ color: purple; }
  </style>
</head>
<body>
  <h3>Hello world</h3>
<user-card name="John Doe" avatar="https://randomuser.me/api/portraits/men/1.jpg">
    <div slot="email">johndoe@gmail.com</div>
    <div slot="phone">555-555-5555</div>
  </user-card>
  <user-card name="Jane Doe" avatar="https://randomuser.me/api/portraits/women/1.jpg">
    <div slot="email">janedoe@gmail.com</div>
    <div slot="phone">333-333-3333</div>
  </user-card>
</body>

<script>	
const template = document.createElement('template')
template.innerHTML = `
<style>
  .user-card {
		font-family: 'Arial', sans-serif;
		background: #f4f4f4;
		width: 500px;
		display: grid;
		grid-template-columns: 1fr 2fr;
		grid-gap: 10px;
		margin-bottom: 15px;
		border-bottom: darkorchid 5px solid;
	}

	.user-card img {
		width: 100%;
	}

	.user-card button {
		cursor: pointer;
		background: darkorchid;
		color: #fff;
		border: 0;
		border-radius: 5px;
		padding: 5px 10px;
	}
  </style>
<div class="user-card">
  <img />
  <div>
    <h3></h3>
    <div class="info">
      <p><slot name="email"/></p>
      <p><slot name="phone"/></p>
    </div>
    <button id="toggle-info">Hide Info</button>
  </div>
</div>
`;

class UserCard extends HTMLElement{
  constructor(){
    super();
    
    this.showInfo = true;
    
    this.attachShadow({ mode: 'open' })
    this.shadowRoot.appendChild(template.content.cloneNode(true))
    this.shadowRoot.querySelector('h3').innerText = this.getAttribute('name')
    this.shadowRoot.querySelector('img').src = this.getAttribute('avatar')
  }
  
toggleInfo() {
    this.showInfo = !this.showInfo;

    const info = this.shadowRoot.querySelector('.info');
    const toggleBtn = this.shadowRoot.querySelector('#toggle-info');

    if(this.showInfo) {
      info.style.display = 'block';
      toggleBtn.innerText = 'Hide Info';
    } else {
      info.style.display = 'none';
      toggleBtn.innerText = 'Show Info';
    }
  }
  
  connectedCallback(){
    this.shadowRoot.querySelector("#toggle-info").addEventListener("click",() => {
      this.toggleInfo()
    })
  }
  
  disconnectedCallback(){
    this.shadowRoot.querySelector("#toggle-info").removeEventListener();
  }

}
window.customElements.define('user-card', UserCard)

</script>
</html>
```

## Shopping Cart (Incomplete)
```
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<title>Document</title>
</head>
<body>
	<div id="catalogueDiv"></div>
	<div id="cartDiv">
		<h1>Your Cart</h1>
	</div>

	<script>

	class Cart {
      
      /* Insert complete store catalogue into Cart class */
	  constructor(completeCatalogue, myCart = []) {
        this.completeCatalogue = completeCatalogue;
        this.myCart = myCart;
	  }
      
      /* Displays complete store catalogue by looping through
         catalogue array and building HTML */
      displayCompleteCatalogue(){
        let catalogueDiv = document.getElementById("catalogueDiv");
        
        for (let item of this.completeCatalogue) {
          
          // console.log(item)
          let post = createNode('div');
          post.textContent = item.productName +", $" + item.price;
          let addToCart = createNode('button');
          addToCart.textContent = 'Add to Cart';
          addToCart.setAttribute('data-productInfo', JSON.stringify(item) );
          addToCart.addEventListener("click", (event) => {
			this.addToCart(event.target)  
          })
          
          append(catalogueDiv, post);
          append(catalogueDiv, addToCart);
        }
      }
      
      /* Adds item to myCart array */
      addToCart(item){
      	let productInfo = JSON.parse( item.getAttribute('data-productInfo') );

      	this.myCart.push(productInfo);

      	console.log(this.myCart)
      	//this.updateCart()
      }

      displayCart(){
      	let cartDiv = document.getElementById("cartDiv");

      	const myCart = [
			{ productID: 1328, productName: "Shirt", price: 24.95, qty: 2 },
			{ productID: 3529, productName: "Jeans", price: 19.95, qty: 1 },
			{ productID: 8435, productName: "Tracksuit Pants", price: 9.95, qty: 1 }
		];

      	for (let cartItem of myCart) {
      		let post = createNode('div');
            post.textContent = cartItem.productName +", $" + cartItem.price +" x " + cartItem.qty;
            append(cartDiv, post);
      	}

      	let total = 0;
      	for (let cartItem of myCart) {
      		total +=  cartItem.price * cartItem.qty
      	}

      	let totalPrice = createNode('div');
      		totalPrice.textContent = 'Total: $' + total.toFixed(2);
      	append(cartDiv, totalPrice);

      	let proceedToCheckout = createNode('button');
      	    proceedToCheckout.textContent = 'Proceed to Checkout';
      	append(cartDiv, proceedToCheckout);
      }
	  
	}
	
	/* Complete Catalogue Data */	
    const completeCatalogue = [
		{ productID: 1328, productName: "Shirt", price: 24.95, qty: 0 },
		{ productID: 3529, productName: "Jeans", price: 19.95, qty: 0 },
		{ productID: 8435, productName: "Tracksuit Pants", price: 9.95, qty: 0 }
	];
     
    /* Initialise Cart Class */ 
    let newCartInstance = new Cart(completeCatalogue)
    newCartInstance.displayCompleteCatalogue()
    newCartInstance.displayCart()

    
   
/* HTML utility functions */
function createNode(element) { return document.createElement(element); }
function append(parent, el) { return parent.appendChild(el); }
/* END HTML utility functions */


	</script>
</body>
</html>

```
## JS Cart Libraries

### Libraries
- https://www.cssscript.com/shopping-cart-localstorage
- https://github.com/ecomplus/shopping-cart

### Tutorials
- https://www.section.io/engineering-education/javascript-shopping-cart-using-arrays-and-objects
- https://www.codehim.com/collections/javascript-shopping-cart-examples-with-demo/
- https://www.smashingmagazine.com/2019/08/shopping-cart-html5-web-storage/
- https://www.codehim.com/collections/javascript-shopping-cart-examples-with-demo/

## Cookies vs LocalStorage
- https://www.pivotpointsecurity.com/blog/local-storage-versus-cookies-which-to-use-to-securely-store-session-tokens/
- https://stackoverflow.com/questions/3220660/local-storage-vs-cookies

## Pills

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
  font-family: "Calibri";
}

a{
  background-color:  lightgrey;
  padding: 0.5rem 1rem;
  border-radius: 0.5rem 0.5rem 0 0;
  text-decoration: none;
  color: black;
  transition: 0.2s;
}
a:hover{
  background-color: grey;
}

.active{
  background-color: grey;
}

hr{
  border: 0;
  border-top: 1px solid black;
  margin-top: 13px;
}

h1{
  margin-top: 0.5rem;
  margin-bottom: 0rem;
}

.content-wrapper{
  position: relative;
}

.content{
  border: 1px solid black;
  position: absolute;
  opacity: 0;
  padding: 0rem 1rem;
  transition: 0.2s;
}

.visible{
  opacity: 1;
}
  </style>
</head>
<body>

<nav>
  <a href="#" id="content-one" class="active">Title 1</a>
  <a href="#" id="content-two">Title 2</a>
  <a href="#" id="content-three">Title 3</a>
</nav>

<hr>


<div class="content-wrapper">
  
  <div class="content visible" data-target="content-one">
    <h1>Title 1</h1>
    <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Dolorum accusantium doloremque fugiat reiciendis sint tempora quas necessitatibus excepturi recusandae nulla quos odio beatae molestias minima vero quis, labore quasi atque.</p>
  </div>

  <div class="content" data-target="content-two">
    <h1>Title 2</h1>
    <p>Ut enim ad minima veniam, quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur? Quis autem vel eum iure reprehenderit qui in ea voluptate velit esse quam nihil molestiae consequatur, vel illum qui dolorem eum fugiat quo voluptas nulla pariatur?</p>
  </div>

  <div class="content" data-target="content-three">
    <h1>Title 3</h1>
    <p>At vero eos et accusamus et iusto odio dignissimos ducimus qui blanditiis praesentium voluptatum deleniti atque corrupti quos dolores et quas molestias excepturi sint occaecati cupiditate non provident, similique sunt in culpa qui officia deserunt mollitia animi, id est laborum et dolorum fuga. Et harum quidem rerum facilis est et expedita distinctio.</p>
  </div>

</div>

</body>
  <script>

/* (1). Get all links and add an event listener to each */
const links = document.getElementsByTagName("a");
for (let link of links) { link.addEventListener("click", processClickedLink); }


function processClickedLink(event){

/* (2). Remove the .visible class from every .content div */
  contents = document.querySelectorAll(".content");

  for(content of contents){
    content.classList.remove("visible")
  }

/* (3). Get the link's id and select the .content div with the corresponding data-target */
  id = event.target.getAttribute('id')
  t = document.querySelector("[data-target=" + id + "]")

/* (4). Add the .visible class to the selected .content div*/
  t.classList.add("visible")

/* (5). Update active link */
  for(link of links){ link.classList.remove("active") }
  event.target.classList.add("active")

}
    
  </script>
</html>

```

## Accordion

```
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>

body{
  font-family: 'Calibri';
}
.accordion-wrapper {
  counter-reset: list-number;
}

.accordion-inner-wrapper {
  border:1px solid black;
  margin-bottom: 0.3rem;
}

.accordion {
  background-color: #eee;
  color: #444;
  cursor: pointer;
  padding: 14px 18px;
  width: 100%;
  border: none;
  text-align: left;
  outline: none;
  font-size: 15px;
  transition: 0.4s;
}

.accordion:before {
  counter-increment: list-number;
  content: counter(list-number);
  margin-right: 10px;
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

.active, .accordion:hover {
  background-color: #ccc;
}

.accordion:after {
  content: '\002B';
  color: black;
  font-weight: bold;
  float: right;
  margin-left: 5px;
  margin-top: 9px;
}
.active:after {
  content: "\2212";
}

.panel {
  margin-left: 65px;
  max-height: 0;
  overflow: hidden;
  transition: 0.4s;
  opacity: 0; 
}
.active-panel{ 
  opacity: 1; 
}

</style>
</head>
<body>

<h2>Accordion with symbols</h2>
<p>In this example we have added a "plus" sign to each button. When the user clicks on the button, the "plus" sign is replaced with a "minus" sign.</p>

<div class="accordion-wrapper">

  <div class="accordion-inner-wrapper">
    <button class="accordion">Section One</button>
    <div class="panel">
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.</p>
    </div>
  </div>

  <div class="accordion-inner-wrapper">
    <button class="accordion">Section Two</button>
    <div class="panel">
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.</p>
    </div>
  </div>

  <div class="accordion-inner-wrapper">
    <button class="accordion">Section Three</button>
    <div class="panel">
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.</p>
    </div>
  </div>
</div>

<script>
var accordion = document.getElementsByClassName("accordion");

for (var i = 0; i < accordion.length; i++) {
  accordion[i].addEventListener("click", function() {

    this.classList.toggle("active");

    /* Toggle panel height and opacity */
    var panel = this.nextElementSibling;
    if (panel.style.maxHeight) {
      panel.style.maxHeight = null;
      panel.classList.remove("active-panel")
    } else {
      panel.style.maxHeight = panel.scrollHeight + "px";
      panel.classList.add("active-panel")
    } 
  });
}
</script>
</body>
</html>
```
## Image carousel libraries
- https://splidejs.com
- https://www.embla-carousel.com
- https://flickity.metafizzy.co
- https://nickpiscitelli.github.io/Glider.js
- http://ganlanyuan.github.io/tiny-slider
- https://blueimp.github.io/Gallery
- https://swiperjs.com
- https://swiffyslider.com/examples
- https://keen-slider.io
- https://glidejs.com/docs
- https://pawelgrzybek.github.io/siema
- https://loryjs.github.io/lory
- https://github.com/abhiomkar/portfolio-js
- https://github.com/pasor1/vanilla-js-infinite-carousel

Coding notes:
- https://web.dev/css-scroll-snap/#example:-a-horizontal-gallery

## Image carousel
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>
    .wrapper{
      width: 100%;
      max-width: 800px;
      overflow: hidden;
      border: 1px solid black;
      margin: auto;
    }
    .inner-wrapper{
      width: 9300px;
      /*transform: translateX(-300px)*/
      transition: 0.2s;
    }
    .img-wrapper{
      width: 200px;
      background-color: skyblue;
      height: 200px;
      display: inline-block;
    }

    .img-wrapper img{
      /*display: block;*/
    }
/*    .img-wrapper img{
      position: absolute;
      width: 100%;
      display: inline-block;
    }*/

 

  </style>
</head>
<body>
  
<div class="wrapper">
  
  <div class="inner-wrapper">

    <div class="inner-inner-wrapper">
      
          <div class="img-wrapper">
            <img src="https://picsum.photos/200/200" alt="">
          </div>
          <div class="img-wrapper">
            <img src="https://picsum.photos/200/200" alt="">
          </div>
          <div class="img-wrapper">
            <img src="https://picsum.photos/200/200" alt="">
          </div>
          <div class="img-wrapper">
            <img src="https://picsum.photos/200/200" alt="">
          </div>
          <div class="img-wrapper">
            <img src="https://picsum.photos/200/200" alt="">
          </div>

    </div>

  </div>
</div>

<button id="left">Left</button>
<button id="right">Right</button>

    <!-- <img src="https://picsum.photos/200/200" alt="">
    <img src="https://picsum.photos/200/200" alt="">
    <img src="https://picsum.photos/200/200" alt="">
    <img src="https://picsum.photos/200/200" alt="">
    <img src="https://picsum.photos/200/200" alt="">
    <img src="https://picsum.photos/200/200" alt="">
    <img src="https://picsum.photos/200/200" alt=""> -->




  <script>
    // let left = document.getElementById("left");
    // let right = document.getElementById("right");
    // let innerWrapper = document.querySelector(".inner-wrapper")
    // let translateX = 0;

    // left.addEventListener("click", () => { 
    //   translateX += 200;
    //   innerWrapper.style.transform="translateX(-" + translateX + "px)"
    // })

    // right.addEventListener("click", () => { 
    //   translateX -= 200; 
    //   innerWrapper.style.transform="translateX(-" + translateX + "px)"
    // })


    window.addEventListener("load", getWrapperWidth);
    window.addEventListener("resize", getWrapperWidth);

    function getWrapperWidth(){
      return document.querySelector(".wrapper").offsetWidth;
      console.log(imgWrapperWidth)
      for(item of document.querySelectorAll(".img-wrapper")){ 
        item.style.width = imgWrapperWidth / 4;
      }


    }

  </script>
</body>
</html>


<!-- https://www.w3schools.com/howto/howto_css_menu_horizontal_scroll.asp
https://www.w3schools.com/howto/tryit.asp?filename=tryhow_css_menu_hor_scroll
https://htmldom.dev/drag-to-scroll/
https://codepen.io/thenutz/pen/VwYeYEE -->


```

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

    input[type=text],
    input[type=email],
    input[type=password] {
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


<form id="sampleForm">

  <h1>Multi-step Form</h1>

  <!-- Step One -->
  <div class="step-wrapper active">
    <h2>Step One</h2>
    <label for="fname">First Name</label>
    <input type="text" id="fname" class="formInput" name="firstname" placeholder="First name" required>

    <label for="lname">Last Name</label>
    <input type="text" id="lname" class="formInput" name="lastname" placeholder="Last name" required>

    <label for="country">Country</label>
    <select id="country" class="formInput" name="country" required>
      <option value="">Please choose a country</option>
      <option value="australia">Australia</option>
      <option value="canada">Canada</option>
      <option value="usa">USA</option>
    </select>
  </div> <!-- END OF Step One -->

  <!-- Step Two -->
  <div class="step-wrapper">
    <h2>Step Two</h2>
    <label for="email">Email</label>
    <input type="email" id="email" class="formInput" name="email" placeholder="Email" required>

    <label for="password">Password</label>
    <input type="password" id="password" class="formInput" name="password" placeholder="Password" required>
  </div> <!-- END OF Step Two -->

  <!-- Step Three -->
  <div class="step-wrapper">
    <h2>Step Three</h2>

    Gender
    <div>
      <input type="radio" id="female" name="gender" value="female" required>
      <label for="female">Female</label>
    </div>
    <div>
      <input type="radio" id="male" name="gender" value="male" required>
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
  <div class="step-wrapper">
    <h2>Step Four</h2>
    
    Leave a message
    <textarea name="" id="" required></textarea>

  </div> <!-- END OF Step Four -->

  <!-- Navigation buttons -->
  <button class="button" id="previous">Previous</button>
  <button class="button" id="next">Next</button> <!-- END OF Navigation buttons -->
  
  <span id="counterSpan"></span>
</form>

<script>


/* 'Next' and 'Previous' buttons */
let previous = document.getElementById("previous")
let next = document.getElementById("next")

let counterSpan = document.getElementById("counterSpan")

let sampleForm = document.getElementById("sampleForm")
let formSteps = document.querySelectorAll(".step-wrapper")

/* Counter represents form step */
let counter = 0;


sampleForm.addEventListener('submit', (event) => {
  event.preventDefault();
});


previous.addEventListener("click", () => {

  /* Update counter */
  if(counter <= 0) return;
  counter -= 1
  counterSpan.innerHTML = counter

  /* Check for valid inputs of active step. If not, terminate the function */
  inputsOfActiveFormStep = formSteps[counter].querySelectorAll(".formInput");
  for(inp of inputsOfActiveFormStep){ 
    if( !inp.checkValidity() ) { return false }
  }

  /* If active part of form validates, make next step of form active instead */
  for(step of formSteps){ step.classList.remove("active") }
  formSteps[counter].classList.add("active")

})

next.addEventListener("click", () => {

  /* Check for valid inputs of active step. If not, terminate the function */
  inputsOfActiveFormStep = formSteps[counter].querySelectorAll(".formInput");
  for(inp of inputsOfActiveFormStep){ 
    console.log(inp)
    if( !inp.checkValidity() ) { return false }
  }

  /* Update counter */
  if(counter >= formSteps.length - 1) return;
  counter += 1
  counterSpan.innerHTML = counter

  /* If active part of form validates, make next step of form active instead */
  for(step of formSteps){ step.classList.remove("active") }
  formSteps[counter].classList.add("active")

})
 
</script>
</body>
</html>
```
## super()
The super keyword is used to call the constructor of its parent class to access the parent's properties and methods.
