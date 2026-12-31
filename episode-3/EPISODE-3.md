# EPISODE 3 — "Terminal Survival - The 15 Commands You'll Use Daily"

> [!abstract] Episode objective  
> Learn how to interact with Linux using the terminal. By the end of this episode, you should be comfortable navigating directories, creating files, moving data, reading files, using help resources and understanding basic terminal commands.

---


## How a command travels through the Linux system and gets executed

```
┌─────────────┐
│     You     │
└──────┬──────┘
       │  Type: mkdir linux-course
       ▼
┌─────────────┐
│  Terminal   │
└──────┬──────┘
       │  Provides the text interface
       ▼
┌──────────────────────┐
│ Shell (Bash/Zsh/Fish)│
└──────┬───────────────┘
       │  Interprets your command
       ▼
┌─────────────┐
│   Kernel    │
└──────┬──────┘
       │  Handles the filesystem operation
       ▼
┌──────────────────┐
│ Directory created│
└──────────────────┘
```
---

## Understanding the Terminal Prompt

Let's understand a typical Linux terminal prompt.

```
student@linux-course:~$
```

|Component|Meaning|
|---|---|
|`student`|Currently logged-in username|
|`@`|Separator|
|`linux-course`|Computer hostname|
|`:`|Separator|
|`~`|Current working directory (home directory)|
|`$`|Normal user prompt indicator|

### Normal user vs Root user

Normal user:

```
student@linux-course:~$
```

Root user:

```
root@linux-course:~#
```

**Important:**

- `$` commonly indicates a normal user.
    
- `#` commonly indicates the root user.
    

Root has extensive administrative privileges. Commands executed as root can modify or destroy important system files.

> [!danger] Root warning  
> Never blindly execute commands as root. A mistake can damage your operating system.

---

## Getting Comfortable with the Terminal

Before learning commands, let's understand some features that make terminal usage easier.

### Tab Completion

**The best feature nobody teaches!**

Tab completion automatically completes filenames, directory names and command names.

Suppose your home directory contains:

```
Desktop/
Documents/
Downloads/
```

Start typing:

```
cd Des
```

Now press `Tab`.

The shell may complete it to:

```
cd Desktop/
```

If multiple matches exist, pressing Tab again can show available options, depending on the shell configuration.

Why is this useful?

- Saves typing time.
    
- Prevents spelling mistakes.
    
- Makes navigating long directory paths easier.
    

### Command History — Up Arrow

Press the `Up Arrow` key to access previously executed commands.

Press it repeatedly to move further back through command history.

Use `Down Arrow` to move forward again.

### Clearing the Terminal

Two common ways:

```
clear
```

Or press:

```
Ctrl + L
```

Both clear the visible terminal screen. They do not delete your command history.

---

# Essential Linux Commands

##  pwd — Where Am I?

`pwd` stands for **Print Working Directory**.

It displays the absolute path of your current location in the filesystem.

```
pwd
```

Example output:

```
/home/student
```

Why use it?

When working with directories and files, you should always know your current location.

---

## ls — List Directory Contents

`ls` displays the files and directories inside your current location.

```
ls
```

Example:

```
Desktop  Documents  Downloads  Pictures
```

### Common ls options (flags)

A flag modifies how a command behaves.

**Long listing format:**

```
ls -l
```

Displays:

- File permissions
    
- Number of links
    
- Owner
    
- Group
    
- File size
    
- Modification date
    
- File or directory name
    

**Show hidden files:**

```
ls -a
```

Linux files beginning with a dot (`.`) are generally hidden.

Examples:

```
.bashrc
.profile
.config
```

**Combine multiple flags:**

```
ls -lah
```

Breakdown:

- `-l` = Long listing.
    
- `-a` = Include hidden files.
    
- `-h` = Human-readable file sizes.
    

This is a very common combination.

> [!tip] Remember  
> Flags modify commands. You will encounter them throughout Linux administration.

---

## cd — Change Directory

`cd` stands for **Change Directory**.

It allows you to navigate through the Linux filesystem.

### Enter a directory

```
cd Documents
```

### Move one directory backward

```
cd ..
```

`..` represents the parent directory.

### Return to your home directory

```
cd ~
```

You can also use:

```
cd
```

### Return to your previous directory

```
cd -
```

This switches to the previous working directory.

### Paths containing spaces

Suppose a directory is named:

```
My Projects
```

You must handle the space properly:

```
cd "My Projects"
```

Alternatively:

```
cd My\ Projects
```

Without quotes or escaping, the shell interprets the space as an argument separator.

---

## Understanding Linux Paths

Let's understand four different paths.

### Absolute path

```
/home/student/projects
```

An absolute path starts from the filesystem root `/`.

It identifies a location independently of your current directory.

