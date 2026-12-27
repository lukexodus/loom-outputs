## 'Doubles Your Risk!' Of What?

### Advance Organizer

You are in Chapter 4, *Base Rates: Out of Which Group?* This unit turns a dramatic headline into a count of people.

**What you already have:**

- A positive test can mislead when you ignore the **base rate**, which is how common the thing was to begin with.
- One change can be reported as a **gap** (percentage points) or as a **multiple** (relative change).
- A causal effect compares what happened with what **would have happened otherwise**.

**The problem:** "Doubles your risk!" gives a multiple and hides the starting point. Here, **risk** means the share of a group that gets a particular bad outcome within a stated time.

> [!question] Entry Prediction  
> A headline says a new pill **doubles** the risk of a blood clot. If 7,000 people switch to it, how many **extra** people will get a clot? Assume the pill really causes the increase.
>
> (a) About 7,000 (b) About 3,500 (c) Exactly 1 (d) The headline cannot tell you

> [!check]- Answer & Why  
> **(d).** "Doubles" means "multiply the starting number by 2", and the starting number is missing.
>
> If 1 in 7,000 had a clot before, doubling adds 1 person. If 700 in 7,000 had one before, doubling adds 700. Both deserve the same headline.

---

### Concrete-to-Abstract Model

#### A real case: the 1995 pill warning

