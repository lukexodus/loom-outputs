## Vitamin Fans and Sicker Patients: Which Way Is the Bias?

### Advance Organizer

**Where you are:** Chapter 2, on the hidden "third thing" behind a pattern.

**What you already have:**

- *Ice Cream, Drownings, and the Summer Sun:* a **confounder** (here, hot weather) causes two things, so they move together even if neither affects the other.
- *"90% Recovered!" Compared to What?:* a result means little without a comparison group that shows what would have happened otherwise.

**The problem this unit solves:** spotting a confounder is only half the job. You also need to say **which way it pushes** the answer. Does the study make the treatment look better than it is, or worse?

One term first. A **bias** is a push that tilts an answer in a particular direction. It is different from bad luck, which can fall either way.

> [!question] Entry Prediction  
> Patients taking a heart medicine had **more** heart attacks in a year than patients not taking it: 15 per 100 versus 9 per 100. Which of these is still possible?  
> (a) The medicine causes harm. (b) It does nothing. (c) It prevents heart attacks.  
> Commit to your choices before opening.

> [!check]- Answer & Why  
> **All three are possible.** The comparison tells you the groups differ, not why. If doctors give the medicine mainly to people already in danger, those people could have more heart attacks than others even while the medicine is protecting them.

### Concrete-to-Abstract Model

#### Study 1: the vitamin fans

*All numbers in this unit's studies are invented to keep the arithmetic clean.*

| Group | Got seriously ill in 5 years | Out of | Rate |
| --- | --- | --- | --- |
| Takes a daily vitamin | 80 | 1,000 | 8% |
| Does not | 140 | 1,000 | 14% |

Headline: **"Vitamin takers 43% less likely to get ill!"** The arithmetic is right: the gap is 6 percentage points, and $6 \div 14$ is about 43%.

Now run the stand-in test. If nobody had taken any vitamin, would these two groups have matched? Probably not. People who take a daily vitamin may also smoke less, exercise more and see a doctor sooner.

This is **healthy-user bias**: people who choose a health-protecting habit tend to be healthier in other ways too, so the habit collects credit that belongs to the rest of their lives.

#### Study 2: the sicker patients

In the heart medicine study, doctors chose who got the drug, and they chose people with worse hearts.

This is **confounding by indication**. An *indication* is the medical reason for giving a treatment. The reason for treating is itself a cause of the bad outcome.

```mermaid
flowchart TB
  subgraph A["Healthy-user bias"]
    H["Healthy habits"] -->|"more likely to take"| V["Daily vitamin"]
    H -->|"lowers"| S["Illness"]
    V -.->|"effect in question"| S
  end
  subgraph B["Confounding by indication"]
    I["Heart already in bad shape"] -->|"more likely to get"| D["Heart medicine"]
    I -->|"raises"| AT["Heart attack"]
    D -.->|"effect in question"| AT
  end
```

Each confounder has **two arrows out**: one into who gets treated, one into the outcome. If either arrow is missing, that factor cannot tilt the comparison in this way.

#### Splitting the gap into two parts

Imagine an all-knowing observer tells us what the vitamin takers' illness rate would have been **without** the vitamin: 9%. (You never get to see this in real life. It is the counterfactual.)

- **Real effect:** takers with the vitamin minus the same takers without it: $8 - 9 = -1$ point.
- **Built-in gap:** takers without it minus non-takers: $9 - 14 = -5$ points. This gap would exist even if the vitamin were a sugar pill.
- **Raw gap**, the one the study reports: $8 - 14 = -6$ points.

$$
\text{raw gap} = \text{real effect} + \text{built-in gap}
$$

Here $-6 = (-1) + (-5)$. A minus sign means the treated group had **fewer** bad events. Most of the headline was there before anyone swallowed a pill.

