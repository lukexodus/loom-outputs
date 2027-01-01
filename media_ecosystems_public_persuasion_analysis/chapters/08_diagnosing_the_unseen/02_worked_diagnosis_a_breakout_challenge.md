## Worked Diagnosis: A Breakout Challenge

### Advance Organizer

**Goal.** Study a complete diagnosis of a new viral campaign, and be able to say why each judgment got its grade.

**What you bring.**

- From *Diagnose a New Campaign's Reach*: trace how a campaign travels, person to person or from a large account, and check whether each round is bigger than the last.
- From *The Three-Lens Protocol*: look at a case through the **distribution-incentive lens** (who spreads it and why), the **agenda-setting lens** (what it puts in front of people) and the **persuasion-limit lens** (what it changed, and for whom).

**When to use this.** Use it when something has broken out, people already have a confident story about it, and you have only partial records.

**Two new tools.**

An **evidence grade** is a label saying how well your records support one claim.

| Grade | Meaning | Plain test |
| --- | --- | --- |
| **Observed** | A record, or simple arithmetic on records, shows it directly | "I can point to it." |
| **Inferred** | No record shows it, but a reasoning step from records favors it over another explanation | "I can argue it, and say how." |
| **Unknown** | The records cannot tell it apart from another explanation, or there are no records | "I can't tell yet." |

A **rival explanation** is a different account that could produce the same records. If sales rise after an ad, one rival is that a holiday raised sales.

> [!question] Entry Prediction  
> A town has a viral "dark street" video challenge. A neighbor says:
>
> "A lighting company cooked it up, the algorithm blasted it to millions, the news piled on, the whole town now demands new lamps, and that's why the council is taking it up."
>
> The story hangs together well. How many of its five parts do you expect the records to show directly?

> [!check]- Answer & Why  
> In the case below, only **one** part is shown directly: news coverage rose sharply. One part is contradicted, and three cannot be settled.
>
> A story feels solid when its parts connect smoothly. That smoothness comes from the teller, who filled the gaps. **A fluent story is not evidence.** Each link needs its own record.

### Conceptual Why + Worked Example

#### Why grade claim by claim?

A campaign diagnosis is a chain of claims. One chain can contain a solid count, a reasonable guess and pure invention. If you judge the story as a whole, the solid count lends its credibility to the invention. Grading each claim separately stops that.

Use five moves:

1. **Write one claim** in one sentence.
2. **Point to the record** that bears on it.
3. **Name a rival explanation.**
4. **Look for a record that separates them.**
5. **Grade it**, and say why.

```mermaid
flowchart TD
    A["Write one claim"] --> B{"Do records show it, or its opposite, directly?"}
    B -->|Yes| O["OBSERVED: true or false"]
    B -->|No| C["Name a rival explanation"]
    C --> D{"Does a record favor the claim over the rival?"}
    D -->|Yes| I["INFERRED: state the reasoning step"]
    D -->|No| U["UNKNOWN: name the missing record"]
```

One rule saves many errors. Claims using **"caused," "drove," "made"** or **"persuaded"** are about a counterfactual: what would have happened otherwise. A file of records with no random assignment does not show that directly. In this unit, such claims rise no higher than **Inferred**.

#### The case file (invented for practice)

A challenge spreads on a video app in the town of Eastfield. People film an unlit corner, ask the council to fix it, and tag three friends. The records cover the 14 days of the challenge, with some compared against the 14 days before.

| # | Record |
| --- | --- |
| R1 | Days 1–2: residents post 40 starting videos |
| R2 | Tag chain: 40 starters led to 100 videos, then 150, then 120. Each follow-on video names who tagged the poster |
| R3 | Day 3: a creator with 900,000 followers posts a version labeled "paid partnership: BrightPath Lighting." BrightPath bids on city contracts |
| R4 | 12,000,000 total views; 4,200,000 are on the creator's video |
| R5 | 6,000 petition signatures; 4,680 signers ticked "I complained about lighting before this month" |
| R6 | Local streetlight stories: 2 before, 18 during; 15 of the 18 open with the challenge |
| R7 | City crews' routine inspections: 410 broken lamps before, 418 during |
| R8 | Resident hotline reports: 140 before, 260 during. Many videos display the hotline number |
| R9 | A city calendar published a month before day 1 lists the streetlight contract for council discussion this month |

