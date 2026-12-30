## Why Screening Catches the Slow Ones

### Advance Organizer

This chapter asks whether screening saves lives. A **screening test** is a check given to people who have no **symptoms** (nothing they have noticed as wrong).

In the last unit, you saw one trap, **lead-time bias**. Finding disease earlier starts the survival clock sooner, so survival from diagnosis looks longer even if death comes on the same day.

This unit adds a second trap. Lead time changes **when the clock starts**. The new trap changes **which cases end up in the screen-found group**.

> [!question] Entry Prediction  
> A town screens for a disease every 2 years. By construction, screening helps **nobody**: each person's illness ends exactly as it would have anyway.
>
> You compare the share of patients who *eventually die of the disease* in two groups: those found by screening and those found through symptoms. No survival clock is involved, so lead time cannot change this share.
>
> Will the screen-found group look (a) about the same, (b) better, or (c) worse? Commit to one and give a reason.

> [!check]- Answer & Why  
> **(b) Better**, provided some cases of the disease move slowly and some fast, and the slow ones are less deadly. The test does not have to help anyone. It only has to *find slow cases more often than fast ones*. The rest of this unit shows why that happens.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the park camera

A camera takes one photo of a long stretch of park path **once an hour**.

- A stroller needs 45 minutes to cross the stretch and appears in a photo about 3 times in 4.
- A runner needs 7½ minutes and appears about 1 time in 8.

Suppose equal numbers of strollers and runners use the path. Your photo album will still be full of strollers.

<!-- tapestry-visual:start id=ch03.it02.v1 -->
![A camera photographs one stretch of a park path at intervals. Slow walkers are inside its view while a fast runner has already passed out of it.](Attachments/ch03_it02_v1.jpg)
*The longer someone stays in view, the more likely a periodic snapshot includes them.*
<!-- tapestry-visual:end id=ch03.it02.v1 -->

**How the picture maps to disease:**

| In the park | In screening |
| --- | --- |
| Hourly photo | Screening round |
| Time spent in the camera's view | Time a case can be found by the test but causes no symptoms |
| Stroller or runner | Slow or fast disease |

**Where the analogy breaks:** a missed runner is simply gone, but a missed fast case still turns up later, through symptoms. Also, walking speed does not change a stroller's fate, while disease speed often does change a patient's.

#### Representational: windows on a timeline

The **detectable window** is the stretch of time when the test *could* find a case but symptoms have *not yet* appeared.

**Variation in disease speed** means that the same named disease progresses quickly in some people and slowly in others. Slow cases tend to have long windows, and fast cases short ones.

