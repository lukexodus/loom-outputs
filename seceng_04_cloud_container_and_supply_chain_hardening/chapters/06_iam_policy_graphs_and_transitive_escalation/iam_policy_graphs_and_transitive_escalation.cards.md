---
deck: Learning::seceng_04_cloud_container_and_supply_chain_hardening
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / Drawing the Policy Graph] An identity's own policy grants nothing on a bucket. Why can you still not conclude it has no access?

A: A policy attached to the bucket may grant it access, creating a can-control edge.

Extra: Edges come from evidence on either side; denies and ceilings still apply to the final verdict.

---

Q: [Ch06 / Drawing the Policy Graph] What separates a **can-control** edge from a **can-become** edge?

A: Can-control acts on a resource as yourself; can-become lets you act as another identity.

Extra: After a can-become edge, evaluate requests with the new identity's documents.

---

Q: [Ch06 / Drawing the Policy Graph] A user has an explicit Deny on `s3:GetObject` but can assume a role that allows it. Why can the user's Deny fail to stop the read?

A: The read is made by the role session, which the user's identity policy does not govern.

Extra: A Deny on the role, the resource or an applicable ceiling could still block it.

---

Q: [Ch06 / Drawing the Policy Graph] A role's trust policy names Alice's exact ARN in the same account. You remove Alice's `sts:AssumeRole` allow. Can the edge survive?

A: Yes. The trust policy's direct grant to her ARN can be enough by itself.

Extra: Naming only the account principal is different: Alice then also needs an identity-policy allow.

---

Q: [Ch06 / Role Chains and Reachability] In a reachability search, you have just found one path to the target. Why continue?

A: Other paths may survive the fix or reach further damage.

Extra: Stop only when the worklist is empty.

---

Q: [Ch06 / Role Chains and Reachability] A reached identity can read a secret but has no permission on the production database. What must you check before ruling out database access?

A: Which credential the secret holds, and what that credential's owner can do.

Extra: Reading a credential can be a can-become edge.

---

Q: [Ch06 / Role Chains and Reachability] Your search finds a new edge into an already expanded role. Do you record it, expand the role again, or both?

A: Record the edge, but do not expand the role again.

Extra: The extra edge is another route that a fix may need to cut; if the role's permissions later change, rescan it.

---

Q: [Ch06 / Edges Through Compute] Why can `iam:PassRole` plus permission to create a Lambda function escalate privilege even when the role's trust policy does not name the caller?

A: The caller chooses the code, and Lambda, which the role trusts, runs it as that role.

Extra: The attacker also needs the function to run, through an invocation or trigger.

---

Q: [Ch06 / Edges Through Compute] How does replacing code on an existing role-bearing function differ from launching a new one with a chosen role?

A: Replacing code uses a role already attached, so it does not need `iam:PassRole`.

Extra: Deploy permission is as risky as what the attached role can do.

---

Q: [Ch06 / Edges Through Compute] A developer deploys code that calls S3 at run time. The developer lacks S3 access; the compute role has it. Which identity is evaluated?

A: The compute role.

Extra: Authorship of the code does not travel with the API request.

---

Q: [Ch06 / Edges That Rewrite the Rules] You may create a new version of a customer managed policy attached to your role and set it as default. What can you gain?

A: Any permission you write into it, within explicit denies and permission ceilings.

Extra: `iam:CreatePolicyVersion` can set the new version as default in the same request.

---

Q: [Ch06 / Edges That Rewrite the Rules] A user may edit one exactly named policy that is not attached to their own identity. What must you inspect before calling this low risk?

A: Which identities use the policy, and whether the user can become any of them.

Extra: A narrow `Resource` ARN can still control a powerful role.

---

Q: [Ch06 / Edges That Rewrite the Rules] Contrast a **policy write** with a **trust write** on a role.

A: A policy write changes what the role can do; a trust write changes who can become it.

Extra: Either can create escalation, so trace who benefits from the changed rule.

---

Q: [Ch06 / Edges That Rewrite the Rules] Mallory may call `iam:CreateAccessKey` only on user Ops. Why does this expand Mallory's reach?

