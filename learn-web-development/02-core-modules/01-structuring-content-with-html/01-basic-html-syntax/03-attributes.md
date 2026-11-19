Attributes
==========

Elements can also have attributes:

```html
<p class="editor-note">My cat is very grumpy</p>
   +-----------------+
              |
           Attribute
```

Attributes contain extra information about the element that isn't part of its
content. The `class` attribute provides an identifying name that can be used to
target the element with styles (CSS) or scripting information (JavaScript).

An attribute should have:
- A space between it and the element name. When an element has more than one
  attribute, the attributes should be separated by spaces too.
- The attribute name, followed by an equals sign (`=`).
- An attribute value, wrapped with opening and closing quote marks.

For example, the `<img>` element, which is used to display an image on the page,
can take several attributes, including:
- `src`: A __required__ attribute that specifies the URL (web address) of the
  image. 
- `alt`: Specifies a text description to describe the image to people who
  cannot see it. 
- `width`: Specifies the width of the image in pixels.
- `height`: Specifies the height of the image in pixels.

```html
<img src="https://mdn.github.io/shared-assets/images/examples/fx-nightly-512.png" 
     alt="The Firefox Nightly icon" width="300" height="300" />
```


Boolean attributes
------------------

Sometimes you will see HTML attributes written without values. These are called
Boolean attributes. When a boolean attribute is added, its value is set to `true`,
irrespective of whatever value is assigned to it (even no value). If an attribute
is not included in an HTML tag, its value is set to `false`.

For example, the `disabled` attribute, which you can assign to form `<input>`
elements to stop the user entering data into them:
```html
<label for="first-input">This input is disabled</label>
<input id="first-input" type="text" disabled="disabled" />
<br />
```

As shorthand, it is acceptable to write the `disabled` attribute without a 
value:
```html
<label for="second-input">This input is also disabled</label>
<input id="second-input" type="text" disabled />
<br />
```

For reference, let's also provide a non-disabled `<input>` element so you can
compare and contrast:
```html
<label for="third-input">This input isn't disabled; you can type into it</label>
<input id="third-input" type="text" />
```

Note: The element will be disabled even if we specify `disabled="false"`. That's
because the value of the boolean attribute isn't taken into consideration, only
the presence or absence of the boolean attribute is:
```html
<label for="second-input">This input is also disabled</label>
<input id="second-input" type="text" disabled="false" />
```

Note: The `<label>` elements included in the above code provide a way to 
associate descriptive labels with form elements. 


Omitting quotes around attribute values
---------------------------------------

It is OK to omit the quotes from around attribute values in certain circumstances.
But because this can break your markup in other circumstances, we advise you to
always include the quote marks.

```html
<a href=https://www.mozilla.org/ title=The Mozilla homepage>favorite website</a>
```

Because quotes are not included around the `title` attribute value, the browser
interprets it as three attributes: a `title` attribute with the value `The`, and
two Boolean attributes — `Mozilla` and `homepage`. Obviously, this is not what
we intended!

Always include quotes around attribute values. It avoids errors and unintended
behavior, and results in more readable code.


Single or double quotes?
------------------------

We have wrapped all our attribute values in double quotes. However, you might 
see single quotes used in some HTML code. This is a matter of style. You can 
feel free to choose which one you prefer. Both of these lines are equivalent:
```html
<a href="https://www.exaple.com">A link to my example.</a>

<a href='https://www.exaple.com'>A link to my example.</a>
```

Make sure you don't mix single quotes and double quotes. 

If you use one type of quote, you can include the other type of quote _inside_
your attribute values:
```html
<a href="https://www.exaple.com" title="Isn't this fun?">A link to my example.</a>
```

To use quote marks inside other quote marks of the same type (single quote or
double quote), you can use character references:
```html
<a href="https://www.exaple.com" title="An &quot;interesting&quot; reference">
  A link to my example.
</a>
```
