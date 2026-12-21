## Paging by Hand

### Advance Organizer

**Goal.** Given an address your program uses and a small lookup table, work out which byte of physical memory it refers to.

**What you build on:**

- **Virtual Address Spaces (ch03.it01):** a program uses *virtual* addresses, which are translated to *physical* addresses (real locations in memory), and this keeps processes isolated.
- **Splitting a Number into Fields (ch00.it04):** a right shift (`>>`) extracts the upper bits of a number, and an AND mask (`&`) keeps the lower bits.
- **Bits, Bytes, and Hexadecimal (ch00.it01):** one hex digit stands for exactly 4 bits.

**When this procedure applies.** Use it when you know three things: the virtual address, the page size, and the table for the process that is using the address. This unit uses a page size of 4 KiB (4096 bytes) unless it says otherwise.

> [!question] Entry Prediction  
> Memory is cut into blocks of 4096 bytes (`0x1000` in hex). Virtual block 0 covers addresses `0x0000`–`0x0FFF`, block 1 covers `0x1000`–`0x1FFF`, and so on. Physical memory is cut up the same way. This table says where each of a process's blocks really lives:
>
| Virtual block | Physical block |
| --- | --- |
| 0 | 7 |
| 1 | 3 |
| 2 | 9 |
| 3 | 2 |
>
> Write down your guesses before opening the answer.
>
> 1. Which physical address does virtual address `0x1ABC` refer to?
> 2. The bytes at virtual `0x1FFF` and `0x2000` are next to each other. What are their physical addresses?

> [!check]- Answer & Why
>
> 1. **`0x3ABC`.** The address is in virtual block 1, which lives in physical block 3. It sits `0xABC` bytes from the start of its block, and it stays that far from the start after translation.
> 2. **`0x3FFF` and `0x9000`.** The first is the last byte of block 3. The second is the first byte of block 9. Neighbours in virtual memory are far apart physically.
>
> If you changed the `ABC` part, or answered `0x4000` for the second byte, the next section shows exactly where that reasoning goes wrong.

### Conceptual Why + Worked Example

#### Why memory is cut into blocks

The kernel could, in principle, record a physical location for every single byte. That record would be several times larger than the memory it describes, because each entry takes several bytes. So it records locations for whole blocks instead.

- A **page** is a fixed-size block of *virtual* addresses.
- A **frame** is a block of *physical* memory of the same size.

Both are **aligned**, meaning each starts at a multiple of its size: `0x0000`, `0x1000`, `0x2000`, and so on. Because all blocks are the same size, any page fits in any free frame.

Here is the table from your prediction drawn as a picture.

```mermaid
flowchart LR
    subgraph V["Process A: virtual pages"]
        V0["Page 0: 0x0000 to 0x0FFF"]
        V1["Page 1: 0x1000 to 0x1FFF"]
        V2["Page 2: 0x2000 to 0x2FFF"]
        V3["Page 3: 0x3000 to 0x3FFF"]
    end
    subgraph P["Physical memory: frames"]
        F2["Frame 2: 0x2000 to 0x2FFF"]
        F3["Frame 3: 0x3000 to 0x3FFF"]
        F7["Frame 7: 0x7000 to 0x7FFF"]
        F9["Frame 9: 0x9000 to 0x9FFF"]
    end
    V0 --> F7
    V1 --> F3
    V2 --> F9
    V3 --> F2
```

#### Naming the two parts of an address

Every virtual address answers two questions:

- **Which page?** This is the **virtual page number (VPN)**.
- **How far into that page?** This is the **offset**.

In arithmetic, this is division with remainder:

$$
\text{address} = \text{VPN} \times 4096 + \text{offset}, \qquad 0 \le \text{offset} < 4096
$$

Since $4096 = 2^{12}$, the offset is the lowest 12 bits and the VPN is everything above them. Twelve bits are exactly three hex digits.

#### The page table

