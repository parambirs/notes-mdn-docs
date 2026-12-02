Adding structure with `<thead>`, `<tbody>`, and `<tfoot>`
=========================================================

`<thead>`, `<tbody>`, and `<tfoot>` allow you to mark up a header, body, and
footer section for the table.

These elements don't necessarily make the table any more accessible to screen
reader users. They don't result in any visual enhancement on their own, however
they are very useful for applying styling and layout enhancements via CSS, which
can improve accessibility. For example, in the case of a long table you could
make the table header and footer repeat on every printed page, and you could 
make the table body display on a single page and have the contents available by
scrolling up and down.

To use them, they should be included in the following order:
- The `<thead>` element must wrap the part of the table that is the header — this
  is usually the first row containing the column headings, but this is not 
  necessarily always the case. If you are using `<col>`/`<colgroup>` elements,
  the table header should come just below those.
- The `<tbody>` element needs to wrap the main part of the table content that 
  isn't the table header or footer, and should come after the `<thead>`.
- The `<tfoot>` element needs to wrap the part of the table that is the footer —
  this might be a final row with items in the previous rows summed, for example.
  The `<tfoot>` should come after the `<tbody>`.

Note: `<tbody>` is always implicitly included in every table if you don't specify
it in your code (you can confirm this in your browser developer tools). 
