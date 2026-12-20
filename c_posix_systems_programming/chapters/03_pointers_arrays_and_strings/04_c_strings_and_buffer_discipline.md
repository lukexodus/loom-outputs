## C Strings and Buffer Discipline

### Advance Organizer

**Where you are:** Chapter 3 (Pointers, Arrays, and Strings), unit 16. You already know two things this unit builds on.

- **Pointer arithmetic, arrays, and bounds (ch03.it02):** An array name decays to a pointer to its first element, and nothing in that pointer records how many elements exist, so staying in bounds is your job.
- **Safety nets (ch02.it04):** AddressSanitizer (ASan) runs your program with guarded memory around variables and stops with a report at the first out-of-bounds access.

**The problem this unit solves:** C has no text type. Text is just bytes in an array, and the language never checks how many bytes you write. You will learn the one convention that makes those bytes into "a string," how to size the array that holds one, and how to copy into it without writing past its end.

**By the end you will write from a blank file:** `my_strlen`, a tokenizer that needs no copying helpers, and a safe concatenation, each clean under ASan.

> [!question] Entry Prediction
>
> 
>
```c
char buf[4];
strcpy(buf, "abcd");
```
>
> `"abcd"` is four characters and `buf` has four bytes. How many bytes does `strcpy` write, and is that okay?

> [!check]- Answer & Why  
> It writes **5** bytes, which is one too many. The four letters `a b c d` fit exactly, but `strcpy` keeps copying until it has copied a special zero byte that ends every string, and that fifth byte lands past the end of `buf`. This is undefined behavior (UB). The rest of the unit explains where that fifth byte comes from, why the array must make room for it, and how to stop trusting `strcpy` to count for you.

### Concrete-to-Abstract Model

#### The grounded case

Define two terms first.

- **NUL** is the byte whose value is 0, written `'\0'` in source code. It is not the same as `NULL`, the null *pointer* you checked in ch03.it02.
- A **buffer** is a block of bytes set aside to hold data. Here, a `char` array.

Now look at the bytes for `char s[8] = "Hi";`:

| index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| char | `H` | `i` | `\0` | `\0` | `\0` | `\0` | `\0` | `\0` |
| hex | 48 | 69 | 00 | 00 | 00 | 00 | 00 | 00 |

The compiler stored `H`, `i`, then a NUL. When an initializer is shorter than the array, C fills the remaining elements with zero. The first NUL ends the string, and everything after it is just unused space.

A **NUL-terminated char array** is therefore the whole definition of a C string: bytes up to and including the first 0 byte. A string literal like `"Alice"` occupies 6 bytes, five letters plus a NUL the compiler adds for you.

