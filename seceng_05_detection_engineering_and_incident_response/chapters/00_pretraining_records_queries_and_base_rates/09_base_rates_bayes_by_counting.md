## Base Rates: Bayes by Counting

### Advance Organizer

**Position.** Chapter 0, unit 9. You can already sort each alert decision into one of four outcomes. This unit predicts **how trustworthy an alert will be** before a rule is deployed.

**Refresher (ch00.it08).** Each event is a true positive (TP: attack, alerted), false positive (FP: harmless, alerted), false negative (FN: attack, silent) or true negative (TN: harmless, silent). Precision is $TP/(TP+FP)$ and recall is $TP/(TP+FN)$.

**Refresher (rearranging).** Apply the same operation to both sides of an equation until the unknown stands alone.

**Terms used here:**

| Term | Plain meaning |
| --- | --- |
| Detector | A rule that reads an event and either alerts or stays silent |
| Benign | Harmless |
| Prevalence (base rate) | Fraction of all checked events that are attacks |
| False positive rate (FPR) | Fraction of **benign** events that alert |
| Precision from counts | Precision worked out by counting how many TPs and FPs the rates produce |

> [!question] Entry Prediction  
> A detector alerts on 99% of attack events and on 1% of benign events. 1 in 10,000 events is an attack.
>
> 1. An alert fires. Is the chance it is a real attack closest to 99%, 50%, 10% or 1%?
> 2. If attacks become 10 times rarer and the detector does not change, what happens to that chance?

> [!check]- Answer & Why
>
> 1. **About 1%.** Benign events outnumber attack events 9,999 to 1, so a 1% mistake rate on the huge group produces far more alerts than a 99% hit rate on the tiny group.
> 2. **It falls about tenfold, to about 0.1%.** There are a tenth as many true alerts, while the number of false alerts barely changes.

### Concrete-to-Abstract Model

#### Concrete: correlated records from one intrusion

These are simplified records. A *shell* is a program that runs other commands. *Egress* means traffic leaving your network. A *role* is a named set of permissions, and `AssumeRole` is a request to borrow that set temporarily.

```json
{"ts":"2026-10-30T06:00:12Z","source":"host","host":"web-07","pid":1980,"ppid":1975,"uid":33,"program":"nginx"}
{"ts":"2026-11-03T02:14:07Z","source":"host","host":"web-07","pid":4211,"ppid":1980,"uid":33,"program":"sh"}
{"ts":"2026-11-03T02:14:31Z","source":"cloud_api","action":"AssumeRole","principal":"web-07-service","role":"backup-admin","src_ip":"10.0.4.7","result":"success"}
{"ts":"2026-11-03T02:15:02Z","source":"egress","src_ip":"10.0.4.7","dst_ip":"198.51.100.23","dst_port":443,"bytes_out":48211733,"encrypted":true}
```

Reading them in order:

1. Process 4211 (a shell) has parent 1980, which is the web server `nginx`. Joining `ppid` to `pid` on the same host shows this.
2. 24 seconds later, the same machine's address borrows a backup administrator role.
3. 55 seconds after the shell starts, that address sends about 48 MB outward. The contents are encrypted, so only who, where, when and how much are visible.

A candidate rule is **"alert when a web server starts a shell."** A legitimate maintenance script could do the same thing, so the rule can be right or wrong. To know how often, you need three numbers.

#### Representational: count 1,000,000 events

The rates below are illustrative, not measurements of this rule.

```mermaid
flowchart TD
    A["1,000,000 checked events"] -->|"prevalence 1 in 10,000"| B["100 attack events"]
    A -->|"everything else"| C["999,900 benign events"]
    B -->|"recall 99%"| TP["TP = 99"]
    B -->|"missed 1%"| FN["FN = 1"]
    C -->|"FPR 1%"| FP["FP = 9,999"]
    C -->|"silent 99%"| TN["TN = 989,901"]
    TP --> Q["Alert queue = 10,098"]
    FP --> Q
    Q --> P["Precision = 99 / 10,098 = 0.98%"]
```

The order matters:

1. **Split by truth first** using prevalence, because the world decides how many attacks exist.
2. **Apply each rate to its own group.** Recall acts only on attacks and FPR only on benign events.
3. **Pool the alerts.** The analyst sees TPs and FPs mixed together.
4. **Divide** true alerts by all alerts.

#### Abstract: the invariant

Let $b$ be prevalence, $r$ recall, $f$ FPR, $P$ precision and $N$ the number of events.

$$
TP = N \cdot b \cdot r \qquad FP = N \cdot (1-b) \cdot f
$$

