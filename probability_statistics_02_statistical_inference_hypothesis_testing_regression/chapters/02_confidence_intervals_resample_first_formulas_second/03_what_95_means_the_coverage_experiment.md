## What 95% Means: the Coverage Experiment

### Advance Organizer

In **ch01.it09** you took one sample and estimated its **standard error**, $s/\sqrt{n}$: how much the sample mean would typically vary from sample to sample. In **ch02.it02** you built a **percentile bootstrap interval**: resample your sample with replacement many times, then keep the middle 95% of the resampled means.

This unit asks what that "95%" is a percentage **of**. To find out, you will build a world where you already know the right answer, run the whole method 1,000 times, and count how often it succeeds.

| You already can | This unit adds | Next |
| --- | --- | --- |
| Build one interval | Measure how often the method works | Formula-based intervals |

> [!question] Entry Prediction  
> You sample 40 employees' commute times. Your 95% bootstrap interval for the mean commute is **[32.7, 38.0] minutes**.
>
> **1.** Which sentence is justified?
>
> - **A.** There is a 95% probability that the true mean is between 32.7 and 38.0.
> - **B.** 95% of future samples of 40 will have a mean between 32.7 and 38.0.
> - **C.** The method that made this interval is designed to capture the true mean in about 95% of repeated samples.
> - **D.** 95% of employees commute between 32.7 and 38.0 minutes.
>
> **2.** If you build 1,000 such intervals from 1,000 fresh samples, how many do you expect to contain the true mean? Write down a number.

> [!check]- Answer & Why  
> **1. C.** It describes the *method* over many uses. A treats one finished interval as if it were still random. B is about where other samples land. D is about individual people, but the interval is about an average.
>
> **2.** "About 950" is the sensible design target. In the run below the answer is **931**. The "95%" printed on a method is what it aims for, and you have to check what it actually delivers.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: play the role of someone who knows the truth

Create a **population** of 10,000 commute times. Because you hold the whole list, you can compute its mean exactly: $\mu = 35.85$ minutes. This is the **parameter**.

Now pretend to be an analyst who does not know $\mu$:

1. Draw a simple random sample of 40 commutes.
2. Build a 95% percentile bootstrap interval $[L, U]$.
3. Step back into the all-knowing role and check: is $L \le 35.85 \le U$? If yes, it is a **capture** (hit). If no, it is a **miss**.
4. Repeat with a fresh sample, 1,000 times.

```mermaid
flowchart TD
    P["Known population, true mean μ is fixed"] --> S["Draw a fresh sample of n"]
    S --> B["Resample that sample B times"]
    B --> I["One interval from L to U"]
    I --> C{"Is μ inside?"}
    C -->|yes| H["Record 1"]
    C -->|no| M["Record 0"]
    H --> R["Repeat R times, starting with a fresh sample"]
    M --> R
    R --> V["Coverage estimate = share of 1s"]
```

#### Run it

You only need to run this script and audit it. It takes about a minute. Cases B, C and D are explained later.

```python
import random, math, bisect

def interval(sample, B, rng):          # percentile bootstrap, as before
    n = len(sample)
    boots = sorted(sum(rng.choices(sample, k=n)) / n for _ in range(B))
    return boots[int(0.025 * B)], boots[int(0.975 * B) - 1]

def experiment(population, frame, n, R=1000, B=2000, seed=1):
    rng = random.Random(seed)
    mu = sum(population) / len(population)          # the parameter
    results = []
    for r in range(R):
        sample = rng.sample(frame, n)               # fresh sample
        lo, hi = interval(sample, B, rng)           # fresh interval
        results.append((lo, hi, lo <= mu <= hi))    # did it capture mu?
    return mu, results

def report(name, mu, results):
    R = len(results)
    hits = sum(hit for lo, hi, hit in results)
    c = hits / R
    mc_se = math.sqrt(c * (1 - c) / R)
    width = sum(hi - lo for lo, hi, hit in results) / R
    print(f"{name}: mu={mu:.2f} hits={hits}/{R} coverage={c:.3f} "
          f"mc_se={mc_se:.4f} avg_width={width:.2f}")

maker = random.Random(2026)
commutes = [maker.gammavariate(9, 4) for _ in range(10000)]
skewed = [maker.lognormvariate(3, 1.5) for _ in range(10000)]
short_only = [x for x in commutes if x < 45]

mu, A = experiment(commutes, commutes, 40)
report("A", mu, A)
report("B", *experiment(commutes, commutes, 160))
report("C", *experiment(skewed, skewed, 15))
report("D", *experiment(commutes, short_only, 40))

print("A in blocks of 100:",
      [sum(hit for lo, hi, hit in A[i:i+100]) for i in range(0, 1000, 100)])
report("A, new seed", *experiment(commutes, commutes, 40, seed=2))

# Where do FUTURE sample means land, relative to A's intervals?
rng = random.Random(7)
future = sorted(sum(rng.sample(commutes, 40)) / 40 for _ in range(10000))
share = [(bisect.bisect_right(future, hi) - bisect.bisect_left(future, lo)) / 10000
         for lo, hi, hit in A]                     # fast count of means inside
print(f"future means inside: average={sum(share)/1000:.3f} "
      f"lowest={min(share):.3f} highest={max(share):.3f}")
for k in (14, 28, 31):
    lo, hi, hit = A[k-1]
    print(f"interval {k}: [{lo:.2f}, {hi:.2f}] captured={hit} future={share[k-1]:.3f}")

# Same sample, three different bootstrap seeds
s = random.Random(1).sample(commutes, 40)
for b in (11, 12, 13):
    lo, hi = interval(s, 2000, random.Random(b))
    print(f"bootstrap seed {b}: [{lo:.2f}, {hi:.2f}]")
```

