## Anatomy of an Authorization Request

### Advance Organizer

So far you have traced what a process can do to a **kernel** (through system calls and capabilities) and to a **cluster API server** (through role-based access control, or RBAC). A deployment bundle has a third target: the **cloud account** that holds its storage, databases, and virtual machines.

A **cloud provider** is a company that rents out those things. Its **cloud provider API** is the network service that accepts requests to create, read, change, or delete them.

Before you can ask "is this allowed?", you must write down exactly what "this" is. That is the skill in this unit: turn any described cloud operation into four values. How the provider reaches its yes or no comes in later units.

*Notation used here:* `examplecloud`, `cloudctl`, and names such as `storage:WriteObject` are invented, vendor-neutral stand-ins. Real providers spell these differently.

> [!question] Entry Prediction  
> A virtual machine called `vm-7` has its own cloud identity, `build-server`. A developer, Dana, pastes her personal access token (a bearer credential) into a terminal on `vm-7`. She runs `cloudctl` to delete a stored file, and the tool sends her token with the request.
>
> Whom does the provider treat as making the call: `vm-7`'s identity, `cloudctl`, or Dana? Write your answer and one reason.

> [!check]- Answer & Why  
> **Dana.** The provider identifies the caller from the credential that arrives with the request. The request carried Dana's token, so Dana is the caller. `vm-7` is where the request was sent from, and `cloudctl` is the program that built it. Neither replaces the identity proved by the credential.

---

### Intuition to Formalism

#### Concrete: a pipeline that publishes a file

A **CI (continuous integration) pipeline** is an automated job that runs when something happens to your code, such as a push. This workflow file describes one:

```yaml
name: release
on:
  push:
    branches: [main]
jobs:
  publish:
    runs-on: self-hosted          # a machine the team operates itself
    env:
      CLOUD_ACCESS_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
    steps:
      # build steps that produce app.tar are omitted
      - run: cloudctl storage upload app.tar res://acct-1001/storage/releases/app.tar
```

The `run` line looks like a file copy. What actually leaves the machine is a network request:

```http
PUT /acct-1001/storage/releases/app.tar HTTP/1.1
Host: api.examplecloud.test
Authorization: Bearer <value of DEPLOY_TOKEN>
User-Agent: cloudctl/2.3

<bytes of app.tar>
```

The provider authenticates the token and records what was asked:

```json
{
  "principal": "svc://acct-1001/release-publisher",
  "action": "storage:WriteObject",
  "resource": "res://acct-1001/storage/releases/app.tar",
  "context": {
    "time": "2026-12-25T09:12:05Z",
    "sourceIp": "203.0.113.24",
    "encryptedConnection": true,
    "userAgent": "cloudctl/2.3"
  }
}
```

#### Representational: four slots

| Slot | Question it answers | In the example | Where it comes from |
| --- | --- | --- | --- |
| **Principal** | Which identity is asking? | `release-publisher` | Authentication of the credential |
| **Action** | Which operation? | `storage:WriteObject` | The API operation being called |
| **Resource** | On which specific thing? | `.../releases/app.tar` | The target named in the request |
| **Request context** | Under what circumstances? | time, source address, encryption, tool name | Facts about this particular request |

The **source address** is the address the provider sees. It may be a shared outbound address for a whole network, so it need not be the machine's own address.

```mermaid
flowchart LR
    W["Web console"] --> API
    C["Command-line tool"] --> API
    S["Your own script"] --> API
    API["Cloud provider API"] --> AU["Authenticate the credential"]
    AU --> T["Request: principal, action, resource, context"]
    T --> D{"Permission decision"}
    D -->|yes| OP["Operation happens"]
    D -->|no| ER["Error response"]
```

Three very different starting points meet at one place. The decision is made on what arrives there.

#### Abstract: the rule

A **principal** is the identity the provider holds responsible for a request. An **action** is a named operation, and a **resource** is the thing it targets. The **request context** is the set of other facts about that request that are available when it is judged.

$$
\text{decision} = f(\text{principal},\ \text{action},\ \text{resource},\ \text{context};\ \text{permission rules})
$$

A tool or a machine can influence the decision only by changing one of these inputs or the rules themselves.

---

### First-Principles Mechanism & Misconceptions

#### Why describe requests instead of people and programs?

The provider cannot watch your screen or inspect your intentions. It receives a message over the network. Anyone who can build the same message can ask for the same thing, using any program. So the permission check has to sit where the messages arrive, and it has to work from what the message and its delivery reveal.

#### Worked example: a button click

*Dana signs in to the provider's web console from home and clicks **Delete** next to yesterday's backup copy (a "snapshot") of the orders database.*

