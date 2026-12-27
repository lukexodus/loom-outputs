## Lottery Winners: When the World Flips the Coin

### Advance Organizer

In ch07.it01 you let a coin choose who got the treatment, which cuts every arrow *into* the treatment, so hidden traits balance out on average.

Often you can't flip that coin. You can't hand strangers fortunes to study money and health, or force families to drink dirty water. But sometimes the world has already done the sorting in a coin-like way, and a careful observer can borrow it.

| How people got sorted | What you can do |
| --- | --- |
| They chose, or someone chose for them | Hold measured confounders fixed, and worry about the rest |
| **Something coin-like sorted them, and you only watched** | **Compare them almost as you would an experiment (this unit)** |
| You flipped the coin | Run a randomized experiment |

The problem this unit solves is telling a real borrowed coin from a fake one.

> [!question] Entry Prediction  
> A town raffle draws its winners at random. A year later:
>
|  | People | In good health |
| --- | --- | --- |
| Won | 600 | 360 (60%) |
| Did not win | 1,400 | 970 (about 69%) |
>
> The draw was honest. Does winning damage health? Commit to **yes**, **no**, or **I need to know something first**, and if it is the third, write down what.

> [!check]- Answer & Why  
> **You need to know something first:** did everyone have the same chance of winning? An honest draw picks among *tickets*. If some people bought more chances than others, then buyers helped decide their own odds, and that choice may be linked to their health.

### Intuition to Formalism (Concreteness Fading)

All numbers in the windfall and raffle examples are invented for teaching.

#### A broken study

A survey finds that 80% of people who received a large sum of money report good health, against 60% of those who did not. The headline says "Money buys health."

Two rivals are waiting. A **common cause**: a comfortable family may supply both the money (through inheritance) and the health. **Reverse causation**: healthy people can work more and so end up with more money. The people who got money were never sorted by anything like a coin.

#### Opening up the raffle

A **windfall** is sudden money, and a raffle hands out windfalls by draw. This raffle sold two things: a **single** ticket (wins 1 time in 10) and a **bundle** (wins 1 time in 2). Each person bought one or the other.

| Bought | Result | People | Good health a year later |
| --- | --- | --- | --- |
| Single | Won | 100 | 85 (85%) |
| Single | Lost | 900 | 720 (80%) |
| Bundle | Won | 500 | 275 (55%) |
| Bundle | Lost | 500 | 250 (50%) |
| **All** | **Won** | **600** | **360 (60%)** |
| **All** | **Lost** | **1,400** | **970 (about 69%)** |

Winners do **5 percentage points better** among single buyers and 5 points better among bundle buyers, yet about 9 points *worse* when everyone is pooled. This is **Simpson's paradox**.

The cause is unequal case mix. Most winners (500 of 600) are bundle buyers, who in this town were in worse health anyway. Most losers (900 of 1,400) are single buyers. Give both groups the same half-and-half mix and you get:

- Winners: $(85 + 55) \div 2 = 70\%$
- Losers: $(80 + 50) \div 2 = 65\%$

#### The causal sketch

```mermaid
flowchart TD
    C["Buyer's life circumstances"] --> T["Single or bundle"]
    C --> H["Health a year later"]
    T --> W["Winning"]
    D["The draw"] --> W
    W -->|"effect we want"| H
```

There is a back route from Winning to Health: Winning ← Ticket type ← Circumstances → Health. Comparing people **with the same ticket type** blocks it.

Now look at what is *missing*: no arrow runs from a person's circumstances into the draw. That missing arrow is the whole argument.

#### Naming the pieces

The **exposure** is the thing whose effect you are asking about (here, winning).

- A **natural experiment** is a study where a process the researcher did not run sorted people into exposed and unexposed in a coin-like way.
- **"As-if random" assignment** means that, among the people being compared, the chance of being exposed has nothing to do with anything else that affects the outcome.
- A **balance check on earlier traits** compares the groups on things that were already settled *before* the sorting. A coin flip should leave them looking alike.

