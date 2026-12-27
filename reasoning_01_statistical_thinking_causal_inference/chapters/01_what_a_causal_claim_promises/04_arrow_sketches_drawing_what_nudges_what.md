## Arrow Sketches: Drawing What Nudges What

### Advance Organizer

**Goal:** turn a study story into variables and arrows from memory, and say what every *missing* arrow claims.

**Refresher (ch01.it03):** "90% recovered!" means little until a comparison group stands in for what would have happened otherwise.

**When to use this procedure:** whenever a headline, A/B test report (two versions of something, compared) or study summary says one thing *changes*, *raises*, *cuts* or *improves* another.

**Spiral link (ch01.it02):** "I took it and got better" never showed the road not taken. A sketch records which roads you claim would differ.

> [!question] Entry Prediction  
> On days when more umbrellas are out, more rain tends to fall. A shop hands out 500 free umbrellas on a dry morning.
>
> 1. What happens to the chance of rain?
> 2. A classmate draws `Umbrellas — Rain` as a plain line meaning "these go together." What important fact does that line leave out?

> [!check]- Answer & Why
>
> 1. **Nothing changes.** Opening umbrellas does not reach into the sky.
> 2. It leaves out **which one responds when you change the other**. Making it rain would bring out umbrellas. Bringing out umbrellas would not make it rain. "Go together" reads the same in both directions, so a plain line cannot hold this difference.

### Conceptual Why + Worked Example

#### From "goes with" to "would shift"

To **wiggle** something means to imagine reaching in and changing it yourself. This is intervening, as opposed to observing.

A **causal arrow** `X → Y` claims that *if you wiggled X, Y would shift, at least for some units.* (A unit is one person, day, school or other thing being studied.)

<!-- tapestry-visual:start id=ch01.it04.v1 -->
![Turning on rain makes people open umbrellas, but opening umbrellas under a clear sky brings no rain.](Attachments/ch01_it04_v1.jpg)
*An arrow runs from the thing you change to the thing that responds.*
<!-- tapestry-visual:end id=ch01.it04.v1 -->

In the picture, the **hand** stands for your wiggle and the **response** stands for what the arrow promises. The picture breaks in two places: nobody has a real rain dial, so the wiggle is often only imagined, and many real causes shift only some units.

So an arrow does **not** mean "these two are correlated." Correlation (association) is something you *see*. An arrow is a claim about what would happen if you *did* something.

#### A broken study

> **"Flashcard app raises pass rates!"** Researchers watched 200 students. Of 100 app users, 70 passed. Of 100 non-users, 50 passed.

The gap is $70\% - 50\% = 20$ percentage points, and users' pass rate is 40% higher in relative terms. But students chose whether to use the app. The study **observed** and never wiggled. The arrow in the headline is something the writer added.

To judge it, first draw exactly what it would have to mean.

#### The five-step procedure

| Step | Do this | Why it works |
| --- | --- | --- |
| 1. Name | State the unit, then list the variables (things that can differ) | An arrow needs two clear things to connect |
| 2. Wiggle | For each pair, ask both ways: "If I changed X and pinned the other listed variables, would Y shift?" | Pinning separates a direct push from one passed along through another variable |
| 3. Draw | "Yes" gets an arrow. "No" both ways gets a gap | The sketch now holds your story |
| 4. Read gaps | Say each gap aloud as a claim | A gap is easy to overlook |
| 5. Check | Did the study wiggle the headline's cause, or only watch it? | This shows what the design supports and what you merely assumed |

#### Worked example

**Step 1.** The unit is one student. The story to test is "the app gets students to do more practice questions, practice helps them pass, and sleep also helps them pass." The variables are App use, Practice, Sleep and Pass.

**Steps 2 and 3.** Four variables make six pairs.

