## Joining Two Log Streams

### Advance Organizer

**Goal.** You will write a program that pairs records from two logs using a shared value and a time limit. Before running it, you will predict which rows **match**, which **multiply**, and which **drop out**.

**You already have:**

- **Read, parse, keep:** you can loop over a file, turn each JSON line into a dictionary, and keep the records that pass a filter.
- **Group, count, rank:** you can collect records under a grouping key in a table and sort the results.

**Use this procedure when** the answer to a question is split across two logs. One log says which program started. Another says which connection left the machine. Neither alone says *which program sent the data*.

A log line is a witness statement: one observer's account, stamped with that observer's clock. Pairing two records is **your claim** that two statements concern the same thing. This unit is about earning that claim.

> [!question] Entry Prediction  
> A small monitoring program on each machine writes two logs: process starts and outgoing connections. Here is one connection and two process starts. All times are UTC on the same day.
>
> 
>
```text
connection  14:02:07  host=web-01  pid=4120  sent 48200 bytes to 203.0.113.50 port 443
process A   14:02:06  host=web-01  pid=4177  program=backup
process B   14:01:40  host=web-01  pid=4120  program=python3
```
>
> Which process opened the connection? What rule did you use?

> [!check]- Answer & Why  
> **Process B, `python3`.** The connection record names process ID 4120, and B has that ID on the same host.
>
> A started only 1 second before the connection, and B started 27 seconds before. Choosing the nearest time blames the wrong program. A busy machine starts and connects many unrelated things every second, so **closeness in time alone does not show that two records are related**. You need a shared value first. Time then narrows the candidates.

---

### Conceptual Why + Worked Example

#### Three ideas

A **join** pairs records from two sets. It rests on three ideas.

| Idea | Meaning | Question it answers |
| --- | --- | --- |
| **Join key** | A value (or group of values) that must be equal in both records | *Could these be about the same thing?* |
| **Lookup index** | A dictionary from each key value to the list of records that have it | *Where are the candidates?* |
| **Time-bounded match** | A candidate counts only if the time gap is inside a stated limit | *Could they be about the same occasion?* |

**Why an index?** You could compare every connection with every process. With 10,000 of each, that is $10{,}000 \times 10{,}000 = 100{,}000{,}000$ comparisons. With an index, you read the process log once to file each record under its key. Then each connection looks only in its own drawer.

This is your grouping table from the last unit, with one change: each entry holds a **list of records** instead of a count.

#### The raw records

The `id` fields are labels added so we can talk about each line. The connections go to port 443, normally used for **TLS**, the encryption behind HTTPS. You cannot read the contents, only **metadata**: who, where, when, and how much. Traffic leaving your network is called **egress**.

`proc.jsonl` (process starts):

```json
{"id":"p1","ts":"2026-03-10T14:01:38Z","host":"web-01","pid":4102,"ppid":880,"program":"sh"}
{"id":"p2","ts":"2026-03-10T14:01:40Z","host":"web-01","pid":4120,"ppid":4102,"program":"python3"}
{"id":"p3","ts":"2026-03-10T14:02:06Z","host":"web-01","pid":4177,"ppid":950,"program":"backup"}
{"id":"p4","ts":"2026-03-10T14:02:08Z","host":"db-02","pid":4120,"ppid":1,"program":"updater"}
```

`conn.jsonl` (outgoing connections):

```json
{"id":"c1","ts":"2026-03-10T14:01:41Z","host":"web-01","pid":4120,"dst_ip":"203.0.113.50","bytes_out":900}
{"id":"c2","ts":"2026-03-10T14:02:07Z","host":"web-01","pid":4120,"dst_ip":"203.0.113.50","bytes_out":48200}
{"id":"c3","ts":"2026-03-10T14:02:09Z","host":"web-01","pid":4177,"dst_ip":"198.51.100.8","bytes_out":1200}
{"id":"c4","ts":"2026-03-10T14:02:10Z","host":"web-01","pid":611,"dst_ip":"198.51.100.23","bytes_out":300}
{"id":"c5","ts":"2026-03-10T14:09:00Z","host":"web-01","pid":4177,"dst_ip":"198.51.100.8","bytes_out":1100}
```

#### Choosing the key and the limit

**Key: `(host, pid)`.** A process ID is only meaningful on one machine. Both `web-01` and `db-02` have a process 4120, and they are different processes. So the key needs both parts.

**Time limit:** a process cannot open a connection before it starts, so the gap must not be negative. We also set an upper limit of 60 seconds, a teaching choice examined later:

$$
0 \le t_{\text{connection}} - t_{\text{process}} \le 60 \text{ seconds}
$$

