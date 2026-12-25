## Identity, Resource, and Trust Policies

### Advance Organizer

You can already read one policy statement: its effect, actions, resources, and conditions. This unit answers the next question: **which documents does the cloud provider read for a given request?** If you read the wrong set, you can evaluate every statement correctly and still miss the attack path.

| You already have | This unit adds |
| --- | --- |
| Principal, action, resource | Where a policy is attached |
| Explicit deny, explicit allow, implicit deny | Which documents are consulted |
| Foothold and attack path | How a caller switches to another identity |

**Refreshers**

- **Wildcards and negated matches:** a pattern such as `*`, or an element such as `NotAction`, can match far more names than you first see.
- **Conditions and missing context:** a condition limits when a statement applies, so you must check what happens when its context key is absent.

**Scope and conventions**

- Everything here happens inside one **account**, meaning one administrative container of principals and resources with a single owner. Requests between accounts follow stricter rules that this unit does not cover.
- The evaluation rules are modeled on AWS-style behavior. Other providers arrange these documents differently, so check their documentation.
- Names such as `role:Assume` and the `cloud` command are simplified and invented.
- The CI example uses a stored credential. Secretless CI sign-in and artifact provenance are outside this unit.

> [!question] Entry Prediction  
> A build job uses the principal `ci-deployer`. Its own policy has no wildcards and never mentions any secret. It does allow `role:Assume` on `role/admin-role`.
>
> Commit to two yes/no answers:
>
> 1. Does that policy prove `ci-deployer` cannot read the production database password?
> 2. Does that policy prove `ci-deployer` can assume `admin-role`?

> [!check]- Answer & Why  
> **Both are no.**
>
> 1. Other documents can give `ci-deployer` access, either directly or through a role it can switch into.
> 2. The role has its own document saying who may assume it. If that document does not admit `ci-deployer`, the request is refused.
>
> One policy shows one side of a decision.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: start at the pipeline

A **CI (continuous integration) workflow** is a file that tells a build machine, called a **runner**, what to do when code changes.

```yaml
name: release
on:
  push:
    branches: [main]
jobs:
  publish:
    runs-on: build-runner
    env:
      CLOUD_ACCESS_KEY: ${{ secrets.CI_DEPLOYER_KEY }}  # credential for ci-deployer
    steps:
      - run: ./build.sh
      - run: cloud storage put app.tar release-artifacts/app.tar
```

The credential is set for the whole job, so `build.sh` and everything it launches can read it. It is a bearer credential: whoever copies it can act as `ci-deployer`.

Your foothold is therefore "code running inside `build.sh`". What can that code reach?

#### Document 1: attached to the caller

An **identity-attached policy** is attached to a principal (or a role). It answers, "What may *this identity* do?" It needs no `Principal` field, because the attachment already says who.

Attached to `ci-deployer`:

```json
{ "Statement": [
  { "Effect": "Allow", "Action": "storage:PutObject",
    "Resource": "bucket/release-artifacts/app.tar" },
  { "Effect": "Allow", "Action": "role:Assume",
    "Resource": ["role/release-role", "role/admin-role"] }
] }
```

A **bucket** is a named container for files in cloud storage.

#### Document 2: attached to the target

A **resource-attached policy** is attached to the thing being accessed. It answers, "Who may touch *this thing*?" It therefore must name a `Principal`.

Attached to the bucket `customer-exports`:

```json
{ "Statement": [
  { "Effect": "Allow", "Principal": "principal/ci-deployer",
    "Action": "storage:GetObject",
    "Resource": "bucket/customer-exports/latest.csv" }
] }
```

Nothing in `ci-deployer`'s own policy mentions this file, yet it can read it.

#### Documents 3 and 4: the role

A cloud **role** is an identity that another caller can temporarily act as. This differs from a Kubernetes Role, which is only a list of rules.

A cloud role carries two kinds of document. Its **role trust policy** says who may assume it:

```json
{ "Statement": [
  { "Effect": "Allow", "Principal": "principal/ci-deployer",
    "Action": "role:Assume" }
] }
```

Its identity-attached policy says what it may do once assumed:

```json
{ "Statement": [
  { "Effect": "Allow", "Action": "secret:GetValue",
    "Resource": "secret/prod/db-password" }
] }
```

Both belong to `release-role`. A **secret** is a stored sensitive value, such as a password. The other role, `admin-role`, has a trust policy naming only `principal/ops-lead`.

