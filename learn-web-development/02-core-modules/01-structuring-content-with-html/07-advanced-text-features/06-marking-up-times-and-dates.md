Marking up times and dates
==========================

HTML also provides the `<time>` element for marking up times and dates in a
machine-readable format. For example:
```html
<time datetime="2016-01-20">20 January 2016</time>
```

Why is this useful? There are many different ways that humans write down dates.
The above date could be written as:
- 20 January 2016
- 20th January 2016
- Jan 20 2016
- 20/01/16
- 01/20/16
- The 20th of next month
- 20e Janvier 2016
- 2016 年 1 月 20 日
- And so on.

But these different forms cannot be easily recognized by computers — what if you
wanted to automatically grab the dates of all events in a page and insert them
into a calendar? The `<time>` element allows you to attach an unambiguous,
machine-readable time/date for this purpose.

More examples:
```html
<!-- Standard simple date -->
<time datetime="2016-01-20">20 January 2016</time>
<!-- Just year and month -->
<time datetime="2016-01">January 2016</time>
<!-- Just month and day -->
<time datetime="01-20">20 January</time>
<!-- Just time, hours and minutes -->
<time datetime="19:30">19:30</time>
<!-- You can do seconds and milliseconds too! -->
<time datetime="19:30:01.856">19:30:01.856</time>
<!-- Date and time -->
<time datetime="2016-01-20T19:30">7.30pm, 20 January 2016</time>
<!-- Date and time with timezone offset -->
<time datetime="2016-01-20T19:30+01:00">
  7.30pm, 20 January 2016 is 8.30pm in France
</time>
<!-- Calling out a specific week number -->
<time datetime="2016-W04">The fourth week of 2016</time>
```