## A Shared Schema for Unlike Records

### Advance Organizer

**Goal.** Turn host, cloud, DNS and flow records into rows of one shape, invent nothing, and trace every row back to its raw source.

**When this applies.** Use it when records from two or more sources must be sorted, counted or compared together.

**Refreshers**

- **One auditd event** is every line that shares the same timestamp and serial number.
- **Every cloud action is an API call**, recorded with who asked, what was asked and whether it failed.
- **A flow record** summarizes packets sent between two addresses and ports, without their content.
- **One clock** means converting every timestamp to UTC and remembering that clock skew can leave close events in uncertain order.

**The four raw records**

A: Linux audit log from the server `web-01` (four lines, one event).

```text
node=web-01 type=SYSCALL msg=audit(1797560047.312:88214): arch=c000003e syscall=59 success=yes exit=0 ppid=4121 pid=4188 auid=4294967295 uid=33 euid=33 ses=4294967295 comm="curl" exe="/usr/bin/curl" key="exec_log"
node=web-01 type=EXECVE msg=audit(1797560047.312:88214): argc=3 a0="curl" a1="-s" a2="http://169.254.169.254/latest/meta-data/iam/security-credentials/web-app-role"
node=web-01 type=CWD msg=audit(1797560047.312:88214): cwd="/var/www"
node=web-01 type=PATH msg=audit(1797560047.312:88214): item=0 name="/usr/bin/curl" nametype=NORMAL
```

B: DNS resolver log.

```json
{"query_timestamp":"2026-12-18T02:14:55Z","query_name":"cdn-sync.example.net.","query_type":"A","rcode":"NOERROR","answers":[{"Rdata":"198.51.100.77","Type":"A"}],"srcaddr":"10.0.1.25","srcport":"51514","srcids":{"instance":"i-0abc123def456"}}
```

C: Network flow log. The columns are version, account, interface, source address, destination address, source port, destination port, protocol, packets, bytes, start, end, action, log status.

```text
2 111122223333 eni-0a1b2c3d 10.0.1.25 198.51.100.77 49822 443 6 812 1048576 1797560100 1797560160 ACCEPT OK
```

D: Cloud API audit log. An **ARN** is the cloud's full name for an identity or resource.

```json
{"eventTime":"2026-12-18T02:16:41Z","eventSource":"sts.amazonaws.com","eventName":"AssumeRole","sourceIPAddress":"203.0.113.50","userIdentity":{"type":"AssumedRole","arn":"arn:aws:sts::111122223333:assumed-role/web-app-role/i-0abc123def456","accessKeyId":"ASIAEXAMPLEWEB000001"},"requestParameters":{"roleArn":"arn:aws:iam::111122223333:role/backup-reader","roleSessionName":"s1"},"responseElements":{"credentials":{"accessKeyId":"ASIAEXAMPLEBKP000002"}},"eventID":"7f3c2a10-5b1e-4c77-9d0e-2a4b6c8d0e1f"}
```

> [!question] Entry Prediction  
> All four records are loaded into one searchable log store. You search for the server's address, `10.0.1.25`. How many of the four events come back?

> [!check]- Answer & Why  
> **Two: B and C.** The audit event contains no address for the server itself. The cloud record shows `203.0.113.50`, an outside address using the server's role credentials.
>
> Searching the instance ID `i-0abc123def456` instead finds B and D, but misses A and C. No single string finds all four. One store puts records in the same **place**. It does not give them the same **meaning**.

---

### Conceptual Why + Worked Example

#### Why a shared shape

Each source answers similar questions under different names. The sender is `srcaddr` in one record, `userIdentity.arn` in another and `pid` in a third. You cannot group by "who did it" when no field means that.

A **common event schema** is one agreed list of fields that every record is translated into. A small function that does the translating for one source is called a **mapper**.

| Field | Question it answers | Rule |
| --- | --- | --- |
| `time_start`, `time_end` | When? | UTC. Equal for an instant. Keep the recorded precision. |
| `actor` | Which thing did it? | Only what the record identifies. |
| `action` | What was done? | A consistent name such as `dns.query`. |
| `target` | To which thing? | `null` (empty on purpose) if none is named. |
| `outcome` | What result was recorded? | State exactly what succeeded or failed. |
| `extra` | What else matters? | Source-specific details. |
| `provenance` | Where is the original? | Enough to find that exact record. |

