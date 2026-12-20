## malloc, calloc, free, and the Heap Contract

### Advance Organizer

**Where you are.** In `ch04.it01` you learned that a `struct` is a block of bytes with members at fixed offsets and padding between them. Until now, every struct and array you made was a local variable. It lived in a stack frame and disappeared when its function returned (`ch01.it03`: `ret` pops the frame). This unit introduces the other place objects can live: the **heap**.

**Prerequisites in one line each.**

- `ch04.it01`: `sizeof` a struct includes its padding, and members sit at fixed offsets.
- `ch03.it03`: a function receives *copies* of its arguments (pass-by-value), so pointers are how a function reaches a caller's data. `NULL` is the address meaning "no object here."

**The problem this unit solves.** Sometimes an object must outlive the function that created it, or its size is only known while the program runs. A stack local can't do either. The heap can, but it asks you to follow a small written contract with the memory allocator, the library code that hands out heap bytes.

**You will leave able to:** allocate, initialize, use, and release a struct or an array of structs, and say precisely what each of `malloc`, `calloc`, and `free` does and does not do.

> [!question] Entry Prediction  
> Look at this fragment, where `Point` is a struct of two `int`s:
>
> 
>
```c
struct Point *a = point_new(3, 4);   /* builds a Point, returns its address */
free(a);
```
>
> Commit to answers for both:
>
> 1. `point_new` returns, and its stack frame is popped. Where must the Point's 8 bytes have been stored for `main` to still read `a->x` afterwards?
> 2. Right after `free(a)`, does `a` hold `NULL`? Use what you know about pass-by-value to justify your answer.

> [!check]- Answer & Why
>
> 1. The bytes must live somewhere that `ret` does not reclaim, which is the heap. A stack local would vanish with the frame. Only the *address* (8 bytes) is copied back to `main`, via the return register `rax`.
> 2. No. `free(a)` passes a *copy* of `a`'s value to `free`. A function that receives a copy cannot change the caller's variable, so `a` keeps its old address. `free` could only null `a` if it were given `&a`, and its signature takes just the address.

### Concrete-to-Abstract Model

#### A grounded case

Here is the smallest complete heap program.

```c
#include <stdio.h>
#include <stdlib.h>

struct Point { int x; int y; };

struct Point *point_new(int x, int y) {
    struct Point *p = malloc(sizeof *p);   /* ask for 8 heap bytes */
    if (p == NULL) {                       /* the request can be refused */
        return NULL;
    }
    p->x = x;                              /* p->x means (*p).x */
    p->y = y;
    return p;
}

int main(void) {
    struct Point *a = point_new(3, 4);
    if (a == NULL) {
        fprintf(stderr, "out of memory\n");
        return 1;
    }
    printf("%d %d\n", a->x, a->y);         /* prints: 3 4 */
    free(a);
    a = NULL;
    return 0;
}
```

New vocabulary, defined in place:

- **`malloc(n)`** asks the allocator for `n` bytes and returns their address, or `NULL` if it can't.
- **`void *`** is a pointer with no type attached. C converts it automatically to any object-pointer type, so you do **not** write a cast.
- **`size_t`** is the unsigned integer type that `sizeof` and `malloc` use for sizes.
- **`p->x`** is shorthand for `(*p).x`: follow the pointer, then select member `x`.

#### Trace: stack versus heap

| Step | Stack (frames) | Heap |
| --- | --- | --- |
| 1. `main` calls `point_new` | `point_new` frame pushed; its `p` slot holds garbage | nothing yet |
| 2. `p = malloc(8)` | `p` holds heap address `H` | 8 bytes at `H`, contents **unspecified** |
| 3. `p->x = 3; p->y = 4;` | unchanged | `H+0 = 3`, `H+4 = 4` |
| 4. `return p` | `H` copied into `rax`; frame popped, so that `p` slot is gone | block at `H` **still there** |
| 5. `main` stores `rax` in `a` | `a` holds `H` | unchanged |
| 6. `free(a)` | `a` still holds `H` | block returned to the allocator |

At `-O0`, gcc turns step 2 into roughly `mov edi, 8` / `call malloc` / `mov QWORD PTR [rbp-8], rax`. The size goes in `rdi`'s low half, `edi`, the System V first-argument register. The returned address comes back in `rax`. It is the same calling convention you traced in `ch01.it03`.

#### Structural diagram

```mermaid
flowchart LR
  subgraph STACK["Stack: main's frame (ends when main returns)"]
    A["a : struct Point *<br/>8 bytes, holds H"]
  end
  subgraph HEAP["Heap (ends only at free)"]
    B["block at H, 8 bytes<br/>x = 3 | y = 4"]
  end
  A -->|"points to"| B
```

Two different objects exist, and they have different lifetimes. The *pointer variable* `a` is a stack object. The *Point* is a heap object.

#### The invariant

