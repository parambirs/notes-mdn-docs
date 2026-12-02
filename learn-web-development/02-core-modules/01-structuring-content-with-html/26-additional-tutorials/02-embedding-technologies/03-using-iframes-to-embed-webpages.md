Using iframes to embed webpages
===============================

`<iframe>` elements are designed to allow you to embed other web documents into
the current document. This is great for incorporating third-party content into
your website that you might not have direct control over and don't want to have
to implement your own version of — such as video from online video providers,
commenting systems like Disqus, maps from online map providers, advertising
banners, etc. 

There are some security concerns to be aware of. Say you wanted to include the
MDN glossary on one of your web pages using the `<iframe>` element, you might
try something like the following and be surprised to see an error message 
instead of the glossary page: 

```html
<iframe 
  src="https://developer.mozilla.org/en-us/docs/Glossary"
  width="100%"
  height="500"
  allowfullscreen
  sandbox>    
</iframe>
```

```css
iframe {
  border: none;
}
```

The example includes the bare essentials needed to use an `<iframe>`:

- `border: none`
  If used, the `<iframe>` is displayed without a surrounding border. Otherwise,
  by default, browsers display the `<iframe>` with a surrounding border (which
  is generally undesirable).

- `allowfullscreen`
  If set, the `<iframe>` is able to be placed in fullscreen mode using the
  Fullscreen API.

- `src`
  This attribute, as with `<video>`/`<img>`, contains a path pointing to the
  URL of the document to be embedded.

- `width` and `height`
  These attributes specify the width and height you want the iframe to be.

- `sandbox`
  This attribute, which works in slightly more modern browsers than the rest of
  the `<iframe>` features requests heightened security settings.

Note: In order to improve speed, it's a good idea to set the iframe's `src`
attribute with JavaScript after the main content is done with loading. This 
makes your page usable sooner and decreases your official page load time (an
important SEO metric).

Security concerns
-----------------

If you have a look at your browser's console, you'll see an error message like
the following:
```
Refused to display 'https://developer.mozilla.org/' in a frame because it set 'X-Frame-Options' to 'deny'.
```

This is because the developers that built MDN have included a setting on the
server that serves the website pages to disallow them from being embedded inside
`<iframe>`s. This makes sense — an entire MDN page doesn't really make sense to
be embedded in other pages unless you want to do something like embed them on 
your site and claim them as your own — or attempt to steal data via clickjacking.
Plus if everybody started to do this, all the additional bandwidth would start
to cost Mozilla a lot of money.

Browser makers and Web developers have learned the hard way that iframes are a 
common target (official term: attack vector) for bad people on the Web (often
termed hackers, or more accurately, crackers) to attack if they are trying to
maliciously modify your webpage, or trick people into doing something they don't
want to do, such as reveal sensitive information like usernames and passwords.
Because of this, spec engineers and browser developers have developed various
security mechanisms for making `<iframe>`s more secure.

Note: Clickjacking is one kind of common iframe attack where hackers embed an
invisible iframe into your document (or embed your document into their own
malicious website) and use it to capture users' interactions. This is a common
way to mislead users or steal sensitive data.

Only embed when necessary
-------------------------

Sometimes it makes sense to embed third-party content — like youtube videos and
maps — but you can save yourself a lot of headaches if you only embed third-party
content when completely necessary. A good rule for web security is "_You can 
never be too cautious. If you made it, double-check it anyway. If someone else
made it, assume it's dangerous until proven otherwise._"

Besides security, you should also be aware of intellectual property issues. Most
content is copyrighted, offline and online, even content you might not expect (
for example, most images on Wikimedia Commons). Never display content on your
webpage unless you own it or the owners have given you written, unequivocal
permission. Penalties for copyright infringement are severe. Again, you can never
be too cautious.

If the content is licensed, you must obey the license terms. For example, the
content on MDN is licensed under CC-BY-SA. That means, you must credit us
properly when you quote our content, even if you make substantial changes.

Use HTTPS
---------

HTTPS is the encrypted version of HTTP, which reduces the chance that content
has been read or tampered with in transit.

HTTPS-enabling your site requires a security certificate to be installed. Most
hosting providers offer HTTPS by default, so you don't need to set up a 
certificate yourself.

If you _do_ need to set up HTTPS support for your site on your own, "Let's 
Encrypt" provides tools and instructions you can use for automatically creating
and installing the necessary certificate.

Always use the `sandbox` attribute
----------------------------------

You want to give attackers as little power as you can to do bad things on your
website, therefore you should give embedded content _only the permissions needed
for doing its job_. Of course, this applies to your own content, too. A container
for code where it can be used appropriately — or for testing — but can't cause
any harm to the rest of the codebase (either accidental or malicious) is called
a sandbox.

Content that's not sandboxed may be able to execute JavaScript, submit forms,
trigger popup windows, etc. By default, you should impose all available 
restrictions by using the `sandbox` attribute with no parameters.

If absolutely required, you can add permissions back one by one (inside the
`sandbox=""` attribute value). One important note is that you should _never_
add both `allow-scripts` and `allow-same-origin` to your `sandbox` attribute 
when the embedded content has the same origin as the embedding page — in that
case, the embedded content could use JavaScript to remove the attribute and
reload itself to turn off sandboxing altogether.

Note: Sandboxing provides no protection if attackers can fool people into 
visiting malicious content directly (outside an `iframe`). If there's any chance
that certain content may be malicious (e.g., user-generated content), please
serve it from a different domain to your main site.

Configure CSP directives
------------------------

CSP stands for content security policy and provides a set of HTTP Headers 
(metadata sent along with your web pages when they are served from a web server)
designed to improve the security of your HTML document. When it comes to 
securing `<iframe>`s, you can _configure your server to send an appropriate
X-Frame-Options header_. This can prevent other websites from embedding your
content in their web pages (which would enable clickjacking and a host of other
attacks), which is exactly what the MDN developers have done, as we saw earlier
on. 
