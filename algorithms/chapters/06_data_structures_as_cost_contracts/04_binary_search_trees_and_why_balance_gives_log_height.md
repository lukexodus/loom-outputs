## Binary search trees and why balance gives log height

### Advance Organizer

**Where this sits.** In this chapter, every data structure is a *cost contract*: a promise about how many steps each operation takes. Binary heaps (ch06.it03) promised $O(\log n)$ because their shape is forced: a heap is packed level by level, so its height is $\lfloor \log_2 n \rfloor$. Here we meet a structure whose shape is *not* forced, and we learn what that costs.

**Refreshers.**

- *Induction* (ch00.it13): to prove a claim for every size, prove the smallest sizes, then show that if the claim holds for all smaller sizes it holds for the next.
- *Recurrences beyond the template* (ch04.it07): a recurrence that mixes two earlier terms, like $T(n) = T(n-1) + T(n-2) + 1$, does not fit $aT(n/b) + f(n)$, but it can be bounded by unrolling and induction.
- *Binary heaps* (ch06.it03): a heap keeps an order rule between a parent and its children, and its fixed shape keeps its height small.

**New terms, pre-trained.**

- A **binary search tree (BST)** stores **keys** (the values we look up, such as numbers) in nodes. Each node has a key, a *left subtree*, and a *right subtree*. A subtree is the node's child plus everything below that child. Either subtree may be empty.
- The **height** of a tree is the number of downward steps from the root to its deepest node. An empty tree has height $-1$ and a single node has height $0$, so a node's height is $1 + \max(\text{left height}, \text{right height})$.

**Problem solved.** Searching a sorted array by halving costs $O(\log n)$, but inserting into an array is slow. Can a linked structure support search and insert both? The answer depends entirely on one number, the height. This unit proves why.

**Defaults used.** Keys are distinct. Insertion rule: start at the root, go left if the new key is smaller and right if larger, and attach the new node at the first empty spot.

> [!question] Entry Prediction  
> Insert the keys 1, 2, 3, 4, 5, 6, 7 into an empty BST in two different orders: **(A)** 1, 2, 3, 4, 5, 6, 7 and **(B)** 4, 2, 6, 1, 3, 5, 7. Predict the height of each tree, and the largest number of nodes a search must look at in each. Commit to numbers before opening the answer.

> [!check]- Answer & Why  
> **(A)** has height 6 and a search may look at 7 nodes. **(B)** has height 2 and a search looks at no more than 3 nodes. Each new key in (A) is larger than everything already stored, so it goes right at every step and the tree becomes one long chain. In (B) the first key is the median, so keys split evenly left and right. Same keys and same rules give very different shapes, and only the insertion order differed.

### Concrete-to-Abstract Model

**Concrete: two trees, same keys.**

```mermaid
flowchart TD
  a1["1"] -->|right| a2["2"]
  a2 -->|right| a3["3"]
  a3 -->|right| a4["4"]
  a4 -->|right| a5["5"]
  a5 -->|right| a6["6"]
  a6 -->|right| a7["7"]
  b4["4"] -->|left| b2["2"]
  b4 -->|right| b6["6"]
  b2 -->|left| b1["1"]
  b2 -->|right| b3["3"]
  b6 -->|left| b5["5"]
  b6 -->|right| b7["7"]
```

Searching for 7 in the first tree compares against 1, 2, 3, 4, 5, 6, 7. In the second it compares against 4, 6, 7. Each comparison moves one step down, so **cost equals the number of nodes visited, at most height + 1**.

**Representational: the search rule.** `Search(t, k)`:

1. If `t` is empty, return false.
2. If `k` equals the key at the root of `t`, return true.
3. If `k` is smaller, return `Search(left subtree of t, k)`. Otherwise return `Search(right subtree of t, k)`.

This rule is only sensible if "smaller means the key can only be on the left" is *true*. That promise is the invariant.

**Abstract: the BST order invariant.** A tree is a BST if, for **every** node $x$:

$$
\text{every key in } x\text{'s left subtree} \;<\; x.\text{key} \;<\; \text{every key in } x\text{'s right subtree.}
$$

The word "every" covers the *whole subtree*, not just the two children. Subtrees of a BST are themselves BSTs, because each of their nodes satisfies the same condition with an even smaller set of descendants.

### Cost Equals Height: The Two Bounds

Let a BST have $n$ nodes and height $h$. Search, insert, and the other operations that descend from the root cost $\Theta(h)$ in the worst case. How big can $h$ be?

| Bound | Reasoning | Result |
| --- | --- | --- |
| Upper | A chain of $h+1$ nodes lies on the longest descent, so $n \ge h+1$. | $h \le n-1$ |
| Lower | Depth $d$ holds at most $2^d$ nodes. Summing the geometric series, $n \le 2^{h+1}-1$. | $h \ge \log_2(n+1) - 1$ |

So $h$ lies between about $\log_2 n$ and $n$. Tree A hits the upper end and tree B the lower. A BST *by itself* does not choose where in this range it lands. The goal of the rest of this unit is to show that a *balance rule* forces it near the bottom.

### Worked -> Faded Practice + Misconception Repair

**Worked Example 1: search is correct, by structural induction.**

*Structural induction* means inducting on the tree's own structure: a claim about a tree follows if it is true for the empty tree and for each tree whose subtrees already satisfy it. Concretely this is strong induction on the number of nodes, since each subtree has fewer nodes than the whole tree.

**Claim.** For every BST $t$ and key $k$, `Search(t, k)` returns true exactly when $k$ is stored in $t$.

**Proof, with the reason for each step.**

1. *Base case, empty tree.* Rule 1 returns false and an empty tree stores nothing, so the claim holds.
2. *Inductive step.* Let $t$ have root key $r$, left subtree $L$, and right subtree $R$. Both are smaller than $t$ and both are BSTs. So the **induction hypothesis** says `Search` is correct on each.
3. *Case $k = r$.* Rule 2 returns true and $k$ is stored. ✓
4. *Case $k < r$.* The invariant says every key in $R$ is greater than $r$, so greater than $k$. Therefore $k$ is **not in $R$**, and $k \ne r$. So $k$ is stored in $t$ exactly when it is stored in $L$. Rule 3 returns `Search(L, k)`, and by the induction hypothesis that is true exactly when $k$ is in $L$. ✓

The invariant is used at step 4, to *throw away the whole right subtree* without looking inside it. That is the entire source of the speed, and the reason it needs "every key", not "the children".

> [!question] Faded Step 1  
> Finish the proof for the remaining case, $k > r$. State (a) which subtree can be discarded, (b) which clause of the invariant justifies it, and (c) where the induction hypothesis is applied.

> [!check]- Answer & Why  
> (a) The left subtree $L$ is discarded. (b) The invariant says every key in $L$ is less than $r$, hence less than $k$, so $k \notin L$. (c) Rule 3 returns `Search(R, k)`; the induction hypothesis on $R$ says that equals "$k$ is in $R$". Since $k \ne r$ and $k \notin L$, being in $t$ is the same as being in $R$. The case is the mirror image of $k<r$, with the inequality in the invariant flipped.

**Worked Example 2: why balance gives logarithmic height.**

**Balance rule (height-balanced).** At every node, the heights of the left and right subtrees differ by at most 1. Keeping a tree balanced as keys arrive is a separate technique, not covered here. We only ask what balance *implies*.

**Question.** What is the *fewest* nodes a balanced tree of height $h$ can have? Call it $N(h)$. Few nodes at a given height means a tall, thin tree, which is the worst case for us.

**Derivation.**

1. *Smallest cases.* $N(0) = 1$ (a single node) and $N(1) = 2$ (a root and one child).
2. *Building the thinnest tree of height $h \ge 2$.* The root needs one subtree of height $h-1$, since otherwise the height would not be $h$. Balance lets the other subtree be as short as $h-2$. To use as few nodes as possible, make both subtrees as thin as possible.