Below, screens happen at month 0 and month 24. Slow windows last 18 months and fast windows last 3 months. A case is caught only if its window crosses a screen line.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" font-family="sans-serif" font-size="12" style="width:100%;height:auto">   
<title>Detectable windows against screening dates (svg_diagram)</title>   
<text x="60" y="18" fill="currentColor" font-size="13" font-weight="bold">Which windows cross a screen? (svg_diagram)</text>   
<line x1="60" y1="42" x2="60" y2="300" stroke="`#d9822b`" stroke-width="2.5" />   
<line x1="384" y1="42" x2="384" y2="300" stroke="`#d9822b`" stroke-width="2.5" />   
<text x="64" y="40" fill="currentColor">Screen</text>   
<text x="388" y="40" fill="currentColor">Screen</text>   
<text x="66" y="58" fill="currentColor">Slow cases: 3 of 4 caught</text>   
<rect x="87" y="68" width="243" height="10" fill="none" stroke="currentColor" stroke-dasharray="4 3" />   
<rect x="168" y="86" width="243" height="10" fill="`#2f80c9`" />   
<rect x="249" y="104" width="243" height="10" fill="`#2f80c9`" />   
<rect x="330" y="122" width="243" height="10" fill="`#2f80c9`" />   
<text x="66" y="160" fill="currentColor">Fast cases: 1 of 8 caught</text>   
<rect x="73.5" y="172" width="40.5" height="9" fill="none" stroke="currentColor" stroke-dasharray="4 3" />   
<rect x="114" y="187" width="40.5" height="9" fill="none" stroke="currentColor" stroke-dasharray="4 3" />   
<rect x="154.5" y="202" width="40.5" height="9" fill="none" stroke="currentColor" stroke-dasharray="4 3" />   
<rect x="195" y="217" width="40.5" height="9" fill="none" stroke="currentColor" stroke-dasharray="4 3" />   
<rect x="235.5" y="232" width="40.5" height="9" fill="none" stroke="currentColor" stroke-dasharray="4 3" />   
<rect x="276" y="247" width="40.5" height="9" fill="none" stroke="currentColor" stroke-dasharray="4 3" />   
<rect x="316.5" y="262" width="40.5" height="9" fill="none" stroke="currentColor" stroke-dasharray="4 3" />   
<rect x="357" y="277" width="40.5" height="9" fill="`#2f80c9`" />   
<line x1="60" y1="300" x2="600" y2="300" stroke="currentColor" />   
<g fill="currentColor" text-anchor="middle">   
<text x="60" y="316">0</text>   
<text x="141" y="316">6</text>   
<text x="222" y="316">12</text>   
<text x="303" y="316">18</text>   
<text x="384" y="316">24</text>   
<text x="465" y="316">30</text>   
<text x="546" y="316">36</text>   
<text x="600" y="316">months</text>   
</g>   
<rect x="130" y="335" width="22" height="10" fill="`#2f80c9`" />   
<text x="158" y="344" fill="currentColor">Caught by screening</text>   
<rect x="340" y="335" width="22" height="10" fill="none" stroke="currentColor" stroke-dasharray="4 3" />   
<text x="368" y="344" fill="currentColor">Missed: found by symptoms</text>   
</svg>

#### Worked example: a town where screening helps nobody

**Setup (invented numbers).** In each 2-year screening cycle, 400 slow and 400 fast cases enter their windows, spread evenly over time. Assume that:

- the test finds every case whose window is open, and everyone attends;
- every case would eventually cause symptoms;
- 20 in 100 slow cases and 80 in 100 fast cases eventually die of the disease, **screened or not**.

**Step 1: find each speed's chance of being caught.** A slow window covers 18 of the 24 months between screens, so 18 of every 24 possible start times overlap a screen. That is $18/24 = 3/4$. For fast cases it is $3/24 = 1/8$.

**Step 2: sort the cases by how they were found.** Multiply 400 by each chance. Whatever screening misses is found by symptoms.

|  | Screen-found | Symptom-found | Total |
| --- | --- | --- | --- |
| Slow | 300 | 100 | 400 |
| Fast | 50 | 350 | 400 |
| **All** | **350** | **450** | **800** |

Slow cases are half of all cases, but $300/350$, or about **86%**, of screen-found ones.

**Step 3: apply each speed's unchanged outlook.** We apply it by speed because, in this town, only speed decides the outcome.

|  | Screen-found deaths | Symptom-found deaths |
| --- | --- | --- |
| Slow (20 in 100) | 60 | 20 |
| Fast (80 in 100) | 40 | 280 |
| **All** | **100 of 350 (29%)** | **300 of 450 (67%)** |

**Step 4: read the headline, then check it.** The risk ratio is about $29/67 = 0.43$. A headline could say "Patients found by screening are 57% less likely to die."

Now count everyone. With screening, $100 + 300 = 400$ of 800 die. Without it, $(400 \times 0.20) + (400 \times 0.80) = 400$ of 800 die. **The gap is large and the number of lives saved is zero.**

#### Faded example: your turn

> [!question] Finish the sorting  
> Screens are every **12 months**. Each year, 600 slow cases (8-month window) and 600 fast cases (2-month window) begin. Eventual deaths are 10 in 100 for slow and 50 in 100 for fast, screened or not.
>
> Given: the chance of being caught is $8/12$ for slow and $2/12$ for fast.
>
> 1. How many of each speed are screen-found and symptom-found?
> 2. What share of each group dies?
> 3. How many die with and without screening?

