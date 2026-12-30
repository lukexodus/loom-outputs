## Luck Alone: Chance, Averages, and Wobbly Small Groups

### Advance Organizer

You can already compare two groups using a percentage, an absolute difference or a ratio. This unit adds the question to ask before believing any such comparison: **could this gap have appeared even if nothing real differed?**

Clinic rankings, "cases doubled" headlines and small treatment trials all depend on that question.

**Quick refresher:** a share is part over whole, so 7 out of 10, 70% and 700 per 1,000 are three ways of writing the same share.

> [!question] Entry Prediction  
> Imagine that every patient at two clinics has exactly the same 50-50 chance of being better within three days, like a coin toss. The Small Clinic treats 10 such patients each week. The Big Clinic treats 1,000.
>
> Over a year, which clinic will have more weeks where **70% or more** of patients are better?
>
> A) Small Clinic B) Big Clinic C) About the same, because the chance is the same
>
> Choose one and say why before opening the answer.

> [!check]- Answer & Why  
> **A, the Small Clinic.** With 10 patients, 70% needs only 7 good outcomes, just 2 more than half. With 1,000 patients, it needs 700, which is 200 more than half.
>
> If you chose C, you were right that each *patient* has the same chance. The *share for a whole group* still behaves differently depending on how big the group is.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Flip a coin

A fair coin has no preference for heads or tails. Here is one illustrative series (made-up but typical results):

| Flips | Heads | Share of heads | Heads away from exactly half | Share away from 50% |
| --- | --- | --- | --- | --- |
| 10 | 7 | 70% | 2 | 20 points |
| 100 | 46 | 46% | 4 | 4 points |
| 1,000 | 512 | 51.2% | 12 | 1.2 points |
| 10,000 | 4,987 | 49.87% | 13 | 0.13 points |

The **probability** of an outcome is the share of times it happens over a very long run of tries under the same conditions. For this coin, the probability of heads is 50%, or 500 per 1,000.

Probability does not promise 5 heads in every 10 flips. It describes where the share tends to settle as the tries pile up.

#### Step 2: Repeat the whole experiment

Now do ten separate runs of 10 flips, using the same coin:

> 7, 4, 5, 3, 6, 8, 5, 2, 6, 4 heads

The coin never changed, yet the results run from 20% to 80%. This scatter is **random variation**: differences produced by luck when the underlying conditions are the same.

An **average** is the total of the values divided by how many values there are:

$$
\frac{7+4+5+3+6+8+5+2+6+4}{10}=\frac{50}{10}=5 \text{ heads}
$$

The average is 5, but only two of the ten runs gave exactly 5. An average describes the centre of a collection. It does not describe every member.

#### Step 3: Make each run bigger

**Sample size** is the number of people, flips or other cases that a share was calculated from. Compare ten runs of 10 flips with ten runs of 1,000 flips.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 280" width="100%" role="img">  
<title>Small runs scatter widely and large runs cluster near 50 percent (svg_diagram)</title>  
<text x="340" y="22" text-anchor="middle" font-size="15" font-weight="bold" fill="currentColor">Same coin, different run sizes (svg_diagram)</text>  
<line x1="400" y1="48" x2="400" y2="230" stroke="currentColor" stroke-width="1" stroke-dasharray="5 4" opacity="0.6" />  
<text x="400" y="43" text-anchor="middle" font-size="12" fill="currentColor">true share 50%</text>  
<text x="10" y="97" font-size="13" fill="currentColor">10 flips per run</text>  
<text x="10" y="195" font-size="13" fill="currentColor">1,000 flips per run</text>  
<g fill="`#f97316`">  
<circle cx="250" cy="96" r="6" /><circle cx="300" cy="96" r="6" /><circle cx="350" cy="96" r="6" /><circle cx="350" cy="82" r="6" /><circle cx="400" cy="96" r="6" /><circle cx="400" cy="82" r="6" /><circle cx="450" cy="96" r="6" /><circle cx="450" cy="82" r="6" /><circle cx="500" cy="96" r="6" /><circle cx="550" cy="96" r="6" />  
</g>  
<g fill="`#3b82f6`">  
<circle cx="389" cy="200" r="4" /><circle cx="392.5" cy="191" r="4" /><circle cx="394.5" cy="182" r="4" /><circle cx="397" cy="200" r="4" /><circle cx="398.5" cy="173" r="4" /><circle cx="401.5" cy="191" r="4" /><circle cx="403" cy="182" r="4" /><circle cx="406" cy="200" r="4" /><circle cx="407.5" cy="173" r="4" /><circle cx="410.5" cy="191" r="4" />  
</g>  
<line x1="150" y1="230" x2="650" y2="230" stroke="currentColor" stroke-width="1.5" />  
<path d="M150 230v6M275 230v6M400 230v6M525 230v6M650 230v6" stroke="currentColor" stroke-width="1.5" />  
<g font-size="12" text-anchor="middle" fill="currentColor">  
<text x="150" y="252">0%</text><text x="275" y="252">25%</text><text x="400" y="252">50%</text><text x="525" y="252">75%</text><text x="650" y="252">100%</text>  
<text x="400" y="272">share of heads in a run</text>  
</g>  
</svg>

