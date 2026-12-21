## Virtual Address Spaces

### Advance Organizer

This unit starts the topic of **address translation**: how the address your program uses becomes a location in the machine's memory. It answers a puzzle that matters when you debug: two processes can show **the same pointer value** and still hold **different data**.

Three refreshers:

- **Memory and pointers (ch00.it05):** memory is an array of numbered bytes, and a pointer is a value holding one of those numbers.
- **Processes (ch00.it09):** `fork` creates a child process that continues from the same point in the program, and `waitpid` lets the parent wait for it to finish.
- **Kernel crossing (ch01.it01):** user code runs with limited privileges, and the kernel takes control through system calls, interrupts and exceptions.

> [!question] Entry Prediction  
> `p` points to an integer obtained from `malloc`. The child changes that integer, and the parent waits for the child to finish before printing.
>
> 
>
```c
#include <stdio.h>
#include <stdlib.h>
#include <sys/wait.h>
#include <unistd.h>

int main(void) {
    int *p = malloc(sizeof *p);
    if (p == NULL) { perror("malloc"); return 1; }
    *p = 10;

    pid_t child = fork();
    if (child < 0) { perror("fork"); return 1; }

    if (child == 0) {
        *p = 99;
        printf("child : p=%p *p=%d\n", (void *)p, *p);
        free(p);
        return 0;
    }

    if (waitpid(child, NULL, 0) < 0) { perror("waitpid"); return 1; }
    printf("parent: p=%p *p=%d\n", (void *)p, *p);
    free(p);
    return 0;
}
```
>
> Before opening the answer, write down two things. Will the two lines show the same `p`? What value of `*p` will the parent print?

> [!check]- Answer & Why  
> A sample run (your address will differ):
>
> 
>
```text
child : p=0x5581a3c042a0 *p=99
parent: p=0x5581a3c042a0 *p=10
```
>
> The pointer values match, but the parent still reads 10. The child wrote first, so timing does not explain it. The same number must be leading the two processes to different storage.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Name the two kinds of address

**RAM** is the hardware that stores a running program's data. Its bytes are numbered, and such a number is a **physical address**.

The number your program holds in `p` is a **virtual address**. It is a location in that process's own private numbering, called its **address space**.

To connect the two, the kernel keeps a **translation map** for each process. Processor hardware (the *memory management unit*, or MMU) uses the current process's map to turn each virtual address into a physical one.

#### Step 2: Worked example with small numbers

The map below is a **teaching model** with made-up numbers. It gives one row to a whole range of addresses. The next unit shows how real hardware organizes the map.

Shorten `p` to `0x52A0`, and look at the moment after the child has written:

| Process | Virtual range | Physical start of that range | Value at `p` |
| --- | --- | --- | --- |
| Parent | `0x5000`–`0x5FFF` | `0x20000` | 10 |
| Child | `0x5000`–`0x5FFF` | `0x73000` | 99 |

Translate the parent's `p`:

1. **Find the row containing `0x52A0`.** It lies between `0x5000` and `0x5FFF`. *Why:* the row says where this range really lives.
2. **Measure the distance into the range.** `0x52A0 - 0x5000 = 0x2A0`. *Why:* translation moves the whole range, so positions inside it are preserved.
3. **Add that distance to the physical start.** `0x20000 + 0x2A0 = 0x202A0`. *Why:* this is the byte where the parent's integer begins.

The same steps with the child's row give `0x73000 + 0x2A0 = 0x732A0`. One virtual address has led to two physical addresses.

```mermaid
flowchart LR
    subgraph P["Parent address space"]
        PV["virtual 0x52A0"]
    end
    subgraph C["Child address space"]
        CV["virtual 0x52A0"]
    end
    subgraph R["Physical memory (RAM)"]
        A["physical 0x202A0 holds 10"]
        B["physical 0x732A0 holds 99"]
    end
    PV -->|"parent's map"| A
    CV -->|"child's map"| B
```

`fork` gives the child an address space that looks like a copy of the parent's, so pointers keep their values. How the kernel arranges the physical storage efficiently comes later.

#### Step 3: What lives in an address space

An address space is organized into **regions**, which are ranges of virtual addresses used for particular purposes. Start with three:

| Region | What it holds | How it changes while running |
| --- | --- | --- |
| **Code** | The program's machine instructions | Usually stays fixed |
| **Heap** | Blocks you request with `malloc` | Blocks last until `free` |
| **Stack** | Stack frames: return addresses, locals that need memory | Grows on calls, shrinks on returns |

