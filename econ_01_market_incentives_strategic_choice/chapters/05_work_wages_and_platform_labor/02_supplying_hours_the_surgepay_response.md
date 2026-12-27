## Supplying Hours: The Surge-Pay Response

> **[Inference] This label covers the whole unit.** The riders and numbers are invented teaching examples, and predictions about them are reasoning from a simplified economic model. They are not observed facts. Research findings are cited separately.

### Advance Organizer

So far you have used prices to predict how buyers and sellers respond. This chapter turns to a price that people receive for their own time: **pay for work**.

The problem to solve: **a delivery app raises pay at busy times. Will it get more hours of work?**

Two words first:

- **Rider:** here, a person who drives a motorcycle for the app. The person ordering is the *customer*.
- **Surge pay:** a temporary raise in pay when orders are unusually high.

You also need two earlier tools:

- **Opportunity cost** (*What One More Shift Really Costs*): the cost of an hour of work is the value of the best thing you give up to work it.
- **Deciding at the margin** (*One More Trip*): take one more hour only while its benefit covers its cost.

We need these first because every choice below is one of them applied to an hour of a rider's evening.

> [!question] Entry Prediction  
> Surge lifts take-home pay from $10 to $15 per hour. Ten riders are already working and had each planned 4 hours. Will every one of them now work at least 4 hours?

> [!check]- Answer & Why  
> **Not necessarily.** Higher pay makes each hour more rewarding, but it also lets a rider collect the same money sooner. Some may work longer and others may stop earlier. The rest of the unit shows what decides it.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Two different questions

**Whether to work** asks: *do I log in at all tonight?*

**How many hours** asks: *I am working, so when do I stop?*

Start with the first. Ana is at home. The smallest hourly pay that would get her out tonight (her **willingness to accept**) is $12.

| Take-home pay per hour | Is it at least $12? | Ana's choice |
| --- | --- | --- |
| $10 (normal) | No | Stays home |
| $15 (surge) | Yes | Logs in |

Ana earned nothing from the app at the normal rate, so the surge does not make her any richer while she stays home. It only makes going out more attractive. In this model, a raise can draw a non-worker in, but it cannot push her further out.

> [!question] Checkpoint 1  
> Cara's minimum is $18 and Dev's is $11. Pay goes from $10 to $15. Who newly logs in?

> [!check]- Answer & Why  
> **Only Dev.** $15 covers his $11 but not Cara's $18. A surge changes the choice of people whose minimum lies between the old pay and the new pay.

#### Step 2: How many hours, one force at a time

Ben is already working. For each hour of the evening he has a **minimum acceptable pay**. This is his marginal cost of that hour: what the free time is worth to him. It rises as he gets tired and less of the evening is left.

| Hour of the shift | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Ben's minimum for that hour | $5 | $6 | $7 | $9 | $11 | $14 |

At $10 he works hours 1 to 4 and stops, because hour 5 needs $11. He earns $40.

Now raise pay to $15 and **pretend his minimums stay the same**. All six hours pass the test, so he works 6.

This force is the **substitution effect**. Skipping an hour of work used to cost him $10 and now costs $15. Free time has become more expensive, so he takes less of it and works more.

#### Step 3: The second force

The pretence in Step 2 leaves something out. Ben is now **better off**: the hours he had already planned pay $60 instead of $40.

When people have more money, an extra dollar often matters less to them, and they may want more free time. Ben's minimums go **up**.

This force is the **income effect**: the change in hours that comes from being better off. Here we assume that having more money never makes free time *less* appealing.

Suppose Ben needs $45 tonight for a bill. Once that is within reach, extra money matters much less to him.

| Hour of the shift | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Old minimum | $5 | $6 | $7 | $9 | $11 | $14 |
| Minimum once he is better off | $6 | $8 | $12 | $17 | $22 | $28 |

