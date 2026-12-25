## Chapter 0 Synthesis: Pre-Training: Records, Queries, and Base Rates

This chapter is one chain: **someone or something acts → a component records part of it → you query the records → a rule raises an alert → you judge how far to trust it.** You can lose information or add a wrong assumption at every step.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Actor holds or copies a credential"] --> P["System accepts it as a principal"]
    P --> PR["Process runs as that principal: PID, PPID, auid, euid"]
    PR --> C["Action on a resource: allowed or denied"]
    PR --> N["Process listens or connects: address and port"]
    C --> E["Event happens"]
    N --> E
    E --> L["Seen, selected, written, delivered"]
    L --> R["Log records you can read"]
    R --> F["Read, parse, keep"]
    F --> G["Group, count, rank"]
    F --> J["Join: key first, time second"]
    G --> D["Rule: alert or stay silent"]
    J --> D
    D --> O["Compare with truth: TP, FP, FN, TN"]
    O --> M["Recall, FPR, precision"]
    B["Prevalence: how rare attacks are"] --> M
    D --> I["Investigate the alert"]
    I --> R
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first to ask | Use the second to ask | Failure if you swap them |
| --- | --- | --- | --- |
| **Event** vs **log record** | What happened? | What did one component report? | You treat a partial claim as the whole story. |
| **Program** vs **process** | Which file holds the instructions? | Which live run did this? | You delete a file and assume the running process stopped. |
| **`auid`** vs **`euid`** | Who logged in? | Whose powers are in use now? | You blame root and lose the account that logged in. |
| **IP address** vs **port** | Where was it delivered? | Which program's traffic is it on that host? | You treat port 443 as proof of the protocol, or an address as proof of a person. |
| **Principal** vs **actor** | Which identity did the system accept? | Who really held the credential? | You accuse the account owner on the strength of a login. |
| **Accepted credential** vs **permission check** | Was the identity claim accepted? | Was this action on this resource allowed? | You read a denied action as "they never got in." |
| **Group** vs **join** | What does each X do, across many records? | Which records in two streams belong together? | You count before matching correctly, or link records by time alone. |
| **Rare** vs **malicious** | How unusual is this in what I counted? | Did it cause or attempt harm? | You chase harmless oddities and ignore common attacks. |
| **Precision** vs **recall** | Of my alerts, how many were real? | Of the attack records, how many did I catch? | A noisy rule looks good because it misses little. |
| **FPR** vs **share of alerts that are false** ($1-P$) | Of benign events, how many alerted? | Of alerts, how many were benign? | You hear "0.5% FPR" and expect 99.5% of alerts to be real. |

### Interleaved Practice Set

Try each one before opening the answer.

> [!question] Problem 1: Three witnesses  
> On `web1`, account `dana` has UID 1002.
>
> 
>
```json
{"ts":"2026-03-04T02:14:07Z","source":"auth","host":"web1","result":"success","user":"dana","src_ip":"203.0.113.24","src_port":51844,"dst_port":22}
{"ts":"2026-03-04T02:16:30Z","source":"process","host":"web1","pid":4410,"ppid":4402,"auid":1002,"euid":0,"exe":"/tmp/sshd"}
{"ts":"2026-03-04T02:16:31Z","source":"network","host":"web1","pid":4410,"action":"listen","port":4444}
```
>
> 1. What can you claim about Dana?
> 2. What deserves a closer look, and why?
> 3. Name two things these records do not show.

> [!check]- Answer & Why
>
> 1. A credential for the account `dana` was accepted from `203.0.113.24`. The process record also traces PID 4410 to a login by UID 1002. Neither shows that Dana herself was at the keyboard.
> 2. Several things:
>    - `/tmp/sshd` has a familiar name in an unusual path.
>    - `auid` 1002 with `euid` 0 means a process from Dana's login is using root's powers. That could come from a set-user-ID file or a switch to root, and it may be legitimate.
>    - The `listen` record is direct evidence that PID 4410 was waiting for callers on port 4444. The port number alone does not tell you the protocol.
> 3. Examples: whether anyone connected to port 4444, how root powers were obtained, what parent PID 4402 is, what `/tmp/sshd` contains, or whether Dana's credential had been copied.
>
> **Why:** Each record supports a narrow claim. Together they justify investigating, not a verdict.

