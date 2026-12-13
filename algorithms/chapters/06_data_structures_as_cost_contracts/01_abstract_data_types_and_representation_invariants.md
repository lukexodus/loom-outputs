## Abstract data types and representation invariants

### Advance Organizer

In problems, instances, and levels of abstraction (ch01.it01), you separated **what** must be computed from **how**. This unit applies the same split to *stored data*.

A program often needs to hold items and hand them back in a particular order. You want to promise the order and the cost to whoever uses your code, while staying free to choose how the items sit in memory.

| You already know | This unit adds |
| --- | --- |
| Precondition and postcondition for one function | A contract for a group of functions that share data |
| Loop invariant: true before every iteration test | Representation invariant: true before and after every operation |
| Cost function $T(n)$ | Cost promises attached to each operation |

Two defaults hold throughout. Code is Python, and every container has a **fixed capacity** $C$, the most items it can ever hold.

> [!question] Entry Prediction  
> A waiting line is stored in an array with 3 slots. Items `a`, `b`, `c` arrive in that order. Then the oldest one, `a`, leaves. Now `d` arrives.
>
> There is room for `d`, but no free slot after `c`. **Must `b` and `c` be moved?** Commit to yes or no, and say where `d` goes.

> [!check]- Answer & Why  
> **No.** `d` can go into slot 0, which `a` vacated. You only need to remember that the line now *starts* at slot 1 and continues around to slot 0.
>
> Moving `b` and `c` also works, but it is a choice. The promise "items leave in arrival order" says nothing about which slot holds the oldest item.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two ways of handing things back

- A pile of plates: you add to the top and take from the top. The **last** plate in is the **first** out (LIFO). This is a **stack**.
- A ticket line: people join at the back and are served from the front. The **first** in is the **first** out (FIFO). This is a **queue**.

The same calls give different answers:

| Call | Stack holds (oldest first) | Queue holds (oldest first) |
| --- | --- | --- |
| add `a` | `a` | `a` |
| add `b` | `a, b` | `a, b` |
| remove | returns **`b`**, leaving `a` | returns **`a`**, leaving `b` |

#### Representational: the contract

An **interface** is the list of operations a user may call, plus what each one promises. An **implementation** is the stored data and the code that keeps those promises. A type described only by its interface is called an **abstract data type**.

Describe the contents as a sequence $S$, oldest first, with $m$ items. This $S$ is a mathematical description, not an array.

**Stack contract**

| Operation | Precondition | Postcondition |
| --- | --- | --- |
| `new(C)` | $C \ge 0$ | $S$ is empty |
| `push(x)` | $m < C$ | $x$ is added at the newest end of $S$ |
| `pop()` | $m > 0$ | the **newest** item is removed and returned |
| `is_empty()` | none | returns whether $m = 0$; $S$ unchanged |

**Queue contract**

| Operation | Precondition | Postcondition |
| --- | --- | --- |
| `new(C)` | $C \ge 1$ | $S$ is empty |
| `enqueue(x)` | $m < C$ | $x$ is added at the newest end of $S$ |
| `dequeue()` | $m > 0$ | the **oldest** item is removed and returned |
| `is_empty()` | none | returns whether $m = 0$; $S$ unchanged |

Neither table mentions an array, an index, or a slot.

#### Worked Example 1: a stack in an array

In the code below, `class` bundles data with the functions that use it. `self.A` means "the array `A` belonging to this particular stack". Each stored variable, such as `A` or `size`, is called a **field**.

```python
class Stack:
    def __init__(self, C):      # this is new(C)
        self.C = C
        self.A = [None] * C     # C empty slots
        self.size = 0

    def push(self, x):          # requires size < C
        self.A[self.size] = x
        self.size = self.size + 1

    def pop(self):              # requires size > 0
        self.size = self.size - 1
        return self.A[self.size]

    def is_empty(self):
        return self.size == 0
```

Why each choice was made:

1. The newest item sits at the right end of the used part, so adding or removing it disturbs no other item.
2. `size` does two jobs: it counts the items and it names the first free slot.
3. `pop` lowers `size` first, because the newest item is at index `size - 1`.
4. `pop` does not erase the slot. Anything at index `size` or beyond is a **leftover** that no longer counts.

Point 4 shows that the array alone does not tell you the contents. You need two statements:

- **Invariant** (which field values are legal): $0 \le \text{size} \le C$.
- **Reading rule** (what legal values mean): $S = A[0], A[1], \ldots, A[\text{size}-1]$.

`push`, `pop`, and `is_empty` each do a fixed number of primitive operations, so each is $\Theta(1)$. Creating the array costs $\Theta(C)$.

#### Worked Example 2: a queue that shifts

The simplest queue keeps the same reading rule, so the oldest item is always at `A[0]`. `enqueue` is identical to `push`. `dequeue` must close the gap:

```python
    def dequeue(self):          # requires size > 0
        x = self.A[0]
        for i in range(1, self.size):
            self.A[i - 1] = self.A[i]
        self.size = self.size - 1
        return x
```

This queue is **correct**. It is also slow: `dequeue` does `size - 1` moves, which is $\Theta(m)$. Emptying a queue of $m$ items takes $(m-1) + (m-2) + \cdots + 0 = m(m-1)/2$ moves, which is $\Theta(m^2)$.

#### Worked Example 3: a circular queue

Instead of moving the items, move the **start**. Keep a field `front`, the index of the oldest item. When an index runs past the end, wrap it to 0 using `mod` (written `%`).

```python
class Queue:
    def __init__(self, C):      # requires C >= 1
        self.C = C
        self.A = [None] * C
        self.front = 0
        self.size = 0

    def enqueue(self, x):       # requires size < C
        back = (self.front + self.size) % self.C   # first free slot
        self.A[back] = x
        self.size = self.size + 1

    def dequeue(self):          # requires size > 0
        x = self.A[self.front]
        self.front = (self.front + 1) % self.C
        self.size = self.size - 1
        return x

    def is_empty(self):
        return self.size == 0
```

Trace with $C = 3$, where `–` means never written:

| Call | `front` | `size` | `A` | Queue, oldest first |
| --- | --- | --- | --- | --- |
| `new(3)` | 0 | 0 | `[–, –, –]` | empty |
| `enqueue(a)` | 0 | 1 | `[a, –, –]` | a |
| `enqueue(b)` | 0 | 2 | `[a, b, –]` | a, b |
| `enqueue(c)` | 0 | 3 | `[a, b, c]` | a, b, c |
| `dequeue()` → a | 1 | 2 | `[a, b, c]` | b, c |
| `enqueue(d)` | 1 | 3 | `[d, b, c]` | b, c, d |
| `dequeue()` → b | 2 | 2 | `[d, b, c]` | c, d |
| `dequeue()` → c | 0 | 1 | `[d, b, c]` | d |

