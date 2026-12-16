---
deck: Learning::digital_logic_computer_architecture
tags: [weave, ch00]
status: draft
---

Q: [Ch0 / Binary Place Value] Why does the greedy method (heaviest weight first, subtract when it fits) always produce a valid bit pattern?
A: Every weight is exactly one more than the sum of all lighter weights, so if a weight fits, the lighter ones alone could never have covered that amount.
Extra: $1+2+4 = 7 = 8-1$. Once the lighter weights can't reach it, taking the heavier weight is forced.

---

Q: [Ch0 / Binary Place Value] How many distinct patterns do 8 bits give, and what is the largest unsigned value?
A: 256 patterns, with a largest value of 255 ($2^8-1$).
Extra: The all-zeros pattern uses one of the $2^n$ patterns for the value 0, so counting tops out at $2^n-1$.

---

Q: [Ch0 / Binary Place Value] Write 37 as bits with the heaviest-to-lightest method, and show the check that tells you it worked.
A: `100101`. 32 fits (5 left), 16 and 8 don't, 4 fits (1 left), 2 doesn't, 1 fits (0 left).
Extra: The leftover must end at 0. A nonzero leftover means you skipped a weight or ran out of bits.

---

Q: [Ch0 / Binary Place Value] Read `10110` as an unsigned number. Where do you write the weights, and what goes wrong if you write them left-to-right as 1, 2, 4, …?
A: Write them from the right ($16,8,4,2,1$) to get $16+4+2=22$. Left-to-right weights give $1+4+8=13$, which is wrong.
Extra: The rightmost bit is the 1s place, as in decimal.

---

Q: [Ch0 / Binary Place Value] Why can't you say `1010` "is" ten without further context?
A: A bit pattern is only a pattern. Ten comes from an agreed encoding (here, unsigned binary place value).
Extra: The same bits could be a signed number, a character, or part of an instruction, depending on the encoding.

---

Q: [Ch0 / Binary Place Value] Adding one bit to a label changes how many patterns you have. Why?
A: It doubles them, because every existing pattern can be extended with a 0 or a 1.
Extra: The same fact makes each place weight double the weight on its right.

---

Q: [Ch0 / Hexadecimal] Why do you group bits by 4 from the right, not from the left, when converting to hex?
A: Grouping from the right aligns groups with bit 0, so each group's place values line up with one hex digit. Grouping from the left shifts every group when the length isn't a multiple of 4.
Extra: $1\,1010\,0111$ grouped from the right is `0x1A7`. Grouped from the left it becomes `1101 0011 1`, which is wrong.

---

Q: [Ch0 / Hexadecimal] Convert `1011001011` to hex.
A: `0x2CB`. Group from the right as `10 | 1100 | 1011`, pad the leading group to `0010`, and name the digits 2, C, B.
Extra: Check: $2\cdot256 + 12\cdot16 + 11 = 715$, which equals the binary value.

---

Q: [Ch0 / Hexadecimal] Expand `0x0A` and `0x4F` to bits. Why must each digit expand to exactly 4 bits?
A: `0000 1010` and `0100 1111`. Each hex digit stands for a fixed 4-bit group.
Extra: Dropping leading zeros inside a number changes the width and shifts the positions of the other digits.

---

Q: [Ch0 / Hexadecimal] Why is `0x10` sixteen, not ten?
A: The `0x` prefix says base 16, so the digits mean $1\times16 + 0 = 16$.
Extra: Reading hex digits with decimal place values is the classic error.

---

Q: [Ch0 / Hexadecimal] Does writing a value in hex instead of binary change what is stored?
A: No. Hex is only a shorter notation for the same bits.
Extra: This is like writing "16" versus "sixteen". The storage holds the same pattern either way.

---

Q: [Ch0 / Hexadecimal] In a 32-bit value, which hex digit and which bit within it hold bit 13?
A: Digit 3 (counting from the right, starting at 0), bit 1 inside that digit. $13 \div 4 = 3$ remainder 1.
Extra: The quotient picks the digit and the remainder picks the position inside it. This is the group/position split with a group size of 4.

---

