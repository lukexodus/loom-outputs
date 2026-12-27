## Stress-Test the 'As-If Random' Story

### Advance Organizer

**Goal.** Take any "natural experiment" claim and, without help, do three things:

1. List what else could have caused the gap.
2. Name a place, period, group or outcome where no effect should show.
3. Rewrite the claim so it covers only what the evidence reaches.

**Prerequisite refreshers**

| Method | One-sentence refresher |
| --- | --- |
| Cutoff comparison (ch08.it02) | Compare people just above and just below a line that decides who gets the treatment. |
| Difference-in-differences (ch08.it03) | Subtract the twin group's change from the treated group's change, assuming both would otherwise have moved alike. |
| Outside nudge, or instrument (ch08.it04) | Use something that pushes people into treatment and reaches the outcome through no other route. |

**When this applies.** A study says that the world did the coin flip: a rule, date, border, lottery or other outside nudge decided who got what.

All studies and numbers in this unit are invented for practice.

> [!question] Entry Prediction  
> Households with an income score **below 50** get a cash grant. A study compares scores 45–49 with scores 50–54.
>
| Group | Children | Had a yearly check-up | Share |
| --- | --- | --- | --- |
| Just below 50 (grant) | 400 | 280 | 70% |
| Just above 50 (no grant) | 400 | 220 | 55% |
>
> Child age, household size and parents' schooling match on both sides. Nobody could fake a score. The same rule **also** enrolls households below 50 in free health insurance.
>
> Does the cash grant raise check-ups by 15 percentage points?

> [!check]- Answer & Why  
> **The study cannot show that.** Crossing 50 switches on two things: cash and insurance. Either one, or both, could produce the 15-point gap.
>
> **Why the balance check missed it:** a balance check compares traits that existed *before* the line took effect. Insurance arrives *because of* the line, so earlier traits can match perfectly while a second treatment rides along.
>
> A defensible claim: "Qualifying for the grant-plus-insurance package raised check-ups by about 15 points for households near score 50."

---

### Conceptual Why + Worked Example

#### Move 1: hunt for a second change

In a randomized trial, chance decides who gets the treatment, which cuts the arrows from people's traits and choices into that treatment. In a natural experiment, a person or institution drew the line for their own reasons, and they may have attached other things to it.

This is **a second change arriving at the same time**: something other than your treatment that switches on along the same split and can move the outcome.

```mermaid
flowchart LR
  L["The line, date, or nudge"] --> T["Treatment in the headline"]
  L --> R["Second change"]
  T --> Y["Outcome"]
  R --> Y
```

A rival must pass **all three** tests:

| Test | Question | If the answer is no |
| --- | --- | --- |
| Same split | Does it hit one side much more than the other? | Both sides share it, so the comparison cancels it. |
| Same timing | Is it in force when the gap appears? | It cannot have made this gap. |
| Can reach the outcome | Is there a believable arrow to what was measured? | It is irrelevant. |

For instruments, this is the one-door condition: a second change is a second door.

#### Move 2: look where no effect should appear

A **placebo test** reruns the same comparison somewhere the treatment *cannot* work. The expected gap is about zero, give or take luck. A clear gap there means something else is making gaps.

This differs from the *placebo effect*, where people respond to believing they were treated.

| Kind of placebo test | Example | What it can expose |
| --- | --- | --- |
| Fake date | Compare two years before the policy. | Groups that were already drifting apart |
| Fake line | Compare around a score where no rule applies. | A method that finds jumps where there is no rule |
| Untouched group | Study people who cannot get the treatment. | Another change that also reaches them |
| Untouched outcome | Measure something the treatment cannot affect. | Another change that also affects it |

**Aim the test at your suspect.** A useful placebo test is one where the treatment is absent but the rival is still present.

#### Move 3: shrink the claim to its true scope

The **scope of the claim** is exactly who, where, when, what change and which outcome the evidence covers.

> Among **[who]**, in **[where and when]**, **[what was changed]** shifted **[measured outcome]** by about **[amount]**, compared with **[what]**.

This extends *True in the Trial, True for Us?* (ch07.it06). Natural experiments add their own limits: a cutoff speaks about people near the line, and a nudge speaks about people it moved.

#### Worked example: breakfast and absences

**Headline:** "Natural experiment proves free breakfast cuts school absence by 24 per 1,000."

Town Alon started free breakfast for all public elementary pupils. Twin town Bato did not. Figures are absences per 1,000 pupil-days (one pupil on one school day counts as one pupil-day).

| Elementary pupils | Year 1 | Year 2 | Change |
| --- | --- | --- | --- |
| Alon | 90 | 60 | −30 |
| Bato | 80 | 74 | −6 |

**Step 1: State the borrowed coin flip.**  
$(-30) - (-6) = -24$.  
*Why:* the 24 counts as breakfast's effect only if, without breakfast, Alon would have changed as Bato did.

**Step 2: List rival events.** Town news for the start of Year 2 shows:

| Event | Alon more than Bato? | Same time? | Can move absence? | Keep? |
| --- | --- | --- | --- | --- |
| National holiday calendar changed | No | Yes | Yes | Drop |
| Alon repainted its town hall | Yes | Yes | No believable route | Drop |
| Alon started a free school bus for students living over 2 km away | Yes | Yes | Yes | **Keep** |

