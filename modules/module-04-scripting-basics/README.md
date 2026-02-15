# Module 4: Bash Scripting Fundamentals

Learn to write Bash scripts and automate tasks.

## Table of Contents

1. [Creating and Running Scripts](#creating-and-running-scripts)
2. [Variables](#variables)
3. [Command Substitution](#command-substitution)
4. [User Input](#user-input)
5. [Operators](#operators)

---

## Creating and Running Scripts

### Your First Script

```bash
#!/bin/bash
# My first script

echo "Hello, World!"
```

**Create and run:**
```bash
# Create file
nano hello.sh

# Make executable
chmod +x hello.sh

# Run script
./hello.sh
```

### Shebang (#!)

```bash
#!/bin/bash           # Use Bash
#!/usr/bin/env bash   # Find Bash in PATH
#!/bin/sh             # Use sh
#!/usr/bin/python3    # Use Python
```

### Running Scripts

```bash
# Method 1: Execute directly (needs chmod +x)
./script.sh

# Method 2: Invoke bash
bash script.sh

# Method 3: Source (runs in current shell)
source script.sh
. script.sh
```

---

## Variables

### Variable Assignment

```bash
# No spaces around =
NAME="Leandro"
AGE=25
PATH_TO_FILE="/home/user/file.txt"

# Use variables
echo $NAME
echo ${NAME}    # Preferred
```

### Variable Rules

```bash
# Valid variable names
my_var="value"
MyVar="value"
MY_VAR="value"
var123="value"

# Invalid
2var="value"     # Can't start with number
my-var="value"   # No hyphens
my var="value"   # No spaces
```

### Variable Types

**String variables:**
```bash
NAME="John Doe"
MESSAGE='Hello, World!'

# Single vs double quotes
SINGLE='$NAME'    # Literal: $NAME
DOUBLE="$NAME"    # Expands: John Doe
```

**Numeric variables:**
```bash
COUNT=10
TOTAL=100

# Arithmetic
RESULT=$((COUNT + TOTAL))
echo $RESULT    # 110
```

**Array variables:**
```bash
# Indexed arrays
FRUITS=("apple" "banana" "orange")
echo ${FRUITS[0]}      # apple
echo ${FRUITS[@]}      # All elements
echo ${#FRUITS[@]}     # Length

# Associative arrays
declare -A COLORS
COLORS[red]="#FF0000"
COLORS[green]="#00FF00"
echo ${COLORS[red]}
```

### Environment Variables

```bash
# Export to child processes
export VAR="value"

# Common environment variables
echo $HOME        # Home directory
echo $USER        # Username
echo $PWD         # Current directory
echo $SHELL       # Current shell
echo $PATH        # Executable paths

# Set PATH
export PATH=$PATH:/new/path
```

### Special Variables

```bash
$0    # Script name
$1-$9 # Arguments 1-9
$#    # Number of arguments
$@    # All arguments (as separate)
$*    # All arguments (as single)
$$    # Process ID
$?    # Exit status of last command
$!    # PID of last background process
```

---

## Command Substitution

### Capturing Command Output

**Modern syntax (backticks deprecated):**
```bash
# Preferred
CURRENT_DIR=$(pwd)
DATE=$(date +%Y-%m-%d)
FILES=$(ls)

# Old style (avoid)
DIR=`pwd`
```

### Examples

```bash
#!/bin/bash

# Get current user
USER=$(whoami)
echo "Hello, $USER"

# Count files
FILE_COUNT=$(ls | wc -l)
echo "Files: $FILE_COUNT"

# System info
KERNEL=$(uname -r)
echo "Kernel: $KERNEL"
```

---

## User Input

### read Command

```bash
# Basic input
read NAME
echo "Hello, $NAME"

# With prompt
read -p "Enter your name: " NAME

# Silent input (passwords)
read -sp "Enter password: " PASS
echo

# Timeout
read -t 5 -p "Quick! Enter something: " INPUT

# Multiple variables
read -p "Enter first and last name: " FIRST LAST

# Default value
read -p "Enter name [default]: " NAME
NAME=${NAME:-default}
```

### Script Arguments

```bash
#!/bin/bash

# $1, $2, etc. are positional parameters
echo "Script name: $0"
echo "First argument: $1"
echo "Second argument: $2"
echo "All arguments: $@"
echo "Number of arguments: $#"

# Check if argument provided
if [ -z "$1" ]; then
    echo "No argument provided"
    exit 1
fi
```

**Usage:**
```bash
./script.sh arg1 arg2 arg3
# $0 = ./script.sh
# $1 = arg1
# $2 = arg2
# $3 = arg3
```

---

## Operators

### Arithmetic Operators

```bash
# Arithmetic expansion
RESULT=$((5 + 3))      # 8
RESULT=$((10 - 4))     # 6
RESULT=$((6 * 7))      # 42
RESULT=$((20 / 4))     # 5
RESULT=$((17 % 5))     # 2 (modulo)

# Increment/decrement
COUNT=0
((COUNT++))     # 1
((COUNT--))     # 0
((COUNT+=5))    # 5
((COUNT*=2))    # 10
```

### let Command

```bash
let "a = 5 + 3"
let "b = a * 2"
echo $b    # 16
```

### expr Command

```bash
# Old style (avoid)
RESULT=$(expr 5 + 3)
echo $RESULT    # 8
```

### String Operators

```bash
# Concatenation
FIRST="Hello"
LAST="World"
FULL="$FIRST $LAST"

# Length
STR="Hello"
echo ${#STR}    # 5

# Substring
STR="Hello World"
echo ${STR:0:5}    # Hello
echo ${STR:6}      # World

# Replacement
STR="Hello World"
echo ${STR/World/Universe}    # Hello Universe
echo ${STR//o/0}              # Hell0 W0rld
```

### Comparison Operators

**Numeric comparison:**
```bash
# Integer comparisons
-eq    # Equal
-ne    # Not equal
-gt    # Greater than
-lt    # Less than
-ge    # Greater or equal
-le    # Less or equal

# Example
if [ $AGE -gt 18 ]; then
    echo "Adult"
fi
```

**String comparison:**
```bash
==    # Equal
!=    # Not equal
<     # Less than
>     # Greater than
-z    # Empty string
-n    # Not empty

# Example
if [ "$NAME" == "John" ]; then
    echo "Hello, John"
fi
```

**File test operators:**
```bash
-e    # Exists
-f    # Is a file
-d    # Is a directory
-r    # Readable
-w    # Writable
-x    # Executable
-s    # Not empty

# Example
if [ -f "file.txt" ]; then
    echo "File exists"
fi
```

---

## Complete Script Example

```bash
#!/bin/bash

# System information script
# Author: Leandro Narros

# Variables
HOSTNAME=$(hostname)
KERNEL=$(uname -r)
UPTIME=$(uptime -p)

# Get user input
read -p "Enter your name: " USERNAME

# Display info
echo "=================="
echo "System Information"
echo "=================="
echo "Hostname: $HOSTNAME"
echo "Kernel: $KERNEL"
echo "Uptime: $UPTIME"
echo "User: $USERNAME"
echo "Date: $(date)"

# Check if file exists
FILE="$HOME/.bashrc"
if [ -f "$FILE" ]; then
    LINES=$(wc -l < "$FILE")
    echo ".bashrc has $LINES lines"
fi

echo "Script completed!"
```

---

## Best Practices

### Do's

✅ Use `${VAR}` instead of `$VAR`
✅ Quote variables: `"$VAR"`
✅ Use `$(command)` not backticks
✅ Check exit codes
✅ Add comments
✅ Use meaningful variable names
✅ Make scripts executable
✅ Include shebang

### Don'ts

❌ Don't use spaces in variable assignment
❌ Don't forget to quote strings
❌ Don't use uppercase for local variables
❌ Don't trust user input without validation
❌ Don't ignore errors

---

## Quick Reference

```bash
# Variables
VAR="value"
echo $VAR
echo ${VAR}

# Command substitution
OUT=$(command)

# User input
read -p "Prompt: " VAR

# Arguments
$1 $2 $3...
$@ $# $0

# Arithmetic
$((5 + 3))
((COUNT++))

# String ops
${#STR}          # Length
${STR:0:5}       # Substring
${STR/old/new}   # Replace

# Comparisons
[ $A -eq $B ]    # Numeric
[ "$A" == "$B" ] # String
[ -f file ]      # File test
```

---

**Next:** Module 5 - Learn control flow and functions!
