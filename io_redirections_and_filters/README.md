# I/O Redirections and Filters

## Project Description

This project introduces Linux Shell input/output redirections and filters. It focuses on reading files, redirecting output, processing text, searching for patterns, sorting data, and combining commands using pipes.

## Learning Objectives

- Understand Shell input and output redirections.
- Use pipes (`|`) to connect commands.
- Read and manipulate files.
- Search for patterns in text.
- Sort and count data.
- Extract fields and characters.
- Use filters to transform input and output.

---

## 1. Basic Commands

| Command | Description | Example |
|---|---|---|
| `echo` | Prints text | `echo "Hello"` |
| `cat` | Displays file content | `cat file` |
| `head` | Displays the first lines | `head -n 5 file` |
| `tail` | Displays the last lines | `tail -n 5 file` |
| `rev` | Reverses characters in each line | `rev` |

### Important `head` and `tail` examples

```bash
head -n 3 file
```
Displays the first 3 lines.

```bash
tail -n 1 file
```
Displays the last line.

```bash
tail -n +2 file
```
Displays the file starting from line 2, skipping the header.

---

## 2. Input and Output Redirections

Redirection controls where commands receive input and send output.

| Operator | Description |
|---|---|
| `>` | Redirects output to a file (overwrites existing content) |
| `>>` | Appends output to a file |
| `<` | Reads input from a file |
| `|` | Sends output from one command to another |

### Examples

```bash
ls -la > output.txt
```
Saves the output in a file.

```bash
echo "Hello" >> output.txt
```
Adds text to the end of the file.

```bash
./script < file.txt
```
Uses a file as input to a script.

---

## 3. find Command

`find` searches for files and directories recursively.

### Common options

| Option | Description |
|---|---|
| `-type f` | Regular files |
| `-type d` | Directories |
| `-name` | Matches filename (case-sensitive) |
| `-iname` | Matches filename (case-insensitive) |
| `-empty` | Finds empty files or directories |
| `-delete` | Deletes matched items |
| `-mindepth 1` | Excludes the starting directory |

### Examples

Find and delete JavaScript files:

```bash
find . -type f -name "*.js" -delete
```

Count directories:

```bash
find . -mindepth 1 -type d | wc -l
```

Find empty files and directories:

```bash
find . -mindepth 1 -empty -printf '%f\n'
```

Find GIF files regardless of extension case:

```bash
find . -type f -iname "*.gif"
```

### `-printf` format

- `%f` = filename only.
- `%p` = full path.
- `\n` = newline.

Example:

```bash
find . -type f -printf '%f\n'
```

---

## 4. wc Command

`wc` counts lines, words, and bytes.

| Option | Description |
|---|---|
| `-l` | Counts lines |
| `-w` | Counts words |
| `-c` | Counts bytes |

Example:

```bash
wc -l file
```

---

## 5. sort Command

`sort` arranges lines in a specific order.

| Option | Description |
|---|---|
| `-r` | Reverse order |
| `-n` | Numeric sorting |
| `-f` | Ignores case |
| `-nr` | Numeric reverse sorting |

Examples:

```bash
sort file
sort -r file
sort -n file
sort -f file
sort -nr file
```

### Locale

```bash
LC_ALL=C sort -f
```

- `LC_ALL=C` sets the sorting locale to C.
- `sort -f` ignores uppercase/lowercase differences.

---

## 6. uniq Command

`uniq` identifies or removes repeated adjacent lines.

| Option | Description |
|---|---|
| `-c` | Counts occurrences |
| `-u` | Displays only unique lines |

Examples:

```bash
sort file | uniq
```

Removes adjacent duplicates after sorting.

```bash
sort file | uniq -c
```

Counts occurrences of each line.

**Important:** `uniq` only detects adjacent duplicates, so use `sort` before it when necessary.

---

## 7. grep Command

`grep` searches for patterns in text.

| Option | Description |
|---|---|
| `-c` | Counts matching lines |
| `-v` | Displays non-matching lines |
| `-A NUM` | Displays lines after a match |
| `-B NUM` | Displays lines before a match |
| `-C NUM` | Displays surrounding context |

Examples:

Find lines containing `root`:

```bash
grep "root" /etc/passwd
```

Count lines containing `bin`:

```bash
grep -c "bin" /etc/passwd
```

Display lines that do not contain `bin`:

```bash
grep -v "bin" /etc/passwd
```

Display 3 lines after a match:

```bash
grep -A 3 "root" /etc/passwd
```

### Regular Expressions

```bash
grep "^[[:alpha:]]" /etc/ssh/sshd_config
```

