# Permissions
# Linux Shell – Permissions

## Project Overview

This project introduces Linux file permissions, users, groups, ownership, and symbolic links.

The goal is to understand how to manage files and directories using Linux commands and Bash scripts.

---

## 1. Users and Groups

### Assignment 0 – Switch User

**Command:**
```bash
su betty
```
Switches the current user to `betty`.

### Assignment 1 – Who Am I?

**Command:**
```bash
whoami
```
Displays the username of the current user.

### Assignment 2 – Groups

**Command:**
```bash
groups
```
Displays the groups the current user belongs to.

### Assignment 3 – New Owner

**Command:**
```bash
chown betty hello
```
Changes the owner of the file `hello` to `betty`.

---

## 2. Creating Files and Directories

### Assignment 4 – Empty File

**Command:**
```bash
touch hello
```
Creates an empty file named `hello`.

If the file already exists, `touch` updates its timestamps without deleting its contents.

### Assignment 12 – Create a Directory with Permissions

**Command:**
```bash
mkdir -m 751 my_dir
```
Creates a directory named `my_dir` with permission mode `751`.

---

## 3. Linux File Permissions

Linux permissions determine who can read, write, or execute a file.

### Permission Types

| Symbol | Meaning | Numeric Value |
|---|---|---|
| `r` | Read | 4 |
| `w` | Write | 2 |
| `x` | Execute | 1 |
| `-` | No permission | 0 |

### Permission Categories

| Symbol | Meaning |
|---|---|
| `u` | User (Owner) |
| `g` | Group |
| `o` | Others |
| `a` | All |

### Understanding Permission Numbers

Permissions are calculated by adding their numeric values.

| Permission | Calculation | Value |
|---|---|---|
| `rwx` | 4 + 2 + 1 | 7 |
| `rw-` | 4 + 2 | 6 |
| `r-x` | 4 + 1 | 5 |
| `r--` | 4 | 4 |
| `-wx` | 2 + 1 | 3 |
| `--x` | 1 | 1 |
| `---` | 0 | 0 |

A numeric permission has three digits:

- First digit: Owner
- Second digit: Group
- Third digit: Others

Example:

```bash
chmod 753 hello
```

Means:

- Owner: `7` = `rwx`
- Group: `5` = `r-x`
- Others: `3` = `-wx`

Result:
```text
-rwxr-x-wx
```

---

## 4. Changing File Permissions with chmod

`chmod` means Change Mode. It changes file or directory permissions.

### Assignment 5 – Execute Permission for Owner

```bash
chmod u+x hello
```

Adds execute permission to the owner only.

### Assignment 6 – Multiple Permissions

```bash
chmod ug+x,o+r hello
```

- `ug+x`: Adds execute permission to the owner and group.
- `o+r`: Adds read permission to others.

### Assignment 7 – Everybody

```bash
chmod a+x hello
```

Adds execute permission to everyone.

### Assignment 8 – James Bond

```bash
chmod 007 hello
```

Sets permissions as follows:

- Owner: `---`
- Group: `---`
- Others: `rwx`

### Assignment 9 – John Doe

```bash
chmod 753 hello
```

Sets:
- Owner: `rwx`
- Group: `r-x`
- Others: `-wx`

### Assignment 10 – Mirror Permissions

```bash
chmod --reference=olleh hello
```

Copies the permissions of `olleh` and applies them to `hello`.

**Important:**

- `chmod`: Changes permissions.
- `--reference=olleh`: Uses `olleh` as the permission reference.
- `hello`: The target file.

This copies permissions, not file contents.

---

## 5. Working with Directories

### Assignment 11 – Directories Permissions

```bash
find . -type d -exec chmod a+x {} +
```

Adds execute permission for all users to directories found under the current directory.

Explanation:

- `find .`: Searches from the current directory.
- `-type d`: Selects directories only.
- `-exec`: Executes a command on the results.
- `chmod a+x`: Adds execute permission to everyone.
- `{} +`: Passes the found directories to the command in batches.

