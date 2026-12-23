## Histograms, Area and Quantiles

### Advance Organizer

A long list of numbers is hard to read. This unit gives you two ways to summarize one:

- a **picture** showing where the values crowd together (a histogram)
- **cut points** showing how far up the sorted list you must go to pass a given share of the values (quantiles)

Later in the course, a script will hand you thousands of simulated numbers, and you will use both tools to read them.

**Two refreshers**

- **Replayable randomness (ch00.it02):** the same script with the same random seed (the starting setting of the pseudo-random generator) produces the same draws again.
- **Center (ch00.it03):** the mean adds all values and divides by how many there are, while the median is the middle of the sorted list.

A center is one number. It does not tell you how the other values are arranged around it.

> [!question] Entry Prediction  
> Here are 20 delivery times in minutes:
>
> `12, 8, 15, 22, 9, 11, 14, 60, 10, 13, 18, 16, 7, 12, 19, 25, 11, 13, 17, 35`
>
> 1. You want a time that 95% of these deliveries were at or below. Is it closest to **57**, **35** or **19**?
> 2. A chart has one tall, narrow bar and one short, very wide bar. Can you tell which holds more values from the heights alone?
>
> Write down both answers before reading on.

> [!check]- Answer & Why
>
> 1. **35.** 95% of 20 values is 19 values. In sorted order, the 19th value is 35. The number 57 is 95% of the largest time, which is a different quantity.
> 2. **No.** A bar can hold values through its height *and* its width. You will see how to combine them below.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: sort, then fill boxes

Sorted, the delivery times are:

`7, 8, 9, 10, 11, 11, 12, 12, 13, 13, 14, 15, 16, 17, 18, 19, 22, 25, 35, 60`

A **bin** is a range of values that acts as a box. A **histogram** is a bar chart of how the values fall into side-by-side bins.

In this unit a bin includes its left edge and excludes its right edge. So "10 to 15" means $10 \le t < 15$: the time $t$ is at least 10 and less than 15. A time of exactly 15 goes in the next bin, so nothing is counted twice.

#### Worked Example 1: a histogram with unequal widths

| Bin (minutes) | Width | Count | Share = count ÷ 20 | Height = share ÷ width |
| --- | --- | --- | --- | --- |
| 0 to 10 | 10 | 3 | 0.15 | 0.015 |
| 10 to 15 | 5 | 8 | 0.40 | 0.080 |
| 15 to 20 | 5 | 5 | 0.25 | 0.050 |
| 20 to 70 | 50 | 4 | 0.20 | 0.004 |

Why each step:

1. **Count** each bin, and check that 3 + 8 + 5 + 4 = 20. A missing or doubled value shows up here.
2. **Divide by 20** to get each bin's share (its relative frequency). Shares add to 1, or 100%.
3. **Divide by width** to get the height, measured in *share per minute*. This is often labelled **density**: how tightly values are packed along the number line.

#### Representational: the picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 250" width="100%" role="img">  
<title>Delivery time histogram with unequal bins (svg_diagram)</title>  
<text x="250" y="14" font-size="13" text-anchor="middle" fill="currentColor">Area of each bar = share of deliveries (svg_diagram)</text>  
<g fill="`#4a90d9`" fill-opacity="0.45" stroke="`#4a90d9`" stroke-width="1.5">  
<rect x="50" y="170" width="60" height="30" />  
<rect x="110" y="40" width="30" height="160" />  
<rect x="140" y="100" width="30" height="100" />  
<rect x="170" y="192" width="300" height="8" />  
</g>  
<g stroke="currentColor" stroke-width="1">  
<line x1="50" y1="200" x2="480" y2="200" />  
<line x1="50" y1="200" x2="50" y2="30" />  
<line x1="46" y1="160" x2="50" y2="160" />  
<line x1="46" y1="120" x2="50" y2="120" />  
<line x1="46" y1="80" x2="50" y2="80" />  
<line x1="46" y1="40" x2="50" y2="40" />  
</g>  
<g font-size="11" fill="currentColor" text-anchor="middle">  
<text x="80" y="164">15%</text>  
<text x="125" y="34">40%</text>  
<text x="155" y="94">25%</text>  
<text x="320" y="185">20%</text>  
<text x="50" y="215">0</text>  
<text x="110" y="215">10</text>  
<text x="140" y="215">15</text>  
<text x="170" y="215">20</text>  
<text x="470" y="215">70</text>  
<text x="265" y="235">delivery time (minutes)</text>  
<text x="28" y="164">0.02</text>  
<text x="28" y="124">0.04</text>  
<text x="28" y="84">0.06</text>  
<text x="28" y="44">0.08</text>  
<text x="50" y="24">share per minute</text>  
</g>  
</svg>

