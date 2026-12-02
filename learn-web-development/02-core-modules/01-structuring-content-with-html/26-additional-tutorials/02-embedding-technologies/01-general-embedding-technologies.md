General embedding technologies
==============================

There are elements that allow you to embed a wide variety of content types into
your webpages: the `<iframe>`, `<embed>` and `<object>` elements. These elements
allow you to embed external resources such as other web pages and PDF files.

A short history of embedding
----------------------------

A long time ago on the Web, it was popular to use frames to create websites —
small parts of a website stored in individual HTML pages. These were embedded in
a master document called a frameset, which allowed you to specify the area on
the screen that each frame filled, rather like sizing the columns and rows of a
table. These were considered cool in the mid to late 90s, and there was evidence
that having a webpage split up into smaller chunks like this was better for
download speeds — especially noticeable with network connections being so slow
back then. They did however have many problems, which far outweighed any 
positives as network speeds got faster, so you don't see them being used 
anymore.

A little while later (late 90s, early 2000s), plugin technologies became very
popular, such as Java Applets and Flash — these allowed web developers to embed
rich content into webpages such as videos and animations, which just weren't
available through HTML alone. Embedding these technologies was achieved through
elements like `<object>`, and the lesser-used `<embed>`. They have since fallen
out of fashion due to many problems, including accessibility, security, file 
size, and more. These days major browsers have stopped supporting plugins such
as Flash.

Finally, the `<iframe>` element appeared (along with other ways of embedding
content, such as `<canvas>`, `<video>`, etc.) This provides a way to embed an
entire web document inside another one, as if it were an `<img>` or other such
element, and is used regularly today.