$$
P = \frac{TP}{TP+FP} = \frac{br}{br + (1-b)f}
$$

$N$ cancels, so precision depends on the three rates and not on traffic volume alone. This formula is **Bayes' rule**, obtained here by counting.

Two fractions are often confused because both get called "the false positive rate" in casual speech:

| Fraction | Divides FP by | Value above |
| --- | --- | --- |
| FPR, $f = FP/(FP+TN)$ | all **benign events** | 1% |
| False share of alerts, $1-P$ | all **alerts** | 99.02% |

#### How precision collapses

The detector stays fixed at $r = 99\%$ and $f = 1\%$, over 1,000,000 events. Fractional counts are long-run averages.

| Prevalence | Attacks | TP | FP (rounded) | Precision |
| --- | --- | --- | --- | --- |
| 1 in 10 | 100,000 | 99,000 | 9,000 | 91.7% |
| 1 in 100 | 10,000 | 9,900 | 9,900 | 50.0% |
| 1 in 1,000 | 1,000 | 990 | 9,990 | 9.0% |
| 1 in 10,000 | 100 | 99 | 9,999 | 0.98% |
| 1 in 100,000 | 10 | 9.9 | 10,000 | 0.099% |
| 1 in 1,000,000 | 1 | 0.99 | 10,000 | 0.0099% |

- **When FPs far outnumber TPs**, $P \approx br/f$. Ten times rarer means about ten times less precise.
- **Precision is 50%** when $f = br/(1-b)$. As a rule of thumb, for half your alerts to be real, FPR must be about as small as prevalence.

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: find the FPR you can afford

**Task.** With $b$ = 1 in 10,000 and $r = 99\%$, what FPR gives 80% precision?

| Step | Work | Why |
| --- | --- | --- |
| 1. Start from the definition | $P = TP/(TP+FP)$ | The target is stated as precision |
| 2. Clear the fraction | $P \cdot TP + P \cdot FP = TP$ | The unknown is inside the denominator |
| 3. Isolate the FP term | $P \cdot FP = TP(1-P)$ | Move everything without FP to one side |
| 4. Solve | $FP = TP(1-P)/P$ | FP now stands alone |
| 5. Insert counts | $FP = 99 \times 0.2/0.8 = 24.75$ | 1,000,000 events give 99 TPs |
| 6. Convert to a rate | $f = 24.75/999{,}900 \approx 0.0025\%$ | FPR divides by benign events |

The rule may flag only **1 benign event in 40,400**. Its current 1% must improve about 404-fold.

**Which setting to improve**, starting from 0.98% precision:

| Change | Precision |
| --- | --- |
| Recall 99% → 100% | 0.99% |
| FPR 1% → 0.1% | 9.0% |
| FPR 1% → 0.01% | 49.7% |

When events are mostly benign, lowering FPR is what moves precision.

#### Worked example 2: a two-stage streaming pipeline

A *streaming pipeline* checks events as they arrive. Stage 2 examines only what stage 1 flagged: does the same address make an `AssumeRole` request or a large upload within 5 minutes? Assume stage 2 keeps 90% of real attacks and 1% of false alarms, **both measured on stage 1's alerts**.

| Point in pipeline | TP | FP | Precision |
| --- | --- | --- | --- |
| After stage 1 | 99 | 9,999 | 0.98% |
| After stage 2 | $99 \times 0.90 = 89.1$ | $9{,}999 \times 0.01 = 99.99$ | 47.1% |

- **Why it works:** stage 2 faces a population where prevalence is 0.98% instead of 0.01%. Stage 1's precision is stage 2's prevalence.
- **What it costs:** overall recall drops to $0.99 \times 0.90 = 89.1\%$. A second required condition cannot recover an attack. The decision may also wait up to 5 minutes.

**Alert fatigue, quantified.** *Alert fatigue* means reviewers stop examining alerts carefully because most are false. Assume the 1,000,000 events are one day and each alert takes 5 minutes to review.

| Design | Alerts per day | Review time | 8-hour shifts needed |
| --- | --- | --- | --- |
| Stage 1 only | 10,098 | about 842 hours | about 105 |
| Both stages | about 189 | about 16 hours | about 2 |

#### Faded step

> [!question] Complete the counts  
> 500,000 events. Prevalence 1 in 5,000. Recall 90%. FPR 2%.
>
> - Attacks = 100, benign = 499,900
> - TP = ____
> - FP = ____
> - Precision = ____
> - FPR needed for 50% precision = ____

