# TryHackMe Linux Fundamentals

## Introduction

In this room, I started learning how to use Linux and work with its terminal. Linux is widely used in servers and cybersecurity, so understanding how it works is important.

I learned some basic commands and how to use them to interact with the system, manage files, and search for information.

## 1. Getting Started with Linux

The Linux terminal is where we type commands to tell the computer what to do. Instead of clicking buttons with a mouse, we can perform different tasks by typing instructions.

A command is simply an instruction that tells the computer to perform a specific task.

One of the first commands I learned was `whoami`. It shows the username of the person currently logged into the system.

```bash
whoami
```

I also learned the `echo` command, which displays text in the terminal.

```bash
echo "Hello Linux"
```

If we want to display more than one word, we can put the text inside quotation marks.

## 2. Basic Linux Commands

I learned four useful commands that help me move around the Linux file system and view files.

| Command | What it does |
|---|---|
| `pwd` | Shows the directory I am currently in. |
| `ls` | Shows the files and folders in the current directory. |
| `cd` | Allows me to move from one directory to another. |
| `cat` | Displays the contents of a file. |

For example:

```bash
pwd
ls
cd Documents
cat notes.txt
```

These commands are useful because they help me understand where I am working and find the files I need.

## 3. Linux Operators

I also learned some special symbols that can be used with Linux commands.

| Operator | What I learned |
|---|---|
| `&` | Runs a command in the background, allowing me to continue using the terminal. |
| `&&` | Runs the next command only when the previous command finishes successfully. |
| `>` | Sends command output into a file. It replaces the old content if the file already has content. |
| `>>` | Adds new output to the end of a file without removing the existing content. |

Some examples:

**Running a command in the background**

```bash
sleep 60 &
```

**Running two commands together**

```bash
echo "Hello" && echo "Linux"
```

**Writing output into a file**

```bash
echo "Hello Linux" > notes.txt
```

**Adding more text to the same file**

```bash
echo "I am learning Linux" >> notes.txt
```

These operators make it easier to control commands and work with files.

## 4. Searching for Files and Text

Sometimes it is difficult to find a file or a particular word when there are many files on a system. I learned two commands that make searching easier.

### find

The `find` command is used to search for files and directories.

Example:

```bash
find . -name "passwords.txt"
```

This searches for a file named `passwords.txt` in the current directory and its subdirectories.

### grep

The `grep` command searches for specific words or text inside a file.

Example:

```bash
grep "password123" passwords.txt
```

This searches for the text `password123` inside the file named `passwords.txt`.

The main difference is that `find` searches for files, while `grep` searches for text inside files.

## 5. What I Learned

After completing these lessons, I now understand how to:

- Use the Linux terminal and enter commands.
- Check the current user with `whoami`.
- Display messages using `echo`.
- Navigate between directories using `cd`, `ls`, and `pwd`.
- Read files using `cat`.
- Use operators such as `&`, `&&`, `>`, and `>>`.
- Search for files using `find`.
- Search for specific text using `grep`.

## Conclusion

This was my introduction to working with Linux through the terminal. I learned several basic commands and how they are used in everyday Linux tasks. I also understood why knowing these commands is important when learning cybersecurity. I still have more to learn, but this gave me a good starting point.
