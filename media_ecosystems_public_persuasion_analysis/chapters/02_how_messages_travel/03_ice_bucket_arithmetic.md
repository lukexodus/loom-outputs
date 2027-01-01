## Ice Bucket Arithmetic

In summer 2014, the Ice Bucket Challenge filled social feeds. In its usual form, you poured ice water over your head, posted the video and named three people, who had 24 hours to do the same or donate. The campaign raised more than $115 million for the ALS Association, which supports people with a disease that destroys the nerves controlling muscles.

"Name three people" sounds like guaranteed tripling. It isn't, because naming someone does not mean they join.

### Advance Organizer

**Goal.** Given how many people each participant invites, and what share say yes, work out whether a campaign will grow or fizzle.

**What you already have:**

- **Counts, shares, base rates:** a share such as "40%" means little until you know "40% of how many".
- **Loops:** a reinforcing loop feeds its own growth, while a balancing loop pushes against it.
- **Kony 2012:** a campaign video drew about 100 million views in days, yet turnout at its later street action was far smaller than those views suggested.

**When this procedure applies.** Use it when people who take part then bring in others, as with nominations, tags, invites or forwarded pledges. It does not describe an audience that mostly heard from one large source, such as a television news segment.

> [!question] Entry Prediction  
> Campaign A starts with **6,400** people. Each invites 5 others, and 1 in 10 invited people accept.
>
> Campaign B starts with **64** people. Each invites 3 others, and 1 in 2 accept.
>
> In the sixth round after the start, which campaign gains more new participants? Commit to an answer before opening.

> [!check]- Answer & Why  
> **B, by a wide margin.**
>
| Round | A: new people | B: new people |
| --- | --- | --- |
| 0 (start) | 6,400 | 64 |
| 1 | 3,200 | 96 |
| 2 | 1,600 | 144 |
| 3 | 800 | 216 |
| 4 | 400 | 324 |
| 5 | 200 | 486 |
| 6 | 100 | 729 |
>
> A's huge start and larger number of invitations hide the fact that each person brings in only half a person on average. B's people each bring in one and a half. A is still ahead on **total** participants after round 6, but its new arrivals are drying up.

### Conceptual Why + Worked Example

#### One round at a time

A **cascade** is a spread in which the people who join in one round bring in the people who join in the next. Each round is a **cascade generation**. Generation 0 is the group you seeded, meaning the people who started it off.

Suppose 10 starters each name 3 people. That makes 30 invitations. If 4 in 10 are accepted, Generation 1 has 12 people.

```mermaid
flowchart LR
    G0["Generation 0<br/>10 starters"] -->|"30 invitations"| D1{"4 in 10<br/>accept"}
    D1 --> G1["Generation 1<br/>12 new people"]
    G1 -->|"36 invitations"| D2{"4 in 10<br/>accept"}
    D2 --> G2["Generation 2<br/>14.4 new people on average"]
```

#### Squeezing a round into one number

The **reproduction number, R,** is the average number of new participants that each participant brings in.

$$
R = i \times a
$$

Here $i$ is invitations per participant and $a$ is the share of invitations accepted. In the diagram, $R = 3 \times 0.4 = 1.2$.

**Why multiply?** If $N$ people each send $i$ invitations, there are $N \times i$ invitations. A share $a$ of them succeed, giving $N \times i \times a$ new people. That is simply $N \times R$.

So you can also measure R from results: **divide one generation's new people by the previous generation's.** In the diagram, $12 \div 10 = 1.2$.

#### The dividing line at 1

The **R = 1 threshold** is the line between growth and fizzle. Here is each case with 1,000 starters:

| R | Gen 0 | Gen 1 | Gen 2 | Gen 3 | Verdict |
| --- | --- | --- | --- | --- | --- |
| 1.2 | 1,000 | 1,200 | 1,440 | 1,728 | Each round is bigger: **grows** |
| 1.0 | 1,000 | 1,000 | 1,000 | 1,000 | Each round matches the last: **holds** |
| 0.8 | 1,000 | 800 | 640 | 512 | Each round is smaller: **fizzles** |

#### Worked example: a fast start that fades

The numbers here are invented to show the method. They are not Ice Bucket data.

A challenge starts with 1,000 people, each naming 3. At first half of those named accept. After Generation 3, only 1 in 5 accept.

**Step 1. Find the early R.** $3 \times 0.5 = 1.5$. *Why:* it combines how many are asked with how many say yes, and neither alone predicts growth.

**Step 2. Build Generations 1 to 3.** Multiply by 1.5 each time. *Why:* only the newest joiners are sending fresh invitations.

**Step 3. Recalculate R when behaviour changes.** $3 \times 0.2 = 0.6$. *Why:* the rule still says "name three", but the response to it has changed.

**Step 4. Build Generations 4 to 6** using 0.6.

| Generation | R that produced it | New people | Total so far |
| --- | --- | --- | --- |
| 0 | (starters) | 1,000 | 1,000 |
| 1 | 1.5 | 1,500 | 2,500 |
| 2 | 1.5 | 2,250 | 4,750 |
| 3 | 1.5 | 3,375 | 8,125 |
| 4 | 0.6 | 2,025 | 10,150 |
| 5 | 0.6 | 1,215 | 11,365 |
| 6 | 0.6 | 729 | 12,094 |

**Step 5. Judge from new people, not the total.** The total is a **stock** (everyone who has piled up), and new people per round are the **flow**. The total still rises after Generation 3, but the campaign is shrinking.

This breaks the first trap: **a fast start does not guarantee continued growth.** Three rounds at 1.5 tell you nothing certain about round four.

#### Why R moves: two loops

