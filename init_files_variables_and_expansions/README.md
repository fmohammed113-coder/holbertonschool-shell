# Init Files, Variables and Expansions

## Assignments 0–14

# 0. Create an Alias – `0-alias`

**Objective:** Create an alias named `ls` with the value `rm -f *`.

**Solution:**
```bash
#!/bin/bash
alias ls='rm -f *'
```

**Explanation:**
- `alias` creates a shortcut for a command.
- `ls` is the alias name.
- `rm -f *` is the command that runs when using the alias.
- `rm` removes files.
- `-f` forces removal without prompting.
- `*` matches all names in the current directory.

**Important commands:**
```bash
alias
alias -p
unalias ls
unalias -a
\ls
source ./0-alias
```

- `source` loads the alias into the current shell.
- `unalias` removes an alias.
- `\ls` runs the original `ls` command, bypassing the alias.

**Note:** This alias is dangerous because it removes files in the current directory.

---

# 1. Hello You – `1-hello_you`

**Objective:** Print `hello` followed by the current Linux username.

**Solution:**
```bash
#!/bin/bash
echo "hello $USER"
```

**Explanation:**
- `echo` prints text.
- `$USER` is an environment variable containing the current username.
- `$` accesses the value of a variable.

**Example:**
```bash
export USER=MyUser
./1-hello_you
```

Output:
```text
hello MyUser
```

---

# 2. The Path – `2-path`

**Objective:** Add `/action` to the end of the PATH variable.

**Solution:**
```bash
#!/bin/bash
export PATH="$PATH:/action"
```

**Explanation:**
- `PATH` contains directories where the shell searches for commands.
- `:` separates directories in PATH.
- `$PATH` keeps the existing directories.
- `/action` is appended at the end.
- `export` makes the updated variable available to child processes.

**Important:**

```bash
export PATH="/action:$PATH"
```
Adds `/action` at the beginning.

```bash
export PATH="$PATH:/action"
```
Adds `/action` at the end.

---

# 3. If Only – `3-paths`

**Objective:** Count the number of directories in the PATH variable.

**Solution:**
```bash
#!/bin/bash
echo "$PATH" | tr ':' '\n' | grep -c .
```

**Explanation:**

- `echo "$PATH"` prints the PATH value.
- `|` (Pipe) sends the output of one command to another.
- `tr ':' '\n'` replaces colons with new lines.
- `grep -c .` counts non-empty lines.
- `.` matches any character.
- Empty PATH entries are not counted.

**Important commands:**
- `tr`: Translate or replace characters.
- `grep`: Search for patterns.
- `-c`: Count matching lines.

---

# 4. Global Variables – `4-global_variables`

**Objective:** Print all environment variables.

**Solution:**
```bash
#!/bin/bash
printenv
```

**Explanation:**
- `printenv` displays environment variables.
- `env` can also display environment variables.

**Important commands:**
```bash
printenv
env
```

---

# 5. Local Variables – `5-local_variables`

**Objective:** List local variables, environment variables, and functions.

**Solution:**
```bash
#!/bin/bash
set
```

**Explanation:**

`set` displays:
- Local variables.
- Environment variables.
- Shell functions.

**Difference:**

| Command | Purpose |
|---|---|
| `printenv` | Displays environment variables |
| `env` | Displays environment variables |
| `set` | Displays variables and functions |

---

# 6. Create a Local Variable – `6-create_local_variable`

**Objective:** Create a local variable named `BEST` with the value `School`.

**Solution:**
```bash
#!/bin/bash
BEST="School"
```

**Explanation:**
- `BEST` is the variable name.
- `=` assigns a value.
- `"School"` is the variable value.
- No `export` is needed because it is a local shell variable.

**Important:** Do not put spaces around `=`.

Correct:
```bash
BEST="School"
```

Incorrect:
```bash
BEST = "School"
```

---

# 7. Create a Global Variable – `7-create_global_variable`

**Objective:** Create an environment variable named `BEST` with the value `School`.

**Solution:**
```bash
#!/bin/bash
export BEST="School"
```

**Explanation:**
- `export` makes a variable available to child processes.
- An exported variable is an environment variable.

**Difference:**

```bash
BEST="School"
```
Creates a local variable.

```bash
export BEST="School"
```
Creates an environment variable.

---

# 8. True Knowledge – `8-true_knowledge`

**Objective:** Print the result of 128 plus the value of the environment variable `TRUEKNOWLEDGE`.

**Solution:**
```bash
#!/bin/bash
echo $((128 + TRUEKNOWLEDGE))
```

**Explanation:**
- `$(( ))` is Arithmetic Expansion.
- It performs mathematical calculations.
- `+` means addition.
- Inside arithmetic expansion, the variable name can be used without `$`.

**Example:**
```bash
export TRUEKNOWLEDGE=1209
./8-true_knowledge
```

Output:
```text
1337
```

---

# 9. Divide and Rule – `9-divide_and_rule`

**Objective:** Divide the value of `POWER` by the value of `DIVIDE`.

**Solution:**
```bash
#!/bin/bash
echo $((POWER / DIVIDE))
```

**Explanation:**
- `$(( ))` performs arithmetic.
- `/` means division.
- `POWER` is the numerator.
- `DIVIDE` is the denominator.

**Example:**
```bash
export POWER=42784
export DIVIDE=32
./9-divide_and_rule
```

Output:
```text
1337
```

---

# 10. Love Exponent Breath – `10-love_exponent_breath`

**Objective:** Calculate BREATH raised to the power of LOVE.

**Solution:**
```bash
#!/bin/bash
echo $((BREATH ** LOVE))
```

**Explanation:**
- `$(( ))` performs arithmetic expansion.
- `**` is the exponentiation operator.
- `BREATH` is the base.
- `LOVE` is the exponent.

