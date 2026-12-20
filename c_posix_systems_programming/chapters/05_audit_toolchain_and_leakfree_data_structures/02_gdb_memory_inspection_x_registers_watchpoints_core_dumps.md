## GDB Memory Inspection: x, Registers, Watchpoints, Core Dumps

### Advance Organizer

**Goal.** Given a program whose data is wrong and where no line of code "looks" guilty, you will (1) read raw bytes and registers with `x` and `info registers`, (2) set a **watchpoint** (a tripwire on memory that stops the program the instant a value changes), and (3) open a **core dump** (a file the operating system writes when a program dies, holding a frozen copy of its memory and registers) to examine a crash after the program is gone.

**Refreshers.** From ch05.it01: `break`, `run`, `next`, `print`, and `backtrace` let you stop at a *line of code* and look at variables. From ch03.it01: a pointer is a typed address, so `a->balance` means "the 4 bytes at address `a` plus 8, read as an `int`".

**When this procedure applies.** A value is wrong and no line near it mentions it, or the program died and you only have what it left behind. A breakpoint asks "when does the program reach this *line*?" A watchpoint asks "when does this *memory* change?"

**Case file** (`ledger.c`, compiled with `gcc -g -O0 -Wall -Wextra -o ledger ledger.c`). It prints `balance=7824749 limit=500`, yet `balance` is only ever assigned `100`:

```c
 10  static void set_name(struct account *a, const char *src)
 11  {
 12      size_t i = 0;
 13      while (src[i] != '\0') {
 14          a->name[i] = src[i];
 15          i++;
 16      }
 17      a->name[i] = '\0';
 18  }
 19
 20  int main(void)
 21  {
 22      struct account *a = malloc(sizeof *a);   /* struct: char name[8]; int balance; int limit; */
 23      if (a == NULL) return 1;
 24      a->balance = 100;
 25      a->limit   = 500;
 26      set_name(a, "Bartholomew");
 27      printf("balance=%d limit=%d\n", a->balance, a->limit);
 28      free(a);
 29      return 0;
 30  }
```

> [!question] Entry Prediction  
> You run `break 27`, then `run`, then `print a->balance`. GDB prints `7824749`.
>
> 1. Can you now learn *who* wrote that number by typing `next` and `print`? Why or why not?
> 2. Later you tell GDB "stop the moment these 4 bytes change." When it stops, will the source line it shows be the line that did the write, the line before it, or the line after it?
>
> > [!check]- Answer & Why
> >
> > 1. No. By line 27 the damage is finished and the writer has already returned. No line in `main` mentions `balance` after line 24, so stepping gives nothing to look at. A breakpoint finds *code*; this bug lives in *data*.
> > 2. The line **after**. The CPU finishes the store instruction before GDB gets control, so the program counter (`rip`, the address of the next instruction) already points past the write. You will practise reading this offset below.

---

### Conceptual Why + Worked Example

#### Part A: the three tools

| Tool | Question it answers | Syntax |
| --- | --- | --- |
| `x` (examine) | "What raw bytes sit at this address?" | `x/NFU address` |
| `info registers` | "What do the CPU registers hold right now?" | `info registers rax rdx rip` |
| `watch` | "Who changes this memory?" | `watch -location expr` |

`x/NFU` has three letters you choose. **N** is how many units to show. **F** is the format: `x` hex, `d` signed decimal, `c` character, `s` NUL-terminated string, `i` machine instruction. **U** is the unit size: `b` 1 byte, `h` 2 bytes, `w` 4 bytes, `g` 8 bytes. So `x/16xb a` means "16 units, hex, 1 byte each, starting at the address in `a`." The address operand can be a pointer, `&variable`, or a register such as `$pc` (the program counter, a GDB alias for `rip`) or `$rsp`.

Why `x` exists: **`print` interprets** memory through the declared C type of the expression, while `x` shows the bytes and lets *you* choose the interpretation. Typed view and raw view are two lenses on the same byte-addressed memory (ch00.it02).

> [!warning] Misconception: "`print` shows what is in memory, whatever the type"  
> It doesn't. `print a->balance` reads 4 bytes *because* the field is declared `int`, and it decodes them as a little-endian two's-complement number. `print a->name` decodes 8 bytes as characters. Same address space, different decoding. If a bug comes from a wrong type or wrong size, `print` can hide it and `x` will expose it.

