## From Pod and Node to Cloud Role

### Advance Organizer

**Where this sits.** You can already trace a path through an IAM graph: identity to role to resource. This unit answers where a compromised pod *enters* that graph.

**Refreshers**

- **Service accounts and mounted tokens:** a pod can carry a token file that identifies it to the cluster API server.
- **Network policy and the metadata endpoint:** egress rules can block a pod's traffic to the address where a machine asks about itself.
- **Role chains:** if identity A can become role B, then A reaches whatever B reaches.

**Problem solved.** A PodSpec can look tightly locked down while the pod can still obtain the cloud permissions of the machine underneath it.

**Terms used below**

| Term | Meaning |
| --- | --- |
| Instance | One rented cloud virtual machine. Here, each cluster node is one instance. |
| SDK | The cloud provider's client library, which programs use to call its API. |
| ARN | The full unique name of a cloud identity or resource. |
| Function | Code that the cloud runs on demand under an assigned role. |

Examples use AWS syntax. The pieces to look for in any cloud are a role on the machine, a local endpoint that issues credentials, and a way to give one workload its own role.

> [!question] Entry Prediction  
> A pod runs as non-root, drops all capabilities, uses the runtime default seccomp profile, mounts no service account token, and has no RoleBindings. Its node has a cloud role that can read a backup bucket (a cloud file store). An attacker gets code execution in the pod. Can they read the backups?
>
> - **A.** No. With no token and no bindings, the pod has no identity.
> - **B.** No. Dropped capabilities and seccomp block the access.
> - **C.** Possibly. It depends on something none of those settings control.

> [!check]- Answer & Why  
> **C.** It depends on whether the pod can reach the node's metadata endpoint over the network. Opening an ordinary outbound connection needs no capability, the default seccomp profile permits it, and no cluster token is involved. A fails because cluster identity and cloud identity are separate systems.

---

### Concrete-to-Abstract Model

#### The case: a well-hardened web pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: orders-web
  namespace: shop
  labels: {app: orders-web}
spec:
  serviceAccountName: orders-web
  automountServiceAccountToken: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    seccompProfile: {type: RuntimeDefault}
  containers:
  - name: web
    image: registry.example/orders@sha256:4f1c...   # digest shortened
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities: {drop: ["ALL"]}
```

Illustrative inspection from inside the running container:

```text
$ grep -E 'Cap(Prm|Eff|Bnd)|NoNewPrivs|Seccomp:' /proc/self/status
CapPrm: 0000000000000000
CapEff: 0000000000000000
CapBnd: 0000000000000000
NoNewPrivs: 1
Seccomp: 2                      # filter mode is active

