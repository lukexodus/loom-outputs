## RBAC as a Permission Graph

### Advance Organizer

**Goal.** Given a set of cluster manifests, you will work out by hand what one service account may do in each cluster namespace. You will then write the narrowest permission objects that meet a stated need.

**What you already have.** A pod runs as a service account identity, and unless token automounting is turned off, a process in the pod that can read the token file can send API requests as that identity.

**Where this fits.** Earlier you separated three things:

- A **credential** (here, the token) is what gets presented.
- **Authentication** decides *who* is asking.
- **Authorization** decides *whether that identity may do this*.

This unit is about the third. The mechanism is **role-based access control (RBAC)**, which means permissions are written as named lists and then handed to identities.

**When to use this procedure.** Use it whenever a bundle of manifests includes a service account and you need to know what its token is worth. This unit assumes that RBAC is the only thing authorizing requests and that the listing you are given is complete. Both assumptions are tested under Boundary Conditions.

> [!question] Entry Prediction  
> A service account `viewer` lives in namespace `shop`.
>
> 1. A reusable permission list of kind `ClusterRole` allows `get` and `list` on pods. A link object in `shop` hands it to `viewer`.
> 2. Later, someone wants `viewer` limited to `get`. They add a second list in `shop` that allows only `get` on pods, and link it to `viewer` too.
>
> Can `viewer` now list pods in `shop`? Can it list pods in `billing`? Write down your answers and reasons before opening the key.

> [!check]- Answer & Why  
> **`shop`: yes.** The second list adds `get`, which `viewer` already had. It cannot take `list` away, because RBAC has no way to write "do not allow".
>
> **`billing`: no.** The word `Cluster` in `ClusterRole` says where the *list* is defined, which is outside any namespace. It does not say where the permission applies. The link object is in `shop`, so the permission applies in `shop` only.

---

### Conceptual Why + Worked Example

#### Every request is a small set of facts

The cluster API server turns each request into facts that it can check. For example, `GET /api/v1/namespaces/shop/pods` becomes:

| Fact | Value | Meaning |
| --- | --- | --- |
| Who | `system:serviceaccount:ops:dashboard` | Full name of service account `dashboard` in namespace `ops` |
| **Verb** | `list` | The kind of operation |
| **API group** | `""` | A named family of resource types. The core family has an empty name. |
| **Resource** | `pods` | The type of object |
| Namespace | `shop` | Where |

The verb comes from the form of the request:

| Request | Verb |
| --- | --- |
| Read one named object | `get` |
| Read the whole collection | `list` (returns full objects, not only names) |
| Stream changes | `watch` |
| `POST` | `create` |
| `PUT` (replace) | `update` |
| `PATCH` (change part) | `patch` |
| Delete one, or delete a collection | `delete`, `deletecollection` |

A refused request gets status 403 and a message that names these facts:

```text
pods is forbidden: User "system:serviceaccount:ops:dashboard" cannot list
resource "pods" in API group "" in the namespace "billing"
```

#### Concept 1: the verb-resource rule

A **rule** says which verbs are allowed on which resource types in which API groups.

```yaml
- apiGroups: [""]
  resources: ["pods", "configmaps"]
  verbs: ["get", "delete"]
```

The lists **multiply**. This rule allows `get` pods, `delete` pods, `get` configmaps, and `delete` configmaps. If you only meant to delete configmaps, you need two separate rules.

Two refinements matter:

- A **subresource** is a sub-part of an object with its own permission, written with a slash. `pods/log` is separate from `pods`.
- `resourceNames: ["banner"]` limits a rule to objects with those names.

#### Concept 2: Role and ClusterRole

Both are **named lists of rules**. On its own, neither grants anything to anyone.

| Kind | Where it is defined | What it can describe |
| --- | --- | --- |
| `Role` | Inside one namespace | Resources in that namespace |
| `ClusterRole` | Outside all namespaces | Namespaced resources, and also cluster-wide ones such as `nodes` (the machines) |

#### Concept 3: the binding and its scope

A **binding** hands one role to one or more **subjects** (the identities receiving it). The binding decides **scope**, meaning where the rules apply.

| Binding kind | May reference | Where the rules apply |
| --- | --- | --- |
| `RoleBinding` | A `Role` in the same namespace, or a `ClusterRole` | Only the binding's own namespace |
| `ClusterRoleBinding` | A `ClusterRole` only | Every namespace, plus cluster-wide resources |

This split exists for reuse. You can write "read pods" once as a `ClusterRole`, then hand it out one namespace at a time with `RoleBinding`s.

#### Worked example: the dashboard

The pod:

```yaml
apiVersion: v1
kind: Pod
metadata: {name: dashboard, namespace: ops}
spec:
  serviceAccountName: dashboard      # the identity whose token is mounted
  containers:
  - name: web
    image: registry.example/dashboard:1.4
```

One of the roles and its binding, in full:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata: {name: pod-reader}
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: {name: dashboard-pods, namespace: shop}   # scope: shop
subjects:
- {kind: ServiceAccount, name: dashboard, namespace: ops}   # who
roleRef:                                                    # which list
  {apiGroup: rbac.authorization.k8s.io, kind: ClusterRole, name: pod-reader}
```

The complete listing, in short form (all resources are in group `""`):

| Binding | Kind and scope | Role it references | Rules in that role |
| --- | --- | --- | --- |
| B1 | RoleBinding in `shop` | ClusterRole `pod-reader` | pods: get, list, watch |
| B2 | RoleBinding in `shop` | Role `config-editor` | configmaps: get, update |
| B3 | RoleBinding in `shop` | Role `config-readonly` | configmaps: get, list |
| B4 | ClusterRoleBinding | ClusterRole `node-lister` | nodes: get, list |

All four name `ops/dashboard` as subject. The author added B3 hoping to make configmaps read-only.

#### The listing as a graph

A **graph** is dots joined by arrows. Start at the identity and follow each path to a set of rules. The arrows show your reading order; in the YAML, the binding is the object that names both ends.

```mermaid
flowchart LR
    SA["ServiceAccount ops/dashboard"]
    SA --> B1["B1: scope shop"] --> R1["ClusterRole pod-reader<br/>pods: get, list, watch"]
    SA --> B2["B2: scope shop"] --> R2["Role config-editor<br/>configmaps: get, update"]
    SA --> B3["B3: scope shop"] --> R3["Role config-readonly<br/>configmaps: get, list"]
    SA --> B4["B4: scope whole cluster"] --> R4["ClusterRole node-lister<br/>nodes: get, list"]
```

A request is allowed if **at least one path** covers all of it: group, resource, verb, namespace, and name where the rule restricts names. With no such path, it is refused.

In compact form, for an identity $s$:

$$
\text{Allowed}(s)=\bigcup_{b \text{ names } s}\ \text{scope}(b)\times\text{rules}(\text{role}(b))
$$

Here $\bigcup$ means "pool everything together". Pooling only adds, so the order of bindings never matters and no path can cancel another.

#### The procedure, applied

**Step 1. List every name the identity answers to.** A binding can name a **group**, which is a label covering many identities. This service account is matched by:

- itself, `ops/dashboard`
- `system:serviceaccounts` (all service accounts)
- `system:serviceaccounts:ops` (all service accounts in `ops`)
- `system:authenticated` (every authenticated identity)

*Why:* a grant to any of these reaches the account even though its own name never appears.

**Step 2. Collect the matching bindings.** B1 to B4 match. The listing has no group bindings.

**Step 3. Take scope from the binding and rules from the role.** *Why:* the two answers live in different objects, and mixing them up is the most common error.

**Step 4. Pool into a table.**

| Resource | `ops` | `shop` | `billing` | Cluster-wide |
| --- | --- | --- | --- | --- |
| pods | none | get, list, watch | none | none |
| configmaps | none | get, **update**, list | none | none |
| nodes | n/a | n/a | n/a | get, list |

Notice two results. The account has nothing from these rules in `ops`, its own home namespace. And `update` survives B3.

**What this is worth to an attacker**, in precondition, action, gain form:

- *Precondition:* code execution in the dashboard container and a readable token file.
- *Action:* send `PUT` for a configmap in `shop` with that token.
- *Gain:* change configuration that `shop` programs may read.

#### Writing the narrowest grant

**Stated need:** the dashboard lists pods in `shop` and reads the one configmap `banner` in `shop`. It does nothing else.

**Step 5. Turn the need into requests.** These are `list` on pods in `shop`, and `get` on the configmap named `banner` in `shop`.

**Step 6. Write rules for exactly those requests, at the smallest scope.**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: {name: dashboard-read, namespace: shop}
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["list"]              # not get or watch: the need does not use them
- apiGroups: [""]
  resources: ["configmaps"]
  resourceNames: ["banner"]    # one object, not every configmap
  verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: {name: dashboard-read, namespace: shop}
subjects:
- {kind: ServiceAccount, name: dashboard, namespace: ops}
roleRef:
  {apiGroup: rbac.authorization.k8s.io, kind: Role, name: dashboard-read}
```

**Step 7. Delete B1, B2, B3, and B4.** *Why:* adding a narrow role removes nothing. Each old binding is its own path, so deleting it is the cut point. Leave `pod-reader` itself in place, since other bindings may use it.

