## Pointers as Typed Addresses

### Advance Organizer

**Where this fits.** Chapter 1 showed that memory is numbered bytes and that `lea` computes an address without touching memory. Chapter 2 showed that every variable has a storage slot and that function arguments are copies. This unit joins those ideas. A **pointer** is a variable whose stored value is the *address* of another variable.

**What problem it solves.** So far, a C name (`x`) always means "the value in this variable's slot." Sooner or later you need to say "the slot over *there*, wherever it is." Pointers let you do that, and they are also the source of most memory-safety bugs in C. In this unit you will use only the safe core: pointing at a named local variable and reading or writing through it.

**Three new ideas** (everything else is deferred):

1. A pointer is a *typed address*: an address plus a compile-time label saying what kind of object lives there.
2. `&` gets an address and `*` follows one.
3. A pointer variable is itself an object that occupies memory.

> [!question] Entry Prediction  
> Assume `int` is 4 bytes and addresses are 8 bytes (x86-64 Linux).
>
> 
>
```c
int x = 7;
int *p = &x;
*p = 9;
```
>
> (a) When `*p = 9;` runs, how many bytes of memory change, and which variable do they belong to? (b) How many bytes does `p` itself occupy? (c) Does the line `*p = 9;` change the bytes of `p`?
>
> Commit to answers before reading on.
>
> > [!check]- Answer & Why  
> > (a) 4 bytes, all inside `x`. The type `int` says the target is 4 bytes wide, so a store through an `int *` writes 4 bytes. (b) 8 bytes, because `p` holds an address and addresses on x86-64 are 8 bytes. (c) No. `*p = 9;` writes to the place `p` points at. `p`'s own bytes keep holding the address of `x`.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete scenario

Picture a wall of numbered lockers. Locker 14 contains the number 7. A sticky note reading "Locker 14" is **not** the number 7. It tells you where to find it. The note also has to be stored somewhere, so it sits in a locker of its own. If the note adds "holds a 4-locker-wide integer," that extra label is the *type*.

- locker numbers are addresses
- the sticky note is the pointer's value
- the label on the note is the pointer's type

#### Stage 2: Representational (memory table and diagram)

Here is the program we will trace. You can compile and run it:

```c
#include <stdio.h>

int main(void) {
    int x = 7;
    int *p = &x;
    *p = 9;

    printf("x        = %d\n", x);
    printf("*p       = %d\n", *p);
    printf("&x       = %p\n", (void *)&x);
    printf("p        = %p\n", (void *)p);
    printf("&p       = %p\n", (void *)&p);
    printf("sizeof x = %zu, sizeof p = %zu\n", sizeof x, sizeof p);
    return 0;
}
```

Two notes on the spellings. `%p` prints an address and expects a `void *`, so we write `(void *)` in front of each address. For now treat that as the required spelling for `printf`. `%zu` prints the `size_t` value that `sizeof` produces.

The table uses a toy stack with `rbp = 0x7ffe5c20`. Real addresses are longer and differ on every machine and often between runs. Bytes are shown in little-endian order.

| Name | Address | Size | Before line 1 | After `int x = 7;` | After `int *p = &x;` | After `*p = 9;` |
| --- | --- | --- | --- | --- | --- | --- |
| `x` | `0x7ffe5c14` (`rbp-12`) | 4 | `?? ?? ?? ??` | `07 00 00 00` | `07 00 00 00` | `09 00 00 00` |
| `p` | `0x7ffe5c18` (`rbp-8`) | 8 | `?? ?? ?? ?? ?? ?? ?? ??` | `?? ?? ?? ?? ?? ?? ?? ??` | `14 5c fe 7f 00 00 00 00` | `14 5c fe 7f 00 00 00 00` |

The bytes `14 5c fe 7f 00 00 00 00` read as the number `0x000000007ffe5c14`, which is the address of `x`.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 210" role="img" aria-labelledby="ptrdiag-title" style="max-width:100%;height:auto">  
<title id="ptrdiag-title">Memory after *p = 9: p stores the address of x (svg_diagram)</title>  
<g font-family="monospace" font-size="13" fill="currentColor">  
<text x="40" y="40">x : int (4 bytes)</text>  
<rect x="40" y="55" width="110" height="50" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="95" y="85" text-anchor="middle">9</text>  
<text x="40" y="125">0x7ffe5c14</text>  
<text x="300" y="40">p : int * (8 bytes)</text>  
<rect x="300" y="55" width="220" height="50" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="410" y="85" text-anchor="middle">0x7ffe5c14</text>  
<text x="300" y="125">0x7ffe5c18</text>  
<line x1="298" y1="80" x2="154" y2="80" stroke="currentColor" stroke-width="2" marker-end="url(#ptrarrow)" />  
<text x="226" y="72" text-anchor="middle">points to</text>  
<text x="40" y="170">Addresses grow to the right. The arrow is not a memory cell:</text>  
<text x="40" y="190">it means "p's stored number equals x's address".</text>  
</g>  
</svg>