**How a watchpoint works.** x86-64 CPUs have **debug address registers**: 4 special registers that hold addresses to guard. The hardware compares the address of every store against them at full speed. GDB's `watch` programs these registers for you.

```mermaid
flowchart LR
  A["CPU executes a store<br/>mov BYTE PTR [rdx], al"] --> B{"Store address inside a<br/>guarded range?<br/>(debug register compare)"}
  B -- no --> C["Keep running at full speed"]
  B -- yes --> E["CPU stops after the store completes<br/>and hands control to GDB"]
  E --> D{"GDB: new value differs<br/>from saved Old value?"}
  D -- no --> C
  D -- yes --> F["GDB prints Old / New, the call site,<br/>and the line AFTER the store"]
```

Two consequences. A hardware watchpoint costs almost nothing while the program runs. And writing the *same* value back never reports, because GDB compares old and new.

#### Part B: catching the overwriting store

**Step 1: build, then switch to Intel assembly syntax** (the notation from ch01.it01; GDB defaults to AT&T).

```text
$ gcc -g -O0 -Wall -Wextra -o ledger ledger.c
$ ./ledger
balance=7824749 limit=500
$ gdb -q ./ledger
(gdb) set disassembly-flavor intel
```

**Step 2: stop at the start of `set_name`, then look at the struct two ways.** Your addresses will differ from those below. Follow the relationships, not the digits.

```text
(gdb) break set_name
Breakpoint 1 at 0x1199: file ledger.c, line 12.
(gdb) run
Breakpoint 1, set_name (a=0x5555555592a0, src=0x555555556004 "Bartholomew") at ledger.c:12
12	    size_t i = 0;
(gdb) print a->balance
$1 = 100
(gdb) x/16xb a
0x5555555592a0:	0x00	0x00	0x00	0x00	0x00	0x00	0x00	0x00
0x5555555592a8:	0x64	0x00	0x00	0x00	0xf4	0x01	0x00	0x00
```

*Why this step:* it establishes the "before" picture. The first 8 bytes are whatever `malloc` returned (often zeros, not guaranteed). Bytes 8–11 are `0x64` = 100, stored little-endian. Bytes 12–15 are `f4 01` = `0x01f4` = 500.

**Step 3: set the tripwire on the address, then continue.**

```text
(gdb) watch -location a->balance
Hardware watchpoint 2: -location a->balance
(gdb) continue
Continuing.

Hardware watchpoint 2: -location a->balance

Old value = 100
New value = 109
set_name (a=0x5555555592a0, src=0x555555556004 "Bartholomew") at ledger.c:15
15	        i++;
```

*Why `-location`:* GDB evaluates `a->balance` once, takes the resulting *address*, and guards that address. It no longer depends on the variable `a` staying in scope. *Why the word "Hardware":* it confirms the debug registers are in use. *Why line 15:* the write was line 14; GDB reports the line after, as predicted.

**Step 4: interrogate the stop with registers.**

```text
(gdb) print i
$2 = 8
(gdb) info registers rax rdx rip
rax            0x6d                109
rdx            0x5555555592a8      93824992252584
rip            0x5555555551be      0x5555555551be <set_name+53>
(gdb) x/i $pc
=> 0x5555555551be <set_name+53>:	add    QWORD PTR [rbp-0x8],0x1
```

*Reading it:* the store was `mov BYTE PTR [rdx], al`. `rdx` equals `a + 8`, which is exactly `&a->balance`. The low byte of `rax` is `0x6d`, the character `'m'` (a character is stored as one byte; `'m'` is number `0x6d`), the byte just written. `rip` points at the *next* instruction (`i++`), which is why line 15 was shown. And `i` is `8`: the loop is writing `name[8]`, one past the end of an 8-byte array.

**Step 5: see the damage as bytes, then as types.**

```text
(gdb) x/16xb a
0x5555555592a0:	0x42	0x61	0x72	0x74	0x68	0x6f	0x6c	0x6f
0x5555555592a8:	0x6d	0x00	0x00	0x00	0xf4	0x01	0x00	0x00
(gdb) print a->name
$3 = "Bartholo"
(gdb) print/x a->balance
$4 = 0x6d
(gdb) print *(char *)&a->balance
$5 = 109 'm'
```

