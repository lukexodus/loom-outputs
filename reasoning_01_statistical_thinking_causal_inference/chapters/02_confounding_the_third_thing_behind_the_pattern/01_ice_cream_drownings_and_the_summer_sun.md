## Ice Cream, Drownings, and the Summer Sun

### Advance Organizer

In **Breakfast and Grades**, one link between two things had several rival stories: cause, reverse causation, common cause, coincidence, and filtered data. This unit zooms in on the **common cause**.

The problem it solves is this: a study shows that X and Y move together, and a headline says X causes Y. You need to check whether a third thing is producing the pattern.

All numbers in this unit are made up, so the arithmetic stays easy.

> [!question] Entry Prediction  
> A coastal report says: **"Days with high ice-cream sales had drownings nearly twice as often as days with low sales."**
>
> Suppose you compare *only days of similar temperature*. Will the gap between high-sales and low-sales days **grow**, **stay the same**, or **largely disappear**? Commit to one, and say why.

> [!check]- Answer & Why  
> **It largely disappears.** Hot weather sells ice cream and also sends more people into the water. Once the days being compared are about equally hot, high ice-cream sales no longer signal "this was a hotter day," and that signal was what linked sales to drownings.

---

### Intuition to Formalism (Concreteness Fading)

#### 1. The concrete scene

Picture one beach on a scorching afternoon. There is a **blazing sun**, a **long ice-cream queue**, and **crowded water** with a lifeguard watching closely. Before reading on, ask what is filling both the queue and the water.

<!-- tapestry-visual:start id=ch02.it01.v1 -->
![A sunny, very hot beach with a long line at an ice-cream cart on the left and many swimmers in the sea on the right, under a large blazing sun, with a lifeguard watching.](Attachments/ch02_it01_v1.jpg)
*One hot afternoon: what is filling both the queue and the water?*
<!-- tapestry-visual:end id=ch02.it01.v1 -->

The sun is doing two separate jobs. Heat makes people buy ice cream, and heat makes people swim. More swimmers means more chances for someone to get into trouble.

#### 2. Worked example: the numbers

**Step 1. Name the pieces.** The unit of observation is **one day**. The suspected cause (X) is high ice-cream sales. The outcome (Y) is whether at least one drowning happened that day. We have 200 days.

*Why:* you cannot judge a causal claim until you know what is being compared.

**Step 2. Compare all days together.**

| All 200 days | Days | Days with a drowning | Share |
| --- | --- | --- | --- |
| High sales | 100 | 27 | 27% |
| Low sales | 100 | 14 | 14% |

The gap is 13 percentage points, and the high-sales share is about 1.9 times the low-sales share.

*Why:* this is the headline's comparison, and the arithmetic is correct.

**Step 3. Run the stand-in test: would these two groups have matched anyway?**

|  | Hot days | Cool days | Share that were hot |
| --- | --- | --- | --- |
| High sales (100 days) | 80 | 20 | 80% |
| Low sales (100 days) | 20 | 80 | 20% |

*Why:* they would not have matched. The high-sales group is mostly hot days, so low-sales days are a poor stand-in for them.

**Step 4. Check that heat matters to drowning apart from sales.** Look only at low-sales days. Hot ones had a drowning on 6 of 20 (30%). Cool ones had a drowning on 8 of 80 (10%).

*Why:* ice-cream sales were low in both, yet heat still came with three times the drowning share.

**Step 5. Compare only days of similar temperature.**

| Temperature | High sales | Low sales | Gap |
| --- | --- | --- | --- |
| Hot days | 25 of 80 (about 31%) | 6 of 20 (30%) | about 1 point |
| Cool days | 2 of 20 (10%) | 8 of 80 (10%) | 0 points |

*Why:* now both sides of each comparison had similar weather. The 13-point gap has shrunk to about 1 point or nothing. With only 20 days in one group, a single extra drowning day would move its share by 5 points, so a 1-point gap is easily luck.

**Step 6. Judge.** "Ice-cream sales cause drownings" is not supported. Temperature accounts for nearly all of the gap.

#### 3. The sketch

```mermaid
flowchart TD
    Z["Hot weather"] --> X["Ice-cream sales"]
    Z --> Y["Drownings"]
```

