## Cloud Identity and Access

### Advance Organizer

**Where this fits.** The last unit gave you the building blocks: networks, virtual machines, managed services and object storage. This unit adds the guard at the door of each one. The next unit writes all of it down as Terraform code.

**Refreshers.**

- **Cloud building blocks:** object storage keeps files ("objects") in named containers called **buckets**, and you reach it by sending HTTP requests to the provider.
- **Configuration and permissions:** inside Kubernetes, a ServiceAccount is a pod's identity, RBAC says what that identity may do, and Secrets hold sensitive values.

**The problem.** You run a model server. Two programs need the same bucket, `acme-ml`:

| Program | What it is | What it needs |
| --- | --- | --- |
| **Deployment pipeline** | An automated job that builds and ships your software whenever code changes | **Upload** new model files to `models/chatbot/` |
| **Model-server pod** | The running service that answers users | **Download** those files |

The same bucket also holds `backups/customers.csv`, which neither program should ever touch.

A program cannot type a password. So what should it carry to prove who it is, and how do you limit what it can do?

**Defaults used here.** Examples use Amazon Web Services (AWS), its Kubernetes service (EKS) and GitHub Actions as the pipeline. Other clouds follow the same ideas with different names.

---

### Entry Prediction

> [!question] Commit before reading on  
> A pod can resolve the storage service's DNS name, open a TCP connection to it and complete the TLS handshake. No network rule blocks it. The bucket is private. The pod has **no cloud credentials**: none of its own, and none it can borrow from the machine it runs on.
>
> The pod sends `GET /models/chatbot/v7/model.bin`. What happens?
>
> - (a) The file downloads, because the pod got through the network
> - (b) The connection times out
> - (c) The service answers with an HTTP error refusing the request
>
> Write down your choice and one sentence of reasoning.

> [!check]- Answer & Why  
> **(c).** The service answers `403 Forbidden`, with the error code `AccessDenied`.
>
> The network's job ended when your request **arrived**. The storage service then asks a separate question: *who sent this, and may they do it?* An HTTP status code coming back is itself proof that the network worked. A network block usually shows up as a timeout or a refused connection, with no HTTP status at all.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete picture

Think of an office building with a public street entrance.

- Walking into the lobby is **network reachability**.
- The badge that says who you are is your **identity**.
- The list of doors that badge opens is your **permissions**.

A visitor's badge that stops working at 6 pm is a **short-lived credential**. A metal master key copied years ago is a **long-lived key**: it works for whoever holds it, until someone changes the locks.

#### Step 2: The vocabulary

**IAM** (Identity and Access Management) is the part of a cloud that decides who may do what.

| Term | Plain meaning | In our example |
| --- | --- | --- |
| **Principal** | Whoever is making a request: a person or a program | The model-server pod |
| **Role** (AWS sense) | An identity with no permanent password, which trusted principals can temporarily "put on" | `model-reader` |
| **Policy** | A document listing what is allowed or denied | "may download from `models/chatbot/`" |
| **Action** | One kind of operation | `s3:GetObject` (S3 is AWS object storage) |
| **Resource** | The thing acted on | `arn:aws:s3:::acme-ml/models/chatbot/*` |

An **ARN** (Amazon Resource Name) is the full, unique name of a thing in AWS. A trailing `*` means "anything that starts like this".

A role carries **two** kinds of policy, and mixing them up is a common beginner error:

- **Trust policy:** *who may put this role on?*
- **Permissions policy:** *once wearing it, what may they do?*

#### Step 3: Worked example, the pod reads a model

**Goal:** the pod downloads `models/chatbot/v7/model.bin` with no stored key.