> [!check]- Answer & Why
>
> - **TP = 90**, because recall applies to the 100 attacks only.
> - **FP = 9,998**, because FPR applies to the 499,900 benign events only.
> - **Precision = 90 / 10,088 = 0.89%**, because the denominator is every alert.
> - **FPR = 90 / 499,900 ≈ 0.018%**, because 50% precision means FP equals TP. That is about 111 times fewer false alarms.

#### Misconception repair

**"A 99% accurate detector produces 99% trustworthy alerts."** *Accuracy* is the fraction of all decisions that are correct, $(TP+TN)/N$. In the main example it is $(99 + 989{,}901)/1{,}000{,}000 = 99\%$, yet precision is 0.98%. A detector that never alerts scores 99.99% accuracy and catches nothing. A test set that is half attacks would show this detector at 99% precision, which does not carry over to traffic where attacks are 1 in 10,000.

**"Ingesting more logs improves signal."** Add 9,000,000 benign events that the same detector also checks at 1% FPR. Prevalence falls to 1 in 100,000, FPs rise from 9,999 to 99,999, and precision falls to about 0.10%. New data helps when it raises recall or lowers FPR, for example by supplying a field to join on. Know what each source's fields mean and what normal looks like before alerting on it.

**"A blocklist rule with perfect precision is durable."** A *blocklist* is a list of values to flag on sight. "Alert on `dst_ip` 198.51.100.23" may have no false positives. If the attacker switches to another address, recall for that activity drops to zero and the rule goes quiet. Precision says nothing about how easily a rule can be avoided. Behavior such as "web server starts a shell" survives an address change.

**"On an alert, immediately shut the host down."** At 0.98% precision, about 99 of every 100 shutdowns would hit a harmless case. Even for a real attack, powering off destroys the evidence held in memory. A better first move is usually **network isolation**: cut the host's connections but leave it running. Isolation does not cancel cloud credentials already issued, so revoke the role's active sessions too, knowing this also interrupts legitimate users of that role. Match the action to your confidence and to how easily it can be undone.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> In two or three sentences, explain why an unchanged detector becomes less precise when attacks become rarer. Name which count changes a lot and which barely changes.

> [!check]- Answer & Why  
> TP equals recall times the number of attacks, so it shrinks in proportion as attacks become rarer. FP equals FPR times the number of benign events, which stays almost the same because nearly every event was already benign. The same number of false alarms is therefore mixed with fewer true alerts.

> [!question] Transfer: cloud role requests  
> Each month has 200,000 `AssumeRole` records, of which 4 are malicious.
>
> - Rule A: recall 100%, FPR 0.5%
> - Rule B: recall 75%, FPR 0.005%
>
> 1. Find each rule's monthly alerts and precision.
> 2. Which should interrupt an on-call person?
> 3. Should that alert automatically delete the role?

> [!check]- Answer & Why
>
> 1. **A:** $TP = 4$, $FP \approx 1{,}000$, about 1,004 alerts, precision about **0.40%**. **B:** $TP = 3$, $FP \approx 10$, about 13 alerts, precision about **23%**.
> 2. **B.** About 13 interruptions a month is workable. It misses 1 attack in 4 on average, so keep A's matches as searchable records or as input to a second stage.
> 3. **No.** About 10 of B's 13 alerts are benign, and deleting a role is disruptive. Check first, and prefer a narrower, reversible restriction.
>
> **Caveat:** with only 4 known attacks, one more hit or miss moves measured recall by 25 percentage points, so these recall figures are very uncertain.

### Retention Anchors

**Core primitives**

- Prevalence $b$: attacks ÷ all checked events.
- Recall $r$: alerted attacks ÷ all attacks.
- FPR $f$: alerted benign events ÷ all benign events.
- Precision $P$: true alerts ÷ all alerts, equal to $br/(br+(1-b)f)$.

**Causal edges**

- Rarer attacks → fewer TPs, about the same FPs → lower precision.
- Lower FPR → fewer FPs → higher precision.
- Extra benign events checked at the same FPR → more FPs → lower precision.
- Second required condition → prevalence among survivors rises if it removes proportionally more false than true alerts → recall stays equal or falls.

**Boundary conditions**

- Measure $b$, $r$ and $f$ on the same population and the same kind of event.
- Real prevalence is usually unknown, so calculate precision across a range of values.
- A test with no false positives does not prove $f = 0$. A rule with 0.1% FPR still passes 1,000 independent benign events cleanly about 37% of the time.
- High precision does not imply high recall or resistance to evasion.

**Next:** how a command becomes a process in host evidence, the source of records like the shell event above.