Each dot is one whole run. The orange dots spread widely, while the blue dots crowd around 50%.

#### Step 4: The general rule

For a fair coin, about 95 or more of every 100 runs land in these ranges:

| Sample size | Usual range for share of heads |
| --- | --- |
| 10 | 20% to 80% |
| 100 | 40% to 60% |
| 1,000 | about 47% to 53% |
| 10,000 | 49% to 51% |

> **Invariant rule:** the share you observe = the underlying probability + a luck wobble. Larger samples usually have a smaller wobble.

The wobble shrinks more slowly than the sample grows. In the table, **100 times** as many flips makes the range only about **10 times** narrower.

### Worked Example: A Tea and Ten Patients

**Claim:** "8 of 10 patients felt better after our herbal tea. Usually only half do." Assume the "usually half" figure is accurate and each patient's outcome is separate.

1. **Set up a luck-only world.** Suppose the tea does nothing, so each patient still has a 50% probability of feeling better. *Why:* this shows what results appear without any help from the tea.
2. **Find the gap.** $80\% - 50\% = 30$ percentage points. *Why:* this is the size of what needs explaining.
3. **Check the sample size.** It is 10, so each patient moves the share by 10 points. *Why:* small groups can swing a long way.
4. **Ask how often luck does this well.** Ten coin flips can fall in 1,024 equally likely orders. Of these, 45 give 8 heads, 10 give 9 and 1 gives 10. That is $56/1{,}024$, about **55 per 1,000**.
5. **Judge.** If 1,000 clinics each tried a useless tea on 10 patients, about 55 would see 8 or more feel better.

**Conclusion:** this result is encouraging enough to test again, but it is weak evidence on its own. It does not show that the tea works, and it does not show that the tea is useless.

> [!question] Faded Example: Your Turn  
> A different tea: **65 of 100** patients felt better. Usually half do.
>
> 1. In a luck-only world, the probability of feeling better is ____.
> 2. The gap is ____ percentage points.
> 3. The usual luck range for a group this size is ____ to ____.
> 4. Is the result inside or outside that range?
> 5. What may you conclude, and what still needs checking?

> [!check]- Answer & Why
>
> 1. **50%**, because we are assuming the tea does nothing.
> 2. **15 points** ($65\% - 50\%$).
> 3. **40% to 60%**, from the row for 100.
> 4. **Outside.** Luck alone gives 65 or more out of 100 only about 2 times in 1,000.
> 5. Luck is a poor explanation, but this **does not prove the tea caused it**. These patients might have been younger or less sick, or might have received other care. The gap is smaller than in the first example (15 points against 30), yet it is stronger evidence against luck because the group is larger.

### First-Principles Mechanism & Misconceptions

#### Why small groups wobble

First, **one person is a bigger slice of a small group.** One changed outcome moves the share by 10 points in a group of 10, but by only 0.1 point in a group of 1,000.

Second, **balanced results can happen in more ways than lopsided ones.** With two flips there are four equally likely orders: HH, HT, TH and TT. Only one gives all heads, while two give half heads. As flips increase, near-half mixtures greatly outnumber extreme ones.

```mermaid
flowchart TD
    A["Same probability for everyone"] --> B["Each outcome still involves luck"]
    B --> C["Small sample"]
    B --> D["Large sample"]
    C --> E["Each case moves the share a lot"]
    D --> F["Each case moves the share a little"]
    E --> G["Wide scatter: extreme shares are common"]
    F --> H["Narrow scatter: shares usually near the probability"]
```

#### Where the rule stops

- **A large sample does not repair an unfair comparison.** If one clinic receives much sicker patients, counting more of them gives a steadier picture of a comparison that is still unfair.
- **Outcomes may be linked.** Ten people in one household who share a meal can all fall sick together. They tell you less than 10 unrelated people would.

#### Misconception 1: "Any gap between two groups must have a cause"

> [!question] Predict  
> Two groups each flip the same fair coin 10 times. How often will their head counts differ: rarely, about half the time, or most of the time?

> [!check]- Answer & Why  
> **Most of the time: about 824 in every 1,000 pairs of groups.**
>
> **Refute:** the two groups use the same coin in the same way, yet usually get different results. About 115 in every 1,000 pairs even differ by 40 percentage points or more.
>
> **Repair:** individual flips produced the gap, but no lasting difference *between the groups* did. Ask: "Is this gap larger than luck commonly produces at this sample size?"

#### Misconception 2: "After a run of heads, tails is due"

> [!question] Predict  
> A fair coin has just landed heads five times in a row. What is the probability of tails on the next flip?

> [!check]- Answer & Why  
> **Still 50%.**
>
> **Refute:** the coin has no memory. HHHHHH and HHHHHT are equally likely six-flip orders, so after five heads, both endings remain equally possible.
>
> **Repair:** the share moves back toward half because later flips **dilute** the early run. They do not have to cancel it.

