HTML layout elements in more detail
===================================

- `<main>` is for content _unique to this page_. Use `<main>` only _once_ per
  page, and put it directly inside `<body>`. Ideally this shouldn't be nested
  within other elements.
- `<article>` encloses a block of related content that makes sense on its own
  without the rest of the page (for example, a single blog post).
- `<section>` is similar to `<article>`, but it is more for grouping together a
  single part of the page that constitutes one single piece of functionality
  (like a mini map, or a set of article headlines and summaries), or a theme.
  It's considered best practice to begin each section with a heading; also note
  that you can break `<article>`s up into different `<section>`s, or `<section>`s
  up into different `<articles>`s, depending on the context.
- `<aside>` contains content that is not directly related to the main content
  but can provide additional information indirectly related to it (glossary
  entries, author biography, related links, etc.).
- `<header>` represents a group of introductory content. If it is a child of
  `<body>` it defines the global header of a webpage, but if it's a child of an
  `<article>` or `<section>` it defines a specific header for that section.
- `<nav>` contains the main navigation functionality for the page. Secondary
  links, etc., would not go in the navigation.
- `<footer>` represents a group of end content for a page.


Non-semantic wrappers
---------------------

Sometimes you might want to just group a set of elements together to affect them
all as a single entity with some CSS or JavaScript. For cases like these, HTML
provides the `<div>` and `<span>` elements. You should use these preferably with
a suitable `class` attribute, to provide some kind of label for them so they can
be easily targeted.

`<span>` is an inline non-semantic element, which you should only use if you 
can't think of a better semantic text element to wrap your content, or don't
want to add any specific meaning:
```html
<p>
  The King walked drunkenly back to his room at 01:00, the beer doing nothing to
  aid him as he staggered through the door.
  <span class="editor-note">
    [Editor's note: At this point in the play, the lights should be down low].
  </span>
</p>
```

In this case, the editor's note is supposed to merely provide extra direction for
the director of the play; it is not supposed to have extra semantic meaning. For
sighted users, CSS would perhaps be used to distance the note slightly from the
main text.

`<div>` is a block level non-semantic element, which you should only use if you
can't think of a better semantic block element to use, or don't want to add any
specific meaning. For example, imagine a shopping cart widget that you could 
choose to pull up at any point during your time on an e-commerce site:
```html
<div class="shopping-cart">
  <h2>Shopping cart</h2>
  <ul>
    <li>
      <p>
        <a href=""><strong>Silver earrings</strong></a>: $99.95.
      </p>
      <img src="../products/3333-0985/thumb.png" alt="Silver earrings" />
    </li>
    <li>…</li>
  </ul>
  <p>Total cost: $237.89</p>
</div>
```

This isn't really an `<aside>`, as it doesn't necessarily relate to the main
content of the page (you want it viewable from anywhere). It doesn't even 
particularly warrant using a `<section>`, as it isn't part of the main content 
of the page. So a `<div>` is fine in this case.

Note: Divs are so convenient to use that it's easy to use them too much. As they
carry no semantic value, they just clutter your HTML code. Take care to use them
only when there is no better semantic solution and try to reduce their usage to
the minimum otherwise you'll have a hard time updating and maintaining your
documents.


`<br>`: the line break element
------------------------------

`<br>` creates a line break in a paragraph; it is the only way to force a rigid
structure in a situation where you want a series of fixed short lines, such as
in a postal address or a poem. For example:
```html
<p>
  There once was a man named O'Dell<br />
  Who loved to write HTML<br />
  But his structure was bad, his semantics were sad<br />
  and his markup didn't read very well.
</p>
```

Without the `<br>` elements, the paragraph would just be rendered in one long
line (HTML ignores most whitespace).


`<hr>`: the thematic break element
----------------------------------

`<hr>` elements create a horizontal rule in the document that denotes a thematic
change in the text (such as a change in topic or scene). Visually it just looks
like a horizontal line:

```html
<p>
  Ron was backed into a corner by the marauding netherbeasts. Scared, but
  determined to protect his friends, he raised his wand and prepared to do
  battle, hoping that his distress call had made it through.
</p>
<hr />
<p>
  Meanwhile, Harry was sitting at home, staring at his royalty statement and
  pondering when the next spin off series would come out, when an enchanted
  distress letter flew through his window and landed in his lap. He read it
  hazily and sighed; "better get back to work then", he mused.
</p>
```