Printed output:

```text
A: mu=35.85 hits=931/1000 coverage=0.931 mc_se=0.0080 avg_width=7.17
B: mu=35.85 hits=942/1000 coverage=0.942 mc_se=0.0074 avg_width=3.67
C: mu=63.08 hits=719/1000 coverage=0.719 mc_se=0.0142 avg_width=99.90
D: mu=35.85 hits=22/1000 coverage=0.022 mc_se=0.0046 avg_width=4.69
A in blocks of 100: [94, 89, 92, 96, 98, 94, 93, 96, 89, 90]
A, new seed: mu=35.85 hits=929/1000 coverage=0.929 mc_se=0.0081 avg_width=7.22
future means inside: average=0.815 lowest=0.057 highest=0.991
interval 14: [30.37, 37.15] captured=True future=0.755
interval 28: [37.48, 44.79] captured=False future=0.193
interval 31: [35.52, 42.43] captured=True future=0.561
bootstrap seed 11: [32.61, 38.06]
bootstrap seed 12: [32.60, 38.10]
bootstrap seed 13: [32.60, 38.19]
```

#### Representational: see the intervals

Each horizontal line is one interval from case A. The dashed vertical line is the truth, which never moves. Repetitions 21–40 are shown because they include two misses.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 470" role="img" aria-label="(svg_diagram) Twenty intervals against a fixed true mean" font-family="sans-serif" font-size="12">  
<title>(svg_diagram) Twenty intervals against a fixed true mean</title>  
<text x="320" y="18" text-anchor="middle" fill="#888">(svg_diagram) The intervals move; μ = 35.85 stays put</text>  
<line x1="296" y1="36" x2="296" y2="430" stroke="#888" stroke-width="2" stroke-dasharray="6 4" />  
<g stroke="`#3b82f6`" stroke-width="3">  
<line x1="184" y1="50" x2="393" y2="50" /><line x1="169" y1="69" x2="404" y2="69" /><line x1="195" y1="107" x2="442" y2="107" /><line x1="244" y1="126" x2="439" y2="126" /><line x1="209" y1="145" x2="419" y2="145" /><line x1="112" y1="164" x2="314" y2="164" /><line x1="148" y1="202" x2="322" y2="202" /><line x1="238" y1="221" x2="502" y2="221" /><line x1="286" y1="240" x2="493" y2="240" /><line x1="202" y1="259" x2="402" y2="259" /><line x1="235" y1="278" x2="427" y2="278" /><line x1="289" y1="297" x2="482" y2="297" /><line x1="166" y1="316" x2="377" y2="316" /><line x1="225" y1="335" x2="439" y2="335" /><line x1="167" y1="354" x2="373" y2="354" /><line x1="190" y1="373" x2="369" y2="373" /><line x1="223" y1="392" x2="436" y2="392" /><line x1="258" y1="411" x2="531" y2="411" />  
</g>  
<g stroke="`#dc2626`" stroke-width="5">  
<line x1="114" y1="88" x2="286" y2="88" /><line x1="344" y1="183" x2="564" y2="183" />  
</g>  
<g fill="#888">  
<text x="30" y="54">21</text><text x="30" y="92">23</text><text x="30" y="187">28</text><text x="30" y="415">40</text>  
<text x="575" y="187">miss</text><text x="65" y="92">miss</text>  
<text x="120" y="448" text-anchor="middle">30</text><text x="270" y="448" text-anchor="middle">35</text><text x="420" y="448" text-anchor="middle">40</text><text x="570" y="448" text-anchor="middle">45</text>  
<text x="320" y="466" text-anchor="middle">commute time (minutes)</text>  
</g>  
<line x1="60" y1="430" x2="600" y2="430" stroke="#888" />  
</svg>

