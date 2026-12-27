## Breakfast and Grades: Rival Stories Behind One Link

### Advance Organizer

**Where you are.** Chapter 1, *What a Causal Claim Promises*. You can already draw an arrow sketch, where **X → Y** means that wiggling X (deliberately changing it) would shift Y, and a missing arrow claims that it would not.

**The problem.** A study shows that two things go together, which we call an **association**. A headline then picks one arrow and announces it. Your job is to lay out the other stories that could produce the same numbers, and to say what evidence would tell them apart.

**The case.** A school handed out a wellness form and analysed the 200 forms that came back. All numbers in this unit are invented for teaching.

|  | B average or better | Below B | Total | Share with B or better |
| --- | --- | --- | --- | --- |
| Eats breakfast | 80 | 40 | 120 | about 67% |
| Skips breakfast | 40 | 40 | 80 | 50% |

The headline reads **"Breakfast Boosts Grades!"**

> [!question] Entry Prediction  
> Does this table show that getting a skipper to eat breakfast would raise that student's chance of a B? Commit to yes or no, then write down one other explanation for the 17-point gap.

> [!check]- Answer & Why  
> **No, not by itself.** The table describes who has which grades. It does not show what happens when someone's breakfast is *changed*. Breakfast may well help, but the same gap could arise in other ways. The rest of this unit builds the full list.

### Concrete-to-Abstract Model

#### Three claims hiding in one table

Recall *"Reminder Users Study More!"* and its three kinds of claim.

- **Descriptive:** among returned forms, 67% of breakfast eaters and 50% of skippers had a B or better. The table shows this.
- **Predictive:** knowing a student eats breakfast helps you guess their grade. This is reasonable for students whose data is collected the same way.
- **Causal:** changing breakfast would change grades. This is the part still in question.

In *"90% Recovered!"* you asked "compared to what?" Here there is a comparison group, the skippers. The next question is: **why do these two groups differ?**

#### Story 1, 2 and 3: which way do the arrows point?

**Story 1, breakfast helps grades.** A fed student concentrates better in morning classes and learns more.

**Story 2, grades affect breakfast.** A student who is doing badly feels worried, has no appetite in the morning, and skips. This is **reverse causation**: the arrow runs from the supposed result back to the supposed cause.

**Story 3, something else affects both.** Some homes have a settled routine: an adult is up early, food is ready, and there is a fixed time for homework. That routine leads to more breakfasts *and* better grades. This is a **common cause**, often labelled Z.

```mermaid
flowchart TB
    subgraph S1["Story 1: X to Y"]
        direction LR
        B1["Eats breakfast (X)"] --> G1["Better grades (Y)"]
    end
    subgraph S2["Story 2: reverse causation"]
        direction LR
        G2["Better grades (Y)"] --> B2["Eats breakfast (X)"]
    end
    subgraph S3["Story 3: common cause"]
        direction LR
        Z["Settled home routine (Z)"] --> B3["Eats breakfast (X)"]
        Z --> G3["Better grades (Y)"]
    end
```

Look at Story 3: there is **no arrow from breakfast to grades**. If that sketch is the whole truth, serving breakfast to every skipper would leave grades unchanged, even though eaters really do have better grades.

#### Story 4: coincidence

A **coincidence** is a gap that turns up by luck of who happened to land in each group. No arrow is needed.

With 10 students, two strong ones landing among the breakfast eaters could create a large gap. With 200, a gap of a given size is harder to get by luck alone. Luck also gets more chances when researchers check many things: compare grades against 40 different habits, and some habit may stand out for no lasting reason.

#### Story 5: filtered data

**Filtered data** means that something decided who got into your table, and that filter can shape the pattern you see.

Here is one possible world behind our 200 forms. The school handed out **400**. Across all 400 students, breakfast and grades have no link at all. But students who could proudly report both breakfast *and* good grades returned the form more often.

