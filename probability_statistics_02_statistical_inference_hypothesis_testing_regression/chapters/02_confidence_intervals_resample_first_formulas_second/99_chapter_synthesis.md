## Chapter 2 Synthesis: Confidence Intervals: Resample First, Formulas Second

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    POP["Population with an unknown true value"] --> SAMP["One sample of n observations"]
    DES["Data collection: representative? independent?"] --> SAMP
    SAMP --> EST["Estimate: mean, proportion, maximum"]
    EST --> Q{"How far could it move with another sample?"}

    Q --> BOOT["Resample with replacement"]
    Q --> FORM["Formula: estimate ± critical value × SE"]
    Q --> MOD["Parametric bootstrap: simulate from a fitted model"]

    BOOT --> PCT["Bootstrap SE and percentile interval"]
    FORM --> TINT["Mean: t interval with n − 1 df"]
    FORM --> PROP["Proportion: add 2 and 2 when counts are few (95%)"]
    MOD --> CONV["Convert simulations into a statement about the parameter"]

    PCT --> COV["Coverage experiment: many fresh samples from a known truth"]
    TINT --> COV
    PROP --> COV
    CONV --> COV

    COV --> CHECK{"Actual coverage close to the label?"}
    CHECK -->|"Yes"| REP["Report estimate, interval, level and n"]
    CHECK -->|"No"| WHY["Check: small n, skew, bias, dependence, edge statistic, wrong model"]
    WHY --> FIX["Change the method, resampling unit or data collection"]
