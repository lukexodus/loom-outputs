## Greedy commitment and stays-ahead proofs

### Advance Organizer

A **greedy algorithm** builds an answer one choice at a time, using a fixed rule, and never takes a choice back. That makes it short and fast, but one bad early choice cannot be repaired. This unit is about deciding whether a rule deserves that trust.

You need three earlier tools:

- **Counterexample** (ch00.it12): one failing input refutes a "for all inputs" claim.
- **Induction** (ch00.it13): prove a claim for the first case, then show each case implies the next.
- **Specification** (ch03.it01): correctness means every valid input produces an output meeting the stated condition.

You will also reuse merge sort (ch05.it02) to put data in order.

**The problem.** One room receives booking requests. Each request is an **interval** $[s, f)$: it occupies the room from start $s$ up to, but not including, finish $f$, with $s < f$. So a booking may begin exactly when another ends.

Two intervals are **compatible** if they do not overlap: one finishes at or before the other starts. A **schedule** is a set of intervals in which every pair is compatible. An **optimal** schedule has the largest possible number of intervals. The goal is to find one.

> [!question] Entry Prediction  
> Three rules repeatedly take a request that is compatible with those already taken:
>
> 1. **Earliest start** first
> 2. **Shortest** first
> 3. **Earliest finish** first
>
> Which of these, if any, give an optimal schedule on *every* input? Commit to an answer and write one sentence saying why.

> [!check]- Answer & Why  
> Only **earliest finish**. Finishing early leaves the most remaining time for later bookings. That sentence is the intuition, not yet a proof. The other two rules look at something (when a booking begins, or how long it lasts) that does not by itself tell you how soon the room becomes free.

### Concrete-to-Abstract Model

#### Killing a candidate rule

To disprove a rule, build an input where its favourite pick overlaps two requests that do not overlap each other. The rule then gets 1 where 2 was possible.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" width="100%" role="img" aria-label="Two counterexamples (svg_diagram)" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Two counterexamples (svg_diagram)</title>  
<text x="10" y="18" font-weight="bold">Earliest start picks A only; B + C was possible (svg_diagram)</text>  
<rect x="60" y="28" width="480" height="20" fill="`#2f6fb0`" /><text x="300" y="43" text-anchor="middle" fill="`#ffffff`">A [0,10)</text>  
<rect x="108" y="54" width="96" height="20" fill="none" stroke="currentColor" /><text x="156" y="69" text-anchor="middle">B [1,3)</text>  
<rect x="252" y="54" width="96" height="20" fill="none" stroke="currentColor" /><text x="300" y="69" text-anchor="middle">C [4,6)</text>  
<text x="10" y="108" font-weight="bold">Shortest first picks E only; D + F was possible</text>  
<rect x="252" y="118" width="144" height="20" fill="`#2f6fb0`" /><text x="324" y="133" text-anchor="middle" fill="`#ffffff`">E [4,7)</text>  
<rect x="60" y="144" width="240" height="20" fill="none" stroke="currentColor" /><text x="180" y="159" text-anchor="middle">D [0,5)</text>  
<rect x="348" y="144" width="240" height="20" fill="none" stroke="currentColor" /><text x="468" y="159" text-anchor="middle">F [6,11)</text>  
<line x1="60" y1="185" x2="588" y2="185" stroke="currentColor" />  
<g text-anchor="middle"><text x="60" y="203">0</text><text x="108" y="203">1</text><text x="156" y="203">2</text><text x="204" y="203">3</text><text x="252" y="203">4</text><text x="300" y="203">5</text><text x="348" y="203">6</text><text x="396" y="203">7</text><text x="444" y="203">8</text><text x="492" y="203">9</text><text x="540" y="203">10</text><text x="588" y="203">11</text></g>  
</svg>

Both failed outputs are "full": nothing more can be added to them. So **"I cannot add another booking" does not mean "I have the most bookings possible."**

#### The surviving rule: sort, then one scan

Sort by finish time. Walk through the list once, and keep a request if it starts no earlier than the finish of the last one kept.

