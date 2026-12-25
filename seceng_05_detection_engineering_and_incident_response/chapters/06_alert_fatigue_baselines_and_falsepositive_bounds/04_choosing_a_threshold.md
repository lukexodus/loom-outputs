## Choosing a Threshold

### Advance Organizer

**Goal.** Given a detection rule and a set of labeled examples, you will try several cutoffs, tabulate what each one catches and what it wrongly flags, and defend one choice using stated costs.

**Refreshers**

- **ch06.it02:** What you count (events, processes, host-days) changes the base rate, so always name the unit of analysis before quoting a number.
- **ch06.it03:** Baselines and first-seen values describe what normal looks like, which gives you something to measure unusual behavior against.
- **ch00.it08:** An alert outcome is a true positive (TP, flagged and malicious), false positive (FP, flagged but benign), false negative (FN, a miss) or true negative (TN, correctly ignored).

**When this applies.** Your rule computes a **score**, which is a number for each unit, such as "9 discovery calls in this session". A **cutoff** (or threshold) is the line that turns that number into "alert" or "no alert".

**Three new terms**

| Term | Plain meaning |
| --- | --- |
| **Threshold sweep** | Trying a series of cutoffs on the same labeled data and recording the results of each |
| **Operating point** | The one cutoff you deploy, together with the precision, recall and alert load it produces |
| **Cost of a miss versus a false alert** | How much worse it is to overlook an attack than to investigate a harmless event |

```mermaid
flowchart TD
    A["Raw log records"] --> B["One score per unit"]
    B --> C["Attach labels: malicious or benign"]
    C --> D["Sweep several cutoffs"]
    D --> E["Count TP, FP, FN at each"]
    E --> F["Price the errors"]
    F --> G["Check triage capacity"]
    G --> H["Choose and record the operating point"]
    H --> I["Shadow mode rollout"]
```

> [!question] Entry Prediction  
> A rule was tested on 1,000 labeled sessions, 10 of them malicious.
>
> - Analyst A wants cutoff 20: it catches 3 attacks with 1 false alert.
> - Analyst B wants cutoff 3: it catches all 10 attacks with 120 false alerts.
>
> Which analyst is right?

> [!check]- Answer & Why  
> Neither can be shown right from these numbers alone. A has higher precision (3 of 4 alerts are real, 75%) but misses 7 attacks. B has 100% recall but only 10 of 130 alerts are real (7.7%).
>
> To choose, you need to know how much a miss costs compared with a false alert, and how many alerts the team can handle.

### Conceptual Why + Worked Example

#### Why a cutoff forces a trade

Benign and malicious activity usually produce **overlapping** scores. An administrator taking inventory can make as many discovery calls as a careful intruder. Wherever you draw the line inside that overlap, you either flag some benign sessions, miss some malicious ones, or both.

Raising the cutoff (for a rule where high means suspicious) can only keep or remove alerts. So FP and TP stay the same or fall, and FN stays the same or rises.

#### Step 0: Start from the raw records

A web application host, `10.0.4.17` (instance `i-0a1b2c`), records this through an audit rule on `execve`:

```text
type=SYSCALL msg=audit(1797560047.204:8812): syscall=59 success=yes ppid=2290 pid=2291 auid=4294967295 uid=33 euid=33 comm="curl" exe="/usr/bin/curl"
type=EXECVE  msg=audit(1797560047.204:8812): argc=3 a0="curl" a1="-s" a2="http://169.254.169.254/latest/meta-data/iam/security-credentials/web-app"
```

The shared serial `8812` joins the two lines into one event (some fields are trimmed). The ancestry walk gives:

```text
gunicorn (pid 2211, uid 33)
└─ sh -c        (pid 2290)
   └─ curl      (pid 2291)  → instance metadata service
```

A web worker starting a shell that requests role credentials is an anomalous lineage. Minutes later, the cloud audit log shows (trimmed, flattened):

