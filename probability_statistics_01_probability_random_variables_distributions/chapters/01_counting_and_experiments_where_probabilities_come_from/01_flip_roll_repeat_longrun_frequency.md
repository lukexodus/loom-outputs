## Flip, Roll, Repeat: Long-Run Frequency

### Advance Organizer

You are at the start of **Counting and Experiments: Where Probabilities Come From**. One coin flip cannot be called in advance, yet thousands of flips can show a stable pattern. This unit shows how to measure that pattern, when it exists, and what it does *not* promise about the next flip.

**Two refreshers**

- **Trial functions, tallies and seeds (ch00.it07):** a trial function performs one try and returns its result, a tally counts results, and a seed makes a pseudo-random run repeatable.
- **Assumptions and counterexamples (ch00.it09):** an explicit assumption is a condition you state openly, and a single counterexample defeats an "always" claim.

**Three new terms**

- A **random experiment** is an action you can repeat under the same stated conditions, without being able to say the result beforehand. A **trial** is one performance of it, such as one flip.
- **Relative frequency** is the part of the trials so far that gave the result you are watching.
- **Settling** is what relative frequency tends to do as trials pile up. You will see it before we state it.

> [!question] Entry Prediction  
> A program flips a fair coin. You will look at the proportion of heads after **10**, **100** and **10,000** flips, across many separate runs.
>
> Write down, for each size, the lowest and highest proportion you expect to see. Then answer: if the first 5 flips are all heads, is the 6th more likely to be tails?

> [!check]- Answer & Why  
> In 1,000 runs of the program below, the proportion of heads ranged over:
>
| Flips per run | Lowest run | Highest run |
| --- | --- | --- |
| 10 | 0.00 | 0.90 |
| 100 | 0.34 | 0.66 |
| 10,000 | 0.4861 | 0.5168 |
>
> These are what those runs did, not hard limits. The 6th flip is **not** more likely to be tails, because the program uses the same rule on every flip. You will test this below. Keep your guesses so you can see which way you missed.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: run it

```python
import random

def flip():
    if random.random() < 0.5:
        return "H"
    return "T"

for seed in [1, 2, 3, 4, 5]:
    random.seed(seed)
    heads = 0
    for n in range(1, 10001):      # n is the number of flips so far
        if flip() == "H":
            heads = heads + 1
        if n in [10, 100, 10000]:
            print(seed, n, heads, heads / n)
```

The line `random.random() < 0.5` is our **explicit assumption** built into a machine: every flip uses the same heads rule, whatever happened before. The numbers below come from running this in Python 3.

#### Worked Example: the first 10 flips of seed 1

Start with 0 heads and 0 flips. After each flip, add 1 to the flip count, and add 1 to the head count only for H.

| Flip $n$ | Result | Heads so far | Relative frequency | Why it moved |
| --- | --- | --- | --- | --- |
| 1 | H | 1 | 1/1 = 1.000 | The only flip was heads |
| 2 | T | 1 | 1/2 = 0.500 | Whole grew, part did not |
| 3 | T | 1 | 1/3 = 0.333 | Whole grew again |
| 4 | H | 2 | 2/4 = 0.500 | Part and whole both grew |
| 5 | H | 3 | 3/5 = 0.600 | Both grew |
| 6 | H | 4 | 4/6 = 0.667 | Both grew |
| 7 | T | 4 | 4/7 = 0.571 | Only the whole grew |
| 8 | T | 4 | 4/8 = 0.500 | Only the whole grew |
| 9 | H | 5 | 5/9 = 0.556 | Both grew |
| 10 | H | 6 | 6/10 = 0.600 | Both grew |

Notice that the **reference whole changes on every flip**. This is the success counter divided by trials from your first trial loop (ch00.it06), now read after every trial instead of only at the end.

#### Representational: five seeds, three sizes

| Seed | 10 flips | 100 flips | 10,000 flips |
| --- | --- | --- | --- |
| 1 | 0.60 | 0.47 | 0.5023 |
| 2 | 0.30 | 0.41 | 0.5038 |
| 3 | 0.60 | 0.43 | 0.5054 |
| 4 | 0.70 | 0.54 | 0.5051 |
| 5 | 0.20 | 0.50 | 0.4990 |

Read down each column. At 10 flips the runs disagree widely, and at 10,000 they nearly agree.

