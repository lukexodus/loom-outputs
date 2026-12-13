## Diagnosing a problem from its structure

### Advance Organizer

You have met five families of technique: divide and conquer, greedy choice, dynamic programming (DP), graph algorithms, and reductions. Each earlier unit started with a technique and showed which problems it solves. This unit reverses that direction. You start with an unfamiliar problem and decide which technique, if any, is **licensed**, meaning its correctness conditions actually hold.

Brief refreshers on what you already know:

- **Divide-conquer-combine (ch05.it01):** cut an instance into smaller instances of the same problem, solve each, and merge the answers.
- **Graphs as models (ch07.it01):** many problems become questions about vertices, edges, and paths once you say what the vertices and edges stand for.
- **Greedy validity (ch08.it03):** greedy needs the *choice property* (some best answer contains the greedy choice) and *optimal substructure* (what remains is a smaller instance of the same problem).
- **DP correctness (ch09.it03):** DP needs optimal substructure plus an induction over the order in which subproblems are solved.
- **Reductions (ch12.it02):** $A \le_p B$ turns instances of $A$ into instances of $B$. The direction decides what transfers, and correctness must hold both ways.

This unit introduces three ideas:

1. **Five structural questions**, asked in a fixed order.
2. **Each technique's proof obligation**: the exact statement that must be true for it to be correct.
3. **A small-instance counterexample hunt** before you commit to any technique.

> [!question] Entry Prediction  
> Coins have values 1, 3, and 4, and you must pay exactly 6 using as few coins as possible. In everyday money, "take the biggest coin that still fits, repeat" works well. Predict how many coins this rule uses here, and whether a smaller number is possible.

> [!check]- Answer & Why  
> The rule takes 4, then 1, then 1, which is **3 coins**. But $3 + 3 = 6$ uses **2 coins**. The rule is plausible because it works on familiar coin systems, but "works on the systems I know" is not "works on every system the problem allows". Whether a technique applies depends on a property of the instances, not on how natural the technique feels. The rest of this unit makes that property checkable.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one problem, questions asked in order

**Worked Example 1: fewest coins.**

**Step 0: write the specification.**

- Input: a list of coin values (positive whole numbers, including 1) and an amount $A$.
- *Valid answer:* a collection of coins, repeats allowed, whose values sum to exactly $A$.
- *Best valid answer:* a valid answer with the fewest coins.

*Why first:* every later question talks about "valid" and "best". Without them you cannot even say what counts as a counterexample.

**Step 1: independent pieces?** Candidate: split the amount into $\lfloor A/2 \rfloor$ and $\lceil A/2 \rceil$, solve each half, and add. Hunt on a small instance: $A = 5$ with coins $\{1,3,4\}$. The halves are 2 and 3, which cost $2 + 1 = 3$ coins. But $4 + 1$ uses 2 coins. *Why it fails:* the coins $\{4, 1\}$ cannot be divided into a group totaling 2 and a group totaling 3. The best answer straddles the cut, so the pieces were never independent. **Reject.**

**Step 2: safe local choice?** Candidate: take the largest coin that fits. For amounts 1 through 5 it matches the best answer every time. At $A = 6$ it gives 3 coins, but the best is $3 + 3$. No best answer for 6 contains the coin 4, so the choice property is false. **Reject.** *Why this matters:* five passing instances did not save the rule. The failure appeared at the sixth, so you keep hunting rather than stop at one or two passes.

**Step 3: overlapping subproblems?** Let $f(a)$ be the fewest coins for amount $a$, with $f(0)=0$. Any first coin $c$ leaves amount $a - c$, a smaller instance of the same problem, so

$$
f(a) = 1 + \min_{c \le a} f(a - c).
$$

The call tree for $f(6)$ calls $f(5), f(3), f(2)$, and $f(5)$ calls $f(4), f(2), f(1)$. So $f(2)$ is requested twice. Overlap means caching or tabulating saves work.

Now check the DP obligations:

- **Substructure (cut-and-paste):** suppose a best answer for $a$ uses coin $c$. The other coins form an answer for $a-c$. If some answer for $a-c$ used fewer coins, swapping it in would beat the "best" answer for $a$, which is a contradiction.
- **State sufficiency:** with unlimited coins, the remaining decisions depend only on the remaining amount, not on which coins were already used.
- **Order:** $f(a)$ needs only smaller amounts, so fill from 0 upward.