> **Heap contract.** A heap block's lifetime starts when `malloc` or `calloc` succeeds and ends when `free` receives that exact address. In between, the block is yours and nothing else will use it. The pointer variable that holds the address has its *own*, separate lifetime.

| Property | Stack local | Heap block |
| --- | --- | --- |
| Lifetime ends | automatically at block exit or `ret` | when *you* call `free` |
| Size known | at compile time | can be chosen at run time |
| Initial contents | unspecified | `malloc`: unspecified; `calloc`: all bytes zero |

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a struct array on the heap

Goal: store 4 readings, sum them, release the memory.

```c
#include <stdio.h>
#include <stdlib.h>

struct Reading {
    int    id;
    double value;
};

int main(void) {
    size_t n = 4;
    struct Reading *rs = calloc(n, sizeof *rs);   /* (1) */
    if (rs == NULL) {                             /* (2) */
        fprintf(stderr, "calloc failed\n");
        return 1;
    }
    for (size_t i = 0; i < n; i++) {              /* (3) */
        rs[i].id    = (int)i;
        rs[i].value = 1.5 * (double)i;
    }
    double sum = 0.0;
    for (size_t i = 0; i < n; i++) {
        sum += rs[i].value;
    }
    printf("sum = %.1f\n", sum);                  /* sum = 9.0 */
    free(rs);                                     /* (4) */
    rs = NULL;                                    /* (5) */
    return 0;
}
```

**Why each line is there:**

1. **`sizeof *rs`.** `*rs` has type `struct Reading`, so `sizeof *rs` is 16 (4 bytes of `id`, 4 bytes of padding, 8 bytes of `value`, as in `ch04.it01`). `sizeof` only inspects the *type* of its operand and never evaluates it, so `rs` being unassigned yet is harmless. If you later change `rs`'s type, the size follows automatically. `calloc(4, 16)` returns 64 zero-filled bytes.
2. **The `NULL` check.** The allocator can refuse. Without the check, the loop would write through address 0.
3. **`rs[i]`** means `*(rs + i)`, which is pointer arithmetic scaled by 16, exactly as in `ch03.it01`.
4. **`free(rs)`** hands the *same address calloc returned* back to the allocator. Passing any other address, such as `rs + 1` or a stack variable's address, breaks the contract.
5. **`rs = NULL`** is *your* decision. `free` does not do it (see the misconception section).

#### Why `calloc(n, size)` takes two arguments

`malloc(n * sizeof *rs)` performs the multiplication yourself in fixed-width unsigned arithmetic, and unsigned arithmetic wraps. If the true product exceeds $\text{SIZE\_MAX}$ (the largest `size_t` value), it wraps to a *small* number and you receive a tiny block while believing you own a huge one. The product is safe only when

$$
n \cdot s \le \text{SIZE\_MAX} \iff n \le \left\lfloor \frac{\text{SIZE\_MAX}}{s} \right\rfloor
$$

where $s$ is the element size. `calloc` performs this check for you and returns `NULL` if it fails. With `malloc`, you must write `if (n > SIZE_MAX / sizeof *rs)` yourself.

#### Faded example

> [!question] Faded Step: complete the struct's two functions  
> Fill in each `/* ??? */`. `account_new` must return a heap-allocated, fully initialized `Account` (or `NULL` on failure), and `account_free` must release it.
>
> 
>
```c
struct Account {
    int  id;
    long balance;
};

struct Account *account_new(int id, long opening) {
    struct Account *acc = malloc(/* ??? 1 */);
    if (/* ??? 2 */) {
        return NULL;
    }
    acc->id = id;
    /* ??? 3 */
    return acc;
}

void account_free(struct Account *acc) {
    /* ??? 4 */
}
```
>
> Also: what does `sizeof *acc` evaluate to, and why?

> [!check]- Answer & Why
>
> 1. `sizeof *acc`. It is tied to `acc`'s type, so it stays correct if the struct changes.
> 2. `acc == NULL`. `malloc` signals failure only through a `NULL` return, and the code below would otherwise write through it.
> 3. `acc->balance = opening;`. `malloc` leaves the bytes unspecified, so every member must be assigned before anyone reads it. Skipping this line would leave `balance` holding whatever bytes the block happened to contain.
> 4. `free(acc);`. Calling `free(NULL)` is defined to do nothing, so no extra check is needed.
>
> `sizeof *acc` is 16: `int` (4) + 4 padding bytes so that `long` lands on an 8-byte boundary + `long` (8).

#### Misconception repair

**Misconception 1: "malloc zeroes the memory it returns."**  
It does not. The C standard says the contents are unspecified. The belief survives because a *brand-new* program often gets memory the operating system had zero-filled before handing it over, so early experiments print zeros. Memory the allocator is *reusing* carries whatever bytes were there before. Reading it is an uninitialized read (`ch02`). If you need zeros, use `calloc`, which guarantees every byte is 0. For integers that means value 0. On x86-64 with gcc, all-zero bytes also read as `0.0` and `NULL` for doubles and pointers [Inference: this is true of the x86-64 ABI, not a guarantee of the C language].

