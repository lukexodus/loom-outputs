## Containing Stolen Cloud Credentials

### Advance Organizer

**Goal.** Given logs showing stolen cloud credentials, write the rule that cuts them off, and predict which old sessions, new sessions and legitimate programs keep working after each action.

**What you already have**

- **ch08.it01:** you declare an incident and capture volatile evidence (memory, live connections) before actions that would destroy it.
- **ch02.it05:** a program on a cloud server can ask the local **instance metadata service** for temporary credentials belonging to the server's role.
- **ch02.it06:** the cloud API audit log (AWS calls it **CloudTrail**) shows which credential made each call, and from where.
- **ch02.it03 (revisit):** **AssumeRole** hands out a temporary credential for a role. It has an ID starting `ASIA`, a secret, a session token and an expiry. One use of it is a **session**.

**When this applies.** An attacker holds, or can keep obtaining, AWS credentials. This unit uses AWS, and other clouds differ in detail.

**Three new actions**

| Action | Plain meaning |
| --- | --- |
| **Access key deactivation** | Switch off one long-term key (ID starting `AKIA`) |
| **Session revocation by issue time** | Refuse every request from sessions created before a chosen moment |
| **Cutting off the credential source** | Stop the place that supplies the attacker with credentials from supplying more |

### The incident

These records are constructed and shortened. Server `web-01` runs with the role `web-app-role`. Healthy server `web-02` uses the same role. A build pipeline (CI) owns the long-term key `AKIA-CI` of user `deploy-ci`, and a copy of that key was left on `web-01`.

```text
# web-01 process events
09:00:12Z pid=4412 ppid=3901 uid=www argv="bash -i"
09:01:41Z pid=4430 ppid=4412 argv="curl ... http://169.254.169.254/latest/meta-data/iam/security-credentials/web-app-role"
09:02:05Z pid=4433 ppid=4412 argv="cat /srv/app/.aws/credentials"
# network flow
09:00:12Z web-01 -> 203.0.113.45:443  still open  bytes_out=48211
# cloud API log
09:05:10Z ListBuckets       key=ASIA-WEB01  issued=08:30:00Z  from=203.0.113.45
09:06:02Z AssumeRole        key=AKIA-CI     role=release-role  -> new key ASIA-REL
09:07:30Z DescribeInstances key=ASIA-REL    issued=09:06:02Z  from=203.0.113.45
```

Read it as a chain. A remote shell appears on `web-01`. It reads the role credential from the metadata service, then reads the key file. Both credentials are then used from the attacker's address.

In real CloudTrail records, the issue time of a temporary credential is the field `userIdentity.sessionContext.attributes.creationDate`.

> [!question] Entry Prediction  
> At 09:20 you deactivate `AKIA-CI`, and do nothing else. At 09:35 the attacker tries three things:
>
> 1. AssumeRole using `AKIA-CI`
> 2. DescribeInstances using `ASIA-REL`
> 3. ListBuckets using `ASIA-WEB01`
>
> Which succeed?

> [!check]- Answer & Why  
> **1 fails. 2 and 3 succeed.**
>
> Deactivation switches off exactly one key. `ASIA-REL` was created *using* that key, but it is a separate credential with its own expiry. AWS does not go back and check whether the parent key is still active. `ASIA-WEB01` never had any connection to `AKIA-CI`.

### Conceptual Why + Worked Example

#### Why three actions are needed

For each request, AWS asks two questions:

1. **Is this credential genuine and unexpired?** For a long-term key, "is it still active?" is part of this.
2. **Do the permission rules (policies) allow this action?** An explicit **Deny** beats any Allow.

You cannot delete an individual temporary credential. It stays genuine until it expires, so you act on question 2 and change what it is allowed to do.

```mermaid
flowchart LR
  K["Long-term key AKIA-CI"] -->|"AssumeRole on demand"| R["Session ASIA-REL"]
  M["web-01 metadata service"] -->|"hands out and refreshes"| W["Session ASIA-WEB01"]
  D["Deactivate key"] -. "stops" .-> K
  V["Deny by issue time"] -. "stops old sessions" .-> R
  V -. "stops old sessions" .-> W
  C["Cut web-01 source"] -. "stops new handouts" .-> M
```

The left side **produces** credentials and the right side **is** credentials. Stopping one side leaves the other working.

