## Reading Tail Summaries

### Advance Organizer

**Goal.** Take a one-line risk summary such as "1-in-100-year event" or "99% safe" and work out three things: how likely trouble is over the whole time you are exposed, where the "safe" range ends, and how bad things get past that point.

**What you bring:**

- **Fat tails:** in some processes, very large cases are rare but not negligible, and one of them can outweigh many ordinary ones.
- **Ruin and repeated exposure:** a small chance of an unrecoverable loss, faced again and again, adds up to a large chance.
- **Expected value from repeated plays:** expected value is the long-run average over many plays, so it need not describe any single play.

**When to use this.** Use it whenever a forecast, strategy or risk memo compresses the bad cases into one number. In the earlier unit on sigma claims, you asked what distribution shape a "5-sigma" statement assumed. Here you ask what a percentile or return period leaves out.

> [!question] Entry Prediction  
> A town's flood wall is built to the "100-year flood" level. That flood arrived last year. A family now takes a 30-year loan on a house behind the wall. Treat years as independent.
>
> 1. What is the chance of such a flood this year?
> 2. What is the chance of at least one during the 30 years?

> [!check]- Answer & Why
>
> 1. **1%.** "100-year" describes the chance in each year. Last year's flood does not use it up.
> 2. **About 26%**, from $1 - 0.99^{30}$. A tempting answer is "nearly zero, because we just had one". Another is $30 \times 1\% = 30\%$, which counts years with two or more floods more than once.

### Conceptual Why + Worked Example

#### Idea 1: Exceedance probability and return period

Picture a 100-sided die rolled once each year. A roll of 1 means the flood level is exceeded (the water goes over it).

- The **exceedance probability** $p$ is the chance, in one period, of going over a stated level. Here $p = 0.01$.
- The **return period** $T$ is the long-run average spacing between exceedances:

$$
T = \frac{1}{p}
$$

$T = 100$ years is an average gap, not a timetable. The die has no memory, so two exceedances can come in back-to-back years, and a gap can last far longer than a century.

To find the chance over $n$ periods, do not add up all the ways of getting one, two or more hits. Find the single path with **no** hits, then use the complement rule:

$$
P(\text{at least one in } n \text{ periods}) = 1 - (1-p)^n
$$

This requires the same $p$ each period and independent periods.

| Years exposed to a 100-year flood | 1 | 10 | 30 | 70 | 100 |
| --- | --- | --- | --- | --- | --- |
| Chance of at least one | 1% | 9.6% | 26.0% | 50.5% | 63.4% |

Even over a full century, the flood is not guaranteed.

#### Idea 2: Percentile loss

Run a simulation of 1,000 years and sort the yearly losses from smallest to largest. The **99th-percentile loss** is the level that 99% of those years stay at or below. Here that is the 990th loss in the sorted list. Finance memos may call this *value at risk*.

It marks where the worst 1% **begins**. It says nothing about how far that 1% reaches. So it is **not** the worst that can happen.

#### Idea 3: Average loss beyond the threshold

The **threshold** is the percentile loss you just found. The **average loss beyond the threshold** is the mean of only those losses that exceed it. Finance memos may call this *expected shortfall*. It answers: "When we do land in the other 1%, how bad is it on average?"

#### Worked example: two warehouses, one "99% safe" claim

A memo says that both Site A and Site B are "99% safe: yearly flood loss stays at or below $2 million." The firm will use one site for 20 years. It can absorb at most $10 million in one year, and a larger loss ends the business.

