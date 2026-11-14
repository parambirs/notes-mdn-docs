HTML: Creating the content
==========================

HTML (HyperText Markup Language) is the code that is used to structure a web
page and its content. 

HTML is a _markup language_ consisting of a series of elements used to wrap (or
enclose) text content to define its structure and cause it to behave in a
certain way. For example:

```html
<p>Instructions for life:</p>

<ul>
    <li>Eat</li>
    <li>Sleep</li>
    <li>Repeat</li>
</ul>
```

As well as structuring text, HTML has many other uses —— making text or images
link to other web pages, embedding images or videos, creating data tables, and
so on.

Creating your first HTML document
---------------------------------

Refer to `index.html` in the `first-website` directory.

- `<!doctype html>`: The doctype is a required preamble. When HTML was young
  (around 1991/92), doctypes were meant to act as links to a set of rules that
  the HTML page had to follow to be considered good HTML, which could mean
  automatic error checking and other useful things. However, these days, they
  don't do much and are basically just needed to make sure your document behaves
  correctly.
- `<html></html>`: The `<html>` element wraps all the content on the entire page
  and is sometimes known as the __root__ element. It also includes the `lang`
  attribute, which sets the primary language of the document.
- `<head></head>`: The `<head>` element acts as the container for all the stuff
  you want to include on the HTML page that _isn't_ the content you are showing
  to your page's viewers. This includes things like keywords and a page description
  that you want to appear in search results, CSS to style the content, character
  set declarations, and more.
- `<meta charset="utf-8">`: This element sets the character set your document
  should use to UTF-8, which includes most characters from the vast majority of
  written languages. Essentially, it can now handle any textual content you might
  put on it. There is no reason not to set this.
- `<meta name="viewport" content="width=device-width">`: This viewport element
  ensures the page renders at the width of the browser viewport, preventing
  mobile browsers from rendering the pages wider than the viewport and then
  shrinking them down.
- `<title></title>`: The `<title>` element sets the title of your page, which is
  the title that appears in the browser tab the page is loaded in. It is also
  used to describe the page when you bookmark/favourite it.
- `<body></body>`: The `<body>` element contains _all_ the content that you want
  to show to web users when they visit your page, whether that's text, images,
  videos, games, playable audio tracks, or whatever else. 

Note: Most HTML elements consist of an __opening tag__ (for example, `<body>`),
followed by the element's content, followed by a __closing tag__ (for example,
`</body>`). Some HTML elements also have __attributes__, which contain extra
settings or information about the element —— see for example `charset`, `name`,
and `src` in the code.

Embedding Images
----------------

```html
<img src="" alt="My test image">
```

The `<img>` element embeds an image into our page in the position it appears. It
does this via the `src` (source) attribute, which contains the path to the image
file we want to embed.

In the `alt` attribute, you specify descriptive text for users who cannot see
the image, possibly because of the following reasons:
1. They are visually impaired. Users with significant visual impairments often
   use tools called screen readers to read out the alt text to them.
2. Something has gone wrong, causing the image not to display. If the `src`
   attribute does not contain a valid path to an image, the alt text will be
   displayed instead.

The alt text you write should provide the reader with enough information to have
a good idea of what the image conveys. 

Note: Elements such as `<img>` have no content or closing tag, and are therefore
called __empty__ (or __void__) elements. They are sometimes written with a
__trailing slash__ at the end of their single tag (`<img />`), but this is 
optional.

Marking up text
---------------

This section covers some essential HTML elements you'll use for marking up text.

__Headings__

Heading elements allow you to specify that certain parts of your content are
headings —— or subheadings. HTML contains 6 heading levels, `<h1>-<h6>`, although
you'll commonly only use 3 to 4 at most:

```html
<!-- 4 heading levels -->
<h1>My main title</h1>
<h2>My top level heading</h2>
<h3>My subheading</h3>
<h4>My sub-subheading</h4>
```

Note: Anything in HTML between `<!--` and `-->` is an __HTML comment__. The 
browser ignores comments as it renders the code. In other words, they are not
visible on the page — just in the code. HTML comments are a way for you to add
notes about your code or logic.

__Paragraphs__

Paragraph `<p>` elements are for containing paragraphs of text; you'll use these
frequently when marking up regular text content:

```html
<p>This is a single paragraph</p>
```

__Lists__

Marking up lists always consists of at least 2 elements. The most common list 
types are ordered and unordered lists:
1. __Unordered lists__ are for lists where the order of the items doesn't matter,
   such as a shopping list. These are wrapped in a `<ul>` element.
2. __Ordered lists__ are for lists where the order of the items does matter, such
   as a list of cooking instructions in a recipe. These are wrapped in an `<ol>`
   element.

Each item inside the lists is put inside an `<li>` (list item) element.

```html
<p>At Mozilla, we're a global community of</p>

<ul>
    <li>technologists</li>
    <li>thinkers</li>
    <li>builders</li>
</ul>

<p>working together...</p>
```

Creating links
--------------

To add a link, we need to use an `<a>` element, "a" being short for "anchor".

```html
<a href="https://www.mozilla.org/en-US/about/manifesto/">
  Mozilla Manifesto
</a>
```

You might get unexpected results if you omit the `https://` or `http://` part,
called the _protocol_, at the beginning of the web address. After making a link,
click it to make sure it is sending you where you wanted it to.

Note: `href` stands for _hypertext reference_.