> [!check]- Answer & Why
>
> 1. **Screen-found:** 400 slow and 100 fast. **Symptom-found:** 200 slow and 500 fast. Longer windows overlap a screen more often.
> 2. **Screen-found:** $40 + 50 = 90$ of 500, or **18%**. **Symptom-found:** $20 + 250 = 270$ of 700, or about **39%**. The groups contain different mixes of speed.
> 3. **360 of 1,200 either way.** Screening moved cases between columns without changing any person's outcome.

#### Abstract: the rule

Let $W$ be the length of the detectable window and $P$ the time between screens. With a test that never misses an open window:

$$
\text{chance of being screen-found} = \frac{W}{P} \quad (\text{when } W \le P)
$$

If $W$ is longer than $P$, the chance is 1, because a probability cannot go higher.

**The invariant:** periodic checks over-collect whatever stays detectable longest. The resulting distortion in screen-found versus symptom-found comparisons is **length-time bias**. "Length" means the length of the window.

### First-Principles Mechanism & Misconceptions

#### Why it happens

You can also see this as **stock and flow**. In the town, 200 slow and 200 fast cases *flow in* each year. Slow cases stay detectable for 1.5 years, so the *stock* waiting to be found is $200 \times 1.5 = 300$. Fast cases stay 0.25 years, so their stock is $200 \times 0.25 = 50$. A screen samples the stock, and equal inflows have produced unequal stocks.

#### When does it apply?

| Condition | If it is absent |
| --- | --- |
| Window lengths vary | Every case has the same chance of being caught, so the mix is not tilted |
| Speed is linked to outlook | The mix is tilted, but the death shares match |
| Checks leave gaps longer than some windows | With no such gaps (and a perfect test), every case is screen-found |

The second condition is realistic for many cancers, where faster-growing tumors tend to have a worse outlook.

> [!question] Predict: screen four times as often  
> In the first town, screens now happen every **6 months**. Does the gap between screen-found and symptom-found patients disappear?

> [!check]- Answer & Why  
> **No.** All 400 slow cases are now caught ($W > P$), along with $3/6$ of fast ones, which is 200.
>
> - Screen-found: $80 + 160 = 240$ deaths of 600, or **40%**.
> - Symptom-found: 160 deaths of 200, or **80%**.
>
> The screen-found group moved closer to the all-case figure of 50%. The symptom-found group, however, is now *entirely* fast cases, so the gap remains. Total deaths are still 400.

#### Misconception: "The two groups are alike apart from timing"

> [!question] Predict  
> A researcher knows every patient's lead time exactly and removes it from their survival. She says, "Now screen-found and symptom-found patients are comparable." Is she right?

> [!check]- Answer & Why  
> **Refute:** No. Our town's outcome, whether a person eventually dies of the disease, never depended on a clock. The gap was still 29% versus 67%.
>
> **Why the idea is tempting:** it is natural to picture one set of identical cases, with screening simply reaching some of them sooner.
>
> **Repair:** Screening does not pick up cases evenly. How a case was found carries information about *how fast it was already moving*. Removing lead time fixes the clock and leaves the mix untouched.

This also undercuts "screen-found patients do better, so screening saves lives." Our town produced that pattern while saving nobody. This does **not** show that real screening saves nobody. It shows that this comparison cannot settle the question.

A fairer test compares **two matching towns**, one offered screening and one not, and counts *every* case in each, however it was found. Both towns then contain the same mix of speeds.

### Contrasting Cases

**Case 1: cancers between screens.** A cancer that shows symptoms between two scheduled screens is called an **interval cancer**. In breast screening, these tend as a group to be faster-growing than screen-found cancers, although some are cases the test simply missed.

**Case 2: a clinic waiting room.** Each hour, 6 people arrive for 50-minute waits and 6 for 5-minute waits. At a typical glance you see 5 long-wait patients for every 0.5 short-wait patient, a 10-to-1 tilt. No disease is involved, yet the snapshot logic is identical.

**Non-example: the sign-in book.** The clinic records *every* arrival. It shows 6 of each per hour. Nothing depends on being present at a particular moment, so longer visits get no extra weight.