#### The temporary role session

When an assume request succeeds, the provider issues a **temporary role session**: a new set of credentials with an expiry time, which acts as the role.

```bash
cloud role assume role/release-role
# returns: key ID, secret key, session token, expiry time

# run the next command using those returned values
cloud secret get prod/db-password
```

The second request comes from a `release-role` session, so the provider reads `release-role`'s identity policy. It does not add `ci-deployer`'s identity permissions to the session. The caller still holds its original credential and can use whichever one suits the next step.

You have met another source of temporary credentials: on many clouds, the instance metadata endpoint returns them for a role associated with the machine.

#### Representational: the whole picture

```mermaid
flowchart LR
    C["ci-deployer<br/>(own identity policy)"]
    A["release-artifacts bucket"]
    E["customer-exports bucket<br/>(resource policy)"]
    R["release-role<br/>(trust policy names ci-deployer)"]
    S["release-role session<br/>(role's identity policy)"]
    D["prod/db-password"]
    X["admin-role<br/>(trust policy names ops-lead)"]

    C -->|"upload: identity policy allows"| A
    C -->|"read: resource policy allows"| E
    C -->|"assume request: accepted"| R
    R -->|"issues temporary credentials"| S
    S -->|"read: role's policy allows"| D
    C -.->|"assume request: refused"| X
```

| Request | Documents consulted | Whose consent is needed |
| --- | --- | --- |
| Direct call (read, write, delete) | Caller's identity policies, plus the target's resource policy if it has one | Inside one account, **either** side can grant |
| Assume a role | Target role's trust policy, plus caller's identity policies | The **role must consent**; the caller's side depends on how it is named |
| Call made with a session | The role's identity policies, plus the target's resource policy | Same as a direct call, with the role as caller |

#### Abstract: the invariant rule

A trust policy can name a caller in two ways:

- **Exactly** (`principal/ci-deployer`). Inside one account, this is enough by itself.
- **Account-wide** (`account/shop`). This means "principals in this account may, if their own identity policy also allows it."

In AWS syntax, these appear as a `Principal` object holding a full resource name, and the action is `sts:AssumeRole`.

For a direct call:

$$
\text{allowed} = \text{no deny} \text{ and } (\text{identity allows} \text{ or } \text{resource names caller and allows})
$$

For an assume request:

$$
\text{allowed} = \text{no deny} \text{ and } \big(\text{trust names caller exactly} \text{ or } (\text{trust names account} \text{ and } \text{identity allows})\big)
$$

"No deny" means that no consulted document has an explicit deny matching this request. "Allows" and "deny" still depend on matching actions, resources, and conditions.

#### Worked example: trace and cut the password path

| Step | Precondition → action → gain | Evidence | Why it works |
| --- | --- | --- | --- |
| 1 | Code in `build.sh` → reads environment → `ci-deployer` credential | Workflow `env` block | Bearer credentials work for any holder |
| 2 | Credential → assumes `release-role` → role session | Trust statement | Trust names the caller exactly, and no deny matches |
| 3 | Session → reads secret → database password | Role's identity policy | The role is now the caller |

**Choosing the cut point.** Deleting `role:Assume` from `ci-deployer`'s policy looks like a fix. It is not, because the trust policy names `ci-deployer` exactly and is enough by itself. Remove that trust entry, or add an explicit deny.

**Invariant:** `ci-deployer` cannot start a new `release-role` session.

**Negative probe:** using `ci-deployer`'s credential, run `cloud role assume role/release-role`. It must be refused as access denied. If it returns credentials, the invariant is false.

Also check whether the secret has a resource policy naming `ci-deployer`, since that would be a separate route. Sessions issued before your edit remain usable until they expire or are explicitly blocked.

#### Faded example: you finish the trace

> [!question] Can `log-agent` obtain `q4.csv` by any route?
>
| Document | Contents |
| --- | --- |
| `log-agent` identity policy | Allow `role:Assume` on `role/report-role` |
| `report-role` trust policy | Allow `account/shop` to `role:Assume` |
| `report-role` identity policy | Allow `storage:GetObject` on `bucket/finance/q4.csv` |
| `finance` bucket resource policy | **Deny** `principal/log-agent` `storage:GetObject` on `bucket/finance/q4.csv` |
>
> - **Step 1 (done):** A direct read by `log-agent` is refused, because the bucket's explicit deny matches.
> - **Step 2 (half done):** The trust policy is account-wide, so the assume request also needs ______. Result: ______.
> - **Step 3 (yours):** For a read using the session, who is the caller, and does the deny match?

