## Attacker Behavior in API Trails

### Advance Organizer

**Where you are.** This is Chapter 2 of 10, on cloud evidence (unit 23 of 75). You can already connect records. This unit teaches you to say what each call was for.

**What you bring:**

- From ch02.it04: the access key ID issued by an `AssumeRole` record reappears on later records, which lets you follow one actor across roles.
- From ch00.it06: grouping records by a key, counting them and sorting the counts shows who did a lot of something.

**The problem solved.** A trail is a list of operation names. To rebuild an intrusion, you need to turn that list into a story: the attacker looked around, gained power, arranged a way back, and interfered with your records.

This unit uses machine and cloud records only. Network records come later in the course.

> [!question] Entry Prediction  
> A web server's cloud role makes these calls in 11 seconds. All of them only ask for information, and one is refused.
>
> `GetCallerIdentity`, `ListRoles`, `ListUsers`, `ListAttachedRolePolicies`, `ListSecrets` (refused), `DescribeInstances`, `DescribeTrails`
>
> Nothing was created, changed or deleted. Would you (a) ignore this, (b) file it for later, or (c) alert someone now? Write one reason, and predict what kind of call comes next.

> [!check]- Answer & Why  
> **(c) is the defensible choice**, assuming this web server does not normally make these calls.
>
> A web application usually knows which resources it uses, so it has little reason to ask who else exists in the account. These questions are what a newcomer asks: Who am I? Who else is here? What may I do? Who is recording?
>
> Expect an attempt to use the answers next, such as moving to a stronger role or changing permissions. The reads are your chance to act before that happens.

---

### Concrete-to-Abstract Model

#### Concrete: it starts on one machine

The Linux audit log on a web server shows this. The two lines share serial number `9001`, so they describe one event.

```text
type=SYSCALL msg=audit(1797645600.412:9001): syscall=59 success=yes ppid=4120 pid=4177 auid=4294967295 uid=33 euid=33 comm="curl" exe="/usr/bin/curl"
type=EXECVE  msg=audit(1797645600.412:9001): argc=3 a0="curl" a1="-s" a2="http://169.254.169.254/latest/meta-data/iam/security-credentials/app-web-role"
```

The ancestry walk gives `apache2 (812) → sh (4120) → curl (4177)`. A web server started a shell, and the shell asked the instance metadata service for the machine's role credential. The time is 2026-12-19 02:00:00 UTC. (The records are trimmed, and the extra request header that newer metadata settings require is left out.)

#### Concrete: three minutes later, in the cloud

This record comes from AWS CloudTrail, Amazon's cloud API audit log. An **ARN** is the cloud's full, unique name for a thing.

```json
{
  "eventTime": "2026-12-19T02:03:19Z",
  "eventSource": "secretsmanager.amazonaws.com",
  "eventName": "ListSecrets",
  "sourceIPAddress": "203.0.113.50",
  "userIdentity": {
    "type": "AssumedRole",
    "arn": "arn:aws:sts::111122223333:assumed-role/app-web-role/i-0a1b2c3d4e5f67890",
    "accessKeyId": "ASIAEXAMPLEWEB01"
  },
  "errorCode": "AccessDenied"
}
```

The session name `i-0a1b2c3d4e5f67890` is the web server's machine ID. The server's own public address is `198.51.100.10`, but this call came from `203.0.113.50`.

[Inference] The credential read by `curl` was copied off the machine and used elsewhere. The records support this strongly, but the audit log does not show what `curl` received or where it went.

#### Representational: the shape of the intrusion

The later records of this intrusion (listed in the worked example) form this path.

```mermaid
flowchart TD
    V["Web server: curl reads role credential (audit log)"] --> D["DISCOVERY: List and Describe calls with key WEB01"]
    D --> A["AssumeRole into deploy-role, which issues key DEP02"]
    A --> E["ESCALATION: deploy-role gives itself full permissions"]
    E --> P["PERSISTENCE: new user svc-backup with its own access key"]
    P --> L["LOGGING INTERFERENCE: StopLogging"]
    P -. "still works after the server is gone and temporary keys expire" .-> R["Way back in"]
```

