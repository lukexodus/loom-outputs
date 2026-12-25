---
deck: Learning::seceng_04_cloud_container_and_supply_chain_hardening
tags: [weave, ch05]
status: draft
---

Q: [Ch5 / Request Anatomy / Enforcement] A team removes the "Delete bucket" button from an internal console. Why might users still be able to delete the bucket?

A: The provider decides on the API request, and their credentials may still be allowed to send it through a CLI or script.

Extra: A button is only one client of the API, so hiding it changes no permission rule.

---

Q: [Ch5 / Request Anatomy / Principal] A developer's access key is copied to an attacker's laptop and used while still valid. Which principal does the provider see?

A: The same principal the developer's key identifies.

Extra: Authentication follows the presented credential, not the machine, although conditions may still examine where the request came from.

---

Q: [Ch5 / Request Anatomy / Metadata] Why can a compromised pod end up making cloud requests as its node?

A: If the node metadata endpoint is reachable, the pod may obtain the node's credential and present it as its own.

Extra: The requests then carry the node's permissions, whatever the pod was intended to do.

---

Q: [Ch5 / Policy Statements / Cross Product] One `Allow` lists `s3:GetObject` and `s3:PutObject`, with resources `reports/*` and `config/*`. The job only reads reports and writes config. What excess access results?

A: Writing to `reports/*` and reading from `config/*`.

Extra: Actions and resources are not paired by position, so separate statements are needed to keep only the two intended combinations.

---

Q: [Ch5 / Policy Statements / Resource Types] An action such as `ecr:GetAuthorizationToken` accepts no specific resource. How should you write its grant without widening other actions?

A: Put it in its own statement with `"Resource": "*"`, and scope the other actions separately.

Extra: A named resource will not match an action that has no resource type, while a shared `"*"` statement widens every action in it.

---

Q: [Ch5 / Policy Statements / Returned Data] Every name in a statement is exact. Why must you still ask what the returned data contains?

A: An allowed read may return a secret or credential that enables further requests.

Extra: Narrow scope limits which request is made, not what its result lets the holder do next.

---

Q: [Ch5 / Evaluation / Precedence] A broad `Deny` on `s3:*` and a narrow `Allow` on one exact object both apply to a read. What is the result, and why?

A: Denied, because any applicable `Deny` settles the request.

Extra: Statement order and specificity are not inputs to the decision.

---

Q: [Ch5 / Evaluation / Implicit vs Explicit Deny] How does adding an applicable `Allow` affect an implicitly denied request compared with an explicitly denied one?

A: It can permit the implicitly denied request, but it cannot override the explicit deny.

Extra: Implicit deny means nothing granted access, while explicit deny actively removes it.

---

Q: [Ch5 / Evaluation / Redundant Grants] You remove the `Allow` you found for an action, yet the request still succeeds. What policy cause should you check for?

A: Another applicable `Allow`, including one attached to the resource.

Extra: One surviving grant is enough if no deny or ceiling blocks it.

---

Q: [Ch5 / Evaluation / Container Boundary] An image scan is clean and the container is hardened. Why does this not reduce what its cloud credential can do?

A: Neither control changes the permission rules evaluated for requests made with that credential.

Extra: These controls may lower the chance of compromise, while IAM limits the consequences after it.

---

Q: [Ch5 / Wildcards / Pattern Boundary] Does `iam:*Role` match `iam:ListRoles`? Why?

A: No. The pattern must cover the whole name, and `ListRoles` ends in `Roles`, not `Role`.

Extra: Expand every wildcard against the action catalog instead of judging it by how it reads.

---

Q: [Ch5 / Wildcards / Drift] A wildcard policy is unchanged, but the service adds a matching action. Is the new action covered?

A: Yes, patterns are matched against the names that exist when the request is made.

Extra: Permissions can grow without a policy edit, so re-expand when a service or add-on changes.

---

Q: [Ch5 / Negation / Allow with NotAction] An `Allow` uses `"NotAction": "iam:*"` on `"Resource": "*"`. Does this statement block IAM actions?

A: No. It is silent on them, so another `Allow` can still grant them.

Extra: The statement does grant the non-IAM actions on all resources, which is usually far broader than intended.

---

Q: [Ch5 / Negation / Deny with NotAction] What does a `Deny` with `NotAction: s3:GetObject` do for `s3:GetObject`?

A: It only leaves that action untouched by this deny; a separate `Allow` is still required.

Extra: Negation changes which requests a statement applies to, never its `Effect`.

---

Q: [Ch5 / Conditions / Missing Key in Allow] An `Allow` uses `StringNotEquals` to exclude `env=prod`. What happens to this condition when the request has no `env` key?

A: It evaluates true, so the `Allow` can grant the request.

Extra: A missing value counts as "not equal", so require presence separately if the key must exist.

---

Q: [Ch5 / Conditions / Missing Key in Deny] A `Deny` uses `Bool` with `aws:MultiFactorAuthPresent: false`. Why can a long-term access key request slip past it?

A: The key is absent, so the plain `Bool` condition is false and the `Deny` does not apply.

