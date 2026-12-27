## Stress and Sleep: Loops That Unroll Over Time

### Advance Organizer

In **Breakfast and Grades**, one link between two things could be told as several rival stories: A causes B, B causes A (reverse causation), a common cause drives both, or coincidence or filtered data produced the pattern.

This unit handles a harder case: **what if A causes B and B also causes A?** Stress can disturb sleep, and poor sleep can raise stress. Asking "which one is the cause?" then has no single answer.

The fix is to add **time** to your arrow sketch. This also exposes a tempting shortcut, "it happened first, so it caused it."

All names, diaries, and counts below are invented for teaching.

> [!question] Entry Prediction  
> Mia sleeps only 5 hours on Sunday night. On Monday she rates her stress 8 out of 10. Her friend says, "The bad sleep came first, so it caused the stress."
>
> Is the friend (A) right, (B) wrong, because stress must have caused the bad sleep, or (C) unable to tell from this timing alone? Commit to one and give your reason.

> [!check]- Answer & Why  
> **(C).** Sunday's sleep cannot have been caused by Monday's stress, because causes do not work backward in time. But two other stories remain open. Mia may already have been stressed on Saturday, or something else, such as a deadline, may be affecting both her sleep and her stress.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete diary

| When | What Mia recorded |
| --- | --- |
| Sunday night | slept 5 hours |
| Monday daytime | stress 8 out of 10 |
| Monday night | slept 5 hours |
| Tuesday daytime | stress 9 out of 10 |
| Tuesday night | slept 4 hours |

Mia says, "I'm stressed, so I sleep badly, so I get more stressed." This is a **feedback loop**: two or more things nudge each other, so a change in one can travel around and come back to affect it again.

#### Step 2: The loop sketch

Recall that a causal arrow means "wiggling this would shift that."

```mermaid
flowchart LR
    A["Stress"] -->|"more stress can cut sleep"| B["Sleep"]
    B -->|"less sleep can raise stress"| A
```

This sketch is a fair summary, but it has a problem. A causal diagram (DAG) does not allow you to follow arrows and arrive back where you started. Here you can: Stress, Sleep, Stress.

#### Step 3: Unroll it

Monday's stress and Tuesday's stress are different measurements at different times. Give each one its own box.

```mermaid
flowchart LR
    Z0["Sleep<br/>Sunday night"] --> S1["Stress<br/>Monday"]
    S1 --> Z1["Sleep<br/>Monday night"]
    Z1 --> S2["Stress<br/>Tuesday"]
    S2 --> Z2["Sleep<br/>Tuesday night"]
    S1 --> S2
```

This is a **time-unrolled diagram**: each variable gets a separate box for each time, and every arrow points from earlier to later. The loop is still there as a repeating zigzag, but no path leads back to its starting box.

The arrow from Monday's stress to Tuesday's stress says that stress can also carry over directly from one day to the next.

These arrows are **claims about how Mia works**. Writing the diary down does not prove them.

#### Step 4: The general rule

1. Stamp each variable with a time.
2. Draw arrows only forward in time.
3. Before believing "earlier A caused later B," check for **an even earlier B** and for **a common cause**.

The third check matters because **coming first is needed but not enough**. A cause has to come before its effect, but coming before something does not make it a cause.

### First-Principles Mechanism & Misconceptions

#### Why order matters, and why it falls short

A cause works by changing what happens next. Changing something today cannot alter what already happened yesterday. So timing can **rule out** an arrow that would point backward.

Timing cannot **rule in** an arrow. Countless things happen before Tuesday's stress: Mia's breakfast, a neighbor's dog barking, a bus arriving. Most have no effect on it.

#### Predict, refute, repair

> [!question] Predict  
> A barometer (a dial that shows air pressure) drops, and a few hours later a storm arrives. This happens again and again. If you hold the needle up with your finger, will you stop the storm? What does this say about "whatever happens first must be the cause"?

> [!check]- Answer & Why  
> **No.** The needle moves first, yet moving it yourself does nothing to the weather.
>
> **Refute:** "First" does not mean "cause."
>
> **Repair:** An incoming weather system changes the air pressure early and brings rain later. It is a common cause with a fast effect and a slow effect. The fast one will always appear first.

The same thing can happen to Mia. Suppose a project is announced on Monday morning and is due Friday. She works late on Tuesday night, and her stress peaks on Thursday as the due date gets close.

```mermaid
flowchart LR
    D["Project announced<br/>Monday"] --> Z["Short sleep<br/>Tuesday night"]
    D --> S["High stress<br/>Thursday"]
```

Short sleep came first. In this story, though, forcing Mia to sleep longer on Tuesday would not change Thursday's stress. The missing arrow is the story's **assumption**, which still needs evidence.

#### Worked example: judging a headline

> **Headline:** "Short sleep on Monday leads to stress on Thursday. Sleep more to stress less!"

A diary study followed 200 students:

| Monday night sleep | High stress Thursday | Not high | Total |
| --- | --- | --- | --- |
| Under 6 hours | 48 | 32 | 80 |
| 6 hours or more | 30 | 90 | 120 |

**Step 1: Read the link.** High stress appeared in $48/80 = 60\%$ of short sleepers and $30/120 = 25\%$ of the others. The gap is 35 percentage points. *Why:* first confirm what pattern needs explaining.

**Step 2: Use the timing.** Thursday's stress cannot have caused Monday's sleep. *Why:* this removes one backward arrow.

**Step 3: Look for earlier stress.** Monday daytime stress could have cut Monday's sleep and also carried on to Thursday. *Why:* ruling out *Thursday* stress as the cause does not rule out *stress*.

