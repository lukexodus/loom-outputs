## The Line Through the Cloud

### Advance Organizer

**Where you are:** Chapter 9 of 10, on regression headlines. A **regression** is a method that draws a summary line through data.

**What you bring:** You can average a group, say who each dot in a scatterplot is, and tell apart descriptive, predictive and causal claims.

**Problem solved:** Headlines say "Each extra X is **associated with** more Y." By the end, you can sketch the line behind that sentence, work out its number, and say what it does and does not claim.

> [!question] Entry Prediction  
> Remember "Reminder Users Study More!"? A follow-up says: *"Each extra daily reminder is associated with 6 more minutes of study."*
>
> Ana uses 0 reminders. She is about to switch on 4. Which statement does the headline support?
>
> - **A.** Ana will study about 24 more minutes.
> - **B.** Students with 4 reminders average about 24 more minutes than students with none.
> - **C.** Both.
>
> Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **B.** The headline compares *different students* who have different numbers of reminders. A and C describe what happens when *one student changes*, which is a causal claim. The sentence "associated with" does not make that claim.

### Concrete-to-Abstract Model

#### Concrete: fifteen students

Each dot will be **one student**. These are invented teaching data.

| Reminders per day (X) | Minutes studied by each student (Y) | Group average |
| --- | --- | --- |
| 0 | 9, 18, 36 | 21 |
| 1 | 11, 19, 45 | 25 |
| 2 | 17, 27, 52 | 32 |
| 3 | 21, 45, 51 | 39 |
| 4 | 27, 49, 53 | 43 |

The groups overlap a lot. One student with no reminders studies 36 minutes, while one with four reminders studies only 27. Yet the *averages* climb steadily.

#### Representational: averages, then a ruler

First mark the average of each column. Then lay a ruler so that it runs close to those five averages.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 380" role="img" aria-label="Scatterplot of reminders against study minutes with group averages and a fitted line (svg_diagram)">  
<title>A line through the group averages (svg_diagram)</title>  
<rect x="0" y="0" width="560" height="380" fill="`#ffffff`" />  
<text x="280" y="22" text-anchor="middle" font-size="14" fill="`#111111`">Line through group averages (svg_diagram)</text>  
<text x="280" y="40" text-anchor="middle" font-size="12" fill="`#333333`">circle = one student · square = group average</text>  
<line x1="60" y1="320" x2="540" y2="320" stroke="`#333333`" />  
<line x1="60" y1="320" x2="60" y2="50" stroke="`#333333`" />  
<g font-size="12" fill="`#333333`" text-anchor="middle">  
<text x="90" y="340">0</text><text x="195" y="340">1</text><text x="300" y="340">2</text><text x="405" y="340">3</text><text x="510" y="340">4</text>  
<text x="300" y="362">Reminders per day</text>  
<text x="45" y="324">0</text><text x="45" y="234">20</text><text x="45" y="144">40</text><text x="45" y="54">60</text>  
<text x="17" y="185" transform="rotate(-90 17 185)">Minutes studied</text>  
</g>  
<g fill="`#8a8a8a`">  
<circle cx="90" cy="279.5" r="4" /><circle cx="90" cy="239" r="4" /><circle cx="90" cy="158" r="4" />  
<circle cx="195" cy="270.5" r="4" /><circle cx="195" cy="234.5" r="4" /><circle cx="195" cy="117.5" r="4" />  
<circle cx="300" cy="243.5" r="4" /><circle cx="300" cy="198.5" r="4" /><circle cx="300" cy="86" r="4" />  
<circle cx="405" cy="225.5" r="4" /><circle cx="405" cy="117.5" r="4" /><circle cx="405" cy="90.5" r="4" />  
<circle cx="510" cy="198.5" r="4" /><circle cx="510" cy="99.5" r="4" /><circle cx="510" cy="81.5" r="4" />  
</g>  
<line x1="90" y1="230" x2="510" y2="122" stroke="`#1f5fbf`" stroke-width="3" />  
<g fill="`#111111`">  
<rect x="85" y="220.5" width="10" height="10" /><rect x="190" y="202.5" width="10" height="10" /><rect x="295" y="171" width="10" height="10" /><rect x="400" y="139.5" width="10" height="10" /><rect x="505" y="121.5" width="10" height="10" />  
</g>  
<path d="M 247.5 189.5 L 457.5 189.5 L 457.5 135.5" fill="none" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="6 4" />  
<g font-size="12" fill="`#c0392b`">  
<text x="352" y="207" text-anchor="middle">run = 2 reminders</text>  
<text x="464" y="168">rise = 12</text>  
</g>  
</svg>

