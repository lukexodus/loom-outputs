## Federated Pipeline Identity With OIDC

### Advance Organizer

**Where you are:** Chapter 8, Pipeline Identity and Artifact Provenance. The last unit showed how a signature protects a set of claims. This unit uses such a token to let a pipeline into a cloud account.

**What you bring:**

- **ch05.it06:** A role's *trust policy* says who may become the role, and its permissions policies say what the role may do.
- **ch07.it03:** A job can use any secret or token that is passed to it.
- **ch08.it01:** A signed claims token is a list of statements that anyone with the public key can check for tampering.

**The problem:** A deploy job needs cloud permissions. Storing a permanent cloud key as a pipeline secret works, but whoever copies the key keeps access until someone revokes it. The alternative stores no cloud key: the job receives a signed statement of *what it is* and swaps it for temporary credentials.

**OIDC** (OpenID Connect) is a standard for one system to vouch for an identity to another using signed tokens. **Federated** means your cloud accepts identities vouched for by an outside system, without creating a stored password or key for each one.

---

> [!question] Entry Prediction  
> Your cloud account accepts tokens from a hosted CI platform (CI is the automated build-and-deploy service). Many unrelated customers share that platform.
>
> An old role's trust policy checks that the token comes from this platform and is addressed to your cloud's token service. It checks nothing else.
>
> A stranger writes a workflow in **their own** repository, asks the platform for a token addressed to that service, and names your role. Do they get a session? Commit to yes or no, and name the check that decides it.

> [!check]- Answer & Why  
> **Yes.** The platform really did sign the token, so the signature is valid. The issuer is the one you registered. The address matches, because the requesting job gets to choose it. No test mentions a repository, so nothing tells your job apart from the stranger's. The stranger only needs to learn the role's name, and a name is not a credential.
>
> Some clouds now block this mistake when a policy is saved. AWS fails the creation or update of a role whose trust policy does not test the required claims for recognized shared providers, but does not apply this to existing trust policies. Old roles still need to be read by you. [aws.amazon.com](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_oidc_secure-by-default.md)

---

### Concrete-to-Abstract Model

#### The job

The syntax here is GitHub-style and AWS-style. Other vendors use different names for similar steps.

```yaml
on:
  push:
    branches: [main]
permissions: {}
jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      id-token: write        # this job may ask for an identity token
      contents: read
    steps:
      - uses: actions/checkout@<full-commit-hash>
      - name: Get a token, then swap it for a session
        run: |
          TOKEN=$(curl -s \
            -H "Authorization: bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
            "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=sts.amazonaws.com" \
| jq -r .value)
          SESSION=$(aws sts assume-role-with-web-identity \
            --role-arn arn:aws:iam::111122223333:role/shop-deploy \
            --role-session-name deploy-run \
            --web-identity-token "$TOKEN")
```

