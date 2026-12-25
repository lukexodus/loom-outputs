## Rehearsal A: Rule, Bounds, and Evasion Report

### Advance Organizer

**Goal.** Turn a reconstructed intrusion into a detection you can defend: a tested behavioral rule, its expected daily alerts, an upper limit on its false positives, the assumptions behind those numbers, and the ways an attacker can get past it.

**When this applies.** Use this procedure once you have a timeline and root cause, and before anyone says "we have a detection for that now."

**Refreshers**

- **Timeline and root cause (ch09.it02):** each timeline entry points to a raw record and carries an evidence grade, and the root cause is the weakness that made initial access possible.
- **Evasion mutations (ch05.it07):** you change the attack on purpose, replay it, and record which changes your rule survives.
- **Bounding false positives (ch06.it05):** zero observed false alerts does not mean a zero false positive rate, only that the rate is probably below some limit.

**The deliverable.** A **detection design memo** is a short document that ships with a rule. It states what behavior the rule detects, how it was tested, how noisy it should be, what it cannot see, and what to do when it fires. Inside it sits an **assumption register**: a table listing each thing that must stay true for the rule and its numbers to hold, how to check it, and what breaks if it is false.

### The Case

This unit restates the records it needs. All times are UTC on 2026-12-14. Host `web-07` is one of 40 identical web servers.

**Host events** come from an eBPF sensor (a small program hooked inside the operating system kernel). Each `key` is a stable process key: process ID plus start time.

```text
H1 02:11:07 exec    key=4410@021107 parent=822@000312 uid=33 exe=/usr/bin/dash
                    argv=[sh, -c, "ping -c1 x;curl -s http://169.254.169.254/latest/meta-data/iam/security-credentials/web-app-role"]
H2 02:11:07 exec    key=4412@021107 parent=4410@021107 uid=33 exe=/usr/bin/curl
H3 02:11:07 connect key=4412@021107 dst=169.254.169.254:80
```

Process `822` is a **worker** of the web service: a copy the service's main process made of itself with `fork`, without loading a new program.

**Cloud audit log** (trimmed to the key fields):

```json
C1 {"eventTime":"02:19:40","eventName":"AssumeRole",
    "userArn":".../web-app-role/i-web07","accessKeyId":"ASIA-WEB07",
    "sourceIPAddress":"198.51.100.23",
    "requestedRole":"deploy-role","roleSessionName":"backup-sync",
    "issuedKeyId":"ASIA-DEPLOY1"}
C2 {"eventTime":"02:22:13","eventName":"GetSecretValue",
    "accessKeyId":"ASIA-DEPLOY1","sourceIPAddress":"198.51.100.23"}
```

**Egress flow record** (metadata about traffic leaving the host; the contents are encrypted):

```json
F1 {"ts":"02:31:05","src":"10.0.4.17","dst":"203.0.113.66","dport":443,
    "sni":"cdn-metrics.example","bytes_out":48210344,"bytes_in":30112}
```

`sni` is the server name the client announces when it opens an encrypted connection.

```mermaid
flowchart LR
    W["Web worker 822<br/>(input reaches a shell)"] -->|"strong: parent key"| S["H1: sh"]
    S -->|"strong: parent key"| C["H2, H3: curl reaches<br/>metadata service"]
    C -->|"inferred: same role and instance,<br/>8 min later"| A["C1: AssumeRole from<br/>outside address"]
    A -->|"strong: issued key ID"| G["C2: secret read"]
    S -.->|"weak: same host address only"| F["F1: 48 MB upload"]
```

**Root cause:** the web app passed user input into a shell command (**command injection**). The instance's role could also assume `deploy-role`, which widened the blast radius.

> [!question] Entry Prediction  
> A colleague replays a rule for this attack over **one quiet week** on all 40 hosts. It catches the attack and raises zero false alerts. The colleague writes "false positive rate: 0%."
>
> 1. What limit can you honestly put on false alerts per day?
> 2. What does that week say about a week with a software deployment?

> [!check]- Answer & Why
>
> 1. The week is $40 \times 7 = 280$ host-days. With zero false alerts, the **rule of three** gives a 95% upper limit of about $3/280 \approx 1.1\%$ per host-day. Across 40 hosts that is up to about $0.43$ false alerts per day. This also assumes host-days behave independently, which identical servers may not.
> 2. Almost nothing. The limit describes the conditions that were sampled. A deployment can run commands that never ran during the quiet week, on all 40 hosts at once.
>
> "Zero observed" is a fact about one sample. "0%" is a claim about every future day.