The picture shows seeds 1–3. Each step to the right on the bottom axis **multiplies** the number of flips by 10, so that early and late behaviour both fit.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" aria-label="Running proportion of heads for three seeds (svg_diagram)" style="max-width:100%;font-family:sans-serif;font-size:12px">  
<title>Running proportion of heads for three seeds (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="300" fill="`#ffffff`" />  
<text x="50" y="18" fill="`#222222`">Proportion of heads (svg_diagram)</text>  
<text x="420" y="18" fill="`#1f77b4`">seed 1</text>  
<text x="490" y="18" fill="`#d95f02`">seed 2</text>  
<text x="560" y="18" fill="`#1b7f4b`">seed 3</text>  
<path d="M50,30 V260 H625" fill="none" stroke="`#444444`" />  
<line x1="50" y1="145" x2="625" y2="145" stroke="`#777777`" stroke-dasharray="5 4" />  
<g fill="`#222222`">  
<text x="30" y="34">1.0</text>  
<text x="30" y="149">0.5</text>  
<text x="30" y="264">0.0</text>  
<text x="46" y="276">1</text>  
<text x="187" y="276">10</text>  
<text x="327" y="276">100</text>  
<text x="466" y="276">1,000</text>  
<text x="590" y="276">10,000</text>  
<text x="265" y="294">number of flips so far</text>  
</g>  
<polyline fill="none" stroke="`#1f77b4`" stroke-width="2" points="50,30 93,145 119,183 137,145 150,122 162,107 171,129 180,145 194,122 205,126 219,122 230,132 243,135 253,127 266,109 277,109 289,120 301,137 313,138 326,144 338,152 349,152 362,143 373,145 385,144 397,145 409,143 421,143 433,145 445,149 457,148 469,150 481,151 493,150 505,150 517,148 529,147 541,147 553,148 565,147 577,145 589,146 601,146 613,145 625,144" />  
<polyline fill="none" stroke="`#d95f02`" stroke-width="2" points="50,260 93,260 119,183 137,145 150,168 162,183 171,194 180,174 194,191 205,183 219,168 230,183 243,155 253,145 266,138 277,151 289,160 301,166 313,162 326,169 338,166 349,155 362,154 373,148 385,144 397,144 409,147 421,148 433,147 445,145 457,144 469,145 481,146 493,146 505,147 517,147 529,148 541,148 553,147 565,146 577,145 589,145 601,145 613,144 625,144" />  
<polyline fill="none" stroke="`#1b7f4b`" stroke-width="2" points="50,30 93,145 119,107 137,145 150,168 162,145 171,129 180,145 194,122 205,126 219,137 230,145 243,155 253,154 266,167 277,163 289,155 301,166 313,172 326,169 338,161 349,165 362,158 373,151 385,152 397,148 409,148 421,147 433,148 445,150 457,144 469,143 481,143 493,143 505,142 517,142 529,144 541,145 553,144 565,144 577,143 589,142 601,142 613,143 625,144" />  
</svg>

#### Abstract: the rule

Let $n$ be the number of trials so far and $c_n$ the number of those trials that gave the watched result. The relative frequency $f_n$ is

$$
f_n = \frac{c_n}{n}
$$

**Settling:** when trials keep being run under unchanged conditions, with no trial affected by earlier ones, $f_n$ tends to stay closer and closer to one number, its **long-run value**.

"Tends" matters. It does not move steadily toward that number, and no particular number of trials guarantees a particular closeness. Your runs are supporting examples, not a general argument. Mathematicians have proved a precise version of this rule, but we do not prove it here.

#### Faded Example: rolling a die

Now the watched result is "rolled a 6". The test in the loop becomes `random.randint(1, 6) == 6`. One run with seed 11 gave these counts.

> [!question] Fill the blanks
>
| Rolls $n$ | Sixes $c_n$ | Relative frequency |
| --- | --- | --- |
| 60 | 10 | 10/60 = 0.167 |
| 600 | 93 | ______ |
| 60,000 | 10,012 | ______ |
>
> Does this table show that 60 rolls gives a better answer than 600 rolls?

> [!check]- Answer & Why
>
> - At 600 rolls: $93/600 = 0.155$.
> - At 60,000 rolls: $10{,}012/60{,}000 \approx 0.167$.
>
> No. In this run the 60-roll figure happened to land nearer the later value. One short run can be close by luck. The advantage of more rolls is that runs **as a group** disagree less, so you are less dependent on luck.
>
> The die settles near 0.17, not 0.5. Settling means approaching *some* stable number.

### First-Principles Mechanism & Misconceptions

#### Why the line calms down

One new flip can only move $f_n$ a little once $n$ is large.

| Before | If next is H | If next is T |
| --- | --- | --- |
| 6/10 = 0.600 | 7/11 = 0.636 | 6/11 = 0.545 |
| 5,023/10,000 = 0.50230 | 5,024/10,001 = 0.50235 | 5,023/10,001 = 0.50225 |

In general, one more trial changes the relative frequency by at most $1/(n+1)$. Each flip is one vote in a growing crowd.

This explains why the line gets less jumpy. It does **not** by itself explain why the line stays near one particular number. That also needs the conditions to stay the same, as the drifting coin below shows.

```mermaid
flowchart TD
  R["Same unchanged rule for every flip"] --> F1["Flip 1"]
  R --> F2["Flip 2"]
  R --> FN["Flip n"]
  F1 --> C["Count of heads"]
  F2 --> C
  FN --> C
  C --> P["Relative frequency = heads / n"]
```

Look for the missing arrows. Nothing goes from one flip to the next, and nothing goes from the count back into a flip. The program *records* the past but never *uses* it.

#### Misconception 1: "After a run of heads, tails is due"

This is called the **gambler's fallacy**.

> [!question] Predict  
> Flip 1,000,000 times. Look **only** at flips that come right after at least 5 heads in a row. What proportion of *those* flips are heads?

> [!check]- Answer & Why (Refute and Repair)  
> **Refute:** with seed 7, there were 31,444 such flips and 15,782 were heads. That is $15{,}782/31{,}444 \approx 0.502$, about one half. Here the reference whole is only the flips that follow the streak.
>
> **Repair:** the streak is history, and the heads rule never reads it. This rests on the assumption that a flip does not depend on earlier flips. For a real device, that is something to check, not something to take for granted.

You can reproduce that test:

```python
random.seed(7)
streak = 0          # heads in a row just before this flip
watched = 0
watched_heads = 0
for i in range(1000000):
    is_head = random.random() < 0.5
    if streak >= 5:
        watched = watched + 1
        if is_head:
            watched_heads = watched_heads + 1
    if is_head:
        streak = streak + 1
    else:
        streak = 0
print(watched_heads, watched, watched_heads / watched)
```

#### Dilution, not compensation

Then how can an early streak stop mattering? Suppose you start with 10 heads in 10 flips, which is 5 more heads than half. To isolate the arithmetic, suppose all **later** flips split exactly evenly.

| Total flips | Heads | Relative frequency | Heads above half |
| --- | --- | --- | --- |
| 10 | 10 | 1.000 | 5 |
| 100 | 55 | 0.550 | 5 |
| 1,000 | 505 | 0.505 | 5 |
| 10,000 | 5,005 | 0.5005 | 5 |

The extra 5 heads are never paid back. They become a smaller part of a bigger whole.

In the 1,000 real runs, the average distance of the head **count** from half actually grew, while its share of the total shrank:

| Flips | Average distance from half, in heads | As a share of flips |
| --- | --- | --- |
| 10 | about 1.3 | about 0.13 |
| 100 | about 4.1 | about 0.04 |
| 10,000 | about 42 | about 0.004 |

#### Misconception 2: "Ten flips should land close to half"

> [!question] Predict  
> Out of 1,000 runs of 10 flips each, how many give **exactly** 5 heads?

> [!check]- Answer & Why (Refute and Repair)  
> **Refute:** only 225 of the 1,000 runs did. In 356 runs, the proportion was 0.3 or less, or 0.7 or more.
>
> **Repair:** "settles in the long run" says nothing firm about a short run. With 10 flips, a single flip is worth 0.1 of the answer.
>
| Flips per run | Runs (out of 1,000) within 0.05 of one half |
| --- | --- |
| 10 | 225 |
| 100 | 711 |
| 10,000 | 1,000 |

A related claim is "more flips **always** gets you closer". Seed 5 is a counterexample: it showed 0.500 at 100 flips and 0.499 at 10,000. In 76 of the 1,000 runs, the 100-flip figure was closer to one half than the 10,000-flip figure.

### Contrasting Cases

Here is a machine whose heads rule keeps changing. It switches between 0.8 and 0.2, and each stretch is 10 times longer than the one before.

```python
random.seed(3)
heads = 0
n = 0
for length, limit in [(100, 0.8), (1000, 0.2), (10000, 0.8), (100000, 0.2)]:
    for i in range(length):        # each pair gives a stretch length and its rule
        if random.random() < limit:
            heads = heads + 1
        n = n + 1
    print(n, heads, heads / n)
```

| Total flips | Rule in the latest stretch | Heads | Relative frequency |
| --- | --- | --- | --- |
| 100 | 0.8 | 71 | 0.710 |
| 1,100 | 0.2 | 281 | 0.255 |
| 11,100 | 0.8 | 8,234 | 0.742 |
| 111,100 | 0.2 | 28,361 | 0.255 |

Each new stretch is long enough to outweigh everything before it. If the pattern continues, the relative frequency keeps swinging, so there is **no single long-run value**.

| Case | Conditions | What $f_n$ does | Lesson |
| --- | --- | --- | --- |
| Coin program | Same rule every flip | Settles near 0.50 | Example |
| Die program | Same rule every roll | Settles near 0.17 | Example with a different value |
| Drifting machine | Rule changes in ever longer stretches | Keeps swinging | **Non-example** |

Something that happens only once, such as one particular school play, is also outside this model. You cannot repeat that same occasion to build up trials.

### Exit Check (Unassisted Production)

Close the tables above and write your answers before opening each key.

> [!question] 1. Mechanism recall  
> A run has 28 heads in its first 40 flips. A friend says, "Tails must now come more often, to bring it back to half."
>
> a) Suppose the next 160 flips split exactly evenly. Find the new relative frequency and the number of heads above half.  
> b) Explain what your result shows about the friend's claim.  
> c) At most how far can flip 41 move the relative frequency?

