## Gatekeepers and Scarce Space

### Advance Organizer

Earlier chapters asked who pays for media and how content travels. This chapter asks **what gets talked about at all**.

The Summer of the Shark showed that in 2001, shark coverage surged in the United States although attacks were not unusually high. Coverage and events can come apart. This unit supplies the first reason: somebody has to **choose**, and the space to choose into is small.

Three terms carry the unit:

| Term | Plain meaning |
| --- | --- |
| **Limited news slots** | The few positions that get noticed: front-page spots, minutes in a broadcast, the top of a screen |
| **Gatekeeping** | Deciding which candidate stories pass into those slots and which are stopped |
| **News values** | Traits that make a story more likely to pass, such as affecting many people, conflict or surprise |

> [!question] Entry Prediction  
> It is 5 p.m. in the fictional town of Port Haven. Ten true stories are ready. A newspaper funded by subscriptions has **three** front-page slots.
>
> - **A.** Water bills will rise for every household
> - **B.** Warehouse fire with tall flames, nobody hurt
> - **C.** Famous singer from the town announces a breakup
> - **D.** Two city councilors shout at each other on video
> - **E.** A goat walks into a city hall meeting
> - **F.** An audit (an official check of the accounts) finds flood-wall repair money sat unused
> - **G.** Public school test scores are flat for a third year
> - **H.** The biggest local employer recalls a food product
> - **I.** Buses ran on time all day
> - **J.** Free vaccination drive on Saturday
>
> Write down your three picks. Then guess how many of them an evening TV news show, funded by ads, would also pick.

> [!check]- Answer & Why  
> Under the assumptions used below, the paper picks **F, A and G**, and the TV show shares **none** of them. Subscribers renew for information that affects their lives. An ad-funded show needs viewers to keep watching right now. Same stories, different incentive, different picks. If your picks differ, check which reward you had in mind.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the desk at 5 p.m.

The editor cannot print ten front-page stories. Choosing three means rejecting seven, even if all ten are true and worth knowing.

Stories also pass through more than one gate before reaching you.

```mermaid
flowchart LR
    E["Everything that happened"] --> G1{"Gate 1: what reporters notice and cover"}
    G1 --> C["Candidate stories"]
    G1 -.-> X1["Never reported"]
    C --> G2{"Gate 2: editor fills limited slots"}
    G2 --> P["Published prominently"]
    G2 -.-> X2["Cut or buried"]
    P --> G3{"Gate 3: feed ranks posts"}
    G3 --> S["What you see"]
    G3 -.-> X3["Ranked too low to be seen"]
```

Not every story goes through every gate. A newspaper bought at a stand skips the feed, and a bystander's video can skip the editor.

#### Representational: rate each story

Editors usually judge fast, without arithmetic. Writing the judgment as numbers makes it visible. Rate each story on five news values: 0 = none, 1 = some, 2 = strong.

| Story | Affects many | Conflict | Surprise | Famous name | Strong pictures |
| --- | --- | --- | --- | --- | --- |
| A. Water bills | 2 | 1 | 0 | 0 | 0 |
| B. Fire | 0 | 0 | 1 | 0 | 2 |
| C. Singer | 0 | 0 | 1 | 2 | 1 |
| D. Councilors | 0 | 2 | 1 | 1 | 1 |
| E. Goat | 0 | 0 | 2 | 0 | 2 |
| F. Flood-wall audit | 2 | 1 | 1 | 0 | 0 |
| G. Test scores | 2 | 0 | 0 | 0 | 0 |
| H. Recall | 1 | 0 | 1 | 1 | 0 |
| I. Buses on time | 1 | 0 | 0 | 0 | 0 |
| J. Vaccination drive | 1 | 0 | 0 | 0 | 1 |

These ratings are judgment calls. Another editor might give the audit more conflict, and that could change a close result.

#### Worked Example: the subscription paper

**Step 1. Count the slots.** There are 3.

**Step 2. Ask who pays.** Readers pay. Revenue depends on them renewing.

**Step 3. Turn the incentive into weights.** A weight says how much one news value counts. We assume readers renew for news that changes their lives, so "affects many" gets 3. Conflict and surprise help a little and get 1. Fame and pictures get 0. These weights are assumptions for the exercise, not measurements of real newspapers.