#### Lens 1: Distribution and incentives

First, the incentives. The app sells ad impressions, so it gains from videos that hold attention. News outlets gain referral traffic, and a story about a trend is cheap to produce. BrightPath wants a contract. **An incentive tells you where to look. It does not show that anyone acted on it.**

**Claim 1: "The tag chain was shrinking by its third round."**

- *Arithmetic on R2:* $100 \div 40 = 2.5$, then $150 \div 100 = 1.5$, then $120 \div 150 = 0.8$.
- *Grade:* **Observed.** This is the same division you used in *Ice Bucket Arithmetic*. A reproduction number below 1 means the latest round was smaller than the one before.
- *Limit:* it describes the recorded rounds. It does not say why the chain slowed.

**Claim 2: "Tagging drove the early spread."**

- *Rival:* people saw the videos in their feeds and would have posted without being tagged.
- *Separating record:* follow-on videos name who tagged the poster (R2).
- *Grade:* **Inferred.** Naming the tagger favors the tag as the prompt. It cannot show what each person would have done without it.

**Claim 3: "BrightPath invented the challenge."**

- *Rival:* residents started it, and the company paid to join a rising trend.
- *Records:* resident videos (R1) came before the paid post (R3). So "the paid post started it" is **Observed false**.
- *Grade for the wider claim:* **Unknown.** A company could have quietly prompted some of the first 40. You would need messages or payment records from days 1–2 or earlier.

**Claim 4: "The app's ranking is why it reached 12 million views."**

- *Rivals:* followers saw the videos in their follow lists, friends sent links, or news stories sent viewers.
- *Grade:* **Unknown.** No record says how viewers arrived. The creator's video holds $4.2 \div 12 = 35\%$ of views, which shows where views sit, not what delivered them.

#### Lens 2: Agenda-setting

**Claim 5: "Coverage grew far faster than the number of broken lamps."**

- *Arithmetic:* stories went from 2 to 18, which is $18 \div 2 = 9$ times. Broken lamps rose by 8 on 410, about $2\%$.
- *Grade:* **Observed.** This is a coverage-reality gap.

**Claim 6: "Hotline reports rose because the challenge prompted people to call."**

- *Rival:* many more lamps broke.
- *Separating record:* crew inspections stayed nearly flat (R7), while reports rose by $120 \div 140 \approx 86\%$.
- *Grade:* **Inferred.** The rival is badly weakened, and many videos show the number. We still lack callers saying why they called.

**Claim 7: "The challenge caused the jump in coverage."**

- *Rival:* the coming budget discussion made streetlights newsworthy anyway.
- *Separating record:* 15 of 18 stories open with the challenge (R6).
- *Grade:* **Inferred.** The openings point to the challenge as the hook. Some outlets might have covered the budget item regardless.

**Claim 8: "The challenge got streetlights onto the council's calendar."**

- *Grade:* **Observed false.** The item was published a month before day 1 (R9).
- Whether the attention will change the **vote** is a separate claim, and it is **Unknown**.

#### Lens 3: Persuasion limits

**Claim 9: "The challenge produced 0.5 signatures per thousand views."**

- *Arithmetic:* $6{,}000 \div 12{,}000{,}000 \times 1{,}000 = 0.5$.
- *Grade:* **Observed.** These are views, not people. One person can view many times.

**Claim 10: "It mostly activated people who were already concerned."**

- *Arithmetic:* $4{,}680 \div 6{,}000 = 78\%$ say they had complained before.
- *Rival:* it converted people who had not cared, and many signers misreported their past.
- *Grade:* **Inferred.** The 78% favors activation, though it rests on what signers said about themselves.

**Claim 11: "It changed what Eastfield residents think about street safety."**

- *Rival:* residents held the same view before and now have a place to show it.
- *Grade:* **Unknown.** There is no before-and-after survey and no comparison group. Views record exposure at most. They do not record attitude, as the old hypodermic-needle model would assume.

#### The whole picture

```mermaid
flowchart LR
    T["Resident videos and tags"] -->|inferred| C["Follow-on videos"]
    C -->|unknown share| V["12M views"]
    P["Paid creator post"] -->|observed count: 4.2M| V
    T -->|inferred| N["News stories: 2 to 18"]
    T -->|inferred| H["Hotline reports: 140 to 260"]
    V -->|unknown| A["Resident attitudes"]
    N -->|unknown| D["Council vote"]
    K["Earlier city calendar"] -->|observed| S["Item scheduled"]
```