Suppose the flips after those five heads split exactly evenly (chosen to make the arithmetic clear):

| Later flips | Total heads / total flips | Share | Extra heads above half of all flips |
| --- | --- | --- | --- |
| 0 | 5 / 5 | 100% | 2.5 |
| 10 | 10 / 15 | 66.7% | 2.5 |
| 100 | 55 / 105 | 52.4% | 2.5 |
| 1,000 | 505 / 1,005 | 50.2% | 2.5 |

The surplus never gets paid back, but it matters less and less. The same applies to "four patients did badly, so the next one is bound to recover." If their outcomes are separate and the risk is unchanged, the next patient is owed nothing.

### Contrasting Cases

#### Case A: A ranking of many clinics

When many clinics with the same underlying probability are ranked, the **smallest ones tend to fill both the top and the bottom**. Their shares swing furthest in either direction. Praising the top clinic or blaming the bottom one without checking size may be rewarding and punishing luck.

#### Case B: Two "complications doubled!" headlines

|  | Hillside | Regional network |
| --- | --- | --- |
| Before | 2 of 50 | 200 of 5,000 |
| After | 4 of 50 | 400 of 5,000 |
| Ratio | 2 times | 2 times |
| Absolute difference | 4 points | 4 points |
| Extra people | 2 | 200 |
| Could luck easily explain it? | Yes | Very unlikely |

The percentages, ratio and difference match. The amount of evidence does not. The larger result still needs a check for changes in patients or record keeping.

#### Non-example: A thermometer that reads high

A person's true temperature is 37.0 °C.

| Thermometer | Five readings (°C) | Average |
| --- | --- | --- |
| Working, with small wobble | 36.9, 37.1, 37.0, 36.8, 37.2 | 37.0 |
| Reads 1 degree high | 37.9, 38.1, 38.0, 37.8, 38.2 | 38.0 |

The small ups and downs are random variation. The extra 1 degree is **not**, because it pushes every reading the same way. A thousand readings would steady the average near 38.0, which is still wrong.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Explain the mechanism  
> Why does a share based on 10 patients usually swing more than one based on 1,000?

> [!check]- Answer & Why  
> Each patient is a much larger slice of 10 (10 points) than of 1,000 (0.1 point). Also, with many separate outcomes, good and bad luck tend to mix, so very lopsided totals become rare. The patients in the smaller group are not individually more unpredictable.

> [!question] 2. Discriminate  
> Which finding is hardest to explain by luck alone?
>
> A) 3 of 5 recover with one remedy, 2 of 5 with another.  
> B) 600 of 1,000 recover with one remedy, 400 of 1,000 with another.  
> C) 4 of 5 recover with one remedy, 2 of 5 with another.

> [!check]- Answer & Why  
> **B.** It combines a 20-point gap with large groups. A is a one-person difference. C has a bigger gap in points (40) than B, but it is only two people. Judge gap size **and** sample size together. Even B does not show *what* caused the gap.

> [!question] 3. Transfer to a new setting  
> A district has 200 villages, each with 20 children. A rash that does not spread from person to person usually affects 10% of children in a year. One village reports 5 of 20 (25%). For a single village, luck alone gives 5 or more cases about 43 times in 1,000. An official says, "Something in that village must be causing it." How do you respond?

> [!check]- Answer & Why  
> With 200 villages, we expect about $200 \times 43/1{,}000 = 8.6$, or roughly **9 villages**, to have 5 or more cases by luck alone. Finding one is not surprising, especially if it was picked *because* it looked worst.
>
> This does not rule out a real local cause. Check the village for one and see whether the high share continues. If the illness spread between children, this luck calculation would not apply, since outcomes would be linked.

> [!question] 4. Link back to "Out of 1,000 People"  
> A leaflet says a remedy helped "750 per 1,000 people." The study had 4 people, and 3 improved. Is the arithmetic correct? What is misleading?

> [!check]- Answer & Why  
> The arithmetic is correct: $3/4 = 75\% = 750$ per 1,000. The wording can suggest that about 1,000 people were studied. **Rescaling a share does not add any evidence.** The sample size is still 4, so ask for the original counts.

### Retention Anchors

**Primitives**

- **Probability:** the long-run share under the same conditions.
- **Average:** the total divided by the number of values.
- **Random variation:** differences produced by luck when nothing underlying differs.
- **Sample size:** the number of cases behind a result.

**Causal edges**

- Small sample → each case carries more weight → shares scatter widely.
- Large sample → luck tends to mix → shares usually settle near the probability.
- Consistent error or unfair comparison → a larger sample does **not** remove it.

**Refuted misconceptions**

- ✗ "A gap proves a cause." → Identical groups often differ.
- ✗ "Tails is due." → Separate flips have no memory, and runs are diluted rather than repaid.

**One question to carry forward:** *Out of how many, and how often would luck alone do this?*
