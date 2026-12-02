HTML images
===========

In order to put an image on a web page, we use the `<img>` element. This is a
void element (meaning, it cannot have any child content and cannot have an end
tag) that requires two attributes to be useful: `src` and `alt`. The `src`
attribute contains a URL pointing to the image you want to embed in the page. As
with the `href` attribute for `<a>` elements, the `src` attribute can be a 
relative URL or an absolute URL. Without a `src` attribute, an `img` element has
no image to load.

```html
<img src="images/dinosaur.jpg" alt="Dinosaur" />
```

Note: Search engines also read image filenames and count them towards SEO. 
Therefore, you should give your image a descriptive filename; `dinosaur.jpg` is
better than `img835.png`.

You could also embed the image using its absolute URL, for example:
```html
<img src="https://www.example.com/images/dinosaur.jpg" alt="Dinosaur" />
```

Linking via absolute URLs is not recommended, however. You should host the 
images you want to use on your site. In addition, it is more efficient to use
relative URLs than absolute URLs in terms of maintenance (when you move your
site to a different domain, you won't need to update all your URLs to include
the new domain). In more advanced setups, you might use a CDN (Content Delivery
Network) to deliver your images.

If you did not create the images, you should make sure you have the permission 
to use them under the conditions of the license they are published under.

Warning: _Never_ point the `src` attribute at an image hosted on someone else's
website _without permission_. This is called "hotlinking". It is considered
unethical, since someone else would be paying the bandwidth costs for delivering
the image when someone visits your page. It also leaves you with no control over
the image being removed or replaced with something embarrassing.

Note: Elements like `<img>` and `<video>` are sometimes referred to as __replaced
elements__. This is because the element's content and size are defined by an
external resource (like an image or video file), not by the contents of the
element itself. 

Alternative text
----------------

The value of the `alt` attribute is supposed to be a textual description of the
image, for use in situations where the image cannot be seen/displayed or takes
a long time to render because of a slow internet connection.

```html
<img
  src="images/dinosaur.jpg"
  alt="The head and torso of a dinosaur skeleton;
          it has a large head with long sharp teeth" />
```

The easiest way to test your `alt` text is to purposely misspell your filename.

Alt text can come in handy for a number of reasons:
- The user is visually impaired, and is using a screen reader to read the web
  out to them.
- The spelling of the file or path name might be wrong.
- The browser doesn't support the image type. 
- You may want to provide text for search engines to utilize; for example, search
  engines can match alt text with search queries.
- Users have turned off images to reduce data transfer volume and distractions.
  This is especially common on mobile phones, and in countries where bandwidth
  is limited or expensive.

What exactly should you write inside your `alt` attribute? It depends on _why_
the image is there in the first place. In other words, what you lose if your
image doesn't show up:
- __Decoration.__ You should use CSS background images for decorative images,
  but if you must use HTML, add a blank `alt=""`. If the image isn't part of
  the content, a screen reader shouldn't waste time reading it.
- __Content.__ If your image provides significant information, provide the same
  information in a _brief_ `alt` text — or even better, in the main text which
  everybody can see. Don't write redundant `alt` text. If the image is described
  adequately by the main text body, you can just use `alt=""`.
- __Link.__ If you put an image inside `<a>` tags, to turn an image into a link,
  you still must provide accessible link text. In such cases you may, either,
  write it inside the same `<a>` element, or inside the image's `alt` attribute
  — whichever works best in your case.
- __Text.__ You should not put your text into images. If your main heading needs
  a drop shadow, for example, use CSS for that rather than putting the text into
  an image. However, if you _really can't avoid doing this_, you should supply
  the text inside the `alt` attribute.

Essentially, the key is to deliver a usable experience, even when the images
can't be seen. Try turning off images in your browser and see how things look.
You'll soon realize how helpful alt text is if the image cannot be seen.

Width and height
----------------

You can use the `width` and `height` attributes to specify the width and height
of your image. They are given as integers without a unit, and represent the
image's width and height in pixels.

```html
<img
  src="images/dinosaur.jpg"
  alt="The head and torso of a dinosaur skeleton;
          it has a large head with long sharp teeth"
  width="400"
  height="341" />
```

There's a very good reason to do this. The HTML for your page and the image are
separate resources, fetched by the browser as separate HTTP(S) requests. If the
browser has received the HTML but the images haven't yet been received (and this
will often be the case, as image file sizes are often much larger than HTML 
files), then the browser will render only the HTML, and will update the page
with the image as soon as it is received. Because the image takes up space, the
browser has to move the text to fit the image.

Moving the text like this is extremely distracting to users, especially if they
have already started to read it, and it also causes the browser to re-render the
page, which is bad for performance.

If you specify the actual size of the image in your HTML using the `width` and
`height` attributes, then the browser knows how much space to allow for the
image, before it has downloaded.

This means that when the image has been downloaded, the browser doesn't have to
move the surrounding content.

If you set a `width` but don't set a `height`, the `height` defaults to `auto`
which means it is set to a value that maintains the image's aspect ratio.

Resizing images
---------------

Although it is good practice to specify the _actual_ size of your images using
HTML attributes, you should not use them to _resize_ images.

You should use an image editor to put your image at the correct size before
putting it on your webpage.

If you do need to alter an image's size, you should use CSS instead.

Image titles
------------

As with links, you can also add `title` attributes to images, to provide further
supporting information if needed. 

```html
<img
  src="images/dinosaur.jpg"
  alt="The head and torso of a dinosaur skeleton;
          it has a large head with long sharp teeth"
  width="400"
  height="341"
  title="A T-Rex on display in the Manchester University Museum" />
```

This gives us a tooltip on mouse hover, just like link titles.

However, this is not recommended — `title` has a number of accessibility 
problems, mainly based around the fact that screen reader support is very
unpredictable and most browsers won't show it unless you are hovering with a 
mouse (so e.g., no access to keyboard users). 

It is better to include such supporting information in the main article text,
rather than attached to the image.
