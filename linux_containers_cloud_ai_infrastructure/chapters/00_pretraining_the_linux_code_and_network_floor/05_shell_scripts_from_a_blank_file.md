## Shell Scripts from a Blank File

### Advance Organizer

**Goal.** Starting from an empty file, write a script that checks its preconditions, loops over files, cleans up when it ends and fails loudly. You will also predict how the shell cuts values into pieces.

A **shell script** is a text file of commands that a shell (here, **Bash**) runs from top to bottom. A **precondition** is something that must be true before the work is safe to start.

**Prerequisite refreshers:**

- **File descriptors and pipes (ch00.it04):** FD 1 carries normal output, FD 2 carries error messages, `>` redirects output to a file, and `|` feeds one program's output into the next.
- **Audit-level code reading:** you can follow a short snippet line by line and say what each line does.
- **Exit status (ch00.it03):** every command ends with a number, where `0` means success and anything else means "not success".

**When to use this procedure.** Use a script when you would otherwise type the same commands by hand, and a mistake halfway would leave a mess. Intricate data processing is usually better done in a general programming language.

Work in your lab VM and take a snapshot first. The outputs shown here are from Bash 5.2.

> [!question] Entry Prediction  
> In a fresh temporary directory you run these setup commands:
>
> 
>
```bash
cd "$(mktemp -d)"            # make an empty scratch directory and enter it
mkdir old logs "old logs"    # three directories
```
>
> Then you save this as `s.sh` and run `bash s.sh`:
>
> 
>
```bash
set -e                 # "stop when a command fails"
dir="old logs"
rm -r $dir             # remove a directory and its contents
echo "removed"
```
>
> Which directories survive? Does `set -e` stop anything?

> [!check]- Answer & Why  
> Only `old logs` survives, which is the one you meant to delete. `old` and `logs` are gone. The script prints `removed` and exits with status `0`.
>
> The unquoted `$dir` was split at the space, so `rm` received two names, `old` and `logs`. Both existed, so `rm` **succeeded**. `set -e` reacts to failure statuses, not to your intentions, so it had nothing to react to.
>
> Writing `rm -r "$dir"` deletes exactly `old logs`. The quotes change what the program does.

### Conceptual Why + Worked Example

#### Concept 1: Variables and quoting

A **variable** is a named box holding text.

```bash
file="q3 report.txt"   # assign: NO spaces around =
echo "$file"           # read: put $ in front of the name
today=$(date +%F)      # command substitution: keep a command's output
```

`name = x` (with spaces) does not assign anything. The shell searches for a program called `name` and, finding none, returns status `127`.

An **argument** is one word handed to a program. To see exactly which arguments arrive, save this as `count.sh` and run `chmod +x count.sh` (set the execute bit):

```bash
#!/usr/bin/env bash
echo "$# argument(s)"
for a in "$@"; do
  echo "[$a]"
done
```

The first line, the **shebang**, names the program that runs this file. Inside a script:

| Symbol | Meaning |
| --- | --- |
| `$1`, `$2` | first and second argument given to the script |
| `$#` | how many arguments were given |
| `"$@"` | all arguments, each kept whole |
| `$0` | the name used to run the script |

#### How the shell cuts a line into words

When a variable is **not** inside double quotes, the shell substitutes the value and then does two more things to it. It splits the value at spaces, tabs and newlines (**word splitting**). Then it treats `*`, `?` and `[...]` as file-name patterns (**globbing**).

```mermaid
flowchart LR
  A["Typed: rm -r $dir"] --> B["Substitute the value: old logs"]
  B --> C{"Inside double quotes?"}
  C -- "No" --> D["Split at space, tab, newline"]
  D --> E["Expand patterns into file names"]
  E --> F["rm receives 3 arguments: -r, old, logs"]
  C -- "Yes" --> G["rm receives 2 arguments: -r, old logs"]
```

Concrete traces, in a directory containing only `a.txt` and `b.txt` (call the script by its path):

| Value of `v` | `count.sh $v` receives | `count.sh "$v"` receives |
| --- | --- | --- |
| `q3 report.txt` | 2: `[q3]` `[report.txt]` | 1: `[q3 report.txt]` |
| empty | **0 arguments** | 1: `[]` |
| `*.txt` | 2: `[a.txt]` `[b.txt]` | 1: `[*.txt]` |

