## Out-Parameters, const, and NULL

### Advance Organizer

**Where you are.** In ch03.it01 you learned that a pointer is a typed address, and that `&` produces an address while `*` follows one. In ch03.it02 you learned that pointer arithmetic moves in steps of `sizeof` the pointed-to type, and that array access is valid only inside the array or at its one-past-the-end address. In ch02.it01 you saw that C copies every argument into the function's own parameter, which is why a naive `swap(int a, int b)` swaps nothing.

**The problem this unit solves.** A C function can `return` only one value, and it cannot change its caller's variables. Real functions often need to report both *a result* and *whether it worked*. Pointers can carry that second channel, but they also add a new way to fail: a pointer that holds no usable address. Three tools address this:

| Term | Plain meaning |
| --- | --- |
| **Out-parameter** | A pointer parameter the *caller* fills with the address of one of its own variables, so the *callee* can write a result there |
| **`const` on a pointer** | A promise, checked by the compiler, that this function will not write through that pointer |
| **`NULL` check** | A test for the one special pointer value that means "points at no object" |

*Vocabulary:* the **caller** is the function making a call, and the **callee** is the function being called. A **contract** is the written-down list of what the caller must supply and what the callee guarantees.

**By the end** you will write, from a blank file, a function that returns an error code, delivers its result through an out-parameter, and validates every pointer it receives.

### Entry Prediction

> [!question] Entry Prediction  
> Predict the output and say *what was copied* into `p`:
>
> 
>
```c
#include <stdio.h>

void set_to_ten(int *p) { *p = 10; }

int main(void) {
    int n = 1;
    set_to_ten(&n);
    printf("%d\n", n);
    return 0;
}
```

> [!check]- Answer & Why  
> It prints `10`. The rule from ch02.it01 still holds: C copies every argument. The argument here is `&n`, which is the *address* of `n`. That address is copied into `p`. The copy of the address is a separate variable, but it holds the same address, so `*p` names the same storage as `n`. The callee never gets `n` itself, only a way to find it.

### Concrete-to-Abstract Model

**Concrete case: a slip of paper.** Imagine you write your home address on a slip of paper and hand it to a friend. The friend now has a *copy* of the address, and changing the slip does nothing to your house. But the friend can walk to the address and rearrange your furniture. That is exactly what `set_to_ten(&n)` does.

**Representational view.** Addresses are simplified here. Real stack addresses are large numbers such as `0x7ffc...`, and only the relationships matter.

| Location | Variable | Frame | Contents before `*p = 10` | After |
| --- | --- | --- | --- | --- |
| `0x1000` | `n` | `main` | `1` | `10` |
| `0x0FF8` | `p` | `set_to_ten` | `0x1000` | `0x1000` |

Notice that `p` is a variable too (ch03.it01: a pointer occupies memory), and on x86-64 it holds an 8-byte address.

**Abstract rule (invariant):**

> Every argument is copied. A pointer argument copies an *address*, not the target. The callee writes through its copy of the address into the caller's variable.

**Three declarations, three kinds of access:**

| Parameter | Callee may | Caller must supply |
| --- | --- | --- |
| `int n` | read or change its own copy | any int value |
| `const int *p` | read `*p`, never write it | address of a live int, or of an array element range |
| `int *out` | write `*out` | address of a live int variable |

A function's signature therefore shows the direction of data flow: `const` pointers carry data *in*, plain pointers may carry data *out*.

**Reading `const`.** Read the declaration right to left:

| Declaration | Read as | Can write `*p`? | Can repoint `p`? |
| --- | --- | --- | --- |
| `int *p` | p is a pointer to int | yes | yes |
| `const int *p` | p is a pointer to const int | **no** | yes |
| `int *const p` | p is a const pointer to int | yes | **no** |

This unit uses only the middle form. Writing through it is a compile-time error:

```c
void bad(const int *p) { *p = 5; }   /* error: assignment of read-only location '*p' */
```

**`NULL`.** `NULL` (from `<stddef.h>`, also visible through `<stdio.h>`) is the pointer value meaning "points at no object". You test it with `p == NULL`. Dereferencing it is **undefined behavior** (ch02). On typical Linux x86-64 the usual result is a *segmentation fault*, meaning the OS stops your program for touching memory it may not touch. The language does not promise a crash, though. Because the optimizer assumes UB never happens, GCC may even delete a later `if (p == NULL)` check that follows a dereference of `p`. So the check must come *before* the dereference.

### Worked -> Faded Practice + Misconception Repair

**Worked Example: fixing the failed swap from ch02.it01.**

```c
#include <stdio.h>

void swap(int *a, int *b) {
    int tmp = *a;
    *a = *b;
    *b = tmp;
}

int main(void) {
    int x = 3, y = 8;
    swap(&x, &y);
    printf("x=%d y=%d\n", x, y);
    return 0;
}
```

