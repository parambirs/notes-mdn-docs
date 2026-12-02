Adding a caption to your table with `<caption>`
===============================================

You can give your table a caption by putting it inside a `<caption>` element and
nesting that inside the `<table>` element. You should put it just below the 
opening `<table>` tag.

```html
<table>
    <caption>
        Dinosaurs in the Jurassic period
    </caption>
    <!-- ... -->
</table>
```

The caption is meant to contain a description of the table contents. This is 
useful for all readers wishing to get a quick idea of whether the table is
useful to them as they scan the page, but particularly for blind users. Rather
than have a screen reader read out the contents of many cells just to find out
what the table is about, the user can rely on a caption and then decide whether
or not to read the table in greater detail.

Note: The `summary` attribute can also be used on the `<table>` element to 
provide a description — this is also read out by screen readers. We'd recommend
usign the `<caption>` element instead, however, as `summary` is deprecated and
can't be read by sighted users (it doesn't appear on the page).