There is no arrow from sales to drownings. A missing arrow is an assumption: here it says that changing sales alone would not shift drownings. The table in Step 5 supports that assumption but cannot prove it.

#### 4. The abstract rule

Three names for what you just saw:

- A **fork** is the shape `X ← Z → Y`: one cause with two effects.
- A **confounder** is the Z in that fork when you are asking whether X causes Y. It helps decide which units get X, and it also pushes on Y by its own route.
- A **spurious association** is a link that really appears in the data but does not come from X acting on Y.

> **Invariant:** to call Z a confounder, answer **yes to both** questions.
>
> 1. Does Z help decide who or what gets X?
> 2. Does Z push Y by a route of its own?

---

### First-Principles Mechanism & Misconceptions

#### Why a fork creates a link

When you learn that ice-cream sales were high, you learn something about the weather: it was probably hot. Hot days carry more drownings. So sales give you information about drownings without doing anything to them.

This is the difference between observing and intervening. **Observing** high sales tells you it is likely hot. **Intervening**, for example by handing out free ice cream on a cool day, does not warm the air. Under our diagram, drownings would not change.

The link is therefore still useful for a **predictive claim** (a busy ice-cream cart can warn of a risky day) and useless for this **causal claim** (closing the cart would save swimmers).

#### Predict → Refute → Repair

> [!question] Predict  
> Strong sea currents raise the chance of drowning. In the 200 days, 20 of the 100 high-sales days and 20 of the 100 low-sales days had strong currents. Is current a confounder of "ice-cream sales → drownings"?

> [!check]- Answer & Why  
> **No.** Current pushes on drownings (question 2 is yes), but it does not help decide sales (question 1 is no). Both sales groups got the same 20% dose of strong current, so current cannot be what makes one group's drowning share higher than the other's.

**The tempting wrong idea:** "Any extra variable is a confounder."

**The repair:** a confounder needs **both** connections. In the sketch below, only hot weather reaches both sales and drownings.

```mermaid
flowchart TD
    C["Two-for-one coupon"] --> X["Ice-cream sales"]
    Z["Hot weather"] --> X
    Z --> Y["Drownings"]
    W["Strong current"] --> Y
```

The coupon changes sales only. The current changes drownings only. Neither forms a fork between the two.

#### Three more traps

| Trap | Why it fails |
| --- | --- |
| "They move together, so one causes the other." | A fork produces the same pattern with no arrow between X and Y. |
| "Collect far more days and the problem goes away." | With 100 times as many days in the same mix, you would get 2,700 of 10,000 against 1,400 of 10,000. That is still 27% against 14%. More data steadies the wrong comparison. |
| "It passed p < 0.05, so the claim is true." | This research stamp roughly means a gap that big would be unusual if only luck were at work. It addresses coincidence. It does not tell you whether a fork made the gap. |

#### Boundary conditions

- **A fork does not rule out a real effect.** X can affect Y while Z affects both. Finding a confounder means the raw gap cannot be trusted as the effect of X.
- **Randomized experiments**, where a coin flip decides who gets X, cut the arrows from things like weather into X. In a small experiment, luck can still leave the groups uneven.
- **Natural experiments** use an outside accident that sets X, such as a broken freezer stopping sales. This works only if the accident is unrelated to Z. If freezers break more often in heat, weather is still mixed in.
- **Regression headlines** often say a study "controlled for" something, meaning a formula tried to compare like with like. Check that your suspected confounder is actually on the list.

---

### Contrasting Cases

#### Faded example: you finish it

A study of 200 children finds that **those with bigger shoes pass a reading test more often**. There are 100 six-year-olds and 100 ten-year-olds.

| Age | Big shoes: passed | Small shoes: passed |
| --- | --- | --- |
| Six | 6 of 20 | 24 of 80 |
| Ten | 65 of 80 | 16 of 20 |
| **All** | **71 of 100** | **40 of 100** |

> [!question] Fill the three gaps
>
> 1. The gap across all children is ___ percentage points.
> 2. The gaps among six-year-olds and among ten-year-olds are ___ and ___.
> 3. The fork is ___ ← ___ → ___.

