## What You Count Changes the Base Rate

### Advance Organizer

**Where you are:** Chapter 6, on alert fatigue and false-positive bounds.

**Refresher (The Analyst's Daily Budget):** an analyst can investigate only so many alerts per day, and the excess becomes backlog.

**Spiral link (Base Rates: Bayes by Counting):** when attacks are rare, even a small false positive rate can bury the real alerts.

**Problem solved here:** "Our false positive rate is 0.1%" means nothing until you say *0.1% of what*. You will learn to pick the thing being counted, then calculate how low the false positive rate (FPR, the share of benign items wrongly flagged) must be.

> [!question] Entry Prediction  
> One server out of 500 is compromised today. Engineer A says the prevalence (base rate) of malicious activity is 0.001%. Engineer B says it is 0.2%. Both used the same logs.
>
> 1. Must at least one of them be wrong?
> 2. If both want half of their alerts to be real, do they need the same FPR?

> [!check]- Answer & Why  
> Neither has to be wrong, and they do not need the same FPR. A may be counting individual events, while B counts each server once per day. Changing what you count changes both the top and the bottom of the prevalence fraction, so the FPR you need changes with it.

### Concrete-to-Abstract Model

#### Start with the records

These records are constructed for teaching. A web server process (PID 2210) on host `web-07` starts an interactive shell.

```text
# Linux audit log: lines sharing a serial (:88412) are ONE event
type=SYSCALL msg=audit(1796868132.114:88412): syscall=59 ppid=2210 pid=4471 uid=33 exe="/usr/bin/dash"
type=EXECVE  msg=audit(1796868132.114:88412): argc=2 a0="sh" a1="-i"
type=SYSCALL msg=audit(1796868132.940:88415): syscall=59 ppid=4471 pid=4472 uid=33 exe="/usr/bin/id"
type=SYSCALL msg=audit(1796868171.502:88440): syscall=59 ppid=4471 pid=4473 uid=33 exe="/usr/bin/curl"
type=EXECVE  msg=audit(1796868171.502:88440): argc=2 a0="curl" a1="http://169.254.169.254/latest/meta-data/iam/security-credentials/web-role"

# Network flow (encrypted, so contents are not visible)
2026-12-10T02:02:13Z 10.0.4.17:51514 -> 203.0.113.50:443 sni=- bytes_out=48213 bytes_in=2210

# Cloud audit log: the web server's role, used from an outside address
{"eventTime":"2026-12-10T02:09:40Z","eventName":"ListBuckets",
 "userIdentity":{"type":"AssumedRole","arn":"arn:aws:sts::111122223333:assumed-role/web-role/i-0abc"},
 "sourceIPAddress":"203.0.113.50"}
```

The story: a shell starts, checks who it is (`id`), and asks the instance metadata service for the server's temporary cloud credential. That role is then used from the same outside address the server connected to.

**How many malicious things happened?** It depends on what you agree to count.

#### The structure

**Figure 1: Three units on one host (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 250" role="img" font-family="sans-serif" font-size="13">  
<title>Three units of analysis: events inside processes inside a host-day (svg_diagram)</title>  
<text x="10" y="20" fill="currentColor" font-weight="bold">1 host-day: web-07, 2026-12-10 UTC</text>  
<rect x="10" y="30" width="620" height="180" rx="10" fill="none" stroke="currentColor" stroke-width="2" />  
<g fill="none" stroke="currentColor" stroke-dasharray="5 4">  
<rect x="25" y="50" width="190" height="140" rx="8" />  
<rect x="230" y="50" width="180" height="140" rx="8" />  
<rect x="425" y="50" width="190" height="140" rx="8" />  
</g>  
<g fill="currentColor">  
<text x="37" y="72">process: sh (4471)</text>  
<text x="242" y="72">process: id (4472)</text>  
<text x="437" y="72">process: curl (4473)</text>  
<circle cx="45" cy="108" r="6" /><text x="58" y="113">execve</text>  
<circle cx="45" cy="148" r="6" /><text x="58" y="153">connect: outside IP</text>  
<circle cx="250" cy="108" r="6" /><text x="263" y="113">execve</text>  
<circle cx="445" cy="108" r="6" /><text x="458" y="113">execve</text>  
<circle cx="445" cy="148" r="6" /><text x="458" y="153">connect: metadata</text>  
<text x="10" y="236">Dots: 5 events. Dashed boxes: 3 processes. Solid box: 1 host-day.</text>  
</g>  
</svg>

The **unit of analysis** is the kind of item that gets one yes-or-no verdict.

| Unit | One item is | Malicious if | Flagged if |
| --- | --- | --- | --- |
| Event | one recorded action | that action was the attacker's | the rule fires on it |
| Process | one running program (PID plus start time) | it did anything for the attacker | the rule fires on any of its events |
| Host-day | one machine for one UTC day | anything malicious happened on it that day | the rule fires at least once on it that day |

Two traps follow from the records above:

- **Lines are not events.** The two lines with serial `88412` are one event.
- **Not every source has every unit.** The cloud record has no process ID. Its natural larger unit is the role session (one temporary credential's activity).

#### The invariant: the false positive budget

Precision is the share of flagged units that are truly malicious. Write $P$ for your target precision, $TP$ for true positives and $FP$ for false positives.

$$
P = \frac{TP}{TP+FP} \quad\Rightarrow\quad FP_{max} = TP \times \frac{1-P}{P}
$$

To get there, multiply out to $P \cdot TP + P \cdot FP = TP$, then isolate $FP$.

FPR divides false positives by the number of **benign units**, $N_{benign}$. This gives the **required false positive rate for a target precision**:

$$
FPR_{max} = \frac{TP \times (1-P)}{P \times N_{benign}}
$$

All of $TP$, $FP$ and $N_{benign}$ must be counted in the **same unit**.

You can write the same thing using prevalence $\pi$ (the share of all units that are malicious) and recall $r$ (the share of malicious units the rule catches):

$$
FPR_{max} = r \times \frac{\pi}{1-\pi} \times \frac{1-P}{P}
$$

So rarer attacks, lower recall or a higher precision target each force a lower FPR.

### Worked → Faded Practice + Misconception Repair

#### Worked example: one day, three units

The whole fleet of 500 hosts had one compromised host. The records above are a small excerpt of its activity. Target: $P = 50\%$. Assume recall is 100%, which gives the most generous budget possible.

**Step 1. Count all units and malicious units.** Do this first, because prevalence does not exist until the unit is chosen.

| Unit | All | Malicious | Prevalence |
| --- | --- | --- | --- |
| Event | 5,000,000 | 50 | 0.001% |
| Process | 200,000 | 5 | 0.0025% |
| Host-day | 500 | 1 | 0.2% |

**Step 2. Turn precision into a false positive count.** At 50%, $\frac{1-P}{P} = 1$, so you may have one false positive per true positive.

**Step 3. Divide by benign units**, because FPR describes only how the rule treats benign items.

| Unit | $FP_{max}$ | Benign units | $FPR_{max}$ | Alerts per day at the limit, one per unit |
| --- | --- | --- | --- | --- |
| Event | 50 | 4,999,950 | about 0.001% | 100 |
| Process | 5 | 199,995 | about 0.0025% | 10 |
| Host-day | 1 | 499 | about 0.2% | 2 |

**Step 4. Check the daily budget.** Suppose the analyst can handle 20 items. The event-level rule meets 50% precision and still overflows the queue.

**Step 5. Match the unit to the work.** Count whatever your analyst receives as one item. A host-day verdict allows a numerically larger FPR, but it names only a machine and a date. [Inference] Each such item will usually take longer to investigate, so the number of items the analyst can handle falls. The analyst's next step is to find the process responsible, and the flag alone does not justify shutting the machine down.

#### Faded practice

> [!question] Complete steps 2 and 3  
> One day, 1,000 hosts. Target precision is **75%**.
>
| Unit | All | Malicious | Caught by the rule | Benign (step 1, done) |
| --- | --- | --- | --- | --- |
| Process | 400,020 | 20 | 15 | 400,000 |
| Host-day | 1,000 | 4 | 3 | 996 |
>
> For each unit, find $FP_{max}$ and $FPR_{max}$.

> [!check]- Answer & Why  
> Here $\frac{1-P}{P} = \frac{0.25}{0.75} = \frac{1}{3}$.
>
> - **Process:** $FP_{max} = 15 \times \frac13 = 5$, and $FPR_{max} = 5/400{,}000 = 0.00125\%$.
> - **Host-day:** $FP_{max} = 3 \times \frac13 = 1$, and $FPR_{max} = 1/996 \approx 0.10\%$.
>
> **Why:** use the units the rule *catches* (15 and 3), because only those produce true alerts. Using all 20 malicious processes would grant false positive room that your rule has not earned. The two limits differ by about 80 times on the same day of data.

#### Misconception repair: "Our environment has one base rate"

It has a different base rate for each unit. You also **cannot convert** an FPR from one unit to another without going back to the records.

Take the 500-host day. A rule flagging shells started by the web server catches 3 of the 5 malicious processes. It also flags 40 benign processes. Compare two places those 40 could be.

|  | A: all 40 on one deployment host | B: one on each of 40 hosts |
| --- | --- | --- |
| Process FPR | 40 / 199,995 ≈ 0.020% | 40 / 199,995 ≈ 0.020% |
| Process precision | 3 / 43 ≈ 7.0% | 3 / 43 ≈ 7.0% |
| Host-day FPR | 1 / 499 ≈ 0.20% | 40 / 499 ≈ 8.0% |
| Host-day precision | 1 / 2 = 50% | 1 / 41 ≈ 2.4% |

The process numbers are identical, while the host-day FPR differs by 40 times. The totals alone cannot tell you how false positives are spread across hosts.

#### Two related traps

- **"More logs means more signal."** Collecting more benign events does not create more attacks. It lowers event-level prevalence, and if the rule can match the new events, it gets more chances to raise false alarms.
- **"It meets the FPR limit, so it is a good rule."** A file hash blocklist may meet a very strict limit, yet the attacker can rebuild the file and change the hash. Meeting the limit says nothing about resistance to evasion.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why can a host-day rule tolerate a larger FPR than a process rule at the same precision? Why does switching to host-days not by itself improve the rule?

> [!check]- Answer & Why  
> Many benign processes collapse into one benign host-day, while the few malicious ones also collapse. In typical intrusion data the benign count shrinks far more, so prevalence rises and the allowed FPR rises with it.
>
> Switching changes only how verdicts are counted. The rule still matches the same events. It helps the analyst only if a host-day really is the item they work on and they can investigate that many.

> [!question] 2. Transfer to cloud logs  
> One day has 2,000,000 API calls in 10,000 role sessions. One session is stolen and makes 40 malicious calls. Your rule catches all 40. Its measured FPR is **0.01% per call**. Your target precision is **20%**.
>
> Does it meet the target per call? Does it meet it per role session?

> [!check]- Answer & Why  
> **Per call:** the budget is $FP_{max} = 40 \times \frac{0.80}{0.20} = 160$. The rule produces about $0.0001 \times 1{,}999{,}960 \approx 200$ false positives. Precision is $40/240 \approx 16.7\%$, so it **fails**.
>
> **Per session:** the budget is $1 \times 4 = 4$ false sessions, an FPR of $4/9{,}999 \approx 0.040\%$. Whether the rule meets it **cannot be determined** from the per-call rate. If the 200 false calls sit in 3 sessions, precision is $1/4 = 25\%$ and it passes. If they sit in 200 sessions, precision is $1/201 \approx 0.5\%$ and it fails.
>
> **Why:** you must count how many distinct benign sessions were flagged.

### Retention Anchors

**Core primitives**

- **Unit of analysis:** the item that gets one verdict, such as an event, process or host-day.
- **False positive budget:** $FP_{max} = TP \times (1-P)/P$.
- **Required FPR:** $FP_{max}$ divided by benign units.

**Causal edges**

- Choose unit → counts change → prevalence changes → required FPR changes.
- Lower prevalence, lower recall or higher target precision → stricter FPR.
- How false positives are spread across hosts or sessions → precision at the larger unit.

**Boundary conditions**

- State the unit next to every prevalence, FPR, recall and precision figure.
- Never carry a rate across units. Recount from the records.
- Meeting a precision target does not guarantee the alerts fit the daily budget.
- Prevalence in a live environment is usually an estimate, so state the value you assumed.