> [!check]- Answer & Why  
> **Step 2:** it also needs an identity allow on the caller's side. `log-agent` has one, so the assume request succeeds.
>
> **Step 3:** the caller is now a `report-role` session. The deny names only `principal/log-agent`, so it does not match. The role's identity policy allows the read, and **the file is obtained**.
>
> A deny blocks only the requests it matches. To close both routes, stop the role assumption or make the deny cover `report-role` too. The second choice also blocks every other user of that role from this file.

---

### First-Principles Mechanism & Misconceptions

#### Why there are separate places to write a grant

The provider must decide whether *this caller* may do *this action* to *this target*. An administrator can reasonably write that decision from either end:

- From the caller's end: "this job may upload releases."
- From the target's end: "these principals may read this bucket."

Inside one account, both ends belong to the same owner, so a grant at either end normally counts.

Assuming a role is more sensitive, because it changes which identity is speaking. If the caller's policy were enough, a broad `role:Assume` on `*` would open every role. The trust policy lets each role refuse, however generous the caller's policy is.

**Boundary condition:** a trust policy is a special kind of resource-attached policy, attached to a role. Unlike an ordinary bucket, the role cannot be entered on the strength of the caller's identity policy alone. Some other resource types, notably encryption keys on some providers, also require the resource's own policy to opt in.

#### Misconception 1: "A principal's own policies show everything it can access"

**Predict:** you audit `ci-deployer` by reading its identity policy and find one upload and two assume targets.

**Refute:** it can also read `latest.csv`, granted by the bucket. It can read the database password, granted to a role it can enter.

**Repair:** ask three questions.

1. What do its identity policies allow?
2. Which resource policies name it?
3. Which role trust policies admit it?

For every role it can assume, ask the same questions about that role.

#### Misconception 2: "Permission to assume a role is enough"

**Predict:** `ci-deployer` is allowed `role:Assume` on `admin-role`, so it can become an administrator.

**Refute:** the request is refused. The trust policy names only `ops-lead`, so the role has not consented.

**Repair:** always open the target's trust policy. Treat the caller's allow as a request the role can still reject.

#### Misconception 3: "No wildcards means no privilege escalation"

**Predict:** every resource in the example is spelled out, so `ci-deployer` is confined to its listed tasks.

**Refute:** the path to the password uses only exact names.

**Repair:** wildcards control how many names *one statement* matches. They say nothing about what the identities it reaches can do next. Follow each role.

#### What other controls do not tell you

A base-image scan for **CVEs** (publicly cataloged software flaws) can come back clean while `build.sh` holds `ci-deployer`'s credential. The scan checks image contents. It does not evaluate these policies or prove that build code is trustworthy.

Running the build in a container does not remove the problem either. A container shares the host kernel, so it is not VM-grade isolation. Even a strong VM boundary would not stop code inside it from using a credential it was given.

---

### Contrasting Cases

#### Assume requests: change one thing at a time

| Case | Trust policy | Caller's identity policy | Result | Reason |
| --- | --- | --- | --- | --- |
| A | Names caller exactly | Silent | Accepted | Exact trust is enough in this model |
| B | Names account | Allows assume | Accepted | Both halves present |
| C | Names account | Silent | Refused | Account-wide trust still needs a caller-side allow |
| D | Names someone else | Allows assume on `*` | Refused | The role has not consented |
| E | Names caller exactly | Explicitly denies assume | Refused | Explicit deny wins |

#### Direct calls

| Case | Identity policy | Resource policy | Result |
| --- | --- | --- | --- |
| F | Silent | Names and allows caller | Allowed |
| G | Allows | None attached | Allowed |
| H | Allows | Explicitly denies caller | Refused |
| I | Silent | Silent | Refused (implicit deny) |

#### Non-example: trust is not permission to do the job

Suppose a trust policy admits `ci-deployer`, but the role has no identity policy and no resource policy names it. The assume request succeeds, yet reading the secret fails.

A trust policy controls **who may become the role**. It does not list what the session may then do.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each explanation.

