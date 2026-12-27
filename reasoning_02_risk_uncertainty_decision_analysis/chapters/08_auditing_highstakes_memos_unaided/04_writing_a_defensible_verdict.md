## Writing a Defensible Verdict

### Advance Organizer

**Where you are.** You can now audit a memo's probabilities, stress-test it for ruin, and price new information. This unit turns those checks into **one page that someone else can act on**.

**What you bring:**

- **Auditing probabilities and evidence:** compare a claim with its base rate (how often it happens in similar cases), update on evidence, and do not count one source twice.
- **Stress-testing for ruin and tails:** check whether any path ends the game, and whether rare huge losses are more common than the memo assumes.
- **Utility and expected utility:** the same amount of money can matter more to one person than to another, especially when losing it hurts badly.
- **Value of information:** a test is worth buying only if its possible results could change what you do, by more than it costs.
- **Irreversibility and staged bets:** when a mistake cannot be undone, a small first step can beat a full commitment.

**The problem solved.** An analysis full of correct numbers can still leave the reader asking, "So what do I do, and when should I change my mind?"

### Entry Prediction

Rosa owns one bakery. A memo about opening a second one says:

> "70% chance we gain 200, otherwise we lose 200. The average is +80. We are confident. Sign the lease."

All amounts are in thousands, and all figures in this unit are invented for teaching. Rosa has 320 in cash and needs at least 60 to keep her first shop running.

> [!question] Predict before reading on  
> An audit lowers the success chance to 62.5%, so the average result is +50. You then learn that the lease has no limit on losses, and 1 in 10 failed second shops lose 300 instead of 200. The average falls only slightly, to about +46. **Should the verdict change? Why?**

> [!check]- Answer & Why  
> **Yes. As the lease stands, do not sign.** A loss of 300 leaves Rosa with 20, below the 60 she needs, so she loses the first shop too. That is an **absorbing state**: a position you cannot come back from.
>
> The average barely moved, from 50 to 46.25, because the bad case is rare. But an average describes many owners taken together. Rosa is one owner on one path, and one of her paths ends the business.

### Concrete-to-Abstract Model

#### Step 1: Ground the numbers

| Check | Calculation | Result |
| --- | --- | --- |
| Base rate: 40 of 100 similar second shops succeeded | prior odds 40:60 | 2:3 |
| A strong foot-traffic count appears in 75% of successes and 30% of failures | likelihood ratio 0.75 / 0.30 | 2.5 |
| Updated odds, then chance | (2/3) × 2.5 = 5/3, so 5/8 | **0.625** |
| Landlord says "lots of people walk by" | same source as the count | no extra update |
| Average result of signing, loss limited to 200 | 0.625 × 200 − 0.375 × 200 | **+50** |

The memo also said failure losses follow a bell-shaped pattern, with average 200 and standard deviation (typical spread) 20. A loss above 260 would then be a "3 standard deviations" event, about 1 failure in 740. The record shows 6 of the 60 failures losing about 300, which is **1 in 10**. The bell shape badly understates this tail.

So Rosa needs a **loss cap**: a written lease clause saying her total loss cannot exceed 200.

#### Step 2: See the structure

A weekend stall near the site costs 10. Assume it reads "good" for 80% of locations that would succeed and for 20% of those that would fail. Assume also that the cap is in place, and that waiting does not lose the site.

```mermaid
flowchart LR
  D{"Rosa chooses<br/>(loss capped)"}
  D -->|"Do nothing"| N["0"]
  D -->|"Sign now"| S(("Chance"))
  S -->|"0.625 succeeds"| S1["+200"]
  S -->|"0.375 fails"| S2["-200"]
  D -->|"Stall test, cost 10"| T(("Result"))
  T -->|"0.575 good"| G{"Then?"}
  T -->|"0.425 bad"| B{"Then?"}
  G -->|"Sign"| GC(("Chance"))
  G -->|"Stop"| GS["-10"]
  GC -->|"0.87 succeeds"| G1["+190"]
  GC -->|"0.13 fails"| G2["-210"]
  B -->|"Sign"| BS["average about -92"]
  B -->|"Stop"| B1["-10"]
```

