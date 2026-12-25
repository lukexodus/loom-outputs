# Course Blueprint: SecEng 05 — Detection Engineering and Incident Response

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen multi-source telemetry dump (Linux audit/process trees, cloud API audit logs, DNS/TLS egress logs) from an active intrusion, reconstruct the attack timeline and root cause, write an evasion-resistant behavioral detection rule with false-positive bounds, and produce a sequenced containment and eradication plan unaided, without SIEM vendor playbooks.
- **Assumed Prerequisites:** Whole-number arithmetic, fractions, and percentages, Rearranging a single equation to isolate one unknown, Everyday computer use: files, folders, and running a command in a terminal, Reading a short, commented program line by line (not writing one from memory)
- **Detected Pre-Training Gaps:** Log records as structured evidence: events, named fields, UTC timestamps, Operating-system execution basics: programs, processes, parent-child lineage, user IDs, Network basics: IP addresses, ports, client-server connections, Identity basics: principals, credentials, permission checks, Writing log-processing code from a blank file: loops, conditions, dictionaries, JSON parsing, Structured log query pipelines: filter, group, count, sort, time-bounded join, Counting-based conditional probability: alert outcomes, precision, recall, base rates, Bayes

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: A Log Line Is a Witness Statement"]
    ch00_it02["ch00.it02: Programs, Processes, and Who Runs Them"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Addresses, Ports, and Connections"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Principals, Credentials, and Permissions"]
    ch00_it01 --> ch00_it04
    ch00_it02 --> ch00_it04
    ch00_it05["ch00.it05: From a Blank File: Read, Parse, Keep"]
    ch00_it01 --> ch00_it05
    ch00_it06["ch00.it06: Group, Count, Rank"]
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: Joining Two Log Streams"]
    ch00_it05 --> ch00_it07
    ch00_it06 --> ch00_it07
    ch00_it08["ch00.it08: The Four Outcomes of an Alert"]
    ch00_it06 --> ch00_it08
    ch00_it09["ch00.it09: Base Rates: Bayes by Counting"]
    ch00_it08 --> ch00_it09
    ch01_it01["ch01.it01: How a Command Becomes a Process"]
    ch00_it02 --> ch01_it01
    ch01_it02["ch01.it02: Reassembling One auditd Event"]
    ch01_it01 --> ch01_it02
    ch00_it05 --> ch01_it02
    ch01_it03["ch01.it03: Who Really Did It: uid, euid, auid"]
    ch01_it02 --> ch01_it03
    ch00_it04 --> ch01_it03
    ch01_it04["ch01.it04: Names Lie: comm, argv, exe, and File Hash"]
    ch01_it02 --> ch01_it04
    ch01_it05["ch01.it05: eBPF Events and Sensor Blind Spots"]
    ch01_it01 --> ch01_it05
    ch01_it04 --> ch01_it05
    ch01_it06["ch01.it06: Build a Process Tree From Shuffled Events"]
    ch01_it01 --> ch01_it06
    ch01_it02 --> ch01_it06
    ch00_it07 --> ch01_it06
    ch01_it07["ch01.it07: Intrusion Shapes: Web Service to Reverse Shell"]
    ch01_it06 --> ch01_it07
    ch01_it03 --> ch01_it07
    ch00_it03 --> ch01_it07
    ch01_it08["ch01.it08: Persistence and Tampering: What Outlives the Process"]
    ch01_it07 --> ch01_it08
    ch01_it02 --> ch01_it08
    ch02_it01["ch02.it01: Every Cloud Action Is an API Call"]
    ch00_it01 --> ch02_it01
    ch00_it03 --> ch02_it01
    ch00_it04 --> ch02_it01
    ch02_it02["ch02.it02: Users, Roles, and Policy Decisions"]
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: AssumeRole and Temporary Credentials"]
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Walking an AssumeRole Chain in Code"]
    ch02_it03 --> ch02_it04
    ch00_it07 --> ch02_it04
    ch02_it05["ch02.it05: Where Host Meets Cloud: Instance Credentials"]
    ch02_it03 --> ch02_it05
    ch01_it07 --> ch02_it05
    ch02_it06["ch02.it06: Attacker Behavior in API Trails"]
    ch02_it04 --> ch02_it06
    ch00_it06 --> ch02_it06
    ch02_it07["ch02.it07: What the Trail Omits and Delays"]
    ch02_it01 --> ch02_it07
    ch03_it01["ch03.it01: Names Before Connections: DNS Query Logs"]
    ch00_it03 --> ch03_it01
    ch03_it02["ch03.it02: Flow Records: Conversations Without Content"]
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: What TLS Hides and What It Shows"]
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: Fingerprinting the Client Handshake"]
    ch03_it03 --> ch03_it04
    ch01_it04 --> ch03_it04
    ch03_it05["ch03.it05: Beaconing: Finding Rhythm in Time Gaps"]
    ch03_it02 --> ch03_it05
    ch00_it06 --> ch03_it05
    ch03_it06["ch03.it06: DNS as a Smuggling Channel"]
    ch03_it01 --> ch03_it06
    ch01_it02 --> ch03_it06
    ch00_it06 --> ch03_it06
    ch03_it07["ch03.it07: Volume and Rarity: Spotting Exfiltration"]
    ch03_it02 --> ch03_it07
    ch03_it03 --> ch03_it07
    ch00_it06 --> ch03_it07
    ch04_it01["ch04.it01: One Clock for Three Sources"]
    ch00_it05 --> ch04_it01
    ch02_it07 --> ch04_it01
    ch04_it02["ch04.it02: A Shared Schema for Unlike Records"]
    ch01_it02 --> ch04_it02
    ch02_it01 --> ch04_it02
    ch03_it02 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Pivot Keys Across Host, Cloud, and Network"]
    ch04_it02 --> ch04_it03
    ch02_it05 --> ch04_it03
    ch03_it01 --> ch04_it03
    ch00_it07 --> ch04_it03
    ch04_it04["ch04.it04: From Anchor Event to Timeline"]
    ch04_it03 --> ch04_it04
    ch01_it06 --> ch04_it04
    ch04_it05["ch04.it05: Observed, Inferred, Unknown"]
    ch04_it04 --> ch04_it05
    ch01_it05 --> ch04_it05
    ch04_it06["ch04.it06: Root Cause Versus Entry Point"]
    ch04_it05 --> ch04_it06
    ch04_it07["ch04.it07: Naming Behaviors: Tactics, Techniques, Procedures"]
    ch04_it04 --> ch04_it07
    ch01_it08 --> ch04_it07
    ch02_it06 --> ch04_it07
    ch03_it07 --> ch04_it07
    ch04_it08["ch04.it08: Drill: One Timeline From Three Raw Sources"]
    ch04_it06 --> ch04_it08
    ch03_it05 --> ch04_it08
    ch03_it07 --> ch04_it08
    ch05_it01["ch05.it01: Why Yesterday's Blocklist Misses Today"]
    ch01_it04 --> ch05_it01
    ch03_it02 --> ch05_it01
    ch04_it04 --> ch05_it01
    ch05_it02["ch05.it02: The Pyramid of Pain as a Trade-off"]
    ch05_it01 --> ch05_it02
    ch04_it07 --> ch05_it02
    ch05_it03["ch05.it03: Finding the Behavior the Attacker Cannot Skip"]
    ch05_it02 --> ch05_it03
    ch01_it07 --> ch05_it03
    ch05_it04["ch05.it04: Write Your First Rule: Select, Exclude, Explain"]
    ch05_it03 --> ch05_it04
    ch04_it02 --> ch05_it04
    ch05_it05["ch05.it05: Sequence Rules: Linking Steps by Entity and Time"]
    ch05_it04 --> ch05_it05
    ch00_it07 --> ch05_it05
    ch01_it06 --> ch05_it05
    ch05_it06["ch05.it06: Detections as Software: Tests and Rollout"]
    ch05_it05 --> ch05_it06
    ch00_it08 --> ch05_it06
    ch05_it07["ch05.it07: Break Your Own Rule: Evasion Mutations"]
    ch05_it06 --> ch05_it07
    ch01_it04 --> ch05_it07
    ch03_it05 --> ch05_it07
    ch06_it01["ch06.it01: The Analyst's Daily Budget"]
    ch00_it09 --> ch06_it01
    ch05_it06 --> ch06_it01
    ch06_it02["ch06.it02: What You Count Changes the Base Rate"]
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Measuring Normal: Baselines and First-Seen"]
    ch00_it06 --> ch06_it03
    ch04_it02 --> ch06_it03
    ch06_it04["ch06.it04: Choosing a Threshold"]
    ch06_it02 --> ch06_it04
    ch06_it03 --> ch06_it04
    ch06_it05["ch06.it05: Bounding False Positives Honestly"]
    ch06_it02 --> ch06_it05
    ch05_it06 --> ch06_it05
    ch06_it06["ch06.it06: Tuning Without Going Blind"]
    ch06_it05 --> ch06_it06
    ch05_it07 --> ch06_it06
    ch06_it07["ch06.it07: More Logs, Less Signal"]
    ch06_it01 --> ch06_it07
    ch04_it02 --> ch06_it07
    ch05_it04 --> ch06_it07
    ch07_it01["ch07.it01: From Batch Script to Event Stream"]
    ch05_it05 --> ch07_it01
    ch00_it05 --> ch07_it01
    ch07_it02["ch07.it02: Parse, Validate, Enrich"]
    ch07_it01 --> ch07_it02
    ch04_it02 --> ch07_it02
    ch06_it07 --> ch07_it02
    ch07_it03["ch07.it03: Windows Over an Endless Stream"]
    ch07_it01 --> ch07_it03
    ch04_it01 --> ch07_it03
    ch07_it04["ch07.it04: Late and Out-of-Order Events"]
    ch07_it03 --> ch07_it04
    ch02_it07 --> ch07_it04
    ch07_it05["ch07.it05: Bounded State and Slow Attackers"]
    ch07_it04 --> ch07_it05
    ch07_it06["ch07.it06: Crashes, Replays, and Duplicate Alerts"]
    ch07_it05 --> ch07_it06
    ch06_it06 --> ch07_it06
    ch07_it07["ch07.it07: Build and Replay a Streaming Detector"]
    ch07_it02 --> ch07_it07
    ch07_it04 --> ch07_it07
    ch07_it05 --> ch07_it07
    ch07_it06 --> ch07_it07
    ch05_it05 --> ch07_it07
    ch07_it08["ch07.it08: Watching the Watcher"]
    ch07_it07 --> ch07_it08
    ch01_it08 --> ch07_it08
    ch08_it01["ch08.it01: Response Phases and Declaring an Incident"]
    ch04_it06 --> ch08_it01
    ch08_it02["ch08.it02: Before You Touch It: Volatile Evidence"]
    ch08_it01 --> ch08_it02
    ch01_it04 --> ch08_it02
    ch01_it07 --> ch08_it02
    ch08_it03["ch08.it03: Host Containment Options and Side Effects"]
    ch08_it02 --> ch08_it03
    ch01_it08 --> ch08_it03
    ch03_it02 --> ch08_it03
    ch08_it04["ch08.it04: Containing Stolen Cloud Credentials"]
    ch08_it01 --> ch08_it04
    ch02_it05 --> ch08_it04
    ch02_it06 --> ch08_it04
    ch08_it05["ch08.it05: Sequencing the Containment Plan"]
    ch08_it03 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch08_it06["ch08.it06: Rehearsal: A Production Role Under Pressure"]
    ch08_it05 --> ch08_it06
    ch08_it07["ch08.it07: Eradication: Removing Every Foothold"]
    ch08_it05 --> ch08_it07
    ch01_it08 --> ch08_it07
    ch02_it06 --> ch08_it07
    ch08_it08["ch08.it08: Recovery, Exit Criteria, and Learning"]
    ch08_it07 --> ch08_it08
    ch05_it06 --> ch08_it08
    ch09_it01["ch09.it01: Cold Triage of an Unseen Dump"]
    ch04_it08 --> ch09_it01
    ch06_it07 --> ch09_it01
    ch08_it01 --> ch09_it01
    ch09_it02["ch09.it02: Rehearsal A: Timeline and Root Cause"]
    ch09_it01 --> ch09_it02
    ch04_it08 --> ch09_it02
    ch09_it03["ch09.it03: Rehearsal A: Rule, Bounds, and Evasion Report"]
    ch09_it02 --> ch09_it03
    ch05_it07 --> ch09_it03
    ch06_it05 --> ch09_it03
    ch09_it04["ch09.it04: Rehearsal A: Containment and Eradication Plan"]
    ch09_it02 --> ch09_it04
    ch08_it06 --> ch09_it04
    ch08_it07 --> ch09_it04
    ch09_it05["ch09.it05: Rehearsal B: Full Solo Run on a New Attack Path"]
    ch09_it03 --> ch09_it05
    ch09_it04 --> ch09_it05
    ch03_it06 --> ch09_it05
    ch07_it04 --> ch09_it05
    ch09_it06["ch09.it06: Red-Team Your Own Findings"]
    ch09_it05 --> ch09_it06
