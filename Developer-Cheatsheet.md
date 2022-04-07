-f tag?

[~]$

Every command line starts with some symbol or symbols designed to “prompt” you to action. The prompt usually ends with a dollar sign $ or a percent sign %, and is preceded by information that depends on the details of your system.

prompt, command, option, argument

man echo.

$ clear (A keyboard shortcut for this is ^L.)

$ exit (A keyboard shortcut for this is ^D.)

echo "From fairest creatures we desire increase," > sonnet_1.txt

$ cat sonnet_1.txt
From fairest creatures we desire increase,

The name cat is short for “concatenate”, which is a hint that it can be used to combine the contents of multiple files

In order to add the second line of the sonnet (in modernized spelling), we can use the append operator >> as follows:

$ echo "That thereby beauty's Rose might never die," >> sonnet_1.txt
This just adds the line to the end of the given file. 

In order to facilitate the comparison of files that are similar but not identical, Unix systems come with the helpful diff command:

$ diff sonnet_1.txt sonnet_1_lower_case.txt
< That thereby beauty's Rose might never die,
---
> That thereby beauty's rose might never die,

$ ls

touch

$ ls *.txt
$ ls -l *.txt (“long form”)


“list by reversed time of modification (long format)”
$ ls -rtl


By the way, -rtl is the commonly used compact form, but you can also pass the options individually, like this:
$ ls -r -t -l

typing ls -trl gives the same result.

Hidden files and directories are identified by starting with a dot ., and are commonly used for things like storing user preferences.
We’ll create a file called .gitignore that tells a particular program (Git) to ignore files matching certain patterns

$ echo "*.txt" > .gitignore
$ cat .gitignore
*.txt

If we then run ls, the file won’t show up, because it’s hidden

To get ls to display hidden files and directories, we need to pass it the -a option (for “all”):
$ ls -a


If you’re using macOS, at this point you should make sure you’re using the right shell program for this tutorial. The default shell as of macOS Catalina is Z shell (Zsh), but to get results consistent with this tutorial you should switch to the shell known as Bash.

The first step is to determine which shell your system is running, which you can do using the echo command (Section 1.3):

$ echo $SHELL
/bin/bash

This prints out the $SHELL environment variable.


The way to rename a file is with the mv command, short for “move”:
$ echo "test text" > test
$ mv test test_file.txt
$ ls
test_file.txt

$ cp test_file.txt second_test.txt
$ ls
second_test.txt
test_file.txt

Finally, the command for deleting a file is rm, for “remove”:
$ rm second_test.txt

Most modern command-line programs (shells) support tab completion, which involves automatically completing a word if there’s only one valid match on the system.

To make sure it’s available on your system, we can use the which command, which looks to see if the given program is available at the command line.2 The way to use it is to type which followed by the name of the program—in this case, curl:
Technically, which locates a file on the user’s path, which is a list of directories where executable programs are located.

$ which curl
/usr/bin/curl

$ curl -OL https://cdn.learnenough.com/sonnets.txt

An even quicker way to find and immediately run a previous command involves using the exclamation point !, which in the context of software development is usually pronounced “bang”.

To run the previous command exactly as written, we can use “bang bang”

$ echo "foo"
foo
$ !!
echo "foo"
foo

