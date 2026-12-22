## The Normal Curve and z-Scores

### Advance Organizer

**Goal.** Given a quantity that is described well by a bell-shaped curve, you will find the probability of being below, above or between values, and find the value that cuts off a chosen share.

**Three ideas you already have:**

- **Variance and standard deviation:** the standard deviation (SD) is the square root of the average squared deviation from the mean, so it measures typical spread in the original units.
- **Density:** a density curve shows proportion per unit width, so probability is the area under it and the total area is 1.
- **Uniform slicing:** you found the area, mean and spread of a flat density by cutting it into thin slices. Here the density is curved, so a table stores the areas for you.

**When the procedure applies.** You need a mean, an SD and a good reason to believe the shape is a bell. The mean and SD alone are not enough.

#### Start with data: two noisy timers

Two pretend services, A and B, have request times in milliseconds (ms) that jitter. This script draws 10,000 times for each and counts how many land within 1, 2 and 3 SDs of the mean.

```python
import random
random.seed(7)

def share_within(mu, sigma, k, times):
    hits = 0
    for t in times:
        if mu - k * sigma <= t <= mu + k * sigma:
            hits = hits + 1
    return hits / len(times)

for name, mu, sigma in [("A", 200, 10), ("B", 300, 40)]:
    times = []
    for i in range(10000):
        times.append(random.gauss(mu, sigma))
    for k in [1, 2, 3]:
        print(name, k, share_within(mu, sigma, k, times))
```

Here `mu` (written $\mu$) is the mean and `sigma` (written $\sigma$) is the SD.

| Within | Service A ($\mu=200$, $\sigma=10$) | Service B ($\mu=300$, $\sigma=40$) |
| --- | --- | --- |
| 1 SD | 0.6828 | 0.6898 |
| 2 SDs | 0.9559 | 0.9532 |
| 3 SDs | 0.9981 | 0.9973 |

The two services have different centers and spreads, yet the shares nearly match. That is the pattern this unit uses.

> [!question] Entry Prediction
>
> 1. Service A has a request at **225 ms**. Service B has a request at **360 ms**. A is 25 ms above its mean and B is 60 ms above its mean. Which request is more unusual for its own service?
> 2. A classmate computes "(distance from the mean) ÷ SD = 1.5" and says, "So the probability is 1.5%." What is wrong?

> [!check]- Answer & Why
>
> 1. **A's request is more unusual.** It is $25/10 = 2.5$ SDs above its mean. B's is only $60/40 = 1.5$ SDs above. Raw milliseconds mislead because B is normally much noisier. Under the bell model, about 6 in 1,000 of A's requests exceed 225 ms, while about 67 in 1,000 of B's exceed 360 ms.
> 2. **1.5 is a distance, counted in SDs.** It is not a probability. Such a distance can be negative or larger than 1. You need one more step, an area lookup, to turn it into a probability.

### Conceptual Why + Worked Example

#### The picture: one bell, slid and stretched

