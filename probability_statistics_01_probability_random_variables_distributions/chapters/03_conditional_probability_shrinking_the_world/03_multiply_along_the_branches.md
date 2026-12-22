## Multiply Along the Branches

### Advance Organizer

**Goal.** Find the chance that two or more things happen **in sequence**, when the first result can change what is left for the second.

**Use this procedure when** an experiment happens in stages (draw, then draw again) and you can say what the chances are at each stage, given what has already happened.

**Three refreshers**

- **A fraction of a fraction** is a multiplication: $\tfrac{2}{9}$ of $\tfrac{3}{10}$ is $\tfrac{3}{10}\times\tfrac{2}{9}$.
- **A counting tree** shows stages as forks. Multiplying the number of choices at each stage counts the complete routes.
- **Filter, then recount:** $P(B \mid A)$ means "keep only the cases where $A$ happened, then find the share with $B$."

**Words used below**

| Word | Meaning |
| --- | --- |
| Fork | A point where the next stage can go different ways |
| Branch | One of those ways, labelled with its probability |
| Path | A route from the start to an end, one branch per stage |
| Leaf | The end of a path: one complete result |
| Joint event | Two or more things **both** happening, such as "first defective and second defective" |

**The anchor experiment.** A batch has 10 items: 3 defective (D) and 7 good (G). You draw two, one at a time, **without replacement** (the first item is not put back).

> [!question] Entry Prediction  
> Which is the probability that **both** items are defective? Choose, and write one sentence of reasoning.
>
> - (a) $\tfrac{3}{10}\times\tfrac{3}{10}=\tfrac{9}{100}$
> - (b) $\tfrac{3}{10}\times\tfrac{2}{9}=\tfrac{6}{90}$
> - (c) $\tfrac{3}{10}+\tfrac{2}{9}=\tfrac{47}{90}$

> [!check]- Answer & Why  
> **(b).** Every draw has a $\tfrac{3}{10}$ chance of starting with a D. In only some of those cases is the second item also D, and by then the batch holds **2 D out of 9**.
>
> (a) assumes the first D is still in the batch. (c) gives "both" a bigger chance than "the first one is D" ($\tfrac{27}{90}$), which is impossible, because "both" is only a part of "the first one is D".

---

### Conceptual Why + Worked Example

#### Step 1: State the assumption

**Assumption:** at each draw, every item still in the batch is equally likely to be picked.

This is what lets you read a probability straight from the contents: defective items left, over all items left.

#### Step 2: Count before you calculate

Imagine running the experiment 900 times, with results landing exactly in proportion. (900 is chosen so every count is a whole number.)

| First draw | Runs | Left in batch | Second draw D | Second draw G |
| --- | --- | --- | --- | --- |
| D | $\tfrac{3}{10}$ of 900 = 270 | 2 D, 7 G | $\tfrac{2}{9}$ of 270 = **60** | $\tfrac{7}{9}$ of 270 = **210** |
| G | $\tfrac{7}{10}$ of 900 = 630 | 3 D, 6 G | $\tfrac{3}{9}$ of 630 = **210** | $\tfrac{6}{9}$ of 630 = **420** |

Check: $60+210+210+420=900$.

"Both defective" happens in 60 of 900 runs. Those 60 are **a fraction of a fraction**: first keep $\tfrac{3}{10}$ of all runs, then keep $\tfrac{2}{9}$ of what you kept.

$$
\frac{60}{900}=\frac{3}{10}\times\frac{2}{9}=\frac{6}{90}
$$

A second count agrees. There are $10\times 9=90$ ordered pairs of items, and $3\times 2=6$ of them are D then D.

#### Step 3: Draw the tree

Write what is **left in the batch** at each fork before writing any probability.

```mermaid
flowchart LR
    S(["Start<br/>3 D, 7 G"])
    S -->|"3/10"| D1["1st is D<br/>left: 2 D, 7 G"]
    S -->|"7/10"| G1["1st is G<br/>left: 3 D, 6 G"]
    D1 -->|"2/9"| DD["DD = 3/10 × 2/9 = 6/90"]
    D1 -->|"7/9"| DG["DG = 3/10 × 7/9 = 21/90"]
    G1 -->|"3/9"| GD["GD = 7/10 × 3/9 = 21/90"]
    G1 -->|"6/9"| GG["GG = 7/10 × 6/9 = 42/90"]
```

