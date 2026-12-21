## Chapter 0 Synthesis: Pre-training: C, Machine, and Trace Foundations

The chapter follows one thread: **values are bit patterns, stored somewhere, changed by code, run by a core, grouped into processes, and observed through traces.** When a problem feels confusing, ask which of those steps you are looking at.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    BITS["Bits, bytes, hex"] -->|"fixed width limits values"| C["C types, control flow, compile"]
    BITS -->|"shift and mask"| FIELDS["Fields inside a word"]
    BITS -->|"each byte has a number"| ADDR["Addresses and pointers"]
    C -->|"split into jobs"| FUNC["Functions receive copies"]
    FUNC -->|"pass an address to change the caller's object"| ADDR
    FUNC -->|"call and ret"| CPU["Registers, stack frames, cores"]
    ADDR -->|"link records"| HEAP["Structs, heap, FIFO queue"]
    HEAP -->|"two child links and an order rule"| TREE["Ordered binary tree"]
    HEAP -->|"links as one-way arrows"| GRAPH["Directed graphs and cycles"]
    CPU -->|"shared memory, no coordination"| LOST["Lost updates"]
    ADDR -->|"fork gives private copies"| PROC["Processes: fork, exec, waitpid, descriptors"]
    HEAP -->|"waiting in line"| TRACE["Timeline: events and states"]
    PROC -->|"waitpid orders child before parent"| TRACE
    GRAPH -->|"a cycle under waiting rules"| STUCK["Permanent waiting"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or expect A when | Use or expect B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** `x = f(x);` vs **B:** `f(&x);` | The function returns the new value | The function writes through a pointer | Writing `f(x);` leaves `x` unchanged |
| **A:** `p = q` vs **B:** `*p = *q` | You want `p` to refer to the same object as `q` | You want to copy the object's value | Unintended sharing, or an unintended overwrite |
| **A:** `&` vs **B:** `&&` | Working on individual bits | Combining true/false conditions | `6 & 1` is 0, but `6 && 1` is 1 |
| **A:** `sizeof *n` vs **B:** `sizeof n` | You need the size of the record | You need the size of the pointer | `malloc` reserves too little space |
| **A:** `free(p)` vs **B:** `p = NULL` | Giving heap storage back | Clearing one copy of an address | Only A releases memory; only B changes `p` |
| **A:** register vs **B:** memory | A value held in one core's private slot | A value at an address that cores can share | Assuming another core sees your private copy |
| **A:** function call vs **B:** `fork` | One process runs other code, then returns | One process becomes two | Expecting the child's changes in the parent |
| **A:** `fork` vs **B:** `exec` | You need another process | You need this process to run a new program | Expecting code after a successful `exec` to run |
| **A:** `fork`/`dup2` sharing vs **B:** two `open` calls | Descriptors share one file position | Each has its own position | Writes through B can overwrite each other |
| **A:** event vs **B:** state | Something happens at an instant | Something lasts for a duration | Calling a timestamp a "duration" |

### Interleaved Practice Set

Write your answer before opening each solution. These are deliberately mixed, so first decide which ideas each one needs.

> [!question] 1. Same word, two functions  
> What does this program print? What value did the 3-bit field starting at bit 4 hold at the start?
>
> 
>
```c
#include <stdio.h>

void set_copy(unsigned int w, unsigned int v) {
    w = (w & ~(0x7u << 4)) | ((v & 0x7u) << 4);
}

void set_at(unsigned int *w, unsigned int v) {
    *w = (*w & ~(0x7u << 4)) | ((v & 0x7u) << 4);
}

int main(void) {
    unsigned int word = 0xB5u;
    set_copy(word, 2u);
    printf("0x%X\n", word);
    set_at(&word, 2u);
    printf("0x%X\n", word);
    return 0;
}
```

> [!check]- Answer & Why  
> It prints `0xB5`, then `0xA5`. The field started at **3**.
>
> - `0xB5` is `1011 0101`. Bits 6 to 4 are `011`.
> - `set_copy` changes only its own parameter, which disappears when the call ends.
> - `set_at` writes to the caller's object. Clearing the field gives `0x85`, and placing `2 << 4` gives `0xA5`.
> - Bit 7 and bits 3 to 0 are unchanged, because they lie outside the mask.

> [!question] 2. One `malloc`, two processes  
> Assume a typical Linux system and that every call succeeds. What is printed? Is it a bug that both processes call `free(p)`?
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
    if (p == NULL) return 1;
    *p = 5;
    printf("A ");
    pid_t pid = fork();
    if (pid < 0) return 1;
    if (pid == 0) {
        *p += 1;
        printf("child=%d\n", *p);
        free(p);
        return 0;
    }
    if (waitpid(pid, NULL, 0) < 0) return 1;
    printf("parent=%d\n", *p);
    free(p);
    return 0;
}
```

> [!check]- Answer & Why
>
> 
>
```
A child=6
A parent=5
```
>
> - `"A "` has no newline, so it is still unsent in the `printf` buffer at `fork`. Each process gets a copy of that buffer and eventually sends it.
> - The child's change to `*p` affects only the child's memory.
> - `waitpid` forces the child to finish, including sending its output, before the parent prints its line.
> - Two calls to `free` are **correct** here. Each process releases its own copy of the allocation.
>
> Adding `fflush(stdout);` before `fork` removes the second `A`.

> [!question] 3. Why was job 3 slow?  
> One worker serves jobs in FIFO order. A job leaves the queue when it starts.
>
| Time (ms) | Event |
| --- | --- |
| 0 | job 1 arrives |
| 2 | job 1 starts |
| 3 | job 2 arrives |
| 4 | job 3 arrives |
| 12 | job 1 ends |
| 12 | job 2 starts |
| 15 | job 2 ends |
| 15 | job 3 starts |
| 16 | job 3 ends |
>
> (a) Give job 3's timeline. (b) Explain its delay. (c) Where do `head` and `tail` point just after times 4, 12, and 15?

> [!check]- Answer & Why  
> **(a)** Queued from 4 to 15 (11 ms), then running from 15 to 16 (1 ms). The total is 12 ms, which equals 16 − 4.
>
> **(b)** Job 3 spent 11 ms queued. During that time job 1 ran for 8 ms (4 to 12) and job 2 ran for 3 ms (12 to 15). The one-worker FIFO rule links their running time to job 3's wait. The trace does not show why job 1 needed 10 ms.
>
> **(c)**
>
| Just after | `head` | `tail` |
| --- | --- | --- |
| 4 | job 2 | job 3 |
| 12 | job 3 | job 3 |
| 15 | `NULL` | `NULL` |
>
> At 15, removing the only job must update **both** pointers.

> [!question] 4. A tree, then a tangle  
> **Part A.** Insert `0x2A`, `0x10`, `0x3F`, `0x1F`, `9` into an empty ordered binary tree, in that order. Which key is the minimum, and how do you reach it?
>
> **Part B.** Jobs wait on each other with arrows A→B, B→C, C→A, C→E, D→B. An arrow X→Y means X cannot finish until Y finishes. A job needs all its targets, and nothing times out or is cancelled. Peel the graph. Which jobs are stuck, and which are on the cycle?

> [!check]- Answer & Why  
> **Part A.** In decimal the keys are 42, 16, 63, 31, 9.
>
> 
>
```
        42
       /  \
     16    63
    /  \
   9    31