A **single-level page table** is an array. You use the VPN as the index, and the slot holds the **physical frame number (PFN)**, which says which frame the page lives in.

Each process has its own table. The kernel fills it in, and address-translation hardware inside the CPU, called the **memory management unit (MMU)**, translates the program's addresses according to it.

#### Worked example: translate `0x2C5A`

In binary, with a space between the two fields:

```plaintext
0x2C5A  =  0010   1100 0101 1010
           VPN    offset (12 bits)
```

| Step | Calculation | Result | Why this step |
| --- | --- | --- | --- |
| 1. Get the offset | `0x2C5A & 0xFFF` | `0xC5A` | The mask `0xFFF` is twelve 1-bits, so it keeps the position inside the page. |
| 2. Get the VPN | `0x2C5A >> 12` | `0x2` | Shifting drops the offset and leaves the page number. |
| 3. Look up the frame | `table[0x2]` | `0x9` | This is the only step that uses the table. |
| 4. Find the frame's start | `0x9 << 12` | `0x9000` | Frame number times 4096 gives the frame's first byte. |
| 5. Add the offset | `0x9000 | 0xC5A` | **`0x9C5A`** | The same distance into the block, now in the frame. |

In step 5, OR (`|`) gives the same result as addition. The low 12 bits of `0x9000` are all zero, so the two numbers never have a 1 in the same position.

```mermaid
flowchart TD
    VA["Virtual address 0x2C5A"] -->|"shift right 12"| VPN["VPN = 0x2"]
    VA -->|"AND 0xFFF"| OFF["offset = 0xC5A"]
    VPN -->|"index into page table"| PFN["PFN = 0x9"]
    PFN -->|"times 4096"| PA["Physical address 0x9C5A"]
    OFF -->|"copied unchanged"| PA
```

#### Two traps

> [!warning] "The offset gets translated too"  
> It does not. The table has one slot per **page** and holds nothing about individual bytes. A page is placed into a frame as one whole block, so byte number `0xC5A` of the page is byte number `0xC5A` of the frame.

> [!warning] "Neighbouring pages live in neighbouring frames"  
> Nothing requires this. Each table slot is filled independently. Page 1 is in frame 3, but page 2 is in frame 9. Your program sees one unbroken range of addresses while the frames behind it are scattered.

#### Run it yourself

This program imitates the hardware using an ordinary array. Its "physical addresses" come from its own made-up table, not from your machine's real one.

```c
#include <stdio.h>

#define OFFSET_BITS 12
#define OFFSET_MASK 0xFFFu      /* twelve 1-bits; u means unsigned */
#define NPAGES      4

int main(void) {
    unsigned table[NPAGES] = {0x7, 0x3, 0x9, 0x2};  /* index VPN, value PFN */
    unsigned va[3] = {0x2C5A, 0x1FFF, 0x2000};

    for (int i = 0; i < 3; i++) {
        unsigned offset = va[i] & OFFSET_MASK;
        unsigned vpn    = va[i] >> OFFSET_BITS;
        if (vpn >= NPAGES) {    /* never read past the end of the table */
            printf("va 0x%04x: no slot for this page\n", va[i]);
            continue;
        }
        unsigned pa = (table[vpn] << OFFSET_BITS) | offset;
        printf("va 0x%04x  vpn %u  offset 0x%03x  pa 0x%04x\n",
               va[i], vpn, offset, pa);
    }
    return 0;
}
```

Compile with `gcc -Wall -Wextra page.c -o page`, then run `./page`:

```plaintext
va 0x2c5a  vpn 2  offset 0xc5a  pa 0x9c5a
va 0x1fff  vpn 1  offset 0xfff  pa 0x3fff
va 0x2000  vpn 2  offset 0x000  pa 0x9000
```

### Faded Example

Now a second process, B, with its **own** table:

| VPN | PFN |
| --- | --- |
| `0x0` | `0x4` |
| `0x1` | `0xB` |
| `0x2` | `0x5` |
| `0x3` | `0x8` |

> [!question] Faded A: fill in steps 2 to 4  
> Translate virtual address `0x1D07` for process B.
>
> 1. offset = `0x1D07 & 0xFFF` = `0xD07`
> 2. VPN = ______
> 3. PFN = ______
> 4. physical address = ______
>
> Then: where does the **same** virtual address lead in process A?

> [!check]- Answer & Why  
> 2. VPN = `0x1D07 >> 12` = `0x1`.  
> 3. PFN = B's `table[1]` = `0xB`.  
> 4. Physical = `(0xB << 12) | 0xD07` = **`0xBD07`**.
>
> In process A, page 1 is in frame 3, so the result is **`0x3D07`**. The same virtual address reaches different memory because each process is translated through its own table. This is how isolation works in practice.

> [!question] Faded B: decimal input, fewer hints  
> Translate virtual address **9000** (decimal) for process B.
>
> 1. VPN and offset, using division by 4096: ______
> 2. PFN: ______
> 3. physical address, in decimal and in hex: ______

> [!check]- Answer & Why
>
> 1. $9000 = 2 \times 4096 + 808$, so VPN = 2 and offset = 808.
> 2. B's `table[2]` = 5.
> 3. $5 \times 4096 + 808 = 21288$, which is **`0x5328`**.
>
> Division with remainder and shift-and-mask are the same split. You cannot read the fields off the decimal digits, but in hex (`0x2328`) they are visible: page `2`, offset `328`.

### Boundary Conditions & Failure Modes

#### A different page size moves the split

For a page size of $2^k$ bytes, the offset is $k$ bits wide, the mask is `(1 << k) - 1`, and the shift is `k`.

| Page size | Offset bits $k$ | Mask |
| --- | --- | --- |
| 4 KiB | 12 | `0xFFF` |
| 16 KiB | 14 | `0x3FFF` |
| 2 MiB | 21 | `0x1FFFFF` |

With 16 KiB pages, address `0x2C5A` is in page **0**, not page 2, at offset `0x2C5A`. The table is also a different one, because each slot now covers 16 KiB.

Page size depends on the hardware and how the system is set up, and some machines use more than one size at once. On Linux, `getconf PAGE_SIZE` prints the ordinary page size.

#### One access can touch two pages

Take a 4-byte value starting at virtual `0x1FFE` in process A. Its first two bytes are at physical `0x3FFE`–`0x3FFF`. Its last two are at `0x9000`–`0x9001`. Translating only the starting address and assuming the other three bytes follow it gives the wrong answer.

#### A page may have no translation

Process A's example table has four slots, so address `0x5000` (page 5) has nothing to look up. The procedure has no answer here, and you must not invent one. What the machine does in this situation is the next unit's subject.

#### A flat table gets large

With 32-bit addresses and 4 KiB pages there are $2^{32} / 2^{12} = 2^{20}$ pages, about a million. At 4 bytes per slot, that is **4 MiB of table per process**, even for a tiny program. With 48-bit addresses and 8-byte slots, it would be 512 GiB. The single-level table is the right model for learning translation, but large address spaces need a more economical layout, covered later in this chapter.

### Exit Check (Unassisted Problem & Transfer)

Work these on paper without scrolling up.

> [!question] Unassisted problem  
> Page size is 4 KiB. Process C has this table:
>
| VPN | PFN |
| --- | --- |
| `0x0` | `0x1C` |
| `0x1` | `0x06` |
| `0x2` | `0x1D` |
| `0x3` | `0x40` |
>
> 1. Translate virtual `0x3FF0`.
> 2. Translate virtual `0x0004`.
> 3. Translate virtual 5000 (decimal).
> 4. Which virtual address reaches physical `0x1D0AB`?
> 5. A 4-byte value starts at virtual `0x0FFE`. List the physical address of each byte.

