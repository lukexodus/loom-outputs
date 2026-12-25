## Ceilings That Never Grant

### Advance Organizer

**Where you are.** You are in IAM evaluation, the chapter where you act as the policy engine yourself.

**Prerequisite refresher (ch05.it06).** An identity-attached policy sits on who is asking, a resource-attached policy sits on the thing being asked for, and a role trust policy says who may open a temporary session of a role.

**Problem solved.** A real bundle can put several policy documents over one request. Some hand out permission. Others only limit it, even though they use the same JSON and the same word `Allow`. If you confuse the two, you will report access that does not exist, or miss access that does.

**Four ideas in this unit:**

| Idea | Plain meaning |
| --- | --- |
| **Permission boundary** | A limit set on one user or role |
| **Organization guardrail** | A limit set centrally over many accounts. An *account* is a provider's container for identities and resources, and an *organization* is a managed group of accounts. |
| **Session restriction** | An extra limit handed in when one temporary session is opened |
| **Effective set** | What is left: grants, within the limits, minus denies |

*Ceiling* is this unit's shared word for the first three.

> [!question] Entry Prediction  
> A role's identity-attached policy allows `s3:GetObject` (read a stored file) and `sqs:SendMessage` (put a message on a queue). Its permission boundary allows `s3:GetObject` and `logs:PutLogEvents` (write log lines). No other document mentions the role.
>
> Which of the three actions can the role perform? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Only `s3:GetObject`.**
>
> - `s3:GetObject` is granted *and* fits under the boundary.
> - `sqs:SendMessage` is granted but does not fit under the boundary, so it is cut.
> - `logs:PutLogEvents` fits under the boundary, but nothing grants it.
>
> A boundary answers "how far may a grant reach?" It does not answer "what has been granted?"

### Concrete-to-Abstract Model

#### Start with something you have already inspected

Here are capability lines for a non-root process in a typical container:

```text
$ grep -E 'CapEff|CapBnd' /proc/self/status
CapEff: 0000000000000000
CapBnd: 00000000a80425fb
```

Bit 13 (`CAP_NET_RAW`, raw network packets) is set in the bounding set and clear in the effective set. The process cannot open a raw socket now. The bounding set only limits what it could later gain, for example by running a file that carries capabilities.

IAM ceilings work in a similar way: **being listed in a limit is not the same as holding the permission.** The comparison has a limit of its own, covered below: some cloud grants can get around some ceilings.

#### The structure

This picture uses one common provider's rules (AWS), with the identity and the resource in the same account. An *ARN* is that provider's full name string for an identity or resource.

```mermaid
flowchart TD
    I["Grant: identity-attached policy"] --> J["Grants to the role"]
    R["Grant: resource policy naming the ROLE ARN"] --> J
    J --> O1["Keep only what the organization guardrail permits"]
    O1 --> B["Keep only what the permission boundary permits"]
    B --> S["Keep only what the session restriction permits"]
    S --> D["Remove every explicit deny from any applicable document"]
    X["Grant: resource policy naming the SESSION ARN"] --> O2["Keep only what the organization guardrail permits"]
    O2 --> D
    D --> E["Effective set"]
```

#### The invariant

For the ordinary identity-attached path:

$$
E = (G \cap O \cap B \cap S) \setminus D
$$

- $G$: requests that are granted
- $O$, $B$, $S$: requests permitted by the guardrail, boundary, and session restriction
- $D$: requests matched by any explicit deny, in any applicable document
- $\cap$ means "in both"; $\setminus$ means "take away"

Two rules follow:

1. **An absent ceiling removes nothing.** A ceiling that is present but silent about a request removes that request.
2. **A ceiling adds nothing.** Intersecting can only keep a set the same size or make it smaller.

The order of the $\cap$ steps does not change the result.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a nightly report job

This step sits in a workflow file, the YAML that tells an automated build service (CI) what to run. The runner already holds a credential that the role's trust policy accepts.

```yaml
jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Open a narrowed role session
        run: |
          aws sts assume-role \
            --role-arn arn:aws:iam::111122223333:role/ci-reports \
            --role-session-name nightly \
            --policy file://ci/session.json \
            --query Credentials > "$RUNNER_TEMP/creds.json"
```

`assume-role` opens the temporary session. `--policy` hands in the session restriction.

**Document 1: identity-attached policy on `ci-reports` (grants)**

```json
{"Version": "2012-10-17", "Statement": [
  {"Effect": "Allow",
   "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"],
   "Resource": "arn:aws:s3:::acme-reports/*"},
  {"Effect": "Allow",
   "Action": "sqs:SendMessage",
   "Resource": "arn:aws:sqs:us-east-1:111122223333:alerts"}
]}
```

**Document 2: permission boundary on `ci-reports` (limit)**