**Example:**
```bash
export BREATH=4
export LOVE=3
./10-love_exponent_breath
```

Output:
```text
64
```

Because 4 × 4 × 4 = 64.

---

# 11. Binary to Decimal – `11-binary_to_decimal`

**Objective:** Convert a number from Base 2 (Binary) to Base 10 (Decimal).

**Solution:**
```bash
#!/bin/bash
echo $((2#$BINARY))
```

**Explanation:**
- `BINARY` contains the binary number.
- `2#` tells Bash that the number is in Base 2.
- `$(( ))` performs arithmetic expansion and converts it to decimal.

**Example:**
```bash
export BINARY=10100111001
./11-binary_to_decimal
```

Output:
```text
1337
```

---

# 12. Combinations – `12-combinations`

**Objective:** Print all possible combinations of two lowercase letters from `a` to `z`, except `oo`.

**Solution:**
```bash
#!/bin/bash
echo {a..z}{a..z} | tr ' ' '\n' | grep -v oo
```

**Explanation:**

- `{a..z}` generates letters from a to z.
- Repeating `{a..z}` twice generates all combinations of two letters.
- `echo` prints the combinations.
- `tr ' ' '\n'` replaces spaces with new lines.
- `grep -v oo` excludes combinations containing `oo`.

**Important concepts:**

| Command | Purpose |
|---|---|
| `{a..z}` | Brace Expansion |
| `echo` | Print output |
| `tr` | Replace characters |
| `grep -v` | Exclude matching lines |
| `wc -l` | Count lines |

**Total combinations:**

26 × 26 = 676

After excluding `oo`:

676 − 1 = 675

**Testing:**
```bash
./12-combinations | wc -l
```

Output:
```text
675
```

**Important:** The script must contain no more than 64 characters.

---

# 13. Print Float – `13-print_float`

**Objective:** Print the number stored in `NUM` with exactly two decimal places.

**Solution:**
```bash
#!/bin/bash
printf "%.2f\n" "$NUM"
```

**Explanation:**
- `printf` prints formatted output.
- `%` starts the format specifier.
- `.2` means two decimal places.
- `f` means floating-point number.
- `\n` adds a new line.
- `$NUM` is the environment variable.

**Examples:**

| NUM | Output |
|---|---|
| 0 | 0.00 |
| 98 | 98.00 |
| 3.14159265359 | 3.14 |

**Important formats:**
- `%.2f` → Two decimal places.
- `%.3f` → Three decimal places.
- `%f` → Default floating-point precision.

---

# 14. Decimal to Hexadecimal – `14-decimal_to_hexadecimal`

**Objective:** Convert a number from Base 10 (Decimal) to Base 16 (Hexadecimal).

**Solution:**
```bash
#!/bin/bash
printf '%x\n' "$DECIMAL"
```

**Explanation:**
- `printf` prints formatted output.
- `%x` converts a decimal number to hexadecimal using lowercase letters.
- `%X` converts it using uppercase letters.
- `\n` adds a new line.
- `$DECIMAL` contains the decimal number.

**Hexadecimal digits:**

| Decimal | Hexadecimal |
|---:|:---:|
| 0–9 | 0–9 |
| 10 | a |
| 11 | b |
| 12 | c |
| 13 | d |
| 14 | e |
| 15 | f |
| 16 | 10 |

**Examples:**

| DECIMAL | Output |
|---|---|
| 16 | 10 |
| 1337 | 539 |
| 15 | f |

---

# Summary: Important Concepts

## 1. Variables

| Concept | Command |
|---|---|
| Create local variable | `BEST="School"` |
| Create environment variable | `export BEST="School"` |
| Display environment variables | `printenv` |
| Display all variables and functions | `set` |
| Remove a variable | `unset BEST` |
| Access a variable | `$BEST` |

## 2. Arithmetic Expansion

Arithmetic expansion uses:

```bash
$(( expression ))
```

| Operator | Meaning |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `**` | Exponentiation |

## 3. Number Systems

| Base | System |
|---|---|
| Base 2 | Binary |
| Base 10 | Decimal |
| Base 16 | Hexadecimal |

- `2#` identifies a binary number in Bash arithmetic.
- `%x` converts decimal to hexadecimal.
- `%X` converts decimal to uppercase hexadecimal.

## 4. Useful Commands

| Command | Purpose |
|---|---|
| `alias` | Create or display aliases |
| `unalias` | Remove aliases |
| `source` | Execute a file in the current shell |
| `echo` | Print output |
| `export` | Export environment variables |
| `printenv` | Display environment variables |
| `set` | Display shell variables and functions |
| `tr` | Translate or replace characters |
| `grep` | Search for patterns |
| `grep -v` | Exclude matching lines |
| `wc -l` | Count lines |
| `printf` | Print formatted output |
| `chmod +x` | Add execute permission |

## 5. Important Shell Concepts

- **Environment Variables:** Variables available to child processes.
- **Local Variables:** Variables available in the current shell.
- **Alias:** A shortcut for a command.
- **PATH:** Directories where Bash searches for executable commands.
- **Brace Expansion:** Generates sequences such as `{a..z}`.
- **Pipe (`|`):** Passes the output of one command as input to another.
- **Arithmetic Expansion:** Performs mathematical calculations.
- **Format Specifier:** Controls how `printf` displays values.

## Final Reminders

- Every script starts with `#!/bin/bash`.
- Use `chmod +x filename` to give a script execute permission.
- Use `./filename` to execute a script.
- Use `source filename` when you need commands to affect the current shell, such as aliases.
- Use `cat -e` to check the newline at the end of output (`$` marks the line ending).
- Use `wc -l` to count output lines.
- Always check the exact output required by the assignment.
