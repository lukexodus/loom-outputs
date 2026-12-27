## Choosing Without Trustworthy Odds

### Advance Organizer

You can already roll back a decision tree: at each chance node you average the payoffs using their chances, then pick the best choice. That method needs chances you can defend.

- **Refresher (known, contested and missing):** Some chances are well founded, some are disputed or unknown (deep uncertainty), and some possible events never make it onto the tree at all.
- **Refresher (rolling back the tree):** Working from the leaves toward the root, you replace each chance node with its expected value and each decision node with its best option.

This unit covers what to do when you can list what might happen but cannot honestly say how likely each case is. ("Odds" in the title means chances in the everyday sense.) You will learn one layout for the problem and two rules that need no chances. You will also test a third rule that only appears to need none.

> [!question] Entry Prediction  
> A company must choose production capacity before a new market opens. Nobody has a defensible chance for how demand will turn out. Profits are in millions.
>
> - **A, big plant:** +90 if demand booms, +40 if steady, −50 if it collapses.
> - **B, modest plant:** +50 if booms, +35 if steady, −10 if collapses.
> - **C, rented line:** +20 if booms, +15 if steady, +5 if collapses.
>
> Write down (1) your choice, (2) whether three sensible rules would all agree with you, and (3) your confidence in answer (2), from 50% to 100%.

> [!check]- Answer & Why  
> They do not agree. The three rules below pick **C**, **B** and **A** respectively.
>
> If you were very confident that one choice was obviously right, notice that the feeling came before any check. Confidence does not by itself track accuracy. One question cannot measure your calibration, because the sample is far too small, but it is worth recording the gap if there was one.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The tree with nothing on its branches

```mermaid
flowchart LR
    D["Decision: capacity"] --> A(("A: big plant"))
    D --> B(("B: modest plant"))
    D --> C(("C: rented line"))
    A -->|"boom, chance ?"| A1["+90"]
    A -->|"steady, chance ?"| A2["+40"]
    A -->|"collapse, chance ?"| A3["-50"]
    B -->|"boom, chance ?"| B1["+50"]
    B -->|"steady, chance ?"| B2["+35"]
    B -->|"collapse, chance ?"| B3["-10"]
    C -->|"boom, chance ?"| C1["+20"]
    C -->|"steady, chance ?"| C2["+15"]
    C -->|"collapse, chance ?"| C3["+5"]
```

Fold-back stops at the circles, because there is nothing to weight the leaves with. **Each rule in this unit is a different way of getting past those circles.**

#### Step 2: The same facts as a table

All three choices face the same three demand outcomes, so the tree can be flattened.

A **state** is one way the uncontrolled events could turn out. A **payoff table** puts your choices in rows, the states in columns, and the payoff of each pairing in a cell.

| Choice \ State | Boom | Steady | Collapse |
| --- | --- | --- | --- |
| A: big plant | +90 | +40 | −50 |
| B: modest plant | +50 | +35 | −10 |
| C: rented line | +20 | +15 | +5 |

A sound table needs two things:

1. The states cover every case you know of, with no overlaps.
2. Your choice does not change which state happens.

No option here is dominated: each one beats each other one in at least one state.

#### Step 3, worked example: maximin

**Maximin** means "maximize the minimum": find each choice's worst payoff, then take the choice whose worst is highest.

| Choice | Worst payoff | Why this number |
| --- | --- | --- |
| A | −50 | Collapse hurts the big plant most |
| B | −10 | Smaller plant, smaller loss |
| C | **+5** | Still profitable in a collapse |

**Pick C.** The causal reason: you refuse to rely on any state being unlikely, so you judge each choice as if its worst state will occur. The price is that C's modest upside never enters the comparison.

#### Step 4, worked example: minimax regret

**Regret** is the best payoff available *in that state* minus the payoff your choice gets there. It measures how far behind you would be once you know what happened. **Minimax regret** means: find each choice's largest regret, then take the choice whose largest regret is smallest.

**First,** find the best cell in each column: boom 90, steady 40, collapse 5.

**Second,** subtract every cell from its column's best.

| Choice | Boom | Steady | Collapse | Largest regret |
| --- | --- | --- | --- | --- |
| A | 90−90 = 0 | 40−40 = 0 | 5−(−50) = 55 | 55 |
| B | 90−50 = 40 | 40−35 = 5 | 5−(−10) = 15 | **40** |
| C | 90−20 = 70 | 40−15 = 25 | 5−5 = 0 | 70 |

**Pick B.** The causal reason: you compare within a state because no choice can control which state arrives. B is never the best in any column, but it is never more than 40 behind.

