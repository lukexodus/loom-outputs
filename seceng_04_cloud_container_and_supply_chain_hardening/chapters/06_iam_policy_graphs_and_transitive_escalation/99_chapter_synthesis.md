## Chapter 6 Synthesis: IAM Policy Graphs and Transitive Escalation

**[Unverified] This label covers the whole response.** I built this study sheet from your unit anchors and my general knowledge of AWS and Kubernetes. The scenarios, names and account numbers are invented, and I cannot verify this against current documentation or a live environment.

**Check these words before you start.** If any is unclear, review it first, because every problem below depends on them.

| Term | Plain meaning |
| --- | --- |
| Identity | Something that can make requests, such as a user or a role |
| Trust policy | The document on a role that says who may become it |
| Edge | One proven step: "A can become B" or "A can control B" |
| Ceiling | A limit that grants nothing, such as a permissions boundary or an organization-wide service control policy (SCP) |

### Cross-Unit Mental Model Map

Read it from top to bottom. You pick where an attacker starts, follow every edge until nothing new appears, then cut the routes to protected targets and prove the cuts.

```mermaid
flowchart TD
    S["Start identities: leaked key, pod, node, outside principal"] --> W["Worklist: expand each identity once"]
    W --> B["Can-become: assume a role, write trust, get a credential"]
    W --> C["Can-control: identity policy, resource policy, policy write"]
    W --> K["Through compute: pass, launch or replace code"]
    B --> N["New identity reached"]
    K --> N
    C --> X["State changed: tag, code, policy or trust"]
    X --> Q["Recheck conditions and blocked edges"]
    X --> K
    X --> B
    Q --> N
    N --> W
    W -->|"worklist is empty"| T{"Any protected target reached?"}
    T -->|"yes"| F["Cut every route"]
    F --> S
    T -->|"no"| E["Record version, assumptions, allowed calls, denied probes"]
```

The arrow from "Cut every route" back to the start matters: after a fix, you search again.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **Can-become** vs **can-control** | The actor gets to act as another identity | The actor gets to act on a resource | You miss that controlling a function or policy can lead to becoming a role |
| **Identity policy** vs **trust policy** | Asking what this identity may request | Asking who may become this role | You remove a grant while the trust policy still names the exact caller |
| **Assume** vs **pass** a role | The caller receives the role's credentials | The caller hands the role to a service | You read only the trust policy and miss a route through compute |
| **Launch** vs **replace** | The actor creates new compute and chooses its role | The compute already has a role and the actor changes its code | You block `PassRole` and think replacement is blocked too |
| **Explicit Deny** vs **removing an Allow** | A matching request by that principal must be refused | A grant is not needed at all | A Deny misses another role's session, and a removed Allow misses other sources of access |
| **Cluster rules (RBAC)** vs **cloud rules (IAM)** | The request goes to the Kubernetes API | The request goes to the AWS API | "The pod has few cluster rights" hides a powerful cloud role |
| **Blocking node metadata** vs **shrinking the node role** | Stopping ordinary pods from fetching node credentials | Limiting damage if the node itself is taken over | A host-network pod or node escape still gets a powerful role |
| **Caller binding** vs **account trust** | A shared outside service must prove which customer it serves | You mean to let that account decide which of its identities call | The outside service can be steered into using your role for someone else |

### Interleaved Practice Set

Try each one on paper before opening the answer. For every arrow you draw, write the evidence beside it.

> [!question] Problem 1: The denied secret
>
> - User `dana` may assume `build-helper`. She has an explicit Deny on reading the secret `prod/db`.
> - The trust policy of `build-helper` admits her own account.
> - `build-helper` may update the code of the function `nightly-report`.
> - `nightly-report` runs every night as `report-runner`, which may read `prod/db`.
>
> A teammate proposes adding the same Deny to `build-helper`. Can `dana` still get the secret?

> [!check]- Answer & Why  
> Yes, assuming no other control blocks the route and the function can send data out.
>
> 1. `dana` becomes `build-helper`. Her policy allows the call and the trust policy admits her account.
> 2. `build-helper` replaces the function's code. No `PassRole` is needed, because the role is already attached.
> 3. The schedule runs the code, so `dana` needs no permission to invoke it.
> 4. The code reads the secret as `report-runner`.
>
> Neither Deny applies, because the request for the secret comes from `report-runner`. Cut an earlier edge: remove the code-update permission, or stop `dana` from becoming `build-helper`. Then show that the former request is denied and the nightly report still runs.

> [!question] Problem 2: The well-behaved CI job
>
> - A CI job may create pods in namespace `ci`. No admission rule (a cluster check that rejects unsafe pods) limits host settings.
> - The job's own cloud role is tiny.
> - Nodes require IMDSv2 with a hop limit of 1.
> - The node role may assume `deployer`, and the trust policy of `deployer` names the node role's exact ARN.
> - `deployer` may create new versions of the policy `app-base`, which is attached to `deployer`.
>
> The proposed fix is to delete the assume permission from the node role. Is the job's author contained, before or after the fix?