Fold back from the right: signing now averages **+50**, while testing first averages **+75**. The test pays because a bad result changes what Rosa does.

#### Step 3: See where the verdict flips

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 285" role="img" aria-label="Success chance compared with flip points (svg_diagram)" font-family="sans-serif" font-size="13">  
 <title>Success chance compared with flip points (svg_diagram)</title>  
 <rect x="0" y="0" width="680" height="285" fill="`#ffffff`" />  
 <rect x="60" y="60" width="280" height="170" fill="`#fbe9e7`" />  
 <rect x="340" y="60" width="280" height="170" fill="`#e8f5e9`" />  
 <path d="M200,48 L200,40 L480,40 L480,48" fill="none" stroke="#222" stroke-width="2" />  
 <text x="340" y="28" text-anchor="middle" fill="#222">"Test first" is the best plan from 25% to 75%</text>  
 <text x="200" y="78" text-anchor="middle" fill="#222">signing today: average loss</text>  
 <text x="480" y="78" text-anchor="middle" fill="#222">signing today: average gain</text>  
 <line x1="340" y1="60" x2="340" y2="230" stroke="#222" stroke-width="2" stroke-dasharray="6 4" />  
 <text x="70" y="106" fill="#222">Today</text>  
 <line x1="284" y1="120" x2="467" y2="120" stroke="`#1565c0`" stroke-width="6" />  
 <circle cx="410" cy="120" r="7" fill="`#0d47a1`" />  
 <text x="410" y="104" text-anchor="middle" fill="#222">62.5%</text>  
 <text x="284" y="142" text-anchor="middle" fill="#222">40%</text>  
 <text x="467" y="142" text-anchor="middle" fill="#222">73%</text>  
 <line x1="405" y1="127" x2="232" y2="187" stroke="#555" stroke-width="1.5" marker-end="url(#ah)" />  
 <line x1="416" y1="126" x2="539" y2="186" stroke="#555" stroke-width="1.5" marker-end="url(#ah)" />  
 <text x="70" y="176" fill="#222">After test</text>  
 <circle cx="225" cy="190" r="7" fill="`#b71c1c`" />  
 <circle cx="547" cy="190" r="7" fill="`#1b5e20`" />  
 <text x="225" y="214" text-anchor="middle" fill="#222">bad: 29%</text>  
 <text x="547" y="214" text-anchor="middle" fill="#222">good: 87%</text>  
 <line x1="60" y1="230" x2="620" y2="230" stroke="#222" stroke-width="1.5" />  
 <g text-anchor="middle" fill="#222"><text x="60" y="248">0%</text><text x="200" y="248">25%</text><text x="340" y="248">50% flip</text><text x="480" y="248">75%</text><text x="620" y="248">100%</text><text x="340" y="273">Chance the second shop succeeds</text></g>  
</svg>

The blue bar is the plausible range: 40% if the foot count tells us nothing, about 73% if its likelihood ratio were 4 instead of 2.5. That range **crosses** the 50% flip point, so "sign or don't" is shaky today. It sits **inside** 25% to 75%, so "test first" is much sturdier.

#### Step 4: The invariant

Three new tools make up the verdict:

1. **Recommendation with stated flip points:** one action to take now, plus the input values at which a different action becomes better.
2. **Evidence that would change the verdict:** things someone can actually observe that would push an input past a flip point.
3. **Calibrated confidence statement:** a probability for a claim that can be checked by a date, with its plausible range and the track record behind it. "Calibrated" means that claims you label 60% come true about 60% of the time.

The pattern that stays the same:

> **Do X now. I believe Y at about p. Switch to Z if you observe E.**

### Worked → Faded Practice + Misconception Repair

#### Worked example: Rosa's one-page verdict

**1. Choice.** Get the loss cap of 200 in writing first. Then pay 10 for the stall test. Sign if the result is good; stay with one shop if it is bad. If the landlord refuses the cap, do not test and do not sign.

