## Where Host Meets Cloud: Instance Credentials

`SecEng 05 · ch02.it05 · Unit 22/75`

### Advance Organizer

**Domain position.** Host evidence shows what processes did on a server. Cloud audit logs show what an identity did through the provider's API (its programmable control interface). This unit covers the point where one intrusion moves from the first record set to the second.

**Prerequisite refreshers**

- **AssumeRole and temporary credentials (ch02.it03):** assuming a role returns an access key ID, a secret key and a session token that expire, and later audit records carry that key ID.
- **Web service to reverse shell (ch01.it07):** an exploited web service starts a shell that connects out to the attacker, who then types commands on the server.
- **Addresses and ports (ch00.it03):** a service listens on an address and port, and a client connects to it.

**Problem solved.** A process tree ends at one server. An audit log begins at some IP address. You need the fields that prove, or fail to prove, that both belong to one intrusion.

**Terms used below**

| Term | Plain meaning |
| --- | --- |
| Virtual machine (cloud "instance") | A rented server that runs as software on the provider's hardware |
| HTTP request | A message to a web service: `GET` reads something, `PUT` sends something |
| Header | A labelled line of extra information attached to an HTTP request |
| `curl` | A command-line program that sends HTTP requests |
| SDK | A code library that lets an application call the cloud API |

Examples use Amazon Web Services (AWS), where the virtual machine service is called EC2. All records are constructed and abbreviated.

> [!question] Entry Prediction  
> An attacker has a shell on `web-01`. They read the server's cloud credential and copy it to their own laptop. The server's firewall accepts incoming connections only on port 443. What happens when the laptop calls the cloud API with that unexpired credential, assuming the role permits the action and no rule restricts location?
>
> A. Refused, because the credential belongs to `web-01`  
> B. Accepted  
> C. Accepted only while the shell stays connected

> [!check]- Answer & Why  
> **B.** The laptop talks to the cloud API, not to `web-01`, so the server's firewall is never involved. The API checks the signature made with the secret key, the session token, expiry and permissions. The shell was only the way to obtain the strings. Closing it does not take them back.

### Concrete-to-Abstract Model

#### Case, host side

`web-01` is instance `i-0f3a9c21d7b845e10`. Its web service runs as user ID 33. One audit event (two records sharing serial `8841`):

```text
type=SYSCALL msg=audit(1797214265.412:8841): syscall=59 success=yes
  ppid=4302 pid=4410 auid=4294967295 uid=33 euid=33 ses=4294967295
  comm="curl" exe="/usr/bin/curl" key="exec"
type=EXECVE msg=audit(1797214265.412:8841): argc=7 a0="curl" a1="-s"
  a2="-X" a3="PUT" a4="http://169.254.169.254/latest/api/token" a5="-H"
  a6=582D6177732D6563322D6D657461646174612D746F6B656E2D74746C2D7365636F6E64733A203231363030
```

- `1797214265` is 2026-12-14 02:11:05 UTC.
- `a6` is hex-encoded because it contains a space. It decodes to `X-aws-ec2-metadata-token-ttl-seconds: 21600`, a request for a short-term pass lasting 6 hours.
- `auid=4294967295` means "unset": no person logged in to start this process chain.

Walking ancestry across the neighboring events gives:

```text
php-fpm (812)                      web application server
└─ sh (4301)                       02:09:40
   └─ bash -i (4302)               interactive shell, the reverse shell
      ├─ curl (4410)  02:11:05     PUT  /latest/api/token
      ├─ curl (4414)  02:11:19     GET  /latest/meta-data/iam/security-credentials/
      └─ curl (4417)  02:11:31     GET  .../security-credentials/web-app-role
```

The last request returns `AccessKeyId`, `SecretAccessKey`, `Token` and `Expiration`. The process records show the question, **not the answer**.

#### Case, cloud side

**Record 1, issuance.** EC2 obtains a credential for the server.

```json
{"eventTime":"2026-12-14T00:58:12Z","eventName":"AssumeRole",
 "sourceIPAddress":"ec2.amazonaws.com",
 "requestParameters":{"roleArn":"arn:aws:iam::111122223333:role/web-app-role",
                      "roleSessionName":"i-0f3a9c21d7b845e10"},
 "responseElements":{"credentials":{"accessKeyId":"ASIAEXAMPLEWEB01"}}}
```

**Record 2, normal application traffic.**

```json
{"eventTime":"2026-12-14T02:03:10Z","eventName":"PutObject",
 "sourceIPAddress":"203.0.113.10",
 "userIdentity":{"type":"AssumedRole","accessKeyId":"ASIAEXAMPLEWEB01",
   "arn":"arn:aws:sts::111122223333:assumed-role/web-app-role/i-0f3a9c21d7b845e10",
   "sessionContext":{"ec2RoleDelivery":"2.0"}}}
```