#### The structural diagram

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 245" role="img" aria-label="(svg_diagram) Byte layout of a terminated string and of an overflow" font-family="monospace">  
 <title>(svg_diagram) Byte layout: a 2-char string in char s[8], and "Alice" overflowing char name[4]</title>  
 <rect x="0" y="0" width="560" height="245" fill="`#ffffff`" />  
 <text x="40" y="22" font-size="13" fill="`#111111`">char s[8] = "Hi"; (fits: length 2 needs 3 bytes)</text>  
 <rect x="40" y="35" width="60" height="40" fill="`#cfe3ff`" stroke="`#333333`" />  
 <rect x="100" y="35" width="60" height="40" fill="`#cfe3ff`" stroke="`#333333`" />  
 <rect x="160" y="35" width="60" height="40" fill="`#ffd9a8`" stroke="`#333333`" />  
 <rect x="220" y="35" width="60" height="40" fill="`#e6e6e6`" stroke="`#333333`" />  
 <rect x="280" y="35" width="60" height="40" fill="`#e6e6e6`" stroke="`#333333`" />  
 <rect x="340" y="35" width="60" height="40" fill="`#e6e6e6`" stroke="`#333333`" />  
 <rect x="400" y="35" width="60" height="40" fill="`#e6e6e6`" stroke="`#333333`" />  
 <rect x="460" y="35" width="60" height="40" fill="`#e6e6e6`" stroke="`#333333`" />  
 <g font-size="13" fill="`#111111`" text-anchor="middle">  
 <text x="70" y="53">H</text><text x="70" y="69" font-size="11">48</text>  
 <text x="130" y="53">i</text><text x="130" y="69" font-size="11">69</text>  
 <text x="190" y="53">\0</text><text x="190" y="69" font-size="11">00</text>  
 <text x="250" y="53">\0</text><text x="250" y="69" font-size="11">00</text>  
 <text x="310" y="53">\0</text><text x="310" y="69" font-size="11">00</text>  
 <text x="370" y="53">\0</text><text x="370" y="69" font-size="11">00</text>  
 <text x="430" y="53">\0</text><text x="430" y="69" font-size="11">00</text>  
 <text x="490" y="53">\0</text><text x="490" y="69" font-size="11">00</text>  
 <text x="70" y="92" font-size="11">[0]</text><text x="130" y="92" font-size="11">[1]</text>  
 <text x="190" y="92" font-size="11">[2]</text><text x="250" y="92" font-size="11">[3]</text>  
 <text x="310" y="92" font-size="11">[4]</text><text x="370" y="92" font-size="11">[5]</text>  
 <text x="430" y="92" font-size="11">[6]</text><text x="490" y="92" font-size="11">[7]</text>  
 </g>  
 <text x="40" y="122" font-size="13" fill="`#111111`">char name[4]; strcpy(name, "Alice"); (needs 6 bytes, owns 4)</text>  
 <rect x="40" y="135" width="60" height="40" fill="`#cfe3ff`" stroke="`#333333`" />  
 <rect x="100" y="135" width="60" height="40" fill="`#cfe3ff`" stroke="`#333333`" />  
 <rect x="160" y="135" width="60" height="40" fill="`#cfe3ff`" stroke="`#333333`" />  
 <rect x="220" y="135" width="60" height="40" fill="`#cfe3ff`" stroke="`#333333`" />  
 <rect x="280" y="135" width="60" height="40" fill="`#ffb3b3`" stroke="`#aa0000`" />  
 <rect x="340" y="135" width="60" height="40" fill="`#ffb3b3`" stroke="`#aa0000`" />  
 <g font-size="13" fill="`#111111`" text-anchor="middle">  
 <text x="70" y="153">A</text><text x="70" y="169" font-size="11">41</text>  
 <text x="130" y="153">l</text><text x="130" y="169" font-size="11">6C</text>  
 <text x="190" y="153">i</text><text x="190" y="169" font-size="11">69</text>  
 <text x="250" y="153">c</text><text x="250" y="169" font-size="11">63</text>  
 <text x="310" y="153">e</text><text x="310" y="169" font-size="11">65</text>  
 <text x="370" y="153">\0</text><text x="370" y="169" font-size="11">00</text>  
 </g>  
 <line x1="40" y1="190" x2="280" y2="190" stroke="`#333333`" stroke-width="2" />  
 <text x="40" y="208" font-size="12" fill="`#111111`">name[0]..name[3]: the 4 bytes you own</text>  
 <line x1="280" y1="190" x2="400" y2="190" stroke="`#aa0000`" stroke-width="2" />  
 <text x="280" y="226" font-size="12" fill="`#aa0000`">2 bytes past the end: not yours</text>  
</svg>

#### The invariant

> **A string of length *n* needs an array of at least *n + 1* bytes, and every string function finds the end by scanning for the first NUL.**

Nothing in the array records its length. That means every operation has to get a limit from one of three places.

| Source of the limit | How it works | When it is available |
| --- | --- | --- |
| `sizeof array` | Compile-time byte count of the array | Only where the array itself is in scope |
| `strlen(s)` | Scans bytes until the first NUL at run time | Only if the terminator really exists |
| A `size_t cap` parameter | The caller passes the capacity along | Always, if you design for it |

`size_t` is the unsigned integer type that `sizeof` produces. Use it for byte counts and indexes.

### Worked → Faded Practice + Misconception Repair

#### Worked example: trace the overflow, then catch it

