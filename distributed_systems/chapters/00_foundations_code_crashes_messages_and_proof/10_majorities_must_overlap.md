## Majorities Must Overlap

### Advance Organizer

**Where you are.** This is unit 10 of the foundations chapter. It answers one design question: **when several computers must approve a decision, how many approvals are enough to stop two conflicting decisions?**

**Two refreshers.**

- From *Arguing That It Can Never Happen*: an **invariant** is a statement that is true in every state the system can reach, and you can prove one by showing that a first violation would cause a contradiction.
- From arithmetic: you may rearrange an inequality such as $N - f > N/2$ by adding or subtracting the same amount on both sides.

**Words for this unit.**

- A **node** is one computer process that keeps its own state and talks to others only by messages.
- A **crashed** node has stopped. It sends nothing and answers nothing.

**The running problem.** Only one program at a time may run the nightly billing job. The permission to run it is called the **lock**. Two programs, Alice and Bob, both want it. Several nodes vote on who gets it.

> [!question] Entry Prediction  
> A system has 3 nodes. A program gets the lock only if **more than half** of the nodes say yes. A teammate adds a fourth node and keeps the same rule.
>
> 1. How many crashed nodes could the system handle before, and how many now?
> 2. With 4 nodes, would it be safe to accept 2 yes votes?
>
> Write down both answers and one reason for each.

> [!check]- Answer & Why
>
> 1. **One before, and still one now.** With 3 nodes you need 2 yes votes, so 1 may crash. With 4 nodes you need 3, so again only 1 may crash.
> 2. **No.** Two nodes can vote for Alice while the other two vote for Bob. Both programs would then hold 2 votes.
>
> The rest of the unit shows why, and how to prove it for any number of nodes.

### Concrete-to-Abstract Model

#### Step 1: Watch a rule fail

Each node runs this code. It handles one request at a time from its message queue.

```python
def handle_vote_request(node, candidate):
    if node["vote"] is None:          # has not voted yet
        node["vote"] = candidate
        save_and_fsync(node)          # on durable storage BEFORE replying
    return node["vote"] == candidate  # True means "yes"
```

A node votes once and never changes its vote. Because it calls `fsync` before replying, a restarted node (which reloads its saved state) still remembers any yes it has sent.

Now use **4 nodes** and the rule "**2 yes votes win**". Some messages are lost on the way.

```mermaid
sequenceDiagram
    participant Alice
    participant A
    participant B
    participant C
    participant D
    participant Bob
    Alice->>A: vote for me
    Alice->>B: vote for me
    Alice-xC: lost
    Alice-xD: lost
    Bob->>C: vote for me
    Bob->>D: vote for me
    Bob-xA: lost
    Bob-xB: lost
    A-->>Alice: yes
    B-->>Alice: yes
    C-->>Bob: yes
    D-->>Bob: yes
    Note over Alice: 2 yes, takes the lock
    Note over Bob: 2 yes, takes the lock
```

This is a **counterexample trace** to the invariant "at most one program holds the lock". No node crashed and no node voted twice. **The rule itself is wrong.**

#### Step 2: Name what was missing

A **set** is a collection of distinct members: listing a member twice does not add anything.

- Alice's yes voters form the set $S = \{A, B\}$.
- Bob's yes voters form the set $T = \{C, D\}$.

The **intersection** $S \cap T$ is the set of members that are in **both** $S$ and $T$. Here it is empty, written $S \cap T = \varnothing$. We write $|S|$ for the number of members in $S$.

No node saw both requests, so no node was in a position to refuse the second one. **We need a rule that forces the intersection to be non-empty.**

#### Step 3: Require more than half

Take **5 nodes** and require **3 yes votes**. Suppose Alice wins with $\{A, B, C\}$. Bob needs three nodes, but only D and E lie outside Alice's set. His third must come from hers.

```mermaid
flowchart LR
    Alice([Alice's three]) --> A[Node A]
    Alice --> B[Node B]
    Alice --> C["Node C: in both sets, but has only one vote"]
    Bob([Bob's three]) --> C
    Bob --> D[Node D]
    Bob --> E[Node E]
```

C's saved vote is Alice, so C refuses Bob. Bob gets at most 2 yes votes.

#### Step 4: From one case to any N

Let $N$ be the total number of nodes. There are $N - |S|$ nodes outside $S$. At most that many members of $T$ can fit outside $S$, so the rest of $T$ must be inside it:

$$
|S \cap T| \ge |S| + |T| - N
$$

