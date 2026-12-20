## Scope, Storage Duration, and Pass-by-Value

### Advance Organizer

**Where this fits.** Chapter 1 gave you the machine view: a C function call pushes a frame, arguments travel in registers (`edi`, `esi`, ...), and `ret` pops the frame. This unit attaches C's language rules to that machinery. Two questions drive it:

1. **Where can a name be used, and how long does the thing it names exist?** These are different questions with different answers.
2. **When `main` calls `swap(x, y)`, what exactly does `swap` receive?**

**Terms used below** (each pre-trained once):

| Term | Meaning |
| --- | --- |
| **Object** | A region of memory that holds a value of some type. `int x = 3;` creates an object of 4 bytes. |
| **Scope** | The region of *source text* where a name is visible. Decided by the compiler, before the program runs. |
| **Storage duration** | The span of *run time* during which an object exists. Decided by where and how it is declared. |
| **Declaration** | Tells the compiler a name and its type exist. |
| **Definition** | A declaration that also creates the object or the function body. |

**Concepts introduced:** (1) block scope versus storage duration (automatic and static), (2) pass-by-value argument copying, (3) prototypes, headers, and translation units.

---

> [!question] Entry Prediction  
> Commit to an answer before reading further. What does this program print?
>
> 
>
```c
#include <stdio.h>

void swap(int a, int b) {
    int t = a;
    a = b;
    b = t;
}

int main(void) {
    int x = 3, y = 7;
    swap(x, y);
    printf("%d %d\n", x, y);
    return 0;
}
```
>
> Options: `7 3`, `3 7`, or something else.
>
> > [!check]- Answer & Why  
> > It prints `3 7`. `swap` does swap its own `a` and `b`, but those are separate objects created for the call and holding *copies* of `x` and `y`. Nothing in `main`'s frame is modified. The trace below shows it step by step.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: trace `swap` through the stack

Compile with `gcc -O0 -S -masm=intel swap.c`. `-O0` turns optimization off so the assembly stays a literal translation of the C. The listing below is the typical shape, and exact offsets vary by gcc version.

```asm
main:                                   ; caller
    push rbp
    mov  rbp, rsp
    sub  rsp, 16
    mov  DWORD PTR [rbp-4], 3           ; x = 3
    mov  DWORD PTR [rbp-8], 7           ; y = 7
    mov  esi, DWORD PTR [rbp-8]         ; 2nd argument register <- copy of y
    mov  edi, DWORD PTR [rbp-4]         ; 1st argument register <- copy of x
    call swap

swap:                                   ; callee
    push rbp
    mov  rbp, rsp
    mov  DWORD PTR [rbp-20], edi        ; a  <- copy of edi
    mov  DWORD PTR [rbp-24], esi        ; b  <- copy of esi
    mov  eax, DWORD PTR [rbp-20]
    mov  DWORD PTR [rbp-4],  eax        ; t = a
    mov  eax, DWORD PTR [rbp-24]
    mov  DWORD PTR [rbp-20], eax        ; a = b
    mov  eax, DWORD PTR [rbp-4]
    mov  DWORD PTR [rbp-24], eax        ; b = t
    pop  rbp
    ret
```

**Causal steps** (spiral link to ch01.it03 and ch01.it04):

1. `main` stores `3` and `7` into its own frame slots for `x` and `y`.
2. To call, `main` **reads** those slots and writes the values into `edi` and `esi`. These registers now hold copies. The slots for `x` and `y` are untouched.
3. `call` pushes the return address and enters `swap`. `swap` builds its own frame.
4. `swap`'s prologue stores `edi` and `esi` into new slots named `a` and `b`. These are new objects, distinct from `x` and `y`.
5. The three-move swap rearranges the contents of `a`, `b`, and `t` only.
6. `ret` pops the return address. `swap`'s frame is reclaimed, so `a`, `b`, and `t` no longer exist. `main` resumes and its `x` and `y` still hold `3` and `7`.