#### The deny condition

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Deny",
    "Action": "*",
    "Resource": "*",
    "Condition": {
      "DateLessThan": { "aws:TokenIssueTime": "2026-03-10T09:21:00Z" }
    }
  }]
}
```

Read it aloud: "Deny every action on everything, **if** the credential was issued earlier than 09:21."

| Part | Why it is there |
| --- | --- |
| `Deny`, `*`, `*` | Overrides every Allow the role has |
| `DateLessThan` | Matches only times **before** the value |
| `aws:TokenIssueTime` | When this temporary credential was created |

This key exists only on requests signed with temporary credentials, so long-term access keys are not affected by the rule. [aws.amazon.com](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_revoke-sessions.html)

#### Step 1: List each credential and its source

*Why:* each action has a different target, so you need the targets before you act.

| Credential | Issued | Source that can supply more |
| --- | --- | --- |
| `ASIA-WEB01` | 08:30, expires 14:30 | `web-01` metadata service |
| `AKIA-CI` | long ago, no expiry | the key itself, already copied |
| `ASIA-REL` | 09:06 | whoever holds `AKIA-CI` |

#### Step 2: Cut the sources (09:20)

Memory and live connections have already been captured.

```bash
# Move web-01 into a security group (cloud firewall) that allows no traffic
aws ec2 modify-instance-attribute --instance-id i-0web01 --groups sg-isolate

# Find, then remove, the link between web-01 and its role
# (that link is called an "instance profile association")
aws ec2 describe-iam-instance-profile-associations \
    --filters Name=instance-id,Values=i-0web01
aws ec2 disassociate-iam-instance-profile --association-id iip-assoc-0abc

# The second source is the copied key
aws iam update-access-key --user-name deploy-ci \
    --access-key-id AKIA-CI --status Inactive
```

*Why both web-01 commands?* Isolation aims to stop the attacker steering the server. Removing the association stops the server being handed credentials at all. After isolation, check the flow log to confirm the open connection really stopped, because a security group change can leave existing connections running.

*A trap:* removing the role *from inside* the instance profile is a different operation. In testing, the metadata service went on serving the credentials it already held. [cloudsecurityalliance](https://cloudsecurityalliance.org/blog/2023/04/13/containing-compromised-ec2-credentials-without-hopefully-breaking-things)

*Why not terminate `web-01`?* Termination destroys memory and can delete the disk. It also does **nothing** to `ASIA-WEB01`, which is already on the attacker's own machine.

#### Step 3: Revoke old sessions (cutoff 09:21)

Save the JSON above as `revoke.json`, then apply it to **each** role the attacker held.

```bash
aws iam put-role-policy --role-name web-app-role \
    --policy-name AWSRevokeOlderSessions --policy-document file://revoke.json
aws iam put-role-policy --role-name release-role \
    --policy-name AWSRevokeOlderSessions --policy-document file://revoke.json
```

*Why is the cutoff after 09:20?* Every credential the attacker got from a source was issued before you closed that source. So the requirement is:

$$
t_{\text{source cut}} < T_{\text{cutoff}}
$$

Do not use "the last issue I saw in the log" instead. Log delivery lags, so there may be a later one you have not received. If a source turns out to have been open after $T$, apply the rule again with a later time.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 230" width="100%" role="img" aria-label="Timeline showing sessions issued before the cutoff are denied and sessions issued after it are allowed" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>Issue time versus cutoff (svg_diagram)</title>  
<text x="360" y="18" text-anchor="middle" font-size="14">Issue time versus cutoff (svg_diagram)</text>  
<line x1="40" y1="140" x2="680" y2="140" stroke="currentColor" stroke-width="1.5" />  
<line x1="572" y1="150" x2="582" y2="130" stroke="currentColor" />  
<line x1="580" y1="150" x2="590" y2="130" stroke="currentColor" />  
<line x1="472" y1="48" x2="472" y2="180" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
<text x="472" y="42" text-anchor="middle">cutoff T = 09:21</text>  
<text x="240" y="66" text-anchor="middle">issued before T: denied</text>  
<text x="590" y="66" text-anchor="middle">issued after T: allowed</text>  
<circle cx="200" cy="140" r="7" fill="`#d9534f`" />  
<text x="200" y="164" text-anchor="middle">08:30</text>  
<text x="200" y="180" text-anchor="middle">stolen web-01</text>  
<circle cx="280" cy="140" r="7" fill="`#d9534f`" />  
<text x="280" y="106" text-anchor="middle">08:45</text>  
<text x="280" y="122" text-anchor="middle">healthy web-02</text>  
<circle cx="392" cy="140" r="7" fill="`#d9534f`" />  
<text x="392" y="164" text-anchor="middle">09:06</text>  
<text x="392" y="180" text-anchor="middle">stolen release</text>  
<circle cx="520" cy="140" r="7" fill="`#3a9d5d`" />  
<text x="525" y="106" text-anchor="middle">09:30</text>  
<text x="525" y="122" text-anchor="middle">web-02 refreshed</text>  
<circle cx="645" cy="140" r="7" fill="`#3a9d5d`" />  
<text x="645" y="164" text-anchor="middle">13:40</text>  
<text x="645" y="180" text-anchor="middle">web-01 refresh</text>  
<text x="360" y="214" text-anchor="middle">The 13:40 point helps the attacker only if the web-01 source was left open.</text>  
</svg>