Do the same for the heart medicine. Suppose those patients would have had 21 heart attacks per 100 without it. The real effect is $15 - 21 = -6$. The built-in gap is $21 - 9 = +12$. The raw gap is $(-6) + 12 = +6$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 215" role="img" aria-label="(svg_diagram) Built-in gap plus real effect equals raw gap" style="max-width:100%;height:auto">  
<title>(svg_diagram) Heart medicine: built-in gap of plus 12, then real effect of minus 6, gives raw gap of plus 6</title>  
<g stroke="currentColor" fill="currentColor" font-family="sans-serif" font-size="14">  
<line x1="80" y1="170" x2="560" y2="170" stroke-width="1" />  
<line x1="140" y1="40" x2="140" y2="175" stroke-width="1" stroke-dasharray="3 4" />  
<line x1="320" y1="100" x2="320" y2="175" stroke-width="1" stroke-dasharray="3 4" />  
<line x1="500" y1="60" x2="500" y2="175" stroke-width="1" stroke-dasharray="3 4" />  
<line x1="140" y1="60" x2="490" y2="60" stroke-width="3" />  
<polygon points="500,60 488,54 488,66" stroke="none" />  
<line x1="500" y1="100" x2="330" y2="100" stroke-width="3" stroke-dasharray="8 4" />  
<polygon points="320,100 332,94 332,106" stroke="none" />  
<line x1="140" y1="145" x2="310" y2="145" stroke-width="6" />  
<polygon points="320,145 308,136 308,154" stroke="none" />  
<g stroke="none" text-anchor="middle">  
<text x="320" y="48">1. built-in gap: +12 (sicker people get the drug)</text>  
<text x="410" y="90">2. real effect: −6 (drug helps)</text>  
<text x="230" y="133">raw gap you see: +6</text>  
<text x="140" y="190">0</text>  
<text x="320" y="190">+6</text>  
<text x="500" y="190">+12</text>  
<text x="320" y="210">treated minus untreated, heart attacks per 100</text>  
</g>  
</g>  
</svg>

A medicine that **prevents** heart attacks looks like it **causes** them.

#### Three things a confounder can do

Hold a helpful real effect fixed at $-6$ and change only the built-in gap:

| Built-in gap | Raw gap you see | What happened |
| --- | --- | --- |
| $0$ | $-6$ | Fair comparison |
| $-4$ | $-10$ | **Inflate:** looks more helpful than it is |
| $+4$ | $-2$ | **Mask:** looks weaker than it is |
| $+6$ | $0$ | **Mask:** hidden completely |
| $+12$ | $+6$ | **Flip:** help looks like harm |

#### Reading the direction from the arrows

In real studies you usually see only the raw gap. But the two arrows tell you which way the built-in gap points.

| Confounder makes treatment... | Confounder makes the bad outcome... | Treated group starts out looking... |
| --- | --- | --- |
| more likely | less likely | healthier |
| more likely | more likely | sicker |
| less likely | more likely | healthier |
| less likely | less likely | sicker |

Then compare that push with the finding:

- **Push points the same way as the finding:** the finding is overstated. The truth may be smaller, zero or even reversed.
- **Push points the opposite way:** the finding is understated. The truth is stronger than it looks.

**The invariant:** the arrows give you the **direction** of the push, not its **size**. Without the size, "overstated" cannot be sharpened into "completely fake" or "reversed". This rule covers one confounder at a time; two that push opposite ways can leave the net direction unknown.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the dentist headline

> "People who get yearly dental checkups have fewer heart attacks: 3 per 100 versus 5 per 100."

| Step | What to do | Why |
| --- | --- | --- |
| 1. Raw gap | $3 - 5 = -2$ points | Know what is being claimed before judging it |
| 2. Candidate confounder | General care about one's health | It plausibly exists before the checkup habit |
| 3. Arrow to treatment | Careful people are **more** likely to get checkups | Without this arrow, the groups would not differ on it |
| 4. Arrow to outcome | Careful people are **less** likely to have heart attacks | Without this arrow, the difference would not matter |
| 5. Direction of push | Checkup group starts out healthier | More likely treated, less likely harmed |
| 6. Verdict | Benefit is **overstated** | Push and finding both point toward "fewer" |

The study does not show that checkups do nothing. If the built-in gap were $-1$, the real effect would be $(-2) - (-1) = -1$. If it were $-2$, the real effect would be zero.

#### Your turn: the nurse visits

> "Patients who got home nurse visits were readmitted to hospital more often: 24 per 100 versus 16 per 100." Nurses were mostly sent to patients who left hospital in worse shape.

Steps 1 to 3 are done: the raw gap is $+8$ points, the confounder is condition at discharge, and worse condition makes a visit **more** likely.

> [!question] Finish steps 4 to 6  
> Name the second arrow, the direction of the push and your verdict. Then suppose the visited patients would have had 30 readmissions per 100 without visits. What is the real effect?

> [!check]- Answer & Why  
> **Second arrow:** worse condition makes readmission more likely.  
> **Push:** the visited group starts out looking sicker, which pushes toward "visits go with more readmissions".  
> **Verdict:** the apparent harm is overstated, because push and finding point the same way.  
> **With the extra number:** built-in gap $= 30 - 16 = +14$. Real effect $= 8 - 14 = -6$. Visits **prevented** 6 readmissions per 100. The confounding flipped the result.