**1. Write what the role may do.** This is the permissions policy, written in JSON (a text format of nested lists and dictionaries).

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::acme-ml/models/chatbot/*"
  }]
}
```

*Why:* the pod only downloads, so it gets one action on one folder-like name prefix. `customers.csv` is under `backups/`, so nothing here covers it.

**2. Write who may wear the role.** This is the trust policy.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "pods.eks.amazonaws.com" },
    "Action": ["sts:AssumeRole", "sts:TagSession"]
  }]
}
```

*Why:* this lets AWS's pod identity service hand out the role. `sts` is the Security Token Service, which issues temporary credentials. `TagSession` lets it label each session with details such as the pod's namespace.

**3. Give the pod a Kubernetes identity.**

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: model-server
  namespace: prod
```

In the Deployment's pod template, set `serviceAccountName: model-server`.

*Why:* the cloud needs a name to distinguish this pod from every other pod.

**4. Link the two identities.**

```bash
aws eks create-pod-identity-association \
  --cluster-name prod-cluster --namespace prod \
  --service-account model-server \
  --role-arn arn:aws:iam::111122223333:role/model-reader
```

*Why:* Kubernetes and AWS keep separate identity systems. This line says "ServiceAccount `prod/model-server` in this cluster may use role `model-reader`".

**5. Restart the pods.** The credential settings are added when a pod is **created**, so pods that already exist do not get them.

This feature is called **EKS Pod Identity**. It also needs its agent installed on the nodes and a recent enough AWS library in your application.

#### Step 4: What happens at run time

A **token** here is a small text file stating "I am ServiceAccount X". It carries a **digital signature**, a tamper-evident seal that others can check but cannot forge. An **SDK** is the cloud provider's code library that your app calls.

```mermaid
sequenceDiagram
    participant K as Kubernetes
    participant P as Pod app and SDK
    participant A as Identity agent on node
    participant C as AWS credential service
    participant S as Object storage
    K->>P: Mount a signed token file
    P->>A: Ask for credentials, show token
    A->>C: Pass the token on
    C->>C: Check signature and association
    C-->>A: Temporary credentials for model-reader
    A-->>P: Credentials with an expiry time
    P->>S: Signed GET for model.bin
    S->>S: Check signature, then policies
    S-->>P: 200 with the file, or 403
```

Three details make this work:

- The token file is replaced automatically. In AWS's design, each one is requested with a 24-hour lifetime. [aws.amazon.com](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-how-it-works.md)
- The exchange is handled for you: an agent running on the node fetches the temporary credentials from AWS. [docs.amazonaws.cn](https://docs.amazonaws.cn/en_us/eks/latest/userguide/pod-id-how-it-works.md)
- The SDK fetches fresh credentials before the old ones expire. Your code contains **no key** and no renewal logic.

This is **short-lived workload identity**. A *workload* is any running program, and it proves what it is using something the platform issued moments ago.

#### Step 5: The abstract rule

> **Prove who you are → receive temporary credentials → every request is checked against policy.**

For a single AWS account, simplified:

$$
\text{allowed} = \text{identity verified} \;\land\; \text{some Allow matches} \;\land\; \lnot(\text{any Deny matches})
$$

Read $\land$ as "and" and $\lnot$ as "not". Two consequences follow:

- **Default deny:** if no statement mentions the request, it is refused.
- **Explicit deny wins:** one matching `Deny` beats any number of `Allow` statements.

You can run a toy version of this rule on your own machine. No cloud account is needed.

```python
from fnmatch import fnmatchcase   # matches names against * patterns

def decide(policy, action, target):
    allowed = False
    for rule in policy:
        if fnmatchcase(action, rule["Action"]) and fnmatchcase(target, rule["Resource"]):
            if rule["Effect"] == "Deny":
                return "DENY (explicit)"
            allowed = True
    return "ALLOW" if allowed else "DENY (default)"

reader = [{"Effect": "Allow", "Action": "s3:GetObject",
           "Resource": "acme-ml/models/chatbot/*"}]

print(decide(reader, "s3:GetObject", "acme-ml/models/chatbot/v7/model.bin"))  # ALLOW
print(decide(reader, "s3:PutObject", "acme-ml/models/chatbot/v7/model.bin"))  # DENY (default)
print(decide(reader, "s3:GetObject", "acme-ml/backups/customers.csv"))        # DENY (default)
```

Try adding a `Deny` rule for `*/v7/*` and predict the first line's new result before you run it.

---

### Faded Example: the pipeline uploads a model

The pipeline runs on GitHub's machines, outside your cluster. The shape is the same, but GitHub issues the signed token. The standard it follows is **OIDC** (OpenID Connect), a common format for "here is a signed statement of who I am".

The token contains **claims**, which are labelled facts. Two matter here:

- `aud` (audience): who the token is meant for.
- `sub` (subject): which repository and branch the job came from.

Your AWS account is first told, once, to accept tokens signed by GitHub. Then you complete the three pieces below.

> [!question] Fill blanks ① to ⑤  
> **Trust policy** for role `model-publisher`:
>
> 
>
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws:iam::111122223333:oidc-provider/token.actions.githubusercontent.com" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": { "StringEquals": {
      "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
      "token.actions.githubusercontent.com:sub": "①"
    }}
  }]
}
```
>
> Only the `main` branch of repository `acme/shop` may use this role. The owner's ID number is 111 and the repository's is 222. This repository was created in August 2026.
>
> **Permissions policy:**
>
> 
>
```json
{ "Effect": "Allow", "Action": "②", "Resource": "③" }
```
>
> **Workflow file:**
>
> 
>
```yaml
permissions:
  id-token: ④        # may this job request a signed token?
  contents: read
jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<pinned-commit>
      - uses: aws-actions/configure-aws-credentials@<pinned-commit>
        with:
          role-to-assume: ⑤
          aws-region: ap-southeast-1
      - run: aws s3 cp model.bin s3://acme-ml/models/chatbot/v8/model.bin
```

> [!check]- Answer & Why  
> **①** `repo:acme@111/shop@222:ref:refs/heads/main`. This condition is what stops **other people's** GitHub jobs from taking your role. GitHub signs tokens for everyone, so a valid signature alone proves only "this is some GitHub job".
>
> **②** `s3:PutObject`. The pipeline uploads and does not need to download or delete.
>
> **③** `arn:aws:s3:::acme-ml/models/chatbot/*`. Same prefix as the reader, with a different verb.
>
> **④** `write`. Without it, the job cannot obtain the token at all.
>
> **⑤** `arn:aws:iam::111122223333:role/model-publisher`. A role's name is not a secret. Knowing it is useless without a token that satisfies the trust policy.

**A version trap to check.** The text GitHub puts in `sub` depends on the repository. Repositories newer than July 15, 2026 get owner and repository ID numbers in it by default, while older ones keep the name-only form (`repo:acme/shop:ref:refs/heads/main`) unless they opt in. Renaming or transferring a repository after that date also switches it. A job that declares a GitHub `environment` gets a different ending too. Check what your repository actually sends before writing the condition. [docs.github.com](https://docs.github.com/actions/reference/openid-connect-reference)

---

### First-Principles Mechanism & Misconceptions

#### Why short-lived beats long-lived

A long-lived access key is a pair of strings that stays valid until a person disables it. Whoever **holds** it **is** that identity, from anywhere the service accepts requests.

Two numbers describe the damage from a leak:

- **Time:** how long the stolen credential keeps working.
- **Scope:** what it can do while it works.

The **blast radius** (total possible damage) grows with both. Temporary credentials shrink time. **Least-privilege scoping** shrinks scope: grant only the needed **actions**, on only the needed **resources**, to only the intended **principal**, under the needed **conditions**. You need both.

#### Misconception 1: "If it can reach the service, it can use it"

> [!question] Predict  
> You tighten a pod's egress rules so it can reach only the storage service. A teammate says, "Now it can only read our model files." Is that right?

> [!check]- Answer & Why  
> **Refute:** No. An egress rule works on addresses and ports. It cannot express "read, but not delete" or "`models/`, but not `backups/`", because those are contents of the request, which is also encrypted by TLS. The same network path carries a download and a delete.
>
> **Repair:** Network rules decide **where packets may go**. IAM decides **which operations an identity may perform**. A request must pass both, and passing one says nothing about the other.

#### Misconception 2: "Put the key in an environment variable or Secret. That is the proper way"

> [!question] Predict  
> A key is stored in a Kubernetes Secret, not in the image, and injected as an environment variable. Name two ways it can still leak or keep working after a leak.

> [!check]- Answer & Why  
> **Refute:** Any two of these:
>
> - It can be read from `/proc/<pid>/environ` by the same user or by root.
> - A crash report or debug line that prints the environment copies it into logs.
> - Anyone whose RBAC permits reading Secrets in that namespace can copy it.
> - The copy works outside your cluster and stays valid until someone rotates it.
>
> **Repair:** A Secret controls **where you keep** a value. It does not make the value expire. For cloud access, prefer having **no stored key**: use workload identity. Secrets still matter for credentials that have no identity-based alternative, such as some third-party API keys.

#### Boundary conditions: where the simple model breaks

| Situation | What changes |
| --- | --- |
| **Policy attached to the bucket** | The bucket can carry its own policy, which can also allow or deny. Check both places. |
| **Multiple accounts or company-wide limits** | Cross-account access needs permission on both sides. Organization-level guardrails can block what your role allows. |
| **Stolen temporary credentials** | They still work until they expire. Short-lived limits the damage but does not prevent theft. |
| **The node has its own role** | A virtual machine can fetch its role's credentials from a local **metadata service** (a special address answering questions about the machine). A pod with no identity of its own may borrow them unless that path is locked down. Here, reachability hands out an **identity**, and IAM then honours it. |
| **A leftover key in the pod** | The SDK uses access keys found in environment variables **before** Pod Identity. The old key silently wins until you remove it. |

To find out which identity a program is really using, run this where the program runs (it needs the AWS command-line tool):

```bash
aws sts get-caller-identity
```

For our pod, the answer should name the `model-reader` role. A user name or the node's role means the wiring is wrong.

---

### Contrasting Cases

| Case | Lifetime | Scope | Who can get it | Verdict |
| --- | --- | --- | --- | --- |
| **A.** Pod Identity role, `GetObject` on `models/chatbot/*` | Temporary | Narrow | One ServiceAccount | ✅ Good |
| **B.** VM with an attached role, `PutObject` on `logs/app1/*` | Temporary | Narrow | Programs on that VM | ✅ Good if the VM runs only that app |
| **C.** Pod Identity role, `s3:*` on `*` | Temporary | Very wide | One ServiceAccount | ❌ A hijacked pod can delete the backups |
| **D.** Pipeline trust condition matching `repo:acme*` | Temporary | Narrow | Any repository of any owner whose name starts with `acme` | ❌ Strangers may qualify |
| **E.** Administrator's access key in a Secret | Long-lived | Very wide | Anyone with a copy | ❌ Non-example on every count |

Cases C and D show that "we use temporary credentials" is not enough. Check all three columns.

**Same ideas, different names.** The word "role" does not mean the same thing everywhere.

| Idea | AWS | Google Cloud | Azure |
| --- | --- | --- | --- |
| Identity a program acts as | IAM role | Service account | Managed identity |
| Named bundle of permissions | Policy | Role | Role definition |
| Pod-to-cloud link | EKS Pod Identity (or the older IRSA) | Workload Identity Federation for GKE | Microsoft Entra Workload ID |

A Kubernetes RBAC `Role` is a fourth, separate thing: it governs calls to the **Kubernetes API server** only.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening the key.

> [!question] 1. Mechanism recall  
> List, in order, what happens between "a new pod starts with ServiceAccount `model-server`" and "the bytes of the model arrive". Name what is checked, and where.

> [!check]- Answer & Why
>
> 1. A signed ServiceAccount token is mounted into the pod, along with settings telling the SDK where the agent is.
> 2. The SDK asks the node's identity agent for credentials and presents the token.
> 3. AWS checks the token and the association for this cluster, namespace and ServiceAccount.
> 4. Temporary credentials for `model-reader` come back.
> 5. The SDK signs the download request.
> 6. The storage service verifies who signed it, then evaluates the policies for this action and resource.
> 7. It returns the file, or a refusal.
>
> There are two separate checks: one to **obtain** the identity (step 3) and one to **use** it (step 6).

> [!question] 2. Discrimination  
> Which layer do you investigate first in each case?
>
> - **X:** The download hangs, then fails with a connection timeout.
> - **Y:** An immediate `403 AccessDenied`, and `get-caller-identity` shows the node's role.
> - **Z:** You created the association ten minutes ago. The pod has been running for three days and still has no identity of its own.

> [!check]- Answer & Why
>
> - **X: network.** No HTTP answer arrived, so look at DNS, routes and egress rules. (A blocked path to the credential agent can also cause a timeout, so read which address failed.)
> - **Y: identity wiring.** The pod borrowed the node's identity. Check the ServiceAccount name, namespace, association and agent. Widening the node's permissions would "fix" the error by giving every pod on that node more power.
> - **Z: pod lifecycle.** The settings are added at pod creation. Restart the Deployment's pods.

> [!question] 3. Novel transfer  
> A thumbnail service runs as a Deployment. It downloads photos from `acme-photos/uploads/` and writes small copies to `acme-photos/thumbs/`. It never lists or deletes. Write its permissions policy statements, and say what else it needs to get this identity.

> [!check]- Answer & Why
>
> 
>
```json
[
  { "Effect": "Allow", "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::acme-photos/uploads/*" },
  { "Effect": "Allow", "Action": "s3:PutObject",
    "Resource": "arn:aws:s3:::acme-photos/thumbs/*" }
]
```
>
> It also needs its own role with the pod identity trust policy, its own ServiceAccount, an association linking them, and pods created after the association.
>
> **Why two statements:** one statement listing both actions on both prefixes would also let it overwrite original photos in `uploads/`. **Why its own role:** sharing `model-reader` would mix unrelated permissions.

> [!question] 4. Spiral link: kernel limits and cloud limits  
> A container runs as non-root, drops all Linux capabilities and uses a seccomp filter. Its cloud role allows `s3:*` on everything. An attacker takes control of the application. Can they delete the backups? Would removing all of its Kubernetes RBAC permissions change that?

> [!check]- Answer & Why  
> **Yes, they can, and removing RBAC permissions would not change it** (assuming the network path is open and nothing else in AWS denies the delete).
>
> Deleting an object is just an HTTPS request. It needs ordinary networking system calls that the app already uses, and no special capability. Capabilities and seccomp limit what a process can ask of the **kernel**. RBAC limits what it can ask of the **Kubernetes API**. IAM limits what it can ask of the **cloud API**.
>
> The habit is the same at all three layers (grant the minimum), but each layer must be scoped separately. The fix here is in the IAM policy.

---

### Retention Anchors

**Primitives**

- **Principal:** who is asking.
- **Role:** a temporary identity (AWS sense).
- **Trust policy:** who may wear the role.
- **Permissions policy:** what the wearer may do.

**Causal edges**

- Platform-issued signed token → exchanged for temporary credentials → signs each request → checked against policy.
- No matching Allow → refused. Any matching Deny → refused.
- Shorter lifetime → smaller window for abuse. Narrower scope → less damage inside that window.

**Refuted**

- ~~"Reachable means permitted."~~ Network and IAM are separate checks.
- ~~"Keys in environment variables are the proper way."~~ Workloads should borrow an identity rather than keep a key.
- ~~"Temporary means safe."~~ Scope and trust conditions still matter.

**One-line design recipe:** name the workload, prove it with a platform-issued token, give it one role, and allow only the verbs and paths it uses.
