---
deck: Learning::c_posix_systems_programming
tags: [weave, ch03]
status: draft
---

Q: [Ch03 / Pointers as Typed Addresses] For `int x; int *p = &x;`, what distinguishes `p`, `*p`, and `&p`?
A: `p` is the address of `x`, `*p` is the `int` object at that address (`x` itself), and `&p` is the address where the pointer variable `p` lives.
Extra: Three different levels of indirection, so a `&p` passed to a function lets it change the pointer itself, not just the pointee.

---

Q: [Ch03 / Pointers as Typed Addresses] Why does reading the same address through an `int *` versus a `char *` give different results?
A: The pointee type selects the access width (`DWORD` vs `BYTE`), so the same address is read as 4 bytes or 1 byte.
Extra: The address is just a location. The type is a compile-time instruction for how many bytes to fetch and how to interpret them.

---

Q: [Ch03 / Pointers as Typed Addresses] Why does `int *p, q;` declare only one pointer?
A: `*` binds to the declarator name, not to `int`, so only `p` is `int *` and `q` is a plain `int`.
Extra: Writing `int *p, *q;` or declaring one variable per line avoids the trap.

---

Q: [Ch03 / Pointers as Typed Addresses] What is the difference in effect between `*p = 7;` and `p = &y;`?
A: `*p = 7` changes the bytes of the pointee. `p = &y` changes only the pointer's own bytes, so it refers to a different object and `x` is untouched.
Extra: Mixing these up is the root of "I assigned but nothing changed" bugs.

---

Q: [Ch03 / Pointers as Typed Addresses] After `int *q = p;`, why do writes through `q` affect what `p` sees?
A: Copying a pointer copies the address, so `p` and `q` both refer to the same object.
Extra: Pointer assignment aliases the pointee. It never duplicates the pointee.

---

Q: [Ch03 / Pointers as Typed Addresses] On x86-64, how does the compiler treat `&x` differently from `*p` at the instruction level?
A: `&x` becomes `lea` (pure address arithmetic, no memory read). `*p` loads the pointer, then accesses memory at that address.
Extra: This is why taking an address can never fault, while a dereference can.

---

Q: [Ch03 / Pointers as Typed Addresses] A pointer is declared but never assigned, then dereferenced. What does the model guarantee?
A: Nothing. An unset pointer holds no meaningful address, so the dereference is undefined behavior.
Extra: The typed-address model assumes the pointer was set from `&` of a live variable.

---

Q: [Ch03 / Pointer Arithmetic] An `int *p` holds `0x1000`. What is `p + 3`, and why?
A: `0x100C`, because `p + n` adds `n * sizeof(int)` bytes and `3 * 4 = 12`.
Extra: Pointer arithmetic counts elements, not bytes, so a `char *` at the same address would give `0x1003`.

---

Q: [Ch03 / Pointer Arithmetic] What does `p - q` compute for two `int *` into the same array, and in what units?
A: The number of elements between them, because the byte difference is divided by `sizeof(int)`.
Extra: This is valid only when both pointers point into (or one past the end of) the same array.

---

Q: [Ch03 / Pointer Arithmetic] Why does `a[i]` compile to a single `[base + index*scale]` operand?
A: `a[i]` is defined as `*(a + i)`, and the scale is `sizeof` of the element, so the hardware addressing mode performs the pointer arithmetic.
Extra: `lea` would compute only the address `a + i`. A `mov` from it performs the actual dereference.

---

Q: [Ch03 / Pointer Arithmetic] Why can a callee not recover an array's length from its parameter?
A: The array decays to a pointer to its first element at the call, so only an address is copied and no length travels with it.
Extra: The length must be passed as a separate argument, typically `size_t n`.

---

Q: [Ch03 / Pointer Arithmetic] Given `int arr[10]`, why is `sizeof(arr)` 40 in the declaring function but `sizeof(a)` is 8 inside `void f(int *a)`?
A: In the declaring scope the name has not decayed, so `sizeof` sees the true array. Inside the callee, `a` is a pointer, so `sizeof` returns the pointer size.
Extra: An array and a pointer are different objects, and decay is what blurs them.

---