The last bar is very low but very wide. Its area still amounts to 20% of the deliveries.

#### Abstract: area is share

$$
\text{share in a bin} = \text{height} \times \text{width}
$$

For several whole bins, add their areas. The share from 10 to 20 minutes is $0.08 \times 5 + 0.05 \times 5 = 0.65$. Checking the list confirms it: 13 of 20 values.

#### Worked Example 2: cut points by sorting

A **quantile** is a cut point that has a chosen share of the sorted list at or below it. When the share is written as a percent, it is called a **percentile**: the 0.95 quantile is the 95th percentile.

The rule used in this course, for $n$ values and the $p$th percentile:

1. Sort the list from smallest to largest.
2. Compute $p \times n / 100$.
3. If that is not a whole number, round **up**. Call the result $k$.
4. Take the value in position $k$, counting the first value as position 1.

| Wanted | Calculation | Position | Value | Why |
| --- | --- | --- | --- | --- |
| 95th | 95 × 20 / 100 = 19 | 19 | 35 | 19 of 20 values are at or below it |
| 90th | 90 × 20 / 100 = 18 | 18 | 25 | 18 of 20 values are at or below it |
| 2.5th | 2.5 × 20 / 100 = 0.5 → 1 | 1 | 7 | rounding up reaches at least 2.5% |
| 97.5th | 97.5 × 20 / 100 = 19.5 → 20 | 20 | 60 | 19 values would be only 95% |

We round up because stopping one position earlier would leave less than the requested share.

#### Faded Example A: finish the histogram

> [!question] Fill in shares and heights  
> 40 parcels are weighed.
>
| Bin (kg) | Count | Share | Height (share per kg) |
| --- | --- | --- | --- |
| 0 to 2 | 16 | 0.40 | 0.20 |
| 2 to 3 | 12 | ? | ? |
| 3 to 8 | 12 | ? | ? |
>
> Which bar is tallest, and which bin holds the most parcels?

> [!check]- Answer & Why
>
> - 2 to 3: share 12 ÷ 40 = **0.30**, height 0.30 ÷ 1 = **0.30**.
> - 3 to 8: share **0.30**, height 0.30 ÷ 5 = **0.06**.
>
> The **2 to 3** bar is tallest, but **0 to 2** holds the most parcels (16). Height tells you how packed a bin is, and width tells you how far that packing extends. The last two bins hold equal shares although one bar is five times as tall.

#### Faded Example B: find the middle 95%

The **middle 95%** of a list runs from its 2.5th percentile to its 97.5th, leaving about 2.5% at each end.

> [!question] Find both cut points  
> A list of 200 response times is already sorted. Some positions are shown.
>
| Position | 4 | 5 | 6 | 194 | 195 | 196 | 200 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Value (ms) | 31 | 33 | 34 | 88 | 90 | 95 | 240 |
>
> Compute each position, then read off the values.

> [!check]- Answer & Why
>
> - 2.5 × 200 / 100 = 5, so the 2.5th percentile is **33 ms**.
> - 97.5 × 200 / 100 = 195, so the 97.5th percentile is **90 ms**.
>
> The middle 95% runs from 33 to 90 ms. The largest value, 240, does not move either cut point, because only its place in the order matters.

### First-Principles Mechanism & Misconceptions

#### Why these two tools work

**Why divide by width?** Widen a bin and it usually catches more values, simply because it covers more ground. Dividing by width removes that advantage from the height. Multiplying back by width, which is what area does, recovers the share.

