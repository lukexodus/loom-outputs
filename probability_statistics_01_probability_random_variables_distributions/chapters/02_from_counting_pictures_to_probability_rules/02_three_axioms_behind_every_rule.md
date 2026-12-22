## Three Axioms Behind Every Rule

### Advance Organizer

You have counted outcomes, simulated them, and used the complement and addition rules. Much of that work assumed equally likely outcomes. This unit answers two questions:

1. Which rules still hold if the die is **loaded** (built unevenly, so some faces come up more often)?
2. How can you tell that a proposed set of probabilities is impossible?

The answer is three **axioms**. An axiom is a starting rule that is accepted without proof and used to prove other rules.

| You already have | This unit adds | Next |
| --- | --- | --- |
| Counting, simulation, complement and addition rules | Three rules every probability assignment must obey | Working with unequal outcomes |

**Refreshers**

- **Counterexamples:** one counterexample defeats an "always" claim, while any number of supporting examples does not prove it.
- **NOT and OR:** $P(\text{not } A) = 1 - P(A)$, and $P(A \text{ or } B) = P(A) + P(B) - P(A \text{ and } B)$.

---

> [!question] Entry Prediction  
> Three people propose probabilities for **one roll of one six-sided die**. "Even" means the face is 2, 4 or 6.
>
| Face or event | Ana | Ben | Cara |
| --- | --- | --- | --- |
| 1 | 0.2 | 0.3 | 0.5 |
| 2 | 0.2 | 0.3 | 0.1 |
| 3 | 0.2 | 0.3 | 0.1 |
| 4 | 0.2 | −0.1 | 0.1 |
| 5 | 0.2 | 0.1 | 0.1 |
| 6 | 0.2 | 0.1 | 0.1 |
| Even | 0.6 | 0.3 | 0.3 |
>
> Before reading on, write down: (a) which tables are **impossible** for any die, and (b) whether a table that survives must be **correct** for the die on your desk.

> [!check]- Answer & Why  
> (a) Ana's and Ben's are impossible. Ana's six faces add to 1.2, more than the whole. Ben's add to 1.0 but give face 4 a negative share, which no proportion can have.
>
> (b) No. Cara's table breaks no rule, but nothing here says how your die was built. "Possible" and "correct" are separate tests.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: count some rolls

Here is an illustrative tally of 60 rolls (numbers chosen by hand to keep the arithmetic easy). **Relative frequency** is the count divided by the number of trials.

| Face | Count | Relative frequency |
| --- | --- | --- |
| 1 | 8 | 8/60 ≈ 0.133 |
| 2 | 11 | 11/60 ≈ 0.183 |
| 3 | 9 | 9/60 = 0.150 |
| 4 | 13 | 13/60 ≈ 0.217 |
| 5 | 7 | 7/60 ≈ 0.117 |
| 6 | 12 | 12/60 = 0.200 |
| **Total** | **60** | **1.000** |

Three facts are forced by the way counting works:

1. **No entry is below 0.** A face can appear zero times, but never fewer.
2. **The whole list comes to 1.** Every roll lands in exactly one row, so the counts add to 60, and $60/60 = 1$.
3. **Groups that cannot happen together add.** "Even" occurred $11 + 13 + 12 = 36$ times. No roll is both a 2 and a 4, so no roll was counted twice.

Now add two groups that **can** happen together. "Even" occurred 36 times and "at least 4" occurred $13 + 7 + 12 = 32$ times. Their sum is 68, more than the number of rolls, because the 25 rolls showing 4 or 6 were counted twice. The true count of "even or at least 4" is $68 - 25 = 43$.

#### Concrete: run it yourself

A **dictionary** (the `{...}` below) is a lookup table, here from each face to its tally. The symbol `%` gives the remainder after division, so `roll % 2 == 0` means "the roll is even". This simulated die picks all six faces with equal chance.