**The finished diagnosis:**

> A resident challenge spread partly through tags *(inferred)* and was shrinking by its third round *(observed)*. A lighting company paid for one large post *(observed)*; whether it helped start the trend is *unknown*. Coverage rose ninefold while broken lamps barely moved *(observed)*, and the challenge was probably the news hook *(inferred)*. It did not put the item on the council calendar *(observed)*. Signers were mostly people already concerned *(inferred)*. Changed attitudes and any effect on the vote are *unknown*.

This is less exciting than the neighbor's story. It is more useful, because you can see which parts would bear weight.

### Faded Example

**Invented case: the Last Bus Challenge.** On Monday a transit agency proposes cutting Route 7's last night bus. On Wednesday the first rider video appears.

| Record | Value |
| --- | --- |
| Tag chain | 50 starters, then 120 videos, then 96 |
| Route 7 news stories, two weeks before vs after Monday | 3, then 12 |
| Route 7 night boardings, same two periods | 2,000, then 1,980 |
| Views and petition signatures | 300,000 views; 900 signatures |

**Step A (done for you).** "The chain was shrinking by the second tagged round." $120 \div 50 = 2.4$, then $96 \div 120 = 0.8$. **Observed.**

> [!question] Step B: you supply the rival and the grade  
> Claim: "The challenge caused the coverage rise." Coverage went from 3 stories to 12, which is 4 times. What is the rival? What is the grade? What record would help?