*Why:* the last line casts the same 4 bytes to a 1-byte `char`, and `print` renders the identical memory as a letter. That is the misconception above, refuted by experiment.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 150" width="640" role="img" aria-label="struct account byte layout after set_name (svg_diagram)">  
<title>struct account byte layout after set_name (svg_diagram)</title>  
<text x="164" y="20" text-anchor="middle" font-family="monospace" font-size="12" fill="#888">name[8] offsets 0-7</text>  
<text x="380" y="20" text-anchor="middle" font-family="monospace" font-size="12" fill="#888">balance offsets 8-11</text>  
<text x="524" y="20" text-anchor="middle" font-family="monospace" font-size="12" fill="#888">limit offsets 12-15</text>  
<rect x="20" y="30" width="36" height="34" fill="`#cfe2ff`" stroke="#444" />  
<text x="38" y="52" text-anchor="middle" font-family="monospace" font-size="13" fill="#111">42</text>  
<text x="38" y="80" text-anchor="middle" font-family="monospace" font-size="10" fill="#888">+0</text>  
<rect x="56" y="30" width="36" height="34" fill="`#cfe2ff`" stroke="#444" />  
<text x="74" y="52" text-anchor="middle" font-family="monospace" font-size="13" fill="#111">61</text>  
<text x="74" y="80" text-anchor="middle" font-family="monospace" font-size="10" fill="#888">+1</text>  
<rect x="92" y="30" width="36" height="34" fill="`#cfe2ff`" stroke="#444" />  
<text x="110" y="52" text-anchor="middle" font-family="monospace" font-size="13" fill="#111">72</text>  
<text x="110" y="80" text-anchor="middle" font-family="monospace" font-size="10" fill="#888">+2</text>  
<rect x="128" y="30" width="36" height="34" fill="`#cfe2ff`" stroke="#444" />  
<text x="146" y="52" text-anchor="middle" font-family="monospace" font-size="13" fill="#111">74</text>  
<text x="146" y="80" text-anchor="middle" font-family="monospace" font-size="10" fill="#888">+3</text>  
<rect x="164" y="30" width="36" height="34" fill="`#cfe2ff`" stroke="#444" />  
<text x="182" y="52" text-anchor="middle" font-family="monospace" font-size="13" fill="#111">68</text>  
<text x="182" y="80" text-anchor="middle" font-family="monospace" font-size="10" fill="#888">+4</text>  
<rect x="200" y="30" width="36" height="34" fill="`#cfe2ff`" stroke="#444" />  
<text x="218" y="52" text-anchor="middle" font-family="monospace" font-size="13" fill="#111">6f</text>  
<text x="218" y="80" text-anchor="middle" font-family="monospace" font-size="10" fill="#888">+5</text>  
<rect x="236" y="30" width="36" height="34" fill="`#cfe2ff`" stroke="#444" />  
<text x="254" y="52" text-anchor="middle" font-family="monospace" font-size="13" fill="#111">6c</text>  
<text x="254" y="80" text-anchor="middle" font-family="monospace" font-size="10" fill="#888">+6</text>  
<rect x="272" y="30" width="36" height="34" fill="`#cfe2ff`" stroke="#444" />  
<text x="290" y="52" text-anchor="middle" font-family="monospace" font-size="13" fill="#111">6f</text>  
<text x="290" y="80" text-anchor="middle" font-family="monospace" font-size="10" fill="#888">+7</text>  
<rect x="308" y="30" width="36" height="34" fill="`#ffd9b3`" stroke="#444" />  
<text x="326" y="52" text-anchor="middle" font-family="monospace" font-size="13" fill="#111">6d</text>  
<text x="326" y="80" text-anchor="middle" font-family="monospace" font-size="10" fill="#888">+8</text>  
<rect x="344" y="30" width="36" height="34" fill="`#ffd9b3`" stroke="#444" />  
<text x="362" y="52" text-anchor="middle" font-family="monospace" font-size="13" fill="#111">65</text>  
<text x="362" y="80" text-anchor="middle" font-family="monospace" font-size="10" fill="#888">+9</text>  
<rect x="380" y="30" width="36" height="34" fill="`#ffd9b3`" stroke="#444" />  
<text x="398" y="52" text-anchor="middle" font-family="monospace" font-size="13" fill="#111">77</text>  
<text x="398" y="80" text-anchor="middle" font-family="monospace" font-size="10" fill="#888">+10</text>  
<rect x="416" y="30" width="36" height="34" fill="`#ffd9b3`" stroke="#444" />  
<text x="434" y="52" text-anchor="middle" font-family="monospace" font-size="13" fill="#111">00</text>  
<text x="434" y="80" text-anchor="middle" font-family="monospace" font-size="10" fill="#888">+11</text>  
<rect x="452" y="30" width="36" height="34" fill="`#e5e5e5`" stroke="#444" />  
<text x="470" y="52" text-anchor="middle" font-family="monospace" font-size="13" fill="#111">f4</text>  
<text x="470" y="80" text-anchor="middle" font-family="monospace" font-size="10" fill="#888">+12</text>  
<rect x="488" y="30" width="36" height="34" fill="`#e5e5e5`" stroke="#444" />  
<text x="506" y="52" text-anchor="middle" font-family="monospace" font-size="13" fill="#111">01</text>  
<text x="506" y="80" text-anchor="middle" font-family="monospace" font-size="10" fill="#888">+13</text>  
<rect x="524" y="30" width="36" height="34" fill="`#e5e5e5`" stroke="#444" />  
<text x="542" y="52" text-anchor="middle" font-family="monospace" font-size="13" fill="#111">00</text>  
<text x="542" y="80" text-anchor="middle" font-family="monospace" font-size="10" fill="#888">+14</text>  
<rect x="560" y="30" width="36" height="34" fill="`#e5e5e5`" stroke="#444" />  
<text x="578" y="52" text-anchor="middle" font-family="monospace" font-size="13" fill="#111">00</text>  
<text x="578" y="80" text-anchor="middle" font-family="monospace" font-size="10" fill="#888">+15</text>  
<path d="M308 90 L308 98 L452 98 L452 90" fill="none" stroke="`#c2410c`" stroke-width="2" />  
<text x="380" y="116" text-anchor="middle" font-family="monospace" font-size="12" fill="`#c2410c`">stores to name[8..11] land here</text>  
<text x="380" y="136" text-anchor="middle" font-family="monospace" font-size="11" fill="#888">balance was 64 00 00 00 before the loop</text>  
</svg>

