Anatomy of a link
=================

A basic link is created by wrapping the text or other content inside an `<a>`
element and using the `href` attribute, also known as a __Hypertext Reference__,
or __target__, that contains the web address.

```html
<p>
  I'm creating a link to
  <a href="https://www.mozilla.org/en-US/">the Mozilla homepage</a>.
</p>
```


Block level links
-----------------

Almost any content can be made into a link, even block-level elements. If you 
want to make a heading element a link then wrap it in an anchor (`<a>`) element:

```html
<a href="https://developer.mozilla.org/en-US/">
  <h1>MDN Web Docs</h1>
</a>
<p>
  Documenting web technologies, including CSS, HTML, and JavaScript, since 2005.
</p>
```


Image links
-----------

To turn an image into a link, wrap the `<img>` element with an `<a>` element:

```html
<a href="https://developer.mozilla.org/en-US/">
  <img src="mdn_logo.svg" alt="MDN Web Docs" />
</a>
```


Adding supporting information with the title attribute
------------------------------------------------------

The title contains additional information about the link, such as which kind of
information the page contains, or things to be aware of on the website.

```html
<p>
  I'm creating a link to
  <a
    href="https://www.mozilla.org/en-US/"
    title="The best place to find more information about Mozilla's mission and how to contribute">
    the Mozilla homepage</a
  >.
</p>
```

Hovering over the link displays the title as a tooltip.

Note: A link title is only revealed on mouse hover, which means that people
relying on keyboard controls or touchscreens to navigate web pages will have
difficulty accessing title information. If a title's information is truly
important to the usability of the page, then you should present it in a manner
that will be accessible to all users, for example by putting it in the regular
text.