```json
{"Version": "2012-10-17", "Statement": [
  {"Effect": "Allow",
   "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject",
              "logs:PutLogEvents"],
   "Resource": "*"}
]}
```

**Document 3: organization guardrail (limit)**

```json
{"Version": "2012-10-17", "Statement": [
  {"Effect": "Allow", "Action": "*", "Resource": "*"},
  {"Effect": "Deny", "Action": "s3:DeleteObject",
   "Resource": "arn:aws:s3:::acme-reports/*"}
]}
```

**Document 4: `ci/session.json` (limit)**

```json
{"Version": "2012-10-17", "Statement": [
  {"Effect": "Allow",
   "Action": ["s3:GetObject", "s3:PutObject"],
   "Resource": "arn:aws:s3:::acme-reports/nightly/*"}
]}
```

#### Deriving the effective set

| Step | What remains | Why |
| --- | --- | --- |
| 1. Collect grants | Get, Put, Delete on `acme-reports/*`; SendMessage on `alerts` | Only Document 1 grants. Starting here stops a limit from being counted as a source. |
| 2. Apply guardrail allows | Unchanged | `*` permits everything to pass. It hands out nothing. |
| 3. Apply boundary | Get, Put, Delete on `acme-reports/*` | SendMessage is not listed. `logs:PutLogEvents` was never in the set, so listing it has no effect. |
| 4. Apply session restriction | Get, Put on `acme-reports/nightly/*` | Both actions *and* resources are narrowed. Delete drops out. |
| 5. Subtract denies | Unchanged | The Delete deny still applies, although Delete has already dropped out. |

**Result:** the session can read and write under `acme-reports/nightly/`, and nothing else from these documents.

**Which layer said no? (ch02.it08)**

- `SendMessage` is stopped by **two** ceilings, the boundary and the session restriction. Widening only the boundary would leave it refused.
- `DeleteObject` is stopped by the guardrail's explicit deny and by the session's silence. An explicit deny beats any added allow, as in ch05.it03.
- An "access denied" error is a partial clue. Fixing the layer it points to does not show that the other layers will pass.

#### Faded step: your turn

A role `builder` gets this set of documents. All use the syntax above, shortened here.

| Document | Statements |
| --- | --- |
| Identity-attached (grant) | Allow `s3:GetObject`, `s3:PutObject` on `acme-build/*`; Allow `secretsmanager:GetSecretValue` on `*` |
| Guardrail | Allow `*` on `*`; Deny `GetSecretValue` on secrets named `prod/*` |
| Boundary | Allow `s3:*` and `GetSecretValue` on `*`; Deny `s3:PutObject` on `acme-build/release/*` |
| Session restriction | Allow `s3:PutObject` and `GetSecretValue` on `*` |

> [!question] Faded Practice  
> The first line is done. For lines 2 to 5, give allow or deny and **every** document responsible.
>
> 1. Put `acme-build/cache/a`: **allow** (granted, inside all three ceilings, no deny).
> 2. Put `acme-build/release/a`: ?
> 3. Get `acme-build/cache/a`: ?
> 4. Read secret `prod/db`: ?
> 5. Read secret `build/npm`: ?

> [!check]- Answer & Why  
> 2. **Deny.** The boundary has an explicit deny. A ceiling cannot grant, but its `Deny` statements still remove.  
> 3. **Deny.** The session restriction does not list `s3:GetObject`. The grant and the boundary's `s3:*` cannot make up for that.  
> 4. **Deny.** The guardrail has an explicit deny. The broad grant on `*` does not override it.  
> 5. **Allow.** It is granted, passes all three ceilings, and matches no deny.
>
> Line 5 shows what to harden. The grant says `*`, and only the guardrail keeps `prod/*` out. Narrow the grant itself to `build/*` secrets, so that least privilege does not depend on one distant document.

#### Misconception repair 1: "The boundary or organization policy lists it, so it is granted"

**Wrong.** The same JSON statement means different things depending on the slot it occupies. In a grant slot, `Allow` adds to the set. In a ceiling slot, `Allow` only lets an existing grant through. For guardrails, AWS states that no permissions are granted by them. [aws.amazon.com](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)

So when you read a bundle, **label each document "grant" or "ceiling" before reading its statements.**

#### Misconception repair 2: "Every ceiling limits every grant path the same way, on every provider"

**Wrong, even within one provider.** These are the AWS same-account rules when a ceiling is silent about a request (an *implicit* deny):

| Who the resource policy names | Do a silent boundary or session restriction block it? |
| --- | --- |
| The role's ARN | Yes |
| The session's ARN | No |
| An IAM user's ARN (a long-lived identity, not a session) | No, for the boundary |

