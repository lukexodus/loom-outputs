## Pointer Arithmetic, Arrays, and Bounds

### Advance Organizer

**Where you are.** In the last unit you learned that a pointer is a *typed address*: a variable that holds a memory address, plus a type saying what kind of value lives there. You also learned that `*p` reads or writes that value. You have also read x86-64 memory operands of the form `[base + index*scale + disp]` and used `lea` to compute an address without touching memory.

**The problem this unit solves.** Real programs work with *sequences* of values, such as a list of sensor readings or the bytes of a file. C stores a sequence as an **array**, which is a block of same-typed values laid out back to back in memory. To visit each value you need a way to say "the next one", and you need a rule that stops you from stepping off the end. The operating-systems chapters later in this course depend on this rule, because stepping off the end of a block is how many real security holes and crashes begin.

**New terms, defined once.**

| Term | Meaning |
| --- | --- |
| element | one value inside an array |
| index | an element's position, counted from 0 |
| `sizeof(T)` | the number of bytes one value of type `T` occupies (4 for `int` and 8 for `double` on x86-64 Linux) |
| decay | the automatic conversion of an array's name into a pointer to its first element |
| one-past-the-end | the address just after the last element |

This unit uses only arrays on the stack (ordinary local variables).

> [!question] Entry Prediction  
> Suppose `int a[4] = {10, 20, 30, 40};` is stored starting at address `0x1000`, and `int *p = &a[0];`. On this machine `sizeof(int)` is 4.
>
> 1. What address does the expression `p + 1` produce: `0x1001` or `0x1004`?
> 2. What value does `*(p + 2)` produce?
>
> Commit to both answers before opening the check.

> [!check]- Answer & Why
>
> 1. **`0x1004`**. Adding 1 to a pointer moves it by one *element*, not one byte. The compiler multiplies by `sizeof(int)` = 4 for you.
> 2. **`30`**. `p + 2` is `0x1000 + 2*4 = 0x1008`, which is where `a[2]` lives. Dereferencing that address reads the `int` stored there.
>
> If you chose `0x1001`, you were treating addresses like plain integers. The pointer's *type* changes what `+ 1` means, and the next section shows this in a running program.

### Concrete-to-Abstract Model

**Step 1: Run an experiment.** Save this as `arith.c` and compile it with `gcc -Wall -Wextra -g arith.c -o arith`:

```c
#include <stdio.h>

int main(void) {
    int a[4] = {10, 20, 30, 40};
    int *p = &a[0];

    printf("p     = %p\n", (void *)p);
    printf("p + 1 = %p\n", (void *)(p + 1));
    printf("p + 3 = %p\n", (void *)(p + 3));
    printf("bytes between p and p+1: %td\n", (char *)(p + 1) - (char *)p);
    printf("elements between p and p+3: %td\n", (p + 3) - p);
    printf("*(p + 2) = %d\n", *(p + 2));
    return 0;
}
```

