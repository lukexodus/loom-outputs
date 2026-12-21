## Permissions and Faults

### Advance Organizer

**Where you are.** You can already split a virtual address into a **virtual page number** (which page) and an **offset** (which byte in the page), then use a single-level page table to find the physical **frame**, the matching slot in real memory. This unit adds the question the hardware asks during that lookup: *is this access allowed?*

**Two refreshers.**

- **Exceptions (ch01.it02):** a synchronous exception is caused by the instruction now running, and it forces the CPU into the kernel.
- **Paging by hand (ch03.it02):** with 4 KiB pages, the low 12 bits (3 hex digits) of an address are the offset, and the rest is the virtual page number.

**The problem this solves.** A program dies, and the only evidence is one line in the kernel log. You will learn to read what was attempted, at which address, and why it was refused.

**Terms used below.**

| Term | Plain meaning |
| --- | --- |
| Page-table entry (PTE) | One row of the page table, describing one page |
| Page fault | The exception raised when the page table does not permit an access as it stands |
| Instruction fetch | The CPU reading the next instruction in order to run it |
| Region record | The kernel's own list of which address ranges a process may use, and how |
| Signal | A numbered notice the kernel delivers to a process |

> [!question] Entry Prediction  
> A program successfully asks `malloc` for a large block, then writes into the middle of it for the first time. The PTE for that page says **present = 0** (no frame is attached). What happens, and why?
>
> A. The program crashes.  
> B. The kernel steps in, and the program continues.  
> C. The hardware picks a frame by itself, without the kernel.

> [!check]- Answer & Why  
> **B.** The hardware cannot complete the write, so it raises a page fault. It does not choose frames itself, which rules out C. The kernel then checks its region record, sees that the address belongs to memory the program was given, attaches a frame, and lets the write run again. "Not present" describes the page table *right now*. It does not say the address is forbidden.

---

### Concrete-to-Abstract Model

#### A grounded case

Here is part of one process's page table, next to the kernel's region record. Page numbers and frames are in hex.

| Page number | What lives there | Present (P) | Writable (W) | User (U) | No-execute (NX) | Frame | Region record says |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `0x00000` | nothing (address 0, `NULL`) | 0 | — | — | — | — | not allowed |
| `0x00401` | program code | 1 | 0 | 1 | 0 | `0x8a` | read, execute |
| `0x00402` | string constants | 1 | 0 | 1 | 1 | `0x91` | read |
| `0x00404` | global variables | 1 | 1 | 1 | 1 | `0x3c` | read, write |
| `0x01a2b` | heap, never touched | 0 | — | — | — | — | read, write |

The four **present and permission bits** answer four questions:

- **P (present):** can the hardware use this entry at all?
- **W (writable):** may the page be written?
- **U (user):** may code running in user mode touch it? Kernel pages have U = 0.
- **NX (no-execute):** is instruction fetch *forbidden*? Note the reversed sense: 1 means "no".

#### The same entry as a number

A PTE is a 64-bit integer, so you read it by field extraction, as you did when splitting numbers into fields. These are the x86-64 positions:

| Bit | 63 | 12 to 51 | 6 | 5 | 2 | 1 | 0 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Field | NX | frame number | D | A | U | W | P |

Take the code page's entry, `0x000000000008a025`:

- The frame number sits above the low 12 bits: `0x8a`.
- The low bits are `0x025`, which is binary `0000 0010 0101`.
- So bit 0 (P) = 1, bit 1 (W) = 0, bit 2 (U) = 1, bit 5 (A) = 1 and bit 6 (D) = 0.
- Bit 63 is 0, so execution is allowed.

#### Accessed and dirty: records, not permissions

The two remaining bits are written by the **hardware** as the program runs:

- **A (accessed):** set when the page is used for a read, write, or fetch.
- **D (dirty):** set when the page is written.

The kernel can inspect and clear them to learn which pages have been used or changed. Neither bit ever causes a fault.