### Relative path

```
projects
```

This means a directory named `projects` inside your current working directory.

### Relative path using ./

```
./projects
```

`.` represents the current directory.

Therefore, `./projects` refers to the `projects` directory inside your current directory.

### Home-relative path

```
~/projects
```

`~` represents the current user's home directory.

For user `student`, this expands to:

```
/home/student/projects
```

### Quick comparison

| Path                     | Meaning                                  |
| ------------------------ | ---------------------------------------- |
| `/home/student/projects` | Absolute path                            |
| `projects`               | Relative path                            |
| `./projects`             | Explicitly relative to current directory |
| `~/projects`             | Projects inside home directory           |

> [!important]  
> Absolute paths start from `/`. Relative paths are interpreted from your current working directory.

---

## mkdir — Create Directories

`mkdir` stands for **Make Directory**.

Create a directory:

```
mkdir projects
```

Create multiple directories:

```
mkdir projects documents backups
```

### Create nested directories

```
mkdir -p projects/linux/course
```

The `-p` flag creates parent directories when necessary.

Without `-p`, creating a deeply nested directory may fail if its parent directories do not exist.

---

## touch — Create Empty Files

`touch` creates an empty file if it doesn't already exist.

```
touch notes.txt
```

It can also create multiple files:

```
touch notes.txt summary.txt todo.txt
```

Another important function:

If the file already exists, `touch` updates its access and modification timestamps (subject to filesystem behavior).

> [!note]  
> `touch` does not normally overwrite existing file contents.

---

## cp — Copy Files and Directories

`cp` stands for **Copy**.

Copy a file:

```
cp file.txt backup.txt
```

This creates a copy named `backup.txt`.

### Copy into another directory

```
cp file.txt /tmp/
```

This copies `file.txt` into `/tmp/`.

The destination is a directory, so the original filename is retained.

### Copy directories

```
cp -r projects projects-backup
```

The `-r` flag recursively copies directory contents.

---

## mv — Move and Rename

`mv` stands for **Move**.

The interesting thing about `mv` is that it performs both moving and renaming.

### Rename a file

```
mv old.txt new.txt
```

### Move a file into another directory

```
mv file.txt Documents/
```

### Move and rename simultaneously

```
mv file.txt Documents/notes.txt
```

The file is moved into Documents and renamed to `notes.txt`.

> [!tip]  
> Think of `mv` as rename with a path. The same command handles both operations.

---

## rm — Delete Files and Directories

`rm` stands for **Remove**.

### Delete a file

```
rm file.txt
```

### Delete an empty directory

```
rmdir empty-folder
```

### Delete a directory and its contents

```
rm -r folder
```

The `-r` flag means recursive removal.

### Understanding rm -rf

```
rm -rf folder
```

Breakdown:

- `-r` = Recursive removal.
    
- `-f` = Force removal without prompting for confirmation in normal cases.
    

> [!danger] STOP — IMPORTANT  
> Linux does not have a universal trash can for files deleted using `rm`.
> 
> There is no normal undo operation for this command.
> 
> **There's no undo. Ever.**
> 
> Do not experiment with `rm -rf` on real directories or important files.

### Safe demonstration — Test folder only

First, create an isolated test directory:

```
mkdir rm-demo
touch rm-demo/file1.txt rm-demo/file2.txt
```

Check its contents:

```
ls -l rm-demo
```

Now demonstrate recursive forced deletion:

```
rm -rf rm-demo
```

Check again:

```
ls -l
```

The directory is gone.

Never use this command casually, especially with elevated privileges.

---

## cat — Display File Contents

`cat` is commonly used to display the contents of small text files.

```
cat notes.txt
```

You can also combine multiple files:

```
cat file1.txt file2.txt
```

For basic file viewing, `cat` is simple and convenient.

However, it is not ideal for reading very large files.

---

## less — Read Large Files

`less` allows you to read files interactively, without printing the entire file into the terminal at once.

```
less large-file.txt
```

Useful navigation:

| Key          | Function          |
| ------------ | ----------------- |
| `Space`      | Next page         |
| `b`          | Previous page     |
| `Arrow Up`   | Move upward       |
| `Arrow Down` | Move downward     |
| `g`          | Beginning of file |
| `G`          | End of file       |
| `/word`      | Search for a word |
| `n`          | Next search match |
| `q`          | Quit              |

**Important:** Remember `q` to exit the less viewer.

---

## head and tail — Read Beginning and End of Files

### head

Displays the first 10 lines by default.

```
head file.txt
```

Specify the number of lines:

```
head -n 5 file.txt
```

### tail

Displays the last 10 lines by default.

```
tail file.txt
```

Specify the number of lines:

```
tail -n 5 file.txt
```


---

## echo — Display Text

