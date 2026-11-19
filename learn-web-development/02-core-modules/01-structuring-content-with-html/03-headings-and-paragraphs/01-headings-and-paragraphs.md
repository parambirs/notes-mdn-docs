Headings and paragraphs
=======================

One of HTML's main jobs is to give text structure so that a browser can display
an HTML document the way its developer intends. 

Most structured text consists of headings and paragraphs, whether you are reading
a story, a newspaper, a college textbook, a magazine, etc. Structured content
makes the reading experience easier and more enjoyable.

In HTML, each paragraph has to be wrapped in a `<p>` element, like so:
```html
<p>I am a paragraph, oh yes I am.</p>
```

Each heading has to be wrapped in a heading element:
```html
<h1>I am the title of the story.</h1>
```

There are six heading elements: `h1`, `h2`, `h3`, `h4`, `h5`, and `h6`. Each 
element represents a different level of content in the document; `<h1>` 
represents the main heading, `<h2>` represents subheadings, `<h3>` represents
sub-subheadings, and so on.


Implementing structural hierarchy
---------------------------------

For example, in this story, the `<h1>` element represents the title of the story,
the `<h2>` elements represent the title of each chapter; and the `<h3>` elements
represent subsections of each chapter:

```html
<h1>The Crushing Bore</h1>

<p>By Chris Mills</p>

<h2>Chapter 1: The dark night</h2>

<p>
  It was a dark night. Somewhere, an owl hooted. The rain lashed down on the…
</p>

<h2>Chapter 2: The eternal silence</h2>

<p>Our protagonist could not so much as a whisper out of the shadowy figure…</p>

<h3>The specter speaks</h3>

<p>
  Several more hours had passed, when all of a sudden the specter sat bolt
  upright and exclaimed, "Please have mercy on my soul!"
</p>
```

You need to bear in mind a few best practices as you create such structures:
- Preferably, you should use a single `<h1>` per page — this is the top level
  heading, and all others sit below this in hierarchy.
- Make sure you use the headings in the correct order in the hierarchy. Don't
  use `<h3>` elements to represent subheadings, followed by `<h2>` elements to
  represent sub-subheadings — that doesn't make sense and will lead to weird 
  results.
- Of the six heading levels available, you should aim to use no more than three
  per page, unless you feel it is necessary. Documents with many levels (for
  example, a deep heading hierarchy) become unwieldy and difficult to navigate.
  On such occasions, it is advisable to spread the content over multiple pages
  if possible.


Why do we need structure?
-------------------------

- Users looking at a web page tend to scan quickly to find relevant content, 
  often just reading the headings, to begin with. If they can't see anything
  useful within a few seconds, they'll likely get frustrated and go somewhere
  else.
- Search engines indexing your page consider the contents of headings as
  important keywords for influencing the page's search rankings. 
- Severely visually impaired people often don't read web pages; they listen to
  them instead. This is done with software called a screen reader. This software
  provides ways to get fast access to given text content. Among the various
  techniques used, they provide an outline of the document by reading out the
  headings, allowing their users to find the information they need quickly. If
  headings are not available, they will be forced to listen to the whole
  document read out loud.
- To style content with CSS, or make it do interesting things with JavaScript,
  you need to have elements wrapping the relevant content, so CSS/JavaScript can
  effectively target it.

Therefore, we need to give our content structural markup.


Why do we need semantics?
-------------------------

We need to make sure we are using the correct elements, giving our content the
correct meaning, function, or appearance. In this context, `<h1>` element is 
also a semantic element, which gives the text it wraps around the role (or 
meaning) of "a top level heading on your page".

By default, the browser will give it a large font size to make it look like a
heading (although you could style it to look like anything you wanted using CSS).
More importantly, its semantic value will be used in multiple ways, for example
by search engines and screen readers (as mentioned above).

On the other hand, you could make any element _look_ like a top level heading:
```html
<span style="font-size: 32px; margin: 21px 0; display: block;">
  Is this a top level heading?
</span>
```

This is a `<span>` element. It has no semantics. You use it wrap content when
you want to apply CSS to it (or do something to it with JavaScript) without
giving it any extra meaning. It is a good idea to use the relevant HTML element
for the job.