```

## Chapter 0: Pre-Training: Records, Queries, and Base Rates *(Pre-Training)*

A log line is a partial witness statement, a query pipeline cross-examines many of them, and base rates decide how far to believe an alert.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | A Log Line Is a Witness Statement | `conceptual` | Event versus log record, Named field, UTC timestamp | Everyday computer use: files, folders, and running a command in a terminal | A log is a complete recording of reality; If nothing was logged, nothing happened |
| `ch00.it02` | Programs, Processes, and Who Runs Them | `conceptual` | Program versus running process, Process ID and parent process ID, User ID and the root account | ch00.it01 | A program file and a process are the same thing |
| `ch00.it03` | Addresses, Ports, and Connections | `conceptual` | IP address, Port and listening service, Client-server connection (socket) | ch00.it02 | An IP address permanently identifies one person or machine; A port number guarantees which protocol is being spoken |
| `ch00.it04` | Principals, Credentials, and Permissions | `conceptual` | Principal, Credential, Permission check | ch00.it01, ch00.it02 | A successful login proves the legitimate owner is the one acting |
| `ch00.it05` | From a Blank File: Read, Parse, Keep | `procedural` | Loop over input lines, Dictionary parsed from a JSON line, Filter condition | ch00.it01, Reading a short, commented program line by line (not writing one from memory) | Being able to read code means being able to write it; Every record carries every field |
| `ch00.it06` | Group, Count, Rank | `procedural` | Grouping key, Counter table, Sort by count | ch00.it05 | The most frequent value is the most suspicious one |
| `ch00.it07` | Joining Two Log Streams | `procedural` | Lookup index, Join key, Time-bounded match | ch00.it05, ch00.it06 | Two records close in time must be related; A join returns exactly one match per input row |
| `ch00.it08` | The Four Outcomes of an Alert | `conceptual` | True and false positives and negatives, Precision, Recall | ch00.it06, Whole-number arithmetic, fractions, and percentages | High recall means most alerts are real |
| `ch00.it09` | Base Rates: Bayes by Counting | `mixed` | Prevalence (base rate), False positive rate, Precision derived from counts | ch00.it08, Rearranging a single equation to isolate one unknown | A 99% accurate detector produces 99% trustworthy alerts |

## Chapter 1: Host Evidence: auditd, eBPF, and Process Trees

Raw auditd and eBPF records from one running intrusion are rebuilt into a host story of processes, identities, file changes, and known blind spots.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | How a Command Becomes a Process | `conceptual` | System call, fork/clone creates a child, execve replaces the program and carries the argument list | ch00.it02 | execve creates a new process; Every command typed into a shell, including built-ins, produces its own execve event |
| `ch01.it02` | Reassembling One auditd Event | `procedural` | Multi-record event sharing a serial number, Audit rule selecting system calls, Hex-encoded field | ch01.it01, ch00.it05 | One log line equals one event; A hex-looking argument is encrypted |
| `ch01.it03` | Who Really Did It: uid, euid, auid | `conceptual` | Effective user ID and privilege change, Audit login ID (auid), Login session ID | ch01.it02, ch00.it04 | uid=0 in a record means someone logged in as root; Switching users with sudo erases the original identity |
| `ch01.it04` | Names Lie: comm, argv, exe, and File Hash | `conceptual` | Self-reported names (comm, argv), Executable path, File hash | ch01.it02 | The process name shown tells you which binary is running |
| `ch01.it05` | eBPF Events and Sensor Blind Spots | `conceptual` | eBPF kernel hook, Event loss under load, Sensor coverage gap | ch01.it01, ch01.it04 | A kernel-level sensor sees everything and never drops events |
| `ch01.it06` | Build a Process Tree From Shuffled Events | `procedural` | Stable process key (PID plus start time), Ancestry walk, Reparenting of orphans | ch01.it01, ch01.it02, ch00.it07 | A PID uniquely identifies one process in a log dump; A process's current parent is always the one that created it |
| `ch01.it07` | Intrusion Shapes: Web Service to Reverse Shell | `mixed` | Standard input and output streams, Reverse shell, Anomalous parent-child lineage | ch01.it06, ch01.it03, ch00.it03 | An intrusion needs a malware file, so built-in tools are benign |
| `ch01.it08` | Persistence and Tampering: What Outlives the Process | `mixed` | Persistence mechanisms (cron, systemd unit, SSH key), File-write watch rule, Log tampering | ch01.it07, ch01.it02 | Killing the malicious process removes the attacker |

## Chapter 2: Cloud Evidence: API Audit Logs and AssumeRole Trails

The same intrusion moves into the cloud control plane (AWS CloudTrail as the concrete dialect), where each action is an API call by a traceable credential.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Every Cloud Action Is an API Call | `conceptual` | Control-plane API request, Audit record anatomy, Error code | ch00.it01, ch00.it03, ch00.it04 | Denied calls are harmless noise |
| `ch02.it02` | Users, Roles, and Policy Decisions | `conceptual` | Long-term access key of a user, Assumable role, Allow and deny policy evaluation | ch02.it01 | A role is just a second user with a password |
| `ch02.it03` | AssumeRole and Temporary Credentials | `conceptual` | Role trust policy, Temporary credential with expiry, Role session name | ch02.it02 | Disabling the caller's key also ends the temporary credentials already obtained with it |
| `ch02.it04` | Walking an AssumeRole Chain in Code | `procedural` | Issued-key linkage between records, Role chaining, Source identity | ch02.it03, ch00.it07 | The role name on an event identifies the person behind it |
| `ch02.it05` | Where Host Meets Cloud: Instance Credentials | `mixed` | Virtual machine instance role, Instance metadata service, Off-instance credential use | ch02.it03, ch01.it07 | A server's cloud credentials can only be used from that server |
| `ch02.it06` | Attacker Behavior in API Trails | `mixed` | Enumeration burst, Privilege-escalating change, Cloud-side persistence | ch02.it04, ch00.it06 | Read-only List and Describe calls never matter |
| `ch02.it07` | What the Trail Omits and Delays | `conceptual` | Management versus data events, Delivery delay, Event time versus ingestion time | ch02.it01 | The audit log records every object read by default; Records arrive in the order the actions happened |

## Chapter 3: Network Evidence: DNS and Encrypted Egress

The same intrusion's outbound traffic is read without payloads, using DNS queries, flow records, and handshake metadata to infer destinations, rhythm, and data movement.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Names Before Connections: DNS Query Logs | `conceptual` | Resolver and authoritative server, Query name, type, and answer, DNS response code | ch00.it03 | Every name lookup passes through the logged resolver |
| `ch03.it02` | Flow Records: Conversations Without Content | `conceptual` | Five-tuple flow record, Directional byte counts, Egress versus ingress | ch03.it01 | A flow log contains the packet contents; One flow row equals one attacker action |
| `ch03.it03` | What TLS Hides and What It Shows | `conceptual` | TLS handshake and encrypted payload, Server Name Indication (SNI), Server certificate visibility | ch03.it02 | Encrypted traffic gives a defender nothing to work with; The SNI value proves which server was actually reached |
| `ch03.it04` | Fingerprinting the Client Handshake | `conceptual` | ClientHello offer list, TLS client fingerprint (JA3/JA4), Fingerprint collision | ch03.it03, ch01.it04 | A TLS fingerprint uniquely identifies one malware family |
| `ch03.it05` | Beaconing: Finding Rhythm in Time Gaps | `procedural` | Inter-arrival gap, Median gap, Jitter as median absolute deviation | ch03.it02, ch00.it06 | Command-and-control beacons are perfectly periodic; Any regular traffic is malicious |
| `ch03.it06` | DNS as a Smuggling Channel | `mixed` | DNS tunneling, Unique subdomains per parent domain, Encoded label payload | ch03.it01, ch01.it02, ch00.it06 | Blocking direct outbound connections stops data from leaving |
| `ch03.it07` | Volume and Rarity: Spotting Exfiltration | `mixed` | Upload-to-download byte ratio, Destination rarity across hosts, Trusted-service abuse | ch03.it02, ch03.it03, ch00.it06 | Traffic to a reputable provider is safe |

## Chapter 4: Correlation, Timelines, and Root Cause

Three record streams are merged on shared keys and a corrected clock into an evidence-graded timeline that separates entry point, root cause, and blast radius.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | One Clock for Three Sources | `procedural` | Timestamp normalization, Clock skew, Ordering uncertainty window | ch00.it05, ch02.it07 | The earlier timestamp always happened first |
| `ch04.it02` | A Shared Schema for Unlike Records | `procedural` | Common event schema (actor, action, target, time), Entity, Provenance pointer to the raw record | ch01.it02, ch02.it01, ch03.it02, ch04.it01 | Putting all logs in one store makes them correlatable |
| `ch04.it03` | Pivot Keys Across Host, Cloud, and Network | `procedural` | Pivot key, Process-to-connection event, Strong versus weak link, Address translation ambiguity | ch04.it02, ch02.it05, ch03.it01, ch00.it07 | A matching source IP proves the same actor |
| `ch04.it04` | From Anchor Event to Timeline | `procedural` | Anchor event, Backward trace to cause, Forward trace to impact | ch04.it03, ch01.it06 | The first alert marks the start of the intrusion |
| `ch04.it05` | Observed, Inferred, Unknown | `conceptual` | Evidence grade, Competing hypothesis, Disconfirming query | ch04.it04, ch01.it05 | A coherent story is a proven story |
| `ch04.it06` | Root Cause Versus Entry Point | `mixed` | Initial access, Underlying weakness (root cause), Blast radius | ch04.it05 | The process that drew attention is the root cause; The blast radius is only the host that alerted |
| `ch04.it07` | Naming Behaviors: Tactics, Techniques, Procedures | `factual` | Tactic (attacker goal), Technique (method), Procedure (concrete implementation) | ch04.it04, ch01.it08, ch02.it06, ch03.it07 | Tagging every technique on a matrix means the environment is covered |
| `ch04.it08` | Drill: One Timeline From Three Raw Sources | `procedural` | Evidence-linked timeline artifact, Gap statement | ch04.it06, ch03.it05, ch03.it07 | Every gap should be filled with a best guess |

## Chapter 5: Detection as Code and the Pyramid of Pain

The observed attack is abstracted into tested behavioral rules, choosing what to match by attacker cost and learning by mutation where each rule breaks.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Why Yesterday's Blocklist Misses Today | `conceptual` | Indicator of compromise, Blocklist matching, Indicator rotation | ch01.it04, ch03.it02, ch04.it04 | A large hash and IP blocklist provides durable detection |
| `ch05.it02` | The Pyramid of Pain as a Trade-off | `conceptual` | Pyramid of Pain levels, Attacker cost to change, Defender cost in noise and data | ch05.it01, ch04.it07 | Indicators low on the pyramid are useless; Higher on the pyramid is automatically more precise |
| `ch05.it03` | Finding the Behavior the Attacker Cannot Skip | `mixed` | Behavioral invariant, Required-step analysis, Level of generalization | ch05.it02, ch01.it07 | Matching the exact command line seen in the incident is behavioral detection |
| `ch05.it04` | Write Your First Rule: Select, Exclude, Explain | `procedural` | Declarative rule schema, Selection predicate, Exclusion predicate | ch05.it03, ch04.it02 | A rule is finished once it fires on the incident |
| `ch05.it05` | Sequence Rules: Linking Steps by Entity and Time | `procedural` | Correlation entity, Ordered sequence, Correlation window | ch05.it04, ch00.it07, ch01.it06 | Any two suspicious events form a sequence |
| `ch05.it06` | Detections as Software: Tests and Rollout | `procedural` | Attack and benign replay tests, Version-controlled review, Shadow mode rollout | ch05.it05, ch00.it08 | A rule that fires on the attack sample is correct |
| `ch05.it07` | Break Your Own Rule: Evasion Mutations | `procedural` | Evasion mutation, Brittle versus invariant field, Residual evasion statement | ch05.it06, ch01.it04, ch03.it05 | Evasion-resistant means impossible to evade |

## Chapter 6: Alert Fatigue, Baselines, and False-Positive Bounds

Every rule is priced in analyst attention, and base rates, baselines, thresholds, and honest bounds decide whether it is usable.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | The Analyst's Daily Budget | `procedural` | Daily alert volume, Triage capacity, Backlog growth | ch00.it09, ch05.it06 | A tiny false positive rate means few false alerts |
| `ch06.it02` | What You Count Changes the Base Rate | `mixed` | Unit of analysis (event, process, host-day), Required false positive rate for a target precision | ch06.it01 | Prevalence is one fixed number for an environment |
| `ch06.it03` | Measuring Normal: Baselines and First-Seen | `procedural` | Baseline window, First-seen value, Per-entity rarity | ch00.it06, ch04.it02 | Anything new or rare is malicious; Whatever appears in history is normal and safe |
| `ch06.it04` | Choosing a Threshold | `procedural` | Threshold sweep, Operating point, Cost of a miss versus a false alert | ch06.it02, ch06.it03 | One threshold is objectively correct |
| `ch06.it05` | Bounding False Positives Honestly | `mixed` | Upper bound after zero false alerts (rule of three), Independence assumption, Representative test window | ch06.it02, ch05.it06 | Zero false positives in testing means the false positive rate is zero |
| `ch06.it06` | Tuning Without Going Blind | `mixed` | Scoped exclusion, Alert grouping per entity, Exclusion as an attacker hiding place | ch06.it05, ch05.it07 | Excluding a noisy process name is a safe fix |
| `ch06.it07` | More Logs, Less Signal | `conceptual` | Detection-driven data requirement, Field completeness, Schema drift | ch06.it01, ch04.it02, ch05.it04 | Ingesting more logs automatically improves detection |

## Chapter 7: Engineering Streaming Detection Pipelines

Detections must survive a live stream where events arrive late, twice, malformed, or not at all, with bounded memory and visible pipeline health.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | From Batch Script to Event Stream | `conceptual` | Stream and consumer, Read offset, Stateless versus stateful rule | ch05.it05, ch00.it05 | A streaming detector is just the batch script run repeatedly |
| `ch07.it02` | Parse, Validate, Enrich | `procedural` | Schema validation stage, Dead-letter queue, Enrichment lookup | ch07.it01, ch04.it02, ch06.it07 | A record that fails to parse can be dropped silently |
| `ch07.it03` | Windows Over an Endless Stream | `procedural` | Tumbling window, Sliding window, Session window | ch07.it01, ch04.it01 | Fixed time buckets catch every burst |
| `ch07.it04` | Late and Out-of-Order Events | `procedural` | Watermark, Allowed lateness, Late-event path | ch07.it03, ch02.it07 | Events arrive in the order they occurred |
| `ch07.it05` | Bounded State and Slow Attackers | `mixed` | Keyed state, State expiry, State-size estimate | ch07.it04 | State expiry is purely a performance setting with no detection cost |
| `ch07.it06` | Crashes, Replays, and Duplicate Alerts | `conceptual` | At-least-once delivery, Checkpoint, Idempotent alert key | ch07.it05, ch06.it06 | Each event is automatically processed exactly once |
| `ch07.it07` | Build and Replay a Streaming Detector | `procedural` | End-to-end replay, Detection latency | ch07.it02, ch07.it04, ch07.it05, ch07.it06, ch05.it05 | Passing on a sorted file means it will work on a live stream |
| `ch07.it08` | Watching the Watcher | `mixed` | Pipeline lag, Silent-source heartbeat, Canary detection event | ch07.it07, ch01.it08 | No alerts means nothing is happening |

## Chapter 8: Containment, Eradication, and Recovery Decisions

Findings become sequenced decisions that preserve evidence, close every attacker path, and restore service at an acceptable business cost.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Response Phases and Declaring an Incident | `conceptual` | Response phase model, Severity and incident declaration, Incident lead role | ch04.it06 | Response phases run once, strictly in order |
| `ch08.it02` | Before You Touch It: Volatile Evidence | `conceptual` | Order of volatility, Memory and live-connection capture, Evidence integrity hash | ch08.it01, ch01.it04, ch01.it07 | Immediately killing or powering off a compromised host is the best first step |
| `ch08.it03` | Host Containment Options and Side Effects | `mixed` | Network isolation, Process suspension versus termination, Disk snapshot | ch08.it02, ch01.it08, ch03.it02 | Isolating or killing one host removes the attacker |
| `ch08.it04` | Containing Stolen Cloud Credentials | `procedural` | Access key deactivation, Session revocation by issue time, Cutting off the credential source | ch08.it01, ch02.it05, ch02.it06 | Rotating a key ends every session created with it; Revoking sessions is enough while the attacker still controls a server that can fetch new ones |
| `ch08.it05` | Sequencing the Containment Plan | `mixed` | Action dependency order, Coordinated cutover, Watch longer versus act now | ch08.it03, ch08.it04 | Contain each foothold the moment it is found; Nothing should be contained until scoping is complete |
| `ch08.it06` | Rehearsal: A Production Role Under Pressure | `mixed` | Business impact estimate, Reversibility of an action, Decision log | ch08.it05 | The most technically thorough action is always the right one |
| `ch08.it07` | Eradication: Removing Every Foothold | `mixed` | Foothold inventory, Rebuild from known-good, Secret rotation scope | ch08.it05, ch01.it08, ch02.it06 | Deleting the known malicious file eradicates the intrusion |
| `ch08.it08` | Recovery, Exit Criteria, and Learning | `mixed` | Recovery exit criteria, Re-entry monitoring, Blameless post-incident review | ch08.it07, ch05.it06 | Restored service means the incident is over |

## Chapter 9: Unseen Intrusion Rehearsals

The whole learning goal is performed unaided on unseen dumps, first near the running case and then on a different attack path, followed by self-attack of the results.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch09.it01` | Cold Triage of an Unseen Dump | `procedural` | Source inventory and time coverage, Data quality check, Triage priority | ch04.it08, ch06.it07, ch08.it01 | Triage starts by reading the logs from top to bottom |
| `ch09.it02` | Rehearsal A: Timeline and Root Cause | `procedural` | Dwell-time estimate, Affected-entity list | ch09.it01, ch04.it08 | The newest suspicious activity is the most important lead |
| `ch09.it03` | Rehearsal A: Rule, Bounds, and Evasion Report | `procedural` | Detection design memo, Assumption register | ch09.it02, ch05.it07, ch06.it05 | A bound measured on one quiet week holds everywhere |
| `ch09.it04` | Rehearsal A: Containment and Eradication Plan | `mixed` | Step precondition, Step verification, Rollback step | ch09.it02, ch08.it06, ch08.it07 | The plan's first line should be terminating the compromised host |
| `ch09.it05` | Rehearsal B: Full Solo Run on a New Attack Path | `procedural` | Time-boxed prioritization, Interim situation report | ch09.it03, ch09.it04, ch03.it06, ch07.it04 | The next intrusion will follow the same path as the last one |
| `ch09.it06` | Red-Team Your Own Findings | `mixed` | Scoring rubric for timeline, rule, and plan, Adversarial self-review | ch09.it05 | A completed deliverable is a correct one |