```mermaid
flowchart TD
  root["root: 1 node"] -->|"tall subtree, height h-1"| big["at least N(h-1) nodes"]
  root -->|"short subtree, height h-2"| small["at least N(h-2) nodes"]
```

$$
N(h) = N(h-1) + N(h-2) + 1.
$$

3. *Reading the table.*

| $h$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $N(h)$ | 1 | 2 | 4 | 7 | 12 | 20 | 33 |

Each entry is the two before it plus 1. The growth is not linear: $N(h)$ more than doubles every two steps, as the next proof shows. Adding 1 to each entry gives 2, 3, 5, 8, 13, 21, 34, where each term is *exactly* the sum of the previous two. A sum of the previous two terms is the signature of exponential growth.

**Proof that $N(h) \ge 2^{h/2}$, by strong induction on $h$.** Two earlier values are used, so two base cases are needed.

- *Bases.* $h=0$: $1 \ge 2^0 = 1$. ✓ $h=1$: $2 \ge 2^{1/2} \approx 1.41$. ✓
- *Step ($h \ge 2$).* The tall subtree has height $h-1$ and, by the hypothesis, at least $2^{(h-1)/2}$ nodes. The other subtree has height $h-2$ or $h-1$, so it has at least $2^{(h-2)/2}$ nodes either way (the bound only grows with height). Add the root:

$$
n \;\ge\; 1 + 2^{(h-1)/2} + 2^{(h-2)/2} \;>\; 2\cdot 2^{(h-2)/2} \;=\; 2^{h/2}.
$$

*Conclusion.* A balanced tree with $n$ nodes and height $h$ has $n \ge 2^{h/2}$. Taking $\log_2$ of both sides gives $h/2 \le \log_2 n$, so

$$
h \;\le\; 2\log_2 n.
$$

Combined with the lower bound, **a balanced BST has height $\Theta(\log n)$**, and every search, insert, and descent costs $O(\log n)$. A sharper solution of the exact recurrence gives about $1.44\log_2 n$; the factor 2 is the price of a short proof.

> [!question] Faded Step 2  
> The proof needed two base cases, $h=0$ and $h=1$. Explain what would go wrong in the inductive step if we proved only $h=0$ and then tried to start the step at $h=1$.

> [!check]- Answer & Why  
> At $h=1$ the step would use the bound for height $h-2 = -1$, which is the *empty* tree with zero nodes. The tall subtree would give $2^{0}=1$ node, the root adds 1, and the empty subtree adds 0. That is 2 nodes, but the displayed inequality assumed the short subtree contributes a positive amount $2^{(h-2)/2}$. So the step is not valid at $h=1$ and must be checked directly. In general, a recurrence that reaches back two terms needs two verified starting values.

**Misconception 1: "The BST rule only compares a node with its two children."**

*Counterexample.* Let the root be 10, its left child 5, and 5's *right* child 12.

```mermaid
flowchart TD
  r["10"] -->|left| a["5"]
  a -->|right| b["12"]
```

Each parent-child pair looks right: $5 < 10$ and $12 > 5$. But 12 sits in the *left* subtree of 10, so the invariant requires $12 < 10$, which fails. `Search(12)` compares with 10, goes right into an empty subtree, and returns false, although 12 is stored. A children-only rule cannot make the discarding in Example 1 safe. The invariant must speak about **every key in the subtree**.

**Misconception 2: "BST operations always take $O(\log n)$."**

*Counterexample.* Tree A above has $n=7$ and $h=6$. Inserting the keys $1,2,\dots,n$ in order gives height $n-1$, and the last search costs $n$ steps, which is $\Theta(n)$. Correctness of the invariant never promised speed; **only the height does**, and only a balance rule (or luck in the insertion order) keeps it small. Heaps differ here: their shape is fixed, so their height bound is automatic.

