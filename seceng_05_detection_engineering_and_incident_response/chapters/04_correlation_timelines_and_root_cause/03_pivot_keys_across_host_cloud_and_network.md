## Pivot Keys Across Host, Cloud, and Network

### Advance Organizer

**Goal.** Chain a process to its connection, DNS lookup, network flow, and later cloud API calls, and state how trustworthy each hop is.

**Prerequisites**

- **Shared schema (ch04.it02):** every record is mapped to actor, action, target, and time, with a pointer back to the raw record.
- **Instance credentials (ch02.it05):** a virtual machine obtains temporary cloud credentials for its role from the instance metadata service.
- **DNS query logs (ch03.it01):** the resolver records which name was asked, by which address, and what answer came back.
- **Joining streams (ch00.it07):** build a lookup index on a join key, then accept only matches within a time bound.

**When to use this.** You have one suspicious record and need to know which records in *other* log sources belong to the same activity.

**Terms used below**

| Term | Meaning |
| --- | --- |
| Hop | One step from a record to a related record |
| Ephemeral port | Temporary source port the operating system picks for an outgoing connection |
| Network interface | Virtual network card, the point where cloud flow records are captured |
| NAT gateway | Network Address Translation device that lets many private machines share one public address |
| STS | Security Token Service, the AWS service that issues temporary credentials |

> [!question] Entry Prediction  
> Host `app-01` runs a suspicious `python3` at 18:14:03. The cloud audit log shows two `AssumeRole` calls at 18:14:04, both from public address `203.0.113.10`. A third call arrives 17 minutes later from `192.0.2.200`.
>
> Which calls can you attribute to the activity on `app-01`, using the addresses alone?

> [!check]- Answer & Why  
> **None of them.** A shared source address may belong to many machines, so the two matching calls can come from different hosts. A different address does not clear the third call, because a credential can be copied and used from anywhere. The worked example shows both cases: one of the matching calls is innocent, and the non-matching call belongs to the intrusion.

---

### Conceptual Why + Worked Example

#### The raw records

All addresses, account numbers, and key IDs are fabricated. Times are UTC on 2026-12-24 unless shown otherwise, already normalized. The `id` field is the provenance pointer. `key` is the stable process key, written `PID@start-time`.

**Host (eBPF kernel hook)**

```json
{"id":"E0","host":"app-01","type":"exec","key":"812@12-20T02:00:11.500","exe":"/usr/bin/node","uid":1001,"auid":4294967295}
{"id":"E1","host":"app-01","type":"exec","ts":"18:14:02.104","key":"4410@18:14:02.090","parent_key":"812@12-20T02:00:11.500","exe":"/usr/bin/dash","argv":["sh","-c","python3 /tmp/.u.py; rm -f /tmp/.u.py"],"auid":4294967295}
{"id":"E2","host":"app-01","type":"exec","ts":"18:14:02.131","key":"4417@18:14:02.118","parent_key":"4410@18:14:02.090","exe":"/usr/bin/python3.12","argv":["python3","/tmp/.u.py"],"auid":4294967295}
{"id":"C1","host":"app-01","type":"connect","ts":"18:14:02.902","key":"4417@18:14:02.118","src":"10.0.1.25:51514","dst":"169.254.169.254:80"}
{"id":"C2","host":"app-01","type":"connect","ts":"18:14:03.447","key":"4417@18:14:02.118","src":"10.0.1.25:48822","dst":"198.51.100.40:443"}
```

**DNS resolver and network flows**

