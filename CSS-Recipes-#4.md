## Fullscreen background image
```
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<title>Document</title>
	<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.2/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-Zenh87qX5JnK2Jl0vWa8Ck2rdkQ2Bzep5IDxbcnCeuOxjzrPF/et3URy9Bv1WTRi" crossorigin="anonymous">
	<style>
body, html {
  height: 100%;
  margin: 0;

    /* The image used */
  background-image: url("https://i.picsum.photos/id/45/1800/1000.jpg?hmac=E2tf8cnPQIqw7JQcd1qzPEqD1A6Znlt2AV6c8e9IgBU");

  /* Full height */
  height: 100%; 

  /* Center and scale the image nicely */
  background-position: center;
  background-repeat: no-repeat;
  background-size: cover;
  position: relative;

}

span{
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background-color: orangered;
  color: white;
  padding:  1rem 2rem;
  opacity:  0.6;
}

header{
	height:  3rem;
	color: white;
background: rgb(0,0,0);
background: linear-gradient(180deg, rgba(0,0,0,0.8421569311318278) 0%, rgba(0,0,0,0.7889356426164216) 16%, rgba(0,0,0,0.7441177154455532) 42%, rgba(0,0,0,0.5732493681066176) 60%, rgba(0,0,0,0.44439782749037116) 85%, rgba(0,0,0,0) 100%);
}

footer{
	height:  3rem;
	color: white;
background: rgb(0,0,0);
background: linear-gradient(0deg, rgba(0,0,0,0.8421569311318278) 0%, rgba(0,0,0,0.7889356426164216) 16%, rgba(0,0,0,0.7441177154455532) 42%, rgba(0,0,0,0.5732493681066176) 60%, rgba(0,0,0,0.44439782749037116) 85%, rgba(0,0,0,0) 100%);
}



	</style>
</head>
<body class="d-flex flex-column h-100">
	<header class="d-flex align-items-center">
		<div class="me-auto p-2">Flex item</div>
  		<div class="p-2">Flex item</div>
  		<div class="p-2">Flex item</div>
	</header>

	<span>Hello gorgeous girl</span>

	<footer class="d-flex mt-auto">
		<div class="me-auto p-2">Flex item</div>
  		<div class="p-2">Flex item</div>
  		<div class="p-2">Flex item</div>
	</footer>

</body>
</html>
```

## Sass with live reload

```
mkdir my-project
cd my-project
npm init -y
npm install sass --save-dev

create an index.html file

touch src/scss/main.scss, and in it:
$bg-color: coral;
body{
	background-color: $bg-color;
}

sass --watch src/scss:dist/css

npm install parcel-bundler --save-dev

in index.html, 
<link rel="stylesheet" href="scss/main.scss" />

In package.json
"scripts": {
  "dev": "parcel src/index.html",
  "build": "parcel build src/index.html"
},

npm run dev
Go to http://localhost:xxxx
```
 
## Using two Bootstrap versions simultaneously
- https://formden.com/blog/isolate-bootstrap

Downsides of this approach:
- Bootstrap versions use different grids, so you cannot use both grids on same page
- The default spacing around elements is different in newer versions of Bootstrap, and making the spacing identical isn't straight-forward
## Vertical Text
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>
  .wrapper{
    max-width: 400px;
    margin: auto;
  }

  h3{
     
      font: bold 12px Sans-Serif;
      letter-spacing: 2px;
      text-transform: uppercase;
      background: #369;
      color: #fff;
      padding: 5px 1rem;
      margin: 0 0 10px 0;
      line-height: 24px;
  }

  aside{
    border: 2px solid #369;
    margin-bottom: 1rem;
  }

  aside p{
    padding-left: 1rem;
      padding-right: 1rem;
  }
  </style>
</head>
<body>
  
<div class="wrapper">

  <aside>
    <h3>Heading and stuff</h3>
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
  </aside>

  <aside>
    <h3>Heading and stuff</h3>
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.</p>
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
  </aside>

</div>
  
</body>
</html>




<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>
    
    section {
  max-width: 800px;
  margin:auto;
  position:relative;
  padding-top: 1px;
  border-bottom: 2px solid lightblue;
}

section > .title {
  /* position: absolute; */
  background-color: lightblue;
  padding: 10px;
  font-size: 25px;
  text-transform: uppercase;
  font-family: Sans-serif;
  font-weight: normal;
}

