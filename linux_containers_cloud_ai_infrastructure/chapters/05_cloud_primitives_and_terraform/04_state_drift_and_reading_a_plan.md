## State, Drift, and Reading a Plan

### Advance Organizer

**Where you are.** In ch05.it03 you declared **resources** (objects you want to exist) in Terraform, used a **provider** (the plug-in that talks to a particular system) and ran `init`, `plan` and `apply`.

**The problem.** `apply` can delete a disk full of data. Before you approve it, you need to know what it will destroy and why.

**The idea.** Terraform works from three sources of information:

| Source | Plain meaning | Question it answers |
| --- | --- | --- |
| **Configuration** | Your `.tf` files | What do I want? |
| **State** | Terraform's own record | Which real objects are mine? |
| **Reality** | What exists right now | What are those objects like today? |

This is the **observe, compare, act** loop from your tiny control loop (ch03.it01). Terraform runs it only when you ask.

Cloud examples here use Amazon Web Services (AWS) names. The lab uses local files, so it needs no cloud account.

> [!question] Entry Prediction  
> You have applied a block named `aws_instance` `api`, which created one virtual machine (VM). Its configuration sets a **tag** (a key-value note on a cloud object) `Name = "api"`. Then three things happen:
>
> 1. A colleague changes that tag by hand in the cloud's web console.
> 2. The colleague also creates a second VM by hand.
> 3. You rename the block from `api` to `web`, only for readability.
>
> How many objects will the next plan add, change and destroy? Write your answer down before opening the key.

> [!check]- Answer & Why  
> **1 to add, 0 to change, 1 to destroy.**
>
> - The rename means `aws_instance.api` is no longer wanted, so it is destroyed. `aws_instance.web` is new to Terraform, so it is created.
> - The edited tag needs no separate fix, because the VM carrying it is being destroyed.
> - The hand-made VM does not appear. Terraform has no record of it.
>
> The rest of this unit explains each of these.

---

### Concrete-to-Abstract Model

#### Start with a file you can watch

In your snapshot-protected lab VM, make an empty folder containing this `main.tf`:

```hcl
resource "local_file" "greeting" {
  filename = "hello.txt"
  content  = "hello\n"
}
```

Run `terraform init`, then `terraform apply`, and type `yes`. You now have `hello.txt` and a new file, `terraform.tfstate`. That second file is the **state**. It is written in JSON, a text format made of maps and lists. Shortened, it says:

```json
{
  "resources": [{
    "type": "local_file",
    "name": "greeting",
    "instances": [{
      "attributes": {
        "filename": "hello.txt",
        "content": "hello\n",
        "id": "f572d396fae9206628714fb2ce00f72e94f2258f"
      }
    }]
  }]
}
```

#### Concept 1: state is a map to real objects

A **resource address** is the block's type plus its name, here `local_file.greeting`. State maps each address to one real object, identified by an **ID** that the provider understands. It also stores that object's last known **attributes** (its individual settings).

| Address in your code | ID of the real object |
| --- | --- |
| `local_file.greeting` | `f572d3…` (for this provider, a fingerprint of the file content) |
| `aws_instance.api` | something like `i-0a1b` (assigned by the cloud) |

Terraform does not search for things that *look like* your blocks. It follows this map. Kubernetes controllers find their Pods by matching labels, but Terraform keeps an explicit list of IDs.

Now create an unrelated file with `echo x > other.txt` and run `terraform plan`. It reports **No changes**, because `other.txt` is not in the map.

If you lose the state file, the objects still exist, but Terraform no longer knows they are its own. Keep the file, and do not edit it by hand.

#### Concept 2: drift

**Drift** is a difference between what state last recorded and what now exists, caused by something outside this Terraform configuration: a person, a script or a failure.

Cause some:

```bash
echo "tampered" > hello.txt
terraform plan
```

The plan proposes to **create** `local_file.greeting`. Run `terraform apply`, and `hello.txt` says `hello` again.

To detect drift, `plan` first does a **refresh**: it asks the provider to read every object listed in state. Then it compares the result with your configuration. Running `plan` changes no infrastructure.

