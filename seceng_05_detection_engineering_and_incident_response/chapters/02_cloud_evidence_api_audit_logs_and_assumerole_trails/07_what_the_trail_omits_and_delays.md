## What the Trail Omits and Delays

**Prerequisite:** every cloud action is an API request, and an audit record of a request names who made it, what was asked, when and with what result.

### Advance Organizer

You can already read an `AssumeRole` record and follow its issued key into later records. This unit covers two limits on that skill:

- **Omission:** some requests leave no record unless someone selected them in advance.
- **Delay:** records reach you after the action, and not necessarily in action order.

Both affect timeline reconstruction and live detection rules.

| Term | Meaning here |
| --- | --- |
| **CloudTrail** | The AWS service that produces API audit records |
| **Trail** | A configuration that says which records to deliver, and where |
| **S3** | AWS file storage, in which a **bucket** is a container and an **object** is one file in it |
| **Secrets Manager** | A vault for passwords and keys |
| **STS** | The AWS service that issues temporary credentials |

> [!question] Entry Prediction  
> A trail has default settings. An attacker assumes a role, downloads one payroll file from S3, then reads a database password from Secrets Manager.
>
> 1. How many of these three actions appear in the trail?
> 2. Will the records reach you in that order?

> [!check]- Answer & Why
>
> 1. **Two.** The role assumption and the secret read are recorded. The file download is not, because reading an object is an operation on the data *inside* a resource, which is not selected by default.
> 2. **Not necessarily.** Records are delivered after the fact, and arrival order carries no promise about action order.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two witnesses to one intrusion

A web application on a virtual machine (VM) has been exploited, and the attacker holds a reverse shell.

**Witness 1:** the VM's eBPF sensor, showing process starts (all times UTC, 2026-12-01).

```text
09:14:01 pid=22817 ppid=1901  argv="sh -i"   (parent 1901: the web app)
09:14:02 pid=22831 ppid=22817 argv="aws sts assume-role --role-arn arn:aws:iam::111122223333:role/ops-sync --role-session-name sync"
09:14:20 pid=22840 ppid=22817 argv="aws s3 cp s3://payroll-exports/2026-11.csv /tmp/.c"
09:14:41 pid=22852 ppid=22817 argv="aws secretsmanager get-secret-value --secret-id prod/payroll-db"
09:15:10 pid=22860 ppid=22817 argv="aws iam create-access-key --user-name backup-svc"
```

**Witness 2:** the cloud records, trimmed, **in the order your pipeline received them**. `ingestTime` is stamped by your own collector and is not part of the CloudTrail record. Each `sourceIPAddress` (omitted) is this VM's public address.

```json
{"ingestTime":"2026-12-01T09:18:06Z","eventTime":"2026-12-01T09:15:11Z","eventName":"CreateAccessKey","eventCategory":"Management","userIdentity":{"accessKeyId":"ASIAEXAMPLEOPS"}}
{"ingestTime":"2026-12-01T09:19:44Z","eventTime":"2026-12-01T09:14:03Z","eventName":"AssumeRole","eventCategory":"Management","userIdentity":{"accessKeyId":"ASIAEXAMPLEWEB"},"responseElements":{"credentials":{"accessKeyId":"ASIAEXAMPLEOPS"}}}
{"ingestTime":"2026-12-01T09:23:50Z","eventTime":"2026-12-01T09:14:42Z","eventName":"GetSecretValue","eventCategory":"Management","userIdentity":{"accessKeyId":"ASIAEXAMPLEOPS"}}
```

#### Worked example: rebuild the story

**Step 1. Do not read top to bottom.** Read in arrival order, the key `ASIAEXAMPLEOPS` creates an access key *before* any record shows it being issued. That apparent contradiction comes from delivery, not from the attacker.

**Step 2. Sort by `eventTime`.** This gives `AssumeRole` (09:14:03), `GetSecretValue` (09:14:42), `CreateAccessKey` (09:15:11). *Why:* `eventTime` describes the action, while `ingestTime` describes your pipeline.

