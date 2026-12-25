## Observed, Inferred, Unknown

### Advance Organizer

**Refresher, ch04.it04:** you build a timeline by starting at an anchor event (one record you have a solid reason to examine), tracing backward to cause and forward to impact, and ordering events on normalized UTC time.

**Refresher, ch01.it05:** an eBPF sensor runs small programs at chosen points inside the Linux kernel and reports what passes them, so it misses actions at points it does not watch and can lose events under heavy load.

| Stage of an investigation | Question it answers |
| --- | --- |
| Normalize and link records | Which records concern the same thing, and in what order? |
| Build the timeline | What sequence do the linked records suggest? |
| **This unit: grade the claims** | **How much of that sequence do the records actually support?** |
| Act on the findings | What should be done, given what is and is not established? |

A timeline reads as one smooth story. The smoothness hides which sentences came from a record and which came from the analyst filling in the space between two records.

> [!question] Entry Prediction  
> Four records arrive from an active intrusion. `web01` is a Linux virtual machine whose instance role is `web01-role`.
>
| Time (UTC) | Source | What the record contains |
| --- | --- | --- |
| 01:40:00 | Cloud API audit log | Temporary key `…K7Q2` issued for `web01-role` to the machine `web01` |
| 02:14:07 | Linux audit on `web01` | `curl` started, with the metadata service's credential address as its argument |
| 02:14:08 | Egress flow log | `web01` connected to `203.0.113.50:443` and sent 2,140 bytes |
| 02:19:41 | Cloud API audit log | Key `…K7Q2` used to list storage buckets from `203.0.113.50` |
>
> Proposed story: **"`curl` fetched the key, `web01` sent it to `203.0.113.50`, and that address then used it."**
>
> Commit before reading on. Which of these three parts does a record actually state: *fetched*, *sent*, *used*?

> [!check]- Answer & Why  
> Only **used**. The 02:19:41 record names both the key and the source address.
>
> - *Fetched*: the audit record shows that `curl` **started**. It does not show what came back.
> - *Sent*: the flow record shows that 2,140 bytes left. The connection is encrypted, so it does not show what those bytes were.
>
> The story may still be correct. The records do not yet establish it.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the raw records

All values are constructed for teaching. `web01` has private address `10.0.1.15` and public address `198.51.100.7`. Clocks across sources are assumed to agree within ±2 seconds. The host's audit rule selects only `execve`, so it records program starts and no network connections.

**R1, cloud audit: the key is issued**

```json
{"eventTime":"2026-11-18T01:40:00Z","eventName":"AssumeRole",
 "userIdentity":{"type":"AWSService","invokedBy":"ec2.amazonaws.com"},
 "requestParameters":{"roleSessionName":"i-0abc123",
   "roleArn":"arn:aws:iam::111122223333:role/web01-role"},
 "responseElements":{"credentials":{"accessKeyId":"ASIAEXAMPLEK7Q2"}}}
```

**R2, Linux audit: two records sharing serial `8812`**

```text
type=SYSCALL msg=audit(1794968047.204:8812): syscall=59 success=yes exit=0 ppid=4471 pid=4472 auid=4294967295 uid=33 comm="curl" exe="/usr/bin/curl"
type=EXECVE  msg=audit(1794968047.204:8812): argc=3 a0="curl" a1="-s" a2="http://169.254.169.254/latest/meta-data/iam/security-credentials/web01-role"
```

Earlier audit records show that PID 4471 is a shell (`/usr/bin/dash`) whose parent is PID 2210, the web application server. `uid=33` is that server's service account, and `auid=4294967295` means no login is attached.

**R3, egress flow metadata**

```json
{"start":"2026-11-18T02:14:08.6Z","src":"10.0.1.15:51532","dst":"203.0.113.50:443",
 "sni":"sync.example.net","bytes_out":2140,"bytes_in":5312}
```

**R4, cloud audit: the key is used**

```json
{"eventTime":"2026-11-18T02:19:41Z","eventName":"ListBuckets",
 "userIdentity":{"type":"AssumedRole","accessKeyId":"ASIAEXAMPLEK7Q2",
   "arn":"arn:aws:sts::111122223333:assumed-role/web01-role/i-0abc123"},
 "sourceIPAddress":"203.0.113.50"}
```

#### Worked Example, part 1: grade each claim

An **evidence grade** is a label on one claim that says what kind of support it has.

