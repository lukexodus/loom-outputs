## Measuring Normal: Baselines and First-Seen

### Advance Organizer

**Goal.** Build a baseline from historical records, then predict what it flags in three situations: its first day in use, after a software release, and when an intruder was already present while it was being built.

**When this applies.** Use it when you cannot list the bad values in advance but can ask, "Has this machine or identity done this before?"

**Refreshers**

- **Group, Count, Rank (ch00.it06):** choose a grouping key, count the records under each key, and sort the counts.
- **Shared schema (ch04.it02):** map unlike records into common fields (actor, action, target, time), so one method works on host, cloud and network logs.

In ch03.it07 you asked how rare a destination was **across hosts**. Now you also ask how rare a value is in **one entity's own past**.

**Three new terms**

| Term | Plain meaning |
| --- | --- |
| **Baseline window** | The stretch of history, with a stated start and end, that you count |
| **First-seen value** | A value with a count of zero for this entity in that history |
| **Per-entity rarity** | How small a share of this entity's historical records carry the value |

**The running system.** Two web servers, `web-01` and `web-02`, run a shop program called `shopd`. It is installed in a numbered folder such as `/srv/shop/releases/41/`. A **deployment** (putting a new version into service) creates the next number.

> [!question] Entry Prediction  
> `shopd` resizes uploaded pictures by running a tool called `convert`. Three historical command lines:
>
> 
>
```text
convert /tmp/up-8f3a.jpg -resize 400x400 /tmp/out-8f3a.jpg
convert /tmp/up-c21d.jpg -resize 400x400 /tmp/out-c21d.jpg
convert /tmp/up-07be.jpg -resize 400x400 /tmp/out-07be.jpg
```
>
> A teammate proposes: "Alert on any command line that does not appear in 14 days of history." What happens on the first day?

> [!check]- Answer & Why  
> Nearly every picture upload raises an alert. Each upload gets a new file name, so each command line is new even though the **behavior** is routine.
>
> A baseline only works on a value that **repeats during normal operation**. The program path `/usr/bin/convert` repeats. The full command line does not, and neither does a process ID. Collecting more history will not fix a value that never repeats.

### Conceptual Why + Worked Example

#### Why this works

A blocklist and a first-seen check ask different questions.

|  | Blocklist | First-seen check |
| --- | --- | --- |
| Question | Is this a known bad value? | Is this new for this entity? |
| Attacker switches to a fresh domain | Missed until the list is updated | Flagged, because it is new to the host |
| Attacker reuses a destination the host already uses | Missed unless listed | Missed |
| Legitimate change | Usually silent | Often flagged |

A first-seen check raises the attacker's cost: a fresh address or file name is no longer enough, and they must blend into what the entity already does. It measures **change**, not **malice**.

#### The procedure

```mermaid
flowchart TD
    A["1. Choose the entity and the value"] --> B["2. Fix the baseline window: start and end"]
    B --> C["3. Filter, group by entity and value, count"]
    C --> D["4. Take a later record and look it up"]
    D --> E{"Does the entity have any history?"}
    E -- "No" --> F["Report: no history, cannot compare"]
    E -- "Yes" --> G{"Is the count for this value zero?"}
    G -- "Yes" --> H["First-seen: flag it and attach context"]
    G -- "No" --> I["Seen before: report the share"]
    H --> J["5. Investigate using other evidence"]
```

| Step | Why it is there |
| --- | --- |
| Choose entity and value | "Normal" differs between machines, and the value must repeat |
| Fix the window | Anyone rerunning the rule must get the same counts |
| Keep judged records outside the window | A record counted as history can never be first-seen |
| Report "no history" separately | A new machine gives you nothing to compare against |
| Attach context | A bare "new" cannot tell an analyst what to do next |

#### Part A: Build the baseline

- **Entity:** the host.
- **Value:** the pair (parent program path, child program path).
- **Window:** from `2026-03-01T00:00:00Z` up to, but not including, `2026-03-15T00:00:00Z`.

One raw audit event that arrives after the window (shortened):

```text
type=SYSCALL msg=audit(1773566047.412:90211): arch=c000003e syscall=59 success=yes ppid=2214 pid=7781 auid=4294967295 uid=998 comm="sh" exe="/usr/bin/dash"
type=EXECVE  msg=audit(1773566047.412:90211): argc=3 a0="sh" a1="-c" a2="id"
```

The shared serial `90211` joins the two lines. This is an `execve` on `web-01` at 09:14:07 UTC. `dash` is the program behind `sh` on this server. The record gives `ppid=2214` but **not the parent's path**, so an ancestry walk using the stable process key supplies it: `shopd`.