**Verdict: DP is licensed.** The cost shape is (number of states $A+1$) × (work per state, one try per coin). This unit stops at "licensed"; writing the full algorithm, proof, and cost from a blank page is the next unit's work.

*A side note:* amounts could also be vertices and coins could be edges $a \to a-c$, so fewest coins is a shortest path. More than one question can answer yes.

#### Worked Example 2: a greedy rule that survives

**Problem:** given meetings with start and end times, choose the largest number of meetings, no two overlapping (touching at an endpoint is allowed).

**Step 0: specification.** Valid answer: a set of pairwise non-overlapping meetings. Best valid answer: the one with the most meetings.

**Step 1.** Cutting the timeline in half leaves meetings that cross the cut belonging to neither side, so the pieces are not obviously independent. Rejecting a technique wrongly only costs speed, because you might miss a faster method. Accepting one wrongly costs correctness. So **tests are required before accepting, not before rejecting.**

**Step 2: candidate rules, each tested on a tiny instance.**

| Rule | Tiny instance | Rule's result | Best | Verdict |
| --- | --- | --- | --- | --- |
| Shortest meeting first | $[1,5],[4,7],[6,10]$ | picks $[4,7]$ (length 3), blocking both others: 1 meeting | 2 | dies |
| Earliest start first | $[1,10],[2,3],[4,5]$ | picks $[1,10]$: 1 meeting | 2 | dies |
| Earliest finish first | both instances above | 2 meetings each | 2 | survives |

Surviving is **not** a proof. Earliest-finish earns a proof attempt, with these obligations:

- **Choice property:** take any best answer and swap its first meeting for the earliest-finishing one. It ends no later, so it cannot newly overlap anything, and the count stays the same.
- **Substructure:** the meetings starting after that finish time form a smaller instance of the same problem.

*Why this beats guessing:* the hunt eliminated two tempting rules cheaply and told you exactly what to prove for the third.

#### Representational: the questions as a table and a flow

| # | Structural question | Technique it points to | Obligation (must hold for every instance the specification allows) | Where to hunt for a counterexample |
| --- | --- | --- | --- | --- |
| 1 | Does the input cut into pieces of the **same problem** that can be solved **independently**? | Divide and conquer | Pieces are valid smaller instances; they share no decision; a combine step turns correct piece answers into a correct whole answer | Smallest instance where the best answer straddles the cut |
| 2 | Is there a **safe local choice**, one decided by a simple rule? | Greedy | Choice property (some best answer contains the choice) and substructure (the rest is a smaller instance of the same problem) | Smallest instance where the rule's choice and every best answer disagree |
| 3 | After a choice, does the rest form a smaller instance, and do **different routes reach the same subproblem**? | DP | Substructure, a state that captures everything the remaining decisions depend on, and an order in which every subproblem's inputs are ready | Two different histories with the same state but different allowed futures |
| 4 | Is there a **hidden graph** (situations as vertices, legal moves as edges)? | Graph algorithm | Every legal sequence of moves is a path and every path is a legal sequence; the graph has the property the algorithm needs (for example, no negative weights) | Draw all states of a 3-to-5-state instance and check each edge |
| 5 | Is it a **known problem in disguise**? | Reduction | Direction is correct, and yes-instances map to yes-instances and back | One tiny yes-instance and one tiny no-instance through the map |

```mermaid
flowchart TD
  S["0. Write the specification: input, valid answer, best valid answer"]
  Q1["1. Independent pieces of the same problem?"]
  Q2["2. Safe local choice?"]
  Q3["3. Subproblems that overlap?"]
  Q4["4. Hidden graph?"]
  Q5["5. Known problem in disguise?"]
  T["Hunt for a small counterexample to that technique's obligation"]
  R["Counterexample found: reject, resume at the next question"]
  P["None found: now prove the obligation. Passing tests is not proof"]
  S --> Q1
  Q1 -->|"looks yes"| T
  Q1 -->|"no"| Q2
  Q2 -->|"looks yes"| T
  Q2 -->|"no"| Q3
  Q3 -->|"looks yes"| T
  Q3 -->|"no"| Q4
  Q4 -->|"looks yes"| T
  Q4 -->|"no"| Q5
  Q5 -->|"looks yes"| T
  T -->|"found"| R
  T -->|"not found"| P
```

