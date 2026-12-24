## Configuration, Secrets, and Permissions

### Advance Organizer

**Where you are.** You can package a service into an image and have Kubernetes keep copies of it running. This unit answers two operating questions: how does a running copy receive its settings and passwords, and who else can see or change them?

**Refreshers.**

- *Pods, Deployments, and Labels:* a Deployment keeps a chosen number of identical Pods running, built from a template, and finds them by their labels.
- *Hardening a Production Image:* an image should run as a non-root user and must not contain secrets in any layer.

**The problem.** The same image should run in testing and in production with different settings. You did this for single containers with environment variables and mounts. In a cluster, those values need to live somewhere central, and many people and programs can reach that central place.

**Words used in this unit.**

| Term | Plain meaning |
| --- | --- |
| Object | One record stored by the API server, such as a Deployment |
| Manifest | A YAML file describing an object you want |
| `kubectl` | The command-line program that sends requests to the API server |
| `kubectl exec` | Runs a command inside a running container, much as `nsenter` enters its namespaces |
| Kubernetes namespace | A named folder for objects, such as `shop`. It is **not** a Linux namespace and by itself isolates no processes |

**Lab default.** All commands assume a disposable single-node cluster inside your snapshot-and-restore VM, with you as its administrator.

> [!question] Entry Prediction  
> A Pod reads `LOG_LEVEL=info` from a central settings object in two ways: as an environment variable and as a mounted file. You change the object to `debug` and wait five minutes without touching the Pod.
>
> 1. What does the environment variable say? What does the file say?
> 2. A colleague is forbidden to read the password object but is allowed to create Pods in the same folder. Can they learn the password?
>
> Write down both answers and one reason for each.

> [!check]- Answer & Why
>
> 1. The variable still says `info`; the file says `debug`. A process receives its environment as a copy when it starts, and nothing outside rewrites that copy. A mounted file lives in the filesystem, where the node's agent can replace it.
> 2. Yes. They can create a Pod that asks for the password to be mounted, running a program they chose. The permission check covers creating the Pod and does not separately ask whether they may read the password.

### Concrete-to-Abstract Model

#### Case 1: a setting (ConfigMap)

A **ConfigMap** is an object that holds named text values that are not sensitive.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: quote-config     # how Pods refer to it
  namespace: shop        # which folder it lives in
data:
  LOG_LEVEL: "info"      # key: value, always text
```

Keep numbers and words like `true` in quotes. Otherwise YAML type coercion turns them into non-text and the API server rejects the object.

The image contains no log level. A Pod template says "take `LOG_LEVEL` from `quote-config`", and the kubelet (the agent on each node) fetches it when starting the container.

#### The two delivery paths

```mermaid
flowchart TD
  CM["ConfigMap stored in etcd"] --> API["API server"]
  API --> K["kubelet on the node"]
  K -->|"copied once, at container start"| ENV["Environment in process memory"]
  K -->|"written as files, refreshed later"| DIR["Node directory mounted into container"]
  ENV --> APP["Application process"]
  DIR -->|"only when the program reads again"| APP
```

- **Environment variable.** The kubelet hands the value to the container runtime, and it becomes part of the new process's environment. Changing the ConfigMap afterwards changes a record in etcd, not the memory of that process.
- **Mounted file.** The kubelet writes one file per key into a directory on the node and mounts it into the container's mount namespace. It checks periodically and swaps in new content, typically within a minute or two. The swap uses a *symlink* (a file that points to another path), so readers see either the old set of files or the new one.

A new file on disk does not make a program notice it. A program that reads the file only at startup keeps the old value in memory.

#### Case 2: a password (Secret)

A **Secret** is an object for sensitive values. It reaches a Pod by the same two paths.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: quote-db
  namespace: shop
stringData:              # you write plain text here
  password: hunter2      # practice value only
```

When you read it back, the API shows `data.password: aHVudGVyMg==`. This is **base64**, a way of writing any bytes using 64 printable characters. It regroups bits: three 8-bit bytes become four 6-bit numbers, because $3 \times 8 = 4 \times 6 = 24$.

| Step | `h` | `u` | `n` |  |
| --- | --- | --- | --- | --- |
| Bytes (8 bits each) | `01101000` | `01110101` | `01101110` |  |
| Same bits in groups of 6 | `011010` | `000111` | `010101` | `101110` |
| As numbers | 26 | 7 | 21 | 46 |
| Looked up in the public alphabet | `a` | `H` | `V` | `u` |

No step used a password or key, so anyone can run the steps backwards.

So what does a separate Secret type buy you?