@media only screen and (min-width: 600px) {
  
 .title {
    transform-origin: top left;
    left:0;
    top:0;
    transform: rotate(90deg) translateY(-100%);
  }

  #text-container{
    margin-left: 4rem;
  }
  
  section > .title {
    position: absolute;
  }
  
}

  </style>
</head>
<body>

  <h1 style="text-align:center">Instructions</h1>
<section>

  <h1 class="title">Introduction</h1>

  <div id="text-container">
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Magnam quasi, aliquam nisi explicabo, et doloremque libero illum neque dolore nesciunt laborum, quae, quas alias eos nulla reiciendis blanditiis quo eum!</p>
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Magnam quasi, aliquam nisi explicabo, et doloremque libero illum neque dolore nesciunt laborum, quae, quas alias eos nulla reiciendis blanditiis quo eum!</p>
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Magnam quasi, aliquam nisi explicabo, et doloremque libero illum neque dolore nesciunt laborum, quae, quas alias eos nulla reiciendis blanditiis quo eum!</p>
  </div>
  
</section>
  
<section>

  <h1 class="title">Body</h1>

  <div id="text-container">
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Magnam quasi, aliquam nisi explicabo, et doloremque libero illum neque dolore nesciunt laborum, quae, quas alias eos nulla reiciendis blanditiis quo eum!</p>
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Magnam quasi, aliquam nisi explicabo, et doloremque libero illum neque dolore nesciunt laborum, quae, quas alias eos nulla reiciendis blanditiis quo eum!</p>
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Magnam quasi, aliquam nisi explicabo, et doloremque libero illum neque dolore nesciunt laborum, quae, quas alias eos nulla reiciendis blanditiis quo eum!</p>
  </div>
  
</section>
  
<section>

  <h1 class="title">Conclusion</h1>

  <div id="text-container">
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Magnam quasi, aliquam nisi explicabo, et doloremque libero illum neque dolore nesciunt laborum, quae, quas alias eos nulla reiciendis blanditiis quo eum!</p>
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Magnam quasi, aliquam nisi explicabo, et doloremque libero illum neque dolore nesciunt laborum, quae, quas alias eos nulla reiciendis blanditiis quo eum!</p>
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Magnam quasi, aliquam nisi explicabo, et doloremque libero illum neque dolore nesciunt laborum, quae, quas alias eos nulla reiciendis blanditiis quo eum!</p>
  </div>
  
</section>
  
</body>
</html>



<!DOCTYPE html>
<html >
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>
  #page-wrap { 
  max-width: 600px; 
  margin: 80px auto;
}

aside {
  display: block;
  position: relative;
  margin: 40px 0;
  min-height: 140px;
}

aside h3 {
  font: bold 12px Sans-Serif;
  letter-spacing: 2px;
  text-transform: uppercase;
  background: #369;
  color: #fff;
  padding: 5px 10px;
  margin: 0 0 10px 0;
  line-height: 24px;
}

 aside {
  border-left: 34px solid #369;
  padding-left: 10px;
}
aside h3 {
  /* Abs positioning makes it not take up vert space */
  position: absolute;
  top: 0;
  left: 0;

  /* Border is the new background */
  background: none;

  /* Rotate from top left corner (not default) */
  transform-origin: 0 0;
  transform: rotate(90deg);
}

  </style>
</head>
<body>
  
<div id="page-wrap">
  <h1 style="text-align: center">Instructions</h1>
  <aside>
    <h3>Introduction</h3>
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore e
      t dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
  </aside>

  <aside>
    <h3>Body</h3>
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.</p>
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
  </aside>
  
  <aside>
    <h3>Conclusion</h3>
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.</p>
  </aside>

</div>
</body>
</html>