*Why this order:* without the cap, the answer is "no" whatever the stall shows, so the test would be worth nothing.

**2. Key assumptions and sources**

| Assumption | Source and strength |
| --- | --- |
| Base rate 40 in 100 | comparable second shops |
| Foot count likelihood ratio 2.5 | one study; a judgment call |
| Gain 200, capped loss 200 | Rosa's spreadsheet and the lease |
| Cash 320, minimum 60 | her accounts |
| Stall is right 80% of the time and adds new information | **weakest**: unproven, and may partly repeat the foot count |
| Rosa accepts average-based reasoning once ruin is ruled out | ask her; a very cautious owner may still refuse |

*Why:* the reader can attack a listed assumption. A hidden one goes unchallenged.

**3. Flip points** (change one input, hold the others)

| Input | Now | Verdict changes if | New action |
| --- | --- | --- | --- |
| Success chance | 62.5% | below 25% / above 75% | stop / sign without testing |
| Gain if it works | 200 | below 50 / above 400 | stop / sign without testing |
| Largest possible loss | 200 | above 250 | do not sign (ruin) |
| How often the stall is right | 80% | below about 68% | skip test, sign now with cap |
| Test fee plus cost of delay | 10 | above 35 | skip test, sign now with cap |

*Why 250:* after the test fee Rosa has 310, and she must keep 60. The 35 is the value of the test: 85 (average with its result, before the fee) minus 50 (signing now).

**4. Confidence.** "I put about a 6 in 10 chance (plausible range 4 to 7 in 10) on shop 2 making a profit by the end of year 3. I have no track record on lease decisions, so treat this as untested."

*Why:* it can be scored later with the **Brier score** (the squared gap between your probability and what happened, where 1 means it happened and 0 means it did not). Saying 0.625 scores 0.14 if the shop succeeds and 0.39 if it fails. Lower is better.

**5. What would change my mind.** A refused or reworded cap. A bad stall result. Rosa's cash falling below 270. A finding that the foot count was taken during a festival week.

*Why:* each item is observable. "Market conditions change" is not.

**6. Who bears the downside.** Rosa and the staff of shop 1. A consultant paid either way bears none of it.

Even a good verdict can end badly. After a good test, the shop still fails about 13 times in 100. That alone would not make the decision wrong: judge it by the information available when it was made.

#### Faded practice: Ben's delivery route

Ben can add a delivery route. It gains 90 if it works and loses 60 if it fails, with the loss capped at 60 by contract. The audited success chance is 0.55, so the average result is 0.55 × 90 − 0.45 × 60 = **+22.5**. He has 100 in cash and needs 25 to survive. A survey costs 8. It says "go" for 70% of routes that would succeed and 40% of routes that would fail.

> [!question] Finish the verdict
>
> 1. At what success chance does signing stop paying?
> 2. At what largest loss does ruin appear?
> 3. Is the survey worth 8?
> 4. Write the choice line with its flip points.

> [!check]- Answer & Why  
> **1.** Break-even chance = 60 / (90 + 60) = **0.40**.
>
> **2.** 100 − 25 = **75**. The average stays positive until the loss reaches 110, so the survival limit is reached first.
>
> **3.** "Go" leads to signing. After "stop", the chance is 0.165 / 0.435 = 0.38, below 0.40, so Ben would decline. Average with the survey, before its fee: 0.55 × 0.7 × 90 − 0.45 × 0.4 × 60 = 34.65 − 10.8 = 23.85. Its value is 23.85 − 22.5 = **1.35**, far below 8. **Do not buy it.** It rarely rules out enough bad routes to matter.
>
> **4.** "Sign now with the 60 cap. Do not sign if the success chance is below 0.40, the gain is below about 49, or the possible loss exceeds 75." Unlike Rosa, Ben should act without more testing.

#### Misconception repair

**"A good evaluation ends in an unconditional yes or no."** For Rosa, the same shop gets three different answers: stop (no cap), sign (cap and good test), or stop (cap and bad test). A bare "yes" hides which facts it depends on, so nobody knows when it has expired. A conditional verdict is not "it depends." It still names **one action now**, and the exact conditions for switching.