An **entity** is a thing with its own identity that can act or be acted on, such as a process, a role session, a network endpoint (address plus port), a domain or a file. Write each one as a type plus the identifying values the record supplies.

A **provenance pointer** is the return address of a row: which preserved file, and which record inside it. The row is your translation. The raw record is what you check the translation against.

```mermaid
flowchart LR
    A["Audit log: 4 lines, 1 event"] --> MA["Audit mapper"]
    B["DNS log: 1 JSON line"] --> MB["DNS mapper"]
    C["Flow log: 1 text line"] --> MC["Flow mapper"]
    D["Cloud log: 1 JSON object"] --> MD["Cloud mapper"]
    MA --> T["Shared table of events"]
    MB --> T
    MC --> T
    MD --> T
    T -. "provenance pointer" .-> R["Preserved raw copies"]
```

#### Step 1: Rebuild events before mapping

Record A is four lines but **one** event. Group its lines by host, timestamp and serial number first. If you mapped line by line, one `curl` launch would be counted four times.

#### Step 2: Map the audit event

```json
{
  "time_start": "2026-12-18T02:14:07.312Z",
  "time_end":   "2026-12-18T02:14:07.312Z",
  "actor":  {"type": "process", "host": "web-01", "pid": 4188, "start_time": null,
             "uid": 33, "login_uid": null},
  "action": "process.exec",
  "target": {"type": "file", "host": "web-01", "path": "/usr/bin/curl"},
  "outcome": "success",
  "extra":  {"ppid": 4121, "cwd": "/var/www",
             "argv": ["curl", "-s", "http://169.254.169.254/latest/meta-data/iam/security-credentials/web-app-role"]},
  "provenance": {"file": "evidence/web-01/audit.log", "audit_id": "1797560047.312:88214"}
}
```

Three choices here prevent invented values:

- **`start_time` is `null`.** The timestamp says when `curl` was loaded by `execve`, not when process 4188 was created. A stable process key needs a real start time from another record.
- **`login_uid` is `null`.** The number `4294967295` is the audit system's marker for "no login ID set". It is not a user.
- **`outcome: success` means the program started.** It does not show that the web request returned credentials.

#### Step 3: Map the flow record

Read the comments line by line.

```python
from datetime import datetime, timezone

def utc(epoch_seconds):
    # Convert "seconds since 1970" into a readable UTC timestamp
    t = datetime.fromtimestamp(int(epoch_seconds), tz=timezone.utc)
    return t.strftime("%Y-%m-%dT%H:%M:%SZ")

def map_flow(line, file, line_no):
    f = line.split()                      # 14 values separated by spaces
    return {
        "time_start": utc(f[10]),         # a flow covers a window of time
        "time_end":   utc(f[11]),
        "actor":  {"type": "endpoint", "ip": f[3], "port": int(f[5])},
        "action": "network.sent",         # who SENT these bytes
        "target": {"type": "endpoint", "ip": f[4], "port": int(f[6])},
        "outcome": f[12],                 # allowed or rejected by network rules
        "extra": {"interface": f[2], "protocol": int(f[7]),
                  "packets": int(f[8]), "bytes": int(f[9])},
        "provenance": {"file": file, "line": line_no},
    }
```

The action is `network.sent`, **not** `network.connect`. This record shows one direction of traffic and does not say which side opened the connection. It also names no program or user, so neither appears in the row.

#### Step 4: Map DNS and cloud, then sort

For DNS, the actor is the querying endpoint and the target is the domain. The returned address goes in `extra`.

For the cloud call, the actor is the role session and the target is the requested role. Keep the source address and **both** access key IDs in `extra`: the one used and the one issued. The absence of an error code is how this log records a successful call.