The difference comes from who the grant is addressed to. A grant to the role is still subject to both limits, while one addressed to the running session bypasses their silence. A related case also escapes them: a wildcard `Principal` narrowed by an `aws:PrincipalArn` condition. An explicit deny still wins in each case. [docs.amazonaws.cn](https://docs.amazonaws.cn/en_us/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-denyallow.md)

Guardrails have their own gaps. They leave untouched the identities in the organization's management account (the one that administers the organization). They also skip service-linked roles, which are special roles tied to the provider's own services. [docs.amazonaws.cn](https://docs.amazonaws.cn/en_us/organizations/latest/userguide/orgs_manage_policies_scps.html)[docs.aws.eu](https://docs.aws.eu/organizations/latest/userguide/orgs_manage_policies_scp.html)

**Across providers, even the shape changes.** Google Cloud's *principal access boundary* limits which **resources** an identity is eligible to reach, rather than listing permitted actions. It also can block some, but not all permissions. Do not carry one provider's formula to another without checking its rules. [cloud.google.com](https://docs.cloud.google.com/iam/docs/principal-access-boundary-policies)

The general form is therefore *per path*: for each grant, apply only the ceilings that provider applies to that path, combine the survivors, then subtract explicit denies.

### Exit Check (Production & Transfer)

> [!question] A. Causal explanation  
> A teammate says: "`ci-reports` cannot send alerts. I will add `sqs:*` to its permission boundary." The session is still opened with `ci/session.json`. Predict the outcome and explain the cause.

> [!check]- Answer & Why  
> **It is still denied.** The boundary stops cutting `SendMessage`, but the session restriction still does not list it. A request must pass every ceiling that applies to its path.
>
> The least-privilege repair, if the job truly needs alerts, is to add only `sqs:SendMessage` on the `alerts` queue to **both** the boundary and the session restriction. The grant already exists. `sqs:*` would open room for every queue action that any present or future grant supplies.

> [!question] B. Novel application  
> Keep the four worked-example documents. You now find this statement in the policy attached to the `acme-reports` storage container (the *bucket*):
>
> 
>
```json
{"Effect": "Allow",
 "Principal": {"AWS":
   "arn:aws:sts::111122223333:assumed-role/ci-reports/nightly"},
 "Action": "s3:PutObject",
 "Resource": "arn:aws:s3:::acme-reports/release/*"}
```
>
> 1. Can the nightly session write `release/app.tar`? Why?
> 2. Would your answer change if `Principal` named `role/ci-reports`?
> 3. Write a hardening change that holds even if someone edits the workflow, state the invariant, and give a probe that can fail.

> [!check]- Answer & Why  
> **1. Yes.** The grant names the session directly, so the session restriction's silence does not block it. The guardrail permits the write, and no explicit deny matches. The effective set is larger than `session.json` suggests.
>
> **2. Yes, it becomes deny.** A grant to the role ARN is limited by the session restriction, which covers only `nightly/*`.
>
> **3. Put an explicit deny in the permission boundary**, keeping its existing allow:
>
> 
>
```json
{"Effect": "Deny",
 "Action": "s3:PutObject",
 "Resource": "arn:aws:s3:::acme-reports/release/*"}
```
>
> An explicit deny removes the request on every grant path. The boundary is set on the role, while the session restriction is supplied by the caller. Someone who edits the workflow can drop `--policy` altogether. Also remove the stray bucket grant; the deny protects you if it returns.
>
> **Invariant:** no session of `ci-reports` can write under `acme-reports/release/`.
>
> **Probe:** with the nightly session's credentials, run this against a safe test key:
>
> 
>
```bash
aws s3api put-object --bucket acme-reports \
  --key release/probe.txt --body probe.txt
```
>
> The probe fails the invariant if the write succeeds. Also write `nightly/probe.txt` and confirm that succeeds, so that a refusal is not merely caused by broken credentials.
>
> This probe tests one action on one path. It is evidence for the invariant, not proof for every key, and it says nothing about other ways of changing objects.

### Retention Anchors

**Core primitives**

- **Grant:** adds requests to the set.
- **Permission boundary:** ceiling on one user or role.
- **Organization guardrail:** central ceiling over accounts.
- **Session restriction:** caller-supplied ceiling on one session.
- **Explicit deny:** removes a matching request.

**Causal edges**

- Grant → passes each ceiling that applies to its path → survives denies → effective.
- Ceiling silent → request cut, *if that ceiling applies to the path*.
- Ceiling lists an action with no grant → nothing happens.
- Caller omits the session restriction → that limit disappears.

**Boundary conditions**

- No ceiling present means no narrowing from that layer, not a grant.
- A resource grant to a session ARN can exceed what the boundary and session restriction list.
- Guardrails have exempt identities.
- The rules above are for one provider and one account. Check the actual provider's rules for any other case.
- An effective set describes what this principal may request directly. It does not by itself describe everything that could follow from those requests.
