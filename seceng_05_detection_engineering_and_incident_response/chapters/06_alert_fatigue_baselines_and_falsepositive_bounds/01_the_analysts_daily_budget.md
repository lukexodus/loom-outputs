## The Analyst's Daily Budget

### Advance Organizer

**Goal.** Before a detection rule goes live, work out how many alerts per day it will produce, and whether the people reading them can keep up.

**Prerequisite refreshers**

- **Base rates (ch00.it09):** when bad events are rare, count the actual true and false positives, because a small false positive rate applied to a huge pile of benign events can swamp the few real hits.
- **Detections as software (ch05.it06):** a rule is a version-controlled file with replay tests, and it runs in *shadow mode* (checking live events and recording matches without notifying anyone) before it goes live.

**Terms used here**

- An **alert** is a rule match that asks a person to look.
- **Triage** is that first look: close it as harmless, or escalate it for investigation.
- The **queue** is the set of alerts waiting for triage.

**When to use this procedure:** when reviewing a new or changed rule, when adding log sources or hosts, and when staffing changes.

#### Three alerts that matter

These trimmed records come from one intrusion:

```text
# Linux audit (two records, one event: same serial 88214)
type=SYSCALL msg=audit(1798161129.412:88214): syscall=59 ppid=2311 pid=9042 uid=33 comm="sh" exe="/usr/bin/dash"
type=EXECVE  msg=audit(1798161129.412:88214): argc=3 a0="sh" a1="-c" a2="id"

# Cloud API audit log
{"eventTime":"2026-12-25T01:14:41Z","eventName":"AssumeRole","sourceIPAddress":"203.0.113.50",
 "userIdentity":{"arn":"arn:aws:sts::111122223333:assumed-role/web-app/i-0abc123"},
 "requestParameters":{"roleArn":"arn:aws:iam::111122223333:role/backup-reader"}}

# Egress flow record (content encrypted, metadata only)
ts=2026-12-25T01:16:02Z src=10.0.4.17:51544 dst=198.51.100.23:443 bytes_out=48211903 bytes_in=61200
```

Read them in time order:

1. **01:12:09 UTC:** process 2311, which an ancestry walk shows is a web server worker, has a child that runs a shell.
2. **01:14:41:** the web host's own role is used from an outside address to take on a second role (role chaining).
3. **01:16:02:** a host sends about 790 times more data than it receives.

Each record could fire a good rule. The question for this unit is whether anyone will **read** those alerts.

> [!question] Entry Prediction  
> Your shell-from-web-server rule checks every process start. Shadow mode shows a false positive rate of **0.1%**. The fleet has **2,000,000** benign process starts per day. Your test attacks suggest the rule catches 90% of malicious ones. Two analysts handle triage. About how many false alerts arrive per day, and is this rule fine to ship?

> [!check]- Answer & Why  
> $0.1\% \times 2{,}000{,}000 = 2{,}000$ false alerts per day. Two people cannot read that many, so it is not fine to ship.
>
> **Why the naive step fails:** "0.1% is tiny" describes a *fraction*. Analysts receive a *count*, and the count is the fraction times the size of the pile.

---

### Conceptual Why + Worked Example

#### Three quantities

**1. Daily alert volume** ($A$) is the number of alerts arriving per day, true and false together:

$$
A = \underbrace{N_m \times r}_{\text{true alerts}} + \underbrace{N_b \times f}_{\text{false alerts}}
$$

Here $N_m$ is malicious events per day, $r$ is recall, $N_b$ is benign events per day, and $f$ is the false positive rate. With several rules, add up the alerts from all of them.

**2. Triage capacity** ($C$) is the number of alerts the team can actually triage per day:

$$
C = \frac{\text{analysts} \times \text{triage minutes per analyst per day}}{\text{minutes per alert}}
$$

**3. Backlog growth** is what happens when arrivals exceed capacity. The unread alerts carry over to the next day:

$$
B_{\text{end of day}} = \max(0,\; B_{\text{start of day}} + A - C)
$$

$B$ is the backlog, the number of alerts still waiting. If $A > C$, it grows by $A - C$ every day. If $A < C$, it shrinks, but never below zero.

```mermaid
flowchart LR
    NB["Benign events per day"] -->|"times false positive rate"| FP["False alerts"]
    NM["Malicious events per day"] -->|"times recall"| TP["True alerts"]
    FP --> Q["Alert queue"]
    TP --> Q
    O["Alerts from other live rules"] --> Q
    Q -->|"up to capacity C"| T["Triaged today"]
    Q -->|"anything above C"| B["Backlog"]
    B -->|"competes again tomorrow"| Q
```

The false positive rate acts on the large input. That is why it usually decides the size of the queue.

#### Worked example

**Given**

- $N_b = 2{,}000{,}000$ and $f = 0.1\% = 0.001$
- $N_m = 10$ malicious process starts on an intrusion day (assumed), and $r = 0.9$
- Other live rules already send 30 alerts per day
- 2 analysts, each with 360 triage minutes per day, 9 minutes per alert, working every day

**Step 1: count false alerts.** *Why first: this term is usually the largest.*

