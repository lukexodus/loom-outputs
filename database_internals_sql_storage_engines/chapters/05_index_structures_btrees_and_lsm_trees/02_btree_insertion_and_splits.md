## B+Tree Insertion and Splits

### Advance Organizer

**Goal.** By the end, you can insert a list of keys into a small B+tree by hand, draw every split, and count the pages each insert writes.

**Refresher (B+Tree Search and Fan-Out).** A search starts at the root, compares the key with the separator keys to pick a child, and repeats until it reaches a leaf.

**When this procedure applies.** Use it when a new key, with its record id, must be added to a B+tree index.

**Words used here**

| Term | Plain meaning |
| --- | --- |
| **Node** | One box in the tree, stored as one page |
| **Internal node** | A node holding separator keys and pointers to child nodes |
| **Leaf** | A bottom node holding keys and their record ids |
| **Separator** | A signpost key: smaller keys go left, **equal or larger keys go right** |
| **Overflow** | A node has been asked to hold more than it can |
| **Split** | Dividing an overflowing node into two nodes |
| **Height** | The number of levels (a tree that is a single leaf has height 1) |

**Toy capacities** (kept tiny so splits happen quickly):

- A leaf holds at most **3 keys**.
- An internal node holds at most **2 separators**, so at most 3 children.
- All keys are different.
- Each leaf has one "next leaf" link pointing right.

### Entry Prediction

> [!question] Predict before reading on  
> The whole tree is one full leaf: `[10, 20, 30]`. You insert `40`.
>
> One idea is to create a new node *underneath* this leaf and put `40` there.
>
> 1. What would that break?
> 2. What do you think happens instead, and how many pages get written?

> [!check]- Answer & Why
>
> 1. A search stops when it reaches a leaf. A node hung below a leaf would turn that leaf into something that is both a data holder and a signpost. Some keys would also sit deeper than others.
> 2. The leaf divides **sideways** into `[10, 20]` and `[30, 40]`, and a new root *above* them holds `30`. Three pages are written: the old leaf, the new leaf and the new root.

### Conceptual Why + Worked Example

#### The procedure and its reasons

| Step | Action | Why |
| --- | --- | --- |
| 1. Descend | Search for the key until you reach a leaf | The key must be where a later search will look for it |
| 2. Place | Add it to the leaf in sorted position. If the leaf has 3 keys or fewer, **stop** | Nothing else has changed |
| 3. **Leaf split** | With 4 keys, keep 2 on the left and move 2 to a new right leaf. Fix the next-leaf links | Both pages now have free room |
| 4. **Separator promotion** | **Copy** the right leaf's first key into the parent | The parent needs a signpost to the new page, and the key and its record id must stay in a leaf |
| 5. Internal split | If the parent now has 3 separators, **move** the middle one up. The other two go into separate nodes | The middle key now separates those two nodes, one level higher |
| 6. **Root split** | If the node that split was the root, create a new root to receive the middle key | The tree needs a single starting point |

"Promotion" means sending a separator up one level. It is a **copy** from a leaf and a **move** from an internal node.

#### Link to the slotted page

Each node is a slotted page. When you add `15` to a leaf holding `10, 20`, the new entry's bytes go into free space, and the **slot directory** is rearranged so its order reads `10, 15, 20`. The older entry bytes need not move.

A table's heap page cannot freely renumber slots, because record ids point to them. Nothing outside points to an index entry by its slot number, so an index page can keep its slots in key order.

#### Worked trace: insert 10, 20, 30, 40, 50, 60, 15, 25

**Counting rule.** A "page write" here means one tree page that the insert creates or changes. In a real engine the page becomes dirty in a buffer frame and may reach disk later. Table (heap) pages are not counted.

**Inserts 10, 20, 30.** The tree is one leaf, `A`. Each insert fits, so each writes 1 page. `A = [10, 20, 30]`.

**Insert 40: leaf split, which is also the first root split.**

`A` would hold `[10, 20, 30, 40]`. Keep `[10, 20]` in `A`, put `[30, 40]` in new leaf `B`, and **copy** `30` into new root `R`.

```mermaid
flowchart TD
  R["R: 30"]
  R -->|"below 30"| A["A: 10, 20"]
  R -->|"30 and up"| B["B: 30, 40"]
```

Leaf chain: `A → B`. Pages written: `A`, `B`, `R` = **3**. Height goes from 1 to 2.

**Inserts 50 and 60.**

- `50` is at least 30, so it goes to `B`, giving `[30, 40, 50]`. It writes 1 page.
- `60` also goes to `B`, which overflows. Split it into `B = [30, 40]` and `C = [50, 60]`, then copy `50` into `R`.