Q: [Ch0 / Hexadecimal] Why is the MSB of a 32-bit value bit 31, not bit 32?
A: Bits are numbered from 0 at the LSB, so $n$ bits occupy positions $0$ to $n-1$.
Extra: The same convention puts the MSB of a byte at bit 7.

---

Q: [Ch0 / Powers of Two] Why do 64 items need 6 bits, not 7?
A: The labels run 0 to 63, and $2^6 = 64$ patterns is exactly enough.
Extra: Compare 100 items. $2^6 = 64 < 100$, so you need $2^7 = 128$, which is 7 bits.

---

Q: [Ch0 / Powers of Two] If you double the number of items to label, how does the label width change?
A: It grows by exactly one bit, not double.
Extra: Each added bit doubles the patterns, so the width grows with $\log_2$ of the count.

---

Q: [Ch0 / Powers of Two] A byte-addressed memory is 4 GiB. How many address bits does it need?
A: 32 bits. $4\text{ GiB} = 2^2 \times 2^{30} = 2^{32}$ bytes.
Extra: When you multiply sizes, add the exponents. Don't treat GiB as $10^9$.

---

Q: [Ch0 / Powers of Two] Contrast 1 KiB with 1000 bytes. Which is correct for a binary memory size, and why?
A: 1 KiB $= 2^{10} = 1024$ bytes. Binary sizes are powers of two because addresses are bit patterns.
Extra: Treating 1 KiB as 1000 bytes makes every size calculation drift away from the address-bit count.

---

Q: [Ch0 / Bit Fields] Item 50 is in groups of 8. Which group is it in, and what is its position within the group?
A: Group 6, position 2. $50 = 110\,010_2$, so the high field `110` is 6 and the low field `010` is 2.
Extra: Check: $8\times6+2 = 50$.

---

Q: [Ch0 / Bit Fields] Why is $\text{number} = 2^k \times \text{high} + \text{low}$ when the low field is the bottom $k$ bits?
A: Each high bit's weight is $2^k$ times its weight within the high field, because weights double per place. The low bits supply only values below $2^k$.
Extra: This is the place-value rule from the first unit applied to a field.

---

Q: [Ch0 / Bit Fields] Why can you slice bits to find the group for groups of 8 but not for groups of 10?
A: 8 is a power of two, so the high bits are exactly the group number. 10 isn't, so no bit boundary matches it and you must divide.
Extra: Slicing works only for group sizes of $2^k$.

---

Q: [Ch0 / Bit Fields] 1024 items are in groups of 16. How wide is the label, and how is it split into group and position?
A: 10 bits total: low 4 bits for the position (16 per group) and high 6 bits for the group (64 groups).
Extra: High width + low width = total width, and $2^6\times2^4 = 2^{10}$.

---

Q: [Ch0 / Memory as Numbered Bytes] Contrast an address with a value. What happens to each when you store a new number in a location?
A: The address (where) stays the same, and the value (what) changes.
Extra: Mixing them up leads to treating the address as data.

---

Q: [Ch0 / Memory as Numbered Bytes] Why can the start of element $i$ in an array be calculated directly as base + $i \times$ size?
A: The elements are equal-sized and packed with no gaps, so skipping $i$ of them skips exactly $i\times\text{size}$ bytes.
Extra: Without equal size or packing, you'd have to walk the elements one by one.

---

Q: [Ch0 / Memory as Numbered Bytes] An array of 4-byte words starts at `0x2000`. What is the address of element 5?
A: `0x2014`. $5\times4 = 20 = \text{0x14}$, and `0x2000 + 0x14 = 0x2014`.
Extra: Convert the offset to hex before adding it.

---

Q: [Ch0 / Memory as Numbered Bytes] Why are 4-byte neighbors at `0x1000`, `0x1004`, `0x1008`, not `0x1001`, `0x1002`?
A: Each word occupies 4 bytes (`0x1000`–`0x1003`), so the next word starts right after its last byte.
Extra: A multi-byte word is named by its lowest address.

---

Q: [Ch0 / Memory as Numbered Bytes] Why does a 4-byte-aligned base address make every element of a 4-byte array aligned?
A: Each element address is base $+ 4i$, and a multiple of 4 plus a multiple of 4 is still a multiple of 4.
Extra: A misaligned base shifts every element across the boundary.

