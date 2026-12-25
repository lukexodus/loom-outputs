## Cross-Account Trust and the Confused Deputy

### Advance Organizer

So far, the nodes in your IAM policy graph have mostly been yours. This unit adds a can-become edge that **starts outside your account**. You can read your end of that edge, but you usually cannot inspect what happens at the other end.

**The problem it solves:** you let another company into your account for one job, and need to know who else that permission lets in.

**Refreshers**

- **Conditions and missing context:** a condition tests a context key in the request, and a plain `StringEquals` test does not match when the key is absent.
- **Role chains:** if a principal can become role A, and A can become role B, the principal can reach B.
- **Trust versus identity policies:** to assume a role in another account, the caller's identity policy *and* the target role's trust policy must both allow it.

**Terms used below**

| Term | Plain meaning |
| --- | --- |
| Account | One customer's separate space of identities and resources, with a 12-digit ID |
| ARN | The provider's full name for an identity or resource, such as `arn:aws:iam::111122223333:role/reader` |
| `sts:AssumeRole` | The API request that asks for a temporary session as a role |
| Vendor | A company that runs software as a service for many customers |

The examples use AWS-style policy syntax, but the reasoning applies to any provider that lets one account trust another. Assume the documents shown are complete, with no organization guardrail or explicit deny changing the result.

> [!question] Entry Prediction  
> You hire a vendor, Tallyline, to chart your cloud bill. Your account is `111122223333`. Tallyline's is `999988887777`. You create a role with a random-looking name, `tally-read-7f3a9c`, that can read your billing reports:
>
> 
>
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::999988887777:root" },
    "Action": "sts:AssumeRole"
  }]
}
```
>
> There is no wildcard anywhere. Write down every party that could end up seeing your reports.

> [!check]- Answer & Why
>
> - **Any identity in Tallyline's account that Tallyline's own policies permit.** The `:root` ending names the *whole account*, not only its root user.
> - **Anyone who can take over such an identity.**
> - **Other Tallyline customers**, if they can get Tallyline's software to use your role's ARN.
>
> The statement tests one thing: which account the caller belongs to. It says nothing about which program is calling or which customer that program is working for.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one form field

Tallyline's setup page says: "Paste the ARN of the role we should use." You paste yours. Later Mallory, another Tallyline customer, pastes **your** ARN into **her** settings.

Tallyline's collector program now sends this request on two different nights:

```text
Night 1 (working for you)
  Caller  : arn:aws:iam::999988887777:role/CollectorService
  Action  : sts:AssumeRole
  RoleArn : arn:aws:iam::111122223333:role/tally-read-7f3a9c

Night 2 (working for Mallory)
  Caller  : arn:aws:iam::999988887777:role/CollectorService
  Action  : sts:AssumeRole
  RoleArn : arn:aws:iam::111122223333:role/tally-read-7f3a9c
```

In everything your policy tests, these two requests are identical. Both are allowed. On night 2, Tallyline reads your reports and draws them on Mallory's dashboard.

Mallory never logged in to your account and never held a credential of yours.

#### Representational: the path

```mermaid
flowchart LR
  Y["You"] -->|"0. register your role ARN"| T["Tallyline CollectorService<br/>(the deputy)"]
  M["Mallory<br/>(another customer)"] -->|"1. registers YOUR role ARN"| T
  T -->|"2. sts:AssumeRole"| R["Your role<br/>tally-read-7f3a9c"]
  R -->|"3. read"| D["Your billing reports"]
  T -->|"4. shows results"| M
```

| Step | Precondition | Action | Gain |
| --- | --- | --- | --- |
| 1 | Mallory is a customer and knows your role ARN | Saves it as her own | The collector targets your role for her |
| 2 | Your statement trusts Tallyline's account | Collector calls `AssumeRole` | Session as your role |
| 3 | The role may read reports | Collector reads them | Your data, inside Tallyline |
| 4 | Tallyline shows each customer their results | Mallory opens her dashboard | Mallory sees your data |

#### Abstract: the three ideas

1. **External principal trust** is a statement that lets an identity outside your account use something inside it.
2. A **confused deputy** is a party with legitimate access (the *deputy*) that someone else steers into using that access for them.
3. A **caller-binding condition** is a condition that ties the grant to the one intended caller and purpose.

The general rule:

> A trust statement admits **every** request that matches it. Anything it does not test is free to vary.

So ask two separate questions of every external trust statement:

- **Who can send the request?** Narrow this with `Principal`.
- **On whose behalf is it sent?** Narrow this with a condition.

Here is the hardened statement. `CollectorService` is the role Tallyline says its collector runs as, and `tl-c-8841` is the customer ID Tallyline issued to you. The request can carry such a value, called an **external ID**, which the policy reads as the context key `sts:ExternalId`.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::999988887777:role/CollectorService" },
    "Action": "sts:AssumeRole",
    "Condition": { "StringEquals": { "sts:ExternalId": "tl-c-8841" } }
  }]
}
```