A fair raffle is truly random among equal tickets. Other sorting processes are not literal draws, so "as-if random" is a claim that someone has to argue for.

#### The balance check in action

Suppose we also know who was in good health the year **before** the draw.

| Compared | Winners, before | Losers, before | Looks balanced? |
| --- | --- | --- | --- |
| Single buyers | 80% | 80% | Yes |
| Bundle buyers | 50% | 50% | Yes |
| Everyone pooled | 55% | about 69% | **No** |

The pooled groups differed by about 14 points before anyone had won anything. Winning cannot have caused that. (Real data would wiggle a little; these matches are tidier than life.)

#### The invariant rule

Ask these in order:

1. **What exactly did the sorting?**
2. **Who could choose or steer it?** Check the people exposed, officials, staff, and anyone who knew something about them.
3. **Among whom were the chances equal?** Compare only within those groups.
4. **Were the groups alike on earlier traits?**
5. **Who dropped out or was filtered out afterwards?**

Balance supports the case. It cannot rescue a sorting process that someone could steer.

#### Worked example: John Snow and London's water, 1854

Two companies piped water to many London homes. Lambeth had moved its intake upstream, away from the city's sewage. Southwark and Vauxhall still drew from the polluted stretch of the Thames. Snow counted cholera deaths over the first seven weeks of the 1854 epidemic.

**Step 1: Name the exposure and the sorter.** The exposure is which company's water reached a house. The sorter was the history of which pipe had been connected to it.  
*Why:* you cannot judge the coin until you know what the coin was.

**Step 2: Ask who could choose.** Snow argued that residents mostly had not chosen: connections were often made years earlier or by landlords, and many people did not know their supplier. The intake move also came after most of those connections.  
*Why:* people could hardly pick a pipe to suit a difference in water that did not yet exist.

**Step 3: Check balance.** Snow reported that in mixed districts the two companies served the same streets, rich and poor, large houses and small, with similar occupations.  
*Why:* this is evidence that wealth and neighborhood were not lined up with the water. It was a description, not a full table of measurements.

**Step 4: Compare rates.** The unit of observation is the **house**.

| Company | Houses | Cholera deaths | Deaths per 10,000 houses |
| --- | --- | --- | --- |
| Southwark and Vauxhall | 40,046 | 1,263 | about 315 |
| Lambeth | 26,107 | 98 | about 37 |

*Why:* the companies served different numbers of houses, so raw death counts would mislead.

**Step 5: Give a verdict with its limits.** The rate was about 8 times higher with the dirtier water, which is very hard to explain by chance or by modest imbalances. One limit: these totals cover *all* houses each company supplied, including areas outside the intermingled streets, where the as-if random argument is weaker.

#### Faded example: school places by draw

A popular school has 600 applicants for 300 places and offers them by random draw.

|  | Offered a place (300) | Not offered (300) |
| --- | --- | --- |
| Earlier average test score | 61 | 61 |
| Has a university-educated parent | 40% | 39% |
| Graduated | 240 | 210 |

Of the 300 offered, 200 attended (175 graduated) and 100 declined (65 graduated).

Steps 1 and 2 are done for you: the sorter is the draw, and applicants could choose to *apply* but could not steer *who was drawn*.

> [!question] Your turn: steps 3 to 5  
> Write out: (a) the balance verdict, (b) which two groups you compare and the gap in percentage points, (c) why comparing the 200 attenders with the non-offered is wrong.

> [!check]- Answer & Why  
> **(a)** Balanced. The test scores match, and a 1-point parent gap is well inside the luck margin for 300 people (about $1/\sqrt{300}$, roughly 6 points).
>
> **(b)** Compare **as assigned**: offered $240/300 = 80\%$ against not offered $210/300 = 70\%$, a gap of **10 percentage points**. This is the effect of being *offered* a place.
>
> **(c)** Attending was a choice. The attenders graduated at $175/200 = 87.5\%$, but they were filtered out of the offered group after the draw, perhaps for being more motivated. The non-offered group was never filtered that way, so the 17.5-point gap mixes school with self-selection.

