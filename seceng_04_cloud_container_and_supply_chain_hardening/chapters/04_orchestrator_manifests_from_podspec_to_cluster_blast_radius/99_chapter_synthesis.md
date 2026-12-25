## Chapter 4 Synthesis: Orchestrator Manifests: From PodSpec to Cluster Blast Radius

**Labels:** Untagged statements restate the unit anchors. **[Inference]** marks a conclusion drawn by combining them. **[Unverified]** marks Kubernetes knowledge that isn't in the anchors and wasn't checked against documentation here.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    M["Manifest: Pod or workload template"] --> API["API server"]
    API --> RBAC{"RBAC: may this identity do this here?"}
    RBAC -->|"no"| REJ["Refused, not stored"]
    RBAC -->|"yes"| ADM{"Admission: does the object pass?"}
    ADM -->|"no"| REJ
    ADM -->|"yes"| STORE["Object stored"]
    STORE -->|"workload controller requests Pods"| API
    STORE -->|"Pod gets a node"| RUN["Node agent and container runtime"]
    RUN --> PROC["Processes on a shared node kernel"]

    SC["securityContext"] -.->|"narrows authority"| PROC
    SEC["seccomp and access profiles"] -.->|"narrows kernel exposure"| PROC
    HOST["hostPath, host namespaces, privileged"] -->|"adds reach into node"| PROC
    ADM -.->|"Pod Security levels can block"| HOST

    M -->|"chooses service account"| TOK["Mounted token"]
    AUTO["automount set to false"] -.->|"removes automatic file"| TOK
    TOK -->|"read by code"| PROC
    PROC -->|"requests carry token identity"| API

    PROC -->|"reach plus authority plus value"| NODE["Node control"]
    NODE -->|"exposes neighbor tokens"| TOK

    PROC --> NET{"Network traffic permitted?"}
    NP["NetworkPolicy"] -.->|"restricts"| NET
    NET -->|"yes"| PEER["Other pods"]
    NET -->|"yes"| META["Metadata endpoint"]
    META --> CRED["Node credential"]
```

**[Unverified]** The diagram places RBAC authorization before admission, and authentication (not drawn) comes before both.

**The loop to remember:** a manifest creates a process, the process can hold a token, and the token can submit another manifest. **[Inference]** Blast radius is how far that loop, plus node reach and network reach, can carry one foothold.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first for | Use the second for | Failure if confused |
| --- | --- | --- | --- |
| **RBAC** vs **Pod Security admission** | Which identity may perform which verb, and where | Which Pod settings are acceptable | A `restricted` namespace still lets an over-granted account read Secrets |
| **Cluster namespace** vs **kernel namespace** | Scoping object names, bindings and policies | Separating what processes can see | Calling a cluster namespace a sandbox |
| **`runAsNonRoot`** vs **`runAsUser`** | Refusing a root or unverifiable start | Choosing the UID | A root image is refused because no UID was chosen |
| **`capabilities.drop`** vs **`allowPrivilegeEscalation: false`** | Removing capabilities from the runtime's list | Stopping `execve` from granting new privilege (`no_new_privs`) | Assuming either one does the other's job |
| **securityContext identity fields** vs **seccomp** | UID, capabilities, filesystem authority | Which system calls reach the kernel | A non-root process with no filter still reaches more kernel code |
| **`RuntimeDefault`** vs **`Localhost`** | The runtime's maintained profile | Your own file, already present on the node | `CreateContainerError` from a missing file, or a custom profile looser than the default |
| **`RoleBinding`** vs **`ClusterRoleBinding`** | Granting in one namespace, even with a `ClusterRole` | Granting across the cluster | Reading reach from the role's kind instead of the binding's |
| **Automount off** vs **removing a grant** | Workloads that never call the API | Limiting what an identity can do | A copied or explicitly mounted token keeps its grants |
| **NetworkPolicy** vs **RBAC** | Which addresses and ports a pod can reach | Which API actions an identity can perform | A stolen token used from elsewhere isn't limited by the pod's policy **[Inference]** |
| **`readOnlyRootFilesystem`** vs **read-only `hostPath` mount** | Blocking writes to the container's `/` | Blocking writes through one node mount | Believing either one neutralizes a runtime socket |

### Interleaved Practice Set

> [!question] Problem 1: "Created", but nothing runs  
> Namespace `shop` enforces `restricted`. A Deployment uses this template:
>
> 
>
```yaml
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
  containers:
    - name: api
      image: registry.example/orders:1.4
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
        readOnlyRootFilesystem: true
