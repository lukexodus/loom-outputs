## The Shell, the Compile Pipeline, and the Build Loop

### Advance Organizer

**Goal.** By the end you can start from an empty directory, write a C source file and a `Makefile`, build the program, run it, and read its **exit status** (a small number a finished program hands back to the shell to say how it went). You will also be able to name the four stages `gcc` hides inside one command.

**Prerequisites (refresher).** You have a Linux environment (native, WSL, VM, or container) with `gcc`, `make`, `gdb`, and `valgrind` installed, and you can type and save a plain-text file in an editor.

**Plain-language vocabulary.**

| Term | Meaning |
| --- | --- |
| Terminal | The window where you type commands |
| Shell | The program inside the terminal that reads each line you type and runs it (usually `bash`) |
| Directory | A folder; the shell is always "standing in" one, its *current directory* |
| Flag | An option starting with `-` that changes how a command behaves, such as `-o` |
| Source file | A plain-text file of C code, such as `main.c` |

**When this applies.** Every program in this course is built and run with this loop, so the habit starts here.

---

### Entry Prediction

> [!question] Entry Prediction  
> You save this file as `main.c`:
>
> 
>
```c
#define ANSWER 42

int main(void) {
    return ANSWER;
}
```
>
> (Treat `int main(void)` as a required opening shape for now; later units explain each word.) You type `gcc main.c -o main`, then `./main`, then `echo $?`.
>
> 1. How many separate steps do you think happen inside that single `gcc` command?
> 2. What number do you expect `echo $?` to print?
> 3. You change `42` to `7`, save, and run `./main` again **without rebuilding**. What does `echo $?` print?

> [!check]- Answer & Why
>
> 1. **Four**, not one: preprocess, compile, assemble, link. `gcc` is a manager that launches a different tool for each stage and deletes the in-between files afterward. The next section runs them one at a time.
> 2. **42.** `main` returns `ANSWER`, which the preprocessor replaces with `42`. The shell stores that returned number in `$?`.
> 3. **Still 42.** `./main` runs the old built file. Editing the source changes only text; nothing is rebuilt until you rebuild. Forgetting this is the most common beginner confusion, and the `Makefile` below automates the fix.

---

### Conceptual Why + Worked Example

#### Part A: Shell basics you need (concrete first)

Open your terminal and type each line, reading the output.

```bash
pwd                       # print working directory: where am I standing?
mkdir -p ~/lab/ch00it03   # make a directory (-p also makes missing parents)
cd ~/lab/ch00it03         # change directory: walk into it
ls                        # list files here (empty for now)
```

Create `main.c` in your editor (contents above), save it in this directory, then:

```bash
ls            # now shows: main.c
cat main.c    # print the file's text to the screen
```

**Why this matters.** `gcc` and `make` look for files relative to your current directory. If `cd` took you somewhere else, they will not find `main.c`.

#### Part B: Exit status (`$?`)

When any program ends, it hands the shell a number. By convention on Linux, **0 means success** and **any other number means "something to report"**. The shell keeps the most recent number in the variable `$?`.

```bash
true;  echo $?    # prints 0
false; echo $?    # prints 1
```

Two rules follow from how `$?` works:

- `$?` is overwritten by *every* command, including `echo` itself. Read it **immediately** after the command you care about.
- Only the low 8 bits survive. This is the fixed-width wraparound from earlier: a status can only hold 0 to 255, so returning `300` arrives as $300 \bmod 256 = 44$.

#### Part C: The four stages, run one at a time

```mermaid
flowchart LR
  A["main.c<br/>C text with #define"] -->|"gcc -E<br/>1 preprocess"| B["main.i<br/>text, #define expanded"]
  B -->|"gcc -S<br/>2 compile"| C["main.s<br/>CPU instructions as text"]
  C -->|"gcc -c<br/>3 assemble"| D["main.o<br/>machine code, not runnable yet"]
  D -->|"gcc, no -c<br/>4 link"| E["main<br/>runnable program"]
```

Run each stage and inspect its output.

```bash
gcc -E main.c -o main.i    # 1. preprocess
cat main.i
```

**Output** (lines starting with `#` are bookkeeping notes and vary by system; the end is what matters):

```
# 1 "main.c"

int main(void) {
    return 42;
}
```

**Rationale.** The preprocessor does only text substitution: `ANSWER` became `42`. It understands no C meaning at all.

```bash
gcc -S main.i -o main.s    # 2. compile: C text -> CPU instruction text
grep 42 main.s             # find the line holding our number
gcc -c main.s -o main.o    # 3. assemble: instruction text -> machine code
file main.o                # describes the file's kind
nm main.o                  # lists names the file defines
```

