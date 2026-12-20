---
deck: Learning::c_posix_systems_programming
tags: [weave, ch02]
status: draft
---

Q: [Ch02 / Pass-by-Value] A callee runs `x++` on its parameter. Why is the caller's variable unchanged?
A: The call copied the argument into a new parameter object, so the callee only mutated the copy.
Extra: `ret` reclaims that copy, so the return value is the only channel back (ch03 adds more).

---

Q: [Ch02 / Scope vs Storage Duration] What does *scope* describe, and what does *storage duration* describe?
A: Scope is where a *name* is visible, decided at compile time. Storage duration is when an *object* exists, decided at run time.
Extra: A static local's name is out of scope between calls while its object lives on.

---

Q: [Ch02 / Static Locals] Why does a `static int n` inside a function keep its value across calls?
A: The object lives in a fixed region outside the stack for the whole program, so `ret` never reclaims it.
Extra: Its *name* stays block-scoped, and it is initialized once by a constant.

---

Q: [Ch02 / Static Locals] `int next(void){ static int n = 0; return ++n; }` returns 1, 2, 3 on successive calls. What does it return if `static` is removed, and why?
A: It returns 1 every time. `n` becomes an automatic object, recreated and reinitialized on each block entry.
Extra: Duration changes, but the name's scope is the same either way.

---

Q: [Ch02 / Linkage] A function defined `static` in `a.c` is called from `b.c` with a correct prototype. At which stage does the failure appear?
A: At link time. The prototype lets `b.c` compile, but internal linkage hides the definition from the linker.
Extra: External linkage is what lets the linker join names across `.o` files.

---

Q: [Ch02 / Translation Units] Why does a call to a function defined in another `.c` file need a prototype to compile?
A: The compiler sees one translation unit at a time and must know the parameter and return types to generate the call.
Extra: The prototype only promises the function exists, and the linker checks that it does.

---

Q: [Ch02 / Integer Promotion] In `a + b` where both are `unsigned char`, what type does the arithmetic happen in?
A: `int`. Operands narrower than `int` are promoted first.
Extra: The result is not `unsigned char`, so narrowing only happens if you assign it back.

---

Q: [Ch02 / Promotion → Overflow] Why can `unsigned short * unsigned short` trigger undefined behavior?
A: Both operands promote to signed 32-bit `int`, and `65535 * 65535` exceeds `INT_MAX`, which is signed overflow.
Extra: This assumes 32-bit `int`, as on x86-64 Linux with gcc.

---

Q: [Ch02 / Usual Arithmetic Conversions] Why is `-1 < 1u` false?
A: The signed `-1` converts to unsigned (`UINT_MAX`), so the comparison is unsigned.
Extra: At equal width, unsigned wins, and the comparison reads the unsigned flags (`setb`, not `setl`).

---

Q: [Ch02 / Usual Arithmetic Conversions] On x86-64, `long` meets `unsigned int` in a comparison. Which type is used, and why?
A: `long`. Wider signed beats narrower unsigned, because a 64-bit `long` can represent every 32-bit unsigned value.
Extra: Unsigned wins only at equal width, such as `int` vs `unsigned int`.

---

Q: [Ch02 / Conversion to Unsigned] What does converting `-1` to `unsigned int` produce, and is it defined?
A: The value modulo $2^N$, i.e. `UINT_MAX`, with the same bits. It is always defined.
Extra: The reverse (out-of-range unsigned to signed) has no such guarantee, so don't rely on it.

---

Q: [Ch02 / Unsigned vs Signed Overflow] How do `UINT_MAX + 1` and `INT_MAX + 1` differ in C's guarantees?
A: Unsigned wraps to 0 by definition. Signed overflow is undefined behavior with no requirements at all.
Extra: Unsigned wrap is guaranteed only for types at least as wide as `int` after promotion.

---

Q: [Ch02 / Hardware vs Language] The CPU's `add` wraps on overflow. Why doesn't that make signed overflow in C safe?
A: Wrapping is a property of the hardware, not of C. The standard makes signed overflow UB, so the optimizer need not preserve wrapping.
Extra: This is why `-O0` and `-O2` can disagree on the same source.

---

Q: [Ch02 / Safe Overflow Checks] How do you correctly test whether signed `a + b` would overflow, for `b > 0`?
A: Rearrange the check so the addition never runs, e.g. `a > INT_MAX - b`.
Extra: Doing the add first and checking the result is already UB, and the optimizer may delete the check.

---

Q: [Ch02 / Division UB] Why is `INT_MIN / -1` undefined behavior on a 32-bit `int`?
A: The true result, $2^{31}$, is not representable in `int`, so it is a signed overflow.
Extra: Division by zero is UB too, and a safe divide must guard both cases before dividing.

