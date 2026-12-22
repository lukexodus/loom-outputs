## Histograms and Area: Our Stand-In for Calculus

### Advance Organizer

**Where you are.** You can already state a proportion as part over a reference whole (ch00.it01: always ask "out of what?"). You can also run a trial function many times and tally what it returns, using a seed to make the run repeatable (ch00.it07).

**The problem.** Suppose you time how long a server takes to answer requests. You get values such as 0.63 s, 1.22 s and 0.31 s, and almost none repeat exactly. A tally of exact values would be a long list of ones.

**The fix.** Group nearby values into ranges, then draw one bar per range. In this unit, the **area** of a bar, not just its height, will stand for a proportion.

**Why "stand-in for calculus".** Calculus is a branch of mathematics that can find areas under curved lines. You do not need it here. Rectangles and triangles are enough.

```mermaid
flowchart LR
    A["Raw values"] --> B["Choose bin edges"]
    B --> C["Count values in each bin"]
    C --> D["Divide by total count: proportion"]
    D --> E["Divide by bin width: bar height"]
    E --> F["Width × height = proportion again"]
```

**New words**

| Word | Plain meaning |
| --- | --- |
| **Bin** | One range of values on the number line, such as "from 0 s up to 0.5 s" |
| **Edge** | A number where a bin starts or stops |
| **Width** | Right edge minus left edge |
| **Histogram** | A chart with one bar per bin, where neighbouring bars sit on a shared number line |

> [!question] Entry Prediction  
> A histogram of response times has exactly two bars.
>
> - Bar A covers 0 s to 0.5 s and has height 0.8.
> - Bar B covers 0.5 s to 2 s and has height 0.4.
>
> Which bar holds the larger share of the responses? Commit to an answer and a reason before reading on.

> [!check]- Answer & Why  
> **Bar B.** A's area is $0.5 \times 0.8 = 0.4$. B's area is $1.5 \times 0.4 = 0.6$.
>
> A is twice as tall, but B is three times as wide. In a histogram built the way this unit builds it, the share is the area.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: bin 20 response times by hand

Here are 20 response times in seconds:

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| 0.63 | 1.22 | 0.31 | 0.94 | 0.55 |
| 1.63 | 0.18 | 1.00 | 0.71 | 1.37 |
| 0.47 | 1.09 | 0.50 | 1.88 | 0.82 |
| 0.66 | 1.04 | 0.42 | 1.15 | 0.58 |

**Step 1: choose the edges.** Use 0, 0.5, 1.0, 1.5 and 2.0.  
*Why:* these cover every value, so none gets left out.

**Step 2: fix a rule for edges.** A bin includes its left edge and excludes its right edge. So 0.50 goes in "at least 0.5 and strictly less than 1.0", and 1.00 goes in the next bin.  
*Why:* each value must be counted exactly once.

**Step 3: count, then divide by 20.**  
*Why:* a count depends on how much data you have. A proportion says what share of the 20 it is.

**Step 4: set height = proportion ÷ width.**  
*Why:* we want width × height to give the proportion back.

| Bin (s) | Count | Proportion | Width | Height | Area check |
| --- | --- | --- | --- | --- | --- |
| 0 to 0.5 | 4 | 0.20 | 0.5 | 0.4 | $0.5 \times 0.4 = 0.20$ |
| 0.5 to 1.0 | 8 | 0.40 | 0.5 | 0.8 | $0.5 \times 0.8 = 0.40$ |
| 1.0 to 1.5 | 6 | 0.30 | 0.5 | 0.6 | $0.5 \times 0.6 = 0.30$ |
| 1.5 to 2.0 | 2 | 0.10 | 0.5 | 0.2 | $0.5 \times 0.2 = 0.10$ |
| **Total** | 20 | 1.00 |  |  | **1.00** |

The height is measured in **proportion per second**: how much share there is for each second of width.

**Reading a range.** What proportion is at least 0.5 s and strictly less than 1.5 s? Add the two bar areas: $0.40 + 0.30 = 0.70$.

