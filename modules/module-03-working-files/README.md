# Module 3: Working with Files

Master text processing, file manipulation, and data transformation.

## Table of Contents

1. [Viewing File Contents](#viewing-file-contents)
2. [Text Manipulation](#text-manipulation)
3. [Redirections and Pipes](#redirections-and-pipes)
4. [File Compression](#file-compression)
5. [Comparing Files](#comparing-files)

---

## Viewing File Contents

### cat - Concatenate and Display

```bash
# Display file
cat file.txt

# Multiple files
cat file1.txt file2.txt

# Number lines
cat -n file.txt

# Show non-printing characters
cat -A file.txt

# Concatenate files
cat file1.txt file2.txt > combined.txt
```

### less - Paginate Output

```bash
# View file with pager
less file.txt

# Navigate:
# Space: Next page
# b: Previous page
# /pattern: Search forward
# ?pattern: Search backward
# n: Next match
# N: Previous match
# q: Quit
# h: Help
```

### head - First Lines

```bash
# First 10 lines (default)
head file.txt

# First N lines
head -n 20 file.txt
head -20 file.txt

# Multiple files
head file1.txt file2.txt

# First N bytes
head -c 100 file.txt
```

### tail - Last Lines

```bash
# Last 10 lines
tail file.txt

# Last N lines
tail -n 20 file.txt

# Follow file (live updates)
tail -f logfile.log

# Follow with retry
tail -F logfile.log

# Last N bytes
tail -c 100 file.txt
```

---

## Text Manipulation

### grep - Search Text

```bash
# Basic search
grep "pattern" file.txt

# Case-insensitive
grep -i "pattern" file.txt

# Recursive search
grep -r "pattern" /path/

# Show line numbers
grep -n "pattern" file.txt

# Invert match (lines NOT matching)
grep -v "pattern" file.txt

# Count matches
grep -c "pattern" file.txt

# Show only matching part
grep -o "pattern" file.txt

# Multiple patterns
grep -E "pattern1|pattern2" file.txt
grep -e "pattern1" -e "pattern2" file.txt

# Whole word only
grep -w "word" file.txt

# Before/after context
grep -B 2 -A 2 "pattern" file.txt
```

### sed - Stream Editor

```bash
# Replace first occurrence per line
sed 's/old/new/' file.txt

# Replace all occurrences
sed 's/old/new/g' file.txt

# Edit file in-place
sed -i 's/old/new/g' file.txt

# Delete lines containing pattern
sed '/pattern/d' file.txt

# Print specific lines
sed -n '10,20p' file.txt

# Multiple substitutions
sed 's/old1/new1/g; s/old2/new2/g' file.txt
```

### awk - Text Processing

```bash
# Print columns
awk '{print $1, $3}' file.txt

# Field separator
awk -F',' '{print $1}' file.csv

# Conditions
awk '$3 > 100' file.txt

# Sum column
awk '{sum += $1} END {print sum}' file.txt

# Print lines matching pattern
awk '/pattern/ {print}' file.txt

# Count lines
awk 'END {print NR}' file.txt
```

### sort - Sort Lines

```bash
# Sort alphabetically
sort file.txt

# Sort numerically
sort -n numbers.txt

# Reverse order
sort -r file.txt

# Sort by column
sort -k2 file.txt

# Unique lines only
sort -u file.txt

# Case-insensitive
sort -f file.txt
```

### uniq - Remove Duplicates

```bash
# Remove consecutive duplicates
uniq file.txt

# Count occurrences
uniq -c file.txt

# Show only duplicates
uniq -d file.txt

# Show only unique lines
uniq -u file.txt

# Note: Often used with sort
sort file.txt | uniq
```

### wc - Word Count

```bash
# Count lines, words, bytes
wc file.txt

# Lines only
wc -l file.txt

# Words only
wc -w file.txt

# Characters only
wc -m file.txt

# Bytes only
wc -c file.txt
```

---

## Redirections and Pipes

### Output Redirection

```bash
# Overwrite file
command > file.txt

# Append to file
command >> file.txt

# Redirect stderr
command 2> error.log

# Redirect both stdout and stderr
command > file.txt 2>&1
command &> file.txt

# Discard output
command > /dev/null
command 2> /dev/null
command &> /dev/null
```

### Input Redirection

```bash
# Read from file
command < input.txt

# Here documents
cat << EOF > file.txt
Line 1
Line 2
EOF

# Here strings
grep "pattern" <<< "text to search"
```

### Pipes

```bash
# Basic pipe
ls -l | grep "pdf"

# Multiple pipes
cat file.txt | grep "error" | wc -l

# Pipe to less
ls -la | less

# Save and view simultaneously
command | tee output.txt

# Append and view
command | tee -a output.txt
```

### Examples

```bash
# Count files
ls | wc -l

# Find and count errors
cat logfile.log | grep "ERROR" | wc -l

# Top 10 largest files
du -h * | sort -hr | head -10

# Unique IPs from log
awk '{print $1}' access.log | sort | uniq -c | sort -nr
```

---

## File Compression

### tar - Archive Files

```bash
# Create archive
tar -cvf archive.tar files/

# Extract archive
tar -xvf archive.tar

# View contents
tar -tvf archive.tar

# Create compressed (gzip)
tar -czvf archive.tar.gz files/

# Extract compressed (gzip)
tar -xzvf archive.tar.gz

# Create compressed (bzip2)
tar -cjvf archive.tar.bz2 files/

# Extract compressed (bzip2)
tar -xjvf archive.tar.bz2
```

### gzip/gunzip - Compress Files

```bash
# Compress file
gzip file.txt
# Creates: file.txt.gz

# Decompress
gunzip file.txt.gz

# Keep original
gzip -k file.txt

# Compress multiple
gzip file1.txt file2.txt

# View compressed file
zcat file.txt.gz
```

### zip/unzip - ZIP Archives

```bash
# Create zip
zip archive.zip file1.txt file2.txt

# Recursive zip
zip -r archive.zip directory/

# Extract zip
unzip archive.zip

# List contents
unzip -l archive.zip

# Extract to specific directory
unzip archive.zip -d /path/
```

---

## Comparing Files

### diff - Compare Files

```bash
# Basic diff
diff file1.txt file2.txt

# Unified format
diff -u file1.txt file2.txt

# Context format
diff -c file1.txt file2.txt

# Side by side
diff -y file1.txt file2.txt

# Recursive directory diff
diff -r dir1/ dir2/

# Ignore case
diff -i file1.txt file2.txt

# Ignore white space
diff -w file1.txt file2.txt
```

### cmp - Binary Compare

```bash
# Compare files
cmp file1 file2

# Verbose output
cmp -l file1 file2

# Silent mode (exit code only)
cmp -s file1 file2 && echo "Same" || echo "Different"
```

---

## Quick Reference

```bash
# Viewing
cat file.txt        # Display file
less file.txt       # Paginate
head -n 20 file     # First 20 lines
tail -f log         # Follow file

# Searching
grep "pattern" file # Search text
grep -r "text" dir/ # Recursive search

# Processing
sed 's/old/new/g'   # Replace text
awk '{print $1}'    # Print column
sort file.txt       # Sort lines
uniq file.txt       # Remove duplicates
wc -l file.txt      # Count lines

# Redirection
cmd > file          # Overwrite
cmd >> file         # Append
cmd1 | cmd2         # Pipe

# Compression
tar -czvf arc.tar.gz dir/  # Create
tar -xzvf arc.tar.gz       # Extract
gzip file.txt              # Compress
gunzip file.txt.gz         # Decompress
```

---

**Next:** Module 4 - Learn Bash scripting fundamentals!
