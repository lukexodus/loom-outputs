## Pointer Arrays, Pointer-to-Pointer, and Function Pointers

### Advance Organizer

**Where you are.** In Chapter 3 you learned that a pointer is a typed address. `int *` holds the address of an `int`, `char *` holds the address of a `char`, and adding 1 moves by `sizeof` the pointed-to type. A pointer variable also occupies memory of its own (8 bytes on x86-64).

**Refresher on the direct prerequisite (ch03.it03).** An out-parameter is a pointer argument that lets a function write into the caller's variable, and `const` marks what the function promises not to change.

**The problem this unit solves.** You have been typing `int main(int argc, char **argv)` without being able to read the `**`. Three situations need new tools:

1. **Keeping a list of strings.** A string is already a pointer (`char *`), so a list of strings is an *array whose elements are pointers*.
2. **Letting a function change a pointer.** If a function must update a `char *` variable the way an out-parameter updates an `int`, it needs the address *of the pointer*, a **pointer-to-pointer**.
3. **Choosing code to run later.** A sorting routine cannot know how you want your data ordered. You hand it the address of *your* comparison function. This is a **function pointer**, and the function it points to is called a **callback** (code you hand over so other code can call it back).

One helper term appears inline: `void *` is an address with its element type erased. It can hold any object's address but cannot be dereferenced until you convert it back to a real pointer type.

> [!question] Entry Prediction  
> Consider this declaration on x86-64 Linux:
>
> 
>
```c
const char *names[3] = { "ant", "bee", "cat" };
```
>
> (a) What is `sizeof names`? (b) What is the type of `names[1]`, and what is the type of `names[1][0]`? Commit to answers and a one-sentence reason before opening the key.

> [!check]- Answer & Why  
> (a) **24.** `names` is an array of 3 *pointers*, and each pointer is 8 bytes. The letters are not stored inside the array, so you do not get 3 × 4 = 12 or 9. (b) `names[1]` is a `const char *` (the address of the `b` in `"bee"`). `names[1][0]` is a `const char` (the letter `'b'`). Indexing peels off exactly one level of pointer each time.

### Concrete-to-Abstract Model

#### Concrete case 1: an array whose elements are pointers

In `names`, each of the three 8-byte slots holds the address of the first character of a string. The string bytes live elsewhere, in read-only storage (which is why the element type is `const char *`). Compare that with a 2D character array:

| Declaration | `sizeof` | Where the letters live |
| --- | --- | --- |
| `const char *names[3]` | 24 | Elsewhere. The array holds only addresses. |
| `char grid[3][4]` | 12 | Inside the array itself, 4 bytes per row. |

Now run a program as `./show alpha beta`. The operating system builds an `argv` array the same way as `names`. The diagram below is the **representational** step, a picture of exactly that memory.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 240" role="img" font-family="monospace" font-size="13">  
<title>(svg_diagram) argv as an array of char pointers, each pointing at a NUL-terminated string</title>  
<text x="245" y="18" text-anchor="middle" fill="currentColor">array of 4 char * (4 x 8 = 32 bytes)</text>  
<text x="535" y="18" text-anchor="middle" fill="currentColor">char arrays ending in \0</text>  
<rect x="10" y="105" width="100" height="44" fill="none" stroke="currentColor" />  
<text x="60" y="124" text-anchor="middle" fill="currentColor">argv</text>  
<text x="60" y="141" text-anchor="middle" font-size="11" fill="currentColor">(char **)</text>  
<line x1="110" y1="127" x2="178" y2="52" stroke="currentColor" marker-end="url(#ah)" />  
<rect x="180" y="30" width="130" height="36" fill="none" stroke="currentColor" />  
<text x="188" y="52" font-size="11" fill="currentColor">+0</text>  
<text x="250" y="52" text-anchor="middle" fill="currentColor">argv[0]</text>  
<rect x="180" y="80" width="130" height="36" fill="none" stroke="currentColor" />  
<text x="188" y="102" font-size="11" fill="currentColor">+8</text>  
<text x="250" y="102" text-anchor="middle" fill="currentColor">argv[1]</text>  
<rect x="180" y="130" width="130" height="36" fill="none" stroke="currentColor" />  
<text x="188" y="152" font-size="11" fill="currentColor">+16</text>  
<text x="250" y="152" text-anchor="middle" fill="currentColor">argv[2]</text>  
<rect x="180" y="180" width="130" height="36" fill="none" stroke="currentColor" />  
<text x="188" y="202" font-size="11" fill="currentColor">+24</text>  
<text x="255" y="202" text-anchor="middle" fill="currentColor">argv[3]=NULL</text>  
<text x="325" y="202" fill="currentColor">end marker, no string</text>  
<line x1="310" y1="48" x2="438" y2="48" stroke="currentColor" marker-end="url(#ah)" />  
<line x1="310" y1="98" x2="438" y2="98" stroke="currentColor" marker-end="url(#ah)" />  
<line x1="310" y1="148" x2="438" y2="148" stroke="currentColor" marker-end="url(#ah)" />  
<rect x="440" y="30" width="190" height="36" fill="none" stroke="currentColor" />  
<text x="535" y="52" text-anchor="middle" fill="currentColor">"./show\0"</text>  
<rect x="440" y="80" width="190" height="36" fill="none" stroke="currentColor" />  
<text x="535" y="102" text-anchor="middle" fill="currentColor">"alpha\0"</text>  
<rect x="440" y="130" width="190" height="36" fill="none" stroke="currentColor" />  
<text x="535" y="152" text-anchor="middle" fill="currentColor">"beta\0"</text>  
</svg>

