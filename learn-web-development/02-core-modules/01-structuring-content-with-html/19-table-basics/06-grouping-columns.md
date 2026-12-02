Grouping columns with `<colgroup>` and `<col>`
==============================================

There is a way to target entire table columns as a single entity, for example,
when applying styles to a table. However, you'll find that applying a background
color, for example, to every cell in a single column is harder than you might
think. The `<colgroup>` and `<col>` elements provide a solution to this problem.

The `<colgroup>` element is included as a child of the table, just after the
opening `<table>` element. Inside the `<colgroup>` element, you can include one
or more `<col>` elements, which represent group of columns. The `<col>` element
can include a `span` attribute that indicates the number of columns in that
group. It can also include global attributes such as `style` (to target the 
group with inline styles) or `class` (to target the group with CSS or JavaScript
using a class name). The `<col>` elements represent the table columns from the
start of the columns, for example from the left-hand side of a table written in
a left-to-right language such as English.

Note: Even though `<colgroup>` and `<col>` mainly facilitate styling, they are
an HTML feature. They are a _limited_ feature — only a limited subset of styles
can be applied to a `<col>` element. Most other styles that were historically
available have been deprecated (removed, or flagged for removal).

Do `<col>` styles clash with other table styles?
------------------------------------------------

Yes. Styles set on tables are painted in the order of styles set on `<table>`,
then `<col>`, then `<tr>`, then `<th>` and `<td>`. This means that styles set on
table rows, headings, and cells will overwrite column styles.