The bars below show the 10 worst years out of 1,000 for each site.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 400" role="img" aria-label="Ten worst years for Site A and Site B. Both start just above 2 million dollars. All Site A losses stay below the 10 million cash limit. Three Site B losses exceed it, the largest 60 million." font-family="sans-serif" font-size="12">  
<title>Same percentile, different tails (svg_diagram)</title>  
<rect width="640" height="400" fill="`#ffffff`" />  
<text x="20" y="22" font-size="15" font-weight="bold" fill="`#111111`">Same percentile, different tails (svg_diagram)</text>  
<text x="20" y="54" fill="`#111111`">Site A: 10 worst years, loss in millions</text>  
<g fill="`#4a6fa5`">  
<rect x="80" y="103.7" width="30" height="6.3" /><rect x="128" y="103.4" width="30" height="6.6" /><rect x="176" y="103.1" width="30" height="6.9" /><rect x="224" y="102.8" width="30" height="7.2" /><rect x="272" y="102.5" width="30" height="7.5" /><rect x="320" y="102.2" width="30" height="7.8" /><rect x="368" y="101.9" width="30" height="8.1" /><rect x="416" y="101.6" width="30" height="8.4" /><rect x="464" y="101" width="30" height="9" /><rect x="512" y="99.8" width="30" height="10.2" />  
</g>  
<line x1="70" y1="80" x2="552" y2="80" stroke="`#b03020`" stroke-width="1.5" stroke-dasharray="6 4" />  
<text x="558" y="84" fill="`#b03020`">limit 10</text>  
<line x1="70" y1="104" x2="552" y2="104" stroke="`#333333`" stroke-width="1" stroke-dasharray="2 3" />  
<text x="558" y="108" fill="`#333333`">99th: 2</text>  
<g text-anchor="middle" fill="`#111111`">  
<text x="95" y="126">2.1</text><text x="143" y="126">2.2</text><text x="191" y="126">2.3</text><text x="239" y="126">2.4</text><text x="287" y="126">2.5</text><text x="335" y="126">2.6</text><text x="383" y="126">2.7</text><text x="431" y="126">2.8</text><text x="479" y="126">3.0</text><text x="527" y="126">3.4</text>  
</g>  
<text x="20" y="170" fill="`#111111`">Site B: 10 worst years, loss in millions</text>  
<g fill="`#4a6fa5`">  
<rect x="80" y="363.4" width="30" height="6.6" /><rect x="128" y="362.5" width="30" height="7.5" /><rect x="176" y="361" width="30" height="9" /><rect x="224" y="359.5" width="30" height="10.5" /><rect x="272" y="358" width="30" height="12" /><rect x="320" y="355" width="30" height="15" /><rect x="368" y="349" width="30" height="21" />  
</g>  
<g fill="`#b03020`">  
<rect x="416" y="337.6" width="30" height="32.4" /><rect x="464" y="304" width="30" height="66" /><rect x="512" y="190" width="30" height="180" />  
</g>  
<line x1="70" y1="340" x2="552" y2="340" stroke="`#b03020`" stroke-width="1.5" stroke-dasharray="6 4" />  
<text x="558" y="344" fill="`#b03020`">limit 10</text>  
<line x1="70" y1="364" x2="552" y2="364" stroke="`#333333`" stroke-width="1" stroke-dasharray="2 3" />  
<text x="558" y="368" fill="`#333333`">99th: 2</text>  
<g text-anchor="middle" fill="`#111111`">  
<text x="95" y="386">2.2</text><text x="143" y="386">2.5</text><text x="191" y="386">3.0</text><text x="239" y="386">3.5</text><text x="287" y="386">4.0</text><text x="335" y="386">5.0</text><text x="383" y="386">7.0</text><text x="431" y="386">10.8</text><text x="479" y="386">22</text><text x="527" y="386">60</text>  
</g>  
</svg>

**Step 1: Translate the claim.** "99% safe at $2M" means $p = 1\%$ per year of exceeding $2M, so $T = 100$ years.  
*Why:* this states the period and the level, both of which "99% safe" can hide.

**Step 2: Convert to lifetime exposure.** $1 - 0.99^{20} = 18.2\%$.  
*Why:* the firm lives through 20 years, not one.

**Step 3: Open the other 1%.** Add each row of 10 losses and divide by 10.

|  | 99th-percentile loss | Average beyond it | Largest simulated |
| --- | --- | --- | --- |
| Site A | $2M | $26/10 =$ $2.6M | $3.4M |
| Site B | $2M | $120/10 =$ $12M | $60M |

*Why:* the two sites are identical on the memo's number and very different past it.