```json
{"id":"D1","ts":"18:14:03","srcaddr":"10.0.1.25","instance":"i-0a1b2c3d4e5f67890","query":"sts.ap-southeast-1.amazonaws.com.","type":"A","rcode":"NOERROR","answer":["198.51.100.40"]}
{"id":"F1","seen_at":"app-01 interface","src":"10.0.1.25:48822","dst":"198.51.100.40:443","bytes":5120,"start":"18:14:03","end":"18:14:41"}
{"id":"F2","seen_at":"app-02 interface","src":"10.0.1.31:50210","dst":"198.51.100.40:443","bytes":5088,"start":"18:14:03","end":"18:14:40"}
{"id":"F3","seen_at":"NAT, outbound side","src":"10.0.0.10:33190","dst":"198.51.100.40:443","bytes":5120,"start":"18:14:03","end":"18:14:41"}
{"id":"F4","seen_at":"NAT, outbound side","src":"10.0.0.10:61002","dst":"198.51.100.40:443","bytes":5088,"start":"18:14:03","end":"18:14:40"}
```

**Cloud API audit log (trimmed)**

```json
{"id":"A1","eventTime":"18:14:04","eventName":"AssumeRole","sourceIPAddress":"203.0.113.10","caller":"assumed-role/web-app-role/i-0a1b2c3d4e5f67890","accessKeyId":"ASIAEXAMPLEINSTANCE1","target":"role/backup-reader","roleSessionName":"sync","issuedKeyId":"ASIAEXAMPLECHAINED2"}
{"id":"A3","eventTime":"18:14:04","eventName":"AssumeRole","sourceIPAddress":"203.0.113.10","caller":"assumed-role/web-app-role/i-0f9e8d7c6b5a43210","accessKeyId":"ASIAEXAMPLEINSTANCE9","target":"role/backup-reader","roleSessionName":"nightly-backup","issuedKeyId":"ASIAEXAMPLECHAINED7"}
{"id":"A2","eventTime":"18:31:47","eventName":"GetSecretValue","sourceIPAddress":"192.0.2.200","caller":"assumed-role/backup-reader/sync","accessKeyId":"ASIAEXAMPLECHAINED2","secretId":"prod/db"}
```

#### Hop 1: process to parent (the reference for "strong")

A **pivot key** is a value in one record that you use to look up related records. It is a join key used to travel: the key type can change at every hop.

E2's `parent_key` matches E1's `key`, and E1's `parent_key` matches E0. The ancestry walk yields `node → sh → python3`, a web server launching a shell, which is anomalous lineage.

This is a **strong link**: the kernel assigned the identifier, and only one process on this host has that PID and start time. A **weak link** shares a value that unrelated events could also carry. Test every hop with three questions:

1. **Who chose the value?** A system that issues it, or a program or person that can set it?
2. **How many events could carry it in this window?** One, or many?
3. **What could rewrite or share it between the two observation points?**

Note the trap in E0 to E2: `auid=4294967295` means no login ID was set, which is normal for services. Every such service shares it, so it is useless as a pivot.

#### Hop 2: process to connection

A **process-to-connection event** is a single record naming both the process and the connection it opened. It is the bridge from host telemetry to network telemetry.

C1 shows PID 4417 contacting the instance metadata service, which hands out credentials. C2 shows the same process connecting to `198.51.100.40:443` from source port 48822. Both are **strong**, because the kernel observed process and socket together.

What your sensor captures decides which later hops are possible. Here is `auditd` recording the C2 moment:

```plaintext
type=SYSCALL msg=audit(1798136043.447:9121): arch=c000003e syscall=42 success=no exit=-115 ppid=4410 pid=4417 auid=4294967295 uid=1001 comm="python3" exe="/usr/bin/python3.12" key="net-connect"
type=SOCKADDR msg=audit(1798136043.447:9121): saddr=020001BBC63364280000000000000000
```

| `saddr` bytes | Meaning |
| --- | --- |
| `0200` | IPv4 address family |
| `01BB` | Port 443 |
| `C6 33 64 28` | 198.51.100.40 |

This record has the **destination only**, with no source port. `exit=-115` means "connection in progress", which is normal for non-blocking sockets, so filtering on `success=yes` would discard it.

#### Hop 3: connection to DNS lookup