### Exit Check (Production & Transfer)

> [!question] Question 1: Causal Explanation  
> In your own words, explain why inserting sorted keys into a BST breaks the $O(\log n)$ promise while the BST invariant is still true after every insertion. Then explain what the balance rule changes, using the recurrence $N(h) = N(h-1) + N(h-2) + 1$.

> [!check]- Answer & Why  
> Each new key is larger than all stored keys, so the invariant sends it right at every node. The invariant stays true, since it only orders keys, but nothing in it limits the *shape*, so the tree degenerates into a chain with $h = n-1$. The balance rule limits shape: it forces both subtrees at every node to be nearly the same height, so a tall tree must contain a nearly-as-tall subtree on *each* side. That is why $N(h)$ is built from two earlier values and grows exponentially, which turns "many nodes" into "small height", $h \le 2\log_2 n$.

> [!question] Question 2: Novel Application  
> Suppose a weaker rule is used: at every node, the subtree heights may differ by **at most 2**. (a) Which recurrence now bounds the minimum number of nodes? (b) Prove by strong induction that a tree of height $h$ has at least $2^{h/3}$ nodes. (c) What does this give for $h$ in terms of $n$? Hint: how many base cases are needed?

> [!check]- Answer & Why  
> (a) The tall subtree has height $h-1$ and the short one has height at least $h-3$, so $N(h) \ge 1 + N(h-1) + N(h-3)$. (b) *Bases* $h=0,1,2$ need checking because the step reaches back three heights: they have at least $1, 2, 3$ nodes, and $2^{0}=1$, $2^{1/3}\approx1.26$, $2^{2/3}\approx1.59$ are all below those. *Step* ($h\ge3$): both subtrees are nonempty, with at least $2^{(h-1)/3}$ and $2^{(h-3)/3}$ nodes. Then $n \ge 1 + 2^{(h-1)/3} + 2^{(h-3)/3} > 2\cdot 2^{(h-3)/3} = 2^{h/3}$. (c) Taking $\log_2$ gives $h \le 3\log_2 n$. Allowing a looser balance only changes the constant, from 2 to 3: height is still $O(\log n)$. The proof template is the same: *a gap of $g$ needs $g+1$ base cases and gives $h \le (g+1)\log_2 n$*.

### Retention Anchors

**Core primitives**

| Primitive | Meaning |
| --- | --- |
| BST order invariant | For every node, all keys in its left subtree are smaller and all keys in its right subtree are larger. |
| Structural induction | Prove the empty tree, then assume the claim for both subtrees and prove it for the whole tree. |
| Cost equals height | Search and insert visit at most $h+1$ nodes, so $\Theta(h)$ worst case. |
| $N(h) = N(h-1) + N(h-2) + 1$ | Fewest nodes in a balanced tree of height $h$. |

**Causal edges**

- Invariant covers whole subtrees $\to$ one comparison discards an entire subtree $\to$ search is correct and fast per step.
- Only the shape sets the height $\to$ insertion order can create a chain $\to$ ordering alone gives no speed guarantee.
- Balance forces two tall subtrees $\to$ node count grows exponentially in $h$ $\to$ $h \le 2\log_2 n$.

**Boundary conditions**

- Without balance, $h$ ranges from about $\log_2 n$ up to $n-1$.
- The $2\log_2 n$ bound requires the balance rule at *every* node, not only the root.
- Two-term recurrences need two base cases; this proof still gives only an upper bound on height, and keeping a tree balanced during insertion is a separate technique.

**Next Steps**

- Ch06.it03 vs now: heap order compares a parent with children and works because the *shape* is fixed; BST order is about whole subtrees and the shape is *not* fixed.
- Ch07.it01 opens Chapter 7, Graphs: Modeling and Traversal, where structures with richer connections are modeled and explored.

**Related Topics:** Binary heaps (ch06.it03), Recurrences beyond the template (ch04.it07), Induction: weak, strong, well-ordering (ch00.it13).