| Grade | Meaning | What you must write beside it |
| --- | --- | --- |
| **Observed** | Record fields state the claim. Joining records on an exact unique identifier counts. | The provenance pointer (which record, which field) |
| **Inferred** | No record states it. It follows from observed records plus at least one assumption. | The records **and** the assumption |
| **Unknown** | The records in hand do not let you say either way. | What source could answer it |

**Step 1: split the story into claims with one verb each.** One sentence can carry a strong part and a weak part, and a single label would hide the weak one.

**Step 2: for each claim, look for the field that states it.** If you cannot point to one, the claim is not Observed.

**Step 3: for each remaining claim, write the assumption that bridges the records.** If you cannot state a reasonable one, mark it Unknown.

| # | Claim | Grade | Support, and why the grade |
| --- | --- | --- | --- |
| C1 | `curl` started on `web01` as UID 33 with the credential address | Observed | R2 `exe`, `uid`, `a2` |
| C2 | `curl` descends from the web application server | Observed | `ppid` chain 4472 → 4471 → 2210 |
| C3 | An outsider made the application run it | Inferred | Assumes the application never does this in normal operation |
| C4 | `curl` received the key | Inferred | Assumes the service answered. `success=yes` only says the program **started** |
| C5 | `web01` sent 2,140 bytes to `203.0.113.50` | Observed | R3 `dst`, `bytes_out` |
| C6 | Those bytes contained the key | Inferred (weak) | Rests on closeness in time, plausible size, and the address reappearing |
| C7 | The key issued to `web01` was used from `203.0.113.50` | Observed | R1 and R4 share `accessKeyId` |
| C8 | Stored files were read | Unknown | Reading a file is a data event, often not logged unless enabled |

C6 has a second weakness. R2 and R3 are 1.4 seconds apart, inside the ±2 second window, so even "`curl` ran before the connection opened" is not established.

#### Worked Example, part 2: try to break the story

A **competing hypothesis** is a different explanation that fits the same observed records but disagrees about at least one thing you could go and find.

**Step 4: state the favored story precisely enough to be wrong, then write a rival.**

- **H1 (favored):** the key first left `web01` because of the 02:14 `curl`.
- **H2 (rival):** the key left `web01` earlier by another route, and the 02:14 activity is not how it got out.

H2 fits R1 to R4 completely. The `curl` could be a second fetch, and the connection could carry something else.

**Step 5: find where they disagree.** H1 forbids any outside use of the key before the `curl` ran. H2 allows it.

A **disconfirming query** is a search where at least one possible result would force you to drop or change the favored story.

**Step 6: write down the killing result before running anything.** "Any use of `…K7Q2` from an address that is not `web01`'s, earlier than 02:14:05, kills H1." The cutoff is 2 seconds before the `curl`, so a match is earlier even allowing for clock error.

**Step 7: run it.**

```python
import json

KEY = "ASIAEXAMPLEK7Q2"
OWN = {"10.0.1.15", "198.51.100.7"}      # web01's own addresses
CUTOFF = "2026-11-18T02:14:05Z"          # curl time minus 2 s of clock uncertainty

for line in open("cloud_audit.jsonl"):   # one JSON record per line
    r = json.loads(line)
    used_key = r.get("userIdentity", {}).get("accessKeyId") == KEY
    outside = r.get("sourceIPAddress") not in OWN
    if used_key and outside and r["eventTime"] < CUTOFF:   # same text format, so text order is time order
        print(r["eventTime"], r["eventName"], r["sourceIPAddress"])
```

```text
2026-11-18T01:52:16Z GetCallerIdentity 203.0.113.50
```

(`GetCallerIdentity` asks the cloud provider, "whose key is this?")

**H1 is dead.** The key was already in use outside 22 minutes before the `curl`. A story that fit all four records was still wrong.

#### Representational: the revised picture

Solid arrows are Observed links, dashed arrows are Inferred, and the hexagon is Unknown.

```mermaid
flowchart LR
    W["Web app server PID 2210"] -->|"ppid"| S["sh PID 4471"]
    S -->|"ppid"| C["02:14:07 curl PID 4472"]
    C -.->|"received key"| K["Credential reply"]
    K -.->|"sent out, weak"| F["02:14:08 flow to 203.0.113.50"]
    I["01:40:00 key K7Q2 issued to web01"] -->|"same key ID"| U1["01:52:16 use from 203.0.113.50"]
    I -->|"same key ID"| U2["02:19:41 use from 203.0.113.50"]
    I --- X{{"Unknown: how the key got out"}}
    X --- U1
```

