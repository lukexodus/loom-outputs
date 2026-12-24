## Chapter 3 Synthesis: Kubernetes Core: Desired State and Scheduling

*Claims without a label restate or apply the unit anchors. **[Inference]** marks reasoning that goes beyond them, and **[Unverified]** marks outside facts not re-checked for this sheet.*

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    YOU["You declare a Deployment:<br/>template, replicas, requests,<br/>limits, placement rules"] --> API["API server<br/>(front door for every component)"]
    API <--> ETCD[("etcd<br/>saved records")]
    Q["Quorum: a majority of<br/>configured members"] -->|"allows writes"| ETCD

    API --> CTRL["Controllers<br/>observe, compare, act"]
    CTRL -->|"count matching labels,<br/>create Pod if too few"| POD["Pod recorded,<br/>no node yet"]
    POD --> SCHED["Scheduler"]
    SCHED --> FILTER{"Filter: requests fit<br/>and rules allow?"}
    FILTER -->|"no node passes"| PEND["Pending"]
    PEND -->|"relevant cluster change"| SCHED
    FILTER -->|"some nodes pass"| SCORE["Score, then bind"]
    SCORE --> KUBE["kubelet and runtime<br/>start containers"]
    KUBE --> RUN["Running Pod<br/>limits enforced, QoS class"]

    RUN -->|"over CPU limit"| THR["Throttled"]
    RUN -->|"over memory limit"| OOM["OOM killed"]
    OOM -->|"restart in same Pod"| KUBE
    RUN -->|"node short of memory"| EVICT["Evicted"]
    EVICT -->|"matching count drops"| CTRL
    RUN -->|"status reported"| API
