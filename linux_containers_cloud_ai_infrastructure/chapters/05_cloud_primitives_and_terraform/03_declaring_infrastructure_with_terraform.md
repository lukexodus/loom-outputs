## Declaring Infrastructure with Terraform

### Advance Organizer

**Goal.** Starting from an empty folder, you will write two linked pieces of infrastructure, preview them, create them, and predict which gets created first.

**What you already have**

- **Cloud building blocks:** virtual machines, networks, storage and roles are separate objects that often need each other.
- **Reconciliation:** a control loop observes what exists, compares it with what you declared, and acts on the difference.
- **YAML and JSON by hand:** structured text has maps (name to value) and lists. Terraform uses its own format with similar ideas.

**When this procedure applies.** Use it when you want infrastructure described in files, so that you can review a change before making it and repeat it later.

**Words you need first**

| Term | Plain meaning |
| --- | --- |
| **Terraform** | A command-line program that creates infrastructure described in text files |
| **HCL** | HashiCorp Configuration Language, the format of those files (ending in `.tf`) |
| **Block** | A labelled chunk in braces `{ }` |
| **Argument** | A `name = value` line that you write inside a block |
| **Provider** | A plugin (add-on program) that teaches Terraform to manage one kind of system |
| **Resource** | One object you want to exist, such as a VM, a bucket or a file |
| **Attribute** | A fact about a resource that other blocks can read |

**Lab setup.** Use your snapshot-and-restore VM with internet access. Install the `terraform` CLI from HashiCorp's official channels. We use the `local` provider, whose resources are files on your own disk, so you need no cloud account and pay no bill.

> **Version note (December 2026).** This unit pins the `local` provider to 2.9.1, which was the newest listed on 2026-10-22. HashiCorp had a security incident in its build systems this month. Its status page reports no evidence that any published release was compromised. Pinning exact versions remains a sensible habit. [github](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/wiki/OpenTofu-From-Zero)[status.hashicorp.com](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A)

---

### Entry Prediction

Start with something familiar. This shell script runs from top to bottom in an empty folder:

```bash
sha256sum server.conf > manifest.txt   # record a fingerprint of the config
echo "port=8080" > server.conf         # create the config
```

A **SHA-256 fingerprint** is a fixed-length code computed from a file's contents. The first line fails because `server.conf` does not exist yet.

Now here is a Terraform file with the blocks in the same "wrong" order. `${...}` means "insert this value into the text".

```hcl
resource "local_file" "app_manifest" {
  filename = "manifest.txt"
  content  = "config_sha256=${local_file.server_config.content_sha256}\n"
}

resource "local_file" "server_config" {
  filename = "server.conf"
  content  = "port=8080\n"
}
```

> [!question] Entry Prediction
>
> 1. When Terraform creates these, which file appears first, or does it fail like the script?
> 2. You run the preview command, `terraform plan`. Which of the two files now exist?
>
> Write down both answers and one reason for each.

> [!check]- Answer & Why
>
> 1. `server.conf` is created first and nothing fails. The manifest block **reads a value from** the config block, so Terraform knows the config must exist first. Position in the file is irrelevant.
> 2. Neither file exists. `plan` only reports what *would* happen.

---

### Conceptual Why + Worked Example

#### Why it works: the control loop, run on demand

You wrote a loop that observed, compared and acted. Terraform splits the same idea into commands you run yourself.

| Loop step | Terraform command | Creates or changes infrastructure? |
| --- | --- | --- |
| (Preparation: fetch the tools) | `terraform init` | No. It downloads providers into your folder |
| Observe and compare | `terraform plan` | **No.** It prints proposed actions |
| Act | `terraform apply` | **Yes**, after you type `yes` |

One difference matters. A Kubernetes controller keeps running. Terraform makes **one pass when you invoke it** and then exits. If you delete a file afterwards, nothing repairs it until someone runs Terraform again.

#### Anatomy of one resource block

```text
resource   "local_file"      "server_config"   { ... }
|             |                  |
block kind   resource type      your label
             (provider: local)  (used only inside Terraform)
```

The type and label together form the resource's **address**: `local_file.server_config`. To read one of its attributes, add the attribute name: `local_file.server_config.content_sha256`. Using that expression in another block is called a **reference**.

#### Step 1: Write `main.tf` in an empty folder

```bash
mkdir tf-lab && cd tf-lab
```

```hcl
terraform {                       # settings for Terraform itself
  required_providers {            # why: init must know which plugins to fetch
    local = {
      source  = "hashicorp/local" # publisher/name in the public provider registry (catalog)
      version = "2.9.1"           # why: an exact pin gives the same plugin every time
    }
  }
}

# Written first on purpose, although it must be created second
resource "local_file" "app_manifest" {
  filename = "manifest.txt"
  # why a reference: the fingerprint comes from the other resource
  content  = "config_sha256=${local_file.server_config.content_sha256}\n"
}

resource "local_file" "server_config" {
  filename = "server.conf"
  content  = "port=8080\n"
}
```

