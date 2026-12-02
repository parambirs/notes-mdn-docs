The `id` and `headers` attributes
=================================

An alternative to using the `scope` attribute is to use `id` and `headers`
attributes to create associations between data cells and header cells.

A `<th>` element can provide a heading for either a data cell (`<td>`) or, in
more complex tables, for another header cell (`<th>`). This allows you to create
layered or grouped headers, where one header describes several others.

The `headers` attribute is used to link a cell, `<td>` or `<th>`, to one or more
header cells. It takes a space-separated list of strings; the order of strings
does not matter. Each string must match the unique `id` of a `<th>` element that
the cell is associated with.

This method gives your HTML table a more explicit definition of the position of
each cell, based on the headers for the column and the row it belongs to, kind 
of like a spreadsheet. For this to work well, your table should include both
column and row headers.

```html
<thead>
  <tr>
    <th></th>
    <th></th>
    <th id="clothes" colspan="3">Clothes</th>
  </tr>
  <tr>
    <th></th>
    <th></th>
    <th id="trousers" headers="clothes">Trousers</th>
    <th id="skirts" headers="clothes">Skirts</th>
    <th id="dresses" headers="clothes">Dresses</th>
  </tr>
</thead>
<tbody>
  <tr>
    <th id="belgium" rowspan="2">Belgium</th>
    <th id="antwerp" headers="belgium">Antwerp</th>
    <td headers="belgium antwerp clothes trousers">56</td>
    <td headers="belgium antwerp clothes skirts">22</td>
    <td headers="belgium antwerp clothes dresses">43</td>
  </tr>
  <tr>
    <th id="ghent" headers="belgium">Ghent</th>
    <td headers="belgium ghent clothes trousers">41</td>
    <td headers="belgium ghent clothes skirts">17</td>
    <td headers="belgium ghent clothes dresses">35</td>
  </tr>
</tbody>
```

Note: This method creates very precise assoiations between headers and data cells
but it uses __a lot__ more markup and does not leave any room for errors. The
`scope` approach is usually sufficient for most tables.