#### Misconception repair

**"Confounding only makes effects look bigger."** The direction table shows it can also shrink, erase or reverse an effect. It can even make a harmful thing look helpful: a real effect of $+2$ (harm) plus a built-in gap of $-5$ gives a raw gap of $-3$ (apparent benefit).

**"A huge study would fix this."** Take the vitamin study 100 times larger: 8,000 ill out of 100,000 versus 14,000 out of 100,000. The gap is still 6 points. More people reduce the wobble from luck, but they leave the arrows where they are.

**"The two things are linked, so one causes the other."** A link can come entirely from a confounder. Reports may also say "p < 0.05", a score meaning a gap this large would be fairly rare from chance alone if there were no real link. It does not tell you **why** the gap exists, so it cannot rule out confounding or prove a claim true.

**A real case.** [Confirmed] Observational studies linked higher beta-carotene intake and blood levels with less lung cancer. Large trials that assigned the supplement at random found **more** lung cancer among smokers who got it. [Inference] Healthier habits among people with high beta-carotene are a likely part of why the earlier picture looked so favorable.

#### When can you trust the comparison more?

| Method | What it does to the arrows | Where it can fail |
| --- | --- | --- |
| **Randomized trial** (chance decides who is treated) | Cuts the arrows **into** treatment, so groups differ only by luck beforehand | Comparing those who actually took it, not those assigned, lets health choose again. Small trials can be unbalanced by luck. Results may not carry to different people |
| **Natural experiment** (an outside rule or accident decides, such as a cutoff date) | Can act like a coin flip | Fails if the rule is related to health, or if people can steer around it |
| **Regression** (a formula fitted to collected data, often reported as "after controlling for...") | May reduce a push from things that were measured well | It is still observing. The formula does not remove an arrow just because the report sounds technical |

### Exit Check (Production & Transfer)

> [!question] 1. Explain  
> A friend says: "The study found no difference, so the treatment does nothing." Explain how that can be wrong, using two arrows.

> [!check]- Answer & Why  
> A confounder can push opposite to the real effect by the same amount. Example: sicker people are more likely to get a helpful drug (arrow 1) and more likely to do badly (arrow 2). The drug's benefit cancels their worse starting point, so the raw gap is zero. "No raw difference" means real effect plus built-in gap equals zero, not that each part is zero.

> [!question] 2. Transfer: the help button  
> An app has an optional tutorial button. Users who clicked it cancelled more often: 12 per 100 versus 5 per 100. Confused users are more likely to click. Should the company remove the tutorial? How would you test it?

> [!check]- Answer & Why  
> **Not on this evidence.** Confusion makes clicking more likely and cancelling more likely, so clickers start out looking worse. That push points the same way as the finding, so the apparent harm is overstated. The tutorial might do nothing or might even help.  
> **Test:** let a coin flip decide which users are **shown** the button. Compare everyone shown it with everyone not shown it, including those who never click. Comparing only clickers would let confusion choose the groups again.

> [!question] 3. Transfer: the water filter  
> Homes with a water filter and homes without had the same stomach illness rate, 7 per 100 each. Filters were mostly bought by homes with dirty water. Which way is the bias, and what do you conclude? What could undo your conclusion?

> [!check]- Answer & Why  
> Dirty water makes buying a filter more likely and illness more likely, so filter homes start out looking sicker. They ended up level anyway, so the filter's benefit is probably **masked**.  
> **What could undo it:** a second confounder pushing the other way. If filter buyers are also richer and richer homes get ill less for other reasons, the two pushes compete and the arrows alone cannot say which wins.

### Retention Anchors

**Core primitives**

- **Healthy-user bias:** people who choose protective habits were already likely to do better.
- **Confounding by indication:** people get treated because they are already at higher risk.
- **Direction of bias:** a confounder can inflate, mask or flip an effect.

**Causal edges**

- Confounder → who gets treated
- Confounder → outcome
- $\text{raw gap} = \text{real effect} + \text{built-in gap}$

**Four questions for any headline**

1. What could affect both who got it and how they turned out?
2. Does it make treatment more or less likely?
3. Does it make the bad outcome more or less likely?
4. Does that push run with the finding (overstated) or against it (understated)?

**Boundaries**

- Arrows give direction, not size.
- Several confounders can push against each other.
- A bigger sample does not remove bias.
- Random assignment protects the comparison **as assigned**.

**Next:** *Like With Like: Splitting Into Slices* starts on what you can do with a confounder once you have measured it.
