## State and Trace Tables

### Advance Organizer

**Goal.** By the end you can (1) say what a program's *state* is at any moment, (2) fill in a *before-and-after trace table* that records which values change at each step, and (3) list, in order, the memory addresses a short array loop reads.

**Why this comes first.** Later units ask you to follow a processor step by step, watching which values change, and to read lists of memory addresses to judge cache behavior. Both skills start with a trace table on code small enough to run in your head.

**Prerequisites, one line each.**

- *Reading a table:* a row is one case, a column is one kind of fact, and you read across a row to see one case.
- *Loop over an array (reading only):* `for i in 0..3` runs its body once for each value of `i`, and `a[i]` means "the element at position `i`", counting from 0.
- *ch00.it04, memory as numbered bytes:* memory is a long row of byte-sized cells, each with an address. An element's address is `base + index × size`.

**Three new terms.**

- **State** is the complete set of values held at one instant that decides what happens next.
- A **before-and-after trace table** has one row per step. Columns show the relevant values before the step, what the step did, and the values after it.
- An **address trace of a loop** is the ordered list of memory addresses the loop touches, first to last.

**Use this procedure when** you must predict what a short piece of code does, or what memory it touches, without running it.

---

> [!question] Entry Prediction  
> This loop sums a 4-element array. Each element is 4 bytes, and the array starts at address `0x1000`.
>
> 
>
```
sum = 0
for i in 0..3:
    sum = sum + a[i]
```
>
> The names `sum` and `i` each appear several times in this code. Before reading on, predict two things. (a) Roughly how many memory addresses does a "list every memory access" trace contain if you count *every variable use*? (b) After the loop finishes, are the four array elements the same as before, or were they used up?

> [!check]- Answer & Why  
> **Likely naive answers:** (a) a dozen or more accesses, because `sum` and `i` are used on every pass, and (b) the elements are "consumed" because the loop read them.
>
> **Source-level answer:** (a) The trace lists only **4 addresses**, one per array element. `sum` and `i` are *state* that the processor holds while it works, and they are not array cells you fetch from the array. (b) The elements are unchanged, because **reading copies a value out and leaves the original in place**.
>
> Both naive answers feel plausible because we picture "using a variable" as fetching it from somewhere, and "reading" as taking something away. The worked example below tests both ideas against a trace.

---

### Conceptual Why + Worked Example

**Why a trace table works.** A program is a sequence of small steps, and each step changes some values and leaves the rest alone. If you record the state *before* each step and the state *after*, you never have to hold the whole program in your head. You only have to get one row right, and the next row starts from where the last one ended. The "after" of one row is the "before" of the next, which is what keeps the table honest.

**The data.** Array `a` is stored in memory starting at `0x1000`, with 4 bytes per element, holding the values 3, 5, 2, 6. Memory (shaded below) is separate from the processor's own working values.

```mermaid
flowchart LR
  subgraph MEM["Memory (byte-addressable)"]
    A0["0x1000: a[0] = 3"]
    A1["0x1004: a[1] = 5"]
    A2["0x1008: a[2] = 2"]
    A3["0x100C: a[3] = 6"]
  end
  subgraph CPU["Held inside the processor while running"]
    S["sum"]
    I["i"]
  end
  A0 -- "read a[i]: copy value out, cell unchanged" --> S
  I -. "chooses which cell: base + i x 4" .-> A0
```

The solid arrow is the only data transfer from memory in the loop, and the dotted line shows `i` selecting the cell. `sum` and `i` stay on the processor side, so they cause no array reads.

**Step 1: Name the state.** The values that matter are `i`, `sum`, and the four array cells. Before the loop, `sum = 0`, and `i` is about to take the value 0.

**Step 2: Choose columns.** We need `i`, `sum` before, which element is read and its address, the value read, `sum` after, and whether the array changed. The address column uses `base + i × size`, which is exactly the formula from ch00.it04.

**Step 3: Fill one row at a time.**