`curl` sends a web request, and `jq` picks one field out of the JSON reply. `id-token: write` only allows the token to be requested and grants no write access to other resources. [docs.github.com](https://docs.github.com/en/actions/reference/security/oidc)

#### The token, decoded

A **JWT** (JSON Web Token) is the common text format for a signed claims token. Its contents, decoded and shortened, with illustrative values:

```json
{
  "iss": "https://token.actions.githubusercontent.com",
  "sub": "repo:acme@5521/shop@90311:ref:refs/heads/main",
  "aud": "sts.amazonaws.com",
  "iat": 1798170000,
  "exp": 1798170300,
  "repository": "acme/shop",
  "event_name": "push"
}
```

| Claim | Plain meaning | Question it answers |
| --- | --- | --- |
| `iss` | **Issuer**: the web address of the signer | Who is vouching? |
| `sub` | **Subject**: a string naming the workload | Who is this about? |
| `aud` | **Audience**: the intended recipient | Who is this meant for? |
| `iat`, `exp` | Issued-at and expiry times, in seconds | Is it still usable? |

The system that authenticates a workload and signs such tokens is the **identity provider**. Its `iss` value is how the cloud recognizes it. It publishes its public keys on the web, so the cloud can check signatures without sharing a secret.

The numbers in `sub` are permanent IDs for the owner and repository. Repositories created after July 15, 2026 use this form by default. Older ones keep the name-only form unless they opt in, so read the format a real token carries. [docs.github.com](https://docs.github.com/en/actions/reference/security/oidc)

#### The cloud side

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::111122223333:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": "repo:acme@5521/shop@90311:ref:refs/heads/main"
      }
    }
  }]
}
```

An **ARN** is AWS's full name for a cloud object. `Principal.Federated` points to the account's registration of the issuer. The `Condition` compares claims from the token with expected strings.

The **exchange for short-lived credentials** is the step where the cloud's **token service** (STS) checks the token and returns temporary credentials for the role. They consist of an access key ID, a secret access key, and a security token, and last one hour by default. [aws.amazon.com](https://docs.aws.amazon.com//STS/latest/APIReference/API_AssumeRoleWithWebIdentity)

#### The structure

```mermaid
sequenceDiagram
    participant J as Pipeline job
    participant I as Identity provider
    participant T as Cloud token service
    participant A as Cloud API
    J->>I: Hop 1 - request a token for a chosen audience
    Note over I: Is this job allowed to ask?
    I-->>J: Hop 2 - signed token with iss, sub, aud, exp
    J->>T: Hop 3 - token plus role name
    T->>I: Obtain published public keys
    Note over T: Issuer, signature, time, audience, trust policy
    T-->>J: Temporary session credentials
    J->>A: Hop 4 - request signed with session credentials
    Note over A: Session unexpired? Action permitted?
```

| Hop | What is verified | What is **not** verified |
| --- | --- | --- |
| 1. Job asks issuer | The job holds the request credential that `id-token: write` provides | Which step or program inside the job is asking |
| 2. Issuer signs | The issuer fills in `sub` from its own record of the run. The job may choose `aud` | Nothing is checked by your cloud yet |
| 3. Token service | Issuer is registered, signature is valid, time is valid, audience is accepted, trust conditions are true | Who is carrying the token, what code ran, whether anyone reviewed it |
| 4. Cloud API | Session is genuine and unexpired, and the action survives ceilings and denies | The trust policy is not run again |

**Invariant:**

$$
\text{session issued} \Rightarrow \text{registered issuer and valid signature and in time and accepted audience and true trust conditions}
$$

Read $\Rightarrow$ as "only happens if". The **signature** shows who wrote the claims. The **trust conditions** decide whether those claims describe a workload you want.

**Probe that can fail:** run the same exchange from a scratch branch and expect a denial. If it returns a session, the trust policy is wider than intended. Run it from `main` too, which should succeed, so that a broken script is not mistaken for a working denial.

**Link to ch06.it06:** a pod mapped to a cloud role can follow the same shape. The cluster signs a service account token, and the token service checks it and returns a role session.

| Role in the chain | Pipeline case | Pod case |
| --- | --- | --- |
| Identity provider | CI platform | Cluster's token issuer |
| Subject names | A repository and its run context | A cluster namespace and service account |
| What theft requires | Running code in the job, or copying its token | Reading the token file, or copying the token |

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: trace `shop-deploy` end to end

The role's permissions policy is:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "s3:PutObject",
    "Resource": "arn:aws:s3:::acme-shop-releases/*"
  }]
}
```

This lets the session upload files into one storage bucket.

