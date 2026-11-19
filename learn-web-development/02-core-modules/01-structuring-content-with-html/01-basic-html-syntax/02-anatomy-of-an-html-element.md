Anatomy of an HTML element
==========================

```html
Opening tag         Closing tag
 |                       |
+-+                     +--+
<p>My cat is very grumpy</p>
^  +-------------------+   ^
|        Content           |
|                          |
+--------------------------+
         Element           
```

Our complete element consists of:
- The opening tag: This consists of the name of the element (in this case, _p_
  for paragraph), wrapped in opening and closing angle brackets. This opening
  tag marks where the element begins or starts to take effect.
- The content: In this example, it is the paragraph text.
- The closing tag: This is the same as the opening tag, except that it includes
  a forward slash before the element name. This marks where the element ends.
  Failing to include a closing tag is a common beginner error that can produce
  peculiar results.


Creating your first HTML element
--------------------------------

```html
<em>This is my text.</em>
```


Nesting elements
----------------

Elements can be placed within other elements. This is called _nesting_. 
```html
<p>My cat is <strong>very</strong> grumpy.</p>
```

In this code block, the text "My cat is very grumpy." is all defined as a
paragraph. The word "very" is additionally defined as having strong importance.

There is a right and wrong way to do nesting. The tags have to open and close so
that they are inside or outside one another. The following is an example of the
_wrong_ way to do nesting:
```html
<p>My cat is <strong>very grumpy.</p></strong>
```

Because the elements overlap in the previous code block, the browser has to 
guess at your intent. This kind of guessing can result in unexpected results.


Void elements
-------------

Not all elements follow the pattern of an opening tag, content, then a closing
tag. Some elements consist of a single tag, which is typically used to insert/
embed something in the document. Such elements are called void elements, which
means "elements that cannot contain other HTML content".

For example, the `<br>` element inserts a line break into a line of text, which
causes it to break onto multiple lines:
```html
<p>
  This is a single paragraph, but we are going to <br />break it onto two lines.
</p>
```

Note: In some HTML examples, you'll see a `/` added at the end of a void 
element's tag, for example `<br />`. This is a different style of markup syntax,
which isn't wrong, but this "closing slash" is not needed.