You declare the end result. You never write "first do this, then do that".

#### Step 2: `terraform init`

```bash
terraform init
```

```text
- Installing hashicorp/local v2.9.1...
Terraform has been successfully initialized!
```

*Why:* Terraform by itself does not know what a `local_file` is. `init` fetches the plugin that does. It also writes `.terraform.lock.hcl`, which records the exact plugin version and its checksums (fingerprints of the download). Keep that file with your code.

#### Step 3: `terraform plan`

```bash
terraform plan
```

Output, abridged and representative (wording varies between versions):

```text
  # local_file.app_manifest will be created
  + resource "local_file" "app_manifest" {
      + content  = (known after apply)
      + filename = "manifest.txt"
    }

  # local_file.server_config will be created
  + resource "local_file" "server_config" {
      + content  = <<-EOT
            port=8080
        EOT
      + filename = "server.conf"
    }

Plan: 2 to add, 0 to change, 0 to destroy.
```

Read it like this:

- `+` means "would create". `<<-EOT ... EOT` is just how multi-line text is displayed.
- `(known after apply)` means the value does not exist yet. The fingerprint is produced when `server.conf` is created.
- **The listing order is not the creation order.** The plan sorts by address, so `app_manifest` appears first.

Now prove that nothing was created:

```bash
ls        # shows only: main.tf
```

#### Step 4: `terraform apply`

```bash
terraform apply     # shows a fresh plan, then waits; type: yes
```

```text
local_file.server_config: Creating...
local_file.server_config: Creation complete after 0s
local_file.app_manifest: Creating...
local_file.app_manifest: Creation complete after 0s

Apply complete! Resources: 2 added, 0 changed, 0 destroyed.
```

These log lines **do** show the real order.

#### Step 5: Verify

```bash
cat manifest.txt          # config_sha256=<64 characters>
sha256sum server.conf     # the same 64 characters
terraform plan            # reports: No changes.
```

The last command is your control loop finding no difference, so it proposes no action. You will also see a new file, `terraform.tfstate`. Terraform keeps it for its own records. Leave it alone; the next unit explains it.

#### The rule behind the order

A **graph** is a set of points (**nodes**) joined by arrows (**edges**). Terraform makes each resource a node, and each reference adds an edge. This is the **dependency graph**.

```mermaid
flowchart LR
    C["local_file.server_config<br/>(server.conf)"] -->|"content_sha256 is needed by"| M["local_file.app_manifest<br/>(manifest.txt)"]
```

In the diagram above, arrows point in **creation order**. The command `terraform graph` prints the graph as text, but its arrows mean "depends on":

```text
"local_file.app_manifest" -> "local_file.server_config";
```

So creation runs **against** those arrows.

**Procedure for predicting order**

1. List every `resource` block by address.
2. Inside each block, circle every `type.label.attribute` reference.
3. Draw an arrow from the resource being read to the resource reading it.
4. A resource may start once everything pointing into it is finished.
5. Resources with no path of arrows between them have **no guaranteed order**. Terraform may create them at the same time.

#### Two misconceptions to drop

| Wrong belief | What actually happens | Your evidence |
| --- | --- | --- |
| "Terraform runs blocks top to bottom, like a script." | References decide order. All `.tf` files in the folder are read together as one description. | The manifest was written first and created second. |
| "Running `plan` changes infrastructure." | `plan` proposes. `apply` acts. | `ls` showed no new files after `plan`. |

---

### Faded Example

A model server needs a model file and a start script that names it. Work in a new folder and reuse the `terraform { ... }` block from Step 1. Fill the blanks.

```hcl
resource "local_file" "launch" {
  filename = "launch.sh"
  content  = "serve --model-file ______\n"    # (a) must follow the other resource's filename
}

______ "local_file" "model" {                 # (b)
  filename = "model.txt"
  content  = "tiny-llm-v1\n"
}
```

```bash
terraform ______    # (c) fetch the plugin
terraform ______    # (d) preview
terraform ______    # (e) create
```

> [!question] Faded steps  
> Fill (a) to (e). Then predict:
>
> 1. The creation order.
> 2. Whether the plan shows the text of `launch.sh` or `(known after apply)`.

> [!check]- Answer & Why
>
> - (a) `${local_file.model.filename}`. It has the form type, label, attribute.
> - (b) `resource`, because you want this object to exist.
> - (c) `init`, (d) `plan`, (e) `apply`.
>
> **Order:** `model`, then `launch`, because `launch` reads from `model`. The alphabet and file position both suggest otherwise, and neither counts.
>
> **Plan text:** it shows `serve --model-file model.txt`. You typed the filename yourself, so it is already known. The edge **still exists**. Seeing `(known after apply)` is not what creates a dependency; the reference is.

---

### Boundary Conditions & Failure Modes

#### Hidden dependencies

```hcl
content = "serve --model-file model.txt\n"   # plain text: NO edge
```