> [!check]- Answer & Why
>
> 1. **`0x40FF0`.** Page 3 is in frame `0x40`, and offset `0xFF0` is copied.
> 2. **`0x1C004`.** The offset is `0x004`, and it must keep all three hex digits. Writing `0x1C4` would name a different byte in a different frame.
> 3. $5000 = 1 \times 4096 + 904$. The physical address is $6 \times 4096 + 904 = 25480$, or **`0x6388`**.
> 4. **`0x20AB`.** Split the physical address into frame `0x1D` and offset `0x0AB`. Search the table for the slot holding `0x1D`, which is page 2. Going backwards takes a search because the table is indexed by VPN, not by frame.
> 5. **`0x1CFFE`, `0x1CFFF`, `0x06000`, `0x06001`.** The first two bytes are in page 0 and the last two are in page 1, so each page needs its own lookup.

> [!question] Transfer 1: audit a translation log  
> A debugging tool recorded these translations for one process. Page size is 4 KiB, and its table did not change during the recording.
>
> 
>
```plaintext
line 1:  va 0x4123  pa 0x9123
line 2:  va 0x4FF0  pa 0x9FF0
line 3:  va 0x5000  pa 0x2000
line 4:  va 0x5A3C  pa 0x2A3D
line 5:  va 0x4008  pa 0x7008
```
>
> Which lines cannot be right? Which table entries can you recover? Justify each answer.

> [!check]- Answer & Why
>
> - **Lines 1 and 2 agree:** both say page 4 is in frame 9.
> - **Line 3 is consistent:** page 5 is in frame 2. Page 5 following page 4 does not require frame 2 to follow frame 9.
> - **Line 4 is impossible:** the virtual offset is `0xA3C` but the physical offset is `0xA3D`. Translation never changes the offset. The frame number does agree with line 3.
> - **Line 5 conflicts with lines 1 and 2:** it puts page 4 in frame 7. One unchanged table slot cannot hold both 9 and 7. Since two records say 9, line 5 is the likely error, although the log alone does not prove which side is wrong.
>
> Recovered entries: `table[4] = 0x9` (assuming line 5 is the bad record) and `table[5] = 0x2`.

> [!question] Transfer 2: a new page size  
> A machine uses **8 KiB** pages, and slot 3 of the table holds frame 5. Translate virtual `0x7ABC`.

> [!check]- Answer & Why  
> $8192 = 2^{13}$, so the offset is **13 bits** and the mask is `0x1FFF`.
>
> - offset = `0x7ABC & 0x1FFF` = `0x1ABC`
> - VPN = `0x7ABC >> 13` = 3
> - physical = `(5 << 13) | 0x1ABC` = `0xA000 + 0x1ABC` = **`0xBABC`**
>
> The split no longer falls between hex digits, so copying the last three digits is not a method here. It gives no reliable way to find the page number. Work from the page size every time.

### Retention Anchors

**Decision trigger.** When you see a virtual address, ask first: *what is the page size, and whose table is this?*

**The procedure:** split, look up, rejoin.

```plaintext
offset = va & (page_size - 1)
vpn    = va >> k                      where page_size = 2^k
pa     = (table[vpn] << k) | offset
```

**Invariants** (statements that must hold for every successful translation):

- The virtual and physical addresses have the same offset.
- With an unchanged table, every address in one page goes to the same frame.
- The table belongs to a process, so a virtual address on its own does not identify a physical byte.

| Error trap | Correction |
| --- | --- |
| Changing the offset | Only the page number is replaced by a frame number. |
| Assuming the next page is in the next frame | Look up every page separately. |
| Using a 12-bit offset everywhere | The offset width comes from the page size. |
| Dropping zeros from the offset | With 4 KiB pages, keep all three hex digits. |
| Translating only the first byte of a multi-byte value | Check whether it crosses a page boundary. |