Save this as `overflow.c`:

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    int authorized = 0;
    char name[4];
    strcpy(name, "Alice");
    printf("name=%s authorized=%d\n", name, authorized);
    return 0;
}
```

**Step 1: trace the writes.** Suppose the compiler put `authorized` in the 4 bytes right after `name`. The layout of neighboring locals is the compiler's choice, so this is illustrative only. `strcpy` copies byte by byte until it has copied the NUL:

| Copy # | Byte | Lands in | Effect |
| --- | --- | --- | --- |
| 1–4 | `A l i c` | `name[0..3]` | Fine, `name` is full |
| 5 | `e` (0x65) | lowest-address byte of `authorized` | Little-endian: lowest address is the least significant byte, so `authorized` becomes `0x00000065` = 101 |
| 6 | `\0` | next byte of `authorized` | Was already 0, so the damage stays hidden |

So a plain run *might* print `authorized=101` even though no code assigned it. That is UB, so it might also print `0`, crash, or behave differently at another optimization level.

**Step 2: catch it deterministically.**

```bash
gcc -g -O0 -Wall -Wextra -fsanitize=address,undefined overflow.c -o overflow
./overflow
```

Step 3: read the report. gcc may already warn at compile time that `strcpy` writes 6 bytes into a region of size 4. At run time ASan stops *before* `printf` with a report shaped like this (addresses and offsets will differ):

```
ERROR: AddressSanitizer: stack-buffer-overflow ...
WRITE of size 6 at 0x... thread T0
    #0 ... in strcpy
    #1 ... in main overflow.c:7
This frame has 2 object(s):
    [..) 'authorized'
    [..) 'name' <== Memory access at offset .. overflows this variable
