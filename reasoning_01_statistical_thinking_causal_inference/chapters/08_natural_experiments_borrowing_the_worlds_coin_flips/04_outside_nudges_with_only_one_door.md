## Outside Nudges With Only One Door

### Advance Organizer

**Where you are.** In a lottery-style natural experiment, the world hands out the treatment by something like a coin flip. Often the coin does less than that. It only *nudges* people toward the treatment, and they still choose.

**Two refreshers:**

- **Natural experiment:** something outside the researcher's control sorts people "as if at random", so hidden traits should balance on average.
- **Quitters and rule-breakers:** when people ignore their assigned group, compare groups **as assigned**, because re-sorting by what people actually did lets self-selection back in.

**The problem this solves.** You want to know what a treatment does, but motivated, sick or struggling people choose it for themselves. A good outside nudge can get around that, if you know what to check and whose effect you end up with.

> [!question] Entry Prediction  
> Students who live near a tutoring center attend far more often than students who live far away. Near students also pass more often. Is "living near" as good as a coin flip for learning what tutoring does? Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **Not on this evidence.** Living near does shift who attends, but that is only one requirement. Families choose where to live, so near and far students may differ in income or family support. Living near might also help passing in other ways, such as a shorter commute and more sleep.

### Intuition to Formalism (Concreteness Fading)

#### A broken study first

A school's records show tutored students passing *less* often than untutored ones. All numbers in this unit are invented for illustration.

| Earlier grades | Tutored: passed | Not tutored: passed | Tutored minus not |
| --- | --- | --- | --- |
| Struggling | 220 of 400 = 55% | 40 of 100 = 40% | +15 points |
| Strong | 95 of 100 = 95% | 320 of 400 = 80% | +15 points |
| **Everyone pooled** | **315 of 500 = 63%** | **360 of 500 = 72%** | **−9 points** |

This is Simpson's paradox. Most tutored students were struggling to begin with, so pooling compares unlike mixes. The pooled link does not show that tutoring harms anyone.

Slicing by grades helps, but +15 is not automatically the causal effect either. Motivation and family help were never recorded, and you cannot slice by what you did not record.

#### Now add a nudge: a worked example

A different program has 1,000 applicants. A lottery offers 500 of them a free tutoring seat.

|  | Offered a seat (500) | Not offered (500) |
| --- | --- | --- |
| Got tutoring (from anywhere) | 400 = 80% | 100 = 20% |
| Passed | 340 = 68% | 310 = 62% |

**Step 1. Compare by offer, not by attendance.**  
$68\% - 62\% = 6$ points.  
*Why:* the lottery decided the offer. Students decided attendance.

**Step 2. Find how many the offer moved.**  
$80\% - 20\% = 60$ points, or 300 of every 500 students.  
*Why:* the other students did the same thing with or without an offer.

**Step 3. Assign the gap to the people who moved.**  
The offer produced 30 extra passes per 500 students. If it worked only by getting people tutored, those 30 came from the 300 who moved.

$$
0.06 = 0.60 \times \text{effect on movers} \quad\Rightarrow\quad \text{effect on movers} = \frac{0.06}{0.60} = 0.10
$$

For students the offer moved, tutoring raised the pass rate by **10 percentage points** on average.