```
>
> `kubectl apply` prints `created`, but no Pods appear.
>
> 1. Why did the apply succeed while the Pods did not?
> 2. What is missing?
> 3. The app writes to `/tmp` and never calls the API. What else would you change?

> [!check]- Answer & Why
>
> 1. `created` means the **Deployment** was stored. Enforcement refuses the bad **Pods** that are requested from its template.
> 2. A seccomp profile. `restricted` requires `RuntimeDefault` or `Localhost` to be stated:
>
>    
>
   ```yaml
   securityContext:        # pod level, alongside runAsNonRoot
     seccompProfile:
       type: RuntimeDefault
   ```
> 3. Mount a writable volume (for example `emptyDir`) at `/tmp`, and set `automountServiceAccountToken: false`. Neither the token setting nor the read-only root is demanded by `restricted`. Passing the level is a floor, not the whole job.
>
> **[Unverified]** The refusal message usually appears in the ReplicaSet's events.

> [!question] Problem 2: Where do the rights apply?  
> The service account `builder` lives in namespace `ci`.
>
| RoleBinding in | Refers to | Allows |
| --- | --- | --- |
| `prod` | `ClusterRole` deployer | `get`, `create`, `update` on deployments |
| `prod` | `ClusterRole` viewer | `get`, `list` on pods |
| `ci` | `Role` | `list` on secrets |
>
> 1. Can `builder` create a Deployment in `ci`? In `kube-system`?
> 2. Does the viewer binding limit the deployer binding?
> 3. No rule grants Secret access in `prod`. Can a thief of this token still get at `prod` Secrets?
> 4. Would removing `create` fix that?

> [!check]- Answer & Why
>
> 1. **No to both.** These bindings grant deployment rights only in `prod`, even though the account lives in `ci` and the role is a `ClusterRole`.
> 2. **No.** Permissions add up. Nothing subtracts.
> 3. **Yes.** A Deployment's template can mount a `prod` Secret, or name a `prod` service account that can read Secrets. The chosen code then reads it. **[Inference]** Getting the value out still needs a channel, such as permitted network egress.
> 4. **No.** **[Inference]** `update` can rewrite an existing template's image, account and volumes, which gives much the same power. Either remove both verbs if no need requires them, or keep sensitive Secrets and powerful accounts out of namespaces that CI can write to.
>
> Separately, `list` on secrets in `ci` returns their contents directly.

> [!question] Problem 3: "The network is locked down"  
> A pod runs as non-root with all capabilities dropped and `hostNetwork: true`. A default-deny egress policy selects it. The author says, "It can't reach the metadata endpoint or anything on the node."
>
> What is wrong, what do you change, and how do you prove the change worked?

> [!check]- Answer & Why  
> **What is wrong**
>
> - `hostNetwork: true` puts the pod in the node's network namespace, so node localhost is reachable. Connecting needs no privilege or capability.
> - It can also put the pod outside policy control, so a stored policy may change nothing.
>
> **Change**
>
> - Remove `hostNetwork`.
> - Keep default-deny egress and allow only destinations tied to a written need, such as DNS.
> - Enforce at least `baseline` so new host-network Pods are refused. Already running Pods continue, so replace them.
>
> **Prove it**
>
> - Positive test: the needed connections still work.
> - Negative probe: connecting to the metadata address fails.
> - Control: **[Inference]** the same command from an otherwise similar, unselected pod succeeds. If that also fails, your probe shows nothing about the policy.

> [!question] Problem 4: Grade the verification report  
> Judge each conclusion.
>
> 1. "Writing to `/etc/probe` gave `Permission denied`, so the root filesystem is read-only."
> 2. "`/proc/self/status` shows `Seccomp: 2`, so our strict custom profile is active."
> 3. "`kubectl auth can-i list secrets` for our service account returned `no` in `shop`, so a stolen token is harmless."

> [!check]- Answer & Why  
> **All three are unsupported.**
>
> 1. A non-root UID is normally denied writes to `/etc` whether or not `/` is read-only. **[Inference]** Probe a path that UID owns on the root filesystem, expect `Read-only file system`, and compare with the setting off.
> 2. `2` shows that *a* filter exists. It doesn't say which one or how strict it is. **[Inference]** Probe a call that your profile denies and `RuntimeDefault` allows, using both profiles.
> 3. That is one verb, one resource and one namespace. The account might `create` workloads, `get` named Secrets, or hold bindings elsewhere. Search all bindings for the account and its three groups.
>
> **Shared lesson:** ask which layer refused, and whether the probe could ever have given the other answer.

### Novel Transfer Challenge

> [!question] The classroom notebook service  
> A university runs a web app called `spawner` that creates one notebook pod per student. Students run **any code they like** inside their pod.
>
> - Everything is in namespace `lab`.
> - `spawner` has a `RoleBinding` allowing `create`, `get`, `list`, `delete` on pods.
> - `lab` holds a Secret `grades-db` and a `grader` workload. The `grader` account has a `ClusterRoleBinding` allowing `get` on secrets.
> - Student pods set no service account, `securityContext` or automount field. Their image runs as root.
> - There are no Pod Security labels and no NetworkPolicies. Nodes are cloud VMs with a metadata endpoint.
>
> 1. What can a malicious **student** reach?
> 2. What can an attacker who compromises **`spawner`** reach?
> 3. Design the fix and three or more negative probes, each with a control.

> [!check]- Answer & Why  
> **1. Student foothold**
>
> - The `default` account's token is mounted. Its power depends on its bindings, which aren't given, so check them rather than assume.
> - Egress is open, including to the metadata endpoint, which may hand out the node's credential.
> - Other pods are reachable, since no policy isolates them.
> - The process is root with the runtime's default capabilities and, unless the node sets `seccompDefault`, no seccomp filter. This leaves more of the shared kernel exposed.
>
> **2. `spawner` foothold**  
> It has no Secret rule, yet it can:
>
> - create a pod that mounts `grades-db`;
> - create a pod that runs as `grader`, then use that token to `get` any Secret in the cluster whose name it knows;
> - create a privileged or `hostPath` pod and take over a node, since nothing refuses it.
>
> **3. Fix, in order of work**
>
> *Needs:* `spawner` manages student pods. Students need their notebook, a scratch space, DNS and approved course services. They don't need the Kubernetes API.
>
> *Refusals:* no access to `grades-db`, powerful accounts, the node, the metadata endpoint or other students.
>
> *Changes* **[Inference]**
>
> - Put student pods in a new namespace, `lab-students`, with no sensitive Secrets or privileged accounts. Move `spawner`'s binding there. `spawner` itself can stay in `lab`.
> - Enforce `restricted` on `lab-students`. Give the pod template a non-zero `runAsUser`, the required hardening fields and writable volumes for the paths notebooks use. Test that the image works under that UID.
> - Set `automountServiceAccountToken: false` on student pods.
> - Apply default-deny ingress and egress. Allow notebook traffic in from the web front end, then DNS and approved services out.
> - Remove `grader`'s cluster-wide grant. If it needs API access to `grades-db`, grant `get` on that one name through a `RoleBinding` in `lab`.
> - Replace the pods that are already running.
>
> *Positive test:* a student can open a notebook, save scratch work and reach course services.
>
> *Negative probes*
>
| Refusal | Probe | Control that gives the other answer |
| --- | --- | --- |
| `spawner` can't create pods in `lab` | `auth can-i create pods -n lab` as `spawner` says no | Same query for `lab-students` says yes |
| No privileged student pods | Server-side dry run of one is rejected | The compliant template passes **[Unverified]** |
| No automatic token | Token file is absent | A test pod with automount on has it |
| No metadata access | Connection from a student pod fails | It succeeds from an unselected test pod |
| Students are isolated from each other | Pod A can't connect to pod B's listening port | The allowed front end can connect to B |
>
> **What remains** **[Inference]**
>
> - Untrusted code still shares a kernel with its neighbors. A stronger boundary would need separate nodes or VM-based isolation.
> - A compromised `spawner` can still delete student pods or run unwanted images in `lab-students`. Pod Security levels don't judge image origin, which is where supply chain controls are needed.
