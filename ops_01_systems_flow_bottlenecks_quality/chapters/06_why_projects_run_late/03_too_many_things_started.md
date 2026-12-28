## Too Many Things Started

### Advance Organizer

You are in **Why Projects Run Late**. In *Tasks That Wait on Tasks*, a task could not start until an earlier task finished. Here the wait is different: several projects wait for the **same person**.

The problem this solves is a familiar one: *everyone is busy, and everything is late.*

Two ideas you already have will do most of the work:

- **Counting item-minutes two ways:** you can total waiting time item by item, or by counting how many items are present in each stretch of time, and both totals match.
- **Small batches and pull:** finishing a small amount before taking on more gets results out sooner.

Three terms are new:

| Term | Plain meaning |
| --- | --- |
| **Multitasking** | Keeping several pieces of work open and alternating between them before any is finished |
| **Switching cost** | Time lost when you move to different work: finding files, remembering where you were, getting back into the problem |
| **Stop starting, start finishing** | A rule: finish an open project before opening another |

> [!question] Entry Prediction  
> Mara is a designer. Today she receives three projects, A, B and C. Each needs **12 working days** of her time. Assume switching costs nothing.
>
> - **Plan 1:** finish A, then B, then C.
> - **Plan 2:** start all three right away, rotating A, B, C in 4-day turns.
>
> When does A finish under each plan? Does Plan 2 get C finished any sooner?

> [!check]- Answer & Why  
> A finishes on **day 12** in Plan 1 and **day 28** in Plan 2. C finishes on **day 36** in both.
>
> Mara has 36 days of work either way, so starting C early cannot remove any of it. In Plan 2, days spent on B and C sit between A's turns and push A's finish later.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: follow Mara's calendar

**Worked example 1: switching is free**

1. **One at a time.** A takes days 1–12, B takes days 13–24, C takes days 25–36. Finish days are **12, 24, 36**.
2. **Juggled.** Turns run A, B, C, A, B, C, A, B, C, each 4 days long. Each project needs three turns.
3. **Find each third turn.** A's ends on day 28, B's on day 32, C's on day 36. Finish days are **28, 32, 36**.
4. **Compare.** A is 16 days later, B is 8 days later, and C is unchanged. No project gains.

**Worked example 2: each pick-up costs 1 day**

Now Mara loses 1 day every time she picks up a project different from the one before, including a first start. This figure is an assumption chosen for easy arithmetic.

1. **One at a time.** She picks up a project three times. Each takes $1 + 12 = 13$ days, so finish days are **13, 26, 39**.
2. **Juggled.** Each turn is now 5 days: 1 day reloading, then 4 days of real work.
3. **Count the turns.** Nine turns take $9 \times 5 = 45$ days. A, B and C finish at the ends of turns 7, 8 and 9: days **35, 40, 45**.
4. **Explain the gap.** Juggling loses 9 days to reloading instead of 3. Now even the last project is 6 days later.