Here `argc` is 3. The C standard guarantees one extra slot, `argv[argc]`, that holds `NULL`, so a loop can also stop on `NULL`.

#### From picture to rule

| Expression | Type | Meaning |
| --- | --- | --- |
| `argv` | `char **` | Address of slot 0 (a pointer to a `char *`) |
| `argv + 1` | `char **` | Address of slot 1. It moves 8 bytes because the pointee `char *` is 8 bytes. |
| `argv[1]` (same as `*(argv + 1)`) | `char *` | Address of the `a` in `"alpha"` |
| `argv[1][0]` (same as `*argv[1]`) | `char` | `'a'` |
| `argv[argc]` | `char *` | `NULL` |

Why is `argv` a `char **`? Array-to-pointer decay (ch03.it01) turns an array into the address of its first element. The first element is a `char *`, so the decayed type is `char **`. That is why `char *argv[]` and `char **argv` mean the same thing in a parameter list.

**Invariant:** each `*` in a type is one hop to follow. A `T **` points at a slot that holds a `T *`, and that pointer points at a `T`.

#### Concrete case 2: a function that changes a pointer

This has the same shape as your `int *out` out-parameter. Replace `int` with `const char *` and the parameter becomes `const char **`.

```c
static void skip_letters(const char **cursor)
{
    while (**cursor != '\0' && **cursor != ' ') {
        (*cursor)++;          /* advance the CALLER's pointer */
    }
}

int main(void)
{
    const char *p = "hello world";
    skip_letters(&p);         /* &p is a const char ** */
    printf("[%s]\n", p);      /* prints [ world] */
    return 0;
}
```

| Expression inside `skip_letters` | Type | Value on entry |
| --- | --- | --- |
| `cursor` | `const char **` | Address of `main`'s variable `p` |
| `*cursor` | `const char *` | The pointer `p` itself (points at `h`) |
| `**cursor` | `const char` | `'h'` |

`(*cursor)++` follows one hop to reach `p`, then moves `p` forward one `char`. Notice what `cursor` points at: an ordinary local variable of `main`. No special memory is involved.

#### Concrete case 3: a variable that holds a function's address

Compiled functions are machine instructions sitting in memory, so each has an address. This is the same thing the `call` instruction (ch01.it03) jumps to, after pushing the return address. C lets you keep that address in a variable:

```c
static int add(int a, int b) { return a + b; }

int (*op)(int, int) = add;    /* op holds add's address */
int r = op(6, 3);             /* r == 9 */
```

A function's name in an expression becomes its address, just as an array's name decays to its first element's address. So `add` and `&add` are the same address, and `add` (no parentheses) is the address while `add(6, 3)` is a call. Typical `gcc -O0 -S -masm=intel` output for `op(6, 3)` looks like this (registers and offsets vary):

```nasm
mov     esi, 3                    ; 2nd argument (System V)
mov     edi, 6                    ; 1st argument
mov     rax, QWORD PTR [rbp-8]    ; load the address stored in variable op
call    rax                       ; call to an address held in a register
mov     DWORD PTR [rbp-12], eax   ; return value arrives in eax
```

A direct call is `call add`, with the target fixed at link time. A call through a function pointer is `call rax`, with the target chosen at run time. Everything else, including argument registers and the return value, is unchanged.

#### Reading a function-pointer declaration

Do not read it left to right. Find the **name**, then read outward: parentheses first, then what binds to the name on the right (`(...)` means function, `[...]` means array), then the left.