---

### Worked Example: from C line to instruction to memory

This is typical `gcc -O0 -masm=intel` output. Your offsets and register choices may differ by compiler version. To see yours, save the program as `ptr.c` and run `gcc -O0 -S -masm=intel ptr.c -o ptr.s`.

| Step | C line | Instructions | What happens | Why this instruction |
| --- | --- | --- | --- | --- |
| 1 | `int x = 7;` | `mov DWORD PTR [rbp-12], 7` | Stores 4 bytes into `x`'s slot. | The type `int` is 4 bytes, so the compiler picks `DWORD` (4-byte) width. |
| 2a | `int *p = &x;` | `lea rax, [rbp-12]` | `rax` becomes `0x7ffe5c14`. No memory is read or written. | `&x` wants the *address* of the slot, not its contents. This is the Chapter 1 `lea` job. |
| 2b | (same line) | `mov QWORD PTR [rbp-8], rax` | Stores 8 bytes into `p`'s slot. | `p` is an address, so it gets `QWORD` (8-byte) width. |
| 3a | `*p = 9;` | `mov rax, QWORD PTR [rbp-8]` | Loads `p`'s own slot into `rax`, so `rax` is again `0x7ffe5c14`. | To follow the address, you first need the address. It lives in `p`'s memory. |
| 3b | (same line) | `mov DWORD PTR [rax], 9` | Writes 4 bytes at the address held in `rax`. | The pointee type is `int`, so the store is 4 bytes wide. |

**Causal story.** `&x` costs one address computation. `*p` costs two memory steps: read `p` to get an address, then go to that address. Step 3b has the same shape as step 1, `mov DWORD PTR [somewhere], constant`. The only difference is that "somewhere" came out of a register instead of being written as `rbp-12`.

**Check by running.** After `*p = 9;` the program prints `x = 9`, even though no line wrote `x = 9`. It also prints `&x` and `p` as the same address, `&p` as a *different* address, and `sizeof p` as 8.

**Boundary on the trace.** At `-O2` the compiler may keep `x` in a register or fold the whole thing into the constant 9, because the only observable effect is the printed output. The memory-table model describes the program's meaning, and `-O0` shows it literally.

---

### Faded Example

Same ideas, one variable more, and still no pointer-to-pointer. Take `rbp = 0x7ffe5c20` and these slots: `a` at `rbp-16`, `b` at `rbp-12`, `p` at `rbp-8`.

```c
int a = 3;
int b = 5;
int *p = &a;
*p = *p + 10;
p = &b;
*p = 1;
```

> [!question] Faded Step 1  
> Draw the memory table (addresses, sizes, bytes or values) after each of the six lines. Then answer: (i) What are the final values of `a`, `b`, and `p`? (ii) Which single line changes the bytes of `p` after the initial set-up? (iii) How many times does `*p = *p + 10;` follow the address stored in `p`?
>
> > [!check]- Answer & Why  
> > Slots: `a` at `0x7ffe5c10`, `b` at `0x7ffe5c14`, `p` at `0x7ffe5c18`.
> >
> > | After line | `a` | `b` | `p` |
> > | --- | --- | --- | --- |
> > | `int a = 3;` | 3 | ?? | ?? |
> > | `int b = 5;` | 3 | 5 | ?? |
> > | `int *p = &a;` | 3 | 5 | `0x7ffe5c10` |
> > | `*p = *p + 10;` | 13 | 5 | `0x7ffe5c10` |
> > | `p = &b;` | 13 | 5 | `0x7ffe5c14` |
> > | `*p = 1;` | 13 | 1 | `0x7ffe5c14` |
> >
> > (i) `a = 13`, `b = 1`, `p = 0x7ffe5c14` (the address of `b`). (ii) Only `p = &b;`. It is a store *into p's slot*, with no `*` on the left. Line 4 and line 6 change the pointee, never `p`. (iii) Twice: once to read the old value on the right side, once to write the new value on the left side. Each is a separate load from the address in `p`.

> [!question] Faded Step 2  
> Write the two instructions (Intel syntax) that implement `p = &b;` using the slots above.
>
> > [!check]- Answer & Why  
> > `lea rax, [rbp-12]` followed by `mov QWORD PTR [rbp-8], rax`. It is the same pair as step 2a/2b of the worked example, with `b`'s slot (`rbp-12`) in place of `a`'s. Assigning to a pointer variable is an ordinary 8-byte store of an address into `p`'s slot.

---

### First-Principles Mechanism & Misconceptions

#### Why a pointer is "typed" when the hardware has no types