**Changes from the broken version.** The parameters changed from `int a, int b` to `int *a, int *b`. The call changed from `swap(x, y)` to `swap(&x, &y)`. Each use of `a` and `b` in the body became `*a` and `*b`.

**Trace of both stack frames**, shown just after `int tmp = *a;` executes:

```mermaid
flowchart LR
  subgraph MAIN["main frame"]
    X["x at 0x1000 holds 3"]
    Y["y at 0x1004 holds 8"]
  end
  subgraph SWAP["swap frame"]
    A["a holds 0x1000"]
    B["b holds 0x1004"]
    T["tmp holds 3"]
  end
  A -->|"points to"| X
  B -->|"points to"| Y
```

Step-by-step state, with causal rationale:

| Step | Line | `a` | `b` | `tmp` | `x` | `y` | Why |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | call `swap(&x,&y)` | `0x1000` | `0x1004` | uninitialized | 3 | 8 | `&x` and `&y` are evaluated in `main`, and their values are *copied* into `a` and `b` |
| 1 | `tmp = *a` | same | same | 3 | 3 | 8 | `*a` follows `0x1000` to `x` and reads 3 |
| 2 | `*a = *b` | same | same | 3 | **8** | 8 | read `y` through `b`, write `x` through `a` |
| 3 | `*b = tmp` | same | same | 3 | 8 | **3** | `tmp` held the original `x`, so it is saved before being overwritten |
| 4 | return | gone | gone | gone | 8 | 3 | the callee's frame ends, but the writes went to `main`'s variables and persist |

Output: `x=8 y=3`. The swap now works because pass-by-value was never bypassed. `swap` receives copies of the addresses, and those copies reach `main`'s variables.

**Faded Example: build `divmod`.** The contract is: return `0` on success and `-1` on failure (the same "0 means success" convention as shell exit status `$?`). On success `*quot = num / den` and `*rem = num % den`. On failure *neither output is modified*. The UB guard from ch02's division edge cases is already filled in.

> [!question] Faded Step: fill in blanks 1 to 4
>
> 
>
```c
#include <limits.h>

int divmod(int num, int den, int *quot, int *rem) {
    if (/* 1: reject a NULL output pointer */) {
        return -1;
    }
    if (den == 0 || (num == INT_MIN && den == -1)) {
        return -1;
    }
    *quot = /* 2 */;
    *rem  = /* 3 */;
    return /* 4 */;
}
```
>
> Then predict what `q` and `r` hold after `divmod(17, 5, &q, &r)`, and why blank 1 must run before any write.

> [!check]- Answer & Why
>
> 1. `quot == NULL || rem == NULL`
> 2. `num / den`
> 3. `num % den`
> 4. `0`
>
> After `divmod(17, 5, &q, &r)`, `q` is `3` and `r` is `2`.
>
> Both pointers are validated before either is written, so a failing call never leaves half-written results. The `||` short-circuits, but that does not matter here because both checks compare pointers and neither dereferences. The second guard covers `den == 0` and `INT_MIN / -1`, which are both UB. `INT_MIN % -1` is also UB, so the same guard protects line 3.

**Misconception Repair 1: "A non-NULL pointer is safe to dereference."**

> [!question] Predict
>
> 
>
```c
int a[3] = {1, 2, 3};
int *p = a + 3;          /* one past the end: legal to form (ch03.it02) */
if (p != NULL) {
    *p = 9;
}
```
>
> Does the check protect the write? What would `gcc -fsanitize=address` report?

> [!check]- Answer & Why  
> The check passes because `a + 3` is a real, non-zero address, and then `*p = 9` writes past the end of the array, which is UB. ASan reports a `stack-buffer-overflow`. `p != NULL` proves only that `p` is not the null pointer value. It says nothing about whether the address refers to a live object of the right type, within bounds. An uninitialized pointer holding random bits fails the same way.
>
> **Boundary:** a NULL check catches *only* NULL. Other ways pointers become invalid appear in later units. For now, the rest of the pointer's validity is part of the caller's side of the contract.

**Misconception Repair 2: "`const` makes the pointed-to data immutable in memory."**

> [!question] Predict
>
> 
>
```c
int x = 5;
const int *p = &x;
x = 6;
printf("%d\n", *p);
```
>
> Does it compile? What prints? Is `int *q = &x; *q = 7;` allowed afterward?

> [!check]- Answer & Why  
> It compiles and prints `6`. The `q` assignment is also legal. `const int *p` restricts only the *access path* `*p`: you cannot write through that pointer. The variable `x` is still an ordinary `int`, so it can be changed by its own name or by any non-const pointer to it. In a function, `const` is therefore a promise about what *this function* will do, enforced by the compiler.
>
> **Boundary:** casting `const` away to write through a pointer compiles but is only safe if the object was not itself *defined* `const`. Modifying an object defined `const` is UB. Do not cast away `const` in this course.

### Exit Check (Production & Transfer)