```
## CSS Arrows

- https://codepen.io/erindotio/pen/nRRgOK
- https://codepen.io/andgatjens/pen/PmLqaN
- https://codepen.io/jasondavis/pen/AWwedR
- https://codepen.io/manelroig/pen/rJMVRO
- https://codepen.io/bisaillonyannick/pen/pvZeGg
- https://codepen.io/jackw/pen/OJVQYe
- https://codepen.io/cbrst/pen/ebxwLJ
- https://codepen.io/jasesmith/pen/KWdGKX
- https://codepen.io/mattbraun/pen/EywBJR
- https://codepen.io/gaojunle/pen/WGPyGP
- https://codepen.io/polinovskyi/pen/embZmw
- https://codepen.io/yy/pen/qdwLMB
- https://codepen.io/priyankal/pen/zRvNyV
- https://codepen.io/shawnlooi/pen/eeXmrQ
- https://codepen.io/Krar/pen/qYLzXN
- https://codepen.io/Oyozu/pen/OVbNZK
- https://codepen.io/nxworld/pen/boRVKR
- https://codepen.io/jltk/pen/QEaxMx
- https://codepen.io/HektorW/pen/eJMMaR
- https://codepen.io/fskirschbaum/pen/ExoPGE
- https://codepen.io/alianmorales/pen/GyrgjO
- https://codepen.io/peet86/pen/pJePqo
- https://codepen.io/nirsegev/pen/JKexrG
- https://codepen.io/ChrisBup/pen/xLgobW
- https://codepen.io/jmuspratt/pen/zYddQQ
- https://codepen.io/jerrylow/pen/RWrWvw
- https://codepen.io/MaryG/pen/WbvRrz
- https://codepen.io/johannesjo/pen/AbvJJa
- https://codepen.io/pavelderschleifer/pen/jrXpgq
- https://codepen.io/brysenackx/pen/XjrrGR
- https://codepen.io/zomgbre/pen/DdEWby
- https://codepen.io/saeedalipoor/pen/NPyeog
- https://codepen.io/Hoebink/pen/YwpxMW
- https://codepen.io/jondaiello/pen/YWRbOx
- https://codepen.io/colinkeany/pen/wBOQQZ
- https://codepen.io/dodozhang21/pen/DvJrML
- https://codepen.io/maciekmp/pen/jOBPXV
- https://codepen.io/flik185/pen/WxwLdX
- https://codepen.io/HJ-b/pen/jbPqWO
- https://codepen.io/rightblog/pen/EagNMN
- https://codepen.io/z-/pen/BoyXKr
- https://codepen.io/thoughtleader/pen/npVXaj
- https://codepen.io/FluidOfInsanity/pen/PRzOEp
- https://codepen.io/ZoomAll/pen/zyMQmr
- https://codepen.io/varystrategic/pen/zGrMQK
- https://codepen.io/karimhossenbux/pen/wJWXGw
- https://codepen.io/cypark/pen/OMWGjy
- https://codepen.io/Sarah_C/pen/jWoEWb
- https://codepen.io/nicoencarnacion/pen/XpaRQV
- https://codepen.io/WithAnEs/pen/xxgpOV
- https://codepen.io/ewayma/pen/oNgvGM
- https://codepen.io/Podgro/pen/GoRyZV
- https://codepen.io/bronsrobin/pen/nrLBNy
- https://codepen.io/vuxen/pen/KxWQYv
- https://codepen.io/t_afif/pen/wvdvYPJ

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>
.arrow-up {
  width: 0; 
  height: 0; 
  border-left: 5px solid transparent;
  border-right: 5px solid transparent;
  border-bottom: 5px solid black;
}

.arrow-down {
  width: 0; 
  height: 0; 
  border-left: 10px solid transparent;
  border-right: 10px solid transparent;
  border-top: 10px solid #f00;
}

.arrow-right {
  width: 0; 
  height: 0; 
  border-top: 60px solid transparent;
  border-bottom: 60px solid transparent;
  border-left: 60px solid green;
}

.arrow-left {
  width: 0; 
  height: 0; 
  border-top: 10px solid transparent;
  border-bottom: 10px solid transparent; 
  border-right:10px solid blue; 
}
  </style>
</head>
<body>

<div class="arrow-up"></div>
<div class="arrow-down"></div>
<div class="arrow-left"></div>
<div class="arrow-right"></div>
  
  
</body>
</html>
```

## CSS pie chart

