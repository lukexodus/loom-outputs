## How Many Must Be Treated for One to Benefit?

### Advance Organizer

A leaflet at the pharmacy counter says: **"This pill cuts your risk of heart attack in half!"** You might picture 100 people taking it and about 50 of them being saved. This unit shows how to count how many really are.

**Goal:** turn study results into two plain head counts:

- How many people must take a treatment for one of them to be spared the bad event?
- How many must take it for one extra person to be harmed?

**What you already have:**

- A claim like "cuts risk in half" becomes clearer as head counts, such as 20 in 1,000 falling to 10 in 1,000.
- You can compare those counts by dividing (10 is *half* of 20) or by subtracting (*10 fewer* in every 1,000).

**When to use this:** you have the risk of an event **with** and **without** a treatment, counted over the **same period**. A *risk* here means the share of a group that has the event.

> [!question] Entry Prediction  
> A *trial* (a study comparing people who get a treatment with similar people who do not) follows two groups for 5 years. All numbers are invented for practice.
>
> - Dummy pill (*placebo*): 20 of every 1,000 have a heart attack.
> - Real drug: 10 of every 1,000 have a heart attack.
>
> If 100 people take the drug for 5 years, about how many are spared a heart attack *because of it*?
>
> **A.** 50 **B.** 10 **C.** 1

> [!check]- Answer & Why  
> **C, about 1.** The drug spares 10 people in every **1,000**, which is 1 in every 100.
>
> **A** reads "half" as half of all the people taking the pill. It is only half of those who *would have had* a heart attack, and that was just 2 in 100. **B** is the right count for 1,000 people, not 100.

---

### Conceptual Why + Worked Example

#### See the 100 people

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 250" role="img" aria-label="One hundred people treated for five years: 98 have no heart attack either way, 1 has a heart attack despite the drug, and 1 is spared because of the drug">  
<rect x="0" y="0" width="480" height="250" rx="8" fill="`#ffffff`" />  
<text x="16" y="20" font-family="sans-serif" font-size="14" font-weight="bold" fill="`#111111`">100 people treated for 5 years (svg_diagram)</text>  
<g stroke="`#b8bec6`" stroke-width="13" stroke-linecap="round" stroke-dasharray="0 20">  
<line x1="20" y1="40" x2="201" y2="40" /><line x1="20" y1="60" x2="201" y2="60" /><line x1="20" y1="80" x2="201" y2="80" /><line x1="20" y1="100" x2="201" y2="100" /><line x1="20" y1="120" x2="201" y2="120" /><line x1="20" y1="140" x2="201" y2="140" /><line x1="20" y1="160" x2="201" y2="160" /><line x1="20" y1="180" x2="201" y2="180" /><line x1="20" y1="200" x2="201" y2="200" /><line x1="20" y1="220" x2="201" y2="220" />  
</g>  
<circle cx="180" cy="220" r="9" fill="`#ffffff`" /><rect x="173" y="213" width="14" height="14" fill="`#b3261e`" />  
<circle cx="200" cy="220" r="9" fill="`#ffffff`" /><polygon points="200,210 210,220 200,230 190,220" fill="`#146c2e`" />  
<g font-family="sans-serif" font-size="13" fill="`#111111`">  
<circle cx="240" cy="96" r="6.5" fill="`#b8bec6`" /><text x="256" y="101">98: no heart attack either way</text>  
<rect x="233" y="119" width="14" height="14" fill="`#b3261e`" /><text x="256" y="131">1: heart attack despite drug</text>  
<polygon points="240,146 250,156 240,166 230,156" fill="`#146c2e`" /><text x="256" y="161">1: spared because of drug</text>  
</g>  
</svg>

The drug *does* work, yet 99 of these 100 people end up with the same heart attack result with or without it, on average. Nobody can point to which person was the one spared. The counts only tell us how many.

So **"a drug that works prevents the event in most people who take it" is false.** Most people in this group were never going to have the event in those 5 years.

#### Why the arithmetic works

The subtraction gives the share of treated people who are spared:

$$
\frac{20}{1000}-\frac{10}{1000}=\frac{10}{1000}=0.01
$$

This is the **absolute risk reduction (ARR)**. Now ask: how many people, $N$, must be treated to spare **one**?

$$
N \times \text{ARR} = 1 \qquad\text{so}\qquad N=\frac{1}{\text{ARR}}=\frac{1}{0.01}=100
$$

#### Three new terms