The second-stage labels are **conditional probabilities**. The "2/9" means $P(\text{2nd D}\mid\text{1st D})$: it applies only inside the runs that already went down the D branch.

#### Step 4: See the multiplication as area

The square stands for all runs. Its width is split by the first draw. **Each column is then split separately** by the second draw.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 410" role="img" style="max-width:420px;width:100%;font-family:sans-serif">  
 <title>Path probability as area (svg_diagram)</title>  
 <rect x="0" y="0" width="420" height="410" fill="`#ffffff`" />  
 <text x="210" y="24" text-anchor="middle" font-size="14" fill="`#111111`">Path probability as area (svg_diagram)</text>  
 <rect x="60" y="50" width="90" height="66.7" fill="`#f4a261`" stroke="`#111111`" />  
 <rect x="60" y="116.7" width="90" height="233.3" fill="`#fde8d7`" stroke="`#111111`" />  
 <rect x="150" y="50" width="210" height="100" fill="`#8ecae6`" stroke="`#111111`" />  
 <rect x="150" y="150" width="210" height="200" fill="`#e3f2fa`" stroke="`#111111`" />  
 <text x="105" y="88" text-anchor="middle" font-size="13" fill="`#111111`">DD 6/90</text>  
 <text x="105" y="238" text-anchor="middle" font-size="13" fill="`#111111`">DG 21/90</text>  
 <text x="255" y="105" text-anchor="middle" font-size="13" fill="`#111111`">GD 21/90</text>  
 <text x="255" y="255" text-anchor="middle" font-size="13" fill="`#111111`">GG 42/90</text>  
 <text x="52" y="88" text-anchor="end" font-size="13" fill="`#111111`">2/9</text>  
 <text x="368" y="105" text-anchor="start" font-size="13" fill="`#111111`">3/9</text>  
 <text x="105" y="372" text-anchor="middle" font-size="12" fill="`#111111`">1st D: 3/10</text>  
 <text x="255" y="372" text-anchor="middle" font-size="12" fill="`#111111`">1st G: 7/10</text>  
 <text x="210" y="396" text-anchor="middle" font-size="12" fill="`#111111`">The two cut heights differ: the batch differs.</text>  
</svg>

Each rectangle's area is width × height, which is first-branch probability × second-branch probability.

#### Step 5: Name the rule

You already know $P(B\mid A)=\dfrac{P(A \text{ and } B)}{P(A)}$, for $P(A)>0$. Multiply both sides by $P(A)$:

$$
P(A \text{ and } B)=P(A)\times P(B\mid A)
$$

This is the **multiplication rule** for joint events. On a tree: **multiply along a path**. With more stages, keep multiplying, and each label takes into account everything earlier on that path.

#### Step 6: Add the paths that satisfy the event

One run ends at exactly **one** leaf, so different leaves cannot happen together. Their probabilities can therefore be added.

| Event | Paths | Calculation |
| --- | --- | --- |
| Exactly one defective | DG, GD | $\tfrac{21}{90}+\tfrac{21}{90}=\tfrac{42}{90}\approx 0.467$ |
| At least one defective | DD, DG, GD | $\tfrac{6+21+21}{90}=\tfrac{48}{90}\approx 0.533$ |
| Second item defective | DD, GD | $\tfrac{6}{90}+\tfrac{21}{90}=\tfrac{27}{90}=\tfrac{3}{10}$ |

Look at the last row. **Before** you see the first item, the chance that the second is D is $\tfrac{3}{10}$. **After** you learn the first result, it becomes $\tfrac{2}{9}$ or $\tfrac{3}{9}$. These answer different questions.

#### Step 7: Check the leaves

$$
\frac{6+21+21+42}{90}=\frac{90}{90}=1
$$

#### Step 8: Test it by simulation

`["D"] * 3` makes a list of three D's. `random.sample(batch, 2)` picks two different items from the list, in order.

