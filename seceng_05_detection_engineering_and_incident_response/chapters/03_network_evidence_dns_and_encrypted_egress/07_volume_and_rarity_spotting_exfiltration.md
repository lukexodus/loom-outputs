## Volume and Rarity: Spotting Exfiltration

### Advance Organizer

**Exfiltration** means copying data out of an organization without permission. This unit sits at the end of the network-evidence work: you can already read DNS and encrypted-connection records, and now you use them to find stolen data on its way out.

You need three earlier ideas:

- **Flow records:** a flow record summarizes one connection (who talked to whom, when, and how many bytes went each way) without its content.
- **TLS visibility:** TLS encrypts the content, but the server name the client asks for, the Server Name Indication (SNI), is often still readable.
- **Group, count, rank:** you collect records that share a key, total them, and sort the results.

The problem to solve is that a server may make thousands of outbound connections an hour, all encrypted. You need a way to pick out the few worth reading, without seeing inside any of them.

> [!question] Entry Prediction  
> One server makes two encrypted connections to the same large, well-known cloud storage provider, at the same provider IP address. Connection A moves 2.1 GB in total. Connection B moves about 850 MB in total.
>
> Which would you investigate first? Name the **one extra fact** you most want. Commit to an answer before opening the box.

> [!check]- Answer & Why  
> You cannot choose from total size. The most useful facts are **direction** (how much was sent versus received) and **who owns the destination**.
>
> In the case below, A is almost all download from the company's own storage. B is almost all upload to a storage space that no company server had used before. The smaller connection is the alarming one. The provider's good name is the same for both, so it cannot tell them apart.

---

### Concrete-to-Abstract Model

#### The case: three sources, one server

A **build host** is a server that automatically compiles and packages software. Here it is `build-07`. All records below are simplified teaching data, with times in UTC.

**Source 1: process executions** (condensed from audit events; each real event spans several records that share a serial number).

```text
02:11:04Z build-07 auid=1004 ses=88 pid=4120 ppid=4012 exe=/usr/bin/tar
          argv: tar czf /tmp/.cache/a.tgz /srv/exports
02:13:40Z build-07 auid=1004 ses=88 pid=4177 ppid=4012 exe=/tmp/.cache/syncd
          argv: syncd copy /tmp/.cache/a.tgz r:xk-drop
```

One shell (process 4012) packed a folder into an archive, then ran a program from a temporary folder. [Inference] The arguments look like a file-copy tool that has been renamed.

**Source 2: cloud audit log.**

```text
02:03:12Z AssumeRole  by=role/build-host  role=export-reader  session=tmp1
02:04:01Z GetObject   by=export-reader/tmp1  bucket=acme-exports  key=customers-001.csv
   ... more GetObject reads by the same session until 02:09:30Z
```

The host's role switched into a role that can read customer exports, then read many files. A **bucket** is a named storage space in a cloud service. `GetObject` is a data event, so it appears only if data-event logging was turned on.

**Source 3: egress flow records.** "Out" means sent by `build-07`, and 1 MB means 1,000,000 bytes.

| Start | Server name (SNI) | Server IP | Out (MB) | In (MB) |
| --- | --- | --- | --- | --- |
| 02:00:10 | `packages.distro.example` | 198.51.100.7 | 0.09 | 45 |
| 02:03:58 | `acme-exports.storage.bigcloud.example` | 203.0.113.40 | 38 | 2,100 |
| 02:13:41 | `xk-drop.storage.bigcloud.example` | 203.0.113.40 | 840 | 14 |
| 02:20:00 | `telemetry.vendor.example` | 198.51.100.90 | 0.006 | 0.002 |

#### The picture: same provider, different owners

```mermaid
flowchart LR
    subgraph P["One cloud provider, one server IP"]
        A[("acme-exports<br/>your company's bucket")]
        X[("xk-drop<br/>owner unknown")]
    end
    A -->|"2,100 MB down"| H["build-07"]
    H -->|"840 MB up"| X
```

The data came **in** from your bucket and went **out** to another one. To a control that only asks "is this the reputable provider?", both arrows look identical.

#### Naming the three ideas

**1. Upload-to-download byte ratio.** Divide what the internal host sent by what it received:

$$
r = \frac{\text{bytes out}}{\text{bytes in}}
$$

Ordinary fetching (web pages, software packages) gives $r$ far below 1, because a small request brings back a large answer. A bulk upload reverses this. For `xk-drop`, $r = 840 / 14 = 60$.

**2. Destination rarity across hosts.** Count how many *different* internal hosts contacted this destination during a past period, here the previous 30 days. A low count means the destination is rare for your **fleet** (all your machines together). This record of past behavior is your **baseline**.

This is a different count from the *prevalence* (base rate) you used for judging detections. That one asks how often attacks occur. This one asks how many machines use a destination.

**3. Trusted-service abuse.** An attacker sends data to a legitimate, reputable service, using an account or storage space that the attacker controls. The provider is honest; the recipient is not. Cloud storage, code hosting, and chat services can all be used this way.

#### What you group by decides what looks rare