The register `rax` in step 3b holds a bare 64-bit number. Nothing in the hardware says "this is an address of an `int`." The *type* lives only in the compiler. It uses the type of `p` to choose the access width (`DWORD` for `int *`, `BYTE` for `char *`, and so on) when it translates `*p`. The pointer's value says **where**. The pointer's type says **how to read or write once you get there**.

#### The type is a lens, not a location

```c
#include <stdio.h>

int main(void) {
    int x = 0x01020304;
    int *ip = &x;
    unsigned char *b = (unsigned char *)&x;

    printf("ip = %p, b = %p\n", (void *)ip, (void *)b);
    printf("*ip = %d, *b = %u\n", *ip, (unsigned)*b);
    return 0;
}
```

The cast `(unsigned char *)` tells the compiler "treat this same address as the start of a 1-byte object." Reading raw bytes this way is always permitted for any object. Use it only for this kind of inspection for now.

> [!question] Predict  
> On an x86-64 machine, do `ip` and `b` print the same address or different ones? What do `*ip` and `*b` print? (`0x01020304` is 16909060 in decimal.)
>
> > [!check]- Answer & Why  
> > The addresses are identical, because both hold `&x`. `*ip` prints `16909060`: a 4-byte read of all of `x`. `*b` prints `4`: a 1-byte read of only the first byte at that address. Little-endian order stores the least significant byte (`04`) first. Same location, different width. This is the boundary rule: **a pointer's type controls how the pointee is read, not where it points.**

#### Misconception 1: "A pointer contains the value it points to"

> [!question] Predict  
> After `int x = 9; int *p = &x;`, then `x = 100;`, which of these change: the 8 bytes of `p`, the value of `*p`?
>
> > [!check]- Answer & Why  
> > `p`'s bytes do not change. `*p` now reads `100`. If `p` *contained* the value 9, assigning to `x` would have no way to show up through `p`, and `p` would print as a small number like 9 rather than an address. Instead, `p` stores a location, and `*p` looks at that location *each time it is evaluated*.

**Repair.** Read `p` as "the address of something," and read `*p` as "the thing at that address, right now." The two names, `p` and `*p`, are different objects with different sizes.

#### Misconception 2: "`int *p, q;` declares two pointers"

> [!question] Predict  
> What are `sizeof p` and `sizeof q` after `int *p, q;`? Would `q = &x;` be fine?
>
> > [!check]- Answer & Why  
> > `sizeof p` is 8 and `sizeof q` is 4: `q` is a plain `int`. The `*` belongs to the *name* being declared, not to the word `int`. The declaration reads "`*p` is an `int`, and `q` is an `int`." So `q = &x;` tries to store an address into an `int`, and gcc reports a diagnostic (a warning or an error, depending on version).

**Repair.** Declare one name per line (`int *p;` then `int q;`), or write `int *p, *q;` when you really want two pointers. Compiling with `-Wall -Wextra` catches many such slips.

#### Boundary conditions

- The model applies when the pointer was set from `&` of a live named variable in the same function.
- It breaks if you read through a pointer that was never set. An uninitialized pointer holds leftover bytes, exactly like any uninitialized variable from Chapter 2. Dereferencing it is undefined behavior.
- The 8-byte pointer size is an x86-64 fact. On 32-bit machines pointers are 4 bytes.

---

### Contrasting Cases

| Code | Value stored in the pointer | Pointee width | Store `*ptr = …` compiles to |
| --- | --- | --- | --- |
| `int x; int *p = &x;` | address of `x` | 4 | `mov DWORD PTR [reg], …` |
| `char c; char *cp = &c;` | address of `c` | 1 | `mov BYTE PTR [reg], …` |
| `double d; double *dp = &d;` | address of `d` | 8 | an 8-byte floating-point store through `[reg]` |
| **Non-example:** `int x = 7; int *p = x;` | the number 7, used as an address | n/a | not what you meant: the compiler warns, and `*p` would try to access address 7 |
| **Non-example:** `int *p; *p = 9;` | leftover bytes | n/a | undefined behavior: expect a warning from `-Wall -Wextra`, or a crash |

