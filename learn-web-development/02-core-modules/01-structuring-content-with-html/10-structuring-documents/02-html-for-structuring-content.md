HTML for structuring content
============================

With the right CSS, you could use pretty much any elements to wrap around the
different sections and get it looking how you wanted, but as discussed before,
we need to respect semantics and __use the right element for the right job__.

This is because visuals don't tell the whole story. We use color and font size
to draw sighted users' attention to the most useful parts of the content, like
the navigation menu and related links, but what about visually impaired people
for example?

Note: Roughly 8% of men and 0.5% of women are colorblind; or, to put it another
way, approximately 1 in every 12 men and 1 in every 200 women. Blind and visually
impaired people represent roughly 4-5% of the world population.

In your HTML code, you can mark up sections of content based on their 
_functionality_ — you can use elements that represent the sections of content
described previously unambiguously, and assistive technologies like screen
readers can recognize those elements and help with tasks like "find the main
navigation", or "find the main content".

To implement such semantic mark up, HTML provides dedicated tags that you can
use to represent such sections, for example:
  - __header:__ `<header>`.
  - __navigation bar:__ `<nav>`.
  - __main content:__ `<main>`, with various content subsections represented by
    `<article>`, `<section>`, and `<div>` elements.
  - __sidebar:__ `<aside>`; often placed inside `<main>`.
  - __footer:__ `<footer>`.

The key to understanding document layout is writing a sound HTML structure, and
then laying it out with CSS.