| Quoting form | `$variable` replaced? | Result split or globbed? |
| --- | --- | --- |
| none: `$v` | yes | **yes** |
| double: `"$v"` | yes | no |
| single: `'$v'` | no, stays the two characters `$v` | no |

**Working rule:** double-quote every `$variable` and `$(command)`. One safe exception appears below: a plain assignment such as `src=$1` is never split.

#### Concept 2: Conditionals on exit status

`if` does not test "true or false" values. It **runs a command** and looks at its exit status.

```bash
if mkdir reports; then
  echo "created"                  # status was 0
else
  echo "could not create" >&2     # status was not 0; message goes to FD 2
fi
```

`[` is itself a command. It checks something and reports the answer as an exit status. Because it is a command, it needs spaces around it and a closing `]`.

| Test | Succeeds when |
| --- | --- |
| `[ -e "$p" ]` | path exists |
| `[ -f "$p" ]` / `[ -d "$p" ]` | it is a regular file / a directory |
| `[ -s "$p" ]` | it exists and is not empty |
| `[ -z "$s" ]` / `[ -n "$s" ]` | text is empty / not empty |
| `[ "$a" = "$b" ]` | texts are equal |
| `[ "$m" -eq "$n" ]` (also `-ne`, `-lt`) | numbers are equal (not equal, less than) |

Three connectors also act on exit status: `a && b` runs `b` only if `a` succeeded, `a || b` runs `b` only if `a` failed, and `! a` flips success and failure.

Quoting matters inside tests too. With `x=""`, the test `[ -n $x ]` becomes `[ -n ]`, which **succeeds** and claims that empty text is non-empty. With `[ -n "$x" ]` the answer is correct.

**Failing loudly** means three things together: print a message that names the problem, send it to FD 2 with `>&2`, and `exit` with a non-zero status.

#### Concept 3: Loops

A **loop** repeats commands. A `for` loop runs once for each word:

```bash
for f in "$src"/*.log; do
  echo "found: $f"
done
```

The variable is quoted, but `*.log` is deliberately **outside** the quotes so that it expands. Each matching file name stays one word, even if it contains spaces.

If nothing matches, Bash normally leaves the pattern as literal text, and the loop runs once on a file that does not exist. The setting `shopt -s nullglob` makes an unmatched pattern expand to nothing, so the loop runs zero times.

A `while` loop repeats as long as a command succeeds. Here `read` succeeds for each line it gets:

```bash
while IFS= read -r line; do
  echo "[$line]"
done < names.txt        # the file becomes the loop's FD 0
```

`IFS=` keeps leading and trailing spaces, and `-r` keeps backslashes as typed.

To count inside a loop, use arithmetic expansion: `count=$((count + 1))`.

#### Concept 4: Strict mode and cleanup traps

By default Bash keeps going after a command fails. **Strict mode** is the common name for this line:

```bash
set -euo pipefail
```

| Part | Effect |
| --- | --- |
| `-e` | stop the script when a command fails (with exceptions, below) |
| `-u` | stop when an unset variable is used, which catches typos |
| `-o pipefail` | a pipeline fails if **any** stage fails, not only the last |

`set -e` does **not** stop on every failure. Run this to see the gaps:

```bash
#!/usr/bin/env bash
set -euo pipefail
if false; then :; fi                      # ':' means "do nothing"
echo "1 survived: tested by if"
false && echo "never"
echo "2 survived: left side of &&"
! true
echo "3 survived: negated with !"
export a=$(false)
echo "4 survived: export reported its own success"
echo "got: $(false)"
echo "5 survived: echo reported its own success"
b=$(false; echo "kept going")
echo "6 survived: b=$b"
c=$(false)                                # plain assignment: stops here
echo "never printed"
```

All six "survived" messages appear (plus `got:`), then the script exits with status `1`.

| Gap | Why the failure is ignored |
| --- | --- |
| Tested by `if`, `while`, `until` | failure is an expected answer |
| Left of `&&` or `||` | you are already handling the status |
| Negated by `!` | same reason |
| `export x=$(...)` or `readonly x=$(...)` | the status seen is that of `export` or `readonly` |
| `$(...)` inside an argument | the status seen is that of the outer command |
| Earlier command inside `$(...)` | Bash switches `-e` off inside by default, and only the last status comes out |

