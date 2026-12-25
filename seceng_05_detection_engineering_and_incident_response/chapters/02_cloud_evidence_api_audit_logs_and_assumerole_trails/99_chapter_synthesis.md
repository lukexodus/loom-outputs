## Chapter 2 Synthesis: Cloud Evidence: API Audit Logs and AssumeRole Trails

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    HOST["Code or request control on a server"] -->|"reads metadata service"| CRED["Credential<br/>long-term AKIA or temporary ASIA"]
    CRED -->|"signs"| API["Control-plane or data API request"]
    TRUST["Trust policy<br/>who may assume"] -->|"gates AssumeRole"| POL
    API --> POL{"Policy decision<br/>matching Deny? then any Allow?"}
    POL -->|"allowed"| ACT["Action happens"]
    POL -->|"denied"| DENY["Nothing changes,<br/>but someone tried"]
    ACT -->|"successful AssumeRole"| ISSUE["New ASIA key, token, expiry"]
    ISSUE -->|"next hop in the chain"| CRED
    ACT --> SEL{"Event type collected?"}
    DENY --> SEL
    SEL -->|"yes"| REC["Audit record<br/>credential, request, origin, client, outcome, time"]
    SEL -->|"no"| GAP["Open question,<br/>not proof of no action"]
    REC -->|"delayed, maybe out of order"| STORE["Your log store"]
    STORE -->|"issued key equals used key"| CHAIN["Connected chain back to a root credential"]
    STORE --> LABEL["Read behavior<br/>discovery, escalation, persistence, log interference"]
    LABEL -.->|"interference reduces"| SEL
    CHAIN --> CONTAIN["Stop issuance, revoke parents then children, verify"]
    LABEL --> CONTAIN
```

### Side-by-Side Discrimination Table

| Confusable pair | A: what it is, when it applies | B: what it is, when it applies | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** long-term key vs **B:** temporary credential | `AKIA`. Works until deactivated or deleted. | `ASIA` plus session token. Works until expiry or a matching Deny. | You disable the user's key and assume its sessions ended. |
| **A:** trust policy vs **B:** permission policy | Decides **who may become** the role. | Decides what the role **may do**. | You trim permissions but leave the attacker able to come back in. |
| **A:** explicit deny vs **B:** implicit deny | A Deny statement matched. Adding an Allow will not help. | Nothing allowed it. A new Allow would change the result. | You misjudge what an escalation would unlock. |
| **A:** access key ID vs **B:** session name or role ARN | A link between issuance and use. Join on it. | A label shared or chosen by callers. Use it as a hint. | Two unrelated sessions get merged into one story. |
| **A:** disable key vs **B:** revoke older sessions | Stops **new** requests and sessions from that long-term key. | Refuses role sessions issued before a cutoff time. | One route stays open. |
| **A:** containing a host vs **B:** revoking a credential | Stops further reads from that server. | Stops copies already taken from working. | You terminate the server while the stolen strings still work. |
| **A:** management event vs **B:** data event | Administration of resources, recorded by default. Example: `GetSecretValue`. | Operations on or inside resources, selected in advance. Example: `GetObject`. | You read silence about objects as "nothing was read". |
| **A:** event time vs **B:** ingestion time | When the request completed. Use it to order actions. | When you got the record. Use it to decide what to process. | Late records fall outside your rule window. |
| **A:** escalation vs **B:** persistence | Changes what the caller **can do**. | Changes how long, or by what route, access lasts. | You remove the new permission but leave the new way in. |

### Interleaved Practice Set

> [!question] Problem 1: Write the walk  
> These records are listed in **arrival order**. All IDs are placeholders.
>
| # | eventTime | eventName | Caller key | Issued or created key |
| --- | --- | --- | --- | --- |
| 1 | 10:09 | `CreateAccessKey` | `ASIA_ADMIN` | `AKIA_NEW` |
| 2 | 10:01 | `AssumeRole` (role `build`) | `AKIA_DEV` | `ASIA_BUILD` |
| 3 | 10:04 | `AssumeRole` (role `admin`) | `ASIA_BUILD` | `ASIA_ADMIN` |
| 4 | 10:04 | `AssumeRole` (duplicate of #3) | none | `ASIA_ADMIN` |
>
> 1. Without looking at the answer, write `walk_back(records, key)` in Python. Records are CloudTrail-shaped dictionaries. It must return the chain of keys and say **why it stopped**.
> 2. State your containment order.

> [!check]- Answer & Why
>
> 
>
```python
def walk_back(records, key):
    issuers = {}
    for r in records:
        creds = (r.get("responseElements") or {}).get("credentials") or {}
        issued = creds.get("accessKeyId")
        if not issued:
            continue
        # A copy with no caller key must not replace a full record
        if issued not in issuers or r["userIdentity"].get("accessKeyId"):
            issuers[issued] = r

    chain, seen = [key], {key}
    while key.startswith("ASIA"):
        record = issuers.get(key)
        if record is None:
            return chain, "GAP: no issuing record"
        key = record["userIdentity"].get("accessKeyId")
        if key is None:
            return chain, "NO CALLER KEY: check identity type and sharedEventID"
        if key in seen:
            return chain, "LOOP: check the data"
        seen.add(key)
        chain.append(key)
    return chain, "ROOT: long-term key"
