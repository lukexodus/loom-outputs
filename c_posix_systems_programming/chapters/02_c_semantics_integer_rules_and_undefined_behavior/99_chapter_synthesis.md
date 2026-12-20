## Chapter 2 Synthesis: C Semantics, Integer Rules, and Undefined Behavior

This chapter built one chain of reasoning. C does exactly what its **rules** say: names have scope, objects have storage duration, and arguments are copied. Operand **types** decide how integers convert. Anything outside the rules is **undefined behavior** (UB), and the optimizer is allowed to assume it never happens. **Warnings and sanitizers** are how you catch the cases where you broke the rules by accident.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    subgraph U1["Unit 1: Scope, Storage Duration, Pass-by-Value"]
        A["Call: each argument copied into a parameter object"]
        B["Automatic objects live in the frame, reclaimed at ret"]
        C["static local: object leaves the frame, survives ret"]
        D["Prototype lets a call compile, linker joins names across .o files"]
    end
    subgraph U2["Unit 2: Integer Promotion, Conversion, Overflow"]
        E["Operand types decide the conversion"]
        F["Promotion to int, then usual arithmetic conversions"]
        G["Converted type picks setl or setb"]
        H["Unsigned wraparound: defined"]
        I["Signed overflow, bad shift, divide by zero: UB"]
    end
    subgraph U3["Unit 3: UB as a Contract With the Optimizer"]
        J["UB is a property of the source, not the CPU"]
        K["Optimizer assumes UB never happens"]
        L["Checks folded away, O0 and O2 disagree"]
        M["Stale stack bytes make uninitialized read look fine"]
    end
    subgraph U4["Unit 4: Safety Nets"]
        N["Warnings: read the text at build time"]
        O["UBSan and ASan: watch executed operations at run time"]
        P["Fix the first report, then rebuild"]
    end
    A --> B
    B --> M
    C --> B
    A --> D
    E --> F
    F --> G
    F --> H
    F --> I
    I --> J
    J --> K
    K --> L
    M --> J
    L --> N
    L --> O
    N --> P
    O --> P
    P -. "boundary inputs needed to execute the bug" .-> I