1. **Find the API request behind the click.** The console is a web page that sends requests on your behalf. *Why:* the button is not what gets checked.
2. **Principal:** `user://acct-1001/dana`. *Why:* she signed in, so the console's requests carry a credential for her.
3. **Action:** `database:DeleteSnapshot`. *Why:* name the operation performed, not the button label.
4. **Resource:** `res://acct-1001/database/orders/snapshot/2026-12-24`. *Why:* "a snapshot" is too vague, because permission for one snapshot need not cover another.
5. **Context:** the time, her home network's public address, an encrypted connection, and whether her sign-in used a second proof such as a phone code. *Why:* these facts can differ between two otherwise identical deletions.

Opening the page that *shows* the button already sent at least one other request, such as `database:ListSnapshots`. One click or one command can produce several requests, and **each is judged separately**.

> [!question] Faded example  
> A scheduled script on a reporting server uses a token issued to `svc://acct-1001/reporter` to download `march.csv` from the `finance` collection in storage. The provider sees source address `198.51.100.8` at 02:00 UTC.
>
> - Principal: `svc://acct-1001/reporter`
> - Action: ______
> - Resource: ______
> - Context: ______

> [!check]- Answer & Why
>
> - **Action:** `storage:ReadObject`. Downloading reads a stored file. Any clear read-operation name is fine, since the notation is invented.
> - **Resource:** `res://acct-1001/storage/finance/march.csv`. Name the exact file, not "storage" or "the finance server".
> - **Context:** time 02:00 UTC and source address `198.51.100.8`. These describe the circumstances of this call. They do not say who is calling or what is being touched.

#### Misconception 1: "Permissions attach to the console or the tool"

**Predict.** A team removes the Delete button from an internal dashboard that uses Dana's cloud identity. Can Dana's identity still delete snapshots?

**Refute.** Yes, if the permission rules allow it. Dana, or anyone holding her credential, can send `database:DeleteSnapshot` from a command-line tool or a script. Hiding a button changes what one program offers. It does not change what the API accepts.

**Repair.** Permissions govern **API requests**. A provider may record which tool sent a request, and some let rules examine that value. The sender writes it, however, so it can be forged. In the HTTP example, `User-Agent` is just a line of text the client chose.

#### Misconception 2: "The machine making the call is the principal"

**Predict.** This pod has no cloud token in its manifest and no cluster token. Can its code make cloud requests?

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: report-job
  namespace: analytics
spec:
  serviceAccountName: report-sa
  automountServiceAccountToken: false
  containers:
    - name: report
      image: registry.example.test/report@sha256:<digest>   # placeholder
      command: ["python", "/app/report.py"]
```

**Refute.** It may be able to. On many cloud virtual machines, software can ask the **instance metadata endpoint** for a credential belonging to the machine's cloud identity. If the pod can reach that endpoint and the platform does not block it, the code receives the **node's** credential. Its requests then show `principal: svc://acct-1001/node-pool-a`.

```mermaid
flowchart LR
    F["Foothold: code running in report-job"] -->|"precondition: endpoint reachable"| M["Ask metadata endpoint"]
    M -->|"gain: node credential"| R["Send cloud API request"]
    R --> P["Principal seen: node-pool-a"]
```

The container's namespaces did not change who the credential represents. A container is still a process on a shared kernel, and here it also reached a service meant for its node.

**Repair.** A machine is a **place** where requests are sent from. The principal is whichever identity the **presented credential** proves. A machine can have an identity assigned to it, but one machine can send requests as several principals, and one credential can be used from many machines.

#### Turn the repair into a probe

Invariant: *code in `report-job` cannot obtain the node's cloud identity.*

Probe: from inside the pod, request a credential from the metadata endpoint. The probe **fails** if a usable credential comes back. An egress (outgoing traffic) network policy can be a cut point, provided the cluster's networking enforces it for that address. Run the probe to find out.

#### Boundary conditions

- **No credential:** the provider treats the caller as anonymous. If the rules permit anonymous reading, the request can still succeed.
- **Things that do not exist yet:** for a "create" action, the resource is the thing to be created or the collection that will hold it, depending on the provider's definition.
- **More than one target:** copying a file involves reading a source and writing a destination. Write one row for each action-resource pair.
- **Context reliability:** the provider observes some values itself, such as arrival time and source address. Others, such as the tool name, are claims made by the sender.
- **Other doors:** logging in to a database with the database's own password is checked by the database. This four-slot model describes requests to the cloud provider API.

---

### Contrasting Cases

| Case | What stays the same | What differs | Lesson |
| --- | --- | --- | --- |
| **A.** Two jobs on one runner use different tokens | Machine, tool | **Principal** | One machine can act as two identities |
| **B.** A stolen pipeline token is used from the thief's laptop | **Principal** | Source address, possibly time | A bearer credential carries the identity with it |
| **C.** Dana reads one file through the console, then through a script | Principal, action, resource | Tool-related context | A different tool does not create a different operation |
| **D.** Dana reads `dev.csv`, then `payroll.csv` | Principal, action | **Resource** | These are two separate permission questions |
| **Non-example.** A process in a container runs `cat /etc/hostname` | (no cloud request) | It makes system calls to the kernel | There is no cloud principal or action to evaluate |

