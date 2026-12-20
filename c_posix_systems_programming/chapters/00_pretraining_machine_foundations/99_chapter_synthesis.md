## Chapter 0 Synthesis: Pre-training: Machine Foundations

Everything below comes from the four unit anchors. Anything beyond them is labeled **[Assumption]** or **[Unverified]**.

### Cross-Unit Mental Model Map

```mermaid
graph TD
    A["Bit pattern: no value until width and reading are chosen"] --> B["Fixed number of columns: top column is dropped"]
    B --> C["Results wrap modulo 2^n, silently"]
    A --> D["Two's complement: one adder serves two readings"]
    C --> D
    A --> E["Memory: byte-addressed array of 1-byte cells"]
    E --> F["Reader chooses width and signedness"]
    F --> G["Little-endian order and alignment decide which bytes make the value"]
    E --> H["CPU fetch-decode-execute: PC reads instructions from memory"]
    H --> I["Registers: temporary copies via LOAD and STORE"]
    I --> J["Flags Z S C O describe the last flag-writing result"]
    C --> J
    D --> J
    K["Shell and build loop: preprocess, compile, assemble, link, make"] --> H
    K --> L["Exit status via echo $?: last command only, 0 to 255"]
    C -.-> L
```

The dashed edge from wraparound to exit status is an **[Unverified]** link. The anchors say only that status holds values 0 to 255, so the connection is an inference to test (see Problem 3).

### Side-by-Side Discrimination Table

| Confusable pair | Concept A | Concept B | How to tell them apart / failure mode |
| --- | --- | --- | --- |
| Unsigned vs two's complement reading | Top column weight is $+2^{n-1}$ (8-bit range 0–255) | Top column weight is $-2^{n-1}$ (8-bit range −128–127) | Same bits, different reading. Failure: quoting a value without saying which reading and width. |
| **C** flag vs **O** flag | C: the *unsigned* answer did not fit | O: the *signed* answer did not fit | They are separate questions about the same bits. Failure: checking C when the data is signed. |
| Hardware wrap vs C's rules | Hardware wraps modulo $2^n$ | C's signed-overflow rules do not promise that (deferred to ch02.it02) | Failure: assuming the hardware behavior is guaranteed in C source. |
| Name vs address | A name is a programmer's label for address + width + interpretation | An address is a plain number identifying one byte cell | Failure: imagining memory made of named variables. |
| Little- vs big-endian | Little-endian: least significant byte at the lowest address (your machines) | Big-endian: most significant byte at the lowest address | Byte order reverses *bytes*, not the hex digits inside a byte. |
| Aligned vs misaligned | Start address is a multiple of the width | Start address is not | Misaligned values straddle hardware chunk boundaries, so they cost extra work or are forbidden. |
| Register vs memory | A few fast slots inside the CPU; temporary copies | Long byte array holding both code and data | Variables live at memory addresses, not in the CPU. |
| PC vs data address | PC holds the address of the *next instruction* | A data address names a cell to read or write | Failure: thinking the CPU runs a whole program or source line at once. It runs one instruction per cycle. |
| `make` vs `gcc -E/-S/-c` | `make` rebuilds a target only when a prerequisite is newer | The `gcc` flags run one stage at a time | Use `make` in the normal loop. Use the flags to find which stage fails. |
| `$?` vs program output | Exit status: last command only, 0–255 | Text printed to the screen | Failure: running `echo $?` after another command has replaced it. |
| "Compiled" vs "correct" | Build finished without errors | Program does what you intended | Failure: reading "compiled without errors" as "correct." |

### Interleaved Practice Set

> [!question] **Problem 1: Bytes, order, and meaning**  
> The four bytes at addresses `0x2000` to `0x2003` are, in address order, `F6 FF FF FF`. The machine is little-endian.  
> (a) Is a 4-byte value starting at `0x2000` aligned?  
> (b) Read all four bytes as one 32-bit value. What are the hex, unsigned, and two's complement readings?  
> (c) Read only the byte at `0x2000` as an 8-bit value, both unsigned and signed.

> [!check]- Answer & Why  
> (a) Yes. The width is 4 and the last hex digit of the address is `0`, which is in `0 4 8 C`.  
> (b) Little-endian puts the least significant byte first, so the value is `0xFFFFFFF6`. Unsigned that is 4,294,967,296 − 10 = **4,294,967,286**. In two's complement the top column is negative, so it is **−10**.  
> (c) `0xF6` is **246** unsigned and **−10** signed (246 − 256).  
> Why: the bytes never changed. The reader chose the width and the signedness (Memory and Bits units).

> [!question] **Problem 2: Where do the bytes go?**  
> For each placement, give the address range the bytes occupy and say whether it is aligned: (i) a 4-byte value at `0x100C`; (ii) a 4-byte value at `0x1006`; (iii) an 8-byte value at `0x2008`.  
> Then, for (i), the four bytes in address order are `01 00 00 80`. What signed value do they hold, read little-endian as 32 bits?

