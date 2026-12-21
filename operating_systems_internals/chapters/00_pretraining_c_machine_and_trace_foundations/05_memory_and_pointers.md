## Memory and Pointers

### Advance Organizer

**Position.** Chapter 0, Unit 5. Later units on queues, memory translation and synchronization all depend on knowing *where* a value lives, not only *what* it is.

**Refreshers**

- **ch00.it01:** A byte is 8 bits, and hexadecimal (prefix `0x`) is base-16 notation, so `0x100F + 1 = 0x1010`.
- **ch00.it03:** C passes arguments by value, so a function's parameter is a new variable holding a *copy* of what the caller supplied.

**Problem solved.** By value alone, a function cannot change its caller's variable. Passing the variable's *location* solves this. The same idea lets one piece of data refer to another.

**Outcome.** You can draw memory as labelled boxes and predict every value after a sequence of writes.

**Assumptions for all examples**

| Item | Value used here |
| --- | --- |
| `int` | 4 bytes (common, but C does not require it) |
| Pointer | 8 bytes (typical 64-bit machine) |
| Addresses such as `0x1000` | Invented for readability; real ones differ and may change between runs |
| Compile command | `cc -std=c11 -Wall -Wextra trace.c -o trace` |

> [!question] Entry Prediction
>
> 
>
```c
int a[3] = {10, 20, 30};  /* three ints in a row, starting at address 0x1000 */
int *p = a;               /* p stores the address of the first int */
p = p + 1;
*p = 99;                  /* write 99 at the location p stores */
```
>
> What are `p` and `a` afterwards?
>
> - **A.** `p = 0x1001`, `a = {10, 99, 30}`
> - **B.** `p = 0x1004`, `a = {10, 99, 30}`
> - **C.** `p = 0x1004`, `a = {99, 20, 30}`
> - **D.** `p = 0x1000`, `a = {11, 99, 30}`
>
> Commit to one and write down your reason before opening the answer.

> [!check]- Answer & Why  
> **B.** `p` is declared as pointing to `int`, so `p + 1` means "one `int` further on", which is 4 bytes here. The write `*p = 99` then lands on the second element. **A** counts bytes instead of elements. **C** ignores that `p` moved before the write. **D** treats `p + 1` as adding 1 to the first element's value.

---

### Concrete-to-Abstract Model

#### 1. Memory is a row of numbered bytes

An `unsigned char` is a C type occupying one byte and holding 0 to 255. An **array** is a fixed number of same-typed variables placed side by side; each one is an **element**, numbered by an **index** starting at 0.

```c
unsigned char bytes[4] = {0x2A, 0x00, 0xFF, 0x10};
```

| Address | `0x100E` | `0x100F` | `0x1010` | `0x1011` |
| --- | --- | --- | --- | --- |
| Name | `bytes[0]` | `bytes[1]` | `bytes[2]` | `bytes[3]` |
| Contents (hex) | `2A` | `00` | `FF` | `10` |
| Contents (decimal) | 42 | 0 | 255 | 16 |

An **address** is the number that identifies one byte. **Contents** are what that byte currently stores. Writing changes contents; it never renumbers the box.

**Abstract model:** memory behaves like one very large array of bytes, and an address is an index into it.

A larger variable occupies several adjacent bytes, and its address is that of its **first** (lowest-numbered) byte. The operator `sizeof` reports how many bytes something occupies. So `int x = 7;` placed at `0x2000` fills `0x2000` through `0x2003`, and `sizeof x` is 4. We draw those 4 bytes as one box; their internal order does not matter in this unit.

#### 2. Taking an address and following it

A **pointer** is a variable whose contents are an address.

```c
int x = 7;      /* suppose x is at 0x2000 */
int *p = &x;    /* p, itself at 0x3000, receives 0x2000 */
```

```mermaid
flowchart LR
    P["p (type: int *)<br/>its own address: 0x3000<br/>contents: 0x2000"] -- "holds the address of" --> X["x (type: int)<br/>its own address: 0x2000<br/>contents: 7"]
```

