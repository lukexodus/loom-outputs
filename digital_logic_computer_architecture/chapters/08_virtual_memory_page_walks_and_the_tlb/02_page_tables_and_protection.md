## Page Tables and Protection

### Advance Organizer

**Goal.** Given a single-level page table and a list of memory accesses, decide for each access whether it succeeds or **faults** (is refused, so no physical address is produced), give the physical address or the reason, and estimate the table's size.

**Prerequisite refresher.** A virtual address splits into a **virtual page number (VPN)** and an **offset** within the page, and translation replaces the VPN with a **physical frame number (PFN)** while keeping the offset unchanged.

**When this applies.** Every time a running program touches memory on a machine that uses virtual memory: fetching an instruction, reading data, or writing data. Memory is still a row of numbered bytes; translation only decides *which number* reaches it.

**Toy machine used throughout**

| Property | Value |
| --- | --- |
| Virtual address | 16 bits (4 hex digits) |
| Page and frame size | 4 KiB = `0x1000` bytes |
| Offset | low 12 bits (last 3 hex digits) |
| VPN | top 4 bits (first hex digit) |
| Virtual pages | $2^4 = 16$ |
| Physical frames | 16 (PFN is 1 hex digit) |

> [!question] Entry Prediction  
> Two rows of a translation table:
>
| VPN | Present | Write allowed | PFN |
| --- | --- | --- | --- |
| `3` | 1 | 0 | `B` |
| `6` | 0 | 1 | `9` |
>
> A naive translator just swaps the first hex digit for the PFN. Which of these should yield a physical address: (a) read `0x3A7C`, (b) write `0x3A7C`, (c) read `0x6008`?

> [!check]- Answer & Why  
> Only **(a)**, giving `0xBA7C`.
>
> (b) is refused because this page may not be written. The naive swap would let the write overwrite protected bytes.
>
> (c) is refused because the entry is marked not present, so the `9` in it means nothing. The naive swap would read frame 9, which might now belong to another program.
>
> Translation is therefore a **lookup followed by checks**.

### Conceptual Why + Worked Example

#### 1. Page-table lookup

A **page table** is an array with one **entry** per virtual page. The **operating system** (OS, the software that manages the machine and its programs) writes the entries. The hardware reads them on each access. An ordinary program cannot edit its own table.

**Page-table lookup** means using the VPN as the array index. Nothing is searched: VPN `3` selects entry number 3, just as `a[3]` selects an array element. The VPN therefore does not need to be stored inside the entry.

Each running program has its own table. A program can reach only the frames that its table lets it reach, which keeps programs apart.

**The table holds no program data.** An entry holds a frame number and a few control bits. The program's bytes are in the frame. In the toy machine, one entry is 8 bits (4 control bits and a 4-bit PFN) and it describes a page of 4096 bytes.

#### 2. Present bit

The **present bit (P)** answers one question: does this virtual page currently have a usable frame?

- `P = 1`: the rest of the entry is meaningful.
- `P = 0`: the access faults. The hardware ignores the other fields.

**`P = 0` does not mean RAM is damaged.** It is a value the OS wrote to say "no frame is assigned to this page". Programs normally use only part of their address range, so many entries are not present. The OS also commonly leaves page `0` not present, so that a mistaken use of address 0 faults instead of silently succeeding.

#### 3. Permission bits

**Permission bits** say which kinds of access a present page allows.

| Bit | Allows | Triggered by |
| --- | --- | --- |
| **R** (read) | reading data | a load |
| **W** (write) | changing data | a store |
| **X** (execute) | running bytes as instructions | an instruction fetch |

The reason for separate bits is damage control. Instructions marked not writable cannot be overwritten by a bug. Data marked not executable cannot be run as instructions.

In gate terms, a multiplexer uses the access type to select R, W, or X, and then:

$$
\text{allowed} = P \text{ AND } (\text{selected permission bit})
$$

#### 4. The procedure

```mermaid
flowchart TD
    VA["Virtual address + access type"] --> S["Split into VPN and offset"]
    S --> E["Read entry number VPN"]
    E --> P{"P = 1?"}
    P -->|No| F1["FAULT: not present"]
    P -->|Yes| Q{"Bit for this access type = 1?"}
    Q -->|No| F2["FAULT: permission"]
    Q -->|Yes| PA["Physical address = PFN followed by offset"]
```

P is checked first because the permission bits of a not-present entry carry no meaning.

#### 5. Worked example: the 16-entry table

| VPN | P | R | W | X | PFN | Used for |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | 0 | - | - | - | - | deliberately empty |
| `1` | 1 | 1 | 0 | 1 | `4` | instructions |
| `2` | 1 | 1 | 0 | 1 | `5` | instructions |
| `3` | 1 | 1 | 0 | 0 | `B` | constants |
| `4` | 1 | 1 | 1 | 0 | `2` | variables |
| `5` | 1 | 1 | 1 | 0 | `E` | variables |
| `6` | 0 | 1 | 1 | 0 | `9` | leftover values, not in use |
| `7` to `D` | 0 | - | - | - | - | unused |
| `E` | 1 | 1 | 1 | 0 | `7` | working space |
| `F` | 1 | 1 | 1 | 0 | `1` | working space |

