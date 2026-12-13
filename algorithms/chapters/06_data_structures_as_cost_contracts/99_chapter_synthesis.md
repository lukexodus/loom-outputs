## Chapter 6 Synthesis: Data Structures as Cost Contracts

**The one idea behind this chapter:** a data structure is a *contract* with two halves. The first half is a promise about behaviour (the interface). The second half is a promise about cost (how many steps each operation takes). The **invariant** is the rule about legal field states, and it is what lets us keep the cost promise.

**Prerequisite chain** (each step needs the one before it):

1. Interface vs implementation, because you cannot state an invariant without knowing which fields exist.
2. Invariant plus "every operation preserves it", because every cost claim below leans on it.
3. Only then, costs: worst-case per call, amortized over a sequence, or tied to height.

### Cross-Unit Mental Model Map

```mermaid
graph TD
  A["Interface: operations and promises"] --> C["Representation invariant: legal field states plus reading rule"]
  B["Implementation: fields and code"] --> C
  C --> D["new establishes, every operation preserves: induction gives holds after any call sequence"]
  D --> E["Cost contract per operation"]

  B --> Q["Queue: move front instead of moving items"]
  Q --> Q2["dequeue drops from Theta m to Theta 1"]

  E --> DA["Dynamic array: sometimes one append copies n items"]
  DA --> DA2["Multiplicative growth plus bank at least 2 times size minus capacity"]
  DA2 --> DA3["n appends from empty cost less than 3n: amortized O 1"]
  DA --> DA4["Additive growth: quadratic total"]

  C --> H["Heap: shape with no gaps plus heap order"]
  H --> H2["Shape forces height floor of log2 n"]
  H --> H3["Order is parent-child only: repair touches one chain"]
  H2 --> H4["sift up and sift down: at most floor log2 n steps, O log n"]
  H3 --> H4

  C --> T["BST: order invariant over whole subtrees"]
  T --> T2["One comparison discards a subtree: cost is Theta of height"]
  T2 --> T3["Shape is not fixed: insertion order can make a chain, height up to n minus 1"]
  T3 --> T4["Balance at every node: N h equals N h-1 plus N h-2 plus 1"]
  T4 --> T5["Exponential node count: height at most 2 log2 n"]

  DA3 --> X["Heap stored in a growable array: single insert can be Theta n, n inserts are O n log n"]
  H4 --> X
```

**How to read the map:** the top block (interface, implementation, invariant, induction) feeds every other branch. The three cost stories (dynamic array, heap, BST) differ in *where the cost guarantee comes from*:

- **Dynamic array:** the guarantee comes from a growth rule.
- **Heap:** it comes from a fixed shape.
- **BST:** it comes from height, and nothing fixes the height unless you add balance.

### Side-by-Side Discrimination Table

| Confusable pair | Choose / means A | Choose / means B | Failure mode when confused |
| --- | --- | --- | --- |
| **Stack vs queue** | Stack: newest out first | Queue: oldest out first | Wrong order of results; a "queue" built from a stack-like structure returns the wrong item. |
| **Interface vs implementation** | Interface: operations and their promises | Implementation: fields and code | Believing "a queue must keep its oldest item at `A[0]`". The interface fixes behaviour, not layout, and that belief leads to moving $m$ items per `dequeue`. |
| **Invariant vs reading rule** | Invariant: which field states are legal | Reading rule: which sequence a legal state means | Two meanings for one field state, which makes a correct implementation impossible. |
| **Worst-case per call vs amortized** | Worst-case: the most one single call can cost | Amortized: worst case over *sequences* starting from empty, divided by the number of operations | Believing every append is cheap (one can cost $\Theta(n)$), or believing a single expensive call breaks the amortized bound. |
| **Amortized vs average-case** | Amortized: no probability, a guarantee for every sequence | Average-case: needs a probability model of inputs | Using "on average" language and then arguing with probabilities that were never defined. |
| **Aggregate vs accounting method** | Aggregate: the total is a sum with a clear pattern (all operations alike) | Accounting: mixed or messy operations; find an invariant on the bank | Aggregate on a messy pattern gets stuck. In accounting, a charge that is too small fails the invariant at the largest growth step. |
| **Multiplicative vs additive growth** | Multiplicative (doubling): total $< 3n$ | Additive (+ constant): total is quadratic | Picking a "plausible-looking" growth rule that makes $n$ appends cost $\Theta(n^2)$. |
| **Heap order vs BST order** | Heap: $A[\text{parent}(i)] \le A[i]$, parent–child only, and the shape is fixed | BST: left subtree smaller, right subtree larger, for whole subtrees, and the shape is not fixed | Expecting a heap to be sorted or searchable. Expecting a BST to have guaranteed height. |
| **Heap vs BST: when to use** | Heap: you only need the minimum repeatedly. `peek_min` is $O(1)$, `insert` and `extract_min` are $O(\log n)$ worst case | BST: you need to look up by key. Search and insert cost $\Theta(h)$ | Heap used for arbitrary lookup: no fast way to find an arbitrary value. BST used without balance: $h$ can reach $n-1$. |
| **Ordered BST vs balanced BST** | Ordered only: correct search, no speed guarantee | Balanced at *every* node: $h \le 2\log_2 n$ | Checking balance only at the root. The proof needs it at every node. |