#### Abstract: the invariant

Label a call by **what it changes**, not by how alarming its name sounds.

| Label | What the call changes | Typical examples |
| --- | --- | --- |
| Discovery | What the caller **knows** | `List...`, `Describe...`, many `Get...` |
| Escalation | What the caller **can do** | Adding permissions, moving into a stronger role |
| Persistence | **How long**, or by what other route, they can do it | New access key, new user, altered trust policy |
| Logging interference | What **you can see** | `StopLogging`, `DeleteTrail`, narrowing a trail |

Three new terms sharpen this table.

- An **enumeration burst** is many discovery calls from one credential in a short time, well above that credential's **baseline** (what it normally does). Enumeration means listing what exists.
- A **privilege-escalating change** is a stored change to permissions or credentials that leaves the attacker able to do more than before.
- **Cloud-side persistence** is something stored in the cloud account that lets the attacker back in after the first credential expires or the first machine is destroyed.

The last one extends ch01.it08. A cron job or an added SSH key outlives a process. A cloud access key can outlive the whole machine.

---

### Worked -> Faded Practice + Misconception Repair

#### The procedure

Ask all four questions of every call. A call can earn no label, one label or two.

1. Does it only return information? If so, it is discovery. (Reading an actual secret value is more serious, because it can hand over new power.)
2. Does it give the attacker more power? Read the request parameters, not only the name.
3. Does it leave a way back that outlasts the current credential?
4. Does it stop, delete or narrow the recording of activity?

Then check `errorCode`. A refused call shows **intent** but had **no effect**.

#### Worked example

| Time | Key | Call and key detail | Label | Why |
| --- | --- | --- | --- | --- |
| 02:03:11–17 | WEB01 | `GetCallerIdentity`, `ListRoles`, `ListUsers`, `ListAttachedRolePolicies` | Discovery | The caller learns its identity, its neighbors and its permissions. |
| 02:03:19 | WEB01 | `ListSecrets`, **AccessDenied** | Discovery (refused) | It tried to find stored passwords. Nothing was returned. |
| 02:03:21–22 | WEB01 | `DescribeInstances`, `DescribeTrails` | Discovery | It learns which machines exist and how activity is recorded. |
| 02:05:40 | WEB01 | `AssumeRole` → `deploy-role`, session name `ci-deploy`, issues DEP02 | Escalation (a move) | The caller gains a stronger role's permissions. |
| 02:06:30 | DEP02 | `PutRolePolicy` on `deploy-role`: allow all actions on all resources | Escalation (a change) | The role now has far wider permissions, stored in the account. |
| 02:07:05 | DEP02 | `CreateUser` `svc-backup` | Persistence | A new identity now exists. |
| 02:07:09 | DEP02 | `AttachUserPolicy` `AdministratorAccess` to `svc-backup` | Escalation and persistence | The attacker's new identity gets full power. |
| 02:07:12 | DEP02 | `CreateAccessKey` for `svc-backup` | Persistence | A long-term key that does not expire on its own. |
| 02:08:40 | DEP02 | `StopLogging` on `org-trail` | Logging interference | The trail stops recording to its usual destination. |

Two calls deserve a closer look.

- **`AssumeRole` changes no permissions.** It uses a door that was already open: `deploy-role` trusted `app-web-role`. That trust is part of the root cause. The name `ci-deploy` was chosen by the caller, so it proves nothing about who called.
- **`PutRolePolicy` is not automatically hostile.** Adding read access to one reports folder would be routine. "All actions on all resources" is what makes this one escalating.

#### Turning one label into a detection

This is group, count, rank from ch00.it06, applied to a moving 60-second window.