> [!question] Problem 2: The join that runs without errors  
> You want each connection matched to a process that started on the same host **no more than 60 seconds earlier**. Here `ts` is in seconds since 1970, and every record has one. Find the faults.
>
> 
>
```python
index = {}
for p in processes:
    index[p["pid"]] = p

for c in connections:
    p = index.get(c.get("pid"))
    if p and p["ts"] - c["ts"] <= 60:
        print(c["host"], c["pid"], p.get("exe"))
```

> [!check]- Answer & Why  
> There are four faults:
>
> 1. **The key lacks the host.** PID 4410 on `web1` has nothing to do with PID 4410 on `web2`.
> 2. **Later records overwrite earlier ones.** PIDs can be reused, so each key needs a list.
> 3. **The time test is backwards.** For any process that started before the connection, `p["ts"] - c["ts"]` is zero or negative, so it passes however old it is.
> 4. **Unmatched connections vanish.** You cannot tell how much the join failed to explain.
>
> 
>
```python
index = {}
for p in processes:
    key = (p.get("host"), p.get("pid"))
    if None in key:
        continue
    if key not in index:
        index[key] = []
    index[key].append(p)

unmatched = 0
for c in connections:
    key = (c.get("host"), c.get("pid"))
    matched = False
    for p in index.get(key, []):
        gap = c["ts"] - p["ts"]
        if 0 <= gap <= 60:
            print(c["host"], c["pid"], p.get("exe"), gap)
            matched = True
    if not matched:
        unmatched += 1
print("unmatched:", unmatched)
```
>
> **Why the limit still matters:** a long-running service that connects an hour after starting will be unmatched. That is a consequence of your rule, not proof that no process made the connection.

> [!question] Problem 3: "It's 99.5% accurate"  
> A rule checks 200,000 process events a day, and 20 are attacks. Recall is 90% and FPR is 0.5%. A colleague says the rule is excellent because about 99.5% of its decisions are correct.
>
> 1. Find TP, FN, FP, TN and precision.
> 2. What is wrong with the colleague's argument?
> 3. A second condition removes 90% of the false alerts but also loses 2 true alerts. What are the new recall and precision?

> [!check]- Answer & Why
>
> 1. The benign events number $200{,}000 - 20 = 199{,}980$.
>    - TP $= 0.90 \times 20 = 18$
>    - FN $= 2$
>    - FP $= 0.005 \times 199{,}980 \approx 1{,}000$
>    - TN $\approx 198{,}980$
>    - Precision $\approx 18 / 1{,}018 \approx 1.8\%$
> 2. The share of correct decisions, $(TP + TN)/\text{all}$, is dominated by the huge number of benign events. A rule that never alerts would be correct 99.99% of the time and catch nothing.
> 3. TP $= 16$ and FP $\approx 100$.
>    - Recall $= 16/20 = 80\%$
>    - Precision $\approx 16/116 \approx 13.8\%$
>
> **Why:** Precision improved because the condition removed proportionally more false alerts than true ones. The price is two more missed attacks. Whether that trade is acceptable depends on what those attacks are and whether another rule covers them.

> [!question] Problem 4: Two noisy addresses and one quiet host  
> In one hour of failed logins:
>
> - `198.51.100.7` has 40 failures against 40 different accounts.
> - `203.0.113.9` has 40 failures against 1 account.
>
> Also, `web3` normally sends a heartbeat record every minute. Its last record of any kind is from 02:59, but it is now 03:30 and other hosts are still reporting.
>
> 1. What grouping separates the two addresses? Write the loop over `failures`.
> 2. Can you say there were no failed logins on `web3` after 03:00?