| Declaration | Read from the name outward |
| --- | --- |
| `int (*op)(int, int)` | `op` is a pointer to a function taking `(int, int)` and returning `int` |
| `int *op(int, int)` | `op` is a function taking `(int, int)` and returning `int *` |
| `int (*table[3])(int, int)` | `table` is an array of 3 pointers to such functions |

To avoid these puzzles, name the type once with `typedef`:

```c
typedef int (*binop)(int, int);   /* binop = pointer to int(int, int) */
binop table[3];                   /* array of 3 function pointers */
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example: sorting strings with a callback

Goal: sort `{"cat", "ant", "bee"}` with the C library's `qsort`. Its prototype is below, and the last parameter is a function pointer. Decode it with the outward rule: `compar` is a pointer to a function that takes two `const void *` and returns `int`.

```c
void qsort(void *base, size_t nmemb, size_t size,
           int (*compar)(const void *, const void *));
```

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static int cmp_str(const void *pa, const void *pb)
{
    const char *const *a = pa;     /* re-type: address of a slot */
    const char *const *b = pb;
    return strcmp(*a, *b);         /* *a is the slot's char *  */
}

int main(void)
{
    const char *names[3] = { "cat", "ant", "bee" };
    size_t count = sizeof names / sizeof names[0];   /* 24 / 8 = 3 */

    qsort(names, count, sizeof names[0], cmp_str);

    for (size_t i = 0; i < count; i++) {
        printf("%s\n", names[i]);
    }
    return 0;
}
```

Compile and run: `gcc -Wall -Wextra -fsanitize=address,undefined -o sortdemo sortdemo.c && ./sortdemo`. Output is `ant`, `bee`, `cat`.

**Why each line is written this way:**

1. `qsort` is library code written long before your program. It cannot know your element type, so it receives only a base address (`void *`), an element count, and an element size in bytes. It can move elements by swapping `size` bytes, but it cannot order them. For ordering it calls your function.
2. Each element here is a `const char *`. `qsort` passes the *address of the slot*, so each argument is a `const char **` in disguise.
3. `const char *const *a = pa;` is the re-typing step. Read it outward: `a` points to a slot, the slot is a constant pointer, and the characters it points at are constant. The comparator promises to modify nothing.
4. `*a` follows one hop to reach the slot's `const char *`. `strcmp` (from `<string.h>`) compares two NUL-terminated strings and returns negative, zero, or positive.
5. `cmp_str` has **no parentheses** in the `qsort` call. With parentheses you would call it and pass its result. Without them you pass its address.
6. `sizeof names / sizeof names[0]` gives 3 only because `names` is a real array in this scope. Inside a function that received it as a parameter, `names` has decayed to a pointer, and the same expression gives `8 / 8 = 1`.

```mermaid
sequenceDiagram
    participant M as main
    participant Q as qsort (library code)
    participant C as cmp_str (your code)
    M->>Q: base, count, element size, and the address of cmp_str
    Q->>C: call through the pointer with two slot addresses
    C-->>Q: negative, zero, or positive
    Q->>Q: swap the two 8-byte slots if out of order
    Q-->>M: return, array now sorted
```

**One possible trace.** The addresses are illustrative, and a real library may compare in a different order, since the order of comparisons is unspecified:

| Step | `a` points at | `b` points at | `*a`, `*b` | `strcmp` | Action | Array after |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | slot 0 (`0x...1000`) | slot 1 (`0x...1008`) | `"cat"`, `"ant"` | positive | swap | `ant, cat, bee` |
| 2 | slot 1 | slot 2 (`0x...1010`) | `"cat"`, `"bee"` | positive | swap | `ant, bee, cat` |
| 3 | slot 0 | slot 1 | `"ant"`, `"bee"` | negative | keep | `ant, bee, cat` |

The swaps exchange **pointers**. The string bytes never move.

#### Faded step 1: a comparator for `int`

> [!question] Faded Step 1 — complete the comparator  
> Sort an `int` array ascending. Fill the blank **without subtracting** the two values.
>
> 
>
```c
static int cmp_int(const void *pa, const void *pb)
{
    const int *a = pa;
    const int *b = pb;
    return ____;     /* negative if *a < *b, 0 if equal, positive if *a > *b */
}
```
>
> Also: why does this comparator need one `*` where `cmp_str` needed two?

