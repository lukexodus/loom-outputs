## The Four Outcomes of an Alert

### Advance Organizer

**Where this fits.** You can already read log records, filter them, group and count them, and match records across sources. This unit asks a new question: **when you use a filter to warn you about attacks, how good is it?**

Two plain terms come first:

- A **detection rule** is a filter condition that you run over records to find attacks.
- An **alert** is the warning raised when a record matches the rule.

**What you need first:**

- **Group, Count, Rank (ch00.it06):** you pick a grouping key, count records per key in a counter table, and sort by count.
- **Fractions and percentages:** "3 out of 4" is $\frac{3}{4} = 75\%$.

**Your learning arc:** raw records → four kinds of result → two fractions built from them. We need the four results first because both fractions are made from them.

> [!question] Entry Prediction  
> Someone tells you, "In our test, this rule caught every single attack." You then open one of its alerts. Is that alert probably a real attack? Choose **yes**, **no**, or **cannot tell**, and say why.

> [!check]- Answer & Why  
> **Cannot tell.** The statement says what happened to the *attacks*: none slipped past. It says nothing about how much *harmless* activity also set off the rule. There could be zero false alarms or thousands. You will be able to show this with numbers below.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete records

All records in this unit are **invented for teaching**, so we know the truth about each one.

A **host** is a computer. `web01` runs `nginx`, a web server program. A **shell** (`sh` or `bash`) is a program that runs commands. `curl` is a program that transfers data to or from a web address.

```text
{"source":"process","time":"2026-03-10T09:12:31Z","host":"web01","pid":4410,"ppid":900,"parent":"nginx","program":"sh","uid":33}
{"source":"process","time":"2026-03-10T09:12:40Z","host":"web01","pid":4415,"ppid":4410,"parent":"sh","program":"curl","uid":33}
{"source":"network","time":"2026-03-10T09:12:41Z","host":"web01","pid":4415,"dest_ip":"203.0.113.50","dest_port":443,"bytes_out":900}
{"source":"cloud","time":"2026-03-10T09:13:05Z","principal":"web01-app-role","action":"ListStorage","src_ip":"203.0.113.50","result":"allowed"}
```

Read them as one story:

1. The web server started a shell (PID 4410).
2. That shell started `curl` (its parent PID is 4410).
3. The same process (host and PID 4415) connected out to `203.0.113.50`.
4. Seconds later, the web server's cloud identity was used *from that same address*.

Steps 2 to 4 use join keys and time-bounded matches. These matches are clues. In this invented case, an investigation confirmed that an outsider was running commands through a flaw in the website.

#### Step 2: A rule and a labeled list

**Rule A:** alert when `parent` is `nginx` **and** `program` is `sh`.

A **label** is the verdict on what a record really was: **malicious** (part of an attack) or **benign** (harmless). The label comes from investigation, not from the rule.

Here are 12 process-start records from `web01`. `cron` is the Linux scheduler that runs jobs on a timer, and `sshd` is the remote-login service.

| # | Time (UTC) | Parent → program | What it was | Rule A alerts? | Label |
| --- | --- | --- | --- | --- | --- |
| 1 | 09:00:02 | sshd → bash | admin logs in | no | benign |
| 2 | 09:01:10 | cron → sh | backup job | no | benign |
| 3 | 09:03:00 | nginx → sh | planned health check | **yes** | benign |
| 4 | 09:04:00 | cron → logrotate | log cleanup | no | benign |
| 5 | 09:12:31 | nginx → sh | outsider's command | **yes** | malicious |
| 6 | 09:12:33 | sh → id | outsider checks the account | no | malicious |
| 7 | 09:12:40 | sh → curl | outsider's connection | no | malicious |
| 8 | 09:14:05 | nginx → sh | outsider's command | **yes** | malicious |
| 9 | 09:15:00 | cron → df | disk space check | no | benign |
| 10 | 09:17:20 | nginx → sh | outsider's command | **yes** | malicious |
| 11 | 09:20:00 | bash → curl | admin tests a web page | no | benign |
| 12 | 09:22:00 | cron → python3 | daily report | no | benign |

