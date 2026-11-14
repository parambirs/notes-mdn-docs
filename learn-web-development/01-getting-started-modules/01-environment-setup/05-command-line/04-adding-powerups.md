Adding powerups
===============

The vast ecosystem of installable tools for front-end web development currently
exists mostly inside `npm`, a privately owned, package hosting service that works
closely together with Node.js.

Installing Node.js also installs the npm command-line tool (and a supplementary
npm-centric tool called npx), which offers gateway to installing additional
command-line tools.

Where to install our CLI tools?
-------------------------------

With `npm` we have the choice of installing tools globally — so we can access
them anywhere — or locally to the current project directory.

__Pros of installing globally:__

- Accessible anywhere in your terminal
- Only install once
- Uses less disk space
- Always the same version
- Feels like any other unix command

__Cons of installing globally:__

- May not be compatible with your project's codebase
- Other developers in your team won't have access to these tools, for example if
  you are sharing the codebase over a tool like git.
- Related to the previous point, it makes project code harder to replicate (if
  you install your tools locally, they can be set up as dependencies and installed
  with `npm install`).

Although the _cons_ list is shorter, the negative impact of global installing is
potentially much larger than the benefits. 

Installing Prettier
-------------------

Prettier is an opinionated code formatting tool for front-end developers, focusing
on JavaScript-based languages and adding support for HTML, CSS, SCSS, JSON, and
more.

1. Once you've installed node, open up the terminal and run the following command
   to install Prettier:
   ```sh
   npm install --save-dev prettier
   ```

2. You can now run the file locally using the npx tool. Running the command
   without any arguments, as with many other commands, will offer up usage and
   help information:
   ```sh
   npx prettier
   ```

It's always worth at the very least skimming over the usage information, even if
it is long. It'll help you to understand better how the tool is intended to be
used.

Note: If you have not first installed Prettier locally, then running `npm prettier`
will download and run the latest version of Prettier all in one go _just for that
command_. You want to install it locally so that you are fixing the version of
Prettier that you are using for formatting until you are ready to change it.

Playing with Prettier
---------------------

The code for this section lives in the `prettier-test` directory.

1. We can run Prettier against a codebase to just check if our code wants
   adjusting:
   ```sh
   npx prettier --check index.js
   ```

2. Adding the `--write` option to the `prettier` command will fix those up,
   leaving us to focus on actually writing useful code:
   ```sh
   npx prettier --write index.js
   ```

Depending on your workflow you can make this an automated part of your process.
You can invoke Prettier:
- Before you commit your code into a git repository using Husky.
- Whenever you hit "save" in your code editor, be is VS Code, or Sublime Text.
- As part of continuous integration checks using tools like GitHub Actions.

Our personal preference is the second one — while using say Sublime Text, Prettier
kicks in and cleans up any formatting it needs to do every time we hit save.

Other tools to play with
------------------------

- `bat` —— A "nicer" `cat`.
- `prettyping` —— `ping` on the command line, but visualized (`ping` is a useful
  tool to check if a server is responding).
- `htop` —— A process viewer, useful for when something is making your CPU fan
  behave like a jet engine and you want to identify the offending program.
- `tldr`