| Event on a writable data page | A | D |
| --- | --- | --- |
| Kernel has just set up the entry (in this example) | 0 | 0 |
| Program reads one byte | 1 | 0 |
| Program writes one byte | 1 | 1 |
| Kernel clears A | 0 | 1 |
| Program reads again | 1 | 1 |

D = 1 says that *something* on the 4 KiB page was written. It does not say which byte.

#### The structure: two checks by two different parties

```mermaid
flowchart TD
    A["CPU attempts a read, write or fetch"] --> B{"Entry present?"}
    B -- "no" --> F["Page fault: CPU saves address and error code, enters kernel"]
    B -- "yes" --> C{"This kind of access permitted?"}
    C -- "no" --> F
    C -- "yes" --> S["Access completes: A set, D also set on a write"]
    F --> K{"Does the region record allow it?"}
    K -- "yes" --> R["Kernel repairs the entry"]
    R --> T["Return-from-trap: same instruction runs again"]
    T --> A
    K -- "no" --> G["Kernel sends SIGSEGV"]
```

#### The invariant

**Check 1, by hardware.** For a user-mode access:

$$
\text{succeeds} = P \land U \land (\text{write} \Rightarrow W) \land (\text{fetch} \Rightarrow \lnot NX)
$$

In words: the entry must be present and open to user mode. A write also needs W = 1, and a fetch also needs NX = 0.

**Check 2, by the kernel, only after a fault.** If the region record allows the access, repair the entry and retry. If it does not, send **SIGSEGV**.

SIGSEGV ("segmentation violation") is signal number 11. Unless the program has arranged to handle it, it kills the process. Your shell then reports `Segmentation fault`.

A system call returns to the instruction *after* the one that trapped. A repaired page fault returns to the *same* instruction, because that instruction has not finished yet.

#### The error code and the log line

When it faults, the CPU saves the faulting virtual address and a small **error code**, a set of bit flags:

| Bit | Value (hex) | If the bit is 0 | If the bit is 1 |
| --- | --- | --- | --- |
| 0 | `1` | entry was not present | entry was present; access was refused |
| 1 | `2` | not a write | write |
| 2 | `4` | kernel mode | user mode |
| 4 | `10` | not an instruction fetch | instruction fetch |

Other bits exist for rarer causes. The error code's bit positions describe **the attempted access and the failure**. They are not a copy of the PTE.

Linux on x86-64 reports a fatal user fault like this:

```text
demo[4127]: segfault at 0 ip 0000000000401136 sp 00007ffd5c3a1e10 error 6 in demo[401000+1000]
```

| Piece | Meaning |
| --- | --- |
| `demo[4127]` | program name and PID |
| `at 0` | faulting virtual address, in hex |
| `ip` | instruction pointer (the program counter) |
| `sp` | stack pointer |
| `error 6` | error code, **in hex** |
| `in demo[401000+1000]` | the instruction is in a region starting at `0x401000`, of size `0x1000` |

Here `6 = 4 + 2`: a user-mode write to a page that was not present. Newer kernels may add CPU information at the end of the line.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: writing to a string constant

```c
int main(void) {
    char *s = "hello";   /* the text sits in a read-only page */
    s[0] = 'J';          /* try to change it */
    return 0;
}
```

Run it:

```bash
gcc -g -O0 -Wall -no-pie demo.c -o demo
./demo
echo $?          # 139 = 128 + 11, meaning killed by signal 11
sudo dmesg | tail -n 1
```

`-no-pie` makes the program load at fixed addresses, and `-O0` keeps the compiler from rearranging this invalid C. A typical line is shown below; your addresses may differ.

```text
demo[2210]: segfault at 402008 ip 0000000000401152 sp 00007ffc1b2e4a90 error 7 in demo[401000+1000]
```

**Step 1: split the address.** `0x402008` is page `0x402`, offset `0x008`. *Why:* permissions belong to pages, so the page number selects the rules.

