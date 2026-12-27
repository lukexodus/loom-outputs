## It Looks the Part: Ignoring Base Rates

### Advance Organizer

**Where you are.** In *Easy to Recall, So Surely Common*, you saw **question substitution**: a hard question gets quietly swapped for an easier one. There, "How common is this?" became "How easily do examples come to mind?" This unit covers a second swap, used when judging **which group someone or something belongs to**.

**What you need.** A **proportion** is a part divided by a whole, so always ask "out of what?" A **natural-frequency tree** starts with a round number of cases and splits it into whole-number counts.

**Problem solved.** You will be able to tell why "it has all the signs" can be true while the conclusion is still probably wrong.

> [!question] Entry Prediction  
> A town has 10 librarians and 200 farmers. One of these 210 people, Steve, is picked at random. He is shy, very tidy and likes everything in order.
>
> Suppose this description fits **40%** of the librarians and **10%** of the farmers.
>
> Is Steve more likely a librarian or a farmer? Commit to an answer and a rough percentage.

> [!check]- Answer & Why  
> **A farmer.** The description fits 4 of the 10 librarians and 20 of the 200 farmers. Of the 24 people who fit, 20 are farmers, so the chance Steve is a librarian is only about 17%.
>
> The description does favour librarians, since it fits them four times as often. But farmers outnumber librarians twenty to one, and that gap is larger.

### Concrete-to-Abstract Model

#### Start with a contrast

Kahneman and Tversky (1973) showed people short descriptions drawn, they were told, from a set of 100 engineers and lawyers. One group heard the set held **70 engineers and 30 lawyers**. A comparison group heard **30 engineers and 70 lawyers**. Each person judged the chance that a described individual was an engineer.

| What people were given | Mix: 70 engineers | Mix: 30 engineers |
| --- | --- | --- |
| No description | About 70% | About 30% |
| A description resembling an engineer or a lawyer | Nearly the same answers as the other group | Nearly the same answers as the other group |
| A description with no useful clue | About 50% | About 50% |

With no description, people used the mix correctly, so failing to understand the numbers is a poor explanation. Once a description appeared, the mix almost stopped mattering, even when the description told them nothing useful.

#### Name what happened

- The **representativeness heuristic** is the shortcut of judging how likely membership is by **how closely something resembles your picture of the group**.
- The **base rate** is how common each group is in the pool the case came from, *before* you learn any details. Here it is 70% or 30% engineers.
- **Base-rate neglect** is giving the base rate too little weight, or none, once case details are available.

The swap is this: "How likely is he to be an engineer?" becomes "How much does he *sound like* an engineer?"

#### Put both facts in one tree

```mermaid
flowchart TD
    A["210 people in the pool"] --> L["10 librarians<br/>base rate 10 of 210"]
    A --> F["200 farmers<br/>base rate 200 of 210"]
    L -->|"40% fit"| LF["4 fit"]
    L -->|"60% do not"| LN["6 do not fit"]
    F -->|"10% fit"| FF["20 fit"]
    F -->|"90% do not"| FN["180 do not fit"]
    LF --> P["24 people fit the description"]
    FF --> P
    P --> R["Librarians: 4 of 24, about 17%"]
```

The picture below shows the same counts, one dot per person.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 406 280" width="100%" role="img" aria-label="Dot diagram: 4 of 10 librarians and 20 of 200 farmers fit the description, so most people who fit are farmers.">  
<title>Who fits the description (svg_diagram)</title>  
<rect x="0" y="0" width="406" height="280" fill="`#ffffff`" />  
<text x="14" y="18" font-size="13" font-weight="bold" fill="`#222222`">Who fits the description (svg_diagram)</text>  
<text x="14" y="46" font-size="11" fill="`#222222`">10 librarians</text>  
<text x="98" y="46" font-size="11" fill="`#222222`">200 farmers</text>  
<rect x="28" y="56" width="28" height="28" fill="url(#br-lib)" />  
<rect x="28" y="84" width="28" height="42" fill="url(#br-grey)" />  
<rect x="98" y="56" width="280" height="14" fill="url(#br-farm)" />  
<rect x="98" y="70" width="280" height="126" fill="url(#br-grey)" />  
<text x="14" y="222" font-size="12" fill="`#222222`">Keep only those who fit: 4 librarians, 20 farmers</text>  
<rect x="28" y="238" width="56" height="14" fill="url(#br-lib)" />  
<rect x="84" y="238" width="280" height="14" fill="url(#br-farm)" />  
<text x="28" y="270" font-size="11" fill="`#d55e00`">librarians who fit</text>  
<text x="200" y="270" font-size="11" fill="`#0072b2`">farmers who fit</text>  
</svg>

#### The invariant

Two proportions sound alike but have **different denominators**:

| Question | Out of what? | Value |
| --- | --- | --- |
| What share of librarians fit the description? | All 10 librarians | 4 of 10 = 40% |
| What share of people who fit are librarians? | All 24 people who fit | 4 of 24 ≈ 17% |

Call the first one the **fit rate**. Resemblance speaks to the fit rate, but your question is usually the second one. To get there:

$$
\text{share from group A among those who fit} = \frac{\text{A who fit}}{\text{A who fit} + \text{others who fit}}
$$

where each "who fit" count is **group size × fit rate**.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the "final clearance" look