#### Step 3: Sort each record into one of four boxes

Every record answers two separate yes/no questions: *Did the rule alert?* and *Was it really malicious?*

```mermaid
flowchart TD
    R["One record"] --> Q{"Did the rule alert?"}
    Q -->|"yes = positive"| A{"Really malicious?"}
    Q -->|"no = negative"| B{"Really malicious?"}
    A -->|yes| TP["True positive (TP)"]
    A -->|no| FP["False positive (FP)"]
    B -->|yes| FN["False negative (FN)"]
    B -->|no| TN["True negative (TN)"]
```

Decode each name in two parts:

- The **second word** is what the rule *said*: **positive** means it alerted, **negative** means it stayed silent.
- The **first word** is whether the rule was *right*: **true** or **false**.

"Positive" does not mean "good". A true positive is a real attack that raised an alert.

| Name | Plain meaning | Records under Rule A | Count |
| --- | --- | --- | --- |
| True positive (TP) | caught attack | 5, 8, 10 | 3 |
| False positive (FP) | false alarm | 3 | 1 |
| False negative (FN) | missed attack | 6, 7 | 2 |
| True negative (TN) | correct silence | 1, 2, 4, 9, 11, 12 | 6 |

Check your work: $3 + 1 + 2 + 6 = 12$. Every record lands in exactly one box.

> [!question] Checkpoint 1  
> Records 7 and 11 both run `curl`, and Rule A is silent on both. Which box is each in, and why do they differ?

> [!check]- Answer & Why  
> Record 7 is a **false negative**: silent, but malicious, so the silence was wrong. Record 11 is a **true negative**: silent and benign, so the silence was right. The rule did the same thing both times. The labels differ, so the boxes differ. A program name alone did not settle what happened.

#### Step 4: Two questions, two fractions

The four counts fit a two-by-two table:

|  | Really malicious | Really benign |
| --- | --- | --- |
| **Rule alerted** | TP = 3 | FP = 1 |
| **Rule silent** | FN = 2 | TN = 6 |

**Precision** answers: *"Of the alerts I got, what fraction were real?"* Read **across** the "alerted" row.

$$
\text{Precision} = \frac{TP}{TP + FP} = \frac{3}{3+1} = 75\%
$$

**Recall** answers: *"Of the attack records that existed, what fraction did I alert on?"* Read **down** the "malicious" column.

$$
\text{Recall} = \frac{TP}{TP + FN} = \frac{3}{3+2} = 60\%
$$

Both have TP on top. They differ in the **group you divide by**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 300" role="img" aria-label="Two overlapping circles, alerted and malicious, inside a box of all records (svg_diagram)" style="max-width:100%;height:auto">  
 <title>Alerted and malicious records as overlapping sets (svg_diagram)</title>  
 <rect x="10" y="10" width="500" height="280" rx="8" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <circle cx="200" cy="160" r="100" fill="`#3b82f6`" fill-opacity="0.22" stroke="`#3b82f6`" stroke-width="2" />  
 <circle cx="320" cy="160" r="100" fill="`#f97316`" fill-opacity="0.22" stroke="`#f97316`" stroke-width="2" />  
 <g fill="currentColor" font-family="sans-serif" font-size="15" text-anchor="middle">  
 <text x="260" y="30">All 12 records (svg_diagram)</text>  
 <text x="140" y="55">Alerted: 4</text>  
 <text x="385" y="55">Malicious: 5</text>  
 <text x="155" y="165">FP = 1</text>  
 <text x="260" y="165">TP = 3</text>  
 <text x="365" y="165">FN = 2</text>  
 <text x="460" y="275">TN = 6</text>  
 </g>  
</svg>

