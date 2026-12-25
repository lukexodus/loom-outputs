## AssumeRole and Temporary Credentials

*The cloud here is Amazon Web Services (AWS). All records are constructed examples, trimmed, with timestamps written in one format.*

### Advance Organizer

**Where you are:** users, roles and policy decisions → **how a role is taken on and what that leaves behind** → walking these records in code.

**Refresher (ch02.it02):** a *user* is a principal (an identity that can act) and can hold a long-term access key. A *role* is an identity that a principal takes on for a while. A matching Deny beats any Allow, and no Allow means denied.

**The problem:** a responder finds a leaked key, disables it, and the attacker keeps working. This unit explains why, and what to do instead.

**Terms used below:**

| Term | Plain meaning |
| --- | --- |
| IAM | AWS's service for identities and permissions |
| STS (Security Token Service) | The AWS service that hands out short-lived credentials |
| AssumeRole | The request to STS that means "let me act as this role" |
| ARN | The full unique name of an AWS resource or identity |
| CloudTrail | AWS's audit log of requests made to its services |
| JSON | A text format of named fields |

> [!question] Entry Prediction  
> At 02:12 an attacker uses a stolen user key to assume a role. At 02:20 you disable that key. At 02:27 the attacker makes a request with what STS returned at 02:12. Does it work? If so, until when? Commit to an answer.

> [!check]- Answer & Why  
> It works, assuming the role permits the request. With default settings it can keep working until 03:12. The 02:27 request presents the *new* credential, so the disabled key is not part of it.

### Intuition to Formalism (Concreteness Fading)

#### Start with a physical picture

You show your employee card at a front desk and get a visitor badge printed "valid until 03:12". Cancelling your employee card stops you getting *another* badge. The one in your pocket still opens doors.

The picture breaks in one place: AWS checks the role's current rules on **every** request. The role's owner can therefore shut a badge out before it expires.

#### Record 1: the host

A web application running as user ID 1001 has been broken into. That account can read a file holding the key of the cloud user `ci-runner`. The Linux audit log shows:

```text
type=SYSCALL msg=audit(1797214318.412:9031): syscall=59 success=yes ppid=4120 pid=4188 auid=4294967295 uid=1001 euid=1001 comm="aws" exe="/usr/local/aws-cli/v2/2.27.0/dist/aws" key="exec"
type=EXECVE  msg=audit(1797214318.412:9031): argc=7 a0="aws" a1="sts" a2="assume-role" a3="--role-arn" a4="arn:aws:iam::111122223333:role/ReportReader" a5="--role-session-name" a6="nightly-report"
```

The shared serial `9031` makes these one event (02:11:58 UTC). The `auid` value 4294967295 means "no login ID set", which fits a process started by a service. An ancestry walk gives `gunicorn` (the web server) → `bash` → `aws`.

#### Record 2: the cloud, two seconds later

```json
{"eventTime": "2026-12-14T02:12:00Z", "eventSource": "sts.amazonaws.com",
 "eventName": "AssumeRole", "sourceIPAddress": "203.0.113.45",
 "userIdentity": {"type": "IAMUser",
   "arn": "arn:aws:iam::111122223333:user/ci-runner",
   "accessKeyId": "AKIAIOSFODNN7EXAMPLE"},
 "requestParameters": {
   "roleArn": "arn:aws:iam::111122223333:role/ReportReader",
   "roleSessionName": "nightly-report"},
 "responseElements": {
   "credentials": {"accessKeyId": "ASIAIOSFODNN7EXAMPLE",
                   "expiration": "2026-12-14T03:12:00Z"},
   "assumedRoleUser": {"arn": "arn:aws:sts::111122223333:assumed-role/ReportReader/nightly-report"}}}
```

#### What came back

A **temporary credential with expiry** is a new set of strings that works only until a stated time:

| Part | Purpose |
| --- | --- |
| Access key ID (starts `ASIA`; long-term keys start `AKIA`) | Says which credential is being used |
| Secret access key | Signs requests, proving possession (not written to the log) |
| Session token | Extra string that must accompany every request |
| Expiration | The time after which all of it is refused |