**Step 4: Compare with the ruin limit.** The decision tree keeps every year in exactly one branch.

```mermaid
flowchart LR
    D["Choose a site<br/>(losses in millions)"]
    D -->|Site A| A(("One year"))
    D -->|Site B| B(("One year"))
    A -->|990 in 1,000| A1["Loss 2 or less"]
    A -->|10 in 1,000| A2["Loss above 2, at most 3.4<br/>firm survives"]
    B -->|990 in 1,000| B1["Loss 2 or less"]
    B -->|10 in 1,000| T(("The other 1%"))
    T -->|7 of the 10| B2["Loss above 2, at most 10<br/>firm survives"]
    T -->|3 of the 10| B3["Loss above 10<br/>RUIN"]
```

For Site B, the yearly chance of ruin is $3/1000 = 0.3\%$, a return period of about 333 years. Over 20 years it is $1 - 0.997^{20} = 5.8\%$, about 1 in 17.  
*Why:* "1-in-333-year" sounds remote until you convert it to your own exposure.

For Site A, no simulated year reaches ruin. Zero observed cases does not prove it is impossible.

**Step 5: Bring in expected value, then check ergodicity.** Suppose the other 990 years look the same at both sites, and Site B's rent is $0.2M a year cheaper.

- The tail's share of expected yearly loss is $p \times$ (average beyond the threshold).
- For A this is $0.01 \times 2.6 =$ $0.026M. For B it is $0.01 \times 12 =$ $0.12M.
- B's extra expected loss is $0.094M, less than the $0.2M saved. **Expected value favors B.**

*Why that is not the end:* the expected value averages across many firm-years. One firm lives through its years in sequence, and ruin is an absorbing state (there is no coming back from it). Later rent savings cannot rescue a firm that has already failed. A sound recommendation reports both facts: B is better on average, and it carries a 5.8% chance of ending the firm that A did not show.

### Faded Example

A hospital memo says: "Backup power is 99.5% safe: in a given year, total outage stays at or below 4 hours." The building will be used for 25 years. Reserves cover 24 hours, and patients are endangered beyond that. In 2,000 simulated years, the worst 10 had these outage hours:

5, 6, 6, 7, 8, 9, 12, 15, 40, 72

> [!question] Fill the missing steps
>
> - **Step 1 (done):** The level is 4 hours, and the period is one year.
> - **Step 2:** $p =$ ____ and $T =$ ____
> - **Step 3:** Chance of exceeding 4 hours at least once in 25 years = ____
> - **Step 4:** Average outage beyond the threshold = ____
> - **Step 5:** Yearly chance of exceeding 24 hours = ____ ; over 25 years = ____
> - **Step 6:** Is it reassuring that the average in Step 4 is under 24 hours?

> [!check]- Answer & Why
>
> - **Step 2:** $p = 10/2000 = 0.5\%$, so $T = 1/0.005 = 200$ years.
> - **Step 3:** $1 - 0.995^{25} = 11.8\%$. The complement counts "at least once" without double counting.
> - **Step 4:** $180/10 = 18$ hours.
> - **Step 5:** Two values, 40 and 72, exceed 24. That gives $2/2000 = 0.1\%$ per year and $1 - 0.999^{25} = 2.5\%$ over the building's life.
> - **Step 6:** **No.** An average can sit below a danger line while some of the cases inside it cross that line. Report the chance of crossing the line as well as the tail average.

### Boundary Conditions & Failure Modes

#### The chance changes or the years are linked

If conditions shift so that $p$ rises from 1% to 2%, the 30-year chance rises from 26% to about 45%. If one bad period makes another more likely, the independence formula no longer applies. "100-year" is then a claim about a model, and the model may be out of date.

#### The tail rests on very few cases

Site B's $60M year is half of its tail total. Remove it and the average beyond the threshold drops from $12M to about $6.7M, while the 99th percentile stays at $2M.

Real records are often thinner still. A 30-year record has a 74% chance ($0.99^{30}$) of containing **no** 100-year event at all. With a fat tail, the running average may settle very slowly.

#### A bell shape is assumed

