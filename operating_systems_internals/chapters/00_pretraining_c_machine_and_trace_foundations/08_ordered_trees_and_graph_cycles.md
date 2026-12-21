## Ordered Trees and Graph Cycles

### Advance Organizer

**Where this sits.** An operating system (the program that manages the machine for all other programs) keeps records about work to be done. Two questions come up often:

1. Of all these items, **which has the smallest number?**
2. Of all these parties waiting on each other, **is there a loop that can never finish?**

**What you already have.** From ch00.it06, a `struct` groups named fields, `malloc` obtains memory for one from the heap, and a FIFO queue links structs with pointers so that the oldest arrival leaves first.

**What is new.** A FIFO queue answers "who came first?" An **ordered tree** answers "who has the smallest number?" A **directed graph** records "who points to whom," so you can check it for loops.

**Why it matters later.** The *scheduler* (the part of the operating system that decides which work gets a core next) can use an ordered tree. Linux's long-used "Completely Fair Scheduler" kept work in one and picked the leftmost item. Newer Linux versions keep a tree but use a more involved picking rule. Cycle finding is how you will later diagnose standstills where each party waits for the next.

> [!question] Entry Prediction  
> Commit to both answers before opening the key.
>
> **(a)** The numbers 8, 3, 10, 1 arrive in that order and are placed in a branching structure. The first sits at the top. Each later number starts at the top and moves left if it is smaller than the number it meets, or right if larger, until it finds an empty spot. Where does the smallest number end up?
>
> **(b)** Which group can never finish? (i) Six workers in a line, each waiting for the next, and the sixth waiting for nobody. (ii) Three workers, where the first waits for the second, the second for the third, and the third for the first.

> [!check]- Answer & Why  
> **(a)** The smallest, 1, ends up at the bottom left, not at the top. The top holds 8 because 8 arrived first. 3 goes left of 8, and 1 goes left of 3.
>
> **(b)** Only (ii). In (i), the sixth worker can finish, which frees the fifth, then the fourth, and so on. In (ii), nobody can be first to finish. Length does not decide this; returning to the start does.

---

### Concrete-to-Abstract Model

#### Part A: The ordered tree

**Concrete case.** A repair counter gives each job an urgency number, where **smaller means more urgent**. Three jobs arrive: 50, then 30, then 70.

```mermaid
graph TD
    a((50)) -->|left| b((30))
    a -->|right| c((70))
```

Vocabulary for this picture:

| Term | Meaning | In the picture |
| --- | --- | --- |
| **node** | one record (a `struct`) | each circle |
| **key** | the number used for ordering | 50, 30, 70 |
| **root** | the top node, where every search starts | 50 |
| **parent / child** | a node / a node directly below it | 50 is parent of 30 |
| **leaf** | a node with no children | 30 and 70 |
| **subtree** | a child together with everything below it | 50's left subtree holds 30 |

In a **binary** tree, each node has at most two children: one left, one right. In C:

```c
struct node {
    int key;
    struct node *left;   /* NULL means "nothing here" */
    struct node *right;
};
```

A queue node had one `next` pointer. A tree node has two, so each step can branch.

**The invariant** (a rule that must stay true after every change). For **every** node with key $k$:

$$
\text{all keys in its left subtree} < k < \text{all keys in its right subtree}
$$

The rule covers whole subtrees, not only the two children. This unit assumes keys are distinct.

#### Part B: The directed graph

**Concrete case.** Ana cannot continue until Ben hands her a tool. Ben cannot continue until Cai does. Draw an arrow from the **waiter** to the one **waited for**.

```mermaid
graph LR
    Ana --> Ben
    Ben --> Cai
```

- A **directed graph** is a set of **nodes** joined by **edges** that each have a direction (arrows).
- A **path** is a trip that follows arrows forward, tail to head.
- A **cycle** is a path of one or more arrows that **ends at the node where it started**.