#### Abstract: three ideas

**1. Fitted line.** This is the ruler line, "fitted" to the data. Read it as a **smoothed average of Y at each X**. Small groups have jumpy averages, and the line irons out the jumps. When group sizes differ, bigger groups get more say.

A spreadsheet uses a precise rule to pick its line. For these dots its steepness is 5.8, so our ruler line is close.

**2. Slope.** The slope is the line's steepness. Pick two points **on the line**, then divide the change in height (**rise**) by the change sideways (**run**):

$$
\text{slope}=\frac{\text{rise}}{\text{run}}=\frac{41-29}{3.5-1.5}=\frac{12}{2}=6 \text{ minutes per reminder}
$$

The whole line is: estimated average minutes $= 20 + 6 \times$ reminders. The 20 is the line's height at zero reminders.

**3. "Associated with."** This means the average of Y differs between people who have different values of X.

> **Invariant:** A slope says, "People who differ by 1 in X differ by about this much in Y, on average."

| Claim kind | What this line offers |
| --- | --- |
| Descriptive: what do we see? | Yes. It summarizes these students. |
| Predictive: what would I guess for a similar student? | A rough guess, with wide spread around it. |
| Causal: what would changing X do? | The line alone cannot say. |

#### What the line cannot see

The data show who *had* reminders. They do not show why. Motivated students might switch on more reminders **and** study more anyway.

```mermaid
flowchart TD
    M["Motivation (not recorded)"] --> R["Reminders switched on"]
    M --> S["Minutes studied"]
    R -. "effect unknown" .-> S
```

Motivation is a **confounder**: a common cause of both X and Y. The same upward line can appear whether the dotted arrow helps, hurts or is absent.

### Worked → Faded Practice + Misconception Repair

#### Worked example

**Headline:** "Each weekly gym visit is associated with fewer sick days."

| Gym visits per week | People | Average sick days per year |
| --- | --- | --- |
| 0 | 200 | 10 |
| 1 | 150 | 8 |
| 2 | 100 | 7 |
| 3 | 50 | 6 |
| 4 | 6 | 6 |

**Step 1: Name the dot.** One dot is one person. *Why:* the slope will compare people.

**Step 2: Read the averages and group sizes.** Sick days mostly fall as visits rise. *Why sizes matter:* the last average comes from only 6 people, so it can swing widely by luck.

**Step 3: Lay the ruler.** A reasonable line runs from $(0, 10)$ to $(4, 4)$. *Why it misses the last average:* the larger groups deserve more say.

**Step 4: Compute rise over run.**

$$
\frac{4-10}{4-0}=\frac{-6}{4}=-1.5
$$

*Why the minus sign:* the line goes down.

**Step 5: Translate.** "People who go one more time per week have, on average, about 1.5 fewer sick days a year." *Why this wording:* it compares people and promises nothing to any one person.

**Step 6: Name a rival.** Underlying health could affect both gym visits and sick days. This is healthy-user bias, so the causal claim is not established.

#### Faded practice

A study of adults records evening phone use (hours) and sleep (hours). Its fitted line passes through $(1, 8.0)$ and $(5, 6.4)$. Each dot is one adult.

> [!question] Your turn
>
> 1. Compute the slope. Give it in minutes of sleep per extra hour of phone use.
> 2. Write one correct "associated with" sentence.
> 3. Judge this rewrite: "Put your phone down one hour earlier and you'll gain 24 minutes of sleep."

> [!check]- Answer & Why
>
> 1. $\frac{6.4-8.0}{5-1}=\frac{-1.6}{4}=-0.4$ hours, which is $-0.4 \times 60 = -24$ minutes. It is negative because the line falls.
> 2. "Adults who use their phones one hour longer in the evening sleep about 24 minutes less, on average."
> 3. Not supported by the line. It turns a comparison between adults into a change within one adult. Stress, for example, could lead to both more phone use and less sleep.

