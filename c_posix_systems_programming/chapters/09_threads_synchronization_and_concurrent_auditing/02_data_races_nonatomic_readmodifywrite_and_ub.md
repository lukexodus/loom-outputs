## Data Races: Non-Atomic Read-Modify-Write and UB

### Advance Organizer

In the last unit (ch09.it01) you learned that threads in one process **share** the heap and global variables but each has a **private stack**. That sharing is the whole point of threads: two workers can add to the same total, fill the same array, or serve the same connection table without copying data around.

The sharing also creates the oldest and nastiest bug in concurrent programming. If two threads touch the same memory at overlapping times and at least one of them writes, the program can produce wrong answers that change from run to run. This unit answers three questions:

1. What exactly is a **data race**?
2. Why does something as innocent as `counter++` fail when two threads run it?
3. Why does the C standard treat a data race as **undefined behavior** (UB), not merely as "a slightly stale value"?

Where this sits on your map:

| Earlier idea | How it returns here |
| --- | --- |
| ch01: registers, `mov`, load/store through memory operands | `counter++` becomes three instructions you can read |
| ch02: UB is a contract with the optimizer | A data race breaks the contract, so the compiler may do anything |
| ch09.it01: `pthread_create`/`pthread_join`, shared globals | Your two threads will share one global counter |

This unit only **diagnoses** the problem. The cures (mutexes and critical sections) come in the next unit, so you will not fix the race here. You will learn to see it precisely.

> [!question] Entry Prediction  
> Two threads each run this loop 1,000,000 times on one shared global `long counter`, starting at 0:
>
> 
>
```c
for (long i = 0; i < 1000000; i++) {
    counter++;
}
```
>
> After both threads are joined, `counter` is printed. Commit to a prediction: (a) always exactly 2000000, (b) usually 2000000 but occasionally a bit less, (c) somewhere between 1000000 and 2000000, different on each run, or (d) something else. Write your answer down, and give a one-sentence reason.
>
> > [!check]- Answer & Why  
> > The most defensible answer is **(c)**, with the caveat that the exact outcome is not guaranteed by anything. The total is typically well below 2000000 and varies between runs, because `counter++` is not one indivisible step. Each thread repeatedly reads the old value, adds one, and writes it back, and when the two threads' steps interleave, one thread's write erases the other's. Many people answer (a) because the source line looks like a single operation. The rest of this unit explains why that intuition is wrong at the instruction level, and why even (c) understates the problem: the real answer is that the C standard promises nothing at all.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete scenario (a shared whiteboard)

Imagine a whiteboard that shows the number `5`. Two clerks each need to add 1 to it. Each clerk follows this routine:

1. Walk up and **read** the number into their head.
2. **Calculate** the new number in their head (add 1).
3. Walk up and **write** the new number on the board.

If clerk A does all three steps and then clerk B does all three steps, the board shows `7`. Correct.

Now suppose they interleave:

1. A reads `5`.
2. B reads `5` (A has not written yet).
3. A computes `6` and writes `6`.
4. B computes `6` and writes `6`.

The board shows `6`. Two increments happened, but the board only advanced by one. This is a **lost update**: A's write was overwritten by B's write, which was computed from stale information.

The clerks are threads, the whiteboard is a shared variable, and the head is a **register**, which is private to each thread. That last point matters: each thread has its own register set (saved and restored by the OS when it switches threads), so the two "heads" really are separate.

#### Step 2: Representational (the real instructions)

In ch01 you learned that x86-64 cannot do arithmetic directly on the memory in most forms you used, and that `mov` copies between registers and memory. Here is what `counter++` becomes for a global `long counter`. Compile with `gcc -O0 -S` and you will see this (exact names vary by compiler):

```asm
mov   rax, QWORD PTR counter[rip]   ; LOAD:  copy counter from memory into rax
add   rax, 1                        ; ADD:   increment the private register
mov   QWORD PTR counter[rip], rax   ; STORE: copy rax back to memory
```

Reading each line using your ch01 skills:

- `counter[rip]` is a memory operand addressing the global relative to the program counter. The square-bracket form means "the memory at this address", exactly as in `[base + index*scale + disp]`.
- Line 1 is a memory **read**. Line 3 is a memory **write**. Line 2 touches only a register, so no other thread can see it.

So `counter++` is a **read-modify-write** sequence: three separate steps with a gap between the read and the write. A thread switch (or true simultaneous execution on another core) can occur in that gap.

