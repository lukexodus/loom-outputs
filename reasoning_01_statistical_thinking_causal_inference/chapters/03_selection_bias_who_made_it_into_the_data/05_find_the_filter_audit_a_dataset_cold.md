## Find the Filter: Audit a Dataset Cold

### Advance Organizer

**Goal.** Given a study, A/B test (two versions of something, compared on users) or headline you have never seen, find every filter between the real world and the data, then predict which way it tilts the result.

**Quick refreshers**

- **ch03.it02, Two Million Replies:** a huge reply count did not rescue a poll whose route to the data was skewed.
- **ch03.it03, Colliders:** keeping only cases that share an effect can create a link between its two causes.
- **ch03.it04, The Dieters Who Quit:** counting only finishers can flatter a plan when dropout differs between groups.

**Revisit:** the returning planes (ch03.it01) showed that missing cases matter. From ch02.it02, a bias can **inflate, mask or flip** a gap.

**When to use this.** Use it whenever a number comes from rows that had to *get into* a dataset. Watch for words like *users who, completed, active, respondents, admitted, still, published, valid rows*.

> [!question] Entry Prediction  
> A coin assigns 10,000 visitors to an old checkout page and 10,000 to a new, much heavier one. The dashboard says the new page converts better: **8.9% vs 8.2%** (converting means buying). A footnote reads: *conversion = purchases ÷ "page viewed" events*.
>
> It was a coin flip. Can you ship the new page? Name your reason before opening.

> [!check]- Answer & Why  
> **Not yet.** The coin made the two groups alike *when it flipped*. The dashboard then counts only visitors whose page sent a "page viewed" event, and a heavy page may fail to do that. Something after the coin decided who got counted, and the page version may affect it.

---

### Conceptual Why + Worked Example

#### Why a filter can fake a result

A comparison is fair when the two groups would have matched without the treatment. A filter can remove different *kinds* of people from each group. The survivors then differ even if the originals did not.

Selection bias therefore does **not** only happen in surveys. It can sit in an A/B test, a hospital record, a server log, or one line of code that drops incomplete rows.

#### The case, opened up

These are invented teaching numbers. Each page gets 7,000 people on fast phones and 3,000 on slow phones. On the new page, half of the slow-phone visitors give up before it loads, so they cannot buy.

#### Move 1: State the claim

- **Claim:** the new page *causes* more buying.
- **Treatment** (the thing being tried): page version.
- **Outcome** (the result measured): bought or not.
- **Claim is about:** everyone sent to the checkout, not only those who saw it load.

#### Move 2: Trace the path

The **path from the real world to the spreadsheet** is the ordered list of everything a case had to get through to become a row. Call each checkpoint a **gate**.

```mermaid
flowchart LR
  W["Shoppers in the real world"] --> G1{"Gate 1: visited<br/>during test week?"}
  G1 --> C["Coin assigns page"]
  C --> G2{"Gate 2: page-viewed<br/>event sent?"}
  G2 --> G3{"Gate 3: survived<br/>data cleanup?"}
  G3 --> R["Row in the dashboard"]
```

*Why list them in order?* A gate **before** the coin mostly limits who the result applies to. A gate **after** the coin can break the fairness the coin created.

#### Move 3: Ask what each gate is tied to

Ask two questions of every gate:

1. Does getting through depend on the **treatment**, or on what causes it?
2. Does getting through depend on the **outcome**, or on what causes it?

| Gate | Tied to treatment? | Tied to outcome? |
| --- | --- | --- |
| 1: visited that week | No, the coin comes later | Possibly (holiday shoppers buy differently) |
| 2: event sent | **Yes**, the heavy page fails more | **Yes**, slow-phone users buy less, and a failed load means no sale |
| 3: data cleanup | Unknown, ask for the rule | Unknown, ask for the rule |

Gate 2 is tied to both. That is the one to mark.

#### Move 4: Mark selection in the diagram

To **mark selection in a causal diagram**, add a node for "got into the data?", draw an arrow into it from everything that affects passing, box it, and write which value you kept.

```mermaid
flowchart LR
  V["Page version<br/>(coin flip)"] --> L[["GATE: Page loaded?<br/>kept: YES only"]]
  P["Phone speed"] --> L
  P --> B["Buys?"]
  L --> B
```

*Why this matters:* the diagram shows two problems at once.

- **Page → Loaded → Buys** is a chain. Part of the new page's real effect is that it stops some people from buying. Keeping only loaded pages holds that mediator fixed and hides the harm.
- **Page → Loaded ← Phone** is a collider. Keeping only loaded pages makes the new page's group richer in fast-phone users.

