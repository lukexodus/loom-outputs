## Cold Triage of an Unseen Dump

### Advance Organizer

**Goal.** You are handed a folder of telemetry from an active intrusion that you have never seen before. By the end of this unit you can say what it covers, what is broken or missing, and which events to chase first.

**When this applies.** Use it at the start of an investigation, before you build any timeline, and again whenever a new source arrives.

**Prerequisite refreshers**

- **ch04.it08 (one timeline from three sources):** you merge unlike records by converting them to UTC and a shared schema, keeping a pointer back to each raw record.
- **ch06.it07 (more logs, less signal):** extra data helps only when you know its fields and what normal looks like, and otherwise it mostly adds noise.
- **ch08.it01 (response phases):** once hostile activity is confirmed, you declare an incident and name a lead rather than waiting for the full story.

**Three new ideas**

| Idea | Question it answers |
| --- | --- |
| **Source inventory and time coverage** | What could this bundle have shown me, for which machines, and when? |
| **Data quality check** | Can I trust what it does show? |
| **Triage priority** | Which lead do I chase first? |

> [!question] Entry Prediction  
> A teammate opens the first log file and starts reading from the top. Suppose they read perfectly and never get tired. Name two ways they can still reach a wrong conclusion.

> [!check]- Answer & Why
>
> - **File order follows one machine's clock.** If that clock is wrong, effects can appear to happen before their causes.
> - **Missing records leave no line to read.** A sensor that lost data, or was never installed, looks exactly like a quiet period.
> - **One file cannot show a chain across sources.** A stolen cloud credential used from outside never appears in the host's process log.
>
> Reading is also slow. The bundle below has 686,691 lines, which at one line per second is about 191 hours.

### Conceptual Why + Worked Example

#### Why the order is inventory, quality, then priority

Every conclusion in an investigation is either "this happened" or "this did not happen". The second kind is the dangerous one. A source can support "X did not happen" only if all of these hold:

1. It records that kind of event.
2. It was watching that machine or account.
3. It was running at that time.
4. It lost nothing relevant.

The inventory tests the first three, and the quality check tests the fourth, along with whether fields and clocks mean what you think. Only then does ranking leads make sense.

```mermaid
flowchart TD
  A[Hash originals and work on a copy] --> B[Source inventory: what, where, when]
  B --> C[Quality checks: parsing, fields, clocks, loss]
  C --> D[Write gap statements]
  D --> E[Broad behaviour queries find anchors]
  E --> F[Triage priority: harm, strength, reach]
  F --> G[Chase the top anchor backward and forward]
  G -->|new source, machine or key| B
```

#### The bundle: `case-417`

The request was for all of 2026-11-18, UTC. The export was pulled at 23:59:59.

```plaintext
case-417/
  web-01/audit.log       Linux audit records
  web-01/kmsg.log        operating system kernel messages
  ebpf/exec.jsonl        program starts seen by eBPF kernel hooks
  cloud/api_audit.jsonl  cloud control-plane API records
  net/dns.jsonl          DNS resolver queries
  net/flows_tls.jsonl    outbound connections with TLS metadata
```

#### Step 0: Preserve

```bash
find case-417 -type f -exec sha256sum {} + > case-417.sha256   # record a hash of every original
cp -a case-417 work                                            # analyse only the copy
```

*Why:* the hashes let you show later that your evidence did not change.

#### Step 1: Source inventory and time coverage

**Source inventory** means listing each source, what produces it, and which machines or accounts it watches. **Time coverage** means the period for which it would actually have recorded an event.

Read this script line by line. You do not need to write it from memory.