> [!check]- Answer & Why  
> No, in both cases, assuming no ceiling blocks a step.
>
> 1. The author creates a pod with `hostNetwork: true`. The hop limit of 1 does not stop it.
> 2. The pod gets the node role's credentials.
> 3. The node role assumes `deployer`. In the same account, a trust policy naming its exact ARN is enough, so deleting the node's grant does not cut this edge.
> 4. `deployer` creates a more powerful version of `app-base` and sets it as the default.
>
> The result can be administrator-level access, with no wildcard in the starting policies.
>
> [Inference] A sound fix has three layers: remove the node role from the trust policy and drop its grant, remove the policy-version permission unless a required task needs it, and reject host-network and privileged pods. Probe each one, and confirm that image pulls still work.

> [!question] Problem 3: The helpful scanner
>
> - Your role `scanner-access` trusts vendor account `999988887777`.
> - The condition is `StringEqualsIfExists` on `sts:ExternalId`, with value `cust-8f2`.
> - The role may read `finance-exports` and write to the bucket `ops-scripts`.
> - A nightly task downloads a script from `ops-scripts` and runs it as `ops-admin`.
>
> What happens to a request with no external ID? How far can a vendor-side caller reach? What would you test after fixing it?

> [!check]- Answer & Why  
> **No external ID:** the condition passes, because the key is absent and `IfExists` accepts that. A wrong ID is refused.
>
> **Reach:** a caller permitted by the vendor account can read the finance files. It can also overwrite the script, which then runs as `ops-admin`. Writing to storage became a compute edge.
>
> **Fix:** use `StringEquals`, require a vendor-issued ID that the vendor itself attaches, and remove the script write permission.
>
> **Tests:**
>
> - The correct ID succeeds in reading the finance files.
> - A missing ID is denied.
> - Another customer's ID is denied.
> - Writing the script through `scanner-access` is denied.
>
> The external ID does not protect you if the vendor itself is taken over. That is why removing the extra permission still matters.

> [!question] Problem 4: The condition that is false today
>
> - User `raj` has the tag `team=dev`.
> - He may assume `prod-ops`, and he may tag his own user.
> - The trust policy of `prod-ops` admits the account only when the caller's `team` tag is `ops`.
>
> Is there an edge from `raj` to `prod-ops`?

> [!check]- Answer & Why  
> Yes. It is a conditional edge, and `raj` can make the condition true. He sends one request to change his tag and a second to assume the role.
>
> Remove the tagging permission if it is not needed. If some tagging is required, allow only an approved list of other keys. Then test that changing `team`, including with different capitalization, is refused and that approved tagging still works.

### Novel Transfer Challenge

This one adds a new setting: an outside code-hosting service and a container image. The primitives are the same ones you already have.

> [!question] The nightly image
>
> - A fictional code-hosting service gives each build job a signed identity token. Its `sub` field names the repository and branch, such as `repo:acme/payments:branch:main`.
> - Your role `image-publisher` trusts that service. It checks that the token is meant for AWS and that `sub` is `StringLike` `repo:acme/*`.
> - `image-publisher` may push images to the registry repository `reports`.
> - Each night, a scheduler starts a new task from the image `reports:latest`. Tags in this registry can be overwritten.
> - The task role may edit the trust policy of `break-glass-admin`.
>
> Your protected target is acting as `break-glass-admin`. Find the start identities, trace the route, choose your cuts and state what evidence you would keep.

> [!check]- Answer & Why  
> **Start identities:** anyone who can run a build job in *any* repository under `acme`, on any branch. That is far more than the payments team's main branch.
>
> **Route, assuming no ceiling or image check blocks it:**
>
> 1. The job's token matches the pattern, so it becomes `image-publisher`.
> 2. It pushes a new image under the tag `latest`. This is a **replace** edge.
> 3. The next scheduled task runs that image with the task role. No `PassRole` by the attacker is needed.
> 4. The code edits the trust policy to name the task role's exact ARN. This is a **trust write**.
> 5. The task role then assumes `break-glass-admin`.
>
> **[Inference] Cuts I would make:**
>
> - Match `sub` exactly to the one repository and branch that should publish.
> - Run an image by its **digest** (a fingerprint of its exact contents), so that moving a tag changes nothing. Also check who can change the task definition or schedule that holds the digest.
> - Remove the trust-editing permission from the task role. Nothing in the scenario shows that reports need it.
>
> A digest only says *which* image runs. It does not show that the image is safe. A compromised approved branch could still publish a bad image that someone then approves.
>
> **Evidence to keep:**
>
> - **Version and assumptions:** the policy and task definition versions, and which ceilings you counted on.
> - **Allowed calls:** the approved branch publishes, and the nightly report completes.
> - **Denied probes:** another repository and another branch cannot assume `image-publisher`, and the task role cannot edit the trust policy.
> - **Image probe:** push a harmless different image under `latest` in a test setup, and confirm that the task still runs the pinned digest.
>
> Finally, search the graph again from the new start set.

**Checkpoint before moving on:** without looking back, explain why a Deny on one identity can fail to protect a secret, and why a policy with no wildcards can still lead to administrator access. Then draw one new example of each. If either is hard, revisit Drawing the Policy Graph and Role Chains and Reachability first, because the later units build on them.