> [!check]- Answer & Why  
> **Rival:** the agency's Monday announcement caused the coverage.
>
> **Grade: Unknown.** The announcement and the videos both came before most of the rise could be separated by these counts. The records give a two-week total, so they cannot split the two.
>
> **Helpful records:** story dates (how many appeared Monday or Tuesday, before any video?) and story openings (announcement or riders' videos?). In Eastfield, the openings are what lifted Claim 7 to Inferred.

> [!question] Step C: do all the moves yourself  
> Claim: "The challenge persuaded 900 people to oppose the cut." Include the per-thousand figure.

> [!check]- Answer & Why  
> **Arithmetic:** $900 \div 300{,}000 \times 1{,}000 = 3$ signatures per thousand views. That figure is **Observed**.
>
> **Rival:** signers opposed the cut as soon as they heard of it, and the petition only gave them somewhere to act.
>
> **Grade for "persuaded": Unknown.** A signature records a behavior. It does not record what the person thought beforehand. You would need signers' earlier views, or a comparison group that never saw the videos.

### Boundary Conditions & Failure Modes

**The records may be manufactured.** Astroturfing or automated accounts can inflate views and signatures. "Observed" means the record shows it. It does not guarantee that real, independent people produced it.

**A hidden source leaves gaps.** Finding no sponsor label does not show there was no sponsor. With gray or black propaganda, hiding the source is the point.

**Limits are not zero effects.** In *When Media Effects Grow Large*, effects could be bigger with an information monopoly, a weakly held issue or a trusted messenger. Check for these before writing "it only reinforced."

**A correction is not a reversal.** Suppose a paper reports that broken lamps did not surge. In experiments in four countries, fact-checks lowered belief in false claims, mostly still visible after two weeks, and the researchers found no cases of backfire. But studies of fact-checks on Donald Trump in 2016 found better factual accuracy with no measurable change in attitudes toward him. So predict a possible change in factual belief, and grade any switch of sides **Unknown** unless measured. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC8449384)[core](https://core.ac.uk/download/224783807.pdf)

**Ranking is one suspect among several.** If Eastfield's comments split by party, "the feed polarized the town" needs rivals: elite polarization, partisan media, identity sorting and older trends. In a 2020 experiment, moving consenting Facebook and Instagram users to newest-first feeds produced no significant change in polarization over three months. That weakens the claim that ranking is the sole, quick driver. It does not show that ranking never matters, especially over longer periods or in other settings. [dare.uva.nl](https://dare.uva.nl/id/d481168f-5e57-4e41-bfe0-c447851bde8b)

**The method fails if you hide in "Unknown."** If records support an inference, make it. A diagnosis that commits to nothing helps nobody.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: The Ten Pages Challenge  
> *(Invented.)* Readers film themselves reading ten pages and tag friends.
>
> - Tag chain: 30 starters, then 75 videos, then 90, then 63.
> - First videos appear on day 1. On day 5 a creator posts a version labeled as paid by a book publisher.
> - 2,000,000 views in two weeks.
> - New library cards: 500 in those weeks, 480 in the same weeks last year.
>
> Grade these claims, naming a rival where needed:
>
> 1. "The chain was losing steam by the end."
> 2. "The challenge drove library sign-ups."
> 3. "The publisher started the challenge."

> [!check]- Answer & Why  
> **1. Observed.** $75 \div 30 = 2.5$, $90 \div 75 = 1.2$, $63 \div 90 = 0.7$. The last round is smaller than the one before. Note that the chain still grew in round two, while its ratio was already falling.
>
> **2. Unknown.** The rise is 20 cards, and $20 \div 480 \approx 4\%$. A rival is ordinary year-to-year variation, or a school assignment. Dividing 500 by 2,000,000 gives 0.25 per thousand views, but that wrongly treats every sign-up as coming from the videos. You need several earlier years or a similar town without the challenge.
>
> **3. Split the claim.** "The day-5 paid post started it" is **Observed false**, since videos existed on day 1. "The publisher quietly prompted the day-1 videos" is **Unknown**, because no record covers it.

> [!question] Problem 2: A news site collapses  
> *(Invented.)* Everyone says, "A platform's algorithm change killed the *Harbor Ledger*."
>
| Monthly figure | Before | After |
| --- | --- | --- |
| Platform referral visits | 600,000 | 250,000 |
| Direct visits | 300,000 | 300,000 |
| Ad impressions | 4,000,000 | 2,500,000 |
| CPM | $5 | $4 |
| Subscribers at $10 each | 800 | 800 |
| Costs | $27,000 | $27,000 |
>
> The platform announced that same month that it would show fewer news links.
>
> Find profit before and after. Would the site have broken even if only impressions had held? If only CPM had held? Then grade the story.

> [!check]- Answer & Why  
> **Before:** ads $4{,}000{,}000 \div 1{,}000 \times 5 = \$20{,}000$, plus subscriptions of $8,000, gives $28,000. Profit is **$1,000**.
>
> **After:** ads $2{,}500{,}000 \div 1{,}000 \times 4 = \$10{,}000$, plus $8,000, gives $18,000. Loss is **$9,000**.
>
> **Impressions held, CPM still $4:** $16,000 + $8,000 = $24,000, a **$3,000 loss**.
>
> **CPM held at $5, impressions still fell:** $12,500 + $8,000 = $20,500, a **$6,500 loss**.
>
> **Grades:**
>
> - Referral visits and profit fell: **Observed**.
> - The ranking change cut referrals: **Inferred**. The announcement's timing supports it, and steady direct visits weaken the rival "readers lost interest in the *Ledger*." A comparison with similar sites would strengthen it.
> - The algorithm change alone caused the loss: **Observed false** as a full account of these figures. CPM also fell, and that fall alone, with the other figures at their earlier levels, would cut ad income to $16,000 and produce a $3,000 loss.
> - Why CPM fell: **Unknown**.
>
> The thin $1,000 margin also matters. This was a business one modest shock away from a loss.

### Retention Anchors

**Decision triggers**

- When a story arrives complete and smooth, cut it into single claims.
- When you see "caused," "drove" or "persuaded," ask what would have happened otherwise.
- When two events share a time window, name both as possible causes and look for a record that separates them.

**Invariants**

- A grade belongs to **one claim**, never to a whole story.
- **Incentive** is not proof of action.
- **Views** are not people, and neither one is a changed mind.
- Grades describe today's records. New records can change them.

**Error traps**

| Trap | Repair |
| --- | --- |
| "It all fits, so it's true." | Ask which record shows each link |
| "The sponsor benefits, so the sponsor started it." | Check dates and payment records |
| "Coverage exploded, so the problem did too." | Find a count of the problem itself |
| "Millions saw it, so millions were persuaded." | Ask for attitude measures and a comparison |

**Next:** in the faded diagnosis of a public-diplomacy push, you will supply more of the grades yourself.
