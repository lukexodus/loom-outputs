## Chapter 5 Synthesis: Cloud Primitives and Terraform

### Cross-Unit Mental Model Map

Read the map as one story. You **describe** infrastructure, Terraform **compares** the description with what it remembers and what exists, and the resulting cloud pieces must still **survive failures** and **check permissions**.

```mermaid
flowchart TD
    V["Variables and modules"] -->|"shape"| CFG["Terraform configuration"]
    CFG --> PLAN["Plan: proposed changes"]
    ST["State: address to real ID"] --> PLAN
    REAL["Real cloud objects"] -->|"refresh reveals drift"| PLAN
    PLAN -->|"you review, then apply"| APPLY["Apply"]
    APPLY -->|"changes"| REAL
    APPLY -->|"records"| ST
    BE["Remote backend and lock"] -->|"shares and protects"| ST
    ST -->|"may contain"| SEC["Secrets"]
    IAM["Identity: role and policies"] -->|"controls who can read"| SEC
    IAM -->|"allows or refuses requests from"| WL["Workloads"]

    REAL --> NET["Region, zones, network, subnets"]
    REAL --> DATA["Object storage and managed services"]
    REAL --> CL["Cluster and node pools"]
    NET -->|"placement and routes"| CL
    CL -->|"runs"| WL
    WL -->|"reads and writes"| DATA
    WL -->|"Pending pods can trigger growth"| CL
```

### Side-by-Side Discrimination Table

| Confusable pair | How to tell them apart | What goes wrong if you mix them up |
| --- | --- | --- |
| **Zone** vs **region** | A region is a geographic area. A zone is a failure domain inside it. | Two copies in one zone can fail together. Several zones still don't cover losing the whole region. |
| **Network reachability** vs **IAM permission** | Routes and firewalls decide whether packets arrive. Policies decide whether the request is allowed. | You widen a policy to fix a timeout, or open a route to fix "access denied." |
| **Trust policy** vs **permissions policy** | Trust: *who may take on the role*. Permissions: *what the role may do*. | The workload can't get the role, or gets it and can do the wrong things. |
| **Update in place** (`~`) vs **replacement** (`-/+`) | In place keeps the object and ID. Replacement makes a new object. | You approve data loss, or assume `~` means no downtime. |
| **Drift** vs **refactor** | Drift: the real object changed. Refactor: your code's addresses or layout changed. | You use `moved` for a console edit, or forget it after a rename. |
| **Remote backend** vs **state lock** | The backend shares state. The lock allows one run at a time. | Shared state without a lock can lose updates. |
| **Lock** vs **up-to-date code** | A lock orders the runs. Version control and review keep the code current. | A correctly locked run can still destroy a teammate's work. |
| **`count`** vs **`for_each`** | `count` identifies copies by number, `for_each` by key. | Removing a middle item with `count` shifts later addresses. |
| **Module** vs **environment** | A module is reusable code. An environment is a root with its own state. | Two "environments" sharing one state overwrite each other. |
| **`sensitive`** vs **write-only** | `sensitive` hides a value in displayed output. Write-only keeps it out of state and plans. | You think a hidden value isn't stored. |
| **Toleration** vs **selector** | A toleration permits a pod on a tainted node. A selector requires matching nodes. | A GPU job with only a toleration may land on an ordinary node. |
| **Busy CPU** vs **Pending pod** | Node autoscaling reacts to pods that can't be placed, not to busy CPU alone. | You wait for new nodes that never arrive. |

### Interleaved Practice Set

Write down your answer before opening each solution.

> [!question] 1. The tidy-up that wasn't  
> A teammate moves a node pool into a module called `cluster`. No settings change. The plan shows:
>
> - `aws_eks_node_group.workers` will be destroyed
> - `module.cluster.aws_eks_node_group.workers` will be created
>
> Why does Terraform propose this? What is the risk to running pods, and how do you fix it?

> [!check]- Answer & Why  
> **Why:** state identifies objects by address. The old address is gone from the configuration, and the new one is recorded nowhere. Terraform reads that as one destroy and one create.
>
> **Risk:** destroying the pool removes the nodes your pods run on. The two actions are at different addresses, and if nothing links them, no order is promised. The old nodes could go before new ones are ready. The create could also fail if the old pool still holds the name.
>
> **Fix:**
>
> 
>
```hcl
moved {
  from = aws_eks_node_group.workers
  to   = module.cluster.aws_eks_node_group.workers
}
```
>
> Plan again. A pure refactor should show `0 to add, 0 to change, 0 to destroy`. If changes remain, a value differs too, because `moved` does not hide that.

