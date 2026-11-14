Connecting commands together with pipes
=======================================

The terminal really comes into its own when you start to chain commands together
using the `|` (pipe) symbol. For example, what if we wanted to quickly count the
number of files and directories inside the current directory? `ls` can't do that
on its own. 

There is another Unix tool available called `wc`. This counts the number of 
words, lines, characters, or bytes of whatever is inputted into it. This can be
a text file, e.g. `myfile.txt`:

```sh
wc -l myfile.txt
```

But it can also count the number of lines of whatever output is __piped__ into
it. For example, the below command counts the number of lines outputted by the
`ls` command and outputs that count to the terminal instead:

```sh
ls | wc -l
```

Since `ls` prints each file or directory on its own line, that effectively gives
us a directory and file count.

A general philosophy of (unix) command-line tools is that they print text to the
terminal (also referred to "printing to standard output" or `STDOUT`). A good 
deal of commands can also read content from streamed input (known as "standard
input" or `STDIN`).

The pipe operator can _connect_ these inputs and outputs together, allowing us
to build up increasingly more complex operations to suit our needs — the output
from one command can become the input to the next command. In this case, `ls`
would normally print its output to `STDOUT`, but instead `ls`'s output is being
piped into `wc`, which takes that output as an input, counting the number of 
lines it contains, and prints that count to `STDOUT` instead.


A slightly more complex example
-------------------------------

1. We will first try to fetch the contents of MDN's "fetch" page using the `curl`
   command (which can be used to request content from URLs):
   ```sh
   curl https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/fetch
   ```
   You won't get an output because the page has been redirected. We need to 
   explicitly tell `curl` to follow redirects using the `-L` flag.

2. Let's also look at the headers that the server returns using `curl`'s `-I`
   flag, and print all the location redirects it sends to the terminal, by 
   piping the output of `curl` into `grep`:
   ```sh
   curl https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/fetch -L -I | grep location
   ``` 

3. We could take this result a little further and transform the `location:` line
   contents, adding the base origin to the start of each one so that we get 
   complete URLs printed out. For that, we'll add `awk` to the mix:
   ```sh
   curl https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/fetch -L -I | grep location | awk '{ print "https://developer.mozilla.org" $2 }'
   ```

Learn how these single serving tools work and how they can become part of your
toolkit to solve niche problems.
   