#### Representational: memory at the moment just before `ret`

```
 higher addresses
 +---------------------------+
| main frame                |
|   y  = 7                  |  <- never written by swap
|   x  = 3                  |  <- never written by swap
 +---------------------------+
| return address (to main)  |
 +---------------------------+
| swap frame                |
|   b  = 3   (was 7)        |  <- parameter object: a copy
|   a  = 7   (was 3)        |  <- parameter object: a copy
|   t  = 3                  |
 +---------------------------+
 lower addresses (rsp)
```

#### Abstract: the invariant

> **Pass-by-value.** A function call evaluates each argument to a value, then initializes a fresh parameter object in the callee with that value. The callee reads and writes only its parameter objects. The caller's variables are never accessible through the parameter name.

C has no pass-by-reference. Every call copies.

---

### First-Principles Mechanism & Misconceptions

#### Scope versus storage duration

|  | **Scope** | **Storage duration** |
| --- | --- | --- |
| Question answered | Where in the source can this *name* be used? | When during execution does this *object* exist? |
| Decided at | Compile time | Run time |
| Tied to | Position of the declaration (`{ }` block, or file) | Placement and the keyword `static` |

**Two storage durations in this unit:**

- **Automatic.** The object is created when execution enters its block and ceases to exist when the block ends. In practice this means it lives in the stack frame, so `ret` reclaims it. Locals and parameters are automatic by default.
- **Static.** The object exists for the whole program run. The loader reserves a fixed region of the program's memory for it before `main` starts, separate from the stack. File-scope variables, and locals declared with `static`, have static duration.

**Block scope** begins at the declaration and ends at the closing `}`. An inner declaration may **shadow** (hide) an outer name of the same spelling:

```c
int x = 10;                 // file scope, static duration
void f(int x) {             // parameter x shadows file-scope x inside f
    x = 99;                 // modifies the parameter only
}
```

#### Worked example: a static counter

```c
int next_id(void) {
    static int n = 0;   // block scope, static duration
    n = n + 1;
    return n;
}
```

`gcc -O0 -S -masm=intel` shows `n` is not in the frame. It is a labelled location (named `n.0` or similar, depending on gcc version) in a zero-initialized data region, accessed as `DWORD PTR n.0[rip]`. Read `[rip]` here as "a fixed location, addressed relative to the running code".

| Call | `n` before | `n` after | Returns |
| --- | --- | --- | --- |
| 1st | 0 | 1 | 1 |
| 2nd | 1 | 2 | 2 |
| 3rd | 2 | 3 | 3 |

The `= 0` is **not** an assignment executed per call. It is the object's starting value, set once before `main`. A static initializer must be a compile-time constant. An *automatic* initializer, in contrast, runs every time the block is entered.

**Rule of thumb:** initialize every automatic variable at its declaration. The reason is a hazard covered in the next unit.

> [!question] Misconception 1: "C passes arguments by reference"  
> **Predict.** After `bump(v)` below, what is `v`?
>
> 
>
```c
int bump(int n) { n = n + 1; return n; }
int main(void) { int v = 5; int r = bump(v); printf("%d %d\n", v, r); }
```
>
> > [!check]- Answer & Why (Refute → Repair)  
> > It prints `5 6`. **Refute:** if C passed by reference, `n` would *be* `v` and `v` would become 6. The trace shows `n` is its own slot, initialized from `edi`, which was loaded from `v`. **Repair:** replace "the function gets my variable" with "the function gets a copy of my variable's *value*." The only channel back to the caller is the return value, which carries one value. Returning *two* results needs a mechanism built in ch03, which is why `swap` cannot be fixed in this unit.