Suppose the fleet has 400 hosts.

| Grouping key | Hosts seen in previous 30 days | How it looks |
| --- | --- | --- |
| Parent domain `bigcloud.example` | 400 | Completely ordinary |
| Full name `acme-exports.storage.bigcloud.example` | 35 | Established |
| Full name `xk-drop.storage.bigcloud.example` | 0 | Never seen before |

Grouping by parent domain hides the new bucket inside the provider's popularity.

> **Invariant:** judge an upload by **how much went out**, **how lopsided it was**, and **how unfamiliar the exact destination is**. The provider's reputation answers none of these.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: ranking `build-07`

**Step 1. Group by (source host, server name) over one hour, and add up bytes.**  
*Why:* an attacker can split one upload across many connections. Adding first puts the pieces back together.

**Step 2. Compute the ratio from the totals.**  
*Why:* averaging per-connection ratios would let many tiny connections distort the result.

**Step 3. Require a minimum upload, here 100 MB.**  
*Why:* the telemetry connection has $r = 3$ but sent only 6,000 bytes. Ratios of tiny numbers mean little.

**Step 4. Look up how many hosts used each name before.**  
*Why:* backups also upload heavily. Rarity helps separate routine uploads from new ones.

| Server name | Out (MB) | $r$ | Hosts before | Out ≥ 100 MB, $r \ge 10$, hosts ≤ 2? |
| --- | --- | --- | --- | --- |
| `xk-drop.storage…` | 840 | 60 | 0 | **Yes, all three** |
| `acme-exports.storage…` | 38 | 0.018 | 35 | No |
| `packages.distro.example` | 0.09 | 0.002 | 390 | No |
| `telemetry.vendor.example` | 0.006 | 3 | 400 | No |

The thresholds 100 MB, 10, and 2 are starting choices to tune on your own data.

**Step 5. Read the other sources around the surviving flow.**  
*Why:* the flow says bytes left, but not what they were. The execution records show an archive of `/srv/exports` and a copy command one second before the upload began. The cloud log shows customer files being read minutes earlier. Together these strongly support theft of those exports. The flow record still carries no process ID, so the link to process 4177 rests on host, timing, and the command's arguments.

**Step 6. Choose a first containment action** (containment means stopping further damage).  
Block that server name at the point where traffic leaves the network, cut off the `export-reader` session's permissions, and keep the host running while you collect evidence.  
*Why:* powering off discards running processes and memory, may clear `/tmp`, and does nothing to cancel cloud credentials already issued. If you cannot block narrowly and data is still leaving, isolating the whole host from the network is reasonable.

#### The same logic as a program

Read it as the five steps above; you do not need to write it.

```python
import json

history = {}                      # server name -> hosts that used it in the PREVIOUS 30 days
with open("previous_30_days.jsonl") as f:
    for line in f:
        rec = json.loads(line)
        name = rec.get("sni") or rec["dst_ip"]      # no name visible: use the IP
        if name not in history:
            history[name] = set()                   # a set keeps each host only once
        history[name].add(rec["src_host"])

totals = {}                       # (host, server name) -> [bytes out, bytes in]
with open("last_hour.jsonl") as f:
    for line in f:
        rec = json.loads(line)
        key = (rec["src_host"], rec.get("sni") or rec["dst_ip"])
        if key not in totals:
            totals[key] = [0, 0]
        totals[key][0] += rec["bytes_out"]          # add first, divide later
        totals[key][1] += rec["bytes_in"]

for (host, name), (out, inn) in totals.items():
    ratio = out / max(inn, 1)                       # never divide by zero
    hosts_before = len(history.get(name, set()))
    if out >= 100_000_000 and ratio >= 10 and hosts_before <= 2:
        print(host, name, out, round(ratio, 1), hosts_before)
```

A live version keeps these totals updated as records arrive. It can only be as prompt as its input: some sensors write a flow record only when the connection closes, so a long upload may show up late.

#### Why each condition earns its place

These counts are illustrative. A team re-runs three versions of the rule over 30 days of stored records containing 3 test uploads they planted, among about 1,200,000 harmless (host, name, hour) groups.

| Rule | Alerts | True | False | False positive rate | Precision |
| --- | --- | --- | --- | --- | --- |
| Volume only | 900 | 3 | 897 | about 0.075% | about 0.33% |
| Volume + ratio | 150 | 3 | 147 | about 0.012% | 2% |
| Volume + ratio + rarity | 9 | 3 | 6 | 0.0005% | about 33% |

A false positive rate that sounds tiny (0.075%) still means about 30 alerts a day, nearly all harmless. Analysts stop reading queues like that (**alert fatigue**). The last rule produces about 0.3 alerts a day. All three caught the planted uploads, but that says nothing about upload styles the team did not plant.

#### Faded practice: your turn

Host `app-12`, one hour. Use the same rule.