The program below reads records already converted to one JSON object per line.

```python
import json

START, END = "2026-03-01T00:00:00Z", "2026-03-15T00:00:00Z"
count = {}   # (host, parent, exe) -> process starts in the window
total = {}   # host -> all process starts in the window

for line in open("exec_history.jsonl"):
    e = json.loads(line)
    if START <= e["ts"] < END:          # identical UTC format, so text order is time order
        key = (e["host"], e["parent"], e["exe"])
        count[key] = count.get(key, 0) + 1
        total[e["host"]] = total.get(e["host"], 0) + 1

for line in open("exec_new.jsonl"):
    e = json.loads(line)
    if e["ts"] < END:                   # never judge the records that built the baseline
        continue
    key = (e["host"], e["parent"], e["exe"])
    n = count.get(key, 0)
    if e["host"] not in total:
        print("NO HISTORY", e["ts"], key)
    elif n == 0:                        # which other hosts have this same pair?
        others = sorted({h for (h, p, x) in count if (p, x) == key[1:]})
        print("FIRST-SEEN", e["ts"], key, "also on:", others)
    else:
        print("seen", n, "of", total[e["host"]], key)
```

The baseline here never updates itself. If it silently added each new value, an attacker's second use would raise nothing.

The counts it produces:

| Parent → child | `web-01` | `web-02` |
| --- | --- | --- |
| `shopd` → `convert` | 640 | 610 |
| `cron` → `logrotate` | 14 | 14 |
| `cron` → `renew-certs` | 2 | 2 |
| `sshd` → `bash` | 6 | 0 |
| **Total** | **662** | **626** |

**Per-entity rarity** is read from this share, where $n$ means a count, $e$ an entity and $v$ a value. A smaller share means a rarer value.

$$
\text{share}(e,v)=\frac{n(e,v)}{n(e)}
$$

On `web-01`, the certificate job has a share of $2/662 \approx 0.3\%$. It is rare and entirely routine, because it runs weekly.

#### Part B: Predict day one

Assume for now that the history is clean.

| Later record | Result | Reasoning |
| --- | --- | --- |
| `web-01`: `shopd` → `dash` (15 March) | **First-seen**, on no other host | A web program starting a shell is a strong lead |
| `web-02`: `sshd` → `bash` (15 March) | **First-seen**, also on `web-01` | Possibly the first admin login there in two weeks; verify who logged in |
| `web-01`: `cron` → `renew-certs` (16 March) | Seen 2 of 662 | Rare, but not new |

The same method applies to other sources once you name the entity and value.

| Source | Entity → value | History in the window | Later record on 15 March |
| --- | --- | --- | --- |
| Egress flows | `web-01` → server name (SNI) | `api.payments.example` 9,000; `objects.storage.example` 1,200; `updates.vendor.example` 14 | 09:14:09, `cdn-sync.example`: **first-seen** |
| Cloud audit | `web-app-role` → source address | `203.0.113.10` 5,000 | 09:21:30, `ListBuckets` from `198.51.100.77`: **first-seen** |

The three flags support a timeline, with links of different strength:

- **Shell to egress:** same host, two seconds apart. This is a weak link until a process-to-connection event ties the connection to process 7781 or its child.
- **Host to cloud call:** the role session name is the instance ID of `web-01`. That ties the credential to this machine, while the source address shows it being used somewhere else.

#### Part C: Predict the day after a deployment

On 18 March, release 42 goes live. The parent path changes from `/releases/41/` to `/releases/42/`.

Every `shopd` → `convert` start is now first-seen, although nothing about the behavior changed. From the history, that is $(640+610)/14 \approx 89$ false alerts a day. With a triage capacity of 30 a day, the backlog grows by about 59 a day, and a real shell alert sits inside it.

**Repair:** normalize the part that is expected to change, in both history and new records.

```python
import re
e["parent"] = re.sub(r"/releases/\d+/", "/releases/*/", e["parent"])
```

The old pairs match again. If release 42 also starts running `ffmpeg` for the first time, that pair **still flags**, which is useful: check it against the release's change record.

The cost is that any program sitting at a matching `shopd` path now looks like `shopd`, whatever its release number. Record that as residual evasion, and watch writes to the release folder.

#### Part D: Predict what happens if the intruder is in the history