D1 comes from `app-01`'s address, and its answer contains C2's destination. The name tells you what the address was being used for.

This link is **weak**. The resolver saw a machine, not a process. Any program on `app-01` could have asked. D1 also has whole-second precision, so its order relative to C2 (at .447 of that second) is inside the ordering uncertainty window.

#### Hop 4: connection to flow, then across the NAT

C2 and F1 share protocol (TCP), both addresses, and both ports, within an overlapping time window. That five-tuple match is **strong**. The window matters because ephemeral ports are reused over time.

Then the traffic crosses the NAT gateway. **Address translation ambiguity** means a device rewrites addresses or ports, so one connection looks different on each side and many internal sources look alike from outside.

F3 and F4 are the outbound side. Neither has a field naming the original host. Matching F1 to F3 on byte count (5,120) is suggestive but **weak**, since identical API clients send near-identical volumes.

#### Hop 5: connection to API call

The encrypted payload hides the request, and the audit record has `sourceIPAddress` but **no source port and no process ID**. No single field joins C2 to A1.

| Clue | What it narrows | Why it is not enough |
| --- | --- | --- |
| `203.0.113.10` | Traffic leaving this NAT | A1 and A3 both carry it |
| Caller session `i-0a1b…` | Credential issued to `app-01` | Every process on `app-01` can use it, including `node` |
| STS event, STS name in D1 | Connections to STS | D1 is itself a weak link |
| Time within about 1 s | Recent connections | Proximity is not identity |

Together these leave one recorded candidate, C2. The hop is still **weak**: it is an inference, not an observation. It assumes no unrecorded connection from `app-01` and no use of this credential elsewhere.

To put a number on address-only joining: if 40 API events in your window share the NAT address and 1 belongs to the intruder, treating all matches as the intruder's gives precision $1/40 = 2.5\%$. With $k$ equally plausible candidates, a blind pick is right with probability $1/k$.

#### Hop 6: API call to later API call

A1 issued `ASIAEXAMPLECHAINED2`, and A2 authenticated with it. This issued-key linkage is **strong**, despite the 17-minute gap and the different address.

It also separates the look-alike: A3 issued `…CHAINED7`, so A2 does not descend from A3. It proves A2 used the credential that A1 created. It does not prove who held it.

#### The finished chain

Solid arrows are strong links. Dashed arrows are weak.

```mermaid
flowchart TD
    E0["E0: node web server"] -->|"process key"| E1["E1: sh"]
    E1 -->|"process key"| E2["E2: python3"]
    E2 -->|"process key"| C2["C2: connect to port 443"]
    D1["D1: DNS lookup for STS"] -.->|"host, answer IP, time"| C2
    C2 -->|"five-tuple and window"| F1["F1: flow at app-01"]
    F1 -.->|"NAT hides origin"| F3["F3: flow leaving NAT"]
    C2 -.->|"instance, service, time"| A1["A1: AssumeRole"]
    A1 -->|"issued key ID"| A2["A2: GetSecretValue"]
```

**Rule for the conclusion:** a claim is only as strong as the weakest hop it depends on.

- **Supported strongly:** A2 used a credential issued by a call made with `app-01`'s role credential.
- **Supported weakly:** `python3` (PID 4417) made that call.

#### The same logic in code

```python
from datetime import timedelta

def next_api_calls(call, events_by_key):
    """STRONG pivot: follow the key that this call issued."""
    # Only credential-issuing calls have issuedKeyId.
    return events_by_key.get(call.get("issuedKeyId"), [])

def candidate_connects(call, connects, host_of_instance, service_ips):
    """WEAK pivot: return every possible caller, not just the nearest."""
    host = host_of_instance[call["instance_id"]]    # from the role session name
    earliest = call["time"] - timedelta(seconds=5)  # a chosen tolerance
    latest = call["time"] + timedelta(seconds=1)    # API time is whole seconds
    return [c for c in connects
            if c["host"] == host
            and c["dst_ip"] in service_ips          # taken from DNS answers
            and earliest <= c["time"] < latest]
```

