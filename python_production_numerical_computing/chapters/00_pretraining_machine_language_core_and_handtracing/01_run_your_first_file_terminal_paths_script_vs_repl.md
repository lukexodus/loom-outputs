## Run Your First File: Terminal, Paths, Script vs REPL

### Advance Organizer

**Goal.** Starting from a blank file, you will write a two-line program, run it, and predict *before pressing Enter* whether a command will find it.

**What you need already**

- **Saving files and navigating folders:** you can save a file into a chosen folder and open folders inside folders.
- **Reading technical English:** you can follow short instructions and error messages.

**When this applies:** every time you run a Python file, on any project.

**Words to know first**

| Word | Plain meaning |
| --- | --- |
| **Terminal** | A window where you type a command as text and press Enter |
| **Command** | One line of instruction you give the terminal |
| **Prompt** | The symbol showing that a program is waiting for you to type |
| **Python** | The program that reads your Python code and carries it out |
| **Script** | A saved text file of Python code, with a name ending in `.py` |
| **`print("...")`** | Python code that shows the text between the quotes on screen |

**Setup used here.** Commands are shown for macOS and Linux. `pwd`, `ls`, `cd` and `mkdir` also work in Windows PowerShell. In examples, `$` is the terminal's prompt, so **do not type the `$`**.

We write `python`. If your terminal says that command is not found, use `python3` (common on macOS and Linux) or `py` (Windows). Check with `python --version`. If none of the three works, install Python 3 from python.org first.

---

> [!question] Entry Prediction  
> Ana saved `hello.py` inside a folder called `course`, which is inside her home folder. She opens a new terminal, which starts in her home folder, and types:
>
> 
>
```
python hello.py
```
>
> What happens?
>
> - **A.** The program runs, because the computer has the file.
> - **B.** An error says the file cannot be found.
> - **C.** The terminal searches her folders, then runs it.
>
> Commit to a letter and a one-sentence reason.

> [!check]- Answer & Why  
> **B.** The terminal does not hunt through your folders for `hello.py`. Python looks in exactly one place: the folder the terminal is currently in. Ana is in her home folder, and the file is one level further down, in `course`.
>
> If you chose A or C, you were picturing a search box. A command is closer to a street direction: it is followed from where you are standing.

---

### Conceptual Why + Worked Example

#### 1. The working directory: where the terminal is standing

A terminal is always "inside" one folder, called the **working directory** (*directory* means folder). Three commands let you see it and move it.

| Command | Question it answers or action it takes |
| --- | --- |
| `pwd` | Which folder am I in? |
| `ls` | What is in this folder? |
| `cd name` | Move into the folder `name` |
| `cd ..` | Move up one folder, to the one containing this one |

Here is Ana's computer. She is standing in `course`.

```mermaid
flowchart TD
    root["/ (top of the disk)"] --> home["home"]
    home --> ana["ana (home folder)"]
    ana --> course["course (WORKING DIRECTORY)"]
    course --> hello["hello.py"]
    course --> week1["week1"]
    week1 --> greet["greet.py"]
    course --> notes["notes (empty)"]
```

#### 2. Relative paths: directions from where you stand

A **path** is the written route to a file. Folder names are separated by `/`.