The bars below are histograms of simulated times, drawn as density, using 10 ms bins. The smooth lines are bell curves.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 270" width="100%" role="img">  
<title>(svg_diagram) Two timing histograms with bell curves</title>  
<g fill="`#4c78a8`" fill-opacity="0.35">  
<rect x="73.1" y="210.2" width="22.1" height="9.8" /><rect x="96.2" y="159.7" width="22.1" height="60.3" /><rect x="119.2" y="66" width="22.1" height="154" /><rect x="142.3" y="66.8" width="22.1" height="153.2" /><rect x="165.4" y="157.4" width="22.1" height="62.6" /><rect x="188.5" y="210.8" width="22.1" height="9.2" />  
</g>  
<g fill="`#f58518`" fill-opacity="0.35">  
<rect x="119.2" y="218.7" width="22.1" height="1.3" /><rect x="142.3" y="217.5" width="22.1" height="2.5" /><rect x="165.4" y="215.1" width="22.1" height="4.9" /><rect x="188.5" y="212.3" width="22.1" height="7.7" /><rect x="211.5" y="207.8" width="22.1" height="12.2" /><rect x="234.6" y="202" width="22.1" height="18" /><rect x="257.7" y="198.9" width="22.1" height="21.1" /><rect x="280.8" y="189.9" width="22.1" height="30.1" /><rect x="303.8" y="183.9" width="22.1" height="36.1" /><rect x="326.9" y="176.8" width="22.1" height="43.2" /><rect x="350" y="174.3" width="22.1" height="45.7" /><rect x="373.1" y="175" width="22.1" height="45" /><rect x="396.2" y="177.4" width="22.1" height="42.6" /><rect x="419.2" y="182.5" width="22.1" height="37.5" /><rect x="442.3" y="189.8" width="22.1" height="30.2" /><rect x="465.4" y="196.6" width="22.1" height="23.4" /><rect x="488.5" y="203.6" width="22.1" height="16.4" /><rect x="511.5" y="207.6" width="22.1" height="12.4" /><rect x="534.6" y="212.6" width="22.1" height="7.4" /><rect x="557.7" y="215.2" width="22.1" height="4.8" /><rect x="580.8" y="216.7" width="22.1" height="3.3" /><rect x="603.8" y="218.6" width="22.1" height="1.4" />  
</g>  
<path fill="none" stroke="`#4c78a8`" stroke-width="2.5" d="M61.5,219.6 L73.1,218 L84.6,212.1 L96.2,195.7 L104.8,172.1 L113.5,137.8 L122.1,97.6 L130.8,61.6 L136.5,46 L142.3,40.5 L148.1,46 L153.8,61.6 L162.5,97.6 L171.2,137.8 L179.8,172.1 L188.5,195.7 L200,212.1 L211.5,218 L223.1,219.6" />  
<path fill="none" stroke="`#f58518`" stroke-width="2.5" d="M96.2,219.5 L142.3,218 L188.5,213.9 L225.4,207.5 L262.3,198.2 L299.2,187.4 L336.2,178.6 L373.1,175.1 L410,178.6 L446.9,187.4 L483.8,198.2 L520.8,207.5 L557.7,213.9 L603.8,218 L650,219.5" />  
<path stroke="currentColor" d="M50,220 H650 M50,220 V30" />  
<g fill="currentColor" font-size="13" text-anchor="middle">  
<text x="50" y="237">160</text><text x="142" y="237">200</text><text x="258" y="237">250</text><text x="373" y="237">300</text><text x="488" y="237">350</text><text x="604" y="237">400</text><text x="350" y="260">request time (ms)</text>  
<text x="215" y="55">A: μ = 200, σ = 10</text><text x="440" y="155">B: μ = 300, σ = 40</text>  
</g>  
</svg>

A **normal curve** is a particular symmetric, bell-shaped density set by two numbers:

- **$\mu$ slides it.** A larger mean moves the bell to the right.
- **$\sigma$ stretches it.** A larger SD makes the bell wider and therefore lower, because the total area must stay 1.

Its formula is below, with $\pi \approx 3.14159$ and $e$ the number you met before. You will not compute areas from it by hand.

$$
f(x)=\frac{1}{\sigma\sqrt{2\pi}}\,e^{-\frac{1}{2}\left(\frac{x-\mu}{\sigma}\right)^2}
$$

The good fit above is built in: `random.gauss` generates numbers *from* a normal rule. It says nothing about whether real request times behave this way.

#### The z-score: a common ruler

A **z-score** says how many SDs a value sits above (positive) or below (negative) the mean:

$$
z=\frac{x-\mu}{\sigma}
$$

**Why this lets one table serve every bell:**

1. **Same event.** For A, "$T \le 215$" and "$\frac{T-200}{10} \le 1.5$" are true for exactly the same requests. So they have the same probability.
2. **New mean and SD.** Call the converted quantity $Z$. Your rescaling rules give it mean $(\mu-\mu)/\sigma = 0$ and variance $\sigma^2/\sigma^2 = 1$.
3. **Same area.** Converting divides every slice's width by $\sigma$. The density height is multiplied by $\sigma$. So width × height, the slice's area, is unchanged.
4. **Still a bell.** Sliding and stretching a normal curve gives another normal curve.

The bell with $\mu=0$ and $\sigma=1$ is the **standard normal**.

#### The table: stored areas

The **standard normal table** gives the area **to the left** of $z$, written $\Phi(z)=P(Z\le z)$. The symbol $\Phi$ is the Greek capital "phi". Find the row for the first decimal of $z$ and the column for the second.

