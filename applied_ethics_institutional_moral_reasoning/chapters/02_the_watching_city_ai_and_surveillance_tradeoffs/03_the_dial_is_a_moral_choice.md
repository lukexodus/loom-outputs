## The Dial Is a Moral Choice

### Advance Organizer

You have already met the two ways a flagging system can be wrong. A **false alarm** flags someone who did nothing, and a **missed case** lets the real thing slip past.

Three refreshers:

- **What is vs. what ought to be:** facts alone do not tell you what to do, because you also need a premise about what matters.
- **One ventilator, two patients:** even a well-reasoned choice can leave someone's claim unmet, which is the **moral remainder**.
- **The flagging system:** different people pay for false alarms and for missed cases, and the **base rate** (how common the real thing is) affects how many of each occur.

This unit asks **who decides how many of each error there will be, and how**. The answer is often buried in settings that look purely technical. You will learn to find three of them: the line, the stand-in measure and the automatic setting. The same skill applies to hospital alarms, hiring software and benefit checks.

> [!question] Entry Prediction  
> A city runs a camera program at its bus station. It gives each rider a score from 0 to 100 for "likely pickpocket". Guards search the bags of riders who score high enough. The engineers say, "Give us a week of testing and we will find the correct cut-off."
>
> What can a week of testing deliver? Pick one and give a reason.
>
> - (a) The correct cut-off
> - (b) What each cut-off would do, but not which one to choose
> - (c) Nothing useful

> [!check]- Answer & Why  
> **(b).** Testing can estimate how many pickpockets each cut-off catches and how many other riders it searches. Those are factual claims. Choosing among them requires deciding how bad a wrongful search is compared with a missed theft, which is a value claim. Testing informs that judgment but cannot make it.
>
> If you chose (c), note that the judgment is much worse without the test results. Values need facts to work on.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete scene

All numbers here are invented for teaching. On a typical day, 1,000 riders pass through the station, and 20 of them are pickpockets.

The program cannot read minds. Pickpockets tend to score higher than other riders, but **the two groups overlap**. Some thieves look ordinary to the program, and some ordinary riders look suspicious to it.

The city must pick a **decision threshold**: the cut-off score at which something happens. Here, a score at or above the line means a bag search.

#### Step 2: The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 670 230" role="img" aria-label="Riders grouped into score bands, with three possible threshold lines at 40, 60 and 80" style="max-width:100%;height:auto">  
<title>Where the line falls among 1,000 riders (svg_diagram)</title>  
<g font-family="sans-serif" font-size="13" fill="currentColor">  
<text x="10" y="18" font-weight="bold">Score bands and rider counts (svg_diagram)</text>  
<text x="10" y="90">Not thieves (980)</text>  
<text x="10" y="140">Thieves (20)</text>  
<rect x="150" y="65" width="500" height="40" fill="`#4a90d9`" fill-opacity="0.18" stroke="currentColor" stroke-opacity="0.4" />  
<rect x="150" y="115" width="500" height="40" fill="`#d9822b`" fill-opacity="0.25" stroke="currentColor" stroke-opacity="0.4" />  
<g text-anchor="middle" font-size="15">  
<text x="250" y="90">833</text><text x="400" y="90">98</text><text x="500" y="90">41</text><text x="600" y="90">8</text>  
<text x="250" y="140">2</text><text x="400" y="140">4</text><text x="500" y="140">6</text><text x="600" y="140">8</text>  
</g>  
<g stroke="currentColor" stroke-width="2" stroke-dasharray="6 4">  
<line x1="350" y1="50" x2="350" y2="165" /><line x1="450" y1="50" x2="450" y2="165" /><line x1="550" y1="50" x2="550" y2="165" />  
</g>  
<g text-anchor="middle">  
<text x="350" y="42">line at 40</text><text x="450" y="42">line at 60</text><text x="550" y="42">line at 80</text>  
<text x="150" y="182">0</text><text x="350" y="182">40</text><text x="450" y="182">60</text><text x="550" y="182">80</text><text x="650" y="182">100</text>  
</g>  
<text x="400" y="212" text-anchor="middle">Everyone to the RIGHT of the chosen line is searched</text>  
</g>  
</svg>

Slide the line left with your finger. It sweeps up more thieves **and** more people who did nothing.

#### Step 3: Worked example

**Task:** compare the three lines, then say what it would take to prefer each one.

**Move 1: count each outcome.** Add up everything to the right of each line.

