CSS: Styling the content
========================

CSS (Cascading Style Sheets) is the code that styles web content. Like HTML,
CSS is not a programming language. It's not a markup language either. __CSS is a
style sheet language__. CSS is used to style HTML elements: you select the 
elements you want to style and set values for their style properties, which 
define how they will look.

The following snippet selects the `<p>` element and gives it a different font
and a red text color. It then selects all the `<li>` elements and gives each
one a greeny-yellow background-color, a 1-pixel solid black border, and a 5-pixel
bottom margin:

```css
p {
  font-family: sans-serif;
  color: red;
}

li {
  background-color: greenyellow;
  border: 1px solid black;
  margin-bottom: 5px;
}
```

CSS has many other functions, from specifying background images and gradients,
to controlling typography and scrolling behavior, to adding animations and
building entire web page layouts.

Applying CSS to your HTML
-------------------------

When using CSS, the first thing to get right is to make sure that your CSS is
successfully applied to your HTML. It's useful to start with something like the
following:
```css
p {
  color: red;
}
```

Save the file in the `styles` folder and use it in your HTML file:
```html
<link href="styles/style.css" rel="stylesheet">
```

CSS syntax basics
-----------------

In the previous CSS example, `p` is called a __selector__ — it selects the
element(s) to style. In particular, `p` selects all the paragraphs in the HTML.
The line inside the curly braces (`{ }`) is called a __declaration__ — it sets
a value for a specific property. In this case, the __property__ is `color`, 
which controls the text color of the paragraphs, and the __property value__ set
is `red`.

The whole structure is called a __ruleset__. (The term _ruleset_ is often 
referred to as just _rule_.)

Let's look at another ruleset, this time with multiple declarations:
```css
p {
  color: red;
  width: 500px;
  border: 1px solid black;
}
```

Within a ruleset, you must use a semicolon (`;`) to separate one declaration
from the next. Within each declaration, you must use a color (`:`) to separate
the property and its value.

You can also include multiple selectors in one rule, separated by commas, to
select multiple elements. For example:
```css
p,
.my-class,
#my-id {
  color: red;
}
```

Improving the text
------------------

To use a font, find the output from Google Fonts and add the `<link>` elements
inside your `index-css.html`'s `<head>`, just before the closing `</head>` tag.
This code links your page to a stylesheet hosted by the Google Fonts service,
which loads your chosen font.

Add the following lines to `style.css`:
```css
html {
  /* px means "pixels". The base font size is now 10 pixels high */
  font-size: 10px;
  /* Replace PLACEHOLDER with the font-family property value you got from Google Fonts */
  font-family: PLACEHOLDER;
}
```

Note: Anything in CSS between `/*` and `*/` is a __CSS comment__, which is 
ignored by the browser. CSS comments are a way for you to include helpful notes
about your code or logic, without affecting how your webpage is rendered.

The `font-family` property sets the font(s) you want to apply to your HTML. This
rule defines a global base font and font size for the whole page. All elements
inside the `<html>` element will inherit the same `font-size` and `font-family`.

Now let's set some font and text styles on our `<h1>`, `<li>`, and `<p>` elements.
We'll also center the heading using `text-align` and increase the `line-height`
and `letter-spacing` of the paragraphs and list items to make the body content
more readable.

```css
h1 {
  font-size: 60px;
  text-align: center;
}

p,
li {
  font-size: 16px;
  line-height: 2;
  letter-spacing: 1px;
}
```

CSS is all about boxes
----------------------

Most HTML elements on a page can be thought of as boxes that sit on top of (or
alongside) other boxes. You can set values on these boxes for size, color,
positioning, etc. This is referred to as the box model.

![Box Model]("box-model.png")

Each box that takes up space on your page has properties like:
- `padding`: The space around the content. 
- `border`: The solid line just outside the padding.
- `margin`: The space outside the border.

In this section, we also use the following properties:
- `width`: The width of an element.
- `background-color`: The color behind an element's content and padding.
- `color`: The color of an element's content (usually text).
- `text-shadow`: A drop shadow on the text inside an element.
- `display`: The display mode of an element (which basically refers to how it
  appears or is laid out on the web page).

Changing the page color
-----------------------

```css
html {
  background-color: #005392;
}
```

This rule sets a background color for the entire page.

Styling the body
----------------

```css
body {
  width: 600px;
  margin: 0 auto;
  background-color: #FF9500;
  padding: 0 20px 20px 20px;
  border: 5px solid black;
}
```

- `width: 600px;`: This forces the body to always be 600 pixels wide.
- `margin: 0 auto;`: When you set two values on a property like `margin` or
  `padding`, the first value affects the element's top _and_ bottom side (setting
  it to `0` in this case); the second value affects the left _and_ right side.
  `auto` is a special value that divides the available horizontal space evenly
  between left and right.
- `background-color: #FF9500;`: This sets the element's background color. Our
  project uses a reddish orange for the `<body>` background color to contrast it
  with the dark blue used for the `<html>` element.
- `padding: 0 20px 20px 20px;`: This sets four values for padding. The goal is to
  put some space around the content. In this example, there is no padding on the
  top of the body, and 20 pixels on the right, bottom, and left. The values set
  top, right, bottom, and left padding, in that order.
- `border: 5px solid black;`: This sets values for the width, style, and color
  of the border. In this case, it's a 5-pixel-wide solid black border around all
  sides of the body.

__An aside on shorthand properties__

CSS property values that set multiple properties in one go are called __shorthand
properties__. For example, `padding: 0 20px 20px 20px` is equivalent to the
following four properties:

```css
padding-top: 0;
padding-right: 20px;
padding-bottom: 20px;
padding-left: 20px;
```

Positioning and styling the main page title
-------------------------------------------

```css
h1 {
  margin: 0;
  padding: 20px 0;
  color: #00539F;
  text-shadow: 3px 3px 1px black;
}
```

Browsers apply default styling to the `<h1>` element, which adds a gap at the top
of the element. The intent is to provide basic readability for unstyled pages. 
To eliminate the gap, we overwrite the browser's default styling with the setting
`margin: 0;`.

`text-shadow` applies a shadow to the text content of the element:
- The first pixel value sets the __horizontal offset__ of the shadow from the
  text: how far it moves across.
- The second pixel value sets the __vertical offset__ of the shadow from the
  text: how far it moves down.
- The third pixel value sets the __blur radius__ of the shadow. A larger value
  produces a more fuzzy-looking shadow.
- The fourth value sets the base color of the shadow.

Centering the image
-------------------

```css
img {
  display: block;
  margin: 0 auto;
  max-width: 100%;
}
```

We can use the same `margin: 0 auto` trick as we did for the body, but there are
differences that require an additional setting to make the CSS work.

The `<body>` element is a __block__ element, meaning it takes up space on the
page and can accept margin, padding, and other box properties. `<img>` (image)
elements, on the other hand, are __inline__ element: by default, they don't
accept margin values in the same way block elements do. For the auto-margin
trick to work on this image, we must give it block-level behaviour by using
`display: block;`.

We set the `max-width` property to 100% to ensure that if the image is larger
than the `width` set on the body (600 pixels), it will be constrained to `600px`
and won't stretch wider.