| Expression | Read it as | Result |
| --- | --- | --- |
| `&x` | **address-of** `x` | `0x2000` |
| `p` | contents of `p`'s box | `0x2000` |
| `*p` | **dereference** `p`: go to that address and use the `int` there | `7` |
| `&p` | address of `p`'s own box | `0x3000` |
| `*p = 8;` | write at the address held in `p` | `x` becomes 8 |

The symbol `*` has two jobs here:

- In a **declaration**, `int *p` says "`p` holds the address of an `int`". Thus `int *p = &x;` gives a value to `p`, not to `*p`.
- In an **expression**, `*p` says "follow the address in `p`".

#### 3. Arrays and pointer arithmetic

```c
int a[4] = {10, 20, 30, 40};
```

| Address | `0x1000` | `0x1004` | `0x1008` | `0x100C` |
| --- | --- | --- | --- | --- |
| Element | `a[0]` | `a[1]` | `a[2]` | `a[3]` |
| Contents | 10 | 20 | 30 | 40 |
| Reached by | `*a` | `*(a + 1)` | `*(a + 2)` | `*(a + 3)` |

In most expressions the array name `a` turns into the address of `a[0]`. One exception is `sizeof a`, which gives the whole array's size (16 bytes here).

Adding to a pointer counts in **elements of the pointed-to type**:

$$
\text{address of }(p+n) = \text{address in }p + n \times \text{sizeof}(*p)
$$

Starting from address `0x1000`, adding 1 to an `int *` gives `0x1004`, while adding 1 to an `unsigned char *` gives `0x1001`.

By definition, `a[i]` means `*(a + i)`. Parentheses matter: `*(a + 1)` reads the second element (20), whereas `*a + 1` reads the first element and adds one (11).

#### 4. The tracing invariant

For every assignment, in this order:

1. **Evaluate the right side** using what the boxes hold *now*.
2. **Locate the box** named by the left side (`p` is the pointer's box; `*p` is the box it points to).
3. **Overwrite only that box.** Every other box keeps its contents.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example

```c
#include <stdio.h>

void add_five(int *target) {
    *target = *target + 5;
}

int main(void) {
    int a[4] = {10, 20, 30, 40};  /* S1: assume a starts at 0x1000 */
    int *p = a;                   /* S2 */
    int *q = &a[2];               /* S3 */
    *p = *q + 1;                  /* S4 */
    p = p + 1;                    /* S5 */
    *p = *p + 2;                  /* S6 */
    add_five(q);                  /* S7 */
    *(q + 1) = *p;                /* S8 */
    q = p;                        /* S9 */
    *q = 50;                      /* S10 */

    printf("%d %d %d %d\n", a[0], a[1], a[2], a[3]);
    printf("%td %td\n", p - a, q - a);  /* distance in elements */
    return 0;
}
```

Subtracting two pointers into the same array gives the number of elements between them; `%td` prints that result.

| Step | `p` | `q` | `a[0..3]` | Why |
| --- | --- | --- | --- | --- |
| S1 | none yet | none yet | 10, 20, 30, 40 | Four adjacent boxes are created. |
| S2 | `0x1000` | none yet | 10, 20, 30, 40 | The name `a` supplies the first element's address. |
| S3 | `0x1000` | `0x1008` | 10, 20, 30, 40 | Index 2 is $2 \times 4 = 8$ bytes past the start. |
| S4 | `0x1000` | `0x1008` | **31**, 20, 30, 40 | Right side is $30 + 1$; destination is `p`'s target. |
| S5 | **`0x1004`** | `0x1008` | 31, 20, 30, 40 | Only the pointer's box changes. |
| S6 | `0x1004` | `0x1008` | 31, **22**, 30, 40 | Read `a[1]`, add 2, write `a[1]`. |
| S7 | `0x1004` | `0x1008` | 31, 22, **35**, 40 | `target` is a copy of `0x1008`. The copy still leads to `a[2]`. |
| S8 | `0x1004` | `0x1008` | 31, 22, 35, **22** | `q + 1` is `0x100C`; the value comes from `a[1]`. |
| S9 | `0x1004` | **`0x1004`** | 31, 22, 35, 22 | Copying a pointer copies an address, not an `int`. |
| S10 | `0x1004` | `0x1004` | 31, **50**, 35, 22 | The write goes through `q`, and `*p` now reads 50 too. |

Program output:

```plaintext
31 50 35 22
1 1
```

Final structure, with two pointers reaching one box:

```mermaid
flowchart LR
    P["p holds 0x1004"] --> T["a[1]<br/>address 0x1004<br/>contents 50"]
    Q["q holds 0x1004"] --> T
```

#### Faded practice

> [!question] Complete the blanks  
> Assume `b` starts at `0x5000`. Draw the four boxes first.
>
> 
>
```c
int b[4] = {5, 6, 7, 8};
int *r = b + 3;          /* r = ______ */
int *s = b;              /* s = 0x5000 */
*s = *r;                 /* b = {8, 6, 7, 8} */
s = s + 2;               /* s = ______ */
*s = *(s - 1) + *r;      /* b = ______ */
r = r - 2;               /* r = ______ */
*r = *s - 1;             /* b = ______ */
```

> [!check]- Answer & Why
>
| Statement | Result | Why |
| --- | --- | --- |
| `r = b + 3` | `r = 0x500C` | $3 \times 4 = 12$ bytes, written `0xC` |
| `s = s + 2` | `s = 0x5008` | Two elements past `b[0]` |
| `*s = *(s - 1) + *r` | `{8, 6, 14, 8}` | `b[1] + b[3]` is $6 + 8$, stored in `b[2]` |
| `r = r - 2` | `r = 0x5004` | Subtraction also counts in elements |
| `*r = *s - 1` | `{8, 13, 14, 8}` | `b[2] - 1` is 13, stored in `b[1]` |

#### Misconception repair 1: "A pointer holds the object"

**Test it** (inside `main`, with `#include <stdio.h>`):

```c
int x = 7;
int copy = x;
int *p = &x;
x = 9;
printf("%d %d\n", copy, *p);            /* 7 9 */
printf("%zu %zu\n", sizeof p, sizeof *p); /* 8 4 */
```

`copy` holds its own `int`, so it stays 7. `p` holds only the location of `x`, so reading `*p` fetches whatever `x` contains *at the time of the read*. The sizes differ too: the pointer is an 8-byte address, and its target is a 4-byte `int`. (`%zu` prints a `sizeof` result.)

#### Misconception repair 2: "`p + 1` advances one byte"

```c
int a[2] = {0, 0};
int *p = a;
printf("%td\n", (p + 1) - p);                                   /* 1 */
printf("%td\n", (unsigned char *)(p + 1) - (unsigned char *)p); /* 4 */
```

Writing `(unsigned char *)` in front is a **cast**: it treats the same address as the address of a single byte, so the second subtraction counts bytes. The two lines measure the same gap as 1 element and 4 bytes.

**Consequence:** to move 8 bytes along an `int` array, add 2. Writing `p + 8` would move 32 bytes.

#### Where the rules stop

**Undefined behavior** means the C language makes no promise about the result. The program may stop, print wrong values or appear to work.

| Situation, for `int a[4]` | Status |
| --- | --- |
| Computing `a + 4` (one past the end) | Allowed, useful as a stopping mark |
| Reading or writing `*(a + 4)`, also written `a[4]` | Undefined |
| Computing `a + 5` or `a - 1` | Undefined, even without dereferencing |
| `int *p;` then `*p = 1;` | Undefined: `p` was never given a valid address |
| Using the address of a function's local variable after the function returns | Undefined: that variable no longer exists |

Compiler warnings catch only some of these. Adding `-g -fsanitize=address,undefined` to the compile command inserts checks that report many more while the program runs.

---

### Exit Check (Production & Transfer)

Work without looking back. Produce each answer before opening its key.

> [!question] 1. Causal explanation  
> Given `int n = 5;`, explain why `clear_a(n)` leaves `n` unchanged while `clear_b(&n)` changes it, even though C passes both arguments by value.
>
> 
>
```c
void clear_a(int v)  { v = 0; }
void clear_b(int *v) { *v = 0; }
```

> [!check]- Answer & Why  
> `clear_a` receives a copy of the number 5. Assigning to `v` overwrites only the parameter's box.
>
> `clear_b` receives a copy of the *address* of `n`. The parameter is still a separate box, but `*v` follows the copied address to the original `n`. Copying an address does not copy what is stored there.
>
> Note that `v = 0;` inside `clear_b` would change only the local pointer and would leave `n` alone.

> [!question] 2. Unassisted production  
> Write `void reverse(int *first, int n)`, which reverses `n` adjacent integers in place (no second array). Use two pointers that move toward each other. Within one array, `left < right` is true when `left` points to an earlier element. Your function must be safe when `n` is 0. Then trace it on `{1, 2, 3, 4, 5}`.

> [!check]- Answer & Why
>
> 
>
```c
void reverse(int *first, int n) {
    if (n < 2) return;
    int *left = first;
    int *right = first + n - 1;
    while (left < right) {
        int temp = *left;
        *left = *right;
        *right = temp;
        left = left + 1;
        right = right - 1;
    }
}
```
>
| Moment | Indices (`left`, `right`) | Array |
| --- | --- | --- |
| Start | 0, 4 | 1, 2, 3, 4, 5 |
| After pass 1 | 1, 3 | 5, 2, 3, 4, 1 |
| After pass 2 | 2, 2 | 5, 4, 3, 2, 1 |
>
> **Why `temp`:** the first write destroys the value at `*left`, so it must be saved beforehand.
>
> **Why the guard:** with `n = 0`, computing `first + n - 1` would form an address before the start of the array, which is undefined.
>
> **Why the loop stops at `left < right`:** once the pointers meet or cross, every pair has been swapped. Continuing would undo the swaps.

> [!question] 3. Transfer: diagnose from addresses  
> A program declares `int count[8];` starting at `0x8000`. A diagnostic report lists 4-byte writes beginning at these addresses:
>
> 1. `0x8014`
> 2. `0x8016`
> 3. `0x8020`
>
> For each, say what was touched and whether it matches a correct `count[i]` write. Show the arithmetic.

> [!check]- Answer & Why  
> Rearrange the address formula: index = byte offset divided by 4, keeping the remainder.
>
| Address | Offset | ÷ 4 | Diagnosis |
| --- | --- | --- | --- |
| `0x8014` | `0x14` = 20 | 5 remainder 0 | Exactly `count[5]`: valid |
| `0x8016` | `0x16` = 22 | 5 remainder 2 | Starts inside `count[5]` and spills 2 bytes into `count[6]`: not a correct element write |
| `0x8020` | `0x20` = 32 | 8 remainder 0 | One past the end; valid indices are 0 to 7, so this write is out of bounds |
>
> A nonzero remainder suggests byte and element counts were mixed up or a wrong address was used. An index equal to the length suggests an off-by-one loop condition such as `i <= 8`. Both are leads to check, since addresses alone do not prove the cause.

---

### Retention Anchors

**Core primitives**

| Primitive | Meaning |
| --- | --- |
| Address | Number identifying a byte |
| `&x` | Where `x` lives |
| `p` | The address stored in the pointer |
| `*p` | The object at that address |
| `p + n` | `n` elements onward |
| `a[i]` | `*(a + i)` |

**Causal edges**

- Pointer type → number of bytes accessed by `*p` and step size of `p + 1`.
- Write to `p` → the pointer now refers elsewhere; the old target is unchanged.
- Write to `*p` → the target changes, visibly to every pointer holding that address.
- Address passed by value → the function can modify the caller's object.

**Boundary conditions**

- Pointer arithmetic is defined only within one array, plus the one-past-end position, which must not be dereferenced.
- Sizes of 4 and 8 bytes are platform assumptions; use `sizeof` in code.
- The single-array picture is refined in ch03, where the addresses a program sees become *virtual*: they are translated before reaching the hardware. Your tracing rules within a program still hold.

**Next:** ch00.it06 groups several values into one unit and links such units into a first-in, first-out queue, using the addresses you traced here.