| Term | Plain meaning | How to get it |
| --- | --- | --- |
| **Number needed to treat (NNT)** | People treated for one to be spared the event | $1 \div \text{ARR}$ |
| **Number needed to harm (NNH)** | People treated for one *extra* person to be harmed | $1 \div$ extra risk of harm |
| **Time horizon** | The period over which events were counted | Read it from the study |

The extra risk of harm (also called the *absolute risk increase*) is the risk with treatment minus the risk without it.

```mermaid
flowchart TD
    A["Treated and untreated groups,<br/>same period"] --> B["Count the event to be prevented"]
    A --> C["Count the side effect"]
    B --> D["Untreated risk − treated risk = ARR"]
    C --> E["Treated risk − untreated risk = extra risk"]
    D --> F["NNT = 1 ÷ ARR"]
    E --> G["NNH = 1 ÷ extra risk"]
    F --> H["Set side by side<br/>and state the time horizon"]
    G --> H
```

#### Worked example: benefit and harm together

The same invented 5-year trial also counted serious stomach bleeds: **4 per 1,000** on placebo and **9 per 1,000** on the drug.

| Step | Working | Why this step |
| --- | --- | --- |
| 1. Fix the time horizon | 5 years for both outcomes | Counts from different periods cannot be set side by side. |
| 2. Find ARR | $0.020 - 0.010 = 0.010$ | Subtracting keeps track of how many people are affected. |
| 3. Find NNT | $1 \div 0.010 = 100$ | This converts "share spared" into "people treated per one spared." |
| 4. Find extra risk | $0.009 - 0.004 = 0.005$ | Only bleeds *above* the placebo count are put down to the drug. |
| 5. Find NNH | $1 \div 0.005 = 200$ | The same question, asked about harm. |
| 6. Say it in people | Per 1,000 treated for 5 years: **10 heart attacks spared, 5 extra serious bleeds** | Both now use the same group and period. |

The arithmetic does not say whether this trade is worth it. That depends on how bad each event is, and on what the person taking the drug cares about.

