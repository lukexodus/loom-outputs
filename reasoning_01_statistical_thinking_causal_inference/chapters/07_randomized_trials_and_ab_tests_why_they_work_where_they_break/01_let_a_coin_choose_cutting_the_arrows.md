## Let a Coin Choose: Cutting the Arrows

### Advance Organizer

You can already spot a confounder and split data into slices to hold it fixed. Slicing has one hard limit: **you can only slice by something that was written down.** This unit gives you a tool that also handles the traits nobody recorded or even thought of.

Three refreshers:

- **Arrow sketches:** an arrow from A to B claims that wiggling A would shift B.
- **Like with like:** compare treated and untreated people inside the same slice, such as severe cases with severe cases.
- **Deal again:** repeat a chance process and the result changes from deal to deal.

Two plain-word definitions: the **treatment** is whatever you want the effect of (a program, a pill, a web page), and an **A/B test** is an experiment in which each app or website user is given version A or version B.

### Entry Prediction

> [!question] Commit before reading on  
> A clinic offered a back-pain program. Patients chose whether to join.
>
| Patients | Joined: recovered | Did not join: recovered |
| --- | --- | --- |
| Severe pain | 48 of 160 (30%) | 8 of 40 (20%) |
| Mild pain | 28 of 40 (70%) | 96 of 160 (60%) |
| **Everyone** | **76 of 200 (38%)** | **104 of 200 (52%)** |
>
> Now rewind. A coin flip decides who joins, for the same 400 patients. Of these, 200 have severe pain, and 120 sleep badly (nobody records sleep).
>
> 1. About how many severe patients land in the program?
> 2. About how many bad sleepers?
> 3. Will the program still look worse than no program?

> [!check]- Answer & Why
>
> 1. About 100 of the 200 severe patients.
> 2. About 60 of the 120 bad sleepers, even though nobody knows who they are.
> 3. No. It should look about 10 points better.
>
> The coin does not look at pain or sleep before it lands. Every patient has the same 1-in-2 chance of joining, so each kind of patient tends to split about evenly. "About" matters: one real round of flips will not split exactly.

### Intuition to Formalism

#### Step 1: Why the clinic study is broken

The table is **Simpson's paradox**. The program looks 10 points *better* inside each slice and 14 points *worse* for everyone pooled. The cause is unequal case mix: 160 of the 200 joiners were severe, against 40 of the 200 non-joiners.

That arithmetic assumes severity is the only thing that differs. Now suppose bad sleepers were also keener to join, and bad sleep slows recovery. Then even the sliced numbers are off, and you cannot repair them, because there is no sleep column to slice by.

#### Step 2: Take the choice away from the patients

Flip a coin for each patient: heads joins, tails does not. On average over many repeats, each group gets 100 severe and 100 mild patients. Using the same recovery rates:

| Group (average mix) | Severe recover | Mild recover | Total |
| --- | --- | --- | --- |
| Program | 30 of 100 | 70 of 100 | **100 of 200 = 50%** |
| No program | 20 of 100 | 60 of 100 | **80 of 200 = 40%** |

The simple pooled comparison now shows +10 points, which is the true effect.

In the picture below, each badge is a trait a patient carries. When **patients choose**, triangle (severe pain) and circle (poor sleep) badges pile up in the **program queue**. When a **coin decides**, both kinds spread across the program and no-program queues, roughly but not perfectly.

<!-- tapestry-visual:start id=ch07.it01.v1 -->
![Left: people choose their own queue and most badge wearers end up in the program queue. Right: a coin sends people into two queues and both kinds of badge appear in similar, not identical, numbers.](Attachments/ch07_it01_v1.jpg)
*Self-choice lets traits pile up on one side. A coin spreads them out, close to evenly but not exactly.*
<!-- tapestry-visual:end id=ch07.it01.v1 -->

#### Step 3: The same move as a sketch

**Before (patients choose):**

```mermaid
graph TD
  S[Severe pain] --> T[Joins program]
  S --> R[Recovers]
  H[Poor sleep, unrecorded] --> T
  H --> R
  T --> R
```

**After (coin decides):**

```mermaid
graph TD
  C[Coin flip] --> T[Joins program]
  S[Severe pain] --> R[Recovers]
  H[Poor sleep, unrecorded] --> R
  T --> R
```

Pain and sleep **still affect recovery**. What vanished is their say over who joins, so the fork through each of them is broken.

#### Step 4: The rule

- **Random assignment:** a chance device alone decides who gets which treatment.
- **Cutting arrows into treatment:** because chance decides, no trait of the person can. Erase every arrow into the treatment and draw one from the coin.
- **Hidden traits balance on average:** across many possible deals, each group gets the same mix of every earlier trait, measured or not. In any one deal, the differences are luck.