Now suppose the intruder arrived on **10 March** and ran the shell three times before the window closed.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 190" role="img" aria-label="Baseline window versus intrusion (svg_diagram)">  
 <title>Baseline window versus intrusion (svg_diagram)</title>  
 <rect x="0" y="0" width="720" height="190" fill="`#ffffff`" />  
 <text x="40" y="22" font-size="14" fill="`#111111`">Intruder inside the baseline window (svg_diagram)</text>  
 <rect x="40" y="45" width="420" height="40" fill="`#dbeafe`" stroke="`#1d4ed8`" />  
 <text x="50" y="70" font-size="13" fill="`#111111`">Baseline window: counted as history</text>  
 <rect x="460" y="45" width="230" height="40" fill="`#f3f4f6`" stroke="`#4b5563`" />  
 <text x="470" y="70" font-size="13" fill="`#111111`">Records being judged</text>  
 <rect x="310" y="100" width="380" height="30" fill="`#fee2e2`" stroke="`#b91c1c`" />  
 <text x="320" y="120" font-size="13" fill="`#111111`">Intruder active</text>  
 <line x1="310" y1="40" x2="310" y2="145" stroke="`#b91c1c`" stroke-dasharray="4 3" />  
 <line x1="460" y1="40" x2="460" y2="145" stroke="`#111111`" />  
 <text x="40" y="165" font-size="12" fill="`#111111`">1 Mar</text>  
 <text x="290" y="165" font-size="12" fill="`#111111`">10 Mar</text>  
 <text x="440" y="165" font-size="12" fill="`#111111`">15 Mar</text>  
</svg>

On 15 March the shell is "seen 3 of 665". **No first-seen flag fires.** Ranking by share does not rescue you:

| `web-01` pair | Share | First appears | Hosts |
| --- | --- | --- | --- |
| `cron` → `renew-certs` (routine) | $2/665 \approx 0.30\%$ | 2 March | 2 |
| `shopd` → `dash` (intruder) | $3/665 \approx 0.45\%$ | 10 March | 1 |
| `sshd` → `bash` (routine) | $6/665 \approx 0.90\%$ | 3 March | 1 |

The intruder's share falls between two routine ones. Three defenses help:

1. **Review the history itself.** List pairs that first appear partway through the window or exist on only one host. These are leads, not verdicts.
2. **Cut the window before the earliest known intruder activity**, then judge everything from that point on.
3. **Keep a rule that ignores history** for behavior that is wrong however often it has happened.

#### From example to detection-as-code

This is an illustrative declarative format rather than a particular product's syntax.

```yaml
- id: web-exec-first-seen
  entity: [host]
  value: [parent_path_normalized, exe_path]
  baseline_window: {from: "2026-03-01T00:00:00Z", until: "2026-03-10T00:00:00Z"}
  selection: {event: process_start, host: "web-*"}
  fire_when: baseline_count == 0
  attach: [entity_total, other_hosts_with_value]
  rollout: shadow        # record matches without paging anyone

- id: web-app-starts-shell
  selection:
    event: process_start
    parent_path_normalized: "/srv/shop/releases/*/bin/shopd"
    exe_path: ["/usr/bin/dash", "/usr/bin/bash"]
  uses_baseline: false
```

Both rules can be evaded. An attacker may act entirely inside the `shopd` process, or start a shell or tool not named in the second rule after it has entered the history.

### Faded Example

> [!question] Complete the cloud baseline  
> An `AssumeRole` record, shortened:
>
> 
>
```json
{"eventTime":"2026-03-16T03:12:44Z","eventName":"AssumeRole",
 "userIdentity":{"type":"IAMUser","userName":"dana"},
 "sourceIPAddress":"198.51.100.23",
 "requestParameters":{"roleArn":"arn:aws:iam::111122223333:role/deploy-role"}}
```
>
> **Entity:** the role being assumed. **Value:** (caller, source address). **Window:** 1 March up to 15 March.
>
> History for `deploy-role`: the build server `ci-runner` from `203.0.113.50`, 56 times; `dana` from `192.0.2.14`, 3 times. History for `backup-role`: `backup-service` from `203.0.113.60`, 14 times.
>
> Fill in the blanks.
>
> 1. Total for `deploy-role`: ___
> 2. `ci-runner` from its usual address: first-seen or seen? Share: ___
> 3. The record above: ___, because ___
> 4. `backup-service` from its usual address assumes `deploy-role`: ___, because ___
> 5. If the value were the caller alone, the verdict in step 3 would become ___