Above there is no cycle. If Cai now waits for Ana (add `Cai → Ana`), there is one: Ana → Ben → Cai → Ana. A node with an arrow to itself is also a cycle.

A tree, with arrows drawn from parent to child, is a special directed graph with no cycles. A general graph is freer: a node may have any number of arrows in or out.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: Insert, then find the minimum

Four more jobs arrive after 50, 30, 70: the keys **20, 80, 25, 60**.

**Insert rule:** start at the root. If the new key is smaller, go left; otherwise go right. Attach the new node at the first empty (`NULL`) spot.

| Arrives | Comparisons | Attached as | Why |
| --- | --- | --- | --- |
| 20 | 20 < 50, go left; 20 < 30, go left | left child of 30 | 30's left spot was empty |
| 80 | 80 > 50, go right; 80 > 70, go right | right child of 70 | larger than both |
| 25 | 25 < 50; 25 < 30; 25 > 20 | right child of 20 | below 30, but above 20 |
| 60 | 60 > 50; 60 < 70 | left child of 70 | between 50 and 70 |

```mermaid
graph TD
    n50((50)) -->|left| n30((30))
    n50 -->|right| n70((70))
    n30 -->|left| n20((20))
    n20 -->|right| n25((25))
    n70 -->|left| n60((60))
    n70 -->|right| n80((80))
```

**Find the minimum:** start at the root and keep going left until there is no left child.

1. At 50, a left child exists. Every key smaller than 50 is on that side, so move to 30.
2. At 30, a left child exists. Move to 20.
3. At 20, there is no left child. **The minimum is 20.**

Notice that 20 is not a leaf: it has a right child, 25. "Leftmost" means "no further left step is possible," not "nothing below."

**Run it yourself.** Save as `tree.c`, then compile and run with `gcc -Wall -Wextra tree.c -o tree && ./tree`.

```c
#include <stdio.h>

struct node { int key; struct node *left; struct node *right; };

/* fresh must have NULL children. Returns the root. Equal keys go right. */
struct node *insert(struct node *root, struct node *fresh) {
    if (root == NULL)
        return fresh;                 /* first node becomes root */
    struct node *cur = root;
    while (1) {
        if (fresh->key < cur->key) {
            if (cur->left == NULL) { cur->left = fresh; return root; }
            cur = cur->left;
        } else {
            if (cur->right == NULL) { cur->right = fresh; return root; }
            cur = cur->right;
        }
    }
}

struct node *find_min(struct node *root) {
    if (root == NULL)
        return NULL;                  /* empty tree: no minimum */
    while (root->left != NULL)
        root = root->left;            /* changes only this local copy */
    return root;
}

int main(void) {
    int keys[7] = {50, 30, 70, 20, 80, 25, 60};
    struct node nodes[7];             /* an array keeps the demo short */
    struct node *root = NULL;
    for (int i = 0; i < 7; i++) {
        nodes[i].key = keys[i];
        nodes[i].left = NULL;
        nodes[i].right = NULL;
        root = insert(root, &nodes[i]);
    }
    printf("root=%d min=%d\n", root->key, find_min(root)->key);
    return 0;
}
```

Expected output: `root=50 min=20`.

#### Faded Example 1

> [!question] Complete the trace  
> Keys arrive as **40, 60, 20**, then **30, 10, 50**. The first three are done for you: 40 is the root, 60 is its right child, 20 is its left child.
>
> 1. Place 30, 10 and 50, writing each comparison.
> 2. List the nodes visited to find the minimum.
> 3. If 35 arrives next, where does it go, and does the minimum change?

> [!check]- Answer & Why
>
> 1. **30:** 30 < 40, left; 30 > 20, so it is 20's right child. **10:** 10 < 40; 10 < 20, so it is 20's left child. **50:** 50 > 40, right; 50 < 60, so it is 60's left child.
> 2. 40 → 20 → 10. Node 10 has no left child, so the walk stops.
> 3. 35 < 40, left; 35 > 20, right; 35 > 30, so it is 30's right child. The minimum stays 10, because 35 turned right at 20 and so never entered the path toward smaller keys.