| Protection | What it does | What it does not do |
| --- | --- | --- |
| Separate object type | Permission to read Secrets can be granted apart from ConfigMaps | Grants or removes nothing by itself |
| Memory-backed mount (`tmpfs`, a filesystem held in RAM) | The kubelet does not write mounted Secret files to the node's disk | Does not hide them from root on the node |
| **Encryption at rest** (etcd's copy is scrambled with a key) | Protects stolen etcd disks and backups | Off by default in upstream Kubernetes; authorized API readers still get plain values |

Some cluster distributions turn encryption at rest on, so check yours. A Secret manifest committed to a code repository is as exposed as the password written in plain text.

#### Case 3: who may ask (ServiceAccounts and RBAC)

Every request to the API server has a caller. The server first establishes **who you are** (authentication), then **whether you may do this** (authorization).

People arrive as *users*. Programs in Pods arrive as a **ServiceAccount**, an identity that lives in a Kubernetes namespace. A Pod proves it with a *token*: a signed string, mounted as a file, that expires and gets replaced. Whoever holds a valid token can act as that account.

**RBAC** (role-based access control) decides what an identity may do, using two objects:

| Object | Answers | Example |
| --- | --- | --- |
| **Role** | *What* actions on *which* objects, in one namespace | "`get` the ConfigMap `quote-config`" |
| **RoleBinding** | *Who* receives that Role | "ServiceAccount `config-watcher`" |

The actions are called **verbs**: `get`, `list`, `watch` (stream changes), `create`, `update`, `patch`, `delete`. A request is refused unless some binding allows it. RBAC has no "deny" entry, so permissions from several bindings add up.

`ClusterRole` and `ClusterRoleBinding` are the cluster-wide counterparts. A ClusterRoleBinding applies in every namespace.

#### The structure and the invariant

```mermaid
flowchart LR
  WHO["Person or ServiceAccount"] --> CHECK{"RBAC: may you read this Secret?"}
  CHECK -->|"yes"| VALUE["Secret value"]
  CHECK -->|"no"| NO["Refused"]
  WHO -->|"RBAC: may you create a Pod?"| POD["Pod that mounts the Secret"]
  POD --> VALUE
  ROOT["Node root or holder of unencrypted etcd data"] -->|"RBAC not consulted"| VALUE
```

> **Invariant.** A value is readable by everyone who has *any* path to it, not only those allowed to `get` the object. An environment value is fixed for the life of that container process; a mounted file follows the object after a delay.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: deliver, observe, restrict

**Step 1: create the folder and the values.**

```bash
kubectl create namespace shop
kubectl -n shop create configmap quote-config --from-literal=LOG_LEVEL=info
kubectl -n shop create secret generic quote-db --from-literal=password=hunter2
```

*Why:* the values exist apart from any image. (`--from-literal` leaves the password in your shell history. Outside a lab, use `--from-file` with a protected file.)

**Step 2: save this as `quote.yaml`.** Braces `{}` are a YAML map written on one line.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata: {name: quote-api, namespace: shop}
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: quote-api, namespace: shop}
spec:
  replicas: 1
  selector:
    matchLabels: {app: quote-api}
  template:
    metadata:
      labels: {app: quote-api}
    spec:
      serviceAccountName: quote-api
      automountServiceAccountToken: false
      terminationGracePeriodSeconds: 1     # lab shortcut: sleep ignores SIGTERM as PID 1
      securityContext: {runAsUser: 10001, runAsGroup: 10001, fsGroup: 10001}
      containers:
      - name: app
        image: busybox:1.36                # stands in for your service
        command: ["sh", "-c", "exec sleep 86400"]
        env:
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef: {name: quote-config, key: LOG_LEVEL}
        volumeMounts:
        - {name: settings, mountPath: /etc/quote, readOnly: true}
        - {name: db, mountPath: /etc/quote-secret, readOnly: true}
      volumes:
      - name: settings
        configMap: {name: quote-config}
      - name: db
        secret: {secretName: quote-db, defaultMode: 0440}
```

| Choice | Why |
| --- | --- |
| Own ServiceAccount | Permissions given to other identities do not leak into this Pod |
| `automountServiceAccountToken: false` | The program never calls the API, so it should hold no token |
| Password as a file | Environment variables are inherited by child processes and often end up in debug dumps |
| `defaultMode: 0440` with `fsGroup` | Owner and group may read; the non-root process reads through group `10001` |

In this YAML, the leading zero in `0440` means octal, the permission-bit notation you know.

**Step 3: apply and verify.**

```bash
kubectl apply -f quote.yaml
kubectl -n shop rollout status deployment/quote-api
kubectl -n shop exec deploy/quote-api -- ls -lL /etc/quote-secret
```

Expect `-r--r-----`, owner `root`, group `10001`, file `password`. *Why:* this confirms the process can read the file and unrelated users in the container cannot.

**Step 4: change the setting and compare both paths.**

```bash
kubectl -n shop patch configmap quote-config -p '{"data":{"LOG_LEVEL":"debug"}}'
sleep 120
kubectl -n shop exec deploy/quote-api -- sh -c \
  'tr "\0" "\n" < /proc/1/environ | grep LOG_LEVEL; cat /etc/quote/LOG_LEVEL'