- https://www.smashingmagazine.com/2015/07/designing-simple-pie-charts-with-css/
- https://codepen.io/spczoe/pen/yNYdbm
- https://stackoverflow.com/questions/10028182/how-to-make-a-pie-chart-in-css
- https://sparkbox.com/foundry/how_to_code_an_SVG_pie_chart
- https://ffoodd.github.io/chaarts/bar-charts.html
- https://www.bypeople.com/subtle-gradient-pie-chart/
- https://ffoodd.github.io/chaarts/line-charts.html
- https://code-boxx.com/pie-chart-html-css/
- https://www.geeksforgeeks.org/how-to-create-a-pie-chart-using-html-css/
- https://css-tricks.com/simple-interactive-pie-chart-with-css-variables-and-houdini-magic/
- https://www.w3schools.com/css/tryit.asp?filename=trycss_table_fancy
- https://css-tricks.com/complete-guide-table-element/
- https://freefrontend.com/css-tables/
- https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Styling_tables
- https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Tables_tasks
- https://www.w3schools.com/css/css_table_style.asp
- https://www.digitalocean.com/community/tutorials/how-to-style-a-table-with-css
- https://www.youtube.com/watch?v=biI9OFH6Nmg


## CSS dropdown menus
- https://www.w3schools.com/css/tryit.asp?filename=trycss_dropdown_button
- https://www.w3schools.com/css/tryit.asp?filename=trycss_dropdown_right
- https://www.w3schools.com/css/tryit.asp?filename=trycss_dropdown_text
- https://www.w3schools.com/css/tryit.asp?filename=trycss_dropdown_navbar2
- https://www.w3schools.com/css/tryit.asp?filename=trycss_navbar_vertical_fixed
- https://www.w3schools.com/css/tryit.asp?filename=trycss_dropdown_image
- https://codepen.io/Mark_Bell00/pen/vYELmNM
- https://codepen.io/Patak/pen/QpLpOV
- https://codepen.io/mrnathan8/pen/PogOVm
- https://codepen.io/takaneichinose/pen/GRgGzBW
- https://codepen.io/jurbank/pen/DqByKy
- https://codepen.io/dmendozaec/pen/vwjRvw
- https://codepen.io/RockStarwind/pen/WmGwwp
- https://codepen.io/massiebn/pen/RwRavV
- https://developer.mozilla.org/en-US/docs/Web/HTML/Element/menu
- https://www.w3.org/Style/Examples/007/menus.en.html
- https://www.tutorialbrain.com/css_tutorial/css_navigation_bar/
- https://www.makeuseof.com/responsive-navigation-bar-using-html-and-css/
- https://codepen.io/oliviale/pen/YzPJKoP
- https://codepen.io/bramus/pen/ExaEqMJ
- http://www.jankoatwarpspeed.com/wp-content/uploads/examples/vimeo_navigation/
- https://sonspring.com/journal/hoverbox-image-gallery/

## CSS sprites
- https://www.w3schools.com/css/tryit.asp?filename=trycss_sprites_nav
- https://www.w3schools.com/css/tryit.asp?filename=trycss_sprites_hover_nav


