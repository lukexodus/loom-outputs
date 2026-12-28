## When the Rescue Makes It Later

### Advance Organizer

In **Why Projects Run Late**, you have traced delay to chains of dependent tasks, merge points, multitasking and shared people. This unit covers what happens next: someone notices the project is late and tries to rescue it.

Three common rescues are **adding people**, **working overtime** (hours beyond the normal week) and **cutting corners** (skipping steps such as checks). Each can help. Each can also feed a loop that makes the project later.

**Two refreshers:**

- **Reading Loop Fingerprints on a Graph:** the shape of a graph over time hints at the loop behind it, such as runaway growth, goal-seeking or delayed oscillation.
- **Shared People and a Shared Buffer:** people needed by several tasks can set the longest chain, and use of the shared time buffer warns you that the finish date is in danger.

> [!question] Entry Prediction  
> Four experienced people finish 5 work items each per week. There are 60 items left, so 3 weeks of work. On Monday, the manager adds 4 capable newcomers who don't know this project.
>
> Will the project finish **sooner than, at, or later than** 3 weeks? Write down your answer and one reason.

> [!check]- Answer & Why  
> In the model below, it finishes in about **3.4 weeks, which is later**. The newcomers need teaching before they produce much, and the teachers are the people who were producing. If you said "sooner", check whether you counted what the newcomers *cost* as well as what they add.

---

### Intuition to Formalism (Concreteness Fading)

#### Rescue 1: add people

Two new costs appear when people join.

- **Onboarding** is getting a new person able to do useful work: explaining, showing, answering questions, checking early attempts. It takes time from the experienced people ("veterans").
- **Coordination** is the effort of keeping everyone's work fitting together: meetings, handoffs, "who is changing this part?"

Together, this lost time is called **onboarding and coordination drag**. "Drag" means something that slows you down.

**Worked example.** These numbers are invented to show the mechanism. Assume work flows evenly within each week, and ignore mistakes for now.

| Week | Veterans' output | Newcomers' output | Team total | Why |
| --- | --- | --- | --- | --- |
| 1 | 10 | 0 | **10** | Veterans spend half their time teaching |
| 2 | 12 | 4 | **16** | Newcomers start on easy items |
| 3 | 14 | 8 | **22** | Less teaching is needed |
| 4 | 16 | 12 | **28** | Newcomers are nearly up to speed |
| 5 onward | 16 | 16 | **32** | Teaching ends, coordination cost stays |

Eight people end up producing 32 per week, not 40. The onboarding cost fades. The coordination cost does not.

Now compare **running totals**: all items finished so far.

| End of week | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| No rescue (20 per week) | 20 | 40 | 60 | 80 | 100 | 120 |
| With rescue | 10 | 26 | 48 | 76 | 108 | 140 |
| Rescue ahead or behind | −10 | −14 | −12 | −4 | **+8** | **+20** |

**Read it step by step:**

1. **Weeks 1–2:** the rescue falls further behind, because teaching costs more than newcomers produce.
2. **Weeks 3–4:** the team now beats 20 per week, but it is still repaying the earlier loss.
3. **During week 5:** the rescue catches up, about $4\tfrac{1}{3}$ weeks after it began. This is the **break-even point**.
4. **Decision:** with 60 items left, you finish before break-even, so the rescue hurts (3.4 weeks instead of 3). With 240 items left, it helps (about 9.1 weeks instead of 12).

The same rescue gives opposite results. The difference is **how much work remains**.

#### The structure behind the table

In the diagram, "+" means the two things move in the same direction, and "−" means they move in opposite directions.

```mermaid
flowchart LR
    G["Schedule gap"] -->|"+"| H["People added"]
    H -->|"+ after delay"| N["Newcomer output"]
    N -->|"−"| G
    H -->|"+"| T["Teaching and coordinating"]
    T -->|"−"| V["Veteran output"]
    V -->|"−"| G
```

- **Gap → people → newcomer output → gap** has one "−" link. It is a **balancing loop** that shrinks the gap, but slowly.
- **Gap → people → teaching → veteran output → gap** has two "−" links. It is a **reinforcing loop** that widens the gap, and it starts at once.

The tendency for extra people to delay a late software project is known as **Brooks's law**, after Fred Brooks's book *The Mythical Man-Month* (1975). Treat it as a warning about this loop, not as something that always happens.

#### Your turn: a faded example

> [!question] Complete the calculation  
> Six veterans normally finish 30 items per week. Three newcomers join.
>
| Week | Veterans' total | Each newcomer |
| --- | --- | --- |
| 1 | 21 | 0 |
| 2 | 24 | 2 |
| 3 | 27 | 3 |
| 4 onward | 27 | 5 |
>
> Week 1 is done for you: $21 + (3 \times 0) = 21$.
>
> 1. Find the team totals for weeks 2, 3 and 4.
> 2. When do 90 items finish, with and without the rescue?
> 3. When do 210 items finish, with and without the rescue?

