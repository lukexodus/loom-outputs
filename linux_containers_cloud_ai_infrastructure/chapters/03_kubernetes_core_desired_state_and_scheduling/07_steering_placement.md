## Steering Placement

**Chapter 3/9, Kubernetes Core · Unit 41/81 (ch03.it07).** You know how the scheduler picks a node. Now you will write rules that change which nodes it may pick.

**New ideas:** (1) node selectors and affinity, (2) taints and tolerations, (3) anti-affinity and topology spread.

**Reading the labels:** cited statements come from sources. **[Inference]** marks reasoning derived from documented rules. The manifests and traces here were not run on a live cluster **[Unverified]**.

### Advance Organizer

**Refresher (ch03.it06):** the scheduler filters out nodes that cannot run a pod, scores the survivors, and leaves the pod Pending if no node survives.

**The problem:** a Deployment keeps the right *number* of replicas, but that number says nothing about *where* they are. Three replicas on one machine can all die together. An expensive GPU (graphics processor, used to run AI models) machine can also fill up with ordinary web pods.

| Term | Plain meaning |
| --- | --- |
| Replica | One of several identical copies of a pod |
| Zone | A group of nodes that can fail together, such as one data hall sharing power |
| Topology domain | Any group of nodes sharing a label value: one node, or one zone |
| Hard rule | Must be true, or the node is rejected |
| Soft rule | A preference that only changes a node's score |

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. You mark a GPU node "keep out" (a taint) and give your model-server pod a matching pass (a toleration). Must the pod now run on the GPU node?
> 2. You set `replicas: 3` and write no placement rules. Are the three pods guaranteed to be on three different nodes?

> [!check]- Answer & Why  
> **Both are no.**
>
> 1. A pass removes one reason to reject the GPU node. It does nothing to reject the *other* nodes, so the pod may land on any of them.
> 2. A replica count states how many, not where. Any default preference for spreading is soft, so it can lose to circumstances such as full nodes.

### Concrete-to-Abstract Model

#### A grounded failure

Your cluster has three zones. Each has two ordinary nodes (`a1`, `a2`, `b1`, and so on). Zones A and B also have one GPU node each.

You start three `web` replicas while only `a1` has spare room. All three land on `a1`. Later, `a1` loses power, and you have **zero** working replicas.

