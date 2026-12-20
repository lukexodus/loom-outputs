---
deck: Learning::c_posix_systems_programming
tags: [weave, ch00]
status: draft
---

Q: [Ch0 / Bits & Two's Complement] Why does the bit pattern `1100 1000` have no single "value" on its own?
A: A value only exists once you choose a width and a reading (unsigned, signed, hex shorthand, and so on). The switches are just on or off.
Extra: The same 8 switches read as 200 unsigned or −56 two's complement, and only the reader's choice makes one of those "the" value.

---

Q: [Ch0 / Bits & Two's Complement] Why does exactly one hex digit correspond to one nibble (4 bits)?
A: Because 16 = 2⁴, so each hex column's weight is a whole group of four binary columns.
Extra: That is why bytes convert to hex digit by digit with no arithmetic, whereas decimal has no such alignment with bits.

---

Q: [Ch0 / Bits & Two's Complement] In two's complement, what single change to the column weights explains how negative numbers are represented?
A: The top column's weight is negative, −2ⁿ⁻¹, and all other columns keep their positive weights.
Extra: Setting the top bit therefore subtracts a large amount, which is why that bit acts as a sign indicator.

---

Q: [Ch0 / Bits & Two's Complement] Negate `0x05` in 8-bit two's complement using the flip-and-add rule. What do you get?
A: `0xFB`. Flip `0x05` to `0xFA`, then add 1.
Extra: Check: 256 − 5 = 251 = `0xFB`, and negation is "subtract from 2ⁿ" because of the wrap.

---

Q: [Ch0 / Bits & Two's Complement] Why do results wrap modulo 2ⁿ in a fixed-width adder?
A: A fixed number of columns means the column past the top is dropped, which removes exactly 2ⁿ from the true result.
Extra: Wrapping is not a special mode but the direct consequence of having only n columns.

---

Q: [Ch0 / Bits & Two's Complement] Why can one hardware adder serve both unsigned and signed (two's complement) arithmetic?
A: The two readings of the same pattern differ by exactly 2ⁿ, and dropping a column also shifts the value by exactly 2ⁿ, so the same bit result is correct under either reading.
Extra: Example, 8-bit: `0xC8 + 0x64` → `0x2C`. That is 200+100 mod 256 = 44 unsigned, and also −56+100 = 44 signed.

---

Q: [Ch0 / Bits & Two's Complement] Why is wraparound "silent" in the stored result itself?
A: No switch in the result records that a column was dropped, so the surviving bits look like any other valid value.
Extra: Detecting it requires a separate signal; the CPU's C and O flags (ch00.it04) serve that purpose.

---

Q: [Ch0 / Bits & Two's Complement] Why does n-bit two's complement have one more negative value than positive (e.g. −128..127 in 8 bits)?
A: Zero uses one of the non-negative patterns (`0000 0000`). The pattern `1000 0000` (negative weight alone) has no positive counterpart.
Extra: The same asymmetry makes −2,147,483,648 in 32 bits unnegatable within the same width.

---

Q: [Ch0 / Bits & Two's Complement] Contrast: hardware addition vs. C's rules when a signed 32-bit `int` overflows. Which one promises wraparound?
A: The hardware wraps. C's signed-overflow rules do not promise wrapping, so the outcome is not defined by the language (ch02.it02).
Extra: "The CPU wraps" tells you what the machine does, not what a C program is guaranteed to do.

---

Q: [Ch0 / Bits & Two's Complement] In 8-bit two's complement, what is `0x7F + 0x01`, and why is the result surprising?
A: `0x80`, which reads as −128, so adding 1 to the largest positive value gives the most negative one.
Extra: The carry into the sign column turns a small step up into a jump across the whole range.

---

Q: [Ch0 / Memory as a Byte Array] Why is it the *reader* who chooses the width and interpretation of a value in memory?
A: The hardware only answers "read or write byte A," so wider values are assembled from adjacent bytes by whoever reads them.
Extra: Memory cells carry no type tags, so "this is a 4-byte signed int" exists only in the reading instruction or code.

---

Q: [Ch0 / Memory as a Byte Array] A 4-byte value is stored starting at address `0x2000`. Which addresses does it occupy?
A: `0x2000` through `0x2003`, the range A through A+N−1.
Extra: Off-by-one on this endpoint is a classic bug source; the next free byte is A+N, not A+N−1.

---

Q: [Ch0 / Memory as a Byte Array] On a little-endian machine, the 32-bit value `0x11223344` is stored at `0x2000`. What byte is at each address?
A: `0x2000`:`44`, `0x2001`:`33`, `0x2002`:`22`, `0x2003`:`11`.
Extra: Least significant byte goes at the lowest address.

---

Q: [Ch0 / Memory as a Byte Array] Why does reordering bytes change a multi-byte value?
A: Each byte position has its own place value, 256ⁱ, so a byte contributes different amounts depending on where it sits.
Extra: This is why endianness has to be agreed on whenever bytes cross between machines or files.

---

Q: [Ch0 / Memory as a Byte Array] Contrast: what does byte order reverse, and what does it leave alone?
A: It reverses the order of whole *bytes*; the two hex digits inside each byte keep their order.
Extra: `0x1234` stored little-endian appears as `34 12`, not `43 21`.

---

Q: [Ch0 / Memory as a Byte Array] Bytes `FE FF` sit at address A on a little-endian machine. What is the value read as a signed 16-bit integer?
A: −2. Little-endian assembly gives `0xFFFE`, which is −2 in 16-bit two's complement.
Extra: Read the same bytes as unsigned 16-bit and you would get 65,534, so the bytes never changed, only the reading.

---

Q: [Ch0 / Memory as a Byte Array] Bytes `01 00` are at address A. What is the 16-bit value on a little-endian machine versus a big-endian one?
A: Little-endian: 1 (`0x0001`). Big-endian: 256 (`0x0100`).
Extra: Same bytes, same width, different byte-order convention, so different value.

---

Q: [Ch0 / Memory as a Byte Array] Is an 8-byte value starting at `0x1004` aligned? What about one at `0x1008`?
A: `0x1004` is not aligned (not a multiple of 8). `0x1008` is aligned.
Extra: Quick check for 8-byte values: the last hex digit must be `0` or `8`.

---

Q: [Ch0 / Memory as a Byte Array] Why do misaligned multi-byte values cost extra work or get forbidden on some hardware?
A: They straddle the boundaries of the chunks hardware fetches in, so one logical access needs two physical ones, or the hardware refuses it.
Extra: Aligned starts guarantee the whole value sits inside one chunk.

---

Q: [Ch0 / Memory as a Byte Array] Refute: "Memory is made of named variables." What is a name, actually?
A: A name is the programmer's label for an address plus a width plus an interpretation.
Extra: The cells themselves have no names or types, so only the compiled code remembers what a name meant.

---

Q: [Ch0 / Shell & Build Loop] You edited `main.c`. What is the correct two-step habit, and why both steps?
A: Run `make`, then `./prog; echo $?`. The first rebuilds the binary and the second runs the new one and shows its status.
Extra: Skipping `make` runs the old binary, which is one of the most common "my change did nothing" traps.

---

Q: [Ch0 / Shell & Build Loop] A build prints many errors. Why read the *first* one, not the last?
A: Later errors often cascade from the first, so fixing it can remove several of them at once.
Extra: A missing `;` early can make the compiler misparse everything after it.

---

Q: [Ch0 / Shell & Build Loop] You can't tell which build stage is failing. What do you do?
A: Run `gcc -E`, `-S`, and `-c` separately and see which one stops.
Extra: The pipeline order is fixed (preprocess → compile → assemble → link), so the first stage that fails is the culprit.

---

Q: [Ch0 / Shell & Build Loop] When does `make` rebuild a target?
A: Only when one of its prerequisites is newer than the target.
Extra: This skips unchanged work, and it also means stale or wrong timestamps lead to wrong rebuild decisions.

---

Q: [Ch0 / Shell & Build Loop] What does `./prog; echo "done"; echo $?` print on the last line, assuming `prog` exits with 3?
A: `0`, the status of the `echo "done"` command, not `prog`.
Extra: `$?` holds only the **last** command's status, so read it immediately after the command you care about.

---

Q: [Ch0 / Shell & Build Loop] Why can an exit status only be 0 to 255, and what would `exit(256)` report?
A: The status is a single byte (8 bits), so it wraps modulo 256 and `exit(256)` reports 0.
Extra: This is the same fixed-width wrap from two's complement, which means a "failure" code can silently look like success.

---

Q: [Ch0 / Shell & Build Loop] A Makefile recipe line is indented with spaces and the build fails. What is the cause?
A: Recipe lines must begin with a Tab character; `make` does not accept spaces there.
Extra: This usually shows up as a "missing separator" error, so check the whitespace in the file.

---

Q: [Ch0 / Shell & Build Loop] Why is "it compiled without errors" not evidence the program is correct?
A: A clean compile only shows the code passed the compiler's syntax and type checks, not that its behavior matches your intent.
Extra: Verify by running the program and checking output and `$?`, as non-zero status means "something to report."

---

Q: [Ch0 / CPU & Flags] In the fetch-decode-execute cycle, why is the PC advanced during fetch?
A: So that by default the next cycle fetches the following instruction; only a jump overwrites the PC with a different address.
Extra: Sequential flow is the default, and control flow is the exception that rewrites the PC.

---

Q: [Ch0 / CPU & Flags] Why do programs `LOAD` values into registers and `STORE` them back instead of adding directly in memory?
A: Arithmetic happens near the registers, so operands are copied in, computed on, and copied out.
Extra: Registers are a few fast slots, while memory holds the long-lived data and the code.

---

Q: [Ch0 / CPU & Flags] Why does the CPU keep separate C and O flags rather than one "overflow" flag?
A: The same bit result has two readings (unsigned and signed), and a result can fit one reading while failing the other.
Extra: C answers "did the unsigned answer fit?" and O answers "did the signed answer fit?"

---

Q: [Ch0 / CPU & Flags] 8-bit `0xFF + 0x01` gives `0x00`. Which of Z, C, O are set?
A: Z=1 and C=1, O=0. The unsigned 256 doesn't fit, but signed −1 + 1 = 0 fits.
Extra: Same bits, but the unsigned reading overflowed and the signed reading did not.

---

Q: [Ch0 / CPU & Flags] 8-bit `0x7F + 0x01` gives `0x80`. What are S, C, and O?
A: S=1, C=0, O=1. Unsigned 127+1 = 128 fits, but signed 127+1 = 128 does not.
Extra: This is the mirror image of `0xFF + 0x01`: here only the signed reading overflowed.

---

Q: [Ch0 / CPU & Flags] An `ADD` sets C=1. The next flag-writing instruction produces a result that fits. What happens to C?
A: It is rewritten to reflect the new result alone, so it becomes 0.
Extra: Flags describe only the last flag-writing result, so test them before another such instruction runs.

---

Q: [Ch0 / CPU & Flags] Refute: "Variables live in the CPU." Where do they live, and what do registers hold?
A: Variables live at memory addresses, and registers hold temporary copies while the CPU works on them.
Extra: Registers are few and fast scratch space, while memory is the long array with addresses.

---

Q: [Ch0 / CPU & Flags] Refute: "The CPU runs a source line or a whole program at once." What really executes per cycle?
A: One machine instruction per cycle, so a single C line may take several, and half-finished states are observable between them.
Extra: This is why a debugger can stop between the load and the store of one statement.

---

Q: [Ch0 / CPU & Flags] What does the sequential fetch-decode-execute model predict well, and what does it not predict?
A: It predicts the program's visible *results*, but not timing.
Extra: Pipelining and reordering speed things up while preserving the same visible results, so the simple model stays valid for correctness.