| Pair | Story's answer | Reason inside the story |
| --- | --- | --- |
| App, Practice | `App → Practice` | The app prompts more questions |
| Practice, Pass | `Practice → Pass` | Rehearsal builds skill |
| Sleep, Pass | `Sleep → Pass` | Rest helps recall |
| App, Pass | Gap | The app helps *only through* practice |
| App, Sleep | Gap | Neither one changes the other |
| Practice, Sleep | Gap | Neither one changes the other |

```mermaid
flowchart LR
  A[App use] --> P[Practice questions]
  P --> E[Exam pass]
  S[Sleep] --> E
```

This sketch is a **causal diagram**, also called a **DAG** (directed acyclic graph). *Directed* means each link has an arrowhead. *Acyclic* means that following arrowheads never brings you back to where you started.

You can follow arrows from App to Practice to Pass, so the story says changing app use can change passing.

**Step 4: a missing arrow is itself an assumption.** A gap does not mean "we didn't look" or "not sure." It says "no direct effect here."

- `App, Pass`: with practice pinned, giving or removing the app would not change passing. This would be wrong if the app's explanations teach something by themselves.
- `App, Sleep`: changing app use would not change sleep, and changing sleep would not change app use. Late-night phone use could make the first half wrong.
- `Practice, Sleep`: neither changes the other. A sensible person could dispute this, since extra practice might cut into sleep.

**Step 5.** Nobody wiggled app use. The 20-point gap is real as a description, but it does not by itself establish the trail of arrows.

> [!question] Quick check  
> The researchers now watch 200,000 students the same way and get 70% versus 50% again. Are the arrows proven?

> [!check]- Answer & Why  
> **No.** You now have far more records of students who *chose*. You still have no record of what happens when app use is changed for them. More of the same kind of watching does not turn "goes with" into "would shift."

### Faded Example

> **A/B test:** a delivery company flipped a coin for each of 2,000 users to decide who saw an estimated arrival time. Of 1,000 who saw it, 300 ordered again. Of 1,000 who did not, 250 ordered again.

The story: seeing the time lowers worry while waiting, less worry leads to reordering, and a higher delivery fee discourages reordering.

The unit is one user. Two arrows are filled in for you.

```mermaid
flowchart LR
  C[Coin flip] --> T[Sees arrival time]
  W[Worry while waiting]
  F[Delivery fee] --> R[Reorders]
```

> [!question] Fill the missing steps
>
> 1. Draw the two remaining arrows.
> 2. Turn these gaps into sentences: `Fee, Sees time` and `Sees time, Reorders`.
> 3. Which of those two gaps does the coin flip support?
> 4. Compare the reorder rates in percentage points and in relative terms.

> [!check]- Answer & Why
>
> 1. `Sees time → Worry` and `Worry → Reorders`. The whole sketch is `Coin → Sees time → Worry → Reorders ← Fee`. The arrows mean "would shift"; they do not show up or down. The story supplies that: seeing the time *lowers* worry.
> 2. **Fee, Sees time:** changing the fee would not change who sees the time, and seeing the time would not change the fee. **Sees time, Reorders:** with worry pinned, showing the time would not change reordering.
> 3. **Only the first, and only its "fee does not change who sees it" half.** The coin alone decides who sees the time, so nothing about the user or order gets a say. The coin does *not* show that the effect travels only through worry. Seeing the time might also help people plan meals.
> 4. $30\% - 25\% = 5$ percentage points. Relative to 25%, that is 20% higher.
>
> **Why this matters:** an experiment can support "showing the time changes reordering" while leaving "because it reduces worry" unproven.

### Boundary Conditions & Failure Modes

#### What an arrow does not say

- **Not how much, and not up or down.** `Sleep → Pass` says only that changing sleep would shift passing.
- **Not that everyone responds.** An individual effect is never directly seen. A comparison of groups speaks to the average causal effect.
- **Not that the arrow is true.** Your sketch records a story. Drawing it neatly adds no evidence.

#### Where the procedure struggles

- **Vague variables.** "Change someone's lifestyle" could mean many things. Name something specific, such as minutes walked per day.
- **Things left off the list.** A sketch speaks only about what is on it. Ask what you omitted.
- **Stories that run in a circle.** A DAG does not allow a trail of arrows back to its start, so this sketch cannot hold such a story as told.