**Why sort?** After sorting, everything before position $k$ is no larger than the value there. So the position itself tells you how many values you have passed. In an unsorted list, position 19 of the delivery times holds 17, which says nothing about the 95th percentile.

```mermaid
flowchart TD
    L["List of values"] --> B["Put values into bins"]
    B --> C["Share = count / total"]
    C --> H["Height = share / width"]
    H --> A["Area = height x width = share"]
    L --> S["Sort the values"]
    S --> P["Position k = p x n / 100, rounded up"]
    P --> Q["Value at position k = percentile"]
```

#### Misconception 1: "The 95th percentile is 95% of the maximum"

> [!question] Predict  
> If this idea were right, the 50th percentile of the delivery times would be half of 60, which is 30. How many of the 20 values are at or below 30?

> [!check]- Answer & Why  
> **18 of 20, or 90%.** A cut point with 90% of values below it is nowhere near the 50th percentile.
>
> **Refute:** change the 60 to 600. Then "95% of the maximum" jumps from 57 to 570, but the 95th percentile stays 35, because the value in position 19 has not changed.
>
> **Repair:** the 95 refers to a share of the **count of values**, not a fraction of any value.

#### Misconception 2: "Bar height is the share, whatever the width"

> [!question] Predict  
> Someone redraws the delivery histogram with **counts** as heights: the 10 to 15 bar has height 8 and width 5, and the 20 to 70 bar has height 4 and width 50. How do their areas compare, and how do their counts compare?

> [!check]- Answer & Why  
> Areas: 8 × 5 = 40 and 4 × 50 = 200, so the wide bar looks **five times bigger**. Counts: 8 and 4, so it holds **half as many**.
>
> **Refute:** the picture reverses which group is larger.
>
> **Repair:** with unequal widths, draw height = share ÷ width, then read area. With equal widths, height and share rise in the same proportion, so comparing heights works, but the height still need not equal the share.

#### Boundary conditions: where the reading breaks

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| You need part of a bin | The histogram forgets where values sit inside it. Area gives 0.004 × 10 = 4% for 20 to 30 minutes, but the list has 10%. | Treat part-bin area as a rough estimate and count from the list |
| You change the bin edges | The shape can look different, although the data did not change | Try more than one reasonable set of bins |
| The list is short | With 20 values, the 2.5th and 97.5th percentiles are just the smallest and largest | Collect more values before leaning on the ends |
| Another tool gives a slightly different answer | Some software blends neighbouring values. Our 50th percentile is 13, while the median of this list is 13.5 | State which rule you used |

A percentile describes the list you have. By itself it makes no promise about values you have not collected.

### Contrasting Cases

#### Same rule, different shapes

|  | List A: the whole numbers 1 to 20 | List B: the delivery times |
| --- | --- | --- |
| Largest value | 20 | 60 |
| 95th percentile (position 19) | 19 | 35 |
| 95% of the largest | 19 | 57 |
| Lesson | The two agree, by coincidence of even spacing from near zero | They differ widely |

List A is why the wrong rule can seem to work.

**Non-example:** reading position 19 of the *unsorted* delivery list gives 17. That is not a percentile.

#### A replayable experiment

This script simulates 10,000 trips. Each is a walk of 0 to 10 minutes plus a wait of 0 to 10 minutes, both pseudo-random draws.

```python
import math
import random

def run(seed):
    rng = random.Random(seed)
    times = []
    for i in range(10000):
        walk = 10 * rng.random()
        wait = 10 * rng.random()
        times.append(walk + wait)

    counts = [0, 0, 0, 0, 0]
    for t in times:
        counts[int(t // 4)] += 1

    print("bin      share   height")
    for b in range(5):
        share = counts[b] / len(times)
        print(4 * b, "to", 4 * b + 4, "", round(share, 3), " ", round(share / 4, 3))

    ordered = sorted(times)
    for p in [2.5, 97.5]:
        k = math.ceil(p * len(ordered) / 100)
        print("percentile", p, "=", round(ordered[k - 1], 2))
    print("max =", round(ordered[-1], 2))

run(7)
print("---- seed 8")
run(8)
```

