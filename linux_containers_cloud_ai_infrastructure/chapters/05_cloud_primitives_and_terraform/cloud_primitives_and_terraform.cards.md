---
deck: Learning::linux_containers_cloud_ai_infrastructure
tags: [weave, ch05]
status: draft
---

Q: [Cloud Building Blocks / Failure domains] You run two replicas of a service in the same availability zone. Why can one incident still take down both?

A: They share a failure domain.

Extra: Extra copies protect only against failures they don't share, and spreading across zones does not by itself cover a region-wide failure.

---

Q: [Cloud Building Blocks / Dependencies] The app has replicas in zones A and B, but its only database is in A. Zone A fails. Why can't the surviving replica do its job?

A: The data it depends on was only on the failed side.

Extra: Redundancy has to cover every required dependency, not only the compute.

---

Q: [Cloud Building Blocks / Failover] A database standby is promoted successfully, but the app keeps erroring. What client-side cause should you suspect?

A: It is still using the old name resolution or old connections.

Extra: A healthy server-side failover is incomplete until clients re-resolve and reconnect.

---

Q: [Cloud Building Blocks / Failover capacity] Three equal servers each run at 70% of capacity and share load evenly. One fails. Can the other two absorb it?

A: No. Each would need 105%.

Extra: Total load stays the same while fewer machines carry it, so spare capacity must exist before the failure.

---

Q: [Cloud Building Blocks / Single VM] Why does automatic VM recovery not make a single VM highly available?

A: It restarts the one copy; no second copy serves while that happens.

Extra: Recovery shortens an outage, while redundancy aims to keep service running through one.

---

Q: [Cloud Building Blocks / Managed services] "It's a managed database, so it survives a zone failure." What is wrong with this reasoning?

A: Managed does not set the resilience level; you still choose it.

Extra: The provider operates more of the software, but check which redundancy option is actually configured.

---

Q: [Cloud Building Blocks / Subnets] What routing difference separates a private subnet with outbound internet access from an isolated subnet?

A: The private subnet has a route through NAT; the isolated one has no route to the internet.

Extra: NAT lets workloads start outgoing connections without accepting unsolicited incoming ones.

---

Q: [Cloud Building Blocks / Object storage] How does changing one line in an object usually differ from changing one line in a file on a VM's disk?

A: You upload a replacement object rather than editing the line in place.

Extra: Objects are addressed by bucket and key over HTTP; ranged reads or appends depend on the service.

---

Q: [Cloud Identity / Trust policy] A workload is refused when it tries to assume a role. Which of the role's policies answers "may this principal wear it?"

A: The trust policy.

Extra: Also check its conditions and, where required, the caller's own permission to assume the role.

---

Q: [Cloud Identity / Permissions policy] A workload assumes its role successfully but gets AccessDenied on an upload. Which side of the role should you inspect first?

A: Its permissions: the allowed actions and resource paths.

Extra: Passing the trust check grants the identity, not every action; other deny rules can also apply.

---

Q: [Cloud Identity / Evaluation] One statement allows a request and another matching statement denies it. What happens?

A: It is refused.

Extra: An explicit Deny overrides an Allow, and with no matching Allow the default is also refusal.

---

Q: [Cloud Identity / Network vs IAM] A VM can open a connection to a storage API, yet its read is rejected. Why is that consistent?

A: Network reachability and IAM permission are separate checks.

Extra: A route gets the request there; policy decides whether it is carried out.

---

Q: [Cloud Identity / Workload identity] Why should a workload borrow a role instead of holding a long-lived key in an environment variable?

A: It gets short-lived credentials, so there is no standing key to store, leak or forget.

Extra: A platform-issued signed token proves which workload is asking and is exchanged for those credentials.

---

Q: [Cloud Identity / Blast radius] A leaked credential expires in one hour but has administrator rights. Why is "it's temporary" not enough?

A: Short lifetime limits the time for abuse, not the damage possible within it.

