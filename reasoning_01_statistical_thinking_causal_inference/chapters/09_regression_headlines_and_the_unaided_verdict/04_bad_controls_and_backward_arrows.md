## Bad Controls and Backward Arrows

### Advance Organizer

You are learning to judge **regression headlines**. A *regression* is the software recipe that produces fitted lines and adjusted slopes. You don't need to run one to judge what it claims.

You already have three tools:

- **"Controlling for Age":** to control for something is to compare people who are alike on it, then combine those comparisons.
- **Split or Pool?:** the causal arrows, not the table, decide whether splitting is right.
- **Inside the Hospital Door:** a collider has two causes, and looking only within it can create a link between them.

**The problem this unit solves:** reports often say "even after controlling for 12 factors," as if a longer list meant a stronger result. Some controls repair a comparison, some damage it, and none of them tells you which way the main arrow points.

All studies below are invented for practice.

> [!question] Entry Prediction  
> A lottery decides which students get free tutoring. Tutored students pass an exam more often. A second analyst then controls for "number of practice sets finished," and the tutoring advantage disappears.
>
> Which analysis better answers "Does tutoring raise passing?" Commit to the first or second before reading on.

> [!check]- Answer & Why  
> **The first.** The lottery already made the two groups comparable at the start. Practice sets are finished *after* tutoring begins, and finishing more of them may be exactly how tutoring helps. Holding them fixed removes the thing you are trying to measure.

### Concrete-to-Abstract Model

#### Case 1: The control that erases an effect

There are 200 students in each lottery group.

| Group | Finished the sets: passed | Did not finish: passed | Everyone: passed |
| --- | --- | --- | --- |
| Tutoring | 120 of 150 (80%) | 20 of 50 (40%) | **140 of 200 (70%)** |
| No tutoring | 40 of 50 (80%) | 60 of 150 (40%) | **100 of 200 (50%)** |

Read down the last column: tutoring adds 20 percentage points. Now read down either middle column: the difference is zero.

The arithmetic is right both times. Tutoring moved students from the 40% column into the 80% column: 150 finished instead of 50. Comparing only within a column hides that movement.

```mermaid
graph LR
  L["Lottery"] --> T["Tutoring"]
  T --> P["Practice sets finished"]
  P --> Y["Pass the exam"]
```

**Mediator as a bad control:** a mediator is a middle step on the route from cause to outcome. If you want the *whole* effect, do not hold it fixed.

If tutoring also helped by a second route, holding practice sets fixed would leave a difference, but not the whole one. Even that leftover can mislead if something hidden, such as motivation, affects both finishing and passing. This table assumes nothing like that.

#### Case 2: The control that invents a link

A school has 400 students. Half take music lessons, and half are strong at math. In this school the two are unrelated: 50% are strong at math with or without lessons. A scholarship favors students who have either strength.

A report now "controls for scholarship status":

| Slice | Music lessons: strong at math | No lessons: strong at math | Difference |
| --- | --- | --- | --- |
| Scholarship | 80 of 130 (62%) | 50 of 70 (71%) | about −10 points |
| No scholarship | 20 of 70 (29%) | 50 of 130 (38%) | about −10 points |
| **Everyone, unsplit** | 100 of 200 (50%) | 100 of 200 (50%) | **0** |

```mermaid
graph LR
  M["Music lessons"] --> S["Scholarship"]
  A["Math skill"] --> S
```

Why does a link appear? Among scholarship winners, a student *without* music lessons needed some other route in, often math. So winners without lessons look stronger at math. The lessons did nothing to anyone's math.

**Collider as a bad control:** holding fixed a shared effect can create a link that was not there, or distort a real one. At the hospital door, the filter decided who got into the data. Here everyone is in the data, but slicing does the same damage.

#### Case 3: The arrow that controls cannot turn around

Headline: "Sleep apps linked to worse sleep, even after controlling for age, job, and income."

```mermaid
graph LR
  A["Uses a sleep app"] -.->|"headline's story"| B["Poor sleep"]
  B -->|"rival story"| A
```

**Reverse causation hiding in a regression:** people who already sleep badly may be the ones who download the app. You met this rival in *Breakfast and Grades*. A regression does not remove it. A slope says how two things go together after the chosen adjustments, but it carries no arrowhead. Typing "sleep" in as the outcome does not make it the effect.

Checking which came first helps. It is not enough on its own, since a shared cause could still produce both.

#### The invariant

**Judge a control by the arrows touching it, not by its name or by how much it changes the answer.** Here X is the suspected cause, Y is the outcome, and Z is the control.

| Role of Z | Sketch | Hold Z fixed? | What a wrong choice does |
| --- | --- | --- | --- |
| Confounder | X ← Z → Y | Yes | Leaving it out mixes Z's influence into the answer |
| Mediator | X → Z → Y | No, for the whole effect | Holding it erases part or all of the effect |
| Collider | X → Z ← Y | No | Holding it manufactures or distorts a link |

A collider need not be caused by X and Y directly. It can be caused by things *linked to* each of them.

Use three moves:

1. **Sketch** the question, X → Y, and add each listed control with its arrows.
2. **Sort** each control as confounder, mediator, collider, or something else.
3. **Flip** the main arrow and ask whether a believable story runs from Y to X.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

> "Cycling to work does not lower blood pressure, study of 80,000 adults finds. Results controlled for age, income, and current body weight."

**Step 1: State the question.** Does taking up cycling change blood pressure by *any* route? "Does not lower" is a claim about the whole effect.

**Step 2: Sketch it,** with weight split by time.