#### Step 5: See both rules at once

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 260" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Payoffs and largest regrets for choices A, B and C (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="260" fill="`#ffffff`" />  
<text x="10" y="18" font-size="12" fill="#222">(svg_diagram) Circle = boom, square = steady, triangle = collapse. Dashed = largest regret.</text>  
<g stroke="#bbb" stroke-dasharray="2 4">  
<line x1="590" y1="35" x2="590" y2="215" />  
<line x1="415" y1="35" x2="415" y2="215" />  
<line x1="292.5" y1="35" x2="292.5" y2="215" />  
</g>  
<g stroke="#888">  
<line x1="100" y1="55" x2="590" y2="55" />  
<line x1="100" y1="115" x2="590" y2="115" />  
<line x1="100" y1="175" x2="590" y2="175" />  
<line x1="100" y1="220" x2="590" y2="220" />  
</g>  
<g font-size="14" fill="#222">  
<text x="20" y="60">A: big</text>  
<text x="20" y="120">B: modest</text>  
<text x="20" y="180">C: rented</text>  
</g>  
<g fill="`#1f5fa8`">  
<circle cx="590" cy="55" r="7" />  
<rect x="409" y="49" width="12" height="12" />  
<polygon points="100,48 93,61 107,61" />  
<circle cx="450" cy="115" r="7" />  
<rect x="391.5" y="109" width="12" height="12" />  
<polygon points="240,108 233,121 247,121" />  
<circle cx="345" cy="175" r="7" />  
<rect x="321.5" y="169" width="12" height="12" />  
<polygon points="292.5,168 285.5,181 299.5,181" />  
</g>  
<g stroke="`#b03a2e`" stroke-width="2.5" stroke-dasharray="6 4">  
<line x1="100" y1="73" x2="292.5" y2="73" />  
<line x1="450" y1="133" x2="590" y2="133" />  
<line x1="345" y1="193" x2="590" y2="193" />  
</g>  
<g font-size="12" fill="`#b03a2e`" text-anchor="middle">  
<text x="196" y="88">55</text>  
<text x="520" y="148">40</text>  
<text x="467" y="208">70</text>  
</g>  
<g font-size="12" fill="#222" text-anchor="middle">  
<text x="100" y="237">−50</text>  
<text x="275" y="237">0</text>  
<text x="450" y="237">+50</text>  
<text x="590" y="237">+90</text>  
<text x="345" y="253">Payoff (millions)</text>  
</g>  
</svg>

- **Maximin** asks which row's leftmost mark sits furthest right (C).
- **Minimax regret** asks which row's longest gap behind a column's best is shortest (B).

#### Step 6, worked example: the equal-odds average

A common third move is to say, "We don't know the chances, so give each state the same one." The expected value then becomes the plain mean of each row.

| Choice | Calculation | Mean |
| --- | --- | --- |
| A | (90 + 40 − 50) / 3 | **26.7** |
| B | (50 + 35 − 10) / 3 | 25.0 |
| C | (20 + 15 + 5) / 3 | 13.3 |

**Pick A.** This rule uses every cell, so large upsides can offset large losses. But it does **not** work without chances: it has just asserted that each state has chance one third.

#### Your turn (faded example)

> [!question] Finish the analysis  
> An organizer picks a venue. Payoffs are in thousands.
>
| Choice | Dry | Drizzle | Storm |
| --- | --- | --- | --- |
| Outdoor | 60 | 20 | −40 |
| Tent | 40 | 30 | −5 |
| Indoor | 15 | 15 | 10 |
>
> Done for you: the worst payoffs are −40, −5 and 10, so maximin picks Indoor. The column bests are 60, 30 and 10.
>
> Now find the minimax regret choice and the equal-odds choice.

> [!check]- Answer & Why
>
| Choice | Dry | Drizzle | Storm | Largest regret | Mean |
| --- | --- | --- | --- | --- | --- |
| Outdoor | 0 | 10 | 50 | 50 | 13.3 |
| Tent | 20 | 0 | 15 | **20** | **21.7** |
| Indoor | 45 | 15 | 0 | 45 | 13.3 |
>
> Both pick **Tent**. It is never far behind the best in any weather, and its total across the columns is highest. Maximin still picks Indoor, because it cares only about the storm column here: 10 beats −5.

### First-Principles Mechanism & Misconceptions

#### Why the rules disagree

They read different parts of the same table.