**Step 4. Score each story.** Multiply each rating by its weight, then add. For F:

$$
(2 \times 3) + (1 \times 1) + (1 \times 1) = 8
$$

| Story | F | A | G | H | D | I | J | E | B | C |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Score | **8** | **7** | **6** | 4 | 3 | 3 | 3 | 2 | 1 | 1 |

**Step 5. Fill the slots from the top.** F, A, G. The other seven are left off the front page, including the goat that many people would enjoy.

#### Faded Example: the evening TV show

> [!question] Your turn  
> The TV show has **3** slots and earns money from ads, so it needs viewers not to switch away. Its assumed weights are: strong pictures **3**, conflict **2**, surprise **1**, famous name **1**, affects many **1**. Use the ratings table. Which three run, and why do these differ from the paper's?

> [!check]- Answer & Why
>
| Story | D | E | B | C | F | A | J | H | G | I |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Score | **9** | **8** | **7** | 6 | 5 | 4 | 4 | 3 | 2 | 1 |
>
> **D, E and B** run: the shouting match, the goat and the fire. All three have something to watch. The audit falls to fifth because it affects many people but gives a camera little to show. No fact about the audit changed. The gate changed.

#### Abstract: the invariant rule

For any gate with $k$ slots:

$$
\text{story score} = \text{sum of } (\text{weight} \times \text{rating}) \quad\rightarrow\quad \text{run the top } k
$$

- **Slots** set how many stories can win.
- **Incentive** shapes the weights.
- **Candidates** limit the choice: a story that never reached the gate cannot be picked.

### First-Principles Mechanism & Misconceptions

#### Why gates must exist

Events are nearly unlimited. Reporters, pages, broadcast minutes and your own time are not. Any system with more candidates than slots must select, whether a person or software does it.

A feed may let you scroll for hours, but you stop at some point. Its real slots are the positions you reach before stopping.

A famous early study followed a newspaper's wire editor, nicknamed "Mr. Gates" (White, 1950). A **wire service** is an agency that sends ready-made stories to many outlets. He used only about one tenth of the wire copy he received, and his reasons for rejection ranged from lack of space to personal judgment. A later reanalysis (Hirsch, 1977) found that his mix of topics closely resembled the mix the wire services sent him. The earlier gate had already shaped what he could choose.

News values have been studied since at least Galtung and Ruge (1965). Lists differ between researchers, so treat the five used here as a working set.

#### Misconception: "The news is a mirror of everything that happened"

> [!question] Predict  
> Suppose every story on both the paper's front page and the TV show is accurate. Would a person who sees only the paper and a person who sees only the TV show have the same picture of Port Haven's day?

> [!check]- Answer & Why  
> **No.** The paper's reader learns of unused flood-wall money, higher water bills and flat test scores. The TV viewer learns of a shouting match, a goat and a fire. Nothing is false, yet the two pictures share no story.

**Refute.** A mirror shows everything in front of it in proportion. A gate does neither. It drops most candidates, and it favors the unusual over the ordinary. "Buses ran on time" affects many people but scores low almost anywhere, because normal days carry little surprise or conflict.

**Repair.** News is a **selection** from what happened, made under limited slots and incentives. Ask of any front page: *what were the candidates, who chose, and what did the chooser gain?*

#### Boundary conditions

- Selection is different from invention. A distorted overall picture can be built entirely from true stories.
- Gatekeeping needs no secret plan. Honest editors must still choose.
- A very large event, such as a major earthquake, would pass almost every gate. Incentives matter most among stories of similar size.
- The score is a model. Habit, deadlines, ethics and personal judgment also move real decisions, and ties need a human call.

### Contrasting Cases

|  | Wire editor | Video app feed | Complete public log (non-example) |
| --- | --- | --- | --- |
| Who chooses | A person | A ranking rule written by people | Nobody picks among entries |
| Candidates | Wire stories received | Posts available to show you | Every filed document |
| Slots | Space on the page | Top positions on your screen | All entries listed in date order |
| What is rewarded | What the editor and outlet value | Predicted actions, such as shares | Nothing |
| Same result for everyone? | Yes, one printed edition | Often no, ranked per viewer | Yes |
| Gatekeeping? | **Yes** | **Yes** | **No**, at this step |