Extra: `BoolIfExists` makes the deny apply when the value is false or missing.

---

Q: [Ch5 / Conditions / Null] How does a `Null` condition differ from `StringEquals`?

A: `Null` tests whether the key is present, while `StringEquals` compares its value.

Extra: With `Null`, `"true"` means the key must be absent and `"false"` means it must be present.

---

Q: [Ch5 / Conditions / Broader Allow] You add an IP condition to one `Allow`, but a second unconditional `Allow` covers the same request. What happens from an unapproved IP?

A: The request is still allowed by the second statement, assuming no deny or ceiling blocks it.

Extra: A condition narrows only its own statement.

---

Q: [Ch5 / Identity vs Resource Policy] A role's identity policy never mentions a bucket. Why is that not enough to conclude the role cannot read it?

A: The bucket's resource-attached policy may grant the access.

Extra: For a direct call, gather rules from both the caller and the target.

---

Q: [Ch5 / Trust Policy / Consent] A caller's identity policy allows `sts:AssumeRole` on a role whose trust policy does not admit that caller. Can the caller assume it?

A: No, the role's trust policy must admit the caller.

Extra: An identity allow cannot supply the role's consent.

---

Q: [Ch5 / Trust Policy / Direct Grant] You delete a caller's `AssumeRole` allow, but a same-account role trust policy names that exact principal. Is the path cut?

A: Not necessarily: the exact trust entry can grant assumption by itself.

Extra: Trusting the account as a whole differs, because the caller then also needs an identity-side allow.

---

Q: [Ch5 / Role Sessions / Revocation] You remove a principal from a role's trust policy. What happens to sessions it already holds?

A: They do not vanish; the change only stops new sessions through that entry.

Extra: Existing sessions need a deny that covers them, such as session revocation, or must be allowed to expire.

---

Q: [Ch5 / Escalation / Exact Names] A principal has exact-name grants to pass one admin role to Lambda, create a function, and invoke it. Why is this an escalation path despite having no wildcards?

A: The principal can run its own code with the admin role's permissions.

Extra: This assumes the role trusts Lambda; grants must be judged by what they achieve together.

---

Q: [Ch5 / Ceilings / Grant vs Boundary] A permission boundary allows `s3:DeleteObject`, but no policy grants it. Can the principal delete the object?

A: No. The boundary is a ceiling and grants nothing.

Extra: A request needs a grant and must also fit under each ceiling that applies to its path.

---

Q: [Ch5 / Ceilings / Silence] An identity policy grants an action, but an applicable organization guardrail does not allow it. What is the result?

A: Denied, because the request does not fit under the ceiling.

Extra: Silence in an applicable ceiling cuts an identity grant even without an explicit `Deny`.

---

Q: [Ch5 / Ceilings / Session Restriction] Why is a caller-supplied session restriction weak protection against the caller that assumes the role?

A: The caller can omit it on a new session and avoid that limit.

Extra: A limit that must always hold belongs somewhere the caller cannot drop or rewrite.

---

Q: [Ch5 / Ceilings / Session ARN Exception] In one AWS account, can a resource policy permit an action that the session's boundary does not list?

A: Yes, if it grants directly to the role session ARN.

Extra: This gets past the boundary's silence only; an applicable explicit deny still blocks it.

---

Q: [Ch5 / Ceilings / Guardrail Scope] A guardrail denies an action across the organization. Why must you still check which identity is calling?

A: Some identities are exempt from guardrails.

Extra: In AWS, service control policies do not restrict management account principals or service-linked roles.

---

Q: [Ch5 / Ceilings / Effective Permissions] A role's effective set excludes reading a secret directly. Why might it still be able to reach that secret?

A: An allowed action may let it obtain or control a stronger identity that can read it.

Extra: An effective set lists direct requests, not everything that can follow from them.

---

Q: [Ch5 / Decision Trace / Deny First] In a hand trace, you find an applicable explicit `Deny`. Do you need to find a grant before deciding?

A: No. The request is denied.

Extra: No grant can override it, although noting other gates still helps show what would remain if the deny were removed.

---

Q: [Ch5 / Decision Trace / Expected Results] Why should expected allow and deny results come from the job and its invariants rather than from the policy?

A: Expectations copied from the policy reproduce its mistakes and cannot expose them.

Extra: The table tests what the policy should do, not merely what it says.

---

Q: [Ch5 / Decision Trace / Expected Deny] A new policy lets the application do its job. What kind of test is still missing?

A: Expected-deny requests that probe access the job should not have.

Extra: Success on required requests cannot reveal excess permission.

---

Q: [Ch5 / Decision Trace / Saving Gate] An expected-deny row passes only because of a session restriction. Why record that?

A: The same request may be allowed in a session created without the restriction.

Extra: A passing result is durable only if the gate that produced it is always present.

---

Q: [Ch5 / Decision Trace / Regression] You edit one statement to fix a failing row. Why rerun the whole table?

A: The edit may change other requests, breaking an expected allow or opening an expected deny.

Extra: A passing table still says nothing about requests you never listed.
