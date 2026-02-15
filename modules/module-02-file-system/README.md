# Module 2: File System and Navigation

Master file system structure and learn to navigate with confidence.

## Table of Contents

1. [File System Structure](#file-system-structure)
2. [Navigation Commands](#navigation-commands)
3. [File and Directory Operations](#file-and-directory-operations)
4. [File Permissions](#file-permissions)
5. [Finding Files](#finding-files)

---

## File System Structure

### Linux/Unix File System Hierarchy

```
/                   # Root directory
├── bin/           # Essential binaries
├── boot/          # Boot files
├── dev/           # Device files
├── etc/           # Configuration files
├── home/          # User home directories
├── lib/           # System libraries
├── media/         # Removable media
├── mnt/           # Mount points
├── opt/           # Optional software
├── proc/          # Process information
├── root/          # Root user home
├── sbin/          # System binaries
├── srv/           # Service data
├── tmp/           # Temporary files
├── usr/           # User programs
└── var/           # Variable data (logs, etc.)
```

### Important Directories

```bash
/home/username      # Your files
/etc                # System config
/var/log            # Log files
/tmp                # Temp files (cleared on reboot)
/usr/bin            # User programs
/usr/local          # Locally installed software
```

---

## Navigation Commands

### pwd - Print Working Directory

```bash
# Show current directory
pwd
# Output: /home/leandro/projects
```

### cd - Change Directory

```bash
# Go to specific directory
cd /home/leandro/documents

# Go to home directory
cd
cd ~
cd $HOME

# Go up one level
cd ..

# Go up two levels
cd ../..

# Go to previous directory
cd -

# Go to subdirectory
cd subfolder
cd ./subfolder    # Same thing
```

### ls - List Directory Contents

```bash
# Basic list
ls

# Long format (detailed)
ls -l

# Show hidden files
ls -a

# Human-readable sizes
ls -lh

# Sort by modification time
ls -lt

# Reverse order
ls -lr

# Combined options
ls -lah

# List specific directory
ls /var/log

# Recursive list
ls -R
```

### Understanding ls -l Output

```
-rw-r--r-- 1 leandro users 4096 Feb 14 10:30 file.txt
│││││││││  │ │       │     │    │           │
│││││││││  │ │       │     │    │           └─ filename
│││││││││  │ │       │     │    └─ modification date/time
│││││││││  │ │       │     └─ size in bytes
│││││││││  │ │       └─ group
│││││││││  │ └─ owner
│││││││││  └─ number of hard links
││││││││└─ execute (other)
│││││││└─ write (other)
││││││└─ read (other)
│││││└─ execute (group)
││││└─ write (group)
│││└─ read (group)
││└─ execute (owner)
│└─ write (owner)
└─ read (owner/file type)
```

---

## File and Directory Operations

### mkdir - Create Directories

```bash
# Create directory
mkdir mydir

# Create multiple directories
mkdir dir1 dir2 dir3

# Create parent directories
mkdir -p parent/child/grandchild

# Create with permissions
mkdir -m 755 mydir
```

### touch - Create Files

```bash
# Create empty file
touch file.txt

# Create multiple files
touch file1.txt file2.txt file3.txt

# Update timestamp
touch existing-file.txt
```

### cp - Copy Files/Directories

```bash
# Copy file
cp source.txt destination.txt

# Copy to directory
cp file.txt /path/to/directory/

# Copy multiple files
cp file1.txt file2.txt /destination/

# Copy directory recursively
cp -r sourcedir/ destdir/

# Preserve attributes
cp -p file.txt copy.txt

# Interactive (ask before overwrite)
cp -i file.txt existing.txt

# Verbose output
cp -v file.txt copy.txt
```

### mv - Move/Rename

```bash
# Rename file
mv oldname.txt newname.txt

# Move file
mv file.txt /path/to/destination/

# Move multiple files
mv file1.txt file2.txt /destination/

# Move directory
mv olddir/ newdir/

# Interactive mode
mv -i file.txt destination.txt
```

### rm - Remove Files/Directories

```bash
# Remove file
rm file.txt

# Remove multiple files
rm file1.txt file2.txt file3.txt

# Interactive mode
rm -i file.txt

# Remove directory
rm -r directory/

# Force removal (no prompts)
rm -f file.txt

# Remove empty directory
rmdir emptydir/

# Dangerous: Remove everything (DO NOT USE WITHOUT CARE!)
rm -rf /   # NEVER RUN THIS!
```

---

## File Permissions

### Permission Types

- **r** (read): View contents
- **w** (write): Modify contents
- **x** (execute): Run as program

### Permission Groups

- **Owner** (u): File creator
- **Group** (g): File's group
- **Others** (o): Everyone else

### chmod - Change Permissions

**Symbolic mode:**
```bash
# Add execute for owner
chmod u+x script.sh

# Remove write for group
chmod g-w file.txt

# Add read for all
chmod a+r file.txt

# Set exact permissions
chmod u=rwx,g=rx,o=r file.txt
```

**Numeric mode:**
```bash
# rwx r-x r--
chmod 754 file.txt

# Permission values:
# r = 4, w = 2, x = 1
# rwx = 7, rw- = 6, r-x = 5, r-- = 4
```

**Common permissions:**
```bash
chmod 755 script.sh    # rwxr-xr-x (executable)
chmod 644 file.txt     # rw-r--r-- (regular file)
chmod 600 private.key  # rw------- (private)
chmod 777 file.txt     # rwxrwxrwx (all access - avoid!)
```

### chown - Change Ownership

```bash
# Change owner
chown newowner file.txt

# Change owner and group
chown newowner:newgroup file.txt

# Recursive change
chown -R owner:group directory/

# Change group only
chgrp newgroup file.txt
```

---

## Finding Files

### find - Search for Files

```bash
# Find by name
find /path -name "filename.txt"

# Case-insensitive search
find /path -iname "*.txt"

# Find directories
find /path -type d -name "dirname"

# Find files
find /path -type f -name "*.sh"

# Find by size
find /path -size +100M     # Larger than 100MB
find /path -size -1M       # Smaller than 1MB

# Find by modification time
find /path -mtime -7       # Modified in last 7 days
find /path -mtime +30      # Modified more than 30 days ago

# Find and execute command
find /path -name "*.txt" -exec cat {} \;

# Find and delete (careful!)
find /path -name "*.tmp" -delete
```

### locate - Quick File Search

```bash
# Find file in database
locate filename

# Case-insensitive
locate -i filename

# Update database
sudo updatedb

# Count matches
locate -c filename
```

### which - Find Command Location

```bash
# Find command path
which bash
which python
which ls
```

### type - Identify Command Type

```bash
# Check command type
type cd        # Shell builtin
type ls        # Alias or file
type python    # File location
```

---

## Wildcards and Patterns

### Glob Patterns

```bash
*               # Match any characters
?               # Match single character
[abc]           # Match a, b, or c
[a-z]           # Match a through z
[!abc]          # Match anything except a, b, c

# Examples
ls *.txt        # All .txt files
ls file?.txt    # file1.txt, fileA.txt
ls [abc]*.txt   # Files starting with a, b, or c
ls file[0-9].txt # file0.txt through file9.txt
```

---

## Quick Reference

```bash
# Navigation
pwd                 # Print working directory
cd /path            # Change directory
cd ~                # Go home
cd ..               # Go up
cd -                # Go to previous

# Listing
ls                  # List files
ls -la              # Detailed list with hidden
ls -lh              # Human-readable sizes

# Operations
mkdir dir           # Create directory
touch file          # Create file
cp src dest         # Copy
mv src dest         # Move/rename
rm file             # Remove file
rm -r dir           # Remove directory

# Permissions
chmod 755 file      # Change permissions
chown user:group    # Change owner

# Finding
find /path -name    # Find files
locate filename     # Quick search
which command       # Find command
```

---

**Next:** Module 3 - Learn to work with file contents and text processing!
