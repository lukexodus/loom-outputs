## Seccomp and Access Profiles in Manifests

### Advance Organizer

**Where you are:** Chapter 4 reads orchestrator manifests for what they let a compromised process do. This unit covers one question: *which system-call filter does each container get?*

**Refreshers**

- **ch02.it06:** a deny-by-default profile refuses every system call except those you list, and you build the list from a trace.
- **ch02.it07:** a mandatory access control profile is a second kernel check that restricts actions such as file access, whatever the permission bits say.
- **ch04.it02:** `securityContext` fields are manifest settings that the runtime turns into kernel controls.

**Revisiting ch02.it05 (reading a profile):** a seccomp profile is a text file in JSON format. Read `defaultAction` first (what happens to unlisted calls), then each rule in `syscalls`.

**New term:** the **kubelet** is the agent on each node that asks the container runtime to start that node's pods.

> [!question] Entry Prediction  
> A pod manifest sets `runAsNonRoot: true`, drops all capabilities, and never mentions seccomp. Inside its container you run `grep Seccomp /proc/1/status`. A value of `2` means a filter is active, and `0` means none. Which will you see?  
> (a) `2` (b) `0` (c) the manifest alone cannot tell you

> [!check]- Answer & Why  
> **(c).** With no seccomp field, the node's kubelet configuration decides. Non-root and dropped capabilities are separate kernel controls and install no system-call filter of the kind you wrote in the manifest.

---

### Concrete-to-Abstract Model

#### Concrete: one manifest, two nodes

`kubectl` is the command-line client for the cluster API server, and `kubectl exec` runs a command inside a running container. The outputs below are illustrative.

```console
# Pod scheduled on node A
$ kubectl exec api -- grep Seccomp /proc/1/status
Seccomp:         2
Seccomp_filters: 1

# Same manifest, pod scheduled on node B
$ kubectl exec api -- grep Seccomp /proc/1/status
Seccomp:         0
Seccomp_filters: 0
```

The image and manifest are identical, but the kernel enforces different rules. Something outside the manifest differed.

#### The four cases

```yaml
securityContext:
  seccompProfile:
    type: RuntimeDefault          # or Localhost, or Unconfined
    # localhostProfile: profiles/api.json   # only with type: Localhost
```

| What you write | Filter the container receives |
| --- | --- |
| `type: RuntimeDefault` | The container runtime's built-in profile |
| `type: Localhost` | Your JSON file, read from that node's disk |
| `type: Unconfined` | None |
| Nothing | **Depends on the node's kubelet setting** |

A container-level value overrides the pod-level value. A container with no value of its own inherits the pod's. This also applies to **init containers** (setup containers that run before the main ones).

#### 1. Runtime default profile