At $15 he now works **3 hours**, earns $45, and logs off. Pay rose and his hours fell from 4 to 3.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 300" role="img" aria-label="Ben's minimum pay per hour compared with normal and surge pay (svg_diagram)" font-family="sans-serif" font-size="12">  
<title>Ben's stopping points (svg_diagram)</title>  
<path d="M60 20 V250 H420" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M60 170 H420" fill="none" stroke="currentColor" stroke-dasharray="3 3" />  
<path d="M60 130 H420" fill="none" stroke="currentColor" stroke-dasharray="8 4" />  
<path d="M60 210 H120 V202 H180 V194 H240 V178 H300 V162 H360 V138 H420" fill="none" stroke="`#2b7bba`" stroke-width="3" />  
<path d="M60 202 H120 V186 H180 V154 H240 V114 H300 V74 H360 V26 H420" fill="none" stroke="`#d9772b`" stroke-width="3" />  
<g fill="currentColor">  
<text x="428" y="174">normal pay 10</text>  
<text x="428" y="134">surge pay 15</text>  
<text x="428" y="142" dy="12">old minimum (blue)</text>  
<text x="428" y="30">better-off minimum</text>  
<text x="428" y="45">(orange)</text>  
<text x="85" y="266">1</text><text x="145" y="266">2</text><text x="205" y="266">3</text><text x="265" y="266">4</text><text x="325" y="266">5</text><text x="385" y="266">6</text>  
<text x="190" y="288">Hour of the shift</text>  
<text x="8" y="14">Dollars per hour</text>  
<text x="38" y="174">10</text><text x="38" y="134">15</text>  
</g>  
</svg>

Read it left to right. Ben keeps working while his solid "minimum" step is **below** the dashed pay line.

> [!question] Checkpoint 2  
> Carla has Ben's old minimums. She is saving for something large, so extra money still matters to her. With surge her minimums become $5, $7, $9, $11, $13, $16. How many hours does she work at $15, and which force is stronger for her?

> [!check]- Answer & Why  
> **5 hours.** Hour 5 needs $13, which $15 covers. Hour 6 needs $16, which it does not. Compared with her 4 hours at $10, hours rose, so her **substitution effect is stronger** than her income effect. Both forces are present: without the income effect she would have worked 6.

#### Step 4: The general rule

```mermaid
flowchart TD
    S["Surge: pay per hour rises"] --> Q{"Working at the old pay?"}
    Q -->|No| A["New pay may clear the person's minimum"]
    A --> J["Some new riders join"]
    Q -->|Yes| SUB["Substitution effect: an hour off costs more"]
    Q -->|Yes| INC["Income effect: planned hours now pay more"]
    SUB --> UP["Push toward MORE hours"]
    INC --> DOWN["Push toward FEWER hours"]
    UP --> N{"Which push is stronger?"}
    DOWN --> N
    N --> R["Rider works longer, the same, or logs off earlier"]
```

The invariant, meaning the part that holds across these cases:

- **Joining:** higher pay draws some people in.
- **Hours of those already working:** substitution pushes up, income pushes down, and the **net** result can go either way.

You observe only the net change in hours. The two forces are a way to explain it.

### First-Principles Mechanism & Misconceptions

#### Why one price pushes two ways

For a shopper, pay for work is income. For the rider choosing hours, it is also the **price of free time**. Raising it makes free time costlier *and* gives the rider more money with which to afford it.

#### Misconception: "A higher wage always makes each worker supply more hours"

**Predict:** if that were true, Ben would work at least 4 hours at $15.

**Refute:** he works 3. He has $45 instead of $40, plus an extra hour free. Stopping earlier is a sensible choice given what he values.

**Repair:** "Higher pay raises the reward for the next hour, but also makes the worker better off. Hours rise only if the first force outweighs the second."

The opposite slogan, "surge makes riders quit early," is also wrong. Carla works longer.

#### The second-order effect: total hours

Count **rider-hours** (riders multiplied by hours each). Normally, 10 riders × 4 hours = 40.

| Response to surge | Change | Rider-hours |
| --- | --- | --- |
| Starting point |  | 40 |
| 5 new riders join for 3 hours each | +15 | 55 |
| 4 riders like Ben drop from 4 to 3 | −4 | 51 |
| 6 riders like Carla rise from 4 to 5 | +6 | **57** |

The first-order effect you might notice is new riders arriving. The ledger also tracks what current riders do.

> [!question] Faded Example  
> No new riders are available. Of the 10, 8 behave like Ben and 2 like Carla. Find total rider-hours. Then find how many new 3-hour riders would be needed just to get back to 40.

> [!check]- Answer & Why  
> $40 - 8 + 2 = 34$ rider-hours. The gap is 6, so **2 new riders** are needed. In this case surge pay *reduces* hours unless enough newcomers join. The total depends on who is on the road and who is waiting at home.

#### Boundary conditions and real evidence

Standard theory expects the income effect to be **weak** when a raise is brief and small compared with a person's overall money. It can matter more when someone is focused on covering a specific need today, as Ben was.

Real studies do not all agree:

- Using Uber data, Chen and Sheldon report that drivers lengthened their sessions when surge raised earnings, and did not behave as though they were stopping at an earnings goal. [anderson.ucla.edu](https://www.anderson.ucla.edu/faculty/keith.chen/papers/SurgeAndFlexibleWork_WorkingPaper.pdf)
- Their paper contrasts this with earlier taxi research suggesting drivers cut back on unexpectedly good days. [anderson.ucla.edu](https://www.anderson.ucla.edu/faculty/keith.chen/papers/SurgeAndFlexibleWork_WorkingPaper.pdf)
- Farber has argued that such goal-based findings mostly reflect a statistical problem in how hours and pay were measured. [nber](https://www.nber.org/system/files/working_papers/w30883/w30883.pdf)
- Another ride-hailing study reports both longer hours at higher pay and signs of earnings goals. [wharton.upenn.edu](https://mackinstitute.wharton.upenn.edu/wp-content/uploads/2020/11/FP0438_WP_2019Oct.pdf)

So treat early log-off as a **possibility to check**, not a sure result of surge pay.

### Contrasting Cases

Ben normally works 4 hours at $10. Compare these changes.

| Change | Reward for hour 5 | Richer at 4 hours? | Forces | Predicted hours |
| --- | --- | --- | --- | --- |
| **A.** $15 for every hour | Up | Yes | Both | Up, same, or down |
| **B.** $15 only for hours after the 4th | Up | No | No income effect on the first 4 hours | 4 or more |
| **C.** $20 cash gift, still $10 per hour | Unchanged | Yes | Income only | 4 or fewer |
| **Non-example:** a friend's party tonight | Unchanged | No | Neither: pay did not change | Likely fewer |

In B, Ben's choice of 4 hours earns the same as before, and only the extra hours became more attractive. With his original minimums, hour 5 ($11) and hour 6 ($14) are both worth $15. Once he passes hour 4, the extra earnings can raise his later minimums, which may limit how far he goes.

In the party case, Ben's **minimums** rise for a reason unrelated to pay. Fewer hours alone does not show that an income effect happened.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Explain, without numbers, why a raise can lead a current rider to work fewer hours.

> [!check]- Answer & Why  
> The raise makes each hour off more expensive (substitution effect, toward more work). It also makes the rider better off on hours already planned, which can raise the value placed on free time relative to extra money (income effect, toward less work). Hours fall if the second force is stronger.

> [!question] 2. Discrimination  
> Which force does each statement describe? (i) "Stopping now would mean giving up more than usual." (ii) "I have enough for today, so I'd rather rest."

> [!check]- Answer & Why  
> (i) is the **substitution effect**: it is about what the *next* hour pays, its opportunity cost. (ii) is the **income effect**: it is about how well off the rider already is.

> [!question] 3. Novel transfer  
> A city adds a $2 fee for every hour a rider works, so take-home pay falls from $10 to $8. Predict both the joining and the hours responses.

> [!check]- Answer & Why  
> **Whether to work:** riders whose minimum for working at all is between $8 and $10 may stop logging in, and the lower pay draws nobody new.  
> **Hours for those who stay:** substitution pushes hours **down**, because an hour off now costs only $8. The income effect pushes hours **up**, because the rider is poorer and money may matter more. The net change in each stayer's hours can go either way. Both forces reverse direction compared with a raise.

> [!question] 4. Spiral link: opportunity cost and the margin  
> Eli can tutor tonight for $14 per hour. Otherwise he would rest, and resting is worth less to him than tutoring. The app pays $10, then surges to $15. Both jobs take the same hour and are otherwise equally pleasant. What does he do for that hour, and what is his gain from the switch?

> [!check]- Answer & Why  
> At $10 he tutors. At $15 he rides, because the best thing given up is $14 of tutoring. His gain over tutoring is **$1**, not $15. Marginal reasoning compares the next hour's benefit with its opportunity cost.

### Retention Anchors

**Primitives**

- **Whether to work:** join if pay clears your minimum.
- **How many hours:** continue while pay covers the minimum for the next hour.
- **Substitution effect:** an hour off costs more after a raise, which pushes hours up.
- **Income effect:** being better off can increase the wish for free time, which pushes hours down.

**Causal edges**

- Surge → some non-workers join.
- Surge → current riders face both forces → longer, unchanged, or shorter shifts.
- Total rider-hours = the effect of joiners **plus** the changes by current riders.

**Refuted**

- ✗ "Higher pay always means more hours from each worker."
- ✗ "Surge always sends riders home early."
- ✓ Ask who is deciding *whether*, who is deciding *how long*, and which force is stronger.
