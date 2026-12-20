## Chapter 3 Synthesis: Pointers, Arrays, and Strings

This chapter has one idea running through it: **a pointer is a typed address, and everything else is what you can safely do with that address.** Arithmetic steps through addresses, strings are arrays with a NUL at the end, out-parameters pass addresses so a function can write results back, and function pointers are addresses of code. The practice below mixes these on purpose, because real bugs rarely stay inside one unit.

### Cross-Unit Mental Model Map

```mermaid
graph TD
  A["Pointer = address + compile-time type"]
  A -->|"type picks access width"| B["*p reads or writes the pointee bytes"]
  A -->|"type picks step size"| C["p + n moves n * sizeof(T) bytes"]
  C --> D["a[i] means *(a + i)"]
  E["Array name decays to pointer to first element"] --> D
  E -->|"callee loses the length"| F["Pass length or capacity as a parameter"]
  A -->|"copied by value, same target"| G["Out-parameter: write through &x"]
  G --> H["Return status, deliver result through pointer"]
  G --> I["Validate pointers BEFORE any write"]
  G --> J["const T * : no writes via this access path"]
  F --> K["C string: bytes up to NUL, needs n + 1"]
  K -->|"no stored length"| L["strlen / strcpy can run past the end"]
  L -->|"fixed by"| M["Check capacity, then snprintf or memcpy + terminate"]
  F --> M
  A --> N["Array of pointers and T **"]
  E -->|"array of char * decays"| N
  N --> O["argv: char ** with NULL at argv[argc]"]
  A --> P["Function pointer, callback, void *"]
  P --> Q["qsort passes the ADDRESS of each element"]
  N --> Q
  I --> R["NULL check catches only NULL"]
  C --> S["Boundary: one-past-end may be formed, never read"]
  R --> T["Undefined behavior: ASan finds only executed accesses"]
  S --> T
  L --> T
```

How to read it: follow the arrows from the top node. The pointer's **type** drives both what a dereference reads and how far arithmetic steps. **Decay** drives the "pass the length" rule, which drives both string safety and out-parameter contracts. Every dead end is undefined behavior, which is why validation and bounds discipline matter.

### Side-by-Side Discrimination Table

| Pair / group | Use the first when… | Use the second when… | Failure mode if confused |
| --- | --- | --- | --- |
| `p` vs `*p` vs `&p` | `p`: you want the address stored. `*p`: you want the pointee. `&p`: you want where the pointer variable itself lives (for example, to pass it as a `T **` out-parameter). | (same trio, three roles) | Writing `p = …` when you meant `*p = …` changes only the pointer's bytes, so the target never changes. |
| Array vs decayed pointer | Use the array in its own scope, where `sizeof arr` is the real size. | Use the pointer parameter in a callee, where `sizeof` is 8 bytes on x86-64. | `sizeof a / sizeof a[0]` inside a callee gives a tiny, wrong count with no error or crash. |
| `a + n` vs `a[n]` vs `a + n + 1` | `a + n` is legal as a stopping value in `p != a + n`. | `a[n]` is a read of one-past-the-end, so it is never legal. `a + n + 1` is already UB to form. | Off-by-one loops. ASan reports only the access, so a bad pointer that is never read passes silently. |
| NULL check vs bounds/validity | A NULL check rejects "no object". | A real length parameter and caller discipline cover "too small" and "garbage". | A passing NULL check gives false confidence. `a + n` or an uninitialized pointer sails through. |
| `strcpy` vs `strncpy` vs `snprintf` vs `memcpy` | `snprintf(dst, cap, "%s", src)` plus an `n >= cap` check, or check length, then `memcpy(dst, src, len + 1)`, for **text**. | `memcpy` with an explicit length for **binary** data that may contain 0 bytes. | `strcpy` overflows. `strncpy` can leave no NUL. `snprintf` truncates silently if unchecked. Overlapping `memcpy` is UB. |
| Array of pointers vs `T **` vs function pointer vs `void *` | `const char *names[3]` holds three addresses. `char **` is how you point at a slot that holds a `char *` (`argv`, out-parameters). | `int (*op)(int, int)` holds code's address. `void *` is an address with its type erased and must be re-typed before use. | In a `qsort` comparator, treating the argument as the element instead of the *address* of the element gives wrong or crashing comparisons. |
| Return value vs out-parameter | Return a status code, a single small result, or a count. | Use an out-parameter when a function must deliver a result **and** a status, or more than one result. | Writing outputs before validating leaves the caller with half-updated variables on failure. |

### Interleaved Practice Set

> [!question] Problem 1: The helpful name-copier  
> A teammate writes this and says "it's safe, I added a NULL check":
>
> 
>
```c
int copy_name(char *dst, const char *src) {
    strcpy(dst, src);
    if (dst == NULL) return -1;
    return 0;
}

char buf[8];
copy_name(buf, "Alexandria");
```
>
> List every problem you can find, then rewrite the function so a failure leaves `dst` unchanged.