| Step | `i` | `sum` before | Element read | Address = `0x1000 + i×4` | Value read | `sum` after | Array changed? |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | `a[0]` | `0x1000` | 3 | 3 | no |
| 2 | 1 | 3 | `a[1]` | `0x1004` | 5 | 8 | no |
| 3 | 2 | 8 | `a[2]` | `0x1008` | 2 | 10 | no |
| 4 | 3 | 10 | `a[3]` | `0x100C` | 6 | 16 | no |

**Why each cell is right.**

- *`sum` before in step 2 is 3.* It is copied from "`sum` after" in step 1, because the state carries forward untouched.
- *The address steps by 4.* Elements are 4 bytes wide, so each next element begins 4 bytes later. `0x1000 + 3×4 = 0x1000 + 0xC = 0x100C`, since 12 in hex is `C`.
- *"Array changed?" is always "no."* Each row copies a value from a cell into `sum`, and no step writes to any array cell.

**Step 4: Read off the two results.**

- **Final state:** `sum = 16`, and the array is still 3, 5, 2, 6.
- **Address trace of the loop:** `0x1000, 0x1004, 0x1008, 0x100C`. It has 4 entries (one per iteration), in that order.

**Both misconceptions refuted by the table.** (1) The code names `sum` and `i` many times, yet the address trace has only 4 entries, so naming a variable does not by itself mean a memory access. (2) The "Array changed?" column never says "yes," so reading does not remove or alter what is read. Only `sum`, a separate piece of state, changed.

---

### Faded Example

Same method, different data. An array `b` has **4 elements of 2 bytes each**, starting at `0x2000`, holding 7, 1, 9, 4.

```
total = 0
for i in 0..3:
    total = total + b[i] * 2
```

The address formula is `0x2000 + i × 2`. Row 1 is done for you. Fill in the rest, then write the address trace.

| Step | `i` | `total` before | Address | Value read | `total` after |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | `0x2000` | 7 | 14 |
| 2 | 1 | 14 | ? | ? | ? |
| 3 | 2 | ? | ? | ? | ? |
| 4 | 3 | ? | ? | ? | ? |

> [!question] Fill in rows 2 to 4, then state the address trace and the final contents of `b`.

> [!check]- Answer & Why
>
| Step | `i` | `total` before | Address | Value read | `total` after |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | `0x2000` | 7 | 14 |
| 2 | 1 | 14 | `0x2002` | 1 | 16 |
| 3 | 2 | 16 | `0x2004` | 9 | 34 |
| 4 | 3 | 34 | `0x2006` | 4 | 42 |
>
> **Address trace:** `0x2000, 0x2002, 0x2004, 0x2006`. **Final `b`:** still 7, 1, 9, 4.
>
> **Why.** The spacing is 2 because the element size is 2 bytes. Using the earlier unit's 4 here is the most common slip. Each "after" is the previous "before" plus twice the value read: $14 + 1\times2 = 16$, $16 + 9\times2 = 34$, $34 + 4\times2 = 42$. The `× 2` changes only `total`. It does not change the stored element, because the multiplication happens on the copied value.

---

### Boundary Conditions & Failure Modes

A source-level trace shows **logical accesses**: the accesses the code as written asks for, in order. It stops being a complete account in these situations.