The second function returns a list on purpose, so ambiguity stays visible. In a live pipeline, records arrive at different delays: match on event time, and keep host records long enough for late cloud records to arrive.

---

### Faded Example

Host `10.0.1.40` produces these records. Hop 1 is done for you.

```plaintext
P1  type=SYSCALL msg=audit(1798102931.200:4410): syscall=42 pid=7731 comm="curl" exe="/usr/bin/curl"
    type=SOCKADDR msg=audit(1798102931.200:4410): saddr=020001BBCB00714D0000000000000000
Q1  09:02:10  srcaddr=10.0.1.40  query=files.example.net.  answer=203.0.113.77
X   10.0.1.40:40110 -> 203.0.113.77:443  bytes=4200      start=09:02:11
Y   10.0.1.40:40996 -> 203.0.113.77:443  bytes=48000000  start=09:02:13
```

| Hop | Pivot key | Strength | Reason |
| --- | --- | --- | --- |
| SYSCALL → SOCKADDR | Shared serial `4410` | Strong | The kernel emitted both for one event |
| P1 → destination | **(a)** ? | n/a | Decode `saddr` |
| Q1 → P1 | **(b)** ? | **(c)** ? | ? |
| P1 → X or Y | **(d)** ? | **(e)** ? | ? |

> [!question] Fill blanks (a) to (e)  
> Then answer: **(f)** Can you report that `curl` uploaded 48 MB? **(g)** What single change in collection would fix this?

> [!check]- Answer & Why
>
> - **(a)** `01BB` is port 443, and `CB 00 71 4D` is `203.0.113.77`.
> - **(b)** Host address, answer IP, and time.
> - **(c)** **Weak.** The DNS record names no process.
> - **(d)** Host, destination address and port, and time. There is no source port in P1.
> - **(e)** **Weak.** Two flows match the destination. Flow `start` times describe capture windows, so picking the closer one is a guess.
> - **(f)** No. You can report that the host sent 48,000,000 bytes to that address in flow Y. Attributing Y to `curl` is unsupported.
> - **(g)** Collect process-to-connection events that include the source port, for example through an eBPF kernel hook. The source port then completes the five-tuple and makes the flow hop strong. It cannot repair records already collected.

---

### Boundary Conditions & Failure Modes

| Condition | What breaks | What to do |
| --- | --- | --- |
| NAT, proxy, or load balancer | One address stands for many sources | Find a record taken before translation, or label the hop weak |
| Connection reuse | One connection carries many API calls, possibly long after `connect` | Do not require a new connect event near each call |
| DNS caching | A local or resolver cache answers without a new log entry | Treat a missing lookup as unknown, not as "no lookup happened" |
| Encrypted DNS to an outside resolver | Your resolver never sees the name | Use connection and TLS metadata, including SNI if visible |
| PID reuse | Two processes share a number | Always pivot on PID plus start time, scoped to one host |
| Event loss or sensor gap | The "only candidate" may not be the real one | State what was not collected |
| Shared instance credential | Key identifies the instance's role session, not a process | Keep the instance claim and process claim separate |
| Private cloud endpoint (a service entry point inside your network) | `sourceIPAddress` is a private address | It narrows the host, but addresses get reassigned and there is still no port |
| Service acting on your behalf | `sourceIPAddress` may be a service name | Pivot on identity fields instead |
| Clock skew and coarse timestamps | Apparent order can be wrong | Apply an ordering uncertainty window |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: chain it and rate it
>
> 
>
```plaintext
N1  build-01 exec     key=2209@03:40:01.010  exe=/usr/bin/python3.12  argv=[python3, t.py]
N2  build-01 connect  03:40:01.300  key=2209@03:40:01.010  10.0.2.8:55100 -> 198.51.100.88:443
N3  DNS               03:40:01      srcaddr=10.0.2.8  iam.amazonaws.com. -> 198.51.100.88
B1  03:40:02  CreateAccessKey    ip=203.0.113.10  caller=assumed-role/ci-role/i-0build
              callerKey=ASIAEXAMPLEBUILD3  issuedKeyId=AKIAEXAMPLENEWKEY4
B2  11:05:19  ListBuckets        ip=192.0.2.61    user=ci-deploy  key=AKIAEXAMPLENEWKEY4
B3  11:06:02  DescribeInstances  ip=192.0.2.61    user=auditor    key=AKIAEXAMPLEAUDITOR9
```
>
> `build-01` is instance `i-0build` and leaves through the NAT at `203.0.113.10`.
>
> 1. Give the pivot key and strength for each hop from N1 to B2.
> 2. Does B3 belong to the chain?
> 3. Write the strongest defensible one-sentence conclusion.