| z | .00 | .01 | .02 | .03 | .04 | .05 | .06 | .07 | .08 | .09 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **0.0** | .5000 | .5040 | .5080 | .5120 | .5160 | .5199 | .5239 | .5279 | .5319 | .5359 |
| **0.5** | .6915 | .6950 | .6985 | .7019 | .7054 | .7088 | .7123 | .7157 | .7190 | .7224 |
| **1.0** | .8413 | .8438 | .8461 | .8485 | .8508 | .8531 | .8554 | .8577 | .8599 | .8621 |
| **1.2** | .8849 | .8869 | .8888 | .8907 | .8925 | .8944 | .8962 | .8980 | .8997 | .9015 |
| **1.3** | .9032 | .9049 | .9066 | .9082 | .9099 | .9115 | .9131 | .9147 | .9162 | .9177 |
| **1.5** | .9332 | .9345 | .9357 | .9370 | .9382 | .9394 | .9406 | .9418 | .9429 | .9441 |
| **1.6** | .9452 | .9463 | .9474 | .9484 | .9495 | .9505 | .9515 | .9525 | .9535 | .9545 |
| **1.7** | .9554 | .9564 | .9573 | .9582 | .9591 | .9599 | .9608 | .9616 | .9625 | .9633 |
| **2.0** | .9772 | .9778 | .9783 | .9788 | .9793 | .9798 | .9803 | .9808 | .9812 | .9817 |
| **2.5** | .9938 | .9940 | .9941 | .9943 | .9945 | .9946 | .9948 | .9949 | .9951 | .9952 |

**Three moves cover every case:**

| You want | Compute | Why |
| --- | --- | --- |
| Left of $z$ | $\Phi(z)$ | The table stores it |
| Right of $z$ | $1-\Phi(z)$ | Complement: total area is 1 |
| Between $a$ and $b$ | $\Phi(b)-\Phi(a)$ | CDF difference |

For a negative $z$, the bell's mirror symmetry gives $\Phi(-z)=1-\Phi(z)$. The area left of $-z$ equals the area right of $+z$.

#### A sanity check: 68–95–99.7

About **68%** of a normal quantity lies within 1 SD of the mean, **95%** within 2 and **99.7%** within 3. These match the script's counts. By symmetry, about 16% lies above $+1$ SD, 2.5% above $+2$ and 0.15% above $+3$.

```mermaid
flowchart LR
    X["value x (ms)"] -->|"z = (x - mu) / sigma"| Z["z-score (SDs)"]
    Z -->|"read table"| P["area to the left (probability)"]
    P -->|"find area in table"| Z
    Z -->|"x = mu + z * sigma"| X
```

#### Worked example: Service A

Assume A's time $T$ is normal with $\mu=200$ and $\sigma=10$.

**(a) $P(T\le 215)$**

- Standardize: $z=(215-200)/10=1.5$. *This changes milliseconds into SDs so the table applies.*
- Read row 1.5, column .00: **0.9332**. *The table gives left area, which matches "at most".*
- Check: 1.5 SDs is between 1 and 2, so the answer should be between 84% and 97.5%. It is.

**(b) $P(T>215)$**

- $1-0.9332=$ **0.0668**. *"Above" is the complement of "at most". A single exact value has zero probability, so $<$ and $\le$ give the same answer.*

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 220" width="100%" role="img">  
<title>(svg_diagram) Area above 215 ms shaded, with millisecond and z axes</title>  
<path fill="`#e45756`" fill-opacity="0.55" d="M411.4,170 L411.4,124.7 L426.3,137.1 L441.1,147 L456,154.6 L470.9,160.1 L485.7,163.9 L500.6,166.4 L515.4,167.9 L530.3,168.9 L560,169.7 L560,170 Z" />  
<path fill="none" stroke="`#4c78a8`" stroke-width="2.5" d="M40,169.7 L67.9,168.9 L86.4,167.8 L105,165.5 L123.6,161.7 L142.1,155.4 L160.7,145.9 L179.3,132.7 L197.9,115.7 L216.4,95.8 L235,74.8 L253.6,55.1 L272.1,39.9 L281.4,34.7 L300,30.4 L318.6,34.7 L327.9,39.9 L346.4,55.1 L365,74.8 L383.6,95.8 L402.1,115.7 L420.7,132.7 L439.3,145.9 L457.9,155.4 L476.4,161.7 L495,165.5 L513.6,167.8 L532.1,168.9 L560,169.7" />  
<path stroke="currentColor" d="M40,170 H560" />  
<g fill="currentColor" font-size="13" text-anchor="middle">  
<text x="151" y="188">180</text><text x="226" y="188">190</text><text x="300" y="188">200</text><text x="374" y="188">210</text><text x="411" y="188">215</text><text x="449" y="188">220</text>  
<text x="151" y="206">−2</text><text x="226" y="206">−1</text><text x="300" y="206">0</text><text x="374" y="206">1</text><text x="411" y="206">1.5</text><text x="449" y="206">2</text>  
<text x="580" y="188">ms</text><text x="580" y="206">z</text>  
<text x="300" y="120">0.9332</text><text x="480" y="135">0.0668</text>  
</g>  
</svg>