The picture shows the moment just after `enqueue(d)`:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 180" width="420" role="img">  
<title>Wrapped queue in a 3-slot array (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="2">  
<rect x="60" y="55" width="90" height="50" />  
<rect x="150" y="55" width="90" height="50" />  
<rect x="240" y="55" width="90" height="50" />  
<path d="M285 55 C 285 15, 105 15, 105 50" />  
<path d="M99 42 L105 52 L111 42" />  
<path d="M195 165 L195 130 M189 140 L195 129 L201 140" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="14" text-anchor="middle">  
<text x="195" y="16">wrap: after A[2] comes A[0]</text>  
<text x="105" y="85">d (3rd)</text>  
<text x="195" y="85">b (1st)</text>  
<text x="285" y="85">c (2nd)</text>  
<text x="105" y="122">A[0]</text>  
<text x="195" y="122">A[1]</text>  
<text x="285" y="122">A[2]</text>  
<text x="240" y="160">front = 1</text>  
</g>  
</svg>

- **Invariant:** $C \ge 1$, $0 \le \text{front} < C$, and $0 \le \text{size} \le C$.
- **Reading rule:** for $k = 0, 1, \ldots, \text{size}-1$, the $k$-th oldest item (counting from 0) is $A[(\text{front} + k) \bmod C]$.

#### Abstract: the rule

A **representation invariant** is a condition on the fields that is true whenever no operation is in progress. "Representation" means the way the abstract sequence is represented in memory.

To use one, prove two things:

1. **Establish:** `new` makes the invariant true.
2. **Preserve:** for *every* operation, if the invariant and the precondition hold before the call, then the invariant holds after it, and the reading rule shows the promised change to $S$.

### First-Principles Mechanism & Misconceptions

#### Why two proof steps cover every program

A user may call operations in any order, any number of times. You cannot test every order. Induction on the number of calls $k$ covers them all:

- **Base case** ($k = 0$): `new` establishes the invariant.
- **Inductive step:** assume it holds after $k$ legal calls. Call $k+1$ is one of the listed operations, and each one preserves it.

This is initialization and maintenance from loop invariants (ch03.it02). The "iterations" are now calls chosen by the user. There is no exit step, because the user may always call again.

```mermaid
flowchart LR
    N["new"] -->|"establishes invariant"| T["Between calls:<br/>invariant TRUE"]
    T -->|"a legal call starts"| M["Inside the call:<br/>may be temporarily false"]
    M -->|"call returns: restored"| T
```

For example, suppose `dequeue` updated `front` in two lines: first `front = front + 1`, then `front = front % C`. Between those lines, `front` may equal $C$. That is harmless because no other operation can run there in an ordinary single-threaded program (one instruction stream).

#### Worked proof: the circular queue

Write $f$ and $s$ for `front` and `size` before the call. `new` sets both to 0, which is legal since $C \ge 1$, and the queue reads as empty.

**`enqueue(x)`**, assuming $s < C$:

1. `front` is unchanged, and the new size $s+1$ is at most $C$. The invariant holds.
2. The write goes to $(f+s) \bmod C$. An old item $k < s$ lives at $(f+k) \bmod C$. The numbers $f+s$ and $f+k$ differ by $s-k$, which is between $1$ and $C-1$. Their remainders therefore differ, so **no old item is overwritten**.
3. The reading rule now gives the old items followed by $x$ at position $k = s$.

**`dequeue()`**, assuming $s > 0$:

1. The new front $(f+1) \bmod C$ is in range, and $s - 1 \ge 0$. The invariant holds.
2. The returned value $A[f]$ is item $k=0$, the oldest.
3. The new item $k$ is at $(((f+1) \bmod C) + k) \bmod C = (f + (k+1)) \bmod C$, which is the old item $k+1$. Exactly the oldest item was removed.

**`is_empty()`** changes no field, so it preserves everything. $\blacksquare$

Every operation here is $\Theta(1)$ in the worst case. A contract can promise cost as well as behaviour. The shifting queue meets the behaviour contract but cannot meet a promise of $\Theta(1)$ `dequeue`.

#### Boundary conditions

- **Breaking a precondition voids the promise.** `pop()` on an empty stack sets `size` to $-1$. Python reads `A[-1]` as the *last* slot, so with $C \ge 1$ you get a value back with no error, and the invariant is now broken. A defensive version checks `size > 0` and raises an error before changing anything.
- **Only the operations may change the fields.** If outside code sets `q.front = 17`, the induction no longer applies. Python does not enforce this, so it is a rule users must follow.

#### Misconception 1: "The interface forces a memory layout"

> [!question] Predict  
> A tester can call `new`, `enqueue`, `dequeue`, and `is_empty`, but cannot look at the fields. Both queues get the same legal calls. Can any sequence of calls reveal whether the queue shifts or wraps, using returned values alone?

> [!check]- Answer & Why  
> **Refute:** no. Each implementation is proved to match the same $S$ after every call, so their return values are always identical. In memory they differ: after `a, b, c` in, one out, `d` in, the shifting queue holds `[b, c, d]` and the circular queue holds `[d, b, c]`.
>
> **Repair:** the interface fixes *behaviour*. The implementation chooses the layout. A stopwatch might tell them apart, which is why cost promises are stated separately.

#### Misconception 2: "The invariant only has to hold after the last operation"

> [!question] Predict  
> A programmer drops the `% self.C` from `dequeue`, leaving `self.front = self.front + 1`. With $C=3$ they run three enqueues and then three dequeues. All three returned values are correct and `is_empty()` says `True`. Is the code fine?

> [!check]- Answer & Why  
> **Refute:** no. `front` is now 3, which violates $\text{front} < C$. Continue with `enqueue(d)`: it computes $(3+0) \bmod 3 = 0$ and works. Then `dequeue()` reads `A[3]` and crashes.
>
> The crash appears on a line that was not edited. The damage was done by an earlier call.
>
> **Repair:** there is no known "last operation", since the user may always call again. Each operation's proof *assumes* the invariant at entry, so each operation must *restore* it before returning.

### Contrasting Cases

| Design | Fields | Where is the oldest item? | `dequeue` | Valid queue? |
| --- | --- | --- | --- | --- |
| Shifting | `A, size` | always `A[0]` | $\Theta(m)$ | Yes |
| Circular | `A, front, size` | `A[front]` | $\Theta(1)$ | Yes |
| Two indices only | `A, front, back` | `A[front]`, if nonempty | $\Theta(1)$ | **No**, as described below |

#### Non-example: a state with two meanings

Let `back` be the first free slot, and drop `size`. With $C = 3$, compare two histories:

| History | `A` | `front` | `back` | True contents |
| --- | --- | --- | --- | --- |
| enqueue a, b, c | `[a, b, c]` | 0 | 0 | a, b, c (full) |
| enqueue a, b, c, then dequeue three times | `[a, b, c]` | 0 | 0 | empty |

The fields are identical, but the contents differ. No reading rule can exist, so `is_empty()` cannot be written correctly.

Two repairs work. You can store `size`, as above. Or you can add the invariant "at most $C-1$ items are stored", so that `front == back` can only mean empty.

#### Faded Example: a stack that grows leftward

> [!question] Complete the missing operation  
> This stack fills the array from the right. `top` is the index of the newest item.
>
> - Invariant: $0 \le \text{top} \le C$
> - Reading rule: $S = A[C-1], A[C-2], \ldots, A[\text{top}]$
>
> 
>
```python
def __init__(self, C):
    self.C = C
    self.A = [None] * C
    self.top = C

def pop(self):             # requires top < C
    x = self.A[self.top]
    self.top = self.top + 1
    return x
```
>
> Write `push(x)` with its precondition, and argue that it preserves the invariant.

> [!check]- Answer & Why
>
> 
>
```python
def push(self, x):         # requires top > 0
    self.top = self.top - 1
    self.A[self.top] = x
```
>
> **Why:** `top > 0` means a free slot exists to the left. After lowering it, `top` is still at least 0 and less than $C$. The write is to a slot outside the old contents, so no item is lost. The reading rule now ends with $x$, the newest item.
>
> The order of the two lines matters. Writing first would overwrite the current newest item, and on an empty stack would index `A[C]`, past the end.
>
> This is the same stack contract as Worked Example 1 with a different layout.

### Exit Check (Unassisted Production)

Close the material above and write your answer before opening each block.

> [!question] 1. Mechanism recall  
> From a blank page, give the circular queue's fields, invariant, reading rule, `enqueue`, and `dequeue`. Then state what you must prove about them.

> [!check]- Answer & Why  
> Fields: `A` (length $C \ge 1$), `front`, `size`.
>
> Invariant: $0 \le \text{front} < C$ and $0 \le \text{size} \le C$.
>
> Reading rule: item $k$, for $0 \le k < \text{size}$, is $A[(\text{front}+k) \bmod C]$.
>
> 
>
```python
def enqueue(self, x):      # requires size < C
    self.A[(self.front + self.size) % self.C] = x
    self.size += 1

def dequeue(self):         # requires size > 0
    x = self.A[self.front]
    self.front = (self.front + 1) % self.C
    self.size -= 1
    return x
```
>
> Prove that `new` establishes the invariant, and that every operation preserves it and changes $S$ as the contract says. **Why both:** keeping indices in range is not enough. A `dequeue` that does nothing to the fields keeps the invariant but breaks the contract.

> [!question] 2. Discrimination  
> $C = 4$. (a) What queue does `A = [q, r, s, p]`, `front = 3`, `size = 2` represent? (b) Which of these are legal: (`front=0, size=0`), (`front=2, size=0`), (`front=4, size=0`)? (c) Is it a problem if two different field states mean the same queue?

> [!check]- Answer & Why  
> (a) `p, q`: read `A[3]`, then wrap to `A[0]`. The values `r` and `s` are leftovers.
>
> (b) The first two are legal and both mean empty. The third is illegal because `front` must be less than 4.
>
> (c) No. Many states may stand for one queue. The failure is **one state standing for two queues**, because then the code cannot know which answer to give.

> [!question] 3. Novel transfer  
> Extend the array stack with `get_min()`, which returns the smallest item without removing it, in $\Theta(1)$. Items are numbers. `push` and `pop` must stay $\Theta(1)$. Choose extra data, state the invariant, and show that it is preserved. Hint: why does a single variable `lowest` fail?

> [!check]- Answer & Why  
> A single `lowest` fails because after popping the minimum you would have to scan for the next one, costing $\Theta(m)$.
>
> Keep a second array `M`. Invariant: $0 \le \text{size} \le C$, and for every $i < \text{size}$, $M[i] = \min(A[0], \ldots, A[i])$.
>
> 
>
```python
def push(self, x):         # requires size < C
    self.A[self.size] = x
    if self.size == 0:
        self.M[0] = x
    else:
        self.M[self.size] = min(x, self.M[self.size - 1])
    self.size += 1

def get_min(self):         # requires size > 0
    return self.M[self.size - 1]
```
>
> `pop` is unchanged. `new` sets `size = 0`, so the "for every $i$" claim is true with nothing to check.
>
> **Why `push` preserves it:** earlier entries of `A` and `M` are untouched. The new entry is the smaller of $x$ and the previous minimum, which is the minimum of the longer prefix. **Why `pop` preserves it:** it only shrinks the set of positions the claim talks about.

> [!question] 4. Spiral link  
> (a) Give a loop invariant for the shifting loop in Worked Example 2 and use it to show what the loop achieves. (b) Using ch01.it01, say which is the specification: the contract table or the Python class. (c) How does a loop invariant's checkpoint differ from a representation invariant's?

> [!check]- Answer & Why  
> (a) Before the test with index $i$: `A[0..i-2]` holds the original `A[1..i-1]`, and `A[i-1..size-1]` is unchanged.
>
> - **Initialization** ($i=1$): the first range is empty and nothing has changed.
> - **Maintenance:** `A[i]` is still original, so copying it to `A[i-1]` extends the shifted part by one.
> - **Exit** ($i = \text{size}$): `A[0..size-2]` holds the original `A[1..size-1]`. Lowering `size` then gives exactly the old queue without its oldest item.
>
> (b) The contract table is the specification: it says what must happen. The class is a program that satisfies it.
>
> (c) A loop invariant is checked before each iteration test. A representation invariant is checked when `new` and each operation return. Both may be false partway through a step.

### Retention Anchors

**Primitives**

- **Interface:** the operations and their promises. **Implementation:** the fields and code.
- **Stack:** newest out first. **Queue:** oldest out first.
- **Invariant:** which field states are legal. **Reading rule:** which sequence a legal state means.

**Causal edges**

- `new` establishes, and every operation preserves → the invariant holds after any sequence of legal calls (induction).
- Moving `front` instead of moving items → `dequeue` drops from $\Theta(m)$ to $\Theta(1)$.
- One field state with two meanings → no correct implementation of the operations.

**Refuted**

- ✗ "A queue must keep its oldest item at `A[0]`." The interface fixes behaviour, not layout.
- ✗ "Only the final state matters." Every return is a possible starting point for the next call.

**Blank-page drill:** contract → fields → invariant and reading rule → code → one preservation argument per operation.
