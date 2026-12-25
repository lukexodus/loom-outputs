## Writing OIDC Trust Conditions

### Advance Organizer

**Goal.** Write a role trust policy from memory, then predict whether a genuine, validly signed token from another repository, branch, or pull request is accepted.

**Refreshers**

- **Confused deputy (ch06.it05):** a service trusted to act for many callers can be used by the wrong one unless the policy checks *which* caller this is.
- **Privileged triggers (ch07.it04):** some workflow runs hold the base repository's authority while processing contributor-controlled input.
- **Pipeline federation (ch08.it02):** a job obtains a signed claims token from an identity provider and exchanges it for short-lived cloud credentials.

**Terms used here**

| Term | Plain meaning |
| --- | --- |
| Claim | One named field inside the signed token |
| `iss` (issuer) | Who signed the token |
| `aud` (audience) | Which service the token is meant for |
| `sub` (subject) | A text string describing which workload the token was issued to |
| Trust policy | The JSON on a role that says who may assume it |
| Git ref | The full name of a branch (`refs/heads/main`) or a git tag (`refs/tags/v1`) |
| ARN | Amazon Resource Name, the full identifier of a cloud object |

**When this applies.** Use it whenever a cloud role trusts tokens from an outside issuer. Examples here use AWS-style IAM JSON and GitHub Actions on GitHub.com, with the default subject layout.

> [!question] Entry Prediction  
> A team deleted its stored cloud keys and switched to OIDC. The role's trust policy allows the GitHub issuer with this condition:
>
> 
>
```json
"Condition": {
  "StringLike": {
    "token.actions.githubusercontent.com:sub": "repo:acme*"
  }
}
```
>
> Which runs can assume the role?
>
> 1. A push to `main` in `acme/payments`
> 2. A pull request run from a branch inside `acme/sandbox`
> 3. A workflow in `acme-evil/anything`, owned by a stranger

> [!check]- Answer & Why  
> **All three**, provided each job may request a token and asks for an audience the cloud accepts.
>
> One issuer signs tokens for every repository on GitHub.com, so the stranger's token has a perfectly valid signature. Only your conditions tell callers apart. `*` matches any run of characters, so `repo:acme*` also matches `repo:acme-evil/...`.
>
> This is the confused deputy again: the issuer serves everyone, and your policy failed to say *whose* token counts. Removing stored keys removed one theft path and opened a new entrance that you must restrict yourself.

### Conceptual Why + Worked Example

#### Start with what the cloud actually sees

Here is the relevant part of a decoded token (IDs are made up):

```json
{
  "iss": "https://token.actions.githubusercontent.com",
  "aud": "sts.amazonaws.com",
  "sub": "repo:acme@111111/payments@222222:ref:refs/heads/main",
  "exp": 1798200000
}
```