> [!check]- Answer & Why  
> **Problems:**
>
> 1. **Overflow.** `"Alexandria"` is 10 letters plus a NUL, so it needs 11 bytes, but `buf` has 8. `strcpy` stops only at a NUL in the *source*, so it cannot know the destination's size.
> 2. **No capacity parameter.** Inside the function `dst` is a plain `char *` (the array decayed), so the function can never learn that the buffer holds 8 bytes. Capacity has to be passed as a `size_t`.
> 3. **The NULL check comes after the use.** The optimizer assumes UB never happens, so it may delete a check placed after a dereference. It also checks only `dst`, never `src`.
> 4. **A NULL check cannot catch the real bug.** Here the pointer is valid but too small.
>
> **Fixed version:**
>
> 
>
```c
int copy_name(char *dst, size_t cap, const char *src) {
    if (dst == NULL || src == NULL || cap == 0) return -1; // validate first
    size_t len = strlen(src);
    if (len >= cap) return -2;       // no room for len + 1 bytes: dst untouched
    memcpy(dst, src, len + 1);       // copies the NUL too
    return 0;
}
```
>
> Checking the length *before* writing is what gives "failure leaves outputs unchanged". `snprintf` would also be memory-safe, but on truncation it would have already overwritten `dst` with partial text.

> [!question] Problem 2: Trace the pointers  
> On x86-64, what does this print, and which bytes does each of the two assignments change?
>
> 
>
```c
int a[4] = {10, 20, 30, 40};
int *p = a + 1;
int **pp = &p;

**pp = 99;
*pp = *pp + 2;

printf("%d %d\n", *p, a[1]);
```
>
> Then: what changes if the second assignment were `*pp = *pp + 3`?

> [!check]- Answer & Why  
> **Output: `40 99`**
>
> - `p = a + 1` points at `a[1]` (value 20). `pp` holds the address of `p`, so `pp` is a pointer to a pointer (8 bytes, like any pointer).
> - `**pp = 99`: `*pp` is `p`, and `**pp` is the `int` that `p` points to, which is `a[1]`. This changes the **pointee's** bytes, so `a[1]` becomes 99.
> - `*pp = *pp + 2`: `*pp` is `p` itself. Adding 2 moves it by `2 * sizeof(int)` = 8 bytes, to `a + 3`. This changes the **pointer's** bytes only, and `a[1]` is untouched at 99.
> - So `*p` is `a[3]` = 40, and `a[1]` is 99.
>
> With `+ 3`, `p` becomes `a + 4`, which is one-past-the-end. Forming it is legal, but `*p` would then be UB. A clean ASan run would not prove the arithmetic was fine, because the UB only appears if it is read.

> [!question] Problem 3: The array that shrank  
> A function should print the largest element of an array, but it prints a wrong answer without crashing:
>
> 
>
```c
void print_max(int a[]) {
    size_t n = sizeof a / sizeof a[0];
    /* loop over i < n, track the max, printf it */
}

int main(void) {
    int data[5] = {3, 9, 2, 7, 4};
    print_max(data);
}
```
>
> (a) What value does `n` have on x86-64, and why? (b) Redesign the function to *return a status* and deliver the max through an out-parameter, including what it does when `n == 0`.

> [!check]- Answer & Why  
> **(a)** `n` is **2**. The parameter `int a[]` is really `int *a`, because the array decayed when `data` was passed. So `sizeof a` is the pointer size (8) and `sizeof a[0]` is 4, giving 8 / 4 = 2. The loop looks at only 2 of the 5 elements, which is a silent wrong answer. ASan stays quiet because no out-of-bounds access happens.
>
> **(b)** Pass the length yourself, mark the input `const`, and validate before writing:
>
> 
>
```c
int array_max(const int *a, size_t n, int *out) {
    if (a == NULL || out == NULL || n == 0) return -1;  // nothing written to *out
    int best = a[0];
    for (const int *p = a + 1; p != a + n; p++) {       // a + n: formed, never read
        if (*p > best) best = *p;
    }
    *out = best;
    return 0;
}

int m;
if (array_max(data, 5, &m) == 0) printf("%d\n", m);
```
>
> The call passes `&m`, a copy of the *address* of `m`, so the write through `out` reaches the caller's variable. `n == 0` must be rejected because there is no first element, so `a[0]` would be UB. The function still cannot check that `n` matches the real array length, because that is the caller's half of the contract.

> [!question] Problem 4: Sorting names with `qsort`
>
> 
>
```c
const char *names[] = {"mia", "al", "zed"};

int cmp(const void *x, const void *y) {
    const char *a = *(const char *const *)x;
    const char *b = *(const char *const *)y;
    return strcmp(a, b);
}

qsort(names, 3, sizeof names[0], cmp);
```
>
> (a) What is `sizeof names[0]` on x86-64? (b) What do `x` and `y` actually point at? (c) What goes wrong if the body were `return strcmp(x, y);`? (d) What does `qsort` move around in memory?

