The web standards model
=======================


Brief history of the web
------------------------

In the late 1960s, the US military developed a communication network called
ARPANET. This can be considered a forerunner of the internet, as it worked on
packet switching, and featured the first implementation of the TCP/IP protocol
suite. These two technologies form the basis of the infrastructure that the
internet is built on.

In 1980, Tim Berners-Lee (often referred to as TimBL) wrote a notebook program
called ENQUIRE, which featured the concept of links between different nodes.

In 1989, TimBL wrote Information Management: A Proposal and HyperText at CERN;
these two publications together provided the background for how the web would
work. 

By 1990-91, TimBL had created all the things needed to run the first version of
the World Wide Web (generally referred to as the web) — HTTP, HTML, the first
web browser, which was called WorldWideWeb, a web server, and some web pages to
look at.

In 1994, TimBL founded the World Wide Web Consortium (W3C), an organization that
brings together representatives from many different companies to work together 
on the creation of web technologies. The W3C worked on standardizing and 
improving HTML and HTTP, and creating new technologies such as CSS and 
JavaScript.

Note: People sometimes use "the web" and "the internet" interchangeably, but 
they are different things. The internet is the infrastructure that enables
information to be transported around the world between different servers and
clients, whereas the web is a system built on top of the internet. The web
defines types of information (content and code) that are transported via the
internet and communications protocols to manage that transport.


Web standards
-------------

Web standards are the technologies we use to build websites. 

**Standards bodies and processes**

The W3C is the best known web standards body, but there are others. For example:
- WHATWG maintains the HTML Living Standard, which describes exactly how HTML
  (all the HTML elements, and their associated APIs, and other surrounding
  technologies) should be implemented.
- TC39 and ECMA specify and publish the standard for ECMAScript, which modern
  JavaScript is based on.
- Khronos publish technologies for 3D graphics, such as WebGL.


Web standards key principles
----------------------------

The key principles of the web are as follows:
- Open to contribute and use, and therefore not patent-encumbered or controlled
  by a single private entity.
- Accessible and interoperable.
- They don't break the web.

**"Open" standards**

One of the key aspects of web standards, which TimBL and the W3C agreed on from
the start, is that the web (and web technologies) should be open. This means 
they are free to both contribute to and use, and not encumbered by patents/
licensing. 

Because web technologies are created openly, in collaboration between many
different companies, it means that no one company gets to control them, which is
a really good thing.

**Accessible and interoperable**

The web and web browsers are fundamentally designed so that web content is
accessible to people with disabilities. This means that, for example:
- People who are unable to use a mouse or pointing device can use the keyboard
  to navigate the web.
- People who are visually impaired can magnify content, or use a program called
  a screen reader to read content out to them and describe controls in a way
  that makes sense.

In addition, web technologies are intended to be interoperable. Because web
technologies are implemented according to published standards, browsers should
provide the same rendered output for a given input (for example, HTML, CSS, or
JS code) — in other words, a website should work consistently across multiple
browsers.

**Don't break the web**

The idea behind this is that any new web technology should be backwards 
compatible with what went before it, so existing websites will continue to work
in the same way as they did before.


Overview of modern web technologies
-----------------------------------

**HTML, CSS, and JavaScript**

These are the main three technologies you'll use to build a website:
- HyperText Markup Language, or HTML, is a markup language consisting of
  different elements you can wrap (mark up) content in to give it meaning 
  (semantics) and structure. 
- Cascading Style Sheets (CSS) is a rule-based language used to apply styles to
  your HTML — for example, setting text and background colors, adding borders,
  animating things, or laying out a page in a certain way. 
- JavaScript is the programming language we use to add interactivity to websites,
  from dynamic style switching, to fetching updates from the server, right 
  through to complex 3D graphics.

**Other web technologies**

There are other technologies used on the web, for example:
- HTTP for communicating between clients and servers.
- SVG for creating and manipulating vector graphics.
- MathML for describing mathematical formulae.


Tools
-----

You'll come across various tools that can be used to make your work easier or
more efficient. Examples include:
- Developer tools inside modern browsers that can be used to debug your code.
- Testing tools that can be used to run tests to show whether your code is
  behaving as you intended it to.
