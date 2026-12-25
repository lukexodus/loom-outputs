## Service Accounts and Mounted Tokens

### Advance Organizer

**Where you are.** Chapter 4 traces what a cluster manifest really grants. So far you have looked at what a container can do to its **node** (the machine it runs on). This unit asks what a container can do to the **cluster**, using a credential it may be carrying.

**Two refreshers.**

- **Identity, permission, credential:** an identity is *who* is acting, a permission is *what that identity may do*, and a credential is *the thing presented to prove the identity*.
- **Reading a PodSpec:** the `spec` section of a pod manifest declares the pod's containers, volumes and settings.

**Problem solved.** A pod can hold a working cluster credential even though its author never wrote a line about one. You will learn to find it, predict what a thief gets from it, and withhold it.

---

> [!question] Entry Prediction  
> This pod serves static web pages. Its program never talks to the cluster.
>
> 
>
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  namespace: shop
spec:
  containers:
  - name: web
    image: registry.example/static-web:1.4
```
>
> Commit to an answer: does this running pod hold a cluster credential? If it does, where is it, and whose identity does it prove?

> [!check]- Answer & Why  
> In a cluster with default settings, **yes**. It is a file at `/var/run/secrets/kubernetes.io/serviceaccount/token`, and it proves the identity `system:serviceaccount:shop:default`.
>
> **Why:** leaving a field out does not mean "none". The cluster fills in a default identity and, unless told otherwise, delivers a credential for it.

---

### Concrete-to-Abstract Model

#### Step 1: Read what the cluster stored

`kubectl` is the command-line client for the cluster API server. Asking it for the stored pod (`kubectl get pod web -n shop -o yaml`) shows more than you wrote. This excerpt is trimmed:

```yaml
spec:
  serviceAccountName: default          # added for you
  containers:
  - name: web
    image: registry.example/static-web:1.4
    volumeMounts:                      # added for you
    - name: kube-api-access-7xk2p
      mountPath: /var/run/secrets/kubernetes.io/serviceaccount
      readOnly: true
  volumes:                             # added for you
  - name: kube-api-access-7xk2p
    projected:                         # one directory built from several sources
      sources:
      - serviceAccountToken:
          path: token
          expirationSeconds: 3607
      # two more sources supply "ca.crt" and "namespace"
```

A **service account** is an identity that the cluster keeps for software, not for a human. It lives in one cluster namespace, and a pod can only use a service account from its own namespace. Every namespace gets one named `default`. A pod that names none is assigned that one.

#### Step 2: Look inside the running container

`kubectl exec` runs a command inside a running container.

```console
$ kubectl exec -n shop web -- ls /var/run/secrets/kubernetes.io/serviceaccount
ca.crt  namespace  token

$ kubectl exec -n shop web -- cat /proc/mounts | grep serviceaccount
tmpfs /run/secrets/kubernetes.io/serviceaccount tmpfs ro,relatime 0 0
```

- `token` is the credential.
- `ca.crt` is a certificate that lets a client confirm it is talking to the real API server.
- `namespace` holds the text `shop`.
- `tmpfs` means the files are held in memory. The path starts with `/run` because in many images `/var/run` is a shortcut to `/run`.

The **node agent** (called the *kubelet*, the program on each node that starts containers) places these files in the container's private mount table. `ro` stops the container from **changing** them. It does not stop it from **reading** them.

#### Step 3: Open the token

The token is one long string in three dot-separated parts. The middle part is JSON encoded in a text-safe form (base64url). Encoding is not encryption, so anyone holding the token can read it. The third part is a signature that lets the API server detect forgery.

Decoded middle part (illustrative, trimmed):

```json
{
  "sub": "system:serviceaccount:shop:default",
  "aud": ["https://kubernetes.default.svc.cluster.local"],
  "iat": 1798156800,
  "exp": 1829692800,
  "kubernetes.io": {
    "namespace": "shop",
    "pod": { "name": "web" },
    "serviceaccount": { "name": "default" },
    "warnafter": 1798160407
  }
}
```

| Field | Meaning |
| --- | --- |
| `sub` | Subject: the identity this token proves |
| `aud` | Audience: who the token is meant for (here, the API server) |
| `iat`, `exp` | Issue and expiry times, in seconds since 1 January 1970 |
| `pod` | The token is tied to this pod. The API server rejects it shortly after the pod is deleted |

Notice the lifetime. The manifest asked for 3607 seconds, but `exp` is a year after `iat`. Many clusters extend this automatically delivered token so that older software keeps working, and `warnafter` marks the originally requested time. Settings differ between clusters, so **read `exp` rather than assuming one hour**.

#### The structure

```mermaid
flowchart TD
    SA["Identity: service account shop/default"] --> SIGN["API server signs a token for this pod"]
    SIGN --> FILE["Node agent writes the token file into the container"]
    CUT["automountServiceAccountToken: false"] -. "no file is delivered" .-> FILE
    FILE --> READ["Any process or bug that can read the file"]
    READ --> REQ["API request carrying the token as a bearer credential"]
    REQ --> AUTHN{"Authentication: is the token valid?"}
    AUTHN -- no --> R401["401 refused"]
    AUTHN -- yes --> AUTHZ{"Authorization: may this identity do it?"}
    AUTHZ -- no --> R403["403 refused"]
    AUTHZ -- yes --> DONE["Request carried out"]