```

"WRITE of size 6" is the 5 letters plus NUL. ASan puts poisoned guard bytes around each local, so the very first write past `name` trips it, whatever the neighbor layout is.

**Fix 1 (worked): size the buffer for the longest input plus one.**

```c
char name[6];            /* 5 letters + 1 for NUL */
strcpy(name, "Alice");   /* now provably fits */
```

This works only when you *know* the longest input. When you don't, you must limit the copy, which is what the next two fixes do.

#### Faded step: Fix 2, truncate with `snprintf`

`snprintf(dst, cap, fmt, ...)` writes at most `cap` bytes *including* the NUL, always terminates when `cap > 0`, and returns the length it *would* have written without limits (excluding the NUL). Fill the blanks so `name` stays 4 bytes, never overflows, and reports truncation:

```c
char name[4];
const char *src = "Alice";
int n = snprintf(____, ____, "%s", src);
if (n < 0 || (size_t)n ____ sizeof name) {
    puts("truncated or failed");
}
```

> [!question] Faded Step: Fix 2  
> Fill the three blanks, then say what `name` contains afterward.

> [!check]- Answer & Why  
> `snprintf(name, sizeof name, "%s", src);` and the test is `(size_t)n >= sizeof name`. Afterward `name` holds `"Ali"` followed by a NUL. `snprintf` stops after `cap - 1` characters and spends the last byte on the terminator. The return value is 5, the length it *wanted* to write, and `5 >= 4` is how you detect that the text was cut. If you skip that check, the program silently keeps the wrong data. Bounded and terminated is not the same as correct.

#### Faded step: Fix 3, reject with `memcpy`

`memcpy(dst, src, len)` copies exactly `len` bytes. It knows nothing about strings, so it never copies a NUL for you and never stops early.

> [!question] Faded Step: Fix 3  
> From scratch, using `strlen`, `memcpy`, and an `if`: copy `src` into `char name[4]` *only if it fits whole*, otherwise do not touch `name` and print `"too long"`. Where does the terminator come from?

> [!check]- Answer & Why
>
> 
>
```c
size_t len = strlen(src);
if (len >= sizeof name) {
    puts("too long");
} else {
    memcpy(name, src, len);
    name[len] = '\0';
}
```
>
> Fitting needs `len + 1 <= cap`, which is the same as `len < cap`. Because `memcpy` copies exactly `len` bytes, you write the terminator yourself at index `len`. The pattern is always **check, copy, terminate**. All three fixes keep the same invariant: bytes written never exceed the array's capacity, terminator included.

#### Misconception 1: "C has a string type that tracks its own length"

> [!question] Prediction  
> On x86-64, what does this print?
>
> 
>
```c
char s[8] = "Hi";
const char *p = s;
printf("%zu %zu %zu\n", sizeof s, strlen(s), sizeof p);
```

> [!check]- Answer & Why  
> It prints `8 2 8`. `sizeof s` is the array's 8 bytes of capacity. `strlen(s)` is 2 because it *scans* for the first NUL at run time. `sizeof p` is 8 because `p` is just a pointer (the address-sized variable from ch03.it02). There is no hidden length field. Length is recomputed by scanning, and if the NUL is missing the scan runs on into whatever memory follows.

#### Misconception 2: "`strncpy` is the safe version of `strcpy`"

> [!question] Prediction  
> What does ASan report for this code?
>
> 
>
```c
char dst[4];
strncpy(dst, "Alice", sizeof dst);
printf("%s\n", dst);
```

> [!check]- Answer & Why  
> A stack-buffer-overflow **READ**, reported inside `printf`'s string scan, not a write. `strncpy` copies at most 4 bytes, `A l i c`, and *does not add a NUL when the source is not shorter than the limit*. The bounded copy is memory-safe, but it leaves `dst` unterminated, so `printf("%s")` scans past the end looking for a NUL. `strncpy` was designed for fixed-width fields, not as a safer `strcpy`. If the source is shorter than the limit, it fills the rest of the limit with zero bytes. **Bounded does not imply safe.**

| Function | Limit it honors | Guarantees a NUL? | Safe when |
| --- | --- | --- | --- |
| `strcpy`, `strcat`, `sprintf` | None | Yes, but only after it has already written | You can prove the input fits |
| `strncpy` | `n` bytes | **No** | You terminate `dst[n-1]` yourself |
| `snprintf` | `cap` bytes, NUL included | Yes, if `cap > 0` | You check the return value |
| `memcpy` | Exactly `len` bytes | No, it is not string-aware | You checked `len` and write the NUL |

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> `src` is `"ABCDEFGH"` (8 characters). Explain why `char dst[8]; strncpy(dst, src, sizeof dst); puts(dst);` is undefined behavior, even though `strncpy` never writes more than 8 bytes.

> [!check]- Answer & Why  
> All 8 bytes of `dst` hold letters, so no byte is a NUL. `strncpy` stopped at the limit without terminating, and `puts` then scans for a NUL beyond `dst[7]`, reading memory you don't own. The write side was bounded, but the *string invariant* (the array contains a NUL) was never established. The fix is to use `snprintf`, or to copy at most `sizeof dst - 1` bytes and set `dst[sizeof dst - 1] = '\0'`.

> [!question] Exit Check 2: Transfer to a new situation  
> This compiles cleanly. Predict the ASan result and fix it.
>
> 
>
```c
void label(char *dst, const char *name) {
    snprintf(dst, sizeof dst, "user:%s", name);
}
int main(void) {
    char buf[4];
    label(buf, "bob");
    puts(buf);
    return 0;
}
```

> [!check]- Answer & Why  
> Inside `label`, `dst` is a *pointer* (array-to-pointer decay from ch03.it02), so `sizeof dst` is 8, the pointer's size, not 4. `snprintf` believes it has 8 bytes and writes `user:bo` plus NUL, which is 8 bytes into a 4-byte array. ASan reports a stack-buffer-overflow WRITE. The array's size is lost at the function boundary, so capacity must travel as a parameter:
>
> 
>
```c
int label(char *dst, size_t cap, const char *name) {
    int n = snprintf(dst, cap, "user:%s", name);
    return (n < 0 || (size_t)n >= cap) ? -1 : 0;
}
/* call site: label(buf, sizeof buf, "bob") -> returns -1, buf == "use" */
```
>
> `sizeof buf` is evaluated in `main`, where `buf` is still a real array.

> [!question] Exit Check 3: Unaided gate (blank file)  
> Create `my_str.c` with no reference. Write these three functions and the test driver below, with no `strdup`, no copying helpers beyond `memcpy`, and no heap use.
>
> 1. `size_t my_strlen(const char *s)` returns the number of bytes before the first NUL.
> 2. `int next_token(const char *s, size_t *pos, char delim, char *out, size_t cap)` finds the next token in `s` starting at index `*pos`. It skips leading `delim` characters, copies the token into `out` as a proper string, and advances `*pos` past the token. It returns 1 for a token, 0 when no tokens remain, and -1 if the token does not fit in `cap` (then `out` is `""` if `cap > 0`). Precondition: `delim != '\0'`.
> 3. `int safe_concat(char *dst, size_t cap, const char *a, const char *b)` makes `dst` the concatenation of `a` and `b`. It returns 0 on success, or -1 if the result plus NUL doesn't fit (then `dst` is `""` if `cap > 0`). It must not overflow on any lengths, and `dst` must not overlap `a` or `b`.
>
> 
>
```c
#include <stdio.h>
#include <string.h>
#include <stddef.h>
/* your three functions here */
int main(void) {
    char tok[5];
    size_t pos = 0;
    int r;
    while ((r = next_token("red,green,,blue", &pos, ',', tok, sizeof tok)) != 0) {
        if (r < 0) printf("too long\n");
        else printf("[%s]\n", tok);
    }
    char out[8];
    printf("%d\n", safe_concat(out, sizeof out, "abc", "defg"));
    printf("%s\n", out);
    printf("%d\n", safe_concat(out, sizeof out, "abcd", "efgh"));
    printf("[%s]\n", out);
    printf("%zu\n", my_strlen(""));
    return 0;
}
```
>
> Build with `gcc -g -O0 -Wall -Wextra -fsanitize=address,undefined my_str.c -o my_str && ./my_str`. The gate passes when there are no warnings, no sanitizer report, and the output is exactly `[red]`, `too long`, `[blue]`, `0`, `abcdefg`, `-1`, `[]`, `0`, one per line.

> [!check]- Answer & Why
>
> 
>
```c
size_t my_strlen(const char *s) {
    size_t n = 0;
    while (s[n] != '\0') n++;
    return n;
}