Note: The current directory `.` is also included.

---

## 6. Changing Group Ownership

### Assignment 13 – Change Group

```bash
chgrp school hello
```

Changes the group owner of `hello` to `school`.

Syntax:

```bash
chgrp GROUP FILE
```

---

## 7. Changing Owner and Group Together

### Assignment 14 – Change Owner and Group

```bash
chown vincent:staff *
```

Changes the owner to `vincent` and the group to `staff` for all visible files and directories in the current directory.

Explanation:

- `chown`: Changes ownership.
- `vincent`: New owner.
- `staff`: New group.
- `*`: All visible entries in the current directory.

### Assignment 15 – Symbolic Link Permissions

```bash
chown -h vincent:staff _hello
```

Changes the owner and group of the symbolic link itself.

Example:

```text
_hello -> hello
```

The `-h` option tells `chown` to modify the symbolic link rather than the file it points to.

### Assignment 16 – If Only

```bash
chown --from=guillaume vincent hello
```

Changes the owner of `hello` to `vincent` only if its current owner is `guillaume`.

If the current owner is different, no ownership change occurs.

---

## 8. Important Linux Commands Summary

| Command | Purpose |
|---|---|
| `su` | Switch user |
| `whoami` | Display current user |
| `groups` | Display user groups |
| `touch` | Create an empty file |
| `mkdir` | Create a directory |
| `chmod` | Change permissions |
| `chown` | Change file owner |
| `chgrp` | Change group owner |
| `find` | Search for files and directories |
| `ls -l` | Display detailed file information |

---

## 9. Understanding ls -l

Example:

```bash
ls -l hello
```

Output:

```text
-rwxr-x--- 1 julien staff 23 Sep 20 14:25 hello
```

Explanation:

| Part | Meaning |
|---|---|
| `-` | Regular file |
| `rwx` | Owner permissions |
| `r-x` | Group permissions |
| `---` | Others permissions |
| `1` | Number of hard links |
| `julien` | Owner |
| `staff` | Group |
| `23` | File size in bytes |
| `Sep 20 14:25` | Last modification time |
| `hello` | File name |

---

## 10. Bash Script Structure

A Bash script normally starts with:

```bash
#!/bin/bash
```

This is called the **Shebang**. It specifies the interpreter used to execute the script.

Example:

```bash
#!/bin/bash
whoami
```

To make a script executable:

```bash
chmod u+x filename
```

To run it:

```bash
./filename
```

---

## 11. GitHub Submission Workflow

After creating a script in the project directory:

### 1. Make it executable

```bash
chmod u+x filename
```

### 2. Stage the file

```bash
git add filename
```

### 3. Commit the changes

```bash
git commit -m "Add filename script"
```

### 4. Push to GitHub

```bash
git push
```

### 5. Copy to /tmp (when required by the assignment)

```bash
cp filename /tmp/filename
```

Verify:

```bash
ls -l /tmp/filename
```

---

## 12. Key Differences to Remember

| Command | What it changes |
|---|---|
| `chmod` | Permissions |
| `chown` | Owner |
| `chgrp` | Group |
| `chown user:group file` | Owner and group together |
| `chown -h` | Symbolic link ownership |
| `chown --from=user` | Conditional owner change |
| `chmod --reference=file` | Copies permissions from another file |

---

## Final Notes

The most important concepts in this project are:

1. Understanding users and groups.
2. Knowing the difference between owner, group, and others.
3. Understanding read, write, and execute permissions.
4. Calculating numeric permissions using 4, 2, and 1.
5. Using `chmod`, `chown`, and `chgrp` correctly.
6. Understanding symbolic links.
7. Writing and executing Bash scripts.
8. Submitting scripts to GitHub and copying them to `/tmp` when required.

**Remember:**

- `chmod` = Permissions
- `chown` = Owner
- `chgrp` = Group