This provider treats a file with altered content as gone, so you see "create". A cloud VM with an altered tag still has the same ID, so you would see "update" instead.

```mermaid
flowchart LR
    C["Configuration<br/>api wants type t3.small"] --> P["plan compares"]
    S["State map<br/>aws_instance.api = i-0a1b"] -->|"read this ID"| M["Real VM i-0a1b<br/>now t3.large"]
    M -->|"refresh"| P
    P --> A["Proposed action<br/>change t3.large to t3.small"]
    H["Hand-made VM<br/>no entry in state<br/>never read"]
```

(`t3.small` and `t3.large` are AWS VM sizes.)

Drift does not repair itself. It stays until someone runs `plan` and `apply`. If you want to *keep* a manual change, write it into the configuration. Otherwise the next apply will normally undo it.

#### Concept 3: update in place vs replacement

When a wanted setting differs from the real one, there are two possibilities:

- **Update in place:** the same object is modified, and its ID stays the same.
- **Replacement:** the old object is destroyed and a new one is created, with a new ID.

The **provider** determines which applies, setting by setting, according to what the underlying system allows. For an AWS VM:

| You change | Result | What you experience |
| --- | --- | --- |
| `tags` | Update in place | The VM keeps running |
| `instance_type` (size) | Update in place | The VM is stopped, resized and started again |
| `ami` (the disk image it boots from) | Replacement | A new VM; data on the old boot disk is lost by default |
| `availability_zone` (which zone it runs in) | Replacement | A new VM in the other zone |

In the lab, every change to a `local_file` is a replacement. Change `content` to `"hi\n"` and run `plan` to see one, then `apply` it.

#### Reading the symbols

| Symbol | Meaning |
| --- | --- |
| `+` | Create |
| `~` | Update in place |
| `-/+` | Replace: destroy first, then create |
| `+/-` | Replace: create first, then destroy (only when so configured or required by dependencies) |
| `-` | Destroy |

Two phrases matter too. `# forces replacement` marks the setting that causes a replacement. `(known after apply)` marks a value that will not exist until the provider does the work, such as a new ID.

#### The invariant: how to predict a plan

**Each address is matched through state, and its action follows from whether it is wanted, whether it is recorded, and how the real object differs.**

| In configuration? | In state? | Real object | Action |
| --- | --- | --- | --- |
| Yes | No | Not looked up | Create |
| Yes | Yes | Missing | Create |
| Yes | Yes | Matches | Nothing |
| Yes | Yes | Differs, setting is changeable | Update in place |
| Yes | Yes | Differs, setting is fixed at creation | Replace |
| No | Yes | Exists | Destroy |
| No | Yes | Already gone | Nothing to destroy; the record is dropped |
| No | No | Exists | Invisible |

Then follow the **dependency graph**. If resource B refers to a value of resource A, and that value will change, B must be updated or replaced too.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: one plan, five situations

A **bucket** is a named container in object storage. Your configuration now reads:

```hcl
resource "aws_instance" "api" {
  ami           = "ami-0aaa"
  instance_type = "t3.small"
}

resource "aws_instance" "worker" {
  ami           = "ami-0bbb"   # you just changed this from ami-0aaa
  instance_type = "t3.small"
}

resource "aws_s3_bucket" "reports" {
  bucket = "acme-reports"
}
```

State lists `api`, `worker`, `reports` and a bucket `old_logs` whose block you just deleted. In reality, someone resized `api` to `t3.large`, deleted the `reports` bucket and created a VM called `debug-box`.

**Predict each address in turn:**

| Object | Reasoning | Action |
| --- | --- | --- |
| `api` | Wanted and recorded. Real size differs, and size is changeable. | `~` |
| `worker` | Wanted and recorded. Image differs, and the image is fixed at creation. | `-/+` |
| `reports` | Wanted and recorded, but the real bucket is missing. | `+` |
| `old_logs` | Recorded but no longer wanted. | `-` |
| `debug-box` | Neither wanted nor recorded. | Not shown |

**Now read the plan** (abridged, IDs shortened):