```

**What stealing the token allows:** the thief can make requests as that service account, and gets **exactly what that identity has been granted**, no more and no less.

A `default` account that nobody has granted anything can do very little. But grants live outside the PodSpec. If someone later lets `shop/default` delete pods, every token for that account gains that power, and `web`'s manifest does not change at all.

#### The setting that withholds it

```yaml
spec:
  automountServiceAccountToken: false
```

This is a pod-level field directly under `spec`. It is **not** part of `securityContext`. The same field can also be set at the top level of a ServiceAccount object. When both are set, the pod wins.

| On the ServiceAccount | In the PodSpec | Token file delivered? |
| --- | --- | --- |
| absent | absent | **Yes** |
| `false` | absent | No |
| `false` | `true` | **Yes** |
| absent or `true` | `false` | No |

> **Invariant:** a workload that never calls the cluster API has no token file in any of its containers.
>
> **Probe:** `kubectl exec -n shop web -- ls /var/run/secrets/kubernetes.io/serviceaccount/token` must report that no such file exists. If it prints the path, the invariant is broken.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a bug in an image resizer

A `thumbnailer` pod in `shop` resizes pictures. It names no service account. It has a **file-read bug**: a crafted web request can name any file path and receive that file's contents. Earlier, someone granted `shop/default` permission to delete pods.

**1. Trace the path.**

| Step | Precondition | Action | Gain | Evidence |
| --- | --- | --- | --- | --- |
| A | Token is mounted and the bug reads any path | Request the token file | A copy of the token | Response body is a three-part string |
| B | Attacker's machine can reach the API server | Send an API request with the token | Acts as `shop/default` | Reply names that identity and is not a 401 |
| C | `shop/default` may delete pods | Send delete requests | Pods in `shop` are destroyed | Requests succeed and pods disappear |

If the API server is not reachable from outside, step B needs a stronger foothold: the ability to send requests from inside the pod. A file-read bug alone would not provide that.

**2. Choose the cut point.** Fixing the bug is necessary, but the next bug might read files too. Removing the grant limits the damage. Withholding the token breaks step A **whatever bug is used to read files**, and the resizer loses nothing because it never calls the API.

**3. Write the hardened configuration.**

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: thumbnailer               # its own identity, with nothing granted
  namespace: shop
automountServiceAccountToken: false
---
apiVersion: v1
kind: Pod
metadata:
  name: thumbnailer
  namespace: shop
spec:
  serviceAccountName: thumbnailer
  automountServiceAccountToken: false   # stated here too, so the pod shows it
  containers:
  - name: app
    image: registry.example/thumbnailer@sha256:<digest>
```

**Why both a separate account and `false`?** The `false` removes the credential. The separate account means grants made to `default` never apply to this workload, even if someone turns mounting back on.

**4. Probe it.** Delete the old pod and create the new one, since this setting cannot be edited on a running pod. Run the `ls` probe: it succeeded on the old pod and must fail with "No such file" on the new one. Also confirm the resizer still resizes.

> [!question] Faded step: complete the trace  
> In namespace `shop`:
>
> - ServiceAccount `reporter` sets `automountServiceAccountToken: false`.
> - Pod `report-job` sets `serviceAccountName: reporter` and `automountServiceAccountToken: true`. Its program lists pods.
> - Pod `storefront` sets neither field. It only serves web pages.
> - `shop/default` may still delete pods.
>
> The first line is done for you. Fill in the blanks.
>
> 1. `report-job`: token mounted **yes** (the pod setting wins); identity `system:serviceaccount:shop:reporter`.
> 2. `storefront`: token mounted ____; identity ____; a thief can ____.
> 3. Smallest manifest change: ____.
> 4. Probe and expected result: ____.

> [!check]- Answer & Why  
> 2. Token mounted **yes**; identity `system:serviceaccount:shop:default`; a thief can **delete pods in `shop`**. The `false` on `reporter` has no effect here, because `storefront` does not use `reporter`.  
> 3. Add `automountServiceAccountToken: false` under `storefront`'s `spec`, then recreate the pod. A dedicated `storefront` account and removal of the leftover grant on `default` are worthwhile further layers.  
> 4. `ls` on the token path inside `storefront` must report no such file.
>
> **Why leave `report-job` mounted:** it needs to call the API. Its protection is to give `reporter` only the permission its job requires, which here is listing pods.

