Metadata: the `<meta>` element
==============================

Metadata is data that describes data, and HTML has an "official" way of adding
metadata to a document — the `<meta>` element. 


Specifying your document's character encoding
---------------------------------------------

```html
<meta charset="utf-8" />
```

This element specifies the document's character encoding — the character set 
that the document is permitted to use. `utf-8` is a universal character set that
includes pretty much any character from any human language. This means that your
web page will be able to handle displaying any language; it's therefore a good
idea to set this on every web page you create! 

If you set your character encoding to `ISO-8859-1`, for example (the character
set for the Latin alphabet), your page rendering may appear all messed up if 
your page contained both English and Japanese content.

Note: Some browsers (like Chrome) automatically fix incorrect encodings, so 
depending on what browser you use, you may not see this problem. You should 
still set an encoding of `utf-8` on your page anyway to avoid any potential
problems in other browsers.


Adding an author and description
--------------------------------

Many `<meta>` elements include `name` and `content` attributes:
  - `name` specifies the type of meta element it is; what type of information it
    contains.
  - `content` specifies the actual meta content.

Two such meta elements that are useful to include on your page define the author
of the page, and provide a concise description of the page:
```html
<meta name="author" content="Chris Mills" />
<meta 
  name="description"
  content="The MDN Web Docs Learning Area aims to provide complete beginners to the Web with all they need to know to get started with developing websites and applications." />
```

Specifying a description that includes keywords relating to the content of your
page is useful as it has the potential to make your page appear higher in
relevant searches performed in search engines (such activities are termed Search
Engine Optimization, or SEO).

The description is also used on search engine result pages.

Note: Many `<meta>` features just aren't used anymore. For example, the keyword
`<meta>` element (`<meta name="keywords" content="fill, in, your, keywords">`) —
which is supposed to provide keywords for search engines to determine the 
relevance of that page for different search terms — is ignored by search engines,
because spammers were just filling the keyword list with hundreds of keywords,
biasing results.


Other types of metadata
-----------------------

Many of the metadata features you'll see on websites are proprietary creations
designed to provide certain sites (such as social networking sites) with 
specific information they can use.

For example, Open Graph Data is a metadata protocol that Facebook invented to
provide richer metadata for websites.

```html
<meta
  property="og:image"
  content="https://developer.mozilla.org/mdn-social-share.png" />
<meta
  property="og:description"
  content="The Mozilla Developer Network (MDN) provides information about Open Web technologies including HTML, CSS, and APIs for both websites and HTML Apps." />
<meta property="og:title" content="Mozilla Developer Network" />
```

One effect of this is that when you link to MDN Web Docs on Facebook, the link
appears along with an image and description: a richer experience for users.
