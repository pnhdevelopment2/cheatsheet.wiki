## Responsive Typography

### General guidelines

- Use relative units (eg., vw) — not absolute — for fonts
- It is best to use a combination of the techniques below

It might seem tempting to use pixels for font-size, but it’s not recommended for accessibility reasons. This is because even though zooming in will make pixel sizes greater, changing the base font size in the browser settings will have no effect. So pixels are not a fully accessible solution for fonts.

For fonts, setting font-size: 100% will make your text 100% of the base font size set in the browser. Most browsers default to a 16px base font size, so 100% of that would be 16px, and 50% would be 8px. It’s generally considered best practice for accessibility to set your base font-size to 100% on the <html> element, and use relative units to handle all other font-size rules in your CSS.

use rem instead of em -- You can avoid this nesting problem by using the rem (root em) unit. 

Absolute Lengths
eg., px.
* Pixels (px) are relative to the viewing device. For low-dpi devices, 1px is one device pixel (dot) of the display. For printers and high resolution screens 1px implies multiple device pixels.

em  Relative to the font-size of the element (2em means 2 times the size of the current font)
rem   Relative to font-size of the root elementqueries
vmin  Relative to 1% of viewport's* smaller dimension
vmax  Relative to 1% of viewport's* larger dimension
%   Relative to the parent element


You might have already identified a problem with the usage of viewport units for fonts. Having some paragraph text that is nice and readable at 15px on mobile phones will quickly become way too large at almost 60px for desktop widths.

 You might be missing — <meta name="viewport" content="width=device-width,initial-scale=1"> — if not, you should focus less on specific sets of breakpoints ("1280 to 1024") and more on where if anywhere your layout breaks ("this layout breaks at FOO specific width"). 



One problem that comes with using media queries for your CSS styles is that it’s not completely future-proof. While the majority of current phones are at most 414px wide and tablets are at most 800px wide, we can safely assume that those device widths will increase as technology advances. So our breakpoints will probably need to be updated at some point. (This isn’t so much of a practical issue as it is one of principles.)

Pixels (px) are typically the most popular absolute unit for screens. Centimeters, millimeters, and inches are more common for print and you may not have even known they were options!


### Use clamp()
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>
  section{
    max-width:750px;
    margin:auto;
  }
  h1 {
    font-size: clamp(1.5rem, 2.5vw, 2.5rem);
    /* clamp(value-minimum[absolute], value-preferred[relative], value-maximum[absolute]) */
  }
  </style>
</head>
<body>
  
<section>
  <h1>Hello world</h1>
  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Exercitationem animi, ea sequi nesciunt aliquid dicta quaerat, ducimus maxime dolorem harum quasi? Illum, a ipsum corporis hic, sunt necessitatibus harum dolores.</p>
  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Exercitationem animi, ea sequi nesciunt aliquid dicta quaerat, ducimus maxime dolorem harum quasi? Illum, a ipsum corporis hic, sunt necessitatibus harum dolores.</p>
</section>
</body>
</html>
```

## Use relative units (eg., vw, %)

```
<!DOCTYPE html>
<html>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<body>

<h1 style="font-size:10vw;">Responsive Text</h1>

<p style="font-size:5vw;">Resize the browser window to see how the text size scales.</p>

<p style="font-size:5vw;">Use the "vw" unit when sizing the text. 10vw will set the size to 10% of the viewport width.</p>

<p>Viewport is the browser window size. 1vw = 1% of viewport width. If the viewport is 50cm wide, 1vw is 0.5cm.</p>

</body>
</html>
```

### Use media queries to target specific screen sizes

```
/* If the screen size is 601px wide or more, set the font-size of <div> to 80px */
@media screen and (min-width: 601px) {
  div.example {
    font-size: 80px;
  }
}

/* If the screen size is 600px wide or less, set the font-size of <div> to 30px */
@media screen and (max-width: 600px) {
  div.example {
    font-size: 30px;
  }
}
```

### Use calc()
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>
  h1 {
    font-size: calc(1rem + 3.6vw);
  }
  </style>
</head>
<body>
<h1>Hello world</h1>
  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Eligendi, voluptatibus? Incidunt quae, quibusdam minima distinctio vitae libero architecto quisquam dolorem laboriosam dolore sint cupiditate nam odio autem, possimus exercitationem commodi.</p>
</body>
</html>
```

## Responsive images

Reasons to implement responsive images:
- Faster page speeds
- Better quality images on devices of different widths and pixel densities
- Loading different images on different devices (not same image at different resolution)

### General guidelines
  
  CSS pixel are logical pixels.
    Device pixels are real physical pixels.
     A CSS centimeter isn’t equal to a physical centimeter. A CSS inch isn’t equal to a physical inch. The same holds true for pica (pc) and millimeter (mm) units.

Include ```<meta name="viewport" content="width=device-width,initial-scale=1">```


Device pixel (a.k.a. "physical pixel")
    The smallest dot of color that can be displayed on a device.
Logical pixel
    Information that specifies the color at a particular location on a grid. This type of pixel has no inherent physical size.
CSS pixel
    The CSS spec defines a pixel as a unit of physical measurement. 1 pixel = 1/96th of an inch.


    As I mentioned, the DPI of screens got denser over the years, and we saw screens of 120 to 160 DPI. And because 1 CSS inch always equals 96 CSS pixels, it means now that a CSS inch isn’t equal to a real physical inch.



High-density screens have more pixels per inch than low-density ones. As a result, UI elements of the same pixel dimensions appear larger on low-density screens, and smaller on high-density screens.
Density independence refers to the uniform display of UI elements on screens with different densities.


Optimising images for High DPI displays 