### Conceptual Why + Worked Example

The procedure has six moves. Each protects against a specific way of fooling yourself.

| Move | Question it answers | Failure it prevents |
| --- | --- | --- |
| 1. Pick the behavior | What must the attacker do? | Rule dies when the attacker changes tools |
| 2. Write rule and data needs | What exactly is matched? | Rule depends on fields you do not have |
| 3. Replay and mutate | Does it fire when it should? | Untested confidence |
| 4. Bound and budget | How noisy can it be? | Alert fatigue |
| 5. Register assumptions | When do the numbers expire? | Stale claims treated as facts |
| 6. Write the response | What happens on alert? | Panic actions that destroy evidence |

#### Move 1: Pick the behavior

Start from the attacker's required step, not from the strings in your dump.

| Candidate | Pyramid of Pain level | Cost to the attacker to change it | Verdict |
| --- | --- | --- | --- |
| Block `203.0.113.66` | IP address | Minutes: rent another server | Useful for hunting this incident only |
| Block the hash of a dropped tool | File hash | Seconds: change one byte | The attack used `curl`, a normal system tool |
| Web server starts `dash` or `curl` | Tool | Low: use `python` or `bash` | Too tied to tool choice |
| Code launched from the web service contacts the metadata service | Technique | High: needs a different route to the credential | **Chosen** |

A **blocklist** (a list of known-bad values) matches what the attacker *happened to use*. It does not provide durable detection, because the attacker controls those values and can rotate them.

The metadata service at `169.254.169.254` is the local address that hands an instance its role credentials. To steal them from inside the host this way, the attacker **must** connect to it. That requirement is the behavioral invariant.

There is one complication. The web app itself legitimately fetches credentials from that address. The difference is *who* connects. The app's workers are forks of the service and never call `execve` (the system call that loads a new program). The attacker's shell did.

#### Move 2: Write the rule and its data needs

The rule is written as declarative data (here YAML, a plain-text format), so it can be reviewed and version-controlled like code.

```yaml
id: web-new-program-to-metadata
version: 3
requires:                       # without these fields the rule is blind
  - fork, exec, exit events: host, key, parent_key, exe, argv
  - connect events: host, key, dst_ip
entity: [host, process_key]
state:                          # recorded when each process is created
  web_lineage: descends from the web service's main process
  new_program: this process, or an ancestor below the main process, called execve
select:
  event: connect
  dst_ip: [169.254.169.254, "fd00:ec2::254"]   # normalize address form first
  web_lineage: true
  new_program: true
exclude:                        # health-check command, matched exactly
  - exe: /usr/bin/curl
    argv: [curl, -q, -s, "http://169.254.169.254/latest/meta-data/instance-id"]
alert_key: [rule_id, host, process_key]        # a redelivered event cannot alert twice
group_by: [host, utc_day]
severity: high
```

Line by line, the reasoning is:

- **`state` is recorded at creation time.** If the attacker's process outlives its parent, the system reassigns it to another parent. Walking the ancestry later would lose the web service.
- **`new_program`** separates the app's own workers from anything it launched.
- **Two addresses:** the second is the same service over IPv6 (the newer address format), where enabled.
- **The exclusion is narrow.** The app's health check asks only for the instance ID. `-q` as the first argument stops `curl` from reading a settings file that could add a second request. An attacker who copies this exact command learns only the instance ID.

More logs would not have fixed a weak rule here. Collecting every DNS query adds volume, but this rule lives or dies on **field completeness**: `parent_key` present on every process event, and a known-normal baseline to compare against.

**Where it runs.** This is a streaming pipeline:

```mermaid
flowchart LR
    S["Host sensor"] --> Q["Event stream"]
    Q --> V{"Schema valid?"}
    V -->|"no"| D["Dead-letter queue"]
    V -->|"yes"| K["Keyed state:<br/>lineage per process"]
    K --> R["Host rule"]
    CL["Cloud audit log<br/>(arrives minutes late)"] --> CR["Cloud rule:<br/>off-instance use"]
    R --> J["Correlate by instance ID<br/>within 60 min"]
    CR --> J
    R --> AL["Alert"]
    CR --> AL
    J -->|"both seen"| UP["Raise to critical"]
```

The **dead-letter queue** holds events that fail the schema check, so schema drift shows up as a growing pile and not as silence. Lineage state is checkpointed (saved periodically) and expired when processes exit. Its size is small: $40 \text{ hosts} \times 200 \text{ processes} \times 200 \text{ bytes} = 1.6$ MB.