**Rationale.** Reading `main.s` line by line is a later unit; for now only notice that the `42` survived into it. `file` reports something like `ELF 64-bit LSB relocatable, x86-64`; wording varies. "Relocatable" means the pieces are built but their final positions are not fixed. `nm` shows a line ending in `T main`: this file *defines* `main`.

```bash
gcc main.o -o main         # 4. link: join pieces into a runnable program
./main; echo $?            # prints 42
```

**Rationale.** The linker adds the small startup code that begins the program and calls your `main`, then writes the finished executable. Only now can `./main` run.

**Key Points**

- One `gcc` command = four tools in a row; each stage reads one file kind and writes the next.
- You can stop after any stage with `-E`, `-S`, or `-c`, and inspect the result.

---

### The Edit-Compile-Run Loop with a Minimal Makefile

Typing `gcc ...` repeatedly invites the "forgot to rebuild" error from the Entry Prediction. `make` is a tool that reads a file named exactly `Makefile` and rebuilds only what is out of date.

Create `Makefile` (the indented lines **must start with a Tab character**, not spaces):

```make
CC = gcc
CFLAGS = -Wall -Wextra -g

main: main.c
	$(CC) $(CFLAGS) -o main main.c

clean:
	rm -f main

.PHONY: clean
```

**Reading it.**

- `main: main.c` is a **rule**: the *target* `main` is built from the *prerequisite* `main.c`.
- The Tab-indented line is the **recipe**, the command `make` runs.
- `-Wall -Wextra` ask `gcc` to *warn* about legal-but-suspicious code. `-g` keeps extra labels in the program so `gdb` can use them in later units.
- `.PHONY: clean` tells `make` that `clean` is an action, not a file to build.

**The loop in action.**

```bash
make            # runs gcc; builds main
make            # prints: make: 'main' is up to date.
./main; echo $? # 42
# edit main.c: change 42 to 7, save
make            # rebuilds because main.c is newer than main
./main; echo $? # 7
make clean      # deletes the built program
```

**Why it works.** `make` compares file modification times. If the prerequisite is newer than the target, the recipe is stale and reruns; otherwise it is skipped.

```mermaid
flowchart LR
  E["edit main.c"] --> M["make"]
  M -->|"main.c newer than main"| G["gcc rebuilds main"]
  M -->|"main is up to date"| S["nothing to do"]
  G --> R["./main; echo $?"]
  S --> R
  R -->|"wrong result"| E
```

---

### Faded Example

You now have a second program. Fill in the blanks yourself before opening the key.

`seven.c`:

```c
#define N 7

int main(void) {
    return N + 1;
}
```

> [!question] Faded Example  
> Prompts only; type each step:
>
> 1. Which command stops after preprocessing and writes `seven.i`?
> 2. In `seven.i`, what will the line inside `main` look like?
> 3. Which command produces `seven.o` from `seven.s`?
> 4. Write the three-line `Makefile` (rule only, with `CC` and `CFLAGS` omitted so you use plain `gcc`) that builds `seven` from `seven.c`.
> 5. After `make`, what does `./seven; echo $?` print? And if you then type `echo $?` a second time, what appears?

> [!check]- Answer & Why
>
> 1. `gcc -E seven.c -o seven.i`.
> 2. `return 7 + 1;`. The preprocessor substitutes text only; it does **not** compute `8`. The addition is handled in a later stage.
> 3. `gcc -c seven.s -o seven.o` (assemble stage).
> 4. 
>
   ```make
   seven: seven.c
   	gcc -o seven seven.c
   ```
>
>    The second line starts with a Tab. Target on the left of the colon, prerequisite on the right, recipe below.
> 5. First `8`, then `0`. The first `echo $?` reports `./seven`'s status. But that `echo` is itself a command that succeeded, so the second `echo $?` reports **its** status, `0`. This is the "read `$?` immediately" rule in action.

---

### Boundary Conditions & Failure Modes

**Misconception 1: "`gcc` turns source into an executable in one opaque step."** Refuted above: four visible stages. Here is proof they are separate. Create `nomain.c`:

```c
int helper(void) {
    return 1;
}
```

```bash
gcc -c nomain.c -o nomain.o   # succeeds: stages 1-3 only need valid C
gcc nomain.o -o nomain        # fails at stage 4
```

The link stage reports an error containing `undefined reference to 'main'` (exact wording varies). The earlier stages passed; only the linker, which needs a `main` to start the program, objected.

