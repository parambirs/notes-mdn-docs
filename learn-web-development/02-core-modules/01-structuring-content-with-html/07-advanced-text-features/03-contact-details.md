Marking up contact details
==========================

HTML has an element for marking up contact details — `<address>`. This wraps
around your contact details, for example:
```html
<address>Chris Mills, Manchester, The Grim North, UK</address>
```

It could also include more complex markup, and other forms of contact 
information, for example:
```html
<address>
  <p>
    Chris Mills<br />
    Manchester<br />
    The Grim North<br />
    UK
  </p>

  <ul>
    <li>Tel: 01234 567 890</li>
    <li>Email: me@grim-north.co.uk</li>
  </ul>
</address>
```

Note that something like this would also be OK, if the linked page contained the
contact information:

```html
<address>
  Page written by <a href="../authors/chris-mills/">Chris Mills</a>.
</address>
```

Note: The `<address>` element should only be used to provide contact information
for the document contained by the nearest `<article>` or `<body>` element. It
would be correct to use it in the footer of a site to include the contact
information of the entire site, or inside an article for the contact details of
the author, but not to mark up a list of addresses unrelated to the content of
that page.