### Interleaved Practice Set

*Checkpoint before you start:* can you say, in one sentence each, what an invariant is and what "amortized" means? If not, re-read the table rows for those two terms first, since the problems rely on them.

> [!question]  
> **Problem 1: A queue on a growable array.**  
> A queue is stored in an array `A` with fields `front`, `size`, and `capacity`. `enqueue(x)` writes `A[size]` and increments `size`. If `size == capacity` first, the array is doubled and all `size` items are copied. `dequeue()` returns `A[front]` and increments `front`. Dequeued slots are never reused.  
> (a) State an invariant and a reading rule.  
> (b) What does one `dequeue` cost?  
> (c) Starting from empty, $n$ `enqueue` calls are mixed with some `dequeue` calls. Give a bound on total copy-plus-write work.

> [!check]- Answer & Why  
> **(a)** Invariant: $0 \le \text{front} \le \text{size} \le \text{capacity}$. Reading rule: the queue, oldest to newest, is `A[front], ..., A[size-1]`; it is empty exactly when `front == size`. Without the reading rule, the field values alone would not tell you which sequence the queue means.  
> **(b)** $\Theta(1)$. This is the "move `front`, not the items" idea. Shifting items instead would cost $\Theta(m)$ for $m$ items.  
> **(c)** Total $< 3n$. `size` counts *every* slot written, and `dequeue` never lowers it. A resize therefore happens at exactly the same moments as in a plain dynamic array doing $n$ appends. That is $n$ writes plus fewer than $2n$ copies. The bound holds because the sequence starts from empty and growth is multiplicative.  
> One cost of this design: memory grows with the total number of enqueues, not with the number of items currently waiting.

> [!question]  
> **Problem 2: Same keys, two structures.**  
> Insert the keys 1, 2, 3, 4, 5, 6, 7 in that order into (i) a min-heap stored in a 0-indexed array and (ii) a plain BST with no balancing. Find the height of each. How many existing keys does the insert of 7 compare against in the BST? Then say which idea from the chapter explains the difference. Finally, give an insertion order of the same seven keys that makes the BST height 2.

> [!check]- Answer & Why  
> **Heap:** every new key is at least as large as its parent, so no repairs happen. The array is `[1,2,3,4,5,6,7]`. Check: $A[\text{parent}(i)] \le A[i]$ holds for every $i \ge 1$. Height is $\lfloor \log_2 7 \rfloor = 2$.  
> **BST:** each key is larger than everything before it, so it always goes right. The result is a chain of 7 nodes with height $7 - 1 = 6$. Inserting 7 compares against all 6 existing keys.  
> **Why:** a heap's shape is fixed by its indices, so its height depends only on $n$. A BST's shape depends on insertion order, so order alone gives no speed guarantee.  
> **Height 2:** insert 4, 2, 6, 1, 3, 5, 7. Then 4 is the root, 2 and 6 are its children, and 1, 3, 5, 7 are the leaves.

> [!question]  
> **Problem 3: Spot the errors.**  
> A teammate writes: "Our dynamic array grows by 10 slots whenever it is full, starting at capacity 10. Append is O(1) *on average*, so no single append is ever expensive." Another teammate switches to doubling and says: "Now no single append can be expensive either."  
> (a) Count the copy operations for 1,000 appends under +10 growth and under doubling (both starting at capacity 10 from empty).  
> (b) Identify every wrong claim and fix it.

