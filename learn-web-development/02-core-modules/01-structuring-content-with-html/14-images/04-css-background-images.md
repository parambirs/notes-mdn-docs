CSS background images
=====================

You can also use CSS to embed images into webpages. The CSS `background-image`
property, and the other `background-*` properties, are used to control 
background image placement. For example, to place a background image on every
paragraph on a page:

```css
p {
  background-image: url("images/dinosaur.jpg");
}
```

So why bother with HTML images? CSS background images are for decoration only.
If you just want to add something pretty to your page to enhance the visuals,
this is fine. However, such images have no semantic meaning at all. They can't
have any text equivalents, are invisible to screen readers, and so on. 

Summing up: if an image has meaning, in terms of your content, you should use an
HTML image. If an image is purely decoration, you should use CSS background
images.
