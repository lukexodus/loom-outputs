## Natural Experiment: Cable News Arrives

### Advance Organizer

**The business story.** Fox News launched in 1996 and needed cable companies to carry it. It offered cable operators $10 per subscriber to sign 10-year carriage agreements, where "carriage" means including the channel in the package sent to homes. Some companies signed early and others did not. So one town could receive the channel while a similar town nearby could not. [jonathanmladd](http://www.jonathanmladd.com/uploads/5/3/6/6/5366295/100.00012099.pdf)

**Goal.** By the end, you can take a channel, app or broadcaster that reached some places and not others, estimate what it changed in percentage points, and judge whether that change mattered.

**What you already have:**

- **Counts, shares and base rates:** a share means little until you know what it is a share *of*, and where it started.
- **Would it have happened anyway?:** an effect is the gap between what happened and the counterfactual, which we estimate with a comparison group.
- **One broadcast, opposite effects:** the same message can move people differently depending on their predisposition (the leanings they already have).

**When this procedure applies:** you have an outcome measured **before and after**, in places that **got** the channel and places that **did not**.

> [!question] Entry Prediction  
> In the 2000 US presidential election, suppose towns **with** the new channel voted 49.6% Republican and towns **without** it voted 51.0%. (These numbers are invented for practice.)
>
> Did the channel push voters away from Republicans? Commit to an answer, and name any extra number you would want.

> [!check]- Answer & Why  
> **You cannot tell yet.** You need to know where each group started. If the channel towns were already less Republican before the channel arrived, they could finish lower and *still* have been pushed toward Republicans. The worked example shows exactly that.

### Conceptual Why + Worked Example

#### Why not compare viewers with non-viewers?

Suppose 75% of the channel's viewers vote Republican, against 45% of non-viewers. It is tempting to say the channel added 30 points.

But people **choose** what to watch. Many viewers leaned Republican before they ever switched it on. The 30-point gap mixes two things: whatever the channel did, and who decided to watch. Predisposition is a confounder here.

To separate them, we need something other than the viewer's own taste to decide who gets the channel.

A **natural experiment** is a situation where events outside the researcher's control sort people into "got it" and "did not get it" in a way that is largely unrelated to the outcome. It imitates random assignment, but nobody actually flipped a coin, so the resemblance has to be checked.

Here, cable companies did the sorting. Between October 1996 and November 2000, Fox News was added to cable in 20 percent of US towns. Economists Stefano DellaVigna and Ethan Kaplan argued that, after accounting for a set of town traits, which towns had it by 2000 looked largely haphazard. [econpapers.repec.org](https://econpapers.repec.org/RePEc:oup:qjecon:v:122:y:2007:i:3:p:1187-1234.)

Notice what is compared: **towns where the channel was available**, including residents who never watched. Availability was decided by a company, while watching was decided by the viewer.

#### The subtraction

A **difference in changes** is the change where the channel arrived minus the change where it did not, measured in percentage points.

$$
\text{estimate} = (A_{\text{after}} - A_{\text{before}}) - (N_{\text{after}} - N_{\text{before}})
$$

Here $A$ means the places where the channel **arrived**, and $N$ means the places where it did **not**.

Each subtraction has a job:

- **After minus before** removes the gap in starting levels. A town that always leaned one way does not count as a channel effect.
- **Arrived minus not arrived** removes whatever hit everyone, such as a national swing, a candidate's popularity or the economy.

What is left is whatever changed *differently* in the channel towns.

#### Worked example (invented numbers)

The figures are each party's **two-party share**: Republican votes as a percentage of Republican plus Democratic votes.

| Towns | 1992 | 1996 (before) | 2000 (after) |
| --- | --- | --- | --- |
| Channel arrived after 1996 | 43.0 | 44.0 | 49.6 |
| No channel | 45.0 | 46.0 | 51.0 |

**Step 1. Change where it arrived:** $49.6 - 44.0 = +5.6$ points.  
*Why:* this is everything that happened to these towns, national swing included.

**Step 2. Change where it did not:** $51.0 - 46.0 = +5.0$ points.  
*Why:* this is our estimate of the counterfactual, meaning how the channel towns would have moved without it.

**Step 3. Subtract:** $5.6 - 5.0 = +0.6$ points.  
*Why:* 5.0 of the 5.6 points would likely have happened anyway.

**Step 4. Check the earlier period.** From 1992 to 1996, both groups rose 1.0 point, so the difference was zero.  
*Why:* the channel had not arrived yet. If the groups had already been drifting apart, Step 3 could simply be that drift continuing.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 390" role="img" aria-label="Difference in changes (svg_diagram): channel towns end 0.6 points above where they would have been had they moved like no-channel towns" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Difference in changes (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="390" fill="`#ffffff`" />  
<line x1="70" y1="40" x2="70" y2="340" stroke="`#555555`" />  
<line x1="70" y1="340" x2="430" y2="340" stroke="`#555555`" />  
<g font-size="12" fill="`#333333`">  
<text x="45" y="344">42</text><text x="45" y="284">44</text><text x="45" y="224">46</text><text x="45" y="164">48</text><text x="45" y="104">50</text><text x="45" y="44">52</text>  
<text x="85" y="360">1992</text><text x="245" y="360">1996</text><text x="405" y="360">2000</text>  
<text x="70" y="22">Republican two-party share, % (invented)</text>  
<text x="305" y="330">channel arrives</text>  
</g>  
<line x1="300" y1="45" x2="300" y2="340" stroke="`#999999`" stroke-dasharray="3 5" />  
<polyline points="100,250 260,220 420,70" fill="none" stroke="`#666666`" stroke-width="3" />  
<polyline points="100,310 260,280 420,112" fill="none" stroke="`#1f5fbf`" stroke-width="3" />  
<line x1="260" y1="280" x2="420" y2="130" stroke="`#1f5fbf`" stroke-width="2" stroke-dasharray="7 5" />  
<path d="M426 112 H434 V130 H426" fill="none" stroke="`#b00020`" stroke-width="2" />  
<g font-size="13">  
<text x="440" y="74" fill="`#444444`">No-channel towns</text>  
<text x="440" y="108" fill="`#1f5fbf`">Channel towns, actual</text>  
<text x="440" y="126" fill="`#b00020`" font-weight="bold">gap = +0.6 points</text>  
<text x="440" y="144" fill="`#1f5fbf`">Dashed: if no arrival</text>  
</g>  
</svg>

Channel towns finished **1.4 points below** the other towns ($49.6 - 51.0$). Yet the estimate is **+0.6**, because they started 2.0 points below.

#### Is 0.6 points anything?

A **small but decisive effect** is a shift that is small in size but larger than the distance separating an outcome from flipping. Testing it takes two more steps.

**Step 5. Scale by reach.** Suppose 35% of all voters could get the channel. Across the whole electorate, the shift is $0.6 \times 0.35 = 0.21$ points.  
*Why:* places without the channel contribute no direct shift.

**Step 6. Compare with the threshold.** Suppose the Republican wins a two-person contest with 50.1%. Without the channel: $50.1 - 0.21 = 49.89\%$. The winner changes. Had the Republican won with 54%, removing 0.21 points would leave 53.79%, and the winner would not change.

So "small" describes the **shift**, while "decisive" describes the shift **in a particular contest**. With 2,000,000 voters, 0.21% is 4,200 votes' worth of share.

#### What the real study found

Using voting data for 9,256 towns, the authors estimated that Republicans gained 0.4 to 0.7 percentage points in towns that carried Fox News. After their adjustments, the two groups of towns had no distinguishable difference in 1996 voting or in earlier voting trends. [The Fox News Effect: Media Bias and Voting +2](https://econ.umd.edu/publicationprofile/1653)

Scaled to the nation, with the channel in about 35 percent of households, they put the effect at 0.15 to 0.2 points, about 200,000 votes. [eml.berkeley.edu](https://eml.berkeley.edu/~sdellavi/wp/FoxVoteQJEAug07.pdf)

US presidents are chosen state by state, so the national total is not the threshold that matters. Florida decided 2000 by 537 votes out of about 6 million. A summary from the research bureau that circulated the paper judged the effect likely decisive in that close election. [Inference] That conclusion assumes the town estimate also held in Florida, which is an extrapolation. [nber](https://www.nber.org/digest/oct06/media-bias-and-voting)

This also shows the limit of the "hypodermic needle" picture, in which a message is injected and audiences simply absorb it. A shift below one point means the town's vote mostly did **not** move because of the channel.

### Faded Example

A news channel friendly to Party A is added to cable in some districts. Its arrival depended on when old cable contracts expired. That year, the whole country swings **against** Party A.

| Party A two-party share | Before | After |
| --- | --- | --- |
| Channel districts | 52.0 | 49.5 |
| Other districts | 54.0 | 50.5 |

40% of voters live in channel districts. Party A wins the regional contest with 50.3%.

> [!question] Fill in the missing steps
>
> 1. Arrival check: contract expiry dates are plausibly unrelated to voting. ✔
> 2. Change where it arrived: $49.5 - 52.0 = -2.5$ points. ✔
> 3. Change where it did not: ______
> 4. Difference in changes (keep the signs): ______
> 5. Shift across the whole electorate: ______
> 6. Party A's share without the channel, and your verdict: ______

> [!check]- Answer & Why  
> 3. $50.5 - 54.0 = -3.5$ points. This is the national tide.  
> 4. $(-2.5) - (-3.5) = +1.0$ point. Party A **lost** support in channel districts, but lost *less* than it likely would have.  
> 5. $1.0 \times 0.40 = 0.4$ points.  
> 6. $50.3 - 0.4 = 49.9\%$. **Small but decisive**, provided the comparison holds. We were not given earlier elections, so you should ask for them before trusting the answer.

### Boundary Conditions & Failure Modes

```mermaid
flowchart TD
    A["Channel reaches some places, not others"] --> B{"Arrival unrelated to the outcome?"}
    B -- "No" --> X["Do not read the gap as the effect"]
    B -- "Plausibly yes" --> C{"Groups moving alike beforehand?"}
    C -- "No" --> X
    C -- "Yes" --> D["Change where arrived minus change where not"]
    D --> E["Multiply by share of people reached"]
    E --> F{"Bigger than the distance to the threshold?"}
    F -- "Yes" --> G["Small but decisive"]
    F -- "No" --> H["A shift, but same winner"]
```

#### Where the subtraction breaks

- **Arrival was targeted.** If a channel goes first to places already turning its way, the turn gets credited to the channel.
- **Something else arrived too.** A cable upgrade might add several channels at once, and the subtraction cannot split them.
- **The comparison group is exposed.** If "no-channel" residents watch by satellite or hear it from neighbors, the gap between groups probably understates the effect.
- **The average hides groups.** One town-wide number can combine a large shift in some residents with none in others.

#### How sure should you be about the cable finding?

Treat 0.4 to 0.7 as a serious but debated estimate. Daniel Hopkins and Jonathan Ladd noted that a reanalysis by Jens Hainmueller found no effect, and that the town-level results depend on certain modeling choices. [jonathanmladd](http://www.jonathanmladd.com/uploads/5/3/6/6/5366295/100.00012099.pdf)

Their own study used surveys of individuals and found the overall effect too uncertain to distinguish from zero. They did find an estimate of 2.6 points among Republicans, Republican leaners and pure independents (people leaning to neither party), though its plausible range still slightly included zero. For Democrats it was near zero. [jonathanmladd](http://www.jonathanmladd.com/uploads/5/3/6/6/5366295/100.00012099.pdf)

That pattern fits a conditional effect: reinforcement among the already sympathetic, possibly some persuasion of independents, and no visible conversion of opponents.

Two further limits:

- **Transfer over time is uncertain.** This was one channel in one election. An estimate from 2000 does not tell you what any channel does today.
- **Ranking is not required.** Cable has no feed that scores and orders posts. If the finding holds, media can shift political behavior without ranking algorithms. It says nothing about how large a ranking system's effect is.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: compute and judge  
> A channel backing a ballot measure reaches some counties because of an old distribution deal.
>
> - Channel counties: Yes support went from 38.5% to 41.0% between two votes on the same measure.
> - Other counties: 36.0% to 37.8%.
> - Half of all voters live in channel counties.
> - The second vote passed with 50.2% Yes.
>
> A colleague says, "It is under one point, so it did nothing." Estimate the effect and reply.

> [!check]- Answer & Why
>
> - Channel counties: $41.0 - 38.5 = +2.5$ points.
> - Other counties: $37.8 - 36.0 = +1.8$ points.
> - Difference in changes: $2.5 - 1.8 = +0.7$ points.
> - Across all voters: $0.7 \times 0.5 = 0.35$ points.
> - Without the channel: $50.2 - 0.35 = 49.85\%$, so the measure **fails**.
>
> **Reply:** under one point is not zero, and here it exceeds the 0.2 points separating the result from 50%. This is conditional on the two county groups having been likely to move alike without the channel. You should also ask how uncertain the 0.7 is, since a range that includes zero would weaken the verdict.

> [!question] Problem 2: a new case  
> A neighboring state's broadcaster runs a TV news channel. Hills block its signal from some border villages but not others. It covers a shared river dispute heavily.
>
| Share viewing that state favorably | Before launch | After launch |
| --- | --- | --- |
| Villages with signal | 22.0% | 25.0% |
| Villages without | 18.0% | 20.2% |
>
> A memo says: "Viewers are 41% favorable and non-viewers 17%, so the channel added 24 points." A later referendum on a river treaty passed narrowly.
>
> Diagnose: (a) the likely incentive behind the channel, (b) the memo's error and the better estimate, (c) how you would test agenda-setting, and (d) whether the channel decided the referendum.

> [!check]- Answer & Why  
> **(a)** A state broadcaster plausibly serves public diplomacy: building soft power (goodwill that makes others more receptive) rather than earning profit. It faces a credibility trade-off, because obvious advocacy can lose the audience. Confirm this with its funding and editorial control.
>
> **(b)** Viewers chose to watch, so favorable people may simply watch more. Use availability instead: $(25.0 - 22.0) - (20.2 - 18.0) = 3.0 - 2.2 = +0.8$ points. Hills are a promising natural experiment, but check that the two sets of villages were moving alike before. Terrain can also shape trade, travel and ties across the border, which would be confounders.
>
> **(c)** Measure issue salience, such as the share naming the river as a top problem, before and after in both sets of villages. Then take the difference in changes. Favorability alone does not show whether the agenda moved.
>
> **(d)** **Not established.** The study measured an attitude, and the referendum is a behavior. You would need voting data in both sets of villages, the share of all voters reached and the winning margin.

### Retention Anchors

**Decision triggers**

- "Viewers differ from non-viewers" → ask **who chose to view**.
- "It reached some places and not others" → ask **why**, then subtract the changes.
- "It is under a point" → ask **under a point compared with what threshold?**

**Invariants**

- Estimate = (change where it arrived) − (change where it did not).
- Report the result in **percentage points**.
- Decisiveness depends on the shift, its reach and the closeness of the contest.

**Error traps**

- Comparing only the "after" levels.
- Dropping a minus sign when everyone swings downward.
- Comparing a shift in **share** with the winning **margin**. A 50.3 to 49.7 result has a 0.6-point margin, but the winner is only 0.3 points above 50.
- Applying a channel-area effect to the whole electorate without scaling by reach.
- Treating a favorable attitude as a vote.
- Calling an estimate settled because it has a decimal point.
