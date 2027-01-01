## Chapel Hill: What to Think About

### Advance Organizer

**Where you are:** Chapter 4 is about what gets talked about. The last unit showed how stories get chosen. This one asks whether those choices change what the audience thinks is important.

**Two refreshers:**

- **Would it have happened anyway?** A causal claim compares what happened with the counterfactual, meaning what would have happened without the supposed cause.
- **Gatekeepers and scarce space:** News has limited slots, so someone or something decides which issues get them.

**Problem solved:** A campaign or platform gets lots of attention for an issue, and people then say the issue matters. You will learn what that pattern can show, what it cannot, and what test would tell you more.

> [!question] Entry Prediction  
> For several weeks, a town's news gives crime more space than any other issue, and residents rank crime as the top problem.
>
> 1. Can you conclude that the news caused the ranking?
> 2. If researchers quietly added more crime stories to some viewers' newscasts, what would you expect to change most directly: **how important** viewers think crime is, or **which crime policy** they support?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **Not from this alone.** News may have raised residents' concern, residents' concern may have drawn more news, or a crime wave may have raised both.
> 2. **Importance is the effect this theory predicts.** More stories keep the problem in view. Two people can both call crime urgent and want opposite policies, so a change in position needs its own evidence.

### Concrete-to-Abstract Model

#### The case: 1968, Chapel Hill, North Carolina

During a US presidential campaign, researchers Maxwell McCombs and Donald Shaw compared two lists:

- **The voters' list.** They interviewed 100 not-yet-committed voters and asked which main problems government should act on. [fbaum.unc.edu](https://fbaum.unc.edu/teaching/articles/POQ-1972-McCOMBS-176-87.pdf)
- **The news list.** They counted issue coverage in newspapers, news magazines and evening TV newscasts that served those voters. [fbaum.unc.edu](https://fbaum.unc.edu/teaching/articles/POQ-1972-McCOMBS-176-87.pdf)

Then they checked for **correlation**, meaning whether two things move together. Here: did issues with more coverage also get named by more voters?

They did, very closely. A correlation score runs from $-1$ (exactly opposite) through $0$ (no straight-line pattern) to $+1$ (perfect match). For the most prominent news items, the score was +.967. [fbaum.unc.edu](https://fbaum.unc.edu/teaching/articles/POQ-1972-McCOMBS-176-87.pdf)

The score compared only five broad issues: foreign policy, law and order, fiscal policy (taxes and spending), public welfare and civil rights. It also compared the voters as a group, not each person with the news that person saw.

#### Two new terms

- **Issue salience** is how important or prominent an issue is in someone's mind. You might measure it as the share of people naming it the top problem.
- **Agenda-setting** is the effect in which more news emphasis on an issue raises its salience for the audience. The "agenda" is the ranked list of what seems to matter.

Political scientist Bernard Cohen had put the idea memorably in 1963: the press shapes "what to think about" far more reliably than what to think.

<!-- tapestry-visual:start id=ch04.it03.v1 -->
![A spotlight lights one of four chairs, which holds a gavel. The other chairs hold a globe, coins and a first-aid kit in dim light. Audience members all look at the lit chair but react differently, some approving, some disapproving, some arguing.](Attachments/ch04_it03_v1.webp)
*Attention can make one issue stand out while people still disagree about it.*
<!-- tapestry-visual:end id=ch04.it03.v1 -->

**Reading the picture:** The **spotlight** is news attention, the **lit chair** is the salient issue, and the **disagreeing audience** shows that noticing an issue is separate from taking a side.

**Where the picture breaks:** Real attention comes from many outlets and comes in degrees. People also learn from friends and direct experience. And audiences can help steer the light, which the one-way beam hides. That last gap is the next problem.

#### Why the match did not settle the cause

The **direction-of-cause problem** is this: two things move together, but the pattern does not show which one pushes the other. A confounder, a third factor driving both, is a further possibility.

```mermaid
flowchart TB
  subgraph S["Survey match: three explanations fit"]
    direction LR
    M1["News emphasis"] -->|"A: news leads"| P1["Issue salience"]
    P2["Public interest"] -->|"B: audience leads"| M2["News emphasis"]
    E["Events"] -->|"C: third cause"| M3["News emphasis"]
    E -->|"C: third cause"| P3["Issue salience"]
  end
  subgraph X["Experiment: researcher sets the coverage"]
    direction LR
    R["Random assignment"] --> T["More or fewer stories"]
    T --> P4["Compare salience between groups"]
  end
  S -->|"test A directly"| X
```

Path B is realistic because of incentives. An outlet that earns money from attention has a reason to cover what its audience already cares about.

McCombs and Shaw saw the limit themselves: their correlations fit agenda-setting without proving it. They argued that voters adjusting to mostly national news was more believable than the news adjusting to Chapel Hill voters. That is a reasonable argument, but not a test. It also leaves events, and the interests of the national audience, as possible explanations. [fbaum.unc.edu](https://fbaum.unc.edu/teaching/articles/POQ-1972-McCOMBS-176-87.pdf)

#### The later test: change the news on purpose

Shanto Iyengar, Mark Peters and Donald Kinder ran experiments, published in 1982, with residents of New Haven, Connecticut. Over several days, participants watched network newscasts that the researchers had secretly edited by inserting archived stories. Different groups got different amounts of coverage of particular problems. [drexel](https://drexel.edu/greatworks/Theme/Spring/~/media/Files/greatworks/SP11/WK4_4_Iyengar_1982.ashx)

| Problem given extra coverage | Rank in viewers' importance ratings, before → after |
| --- | --- |
| Defense, first experiment | 6th → 2nd of 8 |
| Defense, second experiment | 6th → 4th |
| Pollution, second experiment | 5th → 2nd |
| Inflation, second experiment | No clear change |

The authors' explanation for inflation was that people already rated it so high that it had little room to rise. [drexel](https://drexel.edu/greatworks/Theme/Spring/~/media/Files/greatworks/SP11/WK4_4_Iyengar_1982.ashx)

**Why this helps:** The researchers, not the viewers, decided who saw the extra stories. So viewers' earlier interest could not have chosen their coverage. Outside events reached all groups, so they do not explain a difference between groups.

**Limits:** The groups were small, at 13 to 15 people, and attrition (people dropping out) muddied part of the first experiment's design. Effects were checked only a day after the last broadcast. [drexel](https://drexel.edu/greatworks/Theme/Spring/~/media/Files/greatworks/SP11/WK4_4_Iyengar_1982.ashx)

**The invariant:** A match between news and public concern shows that they move together. To show that news moves concern, you need evidence about what concern would have been **with different news**.

#### Link back to the outcome ladder

Salience is a separate question from the four rungs you already know. Measure it on its own.

| Measure | Question it answers | Crime example |
| --- | --- | --- |
| Exposure | Did they encounter it? | Saw a crime story |
| Factual belief | What do they think is true? | "Burglaries rose" |
| **Issue salience** | How much does it matter? | "Crime is the top problem" |
| Attitude | What do they favor or oppose? | Supports more patrols |
| Behavior | What do they do? | Attends a meeting |

A change in one row does not guarantee a change in another.

### Worked → Faded Practice + Misconception Repair

#### Worked example: ferry safety (invented town and numbers)

A local news site in Port Alder publishes many ferry-safety stories. An official says, "The coverage made people care."

|  | January | April |
| --- | --- | --- |
| Front-page stories on ferry safety, out of 120 that month | 6 (5%) | 30 (25%) |
| Residents naming it the top problem, out of 200 surveyed | 12 (6%) | 44 (22%) |

**Step 1. Name the two measures.** News emphasis is the share of front-page stories. Salience is the share of residents naming the issue first. *Why:* Shares allow fair comparison, and "people care" is too vague to test.

**Step 2. State the pattern.** Emphasis rose 20 percentage points and salience rose 16. *Why:* This is consistent with agenda-setting, but it is only a match.

**Step 3. List rival explanations.**

- Residents' complaints led editors to run more stories.
- A ferry accident in February produced both the stories and the concern.

*Why:* Each could create the same table without coverage doing the main work.

**Step 4. Check timing.** With surveys only in January and April, you cannot tell whether concern or coverage rose first. *Why:* Concern rising first would count against "news leads." Coverage rising first would help, but an accident could still be behind both.

**Step 5. Design a test.** Randomly split 300 volunteers. One group's week of news includes extra ferry stories, and the other's includes other stories instead. Suppose the top-problem share is 33 of 150 (22%) with extra stories and 18 of 150 (12%) without. *Why:* Both groups lived through the same accident, and chance, not interest, decided who saw what.

**Step 6. Limit the claim.** "Extra coverage raised ferry safety's salience by 10 percentage points among these volunteers at the end of the week." This does **not** show that coverage caused all of the town's 16-point rise, that the effect lasts, or which safety policy people want.

#### Faded practice: school lunches (invented)

A school-lunch hashtag floods a video app with a ranked feed. In a survey, people who saw many lunch videos are much more likely to call school lunches a top issue.

- **Measures (done):** Number of lunch videos seen, and share naming lunches as a top issue.
- **Pattern (done):** The two move together.

> [!question] Finish the diagnosis
>
> 1. Give one reverse-direction explanation that uses how a ranked feed works.
> 2. Give one third-cause explanation.
> 3. A test randomly assigns 400 users to two feeds. Lunches are named a top issue by 60 of 200 with extra videos and 36 of 200 without. Calculate the difference and state the claim it supports.

> [!check]- Answer & Why
>
> 1. **Reverse direction:** People who already cared watched and shared lunch videos, so the feed showed them more. *Why:* Their salience affected their exposure. This can become a reinforcing loop, with influence running both ways.
> 2. **Third cause:** For example, being a parent of a school child could lead someone both to see more lunch videos and to care more about lunches. A new menu announcement could also be a shared cause.
> 3. $60/200 = 30\%$ and $36/200 = 18\%$, a difference of **12 percentage points**. Claim: adding these videos raised lunch salience among the tested users over the test period. *Why not more:* It does not show how much of the original survey gap the videos caused, or whether anyone's preferred lunch policy changed. Nor does it show that feed ranking is the only route to concern.

#### Misconception repair

**"Agenda-setting means media tell people which side to take."**  
It does not. Agenda-setting is about **importance**. "Immigration is a top issue" can be said by someone who wants more of it or less. It also does not mean audiences passively absorb whatever they are shown; the inflation result is a reminder that what people already think matters. This is not proof that coverage *never* moves positions. That is a separate claim needing separate evidence.

**"The Chapel Hill correlation proved that media caused the ranking."**  
It did not. A score near $+1$ says the two patterns match closely. It does not say which came first or what else might explain them. Even a very high score leaves the direction open. The experiments added support for "news can lead," within their limits. They did not show that audiences never lead news.

### Exit Check (Production & Transfer)

> [!question] Part A: Explain the cause  
> In three or four sentences, explain why Chapel Hill left the direction of cause open and how the later experiments tested it.

> [!check]- Answer & Why  
> Chapel Hill compared news coverage with voters' issue concerns as they already existed and found a close match. News could have raised concern, audience interest could have shaped news, or events could have driven both. The later experiments changed what different groups saw and then compared their salience. *Why this matters:* Because viewers did not choose their own extra coverage, their prior interest cannot explain the difference that coverage produced between groups, apart from chance.

> [!question] Part B: A new controversy (invented)  
> A video app is accused of "turning users against a new bus fare." Across one week of heavy fare videos, the share of users naming fares as a top issue rose from 8% to 27%. The share opposing the fare went from 55% to 56%.
>
> Evaluate the accusation, and name one test you would run.

> [!check]- Answer & Why
>
> - **Salience** rose $27 - 8 = 19$ percentage points.
> - **Position** barely moved, by 1 point. These figures give no good evidence that the app turned users against the fare.
> - **Cause of the salience rise is open.** The videos may have raised concern, existing concern may have led the ranked feed to show more of them, or the fare announcement may have produced both.
> - **Test:** With users' consent, randomly give some feeds more fare videos and others the usual amount. Then measure both salience and position, before and after.
>
> *Why measure both:* An effect on importance and an effect on sides are different claims. An overall share can also stay flat while some people switch each way, so follow the same individuals.

### Retention Anchors

**Core primitives**

- **Issue salience:** how much an issue matters in someone's mind.
- **Agenda-setting:** news emphasis raising salience.
- **Direction-of-cause problem:** a match alone does not show which side pushes which.

**Causal edges**

- News emphasis → salience (the agenda-setting path).
- Audience interest → news or feed emphasis (the reverse path).
- Events → both (a confounder).

**Boundary conditions**

- Importance is not a position, a factual belief or an action.
- Chapel Hill was a small, one-community, group-level comparison.
- An experiment supports a claim for its participants, material and time period.
- A null result for an already prominent issue does not mean coverage never matters.

**One-line test to carry forward:** *What moved, which could have come first, and compared with what?*

Next, you will ask what else might change once an issue has people's attention.
