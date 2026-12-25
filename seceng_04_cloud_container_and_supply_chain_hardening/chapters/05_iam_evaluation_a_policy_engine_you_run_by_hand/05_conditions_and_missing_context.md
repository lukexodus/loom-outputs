## Conditions and Missing Context

### Advance Organizer

You can already decide a request using **implicit deny** (nothing matches, so refuse), **explicit allow** (a matching `Allow` permits) and **explicit deny** (a matching `Deny` beats every `Allow`). This unit adds the part that makes a statement match only *sometimes*.

The `Condition` block is where policies say "only from this network" or "only with a second sign-in factor". It is also where a policy can look strict and still let a request through. It resembles a seccomp argument condition: a rule applies only if a value passes a test. The new problem is that the value may **not be there at all**.

Three new terms:

- A **context key** is the name of one fact in the request context, such as the caller's IP address (`aws:SourceIp`).
- A **condition operator** is the test applied to that fact, such as `StringEquals` (text is equal) or `IpAddress` (address is in a range).
- **Absent-key behavior** is the true or false result the operator gives when the request has no such fact.

The examples use AWS-style JSON and its rules. Other cloud providers write conditions differently, so check their rules rather than carrying these over.

> [!question] Entry Prediction  
> A principal has an `Allow` for uploading files. It also has this statement, meant to block uploads without multi-factor authentication (MFA, a second proof of identity such as a phone code):
>
> 
>
```json
{
  "Effect": "Deny",
  "Action": "s3:PutObject",
  "Resource": "*",
  "Condition": { "Bool": { "aws:MultiFactorAuthPresent": "false" } }
}
```
>
> A script uploads using a long-lived access key (a secret kept in a file). Its request carries **no** `aws:MultiFactorAuthPresent` key at all. Is the upload allowed or denied? Write down your answer and the reason.

> [!check]- Answer & Why  
> **Allowed.** `Bool` asks whether the key is present with the value `false`. There is no key, so the test is false. The `Deny` does not apply, and the `Allow` stands.
>
> "No MFA happened" and "the request says MFA is `false`" are different facts.

### Concrete-to-Abstract Model

#### One statement, three requests

`s3:GetObject` means "download a file". The long string under `Resource` is an **ARN**, the provider's full name for a resource. Here it means every file in the storage container named `releases`.

```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::releases/*",
  "Condition": {
    "IpAddress": { "aws:SourceIp": "203.0.113.0/24" }
  }
}
```

Read the `Condition` as three nested levels: **operator → context key → policy value**. The value `203.0.113.0/24` means every address from `203.0.113.0` to `203.0.113.255`.

| Request context | Test result | Does this `Allow` apply? |
| --- | --- | --- |
| `aws:SourceIp` = `203.0.113.20` | **match**: true | Yes |
| `aws:SourceIp` = `198.51.100.7` | **differ**: false | No |
| no `aws:SourceIp` | **missing**: false | No |

On AWS, the last case really happens. A request sent over a private route from inside your cloud network to the service (a "VPC endpoint") does not carry `aws:SourceIp`.

#### The structure

```mermaid
flowchart TD
    A{"Do action and resource match?"}
    A -- No --> X["Statement does not apply"]
    A -- Yes --> B{"Is the context key in the request?"}
    B -- Yes --> C["Compare request value with policy value"]
    B -- No --> D{"Which operator form?"}
    D -- "Plain, such as StringEquals" --> F["Test is false"]
    D -- "Negated, such as StringNotEquals" --> T["Test is true"]
    D -- "Ends in IfExists" --> T
    C -- "Test fails" --> F
    C -- "Test passes" --> T
    F --> X
    T --> Y["Statement applies if every other test is also true"]
```

#### Operator forms

| Form | Key matches a listed value | Key differs | Key missing |
| --- | --- | --- | --- |
| Plain: `StringEquals`, `IpAddress`, `Bool` | true | false | **false** |
| Negated: `StringNotEquals`, `NotIpAddress` | false | true | **true** |
| Plain plus `IfExists`: `BoolIfExists` | true | false | **true** |

One more operator, `Null`, tests only whether the key is there. `"Null": {"aws:SourceIp": "true"}` is true when the key is **missing**. With `"false"`, it is true when the key is **present**.

When a condition has several parts:

- Different operators or different keys must **all** be true (AND).
- Several values for one key under a plain operator need **at least one** match (OR).
- Several values under a negated operator require the request value to match **none** of them.

#### Effect decides whether "true" is safe

A test that **fails closed** ends in refusal when information is missing. A test that **fails open** removes a barrier.

| When the key is missing | Plain operator (false) | Negated or `IfExists` (true) |
| --- | --- | --- |
| In an `Allow` | Allow is skipped: **fails closed** | Allow applies: **fails open** |
| In a `Deny` | Deny is skipped: **fails open** | Deny applies: **fails closed** |

A skipped `Deny` grants nothing by itself. The request succeeds only if some `Allow` applies.

**Invariant:** a condition decides only whether **its own statement** applies. A missing key still produces a definite result, chosen by the operator.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a release manager

**Intended rule:** Maria may download releases only from the office network, and may upload only after MFA. Assume the three statements below are the only ones in force for her. `Sid` is just a label for a statement.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "OfficeRead", "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::releases/*",
      "Condition": { "IpAddress": { "aws:SourceIp": "203.0.113.0/24" } } },
    { "Sid": "ReadAndUpload", "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::releases/*" },
    { "Sid": "NoUploadWithoutMfa", "Effect": "Deny",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::releases/*",
      "Condition": { "Bool": { "aws:MultiFactorAuthPresent": "false" } } }
  ]
}
```

Both requests below come from home (`198.51.100.7`), use Maria's old long-lived key, and therefore have no MFA key.

**R1: download**

| Statement | What happens | Why |
| --- | --- | --- |
| `OfficeRead` | skipped | The address differs from the office range. |
| `ReadAndUpload` | **applies** | Action and resource match, and it has no condition. |
| `NoUploadWithoutMfa` | skipped | It covers uploads only. |

Result: **allowed**, which breaks the office rule.

**R2: upload**

| Statement | What happens | Why |
| --- | --- | --- |
| `OfficeRead` | skipped | It covers downloads only. |
| `ReadAndUpload` | **applies** | Nothing restricts it. |
| `NoUploadWithoutMfa` | skipped | `Bool` on a missing key is false. |

Result: **allowed**, which breaks the MFA rule.

#### Repair, with reasons

1. Remove `s3:GetObject` from the second statement and rename it `Upload`. This leaves only one way to get download permission, and that way checks the network.
2. Change `Bool` to `BoolIfExists` in the `Deny`. A missing key now makes the test true, so the block holds.

| Request after repair | Deciding fact | Result |
| --- | --- | --- |
| Download from home | No `Allow` applies | implicit deny |
| Upload with old key | Key missing, so `Deny` applies | explicit deny |
| Upload after MFA (value `true`) | `Upload` applies, `Deny` skipped | allowed |
| Download from office | `OfficeRead` applies | allowed |

The last two rows matter because a repair must also keep the intended work possible.

State the MFA rule as an invariant with a probe that can fail: *"No upload succeeds without MFA."* Probe it by uploading a harmless test file with the old key. If the upload succeeds, the invariant is false.

#### Two misconceptions to remove

**"A condition on one `Allow` also restricts the other `Allow`s."** It does not. In R1, `OfficeRead` failed its test and simply dropped out. `ReadAndUpload` was judged separately and permitted the download. To restrict access, either make **every** relevant `Allow` carry the condition, or add a `Deny`, which overrides all of them.

**"A condition on a missing key is simply ignored."** If it were ignored, the `Deny` in R2 would act as an unconditional block and the upload would fail. In fact the test evaluated to false and switched the `Deny` off. This mistaken belief predicts protection where there is none.

#### Faded example: a build pipeline

A CI pipeline is an automated series of steps that builds and publishes code. A **runner** is the machine that executes those steps. This GitHub-style workflow uploads a release:

```yaml
jobs:
  publish:
    runs-on: [self-hosted, release]
    steps:
      - run: aws s3 cp app.tar.gz s3://releases/app.tar.gz
```

The intended rule is that the bot may upload only from the runner network, `192.0.2.0/24`. It has an unconditional `Allow` for `s3:PutObject` on `releases/*`, plus this `Deny` on the same action and resource:

```json
"Condition": { "NotIpAddress": { "aws:SourceIp": "192.0.2.0/24" } }
```

Two requests are traced for you:

| Request | `Deny` test | Result |
| --- | --- | --- |
| From `192.0.2.10` | false (address is inside the range) | allowed |
| From `198.51.100.7` | true (address is outside the range) | explicit deny |

> [!question] Complete the trace
>
> 1. The real runner now uploads over a private route, so `aws:SourceIp` is missing. What happens?
> 2. To fix the broken pipeline, a teammate changes the `Deny` condition as shown below. What happens to a request with no `aws:SourceIp`, sent from **any** private route?
>
> 
>
```json
"Condition": {
  "NotIpAddress": { "aws:SourceIp": "192.0.2.0/24" },
  "Null": { "aws:SourceIp": "false" }
}
```

> [!check]- Answer & Why
>
> 1. **Explicit deny.** A negated operator is true on a missing key, so the `Deny` applies. It fails closed, even though this caller is the real runner.
> 2. **Allowed.** `NotIpAddress` is true, but `Null: "false"` requires the key to be present, so it is false. Both must be true, so the whole `Deny` is skipped and the unconditional `Allow` wins.
>
> The "fix" restores the pipeline by opening every route that omits the address. A real fix has to test a fact that the private route **does** supply, such as the identifier of the approved endpoint (`aws:SourceVpce`). Keep the public-address rule for other routes, and check which keys your actual requests carry.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Why does adding `IfExists` to the MFA `Deny` close a hole, while adding `IfExists` to a condition on an `Allow` can open one? Answer in two or three sentences.

> [!check]- Answer & Why  
> `IfExists` makes a missing key count as a passing test, so the statement can apply without that information. For a `Deny`, this blocks more requests. For an `Allow`, it permits more requests, including ones that never supplied the fact you meant to check.

> [!question] Apply it to a new case  
> A bot should create secrets (stored passwords or keys) for development and testing, never for production. A **tag** is a name-value label, and `aws:RequestTag/env` is the `env` tag sent with a create request. Assume creation needs only the action shown, and that these are the only statements.
>
> 
>
```json
{ "Effect": "Allow", "Action": "secretsmanager:CreateSecret",
  "Resource": "*",
  "Condition": { "StringNotEquals": { "aws:RequestTag/env": "prod" } } }
```
>
> 1. Decide the result for `env=dev`, `env=prod`, `env=Prod`, and no `env` tag.
> 2. A teammate adds a `Deny` using `StringEquals` on `env` = `prod`. Which problems remain?
> 3. Write a condition that permits only `dev` and `test`, and say why it handles a missing tag.

> [!check]- Answer & Why  
> **1.**
>
| Tag sent | Test | Result |
| --- | --- | --- |
| `env=dev` | true | allowed |
| `env=prod` | false | implicit deny |
| `env=Prod` | true, because `StringEquals` and `StringNotEquals` are case-sensitive | allowed |
| none | true, because the operator is negated | allowed |
>
> **2.** Both holes remain. For `Prod`, the new `Deny` does not match. With no tag, its plain operator is false. In each case the old `Allow` still applies.
>
> **3.** List what is permitted instead of what is forbidden:
>
> 
>
```json
"Condition": {
  "StringEquals": { "aws:RequestTag/env": ["dev", "test"] }
}
```
>
> Put this on the `Allow`. A missing tag, `prod` and `Prod` all fail the test, leaving implicit deny. If other `Allow` statements might be added later, also add a `Deny` using `StringNotEquals` with `["dev", "test"]`. That `Deny` applies to a missing tag and to every value outside the list.

### Retention Anchors

**Core primitives**

- A context key is a fact the request may or may not carry.
- A condition has the shape operator → key → value.
- Judge each statement separately, then let explicit deny override allow, with implicit deny as the fallback.

**Causal edges**

- Missing key + plain operator → false.
- Missing key + negated operator or `IfExists` → true.
- True in an `Allow` → permission can be given. True in a `Deny` → the request is blocked.
- One conditional `Allow` + another broader `Allow` → the broader one still works.

**Boundary conditions**

- `Null` tests presence, not the value.
- Operators prefixed `ForAllValues:` or `ForAnyValue:` handle keys holding lists and have their own empty or missing rules. They are not covered here.
- Which keys a request carries depends on the service, the action and how the caller connects. Verify it rather than assume it.
- For every condition, ask three questions: what if the value **matches**, **differs**, or is **missing**?