**Step 3. Link by issued key.** `AssumeRole` returned `ASIAEXAMPLEOPS`, and the other two records used it. *Why:* this is a recorded identity link, which is stronger than closeness in time.

**Step 4. Overlay the host records.** Three `aws` commands have matching cloud records within a second or so. The `s3 cp` at 09:14:20 has none. *Why it matters:* the missing record is expected under default settings, so it says nothing about whether the download happened.

**Step 5. Measure each delay** as ingestion time minus event time.

| Action | Event time | Ingestion time | Delay |
| --- | --- | --- | --- |
| `AssumeRole` | 09:14:03 | 09:19:44 | 341 s |
| `GetSecretValue` | 09:14:42 | 09:23:50 | 548 s |
| `CreateAccessKey` | 09:15:11 | 09:18:06 | 175 s |

**Step 6. State claims at the strength of the evidence.**

- **Shown by the cloud:** the web server's credentials assumed `ops-sync`, and that session read the secret and created a key for `backup-svc`. This assumes none of the records carries an error code (none does here).
- **Shown by the host only:** a download of the payroll file was *attempted*. A command line does not show success.
- **Next actions:** treat the file and the password as exposed, and the new key as cloud-side persistence to disable.

One host-side gap also remains. To use the new credentials, the attacker had to load them into the shell, probably with `export`. That is a shell built-in, so it starts no program and produces no `execve`.

#### Representational: where records vanish and stall

```mermaid
sequenceDiagram
    participant S as Attacker shell
    participant A as Cloud API
    participant T as CloudTrail
    participant P as Your pipeline
    S->>A: 09:14:03 AssumeRole
    A-->>T: management record
    S->>A: 09:14:20 GetObject
    Note over A,T: data event not selected, so no record
    S->>A: 09:14:42 GetSecretValue
    A-->>T: management record
    S->>A: 09:15:11 CreateAccessKey
    A-->>T: management record
    T-->>P: 09:18:06 CreateAccessKey arrives
    T-->>P: 09:19:44 AssumeRole arrives
    T-->>P: 09:23:50 GetSecretValue arrives
```

#### Abstract: the names and the invariants

|  | **Management event** | **Data event** |
| --- | --- | --- |
| What it covers | Operations on the resources themselves and account administration | Operations on or inside a resource |
| Examples | `AssumeRole`, `ListBuckets`, `CreateAccessKey`, `PutBucketPolicy`, `GetSecretValue` | `GetObject`, `PutObject`, `ListObjects`, DynamoDB `GetItem`, Lambda `Invoke` |
| Default trail | Recorded | **Not recorded** |

(DynamoDB is a database service. Lambda runs a function on demand.)

**Delivery delay** is the gap between an action and the record becoming available to you. **Event time** is when the action's request completed. **Ingestion time** is when your system received the record.

$$
\text{delay} = t_{\text{ingestion}} - t_{\text{event}}
$$

Three rules follow:

1. You can have a record only if the request produced one, your configuration selected it and it was delivered.
2. Absence is evidence only when you know that rule 1 would have been satisfied.
3. Order actions by event time. Use ingestion time to measure your pipeline.

> [!question] Faded Example  
> Host: `14:02:30 argv="aws s3 sync s3://hr-files /tmp/h"`. Default trail, in arrival order (key `K2` in all three):
>
| Ingestion | Event time | Record |
| --- | --- | --- |
| 14:06:40 | 14:02:00 | `ListBuckets`, used `K2` |
| 14:12:00 | 14:03:30 | `PutBucketPolicy`, used `K2` |
| 14:12:00 | 14:01:10 | `AssumeRole`, issued `K2` |
>
> Order the actions, compute the three delays, and say what you can claim about the `sync`.