```python
import random

random.seed(7)
trials = 1000
counts = {1: 0, 2: 0, 3: 0, 4: 0, 5: 0, 6: 0}
even_count = 0

for i in range(trials):
    roll = random.randint(1, 6)
    counts[roll] = counts[roll] + 1
    if roll % 2 == 0:
        even_count = even_count + 1

for face in counts:
    print(face, counts[face] / trials)

print("lowest count:", min(counts.values()))       # smallest tally
print("all counts added:", sum(counts.values()))   # six tallies added
print("even, counted directly:", even_count)
print("even, added from faces:", counts[2] + counts[4] + counts[6])
```

Change the seed or the number of trials. The frequencies move, but the lowest count is never negative, the counts always add to `trials`, and the two "even" numbers always match.

#### Representational: a strip of length 1

Draw the whole sample space as a strip of length 1. Each face gets a piece, and the piece's length is its probability.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 220" role="img" aria-label="(svg_diagram) Fair table and Cara's table as two strips of length 1" font-family="sans-serif" font-size="14">  
<title>(svg_diagram) Two legal ways to cut a strip of length 1</title>  
<g fill="currentColor">  
<text x="20" y="22">(svg_diagram) Fair table: shaded (even) pieces total 0.5</text>  
<text x="20" y="128">Cara's table: shaded (even) pieces total 0.3</text>  
</g>  
<g stroke="currentColor" fill="none">  
<rect x="20" y="32" width="100" height="40" />  
<rect x="120" y="32" width="100" height="40" fill="`#4a90d9`" fill-opacity="0.4" />  
<rect x="220" y="32" width="100" height="40" />  
<rect x="320" y="32" width="100" height="40" fill="`#4a90d9`" fill-opacity="0.4" />  
<rect x="420" y="32" width="100" height="40" />  
<rect x="520" y="32" width="100" height="40" fill="`#4a90d9`" fill-opacity="0.4" />  
<rect x="20" y="138" width="300" height="40" />  
<rect x="320" y="138" width="60" height="40" fill="`#4a90d9`" fill-opacity="0.4" />  
<rect x="380" y="138" width="60" height="40" />  
<rect x="440" y="138" width="60" height="40" fill="`#4a90d9`" fill-opacity="0.4" />  
<rect x="500" y="138" width="60" height="40" />  
<rect x="560" y="138" width="60" height="40" fill="`#4a90d9`" fill-opacity="0.4" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="70" y="57">face 1</text><text x="170" y="57">2</text><text x="270" y="57">3</text><text x="370" y="57">4</text><text x="470" y="57">5</text><text x="570" y="57">6</text>  
<text x="70" y="90">1/6</text><text x="170" y="90">1/6</text><text x="270" y="90">1/6</text><text x="370" y="90">1/6</text><text x="470" y="90">1/6</text><text x="570" y="90">1/6</text>  
<text x="170" y="163">face 1</text><text x="350" y="163">2</text><text x="410" y="163">3</text><text x="470" y="163">4</text><text x="530" y="163">5</text><text x="590" y="163">6</text>  
<text x="170" y="198">0.5</text><text x="350" y="198">0.1</text><text x="410" y="198">0.1</text><text x="470" y="198">0.1</text><text x="530" y="198">0.1</text><text x="590" y="198">0.1</text>  
</g>  
</svg>

A piece cannot have negative length. The pieces fill the strip exactly. The length of a group of separate pieces is their sum. The two strips are cut differently and obey the same three rules.

#### Abstract: the three axioms

Let $S$ be the sample space (all outcomes, no gaps or overlaps). $P$ is a function, like $f(x)$, whose input is an event and whose output is a number. Two events are **disjoint** (another word for mutually exclusive) if they share no outcome.

| Axiom | Statement | What it forbids |
| --- | --- | --- |
| **1. Non-negativity** | $P(A) \ge 0$ for every event $A$ | Any negative probability |
| **2. Total probability of 1** | $P(S) = 1$ | The whole sample space getting more or less than 1 |
| **3. Additivity over disjoint events** | If $A$ and $B$ are disjoint, $P(A \text{ or } B) = P(A) + P(B)$ | A combined event that disagrees with its separate parts |

