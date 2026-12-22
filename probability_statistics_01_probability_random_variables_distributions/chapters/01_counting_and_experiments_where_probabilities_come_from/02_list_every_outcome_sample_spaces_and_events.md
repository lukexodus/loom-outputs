## List Every Outcome: Sample Spaces and Events

### Advance Organizer

In the last unit you flipped and rolled many times and watched relative frequencies settle. Before you can explain *why* they settle where they do, you need to say exactly **what can happen** in one trial.

| Step | Question it answers |
| --- | --- |
| Long-run frequency (last unit) | How often did it happen? |
| **Outcomes and events (this unit)** | **What can happen, and which results count?** |
| Counting (next unit) | How do those results turn into a number for the chance? |

Two refreshers:

- **Long-run frequency:** relative frequency is (number of times something happened) ÷ (number of trials), and it tends to settle as trials accumulate.
- **Sets as filters:** OR keeps members that pass either test (union, $\cup$), AND keeps members that pass both (intersection, $\cap$), and NOT keeps the members of the declared universe that fail the test (complement).

A **die** (plural: dice) is a cube with faces numbered 1 to 6. Unless stated otherwise, the two dice here are one red and one blue, so you can tell them apart.

> [!question] Entry Prediction  
> You roll the red die and the blue die together, add the faces, and repeat this 36,000 times. The possible sums are 2, 3, …, 12.
>
> 1. Will sum 2 and sum 7 show up about equally often?
> 2. If you write down both faces each time, how many different results could you write?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. No. Sum 7 shows up far more often than sum 2. Only one combination of faces gives 2 (red 1, blue 1), while several different combinations give 7.
> 2. 36 different results: for each of the 6 red faces there are 6 blue faces.
>
> If you guessed "equal" or "11 results", keep that guess in mind. It is tested below.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: what did you write down?

Roll once. The red die shows 3 and the blue die shows 4. You could record this as:

- "red 3, blue 4", written $(3, 4)$
- "the sum is 7"
- "the sum is odd"

All three are true. They differ in **how much detail** they keep. Before you start, you choose one level of detail.

An **outcome** is one complete result of a trial, recorded at the level of detail you chose. Each trial produces exactly one outcome.

#### Representational: the 6×6 grid

Choose the most detailed record, (red, blue). Every **cell** below is one outcome. The cell's name is its (row, column) pair. The number printed inside is only that pair's sum. The sums equal to 7 are circled.

| red (row) / blue (column) | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| **1** | 2 | 3 | 4 | 5 | 6 | ⑦ |
| **2** | 3 | 4 | 5 | 6 | ⑦ | 8 |
| **3** | 4 | 5 | 6 | ⑦ | 8 | 9 |
| **4** | 5 | 6 | ⑦ | 8 | 9 | 10 |
| **5** | 6 | ⑦ | 8 | 9 | 10 | 11 |
| **6** | ⑦ | 8 | 9 | 10 | 11 | 12 |

Check two things about the grid:

- **No gaps:** whatever the dice show, there is a cell for it.
- **No overlaps:** no roll belongs to two cells. A roll of red 2, blue 5 is in row 2, column 5, and nowhere else. The cell $(5, 2)$ is a different result: red 5, blue 2.

A complete list of outcomes with no gaps and no overlaps is a **sample space**. We call it $S$.

The circled cells form a collection:

$$
A = \{(1,6),\ (2,5),\ (3,4),\ (4,3),\ (5,2),\ (6,1)\}
$$

This is the **event** "the sum is 7". An event is a set of outcomes taken from the sample space. On a given trial, the event **happens** if the outcome you got is one of its members. Rolling $(3,4)$ makes $A$ happen. Rolling $(3,5)$ does not.

#### The same idea in code

An event is a filter run over the sample space.

```python
S = []                          # sample space: one entry per grid cell
for red in range(1, 7):         # red = 1, 2, 3, 4, 5, 6
    for blue in range(1, 7):    # blue = 1, 2, 3, 4, 5, 6
        S.append((red, blue))

A = []                          # the event "sum is 7"
for outcome in S:
    red, blue = outcome
    if red + blue == 7:         # the filter: does this outcome count?
        A.append(outcome)

print(len(S))
print(len(A))
print(A)
```