```mermaid
flowchart LR
    N["New participants"] -->|"send more"| I["Invitations"]
    I -->|"produce more"| N
    N -->|"use up"| P["Fresh people left to ask"]
    P -->|"fewer left lowers"| A["Share who accept"]
    A -->|"limits"| N
```

The loop between participants and invitations is **reinforcing**. The longer path through "fresh people left" is **balancing**: invitations increasingly land on people who have already joined or refused. Boredom with the idea could lower the share too.

There is also a **delay**, the time one generation takes. A shorter delay makes a campaign rise sooner and, once R is below 1, collapse sooner.

#### What the real challenge showed

A study tracking nominations among 99 well-known participants estimated R at 1.43, with people taking 2.1 days on average to accept. A later modelling study of UK search interest put it higher, at 1.93. In its fitted models of four such games, including this one, R fell under 1 within one to two weeks. [Transmissibility of the Ice Bucket Challenge among globally influential celebrities: retrospective cohort study - PMC +2](https://pmc.ncbi.nlm.nih.gov/articles/PMC4267700/)

This breaks the second trap: **R is not a fixed property of the content.** It describes particular people, being asked in a particular way, at a particular time. The two studies used different methods, so the gap between their figures does not show which of those things caused it.

### Faded Example

A school-supplies pledge starts with **200** people. Each tags **4** friends. **240** new people join in Generation 1.

> [!question] Fill in the missing steps
>
> 1. Invitations sent by Generation 0: ______
> 2. Share accepted: ______
> 3. R: ______ (check it against $240 \div 200$)
> 4. Generation 2: ______ and Generation 3: ______
> 5. The accepted share then drops to 20%. New R: ______ and Generation 4: ______
> 6. With 4 tags each, what share keeps the rounds level? ______

> [!check]- Answer & Why
>
> 1. $200 \times 4 = 800$. Invitations are the base for the share.
> 2. $240 \div 800 = 0.30$, or 30%. Divide by invitations, not by starters.
> 3. $4 \times 0.30 = 1.2$, which matches $240 \div 200$. Both routes measure new people per participant.
> 4. $240 \times 1.2 = 288$, then $288 \times 1.2 = 345.6$, about 346. Fractions are fine because R is an average.
> 5. $4 \times 0.20 = 0.8$, then $345.6 \times 0.8 \approx 276$. The share fell by 10 percentage points, enough to move R across 1.
> 6. $1 \div 4 = 25\%$. Level means R = 1, so each person's 4 tags must yield exactly 1 joiner.

### Boundary Conditions & Failure Modes

| When this happens | Why the simple calculation misleads | What to do |
| --- | --- | --- |
| A news segment or paid ad brings people in | Dividing generations credits outsiders to invitations, inflating R | Count separately those who joined without an invite |
| Several people tag the same friend | One person can join only once | Use joiners divided by all invitations, including repeats |
| One participant is a hub with a huge following | The average hides a one-off burst | Calculate R with and without that burst |
| Very few starters | Luck matters: everyone might decline in round 1 | Treat R above 1 as a chance to grow, not a promise |
| Rounds overlap in time | A calendar day is not a generation | Trace who invited whom, where you can |

On luck, the modelling study above estimated that only about half of starters (48 to 60%) in such nomination games would set off a large outbreak. [arxiv](https://arxiv.org/abs/1602.00248)

**The largest limit:** R counts people passing something on. It does not show that anyone's beliefs or attitudes changed, or that anyone donated. A message is not an injection that converts whoever it reaches. Exposure, belief, attitude and behaviour each need their own evidence.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A government ministry launches an online pledge to promote its country abroad. **2,000** people post at launch. Each tags **5** others, and **12%** of tags are accepted.
>
> Find R and the new participants in Generations 1 to 3. What accepted share would hold the rounds level? The ministry says the first tags "brought 10,000 people into the movement". What is wrong with that?

> [!check]- Answer & Why
>
> - $R = 5 \times 0.12 = 0.6$, so the campaign fizzles unless something changes.
> - Generations 1 to 3: 1,200, then 720, then 432.
> - Level requires $1 \div 5 = 20\%$.
> - $2{,}000 \times 5 = 10{,}000$ counts **invitations**. Only about 1,200 accepted. The ministry's large launch group produces visible numbers without self-sustaining growth.

> [!question] Transfer: a petition in the headlines  
> A petition against a video app's new rule asks each signer to recruit others. New signers per generation are **500, 2,000, 6,000, 9,000, 9,000, 6,300**.
>
> A commentator says: "It began by quadrupling and the total is still climbing, so it is headed for millions." Diagnose this, predict the next round, and say what you cannot tell from these counts.

> [!check]- Answer & Why
>
> - Divide each generation by the one before: R = **4, 3, 1.5, 1.0, 0.7**.
> - The opening R of 4 no longer applies. The petition has crossed below 1.
> - The total (32,800) is climbing because a stock keeps rising while any new people arrive. The flow has already fallen from 9,000 to 6,300.
> - If R stays at 0.7, the next round brings $6{,}300 \times 0.7 = 4{,}410$. If R keeps falling, fewer.
> - The counts do not show **why** R fell. Fewer fresh people, fading interest or outside events are all candidates.
> - The forecast is conditional. A new hub or an untouched community could push R above 1 again.

### Retention Anchors

**Decision triggers**

- "It's blowing up!" → Ask for new participants in each of the last few rounds.
- "Everyone nominates three" → Ask what share of nominations are accepted.
- "Millions reached" → Ask whether that counts views, invitations or participants.

**Invariants**

- $R = \text{invitations per participant} \times \text{share accepted}$.
- Next generation = current generation × R.
- Above 1 grows, 1 holds, below 1 shrinks (on average).

**Error traps**

- Projecting the opening R forward.
- Treating R as built into the video or challenge.
- Reading a rising total as a growing campaign.
- Reading spread as persuasion.
