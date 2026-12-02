HTML and debugging
==================

HTML is not compiled into a different form before parsing (it is _interpreted_,
not _compiled_). 

The way that browsers parse HTML is a lot more __permissive__ than how most
programming languages are parsed, which is both a good and a bad thing. HTML
itself doesn't suffer from syntax errors because browsers parse it permissively,
meaning that the page still displays even if there are syntax errors in the
source code. Browsers have built-in rules to state how to interpret incorrectly-
written HTML markup (often called __invalid__ or __badly-formed__ markup),
changing it automatically to some valid markup.

So why is this both good and bad? In some cases, the browser creates the 
intended result, but this is not always the case. You'll always get _something_
running, but the browser doesn't always get it right, which can cause problems.
It is better to write correct markup in the first place.

Note: HTML is parsed permissively because when the web was first created, it was
decided that getting content published was more important than making sure the
syntax was absolutely correct. The web would probably not be as popular as it is
today if it had been more strict from the very beginning.