## Menu
- https://codepen.io/kylelavery88/pen/rewXQZ
- https://codepen.io/grohit/pen/jObGzdG
- https://codepen.io/himalayasingh/pen/OKOLEe
- https://codepen.io/ludmila-tretyakova/pen/pozgNOq
- https://codepen.io/chris22smith/pen/qBbqwEe
- https://codepen.io/gabriellewee/pen/oWyObX
- https://codepen.io/ines/pen/LGKPqY
- https://codepen.io/ettrics/pen/ogRaRv/
- https://codepen.io/berky93/pen/XbGWKZ
- https://codepen.io/MrsColombo/pen/mEeQwy/
- https://codepen.io/smpnjn/pen/VwKXdmy
- https://codepen.io/Huskie/pen/DqmPvN
- https://codepen.io/tutsplus/pen/jYJBEe
- https://codepen.io/SitePoint/pen/LYQaLV
- https://codepen.io/shieldsma91/pen/zLpbLX
- https://stackoverflow.com/questions/37490760/how-to-make-hover-css-menu-fade-in-and-out
- https://codepen.io/iamsaief/pen/ExPoNjm
- https://codepen.io/james_zedd/pen/ZKVZWp
- http://nettuts.s3.amazonaws.com/819_megamenu/demo/index.html
- https://css-tricks.com/examples/SimplejQueryDropdowns/
- https://tympanus.net/Tutorials/OverlayEffectMenu/
- https://sperling.com/examples/menuh/
- https://code.tutsplus.com/tutorials/how-to-build-a-kick-butt-css3-mega-drop-down-menu--net-15129
- http://devinrolsen.com/wp-content/themes/dolsen/demos/css/infinite-sub-menu/
- http://devinrolsen.com/wp-content/themes/dolsen/demos/css/css-hover-fix/WORKS.html
- https://tympanus.net/codrops/2010/07/16/slide-down-box-menu/
- https://www.webdesignerwall.com/demo/css3-dropdown-menu/
- http://www.alohatechsupport.net/examples/image-menu-1.html
- https://www.projectseven.com/tutorials/navigation/auto_hide/workpage.htm
- http://www.script-tutorials.com/demos/17/index.html
- http://www.dynamicdrive.com/style/csslibrary/item/nested_side_bar_menu/
- https://codepen.io/abenjamin/pen/XbbdZJ/
- https://web.archive.org/web/20110713164919/http://www.red-team-design.com/wp-content/uploads/2011/03/css3-dropdown-menu-demo.html
- https://codepen.io/mohnaji94/pen/evbWGW
- https://codepen.io/mikerojas87/pen/xxvJPp
- https://codepen.io/willpower/pen/poKqPO
- https://web.archive.org/web/20110220033132/http://www.victorcisneiros.com/html/menu/
- https://codepen.io/madshaakansson/pen/VwjzXg
- https://web.archive.org/web/20111010100754/http://www.tutorialsphere.com/homemade/uploads/2009/02/css-overlapping-tabs-menu_tabon.html
- https://codepen.io/andornagy/pen/RNeydj
- https://web.archive.org/web/20110722135824/http://code-pal.com/examples/how-to-code-an-overlapped-menu/
- https://codepen.io/toddsynan/full/zYYMGJ
- https://web.archive.org/web/20080601004119/http://woork.blogspot.com/2008/05/- pastel-color-menu-with-dynamic-submenu.html
- https://codepen.io/mayursuthar/pen/gmGVJy
- http://www.dynamicdrive.com/style/csslibrary/item/animated_horizontal_tabs/
- https://web.archive.org/web/20100105075939/http://www.sohtanaka.com/web-design/examples/mega-dropdowns/

## Accordion
- https://codepen.io/ahmadbassamemran/pen/zXwZKo
- https://codepen.io/eriksenlezama/pen/EQarpO
- https://codepen.io/morimiko/pen/prMyrO
- https://codepen.io/neovea/pen/pNGadw
- https://codepen.io/jasonhowmans/pen/DBdjNM


## Fancy Link Underlines
- https://codepen.io/jonneal/pen/PzGYEE
- https://stackoverflow.com/questions/30352431/css-transition-not-working-with-underline
- https://codepen.io/srirachachacha/pen/pNyQoY
- https://codepen.io/jbprice/pen/PweOYJ
- https://codepen.io/rm/pen/AXpmja
- https://codepen.io/michellebarker/pen/VwPvPMp
- https://tobiasahlin.com/blog/css-trick-animating-link-underlines/
- https://www.w3resource.com/html-css-exercise/html-css-practical-exercises/html-css-practical-exercise-15.php
- https://codepen.io/michellebarker/pen/BapoQNj
- https://codepen.io/srirachachacha/pen/pNyQoY
- https://codepen.io/NickNoordijk/pen/QbEZQG
- https://codepen.io/Wking/pen/BdmpVx
- https://codepen.io/Kseso/pen/ApYVoW
- https://codepen.io/devilishalchemist/pen/ZYLZay
- https://codepen.io/michellebarker/pen/MWJajOb
- https://www.30secondsofcode.org/css/s/hover-underline-animation


## Common Image Gallery Problems

- Images as a grid
- Images of inconsistent dimensions - crop or have space around?


## Fancy Forms

