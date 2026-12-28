## Why Some Systems Freeze

### Advance Organizer

You have been asking **who can say no**. Today asks what happens when **more people can say no**, or when those people **want more different things**.

**One-line refresher (ch02.it03, The Zone of Agreement):** the *win set* is every option that all veto players prefer to the status quo, which means the overlap of all their acceptance ranges.

This unit adds three ideas:

| Idea | Plain meaning |
| --- | --- |
| **Number of veto players** | How many separate actors must agree before the rule changes |
| **Distance between veto players** | How far apart their preferred positions are |
| **Policy stability** | How hard it is to move far from the status quo. A smaller win set means more stability |

The problem this solves: you can often predict that a reform will stall, or shrink to a minor tweak, **before knowing anyone's speeches or motives in detail**.

> [!question] Entry Prediction  
> A town's library opens 20 hours a week, and many residents think that is far too few. Changing the hours needs approval from the Council and the Mayor. To "improve decision quality," the town adds a third board that must also approve.
>
> Can the new board make it **easier** to fix the hours? Commit to yes, no, or "depends," with one reason.

> [!check]- Answer & Why  
> **No.** If nothing else changes, a third approval can leave the set of passable options the same or make it smaller. It can never make it larger, because every option now has to pass the old two tests **and** a new one. The board might contribute good information and change someone's mind, but that would be a change in *preferences*, which is a separate cause.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete picture

Picture a heavy crate in a room. It moves only if **every** mover agrees to the new spot. Each mover accepts a spot only if it is closer to their favorite than where the crate sits now.

<!-- tapestry-visual:start id=ch02.it04.v1 -->
![Two rooms viewed from above. In the left room, two people who want the central crate near the same corner share an area where both would accept it. In the right room, four people each want the crate nearer a different wall, so it stays in the center.](Attachments/ch02_it04_v1.webp)
*Same crate, different movers: two with similar wishes can shift it; four pulling toward opposite walls cannot.*
<!-- tapestry-visual:end id=ch02.it04.v1 -->

**How the picture maps:** the crate's spot is the **status quo**, each favorite spot is a **preferred position**, each mover is a **veto player**, and the shaded patch is the **win set**.

**Where it breaks:** the room changes headcount and spread at once, and real veto players sometimes trade one issue for another. Below, we separate the two causes and stick to one issue.

#### Step 2: Worked example on a line (adding players)

The status quo is **20** library hours. A player accepts a new number only if it is closer to their favorite than 20 is.

**Council wants 40.** It is now 20 away, so it accepts anything less than 20 away from 40: between **20 and 60**.

**Mayor wants 36.** The gap is 16, so the range is 36 ± 16: between **20 and 52**. The overlap with Council is **20 to 52**.

**Add a Finance Board that wants 26.** The gap is 6, so its range is **20 to 32**. The overlap shrinks to **20 to 32**. A jump to 40 hours is now impossible, though a small increase can still pass.

**Add a Neighbors' Board that wants 12** (fewer evening visitors). The gap is 8, so its range is **4 to 20**. It has no overlap with "above 20." **Deadlock:** 20 hours stays.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 245" role="img" aria-label="(svg_diagram) Acceptance ranges of four veto players with the status quo at 20 hours" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>(svg_diagram) Acceptance ranges, status quo = 20 hours</title>  
<text x="10" y="55">Council (40)</text>  
<rect x="290" y="42" width="320" height="18" fill="`#4c86c6`" opacity="0.6" />  
<circle cx="450" cy="51" r="5" />  
<text x="10" y="95">Mayor (36)</text>  
<rect x="290" y="82" width="256" height="18" fill="`#4c86c6`" opacity="0.6" />  
<circle cx="418" cy="91" r="5" />  
<text x="10" y="135">Finance (26)</text>  
<rect x="290" y="122" width="96" height="18" fill="`#4c86c6`" opacity="0.6" />  
<circle cx="338" cy="131" r="5" />  
<text x="10" y="175">Neighbors (12)</text>  
<rect x="162" y="162" width="128" height="18" fill="`#d9822b`" opacity="0.7" />  
<circle cx="226" cy="171" r="5" />  
<line x1="290" y1="28" x2="290" y2="200" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
<text x="290" y="20" text-anchor="middle">Status quo = 20</text>  
<line x1="130" y1="200" x2="610" y2="200" stroke="currentColor" />  
<text x="130" y="220" text-anchor="middle">0</text>  
<text x="210" y="220" text-anchor="middle">10</text>  
<text x="290" y="220" text-anchor="middle">20</text>  
<text x="370" y="220" text-anchor="middle">30</text>  
<text x="450" y="220" text-anchor="middle">40</text>  
<text x="530" y="220" text-anchor="middle">50</text>  
<text x="610" y="220" text-anchor="middle">60</text>  
<text x="370" y="240" text-anchor="middle">Library hours per week (dot = preferred position)</text>  
</svg>