`echo` prints text to the terminal.

```
echo hello
```

Output:

```
hello
```

### Write text into a file

```
echo hello > file.txt
```

This writes `hello` into `file.txt`.

The `>` operator redirects output into a file.

**Important distinction:**

- `>` overwrites existing contents.
    
- `>>` appends to existing contents.
    

Example:

```
echo "First line" > file.txt
echo "Second line" >> file.txt
```

Now:

```
cat file.txt
```

Output:

```
First line
Second line
```

---

# Getting Help in Linux

One of the most important skills in Linux is knowing how to find information when you don't understand a command.

You do not need to memorize every command and every flag.

Linux provides several documentation tools.

## man — Manual Pages

`man` stands for **Manual**.

It displays the official manual documentation for commands and system tools.

Example:

```
man ls
```

This opens the manual page for `ls`.

### Navigating manual pages

| Key     | Function          |
| ------- | ----------------- |
| `Space` | Next page         |
| `b`     | Previous page     |
| `/word` | Search for a word |
| `n`     | Next match        |
| `q`     | Quit              |

Try:

```
man ls
```

Search for `--all`:

```
/all
```

Press `q` to exit.

## --help — Quick Command Reference

Many Linux commands support the `--help` option.

Example:

```
ls --help
```

It displays a quick reference containing available options and usage information.

Other examples:

```
cp --help
mv --help
mkdir --help
```

Unlike `man`, this is generally a shorter reference.

## tldr — Simplified Command Examples

`tldr` provides simplified command explanations and practical examples.

It is useful when you know what you want to accomplish but don't remember the exact syntax.

### Install tldr on Ubuntu/Debian

First appearance of `sudo`!

```
sudo apt update
sudo apt install tldr
```

What does sudo mean?

`sudo` allows an authorized user to execute a command with elevated privileges.

It is commonly used for administrative operations.

---

# Command History

Linux shells maintain a history of previously executed commands.

Display your command history:

```
history
```

Example:

```
1  pwd
2  ls
3  mkdir projects
4  cd projects
5  touch notes.txt
```

### Rerun an old command

In Bash, use:

```
!4
```

This executes command number 4 from the history.

You can also use the Up Arrow to recall previous commands.

> [!note]  
> `!number` is Bash history expansion. Fish has different history-expansion behavior; use its history search and Up Arrow functionality when working in Fish.

---

# Break-It Segment — Understanding Why Deletion Is Dangerous

> [!danger] Live demonstration  
> This section demonstrates why you must be careful with deletion commands.

First, create a test file:

```
echo "Important information" > important.txt
```

Confirm it exists:

```
ls
cat important.txt
```

Now delete it:

```
rm important.txt
```

Check whether it exists:

```
ls
```

Try to read it:

```
cat important.txt
```

Expected result:

```
cat: important.txt: No such file or directory
```


"Once you delete a file using rm, Linux doesn't automatically put it into a recycle bin. Recovery may sometimes be possible using specialized recovery techniques, but it is not guaranteed."

---

# challenge — Build Your First Linux Directory Structure

> [!success] YOUR MISSION
> 
> Build this directory structure using terminal commands only.
> 
> **No GUI. No file manager. Commands only.**

### Required structure

```
linux-journey/
├── chapter1/
│   ├── notes.txt
│   └── summary.txt
└── chapter2/
    └── todo.txt
```

---

# Final Thoughts

You have now learned the essential building blocks of Linux terminal usage.

You can:

- Understand the terminal prompt.
    
- Navigate the filesystem.
    
- Create directories and files.
    
- Copy, move and rename files.
    
- Delete files safely.
    
- Read text files.
    
- Use command-line documentation.
    
- Work with command history.
    
- Build directory structures without a graphical interface.
    

### The Linux Philosophy

> "You don't memorize Linux. You learn to ask it questions."

The terminal is not about memorizing hundreds of commands. It is about understanding what you want to achieve, finding the right command and knowing how to use it safely.

---

## Episode 3 — Quick Command Reference

|Command|Purpose|
|---|---|
|`pwd`|Print current directory|
|`ls`|List directory contents|
|`cd`|Change directory|
|`mkdir`|Create directories|
|`touch`|Create empty files / update timestamps|
|`cp`|Copy files and directories|
|`mv`|Move or rename|
|`rm`|Remove files and directories|
|`cat`|Display file contents|
|`less`|Read files interactively|
|`head`|Display first lines|
|`tail`|Display last lines|
|`echo`|Print text|
|`clear`|Clear terminal screen|
|`history`|Display command history|
|`man`|Open manual pages|
|`find`|Search for files and directories|
|`tldr`|Show practical command examples|


# Subscribe so you don't miss Episode 4 →

# Series playlist in the description .











