# OverTheWire Bandit Write-ups

My notes and walkthroughs for the [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) wargame, a set of challenges for practising Linux command-line and security fundamentals.

Each write-up explains the objective, the commands I used, why they work, and what I learned, with screenshots as evidence.

> Everything here was done in the authorized Bandit environment. Passwords and flags are not included, and credentials are blacked out in every screenshot.

## Contents

| Level | Topic | Commands |
|---|---|---|
| [Level 1 → 2](#level-1-to-2) | Reading a file named `-` | `ssh`, `ls -la`, `cat ./-` |
| [Level 2 → 3](#level-2-to-3) | Reading a file with spaces in its name | `ls -la`, `cat "./--spaces in this filename--"` |
| [Level 3 → 4](#level-3-to-4) | Finding a hidden file | `ls -la`, `cd`, `cat` |

---

<a id="level-1-to-2"></a>

## Level 1 → Level 2: Reading a File Named `-`

### Objective

Log in as `bandit1` and read the contents of a file called `-` in the home directory. The file holds the password for the next level (`bandit2`).

### Tools and commands used

`ssh` · `ls -la` · `cat` · `./` (relative path prefix)

### Walkthrough

#### Step 1: Connect to the server

I connected over SSH on port 2220, using the password from the previous level:

```bash
ssh bandit1@bandit.labs.overthewire.org -p 2220
```

The `-p` option sets the port, because the game server listens on 2220 rather than the default SSH port, 22. The password is typed at the prompt and is not shown on screen.

![SSH connection to the Bandit server as bandit1](images/level-1-to-2-01-ssh-login.png)

*Figure 1.1: SSH connection to the Bandit server as `bandit1`.*

#### Step 2: Inspect the home directory

```bash
ls -la
```

This lists the directory in long format (`-l`) and includes hidden entries (`-a`). The output shows a file named simply `-`, owned by `bandit2` with group `bandit1`, 33 bytes in size. Its permissions (`-rw-r-----`) let the `bandit1` group read it, which is why I can open it.

#### Step 3: First attempt (error)

```bash
cat./-
```

I left out the space between `cat` and `./-`, so the shell treated the whole string as one word and looked for a command called `cat./-`:

```text
-bash: cat./-: No such file or directory
```

The fix was to separate the command from its argument with a space.

#### Step 4: Read the file

```bash
cat ./-
```

The space, plus the `./` prefix, tells `cat` to open the file named `-` in the current directory. The output contained the password for the next level.

![Terminal showing ls -la, the failed cat./- and the corrected cat ./-, with the password redacted](images/level-1-to-2-02-commands-password-redacted.png)

*Figure 1.2: The commands from this level, including the failed attempt (password redacted).*

### Understanding `cat ./-`

| Part | Meaning |
|---|---|
| `cat` | Reads a file and prints its contents to the terminal. |
| `.` | The current directory. |
| `/` | The path separator, linking the directory to the item inside it. |
| `-` | The actual name of the file. |

Together, `./-` means "the item called `-` in the current directory".

The `./` prefix is needed because a lone dash has a special meaning. Many commands, including `cat`, treat `-` as "read from standard input" (the keyboard) instead of a file, so `cat -` just waits for typed input. Names that begin with a dash can also be mistaken for command options. Writing the name as a path, `./-`, makes it clearly a file location.

A second way to read the file is `cat < ./-`, because the shell handles the redirection and hands the file to `cat` as input.

### Commands summary

| Command | Purpose |
|---|---|
| `ssh bandit1@bandit.labs.overthewire.org -p 2220` | Connects to the Bandit server as `bandit1` on port 2220. |
| `ls -la` | Lists all entries, including hidden files, with detailed information. |
| `cat./-` | **Incorrect:** no space after `cat`, so the shell searched for a command with that name and failed. |
| `cat ./-` | Displays the contents of the file named `-` in the current directory. |

### What I learned

- How to connect to a remote server with `ssh` and a custom port.
- Why a space is required between a command and its argument.
- How to read an error message and trace it back to its cause.
- What `.` and `/` mean in a path, and how `./` points to the current directory.
- Why a file called `-` cannot be read with a plain `cat -`, and how a relative path solves this.
- How ownership and permissions in `ls -la` show who can read a file.

[↑ Back to contents](#contents)

---

<a id="level-2-to-3"></a>

## Level 2 → Level 3: Reading a File with Spaces in Its Name

### Objective

Find a file with spaces in its name inside the home directory of `bandit2` and read it to get the password for the next level (`bandit3`).

### Tools and commands used

`ls -la` · `cat` · quotation marks and `./` (relative path) for special file names

### Walkthrough

#### Step 1: Inspect the home directory

```bash
ls -la
```

This lists the directory in long format (`-l`) and includes hidden entries (`-a`). The output shows a file named:

```text
--spaces in this filename--
```

It is owned by `bandit3` with group `bandit2` and is 33 bytes in size. Its permissions (`-rw-r-----`) let the `bandit2` group read it, which is why I can open it.

![ls -la output showing the file named --spaces in this filename--](images/level-2-to-3-01-ls-la-listing.png)

*Figure 2.1: Home directory listing showing the file with spaces in its name.*

#### Step 2: Read the file

```bash
cat "./--spaces in this filename--"
```

I used `cat` to display the file. The name is wrapped in quotation marks and starts with `./`, for the reasons below. The output contained the password for the next level.

![Terminal showing ls -la and cat "./--spaces in this filename--", with the password redacted](images/level-2-to-3-02-commands-password-redacted.png)

*Figure 2.2: The commands from this level (password redacted).*

### Understanding `cat "./--spaces in this filename--"`

This file name causes two problems for the shell, and the command solves each one:

- **Spaces:** the shell splits a command into words at every space. Without quotation marks, `cat` would receive `--spaces`, `in`, `this` and `filename--` as four separate arguments and would not find any of them. The quotation marks keep the full name together as one argument.
- **Leading dashes:** names that begin with `-` are treated as command options. Writing the name as a path with the `./` prefix (the current directory) makes it clearly a file location, so `cat` opens it as a file.

Another way to handle the spaces is to put a backslash before each one:

```bash
cat ./--spaces\ in\ this\ filename--
```

Pressing the Tab key to auto-complete the name also inserts the escape characters automatically.

### Commands summary

| Command | Purpose |
|---|---|
| `ls -la` | Lists all entries, including hidden files, with detailed information. |
| `cat "./--spaces in this filename--"` | Displays the contents of the file. The quotation marks keep the name as a single argument. |

### What I learned

- How to identify a file with an unusual name using `ls -la`.
- Why file names containing spaces must be quoted or escaped in the shell.
- Why names that start with dashes should be given as a path such as `./name`.
- How to read a file's contents with `cat`.
- How ownership and permissions in `ls -la` show who can read a file.

[↑ Back to contents](#contents)

---

<a id="level-3-to-4"></a>

## Level 3 → Level 4: Finding a Hidden File

### Objective

Locate a hidden file inside the `inhere` directory and read it to get the password for the next level.

### Tools and commands used

`ls -la` · `cd` · `cat`

### Walkthrough

#### Step 1: Inspect the home directory

```bash
ls -la
```

This lists the directory in long format (`-l`) and includes hidden files and directories (`-a`). The output shows a directory named `inhere`.

#### Step 2: Move into the `inhere` directory

```bash
cd inhere
```

`cd` (change directory) moves me into `inhere`.

#### Step 3: Identify the hidden file

```bash
ls -la
```

Running `ls -la` again inside the directory revealed a hidden file named:

```text
...Hiding-From-You
```

Its name starts with a dot, which is what makes it hidden. A plain `ls` would not show it, but the `-a` option does.

#### Step 4: Read the file

```bash
cat "...Hiding-From-You"
```

I used `cat` to print the file's contents. The output contained the password for the next level.

![Terminal showing ls -la, cd inhere, ls -la and cat of the hidden file, with the password redacted](images/level-3-to-4-01-commands-password-redacted.png)

*Figure 3.1: Terminal evidence from this level (password redacted).*

### Commands summary

| Command | Purpose |
|---|---|
| `ls -la` | Lists all entries, including hidden files, with detailed information. |
| `cd inhere` | Changes the current directory to `inhere`. |
| `cat "...Hiding-From-You"` | Displays the contents of the specified file. |

### What I learned

- How to identify hidden files and directories in Linux.
- How to navigate between directories using `cd`.
- How to inspect directory contents using `ls -la`.
- How to read a file's contents using `cat`.
- Why it is useful to understand Linux directory structures and hidden-file conventions.

[↑ Back to contents](#contents)

---

## Environment and security note

These exercises were completed in the OverTheWire Bandit environment, a platform of intentionally designed challenges for practising Linux and security fundamentals. Passwords and flags are not included, and credentials were removed from the screenshots before publishing.