#### Step 3: Worked example (moving players apart)

Go back to Council (40) and Mayor (36), with a win set of 20 to 52.

| Change | New ranges | Win set | Why |
| --- | --- | --- | --- |
| Spread outward: positions become **56 and 26** | 20–92 and 20–32 | **20–32** (smaller) | One player moved toward the status quo and now limits the deal |
| Spread across it: positions become **56 and 12** | 20–92 and 4–20 | **Empty** | The status quo now sits between them |
| Only Mayor moves, to **56** | 20–60 (Council) and 20–92 | **20–60** (larger) | They are farther apart, but Mayor moved *away* from the status quo |

The third row matters. **Distance alone does not settle it.** Check where the status quo sits.

> [!question] Faded Example  
> Status quo = 20. Council wants 40. A School Board that also has a veto wants 30.
>
> 1. Council accepts 20 to 60. The School Board accepts 20 to ___.
> 2. The win set is ___.
> 3. The School Board's favorite moves to 18. The win set is ___.

> [!check]- Answer & Why
>
> 1. **40.** The gap from 30 to 20 is 10, so the range is 30 ± 10.
> 2. **20 to 40.** The player nearer the status quo sets the limit.
> 3. **Empty.** The School Board now wants slightly fewer than 20 hours and the Council wants more. Any move that pleases one displeases the other.

#### Step 4: The abstract rule

Holding the status quo and everything else fixed:

1. **Adding a veto player** leaves the win set the same or shrinks it.
2. **Spreading players outward**, so that the old positions lie between the new ones, also leaves it the same or shrinks it.
3. **Smaller win set means higher policy stability.** An empty win set means no change at all.

This is the core of political scientist George Tsebelis's veto player theory: stability tends to be greater with many veto players whose preferences diverge. [cambridge](https://www.cambridge.org/core/product/identifier/CBO9781139045544A028/type/BOOK_PART)

### First-Principles Mechanism & Misconceptions

#### Why it happens

Each veto player is a **filter**. A proposal must pass all of them, and each asks only one question: *"Do I like this better than what we have now?"* Adding a filter cannot let more proposals through.

On a single line there is a useful shortcut:

- If every player wants to move the **same direction**, only the player **closest to the status quo** limits the change.
- If players want to move in **opposite directions**, nothing passes.

#### Boundary conditions

