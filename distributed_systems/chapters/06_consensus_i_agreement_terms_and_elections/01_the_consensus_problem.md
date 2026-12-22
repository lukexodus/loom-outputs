## The Consensus Problem

### Advance Organizer

Earlier chapters showed how to copy data across machines and how those copies can disagree. This chapter asks a sharper question: **how can several machines settle on one value, permanently, when some of them may fail?** That question is the **consensus problem**.

You need it whenever "two different answers" would cause damage, such as choosing which server becomes the **primary** (the one server allowed to accept writes).

Four refreshers:

- **Majorities overlap:** any two groups that each contain more than half of the same nodes share at least one node.
- **System model:** a claim about a protocol means nothing until you state which failures and delays are allowed.
- **Safety and liveness:** safety says "nothing bad ever happens", and liveness says "something good eventually happens".
- **Split-brain:** failover goes wrong when two nodes both believe they are the primary.

The model for this unit:

| Question | Assumption |
| --- | --- |
| How many nodes? (a **node** is one server process) | 3, with at most 1 crash |
| What does a crash do? | The node stops and never returns (crash-stop) |
| What does the network do? | Messages between live nodes arrive eventually, but delay and order have no limit (asynchronous) |
| Can a node lie? | No. It is not Byzantine |

> [!question] Entry Prediction  
> Three nodes each propose a value and send it, as a vote, to all three (including themselves). A node **decides** a value once it holds two matching votes. Nobody crashes and no message is lost.
>
> 1. Is every node guaranteed to decide?
> 2. Can two nodes decide different values?
>
> Write down yes or no for each, with one reason.

> [!check]- Answer & Why
>
> 1. **No.** If the three proposals are all different, no value ever gets two votes. Every node waits forever, even though nothing failed.
> 2. **No.** Two different winners would each need 2 of the 3 nodes, so some node would have to vote for both.
>
> The rule never gives a wrong answer, but it sometimes gives no answer. Those are two different kinds of failure.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete job

The old primary has failed. Three nodes, N1, N2 and N3, must choose its replacement: `west` or `east` (later, also `north`).

- To **propose** is to put a value forward. It is each node's input.
- To **decide** is to fix the answer. A node decides **at most once** and can never take it back, because it may already have acted, for example by telling clients where to send writes.
- To **broadcast** is to send the same message to every node.

Call the rule from the prediction **match-two**.

#### Step 2: Worked example, the split

N1 proposes `west`, N2 proposes `east`, N3 proposes `north`.

| Step | What happens | Why it matters |
| --- | --- | --- |
| 1 | Each node broadcasts its one vote | A node never changes its vote |
| 2 | All messages arrive | This is the best possible network |
| 3 | Every node holds `{west, east, north}` | Each value has 1 vote |
| 4 | No node can decide, and no more messages exist | Waiting longer changes nothing |

No node ever decides. The protocol is stuck with zero failures.

#### Step 3: Worked example, the crash

With only two values and three live nodes, one value must get two votes. A crash removes that guarantee. N1 proposes `west`, while N2 and N3 propose `east`. N3 crashes halfway through its broadcast.

```mermaid
sequenceDiagram
    participant N1 as N1 proposes west
    participant N2 as N2 proposes east
    participant N3 as N3 proposes east
    N1->>N2: vote west
    N2->>N1: vote east
    N3->>N2: vote east
    Note over N3: crashes before sending to N1
    Note over N2: holds two east votes, decides east
    Note over N1: holds one west and one east, waits forever
```

N2 decided, but N1 is alive and never will. One crash, which the model allows, leaves a survivor stuck.

#### Step 4: The abstract rule

An **execution** is one complete run: one particular ordering of sends, arrivals and crashes. A node is **correct** in an execution if it never crashes in it.

A protocol solves consensus only if **every** execution allowed by the model satisfies all three properties:

| Property | Plain statement | Kind |
| --- | --- | --- |
| **Agreement** | No two nodes decide different values | Safety |
| **Validity** | Every decided value was proposed by some node | Safety |
| **Termination** | Every correct node eventually decides | Liveness |

In symbols, let $d_p$ be node $p$'s decision, let $\bot$ mean "not decided yet", and let $P$ be the set of proposed values.

$$
\text{Agreement:}\quad d_p \neq \bot \,\wedge\, d_q \neq \bot \;\Rightarrow\; d_p = d_q
$$

$$
\text{Validity:}\quad d_p \neq \bot \;\Rightarrow\; d_p \in P
$$

$$
\text{Termination:}\quad \text{for every correct } p,\ \text{eventually } d_p \neq \bot
$$

Read $\wedge$ as "and", $\Rightarrow$ as "implies", and $\in$ as "is one of".

Agreement here also counts a node that decides and **then** crashes. Its decision may already have reached a client. (Books call this stronger form *uniform* agreement.)

### First-Principles Mechanism & Misconceptions

#### Why match-two is safe

Suppose one node decides $x$ and another decides a different value $y$. Each needed votes from 2 distinct nodes. Since $2 + 2 > 3$, some node is in both groups. That node would have had to send both $x$ and $y$, but it sends one value to everyone. This is a contradiction, so agreement holds.

