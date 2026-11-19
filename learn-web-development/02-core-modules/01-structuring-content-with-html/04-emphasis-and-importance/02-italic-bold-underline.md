Italic, bold, underline...
==========================

`<em>` and `<strong>` have clear-cut associated semantics. The situation with
`<b>`, `<i>` and `<u>` is somewhat more complicated. They came about so people
could write bold, italics, or underlined text in an era when CSS was still
supported poorly or not at all. Elements like this, which only affect 
presentation and not semantics, are known as __presentational elements__ and
should no longer be used because semantics is so important to accessibility,
SEO, etc.

HTML5 redefined `<b>`, `<i>`, and `<u>` with new, somewhat confusing, semantic
roles.

Here's the best rule you can remember: It's only appropriate to use `<b>`, `<i>`,
or `<u>` to convey a meaning traditionally conveyed with bold, italics, or
underline when there isn't a more suitable element; and there usually is. 
Consider whether `<strong>`, `<em>`, `<mark>`, or `<span>` might be more
appropriate.

Always keep an accessibility mindset. The concept of italics isn't very helpful
to people using screen readers, or to people using a writing system other than
the Latin alphabet.
  - `<i>` is used to convey a meaning traditionally conveyed by italic: foreign
    words, taxonomic designation, technical terms, a thought...
  - `<b>` is used to convey a meaning traditionally conveyed by bold: keywords,
    product names, lead sentence...
  - `<u>` is used to convey a meaning traditionally conveyed by underline:
    proper name, misspelling...

Note: People strongly associate underlining with hyperlinks. Therefore, on the
web, it's best to only underline links. Use the `<u>` element when it's
semantically appropriate, but consider using CSS to change the default underline
to something more appropriate on the web.

```html
<!-- scientific names -->
<p>
  The Ruby-throated Hummingbird (<i>Archilochus colubris</i>) is the most common
  hummingbird in Eastern North America.
</p>

<!-- foreign words -->
<p>
  The menu was a sea of exotic words like <i lang="uk-latn">vatrushka</i>,
  <i lang="id">nasi goreng</i> and <i lang="fr">soupe à l'oignon</i>.
</p>

<!-- a known misspelling -->
<p>Someday I'll learn how to <u class="spelling-error">spel</u> better.</p>

<!-- term being defined when used in a definition -->
<dl>
  <dt>Semantic HTML</dt>
  <dd>
    Use the elements based on their <b>semantic</b> meaning, not their
    appearance.
  </dd>
</dl>
```