- **A new player may change nothing.** A board wanting 44 hours would not affect the Council–Mayor win set. Theorists note that some veto players are redundant, for instance when their positions match. [sk.sagepub.com](https://sk.sagepub.com/ency/edvol/embed/power/chpt/veto-players)
- **Moving the status quo changes everything.** If a budget cut dropped hours to 4, the Finance Board (26) would accept anything from 4 to 48. The same players could now make a large change.
- **A non-empty win set permits a deal but does not guarantee one.** Bargaining can still fail.
- **Count real power, not the written chart.** A body that can only advise or delay briefly is not a full veto player. A procedure found nowhere in a constitution can create one.
- **Policy stability is not government survival.** A rule can stay frozen while the people in office fall. Veto player theory suggests a stuck policy can feed government or regime instability, since adapting gets harder. [sk.sagepub.com](https://sk.sagepub.com/ency/edvol/embed/power/chpt/veto-players)

#### Misconception: "More checks and balances always produce better policy"

> [!question] Predict  
> A practice is causing serious harm, the harm is publicly known, and a bill to address it has passed one chamber of the legislature. Will an extra point where it can be blocked help produce a better outcome?

> [!check]- Answer & Why  
> **Not necessarily.** An extra check can protect the harmful status quo just as firmly as it would protect a good one.

**Refute.** In January 1922 the US House passed the Dyer Anti-Lynching Bill 230 to 119, but a Senate filibuster stopped it. A *filibuster* means prolonging debate so that a vote never happens. At that time, ending debate took a two-thirds vote, so a determined minority could act as a veto player. The rule belonged to the Senate and was not written into the Constitution. [wikiwand](https://wikiwand.com/EN/Dyer_Anti-Lynching_Bill)

Later anti-lynching bills also failed, and powerful opposition from Southern senators kept Congress from making lynching a federal crime. A federal law finally passed both houses in 2022. [wikiwand](https://wikiwand.com/en/Dyer_Bill)[en.wikipedia.com](https://en.wikipedia.com/wiki/Dyer_Anti-Lynching_Bill)

Apply the **information test** from ch01.it01 (The Crop Board). The violence was publicly debated and the House had acted, so simple ignorance is a weak explanation. Opponents' positions and their power to block explain far more.

**Repair.** Veto players do not test whether a proposal is *good*. They test whether each of them *prefers it to the present*. More veto players buy protection against **rash change** at the price of difficulty **repairing bad rules**.

```mermaid
flowchart TD
    A[Add a veto player] --> W[Win set stays same or shrinks]
    B[Spread players outward] --> W
    W -->|when smaller| S[Higher policy stability]
    S --> G[Good rules harder to destroy]
    S --> H[Bad rules harder to remove]
    Q[Status quo moves] --> R[Win set must be recalculated]
```

### Contrasting Cases

**Case A: few veto players.** Britain's government, backed by a large single-party majority in the decisive chamber, introduced a flat per-adult local tax, the "poll tax." It arrived in Scotland in 1989 and in England and Wales in 1990. It met mass non-payment and protest, and was replaced in 1993, two years after abolition was announced. [en.wikipedia.com](https://en.wikipedia.com/wiki/Community_Charge)

|  | A: Poll tax (Britain) | B: Anti-lynching bills (US) | Non-example: a "new check" that isn't |
| --- | --- | --- | --- |
| Effective veto players | Few | Enough to include a blocking Senate minority | Unchanged |
| Policy stability on this issue | Low | High | Unchanged |
| What happened or would happen | A troubled policy passed, then was reversed fairly fast | A harmful gap in federal law lasted for generations | An advisory panel comments, but cannot block |
| Lesson | Easy to make mistakes, also easier to undo them | Stability can shield a bad status quo | Count who can say **no**, not who can speak |

`[Inference]` A second veto player who disliked the poll tax would probably have blocked or reshaped it. That is the case **for** checks.

A hypothetical shows the same benefit: a new cabinet wants to scrap a working vaccination program, and a second chamber that values it refuses. Stability helps there. The analysis predicts **movement**, and you need a separate argument about **merit**.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without numbers, explain why adding a veto player can never widen the win set when everything else is held fixed.

> [!check]- Answer & Why  
> The win set contains only options that **every** veto player prefers to the status quo. A new player adds one more condition. Options that already failed still fail, and some that passed may now fail. A complete answer also says it *may not* shrink, if the newcomer accepts everything already in the win set.

> [!question] 2. Discrimination  
> Status quo = 50. A wants 70 and B wants 80. Which changes, taken one at a time, shrink the win set?  
> (a) Add C, who wants 90  
> (b) Add D, who wants 55  
> (c) B's favorite moves to 95  
> (d) Add E, who wants 40

> [!check]- Answer & Why  
> The starting win set is 50 to 90, because A limits it.
>
> - **(a) No change.** C accepts 50 to 130.
> - **(b) Shrinks** to 50 to 60. D is closest to the status quo.
> - **(c) No change.** B was not the limit and moved farther from the status quo.
> - **(d) Shrinks to empty.** E wants to move the opposite way.
>
> So **(b) and (d)**. Counting players or measuring distance is not enough without locating the status quo.

> [!question] 3. Novel transfer  
> A fuel subsidy stands at 60. A two-party governing coalition needs both partners: X wants 30 and Y wants 50. To secure its majority, it adds partner Z, who wants 70.
>
> 1. What is the win set before and after Z joins?
> 2. An automatic formula then pushes the subsidy to 100. What happens?
> 3. Does your analysis show which subsidy level is best?

> [!check]- Answer & Why
>
> 1. **Before:** X accepts 0 to 60 and Y accepts 40 to 60, giving **40 to 60**. **After:** Z accepts 60 to 80, so the win set is **empty**. The partner who strengthens the majority also freezes this policy.
> 2. X accepts anything above −40 and below 100, Y 0 to 100, and Z 40 to 100. The win set becomes **40 to 100**. The same three players can now act, because the status quo moved.
> 3. **No.** It shows which changes can pass. "Best" needs evidence about costs, who benefits, and what goals matter.

> [!question] 4. Spiral link (ch02.it01, Anatomy of a Government Shutdown)  
> When the default outcome is a shutdown that nearly everyone dislikes, what does that do to the win set? What could one added veto player do?

> [!check]- Answer & Why  
> A painful default is far from most preferred positions, so many budgets beat it and the win set tends to be **wide**. Yet a new veto player who **prefers the lapse to every budget the others would accept** empties it. A wide win set still does not guarantee that bargainers reach a deal in time.

### Retention Anchors

**Primitives**

- **Veto player:** an actor whose agreement is required.
- **Distance:** the gap between preferred positions, which you read together with the status quo's location.
- **Policy stability:** difficulty of moving far from the status quo.

**Causal edges**

- More veto players → win set same or smaller → stability same or higher.
- Outward spread → win set same or smaller.
- Status quo between opposing players → deadlock.
- Status quo moves → recalculate, even if the players are unchanged.

**Refuted**

- "More checks mean better policy." Checks protect **what exists**, good or bad.
- "Bad rules persist only because people don't know better." They can persist because someone who prefers them can block change.
- "The constitution tells you who holds vetoes." Procedures, coalitions and party positions matter too.

**Diagnostic move for an unseen case:** locate the status quo, list who can really say no, mark what each wants, then find the overlap.

**Next:** ch02.it05, Traps Between Levels of Government.