```

Expected output:

```text
LOG_LEVEL=info
debug
```

*Why:* `/proc/1/environ` shows the environment PID 1 was started with. The file was refreshed by the kubelet; the process environment was not.

**Step 5: replace the Pod.**

```bash
kubectl -n shop rollout restart deployment/quote-api
kubectl -n shop rollout status deployment/quote-api
```

Repeat the Step 4 `exec`: both now say `debug`. *Why:* a new Pod means a new process, built from the current object.

**Step 6: grant one narrow permission.** A second program, `config-watcher`, must read this one ConfigMap through the API. Save as `watch-rbac.yaml` and apply it.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata: {name: config-watcher, namespace: shop}
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: {name: read-quote-config, namespace: shop}
rules:
- apiGroups: [""]                 # "" is the core group: ConfigMaps, Secrets, Pods
  resources: ["configmaps"]
  resourceNames: ["quote-config"] # only this object
  verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: {name: config-watcher-reads, namespace: shop}
subjects:
- {kind: ServiceAccount, name: config-watcher, namespace: shop}
roleRef: {apiGroup: rbac.authorization.k8s.io, kind: Role, name: read-quote-config}
```

**Step 7: test what is allowed *and* what is refused.** `--as` asks the question on behalf of another identity.

```bash
SA=system:serviceaccount:shop:config-watcher
kubectl auth can-i get configmaps/quote-config    --as=$SA -n shop     # yes
kubectl auth can-i update configmaps/quote-config --as=$SA -n shop     # no
kubectl auth can-i get secrets/quote-db           --as=$SA -n shop     # no
kubectl auth can-i get configmaps/quote-config    --as=$SA -n default  # no
```

*Why:* a single "yes" would not show that the grant is narrow.

Note that `quote-api` needed **no Role at all** to receive its password. The kubelet fetches values named in the Pod's template. RBAC matters for `quote-api` only if its program calls the API itself.

#### The access ledger

This is the statement you should be able to write for any value.

| Object | Who can read it | Who can change it |
| --- | --- | --- |
| ConfigMap `quote-config` | Administrators; `config-watcher`; anyone granted `get`, `list`, or `watch`; the `quote-api` program | Administrators; anyone granted `create`, `update`, `patch`, or `delete` |
| Secret `quote-db` | Administrators; anyone granted `get`, `list`, or `watch`; the `quote-api` program | Administrators; anyone granted `create`, `update`, `patch`, or `delete` |
| Indirect paths to either | Anyone who can create or modify Pods or Deployments in `shop`, or `exec` into a Pod holding the value; node root; holders of unencrypted etcd data | Holders of etcd write access bypass the API entirely |

`list` on Secrets returns their full contents, not only their names. Also guard permission to edit Roles and RoleBindings, since it changes this table. By default, RBAC stops people from granting permissions they do not already hold.

#### Faded step: you complete the grant

> [!question] Fill the blanks  
> A program called `release-bot` must change `LOG_LEVEL` in `quote-config` using `kubectl patch`, and touch nothing else. Its ServiceAccount already exists.
>
> 
>
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: {name: edit-quote-config, namespace: shop}
rules:
- apiGroups: [""]
  resources: [____]
  resourceNames: [____]
  verbs: [____]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: {name: release-bot-edits, namespace: shop}
