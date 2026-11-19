Link best practices
===================

Use clear link wording
----------------------

We need to make our links _accessible_ to all readers, regardless of their
current context and which tools they prefer. For example:
  
  - Screen reader users like jumping around from link to link on the page, and
    reading links out of context.
  - Search engines use link text to index target files, so it is a good idea to
    include keywords in your link text to effectively describe what is being
    linked to.
  - Visual readers skim over the page rather than reading every word, and their
    eyes will be drawn to page features that stand out, like links. They will
    find descriptive link text useful.

__Good__ link text: `Download Firefox`

```html
<p><a href="https://www.firefox.com/en-US/">Download Firefox</a></p>
```

__Bad__ link text: `Click here to download Firefox`

```html
<p>
  <a href="https://www.firefox.com/en-US/">Click here</a> to download Firefox
</p>
```

Other tips:

- Don't repeat the URL as part of the link text — URLs look ugly, and sound even
  uglier when a screen reader reads them out letter by letter.
- Don't say "link" to "links to" in the link text — it's just noise. Screen
  readers tell people there's a link. Visual users will also know there's a link,
  because links are generally styled in a different color and underlined (this
  convention generally shouldn't be broken, as users are used to it).
- Keep your link text as short as possible — this is helpful because screen
  readers need to interpret the entire link text.
- Minimize instances where multiple copies of the same text are linked to
  different places. This can cause problems for screen reader users, if there's
  a list of links out of context that are labeled "click here", "click here",
  "click here".

Linking to non-HTML resources — leave clear signposts
-----------------------------------------------------

When linking to a resource that will not be opened in the current page as a
"normal navigation", you should add clear wording to the link text about what is
going to happen.

For example, if you're downloading or streaming a resource, or if the link is
going to open a popup or perform some other potentially unexpected effect, this
should be stated in the text. This is important for users on low bandwidth
connections, who might want to avoid downloading assets of multiple megabytes.
It also helps to set up expectations for screen reader users, who may not be
aware of what's happening otherwise.

```html
<p>
  <a href="/large-report.pdf" download>
    Download the sales report (PDF, 10MB)
  </a>
</p>

<p>
  <a href="https://www.example.com/video-stream/" target="_blank">
    Watch the video (stream opens in separate tab, HD quality)
  </a>
</p>
```

Use the download attribute when linking to a download
-----------------------------------------------------

When you are linking to a resource that's to be downloaded rather than opened in
the browser, you can use the `download` attribute to provide a default save
filename:

```html
<a
  href="https://download.mozilla.org/?product=firefox-latest-ssl&os=win64&lang=en-US"
  download="firefox-latest-64bit-installer.exe">
  Download Latest Firefox for Windows (64-bit) (English, US)
</a>
```

When to open links in a new tab
-------------------------------

Links by default open in the same tab as the page they are on, which allows the
user to navigate back to the previous page using the browser's back button.
However, many sites choose to open certain links, especially external links, in
a new tab. This is done by setting the `target` attribute to `"_blank"`.

```html
Firefox is developed by the
<a href="https://www.mozilla.org/en-US/" target="_blank">Mozilla Foundation</a>.
```

Whether or not to open links in a new tab should be a conscious decision, based
on user experience design considerations. Here are some things to think about:
  - Opening links in a new tab presents the two documents simultaneously, which
    is useful for a "parallel" navigation experience. On the other hand, links
    that open in the same tab are more like a continuation of the current page.
  - Opening links in a new tab can be disorienting for users who are accustomed
    to using the back button.
  - Even when links are opened in the same tab by default, users can still choose
    to open them in a new tab, using keyboard shortcuts or context menu options.
    On the other hand, links that open in a new tab are hard to open in the same
    tab.
  - Screen reader users may be confused by links that open in a new tab, as they
    may not realize that the new tab has opened, and they may lose context about
    their location on the page.

A common approach is to open external links in new tabs and internal links in the
same tab. Some designers prefer to open all links in the same tab. If you do open
links in new tabs, then it is recommended that you provide cues for these links,
such as an icon next to the link text.