| Rule | What it reads | Protects against | Blind to |
| --- | --- | --- | --- |
| Maximin | One cell per row: the lowest | A bad outcome among listed states | Everything above the worst |
| Minimax regret | Gaps within each column | Falling far behind what was achievable | Whether the outcome itself is survivable |
| Equal-odds average | Every cell, with equal weight | One listed state dominating the judgement by itself | Spread, ruin and how states were listed |

No rule is correct for every case. Choosing a rule means choosing which failure you care most about preventing, so say that choice out loud.

#### Misconception 1: "Equal odds is neutral"

> [!question] Predict  
> Split "collapse" into "sudden collapse" and "slow collapse", with the same payoffs in both. No facts about the world have changed. Can the equal-odds choice change?

> [!check]- Answer & Why  
> Yes. The averages become A = 7.5, B = 16.25, C = 11.25, so the choice moves from A to **B**. Collapse now receives two shares of four instead of one of three.

**Refute.** Keep listing causes of collapse and watch the winner:

| Columns that are collapses | A | B | C | Winner |
| --- | --- | --- | --- | --- |
| 1 | 26.7 | 25.0 | 13.3 | A |
| 2 | 7.5 | 16.25 | 11.25 | B |
| 4 | −11.7 | 7.5 | 9.2 | C |

The same payoffs can produce all three winners. Maximin and minimax regret do not move, because a copied column adds no new worst case and no new gap.

**Repair.** Equal odds is a claim about the world, so test it like one. Let $p$ be the chance of collapse, with the rest split evenly between boom and steady:

$$
A = 65 - 115p, \qquad B = 42.5 - 52.5p
$$

A beats B only while $p < 0.36$. Equal odds set $p = 0.333$, just under that flip point. Calling it "about one in three" and feeling comfortable does not show that it is accurate.

#### The average is not your path

Suppose the firm has 40 million in reserve, and a bigger loss closes it. A's −50 is then an absorbing state: there is no next round.

Take the one-third chance literally. Assume independent rounds and winnings paid out to owners, so the reserve stays at 40. The chance of surviving five rounds with A is:

$$
(2/3)^5 \approx 0.13
$$

The average across many firms stays at +26.7 per firm per round, counting closed firms as contributing zero only *after* their losing round would lower later-round averages. What a single firm faces over time is different: about 87% of firms following this path are closed within five rounds. An average across possible worlds is not what one firm experiences in sequence. The process is non-ergodic.

#### Misconception 2: "Without probabilities, no reasoned choice is possible"

> [!question] Predict  
> With no chances at all, name one conclusion you could still defend from the A, B, C table.

> [!check]- Answer & Why  
> Examples: "Only C avoids a loss in every listed state." "B is never more than 40 behind." "A is the only choice whose listed loss exceeds a reserve of 40."

**Refute.** Each statement follows from the table by steps anyone can check.

**Repair.** Without chances you usually cannot say which choice has the highest expected value. You can still remove dominated options, apply a stated rule, identify ruinous cells, and ask what chance you would have to believe for the answer to flip.

#### Boundary conditions

**A missing state.** Suppose someone notices a fourth case, failure of the main supplier: A = −30, B = −20, C = −60 (the rented line is withdrawn). Maximin now picks **B**. C was safe only against the states you had listed.

Be especially careful with fat-tailed quantities such as large disaster losses. A "worst case" taken from a bell-shaped curve may sit far below what can actually happen.

**A changed menu (minimax regret).** A new proposal D, a giant plant, pays +130, 0 and −80 across the original three states.

| Choice | A | B | C | D |
| --- | --- | --- | --- | --- |
| Largest regret | **55** | 80 | 110 | 85 |

D is not chosen, yet its presence raises the boom column's best and moves the pick from B to A. With a reserve of 40, that new pick can close the firm. Maximin is not affected in this way.

### Contrasting Cases

#### Case 1: All three rules agree

Costs are written as negative payoffs.

| Choice | No outage | Long outage | Worst | Largest regret | Mean |
| --- | --- | --- | --- | --- | --- |
| Buy generator | −8 | −8 | **−8** | **8** | **−8** |
| Skip it | 0 | −30 | −30 | 22 | −15 |

All three say buy. This is **not** three independent pieces of evidence, since all three rest on the same table. If a well-founded outage chance of 5% appeared, the expected values would be −8 for buying and −1.5 for skipping.

#### Case 2: Maximin stands alone

| Choice | State 1 | State 2 | Worst | Largest regret | Mean |
| --- | --- | --- | --- | --- | --- |
| Sure thing | 5 | 5 | **5** | 495 | 5 |
| Venture | 4 | 500 | 4 | **1** | **252** |