subjects:
- {kind: ____, name: ____, namespace: shop}
roleRef: {apiGroup: rbac.authorization.k8s.io, kind: ____, name: ____}
```
>
> Then predict: after `release-bot` patches the value, does the running `quote-api` environment change? Can `release-bot` restart the Deployment?

> [!check]- Answer & Why
>
> - `resources: ["configmaps"]`, `resourceNames: ["quote-config"]`, `verbs: ["get", "patch"]`. `kubectl patch` reads the object before sending the change, so it needs both.
> - Subject: `kind: ServiceAccount`, `name: release-bot`. Reference: `kind: Role`, `name: edit-quote-config`.
> - The environment does not change, because the process keeps its startup copy.
> - It cannot restart the Deployment, since it has no permission on `deployments`.
>
> Treat this write access as powerful. If a ConfigMap held the database hostname, its editor could point the service at their own server and collect the password when the service next connects.

#### Misconception repair

**"The Secret is base64, so it is encrypted."** It is not. Encryption requires a key that an outsider lacks. Test it:

```bash
kubectl -n shop get secret quote-db -o jsonpath='{.data.password}' | base64 -d
```

This prints `hunter2` with no key. The command succeeds because *you* are allowed to `get` the Secret. RBAC is the gate; base64 is only a text format.

**"I edited the ConfigMap, so the running Pods have the new setting."** Environment variables do not change, as Step 4 showed. Mounted files change after a delay, and the program must read them again.

#### Where the model breaks

| Situation | What happens |
| --- | --- |
| A single file is mounted with `subPath` (a volume option that mounts one item instead of the whole directory) | That file is **not** refreshed |
| A container restarts inside the same Pod | It gets *current* values in its environment, so replicas can disagree |
| You edit a ConfigMap in place, then roll back the Deployment | The old template returns, but the ConfigMap keeps its new contents |
| The object has `immutable: true` | Its data cannot be edited; delete and recreate it, or create a new name |
| The value is very large | ConfigMaps and Secrets are limited to 1 MiB |

For controlled releases, create `quote-config-v2`, then point the Deployment template at it. The template change triggers a rolling update, and rolling back restores the old reference. Keep the old object until you no longer need to roll back.

### Exit Check (Production & Transfer)

Answer both without scrolling up.

> [!question] 1. Explain the cause  
> After a ConfigMap edit, one Pod has three replicas of history to explain: replica A reports `info` from its environment, replica B reports `debug` from its environment, and both mounted files say `debug`. Nobody changed the Deployment. Explain how this happened and how to make A and B agree.

> [!check]- Answer & Why  
> Replica A's container started before the edit, so its process received `info` as a startup copy. Replica B's container started or restarted after the edit, so it received `debug`. Both mounted files were refreshed by the kubelet.
>
> Run `kubectl rollout restart` so every replica is replaced and started from the current object. Editing the ConfigMap again would not fix A's environment. To prevent a repeat, use a new ConfigMap name for each change.

> [!question] 2. Apply it to a new service  
> In namespace `notify`, a Deployment `mailer` needs a mail server hostname (read once at startup) and an API key (rotated monthly, read again before every send). It never calls the Kubernetes API. A user, `dana`, may `get`, `list`, and `watch` Pods, and may `get`, `update`, and `patch` Deployments. She has no permission on Secrets and cannot `exec`.
>
> 1. Choose the objects, delivery methods, and identity settings.
> 2. A teammate says, "Dana cannot read the API key." Is that right?
> 3. After changing the hostname and rotating the key, what must be restarted?
> 4. What would you change about Dana's access?

> [!check]- Answer & Why
>
> 1. Put the hostname in a ConfigMap, delivered as an environment variable or file. Put the key in a Secret mounted as a directory **without** `subPath`, so it refreshes. Use mode `0440` with a matching `fsGroup` and a non-root user. Give `mailer` its own ServiceAccount, disable the token mount, and create no Role for it.
> 2. It is wrong. Dana can patch the Deployment so its container runs her command, which reads the mounted key and sends it over HTTP to a server she controls. This needs neither Secret permission nor `exec`, and Pod traffic is allowed by default.
> 3. The hostname requires replacing the Pods, because the program reads it only at startup. The key requires no restart: the file refreshes and the program reads it before each send. Keep the old key valid until every Pod has the new file.
> 4. Remove `update` and `patch` on Deployments unless she is trusted with every Secret and ServiceAccount in `notify`. Have her changes reviewed and applied by someone who is. Network egress rules can make sending data out harder, but they do not remove her ability to control code that holds the key.

### Retention Anchors

**Core primitives**

- **ConfigMap:** named non-sensitive values.
- **Secret:** sensitive values, separately controllable, base64 in API output.
- **ServiceAccount:** the identity of a program in a Pod.
- **Role + RoleBinding:** what is allowed + who receives it, within a namespace.

**Causal edges**

- Container start → environment copied → later edits do not reach it.
- Object edit → kubelet refreshes mounted files → program must read again.
- Permission to run code in a namespace → access to that namespace's Secrets.

**Boundary conditions**

- `subPath` mounts do not refresh.
- Base64 gives no secrecy; encryption at rest does not restrict authorized API readers.
- RBAC governs API requests, not node root or direct access to etcd data.

**Before moving on,** pick any value your service uses and say aloud: how it arrives, when a change takes effect, who can read it, and who can change it.
