## Shared State, Locking, and Secrets

**[Unverified] Label for the whole unit: a few parts are not verified, and they are tagged where they appear.** Results described as *observed* come from my runs with Terraform 1.17.2 against a local imitation of Amazon's storage service (an *emulator* called moto), not against real AWS.

### Advance Organizer

**Where you are.** In the last unit, one person ran Terraform and read its plan. Now a second person joins.

**What you need first.** If either refresher feels unfamiliar, revisit that unit before continuing.

- **State and plans (ch05.it04):** *state* is Terraform's record that says "this block in my code is that real object". A *plan* compares your code, that record, and the real objects.
- **Identity and access (ch05.it02):** a *principal* (a person or program) may do only what its *policies* allow.

**The problem.** Alice and Bob manage the same servers. They need one shared record, they must not write it at the same moment, and the record may contain passwords.

**New ideas, in order:**

| Term | Plain meaning |
| --- | --- |
| **Backend** | Where Terraform keeps state, and how it reads and writes it |
| **Remote backend** | A backend on a shared service instead of one laptop's disk |
| **State lock** | An "in use" marker that lets only one run at a time work on the state |
| **Sensitive data in state** | Secrets that end up written inside the record |

**Default assumed throughout:** two operators, with state kept in Amazon S3 (object storage).

> [!question] Entry Prediction  
> Alice and Bob share one state file in object storage, with **no lock**. It already records one object, `network`. Alice adds `alice_server` to her copy of the code. Bob adds `bob_server` to his. Each creation takes 5 seconds. Alice runs `terraform apply`, and Bob runs it 2 seconds later.
>
> Write down: (1) Who gets an error? (2) How many new servers exist? (3) What does state list afterwards?

> [!check]- Answer & Why  
> **Observed:** (1) nobody, both runs report success. (2) Two. (3) Only `network` and `bob_server`.
>
> Alice's server exists, but Terraform has no record of it. Each run started from the old record, then saved its own version of the whole thing. Bob saved last, so his version replaced Alice's.

### Concrete-to-Abstract Model

#### The grounded case: run it in your lab VM

The lab uses `terraform_data`, a built-in resource that creates nothing in any cloud. A `provisioner "local-exec"` block tells Terraform to run a shell command when the resource is created. Our "cloud" is a text file: one line per server that exists.

Put this in `main.tf`:

```hcl
terraform {
  backend "s3" {
    bucket = "team-state"            # the storage container
    key    = "web/terraform.tfstate" # the object's name inside it
    region = "us-east-1"

    # Lab only: talk to the local emulator
    endpoints                   = { s3 = "http://127.0.0.1:5000" }
    use_path_style              = true
    skip_credentials_validation = true
    skip_metadata_api_check     = true
    skip_requesting_account_id  = true
  }
}

resource "terraform_data" "network" {}
```

Start the emulator, create the bucket, and give each operator a folder:

```bash
pip install 'moto[server]'
export AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test   # fake lab keys
moto_server -p 5000 > moto.log 2>&1 &
python3 -c "import boto3; boto3.client('s3', endpoint_url='http://127.0.0.1:5000', region_name='us-east-1').create_bucket(Bucket='team-state')"
mkdir alice bob
cp main.tf alice/ ; cp main.tf bob/
(cd alice && terraform init && terraform apply -auto-approve)   # records "network"
(cd bob && terraform init)
```

`-auto-approve` skips the "yes" prompt. Use it here only so two runs can overlap.

Append this to `alice/main.tf`. Do the same in `bob/main.tf`, replacing both occurrences of `alice` with `bob`:

```hcl
resource "terraform_data" "alice_server" {
  provisioner "local-exec" {
    command = "sleep 5; echo alice-server >> ../cloud.txt"
  }
}
```

Now collide them:

```bash
(cd alice && terraform apply -auto-approve) &
sleep 2
(cd bob && terraform apply -auto-approve)
wait
cat cloud.txt
(cd alice && terraform state list && terraform plan)
```

#### What happened

Both printed `Apply complete! Resources: 1 added`. `cloud.txt` held two lines. State listed only `network` and `bob_server`.

Alice's next plan then proposed **1 to add, 1 to destroy**: build `alice_server` again, and destroy `bob_server` because it is not in her code.

State carries a `serial`, a version counter. It went from 1 to **2**, not 3, even though there were two successful runs.

