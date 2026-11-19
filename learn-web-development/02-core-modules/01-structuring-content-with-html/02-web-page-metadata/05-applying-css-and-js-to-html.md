Applying CSS and JavaScript to HTML
===================================

Just about all websites you'll use in the modern day will employ CSS to make
them look cool, and JavaScript to power interactive functionality, such as video
players, maps, games, and more. These are most commonly applied to a web page
using the `<link>` element and the `<script>` element, respectively.

- The `<link>` element should always go inside the head of your document. This
  takes two attributes, `rel="stylesheet"`, which indicates that it is the
  document's stylesheet, and `href`, which contains the path to the stylesheet
  file:
  ```html
  <link rel="stylesheet" href="my-css-file.css" />
  ```

- The `<script>` element should also go into the head, and should include a `src`
  attribute containing the path to the JavaScript you want to load, and `defer`
  (a boolean attribute), which instructs the browser to load the JavaScript
  after the page has finished parsing the HTML. The `defer` attribute is useful
  as it guarantees the HTML is all loaded before the JavaScript runs so that you
  don't get errors due to JavaScript trying to access an HTML element that 
  doesn't exist on the page yet. This is the most reliable way to handle loading
  JavaScript on your page for modern browsers.
  ```html
  <script src="my-js-file.js" defer></script>
  ```

Note: The `<script>` element may look like a void element, but it's not, and so
needs a closing tag. Instead of pointing to an external script file, you can
also choose to put your script inside the `<script>` element.