#### Abstract: the invariant rule

**Coverage** is the long-run fraction of intervals that contain the true parameter $\theta$ (any parameter; here $\mu$) when the *whole procedure*, sampling included, is repeated:

$$
\text{coverage} = P(L \le \theta \le U)
$$

Here $L$ and $U$ are random because they depend on which sample you drew. $\theta$ is fixed.

The **confidence level** (95%) is the coverage the method aims for. The coverage is what it actually achieves under particular conditions.

The **repeated-sampling interpretation** is this reading of "95%": it rates a procedure across many possible samples. It does not rate one finished interval.

---

### First-Principles Mechanism & Misconceptions

#### Worked Example: count captures by hand

Take repetitions 21–30. A capture needs $L \le 35.85 \le U$.

| Rep | $L$ | $U$ | Capture? |
| --- | --- | --- | --- |
| 21 | 32.12 | 39.09 | 1 |
| 22 | 31.64 | 39.45 | 1 |
| 23 | 29.79 | 35.53 | **0** (ends below μ) |
| 24 | 32.52 | 40.72 | 1 |
| 25 | 34.12 | 40.62 | 1 |
| 26 | 32.95 | 39.96 | 1 |
| 27 | 29.72 | 36.45 | 1 |
| 28 | 37.48 | 44.79 | **0** (starts above μ) |
| 29 | 30.93 | 36.73 | 1 |
| 30 | 33.94 | 42.74 | 1 |

**Step 1: average the 0s and 1s.** This works because a share of successes is the mean of 0/1 values.

$$
\hat c = \frac{1}{R}\sum_{r=1}^{R} h_r = \frac{8}{10} = 0.80
$$

Here $h_r$ is 1 for a capture and 0 for a miss, and the hat on $\hat c$ means "estimated".

**Step 2: ask how much to trust 0.80.** Only 10 repetitions were counted. A different 10 would give a different share. This wobble from running a simulation a limited number of times is **Monte Carlo error**.

**Step 3: size it.** $\hat c$ is a proportion, so use the standard error of a proportion, with $R$ (repetitions) as the count:

$$
\text{MC SE} = \sqrt{\frac{\hat c\,(1-\hat c)}{R}} = \sqrt{\frac{0.8 \times 0.2}{10}} \approx 0.126
$$

**Step 4: conclude.** The uncertainty is about 13 percentage points. Ten intervals cannot tell 80% apart from 93%. With $R = 1000$ the MC SE shrinks to 0.8 points.

The blocks of 100 show this directly: the same method scored anywhere from 89 to 98.

> [!question] Faded Example  
> **Step 1 (done for you):** the truth is $\mu = 35.85$.
>
> **Step 2:** mark each interval 1 or 0: rep 23 [29.79, 35.53]; rep 31 [35.52, 42.43]; rep 34 [35.63, 42.06].
>
> **Step 3:** the second block of 100 had 89 captures. Compute $\hat c$ and its MC SE.
>
> **Step 4:** the full run gave 0.931. Does this block contradict it?

> [!check]- Answer & Why  
> **Step 2:** 0, 1, 1. Reps 31 and 34 start just below 35.85, so they capture it. Near misses and near hits are still counted strictly as 1 or 0.
>
> **Step 3:** $\hat c = 0.89$ and $\sqrt{0.89 \times 0.11 / 100} \approx 0.031$.
>
> **Step 4:** No. The gap is 0.041, only about 1.3 MC SEs, which is ordinary wobble for 100 repetitions.

#### Three different wobbles, three different knobs

| Knob | What it counts | Raising it reduces | Evidence above |
| --- | --- | --- | --- |
| $n$ | observations in a sample | uncertainty about $\mu$ (narrower interval) | width 7.17 → 3.67 from $n=40$ to $160$ |
| $B$ | resamples per interval | wobble in one interval's endpoints | upper end 38.06, 38.10, 38.19 |
| $R$ | repetitions of the whole experiment | wobble in the measured coverage | blocks of 100 range 89–98 |