**Misconception 2: "A program that compiles without errors is correct."** A successful build means only that the text followed C's grammar and the checks `gcc` performs. Suppose you want a program that returns `11` but write:

```c
int main(void) {
    return 7 + 3;
}
```

It compiles cleanly, `make` succeeds, and `./main; echo $?` prints `10`. The build loop proves nothing about whether the result is *what you meant*. Running and checking is your job; later chapters add `gdb`, Valgrind, and ASan because many bugs compile fine and misbehave only at run time.

| Symptom | Cause | Fix |
| --- | --- | --- |
| `Makefile:3: *** missing separator.` | Recipe line starts with spaces, not a Tab | Retype the line starting with a Tab; check your editor's tab-to-spaces setting |
| `make: *** No rule to make target 'main'` | No `Makefile` here, or wrong directory | `pwd`, `ls`, then `cd` to the right place |
| Edits have no effect, `make` says up to date | Source file missing from the rule's prerequisites | List every source file after the colon |
| `gcc` prints warnings but `make` succeeds | Warnings are not errors | Read and fix them anyway; they often flag real bugs |
| `./main` prints `bash: ./main: No such file` | Build failed or was never run | Scroll up for the first error; fix it and rerun `make` |
| Status looks wrong, e.g. `44` for `return 300` | Only the low 8 bits survive | Return values from 0 to 255 only |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit Check: Unassisted Problem  
> Using only a terminal and an editor, starting from an **empty directory**:
>
> 1. Create and enter a directory named `gate`.
> 2. Write `answer.c` so that the finished program's exit status is `17`, and use a `#define` for the number.
> 3. Write a `Makefile` with a rule that builds `answer` using `-Wall -Wextra -g`, plus a `clean` target.
> 4. Build, run, and display the exit status. Then change the status to `23`, rebuild with one command, and confirm.
>
> Write down the exact commands and file contents, then open the key.

> [!check]- Answer & Why
>
> 
>
```bash
mkdir -p gate && cd gate
```
>
> `answer.c`:
>
> 
>
```c
#define STATUS 17

int main(void) {
    return STATUS;
}
```
>
> `Makefile` (Tab before each recipe):
>
> 
>
```make
CC = gcc
CFLAGS = -Wall -Wextra -g

answer: answer.c
	$(CC) $(CFLAGS) -o answer answer.c

clean:
	rm -f answer

.PHONY: clean
```
>
> 
>
```bash
make
./answer; echo $?    # 17
# edit: STATUS 17 -> 23, save
make                 # rebuilds, because answer.c is newer
./answer; echo $?    # 23
```
>
> **Why each piece is needed.** The `cd` makes `make` find the `Makefile`. `answer.c` listed as a prerequisite is what triggers the rebuild after your edit. `echo $?` must follow `./answer` on the same line or immediately after, before any other command overwrites it.

> [!question] Exit Check: Transfer  
> A teammate writes a program meant to signal a serious failure by returning `256`, builds it with no errors and no warnings, runs `./tool; echo $?`, and sees `0`. They conclude, "`gcc` compiled it cleanly and the shell says success, so it works." Using what you know, (a) explain the printed `0`, and (b) say what is wrong with their conclusion.

> [!check]- Answer & Why  
> (a) Only the low 8 bits of the returned number reach the shell, so the status is $256 \bmod 256 = 0$, the exact wraparound rule from fixed-width arithmetic. The program intended "failure" but the shell received "success."  
> (b) A clean compile says only that the text was valid C. It says nothing about whether the program's behavior matches the intent. The fix is to return a value from 1 to 255, and the habit is to *run and check the observed status*, not to trust the build.

---

### Retention Anchors

**Decision triggers**

- Something changed in a `.c` file → run `make`, **then** `./prog; echo $?`.
- A build fails → read the **first** error message, not the last; later errors often cascade from it.
- Unsure which stage is failing → run `gcc -E`, `-S`, `-c` separately and see which one stops.

**Invariants**

- Four stages, always in order: preprocess → compile → assemble → link.
- `make` rebuilds a target only when a prerequisite is newer.
- `$?` holds the status of the **last** command only, and only values 0 to 255.
- Status `0` means success; non-zero means "something to report."

**Common error traps**

- Spaces instead of a Tab in a recipe line.
- Editing the source and running the old binary.
- Running `echo $?` after another command has already replaced it.
- Reading "compiled without errors" as "correct."

**Next Steps.** The next unit (ch00.it04) opens the CPU itself: what it means for a processor to run the instruction text you saw land in `main.s`. Until then, repeat the unaided gate from a fresh empty directory until it takes no lookups.