> [!check]- Answer & Why  
> a) Heads are $28 + 80 = 108$ out of $40 + 160 = 200$, so $f = 0.54$. Heads above half are $108 - 100 = 8$, the same as before ($28 - 20 = 8$).
>
> b) The proportion moved from 0.70 to 0.54 with no extra tails at all. Dilution is enough, so no compensation is needed. Under an unchanged, no-memory rule, the next flip ignores the earlier 28 heads.
>
> c) At most $1/41 \approx 0.024$.

> [!question] 2. Discrimination  
> Which of these would you expect to have a single long-run proportion of heads? Explain each.
>
> A) The heads rule is 0.8 on flips 1, 3, 5, … and 0.2 on flips 2, 4, 6, …  
> B) A coin is bent after flip 100, changing its behaviour, and then stays exactly that way.  
> C) The rule switches between 0.8 and 0.2, with each stretch 10 times longer than the last.

> [!check]- Answer & Why  
> **A: yes.** The rule changes from flip to flip, but the same two-flip pattern repeats steadily. It settles near 0.50. A run with seed 3 gave 0.4994 at 10,000 flips.
>
> **B: yes, in the long run.** There is one change and then stable conditions. The first 100 flips are diluted, and the value is the bent coin's long-run value. It may differ from the original.
>
> **C: no.** Each new stretch overwhelms the past and pulls the proportion somewhere else.
>
> The useful question is not "did anything ever change?" but "is there a stable pattern of conditions as trials keep accumulating?"

