Quotations
==========

HTML contains features available for marking up quotations; which element you
use depends on whether you are marking up a block or inline quotation.


Blockquotes
-----------

If a section of block level content (be it a paragraph, multiple paragraphs, a
list, etc.) is quoted from somewhere else, you should wrap it inside a 
`<blockquote>` element to signify this, and include a URL pointing to the source
of the quote inside a `cite` attribute.

```html
<p>Here is a blockquote:</p>
<blockquote cite="https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/blockquote">
  <p>
    The <strong>HTML <code>&lt;blockquote&gt;</code> Element</strong> (or
    <em>HTML Block Quotation Element</em>) indicates that the enclosed text is an
    extended quotation.
  </p>    
</blockquote>
```

Browser default styling will render this as an indented paragraph, as an 
indicator that it is a quote.


Inline quotations
-----------------

Inline quotations work in exactly the same way, except that they use the `<q>`
element. 

```html
<p>
  The quote element — <code>&lt;q&gt;</code> — is
  <q cite="https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/q">
    intended for short quotations that don't require paragraph breaks.
  </q>
</p>
```


Citations
---------

The content of the `cite` attribute sounds useful, but unfortunately browsers,
screen readers, etc. don't really do much with it. There is no way to get the
browser to display the contents of `cite`, without writing your own solution
using JavaScript or CSS. If you want to make the source of the quotation
available on the page you need to make it available in the text via a link or
some other appropriate way.

There is a `<cite>` element, but this is meant to contain the title of the
resource being quoted, e.g., the name of the book. There is no reason, however,
why you couldn't link the text inside `<cite>` to the quote source in some way:

```html
<p>
  According to the
  <a href="/en-US/docs/Web/HTML/Reference/Elements/blockquote">
    <cite>MDN blockquote page</cite>
  </a>:
</p>

<blockquote cite="https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/blockquote">
  <p>
    The <strong>HTML <code>&lt;blockquote&gt;</code> Element</strong> (or
    <em>HTML Block Quotation Element</em>) indicates that the enclosed text is an
    extended quotation.
  </p>    
</blockquote>
```

```html
<p>
  The quote element — <code>&lt;q&gt;</code> — is
  <q cite="https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/q">
    intended for short quotations that don't require paragraph breaks.
  </q>
  — <a href="/en-US/docs/Web/HTML/Reference/Elements/q"><cite>MDN q page</cite></a>.
</p>
```

Citations are styled in italic font by default.