#### See the three kinds of students

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 230" width="100%" role="img" font-family="sans-serif" font-size="12">  
 <title>Offered and not-offered groups split into three kinds of students (svg_diagram)</title>  
 <rect x="0" y="0" width="660" height="230" fill="`#ffffff`" />  
 <text x="330" y="22" text-anchor="middle" font-size="14" fill="`#111111`">Only the middle block differs (svg_diagram)</text>  
 <text x="10" y="73" fill="`#111111`">Offered</text>  
 <text x="10" y="133" fill="`#111111`">Not offered</text>  
 <rect x="100" y="45" width="90" height="46" fill="`#a9d0f5`" stroke="`#333333`" />  
 <rect x="190" y="45" width="270" height="46" fill="`#a9d0f5`" stroke="`#d35400`" stroke-width="4" />  
 <rect x="460" y="45" width="90" height="46" fill="`#e4e4e4`" stroke="`#333333`" />  
 <rect x="100" y="105" width="90" height="46" fill="`#a9d0f5`" stroke="`#333333`" />  
 <rect x="190" y="105" width="270" height="46" fill="`#e4e4e4`" stroke="`#d35400`" stroke-width="4" />  
 <rect x="460" y="105" width="90" height="46" fill="`#e4e4e4`" stroke="`#333333`" />  
 <g text-anchor="middle" fill="`#111111`">  
 <text x="145" y="64">Go anyway 100</text><text x="145" y="81">80 pass</text>  
 <text x="325" y="64">Movers 300, tutored</text><text x="325" y="81">210 pass</text>  
 <text x="505" y="64">Never go 100</text><text x="505" y="81">50 pass</text>  
 <text x="145" y="124">Go anyway 100</text><text x="145" y="141">80 pass</text>  
 <text x="325" y="124">Movers 300, not tutored</text><text x="325" y="141">180 pass</text>  
 <text x="505" y="124">Never go 100</text><text x="505" y="141">50 pass</text>  
 </g>  
 <text x="562" y="73" fill="`#111111`">Total 340</text>  
 <text x="562" y="133" fill="`#111111`">Total 310</text>  
 <rect x="100" y="170" width="14" height="14" fill="`#a9d0f5`" stroke="`#333333`" />  
 <text x="120" y="182" fill="`#111111`">tutored</text>  
 <rect x="200" y="170" width="14" height="14" fill="`#e4e4e4`" stroke="`#333333`" />  
 <text x="220" y="182" fill="`#111111`">not tutored</text>  
 <rect x="330" y="170" width="14" height="14" fill="`#ffffff`" stroke="`#d35400`" stroke-width="3" />  
 <text x="350" y="182" fill="`#111111`">moved by the offer</text>  
 <text x="330" y="215" text-anchor="middle" font-size="13" fill="`#111111`">30 extra passes ÷ 300 movers = 10 points</text>  
</svg>

This picture shows more than a researcher can see. You cannot point to a particular student and know they are a mover, because you never see what they would have done with the other lottery result. You *can* count how big the mover share is.

> [!question] Faded Example: you finish it  
> A lottery offers job training. Of 1,000 people offered, 500 enroll and 560 have jobs a year later. Of 1,000 not offered, 100 enroll and 520 have jobs. Assume the offer affects jobs only through training.
>
> 1. Gap in job rate by offer = ?
> 2. Share moved by the offer = ?
> 3. Effect = ?, and for whom?

> [!check]- Answer & Why
>
> 1. $56\% - 52\% = 4$ points. Compare by offer because only the offer was random.
> 2. $50\% - 10\% = 40$ points. This is the share whose enrollment the offer changed.
> 3. $0.04 / 0.40 = 0.10$, so **10 points, for people who enroll because of the offer and would not otherwise**. It does not tell you the effect on people who would enroll anyway or never enroll.

#### Name the parts

- **Instrument:** an outside nudge that makes some people more (or less) likely to get the treatment. Here it is the lottery offer.
- **One-door condition:** the instrument reaches the outcome **only through the treatment**.
- **Effect applies to those the nudge moved:** the calculation describes the movers, not everybody.

```mermaid
flowchart LR
  Z["Lottery offer (instrument)"] --> T["Tutoring (treatment)"]
  T --> Y["Passing (outcome)"]
  U["Motivation and family help (hidden)"] --> T
  U --> Y
  U -.->|"must be absent: coin flip"| Z
  Z -.->|"must be absent: one door"| Y
```

The solid arrows are the causal story. The two dashed arrows must **not** exist, and each missing arrow is an assumption you have to defend.

**The working rule.** A nudge can stand in for a coin flip only if it passes all three checks:

| Check | Ask | How to examine it |
| --- | --- | --- |
| It moves treatment | Did uptake clearly differ? | Count uptake in each group |
| It is as-if random | Is it free of common causes with the outcome? | Know how it was handed out; check balance on earlier traits |
| It has one door | Can it affect the outcome any other way? | List other routes; measure whether the nudge changed other behavior |

Then, provided nobody does the reverse of the nudge (skips tutoring *because* they were offered it):

$$
\text{effect on movers} = \frac{\text{outcome gap between nudge groups}}{\text{treatment uptake gap between nudge groups}}
$$

### First-Principles Mechanism & Misconceptions

#### Why dividing works

"Go anyway" students are tutored in both groups. "Never go" students are untutored in both. With one door, the offer changes nothing for them, so on average their results cancel between groups. The whole gap comes from movers, diluted by everyone who did not move. Dividing undoes the dilution.

#### Why a second door is so damaging

Suppose winners also get a free meal card. The cancellation now breaks, because the card can help *every* winner, tutored or not.

Say the card adds 3 points to winners' pass rate and tutoring truly adds 5 points for movers:

$$
\text{gap} = 3 + (0.60 \times 5) = 6 \text{ points}
$$

You observe the same 6 as before and wrongly report $6 / 0.60 = 10$. The general pattern is:

$$
\text{your answer} = \text{true effect on movers} + \frac{\text{side-door leak}}{\text{share moved}}
$$

A weak nudge makes this worse. If only 10% move, a 1-point leak becomes a 10-point error. Luck gets divided by the same small share, so the noise is magnified too.

A leak can inflate, mask or flip an effect. The pass rates alone cannot tell you it is there: "tutoring works" and "meal cards work, tutoring does nothing" can both produce 68% against 62%.

#### Misconception: "Anything that shifts who gets treated works as a natural coin flip"

> [!question] Predict  
> A study covers 200,000 person-days. People exercise on 30% of rainy days and 50% of dry days. They report a good mood on 54% of rainy days and 60% of dry days, with p < 0.001. The authors say: "Exercise raises the chance of a good mood by $6/20$, or 30 points." Do you accept it?

> [!check]- Answer & Why  
> **Refute: no.** Rain clearly shifts exercise, but it has many other doors to mood: gloomy light, cancelled plans, slow travel. If those alone lower good mood by 6 points, exercise could be doing nothing.
>
> - **The huge sample** shrinks luck in the 6-point gap. It does nothing to remove a side door, which is systematic error.
> - **p < 0.001** says a gap this large would be rare if rain and mood were unconnected. It does not say the authors' explanation is true.
>
> **Repair:** a shift in treatment is only the first check. The nudge must also arrive like a coin flip and have one door. Rain fails the third, and it would need care on the second too, since rainy and dry seasons differ in other ways.

#### Boundary conditions

- **Randomized trials with rule-breakers.** Random assignment is itself a nudge. Comparing as assigned gives the effect of being *offered*. Dividing by the uptake gap estimates the effect of *taking* it, for movers. One door can still fail: people who know they lost may give up or seek other help. Blinding, where possible, guards against this.
- **Natural experiments.** "Random" does not guarantee "one door". The Vietnam-era draft lottery shifted who served in the military, but researchers have noted that a bad number could also push men to stay in school to avoid service. That would be a second route to later earnings.
- **Holding traits fixed.** Slicing handles only measured traits. A valid instrument also gets around hidden ones, but answers only for movers and usually with more noise.
- **Other people, other nudges.** A free bus pass might move different students than a free seat does. Both studies could be right and report different effects.

### Contrasting Cases

The question in the first two rows is what a flu shot does to flu rates.