Extra: Narrow scope limits damage, and trust conditions limit who can obtain credentials.

---

Q: [Cloud Identity / Design transfer] A build job only needs to upload artifacts to one bucket prefix. What access design should you give it?

A: Its own role, proven by a platform-issued token, allowing only the required upload actions on that prefix.

Extra: Restrict the trust side to that job too, or another workload could borrow the same role.

---

Q: [Terraform / References] A subnet needs its network's ID. Why reference the network's attribute instead of pasting the ID?

A: The reference supplies the current value and creates the ordering dependency.

Extra: A typed ID gives Terraform no dependency edge and can go stale.

---

Q: [Terraform / Ordering] Resource A appears above resource B in the file, with no dependency path between them. Will A be created first?

A: There is no guarantee.

Extra: Order comes from the dependency graph, not file position or the plan's listing.

---

Q: [Terraform / Hidden dependencies] B must wait for A, but B uses none of A's attributes. How do you express the order?

A: Add `depends_on = [A's address]` to B.

Extra: Prefer a real attribute reference when one exists, and reserve `depends_on` for hidden dependencies.

---

Q: [Terraform / Initialization] You add a new provider to a configuration that already works. What must you run before planning?

A: `terraform init`.

Extra: A new folder, new module or changed backend also calls for initialization.

---

Q: [Terraform / Execution model] An object is deleted an hour after a successful apply. Why doesn't Terraform restore it right away?

A: Terraform is not running; it acts only when a command is run.

Extra: A later plan can detect the missing object and propose creating it again.

---

Q: [Terraform / Partial failure] An apply creates two resources, then fails on the third. What should you assume about the first two?

A: They still exist; there is no automatic rollback.

Extra: Fix the cause, plan again and read what remains to be done.

---

Q: [State / Purpose] What lets Terraform know that a resource block refers to an existing real object rather than one to create?

A: State maps the block's resource address to the real object's ID.

Extra: An address with no state record is planned as a create, even if a similar object already exists.

---

Q: [State / Unmanaged objects] Someone creates an extra server by hand that is not in state. Why doesn't your plan propose destroying it?

A: Terraform is not tracking it.

Extra: A clean plan says nothing about unmanaged objects; import one to bring it under management.

---

Q: [State / Drift] A managed setting is changed in the cloud console, while your configuration stays the same. What will the next plan usually propose?

A: Changing it back to the configured value.

Extra: To keep the console change, update the configuration before applying.

---

Q: [Reading a Plan / Symbols] What distinguishes `~` from `-/+` in what happens to the real object?

A: `~` updates the same object; `-/+` replaces it by destroying and creating.

Extra: With `create_before_destroy`, the replacement appears as `+/-`.

---

Q: [Reading a Plan / Downtime] Why is a plan containing only `~` changes not proof of zero downtime?

A: An in-place update can still restart or disrupt the service.

Extra: `~` describes object identity, not availability.

---

Q: [Reading a Plan / Replacement] A plan shows `-/+` on a database you expected to update. What should you locate in its diff?

A: The attribute marked as forcing replacement.

Extra: Before approving, also establish what data and service the old object holds, since recreation does not restore data.

---

Q: [Reading a Plan / Renaming] You rename a resource block but want to keep the same real object. What prevents a destroy and create?

A: A `moved` block from the old address to the new one.

Extra: State identifies objects by address, so an unexplained rename looks like one removal and one addition.

---

Q: [Shared State / Separate copies] Two operators apply the same code with separate state files. Why can this create duplicate infrastructure?

A: Neither state records the other operator's objects.

Extra: Sharing code does not share the mapping to real objects.

---

Q: [Shared State / Locking] Why can two concurrent runs against shared state, without a lock, leave real objects untracked?

A: One run's state write can overwrite the other's (a lost update).

Extra: Don't rely on the `serial` counter as a lock; it did not prevent this in your lab run.

---

Q: [Shared State / Stale code] You hold the state lock, but your checkout lacks a teammate's newly applied resource. Why is apply still dangerous?