```python
import json
from collections import defaultdict
from datetime import datetime, timedelta

WINDOW = timedelta(seconds=60)
THRESHOLD = 5                      # distinct operations needed to alert
READS = ("List", "Describe", "Get")
recent = defaultdict(list)         # access key ID -> [(time, operation)]
alerted = set()                    # report each key only once

for line in open("trail.jsonl"):   # one record per line, sorted by eventTime
    r = json.loads(line)
    op = r["eventName"]
    if not op.startswith(READS):   # keep only calls that look like reads
        continue
    key = r["userIdentity"].get("accessKeyId", "none")   # grouping key
    now = datetime.fromisoformat(r["eventTime"].replace("Z", "+00:00"))
    recent[key] = [(t, o) for t, o in recent[key] if now - t <= WINDOW]
    recent[key].append((now, op))  # window now holds the last 60 seconds
    distinct = {o for _, o in recent[key]}
    if len(distinct) >= THRESHOLD and key not in alerted:
        alerted.add(key)
        print("enumeration burst", key, sorted(distinct))
```

On the records above it fires at 02:03:19, on the fifth distinct operation. That is more than two minutes before the `AssumeRole`.

#### How noisy would it be?

Assume one day with 1,000 active keys, of which 1 is the attacker's. The rule catches the attacker, and it also fires on 1% of legitimate keys (inventory scripts, or people browsing the web console).

$$
\text{false alerts} = 0.01 \times 999 \approx 10 \qquad \text{precision} = \frac{1}{1 + 10} \approx 9\%
$$

About 10 of every 11 alerts would be false. Now also require that a machine role's call comes from an address other than that machine's. Suppose this cuts the false positive rate to 0.1%:

$$
\text{precision} \approx \frac{1}{1 + 1} = 50\%
$$

The cost is a blind spot. An attacker who runs the calls from the shell on the server passes the address test. These rates are invented for practice, so measure your own.

The burst rule also misses a patient attacker who spaces reads minutes apart.

#### Faded step

A different intrusion, all from one developer's key. A **region** is a separate geographic copy of the cloud's services. A **policy version** is one saved draft of a permission policy, and the default version is the one in force.

| # | Call and key detail | Label |
| --- | --- | --- |
| 1 | `DescribeTrails` | Discovery |
| 2 | `GetAccountAuthorizationDetails` (returns all users, roles and policies) | Discovery |
| 3 | `CreatePolicyVersion` on the caller's own policy: allow everything, set as default | ? |
| 4 | `UpdateAssumeRolePolicy` on `audit-role`: now also trusts account `999988887777`, which is not yours | ? |
| 5 | `UpdateTrail` on `org-trail`: `isMultiRegionTrail` set to `false` | ? |

> [!question] Faded Step  
> Label calls 3, 4 and 5. For each, say what changed: knowledge, power, duration or route, or visibility. Then say why call 2 would slip past the burst rule.

> [!check]- Answer & Why  
> **Call 3: escalation.** The caller's power changed. The name sounds like routine version keeping, but the new default grants everything.
>
> **Call 4: persistence.** The route back changed. An outside account is now trusted to use this role, so the attacker needs no user or key inside your account. They can return for as long as the trust line remains.
>
> **Call 5: logging interference.** Visibility changed. The trail still exists and still runs, but it no longer covers every region, so activity elsewhere is missing from it.
>
> **Call 2** is a single operation that returns a large part of the account's permission setup. A rule that counts five distinct operations sees only one. A large enumeration does not need a burst.

#### Misconception repair: "Read-only calls never matter"

The idea is tempting because a `List` call damages nothing. But harm is not the only reason to watch a call.

- Reads are often how an attacker with a stolen credential learns what it can reach.
- They can come **before** the damage, which gives you time to act.
- Refused reads show someone probing beyond what the role is allowed to do.

The opposite rule, "alert on every `List`", is also wrong. Legitimate tools read constantly. What matters is who is reading, how much, how varied it is and whether that is normal for them.

Two related traps:

- **Blocking the address `203.0.113.50`** stops little for long, because the attacker can switch addresses. The behavior (a server role surveying the account) is harder to disguise, though not impossible.
- **Collecting more logs** would not have labeled these calls. Reading the right fields and knowing the role's baseline did.

#### Rehearsal: a containment decision

**Containment** means cutting off the attacker's ability to act.

> [!question] Predict  
> In the worked example, a teammate says: "Terminate the web server now." What would survive, and what would you do first?

> [!check]- Answer & Why  
> **What survives:** the copied temporary credentials (until they expire or are revoked), the `svc-backup` key, the widened `deploy-role` policy and the stopped trail. Termination would also destroy running processes and other evidence on the server.
>
> **One defensible order:**
>
> 1. Cut the server off from the network but keep it running. This stops the shell from fetching fresh credentials and preserves evidence.
> 2. Turn logging back on, so you can see what happens during cleanup.
> 3. Disable the `svc-backup` key, and make the cloud refuse temporary credentials already issued for both roles.
> 4. Remove the added policy and user, and fix the trust that let `app-web-role` into `deploy-role`.
>
> Steps 2 and 3 should happen within moments of each other. Expect the web application to be disrupted, and tell its owner. How the shell first got onto the server is still unknown from these records.

---

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Without looking back, explain two things. Why can a call that changes nothing be your most useful alert? Why can the same operation name be routine in one record and escalating in another?

> [!check]- Answer & Why  
> A read changes what the attacker knows, and that knowledge can guide the next, damaging step. Catching it can buy time.
>
> An operation name gives the type of action. The request parameters say what was granted, and to whom. `PutRolePolicy` granting one folder and `PutRolePolicy` granting everything share a name but differ in effect.

> [!question] Apply it to a new trail  
> All calls use the long-term access key of user `dana`, from an address never seen for her. `ops-admin` is an existing, powerful user.
>
| # | Call and key detail | Result |
| --- | --- | --- |
| 1 | `ListUsers` | ok |
| 2 | `ListAccessKeys` for `ops-admin` | ok |
| 3 | `CreateLoginProfile` for `ops-admin` (sets a web sign-in password) | ok |
| 4 | `CreateAccessKey` for `ops-admin` | ok |
| 5 | `DeleteTrail` on `org-trail` | AccessDenied |
>
> (a) Label each call. (b) You disable Dana's key. Is the attacker out? (c) Would the burst rule have fired?

> [!check]- Answer & Why  
> **(a)**
>
> - Calls 1 and 2 are discovery. The caller finds users and checks what keys the powerful one has.
> - Calls 3 and 4 are each **escalation and persistence**. No permission was edited, but the attacker now holds credentials for a stronger user, and those work independently of Dana's.
> - Call 5 is **attempted** logging interference. It failed, but it shows intent.
>
> **(b)** No. The `ops-admin` password and new key still work. Remove both, then review everything done with them. Join on the new key's ID, and look for web sign-ins by `ops-admin`.
>
> **(c)** No. There are only two distinct read operations, below the threshold of five. You also need rules for high-risk changes, such as one user creating credentials for another. Administrators do that legitimately too, so compare it with who normally does it.

---

### Retention Anchors

**Core primitives**

- Discovery changes what the caller **knows**.
- Escalation changes what the caller **can do**.
- Persistence changes **how long, or by what route**, they can do it.
- Logging interference changes what **you can see**.

**Causal edges**

- Stolen credential → discovery → informed escalation.
- New credential or altered trust → access survives loss of the first foothold.
- Issued key ID → later records that use it → one connected story.

**Boundary conditions**

- Read the parameters and `errorCode`, not only the operation name.
- One call can carry two labels, and many calls carry none.
- A `Get` that returns a secret is more than looking around.
- Burst rules miss slow reading and single calls that return everything.
- A label describes a call's effect. Deciding it was hostile needs context: caller, address, baseline and the calls around it.
