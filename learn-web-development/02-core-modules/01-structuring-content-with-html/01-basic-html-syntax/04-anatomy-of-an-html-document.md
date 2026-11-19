Anatomy of an HTML document
===========================

The following example is a very simple complete webpage:
```html
<!doctype html>
<html lang="en-US">
  <head>
    <meta charset="utf-8" />
    <title>My test page</title>
  </head>
  <body>
    <p>This is my page</p>
  </body>
</html>
```

The parts of this example are as follows:
1. `<!doctype html>`: The doctype. When HTML was young (1991-1992), doctypes 
   were meant to act as links to a set of rules that the HTML page had to follow
   to be considered good HTML. Doctypes used to look something like this:
   ```html
   <!doctype html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
   ```
   In modern times, the doctype is a historical artifact that needs to be
   included for everything else to work correctly. `<!doctype html>` is the
   shortest string of characters that counts as a valid doctype, and it should
   be included at the top of all webpages. That is all you need to know!
2. `<html></html>`: The `<html>` element. This element wraps all the content on
   the page. It is sometimes known as the root element. 
3. `<head></head>`: The `<head>` element. This element acts as a container for
   information about the page that _isn't_ part of the content that users will
   see. This can include keywords and a page description to be shown in search
   results, CSS to style content, character set declarations, and more.
4. `<meta charset="utf-8">`: A `<meta>` element. This element represents metadata
   that describes the page. The `charset` attribute specifies the character
   encoding your document will use. UTF-8 includes most characters from the vast
   majority of human written languages, which means the page will be able to 
   display different languages successfully. 
5. `<title></title>`: The `<title>` element. This sets the title of the page, 
   which is the title that appears in the browser tab the page is loaded in. The
   page title is also used to describe the page when it is bookmarked. 
6. `<body></body>`: The `<body>` element. This contains _all_ the content that
   displays on the page, including text, images, videos, games, playable audio
   tracks, and so on.