#### Worked Example 2: Find a cycle by hand

Five workers, with these arrows: A→B, A→E, B→C, C→D, D→B.

```mermaid
graph LR
    A --> B
    A --> E
    B --> C
    C --> D
    D --> B
```

**Step 1: Peel.** Repeatedly erase any node with **no outgoing arrow**, along with the arrows pointing into it.

*Why this is safe:* every node on a cycle has an arrow to the next node on that cycle. The first of them to be erased would need to have lost that arrow, which requires the next one to be erased even earlier. So none of them is ever erased.

- E has no outgoing arrow. Erase E and A→E.
- A still points to B, B to C, C to D, and D to B. Nothing else can be erased.

**Step 2: Read the result.** If nothing remains, there is no cycle. Here A, B, C, D remain, so there is at least one.

**Step 3: Walk.** Start at any remaining node, follow arrows among remaining nodes, and write the trail until a name repeats.

$$
A \to B \to C \to D \to B
$$

B repeats. The cycle runs from the first B to the second: **B → C → D → B**.

A is **not** on the cycle. It waits on the cycle, so it survives peeling, but no path leads from the cycle back to A.

#### Faded Example 2

> [!question] Finish the diagnosis  
> Arrows: P→Q, Q→S, R→Q, S→T, T→R, T→U.
>
> First peel, done for you: U has no outgoing arrow, so erase U and T→U.
>
> Finish the peeling, walk from P, and name exactly which nodes are on the cycle.

> [!check]- Answer & Why  
> Nothing else can be erased: P, Q, R, S and T each still have an outgoing arrow. The walk is P → Q → S → T → R → Q. Q repeats, so the cycle is **Q → S → T → R → Q**.
>
> P is excluded because it comes before the first visit to Q and nothing points back to it. T had two arrows, but losing T→U did not free it, since T→R remained.

#### Misconception Repair

**Misconception 1: "The smallest key sits at the root."**

In Worked Example 1, the root is 50 and the minimum is 20. In this simple tree, the root is just the first arrival. The root is the smallest **only when it has no left child**. For example, if 10, 20, 30 arrive in that order, each goes right, and the root 10 happens to be the minimum.

The reliable rule is **walk left until you cannot**.

**Misconception 2: "A long chain of arrows is a cycle."**

Take A→B→C→D→E→F. Peel F, then E, D, C, B, A. Nothing remains, so there is **no cycle**, however long the chain is. Now add one arrow, F→C:

```mermaid
graph LR
    A --> B --> C --> D --> E --> F
    F -->|added| C
```

Now C → D → E → F → C is a cycle. A and B lead into it but are not part of it.

A related trap: the arrows A→B, A→C, B→D, C→D *look* like a closed ring on paper. But no path follows the arrows back to its start. Peeling erases D, then B and C, then A. **Direction counts.**

#### Boundary conditions

| Model | Holds when | Breaks or changes when |
| --- | --- | --- |
| Walk left for the minimum | the invariant holds everywhere | a key is edited in place, which can leave a node in the wrong position |
| Tree is **shallow** (few levels, so short walks) | something keeps it balanced | keys arrive in sorted order in the simple tree, forming one long chain |
| Cycle means "stuck forever" | each waiter needs **all** of its arrows satisfied, and nobody gives up or hands things over early | any one of several arrows would be enough, or a waiter can give up |

A **self-balancing tree** rearranges its nodes to stay shallow while preserving the order invariant. Treat *how* it does this as a black box. The root may change during rearranging, but walking left still finds the minimum. For scale, a completely filled binary tree with 10 levels holds $2^{10} - 1 = 1023$ keys, while a chain of 1023 keys has 1023 levels.