```
>
> Walk left from 42 to 16 to 9. The minimum is **9**, because it has no left child.
>
> **Part B.** Erase E, which has no outgoing arrow. C still waits for A, so no other node can be erased. **A, B, C, and D are stuck.** Only **A, B, and C** are on the cycle. D waits on the cycle, but no path leads back to D.

### Novel Transfer Challenge

> [!question] The tiny flight recorder  
> A device logs each event as one 16-bit word:
>
| Bits | Meaning |
| --- | --- |
| 12 to 15 | job number |
| 8 to 11 | event: 1 = arrive, 2 = start, 3 = end |
| 0 to 7 | clock in ms, kept in one byte |
>
> The log, in time order, is:
>
> `0x11FA, 0x12FC, 0x21FE, 0x1304, 0x2204, 0x2309`
>
> Neighboring records are less than 256 ms apart. One worker serves jobs in FIFO order.
>
> 1. Write expressions that extract the three fields from a record `r`.
> 2. Build both jobs' timelines.
> 3. Suppose `0x2204` were missing. What could you still claim about job 2?
> 4. Two cores each run `count = count + 1` on a shared counter once per record they write, with no coordination. The log holds 6 records, but `count` started at 0 and reads 5. Explain how.

> [!check]- Answer & Why  
> **1. Fields:** shift down, then mask.
>
> 
>
```c
job   = (r >> 12) & 0xFu;
event = (r >> 8) & 0xFu;
time  = r & 0xFFu;
```
>
> **2. Timelines.** The clock bytes are 250, 252, 254, 4, 4, 9. The drop from 254 to 4 means the clock wrapped, so the last three times are really 260, 260, 265.
>
| Job | Queued | Running | Total |
| --- | --- | --- | --- |
| 1 | 250 to 252 (2 ms) | 252 to 260 (8 ms) | 10 ms |
| 2 | 254 to 260 (6 ms) | 260 to 265 (5 ms) | 11 ms |
>
> Subtracting raw bytes for job 1's run gives 4 − 252 = −248. Keeping only the low 8 bits gives 8, which is correct **because** the real gap is under 256 ms.
>
> **3. Missing start:** job 2 arrived at 254 and ended at 265, so its total is still 11 ms. An end directly from "queued" is not an allowed transition, so mark the split between queued and running as uncertain. The FIFO rule suggests it started no earlier than 260, when job 1 ended. That is an inference from the rule, and the log no longer shows the start itself.
>
> **4. Lost update:** both cores load the same old value into their own registers. Each adds 1, and each stores the same result. Two increments raise `count` by only 1. The counter alone does not tell you which two increments collided.

**Before moving on:** from a blank page, redraw the concept map and explain three of its arrows aloud. If an arrow is hard to explain, revisit the unit where it begins.