#### Representational: same data, narrower bins

Now halve every width to 0.25 s and recount the same 20 values.

| Bin (s) | Count | Proportion | Height = proportion ÷ 0.25 |
| --- | --- | --- | --- |
| 0 to 0.25 | 1 | 0.05 | 0.2 |
| 0.25 to 0.5 | 3 | 0.15 | 0.6 |
| 0.5 to 0.75 | 6 | 0.30 | 1.2 |
| 0.75 to 1.0 | 2 | 0.10 | 0.4 |
| 1.0 to 1.25 | 5 | 0.25 | 1.0 |
| 1.25 to 1.5 | 1 | 0.05 | 0.2 |
| 1.5 to 1.75 | 1 | 0.05 | 0.2 |
| 1.75 to 2.0 | 1 | 0.05 | 0.2 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" width="100%" role="img" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>Same 20 response times with wide and narrow bins (svg_diagram)</title>  
<text x="160" y="18" text-anchor="middle">Width 0.5 s, total area 1</text>  
<text x="480" y="18" text-anchor="middle">Width 0.25 s, total area 1</text>  
<g fill="currentColor" fill-opacity="0.2" stroke="currentColor">  
<rect x="40" y="140" width="60" height="40" />  
<rect x="100" y="100" width="60" height="80" />  
<rect x="160" y="120" width="60" height="60" />  
<rect x="220" y="160" width="60" height="20" />  
<rect x="360" y="160" width="30" height="20" />  
<rect x="390" y="120" width="30" height="60" />  
<rect x="420" y="60" width="30" height="120" />  
<rect x="450" y="140" width="30" height="40" />  
<rect x="480" y="80" width="30" height="100" />  
<rect x="510" y="160" width="30" height="20" />  
<rect x="540" y="160" width="30" height="20" />  
<rect x="570" y="160" width="30" height="20" />  
</g>  
<path d="M40 40V180H280M360 40V180H600" fill="none" stroke="currentColor" />  
<g text-anchor="end">  
<text x="35" y="144">0.4</text><text x="35" y="104">0.8</text><text x="35" y="64">1.2</text>  
<text x="355" y="144">0.4</text><text x="355" y="104">0.8</text><text x="355" y="64">1.2</text>  
</g>  
<g text-anchor="middle">  
<text x="40" y="196">0</text><text x="100" y="196">0.5</text><text x="160" y="196">1.0</text><text x="220" y="196">1.5</text><text x="280" y="196">2.0</text>  
<text x="360" y="196">0</text><text x="420" y="196">0.5</text><text x="480" y="196">1.0</text><text x="540" y="196">1.5</text><text x="600" y="196">2.0</text>  
<text x="320" y="220">response time (s); height is proportion per second</text>  
</g>  
</svg>

**Figure 1 (svg_diagram).** The narrow bars show more detail, but each chart has total area 1.

#### Faded example: you fill the gaps

> [!question] Complete the table  
> Forty page-load times were binned with **unequal** widths.
>
| Bin (s) | Count | Proportion | Width | Height |
| --- | --- | --- | --- | --- |
| 0 to 1 | 8 | 0.20 | 1 | 0.20 |
| 1 to 1.5 | 12 | ? | ? | ? |
| 1.5 to 4 | 20 | ? | ? | ? |
>
> Then check the total area.

> [!check]- Answer & Why
>
> - **1 to 1.5:** proportion $12/40 = 0.30$, width 0.5, height $0.30 / 0.5 = 0.60$.
> - **1.5 to 4:** proportion $20/40 = 0.50$, width 2.5, height $0.50 / 2.5 = 0.20$.
> - **Total area:** $0.20 + 0.30 + 0.50 = 1$.
>
> *Why:* dividing by width spreads each bar's share across its own range. The last bin holds half the data but is low because it is wide.

#### Thousands of values: the provided plotting script

A histogram can also be drawn by **matplotlib**, a collection of ready-made Python plotting code (install it with `pip install matplotlib`).