```mermaid
graph LR
  G["Age"] --> C["Cycling"]
  G --> B["Blood pressure"]
  I["Income"] --> C
  I --> B
  W0["Weight before cycling"] --> C
  W0 --> W1["Current weight"]
  C --> W1
  W1 --> B
  C --> B
```

**Step 3: Sort the controls.**

- **Age: hold it.** It can affect both who cycles and blood pressure, so it is a confounder.
- **Income: hold it,** on the assumption that it shapes both commuting choices and health.
- **Current weight: do not hold it.** Cycling may change weight, which changes blood pressure, so it is a mediator.
- **Earlier weight: should be held, but was not listed.** It may affect who starts cycling and later blood pressure.

The same measurement, weight, plays different roles at different times.

**Step 4: Flip the arrow.** Could blood pressure affect cycling? Yes. If people with high readings are told to avoid hard exercise, cyclists will look healthier than cycling made them. If high readings push people to *start* cycling, a real benefit will be hidden.

**Step 5: Rewrite the claim.** "Among adults alike in age, income, and current weight, cycling showed little link with blood pressure." That sentence does not support "cycling does not lower it," because one route was blocked and the direction of the arrow was not settled.

#### Your turn

> [!question] Faded Practice  
> "Staff who use the company gym take fewer sick days." The analysis controls for:
>
> - **Job type** (done for you: it can affect both gym access and illness, so it is a confounder and should be held).
> - **Wellness Star award,** which is more likely for people with high gym use *or* few sick days.
>
> Complete the rest: (a) What role does the award play? (b) Which way is holding it likely to tilt the result? (c) Tell a backward-arrow story.

> [!check]- Answer & Why  
> **(a) Collider.** Gym use and few sick days both feed into the award. Do not hold it fixed.
>
> **(b) It will likely shrink, hide, or even reverse a gym benefit.** A winner who rarely used the gym probably qualified through few sick days. That makes non-users look healthy within the winners. The exact tilt depends on how the award is given out.
>
> **(c)** Ill or injured staff may stop going to the gym. Then sick days cause low gym use, which would make the gym look more protective than it is.
>
> Notice that (b) and (c) push in opposite directions. Removing the bad control does not settle the arrow.

#### Misconception repair

**"A regression with more controls is more causal."** Both tables disprove it. One added control turned a real 20-point effect into 0. Another turned no link into a 10-point gap. A control earns its place from the diagram. Keep the good ones: dropping every control would leave confounding in place.

**"A huge sample will fix it."** Give the tutoring study 20,000 students per group, with the same percentages. The rough luck margin, $1/\sqrt{n}$, falls from about 7 points to about 0.7 points. The within-column difference is still zero. You now have a much more precise answer to the wrong question.

**"p < 0.05 means the claim is true."** A large enough version of the music study could easily pass that threshold. The p-value asks how often shuffling alone would give a link this large. It does not say whether an arrow caused the link or your control created it.

**"They're linked, so one causes the other."** The sleep-app link can be perfectly real while the headline's arrow is backward.

#### Where stronger designs stop protecting you

| Design | What it can protect against | Where the protection ends |
| --- | --- | --- |
| Randomized trial | Confounding and backward arrows into assignment | Holding or filtering on things that happen *after* assignment can break it |
| Natural experiment | The same, if assignment really is "as-if random" | A second change at the same time can mislead; the effect applies to those the nudge moved or those near the cutoff |
| Regression on observed data | Confounders that are listed and well measured | Unmeasured confounders, bad controls, and backward arrows can remain |

A variable fixed before X began cannot be a mediator of X's effect. It *could* still be a collider of two hidden causes, so timing is a useful clue rather than a proof.

### Exit Check (Production & Transfer)

> [!question] Explain it  
> A friend says, "Controlling for something can't hurt. At worst it does nothing." In two or three sentences, explain the error using arrows.

> [!check]- Answer & Why  
> A sample answer: "If the control is a middle step (X → Z → Y), holding it fixed removes the effect that travels through it. If it is a shared effect (X → Z ← Y), holding it fixed can create a link that neither variable caused."
>
> A complete answer names *what changes* in each case. Saying only "some controls are bad" does not explain why.

> [!question] Apply it  
> "Weekly manager check-ins drive people out: teams with them have more resignations." The analysis controlled for **department** and **team morale measured after check-ins began**.
>
> Sort both controls, check the arrow, and say whether the word "drive" is supported.

> [!check]- Answer & Why  
> **Department:** a plausible confounder, since departments may differ in both check-in habits and turnover. Hold it.
>
> **Morale:** do not hold it for the whole effect. Check-ins may change morale, which may change resignations (a mediator). Resignations may also lower morale, which would make morale a collider as well.
>
> **Arrow:** managers may *start* check-ins because people are already leaving. Resignation counts from before the check-ins began bear directly on this.
>
> **"Drive" is not supported** by this analysis. That does not show check-ins are harmless or helpful. It shows that this comparison does not establish the claimed arrow.

### Retention Anchors

**Three moves:** sketch, sort the controls, flip the main arrow.

**Three shapes:**

- X ← **Z** → Y: confounder, hold it.
- X → **Z** → Y: mediator, leave it free for the whole effect.
- X → **Z** ← Y: collider, leave it alone.

**Backward arrow:** if Y → X is believable, adding controls does not by itself rule it out.

**Boundaries:**

- Your sorting is only as good as your diagram, and every missing arrow is an assumption.
- One measurement can play different roles depending on *when* it was taken.
- Large samples and small p-values do not repair a wrong diagram.