```python
import json, re
from datetime import datetime, timezone
from collections import Counter

# Audit lines carry "epoch seconds": seconds counted since 1970-01-01 00:00 UTC
AUDIT_STAMP = re.compile(r"msg=audit\((\d+\.\d+):(\d+)\)")

def read(path):
    """Yield (time in UTC, record) for every line; (None, None) if unreadable."""
    for line in open(path, errors="replace"):
        m = AUDIT_STAMP.search(line)
        if m:
            yield datetime.fromtimestamp(float(m[1]), timezone.utc), {"raw": line}
            continue
        try:                                        # other sources: one JSON object per line
            rec = json.loads(line)
            text = rec.get("ts") or rec["eventTime"]
            t = datetime.fromisoformat(text.replace("Z", "+00:00"))
            if t.tzinfo is None:                    # never guess a missing time zone
                raise ValueError("no time zone")
            yield t.astimezone(timezone.utc), rec
        except (ValueError, KeyError, TypeError, AttributeError):
            yield None, None                        # count it, do not silently drop it

def inventory(path, fields=()):
    times, bad, machines = [], 0, set()
    total, present = Counter(), Counter()
    for t, rec in read(path):
        if t is None:
            bad += 1
            continue
        times.append(t)
        m = rec.get("host") or rec.get("client_ip") or rec.get("src_ip")
        if m:
            machines.add(m)
        hour = t.strftime("%d %H")
        total[hour] += 1
        for f in fields:
            if f in rec:
                present[f, hour] += 1
    times.sort()
    silence = max((b - a for a, b in zip(times, times[1:])), default=None)
    print(path, len(times), "ok", bad, "bad")
    if times:
        print("  first", times[0], "last", times[-1], "longest silence", silence)
    print("  machines", sorted(machines))
    for f in fields:
        holes = [h for h in sorted(total) if present[f, h] < total[h]]
        print("  field", f, "missing during (day hour):", holes)

inventory("work/net/flows_tls.jsonl", fields=("bytes_out", "bytes_in"))
# Call inventory() the same way for each of the other log files except kmsg.log
```

The collected results, with times **as written by each source**:

| Source | Lines | Unreadable | First | Last | Longest silence |
| --- | --- | --- | --- | --- | --- |
| web-01 audit | 412,906 | 0 | 00:00:00 | 23:59:59 | 4 s |
| eBPF exec | 61,340 | 0 | 00:00:00 | 23:59:59 | 6 s |
| Cloud API | 9,874 | 0 | 00:00:04 | 23:44:52 | 6 min |
| DNS | 128,552 | 0 | 00:00:00 | 23:59:59 | 3 s |
| Flows/TLS | 74,019 | 0 | 00:00:01 | 23:59:57 | 9 s |

Audit counts are lines, not events, because one audit event can span several records sharing a serial number.

Now compare **which machines appear in which source**:

| Machine | Linux audit | eBPF exec | DNS | Flows |
| --- | --- | --- | --- | --- |
| web-01 (10.0.1.15) | yes | yes | yes | yes |
| web-02 (10.0.1.16) | **no** | yes | yes | yes |
| batch-01 (10.0.2.30) | **no** | **no** | yes | yes |

*Why this matters:* batch-01 talks on the network, but nothing in the bundle can tell you which program did the talking.

#### Step 2: Data quality checks

A **data quality check** is a test of whether records can be read, are complete, are correctly timed and were not lost.

**Check A, fields.** The script reports `bytes_out` and `bytes_in` missing from 12:00 onward. Opening one afternoon record shows why:

```json
{"ts":"2026-11-18T12:40:00Z","src_ip":"10.0.2.30","dst_ip":"203.0.113.90","dst_port":443,"sni":"cdn-sync.example.net","tx_bytes":734003200,"rx_bytes":2097152}
```

The collector renamed the fields to `tx_bytes` and `rx_bytes` (**schema drift**). A query summing only `bytes_out` would count the whole afternoon as zero upload, with no error message.

**Check B, clocks.** web-01 runs a harmless **canary** every 10 minutes: a marked program that makes one DNS query, bypassing local caches. The host and the resolver each timestamp it.

```plaintext
audit    type=SYSCALL msg=audit(1794967980.012:884001): ... exe="/usr/local/bin/canary"
         (1794967980.012 = 02:13:00.012 on web-01's clock)
resolver {"ts":"2026-11-18T02:10:00.041Z","client_ip":"10.0.1.15","qname":"canary-web01.corp.example"}
```

$$
\text{offset} = t_{\text{host}} - t_{\text{resolver}} \approx +180\text{ s}
$$

The resolver and network gateway synchronise with a time service, so we take them as the reference. web-01 is 3 minutes fast, so **subtract 180 s** from its times. The other canaries show the same offset. The eBPF sensor on web-01 reads the same host clock, so its agreement with audit proves nothing about that clock.

**Check C, loss.** The canary also tells you what *should* be there.

| Where the canary should appear | Expected | Found |
| --- | --- | --- |
| Resolver queries | 144 | 144 |
| web-01 eBPF exec | 144 | 144 |
| web-01 audit | 144 | **141** |