| Group | All students | Share who returned | Forms in the table |
| --- | --- | --- | --- |
| Eats, B or better | 100 | 80% | 80 |
| Eats, below B | 100 | 40% | 40 |
| Skips, B or better | 100 | 40% | 40 |
| Skips, below B | 100 | 40% | 40 |

Before filtering, 50% of eaters and 50% of skippers had a B or better. After filtering, the figures are 67% and 50%. **The filter manufactured the whole gap.**

```mermaid
flowchart TB
    X["Eats breakfast"] --> R["Form returned and counted"]
    Y["Better grades"] --> R
```

Breakfast and grades both affect who is counted, yet neither affects the other. We only look at the students who made it into the box at the bottom. This does not show that filtering *did* happen, only that the table cannot rule it out.

#### The invariant

> **One association, five stories to check:** X → Y, Y → X, common cause, coincidence, filtered data.

More than one can be at work together. Breakfast might truly help a little, while home routine and uneven form returns widen the gap.

#### Evidence that separates the stories

One powerful move is to **intervene** instead of only observing. Flip a coin for each student: heads means the school serves them breakfast, tails means their usual morning. Nobody is made to skip. The coin, and not the student's grades or home, decides who is offered breakfast.

| Story | What you would check | What would support the story |
| --- | --- | --- |
| X → Y | Coin-flip breakfast offer | The offered group ends up with better grades |
| Y → X | Offer extra tutoring to a coin-flip half, then track breakfast | Tutored students start eating breakfast more often |
| Common cause | Compare home routines of eaters and skippers | The routines differ, and routine also shifts grades |
| Coincidence | Repeat with fresh students | The gap shrinks away or changes direction |
| Filtered data | Follow up everyone who did not return the form | The gap changes when they are included |

Notice the third row is the **stand-in test**: would these groups have matched anyway? If their home lives differ, skippers are a poor stand-in for what eaters would have been without breakfast.

#### Where a coin-flip study stops

- Small groups can still differ by luck.
- If students drop out unevenly, the data becomes filtered again.
- It measures the effect of *offering* breakfast. Some offered students will not eat it.
- It speaks about students and breakfasts like those studied.
- A gain in the offered group supports X → Y. It does not show that the other stories added nothing to the original survey gap.

### Worked → Faded Practice + Misconception Repair

#### Worked example: "Reminder Users Study More!"

An app reports that users with reminders on study 6 hours a week on average, against 4 hours for users with reminders off.

**Step 1. Name X and Y.** X is having reminders on. Y is weekly study hours. *Why:* you cannot reverse an arrow until you know its two ends.

**Step 2. Read the claim.** "Reminders make you study 2 more hours" is causal. *Why:* it promises what would happen if reminders were switched on.

**Step 3. Walk all five stories.** *Why:* a list stops you from settling on the first story that sounds right.

| Story | In this case |
| --- | --- |
| X → Y | A ping prompts a study session |
| Y → X | People who already study a lot switch reminders on to organise it |
| Common cause | An approaching exam makes people both switch reminders on and study more |
| Coincidence | A few very heavy studiers happened to be in the reminder group |
| Filtered data | Only active users are counted. People who had reminders on but rarely studied got annoyed and deleted the app |

