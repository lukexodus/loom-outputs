## Table of Contents: SecEng 05 — Detection Engineering and Incident Response

### Pre-Training: Records, Queries, and Base Rates

- A Log Line Is a Witness Statement
- Programs, Processes, and Who Runs Them
- Addresses, Ports, and Connections
- Principals, Credentials, and Permissions
- From a Blank File: Read, Parse, Keep
- Group, Count, Rank
- Joining Two Log Streams
- The Four Outcomes of an Alert
- Base Rates: Bayes by Counting

### Host Evidence: auditd, eBPF, and Process Trees

- How a Command Becomes a Process
- Reassembling One auditd Event
- Who Really Did It: uid, euid, auid
- Names Lie: comm, argv, exe, and File Hash
- eBPF Events and Sensor Blind Spots
- Build a Process Tree From Shuffled Events
- Intrusion Shapes: Web Service to Reverse Shell
- Persistence and Tampering: What Outlives the Process

### Cloud Evidence: API Audit Logs and AssumeRole Trails

- Every Cloud Action Is an API Call
- Users, Roles, and Policy Decisions
- AssumeRole and Temporary Credentials
- Walking an AssumeRole Chain in Code
- Where Host Meets Cloud: Instance Credentials
- Attacker Behavior in API Trails
- What the Trail Omits and Delays

### Network Evidence: DNS and Encrypted Egress

- Names Before Connections: DNS Query Logs
- Flow Records: Conversations Without Content
- What TLS Hides and What It Shows
- Fingerprinting the Client Handshake
- Beaconing: Finding Rhythm in Time Gaps
- DNS as a Smuggling Channel
- Volume and Rarity: Spotting Exfiltration

### Correlation, Timelines, and Root Cause

- One Clock for Three Sources
- A Shared Schema for Unlike Records
- Pivot Keys Across Host, Cloud, and Network
- From Anchor Event to Timeline
- Observed, Inferred, Unknown
- Root Cause Versus Entry Point
- Naming Behaviors: Tactics, Techniques, Procedures
- Drill: One Timeline From Three Raw Sources

### Detection as Code and the Pyramid of Pain

- Why Yesterday's Blocklist Misses Today
- The Pyramid of Pain as a Trade-off
- Finding the Behavior the Attacker Cannot Skip
- Write Your First Rule: Select, Exclude, Explain
- Sequence Rules: Linking Steps by Entity and Time
- Detections as Software: Tests and Rollout
- Break Your Own Rule: Evasion Mutations

### Alert Fatigue, Baselines, and False-Positive Bounds

- The Analyst's Daily Budget
- What You Count Changes the Base Rate
- Measuring Normal: Baselines and First-Seen
- Choosing a Threshold
- Bounding False Positives Honestly
- Tuning Without Going Blind
- More Logs, Less Signal

### Engineering Streaming Detection Pipelines

- From Batch Script to Event Stream
- Parse, Validate, Enrich
- Windows Over an Endless Stream
- Late and Out-of-Order Events
- Bounded State and Slow Attackers
- Crashes, Replays, and Duplicate Alerts
- Build and Replay a Streaming Detector
- Watching the Watcher

### Containment, Eradication, and Recovery Decisions

- Response Phases and Declaring an Incident
- Before You Touch It: Volatile Evidence
- Host Containment Options and Side Effects
- Containing Stolen Cloud Credentials
- Sequencing the Containment Plan
- Rehearsal: A Production Role Under Pressure
- Eradication: Removing Every Foothold
- Recovery, Exit Criteria, and Learning

### Unseen Intrusion Rehearsals

- Cold Triage of an Unseen Dump
- Rehearsal A: Timeline and Root Cause
- Rehearsal A: Rule, Bounds, and Evasion Report
- Rehearsal A: Containment and Eradication Plan
- Rehearsal B: Full Solo Run on a New Attack Path
- Red-Team Your Own Findings