The limit matters because a machine reuses process IDs. After one process exits, a later one can be given the same number.

#### The program

```python
import json
from datetime import datetime

WINDOW = 60  # upper time limit, in seconds

def seconds(ts):
    # Turn "2026-03-10T14:01:40Z" into a number, so times can be subtracted
    return datetime.fromisoformat(ts.replace("Z", "+00:00")).timestamp()

# Step 1: build the lookup index from the process log
index = {}
for line in open("proc.jsonl"):
    p = json.loads(line)
    key = (p["host"], p["pid"])     # a two-part key, written as a pair
    if key not in index:
        index[key] = []             # a LIST: a key may have several records
    index[key].append(p)            # add this record to the end of the list

# Step 2: take each connection and look in its drawer
for line in open("conn.jsonl"):
    c = json.loads(line)
    key = (c["host"], c["pid"])
    matched = False
    for p in index.get(key, []):    # empty list if the key is absent
        gap = seconds(c["ts"]) - seconds(p["ts"])
        if 0 <= gap <= WINDOW:      # Step 3: the time test
            matched = True
            print(c["id"], p["program"], int(gap))
    if not matched:                 # Step 4: keep the leftovers visible
        print(c["id"], "NO MATCH")
```

```mermaid
flowchart TD
    P["Process log"] -->|"file each record under (host, pid)"| I[("Lookup index")]
    C["Next connection record"] --> L["Fetch the list for its (host, pid)"]
    I --> L
    L --> T{"For each candidate: is the gap from 0 to 60 s?"}
    T -->|"yes"| O["Print one row per passing candidate"]
    T -->|"none passed, or list empty"| N["Print NO MATCH"]
```

#### The trace