The log is still not "everything that happened." Someone decided which kinds of events get filed. It simply adds no further selection when it lists them.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why two honest outlets given the same ten true stories can publish front pages with nothing in common.

> [!check]- Answer & Why  
> Each has fewer slots than candidates, so each must reject stories. Their incentives differ, so they put different weights on news values. Different weights reorder the same list, and only the top few get through. A full answer needs all three links: **scarce slots, different incentives, different weights**.

> [!question] 2. Discrimination  
> Which of these involve gatekeeping?  
> (a) A podcast host answers 4 of 30 listener questions.  
> (b) A city website automatically posts every council document it receives, in date order.  
> (c) A video app puts three clips at the top of your screen out of thousands available.

> [!check]- Answer & Why  
> **(a) and (c).** Both choose a few candidates for limited positions. It makes no difference that one chooser is a person and the other is software. (b) adds no selection at this step, although whoever produced the documents made earlier choices.

> [!question] 3. Novel transfer  
> A nonprofit newsroom is paid for by a foundation that wants reporting on children's health and schooling, and renews its grant yearly. Its daily email has **3** slots. Pick three, then predict the three a feed that rewards comments and shares would put on top.
>
> 1. School lunch program loses funding for 4,000 pupils
> 2. The mayor's dog interrupts a press briefing
> 3. Measles cases at local clinics rise from 6 to 12 in a month
> 4. Basketball star opens a restaurant
> 5. Video of a street brawl, no serious injuries
> 6. School board approves new bus routes
> 7. Two party leaders trade insults online
> 8. Photos of a double rainbow over the harbor
> 9. Audit finds 1 in 5 classrooms lacks working ventilation
> 10. A downtown bank branch closes

> [!check]- Answer & Why  
> **Newsroom: 1, 3 and 9.** Each bears directly on children's health or schooling, which is what keeps the funding coming. Story 6 concerns schools but probably matters less. Measles "doubling" is a small count, 6 to 12, but the subject fits the newsroom's purpose closely.
>
> **Feed: likely 5, 7 and 2.** Conflict tends to draw comments, and a surprising, light clip tends to be shared. Choosing 8 or 4 can be defended if you argue that pictures or fame would draw more shares. This is a prediction, since real results depend on the rule and the viewer.

> [!question] 4. Spiral link: Write the Ranking Rule Yourself  
> A feed scores posts as $1 \times \text{likes} + 3 \times \text{comments} + 5 \times \text{shares}$, using predicted actions per 1,000 viewers. It has **3** top positions. Which Port Haven stories win, and what here plays the role of the editor's weights and slots?
>
| Story | Likes | Comments | Shares |
| --- | --- | --- | --- |
| A. Water bills | 10 | 15 | 12 |
| C. Singer | 60 | 30 | 10 |
| D. Councilors | 30 | 50 | 25 |
| E. Goat | 90 | 20 | 40 |
| F. Flood-wall audit | 8 | 12 | 8 |

> [!check]- Answer & Why  
> Scores: E = 350, D = 305, C = 200, A = 115, F = 84. The winners are **E, D and C**. The audit, first in the paper, comes last here.
>
> The **signal weights** play the role of the editor's weights on news values, and the **top positions** are the slots. The difference is the input: this feed scores what viewers are predicted to do, while our editor rated traits of the story. Both are gates.

### Retention Anchors

**Primitives**

- **Limited news slots:** fewer noticed positions than candidate stories.
- **Gatekeeping:** choosing what passes into those positions.
- **News values:** story traits that raise the chance of passing.

**Causal edges**

- Scarce slots → selection is unavoidable.
- Incentive → weights on news values → which stories rank highest.
- Earlier gates → limit what later gates can choose.
- Different gate → different picture of the same day.

**Refuted**

- "The news mirrors what happened." It is a selection, and accurate stories can still add up to a lopsided picture.

**Transfer procedure:** count the slots → find who pays → set weights → rate candidates → take the top few → name what was left out.