> [!check]- Answer & Why
>
> 1. **59.** Only records for this entity count, so the 14 `backup-role` records are left out.
> 2. **Seen**, share $56/59 \approx 95\%$. This does not prove safety: a compromised build server would look the same.
> 3. **First-seen**, because `dana` has never used this role from that address within the window. It could be travel or a stolen long-term key; check with Dana through a separate channel and examine what the session did.
> 4. **First-seen**, because this caller has no history **on this role**. Being common elsewhere does not carry over.
> 5. **Seen** (3 of 59). The simpler value raises fewer alerts from changing home addresses, but it cannot notice Dana's key being used from a new place.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| New host or identity | Everything looks new | Report "no history"; if you compare with similar entities, label it as borrowed |
| Window shorter than a job's cycle | Monthly or yearly work flags | Choose a window that covers known cycles, or check the job schedule |
| Value never repeats | Almost everything flags | Use a stabler field or normalize the changing part |
| Sensor gap or lost events | Routine values appear new | Check coverage before trusting a zero |
| Late cloud delivery | History is undercounted | Select by event time and build after records have arrived |
| Some cloud data events are not logged | The action has no history and no later records | State which events the rule can see |
| Attacker uses known programs or destinations | No first-seen flag | Add behavior, volume and direction checks |

**A flag is a lead, not permission to destroy a host.** In the 15 March case, the three sources together justify containment. Act on both paths together: deny the role sessions already issued and restrict `web-01`'s network access. Then preserve memory and process state before rebuilding. Shutting the machine down first loses memory evidence and does not by itself cancel a temporary credential already copied elsewhere.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> **Entity:** host `report-01`. **Value:** server name (SNI). **Window:** 1 May up to 29 May 2026, 00:00 UTC.
>
| Server name | Connections | First appears |
| --- | --- | --- |
| `db-metrics.internal.example` | 4,032 | 1 May |
| `mail.vendor.example` | 28 | 1 May |
| `files.sync-cdn.example` | 6 | 23 May |
| `payroll.partner.example` | 1 | 1 May |
>
> Later records:
>
> - **A.** 29 May: `files.sync-cdn.example`, 900 MB out, 2 MB in.
> - **B.** 1 June: `payroll.partner.example`.
> - **C.** 2 June: `mail-eu.vendor.example`, just after the mail software was upgraded.
> - **D.** 3 June: `drive.storage.example`, new to this host but used by 30 others.
>
> 1. Which records raise a first-seen flag?
> 2. Which worries you most, and why?
> 3. How would you change the baseline, and what happens to A and B then?

> [!check]- Answer & Why
>
> 1. **C and D.** A and B are already in history.
> 2. **A.** It first appears late in the window and sends 450 times more than it receives. It may be an intruder counted as normal. Its share is $6/4067 \approx 0.15\%$, while routine payroll is rarer at $1/4067 \approx 0.02\%$, so rarity alone ranks them the wrong way for this question.
> 3. Treat 23 May as suspect and rebuild from 1 May up to 23 May. Judge **all records from 23 May onward**, including the six that were previously history. A becomes first-seen. B stays seen because the 1 May run remains inside. Had the window started on 2 May, B would have flagged.
>
> C is plausibly caused by the upgrade, but confirm that the new name belongs to the vendor. D is common elsewhere, which lowers concern without clearing it: attackers can abuse trusted storage, so check the sending process and byte counts.

> [!question] Transfer: DNS names  
> A rule alerts when `app-07` asks for a **full query name** it has not asked for before. Normal content delivery traffic uses generated names such as `d83hf.assets.cdn.example`. An intruder starts DNS tunneling through thousands of unique names under `q.updates-check.example`.
>
> What will the rule flag, what value would you use instead, and what would still escape?

> [!check]- Answer & Why  
> **It flags both.** Generated delivery names and tunnel names are all new, so newness cannot separate them.
>
> **Use the parent domain** (the registered name, such as `cdn.example` or `updates-check.example`). The delivery domain becomes familiar, while the tunnel's parent is first-seen. Then inspect unique subdomains, label lengths and encoded-looking payloads under it. Do not simply take the last two labels: in a name ending `.co.uk`, that would give only the suffix.
>
> **Still escapes:** tunneling under a parent already in the baseline, including one introduced by the intruder during the window. A volume-of-unique-subdomains check can cover part of that gap without relying on newness.

### Retention Anchors

**Decision triggers**

- "I cannot list the bad values" → consider a first-seen check.
- "Everything is alerting" → check whether the value repeats, whether a release changed it, and whether history is missing.
- "Nothing is alerting" → check whether the activity was already inside the baseline window.

**Invariants**

- State the **entity, value, start and end** of every baseline.
- **First-seen means new in the records you counted**, not new forever.
- Judge records **outside** the window that built the baseline.

**Common error traps**

- **New is not the same as malicious.** A release or a first admin login can be new.
- **In history is not the same as safe.** An intruder's actions can be counted as normal.
- **Rare is not a verdict.** A monthly job can be rarer than an attack.

**Next:** ch06.it04, Choosing a Threshold.