- `^` = beginning of a line.
- `[[:alpha:]]` = any alphabetic character, uppercase or lowercase.

---

## 8. tr Command

`tr` translates or deletes characters from standard input.

### Replace characters

```bash
tr 'Ac' 'Ze'
```

- `A` becomes `Z`.
- `c` becomes `e`.

### Delete characters

```bash
tr -d 'cC'
```

Deletes lowercase `c` and uppercase `C`.

### Remove newlines

```bash
tr -d '\n'
```

Removes newline characters.

---

## 9. cut Command

`cut` extracts specific fields or characters.

### Extract fields

```bash
cut -d ':' -f 1,6 /etc/passwd
```

- `-d ':'` = delimiter.
- `-f 1,6` = fields 1 and 6.

In `/etc/passwd`:

| Field | Information |
|---|---|
| 1 | Username |
| 2 | Password placeholder |
| 3 | UID |
| 4 | GID |
| 5 | User information |
| 6 | Home directory |
| 7 | Login shell |

### Extract characters

```bash
cut -c 1
```
Extracts the first character of each line.

```bash
cut -c 5-
```
Extracts characters starting from position 5 to the end.

---

## 10. rev Command

`rev` reverses characters in each input line.

Input:

```text
hello
school
```

Output:

```text
olleh
loohcs
```

Example:

```bash
echo "Hello" | rev
```

Output:

```text
olleH
```

---

## 11. Pipes

A pipe (`|`) sends the standard output of one command as the standard input of another command.

Example:

```bash
cat file | sort | uniq
```

Execution:

1. `cat` reads the file.
2. `sort` sorts the lines.
3. `uniq` removes adjacent duplicates.

Pipes allow multiple commands to work together as a processing chain.

---

## 12. Important Pipelines

### A. GIF Files

```bash
find . -type f -iname "*.gif" -printf '%f\n' | rev | cut -c 5- | rev | LC_ALL=C sort -f
```

Steps:

1. Find GIF files recursively.
2. `-iname` matches extensions regardless of case.
3. `%f` displays filenames only.
4. `rev` reverses the filename.
5. `cut -c 5-` removes the reversed `.gif` extension.
6. `rev` restores the filename.
7. `sort -f` sorts names without case sensitivity.

### B. Acrostic

```bash
echo "$(cut -c 1 | tr -d '\n')"
```

Steps:

1. `cut -c 1` extracts the first character from each line.
2. `tr -d '\n'` removes newlines between characters.
3. `$(...)` captures the command output.
4. `echo` prints the resulting word with a final newline.

### C. Biggest Fan

```bash
tail -n +2 | cut -f1 | sort -f | uniq -c | sort -nr | head -n 11 | rev | cut -d ' ' -f1 | rev
```

Steps:

1. `tail -n +2` skips the header.
2. `cut -f1` extracts the first TSV column (host).
3. `sort -f` sorts hostnames.
4. `uniq -c` counts each hostname.
5. `sort -nr` sorts counts from highest to lowest.
6. `head -n 11` selects the top 11.
7. `rev | cut -d ' ' -f1 | rev` extracts the hostname without its count.

---

## 13. Special Characters

| Character | Meaning |
|---|---|
| `"` | Double quotes |
| `'` | Single quotes |
| `\` | Escape character |
| `#` | Comment |
| `|` | Pipe |
| `>` | Output redirection |
| `>>` | Append output |
| `<` | Input redirection |
| `~` | Home directory |

Quotes and backslashes are especially important when filenames contain spaces or special characters.

---

## 14. Script Workflow

### Create or edit a script

```bash
vim filename
```

### Make it executable

```bash
chmod u+x filename
```

### Execute it

```bash
./filename
```

### Test with input redirection

```bash
./filename < input.txt
```

### Save changes to GitHub

```bash
git add filename
git commit -m "Update script"
git push
```

### Important Git commands

| Command | Purpose |
|---|---|
| `git add` | Stages changes |
| `git commit` | Saves a snapshot |
| `git push` | Uploads commits to GitHub |

---

## 15. Key Takeaways

- `>` overwrites; `>>` appends.
- `<` redirects input from a file.
- `|` connects commands.
- `find` searches recursively.
- `grep` searches for patterns.
- `cut` extracts fields and characters.
- `tr` translates or deletes characters.
- `sort` arranges lines.
- `uniq` handles adjacent duplicates.
- `wc` counts lines, words, and bytes.
- `head` displays the beginning of input.
- `tail` displays the end of input.
- `rev` reverses characters in each line.

**The most important skill is understanding how to combine commands using pipes to solve text-processing problems.**