Q: [Ch03 / Pointer Arithmetic] Why does C allow forming `a + n` for an array of `n` elements?
A: One-past-the-end gives loops a stopping value, so `p != a + n` works for every `n`, including 0.
Extra: You may form and compare it but never dereference it.

---

Q: [Ch03 / Pointer Arithmetic] Is merely computing `a - 1` (no read or write) safe?
A: No. Forming a pointer before the array start or beyond one-past-the-end is already undefined behavior, even without access.
Extra: Only `a` through `a + n` are valid pointer values for an `n`-element array.

---

Q: [Ch03 / Pointer Arithmetic] Which input should you test first to expose `a + n - 1` bugs, and what breaks?
A: `n = 0`. Then `a + n - 1` forms `a - 1`, which is undefined behavior.
Extra: Empty input is the boundary where "last element" does not exist.

---

Q: [Ch03 / Pointer Arithmetic] A program with an out-of-range pointer runs clean under ASan. Does that prove the arithmetic is valid?
A: No. ASan catches out-of-bounds accesses, not merely out-of-range pointer values, so a bad pointer that is never dereferenced goes unreported.
Extra: The undefined behavior is still there, and an optimizer may exploit it.

---

Q: [Ch03 / Out-Parameters, const, NULL] Why does passing `&x` let a callee change the caller's `x`, given that C copies every argument?
A: The copied value is the address, so a write through the copy lands on the caller's original `x`.
Extra: C is pass-by-value everywhere. An out-parameter works because the value passed is itself a location.

---

Q: [Ch03 / Out-Parameters, const, NULL] Why return a status code and also deliver the result through an out-parameter?
A: A function has only one return value, so the return carries success or failure and the out-parameter carries the result.
Extra: This avoids encoding errors as in-band sentinel values that could also be legitimate results.

---

Q: [Ch03 / Out-Parameters, const, NULL] How does validating all pointers before any write give a useful contract?
A: If every check happens first, a failure returns before any output is touched, so "failure leaves outputs unchanged" holds.
Extra: Interleaving checks and writes can leave outputs half-updated on error.

---

Q: [Ch03 / Out-Parameters, const, NULL] Why might a NULL check placed after `*p` be deleted by the compiler?
A: Dereferencing NULL is UB, and the optimizer assumes UB never happens, so it infers `p` is non-NULL and drops the later check.
Extra: Put the check before the first dereference.

---

Q: [Ch03 / Out-Parameters, const, NULL] A function checks `if (!out) return -1;`. What bad pointers does this still not catch?
A: Any non-NULL invalid one, such as an out-of-bounds address, a dangling pointer, or an uninitialized garbage value.
Extra: A NULL check catches exactly one bad value out of many.

---

Q: [Ch03 / Out-Parameters, const, NULL] What does `const T *p` promise, and what does it not promise?
A: It promises the compiler will reject writes through `p`. It does not make the object read-only, since the object may still change through another name.
Extra: `const` constrains one access path at compile time and does not mark memory read-only.

---

Q: [Ch03 / Out-Parameters, const, NULL] What happens if you cast away `const` and modify an object that was defined `const`?
A: Undefined behavior.
Extra: Casting away `const` is only safe when the underlying object was not originally defined `const`.

---

Q: [Ch03 / Out-Parameters, const, NULL] Why can `array_sum(const int *a, size_t n)` not defend against a wrong `n`?
A: The callee has only an address and the number it was told, and it cannot verify that `n` matches the real allocation.
Extra: The caller's side of the contract is that `n` is accurate.

---

Q: [Ch03 / C Strings] A literal `"Alice"` has 5 characters. How many bytes does it occupy and why?
A: 6 bytes, because the compiler appends the terminating NUL.
Extra: Any string of length *n* needs *n + 1* bytes of storage.

---

Q: [Ch03 / C Strings] Why can `strlen` read past the end of an array?
A: No length is stored with the array, so `strlen` scans for a NUL, and if none is present it keeps reading.
Extra: A missing terminator turns a length query into an out-of-bounds read.

---

Q: [Ch03 / C Strings] Why is `strcpy` unsafe against a destination that is too small?
A: It stops only at a NUL in the source and has no way to learn the destination's capacity, so a larger source overflows the buffer.
Extra: The safety information (capacity) is simply absent from the call.