| Situation | What decides who gets counted? | Tilted toward long durations? |
| --- | --- | --- |
| Periodic screening | Window open on screening day | Yes |
| Glance at waiting room | Present at that moment | Yes |
| Sign-in book | Arriving at all | No |

**Look-alike: lead-time bias.** Both can flatter screening, and both can act at once.

| Question | Lead-time bias | Length-time bias |
| --- | --- | --- |
| What is distorted? | When the clock starts | Which cases are in the group |
| Needs speeds to vary? | No | Yes |
| Changes survival measured from diagnosis? | Yes | Yes |
| Changes the share who *eventually* die in each found group? | No | Yes |

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Equal numbers of slow and fast cases arise. Why does periodic screening find more slow ones? What else must be true for the screen-found group to have better outcomes?

> [!check]- Answer & Why  
> Slow cases stay in the detectable window longer, so a screening date is more likely to fall inside it. For outcomes to differ for this reason, slower disease must also have a better outlook. Unequal catching changes the *mix*, and the link between speed and outlook turns that mix into a difference in results.

> [!question] 2. Discrimination  
> Which explanation fits each finding best: lead-time bias, length-time bias, or possible real benefit?
>
> - **A.** Screened patients survive longer from diagnosis, but die at the same ages they would have anyway.
> - **B.** A smaller share of screen-found than symptom-found patients ever die of the disease. Matching towns with and without screening have the same share of all cases dying of it.
> - **C.** In well-matched towns, a clearly smaller share of all cases die of the disease in the screened town.

> [!check]- Answer & Why
>
> - **A: lead time.** The clock started earlier, but the end did not move.
> - **B: length-time.** The found groups differ, while the whole-town result shows no gain.
> - **C: possible real benefit.** Both towns count all cases, so sorting by how a case was found cannot produce the difference. You would still ask whether the towns truly match and whether luck could explain the gap.

> [!question] 3. Novel transfer  
> A clinic that sells a yearly scan advertises: "Of patients whose disease our scan found, 90 in 100 were alive 10 years after diagnosis. Of those who came in with symptoms, only 50 in 100 were. Our scan cuts your risk of death by 80%!"
>
> Judge the claim.

> [!check]- Answer & Why  
> The arithmetic compares a 10-in-100 risk of death with a 50-in-100 risk, which is 80% lower in relative terms. It does **not** show that *your* risk would fall by 80%, or at all.
>
> - **Lead time:** the 10-year clock starts earlier for scan-found patients.
> - **Length-time:** the scan preferentially finds slow cases, which may have had a better outlook anyway.
>
> Ask for deaths from this disease over the same calendar period among *everyone offered* the scan and a matching group not offered it. Note the incentive too: the seller gains from the flattering comparison, and a buyer cannot tell from it what the scan would do for them.

> [!question] 4. Spiral link  
> A colleague says, "The study had 800,000 patients, not 800. A gap that big can't be a fluke, so screening works." What is right and what is wrong here?

> [!check]- Answer & Why  
> **Right:** large groups wobble less by luck, so the gap is unlikely to be a chance accident.
>
> **Wrong:** a real gap between *found groups* is not a real effect of *screening*. With more patients, the town's figures would settle near 29% and 67%, which are the tilted values. More data shrinks random wobble. It does not remove lead-time or length-time bias.

### Retention Anchors

**Primitives**

- **Detectable window:** the test can find the case, but symptoms have not appeared.
- **Variation in disease speed:** some cases move slowly and others fast, giving windows of different lengths.
- **Length-time bias:** periodic checks over-collect slow cases, which can make screen-found patients look better.

**Causal edges**

- Longer window → higher chance that a screen lands inside it.
- Unequal catching → screen-found and symptom-found groups have different mixes.
- Different mix + link between speed and outlook → an outcome gap, even with zero benefit.

**Refuted**

- ✗ "Screen-found and symptom-found cases differ only in timing."
- ✗ "Removing lead time makes them comparable."
- ✗ "Screen-found patients do better, so screening saved them."

**One question to carry:** *Am I comparing everyone offered screening with everyone not offered it, or only cases sorted by how they were found?*