#### By type of study

| Study | What it can support | Where to stay careful |
| --- | --- | --- |
| **Coin-flip experiment** (randomized trial) | Nothing about the units pushes them into their assigned group | Being *offered* an app differs from *using* it; results concern the people and version tested |
| **Natural experiment** (a lottery or outside rule does the deciding, without researchers arranging it for the study) | Similar support, *if* the deciding really was outside people's influence | That "if" must be argued, for example by checking whether people could get around the rule |
| **Regression headline** ("each extra hour of sleep goes with 4 more points") | A described pattern: how one number tends to differ as another differs | The calculation does not choose your arrows; watching alone did not wiggle sleep |

### Exit Check (Unassisted Problem & Transfer)

Cover the examples above and work from memory.

> [!question] Unassisted problem  
> **Headline:** "Each extra daily cup of coffee goes with 2 more tasks finished, survey of 5,000 office workers finds."
>
> The writer's story is that coffee raises alertness, alertness raises the number of tasks finished, and office noise lowers it.
>
> Name the unit and variables, draw the arrows, state every gap as a claim, pick one gap you would dispute, and say whether the headline's cause was wiggled.

> [!check]- Answer & Why  
> **Unit:** one office worker. **Variables:** cups of coffee, alertness, office noise, tasks finished.
>
> **Sketch:** `Coffee → Alertness → Tasks ← Noise`
>
> **Three gaps** (four variables make six pairs, and three have arrows):
>
> - `Coffee, Tasks`: with alertness pinned, changing coffee would not change tasks finished.
> - `Coffee, Noise`: neither changes the other.
> - `Alertness, Noise`: neither changes the other.
>
> **A fair dispute:** noise might change alertness, which would call for `Noise → Alertness`. Another defensible choice is a direct `Coffee → Tasks`, if a coffee break itself helps people reorganize their work.
>
> **Wiggled?** No. This was a survey, so people chose their own coffee. Surveying 5,000 people does not change that, and "2 more tasks" is a described pattern, not a promise about your next cup.

> [!question] Transfer: a new setting  
> A city lottery picks which streets get brighter lamps first. A report says: "Brighter lamps bring more people outdoors, and more people outdoors means fewer thefts."
>
> 1. Sketch the story, including the lottery.
> 2. A resident says, "Thieves avoid light even on an empty street." Which claim in your sketch does this challenge?
> 3. Lit streets had fewer thefts. Does the lottery prove the route through people outdoors?

> [!check]- Answer & Why
>
> 1. `Lottery → Brightness → People outdoors → Thefts`
> 2. It challenges the **missing** `Brightness → Thefts` arrow. That gap claims that with the number of people outdoors pinned, brighter lamps would not change thefts.
> 3. **No.** The lottery supports the claim that nothing else about a street decided whether it got lamps first. That helps in judging whether lamps changed thefts. It does not show *how* they did so; the direct route could be doing some or all of the work.

### Retention Anchors

**Decision triggers**

- You read *raises, cuts, boosts* or *leads to*: list variables and draw.
- You see two things that "go together": ask what would happen if you changed each one.
- You see a gap: finish the sentence "Changing ___ would not change ___ with the others pinned."

**Invariants**

- An arrow means "changing the tail would shift the head, for at least some units."
- A missing arrow is a claim you must be willing to defend.
- The arrows come from your story and the study's design, not from the size of a number.

**Error traps**

- Reading an arrow as "correlated with."
- Reading a gap as "unknown."
- Treating a bigger watched sample as if it were an experiment.
- Letting a coin flip or lottery vouch for arrows further down the chain.

**Recall drill:** without looking, say the five steps (*name, wiggle, draw, read gaps, check*), then redraw the flashcard sketch and state its three gaps.

**Next Steps:** ch01.it05, *Breakfast and Grades*, takes one observed link and asks what different arrow stories could produce it.