```
>
> Starting at `ASIA_ADMIN`, the result is `ASIA_ADMIN → ASIA_BUILD → AKIA_DEV`, ending at a long-term key.
>
> - **Arrival order does not matter here** because you index every record first, then follow keys.
> - **Walk forward too.** `AKIA_NEW` is a second long-lived route that a backward walk never visits.
> - **Containment:** deactivate `AKIA_DEV` and `AKIA_NEW`, revoke older sessions on `build`, then on `admin`, then verify. If `admin` went first, a live `build` session could assume it again after your cutoff.
> - **Root is not a person.** `AKIA_DEV` tells you which credential started this, not who held it.

> [!question] Problem 2: The server role  
> A role session named `i-0abc` calls `DescribeInstances` from the server's usual outbound address. Ten minutes later, the **same access key** calls `GetSecretValue` successfully from an unfamiliar address.
>
> A teammate says: "Block that address and terminate the server. The earlier calls came from our own address, so they're fine."
>
> What is wrong, and what do you do?

> [!check]- Answer & Why
>
> - The shared key ID joins normal-looking use to off-instance use. The credential was **copied**.
> - The earlier calls are **not cleared**. An attacker with control of the server can send requests through it.
> - Blocking the address is temporary, and terminating the server does not revoke the copy. Termination also destroys host evidence.
>
> **Order of work:**
>
> 1. Isolate the server and preserve evidence, so no fresh credentials can be read from it.
> 2. Revoke older sessions on the role. Other servers sharing the role will need fresh credentials.
> 3. **Replace the secret.** Revoking the session does not make the attacker forget what was returned.
> 4. Verify, and walk the key's other calls.
>
> The record shows the secret was requested successfully but omits its value. Treat it as exposed.

> [!question] Problem 3: The quiet rule  
> A rule says: "Alert if `AssumeRole` is followed by `GetObject` by the same **role name** within 5 minutes of **arrival**." It never fired, so an analyst writes: "No objects were read."
>
> 1. Give three reasons the conclusion is unsupported.
> 2. Write the corrected join in SQL.

> [!check]- Answer & Why  
> **Reasons:**
>
> - `GetObject` is a data event. If it was not selected, there is no record to match.
> - Arrival order and arrival gaps do not reflect action order and action gaps.
> - A 5-minute window misses an attacker who waits. A role name can also merge different sessions.
>
> **Corrected join** (Athena-style, assuming a CloudTrail table named `trail`):
>
> 
>
```sql
SELECT a.eventtime AS assumed_at,
       g.eventtime AS read_at,
       g.useridentity.accesskeyid AS session_key,
       g.requestparameters
FROM trail a
JOIN trail g
  ON g.useridentity.accesskeyid =
     json_extract_scalar(a.responseelements, '$.credentials.accessKeyId')
WHERE a.eventname = 'AssumeRole'
  AND g.eventname = 'GetObject';