> [!check]- Answer & Why  
> `return (*a > *b) - (*a < *b);` Each comparison yields 1 or 0, so the result is -1, 0, or 1. The tempting `return *a - *b;` can overflow (for example `INT_MIN` minus 1), and signed overflow is undefined behavior (ch02), so the optimizer may assume it never happens. On the second question: `qsort` always passes the *address of an element*. For `int` elements that address is an `int *`, which is one hop to the value. For `const char *` elements it is a `const char **`, which is one hop to the string pointer and a second hop to a character. The number of stars follows the element type.

#### Faded step 2: a dispatch table

> [!question] Faded Step 2 — complete the table of operations
>
> 
>
```c
typedef int (*binop)(int, int);
static int add(int a, int b) { return a + b; }
static int sub(int a, int b) { return a - b; }
static int mul(int a, int b) { return a * b; }

int main(void)
{
    binop table[3] = { ____, ____, ____ };
    const char *label[3] = { "add", "sub", "mul" };
    for (size_t i = 0; i < ____; i++) {
        printf("%s(12, 5) = %d\n", label[i], ____);
    }
    return 0;
}
```
>
> Fill the blanks and predict the three output lines.

> [!check]- Answer & Why  
> Blanks in order: `add, sub, mul`; `sizeof table / sizeof table[0]` (or 3); `table[i](12, 5)`. Output: `add(12, 5) = 17`, `sub(12, 5) = 7`, `mul(12, 5) = 60`. In the initializer, the bare names decay to function addresses, which is why there are no parentheses. `table[i]` is a `binop` (an address), and appending `(12, 5)` calls through it. `(*table[i])(12, 5)` is equivalent. The loop bound must stop at index 2, because index 3 would be one past the end of the array (ch03.it01) and reading it is out of bounds.

#### Misconception repair

**Misconception 1: "Function pointer declarations read left to right like ordinary types."**  
Left to right, `int (*op)(int, int)` looks like "int, pointer, op, ...", and `int *op(int, int)` looks nearly identical. They are different types. The second declares a *function* returning `int *`. The parentheses around `*op` are what make `op` a pointer first. The fix is the outward rule from the table above. When a declaration gets hard, use a `typedef` such as `binop` and read the name instead.