> [!question] 2. Two errors, one bucket  
> An app in a private subnet reads reports from object storage.
>
> - On Monday, its requests **time out**.
> - On Tuesday, after a fix, they return **AccessDenied**.
>
> A teammate proposes creating an access key, passing it through a `sensitive` Terraform variable, and setting it as an environment variable. What would you check, and what would you do instead?

> [!check]- Answer & Why  
> **Monday points to the network.** Check that there is a path to the storage service, such as a NAT route, and that firewall rules allow the traffic.
>
> **Tuesday points to identity.** The request now arrives but is refused. Check which principal the app is using, then look for a missing Allow or a matching Deny.
>
> **Instead of a key:** give the workload a role. Its trust policy names that workload, and its permissions policy allows only what it uses, such as reading objects under the `reports/` path.
>
> **Why not the key:** it is long-lived, and `sensitive` only hides it from display. If a resource stores the value, it can sit in plain text in state.

> [!question] 3. A zone goes dark  
> A cluster has three node pools, one per zone, each with minimum 1 and maximum 1. Each node has 4 CPU available to your app. The app runs 6 replicas, each requesting 1.5 CPU. Ignore other pods, and assume any replica can run in any zone.
>
> (a) One zone fails. After Kubernetes creates replacements for the lost pods, how many replicas can run?  
> (b) Will autoscaling help?  
> (c) An operator raises one surviving pool's maximum to 2 in the console. What might next week's plan show?

> [!check]- Answer & Why  
> **(a) Four.** Each node fits 2 replicas (3 CPU). A third would need 4.5 CPU. Two surviving nodes hold 4 replicas, so 2 are Pending.
>
> **(b) Not as configured.** The surviving pools are already at their maximum. Spreading across zones helps only if there is spare capacity, or room to add it.
>
> **(c)** If the console change still differs from the configuration, the plan proposes setting the maximum from 2 back to 1. This is drift. Applying it may remove the extra node, and if the zone is still down, 2 replicas become Pending again.
>
> Decide which value you want. If 2 is right, change the configuration and review a new plan.

> [!question] 4. Instant staging  
> To create staging, you copy the production folder, backend settings included. You change the instance sizes and names, run `init`, then `plan`. It shows several `-/+` lines. The backend supports locking. Are you safe to apply?

> [!check]- Answer & Why  
> **No.** The copy still points to production's state. Terraform is comparing your staging values with **production objects**, so applying would change or replace production.
>
> A lock doesn't help, because it only stops simultaneous runs.
>
> **Fix:** give staging its own root with a new, empty state (a different backend key or backend), then run `init` and `plan` again. You should see creates and no destroys. Also limit who can read each state, since reading it can reveal secrets.

### Novel Transfer Challenge

> [!question] The museum's night shift  
> A museum wants an AI model to tag newly scanned photographs every night.
>
> - Scans and tags must survive the loss of any machine.
> - The job needs a GPU for about an hour. GPU nodes are expensive.
> - The job must read scans and write tags, and nothing else in storage.
> - Staging and production should use the same design.
>
> A teammate's production plan includes the new GPU resources and also this:
>
> 
>
```text
# aws_db_instance.catalog must be replaced
-/+ resource "aws_db_instance" "catalog" {
      ~ storage_encrypted = false -> true # forces replacement
    }

Plan: 4 to add, 0 to change, 1 to destroy.
```
>
> Design the solution, then decide what to do about the plan.

> [!check]- Answer & Why  
> **Data:** keep scans and tags in object storage, not only on a node's disk. Make the job safe to rerun, so a failed night can be retried without corrupting results.
>
> **Compute:** use a separate GPU node pool with minimum 0 and a small maximum. The job pod needs:
>
> - a GPU request, so it is placed where a GPU is available
> - a toleration for the GPU pool's taint
> - a selector for the GPU pool
>
> When the pod is Pending and the pool's template would fit it, the pool can grow. After the job ends, the empty node can be removed. Check that your provider's autoscaler and GPU setup support growing from zero.
>
> **Scheduling:** something that keeps running, such as a Kubernetes CronJob, starts the job each night. Terraform declares infrastructure and then exits.
>
> **Access:** give the job one role through workload identity. Allow reads on the scan path and writes on the tag path only. Also check that the private nodes have a network route to storage and to wherever they pull images.
>
> **Environments:** write one module, call it from separate staging and production roots, and give each its own state.
>
> **The plan: do not apply it.** The `-/+` line destroys the catalog database and creates a new one. Creating a database again does not bring back its records.
>
> Separate the encryption change from the GPU work, so the new plan has no database destroy. Then treat encryption as a planned migration: pause writes, take a snapshot, make an encrypted copy, restore it, verify the data, and switch the app over. Bring Terraform's state and configuration into line with the new database, and review that plan before applying it.
>
> **The chapter in one habit:** for each piece, ask *what can fail, who may access it, what Terraform remembers, and what the next apply would destroy.*
