## Watching the Watcher

### Advance Organizer

**Where you are:** Chapter 7, streaming detection pipelines. You can now run rules over a live stream of events.

**What you already have:**

- *Build and Replay a Streaming Detector:* you built a detector with keyed state and proved it by replaying recorded events through it.
- *Persistence and Tampering:* an attacker with enough privilege can change or silence the machinery that records their actions.

**The problem this unit solves:** your alert queue is empty. That can mean nothing bad happened, or that your pipeline can no longer tell you. You will learn three checks that separate the two.

| New term | Plain meaning |
| --- | --- |
| **Pipeline lag** | How far processing is behind what has already happened |
| **Silent-source heartbeat** | A harmless signal sent on a schedule, so that its *absence* means something |
| **Canary detection event** | A harmless fake "attack" that *should* make a specific rule alert |

> [!question] Entry Prediction  
> It is 06:00, with zero alerts since midnight. Your detector passed all its replay tests. Suppose someone deleted the audit rules on host `web-03` at 02:14.
>
> 1. What would your detector output afterwards?
> 2. Would the check "is `web-03` still sending audit records?" notice?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **Nothing.** A rule runs when a matching record arrives. No record means no code runs and no alert appears.
> 2. **Possibly not.** Linux also writes some audit records from ordinary programs, such as login and session records. These do not depend on your audit rules, so the host keeps "talking" while no longer reporting program launches.
>
> A source can be noisy and blind at the same time.

---

### Concrete-to-Abstract Model

#### The quiet night, in raw records

`web-03` has IP address `10.0.4.17`. Its audit rule records every `execve` (the system call that starts a new program). The number inside `audit(...)` is time in seconds since 1 January 1970 UTC, followed by the event's serial number. Fields are trimmed with `...`.

**Host audit log, 02:14:09 UTC**

```text
type=SYSCALL msg=audit(1798164849.112:88410): syscall=59 success=yes uid=0 auid=4294967295 exe="/usr/sbin/auditctl" key="exec" ...
type=EXECVE msg=audit(1798164849.112:88410): argc=2 a0="auditctl" a1="-D"
type=CONFIG_CHANGE msg=audit(1798164849.118:88411): op=remove_rule key="exec" res=1 ...
```

`auditctl -D` means "delete all audit rules". `auid=4294967295` means no login session is attached, which fits a process descended from a background service rather than a person who logged in.

**Same log, 52 seconds later**

```text
type=USER_START msg=audit(1798164901.004:88431): uid=0 auid=0 msg='op=PAM:session_open acct="root" exe="/usr/sbin/cron" res=success' ...
```

The scheduler (`cron`) opened a session to run a job. PAM, Linux's login and session component, reported that. The program the job launched left **no `execve` record**.

**Network flow sensor (runs outside the host)**

```json
{"ts":"2026-12-25T02:19:33Z","src":"10.0.4.17","dst":"203.0.113.50","dport":443,"bytes_out":48211877,"bytes_in":91022}
```

**Cloud audit log (AWS CloudTrail, the record of cloud control requests)**

```json
{"eventTime":"2026-12-25T02:31:05Z","eventName":"AssumeRole",
 "userIdentity":{"type":"AssumedRole","arn":"arn:aws:sts::111122223333:assumed-role/web-instance-role/i-0abc"},
 "sourceIPAddress":"198.51.100.23",
 "requestParameters":{"roleArn":"arn:aws:iam::111122223333:role/backup-reader","roleSessionName":"s1"}}
```

Read these as witness statements. The host witness stopped describing program launches. A witness outside the host saw it send about 48 MB out. The cloud witness saw the machine's role used from an outside address to take on another role. Yet the alert queue shows **zero**.

#### Where an alert can die