The **role session name** (`nightly-report`) is a label the caller chooses for this use of the role. It appears at the end of the assumed-role ARN. Like `comm` and `argv` on Linux, it is **self-reported**: an attacker can pick an innocent-looking one.

#### Why was `ci-runner` allowed?

Every role carries a **role trust policy**: a document on the role stating *who may assume it*. This is the one on `ReportReader`:

```json
{"Version": "2012-10-17", "Statement": [{
  "Effect": "Allow",
  "Principal": {"AWS": "arn:aws:iam::111122223333:user/ci-runner"},
  "Action": "sts:AssumeRole"}]}
```

A role has two separate kinds of policy. The trust policy answers "who may become this role?" Its permission policies answer "what may the role do once someone has?"

#### Records 3 and 4: disable, then use

At 02:20 the responder disables the `AKIA` key. At 02:27:

```json
{"eventTime": "2026-12-14T02:27:14Z", "eventSource": "s3.amazonaws.com",
 "eventName": "ListBuckets", "sourceIPAddress": "198.51.100.7",
 "userIdentity": {"type": "AssumedRole",
   "arn": "arn:aws:sts::111122223333:assumed-role/ReportReader/nightly-report",
   "sessionContext": {
     "sessionIssuer": {"type": "Role", "userName": "ReportReader"},
     "attributes": {"creationDate": "2026-12-14T02:12:00Z"}}}}
```

There is no `errorCode`, so the request to list the storage buckets (S3 containers for files) **succeeded**. Note `creationDate`: it is when this session was issued.

#### The same story as a picture

```mermaid
sequenceDiagram
    participant H as Key holder
    participant S as STS
    participant R as Responder
    participant A as S3
    H->>S: 02:12 AssumeRole signed with long-term key
    S->>S: Check role trust policy
    S-->>H: Temporary credential, expires 03:12
    R->>S: 02:20 Disable long-term key (via IAM)
    H->>S: AssumeRole again with disabled key
    S--xH: Rejected
    H->>A: 02:27 ListBuckets with temporary credential
    A-->>H: Allowed
```

#### The abstract rules

**Issuing** (for a user calling AssumeRole):

```mermaid
flowchart TD
    A["AssumeRole request"] --> B{"Any matching explicit Deny?"}
    B -->|yes| X["Refused"]
    B -->|no| C{"Trust policy allows this caller?"}
    C -->|no| X
    C -->|yes| D{"Names this exact user, in the role's own account?"}
    D -->|yes| Y["Credential issued"]
    D -->|no| E{"Caller's own policy allows sts:AssumeRole on this role?"}
    E -->|yes| Y
    E -->|no| X
```

**Using:** a request with a temporary credential is allowed when the credential is valid and unexpired, the role's permissions allow the action, and no Deny matches. **The status of the key that obtained it is not checked.**

**Lifetime:**

$$
t_{\text{expiry}} = t_{\text{issue}} + d, \qquad 900 \le d \le d_{\max}
$$

Here $d$ is the duration in seconds (3600 if not requested), and $d_{\max}$ is a setting on the role, from 1 to 12 hours. In the incident, the time still exposed after disabling the key was $03{:}12 - 02{:}20 = 52$ minutes.

#### Faded example

> [!question] Fill the blanks  
> User `etl-bot` assumes role `DbExporter` at 14:05:30 with a duration of 14400 seconds. Its key is disabled at 14:40:00.
>
> 1. Expiry = ____
> 2. Time the session could still be used after the disable = ____
> 3. Why must the role's $d_{\max}$ be at least ____ seconds?

> [!check]- Answer & Why
>
> 1. **18:05:30.** 14400 seconds is 4 hours, counted from issue.
> 2. **3 hours 25 minutes 30 seconds.** Disabling the key does not move the expiry, so subtract 14:40:00 from 18:05:30.
> 3. **14400.** STS refuses a requested duration above the role's maximum, so the credential would not have been issued.

### First-Principles Mechanism & Misconceptions

#### Why the credential outlives the key

The long-term key is used **once**, to sign the AssumeRole request. STS then creates a separate credential with its own secret and expiry. Later requests are signed with that new secret, and permissions come from the **role**. Nothing in the later request depends on `ci-runner`'s key still being active.