> [!note] Boundary: optimized builds  
> With `-O2`, gcc may compile `counter++` in a loop very differently: it might keep `counter` in a register for the whole loop and store once at the end, or emit a single `add QWORD PTR counter[rip], 1`. That single-instruction form is still **not atomic** across cores unless it carries a special `lock` prefix, which the compiler will not add for plain `counter++`. The three-instruction picture is the clearest teaching model, not a promise about every compiler output.

#### Step 3: Worked example, producing a lost update

Two threads, T1 and T2, each execute the three instructions once. `counter` starts at 5. Each thread has its own private `rax`, written `T1.rax` and `T2.rax`.

| Step | Thread | Instruction | `T1.rax` | `T2.rax` | `counter` (memory) |
| --- | --- | --- | --- | --- | --- |
| 0 |  | (start) | ? | ? | 5 |
| 1 | T1 | `mov rax, [counter]` (load) | 5 | ? | 5 |
| 2 | T2 | `mov rax, [counter]` (load) | 5 | 5 | 5 |
| 3 | T1 | `add rax, 1` | 6 | 5 | 5 |
| 4 | T2 | `add rax, 1` | 6 | 6 | 5 |
| 5 | T1 | `mov [counter], rax` (store) | 6 | 6 | **6** |
| 6 | T2 | `mov [counter], rax` (store) | 6 | 6 | **6** |

**Causal rationale, step by step:**

- Steps 1-2: both threads load before either stores. After step 2, both private registers hold the *same stale snapshot* `5`.
- Steps 3-4: each thread adds 1 to its own copy. Neither can see the other's register, so neither knows the other is also computing `6`.
- Steps 5-6: T1 writes `6`. T2 then writes `6`, overwriting T1's write with an identical value. The memory never reaches 7.

Two increments ran. The counter advanced once. One increment was lost.

```mermaid
sequenceDiagram
    participant T1 as Thread 1 (rax)
    participant M as counter (memory)
    participant T2 as Thread 2 (rax)
    M->>T1: load 5
    M->>T2: load 5
    Note over T1: add 1 → 6
    Note over T2: add 1 → 6
    T1->>M: store 6
    T2->>M: store 6
    Note over M: final = 6, expected 7
```