`pipefail` closes one further gap: without it, `false | true` counts as success.

A **cleanup trap** registers commands to run when the script ends:

```bash
work=$(mktemp -d)                 # new, empty, uniquely named directory
trap 'rm -rf -- "$work"' EXIT     # run this whenever the script exits
```

`EXIT` covers reaching the last line, calling `exit`, and stopping because of strict mode. Single quotes delay reading `$work` until the trap runs. `--` means "no more options follow", so a name beginning with `-` is treated as a name.

#### Worked example: bundle the log files

**Task:** pack every `.log` file from one directory into a single archive. `tar` is a program that bundles many files into one file called an **archive**.

Build from the blank file in this order:

1. Shebang and strict mode.
2. Check every input **before creating anything**.
3. Create a private work area, then immediately set its trap.
4. Loop.
5. Check the result, and publish it **last**.

Save as `bundle-logs.sh`:

```bash
#!/usr/bin/env bash
# Usage: bundle-logs.sh SOURCE_DIR OUTPUT_FILE
set -euo pipefail
shopt -s nullglob                  # no matches means zero loop turns

if [ "$#" -ne 2 ]; then            # check the count before reading $1 and $2
  echo "usage: $0 SOURCE_DIR OUTPUT_FILE" >&2
  exit 2                           # by convention, 2 = used wrongly
fi
src=$1                             # give arguments meaningful names
out=$2

if [ ! -d "$src" ]; then
  echo "error: not a directory: $src" >&2
  exit 1
fi
if [ -e "$out" ]; then             # never silently destroy earlier work
  echo "error: refusing to overwrite: $out" >&2
  exit 1
fi

work=$(mktemp -d)
trap 'rm -rf -- "$work"' EXIT      # set right after the thing it removes
mkdir "$work/files"

count=0
for f in "$src"/*.log; do
  cp -- "$f" "$work/files/"        # if a copy fails, -e stops the script
  count=$((count + 1))
done

if [ "$count" -eq 0 ]; then        # an empty archive would be a quiet failure
  echo "error: no .log files in $src" >&2
  exit 1
fi

tar -cf "$work/bundle.tar" -C "$work/files" .   # create; -C enters that folder first
mv -- "$work/bundle.tar" "$out"                 # publish only after all else worked
echo "bundled $count file(s) into $out"
```

#### Run it, including the failures

```bash
chmod +x bundle-logs.sh
mkdir "app logs" empty
echo a > "app logs/web.log"
echo b > "app logs/db error.log"
```

| Command | What you see | Status |
| --- | --- | --- |
| `./bundle-logs.sh "app logs" bundle.tar` | `bundled 2 file(s) into bundle.tar` | 0 |
| `tar -tf bundle.tar` | `./`, `./db error.log`, `./web.log` (order may differ) | 0 |
| same bundle command again | `error: refusing to overwrite: bundle.tar` | 1 |
| `./bundle-logs.sh empty e.tar` | `error: no .log files in empty`, and no `e.tar` | 1 |
| `./bundle-logs.sh` | `usage: ./bundle-logs.sh SOURCE_DIR OUTPUT_FILE` | 2 |

```mermaid
flowchart TD
  A["Start in strict mode"] --> B{"Inputs valid?"}
  B -- "No" --> X["Message on FD 2, non-zero exit, nothing created"]
  B -- "Yes" --> C["mktemp creates work directory"]
  C --> D["EXIT trap registered"]
  D --> E["Loop, check count, build archive"]
  E -- "All succeed" --> F["Move archive to destination"]
  E -- "Failure or exit" --> T["EXIT trap removes work directory"]
  F --> T
  E -- "SIGKILL arrives" --> K["Script destroyed, work directory left behind"]
  T --> Z["Exit status of the script is preserved"]
```

### Faded Example

This script copies all `.conf` files into a **new** directory. The destination must appear only if every file is non-empty. Fill in blanks ① to ⑤.

