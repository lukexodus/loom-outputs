## GPUs in Containers and Kubernetes

### Advance Organizer

**Where you are:** Chapter 7, GPUs and model serving. You know what a GPU does. Now you connect one to a containerized process on a cluster.

**Three refreshers:**

- **What a GPU is good at:** it does massively parallel arithmetic using its own memory, separate from the host's RAM.
- **What `docker run` does:** it prepares namespaces, a cgroup and a root filesystem from an image, then starts an ordinary host process.
- **Steering placement:** selectors and affinity pick suitable nodes, while taints keep away pods that lack a matching toleration.

**Problem solved:** you ask Kubernetes for a GPU, and either the pod stays `Pending` or it runs and finds no GPU. These failures happen at different links in one chain.

**Scope:** examples use NVIDIA GPUs. No GPU hardware is needed, because the hands-on parts use a pretend resource on a disposable single-node lab cluster where you are administrator.

> [!question] Entry Prediction  
> A machine has a GPU card installed but no NVIDIA driver on the host. You run a container whose image holds every CUDA library. Can the program use the GPU? Write down your answer and your reason.

> [!check]- Answer & Why  
> **No.** A container is a process on the host's kernel (**ch01.it01: A Container Is a Process**). Operating the card requires a driver inside that kernel. An image is a set of files, and starting a container does not boot a kernel or load the image's drivers.

---

### Concrete-to-Abstract Model

#### Step 1: One machine, no Kubernetes

Two terms come first:

- A **kernel driver** (on Linux, usually a *kernel module*) is code loaded into the kernel to operate a piece of hardware.
- A **device file** is a special file under `/dev`. A program opens it to talk to a driver, using an ordinary file descriptor.

On a working GPU host, the driver is loaded and files such as `/dev/nvidia0` exist. A new container has its own mount namespace and root filesystem, so those host files do not automatically appear inside it.

The **NVIDIA Container Toolkit** is host software that closes this gap. When a container is created, it arranges for the runtime to add:

1. the selected GPU's device files, with permission to use them;
2. the driver's user-space library (`libcuda.so`), which must match the kernel driver and therefore comes from the host's driver installation;
3. supporting tools such as `nvidia-smi`, which lists the GPUs the driver can see.

The modern way to describe these additions is the **Container Device Interface (CDI)**: a standard file saying "to provide device X, add these files, mounts and settings". The toolkit can generate these descriptions for NVIDIA GPUs. [docs.nvidia.com](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/cdi-support.html)

| Layer | Lives in | Supplied by |
| --- | --- | --- |
| Your program | Container | Image |
| CUDA runtime and math libraries | Container | Image (usually) |
| Driver library `libcuda.so` | Visible in container | **Host**, added at creation |
| Device files `/dev/nvidia*` | Visible in container | **Host**, added at creation |
| Kernel driver | Host kernel | **Host** |

As a rule, a newer host driver runs images built with an older CUDA version. An image whose CUDA version is too new for the driver can fail.

#### Step 2: Add Kubernetes

Now a pod asks for a GPU:

```yaml
resources:
  limits:
    nvidia.com/gpu: 1
```

Kubernetes has no built-in knowledge of GPUs. `nvidia.com/gpu` is an **extended resource**: a vendor-named thing that Kubernetes can count but does not understand.

A **device plugin** is a small program on each GPU node. It is usually deployed by a **DaemonSet**, a controller that runs one copy of a pod on each matching node. The plugin tells the kubelet which devices exist.

```mermaid
flowchart TD
    DRV["Host kernel driver sees the GPU"]
    DP["Device plugin on the node"]
    KL["kubelet"]
    API["API server: node has nvidia.com/gpu = 1"]
    SCH["Scheduler"]
    RT["containerd and runc, set up with the container toolkit"]
    CT["Container: program plus CUDA libraries from image"]

    DRV -->|"1. plugin discovers device"| DP
    DP -->|"2. reports device IDs"| KL
    KL -->|"3. publishes a count"| API
    API -->|"4. scheduler reads pods and nodes"| SCH
    SCH -->|"5. binds pod to a node"| API
    API -->|"6. kubelet learns of the pod"| KL
    KL -->|"7. asks how to provide a chosen device"| DP
    KL -->|"8. asks for a container with those additions"| RT
    RT -->|"9. adds device files and driver library"| CT
    CT -->|"10. system calls"| DRV
```

The scheduler never touches a GPU. It subtracts requested counts from allocatable counts. The node does the connecting.

Extended resources follow stricter rules than CPU:

- They are whole numbers only.
- They cannot be overcommitted.
- Writing only a limit is enough, since the request is set equal to it. If you write both, they must match.