```

**The chapter in one sentence:** an interval comes from imagining repeated sampling, and it is only as good as that imitation of how your data really arose.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | What goes wrong if you swap them |
| --- | --- | --- | --- |
| **SD of the data** vs **SE of the estimate** | describing how individual values vary | describing how the estimate varies between samples | You overstate or understate the uncertainty |
| **Interval for a mean** vs **quantiles of the data** | asking about the population average | asking where individual values fall | You claim most individuals sit in a narrow band |
| **Percentile bootstrap** vs **t interval** | the statistic has no handy formula and the sample represents the population well | estimating a mean from independent, roughly normal data | Either can under-cover with small, skewed samples |
| **t critical value** vs **1.96** | σ is estimated by s | σ is known, or n is large enough that t is close to 1.96 | Using 1.96 at small n gives intervals that are too narrow |
| **Wald** vs **plus-four** proportion interval | successes and failures are both plentiful | either count is small (95% interval) | Wald can collapse to zero width or under-cover |
| **Ordinary** vs **cluster resampling** | rows are independent | rows come in related groups | Treating related rows as independent usually makes intervals too narrow |
| **Ordinary** vs **parametric bootstrap** | you trust the sample as a stand-in | you have a believable model, such as for an edge value | The first cannot pass the observed edge; the second fails if the model is wrong |
| **More n** vs **more B** vs **more R** | you want more information (n) | you want steadier endpoints (B) or a sharper coverage estimate (R) | Extra computing is mistaken for extra evidence |
| **Confidence level** vs **actual coverage** | stating what the method aims for | stating what it achieves in a given setting | A "95%" label is trusted without support |

### Interleaved Practice Set

> [!question] Problem 1: The delivery report  
> A shop records 16 randomly chosen, independent delivery times. The mean is 32.0 minutes and s = 12.0 minutes. The times are somewhat right-skewed. A bootstrap with B = 10,000 gives an SE of 2.9 and a 95% percentile interval of (26.9, 38.3). The t critical value for 15 df is 2.131.
>
> 1. Compute the 95% t interval.
> 2. Is the gap between the bootstrap SE and the formula SE a sign of a bug?
> 3. The manager says, "95% of deliveries take 26.9 to 38.3 minutes." Fix this.
> 4. Would B = 1,000,000 narrow the interval?

> [!check]- Answer & Why
>
> 1. SE = 12.0 / √16 = 3.0. The margin is 2.131 × 3.0 = 6.39, so the interval is about **(25.6, 38.4)**.
> 2. **No.** 2.9 and 3.0 are close. The bootstrap SE of a mean tends to run slightly below s/√n, especially at small n.
> 3. The interval is about the **mean** delivery time. A suitable wording is: "We estimate the mean delivery time as 26.9 to 38.3 minutes, using a 95% method." Individual deliveries vary much more.
> 4. **No steady narrowing.** A larger B makes the endpoints more stable but adds no data.
>
> With a small, skewed sample, report either interval with a warning that actual coverage may be below 95%.

> [!question] Problem 2: A perfect test run  
> A team tests 40 randomly chosen chargers and finds 0 defective. One analyst reports a bootstrap interval of (0, 0) and says, "Two methods agree, because the Wald formula also gives (0, 0). The defect rate is zero."
>
> Explain the mistake and give a better 95% interval.

> [!check]- Answer & Why  
> Every value in the sample is "not defective," so **every resample** has 0 defects. The Wald formula has an SE of 0 for the same data. The two methods share one blind spot, so their agreement proves nothing.
>
> Add 2 defects and 2 non-defects:
>
> - Adjusted proportion: 2 / 44 = 0.045
> - SE: √(0.045 × 0.955 / 44) ≈ 0.031
> - Interval: 0.045 ± 1.96 × 0.031 = (−0.016, 0.107)
>
> A proportion cannot be negative, so report about **(0, 0.107)**, along with x = 0 and n = 40. Defect rates of several percent remain compatible with this result. The four added observations are a calculation device, not real tests.

> [!question] Problem 3: Twelve classrooms  
> A researcher surveys 600 students from 12 randomly chosen classrooms. Students in the same classroom tend to answer alike. She bootstraps individual students to get a 95% interval for the mean score. A simulation that copies this design finds that the method captured the truth in 810 of R = 1,000 repetitions.
>
> 1. Is 81% explained by simulation wobble?
> 2. What should she change?
> 3. Would surveying more students in the same 12 classrooms solve it?

> [!check]- Answer & Why
>
> 1. **No.** The Monte Carlo SE is √(0.81 × 0.19 / 1,000) ≈ 0.012. The value 0.95 is more than 11 of these SEs above 0.81.
> 2. Resample **whole classrooms** with replacement, keeping each chosen classroom's students together. Then rerun the coverage experiment.
> 3. **Not by much.** It adds information about those classrooms but no new independent classrooms. With only 12 groups, even the cluster bootstrap may under-cover.

> [!question] Problem 4: The suspicious simulation  
> A student draws samples of size 8 from a normal population and uses x̄ ± 1.96 × s/√8. Over R = 2,000 repetitions, coverage is 0.906. He suspects too few repetitions. The t critical value for 7 df is 2.365.
>
> 1. What is the real cause?
> 2. What will raising R do?
> 3. After fixing the method, may he say one finished interval has a 95% chance of containing μ?

> [!check]- Answer & Why
>
> 1. **The critical value is too small.** σ is estimated by s from only 8 values, so the t-score has thicker tails than the normal curve. Use 2.365, which makes each interval about 21% wider.
> 2. It sharpens the estimate of the flawed method's coverage. The current Monte Carlo SE is about 0.0065, so 0.906 is already far below 0.95. A larger R will not repair the method.
> 3. **No.** The 95% describes the procedure across repeated samples. A finished interval either contains μ or does not.

### Novel Transfer Challenge

> [!question] The scooter fleet  
> A city's rental scooters are numbered from 1 up to an unknown highest number N, with none missing. You spot 10 scooters, and the largest number you see is 187. Assume at first that each sighting is an independent random pick from the whole fleet.
>
> 1. A friend bootstraps the 10 numbers to get a percentile interval for N. Why will it fail?
> 2. Design a better method. Use this fact for a smooth approximation: for 10 uniform draws, the middle 95% of the ratio (sample maximum ÷ N) runs from about 0.692 to 0.997.
> 3. How would you check the method's coverage?
> 4. You then learn that all 10 scooters were seen outside a depot that releases newly numbered scooters. What changes?

> [!check]- Answer & Why  
> **1. The bootstrap has a hard ceiling.** No resample can exceed 187. About 1 − 0.9¹⁰ ≈ 65% of resamples have a maximum of exactly 187. The interval's upper end will be 187, although N could easily be larger.
>
> **2. Use a parametric bootstrap.**
>
> - Fit a uniform model, starting with a highest number of 187.
> - Simulate many samples of 10 and record each maximum divided by 187.
> - Find the middle 95% of those ratios, about 0.692 to 0.997.
> - **Convert** to a statement about N: 187 / 0.997 to 187 / 0.692, or about **(187, 270)**.
>
> Taking percentiles of the simulated maxima themselves would repeat the failure, since none exceeds 187. The conversion step matters.
>
> **3. Run a coverage experiment.** Choose a known N, such as 250. Repeatedly draw 10 scooter numbers, build a new interval each time and count how often it contains 250. Try several values of N, and report the Monte Carlo SE. Coverage should be near 95%, though whole-number serials make the smooth method approximate.
>
> **4. The sampling assumption fails.** Depot sightings favor high numbers, so they do not represent the fleet. The 95% claim is no longer supported. More simulations or resamples cannot repair this. Collect sightings by a method that gives scooters across the fleet a fair chance of selection, or model the depot's selection process if you have information about it.
