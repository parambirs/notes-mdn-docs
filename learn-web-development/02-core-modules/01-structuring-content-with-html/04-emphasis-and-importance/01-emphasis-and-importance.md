Emphasis and importance
=======================

In human language, we often emphasize certain words to alter the meaning of a
sentence, and we often want to mark certain words as important or different in
some way. HTML provides various semantic elements to allow us to mark up textual
content with such effects.

Emphasis
--------

When we want to add emphasis in spoken language, we _stress_ certain words, 
subtly altering the meaning of what we are saying. Similarly, in written 
language we tend to stress words by putting them in italics. For example, the
following two sentences have different meanings:

> I am glad you weren't late.
> I am _glad_ you weren't _late_.

The first sentence sounds genuinely relieved that the person wasn't late. In
contrast, the second one, with both words "glad" and "late" in italics, sounds
sarcastic or passive-aggressive, expressing annoyance that the person arrived a
bit late.

In HTML we use the `<em>` (emphasis) element to mark up such instances. As well
as making the document more interesting to read, these are recognized by screen
readers, which can be configured to speak them in a different tone of voice.
Browsers style this as italic by default, but you shouldn't use this tag purely
to get italic styling. To do that, you'd use a `<span>` element and some CSS, or
perhaps an `<i>` element.

```html
<p>I am <em>glad</em> you weren't <em>late</em>.</p>
```

Strong importance
-----------------

To emphasize important words, we tend to stress them in spoken language and
__bold__ them in written language. For example:

> This liquid is **highly toxic**.
> I am counting on you. **Do not** be late!

In HTML, we use the `<strong>` (strong importance) element to mark up such
instances. Again these are recognized by screen readers, which can be configured
to speak them in a different tone of voice. Browsers style this as bold text by 
default, but you shouldn't use this tag purely to get bold styling. To do that,
you'd use a `<span>` element and some CSS, or perhaps a `<b>` element.

```html
<p>This liquid is <strong>highly toxic</strong>.</p>

<p>I am counting on you. <strong>Do not</strong> be late!</p>
```

You can nest strong and emphasis inside one another if desired:
```html
<p>This liquid is <strong>highly toxic</strong> — if you drink it, <strong>you 
may <em>die</em></strong>.</p>
```
