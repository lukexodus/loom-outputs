## Peeking and Optional Stopping

### Advance Organizer

**Where this fits.** You know that running many tests raises the chance of at least one false alarm (ch06.it02, family-wise error). You also know that an analysis plan fixes your choices before the data arrive (ch05.it06). This unit joins the two: **checking one test again and again while the data arrive is also a form of many tests.**

**The problem it solves.** You are running an experiment, the results trickle in, and you want to know when you may stop.

**Words used in this unit**

| Term | Plain meaning |
| --- | --- |
| A/B test | Users are randomly assigned to version A or version B, and the two groups are compared |
| Arm | One of those two groups |
| Conversion | A user did the thing you care about, such as signing up |
| Batch | The next chunk of users to arrive |
| Look | A moment when you compute a p-value and could act on it |
| False alarm | Declaring a difference when there is none (a Type I error) |
| Optional stopping | Letting the results seen so far decide when to stop collecting |

> [!question] Entry Prediction  
> Versions A and B are **identical**: both convert 10% of users. You add 400 users per arm, test, and repeat up to 5 times. You stop and declare a winner the first time $p < 0.05$.
>
> In what fraction of such experiments will you declare a winner?  
> (a) about 5% (b) about 14% (c) about 23% (d) nearly all
>
> Write down your choice and one reason.

> [!check]- Answer & Why  
> **(b), about 14%.** Each look taken alone has about a 5% false-alarm rate, but you get five chances to trigger, so the total is well above 5%.
>
> It is not as high as (c). The value $1 - 0.95^5 \approx 23\%$ would apply to five **independent** tests. These looks reuse the same users (look 2 contains all of look 1), so they tend to agree with one another. Answer (d) needs far more than five looks.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one experiment with no real difference

This is experiment number 62 from the simulation further down. Both arms truly convert at 10%.

| Look | Users per arm | Conversions A | Conversions B | $z$ (B − A) | $p$ |
| --- | --- | --- | --- | --- | --- |
| 1 | 400 | 42 | 42 | 0.000 | 1.0000 |
| 2 | 800 | 93 | 68 | −2.078 | **0.0377** |
| 3 | 1200 | 127 | 102 | −1.737 | 0.0824 |
| 4 | 1600 | 155 | 156 | 0.060 | 0.9524 |
| 5 | 2000 | 187 | 193 | 0.324 | 0.7463 |

A person who stops at look 2 announces that "A beats B, $p = 0.038$". Had they continued, the gap would have vanished.

**Checking look 2 by hand**

1. **Pool the arms**, meaning combine them, because the null hypothesis says they share one rate: $(93+68)/1600 = 0.1006$.
2. **Find the standard error of the difference** with 800 users per arm: $\sqrt{0.1006 \times 0.8994 \times 2/800} = 0.01504$.
3. **Divide the observed difference by it**, to measure the gap in units of ordinary random noise: $z = (68-93)/800 \,/\, 0.01504 = -2.08$.
4. **Take the area in both tails** of the normal curve beyond 2.08: $p = 0.0377$.

The arithmetic is correct. The trouble lies in **why this particular moment was chosen**.

#### Run it: 20,000 experiments

Run this script and compare your output with the output below it. In the code, `math.erfc(abs(z) / math.sqrt(2))` is the two-tail normal area from step 4.