> [!check]- Answer & Why
>
> 1. Week 2: $24 + 6 = 30$. Week 3: $27 + 9 = 36$. Week 4 onward: $27 + 15 = 42$.
> 2. Running totals are 21, 51, 87, 129. For 90 items, 3 remain after week 3, so the finish is $3 + 3/42 \approx 3.1$ weeks. Without the rescue it is $90/30 = 3$ weeks. The rescue is **slightly worse**.
> 3. Totals continue to 171 after week 5. The 39 remaining take $39/42 \approx 0.9$ week, for about **5.9 weeks**. Without the rescue it is $210/30 = 7$ weeks. The rescue **helps**.
>
> **Why:** a higher final weekly rate matters only if enough work remains to repay the early loss.

---

#### Rescue 2: overtime and skipped checks

A **rework cycle** is the path by which work that looked finished returns to be done again.

```mermaid
flowchart LR
    A["To-do pile"] --> B["Being worked"]
    B --> C["Marked done"]
    C -->|"sound"| D["Truly finished"]
    C -->|"flaw found later"| A
```

The feedback delay matters. A flawed item counts as progress today and may return weeks later. A redone item can also be flawed and go around again.

**Worked example.** Return to the four veterans. Normally they work 40 hours each, mark 20 items done per week, and 2 of those are flawed. So 18 are sound.

The manager moves everyone to 50 hours. The expected result is $20 \times 50/40 = 25$ items marked done. Here is what happens in this invented case.

| Weeks on overtime | Marked done per week | Flawed | Sound per week | What changed |
| --- | --- | --- | --- | --- |
| 1–2 | 24 | 4 | **20** | Still fairly fresh, a few more slips |
| 3–4 | 22 | 6 | **16** | Tired: slower and less careful |
| 5–6 | 20 | 6 | **14** | 50 hours now mark done only what 40 did |

| End of week | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Normal: sound total | 18 | 36 | 54 | 72 | 90 | 108 |
| Overtime: sound total | 20 | 40 | 56 | 72 | 86 | **100** |
| Overtime: board shows done | 24 | 48 | 70 | 92 | 112 | **132** |

The "board" is whatever the team uses to count items marked done. To keep the arithmetic simple, the table removes flawed items from the sound total at once, although the team discovers them later.

**Read it step by step:**

1. **Weeks 1–3:** overtime is truly ahead, so the decision looks right.
2. **Week 4:** the lead is gone.
3. **Week 6:** the team has worked 240 extra hours and has 8 *fewer* sound items.
4. **What the manager sees:** the board still shows 132, apparently 12 ahead of the normal 120.

#### The schedule-pressure loop

**Schedule pressure** is the felt need to speed up because the work will not fit in the time left. It drives a fast fix and a slow side effect.

```mermaid
flowchart LR
    G["Schedule gap"] -->|"+"| P["Schedule pressure"]
    P -->|"+"| O["Overtime, skipped checks"]
    O -->|"+ fast"| M["Items marked done"]
    M -->|"−"| G
    O -->|"+ delayed"| F["Fatigue and mistakes"]
    F -->|"−"| M
    F -->|"+"| R["Rework returning"]
    R -->|"+ delayed"| G
```

The **schedule-pressure loop** is really a bundle of loops. The path through "marked done" balances the gap. The paths through fatigue and rework reinforce it.

#### The invariant rule

Once the concrete details are removed, one test remains:

> A rescue helps only if, **before the finish**, the sound work it adds is greater than the sound work it costs.

For overtime, do not look at hours alone:

$$
\text{sound items} = \text{hours} \times \text{items marked done per hour} \times \text{share that is sound}
$$

Overtime raises the first term. Over time it can lower the other two.

---

### First-Principles Mechanism & Misconceptions

**Why rescues mislead.** Their timing is lopsided.

- With new people, the **cost comes first** and the benefit later.
- With overtime or skipped checks, the **benefit comes first** and the cost later.

The first can make a manager give up too soon, or add still more people and restart the teaching cost. The second can make a manager keep going too long, because the early numbers look good.

Both also press on a **constraint**, the thing limiting the whole system. Teaching uses veterans' time. Long weeks use up people's rest and attention. Skipping a check saves minutes now but can send hours of work back through the same busy people.

#### Misconception 1: "Adding people to a late project always pulls it in"

- **Predict:** twice the people, so about half the time.
- **Refute:** the 60-item project went from 3 weeks to 3.4.
- **Repair:** ask whether the remaining work extends far enough past break-even to matter. Also ask what the newcomers will take from the constraint.

#### Misconception 2: "Overtime gives output in proportion to hours"

- **Predict:** 25% more hours gives 25% more finished work.
- **Refute:** over six weeks, 25% more hours produced 100 sound items instead of 108.
- **Repair:** count sound work, not hours or items merely marked done. Then track what happens to it over several weeks.

