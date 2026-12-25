## Every Cloud Action Is an API Call

### Advance Organizer

On a Linux server, your evidence came from the machine itself: processes, system calls, and file changes. In a cloud account, you also create users, delete storage, and switch off logging by **sending requests to the provider**. Those actions can happen without any process running on a machine you monitor.

| Where the action happens | Witness | Status |
| --- | --- | --- |
| Inside your server | Linux audit and eBPF records | Covered |
| Across the network | Connection records | Addresses and ports covered |
| **On your cloud resources** | **Cloud API audit log** | **This unit** |

Three refreshers:

- A log record is a witness statement: what one component says it observed.
- An IP address and port identify where a connection goes.
- A *principal* is who acts, a *credential* is what proves it, and a *permission check* decides whether the action may proceed.

**The skill:** given one record from AWS CloudTrail (Amazon's cloud audit log), say which credential asked for what, from where, with which client program, and whether it succeeded.

> [!question] Entry Prediction  
> Your company saves cloud audit records so it can investigate incidents. A record shows that someone asked the cloud to **stop saving them**. The request was refused, so nothing changed.
>
> What has this record told you?
>
> - (a) Nothing important, because the attempt failed.
> - (b) Only that a permission setting works.
> - (c) Something that needs investigating now.
>
> Commit to one and write a one-line reason.

> [!check]- Answer & Why  
> **(c).** The refusal protected the logging setting. It did not protect the credential. Someone who can use a real credential tried to blind you. The record also tells you when, from which address, and with what claimed client. You will read such a record field by field below.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one action, three witnesses

A build server, `build-07`, automatically ships your company's software. A file on it holds a credential for a cloud user named `ci-deploy`. All records in this unit are invented and trimmed.

**Witness 1, the server's eBPF process record:**

```json
{"ts":"2026-12-19T02:13:06Z","host":"build-07","pid":4412,"ppid":4398,"auid":1001,
 "exe":"/usr/local/bin/aws","argv":["aws","iam","list-users"]}
```

**Witness 2, a network flow record** (a summary of one connection):

```json
{"ts":"2026-12-19T02:13:06Z","src":"10.0.4.17","dst":"192.0.2.10","dport":443,
 "bytes_out":2100,"bytes_in":6400}
```

**Witness 3, the CloudTrail record:**

```json
{"eventTime":"2026-12-19T02:13:07Z",
 "eventSource":"iam.amazonaws.com",
 "eventName":"ListUsers",
 "awsRegion":"us-east-1",
 "sourceIPAddress":"203.0.113.40",
 "userAgent":"aws-cli/2.22.0 Python/3.12.6 Linux/6.8.0",
 "userIdentity":{"type":"IAMUser","userName":"ci-deploy",
   "arn":"arn:aws:iam::111122223333:user/ci-deploy",
   "accessKeyId":"AKIAEXAMPLECIDEPLOY"},
 "requestParameters":null,
 "responseElements":null}
```

IAM is the AWS service that manages users and their permissions. An ARN is AWS's full, unique name for a thing.

| Witness | What it can say | What it cannot say |
| --- | --- | --- |
| Process record | Which process ran which command | What the cloud did with it |
| Flow record | An encrypted connection went out | What was inside it |
| CloudTrail | What the cloud was asked, and by which credential | Which process or person sent it |

The addresses differ because your network swaps the server's private address (`10.0.4.17`) for a shared public one (`203.0.113.40`) on the way out. This is *network address translation*. The close times and matching address make a strong link between the records, but not proof. Nothing here yet says whether the command was malicious.

#### Representational: the path of one request

An **API** (application programming interface) is a service's published list of named operations. The **control plane** is the part of the cloud that creates, lists, configures, and deletes your resources.

A **control-plane API request** is a message asking the control plane to perform one named operation. It travels over HTTPS (web traffic encrypted with TLS) and carries a *signature*, a value computed using the credential's secret part.

```mermaid
flowchart LR
    A["Client<br/>command tool, program, or web console"] -->|"signed request over HTTPS"| B["Service endpoint<br/>decrypts and reads it"]
    B --> C{"Signature proves<br/>a known credential?"}
    C -->|no| X["Rejected<br/>identity not proven"]
    C -->|yes| D{"Permission check"}
    D -->|refused| F["Nothing changes"]
    D -->|allowed| E["Service attempts<br/>the operation"]
    F --> R1["Audit record<br/>errorCode: denial"]
    E -->|fails| R2["Audit record<br/>errorCode: other error"]
    E -->|works| R3["Audit record<br/>no errorCode"]
```

This explains the table above. The network sensor sits between the two ends and sees only encrypted bytes. The service **is** one of the ends. It must decrypt and read the request to act on it, so it can record what was asked.

#### Abstract: the anatomy of an audit record

**Audit record anatomy** means knowing which fields answer which question, and where each value comes from.

| Question | Fields | Source of the value | How far to trust it |
| --- | --- | --- | --- |
| Which credential? | `userIdentity` (`accessKeyId`, `arn`) | Service, after checking the signature | Strong for *which key*, silent on *who held it* |
| Asked for what? | `eventSource`, `eventName`, `requestParameters` | Client sends it, service reads it | Shows what was requested |
| From where? | `sourceIPAddress` | Service observes it | May be a shared or relay address |
| With which client? | `userAgent` | Client announces it | Self-reported, like `comm` or `argv` |
| Did it succeed? | `errorCode`, `errorMessage` | Service | See the rules below |
| When? | `eventTime` | Service | UTC |

The key identifier is the ID of the access key that signed the request, though it can be missing or empty for security reasons. The timestamp marks when the request was completed. [aws.amazon.com](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-user-identity.html)[aws.amazon.com](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html)

An **error code** is a short field naming why a request returned an error. It appears if the request returns an error. Read it in three ways: [aws.amazon.com](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html)

1. **No error reported:** treat the request as successful, subject to the limits below.
2. **Permission denial:** names vary, such as `AccessDenied` or `Client.UnauthorizedOperation`.
3. **Other error:** for example, the thing requested does not exist.

> **The invariant:** read every record as *credential → request → origin → claimed client → outcome*.

The same rule as a small program, handling one record at a time like a stage in a live detection pipeline:

```python
import json

# Common denial names. This list is NOT complete for all services.
DENIED = {"AccessDenied", "AccessDeniedException", "Client.UnauthorizedOperation"}

for line in open("cloudtrail.jsonl"):       # this course export: one record per line
    r = json.loads(line)                    # text -> dictionary
    who = r.get("userIdentity", {})         # empty dictionary if absent
    err = r.get("errorCode")                # None if there is no such field

    if err is None:
        outcome = "no error reported"
    elif err in DENIED:
        outcome = "DENIED"
    else:
        outcome = "failed: " + err

    print(r.get("eventTime"), who.get("accessKeyId"), who.get("arn"),
          r.get("eventSource"), r.get("eventName"), r.get("requestParameters"),
          r.get("sourceIPAddress"), r.get("userAgent"), outcome, sep=" | ")
```

### First-Principles Mechanism & Misconceptions

#### Worked example: the refused request

Eighteen minutes after the first record, this arrives:

```json
{"eventTime":"2026-12-19T02:31:44Z",
 "eventSource":"cloudtrail.amazonaws.com",
 "eventName":"StopLogging",
 "awsRegion":"us-east-1",
 "sourceIPAddress":"198.51.100.77",
 "userAgent":"Boto3/1.35.0 Python/3.12.6",
 "userIdentity":{"type":"IAMUser","userName":"ci-deploy",
   "arn":"arn:aws:iam::111122223333:user/ci-deploy",
   "accessKeyId":"AKIAEXAMPLECIDEPLOY"},
 "requestParameters":{"name":"org-audit"},
 "errorCode":"AccessDenied",
 "errorMessage":"User ... is not authorized to perform: cloudtrail:StopLogging"}
```

| Step | Reading | Why this step matters |
| --- | --- | --- |
| 1. Credential | Key `AKIAEXAMPLECIDEPLOY`, user `ci-deploy` | This is what you can cut off, and what you search other records for |
| 2. Request | Stop logging on `org-audit` (a *trail*, the setting that saves records) | The operation reveals what the caller tried to achieve |
| 3. Origin | `198.51.100.77`, not the build server's `203.0.113.40` | The same key is arriving from a different address |
| 4. Client | Claims to be Boto3, a Python library for AWS | A clue to compare with usual behavior, not proof |
| 5. Outcome | Denied | The trail was not stopped by *this* request |

**Conclusion:** treat the key as probably in someone else's hands. The attempted operation is log tampering. You do not yet know how the key was obtained.

#### Misconception: "Denied calls are harmless noise"

**Predict.** A tidy-minded teammate proposes deleting all denied records to reduce clutter. What is lost?

**Refute.** The record above changed nothing, yet it shows a working credential, an intention, an origin, and a time. Delete it and you lose a warning that may come *before* a successful action.

**Repair.** A denial means **the action did not happen, but the attempt did**. It also does not mean every denial deserves an alert. Scripts with missing permissions cause denials all day.

Suppose an invented day has 500 denied records, of which 5 come from an intruder:

| Rule | Alerts | Precision | Recall |
| --- | --- | --- | --- |
| Discard all denials | 0 | undefined (no alerts) | $0/5 = 0\%$ |
| Alert on every denial | 500 | $5/500 = 1\%$ | $5/5 = 100\%$ |
| Alert when this key was denied an operation it has never requested before | 12 | $4/12 \approx 33\%$ | $4/5 = 80\%$ |

The third rule is far quieter but misses one hostile call. It works only if you know the field names and each key's usual behavior (its *baseline*). Collecting more records without those adds volume, not discrimination.

#### Boundary conditions

- **Inside a server is different.** Running `useradd` changes one Linux machine. It is not a cloud control-plane request, so look for it in host records.
- **Not every cloud request is recorded by default.** Reading an individual stored file, for example, typically needs extra logging turned on. Treat that as a sensor coverage gap.
- **A missing `errorCode` is not always complete success.** Some services report error information inside `responseElements`, so inspect that too. [aws.amazon.com](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html)
- **You may not see the reply.** For read-only operations, `responseElements` is `null`. The first record shows that the user list was requested, not what names came back. [aws.amazon.com](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html)
- **The origin is not always an IP address.** When an AWS service is the caller, only its DNS name is shown (a text name such as `cloudformation.amazonaws.com`), or you may see an internal placeholder. [aws.amazon.com](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html)
- **`awsRegion` is not the caller's location.** It is the AWS geographic area the request was sent to. [aws.amazon.com](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html)

#### Faded example: your turn

> [!question] Complete steps 3 to 5
>
> 
>
```json
{"eventTime":"2026-12-19T02:33:10Z",
 "eventSource":"ec2.amazonaws.com",
 "eventName":"DescribeInstances",
 "awsRegion":"eu-west-1",
 "sourceIPAddress":"198.51.100.77",
 "userAgent":"aws-cli/2.22.0 Python/3.12.6 Linux/6.8.0",
 "userIdentity":{"type":"IAMUser","userName":"ci-deploy",
   "arn":"arn:aws:iam::111122223333:user/ci-deploy",
   "accessKeyId":"AKIAEXAMPLECIDEPLOY"},
 "errorCode":"Client.UnauthorizedOperation"}
```
>
> 1. **Credential:** the same `ci-deploy` key.
> 2. **Request:** list virtual servers (EC2 is the AWS service that runs them) in `eu-west-1`.
> 3. **Origin:** ______
> 4. **Client:** ______ (The text matches the build server's. What does that prove?)
> 5. **Outcome:** ______

> [!check]- Answer & Why  
> 3. **Origin:** `198.51.100.77`, the same address as the refused `StopLogging`. The shared key and address link the two records.  
> 4. **Client:** it *claims* to be the same command tool version as on `build-07`. This proves nothing about which machine sent it, because the client writes that text.  
> 5. **Outcome:** denied by the permission check.
>
> Blocking that one address would not be a lasting defense. The next request can come from another address with the same key.

### Contrasting Cases

|  | A: success | B: denial | C: other error | D: non-example |
| --- | --- | --- | --- | --- |
| Action | `ListUsers` | `StopLogging` | `GetUser` for a name that does not exist | `useradd svc-backup` in a server shell |
| Credential | `ci-deploy` key | `ci-deploy` key | `ci-deploy` key | Linux login, no cloud request |
| Origin | `203.0.113.40` | `198.51.100.77` | `203.0.113.40` | On the server |
| Outcome field | No `errorCode` | `AccessDenied` | `NoSuchEntityException` | Host record's own result |
| In CloudTrail? | Yes | Yes | Yes | No |

- **A versus B:** the same key, but a different request, origin, and outcome. The user name alone settles little.
- **B versus C:** both have an `errorCode`. Only B says permission was refused.
- **A versus D:** both concern users. A asks the cloud about **cloud** users, while D creates a **Linux** account.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why can CloudTrail name the requested operation when your network sensor, watching the same request, cannot?

> [!check]- Answer & Why  
> The request is encrypted in transit. The sensor in the middle sees addresses, ports, sizes, and times. The cloud service is the receiving end, so it decrypts the request, checks the signature, acts or refuses, and can record what it read.

> [!question] 2. Discrimination  
> Which of these are control-plane requests?  
> (a) `aws iam list-users` typed on a laptop  
> (b) `useradd` on a cloud server  
> (c) Clicking "Create bucket" in the cloud's web console (a bucket is a storage container)  
> (d) `cat /etc/passwd` on a cloud server

> [!check]- Answer & Why  
> **(a) and (c).** Both ask the provider to operate on cloud resources. The interface differs, but each becomes an API request. (b) and (d) act inside one server's operating system, even though that server is rented from the cloud.

> [!question] 3. Novel transfer  
> Secrets Manager is an AWS service that stores passwords. Answer the five questions, then state what you should assume and do about the password.
>
> 
>
```json
{"eventSource":"secretsmanager.amazonaws.com",
 "eventName":"GetSecretValue",
 "sourceIPAddress":"198.51.100.77",
 "userAgent":"Boto3/1.35.0 Python/3.12.6",
 "userIdentity":{"userName":"ci-deploy","accessKeyId":"AKIAEXAMPLECIDEPLOY"},
 "requestParameters":{"secretId":"prod/db-password"},
 "responseElements":null}
```

> [!check]- Answer & Why
>
> - **Credential:** the `ci-deploy` key.
> - **Request:** retrieve the secret `prod/db-password`.
> - **Origin:** `198.51.100.77`.
> - **Client:** claims to be Boto3.
> - **Outcome:** no error reported.
>
> The `null` response does **not** mean nothing was returned. The record leaves the secret out. Assume the caller received the password, and change the database password. Turning off the cloud key will not make an already copied password stop working.

> [!question] 4. Containment decision  
> A teammate says: "Power off `build-07` and block `198.51.100.77` on our company firewall. Then we're done." What is wrong, and what would you do first?

> [!check]- Answer & Why
>
> - **The firewall block misses the path.** A request from the intruder's machine to AWS need not cross your company network at all.
> - **Powering off leaves the key working.** A copy held elsewhere can still sign requests.
> - **Powering off destroys evidence.** Running processes and memory contents are lost, and they may show how the key was taken.
>
> A sound first move here is to **make the exposed key stop working**. That change is itself an API request and should appear in the audit log. Expect it to interrupt software deployments, so tell the owners. Then preserve the server's evidence, isolate the server as needed, review everything the key did, and replace the exposed password. Disabling one key undoes no earlier action and does not cover other stolen credentials.

> [!question] 5. Spiral link  
> "`userName` is `ci-deploy`, so our deployment pipeline did it." Use the ideas of *witness statement* and *credential* to correct this.

> [!check]- Answer & Why  
> The record is CloudTrail's statement that a request was signed with a credential belonging to `ci-deploy`. A credential proves an identity to the service, but whoever holds it can use it. To tie a request to the pipeline, you need more evidence: a matching process on `build-07`, a matching time and address, and behavior that fits the pipeline's usual work.

### Retention Anchors

**Primitives**

- **Control-plane API request:** a signed message asking the cloud to perform one named operation.
- **Record anatomy:** credential, request, origin, claimed client, outcome, plus time.
- **Error code:** why a request returned an error. A denial is only one kind.

**Causal edges**

- The service decrypts the request → it can record what a network sensor cannot see.
- Whoever holds a credential can sign requests → a user name does not identify the person or machine.
- The client writes `userAgent` → treat it as a claim.
- Read-only replies are omitted → a record of access may not show what was obtained.

**Refuted**

- "Denied calls are harmless noise." Nothing changed, but someone tried.
- "Blocking the address ends it." The credential still works from elsewhere.
- "More logs mean more signal." Signal needs known fields and a baseline.

**Next:** open up the `userIdentity` block to see the kinds of cloud identity and how permission decisions are made.
