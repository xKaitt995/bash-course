# Module 6: Advanced Scripting and Automation

Master advanced techniques for production-ready scripts.

## Table of Contents

1. [Process Management](#process-management)
2. [Cron Jobs and Scheduling](#cron-jobs-and-scheduling)
3. [Regular Expressions](#regular-expressions)
4. [Debugging Scripts](#debugging-scripts)
5. [Best Practices](#best-practices)

---

## Process Management

### Viewing Processes

```bash
# List all processes
ps aux

# List user processes
ps -u username

# Tree view
pstree

# Interactive process viewer
top
htop    # Better alternative

# Search processes
ps aux | grep processname
pgrep processname
```

### Process Control

```bash
# Kill process by PID
kill 1234

# Force kill
kill -9 1234
# or
kill -KILL 1234

# Kill by name
killall processname
pkill processname

# Signals
kill -TERM pid    # Terminate (default)
kill -HUP pid     # Hang up
kill -INT pid     # Interrupt (Ctrl+C)
kill -KILL pid    # Force kill (can't be caught)
```

### Background Jobs

```bash
# Run in background
command &

# List jobs
jobs

# Bring to foreground
fg %1

# Send to background
bg %1

# Suspend current job
Ctrl+Z

# Disown job (keep running after shell exit)
disown %1

# No hangup (keep running after logout)
nohup command &
```

---

## Cron Jobs and Scheduling

### Cron Basics

```bash
# Edit crontab
crontab -e

# List crontabs
crontab -l

# Remove crontab
crontab -r
```

### Cron Syntax

```
# ┌─────────── minute (0-59)
# │ ┌───────── hour (0-23)
# │ │ ┌─────── day of month (1-31)
# │ │ │ ┌───── month (1-12)
# │ │ │ │ ┌─── day of week (0-7, Sun=0 or 7)
# │ │ │ │ │
# * * * * * command
```

### Cron Examples

```bash
# Every minute
* * * * * /path/to/script.sh

# Every hour
0 * * * * /path/to/script.sh

# Every day at 2:30 AM
30 2 * * * /path/to/script.sh

# Every Monday at 9:00 AM
0 9 * * 1 /path/to/script.sh

# First day of month
0 0 1 * * /path/to/script.sh

# Every 5 minutes
*/5 * * * * /path/to/script.sh

# Multiple times
0 9,17 * * * /path/to/script.sh    # 9 AM and 5 PM

# Range
0 9-17 * * * /path/to/script.sh    # 9 AM to 5 PM

# Weekdays at 8 AM
0 8 * * 1-5 /path/to/script.sh
```

### at Command (One-time Scheduling)

```bash
# Schedule for specific time
at 10:00 AM
at> /path/to/script.sh
at> <Ctrl+D>

# Schedule for relative time
at now + 1 hour
at now + 30 minutes
at tomorrow
at 5pm tomorrow

# List scheduled jobs
atq

# Remove job
atrm job_number
```

---

## Regular Expressions

### Basic Patterns

```bash
.       # Any single character
^       # Start of line
$       # End of line
*       # Zero or more
+       # One or more
?       # Zero or one
[abc]   # Any of a, b, or c
[^abc]  # Not a, b, or c
[a-z]   # Range a to z
|       # OR
()      # Group
```

### grep with Regex

```bash
# Basic regex
grep "pattern" file.txt

# Extended regex
grep -E "pattern1|pattern2" file.txt

# Examples
grep "^Error" log.txt        # Lines starting with Error
grep "Error$" log.txt        # Lines ending with Error
grep "^$" log.txt            # Empty lines
grep -v "^$" log.txt         # Non-empty lines
grep "[0-9]" file.txt        # Contains digit
grep "^[A-Z]" file.txt       # Starts with uppercase

# Email pattern
grep -E "[a-zA-Z0-9]+@[a-zA-Z0-9]+\.[a-z]+" file.txt

# IP address pattern
grep -E "[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}" file.txt
```

### sed with Regex

```bash
# Replace using regex
sed 's/[0-9]\+/NUMBER/g' file.txt

# Delete lines matching pattern
sed '/^#/d' file.txt

# Keep only lines matching
sed -n '/pattern/p' file.txt

# Multiple patterns
sed -e 's/old1/new1/' -e 's/old2/new2/' file.txt
```

---

## Debugging Scripts

### set Options

```bash
# Debug mode (print commands)
set -x

# Disable debug
set +x

# Exit on error
set -e

# Exit on undefined variable
set -u

# Show command before execution
set -v

# Pipe failure
set -o pipefail

# Combined recommended
set -euxo pipefail
```

### Debug in Script

```bash
#!/bin/bash

# Enable debug for section
set -x
commands
set +x

# Debug function
debug() {
    echo "[DEBUG] $@" >&2
}

debug "Starting process..."
```

### ShellCheck

```bash
# Install shellcheck
sudo apt install shellcheck    # Debian/Ubuntu
brew install shellcheck         # macOS

# Check script
shellcheck script.sh

# Ignore specific warning
# shellcheck disable=SC2034
UNUSED_VAR="value"
```

### Common Errors

```bash
# Undefined variable
echo $UNDEFINED    # Error with set -u

# Command not found
helloworld         # Error

# Permission denied
./script.sh        # Need chmod +x

# Syntax error
if [ $A -eq 1 ]   # Missing then/fi
```

---

## Best Practices

### Script Template

```bash
#!/bin/bash
###########################################################
# Script Name: backup.sh
# Description: Automated backup script
# Author: Leandro Narros
# Version: 1.0.0
# Date: 2026-02-14
###########################################################

# Strict mode
set -euo pipefail

# Constants
readonly SCRIPT_NAME=$(basename "$0")
readonly SCRIPT_DIR=$(cd "$(dirname "$0")" && pwd)

# Variables
LOG_FILE="/var/log/backup.log"
BACKUP_DIR="/backup"

# Functions
usage() {
    cat << EOF
Usage: $SCRIPT_NAME [OPTIONS]

OPTIONS:
    -h, --help      Show this help
    -v, --verbose   Verbose output
    -d, --debug     Debug mode

EXAMPLES:
    $SCRIPT_NAME -v
    $SCRIPT_NAME --debug
EOF
}

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" | tee -a "$LOG_FILE"
}

error() {
    echo "[ERROR] $*" >&2
    exit 1
}

cleanup() {
    log "Cleaning up..."
    # Cleanup code here
}

main() {
    log "Starting $SCRIPT_NAME"
    
    # Main logic here
    
    log "$SCRIPT_NAME completed successfully"
}

# Trap cleanup on exit
trap cleanup EXIT

# Parse arguments
while [[ $# -gt 0 ]]; do
    case $1 in
        -h|--help)
            usage
            exit 0
            ;;
        -v|--verbose)
            VERBOSE=true
            shift
            ;;
        *)
            error "Unknown option: $1"
            ;;
    esac
done

# Run main
main "$@"
```

### Coding Standards

```bash
# Use meaningful names
GOOD: USER_COUNT
BAD: uc

# Quote variables
GOOD: echo "$VAR"
BAD: echo $VAR

# Use full paths
GOOD: /usr/bin/python3
BAD: python3

# Check command success
if ! command -v git &> /dev/null; then
    echo "git not found"
    exit 1
fi

# Validate input
if [ -z "$1" ]; then
    echo "Error: Missing argument"
    exit 1
fi

# Use functions
calculate_total() {
    local price=$1
    local quantity=$2
    echo $((price * quantity))
}

# Error handling
command || { echo "Command failed"; exit 1; }
```

### Security Best Practices

```bash
# Don't trust user input
read -p "Enter filename: " FILE
# Validate before using
if [[ ! "$FILE" =~ ^[a-zA-Z0-9._-]+$ ]]; then
    echo "Invalid filename"
    exit 1
fi

# Use full paths
/usr/bin/rm file.txt

# Secure temp files
TMPFILE=$(mktemp)
trap "rm -f $TMPFILE" EXIT

# Don't expose passwords
# Bad: PASSWORD="secret123"
# Good: Read from secure source
read -sp "Password: " PASSWORD
```

---

## Production Script Example

```bash
#!/bin/bash
set -euo pipefail

# Log analyzer script
readonly LOG_FILE="${1:-/var/log/syslog}"
readonly OUTPUT_DIR="/tmp/log-analysis"
readonly DATE=$(date +%Y%m%d)

# Validate input
if [ ! -f "$LOG_FILE" ]; then
    echo "Error: Log file not found: $LOG_FILE"
    exit 1
fi

# Create output directory
mkdir -p "$OUTPUT_DIR"

# Analysis functions
count_errors() {
    grep -c "ERROR" "$LOG_FILE" || echo "0"
}

top_ips() {
    awk '{print $1}' "$LOG_FILE" | sort | uniq -c | sort -rn | head -10
}

hourly_stats() {
    awk '{print $3}' "$LOG_FILE" | cut -d: -f1 | sort | uniq -c
}

# Generate report
{
    echo "Log Analysis Report - $DATE"
    echo "================================"
    echo
    echo "Total lines: $(wc -l < "$LOG_FILE")"
    echo "Total errors: $(count_errors)"
    echo
    echo "Top 10 IP addresses:"
    top_ips
    echo
    echo "Hourly statistics:"
    hourly_stats
} > "$OUTPUT_DIR/report-$DATE.txt"

echo "Report generated: $OUTPUT_DIR/report-$DATE.txt"
```

---

## Quick Reference

```bash
# Process management
ps aux              # List processes
kill PID            # Terminate
jobs                # List jobs
fg/bg               # Foreground/background

# Cron
crontab -e          # Edit crontab
0 * * * * cmd       # Every hour

# Regex
grep -E "pattern"   # Extended regex
sed 's/old/new/g'   # Replace

# Debugging
set -x              # Debug mode
shellcheck script   # Lint script

# Best practices
set -euo pipefail   # Strict mode
readonly VAR="val"  # Constants
"$VAR"              # Quote variables
```

---

**Congratulations!** You've completed the Bash course. Keep practicing and building!