| Line | Thieves caught | Thieves missed | Innocent riders searched | Searches that find a thief |
| --- | --- | --- | --- | --- |
| 40 | 18 | 2 | 147 | about 11 in 100 |
| 60 | 14 | 6 | 49 | about 22 in 100 |
| 80 | 8 | 12 | 8 | 50 in 100 |

*Why:* before arguing about values, get the factual picture straight.

**Move 2: find the price of each step.**

- From 80 down to 60, you catch 6 more thieves and search 41 more innocent riders. That is about **7 innocent searches per extra thief**.
- From 60 down to 40, you catch 4 more thieves and search 98 more innocent riders. That is **24.5 innocent searches per extra thief**.

*Why:* "catches more thieves" hides the price. The price is what people actually disagree about.

**Move 3: state the value judgment as a number.** Let $W$ be the number of wrongful searches you judge to be **as bad as one missed theft**. Count the total harm in "wrongful searches' worth":

$$
\text{total} = W \times \text{thieves missed} + \text{innocent riders searched}
$$

A lower total is better.

| Your judgment | Line 40 | Line 60 | Line 80 | Preferred |
| --- | --- | --- | --- | --- |
| $W = 3$ | 153 | 67 | **44** | 80 |
| $W = 15$ | 177 | **139** | 188 | 60 |
| $W = 30$ | **207** | 229 | 368 | 40 |

*Why:* the program, riders and counts are identical in every row. Only $W$ changed, and the "best" line changed with it.

**Move 4: check what the sum leaves out.** The formula adds all searches together. It cannot see whether the 49 searches fall on 49 different people or on the same few riders every week. Someone who gives **priority to the worst off** would care a great deal about that.

*Why:* using a total is itself a value choice. And whichever line wins, some innocent riders are still searched. That remainder may call for an apology, a fast way to complain, or deletion of the record.

#### Step 4: Faded example

A second camera watches benches and alerts a medic when someone appears to have collapsed. Of 1,000 people on benches, 10 need help and 990 are just resting.

| Line | People in need reached | People in need missed | Resting people disturbed |
| --- | --- | --- | --- |
| 30 | 9 | 1 | 99 |
| 70 | 6 | 4 | 9 |

> [!question] Finish the analysis  
> Moving from 70 to 30 reaches 3 more people in need.
>
> 1. How many extra resting people are disturbed, and what is the price per extra person reached?
> 2. At what value of $W$ (here, disturbances as bad as one missed person) are the two lines tied?
> 3. Would your $W$ be higher here than in the pickpocket case? Why?

> [!check]- Answer & Why
>
> 1. $99 - 9 = 90$ extra disturbances, so $90 \div 3 = 30$ per extra person reached.
> 2. Set $1 \times W + 99 = 4 \times W + 9$. Then $3W = 90$, so $W = 30$. Above 30, the lower line is preferred. Below 30, the higher line is.
> 3. A defensible answer is yes. A missed collapse may cost a life, while a false alarm is a medic asking "Are you all right?" Each missed case is worse and each false alarm is milder, so more false alarms are worth accepting. This is a value argument resting on factual stipulations. If a false alarm meant being carried off against your will, $W$ would drop.

#### Step 5: Two more hidden settings

**The proxy measure.** A **proxy measure** is something you can count that stands in for the thing you actually care about. The city cares about theft, but it has no list of all thefts. It has a list of **thieves guards have caught**, and the program learned from that list.

Suppose riders from North and South each include 20 thieves per 1,000. In the past, guards checked 1 in 4 North riders and 1 in 2 South riders, without knowing who was guilty.

| Group | True thieves | Share checked | Thieves on record |
| --- | --- | --- | --- |
| North | 20 | 1 in 4 | 5 |
| South | 20 | 1 in 2 | 10 |

The records show twice as many South thieves, although the true numbers are equal. A program that learns from them can score South riders higher. More of them are then searched, more are recorded, and the lopsided record feeds itself.

**The default setting.** A **default setting** is what happens when nobody actively chooses. Suppose the city adds face matching, which identifies riders from stored photos.

| Design | What riders do | Riders enrolled out of 1,000 |
| --- | --- | --- |
| On unless you switch it off | 50 switch it off | 950 |
| Off unless you switch it on | 80 switch it on | 80 |

Both designs offer the same two choices. Yet enrollment differs by 870 people, mostly riders who did nothing. They may be busy, unaware or trusting, so their silence is weak support for calling this **meaningful consent**.

#### Step 6: The abstract rule