> [!question] 3. Novel transfer  
> An inspector checks bulbs from a factory line and finds 4 faulty among the first 50. Her colleague announces, "The long-run proportion of faulty bulbs is 0.08."
>
> What is right and what is unjustified here? Name one assumption to check and one thing to do next.

> [!check]- Answer & Why  
> **Right:** the relative frequency so far is $4/50 = 0.08$.
>
> **Unjustified:** treating a short run as the long-run value. Just 2 more or 2 fewer faulty bulbs would change it to 0.12 or 0.04.
>
> **Assumption to check:** conditions stay the same, for example the same machine, materials and settings, and one bulb being faulty does not affect the next.
>
> **Next step:** inspect many more bulbs, record the running proportion, and note any changes such as a new supplier. A steady line supports the assumption but does not prove it.

> [!question] 4. Spiral link (ch00.it06 and ch00.it07)  
> a) A classmate's loop sets `heads = 0` **inside** the flip loop, then computes `heads / n` at the end of 10,000 flips. What values can it print, and why?  
> b) Another classmate runs seed 1 five times, gets 0.5023 each time, and says, "Five runs agree, so it is confirmed." Respond.

> [!check]- Answer & Why  
> a) The counter is wiped before every flip, so at the end it holds only the last flip's count, 0 or 1. The program prints 0.0 or 0.0001. A tally must be created once, before the loop, so that it can accumulate.
>
> b) The same seed replays the same pseudo-random draws. That is one run shown five times. It checks repeatability, but to see how runs disagree you need different seeds.

### Retention Anchors

**Primitives**

- Trial: one performance of a random experiment.
- Relative frequency: $f_n = c_n / n$.
- Long-run value: the number $f_n$ settles toward, when there is one.

**Causal edges**

- More trials → each new trial has less pull on $f_n$.
- Stable conditions and no dependence on the past → $f_n$ tends to settle.
- Later trials → early streaks are **diluted**, not repaid.
- Conditions that keep shifting the overall mix → there may be no long-run value.

**Refuted**

- "Tails is due."
- "Ten flips should be close to half."
- "More flips is always closer."

**Next:** *List Every Outcome: Sample Spaces and Events* will describe precisely what one experiment can produce.
