## Chapter 5 Synthesis: IAM Evaluation: A Policy Engine You Run by Hand

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    T["Click, command, or script"] --> REQ["API request"]
    POD["Pod reaches unblocked metadata endpoint"] -->|"may obtain node credential"| CRED["Presented credential"]
    CRED -->|authentication| WHO["Principal"]
    REQ --> TUPLE["Principal, action, resource, context"]
    WHO --> TUPLE
    TUPLE --> MATCH["Match each statement: action, resource, condition"]
    PAT["Wildcards and negation: expand against the catalog"] --> MATCH
    MISS["Missing context key: check the operator"] --> MATCH
    MATCH --> DENY{"Any applicable explicit Deny?"}
    DENY -->|yes| NO["Refused"]
    DENY -->|no| CEIL{"Passes every ceiling that applies to this path?"}
    CEIL -->|no| NO
    CEIL -->|yes| GRANT{"Some grant applies? Identity, resource, or trust"}
    GRANT -->|no| NO
    GRANT -->|yes| YES["Allowed"]
    YES -->|"if it was an AssumeRole request the trust policy admits"| SESSION["New temporary role session"]
    SESSION --> CRED
```

Note the loop at the bottom. One allowed request can produce a **new principal**, and you evaluate that principal's requests from the start. The ceiling step depends on the path: for example, a resource grant made directly to a session ARN can exceed what the boundary and session restriction list.

### Side-by-Side Discrimination Table

| Confusable pair | First one | Second one | Failure if you mix them up |
| --- | --- | --- | --- |
| **Authentication** vs **authorization** | Establishes *who* presented a credential | Decides *whether* that principal may do this | You blame the calling machine instead of the credential |
| **Implicit deny** vs **explicit deny** | No Allow applies, so adding a suitable grant can fix it | A Deny applies, so no added grant can override it | You keep adding Allows that change nothing |
| **Grant** vs **ceiling** | Adds permissions | Only limits permissions | You believe a boundary that lists an action gives that action |
| **Boundary** vs **guardrail** vs **session restriction** | Boundary limits one user or role; guardrail limits accounts centrally | Session restriction limits one session, and the caller supplies it | You rely on a limit that the caller can leave out |
| **Role trust policy** vs **role permissions policy** | Who may *become* the role | What the role session may *do* | You tighten permissions but leave the wrong callers able to assume it |
| **`Allow` + `NotAction`** vs **`Deny` + `NotAction`** | Grants every matching action *except* those listed | Denies everything except those listed, and grants nothing | You get a very broad grant, or expect access that never arrives |
| **Plain condition** vs **negated or `IfExists`** (key missing) | Evaluates false | Evaluates true | An Allow opens, or a Deny fails to fire, when the key is absent |
| **Removing a trust entry** vs **denying the role's requests** | Stops new sessions through that entry | Affects requests from sessions already issued, if the Deny matches them | You declare an incident closed while a session still works |

### Interleaved Practice Set

Write your prediction before opening each answer. Each problem assumes that no policies or layers exist beyond those stated.

> [!question] 1. The report job  
> Role `report-job` has only this identity policy:
>
> 
>
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:*Object",
      "Resource": "arn:aws:s3:::reports/*"
    },
    {
      "Effect": "Deny",
      "Action": "s3:DeleteObject",
      "Resource": "arn:aws:s3:::reports/*",
      "Condition": {
        "StringNotEquals": { "aws:PrincipalTag/team": "ops" }
      }
    }
  ]
}
```
>
> For this exercise, the whole action catalog is `GetObject`, `PutObject`, `DeleteObject`, `RestoreObject`, `GetObjectAcl`, and `ListBucket`.
>
> Decide each request:
>
> 1. `GetObject` on `reports/q3.csv`, no `team` tag
> 2. `DeleteObject` on `reports/q3.csv`, no `team` tag
> 3. `DeleteObject` on `reports/q3.csv`, `team=ops`
> 4. `GetObjectAcl` on `reports/q3.csv`
> 5. `ListBucket` on the `reports` bucket