$ readlink /proc/self/ns/net
net:[4026532512]                # the node's own is net:[4026531840]
```

The kernel-level settings are doing their job. Now watch a request that crosses none of them:

```text
$ T=$(curl -sS -X PUT http://169.254.169.254/latest/api/token \
      -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
$ B=http://169.254.169.254/latest/meta-data/iam/security-credentials
$ curl -sS -H "X-aws-ec2-metadata-token: $T" $B/
node-role
$ curl -sS -H "X-aws-ec2-metadata-token: $T" $B/node-role
{ "AccessKeyId": "ASIA...", "SecretAccessKey": "...",
  "Token": "...", "Expiration": "..." }
```

#### Two new ideas in that output

**1. Node instance role.** This is the cloud role attached to the instance that serves as a node. The node needs it for its own duties, such as joining the cluster and downloading images. People often add more permissions to it because it is convenient.

**2. Credentials served by the metadata endpoint.** The endpoint hands out a temporary session for that role over plain HTTP. It asks for no password. Being able to send the request and receive the reply is enough. The `$T` value is only a ticket that anyone at that position can request, so it does not prove *which program* is asking.

The result is a bearer credential. The attacker can copy it off the node and use it until it expires.

Why did the reply reach a pod in a separate network namespace? The node forwards the pod's traffic, which adds one network **hop** (one forwarding stage). This node allows the token reply to travel 2 hops. With a limit of 1 and the ticket required, pod requests are rejected unless the pod uses host networking. [aws.amazon.com](https://docs.aws.amazon.com/whitepapers/latest/security-practices-multi-tenant-saas-applications-eks/restrict-the-use-of-host-networking-and-block-access-to-instance-metadata-service.html)

#### Where the path goes next

The node role's extra permissions (its normal node duties are omitted):

```json
{"Version": "2012-10-17", "Statement": [
  {"Effect": "Allow", "Action": "s3:GetObject",
   "Resource": "arn:aws:s3:::shop-backups/*"},
  {"Effect": "Allow", "Action": "sts:AssumeRole",
   "Resource": "arn:aws:iam::111122223333:role/release-role"}
]}
```

The trust policy on `release-role`:

```json
{"Version": "2012-10-17", "Statement": [
  {"Effect": "Allow", "Action": "sts:AssumeRole",
   "Principal": {"AWS": "arn:aws:iam::111122223333:role/node-role"}}
]}
```

`release-role` may call `lambda:UpdateFunctionCode` on the `billing-export` function. That function runs nightly as `billing-role`, which can read the `customers` table.

```mermaid
flowchart LR
  subgraph NODE["Node: one cloud VM"]
    subgraph POD["Pod orders-web: own network namespace, no capabilities"]
      A["Attacker process"]
    end
  end
  A -->|"HTTP, forwarded by node"| M["Metadata endpoint"]
  M -->|"issues session"| NR["node-role"]
  NR -->|"reads"| B[("shop-backups")]
  NR -->|"can-become"| RR["release-role"]
  RR -->|"can-control: replace code"| F["billing-export function"]
  F -->|"runs as"| BR["billing-role"]
  BR -->|"reads"| T[("customers table")]
  API["Cluster API server: checks RBAC"] -.-|"not on this path"| A
```

#### The invariant

A cloud request is judged by **the principal whose credentials sign it**. The cloud does not care which pod typed the command.

$$
\text{CloudReach(pod)} = \bigcup_{c \,\in\, \text{credentials it can obtain}} \text{Reach}(\text{principal}(c))
$$

Read this as: collect every credential the pod *can get*, follow each one through the IAM graph, and combine the results.

| Request | Who decides | What it reads |
| --- | --- | --- |
| List pods, read a Secret | Cluster API server | RBAC roles and bindings |
| Read a bucket, assume a role | Cloud provider API | IAM policies and ceilings |

#### Giving a workload its own role

**3. Per-workload cloud identity mapping.** This is a cloud-recognised link from one service account, in one cluster namespace, to one cloud role. In the form shown here:

1. The cluster places a signed token in the pod. "Signed" means the cloud can verify who issued it and detect changes.
2. The pod presents it to the cloud's token service (`sts`).
3. The role's trust policy checks whom the token describes.
4. The service returns a temporary session for that role.

```json
{"Version": "2012-10-17", "Statement": [{
  "Effect": "Allow",
  "Action": "sts:AssumeRoleWithWebIdentity",
  "Principal": {"Federated":
    "arn:aws:iam::111122223333:oidc-provider/cluster.example/id/ABC"},
  "Condition": {"StringEquals": {
    "cluster.example/id/ABC:sub": "system:serviceaccount:shop:orders-web",
    "cluster.example/id/ABC:aud": "sts.amazonaws.com"
  }}
}]}
```

The `Federated` principal is the cloud's registered record of the cluster as a token issuer. `sub` says whom the token is about, and `aud` says which service it is meant for. Together these are caller-binding conditions.

This token is a separate file from the cluster API token. In this form of mapping, `automountServiceAccountToken: false` does not remove it.

**A mapping adds an identity. It does not take the node's away.** AWS states that if the metadata endpoint is left open, containers can still use the node's IAM role. [aws.amazon.com](https://docs.aws.amazon.com/us_us/eks/latest/userguide/pod-identities.md)

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: trace, cut, probe

**Trace**

| Link | Precondition | Action | Gain | Evidence |
| --- | --- | --- | --- | --- |
| 1 | Code runs in `orders-web` | Query the endpoint | `node-role` session | Hop limit 2, no egress policy |
| 2 | `node-role` session | `GetObject` | Backup data | Node permission policy |
| 3 | Same session | `AssumeRole` | `release-role` | Trust policy names `node-role` |
| 4 | `release-role` session | Replace function code | `billing-role` at next run | Update permission, nightly run |

No `Action` here contains `*`. Exact action names still form a path to customer data.

**Cut, with the reason for each change**

*Change A: close the endpoint to ordinary pods at the node.* This works for every pod that has its own network namespace, whether or not someone remembered to write a policy for it.

```json
"MetadataOptions": {
  "HttpEndpoint": "enabled",
  "HttpTokens": "required",
  "HttpPutResponseHopLimit": 1
}
```

Both of the last two lines matter. The hop limit applies to the ticket reply, so the ticket must be mandatory.

*Change B: restrict egress as a second, independent check.*

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: orders-web-egress, namespace: shop}
spec:
  podSelector: {matchLabels: {app: orders-web}}
  policyTypes: [Egress]
  egress:
  - to: [{namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: kube-system}}}]
    ports: [{protocol: UDP, port: 53}, {protocol: TCP, port: 53}]   # name lookup
  - to: [{podSelector: {matchLabels: {app: orders-db}}}]
    ports: [{protocol: TCP, port: 5432}]
  - to: [{ipBlock: {cidr: 0.0.0.0/0, except: ["169.254.0.0/16"]}}]
    ports: [{protocol: TCP, port: 443}]                             # cloud API
```

`169.254.0.0/16` is the range of local-only addresses that includes the endpoint. Some mapping systems serve credentials from another address in this range. If yours does, allow that one address explicitly.

*Change C: give the app only what it needs.* Map `orders-web` to `orders-web-role` using the trust policy above, with one grant:

```json
{"Effect": "Allow", "Action": "s3:GetObject",
 "Resource": "arn:aws:s3:::shop-config/orders-web.json"}
```

*Change D: empty the node role of application permissions.* Remove both statements shown earlier, and remove `node-role` from the `release-role` trust policy. This limits the damage if A and B are bypassed.

**Probe.** Use a test pod with the same labels, service account and security settings, plus `curl` and the cloud CLI.

```text
$ curl -sS -m 3 -X PUT http://169.254.169.254/latest/api/token \
    -H "X-aws-ec2-metadata-token-ttl-seconds: 60"
# pass: times out          fail: prints a ticket

$ aws sts get-caller-identity
# pass: ARN contains assumed-role/orders-web-role/
# fail: ARN contains assumed-role/node-role/
```

Run the first probe *before* the fix too. Seeing it succeed shows that the probe can detect the problem. A manifest alone does not show that your network plugin enforces the policy.

#### What each control leaves open

| Control | Protects against | Does not cover |
| --- | --- | --- |
| Ticket required, hop limit 1 | Pods with their own network namespace | `hostNetwork` pods, a process that has escaped to the node |
| Egress policy | Selected pods, when enforced | Unselected pods, usually `hostNetwork` pods, escapes |
| Admission at baseline level | New `hostNetwork` or privileged pods | Exempt namespaces |
| Per-workload mapping | Need for shared node permissions | Access to the endpoint |
| Minimal node role | Size of the damage | What the node itself must still do |

The breakout path from earlier still applies. A pod shares the node's kernel and is **not** isolated like a virtual machine. An attacker who escapes to the node can request `node-role` from the node's own network, and may be able to take the tokens of other pods there.

#### Faded practice

> [!question] Complete the trace  
> Nodes require the ticket and use hop limit 1. An egress policy excluding the endpoint selects this agent. A DaemonSet runs one copy of it on every node. `node-role` can also call `secretsmanager:GetSecretValue` on the production database password.
>
> 
>
```yaml
kind: DaemonSet
metadata: {name: metrics-agent, namespace: monitoring}
spec:
  template:
    spec:
      serviceAccountName: metrics-agent   # mapped to metrics-role
      hostNetwork: true
      containers:
      - name: agent
        image: registry.example/agent@sha256:9ab2...
        securityContext:
          allowPrivilegeEscalation: false
          capabilities: {drop: ["ALL"]}
```
>
> Fill in the blanks for code execution in the agent:
>
> 1. Identities obtainable: `metrics-role` and ______
> 2. The hop limit does not help because ______
> 3. The egress policy may not help because ______
> 4. Two changes: ______

> [!check]- Answer & Why
>
> 1. **`node-role`**, and through it the database password.
> 2. `hostNetwork: true` puts the pod in the **node's network namespace**, so there is no extra hop. AWS notes that such pods can always reach the metadata service, even when a mapped identity is what their SDK picks.
> 3. NetworkPolicy behaviour for host-network pods is not guaranteed, and many network plugins do not apply it to them.
> 4. Set `hostNetwork: false` if the agent can work without it, **and** remove the secret permission from `node-role`. If the agent truly needs host networking, record it in your graph as able to become `node-role`, and tightly restrict who can change it. [aws.amazon.com](https://docs.aws.amazon.com//eks/latest/userguide/pod-identities.html)

#### Misconception repair

**"Cluster RBAC limits what stolen cloud credentials can do."** It does not. The cloud API never reads RoleBindings. `orders-web` had no bindings and no cluster token, yet its path reached customer data. RBAC still matters *earlier* on a path, because it decides who can create or change pods that obtain credentials.

**"A pod can use only the cloud permissions assigned to it."** The assigned role is what a well-behaved SDK normally selects. It is not a ceiling. An attacker can ignore the SDK and query the endpoint directly. To make the statement true, you must block every other source of credentials and then probe to confirm it.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the causal chain  
> A teammate says: "The pod has its own role that reads one file, and it has no RoleBindings. A compromise is limited to that file." Name the missing facts you would need, and explain why each matters.

> [!check]- Answer & Why
>
> - **Can it reach the metadata endpoint?** If so, it can also obtain `node-role`. You need the node's ticket and hop settings, the pod's `hostNetwork` value, and the enforced egress rules.
> - **Can it escape to the node?** Privileged mode, sensitive host paths or a kernel flaw bypass pod network controls.
> - **What can every obtainable role become or control?** Direct grants show only the first link.
>
> The missing RoleBindings limit cluster API actions. They say nothing about cloud credentials.

> [!question] 2. New bundle: find two paths and cut them  
> Contractors have RBAC permission to create pods in namespace `dev`. No admission level is enforced there. Nodes require the ticket with hop limit 1, and existing pods have egress rules excluding the endpoint.
>
> - `report-writer` can call `s3:PutObject` on `prod-config/app.yaml`, which production loads.
> - `node-role` can call `s3:GetObject` on `prod-secrets/db.env`.
> - The trust policy for `report-writer` contains:
>
> 
>
```json
"Condition": {
  "StringLike":   {"cluster.example/id/ABC:sub": "system:serviceaccount:dev:*"},
  "StringEquals": {"cluster.example/id/ABC:aud": "sts.amazonaws.com"}
}
```
>
> Trace two paths from a contractor to production. Give a fix and a failing-capable probe for each.

> [!check]- Answer & Why  
> **Path 1: the mapping.** The contractor creates a pod in `dev` using any service account there and asks for a mounted token with audience `sts.amazonaws.com`. The wildcard subject accepts it. The pod becomes `report-writer` and overwrites production configuration.
>
> - **Fix:** use `StringEquals` with one exact subject. Also place that service account in a namespace where contractors cannot create pods. An exact name alone is insufficient, because anyone who can create pods in its namespace can run a pod under it.
> - **Probe:** as a contractor, launch a test pod and try to assume the role. It must be refused.
>
> **Path 2: the node.** The contractor creates a pod with `hostNetwork: true`, which bypasses the hop limit and usually the egress rules. A privileged pod offers a second route through escape to the node. Either yields `node-role` and then `db.env`.
>
> - **Fix:** enforce at least the baseline level on `dev`, which rejects both settings. Remove the secret read from `node-role`.
> - **Probe:** submit both kinds of pod as a contractor and expect rejection. Then check that `node-role` is denied on `db.env`.
>
> The existing controls were real, but they assumed pods stayed off the host network and unprivileged. Nothing enforced that assumption.

---

### Retention Anchors

**Core primitives**

- **Node instance role:** the cloud role of the machine under the pods.
- **Metadata credentials:** temporary bearer credentials issued to whoever can complete the request from the right network position.
- **Per-workload mapping:** one exact service account linked to one cloud role.

**Causal edges**

- Code in a pod → reachable endpoint → node role → everything that role can become or control.
- Pod creation → choice of service account or host settings → choice of obtainable cloud identity.
- Escape to the node → node role, and possibly other pods' tokens.

**Boundary conditions**

- RBAC governs the cluster API. IAM governs the cloud API.
- A hop limit of 1 does not stop host-network pods.
- Mapping an identity does not block the node's identity.
- Endpoint blocking does not survive a node compromise, so keep the node role minimal.
- A control counts when a probe that could have failed passes.