int next_token(const char *s, size_t *pos, char delim, char *out, size_t cap) {
    size_t i = *pos;
    while (s[i] == delim) i++;
    if (s[i] == '\0') { *pos = i; return 0; }
    size_t start = i;
    while (s[i] != '\0' && s[i] != delim) i++;
    size_t len = i - start;
    *pos = i;
    if (cap == 0) return -1;
    if (len >= cap) { out[0] = '\0'; return -1; }
    memcpy(out, s + start, len);
    out[len] = '\0';
    return 1;
}

int safe_concat(char *dst, size_t cap, const char *a, const char *b) {
    size_t la = my_strlen(a), lb = my_strlen(b);
    if (cap == 0) return -1;
    if (la > cap - 1 || lb > cap - 1 - la) { dst[0] = '\0'; return -1; }
    memcpy(dst, a, la);
    memcpy(dst + la, b, lb);
    dst[la + lb] = '\0';
    return 0;
}
```
>
> **Why each choice matters:**
>
> - **`my_strlen`:** The NUL is the only end marker, so the loop is the definition. Index with `size_t` so there are no signed/unsigned surprises.
> - **`next_token` precondition:** If `delim` were `'\0'`, the skip loop would walk *past* the terminator, because `s[i] == delim` stays true at the end. That is why the precondition exists.
> - **`len >= cap`:** `len + 1` bytes are needed, so the token fits only if `len < cap`. Writing `len > cap` is the classic off-by-one.
> - **`safe_concat` checks:** Checking `lb > cap - 1 - la` avoids computing `la + lb`, which could wrap around (unsigned wraparound, ch02). `cap - 1 - la` can't underflow, because the previous test already established `la <= cap - 1`.
> - **Mutation test:** Change `len >= cap` to `len > cap` and re-run. `"green"` (5 bytes) into `tok[5]` writes `out[5] = '\0']` one byte past the end, and ASan should report a stack-buffer-overflow. If your gate doesn't catch the mutation, your tests are too weak.

### Retention Anchors

**Core primitives**

- A C string is a char array holding bytes up to the first NUL (`'\0'`, value 0). A string of length *n* needs *n + 1* bytes.
- A string literal such as `"Alice"` includes its NUL automatically, so it occupies 6 bytes.
- Bounded copy idioms are `snprintf(dst, cap, "%s", src)` plus a return-value check, and check-then-`memcpy`-then-terminate.

**Causal edges**

- No length is stored with the array, so `strlen` scans, so a missing NUL makes it read past the end.
- `strcpy` stops only at a NUL in the *source*, so it cannot know the destination's size, so a too-small buffer overflows.
- Arrays decay to pointers at function boundaries, so `sizeof dst` becomes pointer size, so capacity must be passed as a `size_t` parameter.
- `strncpy` bounds the write but not the terminator, so a full-length source leaves `dst` unterminated, so later reads run off the end.

**Boundary conditions (when the model applies and when it breaks)**

- NUL-terminated strings model **text**. Binary data can contain 0 bytes legitimately, so track its length explicitly and use `memcpy`, not string functions.
- `snprintf` truncates silently unless you check `n >= cap`. Memory-safe and correct are different properties.
- Truncation counts bytes, not characters. Cutting multi-byte text such as UTF-8 can leave half a character.
- `memcpy` requires non-overlapping source and destination. Overlap is UB.
- ASan finds overflows only on paths your tests actually execute.

**Spiral links:** Bounds from ch03.it02 became capacity discipline here, and ASan from ch02.it04 became your proof tool for the unaided gate. The next unit moves from one string to collections of strings.
