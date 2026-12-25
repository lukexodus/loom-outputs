---
deck: Learning::seceng_04_cloud_container_and_supply_chain_hardening
tags: [weave, ch04]
status: draft
---

# [Unverified] This label covers the entire file. The cards come from your unit anchors, and I did not re-check them against Kubernetes documentation or a live cluster. [Inference] marks my own deductions.


Q: [Ch04 / Reading a PodSpec] `kubectl apply` reports `created`, but no process is running. Why is that not a contradiction?
A: `created` means the object was stored. It does not mean the object is running.
Extra: Node assignment, the node agent and the container runtime all come after storage.

---

Q: [Ch04 / Pod vs Container] Container A listens on `localhost:8080`. Why can container B in the same pod reach it?
A: The containers in a pod share a network namespace.
Extra: A pod is not one container, because other views stay separate.

---

Q: [Ch04 / Cluster vs Kernel Namespace] A team calls a workload sandboxed because it has its own cluster namespace. What is wrong?
A: A cluster namespace scopes object names and adds no kernel boundary.
Extra: A kernel namespace changes what processes can see, while a cluster namespace organizes API objects.

---

Q: [Ch04 / securityContext] A non-root container adds a capability, but its ordinary binary cannot use it. Why?
A: `execve` of an ordinary file by a non-root UID leaves the permitted and effective sets empty.
Extra: `capabilities.add` edits the runtime's list, which is not the same as giving the process usable authority.

---

Q: [Ch04 / Non-root Gate] An image defaults to UID 0, and the manifest adds only `runAsNonRoot: true`. What happens?
A: [Inference] The container is refused at start.
Extra: `runAsNonRoot` checks the identity, while `runAsUser` sets it.

---

Q: [Ch04 / Privilege Escalation] A non-root container keeps the default capability list and allows escalation. Why does a set-user-ID root binary matter?
A: Running it can give capabilities back from the bounding set.
Extra: A non-root starting UID does not by itself empty the bounding set.

---

Q: [Ch04 / Escalation Controls] How does `allowPrivilegeEscalation: false` differ from `capabilities.drop`?
A: The first sets `no_new_privs` to block gains through `execve`, while the second removes listed capabilities.
Extra: Setting `no_new_privs` does not take away capabilities already held.

---

Q: [Ch04 / Field Override] The pod sets UID 1000 and GID 3000, and a container sets only `runAsUser: 2000`. What UID and GID apply?
A: [Inference] UID 2000 and GID 3000.
Extra: Container values override pod values one field at a time.

---

Q: [Ch04 / Read-only Root] An app fails to write its cache after `readOnlyRootFilesystem: true`. What fix keeps the control?
A: [Inference] Mount an explicit writable volume at the cache path.
Extra: That mount remains a place where an attacker can plant files.

---

Q: [Ch04 / Seccomp Default] A manifest has no seccomp field. What must you check on the node before saying which filter applies?
A: Whether the node sets `seccompDefault: true`.
Extra: Without it, the absent field means `Unconfined`; with it, the fallback is the runtime's default.

---

Q: [Ch04 / Localhost Profile] A `Localhost` profile path is valid on one node, but the pod lands on a node without that file. What results?
A: `CreateContainerError`.
Extra: The manifest refers to the file and does not deliver it to the node.

---

Q: [Ch04 / Custom Seccomp] A custom profile allows every call except one. Why can it be weaker than `RuntimeDefault`?
A: [Inference] It replaces the default, so calls the default blocked may now be allowed.
Extra: A custom profile is not layered on top of the runtime's profile.

---

Q: [Ch04 / Seccomp Evidence] A process shows `Seccomp: 2`. What has this not established?
A: How strict the filter is.
Extra: The value shows only that a filter exists.

---

Q: [Ch04 / Privileged vs Seccomp] A privileged container specifies `RuntimeDefault`. What seccomp confinement does it get?
A: None, because it is unconfined.
Extra: `privileged` overrides what the seccomp field appears to promise.

---

Q: [Ch04 / Runtime Socket] Why does mounting a runtime socket read-only not make it safe?
A: [Inference] A permitted connection can still send requests to the runtime, even though the mount is read-only.
Extra: A runtime socket you may connect to gives control of the node.

---

Q: [Ch04 / Host Network] A non-root container has all capabilities dropped and uses `hostNetwork: true`. What node exposure remains?
A: It can reach services listening on the node's localhost.
Extra: Connecting needs no special privilege, though the service may still require authentication.

---

Q: [Ch04 / Reach and Authority] A non-root pod mounts a host directory holding a credential its UID can read. Why is non-root not enough?
A: [Inference] The mount provides reach, the file permission provides authority and the credential provides value.
Extra: Together these three form a path, so at least one must be cut.

