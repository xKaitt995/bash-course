# Module 5: Control Flow and Functions

Master conditional logic, loops, and functions in Bash.

## Table of Contents

1. [Conditional Statements](#conditional-statements)
2. [Loops](#loops)
3. [Functions](#functions)
4. [Arrays](#arrays)
5. [Error Handling](#error-handling)

---

## Conditional Statements

### if Statement

```bash
if [ condition ]; then
    # commands
fi

# Example
if [ $AGE -gt 18 ]; then
    echo "Adult"
fi
```

### if-else

```bash
if [ condition ]; then
    # if true
else
    # if false
fi

# Example
if [ -f "file.txt" ]; then
    echo "File exists"
else
    echo "File not found"
fi
```

### if-elif-else

```bash
if [ condition1 ]; then
    # first condition
elif [ condition2 ]; then
    # second condition
else
    # all false
fi

# Example
if [ $SCORE -ge 90 ]; then
    echo "A"
elif [ $SCORE -ge 80 ]; then
    echo "B"
elif [ $SCORE -ge 70 ]; then
    echo "C"
else
    echo "F"
fi
```

### case Statement

```bash
case $VAR in
    pattern1)
        # commands
        ;;
    pattern2)
        # commands
        ;;
    *)
        # default
        ;;
esac

# Example
case $CHOICE in
    1)
        echo "Option 1"
        ;;
    2)
        echo "Option 2"
        ;;
    3)
        echo "Option 3"
        ;;
    *)
        echo "Invalid option"
        ;;
esac
```

### Test Commands

**Single bracket [ ]:**
```bash
if [ condition ]; then
    echo "True"
fi
```

**Double bracket [[ ]]:** (preferred, more features)
```bash
if [[ condition ]]; then
    echo "True"
fi
```

**Logical operators:**
```bash
# AND
if [ $A -gt 0 ] && [ $B -lt 100 ]; then
if [[ $A -gt 0 && $B -lt 100 ]]; then

# OR
if [ $A -eq 1 ] || [ $B -eq 2 ]; then
if [[ $A -eq 1 || $B -eq 2 ]]; then

# NOT
if [ ! -f file.txt ]; then
if [[ ! -f file.txt ]]; then
```

---

## Loops

### for Loop

```bash
# Iterate over list
for item in item1 item2 item3; do
    echo $item
done

# Iterate over files
for file in *.txt; do
    echo "Processing $file"
done

# C-style for loop
for ((i=0; i<10; i++)); do
    echo $i
done

# Range
for i in {1..10}; do
    echo $i
done

# Step
for i in {0..100..10}; do
    echo $i
done
```

### while Loop

```bash
# Basic while
while [ condition ]; do
    # commands
done

# Example: count to 10
COUNT=1
while [ $COUNT -le 10 ]; do
    echo $COUNT
    ((COUNT++))
done

# Read file line by line
while read line; do
    echo "Line: $line"
done < file.txt

# Infinite loop
while true; do
    echo "Press Ctrl+C to stop"
    sleep 1
done
```

### until Loop

```bash
# Loop until condition is true
until [ condition ]; do
    # commands
done

# Example
COUNT=0
until [ $COUNT -gt 5 ]; do
    echo $COUNT
    ((COUNT++))
done
```

### Loop Control

```bash
# break - exit loop
for i in {1..10}; do
    if [ $i -eq 5 ]; then
        break
    fi
    echo $i
done

# continue - skip to next iteration
for i in {1..10}; do
    if [ $i -eq 5 ]; then
        continue
    fi
    echo $i
done
```

---

## Functions

### Defining Functions

```bash
# Method 1
function_name() {
    # commands
}

# Method 2
function function_name {
    # commands
}

# Example
greet() {
    echo "Hello, $1!"
}

greet "Leandro"    # Output: Hello, Leandro!
```

### Function Arguments

```bash
my_function() {
    echo "First arg: $1"
    echo "Second arg: $2"
    echo "All args: $@"
    echo "Number of args: $#"
}

my_function arg1 arg2 arg3
```

### Return Values

```bash
# Return exit status (0-255)
is_even() {
    if [ $(($1 % 2)) -eq 0 ]; then
        return 0    # true
    else
        return 1    # false
    fi
}

if is_even 4; then
    echo "Even"
fi

# Return string via echo
get_greeting() {
    echo "Hello, World!"
}

GREETING=$(get_greeting)
echo $GREETING
```

### Local Variables

```bash
my_function() {
    local LOCAL_VAR="local"
    GLOBAL_VAR="global"
}

my_function
echo $LOCAL_VAR    # Empty
echo $GLOBAL_VAR   # global
```

---

## Arrays

### Indexed Arrays

```bash
# Create array
FRUITS=("apple" "banana" "orange")

# Access elements
echo ${FRUITS[0]}      # apple
echo ${FRUITS[1]}      # banana

# All elements
echo ${FRUITS[@]}

# Array length
echo ${#FRUITS[@]}

# Add element
FRUITS+=("grape")

# Iterate
for fruit in "${FRUITS[@]}"; do
    echo $fruit
done
```

### Associative Arrays

```bash
# Declare associative array
declare -A COLORS

# Assign values
COLORS[red]="#FF0000"
COLORS[green]="#00FF00"
COLORS[blue]="#0000FF"

# Access
echo ${COLORS[red]}

# All keys
echo ${!COLORS[@]}

# All values
echo ${COLORS[@]}

# Iterate
for key in "${!COLORS[@]}"; do
    echo "$key: ${COLORS[$key]}"
done
```

---

## Error Handling

### Exit Codes

```bash
# Check last command exit code
if [ $? -eq 0 ]; then
    echo "Success"
else
    echo "Failed"
fi

# Set custom exit code
exit 0    # Success
exit 1    # Failure
```

### set Options

```bash
# Exit on error
set -e

# Exit on undefined variable
set -u

# Pipe failure
set -o pipefail

# Combined (recommended)
set -euo pipefail
```

### trap Command

```bash
# Cleanup on exit
cleanup() {
    echo "Cleaning up..."
    rm -f /tmp/tempfile
}

trap cleanup EXIT

# Handle interrupt
trap "echo 'Interrupted!'; exit" INT
```

---

## Complete Example

```bash
#!/bin/bash
set -euo pipefail

# Backup script
# Usage: ./backup.sh source destination

# Check arguments
if [ $# -ne 2 ]; then
    echo "Usage: $0 source destination"
    exit 1
fi

SOURCE=$1
DEST=$2

# Validate source
if [ ! -d "$SOURCE" ]; then
    echo "Error: Source directory not found"
    exit 1
fi

# Create destination
mkdir -p "$DEST"

# Backup function
backup_files() {
    local src=$1
    local dst=$2
    local count=0
    
    for file in "$src"/*; do
        if [ -f "$file" ]; then
            cp "$file" "$dst/"
            ((count++))
        fi
    done
    
    echo $count
}

# Run backup
echo "Starting backup..."
FILES_COPIED=$(backup_files "$SOURCE" "$DEST")
echo "Backed up $FILES_COPIED files"
echo "Backup complete!"
```

---

## Quick Reference

```bash
# if statement
if [ condition ]; then
    commands
fi

# case statement
case $VAR in
    pattern) commands;;
esac

# for loop
for i in 1 2 3; do
    echo $i
done

# while loop
while [ condition ]; do
    commands
done

# Function
func() {
    echo "Args: $@"
    return 0
}

# Array
ARR=("a" "b" "c")
echo ${ARR[0]}

# Error handling
set -e
exit 1
```

---

**Next:** Module 6 - Learn advanced scripting and automation!