[Inference] The order of events below is reconstructed from those results.

```mermaid
sequenceDiagram
    participant A as Alice
    participant S as Shared state
    participant B as Bob
    A->>S: read version 1 (network)
    B->>S: read version 1 (network)
    Note over A,B: both create their server
    A->>S: write version 2 (network + alice_server)
    B->>S: write version 2 (network + bob_server)
    Note over S: alice_server record is gone, the server is not
```

This is a **lost update**: two writers start from the same version, and the later write erases the earlier one. Sharing the file did not coordinate anyone.

#### Add the lock

Add one line inside `backend "s3"` in both files, then run `terraform init -reconfigure` in both folders (`-reconfigure` means "the backend settings changed, load them again"):

```hcl
use_lockfile = true
```

Before working, Terraform now tries to create a second object, `terraform.tfstate.tflock`, using a *conditional write*: "save this only if no object with this name exists". The storage service lets one run succeed. In the lab, Bob's run stopped with this (trimmed):

```text
Error: Error acquiring the state lock
... StatusCode: 412 ... api error PreconditionFailed
Lock Info:
  ID:        a0b423d8-f63b-f191-13e2-e66ad2331e9e
  Path:      team-state/web/terraform.tfstate
  Operation: OperationTypeApply
  Who:       root@vm
```

HTTP 412 means "your condition was not met". Bob changed nothing.

```mermaid
sequenceDiagram
    participant A as Alice
    participant S as Storage
    participant B as Bob
    A->>S: create lock only if absent
    S-->>A: success
    B->>S: create lock only if absent
    S-->>B: 412 refused
    A->>S: read state, write new state
    A->>S: delete lock
```