> [!question] Complete `publish.sh`
>
> 
>
```bash
#!/usr/bin/env bash
set -euo pipefail
shopt -s nullglob

if [ "$#" -ne 2 ]; then
  echo "usage: $0 SOURCE_DIR DEST_DIR" >&2
  exit 2
fi
src=$1
dest=$2

if [ ____①____ ]; then            # source is not a directory
  echo "error: not a directory: $src" >&2
  exit 1
fi
if [ -e "$dest" ]; then
  echo "error: already exists: $dest" >&2
  exit 1
fi

work=$(mktemp -d)
trap ____②____ EXIT               # remove the work directory

count=0
for f in ____③____; do            # every .conf file in the source
  if [ ____④____ ]; then          # file is empty
    echo "error: empty config: $f" >&2
    ____⑤____
  fi
  cp -- "$f'' ''$work/"
  count=$((count + 1))
done

if [ "$count" -eq 0 ]; then
  echo "error: no .conf files in $src" >&2
  exit 1
fi
mv -- "$work'' ''$dest"
echo "published $count file(s)"
```
>
> Also predict: after a successful `mv`, what does the trap do?

> [!check]- Answer & Why
>
> 1. `! -d "$src"`. `!` flips the test, and the quotes keep a path with spaces as one argument.
> 2. `'rm -rf -- "$work"'`. Single quotes postpone reading `$work`, and the inner double quotes protect it when the trap runs.
> 3. `"$src"/*.conf`. Quote the variable and leave the pattern unquoted. Quoting the `*` would look for a file literally named `*.conf`.
> 4. `! -s "$f"`. `-s` means "not empty", so `!` gives "empty".
> 5. `exit 1`. A message alone would let the script continue and publish a bad set. `echo` succeeds, so `-e` would not stop anything.
>
> After the `mv`, nothing exists at the old `$work` path. `rm -f` stays quiet about a missing path, so the trap is harmless.
>
> A permissions detail: `mktemp -d` creates a directory only its owner can enter, and `mv` keeps those bits. If other users must read the result, run `chmod 755 "$work"` before the move.

### Boundary Conditions & Failure Modes

#### Where cleanup stops working

| Situation | What happens |
| --- | --- |
| Ctrl+C, or SIGTERM | Bash still runs the `EXIT` trap. A SIGTERM sent only to the script waits until the current command finishes. |
| SIGKILL or power loss | The trap **never runs**. Leftovers remain. |
| Work created before the `trap` line | A failure between the two lines leaves it behind. |

#### Where strict mode surprises you

It has gaps (above), and it also stops on some statuses that are not real errors:

- `grep` returns `1` for "no match found", which is often a normal answer.
- `((n++))` returns `1` when `n` was `0`. Use `n=$((n + 1))`.
- With `pipefail`, a pipeline such as `producer | head -n 1` can fail when `head` leaves early. The kernel then stops the producer with a signal called SIGPIPE.

`-u` catches **unset** variables, not **empty** ones. After `target=""`, the command `rm -rf "$target/bin"` means `rm -rf /bin`. Test with `[ -z "$target" ]` before anything destructive.

#### Where quoting and these scripts stop

- Quotes keep a value whole, but a value starting with `-` can still be read as an option. Add `--` where the command supports it.
- Running `sh script.sh` ignores the shebang. `sh` may not support `pipefail` or `shopt`, so run Bash scripts as `./script.sh` or `bash script.sh`.
- The "does it already exist?" check is not a lock. Another process can create the path between your check and your `mv`.

### Exit Check (Unassisted Problem & Transfer)

Attempt both before opening the answers. Close the examples above.

> [!question] Unassisted: write `conf-report.sh CONF_DIR REPORT_FILE` from a blank file  
> Requirements:
>
> - For each `.conf` file in `CONF_DIR`, the report gets one line: line count, a space, the file path. `wc -l` counts lines.
> - Wrong number of arguments: exit `2`.
> - Not a directory, no `.conf` files, or any empty `.conf` file: message on FD 2 and exit `1`.
> - `REPORT_FILE` is created or replaced only when **everything** succeeds.
> - No temporary files remain after a normal or failed run.
> - Names containing spaces work.
>
> Test it:
>
> 
>
```bash
mkdir "test dir"
printf 'a\nb\n' > "test dir/web server.conf"
./conf-report.sh "test dir" report.txt; echo $?
cat report.txt
touch "test dir/z.conf"                  # creates an empty file
./conf-report.sh "test dir" report2.txt; echo $?
ls report2.txt
```