| Connection | Candidates under its key | Gap (s) | Output |
| --- | --- | --- | --- |
| c1 | p2 | 1 | `c1 python3 1` |
| c2 | p2 | 27 | `c2 python3 27` |
| c3 | p3 | 3 | `c3 backup 3` |
| c4 | none | (none) | `c4 NO MATCH` |
| c5 | p3 | 414 | `c5 NO MATCH` |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 350" role="img" aria-label="Timeline of join keys and 60 second time limits (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Join keys and 60 second time limits (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="350" fill="`#ffffff`" />  
<text x="10" y="22" font-size="14" font-weight="bold" fill="`#111111`">Same row = same key. Shaded bar = time limit. (svg_diagram)</text>  
<g font-size="12" fill="`#111111`">  
<text x="10" y="64">(web-01, 4102)</text>  
<text x="10" y="114">(web-01, 4120)</text>  
<text x="10" y="164">(web-01, 4177)</text>  
<text x="10" y="214">(db-02, 4120)</text>  
<text x="10" y="264">(web-01, 611)</text>  
</g>  
<g stroke="`#bbbbbb`" stroke-width="1">  
<line x1="150" y1="60" x2="690" y2="60" />  
<line x1="150" y1="110" x2="690" y2="110" />  
<line x1="150" y1="160" x2="690" y2="160" />  
<line x1="150" y1="210" x2="690" y2="210" />  
<line x1="150" y1="260" x2="690" y2="260" />  
</g>  
<g fill="`#9ec5fe`" fill-opacity="0.6">  
<rect x="190" y="49" width="300" height="22" />  
<rect x="200" y="99" width="300" height="22" />  
<rect x="330" y="149" width="300" height="22" />  
<rect x="340" y="199" width="300" height="22" />  
</g>  
<g stroke="`#0b3d91`" stroke-width="3">  
<line x1="190" y1="46" x2="190" y2="74" />  
<line x1="200" y1="96" x2="200" y2="124" />  
<line x1="330" y1="146" x2="330" y2="174" />  
<line x1="340" y1="196" x2="340" y2="224" />  
</g>  
<g fill="`#b02a37`">  
<circle cx="205" cy="110" r="5" />  
<circle cx="335" cy="110" r="5" />  
<circle cx="345" cy="160" r="5" />  
<circle cx="350" cy="260" r="5" />  
<circle cx="678" cy="160" r="5" />  
</g>  
<g font-size="11" fill="`#111111`">  
<text x="186" y="44">p1 sh</text>  
<text x="196" y="94">p2 python3</text>  
<text x="326" y="144">p3 backup</text>  
<text x="336" y="194">p4 updater</text>  
<text x="200" y="136">c1</text>  
<text x="330" y="136">c2</text>  
<text x="343" y="186">c3</text>  
<text x="345" y="280">c4</text>  
<text x="650" y="164">//</text>  
<text x="672" y="186" text-anchor="middle">c5 14:09:00</text>  
</g>  
<line x1="150" y1="295" x2="650" y2="295" stroke="`#111111`" />  
<g stroke="`#111111`">  
<line x1="150" y1="295" x2="150" y2="300" />  
<line x1="250" y1="295" x2="250" y2="300" />  
<line x1="350" y1="295" x2="350" y2="300" />  
<line x1="450" y1="295" x2="450" y2="300" />  
<line x1="550" y1="295" x2="550" y2="300" />  
<line x1="650" y1="295" x2="650" y2="300" />  
</g>  
<g font-size="11" fill="`#111111`" text-anchor="middle">  
<text x="150" y="313">14:01:30</text>  
<text x="250" y="313">14:01:50</text>  
<text x="350" y="313">14:02:10</text>  
<text x="450" y="313">14:02:30</text>  
<text x="550" y="313">14:02:50</text>  
<text x="650" y="313">14:03:10</text>  
</g>  
<line x1="180" y1="328" x2="180" y2="344" stroke="`#0b3d91`" stroke-width="3" />  
<text x="190" y="340" font-size="11" fill="`#111111`">process start</text>  
<circle cx="320" cy="336" r="5" fill="`#b02a37`" />  
<text x="330" y="340" font-size="11" fill="`#111111`">connection</text>  
<rect x="440" y="329" width="30" height="14" fill="`#9ec5fe`" fill-opacity="0.6" />  
<text x="478" y="340" font-size="11" fill="`#111111`">60 s after start</text>  
</svg>

#### Read the result from both sides

A join does **not** return exactly one match per input row.

| Candidates passing both tests | What happens to the record | Here |
| --- | --- | --- |
| 0 | `NO MATCH`, or it vanishes if you delete the last two lines of the program | c4, c5 |
| 1 | One output row | c1, c2, c3 |
| 2 or more | It **multiplies** into several rows | Coming next |

Seen from the process side, p2 appears in **two** rows, while p1 and p4 appear in **none**. They dropped out silently because we only print leftovers for connections.

The same index also answers "who started `python3`?" Look up `("web-01", 4102)`, using p2's `ppid`, and you find `sh`, started 2 seconds earlier.

---

### Faded Example

Now join a different pair of logs. **DNS** is the system that turns a name such as `files.example.org` into an IP address. A DNS log records who asked for a name and what address came back. A **flow log**, recorded on the network, shows who connected where. It has no process IDs.

The question is: *what name was probably behind each connection?* Machine `web-01` has the address `10.0.4.17`.

`dns.jsonl`:

```json
{"id":"d1","ts":"2026-03-10T14:01:20Z","src_ip":"10.0.4.17","query":"cdn.example.net","answer":"198.51.100.8"}
{"id":"d2","ts":"2026-03-10T14:01:40Z","src_ip":"10.0.4.17","query":"files.example.org","answer":"203.0.113.50"}
{"id":"d3","ts":"2026-03-10T14:02:00Z","src_ip":"10.0.4.17","query":"img.example.com","answer":"198.51.100.8"}
{"id":"d4","ts":"2026-03-10T14:02:06Z","src_ip":"10.0.4.99","query":"news.example.com","answer":"203.0.113.50"}
```

`flow.jsonl` (excerpt starting at 14:02:00):

```json
{"id":"f1","ts":"2026-03-10T14:02:07Z","src_ip":"10.0.4.17","dst_ip":"203.0.113.50","bytes_out":48200}
{"id":"f2","ts":"2026-03-10T14:02:09Z","src_ip":"10.0.4.17","dst_ip":"198.51.100.8","bytes_out":1200}
{"id":"f3","ts":"2026-03-10T14:02:10Z","src_ip":"10.0.4.17","dst_ip":"198.51.100.23","bytes_out":300}
```

The limit: the lookup comes first, at most 300 seconds before the connection. The `seconds` function and imports are unchanged.

```python
index = {}
for line in open("dns.jsonl"):
    d = json.loads(line)
    key = ( ______ , ______ )        # Blank A
    if key not in index:
        index[key] = []
    index[key].append(d)

for line in open("flow.jsonl"):
    flow = json.loads(line)
    key = ( ______ , ______ )        # Blank B
    matched = False
    for d in index.get(key, []):
        gap = seconds(flow["ts"]) - seconds(d["ts"])
        if ______ :                  # Blank C
            matched = True
            print(flow["id"], d["query"], int(gap))
    if not matched:
        print(flow["id"], "NO MATCH")
```

> [!question] Step 1: Fill Blanks A, B, and C  
> The two logs use different field names. Which values must be equal?

> [!check]- Answer & Why
>
> - **A:** `(d["src_ip"], d["answer"])`
> - **B:** `(flow["src_ip"], flow["dst_ip"])`
> - **C:** `0 <= gap <= 300`
>
> A key matches on **values in the same order**, not on field names. The DNS `answer` plays the role of the flow's `dst_ip`. Including `src_ip` stops one machine's lookup from explaining another machine's connection. Excluding negative gaps stops a later lookup from explaining an earlier connection.

> [!question] Step 2: Predict every output line  
> Write them in order before opening the answer. How many lines come from 3 flow records?

> [!check]- Answer & Why  
> **Four lines:**
>
> 
>
```text
f1 files.example.org 27
f2 cdn.example.net 49
f2 img.example.com 9
f3 NO MATCH
```
>
> - **f1 matches once.** d4 returned the same address only 1 second earlier, but it came from `10.0.4.99`, so its key differs.
> - **f2 multiplies.** Two names led to one address, which is common when one server hosts many sites. Both pairs satisfy your rules. The join cannot say which name was used. You would need another field to break the tie.
> - **f3 has no match.** The program may have used the address directly, or looked the name up before this log begins. The join cannot say which.
>
> **What the two joins give together:** f1 and c2 agree on machine, destination, time, and size. So a short timeline emerges: `sh` started `python3`, which sent 48,200 bytes to `203.0.113.50`, an address `web-01` had obtained by looking up `files.example.org`. This is a lead worth investigating. It does not yet show that anything was stolen or how the intruder got in.

---

### Boundary Conditions & Failure Modes

#### The key silently fails to line up

If one log stores `"pid": "4120"` (text) and the other `"pid": 4120` (number), Python treats them as different keys. So do `web-01` and `web-01.example.com`. You get **zero matches and no error message**.

Adding more logs does not help until their fields share a format. Count your `NO MATCH` rows every time. If nearly everything is unmatched, check the key before concluding that nothing happened.

#### The time limit changes the answer

Same data as the worked example, with only `WINDOW` changed:

| Upper limit | Connections matched (of 5) | Effect |
| --- | --- | --- |
| 1 s | 1 | Loses c2 and c3 |
| 60 s | 3 | Loses c5 |
| 600 s | 4 | Recovers c5, but admits more chances of a reused ID |

c5 may well belong to p3, because a long-running process can connect minutes after starting. **Dropped does not mean unrelated.** Choose the limit from how the thing being logged behaves, and write down why. c4 stays unmatched at every limit because its key is not in the index.

When two logs come from **different clocks**, a real pair can show a gap such as $-2$ seconds. You may allow a small negative tolerance, but do it deliberately and only as large as the clock difference justifies.

#### The key is shared or reused

- **Process IDs** are reused over time.
- **IP addresses** are often lent to one machine, then later to another.
- **Gateways** can make many machines appear as one outside address.

#### Multiplied rows inflate totals

If you sum `bytes_out` over the DNS join, f2's 1,200 bytes count twice: 50,900 instead of the true 49,700. Before grouping and summing joined rows, check whether any `id` appears more than once.

#### A match is not a verdict

A joined row says two records satisfy your rules. It is a lead to check, and not by itself grounds to shut a machine down.

When records arrive continuously instead of from files, the time limit also tells you how long an entry must stay in the index. Records that arrive late need extra allowance.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Write it from a blank file, then predict  
> Join each connection to process starts on the same host and process ID. A connection may follow the start by 0 to 120 seconds, both ends included. Keep unmatched connections visible. Print the connection `id`, program, and gap.
>
> 
>
```json
{"id":"p1","ts":"2026-03-11T02:15:00Z","host":"app-03","pid":7001,"program":"sh"}
{"id":"p2","ts":"2026-03-11T02:15:30Z","host":"app-03","pid":7002,"program":"archive"}
{"id":"p3","ts":"2026-03-11T02:17:00Z","host":"app-03","pid":7002,"program":"curl"}
{"id":"p4","ts":"2026-03-11T02:18:10Z","host":"app-04","pid":7001,"program":"sh"}
```
>
> 
>
```json
{"id":"c1","ts":"2026-03-11T02:15:00Z","host":"app-03","pid":7001}
{"id":"c2","ts":"2026-03-11T02:16:59Z","host":"app-03","pid":7002}
{"id":"c3","ts":"2026-03-11T02:17:20Z","host":"app-03","pid":7002}
{"id":"c4","ts":"2026-03-11T02:18:11Z","host":"app-03","pid":9000}
```
>
> (`curl` is a command-line program that transfers data over a network.) Which rows match, multiply, or drop out?

> [!check]- Answer & Why
>
> 
>
```python
import json
from datetime import datetime

def seconds(ts):
    return datetime.fromisoformat(ts.replace("Z", "+00:00")).timestamp()

index = {}
for line in open("proc.jsonl"):
    p = json.loads(line)
    key = (p["host"], p["pid"])
    if key not in index:
        index[key] = []
    index[key].append(p)

for line in open("conn.jsonl"):
    c = json.loads(line)
    matched = False
    for p in index.get((c["host"], c["pid"]), []):
        gap = seconds(c["ts"]) - seconds(p["ts"])
        if 0 <= gap <= 120:
            matched = True
            print(c["id"], p["program"], int(gap))
    if not matched:
        print(c["id"], "NO MATCH")
```
>
> Output:
>
> 
>
```text
c1 sh 0
c2 archive 89
c3 archive 110
c3 curl 20
c4 NO MATCH
```
>
> - **c1** counts because a gap of exactly 0 is included.
> - **c2** rejects `curl`, which started 1 second *after* the connection.
> - **c3 multiplies** because process ID 7002 was reused and both starts fall inside the limit. One ID belongs to only one running process at a time, so the most recent start (`curl`) is the better candidate, assuming no start records are missing.
> - **c4 drops to no match.** p4 is 1 second away, but it has a different host and process ID.
> - **p4** appears in no row.

> [!question] Problem 2: A new setting  
> In a cloud account, a principal can call **AssumeRole** to receive a temporary credential for a *role*, which is a named set of permissions. The audit log records that request and the ID of the key issued. It also records each later request to the cloud service and the ID of the key used. Field names are simplified here.
>
> Role requests:
>
> 
>
```json
{"id":"r1","ts":"2026-03-11T03:00:00Z","who":"ci-runner","role":"deploy","issued_key":"ASIA-EX-1"}
{"id":"r2","ts":"2026-03-11T03:00:02Z","who":"alice","role":"readonly","issued_key":"ASIA-EX-2"}
```
>
> Later requests:
>
> 
>
```json
{"id":"k1","ts":"2026-03-11T03:00:01Z","used_key":"AKIA-EX-9","action":"DescribeInstances"}
{"id":"k2","ts":"2026-03-11T03:00:03Z","used_key":"ASIA-EX-1","action":"ListBuckets"}
{"id":"k3","ts":"2026-03-11T03:05:00Z","used_key":"ASIA-EX-1","action":"GetObject"}
```
>
> The temporary credentials here last one hour. State the join key and time limit, predict the result for each later request, and say what the result does **not** prove.

> [!check]- Answer & Why  
> **Key:** `issued_key` in one log equals `used_key` in the other. **Time limit:** $0 \le t_{\text{use}} - t_{\text{issue}} \le 3600$ seconds, taken from how long the credential lasts. One hour is the usual default, but it can be set longer, so use the recorded expiry when you have it.
>
| Request | Result | Reason |
| --- | --- | --- |
| k1 | No match | Its key was not issued by either role request shown. It is a long-term key |
| k2 | r1, `ci-runner`, 3 s | Same key. r2 is closer in time (1 s) but has a different key |
| k3 | r1, `ci-runner`, 300 s | Same key, still within one hour |
>
> r1 appears in two rows, and r2 in none.
>
> **What it does not prove:** that `ci-runner` itself made k2 and k3. It shows they used the credential *issued to* `ci-runner`'s request. Anyone who copied that credential could use it. k1 is not cleared by having no match; it needs a different question, namely who holds that long-term key.

---

### Retention Anchors

**Decision triggers**

- The answer is split across two logs → join them.
- Before coding → name the key, the time direction, and the limit.
- Many unmatched rows → check field formats, clocks, the limit, and whether the logs cover the same period.

**Invariants**

- **Key first, time second.** Nearness in time alone links nothing.
- Each record can produce **zero, one, or many** matches.
- The index holds a **list** under each key.

**Error traps**

| Trap | Fix |
| --- | --- |
| Keeping one record per key (`index[key] = p`), so later records overwrite earlier ones | Append to a list |
| Using a process ID without the host | Use `(host, pid)` |
| Accepting negative gaps by accident (for example, by ignoring the sign) | Subtract in a fixed order and test both ends |
| Unmatched rows vanishing unnoticed | Print or count them |
| Summing after rows multiply | Check for repeated `id` values first |

**One sentence to keep:** A join reports which records satisfy *your* rules, so you must be able to defend the rules.
