## CI Tokens and Identity Federation

[Inference] This unit uses an invented company, IDs and tokens. I worked out the allow and deny verdicts from documented matching rules and did not run them against GitHub or AWS. Platform facts are cited.

### Advance Organizer

**Where you are:** Chapter 5, non-human identities and short-lived credentials. The last unit showed how a platform can vouch for a workload, so you don't have to plant a first secret in it. Now you apply that to the pipeline that deploys your code.

**The problem:** your pipeline must upload a website to your cloud account. One approach is to create a long-lived access key and paste it into the pipeline's secret settings. That key keeps working until someone disables it, and anyone who copies it can use it from anywhere. "It's only for an internal pipeline" does not change either fact.

**Refreshers**

- **Workload identity (ch05.it04):** the platform that runs a workload issues proof of what that workload is.
- **Token validation (ch03.it03):** check the signature with a pinned algorithm, then the claims, and reject on any failure.
- **Third-party IdP across tenants (ch04.it08):** a genuine token from a trusted issuer must still be bound to the right tenant.

**We need these words first** because every later step uses them.

| Word | Plain meaning |
| --- | --- |
| CI pipeline | Automation that builds or deploys code when something happens, such as a push |
| Repository, branch | A project's code, and one named line of changes inside it |
| Workflow, job | The file describing the automation, and one unit of work in it |
| Runner | The machine that executes a job |
| Cloud role | A named set of cloud permissions that can be taken on temporarily |
| Trust policy | The rule saying **who may take on** a role |
| Permissions policy | The rule saying **what the role may do** |
| AWS STS | Amazon's Security Token Service, which hands out temporary credentials |

This unit uses GitHub Actions (the pipeline) and AWS (the cloud).

> [!question] Entry Prediction  
> Your repository is `acme/shop`. Imagine a cloud that lets a job take your deploy role if its token (1) has a valid GitHub signature, (2) names GitHub as issuer, and (3) has audience `sts.amazonaws.com`.
>
> A stranger runs a job in their own repository, `mallory/anything`. Do they get your role? Write down your reason.

> [!check]- Answer & Why  
> **Yes.** Their token is genuine. GitHub signs it, GitHub is the issuer, and their job can ask for that same audience. None of the three checks mentions *your* repository.
>
> AWS itself blocks this particular mistake: for GitHub, it requires a subject condition that is not missing or only a wildcard. A wildcard is a symbol such as `*` that stands for "any text". As you will see, passing that check still does not make a rule correct. [aws.amazon.com](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html)

---

### Concrete-to-Abstract Model

#### The concrete case: three messages

The workflow file, with placeholders for action versions:

```yaml
on:
  push:
    branches: [main]
permissions:
  id-token: write   # this job may ask for an identity token
  contents: read    # this job may read the code
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<pinned-version>
      - uses: aws-actions/configure-aws-credentials@<pinned-version>
        with:
          role-to-assume: arn:aws:iam::123456789012:role/shop-deploy
          aws-region: us-east-1
      - run: aws s3 sync ./site s3://acme-shop-web/
```

