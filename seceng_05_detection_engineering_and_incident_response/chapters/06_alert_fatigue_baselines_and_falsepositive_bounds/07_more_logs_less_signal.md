## More Logs, Less Signal

> [Unverified] **This label covers the whole unit.** All hosts, records, counts and alert budgets are constructed for teaching, not observed data. Sentences marked [Inference] are reasoned and have not been checked against any particular product.

### Advance Organizer

You can now write a rule, test it, and count what its false alerts cost. This unit covers the step underneath: **does the data let the rule work at all?**

Three terms first:

- **Telemetry** is the records machines emit about what they did.
- **To ingest** a source is to bring its records into your detection system.
- A **parser** is the program that turns a raw record into named fields.

Three refreshers:

- **Analyst's daily budget:** a team can triage only so many alerts per day, and the excess piles up as backlog.
- **Shared schema:** unlike records are mapped into common fields (actor, action, target, time).
- **First rule:** a selection says what to match, an exclusion says what to set aside, and you explain both.

The order matters here. We need to know **what a rule requires** before we can measure whether a field is **complete enough**, and we need that measurement before we can notice it **changing over time**.

> [!question] Entry Prediction  
> Rule R1 says: *alert when a web server process starts a shell.* Your exec records (one record each time a program is started) show the new program's path, but the parent program's path is always empty.
>
> Which change lets R1 work?
>
> - **A.** Add firewall flow records, ten times your current volume.
> - **B.** Add a second collector that sends the same exec records again.
> - **C.** Fill in the parent program's path on each exec record.
>
> Commit to an answer, and say what A and B would do.

> [!check]- Answer & Why  
> **C.** R1 compares the parent program with a list of web servers. An empty value never matches, so R1 is currently silent for every input.
>
> A adds no parent path, so it does nothing for R1. B also does nothing *today*, because two copies of an unmatchable record still do not match. After C is fixed, B would double each alert unless duplicates are grouped. Volume changed in A and B, but R1's ability to decide did not.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: three records from one intrusion

Assume the three clocks agree to within a few seconds.

**1. Linux audit record on host `web-01`** (08:11:12 UTC, trimmed):

```text
type=SYSCALL msg=audit(1797581472.412:8812): syscall=59 success=yes ppid=2210 pid=7731 auid=4294967295 uid=33 comm="sh" exe="/usr/bin/dash"
type=EXECVE  msg=audit(1797581472.412:8812): argc=3 a0="sh" a1="-c" a2=6375726C202D73202E2E2E
```

The shared serial number `8812` ties the two lines into one event. The hex value decodes to `curl -s ...` (shortened here). Imagine the full command requested the instance's role credential from the metadata service.

**2. Egress flow record with TLS metadata** (the connection starts at 08:12:40):

```text
src=10.0.4.15:51514 dst=203.0.113.50:443 bytes_out=8214 bytes_in=1102 sni=files.example.net
```

**3. Cloud API audit record** (trimmed):

```json
{"eventTime":"2026-12-18T08:14:05Z","eventName":"AssumeRole",
 "userIdentity":{"arn":"arn:aws:sts::111122223333:assumed-role/web-app-role/i-0abc123"},
 "sourceIPAddress":"203.0.113.50"}
```

Read together: a web account starts a shell, the server sends data to an outside address, then the server's role is used **from that same address**.

Notice what is missing from record 1. It says the parent is process **2210**, but not **what program 2210 was running**.

#### Representational: why the parent is missing

```mermaid
flowchart TD
    M["PID 900: php-fpm master<br/>execve was recorded"] -->|clone| W["PID 2210: worker<br/>never called execve"]
    W -->|clone| C["PID 7731: new child"]
    C -->|execve| S["PID 7731 now runs dash<br/>record says ppid=2210"]
```

Your audit rule selects only `execve`. The worker was made by `clone` and kept running the same program, so there is **no exec record for PID 2210**. A lookup by parent process ID finds nothing.

Two possible repairs:

- Also record process creation (`clone`, `fork`), then walk the ancestry back to PID 900.
- Use a sensor, such as an eBPF one, written to attach the parent's executable path to each exec event.

#### Concept 1: detection-driven data requirement

A **detection-driven data requirement** is a list, derived from one rule, of the records and fields that must exist for that rule to decide correctly. You start from the behavior and work backward to the data.

**Worked example, step 1: write the rule.**

```yaml
title: Web server process starts a shell
select:
  action: process_exec
  actor.exe: [/usr/sbin/php-fpm8.3]          # the parent program
  target.exe: [/usr/bin/dash, /usr/bin/bash] # the new program
correlation_entity: host.id
```

**Step 2: list what it needs, and why.**

| Requirement | Why | Where it comes from |
| --- | --- | --- |
| `target.exe` | Selection reads it | `exe=` in the record |
| `actor.exe` | Selection reads it | **Derived** from the parent's records or the sensor |
| `host.id` | Groups alerts | Added by the collector |
| Time, PID, arguments | Order events and triage | Audit records |
| Population: all web hosts | An unwatched host cannot match | Your host inventory |

**Step 3: separate "needed to fire" from "needed to judge".** The arguments do not affect whether R1 matches. An analyst still needs them to decide what the shell did.

> [!question] Faded example: your turn  
> Rule R2 says: *alert when an instance role's credential is used from an address that does not belong to that instance.* Using record 3, list the fields needed to fire, and name one thing R2 needs that is **not** in the record.

> [!check]- Answer & Why  
> From the record: the identity (role and instance ID inside `arn`), `sourceIPAddress`, and the action and time for ordering and triage.
>
> Not in the record: **the list of addresses that legitimately belong to instance `i-0abc123`**, including any shared outbound address it uses. Without that list, "off-instance" cannot be decided. A data requirement can include a second dataset joined on a key, here the instance ID.

#### Concept 2: field completeness

We need the requirement first because it tells us **which field, on which records**, to measure.

**Field completeness** is the share of records a rule should judge in which the field has a **usable** value. Usable means present, not a placeholder, and meaning what the rule expects.

$$
\text{completeness}=\frac{\text{records with a usable value}}{\text{records the rule should judge}}
$$

**Worked example.** Ten web hosts send 5,000 exec records in one day. The web server runs as user ID 33, so `uid=33` picks out the records that matter for R1. We cannot use `actor.exe` to pick them, because that is the field under test.

| Slice | Records | `actor.exe` usable | Completeness |
| --- | --- | --- | --- |
| All exec records | 5,000 | 4,600 | 92% |
| Web account (`uid=33`) | 400 | 0 | **0%** |

The average looks healthy while the rule is blind exactly where it needs to see. After adding process creation records and restarting the web service so its start is captured, suppose 396 of 400 resolve. That is $396/400 = 99\%$. The other 4 go into your gap statement.

"Present" can also mislead. In record 1, `auid=4294967295` means **no login ID was set**. That is normal for a background service, but it is unusable for a rule that must name the human who logged in.

> [!question] Quick check  
> A rule needs two fields on the same record. Each is 90% complete. Is the rule able to judge 81% of records?

> [!check]- Answer & Why  
> **Not necessarily.** Multiplying assumes the two gaps are independent. The true share lies between 80% (the gaps never overlap) and 90% (the gaps fall on the same records). Count the records that have **both** fields.

#### Concept 3: schema drift

Completeness is a measurement on one day. **Schema drift** is a change over time in a source's field names, structure, formats or meanings, so that your parser no longer produces what the rule expects.

Suppose a collector upgrade changes this:

```text
before:  {"exe": "/usr/bin/dash"}
after:   {"process": {"executable": "/usr/bin/dash"}}
```

A parser still reading `exe` now fills `target.exe` with nothing.