```mermaid
flowchart LR
  G["Scheduled jobs on host<br/>(heartbeat and canary)"] --> K
  subgraph HOST["Host web-03"]
    K["Kernel audit rules"] --> A["auditd"] --> F["Forwarder<br/>(ships logs out)"]
  end
  F --> S["Stream"]
  S --> V["Validate and enrich"]
  V --> R["Rule and keyed state"]
  R --> Q["Alert queue"]
  V -.->|"rejected"| D["Dead-letter queue"]
  C["Checker on a separate machine,<br/>runs on a timer"] -.->|"heartbeat arrived?"| S
  C -.->|"rule keeping up?"| R
  C -.->|"canary alerted?"| Q
```

A break at any solid arrow produces the same visible result: an empty queue.

#### Three ways to be quiet for the wrong reason

| Failure | What happens | Check | What you measure |
| --- | --- | --- | --- |
| **Late** | Records arrive or are processed too slowly | Pipeline lag | Delay or backlog |
| **Silent** | A source stops producing or delivering | Heartbeat | Time since the last heartbeat arrived |
| **Deaf** | Records arrive, but the rule cannot match them | Canary | Whether a known trigger alerted before its deadline |

**Invariant:** an empty queue supports "it was quiet" only if, for that same time window, expected sources were heard from, processing kept up, and known triggers produced their alerts.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: Catch the silent source

**Step 1. Send the heartbeat through the path you care about.** Every minute, `cron` runs `/usr/local/sbin/heartbeat`, a copy of the do-nothing program `/bin/true`. The same `execve` rule your detections use must record it.

*Why:* a "still alive" message sent by the forwarder proves only that the forwarder is alive. It says nothing about the kernel rules.

**Step 2. Keep a list of expected sources**, such as `(web-03, audit-exec)`, taken from your inventory (the list of machines that should exist).

*Why:* if you build the list from whatever arrives, a source that never arrives is invisible.

**Step 3. Set the silence threshold.**

$$
T = (m+1)\times I + D
$$

Here $I$ is the heartbeat interval, $D$ is the largest normal delivery delay, and $m$ is the number of missed beats you tolerate. With $I=60$ s, $D=30$ s and $m=1$:

$$
T = 2\times 60 + 30 = 150 \text{ s}
$$

**Step 4. Check on a timer**, every 30 s here.

*Why:* a missing event triggers no code. Something must wake up and ask.

**Step 5. Apply it.** The last heartbeat arrived at 02:14:01.

| Check time | Age of last heartbeat | Above 150 s? |
| --- | --- | --- |
| 02:16:00 | 119 s | No |
| 02:16:30 | 149 s | No |
| 02:17:00 | 179 s | **Yes: SILENT** |

The alarm fires 171 s after the deletion, before the 02:19 upload.

**Step 6. Test competing explanations.**

| Hypothesis | Query that could disprove it | Result |
| --- | --- | --- |
| Host crashed or was shut down | Any traffic or records from it after 02:14? | Disproved: flows and session records continue |
| Forwarder failed | Are other records from this host still arriving? | Disproved: the session record arrived |
| Rules were removed | Is there evidence of a rule change just before the gap? | Supported: `auditctl -D` and `CONFIG_CHANGE` |

**Gap statement:** "No program-launch evidence for `web-03` from 02:14:09 onward. Absence of alerts in this period says nothing about activity on the host."

Records that were never generated cannot be replayed later. The removal itself also deserves its own detection rule. The heartbeat still matters, because an attacker might stop the forwarder first, so the removal record never leaves the host.

#### The check is a detector too

A heartbeat check has false alarms. With 200 hosts, if each raises just one false SILENT alert per week, that is $200/7 \approx 29$ false alerts per day. Tolerating a missed beat and grouping alerts per host reduces noise. A larger $T$ also gives an attacker more unnoticed time.

#### Worked Example 2: Measure lag

Lag has two useful forms:

- **Record lag** = newest written offset − the rule's read offset (a count).
- **Time lag** = time the rule processed a record − the record's event time (a duration). Clock skew distorts it.

A team added a chatty new log source. Arrivals are now 500 records per second, but the rule handles 400. The newest offset is 1,250,000 and the rule has read up to 1,190,000.