**Rounding:** by convention, an NNT is rounded up to the next whole number. An NNH is often rounded down, so that harm is not understated. [training-noproxy.cochrane.org](https://training-noproxy.cochrane.org/handbook/archive/v5.1/chapter_12/12_5_4_0_introductory_text.htm)

---

#### The same drug can have different NNTs

**Change who is treated.** Suppose the drug is tested separately in two groups for 5 years, with each group's counts measured directly (invented numbers).

| Group | Without drug | With drug | Headline | ARR | NNT |
| --- | --- | --- | --- | --- | --- |
| Lower risk | 20 per 1,000 | 10 per 1,000 | "Cuts risk in half" | 0.010 | **100** |
| Higher risk | 200 per 1,000 | 100 per 1,000 | "Cuts risk in half" | 0.100 | **10** |

The headline is identical, but the benefit in people is ten times larger in the higher-risk group. The risk without treatment is the **baseline risk**, and it shapes how many people there are to spare. A "50% lower risk" is therefore not a 50% chance that *you* will benefit.

**Change how long you count.** A real trial compared a cholesterol-lowering drug (atorvastatin) with placebo. As reported in a 2008 review in *CMAJ*, the NNT to prevent a coronary event was 364 at 90 days and 93 at 3.3 years. A coronary event here means something like a heart attack. [cmaj](https://www.cmaj.ca/content/179/6/549)

It is tempting to scale one into the other. The longer period is about 13 times the shorter one, so you might expect $364 \div 13 = 28$. The trial found 93. **Do not stretch or shrink an NNT by multiplying or dividing by time.** Use counts actually observed for the period you care about.

So an NNT is **not a fixed property of a drug**. It belongs to one comparison, in one group, for one event, over one period.

---

### Faded Example

> [!question] Fill the missing steps  
> An invented blood-thinning drug is compared with placebo for **2 years**.
>
| Outcome | Placebo | Drug |
| --- | --- | --- |
| Stroke | 40 per 1,000 | 25 per 1,000 |
| Major bleed | 10 per 1,000 | 18 per 1,000 |
>
> 1. ARR $= 0.040 - 0.025 = 0.015$ *(done for you)*
> 2. NNT $=$ ______
> 3. Extra risk of major bleed $=$ ______
> 4. NNH $=$ ______
> 5. Per 1,000 people treated for ______ : ______ strokes spared, ______ extra major bleeds.

> [!check]- Answer & Why  
> 2. NNT $= 1 \div 0.015 = 66.7$, rounded up to **67**. Rounding down would claim slightly more benefit than was seen.  
> 3. $0.018 - 0.010 =$ **0.008**. The 10 bleeds per 1,000 on placebo happen without the drug, so they are not counted against it.  
> 4. NNH $= 1 \div 0.008 =$ **125**.  
> 5. Over **2 years**: **15** strokes spared, **8** extra major bleeds.
>
> A *smaller* NNT means benefit is more common. A *larger* NNH means harm is rarer.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| The two risks are equal | ARR is 0, and you cannot divide by 0. | Report that no difference was seen. |
| The event is *more* common with treatment | The "benefit" is really a harm. | Calculate an NNH. |
| Few events or small groups | Random variation can move the NNT a lot. | Treat it as a rough estimate. |
| Only a risk ratio or odds ratio is given | Neither one alone tells you how many people are spared. | Find the actual risks. |
| Two NNTs come from different studies | Differences may come from the studies, not the treatments. | Check group, comparison, event and period. |
| Your patient differs from the trial group | Their real benefit may be larger or smaller. | Ask how risk in the trial compares with theirs. |

The small-numbers problem shows up in the atorvastatin example. The plausible range around the 90-day NNT ran from 210 to 1362, so "364" is far less precise than it looks. [cmaj](https://www.cmaj.ca/content/179/6/549)

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: solve without looking back  
> An invented bone drug is compared with placebo for **3 years**.
>
> - Hip fracture: 3.0% on placebo, 2.2% on the drug.
> - Severe heartburn: 5% on placebo, 9% on the drug.
>
> 1. Find the NNT and NNH.
> 2. State both results per 1,000 people.
> 3. A friend says, "The drug works, so it will probably save my hip." Reply in one or two sentences.

> [!check]- Answer & Why
>
> 1. ARR $= 0.030 - 0.022 = 0.008$, so NNT $= 1 \div 0.008 =$ **125 over 3 years**. Extra risk $= 0.09 - 0.05 = 0.04$, so NNH $= 1 \div 0.04 =$ **25 over 3 years**.
> 2. Per 1,000 treated for 3 years: **8 hip fractures spared, 40 extra cases of severe heartburn**.
> 3. "On average, about 1 in 125 people like those in the trial avoids a hip fracture because of it over 3 years. Most would not have broken a hip anyway, and some break one despite the drug."
>
> Heartburn is more frequent here, but a hip fracture is usually far more serious. Counting tells you *how often*, not *how much it matters*.

> [!question] Transfer: a funding proposal  
> A health planner writes: "Balance classes have an NNT of 12. A bone drug has an NNT of 60. Classes are five times as effective, so fund the classes instead."
>
> - The class figure: frail people over 85, preventing **any fall**, over **1 year**.
> - The drug figure: people around 65, preventing **hip fracture**, over **5 years**.
>
> Is the conclusion justified? What would you ask for?

> [!check]- Answer & Why  
> **No.** Three things differ besides the treatment:
>
> - **Group:** frail people over 85 are likely to have a much higher baseline risk of falling.
> - **Event:** a fall is not a hip fracture, and many falls cause no break.
> - **Time horizon:** 1 year is not 5 years, and you cannot simply multiply to match them.
>
> The classes may well be worth funding, but these two numbers cannot show which option is better. Ask for both to be tested in similar people, on the same event, over the same period. Then add each option's harms and costs.

---

### Retention Anchors

**Decision triggers**

- When you hear "cuts risk by X%," ask: *from how many to how many, over how long?*
- When you see an NNT, ask: *in whom, compared with what, for which event, over what period?*
- When you see a benefit, look for the harm over the same period.

**Invariants**

- NNT $= 1 \div$ absolute risk reduction.
- NNH $= 1 \div$ absolute risk increase.
- With risks per 1,000, NNT $= 1000 \div$ (events spared per 1,000).

**Common error traps**

| Trap | Correction |
| --- | --- |
| "Half the risk means half of users benefit." | Half of *those who would have had the event* are spared, as a group average. |
| "The drug works, so most users are protected by it." | Often most users would not have had the event anyway. |
| "This drug's NNT is 100." | Add the group, comparison, event and time horizon. |
| Using $1 \div$ relative risk reduction | Use the **subtracted** difference. |
| Using $1 \div 10$ for "10 per 1,000" | Write the risk as 0.010 first, giving an NNT of 100. |