### First-Principles Mechanism & Misconceptions

#### Why borrowing a coin works

A gap between two groups can come from the exposure, from other differences between the groups, or from luck. A coin-like sorter has no arrows coming into it from people's traits, so it removes **systematic** differences, including ones nobody measured. It does **not** remove luck, so you still need the luck margin.

Unlike in an experiment you run, you only **observed**. You did not watch the coin being flipped under your own rules, so you must argue that it really was one.

#### Misconception: "Any policy change or real-world event is a natural experiment"

> [!question] Predict  
> A city installs speed cameras on the 20 streets that had the most crashes last year. No resident volunteered. Is this a natural experiment? Decide, and say why.

> [!check]- Answer & Why  
> **No.** Residents could not choose, but **officials could**, and they chose using the very thing being measured.

**Refute.** Suppose camera streets averaged 12 crashes last year and other streets averaged 3. The balance check fails at once. Now suppose camera streets average 8 this year. A headline says "Cameras cut crashes from 12 to 8." But streets picked for an extreme year tend to fall back anyway: **regression to the mean**.

**Repair.** "Imposed from outside" is not the test. The test is whether **anyone** could steer exposure using information related to the outcome. If 40 streets had qualified equally and the city had drawn 20 names from a hat, comparing those two sets *would* be a natural experiment.

#### Three more traps

> [!question] Predict all three
>
> 1. The pooled raffle shows winning linked to *worse* health. Does that link show winning causes harm?
> 2. That pooled gap has $p < 0.05$. Is the harm claim now established?
> 3. The town is 100 times bigger, with the same proportions. Does the pooled gap disappear?

> [!check]- Answer & Why
>
> 1. **No. Correlation does not imply causation.** Here the link is negative while the within-ticket effect is positive.
> 2. **No.** A small p-value says a gap that large would be rare under shuffling if nothing were going on. It does not say *why* the groups differ. Confounding can produce tiny p-values.
> 3. **No. A larger sample does not remove bias.** The luck margin shrinks, leaving you very precise about the wrong number: still about $-9$ points.

#### Boundary conditions

| Design | What protects you | What can still break it |
| --- | --- | --- |
| Randomized experiment | Your own coin | Differential dropout, non-compliance handled wrongly, filtering after assignment, spillover |
| Natural experiment | Someone else's coin, which you must defend | All of the above, plus secret steering of the coin |
| Statistical adjustment (reports say "controlled for", often using a tool called *regression*) | Holding **measured** confounders fixed | Unmeasured confounders, holding a mediator fixed, selecting on a collider |

Balance checks have limits too:

- **Passing is not proof.** Unmeasured traits may differ.
- **Small groups hide gaps.** With 100 people, the luck margin is about 10 points.
- **One odd row can be luck.** Check 20 independent traits at the 0.05 threshold, and the chance of at least one false alarm is $1 - 0.95^{20}$, about 64%.
- **Use only earlier traits.** Something measured afterwards may have been changed by the exposure.

A clean result also has limited **external validity**. A raffle tells you about people who buy tickets, at those prize sizes. A large enough inheritance for a non-gambler may act differently. Real lottery researchers face this: a study of Swedish lottery players, comparing people with similar ticket holdings, found little clear effect of the extra wealth on adult death rates. That does not show that money never matters for health.

### Contrasting Cases

| Case | Who could steer? | Verdict |
| --- | --- | --- |
| Raffle winners vs losers **with the same ticket type** | No one, if the draw is honest | **Natural experiment** (a literal draw) |
| Snow's intermingled households | Residents rarely chose, and not on the basis of the later water difference | **Plausible natural experiment** (argued, not drawn) |
| Emergency arrivals get new care on odd-numbered dates and old care on even ones | Patients can hardly time an emergency; check that staff cannot shift records | **Plausible**, pending balance and staff checks |
| *Non-example:* booked patients get new care on odd-numbered dates | Staff and patients can pick the date | **Not as-if random** |
| *Non-example:* a new government savings account, joiners vs non-joiners | Each person chose to join | **Not a natural experiment**, despite being a new policy |