1. Record lag is $1{,}250{,}000 - 1{,}190{,}000 = 60{,}000$ records.
2. A newly arriving record waits about $60{,}000 / 400 = 150$ s.
3. The backlog grows by $500 - 400 = 100$ records per second. After 10 more minutes it is $120{,}000$, a wait of 300 s.

**Conclusion:** adding logs without adding capacity made every detection slower. Alert on lag that exceeds your detection-latency target. Also count records sent to the late-event path, since a delayed source can miss its correlation window.

**The limit of lag:** a dead source sends nothing, so record lag is **0**, which looks perfect. Lag cannot replace a heartbeat.

#### Worked Example 3: Prove a rule can still fire

The rule `web-tmp-exec` says: alert when user ID 33 (the web service account `www-data` on Ubuntu) runs a program located under `/tmp/`, a scratch directory anyone can write to.

A root-owned scheduled job runs this every 15 minutes:

```sh
#!/bin/sh
token=$(od -An -N8 -tx1 /dev/urandom | tr -d ' \n')  # one-time random value
report-canary web-tmp-exec web-03 "$token"           # your own command: record what to expect
install -m 0755 /bin/true "/tmp/canary-$token"       # harmless program
runuser -u www-data -- "/tmp/canary-$token"          # satisfies every rule condition
rm -f "/tmp/canary-$token"
```

The checker keeps a **ledger**, a list of canaries launched and not yet seen:

```python
def route(alert, ledger):                      # runs AFTER the rule has alerted
    entry = ledger.get((alert["host"], alert["token"]))  # token comes from the file name
    if entry and not entry["used"] and alert["event_time"] - entry["sent"] <= 120:
        entry["used"] = True                   # each token is accepted only once
        return "canary passed"
    return "send to a human"

def overdue(now, ledger):                      # runs on a timer
    return [key for key, e in ledger.items()
            if not e["used"] and now - e["sent"] > 120]   # these are DEAF or LATE
```

| Design choice | Why |
| --- | --- |
| Trigger starts on the host | It tests the kernel rule, forwarder, stream, parser and rule together |
| Root records the token | The watched web account must not be able to register its own "canaries" |
| Rule has no canary exclusion | Skipping names like `canary-*` would give attackers a hiding place |
| Canaries are excluded from quality metrics | They would distort precision |

On the last point: suppose a day has 4 real alerts, 1 of them a true attack. Precision is $1/4 = 25\%$. Mix in 96 canaries as "true positives" and it appears to be $97/100 = 97\%$.

**Reading the checks together:**

| Heartbeat | Lag | Canary | Meaning |
| --- | --- | --- | --- |
| Missing | Any | Any | Source or delivery path broken or tampered with |
| Present | High | Late | Pipeline is behind |
| Present | Low | Missing | Fault specific to that rule's path: trigger, parsing or logic |
| Present | Low | Passed | Quiet is **credible** for this path at this time |

#### Faded Practice: the cloud rule that said nothing

The cloud rule should alert when an already-assumed role calls `AssumeRole` from outside your address ranges:

```python
src = event.get("src_ip")   # gives None, with no error, if the field is absent
if (event["action"] == "AssumeRole" and event["caller_type"] == "AssumedRole"
        and src and not in_our_ranges(src)):
    alert(event)
```

**Given:**

- The cloud heartbeat is a harmless identity request (`GetCallerIdentity`) every 300 s. Normal delivery delay is up to 900 s, and you tolerate one miss.
- The last heartbeat arrived 480 s ago. Record lag is near zero.
- A cloud canary launched 40 minutes ago has not alerted. Its deadline was 20 minutes.
- Yesterday the normalizer (the stage that converts raw records to your common schema) began writing `source_ip`.

> [!question] Your turn
>
> 1. Is the source silent? Calculate $T$.
> 2. Name the failure type and the exact mechanism.
> 3. Why could replay tests still pass?
> 4. What do you fix, and can the blind period be recovered?