| Destination | Connections | Total out (MB) | Total in (MB) | Hosts before |
| --- | --- | --- | --- | --- |
| D1 `backup.vendor.example` | 1 | 5,200 | 60 | 180 |
| D2 `images.cdn.example` | 25 | 12 | 900 | 310 |
| D3 `qz7.storage.bigcloud.example` | 40 | 240 | 6 | 0 |
| D4 `crash.newtool.example` | 2 | 0.04 | 0.01 | 0 |

**Done for you:** D1 has $r \approx 87$ and passes volume and ratio, but 180 hosts already use it, so it is not flagged. D2 has $r \approx 0.013$ and fails volume and ratio.

> [!question] Faded step  
> Evaluate D3 and D4. Then say what would happen to D3 if the rule tested each connection separately, assuming its 40 connections are equal in size.

> [!check]- Answer & Why  
> **D3 is flagged.** It sent 240 MB, $r = 240 / 6 = 40$, and no host had used the name before.
>
> **D4 is not flagged.** It is new and $r = 4$, but it sent only 0.04 MB. It fails both the volume floor and the ratio test. Newness alone is common and weak.
>
> **Per connection, D3 vanishes.** Each connection sends $240 / 40 = 6$ MB, far below 100 MB, so all 40 pass unnoticed. Grouping before filtering is what resists this trick.
>
> D1 is *not flagged*, which is different from *proven safe*. An attacker's account at the same vendor could use the same server name.

#### Misconception repair: "Traffic to a reputable provider is safe"

Reputation describes **who runs the servers**. It says nothing about **who receives your data** on them. Anyone, including an attacker, may be able to open an account.

Static blocklists (fixed lists of forbidden items) do not rescue you either. Ask what each one matches and how easily the attacker can change it.

| You block | Problem in this case | Attacker's cost to get around it |
| --- | --- | --- |
| The tool's file hash | Matches one exact file | Low: use a slightly altered copy or another tool |
| IP 203.0.113.40 | Also blocks your own `acme-exports` | Low: use another service or address |
| Name `xk-drop.storage…` | Useful right now | Low: create a new bucket |
| Behavior: large, lopsided, new | Needs a baseline and tuning | Higher: must change *how* the data is moved |

Blocking a known bad name is still a good containment step. It is just a weak long-term detection.

Collecting more logs would not fix this by itself. The signal came from a chosen grouping key, a known byte direction, and a history to compare against.

#### Where the rule can be beaten

| Evasion or blind spot | Why the rule misses it | Possible backstop |
| --- | --- | --- |
| Upload slowly, under 100 MB per hour | Fails the volume floor | Also total over 24 hours |
| Spread across many new names | Each total stays small | Total all rare destinations per host |
| Download junk from the same name | Lowers $r$ | Alert on very large uploads to new names, whatever $r$ is |
| Use a name many hosts already use | Fails rarity | Compare the host with its own past uploads |
| Send a false server name | SNI is chosen by the client | Check it against IP and certificate evidence where visible |

Expect harmless alerts when a new backup service or business tool is first adopted. A brand-new baseline also makes nearly everything look rare until it has enough history.

---

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> A developer's laptop sends 600 MB and receives 5 MB in one hour, all to `uploads.codehost.example`. This is a popular code-hosting service, and 300 of your 400 hosts used that exact name last month.
>
> 1. What does the rule from this unit do, and why?
> 2. Explain causally why this popular destination may still need scrutiny.
> 3. What would you check next, and what would you **not** yet claim?

> [!check]- Answer & Why  
> **1. No alert.** The upload is large and $r = 600 / 5 = 120$, but 300 hosts used the name, so the rarity condition fails.
>
> **2.** Many users of one service share one server name, while the account or project receiving the data travels inside the encrypted request. Your company's project and an attacker's project can therefore look the same in flow records. The popularity belongs to the *service*, not to the *recipient*.
>
> **3.** Compare the laptop with its own history: has it ever uploaded this much? Read the process records around that hour to see which programs ran and which files they packed or read. Check your company's audit log at the code host for a matching upload. If there is none, the data may have gone to an account outside your organization, though you should first confirm that the log would have recorded it.
>
> **Do not yet claim** theft. A developer publishing a large file would produce the same byte counts. The ratio tells you which way the data moved, not whether the movement was allowed.

---

### Retention Anchors

**Core primitives**

- **Upload-to-download ratio:** bytes out divided by bytes in, computed from grouped totals.
- **Destination rarity:** how few internal hosts used this exact destination before.
- **Trusted-service abuse:** a reputable provider carrying data to an untrusted recipient.

**Causal edges**

- Bulk upload → much more sent than received → high ratio.
- Attacker's own bucket has a distinct name → no history → rare.
- Grouping by parent domain → provider's popularity hides the new bucket.
- Summing before filtering → splitting into small connections stops working.
- Adding rarity to volume and ratio → fewer false alerts → higher precision.

**Boundary conditions**

- A high ratio is not proof of theft, and a low one is not proof of safety.
- Shared server names defeat rarity; then compare a host with its own history.
- Slow or widely spread uploads can stay under fixed thresholds.
- Flow records show movement, not content or the responsible process.

In this unit the three sources' timestamps were taken at face value. The next unit, **One Clock for Three Sources**, examines whether you can.