A: Your plan may destroy that resource because it is in state but missing from your code.

Extra: A lock serializes runs; it does not make your configuration current.

---

Q: [Shared State / Lock boundary] Why can the cloud resources change while Terraform holds the state lock?

A: The lock coordinates Terraform state access; it does not lock the cloud objects.

Extra: Console changes can still cause drift, and `-lock=false` bypasses the lock itself.

---

Q: [Secrets / State access] Why should permission to read state or a saved plan be treated as permission to read secrets?

A: Those files can contain secret values in plain text.

Extra: Hiding a value in terminal output, as `sensitive = true` does, does not remove it from these files.

---

Q: [Secrets / Write-only arguments] You change the value behind a write-only argument. Why might Terraform propose no update?

A: It does not store the old value, so it cannot detect the change.

Extra: Providers commonly pair it with a version argument that you change to trigger an update; the secret still needs protection elsewhere.

---

Q: [Shared State / Failed save] An apply changes infrastructure but cannot save state to the remote backend. Why must you preserve the local fallback file?

A: It may hold the only record of the changes just made.

Extra: Protect `errored.tfstate` like any state and carefully push it back before further applies.

---

Q: [Variables and Modules / Reuse] You need a second copy of a stack that differs only in size and name. What code structure fits?

A: One module called with different variable values.

Extra: This shares the definition while letting each copy vary; separate environments still need separate state.

---

Q: [Modules / count vs for_each] You remove the middle item from a list that drives `count`. Why can later resources change or be replaced?

A: Their indexes shift, so their values move to different resource addresses.

Extra: `for_each` with stable names avoids this; removing only the last item would hide the problem in a test.

---

Q: [Modules / Refactoring] You moved resources into a module without intending any infrastructure change. What plan counts should you require?

A: `0 to add, 0 to change, 0 to destroy`.

Extra: Missing or wrong `moved` mappings commonly show up as destroy and create pairs.

---

Q: [Modules / moved boundary] You add a correct `moved` block and also edit a resource setting. Will `moved` hide the setting change?

A: No. It maps the address, and the setting is still compared.

Extra: Keeping refactors separate from behavior changes makes an unexpected diff easier to spot.

---

Q: [Environments / State isolation] You copy the production directory to make staging but keep the same backend key. Why can a staging apply damage production?

A: Both directories operate on the same state.

Extra: A new environment needs its own root and new, empty state; a different folder name is not isolation.

---

Q: [Node Pools / Scale-up] Nodes show high CPU use, but every pod is scheduled. Why might node autoscaling add nothing?

A: There are no unplaceable Pending pods to make room for.

Extra: A pod autoscaler may add replicas, which can then trigger node scale-up if they don't fit.

---

Q: [Node Pools / Pod fit] A pod requests more memory than any pool's node template can offer. Why won't autoscaling help?

A: Adding more of those nodes would still not let the pod fit.

Extra: A pool maximum or quota can also block growth when the template itself is suitable.

---

Q: [Node Pools / Scale-down] A node has low actual CPU use but high total pod requests. Why might it stay?

A: Scale-down considers requested capacity, not only measured use.

Extra: Its pods must also be movable elsewhere.

---

Q: [Node Pools / Placement] A GPU pod tolerates the GPU pool's taint but lands on a general node. What was missing?

A: A node selector (or required node affinity) targeting the GPU pool.

Extra: A toleration permits placement on tainted nodes but does not attract the pod to them.

---

Q: [Node Pools / Placement] A pod selects the GPU pool but lacks a toleration for its `NoSchedule` taint. What happens?

A: It stays Pending.

Extra: The selector restricts where it may go, and the taint keeps it out of that destination.

---

Q: [Node Pools / Managed control plane] A single-replica application runs on a managed cluster. Why can it still be fragile?

A: Managing the control plane does not give the workload redundancy.

Extra: Replica count, placement and recovery behavior remain design choices for you.