- A **relative path** starts from the working directory: `week1/greet.py`.
- An **absolute path** starts from the top of the disk: `/home/ana/course/week1/greet.py`. On Windows it starts with a drive, such as `C:\`.

For a relative path, the rule is:

$$
\text{place Python looks} = \text{working directory} + \text{/} + \text{what you typed}
$$

Each `..` removes one folder from the end of the working directory.

| You are in | You type | Python looks at | Found? |
| --- | --- | --- | --- |
| `/home/ana/course` | `hello.py` | `/home/ana/course/hello.py` | Yes |
| `/home/ana/course` | `week1/greet.py` | `/home/ana/course/week1/greet.py` | Yes |
| `/home/ana` | `hello.py` | `/home/ana/hello.py` | **No** |
| `/home/ana/course/week1` | `../hello.py` | `/home/ana/course/hello.py` | Yes |

> **Misconception: "The terminal finds a file by name from any folder."**  
> It does not. The confusion is understandable, because typing `python` works from every folder. The terminal looks up the **command** (the first word) in a preset list of program folders. It does *not* do that for the **file name** you put after it.

#### 3. Worked example: from blank file to running script

**Step 1. Make a folder and stand in it.**

```
$ pwd
/home/ana
$ mkdir course
$ cd course
$ pwd
/home/ana/course
```

*Why:* `mkdir` makes a folder. The second `pwd` confirms that you moved, so you are not guessing.

**Step 2. Write the script.** Open a plain-text code editor (for example, VS Code, not a word processor). Start a blank file and type:

```python
print("Hello from a file")
print("The second line ran too")
```

Save it as `hello.py` inside `course`.

*Why:* Python needs plain text. Saving puts the code on the disk, which is where Python reads it from.

**Step 3. Check before running.**

```
$ ls
hello.py
```

*Why:* if `ls` shows the name, then `python hello.py` will find it from here.

**Step 4. Run it.**

```
$ python hello.py
Hello from a file
The second line ran too
```

*Why:* `python hello.py` means "start Python and have it carry out the file `hello.py`". The lines run from top to bottom. Python then ends, and the `$` prompt returns.

**Step 5. Break it on purpose, then fix it.**

```
$ cd ..
$ python hello.py
python: can't open file '/home/ana/hello.py': [Errno 2] No such file or directory
$ python course/hello.py
Hello from a file
The second line ran too
```

*Why:* the file never moved, but **you** did. Read the path inside the error message: it is where Python looked. Compare it with where the file really is (`/home/ana/course/hello.py`). The difference, `course/`, is what was missing. (The start of the message can differ between computers.)

#### 4. REPL vs script

Typing `python` with no file name starts the **REPL** (Read, Evaluate, Print, Loop). It reads one line you type, runs it, shows any result, and waits for the next. Its prompt is `>>>`.

```
$ python
Python 3.x.x ...
>>> print("typed in the REPL")
typed in the REPL
>>> "quoted text alone"
'quoted text alone'
>>> exit()
$ ls
hello.py  notes  week1
```

Two things to notice:

1. **No new file appeared.** `ls` shows only what was there before.
2. **The REPL displayed quoted text without `print`.** It shows results as a convenience. A script does not: a line containing only `"quoted text alone"` in a `.py` file displays nothing.

```mermaid
flowchart TD
    subgraph SCRIPT["Script"]
        s1["Code saved in hello.py on disk"] --> s2["python hello.py"]
        s2 --> s3["Runs top to bottom, then ends"]
        s3 --> s4["File is still there: run it again"]
    end
    subgraph REPL["REPL session"]
        r1["python"] --> r2["Type one line, it runs"]
        r2 --> r3["exit()"]
        r3 --> r4["Session is gone: no file was made"]
    end
