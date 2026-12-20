## GDB Essentials: Break, Step, Print, Backtrace

### Advance Organizer

**Goal.** By the end of this unit you can take a program that dies with "Segmentation fault" and, using only GDB (the GNU Debugger), find three things:

- the function and line where it died
- the bad value involved
- the earlier line where that value went wrong

**Where this fits.** Two earlier units feed this one.

- *The Call Stack (ch01.it03):* every function call pushes a return address and gets its own frame (a block of stack memory holding that call's arguments and locals).
- *Safety Nets (ch02.it04):* sanitizers can catch a bug while the program runs. A debugger is a different tool. It freezes the program and lets you ask questions.

**Use this procedure when:**

- a program crashes and you do not yet know why
- a program produces a wrong value and you want to watch it get computed
- you want to confirm what a stack frame really holds

**Vocabulary introduced inline:** *debugger*, *breakpoint*, *stepping*, *signal*, *backtrace*, *frame selection*, *debug info*.

**Defaults assumed.** x86-64 Linux, `gcc`, and a recent GDB. Addresses such as `0x7fffffffe0e0` will differ on your machine. The shapes of the outputs will not.

### Entry Prediction

Save this file as `crash1.c`. It stores a student's name, a pointer to their scores, and a score count, then totals the scores.

```c
#include <stdio.h>
#include <string.h>

struct student {
    const char *name;
    int *scores;
    int count;
};

static int *find_scores(const char *name)
{
    static int alice_scores[3] = {90, 85, 77};
    if (strcmp(name, "alice") == 0) {
        return alice_scores;
    }
    return NULL;
}

static int total_score(const struct student *s)
{
    int total = 0;
    for (int i = 0; i < s->count; i++) {
        total += s->scores[i];
    }
    return total;
}

static int report(const struct student *s)
{
    int t = total_score(s);
    printf("%s: %d\n", s->name, t);
    return t;
}

int main(void)
{
    struct student st;
    st.name = "alise";
    st.scores = find_scores(st.name);
    st.count = 3;
    int result = report(&st);
    return result > 0 ? 0 : 1;
}
```

Line numbers matter below. The `static int alice_scores` line is line 12, the `total += ...` line is line 23, and the `st.name = "alise";` line is line 38.

> [!question] Entry Prediction  
> Without running anything, answer three questions:
>
> 1. Compiled and run normally, what does the terminal show?
> 2. Which line will the crash be *reported* on, and which line contains the *first mistake*?
> 3. You decide to debug by adding `printf` calls. Where would you put them, and what could go wrong?
>
> > [!check]- Answer & Why
> >
> > 1. Only `Segmentation fault`. The `printf` in `report` runs *after* `total_score`, and `total_score` is what dies, so no line of normal output appears.
> > 2. The crash is reported at **line 23** (`total += s->scores[i];`). The first mistake is **line 38**: the name is spelled `"alise"`, so `strcmp` in `find_scores` fails and returns `NULL`. Line 39 then stores that `NULL` without checking it. Line 23 is just where the bad value was finally *used*.
> > 3. Most people put `printf`s in `report` and `total_score`, which is where the crash is, so they look at the wrong function first. A subtler problem: if the program's output goes to a file or pipe, the C library holds `printf` text in a buffer and writes it later. A crash can destroy that buffer, so the very line you added to find the bug may never appear. GDB avoids both problems.

### Conceptual Why + Worked Example

#### Why the procedure works

A **debugger** is a program that starts your program under its control. It can stop it, let you look at it, and let it continue. Three ideas make that useful.

1. **Debug info.** Compiling with `-g` makes `gcc` store a table inside the executable. The table maps instruction addresses to source lines, and variable names to where they live. Without it GDB sees only raw addresses. Compiling with `-O0` turns off the optimizer, so the code follows your source line by line. The pair `-g -O0` is the debugging build.
2. **A breakpoint** is a request: "stop *before* this line runs." GDB swaps in a tiny instruction that makes the CPU hand control back to GDB. It restores the original instruction when you continue.
3. **A signal** is the system's way of telling a process something went wrong. Touching an address the program may not use, such as address `0`, raises `SIGSEGV`. By default that kills the process. Under GDB, the process is *frozen at the faulting instruction*, so you can inspect it.

The commands you need fit in one table:

| Group | Command | What it does |
| --- | --- | --- |
| Run | `run` (`r`) | Start the program from the beginning |
| Stop | `break N` or `break func` | Stop before line `N` or at the start of `func` |
| Move | `next` (`n`) | Run one line; a function call on that line counts as part of the line |
| Move | `step` (`s`) | Run one line; if it calls a function that has debug info, go *inside* it |
| Move | `continue` (`c`) | Run until the next breakpoint, a signal, or the end |
| Look | `print expr` (`p`) | Evaluate a C expression in the selected frame and show it |
| Look | `display expr` | Like `print`, and repeats automatically at every later stop |
| Stack | `backtrace` (`bt`) | List every frame, innermost first |
| Stack | `frame N`, `up`, `down` | Select a different frame so `print` works there |

Everything in this table is a command typed at the `(gdb)` prompt. You never change your source file.

#### Worked example, part 1: from the crash to the line

**Step 1: build for debugging.** The `-g -O0` is what lets GDB show names and line numbers.

```text
$ gcc -g -O0 -Wall -Wextra -o crash1 crash1.c
```

**Step 2: start GDB and run.** Rationale: we do not know where to stop yet, so let the crash itself stop us.

```text
$ gdb ./crash1
(gdb) run
Starting program: /home/you/crash1

Program received signal SIGSEGV, Segmentation fault.
0x0000555555555199 in total_score (s=0x7fffffffe0e0) at crash1.c:23
23	        total += s->scores[i];
```

GDB says what happened (`SIGSEGV`), where (function `total_score`, line 23), and what that line is. The leading `0x...` appears because the CPU stopped in the middle of the line.

**Step 3: ask how we got here.** Rationale: the crashing function is only the last link in a chain of calls.

```text
(gdb) backtrace
#0  0x0000555555555199 in total_score (s=0x7fffffffe0e0) at crash1.c:23
#1  0x0000555555555223 in report (s=0x7fffffffe0e0) at crash1.c:30
#2  0x00005555555552b6 in main () at crash1.c:41
```

This is the ch01 call stack, printed as text. Here is the same stack as a picture, with the bug's origin added.

```mermaid
flowchart TB
  ROOT["ROOT CAUSE (main, lines 38-39)<br/>typo 'alise' makes find_scores return NULL<br/>stored into st.scores, never checked"]
  M["#2 main()<br/>st = {name='alise', scores=0x0, count=3}<br/>paused at line 41: call to report"]
  R["#1 report(s)<br/>s = &st<br/>paused at line 30: call to total_score"]
  T["#0 total_score(s)<br/>s = &st, i = 0<br/>FAULT at line 23: reads s->scores[0]"]
  Z["address 0x0<br/>never usable"]
  ROOT -.->|"bad value created here"| M
  M -->|"call pushed return address<br/>(frame #1 resumes here)"| R
  R -->|"call pushed return address<br/>(frame #2 resumes here)"| T
  T -.->|"load from scores = 0x0"| Z
```

Read the diagram top to bottom: the outermost caller is at the top, and the most recent call is at the bottom. The bug was created in the top frame and exploded in the bottom frame. Each frame's line number is the line *it is paused on*: for frames #1 and #2, that is the line containing the call.

**Step 4: print the suspects in frame #0.** Rationale: line 23 reads `s->scores[i]`, so print the things that expression depends on.

```text
(gdb) print s->scores
$1 = (int *) 0x0
(gdb) print i
$2 = 0
(gdb) print *s
$3 = {name = 0x555555556004 "alise", scores = 0x0, count = 3}
```

The scores pointer is `NULL`, and `count` claims there are 3 scores. The program tried to read element 0 at address 0. GDB numbers each printed value (`$1`, `$2`, ...) so you can refer back to it later.

**Step 5: move up to where the data was made.** Rationale: `print` evaluates in the *selected* frame, so we select `main` to see `st` itself.

```text
(gdb) up
#1  0x0000555555555223 in report (s=0x7fffffffe0e0) at crash1.c:30
30	    int t = total_score(s);
(gdb) up
#2  0x00005555555552b6 in main () at crash1.c:41
41	    int result = report(&st);
(gdb) print &st
$4 = (struct student *) 0x7fffffffe0e0
(gdb) print st.name
$5 = 0x555555556004 "alise"
```

Notice that `&st` equals the `s` printed in frames #0 and #1. Pass-by-value copied the *pointer* into each callee. Each frame has its own `s`, and all of them hold the same address.

#### Worked example, part 2: stop earlier and watch

Now we know `scores` was `NULL` before `total_score` started. To find *who* set it, stop before line 39 and step through.

```text
(gdb) break 39
Breakpoint 1 at 0x0000555555555262: file crash1.c, line 39.
(gdb) run
The program being debugged has been started already.
Start it from the beginning? (y or n) y
Starting program: /home/you/crash1

Breakpoint 1, main () at crash1.c:39
39	    st.scores = find_scores(st.name);
(gdb) step
find_scores (name=0x555555556004 "alise") at crash1.c:13
13	    if (strcmp(name, "alice") == 0) {
(gdb) print name
$6 = 0x555555556004 "alise"
(gdb) next
16	    return NULL;
```

We used `step`, not `next`, on line 39 because we wanted to go *inside* `find_scores`. The condition was false, so execution jumped from line 13 straight to line 16, skipping line 14. The name `"alise"` does not match `"alice"`. Last, `continue` shows the earlier crash happening again:

```text
(gdb) continue
Continuing.

Program received signal SIGSEGV, Segmentation fault.
0x0000555555555199 in total_score (s=0x7fffffffe0e0) at crash1.c:23
23	        total += s->scores[i];
```

Now `display`. It is `print` that repeats automatically. At the crash, type:

```text
(gdb) display s->scores
1: s->scores = (int *) 0x0
(gdb) display i
2: i = 0
```

Each time the program stops again (a `next`, `step`, or breakpoint hit), GDB re-prints both lines. That is exactly what you want for a variable that changes inside a loop.

#### Two misconceptions, refuted

> **"The line GDB reports is where the bug was introduced."** No. GDB reports where the program *died*. Here that was line 23, but the mistake was on line 38. The crash site shows the first *use* of a bad value. The bug lives wherever the bad value was produced, often in a different frame. The backtrace and `up` are how you walk toward it.
>
> **"Debugging means editing source to add `printf`."** No. Everything above happened without changing `crash1.c`. Adding `printf` also requires a recompile, can hide lines in an unflushed buffer when the program crashes, and can only show what you thought to print beforehand. GDB lets you ask new questions after the program is already frozen.

### Faded Example

New program, `crash2.c`. It finds the longest word in an array:

```c
#include <stdio.h>
#include <string.h>

static size_t longest(const char *words[], int n)
{
    size_t best = 0;
    for (int i = 0; i < n; i++) {
        size_t len = strlen(words[i]);
        if (len > best) {
            best = len;
        }
    }
    return best;
}

int main(void)
{
    const char *words[] = { "pear", "fig", "banana", NULL };
    int n = 4;
    size_t result = longest(words, n);
    printf("longest = %zu\n", result);
    return 0;
}
```

You build it with `gcc -g -O0 -Wall -Wextra -o crash2 crash2.c` and run `gdb ./crash2`. The first steps are done for you. Your job is to fill the blanks.

```text
(gdb) run
Program received signal SIGSEGV, Segmentation fault.
0x00007ffff7e8a2cd in __strlen_avx2 () from /lib/x86_64-linux-gnu/libc.so.6
(gdb) backtrace
#0  0x00007ffff7e8a2cd in __strlen_avx2 () from /lib/x86_64-linux-gnu/libc.so.6
#1  0x0000555555555175 in longest (words=0x7fffffffe0d0, n=4) at crash2.c:8
#2  0x00005555555551f6 in main () at crash2.c:20
```

The name of frame #0 is the C library's `strlen` and varies by machine. Frame #0 is **not your code**.

> [!question] Faded Example: fill in the blanks
>
> 1. Which command selects the first frame that is *your* code? Give two ways to type it.
> 2. At that frame, which two `print` commands show (a) the loop counter and (b) the element handed to `strlen`? What values do you expect?
> 3. You want to watch `i` and `best` change on every loop pass *before* the crash. At which line do you set the breakpoint, and why *not* `break longest`? Which commands then step through the iterations?
> 4. Which frame and line hold the root cause, and what is it?
>
> > [!note]- Command cheat-sheet (open only if stuck)  
> > `frame N` · `up` · `down` · `print expr` · `display expr` · `break LINE` · `run` · `continue` · `backtrace`
>
> > [!check]- Answer & Why
> >
> > 1. `frame 1` or `up`. Frame #0 is inside the C library, which has no source lines for you. Your code starts at frame #1, so the useful questions are asked there.
> > 2. `print i` gives `$1 = 3`, and `print words[i]` gives `$2 = 0x0`. Index 3 is the `NULL` at the end of the array, and `strlen(NULL)` dies.
> > 3. `break 8`, then `run`, then `display i` and `display best`. `break longest` would stop at line 6, before the loop starts. `i` lives in the `for` loop's own block, so at line 6 GDB would say `No symbol "i" in current context`. Line 8 is inside the loop, so the breakpoint fires on every iteration. Each `continue` shows `i = 1, best = 4`, then `i = 2, best = 4`, then `i = 3, best = 6`. The next `continue` ends with `SIGSEGV` instead of another breakpoint. The pattern shows the loop got through all three real words and then kept going.
> > 4. The faulting *frame* is #1 (`longest`, line 8). The root cause is in frame #2: `main` line 19, `int n = 4;`. The count includes the `NULL` sentinel, but only 3 entries are real words. Run `frame 2` and `print n` to see `4`, and `print words` to see the four entries ending in `0x0`.

### Boundary Conditions & Failure Modes

#### When the procedure breaks

| Situation | What you see | What to do |
| --- | --- | --- |
| Built with `-O2` or `-O3` | `print i` shows `<optimized out>`; lines jump around; `bt` may be missing functions | The optimizer moved or removed variables. Rebuild with `-g -O0` and reproduce |
| Built without `-g` | `bt` shows `?? ()` or only addresses; no source lines | Rebuild with `-g` |
| `step` into a library function | Nothing happens inside; GDB steps *over* it | Library functions without debug info are skipped by `step`. Use `up` to your own frame |
| Crash needs input or arguments | The crash does not happen under GDB | Pass the same arguments: `run arg1 arg2` |
| Breakpoint on a line with no code | GDB moves it to the next line with code | Read the line it reports back |

#### When the crash location is far from the bug

Sometimes the corruption happened long before the crash. If a function overwrites memory it should not touch, later code can crash *far* away from the culprit. GDB still reports the crash line honestly, but that line has no direct connection to the bug. If `bt` shows nonsense frames, treat that as a sign of corrupted stack memory rather than a GDB failure. Later units in this chapter add tools for these harder cases. For now, the discipline is the same: walk the frames, find the first value that is already wrong, and ask which earlier line produced it.

#### A reading skill: frame #0 is not always yours

In `crash2` frame #0 was in the C library. In the exit check below it will be an address with no function at all. Learn to scan the backtrace for the **first frame that names your source file** and start asking questions there.

### Exit Check (Unassisted Problem & Transfer)

Close the cheat-sheet. Use only what you remember.

Save as `crash3.c`:

```c
#include <stdio.h>

struct command {
    const char *name;
    int (*run)(int);
};

static int double_it(int x) { return 2 * x; }
static int square_it(int x) { return x * x; }

static struct command table[3] = {
    { "double", double_it },
    { "square", square_it },
    { "negate", NULL },
};

static int dispatch(const struct command *cmd, int arg)
{
    printf("running %s\n", cmd->name);
    return cmd->run(arg);
}

int main(void)
{
    int total = 0;
    for (int i = 0; i < 3; i++) {
        total += dispatch(&table[i], 5);
    }
    printf("total = %d\n", total);
    return 0;
}
```

> [!question] Unassisted Problem  
> Compile with the right flags, run it under GDB, and report:  
> (a) the exact build command,  
> (b) which frame number is the first one in your own source, and the function and line it names,  
> (c) the bad value, with the command that shows it,  
> (d) the value of `i` in `main` at the moment of the crash.
>
> Write your commands before you open the answer.
>
> > [!check]- Answer & Why  
> > (a) `gcc -g -O0 -Wall -Wextra -o crash3 crash3.c`. The `-g -O0` pair is what makes names and lines visible.
> >
> > (b) After `run`, frame #0 looks like `0x0000000000000000 in ?? ()`. The program tried to *execute* code at address 0, which has no function name and no source line. `bt` then shows frame #1 as `dispatch (cmd=0x... <table+32>, arg=5) at crash3.c:20`. That is the first frame in your own source: **frame #1, `dispatch`, line 20**.
> >
> > Why frame #1 exists at all: the `call` instruction pushed its return address onto the stack *before* jumping to address 0. GDB reads that saved address to find the caller. This is the ch01 mechanism, with the program counter pointing at 0 instead of at a function.
> >
> > (c) Run `up`, then `print cmd->run`. You get `(int (*)(int)) 0x0`. A full `print *cmd` shows `{name = 0x... "negate", run = 0x0}`. The table entry for `"negate"` was never given a function.
> >
> > (d) Run `up` again to reach `main`, then `print i`. You get `2`. The first two table entries worked, and the third entry crashed.
> >
> > The crash line (the call on line 20) is *where* the NULL was used. The mistake is in the table on line 14, where the entry was left empty. This is the same lesson as `crash1`: the reported location and the origin of the bad value are different places.

> [!question] Transfer  
> A teammate compiles `crash2.c` with `gcc -O2 -o crash2 crash2.c` and sends you this GDB output after a crash:
>
> 
>
```text
(gdb) print i
$1 = <optimized out>
(gdb) print n
$2 = <optimized out>
```
>
> (1) What does `<optimized out>` mean, and does it tell you the variable was 0? (2) What single change gets you usable values? (3) If you could not rebuild, what is the least you could still get from the crashed program?
>
> > [!check]- Answer & Why  
> > (1) It means the optimized machine code no longer stores that variable anywhere GDB can find at that instruction. The compiler may have kept it only in a register briefly, or removed it. It says *nothing* about the value, so it is not 0.
> >
> > (2) Rebuild with `gcc -g -O0 -o crash2 crash2.c` and reproduce the crash. With the optimizer off, every variable has a stable home and a stable source line.
> >
> > (3) You can still run `bt` for the chain of function names, and `up` and `down` to move between frames. You can still print any value the compiler happened to keep. You lose reliable local variables and exact line numbers, which are what the unit's worked examples relied on. That is why debugging builds use `-O0`.

### Retention Anchors

**Decision triggers**

| If you see... | Then... |
| --- | --- |
| `Program received signal SIGSEGV` | Type `backtrace` before anything else |
| Frame #0 is `?? ()` or in a library | `up` until a frame names *your* source file, then `print` there |
| A value looks wrong | Ask which earlier line set it; `break` just before that line and `step` or `next` through it |
| A loop variable matters | `break` on a line *inside* the loop and `display` the variable |
| `<optimized out>` | Rebuild with `-g -O0`; do not guess |

**Invariants to hold in your head**

- Frame #0 is the innermost (most recent) call; the highest number is the outermost.
- `next`, `step`, and `continue` move the program; `up`, `down`, and `frame` move only your *view*.
- `print` and `display` evaluate in the *selected* frame, not necessarily frame #0.
- The line shown for frames #1 and up is the line holding the call, because that is where they are paused.

**Error traps**

- Believing the crash line is the bug line. It is only where the bad value was used.
- Reading `<optimized out>` as "zero" or "unused."
- Setting a breakpoint outside a loop, then asking for the loop variable.
- Using `step` where you meant `next`, and ending up deep in code you did not write.
- Reaching for `printf` before asking GDB; the buffer may swallow your evidence at the moment of the crash.