```mermaid
flowchart LR
    G["Real goal: prevent theft"] --> P["Proxy: resemblance to recorded thieves"]
    P --> S["Score 0 to 100"]
    S --> T{"At or above the line?"}
    T -->|Yes| D["Default: search unless someone cancels"]
    T -->|No| N["Rider walks on"]
    D --> A["Thief caught"]
    D --> B["Innocent rider searched"]
    N --> C["Theft missed"]
    N --> E["Innocent rider left alone"]
    V["Value judgments"] -.-> P
    V -.-> T
    V -.-> D
```

For any technical design, ask:

| Find the... | Ask | Predict |
| --- | --- | --- |
| **Line** | What score triggers action? | Making the action easier to trigger usually gives fewer missed cases and more false alarms |
| **Proxy** | What is counted, and what does it stand in for? | The burden shifts toward people the proxy makes look worse than they are |
| **Default** | What happens if nobody acts? | People who do not or cannot act get the automatic result |

Then ask of each: **Who gains? Who loses? Who chose it, and who must answer for it?**

### First-Principles Mechanism & Misconceptions

#### Why the trade-off exists

A score is a clue, not a certainty. When some innocent riders and some thieves get similar scores, any line through that shared region puts people on the wrong side. Moving the line changes **which kind** of wrong you get.

There are boundaries to this claim:

- **No overlap:** if every thief scored above 70 and everyone else below 50, any line between would make no errors. Picking a number in that gap would matter very little. Whether to watch riders at all would still be a value question.
- **Better technology:** less overlap makes the trade cheaper. While overlap remains, the trade does not disappear.
- **Doing nothing:** switching the program off belongs in the option set. It misses all 20 thieves and searches no one.

#### Misconception: "Engineers can find the one correct setting without value judgments"

> [!question] Predict  
> An engineer replies, "Easy. Choose whichever setting is **most accurate**, meaning it gets the most riders right. No values needed." Which setting wins?

> [!check]- Answer & Why  
> Count the riders handled correctly, out of 1,000:
>
| Setting | Correct | Thieves caught |
| --- | --- | --- |
| Line 40 | $18 + 833 = 851$ | 18 |
| Line 60 | $14 + 931 = 945$ | 14 |
| Line 80 | $8 + 972 = 980$ | 8 |
| Switched off | $0 + 980 = 980$ | 0 |
>
> Switching the program off ties for most accurate while catching nobody.

**Refute:** "Most accurate" treats one wrongful search as exactly as bad as one missed theft. That is $W = 1$, a value judgment presented as neutral arithmetic. Because thieves are rare (a low base rate), leaving everyone alone is right 980 times in 1,000.

**Repair:** say, "Engineers can show what each setting does. Someone accountable must decide which mix of errors is acceptable, and say why." A word like *optimal* bundles a fact with a value, so always ask, "Best at what, and for whom?"

#### Two related traps

**"We have a rule, so it is fair."** "Search everyone at 60 or above" treats equal scores equally. It does not show that 60 is the right line or that the scores were earned equally. A rule can carry a value choice without settling the argument about it.

**"We meant well, so the system is fine."** The city can sincerely want safer riders and still learn from lopsided records. Intentions describe the designers. Error burdens describe what happens to riders, and you have to check them directly.

#### Who pushes the dial?

People in institutions face **incentives** that can favor one setting. In this invented city:

| Who | What they are rewarded or blamed for | Likely push |
| --- | --- | --- |
| Company selling the program | Advertising a high catch count | Lower line |
| Station manager | Public complaints about theft | Lower line |
| Guard supervisor | Too few staff for many searches | Higher line |
| Wrongly searched riders | Often have no seat in the meeting | No push unless someone gives them one |

A brochure saying "catches 18 of 20" can be true and still leave out the 147 other riders searched.

### Contrasting Cases

|  | Hospital fall alarm | School exam monitor | Camera clock running 10 minutes slow |
| --- | --- | --- | --- |
| **Line** | Risk score that sets off a bed alarm | Number of glances away that flags a student | None |
| **Proxy** | Falls written in staff reports, standing in for actual falls | Looking away, standing in for cheating | None, since a trusted clock checks it directly |
| **Default** | Alarm on unless a nurse turns it off | Video kept unless someone deletes it | Not the issue |
| **Who may gain** | Patients who would have fallen | Honest students, if cheating is deterred | Anyone relying on the records |
| **Who may lose** | Patients kept in bed who could walk safely (autonomy) | Students who look away to think; students who feel unable to behave naturally (chilling effect) | No group is meant to carry a cost |
| **Verdict** | Value choices inside | Value choices inside | **Non-example:** a factual error to correct |