```json
{"eventTime":"2026-12-18T02:19:40Z","eventName":"AssumeRole","sourceIPAddress":"203.0.113.50","userIdentity.accessKeyId":"ASIA…WEB1","userIdentity.arn":"arn:aws:sts::111122223333:assumed-role/web-app/i-0a1b2c","responseElements.credentials.accessKeyId":"ASIA…OPS7"}
{"eventTime":"2026-12-18T02:20:05Z","eventName":"ListBuckets","sourceIPAddress":"203.0.113.50","userIdentity.accessKeyId":"ASIA…OPS7"}
{"eventTime":"2026-12-18T02:20:09Z","eventName":"ListRoles","sourceIPAddress":"203.0.113.50","userIdentity.accessKeyId":"ASIA…OPS7"}
{"eventTime":"2026-12-18T02:20:14Z","eventName":"DescribeInstances","sourceIPAddress":"203.0.113.50","userIdentity.accessKeyId":"ASIA…OPS7"}
```

The host's role credential is being used off the instance, and the issued key `OPS7` links the later calls back to that `AssumeRole`.

#### Step 1: Turn records into a score

- **Unit of analysis:** one role session.
- **Score:** the number of distinct read-only discovery actions (`List…`, `Describe…`, `Get…`) in its first 10 minutes.
- **Direction:** higher is more suspicious, so alert when `score >= cutoff`.

Suppose the `OPS7` session scores 14.

#### Step 2: Label the data and group it by score

