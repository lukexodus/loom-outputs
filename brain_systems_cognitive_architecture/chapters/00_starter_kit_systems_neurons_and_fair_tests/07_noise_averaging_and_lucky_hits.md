## Noise, Averaging, and Lucky Hits

### Advance Organizer

**Where you are:** Chapter 0, unit 7 of 46, in the toolkit for judging brain claims.

**Refresher:** In *Counting Backwards* (ch00.it06), you saw that a fire usually triggers the alarm, but many alarms are not caused by fires.

**Problem this unit solves:** A headline says, "Scientists find that a sound played during sleep boosts memory." Before believing it, you need to ask two questions:

1. Could the measurements have **wobbled** into this result?
2. **How many things** did the researchers try before finding it?

> [!question] Entry Prediction  
> A lab tests 20 different "memory sounds." **None of them does anything.** Each test still has a 5% chance of looking like a success by luck.
>
> About how many "successful" sounds should the lab expect: **0, 1, or 20**? Write down your answer and your reason.

> [!check]- Answer & Why  
> **About 1.** 5% of 20 is $20 \times 0.05 = 1$.
>
> If you said 0, you treated a 5% chance as "never happens." One test rarely fools you, but 20 tests give luck 20 chances. The actual number could be 0, 1, 2, or more. One is the average over many such batches of 20.

### Concrete-to-Abstract Model

#### A case: one neuron, eight tries

Suppose you play the same beep eight times and count one neuron's spikes in the second after each beep. Real neurons give varying counts even when the stimulus is repeated.

For this made-up example, pretend we know the neuron's steady response to the beep is **10 spikes**. The eight counts are:

$$
13,\ 8,\ 11,\ 6,\ 12,\ 9,\ 14,\ 8
$$

Three words describe what is going on:

- A **trial** is one run of the measurement (one beep and one count).
- The **signal** is the steady thing you are trying to find (10).
- **Measurement noise** is the trial-to-trial wobble that hides the signal (+3, −2, +1, and so on).

"Noise" does not mean sound. It also need not mean a broken instrument. The thing being measured, here a neuron, may itself vary.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Eight noisy trials scatter around a steady signal; their average lands close to it (svg_diagram)</title>  
<text x="20" y="22" fill="currentColor">Dashed line: signal (10). Vertical bars: noise. Diamond: average.</text>  
<line x1="55" y1="152" x2="610" y2="152" stroke="currentColor" stroke-width="1.5" stroke-dasharray="7 5" />  
<text x="25" y="157" fill="currentColor">10</text>  
<g stroke="`#d97706`" stroke-width="3">  
<line x1="90" y1="152" x2="90" y2="98" />  
<line x1="145" y1="152" x2="145" y2="188" />  
<line x1="200" y1="152" x2="200" y2="134" />  
<line x1="255" y1="152" x2="255" y2="224" />  
<line x1="310" y1="152" x2="310" y2="116" />  
<line x1="365" y1="152" x2="365" y2="170" />  
<line x1="420" y1="152" x2="420" y2="80" />  
<line x1="475" y1="152" x2="475" y2="188" />  
</g>  
<g fill="`#2563eb`">  
<circle cx="90" cy="98" r="6" />  
<circle cx="145" cy="188" r="6" />  
<circle cx="200" cy="134" r="6" />  
<circle cx="255" cy="224" r="6" />  
<circle cx="310" cy="116" r="6" />  
<circle cx="365" cy="170" r="6" />  
<circle cx="420" cy="80" r="6" />  
<circle cx="475" cy="188" r="6" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="90" y="86">13</text>  
<text x="145" y="208">8</text>  
<text x="200" y="122">11</text>  
<text x="255" y="244">6</text>  
<text x="310" y="104">12</text>  
<text x="365" y="190">9</text>  
<text x="420" y="68">14</text>  
<text x="475" y="208">8</text>  
<text x="285" y="280">eight single trials</text>  
<text x="570" y="132">10.1</text>  
<text x="570" y="280">average</text>  
</g>  
<path d="M570 140 L580 150 L570 160 L560 150 Z" fill="`#16a34a`" />  
</svg>