The shape decides how far past the threshold the tail reaches.

| Assumed shape | What lies beyond the 99th percentile |
| --- | --- |
| Bell-shaped | Measured in standard deviations above the mean: threshold about 2.33, tail average about 2.67 |
| Power law, doubling the size makes it 4 times rarer | Tail average is 2 times the threshold |
| Power law, doubling the size makes it only 2 times rarer | No stable average; the running average does not settle |

The power-law rows assume the doubling rule holds all the way out. A bell curve fitted to fat-tailed losses can badly understate the other 1%.

#### The stated confidence is wrong

A printed "99%" is a claim, not a measured hit rate. A model claiming a 1% yearly exceedance expects $20 \times 0.01 = 0.2$ exceedances in 20 years. Seeing 3 is a strong reason to doubt it. Seeing 0 is weak support, because many wrong models would also produce 0.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: a trading strategy  
> A manager writes: "We never lose more than $3M in a day. That is our 99th-percentile daily loss." In 1,000 simulated days, the worst 10 losses in millions were:
>
> 3.2, 3.5, 3.8, 4, 4.5, 5, 6, 8, 12, 30
>
> A one-day loss above $20M closes the fund. A year has 250 trading days; treat them as independent.
>
> Find the return period of a loss above $3M, the chance of at least one in a year, the average beyond the threshold, and the one-year chance of closure. Then correct the manager's sentence.

> [!check]- Answer & Why
>
> - **Return period:** $1/0.01 = 100$ trading **days**, not years.
> - **At least one in a year:** $1 - 0.99^{250} = 91.9\%$. You expect $250 \times 0.01 = 2.5$ such days.
> - **Average beyond $3M:** $80/10 =$ $8M.
> - **Closure:** only the $30M day exceeds $20M, so the daily chance is 0.1%. Over a year, $1 - 0.999^{250} = 22.1\%$.
> - **Corrected sentence:** "On about 1 day in 100 we expect to lose more than $3M, averaging $8M on those days, with roughly a 22% chance per year of a loss that closes the fund."
>
> The closure figure rests on **one** simulated day, so treat it as very rough. The warning is serious even though the precise number is not secure.

> [!question] Transfer: a county dam memo  
> "Each of our 40 dams has a 1-in-500-year chance of being overtopped. So the county should not expect any overtopping in the next 30 years."
>
> 1. Assuming the dams and years are independent, test the claim.
> 2. What changes if one large storm can hit many dams at once?
> 3. What tail information is missing?

> [!check]- Answer & Why
>
> 1. Each dam has $p = 0.002$. The chance that at least one of 40 is overtopped in a year is $1 - 0.998^{40} = 7.7\%$. Over 30 years it is $1 - 0.998^{1200} = 91\%$. The memo applied a single-dam figure to a county with 40 dams.
> 2. A shared storm is a common cause, so the 91% figure no longer holds. Years with any overtopping become less frequent than under independence, but several dams may fail together when one occurs. The expected number per year stays $40 \times 0.002 = 0.08$. The bunching matters if the county cannot cope with several at once.
> 3. The memo gives no losses. Ask how much damage an overtopping causes, how large the worst cases are when several dams are hit, and what level the county cannot recover from.

### Retention Anchors

| When you read | Do this |
| --- | --- |
| "1-in-$T$" | Name the period, set $p = 1/T$, then compute $1-(1-p)^n$ |
| "99% safe" | Ask: safe up to what level, per what period, and what happens in the other 1%? |
| A percentile loss | Ask for the average beyond it and the chance of crossing the ruin limit |
| A tail average | Ask how many cases it rests on and whether one dominates |
| Many sites, assets or days | Count all the exposures and ask what links them |

**Invariants:**

- A return period is an average spacing, never a schedule.
- A percentile loss is where the tail starts, not where it ends.
- A favorable expected value does not remove the risk of ruin along one path through time.

**Error traps:**

- "We just had one, so we are safe for a century."
- "99th percentile means worst case."
- "1-in-100 over 100 periods means certain." It is about 63% under independence.
- "The model says 99%, so it is right 99% of the time."