---

Q: [Ch02 / Shift UB] Is `1 << 32` defined for a 32-bit `int`?
A: No. A shift count outside $[0, \text{width})$ is undefined behavior.
Extra: Left-shifting a 1 into the sign bit is also UB, so use unsigned operands for bit manipulation.

---

Q: [Ch02 / -fwrapv Boundary] `-fwrapv` makes signed overflow wrap on gcc. Why isn't it a portable fix?
A: It is a compiler option, not part of the C standard, so the source is still UB under other compilers or flags.
Extra: Prefer rewriting the arithmetic to be well-defined over relying on a flag.

---

Q: [Ch02 / Behavior Classes] How does *implementation-defined* behavior differ from *undefined* behavior?
A: Implementation-defined: the compiler picks an outcome and documents it. Undefined: the standard places no requirements on the program.
Extra: Unspecified sits between them, where the compiler picks an outcome but need not document it.

---

Q: [Ch02 / UB and the Optimizer] Why can `if (x + 1 > x)` on a signed `int` vanish at `-O2`?
A: Signed overflow is UB, so the compiler assumes it never happens. The comparison folds to constant true and the check is deleted.
Extra: Your overflow check disappears exactly when the overflow would occur.

---

Q: [Ch02 / UB Misconceptions] "UB means the program crashes." What is wrong with this?
A: A crash is only one allowed outcome. The common ones are silent wrong answers and optimizer-deleted code.
Extra: A crash would at least be visible, and UB often gives no sign of the bug.

---

Q: [Ch02 / UB Misconceptions] A program with UB ran correctly once. What does that prove about the source?
A: Nothing. It describes one binary on one run, and the same source returned 0 at `-O0` and 1 at `-O2`.
Extra: UB is a property of the source against the standard, not of any one execution.

---

Q: [Ch02 / Uninitialized Reads] Why can reading an uninitialized automatic variable appear to work at `-O0`?
A: `ret` and `pop` only move `rsp` and erase nothing, so a stale value from an earlier call may linger in that stack slot.
Extra: It is still UB, and a different optimization level or caller can change the value.

---

Q: [Ch02 / Uninitialized Reads] How do uninitialized static-storage and automatic variables differ?
A: Static-storage variables start at zero. Reading an uninitialized automatic is UB.
Extra: Statics are set up once by the loader or runtime, while automatics get whatever was already in the frame.

---

Q: [Ch02 / Why UB Exists] Why does the standard leave some behavior undefined at all?
A: It accommodates hardware diversity and gives the optimizer freedom, so the programmer must supply the guarantees.
Extra: A UB-free program is correct only on a conforming compiler, and defined behavior is not the same as bug-free.

---

Q: [Ch02 / Warnings] Why isn't `-Wall` enough, and what do you add?
A: `-Wall` is only a bundle of selected warnings. Add `-Wextra` and read every diagnostic before running.
Extra: Warnings read the program text at build time, so they can't see value-dependent bugs like overflow.

---

Q: [Ch02 / Sanitizer Triage] A sanitized run prints several reports. Which do you fix first, and why?
A: The first one, then rebuild. Later reports are downstream of UB that has already corrupted state.
Extra: Anything printed after UB is not evidence of correct behavior.

---

Q: [Ch02 / Warnings vs Sanitizers] Contrast what warnings and sanitizers each observe.
A: Warnings examine source text at build time. Sanitizers watch operations as they execute at run time.
Extra: Their blind spots differ, so use both.

---

Q: [Ch02 / Sanitizer Limits] A sanitized run on your test input is clean. What can you honestly conclude?
A: "No problems on these inputs". A sanitizer judges only operations that executed, with the values they received.
Extra: Add boundary inputs (`INT_MAX`, `0`, empty, off-by-one) to reach the bug paths.

---

Q: [Ch02 / Segfault Triage] Your program prints only `Segmentation fault`. What is the next step?
A: Rebuild with ASan so the report names the function and line of the bad access.
Extra: A plain segfault tells you something crashed but not where the memory error originated.

---

Q: [Ch02 / Sanitizer Builds] Why must every compile and every link step use the same sanitizer flags?
A: Compilation inserts the instrumentation, and linking pulls in the sanitizer runtime. Missing either leaves the checks incomplete or unlinked.
Extra: In a multi-file build, one uninstrumented `.o` is a blind spot.

---

Q: [Ch02 / Sanitizer Builds] Why shouldn't you benchmark or ship the sanitized binary?
A: It is a debugging tool, and its instrumentation changes the program's speed and memory behavior.
Extra: Use the `debug` build to find bugs and a normal build to measure or release.
