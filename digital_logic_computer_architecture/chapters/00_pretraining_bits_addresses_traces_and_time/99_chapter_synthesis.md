## Chapter 0 Synthesis: Pre-training: Bits, Addresses, Traces, and Time

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Bits with agreed place values"] --> B["n bits give 2^n patterns"]
    A --> C["Group 4 bits into 1 hex digit"]
    C --> D["Byte: 8 bits, 2 hex digits"]
    B --> E["Bit fields: high bits pick group, low bits pick position"]
    D --> F["Memory: one address names one byte"]
    E --> F
    F --> G["Element address = base + index x size"]
    G --> H["Trace table: ordered reads, writes, state changes"]
    E --> I["Classify each access by block or group"]
    H --> I
    I --> J["Fraction of accesses in each case"]
    J --> K["Weighted average cost"]
    L["Clock rate sets period"] --> M["Delay in ns becomes cycles, rounded up"]
    M --> K
```

The chain to remember is that **bits name things, addresses locate them, traces record what gets touched, and time says what that costs.**

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| Pattern count $2^n$ vs. largest value $2^n - 1$ | Asking how many things can be named | Asking for the biggest unsigned number | Off by one, because zero uses a pattern |
| Bits needed vs. number of items | Sizing a field: smallest $n$ with $2^n \ge N$ | Counting what must be named | Doubling the bits when the items double |
| Address vs. value | Asking *where* a byte is | Asking *what* it holds | Changing an address when only the content changed |
| Element index vs. byte address | Saying which element, as in `a[3]` | Saying where it starts: base $+ 3 \times$ size | Stepping by 1 through 4-byte elements |
| Bit slicing vs. division | The group size is $2^k$, so take the low $k$ bits | Any group size, using quotient and remainder | Slicing for a group size such as 10 |
| Read vs. write | A value is copied out of memory | A value in memory is replaced | Letting a read change memory, or logging register-only work as an access |
| Delay in ns vs. delay in cycles | Stating physical time | Counting clock ticks at a given rate | Comparing cycle counts across different clock rates |
| Weighted average vs. midpoint | Cases occur with different frequencies | Only two cases, occurring equally often | Treating a rare case as half the work |

### Interleaved Practice Set

> [!question] Problem 1: The same loop, a different start  
> A loop reads an array of eight 4-byte elements in order, starting at base `0x40`. The first access to each 16-byte block takes 50 ns. Every other access takes 2 ns. No block has been accessed before the loop starts, and the clock is 2 GHz.
>
> 1. What is the average access time in ns and in cycles?
> 2. What changes if the base is `0x48`?

> [!check]- Answer & Why  
> **Base `0x40`.** The addresses are `0x40, 0x44, 0x48, 0x4C, 0x50, 0x54, 0x58, 0x5C`. A 16-byte block has $2^4$ bytes, so the low hex digit is the position and the digits above it are the block. That gives blocks 4 and 5.
>
> There are 2 slow and 6 fast accesses:
>
> $$
> \frac{2(50) + 6(2)}{8} = 14 \text{ ns}
> $$
>
> The period is 0.5 ns, so the average is **28 cycles**.
>
> **Base `0x48`.** The addresses run from `0x48` to `0x64`, which touches blocks 4, 5, and 6:
>
> $$
> \frac{3(50) + 5(2)}{8} = 20 \text{ ns} = 40 \text{ cycles}
> $$
>
> **Why it matters:** both bases are 4-byte aligned and the loop does the same number of reads. Only the position relative to the block boundaries changed.

> [!question] Problem 2: One byte, two fields  
> A system has 40 sensors, labeled 0 to 39. Each message is one byte. The low bits hold the sensor ID, using as few bits as possible, and the remaining high bits hold a status code.
>
> How many status codes are possible? Is the message `0xAB` valid?

> [!check]- Answer & Why  
> Since $2^5 = 32 < 40 \le 2^6 = 64$, the ID needs **6 bits**. That leaves 2 bits, so there are **4 status codes**.
>
> `0xAB` is `1010 1011`. Split it as `10 | 101011`:
>
> - Status is `10`, which is 2.
> - Sensor ID is $32 + 8 + 2 + 1 = 43$.
>
> The message is **invalid**, because there is no sensor 43. A 6-bit field has 64 patterns, but this system gives meaning to only 40 of them.
>
> The split falls inside a hex digit, so you must expand to bits before slicing.

> [!question] Problem 3: What did memory see?  
> Array `a` holds 4-byte integers at base `0x1008`, with `a[0] = 9` and `a[1] = 7`. The variables `x` and `y` are kept inside the processor.
>
> 
>
```c
x = a[1];
a[0] = x + a[0];
x = x + 1;
y = a[0];
```
>
> Give the memory access trace and the final state. Then write `y` in hex.

> [!check]- Answer & Why
>
| Statement | Memory accesses | `x` | `y` | `a[0]` | `a[1]` |
| --- | --- | --- | --- | --- | --- |
| Start | none | ? | ? | 9 | 7 |
| `x = a[1]` | Read `0x100C` | 7 | ? | 9 | 7 |
| `a[0] = x + a[0]` | Read `0x1008`, then write `0x1008` | 7 | ? | 16 | 7 |
| `x = x + 1` | none | 8 | ? | 16 | 7 |
| `y = a[0]` | Read `0x1008` | 8 | 16 | 16 | 7 |
>
> `y` is **`0x10`**, which means sixteen, not ten.
>
> Changing `x` does not change `a[1]`, because the read made a copy. Which of the four bytes at `0x1008` to `0x100B` holds the `0x10` depends on the machine's byte order.

> [!question] Problem 4: Mapping a region  
> A 4 KiB memory region starts at `0x3000`.
>
> 1. What is its last byte address?
> 2. How many 4-byte words fit in it?
> 3. If it is divided into 256-byte chunks, which chunk and position hold address `0x3A7C`?

> [!check]- Answer & Why
>
> 1. 4 KiB is $2^{12}$ = `0x1000` bytes. The last address is `0x3000 + 0x1000 - 1` = **`0x3FFF`**.
> 2. $2^{12} / 2^2 = 2^{10}$ = **1,024 words**.
> 3. The offset in the region is `0xA7C`. A 256-byte chunk uses the low 8 bits, or two hex digits. That gives **chunk 10** (`0xA`) and **position 124** (`0x7C`).
>
> The "minus 1" is there because the first byte is at offset 0.

### Novel Transfer Challenge

> [!question] Drawing on a tiny screen  
> A black-and-white screen is 64 pixels wide and 32 pixels tall. Each pixel is 1 bit. Pixels are stored row by row, starting at address `0x100`. Within a byte, the leftmost pixel is bit 0.
>
> A program turns on the pixels in **column 10, rows 2, 3, and 4**. For each pixel, it reads the byte, sets one bit, and writes the byte back. The three bytes it will touch currently hold `0x00`, `0x81`, and `0x04`, in row order.
>
> Each read or write takes 15 ns, the clock is 0.5 GHz, and each access takes a whole number of cycles. Accesses happen one at a time. Ignore the time needed to set the bit.
>
> 1. How many bytes does the screen occupy?
> 2. Which addresses and which bit are touched?
> 3. What are the new byte values?
> 4. How many cycles do the memory accesses take?
> 5. Why not write the new pixel without reading first?

> [!check]- Answer & Why  
> **1. Size.** $64 \times 32 = 2^6 \times 2^5 = 2^{11}$ bits. Dividing by $2^3$ gives $2^8$ = **256 bytes**, from `0x100` to `0x1FF`.
>
> **2. Location.** The pixel number is $\text{row} \times 64 + \text{column}$. Divide by 8: the quotient is the byte offset and the remainder is the bit.
>
| Row | Pixel number | Byte offset, bit | Address | Before | After |
| --- | --- | --- | --- | --- | --- |
| 2 | 138 | 17, bit 2 | `0x111` | `0x00` | `0x04` |
| 3 | 202 | 25, bit 2 | `0x119` | `0x81` | `0x85` |
| 4 | 266 | 33, bit 2 | `0x121` | `0x04` | `0x04` |
>
> The addresses are 8 apart because one row is 64 bits, or 8 bytes.
>
> **3. Values.** Bit 2 has weight 4. Add 4 only if that bit is currently 0. In row 4 it is already 1, so the value stays the same, although the program still writes it.
>
> **4. Time.** The period is 2 ns. Each access needs $15 / 2 = 7.5$, rounded up to **8 cycles**. Three reads and three writes make $6 \times 8$ = **48 cycles**, or 96 ns.
>
> Rounding only the 90 ns total would give 45 cycles, which is wrong because each access occupies whole cycles.
>
> **5. Why read first.** An address names a whole byte, which here holds 8 pixels. Writing `0x04` to `0x119` would set the target pixel but erase the two pixels already on in `0x81`.