Our pretend server works in two stages, and each stage takes a pseudo-random time between 0 and 1 s.

```python
import random
import matplotlib.pyplot as plt   # ready-made plotting code

random.seed(8)                    # same draws on every run
HOW_MANY = 10000
NUMBER_OF_BINS = 8                # later, try 4 and 40

def response_time():
    return random.random() + random.random()   # stage 1 + stage 2

times = []                        # empty list to collect values
fast = 0                          # success counter
for i in range(HOW_MANY):
    t = response_time()
    times.append(t)               # add t to the end of the list
    if t < 0.5:
        fast = fast + 1

width = 2 / NUMBER_OF_BINS
edges = []
for i in range(NUMBER_OF_BINS + 1):
    edges.append(i * width)

# density=True makes each height = proportion / width
# the _ is a returned item we do not use
heights, edges, _ = plt.hist(times, bins=edges, density=True, edgecolor="black")

total_area = 0                    # Σ as an accumulator
for i in range(NUMBER_OF_BINS):
    total_area = total_area + heights[i] * width

print("total area:", round(total_area, 6))
print("proportion below 0.5 s:", fast / HOW_MANY)
plt.xlabel("response time (s)")
plt.ylabel("proportion per second")
plt.show()
```

Run it with 8 bins, then 40. The total area prints as 1.0 both times. The bars roughly trace a **triangle**: low at 0, highest at 1, low again at 2.

#### Triangle area

A triangle with the same base and height as a rectangle covers half of it:

$$
\text{triangle area} = \tfrac{1}{2} \times \text{base} \times \text{height}
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 380 185" width="70%" role="img" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>Triangle as half of its surrounding rectangle (svg_diagram)</title>  
<rect x="40" y="30" width="300" height="120" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
<path d="M40 150L190 30L340 150Z" fill="currentColor" fill-opacity="0.1" stroke="currentColor" />  
<path d="M40 150L115 90V150Z" fill="currentColor" fill-opacity="0.35" stroke="currentColor" />  
<path d="M190 30V150" stroke="currentColor" stroke-dasharray="2 3" />  
<g text-anchor="middle">  
<text x="40" y="168">0</text><text x="115" y="168">0.5</text><text x="190" y="168">1</text><text x="340" y="168">2</text>  
<text x="190" y="20">height 1</text>  
<text x="92" y="142">0.125</text>  
</g>  
</svg>

**Figure 2 (svg_diagram).** Each half of the dashed rectangle, left and right of the middle line, is cut corner to corner by one side of the triangle.

**Worked example.**

1. **Total:** $\tfrac{1}{2} \times 2 \times 1 = 1$. The whole shape stands for all the values.
2. **Height at 0.5:** the line climbs steadily from 0 to 1, so halfway along it is at height 0.5.
3. **Proportion below 0.5:** $\tfrac{1}{2} \times 0.5 \times 0.5 = 0.125$.

The script's printed proportion should be close to 0.125. The triangle is a clean outline; the 10,000 draws follow it only approximately.

> [!question] Faded step  
> Using the same triangle, what proportion lies between 0.5 s and 1.5 s?

> [!check]- Answer & Why  
> **0.75.** The small triangle above 1.5 mirrors the one below 0.5, so each has area 0.125. Then $1 - 0.125 - 0.125 = 0.75$.
>
> *Why:* the total area is 1, so the middle is whatever the two ends do not cover.

#### Abstract: the invariant rule

$$
\text{height} = \frac{\text{proportion in bin}}{\text{width}} \qquad \text{area} = \text{width} \times \text{height} = \text{proportion in bin}
$$

$$
\text{sum of all bar areas} = 1
$$

"Invariant" means it stays true however you choose the bins, **provided the bins cover every value once**.

### First-Principles Mechanism & Misconceptions

#### Why area works

A rectangle's area is width × height, the same product as in your unit-square picture. We chose height = proportion ÷ width, so:

$$
\text{width} \times \frac{\text{proportion}}{\text{width}} = \text{proportion}
$$

Every value lands in exactly one bin. The counts therefore add to the total count, and the proportions add to 1.

#### Misconception 1: "The tallest bar always holds the largest share"

> [!question] Predict  
> The same 20 response times are re-binned:
>
| Bin (s) | Height |
| --- | --- |
| 0 to 0.5 | 0.4 |
| 0.5 to 0.75 | 1.2 |
| 0.75 to 2.0 | 0.4 |
>
> Which bin holds the most values?

> [!check]- Answer & Why  
> **Refute:** the areas are $0.5 \times 0.4 = 0.20$, $0.25 \times 1.2 = 0.30$ and $1.25 \times 0.4 = 0.50$. The bin from 0.75 to 2.0 holds the most (10 of 20), although the middle bar is three times as tall.
>
> **Repair:** height tells you how **crowded** a range is, per second. Share is crowding × width. Comparing heights alone compares shares only when widths are equal.

#### Misconception 2: "Changing the bin width changes the total proportion"

> [!question] Predict  
> You go from 4 bins to 8 bins on the same 20 values. Does the total area double, halve or stay the same?

> [!check]- Answer & Why  
> **It stays at 1.**
>
> **Refute:** the first two narrow bars have areas $0.05 + 0.15 = 0.20$, exactly the area of the first wide bar.
>
> **Repair:** narrower bins cut the same 20 values into smaller groups. No value is created or removed. Individual heights and the outline can change a lot; the total cannot.

#### Boundary conditions: where the reading breaks

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Unequal widths, height read as share | Narrow tall bars look too important | Multiply by width |
| Height is greater than 1 | It may look impossible | It is fine: $0.25 \times 1.2 = 0.30$. A bar's **area** cannot exceed 1 |
| Height is a raw count | Total area is not 1 | Convert to proportion ÷ width |
| Values fall outside the edges | `plt.hist` leaves them out, and area 1 describes only the values kept | Ask "out of what?" and check the edges |
| Range cuts through a bar | The bar does not say where its values sit | Report an estimate, or go back to the data |

**The last row, worked.** From the 0.5 s bins, estimate the share below 0.6 s by taking a fifth of the second bar: $0.20 + 0.1 \times 0.8 = 0.28$. The raw data give $7/20 = 0.35$. The estimate missed because the values inside that bar are not evenly spread.

### Contrasting Cases

| Case | What height means | How to get a share | Is total area 1? |
| --- | --- | --- | --- |
| **A.** Histogram, heights 0.4, 0.8, 0.6, 0.2, widths 0.5 | Proportion per second | Width × height | Yes |
| **B.** Histogram of counts 4, 8, 6, 2, equal widths | Number of values | Count ÷ 20 | No |
| **C.** Triangle outline, base 2, height 1 | Proportion per second at that point | Area of the region | Yes |
| **D. Non-example:** bar chart of requests per server (web, database, cache) | Count for a named group | Count ÷ total count | Area has no meaning |

D is **not** a histogram. Server names have no positions or widths on a number line. You could draw the bars wider or swap their order without changing any information.

> [!question] Discriminate  
> In case B, can you compare two bars by height alone? Would that still work if one bin were twice as wide as the others?

> [!check]- Answer & Why  
> **With equal widths, yes:** taller means more values. **With unequal widths, the picture misleads.** The counts are still correct, but the eye reads the size of each bar, and a wide bar gets extra size just from its width. Convert to proportion ÷ width so that size matches share.

### Exit Check (Unassisted Production)

Work on paper before opening any answer.

> [!question] 1. Mechanism recall  
> Why is bar height set to proportion ÷ width, and why do the areas add to 1?

> [!check]- Answer & Why  
> Dividing by width means that width × height returns the proportion. Every value is in exactly one bin, so the proportions add to the whole, which is 1.