**Full steps for one access: instruction fetch at `0x1204`**

| Step | Result | Why |
| --- | --- | --- |
| Split | VPN `1`, offset `0x204` | 4 KiB pages use 12 offset bits, which is 3 hex digits |
| Index | entry 1 | the VPN is the array index |
| Present? | P = 1 | the entry may be used |
| Permitted? | X = 1 | a fetch needs X |
| Join | `0x4204` | $4 \times 4096 + \text{0x204}$; the offset is unchanged |

**Trace of further accesses** (the table stays the same throughout)

| # | Access | VPN, offset | Check | Outcome | Why |
| --- | --- | --- | --- | --- | --- |
| 1 | read `0x3A7C` | `3`, `A7C` | P=1, R=1 | `0xBA7C` | constants may be read |
| 2 | write `0x3A7C` | `3`, `A7C` | P=1, W=0 | **permission fault** | same entry, different access type |
| 3 | write `0x5010` | `5`, `010` | P=1, W=1 | `0xE010` | variables may be written |
| 4 | read `0x6008` | `6`, `008` | P=0 | **not-present fault** | leftover R=1 and PFN `9` are ignored |
| 5 | fetch `0x4100` | `4`, `100` | P=1, X=0 | **permission fault** | data may not run as instructions |
| 6 | read `0x4FFF` | `4`, `FFF` | P=1, R=1 | `0x2FFF` | last byte of page 4 |
| 7 | read `0x5000` | `5`, `000` | P=1, R=1 | `0xE000` | the next virtual byte is in a distant frame |

Rows 6 and 7 show that neighbouring virtual pages need not occupy neighbouring frames.

### Faded Example

> [!question] Complete the trace using the 16-entry table above
>
| # | Access | VPN | Offset | P | Needed bit | Outcome |
| --- | --- | --- | --- | --- | --- | --- |
| a | read `0x2ABC` | `2` | `ABC` | 1 | R=1 | `0x5ABC` |
| b | write `0xE7F0` | `E` | `7F0` | 1 | ___ | ___ |
| c | write `0x2ABC` | `2` | `ABC` | ___ | ___ | ___ |
| d | fetch `0x0000` | ___ | ___ | ___ | ___ | ___ |
| e | read `0xF001` | ___ | ___ | ___ | ___ | ___ |
>
> Then explain why rows a and c differ although the address is identical.

> [!check]- Answer & Why
>
| # | VPN | Offset | P | Needed bit | Outcome |
| --- | --- | --- | --- | --- | --- |
| b | `E` | `7F0` | 1 | W=1 | `0x77F0` |
| c | `2` | `ABC` | 1 | W=0 | permission fault |
| d | `0` | `000` | 0 | not consulted | not-present fault |
| e | `F` | `001` | 1 | R=1 | `0x1001` |
>
> Rows a and c use the same entry, but a read selects R and a write selects W. A verdict belongs to the pair **(address, access type)**, not to the address alone.

### Boundary Conditions & Failure Modes

#### Where the checks can mislead

| Situation | What happens |
| --- | --- |
| One access crosses a page boundary | **Both** pages must pass. A 4-byte read at `0x2FFE` takes 2 bytes from frame `5` and 2 from frame `B`. A 4-byte write there faults. Aligned 4-byte words never cross a 4 KiB boundary. |
| A bug stays inside a writable page | No fault. Permissions cover whole pages, not individual variables. An array overrun from `0x4000` to `0x40C8` is allowed by the table. |
| PFN is `0` | Frame 0 is an ordinary frame. Only `P = 0` means "no frame". |
| Real hardware formats | Bit layouts differ from the toy. For example, x86-64 has no separate read bit, and its execute control is inverted (a "no-execute" bit, where 1 forbids). |

#### Where the flat table stops being practical

A **flat** (single-level) table needs an entry for **every** virtual page, including unused ones, because the VPN is a direct array index. The table itself occupies memory.

$$
\text{table size} = 2^{\text{VPN bits}} \times \text{bytes per entry}
$$

| Virtual address | Page size | VPN bits | Entry size (assumed) | Table size per program |
| --- | --- | --- | --- | --- |
| 16 bits | 4 KiB | 4 | 1 byte | 16 bytes |
| 32 bits | 4 KiB | 20 | 4 bytes | 4 MiB |
| 48 bits | 4 KiB | 36 | 8 bytes | 512 GiB |

A 32-bit program using 8 MiB of memory needs 2048 present entries out of 1,048,576, about 0.2%. The other entries still take space. At 48 bits the flat table is far too large to build for each program. The next unit changes the table's structure so that large unused stretches need not be stored.

