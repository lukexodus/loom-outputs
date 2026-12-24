## Variables, Modules, and Environments

### Advance Organizer

**Goal.** Turn one working Terraform configuration into a reusable module that both staging and production call, while production's existing resources survive untouched.

**Refresher (ch05.it05).** Terraform's state can live in a shared remote store, is locked while someone writes it, and can contain secrets.

**Use this procedure when** you have a configuration that already manages real things and you now need a second copy of it that differs only in a few values.

**Terms you need**

| Term | Meaning |
| --- | --- |
| Configuration | The `.tf` files in one directory |
| State | Terraform's record linking each declared resource to a real object |
| Resource address | The name of one entry in state, such as `local_file.app` |
| Staging | A rehearsal copy of the system |
| Production (prod) | The copy that people depend on |

**Plan symbols (from ch05.it04):** `+` create, `-` destroy, `~` update in place, `-/+` destroy and recreate.

#### The starting point

This lab manages plain files, so it runs on your lab VM with no cloud account. Treat each file as if it were a production server. Changing a `local_file`'s path or content forces Terraform to replace it, which makes mistakes easy to see.

```hcl
# ~/tf/main.tf   (this IS production, already applied)
terraform {
  required_providers {
    local = { source = "hashicorp/local", version = "~> 2.5" }
  }
}

variable "workers" {
  type    = list(string)
  default = ["email", "report"]
}

resource "local_file" "app" {
  filename = "/tmp/live/prod/app.conf"
  content  = "env=prod\nreplicas=3\n"
}

resource "local_file" "worker" {
  count    = length(var.workers)   # make 2 copies
  filename = "/tmp/live/prod/worker-${var.workers[count.index]}.conf"
  content  = "env=prod\nqueue=${var.workers[count.index]}\n"
}
```

To reproduce it, run `terraform init` and then `terraform apply` in `~/tf`. State now holds `local_file.app`, `local_file.worker[0]`, and `local_file.worker[1]`.

> [!question] Entry Prediction  
> Predict the `Plan: _ to add, _ to change, _ to destroy` line for each case. Treat them separately.
>
> 1. You move the three resources into a module folder and call it. Every filename and content stays identical.
> 2. In the original file, you remove `"email"` from the `workers` list.

> [!check]- Answer & Why
>
> 1. **3 to add, 0 to change, 3 to destroy.** State is keyed by address. Inside a module, `local_file.app` becomes something like `module.service.local_file.app`. Terraform sees one address vanish and an unrelated one appear.
> 2. **1 to add, 0 to change, 2 to destroy.** `count` identifies copies by position. `report` slides from position 1 to position 0, so Terraform rewrites position 0 and deletes position 1. You meant to remove one worker and disturbed both.

---

### Conceptual Why + Worked Example

#### Idea 1: Variables and outputs

A configuration works like a function. A **variable** is a parameter, and an **output** is a return value.

```hcl
variable "replicas" {          # input
  type    = number
  default = 1                  # used when nobody supplies a value
}

output "config_path" {         # result, shown after apply
  value = local_file.app.filename
}
```

You read the variable as `var.replicas`. A variable with no default is required.

For the directory where you run Terraform, later sources in this table override earlier ones:

| Priority | Source |
| --- | --- |
| Lowest | `default` in the variable block |
|  | Environment variable `TF_VAR_replicas` |
|  | A file named `terraform.tfvars` |
|  | Files ending in `.auto.tfvars` |
| Highest | `-var` or `-var-file` on the command line |

Marking a variable or output `sensitive = true` hides it on screen. The value can still be stored in state.

#### Idea 2: Modules

A **module** is a directory of `.tf` files. The directory where you run Terraform is the **root module**. A `module` block in it calls a **child module**, passing values for the child's variables. The caller reads results as `module.<name>.<output>`.

The reason to do this is that staging and prod then share one definition of *what* gets built. Each supplies only *how they differ*.

#### Idea 3: `count` vs `for_each`

Both make several copies of one block. They differ in how each copy is **named in state**.

- `count = 2` names copies by number: `worker[0]`, `worker[1]`.
- `for_each` takes a map, or a **set** (a collection of unique values with no positions), and names copies by key: `worker["email"]`, `worker["report"]`.

Trace removing `email`:

| Address before | Real object | After removal |
| --- | --- | --- |
| `worker[0]` | email | `-/+` rewritten as report |
| `worker[1]` | report | `-` destroyed |
| `worker["email"]` | email | `-` destroyed |
| `worker["report"]` | report | untouched |

The first two rows are `count`, and the last two are `for_each`.

**Misconception to drop:** "`count` and `for_each` behave the same when an item is removed." They match only when you remove the **last** item of a list. That is why a quick test can fool you.

#### Idea 4: Isolated state per environment

Sharing code must not mean sharing state. Give each environment its own root directory and its own state.

```mermaid
flowchart TB
    P["envs/prod (root)<br/>replicas = 3"] -->|calls| M["modules/service<br/>one shared definition"]
    S["envs/staging (root)<br/>replicas = 1"] -->|calls| M
    P --> PS[("prod state")]
    S --> SS[("staging state")]
    PS -->|tracks| PF["/tmp/live/prod/"]
    SS -->|tracks| SF["/tmp/live/staging/"]
```

A plan run in staging reads only staging state, so it has no record of prod's objects to change.

#### Worked refactor, step 1: get a clean baseline

Take a VM snapshot. Then:

```bash
cd ~/tf
terraform plan                  # must report "No changes"
terraform state list            # write these addresses down
terraform state show 'local_file.worker[0]'   # confirms 0 = email
cp terraform.tfstate ~/prod.tfstate.bak && chmod 600 ~/prod.tfstate.bak
```

*Why:* if drift exists now, you cannot tell it apart from damage caused by the refactor. The backup is permission-restricted because state can hold secrets.

#### Step 2: move the old files into the new layout

```bash
mkdir -p modules/service envs/prod envs/staging
mv terraform.tfstate .terraform.lock.hcl envs/prod/
mv main.tf ~/main.tf.before
```

*Why:* the existing state describes prod, so it goes with prod. The lock file keeps the same provider version. The old `main.tf` leaves so that nobody applies it against an empty state.

#### Step 3: write the module

```hcl
# modules/service/main.tf
terraform {
  required_providers {
    local = { source = "hashicorp/local" }
  }
}

variable "environment" { type = string }
variable "replicas"    { type = number }
variable "workers"     { type = set(string) }   # a set, so no positions

resource "local_file" "app" {
  filename = "/tmp/live/${var.environment}/app.conf"
  content  = "env=${var.environment}\nreplicas=${var.replicas}\n"
}

resource "local_file" "worker" {
  for_each = var.workers
  filename = "/tmp/live/${var.environment}/worker-${each.key}.conf"
  content  = "env=${var.environment}\nqueue=${each.key}\n"
}

output "config_path" {
  value = local_file.app.filename
}
```

*Why:* with `environment = "prod"` and `replicas = 3`, every string renders **character for character** as before. `each.key` is the current worker's name.

#### Step 4: write the prod root, and look at the danger

```hcl
# envs/prod/main.tf
terraform {
  required_providers {
    local = { source = "hashicorp/local", version = "~> 2.5" }
  }
}

module "service" {
  source      = "../../modules/service"
  environment = "prod"
  replicas    = 3
  workers     = ["email", "report"]
}

output "config_path" {
  value = module.service.config_path   # re-export the child's output
}
```

```bash
cd envs/prod
terraform init      # required to install the module
terraform plan      # DO NOT APPLY
```