> [!check]- Answer & Why
>
> 1. $71 - 40 = 31$ points.
> 2. Six: 30% against 30%, so **0 points**. Ten: about 81% against 80%, so **about 1 point**.
> 3. **Shoe size ← Age → Reading success.** Older children have bigger feet and have had more reading practice. Comparing children of the same age removes nearly all of the link, so buying bigger shoes is no reading plan.

#### Side by side

An **A/B test** is an experiment where a computer randomly picks which version each user sees.

| Case | X → Y being claimed | Third thing | Decides X? | Pushes Y itself? | Verdict |
| --- | --- | --- | --- | --- | --- |
| Fires | More fire trucks → more damage | Size of the fire | Yes | Yes | **Confounder** |
| Children | Bigger shoes → better reading | Age | Yes | Yes | **Confounder** |
| A/B test of two checkout pages | New page → more spending | Shopper's income | No, the computer picks at random | Yes | **Not a confounder** by design |
| Ice cream | Sales → drownings | Coupon | Yes | No | **Not a confounder** |

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking up, explain how hot weather can link two things that do not affect each other.

> [!check]- Answer & Why  
> Heat raises both ice-cream sales and swimming. A high-sales day is therefore more likely to be a hot day, and hot days have more drownings. The link comes from the shared driver (a fork), so changing sales alone would leave the weather, and the swimming, as they were.

> [!question] 2. Discrimination  
> Headline: **"Neighbourhoods with more streetlamps file more noise complaints."** Which of these is a confounder?
>
> - A. Number of residents, which affects how many lamps are installed and how many people can complain
> - B. Thickness of house walls, which affects complaints and is spread evenly across lamp levels
> - C. A supplier's discount, which affects how many lamps are bought and has no other link to noise

> [!check]- Answer & Why  
> **Only A.** It helps decide X and separately pushes Y. B touches only the outcome. C touches only the suspected cause. Neither B nor C forms a fork.

> [!question] 3. Novel transfer  
> A delivery company reports that shifts with its **new large bag** average 19.2 deliveries, against 13.6 with the small bag. Dispatchers mostly give large bags to downtown shifts.
>
| Zone | Large bag | Small bag |
| --- | --- | --- |
| Downtown | 80 shifts, average 21 | 20 shifts, average 20 |
| Suburbs | 20 shifts, average 12 | 80 shifts, average 12 |
>
> Should the company believe that the large bag adds about 5.6 deliveries per shift? Explain with a fork.

> [!check]- Answer & Why  
> **No.** The fork is **large bag ← zone → deliveries**. Zone decides who gets the bag, and downtown shifts complete more deliveries with either bag. Comparing within the same zone, the gap is only 1 delivery downtown and 0 in the suburbs. The 5.6 gap mostly reflects where the large bags were sent. These figures alone cannot say whether the leftover 1 is a real benefit or luck.

> [!question] 4. Spiral link: Breakfast and Grades  
> Students who eat breakfast get higher grades. Propose one possible confounder, then say what comparison would test your story and what result would count against it.

> [!check]- Answer & Why  
> One possibility: **a steady home routine** makes breakfast more likely and also supports sleep and study, which raise grades. Compare breakfast eaters and skippers among students with similarly steady routines. If the grade gap stays about as large, this confounder does not explain it. If it largely disappears, the fork is a strong rival to "breakfast raises grades." A surviving gap would still not prove breakfast works, since reverse causation or another common cause could remain.

---

### Retention Anchors

**Primitives**

- **Fork:** `X ← Z → Y`
- **Confounder:** decides X **and** separately pushes Y
- **Spurious association:** a real pattern in the data that does not come from X acting on Y

**Causal edges**

- Hot weather → ice-cream sales
- Hot weather → drownings
- Ice-cream sales → drownings: **no arrow** (an assumption the comparison supports)

**Refuted misconceptions**

- Moving together does not establish cause.
- Not every extra variable is a confounder.
- More data does not repair an unfair comparison.
- Passing a luck check does not show that a causal claim is true.

**One question to carry into any headline:** *What could have helped put these units in their groups and also changed their outcome?*