- https://codepen.io/marcobiedermann/pen/XmOdNP/
- https://codepen.io/adam2326/pen/VYMOdx/
- https://codepen.io/petermllrr/pen/xVoLBo/
- https://codepen.io/alvaromontoro/pen/JjoWVmx
- https://codepen.io/Timurtek/pen/mdYOGv
- https://codepen.io/kathykato/pen/dzdgPJ
- https://codepen.io/JeromeRenders/pen/EPNxPv/
- https://codepen.io/bbodine1/pen/DBpqXM
- https://codepen.io/andytran/pen/GpyKLM/
- https://codepen.io/RRoberts/pen/dOjRqa/
- https://codepen.io/uzcho_/pen/bPZMez
- https://codepen.io/alphardex/pen/zYYZorR
- https://codepen.io/sashatran/pen/GEajjP
- https://codepen.io/rickyeckhardt/pen/poJwRRb
- https://codepen.io/dickyal6/pen/ZEWdgvV
- https://codepen.io/cobra_winfrey/pen/MjbzMr
- https://codepen.io/tomma5o/pen/NrbKXy/
- https://codepen.io/Bilal1909/pen/KKzjgzR
- https://codepen.io/havardob/pen/eYJPwdb
- https://codepen.io/tt0113243/pen/RRvEwe
- https://codepen.io/andytran/pen/RPBdgM/
- https://codepen.io/rickzanutta/pen/NNzGVd/
- https://codepen.io/LewisN/pen/ojJeVO/
- https://codepen.io/Momciloo/pen/meZMBm/
- https://codepen.io/gil411e8085ef/pen/yaZNqe
- https://codepen.io/chrisdothtml/pen/EaBOLq/
- https://codepen.io/balapa/pen/XbXVRg/
- https://codepen.io/jadepreis/pen/aZmPBY/
- https://codepen.io/tylernj42/pen/BoxzaQ/
- https://codepen.io/soufiane-khalfaoui-hassani/pen/LYpPWda
- https://codepen.io/arefeh_htmi/pen/mdPYZKJ
- https://codepen.io/atakan/pen/nPOZZR
- https://codepen.io/rickyeckhardt/pen/oNXeoZp
- https://codepen.io/Tbgse/pen/JXrJGX/
- https://codepen.io/mycnlz/pen/aNNExj/


## Fancy icons
- https://codepen.io/hannahgooding/pen/MWjGwEw
- https://stackoverflow.com/questions/18020510/how-to-make-transition-effect-on-css-sprite-hover
- https://blog.logrocket.com/making-css-animations-using-a-sprite-sheet/
- https://codepen.io/html5andblog/pen/qExVwK

## SVG
- https://jenkov.com/tutorials/svg/svg-and-css.html
- https://www.w3schools.com/graphics/svg_intro.asp
- https://stackoverflow.com/questions/18434094/how-to-style-svg-with-external-css
- https://chenhuijing.com/blog/the-many-methods-for-using-svg-icons/
- https://www.smashingmagazine.com/2014/11/styling-and-animating-svgs-with-css/
- https://www.w3.org/TR/SVG/styling.html
- https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Getting_started/Challenge_solutions#svg_and_css
- https://css-tricks.com/svg-properties-and-css/
- https://www.creativebloq.com/how-to/add-animation-to-svg-with-css
- https://tympanus.net/codrops/2014/08/19/making-svgs-responsive-with-css/
- Fancy icons in header/footer that change colour on hover/focus
- Fancy icons in header/footer that move on hover/focus


## :nth-of-type() Selector

```
<!DOCTYPE html>
<html>
<head>
<style> 
/* Selects the second element of div siblings */
div:nth-of-type(2) {
  background: red;
}

/* Selects the second li element in a list */
li:nth-of-type(2) {
  background: lightgreen;
}

/* Selects every third element among any group of siblings */
:nth-of-type(3) {
  background: yellow;
}
</style>
</head>
<body>

<div>
<p>This is some text.</p>
</div>

<div>
<p>This is some text.</p>
</div>

<div>
<p>This is some text.</p>
</div>

<ul>
  <li>First list item</li>
  <li>Second list item</li>
  <li>Third list item</li>
  <li>Fourth list item</li>
  <li>Fifth list item</li>
</ul>

</body>
</html>
```

```
<!DOCTYPE html>
<html>
<head>
<style> 
p:nth-of-type(odd) {
  background: red;
}

p:nth-of-type(even) {
  background: blue;
}
</style>
</head>
<body>

<p>The first paragraph.</p>
<p>The second paragraph.</p>
<p>The third paragraph.</p>

</body>
</html>

```