A shopper sees huge red banners, handwritten price tags and "Everything must go!" She thinks, "This is exactly what a real closing-down sale looks like," and buys without comparing prices.

Assume these illustrative figures for 1,000 sales in her area: 50 are real closing-down sales and 950 are routine promotions. This look appears in 80% of real closures and 20% of routine promotions.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. State the question | Among sales with this look, what share are real closures? | It fixes the denominator: sales with the look. |
| 2. Split by base rate | 50 real, 950 routine | Group sizes come first, before any details. |
| 3. Apply each fit rate | 80% of 50 = 40; 20% of 950 = 190 | The look can occur in both groups. |
| 4. Collect everyone who fits | 40 + 190 = 230 | This is the pool her sale belongs to. |
| 5. Take the share | 40 of 230 ≈ 17% | This answers step 1. |

The look is real evidence: it raises the chance of a closure from 5% to about 17%. It does not make a closure likely. Her next move should be to compare prices, which checks the deal directly.

#### Your turn: the "obvious reseller"

A shop team reviews an order for many units, placed in a great hurry. Everyone agrees it "screams reseller" and wants to cancel it.

Illustrative figures: of 2,000 orders, 100 come from resellers and 1,900 from ordinary shoppers. The pattern fits 60% of reseller orders and 5% of ordinary ones.

> [!question] Faded Step  
> Reseller orders that fit: 60% of 100 = **60**.
>
> Now find (a) the ordinary orders that fit and (b) the share of flagged orders that are really from resellers. Should the team cancel on this pattern alone?

> [!check]- Answer & Why  
> (a) 5% of 1,900 = **95**.
>
> (b) 60 of (60 + 95) = 60 of 155 ≈ **39%**.
>
> Cancelling on the pattern alone would hit more ordinary shoppers (95) than resellers (60). Only 5% of ordinary orders look this way, but 5% of a very large group is a large count. Everyone agreeing on the resemblance adds no information about the base rate.

#### Misconception repair

**"If the description fits well, membership is likely."** Test this with a *perfect* fit. Take a rare group of 10 where all 10 fit, and a common group of 1,000 where only 5% fit. That gives 10 rare and 50 common matches, so a match is from the rare group only 1 time in 6.

The repair is not "always pick the bigger group." A rare group wins when its **advantage in fit rate is larger than its disadvantage in size**. In Steve's case, librarians would need to fit more than 20 times as often as farmers.

| Tempting belief | Why it fails |
| --- | --- |
| "I know the name of this bias, so I'm safe." | A label supplies no group sizes or fit rates. Make the habit concrete: ask "How common was each group to begin with?" and draw the tree. |
| "If the answer mattered, people would try harder and get it right." | The engineer–lawyer participants were offered a bonus for matching expert estimates and still largely ignored the mix. A review by Camerer and Hogarth (1999) found that incentive effects vary by task, and that higher pay alone does not reliably remove judgment errors. |
| "People always ignore base rates." | Use varies with the task. When Gigerenzer and colleagues (1988) let people draw the descriptions at random themselves, base rates counted for much more. Koehler's 1996 review also concluded that the lab pattern should not be generalised wholesale. |

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In the engineer–lawyer study, why could people use a 70/30 mix with no description, yet nearly drop it once a description appeared?

> [!check]- Answer & Why  
> With no description, there was nothing to compare for resemblance, so the mix was the obvious thing to use. A description invited a substitute question: "Which picture does this person match?" That question can be answered without the mix, so the mix lost its influence.
>
> The comparison between the two mix groups is what reveals this. A single group's answers could look reasonable on their own.

> [!question] 2. Apply it somewhere new  
> A viral post says: "She composts, cycles everywhere and makes her own soap. Guess her job!" Most replies say she runs a zero-waste shop.
>
> Suppose she was picked from a pool of 20 such shop owners and 2,000 office workers. The description fits 90% of the owners and 3% of the office workers.
>
> (a) What share of matching people are shop owners? (b) Name one change to how she was picked that could reverse your answer.

> [!check]- Answer & Why  
> (a) Owners: 90% of 20 = 18. Office workers: 3% of 2,000 = 60. Owners are 18 of 78, about **23%**. She is more likely an office worker.
>
> The description fits owners 30 times as often, but office workers are 100 times as numerous.
>
> (b) Pick her at a zero-waste trade fair instead. With, say, 80 owners and 100 office workers present, the matches are 72 owners and 3 office workers, so owners are 72 of 75, or 96%. The description is unchanged, but the **pool**, and therefore the base rate, is different.

### Retention Anchors

**Core primitives**

- **Representativeness heuristic:** judging likelihood of membership by resemblance.
- **Base rate:** how common each group is in the relevant pool before case details.
- **Base-rate neglect:** underweighting that commonness once details appear.

**Causal edges**

- Vivid, matching details → "Does it look the part?" replaces "How likely is it?" → base rate gets too little weight.
- Large common group × small fit rate → can produce more matches than a small rare group × large fit rate.

**Boundary conditions**

- Resemblance is useful evidence when fit rates truly differ between groups. Combine it with the base rate.
- A clue that fits both groups equally often should leave you at the base rate.
- A rare group can still be the likelier answer if its fit advantage outweighs its size disadvantage.
- The base rate depends on **how the case reached you**, so identify the pool before counting.

**One question to carry:** "Out of everyone who would look like this, how many are what I think?"