> [!question] Faded Example: find a different interleaving  
> The table above lost an update by having both loads precede both stores. Using the same three instructions per thread and `counter` starting at 5, find a *different* ordering of the six steps (keeping each thread's own three steps in order) that also ends with `counter == 6`. Then find an ordering that ends with `counter == 7`. Write both as sequences like `T1-load, T2-load, ...`.
>
> > [!check]- Answer & Why  
> > **Another losing interleaving:** `T1-load, T1-add, T2-load, T1-store, T2-add, T2-store`.  
> > Trace: T1 loads 5, adds to 6. T2 loads 5 (memory still holds 5 because T1 has not stored). T1 stores 6. T2 adds to 6 and stores 6. Final `6`. The loss happens whenever T2's **load** falls between T1's load and T1's store, because T2 then works from a snapshot that T1's store is about to make stale.
> >
> > **A correct interleaving:** `T1-load, T1-add, T1-store, T2-load, T2-add, T2-store` (T1 finishes entirely first). T2 loads 6, adds to 7, stores 7. Final `7`.
> >
> > The pattern: the result is correct only if one thread's whole load-add-store sequence does not overlap the other's. Any overlap of the load-to-store windows can lose an update. With 6 steps and the per-thread order constraint there are 20 possible interleavings, and most of them overlap.

#### Step 4: Abstract rule

Now the general statement, with every term defined.

A **memory location** is a region of memory holding one scalar object, such as one `long`.

Two memory accesses **conflict** if they touch the same memory location and at least one of them is a **write**.

A **data race** (as C11 defines it, in the standard's own terms) occurs when two conflicting accesses happen in different threads, and **nothing orders one before the other**. "Ordering" is something the program must establish explicitly using synchronization tools. Plain loads and stores establish none. Mutexes, which you will meet in the next unit, are one such tool.

Two reads never conflict. A thread writing `a` while another thread writes `b` (different locations) does not race. The danger needs the combination: **same location, at least one write, no ordering**.

### First-Principles Mechanism & Misconceptions

#### Why the lost update happens: three ingredients

1. **The operation has a gap.** Read and write are separate instructions, so there is a window between them where the value in the register can go stale.
2. **Registers are private, memory is shared.** The thread cannot "notice" that someone else changed memory after its load. It only has its snapshot.
3. **Nothing forces threads to take turns.** The OS scheduler may switch threads at any instruction boundary on one core, and on a multi-core machine two threads literally run simultaneously. You do not control the interleaving.

Remove any one ingredient and the bug disappears. If threads ran strictly one after another, there is no overlap. If the update were one indivisible step, there is no gap. If the data were private to each thread, there is no sharing. The next units remove the third ingredient (mutexes) by making threads take turns on the dangerous region.

#### Why results vary run to run

The interleaving depends on timing: scheduler decisions, cache states, what else the machine is doing. Each run produces a different interleaving, so each run produces a different total. This is why races are called **nondeterministic**: the same program with the same input yields different results.

It also explains why races hide. A short program may run too briefly for the threads to overlap, so a test can pass a hundred times and fail in production.

#### Misconception 1: `counter++` is a single indivisible operation

> [!question] Predict  
> A classmate says: "`counter++` is one line of C and the CPU can do it in one instruction, `add [counter], 1`. So it can't be interrupted halfway." Predict: is this safe, and what part of the claim is true?
>
> > [!check]- Answer & Why (Refute -> Repair)  
> > **Refute:** "One line of C" says nothing about the machine. C statements compile into however many instructions the compiler needs, and the language gives no atomicity guarantee for `counter++` on a plain `long`. Even in the best case where gcc emits the single instruction `add QWORD PTR counter[rip], 1`, the CPU still performs it internally as read memory, add, write memory. On a multi-core machine another core can sneak in between those internal steps, because without an explicit `lock` prefix the hardware does not make the sequence indivisible across cores. So the claim fails twice: C does not promise it, and the hardware does not provide it by default.
> >
> > **Repair:** Treat every `++`, `+=`, `-=`, and similar compound update on shared data as **read, modify, write**: three steps with a gap. "Indivisible" is a property you must request explicitly (via mechanisms later in this chapter), never one you get for free.

#### Misconception 2: a data race just gives a stale value

This one is more dangerous, because even people who understand lost updates often hold it. The belief is: "The worst that can happen is I read an old number or lose an update. The memory still holds *some* value that was written by *some* thread."

> [!question] Predict  
> In ch02 you learned that the optimizer *assumes UB never happens*. The C11 standard says a data race on a non-atomic object is undefined behavior. Using only that fact, predict: could a compiler turn this code into an infinite loop, even though another thread sets `done = 1` after a moment?
>
> 
>
```c
int done = 0;            /* global, plain int, written by another thread */

void wait_for_done(void) {
    while (!done) { }    /* spin until the other thread sets done */
}
```
>
> > [!check]- Answer & Why (Refute -> Repair)  
> > **Yes, it can.** Reason as the compiler does. Within `wait_for_done`, nothing in this thread writes `done`. The compiler is entitled to assume there is no data race (a race would be UB, and it assumes UB never occurs). Under that assumption, no other thread is concurrently modifying `done` either, so its value cannot change during the loop. It may therefore load `done` **once** into a register before the loop and test the register forever. At `-O2`, gcc commonly does exactly this: the loop becomes `if (!done) for(;;){}`, an infinite loop, even after another thread stores 1 to `done`.
> >
> > **Refute:** The "stale value" model imagines the program as a fixed set of instructions that merely reads old data. But the optimizer rewrites the program *based on the no-race promise*. A stale value is one possible symptom. Others include the hoisted-load infinite loop above, a value that is never written back, or (for objects larger than one machine word, such as a 16-byte struct) a **torn** read in which half the bytes come from one write and half from another, producing a value no thread ever wrote.
> >
> > **Repair:** A data race is not "a read that returns something old". It is a violation of the contract between you and the compiler, and when the contract is broken the language makes **no guarantees about the whole program**. This is the same UB contract from ch02, with a new way to break it.

#### Boundary conditions: what a clean run proves

| Observation | What it proves |
| --- | --- |
| The program printed 2000000 once | Nothing. The interleaving on that run happened not to lose updates. |
| It printed 2000000 on 1000 runs | Still nothing. Races are timing-dependent; the machine, the load, or the loop length may mask them. |
| It printed a wrong total once | The program has a race (or another bug). A race is *demonstrated*. |
| Compiler gave no warning | Nothing. Compilers generally cannot detect races in general. |

**Asymmetry:** one wrong result can prove a bug exists. No number of correct results can prove a race is absent. To argue a program is race-free you must reason about ordering, not about test output.

Also note where the model does **not** apply: two threads that only **read** a location do not race. Two threads that write to **different** variables do not race on those variables. Variables private to one thread (locals on its own stack) cannot race unless a pointer to them is shared (recall the pass-by-pointer lifetime hazards from ch09.it01).

### Contrasting Cases

Study these side by side. For each, decide whether a data race exists before reading the verdict.

| Case | Code idea | Shared location? | Any write? | Ordered by synchronization? | Data race? |
| --- | --- | --- | --- | --- | --- |
| **A** | Two threads run `counter++` on a global | Yes (`counter`) | Yes (both write) | No | **Yes** |
| **B** | Two threads each run `total += 1` where `total` is a **local** variable in their own function | No (separate stacks) | Yes | n/a | **No** |
| **C** | Thread 1 reads `config_value` in a loop; Thread 2 also only reads `config_value`; nobody writes after startup | Yes | No | n/a | **No** (two reads never conflict) |
| **D** | Thread 1 runs `x++`; Thread 2 only *reads* `x` to print it | Yes | Yes (T1) | No | **Yes** (one writer plus one reader is enough) |
| **E** | Thread 1 writes `arr[0]`; Thread 2 writes `arr[1]` (different elements) | No (different locations) | Yes | n/a | **No** on the elements (but see note below) |
| **F** | `main` writes `counter = 0`, then calls `pthread_create`; the thread reads `counter` | Yes | Yes (`main`) | Yes: `pthread_create` orders everything `main` did before it | **No** |

**Reading the contrast:**

- **A vs B** isolates *sharing*: identical operation, but B's variable is private, so there is no conflict.
- **A vs C** isolates *writing*: same shared location, but without a write there is nothing to conflict.
- **A vs D** shows the common trap: a reader does not need to also write. One unordered reader is enough to make the writer's update a race.
- **E** is subtle and mostly safe in the C11 model (distinct array elements are distinct memory locations). Performance can suffer from **false sharing** when the elements sit on the same cache line, but that is a speed issue, not a correctness one, and outside this unit's scope.
- **F** is the non-example that matters most: the *same* variable accessed by two threads is **not** a race when something orders the accesses. `pthread_create` and `pthread_join` provide ordering (everything before the create is visible to the new thread; everything the thread did is visible after the join). This is why your ch09.it01 programs, which read results only after `pthread_join`, were race-free.

The inline diagram below summarizes the decision rule:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 250" role="img" aria-label="(svg_diagram) Data race decision flow: same location, at least one write, no ordering">  
 <title>(svg_diagram) Data race decision flow</title>  
 <rect x="20" y="20" width="150" height="50" rx="6" fill="none" stroke="currentColor" />  
 <text x="95" y="42" text-anchor="middle" font-size="12" fill="currentColor">Two threads access</text>  
 <text x="95" y="58" text-anchor="middle" font-size="12" fill="currentColor">the SAME location?</text>  
 <rect x="205" y="20" width="150" height="50" rx="6" fill="none" stroke="currentColor" />  
 <text x="280" y="42" text-anchor="middle" font-size="12" fill="currentColor">At least ONE</text>  
 <text x="280" y="58" text-anchor="middle" font-size="12" fill="currentColor">is a write?</text>  
 <rect x="390" y="20" width="150" height="50" rx="6" fill="none" stroke="currentColor" />  
 <text x="465" y="42" text-anchor="middle" font-size="12" fill="currentColor">Is one ordered before</text>  
 <text x="465" y="58" text-anchor="middle" font-size="12" fill="currentColor">the other (sync)?</text>  
 <line x1="170" y1="45" x2="205" y2="45" stroke="currentColor" />  
 <text x="187" y="38" text-anchor="middle" font-size="11" fill="currentColor">yes</text>  
 <line x1="355" y1="45" x2="390" y2="45" stroke="currentColor" />  
 <text x="372" y="38" text-anchor="middle" font-size="11" fill="currentColor">yes</text>  
 <line x1="95" y1="70" x2="95" y2="130" stroke="currentColor" />  
 <text x="108" y="105" font-size="11" fill="currentColor">no</text>  
 <line x1="280" y1="70" x2="280" y2="130" stroke="currentColor" />  
 <text x="293" y="105" font-size="11" fill="currentColor">no</text>  
 <line x1="465" y1="70" x2="465" y2="130" stroke="currentColor" />  
 <text x="478" y="105" font-size="11" fill="currentColor">yes</text>  
 <rect x="20" y="130" width="520" height="40" rx="6" fill="none" stroke="currentColor" />  
 <text x="280" y="155" text-anchor="middle" font-size="13" fill="currentColor">NO data race (no conflict, or accesses are ordered)</text>  
 <line x1="465" y1="70" x2="465" y2="130" stroke="currentColor" />  
 <rect x="330" y="190" width="210" height="45" rx="6" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="435" y="210" text-anchor="middle" font-size="13" fill="currentColor">DATA RACE → UB</text>  
 <text x="435" y="226" text-anchor="middle" font-size="11" fill="currentColor">(all three answers: yes, yes, no)</text>  
</svg>

### Exit Check (Unassisted Production)

Attempt each item without looking at earlier sections, then open the key.

> [!question] 1. Mechanism recall  
> From memory, write the three x86-64 instructions (Intel syntax) that `counter++` becomes for a global `long counter`, and state in one sentence which of the three steps can be interleaved with another thread to cause a lost update, and why.
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```asm
> > mov rax, QWORD PTR counter[rip]   ; load
> > add rax, 1                        ; add (register only)
> > mov QWORD PTR counter[rip], rax   ; store
> > ```
> >
> > The lost update happens when another thread's **load or store falls between this thread's load and store**. The window between the first and third instruction is where `rax` holds a snapshot that may no longer match memory. The middle `add` touches only a private register, so it is never itself the problem. If your answer used `inc` or a single `add [mem], 1`, it is still acceptable as long as you noted that the hardware performs a hidden read, modify, write and that it is not atomic across cores without a `lock` prefix.

> [!question] 2. Discrimination  
> For each snippet, say whether a data race exists, and name the one ingredient (same location / write / no ordering) that decides it.
>
> (a) Two threads both execute `printf("%ld\n", limit);` where `limit` is a global that is never modified after `main` sets it before creating the threads.  
> (b) Two threads each execute `hits++;` where `hits` is a global `int`.  
> (c) `main` creates a thread that runs `results[0] = compute();`, then `main` calls `pthread_join` on it, and only then reads `results[0]`.  
> (d) Thread 1 runs `ready = 1;` while Thread 2 runs `while (!ready) { }`, with `ready` a plain global `int`.
>
> > [!check]- Answer & Why  
> > (a) **No race.** Both accesses are reads, and the write happened before `pthread_create`, which orders it ahead of the threads' reads. No write conflicts remain. (Decider: no write after the ordering point.)  
> > (b) **Race.** Same location, both write, no ordering between the threads. This is exactly the lost-update scenario.  
> > (c) **No race.** The write (in the thread) and the read (in `main`) hit the same location, but `pthread_join` orders the thread's work before `main`'s read. (Decider: ordering exists.)  
> > (d) **Race.** One writer and one reader on the same plain variable with no ordering. Because it is UB, the compiler may hoist the load of `ready` out of the loop and spin forever, which is the Misconception 2 case. A reader does not need a writer on the same thread to participate; one unordered write anywhere is enough.

> [!question] 3. Novel transfer: write from blank  
> Without notes, write a complete C program in a blank file that:
>
> 1. Declares a global `long counter` initialized to 0.
> 2. Starts two threads (`pthread_create`), each incrementing `counter` 1,000,000 times with a plain `counter++` loop.
> 3. Joins both threads and prints the final value alongside the expected 2000000.
> 4. Then answer in prose: (i) run it five times and explain why the totals differ, tracing one lost update at the instruction level using your table from Step 3; (ii) state why seeing 2000000 on a run would not show the program is correct; (iii) say what *kind* of statement the C standard makes about this program (not "it returns a stale value").
>
> Compile with `gcc -Wall -Wextra -O0 -pthread race.c -o race`. (The `-pthread` flag tells gcc to compile and link with thread support. `-O0` keeps the load-add-store shape visible. Try `-O2` afterward and note whether the totals change.)
>
> > [!check]- Answer & Why  
> > A reference solution:
> >
> > 
> >
> > ```c
> > #include <pthread.h>
> > #include <stdio.h>
> >
> > #define ITERS 1000000L
> >
> > long counter = 0;               /* shared, plain, unprotected */
> >
> > static void *worker(void *arg)
> > {
> >     (void)arg;                  /* unused: silences -Wextra */
> >     for (long i = 0; i < ITERS; i++) {
> >         counter++;              /* load, add, store: NOT atomic */
> >     }
> >     return NULL;
> > }
> >
> > int main(void)
> > {
> >     pthread_t t1, t2;
> >
> >     if (pthread_create(&t1, NULL, worker, NULL) != 0) {
> >         fprintf(stderr, "pthread_create t1 failed\n");
> >         return 1;
> >     }
> >     if (pthread_create(&t2, NULL, worker, NULL) != 0) {
> >         fprintf(stderr, "pthread_create t2 failed\n");
> >         return 1;
> >     }
> >     pthread_join(t1, NULL);
> >     pthread_join(t2, NULL);
> >
> >     printf("counter = %ld (expected %ld)\n", counter, 2 * ITERS);
> >     return 0;
> > }
> > ```
> >
> > Checking your own version: the counter must be **global** (not a local, which would make each thread private and hide the race, per Contrasting Case B). The `worker` signature must be `void *(*)(void *)`. Both `pthread_join` calls must come before the `printf` (reading earlier would itself be a race, per Case F/(c)). Checking the thread-creation return values is the same habit you built with `malloc` and `open`.
> >
> > **(i)** Totals differ because each run interleaves the two threads' load-add-store sequences differently, depending on scheduling and cores. A lost update occurs whenever one thread loads while the other has loaded but not yet stored: both hold the same snapshot, both add 1, both store the same result, and two increments yield one (see the Step 3 table, rows 1-6). Each such event subtracts 1 from the final total, so totals fall below 2000000 by an amount that varies per run. At `-O2` you may see very different behavior (a total close to 2000000, or exactly 1000000 if the compiler keeps `counter` in a register per thread and each stores its private final count). Any of these is allowed because the program is UB.
> >
> > **(ii)** A run reading exactly 2000000 only shows that the particular interleaving avoided overlap (or that timing hid it). Correctness would require an argument that *every possible* interleaving is ordered, and a clean test cannot give that. One wrong total proves a bug; no number of right totals proves its absence.
> >
> > **(iii)** The standard says the program has **undefined behavior** (a data race on a non-atomic object), meaning it imposes **no requirements at all** on what the program does. Not "an old value", and not even "some value some thread wrote".

> [!question] 4. Spiral link (ch02.it03 and ch09.it01)  
> (a) In one or two sentences, connect this unit to ch02's "Undefined Behavior as a Contract With the Optimizer": what is the contract here, and what is a concrete way the optimizer exploits it? (b) A teammate writes a thread that receives a pointer to a **local** `int result` on `main`'s stack, writes `result = 42`, and `main` reads `result` immediately after `pthread_create` returns (before any join). Identify the problem using this unit's definition and ch09.it01's lifetime ideas.
>
> > [!check]- Answer & Why  
> > **(a)** The contract: you promise the program contains no UB, and in return the compiler may optimize assuming it. For races, the promise includes "no other thread modifies this plain variable while I access it unordered", so the compiler may cache the value in a register, reorder or merge accesses, or drop stores. The `while (!done)` loop compiled into an infinite loop is the concrete case.
> >
> > **(b)** `main` reads `result` while the thread may still be writing it, with no ordering between them (`pthread_create` orders only things *before* the create, not the thread's later work). That is two conflicting accesses with no synchronization: a **data race**, so UB. Separately, if `main` returned or the stack frame went out of scope before the thread wrote, that is the ch09.it01 hazard of a thread writing to dead stack memory. The fix for this specific case is to read `result` only after `pthread_join` (which orders the thread's work before the join returns). The general fix for a shared counter arrives next unit.

### Retention Anchors

**Primitives (lean definitions)**

- **Conflict:** same memory location, at least one write.
- **Data race:** two conflicting accesses in different threads with **no ordering** between them. In C11 this is **undefined behavior** for non-atomic objects.
- **Read-modify-write:** `counter++` is load → add → store, with a gap between load and store. A register snapshot goes stale when another thread writes in that gap.

**Causal edges**

- Shared memory + private registers + unordered threads → stale snapshots → lost updates.
- Data race → UB → optimizer may assume it never happens → hoisted loads, dropped stores, torn values, any behavior.
- A clean run → proves nothing; one wrong total → proves a bug. Races are timing-dependent and hide.
- `pthread_create` and `pthread_join` **order** accesses on either side of them, so create-before and join-after are not races.

**Refuted misconceptions**

- ✗ "`counter++` is a single indivisible operation." → It is read-modify-write; even one `add [mem], 1` is not atomic across cores without a `lock` prefix.
- ✗ "A data race just returns a stale value." → It is UB: the compiler may transform the whole program, so infinite loops, lost stores, and torn values are all permitted outcomes.

**Next:** ch09.it03 introduces mutexes, critical sections, and the invariants they protect, which add the *ordering* that this unit showed to be missing.
