## clear
A keyboard shortcut for this is ^L.

## exit
A keyboard shortcut for this is ^D.

## diff
Shows differences between two files.Example: `$ diff old.txt new.txt`

## touch
Creates a file without any content: `touch new.txt`

## ls

```
$ ls *.txt
$ ls -l *.txt (“long form”)
$ ls -rtl # “list by reversed time of modification (long format)”
```
By the way, -rtl is the commonly used compact form, but you can also pass the options individually, like this: `ls -r -t -l`.

To get ls to display hidden files and directories, we need to pass it the -a option (for “all”):
`ls -a`.


## Determine which shell your system is running:

``` echo $SHELL # eg., /bin/bash```

## mv
Rename a file (short for “move”): `$ mv old.txt new.txt`

## cp
Copy your files or directories: `$ cp test_file.txt second_test.txt`

## rm
Deletes or removes a file: `$ rm second_test.txt`

## tab button
Automatically completing a word if there’s only one valid match on the system

## which 
Looks to see if the given program is available at the command line
`which` locates a file on the user’s path, which is a list of directories where executable programs are located

```
$ which curl
/usr/bin/curl
```