> [!check]- Answer & Why  
> **1.**
>
| Hop | Pivot key | Strength | Why |
| --- | --- | --- | --- |
| N1 → N2 | Process key | Strong | Kernel-assigned and unique on the host |
| N3 → N2 | Host, answer IP, time | Weak | No process in the DNS record |
| N2 → B1 | Instance session, NAT address, service, time | Weak | No shared connection or process identifier |
| B1 → B2 | Issued key ID | Strong | B2 authenticated with the key B1 created |
>
> **2.** Not on this evidence. B3 shares only an address and near timing with B2, and uses a different credential with no issuance link to the chain. The address could be a shared proxy or VPN exit. Keep B3 as a lead and check where `AKIAEXAMPLEAUDITOR9` is normally used. Do not merge it, and do not dismiss it.
>
> **3.** "A long-term key created through `build-01`'s role session was used from `192.0.2.61`; `python3` (PID 2209) is the likely, but not directly observed, creator."
>
> The new long-term key is cloud-side persistence: it can outlive the temporary credential that created it.

> [!question] Transfer: translation on the way in  
> A web app logs a malicious request with source address `10.0.0.50`, which is your load balancer. The load balancer log holds the client address and port, the chosen server, and a request ID that the load balancer generated and forwarded in a header. The app also logs the `X-Forwarded-For` header, a list of client addresses that the load balancer appends to but whose earlier entries the client can supply.
>
> Which pivot do you use, and what does a match on client address across two requests prove?

> [!check]- Answer & Why  
> **Use the request ID**, provided both sides logged it and the load balancer sets or records the value it forwarded. Confirm that a client cannot substitute its own ID. A system-generated, per-request value is strong. `10.0.0.50` is shared by every request, so it has no discriminating power.
>
> In `X-Forwarded-For`, only the entry appended by your own load balancer reflects what it observed. Earlier entries are self-reported.
>
> A matching client address proves only that both requests arrived from that address. Offices, mobile carriers, and VPNs place many people behind one address. The reasoning is the outbound NAT problem in reverse.

---

### Retention Anchors

**Decision triggers**

- About to join on an IP address? Ask what sits between the two observation points.
- A cloud record names an issued key? Follow that key first.
- A join returns several matches? Keep all of them and report the count.
- Collecting process telemetry? Check that connection events include the source port.

**Invariants**

- Strength belongs to a hop **and a specific claim**. A key can be strong for "which instance's credential" and weak for "which process".
- A conclusion is no stronger than its weakest required hop.
- Extra weak matches narrow candidates but do not turn an inference into a recorded observation.

**Error traps**

| Trap | Correction |
| --- | --- |
| Same source IP means same actor | Shared addresses hide many actors |
| Different IP means unrelated | Credentials travel, so follow the key |
| Nearest timestamp wins | Count every candidate in the uncertainty window |
| One candidate means proven | The real record may be missing |
| `comm`, `argv`, or user agent identifies the software | These are self-reported |