> [!check]- Answer & Why
>
> 1. $T = 2\times300 + 900 = 1500$ s. An age of 480 s is below it, so the source is **not silent**.
> 2. **Deaf.** The rule reads `src_ip`, which no longer exists. `.get` returns `None`, the condition is false, and no error appears.
> 3. The test events were probably saved **already normalized**, with the old field name. They bypass the changed normalizer. Tests should start from raw records and pass through every stage.
> 4. Update the rule. Make the address field required at schema validation, so that its absence goes to the dead-letter queue where you can see it, and track field completeness. Run a new canary. Then replay the retained records from the time of the change. Recovery is possible **if** the stream or an archive still holds them, and idempotent alert keys prevent duplicate alerts.

#### Misconception Repair: "No alerts means nothing is happening"

An alert requires a whole chain to succeed: something happens, is recorded, is delivered, is processed in time, is parsed, matches, and is routed. An empty queue only tells you the chain did not finish. It does not tell you where, or why.

Two related shortcuts also fail:

- **"The agent process is running."** A running program can have no rules loaded or no working connection.
- **"Events are still arriving."** On `web-03`, session records arrived while program-launch records did not.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why can a source die while record lag reads 0 and no alerts appear? Which check exposes it, and why must that check run on a timer?

> [!check]- Answer & Why  
> A dead source writes no new records. The rule reads everything already written, so the offset difference is 0. With no records, no rule logic runs. A heartbeat exposes this because it creates an **expectation** that can be violated. Only the passage of time violates it, so a timer must compare the current time with the last arrival.

> [!question] 2. Apply it somewhere new  
> A DNS tunneling rule alerts when one client requests too many unique subdomains of one parent domain within 10 minutes. The team's health check: the resolver's log forwarder sends "alive" every 30 s, and record lag is 0. There have been no alerts for three days.
>
> State what remains unproven, then design a heartbeat and a canary.

> [!check]- Answer & Why  
> **Unproven:** that the resolver still logs queries, that records parse into the fields the rule needs, that grouping and windows work, and that alerts reach the queue.
>
> **Heartbeat:** a scheduled client makes a real query for a dedicated name **through the resolver**. The checker expects the matching query log record from an inventory-listed source within $T$. Use a changing label so that each request is distinct and identifiable.
>
> **Canary:** a scheduled client queries more unique random subdomains than the threshold, within 10 minutes, under a domain **you control**. The checker records the client, a one-time token and the deadline first, then expects exactly one matching alert. Do not add that domain to the rule's exclusions.
>
> **Why both:** the heartbeat is cheap and locates a dead source quickly. The canary tests the rule itself. Heartbeat passing with the canary failing points to a problem in the canary's path, parsing or rule logic.

> [!question] 3. Find the boundary  
> All three checks pass for `web-tmp-exec`. A colleague concludes that no attacker ran a program on `web-03`. What is wrong?

> [!check]- Answer & Why  
> The canary proves that **one trigger shape** worked for **one rule** on **one path** at **the times tested**. It does not cover:
>
> - attackers running programs from other directories or accounts (test variants with evasion mutations);
> - occasional records lost under load (watch the `lost` count from `auditctl -s`, or your eBPF sensor's drop counter);
> - behavior the sensor never observes;
> - a root attacker who filters their own records while letting heartbeats and canaries through;
> - a failure between two canary runs.
>
> Independent off-host sources, such as flow records, make selective tampering harder to hide. They do not rule it out.

---

### Retention Anchors

**Core primitives**

- **Pipeline lag:** is processing keeping up?
- **Heartbeat:** is this source still being heard from?
- **Canary:** can this rule still produce an alert, end to end?

**Causal edges**

- No record arrives → no event-driven code runs → silence needs a timer to detect it.
- Arrival rate exceeds processing rate → backlog grows → alerts come later.
- Field changes unnoticed → condition is false → the rule goes deaf without an error.
- Heartbeat passes but canary fails → look at what differs between their paths.

**Boundary conditions**

- A check proves only the path it travels.
- Expected sources come from an inventory, and removing one should be a reviewed change.
- The checker can fail too. Run it separately and have an independent service alert if the checker stops reporting.
- Passing checks make quiet **credible**, never certain.