$$
2{,}000{,}000 \times 0.001 = 2{,}000
$$

**Step 2: count true alerts.** *Why: they use analyst time too.*

$$
10 \times 0.9 = 9
$$

**Step 3: total the queue.** *Why: capacity is shared, so a new rule only gets what other rules leave.*

$$
A = 30 + 2{,}000 + 9 = 2{,}039
$$

**Step 4: compute capacity.** *Why in minutes: analyst time is the real limit.*

$$
C = \frac{2 \times 360}{9} = 80
$$

**Step 5: compare.** *Why: the sign of $A - C$ tells you whether the queue can ever clear.*

$$
A - C = 2{,}039 - 80 = 1{,}959 \text{ more waiting each day}
$$

| End of day | Backlog | Wait for a newly arrived alert, oldest first ($B / C$) |
| --- | --- | --- |
| 1 | 1,959 | about 24 days |
| 2 | 3,918 | about 49 days |
| 7 | 13,713 | about 171 days |

**Step 6: translate into detection terms.** *Why: this shows what overload does to security.*

- The new rule's precision is $9 / (9 + 2{,}000) \approx 0.45\%$.
- If analysts instead picked 80 of the day's 2,039 alerts at random, a given true alert would have about a 4% chance of being read that day.
- The rule matches 90% of attacks, but only about $0.9 \times 80/2{,}039 \approx 3.5\%$ get **matched and read** the same day.

Meanwhile the attacker's temporary credential may be used and expire long before anyone opens the alert.

**Step 7: find the break-even point.** *Why: it says how far off you are.* The queue stops growing when $A \le C$. Solve for benign events:

$$
30 + 9 + 0.001 \times N_b \le 80 \quad\Rightarrow\quad N_b \le 41{,}000
$$

The fleet produces about 49 times that. This also shows why **more logs are not automatically more signal**: onboarding more hosts raises $N_b$, and false alerts rise with it.

#### Fixing the rule, not the arithmetic

A real web shell usually goes on to do something else. So require a second step: the shell, or a descendant, opens a new outbound connection shortly afterwards.

```yaml
rule: web-shell-then-connect
first:  shell start with a web server process among its ancestors
then:   new outbound connection by that shell or a descendant
join_on: stable process key (PID + start time) and ancestry
window: 5m
budget:                          # checked in review, using shadow-mode results
  benign_process_starts_per_day: 2000000
  false_positive_rate: 0.00002   # hypothetical new measurement
  recall: 0.8                    # from replay tests
```

Now false alerts are $2{,}000{,}000 \times 0.00002 = 40$ and true alerts are $10 \times 0.8 = 8$. So $A = 30 + 48 = 78$, which is under $C = 80$.

| Version | New rule's alerts per day | Total $A$ | Queue | Precision of new rule |
| --- | --- | --- | --- | --- |
| Shell from web server | 2,009 | 2,039 | grows by 1,959 per day | 0.45% |
| Shell, then connection | 48 | 78 | 2 spare slots | 16.7% |

**The price:** recall fell from 90% to 80%. A web shell that only returns command output through the web server's own reply opens no new connection, so this version misses it. Write that in the rule's residual evasion statement.

**A tempting shortcut:** alert only on the file hash of this intruder's web shell. False alerts would be near zero, so it fits any budget. Changing one byte of the file changes the hash, and the rule then catches nothing. **Low volume shows a rule is affordable, not that it is useful or durable.**

---

### Faded Example

A cloud rule watches for role use that looks like a privilege-escalating change.

- Benign management events: 500,000 per day, with $f = 0.02\% = 0.0002$
- Malicious events: 5 per day, with $r = 0.8$
- Other live rules: 25 alerts per day
- 3 analysts, each with 300 triage minutes, 12 minutes per alert
- Backlog already waiting: 40

> [!question] Fill in steps 2 to 6
>
> 1. False alerts: $500{,}000 \times 0.0002 = 100$ *(done for you)*
> 2. True alerts = ____ and total $A$ = ____
> 3. Capacity $C$ = ____
> 4. Daily backlog growth = ____
> 5. Backlog after 5 days = ____
> 6. Largest number of benign events per day that keeps the backlog from growing = ____

> [!check]- Answer & Why  
> 2. True alerts $= 5 \times 0.8 = 4$. Total $A = 25 + 100 + 4 = 129$. *The other rules' 25 use the same analysts.*  
> 3. $C = (3 \times 300)/12 = 75$.  
> 4. $129 - 75 = 54$ per day.  
> 5. $40 + 5 \times 54 = 310$. *Start from the existing backlog, not from zero.* A new arrival then waits about $310/75 \approx 4$ days.  
> 6. $25 + 4 + 0.0002 \times N_b \le 75$, so $N_b \le 230{,}000$. *Subtract the load you are keeping, then divide the remaining room by $f$.* Today's 500,000 is more than double that.

---

### Boundary Conditions & Failure Modes