Two facts to hold on to. Locking in the S3 backend is opt-in, so a remote backend alone does not give it to you. An older method that used a database table (DynamoDB) is deprecated and due for removal, and the lock-file method is generally available from Terraform 1.11. [developer.hashicorp.com](https://developer.hashicorp.com/Terraform/language/settings/backends/s3)[aws.amazon.com](https://docs.aws.amazon.com/prescriptive-guidance/latest/terraform-aws-provider-best-practices/backend.html)

#### The invariants

1. **One shared record.** Everyone reads and writes the same state.
2. **One run at a time.** Read, change, and write happen while holding the lock.
3. **Read access to state is read access to every secret stored in it.**

> [!question] Checkpoint  
> Alice and Bob each keep state only on their own laptop, and both apply the same code. Each laptop's file has its own lock. What happens?

> [!check]- Answer & Why  
> [Inference] You get two sets of servers. Each state is empty from the other person's point of view, so each plan says "create". A lock only coordinates runs that compete for the **same** state. Here there is no shared record (invariant 1), so there is nothing to compete for.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: design storage for two operators

| Step | Decision | Why |
| --- | --- | --- |
| 1 | One S3 object holds the state | Both operators see the same record |
| 2 | `use_lockfile = true` | Stops the lost update |
| 3 | Turn on bucket **versioning** (old copies are kept) | An overwritten state can be recovered |
| 4 | `encrypt = true` | The stored object is encrypted on the service's disks |
| 5 | Grant access only to Alice's and Bob's identities | Reading state means reading its secrets |
| 6 | Keep state files and saved plans out of Git | Both can contain secrets [encore](https://encore.dev/articles/terraform-s3-backend) |

The backend block for real AWS:

```hcl
terraform {
  required_version = ">= 1.11"   # refuse versions too old for this lock
  backend "s3" {
    bucket       = "team-state"
    key          = "web/terraform.tfstate"
    region       = "us-east-1"
    use_lockfile = true
    encrypt      = true
  }
}
```

If state already sits on a laptop, `terraform init -migrate-state` moves it to the new backend.

For step 5, AWS guidance lists these permissions: [aws.amazon.com](https://docs.aws.amazon.com/pdfs/prescriptive-guidance/latest/terraform-aws-provider-best-practices/terraform-aws-provider-best-practices.pdf)

| Action | On | Purpose |
| --- | --- | --- |
| `s3:ListBucket` | the bucket, narrowed to these names | Find the objects |
| `s3:GetObject`, `s3:PutObject` | the state object | Read and write state |
| `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject` | the `.tflock` object | Take and release the lock |

[Unverified] I did not test a policy built from this table against real AWS.

#### Faded step 1: waiting for the lock

> [!question] Predict Bob's plan  
> Locking is now on. Alice is applying her `alice_server` change. Bob runs `terraform plan -lock-timeout=60s`, which means "wait up to 60 seconds for the lock". His code does **not** contain Alice's block. Complete the sentence: "After the wait, Bob's plan will ______."

> [!check]- Answer & Why  
> **Observed:** "...destroy `alice_server` and create `bob_server`."
>
> The lock worked: Bob read the newest state. That state lists `alice_server`, and his code does not, so Terraform concludes it should be removed.
>
> **The lock orders the runs. It does not merge people's code.** Before planning, Bob needs Alice's code change, and he must read every destroy line.

#### Faded step 2: the run that died

Alice's Terraform process is killed with `SIGKILL` in the middle of an apply. It never releases the lock.

> [!question] Fill in the three blanks
>
> 1. Before touching the lock, confirm that ______.
> 2. Release it with `terraform ______ <lock ID>`.
> 3. Before applying anything, compare ______ with ______.

> [!check]- Answer & Why
>
> 1. **Nobody's run is still using it.** Unlocking while someone else holds the lock can produce multiple writers.
> 2. **`force-unlock`**, with the ID printed in the error.
> 3. **The objects that really exist** with **`terraform state list`**.  
>    [developer.hashicorp.com](https://developer.hashicorp.com/terraform/language/state/locking)  
>    **Observed in the lab:** the shell command Terraform had started outlived it (a child process can outlive its parent) and still "created" the server. State did not list it. After `force-unlock`, Bob's plan said nothing about that orphan.
>
> `force-unlock` removes the marker. It does not repair the record.

#### Misconception 1: "Marking a value sensitive keeps it out of state"

`sensitive(...)` is a Terraform function that tags a value as one to hide on screen. Test it in a new folder. The password is typed into the code **only** for this experiment, with a fake value.

```hcl
resource "terraform_data" "db" {
  input = sensitive("demo-password-123")
}
```

```bash
terraform init
terraform plan -out=tfplan     # save the plan to a file
terraform apply tfplan
terraform show                 # print state in readable form
grep demo-password-123 terraform.tfstate
ls -l terraform.tfstate
```

The resource has a field named `output` that receives a copy of `input`.

| Where you look | Observed |
| --- | --- |
| Plan on screen | `input = (sensitive value)` |
| `terraform show` | `input` hidden, but `output = "demo-password-123"` |
| `terraform.tfstate` | Password in **plain text** |
| Saved plan `tfplan` | Password inside |
| File permissions | `-rw-r--r--`: the "others" group of users can read it |

**Repair:** `sensitive` changes what is *displayed*, not what is *stored*. Anyone who can access state data can access those values. Here even the screen masking did not follow the value into the copied field. [developer.hashicorp.com](https://developer.hashicorp.com/terraform/docs/configuration/variables)

`encrypt = true` does not change this answer. It protects the storage disks. A principal allowed to read the object still receives readable content.

**Keeping a secret out altogether:**

- Some resources offer a **write-only argument**: the provider receives the value, and Terraform stores it in neither state nor plan files. An example is `password_wo` on the AWS database resource. These names depend on the provider, and I did not run one. [developer.hashicorp.com](https://developer.hashicorp.com/terraform/language/manage-sensitive-data/ephemeral?product_intent=terraform)
- [Inference] A common alternative is to give Terraform only the secret's *name* in a secret-storing service, and let the application fetch the value with its own short-lived identity. This reuses your least-privilege work from ch04.it07 and ch05.it02.

#### Misconception 2: "A shared Git repository is a safe way to collaborate on state"

**Git** keeps every saved version (*commit*) of files, and lets people exchange those commits (*push* and *pull*).

| Need | Git | Remote backend with lock |
| --- | --- | --- |
| Stop two applies at once | No. Git is not consulted when `apply` starts | Yes |
| Everyone reads the latest state | Only after someone commits, pushes, and you pull | Read from the shared object at run time |
| Remove a leaked secret | Deleting the file leaves it in history | Access is controlled on the storage, though old versions still need care |

**Observed:** I committed a state file, then removed it with `git rm` and committed again. The folder was clean, yet `git show HEAD~1:terraform.tfstate` still printed the password.

A conflict Git reports at push time arrives **after** the servers were already changed. HashiCorp's guidance is to treat state as sensitive and keep it out of Git. [developer.hashicorp.com](https://developer.hashicorp.com/terraform/language/manage-sensitive-data)

If a secret has been committed and shared, **change the secret**. Deleting the file does not take back copies.

### Exit Check (Production & Transfer)

Answer on paper before opening anything.

> [!question] 1. Explain the cause  
> Without looking back, explain (a) why a shared remote state without a lock loses records, and (b) why adding the lock still does not stop Bob from destroying Alice's server.

> [!check]- Answer & Why  
> (a) Two runs read the same old version, each builds a new version from it, and the last write replaces the other. The real objects from the erased record still exist.
>
> (b) The lock controls **when** runs touch state. A plan is still built from **that operator's code**. Out-of-date code plus up-to-date state reads as "remove this".

> [!question] 2. Review a design you have not seen  
> Chen and Dana propose the following:
>
> - State in a private S3 bucket with `encrypt = true`, and no other backend options.
> - The database password marked `sensitive`.
> - A role that can read the whole bucket, held by ten people, including two interns.
> - An automated pipeline that saves every plan file where the whole company can download it.
>
> List what breaks, say **who can read the password**, and redesign it.

> [!check]- Answer & Why  
> **What breaks**
>
> - No `use_lockfile`: overlapping runs can lose records, leaving duplicate or unmanaged objects. "Private" and "encrypted" do nothing for timing.
> - `sensitive` hides screen text only.
>
> **Who can read the password**
>
> - All ten role holders, interns included, because they can read the state object.
> - Anyone in the company, because saved plan files can carry the value.
> - [Inference] Also administrators who can grant themselves access, and any program running under one of those identities.
>
> **Redesign**
>
> - Turn on `use_lockfile` and bucket versioning.
> - Limit state access to the identities that must run Terraform.
> - Restrict or stop publishing plan files.
> - Keep the password out of state with a write-only argument or a secret reference.
> - Change the password, since it has already been exposed.
>
> [Inference] Even then, anyone who can read this state can read whatever secrets remain in it, so "may run plan" should be treated as a trusted permission.

> [!question] 3. Transfer: a failure at 5 p.m.  
> Dana gets `Error acquiring the state lock`. `Who:` shows Chen's laptop, and the lock was created 3 minutes ago. Chen is not answering. Dana's change is urgent. What should she do, and what should she avoid?

> [!check]- Answer & Why  
> Treat the lock as **live**. Find Chen or confirm the run has ended, or wait with `-lock-timeout`.
>
> Avoid `force-unlock` on a guess, and avoid `-lock=false`, which skips the protection. Either can create two writers. A 3-minute-old lock is no evidence of a dead run, since real applies can take longer than that.
>
> If the run is confirmed dead: `force-unlock`, compare the real objects with state, pull Chen's code change, then plan and read it.

You are ready to move on if you got all three from reasons, not memory. If question 2 was hard, repeat the `sensitive` experiment. If question 1 was hard, redraw the two diagrams from memory.

### Retention Anchors

**Core primitives**

- **Remote backend:** one shared home for state.
- **State lock:** one run at a time on that state.
- **State contents:** can include secrets in plain text.

**Causal edges**

- Separate copies of state → each operator creates their own objects.
- Shared state, no lock → lost update → real objects with no record.
- Lock plus out-of-date code → a plan that may destroy a teammate's work.
- Permission to read state or a saved plan → permission to read the secrets inside.

**Boundary conditions**

- Not every backend supports locking. Check the one you use. [developer.hashicorp.com](https://developer.hashicorp.com/terraform/language/state/locking)
- A lock does not stop manual changes in the cloud console (that is drift), or `-lock=false`.
- The `serial` counter did not prevent the lost update in my lab run. Do not rely on it in place of a lock.
- If saving to the remote backend fails, Terraform writes the state to local disk. That copy needs the same protection, and it must be pushed back carefully. [developer.hashicorp.com](https://developer.hashicorp.com/terraform/language/state/backends)
- Write-only arguments keep a value out of state and plans. They do not secure it anywhere else, and Terraform cannot detect that such a value changed. [developer.hashicorp.com](https://developer.hashicorp.com/terraform/language/manage-sensitive-data/write-only)