```mermaid
flowchart TD
  R["R: 30, 50"]
  R --> A["A: 10, 20"]
  R --> B["B: 30, 40"]
  R --> C["C: 50, 60"]
```

Leaf chain: `A → B → C`. Pages written: `B`, `C`, `R` = **3**. Leaf `A` was not touched.

**Insert 15.** It is below 30, so it goes to `A`, giving `[10, 15, 20]`. It writes 1 page.

**Insert 25, part 1: the leaf splits.** `A` would hold `[10, 15, 20, 25]`. Split it into `A = [10, 15]` and new leaf `D = [20, 25]`, then copy `20` into `R`.

```mermaid
flowchart TD
  R["R: 20, 30, 50 (one too many)"]
  R --> A["A: 10, 15"]
  R --> D["D: 20, 25"]
  R --> B["B: 30, 40"]
  R --> C["C: 50, 60"]
```

**Insert 25, part 2: the root splits.** `R` has 3 separators and 4 children. Split the children 2 and 2. Each new internal node needs exactly **1** separator for its 2 children. That uses `20` and `50`, so the middle key `30` **moves** up into new root `N`.

```mermaid
flowchart TD
  N["N: 30"]
  N --> R["R: 20"]
  N --> S["S: 50"]
  R --> A["A: 10, 15"]
  R --> D["D: 20, 25"]
  S --> B["B: 30, 40"]
  S --> C["C: 50, 60"]
```

Leaf chain: `A → D → B → C`. Pages written: `A`, `D`, `R`, `S`, `N` = **5**. Height goes from 2 to 3.

Notice that `30` is **gone from `R` and `S`** but is **still in leaf `B`**.

#### What the writes cost

| Insert | 10 | 20 | 30 | 40 | 50 | 60 | 15 | 25 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Nodes split ($s$) | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 2 |
| Pages written | 1 | 1 | 1 | 3 | 1 | 3 | 1 | 5 |

The total is **16 page writes** for 8 inserts. With no splits it would have been 8.

In this model, one insert writes $2s + 1$ pages. Each split writes two pages (old and new), and one more page receives the key or separator at the top.

#### Two misconceptions, tested against the trace

**"The tree grows by adding a level under the leaves."** It does not. Height changed only at inserts 40 and 25, when the **root** split and a new root appeared above it. At insert 25, leaves `B` and `C` became one step farther from the root without being rewritten. All leaves stay at the same depth.

**"Every insert reorganizes the whole tree."** Most inserts here changed one leaf. Even insert 25 changed only the pages along one path, plus their new neighbors. It never wrote `B` or `C`.

Tiny capacities exaggerate how often splits happen. If a leaf held 300 keys, each half after a split would have room for about 150 more before overflowing again.

### Faded Example

Continue from the final tree above and insert **70, 80, 90, 100**. The first step is done for you.

**Insert 70 (worked).** The path is `N → S → C`. `C` becomes `[50, 60, 70]`. It fits, so 1 page is written.

> [!question] Fill in the blanks  
> **Insert 80.** `C` would hold `[50, 60, 70, 80]`.
>
> - `C` keeps `____`, and new leaf `E` gets `____`.
> - Key `____` is (copied / moved) `____` into `S`, which now holds `____`.
> - Does `S` overflow? `____`. Pages written: `____`.
>
> **Insert 90.** Leaf `____` becomes `____`. Pages written: `____`.
>
> **Insert 100.**
>
> - The leaf splits into `____` and new leaf `F = ____`.
> - `S` would now hold `____`.
> - `S` splits into `S = ____` and new node `T = ____`.
> - Key `____` is (copied / moved) `____` into `N`, which now holds `____`.
> - Pages written: `____`. Height: `____`.

> [!check]- Answer & Why  
> **Insert 80.** `C = [50, 60]` and `E = [70, 80]`. Key `70` is **copied**, because `70` and its record id must remain in leaf `E`. `S = [50, 70]` does not overflow. Pages written: `C`, `E`, `S` = **3**.
>
> **Insert 90.** `E = [70, 80, 90]`. Pages written: **1**.
>
> **Insert 100.** `E = [70, 80]` and `F = [90, 100]`. `S` would hold `[50, 70, 90]`. It splits into `S = [50]` and `T = [90]`. Key `70` is **moved** into `N`, giving `[30, 70]`. Pages written: `E`, `F`, `S`, `T`, `N` = **5**. Height stays **3**.
>
> 
>
```
N [30, 70]
├── R [20]  →  A [10,15]  D [20,25]
├── S [50]  →  B [30,40]  C [50,60]
└── T [90]  →  E [70,80]  F [90,100]
```
>
> **Why the height did not change:** an internal node split, but it was not the root. The root had room for one more separator.

