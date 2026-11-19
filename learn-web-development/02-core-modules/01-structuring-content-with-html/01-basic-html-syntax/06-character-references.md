Character references: including special characters in HTML
==========================================================

In HTML, the characters `<`, `>`, `"`, `'`, and `&` are special characters. They
are parts of the HTML syntax itself. So how do you include these special
characters in your text?

You do this with character references. These are special codes that represent
characters, to be used in these exact circumstances. Each character reference
starts with an ampersand (&), and ends with a semicolon (;).

Literal character   Character reference equivalent
-----------------   ------------------------------
<                   `&lt;`
>                   `&gt;`
"                   `&quot;`
'                   `&apos;`
&                   `&amp;`

```html
<p>In HTML, you define a paragraph using the &lt;p&gt; element.</p>
```

Note: You don't need to use entity references for any other symbols, as modern
browsers will handle the actual symbols just fine as long as your HTML's 
character encoding is set to UTF-8.
