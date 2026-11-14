Publishing your website
=======================

Once you finish writing the code and organizing the files that make up your
website, you need to put it all online so people can find it. 

What are the options?
---------------------

There are many ways to go about it. The most common approaches are:
- Getting hosting and a domain name (low cost for small projects)
- Using a web-based IDE (free for basic sites)
- Using an online publishing tool (free for basic sites)

Getting hosting and a domain name
---------------------------------

To have more control over content and website appearance, most professionals/
businesses choose to buy web hosting and a domain name:
- Web hosting is rented file space on a hosting company's web server. You put
  website files on the web server. The web server provides website content to
  website visitors. Some web hosting services are free for basic static file
  hosting, while others cost a small amount per month (say $5-10).
- A domain name is the unique web address where people find your website, such
  as `https://www.mozilla.org` or `https://www.bbc.co.uk`. You can rent your
  domain name for as many years as you want from a __domain registrar__. The
  domain name usually costs $5-15 per year. This cost varies depending on:
    - Top-level domain registry: top-level domain names (TLDs) like `.com`, 
      `.org`, and `.io` are managed by different registries that set fees for
      registrars. 
    - Registrar markup: Some registrars may charge more for certain domain names.
      For example, the same TLD may be more expensive across different registrars
      depending on supply and demand, and some "premium" domain names may be
      more expensive, especially short names like `ai.com`.
    - Services associated with the domain name: some registrars provide 
      additional options such as registrar-provided email services.

If you get your web hosting _and_ domain name from the same company, they may be
automatically linked together. However, if you get them from separate companies,
or want to change your hosting, you need to point the domain name to the correct
server so people see your website when they navigate to that web address. Your
hosting provider gives you a web address, in the form of either a public IP
address or a subdomain of their domain like `my-app.pages.dev` or `my-app.github.io`,
and you configure your DNS records to add an A record or a CNAME record.

__Tips for finding hosting and domains__

- To find hosting companies and registrars, just search for "web hosting" and 
  "domain names". All registrars will have a feature to allow you to check if
  the domain name you want is available.
- Your home or office internet service provider may provide some limited hosting
  for a small website. 
- There are also free services available like Neocities, Google Sites, and
  WordPress. 

Publishing to your server
-------------------------

Companies use various mechanisms to transfer static files to their web servers.
Typical options include using an (S)FTP client or Rsync, or keeping your website
source code in a GitHub repo and granting the hosting company access so they can
fetch the source, build it if necessary, and publish it.

__(S)FTP__

Each operating system includes an (S)FTP client as part of its file manager.
However, people often choose dedicated (S)FTP clients to display local or remote
directories side-by-side and store server passwords (FileZilla for all platforms,
Cyberduck for Mac or Windows).

In general, you'll get some instructions from your hosting provider like these
for connecting via FTP:
- SFTP server: `sftp://demozilla.examplehostingprovider.net`
- Username: `demozilla`
- Password: `quickbrownfox`
- Port: `5548`
- To publish on the web, put your files into the `Public/htdocs` directory.

You generally have to drag and drop your local site files onto the remote FTP
view to put them in the right place. 

__Rsync__

Rsync is a local-to-remote file synchronizing tool. It is typically used on the
command line, although GUI clients do exist, such as Acrosync for Windows and
macOS and Grsync for all platforms.

A basic command looks like this:
```sh
rsync [-options] -e "ssh [SSH DETAILS GO HERE]" SOURCE user@x.x.x.x:DESTINATION
```
- `-options` is a dash followed by one or more letters, for example, `-v` for
  verbose error messages, and `-b` to make backups. 
- `-e "ssh [SSH DETAILS GO HERE]"` includes SSH details to provide a secure
  connection.
- `SOURCE` is the path to the local file or directory that you want to copy 
  files over from.
- `user@` is the credentials of the user on the remote server you want to copy
  files over to.
- `x.x.x.x` is the IP address of the remote server.
- `DESTINATION` is the path to the location you want to copy your directory or
  files to on the remote server.

Your hosting provider provides such details.

Using a web-based IDE such as CodePen
-------------------------------------

There are a number of web apps that emulate a website development environment,
allowing you to write HTML, CSS and JavaScript, which is then rendered and
displayed in an output pane. These tools are great for learning and sharing code
(for example, if you want to share a technique with or ask for debugging help
from colleagues), and free (for basic features). They host your rendered page at
a unique web address. However, the features are limited, and these apps often 
don't provide hosting space for assets (like images):
- Scrimba
- JSFiddle
- JSBin
- CodePen

Using an online publishing tool
-------------------------------

Some tools let you publish your website online:
- GitHub: It allows you to upload code repositories for storage in the Git version
  control system. GitHub has a very useful feature called GitHub Pages, which
  allows you to expose website code live on the web.
- Netlify is a web hosting platform that provides hosting for static websites
  directly from your GitHub repository. It also provides several additional
  features such as deployment preview, serverless functions, and form handling.

These options are generally free with a limited feature set.

What approach would we recommend?
---------------------------------

We'd recommend GitHub Pages for its ease of use.