```typescript
type Interval = { start: number; finish: number }; // half-open, start < finish

function schedule(intervals: Interval[]): Interval[] {
  const sorted = [...intervals].sort((a, b) => a.finish - b.finish);
  const kept: Interval[] = [];
  let lastFinish = -Infinity;
  for (const x of sorted) {
    if (x.start >= lastFinish) {
      kept.push(x);
      lastFinish = x.finish;
    }
  }
  return kept;
}
```

**Cost.** Using merge sort, sorting is $\Theta(n \log n)$. The scan does constant work per interval, $\Theta(n)$. The total is $\Theta(n \log n)$.

**Invariant: the output is a valid schedule.** Before each loop test, the intervals in `kept` are pairwise compatible, and none finishes after `lastFinish`.

- **Initialization:** `kept` is empty, so both statements hold.
- **Maintenance:** we keep `x` only if its start is at least `lastFinish`, so it begins after every kept interval has ended. Since `x.finish > x.start`, the new `lastFinish` is still the latest finish.

This proves compatibility. It does **not** prove that the count is the largest possible. That needs a second argument.

#### The stays-ahead idea

Compare the greedy schedule with *any other* schedule, position by position. Claim: the greedy $k$-th interval finishes no later than the other schedule's $k$-th. If greedy is never behind, the other schedule can never fit a booking that greedy has no room for.

### Worked → Faded Practice + Misconception Repair

#### Worked example, part 1: the scan

Requests: P [0,6), Q [1,4), R [3,5), S [4,7), T [5,9), U [7,10), V [9,11).

Sorted by finish: Q, R, P, S, T, U, V.

| Request | `lastFinish` before | Is start ≥ `lastFinish`? | Action |
| --- | --- | --- | --- |
| Q [1,4) | −∞ | yes | keep |
| R [3,5) | 4 | 3 < 4, no | skip |
| P [0,6) | 4 | 0 < 4, no | skip |
| S [4,7) | 4 | 4 ≥ 4, yes | keep |
| T [5,9) | 7 | 5 < 7, no | skip |
| U [7,10) | 7 | 7 ≥ 7, yes | keep |
| V [9,11) | 10 | 9 < 10, no | skip |

Greedy returns **{Q, S, U}**. Another valid schedule is **{R, T, V}**. Compare them position by position:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 165" width="100%" role="img" aria-label="Greedy stays ahead, position by position (svg_diagram)" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Greedy stays ahead, position by position (svg_diagram)</title>  
<text x="10" y="18" font-weight="bold">Greedy (top) against another schedule (bottom) (svg_diagram)</text>  
<g fill="`#2f6fb0`"><rect x="101" y="30" width="148" height="24" /><rect x="251" y="30" width="148" height="24" /><rect x="401" y="30" width="148" height="24" /></g>  
<g fill="`#ffffff`" text-anchor="middle"><text x="175" y="47">Q</text><text x="325" y="47">S</text><text x="475" y="47">U</text></g>  
<g fill="none" stroke="currentColor"><rect x="201" y="94" width="98" height="24" /><rect x="301" y="94" width="198" height="24" /><rect x="501" y="94" width="98" height="24" /></g>  
<g text-anchor="middle"><text x="250" y="111">R</text><text x="400" y="111">T</text><text x="550" y="111">V</text></g>  
<g stroke="currentColor" stroke-dasharray="4 3"><line x1="249" y1="54" x2="299" y2="94" /><line x1="399" y1="54" x2="499" y2="94" /><line x1="549" y1="54" x2="599" y2="94" /></g>  
<g text-anchor="middle"><text x="274" y="138">k=1: 4 ≤ 5</text><text x="450" y="138">k=2: 7 ≤ 9</text><text x="578" y="138">k=3: 10 ≤ 11</text></g>  
<text x="10" y="47">greedy</text><text x="10" y="111">other</text>  
</svg>

#### Worked example, part 2: the proof