> [!question] Misconception 2: "A variable's scope and its lifetime are the same thing"  
> **Predict.** In `next_id`, after the first call returns, is the name `n` usable in `main`? Does the object still exist?
>
> > [!check]- Answer & Why (Refute → Repair)  
> > The name `n` is **not** usable in `main` (out of scope: the compiler rejects it). The object **still exists** (static duration), which is why the second call returns 2. **Refute:** if scope and lifetime were the same, `n` would reset every call. **Repair:** scope is a property of a *name* in source text, and duration is a property of an *object* at run time. The reverse mismatch, a name or reference outliving its object, is a ch03 topic.

**Boundary conditions.**

- Scope rules apply to *names*. Duration rules apply to *objects*.
- Pass-by-value holds for every parameter type. Preview of ch03: when a parameter's value is a *memory address*, the address itself is copied, and that is still pass-by-value. This unit does not develop it.
- `static` means different things by placement: on a local it sets *duration*, and on a file-scope name it restricts *linkage* (next section).

---

### Prototypes, Headers, and Translation Units

A **translation unit** is one `.c` file *after* the preprocessor has pasted every `#include` into it. The compiler processes exactly one translation unit at a time and knows nothing of the others. The **linker** (final build stage, from ch01.it04) later matches names across the resulting `.o` files.

So if `main.c` calls `next_id`, the compiler needs a **prototype**, a declaration giving the function's name, return type, and parameter types: `int next_id(void);`. Without one, C99 and later treat the call as an error. gcc before version 14 only warns by default, and gcc 14 and later rejects it.

A **header** (`.h` file) is a text file of prototypes that every interested `.c` file includes. `#include` is literal text insertion. The `#ifndef`/`#define`/`#endif` wrapper (an **include guard**) stops a header's contents from being pasted twice into one translation unit.

```mermaid
flowchart LR
  H["counter.h: prototypes and extern declarations"]
  M["main.c"] -->|"include pastes text"| TU1["Translation unit 1"]
  C["counter.c"] -->|"include pastes text"| TU2["Translation unit 2"]
  H --> TU1
  H --> TU2
  TU1 -->|"compile + assemble"| O1["main.o: calls next_id, name unresolved"]
  TU2 -->|"compile + assemble"| O2["counter.o: defines next_id, g_calls"]
  O1 --> L["Linker: matches names across .o files"]
  O2 --> L
  L --> E["a.out"]
```

**Linkage** controls whether a file-scope name is visible to other translation units:

| Declaration at file scope | Duration | Visible in other `.c` files? |
| --- | --- | --- |
| `int g_calls = 0;` (definition) | static | Yes (external linkage) |
| `extern int g_calls;` (declaration only) | static | Refers to the definition elsewhere |
| `static int step = 1;` | static | No (internal linkage: private to this file) |

An `extern` declaration lives in the header, and exactly **one** `.c` file holds the definition.

#### Multi-file worked example

```c
/* counter.h */
#ifndef COUNTER_H
#define COUNTER_H
int next_id(void);           /* prototype */
extern int g_calls;          /* declaration of a shared object */
#endif
```

```c
/* counter.c */
#include "counter.h"         /* compiler checks definitions match prototypes */
int g_calls = 0;             /* static duration, external linkage */
static int step = 1;         /* static duration, internal linkage */

int next_id(void) {
    static int n = 0;        /* static duration, block scope */
    g_calls = g_calls + 1;
    n = n + step;
    return n;
}
```

```c
/* main.c */
#include <stdio.h>
#include "counter.h"

int main(void) {
    int a = next_id();       /* automatic, block scope */
    int b = next_id();
    printf("%d %d calls=%d\n", a, b, g_calls);   /* 1 2 calls=2 */
    return 0;
}
```

Build: `gcc -c main.c`, `gcc -c counter.c`, `gcc main.o counter.o -o prog`. Putting these in a minimal Makefile is your edit-compile-run loop from ch01.

---

### Contrasting Cases

