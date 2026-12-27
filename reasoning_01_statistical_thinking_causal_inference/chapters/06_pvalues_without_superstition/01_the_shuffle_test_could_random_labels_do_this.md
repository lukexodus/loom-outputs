## The Shuffle Test: Could Random Labels Do This?

### Advance Organizer

**Goal.** A report says "Group A did better than Group B." You will learn to check, by hand, how easily **luck in who got which label** could produce a gap that big.

**When the procedure applies.** You have two groups, one result for each person or thing, and a gap between the groups.

All studies and numbers in this unit are invented for teaching.

**What you need first**

- **Deal Again (ch05.it01):** dealing again from the same deck gives different results, even though the deck has not changed.
- **Chance as long-run counting (ch00.it06):** a chance is the share of times something happens over many repeats.

**The path**

1. **The "nothing is going on" story.** We need this first, because a shuffle needs a rule for what stays fixed and what moves.
2. **The shuffle test.** This acts out that story with cards.
3. **The p-value.** This is a share counted from those shuffles.

> [!question] Prerequisite Check  
> A deck has 10 cards, 3 of them red. You shuffle and draw one card, over and over. What share of draws will be red in the long run? If you deal 5 cards twice, must you get the same number of reds?

> [!check]- Answer & Why  
> About $3/10$ of draws will be red, because 3 of the 10 equally likely cards are red. Two deals of 5 need not match: the deck stays fixed, but which cards land in your hand changes. That second idea drives this whole unit.

### Entry Prediction

Six students take a quiz. Three used flashcards and three reread their notes.

| Group | Scores | Total |
| --- | --- | --- |
| Flashcards | 9, 8, 6 | 23 |
| Reread | 7, 5, 4 | 16 |

> [!question] Entry Prediction  
> Suppose the study method made **no difference at all**. You split these same six scores into two groups of three. Can the two totals come out equal?

> [!check]- Answer & Why  
> No. The six scores add to 39, which is an odd number, so it cannot split into two equal whole-number totals. **Some gap appears even when the label does nothing.** So "there is a gap" tells you very little. The useful question is how often a gap *this big* appears.

### Conceptual Why + Worked Example

#### Step 0: the story to test

Start by supposing the boring explanation is true:

> Each student would have scored exactly the same with either study method.

This is the **"nothing is going on" story**. Its short name is the **null** (null means "nothing").

The null is something we *assume* in order to see what follows. We have not observed it. As you learned earlier, one student's individual effect is never directly seen.

#### Why shuffling acts out the null

If the null is true, each score belongs to the **student**, and the label is just a sticker. The sticker "flashcards" could have landed on any three students, and their scores would not change.

So we write each score on a card, shuffle, and deal three cards to "flashcards" and three to "reread." Each deal is one result that luck in labeling could have produced. This is the **shuffle test**.

It is *Deal Again* with one twist: the deck is your own data, and what gets re-dealt is the labels.

```mermaid
flowchart TD
    A["Real data: record the real gap"] --> B["Assume the null: each result stays with its owner"]
    B --> C["Shuffle the labels and keep the same group sizes"]
    C --> D["Record the gap for this deal"]
    D --> E{"All deals listed, or enough shuffles?"}
    E -- "No" --> C
    E -- "Yes" --> F["p = share of gaps at least as extreme as the real gap"]
```

> [!question] Checkpoint: write a null  
> Five plants got a new fertilizer and five did not. The fertilized plants grew taller. State the null, and say what you would write on the cards.

> [!check]- Answer & Why  
> Null: each plant would have reached the same height with or without the fertilizer. Write each plant's **height** on a card. The heights stay fixed, and only the labels "fertilizer" and "none" get re-dealt. If you changed the heights, you would no longer be acting out "the label does nothing."

#### Step 1: record the real gap

The real gap is $23 - 16 = 7$ total points.

*Why totals are fine here:* both groups have 3 students, so a bigger gap in totals always means a bigger gap in averages.