| Situation | What goes wrong with the trace | What to do |
| --- | --- | --- |
| **Compiler keeps values inside the processor.** | A compiler may hold `sum` in a tiny storage slot inside the processor for the whole loop, so it never goes to memory. The same applies to an array element read twice in the code: the compiler may fetch it once and reuse it. | Treat your trace as "what the source asks for." The real hardware may do fewer accesses. [Inference] For a plain sum loop like the one above, real hardware typically does exactly the 4 array reads. |
| **The loop writes memory.** | If the body assigns `a[i] = ...`, the array state *does* change, and each write is also an access with an address. | Add a "Write?" marker to the address trace, and add the array's contents as state columns. |
| **Code reads the same element twice.** | `if a[i] > m: m = a[i]` reads `a[i]` twice at source level. | Decide in advance whether you are tracing the source as written (two reads) or what hardware may do (possibly one). Say which one you chose. |
| **Wrong element size or loop bounds.** | Stepping by 4 for 2-byte elements, or running `i` from 1 to 4 when the array has indices 0 to 3, gives wrong addresses. | Re-derive each address from `base + i × size`, and check the first and last `i`. |
| **Other memory traffic is invisible.** | The processor also fetches the program's own instructions from memory, which this trace does not list. | This trace covers *data* accesses of the array only. |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] **Problem 1 (unassisted).** Array `c` has 4 elements of 4 bytes each, starting at `0x0200`, holding 2, 8, 1, 5. The loop runs **backwards**:
>
> 
>
```
sum = 0
for i from 3 down to 0:
    sum = sum + c[i]
```
>
> Build a before-and-after trace table. Then give (a) the address trace, in order, (b) the final `sum`, (c) the final contents of `c`, and (d) how many array addresses appear in the trace, versus how many times the name `sum` appears in the loop body.

> [!check]- Answer & Why
>
| Step | `i` | `sum` before | Address = `0x0200 + i×4` | Value read | `sum` after |
| --- | --- | --- | --- | --- | --- |
| 1 | 3 | 0 | `0x020C` | 5 | 5 |
| 2 | 2 | 5 | `0x0208` | 1 | 6 |
| 3 | 1 | 6 | `0x0204` | 8 | 14 |
| 4 | 0 | 14 | `0x0200` | 2 | 16 |
>
> (a) `0x020C, 0x0208, 0x0204, 0x0200`. (b) `sum = 16`. (c) Still 2, 8, 1, 5. (d) 4 array addresses, while `sum` is named twice in the body (once on each side of the `=`) and produces no array address.
>
> **Why.** Running the loop backwards reverses the order of the trace but not its content, because the address still comes from `base + i × size`. The final sum matches the forward case because adding the same numbers in a different order gives the same total. The trace's order matters for later topics, but the arithmetic result does not change.

> [!question] **Problem 2 (transfer, a case where the array does change).** Array `d` has 3 elements of 4 bytes each, starting at `0x3000`, holding 10, 20, 30.
>
> 
>
```
for i in 0..2:
    d[i] = d[i] + 1
```
>
> List the address trace in order, marking each access as a read (R) or write (W). Then give the final contents of `d`, and say in one sentence how this differs from Problem 1.

> [!check]- Answer & Why  
> **Address trace:** R `0x3000`, W `0x3000`, R `0x3004`, W `0x3004`, R `0x3008`, W `0x3008`.  
> **Final `d`:** 11, 21, 31.
>
> **Why.** Each pass reads the old value, adds 1 to the copy, and then writes the result back to the *same* cell, so the same address appears twice in a row, once for the read and once for the write. The difference from Problem 1 is that here a step writes into the array, so the "Array changed?" column would say *yes*. Even so, the read itself did not change the cell. The change came from the separate write that followed it.

---

### Retention Anchors

**Decision triggers**

- "Predict what code does or touches" → list the state, make one row per step, and fill before/after columns.
- "List the addresses" → compute `base + index × size` for each iteration, and write the results in loop order.

**Invariants**

- The "after" of one row equals the "before" of the next.
- A **read** copies a value out and leaves memory unchanged. Only a **write** changes memory.
- The address spacing equals the element size.

**Common error traps**

- Counting every variable name in the code as a memory access. Only the array reads (and writes) go in the address trace.
- Spacing addresses by the wrong size, or forgetting that hex `C` means 12.
- Treating a source-level trace as the exact hardware behavior. It shows logical accesses, and a compiler may keep values inside the processor and skip some memory reads.

**Next:** the following unit (ch00.it06) turns to time, clock rates, and weighted averages.