In case B, the record still names the pipeline's principal. It does not name the thief. An unusual source address is a clue, but the identity slot alone cannot reveal who is holding the token.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Name the four slots. Then explain why changing from the console to a script does not, by itself, change what the principal is allowed to do.

> [!check]- Answer & Why  
> Principal, action, resource, request context. Both programs send requests to the same provider API, where permission is judged on those requests. With the same identity, operation, and target, only circumstances such as tool name may differ. A rule could examine context, but the permission does not belong to the program.

> [!question] 2. Discrimination  
> Which of these is a permission-checked request to the **cloud provider API**?
>
> - (a) Root inside a container reads a file in the container's own root filesystem.
> - (b) Code in a pod asks the metadata endpoint for the node's credential.
> - (c) The same code uses that credential to list the account's storage collections.
> - (d) A developer deletes a pod with `kubectl`, the cluster's command-line tool.

> [!check]- Answer & Why  
> **Only (c).** Its principal is the node's cloud identity.
>
> - (a) is handled by the kernel through system calls. Being UID 0 does not by itself give a cloud identity.
> - (b) is how the code **obtains** a credential. It is a crucial step in the attack path, but it is not yet an operation on a cloud resource.
> - (d) goes to the cluster API server and is checked there, for example by RBAC. A provider hosting the cluster does not turn the two APIs into one.

> [!question] 3. Novel transfer  
> A team builds this image, passing the `report-reader` identity's token as `REPORT_TOKEN`:
>
> 
>
```dockerfile
FROM registry.example.test/base/python@sha256:<digest>
ARG REPORT_TOKEN
ENV CLOUD_ACCESS_TOKEN=$REPORT_TOKEN
COPY export.py /app/export.py
USER 10001
CMD ["python", "/app/export.py"]
```
>
> Lee, who has a separate cloud identity, pulls the image and reads the token from it. From a home laptop (public address `198.51.100.77`), Lee uses that token to download `export.csv` from the `customers` collection, and the request succeeds. Write the four slots. Does `USER 10001` help?

> [!check]- Answer & Why
>
> - **Principal:** `svc://acct-1001/report-reader`, not Lee's own identity and not the laptop.
> - **Action:** `storage:ReadObject`.
> - **Resource:** `res://acct-1001/storage/customers/export.csv`.
> - **Context:** source address `198.51.100.77`, the request time, and connection and tool details.
>
> `ENV` stored the token in the image's configuration, so anyone able to pull the image could read it. `USER 10001` sets which user the container's process runs as. It neither hides the stored value nor limits what the token's principal may request. A build-time secret mount avoids storing the secret in the image, provided the build does not copy it into a layer or setting. The exposed token should also be revoked (made unusable).

> [!question] 4. Spiral link: identity and RBAC  
> The service account `analytics/report-sa` asks the cluster API server to read the Secret named `db-pass` in namespace `analytics`. Map this onto principal, action, and resource. What kind of information in a cloud request context do RBAC rules not test?

> [!check]- Answer & Why
>
> - **Principal:** the service account identity `analytics/report-sa`, established by authenticating its token.
> - **Action:** the verb `get`.
> - **Resource:** the Secret `db-pass` in cluster namespace `analytics`.
>
> RBAC rules do not test circumstances such as source address or time of day. They grant verbs on resources to subjects through bindings. The request shape transfers from cloud to cluster, but the rulebooks and what they can examine differ. This also continues the earlier distinction: a **credential** supports authentication, authentication establishes **identity**, and **permission** concerns what that identity may do.

---

### Retention Anchors

**Primitives**

- **Cloud provider API:** the network service that receives operations on cloud resources.
- **Principal:** the identity held responsible for a request.
- **Action and resource:** which operation, on which specific thing.
- **Request context:** the circumstances of this particular request.

**Causal edges**

- Click, command, or script → one or more API requests.
- Presented credential → authentication → principal.
- (Principal, action, resource, context) plus permission rules → decision.
- Credential copied elsewhere and still valid → same principal from a new place.
- Pod reaches an unblocked metadata endpoint → may obtain the node's credential → requests as the node's identity.

**Refuted**

- ✗ "Removing a button or tool removes the permission." ✓ Check what the API will accept.
- ✗ "The calling machine is the principal." ✓ Check which credential was presented.

**One habit:** for every cloud operation in a bundle, write *who, what operation, on what, under which circumstances*. The next unit writes a permission rule to match those values.
