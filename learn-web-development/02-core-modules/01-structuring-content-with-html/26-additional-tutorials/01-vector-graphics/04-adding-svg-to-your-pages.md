Adding SVG to your pages
========================

The quick way: `img` element
----------------------------

You will need a `height` or a `width` attribute (or both if your SVG has no
inherent aspect ratio).

```html
<img
  src="equilateral.svg"
  alt="triangle with all three sides equal"
  height="87"
  width="100" />
```

Pros:
  - Quick, familiar image syntax with built-in text equivalent available in the
    `alt` attribute.
  - You can make the image into a hyperlink easily by nesting the `<img>` inside
    an `<a>` element.
  - The SVG file can be cached by the browser, resulting in faster loading times
    for any page that uses the image loaded in the future.

Cons:
  - You cannot manipulate the image with JavaScript.
  - If you want to control the SVG content with CSS, you must include inline CSS
    styles in your SVG code. (External stylesheets invoked from the SVG file 
    take no effect.)
  - You cannot restyle the image with CSS pseudoclasses (like `:focus`).

Troubleshooting and cross-browser support
-----------------------------------------

For browsers that don't support SVG (IE 8 and below, Android 2.3 and below), you
could reference a PNG or JPG from your `src` attribute and use a `srcset` 
attribute (which only recent browsers recognize) to reference the SVG. This being
the case, only supporting browsers will load the SVG — older browsers will load
the PNG instead:

```html
<img
  src="equilateral.png"
  alt="triangle with equal sides"
  srcset="equilateral.svg" />
```

You can also use SVGs as CSS background images. In the below code, older 
browsers will stick with the PNG that they understand, while newer browsers will
load the SVG:

```h
background: url("fallback.png") no-repeat center;
background-image: url("image.svg");
background-size: contain;
```

Like the `<img>` method described above, inserting SVGs using CSS background
images means that the SVG can't be manipulated with JavaScript, and is also
subject to the same CSS limitations.

How to include SVG code inside your HTML
----------------------------------------

You can also open up the SVG file in a text editor, copy the SVG code, and paste
it into your HTML document — this is sometimes called putting your __SVG 
inline__, or __inlining SVG__. 

```html
<svg width="300" height="200">
  <rect width="100%" height="100%" fill="green" />
</svg>
```

Pros:
  - Putting your SVG inline saves an HTTP request, and therefore can reduce your
    loading time a bit.
  - You can assign `class`es and `id`s to SVG elements and style them with CSS,
    either within the SVG or wherever you put the CSS style rules for your HTML
    document. In fact, you can use any SVG presentation attribute as a CSS
    property.
  - Inlining SVG is the only approach that lets you use CSS interactions (like
    `:focus`) and CSS animations on your SVG image (even in your regular 
    stylesheet).
  - You can make SVG markup into a hyperlink by wrapping it in an `<a>` element.

Cons:
  - This method is only suitable if you're using the SVG in only one place.
    Duplication makes for resource-intensive maintenance.
  - Extra SVG code increases the size of your HTML file.
  - The browser cannot cache inline SVG as it would cache regular image assets.
  - You may include fallback in a `<foreignObject>` element, but browsers that
    support SVG still download any fallback images. You need to weigh whether
    the extra overhead is really worthwhile, just to support obsolescent 
    browsers.

How to embed an SVG with an `iframe`
------------------------------------

You can open SVG images in your browser just like webpages. So embedding an SVG
document with an `<iframe>` is done like:

```html
<iframe src="triangle.svg" width="500" height="500" sandbox></iframe>
```

This is definitely not the best method to choose.

Cons:
  - `<iframe>` elements can include fallback content between opening and closing
    tags, but this is only displayed in browsers that don't support `<iframe>`s,
    not when the image fails to load.
  - Moreover, unless the SVG and your current webpage have the same origin, you
    cannot use JavaScript on your main webpage to manipulate the SVG.