#### Representational: the same calendars as pictures

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 345" role="img" aria-label="Four timelines comparing one-at-a-time and juggled schedules (svg_diagram)" font-family="sans-serif" font-size="12">  
<title>One person, three projects, four schedules (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="345" fill="`#ffffff`" />  
<g fill="`#111111`" font-weight="bold">  
<text x="40" y="20">One at a time, free switching</text>  
<text x="40" y="90">Juggled, free switching</text>  
<text x="40" y="160">One at a time, 1-day reload</text>  
<text x="40" y="230">Juggled, 1-day reload</text>  
</g>  
<g stroke="`#333333`" stroke-width="1">  
<g fill="`#9ecae1`"><rect x="40" y="28" width="168" height="26" /><rect x="40" y="98" width="56" height="26" /><rect x="208" y="98" width="56" height="26" /><rect x="376" y="98" width="56" height="26" /><rect x="54" y="168" width="168" height="26" /><rect x="54" y="238" width="56" height="26" /><rect x="264" y="238" width="56" height="26" /><rect x="474" y="238" width="56" height="26" /></g>  
<g fill="`#fdd0a2`"><rect x="208" y="28" width="168" height="26" /><rect x="96" y="98" width="56" height="26" /><rect x="264" y="98" width="56" height="26" /><rect x="432" y="98" width="56" height="26" /><rect x="236" y="168" width="168" height="26" /><rect x="124" y="238" width="56" height="26" /><rect x="334" y="238" width="56" height="26" /><rect x="544" y="238" width="56" height="26" /></g>  
<g fill="`#a1d99b`"><rect x="376" y="28" width="168" height="26" /><rect x="152" y="98" width="56" height="26" /><rect x="320" y="98" width="56" height="26" /><rect x="488" y="98" width="56" height="26" /><rect x="418" y="168" width="168" height="26" /><rect x="194" y="238" width="56" height="26" /><rect x="404" y="238" width="56" height="26" /><rect x="614" y="238" width="56" height="26" /></g>  
<g fill="`#555555`"><rect x="40" y="168" width="14" height="26" /><rect x="222" y="168" width="14" height="26" /><rect x="404" y="168" width="14" height="26" /><rect x="40" y="238" width="14" height="26" /><rect x="110" y="238" width="14" height="26" /><rect x="180" y="238" width="14" height="26" /><rect x="250" y="238" width="14" height="26" /><rect x="320" y="238" width="14" height="26" /><rect x="390" y="238" width="14" height="26" /><rect x="460" y="238" width="14" height="26" /><rect x="530" y="238" width="14" height="26" /><rect x="600" y="238" width="14" height="26" /></g>  
</g>  
<g fill="`#111111`" text-anchor="middle">  
<text x="124" y="46">A</text><text x="292" y="46">B</text><text x="460" y="46">C</text>  
<text x="68" y="116">A</text><text x="124" y="116">B</text><text x="180" y="116">C</text><text x="236" y="116">A</text><text x="292" y="116">B</text><text x="348" y="116">C</text><text x="404" y="116">A</text><text x="460" y="116">B</text><text x="516" y="116">C</text>  
<text x="138" y="186">A</text><text x="320" y="186">B</text><text x="502" y="186">C</text>  
<text x="82" y="256">A</text><text x="152" y="256">B</text><text x="222" y="256">C</text><text x="292" y="256">A</text><text x="362" y="256">B</text><text x="432" y="256">C</text><text x="502" y="256">A</text><text x="572" y="256">B</text><text x="642" y="256">C</text>  
</g>  
<g fill="`#111111`" text-anchor="end">  
<text x="208" y="68">A done: 12</text><text x="376" y="68">B done: 24</text><text x="544" y="68">C done: 36</text>  
<text x="432" y="138">A: 28</text><text x="488" y="138">B: 32</text><text x="544" y="138">C: 36</text>  
<text x="222" y="208">A done: 13</text><text x="404" y="208">B done: 26</text><text x="586" y="208">C done: 39</text>  
<text x="530" y="278">A: 35</text><text x="600" y="278">B: 40</text><text x="670" y="278">C: 45</text>  
</g>  
<path d="M40 292H670M40 288V296M110 288V296M180 288V296M250 288V296M320 288V296M390 288V296M460 288V296M530 288V296M600 288V296M670 288V296" stroke="`#111111`" fill="none" />  
<g fill="`#111111`" text-anchor="middle"><text x="40" y="310">0</text><text x="110" y="310">5</text><text x="180" y="310">10</text><text x="250" y="310">15</text><text x="320" y="310">20</text><text x="390" y="310">25</text><text x="460" y="310">30</text><text x="530" y="310">35</text><text x="600" y="310">40</text><text x="670" y="310">45</text></g>  
<rect x="40" y="322" width="14" height="14" fill="`#555555`" />  
<text x="62" y="334" fill="`#111111`">Day lost reloading. Horizontal axis: working days.</text>  
</svg>

> [!question] Faded example: you finish it  
> Two projects, P and Q, each need **6 days** of work. Each pick-up costs **1 day**.
>
> - One at a time (done for you): P takes $1 + 6 = 7$ days. Q takes another 7. Finish days are 7 and 14.
> - Juggled: turns are 3 days long (1 reload + 2 work), alternating P, Q.
>
> How many turns does each project need? On which days do P and Q finish?

> [!check]- Answer & Why  
> Each needs $6 \div 2 = 3$ turns, so there are 6 turns in the order P, Q, P, Q, P, Q.
>
> P finishes after turn 5, on **day 15**. Q finishes after turn 6, on **day 18**.
>
> Six pick-ups lose 6 days instead of 2. The other source of delay is that Q's turns sit between P's turns.

#### Abstract: the rule that does not depend on Mara

Take one person whose work is the only thing these projects need. When the **$k$-th project** finishes, under *any* schedule, all the work for $k$ projects must already be done:

$$
\text{day of the } k\text{-th finish} \ge \text{total work of those } k \text{ projects} + \text{reload time spent so far}
$$

Working one at a time puts **no unfinished project's work** in front of that finish, and it keeps pick-ups to the minimum. Juggling adds partial work on other projects, plus extra reloads.

So, if you take projects one at a time in the order the juggled plan would have finished them, **none finishes later, and usually most finish sooner**.

### First-Principles Mechanism & Misconceptions

#### Two separate causes of delay

```mermaid
flowchart LR
    S["Open a new project before finishing one"] --> M["Alternate between open projects"]
    M --> I["Other projects' work lands inside each project's time span"]
    M --> P["More pick-ups"]
    P --> L["More days lost reloading"]
    I --> F["Later finish dates"]
    L --> F
```

1. **Splitting time** delays projects even when switching is free. A day spent on B is a day A sits still.
2. **Switching cost** adds work that moves no project forward. Shorter turns mean more pick-ups. With a 1-day reload, 5-day turns lose 20% of Mara's time, and 2-day turns would lose 50%.

Real switching costs vary with the person and the work, so measure or estimate your own. The first cause remains even if your estimate is zero.

#### The same result, counted two ways

Call a project **open** from the day it is requested until the day it is finished. Using the free-switching case:

| Count | One at a time | Juggled |
| --- | --- | --- |
| By project: add the finish days | $12+24+36 = 72$ | $28+32+36 = 96$ |
| By time: open projects × days | $3{\times}12 + 2{\times}12 + 1{\times}12 = 72$ | $3{\times}28 + 2{\times}4 + 1{\times}4 = 96$ |

Juggling keeps all three open for longer, which adds 24 project-days of waiting.

**Little's Law** (WIP = throughput × flow time) shows the same thing for *started* work. Both plans complete 3 projects in 36 days, or $\tfrac{1}{12}$ project per day. One at a time, each takes 12 days from start to finish, with 1 active. Juggled, each takes 28 days, with an average of $\tfrac{28}{12} \approx 2.33$ active.

This is also **The Busy Trap** again: Mara is 100% busy in both plans. Her busyness cannot tell you which one delivers sooner.

#### Misconception: "Start everything early and everything finishes sooner"

> [!question] Predict  
> A manager says, "Mara has five requests. Start all five this week so we get a head start on every one." What happens to the finish dates?

> [!check]- Refute and repair  
> **What is true:** every project *starts* sooner and shows early activity.
>
> **What fails:** starting adds no working time. Mara's days are now split five ways, so earlier projects wait while later ones are begun, and reloads add to the total.
>
> **Repair:** put the five in priority order, work within a limit on active projects, and start the next only when one finishes.

#### Choosing the cap

A **cap on active projects** is a WIP limit applied to projects. A cap of 1 gives the best dates in Mara's examples. A rule such as "every request starts the week it arrives" works against the cap and is a **policy constraint**.

Boundaries to check before applying a cap of 1:

- **Outside waits.** If a project is stalled awaiting a client's reply, working on another is useful. A cap of 2 is a reasonable starting point. Raise it only if she still runs out of workable tasks.
- **Cheap kick-offs.** Sending an order or request that starts a long wait can be worth doing early, because it uses little of her time.
- **Urgent work.** Interrupting for it may be right, but say which finish dates will move.
- **Delivered pieces.** If a small part of a project is useful on its own, finishing and delivering that part counts as finishing something.

### Contrasting Cases

| Case | What is happening | Harmful multitasking? | Better move |
| --- | --- | --- | --- |
| A developer has four features "in progress" and changes between them daily | All four need her attention | **Yes** | Finish one or two before pulling another |
| A home renovator does a few hours each in the kitchen, bathroom and bedroom every week | All rooms stay unusable while each advances slowly | **Yes** | Finish one room, then move on |
| A baker makes frosting while dough rises | The dough progresses without the baker | **No** (non-example) | Keep doing it, and return when the dough is ready |

The test is simple: **does the other work take attention away from something that could move forward right now?**

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why can juggling delay projects even when switching is free?

> [!check]- Answer & Why  
> Work on other projects is placed before a given project's finish. That stretches its time span without reducing the work it needs. Switching cost is a second, additional cause.

> [!question] 2. Discrimination  
> Which person is paying for multitasking?
>
> - (a) A painter paints room 2 while room 1's paint dries.
> - (b) A writer alternates between two reports every hour, and both are ready to work on.

> [!check]- Answer & Why  
> **(b).** Each hour on one report holds back the other, and every change requires reloading. In (a), room 1 needs no attention while it dries, so the painter is using an outside wait.

> [!question] 3. Novel transfer  
> A lab analyst receives four reports, each needing 5 days of work. Her lead wants all started now, rotating one day each. Assume switching is free. Give the finish days for both plans and recommend a cap.

> [!check]- Answer & Why  
> **One at a time:** days 5, 10, 15, 20 (average 12.5).
>
> **Rotating:** each report needs five turns. After four full rounds (16 days), the fifth turns finish on days 17, 18, 19, 20 (average 18.5).
>
> **Recommendation:** cap active reports at 1, or 2 if reports often stall on outside information. Three reports arrive sooner with one at a time and the fourth is no later. Any switching cost would favor the cap even more.

> [!question] 4. Spiral link  
> In the P and Q example, someone says, "She was busy the whole time in both plans, so they are equal." Use project-days, counted two ways, to reply.

> [!check]- Answer & Why  
> **By project:** one at a time gives $7+14 = 21$ project-days. Juggled gives $15+18 = 33$.
>
> **By time:** one at a time gives $2{\times}7 + 1{\times}7 = 21$. Juggled gives $2{\times}15 + 1{\times}3 = 33$.
>
> Juggling creates 12 more project-days of open, unfinished work. Being busy measures the person, while finish dates measure what the requesters receive.

### Retention Anchors

**Primitives**

- **Multitasking:** alternating between open work before finishing it
- **Switching cost:** time spent reloading that moves no project forward
- **Stop starting, start finishing:** cap active projects, and finish one before pulling the next

**Causal edges**

- Alternating → other work lands inside each project's span → later finishes
- Alternating more often → more reloads → less working time → later finishes
- Cap on active projects → shorter time from start to finish

**Refuted misconceptions**

- "Starting earlier means finishing earlier." Starting adds no capacity.
- "A fully busy person has a good schedule." Equal busyness can give very different finish dates.