In the picture, precision is the overlap as a share of the **left** circle. Recall is the overlap as a share of the **right** circle.

> [!question] Faded Example: your turn  
> **Rule D:** alert when `program` is `curl`. Step 1 is done for you: it matches records 7 and 11.  
> Fill in TP, FP, FN, and TN, then calculate precision and recall.

> [!check]- Answer & Why
>
> - TP = 1 (record 7: alerted and malicious).
> - FP = 1 (record 11: alerted but benign).
> - FN = 4 (records 5, 6, 8, 10: malicious with no alert).
> - TN = 6 (records 1, 2, 3, 4, 9, 12).
>
> Total: $1+1+4+6 = 12$. Precision is $\frac{1}{2} = 50\%$, because one of two alerts was real. Recall is $\frac{1}{5} = 20\%$, because one of five attack records raised an alert. Record 3 became a true negative: changing the rule can move a record to a different box.

---

### First-Principles Mechanism & Misconceptions

#### Why two numbers are needed

A rule can fail in two different ways: it can **speak when it should not** (FP), or **stay silent when it should not** (FN). Precision is lowered by the first. Recall is lowered by the second. Neither fraction contains both kinds of mistake, so one cannot stand in for the other.

#### Misconception: "High recall means most alerts are real"

**Predict.** Rule B alerts on **every** process start. What are its recall and precision on the 12 records?

> [!question] Predict before reading on  
> Write down both percentages.

> [!check]- Answer & Why  
> TP = 5, FP = 7, FN = 0, TN = 0. Recall is $\frac{5}{5} = 100\%$. Precision is $\frac{5}{12} \approx 42\%$. Alerting on everything guarantees that no attack record is missed, and it also alerts on every harmless one.

**Refute.** Rule B has perfect recall, yet most of its alerts (7 of 12) are false.

**Repair.** Recall never looks at false positives: FP appears nowhere in $\frac{TP}{TP+FN}$. To learn whether alerts are real, you must ask for **precision**.

#### Boundary conditions

- **Choose what you are counting first.** Here it is one process-start record. The network and cloud records helped with labeling but are not in the 12. Counting another thing, such as one whole intrusion, gives a different table. If Rule A's three hits belong to one intrusion, "did we notice the intrusion?" is yes, while record-level recall is still 60%.
- **No alerts** means $TP + FP = 0$, so precision is undefined. It is not 0% or 100%.
- **No attacks** means $TP + FN = 0$, so recall is undefined.
- **The alert list shows only TP and FP.** Misses never appear in it. You need another source, such as a manual search of the logs or a planned practice attack.
- **Recall is only as complete as your labels.** Suppose one more record that Rule A ignored turns out to be malicious. FN rises from 2 to 3, and recall falls from $\frac{3}{5}$ to $\frac{3}{6}$.

#### Counting the boxes with code

This is Group, Count with a two-part grouping key. Assume each line holds `alerted` and `malicious` as true or false.

```python
import json

counts = {}                                  # counter table
for line in lines:                           # one labeled record per line
    rec = json.loads(line)                   # line -> dictionary
    key = (rec["alerted"], rec["malicious"]) # grouping key: two answers
    counts[key] = counts.get(key, 0) + 1     # add one to that box

tp = counts.get((True,  True),  0)           # 0 if the box never occurred
fp = counts.get((True,  False), 0)
fn = counts.get((False, True),  0)
tn = counts.get((False, False), 0)

precision = tp / (tp + fp) if tp + fp else None   # None = undefined
recall    = tp / (tp + fn) if tp + fn else None
```

---

### Contrasting Cases

All rules run on the same 12 records.

| Rule | Condition | TP | FP | FN | TN | Precision | Recall |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | `nginx` starts `sh` | 3 | 1 | 2 | 6 | 75% | 60% |
| B | every process start | 5 | 7 | 0 | 0 | about 42% | 100% |
| C | `sh` starts `curl` | 1 | 0 | 4 | 7 | 100% | 20% |