**Step 2: decode the error code.** `7 = 4 + 2 + 1`: user mode, write, entry present. *Why:* this tells you a frame was there and a permission refused the access.

**Step 3: check the PTE.** Page `0x402` has P = 1 and W = 0. *Why:* `write ⇒ W` is false, so check 1 fails.

**Step 4: apply the kernel's check.** The region record says read only. *Why:* the kernel has no legal way to permit the write, so it sends SIGSEGV.

**Step 5: find the source line.** Run `addr2line -e demo 0x401152`, using your own `ip` value. It translates an instruction address into a file and line. *Why:* `at` is the data that was touched, while `ip` is the code that touched it.

#### Worked example 2: same error code, opposite outcomes

|  | `buf[500000] = 1;` in a fresh 1 MiB block | `*(volatile int *)0 = 1;` |
| --- | --- | --- |
| Present bit | 0 | 0 |
| Error code saved by CPU | 6 | 6 |
| Region record | allowed, read and write | not allowed |
| Kernel action | attaches a zero-filled frame, sets the entry | sends SIGSEGV |
| What you observe | program continues; no segfault line | process dies; log shows `at 0 ... error 6` |

The hardware cannot tell these cases apart. **Only the kernel's region record can.**

#### Misconception repair: "Every page fault is a bug"

A page fault is the hardware asking the kernel for a decision. Many faults are ordinary work. You can count them:

```c
#include <stdio.h>
#include <stdlib.h>
#include <sys/prctl.h>

int main(int argc, char **argv) {
    prctl(PR_SET_THP_DISABLE, 1, 0, 0, 0);  /* do not use extra-large pages */
    int pages = argc > 1 ? atoi(argv[1]) : 0;
    if (pages > 10000) pages = 10000;
    char *buf = malloc(10000 * 4096);
    if (buf == NULL) return 1;
    for (int i = 0; i < pages; i++)
        buf[i * 4096] = 1;                  /* one write per page */
    printf("touched %d pages\n", pages);
    free(buf);
    return 0;
}
```

Compile with `gcc -O0 -Wall touch.c -o touch`. Then compare `perf stat -e page-faults ./touch 0` with `perf stat -e page-faults ./touch 10000`. (`perf` is a Linux measuring tool that may need installing.)

Expect roughly 10,000 more faults in the second run, and a normal exit from both.

**A second trap: reading `error 14` as "fourteen".** It is hex `0x14 = 0x10 + 0x4`, a user-mode instruction fetch from a page that was not present.

#### Faded example: you finish it

```text
server[881]: segfault at 10 ip 000000000040118a sp 00007ffe9d0f2c40 error 4 in server[401000+1000]
```

The source near that instruction is:

```c
struct conn { long id; long flags; int fd; };   /* long is 8 bytes here */
/* ... */
int f = c->fd;
```

Step 1 is done for you: address `0x10` is page `0x0`, offset `0x010`.

> [!question] Faded Steps  
> 2. Decode `error 4`.  
> 3. Use the page table above to explain the outcome.  
> 4. What value did `c` most likely hold, and why is the address `0x10` rather than `0`?

> [!check]- Answer & Why  
> 2. `4` has only the user bit set: a **user-mode read** of a page that was **not present**.  
> 3. Page 0 is not present and the region record does not allow it, so the kernel cannot repair the fault and sends SIGSEGV.  
> 4. [Inference] `c` was most likely `NULL`. The field `fd` follows two 8-byte fields, so it sits 16 bytes (`0x10`) from the start of the struct. The CPU accesses `c + 16`, not `c`. The log line alone does not prove how `c` became `NULL`.

#### Where this model stops

- It decodes **user-mode faults on x86-64 Linux**. Other processors use different layouts. A bad access by the kernel itself is reported differently and is not turned into an ordinary user segfault.
- A missing log line does not prove there was no fault. Repaired faults produce none, and a program that handles SIGSEGV itself is normally not logged. Logging can also be limited or turned off.
- A permission refusal is not automatically fatal. The region record has the final say, not the PTE alone.
- The stack is a special case: an access just below it can make the kernel extend the allowed region.
- A legal access can still fail if the kernel cannot supply the page, for example when memory is exhausted.