### Boundary Conditions & Failure Modes

The toy model teaches the shape of the algorithm. Real engines differ in these ways.

| Toy assumption | Where it breaks |
| --- | --- |
| Capacity is a key count | A real page fills by **bytes**. Keys can have variable length, and each also needs a slot |
| Splits are half and half | Engines may split unevenly. PostgreSQL does so for the rightmost page when keys keep increasing, leaving the left page mostly full |
| Keys are all different | Equal keys could land on both sides of a separator. PostgreSQL (version 12 and later) uses the record id as a tie-breaker |
| Writes equal $2s + 1$ | Extra bookkeeping adds writes. PostgreSQL also keeps left-sibling links and a page recording where the root is |

Two failure risks need separate protection:

- **A crash in the middle of a split.** The pages may reach disk partially or out of order. The parent could point to a page that was never written, or a new page could be left with no parent pointer. Recovery protection is covered later in the course.
- **Another session reading during a split.** It could follow old directions to keys that have just moved. Engines must coordinate access to pages to prevent this race.

Removing keys has its own rules, covered in the next unit.

### Exit Check (Unassisted Problem & Transfer)

Close the worked trace before you start.

> [!question] Problem 1: build it yourself  
> Start empty, with the same capacities. Insert **50, 20, 80, 10, 90, 60, 70, 30, 40**.
>
> Draw the tree after every split, give the final leaf chain and count the total page writes.

> [!check]- Answer & Why
>
| Insert | What happens | Pages written |
| --- | --- | --- |
| 50, 20, 80 | One leaf `[20,50,80]` | 1 each |
| 10 | Leaf splits into `[10,20]` and `[50,80]`. New root `[50]` | 3 |
| 90 | Right leaf becomes `[50,80,90]` | 1 |
| 60 | Splits into `[50,60]` and `[80,90]`. Root becomes `[50,80]` | 3 |
| 70 | Fits: `[50,60,70]` | 1 |
| 30 | Fits: `[10,20,30]` | 1 |
| 40 | Splits into `[10,20]` and `[30,40]`. Root would be `[30,50,80]`, so it splits and `50` moves up | 5 |
>
> 
>
```
Root [50]
├── [30]  →  [10,20]     [30,40]
└── [80]  →  [50,60,70]  [80,90]
```
>
> Leaf chain: `[10,20] → [30,40] → [50,60,70] → [80,90]`.
>
> Total writes: **17**. There are 9 inserts and 4 node splits, so $9 + 2 \times 4 = 17$.

> [!question] Problem 2: find the bug  
> A classmate's code **moves** the separator up during a *leaf* split, instead of copying it. It splits `[10,20,30,40]` into root `[30]`, left `[10,20]` and right `[40]`.
>
> Which search fails, and why?

> [!check]- Answer & Why  
> A search for `30` fails. It equals the separator, so it goes right, but the right leaf holds only `40`. The entry for `30`, including its record id, is no longer in any leaf. The table row still exists, but this index can no longer lead to it.

> [!question] Problem 3: new situation  
> A tree has height 3. Its nodes are large, and every node on the path for a new key is completely full.
>
> 1. How many pages does this one insert write under the toy model's bookkeeping?
> 2. What is the new height?
> 3. What changes if the leaf's parent had free room instead?

> [!check]- Answer & Why
>
> 1. All three nodes on the path split, so $s = 3$ and the writes are $2 \times 3 + 1 = 7$. These are three old pages, three new pages and one new root.
> 2. The height becomes **4**, because the root split.
> 3. Only the leaf splits. The parent takes the copied separator, so the writes are $2 \times 1 + 1 = 3$ and the height stays 3. The spreading stops at the first ancestor with room.

### Retention Anchors

**Decision triggers**

| You see | You do |
| --- | --- |
| The leaf has room | Insert and stop |
| A leaf overflows | Split it and **copy** the right half's first key up |
| An internal node overflows | Split it and **move** the middle key up |
| The root overflows | Split it and create a new root above |

**Invariants (always true after an insert finishes)**

- All leaves are at the same depth.
- An internal node with $k$ separators has $k + 1$ children.
- Every key and its record id are in a leaf.
- Following the next-leaf links visits the keys in sorted order.

**Error traps**

- Moving a key during a leaf split loses an entry.
- Copying a key during an internal split leaves a separator with no matching child.
- Forgetting the next-leaf link breaks reading keys in order.
- Height increases only when the root splits.

**One line to remember:** *leaves copy, internals move, only a root split adds height.*
