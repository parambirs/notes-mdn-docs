What are vector graphics?
=========================

Vector graphics are very useful in many circumstances — they have small file
sizes and are highly scalable, so they don't pixelate when zoomed in or blown
up to a large size. 

On the web, you'll work with two types of images — raster images, and vector
images:
  - __Raster images__ are defined using a grid of pixels — a raster image file
    contains information showing exactly where each pixel is to be placed, and
    exactly what color it should be. Popular web raster formats include Bitmap
    (`.bmp`), PNG (`.png`), JPEG (`.jpg`), and GIF (`.gif`).
  - __Vector images__ are defined using algorithms — a vector image file
    contains shape and path definitions that the computer can use to work out
    what the image should look like when rendered on the screen. The SVG format
    allows us to create powerful vector graphics for use on the Web.

```html
<img src="star.png" alt="A raster star" />
<img src="star.svg" role="img" alt="A vector star" />
```

The difference becomes apparent when you zoom in on the page or increase the
size of the images.

The PNG image becomes pixelated because it contains information on where each
pixel should be (and what color). When it is zoomed, each pixel is increased to
fill multiple pixels on screen, so the image starts to look blocky. The SVG 
image however continues to look nice and crisp, because no matter what size it
is, the algorithms are used to work out the shapes in the image, with the values
being scaled as it gets bigger.

Moreover, vector image files are much lighter than their raster equivalents,
because they only need to hold a handful of algorithms, rather than information
on every pixel in the image individually.