*Why this order:* the questions run from the most structure demanded and the cheapest algorithm (independent pieces, then one safe choice) to try-every-choice (DP) to re-describing the problem (graph, disguise). Asking them in this order finds the cheapest licensed technique first. This is a working convention, not a theorem. Any order works if every question is asked and every obligation is checked. If every question says no, you still have the specification and the baseline of trying every valid answer, and nothing more should be claimed.

#### Abstract: the rule

- A technique is licensed on a problem exactly when its obligation holds for **every** instance the specification allows.
- "For every instance" is a for-all claim. Its negation is "there exists an instance where it fails", so **one** small counterexample refutes it. Any number of passing instances only supports it; the proof closes the gap.
- Working order: **refute cheaply, then prove.** This is the same reason tests cannot prove a program correct, but can expose a bug.

#### Faded Worked Examples

**Faded Example 1: rod cutting.** A rod has whole length $n$. A piece of length $k$ sells for price $p_k$. Cut the rod into whole-length pieces to maximize total price. Specification: valid answer = list of piece lengths summing to $n$; best = largest total price. Question 1 (halve the rod) fails for the same straddling reason as coins. Your steps:

> [!question]  
> **Step 2.** Test the rule "highest price per unit length first" on $n=4$ with $p_1=1,\ p_2=5,\ p_3=8,\ p_4=9$. What does the rule produce, and what is the best total?

> [!check]- Answer & Why  
> Price per unit is $1,\ 2.5,\ 2.67,\ 2.25$, so the rule takes a length-3 piece (8), then a length-1 piece (1), for a total of 9. Cutting $2+2$ gives $5+5=10$. The rule's choice (a 3-piece) appears in no best answer, so the choice property fails. **Reject greedy.**

> [!question]  
> **Step 3.** Name a state, write the recurrence for it, and say what makes the state sufficient.

> [!check]- Answer & Why  
> State: $r(m)$ = best total for a rod of length $m$, with $r(0)=0$. Recurrence: $r(m)=\max_{1\le k\le m}\bigl(p_k + r(m-k)\bigr)$. The state is sufficient because after cutting off pieces, only the remaining length affects what can still be done; which pieces were cut earlier changes nothing. Substructure holds by cut-and-paste: if a best answer for $m$ starts with a piece $k$, the rest must be best for $m-k$, or swapping in a better rest beats it. Order: increasing $m$. **DP is licensed.**

**Faded Example 2 (more blank): the dislike group.** A party has $n$ people and a list of pairs who dislike each other. Choose the largest group in which no pair dislikes each other.

> [!question]  
> Write the specification, say which structural question fires most strongly, and say what that tells you before you try to design anything.

> [!check]- Answer & Why  
> Specification: input is a set of people and a set of disliking pairs; valid answer is a group containing no listed pair; best valid answer is the largest such group. Question 4 fires (people are vertices, dislikes are edges), and then question 5: a valid group is exactly an **independent set**, a set of vertices with no edge between any two. It is a known NP-complete problem (ch12), so no polynomial-time algorithm is known. That does not forbid trying a rule, but it tells you any greedy or DP claim carries a heavy burden, and its small-instance hunt deserves extra effort. The disguise question saved you from hunting for a trick on a problem that has resisted all of them.

### First-Principles Mechanism & Misconceptions

**Why obligations are the right thing to check.** A technique is a deal: if the structure holds, you get a cheap, correct algorithm. Divide and conquer is correct *because* pieces are independent. Greedy is correct *because* a safe choice exists. DP is correct *because* the state captures all that matters. The obligation is just the "because" written as a testable statement. If it fails, the algorithm can still be written and run, but it has no reason to be right.

**Boundary conditions.**

- The obligation quantifies over instances the specification allows. Greedy coin change is valid for some coin sets and false for $\{1,3,4\}$. If the specification says "any set of coin values", the one bad set decides.
- Changing the specification changes the verdict. Adding one number (a value per meeting) turns a greedy problem into a different problem.
- Several questions can pass at once. Fewest coins is both DP and a shortest path.