A **majority** is more than half of **all** $N$ nodes, including crashed ones. A **quorum** is the number of yes votes (or the group giving them) required for a decision to count. The smallest **majority quorum** is

$$
q = \left\lfloor \frac{N}{2} \right\rfloor + 1
$$

Here $\lfloor x \rfloor$ means "round $x$ down". Two quorums together count $2q$ members, and $2q > N$. So $|S \cap T| \ge 2q - N \ge 1$.

**Why that gives the invariant.** Suppose two different programs both collect $q$ yes votes. Their voter sets share some node X. X said yes to both, so X's saved vote equals both names. A node has only one saved vote and never changes it. **Contradiction.**

The proof has two parts, and you need both:

| Part | Supplied by |
| --- | --- |
| Some node is in both groups | Arithmetic: $2q > N$ |
| That node cannot approve both | Node code: one durable, unchanging vote |

#### Step 5: How many crashes?

To **tolerate $f$ crashes** means that after any $f$ nodes crash, enough nodes are still running to form a quorum. So we need $N - f \ge q$, and the largest such $f$ is $N - q$.

| $N$ | Quorum $q$ | Crashes tolerated $f$ | Guaranteed shared nodes $2q - N$ |
| --- | --- | --- | --- |
| 1 | 1 | 0 | 1 |
| 2 | 2 | 0 | 2 |
| 3 | 2 | 1 | 1 |
| 4 | 3 | 1 | 2 |
| 5 | 3 | 2 | 1 |
| 6 | 4 | 2 | 2 |
| 7 | 4 | 3 | 1 |

Now reverse the question: **given $f$, how many nodes do you need?** The $N - f$ survivors must be a majority:

$$
N - f > \frac{N}{2} \;\Longrightarrow\; \frac{N}{2} > f \;\Longrightarrow\; N > 2f \;\Longrightarrow\; N \ge 2f + 1
$$

So tolerating $f$ crashes with majority quorums takes at least **$2f+1$ nodes**.

#### Check it by running it

This script tries every pair of groups of size `q`. `combinations` lists all groups of a given size, `a & b` is the intersection, and `//` divides and rounds down.

```python
from itertools import combinations

for n in range(2, 6):
    for q in (n // 2, n // 2 + 1):
        groups = [set(g) for g in combinations("ABCDE"[:n], q)]
        bad = None
        for a in groups:
            for b in groups:
                if len(a & b) == 0 and bad is None:
                    bad = (sorted(a), sorted(b))
        print(n, q, bad)
```

> [!question] Predict the output  
> For which lines will it print `None`, meaning no two groups are separate?

> [!check]- Answer & Why
>
> 
>
```
2 1 (['A'], ['B'])
2 2 None
3 1 (['A'], ['B'])
3 2 None
4 2 (['A', 'B'], ['C', 'D'])
4 3 None
5 2 (['A', 'B'], ['C', 'D'])
5 3 None
```
>
> Every `q = n // 2 + 1` line prints `None`, because $2q > n$. Every smaller `q` here leaves room for two separate groups.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

**Requirement:** the lock service must still be able to grant the lock with any 2 nodes crashed.

| Step | Work | Why |
| --- | --- | --- |
| 1. Size the system | $N = 2(2) + 1 = 5$ | Survivors must outnumber half of all nodes |
| 2. Set the quorum | $q = \lfloor 5/2 \rfloor + 1 = 3$ | Smallest whole number above 2.5 |
| 3. Check crashes | $5 - 2 = 3 \ge q$ | The 3 survivors can form a quorum |
| 4. Check overlap | $3 + 3 - 5 = 1$ | Any two quorums share a node |
| 5. Try 4 nodes instead | $q = 3$, but $4 - 2 = 2 < 3$ | Confirms 4 is not enough |

#### Faded example: your turn

A system has **6 nodes**. Fill in each blank.

1. $q =$ ___
2. Crashes tolerated: $f =$ ___
3. Two quorums share at least ___ nodes.
4. "If Alice and Bob each had $q$ yes votes, then ___, which is impossible because ___."

> [!check]- Answer & Why
>
> 1. $q = 6/2 + 1 = 4$. Three is exactly half, which is not a majority.
> 2. $f = 6 - 4 = 2$, the same as with 5 nodes.
> 3. $4 + 4 - 6 = 2$.
> 4. "...then some node said yes to both, which is impossible because a node saves one vote and never changes it."