This is the profile the runtime ships. Default profiles can differ between runtimes and between versions of one runtime, so `RuntimeDefault` names a *source* of rules, not a fixed list. [kubernetes](https://www.kubernetes.io/docs/reference/node/seccomp/)

For one common runtime, containerd, the default is an allowlist. With the usual capability set, it denies calls including `mount`, `bpf`, `reboot`, and `unshare`, and restricts `clone` and `clone3`, the calls that can create new namespaces. Its allowed set also depends on which capabilities the container holds, so adding `SYS_ADMIN` widens the filter as well as the capability set. [cloud.google.com](https://cloud.google.com/kubernetes-engine/docs/concepts/seccomp-in-gke)

#### 2. Node-local custom profile

`Localhost` means "a file already on this node". On Linux the file must be under `/var/lib/kubelet/seccomp` (the default location), and `localhostProfile` is a path **relative to that directory**: [kubernetes](https://www.kubernetes.io/docs/reference/node/seccomp/)

```plaintext
File on node:   /var/lib/kubelet/seccomp/profiles/api.json
In manifest:    localhostProfile: profiles/api.json
```

Three consequences follow:

- The manifest carries only a path. You must put the file on every node where the pod could run.
- If the file is missing, container creation fails with `CreateContainerError`. It does not fall back to another profile. [kubernetes](https://www.kubernetes.io/docs/reference/node/seccomp/)
- The path behaves like a mutable tag. Two nodes can hold different contents under the same name, so compare the files' content digests.

A custom profile is **the whole filter**. It is not stacked on top of the runtime default.

```json
{
  "defaultAction": "SCMP_ACT_ALLOW",
  "syscalls": [
    { "names": ["mount"], "action": "SCMP_ACT_ERRNO" }
  ]
}
```

Reading it: allow everything, except return an error for `mount`. This is "custom", and the status file will show `Seccomp: 2`, yet it permits `unshare`, which containerd's default refuses.

#### 3. When the field is absent

The kubelet has a per-node setting:

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
seccompDefault: true
```

With it, pods that specify no profile get `RuntimeDefault`; without it, they run `Unconfined`. Some managed platforms configure this for you. For example, one provider's fully managed mode applies containerd's default to all workloads, while its standard mode does not. [kubernetes](https://kubernetes.io/docs/tutorials/security/seccomp)[cloud.google.com](https://cloud.google.com/kubernetes-engine/docs/concepts/seccomp-in-gke)

#### Representational: resolving one container

```mermaid
flowchart TD
    A["One container"] --> P{"Privileged container?"}
    P -- yes --> U["Unconfined: no filter"]
    P -- no --> C{"Container-level seccompProfile?"}
    C -- yes --> T["Use that type"]
    C -- no --> D{"Pod-level seccompProfile?"}
    D -- yes --> T
    D -- no --> K{"Node has seccompDefault true?"}
    K -- yes --> R["RuntimeDefault"]
    K -- no --> U
    T --> X{"Which type?"}
    X -- RuntimeDefault --> R
    X -- Unconfined --> U
    X -- Localhost --> F{"File present on this node?"}
    F -- yes --> L["Filter from that file"]
    F -- no --> E["CreateContainerError"]
```

The first branch matters: privileged containers always run unconfined, whatever the profile field says. [kubernetes](https://www.kubernetes.io/docs/reference/node/seccomp/)

**Invariant:** every container, init containers included, is non-privileged and resolves *from the manifest* to `RuntimeDefault` or a reviewed `Localhost` profile. The node's setting is then a backup, not something you depend on.

#### Access profiles: the same shape, different behavior

The mandatory access control system **AppArmor** has a parallel field, `appArmorProfile`, with the same three `type` values.

```yaml
securityContext:
  appArmorProfile:
    type: Localhost
    localhostProfile: billing-deny-write   # a loaded profile's NAME
```

| Question | `seccompProfile` | `appArmorProfile` |
| --- | --- | --- |
| What it restricts | System calls | Actions on resources such as files |
| `localhostProfile` is | A relative file path | The name of a profile loaded in the node's kernel |
| Field absent | Kubelet setting decides | Runtime default, *if the node has AppArmor enabled* |

For an absent AppArmor field, a node with AppArmor disabled still runs the container, without that restriction. As with seccomp, naming a custom profile does not install it: it must already be configured on the node. [kubernetes](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)[kubernetes](https://kubernetes.io/docs/tutorials/clusters/apparmor/)

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example

**Bundle facts:** the runtime is containerd. Node pool A has `seccompDefault: true` and holds `profiles/report.json`. Node pool B has neither.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: billing
  annotations:
    seccomp.security.alpha.kubernetes.io/pod: runtime/default
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
  containers:
  - name: api
    image: registry.example/billing-api@sha256:<digest>
    securityContext:
      allowPrivilegeEscalation: false
      capabilities:
        drop: ["ALL"]
  - name: report
    image: registry.example/billing-report@sha256:<digest>
    securityContext:
      seccompProfile:
        type: Localhost
        localhostProfile: profiles/report.json
```

**Step 1: discard the annotation.** An annotation is a free-form note attached to an object. Older releases read this one, but current Kubernetes configures seccomp only through `securityContext` fields. *Why it matters:* a reviewer can easily mistake this line for protection. [kubernetes](https://kubernetes.io/docs/tutorials/security/seccomp)

**Step 2: look for a pod-level profile.** There is none, so containers have nothing to inherit.

**Step 3: resolve each container on each pool.**

| Container | Pool A | Pool B |
| --- | --- | --- |
| `api` | RuntimeDefault | **Unconfined** |
| `report` | `report.json` | **CreateContainerError** |

*Why:* `api` has no field, so the node decides. `report` asks for a file that pool B does not have.

**Step 4: trace the path for `api` on pool B**, in precondition → action → gain form.

1. **Precondition:** the attacker can run code in `api` as UID 10001, and the node's kernel permits unprivileged user namespaces.
2. **Action:** `unshare --user --map-root-user sh`. No filter refuses the call.
3. **Gain:** capabilities *relative to the new user namespace*, which opens kernel code the process could not otherwise reach.

This is not yet a node takeover, which needs a further flaw in that exposed kernel code. Such flaws do occur: CVE-2022-0185, a publicly numbered kernel vulnerability, was exploited through `unshare`. [cloud.google.com](https://cloud.google.com/kubernetes-engine/docs/concepts/seccomp-in-gke)

*Why the other fields do not stop it:* creating a user namespace needs no existing capability, so `drop: ["ALL"]` is not a barrier. `allowPrivilegeEscalation: false` sets `no_new_privs`, which does not forbid `unshare`.

**Step 5: cut the path.** Add a pod-level default. `report` keeps its own override.

```yaml
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    seccompProfile:
      type: RuntimeDefault
```

Also delete the dead annotation, and provision `profiles/report.json` on every node where the pod can land.

**Step 6: probe something that can fail.** The second command needs `unshare` in the image. For a minimal image, use a test copy with a fuller image and the same `securityContext`.

```console
$ kubectl exec billing -c api -- grep Seccomp /proc/1/status
Seccomp:         2
Seccomp_filters: 1

$ kubectl exec billing -c api -- unshare --user true
unshare: unshare failed: Operation not permitted
```

| Observation | What it establishes |
| --- | --- |
| `Seccomp: 0` | No filter. The invariant is broken. |
| `Seccomp: 2` | Some filter exists, but not which one |
| `unshare` succeeds | This call is not being refused. The invariant is broken. |
| `unshare` fails | Consistent with the default profile, but another kernel check could be the cause |

An error code is only a partial clue, so read both probes together with the manifest.

#### Faded practice

The runtime is containerd, and the node has `seccompDefault: false`. No container is privileged.

```yaml
spec:
  securityContext:
    seccompProfile:
      type: RuntimeDefault
  initContainers:
  - name: migrate
    image: registry.example/migrate@sha256:<digest>
  containers:
  - name: web
    image: registry.example/web@sha256:<digest>
    securityContext:
      seccompProfile:
        type: Unconfined
  - name: cache
    image: registry.example/cache@sha256:<digest>
    securityContext:
      capabilities:
        drop: ["ALL"]
```

> [!question] Complete the last two steps  
> Step 1 is done: the annotations hold no seccomp settings, and the pod level says `RuntimeDefault`.  
> **Step 2:** give the effective filter for `migrate`, `web`, and `cache`.  
> **Step 3:** make the smallest edit that satisfies the invariant.

> [!check]- Answer & Why
>
> - `migrate`: **RuntimeDefault**, inherited because it has no field.
> - `web`: **Unconfined**, because a container-level value overrides the pod level.
> - `cache`: **RuntimeDefault**. It has a `securityContext` but no `seccompProfile` inside it, so inheritance still applies.
>
> **Edit:** delete `web`'s `seccompProfile` block so it inherits. A pod-level line that looks safe does not show that every container is covered.

#### Misconception repair

**"Every pod gets a default seccomp profile without any configuration."**  
False. The `Seccomp: 0` output on node B is the counterexample. A pod gets `RuntimeDefault` because the manifest asks for it or because the node or platform was configured to supply it.

**"A custom profile named in a manifest is copied to nodes automatically."**  
False for `type: Localhost`. The manifest holds a path, and your node setup (machine image or configuration management, for instance) must deliver the file. Kubernetes 1.38 adds a separate `OCI` type that pulls profiles from an image registry, but it is alpha and needs the `SecurityProfileOCI` feature gate (an off-by-default switch) plus runtime support. It does not change how `Localhost` works. [kubernetes](https://kubernetes.io/blog/2026/12/22/kubernetes-v1-38-seccomp-profiles-from-oci-registries-alpha/)

**"With seccomp on, a container is isolated like a virtual machine."**  
False. A filter narrows which system calls reach the kernel. The allowed calls still run in the node's shared kernel. A virtual machine has its own guest kernel.

---

### Exit Check (Production & Transfer)

> [!question] A new situation  
> A team sets this at pod level, and the profile is the allow-everything-except-`mount` JSON shown earlier, saved as `profiles/api.json`:
>
> 
>
```yaml
seccompProfile:
  type: Localhost
  localhostProfile: profiles/api.json
```
>
> Their three nodes hold the file, and the status file shows `Seccomp: 2`. Overnight, a fourth node is added from a plain machine image with no extra setup. The pods are non-privileged and run on containerd.
>
> 1. Explain why `Seccomp: 2` does not show they are at least as restricted as `RuntimeDefault`.
> 2. Predict what happens to a copy of the pod placed on node four.
> 3. The team cannot deliver files to nodes yet. Write the replacement setting and one probe.
> 4. The manifest has no `appArmorProfile`. What applies on an AppArmor-enabled node?

> [!check]- Answer & Why
>
> 1. `2` reports only that the process is in filter mode. This profile allows every call except `mount`, including `unshare`. The word "custom" says nothing about strictness.
> 2. `CreateContainerError`. The path is resolved against node four's disk, where no file exists. Nothing copies it, and there is no fallback.
> 3. Use the following:
>
>    
>
   ```yaml
   seccompProfile:
     type: RuntimeDefault
   ```
>
>    Then run `unshare --user true` in a container with that setting and expect failure. Success would show the call is not refused. Also check that `Seccomp` reads `2`. This removes the per-node file dependency and is stricter than their profile for namespace creation. Test the application first, since it may use a call the default denies.
> 4. The runtime's default AppArmor profile. This differs from seccomp, where an absent field leaves the result to the kubelet setting.

---

### Retention Anchors

**Core primitives**

- `RuntimeDefault`: the runtime's own profile, which varies by runtime and version.
- `Localhost`: a relative path to a file that must already be on the node.
- `Unconfined`: no seccomp filter.
- Absent field: `Unconfined`, unless the node sets `seccompDefault: true`.

**Causal edges**

- Container value → overrides pod value → which overrides the node's fallback.
- Missing local file → `CreateContainerError`.
- No filter + node permits unprivileged user namespaces → more kernel code reachable from a foothold.

**Boundary conditions**

- A privileged container is unconfined regardless of the field.
- `Seccomp: 2` shows that a filter exists, not that it is strict.
- A custom profile replaces the default rather than adding to it.
- AppArmor's absent-field behavior differs from seccomp's.
- Seccomp reduces shared-kernel exposure and does not give a container its own kernel.

**Next (ch04.it04):** manifest fields that reach from a pod into the node itself.