This program prints one address from each:

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int local = 1;
    int *block = malloc(sizeof *block);
    if (block == NULL) return 1;

    printf("code : %p\n", (void *)main);
    printf("heap : %p\n", (void *)block);
    printf("stack: %p\n", (void *)&local);

    free(block);
    return 0;
}
```

```text
code : 0x55e0c1a2b189
heap : 0x55e0d3f052a0
stack: 0x7ffd9a41c2bc
```

Read the output one line at a time:

- `main` names instructions, so its address is in **code**.
- `block` holds the address returned by `malloc`, which here is in the **heap**.
- `&local` is the address of a variable in `main`'s frame, so it is on the **stack**.

The variable `block` is itself a local on the stack, while the thing it **points to** is on the heap. All three printed numbers are virtual.

#### Step 4: Faded example

Two unrelated processes, A and B, have these maps:

| Region | Virtual range (both) | A: physical start | B: physical start |
| --- | --- | --- | --- |
| Code | `0x1000`–`0x1FFF` | `0x40000` | `0x88000` |
| Heap | `0x5000`–`0x5FFF` | `0x20000` | `0x73000` |
| Stack | `0x9000`–`0x9FFF` | `0x61000` | `0x15000` |

> [!question] Complete the translation  
> Translate virtual address `0x9F10` for each process.
>
> 1. The matching row is **Stack** (given).
> 2. The distance into the range is `0x9F10 - ______ = ______`.
> 3. A's physical address is ______. B's physical address is ______.
>
> Then decide what happens if A tries to read virtual address `0x7000`.

> [!check]- Answer & Why  
> The distance is `0x9F10 - 0x9000 = 0xF10`. A reaches `0x61F10` and B reaches `0x15F10`. The distance is the same, but each map supplies its own starting point.
>
> No row of A's map contains `0x7000`, so there is no physical address to produce. The hardware raises a synchronous exception, control enters the kernel, and the kernel typically terminates the process.

#### Step 5: The rule

$$
\text{physical address} = \text{Translate}(\text{current process's map},\ \text{virtual address})
$$

A virtual address has a meaning only **together with the address space it belongs to**. "What is at `0x52A0`?" is incomplete until you say "in which process?"

---

### First-Principles Mechanism & Misconceptions

#### Why the indirection works

Every instruction fetch, memory read and memory write by your program uses a virtual address.

```mermaid
flowchart TD
    I["Instruction uses a virtual address"] --> H["Translation hardware consults the current map"]
    K["Kernel controls which maps exist and which is current"] --> H
    H -->|"address is allowed"| M["Access the physical byte in RAM"]
    H -->|"address is not allowed"| E["Synchronous exception into the kernel"]
