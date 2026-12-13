# ⚡ Linux Terminal Shortcuts & Productivity

> **Goal:** Navigate Linux faster, type less, manage commands efficiently, and build a productive terminal workflow for cybersecurity labs and CTFs.

## 📑 Table of Contents

- [1. Essential Shortcuts — Original Notes](#1-essential-shortcuts--original-notes)
- [2. More Important Keyboard Shortcuts](#2-more-important-keyboard-shortcuts)
- [3. Bash History Tricks](#3-bash-history-tricks)
- [4. Navigation Shortcuts](#4-navigation-shortcuts)
- [5. Tab Completion](#5-tab-completion)
- [6. Command Chaining](#6-command-chaining)
- [7. Pipes and Redirection](#7-pipes-and-redirection)
- [8. Faster Searching and File Inspection](#8-faster-searching-and-file-inspection)
- [9. Aliases and Functions](#9-aliases-and-functions)
- [10. Process and Job Control](#10-process-and-job-control)
- [11. Cybersecurity Workflow Shortcuts](#11-cybersecurity-workflow-shortcuts)
- [12. Common Mistakes](#12-common-mistakes)
- [13. Practice Challenge](#13-practice-challenge)
- [14. Quick Revision Cheat Sheet](#14-quick-revision-cheat-sheet)

---

## 1. Essential Shortcuts — Original Notes

### `cd ..` — Move up one directory

```bash
cd ..
```

Moves from the current directory to its parent directory.

Example:

```text
/home/user/Documents → /home/user
```

### `Ctrl + A` — Beginning of the line

Moves the cursor to the beginning of the current command line.

### `Ctrl + E` — End of the line

Moves the cursor to the end of the current command line.

### `Ctrl + U` — Delete before the cursor

Deletes the text between the beginning of the line and the cursor.

### `Ctrl + K` — Delete after the cursor

Deletes the text between the cursor and the end of the line.

### `Ctrl + W` — Delete the previous word

Deletes the word immediately before the cursor.

### `Alt + Backspace` — Delete the previous word

Usually deletes the previous word, depending on your terminal and shell configuration.

### `Ctrl + Y` — Restore deleted text

Yanks text from the shell's kill buffer, such as text removed using `Ctrl + U` or `Ctrl + K`.

### Aliases — Create command shortcuts

An alias gives a frequently used command a shorter name.

```bash
alias ll='ls -lah'
alias c='clear'
alias ..='cd ..'
```

Use them like this:

```bash
ll
c
..
```

These aliases normally last only for the current shell session unless saved in your shell configuration.

### `!!` — Repeat the previous command

```bash
!!
```

Example:

```bash
apt update
sudo !!
```

The second command repeats the previous command with `sudo`. Only do this when you intend to rerun that command.

---

## 2. More Important Keyboard Shortcuts

These are the next shortcuts worth learning.

| Shortcut | What it does |
|---|---|
| `Ctrl + R` | Search command history interactively |
| `Ctrl + L` | Clear the visible terminal screen |
| `Ctrl + C` | Interrupt the foreground process |
| `Ctrl + Z` | Suspend the foreground process |
| `Ctrl + D` | Send EOF; often exits an interactive shell |
| `Ctrl + P` | Recall the previous history entry |
| `Ctrl + N` | Move to the next history entry |
| `Alt + .` | Insert the previous command's last argument |
| `Tab` | Complete a command, filename, or path |
| `Shift + Page Up` | Scroll up in some terminal emulators |
| `Shift + Page Down` | Scroll down in some terminal emulators |

**Important distinction:**

- `Ctrl + C` interrupts a foreground command.
- `Ctrl + Z` suspends a foreground job.
- `Ctrl + D` sends an end-of-input signal; it does not simply clear the screen.

Some shortcuts vary by shell and terminal configuration.

---

## 3. Bash History Tricks

### Search previous commands with `Ctrl + R`

Press `Ctrl + R`, then type a few characters from a command you previously used.

For example, search for:

```text
nmap
```

The terminal searches your command history for a match.

- Press `Ctrl + R` again to find older matches.
- Press `Enter` to execute the displayed command.
- Edit the command before executing if you need to change it.

### Repeat the previous command with `!!`

```bash
!!
```

Useful when you need to repeat a command, but check it before adding elevated privileges or repeating destructive operations.

### Reuse the previous command's last argument with `!$`

```bash
mkdir linux-lab
cd !$
```

The second command expands to:

```bash
cd linux-lab
```

This is handy when you create a directory and immediately enter it.

### View recent command history

```bash
history
history 20
```

Displays your command history or a recent subset of it.

### Clear the visible screen

```bash
clear
```

Or press `Ctrl + L`.

**Remember:** Clearing the screen does not necessarily erase your command history.

---

## 4. Navigation Shortcuts

| Command | Purpose |
|---|---|
| `pwd` | Print the current working directory |
| `cd ..` | Move up one directory |
| `cd ../..` | Move up two directories |
| `cd ~` | Go to your home directory |
| `cd -` | Return to the previous directory |
| `cd /` | Go to the filesystem root |
| `ls -lah` | List files, including hidden files, with details |
| `ls -lt` | List files by modification time, newest first |
| `tree` | Display a directory tree, if installed |

### Example workflow

```bash
pwd
ls -lah
cd ..
cd -
```

**Pro tip:** Use `cd -` when switching between two directories repeatedly.

---

## 5. Tab Completion

Tab completion saves typing and reduces mistakes.

Instead of typing a full path, type part of it and press `Tab`.

```bash
cd /etc/ssh
```

You can begin with:

```bash
cd /et
```

Press `Tab` to complete the path if it is unambiguous. If multiple matches exist, pressing `Tab` twice often shows available options.

### Use it for

- Long directory paths.
- Filenames.
- Command names.
- Available commands and, in many shells, command arguments.

**Habit to build:** Press `Tab` before manually typing a long path.

---

## 6. Command Chaining

### `&&` — Run the next command only on success

```bash
mkdir linux-lab && cd linux-lab
```

If directory creation succeeds, the shell enters the directory.

### `||` — Run the next command if the previous command fails

```bash
cd /missing-directory || echo "Directory not found"
```

### `;` — Run commands sequentially

```bash
pwd; whoami; date
```

The next command runs regardless of whether the previous command succeeded.

### Combine multiple operations

```bash
mkdir -p reports && cd reports && touch notes.txt
```

**Remember:** Command chaining saves time, but `&&` only checks the previous command's exit status. It does not guarantee that the intended result is correct.

---

## 7. Pipes and Redirection

### Pipe: `|`

Passes one command's standard output to another command's standard input.

```bash
ls -lah | less
```

Useful for viewing lengthy output page by page.

```bash
ps aux | grep ssh
```

Searches process-listing output for lines containing `ssh`. It may also match the `grep` command itself.

### Overwrite a file: `>`

```bash
ip addr > network-info.txt
```

Writes standard output to a file, replacing its existing contents.

### Append to a file: `>>`

```bash
date >> activity.log
```

Adds the output to the end of the file.

### Save errors: `2>`

```bash
find /etc -name "*.conf" 2> errors.txt
```

Redirects standard error to `errors.txt`.

**Warning:** Be careful with `>` because it can overwrite important data.

---

## 8. Faster Searching and File Inspection

### Search filenames with `find`

```bash
find . -type f -name "*.txt"
```

Finds regular files ending in `.txt` under the current directory.

### Search file contents with `grep`

```bash
grep -in "error" application.log
```

- `-i`: Ignore case.
- `-n`: Show matching line numbers.

### View a file page by page

```bash
less large-file.txt
```

Inside `less`:

| Key | Action |
|---|---|
| `/text` | Search forward for text |
| `n` | Next match |
| `N` | Previous match |
| `q` | Quit |

### View the first or last lines

```bash
head -n 20 file.txt
tail -n 20 file.txt
```

### Follow a growing log

```bash
tail -f application.log
```

Press `Ctrl + C` to stop following the log.

---

## 9. Aliases and Functions

### Create aliases

```bash
alias ll='ls -lah'
alias c='clear'
alias ..='cd ..'
```

### Make aliases persistent in Bash

Open your Bash configuration:

```bash
nano ~/.bashrc
```

Add your aliases, save the file, and reload the configuration:

```bash
source ~/.bashrc
```

### Create a function to make and enter a directory

```bash
mkcd() {
    mkdir -p -- "$1" && cd -- "$1"
}
```

Usage:

```bash
mkcd linux-lab
```

This creates the directory and enters it if creation succeeds.

---

## 10. Process and Job Control

### List processes

```bash
ps aux
```

### Monitor running processes

```bash
top
```

### Suspend a foreground job

Press `Ctrl + Z`, then list suspended or background jobs:

```bash
jobs
```

Resume the most recent job in the foreground:

```bash
fg
```

Resume a suspended job in the background:

```bash
bg
```

### Run a command in the background

```bash
sleep 60 &
```

**Caution:** Do not terminate unfamiliar processes without first identifying what they do.

---

## 11. Cybersecurity Workflow Shortcuts

Useful for authorized labs, CTFs, and system administration.

### Check your environment

```bash
whoami
pwd
ip addr
ip route
```

### Inspect listening sockets

```bash
ss -lntup
```

Lists listening TCP and UDP sockets. Some process details may require elevated privileges.

### Find a command's location

```bash
command -v python3
command -v nmap
```

### Check a file's type

```bash
file suspicious-file
```

Identifies the file type based on available information; it does not prove the file is safe.

### Calculate a file's SHA-256 hash

```bash
sha256sum file.txt
```

Useful for integrity checks and comparing files against trusted hashes.

### Save command output for later analysis

```bash
ip addr > network-enumeration.txt
```

### Get command help

```bash
man grep
grep --help
```

Press `q` to exit most manual pages.

**Safety rule:** Only scan or test systems you own or have explicit permission to assess.

---

## 12. Common Mistakes

| Mistake | Better approach |
|---|---|
| Typing long paths manually | Use `Tab` completion |
| Retyping long commands | Use `Ctrl + R` |
| Confusing `Ctrl + C` and `Ctrl + Z` | Interrupt versus suspend |
| Accidentally overwriting a file | Check the destination before using `>` |
| Running commands from the wrong directory | Check with `pwd` |
| Using `sudo` automatically | Understand why elevated privileges are needed |
| Copying commands without understanding them | Read the relevant command help |
| Deleting files without checking | Inspect the target before removal |

---

## 13. Practice Challenge

Run this in your own Linux environment:

```bash
mkdir -p ~/linux-speed-lab/reports &&
cd ~/linux-speed-lab &&
touch notes.txt report.txt &&
printf "SSH service running\nHTTP service running\n" > notes.txt &&
grep -in "ssh" notes.txt &&
sha256sum notes.txt
```

This practises directory creation, navigation, file creation, redirection, searching, and hashing.

Then practise the following without looking at the notes:

- [ ] Move to the parent directory and return to the previous one.
- [ ] Find a previous command using `Ctrl + R`.
- [ ] Complete a path using `Tab`.
- [ ] Create an alias.
- [ ] Chain three commands using `&&`.
- [ ] Search a file using `grep`.
- [ ] Inspect a long file using `less`.
- [ ] Save output using `>` and append using `>>`.
- [ ] Inspect listening sockets using `ss`.
- [ ] Calculate a file hash using `sha256sum`.

---

## 14. Quick Revision Cheat Sheet

| Goal | Shortcut / Command |
|---|---|
| Beginning of command line | `Ctrl + A` |
| End of command line | `Ctrl + E` |
| Delete before cursor | `Ctrl + U` |
| Delete after cursor | `Ctrl + K` |
| Delete previous word | `Ctrl + W` |
| Restore deleted text | `Ctrl + Y` |
| Search command history | `Ctrl + R` |
| Repeat previous command | `!!` |
| Reuse previous last argument | `!$` |
| Clear visible terminal | `Ctrl + L` |
| Complete a path | `Tab` |
| Move up a directory | `cd ..` |
| Return to previous directory | `cd -` |
| Run next command on success | `&&` |
| Run next command on failure | `||` |
| Pass output to another command | `|` |
| Overwrite a file with output | `>` |
| Append output to a file | `>>` |
| Search text | `grep` |
| Find files | `find` |
| View output page by page | `less` |
| Follow a growing log | `tail -f` |
| Inspect listening sockets | `ss -lntup` |
| Calculate SHA-256 | `sha256sum` |

> **Priority order:** Master the original shortcuts first, then learn `Ctrl + R`, `Tab`, `cd -`, `&&`, pipes, `grep`, and `less`. Practise them while solving Linux labs so they become automatic.