```python
import random

random.seed(1)
batch = ["D"] * 3 + ["G"] * 7
trials = 100_000
tally = {"DD": 0, "DG": 0, "GD": 0, "GG": 0}

for _ in range(trials):
    first, second = random.sample(batch, 2)
    tally[first + second] += 1

for path, count in tally.items():
    print(path, count / trials)
```

Expect values close to 0.067, 0.233, 0.233 and 0.467, typically within about 0.005. A simulation supports your tree; the counting argument is what justifies it.

---

### Faded Example

A crate holds 8 batteries: **2 dead** (X) and **6 working** (W). You test two without replacement. Find $P(\text{exactly one dead})$.

> [!question] Fill every blank (__)
>
| Path | First branch | Left after first draw | Second branch | Path probability |
| --- | --- | --- | --- | --- |
| XX | $\tfrac{2}{8}$ | 1 X, 6 W | $\tfrac{1}{7}$ | $\tfrac{2}{56}$ |
| XW | $\tfrac{2}{8}$ | 1 X, 6 W | __ | __ |
| WX | __ | __ | __ | __ |
| WW | __ | __ | __ | __ |
>
> Then: which paths give "exactly one dead"? What is its probability? Do the leaves total 1?

> [!check]- Answer & Why
>
| Path | First | Left | Second | Path probability |
| --- | --- | --- | --- | --- |
| XX | $\tfrac{2}{8}$ | 1 X, 6 W | $\tfrac{1}{7}$ | $\tfrac{2}{56}$ |
| XW | $\tfrac{2}{8}$ | 1 X, 6 W | $\tfrac{6}{7}$ | $\tfrac{12}{56}$ |
| WX | $\tfrac{6}{8}$ | 2 X, 5 W | $\tfrac{2}{7}$ | $\tfrac{12}{56}$ |
| WW | $\tfrac{6}{8}$ | 2 X, 5 W | $\tfrac{5}{7}$ | $\tfrac{30}{56}$ |
>
> Exactly one dead = XW or WX: $\tfrac{24}{56}=\tfrac{3}{7}\approx 0.429$.
>
> Leaves: $\tfrac{2+12+12+30}{56}=1$.
>
> **Why:** the second fork has 7 in the denominator because one battery has left the crate. Which count in the numerator drops depends on which kind left.

---

### Boundary Conditions & Failure Modes

#### Trap 1: Copying the first-stage labels

If you write $\tfrac{3}{10}$ and $\tfrac{7}{10}$ on every second fork of the anchor tree, the leaves are:

$$
\frac{9+21+21+49}{100}=1
$$

**The wrong tree still totals 1.** The leaf check catches missing branches, many arithmetic slips and forks that do not add to 1. It does **not** prove that the labels describe the experiment. Check the "left in batch" count at every fork.

The first-stage labels **do** repeat if you return the item and remix before the second draw. The batch is restored, so then $P(\text{DD})=\tfrac{9}{100}$. The labels follow the contents.

#### Trap 2: Adding along a path

For GG, adding gives $\tfrac{7}{10}+\tfrac{6}{9}\approx 1.37$. A probability cannot exceed 1. "And then" keeps a part of a part, so **multiply along**. Separate leaves are separate ways to succeed, so **add across**.

#### Trap 3: Treating a branch label as the whole path

$\tfrac{2}{9}$ is **not** $P(\text{DD})$. It skips the fact that you first had to draw a D. This is the same kind of slip as ignoring a base rate: the first share has been dropped.

#### Trap 4: Reading a label backwards

A second-stage label gives $P(\text{second}\mid\text{first})$. It does not automatically give $P(\text{first}\mid\text{second})$.

- Forward, from the branch: $P(\text{2nd G}\mid\text{1st D})=\tfrac{7}{9}$
- Backward, filtering leaves: $P(\text{1st D}\mid\text{2nd G})=\dfrac{P(\text{DG})}{P(\text{DG})+P(\text{GG})}=\dfrac{21}{63}=\dfrac{3}{9}$

Same two results, different reference group, different answer.

#### When the model breaks

| Situation | What to do |
| --- | --- |
| Items are not equally likely to be picked (defects sit on top and you grab from the top) | Contents alone no longer give the labels. You need information about how items are picked. |
| A branch becomes impossible (only 1 D, already drawn) | Label it 0 or remove it. The fork must still total 1. |
| You do not know how the first result affects the second stage | Do not guess the second labels. State what is missing. |