> [!check]- Answer & Why  
> **(a)** 8. Each element is a `const char *`, an address. The characters live elsewhere.
>
> **(b)** `qsort` passes the **address of each element**. Each element is a `const char *`, so `x` and `y` point at *slots that hold pointers* (one more `*` than the element's own type). The cast `const char *const *` re-types the erased `void *`, and the leading `*` fetches the string's address from the slot.
>
> **(c)** `strcmp(x, y)` would treat the address of a slot as if it were the start of a string. It would compare the raw bytes of pointer values until it hit a 0 byte, giving meaningless ordering, and it may read past the slots (UB).
>
> **(d)** It swaps 8-byte pointers inside `names`. The string bytes `"mia"`, `"al"`, `"zed"` do not move. After sorting, `names` reads `al`, `mia`, `zed`. Also note that `names` decays to a pointer to its first element when passed, so the `3` and `sizeof names[0]` are how `qsort` learns the length and element width.

### Novel Transfer Challenge

> [!question] Build the word-splitter for a mini shell  
> You're writing the first step of a tiny shell. It reads a line into `char line[64]`, for example `"ls -l /tmp"`, and must break it into words in place by overwriting spaces with NUL bytes. It then hands back an `argv`-style array of pointers into `line`, ending with a `NULL` sentinel like `argv[argc]`.
>
> Contract:
>
> - `words` is a caller array with `cap` slots, **including** the slot for the final `NULL`, so it holds at most `cap - 1` words.
> - The word count is delivered through an out-parameter, and the function returns a status.
> - Return `-1` if any pointer is NULL or `cap < 1`, **before writing anything**. Return `-2` if there are more words than fit (store the first `cap - 1` words, keep the array NULL-terminated, and set the count accordingly). Return `0` otherwise.
>
> A second function, `for_each_word`, must call a caller-supplied callback on every word.
>
> Write both signatures and the core logic. Then explain: (a) what the pointers in `words` actually point to and what that means for lifetime, (b) which checks the function can and cannot do, and (c) the edge cases you would test.

> [!check]- Answer & Why  
> **Signatures and logic:**
>
> 
>
```c
int split_words(char *line, const char **words, size_t cap, size_t *count) {
    if (line == NULL || words == NULL || count == NULL || cap < 1) return -1;

    size_t n = 0;
    char *p = line;
    while (*p != '\0') {
        while (*p == ' ') { *p = '\0'; p++; }     // end the previous word
        if (*p == '\0') break;                    // only trailing spaces left
        if (n == cap - 1) {                       // no room: keep the sentinel slot
            words[n] = NULL;
            *count = n;
            return -2;
        }
        words[n++] = p;                           // pointer INTO line, not a copy
        while (*p != '\0' && *p != ' ') p++;      // walk to the end of the word
    }
    words[n] = NULL;                              // n <= cap - 1, so in bounds
    *count = n;
    return 0;
}

void for_each_word(const char *const *words, void (*visit)(const char *)) {
    for (; *words != NULL; words++) {             // stop at the NULL sentinel
        visit(*words);                            // call through a function pointer
    }
}
```
>
> Usage:
>
> 
>
```c
char line[64] = "ls  -l   /tmp";
const char *words[8];
size_t n;
if (split_words(line, words, 8, &n) == 0) for_each_word(words, puts);
```
>
> **Why this works, concept by concept:**
>
> - `line` is `char *` (not `const`) because the function writes NULs into it. `words` is `const char **` because it is an out-parameter for an array of `const char *`, so a pointer to a pointer is needed. `count` is a plain `size_t *` out-parameter. The array `words` decays to `const char **` at the call, so the function cannot know its size, which is exactly why `cap` is a parameter.
> - `for_each_word` takes `const char *const *`: the words are read-only, and the loop's end is the `NULL` sentinel, the same trick as `argv[argc]`. `visit` is a callback, and `visit(*words)` compiles to an indirect call. Passing `puts` works because its address is a `void`-compatible callback for this signature.
>
> **(a) What the pointers point to:** they point **into `line`**, not to copies. So the words are valid only while `line` is alive and unchanged. If `line` goes out of scope or is overwritten by the next input, every pointer dangles. Also, because spaces became NULs, `line` itself now reads as just its first word if printed as a string.
>
> **(b) Checks:** the function can reject NULL pointers and `cap < 1`, and it enforces its own `cap - 1` rule. It cannot verify that `line` is NUL-terminated, that `words` really has `cap` slots, or that `line` is writable. Those are the caller's side of the contract. The validation happens before any write, so an invalid call leaves `words` and `*count` unchanged. A string literal is not a safe `line`, so keep the text in a writable `char` array.
>
> **(c) Tests:** an empty line (`n = 0`, `words[0] == NULL`), a line with only spaces, leading and trailing spaces, exactly `cap - 1` words, `cap` words (should return `-2`), `cap == 1`, and `cap == 0`. Run all of these under `-fsanitize=address,undefined`. A clean run still only covers the paths you executed, so the `cap - 1` boundary cases are the ones worth running deliberately.