The rule looks at **when a credential was issued**, not who holds it. That is why healthy `web-02` is caught too.

#### Step 4: Verify, allowing for delay

A policy change is not instant everywhere. One published test from November 2026 found denials starting within seconds, while some requests with revoked credentials still succeeded up to 10 min 46 s later. That is one author's measurement, not an AWS guarantee. Activity inside that window may still be the attacker's. [builder.aws.com](https://builder.aws.com/content/3Mhl4zqSzLG7sl4tWLCBsgZ5Ryp/we-revoked-aws-credentials-410-times-heres-how-long-they-kept-working)

```python
import json
SETTLED = "2026-03-10T09:32:00Z"          # about 11 minutes after applying the changes
WATCH = {"ASIA-WEB01", "ASIA-REL", "AKIA-CI"}

for line in open("cloudtrail.jsonl"):     # one log record per line
    e = json.loads(line)
    key = e["userIdentity"].get("accessKeyId")
    if key in WATCH and e["eventTime"] > SETTLED:      # these UTC strings sort by time
        if e["eventName"] == "GetCallerIdentity":      # succeeds even when denied
            continue
        print(e["eventTime"], key, e["eventName"], e.get("errorCode", "SUCCESS"))
```

Any `SUCCESS` line means something is still open. No output is not proof by itself, since the attacker may not have tried and records arrive late. Do not test with `GetCallerIdentity` ("who am I?"), because it succeeds even under a deny-everything rule. [builder.aws.com](https://builder.aws.com/content/3Mhl4zqSzLG7sl4tWLCBsgZ5Ryp/we-revoked-aws-credentials-410-times-heres-how-long-they-kept-working)

#### Step 5: Restore the healthy server

`web-02` is now refused. The metadata service does not know you revoked anything, so it keeps serving the revoked credentials until they are due to be replaced. [cloudsecurityalliance](https://cloudsecurityalliance.org/blog/2023/04/13/containing-compromised-ec2-credentials-without-hopefully-breaking-things)

Disassociate and re-associate the profile on `web-02`, or stop and start that server. Then check that the `LastUpdated` time in the metadata response is later than 09:21. Restart the application too if it is still holding the old credential in its own memory.

#### Survival table

Each of the first three columns shows that action **alone**.

| Credential or program | Deactivate key | Deny by issue time (both roles) | Cut `web-01` source | All three |
| --- | --- | --- | --- | --- |
| Stolen `AKIA-CI` | **stops** | works | works | **stops** |
| Stolen `ASIA-REL` | works | **stops** | works | **stops** |
| Attacker makes a new release session | **blocked** | works | works | **blocked** |
| Stolen `ASIA-WEB01` | works | **stops** | works | **stops** |
| Attacker takes `web-01`'s next refresh | works | works | **blocked** | **blocked** |
| `web-02` with old credential | works | **stops until refreshed** | works | **stops until refreshed** |
| `web-02` after refresh | works | works | works | works |
| CI pipeline using `AKIA-CI` | **stops** | works by assuming again | works | **stops** |
| Healthy CI job session from 08:50 | works | **stops** | works | **stops** |
| App on `web-01` | works | **stops until refreshed** | **stops** | **stops** |

> [!warning] Misconception: "Rotating the key ends every session made with it"  
> Rotating means creating a replacement key and retiring the old one. Deactivating a key does not invalidate temporary credentials it already obtained. In the November 2026 test, a role session kept full access for the whole 30-minute trial after its parent key was deleted. [repost](https://repost.aws/articles/ARTdf-AQfbTy--wzQmf2JOOg/managing-exposed-aws-access-keys-part-3-recovery-responding-to-an-exposed-aws-access-key)[builder.aws.com](https://builder.aws.com/content/3Mhl4zqSzLG7sl4tWLCBsgZ5Ryp/we-revoked-aws-credentials-410-times-heres-how-long-they-kept-working)

> [!warning] Misconception: "Revoking sessions is enough"  
> Credentials issued **after** the cutoff are untouched. A held long-term key can create one as soon as it likes. A controlled server receives one at its next refresh, which may be hours later, so containment can look successful and then fail.

### Faded Example

A different incident. The user `report-bot` has a leaked key. **GetSessionToken** is a call that turns a user's key into a temporary credential for that same user (no role involved).

```text
10:02:11Z GetSessionToken key=AKIA-RPT -> ASIA-GST (expires 22:02:11Z)
10:04:40Z AssumeRole      key=AKIA-RPT role=analytics-role -> ASIA-ANL (expires 11:04:40Z)
10:15:03Z ListBuckets     key=ASIA-GST from=198.51.100.77
```

A healthy dashboard service assumed `analytics-role` at 09:50 using its own separate credential. You act at 10:30.

> [!question] Fill the five blanks, then predict
>
> 
>
```bash
aws iam update-access-key --user-name report-bot \
    --access-key-id AKIA-RPT --status ______            # (1)

aws iam ______ --______ report-bot \                    # (2) for ASIA-GST
    --policy-name AWSRevokeOlderSessions --policy-document file://revoke.json

aws iam put-role-policy --role-name ______ \            # (3) for ASIA-ANL
    --policy-name AWSRevokeOlderSessions --policy-document file://revoke.json
```
>
> 
>
```json
"Condition": { "______": { "______": "2026-03-10T10:31:00Z" } }
```
>
> Blank (4) is the operator and blank (5) is the key. Then: what happens to the dashboard?

> [!check]- Answer & Why
>
> 1. `Inactive`. This closes the source of further sessions.
> 2. `put-user-policy --user-name`. `ASIA-GST` belongs to the **user**, so a rule on a role never reaches it. These sessions are not tied to a role, and deleting the key does not end them.
> 3. `analytics-role`.
> 4. `DateLessThan`.
> 5. `aws:TokenIssueTime`.  
>    [builder.aws.com](https://builder.aws.com/content/3Mhl4zqSzLG7sl4tWLCBsgZ5Ryp/we-revoked-aws-credentials-410-times-heres-how-long-they-kept-working)  
>    **Dashboard:** its 09:50 session is denied because 09:50 is before 10:31. It recovers when it assumes the role again, since that new session is issued after the cutoff. If it holds the old session until expiry, it stays broken until you restart or refresh it.

### Boundary Conditions & Failure Modes

**Role chaining** means using one role's session to assume another. The second session is separate, so revoking the first role does not end it. Follow every `AssumeRole` record from each stolen key, and revoke each role reached.

**The attacker made another way in.** A new access key, a new user, or a changed role trust policy lets them obtain sessions dated after your cutoff. Search for `CreateAccessKey`, `CreateUser` and `UpdateAssumeRolePolicy`. An attacker with permission to edit policies can also remove your deny rule.

**Some roles cannot be revoked this way.** This includes service-linked roles, which are roles owned by an AWS service. [aws.amazon.com](https://docs.aws.amazon.com/IAM/latest/UserGuide//id_roles_use_revoke-sessions.html)

**Network isolation has holes.** Security groups do not filter queries to AWS's built-in DNS resolver, so DNS tunneling can still carry data out of an "isolated" server.

**A narrower rule can spare healthy servers.** A server's role session is named after its instance ID. This condition denies only `web-01`'s sessions, whenever they were issued:

```json
"Condition": { "StringLike": { "aws:userid": "*:i-0web01" } }
```

`web-02` keeps working. It misses anything obtained by another route, including sessions chained from `web-01`'s credential, so use it only when the logs let you rule those out.

**Keep the deny rule in place.** Leave it until all older sessions have expired: up to 12 hours for AssumeRole, and up to 36 hours for GetSessionToken. Revocation also does not undo what was already copied or created. [builder.aws.com](https://builder.aws.com/content/3Mhl4zqSzLG7sl4tWLCBsgZ5Ryp/we-revoked-aws-credentials-410-times-heres-how-long-they-kept-working)

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Servers `batch-07`, `batch-08` and `batch-09` share `etl-role`. A malicious scheduled task (cron) on `batch-07` sends its role credential to the attacker.
>
> 
>
```text
13:10:00Z AssumeRole      key=ASIA-B07 (issued 11:00) role=warehouse-role -> ASIA-WH (expires 14:10)
13:22:00Z CreateAccessKey key=ASIA-WH  userName=svc-backup -> AKIA-NEW
13:40:00Z ListBuckets     key=AKIA-NEW from=198.51.100.9
```
>
> You will act at 14:00. Write from scratch:
>
> 1. Your commands for each source and credential.
> 2. The full deny policy, with a cutoff you can justify.
> 3. Whether each of these works afterwards: `ASIA-B07`, `ASIA-WH`, `AKIA-NEW`, `batch-08`'s current credential, and the cron task on `batch-07`.

> [!check]- Answer & Why  
> **Commands**
>
> 
>
```bash
aws ec2 modify-instance-attribute --instance-id i-batch07 --groups sg-isolate
aws ec2 disassociate-iam-instance-profile --association-id <batch-07 association>
aws iam update-access-key --user-name svc-backup --access-key-id AKIA-NEW --status Inactive
aws iam put-role-policy --role-name etl-role \
    --policy-name AWSRevokeOlderSessions --policy-document file://revoke.json
aws iam put-role-policy --role-name warehouse-role \
    --policy-name AWSRevokeOlderSessions --policy-document file://revoke.json
```
>
> **Policy** (cutoff shortly after the sources are closed at 14:00)
>
> 
>
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Deny",
    "Action": "*",
    "Resource": "*",
    "Condition": {
      "DateLessThan": { "aws:TokenIssueTime": "2026-03-10T14:01:00Z" }
    }
  }]
}
```
>
> **Outcomes**
>
> - `ASIA-B07`: denied, because 11:00 is before the cutoff.
> - `ASIA-WH`: denied only because you revoked `warehouse-role` as well. It also expires at 14:10, within the propagation delay, so do not rely on expiry for anything it already created.
> - `AKIA-NEW`: stopped only by **deactivation**. It is long-term, so the issue-time rule never matches it.
> - `batch-08`: denied until its credential is refreshed, then works.
> - Cron on `batch-07`: may still **run**, but it can obtain no role credential and cannot use the blocked network path. The task itself still has to be dealt with.

> [!question] Transfer: a new kind of source  
> A cloud function (AWS Lambda: code that runs on demand with its own role, `resize-role`) has a code-injection flaw. Each malicious upload makes it send its current credential to the attacker. There is no server to isolate. What is the source, how do you cut it, and what happens to legitimate calls if you only revoke?

> [!check]- Answer & Why  
> **Source:** the vulnerable function, triggered by the attacker's uploads. It hands over whatever credential its running copy holds.
>
> **Cut it** by stopping the function from being invoked (for example, set its reserved concurrency, the number of copies allowed to run, to 0) or by blocking the attacker's input path until the flaw is fixed. Then revoke `resize-role` sessions with a later cutoff.
>
> **Revocation only:** stolen older credentials are denied, but a newly started copy of the function receives a new credential that the next malicious upload can leak. [Inference] Copies that are already running keep their old credential, so legitimate calls handled by them would fail until AWS replaces those copies.
>
> **Why this transfers:** "source" means whatever can put a fresh credential in the attacker's hands. It need not be a server or a key.

### Retention Anchors

**Decision triggers**

| You see | Do |
| --- | --- |
| `AKIA` key used by an attacker | Deactivate it, **and** trace every session it created |
| `ASIA` credential from a role | Put an issue-time deny on that role |
| `ASIA` credential from GetSessionToken or GetFederationToken | Put an issue-time deny on that user |
| Attacker controls a server with a role | Cut the server's source, then use a cutoff later than the cut |

**Invariants**

- Deactivation affects one key, never the sessions it created.
- The issue-time rule affects sessions dated before $T$, whether attacker or healthy, and nothing dated after.
- A source left open makes new credentials that your cutoff does not cover.

**Error traps**

- "I rotated the key, so we're done."
- "I revoked sessions, so we're done."
- "Terminate the server first."
- Revoking the first role and forgetting the chained one.
- Forgetting that healthy servers may need a forced refresh.

The next unit arranges actions like these into a full containment plan.