### Exit Check (Unassisted Problem & Transfer)

Work all four before opening any key.

> [!question] Problem 1: access list  
> Same toy machine, new table. Every VPN not listed has `P = 0`.
>
| VPN | P | R | W | X | PFN |
| --- | --- | --- | --- | --- | --- |
| `1` | 1 | 1 | 0 | 0 | `8` |
| `2` | 1 | 1 | 1 | 0 | `3` |
| `3` | 0 | 1 | 1 | 0 | `C` |
| `7` | 1 | 1 | 0 | 1 | `A` |
| `8` | 1 | 1 | 1 | 0 | `0` |
| `9` | 1 | 1 | 1 | 0 | `6` |
>
> For each access give the physical address, or the fault type and reason:
>
> 1. fetch `0x7F00`
> 2. write `0x7F00`
> 3. read `0x8123`
> 4. write `0x1004`
> 5. read `0x3FFF`
> 6. write `0x2C40`
> 7. fetch `0x9000`
> 8. read `0xC010`

> [!check]- Answer & Why
>
| # | Outcome | Why |
| --- | --- | --- |
| 1 | `0xAF00` | P=1, X=1 |
| 2 | permission fault | W=0; being executable does not make a page writable |
| 3 | `0x0123` | PFN `0` is a valid frame |
| 4 | permission fault | W=0 |
| 5 | not-present fault | P=0, so PFN `C` and the permission bits are ignored |
| 6 | `0x3C40` | P=1, W=1 |
| 7 | permission fault | X=0 |
| 8 | not-present fault | unlisted VPN, so P=0 |

> [!question] Problem 2: transfer to a loop  
> Use the Problem 1 table. Array `a` holds 4-byte integers and starts at virtual address `0x9FF8`.
>
> 
>
```c
for (i = 0; i < 4; i++)
    a[i] = a[i] + 1;
```
>
> Each iteration does one read, then one write, of `a[i]`. Ignore instruction fetches and the variable `i`. Which access faults first, and what are the physical addresses of the accesses before it?

> [!check]- Answer & Why  
> The **read of `a[2]`** faults as not present.
>
| i | Virtual address | Read | Write |
| --- | --- | --- | --- |
| 0 | `0x9FF8` | `0x6FF8` | `0x6FF8` |
| 1 | `0x9FFC` | `0x6FFC` | `0x6FFC` |
| 2 | `0xA000` | not-present fault | not reached |
>
> The element address is base + index × 4. At $i = 2$ it moves into VPN `A`, which has its own entry. Success on page `9` says nothing about page `A`.

> [!question] Problem 3: transfer to two programs  
> Programs A and B have separate tables.
>
| Program | VPN | P | R | W | PFN |
| --- | --- | --- | --- | --- | --- |
| A | `4` | 1 | 1 | 1 | `D` |
| B | `4` | 0 | - | - | - |
| B | `9` | 1 | 1 | 0 | `D` |
>
> In order: A writes `0x4020`; B reads `0x9020`; B writes `0x9020`; B reads `0x4020`. Give each outcome. Does B's read see A's write?

> [!check]- Answer & Why
>
| Access | Outcome |
| --- | --- |
| A writes `0x4020` | `0xD020` |
| B reads `0x9020` | `0xD020` |
| B writes `0x9020` | permission fault |
| B reads `0x4020` | not-present fault |
>
> B's read **does** see A's write, because both translate to the same physical byte. Permissions belong to each table **entry**, not to the frame, so A may write frame `D` while B may only read it. The same virtual address `0x4020` works in A and faults in B because each program uses its own table.

> [!question] Problem 4: table size  
> A machine has 32-bit virtual addresses, 8 KiB pages, and 4-byte entries. How large is one flat table? How large is it for a program using only two pages?

> [!check]- Answer & Why  
> $8 \text{ KiB} = 2^{13}$ bytes, so the offset is 13 bits and the VPN is $32 - 13 = 19$ bits.
>
> $$
> 2^{19} \times 4 = 2^{21} \text{ bytes} = 2 \text{ MiB}
> $$
>
> It is **still 2 MiB** for a two-page program. A flat table's size depends on the number of possible virtual pages, not the number in use.

### Retention Anchors

**Procedure:** split → index → present → permission → join.

| Trigger | Action |
| --- | --- |
| Given a virtual address | split off the offset using the page size |
| Entry has `P = 0` | stop: not-present fault |
| Entry has `P = 1` | pick R, W, or X from the access type |
| Access spans two pages | check both entries |
| Asked for flat table size | count **all** virtual pages × entry size |

**Invariants**

- The offset is identical in the virtual and physical address.
- A faulting access produces no physical address and changes no data.
- The table stores frame numbers and control bits; frames store the program's bytes.

**Error traps**

- Using the PFN of a not-present entry.
- Treating "not present" as broken hardware.
- Treating PFN `0` as empty.
- Judging an address without its access type.
- Assuming that no fault means the program is correct.
