Embedding PDFs
==============

Apart from webpages, the other major use case of `<iframe>`, `<object>`, and
`<embed>` elements is to embed PDF documents.

All browsers today natively provide PDF renderers. These renderers already
sandbox any executable content, so embedding PDFs is generally safe by default.
If you use `<iframe>`, there's no need to provide the `sandbox` attribute; in
fact, adding `sandbox` may prevent the PDF viewer from working.

If your page needs a PDF preview, choose an element based on the features you
need:
  - The `<iframe>` element should be the top choice: it offers controls such as
    `loading="lazy"` and `referrerpolicy`.
  - Use `<object>` only if the resource may not render and fallback content is
    needed.
  - The `<embed>` element offers no advantage for a PDF preview.

If you use Content Security Policy, the `<iframe>` sources are controlled 
through `frame-src`, and `<object>` and `<embed>` sources through `object-src`.
As the `object-src` reference page says, you should generally keep `object-src
'none'`, in which case `<iframe>` is the only viable option.

```html
<object data="my-pdf.pdf" type="application/pdf" width="800" height="1200">
  <p>
    The PDF preview is unavailable.
    <a href="my-pdf.pdf">Open the PDF file.</a>
  </p>
</object>
```

PDFs were a necessary stepping stone between paper and digital, but they pose
many accessibility challenges and can be hard to read on small screens. They do
still tend to be popular in some circles, but it is much better to link to them
so they can be downloaded or read on a separate page, rather than embedding them
in a webpage.