```

**The chapter in one line:** you record a goal, controllers keep the right *number* of Pods, the scheduler finds each one a *place*, and the kubelet makes it *run* within its limits.

### Side-by-Side Discrimination Table

| Confusable pair | First concept | Second concept | Failure if you mix them up |
| --- | --- | --- | --- |
| **Container restart** vs **Pod replacement** | Container crashes: the kubelet restarts it in the same Pod | Pod deleted: a controller creates a *different* Pod | You expect a replacement's name, address or `emptyDir` data to survive |
| **Recorded** vs **bound** vs **running** | `created` means saved. Bound means a node was chosen | Running means the runtime started the process | You debug the application when no node was ever chosen |
| **Request** vs **limit** | Request: a claim used to choose a node | Limit: a ceiling enforced at run time | You raise a limit to fix a Pending Pod. **[Inference]** This does not help when an explicit request is what fails to fit |
| **Throttled** vs **OOM killed** vs **evicted** | Throttled: over the CPU limit, slowed. OOM killed: memory could not be kept within bounds | Evicted: the kubelet removes a Pod because the node is short of resources | You tune CPU to fix restarts, or raise one Pod's limit when the whole node is short |
| **Filtering** vs **scoring** | Filtering: can this node take the Pod at all? | Scoring: which passing node ranks best? | You expect a high score to rescue a node that failed a filter |
| **Affinity** vs **taint and toleration** | Affinity: the Pod *seeks* certain nodes | Taint: the node *refuses* Pods. Toleration only waives the refusal | A tolerating Pod lands somewhere else |
| **Anti-affinity** vs **topology spread** | At most one matching Pod per domain (hard rule) | Limits the imbalance between domains, so several per domain are allowed | Extra replicas stay Pending under hard anti-affinity |
| **Pod replicas** vs **etcd members** | Two identical stateless replicas can survive losing one **[Inference]** | Two etcd members tolerate **zero** failures for writes | You treat "two copies" as high availability for etcd |
| **Control plane outage** vs **worker node outage** | Change stops; running processes continue | That node's Pods stop serving | You expect an outage of one to look like the other |

### Interleaved Practice Set

> [!question] Problem 1: The quiet cluster  
> A cluster has three etcd members. Two of them lose power. All worker nodes are healthy. Then:
>
> 1. A web container crashes.
> 2. A teammate runs `kubectl apply` to raise replicas from 3 to 5.
>
> What happens to each, and why?

> [!check]- Answer & Why  
> **Quorum first:** $q = \lfloor 3/2 \rfloor + 1 = 2$. Only one member is reachable, so no writes can commit.
>
> 1. **The crashed container can still be restarted.** **[Inference]** The kubelet already knows about this Pod and restarts the container on its own node. No new Pod object is needed.
> 2. **The scale-up fails.** The new goal cannot be saved, so no controller acts on it.
>
> **Why:** keeping existing processes running is different from recording a change.

> [!question] Problem 2: Plenty of room, nowhere to go  
> Two nodes each have 4 CPU and 8 GiB allocatable.
>
| Node | CPU already requested | Memory already requested |
| --- | --- | --- |
| A | 3 | 4 GiB |
| B | 2 | 7 GiB |
>
> Both show about 10% live usage. A Deployment's new Pod requests 1.5 CPU and 2 GiB. Where does it go? A colleague says, "If it's stuck, the Deployment will just make another one."

> [!check]- Answer & Why
>
| Node | Free CPU | Free memory | Result |
| --- | --- | --- | --- |
| A | 1 | 4 GiB | Fails on CPU |
| B | 2 | 1 GiB | Fails on memory |
>
> The Pod stays **Pending**. The cluster has 3 CPU and 5 GiB free in total, but one Pod cannot combine room from two nodes. Live usage does not enter the decision.
>
> **The colleague is wrong.** **[Inference]** The Pending Pod already matches the selector, so it counts toward the replica total.
>
> **One fix:** if the application can really manage with a 1 CPU request, node A passes. Other options are freeing reserved capacity or adding a node.

> [!question] Problem 3: The Pod you set aside  
> A Deployment runs 3 replicas selected by `app=web`. One Pod is misbehaving, so you remove its `app` label to study it. The nodes are nearly fully reserved.
>
> 1. What does the controller do?
> 2. Why might the service stay at 2 working replicas?
> 3. What happens if you later delete the Pod you set aside?

> [!check]- Answer & Why
>
> 1. The unlabelled Pod is **released and keeps running**. The count is now 2, so a replacement is created from the template.
> 2. The released Pod **still holds its requests** on its node. **[Inference]** With little room left, the replacement may fail filtering and stay Pending.
> 3. It is **not replaced**, because no controller counts it any more. **[Inference]** Deleting it frees its reserved room, which may let the Pending Pod be scheduled.
>
> **Why:** labels decide who is counted, but requests decide what occupies a node.

> [!question] Problem 4: Who goes first?  
> A node runs short of memory. All three Pods have the same priority.
>
| Pod | Memory request | Memory limit | Current use |
| --- | --- | --- | --- |
| A | 1 GiB | 1 GiB | 900 MiB |
| B | 256 MiB | 1 GiB | 700 MiB |
| C | none | none | 200 MiB |
>
> A also has equal CPU request and limit. B and C set no CPU values.
>
> 1. Name each QoS class.
> 2. Which Pod is likely to be evicted first?
> 3. On a healthy node, what would happen if B could not stay within 1 GiB?

> [!check]- Answer & Why
>
> 1. A is `Guaranteed`, B is `Burstable`, C is `BestEffort`.
> 2. **B.** B and C are both above their requests, while A is below. B is over by 444 MiB and C by 200 MiB. **[Unverified]** With equal priority, the kubelet ranks the larger excess first.
> 3. B's container is **OOM killed** and may be restarted in the same Pod. That is its own limit acting, not node eviction.
>
> **Trap:** `BestEffort` is not automatically first under this ranking. If the kernel has to act before the kubelet can, `oom_score_adj` influences which process dies, and the outcome can differ.

### Novel Transfer Challenge

> [!question] The speech-to-text service in two server rooms  
> A team serves a speech-to-text model from two server rooms.
>
> - **etcd:** 5 members, 3 in room 1 and 2 in room 2.
> - **Model nodes:** two in room 1 and one in room 2, each with 8 GiB allocatable. They are tainted `dedicated=model:NoSchedule` and labelled `pool=model`.
> - **General nodes:** some in each room.
> - **Every node** carries a `room` label.
> - **Deployment:** 3 replicas, a toleration for the taint, and a hard topology spread across `room` with `maxSkew: 1`.
> - **Memory:** request 2 GiB, limit 6 GiB. A loaded model actually uses 5 GiB.
>
> Answer these:
>
> 1. One replica sits on a general node and keeps getting evicted. Explain both the placement and the eviction.
> 2. Room 1 loses power while one replica is running in room 2. What still works?
> 3. What would you change?

> [!check]- Answer & Why  
> **1. Two separate mistakes**
>
> - **Placement:** the toleration only *permits* model nodes. Nothing makes the Pod seek them, so a general node is a valid choice.
> - **Eviction:** the scheduler reserved 2 GiB, but the Pod uses 5 GiB. The node can be promised to more work than it can hold. Under memory pressure, this Pod is well above its request.
>
> **2. During the outage**
>
> - $q = \lfloor 5/2 \rfloor + 1 = 3$. Room 2 has only 2 members, so **no writes** can commit.
> - The replica in room 2 **keeps running**, and its kubelet can restart a crashed container. **[Inference]**
> - **No replacements** are recorded or scheduled, and you cannot scale.
> - The spread rule helped place a copy in room 2, but it cannot repair anything while etcd lacks quorum.
>
> **3. Changes**
>
| Change | What it fixes |
| --- | --- |
| Add `nodeSelector: pool=model` or required node affinity, and keep the toleration | Replicas go only to model nodes |
| Raise the memory request to about 5 GiB | Reservations match real use: one replica fits per 8 GiB node |
| Put etcd in three separate locations, such as 2 + 2 + 1 | Losing any one location leaves at least 3 members |
| Add spare model capacity | A replacement has somewhere to go |
>
> **Why two rooms are not enough:** with a fixed membership split across two rooms, losing the room that holds the majority always stops writes. Adding members to the same two rooms does not remove that weakness.
>
> **A further catch [Inference]:** after the first two fixes, each of the three model nodes holds one replica. If one node fails, no other model node has room. Even with a spare, check that the hard spread rule still allows the replacement in the surviving room.
