## Struct Layout, Padding, and Alignment

### Advance Organizer

**Where this fits.** In Chapter 3 you learned that memory is a long row of numbered bytes and that a pointer is an address into that row. Until now every variable was a single value (one `int`, one `char`) or an array of identical values. Real programs need to keep *different* kinds of data together: a name, an age, and a score for one student. C does this with a **struct**: a named bundle of variables, called **members**, stored side by side in one contiguous block of bytes.

**The problem this unit solves.** If you bundle a `char` (1 byte), an `int` (4 bytes), and another `char` (1 byte), how many bytes does the bundle occupy? Which byte holds which member? Getting this wrong causes wrong buffer sizes, wasted memory, and corrupted data. Three ideas answer it:

1. **Member offset:** how many bytes from the start of the struct a member begins.
2. **Padding:** unused filler bytes the compiler inserts so members land at addresses their hardware prefers.
3. **By value versus by pointer:** when you hand a struct to a function, you either copy all its bytes or pass one address.

> [!question] Entry Prediction  
> Commit to an answer before reading on. Given this declaration on a typical 64-bit Linux machine (where `char` is 1 byte and `int` is 4 bytes):
>
> 
>
```c
struct Loose { char a; int b; char c; };
```
>
> What do you predict `sizeof(struct Loose)` to be: **6**, **9**, **12**, or something else? Write your guess and a one-line reason.

> [!check]- Answer & Why  
> It is **12**. The members total 1 + 4 + 1 = 6 bytes, but the compiler inserts 3 filler bytes after `a` so `b` starts at an address divisible by 4, and 3 more after `c` so the struct's size is a multiple of 4. If you guessed 6, you assumed that size is the sum of member sizes. The rest of this unit replaces that assumption with the actual rule.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: run it and look

Open an **empty** file named `layout.c` and type this in yourself (do not paste; typing forces you to notice each piece).

```c
#include <stdio.h>
#include <stddef.h>   /* offsetof lives here */

struct Loose {
    char a;
    int  b;
    char c;
};

int main(void) {
    printf("sizeof  = %zu\n", sizeof(struct Loose));
    printf("align   = %zu\n", _Alignof(struct Loose));
    printf("a at    = %zu\n", offsetof(struct Loose, a));
    printf("b at    = %zu\n", offsetof(struct Loose, b));
    printf("c at    = %zu\n", offsetof(struct Loose, c));
    return 0;
}
```

Compile and run: `gcc -Wall -Wextra -o layout layout.c && ./layout`

New pieces, each explained:

- `struct Loose { ... };` declares a new type named `struct Loose`. You read a member with a dot, as in `x.b`.
- `offsetof(type, member)` (from `<stddef.h>`) gives the **offset**: bytes from the first byte of the struct to the first byte of that member.
- `sizeof` and `offsetof` produce a `size_t`, an unsigned integer type meant for sizes. You print it with `%zu`.
- `_Alignof(type)` reports the address-divisibility requirement the compiler uses for that type (more below).

On x86-64 Linux with gcc you should see:

```
sizeof  = 12
align   = 4
a at    = 0
b at    = 4
c at    = 8
```

#### Representational: the byte strip

Memory is a row of byte addresses. Here is `struct Loose`, one cell per byte, with offsets on top:

| offset | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| holds | `a` | pad | pad | pad | `b` | `b` | `b` | `b` | `c` | pad | pad | pad |

**Padding** means filler bytes with no member name; the program never reads them on purpose. This ties back to the byte-addressed-array picture from ch00: the struct is simply bytes 0 through 11 of a region, and every member name is a label for a starting byte.

#### Abstract: the placement rule

You need one hardware fact, reviewed from your word-size-and-alignment knowledge: a value of size $k$ is happiest when its starting address is a multiple of $k$. The hardware fetches memory in aligned chunks, and a value that straddles two chunks may take extra work (or, on some processors, crash). On x86-64 Linux the standard numbers are:

| Type | Size | Alignment |
| --- | --- | --- |
| `char` | 1 | 1 |
| `short` | 2 | 2 |
| `int` | 4 | 4 |
| `long`, `double`, any pointer | 8 | 8 |
| `char name[5]` (array) | 5 | 1 (the element's) |

The compiler lays out members **in the order you wrote them**, never reordering, using this procedure:

```mermaid
flowchart TD
    A["Start: cursor = 0, struct_align = 1"] --> B["Take next member: size s, alignment k"]
    B --> C{"Is cursor divisible by k?"}
    C -- "no" --> D["Insert padding bytes, advancing cursor, until divisible"]
    C -- "yes" --> E["offset of member = cursor"]
    D --> E
    E --> F["cursor = offset + s ; struct_align = max(struct_align, k)"]
    F --> G{"More members?"}
    G -- "yes" --> B
    G -- "no" --> H["sizeof = cursor rounded up to a multiple of struct_align"]
```

Rounding up is $\lceil \text{cursor} / \text{struct\_align} \rceil \times \text{struct\_align}$.

#### Worked example: `struct Loose`, step by step

| Step | Member (size, align) | cursor before | Action and causal reason | offset | cursor after | struct_align |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `a` (1, 1) | 0 | 0 is divisible by 1; no padding needed | 0 | 1 | 1 |
| 2 | `b` (4, 4) | 1 | 1 is not divisible by 4; skip 3 bytes to reach 4 | 4 | 8 | 4 |
| 3 | `c` (1, 1) | 8 | any address is divisible by 1 | 8 | 9 | 4 |
| 4 | end | 9 | round 9 up to a multiple of 4 | n/a | **12** | 4 |

The 3 bytes after `c` are **tail padding**. Section 3 explains why they exist.

**Now shrink it by reordering.** Same members, new order: `int b; char a; char c;`

| Step | Member | cursor before | Action | offset | cursor after |
| --- | --- | --- | --- | --- | --- |
| 1 | `b` (4, 4) | 0 | divisible by 4 | 0 | 4 |
| 2 | `a` (1, 1) | 4 | fine | 4 | 5 |
| 3 | `c` (1, 1) | 5 | fine | 5 | 6 |
| 4 | end | 6 | round 6 up to a multiple of 4 | n/a | **8** |

Same three members, 12 bytes versus 8 bytes. The two `char`s now share the "gap" that used to be wasted padding.

#### Faded example: your turn

Consider `struct Mixed { short s; double d; char c; };` The first step is done for you: `s` (size 2, align 2) goes at offset 0, cursor becomes 2.

> [!question]  
> Continue the table. (a) Where does `d` go, and how many padding bytes precede it? (b) Where does `c` go? (c) What is `sizeof(struct Mixed)`, and why not 11? (d) Write the member order that minimizes the size, and give that size.

> [!check]- Answer & Why  
> (a) `d` needs an address divisible by 8; cursor is 2, so skip 6 bytes: `d` at offset **8**, cursor becomes 16. (b) `c` at offset **16**, cursor 17. (c) struct_align is 8 (the largest alignment of any member), so 17 rounds up to **24**. It is not 11 because padding is not optional: `d` must start on a multiple of 8, and the whole struct must be a multiple of 8 so arrays of it stay aligned. (d) Order `double d; short s; char c;` puts `d` at 0, `s` at 8, `c` at 10, cursor 11, rounded up to **16**. Largest-alignment-first is a good heuristic because big members then land on aligned offsets without gaps before them.

---

### First-Principles Mechanism & Misconceptions

#### Why tail padding exists (spiral: pointer arithmetic on arrays)

In ch03 you learned that for an array `T arr[n]`, the expression `arr + 1` moves forward by `sizeof(T)` bytes. That means element `i` starts at byte $i \times \text{sizeof}(T)$ from the start. Now take an array of `struct Loose` with `sizeof == 12`:

- `arr[0]` starts at base, so its `b` is at base + 4. Aligned (assuming base is a multiple of 4).
- `arr[1]` starts at base + 12, so its `b` is at base + 16. Aligned.

If the compiler had skipped tail padding and used `sizeof == 9`, `arr[1].b` would sit at base + 9 + 4 = base + 13, which is not divisible by 4. So the rule is not arbitrary: **`sizeof` is rounded up so that every element of an array of the struct has all its members aligned.** Alignment of the struct itself is the strictest alignment among its members.

#### Misconception 1: "`sizeof(struct)` equals the sum of the member sizes"

**Predict.** For `struct Loose`, the sum is 6. Before the next line, write the number you now believe `sizeof` returns.

**Refute.** The program printed 12. The byte strip shows 6 member bytes and 6 padding bytes. Half the struct is filler, and no member-size sum can explain that.

**Repair.** The correct statement is $\text{sizeof} \ge \sum \text{member sizes}$, with equality only when no padding is needed (for example `struct { int x; int y; }`, which is exactly 8).

#### Misconception 2: "Member order does not affect size"

**Predict.** `{char; int; char}` and `{int; char; char}` have the same members. Same size?

**Refute.** 12 versus 8, from the two tables above. Order controls where the cursor sits when a large-alignment member arrives, and therefore how much padding is inserted.

**Repair.** Order affects size. But do not overcorrect into "reordering always shrinks it": `struct { int x; char y; double z; }` has 13 member bytes and align 8, so it is 16 bytes in every order. Tail rounding still applies.

> [!question]  
> Without running code: `struct P { double z; int x; char y; };`. Offsets of `z`, `x`, `y` and `sizeof`? Does it equal the size of `struct { int x; char y; double z; }`?

> [!check]- Answer & Why  
> `z` at 0, `x` at 8, `y` at 12, cursor 13, round up to a multiple of 8: **16**. The other order puts `x` at 0, `y` at 4, pads 5 to 7, `z` at 8, cursor 16: also **16**. Both have 13 member bytes and align 8, so both round to 16. Reordering cannot remove tail padding forced by the largest alignment.

#### Passing structs: by value versus by pointer

Recall pass-by-value from Chapter 2: a function receives **copies** of its arguments. A struct follows the same rule, but the copy is `sizeof(struct)` bytes. Compare:

```c
struct Point { int x; int y; };           /* sizeof == 8 */

void bump_copy(struct Point p)  { p.x += 1; }
void bump_ptr (struct Point *p) { p->x += 1; }
```

`p->x` is shorthand for `(*p).x`: dereference the pointer, then pick member `x`. The trace, starting from `struct Point pt = {3, 4};`:

| Call | What the callee receives | Effect on caller's `pt.x` |
| --- | --- | --- |
| `bump_copy(pt)` | its own 8-byte copy; edits hit the copy | stays 3 |
| `bump_ptr(&pt)` | an 8-byte address of the caller's `pt` | becomes 4 |

Two consequences:

- **To let a function change your struct, pass a pointer.** Passing by value can never modify the caller's copy.
- **Cost scales with size.** A by-value call copies every byte (the compiler may use registers for small structs, but the meaning is "a copy"). A pointer is always 8 bytes on x86-64. For a function that only reads a large struct, prefer `const struct Big *p`, which promises not to modify it (const correctness, as in ch03).

Assignment copies the same way: `struct Point q = pt;` duplicates all 8 bytes into a separate object.

#### Boundary conditions: when this model stops applying

- **Layout is implementation-defined.** The numbers above come from the x86-64 System V rules that gcc on Linux follows. Another platform may differ; for example, `long` is 4 bytes on 64-bit Windows. C guarantees that members appear in declaration order and that a struct's address equals its first member's address. It does **not** guarantee any particular padding. Never hard-code `12` or an offset; use `sizeof` and `offsetof`.
- **Never write a struct raw to a file or network.** Writing the struct's bytes as-is would copy padding bytes (whose contents are unspecified, a cousin of the uninitialized reads you met earlier), bake in this compiler's offsets, and bake in this machine's byte order. A reader built differently would misread it. Later chapters show the safe pattern: write each member individually in an agreed byte order.
- **Do not compare structs with `memcmp`.** Equal members can sit beside unequal padding bytes. Compare members one by one.
- **Seeing padding.** `gcc -Wpadded` warns where padding is inserted. It is not part of `-Wall`, so use it only for exploration.

---

### Contrasting Cases

| Case | Declaration | Offsets | `sizeof` | Lesson |
| --- | --- | --- | --- | --- |
| A: wasteful order | `char a; int b; char c;` | 0, 4, 8 | 12 | Small member before a big one forces a gap, and tail padding follows |
| B: same members, reordered | `int b; char a; char c;` | 0, 4, 5 | 8 | Order alone saved 4 bytes |
| C: no padding needed | `int x; int y;` | 0, 4 | 8 | Equal alignments tile with no gaps; `sizeof` equals the member sum |
| D: reordering cannot help | `int x; char y; double z;` | 0, 4, 8 | 16 | 13 member bytes, align 8, so 16 in any order |
| **Non-example** | "Add up the member sizes" | n/a | A would be 6, but it is 12 | Sum-of-members ignores alignment, so it fails whenever padding exists |

By value versus by pointer, side by side:

|  | `f(struct Point p)` | `f(struct Point *p)` |
| --- | --- | --- |
| Bytes passed | `sizeof(struct Point)` (8 here) | 8 (an address) |
| Can modify caller's struct? | No | Yes (unless `const`) |
| Member syntax | `p.x` | `p->x` |

---

### Exit Check (Unassisted Production)

> [!question]  
> **Mechanism recall.** From memory, with no notes: (1) State the rule for choosing a member's offset. (2) State how `sizeof` of the whole struct is determined. (3) Give the reason for the second rule in terms of arrays of structs.

> [!check]- Answer & Why  
> (1) A member's offset is the first position at or after the end of the previous member that is divisible by the member's alignment; bytes skipped are padding. (2) `sizeof` is the cursor after the last member, rounded up to a multiple of the struct's alignment (the largest member alignment). (3) Element $i$ of an array starts at $i \times \text{sizeof}$; unless `sizeof` is a multiple of the struct's alignment, later elements would start at addresses where their members are misaligned.

> [!question]  
> **Discrimination.** A classmate says: "`sizeof(struct S)` is just the member sizes added up, and order never matters, so I will reorder only for readability." Give one concrete struct that contradicts *each* of the two claims, with sizes.

> [!check]- Answer & Why  
> `struct { char a; int b; char c; }` is 12 but its members sum to 6, which contradicts the first claim. Reordering it to `int b; char a; char c;` gives 8, which contradicts the second. Each counterexample works because the cursor position when `b` arrives determines the padding inserted.

> [!question]  
> **Discrimination (calls).** Given `struct Acc { int balance; int count; };` and `Acc` variable `acct = {100, 0}`, which of these changes `acct.count` in the caller? (i) `void f(struct Acc a) { a.count++; }` (ii) `void g(struct Acc *a) { a->count++; }` (iii) `void h(const struct Acc *a) { a->count++; }`

> [!check]- Answer & Why  
> Only `g(&acct)`. (i) increments a private copy. (ii) dereferences the caller's address, so the change lands in `acct`. (iii) does not compile: `const` makes the pointed-to struct read-only, and `-Wall -Wextra` plus the compiler error will reject the write. That is exactly the protection `const` is for.

> [!question]  
> **Novel transfer: predict, then verify.** For each struct, write every member offset and `sizeof` (x86-64 Linux) *before* running anything. Then, in a **new blank file** `gate.c`, write a program from scratch that declares all three structs and prints `sizeof` and each `offsetof` to verify your predictions. Finally, answer: can reordering shrink struct 2?
>
> 1. `struct S1 { char a; char b; int c; };`
> 2. `struct S2 { int x; char y; double z; };`
> 3. `struct S3 { char name[5]; int n; char flag; };`

> [!check]- Answer & Why  
> **S1:** `a` 0, `b` 1, `c` 4, `sizeof` **8** (cursor reaches 2, then pads to 4; the second `char` fits in what would have been padding). **S2:** `x` 0, `y` 4, `z` 8, `sizeof` **16**. **S3:** `name` 0 (occupies bytes 0 to 4, alignment 1), `n` 8 (cursor 5 rounds up to 8), `flag` 12, cursor 13, align 4, `sizeof` **16**. Reordering S2 cannot shrink it: 13 member bytes with align 8 always rounds to 16. For S3, `int n; char name[5]; char flag;` gives `n` 0, `name` 4, `flag` 9, cursor 10, rounded up to 12, so reordering *does* shrink it from 16 to 12. Your `gate.c` needs `#include <stdio.h>` and `#include <stddef.h>`, one `printf` per value using `%zu`, and `return 0;`. If any printed value disagrees with your prediction, trace the cursor for that struct again and find the step where it moved differently than you expected.

> [!question]  
> **Spiral link.** Suppose `struct Loose arr[3];` begins at address `0x1000`. (a) What is the address of `arr[2].b`? (b) Using ch03's pointer arithmetic, why does `(char *)&arr[1] - (char *)&arr[0]` equal `sizeof(struct Loose)` and not 1? (c) In ch00's picture of memory as a byte-addressed row, how many of the 36 bytes of `arr` hold member data?

> [!check]- Answer & Why  
> (a) `arr[2]` starts at `0x1000 + 2 × 12 = 0x1018`; `b` is at offset 4, so **`0x101C`** (divisible by 4, as required). (b) Casting to `char *` makes the subtraction count in 1-byte units, so the result is the raw byte distance between element starts, which is 12; subtracting `struct Loose *` pointers directly would give 1 because pointer arithmetic divides by `sizeof`. (c) Each element has 6 member bytes, so **18 of 36**; the other 18 are padding.

---

### Retention Anchors

**Primitives**

- **Offset:** bytes from the struct's start to a member's first byte; get it with `offsetof(type, member)`.
- **Padding:** compiler-inserted filler; includes gaps between members and tail padding.
- **Alignment:** a member's offset must be divisible by its alignment (`char` 1, `short` 2, `int` 4, `double`/pointer 8 on x86-64 Linux).
- **Struct alignment:** the largest alignment among its members; `sizeof` is a multiple of it.

**Causal edges**

- Member order, then cursor position when each member arrives, then padding inserted, then `sizeof`.
- Arrays place element $i$ at $i \times \text{sizeof}$, so tail padding keeps every element's members aligned.
- By value copies `sizeof` bytes into a private object, so edits cannot reach the caller; by pointer passes one 8-byte address, so edits do.

**Refuted misconceptions**

- `sizeof(struct)` equals the sum of member sizes: false whenever padding exists (12 versus 6).
- Member order does not affect size: false (12 versus 8), though reordering cannot always shrink a struct (`S2` stays 16).

**Boundary**

- Layout is implementation-defined: use `sizeof` and `offsetof`, never hard-coded numbers, and never write raw structs to disk or network.
