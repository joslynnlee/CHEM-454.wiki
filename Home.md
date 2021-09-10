#### Let's get started:

We will come back to what is a Jupyter notebook. Today's we will get acquainted with using the shell and running on the mac's terminal program to learn new UNIX commands!

## Introducing the Shell

*Lesson adapted from ["The Carpentries"](https://carpentries.org/)*


**Objectives**

- What is a command shell and why should we use one?
- Learn how to explain how the shell relates to the keyboard, screen, the operative system and programs.
- Learn why command-line interfaces are used verses graphical interfaces.

### Background

Computers do four things:
- run programs
- store data
- communicate with each other, and
- interact with us

Computers "interact with us" in many different ways. Can you name a few?

We use hardware interfaces like the keyboard, mouse, touch screen interfaces, or speech recognition using systems. Think of how these interfaces allow us to click selections of menus and drag-and-drop. 

Although most modern desktop operating systems (OS) communicate with their human users by means of windows, icons and pointers, these software technologies didn’t become widespread until the 1980s. What did we do beforehand?

#### The Command-Line Interface

This kind of interface is called a command-line interface, or CLI, to distinguish it from a graphical user interface, or GUI (pronounced: goo-ey), which most people now use. 

The heart of a CLI is a **r**ead-**e**valuate-**p**rint **l**oop, or **REPL**. When the user types a command and then presses the `Enter` (or `Return`) key, the computer reads it, executes it, and prints its output. The user then types another command, and so on until the user logs off.

#### The Shell

The REPL description makes it sound as though the user sends commands directly to the computer, and the computer sends output directly to the user. 

In fact, there is usually a program in between called a command shell. What the user types goes into the shell, which then figures out what commands to run and orders the computer to execute them. 

**Note** that the command shell is called “the shell” because it encloses the operating system in order to hide some of its complexity and make it simpler to interact with.

A shell is a computer program like any other. What’s special about it is that its job is to run other programs rather than to do calculations itself. The most popular shell is Bash, the Bourne Again SHell (so-called because it’s derived from a shell written by Stephen Bourne). Bash is the default shell on most modern implementations of Unix and in most packages that provide Unix-like tools for Windows.


```bash

```

#### Why should you learn to use the shell?

- Many bioinformatics tools can only be used through a command line interface, or have extra capabilities in the command line version that are not available in the GUI.

- In bioinformatics, you often need to do the same set of tasks with a large number of files. Learning to automate those repetitive tasks in a less error-prone. When humans do the same thing a hundred different times (or even ten times), they’re likely to make a mistake. Your computer can do the same thing a thousand times with no mistakes.

- When you carry out your work in the command-line (rather than a GUI), your computer keeps a record of every step that you’ve carried out, which you can use to re-do your work when you need to.

- Many bioinformatic tasks require large amounts of computing power and **can’t realistically** be run on your own machine. These tasks are best performed using remote computers or cloud computing, which can only be accessed through a shell.

This is a nice place to start and then move into other languages like python or R.

### Navigating Files and Directories

#### Objectives
- Explain the similarities and differences between a file and a directory.
- Explain the steps in the shell’s read-run-print cycle.
- Identify the actual command, flags, and filenames in a command-line call.
- Demonstrate the use of tab completion, and explain its advantages.

The part of the operating system responsible for managing files and directories is called the file system. It organizes our data into files, which hold information, and directories (also called “folders”), which hold files or other directories.

#### Getting Started

Type the command `whoami`, then press `SHIFT-ENTER` to send the command to the shell. The command’s output is the ID of the current user, i.e., it shows us who the shell thinks we are:


```bash

```

More specifically, when we type `whoami` the shell:

1. finds a program called `whoami`,
2. runs that program,
3. displays that program’s output, then
4. displays a new prompt to tell us that it’s ready for more commands.

Next, let’s find out where we are by running a command called `pwd` (which stands for `print working directory`):


```bash

```

At any moment, our current working directory is our current default directory, i.e., the directory that the computer assumes we want to run commands in unless we explicitly specify something else.

To understand what a “home directory” is, let’s have a look at how the file system as a whole is organized. 

**For the sake of this example, we’ll be illustrating the filesystem on *Nelle's* computer.** 

After this illustration, you’ll be learning commands to explore your own filesystem, which will be constructed in a similar way, *but not be exactly identical*.

On Nelle's computer, the filesystem looks like this:

![alt text](http://swcarpentry.github.io/shell-novice/fig/filesystem.svg "Logo Title Text 1")

At the top is the root directory that holds everything else. We refer to it using a slash character `/` on its own; this is the leading slash in `/Users/nelle`.

Inside that directory are several other directories: 
- `bin` (which is where some built-in programs are stored)
- `data` (for miscellaneous data files)
- `Users` (where users’ personal directories are located)
- `tmp` (for temporary files that don’t need to be stored long-term)

`nelle` has an account on her machine. He current working directory would be stored inside `/Users`. This is because `/Users/nelle` is the first part of its name. Similarly, we know that `/Users` is stored inside the root directory `/` because its name begins with `/`.

In this example directory below, underneath `/Users`, we find one directory for each user with an account on Nelle's machine.

![alt text](http://swcarpentry.github.io/shell-novice/fig/home-directories.svg "Logo Title Text 1")

**PRACTICE:** Who are the two other users?

> Chat with the person next to you and explain your result. Use the file system to explain the result.

---------
**ANSWER: **
Nelle's colleagues have files stored in the `/Users/inhotep` and `/Users/larry`. Typically, when you open a new command prompt you will be in your home directory to start.

## Commands
Now let’s learn the command that will let us see the contents of our own filesystem. We can see what’s in our home directory by running `ls`, which stands for “listing”:


```bash

```

`ls` prints the names of the files and directories in the current directory in alphabetical order, arranged neatly into columns. 


We can make its output more comprehensible by using the **flag** `-F` (also known as a switch or an option) , which tells ls to add a trailing `/` to the names of directories:


```bash

```

**ACTION:** Put your GREEN STICKY UP WHEN DONE.

Commands can be run alone. When using flags, they need to come after the command and before the input.

`ls` has lots of other flags. To find out what the possible, we use the `--help` flag.

### Getting help

Many commands and programs that people have written (that can be run from within bash) support the `--help` flag to display more information on how to use the command or program.

By entering the `--help` flag to the command `ls` below:


```bash

```

**QUESTION:** We can read the manual of the command `ls` by using the `man` command. Does `ls` come first or does `man` come first? 

> Note: Discuss with partner and try both! Was there an error?


```bash

```


```bash

```

**QUESTION:** What is `ls msn` doing?

*HINT - look up the usage of `ls`.*

### Exploring Flags

*Listing Recursively and By Time*

Type `ls -R` in the code cell below. 

The `ls` command with the flag `-R` lists the contents of directories recursively, i.e., lists their sub-directories, sub-sub-directories, and so on in alphabetical order at each level.


```bash

```

**PRACTICE:** Draw the directory structure (ignore files) that explains this output. Chat with your neighbor!

Type `ls -t` in the code cell below. 

The `ls` command with the flag `-t` lists things by time of last change, with most recently changed files or directories first.


```bash

```

Compare this output to the `ls -R`.

Now type `ls -R -t -l`. The `ls` command combines the different flags `-R`, `-t` and `-l`. This order will list the contents of the directories (`-R`) by the time of the last change (`-t`), the most recently changed files first, along with long-listing format (`-l`) to view timestamps (`-h`) in a human-readable format.


```bash

```

Using these ways of listing contents is helpful to check output files without clicking open so many windows, you can view the size of the files. Lots of information with a few keystrokes.

From the output above, in the home directory it contains sub-directories. Let's try to find the directory called `shell-lesson-data`. It may be in your downloads, so let's put it somewhere on the Desktop.

Earlier we used the `ls` command with `F` flag to view directories. Below, type `ls shell-lesson-data`, it will list the contents in the `
shell-lesson-data` directory.


```bash

```

Using the `ls` to view inside other directories is helpful. We can use the same strategy to change our location to a different directory so we move out of home.

### Changing Locations

As you may now see, using a bash shell is strongly dependent on the idea that your files are organized in a hierarchical file system. Organizing things hierarchically in this way helps us keep track of our work: it’s possible to put hundreds of files in our home directory, just as it’s possible to pile hundreds of printed papers on our desk, but it’s a self-defeating strategy.


We learned we can look at a directories contents by `ls`.

**ACTION:** First let's look at our current working directory. Type `pwd`:


```bash

```

Here we will play with the command to change locations, `cd` followed by a `directory name` to change our working directory. `cd` stands for “change directory", which is a bit misleading: the command doesn’t change the directory, it changes the shell’s idea of what directory we are in.

We’ll start with the simplest.

There is a shortcut in the shell to move up one directory level that looks like this:


```bash

```

'`..`' is a special directory name meaning “the directory containing this one”, or more succinctly, the parent of the current directory. Sure enough, if we run `pwd` after running `cd ..`,


```bash

```

*Hint - look at drawing you made previously. This will help visualize and navigating your directory structure on the virtual machine.*

You've learned the basic commands for navigating the filesystem on your computer: `pwd`, `ls` and `cd`. 

Let’s explore some variations on those commands. What happens if you type `cd` on its own or now flags, without giving a directory?


```bash

```

Type the command for `print current directory` below:


```bash

```

It turns out that `cd` without an argument will return you to your home directory, which is great if you’ve gotten lost in your own filesystem.

Last time, we used three commands, but we can actually string together the list of directories to move to `shell-lesson-data/data` in one step:


```bash

```

Check that we’ve moved to the right place by running `pwd` and `ls -F`:


```bash

```


```bash

```

Another shortcut is the `-` (dash) character. `cd` will translate `-` into "the previous directory I was in", which is faster than having to remember, then type, the full path. This is a very efficient way of moving back and forth between directories. The difference between `cd ..` (two periods) and `cd -` is that the former brings you up, while the latter brings you back. You can think of it as the Last Channel button on a TV remote.

**PRACTICE:** Starting from `/Users/amanda/data/`, which of the following commands could Amanda use to navigate to her home directory, which is `/Users/amanda`?

1. `cd /home/amanda`
2. `cd ../..`
3. `cd ~`
4. `cd home`
5. `cd`
6. `cd ..`


> Note: Use a paper to draw this out.
> Try not to scroll down into the answers.
> Discuss with your peers which works and doesn't work.
>

-------------------------------
**ANSWERS** Be careful scrolling down for answers.

1. No: Amanda’s home directory is `/Users/amanda`.
2. No: this goes up two levels, i.e. ends in `/Users`.
3. Yes: `~` stands for the user’s home directory, in this case `/Users/amanda`.
4. No: this would navigate into a directory home in the current directory if it exists.
5. Yes: shortcut to go back to the user’s home directory.
6. Yes: goes up one level.

Now, let's go back home by typing `cd`and get in the `shell-lesson-data/`

### Make a new directory

Let’s create a new directory called `thesis` using the command `mkdir thesis`(which has no output).


```bash

```

As you might guess from its name, `mkdir` means “make directory”. Since thesis is a relative path (i.e., doesn’t have a leading slash), the new directory is created in the current working directory, type `ls -F`:


```bash

```

Make a new directory called `thesis-2` using `mkdir` but with the flag `-v`. What happens?


```bash

```

### Good names for files and directories

Complicated names of files and directories can make your life painful when working on the command line. Here we provide a few useful tips for the names of your files.

> Don’t use whitespaces. 
>
> EXAMPLE: `JL water sample ID list copy12.txt`
>
> Whitespaces can make a name more meaningful but since whitespace is used to break arguments on the command line is better to avoid them in names of files and directories. You can use `-` (dash) or `_` (underscore) instead of whitespace.
>
> EXAMPLE: `JL-water-sample-ID-list-copy12.txt`
>
> Don’t begin the name with `-` (dash).
> Commands treat names starting with `-` as options.
> Stick with letters, numbers, `.` (period), `-` (dash) and `_` (underscore).
>
> Many other characters have special meanings on the command line. We will learn about some of these during this lesson. There are special characters that can cause your command to not work as expected and can even result in data loss.
>
>If you need to refer to names of files or directories that have whitespace or another non-alphanumeric character, you should surround the name in quotes ("").

Go into the `thesis` directory using `cd`:


```bash

```

Let's use an editor called `nano`.


```bash

```

When we say, ‘`nano` is a text editor’ we really do mean ‘text’: it can only work with plain character data, not tables, images, or any other human-friendly media. We use it in examples because it is one of the least complex text editors. However, because of this trait, it may not be powerful enough or flexible enough for the work you need to do after this workshop. On Unix systems (such as Linux and macOS), many programmers use Emacs or Vim (both of which require more time to learn), or a graphical editor such as `Gedit`. On Windows, you may wish to use `Notepad++`. Windows also has a built-in editor called `notepad` that can be run from the command line in the same way as `nano` for the purposes of this lesson.

No matter what editor you use, you will need to know where it searches for and saves files. If you start it from the shell, it will (probably) use your current working directory as its default location. If you use your computer’s start menu, it may want to save files in your desktop or documents directory instead. You can change this by navigating to another directory the first time you ‘Save As…’

You will not be able to use the mouse, only the keyboard. The control button is indicated by `^` in `nano`.

To exit `nano`, type `Control-X`.

`nano` doesn’t leave any output on the screen after it exits, but ls now shows that we have created a file called draft.txt:


```bash

```

`draft.txt` isn’t a particularly informative name, so let’s change the file’s name using `mv`, which is short for “move”. To understand how the `mv` command works, type `mv man` to learn how to use the command.


```bash

```

The usage of `mv` is:

`mv source-to-move target-directory` 

`-f` overwrite destination file

`-v` verbose, print source and destination files



```bash

```

The first argument tells mv what we’re “moving”, while the second is where it’s to go. In this case, we’re moving `thesis/draft.txt` to `thesis/quotes.txt`, which has the same effect as renaming the file. Sure enough, `ls` shows us that thesis now contains one file called `quotes.txt`:


```bash

```

Sure enough, `ls thesis` shows us that thesis now contains one file called `quotes.txt`.

Let’s move `quotes.txt` into the current working directory. We use `mv` once again, but this time we’ll just use the name of a directory as the second argument to tell `mv` that we want to keep the filename, but put the file somewhere new. (This is why the command is called “move”.) In this case, the directory name we use is the special directory name `.` that we mentioned earlier.


```bash

```

The effect is to move the file from the directory it was in to the current working directory. Use `ls` to show that `thesis` is empty:


```bash

```

Further, `ls` with a filename or directory name as an argument only lists that file or directory. We can use this to see that `quotes.txt` is still in our current directory:


```bash

```

**PRACTICE:** After running the following commands, Jamie realizes that she put the files `sucrose.dat` and `maltose.dat` into the wrong directory:

```
$ ls -F
 analyzed/ raw/
$ ls -F analyzed
fructose.dat glucose.dat maltose.dat sucrose.dat
$ cd raw/
```
Fill in the blanks to move these files to the current directory (i.e., the one she is currently in):

```
$ mv ___/sucrose.dat  ___/maltose.dat ___

```

> Note: Draw this out again.
> Check with the person next to you.
> Think about how this working on a graphical user interface (GUI).

--------
**ANSWER:** 

- The first command lists `ls -F` in the current working directory the two available directories: `analyzed/` and `raw/`. The `-F` flag lists all directories with the `/`.
- The second command lists the contents in the `analyzed/` directory. The output lists four files, including the two `sucrose.dat` and `maltose.dat`.
- The third command `cd raw/` changes to the directory `raw/`. 
- To move the files from `analyzed` to `raw` (current directory), Jamie will need to use the `mv` command. The `..` is one directory above the current directory and `.` refers to the current directory. Thus:

`$ mv ../analyzed/sucrose.dat ../analyzed/maltose.dat .`

### Deleting is Forever

The Unix shell doesn’t have a trash bin that we can recover deleted files from (though most graphical interfaces to Unix do). Instead, when we delete files, they are unhooked from the file system so that their storage space on disk can be recycled. Tools for finding and recovering deleted files do exist, but there’s no guarantee they’ll work in any particular situation, since the computer may recycle the file’s disk space right away.

Type:
```
rm thesis
```


```bash

```

This happens because `rm` by default only works on files, not directories.

To really get rid of the directory `thesis` we must also delete the file `draft.txt`. We can do this with the recursive option `-r` for `rm`:


```bash

```

Check if the directory is removed from the current directory by using `ls`:


```bash

```

> Note: Removing the files in a directory recursively can be a very dangerous operation.