The symbol $\ge$ means "greater than or equal to". Axiom 3 extends to any number of events, provided no two of them share an outcome. (The full mathematical version, due to Kolmogorov, also covers endless lists of disjoint events. A die does not need that.)

---

### First-Principles Mechanism & Misconceptions

#### Why these three

Probability is meant to describe proportions of a whole. Relative frequencies obey all three rules at every number of trials, and so does favorable-over-total counting:

- A count of favorable outcomes is never negative.
- All outcomes out of all outcomes is 1.
- Counts of groups with no shared outcome add.

This shows why the axioms are sensible demands. It is not a proof of them, because they are the starting point.

#### Worked example: the three-table audit

| Step | What to do | Why |
| --- | --- | --- |
| 1. Sign | Check every entry is at least 0 | Axiom 1 |
| 2. Total | Add the six faces and require 1 | The faces are disjoint and cover $S$, so Axioms 3 and 2 give a sum of 1 |
| 3. Groups | Compare each combined event with the sum of its faces | Axiom 3 |

| Table | Step 1 | Step 2 | Step 3 (even) | Verdict |
| --- | --- | --- | --- | --- |
| Ana | Passes | $6 \times 0.2 = 1.2$, fails | $0.2+0.2+0.2 = 0.6$, matches | Illegal: total |
| Ben | Face 4 is −0.1, fails | $0.9 - 0.1 + 0.2 = 1.0$, passes | $0.3 - 0.1 + 0.1 = 0.3$, matches | Illegal: negative |
| Cara | Passes | $0.5 + 5 \times 0.1 = 1.0$, passes | $0.1+0.1+0.1 = 0.3$, matches | **Legal** |

Passing one check says nothing about the others, so run all three. Ben's total looks perfect.

> [!question] Faded Example 1: finish the audit  
> A table gives faces 1 to 6 the values 0.15, 0.25, 0.10, 0.20, 0.05, 0.25. It also says $P(\text{at least 5}) = 0.35$.
>
> - Step 1 (sign): every entry is at least 0. Passes.
> - Step 2 (total): the faces add to 1.00. Passes.
> - Step 3 (groups): ______
>
> Is the table legal?

> [!check]- Answer & Why  
> "At least 5" means face 5 or face 6. These are disjoint, so Axiom 3 requires $0.05 + 0.25 = 0.30$. The table says 0.35, so it is **illegal**. Every face value is fine on its own, but the table contradicts itself.

#### Worked derivation: the complement rule

Take any event $A$.

| Step | Statement | Reason |
| --- | --- | --- |
| 1 | $A$ and "not $A$" share no outcome | Definition of complement |
| 2 | "$A$ or not $A$" is all of $S$ | Every outcome is either in $A$ or not |
| 3 | $P(S) = P(A) + P(\text{not } A)$ | Steps 1 and 2, then Axiom 3 |
| 4 | $1 = P(A) + P(\text{not } A)$ | Axiom 2 |
| 5 | $P(\text{not } A) = 1 - P(A)$ | Rearrange |

No step used equally likely faces, so the rule holds for loaded dice too.

**A bonus rule:** rearranging gives $P(A) = 1 - P(\text{not } A)$. Axiom 1 says $P(\text{not } A) \ge 0$, so $P(A) \le 1$ ("at most 1"). The upper limit follows from the three axioms and does not need to be a fourth.

```mermaid
flowchart TD
    A1["Axiom 1: non-negativity"]
    A2["Axiom 2: total of 1"]
    A3["Axiom 3: additivity over disjoint events"]
    C["Complement rule"]
    U["No probability above 1"]
    O["Overlap correction"]
    A2 --> C
    A3 --> C
    C --> U
    A1 --> U
    A3 --> O
```