*Why:* the bus passes all three tests. A larger sample would only measure the combined breakfast-and-bus gap more precisely.

**Step 3: Aim a placebo test at the bus.** The bus serves elementary **and** high school students. Breakfast serves only elementary pupils.

```mermaid
flowchart LR
  S["Alon's start of Year 2"] --> B["Free breakfast"]
  S --> V["Free bus, over 2 km"]
  B --> N["Elementary, near"]
  B --> F["Elementary, far"]
  V --> F
  V --> H["High school"]
```

The report puts the luck margin for each difference-in-differences below at about ±4.

| High school students | Year 1 | Year 2 | Change |
| --- | --- | --- | --- |
| Alon | 100 | 82 | −18 |
| Bato | 96 | 92 | −4 |

The gap is $(-18) - (-4) = -14$, where breakfast is absent. **The placebo test fails.** Something besides breakfast is lowering Alon's absences.

*Why not report $24 - 14 = 10$?* That assumes the bus affects elementary and high school students equally, which nothing shows.

**Step 4: Find a slice with only one door.** Elementary pupils within 2 km get breakfast but no bus. Each town's elementary pupil-days are half near, half far.

| Elementary slice | Alon change | Bato change | Difference-in-differences |
| --- | --- | --- | --- |
| Near (breakfast only) | 70 → 56: −14 | 68 → 63: −5 | **−9** |
| Far (breakfast and bus) | 110 → 64: −46 | 92 → 85: −7 | −39 |

*Why:* holding bus access fixed removes the bus from the near-pupil comparison. An earlier fake-date test on near pupils gave +1, inside the luck margin.

That fake-date test alone would **never have caught the bus**, because the bus did not exist yet.

**Step 5: Restate at true scope.**

> Among Alon's public elementary pupils living within 2 km of school, offering free breakfast lowered absences in Year 2 by about 9 per 1,000 pupil-days (roughly 5 to 13), relative to Bato's pattern, assuming no other Alon-only change reached them.

This says nothing firm about far pupils, high school students, other towns or later years. For far pupils, breakfast may help, but its share cannot be separated from the bus.

---

### Faded Example

**Headline:** "Free laptops raise first-year completion by 12 points."

A province gives a free laptop to every entering student who scores **75 or higher** on an entrance exam.

| Exam score | Students | Finished first year | Share |
| --- | --- | --- | --- |
| 75–77 (laptop) | 200 | 150 | 75% |
| 72–74 (no laptop) | 200 | 126 | 63% |

The handbook adds that students scoring 75 or higher also enter an honors section with smaller classes.

**Step 1 (given).** The gap is $75 - 63 = 12$ percentage points. The claimed coin flip is that students a point or two either side of 75 are alike.

> [!question] Step 2: Name the second change  
> What is it, and does it pass all three rival tests?

> [!check]- Answer & Why  
> The **honors section**. It splits at the same score, is in force during the first year, and smaller classes could plausibly affect completion. The line opens two doors to the outcome.

> [!question] Step 3: Design and read a placebo test  
> The honors section existed before the laptop program. Which comparison would you request? Then read this result: in the last pre-laptop batch, 148 of 200 students scoring 75–77 finished, against 128 of 200 scoring 72–74.

> [!check]- Answer & Why  
> Compare the same score bands in a period with honors but **no laptops**. This keeps the suspect and removes the treatment.
>
> $148/200 = 74\%$ and $128/200 = 64\%$, so the gap was already 10 points. The placebo test fails: the line produced a large gap without laptops.
>
> The leftover $12 - 10 = 2$ points is not a secure laptop effect. It assumes the honors effect stayed the same across batches. With 200 students per group, each share also has a rough luck margin of $1/\sqrt{200}$, about 7 points, so 2 points cannot be told apart from zero.

> [!question] Step 4: Restate the claim  
> Write one sentence giving who, what and how much.

> [!check]- Answer & Why  
> "For students scoring near 75, qualifying for the laptop-plus-honors package went with about 12 points higher first-year completion; the study does not show how much, if any, came from the laptop."
>
> **Why:** the cutoff speaks only about students near 75, and it changed a package. A student scoring 95 or 50 is outside what was compared.

---

### Boundary Conditions & Failure Modes

#### A natural experiment is not automatically a randomized trial

| Issue | Randomized trial | Natural experiment |
| --- | --- | --- |
| Who assigns treatment | Chance, run by the researchers | A rule, date, place or outside event |
| Hidden traits | Balance on average | Balance only if the as-if-random story holds |
| Other things attached to assignment | Still possible, such as extra staff visits for one group | Often likely, because rule-makers bundle changes |
| Scope | The people, setting and dose tested | Also narrowed to those near the line or moved by the nudge |

A well-run lottery can be very strong. A rollout chosen by officials needs much more checking. Trials also remain open to dropout, spillover and limited external validity.

#### A passed placebo test is not proof