**Step 6: name the culprit and the cause.**

```text
(gdb) backtrace
#0  set_name (a=0x5555555592a0, src=0x555555556004 "Bartholomew") at ledger.c:15
#1  0x… in main () at ledger.c:26
```

Two more `continue` commands report `Old = 109, New = 25965` (`0x656d`) and `Old = 25965, New = 7824749` (`0x0077656d`). Writing the final `0x00` changes nothing, so it never reports. That total matches the program's output exactly.

> [!tip] Before a fourth `continue`  
> Run `delete 2` first. Otherwise a stop inside `free` is plausible, because the allocator reuses freed memory for its own bookkeeping. [Inference: exact behaviour depends on the glibc version.] That stop is the allocator, not your bug.

**Root cause:** `set_name` copies `strlen("Bartholomew") + 1 = 12` bytes into an 8-byte field with no bound. Bytes 8–11 spill into `balance`. Nothing is detected because the overflow stays *inside* the same `malloc` block. The fix is the bounded idiom you already know: `snprintf(a->name, sizeof a->name, "%s", src);`.

#### Part C: post-mortem with a core dump

> [!warning] Misconception: "a core dump needs the program to still be running"  
> The opposite. A core dump exists *because* the program is gone. The operating system wrote its memory and registers into a file at the moment of death. GDB then loads that file instead of a live process.

`crash.c` looks up account id `8`, which does not exist, gets `NULL`, and reads through it:

```text
$ gcc -g -O0 -Wall -Wextra -o crash crash.c
$ ulimit -c unlimited
$ ./crash
14
Segmentation fault (core dumped)
$ ls core*
core
$ gdb -q ./crash core
Core was generated by `./crash'.
Program terminated with signal SIGSEGV, Segmentation fault.
#0  0x… in total (tbl=0x7ffe…, n=2, id=8) at crash.c:18
18	    return hit->id * 2;
(gdb) print hit
$1 = (struct account *) 0x0
(gdb) x/i $pc
=> 0x…  <total+50>:	mov    eax,DWORD PTR [rax+0x8]
(gdb) info registers rax
rax            0x0                 0
(gdb) frame 1
#1  0x… in main () at crash.c:25
(gdb) print tbl
$2 = {{name = "ann\000\000\000\000", id = 7}, {name = "bo\000\000\000\000\000", id = 9}}
(gdb) next
The program is not being run.
```

*Why each step:* `ulimit -c unlimited` lifts the default size limit of 0, which suppresses core files, for this shell only. `SIGSEGV` is the name the operating system gives to "the program touched memory it may not touch". `print hit` shows the pointer was `0x0`. The faulting instruction reads `[rax + 0x8]`, which is address 8: field `id` sits at offset 8 of a struct that starts at address 0. `frame 1` and `print tbl` still work because the snapshot holds memory. `next` fails because nothing is running; you can inspect but never execute.

---

### Faded Example

`queue.c` should print `count=4` but prints `count=40`.

```c
  8  int main(void)
  9  {
 10      struct tally t;              /* struct tally { int slots[4]; int count; }; */
 11      t.count = 4;
 12      for (int i = 0; i <= 4; i++) {
 13          t.slots[i] = i * 10;
 14      }
 15      printf("count=%d\n", t.count);
 16      return 0;
 17  }
```

> [!question] Fill in the blanks (no hints beyond the tools above)
>
> 1. Stop the program right after `t.count = 4;` has executed: `break ___`, then `run`.
> 2. Guard the variable: `watch ___`.
> 3. After `continue`: what are Old and New, which source line is shown, and what does `print i` show?
> 4. Show the whole struct as decimal 4-byte words: `x/___ &t`. What do you expect to see?
> 5. Root cause in one sentence.
>
> > [!check]- Answer & Why
> >
> > 1. `break 12`. A breakpoint stops *before* its line runs, so line 11 has already executed and `count` is `4`.
> > 2. `watch t.count` (or `watch -location t.count`). `t` is a local in `main`, which stays alive for the whole program, so either form is safe here.
> > 3. `Old value = 4`, `New value = 40`, shown at line 12, with `i` equal to `4`. The store on line 13 completed; `rip` now points at the `i++` that belongs to line 12.
> > 4. `x/5dw &t` prints `0 10 20 30` on one line and `40` on the next (4 words per row). The fifth word *is* `count`.
> > 5. The loop condition `i <= 4` runs five times over an array of four slots. `slots[4]` is one past the end, and in the struct layout that memory is `count`. Use `i < 4`, or better, `i < (int)(sizeof t.slots / sizeof t.slots[0])`.

---

### Boundary Conditions & Failure Modes

| Situation | What happens | What to do |
| --- | --- | --- |
| Watched region too big or too many | x86-64 has 4 debug address registers, each guarding up to 8 aligned bytes. Beyond that GDB falls back to a **software watchpoint** (confirmation line lacks the word `Hardware`): it single-steps every instruction, often orders of magnitude slower. | Watch the *victim* (a 4- or 8-byte field), not the whole buffer. Check for `Hardware` every time. |
| Hardware unavailable | Some virtual machines or containers do not expose debug registers; GDB silently uses software watchpoints. | Same check; expect slowness if `Hardware` is missing. |
| Same value written | No report; GDB compares old and new. | Add a breakpoint on suspect code if a no-op overwrite matters. |
| `watch local` leaves its function | GDB deletes it when the frame exits. | Use `-location`, but beware the address may be reused by other data. |
| Library function does the write | Frame `#0` is inside libc with no source. | `up` (or `backtrace`) to reach your own call site. |
| Reported line | Always the line *after* the store. | Look one line up and read `$pc` with `x/i`. |
| Core dump not produced | `ulimit -c` is `0`, or `/proc/sys/kernel/core_pattern` starts with `|` (a crash handler such as apport or systemd-coredump takes it). | Raise `ulimit`; read the pattern; use the handler's own tool (for example `coredumpctl gdb`). |
| Core dump shows victim, not culprit | The crash site is where bad data was *used*, not where it was *corrupted*. | Use the core to learn *what* is wrong, then rerun live with a watchpoint on that field. |
| Optimized builds (`-O2`) | Variables vanish into registers; lines jump. | Audit with `-g -O0`. |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] A. Unassisted problem  
> Compile `stats.c` with `gcc -g -O0 -Wall -Wextra -o stats stats.c` and run it. It prints `total=7`, but there are exactly 6 events, so `total` should be 6. Using only a watchpoint (no reading ahead in the code for the answer), write the exact GDB commands you use, state which stop is the wrong increment and how you recognised it, and name the root cause.
>
> 
>
```c
 3  struct stats {
 4      int hits[3];
 5      int total;
 6  };
 7
 8  static void record(struct stats *s, int bucket)
 9  {
10      s->hits[bucket]++;
11      s->total++;
12  }
13
14  int main(void)
15  {
16      struct stats s = {{0, 0, 0}, 0};
17      int events[] = {0, 1, 2, 3, 1, 0};
18      for (int i = 0; i < 6; i++) {
19          record(&s, events[i]);
20      }
21      printf("total=%d\n", s.total);
22      return 0;
23  }
```
>
> > [!check]- Answer & Why  
> > Commands: `gdb -q ./stats`, `break 18`, `run`, `watch -location s.total`, then `continue` repeatedly. You get **7** stops. Six report at line 12 (after the intended `s->total++`). One reports at **line 11**, with `Old value = 3`, `New value = 4`; at that stop `print bucket` gives `3`.  
> > *Recognising it:* a stop reported at line 11 means the store came from line 10, before the intended increment ran. `print bucket` shows `3`, and `hits` has only indices 0 to 2.  
> > *Root cause:* `record` never checks `bucket < 3`. `hits[3]` is one past the end, and in the struct that memory is `total`, so `hits[3]++` silently increments `total`. Fix: validate `bucket` against `sizeof s->hits / sizeof s->hits[0]` before indexing and return an error code otherwise.