> [!check]- Answer & Why
>
> 1. Group by source address and count the **different** accounts.
>
> 
>
```python
users_by_ip = {}
skipped = 0
for e in failures:
    ip = e.get("src_ip")
    user = e.get("user")
    if ip is None or user is None:
        skipped += 1
        continue
    if ip not in users_by_ip:
        users_by_ip[ip] = set()
    users_by_ip[ip].add(user)

for ip, users in users_by_ip.items():
    print(ip, len(users))
print("skipped:", skipped)
```
>
> A plain failure count gives 40 for both. The distinct count gives 40 and 1. The first pattern fits trying many accounts, and the second fits repeated guessing or a program retrying an outdated password. Neither is proven. One address may also be shared by many people or relay traffic for someone else.
>
> 2. No. Heartbeats should have arrived and did not, so there is a break somewhere. The host, the logging component, or delivery could have failed. Report "no visibility for `web3` after 02:59," not "no activity."

### Novel Transfer Challenge

> [!question] The backup key  
> A service account, `backup-bot`, uploads backups to cloud storage from host `backup1`, normally at about 01:00. Office machines reach the internet through a router, so they all share the public address `198.51.100.20`.
>
> **Storage service log**
>
| ID | Time (UTC) | Action | Result | Source |
| --- | --- | --- | --- | --- |
| S1 | 13:42:05 | read | allow | `198.51.100.20:40112` |
| S2 | 13:50:40 | read | allow | `203.0.113.77:55013` |
| S3 | 13:51:02 | delete | deny | `203.0.113.77:55020` |
>
> All three name `backup-bot` as the principal.
>
> **Router log:** 13:42:04, inside `10.0.0.5:52210` was sent out as `198.51.100.20:40112`.
>
> **`backup1` logs:**
>
> - `10.0.0.5` is `backup1`.
> - At 13:42:04, PID 2290 connected from port 52210 to the storage service.
> - PID 2290 started at 13:42:02 with `auid` 1007 and `exe` `/usr/bin/python3`.
>
> 1. How far can you trace S1? Why is matching on time and public address not enough?
> 2. What do S2 and S3 suggest? What action follows?
> 3. A proposed rule alerts on any `backup-bot` request from outside the office address. Assume 1,000,000 such account requests, 1 in 10,000 of them malicious, recall 60% and FPR 0.1%. What is the precision? Which attacks does it miss by design?

> [!check]- Answer & Why  
> **1. Tracing S1**  
> Every office machine shares `198.51.100.20`, so address plus time could match any of them. The router log supplies a much stronger key:
>
> S1 public `address:port` → router entry → `10.0.0.5:52210` → PID 2290 on `backup1` → process record with `auid` 1007.
>
> Time then confirms the order: process start, connection, request. This supports "a Python process on `backup1`, traced to account 1007, very likely made this read." It does not show which script ran (`python3` is only the interpreter), who controlled account 1007, or whether the read was authorized work. A read at 13:42 is outside the usual pattern and worth checking.
>
> **2. S2 and S3**  
> The `backup-bot` credential was accepted from an address outside the office. A copied credential is a leading explanation, though you should rule out a legitimate new location. S3's `deny` means that this one delete was refused. It does not mean the caller lacks other permissions.
>
> Revoke or replace the credential through your response process, and preserve the records. Shutting down `backup1` alone would not stop someone using a copy elsewhere. Also check what S2 read, and review other requests by this account.
>
> **3. The rule**
>
> - Malicious requests: 100, so TP $= 60$.
> - Benign requests: 999,900, so FP $\approx 1{,}000$.
> - Precision $\approx 60/1{,}060 \approx 5.7\%$.
>
> By design, it misses any misuse that comes from the office address, including an attacker operating through `backup1` or another office machine. If S1 turns out to be malicious, it is a false negative for this rule. Catching it needs a different signal, such as an unusual action or time, or the process chain on the host. Each of those needs its own precision and recall check.