> [!question] Q1: Causal explanation  
> A teammate says: "I added `if (out == NULL) return -1;` at the top, so my function can never write to a bad address." Give one concrete caller mistake that passes the check and still causes UB, and say what the check *does* guarantee.

> [!check]- Answer & Why  
> The caller could pass `out = &arr[n]`, the one-past-the-end address of an array, or an uninitialized pointer. Both are non-NULL, so the check passes and the write is UB. The check guarantees only that `out` is not the null pointer value, which prevents the null-dereference case and nothing else. The function's contract must still state what a valid address is.

> [!question] Q2: Unaided production (write from a blank file)  
> Write `array_max` and a `main` that tests it, with no template. Requirements:
>
> - Signature: `int array_max(const int *arr, int n, int *out_max)`
> - Return `0` on success. Return `-1` if `arr` is NULL, `out_max` is NULL, or `n < 1`.
> - On success `*out_max` holds the largest element. On failure `*out_max` is left unchanged.
> - `main` calls it on `{4, 9, 2}` and prints the result. It also calls it with a NULL array and confirms the failure code, and it returns `1` on any unexpected outcome (check with `echo $?`).
> - Compile with `gcc -Wall -Wextra -fsanitize=address,undefined` and fix every warning.

> [!check]- Answer & Why
>
> 
>
```c
#include <stdio.h>

int array_max(const int *arr, int n, int *out_max) {
    if (arr == NULL || out_max == NULL || n < 1) {
        return -1;
    }
    int best = arr[0];
    for (int i = 1; i < n; i++) {
        if (arr[i] > best) {
            best = arr[i];
        }
    }
    *out_max = best;
    return 0;
}

int main(void) {
    int data[] = {4, 9, 2};
    int m = 0;
    if (array_max(data, 3, &m) != 0) {
        return 1;
    }
    printf("max=%d\n", m);
    if (array_max(NULL, 3, &m) != -1) {
        return 1;
    }
    return 0;
}
```
>
> Why each piece is there:
>
> - `const int *arr` marks the array as input-only, and `int *out_max` marks the out-parameter.
> - The validation runs before any read of `arr[0]` or any write to `*out_max`. `n < 1` also protects `arr[0]` from reading an empty range.
> - `best` is a local, so `*out_max` is written exactly once, at the end, and stays untouched on failure.
>
> **Boundary:** the function trusts `n`. If `n` exceeds the real array length, it reads out of bounds, and no check inside the function can detect that. ASan would catch it at run time.

> [!question] Q3: Transfer (find the defects)
>
> 
>
```c
int min_of(int *arr, int n, int *out) {
    *out = arr[0];
    for (int i = 1; i < n; i++)
        if (arr[i] < *out) *out = arr[i];
    return 0;
}
```
>
> List every contract or safety defect and give the corrected signature.

> [!check]- Answer & Why
>
> 1. `arr` is only read, so it should be `const int *arr`. This lets the compiler catch an accidental write and tells callers the array is safe to pass.
> 2. There are no NULL checks on `arr` or `out`, so either can make the first line dereference NULL.
> 3. There is no `n >= 1` check, so for `n == 0` the line `arr[0]` reads an element that does not exist.
> 4. `*out` is written before validation is complete, and it is overwritten repeatedly, so a caller sees a partial result if something goes wrong. A local `best` written once at the end fixes this.
> 5. It always returns `0`, so a caller cannot detect failure.
>
> Corrected signature: `int min_of(const int *arr, int n, int *out)`.

### Retention Anchors

**Core primitives**

- **Out-parameter:** a pointer to a caller-owned variable that the callee writes through to deliver a result.
- **`const T *p`:** the compiler rejects writes through `p`. The object itself may still change by other names.
- **`NULL`:** a pointer value meaning "no object". Dereferencing it is UB.

**Causal edges**

- C copies every argument, so passing `&x` copies the *address*, and writing through the copy reaches `x`.
- A function has one return value, so returning a status code and delivering the result through an out-parameter provides both channels.
- Validating all pointers *before* any write gives you the contract "failure leaves outputs unchanged".
- Because the optimizer assumes UB never happens, a NULL check placed *after* a dereference may be removed.

**Boundary conditions**

- A NULL check catches only NULL. It cannot catch an address that is out of bounds or holds garbage.
- `const` is a compile-time promise about one access path. It does not make memory read-only.
- Casting away `const` to modify a `const`-defined object is UB.
- A function cannot verify that `n` matches the real array length. That remains the caller's side of the contract.

**Next Steps**

- Re-do the Q2 exercise with `array_min`, `array_sum`, and a function that returns *two* values through two out-parameters.
- Run each of your programs under `-fsanitize=address,undefined` and deliberately pass `a + n` to see what NULL checks do not catch.

**Related Topics**

- ch02.it01 Scope, Storage Duration, and Pass-by-Value
- ch03.it01 Pointers as Typed Addresses
- ch03.it02 Pointer Arithmetic, Arrays, and Bounds
- ch03.it04 (next): C Strings and Buffer Discipline