#### Predict → Refute → Repair

> [!question] Predict  
> "I disabled the caller's key, so everything obtained with it is dead." Which record above would you use to test this claim?

> [!check]- Answer & Why  
> The 02:27 `ListBuckets` record. It is an `AssumedRole` request, issued at 02:12, succeeding seven minutes after the disable. The claim is false.

**Repair:** containment (stopping further harm) has two separate jobs: stop **new** credentials, and shut out **existing** ones.

| Action | Stops new issuance with this key? | Stops the existing session? |
| --- | --- | --- |
| Disable `ci-runner`'s key | Yes | No |
| Kill the attacker's process on the host | No | No |
| Remove `ci-runner` from the trust policy | Yes, for this role | No |
| Deny older sessions on the role | No | Yes |

The last row is what the IAM console's "Revoke active sessions" button does. It adds this policy to the role:

```json
{"Version": "2012-10-17", "Statement": [{
  "Effect": "Deny", "Action": "*", "Resource": "*",
  "Condition": {"DateLessThan": {"aws:TokenIssueTime": "2026-12-14T02:30:00Z"}}}]}
```

It reads: refuse any request whose credential was issued before 02:30.

#### Sequence the containment

1. **Disable the long-term key** and confirm that it is refused.
2. **Then revoke older sessions**, with a cutoff later than the moment the disable took effect. Policy changes are not instantaneous, so test.
3. **Check every other role** this key assumed. Each needs its own revocation.
4. **Then deal with the host**, preserving its process tree and memory.

Order matters. If you revoke at 02:18 while the key still works, the attacker can assume the role at 02:19 and get a session issued *after* your cutoff.

**Why not kill the host first?** It destroys evidence held in memory and leaves the cloud credential working. It may also tell the attacker they have been seen. **Boundary:** if the host is actively destroying data, isolate it from the network at once, while still disabling and revoking.

**Side effect to rehearse:** revocation also refuses legitimate sessions issued before the cutoff. Well-built jobs request a new credential; a long job holding the old one may fail. Tell the role's owner.

**Scope:** these survival rules are stated for AssumeRole sessions. Organisation-wide guardrails, not covered here, can also deny requests.

#### Detection: what deserves an alert?

**Blocklists age quickly.** Blocking `198.51.100.7` or the name `nightly-report` stops only an attacker who keeps using them. Both are cheap to change, and neither action ends the credential.

Suppose one day holds 40,000 AssumeRole records, 4 of them malicious.

> [!question] Predict the precision  
> Rule A alerts on every AssumeRole. Rule B alerts when a user assumes a role from an address not previously seen for that user: 12 alerts, 3 of them malicious. Find each rule's precision and recall.

> [!check]- Answer & Why  
> **A:** precision $4/40000 = 0.01\%$, recall $100\%$. Nearly every alert is noise because the base rate is tiny.  
> **B:** precision $3/12 = 25\%$, recall $3/4 = 75\%$. Its false positive rate is $9/39996 \approx 0.023\%$. It trades one miss for a queue a person can read.

Rule B as a streaming filter, which judges each record as it arrives:

```python
import json, sys

# Baseline: (user, address) pairs already known to be normal
KNOWN = {("arn:aws:iam::111122223333:user/ci-runner", "203.0.113.45")}

for line in sys.stdin:                        # one JSON record per line
    e = json.loads(line)
    if e["eventName"] != "AssumeRole":        # only credential issuance
        continue
    who = e["userIdentity"]
    if who["type"] != "IAMUser" or "errorCode" in e:
        continue                              # successful calls by users
    if (who["arn"], e["sourceIPAddress"]) not in KNOWN:
        print("ALERT", who["arn"], e["requestParameters"]["roleArn"],
              "usable until", e["responseElements"]["credentials"]["expiration"])
```

**Rule B misses our incident.** The attacker called from the server's usual address. The host record catches it: a web server spawning a shell that runs `aws sts assume-role`. Join the two sources on role ARN, session name, and a few seconds of time.

The host rule has limits too: an attacker can call AWS through a program library instead of the `aws` command.

