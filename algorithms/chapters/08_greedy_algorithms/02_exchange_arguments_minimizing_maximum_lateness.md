## Exchange arguments: minimizing maximum lateness

### Advance Organizer

**Where this sits.** This is the second unit on greedy algorithms. Last time, a greedy algorithm committed to one choice at a time, and a *stays-ahead* proof showed by induction on $k$ that its $k$-th choice was at least as good as any rival's $k$-th choice. This unit adds a second proof tool.

**The problem.** One **machine** (anything that does one task at a time, such as a single 3D printer) has $n$ **jobs** to run. All of them are ready at time 0.

| Term | Meaning |
| --- | --- |
| $t_i$ | how long job $i$ takes |
| $d_i$ | the **deadline**, the time job $i$ should be finished by |
| **schedule** | the order (and start times) in which the jobs run |
| $f_i$ | the time job $i$ actually finishes |
| **lateness** of job $i$ | $\max(0,\ f_i - d_i)$, so an early job has lateness 0 |
| $L(S)$ | the **largest** lateness of any job in schedule $S$ |

The goal is a schedule with the smallest possible $L(S)$. Such a schedule is called **optimal**. You are making the worst delay as small as possible, rather than the total delay.

**Idle time** means a gap where the machine does nothing. Closing a gap makes some jobs finish earlier and none finish later, so we only need to consider schedules without gaps. A schedule is then just an ordering, and there are $n!$ of them. Because that number is finite, an optimal schedule exists.

> [!question] Entry Prediction  
> Job $i$ runs immediately before job $j$, but $j$ has the **earlier** deadline. You swap them, so $i$ now finishes later than it did. Can the largest lateness in the whole schedule go **up**? Commit to yes or no, with a one-sentence cause.

> [!check]- Answer & Why  
> **No.** The two jobs together still end at the same moment. Job $i$ now finishes exactly when $j$ used to finish, but $i$ has a more generous deadline. So $i$ is now *less* late than $j$ was before. The model below makes this precise.

### Concrete-to-Abstract Model

#### First, find a rule that survives

Test each candidate rule with a small counterexample.

| Rule | Jobs $(t, d)$ | Rule's order and $L$ | Better order and $L$ |
| --- | --- | --- | --- |
| Shortest job first | A(1, 100), B(10, 10) | A, B gives **1** | B, A gives **0** |
| Least spare time $d - t$ first | A(1, 2), B(10, 10) | B, A gives **9** | A, B gives **1** |

The first rule ignores deadlines. The second lets a long job block a job that is due very soon.

A third candidate is **earliest-deadline-first (EDF)**: sort the jobs by $d_i$ and run them in that order. It passes both tests. Passing tests is not a proof, so we need an argument covering every input.

#### The picture: one swap

Two neighbouring jobs start at time 3. Job $i$ has $t_i = 4$, $d_i = 8$. Job $j$ has $t_j = 2$, $d_j = 5$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 240" width="100%" role="img" aria-label="Adjacent swap timeline (svg_diagram)">  
<title>Adjacent swap timeline (svg_diagram)</title>  
<rect x="0" y="0" width="600" height="240" fill="`#ffffff`" />  
<text x="12" y="20" font-size="14" fill="`#111111`">Adjacent swap timeline (svg_diagram)</text>  
<text x="40" y="95" font-size="13" fill="`#111111`">Before</text>  
<text x="40" y="165" font-size="13" fill="`#111111`">After</text>  
<rect x="150" y="70" width="240" height="40" fill="`#f6c177`" stroke="`#333333`" />  
<rect x="390" y="70" width="120" height="40" fill="`#9ccfd8`" stroke="`#333333`" />  
<rect x="150" y="140" width="120" height="40" fill="`#9ccfd8`" stroke="`#333333`" />  
<rect x="270" y="140" width="240" height="40" fill="`#f6c177`" stroke="`#333333`" />  
<line x1="270" y1="52" x2="270" y2="195" stroke="`#1f6f8b`" stroke-width="2" stroke-dasharray="5 4" />  
<line x1="450" y1="52" x2="450" y2="195" stroke="`#a65d00`" stroke-width="2" stroke-dasharray="5 4" />  
<text x="248" y="45" font-size="12" fill="`#1f6f8b`">d_j = 5</text>  
<text x="428" y="45" font-size="12" fill="`#a65d00`">d_i = 8</text>  
<text x="195" y="95" font-size="13" fill="`#111111`">i (t=4)</text>  
<text x="398" y="95" font-size="13" fill="`#111111`">j (t=2)</text>  
<text x="190" y="165" font-size="13" fill="`#111111`">j (t=2)</text>  
<text x="370" y="165" font-size="13" fill="`#111111`">i (t=4)</text>  
<text x="520" y="95" font-size="12" fill="`#111111`">j late 4</text>  
<text x="520" y="165" font-size="12" fill="`#111111`">i late 1</text>  
<text x="146" y="215" font-size="12" fill="`#111111`">3</text>  
<text x="266" y="215" font-size="12" fill="`#111111`">5</text>  
<text x="386" y="215" font-size="12" fill="`#111111`">7</text>  
<text x="446" y="215" font-size="12" fill="`#111111`">8</text>  
<text x="506" y="215" font-size="12" fill="`#111111`">9</text>  
</svg>