| # | Request | Decision | Reason |
| --- | --- | --- | --- |
| 1 | Collector, sends `tl-c-8841` | Allow | Both tests match |
| 2 | Collector working for Mallory, sends her ID `tl-c-2207` | Implicit deny | Wrong value |
| 3 | Collector, sends no ID | Implicit deny | Key absent, so no match |
| 4 | A support engineer's own role, sends `tl-c-8841` | Implicit deny | Wrong principal |
| 5 | Intruder who controls `CollectorService`, sends `tl-c-8841` | **Allow** | Indistinguishable from row 1 |

Row 5 is the limit of this fix. The condition stops the deputy from being *steered*. It does not stop the deputy from being *taken over*.

### First-Principles Mechanism & Misconceptions

#### Why the external ID works

The policy engine judges the request, not the intention behind it. Only the vendor knows which customer a given request serves. So the vendor must put that fact into the request, and your policy must check it.

The binding holds only if all four of these are true:

1. The vendor issues the value, a different one per customer. Uniqueness across customers is something only the vendor can promise. [aws.amazon.com](https://aws.amazon.com/jp/blogs/security/how-to-use-external-id-when-granting-access-to-your-aws-resources/)
2. Customers cannot edit their value inside the vendor's product.
3. The vendor attaches the value from its own record of the customer it is serving.
4. Your condition fails when the value is missing or wrong.

Secrecy is **not** on the list. In AWS, anyone permitted to view the role can also read this value. Mallory may know `tl-c-8841`, but when the collector works for her, it sends *her* ID. [aws.amazon.com](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_common-scenarios_third-party.html)

You can check item 4 yourself. Items 1 to 3 are facts about the vendor's software, so record them as assumptions and ask the vendor for evidence.

#### Misconception 1

> [!question] Predict  
> "We trust Tallyline's account because we signed up for their charting product. So only the charting product can use the role." True or false, and why?

> [!check]- Answer & Why  
> **Refute:** False. A contract or product description is not a context key. An account principal admits whichever identities Tallyline's administrators allow, which could include internal scripts, support tools, or a test system. You cannot see those can-become edges, and they can change without any edit on your side.
>
> **Repair:** "An account principal delegates the choice of caller to that account." Name the specific role. You still trust everyone who can become that role, but that is a smaller set.

#### Misconception 2

> [!question] Predict  
> A teammate says: "Skip the condition. I renamed the role to 32 random characters, so nobody will guess it." What breaks?

> [!check]- Answer & Why  
> **Refute:** The trust policy never asks how the caller learned the name. An ARN is an identifier, built to be passed around: it appears in setup forms, configuration files, logs, and support tickets. The vendor stores it for every customer. Once it leaks, the statement allows exactly what it allowed before.
>
> **Repair:** "A name says *which* door. A policy decides *who* may open it."
>
> **Why the external ID is different, though it is not secret either:** the person supplying the ARN is the customer, who can type any ARN. The one supplying the external ID is the vendor, which picks it based on who the customer is.

Notice also that the entry statement had no wildcard at all. Removing wildcards narrows the names a statement matches. It does not restrict who stands behind a named principal, and it does not remove any later role hop.

#### Worked example: trace, cut, probe

BackupHarbor (account `555566667777`) copies your data for backup. Its documentation says its worker runs as `role/ExportWorker` and that your customer ID is `bh-5530`. Its setup form accepts any role ARN.

Trust statement on your role `harbor-export`:

```json
{
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::555566667777:root" },
  "Action": "sts:AssumeRole",
  "Condition": { "StringLike": { "sts:ExternalId": "*" } }
}
```

One statement in that role's permission policy:

```json
{
  "Effect": "Allow",
  "Action": "sts:AssumeRole",
  "Resource": "arn:aws:iam::111122223333:role/restore-admin"
}
```

`restore-admin` trusts `harbor-export` with no condition.

**1. Who can send?** Any permitted identity in BackupHarbor's account. *Why:* the principal is the account.

**2. On whose behalf?** Anyone's. *Why:* `StringLike "*"` requires that some value is present, but accepts every value. The condition looks like protection and distinguishes nobody.

**3. Trace the path, with evidence.**

| Precondition | Action | Gain | Evidence |
| --- | --- | --- | --- |
| Mallory is a customer who knows your ARN | Saves it as her own | Worker targets your role | Setup form accepts any ARN |
| Worker sends her ID | `AssumeRole` | Session as `harbor-export` | `StringLike "*"` |
| Session may assume `restore-admin` | Second `AssumeRole` | Session as `restore-admin` | Permission statement and target trust statement |

*Why care about the third row:* Mallory gets whatever the vendor's software will do on her behalf. Your documents cannot show that it will never make that second call, and an intruder inside the vendor certainly could. Treat it as reachable.

**4. Choose the cut point.** Fix the entry statement. *Why:* changing only `restore-admin` would leave `harbor-export`'s own data access open to Mallory. Then, if backup does not need the second hop, remove it too, which limits the damage if the vendor is taken over.

**5. Harden.**

```json
{
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::555566667777:role/ExportWorker" },
  "Action": "sts:AssumeRole",
  "Condition": { "StringEquals": { "sts:ExternalId": "bh-5530" } }
}
```

**6. Probe.** On a test copy of the role, temporarily name a role in a second account you own as the principal. Then run these from that role:

```bash
# Control: must succeed
aws sts assume-role --role-arn arn:aws:iam::111122223333:role/harbor-export-test \
  --role-session-name probe --external-id bh-5530

# Must fail with AccessDenied
aws sts assume-role --role-arn arn:aws:iam::111122223333:role/harbor-export-test \
  --role-session-name probe --external-id bh-0000

# Must fail with AccessDenied
aws sts assume-role --role-arn arn:aws:iam::111122223333:role/harbor-export-test \
  --role-session-name probe
```

*Why the control:* without one successful call, the two denials could come from a mistake elsewhere, and the test would prove nothing. Also call from a second, unlisted role in your test account to confirm the principal test denies it.

#### Faded example

A monitoring vendor's statement on your role:

```json
{
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::444455556666:root" },
  "Action": "sts:AssumeRole",
  "Condition": { "StringEqualsIfExists": { "sts:ExternalId": "mon-771" } }
}
```

Step 1 is done for you: **who can send?** Any permitted identity in account `444455556666`.

> [!question] Your steps 2 to 4  
> Assume the vendor's product always sends the correct ID for the customer it is serving.  
> 2. Can Mallory get in through the product? Can anyone else get in?  
> 3. State the gap as precondition, action, gain.  
> 4. Write the two changes that close it.

> [!check]- Answer & Why  
> **2.** Mallory cannot get in through the product, because it sends her ID, which is present and wrong. But `IfExists` passes when the key is absent, so **any permitted identity in the vendor's account that omits the ID** is allowed.
>
> **3.** Precondition: control of any identity in that account that may call `AssumeRole`. Action: call your role with no external ID. Gain: a session as your role.
>
> **4.** Change `StringEqualsIfExists` to `StringEquals`, and replace `:root` with the ARN of the vendor's monitoring role. The first change makes a missing value fail. The second shrinks who can try.

### Contrasting Cases

The deputy can also be the cloud provider's own service. A **service principal** is a principal name that stands for such a service. Here an audit logging service writes into your bucket (a named store for files). The policy is attached to the bucket:

```json
{
  "Effect": "Allow",
  "Principal": { "Service": "cloudtrail.amazonaws.com" },
  "Action": "s3:PutObject",
  "Resource": "arn:aws:s3:::acme-audit-logs/*",
  "Condition": {
    "ArnEquals": {
      "aws:SourceArn": "arn:aws:cloudtrail:us-east-1:111122223333:trail/org-audit"
    }
  }
}
```

Without the condition, a stranger could configure *their* logging to deliver into *your* bucket. The service would be the deputy. `aws:SourceArn` names the resource the service is acting for, and `aws:SourceAccount` names that resource's account. The provider advises using source keys like these on grants to service principals, and warns that support varies by service. [aws.amazon.com](https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html?tag=macmyths0d-20)

| Case | Is there a steerable deputy? | What binds it | What remains |
| --- | --- | --- | --- |
| Vendor serving many customers | Yes: the vendor | Exact principal plus `sts:ExternalId` | Vendor takeover or bugs |
| Cloud service acting for many accounts | Yes: the service | `aws:SourceArn` or `aws:SourceAccount` | Misuse from within the allowed source |
| **Non-example:** your own second account's deploy role, which takes no outside input | No | Exact principal. An external ID adds nothing, since there is only one party it acts for | Takeover of that role |
| **Non-example:** attacker steals a vendor's credential | No: the attacker *is* the caller | Binding does not help. Limit the role's permissions, and remove the trust if needed | Whatever the role can do |

The two keys differ in who fills them in. For `sts:ExternalId`, the **vendor** chooses what to send. For the source keys, the **cloud service** supplies them. Requiring an external ID from a service that never sends one would simply deny it.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in two or three sentences why an external ID stops Mallory even if she knows its value.

> [!check]- Answer & Why  
> Mallory does not build the request. The vendor does, and it attaches the ID belonging to the customer it is serving, which is hers. Your condition compares that with your ID and does not match. This fails if customers can edit their ID or the vendor attaches the wrong one.

> [!question] 2. Discrimination  
> For each statement, can (i) Mallory through Tallyline's product, (ii) Mallory calling from her own account, and (iii) a Tallyline support engineer using their own role get in? Assume Mallory and the engineer know every ARN and ID, and their own identity policies allow the call.
>
> - **A:** Principal `*`, `StringEquals` your external ID
> - **B:** Principal is `CollectorService`, no condition
> - **C:** Principal is Tallyline's account, `StringEquals` your external ID

> [!check]- Answer & Why
>
|  | (i) Through product | (ii) From her account | (iii) Engineer |
| --- | --- | --- | --- |
| A | No | **Yes** | **Yes** |
| B | **Yes** | No | No |
| C | No | No | **Yes** |
>
> A fails because the ID is not a password, and `*` lets anyone present it. B controls who sends but not for whom. C controls for whom the product acts, but lets other vendor identities type the value themselves. You need both the exact principal and the exact value.

> [!question] 3. Novel transfer  
> A function (code the cloud runs on demand) named `ingest-invoice` runs as a role that can write payment records. Its attached policy lets the storage service start it:
>
> 
>
```json
{
  "Effect": "Allow",
  "Principal": { "Service": "s3.amazonaws.com" },
  "Action": "lambda:InvokeFunction",
  "Resource": "arn:aws:lambda:us-east-1:111122223333:function:ingest-invoice",
  "Condition": {
    "ArnLike": { "aws:SourceArn": "arn:aws:s3:::acme-invoices" }
  }
}
```
>
> Note that the bucket ARN contains no account ID. Your team later deletes `acme-invoices` but leaves this statement. Who might start the function? Write the fix and two probes.

> [!check]- Answer & Why  
> **Gap:** if another account can then create a bucket with the same name, its ARN matches. Its owner could upload a fake invoice, and the storage service would start your function, which writes using your role. The condition bound a *name*, not an *owner*.
>
> **Fix:** require both. Keys inside one condition block must all match.
>
> 
>
```json
"Condition": {
  "ArnLike": { "aws:SourceArn": "arn:aws:s3:::acme-invoices" },
  "StringEquals": { "aws:SourceAccount": "111122223333" }
}
```
>
> Also delete the statement when you delete the bucket.
>
> **Probes:** (1) Control: an upload to your own `acme-invoices` starts the function. (2) On a test function, set `aws:SourceArn` to a test bucket owned by a second account you control, keep `aws:SourceAccount` as yours, and connect that bucket. It must not be able to start the function; check that setup is rejected or that an upload produces no run.

> [!question] 4. Spiral link  
> A teammate adds this to a role trust policy that already has an `Allow`:
>
> 
>
```json
{
  "Effect": "Deny",
  "Principal": { "AWS": "*" },
  "Action": "sts:AssumeRole",
  "Condition": { "StringNotEquals": { "sts:ExternalId": "tl-c-8841" } }
}
```
>
> What happens to a request with no external ID? Would this `Deny` alone grant access to a request with the right one?

> [!check]- Answer & Why  
> A request with no ID is **denied**: a negated operator such as `StringNotEquals` matches when the key is absent, and explicit deny takes precedence. A request with the right ID escapes this `Deny`, but a `Deny` never grants anything. It still needs a matching `Allow` in the trust policy and, across accounts, permission in the caller's identity policy.

### Retention Anchors

**Primitives**

- External principal trust: an outside identity may use something of yours.
- Confused deputy: a legitimate actor is steered into serving someone else.
- Caller-binding condition: the test that ties a grant to the intended caller and purpose.

**Causal edges**

- Shared deputy + no "for whom" test → one customer can reach another's resources.
- Account principal → that account decides which identities may call.
- Vendor-issued ID + vendor attaches it + you require it → steering fails.
- Absent key + `IfExists` → the test passes.
- Takeover of the trusted identity → binding no longer protects you.

**Refuted misconceptions**

- "Trusting the vendor's account admits only the intended use." It admits whatever identities that account permits.
- "A hard-to-guess role name is access control." Knowing a name is not something the policy tests.
- "No wildcards means no escalation path." A precisely named principal can still be steered.

**One habit:** for each outside principal, ask *who can send this, and for whom?* Then write an allow case and a deny case that could fail.