**More logs do not automatically help.** A new source earns its place when you can name the field that joins it to other records and the normal behaviour you compare it with.

### Contrasting Cases

#### Who gets in?

Each case is a separate trust policy on a role in account `111122223333`.

| Case | Trust policy names | Caller | Caller's own policy | Result |
| --- | --- | --- | --- | --- |
| A | user `ci-runner` | `ci-runner` | nothing about STS | **Issued:** named directly, same account |
| B | `arn:aws:iam::111122223333:root` | `dev-ana`, same account | nothing about STS | **Refused:** the account is trusted, but Ana was not granted the call |
| C | user in account `444455556666` | that user | nothing about STS | **Refused:** across accounts, both sides must allow |
| Non-example | user `ci-runner` | an administrator | allows every action | **Refused:** the trust policy does not admit them |

In a trust policy, `:root` means **the whole account**, which then decides through its own policies who may use that trust. It is unrelated to Linux's `root` user.

A refusal also leaves evidence:

```json
{"eventName": "AssumeRole", "errorCode": "AccessDenied",
 "userIdentity": {"type": "IAMUser", "arn": "arn:aws:iam::111122223333:user/dev-ana"},
 "requestParameters": {"roleArn": "arn:aws:iam::111122223333:role/ReportReader",
                       "roleSessionName": "test"}}
```

#### Two kinds of credential

|  | Long-term user key | Temporary role credential |
| --- | --- | --- |
| ID prefix | `AKIA` | `ASIA` |
| Session token | No | Yes |
| Ends by itself | No | Yes, at expiry |
| Early cutoff | Disable or delete the key | Deny on the role |
| Logged identity type | `IAMUser` | `AssumedRole` |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why a role session keeps working after the caller's key is disabled.

> [!check]- Answer & Why  
> The key signs only the AssumeRole request. STS returns a separate credential with its own secret, token and expiry, and later requests are judged on that credential and the role's permissions. The original key is never consulted again.

> [!question] 2. Discrimination  
> A trust policy names `arn:aws:iam::111122223333:root`. Which callers receive a credential?  
> (a) A user in that account whose policy allows `sts:AssumeRole` on the role.  
> (b) The same user, plus an explicit Deny on that action.  
> (c) A user in account `444455556666` whose policy allows `sts:AssumeRole` on the role.

> [!check]- Answer & Why  
> **Only (a).** The trust admits the account and the user's policy grants the call. In (b) the Deny wins. In (c) the caller's side allows it, but the role trusts only account `111122223333`.

> [!question] 3. Novel transfer  
> A contractor's key is leaked. A responder revokes a role's sessions with cutoff 09:00, then disables the key at 09:06. CloudTrail shows a successful AssumeRole with that key at 09:03, duration 7200 seconds. Is the incident contained? What do you do?

> [!check]- Answer & Why  
> **No.** The 09:03 credential was issued after the cutoff, so the Deny does not match it, and it lasts until 11:03. The key is now disabled, so revoke again with a cutoff later than 09:06. The mistake was ordering: revocation came before issuance was stopped.

> [!question] 4. Spiral link  
> The role's permission policy allows listing buckets. Why does the revocation policy still stop an older session? And why is the session name weak proof of who is acting?

> [!check]- Answer & Why  
> An explicit Deny beats any Allow (ch02.it02), and this Deny matches every action for older credentials. The session name is chosen by the caller, like `argv` or `comm`, so it is a clue to correlate, not an identity to trust.

### Retention Anchors

**Primitives**

- **Trust policy:** who may assume the role.
- **Permission policy:** what the role may do.
- **Temporary credential:** key ID, secret, session token, expiry.
- **Session name:** a label chosen by the caller.

**Causal edges**

- Trust allows the caller (plus caller-side permission where required) → credential issued.
- Disable long-term key → no new sessions from that key.
- Deny by issue time on the role → older sessions refused.
- Stop issuance → then revoke → then verify.

**Refuted**

- "Disabling the key ends its sessions." It does not.
- "Killing the host process ends cloud access." The credential is just strings that can be used elsewhere.
- "Blocking an address is durable." The attacker can change it.
- "More logs mean better detection." Only with a join field and a baseline.