**Record 3, five minutes after the host reads.**

```json
{"eventTime":"2026-12-14T02:16:02Z","eventName":"GetCallerIdentity",
 "sourceIPAddress":"198.51.100.77",
 "userIdentity":{"type":"AssumedRole","accessKeyId":"ASIAEXAMPLEWEB01",
   "arn":"arn:aws:sts::111122223333:assumed-role/web-app-role/i-0f3a9c21d7b845e10",
   "sessionContext":{"ec2RoleDelivery":"2.0"}}}
```

`GetCallerIdentity` asks "who am I?", a common first test of a found credential. Records 2 and 3 show **one key ID, two source addresses**. `web-01`'s only public address is `203.0.113.10`.

#### Three new parts

| Concept | Definition | Role in the case |
| --- | --- | --- |
| **Virtual machine instance role** | A role attached to a server so its software gets temporary credentials without a stored long-term key | `web-app-role` |
| **Instance metadata service (IMDS)** | A provider-run service that each instance reaches at `169.254.169.254`, a *link-local* address (never forwarded beyond the local link), which hands out information about that instance, including the role credential | What the three `curl` processes contacted |
| **Off-instance credential use** | The instance's credential presented from somewhere other than that instance | Record 3 |

The record for issuance names the instance ID as the role session name, and its source is the EC2 service. That name then appears at the end of the `arn` (the identity's full resource name) in later records. [i.blackhat.com](https://i.blackhat.com/us-18/Wed-August-8/us-18-Bengtson-Detecting-Credential-Compromise-In-AWS-wp.pdf)

The field `ec2RoleDelivery` says how the credential was fetched from IMDS. A value of 1.0 indicates IMDSv1, the older version, which answers a basic request with no session token. A value of 2.0 indicates IMDSv2, which requires the `PUT` step first. **Neither value says where the credential was used.** IMDSv2 does not stop an attacker who can already run commands on the server. [aws.amazon.com](https://aws.amazon.com/fr/blogs/security/incident-response-guide-for-aws-cloudtrail-investigations-part-2/)[aws.amazon.com](https://aws.amazon.com/blogs/security/incident-response-guide-for-aws-cloudtrail-investigations-part-2/?tag=macmyths0d-20)

#### Structure

```mermaid
sequenceDiagram
    participant A as Attacker machine
    participant H as Shell on web-01
    participant M as Metadata service
    participant C as Cloud API
    participant L as API audit log
    C->>L: AssumeRole by EC2, key ID issued
    C->>M: Supplies role credential
    A->>H: Commands over reverse shell
    H->>M: PUT token, then GET credential
    M-->>H: Key ID, secret, session token
    Note over H,M: Inside the instance, no API audit record
    H-->>A: Three strings copied out
    A->>C: Signed request from 198.51.100.77
    C->>L: Same key ID, new source address
```

#### Invariant

> **An instance role controls who is handed the credential. It does not, by itself, control who can present it.**

| Question | Host field | Cloud field |
| --- | --- | --- |
| Which server? | Host name, mapped to instance ID by your asset inventory | Session name in `userIdentity.arn` |
| Which credential? | Not visible | `userIdentity.accessKeyId` |
| Who fetched it? | `pid`, `ppid`, `exe`, `uid`, argv, or a connection to `169.254.169.254` | Not visible |
| Where was it used? | Not visible | `sourceIPAddress`, `vpcEndpointId` |
| Fetched how? | Presence of the `PUT` step | `sessionContext.ec2RoleDelivery` |

### Worked -> Faded Practice + Misconception Repair

#### Misconception: "A server's credentials work only from that server"

The source of the confusion is that the metadata address really is reachable only from the instance. That limits **collection**, not **use**. What IMDS returns is ordinary text, and whoever holds all three strings can sign requests.

Provider policies can add a location restriction. AWS condition keys record the instance's virtual private network and private address, so a deny rule can compare them with where a request came from. That comparison depends on the request arriving through a private network endpoint (a private doorway from your network to a cloud service). It also does not stop an attacker who sends requests through the compromised server. [aws.amazon.com](https://aws.amazon.com/blogs/security/how-to-use-policies-to-restrict-where-ec2-instance-credentials-can-be-used-from)

#### Worked example: reconstruct the chain

| Step | Action | Result | Why this step |
| --- | --- | --- | --- |
| 1 | Keep records whose `sessionContext` has `ec2RoleDelivery` | Records 2 and 3 | Only instance credentials have a known home location |
| 2 | Group by `accessKeyId`, list distinct sources | `.10` and `.77` | One credential in two places is the lead |
| 3 | Look up the instance's expected addresses | `.77` is not one | A second address alone proves nothing without a baseline |
| 4 | On that instance, search *before* 02:16:02 for contact with `169.254.169.254` | PIDs 4410, 4414, 4417 | Collection must come before use |
| 5 | Walk ancestry from 4417 | `bash -i` ← `sh` ← `php-fpm` | This finds the entry path, not just the theft |

**Finding.** The web service was exploited, a reverse shell was opened, the role credential was read, and it was used off-instance.

**Confidence bounds**

- **Observed:** the reads happened, and this instance's credential appeared at an unexpected address.
- **[Inference]:** the address is the attacker's, and the 02:11:31 read is how they got the key. No record captures the strings leaving.
- **Not yet known:** the exact web flaw. Web request logs are needed for that.

#### From finding to detection rule

Blocking `198.51.100.77` fails as soon as the attacker changes address. A durable rule tests something they cannot choose: **your own list of where each instance can send from**.

```python
# expected[instance] = that instance's own addresses, from the asset inventory
for line in audit_lines:
    rec = json.loads(line)
    who = rec.get("userIdentity", {})
    if "ec2RoleDelivery" not in who.get("sessionContext", {}):
        continue                                   # not an instance credential
    instance = who["arn"].split("/")[-1]           # session name = instance ID
    src = rec["sourceIPAddress"]
    if src.endswith(".amazonaws.com") or src == "AWS Internal":
        continue                                   # cloud service acting for the role
    endpoint = rec.get("vpcEndpointId")            # set when a private doorway was used
    ok = src in expected.get(instance, set()) and (
        endpoint is None or endpoint in my_endpoints)
    if not ok:
        alert_once((who["accessKeyId"], src), rec) # one alert per key and source
```

The expected set must include the instance's public address, its private address, and any shared outbound gateway it uses (a *NAT gateway*, which lets many servers share one public address). The endpoint test matters because private addresses repeat between unrelated networks.

Collecting more audit logs does not replace that inventory: the fact that makes `.77` abnormal is not inside any log record.

#### Companion host rule

The attacker need not use `curl`, so watch the connection instead of the program name:

```text
-a always,exit -F arch=b64 -S connect -F uid=33 -k web-connect

type=SOCKADDR msg=audit(1797214265.431:8842): saddr=02000050A9FEA9FE0000000000000000
```

`0200` means IPv4, `0050` is port 80, and `A9FEA9FE` is `169.254.169.254`. This audit rule cannot select by destination, so your program filters the address afterward. Alert when the connecting process has a shell under the web service in its ancestry, or an `exe` outside that server's baseline. Do not trust `comm`. This rule misses a process that has changed to another user ID, so cover those IDs too.

#### What evades what

| Attacker change | Cloud rule | Host rule |
| --- | --- | --- |
| New source address | Fires | Unaffected |
| Fake `userAgent` (self-reported program label) | Fires | Unaffected |
| Renames or replaces `curl` | Unaffected | Fires on lineage and connection |
| Sends API calls **through** `web-01` | **Misses** | Fires if the reader looks abnormal |
| Tricks the web application itself into fetching the credential | Fires if used elsewhere | **Misses**: normal `exe`, no new process |
| Uses the credential to assume a second role | Fires on that `AssumeRole` if sent from elsewhere | Unaffected |

For the last row, follow the issued key ID into the second role's records. Also list the remaining blind spot: another machine behind the same NAT gateway shares an expected address.

#### False positive bounds

Assume 30 days of records contain 60,000 distinct (key ID, source) pairs, of which 2 are theft, and the rule catches both.

| Baseline quality | False positive rate | False alerts | Precision |
| --- | --- | --- | --- |
| Inventory misses some gateways | 1% | about 600 | $\frac{2}{2+600}\approx 0.33\%$ |
| Inventory maintained | 0.01% | about 6 | $\frac{2}{2+6}=25\%$ |

A usable bound to test on your own history is: **false positive rate at most 0.01%, or about 6 false alerts per 30 days at this volume**. The numbers are assumptions, not measured rates. Theft that stays on the instance is outside this rule, so "2 of 2" is not its recall for all credential theft.

> [!question] Faded Step  
> Server `report-02`. Inventory: NAT address `203.0.113.50`, private address `10.0.2.44`, your endpoint `vpce-0a1b`. All four cloud records carry the same instance-role key ID.
>
| Record | Time | Source | Endpoint |
| --- | --- | --- | --- |
| A | 09:00 | `203.0.113.50` | none |
| B | 09:41 | `10.0.2.44` | `vpce-0a1b` |
| C | 09:52 | `192.0.2.200` | none |
| D | 09:53 | `athena.amazonaws.com` | none |
>
> Host connections to `169.254.169.254`:
>
> - 09:05, PID 990, `exe=/usr/bin/python3.12`, the application service
> - 09:49, PID 2210, `exe=/tmp/.x/python3`, parent `bash`, grandparent PID 990
>
> Steps 1 and 2 are done: all four are instance-credential records under one key. **Complete steps 3 to 5**, and state one thing you cannot prove.

> [!check]- Answer & Why  
> **Step 3:** only **C** is unexpected. A is the known gateway. B is the instance's own private address through your endpoint. D is a cloud service acting with the role.
>
> **Step 4:** PID 2210 is the suspicious reader, 3 minutes before C. PID 990's 09:05 read fits ordinary SDK behavior.
>
> **Step 5:** 2210 ← `bash` ← application service (990). The application is the likely entry path. The name `python3` is no reassurance, because the executable sits in a temporary directory.
>
> **Cannot prove:** that 2210 received and exported the key. The metadata response and the outgoing copy are not in these records. You also have not shown that PID 990 is uncompromised.

#### What this means for containment

A common instinct is "terminate the server now". That destroys running-process evidence, and it is not how a copied credential is revoked. The key lives on the attacker's machine.

| Order | Action | Reason | Cost or check |
| --- | --- | --- | --- |
| 1 | Cut the instance's network access, keeping it powered on | Ends the attacker's ability to read a fresh credential | Service interruption. Confirm the open shell really dropped, since some cloud firewall changes leave existing connections alive |
| 2 | Revoke the role's active sessions | AWS attaches a deny policy that blocks credentials issued before the revocation | Every server using this role is affected |
| 3 | Capture memory and disk, then rebuild from a clean image and fix the flaw | Removes the foothold without losing evidence | Takes longer [aws.amazon.com](https://docs.aws.amazon.com/console/iam/immediate-session-revoke) |

After revocation, IMDS can keep serving the revoked credential until it expires, so legitimate applications may stay broken until their servers are issued a new one. If the attacker's API calls are actively causing damage, run step 2 immediately alongside step 1. [cloudsecurityalliance](https://cloudsecurityalliance.org/articles/containing-compromised-ec2-credentials-without-hopefully-breaking-things)

### Exit Check (Production & Transfer)

> [!question] 1. Causal explanation  
> In four sentences or fewer, explain how a flaw in one web page can become API calls from another country. Name the host evidence and the cloud evidence.

> [!check]- Answer & Why  
> The flaw gives the attacker code execution (or control of a request) on an instance that has a role. From there they ask IMDS at `169.254.169.254` for the role's temporary credential, which appears on the host as a process or connection to that address. The credential is portable text, so their own machine can sign API requests with it. The audit log then shows the instance ID as session name, the issued key ID, and a `sourceIPAddress` the instance does not use.
>
> **Why it matters:** each link rests on a different field, so a missing link tells you which evidence to go and get.

> [!question] 2. Novel application  
> A photo service lets users supply a web link, and the server downloads it. The audit log shows the server's instance credential used from an unknown address with `ec2RoleDelivery: "1.0"`. The process tree shows **no new processes**.
>
> (a) Does the clean process tree clear the server? (b) State the likely root cause and how you would confirm it. (c) Name two fixes to the root cause or exposure.

> [!check]- Answer & Why  
> **(a) No.** The existing application process can make the request itself, so no `execve` occurs.
>
> **(b) Likely root cause [Inference]:** the download feature accepted a link to `169.254.169.254` and returned the answer to the attacker. This flaw is called *server-side request forgery*. `1.0` fits, because a plain `GET` was enough. Confirm with application or web request logs showing the metadata address (or a redirect or name leading to it) as the supplied link, plus connection records from the application process.
>
> **(c)** Require IMDSv2, since a simple link fetch cannot normally send the `PUT` and custom header. Also validate the destination after redirects and name lookup, or block the application user from reaching the metadata address if it does not need the role. Narrowing the role's permissions limits damage.
>
> **Still required:** revoke the existing sessions. Requiring IMDSv2 does not cancel a credential already taken.

### Retention Anchors

**Core primitives**

- **Instance role:** temporary credentials for a server, with no stored long-term key.
- **Instance metadata service:** the local-only address that hands out those credentials.
- **Off-instance use:** this instance's credential arriving from somewhere it cannot normally send from.

**Causal edges**

- Code or request control on the instance → metadata read → portable credential → API calls from anywhere permitted.
- Instance ID in the session name → joins cloud records to the host.
- Access key ID → joins issuance, normal use and theft.

**Boundary conditions**

- Local-only **collection** does not mean local-only **use**.
- A metadata read is normal behavior. The reader and its ancestry make it suspicious.
- An expected source address does not clear an intrusion, because requests can go through the server.
- Source rules are only as good as the address inventory.
- IMDSv2 narrows theft paths. It does not help once an attacker can run commands.
- Terminating a server is not credential revocation.
- Other providers offer similar metadata services, with different requests and log fields.

**Next:** ch02.it06 reads *what* the stolen identity does in the API trail, which still works when the source address looks normal.
