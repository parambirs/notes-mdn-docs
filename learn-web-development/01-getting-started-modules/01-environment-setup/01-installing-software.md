Installing basic software
=========================


Code editors
------------

A decent code editor is one of the most important things for any developer to
have available on their machine.

For now, we would recommend that you install [Visual Studio Code](https://code.visualstudio.com/). 


Modern web browsers
-------------------

Having modern web browsers available to you is essential for web development so
that you can test your websites or apps on the browsers your visitors use to
access them.

The most common browsers you'll come across are as follows:
- Desktop browsers:
    - Chromium-based: Google Chrome, Opera, Brave, Microsoft Edge, Vivaldi.
    - Gecko-based: Mozilla Firefox.
    - WebKit-based: Apple Safari.
- Mobile/alternative device browsers:
    - Chromium-based (Android): Google Chrome, Opera, Brave, Microsoft Edge,
      Samsung Internet, Vivaldi.
    - Gecko-based (Android): Mozilla Firefox.
    - WebKit-based: Apple Safari.

Note: Most of the Android browsers listed above also have iOS versions, but these
were historically all powered by Apple's WebKit engine under the hood due to
Apple's App Store rules. At the time of this writing, browsers are starting to
create versions of their iOS browsers based on their own rendering engines, due
to regulatory changes.

__Which browsers to install__

You should install a couple of desktop and mobile/alternative device browsers to
test your code in. Install browsers based on at least two different rendering
engines. This is important because your code may contain bugs that only affect
one rendering engine.


Local web servers
-----------------

When creating a website locally (on your own machine), you can often load up the
main HTML index file directly in a browser to test it. However, some examples
will need to be run through a locally-installed web server to work successfully.

One of the easiest options to make a local server available is to use a code
editor extension. For Visual Studio Code, install the "live preview" extension,
created by Microsoft.


Graphics editors
----------------

Web developers are often required to manipulate image files for use on the
websites they create. This can often mean designing/creating graphic assets, but
equally, the graphics are often provided, in which case the web developer may be
called upon to crop or resize the files they receive.

There are many free software tools and online services that will probably be good
enough for now, for example:
- macOS comes with a tool called Preview which has some really useful features
  for editing images, including resizing, rotating, cropping, annotating, and
  converting between different file types.
- The tinypng website, provides a free service allowing you to compress PNGs,
  JPEGs, and more.

In terms of commercial offerings, Adobe Photoshop has long been the industry
standard especially for photo editing, while programs like Sketch are better
suited to icon and UI work. There are also popular newcomers such as Figma,
The Affinity Suite, and Canva.

There are also some well-regarded free apps available such as GIMP, Adobe Express,
and Paint.NET.


Version control tools
---------------------

Version control tools are used by developers to manage files on servers, 
collaborate on a project with a team, share code and assets, and avoid editing
conflicts. Right now, Git is the most popular version control system along with
hosting services such as GitHub or GitLab.


Site deployment apps
--------------------

After you've finished developing a website or app, you'll want to put it onto a
remote web server so that your users can type in the web address associated with
it and view it on the web!

There are various ways you can do this, from buying hosting and using an (S)FTP
client, using a service like GitHub Pages or Netlify, or even putting together a
quick demo to share with others using something like CodePen or JSFiddle.