---

### Exit Check (Unassisted Problem & Transfer)

Close the worked example before you start.

> [!question] Problem 1: Unassisted  
> A box holds 12 light bulbs: 4 faulty (F) and 8 sound (S). Two are drawn without replacement, each remaining bulb equally likely.
>
> 1. Draw the tree. Label all six branches.
> 2. Find all four path probabilities and check their total.
> 3. Find $P(\text{exactly one faulty})$.
> 4. Find $P(\text{2nd faulty}\mid\text{1st sound})$ and $P(\text{1st sound}\mid\text{2nd faulty})$. Explain why they differ.

> [!check]- Answer & Why  
> **Branches.** First: F $\tfrac{4}{12}$, S $\tfrac{8}{12}$. After F: F $\tfrac{3}{11}$, S $\tfrac{8}{11}$. After S: F $\tfrac{4}{11}$, S $\tfrac{7}{11}$.
>
> **Paths.** FF $\tfrac{12}{132}$, FS $\tfrac{32}{132}$, SF $\tfrac{32}{132}$, SS $\tfrac{56}{132}$. Total $\tfrac{132}{132}=1$.
>
> **Exactly one faulty.** $\tfrac{64}{132}=\tfrac{16}{33}\approx 0.485$. Two different paths qualify, so add them.
>
> **Forward.** $P(\text{2nd F}\mid\text{1st S})=\tfrac{4}{11}$, read from the branch: 11 bulbs remain and 4 are faulty.
>
> **Backward.** Keep only the leaves with 2nd F (FF and SF, total $\tfrac{44}{132}$), then take the SF share: $\tfrac{32}{44}=\tfrac{8}{11}$.
>
> **Why they differ.** The first restricts to "1st was sound" and asks about the second. The other restricts to "2nd was faulty" and asks about the first.

> [!question] Problem 2: Transfer  
> You have 4 keys and exactly 1 opens a door. You try them one at a time in random order, setting each failed key aside. You **stop as soon as the door opens**.
>
> 1. Draw the tree. Notice where paths end.
> 2. Find the probability that the door first opens on the 3rd try.
> 3. Find every leaf probability and check the total.
> 4. A forgetful person puts each failed key back and remixes. Now find the probability of first success on the 3rd try.

> [!check]- Answer & Why  
> **Tree.** Each fork has "opens" and "fails". An "opens" branch ends at once, so paths have different lengths.
>
> **3rd try.** Fail, fail, open: $\tfrac{3}{4}\times\tfrac{2}{3}\times\tfrac{1}{2}=\tfrac14$. One key leaves the unknown group after each failure.
>
> **All leaves.**
>
| Opens on try | Calculation | Probability |
| --- | --- | --- |
| 1 | $\tfrac14$ | $\tfrac14$ |
| 2 | $\tfrac34\times\tfrac13$ | $\tfrac14$ |
| 3 | $\tfrac34\times\tfrac23\times\tfrac12$ | $\tfrac14$ |
| 4 | $\tfrac34\times\tfrac23\times\tfrac12\times 1$ | $\tfrac14$ |
>
> Total: 1.
>
> **Forgetful version.** $\tfrac34\times\tfrac34\times\tfrac14=\tfrac{9}{64}\approx 0.141$. All 4 keys are back before each try, so the labels repeat. (This tree can go on past 4 tries.)

---

### Retention Anchors

**Decision triggers**

- "Then", "followed by", "both", "all of them" → follow one path and **multiply**.
- "Exactly one", "either order", "in any of these ways" → find every matching leaf and **add**.
- "Without replacement" → update the contents before labelling the next fork.

**Invariants**

- The branches leaving any one fork total 1.
- All leaves total 1.
- A path probability is never larger than any branch probability on it.

**Error traps**

| Trap | Self-check question |
| --- | --- |
| Copied labels | "What is left **now**?" |
| Added along a path | "Is this one run passing through both stages?" |
| Quoted a branch as a joint probability | "Did I include how I reached this fork?" |
| Reversed the condition | "Which group am I restricted to?" |

**One line to keep:** update the batch, multiply along, add across, check the total.