| Case | Code | Result | Mechanism |
| --- | --- | --- | --- |
| **A. Automatic counter** | `int c(void){ int n = 0; n = n + 1; return n; }` | Always `1` | `n` is a new frame slot, re-initialized on each entry. |
| **B. Static local** | `int c(void){ static int n = 0; n = n + 1; return n; }` | `1, 2, 3, ...` | `n` is one fixed object, initialized once before `main`. |
| **C. File-scope global** | `int n = 0; int c(void){ n = n + 1; return n; }` | `1, 2, 3, ...` | Same duration as B, but the name is visible to *every* function in the file. |
| **Non-example: pass-by-value "persistence"** | `void c(int n){ n = n + 1; }` | Caller unchanged | `n` is a copy that dies at `ret`. Parameters are automatic, so there is no persistence. |

**Discrimination key:** B and C have identical *duration* and differ only in *scope*. A and B have identical *scope* and differ only in *duration*. That pairing is the whole distinction in the second misconception.

> [!question] Faded Example 1  
> Predict the output:
>
> 
>
```c
int x = 10;
void f(int x) { x = x + 1; }
int main(void) { f(x); f(x); printf("%d\n", x); }
```
>
> > [!check]- Answer & Why  
> > `10`. Inside `f`, the parameter `x` shadows the file-scope `x`, and the parameter holds a copy. Both calls modify a frame slot that dies at `ret`. The file-scope `x` is never touched.

> [!question] Faded Example 2  
> Predict the three printed values. Then state which line would change the output if `static` were deleted.
>
> 
>
```c
int tick(void) { static int t = 100; t = t - 1; return t; }
int main(void) { printf("%d %d %d\n", tick(), tick(), tick()); }
```
>
> > [!check]- Answer & Why  
> > Printed values are `99 98 97` (the argument evaluation order of `printf` is not something to rely on, so use three separate statements in real code). Deleting `static` makes `t` automatic, re-initialized to 100 on every call, so each call returns `99`.

> [!question] Faded Example 3  
> `util.c` defines `static int hits = 0;` and `main.c` contains `extern int hits;` and uses it. What happens, and at which build stage?
>
> > [!check]- Answer & Why  
> > The program **fails at link time**. `main.c` compiles because the `extern` declaration promises the name exists elsewhere. But `static` gave `hits` internal linkage, so `util.o` exports no `hits` symbol for the linker to find. This is the translation-unit split in action: compile-time checks are per-file, and cross-file resolution happens only at link.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking up: in the `swap(x, y)` call, name the three places a copy of `x`'s value exists before `ret`, and say what `ret` does to the last of them.
>
> > [!check]- Answer & Why  
> > (1) `x`'s own slot in `main`'s frame (the original), (2) register `edi`, loaded by `main` just before `call`, (3) the parameter slot `a` in `swap`'s frame, filled by `swap`'s prologue from `edi`. `ret` reclaims `swap`'s frame, so the parameter object `a` ceases to exist. Only the original in `main` survives. This is automatic storage duration.

> [!question] 2. Discrimination  
> For each, state *scope* and *storage duration*: (a) a function parameter, (b) `static int n` inside a function, (c) `int g;` at file scope in `counter.c`, (d) `static int step;` at file scope in `counter.c`.
>
> > [!check]- Answer & Why  
> > (a) block (function body), automatic. (b) block, static. (c) file, static, external linkage (other files may reach it with `extern`). (d) file, static, internal linkage (private to `counter.c`). Duration depends only on automatic versus static placement, scope on source position, and linkage on `static` at file level.