The missing runs are at 02:40, 02:50 and 03:00 (true time). The resolver proves web-01 was alive and running them, so audit lost records. A kernel message agrees (shown on web-01's clock):

```plaintext
2026-11-18T02:44:12+00:00 web-01 kernel: audit: audit_lost=1482 audit_rate_limit=0 audit_backlog_limit=8192
```

The audit queue (its **backlog**) overflowed and records were discarded. Notice that the longest silence was only 4 s. **Partial loss hides inside a busy log.**

**Check D, what is never recorded.** The cloud export includes management events only, so reads of stored objects are absent by design. Delivery delay also means the last several minutes before the export may be incomplete.

#### Gap statements

1. web-01 audit has loss somewhere between 02:30 and 03:10 true time, the last and next canaries it did record.
2. batch-01 has no process telemetry. web-02 has eBPF only.
3. The bundle cannot show whether stored objects were read.
4. Cloud activity near the end of the day may not have arrived yet.
5. There is no web request log, so how an attacker first reached web-01's application cannot yet be named.

**Coverage map (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 310" role="img" aria-label="Coverage of each source across 24 hours, showing audit loss, a missing sensor, renamed flow fields and three anchors" width="100%" font-family="sans-serif" font-size="12">  
 <title>Coverage map of case-417 (svg_diagram)</title>  
 <rect width="760" height="310" fill="`#ffffff`" />  
 <text x="10" y="20" font-size="14" font-weight="bold" fill="`#111111`">case-417 coverage, true UTC (svg_diagram)</text>  
 <g stroke="`#cccccc`"><line x1="200" y1="46" x2="200" y2="268" /><line x1="320" y1="46" x2="320" y2="268" /><line x1="440" y1="46" x2="440" y2="268" /><line x1="560" y1="46" x2="560" y2="268" /><line x1="680" y1="46" x2="680" y2="268" /></g>  
 <g fill="`#111111`" text-anchor="middle"><text x="200" y="40">00:00</text><text x="320" y="40">06:00</text><text x="440" y="40">12:00</text><text x="560" y="40">18:00</text><text x="680" y="40">24:00</text></g>  
 <g fill="`#111111`"><text x="10" y="65">web-01 audit</text><text x="10" y="97">web-01 eBPF exec</text><text x="10" y="129">web-02 eBPF exec</text><text x="10" y="161">batch-01 process data</text><text x="10" y="193">cloud API (management)</text><text x="10" y="225">DNS (all three)</text><text x="10" y="257">flows/TLS (all three)</text></g>  
 <g fill="`#2f66c4`"><rect x="200" y="52" width="480" height="18" /><rect x="200" y="84" width="480" height="18" /><rect x="200" y="116" width="480" height="18" /><rect x="200" y="180" width="475" height="18" /><rect x="200" y="212" width="480" height="18" /><rect x="200" y="244" width="240" height="18" /></g>  
 <rect x="250" y="52" width="13" height="18" fill="`#d9480f`" />  
 <text x="270" y="65" fill="`#ffffff`">loss within 02:30–03:10</text>  
 <rect x="200" y="148" width="480" height="18" fill="none" stroke="`#d9480f`" stroke-dasharray="5 4" />  
 <text x="440" y="161" fill="`#d9480f`" text-anchor="middle">no sensor</text>  
 <rect x="675" y="180" width="5" height="18" fill="`#f2b705`" />  
 <text x="688" y="193" fill="`#111111`">late?</text>  
 <rect x="440" y="244" width="240" height="18" fill="`#6b4c9a`" />  
 <text x="560" y="257" fill="`#ffffff`" text-anchor="middle">fields renamed</text>  
 <text x="340" y="193" fill="`#ffffff`">object reads never recorded</text>  
 <g fill="`#ffffff`" stroke="`#111111`" stroke-width="2"><circle cx="244" cy="93" r="5" /><circle cx="249" cy="189" r="5" /><circle cx="674" cy="189" r="5" /><circle cx="453" cy="253" r="5" /><circle cx="673" cy="253" r="5" /></g>  
 <text x="256" y="97" fill="`#ffffff`">A2</text>  
 <text x="260" y="193" fill="`#ffffff`">A1</text>  
 <text x="463" y="257" fill="`#ffffff`">A3</text>  
 <text x="10" y="293" fill="`#111111`">White dots: anchors (Step 3). Orange: lost or never collected. Yellow: possibly undelivered.</text>  
</svg>

#### Step 3: Find anchors with broad behaviour queries

Do not search for a list of known-bad values first, and do not read line by line. Ask questions about **behaviour**: who started what, which credential acted from where, and where data went.

First, see why a keyword is a poor start. Searching web-01 program starts for `curl` returns 2,881 hits. A health check runs it every 30 seconds (2,880 per day), so only one hit matters:

$$
\text{precision} = \frac{1}{2881} \approx 0.035\%
$$

Now ask sharper questions:

| Behaviour query | Result on this bundle |
| --- | --- |
| A server program starts a shell (anomalous lineage) | java starts `sh` on web-01 |
| A machine's role credential is used from an outside address | web-app-role used from 198.51.100.77 |
| That session raises privilege or creates credentials | AssumeRole, then CreateAccessKey |
| Large one-way upload to a destination only one machine uses | batch-01 to 203.0.113.90 |
| Match against a blocklist | web-02 looked up a listed domain, which did not resolve |

The upload query must handle both field names:

```python
sent, got, users = Counter(), Counter(), {}
for t, r in read("work/net/flows_tls.jsonl"):
    if r is None:
        continue
    out = r.get("bytes_out", r.get("tx_bytes"))
    back = r.get("bytes_in", r.get("rx_bytes"))
    if out is None or back is None:
        raise ValueError("unknown flow schema")      # fail loudly on the next rename
    key = (r["src_ip"], r["dst_ip"])
    sent[key] += out
    got[key] += back
    users.setdefault(r["dst_ip"], set()).add(r["src_ip"])

for key, n in sent.most_common():
    only_one_user = len(users[key[1]]) == 1
    if only_one_user and n > 100_000_000 and n > 10 * got[key]:
        print(key, n, got[key])
```

It finds 12 hourly connections from batch-01, 12:40 to 23:40, each sending 700 MiB and receiving 2 MiB: about 8.2 GiB out, a ratio of 350 to 1.

#### The raw records behind the anchors

**web-01, audit** (web-01's clock, so subtract 180 s):

```plaintext
type=SYSCALL msg=audit(1794968045.212:884213): arch=c000003e syscall=59 success=yes ppid=1874 pid=30211 auid=4294967295 uid=998 comm="sh" exe="/usr/bin/dash"
type=EXECVE msg=audit(1794968045.212:884213): argc=3 a0="sh" a1="-c" a2=69643B20756E616D65202D61
```

System call 59 is `execve` on this processor type. The hex field decodes to `id; uname -a`, which asks "who am I, and what system is this?". The `auid` value 4294967295 means no login ID was set, as for a background service.

**web-01, eBPF** (also web-01's clock; a later shell started by the same java process):

```json
{"ts":"2026-11-18T02:14:40.901Z","host":"web-01","pid":30240,"ppid":30238,"parent_exe":"/usr/bin/dash","exe":"/usr/bin/curl","argv":["curl","-s","http://169.254.169.254/latest/meta-data/iam/security-credentials/web-app-role"],"uid":998}
```

That address is the instance metadata service, and the request asks for the machine's temporary credentials.

**Gateway flow** (reference clock; this collector writes a record when a connection closes):

```json
{"ts":"2026-11-18T02:11:12Z","src_ip":"10.0.1.15","dst_ip":"203.0.113.44","dst_port":443,"sni":null,"duration_s":2460,"bytes_out":48211,"bytes_in":3120}
```

Without the clock correction, this connection at 02:11:12 would come almost three minutes *before* the first shell at 02:14:05. Corrected, the shell is at 02:11:05 and the connection follows 7 seconds later.

**Cloud API** (trimmed):

```json
{"eventTime":"2026-11-18T02:19:30Z","eventName":"GetCallerIdentity","sourceIPAddress":"198.51.100.77","userIdentity":{"arn":"arn:aws:sts::111122223333:assumed-role/web-app-role/i-0abc","accessKeyId":"ASIAEXAMPLEWEB"}}
{"eventTime":"2026-11-18T02:24:02Z","eventName":"AssumeRole","sourceIPAddress":"198.51.100.77","userIdentity":{"accessKeyId":"ASIAEXAMPLEWEB"},"requestParameters":{"roleArn":"arn:aws:iam::111122223333:role/backup-admin"},"responseElements":{"credentials":{"accessKeyId":"ASIAEXAMPLEBKP"}}}
{"eventTime":"2026-11-18T02:26:44Z","eventName":"CreateAccessKey","userIdentity":{"accessKeyId":"ASIAEXAMPLEBKP"},"requestParameters":{"userName":"svc-report"},"responseElements":{"accessKey":{"accessKeyId":"AKIAEXAMPLENEW"}}}
{"eventTime":"2026-11-18T23:41:10Z","eventName":"ListBuckets","sourceIPAddress":"198.51.100.77","userIdentity":{"accessKeyId":"AKIAEXAMPLENEW"}}
```

The issued-key IDs link each step to the next. `i-0abc` is web-01's instance ID.

**Evidence grade.** It is well supported that web-01's role credential was used from outside. That it left *through* that `curl` command is an **inference**, because no record shows the command's output being sent.

#### Step 4: Triage priority

**Triage priority** is the order in which you spend attention on anchors. It is not the order in which they happened. Ask three questions, in order:

1. **Can it still cause harm?** Treat "unknown" as "possibly yes".
2. **How hard is it to explain innocently?**
3. **How much will chasing it unlock?** Look for pivot keys into other sources.

| Anchor | Still harmful? | Innocent explanation? | Unlocks | Order |
| --- | --- | --- | --- | --- |
| **A1:** new long-term key for svc-report | Yes, used at 23:41 | Very unlikely | key IDs, outside address | **1** |
| **A2:** java starts a shell on web-01 | Possibly | Very unlikely | process IDs, role, 203.0.113.44 | **2** |
| **A3:** batch-01 upload | Yes, seen at 23:40 | Plausible, such as a new backup | destination and server name only | **3** |
| Blocklisted lookup on web-02 | No sign | Possible | little | parked |

A2's connection closed about 41 minutes after it opened. A newer one that is still open would not appear yet, so A2 stays "possibly".

Each top anchor gets a first **disconfirming query**, one whose answer could prove you wrong:

- **A1:** did an authorised person or job create this svc-report key? Is 198.51.100.77 one of ours?
- **A2:** is there an approved application feature or deployment that makes java run these commands?
- **A3:** does the owner of batch-01 recognise `cdn-sync.example.net`? Ask now, since this is cheap and runs in parallel.

A3 is **not linked** to A1 or A2 by any pivot key found so far. Keep it as a separate, competing hypothesis instead of forcing it into one story.

#### What you tell the incident lead now

Declare the incident on A1 and A2 without waiting for a full timeline. Flag the key as live, ask for memory and live-connection capture on web-01 and batch-01, and list the five gaps.

> [!question] Containment check  
> A teammate says, "web-01 is compromised. Terminate it now." What does that achieve, and what does it cost?

> [!check]- Answer & Why  
> It stops processes on web-01, but it **does not disable AKIAEXAMPLENEW**, which lives in the cloud account and works from the attacker's own machine. It also destroys memory and live connections, the most volatile evidence, and takes down a service.
>
> A better order is to capture volatile state, isolate web-01 from the network, then cut off credentials: deactivate the new key and revoke the role sessions by issue time, including backup-admin. Isolating first stops a live shell from fetching fresh role credentials. The lead may act on the new key immediately, since deactivation is reversible and does not depend on web-01. First check that no real job relies on it.

#### Turning hand checks into standing pipeline checks

| Found by hand | Standing check in the streaming pipeline |
| --- | --- |
| Renamed flow fields | Schema validation stage that sends failures to a dead-letter queue |
| Audit loss | Missing-canary alert and a lost-record counter alert |
| Clock offset | Alert when host and reference canary times differ too much |
| batch-01 without a sensor | Compare the asset list with machines actually reporting |

A silent-source heartbeat alone may miss the last case, because a sensor that was never installed was never registered to go silent.

### Faded Example

Bundle `case-522`, one day, UTC:

- app-07 has Linux audit only (no eBPF). A canary runs every **5 minutes**.
- The resolver logs a canary at 09:00:00. The matching audit record converts to 08:58:30.
- The resolver saw all 288 canaries. Audit has 286, missing 09:05 and 09:10.
- **Anchor X:** a file with a known-bad hash on a test machine, written three weeks ago, with no record of it running.
- **Anchor Y:** on app-07, nginx (a web server) starts `bash` at 09:03:00 on the host's clock.
- **Anchor Z:** a build system's access key, used from a never-seen address at 22:50, calls `CreateUser` and then `AttachUserPolicy` with administrator rights.

> [!question] Fill the missing steps
>
> 1. app-07's clock is ____ by ____ seconds, so Y really happened at ____.
> 2. Gap statement for audit: ____.
> 3. Priority order of X, Y, Z and the deciding reason for each: ____.

> [!check]- Answer & Why
>
> 1. The clock is **slow by 90 s**, so **add** 90 s: Y happened at **09:04:30**. Copying "subtract" from case-417 would move it the wrong way, so always derive the sign from host minus reference.
> 2. "app-07 audit lost records somewhere between the 09:00 and 09:15 canaries." This window starts before Y and continues after it, so you cannot claim the shell did nothing else.
> 3. **Z, then Y, then X.** Z shows privilege being granted recently and probably still usable. Y is strong behaviour with unknown current state. X is a file with no sign of execution. A known-bad match is a lead, but it does not outrank observed hostile behaviour.

### Boundary Conditions & Failure Modes

| Situation | How the procedure breaks | What to do |
| --- | --- | --- |
| No canary or shared event | You cannot measure clock offset exactly | Use cause-and-effect pairs to bound it, and keep an ordering uncertainty window |
| All canaries present | They only sample, so other records may still be lost | Say "no loss detected", not "complete" |
| Attacker has root on a host | Its logs can be stopped or forged | Lean on records kept elsewhere: resolver, gateway, cloud |
| Intrusion is older than the window | Attacker behaviour looks normal, so "rare" fails | Request earlier data for a baseline window |
| Connections still open | End-of-connection flow records do not show them | Capture live connections on the machine |
| Duplicate delivery | Counts are inflated | Deduplicate by the record's unique ID |
| Harm is clearly in progress | Finishing the inventory delays action | Raise it to the lead at once, then continue |

These queries found leads in **one** bundle. That does not make any of them a tested detection rule. A rule still needs a representative test window, benign replay tests and evasion mutations.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Bundle `case-630` contains eBPF program starts and DNS logs for server db-01. There are no flow logs and no cloud records.
>
> - The sensor's lost-event counter read 0 at 13:00 and 5,200 at 14:00.
> - db-01 queried 6,000 unique subdomains of one unfamiliar parent domain between 13:50 and 14:05, with long encoded-looking labels.
> - No suspicious program start appears between 13:00 and 14:00.
>
> Write the gap statements, name the anchor, set its priority and give your first pivot.

> [!check]- Answer & Why  
> **Gaps.** eBPF events were lost at some point between 13:00 and 14:00, so the lack of a suspicious start proves nothing. Without flow logs, you cannot say whether data also left by another route. No cloud records were supplied, so cloud activity is unknown.
>
> **Anchor.** A suspected DNS tunnel: many unique, encoded-looking subdomains under one parent. Legitimate software can do this too, so it is a hypothesis.
>
> **Priority.** Top. It may still be active, since the end of one burst does not show the program stopped.
>
> **First pivot.** Find the process making the queries. DNS identifies only the machine, so capture db-01's live processes and connections before any restart. Also search eBPF for *earlier* starts, because a long-running program may have begun hours before. In parallel, try to disprove the hypothesis: does a known product use that domain?

> [!question] Transfer: a bundle with no hosts  
> You receive only cloud management records, starting at 06:00:00. A suspect access key makes its first call at 06:00:03 and continues all morning. A colleague concludes, "The intrusion began at 06:00, and no data was taken because there are no object-read events." Correct both claims.

> [!check]- Answer & Why  
> **Start time.** 06:00 is the edge of your data, not the start of the intrusion. Activity three seconds into a window has very likely been going on earlier, though the bundle cannot show it. Request older records, including the key's creation.
>
> **Data taken.** Management-only records never include object reads, so their absence says nothing either way. Request data events if they were being collected, or other independent evidence. If none exists, report it as a gap: data access is **unknown**.
>
> The lesson carries over from hosts to the cloud: ask what the source could have recorded before reading meaning into silence.

### Retention Anchors

**Decision triggers**

- A new bundle means hash it, inventory it, check quality, then rank.
- An effect before its cause means suspect the clock first.
- A sudden zero or a quiet stretch means check for loss or renamed fields.
- A live credential or active transfer means tell the incident lead now.

**Invariants**

- Absence counts only where the source could have recorded the event and lost nothing.
- Agreement between two sources on the same clock does not check that clock.
- Priority follows ongoing harm, strength of evidence and reach, not timestamp order.

**Common error traps**

- Reading from the top and building a story around the first odd line.
- Treating a blocklist hit as more important than observed behaviour.
- Adding more logs before knowing the fields and coverage of the ones you have.
- Terminating a host while a stolen cloud credential remains usable.

**Next Steps:** in Rehearsal A (ch09.it02), you will take anchors like these and trace them backward to root cause and forward to impact on an unseen intrusion.