```text
  # aws_instance.api will be updated in-place
  ~ resource "aws_instance" "api" {
        id            = "i-0a1b"
      ~ instance_type = "t3.large" -> "t3.small"
    }

  # aws_instance.worker must be replaced
-/+ resource "aws_instance" "worker" {
      ~ ami = "ami-0aaa" -> "ami-0bbb" # forces replacement
      ~ id  = "i-0c2d" -> (known after apply)
    }

  # aws_s3_bucket.old_logs will be destroyed
  - resource "aws_s3_bucket" "old_logs" {
      - bucket = "acme-old-logs" -> null
    }

  # aws_s3_bucket.reports will be created
  + resource "aws_s3_bucket" "reports" {
      + bucket = "acme-reports"
      + id     = (known after apply)
    }

Plan: 2 to add, 1 to change, 2 to destroy.
```

**Why each reading step matters:**

1. **Read the summary line.** A replacement counts once under "add" and once under "destroy". That gives 2 adds (`worker`, `reports`) and 2 destroys (`worker`, `old_logs`).
2. **Inspect every `-` and `-/+` first.** These can lose data.
3. **Read arrows as "now -> after apply".** `t3.large -> t3.small` means Terraform will undo the manual resize, restarting the VM. If the larger size was an emergency fix, applying this could bring the problem back.
4. **Think about contents.** Recreating `reports` makes an *empty* bucket. Terraform does not restore the files that were in it.
5. **Remember that apply can fail.** AWS refuses to delete a bucket that still holds objects, unless the resource was explicitly set to empty it first.

#### Faded example: follow the ripple

State and reality match this configuration, except where noted below:

```hcl
resource "aws_instance" "api" {
  ami           = "ami-0aaa"
  instance_type = "t3.small"
  tags          = { Name = "api" }
}

resource "aws_s3_bucket" "reports" {
  bucket = "acme-reports-archive"   # was "acme-reports"
}

resource "aws_s3_object" "api_address" {   # a file stored in a bucket
  bucket  = aws_s3_bucket.reports.bucket
  key     = "api-address.txt"
  content = aws_instance.api.private_ip    # the VM's internal IP address
}
```

Someone also changed the VM's `Name` tag by hand to `api-old`.