#### See it in the sliced table

| Phone | Old page | New page, dashboard | New page, everyone assigned |
| --- | --- | --- | --- |
| Fast | 700 / 7,000 = 10% | 700 / 7,000 = 10% | 700 / 7,000 = 10% |
| Slow | 120 / 3,000 = 4% | 60 / 1,500 = 4% | 60 / 3,000 = 2% |
| **All** | **820 / 10,000 = 8.2%** | **760 / 8,500 = 8.9%** | **760 / 10,000 = 7.6%** |

In the dashboard view, each phone slice is tied, yet the pooled new page looks better. The filter created an unequal case mix, the same ingredient behind Simpson's paradox.

Slicing by phone is still not enough. It says "no difference", while the truth across everyone assigned is that the new page is **worse** by 0.6 percentage points. Holding columns fixed cannot bring back missing rows.

#### Move 5: Predict the tilt

The **predicted direction of selection bias** is your call on which way the filtered gap has moved from the true one.

A **keep rate** is the share of one type of case that gets through the gate. Within each group, compare the keep rate for good outcomes with the keep rate for bad ones.

| Inside one group | That group looks |
| --- | --- |
| Good outcomes kept more often | **Better** than it is |
| Both kept equally often | Unchanged |
| Bad outcomes kept more often | **Worse** than it is |

*Why:* thinning out the failures raises the share of successes, even though no new success happened.

- **Old page:** buyers kept 100%, non-buyers kept 100%. Unchanged.
- **New page:** buyers kept 760 / 760 = 100%, non-buyers kept 7,740 / 9,240 ≈ 84%. Looks better.

**Verdict:** the gate tilts **toward the new page**. You could say this without knowing the exact counts: "the new page loses non-buyers that the old page keeps."

**Repair:** divide by everyone the coin assigned, whether or not their page loaded.

#### Would a bigger test fix it?

Multiply every count by 100. The dashboard shows 76,000 / 850,000, which is still 8.9%, against 8.2%. **A larger sample does not remove bias, because the gate grows with it.**

A report might also stamp this `p < 0.05`. Roughly, that stamp says a gap this large would be unusual if there were no real difference and the study's assumptions held. A broken gate breaks those assumptions. The stamp does not certify that the claim is true.

---

### Faded Example

No survey and no coin this time. A company reports: *"Remote staff are stronger performers: 67% rated high, against 44% of office staff."* The footnote says ratings cover **staff still employed at year-end**.

Invented full picture: each group began with 200 people, of whom 80 were high performers and 120 were not. All high performers stayed. Among the others, 40 remote and 100 office staff stayed.

> [!question] Fill the blanks
>
> 1. **Claim** (given): working remotely causes higher performance.
> 2. **Trail** (given): hired → works remote or office → still employed at year-end → rated.
> 3. **Ties:** the gate is tied to treatment because ______ and to outcome because ______.
> 4. **Mark:** arrows into "Still employed?" come from ______ and ______.
> 5. **Tilt:** remote keep rates are high ___%, other ___%. Office keep rates are high ___%, other ___%.
> 6. **Verdict:** the gap tilts toward ______. The true high-performer shares are ___ and ___.

> [!check]- Answer & Why  
> 3. Tied to **treatment** because lower performers leave more often under remote work, and tied to **outcome** because lower performers leave more often than high performers.  
> 4. **Work arrangement** and **performance**. The gate is a collider.  
> 5. Remote: **100%** and 40 / 120 ≈ **33%**. Office: **100%** and 100 / 120 ≈ **83%**.  
> 6. Both groups look better than they started, but remote lost far more of its lower performers, so the gap tilts **toward remote**. The true shares are 80 / 200 = **40% and 40%**. Check the filtered ones: 80 / 120 ≈ 67% and 80 / 180 ≈ 44%.
>
> **Why it matters:** the whole gap of about 23 points (using the rounded figures) came from who remained. When both groups are flattered, find which is flattered *more*, and compute if you have the counts.

---

### Boundary Conditions & Failure Modes

#### Not every gate biases a comparison

| Gate is tied to | What to expect |
| --- | --- |
| Neither side | Fewer rows, no predictable tilt |
| Treatment only | Group sizes change; each group's outcome share can still be fair |
| Outcome only, in the same way in both groups | Levels and the size of the gap can be wrong |
| A cause of the outcome only | The comparison may be fair for those kept but not fit those left out |
| Both | The gap can be inflated, masked, flipped or created from nothing |