- Frameworks and libraries built on top of JavaScript that allow you to build
  certain types of website much more quickly and effectively.
- So-called Linters and formatters, which take a set of rules for coding style,
  look at your code, and update your code to follow those rules (e.g. Prettier).


Server-side languages and frameworks
------------------------------------

HTML, CSS, and JavaScript are front-end (or client-side) languages, which means
they are run by the browser to produce a website front-end that your users can
use.

There is another class of languages called back-end (or server-side) languages,
meaning that they are run on the server before the result is then sent to the
browser to be displayed. 

Example server-side frameworks and languages include ASP.NET (C#), Django 
(Python), Laravel (PHP), and Next.js (JavaScript).

These technologies are not considered to be "web standards" — they are developed
by organizations outside the web standards processes of organizations such as
the W3C.


Static versus dynamic
---------------------

- A plain HTML file is stored on the server. When requested, it is delivered to
  the client, unchanged, and rendered by the browser. Because it does not change,
  it is referred to as "static".
- Server-side code (such as Python) generates HTML content that varies depending
  on what data is passed to it, and then returns that HTML to the client. It is
  therefore referred to as "dynamic". For example, the same weather forecast 
  page can show different data depending on whether the weather is sunny or 
  rainy, what location the user is in, etc.

There is often a bit of overlap between the concepts of static and dynamic code.
Server-side languages usually define HTML structures inside a template file, 
which tend to be mostly static HTML with some special dynamic sections included
that change depending on what data needs to be inserted.


Web best practices
------------------

When doing web development, the main cause of uncertainty comes from the fact
that you don't know what combination of technology each user will use to view
your website:
- User 1 might be looking at it on an iPhone, with a small, narrow screen.
- User 2 might be looking at it on a Windows laptop with a widescreen monitor
  attached to it.
- User 3 might be visually impaired, and using a screen reader to read and
  interact with the web page.
- User 4 might be using a really old desktop machine that can't run modern
  browsers.

Because you don't know exactly what your users will use, you need to design
defensively — make your website as flexible as possible, so that all of the
above users can make use of it, even if they might not all get the same 
experience.

__Progressive enhancement__
    Creating a minimal experience that provides the essential functionality to
    all users, and layering on a better experience and other enhancements in
    browsers that can support them. Consider examples like cutting down on
    decoration to make a mobile experience smoother and save on data or providing
    a lighter, low-bandwidth experience for users who pay by the megabyte or have
    metered connections.

__Cross-browser compatibility__
    Trying to make sure your webpage works across as many devices as possible.
    This includes using technologies that all the browsers support, delivering
    better experiences to browsers that can handle them (progressive enhancement),
    and/or writing code so that it falls back to a simpler but still usable
    experience in older browsers (termed graceful degradation). It also requires
    testing to see if anything fails in certain browsers, and then more work to
    fix those failures.

__Separating the layers__
    Putting your content (HTML), styling (CSS), and behavior (JavaScript) in
    different code files, rather than lumping them all together in the same
    place. In reality, the separation is not always clear. It is an ideal to aim
    for where possible, rather than an absolute.

__Responsive web design__
    Making your functionality and layouts flexible so they can automatically
    adapt to different browsers. An example is a website that is laid out one
    way in a widescreen browser on the desktop, but displays as a more compact,
    single-column layout on mobile phone browsers. 

__Performance__
    Getting websites to load as quickly as possible, but also making them 
    intuitive and easy to use so that users don't get frustrated.

__Internationalization__
    Making websites usable by people from different cultures, who speak different
    languages to your own. There are technical considerations here (such as
    altering your layout so that it still works OK for right-to-left or top-to-
    bottom languages), and human ones (such as using simple, non-slang language
    so that diverse cultures are more likely to understand your text).

__Privacy & Security__
    Privacy refers to allowing people to go about their business privately and
    not spying on them or collecting more of their data than you absolutely need
    to. Security refers to constructing your website in a secure way so that
    malicious users cannot steal information contained on it from you or your
    users.






