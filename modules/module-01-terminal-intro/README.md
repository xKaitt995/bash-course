# Module 1: Introduction to the Terminal

Learn terminal fundamentals and get comfortable with the command line.

## Table of Contents

1. [What is the Terminal?](#what-is-the-terminal)
2. [Bash vs Other Shells](#bash-vs-other-shells)
3. [Understanding the Prompt](#understanding-the-prompt)
4. [Getting Help](#getting-help)
5. [Terminal Shortcuts](#terminal-shortcuts)

---

## What is the Terminal?

### Definitions

**Terminal**: Text-based interface to interact with your computer
**Shell**: Program that interprets and executes commands
**Bash**: "Bourne Again Shell" - most popular shell

### Why Use the Terminal?

✅ **Power**: Direct control over your system
✅ **Speed**: Faster than clicking through GUIs
✅ **Automation**: Script repetitive tasks
✅ **Remote Access**: Control servers via SSH
✅ **DevOps**: Essential for development and operations

### Terminal vs GUI

| Terminal | GUI |
|----------|-----|
| Text-based | Visual |
| Fast | Slower |
| Scriptable | Manual |
| Less resources | More resources |
| Universal | Platform-specific |

---

## Bash vs Other Shells

### Common Shells

**Bash** (Bourne Again Shell)
- Most widespread
- Default on many Linux distributions
- Great for scripting

**Zsh** (Z Shell)
- Modern features
- Better autocompletion
- macOS default since Catalina

**Fish** (Friendly Interactive Shell)
- User-friendly
- Syntax highlighting
- Not POSIX compliant

**Sh** (Bourne Shell)
- Original Unix shell
- POSIX standard
- Basic features

### Check Your Shell

```bash
# Current shell
echo $SHELL

# Available shells
cat /etc/shells

# Switch to bash
bash

# Bash version
bash --version
```

---

## Understanding the Prompt

### Prompt Anatomy

```
username@hostname:~$
```

- `username`: Your login name
- `@`: Separator
- `hostname`: Computer name
- `:`: Separator
- `~`: Current directory (~ = home)
- `$`: Regular user (`#` for root)

### Prompt Examples

```bash
# Regular user
leandro@macbook:~$

# Root user
root@server:/home#

# Custom prompt
[leandro@server /var/www]$
```

### Customize Your Prompt

```bash
# Simple prompt
export PS1="$ "

# Colorful prompt
export PS1="\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ "

# Add to .bashrc to make permanent
echo 'export PS1="\u@\h:\w\$ "' >> ~/.bashrc
```

---

## Getting Help

### Man Pages

```bash
# Open manual page
man ls

# Search in man pages
man -k search_term

# Navigate man pages:
# Space: Next page
# b: Previous page
# /: Search
# q: Quit
```

### --help Flag

```bash
# Quick help
ls --help
grep --help
find --help

# More concise than man pages
```

### Info Command

```bash
# GNU info pages
info bash
info coreutils

# Often more detailed than man pages
```

### Online Resources

```bash
# explainshell.com
# Paste commands to get explanations

# tldr pages
# Community-driven simplified man pages
tldr ls
```

---

## Terminal Shortcuts

### Navigation Shortcuts

```bash
Ctrl + A    # Move to beginning of line
Ctrl + E    # Move to end of line
Ctrl + ←    # Move backward one word
Ctrl + →    # Move forward one word
```

### Editing Shortcuts

```bash
Ctrl + U    # Cut from cursor to beginning
Ctrl + K    # Cut from cursor to end
Ctrl + W    # Cut previous word
Ctrl + Y    # Paste cut text
```

### Process Control

```bash
Ctrl + C    # Interrupt (kill) current process
Ctrl + Z    # Suspend current process
Ctrl + D    # Exit/logout (EOF)
Ctrl + L    # Clear screen (same as 'clear')
```

### History Navigation

```bash
↑ / ↓       # Navigate command history
Ctrl + R    # Reverse search history
Ctrl + G    # Cancel reverse search
!!          # Repeat last command
!$          # Last argument of previous command
```

---

## Basic Commands

### Essential Commands

```bash
# Print working directory
pwd

# List files
ls
ls -la      # Detailed list

# Change directory
cd /path/to/dir
cd          # Go to home
cd ..       # Go up one level
cd -        # Go to previous directory

# Clear screen
clear
# Or: Ctrl + L

# Exit terminal
exit
# Or: Ctrl + D
```

### Echo and Print

```bash
# Print text
echo "Hello, World!"

# Print with newline
echo -e "Line 1\nLine 2"

# Print without newline
echo -n "No newline"
```

### Date and Time

```bash
# Current date and time
date

# Custom format
date "+%Y-%m-%d %H:%M:%S"

# Unix timestamp
date +%s
```

---

## Command Structure

### Basic Syntax

```
command [options] [arguments]
```

Examples:
```bash
ls                  # Command only
ls -l               # Command + option
ls -l /home         # Command + option + argument
ls -la /home        # Command + multiple options + argument
```

### Options

**Short options** (single dash):
```bash
ls -l               # Long format
ls -a               # Show hidden files
ls -la              # Combine options
```

**Long options** (double dash):
```bash
ls --all            # Same as -a
ls --human-readable # Same as -h
ls --help           # Show help
```

---

## Environment Variables

### View Variables

```bash
# Print specific variable
echo $HOME
echo $USER
echo $PATH

# List all variables
env
printenv
```

### Common Variables

```bash
$HOME       # Home directory
$USER       # Username
$SHELL      # Current shell
$PATH       # Executable search paths
$PWD        # Current directory
$OLDPWD     # Previous directory
```

### Set Variables

```bash
# Temporary (current session)
MY_VAR="value"
echo $MY_VAR

# Export (available to child processes)
export MY_VAR="value"

# Permanent (add to .bashrc)
echo 'export MY_VAR="value"' >> ~/.bashrc
```

---

## Best Practices

### Do's

✅ Use tab completion
✅ Learn keyboard shortcuts
✅ Read man pages
✅ Use clear, descriptive names
✅ Keep commands on single lines when possible

### Don'ts

❌ Don't run unknown commands as root
❌ Don't ignore error messages
❌ Don't use spaces in filenames
❌ Don't paste commands without understanding them

---

## Quick Reference

```bash
# Help
man command
command --help

# Navigation
pwd                 # Print working directory
cd /path            # Change directory
ls                  # List files

# Variables
echo $VAR           # Print variable
export VAR="value"  # Set and export

# Shortcuts
Ctrl + C            # Kill process
Ctrl + L            # Clear screen
Ctrl + R            # Search history
Tab                 # Autocomplete
```

---

**Next:** Module 2 - Master file system navigation and operations!