Raising $B$ or $R$ costs only computer time, but adds no information about commutes. To halve MC SE you need 4 times as many repetitions.

**Is 93.1% just Monte Carlo error?** The gap from 95% is 1.9 points, about 2.4 MC SEs, and a new seed gave 92.9%. The better explanation is that this bootstrap method falls somewhat short of its label at $n=40$ on this mildly skewed population.

#### Misconception 1: "This interval has a 95% probability of holding the true value"

**Predict.** Interval 28 is [37.48, 44.79] and $\mu = 35.85$. What is the probability that this interval contains $\mu$?

**Refute.** It does not contain it. The sample is drawn, the endpoints are fixed numbers and $\mu$ is a fixed number. An analyst holding interval 28 would not *know* it had missed, and would have used the same "95%" wording as everyone else.

A second case shows how far off the misreading can be. A checker reports whether a machine is set to "low" or "high". It is right 95% of the time **whatever the true setting**, so its one-word answer has 95% coverage. Suppose also that 99% of machines are set low. For 2,000 machines:

|  | Says "low" | Says "high" | Total |
| --- | --- | --- | --- |
| Truly low | 1,881 | 99 | 1,980 |
| Truly high | 1 | 19 | 20 |
| Total | 1,882 | 118 | 2,000 |

When it says "high", the chance it is right is $19/118 \approx 16\%$, not 95%.

**Repair.** To get a probability about the parameter after seeing the data, you must also state how plausible each value was *beforehand* (here, 99% low). That starting statement is called a **prior**, and models that use one are called **Bayesian**. The bootstrap interval uses no prior, so it cannot supply that probability.

Say instead: *"This interval came from a method that aims to capture the true mean in 95% of repeated samples. I don't know whether this one is a capture."*

#### Misconception 2: "95% of future sample means will land in this interval"

**Predict.** For a typical interval in case A, what share of new samples of 40 have means inside it?

**Refute.** The average is **81.5%**, not 95%. It depends heavily on which interval you hold: from 5.7% to 99.1%. Interval 31 captured $\mu$, yet only 56.1% of future means fall in it.

**Repair: why it happens.** Your interval is centred near *your* sample mean, which is itself off from $\mu$. Future means scatter around $\mu$, not around your mean. The distance between two independent sample means contains two doses of sampling variability, and variances add (even for a difference):

$$
\text{Var}(\bar x_{new} - \bar x_{old}) = \frac{\sigma^2}{n} + \frac{\sigma^2}{n} = \frac{2\sigma^2}{n}
$$

Its standard deviation is $\sqrt{2} \approx 1.41$ times the standard error of one mean. The interval is sized to reach from one sample mean to $\mu$, which is a shorter typical distance than from one sample mean to another.

---

### Contrasting Cases

| Case | What changed | Coverage | Avg width | Lesson |
| --- | --- | --- | --- | --- |
| **A** | mild skew, $n=40$ | 93.1% | 7.17 | close to the label |
| **B** | same, $n=160$ | 94.2% | 3.67 | much narrower, capture rate still near 95% |
| **C** | strong skew, $n=15$ | 71.9% | 99.90 | the label says 95%, the delivery is far lower |
| **D** (violation) | longest commutes can never be sampled | 2.2% | 4.69 | narrow and almost always wrong |

Compare widths within the same population only. C uses a different one.

**Why C fails.** Most samples of 15 contain none of the rare, huge values. Those samples give intervals that sit too low and are too short, and resampling cannot invent values the sample never saw. Of the 281 misses, 280 lay entirely below $\mu$ (a count from the same run, not printed by the script).

**Why D fails.** Only commutes under 45 minutes can be chosen, which removes about 20% of the population. The intervals home in on the mean of the wrong group, about 31.3 instead of 35.85. This is **bias**. A larger $n$ would tighten the intervals around the wrong value.

**Non-example of coverage.** The 81.5% "future means inside" figure is a real, computable percentage, but it is not coverage. Coverage always asks whether the interval contains the **parameter**.

**When the 95% label is a reasonable guide, and when it breaks:**

| Reasonable when | Breaks when |
| --- | --- |
| Sample is randomly drawn from the population you care about | Some part of the population is excluded or over-picked (D) |
| Draws are independent | Observations are clumped, so effective sample size is below $n$ |
| $n$ is large enough for the skew | Small $n$ with strong skew (C) |
| The parameter exists | Heavy tails so extreme there is no mean |

With real data you get one interval and never see "hit" or "miss". You cannot read a failure like D off the interval. You have to check how the data were collected.

---