```

|  | REPL | Script |
| --- | --- | --- |
| Start with | `python` | `python file.py` |
| Best for | Trying one small thing | Work you want to keep |
| After it ends | Session discarded | File remains |
| Shows text without `print` | Yes | No |

> **Misconception: "Code typed into the REPL is saved automatically."**  
> It is not saved as a program. Some setups keep a *history* of typed lines, so the up-arrow key may bring one back later. That is a log for retyping, not a `.py` file you can run.

---

### Faded Example

Now you fill the blanks. The file is at `/home/ana/projects/demo/tools/report.py` and contains:

```python
print("Report ready")
print("End of report")
```

> [!question] Complete the session  
> Your terminal starts in `/home/ana`.
>
> 
>
```
$ pwd
/home/ana
$ cd __________          # (1) go into the demo folder
$ ls
tools
$ python __________      # (2) run report.py from here
```
>
> 3. Write the full path Python looks at for your answer to (2).
> 4. Write the output, in order.
> 5. You run `cd tools`. What do you now type after `python`?
> 6. From `tools`, you run `cd ..` and then `python report.py`. Which full path does Python try, and does it work?
> 7. Earlier you tested `print("Draft")` at `>>>`. Is that line now in `report.py`?

> [!check]- Answer & Why
>
> 1. `cd projects/demo`. This is a relative path, two folders down from `/home/ana`. Using `cd projects` and then `cd demo` is equally correct.
> 2. `python tools/report.py`. You are in `demo`, and the file is inside `tools`.
> 3. `/home/ana/projects/demo/tools/report.py`, which is the working directory plus what you typed.
> 4. `Report ready`, then `End of report`. A script runs top to bottom.
> 5. `python report.py`. You are now in the same folder as the file, so the name alone is the whole route.
> 6. It tries `/home/ana/projects/demo/report.py` and fails. `cd ..` took you out of `tools`.
> 7. No. The REPL never writes into your files. To keep the line, type it into `report.py` in the editor and save.

---

### Boundary Conditions & Failure Modes

"Folder plus typed path" tells you where Python looks. These are the ways it can still surprise you.

| Situation | What happens | What to do |
| --- | --- | --- |
| You edited the file but did not save | Python runs the **old** saved version | Save, then run |
| The file is really `hello.py.txt` | `hello.py` is not found | Run `ls` and read the full name; rename it |
| You typed `python hello` | Python does not add `.py` for you | Type the full file name |
| The name is `my script.py` | The space splits it, and Python looks for `my` | `python "my script.py"`, or avoid spaces |
| You typed `Hello.py` for `hello.py` | Fails on Linux; often works on Windows and macOS | Match capital letters exactly |
| You typed `python hello.py` at `>>>` | A `SyntaxError` message: that is a terminal command, not Python code | `exit()` first, then run it at `$` |
| You used an absolute path | Works from any folder on **your** computer | Expect it to break on a computer with different folders |

One subtle point: a relative path is measured from **where the terminal is**, not from where your code editor's window happens to be looking. Run `pwd` when in doubt.

---

### Exit Check (Unassisted Problem & Transfer)

Close or scroll away from the examples before you start.

> [!question] 1. Write and run from a blank file  
> Starting in your home folder:
>
> - Make a folder `practice`, and inside it a folder `drills`.
> - In `drills`, save a script `two.py` that shows `first` and then `second`.
> - Run it **without leaving** your home folder.
> - Move into `drills` and run it again.
>
> Write the file contents and every command on paper. Then do it on a real computer.

> [!check]- Answer & Why  
> File `two.py`:
>
> 
>
```python
print("first")
print("second")
```
>
> Commands:
>
> 
>
```
mkdir practice
cd practice
mkdir drills
cd ..
python practice/drills/two.py
cd practice/drills
python two.py
```
>
> Both runs show `first` then `second`. The two commands differ although the file is the same, because the starting folder differs. You may save the file at any point after `drills` exists and before the first run.
>
> Common slips: leaving out the quotes inside `print`, saving in `practice` instead of `drills`, or forgetting `cd ..` before the first run (Python would then look for `practice/practice/drills/two.py`).

> [!question] 2. Which commands find the file?  
> Use the folder diagram from the worked example. Your terminal is in `/home/ana/course/notes`. You want to run `greet.py`. For each command, write the path Python looks at, then yes or no.
>
> - a) `python greet.py`
> - b) `python week1/greet.py`
> - c) `python ../greet.py`
> - d) `python ../week1/greet.py`
> - e) `python /home/ana/course/week1/greet.py`

> [!check]- Answer & Why
>
|  | Python looks at | Found? | Why |
| --- | --- | --- | --- |
| a | `/home/ana/course/notes/greet.py` | No | `notes` is empty |
| b | `/home/ana/course/notes/week1/greet.py` | No | `week1` is beside `notes`, not inside it |
| c | `/home/ana/course/greet.py` | No | Went up, but did not go down into `week1` |
| d | `/home/ana/course/week1/greet.py` | **Yes** | Up one, then down into `week1` |
| e | `/home/ana/course/week1/greet.py` | **Yes** | An absolute path ignores where you stand |

> [!question] 3. Transfer: the vanished work  
> Ben spends ten minutes at `>>>` getting three `print` lines to show a welcome message. He closes the window. The next day he opens a terminal and types `python welcome.py`. He never created a file in an editor.
>
> - What does he see, and why?
> - Even if he had created `welcome.py` in a `Downloads` folder inside his home folder, would the same command work from his home folder?
> - Give the shortest route to a program he can rerun.

> [!check]- Answer & Why
>
> - He sees a "can't open file ... No such file or directory" message. The REPL ran his lines but never made `welcome.py`.
> - No. From his home folder, Python looks for `welcome.py` directly in the home folder. He needs `python Downloads/welcome.py`, or `cd Downloads` first.
> - Write the three lines in a blank file, save it as `welcome.py`, check with `ls` that the terminal's folder contains it, then run `python welcome.py`.
>
> These are **two separate failures**: the file not existing, and the file existing somewhere Python was not told to look. Both can produce the same message, so check both.

**Pass mark:** all three correct without looking back, including a real run for problem 1. If a path answer was wrong, redo it by writing out "working directory + typed path" in full.

---

### Retention Anchors

**Decision triggers**

- About to run a file? Ask: **"Where am I, and is the file here?"** (`pwd`, then `ls`).
- See "can't open file"? Read the path in the message and compare it with the file's real location.
- Want to try one line? Use the REPL. Want it tomorrow? Put it in a file.
- See `>>>`? You are talking to Python. See `$`? You are talking to the terminal.

**Invariants**

- Relative path: Python starts from the working directory.
- A script is what is **saved on disk**.
- Ending a REPL session discards what that session set up.

**Error traps**

- "The computer knows where my file is."
- "It ran at `>>>`, so it is saved."
- "I changed it on screen, so Python will see the change." (Only after saving.)