Output:

```text
36
6
[(1, 6), (2, 5), (3, 4), (4, 3), (5, 2), (6, 1)]
```

#### Abstract: the invariant rule

> **Sample space $S$:** every possible result of one trial matches **exactly one** member of $S$.  
> "At least one" means no gaps. "At most one" means no overlaps.
>
> **Event $A$:** a set whose members all belong to $S$.
>
> **$A$ happens** on a trial exactly when that trial's outcome $o$ is in $A$, written $o \in A$.

```mermaid
flowchart LR
    S["Sample space S<br/>every result has exactly one place"] -->|supplies the possible values| O["Outcome o<br/>e.g. (3, 4)"]
    T["Run one trial"] -->|produces exactly one| O
    A["Event A<br/>a chosen set of members of S"] --> Q{"Is o in A?"}
    O --> Q
    Q -->|yes| Y["A happened"]
    Q -->|no| N["A did not happen"]
```

---

### Worked Example: a penny and a nickel

**Task:** flip a penny and a nickel once. Build a sample space, then mark "exactly one head" and "at least one head". H means heads and T means tails.

**Step 1. Say what one trial is.** One trial is one flip of *both* coins. *Why:* if the trial is vague, you cannot tell what a complete result looks like.

**Step 2. Choose what to record.** Record (penny, nickel). *Why:* this keeps enough detail to answer questions about either coin separately.

**Step 3. List the outcomes.**

$$
S = \{HH,\ HT,\ TH,\ TT\}
$$

**Step 4. Test for gaps and overlaps.** The penny is H or T. In each case the nickel is H or T. All those cases appear, and each appears once. *Why:* an event can only be marked correctly if every result has one definite place.

**Step 5. Turn the words into a yes/no test and apply it to every outcome.**

| Outcome | Number of heads | Exactly one head? | At least one head (1 or more)? |
| --- | --- | --- | --- |
| HH | 2 | no | **yes** |
| HT | 1 | **yes** | **yes** |
| TH | 1 | **yes** | **yes** |
| TT | 0 | no | no |

*Why test every outcome:* picking from memory is how members get missed.

**Step 6. Collect the "yes" outcomes.** "Exactly one head" is $\{HT, TH\}$. "At least one head" is $\{HH, HT, TH\}$.

### Faded Example: two four-sided dice

A **four-sided die** has faces 1 to 4. You roll a green one and a white one.

- **Step 1 (done):** one trial is one roll of both dice.
- **Step 2 (done):** record (green, white).
- **Step 3 (done):** the sample space is this grid. Copy it and write each sum in its cell.

| green (row) / white (column) | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| **1** |  |  |  |  |
| **2** |  |  |  |  |
| **3** |  |  |  |  |
| **4** |  |  |  |  |

> [!question] Your Step 4  
> Where does "green 4, white 1" go? Could it also go somewhere else? What does your answer tell you about overlaps?

> [!check]- Answer & Why  
> It goes in row 4, column 1, and nowhere else, because a roll has one green value and one white value. So no roll is in two cells. Row 1, column 4 is a different roll: green 1, white 4.

> [!question] Your Steps 5 and 6  
> Mark these events and count their outcomes:
>
> 1. $B$: the sum is at least 6.
> 2. $B$ AND the two dice match.
> 3. NOT $B$.

> [!check]- Answer & Why
>
> 1. $B = \{(2,4), (3,3), (4,2), (3,4), (4,3), (4,4)\}$: **6** outcomes. "At least 6" includes 6 itself, so sums 6, 7 and 8 all pass.
> 2. $\{(3,3), (4,4)\}$: **2** outcomes. AND keeps only members of $B$ that also pass the matching test.
> 3. The other **10** cells, with sums 2 to 5. NOT is taken inside the sample space of 16 cells.

---

### First-Principles Mechanism & Misconceptions

#### Why "exactly one" matters

Roll one die and try to use the list {"even", "greater than 3"}.