```
>
> The key exists only for that session, so no short time window is needed.
>
> This query still returns nothing if data events were off. The honest finding is then "object reads **unknown**". Every `AssumeRole` followed by a read is also often normal, so a useful alert needs a baseline for caller, role and objects.

> [!question] Problem 4: The denied call  
> A role's policy allows `iam:*` on all resources and denies `iam:CreateAccessKey`. A suspicious session does this:
>
> 1. `CreateAccessKey` → `AccessDenied`
> 2. `UpdateAssumeRolePolicy` on role `reporting`, adding an outside account → success
>
> Explain both outcomes. Label the behavior. Does revoking the session finish the job?

> [!check]- Answer & Why
>
> - Call 1 matched the Deny. A matching Deny beats the broad Allow.
> - Call 2 did not match that Deny, and `iam:*` allowed it.
> - Call 1 was an **attempt at persistence**. Call 2 **is persistence**, because it adds a new route in. It is also escalation if `reporting` can do things the current role cannot.
> - **No.** Revoking older sessions leaves the edited trust policy in place. The outside account can get a new session issued after your cutoff. Restore the trust policy, revoke sessions on `reporting` too, then search for any assumption of it since the edit.

### Novel Transfer Challenge

> [!question] The pipeline with no key  
> An outside build service signs in to your cloud using **web identity**: it presents a signed token, and no access key is stored anywhere. The trust policy on `deploy-role` accepts any token subject matching `project:acme/*`. Production releases should come only from `project:acme/website:branch:main`.
>
| eventTime | Record |
| --- | --- |
| 02:14 | `AssumeRoleWithWebIdentity` → `deploy-role`. Subject `project:acme/sandbox:branch:test`. Session name `release-main`. Issues `ASIA_CI`. |
| 02:15 | `PutEventSelectors` by `ASIA_CI`: S3 data events removed. Success. |
| 02:16 | `AssumeRole` → `backup-reader` by `ASIA_CI`. Issues `ASIA_BK`. |
>
> The on-call note says: "Session name shows it was the release job. No object reads are logged, so no data left. There's no access key to disable, so we wait for expiry."
>
> 1. Where does the chain start?
> 2. Refute all three claims.
> 3. Give the containment order and how you verify it.
> 4. Write a Python check that would have caught the 02:14 call.

> [!check]- Answer & Why  
> **1. Start.** The chain starts at a federated identity, the `sandbox` project's `test` branch. It does not start at a long-term key. "No caller key" here is expected for web identity and is not a logging gap.
>
> **2. The three claims:**
>
> - The caller chooses the session name. The token subject shows it was not the release branch.
> - Data event logging was removed at 02:15, so silence afterwards proves nothing. Whether reads **before** that were recorded depends on the earlier selection. Records may also still be in transit.
> - There is something to do. Issuance is controlled by the trust policy, and issued sessions can be refused by issue time.
>
> **3. Containment:**
>
> 1. Restore the event selectors so you can see again.
> 2. Stop issuance: require the exact production subject in the trust policy. Also freeze the `sandbox` project and find out who can run builds there.
> 3. Revoke older sessions on `deploy-role` (parent), then on `backup-reader` (child).
> 4. Walk forward from `ASIA_CI` and `ASIA_BK` for new keys, roles or policy edits.
> 5. Verify: later calls with those keys and new sandbox sign-ins should be denied, and the production release should still work. Do not test revocation with `GetCallerIdentity`, which succeeds even when a policy denies it.
>
> **4. Check:**
>
> 
>
```python
EXPECTED = {(
    "arn:aws:iam::111122223333:role/deploy-role",
    "project:acme/website:branch:main",
)}

def unexpected_federation(r):
    if r.get("eventName") != "AssumeRoleWithWebIdentity":
        return False
    role = (r.get("requestParameters") or {}).get("roleArn")
    subject = r.get("userIdentity", {}).get("userName")
    return (role, subject) not in EXPECTED
```
>
> It ignores the session name and flags denied attempts as well as successful ones. The rule detects the problem, while the tighter trust policy prevents it.
