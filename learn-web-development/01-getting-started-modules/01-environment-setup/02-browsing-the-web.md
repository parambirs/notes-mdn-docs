Browsing the web
================


The difference between web page, website, web server, and search engine
-----------------------------------------------------------------------

__Web page__

A document that can be displayed in a web browser. These are also often called
just "pages". Such documents are written in the HTML language. A web page can
embed a variety of different types of resources such as:
- _Style information_ — controlling a page's look-and-feel.
- _Scripts_ — which add interactivity to the page.
- _Media_ — images, sounds, and videos.

All web pages can each be found at a unique location (web address, also called a
URL).

__Website__

A collection of web pages grouped together into a single resource, with links
connecting them together that share a unique domain name. Often called a "site".
Each web page of a given website provides explicit links — most of the time in
the form of clickable portions of text — that allow the user to move from one
page of the website to another.

Note: It is also possible to have a single-page app: a website that consists of
a single web page that is dynamically updated with new content when needed. If
this is the case, the web address might not change as different pages are viewed.

__Web server__

A _web server_ is a computer hosting one or more _websites_ on the Internet.
"Hosting" means that all the _web pages_ and their associated files are available
on that computer. The _web server_ will send web page files it is hosting to a
user's browser when they attempt to load it.

__Web service__

A software that responds to requests over the Internet to perform a function or
provide data. A web service is typically backed by a web server, and may provide
web pages for users to interact with. Many websites are also web services, though
some websites (such as MDN) consist of static content only. Examples of web
services would be something that resizes images, provides a weather report, or
handles user login.

__Search engine__

A web service that helps you find other web pages, such as Google or DuckDuckGo.

---

Let's look at an analogy - a public library. Let's compare it with the web:
- The library is like a web server. It has several sections, which is similar to
  a web server hosting multiple websites.
- The different sections (science, math, history, etc.) in the library are like
  websites. Each section is like a unique website (two sections do not contain
  the same books).
- The books in each section are like web pages. One website may have several web
  pages, for example, the Science section (the website) will have books on heat,
  sound, thermodynamics, human biology, etc.
- The search index is like the search engine. Each book has its own unique 
  location in the library which is specified by the catalog number.


How the web works: the basics
-----------------------------

When you access the web, quite a lot happens between your first interaction (for
example, typing a web address URL) into a browser and pressing `Enter`/`Return`
and the result of your action being presented to you (for example, the website
appearing in your web browser):

1. The web browser requests the resource (for example, a web page, some data, or
   an image or video) you want to access from the web server it is stored on. 
   Such requests (and the resulting responses) are made using a technology called
   HTTP (HyperText Transfer Protocol), which uses a language of verbs (such as
   `GET`) to describe what should happen.
2. If the request is successful, the web server sends an HTTP response back to 
   the web browser containing the requested resource.
3. In some cases, the requested resource will then fire off more HTTP requests,
   (these might be for files to embed such as images, style information, scripts,
   and so on) which will result in more responses.
4. When all of the resources have been requested, the web browser parses and
   renders them as required, before displaying the result to the user.
   