#### Step 2: deal every possible way

With six cards we can list everything. There are 20 ways to choose which three get "flashcards." They form 10 pairs of groups, and each pair counts twice because either side could get the flashcard label.

| One group | Other group | Gap in totals | Deals |
| --- | --- | --- | --- |
| 9, 8, 7 | 6, 5, 4 | **9** | 2 |
| 9, 8, 6 | 7, 5, 4 | **7** (the real one) | 2 |
| 9, 8, 5 | 7, 6, 4 | 5 | 2 |
| 9, 7, 6 | 8, 5, 4 | 5 | 2 |
| 9, 8, 4 | 7, 6, 5 | 3 | 2 |
| 9, 7, 5 | 8, 6, 4 | 3 | 2 |
| 9, 5, 4 | 8, 7, 6 | 3 | 2 |
| 9, 7, 4 | 8, 6, 5 | 1 | 2 |
| 9, 6, 5 | 8, 7, 4 | 1 | 2 |
| 9, 6, 4 | 8, 7, 5 | 1 | 2 |

#### Step 3: see the pile

**Figure (svg_diagram): all 20 deals, one dot each**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 175" width="100%" role="img" aria-label="Dot plot of the flashcard total minus the reread total for all 20 deals. Four dots sit at gaps of minus 9, minus 7, plus 7 and plus 9.">  
<title>(svg_diagram) All 20 deals of the six score cards</title>  
<line x1="18" y1="125" x2="502" y2="125" stroke="#888" stroke-width="2" />  
<g fill="`#d9730d`"><circle cx="40" cy="110" r="10" /><circle cx="88" cy="110" r="10" /><circle cx="424" cy="110" r="10" /><circle cx="472" cy="110" r="10" /></g>  
<g fill="none" stroke="#888" stroke-width="2"><circle cx="136" cy="110" r="10" /><circle cx="136" cy="86" r="10" /><circle cx="184" cy="110" r="10" /><circle cx="184" cy="86" r="10" /><circle cx="184" cy="62" r="10" /><circle cx="232" cy="110" r="10" /><circle cx="232" cy="86" r="10" /><circle cx="232" cy="62" r="10" /><circle cx="280" cy="110" r="10" /><circle cx="280" cy="86" r="10" /><circle cx="280" cy="62" r="10" /><circle cx="328" cy="110" r="10" /><circle cx="328" cy="86" r="10" /><circle cx="328" cy="62" r="10" /><circle cx="376" cy="110" r="10" /><circle cx="376" cy="86" r="10" /></g>  
<g fill="#888" font-size="14" text-anchor="middle"><text x="40" y="143">-9</text><text x="88" y="143">-7</text><text x="136" y="143">-5</text><text x="184" y="143">-3</text><text x="232" y="143">-1</text><text x="280" y="143">+1</text><text x="328" y="143">+3</text><text x="376" y="143">+5</text><text x="424" y="143">+7</text><text x="472" y="143">+9</text><text x="260" y="166">Flashcard total minus reread total (filled = 7 or more either way)</text></g>  
</svg>

#### Step 4: count the deals at least as extreme

**At least as extreme** means a gap as big as the real one, or bigger. Here that is 7 or 9.

In this unit we count **both directions** unless a question says otherwise: a 7-point lead for rereading is just as lopsided as a 7-point lead for flashcards. That gives the 4 filled dots.

#### Step 5: turn the count into a share

$$
p = \frac{\text{deals with a gap at least as extreme as the real one}}{\text{all deals}} = \frac{4}{20} = 0.20
$$

This share is the **p-value**.

**Correct reading:** *If the method made no difference to anyone, random labels would produce a gap of 7 or more in 20% of deals.*

So luck in labeling makes a gap like this fairly often. These data do not separate "flashcards help" from "luck of the deal" very well.

