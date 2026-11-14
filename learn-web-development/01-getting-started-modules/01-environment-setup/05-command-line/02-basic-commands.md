Basic built-in terminal commands
================================

Here are just a few of the things the command line can do, along with the names
of relevant tools in each case:

- Navigate your computer's file system along with base-level tasks such as create,
  copy, rename, and delete:
  - Move around your directly (folder) structure: `cd`
  - Create directories: `mkdir`
  - Create files (and modify their metadata): `touch`
  - Copy files or directories: `cp`
  - Move files or directories: `mv`
  - Delete files or directories: `rm`
  - Delete empty directory: `rmdir`
  - Listing directory contents: `ls`
- Download files found at specific URLs: `curl`
- Search for fragments of text inside larger bodies of text: `grep`
- View a file's contents page by page: `less`, `cat`
- Manipulate and transform streams of text (for example changing all the instances
  of `<div>`s in an HTML file to `<article>`): `awk`, `tr`, `sed`

Technically, `cd` isn't a program but a built-in. This means your operating
system provides it out of the box, and also that you can't accidentally delete
it. You don't need to worry too much about whether a command is built-in or not,
but bear in mind that built-ins appear on all unix-based systems.

Note: A very useful terminal shortcut is using the `tab` key to autocomplete
names that you know are present, rather than having to type out the whole thing.

Note that including a leading slash on your path makes the path absolute, for
example `/Users/your-user-name/Desktop`. Omitting the leading slash makes the
path relative to your present working directory. This is exactly the same as
you would see with URLs in your web browser. A leading slash means "at the root
of the website", whereas omitting the slash means "the URL is relative to my
current page".

Note: Many terminal commands allow you to use asterisks as "wild card" characters,
meaning "any sequence of characters". This allows you to run an operation against
a potentially large number of files at once, all of which match the specified
pattern. As an example, `rm mdn-*` would delete all files beginning with `mdn-`.
`rm mdn-*.bak` would delete all files that start with `mdn-` and end with `.bak`.


Command options
---------------

Most terminal commands have options — these are modifiers that you add onto the
end of a command, which make it behave in a slightly different way. For example,
`ls -l`.

To find out exactly what options each command has available, you can look at its
man page. This is done by typing the `man` command, followed by the name of the
command you want to look up, for example `man ls`. 

Note: To run a command with multiple options at the same time, you can usually
put them all in a single string after the dash character, for example `ls -lah`,
or `ls -ltrh`.