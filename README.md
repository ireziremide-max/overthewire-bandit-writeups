# Bandit Level 3 → Level 4: Finding a Hidden File

[← Previous: Level 2 → 3](../level-02-to-03/README.md) · [All levels](../README.md)

> Part of my **OverTheWire Bandit** write-ups. Bandit is a wargame built for practising Linux and security fundamentals, and everything here was done in its authorized environment. Passwords are not included.

## Objective

Locate a hidden file inside the `inhere` directory and read it to get the password for the next level.

## Tools and commands used

`ls -la` · `cd` · `cat`

## Walkthrough

### Step 1: Inspect the home directory

```bash
ls -la
```

This lists the directory in long format (`-l`) and includes hidden files and directories (`-a`). The output shows a directory named `inhere`.

### Step 2: Move into the `inhere` directory

```bash
cd inhere
```

`cd` (change directory) moves me into `inhere`.

### Step 3: Identify the hidden file

```bash
ls -la
```

Running `ls -la` again inside the directory revealed a hidden file named:

```text
...Hiding-From-You
```

Its name starts with a dot, which is what makes it hidden. A plain `ls` would not show it, but the `-a` option does.

### Step 4: Read the file

```bash
cat "...Hiding-From-You"
```

I used `cat` to print the file's contents. The output contained the password for the next level.

![Terminal showing ls -la, cd inhere, ls -la and cat of the hidden file, with the password redacted](images/01-commands-password-redacted.png)

*Figure 1: Terminal evidence from this level (password redacted).*

## Commands summary

| Command | Purpose |
|---|---|
| `ls -la` | Lists all entries, including hidden files, with detailed information. |
| `cd inhere` | Changes the current directory to `inhere`. |
| `cat "...Hiding-From-You"` | Displays the contents of the specified file. |

## What I learned

- How to identify hidden files and directories in Linux.
- How to navigate between directories using `cd`.
- How to inspect directory contents using `ls -la`.
- How to read a file's contents using `cat`.
- Why it is useful to understand Linux directory structures and hidden-file conventions.

## Environment and security note

This exercise was completed in the OverTheWire Bandit environment, a platform of intentionally designed challenges for practising Linux and security fundamentals. Passwords and flags are not included, and credentials were removed from the screenshots before publishing.