**With bigger groups**, listing every deal is impractical. A computer shuffles many times, say 1,000, and you use the share among those shuffles. That share is an estimate of the all-deals share, so it wiggles a little from run to run.

#### What p is NOT

Two tempting readings are both wrong:

- ✗ "There is a 20% chance this result was due to chance."
- ✗ "There is a 20% chance flashcards do nothing."

We **assumed** "flashcards do nothing" before dealing a single card. A number calculated inside that assumption cannot also tell you how likely the assumption is.

This is the **flipped conditional** you met earlier:

| Question | Does the shuffle answer it? |
| --- | --- |
| Of worlds where nothing is going on, what share give a gap this big? | **Yes.** This is p. |
| Of gaps this big, what share come from worlds where nothing is going on? | **No.** |

#### Proof with two coin drawers

You flip a coin 10 times and get 9 or more of the same side. For a fair coin, this happens in 22 of 1,024 equally likely flip sequences, so $p \approx 0.02$.

- **Drawer A holds only fair coins.** Any coin that gave this result is fair. The chance that nothing odd is going on is **100%**.
- **Drawer B holds only two-headed coins.** A coin from it gives 10 heads every time. The chance that it is fair is **0%**.

The result can be 10 heads in both cases, with the same p-value, yet the chance that the coin is fair is completely different. That chance depends on what was in the drawer (the **base rate**), and the p-value never looks in the drawer.

> [!question] Checkpoint  
> A study reports $p = 0.03$. Rewrite "there is only a 3% chance the treatment does nothing" so that it is correct.

> [!check]- Answer & Why  
> "**If** the treatment did nothing, a gap at least this large would turn up about 3% of the time through luck in the labels." The condition "if the treatment did nothing" has to come first, because the 3% is a share of *those* deals. It is not a share of treatments that do nothing.

### Faded Example

Eight seeds are tested. Four were soaked first and four were planted dry.

| Group | Sprouted | Did not sprout |
| --- | --- | --- |
| Soaked | 4 | 0 |
| Dry | 1 | 3 |

Write **1** on a card for "sprouted" and **0** for "did not." That gives five 1-cards and three 0-cards. There are 70 ways to deal four of the eight cards to "soaked."

> [!question] Fill the missing steps
>
> 1. State the null.
> 2. Fill in the gap sizes.
>
| Sprouted, soaked | Sprouted, dry | Gap size | Deals (of 70) |
| --- | --- | --- | --- |
| 4 | 1 | 3 | 5 |
| 3 | 2 | ___ | 30 |
| 2 | 3 | ___ | 30 |
| 1 | 4 | ___ | 5 |
>
> 3. Which rows are at least as extreme as the real result?
> 4. Calculate p.
> 5. Write the one-sentence reading.

> [!check]- Answer & Why
>
> 1. Each seed would have sprouted, or not, the same way whether soaked or dry.
> 2. The gaps are 1, 1 and 3. Gap size ignores which group is ahead.
> 3. The first and last rows, both with a gap of 3. The last row favors dry planting, but it is just as lopsided.
> 4. $p = (5 + 5)/70 = 10/70 \approx 0.14$. Using only the first row gives $5/70$, which drops one direction.
> 5. If soaking made no difference to any seed, random labels would give a gap of 3 or more sprouts in about 14% of deals.
>
> Notice that "4 out of 4 against 1 out of 4" looks dramatic, yet luck produces a gap that size about 1 time in 7.

### Boundary Conditions & Failure Modes

The shuffle test answers **one** question: could random labels easily do this? It does not say *why* the real groups differ.

Suppose app users **choose** whether to turn reminders on, and those users finish more lessons.

```mermaid
flowchart LR
    M["Motivation"] --> R["Turns reminders on"]
    M --> L["Finishes more lessons"]
    R -. "Claimed effect: p alone cannot show it" .-> L
```