Before the Retina display, you could refer to a device’s screen resolution to determine how wide your page or other content to be displayed should be. But with the advent of Retina display, the pixel now has two interpretations; hardware pixels and software pixels (CSS pixels).


### Using the width descriptor to display different images on different width screens
```
<img srcset="
        cheetah-400w.jpg 400w,
        cheetah-500w.jpg 500w,
        cheetah-600w.jpg 600w,
        cheetah-800w.jpg 800w,
        cheetah-1000w.jpg 1000w,
        cheetah-1200w.jpg 1200w,
        cheetah-1500w.jpg 1500w,
        cheetah-1800w.jpg 1800w,
    "
     src="cheetah.jpg"
     sizes="
        (max-width: 768px) 100vw,
        400px
     "
     alt="Cheetah"
/>
```

### Targetting devices of different pixel densities using the DPI (x) descriptor:
```
<!-- The image will have the same screen size on all devices, and a browser will pick the one that matches the user’s screen DPI. -->
<img srcset="
        cheetah.jpg,
        cheetah-2x.jpg 2x,
        cheetah-3x.jpg 3x,
    "
     src="cheetah.jpg"
     alt="Cheetah"/>
```
### Targetting devices of different pixel densities using media queries:

```
#element { background-image: url('lores.png'); }

@media only screen and (min-device-pixel-ratio: 2) {
    #element { background-image: url('hires.png'); }
}

@media only screen and (min-device-pixel-ratio: 3) {
    #element { background-image: url('superhires.png'); }
}
```



device pixel ratio = (physical resolution) / (logical resolution)

## Italic vs oblique in CSS typography
In the purest (type designer) sense, an oblique is a roman font that has been skewed a certain number of degrees (8-12 degrees, usually). An italic is created by the type designer with specific characters (notably lowercase a) drawn differently to create a more calligraphic, as well as slanted version.

```
font-style: italic
font-style: oblique
```


## Devices with different pixel densities

### Retina display
Retina display is a marketing term developed by Apple to refer to devices and monitors that have a resolution and pixel density so high that a person is unable to discern the individual pixels at a normal viewing distance.

max-device-pixel-ratio
min-device-pixel-ratio

```
@media  only screen and (min-device-pixel-ratio: 2), 
    only screen and (min-resolution: 192dpi) {
  /* Style Rules */
}
```

https://material.io/design/layout/pixel-density.html#pixel-density-on-ios
https://juiceboxinteractive.com/blog/a-pixel-is-not-a-pixel-designing-for-a-new-generation-of-mobile-devices/
https://www.webmobilefirst.com/en/devices/google-pixel/

https://web.dev/codelab-density-descriptors/

https://mockstacks.com/CSS_Media_Queries_for_Retina_and_Non_Retina_Screens
https://elad.medium.com/understanding-the-difference-between-css-resolution-and-device-resolution-28acae23da0b
https://webplatform.github.io/docs/tutorials/understanding-css-units/
https://gidmaster.medium.com/hardware-pixel-and-css-pixel-617c8934d828
https://pixboost.com/blog/optimising-images-for-high-dpi-displays/
https://imagekit.io/responsive-images/

CSS object-fit
- https://www.w3schools.com/css/css3_object-fit.asp


## Initial, Inherit and Unset CSS Keywords

### CSS Initial
Get the initial (ie., non-overriden) value of a property

Every property of CSS has an initial value. This initial value has no connection to the type of HTML element it’s applied to. The keyword value of inherit tells the browser to search for the closest parent element’s value and let the current element inherit that value. If the closest parent has an inherit value too, the browser will continue going up the DOM until it finds some value. If there isn’t any value, the browser will use its user-agent style, and if there isn’t any user-agent style, it will use the initial base style. Every property in CSS has a default value, which has nothing to do with the user agent's default value. User-agent styles are the basic styles that the browser applies to HTML elements in the browser. We tend to think that they come automatically with the HTML, but they don't. The initial keyword tells the browser to use the CSS default value of the given property.

```
<!DOCTYPE html>
<html>
<head>
<style>
div {
  color: red;
  border: 1px solid blue; 
}

h1 {
  color: initial; 
}
</style>
</head>
<body>

<div>
  <h1>Initial</h1>
  <p>The header above and this paragraph is inside a DIV element, The DIV element has the color property set to "red". The header element has its color property set to "initial", which in this case is "black".</p>
</div>

<p><b>Note:</b> The "initial" keyword is not supported in Internet Explorer 11 and earlier versions, or in Opera 15 and earlier versions.</p>

</body>
</html>
```
### CSS Inherit
- The inherit keyword specifies that a property should inherit its value from its parent element.
- Reason for use: so that you don't have to manually set value (used in non-straightforward cases)

### CSS Unset
The unset CSS keyword resets a property to its inherited value if the property naturally inherits from its parent, and to its initial value if not. In other words, it behaves like the inherit keyword in the first case, when the property is an inherited property, and like the initial keyword in the second case, when the property is a non-inherited property.

### CSS Revert
Reset the property’s styles to its original user agent style and not to the property’s base style
The revert keyword is very similar to unset, the only difference being that it prefers the user-agent’s styles to the CSS property’s basic style


## fit-content(), max-content(), min-content()

## fit-content()

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>
  .container {
  border: 2px solid #ccc;
  padding: 10px;
  width: 20em;
}

.item {
  width: -moz-fit-content;
  width: fit-content;
  background-color: #8ca0ff;
  padding: 5px;
  margin-bottom: 1em;
}

  </style>
</head>
<body>
  
<div class="container">
  <div class="item">Item</div>
  <div class="item">Item with more text in it.</div>
  <div class="item">
    Item with more text in it, hopefully we have added enough text so the text
    will start to wrap.
  </div>
</div>

  
</body>
</html>
```

### max-content()
To be continued

### min-content()
To be continued