The argument uses two facts: the shared node has **one** vote, and it tells everyone **the same thing**. A lying (Byzantine) node would break it.

#### Why the stuck node cannot rescue itself

In the crash trace, N1 holds `west`, `east`, and silence from N3. Compare two executions:

|  | World X | World Y |
| --- | --- | --- |
| What N3 did | Sent `east` to N2, then crashed | Crashed before sending anything |
| What N2 holds | `east`, `east`, `west` | `east`, `west` |
| Has N2 decided? | Yes, `east` | No |
| What N1 holds | `west`, `east` | `west`, `east` |

Until it hears more from N2, N1 cannot tell these worlds apart, and any message from N2 may be delayed without limit.

- If N1 gives up waiting and decides `west`, World X violates **agreement**.
- If N1 waits for N2 to announce a decision, World Y has none to announce, so **termination** fails.

Having deciders forward their decision would repair World X, but not World Y or the three-way split.

#### Misconception 1: "Every node must be up before a value can be decided"

> [!question] Predict  
> Rule **wait-for-all**: wait for all 3 votes, then decide the alphabetically smallest. N3 crashes before sending anything. What happens to N1 and N2?

> [!check]- Answer & Why  
> **Refute:** they wait forever. Agreement and validity hold, but two correct nodes never decide, so termination fails. A timeout does not help by itself: silence only makes N3 *suspected*, and it might just be slow.
>
> **Repair:** progress must depend only on a **majority** responding. In general, $2f+1$ nodes are used so that the $f+1$ survivors of $f$ crashes are still a majority. Being able to *hear from* a majority does not yet tell you what is safe to decide, as the next misconception shows.

#### Misconception 2: "A single round of majority voting is a consensus protocol"

A tempting patch to match-two is called **first-two**: as soon as you hold any 2 votes, decide. If they match, take that value. Otherwise break the tie by taking the alphabetically first.

> [!question] Predict  
> N1 proposes `west`, N2 proposes `east`, N3 proposes `west`. Nobody crashes. Find an arrival order in which two nodes decide differently.

> [!check]- Answer & Why  
> **Refute:** let N1 hear N2 first, and let N3 hear N1 first.
>
> 
>
```mermaid
sequenceDiagram
    participant N1 as N1 proposes west
    participant N2 as N2 proposes east
    participant N3 as N3 proposes west
    N2->>N1: vote east (fast)
    N1->>N3: vote west (fast)
    Note over N1: holds west and east, decides east
    Note over N3: holds west and west, decides west
    N3->>N1: vote west (late)
    N2->>N3: vote east (late)
```
>
> Agreement is broken by delay alone. The late votes cannot help, because decisions are final.
>
> **Repair:** a majority of nodes *replying* is different from a majority of nodes *voting for the same value*. First-two decides on the former. Match-two requires the latter and is safe, but it can get stuck. One round gives you no good choice between them here.

#### Faded example: add a coordinator

A **coordinator** is one node that collects the votes and announces the result. It applies the first-two rule. If the others hear no announcement before a timeout, N2 takes over and does the same. Proposals are N1 `west`, N2 `east`, N3 `west`.

| Step | Event |
| --- | --- |
| 1 | N1 holds its own `west`, receives N3's `west`, and decides `west` |
| 2 | N1 tells a client "`west` is primary", then crashes before announcing to N2 or N3 |
| 3 | N2 times out, becomes coordinator, and asks for votes |
| 4 | **You complete this** |
| 5 | **You complete this** |

> [!question] Complete steps 4 and 5  
> What does N2 decide, and which property breaks? Would the problem disappear if N1 were only slow instead of crashed?

> [!check]- Answer & Why  
> **Step 4:** N2 holds its own `east`, receives N3's `west`, finds a tie, and decides `east`. It then announces `east`.
>
> **Step 5:** **agreement** is broken, since N1 decided `west`. The client and the cluster now name different primaries.
>
> A slow N1 is no better. N2 cannot distinguish slow from crashed, and both coordinators would then be alive with different decisions, which is split-brain. A coordinator moves the vote to one place, but its replacement still has to discover what may already have been decided.

#### Boundary conditions

- **More than $f$ crashes:** with 2 of 3 nodes gone, a majority-based protocol cannot progress. It must still never violate agreement or validity.
- **A partition that never heals:** this breaks the "messages eventually arrive" assumption, so the termination claim no longer applies to the cut-off side.
- **Nodes that restart or lie:** both fall outside this unit's model, and the overlap argument needs rechecking for them.
- **What comes next:** a real protocol needs a way to try again after a failed attempt **without** overturning a decision that may already exist.

### Contrasting Cases

| Rule | Agreement | Validity | Termination (at most 1 crash) | Consensus? |
| --- | --- | --- | --- | --- |
| Match-two | Holds | Holds | **Fails** (split) | No |
| Wait-for-all | Holds | Holds | **Fails** (crash) | No |
| First-two | **Fails** (reorder) | Holds | Holds | No |

Each property is easy to get if you give up another one:

| Silly rule | What it keeps | What it breaks |
| --- | --- | --- |
| Always decide `east`, whatever was proposed | Agreement, termination | Validity (when nobody proposed `east`) |
| Decide your own proposal immediately | Validity, termination | Agreement |
| Never decide | Agreement, validity | Termination |

**Non-example: eventual consistency.** Replicas using last-write-wins may all converge on the same value. No replica ever knows that its current value is final, though, since a later-stamped write can still replace it. Converging is not deciding.

#### Run it yourself

This script tries every set of proposals and every "whose vote arrives first" choice. A `set` keeps only distinct values, `min` picks the alphabetically first, and `product` generates every combination.

```python
from itertools import product

NODES = [0, 1, 2]
VALUES = ["east", "north", "west"]

def first_two(props, me, other):
    votes = {props[me], props[other]}   # a set drops duplicates
    return min(votes)                   # same value, or alphabetically first

runs = disagree = 0
for props in product(VALUES, repeat=3):              # every set of proposals
    others = [[n for n in NODES if n != me] for me in NODES]
    for heard in product(*others):                   # whose vote lands first
        decisions = {first_two(props, me, heard[me]) for me in NODES}
        runs += 1
        disagree += len(decisions) > 1

stuck = sum(len(set(p)) == 3 for p in product(VALUES, repeat=3))
print(f"first-two: {disagree} of {runs} runs break agreement")
print(f"match-two: {stuck} of 27 proposal sets never decide")
```

> [!question] Before running  
> Will first-two break agreement in none, a few, or a large share of the runs?

> [!check]- Answer & Why
>
> 
>
```text
first-two: 90 of 216 runs break agreement
match-two: 6 of 27 proposal sets never decide
```
>
> A large share, about 42% of these enumerated runs. That is not a real-world probability, since real networks do not pick orders evenly. For safety, **one** bad execution is enough to reject a protocol.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, state the three consensus properties. Label each as safety or liveness, and say why one of them differs in kind.

> [!check]- Answer & Why
>
> - **Agreement** (safety): no two nodes decide different values.
> - **Validity** (safety): every decided value was proposed.
> - **Termination** (liveness): every correct node eventually decides.
>
> A safety violation happens at a specific moment and cannot be undone. A termination violation means a correct node **never** decides. An unfinished trace can always still be extended with a decision.

> [!question] 2. Discrimination  
> For each report, which property is violated, if any?
>
> - (a) After a partition heals, N1's record shows it decided `v7` and N4's shows `v9`.
> - (b) All nodes decide `default`, which no node proposed.
> - (c) After 10 minutes, two live nodes have not decided.

> [!check]- Answer & Why
>
> - (a) **Agreement.** Healing the network cannot undo two final decisions.
> - (b) **Validity.** All the nodes agreeing does not make the value legitimate.
> - (c) **Not proven.** Ten minutes is a finite wait. To show a termination violation, you must show that they can never decide, for example that no message is in transit and nothing else can trigger a step.

> [!question] 3. Novel transfer: defend or break  
> A teammate proposes this for 5 nodes numbered 1 to 5: "Each node pings everyone. After 3 replies (counting itself), it decides that the highest number among those 3 is primary. Any two majorities overlap, so we can never get two primaries." You are the hostile reviewer. Give a trace or a proof.

> [!check]- Answer & Why  
> **Break it.** Node 1 gets its first 3 replies from nodes {1, 2, 3} and decides **3**. Node 5 gets its first 3 from {3, 4, 5} and decides **5**. All nodes are alive and only delay differs. **Agreement** fails.
>
> Node 3 is in both majorities, but replying "I am here" commits it to nothing. Overlap protects agreement only when the shared node's answer to the first group **restricts** what the second group can decide. A once-only vote restricts it, but then you must deal with split votes.

> [!question] 4. Spiral link: failover and split-brain  
> Monitors M1 and M2 both time out on the primary. M1 promotes replica A and M2 promotes replica B. Storage checks fencing tokens and rejects the stale one. Which consensus property was violated? Did fencing repair it?

> [!check]- Answer & Why  
> Treating "who is the new primary?" as the value to decide, the monitors violated **agreement**, a safety property.
>
> Fencing does **not** repair the disagreement: both monitors still hold different decisions. It limits the damage by letting the resource refuse stale writes. It also covers only resources that actually check the token. Waiting longer before promoting would not fix this either. It makes false suspicion rarer while delaying recovery, but unlimited delay can exceed any chosen timeout.

### Retention Anchors

**Primitives**

- **Propose** is the input. **Decide** is a final, once-only output.
- **Agreement:** no two decisions differ (safety).
- **Validity:** decisions come from proposals (safety).
- **Termination:** correct nodes eventually decide (liveness).

**Causal edges**

- One vote per node, told identically to all, plus majority overlap → agreement.
- Split proposals or a crash mid-broadcast → no matching majority → stuck.
- Deciding on any majority of *replies* → delay changes the answer → disagreement.
- Silence may mean slow or crashed → a timeout alone cannot say what is safe.

**Refuted**

- "All nodes must be up." One crash would stop everything. A majority must be enough to make progress.
- "One majority vote is consensus." It can stick, and the easy patches that unstick it can disagree.