| Face rolled | "even"? | "greater than 3"? | Places it matches | Problem |
| --- | --- | --- | --- | --- |
| 1 | no | no | 0 | gap |
| 2 | yes | no | 1 | none |
| 3 | no | no | 0 | gap |
| 4 | yes | yes | 2 | overlap |
| 5 | no | yes | 1 | none |
| 6 | yes | yes | 2 | overlap |

The damage shows up when you tally. A gap means a trial happens and **nothing** gets a tally mark. An overlap means one trial gets **two** marks. In a proper sample space, each trial adds exactly one mark, so the tallies add up to the number of trials.

Note where the rule applies. **Outcomes** in a sample space must not overlap. **Events** may overlap freely: "even" and "greater than 3" are both fine events, and rolling a 4 makes both happen.

#### Misconception 1: "Each sum from 2 to 12 is equally likely"

**Predict.** The tempting argument: "There are 11 sums, so no sum has an advantage." Under that claim, what should the tallies for 2 and 7 look like?

**Refute.** They should be close to each other. Run the experiment:

```python
import random

random.seed(7)                      # makes your run repeatable
tally = {}
for total in range(2, 13):          # sums 2 to 12
    tally[total] = 0

for trial in range(36000):
    red = random.randint(1, 6)      # pseudo-random face, 1 to 6
    blue = random.randint(1, 6)
    tally[red + blue] += 1

for total in tally:
    print(total, tally[total])
```

The count beside 7 comes out **more than five times** the count beside 2. The claim of equal sums fails.

**Repair.** The list $\{2, 3, \dots, 12\}$ *is* a valid sample space: every roll has exactly one sum. The mistake is assuming that 11 entries on a list must behave alike. A list tells you what can happen, not how often.

The grid shows that the sums are built differently:

| Sum | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Grid cells in that event | 1 | 2 | 3 | 4 | 5 | 6 | 5 | 4 | 3 | 2 | 1 |

Turning cell counts into chances needs one more assumption about the cells, which the next unit states.

#### Misconception 2: "An event is a single outcome"

**Predict.** If this were true, how many outcomes would "the sum is 7" contain?

**Refute.** It would contain one. But $(1,6)$ and $(4,3)$ are different outcomes, and **both** make "the sum is 7" happen. The event has six members.

**Repair.** An event is a **set**, and a set can have any number of members from $S$:

| Event | Number of outcomes |
| --- | --- |
| "red 3 and blue 4" | 1 |
| "the sum is 7" | 6 |
| "the sum is 13" | 0: the empty set, which never happens |
| "the sum is at most 12" | 36: all of $S$, which always happens |

#### Boundary conditions: when the model works

- **It works** when you can state what one trial is and give every possible result exactly one place.
- **It breaks** if something possible is missing. A die that lands tilted against a book has no cell. Decide the rule in advance, for example: "a tilted die does not count, roll again."
- **It breaks** if listed outcomes overlap, such as "3 or less" and "3 or more".
- **It is too coarse** if you cannot decide whether an event happened from the outcome alone:

| Sample space for two dice | Can you mark "sum is 7"? | Can you mark "red shows 3"? |
| --- | --- | --- |
| 36 (red, blue) pairs | yes | yes |
| 11 sums | yes | **no**: knowing the sum is 7 does not tell you the red face |
| {even sum, odd sum} | **no** | **no** |

All three are sample spaces. Pick one detailed enough for every question you plan to ask.

---

### Contrasting Cases

One trial: roll one die.

| Proposed list | No gaps? | No overlaps? | Verdict | Can it express "roll a 6"? |
| --- | --- | --- | --- | --- |
| {1, 2, 3, 4, 5, 6} | yes | yes | sample space | yes |
| {even, odd} | yes | yes | sample space, coarser | no |
| {1, 2, 3, 4, 5} | **no** (6 is missing) | yes | **not** a sample space | no |
| {even, greater than 3} | **no** (1, 3) | **no** (4, 6) | **not** a sample space | no |

The first two rows show that one trial can have **more than one correct sample space**. The last two show the two ways a list can fail.