**Message 1: the job asks GitHub who it is.** The two variables are supplied to the job on the runner. You stored neither one. [docs.github.com](https://docs.github.com/en/actions/reference/security/oidc)

```http
GET {ACTIONS_ID_TOKEN_REQUEST_URL}&audience=sts.amazonaws.com
Authorization: bearer {ACTIONS_ID_TOKEN_REQUEST_TOKEN}
```

```http
200 OK
{ "value": "eyJhbGciOiJSUzI1NiIs..." }
```

**Message 2: decode the payload**, as you did in ch03.it02 (shortened):

```json
{
  "iss": "https://token.actions.githubusercontent.com",
  "aud": "sts.amazonaws.com",
  "sub": "repo:acme@1001/shop@2002:ref:refs/heads/main",
  "repository": "acme/shop",
  "repository_id": "2002",
  "ref": "refs/heads/main",
  "exp": 1798185900
}
```

The `@1001` and `@2002` are permanent ID numbers for the owner and the repository. They matter because a deleted name can be reused by someone else. Repositories created after July 15, 2026 use this format by default, and so do repositories renamed or transferred after that date. Others keep `repo:acme/shop:...` unless they opt in. [docs.github.com](https://docs.github.com/en/actions/reference/security/oidc)

**Message 3: the job presents the token to AWS.**

```http
POST / HTTP/1.1
Host: sts.amazonaws.com
Content-Type: application/x-www-form-urlencoded

Action=AssumeRoleWithWebIdentity&Version=2011-06-15
&RoleArn=arn:aws:iam::123456789012:role/shop-deploy
&RoleSessionName=deploy&WebIdentityToken=eyJhbGci...
```

(Line breaks and unencoded characters are for reading.) On success, AWS returns a temporary access key, secret key, session token and expiry time. On failure, it returns `403`.

#### The picture

```mermaid
sequenceDiagram
    participant J as CI job on runner
    participant G as GitHub token issuer
    participant S as AWS STS
    participant B as Storage bucket
    J->>G: Ask for identity token with chosen audience
    G-->>J: Signed JWT with iss, aud, sub, exp
    Note over J,S: Trust boundary. AWS believes only what it can verify
    J->>S: JWT plus the role wanted
    S->>G: Get public keys (JWKS)
    G-->>S: Public keys
    S->>S: Check signature, expiry and trust policy
    S-->>J: Temporary credentials or 403
    J->>B: Upload, limited by permissions policy
```

#### Now name the three ideas

1. **Pipeline-issued identity token:** a short-lived signed JWT in which the pipeline platform states facts about one running job.
2. **Workload identity federation:** your cloud accepts that outside token as proof of identity and returns its own temporary credentials. No cloud key is stored in the pipeline.
3. **Claim-constrained trust policy:** the rule listing which claim values a token must have before those credentials are issued.

Each claim answers a different question:

| Claim | Question | What to remember |
| --- | --- | --- |
| `iss` | Who signed this? | By default, one GitHub issuer URL serves many customers' repositories |
| `aud` | Who is it meant for? | The job can set a custom value, so it says nothing about who is asking |
| `sub` | Which workload is this? | GitHub builds it from facts about the run [docs.github.com](https://docs.github.com/en/actions/reference/security/oidc) |

The invariant you want:

$$
\text{credentials issued} \Rightarrow \text{signature valid} \land \text{unexpired} \land iss = I \land aud = A \land sub = S
$$

Here $I$, $A$ and $S$ are the exact values you chose.

#### The subject changes shape

| Job situation | What follows the repository name in `sub` |
| --- | --- |
| Runs on a branch | `ref:refs/heads/BRANCH` |
| Runs on a tag | `ref:refs/tags/TAG` |
| Triggered by a pull request (a proposed change) | `pull_request` |
| Names an **environment** (a GitHub deployment target such as `production`) | `environment:NAME` |

The last row overrides the others: a job that names an environment gets no branch in its subject. [docs.github.com](https://docs.github.com/en/actions/reference/security/oidc)

> [!question] Checkpoint  
> A token has the correct `iss` and `aud`. What have you learned about which repository sent it?

> [!check]- Answer & Why  
> **Nothing that limits it to yours.** The issuer is shared and the audience is requested by the caller. The repository restriction has to come from `sub` or another claim that identifies the repository.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: only `main` of `acme/shop` may deploy

**Step 1. State the invariant in plain words.** "Only jobs running on branch `main` of repository `acme/shop` can get `shop-deploy` credentials." *Why first:* without it, you cannot say whether a rule is wrong.

**Step 2. Pin the issuer** with the `Principal` line. *Why:* it names whose signature AWS will accept.

**Step 3. Pin the audience.** *Why:* a token requested for some other service should not work here.

**Step 4. Pin the subject exactly.** *Why:* this is the line that names your repository and branch.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated":
      "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": { "StringEquals": {
      "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
      "token.actions.githubusercontent.com:sub":
        "repo:acme@1001/shop@2002:ref:refs/heads/main"
    }}
  }]
}
```

**Step 5. Limit what the role can do.** *Why:* authentication is not authorization. The trust policy decides who gets in, and this decides what happens next.

```json
{ "Effect": "Allow",
  "Action": "s3:PutObject",
  "Resource": "arn:aws:s3:::acme-shop-web/*" }
```

This statement only permits writing files into one bucket. Add another permission only when the deploy demonstrably needs it.

**Step 6. Write negative test cases.**

| Token comes from | Expected | Failing check |
| --- | --- | --- |
| `main` of `acme/shop` | Allow | none |
| `mallory/anything` | Deny | `sub` |
| Branch `experiment` of `acme/shop` | Deny | `sub` |
| Pull request job in `acme/shop` | Deny | `sub` |
| Right repository and branch, default audience | Deny | `aud` |

**What risk remains:** any workflow that runs with `main`'s subject can use the role. Whoever can change code on `main` can therefore deploy, so protect that branch with required review.

#### Faded step 1: audit a "small fix"

> [!question] Find the violation  
> A teammate's job was getting `403`, so they changed the subject rule to:
>
> 
>
```json
"StringLike": {
  "token.actions.githubusercontent.com:sub": "repo:acme@1001/shop@2002:*"
}
```
>
> `StringLike` allows wildcards. The workflow still says `branches: [main]`. Give a counterexample trace (the attacker's steps that break the invariant), then fix it.

> [!check]- Answer & Why  
> **Attacker capability:** can push a new branch to `acme/shop` but cannot merge into `main`.
>
> 1. They create branch `experiment`.
> 2. On that branch they edit the workflow to run on their push and to run their own commands.
> 3. GitHub issues a genuine token with `sub` ending `ref:refs/heads/experiment`.
> 4. The `*` matches it, and AWS issues deploy credentials.
>
> **Why `branches: [main]` did not help:** it lives in a file the attacker can edit on their own branch. The trust policy lives in AWS, out of their reach.
>
> **Fix:** return to `StringEquals` with the full subject. Then find out why the job failed by comparing its real `sub` with the rule. A name-only rule against an ID-based subject is one possible cause.

#### Faded step 2: add an approval gate

> [!question] Complete the design  
> The team adds `environment: production` to the job so a person can approve each deploy.
>
> 1. Fill the blank: `sub` must equal `repo:acme@1001/shop@2002:________`
> 2. The branch has vanished from `sub`. How do you still enforce "`main` only"?

> [!check]- Answer & Why
>
> 1. `environment:production`
> 2. Enforce the branch somewhere else, preferably in both of these places:
>    - In GitHub, restrict the environment's allowed deployment branches to `main`. AWS strongly recommends protection rules when environments are used.
>    - In AWS, add `"token.actions.githubusercontent.com:ref": "refs/heads/main"` under `StringEquals`. STS accepts claims such as `ref` and `environment` as condition keys, but still requires a `sub` condition.  
>      [aws.amazon.com](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html)[dev.classmethod.jp](https://dev.classmethod.jp/en/articles/aws-sts-oidc-github-google-circleci-oci/)  
>      **Why:** the environment name is written in the workflow file, so someone editing a branch can write `environment: production` too. Without a branch restriction, their subject matches. Approval also depends on reviewers actually being configured on that environment.

#### Misconception repair: "We only trust GitHub, so only we can deploy"

**Concrete picture:** a government passport proves who someone is. It does not put them on your guest list.

| Check | What it establishes |
| --- | --- |
| Signature and `iss` | This really is a GitHub job |
| `aud` | The token was requested for this receiver |
| `sub` and other identifying claims | It is **your** job, in the permitted context |

This is ch04.it08 again. There, one issuer could serve many tenants, so you bound each tenant explicitly. Here, one issuer serves many repositories, so you bind the repository and branch explicitly.

Two related traps:

- **"AWS accepted my policy, so it is safe."** AWS's own documentation shows an organization-wide pattern like `repo:GitHubOrg/*`. It is valid syntax, but it breaks a "one repository, one branch" invariant. [aws.amazon.com](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html)
- **"No stored key means nothing to revoke."** Changing the trust policy stops new issuance. Credentials already issued stay usable until they expire, unless you separately deny those sessions.

---

### Exit Check (Production & Transfer)

> [!question] A. Explain the cause  
> In your own words: why can a correct `aud` never replace a correct `sub`?

> [!check]- Answer & Why  
> `aud` identifies the intended **receiver**, and the requesting job can choose it. A stranger's job can request the same value. `sub` describes the **sender**, using facts GitHub records about the run. Restricting who may deploy requires a rule about the sender.

> [!question] B. Apply it to a new system  
> You build a multi-tenant deployment service. Customers' GitHub pipelines call it directly with a GitHub token. No AWS role is involved.
>
> 
>
```http
POST /v1/deployments
Authorization: Bearer <GitHub identity token>
Content-Type: application/json

{ "tenant_id": "t_globex", "artifact_id": "a_91" }
```
>
> The caller is really a pipeline belonging to tenant Acme. An artifact is a built file ready to deploy. Design:
>
> 1. The token checks
> 2. The table that connects a pipeline to a tenant
> 3. The queries that stop Acme from deploying as, or with data from, Globex

> [!check]- Answer & Why  
> **1. Token checks.** Verify the signature with GitHub's published keys and a pinned algorithm (`RS256`). Require the GitHub issuer, your own audience such as `https://deploy.vendor.example`, and valid times. Reject with `401` if any check fails.
>
> **2. Trust table.**
>
> 
>
```sql
CREATE TABLE ci_trust_rules (
  issuer    TEXT NOT NULL,
  subject   TEXT NOT NULL,
  tenant_id TEXT NOT NULL,
  PRIMARY KEY (issuer, subject)
);
```
>
> **3. Enforcement.** Take the tenant from the matched rule and ignore the body's `tenant_id` (or reject a mismatch).
>
> 
>
```sql
-- Inputs come from the VERIFIED token. No row means 403.
SELECT tenant_id FROM ci_trust_rules
WHERE issuer = :iss AND subject = :sub;

-- :tenant is the result above. No row means deny.
SELECT id FROM artifacts
WHERE id = :artifact_id AND tenant_id = :tenant;
```
>
> **Why:** the body is attacker-controlled input. The tenant must follow from a server-verified fact (the subject) joined to a rule your server holds. The second query is object-level authorization: a correct tenant identity does not make every artifact ID belong to that tenant.
>
> **Also protect the rules.** Whoever can write `ci_trust_rules` decides who can deploy. A tenant must not be able to register a repository it does not control, so verify control before saving a row.
>
> **Tests that must fail:** another repository's token, another branch, the AWS audience, an expired token, and Acme requesting Globex's artifact.

**Ready to move on?** You should be able to take any pipeline rule and either construct a genuine but unwanted token that passes it, or explain why each such attempt fails.

---

### Retention Anchors

**Core primitives**

- **Pipeline-issued identity token:** signed, short-lived facts about one job.
- **Workload identity federation:** the outside token is accepted, and temporary cloud credentials come back.
- **Claim-constrained trust policy:** exact rules on issuer, audience and subject.

**Causal edges**

- Shared issuer → you must restrict the subject.
- Caller-chosen audience → audience cannot identify the caller.
- Broad wildcard → more runs qualify, including ones you did not intend.
- Environment in the job → branch leaves `sub` → enforce the branch separately.
- Trust policy → who gets credentials. Permissions policy → what they can do.

**Boundary conditions**

- Check the real subject format before writing a rule. ID-based subjects are not available on GitHub Enterprise Server, and organizations can customize what `sub` contains. [docs.github.com](https://docs.github.com/en/actions/reference/security/oidc)
- `StringEquals` treats `*` as an ordinary character, so use exact values with it.
- The identity token is a bearer token. Keep it out of logs.
- Federation removes the stored cloud key. It does not protect you from malicious code running inside an allowed job.

**The audit habit:** threat modeling here is not ticking "uses OIDC". State the invariant, then look for a reachable run that violates it.