#### Misconception 1: pick the technique from keywords

**Predict.** A learner reads: "Choose non-overlapping meetings to maximize total **value**, each meeting having a value." It matches Worked Example 2 closely, so they reuse earliest-finish-first.

> [!question]  
> Predict whether earliest-finish still works. Try meetings $[1,10]$ with value 100, $[1,2]$ with value 1, and $[3,4]$ with value 1.

> [!check]- Answer & Why  
> Earliest-finish picks $[1,2]$, then $[3,4]$, for a total of 2. The single meeting $[1,10]$ is worth 100. The choice property fails because no best answer contains the earliest-finishing meeting. The statement differs from the unweighted problem by one extra number, yet the verdict flips.

**Refute.** Keywords such as "meetings", "maximize", and "non-overlapping" appear in both problems. They do not determine the obligation, because the obligation depends on what makes an answer best.

**Repair.** Restart at the specification and ask the questions again. Question 2 now fails, and question 3 fires: for the last meeting, either take it (and keep only meetings ending before it starts) or skip it. Both leave a smaller instance of the same problem. Words give hypotheses; obligations give verdicts.

#### Misconception 2: filling in a template meets the obligation

**Predict.** A learner writes a 0/1 knapsack (each item used at most once) recurrence with the table indexed only by capacity: $g(w)=\max_i\bigl(v_i + g(w-w_i)\bigr)$.

> [!question]  
> One item has weight 2 and value 3. Capacity is 4. What does the table give, and what is the true best?

> [!check]- Answer & Why  
> $g(4)=3+g(2)=3+3+g(0)=6$, but the item can be used once, so the true best is 3. The table looks like a complete DP, with base case, recurrence, and fill order, yet it answers a different problem (unlimited copies).

**Refute.** The state "remaining capacity" does not capture what the remaining decisions depend on, because it forgets which items are already used. The template's shape was filled in; the state-sufficiency obligation was not met.

**Repair.** Make the state the pair (items considered, remaining capacity), then recheck that two histories with the same state have the same allowed futures.

### Contrasting Cases

| Problem and tiny instance | Question that fires | Obligation | Tiny-instance check | Outcome |
| --- | --- | --- | --- | --- |
| **Max non-overlapping meetings.** $[1,5],[4,7],[6,10]$ | 2 | Choice property and substructure | Earliest-finish survives; shortest-first dies | Greedy, after proof |
| **Word ladder.** Fewest one-letter changes from *cat* to *dog*, every intermediate word in $\{cat, cot, cog, dog, dot\}$ | 4 | Legal change sequences correspond to paths; every edge costs 1 | Edges: cat–cot, cot–cog, cot–dot, cog–dog, dot–dog; shortest cat→dog uses 3 edges | Shortest path, with a queue-driven frontier since every edge counts 1 |
| **Fewest coins, $\{1,3,4\}$.** Amount 6 | 3 | Substructure, state = remaining amount, order by amount | Greedy dies at 6; the recurrence matches $3+3$ | DP |
| **Non-example: longest simple path** from $s$ to $t$ (no repeated vertex) | 3 looks promising | Substructure | See below: fails | No DP of this form |

**Why the non-example fails.** Take edges $s\text{–}b,\ b\text{–}a,\ a\text{–}t,\ s\text{–}a$. The longest simple path from $s$ to $t$ is $s,b,a,t$ (3 edges). Its tail from $b$ is $b,a,t$ (2 edges). But the longest simple path from $b$ to $t$ is $b,s,a,t$ (3 edges). That path cannot replace the tail, because it reuses $s$, which the head already used. The tail of a best answer is not best for its own subproblem, so substructure fails.

**What to notice.** "Path" appears in the word ladder and in the non-example, and the verdicts differ. Four problems all say "fewest" or "most", and they get four different obligations. Only the check on small instances tells them apart.

### Exit Check (Unassisted Production)

> [!question]  
> **Mechanism recall.** List the five structural questions in order. For each, name the technique it points to and state its obligation in one sentence.