Note the sequence design. Either rule alerts **on its own**, and seeing both only raises severity. If the sequence were required, evading either step would silence everything.

#### Move 3: Replay and mutate

A **replay** runs recorded events through the rule. Tune on one window (15 October to 13 November, 30 days, 40 hosts) and keep a later window untouched for measurement.

| Version | Host-days with benign alerts (tuning) | Catches H1–H3? |
| --- | --- | --- |
| v1: any web descendant | 1,200 (workers refresh credentials daily) | Yes |
| v2: add `new_program` | 160 (health check on 4 deploy days) | Yes |
| v3: add exact exclusion | 0 | Yes |

Now mutate the attack and replay each variant in a test environment.

| Evasion mutation | Result | Why |
| --- | --- | --- |
| Copy `curl` to `/tmp/.x` | Caught | Tool name and path are not selected on |
| Use `python3 -c` instead | Caught | It is loaded with `execve`, even if the app is also Python |
| Use `bash`'s built-in networking | Caught | `bash` itself was a new program |
| Detach so the parent changes | Caught | Lineage was recorded at creation |
| Write the address in IPv6-mapped form | Caught only with normalization | `::ffff:169.254.169.254` is the same destination |
| Run code inside the worker, or trick the app into fetching the address itself | **Missed** | No `execve` happens |
| Schedule a cron job to fetch it | **Missed** | The new process descends from cron |
| Relay through another local program | **Missed** | The connecting process is outside the lineage |

The second missed route is called **server-side request forgery**: the attacker supplies an address and the server fetches it. Publishing these misses is part of the result. The cloud rule covers some of them, and a file-write watch on cron locations covers part of the scheduling route.

#### Move 4: Bound and budget

**Measurement window:** 14 November to 13 December (30 days, 40 hosts, 4 deployments, one month-end). Version 3 was frozen first. Result: **zero false alerts**.

**Why the rule of three works.** If the true false alert rate per trial were higher than about $3/n$, then seeing zero in $n$ independent trials would happen less than 5% of the time.

**Per host-day**, with $n = 1200$:

$$
\frac{3}{1200} = 0.25\% \qquad 0.0025 \times 40 = 0.1 \text{ false alerts per day at most (95\% limit)}
$$

**The independence problem.** A deployment touches all 40 hosts together. A more cautious unit is the whole day, $n = 30$: up to $3/30 = 10\%$ of days could contain a false alert, and such a day could produce 40 alerts.

**Budget.** The team can triage 20 alerts a day and existing rules use 17, leaving 3.

- A typical day fits easily: the limit is 0.1.
- A correlated burst of 40 does not fit. It leaves 37 waiting, about 13 days of spare capacity.

**Base rate.** Suppose a real attack of this kind occurs once per 100 days, or $0.01$ per day. [Speculation: no data supports this figure; it only illustrates the effect.] If false alerts sat at the limit of $0.1$, and the rule caught every attack:

$$
\text{precision} = \frac{0.01}{0.01 + 0.1} \approx 9\%
$$

The true precision may be far higher, but this evidence cannot show it. To guarantee at least 50%, false alerts must be at most $0.01$ per day, which is $0.00025$ per host-day. Showing that with zero false alerts needs $3/0.00025 = 12{,}000$ host-days, or 300 days on this fleet.

#### Move 5: The assumption register

| ID | Assumption | How to check | If false |
| --- | --- | --- | --- |
| A1 | Web workers are created by `fork` only | Look for `execve` by workers in the baseline | Workers alert constantly, or the logic needs redesign |
| A2 | Sensor runs on all 40 hosts with complete `parent_key` | Silent-source heartbeat; field completeness report; event loss counter | Attacks are missed with no sign |
| A3 | Host-days are independent | Known to be weak because of fleet-wide deploys | Use the day-level limit |
| A4 | Window represents future activity | Re-measure after quarterly patching and year-end jobs, neither sampled | The limit does not apply |
| A5 | Health-check command is unchanged | File-write watch on the script | Burst of up to 40 alerts |
| A6 | The metadata addresses are the route to the credential | Review for credentials stored in files or environment settings | Theft happens with no connection to see |

Each row has a trigger for re-checking. A number without its assumptions cannot be known to have expired.

#### Move 6: Write the response

> [!question] Predict Before Reading  
> The rule fires on `web-07`. A manager says, "Terminate the server now." What does termination destroy, and what does it leave running?