**What varies and what does not.** In every pointer row, `sizeof` of the pointer is 8, and only the pointee width changes. That is why the "typed" part matters. Rows 4 and 5 break the rule "a pointer variable holds the address of a live object of the matching type," and that is the invariant everything above depends on.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back: for `int n = 4; int *q = &n; *q = *q * 2;`, write the memory table (invent addresses; `n` is 4 bytes, `q` is 8) and name which instruction kind computes `&n`, which kinds read `q`'s slot, and which writes `n`'s slot.
>
> > [!check]- Answer & Why  
> > After line 1: `n = 4`. After line 2: `q` holds `n`'s address. After line 3: `n = 8` and `q` is unchanged. `lea` computes `&n` without touching memory. A `mov` with a `QWORD PTR [q's slot]` operand loads the pointer. A `mov` with a `DWORD PTR [reg]` operand does the final write into `n`. The store happens through the address that was loaded from `q`, which is the two-step cost of `*`.

> [!question] 2. Discrimination  
> Given `int x = 5; int *p = &x;`:  
> (a) Which of `p`, `*p`, `&x`, `&p`, `x` hold the same *value* as each other?  
> (b) In `int *a, b, *c;`, which names are pointers?  
> (c) What is wrong with `int *r; *r = 3;`?
>
> > [!check]- Answer & Why  
> > (a) `p` and `&x` are the same address; `*p` and `x` are both 5; `&p` is a different address, the place where `p` itself is stored. (b) `a` and `c` are pointers, `b` is an `int`, because each `*` attaches to the name after it. (c) `r` was never set, so it holds leftover bytes and the store goes to a meaningless address, which is undefined behavior. The pointer must first receive a real address, such as `&x`.

> [!question] 3. Novel transfer (blank file)  
> Close this page. In a new empty file `ptr.c`, write a program that:
>
> - declares an `int counter` initialized to 41 and a pointer to it;
> - adds 1 to `counter` **only through the pointer**;
> - prints `counter`, the value seen through the pointer, the address of `counter`, the address held in the pointer, the address of the pointer variable, and `sizeof` of each variable;
> - compiles cleanly with `gcc -Wall -Wextra -g -o ptr ptr.c`.
>
> Then draw the memory diagram (two boxes, labeled sizes and addresses, one arrow). Finally, run it under `gcc -fsanitize=address,undefined -g ptr.c -o ptr_san` and confirm there are no reports.
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```c
> > #include <stdio.h>
> >
> > int main(void) {
> >     int counter = 41;
> >     int *p = &counter;
> >
> >     *p = *p + 1;
> >
> >     printf("counter    = %d\n", counter);
> >     printf("*p         = %d\n", *p);
> >     printf("&counter   = %p\n", (void *)&counter);
> >     printf("p          = %p\n", (void *)p);
> >     printf("&p         = %p\n", (void *)&p);
> >     printf("sizeof counter = %zu, sizeof p = %zu\n", sizeof counter, sizeof p);
> >     return 0;
> > }
> > ```
> >
> > Self-check: `counter` and `*p` both print 42. `&counter` and `p` match. `&p` differs. Sizes are 4 and 8. Exact addresses differ per machine and run, but these relationships hold. Your diagram should show a 4-byte box holding 42 and an 8-byte box whose contents equal the first box's address, with the arrow starting in the pointer's box. A common slip is drawing the arrow from the `counter` box to the `p` box, or writing 42 inside `p`'s box. The sanitizer run is clean because every dereference targets a live variable that was set from `&counter`.

> [!question] 4. Spiral link  
> (a) Chapter 1: which of `mov` and `lea` implements `&x`, and why can't the other one do it? (b) Chapter 2: after `int *q = p;` (with `p` set to `&x`), what exactly was copied, and what happens to `p` if you later give `q` a different address?
>
> > [!check]- Answer & Why  
> > (a) `lea` implements `&x` because it computes the address expression without accessing memory. A `mov` from `[rbp-12]` would read the contents of `x`, which is the value, not the address. (b) Pass-by-value means copy the value. The value of `p` is an 8-byte address, so `q` receives a copy of that address and not a copy of `x`. Writing through `*q` changes `x`, so it is visible through `p` too. Reassigning `q` to a different address changes only `q`'s own slot. `p` still points at `x`.

---

### Retention Anchors

**Primitives**

- A pointer is a variable whose value is an address, plus a compile-time type.
- `&x` is the address of `x`. `*p` is the object at the address stored in `p`.
- `p`, `*p`, and `&p` are three different things: an address, the pointee, and where `p` itself lives.
- On x86-64, a pointer variable is 8 bytes, whatever it points to.

**Causal edges**

- `&` becomes `lea` (an address computation); `*` becomes a load of the pointer followed by an access at that address.
- The pointee type picks the access width (`BYTE`, `DWORD`, `QWORD`), so one address read through a different type gives different bytes.
- Writing `*p = …` changes the pointee's bytes. Writing `p = …` changes only the pointer's bytes.
- Copying a pointer copies the address (pass-by-value), so both copies refer to the same object.

**Refuted misconceptions**

- "A pointer contains the value it points to." It contains the *location*. The value is fetched at each `*p`.
- "`int *p, q;` makes two pointers." Only `p` is a pointer, because `*` binds to the name, not to `int`.

**Boundary:** a pointer's type controls how the pointee is read, not where it points. The model assumes the pointer was set from `&` of a live variable. An unset pointer is undefined behavior.

**Next:** ch03.it02 (Pointer Arithmetic, Arrays, and Bounds) builds on these typed addresses.