> [!check]- Answer & Why  
> **Order:** `AssumeRole` (14:01:10), `ListBuckets` (14:02:00), `sync` attempt (14:02:30, host only), `PutBucketPolicy` (14:03:30).
>
> **Delays:** `ListBuckets` 280 s, `PutBucketPolicy` 510 s, `AssumeRole` 650 s.
>
> **Claim:** a copy of the bucket was attempted. Listing and reading objects are data events, so a default trail is silent whether the copy succeeded or failed.

---

### First-Principles Mechanism & Misconceptions

#### Why data events are left out

By default, trails record management events but leave out data events. Data events are often high in volume, and collecting them costs extra. The built-in 90-day Event history does not hold them either. [aws.amazon.com](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-events.html?tag=geekchamp00-20)[aws.amazon.com](https://docs.aws.amazon.com/ebs/latest/userguide/logging-ebs-apis-using-cloudtrail.md)

Boundary conditions:

- **The split is not read versus write.** `GetSecretValue` is a read and a management event. `PutObject` is a write and a data event.
- **"Management is recorded" assumes default settings.** A trail configured for write events only would drop `GetSecretValue`.
- **Selection is not retroactive.** Enabling data events today does not recover last week's reads.

#### Why records are late

`eventTime` is when the request completed, stamped by the host serving that API endpoint. The record then has to be collected and delivered. AWS states an average of about 5 minutes, with no guarantee, so 5 minutes is not an upper limit. Delivered log files follow no particular order. Some late records carry an `addendum` field, which can give `DELIVERY_DELAY` as the reason for a holdup in delivery. Do not rely on that field to detect ordinary lag; compare the two timestamps. [cloudtrail event reference record contents +2](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html)

[Inference] Because different hosts stamp `eventTime`, do not rest a conclusion on the order of two records from different services that are only a second or so apart.

#### Misconception 1: "The audit log records every object read by default"

- **Predict:** "No `GetObject` record, so the payroll file was not read."
- **Refute:** the host shows the `s3 cp` command. A default trail would be empty whether that command succeeded or failed.
- **Repair:** first ask, "Were data events selected for this bucket at that time?" If not, report **unknown**, not **no**.

#### Misconception 2: "Records arrive in the order the actions happened"

- **Predict:** "`CreateAccessKey` arrived first, so it happened first."
- **Refute:** it arrived first but happened last of the three.
- **Repair:** sort by `eventTime`, and expect older actions to keep appearing.

This program applies the repair to a saved file:

```python
import json
from datetime import datetime

def parse(s):  # text timestamp -> a time value we can subtract
    return datetime.fromisoformat(s.replace("Z", "+00:00"))

records = [json.loads(line) for line in open("cloud.jsonl")]  # one record per line
records.sort(key=lambda r: parse(r["eventTime"]))             # sort by action time

for r in records:
    lag = parse(r["ingestTime"]) - parse(r["eventTime"])      # delivery delay
    print(r["eventTime"], r["eventName"], int(lag.total_seconds()))
```

A live (streaming) pipeline cannot sort records it has not received. It must keep earlier records in memory long enough for late partners to arrive, and check a rule whenever either partner shows up.

#### Boundary: enabling everything is not the fix

Suppose data events cover every bucket: 2,000,000 object reads a day, 4 of them malicious. A rule catches all 4 but also flags 0.1% of benign reads, about 2,000.

$$
\text{precision} = \frac{4}{4 + 2000} \approx 0.2\%
$$

Now record only `payroll-exports` and alert when any role other than the expected `nightly-report` reads it. With 2 false alerts and the same 4 true ones, precision is $4/6 \approx 67\%$. These are illustrative numbers. The gain comes from choosing a sensitive target and knowing its normal readers. The rule still misses an attacker who uses stolen `nightly-report` credentials.

---

### Contrasting Cases

| Case | Command or situation | In a default trail? | Deciding feature |
| --- | --- | --- | --- |
| A | `aws s3 ls` (lists buckets) | Yes | About the account's resources |
| B | `aws s3 ls s3://payroll-exports` (lists objects) | No | Looks inside one resource |
| C | Secret read | Yes | Management event, although it is a read |
| D | Object upload | No | Data event, although it is a write |
| **Non-example** | A management call refused with `AccessDenied` | Yes, with an error code | A failed action is not a missing record |
| **Non-example** | Records stop after someone turns the trail's logging off | No | This is log tampering, not default omission |

For time, compare two records that both arrive at 10:40. One has event time 09:15 and is old activity surfacing late. The other has event time 10:35 and is recent. Arrival alone cannot separate them.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain how a record that arrived seconds ago can describe an action from 40 minutes ago. Name the two timestamps and say who sets each.

> [!check]- Answer & Why  
> The action completes, and the service side stamps **event time**. Delivery happens later and can be slow. Your collector stamps **ingestion time** on receipt. A fresh ingestion time shows only that the news is new to you.

> [!question] 2. Discrimination  
> Which appear in a default trail: `AssumeRole`, DynamoDB `GetItem`, Lambda `CreateFunction`, Lambda `Invoke`, `PutBucketPolicy`, `GetObject`?

> [!check]- Answer & Why  
> **Recorded:** `AssumeRole`, `CreateFunction`, `PutBucketPolicy`. These issue access or create or configure resources.
>
> **Not recorded:** `GetItem`, `Invoke`, `GetObject`. These use what is inside a resource.

> [!question] 3. Novel transfer: a broken live rule  
> A rule should alert when a key issued by `AssumeRole` creates an access key within 5 minutes. When each `CreateAccessKey` record arrives, it searches the `AssumeRole` records received in the previous 5 minutes. Run it against the worked example. What happens, and how would you fix it?

> [!check]- Answer & Why  
> **It misses the attack.** `CreateAccessKey` arrives at 09:18:06, before its `AssumeRole` arrives at 09:19:44, so the search finds nothing.
>
> **Fix:**
>
> - Join on the issued key.
> - Apply the 5-minute condition to the difference in event times, which here is 68 s.
> - Keep both kinds of record for longer than your observed delays (for example, 1 hour), and run the check when either side arrives.
>
> **Costs and limits:** longer retention uses more memory, and no rule can fire before both records arrive. Legitimate automation can match, so compare against the roles that normally create keys. An attacker who waits more than 5 minutes evades the time condition.

> [!question] 4. Novel transfer: an unanswerable question  
> A stolen user key produced a `DescribeTable` record for a customer table. No data events were selected. Your manager asks, "Did they read customer rows?" What do you report, and what do you change?

> [!check]- Answer & Why  
> **Report:** the key queried the table's description. Whether rows were read cannot be determined from this trail. Look for other evidence, such as host command records if the key was used on a monitored machine, and assess the key's permissions to bound what was possible.
>
> **Change:** select data events for that table going forward. This will not recover the past.

> [!question] 5. Spiral link  
> A log line is a witness statement, and eBPF sensors have blind spots. Name one blind spot for each witness in this intrusion, and one thing the host record adds.

> [!check]- Answer & Why  
> **Host blind spot:** the shell built-in that loaded the credentials produced no `execve`. Sensors can also lose events under load.
>
> **Cloud blind spot:** the object download was never selected for recording.
>
> **Host contribution:** it shows the attempted `s3 cp`. It testifies to what was asked, while a cloud record would testify to how the service answered.

---

### Retention Anchors

**Primitives**

- **Management event:** an operation on resources or account administration. Recorded by default.
- **Data event:** an operation on or inside a resource. Must be selected in advance.
- **Event time:** when the request completed.
- **Ingestion time:** when you received the record.
- **Delivery delay:** the time between the action and the record reaching you.

**Causal edges**

- Data events not selected → no record → the question stays open.
- Variable delivery delay → arrival order can differ from action order.
- Late partner record → arrival-window rules can miss real sequences.
- More collection without a baseline → more false alerts and lower precision.

**Refuted**

- ~~Every object read is logged by default.~~
- ~~Records arrive in action order.~~
- ~~No record means no action.~~
- ~~Collecting everything improves detection by itself.~~