> [!question] 1. Mechanism recall  
> For (a) a direct call and (b) an assume request, name the documents consulted and whose consent is needed.

> [!check]- Answer & Why  
> **(a)** The caller's identity policies and the target's resource policy. Inside one account, an allow from either can suffice, provided no explicit deny matches.
>
> **(b)** The role's trust policy and the caller's identity policies. The role must consent. Exact trust can suffice; account-wide trust also needs an identity allow. Any matching deny refuses the request.
>
> The difference exists because assuming a role changes the identity used for later requests.

> [!question] 2. Discrimination  
> This statement is in a policy attached to `role/deploy-role`:
>
> 
>
```json
{ "Effect": "Allow", "Action": "role:Assume", "Resource": "role/audit-role" }
```
>
> Is it a trust policy for `deploy-role`, a trust policy for `audit-role`, or neither? What else must you read?

> [!check]- Answer & Why  
> **Neither.** It is an identity-attached policy of `deploy-role`: it says what that role may request, and it has no `Principal` field.
>
> You must read `audit-role`'s trust policy to learn whether it consents. You also need to check for matching denies. The word "role" in a filename or resource does not make a document a trust policy.

> [!question] 3. Novel transfer  
> You have code execution in a pod. Its process status shows:
>
> 
>
```plaintext
Uid:    10001  10001  10001  10001
CapEff: 0000000000000000
Seccomp:        2
```
>
> The pod uses its own network namespace. No network policy restricts its outgoing traffic, and the metadata endpoint returns session credentials for `role/node-role` to it.
>
| Document | Contents |
| --- | --- |
| `node-role` identity policy | Allow `role:Assume` on `role/backup-role` |
| `backup-role` trust policy | Allow `account/shop` to `role:Assume` |
| `backup-role` identity policy | Allow `storage:GetObject` on `bucket/db-backups/nightly.dump` |
>
> No other documents apply. Trace the path, then give one cut point and a probe.

> [!check]- Answer & Why
>
> 1. Code in the pod requests the metadata endpoint and gains a `node-role` session.
> 2. That session assumes `backup-role`. The trust is account-wide, and `node-role`'s identity policy supplies the other half.
> 3. The `backup-role` session reads `nightly.dump`.
>
> The process is non-root, has no effective capabilities, and runs under a seccomp filter (mode 2). None of that stops this path, which uses ordinary network requests. No container escape is needed.
>
> **One cut:** block the pod's egress to the metadata endpoint with an enforced network policy. **Probe:** from a pod under that policy, request the credential path. It must obtain no credentials.
>
> This cut protects against that pod foothold. It leaves the `node-role` to `backup-role` route open to anyone who gets a `node-role` session another way. Removing the account-wide trust or the assume allow would close that route, but first check who legitimately needs it.

> [!question] 4. Spiral link: Kubernetes RBAC  
> Compare these:
>
> - A RoleBinding gives a service account a Role that can read Secrets.
> - A cloud trust policy lets a principal assume a role that can read secrets.
>
> What changes about the caller's identity? How does the Kubernetes `impersonate` verb differ from trust-based assumption?

> [!check]- Answer & Why  
> With a RoleBinding, the service account reads Secrets **as itself**. The binding applies the Role's rules to it, with no switch.
>
> With cloud role assumption, the caller obtains a session and reads **as the role**, using temporary credentials.
>
> `impersonate` also lets a caller act as another identity, but RBAC grants it to the caller. The impersonated identity has no separate trust policy through which to consent. Kubernetes RBAC also has only allow rules, while the cloud model here includes explicit denies.

---

### Retention Anchors

**Primitives**

- **Identity-attached policy:** what this identity may do.
- **Resource-attached policy:** who may touch this thing.
- **Role trust policy:** who may become this role.
- **Temporary role session:** expiring credentials that act as the role.

**Causal edges**

- Direct call → check both caller and target.
- Assume request → the role's trust policy must admit the caller.
- Accepted assume → new session → the role's permissions apply.
- Exact trust can grant assumption by itself → deleting the caller's allow may not cut the path.
- Trust entry removed → no new sessions through it, but issued sessions do not vanish.

**Refuted**

- "Its own policy shows all its access." Resources and roles can add more.
- "An assume allow is enough." The role must consent.
- "No wildcards, no escalation." Exact names can still form a path.
- "A hardened container or clean image scan covers this." Neither evaluates what a held credential may do.