| Day | Exec records | `target.exe` completeness | R1 alerts |
| --- | --- | --- | --- |
| Monday | 5,010 | 100% | 0 |
| Tuesday | 4,980 | 100% | 0 |
| Wednesday (3 of 10 hosts upgraded) | 5,020 | 70% | 0 |
| Thursday (all upgraded) | 4,995 | 0% | 0 |

The 70% assumes the hosts send equal volumes. Record counts and alert counts look normal. Only completeness reveals that R1 stopped working.

Some drift keeps completeness at 100%. If a source switches its timestamps from UTC to UTC+1 without saying so, every time field is filled and every one is wrong by an hour. To catch this, run a harmless, known action on a real host and compare the parsed values with what you expect.

#### Abstract: the invariant rule

> A source adds detection **only if** it lets some rule correctly decide a case it could not decide before. That requires usable fields, on the records and hosts that matter, for as long as the rule runs.

```mermaid
flowchart TD
    A["Proposed source"] --> B{"Does a rule read it?"}
    B -->|No| N["Neither: no new alerts"]
    B -->|Yes| C{"New decidable cases,<br/>with usable fields?"}
    C -->|No| D{"Does it create extra alerts?"}
    D -->|No| N
    D -->|Yes| X["Noise"]
    C -->|Yes| E{"Do false alerts fit<br/>the daily budget?"}
    E -->|Yes| G["Detection"]
    E -->|No| H["Detection and noise:<br/>tune before alerting"]
```

"A rule" includes one you are writing now to use the source. "Neither" refers to alerting only. A source can still be valuable for reconstructing a timeline or measuring blast radius.

### First-Principles Mechanism & Misconceptions

**Why volume alone does nothing.** A rule is a test applied to field values. A record no rule reads cannot change any alert. A record a rule does read gives it one more chance to be right or wrong.

**Where noise comes from.** For an event rule:

$$
\text{false alerts per day}=\text{benign records judged per day}\times\text{false positive rate}
$$

> [!question] Predict  
> Your team can triage 40 alerts a day and already receives 30. You extend R1 to build servers, adding 6,000 benign records a day. On a representative test, their false positive rate is 1 in 100. Does "more coverage" help?

> [!check]- Answer & Why (Refute)  
> $6{,}000 \times 1/100 = 60$ extra false alerts. The total is $30+60=90$ against a capacity of 40, so backlog grows by 50 a day, or 250 in five days.
>
> Coverage did increase, but a real alert now waits in a much longer queue. The verdict is **detection and noise**.

**Repair.** Run the new hosts in shadow mode (results logged, nobody paged). Find the benign pattern, add a narrowly scoped exclusion, state how an attacker could hide inside it, and measure again.

**Do not trust a short quiet test.** Zero false alerts in 300 benign records puts the rough upper bound at $3/300 = 1\%$ (rule of three, assuming independent, representative records). On 6,000 records a day, that still allows about 60 false alerts.

**New sources also lack history.** A "first time seen" rule pointed at a new source can flag a great deal of ordinary activity until its baseline window has filled.

**The link to durable detection.** A file-hash blocklist needs only one field, but an attacker can change the hash cheaply. R1 targets a behavior, so it is harder to sidestep, and it demands more of your data: parent and child, correctly linked. More hashes or more unrelated logs do not supply that link. R1 still has limits: an attacker who runs code inside the web process without starting a shell evades it.

**Boundary: completeness is not coverage.** A host that sends nothing adds no records to the denominator, so completeness can read 100% while that host is invisible. Check the list of reporting hosts against your inventory, and keep event loss in the gap statement.

### Contrasting Cases

All three concern the DNS tunneling rule: *count unique subdomains per parent domain, per asking host.* It needs the full query name, the time, and the true asking host.

|  | **Case 1: resolver log** | **Case 2: forwarder log** | **Non-example: flow log** |
| --- | --- | --- | --- |
| Query name | Present | Present | Absent |
| Asking host | The real client | Only the forwarder's address | Real client, if recorded before address translation |
| Volume | Moderate | Moderate | Can be very large |
| Effect on this rule | **Detection** | Cannot attribute to a host | **Neither** |