The `@111111` and `@222222` parts are permanent numeric IDs for the owner and repository. Repositories created after July 15, 2026 use this form by default. Older ones keep the name-only form (`repo:acme/payments:...`) unless they opt in, although renaming or transferring a repository after that date also switches it. [github](https://github.com/github/docs/blob/main/content/actions/reference/security/oidc.md)

The cloud does **not** see your YAML file, your `if:` lines, or your intentions. It sees claims.

#### How `sub` gets built

```mermaid
flowchart TD
    J["Job requests a token<br/>(needs id-token: write)"] --> E{"Does the job declare<br/>an environment?"}
    E -- yes --> S1["repo:OWNER/REPO:environment:NAME<br/>branch is NOT recorded"]
    E -- no --> P{"Triggered by<br/>pull_request?"}
    P -- yes --> S2["repo:OWNER/REPO:pull_request<br/>branch is NOT recorded"]
    P -- no --> S3["repo:OWNER/REPO:ref:FULL-REF<br/>branch or git tag"]
```

`OWNER/REPO` stands for either name form. The order matters: a declared environment takes the place of both the branch form and the pull-request form. [github](https://github.com/github/docs/blob/main/content/actions/reference/security/oidc.md)

#### Three tools for narrowing trust

1. **Exact subject match.** Compare `sub` with `StringEquals` against one complete string. `StringEquals` treats `*` as an ordinary character, so nothing expands.
2. **Audience restriction.** Require `aud` to equal the service that should receive the token. This stops a token issued for some *other* service from being presented here. It does **not** identify the repository, because any workflow can ask for any audience.
3. **Branch or environment binding.** Choose a `sub` ending that names the release context: `ref:refs/heads/main` or `environment:production`.

#### Worked example

The workflow to be trusted:

```yaml
on:
  push:
    branches: [main]
permissions: {}
jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@<full-commit-hash>
      - uses: aws-actions/configure-aws-credentials@<full-commit-hash>
        with:
          role-to-assume: arn:aws:iam::111122223333:role/payments-publish
          aws-region: us-east-1
      - run: ./scripts/publish.sh
```

**Step 1: Derive the subject.** No environment, and the trigger is `push` to `main`, so the diagram gives the third form. *Why first:* you cannot match a string you have not predicted.

**Step 2: Fix the audience.** This login action asks for `sts.amazonaws.com` by default. *Why:* the policy and the request must name the same recipient.

**Step 3: Write the policy.**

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
        "token.actions.githubusercontent.com:sub": "repo:acme@111111/payments@222222:ref:refs/heads/main"
      }
    }
  }]
}
```

- `Principal` names the issuer. This admits the issuer's signature, not any particular repository.
- `Action` is the token-for-credentials exchange.
- The two condition keys must **both** be true.

The general rule, now that you have seen the parts:

$$
\text{accept} = \text{valid signature from the issuer} \wedge \text{unexpired} \wedge \text{aud matches} \wedge \text{sub matches} \wedge \text{no deny}
$$

**Step 4: Test with a decision table.** Include cases you expect to be refused.

| # | Token comes from | Verdict | Why |
| --- | --- | --- | --- |
| 1 | Push to `main`, this repository | Accept | Both strings match |
| 2 | Push to branch `main-hotfix` | Deny | Not the same string |
| 3 | Pull request run, same repository | Deny | Ends in `:pull_request` |
| 4 | `main` of `acme/payments-test` | Deny | Different repository name and ID |
| 5 | `main`, audience left as the owner URL | Deny | `aud` differs |
| 6 | Same job with `environment: staging` added | Deny | Ending becomes `environment:staging` |
| 7 | A **different** workflow file on `main` with `id-token: write` | **Accept** | Its `sub` is identical |

Row 7 is the important surprise. The condition selects a *context* (repository plus branch), not a particular file or script. Protect `main` accordingly. The `branches: [main]` line in the YAML is not the protection, since someone editing a workflow on another branch can change it. The cloud-side `sub` check is what refuses that run.

#### Why a trailing wildcard is not "slightly wider"

These patterns use the shorter name-only form and `StringLike`:

| Pattern ending | Author meant | Also admits |
| --- | --- | --- |
| `repo:acme/payments:ref:refs/heads/main*` | `main` | `maintenance`, `main-old`, `main/anything` |
| `repo:acme/payments:ref:refs/heads/*` | Our branches | Any branch a person with push access creates |
| `repo:acme/payments:*` | This repository | All branches, git tags, pull request runs, environments |
| `repo:acme/payments*` | This repository | `acme/payments-sandbox` in every context |
| `repo:acme*` | Our organization | Outsiders such as `acme-evil` |

A wildcard widens the set from one string to *every string that fits*, and other people may get to choose those strings.

AWS will not catch most of this for you. IAM checks that the GitHub `sub` condition exists and is not made only of wildcard characters. A pattern such as `repo:acme*` contains ordinary characters, so it passes that check. [aws.amazon.com](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html)

### Faded Example

A release job now uses an environment:

```yaml
on:
  push:
    branches: [main]
permissions: {}
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    permissions:
      contents: read
      id-token: write
```

> [!question] Fill the gaps (repository: `acme@111111/payments@222222`)
>
> 1. The token's `sub` is: `__________`
> 2. Complete the condition:
>
> 
>
```json
"Condition": {
  "______": {
    "token.actions.githubusercontent.com:aud": "______",
    "token.actions.githubusercontent.com:sub": "______"
  }
}
```
>
> 3. Which GitHub-side setting must exist, and why?
> 4. A collaborator pushes branch `test` with an edited workflow that runs there and declares `environment: production`. Accepted?

> [!check]- Answer & Why
>
> 1. `repo:acme@111111/payments@222222:environment:production`
> 2. `StringEquals`, `sts.amazonaws.com`, and the string from step 1.
> 3. The `production` environment needs a **deployment branch rule** allowing only `main`, ideally with required reviewers. The subject no longer records the branch, so GitHub must enforce it before the job runs.
> 4. **Without the rule, yes:** the token's `sub` is identical to the real release. **With the rule, no:** GitHub blocks the job, so it never gets that token.
>
> Environment binding is therefore two controls working together: an exact match in the cloud and a protected environment in the pipeline. Also check that the environment is configured before relying on it. A workflow naming a missing environment can create it with no protection rules.

### Boundary Conditions & Failure Modes

#### The subject may not look as you expect

- **Name form.** A name-only condition will not match a token carrying IDs. The tempting repair, `repo:acme*`, recreates the hole from the Entry Prediction. Read the repository's actual subject prefix from its OIDC settings.
- **Custom layouts.** Owners can change which claims make up `sub`. A custom layout replaces the whole default string, so the diagram above no longer applies. [github](https://github.com/github/docs/blob/main/content/actions/reference/security/oidc.md)

#### A correct match can still admit hostile code

- **Code inside the trusted job.** Any step in a job holding `id-token: write` can request a token, including an install-time script or a third-party action.
- **Privileged follow-up runs.** A `workflow_run` job runs in the default branch's context. If it executes files produced by a pull request run, that contributor code can obtain a `main` subject.
- **`pull_request_target`.** [Unverified] The subject reference does not clearly say how this trigger is labeled. Decode a real token in a test repository, and never assume it will be refused.

#### Other limits

- **Other statements.** A second `Allow` statement in the trust policy (a forgotten user or account) is a separate entrance. Tight OIDC conditions do not restrict it.
- **After the exchange.** The issued credentials are bearer credentials. A process that copies them can use them elsewhere until they expire, without presenting the OIDC token again.

#### Admission is not least privilege

This permission policy on the accepted role has no wildcard at all:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "lambda:UpdateFunctionCode",
    "Resource": "arn:aws:lambda:us-east-1:111122223333:function:nightly-cleanup"
  }]
}
```

Suppose `nightly-cleanup` runs as an administrator role:

| Precondition | Action | Gain |
| --- | --- | --- |
| Code execution in the trusted job | Exchange the token | The pipeline role |
| That role can replace the function's code | Upload attacker code | Control of the function |
| The function runs on schedule as administrator | Wait for the next run | Administrator authority |

Exact names remove unintended *matches*. They do not remove a *can-become* edge. Cut it by removing the update permission or reducing the function's role.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Workflow in `acme/web`:
>
> 
>
```yaml
on: [push, pull_request]
permissions:
  contents: read
  id-token: write
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<full-commit-hash>
      - run: npm install && npm test
  release:
    if: github.ref == 'refs/heads/main'
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<full-commit-hash>
      - uses: aws-actions/configure-aws-credentials@<full-commit-hash>
        with:
          role-to-assume: arn:aws:iam::111122223333:role/web-release
          aws-region: us-east-1
      - run: ./release.sh
```
>
> Condition on `web-release`:
>
> 
>
```json
"Condition": {
  "StringEquals": {
    "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
  },
  "StringLike": {
    "token.actions.githubusercontent.com:sub": "repo:acme@111111/web@333333:*"
  }
}
```
>
> A dependency's install script turns hostile. (a) Trace the path during a same-repository pull request. (b) Does the `if:` line stop it? (c) Harden both files.

> [!check]- Answer & Why  
> **(a)** `permissions` at the top gives `test` the ability to request a token. The install script runs in `test`, requests a token with audience `sts.amazonaws.com`, and receives a `sub` ending in `:pull_request`. The `*` matches it, so the script gets `web-release` credentials.
>
> **(b)** No. The `if:` controls only whether the `release` job runs. The attack never uses that job, and the cloud never sees the line.
>
> **(c)** Grant the token only where it is needed:
>
> 
>
```yaml
permissions: {}
jobs:
  test:
    permissions:
      contents: read
  release:
    permissions:
      contents: read
      id-token: write
```
>
> (These fragments are merged into the existing jobs.) Then match exactly:
>
> 
>
```json
"Condition": {
  "StringEquals": {
    "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
    "token.actions.githubusercontent.com:sub": "repo:acme@111111/web@333333:ref:refs/heads/main"
  }
}
```
>
> Either change alone blocks this pull request path. Both together give two independent refusals. Probes that can fail: the `test` job must be unable to request a token, and a pull request token must be denied by the role.
>
> A pull request from a fork normally receives no `id-token: write`, though repository settings for private repositories can change what fork runs receive. Do not let that default stand in for the exact match.

> [!question] Transfer: a cluster instead of a pipeline  
> A cluster issues tokens to pods, with subjects shaped `system:serviceaccount:<namespace>:<name>`. A role trusts that cluster's issuer:
>
> 
>
```json
"Condition": {
  "StringEquals": {
    "oidc.cluster.example/id/ABC:aud": "sts.amazonaws.com"
  },
  "StringLike": {
    "oidc.cluster.example/id/ABC:sub": "system:serviceaccount:*:ledger-writer"
  }
}
```
>
> The role is meant for `ledger-writer` in `payments`. A developer can create service accounts and pods only in cluster namespace `sandbox`. Can they assume it? Fix it, and name the path that remains.

> [!check]- Answer & Why  
> **Yes.** They create a service account named `ledger-writer` in `sandbox` and run a pod as it, with a token for audience `sts.amazonaws.com`. Its subject is `system:serviceaccount:sandbox:ledger-writer`, which the `*` accepts. The wildcard is in the middle, showing that position does not make it safe.
>
> **Fix:** use `StringEquals` on `system:serviceaccount:payments:ledger-writer`.
>
> **Remaining path:** anyone who can create pods, or objects that create pods, in `payments` can run one under that service account. This is workload creation as indirect access. The trust policy cannot see who created the pod, so restrict those rights with RoleBindings.

### Retention Anchors

**Decision triggers**

- You see a federated principal: find the `sub` and `aud` conditions.
- You see `StringLike`: write down one string it accepts that the author did not intend.
- You see `environment:` in a subject: go check that environment's branch rule.
- You see `id-token: write`: list all code that runs in that job.

**Invariant.** Only the named workload context, presenting a token meant for this cloud, can assume this role. Probe it with a wrong branch, a pull request, a sibling repository, and a wrong audience. Each must be denied.

**Recall recipe**

1. Predict the exact `sub`.
2. Require `aud` and `sub` with `StringEquals`.
3. Protect the branch or environment that the subject names.
4. Check what the accepted role can become.

**Common traps**

| Trap | Correction |
| --- | --- |
| "OIDC is secure by default" | A shared issuer signs for everyone; your conditions choose who gets in |
| "Only a trailing `*`" | It admits every matching string |
| "`aud` limits it to our repository" | `aud` names the recipient only |
| "`main` in the subject means reviewed code" | Only as far as `main` is protected and its jobs run trusted code |
| "No wildcards, so no escalation" | Exact permissions can still chain to a stronger role |