**Setup.** Let $g_1, g_2, \dots$ be the greedy picks in the order made. Let $O$ be *any* schedule, listed by finish time as $o_1, \dots, o_m$. Write $s(x)$ and $f(x)$ for start and finish.

Because $O$ is compatible and listed by finish, $f(o_k) \le s(o_{k+1})$. (The other way round would give $f(o_{k+1}) \le s(o_k) < f(o_k)$, contradicting the order.)

**Claim.** For every $k \le m$, greedy has a $k$-th pick, and $f(g_k) \le f(o_k)$.

*Why include "greedy has a $k$-th pick"?* It is what eventually gives the count. A comparison of finishes alone would not say that $g_k$ exists.

**Base case, $k = 1$.** Greedy takes the first interval in sorted order, which has the smallest finish of all. So $g_1$ exists and $f(g_1) \le f(o_1)$.

*Why it works:* this is exactly where the rule "earliest finish" is used.

**Inductive step.** Assume the claim for some $k < m$. Then:

$$
f(g_k) \le f(o_k) \le s(o_{k+1})
$$

The first inequality is the induction hypothesis. The second holds because $O$ is compatible. So $o_{k+1}$ is still available after $g_k$. Also $f(o_{k+1}) > s(o_{k+1}) \ge f(g_k)$, so the scan has not yet passed it.

```mermaid
flowchart TD
    A["Hypothesis: f(g_k) ≤ f(o_k)"] --> C["o(k+1) starts no earlier than f(g_k)"]
    B["O is compatible: f(o_k) ≤ s(o(k+1))"] --> C
    C --> D{"Does greedy keep something after g_k but before reaching o(k+1)?"}
    D -- yes --> E["That pick is g(k+1). It was scanned earlier, so it finishes no later"]
    D -- no --> F["lastFinish is still f(g_k), so o(k+1) is kept as g(k+1)"]
    E --> G["g(k+1) exists and f(g(k+1)) ≤ f(o(k+1))"]
    F --> G
```

Both branches give the claim for $k+1$. ∎

**Conclusion.** Put $k = m$: greedy has at least $m$ picks. Since $O$ was *any* schedule, no schedule is larger than greedy's. (If $O$ is empty, this is immediate.) Together with the invariant, `schedule` meets its specification.

#### Faded practice 1: run the scan

> [!question] Trace and compare  
> Requests: A [0,3), B [2,4), C [3,8), D [4,6), E [6,9), F [8,10).
>
> Give the greedy output. Then find a *different* schedule of the same size and compare the $k$-th finishes.

> [!check]- Answer & Why  
> Sorted by finish: A, B, D, C, E, F. Greedy keeps **A** (`lastFinish` = 3), skips B (2 < 3), keeps **D** (6), skips C (3 < 6), keeps **E** (9), skips F (8 < 9). Output: {A, D, E}.
>
> Another schedule of size 3 is {A, C, F}. Finishes are 3, 6, 9 for greedy and 3, 8, 10 for the other. Greedy is level or ahead at every position, as the claim requires.

#### Faded practice 2: mirror the proof

> [!question] Fill the three blanks  
> New rule: scan from **latest start** to earliest, keeping a request if it finishes at or before the start of the last one kept. Let $h_k$ be its picks. List any schedule by start, latest first, as $p_1, \dots, p_m$.
>
> - **Claim:** $h_k$ exists and ______.
> - **Base case:** holds because ______.
> - **Step:** $f(p_{k+1}) \le$ ______ $\le s(h_k)$, so $p_{k+1}$ is still available after $h_k$.

> [!check]- Answer & Why
>
> - **Claim:** $s(h_k) \ge s(p_k)$. Scanning leftwards, "ahead" means leaving more room on the *left*, so greedy's starts should be later or equal.
> - **Base case:** $h_1$ has the latest start of all requests.
> - **Step:** the middle term is $s(p_k)$. Compatibility gives $f(p_{k+1}) \le s(p_k)$, and the hypothesis gives $s(p_k) \le s(h_k)$.
>
> To finish: greedy either keeps something scanned before $p_{k+1}$, which starts no earlier than it, or keeps $p_{k+1}$ itself.