**Step 4: Look for another common cause.** A project due Friday could shorten sleep and raise stress. Suppose 60 of the 80 short sleepers had one (75%), compared with 30 of the 120 others (25%). *Why:* apply the stand-in test. These groups would probably not have matched on stress anyway.

**Step 5: Give a verdict.** Short sleep **predicts** later stress in this study. The study does **not establish** that sleeping more would reduce it. It also does not show that sleep has no effect.

#### Where the boundaries are

- **Recording order can differ from event order.** Stress may begin long before anyone writes it down.
- **Expecting something is a present cause.** Friday's exam cannot reach back to Monday. *Knowing on Monday* about the exam can affect Monday's sleep.
- **Coarse timing hides the zigzag.** One weekly score for each variable cannot show which changed first within the week.
- **More people do not repair the design.** With 20,000 students instead of 200, you would measure the gap more steadily, but a common cause could still produce it.
- **Intervening helps.** You could let a coin flip decide who gets a sleep-support plan, then measure later stress. A real difference would be evidence about **plan to later stress**, probably working through sleep. It would not show that stress never affects sleep.

#### Faded example: coffee and sleep

An office log covers 200 workers:

| Monday coffee | Slept under 6 hours Monday night | Total |
| --- | --- | --- |
| 3 or more cups | 30 | 50 |
| Fewer than 3 cups | 30 | 150 |

The first step is done: short sleep occurred in $30/50 = 60\%$ of the heavier drinkers and $30/150 = 20\%$ of the others, a gap of 40 percentage points.

> [!question] Finish the analysis
>
> 1. Which backward arrow does timing rule out?
> 2. What earlier event could drive both Monday's coffee and Monday night's sleep?
> 3. What may you conclude?
> 4. Sketch the possible loop over time.

> [!check]- Answer & Why
>
> 1. Monday night's sleep cannot cause Monday daytime coffee, because it happens later.
> 2. A bad Sunday night is one candidate: it could lead to more coffee on Monday and also reflect a sleep problem that continues on Monday night. A deadline is another.
> 3. Coffee and later short sleep are associated. Coffee may well affect sleep, but this table alone does not show how much of the gap it causes.
> 4. Sunday sleep → Monday coffee → Monday sleep → Tuesday coffee. Each arrow is a claim to test.

### Contrasting Cases

| Case | What happens over time | Feedback loop? | Lesson |
| --- | --- | --- | --- |
| Piano practice and confidence | practice → confidence → more practice | Yes, if each really nudges the other | A loop can build on itself |
| Heater and room temperature | heater on → warmer room → heater off → cooler room → heater on | Yes | A loop can also push back against change |
| **Non-example:** barometer and storm | needle drops, then rain arrives | No | Order without a causal arrow between them |

The first two cases differ in direction: one builds, the other corrects. Both send an effect back to influence its source later. The barometer case has an order but no return path.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> How can stress and sleep affect each other while the time-unrolled diagram still has no loop?

> [!check]- Answer & Why  
> Each time gets its own box. Monday's stress affects Monday night's sleep, which affects **Tuesday's** stress. The influence returns to the same kind of variable, but at a later time, so it never returns to the same box.

> [!question] 2. Discrimination  
> Classify each proposed story as a feedback loop, a common cause, or a one-way arrow.
>
> - (a) Loneliness leads to late scrolling, which leads to more loneliness the next day.
> - (b) A heat wave is forecast. Shops stock extra fans, and days later people feel hot.
> - (c) A power cut switches off a fridge. The fridge does nothing to the power supply.

> [!check]- Answer & Why
>
> - **(a) Feedback loop:** the effect of loneliness comes back to influence later loneliness.
> - **(b) Common cause:** the approaching hot weather produces the forecast that prompts stocking, and later makes people hot. Stocking fans came first but did not cause the heat.
> - **(c) One-way arrow:** nothing returns from the fridge to the power supply.

> [!question] 3. Novel transfer  
> A software company sees support tickets rise, and two weeks later cancellations rise. A manager says, "Tickets came first, so filing tickets makes people cancel. Hide the ticket button." Judge the claim.

> [!check]- Answer & Why  
> Timing shows that the later cancellations did not cause the earlier tickets. It does not show that filing tickets caused cancellations. A buggy release could produce tickets quickly and cancellations later. Hiding the button would leave the bug in place and might frustrate users more. Check release history and look for earlier signs that customers already intended to leave.

> [!question] 4. Spiral link: arrow sketches  
> Mia's unrolled diagram has no arrow from Sunday night's sleep to Monday night's sleep. What does that omission assume? Is it safe?

> [!check]- Answer & Why  
> It assumes Sunday's sleep has no **direct** effect on Monday's sleep, so any effect must travel through Monday's stress or other drawn arrows. That may be false: a very short night could make someone sleepier the following night whatever their stress level. A missing arrow is a claim, so justify it or draw the arrow.

### Retention Anchors

**Primitives**

- **Feedback loop:** an influence travels around and comes back to affect its source later.
- **Time-unrolled diagram:** one box per variable per time, with arrows pointing forward.
- **Coming first is needed but not enough:** timing can rule out an arrow but cannot prove one.

**Causal moves**

- Stress now → sleep tonight → stress tomorrow is a proposed zigzag.
- A common cause can produce one effect early and another late.
- For "A came first," ask: **Was B already under way? What could drive both? What happens if we intervene on A?**

**Refuted**

- "Whatever happens first must be the cause." The barometer moves before the storm, but holding its needle does not stop the rain.