### Exit Check (Unassisted Production)

Answer in writing before opening any key.

> [!question] 1. Mechanism recall  
> In two or three sentences: what is random in the coverage experiment, what is fixed, and what does "95%" describe?

> [!check]- Answer & Why  
> The sample is random, so the endpoints $L$ and $U$ vary between repetitions. The parameter is fixed. "95%" is the targeted long-run share of intervals, from repeating the whole procedure, that contain the parameter.
>
> **Check yourself:** if your answer has the true mean "falling into" the interval at random, reverse it. The interval moves and the target stays.

> [!question] 2. Discrimination: which knob, $n$, $B$ or $R$?
>
> - **(a)** Rerunning the bootstrap on the same data with a new seed shifts the endpoints noticeably.
> - **(b)** The interval is too wide to support a decision.
> - **(c)** You measured coverage of 0.94 with $R = 200$ and want to know whether it is really below 0.95.

> [!check]- Answer & Why  
> **(a) $B$.** The data are unchanged, so the movement comes from resampling.
>
> **(b) $n$.** Only more observations add information about the population. More resamples would just compute the same wide interval more steadily.
>
> **(c) $R$.** The MC SE is about $\sqrt{0.94 \times 0.06/200} \approx 0.017$, larger than the 0.01 gap you are trying to see.

> [!question] 3. Novel transfer  
> A team tests a "95%" bootstrap interval for a **median** delivery time on a known population. It captures the true median in 352 of 400 repetitions.
>
> - **(a)** Estimate coverage and MC SE.
> - **(b)** Is the shortfall plausibly just Monte Carlo error?
> - **(c)** How many repetitions would halve the MC SE?
> - **(d)** A manager applies the method to ratings from customers who *chose* to reply and says, "95% chance the true median is in here." Give two separate objections.

> [!check]- Answer & Why  
> **(a)** $\hat c = 352/400 = 0.88$, and MC SE $= \sqrt{0.88 \times 0.12/400} \approx 0.016$.
>
> **(b)** Hardly. The 0.07 gap is more than 4 MC SEs. Under these conditions the method undercovers.
>
> **(c)** 1,600, because MC SE shrinks with $\sqrt{R}$.
>
> **(d)** First, 95% rates the procedure, not this one interval, and a probability about the median itself would need a prior. Second, people who choose to reply are not a simple random sample, so even the procedure's 95% is unsupported. The delivery-time simulation also says nothing direct about coverage for ratings.

> [!question] 4. Spiral link  
> In case A, one sample of $n = 40$ has $s = 12$.
>
> - **(a)** Name the population, sample, parameter and statistics.
> - **(b)** Compute the estimated standard error of the sample mean.
> - **(c)** How is it different from the MC SE of 0.008? Which one changes if you raise $R$ to 4,000?

> [!check]- Answer & Why  
> **(a)** Population: the 10,000 commutes. Sample: the 40 drawn. Parameter: $\mu = 35.85$. Statistics: $\bar x$, $s$, $L$ and $U$, all computed from the sample.
>
> **(b)** $12/\sqrt{40} \approx 1.90$ minutes.
>
> **(c)** 1.90 describes how much a sample mean varies, in minutes. 0.008 describes how precisely the simulation has measured coverage, as a proportion. Raising $R$ to 4,000 cuts the MC SE to about 0.004 and leaves the standard error of the mean alone.

**Gate:** move on only if you can answer 1 and 3(d) without looking. If not, redraw the loop diagram from memory and say which quantities change on each pass.

---

### Retention Anchors

**Primitives**

- **Coverage:** long-run share of intervals that contain the true parameter.
- **Confidence level:** the coverage a method aims for. Actual coverage can differ.
- **Repeated-sampling interpretation:** "95%" rates the procedure, not one result.
- **Monte Carlo error:** wobble from finitely many simulation repetitions, with MC SE $= \sqrt{\hat c(1-\hat c)/R}$.

**Causal edges**

- Fresh sample → new endpoints → capture or miss of a fixed target.
- More $n$ → narrower interval. More $B$ → steadier endpoints. More $R$ → sharper coverage estimate.
- Small $n$ with strong skew, or biased sampling → actual coverage below the label.

**Refuted**

- ✗ "This interval has a 95% probability of holding the truth." → A finished interval hit or missed. A probability about the parameter needs a prior.
- ✗ "95% of future sample means will land here." → Both your mean and the future mean wobble. Here the average share was 81.5%.

**Next (ch02.it04):** formula-based intervals. The same coverage experiment lets you audit any of them.