> [!check]- Answer & Why  
> It destroys **memory and live connections**, the most short-lived evidence. It leaves the **stolen credentials valid**: the attacker already holds them off the instance, including the `deploy-role` session. Termination is not the best first containment step here.

The memo's response section, in order:

1. Declare severity and name an incident lead. Start the decision log.
2. Capture memory and live connections, then snapshot the disk and record evidence hashes.
3. Isolate `web-07` at the network, which cuts off its path to fetching fresh credentials and to the attacker. If the upload is still active and the harm outweighs the lost evidence, isolate first and record why.
4. Revoke sessions issued before the cutover time on **both** `web-app-role` and `deploy-role`. Revoking only the first leaves the chained session alive.
5. Note the business impact: healthy hosts sharing `web-app-role` may be denied until they obtain newer credentials.

The other hosts run the same vulnerable code, so the injection flaw must be fixed or blocked fleet-wide. Otherwise the attacker simply re-enters.

#### The finished memo

| Section | Content |
| --- | --- |
| Behavior | A program launched from the web service contacts the metadata service |
| Rule | `web-new-program-to-metadata`, version 3 |
| Tests | Catches the recorded attack; mutation table above |
| Expected alerts | 0 benign observed; 95% limit 0.1 per day; day-level limit 10% of days |
| Triage fit | Fits 3 spare alerts per day; a fleet-wide change could break this |
| Assumptions | Register A1–A6 |
| Known bypasses | In-process code, server-side request forgery, cron, local relay |
| Health checks | Sensor heartbeat, plus a tagged canary event injected daily and auto-closed |
| Response | Move 6 |
| Rollout | Shadow mode (alerts recorded, nobody paged) through year-end jobs, then page |

### Faded Example

Complete the companion **cloud rule**: an instance role's credential used from somewhere other than its instance.

**Given:** 60 instances. Each normally reaches the cloud through a known outbound address (for `web-07`, the translated address `192.0.2.10`, shared with other web hosts) or through a private endpoint inside your network. Shadow mode ran 30 days with zero false alerts and complete records.

```yaml
id: instance-role-used-off-instance
select:
  principal_type: instance role session
  source_ip: ____________            # Blank 1
entity: instance_id
```

> [!question] Fill Blanks 1 to 4
>
> 1. Write the `source_ip` condition.
> 2. Compute the per instance-day limit, the fleet's daily limit, and the day-level limit.
> 3. Name one bypass this rule cannot see, and say which part of the Move 3 design helps.
> 4. Write one assumption register row about addresses.

> [!check]- Answer & Why  
> **1.** `source_ip: not in expected_addresses(instance_id)`, where the lookup includes both the outbound address and the private endpoint addresses. *Why:* the invariant is "used from elsewhere," so you describe what is legitimate, not which attacker addresses are bad. Listing `198.51.100.23` would be a blocklist.
>
> **2.** $n = 60 \times 30 = 1800$. Per instance-day: $3/1800 \approx 0.17\%$. Fleet: $(3/1800) \times 60 = 0.1$ per day. Day-level: $3/30 = 10\%$ of days. *Why:* for a fixed fleet, the daily limit works out to 3 divided by the number of days, so only more days tighten it.
>
> **3.** An attacker who sends the calls **through** the compromised host, or through another host behind the same shared address, appears to come from an expected address. The host rule helps if the attacker's program was launched from the web service and contacted the metadata service.
>
> **4.** Assumption: the instance-to-address table is current. Check: compare it against network configuration after each change. If false: stale entries cause bursts of false alerts, or a released address now held by someone else is trusted.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| False alerts above zero in the measurement window | The rule of three no longer applies | Report the observed count and rate, and state that $3/n$ is not the limit |
| Rule tuned and measured on the same data | The limit is too optimistic, since exclusions were fitted to it | Measure on an untouched window |
| New host type, new application, or new season | The population changed | Return to shadow mode and measure again |
| Rule or exclusion edited | Old results describe an older rule | Replay again and record a new version |
| Sensor silent or dropping events | Zero alerts may mean zero data | Check heartbeats, loss counters, and completeness first |
| Events arrive late or out of order | Lineage is unknown when the connection arrives | Allow lateness, and send later arrivals down a late-event path |
| Cloud delivery delay | Detection is slower than the attacker | State detection latency in the memo |
| Attacker changes goal or route | The "required" step is no longer required | Name the goal the invariant belongs to |