Case 2 is instructive: the field named "client address" can be 100% filled and still name the wrong machine. The non-example is not a bad source. It can support a byte-ratio rule, but no amount of it contains a query name.

> [!question] Contrast check  
> Some hosts start sending DNS queries inside encrypted HTTPS to an outside resolver. Your resolver log still parses perfectly. What happens to this rule?

> [!check]- Answer & Why  
> It is blind for those queries, because they never pass through your resolver. Completeness on the records you have stays high. This is a coverage gap. Flow or TLS metadata may show the connection to the outside resolver, but not the query names inside.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why schema drift can disable a rule without producing any error or visible change in alert count.

> [!check]- Answer & Why  
> The parser looks for a field that has moved or changed and yields an empty or wrong value. The rule runs normally and simply finds no match. For a rule that usually fires rarely, zero alerts looks like a normal day. Field completeness and known-action tests expose the difference.

> [!question] 2. Discrimination  
> Classify each as detection, noise or neither.
>
> - **i.** Your rule "one role session reads many distinct objects" has no object-read records. You turn on data events for a sensitive storage bucket. The fields are usable and false alerts fit the budget.
> - **ii.** You add the forwarder's copy of DNS queries already in your resolver log. The DNS rule treats the forwarder as another host and alerts again.
> - **iii.** You ingest application debug logs that no rule reads.

> [!check]- Answer & Why
>
> - **i: Detection.** Management events alone did not contain the object reads, so new cases become decidable.
> - **ii: Noise.** The behavior was already visible. The second alert blames the wrong entity, and grouping by host will not merge it.
> - **iii: Neither.** No alert changes. There may be investigation value, at a storage and parsing cost.

> [!question] 3. Novel transfer  
> A rule for large uploads to rare destinations needs `dest.name` and `bytes_out` on the same record. A new proxy log has 2,000 records: 1,900 have the name, 1,600 have the byte count, and 1,550 have both. Of 500 records from database servers, which you most need to watch, 100 have both. What do you report?

> [!check]- Answer & Why  
> Overall joint completeness is $1{,}550/2{,}000 = 77.5\%$. For database servers it is $100/500 = 20\%$. Multiplying the two overall rates ($95\% \times 80\% = 76\%$) would only estimate the first figure, and would hide the second.
>
> Report that the rule cannot judge 80% of database server records received. Find out why before counting this source as protection for those servers. The other hosts may gain detection, subject to measured false alerts.

> [!question] 4. Spiral link: budget and schema  
> Capacity is 40 alerts a day and you receive 30. A proposed source adds 90,000 benign judged records a day at a false positive rate of 1 in 5,000. It names the machine `hostname`, while your shared schema uses `host.id`. What must you settle before enabling alerts?

> [!check]- Answer & Why  
> **Budget:** $90{,}000/5{,}000 = 18$ extra, for 48 a day. Backlog grows by 8 a day, so tune first.
>
> **Schema:** map `hostname` to `host.id` and confirm both identify the same machine the same way. A renamed field with mismatched values fills the column but breaks joins and alert grouping.

### Retention Anchors

**Primitives**

- **Data requirement:** rule → fields → records → hosts.
- **Field completeness:** usable values ÷ records the rule should judge, measured on the slice that matters.
- **Schema drift:** a source changes and the rule's inputs quietly stop meaning what they did.

**Causal edges**

- Missing required field → rule cannot decide → missed activity.
- More benign records judged × nonzero false positive rate → more false alerts.
- Source changes → parser mismatch → completeness drops or values turn wrong.

**Refuted misconceptions**

- "More logs mean better detection." Only newly and correctly decidable cases improve it.
- "A high average completeness is enough." It can hide 0% where it matters.
- "No alerts and normal volume mean the rule is healthy." Check the fields.

Next, you move from running a script over a saved batch of records to processing events as they arrive. The same data requirements travel with you.