```python
import random, math

def p_value(a, b, n):
    """Two-sided z test: a and b conversions out of n users in each arm."""
    pooled = (a + b) / (2 * n)
    se = math.sqrt(pooled * (1 - pooled) * 2 / n)
    z = (b - a) / n / se
    return math.erfc(abs(z) / math.sqrt(2)), z

def one_test(rate_a, rate_b, looks=5, batch=400):
    a = b = n = 0
    path = []                      # one row per look
    for _ in range(looks):
        a += sum(random.random() < rate_a for _ in range(batch))
        b += sum(random.random() < rate_b for _ in range(batch))
        n += batch
        p, z = p_value(a, b, n)
        path.append((n, a, b, z, p))
    return path

def first_crossing(path, limits):
    for k, row in enumerate(path):
        if row[4] < limits[k]:     # p below this look's threshold
            return k
    return None

obf_z = [2.040 * math.sqrt(5 / k) for k in range(1, 6)]
rules = {
    "one look at the end": [0, 0, 0, 0, 0.05],
    "peek, stop if p<.05": [0.05] * 5,
    "Bonferroni p<.01":    [0.01] * 5,
    "Pocock p<.0158":      [0.0158] * 5,
    "O'Brien-Fleming":     [math.erfc(z / math.sqrt(2)) for z in obf_z],
}

def report(rate_a, rate_b, runs=20000, seed=7):
    random.seed(seed)
    paths = [one_test(rate_a, rate_b) for _ in range(runs)]
    print(f"A={rate_a} B={rate_b}")
    for name, lim in rules.items():
        hits = [first_crossing(p, lim) for p in paths]
        rej = sum(h is not None for h in hits) / runs
        avg_n = sum(2000 if h is None else paths[i][h][0]
                    for i, h in enumerate(hits)) / runs
        print(f"  {name:22s} declares a winner {rej:.3f}   avg users/arm {avg_n:.0f}")
    return paths

paths = report(0.10, 0.10)
print("cumulative false alarms by look:")
for k in range(5):
    c = sum(any(r[4] < 0.05 for r in p[:k+1]) for p in paths) / len(paths)
    s = sum(p[k][4] < 0.05 for p in paths) / len(paths)
    print(f"  look {k+1}: any so far {c:.3f}   this look alone {s:.3f}")
mins = sorted(min(r[4] for r in p) for p in paths)
print("5th percentile of the smallest p:", round(mins[int(0.05*len(mins))], 4))
report(0.10, 0.13, seed=8)
print("experiment 62 of the first set:")
for row in paths[62]:
    print("  n=%d A=%d B=%d z=%.3f p=%.4f" % row)
```

```text
A=0.1 B=0.1
  one look at the end    declares a winner 0.051   avg users/arm 2000
  peek, stop if p<.05    declares a winner 0.145   avg users/arm 1851
  Bonferroni p<.01       declares a winner 0.034   avg users/arm 1968
  Pocock p<.0158         declares a winner 0.050   avg users/arm 1951
  O'Brien-Fleming        declares a winner 0.051   avg users/arm 1986
cumulative false alarms by look:
  look 1: any so far 0.050   this look alone 0.050
  look 2: any so far 0.084   this look alone 0.050
  look 3: any so far 0.109   this look alone 0.051
  look 4: any so far 0.130   this look alone 0.052
  look 5: any so far 0.145   this look alone 0.051
5th percentile of the smallest p: 0.0157
A=0.1 B=0.13
  one look at the end    declares a winner 0.846   avg users/arm 2000
  peek, stop if p<.05    declares a winner 0.884   avg users/arm 1093
  Bonferroni p<.01       declares a winner 0.707   avg users/arm 1445
  Pocock p<.0158         declares a winner 0.763   avg users/arm 1354
  O'Brien-Fleming        declares a winner 0.836   avg users/arm 1551
experiment 62 of the first set:
  n=400 A=42 B=42 z=0.000 p=1.0000
  n=800 A=93 B=68 z=-2.078 p=0.0377
  n=1200 A=127 B=102 z=-1.737 p=0.0824
  n=1600 A=155 B=156 z=0.060 p=0.9524
  n=2000 A=187 B=193 z=0.324 p=0.7463
```

Read the two columns under "cumulative false alarms". **This look alone** stays near 5%. **Any so far** climbs from 5% to 14.5%. That climb is **error inflation from repeated looks**.

#### Representational: the path and the barriers