The plan reports `3 to add, 0 to change, 3 to destroy`. By default, Terraform treats an address change as destroying the old resource and creating a new one. [terraform](https://www.terraform.io/language/modules/develop/refactoring)

#### Step 5: tell Terraform about the renames

A `moved` block says "the object at this old address now belongs at this new address." It needs Terraform 1.1 or later. [terraform](https://www.terraform.io/language/modules/develop/refactoring)

```hcl
# envs/prod/moved.tf
moved {
  from = local_file.app
  to   = module.service.local_file.app
}
moved {
  from = local_file.worker[0]
  to   = module.service.local_file.worker["email"]
}
moved {
  from = local_file.worker[1]
  to   = module.service.local_file.worker["report"]
}
```

Run `terraform plan` again (abridged output):

```text
# local_file.app has moved to module.service.local_file.app
# local_file.worker[0] has moved to module.service.local_file.worker["email"]
# local_file.worker[1] has moved to module.service.local_file.worker["report"]
Plan: 0 to add, 0 to change, 0 to destroy.
```

You will also see the new output listed. That touches no resource. Run `terraform apply` to record the new addresses, then `terraform plan` once more and expect `No changes`.

#### Step 6: add staging

Create `envs/staging/main.tf` as a copy of the prod `main.tf` text, with `environment = "staging"` and `replicas = 1`. Copy **no state file** and no `moved.tf`.

```bash
cd ../staging
terraform init
terraform plan      # 3 to add, 0 to change, 0 to destroy
terraform apply
terraform state list   # staging's three objects only
```

*Why:* staging starts with empty state, so everything is new.

#### The same idea with a remote backend

Here the state does not sit in the directory, so you do not move a file. Each root points to its own key:

```hcl
# envs/prod/backend.tf
terraform {
  backend "s3" {
    bucket       = "example-tfstate"
    key          = "service/terraform.tfstate"   # the OLD key, unchanged
    region       = "us-east-1"
    use_lockfile = true
  }
}
```

Staging gets a different key, such as `service-staging/terraform.tfstate`. Setting `use_lockfile` to true turns on state locking. You cannot write `key = "${var.environment}/..."`, because backend blocks do not accept variables. [developer.hashicorp.com](https://developer.hashicorp.com/terraform/language/backend/s3)[encore](https://encore.dev/articles/terraform-s3-backend)

---

### Faded Example

Production currently has this, with state entries at positions 0, 1, and 2:

```hcl
variable "queues" {
  type    = list(string)
  default = ["billing", "audit", "search"]
}

resource "local_file" "queue" {
  count    = length(var.queues)
  filename = "/tmp/live/prod/queue-${var.queues[count.index]}.conf"
  content  = "queue=${var.queues[count.index]}\n"
}
```

> [!question] Fill the four blanks
>
> 
>
```hcl
# modules/queues/main.tf
variable "environment" { type = string }
variable "names"       { type = set(string) }

resource "local_file" "queue" {
  for_each = ______                                    # (1)
  filename = "/tmp/live/${var.environment}/queue-______.conf"   # (2)
  content  = "queue=______\n"                          # (2)
}

# envs/prod/main.tf calls this as module "q"

# envs/prod/moved.tf : (3) write all three blocks
```
>
> (4) What plan summary must you see before applying?

> [!check]- Answer & Why
>
> 1. `for_each = var.names`. Each queue is now identified by its name.
> 2. `${each.key}` in both places. This reproduces the old strings exactly.
> 3. 
>
   ```hcl
   moved {
     from = local_file.queue[0]
     to   = module.q.local_file.queue["billing"]
   }
   moved {
     from = local_file.queue[1]
     to   = module.q.local_file.queue["audit"]
   }
   moved {
     from = local_file.queue[2]
     to   = module.q.local_file.queue["search"]
   }
   ```
>
>    The numbers follow the **old list order**, not alphabetical order. Swapping two targets makes a file path mismatch, and the plan shows replacements.
> 4. `0 to add, 0 to change, 0 to destroy`, plus three "has moved to" lines. Anything else means stop.

---

### Boundary Conditions & Failure Modes

`moved` changes an **address**. It does not change the real object or excuse a different attribute value.

| Situation | What happens | What to do |
| --- | --- | --- |
| A value renders differently after the refactor | The move succeeds, but the plan still shows `~` or `-/+` | Pass the old value in exactly |
| Code used `path.module` (the current module's folder) | Moving the code changes the string | Pass the needed path in as a variable |
| Typo in a `from` address | No object matches, so you see destroy and create | Copy addresses from `terraform state list` |
| `moved` block deleted too soon | A state that never applied the move can plan destruction | Keep the blocks; removing one counts as a breaking change |
| Moving an object from one state into another | A `moved` block cannot do this | Use a separate state migration procedure, not covered here |
| `for_each` keys known only after apply | Plan fails | Use keys written in your configuration [terraform](https://www.terraform.io/language/modules/develop/refactoring) |

**When `count` is still reasonable:** switching one optional resource on or off, as in `count = var.enabled ? 1 : 0` (1 copy if true, otherwise 0).

**Limits of isolation**

- Separate state protects against one environment's plan changing the other's objects. It does not restrict **permissions**. Use separate roles, and ideally separate cloud accounts, so staging credentials cannot touch prod.
- Both roots point at the same module folder, so an edit there reaches prod's next plan too. Apply to staging first, then read prod's plan on its own.
- Terraform also has "workspaces," which keep several states for one directory. They share that directory's backend settings, so they are a weak boundary between staging and prod.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Unassisted problem  
> Production has been applied from this:
>
> 
>
```hcl
variable "users" {
  type    = list(string)
  default = ["ana", "ben", "cho"]
}

resource "local_file" "key" {
  count    = length(var.users)
  filename = "/tmp/live/prod/${var.users[count.index]}.access"
  content  = "role=reader\n"
}
```
>
> 1. Write a module, a prod root, and a staging root (staging has only `ana`). Expose the created file paths.
> 2. Keep prod's objects intact. Give the plan summaries you expect for prod and for staging.
> 3. `ben` leaves. Give the plan summary under the old code and under yours.

> [!check]- Answer & Why
>
> 
>
```hcl
# modules/access/main.tf
variable "environment" { type = string }
variable "users"       { type = set(string) }

resource "local_file" "key" {
  for_each = var.users
  filename = "/tmp/live/${var.environment}/${each.key}.access"
  content  = "role=reader\n"
}

output "paths" {
  value = [for f in local_file.key : f.filename]   # one path per copy
}
```
>
> 
>
```hcl
# envs/prod/main.tf  (plus the required_providers block)
module "access" {
  source      = "../../modules/access"
  environment = "prod"
  users       = ["ana", "ben", "cho"]
}
output "paths" { value = module.access.paths }

moved {
  from = local_file.key[0]
  to   = module.access.local_file.key["ana"]
}
moved {
  from = local_file.key[1]
  to   = module.access.local_file.key["ben"]
}
moved {
  from = local_file.key[2]
  to   = module.access.local_file.key["cho"]
}
```
>
> Staging is the same root with `environment = "staging"` and `users = ["ana"]`, without the `moved` blocks, and with its own state.
>
> **Procedure:** confirm a clean plan, back up state, move state to `envs/prod`, run `init`, read the plan, then apply.
>
> **Prod:** `0 to add, 0 to change, 0 to destroy`. **Staging:** `1 to add, 0 to change, 0 to destroy`.
>
> **Removing `ben`:** the old code gives `1 to add, 0 to change, 2 to destroy`, because `cho` shifts into position 1. The new code gives `0 to add, 0 to change, 1 to destroy`, because only the key `ben` disappears.

> [!question] Transfer A: renaming a key  
> In the refactored prod, you rename `cho` to `chloe` and add a `moved` block from `...key["cho"]` to `...key["chloe"]`. Does the plan show zero changes?

> [!check]- Answer & Why  
> No. It shows **1 to add, 0 to change, 1 to destroy**, as a replacement. The address moves, but the filename also changes from `cho.access` to `chloe.access`, and a `local_file` cannot change its path in place. `moved` prevents replacement only when the address is the sole difference, or when the changed attribute can be updated in place.

> [!question] Transfer B: a third environment  
> A colleague creates QA (a testing environment) with `cp -r envs/prod envs/qa`, changes `environment` to `"qa"`, and runs `plan`. State is local. What will it propose, and why is this dangerous?

> [!check]- Answer & Why  
> It proposes **3 to add, 0 to change, 3 to destroy**. The copy included `terraform.tfstate`, so QA's state claims to own prod's three objects. Terraform then replaces them with QA paths, and applying would delete prod's files.
>
> **Fix:** do not apply. Delete the copied state files (including backups), the `.terraform` directory, and `moved.tf` **from `envs/qa` only**, then run `init` and expect `3 to add, 0 to destroy`. With a remote backend, the same accident happens if QA keeps prod's `key`, so set a unique key before `init`.

---

### Retention Anchors

**Decision triggers**

- "I need a second copy that differs by a few values" → module plus variables.
- "These copies have names" → `for_each`.
- "I am renaming or relocating resources in code" → `moved`.
- "New environment" → new root and new, empty state.

**Invariants**

- State identifies objects by address.
- A pure refactor plans `0 to add, 0 to change, 0 to destroy`.
- One environment has one state.

**Error traps**

- Applying a refactor plan that contains any destroy line you did not intend.
- Assuming `moved` hides a changed value.
- Testing `count` by removing only the last item.
- Copying a directory along with its state or backend key.