> [!check]- Answer & Why  
> $N$ bytes starting at $A$ occupy $A$ through $A+N-1$.  
> (i) `0x100C`–`0x100F`, aligned (a multiple of 4).  
> (ii) `0x1006`–`0x1009`, **misaligned** (`6` is not in `0 4 8 C`), so it straddles chunk boundaries and costs extra work or is forbidden.  
> (iii) `0x2008`–`0x200F`, aligned (last digit `8`, within `0 8`).  
> Value: little-endian gives `0x80000001`. The top column is $-2^{31}$ and the lowest column adds 1, so the value is −2,147,483,648 + 1 = **−2,147,483,647**.

> [!question] **Problem 3: The build-loop mix-up**  
> You change `return 3;` to `return 7;` in `main.c`. You run `./prog; echo $?` and see `3`.  
> (a) What most likely happened, and what should you have run first?  
> (b) You then run `make`, then `ls`, then `echo $?`, and see `0`. Does that mean your program returns 0?  
> (c) You try `return 300;` and rebuild. Predict the status, and label how sure you are.

> [!check]- Answer & Why  
> (a) You ran the old binary. The rule is: something changed in a `.c` file → run `make`, **then** `./prog; echo $?`.  
> (b) No. `$?` holds the status of the **last** command only, and the last command was `ls`. Run `./prog; echo $?` instead.  
> (c) The status holds only values 0 to 255, so 300 cannot be reported as 300. **[Unverified]** If the status keeps the low 8 bits, as a modulo-256 wrap would, then 300 (`0x12C`) becomes `0x2C` = **44**. The anchors do not state this, so run it and check. A result of 44 would support the Bits unit's wraparound idea reaching the shell.

> [!question] **Problem 4: Trace one cycle sequence**  
> **[Assumption]** For this exercise, `LOAD`, add, and `STORE` each work on one byte (8 bits), and the add instruction writes the flags. Memory at `0x3000` holds `0x80`.  
> Run: `LOAD R0` from `0x3000` → add `R0` to itself → `STORE R0` to `0x3001`.  
> (a) What is in `R0` after the add?  
> (b) What are Z, S, C, and O?  
> (c) What byte lands at `0x3001`, and does it record that anything wrapped?  
> (d) If the next instruction is another flag-writing instruction, what happens to C and O?

> [!check]- Answer & Why  
> (a) `0x80 + 0x80 = 0x100`, which needs 9 columns, so the top column is dropped and `R0` = `0x00`.  
> (b) **Z = 1** (all zeros). **S = 0** (top bit is 0). **C = 1** (unsigned 128 + 128 = 256 does not fit in 0–255). **O = 1** (signed −128 + −128 = −256 does not fit in −128–127).  
> (c) `0x00`. The stored byte carries no marker of the wrap, so wraparound is silent. Only the flags noticed.  
> (d) Flags are rewritten by each flag-writing instruction, so they never accumulate. The old C and O are gone unless something acted on them first.

### Novel Transfer Challenge

> [!question] **The counter that never reaches 256**  
> A tiny logger keeps a 16-bit counter at `0x6000`. The bytes there are `FF 00`, in address order, on a little-endian machine. **[Assumption]** The code uses the same one-byte `LOAD`, add, and `STORE` as Problem 4:  
> `LOAD R0` from `0x6000` → add 1 to `R0` → `STORE R0` to `0x6000`.  
> (a) What 16-bit value is stored before the code runs, and what do you expect it to be after one run?  
> (b) What does the code actually leave at `0x6000` and `0x6001`, and what 16-bit value is that?  
> (c) After the add, what are Z, S, C, and O? Why does nothing visibly go wrong?  
> (d) Name two separate ideas from this chapter that explain the bug.  
> (e) After you edit the C source to fix it, what do you run next?

> [!check]- Answer & Why  
> (a) Little-endian puts the least significant byte at the lowest address, so the value is `0x00FF` = **255**. Adding 1 should give 256 (`0x0100`).  
> (b) The code reads and writes only the low byte. `0xFF + 1` drops the top column and gives `0x00`, so `0x6000` = `00` and `0x6001` is still `00`. The value is `0x0000` = **0**, not 256.  
> (c) **Z = 1, S = 0, C = 1, O = 0.** Unsigned 255 + 1 does not fit in 0–255, so C is set. Signed −1 + 1 = 0 fits, so O is clear. Nothing visibly fails because the wrap is silent. Only C recorded it, and the next flag-writing instruction would overwrite C.  
> (d) First, the reader chooses the width: the value is 2 bytes wide but was read as 1. Second, fixed-width wraparound: the dropped column is gone unless C is acted on before it is overwritten.  
> The fix is to carry the lost column into the byte at `0x6001`. **[Unverified]** The toy instruction set may or may not have an instruction that uses C directly. The chapter does not cover one, so do not assume it.  
> (e) Run `make`, **then** `./prog; echo $?`. Read the first error if the build fails, and do not insert another command before `echo $?`.