Self-healing does not act instantly. The control plane marks an unreachable node with a taint. By default, pods tolerate that condition for 300 seconds before they are evicted (removed from the node). Only then are replacements created. [developers.redhat.com](https://developers.redhat.com/articles/2025/10/13/protecting-virtual-machines-storage-and-secondary-network-node-failures)

The lesson: **you survive a failure with copies already running elsewhere**, not with copies created afterwards.

#### The picture you want

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 390" font-family="sans-serif" role="img">  
<title>Intended placement across three zones (svg_diagram)</title>  
<rect x="0" y="0" width="760" height="390" fill="`#ffffff`" />  
<text x="380" y="24" text-anchor="middle" font-size="16" font-weight="bold" fill="`#111111`">Intended placement across three zones (svg_diagram)</text>  
<g fill="`#f3f4f6`" stroke="`#6b7280`">  
<rect x="15" y="40" width="236" height="280" rx="8" />  
<rect x="262" y="40" width="236" height="280" rx="8" />  
<rect x="509" y="40" width="236" height="280" rx="8" />  
</g>  
<g font-size="14" font-weight="bold" fill="`#111111`" text-anchor="middle">  
<text x="133" y="60">Zone A</text>  
<text x="380" y="60">Zone B</text>  
<text x="627" y="60">Zone C</text>  
</g>  
<g fill="`#ffffff`" stroke="`#374151`">  
<rect x="28" y="72" width="210" height="60" rx="5" />  
<rect x="28" y="142" width="210" height="60" rx="5" />  
<rect x="275" y="72" width="210" height="60" rx="5" />  
<rect x="275" y="142" width="210" height="60" rx="5" />  
<rect x="522" y="72" width="210" height="60" rx="5" />  
<rect x="522" y="142" width="210" height="60" rx="5" />  
</g>  
<g fill="`#fff7ed`" stroke="`#b91c1c`" stroke-width="2.5" stroke-dasharray="7 4">  
<rect x="28" y="216" width="210" height="90" rx="5" />  
<rect x="275" y="216" width="210" height="90" rx="5" />  
</g>  
<g font-size="13" fill="`#111111`">  
<text x="38" y="92">a1</text><text x="38" y="162">a2</text>  
<text x="285" y="92">b1</text><text x="285" y="162">b2</text>  
<text x="532" y="92">c1</text><text x="532" y="162">c2</text>  
<text x="38" y="236">gpu-a</text><text x="285" y="236">gpu-b</text>  
</g>  
<g font-size="11" fill="`#7f1d1d`">  
<text x="38" y="254">taint dedicated=model</text><text x="38" y="269">label accelerator=gpu</text>  
<text x="285" y="254">taint dedicated=model</text><text x="285" y="269">label accelerator=gpu</text>  
</g>  
<g fill="`#1d4ed8`">  
<circle cx="133" cy="102" r="18" /><circle cx="380" cy="102" r="18" /><circle cx="627" cy="102" r="18" />  
</g>  
<g fill="`#c2410c`">  
<circle cx="200" cy="270" r="18" /><circle cx="447" cy="270" r="18" />  
</g>  
<g font-size="14" font-weight="bold" fill="`#ffffff`" text-anchor="middle">  
<text x="133" y="107">W</text><text x="380" y="107">W</text><text x="627" y="107">W</text>  
<text x="200" y="275">M</text><text x="447" y="275">M</text>  
</g>  
<text x="20" y="345" font-size="13" fill="`#111111`">W = web replica: one per zone, kept off GPU nodes by the taint.</text>  
<text x="20" y="368" font-size="13" fill="`#111111`">M = model server: allowed in by a toleration AND sent there by a required label.</text>  
</svg>

#### Three different questions

| Mechanism | Who is deciding about whom | What it looks at |
| --- | --- | --- |
| `nodeSelector` / node affinity | Pod chooses nodes | Node labels |
| Taint / toleration | Node refuses pods | Node taints against pod tolerations |
| Pod anti-affinity / topology spread | Pod reacts to other pods | Labels of pods already in each domain |

**Node selectors and affinity.** `nodeSelector` is a hard rule: the node must carry *all* the listed labels. Node affinity says the same kind of thing with more options. It has a hard form (`requiredDuringSchedulingIgnoredDuringExecution`) and a soft form (`preferredDuringSchedulingIgnoredDuringExecution`, with a weight from 1 to 100). "IgnoredDuringExecution" means a later label change does not remove a running pod.

**Taints and tolerations.** A taint is written `key=value:effect` on a node. A toleration permits scheduling but does not guarantee it. [kubernetes](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/)

| Taint effect | Effect on a pod that does not tolerate it |
| --- | --- |
| `NoSchedule` | New pod is not scheduled there |
| `PreferNoSchedule` | Scheduler tries to avoid the node (soft) |
| `NoExecute` | New pod is rejected **and** a running pod is evicted |

**Anti-affinity** says "do not place me in a domain that already holds a matching pod." **Topology spread** says "keep the counts of matching pods balanced across domains."

#### The invariant

A node must pass **every** hard rule. Soft rules only rank the nodes that passed. The order below is for reading, not the scheduler's exact internal order.

```mermaid
flowchart TD
    P["Pod waiting for a node"] --> A{"Labels match nodeSelector and required node affinity?"}
    A -- no --> X["Reject this node"]
    A -- yes --> B{"All NoSchedule and NoExecute taints tolerated?"}
    B -- no --> X
    B -- yes --> C{"Required anti-affinity and hard spread satisfied?"}
    C -- no --> X
    C -- yes --> D{"Requests fit in remaining allocatable capacity?"}
    D -- no --> X
    D -- yes --> S["Feasible: score using soft rules"]
    S --> W["Bind to the best-scoring node"]
    X --> N["If every node is rejected, pod stays Pending"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: dedicate the GPU nodes

**Goal:** model pods run *only* on GPU nodes, and ordinary pods stay *off* them. These are two separate goals.

**Step 1. Describe the nodes** with `kubectl`, the command-line client for the API server.

```bash
kubectl label nodes gpu-a gpu-b accelerator=gpu
kubectl taint nodes gpu-a gpu-b dedicated=model:NoSchedule
```

The label gives pods something to *seek*. The taint makes the node *refuse* others.

**Step 2. Add both rules to the model Deployment's pod template** (`spec.template.spec`).

```yaml
nodeSelector:
  accelerator: gpu        # only nodes with this label
tolerations:
- key: dedicated          # permission to pass this taint
  operator: Equal
  value: model
  effect: NoSchedule
```

**Step 3. Check every combination.** This is why you need both.

| Pod | Ordinary node `a1` | GPU node `gpu-a` | Outcome |
| --- | --- | --- | --- |
| Web pod, no rules | passes | rejected by taint | Stays off GPUs ✓ |
| Model, toleration only | **passes** | passes | May run without a GPU ✗ |
| Model, selector only | rejected by selector | rejected by taint | **Pending** ✗ |
| Model, both | rejected by selector | passes | Correct ✓ |

The node affinity form of the selector is longer, but it supports operators such as `In`, `NotIn` and `Exists`:

```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:          # separate terms are OR
      - matchExpressions:         # expressions in one term are AND
        - key: accelerator
          operator: In
          values: ["gpu"]
```

#### Misconception repair 1

**Wrong:** "A toleration pulls the pod onto the tainted node."

**Right:** a toleration only cancels a refusal. Row 2 of the table is the counterexample. Attraction comes from `nodeSelector` or node affinity.

#### Worked example 2: spread the web replicas

```yaml
topologySpreadConstraints:
- maxSkew: 1
  topologyKey: topology.kubernetes.io/zone    # domain = zone
  whenUnsatisfiable: DoNotSchedule            # hard
  nodeTaintsPolicy: Honor                     # explained below
  labelSelector:
    matchLabels: {app: web}                   # which pods to count
- maxSkew: 1
  topologyKey: kubernetes.io/hostname         # domain = one node
  whenUnsatisfiable: ScheduleAnyway           # soft
  labelSelector:
    matchLabels: {app: web}
```

For the hard rule, a new `web` pod may enter a zone only if:

$$
(\text{matching pods already in that zone} + 1) - \text{lowest count in any eligible zone} \le \text{maxSkew}
$$

An *eligible* zone is one the calculation includes. Trace four replicas, written as counts for A/B/C:

| Pod | Counts before | Lowest | Allowed zones | Example result |
| --- | --- | --- | --- | --- |
| 1 | 0/0/0 | 0 | A, B, C (each gives 1 − 0 = 1) | 1/0/0 |
| 2 | 1/0/0 | 0 | B, C (A gives 2 − 0 = 2) | 1/1/0 |
| 3 | 1/1/0 | 0 | C only | 1/1/1 |
| 4 | 1/1/1 | 1 | A, B, C (each gives 2 − 1 = 1) | 2/1/1 |

#### Faded step A: finish the trace

> [!question] Fill in the blank  
> Counts are 3/2/2 and `maxSkew` is 1. Which zones may take the next pod? Show the subtraction for each. Then redo it with `maxSkew: 2`.

> [!check]- Answer & Why  
> The lowest count is 2.
>
> - A: 3 + 1 − 2 = 2, which exceeds 1, so A is rejected.
> - B and C: 2 + 1 − 2 = 1, so both are allowed.
>
> With `maxSkew: 2`, all three are allowed. A larger skew gives the scheduler more freedom and gives you a weaker balance guarantee.

#### Misconception repair 2

**Wrong:** "Kubernetes puts replicas on different nodes by default."

**Right:** the built-in defaults are only preferences: a maximum skew of 3 across hostnames and 5 across zones, both with `ScheduleAnyway`. A cluster operator can configure different defaults. If you need a guarantee, write a hard rule. [aws.amazon.com](https://docs.aws.amazon.com/prescriptive-guidance/latest/ha-resiliency-amazon-eks-apps/spread-workloads.html)

#### What happens when zone C dies?

Start at 1/1/1 with three replicas. Once zone C's pod is evicted and marked for deletion, it no longer counts, leaving 1/1/0. Zone C's node objects still exist, now tainted as unreachable.

`nodeTaintsPolicy` controls whether tainted nodes count in the calculation. Its default is `Ignore`, which includes all nodes. [kubernetes](https://www.kubernetes.dev/resources/keps/3094/)

| Policy | Eligible zones | Lowest | Replacement in A or B | Result **[Inference]** |
| --- | --- | --- | --- | --- |
| `Ignore` (default) | A, B, C | 0 | 2 − 0 = 2 > 1 | **Pending** (C is tainted, A and B break the skew) |
| `Honor` | A, B | 1 | 2 − 1 = 1 | Scheduled |

`Honor` works here because an unreachable node also carries a `NoSchedule` taint that the pod does not tolerate. The default 300-second toleration covers only `NoExecute`.

#### Faded step B: complete the manifest

> [!question] Fill the four blanks, then predict  
> You want two model replicas on **different** GPU nodes.
>
> 
>
```yaml
tolerations:
- key: dedicated
  operator: Equal
  value: ____        # 1
  effect: ____       # 2
nodeSelector:
  ____               # 3
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
    - labelSelector:
        matchLabels: {app: model}
      topologyKey: ____   # 4
```
>
> What happens if you then set `replicas: 3`?

> [!check]- Answer & Why
>
> 1. `model`
> 2. `NoSchedule`
> 3. `accelerator: gpu`
> 4. `kubernetes.io/hostname`
>
> With three replicas, two run and the third is **Pending**. Only two nodes pass the selector, and each already holds a matching pod. Anti-affinity cannot create a third GPU node. If the rule were soft (`preferred...`), the third pod could share a node, provided that node had enough free capacity.

**When a pod is Pending:** run `kubectl describe pod <name>` and read the `FailedScheduling` event. It summarizes why nodes were rejected, so match each reason to one branch of the flowchart.

### Exit Check (Production & Transfer)

Answer without scrolling up.

> [!question] 1. Causal explanation  
> A model pod with a GPU toleration is found running on ordinary node `b2`. A batch pod without that toleration has never appeared on a GPU node. Explain both observations.

> [!check]- Answer & Why  
> The taint is on the GPU nodes, so it restricts only entry to those nodes. The batch pod lacks the toleration and is refused. The model pod has permission to enter, but nothing requires it to, so `b2` also passes its filters. Add a `nodeSelector` or required node affinity for the GPU label.

> [!question] 2. Unaided design  
> A request router needs **5 replicas**, and at least **3** must survive the loss of any one zone. It must run only on a reserved pool of nodes, with two nodes in each of three zones. Other pods must stay off that pool. No two router pods may share a node.
>
> (a) Write the node commands and pod rules.  
> (b) Prove the survival requirement with numbers.  
> (c) Zone A, holding two replicas, fails. How many replicas run after replacement is attempted?

> [!check]- Answer & Why  
> **(a)**
>
> 
>
```bash
kubectl label nodes <six-nodes> pool=router
kubectl taint nodes <six-nodes> pool=router:NoSchedule
```
>
> 
>
```yaml
nodeSelector: {pool: router}
tolerations:
- {key: pool, operator: Equal, value: router, effect: NoSchedule}
topologySpreadConstraints:
- maxSkew: 1
  topologyKey: topology.kubernetes.io/zone
  whenUnsatisfiable: DoNotSchedule
  nodeTaintsPolicy: Honor
  labelSelector:
    matchLabels: {app: router}
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
    - labelSelector:
        matchLabels: {app: router}
      topologyKey: kubernetes.io/hostname
```
>
> Replace `<six-nodes>` with the six node names. The pods need the label `app: router`.
>
> **(b)** A skew of 1 gives a 2/2/1 split. The worst single-zone loss removes 2, leaving 3. ✓
>
> **(c) [Inference]** After eviction, B/C hold 2/1 and zone A is excluded. One replacement goes to C (2 − 1 = 1), giving 2/2. The fifth finds no node, because all four nodes in B and C already hold a router pod. So **4 run and 1 is Pending**. The requirement is still met.
>
> **Why not zone anti-affinity?** It allows at most one router per zone, so only 3 of 5 would schedule.
>
> **Stretch:** if zone C had no nodes at first deployment, these rules could give 3/2, and losing the zone with 3 would break the requirement. Adding `minDomains: 3` prevents that by leaving extra pods Pending. The cost is that after a zone is excluded, fewer than 3 eligible zones remain, which can also block replacements.

### Retention Anchors

**Core primitives**

- `nodeSelector` and node affinity: the pod seeks node labels.
- Taint: the node refuses pods. Toleration: the refusal is waived.
- Anti-affinity: at most one matching pod per domain.
- Topology spread: limited imbalance between domains.

**Causal edges**

- Toleration without affinity → the pod may land elsewhere.
- Affinity without toleration on a tainted pool → Pending.
- Hard rule with no node satisfying it → Pending.
- Replicas already spread → service can continue through a failure while replacements wait.

**Boundary conditions**

- These rules guide placement when a pod is scheduled. `NoExecute` taints are the exception here, because they also evict running pods.
- Balance can drift: removing pods, for example by scaling down, can leave the spread uneven. [aws.amazon.com](https://docs.aws.amazon.com/ja_jp/prescriptive-guidance/latest/ha-resiliency-amazon-eks-apps/spread-workloads.html)
- A wrong spread `labelSelector` counts the wrong pods, so a rule can silently protect nothing.
- A hard spread rule rejects nodes that lack the topology label.
- A toleration is not access control, since whoever can write the pod spec can add one.
- No placement rule creates capacity. Surviving a failure needs spare room.

**Next:** ch04.it01, The Pod Network Model.
