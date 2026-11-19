Setting the primary language of the document
============================================

You can (and really should) set the language of your page. This can be done by
adding the lang attribute to the opening HTML tag:
```html
<html lang="en-US">
    ...
</html>
```

This is useful in many ways. Your HTML document will be indexed more effectively
by search engines if its language is set (allowing it to appear correctly in
language-specific results, for example), and it is useful to people with visual
impairments using screen readers (for example, the word "six" exists in both
French and English, but is pronounced differently).

You can also set subsections of your document to be recognized as different
languages:
```html
<p>Japanese example: <span lang="ja">ご飯が熱い。</span>.</p>
```

These codes are defined by the ISO-639-1 standard.
