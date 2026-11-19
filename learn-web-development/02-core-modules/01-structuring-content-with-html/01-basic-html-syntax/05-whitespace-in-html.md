Whitespace in HTML
==================

In most cases whitespace in the code is completely optional, and included mainly 
to make the code more readable. For example, these two code snippets are
equivalent:
```html
<p id="noWhitespace">Dogs are silly.</p>

<p id="whitespace">Dogs
    are
        silly.</p>
```

In almost all elements (there are exceptions such as `<pre>`), no matter how
much whitespace you use inside HTML element content, the HTML parser reduces
each sequence of whitespace to a single space when rendering the code.

It is up to you to choose a preferred code formatting style. It is common to 
give each nested element two spaces of indentation more than the one it is
sitting inside; this is the style we use on MDN. For example:
```html
<section>
  <div>
    <p>A paragraph of content.</p>
  </div>
</section>
```