---

### Exit Check (Production & Transfer)

Work all three without looking back. Write your answers before opening the keys.

> [!question] 1. Causal explanation  
> A teammate says: "The present bit was 0, so the address was illegal." Explain why this does not follow. Trace what happens to a *legal* access from the failed lookup to completion.

> [!check]- Answer & Why  
> The present bit only says whether the hardware can use the entry now. Legality is recorded separately, in the kernel's region record.
>
> The chain is: lookup finds P = 0, the CPU raises a page fault and saves the address and error code, the kernel finds the address in an allowed region with the right kind of access, it attaches a frame and sets the entry, and return-from-trap runs the **same instruction** again. This time the hardware check passes.

> [!question] 2. Predict five accesses  
> Using the page table above, give the outcome of each user-mode access. Say whether it succeeds at once, faults and is repaired, or ends in SIGSEGV. Give the error code for every fault, and the A and D changes for every immediate success. Assume A = D = 0 beforehand.
>
> - (a) read `0x402010`
> - (b) write `0x404ff8`
> - (c) first read of `0x1a2b004`
> - (d) write `0x401000`
> - (e) read `0xffffffff81000000` (a kernel address, present with U = 0)

> [!check]- Answer & Why
>
> - (a) **Succeeds.** Page `0x402` is present and user-readable. A becomes 1 and D stays 0.
> - (b) **Succeeds.** Page `0x404` is writable. A and D both become 1.
> - (c) **Faults, error `4`, repaired.** It is a user read of a page that is not present, inside an allowed heap region.
> - (d) **SIGSEGV, error `7`.** It is a user write to a present code page with W = 0, and the region record forbids writing.
> - (e) **SIGSEGV, error `5`.** It is a user read refused because U = 0. (Linux reports 5 for user faults on kernel addresses even if unmapped, to avoid revealing which ones are mapped.)

> [!question] 3. New crash
>
> 
>
```text
worker[5190]: segfault at 404060 ip 0000000000404060 sp 00007ffd11aa2b18 error 15 in worker[404000+1000]
```
>
> The PTE for page `0x404` is `0x8000000000057067`. Decode both values, explain the refusal, and propose a likely kind of bug. What does D tell you, and what does it not tell you?

> [!check]- Answer & Why  
> **Error `0x15 = 0x10 + 0x4 + 0x1`:** an instruction fetch, in user mode, from a present page. The matching `at` and `ip` values agree with this: the CPU was trying to run the bytes at that address.
>
> **PTE:** NX = 1, frame `0x57`, and low bits `0x067`, so P, W, U, A and D are all 1.
>
> **Cause:** this is a data page. It can be read and written, but NX forbids execution. [Inference] A likely bug is a function pointer that was overwritten or set to the address of a data variable, then called.
>
> **D = 1** shows that something on this page was written. It does not show that byte `0x060` was written, when it happened, or which code did it.

---

### Retention Anchors

**Core primitives**

- **P, W, U, NX:** can the entry be used, and for what kind of access?
- **A, D:** has the page been used, or written? They are records, not permissions.
- **Error code (hex):** `1` present, `2` write, `4` user, `10` fetch.
- **SIGSEGV:** signal 11, the kernel's refusal of a memory access.

**Causal edges**

- Failed hardware check → page fault → kernel consults the region record.
- Access allowed → repair → same instruction runs again.
- Access forbidden → SIGSEGV → log line, if the signal is unhandled and logging permits.

**Reading routine**

1. Split the `at` address into page and offset.
2. Decode `error` as hex bits.
3. Match the access against the page's rules.
4. Use `ip` to find the responsible code.

**Boundary to remember:** not present does not mean illegal.