> [!question] B. Transfer: a case the worked examples did not cover  
> A teammate debugging a `char buf[64]` overrun types `watch buf`. GDB prints `Watchpoint 2: buf` (no `Hardware`), and the program now takes minutes instead of milliseconds. (1) Explain exactly why. (2) Give a better plan.
>
> > [!check]- Answer & Why  
> > (1) 64 bytes exceeds what the debug registers can guard (4 registers × 8 bytes = 32 bytes at most, aligned). GDB falls back to a software watchpoint, single-stepping every instruction and comparing memory each time.  
> > (2) Guard the *victim*, the value that got corrupted (`watch -location` on that field, 4 or 8 bytes), or guard only the first bytes past the end of `buf`, for example `watch -location *(long *)(buf + 64)`. If the symptom is a crash instead, enable core dumps and inspect the dead program first to learn which value is wrong, then rerun live with a narrow watchpoint on it.

---

### Retention Anchors

**Decision triggers**

- A value is wrong and no nearby line explains it → `watch -location <that value>`, then `continue`.
- A pointer or struct "looks fine" in `print` but behaviour is odd → `x/NFU` on the same address and compare bytes with the type.
- The program already died → `ulimit -c unlimited`, rerun, `gdb ./prog core`, `backtrace`, `print`, `frame N`.
- A watchpoint reports a stop in `libc` → `up` to your own frame.

**Invariants**

- `print` decodes bytes by declared type; `x` shows bytes you choose how to decode.
- A hardware watchpoint stops *after* the store; the reported line is the *next* one, and `rip` is the next instruction.
- Hardware watchpoints: at most 4 regions, ≤ 8 aligned bytes each. No word `Hardware` means slow.
- A core dump is a frozen snapshot: inspect freely, never execute.

**Common error traps**

- Blaming the line GDB shows instead of the line before it.
- Watching a whole buffer (software watchpoint) instead of the victim field.
- Forgetting `ulimit -c unlimited` or ignoring a `core_pattern` that begins with `|`.
- Opening a core with a *rebuilt* binary: the binary must be the exact build that crashed, and compiled with `-g` to see source lines and variable names. Without `-g` you still get `x/i $pc`, `info registers`, and raw `x` dumps.
- Treating the crash site as the culprit when the corruption happened earlier.

**Spiral links:** ch00.it02 (memory as a byte-addressed array: `x` reads exactly that array) · ch01.it01 (`rax`, `rdx`, `rip`, and `mov [rdx], al` are the store you caught) · ch03.it01 (a pointer is a typed address: `print` applies the type, `x` ignores it).

**Next:** ch05.it03, Valgrind Memcheck, where a tool reports bad accesses automatically instead of you catching them by hand.