**Invariant and probe.** "No path from `ops/dashboard` contains `update`." To probe it, repeat Steps 1 to 4 on the new files. The check fails if `update` appears anywhere. The old listing fails it.

---

### Faded Example

Service account `reporter` lives in namespace `analytics`. The other namespaces are `shop` and `billing`.

| Binding | Kind and scope | Subject | Role and rules |
| --- | --- | --- | --- |
| B1 | RoleBinding in `shop` | ServiceAccount `analytics/reporter` | ClusterRole `log-reader`: pods get, list; pods/log get |
| B2 | RoleBinding in `billing` | Group `system:serviceaccounts:analytics` | ClusterRole `log-reader` |
| B3 | ClusterRoleBinding | ServiceAccount `analytics/reporter` | ClusterRole `event-reader`: events list |
| B4 | RoleBinding in `analytics` | ServiceAccount `shop/reporter` | Role `pod-cleaner`: pods delete |

**Step 1 (done).** The names are `analytics/reporter`, `system:serviceaccounts`, `system:serviceaccounts:analytics`, and `system:authenticated`.

**Steps 2 and 3 (first row done).** B1 matches by name. Its scope is `shop`, with pods get, list and pods/log get.

> [!question] Fill the gaps
>
> 1. Which of B2, B3, and B4 match, and with what scope?
> 2. Build the table for `analytics`, `shop`, and `billing`.
> 3. The need: a program lists the pods in `shop`, then fetches their logs, and does nothing else. Write the rules, say which kind of binding you use, and say what you remove.

> [!check]- Answer & Why  
> **1. Matches**
>
> - **B2 matches** through the group. Its scope is `billing`.
> - **B3 matches** by name. Its scope is the whole cluster.
> - **B4 does not match.** `shop/reporter` is a different identity from `analytics/reporter`. A service account is identified by namespace *and* name.
>
> **2. Table**
>
| Resource | `analytics` | `shop` | `billing` |
| --- | --- | --- | --- |
| pods | none | get, list | get, list |
| pods/log | none | get | get |
| events | list | list | list |
>
> B3 also applies to namespaces created in the future.
>
> **3. Narrowest grant:** a `Role` in `shop` with a `RoleBinding` in `shop` naming `analytics/reporter`.
>
> 
>
```yaml
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["list"]
- apiGroups: [""]
  resources: ["pods/log"]
  verbs: ["get"]
```
>
> No `resourceNames` is used, because the program discovers pod names at run time.
>
> **Remove** B1 and B3. B2 also has to go, but it covers *every* service account in `analytics`. First find out which of them rely on it and give those their own bindings. While B2 exists, `reporter` keeps its `billing` access, whatever else you add.

---

### Boundary Conditions & Failure Modes

#### Where the hand computation can be wrong

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Listing is partial | A forgotten binding, often to a group, adds access | Include every binding in every namespace. Clusters also ship default bindings, such as basic API discovery for `system:authenticated`. |
| Another authorization mechanism is enabled | It may allow requests RBAC does not, and some can explicitly refuse | Check how the API server is configured. "No deny" is a fact about RBAC. |
| Files differ from the live cluster | Someone changed objects directly | Compute from what the cluster actually stores. |
| A role is edited later | Every binding that references it changes at once | Before editing a shared role, find all of its bindings. |
| `roleRef` names a missing role | It grants nothing today, but starts granting if that role is created | Delete such dangling bindings. |

#### Where intuition about scope fails

- **All-namespace requests.** Listing pods across the whole cluster needs a `ClusterRoleBinding`. Having a `RoleBinding` in every namespace does not add up to it.
- **Nodes through a RoleBinding.** A `ClusterRole` with `nodes` rules, attached by a `RoleBinding`, gives no access to nodes.
- **Name limits.** `resourceNames` cannot restrict `create` of a new top-level object or `deletecollection`. For `list` and `watch`, the client must also filter its request to that exact name.
- **Subresources.** Permission on `pods` does not include `pods/log`. Some client tools read the pod before reading its log, so they need both.
- **Wildcards.** `"*"` matches everything in that field, including resource types added later. Removing wildcards does not by itself make a grant narrow, because a fully spelled-out list bound cluster-wide still reaches every namespace.

#### What RBAC does not do

A **cluster namespace is not a kernel namespace**. A `RoleBinding` in `shop` limits API requests; it does not isolate `shop` containers from other containers on the same node, which share one kernel. A copied token is also still a bearer credential: it can be used from anywhere that can reach the API server, for as long as it remains valid.

