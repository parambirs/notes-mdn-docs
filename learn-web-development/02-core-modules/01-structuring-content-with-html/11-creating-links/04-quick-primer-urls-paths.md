A quick primer on URLs and paths
================================

Link targets are URLs. A URL, or Uniform Resource Locator, is a string of text 
that defines where something is located on the Web. For example, Mozilla's
English homepage is located at `https://www.mozilla.org/en-US/`.

A web server receives requests for URLs and responds with the appropriate 
resource. Most resources are stored as files on the server's file system, so the
URLs for these resources often resemble file paths.

Let's look at an example server directory structure:

![simple-directory.png](simple-directory.png)

The __root__ of this directory structure is called `creating-hyperlinks`. When
working locally with a website, you'll have one directory that contains the
entire site. Inside the root, we have an `index.html` file and a `contacts.html`.
In a real website, `index.html` would be our home page or landing page (a web
page that serves as the entry point for a website or a particular section of a
website).

There are also two directories inside our root — `pdfs` and `projects`. These
each have a single file inside them — a PDF and an `index.html` file, respectively.
Note that you can have multiple `index.html` files in one project, as long as
they're in different filesystem locations. 

Let's look at some examples of links between some different files in this
directory structure to demonstrate different path types.

Same directory
--------------

If you want to include a hyperlink inside the top level `index.html` pointing to
`contacts.html`, you can specify the path as just the filename that you want to
link to, because it's in the same directory as the current file.

```html
<p>
  Want to contact a specific staff member? Find details on our
  <a href="contacts.html">contacts page</a>.
</p>
```

You can also start a path to a file inside the same directory using a single dot
followed by a slash: `./`. Some people like to include the `./` because they feel
it provides more clarity:

```html
<p>
  Want to contact a specific staff member? Find details on our
  <a href="./contacts.html">contacts page</a>.
</p>
```

Moving down into subdirectories
-------------------------------

If you want to include a hyperlink inside the top level `index.html` pointing to
`projects/index.html`, you need to go down into the `projects` directory before
indicating the file you want to link to. The URL you can use is `projects/index.html`:

```html
<p>Visit my <a href="projects/index.html">project homepage</a>.</p>
```

Moving back up into parent directories
--------------------------------------

If you want to include a hyperlink inside `projects/index.html` pointing to
`pdfs/project-brief.pdf`, you have to go up a directory level, then back down
into the `pdfs` directory. To go up a directory, you use two dots — `..` — so
the URL is `../pdfs/project-brief.pdf`:

```html
<p>A link to my <a href="../pdfs/project-brief.pdf">project brief</a>.</p>
```

Note: You can combine multiple instances of these features into complex paths,
if needed, for example: `../../../complex/path/to/my/file.html`.

Linking relative to the root directory
--------------------------------------

A single slash at the start of the path indicates that the path starts in the
root directory of the site. For example, the previous link inside 
`projects/index.html` could be rewritten as:

```html
<p>A link to my <a href="/pdfs/project-brief.pdf">project brief</a>.</p>
```

Two terms you'll come across on the web are __absolute path__ and __relative
path__.
- Absolute path: Points to a location defined by its absolute location in your
  site (or elsewhere on the web). For example, `/pdfs/project-brief.pdf`.
- Relative path: Points to a location that is _relative_ to the file you are
  linking from. For example, `projects/index.html`.

These terms are not always used consistently. For example, `/pdfs/project-brief.pdf`
is absolute with respect to the current file's location, but relative to the
domain name. A URL that includes the full domain name, such as `https://example.com/
pdfs/project-brief.pdf`, is absolute with respect to the entire web.

Linking with full URLs
----------------------

You can specify a full URL as your path, which will always point to the same
location on the web, no matter where it's used:

```html
<a href="https://www.example.com/projects/">projects</a>
```

Internal and external links
---------------------------

When a link points to a resource on _your_ site, it is referred to as an 
__internal link__. When a link points to a resource on a _different_ site, it is
called an __external link__.

When specifying an external link, you always have to include the full URL as the
path:
```html
<a href="https://www.some-other-site.com">projects</a>
```

When specifying an internal link, you can use a relative or absolute path, or a
full URL:
```html
<a href="https://www.example.com/projects/">projects</a>

<a href="projects">projects</a>
```

We recommend the latter without the full domain name, because of portability.

Document fragments
------------------

It's possible to link to a specific part of an HTML document, known as a
__document fragment__, rather than just to the top of the document. Elements
with an `id` attribute in the document automatically create a document fragment
that can be linked to.

The most typical use case is linking to a specific heading:
```html
<h2 id="mailing_address">Mailing address</h2>
```

To link to that specific `id`, you include it at the end of the path, preceded
by a hash/pound symbol (`#`):
```html
<p>
  Want to write us a letter? Use our
  <a href="contacts.html#mailing_address">mailing address</a>.
</p>
```

You can even use the document fragment reference on its own to link to _another
part of the current document_:
```html
<p>
  The <a href="#mailing_address">company mailing address</a> can be found at the
  bottom of this page.
</p>
```

How do URLs translate into file paths?
--------------------------------------

All the link targets we've seen so far are URLs, which get processed by a web
server to find the relevant resource. __No web content can directly see the
server's file system.__

The server example we've looked at so far creates a static website. The server
just takes the pathname part of the URL and directly looks for the corresponding
file in its filesystem.

Note: Many servers generate content for a URL on-the-fly rather than retrieving
it from a static file. If you use a web framework, your source code directory
may also be very different from what gets deployed to the server. When working
with your own website, you need to understand your build tools and server setup
to know how URLs get mapped to your source files.

The default `index.html` page
-----------------------------

When referencing an `index.html` file, you generally don't need to include the
`index.html` in the URL/path, because web servers look for a default landing
page called `index.html` when a filename isn't specified.

Looking at our `projects/index.html` path example, would just write the URL as
`https://www.example.com/projects/` and it would still get us to the right place.

Note: The trailing slash (`/`) at the end of the URL is important. Different web
servers handle a URL like `https://www.example.com/projects` differently — some
automatically redirect to the URL with a trailing slash, while some serve the
same `index.html` without redirecting. The latter behavior can break relative
links.