Each rule is a barrier. You declare a winner when the size of $z$, written $|z|$, goes above it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 370" role="img" font-family="sans-serif" font-size="13">  
<title>Experiment 62 against three stopping barriers (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="370" fill="`#ffffff`" />  
<text x="320" y="18" text-anchor="middle" fill="`#111111`" font-weight="bold">Experiment 62, no real difference (svg_diagram)</text>  
<line x1="70" y1="300" x2="610" y2="300" stroke="`#444444`" />  
<line x1="70" y1="30" x2="70" y2="300" stroke="`#444444`" />  
<g fill="`#111111`" text-anchor="end"><text x="62" y="304">0</text><text x="62" y="250">1</text><text x="62" y="196">2</text><text x="62" y="142">3</text><text x="62" y="88">4</text><text x="62" y="34">5</text></g>  
<g fill="`#111111`" text-anchor="middle"><text x="100" y="318">look 1</text><text x="220" y="318">look 2</text><text x="340" y="318">look 3</text><text x="460" y="318">look 4</text><text x="580" y="318">look 5</text></g>  
<text x="20" y="165" fill="`#111111`" transform="rotate(-90 20 165)" text-anchor="middle">size of z</text>  
<line x1="100" y1="194" x2="580" y2="194" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="7 4" />  
<line x1="100" y1="170" x2="580" y2="170" stroke="`#1f6fb2`" stroke-width="2" />  
<polyline points="100,54 220,126 340,158 460,177 580,190" fill="none" stroke="`#2e7d32`" stroke-width="2" stroke-dasharray="2 3" />  
<polyline points="100,300 220,188 340,206 460,297 580,283" fill="none" stroke="`#111111`" stroke-width="2.5" />  
<g fill="`#111111`"><circle cx="100" cy="300" r="4" /><circle cx="220" cy="188" r="6" /><circle cx="340" cy="206" r="4" /><circle cx="460" cy="297" r="4" /><circle cx="580" cy="283" r="4" /></g>  
<text x="232" y="212" fill="`#111111`">naive rule fires here</text>  
<g font-size="12"><line x1="90" y1="345" x2="120" y2="345" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="7 4" /><text x="126" y="349" fill="`#111111`">naive 1.96</text><line x1="220" y1="345" x2="250" y2="345" stroke="`#1f6fb2`" stroke-width="2" /><text x="256" y="349" fill="`#111111`">Pocock 2.41</text><line x1="355" y1="345" x2="385" y2="345" stroke="`#2e7d32`" stroke-width="2" stroke-dasharray="2 3" /><text x="391" y="349" fill="`#111111`">O'Brien-Fleming</text><line x1="510" y1="345" x2="540" y2="345" stroke="`#111111`" stroke-width="2.5" /><text x="546" y="349" fill="`#111111`">data</text></g>  
</svg>

The path pokes above the naive barrier once, at look 2. It never reaches either of the other two.

#### Abstract: the invariant rule

Let $z_k$ be the test statistic at look $k$, and $c_k$ the barrier at that look. With $K$ planned looks:

$$
P\big(|z_k| \ge c_k \text{ for at least one } k \le K \;\big|\; H_0\big) \le \alpha
$$

> **α belongs to the whole stopping procedure, not to any single look.**

Setting every $c_k = 1.96$ breaks this rule as soon as $K \ge 2$. **Pre-planned sequential thresholds** are barriers $c_k$, chosen before any data, that satisfy it. "Sequential" means the data are examined in stages.

### First-Principles Mechanism & Misconceptions

#### Why the false alarms pile up

1. When there is no real difference, $z$ still wanders up and down as batches arrive.
2. Each look is another chance to catch it far from zero.
3. The naive rule **stops at the first crossing**, so a later return toward zero can never overturn the claim.
4. "Crossed at some look" includes every experiment that crossed at the end, plus many that crossed earlier and came back.

More looks make it worse. These are standard values for equally spaced looks, using a two-sided 0.05 test at each:

| Number of looks | 1 | 2 | 3 | 5 | 10 | 20 |
| --- | --- | --- | --- | --- | --- | --- |
| Chance of at least one false alarm | 0.050 | 0.083 | 0.107 | 0.142 | 0.193 | 0.248 |

With no limit on the number of looks, the chance of eventually crossing approaches 1. Given enough patience, pure noise will produce $p < 0.05$.

#### Misconception 1: "Stopping once p < 0.05 is harmless efficiency"

**Predict.** If it were harmless, the naive rule would save users and still declare a false winner 5% of the time.

**Refute.** It saves some users (1851 per arm instead of 2000 when there is no effect), but the false-alarm rate is **14.5%**, nearly three times what was promised. Its higher detection rate with a real effect (0.884) is bought with those extra false alarms.

**Repair.** Stopping early can be efficient, but only with barriers strict enough that the *total* false-alarm rate is still 5%.

#### Misconception 2: "Peeking is safe if the data are never edited"

**Predict.** If honest data guaranteed an honest error rate, the script would report 5%.

**Refute.** The script never changes or deletes a single conversion, yet it reports 14.5%. The data are untouched. What depends on the data is **which moment becomes the final answer**.

**Repair.** A p-value assumes a particular procedure for collecting data. Fix that procedure, including when you stop, in advance.

**Would a permutation test fix it?** No. Shuffling the A/B labels on the look-2 data (20,000 shuffles, add-one rule) gives $p \approx 0.047$, close to the formula's 0.038. Both treat 800 users per arm as if that number had been fixed beforehand. Simulation helps only when it replays the **whole procedure**, including every look and the stopping rule, as the script does.

#### Repair: where the thresholds come from

**Worked derivation by simulation**

1. Simulate many experiments with **no** difference, because α is a promise about that situation.
2. In each, record the **smallest** p across all 5 looks. An experiment raises a false alarm at threshold $t$ exactly when this smallest value is below $t$.
3. Choose $t$ so that only 5% of the smallest values fall below it. That is their 0.05 quantile.
4. The script gives **0.0157**, close to the published value of 0.0158.

| Plan (5 equal looks, overall α = 0.05) | p threshold at looks 1 → 5 | Character |
| --- | --- | --- |
| Bonferroni | 0.01 at every look | Valid but stricter than needed, since looks overlap |
| Pocock | 0.0158 at every look | Same bar each time; easier to stop early |
| O'Brien–Fleming | 0.000005, 0.0013, 0.0085, 0.023, 0.041 | Very hard to stop early; final bar stays close to 0.05 |

#### Worked example: writing the plan

| Step | Decision | Why |
| --- | --- | --- |
| 1. Primary outcome | Sign-up rate, two-sided, α = 0.05 | Stops you switching outcomes later |
| 2. Smallest effect worth detecting | 10% → 13% | Determines how much data is worth collecting |
| 3. Maximum size | 2000 users per arm | A fixed test then has power of about 0.85 |
| 4. Looks | 5, after every 400 per arm | The barriers depend on number and timing |
| 5. Barriers | O'Brien–Fleming row above | Keeps power near the fixed design (0.836 vs 0.846) |
| 6. Actions | Cross a barrier: stop and reject. Finish without crossing: fail to reject | Leaves nothing to decide after seeing data |

```mermaid
flowchart TD
    A[Write plan: maximum size, looks, barriers] --> B[Collect next batch]
    B --> C[Compute p for all data so far]
    C --> D{p below this look's threshold?}
    D -- Yes --> E[Stop and reject the null]
    D -- No --> F{Was this the last planned look?}
    F -- No --> B
    F -- Yes --> G[Stop and fail to reject]
```

Applied to experiment 62: at look 2, $p = 0.0377$ is far above 0.0013, so you continue. No later look crosses either, and you correctly fail to reject.

#### Faded example

A plan has **4** equal looks. The thresholds are:

| Look | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| Pocock | 0.0182 | 0.0182 | 0.0182 | 0.0182 |
| O'Brien–Fleming | 0.00005 | 0.0042 | 0.019 | 0.043 |

The p-values, if all data were collected, would be 0.21, 0.012, 0.030, 0.038.

> [!question] Fill in the stops
>
> 1. The naive 0.05 rule stops at look ___.
> 2. The Pocock plan stops at look ___.
> 3. The O'Brien–Fleming plan stops at look ___.

> [!check]- Answer & Why
>
> 1. **Look 2**, since 0.012 < 0.05. This procedure does not hold α at 0.05.
> 2. **Look 2**, since 0.012 < 0.0182. The action matches the naive rule here, but it is justified because this barrier was built for four looks and fixed in advance.
> 3. **Look 4.** Look 2 fails (0.012 > 0.0042), look 3 fails (0.030 > 0.019), and look 4 passes (0.038 < 0.043).
>
> You follow the one plan you wrote down. Choosing between Pocock and O'Brien–Fleming after seeing these numbers would again let the data pick the rule.

#### Boundary conditions

| Situation | Does the warning apply? |
| --- | --- |
| You check that both arms are receiving users or that the page loads, without comparing outcomes | No. That look cannot trigger a claim |
| You view the A vs B difference but are truly bound to decide only at the planned size | No inflation, provided you never act on the early view |
| You stop early only to **give up**, never to declare a difference | False alarms do not rise, but power can fall |
| You planned 2000, got $p = 0.07$, and then add more users | **Yes.** Extending is optional stopping too |
| You add a look, or change the maximum size, midway | The table's barriers no longer apply |
| Very few conversions at an early look | The normal approximation is rough, so the barriers are less reliable |

Real harm is a separate matter: if version B is breaking things, stop it. Then report that you stopped early and why. Likewise, after any sequential test, report the look and the barrier along with the p-value, because that p-value alone no longer describes the procedure.

### Contrasting Cases

|  | Case 1: fixed size | Case 2: planned sequential | Non-example: naive peeking |
| --- | --- | --- | --- |
| When is size decided? | Before data | Maximum and looks fixed before data | By the results as they arrive |
| Bar at each look | 0.05, one look only | Stricter than 0.05 overall, as planned | 0.05 every time |
| False-alarm rate here | 0.051 | 0.050 to 0.051 | **0.145** |
| Can stop early? | No | Yes | Yes |

**The price of a valid early stop** (real effect, 10% vs 13%):

| Plan | Power | Average users per arm |
| --- | --- | --- |
| Fixed size | 0.846 | 2000 |
| O'Brien–Fleming | 0.836 | 1551 |
| Pocock | 0.763 | 1354 |
| Bonferroni | 0.707 | 1445 |

With the same maximum size, Pocock stops sooner on average but gives up more power. O'Brien–Fleming keeps nearly all the power and saves fewer users. No plan wins on both.

**A subtler non-example.** "We only add 50% more data when $p$ lands between 0.05 and 0.10." This sounds cautious, but simulation puts its false-alarm rate near **6%**. Adding 50% more after *any* non-significant result gives about **7.7%**. The original data already had their 5% chance to succeed, and the extension adds a second chance.

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> Each of five looks has a 5% false-alarm rate on its own. Explain why the naive procedure has about 14%, and why not 23%.

> [!check]- Answer & Why  
> The procedure raises a false alarm if **any** look crosses, and it keeps the first crossing. Different experiments cross at different looks, so the combined set is larger than the set crossing at any one look. It is below 23% because later looks contain the earlier data. The looks are not independent, and many experiments that cross once also cross at other looks.

> [!question] 2. Discrimination  
> Which procedures hold the false-alarm rate at or below 5%?  
> (A) Watch a dashboard daily, but test only at the planned size.  
> (B) Test daily and stop the first time $p < 0.05$.  
> (C) Five planned looks, rejecting only if $p < 0.01$.  
> (D) Test at the planned size, see $p = 0.07$, add users, test again at 0.05.  
> (E) Check daily and abandon the test if B looks unpromising. Otherwise test once at the planned size, and never declare a winner early.

> [!check]- Answer & Why  
> **A, C, and E.**  
> A: watching does not matter if it cannot change the decision rule.  
> C: this is Bonferroni. Five chances at 0.01 add up to at most 0.05.  
> E: abandoning can only remove chances to declare a winner.  
> B fails because it gives repeated chances at the full 0.05. D fails because the decision to collect more depended on the result.

> [!question] 3. Novel transfer  
> A clinic tests whether a new reminder message changes the rate of missed appointments. Its plan has 3 equal looks with a Pocock threshold of 0.0221 at each. The first look gives $p = 0.040$ and the second gives $p = 0.018$.  
> (i) What should the clinic do at each look?  
> (ii) Describe how you would check the value 0.0221 by simulation.

> [!check]- Answer & Why  
> (i) **Continue** after look 1, because 0.040 > 0.0221, even though it is below 0.05. **Stop and reject** at look 2, because 0.018 < 0.0221.  
> (ii) Simulate many experiments in which both messages have the same miss rate, using the clinic's batch sizes. Record the smallest of the three p-values in each. The 0.05 quantile of those values should be close to 0.022. Equivalently, the fraction of experiments with a smallest p below 0.0221 should be close to 5%.

> [!question] 4. Spiral link (ch05.it06)  
> After seeing $p = 0.03$ at 800 users, a colleague writes: "Our plan was to stop at 800." What should a real analysis plan have recorded, and why does writing it now not help?

> [!check]- Answer & Why  
> Before any data, it should record the primary outcome, the test, α, the maximum sample size, when the looks happen, the threshold at each look, and the action for each result.
>
> Writing it afterward does not help because the stopping point was chosen **using the result**. The text would describe 800 as fixed, but the procedure that produced the number was not. The honest course is to call this analysis exploratory and confirm it with a new, pre-planned experiment.

### Retention Anchors

**Primitives**

- **Optional stopping:** the results seen so far decide when collection ends.
- **Error inflation:** repeated looks at the same bar push the overall false-alarm rate above α.
- **Pre-planned sequential thresholds:** stricter per-look bars, fixed in advance, that keep the overall rate at α.

**Causal edges**

- More looks → more chances for noise to cross → more false alarms.
- Overlapping data → looks are dependent → inflation is slower than for independent tests.
- Stricter bars → valid early stopping → some cost in power for the same maximum size.

**Refuted misconceptions**

- "Stopping at p < 0.05 is just efficient." In this setup it raised false alarms from 5% to 14.5%.
- "Honest data make peeking safe." The data were untouched; the stopping moment depended on them.

**Next Steps**

- In the script, change to 10 looks of 200 users (also update the rule lists, which assume 5). Predict the naive false-alarm rate before running it.
- Next is unit ch06.it05, which continues with other ways a single p-value can mislead.