| When it breaks | What happens | What to do |
| --- | --- | --- |
| **Bursts** | With $C = 80$ and a usual $A = 78$, one 200-alert day leaves 120 waiting. At 2 spare per day, clearing them takes 60 days. | Keep real spare capacity. Check busy days, not only the average. |
| **Idle time** | Spare capacity on a quiet Monday cannot be saved for Tuesday. | Apply the $\max(0, \dots)$ day by day. |
| **Unequal alerts** | 46 false alerts at 8 minutes plus 4 true ones at 120 minutes is 848 minutes. That is only 50 alerts, yet more than the 720 minutes available. | Add up minutes for each kind of alert. |
| **Counting log lines** | One audit event can span several records sharing a serial number. | Count what the rule actually evaluates, and measure $f$ against that same count. |
| **Stale rate** | A new deployment tool starts spawning shells, and $f$ changes. | Measure again in shadow mode. |
| **Fake capacity** | Bulk-closing unread alerts empties the queue. | Record them as unreviewed. A closed, unread attack was still missed. |
| **Quiet queue** | Event loss or a sensor coverage gap lowers $A$. | Check that the sensors are delivering before trusting the silence. |

#### Overload does not justify a blunt first move

> [!question] Containment rehearsal  
> An analyst reaches the three alerts above hours late, with a large backlog behind them. A teammate says: "Terminate the web host now and close the ticket." What would you do first instead, and in what order?

> [!check]- Answer & Why
>
> 1. **Cut the host off from the network but leave it running.** Its processes and memory remain available as evidence, and the attacker can no longer fetch fresh role credentials through it. Make sure connections already open are cut too; in AWS, changing a security group alone can leave them running.
> 2. **Immediately deny the existing sessions of both `web-app` and `backup-reader`.** Copied credentials work from off the instance, so isolating or terminating the host does not stop them. This also interrupts legitimate users of those roles until they get new credentials.
> 3. **Capture evidence and trace forward:** processes, open sockets, files, and everything either role did or created.
> 4. **Then eradicate:** remove the web shell and any persistence, fix the underlying weakness, and rebuild the host.
>
> **Why not terminate first:** it destroys volatile evidence and leaves the chained session alive. Clearing a ticket faster is not the same as containing the intrusion.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A new egress rule flags unusual upload-to-download ratios.
>
> - 800,000 benign flows per day, $f = 0.01\%$
> - 5 malicious flows per day, $r = 80\%$
> - Other rules: 36 alerts per day
> - 3 analysts, 300 triage minutes each, 10 minutes per alert
> - The backlog starts at zero
>
> Find $A$, $C$, and the daily growth. After which day does a newly arriving alert face a full day's wait, handling oldest first? How many analysts would stop the growth? What is the new rule's precision?

> [!check]- Answer & Why
>
> - False alerts: $800{,}000 \times 0.0001 = 80$. True alerts: $5 \times 0.8 = 4$.
> - $A = 36 + 80 + 4 = 120$.
> - $C = 900/10 = 90$.
> - Growth is 30 per day.
> - A full day's wait means $B = C = 90$, reached at the **end of day 3**.
> - Each analyst handles 30 alerts, so **4 analysts** give $C = 120$. That only breaks even, with no room for a burst.
> - Precision is $4/84 \approx 4.8\%$.
>
> **Why it matters:** a shortfall of "only 30 a day" becomes a day's delay within three days.

> [!question] Transfer: two proposals  
> Using the same rule and the original 3 analysts, a manager proposes:
>
> - **(a)** "Add flow logs from more hosts, doubling benign flows. More data means we catch more."
> - **(b)** "Replace the ratio rule with a blocklist of the attacker's destination IP. The queue will be fine."
>
> Evaluate both. State what would have to be true for (a) to help.

> [!check]- Answer & Why  
> **(a)** With no attacker activity on the added hosts, false alerts double to 160, so $A = 36 + 160 + 4 = 200$. Growth jumps from 30 to **110 per day**, and precision drops to $4/164 \approx 2.4\%$.
>
> The added data helps only if it contains attacker activity you currently cannot see, which closes a real coverage gap. Even then, those alerts must be read, so the extra collection needs extra capacity or a rule with a lower $f$.
>
> **(b)** The blocklist would likely add very few alerts, leaving the total near 36, well under 90. But the attacker can move to a new address cheaply, and recall on the new one is zero. The quiet queue would look like success. It can be a cheap *addition* for a known indicator, not a replacement for behavioral detection.

---

### Retention Anchors

**Decision triggers**

- Someone quotes a false positive rate: ask **"out of how many events per day?"**
- A new rule, host group, or log source: recompute $A$ before going live.
- A change in staffing or triage time: recompute $C$.

**Invariants**

- Alerts per day = true alerts + rate × benign pile, summed over all rules.
- If $A > C$ persists, the backlog grows without limit. Working harder for one day only delays it.
- A detection that nobody reads in time has not helped, whatever its test results say.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "A tiny false positive rate means few false alerts." | 0.1% of 2,000,000 is 2,000. |
| "The average is under capacity, so we're fine." | Bursts drain only through spare capacity. |
| "Fewer alerts means a better rule." | A rule that matches nothing is very quiet. |
| "More logs, better detection." | More benign events also mean more false alerts. |