The table you build lists **direct** permissions only. What an allowed change can cause afterwards is a separate question.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the syncer  
> Service account `syncer` lives in namespace `tools`. The other namespaces are `web` and `api`.
>
| Binding | Kind and scope | Subject | Role and rules |
| --- | --- | --- | --- |
| B1 | RoleBinding in `web` | SA `tools/syncer` | ClusterRole `cm-manager`: configmaps get, list, create, update, delete |
| B2 | RoleBinding in `web` | SA `tools/syncer` | Role `viewer`: deployments (group `apps`) get, list |
| B3 | RoleBinding in `api` | Group `system:serviceaccounts` | Role `viewer` (none exists in `api`) |
| B4 | ClusterRoleBinding | SA `web/syncer` | ClusterRole `cm-manager` |
| B5 | RoleBinding in `api` | SA `tools/syncer` | ClusterRole `cm-reader`: configmaps get |
>
> The program's only two requests are:
>
> - `GET /api/v1/namespaces/web/configmaps/flags`
> - `PUT /api/v1/namespaces/api/configmaps/flags` (the object already exists)
>
> Compute what `tools/syncer` may do in each namespace. Does the current setup meet the need? Write the narrowest replacement and one invariant with a check that can fail.

> [!check]- Answer & Why  
> **Current permissions**
>
| Resource | `tools` | `web` | `api` |
| --- | --- | --- | --- |
| configmaps | none | get, list, create, update, delete | get |
| deployments | none | get, list | none |
>
> - B3 grants nothing. A `RoleBinding` in `api` looks for the `Role` in `api`, not the one in `web`.
> - B4 names `web/syncer`, a different identity. It is worth reporting, but it does not affect this account.
>
> **The need is not met.** `update` in `api` is missing, so the `PUT` is refused. The setup is too broad in `web` and too narrow in `api` at the same time.
>
> **Replacement:** one `Role` and one `RoleBinding` in each of two namespaces, both bindings naming `tools/syncer`.
>
> 
>
```yaml
# rules of the Role in web
- {apiGroups: [""], resources: ["configmaps"], resourceNames: ["flags"], verbs: ["get"]}
# rules of the Role in api
- {apiGroups: [""], resources: ["configmaps"], resourceNames: ["flags"], verbs: ["update"]}
```
>
> Delete B1, B2, and B5. Also delete B3: if someone later creates a `Role` named `viewer` in `api`, every service account would receive it.
>
> **Invariant:** `tools/syncer` can change only the configmap `flags` in `api`. **Check:** recompute the table and look for any `create`, `update`, `patch`, `delete`, or `deletecollection` outside that one entry. The original listing fails because of B1.

> [!question] Transfer: "we removed the wildcards"  
> A `ClusterRole` named `helper-role` spells out every entry: pods get, list, watch, delete; pods/log get; configmaps get, list, update. A `ClusterRoleBinding` gives it to `staging/helper`. To "lock down billing", a teammate added a `Role` in `billing` allowing only get on pods, and bound it to `helper`. The stated need is that `helper` works only in `staging` and uses every permission in `helper-role` there.
>
> 1. What can `helper` do in `billing`?
> 2. A namespace `payments` is created tomorrow with no bindings of its own. What can `helper` do there?
> 3. What is the smallest correct change?

> [!check]- Answer & Why
>
> 1. **Everything in `helper-role`.** The `ClusterRoleBinding` already applies in `billing`. The extra `Role` adds a duplicate of `get` on pods and restricts nothing.
> 2. **Everything in `helper-role`.** A cluster-wide binding covers namespaces that did not exist when it was written.
> 3. Replace the `ClusterRoleBinding` with a `RoleBinding` in `staging` that references the same `ClusterRole`. Delete the extra role and binding in `billing`. The rules were never the problem here; the **scope** was. A `ClusterRole` reached through a `RoleBinding` stays inside that namespace.

---

### Retention Anchors

**Decision triggers**

- When you see a service account, list its own name and its three groups, then search the bindings.
- When you see a `ClusterRole`, ask which kind of binding references it before saying anything about reach.
- When asked to restrict access, find the binding or rule to **remove or shrink**.
- When writing a grant, start from the exact requests: verb, group, resource, name, namespace.

**Invariants**

- Rules say *what*. Bindings say *who* and *where*.
- Permissions are the pooled result of all matching paths.
- No RBAC object can subtract from another.

**Error traps**

| Trap | Correction |
| --- | --- |
| "The read-only role overrides the editor role." | Both apply. The editor's verbs remain. |
| "It is a ClusterRole, so it is cluster-wide." | A `RoleBinding` keeps it in one namespace. |
| "The account lives in `ops`, so its rights are in `ops`." | Rights apply where the bindings put them. |
| "There is no `*`, so it is least privilege." | Check the scope and whether each entry is needed. |
| "Two lists in one rule pair up in order." | Every combination is granted. |