Job $i$ goes from on time to 1 late, so it is worse off. But the worst lateness of the pair drops from 4 to 1.

#### The abstraction

An **inversion** is a pair of jobs where the one with the **later** deadline runs first. It is a disagreement with deadline order. The jobs in a pair need not be neighbours, and equal deadlines never count as an inversion.

An **exchange argument** takes any other solution and *transforms it, one swap at a time, into the greedy one without ever making it worse*.

The transformation is a loop, with the two ingredients you know from loop proofs:

- **Invariant:** the current schedule's $L$ is no larger than the starting schedule's $L$.
- **Variant:** the number of inversions, a nonnegative integer that strictly drops with each swap.

### Worked -> Faded Practice + Misconception Repair

#### Worked example, part 1: watch the transformation

Jobs: P(3, 10), Q(2, 8), R(1, 3). Start from the order P, Q, R, which is the reverse of EDF.

| Order | Finish times | Latenesses | $L$ | Inversions | Next action |
| --- | --- | --- | --- | --- | --- |
| P, Q, R | 3, 5, 6 | 0, 0, 3 | 3 | 3 | swap Q, R |
| P, R, Q | 3, 4, 6 | 0, 1, 0 | 1 | 2 | swap P, R |
| R, P, Q | 1, 4, 6 | 0, 0, 0 | 0 | 1 | swap P, Q |
| R, Q, P | 1, 3, 6 | 0, 0, 0 | 0 | 0 | stop: this is EDF |

Each swap exchanges **neighbours**, so no third job is disturbed.

#### Worked example, part 2: the general proof

Let $G$ be the EDF schedule and $S$ be **any** schedule without gaps.

**Step 1. If $S$ has an inversion, it has one between neighbours.**  
Use the contrapositive. Suppose no neighbouring pair is inverted. Then deadlines never decrease from one job to the next, so no pair anywhere is inverted.  
*Why we need this:* swapping neighbours is easy to analyse.

**Step 2. Swapping an inverted neighbouring pair does not increase $L$.**  
Let $i$ run just before $j$ with $d_i > d_j$. Let the pair start at time $s$ and end at $F = s + t_i + t_j$.

- *Other jobs:* those before the pair are untouched. Those after still start after time $F$ by the same amount. Their lateness is unchanged.
- *Job $j$:* it moves earlier, so its lateness cannot increase.
- *Job $i$:* it now finishes at $F$. Since $d_i > d_j$,

$$
\max(0,\ F - d_i) \le \max(0,\ F - d_j).
$$

The right side is the **old lateness of $j$**, which was at most the old $L(S)$. So no job now exceeds the old $L(S)$.

**Step 3. The swap removes exactly one inversion.**  
The pair $(i, j)$ changes from inverted to not inverted. Every other pair keeps its relative order.  
*Why we need this:* it guarantees progress even when $L$ does not move.

**Step 4. All schedules with zero inversions have the same $L$.**  
Two such schedules can differ only in the order of jobs with **equal** deadlines. All jobs with deadline $d$ form one unbroken block, which starts and ends at the same times in both. Call its end $F_d$. The worst lateness in the block belongs to its last job and equals $\max(0, F_d - d)$, whatever the internal order.  
*Why we need this:* swapping might end at a different tie order from the one $G$ uses.

**Step 5. Induct on the number of inversions $k$.**  
Claim $P(k)$: every gap-free schedule $S$ with $k$ inversions has $L(G) \le L(S)$.