```
<!DOCTYPE html>
<html>
<head>
<style> 
p:nth-of-type(3n+0) {
  background: red;
}
</style>
</head>
<body>

<p>The first paragraph.</p>
<p>The second paragraph.</p>
<p>The third paragraph.</p>
<p>The fourth paragraph.</p>
<p>The fifth paragraph.</p>
<p>The sixth paragraph.</p>
<p>The seventh paragraph.</p>
<p>The eight paragraph.</p>
<p>The ninth paragraph.</p>

</body>
</html>

```

```
<!DOCTYPE html>
<html>
<head>
<style> 
p:nth-of-type(3n-1) {
  background: red;
}
</style>
</head>
<body>

<p>The first paragraph.</p>
<p>The second paragraph.</p>
<p>The third paragraph.</p>
<p>The fourth paragraph.</p>
<p>The fifth paragraph.</p>
<p>The sixth paragraph.</p>
<p>The seventh paragraph.</p>
<p>The eight paragraph.</p>
<p>The ninth paragraph.</p>

</body>
</html>

```

## :first-child, :last-child
- https://www.digitalocean.com/community/tutorials/css-css-nth-child-vs-nth-of-type
- https://stackoverflow.com/questions/9313769/nth-of-type-vs-nth-child
- https://css-tricks.com/almanac/selectors/n/nth-of-type
- https://www.w3schools.com/cssref/sel_nth-child.asp
- https://css-tricks.com/the-difference-between-nth-child-and-nth-of-type
- https://css-tricks.com/almanac/selectors/n/nth-child
- https://www.w3schools.com/cssref/sel_firstchild.asp
- https://www.w3schools.com/cssref/tryit.asp?filename=trycss_sel_firstchild_more4
- https://www.geeksforgeeks.org/difference-between-first-child-and-first-of-type-selector-in-css/
- https://www.codecademy.com/forum_questions/521eac44abf82152b40012ef

## ::before, ::after
- https://www.w3schools.com/cssref/pr_gen_content.asp
- https://www.quirksmode.org/css/content.html
- https://developer.mozilla.org/en-US/docs/Web/CSS/content
- https://www.educative.io/answers/what-is-the-css-content-property
- https://www.geeksforgeeks.org/css-content-property/
- https://developer.mozilla.org/en-US/docs/Learn/CSS/Howto/Generated_content
- https://stackoverflow.com/questions/6803250/content-vs-content-none
- https://www.w3.org/TR/css-content-3/
- https://www.matuzo.at/blog/heres-what-i-didnt-know-about-content/
- https://discourse.wicg.io/t/text-content-css-value-akin-to-attr/629/3
- https://www.w3docs.com/snippets/css/how-to-add-html-entities-using-css-content.html
- https://www.angularjswiki.com/fontawesome/csscontentcode/
- https://www.geeksforgeeks.org/7-css-hacks-every-developer-should-know/
- https://www.maxability.co.in/2022/02/27/css-content-property/
- https://www.freecodecamp.org/news/css-before-and-after-how-to-use-the-content-property/
- https://www.w3schools.com/icons/google_icons_content.asp
- https://astronautweb.co/snippet/font-awesome/
- https://www.freecodecamp.org/news/10-css-hacks-every-web-developer-should-know/
- https://stackoverflow.com/questions/7896402/how-can-i-replace-text-with-css
- https://css-tricks.com/almanac/selectors/a/after-and-before/

## :root
- https://tympanus.net/codrops/css_reference/root/
- https://www.digitalocean.com/community/tutorials/css-root-pseudo-class
- https://css-tricks.com/almanac/selectors/r/root/

## I-frames

What you must keep in mind when thinking about an iframe is that it lets you embed an independent HTML document with its browsing context.

Thus, it will be isolated from the JavaScript and CSS of the parent. That is one of the valid purposes to use an iframe: to provide a measure of separation between your application and the iframe content.

Nonetheless, as you will see in this guide, the separation is not so perfect.

The iframe can still behave in annoying or malicious ways: triggering a popup or auto-playing videos for instance.

The other situation when iframes saved my life was when I had to build a WYSIWYG editor for a customer. But the thing with these editors is that you have to find a way to keep the focus and the selection when the user is clicking on all the buttons across the interface.

Because an iframe offers an isolated environment, this means that the focus or the selection is never lost when you are clicking outside of it.

By using communication events between the iframe and the parent (more on how to do so later in this article), I managed to design a powerful editor in a snap.