- It may miss the rival. A fake date cannot detect a change that had not yet begun.
- It may be too small. With 40 people per side, each share has a rough margin of $1/\sqrt{40}$, about 16 points. "No clear gap" then says very little.
- Many tests produce false alarms. At a 0.05 threshold, 20 independent placebo tests with nothing going on have about a 64% chance of at least one failure. Choose them before looking.

A result with $p < 0.05$ speaks against luck as the explanation. It does not say which of two simultaneous changes caused the gap.

#### The second change may be who gets counted

A clinic starts a new treatment routine. That same month, a nearby hospital begins taking most severe cases.

| Patients | Before: recovered / total | After: recovered / total |
| --- | --- | --- |
| Mild | 90 / 100 = 90% | 153 / 180 = 85% |
| Severe | 40 / 100 = 40% | 7 / 20 = 35% |
| **All** | **130 / 200 = 65%** | **160 / 200 = 80%** |

The pooled share rises 15 points while both slices fall 5: Simpson's paradox. The second change altered the case mix. As in *Find the Filter* (ch03.it05), ask who entered the spreadsheet on each side of the date.

#### When the procedure does not rescue a claim

- **The changes always arrive together.** You can study the package, but this comparison cannot split its parts.
- **No outside force assigned treatment.** Comparing people who chose differently, even with software adjustments, borrows no coin flip. Start with confounders and selection.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the helmet law  
> **Headline:** "Helmet law prevents 18 head injuries per 10,000 riders."
>
> Town C passed a helmet law in March; twin Town D did not. Injuries are per 10,000 riders in the year before and after.
>
| Injury | Town C | Town D |
| --- | --- | --- |
| Head | 50 → 30 | 48 → 46 |
| Arm and leg | 50 → 39 | 48 → 47 |
>
> Local news from March: Town C began night-time drunk-driving checkpoints and adopted a new town logo. Fuel prices rose nationwide. The luck margin for each difference-in-differences is about ±4.
>
> Identify the rival, explain the placebo test, and restate the claim.

> [!check]- Answer & Why  
> **Rival:** the checkpoints. They hit only Town C, began with the law and could reduce crashes. The logo has no believable route to injuries, and fuel prices hit both towns.
>
> **Placebo outcome:** arm and leg injuries. Helmets do not protect limbs, but fewer crashes would reduce limb injuries.
>
> - Head: $(30 - 50) - (46 - 48) = -18$
> - Arm and leg: $(39 - 50) - (47 - 48) = -10$
>
> The placebo test fails, since −10 is well outside ±4. Something besides helmet protection is reducing injuries.
>
> **Restated:** "In Town C, the year after March brought 18 fewer head injuries per 10,000 riders than Town D's pattern predicts, during both a helmet law and new checkpoints."
>
> The larger drop in head injuries may reflect helmet protection. Calling it $18 - 10 = 8$ assumes checkpoints cut head and limb injuries equally, which the data do not establish.

> [!question] Transfer: the gym lottery  
> A company had 1,000 employees apply for 500 free gym memberships, awarded by lottery. Of winners, 300 attended regularly; of losers, 50 did. Payroll records show winners averaged 4 sick days the next year and losers 5, a gap the report says is well outside luck.
>
> **Headline:** "Every employer should require gym attendance: it prevents sick days."
>
> What rival would you look for, what placebo test would you run, and what can be claimed?

> [!check]- Answer & Why  
> **Rivals:** ask whether winning brought anything else, such as a health check, coaching or time off work. None is reported, which is different from proof that none happened. The lottery makes the starting groups much more trustworthy than a self-chosen comparison.
>
> **Placebo test:** compare winners' and losers' sick days in the year **before** the lottery. The expected gap is about zero, because winning cannot affect the past. This checks the starting balance; it would not detect an extra perk handed out with the membership.
>
> **Restated:** "Among employees at this company who applied, winning a free membership led to about one fewer sick day on average the following year."
>
> **Scope:** attendance rose from 10% to 60%, not from 0% to 100%. Any conclusion about attending applies to people whose attendance the lottery moved, and it needs winning to affect sick days only through the gym. The study does not cover non-applicants, other employers or *required* attendance.

---

### Retention Anchors

**Decision triggers**

| When you see | Ask |
| --- | --- |
| "After the new policy…" | What else started then, for that group? |
| "Just above the cutoff…" | What else does this score unlock? |
| "A lottery or nudge showed…" | Does it have a second door, and whom did it move? |
| "A placebo test passed" | Could that test have seen my suspect, and was it large enough? |
| "Therefore everyone should…" | Who, where and what change were actually studied? |

**Invariants**

- **Rival:** same split, same timing, can reach the outcome.
- **Placebo test:** treatment absent, suspect present, expected gap about zero.
- **Scope:** who, where, when, what change, which outcome, compared with what.

**Error traps**

- "It is a natural experiment, so it is as good as a trial."
- "The balance check passed, so nothing else differs."
- "The sample is huge, so the rival disappears."
- "$p < 0.05$, so the headline's cause is true."
- "The groups differ, so the named treatment caused the difference."
- "Subtracting the placebo gap always leaves the true effect."

**Carry this sentence:** *What else crossed the line, where should nothing happen, and how far does the claim reach?*