1. **Find who can ask.** Only `deploy` has `id-token: write`. *Why first:* a job that cannot obtain a token cannot start this chain.
2. **Predict the subject.** The trigger is a push to `main`, and the job names no deployment environment, so `sub` ends in `ref:refs/heads/main`. *Why:* the trust test compares against this string. A job that names an environment gets the environment name in its subject in place of the branch. [docs.github.com](https://docs.github.com/en/actions/reference/security/oidc)
3. **Evaluate the exchange.** Check issuer, signature, time, audience, then subject. *Why all of them:* one failure refuses the session.
4. **Follow the session.** Its one grant is uploading to the bucket. *Why:* identity checks end at hop 3, and damage is set by hop 4.
5. **State the graph edge.** `deploy job on main` → *can-become* → `shop-deploy` → *can-control* → release files.
6. **State what remains.** Any program running inside `deploy`, including a dependency's install-time script, can use the two request variables to get its own token. *Why:* the subject names the job's context, not an individual program within it.

So a correct trust policy does not protect you from hostile code **inside** the trusted job. You still need hash-locked dependencies, pinned actions, and a split between untrusted build and privileged release.

#### Faded step: run the decision table

Use the trust policy above. Rows 1 and 2 are done for you.

| Case | Presented to the token service | Result | Deciding check |
| --- | --- | --- | --- |
| 1 | Genuine token from the `main` deploy job, in time | Accept | All pass |
| 2 | Genuine token from a stranger's repository, same `aud` | Deny | Subject condition |
| 3 | Case 2's token, with `sub` hand-edited to match yours | ? | ? |
| 4 | Case 1's token, copied and sent from an attacker's laptop one minute later | ? | ? |
| 5 | Case 1's token, sent the next day | ? | ? |

> [!question] Faded Step  
> Complete cases 3, 4, and 5.

> [!check]- Answer & Why
>
> - **Case 3: Deny, signature.** The signature covers the original claims. Editing `sub` breaks it, and the attacker lacks the issuer's private key.
> - **Case 4: Accept.** The token is a bearer credential. The exchange shown here does not check which machine sends it. A token printed to a log or saved in a shared file is therefore usable until it expires.
> - **Case 5: Deny, time.** `exp` has passed. A session already obtained from the token has its **own** expiry and does not end when the token does.

#### Misconception repair 1: "The right issuer signed it, so it is our repository"

Compare two genuine tokens:

| Claim | Your job | Stranger's job |
| --- | --- | --- |
| `iss` | same platform | same platform |
| Signature | valid | valid |
| `aud` | `sts.amazonaws.com` | `sts.amazonaws.com` |
| `sub` | `repo:acme@5521/shop@90311:...` | `repo:mallory@7788/toys@12004:...` |

The issuer signs for every customer. Its signature means "this platform observed this run", never "this run is yours". Only a test on an identifying claim makes that distinction. This is the *confused deputy* pattern again: the token service will act for the wrong caller unless the policy binds it to the right one.

#### Misconception repair 2: "Short-lived credentials cannot do real damage"

Suppose someone adds this statement to `shop-deploy`. It contains no wildcard:

```json
{
  "Effect": "Allow",
  "Action": "iam:CreateAccessKey",
  "Resource": "arn:aws:iam::111122223333:user/ops-admin"
}
```

A script holding the session can create a **permanent** key for `ops-admin` within seconds. The session expires within the hour, but the new key remains until someone disables or deletes it.

The graph is now `job` → `shop-deploy` → `ops-admin`. A short lifetime limits how long **that session** works. It does not undo stolen data, changed resources, or new credentials. Removing wildcards also leaves this edge in place.

---

### Exit Check (Production & Transfer)

> [!question] 1. Causal explanation  
> A colleague says: "We verify the signature, so only our pipeline can assume the role." Explain the gap, and say which check in which hop closes it.

> [!check]- Answer & Why  
> A valid signature shows that the issuer wrote these claims and that nobody changed them. A shared issuer writes valid tokens for many unrelated customers. The gap closes at **hop 3**, when the trust policy tests a claim that identifies the intended workload, mainly `sub`. The audience only says who the token is for, and the requesting job can choose it.

> [!question] 2. Novel application  
> In `acme/shop`, `main` is protected but other branches are not. Mallory can push branches. A role `shop-release` has these two pieces.
>
> Trust condition (`*` matches any run of characters):
>
> 
>
```json
"Condition": {
  "StringEquals": {
    "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
  },
  "StringLike": {
    "token.actions.githubusercontent.com:sub": "repo:acme@5521/shop@90311:*"
  }
}
```
>
> Permissions:
>
> 
>
```json
"Statement": [
  { "Effect": "Allow",
    "Action": ["lambda:CreateFunction", "lambda:InvokeFunction"],
    "Resource": "arn:aws:lambda:us-east-1:111122223333:function:report" },
  { "Effect": "Allow",
    "Action": "iam:PassRole",
    "Resource": "arn:aws:iam::111122223333:role/app-admin" }
]
```
>
> Lambda runs your code in the cloud under a role you pass to it. Assume `app-admin` trusts Lambda and no organization guardrail or other ceiling blocks these actions. Trace Mallory's path hop by hop and name two cut points.

> [!check]- Answer & Why
>
> 1. Mallory pushes a branch `tmp` containing a new workflow that triggers on that push and grants itself `id-token: write`. Protection on `main` never applies.
> 2. The issuer truthfully signs `sub` as `repo:acme@5521/shop@90311:ref:refs/heads/tmp`.
> 3. Issuer, signature, time, and audience pass. The pattern matches **any** context in the repository, so the subject passes too.
> 4. The session creates `report` with Mallory's code, passes it `app-admin`, and invokes it. The code now runs as `app-admin`.
>
> Path: `any branch job` → *can-become* → `shop-release` → *can-become* (PassRole plus compute) → `app-admin`.
>
> **Cut 1:** narrow the subject test so that `tmp` does not match. **Cut 2:** remove the `iam:PassRole` grant, or pass only a role with the permissions the function needs. Apply both: the first limits who enters, and the second limits what an intruder gains. Nothing was forged. Every check did exactly what was written.

> [!question] 3. Transfer  
> The trust policy now accepts only the `main` subject. A workflow triggered by `pull_request_target` (it runs with the base repository's authority) has `id-token: write`, checks out a fork contributor's code, and runs its tests. Does the tight subject test protect the role?

> [!check]- Answer & Why  
> **No.** [Inference] For this trigger, the run's context is the base branch, so its subject can read as `main` although the code came from a fork. Confirm by inspecting the claims of a real run. Whatever the subject string says, the contributor's code runs in a job that is allowed to request tokens. Cut the path in the workflow: do not run contributor code in a privileged job, and give the test job no `id-token: write`. By contrast, a restricted `pull_request` run from a fork normally cannot obtain the token.

---

### Retention Anchors

**Core primitives**

- **Identity provider / issuer (`iss`):** signs statements about workloads.
- **Subject (`sub`):** which workload the statement is about.
- **Audience (`aud`):** which recipient the statement is meant for.
- **Exchange:** a checked token goes in, and a temporary role session comes out.

**Causal edges**

- Permission to request a token → any program in that job can obtain one.
- Valid signature + shared issuer → authentic claims, but not necessarily *your* workload.
- Loose subject test → more jobs gain the *can-become* edge.
- Short session + powerful permissions → lasting damage is still possible.

**Boundary conditions**

- The token and the session expire separately.
- Both are bearer credentials: keep them out of logs, files, and shared caches.
- Trust conditions describe the run's context. They do not inspect the code.
- To trace a bundle, ask at every hop: *who can do this, what is checked, and what is assumed?*

**Next:** ch08.it03 turns the reading of trust conditions into writing them.

Sources:

- [OpenID Connect reference, GitHub Docs](https://docs.github.com/en/actions/reference/security/oidc)
- [Identity-provider controls for shared OIDC providers, AWS IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_oidc_secure-by-default.md)
- [AssumeRoleWithWebIdentity, AWS STS API](https://docs.aws.amazon.com//STS/latest/APIReference/API_AssumeRoleWithWebIdentity)
