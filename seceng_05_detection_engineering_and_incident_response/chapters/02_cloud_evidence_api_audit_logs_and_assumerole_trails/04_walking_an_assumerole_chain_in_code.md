## Walking an AssumeRole Chain in Code

### Advance Organizer

**Goal.** Write code that starts at any API call and walks back through each `AssumeRole` record to the first credential used.

**When to use it.** An audit record shows a temporary credential doing something suspicious, and you need to know where that credential came from.

**Refreshers**

- **ch02.it03:** `AssumeRole` gives a caller accepted by a role's trust policy a temporary credential (key ID, secret, session token, expiry) for acting as that role.
- **ch00.it07:** Joining log streams means matching records on a shared join key, usually within a time bound.

**Terms used here**

| Term | Meaning |
| --- | --- |
| CloudTrail | The API audit log of Amazon Web Services (AWS) |
| Account | A separate AWS container for resources, identified by 12 digits, with its own log |
| STS | Security Token Service, the AWS service that issues temporary credentials |
| Access key ID | The public identifier of a credential. It appears in logs; the secret does not |
| `AKIA…` / `ASIA…` | Key ID prefixes for a long-term key / a temporary key |
| ARN | Amazon Resource Name, the full text name of a user, role, or session |
| `a.b.c` | Field `c` inside `b` inside `a` in a nested record |

> [!question] Entry Prediction  
> An alert shows this call:
>
> `13:31:55 GetSecretValue by …:assumed-role/AuditAdmin/priya`
>
> Your log holds two earlier successful calls that produced that exact name:
>
| Time | Call | Made by |
| --- | --- | --- |
| 13:09:12 | `AssumeRole` AuditAdmin, session name `priya` | role session `DeployRole/deploy` |
| 13:20:00 | `AssumeRole` AuditAdmin, session name `priya` | user `priya` |
>
> A colleague's rule is "take the most recent matching `AssumeRole` before the alert." Whom does it blame? Would you act on that?

> [!check]- Answer & Why  
> It picks 13:20:00 and blames user `priya`. In the data below, that is wrong.
>
> The role name says which **permissions** were in use. The session name is text the caller typed. Neither is unique, so neither links a call to the record that created its credential. You need a value that is new for every issued credential: the access key ID.

---

### Conceptual Why + Worked Example

#### The one link that matters

**Issued-key linkage** is the match between two fields in different records:

- The record that **creates** a credential stores its ID in `responseElements.credentials.accessKeyId`.
- Every record **made with** that credential stores the same ID in `userIdentity.accessKeyId`.