> [!question] Faded Example 2: rebuild the overlap correction  
> Cut "$A$ or $B$" into three disjoint pieces: **only A**, **both**, **only B**. Fill the blanks.
>
> 1. $P(A \text{ or } B) = P(\text{only } A) + P(\text{both}) + P(\text{only } B)$, by Axiom 3.
> 2. $P(A) = $ ______
> 3. $P(B) = $ ______
> 4. So $P(A) + P(B)$ counts the piece ______ twice.
> 5. Therefore $P(A \text{ or } B) = $ ______

> [!check]- Answer & Why  
> 2. $P(\text{only } A) + P(\text{both})$  
> 3. $P(\text{only } B) + P(\text{both})$  
> 4. "both"  
> 5. $P(A) + P(B) - P(\text{both})$
>
> Additivity applies only to disjoint pieces, so you first cut the overlapping events into pieces that do not overlap. The subtraction removes the second copy of the shared piece.

#### Misconception 1: "The axioms tell me the probability"

> [!question] Predict  
> Using only the three axioms, what is $P(\text{roll a 6})$?

> [!check]- Answer & Why  
> **It cannot be determined.** The axioms allow any value from 0 to 1.
>
> **Refute:** the fair table gives face 6 the value 1/6 and Cara's gives it 0.1. Both pass every check, so the axioms cannot be choosing between them.
>
> **Repair:** the axioms restrict how numbers fit together. The numbers come from something extra, such as an explicit assumption ("the die is symmetric, so all faces are equally likely") or evidence about the physical die.

#### Misconception 2: "A legal table describes reality"

> [!question] Predict  
> A table gives face 6 the value 1 and every other face 0. Is it legal? You then roll your die and get a 2. What has been shown?

> [!check]- Answer & Why  
> **It is legal:** nothing is negative, the total is 1, and groups can be added consistently.
>
> **Refute:** your die just produced a face that the table gives probability 0. For a six-faced die, that one roll is a counterexample to the claim that the table describes it.
>
> **Repair:** ask two separate questions. "Is it legal?" is settled by the axioms. "Is it accurate for this die?" depends on the die.

#### Boundary conditions

| The axioms can | The axioms cannot |
| --- | --- |
| Reject an impossible table | Choose the numbers |
| Prove rules that hold for every legal table | Certify that a legal table matches the world |
| Work with unequal outcomes | Fix a missing or vague sample space |

**Warning about "add it up to 1":** this check applies only to rows with **no gaps and no overlaps**. Rows with overlaps may total more than 1, and an incomplete list may total less.

---

### Contrasting Cases

All cases describe one roll of one die.

| Case | What is listed | Legal? | The feature that decides it |
| --- | --- | --- | --- |
| Fair | Each face 1/6 | Yes | Passes all checks and rests on a symmetry assumption |
| Cara | 0.5, then 0.1 five times | Yes | Unequal values are allowed |
| Certain 6 | Face 6 is 1, others 0 | Yes | Zero and one are allowed values |
| Partial list | Only $P(1) = 1/6$ and $P(2) = 1/6$ | Yes, so far | Total is 1/3 because four faces are not listed |
| Overlapping list | $P(\text{even}) = 0.5$, $P(\text{at least 4}) = 0.5$, $P(\text{1 to 3}) = 0.5$ | Yes (these are the fair-die values) | Total is 1.5 because faces appear in more than one row |
| **Non-example** | Each face 1/6, but $P(\text{even}) = 0.6$ | **No** | Axiom 3 requires 0.5 |

The overlapping list and the non-example both look suspicious. Only the non-example contains a contradiction.

---

### Exit Check (Unassisted Production)

Answer on paper before opening any key.

> [!question] 1. Mechanism recall  
> State the three axioms. For each, explain why counting rolls obeys it.

> [!check]- Answer & Why
>
> - **Non-negativity:** $P(A) \ge 0$. A count cannot be negative.
> - **Total of 1:** $P(S) = 1$. Every trial lands in the sample space, so the count of $S$ equals the number of trials.
> - **Additivity:** for disjoint $A$ and $B$, $P(A \text{ or } B) = P(A) + P(B)$. No trial belongs to both, so adding counts nothing twice.
>
> An answer that leaves out "disjoint" is wrong: with overlap, plain addition counts some trials twice.