> [!check]- Answer & Why  
> `s3:*Object` expands to `GetObject`, `PutObject`, `DeleteObject`, and `RestoreObject`.
>
| # | Result | Why |
| --- | --- | --- |
| 1 | Allow | The first statement applies. The Deny covers only `DeleteObject`. |
| 2 | Explicit deny | The key is missing, so the negated operator is true and the Deny applies. |
| 3 | Allow | The value equals `ops`, so the Deny does not apply. The Allow does. |
| 4 | Implicit deny | The name does not end in `Object`. |
| 5 | Implicit deny | `ListBucket` does not match the pattern, and the bucket ARN does not match `reports/*`. |
>
> The pattern also grants `RestoreObject`. Check whether the job actually needs it.

> [!question] 2. Ana and the database secret  
> User `dev-ana` has one permission of her own: `ec2:DescribeInstances`.
>
> Role `deploy-role`, in the same account, has this trust policy:
>
> 
>
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::111122223333:user/dev-ana" },
    "Action": "sts:AssumeRole"
  }]
}
```
>
> The role's permissions allow `secretsmanager:GetSecretValue` on the `prod-db` secret.
>
> 1. Can Ana read the secret? Name the principal for each request involved.
> 2. A teammate adds a Deny for `secretsmanager:GetSecretValue` to Ana's user policy. Does that close the path?
> 3. Instead, Ana is removed from the trust policy at 10:00. She assumed the role at 09:50 for one hour. What can happen at 10:05?

> [!check]- Answer & Why
>
> 1. **Yes, in two requests.** First, `dev-ana` calls `sts:AssumeRole` on `deploy-role`. The exact trust entry is enough in this same-account case. Second, the **`deploy-role` session** calls `GetSecretValue` on `prod-db`.
> 2. **No.** The secret is read by the role session, and Ana's user policy does not travel into that session. A Deny on her `sts:AssumeRole` for this role would block new assumptions.
> 3. **Her existing session can still read the secret** until 10:50. A new assume request is refused. To cut off the issued session now, add an explicit Deny to the role that matches it. AWS's session revocation does this by denying sessions issued before a chosen time, which also affects other holders of older sessions.

> [!question] 3. The build runner  
> Role `build-runner` must **read source** from `src-code` and **write build outputs** to `artifacts`.
>
> - **Identity policy:** one Allow with actions `s3:GetObject` and `s3:PutObject`, and resources `src-code/*` and `artifacts/*`.
> - **Permission boundary:** allows `s3:GetObject`, `s3:PutObject`, and `ecr:PutImage` on `*`.
> - **Session restriction** (passed by the pipeline): allows `GetObject` on `src-code/*` and `PutObject` on `artifacts/*`.
> - **Organization guardrails:** do not block any of these.
>
> 1. Which S3 combinations are effective with the session restriction?
> 2. What changes if someone starts a session without it?
> 3. Can the role call `ecr:PutImage`?

> [!check]- Answer & Why
>
| Request | With restriction | Without restriction |
| --- | --- | --- |
| Get from `src-code` | Allow | Allow |
| Put to `src-code` | Implicit deny | **Allow** |
| Get from `artifacts` | Implicit deny | **Allow** |
| Put to `artifacts` | Allow | Allow |
>
> The identity statement multiplies to four combinations, but the job needs two. Without the session restriction, the runner can **overwrite source code**, which is a supply chain problem.
>
> Fix the grant itself by splitting it into two statements: Get on `src-code/*`, and Put on `artifacts/*`.
>
> `ecr:PutImage` is an implicit deny either way. The boundary lists it, but nothing grants it.

> [!question] 4. "It works now"  
> `release-bot` should push to the `app` repository **only** through network `vpc-aaa`. It has these statements:
>
> - **S0 (old):** Allow `ecr:*` on `*`
> - **S1:** Allow `ecr:PutImage` on `app` when `StringEquals aws:SourceVpc = vpc-aaa`
> - **S2 (proposed):** Deny `ecr:PutImage` on `app` when `StringEquals aws:SourceVpc = vpc-bbb`
>
> A push from `vpc-aaa` succeeds. Test `PutImage` with the key set to `vpc-bbb`, set to `vpc-ccc`, and missing. Then repair the design.

> [!check]- Answer & Why
>
| `aws:SourceVpc` | Expected | Actual | Why |
| --- | --- | --- | --- |
| `vpc-aaa` | Allow | Allow | S0 and S1 apply |
| `vpc-bbb` | Deny | Deny | S2 applies |
| `vpc-ccc` | Deny | **Allow** | S0 still grants it |
| missing | Deny | **Allow** | S0 still grants it |
>
> S1's condition limits only S1. It does not limit S0.
>
> **Repair:** change S2 to Deny with `StringNotEquals aws:SourceVpc = vpc-aaa`. It now fires for other values and for a missing key.
>
> Also replace S0 with only the actions the bot needs, including whatever else a push requires besides `PutImage`. The Deny protects just `PutImage`, so S0 would still grant every other ECR action. Rerun all four rows after the edit.

### Novel Transfer Challenge

> [!question] The release signer  
> A third-party library inside one of your pods has been compromised. The pod can reach the metadata endpoint and obtains the credential for `node-role`.
>
> **`node-role`**
>
> - Allows `ecr:GetAuthorizationToken` on `*`.
> - Allows `lambda:UpdateFunctionCode` on the function `sign-release`.
> - Has a permission boundary allowing `ecr:*` and `lambda:*`.
>
> **`sign-release`**
>
> - A function that runs on a schedule, always using its latest code, as `signer-role`.
>
> **`signer-role`**
>
> - Its trust policy admits only the Lambda service (`lambda.amazonaws.com`).
> - Allows `kms:Sign` on `release-key`, and the key's own policy permits this.
>
> Organization guardrails block none of this. Your team says: "The node cannot sign, and it cannot assume the signer. Releases are safe."
>
> 1. Check both claims.
> 2. Is the conclusion correct?
> 3. What would you change, and what test rows would prove it?

> [!check]- Answer & Why  
> **1. Both claims are true.**
>
> - `node-role` calling `kms:Sign` is refused. It has no grant, and its boundary does not list the action.
> - `node-role` assuming `signer-role` is refused. The trust policy does not admit it.
>
> **2. The conclusion is false.** There is an indirect path:
>
> - The library presents the node credential, so the principal is `node-role`.
> - It calls `lambda:UpdateFunctionCode` on `sign-release`. This has a grant and passes the boundary, so it is **allowed**.
> - The schedule runs the replaced code.
> - That code holds `signer-role` credentials and calls `kms:Sign`, which is **allowed**.
>
> The attacker never assumes the role. They change **what code uses it**. A valid signature could then make a malicious release look trustworthy.
>
> **3. Cut the path in two places:**
>
> - Remove `lambda:UpdateFunctionCode` from `node-role`. Give code deployment to a separate, controlled deployment identity.
> - Block pod access to the node metadata endpoint. Give pods that need cloud access their own narrow identity.
>
| Test request | Expected after the fix |
| --- | --- |
| `node-role`: `UpdateFunctionCode` on `sign-release` | Deny |
| `node-role`: `kms:Sign` on `release-key` | Deny |
| `node-role`: assume `signer-role` | Deny |
| `signer-role` session: `kms:Sign` on `release-key` | Allow |
| Pod: fetch node credential from metadata endpoint | Blocked (a network test, not a policy evaluation) |
>
> Two tempting fixes miss the problem. Denying `kms:Sign` to `node-role` changes nothing, because the signer makes that call. A clean image scan does not show what a stolen credential may do.
>
> The fix also does not undo earlier changes. If this had already happened, you would need to restore the function code and investigate what was signed.