> [!check]- Answer & Why  
> **(a) +10 growth:** resizes happen before appends 11, 21, ..., 991, copying 10, 20, ..., 990 items. Copies $= 10(1 + 2 + \dots + 99) = 49{,}500$. With 1,000 writes, the total is 50,500, about 50 steps per append.  
> **Doubling:** resizes copy 10, 20, 40, 80, 160, 320, 640 items. Copies $= 1{,}270$, and the total with writes is 2,270, which is $< 3 \times 1000$.  
> **(b)** Errors:
>
> 1. Additive growth is not amortized $O(1)$. The total is quadratic (roughly $n^2/20$ here), so the cost per append keeps growing with $n$.
> 2. "On average" is the wrong frame. Amortized cost is a worst-case guarantee over sequences from empty, with no probability involved.
> 3. Under doubling, a single append *can* be expensive. The 641st append copies 640 items, which is $\Theta(n)$. The guarantee is about the sequence total, not about each call.

> [!question]  
> **Problem 4: A heap inside a growable array.**  
> The contract table says `insert` is $O(\log n)$ worst case. Now the heap lives in a doubling array that starts empty. (a) Does the resize damage the shape or heap-order invariant? (b) What is the worst-case cost of one `insert`? (c) What bound can you give for $n$ inserts from empty?

> [!check]- Answer & Why  
> **(a)** No. Resizing copies each item to the *same index*, so both parent–child relationships and the "no gaps in $0..n-1$" shape are unchanged. This is a preservation argument for the resize step.  
> **(b)** $\Theta(n)$ for the single insert that triggers a resize, because it copies about $n$ items. The $O(\log n)$ worst-case claim assumed there is always room.  
> **(c)** The appends contribute $< 3n$ in total. Each `sift_up` takes at most $\lfloor \log_2 n \rfloor$ one-step moves. The total is therefore at most $3n + n\log_2 n$, which is $O(n \log n)$. That is $O(\log n)$ amortized per insert.

### Novel Transfer Challenge

> [!question]  
> A support team stores tickets so that they can answer two questions: **Q1** "which ticket is due next?" and **Q2** "find the ticket with this exact due date." A teammate proposes a plain BST (no balancing) keyed by due date and says "BST means $O(\log n)$ for both." In this company, due dates are always *strictly later* than every earlier ticket's due date (each ticket is due 30 days after it is created). 100,000 tickets arrive one at a time.  
> (a) What really happens to the BST? Give the total number of key comparisons for the 100,000 inserts.  
> (b) Design a structure for Q1 that is better than the BST, and give its costs.  
> (c) Does your structure for Q1 also answer Q2? What would you need for Q2?

> [!check]- Answer & Why  
> **(a)** Each new key is larger than all previous keys, so it goes right every time. The tree is a chain of height $n - 1$, and `search` and `insert` cost $\Theta(h) = \Theta(n)$. The $k$-th insert compares against $k-1$ keys, so the total is $\frac{n(n-1)}{2} = \frac{100{,}000 \times 99{,}999}{2} = 4{,}999{,}950{,}000$, about $5 \times 10^9$. BST order alone gives correctness, not speed. Only balance at every node forces $h \le 2\log_2 n$, and maintaining balance during insertion is a separate technique.  
> **(b)** Because arrivals come in increasing due-date order, "oldest ticket" is the same as "earliest due." So a **queue** answers Q1: keep `front` and `size` in a growable array, `peek` and `dequeue` cost $\Theta(1)$, and `enqueue` is amortized $O(1)$ (total $< 3n$ for $n$ enqueues from empty). A min-heap would also work at $O(\log n)$ per insert and extract, but it pays for flexibility this situation does not need.  
> **(c)** Neither a queue nor a heap supports fast lookup of an arbitrary key. A heap's order says nothing about nodes that are not on the same parent–child chain, and the queue interface offers no lookup. For Q2 you would need a search structure whose height is guaranteed, such as a balanced tree. Also, deleting a ticket from the *middle* is not a queue operation, so cancellations would force a different design.

*Note on sources:* this sheet uses only the retention anchors you supplied plus direct arithmetic from them. Two anchor passages were cut off (the end of the heap "Boundary conditions" and the BST "Next Steps"), so I did not use or guess at their missing content.