A tiny p here says the link is hard to explain by label luck. Motivation, a **confounder**, could still create the whole link. Correlation is not causation, however small p is.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Confounding or self-selection | The real labels were not handed out by luck | Draw the causal diagram, and compare within slices |
| Huge but biased sample | More data shrinks luck wiggle, but **not bias** | Ask how people got into each group |
| Dropouts or filtered data | Shuffling reuses the same filtered cards | Ask who is missing |
| Linked cards, such as whole classes given one method | Shuffling students pretends each got a label separately | Shuffle class labels, the unit that was labeled |
| Same person measured under both labels | Shuffling across people breaks the pairs | Swap labels only within each person |
| Very small groups | Even a clean split may not give a small p | Do not read a large p as "no effect" |
| Helps some and harms others | The average gap can cancel out | Do not read a large p as "affects nobody" |

For the small-group row: with scores 9, 8, 7 against 6, 5, 4, the groups do not overlap at all, yet $p = 2/20 = 0.10$. Six distinct scores split 3 and 3 cannot give anything lower when both directions count.

Many reports calculate p-values with formulas instead of shuffles. Read them the same way: *assuming the null, how often would a result at least this extreme appear?* Each formula also brings assumptions of its own.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A shop shows a new "Buy" button to 200 visitors and the old one to 200 others. With the new button, 38 bought. With the old one, 26 bought. The labels are shuffled 1,000 times:
>
| Gap in buyers (new minus old) | Shuffles |
| --- | --- |
| −12 or lower | 68 |
| −10 or −8 | 101 |
| −6 to +6 | 663 |
| +8 or +10 | 102 |
| +12 or higher | 66 |
>
> State the null, find p, and reply to a manager who says, "So there is about a 13% chance the new button does nothing."

> [!check]- Answer & Why  
> **Null:** each visitor would have bought, or not, the same way with either button.
>
> **Real gap:** $38 - 26 = 12$.
>
> **p:** count both ends, so $(68 + 66)/1000 = 0.134$. Counting only the top row gives 0.066 and ignores equally lopsided deals the other way.
>
> **Reply:** "If the button made no difference, random labels would give a gap of 12 or more buyers about 13% of the time." The 13% was calculated *assuming* no difference, so it cannot be the chance of no difference. Luck in labeling remains a believable explanation, and this does not prove the button is useless.

> [!question] Transfer: a headline  
> "Reminders make people study more!" An app compared 5,000 users who turned reminders on with 5,000 who did not. The reminder group finished more lessons. None of 1,000 shuffles produced a gap as large. Does the causal claim hold?

> [!check]- Answer & Why  
> **The claim is not established.**
>
> - **What the shuffles show:** random labels rarely make a gap this big. Report this as "fewer than 1 in 1,000 shuffles," not as "p is zero," because the real labeling is itself one possible deal.
> - **What they do not show:** the cause. Users chose their own group. Motivated users may turn reminders on *and* study more. Past study habits could also lead people to turn reminders on (reverse causation).
> - **Sample size:** 10,000 users reduces luck wiggle but leaves this bias in place.
> - **A better next step:** compare users with similar past study activity. Unmeasured differences, such as motivation today, could still remain.

### Retention Anchors

**Decision triggers**

- You see a gap between two groups: ask, "Could random labels easily do this?"
- You see a p-value: begin your reading with "**If nothing were going on**, ..."
- You see a tiny p-value: next ask, "How did people get their labels, and who is missing?"

**Invariants**

- Results stay fixed, and labels move.
- Group sizes stay the same in every shuffle.
- p is the share of deals at least as extreme as the real one, including ties.

**Error traps**

| Trap | Correction |
| --- | --- |
| "p is the chance the result was due to chance" | Chance-only is assumed while calculating p |
| "p = 0.03 means a 3% chance of no effect" | That flips the conditional |
| "Small p, so the claim is true" | Confounding and selection can still explain the gap |
| "Large p, so nothing is going on" | The data may be too few to tell |
| "Big sample, so no bias" | Size reduces noise, not systematic error |