Add the counts and divide by 8: $81 \div 8 \approx 10.1$. Single trials miss by as much as 4 spikes. The average misses by about 0.1. This tidy result is constructed, and real averages usually keep more leftover wobble.

#### Why averaging works

**Averaging repeated trials** means adding the results and dividing by the number of trials.

- The signal points the same way every time, so it **stays** in the average.
- Noise goes up on some trials and down on others, so it **partly cancels**.

To see the cancellation, let each trial's noise be either +3 or −3, with equal chance, and unaffected by the other trial. Two trials have four equally likely outcomes:

| Trial 1 noise | Trial 2 noise | Noise left in the average |
| --- | --- | --- |
| +3 | +3 | +3 |
| +3 | −3 | 0 |
| −3 | +3 | 0 |
| −3 | −3 | −3 |

A single trial is **always** off by 3. A two-trial average is off by 3 only **half** the time. More trials make a large leftover error rarer.

**Invariant (the rule that stays true):** with a steady signal and independent, up-and-down noise, more repeats bring the average closer to the signal *on the whole*. The gain slows down: it takes about **4 times** as many trials to halve the typical leftover noise.

**Limit:** averaging cannot remove an error that pushes the same way every time. If your counter always adds 2 spikes, the average of a million trials is still about 2 too high. Averaging also does not remove a confound.

### Worked → Faded Practice + Misconception Repair

#### Worked Example A: sleep and word recall

One volunteer learns a new list of 20 words on each of 10 evenings. Chance decides which 5 nights are full sleep and which 5 are short sleep. Each morning she recalls what she can.

| Sleep | Words recalled | Total | Average |
| --- | --- | --- | --- |
| Full | 14, 11, 15, 12, 13 | 65 | 13 |
| Short | 11, 13, 9, 12, 10 | 55 | 11 |

1. **Look at single nights.** One short night (13) beats one full night (11). *Why it matters:* picking one night from each group could reverse the story.
2. **Average each group.** $65 \div 5 = 13$ and $55 \div 5 = 11$. *Why:* good and bad days partly cancel within each group.
3. **Compare.** The difference is 2 words. *Why:* the short-sleep nights serve as the comparison condition.
4. **Limit the claim.** This suggests better recall after full sleep *for this person on this task*. *Why:* five nights still leave noise, and one volunteer cannot tell us about everyone.

#### When luck passes the test

Researchers usually set a **cutoff** in advance: how big a difference must be before they count it as a finding. Noise can sometimes push an effect that does not exist past that line. This is a **false alarm**, or lucky hit.

A "5% cutoff" here means: *if there is no real effect, the test still passes 5 times in 100 on average.*

Now repeat this across many tests. This is **many-tests multiplication**:

$$
\text{expected false alarms} = \text{number of empty tests} \times \text{chance each one passes}
$$

An **empty test** is one where there is no real effect to find. "Expected" means the long-run average, not a promised count.

#### Worked Example B: sixty sleep sounds

A team tests 60 sounds, each against silence, using a 5% cutoff. Four sounds pass.

1. **Suppose every sound is useless.** *Why:* this shows what luck alone would produce.
2. **Count the tests:** 60. *Why:* the failed tests were chances to get lucky too.
3. **Multiply:** $60 \times 0.05 = 3$. *Why:* each empty test contributes 0.05 of a false alarm on average.
4. **Compare:** 4 passes is close to 3. *Why it matters:* these results are weak evidence that any sound works.
5. **Retest the 4 winners on new data.** If all are empty, expect $4 \times 0.05 = 0.2$ passes. *Why:* a past lucky hit gets no special luck the next time.

#### Faded Example: focus gum

> [!question] Fill the blanks  
> A company checks whether a gum changes 40 different scores (recall, reaction speed, mood, and so on). It uses a 5% cutoff. Three scores pass.
>
> 1. Number of tests: ____
> 2. Chance an empty test passes: ____
> 3. Expected false alarms if the gum does nothing: ____
> 4. What should you conclude, and what should the company do next?