"Tied" must mean a real route. Treatment-only also assumes nothing else links that gate to the outcome. In a diagram, a missing arrow is an assumption you have to defend.

#### Strong designs still have edges

**Randomized trial (RCT: a coin decides who gets the treatment).** The coin deals with confounding at the starting line. It does not prevent later dropout, exclusions or lost logs. Volunteers who joined before the flip may also differ from the people the headline is about.

**Natural experiment (an outside rule or event splits people, roughly as a coin might).** You must defend the "roughly as a coin" part. Also check recording. If a new rule changes which incidents get reported, the rule itself has changed the gate.

**Regression (a formula that compares outcomes while holding listed columns fixed).** It works on the rows it is given.

- It cannot recover people who never became rows.
- It cannot hold fixed what was not measured.
- "Controlling for" a mediator can erase a real effect.
- "Controlling for" a collider can create a false link.

#### When to say "direction unknown"

Say it when you don't know who is lost from which group, or when two gates push opposite ways. Then name the missing fact, for example: "I need the purchase count and visitor count for *everyone assigned*."

A clean gate audit also does **not** prove causation. Common causes, reverse causation and coincidence remain rivals. A correlation alone is not a causal finding.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. The tutoring program that "hurts"  
> A coin offers tutoring to 200 students and not to another 200. A report gives the pass rate **among students who sat the final exam**.
>
> - Tutored: all 200 sat, and 130 passed.
> - Not tutored: 140 sat, and 110 passed. The other 60 had dropped the course.
>
> Count a dropped student as not passing the course. Run all five moves. What does the report claim, which way is it tilted, and what is the fair comparison?

> [!check]- Answer & Why
>
> - **Claim:** tutoring lowers passing, since 65% passed with it against 110 / 140 ≈ 79% without.
> - **Trail:** enrolled → coin → stayed in the course → sat the exam → row.
> - **Ties:** sitting depends on tutoring, and on a student's readiness to pass.
> - **Mark:** Tutoring → **[Sat exam? kept: yes]** ← Readiness → Pass. Sitting also leads to passing, so it is partly how tutoring works.
> - **Tilt:** untutored passers were all kept (110 / 110). Untutored non-passers were kept at 30 / 90 ≈ 33%. That group looks better than it is, so the report tilts **against tutoring**.
> - **Fair comparison:** 130 / 200 = **65%** against 110 / 200 = **55%**, a gain of 10 percentage points.
>
> **Why:** tutoring kept struggling students in the course. Filtering to exam-sitters penalized it for doing so.

> [!question] 2. Transfer: the fee headline  
> *"High-fee funds do just as well as low-fee funds. Regression on 40,000 funds, holding fund size and region fixed, p < 0.05 for every listed factor, but no gap by fee."*
>
> The data come from a list of funds **open today**. A note says weak high-fee funds are closed more often than weak low-fee funds. Does "just as well" hold? Which way is it tilted, and what would you ask for?

> [!check]- Answer & Why  
> **It does not hold as stated.**
>
> - **Gate:** still open today.
> - **Ties:** fees (treatment) and returns (outcome). It is a collider, and also the survivorship problem of the returning planes.
> - **Tilt:** high-fee funds have more of their weak cases removed, so the surviving group is flattered. The tilt is **toward high-fee funds**.
> - **Reading:** an observed tie may be **masking** worse performance by high-fee funds. You cannot say how much without the closed funds.
> - **Ask for:** returns for every fund that existed at the start of the period, including closed ones.
>
> **Why the impressive details don't help:** fund size and region do not restore closed funds, 40,000 survivors are still survivors, and a p-value takes the rows as given. Even with every fund restored, fees were not assigned by a coin, so confounding still needs checking.

---

### Retention Anchors

**Five moves:** Claim → Trail → Ties → Mark → Tilt.

**Decision triggers**

- "Among those who…" means ask who is *not* among them.
- A denominator smaller than the number assigned means find out where the rest went.
- `WHERE`, an inner join or `dropna()` is a gate too.

**Invariants**

- A gate tied to both treatment and outcome is a warning.
- Losing more failures flatters a group; losing more successes penalizes it.
- More rows through the same gate give the same bias.

**Error traps**

- "It was randomized, so dropout cannot matter."
- "We controlled for it, so the missing people are covered."
- "Selection bias always inflates." It can also mask or flip.
- "I found no gate, so the claim is causal."