---

Q: [Ch04 / Automount] With `automountServiceAccountToken: false`, can a pod still receive a token?
A: Yes, through a token volume written explicitly into the manifest.
Extra: The setting removes automatic delivery, not the pod's identity.

---

Q: [Ch04 / Copied Token] An attacker has copied a pod-bound token. Why does disabling automount not help, and what revokes it?
A: Automount affects delivery only; deleting the pod the token is tied to revokes it.
Extra: A copied credential no longer depends on the file in the container.

---

Q: [Ch04 / RBAC Union] A subject is bound to both a read-only role and an editor role. Why can it still edit?
A: Permissions from all matching bindings are added together.
Extra: No RBAC object can subtract from another, so remove or shrink a binding or rule.

---

Q: [Ch04 / RBAC Scope] A `RoleBinding` in `dev` grants a `ClusterRole` to an account in `ops`. Where does this grant apply?
A: [Inference] To namespaced resources in `dev`.
Extra: The binding sets the reach, not the account's home or the word "Cluster".

---

Q: [Ch04 / RBAC Rules] One rule lists resources `pods, secrets` and verbs `get, delete`. Can the subject delete Secrets once bound?
A: [Inference] Yes, within the binding's scope.
Extra: The lists grant every combination and do not pair up by position.

---

Q: [Ch04 / Indirect Secret Access] A subject can create Deployments but has no `get` on Secrets. How might it still read one in that namespace?
A: [Inference] Create a pod template that mounts the Secret and runs code that reads it.
Extra: Workload write lets you run chosen code with what the namespace can supply.

---

Q: [Ch04 / Pod Identity] Why can a pod you create hold more API rights than you do?
A: Its spec can choose a service account that has wider grants.
Extra: The pod's token carries that account's rights, not its creator's.

---

Q: [Ch04 / Admission Timing] `restricted` enforcement is added to a namespace that already runs non-compliant Pods. What happens to them?
A: They keep running.
Extra: Admission gates write requests and is not a cleanup process for running Pods.

---

Q: [Ch04 / Admission and Deployments] A Deployment is accepted, but its Pods never appear. How can Pod Security enforcement explain this?
A: The template violates the level, so the Deployment is stored while its Pods are refused.
Extra: Check the controller's events, not only the result of `apply`.

---

Q: [Ch04 / Restricted Boundary] A Pod passes `restricted`. Why can you not conclude that its root filesystem is read-only?
A: `restricted` does not require or judge that setting.
Extra: An admission level checks a defined set of fields, not all hardening.

---

Q: [Ch04 / Admission Exemptions] A manifest that should fail draws no rejection, warning or audit record. What configuration should you check?
A: [Inference] Whether the request is exempt from admission.
Extra: Exempt requests skip enforce, warn and audit.

---

Q: [Ch04 / Two-sided Network Policy] A's egress permits B, but B is ingress-isolated with no rule permitting A. Can A connect?
A: [Inference] No.
Extra: Pod-to-pod traffic needs permission from both source egress and destination ingress.

---

Q: [Ch04 / Additive Policies] One policy default-denies a pod's egress, and another allows DNS. Why does DNS still work?
A: Allows from all selecting policies add together.
Extra: Default-deny isolates the pod but does not override a matching allow.

---

Q: [Ch04 / Ports Without Peers] An egress rule lists TCP port 80 and has no `to`. Does it protect a metadata endpoint on port 80?
A: [Inference] No, because it permits every destination on that port.
Extra: Restricting the port does not restrict the peer.

---

Q: [Ch04 / Policy Enforcement] A correct-looking NetworkPolicy is stored, but traffic does not change. What platform assumption should you test?
A: That the networking layer actually implements NetworkPolicy.
Extra: API storage is not proof of enforcement.

---

Q: [Ch04 / Negative Probes] A non-root process gets `Permission denied` writing under `/etc`. Why does this not prove `/` is read-only?
A: Ordinary file permissions could have caused the refusal.
Extra: [Inference] Probe a path that the UID could write if the control were absent.

---

Q: [Ch04 / Verification] The hardened app applies cleanly and passes its functional test. What kind of evidence is still missing?
A: Negative probes showing that the intended refusals happen.
Extra: A positive test checks that needs are met, not that extra access is blocked.

---

Q: [Ch04 / Least Privilege] Your application never calls the Kubernetes API. What should happen to its automatic service account token?
A: [Inference] Disable automounting, then confirm that no token was added explicitly.
Extra: Every credential and grant should trace to a written need.
