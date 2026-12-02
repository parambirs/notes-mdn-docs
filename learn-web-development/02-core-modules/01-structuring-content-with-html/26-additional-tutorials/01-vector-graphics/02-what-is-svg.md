What is SVG?
============

SVG is an XML-based language for describing vector images. It's basically markup,
like HTML, except that you've got many different elements for defining the
shapes you want to appear in your image, and the effects you want to apply to
those shapes. SVG is for marking up graphics, not content.

SVG defines elements for creating basic shapes, like `<circle>` and `<rect>`, as
well as elements for creating more complex shapes, like `<path>` and `<polygon>`.
More advanced SVG features include `<feColorMatrix>` (transform colors using a
transformation matrix), `<animate>` (animate parts of your vector graphic), and
`<mask>` (apply a mask over the top of your image).

As a basic example, the following code creates a circle and a rectangle:
```html
<svg
  version="1.1"
  baseProfile="full"
  width="300"
  height="200"
  xmlns="http://www.w3.org/2000/svg">
  <rect width="100%" height="100%" fill="black" />
  <circle cx="150" cy="100" r="90" fill="blue" />
</svg>
```

You can hand-code simple SVG in a text editor, but for a complex image this
quickly starts to get very difficult. For creating SVG images, most people use
a vector graphics editor like Inkscape or Illustrator.

SVG has some additional advantages:
  - Text in vector images remains accessible (which also benefits your SEO).
  - SVGs lend themselves well to styling/scripting, because each component of
    the image is an element that can be styled via CSS or scripted via 
    JavaScript.

SVG does have some disadvantages compared to raster graphics:
  - SVG can get complicated very quickly, meaning that file sizes can grow;
    complex SVGs can also take significant processing time in the browser.
  - SVG can be harder to create than raster images, depending on what kind of
    image you are trying to create.

Raster graphics are arguably better for complex precision images such as photos.

SVG graphics exported from editors such as Inkscape have great room for size
optimization. Before deploying them on the web, you probably want to run them
through an SVG optimizer such as SVGO.