In 1995, a UK safety committee warned that newer ("third-generation") contraceptive pills doubled the risk of a type of blood clot. The underlying figures were about 1 clot per 7,000 women on the older pills and 2 per 7,000 on the newer ones, per year. [stat.berkeley.edu](https://www.stat.berkeley.edu/~aldous/157/Papers/health_stats.pdf)[aiha](https://www.aiha.org/blog/frequencies-and-fact-boxes-techniques-in-science-communication?amp)

| How it can be said | Calculation | Result |
| --- | --- | --- |
| Multiple | 2 ÷ 1 | "Risk doubled" (100% higher) |
| Gap | 2 − 1, out of 7,000 | 1 extra woman per 7,000 |

Both rows are true. Many women stopped taking the pill, and an estimated 13,000 additional abortions followed in England and Wales the next year. [stat.berkeley.edu](https://www.stat.berkeley.edu/~aldous/157/Papers/health_stats.pdf)

#### Picture it: same multiple, different crowd

The next picture uses made-up numbers. Each square is one person out of 100.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 310" width="100%" role="img" aria-label="Two grids of 100 people. In the first, a doubled risk adds 1 person. In the second, a doubled risk adds 20 people.">  
<title>Same "doubled" headline, different number of extra people (svg_diagram)</title>  
<rect x="0" y="0" width="480" height="310" rx="8" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="13" fill="`#1a202c`" text-anchor="middle">  
<text x="240" y="20" font-weight="bold">Both "DOUBLED" (svg_diagram)</text>  
<text x="120" y="48">Rare outcome</text>  
<text x="360" y="48">Common outcome</text>  
<text x="120" y="278">1 → 2 per 100: 1 extra</text>  
<text x="360" y="278">20 → 40 per 100: 20 extra</text>  
<text x="240" y="300">Blue: happens without the exposure · Orange: extra</text>  
</g>  
<rect x="20" y="60" width="200" height="200" fill="url(#nntGray)" />  
<rect x="20" y="60" width="20" height="20" fill="url(#nntBlue)" />  
<rect x="40" y="60" width="20" height="20" fill="url(#nntOrange)" />  
<rect x="260" y="60" width="200" height="200" fill="url(#nntGray)" />  
<rect x="260" y="60" width="200" height="40" fill="url(#nntBlue)" />  
<rect x="260" y="100" width="200" height="40" fill="url(#nntOrange)" />  
</svg>

The orange area is what changes people's lives. Its size depends on the multiple **and** on the blue area.

#### Name the parts

- **Baseline risk:** the risk **without** the treatment or exposure, read from the comparison group. It is the base rate of the outcome.
- **Absolute risk change:** risk with it minus risk without it. This is your percentage-point gap, counted here as people per 1,000.
- **Number needed to treat (NNT):** how many people must get the treatment for there to be one fewer bad outcome.

You can derive NNT without memorizing it. Suppose treating 1,000 people prevents 20 bad outcomes. Split the 1,000 into 20 equal teams, one for each prevented outcome. Each team has 50 people, so you treat 50 per outcome prevented.

$$
\text{NNT} = \frac{1000}{\text{fewer cases per 1,000 treated}}
$$

For a harm, the same division uses **extra** cases and is called the **number needed to harm (NNH)**.

**The invariant:** a multiple becomes a count of people only after you attach it to a baseline.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example

*Invented study:* A coin flip decides which adults get a drug. The headline reads **"Drug cuts heart attacks by 25%!"** Without the drug, 80 per 1,000 had a heart attack over 5 years.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Check the causal claim | The researchers assigned the drug | People did not choose it, so their habits did not sort them into groups |
| 2. Find the baseline | 80 per 1,000 | The 25% is 25% **of this** |
| 3. Find the risk with the drug | 25% of 80 is 20, and 80 − 20 = 60 per 1,000 | Turns the multiple into people |
| 4. Subtract | 80 − 60 = **20 fewer per 1,000** (2 percentage points) | This is the absolute risk change |
| 5. Derive NNT | 1,000 ÷ 20 = **50** | One team of 50 per prevented heart attack |

**Full sentence:** "For adults like these, treating 50 people for 5 years means about 1 fewer heart attack."

**Change only the baseline.** Take people whose risk is 8 per 1,000, and *assume* the drug still cuts it by 25%. The risk becomes 6 per 1,000, the gap is 2, and the NNT is 1,000 ÷ 2 = **500**. The headline is identical, but you treat ten times as many people for one benefit.

> [!question] Faded Step A: finish the last two moves  
> A coin flip decides who uses a nasal spray for one winter. Without it, 200 per 1,000 catch a cold. The spray cuts colds by 30%, so **with** it, 140 per 1,000 catch one.
>
> Find the absolute risk change and the NNT.

> [!check]- Answer & Why  
> **Change:** 200 − 140 = **60 fewer per 1,000**. You subtract the two risks because only the difference is people the spray spared.
>
> **NNT:** 1,000 ÷ 60 = 16.7, so about **17**. By convention you round up for a benefit, since you cannot treat part of a person.

> [!question] Faded Step B: now the side effect  
> The heart drug from the worked example also **doubles** serious stomach bleeding, from 3 per 1,000 without it over 5 years.
>
> Find the NNH. Then compare harm and benefit in the high-risk group (baseline 80) and the low-risk group (baseline 8). Assume both groups have the same bleeding risk.

> [!check]- Answer & Why  
> Bleeding goes from 3 to 6 per 1,000, which is **3 extra**. NNH = 1,000 ÷ 3, about **333**.
>
| Per 1,000 treated | Heart attacks prevented | Extra bleeds |
| --- | --- | --- |
| High-risk | 20 | 3 |
| Low-risk | 2 | 3 |
>
> "Doubles bleeding" sounds far worse than "cuts heart attacks by 25%". In the high-risk group, the benefit still outnumbers the harm. In the low-risk group, extra bleeds outnumber prevented heart attacks. How serious each outcome is also matters, and counting alone does not settle that.

#### Misconception: "A big relative risk means a big danger to me"

| Headline (invented, both causal) | Without → with | Extra cases | One extra case per |
| --- | --- | --- | --- |
| "TRIPLES your risk!" | 1 → 3 per 100,000 | 2 per 100,000 | 50,000 people |
| "Raises risk 10%" | 200 → 220 per 1,000 | 20 per 1,000 | 50 people |

The quieter headline affects **1,000 times** as many people per head.

NNT also cannot name **who** benefits. An NNT of 50 describes an average causal effect across a group. You never see what would have happened to one person both ways.

#### Misconception: "I computed an NNT, so the effect is real"

*Invented broken study:* 10,000 people who chose to take a vitamin are compared with 10,000 who did not. Heart attacks run at 30 versus 50 per 1,000. The arithmetic gives 20 fewer per 1,000 and an "NNT" of 50.

Now slice by exercise:

| Slice | Vitamin takers: heart attacks / people | Non-takers: heart attacks / people | Risk per 1,000 |
| --- | --- | --- | --- |
| Exercisers | 150 / 7,500 | 50 / 2,500 | 20 vs 20 |
| Non-exercisers | 150 / 2,500 | 450 / 7,500 | 60 vs 60 |
| **Pooled** | **300 / 10,000** | **500 / 10,000** | **30 vs 50** |

```mermaid
flowchart TD
    E[Exercises regularly] --> V[Chooses to take vitamin]
    E --> H[Heart attack risk]
```

There is no arrow from the vitamin to heart attacks. Exercise is a **confounder**: the takers included more exercisers. Within each slice the gap is zero, so the "NNT of 50" describes no treatment effect at all.

A study 100 times larger with the same mix would show the same 30 versus 50. **More people does not remove confounding.**

---

### Exit Check (Production & Transfer)

> [!question] 1. An A/B test from an online shop  
> A coin flip decides whether each visitor sees the old or new checkout button. The report says **"New button lifts purchases 50%!"** The old button produced 4 purchases per 1,000 visitors.
>
> Write the absolute change, the number of visitors who must see the new button per extra purchase, and one sentence explaining why "50%" alone was not enough.

> [!check]- Answer & Why  
> **With the new button:** 4 + 2 = 6 per 1,000.  
> **Absolute change:** **2 extra per 1,000** (0.2 percentage points).  
> **Visitors per extra purchase:** 1,000 ÷ 2 = **500**. This is the NNT idea applied to a button.
>
> **Why:** 50% is a share of the baseline. On a baseline of 4 it adds 2 purchases per 1,000, but on a baseline of 400 it would add 200. A shop might still value 2 per 1,000 if it has millions of visitors.

> [!question] 2. A survey headline  
> **"Standing desks HALVE back pain!"** A survey found back pain in 50 per 1,000 people who had chosen a standing desk and 100 per 1,000 who had not.
>
> Should you report "give 20 people a standing desk to prevent one case"? Explain the cause-and-effect problem.

> [!check]- Answer & Why  
> **No.** The division is correct (100 − 50 = 50, and 1,000 ÷ 50 = 20), but the causal assumption behind it is unsupported.
>
> People chose their desks. Those who choose standing desks may already exercise more, and exercise may lower back pain. That is healthy-user bias, and it would inflate the apparent benefit.
>
> To judge the claim, compare desk users with non-users within slices of similar exercise, keeping in mind that unmeasured differences can remain. Better still, run a trial where a coin flip assigns the desks.

---

### Retention Anchors

**Core primitives**

- **Baseline risk:** how often the outcome happens without the exposure.
- **Absolute risk change:** risk with minus risk without.
- **NNT or NNH:** 1,000 divided by the change per 1,000.

**The chain:** causal support → baseline → risk with → gap → NNT.

**Causal edges**

- With the same relative change, a higher baseline means a larger gap.
- A larger gap means a smaller NNT.

**Boundary conditions**

| Source of the number | What to check before using the NNT |
| --- | --- |
| Trial assigned by coin flip | It applies to similar people, the same outcome and the same time span. Dropout can still damage the comparison. |
| Natural experiment (an outside event decided who was exposed) | Would the groups have matched anyway? Does the result carry over to people unlike those affected? |
| Regression (a method that compares while holding listed variables fixed) | Unmeasured confounders can remain, and holding a mediator fixed can block part of the effect. You still need a baseline. |

If the gap is zero, there is no NNT. If the headline gives no baseline, your answer is: **"Doubles from what?"**