> [!question] 2. Discrimination  
> A spinner has sections 1 to 4. Judge each table and name any broken rule.
>
| Table | 1 | 2 | 3 | 4 | Extra row |
| --- | --- | --- | --- | --- | --- |
| W | 0.4 | 0.3 | 0.2 | 0.1 | none |
| X | 0.5 | 0.5 | 0.5 | −0.5 | none |
| Y | 0.25 | 0.25 | 0.25 | 0.20 | none |
| Z | 0.1 | 0.2 | 0.3 | 0.4 | $P(\text{1 or 2}) = 0.4$ |

> [!check]- Answer & Why
>
> - **W is legal:** no negatives and the total is 1.
> - **X is illegal:** it breaks non-negativity, even though the total is 1.
> - **Y is illegal:** the four disjoint sections cover everything but total 0.95.
> - **Z is illegal:** additivity requires $0.1 + 0.2 = 0.3$, not 0.4.

> [!question] 3. Novel transfer  
> A server dashboard reports, for one request: success 0.92, client error 0.05, server error 0.03, timeout 0.02. Each request is exactly one of success, client error or server error. Every timeout is also recorded as a server error.
>
> (a) The four numbers total 1.02. Is an axiom broken? (b) Find $P(\text{server error that is not a timeout})$.

> [!check]- Answer & Why  
> (a) **No.** "Timeout" sits inside "server error", so the four rows overlap. The three rows with no gaps or overlaps give $0.92 + 0.05 + 0.03 = 1.00$.
>
> (b) Server error splits into two disjoint pieces, timeout and not timeout. So $0.03 = 0.02 + x$, giving $x = 0.01$.

> [!question] 4. Challenge a claim  
> A colleague says: "A request has three outcomes, so by the axioms each has probability 1/3." What is wrong?

> [!check]- Answer & Why  
> The axioms require only that the three values are non-negative and total 1. Both (1/3, 1/3, 1/3) and (0.92, 0.05, 0.03) do that. Equal values need a separate assumption that the outcomes are equally likely, and having three names on a list is no reason to assume it.

> [!question] 5. Spiral link: complement rule  
> Without looking back, derive $P(\text{not } A) = 1 - P(A)$. Then use it to find $P(\text{not face 1})$ under Cara's table and check by addition.

> [!check]- Answer & Why  
> $A$ and "not $A$" are disjoint and together make up $S$. Additivity gives $P(S) = P(A) + P(\text{not } A)$. The total-of-1 axiom gives $P(S) = 1$. Rearranging gives the rule.
>
> Cara: $1 - 0.5 = 0.5$. By addition: $0.1 \times 5 = 0.5$.

> [!question] 6. Spiral link: overlap  
> Someone states $P(A) = 0.7$ and $P(B) = 0.6$. Can $A$ and $B$ be disjoint? What is the smallest possible $P(A \text{ and } B)$?

> [!check]- Answer & Why  
> **They cannot be disjoint.** If they were, $P(A \text{ or } B)$ would be 1.3, and no probability exceeds 1.
>
> From $0.7 + 0.6 - P(A \text{ and } B) \le 1$, we get $P(A \text{ and } B) \ge 0.3$. The axioms set this lower limit but do not pick the exact overlap. That needs more information.

---

### Retention Anchors

**Primitives**

- $P(A) \ge 0$
- $P(S) = 1$
- Disjoint $A$, $B$: $P(A \text{ or } B) = P(A) + P(B)$

**Causal edges**

- Disjoint and complete pieces → additivity plus total of 1 → the pieces sum to 1.
- $A$ with "not $A$" → complement rule → with non-negativity, $P(A) \le 1$.
- Overlapping events → cut into disjoint pieces → subtract the overlap once.

**Refuted**

- "The axioms give the numbers." Different legal tables give different numbers.
- "Legal means accurate." Legality is a consistency test, and accuracy depends on the real object.
- "Every list of probabilities totals 1." Only a list with no gaps and no overlaps must.