**(c) $P(185<T\le 205)$**

- Standardize both ends: $z=-1.5$ and $z=0.5$.
- $\Phi(0.5)=0.6915$.
- $\Phi(-1.5)=1-0.9332=0.0668$. *Use mirror symmetry for the negative value.*
- Subtract: $0.6915-0.0668=$ **0.6247**. *This removes the unwanted area left of 185.*

**(d) The 90th percentile**

The 90th percentile is the value with 90% of the probability at or below it. Now you run the procedure backward.

- Search *inside* the table for the area closest to 0.9000. It is 0.8997, at $z=1.28$. *You know the area and need the distance.*
- Rearrange $z=(x-\mu)/\sigma$ to get $x=\mu+z\sigma$.
- $x=200+1.28\times 10=$ **212.8 ms**.
- Check: 1 SD above the mean (210 ms) has about 84% below it, so 90% should be slightly higher. It is.

### Faded Example

> [!question] Service B: fill in the blanks  
> Assume $T$ is normal with $\mu=300$ and $\sigma=40$.
>
> **(a)** $P(T\le 350)$: $z=(350-300)/40=1.25$. Table value: ______
>
> **(b)** $P(T>260)$: $z=$ ______. Since $z$ is negative, $\Phi(z)=$ ______. The right-hand area is ______.
>
> **(c)** $P(260<T\le 350)=$ ______ $-$ ______ $=$ ______
>
> **(d)** Only 5% of requests take longer than $x$. The area to the **left** of $x$ is ______, so $z\approx$ ______ and $x=$ ______ ms.

> [!check]- Answer & Why  
> **(a)** **0.8944** (row 1.2, column .05).
>
> **(b)** $z=-1$. $\Phi(-1)=1-0.8413=0.1587$. The right-hand area is $1-0.1587=$ **0.8413**. This equals $\Phi(1)$, as the mirror symmetry requires.
>
> **(c)** $0.8944-0.1587=$ **0.7357**. Both values must be left areas before you subtract.
>
> **(d)** The left area is **0.95**, because the table stores left areas and the 5% is on the right. The table shows 0.9495 at 1.64 and 0.9505 at 1.65, so take the midpoint $z\approx 1.645$. Then $x=300+1.645\times 40=$ **365.8 ms**.

### Boundary Conditions & Failure Modes

#### Failure 1: the quantity is skewed

**"Real data is normal by default" is false.** A skewed distribution has one tail much longer than the other. Suppose a request takes a fixed 150 ms plus an exponential wait with mean 50 ms. A simulation of 10,000 such requests gives a mean near 200 ms and an SD near 50 ms.

If you borrow a bell with those two numbers:

| Question | Bell says | Actual model says |
| --- | --- | --- |
| $P(T<150)$ | 0.1587 | 0 (150 ms is a floor) |
| $P(T>300)$ | 0.0228 | $e^{-150/50}=e^{-3}\approx 0.0498$ |

The mean and SD match, but the probabilities do not. The bell invents fast requests and misses more than half of the slow ones.

#### Failure 2: hard bounds

A delay spread uniformly from 0 to 100 ms has $\mu=50$ and $\sigma=100/\sqrt{12}\approx 28.9$. A bell with these values puts $z=-1.73$ at zero, so it claims about 4.2% of delays are negative. That is impossible, and the flat shape is not a bell anyway.

A bounded quantity can still be approximated well by a bell if almost no bell area falls outside the bounds and the shape matches. Look at a histogram of the data before using the table.

#### Failure 3: reading the condition backward

Healthy requests are normal with $\mu=200$, $\sigma=10$. An alarm fires when $T>220$, so $P(\text{alarm}\mid\text{healthy})=0.0228$.