---

Q: [Ch0 / Memory as Numbered Bytes] The word `0x12345678` is stored at `0x1000`. Can you say which byte is at address `0x1000`?
A: Not without knowing the machine's byte order. It could be `0x78` (little-endian) or `0x12` (big-endian).
Extra: Byte order, misaligned-access behavior, and word size all depend on the machine.

---

Q: [Ch0 / State and Trace Tables] How do consecutive rows in a trace table relate, and how does that help you catch mistakes?
A: The "after" state of one row must equal the "before" state of the next. A mismatch means a row was filled in wrongly.
Extra: This works as a consistency check on your own trace.

---

Q: [Ch0 / State and Trace Tables] Contrast a memory read with a memory write in a trace.
A: A read copies a value out and leaves memory unchanged. Only a write changes memory.
Extra: In the trace, a read row has identical before and after memory.

---

Q: [Ch0 / State and Trace Tables] A loop reads `a[i]` for $i=0..3$ from 4-byte elements at base `0x3000`. List the addresses in order.
A: `0x3000`, `0x3004`, `0x3008`, `0x300C`.
Extra: The spacing equals the element size, and `C` is 12 in hex.

---

Q: [Ch0 / State and Trace Tables] In `sum += a[i]`, which accesses belong in the array address trace?
A: Only the read of `a[i]`. The name `sum` is not an array access.
Extra: Counting every variable name as a memory access is the common trap.

---

Q: [Ch0 / State and Trace Tables] Why might a source-level trace not match the exact memory accesses the hardware performs?
A: A source-level trace shows logical accesses. A compiler may keep values in processor registers and skip some memory reads.
Extra: Use the trace to predict logical behavior, not as an exact hardware log.

---

Q: [Ch0 / Time and Clock Rates] What is the period of a 2 GHz clock, in ns and in ps?
A: 0.5 ns, which is 500 ps. Period (ns) $= 1\div$ rate (GHz).
Extra: $1\text{ ns} = 1000\text{ ps}$.

---

Q: [Ch0 / Time and Clock Rates] A 10 ns memory delay costs how many cycles at 2 GHz, and at 4 GHz? Why do they differ?
A: 20 cycles at 2 GHz ($10 \div 0.5$) and 40 cycles at 4 GHz ($10 \div 0.25$).
Extra: A higher clock rate shortens the period, so the same delay in ns spans more ticks.

---

Q: [Ch0 / Time and Clock Rates] A signal takes 1.2 ns and the clock period is 0.5 ns. How many cycles, and why round that way?
A: 3 cycles. $1.2\div0.5 = 2.4$, rounded up.
Extra: The result is only usable at a tick, so you wait for the next full tick after the delay.

---

Q: [Ch0 / Weighted Averages] 95% of accesses take 1 ns and 5% take 100 ns. What is the average, and which case dominates it?
A: $0.95\times1 + 0.05\times100 = 5.95$ ns. The rare 100 ns case supplies 5 of the 5.95 ns.
Extra: A rare but very costly case can still dominate the total.

---

Q: [Ch0 / Weighted Averages] Why is the midpoint of 1 ns and 100 ns (50.5 ns) the wrong average for the 95%/5% mix?
A: The midpoint equals the average only when both cases occur equally often. Here the weights pull the average toward the more frequent 1 ns case.
Extra: Average $=\sum \text{fraction}\times\text{cost}$, not the middle of the range.

---

Q: [Ch0 / Weighted Averages] Why can't an average of 5.95 ns guarantee that every access finishes within 10 ns?
A: An average hides the worst case. Individual accesses can still take 100 ns.
Extra: Deadlines need the worst case, not the mean.

---

Q: [Ch0 / Weighted Averages] The same hardware runs a workload that hits only 80% of the time. What is the average, and what does it show?
A: $0.8\times1 + 0.2\times100 = 20.8$ ns, about 3.5× worse than the 5.95 ns average at a 95% hit rate.
Extra: An average is only as representative as the mix it was measured on.
