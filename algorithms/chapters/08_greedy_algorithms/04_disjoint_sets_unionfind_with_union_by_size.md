## Disjoint sets: union-find with union by size

### Advance Organizer

**Where you are.** In this chapter, greedy algorithms commit to one choice at a time. Often the next choice depends on a question like "are these two items already connected?" That question gets asked again and again while the groups keep merging. A coming unit in this chapter will rely on a structure that answers it quickly. This unit builds that structure.

**The problem.** We keep a collection of items split into groups. Two operations arrive in any order: *merge two groups*, and *ask whether two items are in the same group*. A mathematician calls such a split a **partition**: every item belongs to exactly one group, and no group overlaps another. We want both operations to cost far less than "touch every item."

**Prerequisites in one line each.**

- *Abstract data types and representation invariants (ch06.it01):* an interface is a contract of operations. The hidden data layout (the representation) must satisfy an invariant that every operation preserves.
- *Amortized analysis (ch06.it02):* a dynamic array doubles its capacity so that expensive resizes are rare. Doubling will return here, but as a worst-case argument rather than an averaging one.
- *Logarithms (ch00.it09):* $\log_2 n$ is how many times $n$ can be halved down to 1, or equivalently how many times 1 can be doubled before exceeding $n$.

> [!question] Entry Prediction  
> Take 8 items numbered 0 to 7, each alone in its own group. Run the seven merges `union(0,1)`, `union(1,2)`, `union(2,3)`, …, `union(6,7)`. Each merge links the *root* (the single item that stands at the top of a group's tree) of one group beneath the root of another. Compare two linking rules:
>
> - **Rule A (arbitrary):** the root of the first argument's group goes under the root of the second's.
> - **Rule B (by size):** the root of the *smaller* group goes under the root of the larger. On a tie, the second argument's root goes under the first's.
>
> Under each rule, how many parent links must you follow to get from item 0 up to its root? Then guess the deepest any item could *ever* get under Rule B with 8 items, over all possible merge sequences.

> [!check]- Answer & Why  
> Under Rule A you get a chain $0 \to 1 \to 2 \to \dots \to 7$, so item 0 is 7 links from its root. Every merge hangs the whole old group beneath one new item, and nothing stops that from repeating. Under Rule B every merge attaches the single-item group (the smaller one) to the growing group's root, so item 0 *is* the root and every other item is 1 link away. Over all sequences, Rule B can never exceed 3 links with 8 items, because $\log_2 8 = 3$. The rest of this unit shows why.

### Concrete-to-Abstract Model

#### Concrete: the contract

Picture 6 towns with no roads. A **group** is a set of towns you can drive between. Whenever a road opens, two groups merge. Between openings, someone asks "can I drive from town 2 to town 5?"

We hide the data layout behind a two-operation interface, an **interface on a partition**:

- `find(x)` returns the group's **representative**, one item chosen to stand for the whole group.
- `union(x, y)` merges the groups containing $x$ and $y$. If they are already the same group, it does nothing.

The contract is that `find(x) == find(y)` exactly when $x$ and $y$ are in the same group. Representatives may change after a merge. They are only guaranteed stable *between* merges. The data layout is invisible to callers, so we are free to choose it for speed.

**First attempt, a label array.** Store `label[x]` for every item. Then `find` is one array read. But `union` must overwrite the labels of an entire group, which can be about $n/2$ writes. A million merges on a million items is far too slow.

#### Representational: the forest

Instead of labels, each item stores one pointer to a **parent**, an item nearer the top of its group. A group becomes a **tree**, and the whole structure is a **forest** (a collection of trees). The **root** points to itself. The **depth** of an item is the number of parent links from it up to its root. In this example, parent = `[0, 0, 0, 3, 3, 5]` means:

| Item | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| parent | 0 | 0 | 0 | 3 | 3 | 5 |

The groups are $\{0,1,2\}$ with root 0, $\{3,4\}$ with root 3, and $\{5\}$ with root 5. We also keep `size[r]` for each root $r$, the number of items in its tree.

```python
class DisjointSets:
    def __init__(self, n):
        self.parent = list(range(n))  # every item starts as its own root
        self.size = [1] * n           # trusted only at roots

    def find(self, x):
        while self.parent[x] != x:    # climb until we reach a root
            x = self.parent[x]
        return x

    def union(self, x, y):
        rx, ry = self.find(x), self.find(y)
        if rx == ry:                  # already one group: do nothing
            return False
        if self.size[rx] < self.size[ry]:
            rx, ry = ry, rx           # make rx the root of the larger tree
        self.parent[ry] = rx          # smaller tree hangs under larger
        self.size[rx] += self.size[ry]
        return True
```

`find(x)` runs its loop exactly `depth(x)` times. The loop terminates because the depth is a nonnegative integer that drops by 1 each pass, which is a variant in the sense of the correctness unit. So everything hinges on keeping depth small.

#### Abstract: the invariant and the doubling lemma

**Representation invariant** (true before and after every operation):

1. Following parent links from any item always reaches a root. There are no cycles.
2. For every root $r$, `size[r]` equals the number of items in $r$'s tree.
3. The groups of the partition are exactly the trees.

Rule 1 is why `rx == ry` must be checked first. Attaching a root beneath itself would create a cycle, and `find` would loop forever.

**Doubling Lemma.** At all times, every item $x$ satisfies

$$
2^{\operatorname{depth}(x)} \le |\text{group of } x|.
$$

*Proof by induction on the number of merges that actually combine two groups.*

*Base.* Everything is a singleton: $2^0 = 1 \le 1$.

*Step.* Suppose the lemma holds before a merge of group $A$ (root goes under) and group $B$ (root stays on top), with $|A| \le |B|$ because the rule chose the smaller side to move. The new group has size $|A| + |B|$.

- Items outside $A \cup B$ are unaffected.
- Items in $B$ keep their depth, and their group only grew, so the inequality still holds.
- Items in $A$ get depth $d+1$, because their whole tree moves one level down. By the hypothesis, $2^d \le |A|$, so

  $$
  2^{d+1} = 2\cdot 2^d \le 2|A| \le |A| + |B|.
  $$

  The step $2|A| \le |A| + |B|$ is exactly where "smaller goes under larger" is used. $\blacksquare$

**Consequence.** A group has at most $n$ items, so $2^{\operatorname{depth}(x)} \le n$. Taking $\log_2$ gives $\operatorname{depth}(x) \le \log_2 n$. So `find` costs $O(\log n)$, and `union`, which is two finds plus constant work, does too. Intuitively, an item's depth rises by 1 only when its group is the smaller side, and then its group at least doubles. Starting from size 1, a group can double at most $\log_2 n$ times before it has more than $n$ items.

### Worked → Faded Practice + Misconception Repair

#### Worked example: 8 items, union by size

Same rule as the code: on a tie, the second argument's root goes under the first's.

| # | Call | Roots found (sizes) | Action | New size |
| --- | --- | --- | --- | --- |
| 1 | `union(0,1)` | 0 (1), 1 (1) | tie → parent[1] = 0 | size[0] = 2 |
| 2 | `union(2,3)` | 2 (1), 3 (1) | tie → parent[3] = 2 | size[2] = 2 |
| 3 | `union(0,2)` | 0 (2), 2 (2) | tie → parent[2] = 0 | size[0] = 4 |
| 4 | `union(4,5)` | 4 (1), 5 (1) | tie → parent[5] = 4 | size[4] = 2 |
| 5 | `union(6,7)` | 6 (1), 7 (1) | tie → parent[7] = 6 | size[6] = 2 |
| 6 | `union(4,6)` | 4 (2), 6 (2) | tie → parent[6] = 4 | size[4] = 4 |
| 7 | `union(0,4)` | 0 (4), 4 (4) | tie → parent[4] = 0 | size[0] = 8 |

Each tie-break is arbitrary but fixed. The result is a tree in which item 7 sits three links below the root:

```mermaid
graph BT
  1 --> 0
  2 --> 0
  4 --> 0
  3 --> 2
  5 --> 4
  6 --> 4
  7 --> 6
```

*Why does item 7 end up so deep?* Follow its group. Item 7's group had size 1 and depth 0, then got merged and grew:

| Event | Item 7's group size | Item 7's depth |
| --- | --- | --- |
| start | 1 | 0 |
| step 5 | 2 | 1 |
| step 6 | 4 | 2 |
| step 7 | 8 | 3 |

Each time the depth rose, the group size doubled. That is the lemma in action. Depth 3 equals $\log_2 8$, so the bound is tight here. Item 3, by contrast, stayed at depth 2 during step 7 because its group was on the winning side.

#### Faded example

Start from 6 items, with these three merges already done:

| Call | Action | Result |
| --- | --- | --- |
| `union(0,1)` | tie → parent[1] = 0 | size[0] = 2 |
| `union(1,2)` | find(1) = 0 (2), find(2) = 2 (1) → parent[2] = 0 | size[0] = 3 |
| `union(3,4)` | tie → parent[4] = 3 | size[3] = 2 |

Now run `union(4,2)` and then `union(5,4)`. For each, fill in: the two roots and their sizes, which root goes under which, and the new size. Then give the final parent array, `depth(4)`, and check that $2^{\operatorname{depth}(4)} \le$ its group's size.

> [!question] Faded Step  
> Complete the two merges and the final checks described above.

> [!check]- Answer & Why  
> **`union(4,2)`:** `find(4)` = 3 with size 2, and `find(2)` = 0 with size 3. The smaller tree is the one rooted at 3, so parent[3] = 0 and size[0] = 5. This is where depth grows: item 4 goes from depth 1 to depth 2, and its group grows from 2 to 5, which is at least double.
>
> **`union(5,4)`:** `find(5)` = 5 with size 1, and `find(4)` = 0 with size 5. The singleton is smaller, so parent[5] = 0 and size[0] = 6. Item 5 is at depth 1, and its group grew from 1 to 6.
>
> **Final parent array:** `[0, 0, 0, 0, 3, 0]`. The path from item 4 is $4 \to 3 \to 0$, so `depth(4)` = 2. The check $2^2 = 4 \le 6$ holds. The maximum depth over all items is 2, which equals $\lfloor \log_2 6 \rfloor = 2$.

#### Misconception repair

**"Union by size and arbitrary union have the same worst-case depth."** They do not. With 4 items under Rule A, `union(0,1)`, `union(1,2)`, `union(2,3)` produce the chain $0 \to 1 \to 2 \to 3$, where depth is $n - 1$. Each `find(0)` then walks $n - 1$ links. Under union by size, the same calls give a star with depth 1, and no sequence at all can beat the bound $\lfloor \log_2 n \rfloor$. The difference comes entirely from the one comparison `size[rx] < size[ry]`.

**"Find must scan the whole set."** `find` follows one chain of parent links, not every member of the group. Its cost is that item's depth, not the group's size. With $10^6$ items in one group, depth is at most $\lfloor \log_2 10^6 \rfloor = 19$, so `find` makes at most 19 pointer-follows. That is the entire reason to use a forest instead of a list of members.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> In your own words, explain why an item's depth can increase only a logarithmic number of times under union by size. Name exactly which fact about the merge rule your argument relies on.

> [!check]- Answer & Why  
> An item's depth increases only when its group's root is attached under another root, meaning its group was the smaller (or tied) side. Then the merged group has size $|A| + |B| \ge 2|A|$, so the item's group at least doubles. Groups start at size 1 and can never exceed $n$, so at most $\log_2 n$ doublings are possible. Therefore depth is at most $\log_2 n$. The fact used is that the moving side is never larger than the receiving side ($|A| \le |B|$). Without it, you cannot conclude $2|A| \le |A| + |B|$.

> [!question] Exit Check 2: Novel application  
> A teammate "fixes" the code by flipping the comparison to `if self.size[rx] > self.size[ry]: rx, ry = ry, rx`, so the *larger* tree now goes under the smaller. (a) Give a sequence of merges on $n$ items that makes depth reach $n - 1$. (b) Which line of the proof breaks? (c) Give the maximum number of parent links `find` follows for $n = 2^{20}$ under the *correct* rule.

> [!check]- Answer & Why  
> **(a)** Call `union(0,1)`, `union(0,2)`, `union(2,3)`, … in an alternating pattern that makes the growing group always the first argument against a new singleton. Concretely: `union(0,1)` makes a group of size 2 with root 0. In `union(0,2)`, the group at root 0 is larger than the singleton 2, so the flipped rule puts root 0 under 2. The group now has size 3 with root 2. In `union(2,3)`, root 2 goes under 3, and so on. Each call hangs the entire existing tree one level lower, giving a chain of depth $n - 1$.
>
> **(b)** The step $2|A| \le |A| + |B|$ fails, because the moving group $A$ is now the larger one. Depth can then rise without the group doubling, so the doubling argument no longer limits how often depth rises.
>
> **(c)** $\log_2 2^{20} = 20$, so the deepest item is 20 links from its root and `find` follows at most 20 links. This is a worst-case guarantee per call, not an averaged one.

### Retention Anchors

**Core primitives**

- A partition is accessed through `find` (representative) and `union` (merge). The contract: same representative if and only if same group.
- Representation: a parent array (a forest), roots point to themselves, and `size` is valid at roots.
- Union by size: compare the *roots'* sizes and hang the smaller tree under the larger.
- Cost of `find(x)` equals `depth(x)`. `union` is two finds plus $O(1)$.

**Causal edges**

- Smaller-under-larger means depth grows only when an item's group at least doubles.
- Doubling can happen at most $\log_2 n$ times from size 1 up to at most $n$, so depth is at most $\log_2 n$ and `find` and `union` are $O(\log n)$.
- The doubling lemma $2^{\operatorname{depth}(x)} \le |\text{group}|$ is proved by induction over merges, and the decisive step is $|A| \le |B|$.
- Link back: amortized dynamic arrays used doubling to *average out* rare expensive resizes. Here doubling *caps how many times* something can happen, which gives a worst-case bound per operation.

**Boundary conditions**

- Always compare roots, not the items you were given, and always check `rx == ry` first. Skipping that check can create a cycle and double-count `size`.
- `size[x]` for a non-root item is stale, so never read it.
- Ties may be broken either way. The $\log_2 n$ bound is tight (our 8-item example reached depth 3).
- This unit analyzes the structure *without* extra tricks that flatten trees during `find`. The $O(\log n)$ bound holds on its own.