The third and fourth rows use the same odd/even rule. What changes the verdict is whether anyone can see it coming **and act on it**.

### Exit Check (Unassisted Production)

Write each answer before opening it.

> [!question] 1. Mechanism recall  
> Without looking up, explain why a fair draw lets you read a gap as a causal effect. Include *among whom* and one thing the draw does not remove.

> [!check]- Answer & Why  
> A good answer says: among people with equal chances, nothing about them influences who is drawn, so the groups match on average on measured and unmeasured traits. A remaining gap is therefore the effect of the exposure **plus luck**. The draw does not remove noise, and it does not protect against filtering afterwards.

> [!question] 2. Discrimination  
> Which is the strongest natural experiment? Give a reason for rejecting each of the other two.
>
> - (a) Towns that voted to add fluoride to water, compared with towns that voted not to
> - (b) Families on one waiting list, given new apartments by computer draw, compared with those not drawn
> - (c) Schools whose principals banned phones, compared with schools whose principals did not

> [!check]- Answer & Why  
> **(b).** Neither families nor officials control the draw. In (a), voters chose, and towns that vote yes may differ in income or dental care. In (c), principals chose, perhaps *because* their schools already had problems.

> [!question] 3. Novel transfer  
> "Renovation slashes asthma: 70 asthma visits per 1,000 tenants in renovated buildings against 130 elsewhere. 50,000 tenants, $p < 0.001$." Landlords applied for the renovation money. Before the program, 15% of the applying buildings had damp complaints, against 35% of the others.
>
> Write: your verdict, the likely direction of bias, the absolute and relative differences, and a better design.

> [!check]- Answer & Why  
> **Verdict:** the causal claim is not established. Landlords chose, and the groups already differed in damp, which can plausibly affect asthma.
>
> **Direction:** likely **inflates** the benefit, since renovated buildings started out drier. It might account for part or all of the gap.
>
> **Differences:** $130 - 70 = 60$ fewer visits per 1,000 (6 percentage points if each visit is a different tenant), or about 46% lower.
>
> **Why size and p do not help:** they address luck, not who chose.
>
> **Better design:** draw by lot among eligible applicants, check balance, and compare as assigned.

> [!question] 4. Spiral link  
> "90% of raffle winners say they are happy. Winning makes people happy." Using ch01.it03 ("compared to what?") and ch07.it01 (cutting arrows), say what is missing and what comparison you would run.

> [!check]- Answer & Why  
> There is **no comparison group**. Losers might be 88% happy, which would leave a gap of only 2 points. Compare winners with losers **holding the same number of chances**. Within that group, the draw leaves no arrow from a person's traits into winning. You did not flip it yourself, so also check earlier happiness and who failed to answer the follow-up. If unhappy losers stop replying, the comparison is filtered.

### Retention Anchors

**Primitives**

- **Natural experiment:** a coin-like sorting you did not run.
- **As-if random:** exposure chances are unrelated to anything else affecting the outcome.
- **Balance check:** were the groups alike on traits fixed beforehand?

**Causal edges**

- Draw → exposure → outcome: the route you want.
- Traits → chooser → exposure, with traits → outcome: the route that breaks the claim.
- Ticket type → winning: compare within ticket type.

**The two questions:** Who could choose? Did the groups look alike beforehand?

**Refuted**

- "A new policy is a natural experiment." Not if someone could steer it.
- "Correlation shows causation." It can even point the wrong way.
- "$p < 0.05$ means the claim is true." It does not test who chose.
- "Big samples fix bias." They only shrink luck.
- "Balanced on what we measured means balanced on everything." It does not.