```

Read the map as three bridges between units:

- **Unit 1 to Unit 3:** automatic objects are reclaimed but not erased, so stale bytes linger. That is why an uninitialized read can seem to work.
- **Unit 2 to Unit 3:** signed overflow is UB, and the optimizer uses that fact to delete your overflow check.
- **Unit 3 to Unit 4:** you must supply the guarantee the standard withholds. Warnings and sanitizers help, but each has blind spots.

### Side-by-Side Discrimination Table

| Confusable pair | What separates them | Failure mode if you mix them up |
| --- | --- | --- |
| **Scope** vs **storage duration** | Scope is where a *name* is visible (compile time). Duration is when an *object* exists (run time). | You think a static local's value vanishes between calls, or that its name can be used from `main`. |
| **Automatic** vs **static** object | Automatic: frame, created on entry, reclaimed at exit, uninitialized unless you set it. Static: fixed region, whole program, zero or constant initialized once. | Reading an uninitialized automatic is UB even if it "works" at `-O0`. A static starts at zero. |
| **Pass-by-value** vs "by reference" | Every argument is copied into a new parameter object. Only the return value brings a result back (ch03 adds more). | You expect the callee to change the caller's variable and it never does. |
| **Compile-time** vs **link-time** failure | A missing prototype breaks *compile*. A missing or file-`static` definition breaks *link*. | You hunt for a typo in the call when the real problem is linkage. |
| **Promotion** vs **usual arithmetic conversion** | Promotion lifts types narrower than `int` to `int`. Conversions then reconcile *differing* types: wider wins, equal width unsigned wins, wider signed beats narrower unsigned. | `unsigned short * unsigned short` is treated as unsigned, but it is really signed `int` math and can overflow. |
| **Unsigned wraparound** vs **signed overflow** | Unsigned wrap is defined (value mod $2^N$). Signed overflow is UB. | You rely on wrapping for `int`, and `-O2` deletes your check. |
| **Implementation-defined** vs **unspecified** vs **undefined** | Implementation-defined: compiler picks and *documents*. Unspecified: compiler picks, need not document. Undefined: no requirements at all. | You treat "my compiler does X" as a guarantee, when only the first class allows that reasoning. |
| **Warnings** vs **sanitizers** | Warnings read source text at build time. Sanitizers watch what actually executed, with the values it received. | "No warnings" misses value-dependent bugs. "No report" misses code paths and inputs that never ran. |
| **`-Wall`** vs **`-Wall -Wextra`** | `-Wall` is a bundle, not "all". `-Wextra` adds more checks, including sign-compare. | A sign-mismatch comparison compiles silently. |
| **First** vs **last** sanitizer report | Later output is downstream of the first UB. | You debug symptoms and chase a bug that isn't the cause. |

### Interleaved Practice Set

> [!question] Problem 1: One tiny program, three questions  
> `counter.c` contains:
>
> 
>
```c
int bump(int n) {
    static int calls = 0;
    calls++;
    n++;
    return n + calls;
}
```
>
> `main.c` has the prototype `int bump(int n);` and runs:
>
> 
>
```c
int x = 10;
int a = bump(x);
int b = bump(x);
```
>
> **(a)** What are `x`, `a`, and `b` afterward?  
> **(b)** Can `main` write `calls = 0;` to reset the counter?  
> **(c)** A teammate changes the definition to `static int bump(int n)` in `counter.c`. Does `main.c` still compile? Where does it fail, if anywhere?

> [!check]- Answer & Why  
> **(a)** `x` is `10`, `a` is `12`, and `b` is `13`.
>
> - Each call copies `x` into a new parameter `n`. `n++` changes only the copy, and `ret` reclaims it, so the caller's `x` is unchanged.
> - `calls` is static, so its object survives `ret`. It starts at `0` and becomes `1` on the first call and `2` on the second.
> - First call: `n` is 11 and `calls` is 1, so the result is 12. Second call: `n` is 11 and `calls` is 2, so the result is 13.
>
> **(b)** No. The *name* `calls` is block-scoped to `bump`. The object lives for the whole program, but `main` cannot name it. Scope is not lifetime.
>
> **(c)** It still **compiles**, because the prototype is all `main.c` needs to compile a call. It fails at **link**, with an undefined reference to `bump`, because file-scope `static` gives internal linkage and `counter.o` no longer exports the name.

> [!question] Problem 2: The comparison that lies  
> On x86-64 Linux with gcc, 32-bit `int`:
>
> 
>
```c
unsigned int u = 1;
int i = -1;
long l = -1;
```
>
> **(a)** Does `i < u` evaluate true or false? Is any UB involved?  
> **(b)** What about `l < u`?  
> **(c)** Which build tool would have flagged (a) before you ever ran it, and would UBSan have flagged it?

> [!check]- Answer & Why  
> **(a)** **False**, with no UB.
>
> - `int` and `unsigned int` have equal width, so unsigned wins. `i` converts to unsigned: `-1` mod $2^{32}$ is `4294967295`.
> - The compare is `4294967295 < 1`, and the compiler uses an unsigned flag check (`setb`) rather than a signed one (`setl`).
> - Conversion to unsigned is always defined, so nothing here is undefined.
>
> **(b)** **True.** `long` is 64-bit and wider than `unsigned int`, and wider signed beats narrower unsigned. So `u` converts to `long`, and `-1 < 1` holds.
>
> **(c)** `-Wall -Wextra` can warn about it (`-Wextra` enables the sign-compare diagnostic), and you read warnings before running. UBSan stays silent because nothing undefined executed. The bug is a logic bug in defined behavior, which shows that defined does not mean bug-free.

> [!question] Problem 3: "It's unsigned, so it wraps"  
> A student writes:
>
> 
>
```c
unsigned short a = 65535, b = 65535;
int p = a * b;
```
>
> They say: "Both are unsigned, and unsigned arithmetic wraps, so this is safe."  
> **(a)** Explain what actually happens, step by step.  
> **(b)** What does `-O0` probably print for `p`, and does that prove the code is fine?  
> **(c)** Give a fix that is fully defined, and say which tool would have caught the original at run time.

> [!check]- Answer & Why  
> **(a)**
>
> - Both operands are narrower than `int`, so they **promote to `int`** first.
> - The multiplication is therefore signed `int` math: $65535 \times 65535 = 4{,}294{,}836{,}225$, which exceeds `INT_MAX` ($2{,}147{,}483{,}647$).
> - Signed overflow is **UB**. The "unsigned wraps" rule never applies, because the type was no longer unsigned when the multiply happened.
>
> **(b)** Typically `-131071`, the hardware-wrapped bits read as signed. That is the CPU's behavior, not C's guarantee. One run of one binary says nothing about the source, and `-O2` is free to disagree.
>
> **(c)** Force unsigned arithmetic *before* multiplying and store the result in an unsigned type: `unsigned int p = (unsigned int)a * b;`. Both operands are then `unsigned int`, the product $4{,}294{,}836{,}225$ fits below $2^{32}$, and the result is defined. A `debug` (sanitize) build with UBSan reports a signed integer overflow at that line when the run executes it.

> [!question] Problem 4: The overflow check that vanished
>
> 
>
```c
int add100(int a) {
    if (a + 100 < a) return -1;   /* "overflow guard" */
    return a + 100;
}
```
>
> Tested with `add100(5)` and `add100(1000)`, it works. With `add100(INT_MAX)`, `-O0` returns `-1` but `-O2` returns a wrapped negative number.  
> **(a)** Why do the two builds disagree?  
> **(b)** Rewrite the guard so the overflowing addition never executes.  
> **(c)** Your tests used only `5` and `1000` under the `debug` build. Would UBSan have reported anything? What input fixes that?  
> **(d)** If a run prints several UBSan reports, which one do you fix first?

> [!check]- Answer & Why  
> **(a)** Signed `+` could overflow, overflow is UB, so the optimizer **assumes it never happens**. Under that assumption `a + 100 < a` is just `100 < 0`, which is always false, so the guard is deleted. At `-O0` the compiler emits a literal add, the CPU wraps, and the check works by accident.
>
> **(b)** Rearrange algebraically: `if (a > INT_MAX - 100) return -1;`. The expression `INT_MAX - 100` is a constant that cannot overflow, and the comparison never performs the dangerous addition.
>
> **(c)** No. A sanitizer judges only operations that *executed* with the values they *received*. `5` and `1000` never overflow, so a clean run means "no problems on these inputs", not "proven correct". Add boundary inputs such as `INT_MAX` and `INT_MAX - 100`, and UBSan will then report signed integer overflow at the line.
>
> **(d)** The **first** one. Everything after UB is downstream of it, and later output is not evidence of correct behavior. Fix it, rebuild, and read again.

### Novel Transfer Challenge

> [!question] The ID generator nobody can test  
> A teammate hands you this function for assigning record IDs and says: "It's been running in production for a week and works great. The guard stops it from overflowing."
>
> 
>
```c
int next_id(void) {
    static int id = 0;
    if (id + 1 < id) return -1;   /* guard */
    id = id + 1;
    return id;
}
```
>
> **(a)** Explain why the IDs keep increasing across calls even though `id` is declared inside the function. Why is `id` not visible to `main`?  
> **(b)** Is the guard trustworthy? What happens after about 2.1 billion calls?  
> **(c)** The teammate says: "We can't test the boundary, because `id` is hidden and it would take two billion calls." Propose a refactor that makes the boundary testable. Why can't the function simply update a caller's variable?  
> **(d)** Someone suggests switching `id` to `unsigned int` to "make the overflow safe". What does this fix, and what does it not fix?  
> **(e)** Which build habits would you apply when you test the new version?

> [!check]- Answer & Why  
> **(a)** `static` on a local moves the **object** out of the frame into a fixed region that lives for the whole program, initialized once to `0`. It survives `ret`, so the value persists. The **name** `id` stays block-scoped, so it is visible only inside `next_id`. Duration and scope are separate properties.
>
> **(b)** No. `id + 1` is signed addition, and overflow is UB, so the optimizer may assume it never happens. It can fold `id + 1 < id` to false and delete the guard. A week of production shows only that the counter never got near `INT_MAX`, and it says nothing about the source. At the boundary the observed result, whether `-1`, a wrapped negative ID, or something else, is not guaranteed.
>
> **(c)** Move the state to the caller and pass it in: `int next_id(int current)` returns the next ID, or `-1` if `current == INT_MAX`. The guard becomes `if (current == INT_MAX) return -1;`, which never overflows. The caller stores the result: `id = next_id(id);`.
>
> Pass-by-value means the function receives only a **copy** of `current` and cannot change the caller's `id`, so the **return value** is the channel back. With the state now a parameter, a test can call `next_id(INT_MAX)` and `next_id(INT_MAX - 1)` directly instead of making two billion calls.
>
> **(d)** `unsigned int` makes the arithmetic **defined**, since unsigned wraparound is guaranteed, so the optimizer can no longer delete a check. It does **not** make the program correct. At the maximum, the ID wraps to `0` and you may issue duplicate IDs, so you still need an explicit limit check. Defined behavior is not the same as bug-free.
>
> **(e)** The same habits as the chapter:
>
> - Compile with `-Wall -Wextra` and read every diagnostic.
> - Run the tests in the `debug` (sanitize) build, with the sanitizer flags on every compile and link step.
> - Add boundary inputs (`INT_MAX`, `INT_MAX - 1`, `0`), because a sanitizer only judges what executes.
> - Fix the first report and rebuild.
> - Never benchmark or ship the sanitized binary.
