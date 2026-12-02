Annotating images with figures and figure captions
==================================================

There are a number of ways that you could add a caption to go with your image.
For example:

```html
<div class="figure">
  <img
    src="images/dinosaur.jpg"
    alt="The head and torso of a dinosaur skeleton;
            it has a large head with long sharp teeth"
    width="400"
    height="341" />

  <p>A T-Rex on display in the Manchester University Museum.</p>
</div>
```

There is a problem here: there is nothing that semantically links the image to
its caption, which can cause problems for screen readers. 

A better solution, is to use the HTML `<figure>` and `<figcaption>` elements. 
These are created for exactly this purpose: to provide a semantic container for
figures, and to clearly link the figure to the caption:

```html
<figure>
  <img
    src="images/dinosaur.jpg"
    alt="The head and torso of a dinosaur skeleton;
            it has a large head with long sharp teeth"
    width="400"
    height="341" />

  <figcaption>
    A T-Rex on display in the Manchester University Museum.
  </figcaption>
</figure>
```

Note: From an accessibility viewpoint, captions and `alt` text have distinct
roles. Captions benefit even people who can see the image, whereas `alt` text
provides the same functionality as an absent image. Therefore, captions and `alt`
text shouldn't just say the same thing, because they both appear when the image
is gone. 

A figure doesn't have to be an image. It is an independent unit of content. A 
figure could be several images, a code snippet, audio, video, equations, a table,
or something else.