> [!question] Complete steps 3 and 4
>
> 1. `api`: a tag differs, and tags are changeable, so `~` changes `api-old -> api`. Its private IP stays the same.
> 2. `reports`: a bucket's name is fixed at creation, so `-/+`.
> 3. `api_address`: **?** (An object's `bucket` setting is also fixed at creation.)
> 4. Summary line: **?** In what order must the bucket and object operations happen?

> [!check]- Answer & Why  
> 3. `api_address` is `-/+`. It refers to the bucket's name, that name changes, and an object cannot be moved to another bucket in place. Its `content` is unchanged, because the VM keeps its IP.  
> 4. **`Plan: 2 to add, 1 to change, 2 to destroy.`** The order is: destroy the old object, destroy the old bucket, create the new bucket, create the new object. The object depends on the bucket, so it is removed before the bucket and created after it.
>
> Any other files in `acme-reports` are not moved to the new bucket. If they exist, deleting the old bucket will normally fail partway through the apply.

#### Misconception 1: "Terraform manages everything in the account"

**It manages only what is recorded in state.** "No changes" means your managed objects match your configuration. It does not mean the account contains nothing else.

Writing a block that describes a hand-made object does not adopt it. Terraform plans a **create**, which may fail because the name is taken, or may produce a duplicate. To adopt an existing object, add an `import` block, which tells Terraform to record that ID in state:

```hcl
import {
  to = aws_s3_bucket.legacy
  id = "acme-legacy"
}

resource "aws_s3_bucket" "legacy" {
  bucket = "acme-legacy"
}
```

The plan should report `1 to import`. Check for any changes or replacement listed alongside it, which show where your block differs from the real object.

#### Misconception 2: "Renaming a resource block is a harmless refactor"

**The block name is part of the address, and the address is the key in the map.** In your lab, change `"greeting"` to `"welcome"` and run `plan` only. You will see 1 to add and 1 to destroy.

Do not apply it. Both addresses use `hello.txt`, and nothing in the dependency graph orders the destroy before the create. The destroy could remove the newly written file.

Instead, tell Terraform that the map key changed:

```hcl
moved {
  from = local_file.greeting
  to   = local_file.welcome
}
```

Run `plan` again. It reports that `greeting` has moved to `welcome`, with **0 to add, 0 to change, 0 to destroy**. Apply it to save the new address.

`moved` changes which address points to an object. It cannot prevent replacement caused by changing a fixed setting, such as a bucket's real name.

#### Where the simple model needs care

| Situation | What to remember |
| --- | --- |
| A `~` update | It can still interrupt service, as resizing a VM does. |
| A setting you never wrote | The provider often fills it in, and Terraform may accept a manual change to it without proposing a fix. |
| Unfamiliar resource type | Do not guess whether a change replaces it. Look for `# forces replacement`. |
| Time passes between plan and apply | Reality can change. A plan is a prediction based on one moment. A plain `apply` computes a fresh plan, so read the one it shows before typing `yes`. |

---

### Exit Check (Production & Transfer)

Answer both without looking back.

> [!question] 1. Explain the cause  
> A teammate deletes `terraform.tfstate` and says, "It's fine. The cloud objects still exist and the code is unchanged." What will the next plan propose, and why is this not fine?

> [!check]- Answer & Why  
> The plan proposes to **create every resource in the configuration**. With no map, no address is linked to an existing ID, so Terraform does not read the old objects.
>
> Applying it could create duplicates that cost money, or fail where names must be unique. The old objects would remain running and unmanaged. Recovery means restoring a correct copy of the state file, or importing each object again.

> [!question] 2. Transfer: a disk holding model files  
> State maps `aws_ebs_volume.data` (a virtual disk) to a 100 GiB volume in zone `us-east-1a`. It holds important files. A colleague has already grown it to 150 GiB by hand. Someone also made a second disk, `scratch`, by hand.
>
> Your edit renames the block to `model_weights` and sets `size = 200`. A disk's size can be increased in place, but its zone is fixed at creation.
>
> - **A.** Predict the plan as written.
> - **B.** What would you add, and what is the plan then?
> - **C.** After B, someone also changes the zone to `us-east-1b` before applying. Predict the plan and name the risk.

> [!check]- Answer & Why  
> **A. 1 to add, 0 to change, 1 to destroy.** The old address is no longer wanted and the new one has no record. The old disk and its files are destroyed, and the new 200 GiB disk is empty. `scratch` is not shown.
>
> **B.** Add:
>
> 
>
```hcl
moved {
  from = aws_ebs_volume.data
  to   = aws_ebs_volume.model_weights
}
```
>
> **0 to add, 1 to change, 0 to destroy.** The plan shows `~ size = 150 -> 200`. It starts from 150, not 100, because refresh read reality. Growing the disk does not by itself enlarge the filesystem inside it, which is a separate operating-system step.
>
> **C. 1 to add, 0 to change, 1 to destroy**, shown as `-/+` with `# forces replacement` on the zone. `moved` preserves the link to the object, but no disk can change zones in place. The files are not copied. Do not apply until you have a tested copy and a way to restore it in the new zone, for example through a **snapshot** (a saved copy of the disk).

---

### Retention Anchors

**Core primitives**

- **State:** a map from resource addresses to real object IDs.
- **Drift:** reality changed outside this configuration since it was recorded.
- **Update in place:** same object, same ID. **Replacement:** destroy and create, new ID.

**Causal edges**

- Address recorded nowhere → create.
- Address removed from configuration → destroy.
- Changeable setting differs → `~`. Fixed setting differs → `-/+`.
- Renamed block without `moved` → destroy and create.
- A changed value that another resource refers to → the change can ripple to that resource.

**Boundaries**

- Objects outside state are invisible to the plan.
- `~` does not promise zero downtime.
- Recreating a container for data does not recreate the data.
- A plan is a prediction, and apply can still fail.

**Habit before `yes`:** read the summary, inspect every destroy and replacement, find what forces each one, and ask what data or service it holds.