Exclusions deserve special care. Excluding "anything run by the health-check script" would be quieter to maintain, but it gives an attacker a hiding place.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A second intrusion hits a fleet of 12 database hosts running PostgreSQL.
>
> 
>
```text
D1 02:58:10 exec  key=7001 parent=6990 (database worker) uid=postgres exe=/usr/bin/dash
                  argv=[sh, -c, "mkdir -p ~/.ssh; echo 'ssh-ed25519 AAAA...' >> ~/.ssh/authorized_keys"]
D2 (found on disk afterward) /var/lib/postgresql/.ssh/authorized_keys changed at 02:58
S1 03:05:44 sshd  Accepted publickey for postgres from 198.51.100.23
```
>
> The live file-write watch currently covers only `/root/.ssh/`. A teammate reports: "I replayed a rule for database processes writing `authorized_keys` over 50 days. Zero alerts, so our limit is $3/600$."
>
> Deliver: (a) the behavior to detect, (b) the rule, (c) your verdict on the teammate's limit, (d) the limit and expected alerts if, after fixing any problem, 40 days of shadow mode on all 12 hosts gives zero false alerts, (e) two assumptions and two bypasses.

> [!check]- Answer & Why  
> **(a)** A process belonging to the database service changes an SSH authorized-keys file. This is the step that creates this persistence. The address and key text are rotatable indicators.
>
> **(b)**
>
> 
>
```yaml
select:
  event: file write or rename into place
  path: [any "/.ssh/authorized_keys", any "/.ssh/authorized_keys2"]
  db_lineage: true      # includes workers; no new_program condition
```
>
> **Do not copy `new_program` from the web rule.** A database worker can write a server file itself, without `execve` (for example, a privileged `COPY ... TO` a file). Writing SSH keys is never the database's normal job, so workers need no exemption. The second file name is also read by SSH's default settings. Renames matter because an attacker can write a temporary file and move it into place.
>
> **(c)** The limit is **invalid**. The watch never observed the database user's directory, so the rule could not have fired. Zero alerts came from zero relevant data. Extend the watch first.
>
> **(d)** $n = 12 \times 40 = 480$. Per host-day: $3/480 = 0.625\%$. Fleet: $0.00625 \times 12 = 0.075$ false alerts per day at most. Day-level: $3/40 = 7.5\%$ of days. Benign alerts observed: zero.
>
> **(e)** Assumptions, for example: the watch covers writes and renames on all 12 hosts (check with a test write and heartbeat); no legitimate database job manages SSH keys (confirm with the database team). Bypasses, for example: persistence through a scheduled job instead of a key; handing the write to a process outside the database lineage.

> [!question] Transfer: A New Population  
> Leadership wants the same rule on 200 analytics database hosts that run nightly backup programs launched by the database. A slide says: "Proven at most 0.075 false alerts per day." An engineer adds: "If it fires there, terminate the host."
>
> What is wrong with each statement, and what would you do?

> [!check]- Answer & Why  
> **The slide.** That limit belongs to one rule version, 12 hosts, and one 40-day window. Even scaling it ($0.00625 \times 200 = 1.25$ per day) is only a planning guess, not a limit for the new hosts. The backups may never touch key files, but that must be measured. Run shadow mode. If 14 days give zero false alerts, $n = 2800$, the per host-day limit is about $0.11\%$, and the fleet limit is about $3/14 \approx 0.21$ per day.
>
> **The response.** Termination loses memory evidence and may cause a serious data outage. Capture volatile evidence, snapshot the disk, and isolate the host in a way that reflects the business cost. Then remove the attacker's access paths: the added key, the database credential or flaw that gave entry, and any secrets the host held. An already open session can survive removal of the key, so it must be cut off too.

### Retention Anchors

**Decision triggers**

- "We blocked the address" → Ask what behavior is still undetected.
- "Zero false alerts" → Ask how many units, which population, which window, and whether the data was actually there.
- "Let's exclude that" → Ask what an attacker could hide inside the exclusion.
- "Kill the box" → Ask what evidence disappears and which credentials survive.

**Invariants**

- A rule ships with its memo: behavior, tests, volume, limit, assumptions, bypasses, response.
- With zero false alerts in $n$ independent units, the 95% upper limit is about $3/n$.
- A limit is valid only for the rule version and conditions that produced it.

**Common error traps**

- Reporting "0%" instead of an upper limit.
- Treating identical hosts on the same day as fully independent.
- Treating a quiet week as typical of every week.
- Copying a condition from one rule to another without rechecking why it was there.
- Listing no bypasses. That usually means the mutations were never tried.

**Next:** ch09.it04 turns the short response section into a full containment and eradication plan.