#### Misconception repair: "The slope tells me what will happen if I change my X"

**Why it tempts:** "Each extra reminder" sounds like adding a reminder to one person.

**Why it is wrong:** The slope compares different people. To see it break, imagine a world with 100 students at each reminder level. Suppose motivation is the only common cause.

| Reminders | Low-motivation average | High-motivation average | Share highly motivated | Everyone's average |
| --- | --- | --- | --- | --- |
| 1 | 18 | 50 | 25% | **26** |
| 2 | 16 | 48 | 50% | **32** |
| 3 | 14 | 46 | 75% | **38** |

For the first row, the overall average is $0.75 \times 18 + 0.25 \times 50 = 26$.

- **Pooled together:** each extra reminder goes with **6 more** minutes.
- **Within either motivation group:** each extra reminder goes with **2 fewer** minutes.

This is Simpson's paradox. In this world, adding reminders *lowers* study time, even though the overall line rises. The overall line is still a correct description. The mistake is reading it as an instruction.

Even a true average effect would not tell you Ana's own effect, because we never see her both with and without the change.

#### Two false rescues

**"The study had 150,000 students."** More students make the line wiggle less from sample to sample. They do not remove the motivation confounder. You can get a very precise estimate of a misleading comparison.

**"The slope had p < 0.05."** This means that if nothing were going on, a slope at least this steep would appear in under 5% of shuffles. It does not give the chance that the claim is true, and it does not show cause.

#### When can a slope support a causal claim?

The design of the study decides this. The arithmetic of the line is the same each time.

| How students got their reminders | What the slope can support | Limits |
| --- | --- | --- |
| They chose | A comparison of different students | Confounding can inflate, mask or flip it |
| Random assignment | The average effect of being *assigned* more reminders | Applies to similar students and the amounts tested; dropout or spillover can damage it |
| Natural experiment, such as an outside default that is "as-if random" | An effect for those whose reminders the default moved | Needs the as-if-random and one-door conditions to be believable |

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In your own words: how can an upward line appear when reminders do nothing at all?

> [!check]- Answer & Why  
> Motivation raises both the number of reminders chosen and the minutes studied. So the high-reminder groups contain more motivated students. Their averages are higher because of *who is in them*, and no arrow from reminders to studying is needed.

> [!question] 2. New headline  
> Across 50 towns, X is km of bike lane per 10,000 residents and Y is the percentage of residents who cycle to work. The fitted line passes through $(2, 5\%)$ and $(10, 9\%)$.
>
> A headline says: "Build 4 more km per 10,000 residents and 2% more of your neighbors will cycle."
>
> Find the slope, say who each dot is, rewrite the headline, and name one rival explanation.

> [!check]- Answer & Why  
> **Slope:** $\frac{9-5}{10-2}=0.5$ percentage points per extra km per 10,000 residents.
>
> **Dot:** one town, not one person.
>
> **Rewrite:** "Towns with 4 more km of lane per 10,000 residents have cycling shares about 2 *percentage points* higher, on average."
>
> **Rival:** flat ground could make lanes easier to build and cycling easier to do. The line compares towns, so it does not show what building lanes would do in your town.
>
> **Wording:** "2% more" is unclear, because it could mean a relative change. The line gives a percentage-point difference.

### Retention Anchors

**Core ideas**

- **Fitted line:** a smoothed average of Y at each X.
- **Slope:** rise divided by run, using points on the line, with units.
- **Associated with:** people who differ in X differ in average Y.

**Causal edges**

- X → Y is *one possible* reason for a slope.
- X ← confounder → Y can also produce, hide or reverse it.

**Boundaries**

- A slope about groups of people is not a forecast for one person's change.
- A bigger sample reduces noise, not bias.
- A small p-value is not proof of truth or cause.
- Causal support comes from how X was set, and it keeps the limits of that design.

**One sentence to carry:** *Read a slope as "people who differ," then ask what else differs between them.*

**Next:** what a headline means when it says it "controlled for age."