| Nudge | Moves treatment? | Like a coin flip? | One door? | Usable? |
| --- | --- | --- | --- | --- |
| Random text: "Your flu shot is ready" | Yes | Yes | Plausible | Yes, for people the text moved |
| Random text: "Get your shot, wash hands, avoid sick friends" | Yes | Yes | **No:** advice changes other habits | Not for the shot alone |
| Living near a clinic (for effect of check-ups on health) | Yes | **Doubtful:** people choose neighborhoods | **Doubtful:** nearby pharmacy, urgent care | Not without much more support |
| Random poster: tutoring goes from 20% to 21% | **Barely** | Yes | Plausible | No: leaks and noise get hugely magnified |
| **Non-example:** a student's own eagerness to be tutored | Yes | **No** | **No** | No: this *is* the confounder |

The first two rows differ only in what the message says. That is enough to open a second door.

### Exit Check (Unassisted Production)

> [!question] 1. Explain the mechanism  
> Why do "go anyway" and "never go" people drop out of the gap between nudge groups? What must be true for that to happen?

> [!check]- Answer & Why  
> Their treatment is the same whichever group they land in. Random assignment puts about the same mix of them in each group, and one door means the nudge cannot change their outcomes some other way. So their results cancel on average, leaving the movers' effect diluted across everyone.

> [!question] 2. Discriminate  
> You want the effect of a later school start time on grades. Which nudge is safer?  
> (a) A lottery for admission to a different school that starts later.  
> (b) A lottery that puts students into an early or late schedule within one school, with the same courses and teachers.

> [!check]- Answer & Why  
> **(b).** Both are lotteries, so both can pass the coin-flip check. In (a), winning also changes teachers, classmates and resources, which are all other doors to grades. (b) closes many of them, though you would still ask whether the schedule changes things like sports practice or class size.

> [!question] 3. Transfer to a new headline  
> "Bus-pass lottery proves library visits lift reading for all children by 25 points." There were 400 children per group. Weekly library visits were 30% with a free pass and 10% without. The share meeting the reading target was 55% with a pass and 50% without. Find at least three problems.

> [!check]- Answer & Why  
> The arithmetic is $5/20 = 25$ points, but:
>
> 1. **Side door:** a bus pass also gets children to tutoring, museums or relatives.
> 2. **Wrong people:** even with one door, 25 points describes only children whose library visits the pass changed, not "all children".
> 3. **Noise:** the rough luck margin for one group of 400 is $1/\sqrt{400} = 5$ points, as large as the whole gap. Dividing by 0.20 magnifies that uncertainty about fivefold.
>
> "Proves" is far too strong.

> [!question] 4. Spiral link: ice cream and drownings  
> Someone uses heat waves as a nudge into eating ice cream, to measure whether ice cream causes drownings. Heat waves clearly raise ice cream sales. What breaks?

> [!check]- Answer & Why  
> **One door.** Heat also sends people swimming, giving a route from heat to drownings that skips ice cream. The summer sun that acted as a common cause in the original puzzle cannot be rescued by calling it an instrument.

> [!question] 5. Spiral link: rule-breakers  
> In the tutoring lottery, an analyst drops winners who skipped and losers who got tutored anyway, then compares who is left. What is wrong?

> [!check]- Answer & Why  
> This filters on behavior *after* assignment. The remaining winners are movers plus "go anyway" students, while the remaining losers are movers plus "never go" students. The groups no longer match, so the lottery's protection is lost. Keep everyone, compare by offer, then divide by the uptake gap.

### Retention Anchors

**Primitives**

- **Instrument:** an outside nudge into treatment.
- **Three checks:** it moves treatment, it is as-if random, it has one door.
- **Ratio:** outcome gap ÷ uptake gap.
- **Whose effect:** the people the nudge moved.

**Causal edges**

- Required: nudge → treatment → outcome.
- Allowed: hidden traits → treatment and outcome.
- Forbidden: hidden traits → nudge, and nudge → outcome by any route that skips the treatment.

**Refuted**

- "It shifts who gets treated, so it is a coin flip." Shifting is only one of three checks.
- "Two things move together, so one causes the other." A mixed-up comparison can even reverse the direction.
- "p < 0.05, so the claim is true." A side door can produce a very small p-value.
- "A bigger sample fixes it." Size reduces luck, not bias.