> [!question] 2. Discrimination  
> Three bars: 0 to 1 has height 0.2; 1 to 4 has height 0.2; 4 to 4.5 has height 0.4. Which holds the largest share, and is the total area 1?

> [!check]- Answer & Why  
> The areas are 0.2, 0.6 and 0.2, which total 1. The **middle** bar holds the largest share. The tallest bar is so narrow that it holds only 0.2.

> [!question] 3. Produce a histogram, then redraw it  
> Ten job durations in minutes: 0.4, 1.2, 1.7, 2.1, 2.3, 2.8, 3.5, 3.9, 4.6, 5.0.
>
> a. Draw it with bins of width 2, from 0 to 6.  
> b. Redraw with width 1.  
> c. Find the proportion that is at least 2 and strictly less than 5.  
> d. Show that both charts have total area 1.

> [!check]- Answer & Why  
> **a.** Counts 3, 5, 2. Proportions 0.3, 0.5, 0.2. Heights 0.15, 0.25, 0.10.
>
> **b.** Counts 1, 2, 3, 2, 1, 1. Heights 0.1, 0.2, 0.3, 0.2, 0.1, 0.1. The value 5.0 goes in the bin from 5 to 6.
>
> **c.** $0.3 + 0.2 + 0.1 = 0.6$. The width-2 chart cannot give this exactly, because 5 falls inside a bar.
>
> **d.** Width 2: $2 \times (0.15 + 0.25 + 0.10) = 1$. Width 1: the six heights add to 1.

> [!question] 4. Missing height  
> A histogram has bins 0 to 1 (height 0.3), 1 to 3 (height $h$) and 3 to 4 (height 0.1). Find $h$.

> [!check]- Answer & Why  
> $0.3 + 2h + 0.1 = 1$, so $h = 0.3$. The total area rule supplies the one equation you need. The factor 2 is the middle bin's width.

> [!question] 5. Novel transfer  
> A shape starts at height $h$ at time 0 and falls in a straight line to height 0 at time 5. Its total area is 1. Find $h$, then find the proportion at time 2.5 or later.

> [!check]- Answer & Why  
> $\tfrac{1}{2} \times 5 \times h = 1$, so $h = 0.4$.
>
> At 2.5 the line has fallen halfway, to 0.2. The remaining triangle has area $\tfrac{1}{2} \times 2.5 \times 0.2 = 0.25$.
>
> Half of the time range holds only a quarter of the share, because the shape is lower there.

> [!question] 6. Spiral link: out of what? (ch00.it01)  
> In the 20 response times, what share of **all** values is at least 1.0 and strictly less than 1.5? What share is in that range **among values at least 1.0**?

> [!check]- Answer & Why  
> Out of all 20 values: $6/20 = 0.30$. Out of the 8 values that are at least 1.0: $6/8 = 0.75$. In area terms, $0.30 / 0.40 = 0.75$. The part is the same, but the reference whole changed.

> [!question] 7. Spiral link: tallies and seeds (ch00.it07)  
> Why bin the response times instead of tallying each exact value? What does `random.seed(8)` do?

> [!check]- Answer & Why  
> Measured or pseudo-random times rarely repeat exactly, so exact tallies would mostly be ones and would show little shape. Binning tallies ranges instead. The seed makes the script produce the same draws on each run in the same setup, so you can change the bin count and know that the data did not change.

### Retention Anchors

**Primitives**

- A bin is a range; its width is right edge minus left edge.
- Height is proportion ÷ width.
- Rectangle area is width × height. Triangle area is half of base × height.

**Causal edges**

- Each value lands in one bin → proportions add to 1 → total area is 1.
- Wider bin with the same share → lower bar.
- Narrower bins → more detail and often a more jagged outline, with the same total area.

**Refuted**

- "Tallest means largest share." Check the width.
- "New bin width, new total." The total stays 1 when all values are covered.
- "A height above 1 is an error." Only area is limited to 1.

**Next Steps**

Before moving on, redraw exit item 3 from memory. The next unit looks at what you are taking for granted when you state a claim, and how to test it.