#### Boundary conditions

The opposite claim, that rescues always fail, is also wrong.

| Condition | Effect |
| --- | --- |
| Newcomers already know the work | Break-even comes sooner |
| Tasks can be done independently | Coordination drag is smaller |
| Much work remains | More time to repay the early loss |
| New people take work that needs little teaching | Veterans are better protected |
| Overtime is brief and followed by rest | Fatigue has less time to build |
| Delay comes from waiting on one outside event | Extra effort elsewhere may not move the date |

Real break-even points and fatigue effects vary greatly between jobs. Estimate them from your own team's results rather than copying the numbers here.

---

### Contrasting Cases

|  | A: Stuffing event packets | B: Repairing tangled software | C: One late night | Non-example: waiting for a permit |
| --- | --- | --- | --- | --- |
| Situation | 5,000 packets, simple steps | 2 weeks left, knowledge held by 3 people | A rested team must ship a finished order tonight | Building cannot start without approval |
| Rescue | Add people | Add people | 3 extra hours, checks kept | Add people or overtime |
| Cost | Minutes of teaching | Days of teaching | Some tiredness, short-lived | Extra cost with no earlier approval |
| Likely result | **Helps** | **Hurts** | **Helps** | **No change to start date** |
| Why | Payback is fast | Finish arrives before payback | Benefit arrives before fatigue builds | Capacity is not what limits the date |

The last column is not a failed rescue loop. It is a **misplaced fix**: the date depends on a task that extra team effort cannot speed up.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain why adding people can look worse before it looks better, while overtime can look better before it looks worse.

> [!check]- Answer & Why  
> New people create teaching costs immediately, while their output grows later. Overtime adds hours immediately, while fatigue and returning rework appear later. In both cases, an early reading can mislead because the loops act at different speeds.

> [!question] 2. Discrimination  
> A team has 2 weeks of work left. Which proposal is more likely to help?
>
> - **A:** add someone who worked on this same project last month, to do a separate set of tasks.
> - **B:** add five capable people from another field, all of whom need training from the current team.

> [!check]- Answer & Why  
> **A.** That person needs little teaching and takes separable work, so break-even is likely to come before the finish. **B** draws heavily on the current team and adds coordination. Capability in general is not the same as knowledge of *this* work.

> [!question] 3. Novel transfer  
> An office receives 95 new applications a week. Before the rescue, staff marked 100 done and 5 came back as flawed. Five weeks ago it began mandatory overtime and dropped a final check. Staff now mark 120 done, but 35 come back each week.
>
> Treat returned applications as rejoining the open pile. Diagnose the constraint, the delay, the driver of the problem and the best first fix.

> [!check]- Answer & Why  
> **The numbers:** net closing was $100 - 5 = 95$, matching arrivals, so the pile was steady. It is now $120 - 35 = 85$, so the pile grows by 10 a week.
>
> - **Constraint:** staff capacity to complete applications *soundly*.
> - **Delay:** flawed applications return after being counted as done.
> - **Driver:** schedule pressure feeding the rework cycle, probably through fatigue, the dropped check or both. These figures cannot separate the two.
> - **Best first fix:** restore the check and stop sustained overtime. Then track returns and net closings.
>
> **Why:** pushing for more "done" marks can feed more work back to the constraint. Older flawed applications may keep returning for a while, so improvement may not be immediate. Check that the restored step does not itself become a new bottleneck.

> [!question] 4. Spiral link: amplifying loops and the slow shower  
> A manager sees gains in week 1 of overtime. In week 5, progress slips, so she orders even longer hours. Explain this using a balancing loop, a reinforcing loop and feedback delay.

> [!check]- Answer & Why  
> She relies on the fast **balancing** loop: more hours, more items marked done, smaller gap. Meanwhile a **reinforcing** loop builds: pressure, fatigue, rework, a bigger gap and more pressure.
>
> As with the slow shower, she acts before the earlier action's full effect has arrived. Turning up the hours again adds to trouble that is already on its way.

---

### Retention Anchors

**Primitives**

- **Onboarding and coordination drag:** time lost to teaching newcomers and keeping people's work aligned.
- **Rework cycle:** work marked done returns to the to-do pile because it is flawed.
- **Schedule-pressure loop:** a schedule gap drives a rush that can both close and widen the gap.

**Causal edges**

- More newcomers → more teaching → less veteran output, at first.
- More newcomers → more coordination → drag that can persist.
- More pressure → more overtime or skipped checks → more items marked done, quickly.
- Sustained overtime or skipped checks → more flawed work → rework, later.

**Refuted misconceptions**

- More people do **not** guarantee an earlier finish.
- More hours do **not** guarantee proportionally more sound work.
- More items marked done do **not** guarantee a smaller remaining pile.

**Question to carry forward:** *Before this project finishes, will the rescue return more sound work than it takes away?*