Three related traps:

| Tempting belief | Counterexample | Repair in your verdict |
| --- | --- | --- |
| The average outcome is what I will get | A repeated all-in bet multiplies money by 1.5 or 0.6, with equal chance. The average multiplier is 1.05, yet the typical per-round factor is √(1.5 × 0.6) ≈ 0.95, a shrinking path | Check ruin and the single path before quoting an average |
| A bell curve covers the extremes | Rosa's memo implied 1 in 740; the record showed 1 in 10 | State the largest loss that can be survived |
| Feeling sure means being right | A writer said "90% sure" 10 times and was right 6 times | Report the hit rate next to the confidence, and note that 10 cases is a small, noisy sample |

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why does stating flip points make a verdict more useful than "Yes, the average is positive"? Include one limit of a flip point.

> [!check]- Answer & Why  
> A flip point links the action to the inputs it depends on. When new facts arrive, the reader can compare them with the threshold and know whether to switch, without redoing the whole analysis. It also shows which assumption deserves checking: one whose plausible range crosses the threshold.
>
> **Limit:** a flip point usually changes one input while holding the others fixed. Two inputs that each stay on the safe side can flip the choice together, especially if a common cause moves both.

> [!question] 2. Apply it to a new memo  
> A software firm's memo says: "We are 90% confident this large custom project will pay off. Accept." You find:
>
> - Of 100 similar projects, 30 paid off.
> - A successful paid trial is 3 times as likely for projects that pay off as for those that fail. This firm's trial succeeded.
> - As written: gain 400, loss 300. Offered alternative: gain 360, loss capped at 240.
> - Cash is 350; the firm needs 100 to survive.
> - The author's past "90%" claims came true 13 times in 20.
>
> Write a verdict with the choice, confidence, flip points for success chance and loss, and the most you would pay for more information about success.

> [!check]- Answer & Why  
> **Update:** prior odds 3:7, times 3, gives 9:7, so the chance is 9/16 ≈ **0.56**.
>
> **As written:** the average is +93.75, but failure leaves 50, below the 100 needed. **Reject it**, because a positive average does not repair ruin.
>
> **Capped version:** average = 0.5625 × 360 − 0.4375 × 240 = **+97.5**, and failure leaves 110. **Accept this version.**
>
> **Confidence:** "About 55 to 60% that it pays off, not 90%." The author's past 90% claims came true 65% of the time. This estimate rests on one base rate and one trial.
>
> **Flip points:** reject if the success chance is below 240 / 600 = **0.40** (for the trial, a likelihood ratio below about 1.56), or if the possible loss exceeds **250**.
>
> **Evidence that would change it:** the trial client turns out to be unlike real buyers, the cap has exceptions, or cash falls below 340 (the 240 loss plus the 100 minimum).
>
> **Information ceiling:** with perfect knowledge the average is 0.5625 × 360 = 202.5, so it is worth at most 202.5 − 97.5 = **105**. A real, imperfect test is worth no more than this. Because 0.40 lies between the base rate (0.30) and your estimate (0.56), checking the trial evidence comes first.

### Retention Anchors

**Core primitives**

- **Verdict page:** choice, assumptions, flip points, confidence, evidence that would change it, next information to buy, who bears the downside.
- **Sentence pattern:** *Do X now. I believe Y at about p. Switch to Z if you observe E.*

**Causal links**

- Flip point inside the plausible range → the choice is shaky → look for a cheap test or a staged step.
- A test result can change the action → the test can have value → buy it only if that value beats fee plus delay.
- A possible path to ruin → a positive average is not enough → cap the loss or decline.
- A dated, numerical claim → it can be scored → your future confidence can be corrected.

**Boundary conditions**

- Flip points are only as good as the tree: a missing option or outcome can overturn all of them.
- Under deep uncertainty (no well-founded probabilities), give ranges, compare worst cases and regrets, and favor steps you can reverse.
- A good outcome does not prove a good verdict, and a bad outcome does not prove a bad one.