A typical run prints addresses like these (yours will differ, because the stack's location changes between runs):

```
p     = 0x7ffd5c1e8a10
p + 1 = 0x7ffd5c1e8a14
p + 3 = 0x7ffd5c1e8a1c
bytes between p and p+1: 4
elements between p and p+3: 3
*(p + 2) = 30
```

Three details in the code need explaining:

- **`(void *)` cast.** `%p` expects a generic address, so you cast to `void *` to match.
- **`(char *)` cast.** A `char` is 1 byte, so `char *` arithmetic counts raw bytes. This is the one case where `+ 1` really does add one byte, and it shows that the *type* sets the step size.
- **Pointer subtraction.** `(p + 3) - p` gives 3. Subtraction divides the byte gap by `sizeof(int)`, which undoes the scaling.

**Step 2: The memory picture.** With `a` placed at `0x1000`:

| Address | Element | Value |
| --- | --- | --- |
| `0x1000` | `a[0]` | 10 |
| `0x1004` | `a[1]` | 20 |
| `0x1008` | `a[2]` | 30 |
| `0x100C` | `a[3]` | 40 |
| `0x1010` | *(one-past-the-end: not an element)* | — |

**Step 3: The abstract rule.** For any pointer `p` of type `T *` and integer $n$:

$$
\text{addr}(p + n) = \text{addr}(p) + n \cdot \texttt{sizeof}(T)
$$

### Concrete-to-Abstract Model: Decay and `a[i]`

In the experiment you wrote `&a[0]` to get a pointer. C lets you write just `a` instead. In almost every expression, an array's name is automatically converted ("decays") into a pointer to its first element. This conversion is the reason `p + 1` and `a + 1` mean the same thing.

C then *defines* indexing in terms of this rule: **`a[i]` means exactly `*(a + i)`**. The first form is notation for the second.

```mermaid
flowchart TD
    A["int a[4]: one block of 16 bytes"] --> B{"How is the name a used?"}
    B -->|"sizeof(a) or &a"| C["Stays an array: sizeof gives 16, &a is the address of the whole block"]
    B -->|"a + i, a[i], or passed to a function"| D["Decays to int *: an 8-byte pointer value holding the address of a[0]"]
    D --> E["a + i: address + i * sizeof(int)"]
    E --> F["*(a + i): load the int stored at that address, same as a[i]"]
```

**Invariant to remember:** the array is the 16-byte block of memory. The pointer is a separate 8-byte value computed from the array's address, and it exists only after decay.

### Worked -> Faded Practice + Misconception Repair

**Worked example: trace `a[i]` all the way to machine code.**

Consider this function:

```c
#include <stddef.h>

int get(int *a, size_t i) {
    return a[i];
}
```

Compile it with `gcc -S -O1 -masm=intel get.c` (the options are `-S` to stop at assembly, `-O1` for light optimization to keep the output short, and `-masm=intel` for Intel syntax). The compiler typically produces:

```
get:
    mov eax, DWORD PTR [rdi+rsi*4]
    ret
```

Your compiler version may emit slightly different instructions, but the shape will be the same. Trace a call `get(a, 2)` where `a` is at `0x1000`:

| Step | What happens | Why |
| --- | --- | --- |
| 1 | `rdi = 0x1000`, `rsi = 2` | System V passes the first two arguments in `rdi` and `rsi`. The pointer arrives as a *copy* of the address (pass-by-value). |
| 2 | The CPU computes `rdi + rsi*4 = 0x1000 + 8 = 0x1008` | The scale `4` in the memory operand is `sizeof(int)`. This is the C rule $\text{addr} + n \cdot \texttt{sizeof}(T)$, built into the addressing hardware. |
| 3 | `mov` loads 4 bytes from `0x1008` into `eax` | This is the dereference `*(a + i)`. The `DWORD` (4-byte) width matches `int`. |
| 4 | `eax = 30` is returned | `eax` is the return register. |

You can split the single `mov` into the two steps C describes, using the `lea` you already know:

```
lea rax, [rdi+rsi*4]    ; rax = a + i   (address only, no memory read)
mov eax, DWORD PTR [rax] ; eax = *(a + i)  (the actual load)
```

`lea` performs the **pointer arithmetic** and `mov` performs the **dereference**. The compiler fuses them into one instruction because the CPU can do both in one step.

**Faded example 1: you finish the computation.**

Now consider `double d[3]` stored at `0x2000`. A `double` is 8 bytes. The scaffold gives you the formula. You fill in the numbers.

> [!question]
>
> 1. What is the address of `d + 2` (the same as `&d[2]`)?
> 2. What is the one-past-the-end address of `d`?
> 3. If `rdi` holds the address of `d` and `rsi` holds an index `i`, what memory operand loads `d[i]`?
>
> Use $\text{addr}(p+n) = \text{addr}(p) + n \cdot \texttt{sizeof}(T)$ with $\texttt{sizeof}(T) = 8$.

> [!check]- Answer & Why
>
> 1. $0\texttt{x}2000 + 2 \cdot 8 = 0\texttt{x}2010$, because 16 decimal is `0x10`.
> 2. $0\texttt{x}2000 + 3 \cdot 8 = 0\texttt{x}2018$, because 24 decimal is `0x18`. The array has 3 elements, so the one-past-the-end address is index 3.
> 3. `[rdi+rsi*8]`. The scale is `sizeof(double)` = 8, which is a legal x86 scale factor (1, 2, 4, or 8).

**Faded example 2: no scaffold.**

> [!question]  
> Given `int b[5]` at `0x3000` and `int *q = b + 2;`:
>
> 1. What address does `q` hold?
> 2. What address is `q + 3`, and is it legal to form that pointer? Is it legal to dereference?
> 3. What address is `q + 4`, and is it legal to form that pointer?

> [!check]- Answer & Why
>
> 1. `q` holds $0\texttt{x}3000 + 2 \cdot 4 = 0\texttt{x}3008$.
> 2. `q + 3` equals `b + 5`, which is $0\texttt{x}3000 + 20 = 0\texttt{x}3014$. That is the **one-past-the-end** address. Forming it is **legal** and you may compare it with other pointers, but dereferencing it is **undefined behavior** because no element lives there.
> 3. `q + 4` equals `b + 6`, which is $0\texttt{x}3018$. Forming a pointer **beyond** one-past-the-end is **already undefined behavior**, even if you never read or write through it.

**The one-past-the-end rule, with its reason.** The standard allows exactly one extra position because loops need a stopping value. You can walk a pointer through every element and stop when it equals `a + n`:

```c
for (int *p = a; p != a + n; p++) { /* use *p */ }
```

The same loop also works when `n` is 0, because `a + 0` equals `a` and the body never runs. Go one step further, to `a + n + 1` or to `a - 1`, and you have left the guaranteed region. The optimizer is then allowed to assume that you never do that, as you saw in the UB unit.

**Tooling note.** Compile with `-fsanitize=address,undefined`. AddressSanitizer reports bad *reads and writes* (for example `a[4]` on a 4-element array reports a `stack-buffer-overflow`). It does not flag a pointer that is merely *formed* out of range. A clean ASan run therefore does not prove that the pointer arithmetic is valid.

**Misconception 1: "`p + 1` adds one byte to the address."**

*Refutation:* in the experiment, `p + 1` landed 4 bytes after `p`. It added `1 * sizeof(int)`. The addition is only one byte for a `char *`, because `sizeof(char)` is 1. If `p + 1` added a single byte, `*(p + 1)` would read a value that straddles two `int` elements, and `a[i]` would not reach the right element.

*Boundary:* the scaling applies to every pointer type. It never applies to a plain integer that merely holds an address, which is why the cast to `char *` above changed the step size.

**Misconception 2: "Arrays and pointers are the same thing."**

They are related through decay, but they are different objects. Run this:

```c
#include <stdio.h>

void inspect(int a[4]) {
    printf("inside callee: sizeof(a) = %zu\n", sizeof(a));
}

int main(void) {
    int a[4] = {10, 20, 30, 40};
    int *p = a;
    printf("sizeof(a) = %zu\n", sizeof(a));
    printf("sizeof(p) = %zu\n", sizeof(p));
    inspect(a);
    return 0;
}
```

Output:

```
sizeof(a) = 16
sizeof(p) = 8
inside callee: sizeof(a) = 8
```

(gcc will also warn that `sizeof` on an array parameter returns the size of a pointer.)

- **In `main`**, `a` is the 16-byte block of four `int`s.
- **`p`** is a separate 8-byte variable that holds an address.
- **In the callee**, the parameter `int a[4]` is secretly `int *a`, and the `4` is ignored. The caller passed a copy of the address (pass-by-value), so the callee has no way to recover the length. Writing `sizeof(a) / sizeof(a[0])` inside a callee silently computes $8/4 = 2$, which is wrong.
- **Assignment** also differs. `p = a + 1;` compiles because `p` is a variable. `a = p;` fails with `assignment to expression with array type`, because an array's address is fixed.

*Boundary:* `sizeof(arr)` gives the true size only where the name still refers to the array (in the function that declared it). Inside a callee, the length must be passed as a separate argument, which is why the gate below takes a pointer *and* a length.

### Exit Check (Production & Transfer)

> [!question]  
> **Causal explanation.** A teammate writes this function and says "the loop bound is computed automatically":
>
> 
>
```c
long long total(int a[]) {
    long long t = 0;
    for (size_t i = 0; i < sizeof(a) / sizeof(a[0]); i++) t += a[i];
    return t;
}
```
>
> They call it with `int data[10]`. How many elements does the loop visit on x86-64, and what two facts from this unit explain it?

> [!check]- Answer & Why  
> It visits **2** elements: $\texttt{sizeof}(a) / \texttt{sizeof}(a[0]) = 8 / 4 = 2$.
>
> 1. **Decay:** when `data` is passed to the function, it decays to a pointer to its first element, and the parameter `int a[]` is really `int *a`.
> 2. **`sizeof` of a pointer:** `sizeof(a)` is therefore the size of a pointer (8 bytes), not of the 40-byte array.
>
> The bug is silent and gives wrong sums with no crash. The fix is to pass the length as a separate argument, since the callee cannot recover it.

> [!question]  
> **Unaided production: write it from a blank file.** In `arrays.c`, write two functions and a `main` that tests them:
>
> - `long long sum_array(int *a, size_t n)` returns the sum of the `n` elements (assume the values are small enough that the sum does not overflow).
> - `void reverse_array(int *a, size_t n)` reverses the `n` elements **in place** (the same array, with no second array).
>
> Requirements: use pointer arithmetic or indexing as you prefer, never touch `a[n]` or form `a - 1`, and make both functions correct for `n = 0`, `n = 1`, and odd and even `n`. Compile with `gcc -Wall -Wextra -g -fsanitize=address,undefined arrays.c -o arrays` and run it. With `{1,2,3,4,5}` you should see a sum of 15 and then the order `5 4 3 2 1`.
>
> Attempt it fully before opening the key.

> [!check]- Answer & Why
>
> 
>
```c
#include <stdio.h>
#include <stddef.h>

long long sum_array(int *a, size_t n) {
    long long total = 0;
    for (int *p = a; p != a + n; p++) {
        total += *p;
    }
    return total;
}

void reverse_array(int *a, size_t n) {
    int *lo = a;
    int *hi = a + n;          /* one-past-the-end: legal to form */
    while (lo < hi) {
        hi--;                 /* step back onto the last unswapped element */
        int tmp = *lo;
        *lo = *hi;
        *hi = tmp;
        lo++;
    }
}

int main(void) {
    int a[5] = {1, 2, 3, 4, 5};
    printf("sum = %lld\n", sum_array(a, 5));
    reverse_array(a, 5);
    for (size_t i = 0; i < 5; i++) printf("%d ", a[i]);
    printf("\n");
    reverse_array(a, 0);      /* must do nothing, safely */
    return 0;
}
```
>
> **Why this is correct:**
>
> - **`sum_array`** uses `a + n` as a stopping value, never dereferenced. With `n = 0` the loop body never runs.
> - **`reverse_array`** starts `hi` at one-past-the-end and decrements *before* using it, so `hi` never goes below `a`. When `n = 0`, `lo < hi` is false immediately and no pointer outside the valid range is formed. For odd `n`, the middle element swaps with itself, which is harmless.
> - **The common trap:** writing `int *hi = a + n - 1;` is undefined behavior when `n = 0`, because `(a + 0) - 1` forms `a - 1`, a pointer before the array. The index version `a[n - 1]` is worse: `n - 1` wraps around in unsigned arithmetic (defined) to a huge number, and then the access is far out of bounds.
> - **The shared cause** of both bugs is a length of zero. Always test that case.

### Retention Anchors

**Core primitives**

- `T *p`: `p + n` means address of `p` plus $n \cdot \texttt{sizeof}(T)$. Pointer subtraction divides by `sizeof(T)` and counts elements.
- Array decay: in most expressions, an array's name becomes a pointer to its first element.
- `a[i]` is defined as `*(a + i)`. In x86-64 it compiles to `[base + index*scale]`, where the scale is `sizeof` of the element.
- `lea` computes the address `a + i` (no memory read), and `mov` from that address performs the dereference.

**Causal edges**

- Pointer type sets step size, so a `char *` steps 1 byte and an `int *` steps 4.
- Decay copies the address into a pointer parameter, so the callee loses the length. The length must be passed separately.
- One-past-the-end exists so that loops have a stopping value. That is why `p != a + n` works for any `n`, including 0.

**Boundary conditions**

- An array and a pointer are different objects. `sizeof(arr)` is the true array size only where the name has not decayed (not inside a callee).
- `a + n` may be formed and compared but never dereferenced. Forming `a + n + 1` or `a - 1` is already undefined behavior, even without a read or write.
- ASan catches out-of-bounds *accesses*, not merely out-of-range pointers, so a clean run is not proof of valid arithmetic.
- Always test `n = 0`. That is where `a + n - 1` and `n - 1` go wrong.

**Next unit (ch03.it03):** functions that must hand results back through their arguments, plus `const` and `NULL`.