| Row | Time (UTC, 2026-12-18) | Actor | Action | Target | Outcome | Provenance |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | 02:14:07.312 | process 4188 on `web-01` | `process.exec` | `/usr/bin/curl` | success | `audit.log`, ID `1797560047.312:88214` |
| R2 | 02:14:55 | `10.0.1.25:51514` | `dns.query` | `cdn-sync.example.net` | NOERROR | `resolver.jsonl`, line 5521 |
| R3 | 02:15:00 to 02:16:00 | `10.0.1.25:49822` | `network.sent` | `198.51.100.77:443` | ACCEPT | `flow.log`, line 902 |
| R4 | 02:16:41 | role session `web-app-role/i-0abc…` | `sts.AssumeRole` | role `backup-reader` | success | `trail-0215.json`, event `7f3c2a10…` |

The table gives an order, within the limits of each source's clock. It does **not** show that one row caused another. R2 and R3 are only 5 seconds apart on different recorders, so treat their order with care.

#### Step 5: Use the shape, then check it

Your earlier group-count-rank loop now works across all sources with one grouping key:

```python
counts = {}
for row in rows:                                  # rows from every mapper
    key = (row["actor"]["type"], row["action"])   # same fields for every source
    counts[key] = counts.get(key, 0) + 1
ranked = sorted(counts.items(), key=lambda item: item[1], reverse=True)
```

Finally, pick a row and follow it back. R3 points to line 902 of the preserved flow log. Open that line and confirm the addresses, ports, byte count and times. A row you cannot trace this way cannot be checked.

Adding more sources without mappers gives you more text to search, but no more events you can reliably count together.

---

### Faded Example

A fifth record arrives in `evidence/cloud/trail-0220.json`:

```json
{"eventTime":"2026-12-18T02:17:05Z","eventSource":"iam.amazonaws.com","eventName":"ListUsers","sourceIPAddress":"203.0.113.50","userIdentity":{"type":"AssumedRole","arn":"arn:aws:sts::111122223333:assumed-role/backup-reader/s1","accessKeyId":"ASIAEXAMPLEBKP000002"},"requestParameters":null,"errorCode":"AccessDenied","eventID":"b91e4d22-0c3a-4f8e-a1d7-5e6f7a8b9c0d"}
```

> [!question] Fill the blanks ① to ⑤
>
> 
>
```json
{
  "time_start": "2026-12-18T02:17:05Z",
  "time_end":   "2026-12-18T02:17:05Z",
  "actor":  ①,
  "action": ②,
  "target": ③,
  "outcome": ④,
  "extra":  {"source_ip": "203.0.113.50", "access_key_id": "ASIAEXAMPLEBKP000002"},
  "provenance": ⑤
}
```

> [!check]- Answer & Why
>
> 1. `{"type": "role_session", "arn": "arn:aws:sts::111122223333:assumed-role/backup-reader/s1"}`. The session is the identity that made the call. The source address describes where the request came from, so it stays in `extra`.
> 2. `"iam.ListUsers"`. Including the service keeps action names unambiguous.
> 3. `null`. The request names no particular object. Writing "all users" would add something the record does not say.
> 4. `"AccessDenied"`. A denied call is still an event and must stay in the table.
> 5. `{"file": "evidence/cloud/trail-0220.json", "event_id": "b91e4d22-0c3a-4f8e-a1d7-5e6f7a8b9c0d"}`. The ID picks out one record inside the file.
>
> The access key matches the one **issued** in record D. That is the issued-key linkage you already know, and it survives mapping only because both values were kept.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| An audit line was lost under load | The arguments or folder get guessed | Set the missing fields to `null` and mark the event incomplete |
| An audit value is hex-encoded | Searches miss the readable text | Decode it into the row; the pointer preserves the original |
| A flow line has status `NODATA` or `SKIPDATA` | `-` values crash the mapper or become false zeros | Handle these separately; `SKIPDATA` indicates records were skipped |
| A log file is rotated | "Line 902" now refers to something else | Point to a preserved copy and record its file hash |
| One DNS reply holds several addresses | Only the first is kept | Keep the whole list |
| Records arrive late | Arrival time is mistaken for event time | Sort by event time |
| A mapper rejects a format | Events silently vanish | Save rejects and count them |

For the last case, check the arithmetic for every source:

$$
\text{input events} = \text{rows written} + \text{events rejected}
$$

If 5,000 audit events go in and 4,940 rows come out, there must be 60 recorded rejects. Otherwise your mapper has created its own coverage gap. Count audit **events** here, not lines.

A shared schema also does not decide which actors are the same real thing. `10.0.1.25` and process 4188 are related to the same server, but records A and C do not show that `curl` sent those bytes. Connecting rows across sources needs further support and is the subject of the next unit.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Unassisted mapping  
> Line 903 of `evidence/vpc/flow.log` reads:
>
> 
>
```text
2 111122223333 eni-0a1b2c3d 198.51.100.77 10.0.1.25 443 49822 6 240 14600 1797560100 1797560160 ACCEPT OK
```
>
> Write the row. Then compare its byte count with line 902. Does this row show that the outside machine started the connection?

> [!check]- Answer & Why
>
> - **Time:** `2026-12-18T02:15:00Z` to `2026-12-18T02:16:00Z`
> - **Actor:** endpoint `198.51.100.77:443`
> - **Action:** `network.sent`
> - **Target:** endpoint `10.0.1.25:49822`
> - **Outcome:** `ACCEPT`
> - **Extra:** interface `eni-0a1b2c3d`, protocol 6, 240 packets, 14,600 bytes
> - **Provenance:** `evidence/vpc/flow.log`, line 903
>
> The server sent $1{,}048{,}576 / 14{,}600 \approx 71.8$ times as many bytes as it received in this window.
>
> **No**, the row does not show who started the connection. The "actor" here is the sender of these bytes. That the ports mirror line 902 indicates the two records are opposite directions of one conversation.

> [!question] Problem 2: A source you have not seen  
> Line 3307 of `evidence/db/db-audit.log` reads:
>
> 
>
```text
2026-12-18 10:19:30 +08:00 conn=771 user=report_svc client=10.0.1.25 stmt=SELECT table=payroll rows=48210 status=OK
```
>
> Map it. Name one claim that would be tempting but unsupported.

> [!check]- Answer & Why
>
> - **Time:** `2026-12-18T02:19:30Z` for start and end. Subtract the 8-hour offset.
> - **Actor:** database user `report_svc`
> - **Action:** `db.select`
> - **Target:** table `payroll`
> - **Outcome:** success (`OK`)
> - **Extra:** client address `10.0.1.25`, connection 771, 48,210 rows
> - **Provenance:** `evidence/db/db-audit.log`, line 3307
>
> Unsupported claims include "`curl` ran this query", "role `backup-reader` ran it" and "48,210 rows left the network". The line supports none of them. A shared address does not identify a program, and reading rows does not show where they went next.

> [!question] Problem 3: Review a colleague's row  
> For flow line 902, a colleague wrote:  
> `actor = user www-data running curl`, `action = stole data`, `target = cdn-sync.example.net`, with no provenance.  
> Find the four faults.

> [!check]- Answer & Why
>
> 1. **Actor:** the flow record names no user or program. Use `10.0.1.25:49822`.
> 2. **Action:** "stole" is a judgment. The record shows bytes sent.
> 3. **Target:** the flow record gives an address, not a domain. The DNS answer is in a separate row and should stay there until the connection between them is stated and checked.
> 4. **Provenance:** without `flow.log`, line 902, a reader cannot verify or correct the row.

---

### Retention Anchors

**Decision triggers**

- If you want to sort or count records from different sources together, map them to one schema first.
- If a source spreads one event over several lines, rebuild the event first.
- If you are about to fill a field from "what must have happened", write `null`.

**Invariants**

- Every value comes from the record or from documented collection details or format rules.
- Every row points to one identifiable raw event.
- Mapping leaves the raw copy unchanged.
- Every input event becomes a row or a counted reject.

**Common traps**

| Trap | Correction |
| --- | --- |
| "It's all in one store, so it's correlated" | Shared storage does not supply shared meaning |
| "The flow source is the connection starter" | It is the sender of the bytes in that record |
| "`success=yes` means the attacker got what they wanted" | It reports the result of that system call only |
| "Same table means same actor" | A shared shape makes rows comparable, not identical |