---

### Exit Check (Production & Transfer)

Answer on paper, without looking back.

> [!question] 1. Produce a tree  
> (a) Insert **15, 9, 23, 4, 12, 11** into an empty simple tree. Draw it and find the minimum, counting the left steps.
>
> (b) Insert the same keys in increasing order. Where is the minimum now, and what has become worse?

> [!check]- Answer & Why  
> **(a)** 15 is the root. 9 is left of 15 and 23 is right of 15. 4 is left of 9 and 12 is right of 9. 11 is left of 12. The walk 15 → 9 → 4 takes **2 left steps**, and the minimum is 4.
>
> **(b)** The order 4, 9, 11, 12, 15, 23 forms a chain to the right. The minimum 4 is at the root (0 steps) because it has no left child. But the tree is now as deep as the number of keys, so inserting a large key means passing every node. Arrival order changes the shape, though not which key is smallest.

> [!question] 2. Explain the cause  
> (a) A tree has root 50, with left child 30 and right child 70. Node 70 has a left child, 20. Every child is on the correct side of its own parent. What does walking left return, and what went wrong?
>
> (b) After peeling, some nodes remain. Why **must** there be a cycle among them?

> [!check]- Answer & Why  
> **(a)** It returns **30**, but the smallest key is 20. The key 20 sits in 50's *right* subtree, where every key must exceed 50. Checking only parent against child is not enough. Walking left is trustworthy because the invariant covers whole subtrees, so each left step discards only larger keys. Correct insertion would have sent 20 left at 50.
>
> **(b)** Every remaining node has an arrow to another remaining node, or possibly to itself; otherwise it would have been erased. So a walk can always take another step. There are only finitely many nodes, so the walk must eventually revisit one, and the trail between the two visits is a cycle.

> [!question] 3. Transfer: spreadsheet formulas  
> A spreadsheet cell can hold a formula that needs other cells' values first:
>
> - B1 = C1 + D1
> - C1 = D1 × 2
> - D1 = 5
> - E1 = F1 + B1
> - F1 = E1 − 1
>
> Draw an arrow from each cell to every cell it needs. Which cells can be calculated? Where is the cycle? Propose one formula change that removes it, then compute all the values.

> [!check]- Answer & Why  
> Arrows: B1→C1, B1→D1, C1→D1, E1→F1, E1→B1, F1→E1.
>
> Peel D1, then C1, then B1. This gives D1 = 5, C1 = 10, B1 = 15. Although B1, C1 and D1 look like a closed triangle, the arrows never lead back to the start.
>
> E1 and F1 remain: **E1 → F1 → E1**. Each needs the other's value first.
>
> One valid fix is F1 = B1 − 1. This replaces F1→E1 with F1→B1, giving F1 = 14 and E1 = 14 + 15 = 29. Other fixes work if they remove either E1→F1 or F1→E1 without creating a new cycle.

---

### Retention Anchors

**Core primitives**

- **Ordered binary tree:** smaller keys in the whole left subtree, larger keys in the whole right subtree.
- **Insert:** compare and descend until an empty spot.
- **Minimum:** walk left from the root until there is no left child.
- **Directed graph:** nodes joined by one-way arrows.
- **Cycle:** follow arrows forward and return to the start.

**Causal edges**

- The order invariant → each comparison chooses one side → the leftmost node is the minimum.
- Arrival order → shape of the simple tree → length of the walks.
- A node with no outgoing arrow → it cannot be on a cycle → safe to erase.
- Nodes left after peeling → every one can step onward → a cycle exists.

**Boundaries**

- The root is the minimum only if its left side is empty.
- The minimum may have a right child.
- Surviving the peel does not prove that a node is on a cycle; walk to find out.
- A cycle means permanent waiting only under the waiting rules in the table above.
- Self-balancing keeps the tree shallow; its mechanism is a black box here.
