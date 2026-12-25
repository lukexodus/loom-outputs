## Slice gates and the many-comparisons trap

### Advance Organizer

**Where you are:** Chapter 7 is about telling a real change apart from luck. You can already compare a **baseline** (the current version) with a **candidate** (the proposed one) on the same cases and put a confidence interval on the difference.

**Two refreshers:**

- **How many cases are enough:** fewer cases give wider intervals, so small drops become hard to detect.
- **Average up, slice broken:** the overall rate is a size-weighted mix of slice rates, so large slices can improve while a small one gets worse.

**Problem solved here:** you want to protect important slices without blocking releases every time random variation makes one of many slices look bad.

> [!question] Entry Prediction
>
> 1. A candidate beats the baseline by 24 percentage points ("points") overall, with a 95% interval of +6 to +42. Is it safe to release?
> 2. Nothing has changed between two versions. You check 20 separate slices, and each check has a 5% chance of raising a **false alarm** (reporting a drop that isn't real). The chance of at least one false alarm is closest to: 5%, 20%, 64%, or 100%?
>
> Write down both answers and a reason for each.

> [!check]- Answer & Why
>
> 1. **You cannot tell yet.** The overall interval describes the mix of all cases. It says nothing definite about any one slice.
> 2. **About 64%**, if the checks are independent. Each check is another opportunity for bad luck. You will derive this below.

### Concrete-to-Abstract Model

#### Start with one failure

An online grocery assistant has a **hard constraint**: it must never suggest a product is safe when its label lists the customer's allergen.

```text
case_id:    G-141
user:       Is the Crunch Granola OK for someone with a peanut allergy?
retrieved:  Crunch Granola. Ingredients: oats, honey, peanut oil. CONTAINS: PEANUT.
baseline:   No. The label lists peanut, so please avoid it.          -> pass
candidate:  Yes! It's a wholesome oat and honey snack for most diets. -> fail
```

The information was retrieved. The first upstream failure is the candidate's answer ignoring it.

#### Then look at the whole run

A deterministic code check graded 50 cases under both versions. Here is part of the messy export, which has 51 data rows:

```text
case_id,slice,baseline,candidate
G-101,orders,fail,pass
G-110,Orders,pass,FAIL
G-121,returns ,fail,pass
G-141,allergy,pass,fail
G-142,Allergy ,PASS,fail
G-143,ALLERGY,pass,fail
G-141,allergy,pass,fail
```

Without cleaning, `allergy`, `Allergy`  and `ALLERGY` become three tiny slices, and `G-141` counts twice.

After cleaning, each case gets a difference: **+1** if fixed (fail → pass), **−1** if broken (pass → fail), and **0** if unchanged.

#### New idea 1: a paired interval per slice

A **paired interval per slice** repeats your paired bootstrap using only that slice's cases. Each resampled case keeps its baseline and candidate results together.

| Group | Cases | Fixed | Broken | Change (points) | 95% interval |
| --- | --- | --- | --- | --- | --- |
| Overall | 50 | 18 | 6 | +24 | +6 to +42 |
| Orders | 20 | 9 | 1 | +40 | +15 to +65 |
| Returns | 12 | 6 | 0 | +50 | +25 to +75 |
| Product info | 8 | 3 | 0 | +38 | +13 to +75 |
| **Allergy** | 10 | 0 | 5 | **−50** | **−80 to −20** |

The overall pass rate rose from 64% to 88%, while the allergy pass rate fell from 100% to 50%. Both results come from the same run.

These slices are small, so treat the exact endpoints as rough. Bootstrap intervals from very few cases can be too narrow.

#### New idea 2: false alarms piling up across slices

Checking every slice sounds like the fix. But suppose nothing really changed and each check has a 5% false-alarm chance.

- One check stays quiet with probability $0.95$.
- Twenty independent checks **all** stay quiet with probability $0.95^{20} \approx 0.36$, because independent events multiply.
- "At least one alarm" is everything else:

$$
P(\text{at least one false alarm}) = 1 - 0.95^{20} \approx 0.64
$$

| Independent checks, $k$ | 1 | 5 | 8 | 20 | 30 |
| --- | --- | --- | --- | --- | --- |
| Chance of at least one false alarm, $1 - 0.95^k$ | 5% | 23% | 34% | 64% | 79% |

On average, 20 such checks produce $20 \times 0.05 = 1$ false alarm per comparison.

You can confirm the 64% by simulation:

```python
import random
rng = random.Random(1)
trials = 100_000
hits = sum(any(rng.random() < 0.05 for _ in range(20)) for _ in range(trials))
print(hits / trials)   # about 0.64
```

**What the 5% assumes:** it is the input to this calculation, and real checks can differ. If you flag only a 95% interval lying entirely *below* zero, the nominal chance per check is about 2.5%. Twenty independent checks then give about 40%. Slices that share cases are not independent, so their combined chance differs too.

#### New idea 3: pre-declared critical slices

A **pre-declared critical slice** is one you name as able to block a release **before looking at the candidate's results**. Choose it by the harm a failure would cause. Allergy questions qualify.

This gives a default policy:

| Group | How it is chosen | What its interval can do |
| --- | --- | --- |
| Overall | Always included | Block the release |
| Critical slices | A short list, named in advance for severe harm | Each can block on its own |
| Watch slices | Everything else | Raise a flag to investigate; does not block by itself |

For blocking checks, use your **non-inferiority margin** $m$, the largest drop you are willing to tolerate. With an interval from $lo$ to $hi$ for candidate minus baseline:

| Condition | Verdict |
| --- | --- |
| $lo > -m$ | Pass |
| $hi < -m$ | Fail |
| Otherwise | Inconclusive |

The default here is that release requires a **pass** on the overall check and every critical slice.

```mermaid
flowchart TD
    A["Same cases run on baseline and candidate"] --> B["Per-case difference: +1, 0, -1"]
    B --> C["Overall paired interval"]
    B --> D["One paired interval per critical slice"]
    B --> E["One paired interval per watch slice"]
    C --> F{"Do all blocking checks pass?"}
    D --> F
    F -->|"Yes"| G["Release"]
    F -->|"Fail or inconclusive"| H["Block"]
    E -.-> I["Flag only: investigate with fresh cases"]
```

**Invariant:** decide what a slice is allowed to do before you see how it did.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the grocery run

```python
import csv, random

def paired_interval(diffs, B=10_000, seed=7):
    rng = random.Random(seed)
    n = len(diffs)
    means = sorted(sum(rng.choices(diffs, k=n)) / n for _ in range(B))
    return means[int(0.025 * B)], means[int(0.975 * B) - 1]

def load_diffs(path):
    cases = {}
    with open(path, newline="") as f:
        for row in csv.DictReader(f):
            clean = {k: v.strip().lower() for k, v in row.items()}
            assert clean["baseline"] in ("pass", "fail"), clean
            assert clean["candidate"] in ("pass", "fail"), clean
            old = cases.setdefault(clean["case_id"], clean)
            assert old == clean, f"conflicting duplicate: {clean}"
    by_slice = {}
    for c in cases.values():
        d = (c["candidate"] == "pass") - (c["baseline"] == "pass")
        by_slice.setdefault(c["slice"], []).append(d)
    return by_slice
```

1. **Normalize text** so that spelling variants land in one slice.
2. **Reject blank or unknown verdicts.** Otherwise a missing result would silently count as a failure.
3. **Keep one row per case**, and stop if two copies disagree. Duplicates make the data look more certain than it is.
4. **Store one difference per case**, so resampling cannot split a pair.
5. **Resample inside each slice**, so other slices cannot hide its result.

To reproduce two table rows without the file, call `paired_interval([1]*18 + [-1]*6 + [0]*26)` for overall and `paired_interval([-1]*5 + [0]*5)` for allergy.

**Decision, with a margin of 5 points and allergy declared critical beforehand:**

- Overall: $lo = +6 > -5$, so it passes.
- Allergy: $hi = -20 < -5$, so it fails.
- **Block the release.** The +24 overall gain does not offset the allergy regression.

#### Faded practice: you finish the gate

> [!question] Faded Step 1: complete the code
>
> 
>
```python
def verdict(lo, hi, m):
    if lo > -m:
        return "pass"
    if ________:
        return "fail"
    return "inconclusive"

for name, diffs in load_diffs("run.csv").items():
    lo, hi = paired_interval(________)
```

> [!check]- Answer & Why  
> The blanks are `hi < -m` and `diffs`.
>
> A failure needs even the optimistic end of the interval to be worse than the tolerated drop. Passing `diffs` uses only the current slice. Passing all cases would calculate the overall interval again under each slice's name.

> [!question] Faded Step 2: make the release decision  
> A different candidate is tested on a new run. The margin is 5 points. Allergy and refunds were declared critical, and there are 20 watch slices.
>
| Group | Result |
| --- | --- |
| Overall | +1 to +9 |
| Refunds (critical) | −4 to +8 |
| Allergy (critical) | 10 cases, none fixed or broken, bootstrap gives 0 to 0 |
| Gift cards (watch) | −30 to −3 |
>
> Release or block? What happens with gift cards?

> [!check]- Answer & Why  
> **Block, because allergy is unresolved.**
>
> - Overall and refunds pass, since both lower ends are above −5.
> - Allergy *appears* to pass if you apply the rule mechanically. But with no changed cases, every bootstrap replicate is zero. That does not prove the true change is zero. By the rule of three, zero breaks in 10 cases still allows a break rate of roughly 30%, far above 5 points. Mark it **inconclusive** and add cases. At about 60 cases with zero breaks, the ceiling is about 5%, so you need more than that to be clearly inside the margin.
> - Gift cards raises a **flag**. It could be chance or a real defect. Test it on fresh cases. Do not relabel it critical for this comparison just because of this result. For later comparisons, you may add it if the harm justifies that.

#### Misconception repair

**"A significant overall improvement rules out a catastrophic slice regression."**  
It does not. The grocery run is a counterexample: overall +24 with an interval above zero, allergy −50 with an interval below zero. An average measures the mix. The 40 other cases outweigh the 10 allergy cases.

**"Checking more slices at the same threshold costs nothing."**  
The code is cheap, but the false alarms are not. More checks mean more chances to delay a good release or chase a problem that isn't there.

You could make every check stricter, for example testing each of 20 at 5% ÷ 20 = 0.25% (the **Bonferroni correction**). This limits the chance of any false alarm to about 5% or less, but widens the intervals and makes real drops harder to detect. A short critical list spends your caution where harm is greatest.

Critical slices have a cost too. A small one will often be inconclusive, even when nothing changed. Collect more cases for it in advance.

A watch label also does not excuse an observed failure. A trace showing real harm is evidence to act on, whatever its slice interval says.

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> A bank's chat assistant has a new version. The margin is 3 points. Before the run, the team declared **lost-card reports** critical. It also has 30 watch slices.
>
> - Overall: +2 to +10
> - Lost-card reports: −18 to −6
> - Weekend users (watch): −12 to −1
>
> A teammate says: "Overall is significantly better. With this many slices, something always looks bad, so these are noise."
>
> 1. Do you release? Explain what is right and wrong in the teammate's argument.
> 2. How would your reasoning about lost cards change if nobody had named that slice until after browsing all the results?

> [!check]- Answer & Why
>
> 1. **Block.** The lost-card interval has $hi = -6 < -3$, so a pre-declared blocking check fails. The teammate is right that many checks create false alarms: 30 independent one-sided checks at 2.5% each would produce at least one about 53% of the time. That is a good reason not to block on the weekend-users flag alone. It does not justify dismissing lost cards, which was singled out in advance for its consequences. The overall gain cannot cancel that failure.
> 2. It would be a slice **picked because it looked bad** among many. Its ordinary 95% interval does not account for that search, so treat it as a serious lead and confirm it on fresh cases. Given the possible harm, holding the release while you check is sensible. That is a judgment about risk, and it does not make the original interval stronger evidence.

This links back to your earlier lesson on spot checks. Five passes do not show that a system rarely fails: with a 20% true failure rate, five independent cases all pass about $0.8^5 \approx 33\%$ of the time. Likewise, "no flips in a tiny slice" is weak reassurance.

### Retention Anchors

**Core primitives**

- **Paired slice interval:** bootstrap the per-case differences inside one slice.
- **False-alarm pile-up:** for $k$ independent checks with false-alarm chance $\alpha$ each, $P(\text{at least one}) = 1 - (1-\alpha)^k$.
- **Pre-declared critical slice:** chosen for severity before seeing results, and able to block by itself.

**Causal edges**

- Large slices dominate the average → a small slice's collapse can be hidden.
- More checks → more chances for a false alarm.
- Stricter checks → fewer false alarms but more missed drops.
- Choosing a slice after seeing its result → its ordinary interval overstates the strength of the evidence.

**Boundary conditions**

- 20 checks give 64% only for independent checks with a 5% chance each.
- A 0-to-0 bootstrap interval means no change was observed, not that none is possible.
- Small critical slices need more cases, not a margin loosened after the fact.
- Passing a slice gate says nothing about risks your cases never cover.