The test is not whether something involves technology. Ask whether **changing the setting moves benefits or burdens between people in a way that facts alone cannot justify**.

Disagreement can be of either kind. "The monitor wrongly flags 5 students in 100" is a factual claim that testing can check. "That is an acceptable price for catching cheaters" is a value claim. Two people can agree completely on the first and still disagree on the second without either having made a factual mistake.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Why does lowering the pickpocket line trade missed cases for false alarms? When would moving the line *not* do this?

> [!check]- Answer & Why  
> The scores of thieves and other riders overlap. Lowering the line searches everyone in an extra band of scores, which contains both kinds of people. If the band you move across contains only thieves, you gain catches with no new false alarms. If it contains nobody, nothing changes. With complete separation between the groups, there is a range of lines with no errors.

> [!question] 2. Discrimination  
> Label each statement as factual, value, or a loaded mix:
>
> - (A) "At line 60, the program misses 6 of 20 thieves."
> - (B) "Missing a theft is worse than searching 10 innocent riders."
> - (C) "Line 60 is the optimal setting."

> [!check]- Answer & Why
>
> - **A is factual.** Testing could show it to be wrong.
> - **B is a value claim.** It says how much one burden counts against another. Facts about what a theft or search involves are relevant but do not settle it alone.
> - **C is a loaded mix.** "Optimal" assumes a goal and a weighting that it does not state. To unpack it: "Line 60 gives the lowest total if the counts are right and, for example, $W = 15$."

> [!question] 3. Novel transfer  
> A delivery company's software gives each driver a "reliability" score based on **average minutes per delivery** (faster means a higher score). Drivers **below 60** lose shifts **automatically unless a manager cancels** within a day.
>
> 1. Name the proxy, the threshold and the default.
> 2. The company moves the line to 70. Who gains and who loses?
> 3. Propose one change to the default and give its cost.
> 4. Name one fact you would check and one value question that would remain.

> [!check]- Answer & Why
>
> 1. **Proxy:** delivery time standing in for reliability. **Threshold:** 60. **Default:** shifts are cut if no manager acts.
> 2. More drivers fall below the line, so *raising* it makes the action easier to trigger. The company and customers may gain if more truly unreliable drivers are removed from shifts. Reliable drivers on slow routes (stairs, traffic, hills) are at particular risk. Drivers who rush may gain shifts while taking more risks on the road.
> 3. For example, no shift is cut unless a manager reviews the case and approves it. Busy managers would then leave drivers protected. The cost is manager time, and some unreliable drivers keep shifts longer.
> 4. **Fact:** do low scores mostly reflect the route rather than the driver? **Value question:** how many wrongly cut drivers, if any, are acceptable to get more punctual service? Even a perfect route correction would leave this open while errors remain.

> [!question] 4. Spiral link  
> When stress-testing triage rules, you changed one feature at a time and checked your intuition. Do that here. Keep the pickpocket scores and counts identical, but replace the bag search with a sign that lights up saying "Please mind your belongings", shown to nobody in particular. What happens to the line you would defend? What does this show?

> [!check]- Answer & Why  
> A much lower line is now defensible. A false alarm no longer singles anyone out or searches them, so each one costs far less and $W$ rises. (The benefit of a "catch" may also shrink, since a sign stops fewer thefts than a search, and a complete answer checks both.)
>
> The scores did not change, but the defensible line did. So the line cannot be read off the scores alone. What happens *after* a flag is a morally relevant feature. This also shows the gap between "is" and "ought": the counts describe the program, while the choice depends on how much each outcome matters.

### Retention Anchors

**Primitives**

- **Decision threshold:** the cut-off at which something happens.
- **Proxy measure:** what you count in place of what you care about.
- **Default setting:** what happens when nobody actively chooses.

**Causal links**

- Overlapping scores + a moved threshold → a changed mix of false alarms and missed cases.
- Lopsided records + a proxy built on them → a burden that can concentrate and feed itself.
- An automatic setting + people who do not act → an outcome chosen largely by the designer.
- A harsher action after a flag → a stronger reason to limit false alarms.

**Refuted**

- "There is a technically correct line." Testing gives the trade; people must judge it.
- "Accuracy is value-free." It weighs the two errors equally.
- "A consistent rule or a good intention makes it fair." Check the line, the proxy, the default and who bears the errors.
- "If we disagree, someone has the facts wrong." People can share every fact and weigh the burdens differently.

**One question to carry forward:** *Which setting here looks technical but decides who pays?*