> [!check]- Answer & Why
>
> 1. **40**, because every score checked counts, including those left out of an advertisement.
> 2. **0.05**.
> 3. $40 \times 0.05 = \mathbf{2}$.
> 4. Three passes is not far from what luck gives. This does **not prove** the gum does nothing. The company should name those 3 scores in advance and test them again in new people.

#### Misconception Repair

**Wrong idea 1: "It passed the cutoff, so it cannot be a fluke."**

Passing is exactly what a false alarm does. Also, a 5% cutoff does **not** mean a passing result has only a 5% chance of being a fluke. That reverses the "if" statement.

Use counting. Suppose 1,000 claims are tested, 100 are real, and a real effect passes 80% of the time:

```mermaid
flowchart TD
  A["1,000 tested claims"] --> B["100 real effects"]
  A --> C["900 empty claims"]
  B -->|"80% pass"| D["80 true hits"]
  B -->|"20% fail"| E["20 misses"]
  C -->|"5% pass"| F["45 false alarms"]
  C -->|"95% fail"| G["855 correct rejections"]
  D --> H["125 passing results"]
  F --> H
```

Of 125 passing results, 45 are flukes: $45 \div 125 = 36\%$. The base rate of real effects matters, just as the base rate of fires did.

**Wrong idea 2: "Testing more things can only make findings more trustworthy."**

| What increases? | What it does |
| --- | --- |
| Repeats of **the same question** | Shrinks random noise |
| Number of **different questions** | Gives luck more chances |

At a 5% cutoff, 20 empty tests produce 1 false alarm on average. With 1,000 empty tests, the average is 50. Testing widely can be useful for finding leads, but those leads need a stricter cutoff or a fresh test.

**A famous demonstration:** researchers put a **dead salmon** in a brain scanner and checked about 8,000 tiny spots for a response to pictures. With a 1-in-1,000 cutoff for each spot, 16 passed. Simple multiplication predicts about 8 false alarms. Real counts vary, and neighboring spots can err together. When the researchers properly accounted for the number of tests, the "findings" disappeared. The lesson is about uncorrected testing, not that every scanner result is false.

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> **Headline:** "Scientists discover 48 brain spots for true love!"
>
> The researchers checked 5,000 spots. Each empty spot had a 1% chance of passing.
>
> 1. How surprising are 48 passing spots? Show the calculation.
> 2. A researcher says, "We averaged many trials, so these cannot be flukes." Explain what averaging does and what it does not do.
> 3. Suggest one stronger check.

> [!check]- Answer & Why
>
> 1. If every spot were empty, expected false alarms would be $5{,}000 \times 0.01 = 50$. Seeing 48 is about what luck alone predicts, so the count gives no good reason to believe in "love spots." It also does not prove that none exists.
> 2. Averaging keeps a steady signal while up-and-down noise partly cancels. Some noise remains, and a cutoff that lets 1% of empty spots pass will still produce about 50 false alarms across 5,000 empty spots. Averaging also cannot fix a same-direction error or a confound.
> 3. Write down the 48 spots and test them in new data. If all are empty, about $48 \times 0.01 = 0.48$ would be expected to pass again. A much stricter cutoff also reduces false alarms, but can miss more real effects.

### Retention Anchors

**Core primitives**

- **Measurement noise:** wobble that hides a signal.
- **Averaging repeated trials:** add the results, then divide by the number of trials.
- **False alarm:** a test passes although there is no real effect.
- **Many-tests multiplication:** empty tests × false-alarm chance = expected false alarms.

**Causal edges**

- More independent repeats → more noise cancellation → a steadier average.
- More empty tests at the same cutoff → more expected false alarms.
- Retesting winners on new data → fewer lucky hits survive.

**Boundary conditions**

- Averaging does not remove bias or confounds, and a changing signal can be blurred by it.
- An expected count is a long-run average, not the exact count in one study.
- A headline that hides the number of tests leaves out information you need.

**Two questions to carry forward:** *How noisy was each measurement? How many chances did luck get?*