> [!check]- Answer & Why  
> Expected: status `0` and `2 test dir/web server.conf`. Then `error: empty file: test dir/z.conf`, status `1`, and `ls` reports that `report2.txt` does not exist.
>
> 
>
```bash
#!/usr/bin/env bash
set -euo pipefail
shopt -s nullglob

if [ "$#" -ne 2 ]; then
  echo "usage: $0 CONF_DIR REPORT_FILE" >&2
  exit 2
fi
dir=$1
report=$2

if [ ! -d "$dir" ]; then
  echo "error: not a directory: $dir" >&2
  exit 1
fi

work=$(mktemp -d)
trap 'rm -rf -- "$work"' EXIT

count=0
for f in "$dir"/*.conf; do
  if [ ! -s "$f" ]; then
    echo "error: empty file: $f" >&2
    exit 1
  fi
  lines=$(wc -l < ''$f")
  echo "$lines $f" >> "$work/report"
  count=$((count + 1))
done

if [ "$count" -eq 0 ]; then
  echo "error: no .conf files in $dir" >&2
  exit 1
fi
mv -- "$work/report'' ''$report"
```
>
> Why these choices:
>
> - Writing into `$work` first means a failure on the third file cannot leave a half-written report.
> - `wc -l < "$f"` feeds the file through FD 0, so `wc` prints only the number.
> - `>>` appends. A single `>` would keep only the last file's line.
> - `lines=$(...)` is a plain assignment, so a failing `wc` stops the script.
>
> Note that `wc -l` counts newline characters, so a final line without one is not counted.

> [!question] Transfer: a "strict" script that misbehaves  
> A colleague says, "It uses strict mode, so any failure stops it."
>
> 
>
```bash
#!/usr/bin/env bash
set -euo pipefail
release=$1
export version=$(cat ''$release/VERSION")
echo "checking version '$version'"
errors=$(grep -c ERROR ''$release/app.log")
echo "errors found: $errors"
```
>
> The directory `rel` has **no** `VERSION` file. Its `app.log` exists and contains no `ERROR` lines. `grep -c` prints the number of matching lines.
>
> (a) Predict the output and exit status of `bash check.sh rel`.  
> (b) Repair both defects. An unreadable log must still be an error.

> [!check]- Answer & Why  
> **(a)**
>
> 
>
```text
cat: rel/VERSION: No such file or directory
checking version ''
```
>
> The exit status is `1`.
>
> The script continued past a **real** failure, because `export` reported its own success and hid the status of `cat`. It then stopped on a **normal** result: `grep` printed `0` but returned status `1`, so the assignment failed. `errors found:` never appears. `-u` did not help, since `version` was set, just empty.
>
> **(b)**
>
> 
>
```bash
#!/usr/bin/env bash
set -euo pipefail
release=$1

version=$(cat ''$release/VERSION")     # plain assignment keeps the status
if [ -z "$version" ]; then
  echo "error: VERSION is empty" >&2
  exit 1
fi
export version
echo "checking version '$version'"

status=0
errors=$(grep -c ERROR ''$release/app.log") || status=$?
if [ "$status" -gt 1 ]; then          # 0 match, 1 no match, 2 trouble
  echo "error: cannot search $release/app.log" >&2
  exit 1
fi
echo "errors found: $errors"
```
>
> `$?` is the status of the command that just ran. Writing `|| true` instead would silence `grep`'s "no match" **and** its real errors, so it does not meet the requirement.

### Retention Anchors

**Decision triggers**

| When you are about to... | Do this |
| --- | --- |
| write `$something` in a command | wrap it in `"..."` |
| use `$1` | check `$#` first |
| create something temporary | set the `EXIT` trap on the next line |
| loop over files | use a pattern (`"$dir"/*.ext`) with `nullglob`, not the output of `ls` |
| write a result others will use | build it aside, move it into place last |
| delete using a variable | confirm it is not empty |

**Invariants**

- Conditions are commands, and `0` means success.
- Unquoted values are split, then pattern-expanded.
- Strict mode is a safety net with holes. It does not replace explicit checks.
- A trap cannot run after SIGKILL.

**Error traps**

- "Quotes are just style." They decide how many arguments a program receives.
- "`set -e` stops on every failure." Name the gaps: **tested, chained, negated, or status borrowed by another command**, including what happens inside `$(...)`.
- "No error message means it worked." Make your script check the outcome and say what went wrong.