> [!check]- Answer & Why  
> (1) Independent pieces of the same problem → divide and conquer: pieces are smaller valid instances sharing no decision, and combining correct piece answers gives a correct whole. (2) Safe local choice → greedy: some best answer contains the choice, and the remainder is a smaller instance of the same problem. (3) Overlapping subproblems → DP: substructure, a state capturing everything remaining decisions depend on, and a valid fill order. (4) Hidden graph → graph algorithm: legal move sequences and paths correspond exactly, and the graph has the property the algorithm needs. (5) Known problem in disguise → reduction: correct direction, and yes-instances map to yes-instances and back. Each obligation is the reason the technique is correct, which is why each can be tested.

> [!question]  
> **Discrimination.** A friend says: "The coin problem is greedy. I tested 20 random amounts with coins $\{1,5,10,25\}$ and it never failed." The specification says the coin set can be any set containing 1. Is the diagnosis sound? Give your reason.

> [!check]- Answer & Why  
> No. The obligation must hold for every instance the specification allows, and $\{1,3,4\}$ with amount 6 is one allowed instance where greedy fails. Passing instances from one special coin set also cannot prove anything for the rest. One counterexample refutes; any number of passes only supports.

> [!question]  
> **Novel transfer.** Stepping stones $0$ through $5$ have landing costs $c=[0,2,3,100,1,0]$. From stone $i$ you may jump to $i+1$ or $i+2$, and you pay the cost of each stone you land on. You start on stone 0 and must reach stone 5 with the least total cost. Run the questions, test the natural greedy rule, and state a state and recurrence.

> [!check]- Answer & Why  
> Specification: valid answer is a sequence of jumps from 0 to 5; best is the least sum of landing costs. Greedy rule "jump to the cheaper of the next two stones": from 0 it takes stone 1 (2 vs 3), then stone 2 (3 vs 100), then stone 4 (1 vs 100), then stone 5. Total $2+3+1+0=6$. But $0\to2\to4\to5$ costs $3+1+0=4$, so the choice property fails. Question 3 passes: let $b(i)$ be the least cost to finish from stone $i$, with $b(5)=0$ and $b(i)=c_i+\min\bigl(b(i+1),\,b(i+2)\bigr)$ where those stones exist, so $b(0)$ gives the answer including $c_0=0$. The state is just the current stone, because the future depends only on where you stand, and the order is from stone 5 backward. Question 4 also passes (a DAG with weighted edges), which is a second licensed route.

> [!question]  
> **Spiral link (ch12.it02).** When question 5 fires, a reduction can mean two different things. (a) You want to *solve* your problem using a known easy one. (b) You want to *argue your problem is hard* using a known hard one. In each case, which problem is reduced to which, and what two-way fact must you check?

> [!check]- Answer & Why  
> (a) Reduce your problem to the easy one ($\text{yours} \le_p \text{easy}$), so an easy algorithm for the target solves yours. (b) Reduce the known-hard problem to yours ($\text{hard} \le_p \text{yours}$), so an easy algorithm for yours would make the hard one easy. In both cases, check that a yes-instance maps to a yes-instance **and** that a yes-answer to the mapped instance pulls back to a yes-answer for the original. Getting the direction backward proves nothing, and checking only one way leaves the reduction unproven.

### Retention Anchors

**Lean primitives**

- Specification first: input, valid answer, best valid answer.
- Five questions in order: independent pieces, safe local choice, overlapping subproblems, hidden graph, known problem in disguise.
- Obligation = the "because" behind a technique, stated for every allowed instance.
- Counterexample hunt: small instances, before committing.

**Causal edges**

- Technique is correct *because* its obligation holds, so a failed obligation means no reason to trust the algorithm.
- One counterexample refutes a for-all claim; passing instances only support it.
- Wrongly rejecting a technique costs speed; wrongly accepting one costs correctness, so test before accepting.
- Changing the specification can change the obligation, so the verdict changes too.

**Refuted misconceptions**

- Keywords pick the technique: weighted versus unweighted meetings, and "path" in word ladder versus longest simple path, show that words and verdicts come apart.
- A filled-in template meets the obligation: capacity-only knapsack fills the template but breaks state sufficiency.

Next, ch13.it02 drills the full path from specification to proof to cost without prompts.