#### Misconception repair

**"It worked on my examples, so the rule is correct."** [Inference] This is a tempting belief for learners. Run *shortest first* on P through V above: it takes R, then V, then T, giving 3, which is optimal. Yet the three-interval input D, E, F defeats it. Passing tests show only that those inputs did not expose a failure. A proof must cover every input.

**"There is one optimal schedule, and greedy finds it."** [Inference] This is another likely assumption. {Q, S, U} and {R, T, V} are different and both optimal. The proof never says other schedules are worse. It says none is **larger**.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Where does the stays-ahead proof break if "earliest finish" is replaced by "shortest first"? Point to a specific line and a specific input.

> [!check]- Answer & Why  
> It breaks at the **base case**. The shortest interval need not have the earliest finish. On D [0,5), E [4,7), F [6,11), shortest first picks $g_1 = E$, finishing at 7, while $o_1 = D$ finishes at 5. So $f(g_1) \le f(o_1)$ is false. Greedy starts out behind, and the step that would make $o_2 = F$ available no longer follows: F starts at 6, before E ends.

> [!question] 2. Transfer  
> A delivery cart drives from position 0 to position $L = 36$ on a straight road. A full battery covers $D = 10$. It starts full, and charging posts are at 4, 9, 13, 18, 21, 30.
>
> You want the **fewest charging stops**. State a greedy rule, run it, and prove it optimal with a stays-ahead argument. Assume no gap between consecutive points (start, posts, destination) exceeds $D$.

> [!check]- Answer & Why  
> **Rule:** if the destination is within range, drive there. Otherwise drive to the **farthest reachable post** and charge.
>
> **Run:** stops at 9, 18, 21, 30, so 4 stops.
>
> **Claim:** let $g_k$ be greedy's stops and $o_1 < \dots < o_m$ the stops of any valid plan. Then $g_k \ge o_k$ whenever both exist. Here "ahead" means farther along the road.
>
> **Base:** $o_1 \le D$, and $g_1$ is the farthest post within $D$, so $g_1 \ge o_1$.
>
> **Step:** $o_{k+1} \le o_k + D \le g_k + D$. The first inequality holds because the other plan is valid, the second by the hypothesis. So either $o_{k+1}$ lies ahead of $g_k$ and is reachable, making $g_{k+1} \ge o_{k+1}$, or it is already behind $g_k$, and $g_{k+1} > g_k \ge o_{k+1}$.
>
> **Count:** suppose greedy needed more than $m$ stops. If $m = 0$, then $L \le D$ and greedy makes no stop, a contradiction. Otherwise $g_m \ge o_m$ and $L - o_m \le D$, so $L - g_m \le D$. Greedy would drive straight to the destination after $m$ stops, again a contradiction.
>
> **Not unique:** stops at 4, 13, 21, 30 also use 4.

### Retention Anchors

**Core primitives**

- **Greedy rule:** commit to one choice at a time and never undo it.
- **Refutation:** one small input where the rule gets less than the best.
- **Stays-ahead:** induction on $k$ showing greedy's $k$-th choice is at least as good a position as any rival's $k$-th.
- **Interval scheduling:** sort by finish, scan once, keep what fits. $\Theta(n \log n)$.

**Causal edges**

- Earliest finish → greedy starts no worse than any schedule (base case).
- Not behind at $k$ → the rival's next interval is still available → not behind at $k+1$.
- Never behind through $k = m$ → greedy has at least $m$ intervals → optimal.

**Boundary conditions**

- The goal here is the **number** of intervals. If requests carry different values, the rule can fail: [0,2) worth 1 and [1,3) worth 10 gives greedy the 1.
- The code assumes $s < f$. Zero-length intervals would need separate tie handling.
- With half-open intervals, the test is `>=`. If touching endpoints counted as overlap, it would be `>`.
- A valid output (compatible) and an optimal output (largest) are separate claims, each with its own proof.