The team labels 1,000 sessions using incident records and attack replays. To keep the arithmetic simple, **assume these sessions are one typical day, including the mix of 10 malicious to 990 benign**. The Boundary Conditions section shows what happens when that assumption fails.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 215" role="img" aria-label="Score bands with a cutoff at 8">  
<title>Labeled sessions by score band (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="13" text-anchor="middle">  
<text x="50" y="68">malicious</text><text x="50" y="118">benign</text><text x="50" y="165">score</text>  
<text x="145" y="68">0</text><text x="235" y="68">1</text><text x="325" y="68">1</text><text x="415" y="68">2</text><text x="505" y="68">3</text><text x="595" y="68">3</text>  
<text x="145" y="118">870</text><text x="235" y="118">84</text><text x="325" y="118">28</text><text x="415" y="118">5</text><text x="505" y="118">2</text><text x="595" y="118">1</text>  
<text x="145" y="165">0–2</text><text x="235" y="165">3–4</text><text x="325" y="165">5–7</text><text x="415" y="165">8–11</text><text x="505" y="165">12–19</text><text x="595" y="165">20+</text>  
<text x="235" y="24">no alert (2 misses)</text><text x="505" y="24">alert (8 false alerts)</text>  
<text x="370" y="205">cutoff: score ≥ 8</text>  
</g>  
<g stroke="currentColor" fill="none">  
<line x1="100" y1="140" x2="640" y2="140" />  
<line x1="370" y1="12" x2="370" y2="188" stroke-width="3" stroke-dasharray="7 5" />  
</g>  
</svg>

Slide the dashed line right and false alerts fall while misses grow. Slide it left and the reverse happens.

#### Step 3: Sweep the cutoffs

To get the counts at a cutoff, add every band at or above it. For cutoff 8, TP = 2 + 3 + 3 = 8 and FP = 5 + 2 + 1 = 8.

This short program does the same job:

```python
import json

rows = []                                    # one dictionary per labeled session
for line in open("labeled_sessions.jsonl"):  # e.g. {"score": 9, "malicious": true}
    rows.append(json.loads(line))

for cutoff in [3, 5, 8, 12, 20]:             # the threshold sweep
    tp = fp = fn = 0
    for r in rows:
        alert = r["score"] >= cutoff         # high score is suspicious
        if alert and r["malicious"]:
            tp += 1
        elif alert:
            fp += 1
        elif r["malicious"]:
            fn += 1
    print(cutoff, tp, fp, fn)
```

Then compute, for each row:

$$
\text{precision}=\frac{TP}{TP+FP}\qquad \text{recall}=\frac{TP}{TP+FN}
$$

| Cutoff | TP | FP | FN | Precision | Recall | Alerts per day |
| --- | --- | --- | --- | --- | --- | --- |
| 3 | 10 | 120 | 0 | 7.7% | 100% | 130 |
| 5 | 9 | 36 | 1 | 20% | 90% | 45 |
| 8 | 8 | 8 | 2 | 50% | 80% | 16 |
| 12 | 6 | 3 | 4 | 66.7% | 60% | 9 |
| 20 | 3 | 1 | 7 | 75% | 30% | 4 |

The table shows what each choice **does**. It does not yet say which one you **should** take.

#### Step 4: Price the two errors

The team states that one false alert costs **1 unit** (30 analyst-minutes) and one miss costs **20 units** (about 10 hours of extra damage and cleanup). These are judgments about consequences. No log field contains them.

$$
\text{total error cost} = FP \times 1 + FN \times C
$$

Here $C$ is how many false alerts one miss is worth. The table below also tries other values of $C$.

| Cutoff | $C=2$ | $C=20$ (team's value) | $C=100$ |
| --- | --- | --- | --- |
| 3 | 120 | 120 | **120** |
| 5 | 38 | 56 | 136 |
| 8 | 12 | **48** | 208 |
| 12 | **11** | 83 | 403 |
| 20 | 15 | 141 | 701 |

The data is identical in all three columns, yet the winner changes. **No threshold is objectively correct.** A threshold is correct only relative to costs, traffic mix and capacity.

#### Step 5: Check capacity

The team can triage 20 alerts per day from this rule. Cutoff 8 produces 16, so it fits. Cutoff 5 would produce 45, adding a backlog of 25 every day, and alerts waiting in a backlog are not being detected in any useful sense.

#### Step 6: Find the flip points

People will argue about whether a miss is "really" worth 20. You can answer by solving for the value of $C$ at which two neighboring cutoffs tie:

$$
\Delta FP \times 1 = \Delta FN \times C \quad\Rightarrow\quad C=\frac{\Delta FP}{\Delta FN}
$$

$\Delta FP$ is the number of false alerts you save by tightening, and $\Delta FN$ is the number of extra misses you accept.

| Tighten from → to | False alerts saved | Misses added | Tie at $C$ |
| --- | --- | --- | --- |
| 3 → 5 | 84 | 1 | 84 |
| 5 → 8 | 28 | 1 | 28 |
| 8 → 12 | 5 | 2 | 2.5 |
| 12 → 20 | 2 | 3 | about 0.67 |

So cutoff 8 is cheapest for any $C$ **between 2.5 and 28**. You do not need to prove that $C$ is exactly 20, only that it lies in that range. (Reading ranges from neighboring ties works here because the tie values steadily rise as the cutoff loosens. When they don't, compare total costs for every row.)

#### Step 7: Write down the decision

```yaml
rule: role-session-discovery-burst
unit: role session
score: distinct discovery actions in first 10 minutes
alert_when: score >= 8
action: page an analyst (no automatic containment)
evidence: TP 8, FP 8, FN 2 on 1000 labeled sessions, 10 malicious
costs: {false_alert: 1, miss: 20, choice_holds_for_miss: "2.5 to 28"}
capacity: 16 of 20 alerts per day
residual_evasion: 7 or fewer actions, or actions spread beyond 10 minutes
revisit_when: costs, capacity, or traffic mix change
```

Keep this under version control and run it in shadow mode, recording would-be alerts without paging anyone, to check the predicted alert load before going live.

### Faded Example

This one reconnects to **ch03.it05, beaconing**. The same compromised host now shows encrypted outbound flows. You cannot read the payload, but you can read the timing:

```json
{"ts":"2026-12-18T02:31:00Z","src":"10.0.4.17","dst":"198.51.100.23","dport":443,"bytes_out":612,"bytes_in":308}
{"ts":"2026-12-18T02:31:58Z","src":"10.0.4.17","dst":"198.51.100.23","dport":443,"bytes_out":604,"bytes_in":308}
{"ts":"2026-12-18T02:32:59Z","src":"10.0.4.17","dst":"198.51.100.23","dport":443,"bytes_out":612,"bytes_in":310}
{"ts":"2026-12-18T02:33:59Z","src":"10.0.4.17","dst":"198.51.100.23","dport":443,"bytes_out":598,"bytes_in":308}
{"ts":"2026-12-18T02:35:02Z","src":"10.0.4.17","dst":"198.51.100.23","dport":443,"bytes_out":612,"bytes_in":308}
{"ts":"2026-12-18T02:36:01Z","src":"10.0.4.17","dst":"198.51.100.23","dport":443,"bytes_out":606,"bytes_in":309}
```

The gaps are 58, 61, 60, 63 and 59 seconds. The median gap is 60. The absolute deviations from it are 2, 1, 0, 3 and 1, so the jitter (their median) is 1.

$$
\text{score}=\frac{\text{jitter}}{\text{median gap}}=\frac{1}{60}\approx 0.017
$$

**Watch the direction:** here a **lower** score is more suspicious, so the rule alerts when `score <= cutoff`.

The unit is one host–destination pair per day. There are 2,000 labeled pairs, 8 of them malicious:

| Score band | Malicious | Benign |
| --- | --- | --- |
| 0.02 or less | 3 | 4 |
| above 0.02, up to 0.10 | 3 | 12 |
| above 0.10, up to 0.30 | 1 | 48 |
| above 0.30 | 1 | 1928 |

A miss costs $C=10$ false alerts, and capacity is 25 alerts per day.

> [!question] Fill in the missing steps
>
| Cutoff | TP | FP | FN | Precision | Recall | Cost |
| --- | --- | --- | --- | --- | --- | --- |
| ≤ 0.02 | 3 | 4 | 5 | 42.9% | 37.5% | 54 |
| ≤ 0.10 | ___ | ___ | ___ | ___ | ___ | ___ |
| ≤ 0.30 | ___ | ___ | ___ | ___ | ___ | ___ |
>
> 1. Complete the table.
> 2. Choose an operating point.
> 3. Over what range of $C$ does that choice stay cheapest among these three?

> [!check]- Answer & Why
>
| Cutoff | TP | FP | FN | Precision | Recall | Cost |
| --- | --- | --- | --- | --- | --- | --- |
| ≤ 0.10 | 6 | 16 | 2 | 27.3% | 75% | 16 + 20 = **36** |
| ≤ 0.30 | 7 | 64 | 1 | 9.9% | 87.5% | 64 + 10 = 74 |
>
> **Why the counts grow as the number rises:** a larger cutoff is *looser* here, because it admits less regular traffic.
>
> **Choice:** ≤ 0.10. It has the lowest cost, and its 22 alerts fit within 25. ≤ 0.30 costs more and produces 71 alerts.
>
> **Range:** moving from 0.02 to 0.10 adds 12 false alerts and removes 3 misses, so they tie at $C = 12/3 = 4$. Moving from 0.10 to 0.30 adds 48 false alerts and removes 1 miss, so they tie at $C=48$. The choice of 0.10 holds for $4 < C < 48$.

### Boundary Conditions & Failure Modes

#### The traffic mix changes

Return to the discovery rule, but now suppose there are only 10 malicious sessions in **100,000**. Assume each group still behaves as before, so recall and false positive rate are unchanged.

| Cutoff | Expected FP | Expected FN | Precision | Cost at $C=20$ |
| --- | --- | --- | --- | --- |
| 8 | about 808 | 2 | about 1% | 848 |
| 12 | about 303 | 4 | about 1.9% | 383 |
| 20 | about 101 | 7 | about 2.9% | **241** |

The costs did not change, but the cheapest cutoff moved from 8 to 20. Apply the rates to **the traffic you expect**, not just to the labeled set. At about 1% precision, you should also look for a better score, because moving the cutoff alone cannot fix this.

#### Other ways the procedure breaks

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Very few malicious examples | With 10, each one is 10 points of recall, and one corrected label can change the winner | Report raw counts beside percentages and treat close calls as unsettled |
| Attacker stays under the line | Seven discovery calls never alert at cutoff 8 | State the residual evasion, and add a behavioral rule on a required step, such as off-instance credential use |
| Scores barely separate the classes | Every cutoff is bad | Change the score or unit of analysis |
| "We'll ingest more logs" | More units to score can mean more false alerts with no better separation | Add a source only if it has a known schema and baseline and improves the score or joins |
| "Just block the known IP or hash" | A blocklist can look precise on a past incident, then miss completely after indicator rotation | Use it as a cheap extra layer, not as your durable detection |
| `>` confused with `>=` | Sessions exactly at the cutoff silently change sides | Write the comparison explicitly and replay-test the boundary value |
| Some misses are unacceptable | A summed cost can trade them away | First require a minimum recall, then compare the cutoffs that meet it |

#### The action changes the cost

A threshold is chosen **for an action**. Paging an analyst on a false alert costs 30 minutes. Automatically cutting a production server off the network costs far more.

The first containment step should also not default to killing the host. Powering off destroys evidence held in memory and running processes. A narrower step, such as restricting the host's network access or revoking the stolen sessions, can limit harm while preserving more of that evidence. Which to do first depends on what the attacker can still reach.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A DNS tunneling rule scores each host–parent domain pair per day by its number of **unique subdomains**, and alerts when the score is at or above the cutoff. A labeled day has 4,000 pairs, 5 of them malicious.
>
| Unique subdomains | Malicious | Benign |
| --- | --- | --- |
| under 30 | 0 | 3959 |
| 30–99 | 1 | 30 |
| 100–499 | 2 | 5 |
| 500 or more | 2 | 1 |
>
> One miss costs 40 false alerts. Capacity is 15 alerts per day.
>
> Sweep cutoffs 30, 100 and 500. Tabulate precision and recall, choose an operating point, and defend it in two or three sentences.

> [!check]- Answer & Why
>
| Cutoff | TP | FP | FN | Precision | Recall | Alerts | Cost |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 30 | 5 | 36 | 0 | 12.2% | 100% | 41 | 36 |
| 100 | 4 | 6 | 1 | 40% | 80% | 10 | 46 |
| 500 | 2 | 1 | 3 | 66.7% | 40% | 3 | 121 |
>
> **Choose 100.** Cutoff 30 is cheapest on error cost, but its 41 alerts exceed the capacity of 15. Cutoff 100 is the cheapest one the team can actually work.
>
> A full defense also names what is given up: 1 of 5 attacks in this set is missed, and tunneling that stays below 100 unique subdomains a day will not alert. It should also note that extra capacity (at least 41 per day) would justify revisiting cutoff 30.

> [!question] Transfer: Same Data, New Action  
> Management wants this DNS rule to **isolate the host automatically**. A false isolation of a production server is judged to cost 50 units, and a miss still costs 40. Which cutoff would you use, and must it replace the analyst-paging cutoff?

> [!check]- Answer & Why  
> Each false positive now costs 50:
>
| Cutoff | FP cost | FN cost | Total |
| --- | --- | --- | --- |
| 30 | 36 × 50 = 1800 | 0 | 1800 |
| 100 | 6 × 50 = 300 | 1 × 40 = 40 | 340 |
| 500 | 1 × 50 = 50 | 3 × 40 = 120 | **170** |
>
> Use **500** for automatic isolation. It need not replace 100. You can run two operating points: page an analyst at 100 or more, and isolate automatically at 500 or more.
>
> **Why:** the scores are the same, but the consequence of being wrong is different. With paging still in place, an attack below 500 but at or above 100 still reaches a human, which makes the true cost of the isolation tier "missing" it even lower. At 500, one of every three flagged pairs in this set is still benign, so isolation should be reversible, and someone should review it promptly.

### Retention Anchors

**Decision triggers**

- "What threshold should we use?" → Ask for labeled counts, both error costs, the traffic mix, capacity and the action taken.
- Someone quotes precision alone or recall alone → Ask for the other one and the raw counts.
- Costs are disputed → Calculate the flip points.
- Traffic volume or mix changes → Re-run the choice.

**Invariants**

- For a fixed scoring rule and dataset, tightening the cutoff never increases TP or FP.
- The sweep describes the trade-offs. Costs and constraints choose among them.
- A chosen operating point includes its assumptions and its residual evasion.

**Common error traps**

- Believing one threshold is objectively correct.
- Picking the highest precision and ignoring the misses it hides.
- Forgetting whether high or low scores are suspicious.
- Carrying precision from a labeled set into traffic with a different base rate.
- Moving a paging threshold straight into automatic containment.