**Misconception 2: "`free(p)` sets `p` to `NULL`, or leaves it safe to use."**  
Two separate facts refute this.

- *Why `p` isn't changed:* `free` receives a copy of `p`'s value, so it cannot touch your variable. Your `p` still holds the old address.
- *Why it isn't safe:* the block now belongs to the allocator again, which may give it to a later `malloc`. The address in `p` is no longer yours to read or write. What goes wrong in practice is the subject of the next unit.

The habit for now: write `p = NULL;` yourself right after `free(p)`. Later checks then see an honest "nothing here" value.

### Exit Check (Production & Transfer)

> [!question] Check 1: Causal explanation  
> A teammate writes:
>
> 
>
```c
struct Sample { int id; double value; };
struct Sample *s = malloc(sizeof(struct Sample *));
s->id = 1;
s->value = 2.5;
```
>
> Using `sizeof` values, explain what is wrong and what the one-token fix is.

> [!check]- Answer & Why  
> `sizeof(struct Sample *)` is the size of a *pointer*: 8 bytes. `struct Sample` itself is 16 bytes (4 + 4 padding + 8). The block is half as large as the object, and `s->value` sits at offset 8, so its 8 bytes land *entirely past the end* of the block. The type system doesn't object, since `malloc` accepts any byte count. The fix is `malloc(sizeof *s)`, which asks for the size of what `s` points to. A single misplaced `*` is exactly the slip that `sizeof *s` prevents.

> [!question] Check 2: Unaided production (the gate for this unit)  
> From a blank file, write a program that:
>
> 1. defines `struct Student { char name[12]; int score; };`
> 2. allocates an array of 5 `Student` with `calloc`, and exits with code 1 and a message on stderr if allocation fails;
> 3. fills student `i` with name `"student<i>"` (use `snprintf`) and score `60 + 10 * i`;
> 4. prints the name and score of the highest scorer;
> 5. frees the array.
>
> Compile with `gcc -Wall -Wextra -g -o gate gate.c`, run `valgrind ./gate`, and aim for `ERROR SUMMARY: 0 errors from 0 contexts`. Don't be surprised if the allocation counts Valgrind prints include blocks the C library itself allocates. For this unit, the error count is what matters.

> [!check]- Answer & Why
>
> 
>
```c
#include <stdio.h>
#include <stdlib.h>

struct Student {
    char name[12];
    int  score;
};

int main(void) {
    size_t n = 5;
    struct Student *st = calloc(n, sizeof *st);
    if (st == NULL) {
        fprintf(stderr, "calloc failed\n");
        return 1;
    }
    for (size_t i = 0; i < n; i++) {
        snprintf(st[i].name, sizeof st[i].name, "student%zu", i);
        st[i].score = 60 + 10 * (int)i;
    }
    size_t best = 0;
    for (size_t i = 1; i < n; i++) {
        if (st[i].score > st[best].score) {
            best = i;
        }
    }
    printf("best: %s (%d)\n", st[best].name, st[best].score);
    free(st);
    st = NULL;
    return 0;
}
```
>
> Expected output: `best: student4 (100)`.
>
> **Why it passes:** `sizeof *st` is 16 (12 + 4, no padding needed), so `calloc(5, 16)` yields 80 zeroed bytes. `snprintf` with `sizeof st[i].name` bounds each write to 12 bytes including the terminator, and `"student4"` needs only 9. Every index stays below `n`, so no access goes past the block. The single `free` receives the exact address `calloc` returned.

### Retention Anchors

**Core primitives**

- `malloc(n)`: `n` bytes, **uninitialized**, or `NULL` on failure.
- `calloc(count, size)`: `count * size` bytes, **all zero**, overflow-checked, or `NULL` on failure.
- `free(p)`: returns the block at exactly the address `p` to the allocator. `free(NULL)` does nothing.
- Idiom: `T *p = malloc(sizeof *p);` followed by `if (p == NULL) { ... }`.

**Causal edges**

- Stack objects die with their frame (`ret`), so an object that must outlive its function belongs on the heap.
- A pointer variable (stack) and the object it points to (heap) are *two objects* with separate lifetimes.
- `free` takes its argument **by value**, so it cannot change the caller's pointer.
- Unsigned multiplication wraps, so `malloc(n * size)` can silently under-allocate, which is why `calloc(n, size)` exists.
- `sizeof *p` follows `p`'s type, so it stays correct when the type changes.

**Boundary conditions**

- `malloc` memory is unspecified, and a first run showing zeros proves nothing.
- `free(p)` leaves `p` unchanged. Assign `p = NULL;` yourself, and don't read or write through the old address.
- `free` accepts only an address exactly as returned by `malloc`/`calloc` (or `NULL`), never a stack address or an interior element address.
- Always check for `NULL` before writing through a freshly allocated pointer.
- Next unit (`ch04.it03`): what actually breaks when these rules are violated.