#### Step 3: Dynamic Resource Allocation (DRA)

A count cannot express "a GPU with at least 20 GiB of memory". **Dynamic Resource Allocation** can. Its core became stable in Kubernetes v1.34. [github](https://github.com/cloudnativeessentials/dra-tutorial)

| Question | Device plugin | DRA |
| --- | --- | --- |
| What is published? | A count on the node | `ResourceSlice` objects listing each device and its properties |
| What does the workload ask for? | A number | A `ResourceClaim`: a request with conditions, against a `DeviceClass` (a category of device) |
| Who picks the exact device? | The kubelet, after scheduling | The scheduler, while scheduling |
| How does it reach the container? | Plugin tells the kubelet what to add | DRA driver prepares it, typically through CDI |

An illustrative claim is shown below; you do not need to run it. The expression line is written in CEL, a small language for true-or-false conditions.

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata:
  name: big-gpu
spec:
  spec:
    devices:
      requests:
      - name: gpu
        exactly:
          deviceClassName: gpu.nvidia.com
          selectors:
          - cel:
              expression: device.capacity['gpu.nvidia.com'].memory.compareTo(quantity('20Gi')) >= 0
```

A pod refers to this template under `spec.resourceClaims`, and its container lists that claim under `resources.claims`.

The two styles also connect. Since v1.37, a DRA driver can satisfy an old-style request such as `abc.example/gpu: 3` with no device plugin. So a short resource line in a pod does not tell you which mechanism serves it. Check how the cluster is configured. [kubernetes](https://kubernetes.io/blog/2026/08/26/kubernetes-v1-37-release/)

#### Step 4: Dedicated GPU node pools

In **ch05.it07: Provisioning a Cluster with Node Pools**, a node pool was a group of similarly configured nodes. GPU machines are expensive, so they usually get their own pool, with three controls:

| Control | Set on | Job |
| --- | --- | --- |
| Taint | GPU nodes | Keeps ordinary pods off |
| Toleration | GPU pods | Permits entry, but does not attract |
| GPU request, plus a label selector for GPU type | GPU pods | Restricts placement to suitable nodes |

The driver-related DaemonSets, including the device plugin, must tolerate the taint too. Otherwise the plugin cannot run there and the node advertises no GPU. Some managed clusters add tolerations or taints automatically, so inspect the live objects.

#### Step 5: Sharing one physical GPU

By default, one unit of `nvidia.com/gpu` means one whole GPU. There are two ways to share one.

**Partitioning** on NVIDIA hardware is **Multi-Instance GPU (MIG)**. Supported data-center GPUs are split into instances of fixed sizes. Each instance has memory and fault isolation enforced by the hardware. Depending on configuration, a pod requests a name such as `nvidia.com/mig-1g.10gb`. [docs.nvidia.com](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/archive/1.8/archive/22.9.0/gpu-sharing.html)

**Time-slicing** advertises one GPU several times, and processes take turns on it:

```yaml
version: v1
sharing:
  timeSlicing:
    resources:
    - name: nvidia.com/gpu
      replicas: 4      # one physical GPU is advertised as 4
```

|  | Whole GPU | MIG instance | Time-sliced replica |
| --- | --- | --- | --- |
| Own memory limit | Whole card | Yes | **No** |
| Compute | Whole card | A fixed portion | A turn on the whole card |
| Hardware requirement | Any supported GPU | MIG-capable GPU | Broader, including many non-MIG GPUs |

#### The invariant

A container can use a GPU only when **every** link holds:

1. The host kernel has a working driver.
2. A plugin or DRA driver has published the device.
3. The pod requested it and the scheduler found a fit.
4. The runtime added the device files and driver library to the container.
5. The image's software is compatible with that driver.

**The scheduler allocates. The node connects. The image computes.**

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example A: A Pending pod, simulated

**Goal:** watch the scheduler's counting with no GPU at all.

**1. Advertise two pretend GPUs.** Normally a plugin's report creates this number. Here you write it into the node's status yourself. In the path, `~1` is how this patch format writes a `/`.

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[0].metadata.name}')

kubectl patch node "$NODE" --subresource=status --type=json \
  -p='[{"op":"add","path":"/status/capacity/example.com~1gpu","value":"2"}]'

kubectl describe node "$NODE"   # look for example.com/gpu: 2 under Allocatable
```

**2. Request one.** Save this as `sim-a.yaml` and run `kubectl apply -f sim-a.yaml`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sim-a
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sleep", "3600"]
    resources:
      limits:
        example.com/gpu: 1
```

It should reach `Running`, because 1 ≤ 2.

**3. Request too many.** Copy the file to `sim-b.yaml`, change the name to `sim-b` and the limit to `2`, then apply it. It stays `Pending`.

**4. Read the reason.** Run `kubectl describe pod sim-b`. The event should include `Insufficient example.com/gpu`.

**5. Do the arithmetic.**

$$
\text{free} = \text{allocatable} - \text{already requested} = 2 - 1 = 1 < 2
$$

The scheduler counts **requests**, not activity. `sim-a` is only sleeping, yet it still holds one unit.

**6. Look inside the running pod.**

```bash
kubectl exec sim-a -- sh -c 'ls /dev/nvidia*'
```

It reports that no such file exists. The simulation created a number, with no driver, device or plugin behind it. It teaches scheduling (link 3) and nothing about injection (link 4).

```bash
kubectl delete pod sim-b     # keep sim-a for the next exercise
```

#### Faded Example B: Fence off the "GPU node"

Taint your lab node. `NoSchedule` affects new placements, so `sim-a` keeps running.

```bash
kubectl taint nodes "$NODE" dedicated=gpu:NoSchedule
```

Make `sim-c.yaml` from `sim-a.yaml` with the name `sim-c` and limit `1`.

> [!question] Complete the steps
>
> 1. Apply `sim-c` unchanged. Predict its state and the reason, given that one unit is free.
> 2. Fill in the blanks, placing this under `spec`. Then delete and re-apply the pod.
>
> 
>
```yaml
tolerations:
- key: ______
  operator: Equal
  value: ______
  effect: ______
```
>
> 3. Does the toleration alone guarantee that a pod lands on a GPU node?

> [!check]- Answer & Why
>
> 1. `Pending`, with an event about an untolerated taint (wording varies by version). A node must pass **every** filter, so a free unit does not override a taint.
> 2. `key: dedicated`, `value: gpu`, `effect: NoSchedule`. All three match the taint, so the filter passes and the pod runs.
> 3. **No.** A toleration only removes one objection. A pod with this toleration and no GPU request could land on any acceptable node. The request or a selector is what narrows placement.

Clean up:

```bash
kubectl delete pod sim-a sim-c
kubectl taint nodes "$NODE" dedicated=gpu:NoSchedule-
kubectl patch node "$NODE" --subresource=status --type=json \
  -p='[{"op":"remove","path":"/status/capacity/example.com~1gpu"}]'
```

#### Worked Example C: Running, but no GPU

This is an illustrative trace, to read rather than run. A pod is `Running` and its program logs that no CUDA device was found. Walk the chain and stop at the first broken link.

| Check | Observation | What it rules out or shows |
| --- | --- | --- |
| Pod spec | `nvidia.com/gpu: 1` present | The pod did ask |
| Pod state | `Running` on `gpu-1` | Scheduling succeeded |
| Node Allocatable | `nvidia.com/gpu: 1` | The device was advertised |
| `nvidia-smi` on the host | Lists the card | The host driver responds |
| `ls /dev/nvidia*` in the container | **No such file** | **Injection failed** |

**Conclusion:** inspect the node's runtime setup. Is the container toolkit installed and connected to containerd? Does this cluster require the pod to select a special runtime setup, commonly `runtimeClassName: nvidia`? Changing the CUDA version in the image cannot create missing device files.

#### Misconception 1: "The image supplies the GPU kernel driver"

Suppose someone adds a driver-installation line to a Dockerfile to fix Example C.

- `RUN` only changes files in an image layer. It cannot load a module into the kernel of a future host.
- An ordinary container lacks the privilege to load kernel modules.
- A user-space driver library baked into the image can clash with the host's kernel driver version.

**Boundary:** the NVIDIA GPU Operator, a tool that manages the node's GPU software, can install the driver *using a privileged container*. That container loads the module into the **host** kernel. It is node administration, and your application image still does not carry the driver.

#### Misconception 2: "Time-slicing gives each pod its own share of memory"

> [!question] Predict  
> A 16 GiB GPU is advertised as 4 replicas. Pod A requests one replica and allocates 12 GiB of GPU memory. Pod B requests one replica and then asks for 6 GiB. What happens?

> [!check]- Answer & Why  
> Pod B's allocation **fails**. Only $16 - 12 = 4$ GiB at most remains. "4 replicas" means four scheduling slots, **not** four 4 GiB compartments. Replicas have no memory or fault isolation from each other. [docs.nvidia.com](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/26.3/gpu-sharing.html)

A second trap: requesting 2 time-sliced replicas does not guarantee a proportionally larger share of compute. [nvidia.github.io](https://nvidia.github.io/cloud-native-docs/review/pr-530/gpu-operator/latest/gpu-sharing.html)

---

### Exit Check (Production & Transfer)

Answer all four without looking back.

> [!question] 1. Causal explanation  
> Using the device-plugin path, explain how `nvidia.com/gpu: 1` in a pod becomes a usable device. Say what each component passes to the next.

> [!check]- Answer & Why  
> The host driver operates the GPU. The plugin discovers it and reports device IDs to the kubelet. The kubelet publishes a count in node status. The scheduler compares the pod's request with the free count and binds the pod to a node. That kubelet picks a device ID and asks the plugin how to provide it. The runtime, set up with the toolkit, adds the device files and driver library. The image's CUDA software then reaches the host driver through them.
>
> **Why it matters:** the scheduler sees only the count, so successful scheduling proves nothing about injection.

> [!question] 2. Production  
> GPU nodes have the label `gpu-type=large` and the taint `nvidia.com/gpu=present:NoSchedule`. Write the pod-spec fields for a program needing one whole large GPU, and give the job of each.

> [!check]- Answer & Why
>
> 
>
```yaml
spec:
  nodeSelector:
    gpu-type: large            # choose the GPU type
  tolerations:
  - key: nvidia.com/gpu        # permission to pass the taint
    operator: Exists
    effect: NoSchedule
  containers:
  - name: app
    image: registry.example.com/app:1.0
    resources:
      limits:
        nvidia.com/gpu: 1      # reserve one device
```
>
> This assumes that the cluster's `nvidia.com/gpu` means a whole GPU, with no time-slicing on these nodes. A production spec would also set CPU and memory requests.

> [!question] 3. Transfer  
> Two nodes each have one 24 GiB GPU, time-sliced into 4 replicas. Four pods each request one replica and each needs 10 GiB of GPU memory.  
> (a) Will they schedule? (b) Is that safe? (c) The cards support MIG with two isolated 12 GiB instances each. What changes?

> [!check]- Answer & Why  
> **(a)** Yes. There are $2 \times 4 = 8$ slots and only 4 requests.
>
> **(b)** Not necessarily. The count carries no memory information. Three pods on one node would need $3 \times 10 = 30$ GiB, which exceeds 24 GiB. A two-and-two split would fit at 20 GiB per card, but the replica limit does not enforce that split.
>
> **(c)** There are $2 \times 2 = 4$ instances, so each pod can get its own. Each has $12 - 10 = 2$ GiB of headroom, about 17% of the instance. The memory boundary is now enforced by hardware. The pods must request whatever resource name the MIG configuration advertises.

> [!question] 4. Diagnose two failures  
> For each case, name the broken link and your next check.  
> (a) A new GPU node is `Ready`, a pod is `Pending` with `Insufficient nvidia.com/gpu`, and the node's Allocatable has no GPU entry.  
> (b) A pod is `Running` and `/dev/nvidia0` exists inside it, but the program says the driver version is too old.

> [!check]- Answer & Why  
> **(a)** The device was never advertised (link 2), possibly because of link 1. Run `nvidia-smi` on the host. If that works, check that a device-plugin pod is running on this node and tolerates its taints. `Ready` describes the node's general health, not its GPU setup. On a DRA cluster, inspect the `ResourceSlice` objects and the DRA driver instead.
>
> **(b)** Compatibility (link 5). The device file arrived, but the image's CUDA software needs a newer driver. Upgrade the node's driver or use an image built for a CUDA version it supports. Changing the pod's GPU count will not help.

---

### Retention Anchors

**Core primitives**

- **Host driver:** kernel code that operates the GPU.
- **Container toolkit:** adds device files and driver libraries to a container.
- **Device plugin:** advertises a count and supplies devices on the node.
- **DRA:** describes individual devices and lets claims set conditions on them.
- **GPU node pool:** expensive hardware fenced with taints and targeted by requests and labels.
- **MIG vs time-slicing:** hardware-separated pieces vs turns on a shared whole.

**Causal edges**

- Driver → publication → allocatable devices → scheduling → injection → computation.
- `Pending` → start with the scheduler's event, then publication and placement rules.
- `Running` with no GPU → start with the pod's request, then injection, then compatibility.

**Boundary conditions**

- A patched extended resource tests counting only, never device access.
- A missing GPU request does not always guarantee no GPU access. Some NVIDIA runtime configurations honor an image's `NVIDIA_VISIBLE_DEVICES` setting and expose GPUs anyway. Treat this as a security setting to verify.
- A replica count under time-slicing is not a memory or compute guarantee.
- DRA features change between releases. Partitionable devices, for example, became stable in v1.38, so check your cluster's version and driver support. [kubernetes](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/)