#### Misconception 1: "A fourth node lets a three-node system survive more crashes"

**It does not.** Going from 3 to 4 nodes raises the quorum from 2 to 3. If 2 of the 4 crash, only 2 remain, which is too few. You also now have one more machine that can crash.

You cannot fix this by keeping $q = 2$: the trace in Step 1 shows two winners. Under majority quorums, the crash count rises at 5 nodes, not at 4.

#### Misconception 2: "Any two groups holding half the nodes must overlap"

**They need not.** $\{A,B\}$ and $\{C,D\}$ each hold half of 4 nodes and share nothing. The formula only promises $2 + 2 - 4 = 0$ shared nodes.

Two halves **can** overlap, as $\{A,B\}$ and $\{B,C\}$ do, but a safety argument needs overlap in **every** case. The trap appears when $N$ is even. When $N$ is odd, "at least half" is automatically more than half.

#### Where the argument breaks

| Broken assumption | What goes wrong |
| --- | --- |
| A node forgets its vote after a restart | The shared node can say yes to a second program |
| A program counts **replies** instead of **distinct nodes** | A duplicated yes from one node is counted twice |
| A node does not follow the code | It can tell both programs yes |

For the second row, the program should collect node names in a set:

```python
yes_from = set()

def on_reply(node_name, said_yes):
    if said_yes:
        yes_from.add(node_name)   # adding the same name again changes nothing
    return len(yes_from) >= q
```

**Overlap does not promise a winner.** With 5 nodes, let E crash, A and B vote Alice, and C and D vote Bob. Neither reaches 3, and these votes never change. Four nodes are running, yet nobody gets the lock. The rule guarantees **no two winners**, which is a weaker promise than **someone wins**.

### Exit Check (Production & Transfer)

Answer all three without looking back.

> [!question] 1. Explain it to a hostile reviewer  
> The reviewer says: "With 5 nodes and 3 votes, lost or delayed messages could still give you two winners." Reply in three or four sentences. Say which part of your argument is arithmetic and which depends on node behavior.

> [!check]- Answer & Why  
> Any two groups of 3 out of 5 share at least $3 + 3 - 5 = 1$ node. That part is arithmetic. The shared node saves one vote durably before replying and never changes it, so it cannot approve both programs. That part is node behavior.
>
> Loss and delay can stop a yes from arriving, but they cannot create a second vote. So they can prevent a winner, but cannot produce two.

> [!question] 2. A new situation: changing the node list  
> A team grows the system from nodes $\{A,B,C\}$ to $\{A,B,C,D,E\}$. Bob has the new list and requires 3 of 5. Alice still has the old list and requires 2 of 3. No node crashes or forgets. Can both get the lock? Give a trace or a proof.

> [!check]- Answer & Why  
> **Yes, both can.** A and B vote for Alice. Alice's message to C is lost. C, D and E vote for Bob. Alice has 2 of 3 and Bob has 3 of 5, and they share no node.
>
> Each program used a majority, but of **different** node lists. The overlap argument requires both groups to be drawn from the same $N$ nodes. Changing the list safely takes more than updating one program at a time.

> [!question] 3. Unequal group sizes  
> A system has 7 nodes. Taking a certain action needs yes from 5. A second action needs yes from $r$ nodes, and every such group must share a node with every group of 5. What is the smallest $r$? How many crashes can each action tolerate?

> [!check]- Answer & Why  
> Overlap is forced when $5 + r - 7 \ge 1$, so **$r = 3$**. With $r = 2$, the second group could be exactly the two nodes outside the first.
>
> The first action tolerates $7 - 5 = 2$ crashes and the second $7 - 3 = 4$. A larger group on one side buys a smaller group on the other. Note that this only forces the **two kinds** of group to overlap. Two groups of 3 can still be separate.

### Retention Anchors

**Core primitives**

- **Intersection** $S \cap T$: the members in both sets.
- **Majority quorum:** $q = \lfloor N/2 \rfloor + 1$, counted over all $N$ nodes.
- **Crashes tolerated:** $f = N - q$. To tolerate $f$, use $N \ge 2f+1$.

**Causal edges**

- $2q > N$ → any two quorums share a node.
- Shared node + one unchanging durable vote → at most one winner.
- Fewer than $q$ running nodes → no new quorum can be gathered.

**Boundary conditions**

- Both groups must come from the same node list.
- Count distinct nodes, not messages.
- A node must remember what it approved, even after a restart.
- Overlap protects against two winners. It does not guarantee one.