This works because CloudTrail keeps the AssumeRole response in the log, leaving out the secret access key. [aws.amazon.com](https://docs.aws.amazon.com/IAM/latest/UserGuide/cloudtrail-integration.html)

You have done this before. It is the ancestry walk from ch01.it06, with keys in place of process IDs.

| Process tree | Credential chain |
| --- | --- |
| A process's PID | The issued key |
| Its parent PID | The key that made the `AssumeRole` call |
| Index: PID → record | Index: issued key → issuing record |
| Walk up until no parent is found | Walk back until no issuing record is found |

#### Step 1: Read the raw records

These are trimmed records. Real ones have many more fields, and real key IDs are 20 characters long.

```json
{"eventID": "E5", "eventTime": "2026-12-24T13:31:55Z", "eventName": "GetSecretValue",
 "userIdentity": {"type": "AssumedRole",
   "arn": "arn:aws:sts::222222222222:assumed-role/AuditAdmin/priya",
   "accessKeyId": "ASIA_X9"}}
```

```json
{"eventID": "E3", "eventTime": "2026-12-24T13:09:12Z", "eventName": "AssumeRole",
 "userIdentity": {"type": "AssumedRole",
   "arn": "arn:aws:sts::111111111111:assumed-role/DeployRole/deploy",
   "accessKeyId": "ASIA_M2"},
 "requestParameters": {"roleArn": "arn:aws:iam::222222222222:role/AuditAdmin",
   "roleSessionName": "priya"},
 "responseElements": {"credentials": {"accessKeyId": "ASIA_X9",
   "expiration": "Dec 24, 2026, 2:09:12 PM"}}}
```

E5 **used** `ASIA_X9`. E3 **issued** `ASIA_X9`. So E3 is where E5's credential came from, and E3 was itself made with `ASIA_M2`.

#### Step 2: Notice the chaining

E3's caller is already a role session (`type: AssumedRole`). **Role chaining** means using one role session's credential to assume another role. Each hop is one more link to walk.

A chained session lasts at most one hour. Each new session gets its own expiry, so a child can outlive its parent. Here `ASIA_M2` expires at 14:03:40, but `ASIA_X9`, which it created, expires at 14:09:12. [aws.amazon.com](https://aws.amazon.com/ru/premiumsupport/knowledge-center/iam-role-chaining-limit/)

Repeating the same lookup gives this picture. The walk goes **right to left**.

```mermaid
flowchart LR
  D["AKIA_DANA<br/>long-term key of user dana"] -->|"E1 issues"| A["ASIA_7Q<br/>BuildRole/build-4411"]
  A -->|"E2 issues"| B["ASIA_M2<br/>DeployRole/deploy"]
  B -->|"E3 issues"| C["ASIA_X9<br/>AuditAdmin/priya"]
  C -->|"used by"| S["E5 GetSecretValue"]
  P["AKIA_PRIYA<br/>long-term key of user priya"] -->|"E4 issues"| K["ASIA_K4<br/>AuditAdmin/priya"]
  K -->|"used by"| L["E6 ListSecrets"]
```

Two different keys carry the label `AuditAdmin/priya`. Only one of them leads to Priya.

#### Step 3: The whole file

Save this as `trail.jsonl`, one record per line. It is deliberately out of time order.

```json
{"eventID":"E4","eventTime":"2026-12-24T13:20:00Z","eventName":"AssumeRole","userIdentity":{"type":"IAMUser","arn":"arn:aws:iam::111111111111:user/priya","accessKeyId":"AKIA_PRIYA"},"requestParameters":{"roleArn":"arn:aws:iam::222222222222:role/AuditAdmin","roleSessionName":"priya"},"responseElements":{"credentials":{"accessKeyId":"ASIA_K4","expiration":"Dec 24, 2026, 2:20:00 PM"}}}
{"eventID":"E2","eventTime":"2026-12-24T13:03:40Z","eventName":"AssumeRole","userIdentity":{"type":"AssumedRole","arn":"arn:aws:sts::111111111111:assumed-role/BuildRole/build-4411","accessKeyId":"ASIA_7Q"},"requestParameters":{"roleArn":"arn:aws:iam::111111111111:role/DeployRole","roleSessionName":"deploy"},"responseElements":{"credentials":{"accessKeyId":"ASIA_M2","expiration":"Dec 24, 2026, 2:03:40 PM"}}}
{"eventID":"E5","eventTime":"2026-12-24T13:31:55Z","eventName":"GetSecretValue","userIdentity":{"type":"AssumedRole","arn":"arn:aws:sts::222222222222:assumed-role/AuditAdmin/priya","accessKeyId":"ASIA_X9"},"responseElements":null}
{"eventID":"E3","eventTime":"2026-12-24T13:09:12Z","eventName":"AssumeRole","userIdentity":{"type":"AssumedRole","arn":"arn:aws:sts::111111111111:assumed-role/DeployRole/deploy","accessKeyId":"ASIA_M2"},"requestParameters":{"roleArn":"arn:aws:iam::222222222222:role/AuditAdmin","roleSessionName":"priya"},"responseElements":{"credentials":{"accessKeyId":"ASIA_X9","expiration":"Dec 24, 2026, 2:09:12 PM"}},"sharedEventID":"S1"}
{"eventID":"E1","eventTime":"2026-12-24T13:01:07Z","eventName":"AssumeRole","userIdentity":{"type":"IAMUser","arn":"arn:aws:iam::111111111111:user/dana","accessKeyId":"AKIA_DANA"},"requestParameters":{"roleArn":"arn:aws:iam::111111111111:role/BuildRole","roleSessionName":"build-4411"},"responseElements":{"credentials":{"accessKeyId":"ASIA_7Q","expiration":"Dec 24, 2026, 2:01:07 PM"}}}
{"eventID":"E3b","eventTime":"2026-12-24T13:09:12Z","eventName":"AssumeRole","userIdentity":{"type":"AWSAccount","accountId":"111111111111"},"requestParameters":{"roleArn":"arn:aws:iam::222222222222:role/AuditAdmin","roleSessionName":"priya"},"responseElements":{"credentials":{"accessKeyId":"ASIA_X9","expiration":"Dec 24, 2026, 2:09:12 PM"}},"sharedEventID":"S1"}
{"eventID":"E6","eventTime":"2026-12-24T13:33:10Z","eventName":"ListSecrets","userIdentity":{"type":"AssumedRole","arn":"arn:aws:sts::222222222222:assumed-role/AuditAdmin/priya","accessKeyId":"ASIA_K4"},"responseElements":null}
```

E3 and E3b are **one call logged twice**. A cross-account assumption is recorded in both the caller's account and the role's account, and the two copies share a `sharedEventID`. For an IAM user or role caller, the role account's copy identifies the calling account and principal. It does not give the caller's access key. [aws.amazon.com](https://docs.aws.amazon.com/IAM/latest/UserGuide/cloudtrail-integration.html)[aws.amazon.com](https://aws.amazon.com/blogs/security/aws-cloudtrail-now-tracks-cross-account-activity-to-its-origin)

#### Step 4: The walker

```python
import json
from datetime import datetime

def used_key(rec):                       # key that MADE this call
    return rec.get("userIdentity", {}).get("accessKeyId")

def issued_key(rec):                     # key this call CREATED, if any
    response = rec.get("responseElements") or {}   # "or {}" handles null
    return response.get("credentials", {}).get("accessKeyId")

def event_time(rec):
    return datetime.strptime(rec["eventTime"], "%Y-%m-%dT%H:%M:%SZ")

def expiry_time(rec):                    # expiry uses a different text format
    text = rec["responseElements"]["credentials"]["expiration"]
    return datetime.strptime(text, "%b %d, %Y, %I:%M:%S %p")

records = []
with open("trail.jsonl") as f:
    for line in f:
        records.append(json.loads(line))

# Pass 1: index every issuing record, so file order does not matter
issued_by = {}
for rec in records:
    child = issued_key(rec)
    if child is None:
        continue
    # Never let a copy with no caller key overwrite one that has it
    if child not in issued_by or used_key(rec):
        issued_by[child] = rec

# Pass 2: walk backward from one event
def walk(event):
    hops = []
    seen = []                            # guards against looping on bad data
    later = event
    key = used_key(event)
    while key in issued_by and key not in seen:
        issue = issued_by[key]
        if not event_time(issue) <= event_time(later) <= expiry_time(issue):
            print("WARNING: time bounds fail for", key)
        hops.append(issue)
        seen.append(key)
        later = issue
        key = used_key(issue)            # step to the parent credential
    return hops, key

def verdict(root):
    if root is None:
        return "STOPPED: record names no caller key"
    if root.startswith("AKIA"):
        return "ROOT: long-term key " + root
    return "UNRESOLVED: no issuing record for " + root

for rec in records:
    if rec["eventID"] == "E5":
        hops, root = walk(rec)
        for hop in hops:
            print(hop["eventID"], issued_key(hop), "<- issued with", used_key(hop))
        print(verdict(root))
```

Output:

```text
E3 ASIA_X9 <- issued with ASIA_M2
E2 ASIA_M2 <- issued with ASIA_7Q
E1 ASIA_7Q <- issued with AKIA_DANA
ROOT: long-term key AKIA_DANA
```

**Why each design choice matters**

- **Index first, then walk.** A parent record may appear after its child in the file.
- **The duplicate guard.** With a plain `issued_by[child] = rec`, E3b overwrites E3 and the walk stops after one hop.
- **Match on the field, not the call name.** Other STS calls that return temporary keys get indexed too.
- **Three verdicts.** Running out of records is different from reaching a long-term key.

**What you may conclude:** the first credential used was Dana's long-term key. This does **not** show that Dana made the calls. Someone else may hold that key.

#### A label that survives the hops: source identity

**Source identity** is an optional value set when a role is first assumed. It carries through role chaining and cannot be changed once set. Later records show it at `userIdentity.sessionContext.sourceIdentity`. [aws.amazon.com](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_control-access_monitor.html)

A role's trust policy can force it to equal the caller's user name:

```json
{"Version": "2012-10-17", "Statement": [{
  "Effect": "Allow",
  "Principal": {"AWS": "arn:aws:iam::111111111111:user/dana"},
  "Action": ["sts:AssumeRole", "sts:SetSourceIdentity"],
  "Condition": {"StringLike": {"sts:SourceIdentity": "${aws:username}"}}
}]}
```

With this on `BuildRole`, E5 would carry `"sourceIdentity": "dana"` despite its `priya` session name. Later roles in the chain must also permit `sts:SetSourceIdentity`, or the hop is denied.

| Source identity tells you | It does not tell you |
| --- | --- |
| A label attached at the start of the chain | That the label is true, if no policy restricts its value |
| With the condition above, which user's credential started it | Who was holding that credential |

#### From walker to detector

In a stream (a loop over records as they arrive), you can carry the root and path **forward** at the moment each key is issued:

```python
live = {}   # issued key -> (root key, list of roles, expiry)
for rec in sorted(records, key=event_time):
    key = used_key(rec)
    root, roles, _ = live.get(key, (key, [], None))
    child = issued_key(rec)
    if rec["eventName"] == "AssumeRole" and child and key:
        role = rec["requestParameters"]["roleArn"].split("/")[-1]
        live[child] = (root, roles + [role], expiry_time(rec))
    # here: test (root, roles) against your rule
```

An expired entry can be dropped, because its children already hold their own copy of the history. This needs the parent processed before the child. If `root` still starts with `ASIA`, mark the result unresolved and recheck it with more records.

Now choose what the rule should test.

| Rule keyed on | How an attacker evades it |
| --- | --- |
| Source IP address | Connects from another address |
| Session name | Types a different name |
| Issued key ID | Calls `AssumeRole` again and gets a new one |
| File hash of their tool | Changes one byte |
| Root-to-role path never seen before | Must find a route your organization already uses, which is harder |

Blocklists of hashes and addresses still help you search for **this** incident. They make weak long-term detections.

**Base rates.** These numbers are illustrative: 200,000 role-session events a day, of which 40 are malicious.

| Rule | False positive rate | Alerts | Precision if all 40 are caught |
| --- | --- | --- | --- |
| Any chain of 2 or more roles | 5% | 40 + 9,998 = 10,038 | $40/10038 \approx 0.4\%$ |
| Path absent from a trusted baseline | 0.02% | 40 + about 40 = about 80 | about 50% |

Chaining is often normal automation, so flagging all of it buries the analyst. The baseline rule has its own blind spot: if the attacker follows a familiar path, its recall for that attack is zero. Build the baseline from a period you have reason to believe was clean.

---

### Faded Example

You walked **back** to the root. To contain the incident, now walk **forward**: every key descended from `AKIA_DANA`.

> [!question] Fill blanks 1–3, then order the response
>
> 
>
```python
children = {}                      # parent key -> keys it was used to issue
for child, rec in issued_by.items():
    parent = used_key(rec)
    if parent is None:
        continue
    # setdefault: get this entry's list, creating an empty one if needed
    children.setdefault(__(1)__, []).append(child)

def descendants(root_key):
    found = [root_key]
    i = 0
    while i < len(found):
        for child in children.get(__(2)__, []):
            if child not in found:
                found.append(child)
        i = i + 1
    return found

tainted = descendants("AKIA_DANA")
activity = [r for r in records if __(3)__]
```
>
> **4.** AWS can deny all sessions of a role that were issued before a chosen time. In what order would you handle `AKIA_DANA`, `AuditAdmin`, `BuildRole`, and `DeployRole`?

> [!check]- Answer & Why
>
> 1. `parent`. You look children up by their parent.
> 2. `found[i]`. Expand each discovered key in turn, so grandchildren are reached.
> 3. `used_key(r) in tainted`. Activity is defined by which key made the call.
>
> `tainted` is `['AKIA_DANA', 'ASIA_7Q', 'ASIA_M2', 'ASIA_X9']`. The activity is E1, E2, E3, and E5. Priya's E4 and E6 stay out.
>
> **4. Order:** `AKIA_DANA` → `BuildRole` → `DeployRole` → `AuditAdmin`.
>
> - Deactivate the long-term key first, so it cannot start new chains. Deactivation is reversible. It does not end sessions already issued, which remain valid until they expire.
> - Then [revoke role sessions](https://docs.aws.amazon.com/console/iam/immediate-session-revoke), **parents before children**. If you revoke the child role first, a live parent can issue a fresh child after your cutoff time.
> - Policy changes can take a few minutes to apply. Rerun the forward walk and check for keys issued after your cutoff.  
>   [aws.amazon.com](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_control-access_disable-perms.html)  
>   **Cost:** revocation is per role, not per attacker. Priya's `ASIA_K4` is also cut off, and she must assume the role again. Warn the owners of automated jobs that use these roles.
>
> Taint follows a **credential**. Any legitimate work Dana did with that key will appear too, so review the list before drawing conclusions about each event.

---

### Boundary Conditions & Failure Modes

| What you see | Why | What to do |
| --- | --- | --- |
| Caller is `type: AWSAccount`, with no key | You hold only the role account's copy | Get the caller account's record with the same `sharedEventID` |
| `ASIA` key with no issuing record | The record is outside your time window, account set, or region set | Widen collection; report "unresolved" |
| Chain begins at `AssumeRoleWithSAML` or `AssumeRoleWithWebIdentity` | An outside sign-in system vouched for the caller, so no AWS key made the call | Continue in that system's sign-in log |
| Caller is an AWS service | The service assumed the role itself | Find what configured the service to use that role |
| `AssumeRole` with an `errorCode` | No credential was issued, so there is no link | Keep it as evidence of an attempt |

A denied cross-account attempt does not appear in the target account's log. Search the caller's account for it. [aws.amazon.com](https://docs.aws.amazon.com/IAM/latest/UserGuide/cloudtrail-integration.html)

**More logs are not automatically more signal.** If your pipeline drops nested `responseElements`, you can store billions of records and be unable to walk one chain. Before trusting a pipeline, assert that both key fields survive on a known test chain.

**Collect every region.** STS requests to the shared global address are logged in the US East (N. Virginia) region, while region-specific addresses log in their own region. [aws.amazon.com](https://docs.aws.amazon.com/IAM/latest/UserGuide/cloudtrail-integration.html)

**Browser sessions.** [Unverified] Activity from the AWS web console may show temporary keys that match no `AssumeRole` record you hold. Test this in your own account before relying on the walk there.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> All users and roles below are new to you.
>
| ID | Time | Call | Used key (session) | Role and session name requested | Issued key |
| --- | --- | --- | --- | --- | --- |
| F1 | 10:00:05 | AssumeRole | `AKIA_RAFA` (user rafa) | ReadOnly, `rafa` | `ASIA_A1` |
| F2 | 10:04:00 | AssumeRole | `AKIA_JO` (user jo) | CiRunner, `nightly` | `ASIA_B7` |
| F3 | 10:06:30 | AssumeRole | `ASIA_B7` (CiRunner/nightly) | DataExport, `rafa` | `ASIA_C3` |
| F4 | 10:07:00 | AssumeRole | `ASIA_A1` (ReadOnly/rafa) | DataExport, `rafa` | none (`AccessDenied`) |
| F5 | 10:15:00 | DeleteBucket | `ASIA_C3` (DataExport/rafa) |  |  |
| F6 | 10:16:00 | GetSecretValue | `ASIA_Z0` (ReadOnly/ops) |  |  |
>
> 1. What is the first credential behind F5, and behind F6?
> 2. Does F5 show that Rafa deleted the bucket?
> 3. Without looking back, write `report(event)`. It should call `walk` and return the root key, the role names in order from first to last, and `"resolved"` or `"unresolved"`.

> [!check]- Answer & Why  
> **1.** F5: `ASIA_C3` ← F3 ← `ASIA_B7` ← F2 ← `AKIA_JO`. F6: `ASIA_Z0` has no issuing record, so it is **unresolved**. It is not a root.
>
> **2.** No. The name `rafa` was typed by whoever held the CiRunner session. F4 used the same name but issued nothing, so F5 cannot descend from it. F4 is still worth investigating as a separate attempt.
>
> **3.** One solution:
>
> 
>
```python
def report(event):
    hops, root = walk(event)
    roles = []
    for hop in reversed(hops):
        roles.append(hop["requestParameters"]["roleArn"].split("/")[-1])
    if root is not None and root.startswith("AKIA"):
        status = "resolved"
    else:
        status = "unresolved"
    return root, roles, status
```
>
> F5 gives `("AKIA_JO", ["CiRunner", "DataExport"], "resolved")`. F6 gives `("ASIA_Z0", [], "unresolved")`.
>
> Reversing matters because `walk` collects the newest hop first. The `None` check must come before `startswith`, or the code crashes on a record with no caller key.
>
> This function covers chains rooted at a long-term user key. An outside sign-in root would need its own status.

> [!question] Transfer: the host enters the picture  
> Return to the Dana incident. A build server's audit log shows the following, one second before E1:
>
> 
>
```text
type=SYSCALL msg=audit(1798117266.412:8841): syscall=59 success=yes ppid=6120 pid=6177 auid=4294967295 uid=998 exe="/usr/local/bin/aws"
type=EXECVE  msg=audit(1798117266.412:8841): argc=7 a0="aws" a1="sts" a2="assume-role" a3="--role-arn" a4="arn:aws:iam::111111111111:role/BuildRole" a5="--role-session-name" a6="build-4411"
```
>
> Syscall 59 is `execve` on this machine type. The ancestry is: build service → `bash` (pid 6120, input and output on one network socket) → `aws`. Dana's long-term key sits in a file on this server.
>
> A colleague says, "Power off the server now. That ends it." Do you agree? Give your sequence.

> [!check]- Answer & Why  
> **Do not power off as the first step.**
>
> - It does not cancel any key. AWS checks credentials, not whether this server is running. An attacker who has copied the key strings can present them from elsewhere.
> - It destroys live evidence: the process tree, the open socket, and memory.
> - It tips off the attacker while their cloud access still works.
>
> **The evidence** matches a reverse shell running the AWS command: the `bash` lineage and socket explain *how*, and E1 shows *what it obtained*. The `auid` value 4294967295 means no login ID was set, as is usual for a service. It does not name a person. The command-line text is also self-reported, so the CloudTrail record is your confirmation that the call happened.
>
> **Sequence**
>
| Order | Action | Phase |
| --- | --- | --- |
| 1 | Deactivate `AKIA_DANA` | Contain |
| 2 | Revoke sessions: BuildRole → DeployRole → AuditAdmin | Contain |
| 3 | Cut the server's network access, leave it running, capture processes and memory | Contain and preserve |
| 4 | Change the secret read in E5; find how the shell got in and fix it; rebuild the server; issue a replacement key only if one is truly needed | Eradicate and recover |
| 5 | Rerun the forward walk for new keys | Verify |
>
> Prepare steps 1–3 to run close together. **This order is a judgment, not a law.** If the shell is actively destroying data on the server, isolating it moves to the front.

---

### Retention Anchors

**Decision triggers**

- You see an `ASIA` key on a suspicious call → look for the record that **issued** it.
- The caller is itself `AssumedRole` → it is a chain, so keep walking.
- A cross-account hop has no caller key → match `sharedEventID` in the caller's account.
- You know the root → walk forward before you contain.

**Invariants**

- Issued key on the parent record = used key on every child call.
- A name is a label. A key is a link.
- A root is a credential, not a person.
- Revoke parents before children.

**Error traps**

- Joining on role ARN or session name.
- Treating a missing record as the start of the chain.
- Letting a duplicate with no caller key overwrite the full record.
- Assuming that deactivating a user key, or shutting down a server, ends sessions already issued.