Reading aids: `t // 4` counts how many whole 4s fit into `t`, which picks the bin. `math.ceil` rounds up. The code uses `k - 1` because Python lists start at position 0.

> [!question] Predict before reading the output  
> Which bin will hold the largest share: an end bin or the middle one? Will seed 8 give exactly the same percentiles as seed 7?

> [!check]- Answer & Why  
> The **middle** bin. A middling total can arise from many walk and wait pairs, while a very small total needs both to be small. The percentiles will be **close but not identical**, because a different seed gives different draws.

Output:

```plaintext
bin      share   height
0 to 4   0.083   0.021
4 to 8   0.238   0.06
8 to 12  0.363   0.091
12 to 16  0.237   0.059
16 to 20  0.079   0.02
percentile 2.5 = 2.31
percentile 97.5 = 17.79
max = 19.89
---- seed 8
bin      share   height
0 to 4   0.084   0.021
4 to 8   0.241   0.06
8 to 12  0.36   0.09
12 to 16  0.233   0.058
16 to 20  0.079 → see note
```

```plaintext
16 to 20  0.082   0.02
percentile 2.5 = 2.16
percentile 97.5 = 17.82
max = 19.81
```

With seed 7, the first bin holds 8.3%, which is more than 2.5%, so the 2.5th percentile must lie inside it. It is 2.31. Spreading that bin's values evenly would suggest about 1.2, which is wrong because its values crowd toward the right.

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> Explain why a histogram with unequal bins uses share ÷ width as its height.

> [!check]- Answer & Why  
> So that height × width gives back the share, making **area** stand for share. Without the division, a wide bin would get a large area partly just for being wide.

> [!question] 2. Discrimination  
> A list has 500 values. Bar A has height 0.03 and width 10. Bar B has height 0.10 and width 2. Which holds more values, and how many does each hold?

> [!check]- Answer & Why  
> **A.** Its share is 0.03 × 10 = 0.30, or 150 values. B's share is 0.10 × 2 = 0.20, or 100 values. B is taller because its values are more tightly packed, not because it has more of them.

> [!question] 3. Novel transfer  
> 80 server response times are sorted. Find the 2.5th and 97.5th percentiles. Then say what share of values lies from one to the other, counting both cut points (no values are tied).
>
| Position | 1 | 2 | 3 | 77 | 78 | 79 | 80 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Value (ms) | 4 | 6 | 7 | 41 | 44 | 70 | 300 |

> [!check]- Answer & Why
>
> - 2.5 × 80 / 100 = 2, giving **6 ms**.
> - 97.5 × 80 / 100 = 78, giving **44 ms**.
> - One value lies below position 2 and two lie above position 78, so 80 − 1 − 2 = 77 values are included: **96.25%**.
>
> It is not exactly 95% because a short list moves in whole values, each worth 1.25%.

> [!question] 4. Spiral link (ch00.it02)  
> A classmate runs the script with seed 7 in the same Python setup. A second classmate changes the seed to 8. What should each see, and does the difference mean one of them made a mistake?

> [!check]- Answer & Why  
> The first sees **the same output**: 2.31 and 17.79. The second sees **2.16 and 17.82**. Neither is wrong. A seed selects which sequence of draws you get, so percentiles computed from simulated values shift a little between seeds. Recording the seed lets someone else reproduce your exact numbers.

### Retention Anchors

**Primitives**

- **Histogram:** values sorted into side-by-side bins and drawn as bars.
- **Area:** height × width = share of values.
- **Percentile:** sort, compute p × n / 100, round up, read that position.
- **Middle 95%:** from the 2.5th percentile to the 97.5th.

**Causal edges**

- Wider bin → catches more ground → divide by width to compare how packed bins are.
- Sorted order → position counts values passed → position gives the percentile.
- Different seed → different draws → slightly different percentiles.
- Short list → few values in the ends → unreliable end percentiles.

**Refuted**

- ✗ "95th percentile = 95% of the maximum." It is a position in the sorted list.
- ✗ "Bar height is the share." With density heights, the share is the **area**.