**Misconception 2: "A pointer-to-pointer must point at specially allocated memory."**  
A `T **` points at *any object that holds a `T *`*. You have already used three kinds: `&p` in `skip_letters` (a local variable), `&names[1]` handed to `cmp_str` (an array element), and `argv` (the OS's array of pointers). No allocation call is involved in any of them. (How memory is obtained at run time is a separate topic for a later chapter.)

#### Boundary conditions

A function pointer's type must match the called function's signature **exactly**. Suppose you "helpfully" write a comparator with the types you really want:

```c
static int bad(const char **a, const char **b) { return strcmp(*a, *b); }
qsort(names, 3, sizeof names[0], bad);   /* mismatched function type */
```

gcc 14 and later reject this by default, and older versions warn. A cast such as `(int (*)(const void *, const void *)) bad` silences the compiler but not the problem. Calling a function through a pointer of a different function type is **undefined behavior**. It may still appear to work on x86-64, because both versions receive two addresses in `rdi` and `rsi`. That is luck, not a guarantee, and it is the "optimizer assumes UB never happens" rule from earlier chapters. Calling a `NULL` function pointer is undefined behavior as well, and in practice crashes.

### Exit Check (Production & Transfer)

> [!question] Exit 1 — causal explanation  
> In `cmp_str`, a teammate replaces the body with `return strcmp(pa, pb);`. It compiles with no warning. Explain what bytes `strcmp` actually compares, and why the result is wrong or undefined.

> [!check]- Answer & Why  
> `pa` and `pb` are slot addresses, not string addresses. `void *` converts to `const char *` silently, so the compiler sees nothing wrong. `strcmp` then treats the *8 bytes of the pointer slot itself* as characters and keeps reading until it finds a zero byte. Those bytes are an address, not text, and the first zero byte may lie beyond the 24-byte array, so this can read out of bounds (undefined behavior; AddressSanitizer may report it). The missing hop is `*a`, which follows the slot to the real string. The cause is that `qsort` passes the address of each element, and for pointer elements that address is a pointer-to-pointer.

> [!question] Exit 2 — trace  
> A program is run as `./prog x yy zzz`. Give `argc`, then the value or type of each: `argv[2]`, `argv[2][1]`, `*argv[1]`, `*(argv + 3)`, `argv[4]`. Assume the usual x86-64 sizes.

> [!check]- Answer & Why  
> `argc` is 4 (the program name counts). `argv[2]` is a `char *` pointing at `"yy"`. `argv[2][1]` is the `char` `'y'` (index 1 of `"yy"`). `*argv[1]` is `'x'`, because `[]` binds tighter than `*`, so it is `*(argv[1])`, the first char of `"x"`. `*(argv + 3)` is the same as `argv[3]`, a `char *` pointing at `"zzz"`. `argv[4]` is `NULL`, because `argv[argc]` is the guaranteed end marker. `argv + 3` moves 24 bytes, since each slot is an 8-byte `char *`.

> [!question] Exit 3 — unaided gate (write from a blank file)  
> Without looking back, write `gate.c` containing:
>
> 1. A `typedef` for a pointer to a function taking two `int` and returning `int`, plus three functions `add`, `sub`, `mul`.
> 2. A three-element table of those function pointers, and a loop that prints each operation's result on `(12, 5)` by calling through the table.
> 3. An array of five `const char *` strings (`"pear"`, `"apple"`, `"fig"`, `"cherry"`, `"banana"`), sorted alphabetically with `qsort` and your own comparator, then printed.
>
> Compile with `gcc -Wall -Wextra -fsanitize=address,undefined -o gate gate.c`. The program must produce zero warnings and zero sanitizer reports. Then compare with the key.

> [!check]- Answer & Why
>
> 
>
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef int (*binop)(int, int);

static int add(int a, int b) { return a + b; }
static int sub(int a, int b) { return a - b; }
static int mul(int a, int b) { return a * b; }

static int cmp_str(const void *pa, const void *pb)
{
    const char *const *a = pa;
    const char *const *b = pb;
    return strcmp(*a, *b);
}

int main(void)
{
    binop table[3] = { add, sub, mul };
    const char *label[3] = { "add", "sub", "mul" };
    for (size_t i = 0; i < sizeof table / sizeof table[0]; i++) {
        printf("%s(12, 5) = %d\n", label[i], table[i](12, 5));
    }

    const char *words[] = { "pear", "apple", "fig", "cherry", "banana" };
    size_t n = sizeof words / sizeof words[0];
    qsort(words, n, sizeof words[0], cmp_str);
    for (size_t i = 0; i < n; i++) {
        printf("%s\n", words[i]);
    }
    return 0;
}
```
>
> Expected output: the three arithmetic lines (17, 7, 60), then `apple`, `banana`, `cherry`, `fig`, `pear`. Self-check against the causal edges. The comparator takes `const void *` because that is the exact type `qsort` expects. It re-types each argument as the address of a slot and dereferences once before calling `strcmp`. The table holds bare function names (addresses), and the call is `table[i](12, 5)`. The element count comes from `sizeof` on a true array, not on a decayed pointer. If you had changed the comparator's parameter types, gcc would have flagged the mismatch, and forcing it with a cast would be undefined behavior.

### Retention Anchors

**Core primitives**

- An array of pointers (`const char *names[3]`) stores addresses, 8 bytes each. The data lives elsewhere.
- A pointer-to-pointer (`T **`) points at any object that holds a `T *`. `argv` is a `char **` that points at slot 0 of an array of `char *`, and `argv[argc]` is `NULL`.
- A function pointer (`int (*op)(int, int)`) holds a function's address. A function's name in an expression means that address, and `op(6, 3)` is a call through it.
- A callback is a function whose address you hand to other code (`qsort`) so that code can call it.
- `void *` is an address with its element type erased. Re-type it before dereferencing.

**Causal edges**

- Array decays to a pointer to its first element, so an array of `char *` decays to `char **`, which is why `argv` has that type.
- An out-parameter for type `T` is `T *`. For `T = const char *` it becomes `const char **`, so a function can change the caller's pointer.
- `qsort` passes the address of each element to your comparator, so the number of `*` in its arguments is one more than the element's own pointer depth.
- A call through a function pointer compiles to `call reg`, while a direct call is `call label`. The target is chosen at run time, but the register convention is the same.
- `a - b` in a comparator can overflow, and signed overflow is UB. Use `(a > b) - (a < b)`.

**Boundary conditions**

- Read function-pointer declarations from the name outward, not left to right. Use a `typedef` when the declaration gets dense.
- A function pointer's type must match the called function's signature exactly. Casting to silence the compiler does not make a mismatched call defined.
- A `T **` does not need special memory. Any object that holds a `T *` qualifies.
- `sizeof arr / sizeof arr[0]` counts elements only where `arr` is still a real array. After decay it measures a pointer.
- Calling a `NULL` function pointer is undefined behavior.

**Next:** ch04.it01 moves from lists of addresses to grouping different types into one block, with struct layout, padding, and alignment.