> [!question] 3. Novel transfer (unassisted production)  
> From a blank directory, write a three-file program: `stats.h`, `stats.c`, `main.c`, with a Makefile. Requirements:
>
> - `stats.c` defines an external-linkage counter `g_total`, an internal-linkage `static int limit = 3;`, and a function `int record(int v)` that adds `v` to `g_total` and keeps a **function-local static** call count, returning the call count.
> - A second function `int doubled(int v)` that returns `v * 2` and must not alter any caller variable.
> - `main.c` calls `record` three times and `doubled` once on a variable, then prints the variable (unchanged), the count returned by the third call, and `g_total`.
> - Prove each of the four properties with a printed line or a compile or link failure you induce on purpose.
>
> > [!check]- Answer & Why (reference solution)
> >
> > 
> >
> > ```c
> > /* stats.h */
> > #ifndef STATS_H
> > #define STATS_H
> > int record(int v);
> > int doubled(int v);
> > extern int g_total;
> > #endif
> > ```
> >
> > 
> >
> > ```c
> > /* stats.c */
> > #include "stats.h"
> > int g_total = 0;
> > static int limit = 3;
> > int record(int v) {
> >     static int calls = 0;
> >     g_total = g_total + v;
> >     calls = calls + 1;
> >     return calls;
> > }
> > int doubled(int v) { return v * 2; }
> > ```
> >
> > 
> >
> > ```c
> > /* main.c */
> > #include <stdio.h>
> > #include "stats.h"
> > int main(void) {
> >     int v = 5, c = 0;
> >     c = record(1);
> >     c = record(2);
> >     c = record(3);
> >     int d = doubled(v);
> >     printf("v=%d d=%d calls=%d total=%d\n", v, d, c, g_total);
> >     return 0;
> > }
> > ```
> >
> > Output: `v=5 d=10 calls=3 total=6`. **Why each property holds:** `v` stays 5 because `doubled` receives a copy. `calls` reaches 3 because the local static persists. `g_total` is shared across translation units via `extern` plus one definition. Adding `printf("%d", limit);` to `main.c` fails at *compile* time (the name is undeclared there). Adding `extern int limit;` instead fails at *link* time, since `limit` is internal linkage. Makefile skeleton: `prog: main.o stats.o` then `gcc main.o stats.o -o prog`, with `main.o stats.o: stats.h`.

> [!question] 4. Spiral link (ch01.it03 and ch01.it04)  
> Using the System V convention, say which register carries the second `int` argument of a call and what `ret` does to the callee's frame. Then explain why that second answer makes parameter changes invisible to the caller.
>
> > [!check]- Answer & Why  
> > The second argument travels in `esi` (the 32-bit half of `rsi`). `ret` pops the return address and the callee's frame is reclaimed, so every automatic object in it, parameters included, ceases to exist. A parameter was a copy living in that frame, so its modification dies with it, and no path leads back to the caller's slots.

---

### Retention Anchors

**Primitives**

- **Object**: typed region of memory. **Scope**: where a *name* is visible (compile time). **Storage duration**: when an *object* exists (run time).
- **Automatic**: created on block entry, reclaimed at exit, lives in the frame. **Static**: exists for the whole program, in a fixed region outside the stack, initialized once by a constant.
- **Translation unit**: one `.c` after `#include` expansion. **Prototype**: declaration letting a call compile. **Linkage**: external is visible across units, internal (file-scope `static`) is private.

**Causal edges**

- Call → each argument is **copied** into a new parameter object (register, then callee frame slot) → callee mutates only the copy → `ret` reclaims it → caller unchanged.
- `static` on a local → object leaves the frame → survives `ret` → value persists, while the *name* stays block-scoped.
- Compiler sees one translation unit → needs a prototype to compile a call → the linker joins names across `.o` files → a missing or internal-linkage definition fails at *link*.

**Refuted misconceptions**

- ~~C passes by reference.~~ Every argument is copied. The return value is the only channel back, and ch03 adds more.
- ~~Scope equals lifetime.~~ Scope is a property of names in text, and duration is a property of objects at run time. A static local's name is out of scope between calls while its object lives on.

**Boundary:** pass-by-value also covers parameters whose value is a memory address (ch03 preview). The *address* is copied, which is why `swap` can be repaired there.