- **Base, $k = 0$:** Step 4 gives $L(G) = L(S)$.
- **Step, $P(k) \Rightarrow P(k+1)$:** let $S$ have $k+1$ inversions. Steps 1 to 3 give a schedule $S'$ with $k$ inversions and $L(S') \le L(S)$. The induction hypothesis gives $L(G) \le L(S')$. Chaining them, $L(G) \le L(S)$.

This holds for every $S$, including an optimal one. Therefore **$G$ is optimal.** ∎

```mermaid
flowchart TD
    A["Any gap-free schedule S with k inversions"] --> B{"Is k = 0?"}
    B -- "yes" --> C["Only tie order can differ from G, so L(G) = L(S)"]
    B -- "no" --> D["Some neighbouring pair is inverted"]
    D --> E["Swap it to get S' with k - 1 inversions and L(S') ≤ L(S)"]
    E --> F["Induction hypothesis: L(G) ≤ L(S')"]
    F --> H["Therefore L(G) ≤ L(S)"]
```

**Cost.** Sorting by deadline takes $\Theta(n \log n)$, and one scan assigns the start times in $\Theta(n)$. The total is $\Theta(n \log n)$. The swaps exist only in the proof; the algorithm never performs them.

#### Faded practice

Jobs: X(5, 6), Y(1, 9), Z(2, 4). Start from Y, X, Z.

| Order | Finish times | Latenesses | $L$ | Inversions |
| --- | --- | --- | --- | --- |
| Y, X, Z | 1, 6, 8 | 0, 0, 4 | 4 | 3 |
| Y, Z, X | 1, 3, 8 | 0, 0, 2 | 2 | 2 |
| ? | ? | ? | ? | ? |
| ? | ? | ? | ? | ? |

> [!question] Complete the trace and justify the last swap
>
> 1. Fill in the last two rows.
> 2. For your final swap, state $s$, $F$, which job plays $i$ and which plays $j$, and the inequality that bounds $i$'s new lateness.

> [!check]- Answer & Why
>
| Order | Finish times | Latenesses | $L$ | Inversions |
| --- | --- | --- | --- | --- |
| Z, Y, X | 2, 3, 8 | 0, 0, 2 | 2 | 1 |
| Z, X, Y | 2, 7, 8 | 0, 1, 0 | 1 | 0 |
>
> In the final swap, $s = 2$, $F = 8$, $i = $ Y (deadline 9) and $j = $ X (deadline 6). Y's new lateness is $\max(0, 8 - 9) = 0$, which is at most X's old lateness $\max(0, 8 - 6) = 2$.
>
> **Why the answer is not 0:** X and Z cannot both be on time. Running Z first finishes X at 7, past 6. Running X first finishes Z at 7 or later, past 4. EDF promises the *smallest possible* worst lateness, which may be positive.

#### Misconception repair

**"An exchange argument assumes the greedy answer is optimal."**  
It does not. $S$ was arbitrary, and nothing about the quality of $G$ was assumed. The inequality $L(G) \le L(S)$ was *earned* through the swaps.

The argument can also fail, which shows it is not circular. Try it on "shortest job first" with A(1, 100) and B(10, 10). The order B, A has $L = 0$. Swapping toward shortest-first gives A, B with $L = 1$. The swap step is false, so no proof goes through.

**"Each swap must strictly improve the solution."**  
It only needs to be **no worse**. In the worked example, the last swap left $L$ at 0, and in the faded trace one swap left $L$ at 2. What strictly drops is the **inversion count**, and that is what makes the process end.

#### Compare the two proof tools

|  | Stays-ahead | Exchange |
| --- | --- | --- |
| What you compare | greedy and a rival, choice by choice | a rival and a slightly edited rival |
| Induction on | position $k$ | number of inversions |
| What you must show | greedy's measure is never behind | a swap never makes things worse |

A useful cue for trying an exchange: every solution contains the **same items in different orders**, and swapping two neighbours changes very little.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A classmate says: "The swap makes job $i$ finish later, so it might become the new worst job and break the proof." Respond in two or three sentences.

> [!check]- Answer & Why  
> Job $i$ may become later, and may even become the worst job in the new schedule. Its new lateness is still at most the **old** lateness of $j$, because it finishes at the same time $F$ that $j$ did and has a later deadline. The proof compares the new worst lateness with the old worst lateness, not each job with its former self.

> [!question] 2. Transfer to a new goal  
> Deadlines are gone. You now want to minimize the **sum of all finish times** $f_1 + f_2 + \dots + f_n$.  
> (a) Choose a greedy rule. (b) Define an inversion for it. (c) Prove the rule optimal with a swap. (d) Is each swap merely no worse, or strictly better?

> [!check]- Answer & Why  
> **(a)** Shortest job first. A job's length delays itself and every job after it, so long jobs should have few jobs behind them.
>
> **(b)** An inversion is a pair where the longer job runs first.
>
> **(c)** Take neighbours $i, j$ with $t_i > t_j$, starting at $s$. Other finish times do not change.
>
> - Before: $(s + t_i) + (s + t_i + t_j) = 2s + 2t_i + t_j$
> - After: $(s + t_j) + (s + t_j + t_i) = 2s + 2t_j + t_i$
>
> Before minus after is $t_i - t_j > 0$. Each swap removes one inversion, so induct on the inversion count as before. Zero-inversion schedules differ only among equal-length jobs, and swapping those leaves the sum unchanged.
>
> **(d)** **Strictly better.** This gives a stronger conclusion: no optimal schedule can contain an inversion, since a neighbouring swap would improve it, a contradiction. Strict improvement is a bonus here, not a requirement of the method.

### Retention Anchors

**Core primitives**

- **Exchange:** edit an arbitrary (or optimal) solution toward the greedy one without worsening it.
- **Inversion:** a pair ordered opposite to the greedy sorting key.
- **EDF:** sort by deadline to minimize maximum lateness.

**Causal edges**

- An inversion exists → a neighbouring inversion exists.
- Same end time $F$ and a later deadline → job $i$'s new lateness is at most job $j$'s old lateness.
- Each swap removes one inversion → the transformation terminates.
- Zero inversions and ties do not affect $L$ → every such schedule matches EDF.

**Boundary conditions**

- The proof uses one machine, all jobs ready at time 0, and each job run without interruption.
- If jobs become ready at different times, EDF applied to whatever is ready can fail. Let A be ready at 0 with $(t, d) = (10, 100)$, and B be ready at 1 with $(1, 2)$. Starting A at once makes B 9 late, while waiting for B makes nobody late.
- A different goal needs a different key and a fresh swap calculation. Derive it rather than reusing "EDF" by name.
