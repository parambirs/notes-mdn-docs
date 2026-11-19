Abbreviations
=============

`<abbr>` is used to wrap around an abbreviation or acronym. When including 
either, provide a full expansion of the term in plain text on first use, along
with the `<abbr>` to mark up the abbreviation. This provides a hint to user
agents on how to announce/display the content while informing all users what the
abbreviation means.

If providing the expansion in addition to the abbreviation makes little sense,
and the abbreviation or acronym is a fairly shortened term, provide the full
expansion of the term as the value of the `title` attribute:

```html
<p>
  We use <abbr>HTML</abbr>, HyperText Markup Language, to structure our web
  documents.
</p>

<p>
  I think <abbr title="Reverend">Rev.</abbr> Green did it in the kitchen with
  the chainsaw.
</p>
```

Note: Earlier versions of html also included support for the `<acronym>` element,
but it was removed from the HTML spec in favor of using `<abbr>` to represent
both abbreviations and acronyms. `<acronym>` should not be used.