#### Worked example: a study-reminder app

An app reports that learners who turned reminders on finished the course far more often. Of 2,000 learners, half are keen and half casual, and the app records neither. Without reminders, 60% of keen and 20% of casual learners finish. Suppose reminders truly add 5 points to each.

| Move | Result | Why this move |
| --- | --- | --- |
| 1. Sketch it | Keenness → reminders; keenness → finishing | Keenness is a common cause, so a confounder. |
| 2. Read the self-chosen data | On: 800 keen + 200 casual give 520 + 50 = **57%**. Off: 200 keen + 800 casual give 120 + 160 = **28%** | The 29-point gap mixes the reminder effect with who chose it. |
| 3. Redraw with a coin | Erase keenness → reminders; add coin → reminders | The learner no longer decides. |
| 4. Predict the average mix | 500 keen + 500 casual in each group | The coin cannot see keenness. |
| 5. Recompute | On: 325 + 125 = **45%**. Off: 300 + 100 = **40%** | The mix now matches, leaving the 5-point effect. |
| 6. Name what remains | Luck | Each percentage, from about 1,000 people, has a margin of roughly $1/\sqrt{1000}$, about 3 points. |

Here self-choice **inflated** the effect. In the clinic it **flipped** it.

#### Faded example: your turn

> [!question] Complete the redraw  
> Teachers choose who attends a reading club. They send 80 of the 100 struggling readers and 20 of the 100 strong readers. Without the club, 30% of struggling and 80% of strong readers pass a test. The club truly adds 10 points to each. Also, 60 of the 200 pupils have few books at home, which nobody records.
>
> Pooled result today: club 50% pass, no club 70%.
>
> Now 100 pupils are drawn by lottery for the club.
>
> 1. Which arrows into "attends club" do you erase?
> 2. On average, how many struggling readers and few-books pupils are in each group?
> 3. What pass rates do you expect in each group?

> [!check]- Answer & Why
>
> 1. Erase reading level → club (through the teachers' choice) and any arrow from home books → club. Draw lottery → club. Keep the arrows into passing.
> 2. 50 struggling and 30 few-books pupils in each, because every pupil has the same chance of being drawn.
> 3. Club: $20 + 45 = 65\%$. No club: $15 + 40 = 55\%$. The +10 appears without slicing. The old −20 came from teachers sending weaker readers.

### First-Principles Mechanism & Misconceptions

A confounder needs **two** arrows: one into treatment and one into outcome. Slicing works by holding the confounder fixed, so you must know it and record it. That includes adjustment done by software, often reported as "regression". A coin removes the arrow into treatment for every earlier trait at once, so you need no list of suspects.

#### Misconception 1: "Randomized groups are identical"

> [!question] Predict  
> A trial has 8 patients, 4 of them severe. You flip a coin for each. What is the chance that all 4 severe patients join the program?

> [!check]- Answer & Why  
> $\frac12 \times \frac12 \times \frac12 \times \frac12 = \frac1{16}$. The flips are independent, so the chances multiply. A completely lopsided split is uncommon but entirely possible.

**Refute:** even the 400-patient trial can deal 110 severe patients to the program and 90 to no program. With the same recovery rates, that gives 48% against 42%, a 6-point gap where the truth is 10.

**Repair:** random assignment makes the *procedure* fair, not each deal equal. Larger trials make lopsided shares less likely:

| Severe patients being dealt | Rough luck margin on the share joining |
| --- | --- |
| 4 | 50% ± 50 points |
| 100 | 50% ± 10 points |
| 400 | 50% ± 5 points |
| 10,000 | 50% ± 1 point |

#### Misconception 2: "Random sampling and random assignment are the same"

> [!question] Predict  
> A survey picks 50,000 adults at random and finds that coffee drinkers sleep less. Does the random picking show that coffee cuts sleep?

> [!check]- Answer & Why  
> No. Chance decided who was *surveyed*, not who *drinks coffee*. Long work hours could still push people toward coffee and away from sleep.

**Refute and repair:** the two coins act at different doors.

|  | Random sampling | Random assignment |
| --- | --- | --- |
| Chance decides | Who gets into the study | Who gets which treatment |
| Makes alike, apart from luck | The sample and the list it was drawn from | The treatment groups |
| Helps you claim | "This describes that population" | "The treatment caused this difference" |
| Cuts arrows into treatment? | No | Yes |

A study can have either, both or neither. A coin-assigned trial of volunteers can support a causal claim about those volunteers, but the coin does not make them resemble everyone else.

#### Misconception 3: "A big enough study doesn't need a coin"

Run the self-chosen clinic study on 400,000 patients with the same habits of choosing. You still get about 38% against 52%, now with a tiny luck margin. That is **tight but wrong**: size shrinks noise and leaves bias untouched.

A small p-value does not rescue it. It says shuffling alone rarely produces such a gap. It cannot say *which* non-luck explanation is responsible: the program, severity or something else. Even in a coin-assigned trial, p < 0.05 does not make a claim true, since false positives happen.

#### Where the coin stops working

- **The flip must actually decide.** If a staff member can redo or override flips they dislike, their judgment is an arrow into treatment again.
- **Only the coin-decided thing is protected.** A test that deals page colors by chance supports claims about color. If the same data show that heavy clickers buy more, clicking was not dealt, so that link can still be confounded.
- **Luck remains.** You still need a compatible range, and small trials still swing widely.

### Contrasting Cases

| Case | Random sampling? | Random assignment? | What you can conclude |
| --- | --- | --- | --- |
| A shop's computer draws a random number to show each visitor the old or new checkout | No | **Yes** | A gap beyond luck is evidence the new checkout caused it, for these visitors. |
| A random sample of adults reports vitamin use and health | **Yes** | No | It describes the sampled population; healthy-user bias threatens "vitamins cause health". |
| 300 volunteers are dealt by coin to a new or usual exercise plan | No | **Yes** | It supports a causal claim for the volunteers. |
| **Non-example:** Monday patients get the program, Tuesday patients do not | No | **No** | The day could be linked to who shows up, such as workers or urgent cases. A schedule is not a chance device. |

"We didn't have any particular reason for who got what" is also not random assignment. Unnoticed habits can still steer the choice.

### Exit Check

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> A trial deals 600 people by coin. Nobody measured their genes. Why is this less of a worry than in a study where people chose their treatment?

> [!check]- Answer & Why  
> The coin does not consult genes, so genes have no arrow into group membership. Gene mixes match on average, and any difference in this deal is luck. Luck can be weighed with a p-value or compatible range. Under self-choice, genes might steer the choice itself, and more data would not remove that.

> [!question] 2. Discrimination  
> Which of these use random assignment?
>
> - A) Randomly dialled adults are asked about night shifts and sleep.
> - B) A computer deals 90 volunteers to a meditation app or a waiting list.
> - C) A manager gives a new sales script to the staff she expects to use it well.