```

Three facts make this dependable:

1. **The kernel controls the maps.** Code in user mode cannot rewrite them.
2. **The hardware applies the map on each access.** Your program cannot choose to skip translation, and ordinary accesses need no system call.
3. **The current map follows the process.** When a context switch moves a core to a thread of a different process, the kernel also changes the map that core uses. Switching between threads of one process keeps the same map.

The result is **isolation**: a process's ordinary reads and writes can reach only what its own map leads to. If nothing in A's map leads to B's private bytes, A has no address it can use to name them. A stray pointer in A can damage A's data, but not B's private data.

#### Misconception: "A printed pointer is a spot on a RAM chip"

> [!question] Predict  
> Suppose `0x5581a3c042a0` named one fixed spot on a RAM chip, for both parent and child. What would the parent have to print after the child stored 99 there?

> [!check]- Answer & Why  
> **Predict:** the parent would print 99, because there would be only one spot and the child wrote to it last.
>
> **Refute:** the parent prints 10, even though `waitpid` ensures that the child's write happened first.
>
> **Repair:** `%p` prints a virtual address. It becomes a physical location only after translation through a particular process's map. The printed value alone does not tell you which RAM byte is used.

#### Boundary conditions

- **Shared memory is deliberate.** Processes can ask the kernel to make parts of their maps lead to the same physical memory. A write by one can then be seen by the other. Isolation applies to whatever has not been shared.
- **The kernel is not confined like a user process.** It manages the maps and can copy data between processes when an authorized system call asks it to, as a debugger does.
- **Some machines do not translate.** On many small microcontrollers, a pointer value is a physical address. The explanation in this unit does not apply to them.
- **Real layouts have more than three regions.** Global variables and libraries also occupy address ranges. Do not rely on a fixed order or spacing of regions; large `malloc` blocks, for example, may be placed well away from smaller ones.
- **Separate launches often print different addresses.** *Address space layout randomization* (ASLR) deliberately moves regions from run to run as a security measure. Matching pointer values are possible, but not guaranteed. The `fork` example matches because the child inherits the parent's layout.

---

### Contrasting Cases

| Case | Address spaces | Virtual addresses | Physical storage | Does a write by one reach the other? |
| --- | --- | --- | --- | --- |
| Parent and child after `fork`, private heap integer | Two | Same number | Different once either writes | No |
| Two separately launched programs, private data | Two | May match by chance or layout | Different for private writable data | No |
| Two threads of one process | **One** | Same number | Same byte | **Yes** |
| Two processes using shared memory (**non-example** of private data) | Two | May be the same or different | **Same byte** | **Yes** |

The last row works in the opposite direction from the opening puzzle. With made-up numbers:

| Process | Virtual address | Physical address |
| --- | --- | --- |
| A | `0x3000` | `0x50000` |
| B | `0x8000` | `0x50000` |

The pointer values differ, yet both processes reach the same byte. **Comparing pointer values across processes cannot, by itself, tell you whether data is shared.**

For threads, sharing includes the heap and also the stacks. Each thread has its own stack range, but all those ranges are in one address space, so a valid pointer lets one thread reach another's local variable while that variable is still alive.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> In about three sentences, explain how two processes can print the same pointer value yet hold different data. State who maintains the translation and who applies it.

> [!check]- Answer & Why  
> A printed pointer is a virtual address within one process's address space. The kernel maintains a separate translation map for each process, and the processor's translation hardware applies the current map on each access. The two maps can send the same number to different physical bytes, each holding its own value.
>
> An answer that says only "the processes are separate" is incomplete, because it leaves out how one number reaches two places.

> [!question] 2. Discrimination  
> A timestamped log shows:
>
> 
>
```text
t=1.000 ms  id=4101  stored 5 at 0x7f3a10002000
t=1.004 ms  id=4102  loaded 8 from 0x7f3a10002000
```
>
> A teammate says, "4102 should have read 5, so memory is corrupted." No other writes are logged, and you may assume the log is complete and its order is accurate. What do you need to know before judging this claim?

> [!check]- Answer & Why  
> You need to know whether 4101 and 4102 are **threads of one process** or belong to **different processes**, and in the second case whether this address is in shared memory for both.
>
> - Threads of one process share a map, so a load of 8 after a store of 5, with no write in between, would contradict the assumptions and deserve investigation.
> - Separate processes with private memory can hold 5 and 8 at the same virtual address quite normally.
> - Separate processes using shared memory require checking where each one's address leads. Matching virtual numbers do not prove that they lead to the same byte.

> [!question] 3. Novel transfer  
> Process A stores 7 in a heap integer and writes the **pointer value** to a file. A separately launched process B reads the number from the file, converts it to an `int *`, and dereferences it. There is no shared memory. Can B obtain A's integer? What can happen instead?

> [!check]- Answer & Why  
> B cannot obtain A's integer this way. The file carried a number, not A's translation map or the bytes it leads to. B's dereference is translated through **B's** map.
>
> If that address is not allowed for B, an exception occurs and B is typically terminated. If it is allowed, B reads whatever is in its own address space there. Seeing 7 would be a coincidence or B's own doing, not access to A. (In C terms, using this pointer is also undefined behavior, so the program has no guaranteed result.) To pass the value, A should write the **integer** to the file.

> [!question] 4. Spiral link: processes and pointers  
> A parent sets `int result = 0;` and calls `fork`. The child sets `result = 42` and exits. After `waitpid`, the parent prints 0. Explain why waiting did not help, and give one way to return the answer.

> [!check]- Answer & Why  
> `waitpid` controls **when** the parent continues. It does not merge the child's address space into the parent's. The child changed its own `result`, even though `&result` has the same virtual value in both.
>
> The child can send data through an explicit channel. It can write 42 to a file that the parent reads after waiting, or exit with status 42, which the parent extracts with `WIFEXITED` and `WEXITSTATUS`. Exit status carries only a small value (0 to 255).

---

### Retention Anchors

**Primitives**

- **Virtual address:** the number a program uses, meaningful within one address space.
- **Physical address:** a location in the machine's physical memory.
- **Translation map:** kept by the kernel, applied by hardware.
- **Code, heap, stack:** instructions, `malloc` blocks, call frames.
- **Isolation:** ordinary accesses reach only what the process's own map allows.

**Causal edges**

- Separate maps → the same virtual address can reach different bytes.
- Kernel controls the maps + hardware enforces them → isolation.
- One shared map (threads) → the same pointer reaches the same byte.
- Deliberately shared memory → two address spaces reach the same bytes.

**Refuted misconceptions**

- ✗ "A printed pointer is a RAM chip location." It is a virtual address.
- ✗ "Same pointer value means shared data." It depends on where each map leads.
- ✗ "Different processes can never reach the same physical byte." They can through shared memory.

**Next:** *Paging by Hand* replaces the one-row-per-region teaching map with the way real hardware divides and translates addresses.