Maximin gives up a possible 500 to protect a difference of 1. Guarding the floor is most persuasive when the floors differ in ways that matter, such as survival versus closure.

#### Non-example: the chances are known

A fair die: you lose 1 on a roll of 1 and win 10 otherwise, or you decline. Maximin says decline. Yet the expected value of playing is $(-1 + 5 \times 10)/6 \approx 8.2$. With well-founded chances and a loss you can easily absorb, use them. Applying an odds-free rule here throws away good information.

|  | Case 1 and Case 2 | Non-example |
| --- | --- | --- |
| Are the chances defensible? | No (as first posed) | Yes |
| Starting tool | Payoff table and a stated rule | Expected value, then check for ruin |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why can copying a column change the equal-odds choice but not the maximin or minimax regret choice?

> [!check]- Answer & Why  
> A mean gives each column a share of the weight, so a copied state counts twice. Maximin keeps only each row's lowest value, and a copy adds nothing lower. Minimax regret keeps only each row's largest gap, and a copy adds no larger gap and no new column best.

> [!question] 2. Discrimination
>
| Choice | State 1 | State 2 |
| --- | --- | --- |
| P | 30 | 30 |
| Q | 100 | 0 |
| R | 60 | 20 |
>
> Analyst 1 says, "Take P; we get at least 30 whatever happens." Analyst 2 says, "Take Q; we can never fall more than 30 behind the best." Name each rule and one thing it fails to protect against.

> [!check]- Answer & Why  
> **Analyst 1 uses maximin.** The worst values are 30, 0 and 20. It does not protect against missing a large gain: P can finish 70 behind Q.
>
> **Analyst 2 uses minimax regret.** The column bests are 100 and 30, giving largest regrets of 70 (P), 30 (Q) and 40 (R). It does not protect the absolute floor: Q can pay 0.

> [!question] 3. Novel transfer: a policy memo  
> "Nobody knows the chances, so to stay neutral we gave our four scenarios 25% each. The small vaccine stock has the lower expected cost."
>
| Stock (cost, millions) | Mild winter | Mild spring | Mild summer | Severe |
| --- | --- | --- | --- | --- |
| Small | 2 | 2 | 2 | 50 |
| Large | 14 | 14 | 14 | 16 |
>
> Evaluate the memo. Then apply maximin and minimax regret.

> [!check]- Answer & Why  
> **The average is correct but the neutrality claim is not.** Equal weights give 14.0 for small and 14.5 for large. Three of the four columns have identical costs and describe mild cases, so "mild" received 75% of the weight through listing alone. Merged into "mild" and "severe" at equal weight, the averages are 26 and 15, and the choice flips to large.
>
> With $p$ as the chance of a severe outbreak, the costs are $2 + 48p$ and $14 + 2p$. They cross at $p = 12/46 \approx 0.26$. The memo's 0.25 sits just below that.
>
> **Maximin** picks large: its worst cost is 16, against 50. **Minimax regret** also picks large: its largest regret is 12, against 34. Both conclusions cover only the listed scenarios.

> [!question] 4. Spiral link  
> A later study gives a well-founded 10% chance of a severe outbreak. (a) Roll back the two-state tree. (b) What could still be wrong even with this chance?

> [!check]- Answer & Why  
> **(a)** Small: $0.9(2) + 0.1(50) = 6.8$. Large: $0.9(14) + 0.1(16) = 14.2$. Small has the lower expected cost, so the odds-free answer no longer governs an expected-value comparison.
>
> **(b)** A branch may be missing, such as a far worse outbreak than "severe". Also, expected cost can hide an unaffordable outcome: if a cost of 50 would shut the health program down, a 10% chance of that matters far more than the 6.8 average suggests, especially over repeated seasons.

### Retention Anchors

**Primitives**

- **Payoff table:** choices in rows, states in columns, payoffs in cells.
- **Maximin:** best of the worst payoffs.
- **Regret:** column's best minus your payoff.
- **Minimax regret:** smallest of the largest regrets.

**Causal edges**

- No defensible chances → fold-back stalls → a rule must be chosen and stated.
- Different cells are read → different failures are guarded against → rules can disagree.
- Relisting states → equal weights shift → the equal-odds choice can flip.
- A new option → new column best → the minimax regret choice can change.
- A new state → new possible worst → the maximin choice can change.

**Refuted beliefs**

- "Equal odds is neutral." It is a specific probability claim that depends on the list.
- "No probabilities means no reasoning." Tables, rules and flip points still give checkable reasons.
- "The average is what I will get." Ruin can separate one firm's path from the average.
- "Feeling sure means being right." Confidence has to be checked against outcomes.