---

### Exit Check (Unassisted Production)

Answer on paper before opening any key.

> [!question] 1. Mechanism recall  
> State the two conditions a sample space must meet. For each, say what goes wrong with a tally when it fails.

> [!check]- Answer & Why
>
> - **No gaps:** every possible result has a place. With a gap, some trial gets no tally mark, so tallies add to less than the number of trials.
> - **No overlaps:** no result has two places. With an overlap, some trial gets two marks.
>
> Together: each trial gets exactly one mark. Matching totals alone does not prove the list is good, because missed and doubled marks can cancel out.

> [!question] 2. Discrimination  
> One whole number from 1 to 10 is drawn. Which lists are sample spaces?  
> (a) {below 5, above 5}  
> (b) {5 or less, 5 or more}  
> (c) {below 5, exactly 5, above 5}  
> (d) {even, odd}
>
> Then decide: can (c) express the event "the number is 8"?

> [!check]- Answer & Why
>
> - (a) No. The number 5 has no place (gap).
> - (b) No. The number 5 has two places (overlap).
> - (c) Yes. Every number has exactly one place.
> - (d) Yes. Every number is one or the other, never both.
>
> (c) cannot express "the number is 8": "above 5" does not tell you whether you drew 6, 7, 8, 9 or 10.

> [!question] 3. Novel transfer  
> Ana and Ben play one round of rock-paper-scissors. Rock beats scissors, scissors beats paper, paper beats rock, and matching choices tie.  
> Build a sample space that records both choices. Then list the outcomes in:  
> (a) "Ana wins"  
> (b) "Ana does not win"  
> (c) "Ana throws rock AND Ana wins"

> [!check]- Answer & Why  
> Write each outcome as (Ana, Ben), with R, P, S:
>
| Ana / Ben | R | P | S |
| --- | --- | --- | --- |
| **R** | tie | Ben wins | Ana wins |
| **P** | Ana wins | tie | Ben wins |
| **S** | Ben wins | Ana wins | tie |
>
> The nine cells are the sample space. The words inside describe each cell.
>
> - (a) $\{(R,S), (P,R), (S,P)\}$
> - (b) The other six cells: three ties **and** three Ben wins. "Does not win" is not the same as "loses".
> - (c) $\{(R,S)\}$. This event happens to have one member, and it is still a set.

> [!question] 4. Spiral link: sets as filters  
> On the two-dice grid, let $A$ = "sum is 7" and $B$ = "red shows 3". Without looking back at the code, describe and count:  
> (a) $A \cap B$  
> (b) $A \cup B$  
> (c) NOT $A$  
> (d) "sum is 7 AND sum is 8"

> [!check]- Answer & Why
>
> - (a) Only $(3,4)$: **1** outcome. It is in row 3 and also circled.
> - (b) The whole of row 3 plus the circled cells: **11** outcomes. The cell $(3,4)$ passes both tests but is one member of the set, so you mark it once.
> - (c) Every uncircled cell: **30** outcomes.
> - (d) **0** outcomes. One roll has one sum, so no cell passes both tests. The empty set is still an event.

**Exit gate:** you are ready to move on when you can do questions 3 and 4 without looking back, and can explain why a list of 11 sums is a valid sample space without making the sums equally likely.

---

### Retention Anchors

**Primitives**

- **Outcome:** one complete result of one trial, at your chosen level of detail.
- **Sample space:** all the outcomes, with no gaps and no overlaps.
- **Event:** a set of outcomes. It happens when the trial's outcome is a member.

**Causal edges**

- Choice of detail → which outcomes exist → which events you can express.
- Gap → a trial with no place. Overlap → a trial counted twice.
- Events are sets → AND, OR and NOT apply to them directly.

**Refuted**

- "Eleven sums, so they are equally likely." A list of outcomes does not say how often each occurs.
- "An event is one outcome." It can hold none, one, many or all of them.

**Mental picture:** the 6×6 grid with a diagonal line of circled 7s. Each cell is an outcome, the whole grid is the sample space, and any set of circles you draw is an event.