Now **rank** them:

- By precision: C, then A, then B.
- By recall: B, then A, then C.

The order of B and C flips. "Which rule is best?" has no answer until you say which mistake costs more in your situation.

**Non-example.** "Rule A raised 4 alerts today" is a count, **not** precision. Until someone labels those alerts, you cannot split them into TP and FP. It tells you nothing about misses either.

---

### Exit Check (Unassisted Production)

Try each one without scrolling up.

> [!question] 1. Mechanism recall  
> What does each word in "false negative" tell you? Which boxes go into the bottom of precision, and which into the bottom of recall?

> [!check]- Answer & Why  
> **Negative:** the rule stayed silent. **False:** that was wrong, so the record was malicious. Precision divides by $TP + FP$ (everything that alerted), because it judges your alerts. Recall divides by $TP + FN$ (everything malicious), because it judges your coverage of attacks.

> [!question] 2. Discrimination  
> A rule has TP = 19, FN = 1, and FP = 181. A colleague says, "Recall is 95%, so nearly every alert is real." Is that right?

> [!check]- Answer & Why  
> No. Recall is $\frac{19}{20} = 95\%$, which is correct. Precision is $\frac{19}{200} = 9.5\%$, so fewer than 1 alert in 10 is real. The colleague used the answer to "how many attacks did we catch?" to answer "how many alerts are real?"

> [!question] 3. Novel transfer  
> A new rule watches **cloud activity** and alerts when an action comes from an address outside the office. After investigation, you have:
>
| Record | Alerted? | Label |
| --- | --- | --- |
| c1 | yes | malicious |
| c2 | yes | benign |
| c3 | yes | benign |
| c4 | no | malicious |
| c5 | no | benign |
| c6 | yes | malicious |
| c7 | no | benign |
| c8 | yes | benign |
| c9 | no | benign |
>
> (a) Fill the four boxes and calculate precision and recall.  
> (b) Later, c9 is found to be malicious. Which numbers change?

> [!check]- Answer & Why  
> **(a)** TP = 2 (c1, c6), FP = 3 (c2, c3, c8), FN = 1 (c4), TN = 3 (c5, c7, c9). Precision is $\frac{2}{5} = 40\%$. Recall is $\frac{2}{3} \approx 67\%$.
>
> **(b)** c9 moves from TN to FN, giving TN = 2 and FN = 2. Recall drops to $\frac{2}{4} = 50\%$. Precision stays 40%, because c9 raised no alert and so was never among the alerts being judged.

> [!question] 4. Spiral link: Group, Count, Rank  
> You have 10,000 labeled records. What grouping key produces the four boxes? What should you do if one key is missing from the counter table?

> [!check]- Answer & Why  
> Group by the pair **(alerted?, malicious?)**. Two yes/no fields give at most four keys. A missing key means no record fell in that box, so read it as **0**. A counter table only creates keys for things it has seen.

---

### Retention Anchors

**Primitives**

- TP: caught attack. FP: false alarm. FN: missed attack. TN: correct silence.
- Second word = what the rule said. First word = whether it was right.
- Precision $= \frac{TP}{TP+FP}$: "Of my alerts, how many were real?"
- Recall $= \frac{TP}{TP+FN}$: "Of the attack records, how many did I alert on?"

**Causal edges**

- More false alarms, with TP unchanged → lower precision.
- More misses, with TP unchanged → lower recall.
- A newly discovered miss → measured recall falls.
- A broader rule can catch more attacks and also raise more false alarms, so check both numbers.

**Refuted**

- "High recall means most alerts are real." Rule B: 100% recall, about 42% precision.
- "The number of alerts tells me how good a rule is." Without labels, it does not.

**Next:** ch00.it09, *Base Rates: Bayes by Counting*, looks at why a rule that sounds accurate can still produce mostly false alarms.