| Claim after the query | Grade |
| --- | --- |
| The key was used from `203.0.113.50` at 01:52:16 | Observed |
| The key left `web01` between 01:40:00 and 01:52:16 | Inferred (assumes it could only be taken from `web01` after issue) |
| The route it took out | Unknown |
| What the 02:14 `curl` was for | Unknown |

#### Faded Example

> [!question] Complete the grading, the rival, and the query
>
> - **A, file watch record, 03:02:** a `python3` process opened `/home/deploy/.ssh/authorized_keys` (the list of keys allowed to log in as `deploy`) for writing.
> - **B, SSH server log, 03:10:** `Accepted publickey for deploy from 198.51.100.200 … SHA256:9fQx…` (the last value is the **fingerprint**, a hash that identifies the key used).
>
> Favored story: "The intruder added their own key, then logged in with it."
>
> Done for you: "`python3` opened the file for writing" is **Observed** (record A).
>
> Yours: (1) grade "a key was added"; (2) grade "the 03:10 login used the added key"; (3) write a rival; (4) write a disconfirming query and its killing result.

> [!check]- Answer & Why
>
> 1. **Inferred.** A file watch records that the file was opened for writing, not what changed. It assumes the write added a line.
> 2. **Inferred.** It rests on order in time and on the assumption from (1).
> 3. **Rival:** the 03:10 login used a key that was already authorized (a stolen copy of a real user's key, or a legitimate user), and the write is a separate event.
> 4. **Query:** compute the fingerprints of the keys in a copy of the file taken **before** 03:02 and compare them with `9fQx…`. **Killing result:** a match. The login key was already there, so the "added key" story is wrong. If there is no match, and the current file holds a line with that fingerprint, then "the login used a key added since the copy" becomes Observed. That still does not show that `python3` added it at 03:02.

#### Abstract invariant

For a story made of claims $c_1, \dots, c_n$, order the grades as $\text{Unknown} < \text{Inferred} < \text{Observed}$. Then:

$$
\text{grade(story)} = \min_i \ \text{grade}(c_i)
$$

A query $Q$ tests a hypothesis $H$ only if:

$$
\exists \ \text{possible result } r \text{ of } Q \ : \ r \text{ contradicts } H
$$

**Operating rule:** grade every claim, name a rival, write the killing result, check that the source could have seen it, then run the query.

### First-Principles Mechanism & Misconceptions

#### Why records leave space for stories

Each sensor reports one narrow thing at one point. Audit saw a program start. The flow log saw byte counts. The cloud log saw an API request. None of them saw the data pass from one to the next. The links between sources are supplied by whoever reads them, and a reader who already has a story tends to choose links that fit it.

#### Misconception: "A coherent story is a proven story"

**Predict.** A story explains every record, in order, with no contradictions. That seems to be enough.

**Refute.** H1 did all of that. So did H2. Fitting the same records equally well, coherence could not choose between them. One record that H1 did not allow removed it.

**Repair.** Coherence is the entry requirement for a hypothesis. Support comes from fields you can point to, and confidence comes from surviving queries that could have broken it.

#### What an empty result means

Had the query returned nothing, H1 would have **survived**. It would not have been proven: an intruder can hold a key and not use it. Survival also does not upgrade C4 or C6 to Observed. Only a record that states a claim can do that.

An empty result counts only if the source **could** have shown a match:

| Check | If it fails |
| --- | --- |
| Is this kind of action logged at all? (data events, unwatched system calls) | The result says nothing |
| Was collection running, everywhere relevant, for the whole window? (every cloud region) | Unknown for the uncovered part |
| Were events lost under load? | A match may be among the lost events |
| Has delayed delivery had time to arrive? | Run it again later |

#### Boundary conditions

- **Observed means "a record states it," not "it is true."** Program names and arguments are self-reported and can be disguised, and logs can be tampered with. Word the claim no more strongly than the field.
- **More logs do not automatically raise a grade.** A new source helps when it can record something that separates H1 from H2. More records of what both already predict change nothing.
- **Configuration is evidence too.** Some machines refuse metadata requests that lack a session token (a temporary pass the caller must request first). If `web01` did so at 02:14, the plain `curl` in R2 received no key, and C4 falls.
- **Actions can destroy answers.** Killing a process or shutting down the host discards live connections and memory. A question that could have been answered may stay Unknown permanently, so record what that state can answer before it is lost.

### Contrasting Cases

|  | Case A: network metadata | Case B: host file write | Non-example |
| --- | --- | --- | --- |
| **Records** | 4 GB out from `db01` to a public storage service | A process wrote to `/etc/cron.d/`, the folder of scheduled jobs | Any set of records naming `203.0.113.50` |
| **Favored story** | An intruder is copying the database out | An intruder is setting up persistence | "That address is behind the intrusion" |
| **Rival** | The nightly backup job | An automatic configuration tool doing its routine update | None written |
| **Query** | Which process owns this exact connection? | Walk the writer's ancestry | Search every source for the address and add each hit to the timeline |
| **Killing result** | The owner is the backup job's process, running from its usual path with its usual file hash | The ancestry leads to the configuration tool's service, not the web server | **None possible:** every hit is absorbed, and no hit is ignored |
| **What survival or a hit leaves open** | A trusted job can be misused, so its destination still needs checking | A trusted tool can be fed a hostile instruction | Nothing was tested |

The non-example feels thorough because the timeline gets longer. It is collection. It becomes a test once you name a result that would count against the story, for instance: "other hosts have contacted this address routinely for months."

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Name the three grades and what each requires. Then explain what makes a query disconfirming.

> [!check]- Answer & Why  
> **Observed:** a record field states the claim (give the pointer). **Inferred:** observed records plus a named assumption. **Unknown:** the records do not let you say.
>
> A query is disconfirming when at least one result it could return would contradict the story. Without that possibility, no outcome can change your mind, so running it tests nothing.

> [!question] 2. Discrimination  
> Story: "Shell PID 4471 opened the 02:14:08 connection." Which query can disconfirm it?
>
> - (a) List every record that mentions PID 4471.
> - (b) Find which process held source port `51532` on `web01` at 02:14:08.
> - (c) Count how many bytes went to `203.0.113.50` all day.

> [!check]- Answer & Why  
> **(b).** A different owner contradicts the story outright. (a) collects more about the suspect you already chose, and nothing in it must exclude a different owner. (c) measures volume and says nothing about which process connected. Since this host's audit rule does not record connections, (b) needs another source. If none exists, the claim stays **Unknown** or weakly Inferred.

> [!question] 3. Novel transfer  
> DNS logs show host `db02` making 4,000 lookups in 10 minutes, each for a different, random-looking name under `t.example.org`. A colleague writes: "Malware on `db02` is sending our customer database out through DNS."
>
> Split this into graded claims, give one rival, and give one disconfirming query with its killing result.

> [!check]- Answer & Why
>
> - "`db02` looked up 4,000 distinct names under one parent domain": **Observed**.
> - "The names carry encoded data": **Inferred** (assumes random-looking means encoded content).
> - "A malicious program made the lookups": **Unknown** until a process is linked to them.
> - "The data is the customer database": **Unknown**. DNS records say nothing about the source of the bytes.
>
> **Rival:** installed software, such as a security product, that packs lookup information into names. **Query:** identify the process sending the lookups. **Killing result for the malware story:** they come from a known product's executable, with the expected path and file hash, and similar lookups appear on healthy hosts from before the intrusion. A vaguer query such as "find more odd lookups" could not count against the story.

> [!question] 4. Spiral link (ch01.it05 and ch02.it07)  
> An eBPF sensor shows no outbound connection by `curl`, but it reports 1,840 lost events between 02:13 and 02:15. The cloud log shows no file reads, and data event logging was never enabled. A teammate concludes: "`curl` sent nothing, and no files were read." Grade both claims.

> [!check]- Answer & Why  
> Both are **Unknown**. The connection record may be among the lost events, and file reads could not appear in a log that was not collecting them. An empty result carries weight only when the source would have shown the action. Delivery delay is a third trap for the cloud side: even with logging enabled, a query run too soon can come back empty.

### Retention Anchors

**Primitives**

- **Evidence grade:** Observed (a field says it), Inferred (records plus a named assumption), Unknown (cannot say).
- **Competing hypothesis:** a rival that fits the same records and disagrees about something findable.
- **Disconfirming query:** a search with a killing result written down in advance.

**Causal edges**

- Narrow sensors → unrecorded space between events → the analyst supplies links → each link needs a grade.
- Weakest claim → grade of the whole story.
- Empty result + verified coverage → hypothesis survives (not proven).
- Empty result + unverified coverage → no information.

**Refuted misconceptions**

- "It all fits, so it is proven." Rival stories can fit the same records.
- "`success=yes` means the command got what it wanted." On an `execve` record, it means the program started.
- "Nothing in the logs means nothing happened." It means that only where the logs could have shown it.