**Step 4. Name separating evidence.** Turn reminders on for a coin-flip half of *all* new users, and count everyone assigned, including those who quit (record a quitter's study hours by follow-up). *Why:* the coin stops study habits and exam dates from choosing the group, and keeping quitters limits filtering.

**Step 5. State the verdict.** "The link is reported. The claim that reminders cause the extra 2 hours is not yet established." *Why:* "not established" is different from "false".

#### Faded practice: "Buy Books, Raise Readers"

A survey at a weekend book fair finds that 45 of 60 children from homes with many books read at grade level, compared with 20 of 40 children from homes with few books.

> [!question] Faded step 1: the numbers  
> Find the two shares and the percentage-point gap. What does the headline promise?

> [!check]- Answer & Why  
> $45 \div 60 = 75\%$ and $20 \div 40 = 50\%$, a gap of **25 percentage points**. The headline promises that *adding books* would improve reading. The survey only compared homes that already differed.

> [!question] Faded step 2: the rival stories  
> Story 1 is "books improve reading." Story 4 is "luck of which children were surveyed." Supply reverse causation, a common cause and a filter, then name one piece of evidence.

> [!check]- Answer & Why
>
> - **Reverse causation:** a child who reads well asks for more books, so the home fills up.
> - **Common cause:** parents who enjoy reading both buy books and read aloud with their children.
> - **Filtered data:** only families who attend a book fair were asked. They may not resemble families who stay away.
> - **Evidence:** give free books to a coin-flip half of families, including families recruited away from the fair, and compare reading later. The coin keeps parents' habits and children's skill from deciding who gets the books.

#### Repair 1: "I found a story that fits, so I'm done"

A story that fits shows that it is *possible*. It does not show that the others are impossible. "Fed students concentrate better" fits the breakfast table, and so does the uneven-return world, where breakfast does nothing. **Drop a story only when you have evidence against it.**

#### Repair 2: "Correlation tells us nothing about causes"

Correlation does not by itself tell you that X causes Y. It is still a clue. If a link is neither a coincidence nor made by filtering, something causal is behind it: X → Y, Y → X or a common cause. That narrows the search and tells you what to test.

#### Repair 3: "Survey more students and the problem goes away"

Keep the same uneven return habits and collect ten times as many forms: 800 of 1,200 eaters and 400 of 800 skippers have a B or better. That is still 67% against 50%. **A larger sample reduces the room for luck. It does not turn arrows around, remove a common cause or undo a filter.**

### Exit Check (Production & Transfer)

> [!question] Explain it  
> A friend says, "The survey had 2,000 forms and the link is strong, so breakfast must raise grades." Reply in two or three sentences without saying breakfast is useless.

> [!check]- Answer & Why  
> A good reply: "Breakfast might help, but a big survey can show the same gap if struggling students skip breakfast, if home routine affects both, or if certain students returned the form more often. More forms mainly reduce luck. A coin-flip breakfast offer, with everyone followed up, would test whether changing breakfast changes grades."
>
> **Why it works:** it keeps the causal claim open, names specific rivals and offers a test.

> [!question] Transfer it  
> A company report says, "Daily stand-up meetings make teams ship more." It is based on the 12 teams that answered a voluntary survey. Teams with stand-ups shipped more features. Sketch the rival stories and name evidence that would separate them.

> [!check]- Answer & Why
>
| Story | Version here | Useful evidence |
| --- | --- | --- |
| X → Y | Stand-ups clear blockers, so more ships | Assign stand-ups to teams by coin flip |
| Y → X | Teams that are shipping well have time and news for a daily meeting, while swamped teams cancel it | Ask why teams started or stopped, and see whether a change in workload changes meeting habits |
| Common cause | An experienced manager introduces stand-ups and also plans work well | Compare managers' experience across the two groups |
| Coincidence | With 12 teams, one unusually productive team can swing the result | Repeat with other teams or another period |
| Filtered data | Proud teams with both stand-ups and good output were keener to answer | Collect records for every team, not just volunteers |
>
> **Verdict:** the causal claim is not established. With only 12 teams, even a coin-flip study could be uneven by luck, so it would need repeating or more teams.

### Retention Anchors

**Core primitives**

- **Reverse causation:** Y → X.
- **Common cause:** Z → X and Z → Y.
- **Coincidence:** a link produced by luck.
- **Filtered data:** a link shaped by who got counted.

**Routine for any headline**

1. Name X and Y.
2. Sketch X → Y, Y → X and a common cause.
3. Ask about luck and filtering.
4. Name what evidence would separate the stories.
5. Say what is shown and what is still open.

**Boundary conditions**

- A fitting story is a candidate, not a verdict.
- An association is a clue, not a direction.
- Bigger samples tame luck, not arrows or filters.
- Coin-flip studies are strong tests of what you change, but luck, dropouts and narrow settings still matter.
