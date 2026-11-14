How browsers load websites
==========================

What files are returned in HTTP responses?
------------------------------------------

HTTP responses (to requests for a web page) will generally contain some of the
following file types:
- HTML files, which specify the web page content and its structure.
- CSS files, which specify styling and layout information.
- JavaScript files, which specify the behavior of interactive parts of the web
  page.
- Media assets such as images, videos, audio files, PDFs, and SVGs, which are
  embedded in web pages or otherwise displayed by the browser.
- Other kinds of file that the browser can't handle natively and therefore
  hands off to a relevant app on the device to render, for example Word or Pages
  documents, PowerPoint slide decks, and Open Office files.


Web page rendering
------------------

When the user navigates to a new web page (by clicking a link, or entering a web
address in the browser address bar), several HTTP requests are sent, and several
files are sent back in HTTP responses. The files received in these responses are
processed by the browser and put together into a web page that the user can
interact with. This process of assembling the pieces into a web page is called
rendering.


Handling HTML
-------------

To start with, the HTML file that contains the web page content and defines its
structure is received by the browser, and parsed. The browser converts it into a
tree-like structure called a __DOM tree (Document Object Model)__. The DOM
represents the HTML document structure in the computer's memory. Take this basic
HTML snippet as an example:
```html
<p>
  Let's use:
  <span>HTML</span>
  <span>CSS</span>
  <span>JavaScript</span>
</p>
```

Each element, attribute, and piece of text in the HTML becomes a __DOM node__ in
the tree structure. The nodes are defined by their relationship to other DOM
nodes. Some elements are parents of child nodes, and child nodes have siblings.
The browser will parse this HTML and create the following DOM tree from it:
```
P
├─ "Let's use:"
├─ SPAN
|  └─ "HTML"
├─ SPAN
|  └─ "CSS"
└─ SPAN
    └─ "JavaScript"
```

In this DOM tree, the node corresponding to our `<p>` element is a parent. Its
children include a text node and the three nodes corresponding to our `<span>`
elements. The `SPAN` nodes are also parents, with text nodes as their children.

Certain HTML elements, when parsed, will trigger more HTTP requests:
- `<link>` elements referencing external CSS stylesheets.
- `<script>` elements referencing external JavaScript files.
- Elements such as `<img>`, `<video>`, and `<audio>`, which reference media 
  files you want to embed in the web page.


Parsing CSS and rendering the page
----------------------------------

Next, the CSS is handled.

1. The browser parses the CSS found on the page (either included in the HTML 
   file, or fetched from external stylesheets), and sorts the different CSS
   styling rules into different "buckets" based on which HTML elements 
   (represented in the DOM as items called __nodes__) they will be applied to.
   The browser then attaches styles to different elements as required (this
   intermediate step is called a render tree).
2. The render tree is laid out in the structure it should appear in after the
   rules have been applied. This includes any images and other media files that
   are to be embedded in the page. 
3. The visual display of the page is shown on the screen (this stage is called
   painting).

![rendering]("rendering.png")


Handling JavaScript
-------------------

After the CSS has been handled, any JavaScript found on the page (either 
included in the HTML file, or fetched from external script files) is parsed,
interpreted, compiled, and executed. This happens at some point before the final
page rendering is completed — after all, some JavaScript may affect the 
rendering, for example by adding nodes to the DOM or modifying existing ones.


What other rendering steps are there?
-------------------------------------

Several other things happen during page rendering. One notable additional
occurrence worth mentioning is that an accessibility tree is built, based on the
DOM, for assistive technologies (for example screen readers) to hook into, which
enables people who are not able to see the rendered content to interact with it.


The browser: a hostile _and_ an awesome programming environment
---------------------------------------------------------------

Front-end web development can sometimes be frustrating, and some people consider
the browser to be a hostile programming environment. This is because, unlike
other programming environments, it is much harder to make guarantees about the
environment your code will run on. 

Modern browsers tend to implement web standards pretty consistently, but there 
is still a lot of uncertainty to navigate. As a web developer, you will need to
embrace that uncertainty, programming defensively and being conservative with
the features you use. 

On the upside, the web is also an awesome programming environment, for many
reasons.
- It is designed with universal access in mind. The web's basic state is
  accessible and linkable. Some of these basics are harder to achieve in other
  environments.
- App delivery across the web is simple and powerful. You don't need to take
  users through a complicated installation process: you just point them to a web
  address.
- App updates are usually straightforward. In many cases, visitors can see new
  versions of an application when they reload their browser tab. 
- The web community is vibrant and helpful. There are lots of places you can go
  to ask for help, and great resources available to learn from.