---

Q: [Ch03 / C Strings] Why does `sizeof dst` give the wrong capacity inside `void copy(char dst[64], ...)`?
A: The array parameter decays to `char *`, so `sizeof dst` is the pointer size (8), not 64.
Extra: Pass capacity explicitly as a `size_t` parameter.

---

Q: [Ch03 / C Strings] What is the hidden trap in `strncpy(dst, src, cap)` when `src` is at least `cap` bytes long?
A: It bounds the write but copies no terminator, so `dst` is left without a NUL and later string reads run off the end.
Extra: Bounded does not mean terminated. You must add the NUL yourself.

---

Q: [Ch03 / C Strings] `snprintf(dst, cap, "%s", src)` is memory-safe. Why might the result still be wrong?
A: It truncates silently, so unless you check that the return value `n >= cap`, you may keep using a cut-off string.
Extra: Memory-safe and correct are different properties.

---

Q: [Ch03 / C Strings] Why should binary data not be handled with string functions?
A: Binary data can legitimately contain 0 bytes, which string functions treat as the end, so you must track length explicitly and use `memcpy`.
Extra: NUL-terminated strings model text only.

---

Q: [Ch03 / C Strings] Why can truncating a string to fit a buffer corrupt it even when it is NUL-terminated?
A: Truncation counts bytes, not characters, so cutting UTF-8 text can split a multi-byte character and leave half of it.
Extra: Truncate at a character boundary when the text is multi-byte.

---

Q: [Ch03 / C Strings] A `memcpy` copies within one buffer to a region that overlaps the source. What is the outcome?
A: Undefined behavior, because `memcpy` requires non-overlapping source and destination.
Extra: Use `memmove` when the regions may overlap.

---

Q: [Ch03 / Pointer Arrays & Function Pointers] What is `argv`'s type, and what is guaranteed at `argv[argc]`?
A: `argv` is `char **`, pointing at slot 0 of an array of `char *`, and `argv[argc]` is `NULL`.
Extra: The NULL sentinel allows iterating arguments without using `argc`.

---

Q: [Ch03 / Pointer Arrays & Function Pointers] Why is `argv` a `char **` rather than an array type?
A: An array of `char *` decays to a pointer to its first element, and that element is a `char *`, so the decayed type is `char **`.
Extra: Decay adds exactly one level of `*` over the element type.

---

Q: [Ch03 / Pointer Arrays & Function Pointers] What is the out-parameter type for a function that delivers a `const char *` result, and why?
A: `const char **`, because an out-parameter for type `T` is `T *`, and here `T` is `const char *`.
Extra: This lets the callee change which string the caller's pointer refers to.

---

Q: [Ch03 / Pointer Arrays & Function Pointers] Sorting an array of `const char *` with `qsort`: what do the comparator's arguments actually point to?
A: To the elements themselves, so each argument is a pointer to a `const char *`, one more `*` than the element's own pointer depth.
Extra: `qsort` passes the address of each element, not the element's value.

---

Q: [Ch03 / Pointer Arrays & Function Pointers] Why is `return a - b;` a dangerous `qsort` comparator for `int`?
A: The subtraction can overflow, and signed overflow is undefined behavior.
Extra: Use `(a > b) - (a < b)`, which yields -1, 0, or 1 without overflow.

---

Q: [Ch03 / Pointer Arrays & Function Pointers] How does a call through a function pointer differ from a direct call at the machine level?
A: A direct call is `call label`, while a pointer call is `call reg`, so the target is chosen at run time but the register calling convention is the same.
Extra: The pointer only changes how the destination is found, not how arguments are passed.

---

Q: [Ch03 / Pointer Arrays & Function Pointers] Why can a `void *` not be dereferenced directly?
A: Its element type has been erased, so the compiler does not know the access width or interpretation.
Extra: Re-type it (e.g. cast to `int *`) before dereferencing.

---

Q: [Ch03 / Pointer Arrays & Function Pointers] How should you parse `int (*op)(int, int)`, and what simplifies it?
A: Start at the name and read outward: `op` is a pointer to a function taking two `int` and returning `int`. A `typedef` makes such declarations readable.
Extra: Reading left to right fails because the parentheses bind `*` to `op` first.
