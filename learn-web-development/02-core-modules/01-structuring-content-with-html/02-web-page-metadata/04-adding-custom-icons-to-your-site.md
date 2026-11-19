Adding custom icons to your site
================================

To further enrich your site design, you can add references to custom icons in
your metadata, and these will be displayed in certain contexts. The most 
commonly used of these is the __favicon__ (short for "favorites icon", referring
to its use in the "favorites" or "bookmarks" lists in browsers). It's a 16-pixel
square icon. You may see (depending on the browser) favicons displayed in the
browser tab containing each open page, and next to bookmarked pages in the
bookmarks panel.

A favicon can be added to your page by:
  1. Saving it in a supported format such as `.ico`, `.gif`, or `.png` somewhere
     inside your website folder structure.
  2. Adding a `<link>` element into your HTML's `<head>` block, which references
     the path to the favicon file:
     ```html
     <link rel="icon" type="image/x-icon" href="/favicon.ico" />
     ```

Note: In this example, the path to the favicon file starts with `/`, which means
"look for the file in the top-level (or root) directory of your site". This may
be in a different place in the source code, depending on what system you are
using to create your site: web frameworks usually reserve a special folder for
files in the site root, such as `static` or `public`.

Most browsers and software applications these days automatically use a 
`favicon.ico` file found at the site root as a favicon, so many sites don't even
bother to include the `<link>` element. An explicit element is still useful in
case you want to locate your favicon file somewhere else.

You may also want to include different icons for different contexts:
```html
<link rel="icon" href="/favicon-48x48.[some hex hash].png" />
<link rel="apple-touch-icon" href="/apple-touch-icon.[some hex hash].png" />
```

This is a way to make the site show an icon when saved to an Apple device's
home screen. You may even want to provide different icons for different devices,
to ensure that the icon looks good on all devices:
```html
<!-- iPad Pro with high-resolution Retina display: -->
<link
  rel="apple-touch-icon"
  sizes="167x167"
  href="/apple-touch-icon-167x167.png" />
<!-- 3x resolution iPhone: -->
<link
  rel="apple-touch-icon"
  sizes="180x180"
  href="/apple-touch-icon-180x180.png" />
<!-- non-Retina iPad, iPad mini, etc.: -->
<link
  rel="apple-touch-icon"
  sizes="152x152"
  href="/apple-touch-icon-152x152.png" />
<!-- 2x resolution iPhone and other devices: -->
<link rel="apple-touch-icon" href="/apple-touch-icon-120x120.png" />
<!-- basic favicon -->
<link rel="icon" href="/favicon.ico" />
```