#### Misconception repair

**"A pod with no service account listed has no identity."**  
False. It is assigned `default` in its namespace, as the stored manifest in Step 1 shows. An omitted line means an identity **shared** with every other pod in the namespace that also omitted it.

**"Only software written to call the cluster API can use the token."**  
False. The token is a bearer credential: whoever holds the string can present it, using any program on any machine that can reach the API server.

```console
$ curl --cacert ca.crt -H "Authorization: Bearer <copied token>" \
    https://<api-server>:6443/api/v1/namespaces/shop/pods
... pods is forbidden: User "system:serviceaccount:shop:default" cannot list ...
```

This refusal is a 403. **Authentication succeeded**, since the server names the identity. Only authorization said no, and a different grant would change that answer.

**"My container hardening already protects the token."**  
These controls are useful, but none of them stops the container's own process from reading the file.

| Control | Why the token is still readable |
| --- | --- |
| Non-root user | The token file is made readable to the container's user |
| Read-only root filesystem, read-only mount | They block writes, not reads |
| Dropping all capabilities | Reading this file needs no capability |
| Default seccomp profile | Opening and reading files are ordinary allowed calls |

**A container is also not a virtual machine.** Containers on a node share one kernel, and the node holds the token files for its pods. An attacker who breaks out and becomes root on the node can read all of them.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A reviewer says: "This pod runs as non-root, has a read-only root filesystem and drops all capabilities, so its token is safe." In two or three sentences, explain the error and name the setting that addresses it.

> [!check]- Answer & Why  
> Those settings limit what a process can **change** and which privileged operations it can perform. Reading the token is an unprivileged read of a file that was deliberately made available to the container, so a foothold in the app can copy it. If the workload does not need the API, set `automountServiceAccountToken: false` so there is no file to read.

> [!question] 2. Apply it to a new bundle  
> Containerfile for a log-shipping agent:
>
> 
>
```dockerfile
FROM registry.example/log-agent-base@sha256:<digest>
USER 0
```
>
> Its pod:
>
> 
>
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: log-ship
  namespace: ops
spec:
  automountServiceAccountToken: false
  containers:
  - name: agent
    image: registry.example/log-agent@sha256:<digest>
    volumeMounts:
    - name: node-files
      mountPath: /host
      readOnly: true
  volumes:
  - name: node-files
    hostPath:
      path: /var/lib
```
>
> The image in the pod is built from that containerfile and keeps `USER 0`. Another pod on the same node, `deployer`, has a mounted token whose identity may delete pods in `ops`. The agent only needs files under `/var/log`.
>
> Assume an attacker can run commands in `log-ship`. Trace what they gain, fix the manifest, and give an invariant with a probe.

> [!check]- Answer & Why  
> **Own token:** none, because `log-ship` turned mounting off.
>
> **Path:**
>
> 1. Commands run as UID 0 in `log-ship`, and `/var/lib` from the node is visible at `/host`.
> 2. `/var/lib/kubelet` is inside that tree. The attacker reads `deployer`'s token under `/host/kubelet/pods/<pod-uid>/volumes/kubernetes.io~projected/kube-api-access-*/token`.
> 3. With network reach to the API server, they present it and delete pods in `ops`.
>
> **Why the two safeguards fail:** `automountServiceAccountToken: false` covers only this pod's own token, and `readOnly: true` still permits reading. The same path exposes every mounted token on that node.
>
> **Fix:** change the hostPath to `path: /var/log` and recreate the pod. Keep `readOnly: true` and automount off.
>
> **Invariant:** no pod's token file is reachable from `log-ship`.
>
> **Probe:** `kubectl exec -n ops log-ship -- find /host -name token` must **run successfully and print nothing**. On the old manifest it prints token paths, so the probe can fail. A "command not found" error is not a pass.

---

### Retention Anchors

**Core primitives**

- **Service account:** a namespaced identity for software, written `system:serviceaccount:<namespace>:<name>`.
- **Token file:** the bearer credential at `/var/run/secrets/kubernetes.io/serviceaccount/token`.
- **Automount setting:** `automountServiceAccountToken: false`, on the pod or the service account, with the pod taking precedence.

**Causal edges**

- No account named → `default` assigned → token mounted unless switched off.
- File read → token copied → requests authenticate as that account → damage is limited by its grants.
- Grant added to an account → existing tokens for it gain that power, with no PodSpec change.

**Boundary conditions**

- Turning off automount removes the **automatic** token file. The pod still has an identity, and a token volume written explicitly into the manifest is still delivered.
- It does not revoke a token already copied. Deleting the pod that the token is tied to does that.
- It does not protect other pods' tokens from node root or from a broad hostPath.

**Link back:** `sub` is the identity, the token is the credential, and the grants are the permissions. The next unit maps how those grants are recorded and how far they reach.