This produces the same file contents as the reference, but Terraform sees only ordinary text. The two resources may be created in either order. A small lab may appear to work by luck.

**Fix:** reference the attribute. If a real dependency has no value to pass along, state it directly inside the block:

```hcl
depends_on = [local_file.model]
```

Prefer references, because they carry the value and the ordering together.

#### Errors you can diagnose

| Situation | What you see | Response |
| --- | --- | --- |
| A reads B and B reads A (a **cycle**) | `Error: Cycle: ...` and no valid order | Remove one reference |
| Misspelled label in a reference | `Error: Reference to undeclared resource` | Match the address exactly |
| Provider not installed yet | An error asking you to run `terraform init` | Run `init` |

#### Limits of the model

- **A good plan can still fail at apply.** A real cloud may reject a request because of permissions or capacity limits.
- **Apply is not all-or-nothing.** This is partial failure again. Resources already created stay. Resources that depend on a failed one are skipped. Independent ones can still succeed. There is no automatic rollback.
- **Conditions can change between `plan` and `apply`.** To apply exactly what you reviewed, save it with `terraform plan -out=tfplan`, then run `terraform apply tfplan`. The second command does not ask for `yes`.
- **Removal reverses the order.** `terraform destroy` removes dependents before the things they depend on. Use it to clean up this lab.
- **Order is not readiness.** A resource reported as created may not yet be ready to serve requests.

---

### Exit Check (Unassisted Problem & Transfer)

Close the examples before you start.

> [!question] Problem 1: Write it from blank  
> In an empty folder, write a complete `main.tf` that uses the `local` provider at 2.9.1 and contains:
>
> - `local_file.z_endpoint`, a file `endpoint.txt` containing `http://localhost:9000`
> - `local_file.a_client`, a file `client.conf` containing the SHA-256 fingerprint of the endpoint file's contents
>
> Before running anything, predict the listing order in the plan, the creation order, and what `ls` shows after `plan`. Then run the commands and check.

> [!check]- Answer & Why
>
> 
>
```hcl
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "2.9.1"
    }
  }
}

resource "local_file" "z_endpoint" {
  filename = "endpoint.txt"
  content  = "http://localhost:9000\n"
}

resource "local_file" "a_client" {
  filename = "client.conf"
  content  = "endpoint_sha256=${local_file.z_endpoint.content_sha256}\n"
}
```
>
> Commands: `terraform init`, `terraform plan`, `terraform apply`.
>
> - **Plan listing:** `a_client` first, because the listing is sorted by address.
> - **Creation:** `z_endpoint` first, because `a_client` reads from it.
> - **After `plan`:** `ls` shows only `main.tf`. Planning creates no resources.
>
> Your block order and exact text may differ. The essential parts are a real reference and no typed-in fingerprint.

> [!question] Problem 2: Transfer to a case you have not seen
>
> 
>
```hcl
resource "local_file" "d_dashboard" {
  filename = "dashboard.txt"
  content  = "watch ${local_file.b_gateway.filename}\n"
}
resource "local_file" "a_readme" {
  filename = "readme.txt"
  content  = "The model is in weights.txt\n"
}
resource "local_file" "b_gateway" {
  filename = "gateway.conf"
  content  = "model_sha256=${local_file.c_model.content_sha256}\n"
}
resource "local_file" "c_model" {
  filename = "weights.txt"
  content  = "fake-weights\n"
}
```
>
> 1. What ordering is guaranteed? Where is there freedom?
> 2. Suppose creating `b_gateway` fails. Which files can you expect to exist?
> 3. A teammate says, "I ran `plan` successfully, so the gateway is deployed." Correct them.

> [!check]- Answer & Why
>
> 1. Guaranteed: `c_model`, then `b_gateway`, then `d_dashboard`. `a_readme` can be created at any point. It mentions `weights.txt` only as plain text, so it has no edge.
> 2. `weights.txt` exists, because it was finished before the gateway started. `readme.txt` should also be created, because it is independent of the failure. `gateway.conf` was not successfully created, and `dashboard.txt` is skipped because it depends on the gateway. Terraform does not roll back the successful ones.
> 3. `plan` only describes proposed actions. Nothing is deployed until `apply` succeeds, and even a successful plan can be followed by a failed apply.

**Pass standard:** you wrote Problem 1 without looking, and you predicted all the orders with the correct reason. If you used file position or the alphabet, redraw the arrows and try again.

---

### Retention Anchors

**Decision triggers**

- New folder or new provider: run `init`.
- About to change anything: run `plan` and read it.
- One resource needs a fact about another: reference its attribute.

**Invariants**

- References create ordering. File position does not.
- `plan` proposes and `apply` acts.
- No path between two resources means no promised order.

**Error traps**

- Typing a value that you should have referenced.
- Reading the plan's listing order as the creation order.
- Expecting Terraform to keep repairing things after the command exits.
- Assuming a failed apply undid its successful steps.

**Next:** how Terraform remembers what it built, and how to read a plan that changes existing things.