> [!check]- Answer & Why  
> Only B. A uses random *sampling*, so who works nights was not dealt. In C the manager's expectation is an arrow into treatment, and skill probably affects both her choice and sales.

> [!question] 3. Novel transfer  
> A firm surveys a random sample of its staff. Those with standing desks report less back pain. The headline says "Standing desks cut back pain." Judge the claim, then redesign the study and say what your design changes in the sketch.

> [!check]- Answer & Why  
> The claim is not established. Fitness or seniority could affect both getting a desk and back pain, or pain could decide who asks for a desk (reverse causation). Random sampling fixes none of these.
>
> Redesign: among staff in the study, a lottery decides who gets a standing desk. This erases all arrows into "has standing desk", including the one from earlier back pain, and adds lottery → desk. Earlier traits then differ between groups only by luck.

> [!question] 4. Find two errors  
> "We flipped coins for 24 people per group, so the groups were identical. With p = 0.04, the effect is proven."

> [!check]- Answer & Why  
> First, coins balance on average, not in every deal, and 24 per group leaves plenty of room for lopsidedness. Second, p = 0.04 is not proof. A gap that large or larger can arise by shuffling alone about 4 times in 100. A small study that crosses the threshold may also overstate the effect (winner's curse).

> [!question] 5. Spiral link  
> (a) Ice cream sales and drownings rise together. If a coin decided who eats ice cream today, what would you expect? (b) In "I took it and got better", what does a coin-assigned comparison group supply?

> [!check]- Answer & Why  
> (a) The coin cuts summer heat → eating ice cream. Heat can still send people swimming, but eaters and non-eaters would have similar swimming exposure on average. If ice cream has no effect on drowning, the two groups' drowning risks should differ only by luck.
>
> (b) A stand-in for the road not taken. You still never see one person's individual effect, but the other group estimates what would have happened *on average* without the treatment.

### Retention Anchors

**Primitives**

- Random assignment: chance alone decides who gets what.
- Redraw: erase every arrow **into** treatment, add coin → treatment, keep the rest.
- Balance: on average, for recorded and unrecorded traits alike.

**Causal edges**

- Choice: trait → treatment and trait → outcome, which allows confounding.
- Coin: coin → treatment → outcome, while the trait still points to the outcome only.

**Refuted**

- "Randomized means identical." No: one deal can be lopsided by luck.
- "Random sample means random assignment." No: one picks who is studied, the other who is treated.
- "Bigger removes bias." No: it shrinks noise.
- "p < 0.05 means true." No: it speaks to how surprising the gap would be under luck alone.