> [!question] Check  
> "An alarm fired, so there is only a 2.28% chance the request was healthy." Test this with 10,000 requests, of which 99% are healthy. Degraded requests are normal with $\mu=230$, $\sigma=10$.

> [!check]- Answer & Why
>
> - Healthy alarms: $9900\times 0.0228\approx 226$.
> - Degraded alarms: for $z=(220-230)/10=-1$, the right area is 0.8413, so $100\times 0.8413\approx 84$.
> - $P(\text{healthy}\mid\text{alarm})\approx 226/310\approx$ **73%**.
>
> The claim swaps $P(\text{alarm}\mid\text{healthy})$ with $P(\text{healthy}\mid\text{alarm})$. It also ignores the base rate: healthy requests are so common that their rare false alarms outnumber the real detections.

### Exit Check (Unassisted Problem & Transfer)

Work on paper, using only the table, before opening the key.

> [!question] Unassisted problem  
> A temperature sensor's readings (°C) are modeled as normal with $\mu=50$ and $\sigma=4$. Find:
>
> - **(a)** $P(X\le 57)$
> - **(b)** $P(X>44)$
> - **(c)** $P(45<X\le 52)$
> - **(d)** the 10th percentile
> - **(e)** the probability that at least one of 3 readings exceeds 57. State the assumption you need and give one way it could fail.

> [!check]- Answer & Why  
> **(a)** $z=1.75$, so the answer is **0.9599**.
>
> **(b)** $z=-1.5$. The area to the right of $-1.5$ equals $\Phi(1.5)=$ **0.9332**, by symmetry.
>
> **(c)** $z=-1.25$ and $0.5$. $\Phi(-1.25)=1-0.8944=0.1056$. So $0.6915-0.1056=$ **0.5859**.
>
> **(d)** A left area of 0.10 is below one half, so $z$ is negative. The mirror area 0.90 gives $z\approx 1.28$, so $z=-1.28$. Then $x=50-1.28\times 4=$ **44.88 °C**.
>
> **(e)** If the readings are independent: $1-0.9599^3\approx 1-0.8845=$ **0.1155**. This could fail through a common cause, such as a heat source near the sensor that pushes all three readings up together. A normal shape for each reading does not make the readings independent.

> [!question] Transfer: a new case  
> File-save times have mean 20 ms and SD 15 ms. A colleague says, "Use the normal table." In 2,000 recorded saves, 130 took longer than 50 ms.
>
> 1. What does the bell claim for $P(T<0)$?
> 2. How many of 2,000 saves does the bell predict above 50 ms?
> 3. What should you conclude, and what could you report in place of the bell's answer?

> [!check]- Answer & Why
>
> 1. $z=(0-20)/15\approx -1.33$, so $P=1-0.9082=$ **0.0918**. The bell claims about 9% of saves take negative time, which is impossible.
> 2. $z=(50-20)/15=2.00$, so $P=1-0.9772=0.0228$. That predicts about **46** of 2,000.
> 3. The observed 130 is nearly three times the prediction. **The bell is a poor model here**, probably because the times are bounded below by 0 and have a long right tail `[Inference]`. Report the observed share, $130/2000=0.065$, as the estimate, and look at the histogram. Computing a z-score is still allowed ($z=2$ means 2 SDs above the mean), but turning it into 2.28% requires the normal shape.

### Retention Anchors

**Decision triggers**

| The question says | Do this |
| --- | --- |
| "At most" or "below" | Standardize, then $\Phi(z)$ |
| "More than" or "above" | $1-\Phi(z)$ |
| "Between" | $\Phi(b)-\Phi(a)$ |
| "Which value cuts off this share?" | Convert to left area, find $z$, then $x=\mu+z\sigma$ |
| "Which is more unusual?" | Compare z-scores, if both shapes are comparable bells |

**Invariants**

- Total area is 1, and half lies on each side of $\mu$.
- $\Phi(-z)=1-\Phi(z)$.
- The 68–95–99.7 pattern holds for every normal curve.
- Left area above 0.5 means $z>0$. Left area below 0.5 means $z<0$.

**Error traps**

- A z-score is a distance in SDs, not a probability.
- A mean and an SD do not establish a bell shape.
- The table gives left area, so check which side the question asks for.
- $P(\text{alarm}\mid\text{healthy})$ is not $P(\text{healthy}\mid\text{alarm})$.
- Bell-shaped readings are not automatically independent readings.