A: She receives a new secret key and can authenticate as Ops.

Extra: The request must succeed first; for example, an IAM user can hold at most two access keys.

---

Q: [Ch06 / Cross-Account Trust] A vendor serves many customers through one role. Why can trusting that role alone create a confused deputy?

A: Another customer may steer the vendor into using its legitimate access on your resources.

Extra: The trust test identifies the deputy but not whom it is acting for.

---

Q: [Ch06 / Cross-Account Trust] For `sts:ExternalId` to stop one vendor customer steering access to another, who must assign and attach the value?

A: The vendor assigns a unique value per customer and attaches the correct one; your trust policy requires it.

Extra: If customers can choose which ID the vendor sends, the binding fails.

---

Q: [Ch06 / Cross-Account Trust] A condition uses `StringEqualsIfExists` to check the intended caller. What happens when the condition key is absent?

A: The condition passes.

Extra: Write a deny test that omits the key, not only one with the wrong value.

---

Q: [Ch06 / Cross-Account Trust] A trust policy names another account's root ARN. Who decides which identities there may use this trust?

A: The trusted account, through its own permission policies.

Extra: The account principal does not mean only the root user.

---

Q: [Ch06 / Pod to Cloud Role] Why does restrictive Kubernetes RBAC not limit what a pod can do with stolen node-role credentials?

A: RBAC governs the Kubernetes API; IAM authorizes the cloud API request.

Extra: Review both graphs and the points where one leads into the other.

---

Q: [Ch06 / Pod to Cloud Role] An EC2 metadata response hop limit is 1. Which kind of pod can still reach the metadata service as the node does?

A: A pod using the host network.

Extra: It avoids the extra network hop that blocks ordinary pod networking.

---

Q: [Ch06 / Pod to Cloud Role] A workload now has its own cloud role through its service account. Why must you still test metadata access?

A: Adding a workload identity does not itself block the node's identity.

Extra: Test that metadata access fails and that the workload's intended calls still succeed.

---

Q: [Ch06 / Pod to Cloud Role] You may create pods in a namespace containing a cloud-mapped service account. Why can this grant cloud access?

A: You may run your code under that service account and receive its cloud identity.

Extra: Admission controls that restrict service account choice can cut this edge.

---

Q: [Ch06 / No Wildcards] A policy condition requires tag `team=ops`, but the role currently has `team=dev`. What question decides whether the edge is reachable?

A: Can the attacker, directly or through another identity, change the value to `ops`?

Extra: A currently false condition is a precondition to search, not automatically a permanent block.

---

Q: [Ch06 / No Wildcards] Identity A can only update a function's code; identity B can only invoke it. Why can their separate permissions still combine?

A: A changes persistent state, and B's later invocation runs that changed code.

Extra: Permissions required by one API request must instead all apply to that request's caller.

---

Q: [Ch06 / No Wildcards] During a search, you gain a new identity after rejecting an earlier edge. What must you do with that rejection?

A: Recheck it from the new identity.

Extra: A different principal or changed state can satisfy what previously failed.

---

Q: [Ch06 / Cut Paths] You add a Deny to the final action on the starting user. What kind of route can bypass it?

A: One where the user becomes another principal that makes the request.

Extra: Place each cut according to who makes the request on that route.

---

Q: [Ch06 / Cut Paths] Why derive a role's replacement permissions from required calls instead of deleting grants until the application breaks?

A: A working application does not show that the remaining grants are all needed or safe.

Extra: Test the required calls, then search reachability again.

---

Q: [Ch06 / Cut Paths] After a change, all required application calls succeed. What must you still test for each former attack route?

A: That the request cutting the route is denied.

Extra: Positive tests show function; negative tests show the cut, and both depend on the recorded policy version and assumptions.

---

Q: [Ch06 / Cut Paths] A compromised workload runs in a privileged container. Why add the node's cloud identity to the search's starting set?

A: The container may reach the host and use the node's identity.

Extra: Containers share the host kernel, so a container is not by itself a firm identity boundary.
