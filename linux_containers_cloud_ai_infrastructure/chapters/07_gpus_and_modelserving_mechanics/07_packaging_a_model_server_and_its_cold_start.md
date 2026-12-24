## Packaging a Model Server and Its Cold Start

### Advance Organizer

**Goal.** Put a small language model behind an HTTP API in a container, run it on Kubernetes with a CPU and then a GPU, predict how long a new copy takes to become useful, and set health checks that match.

**What you bring:**

- **Hardened images (ch02.it09):** a small, pinned base image, a non-root user, and a server that receives stop signals.
- **Probes (ch04.it05):** *startup* asks "has it finished booting?", *readiness* asks "may it receive traffic?", and *liveness* asks "should it be restarted?"
- **Persistent volumes (ch04.it08):** a volume claim requests storage that outlives a container.
- **Model memory (ch07.it03):** weights, the KV cache (working memory for conversations), and headroom must all fit.
- **GPUs in Kubernetes (ch07.it06):** a pod asks for `nvidia.com/gpu` and lands on a node that offers it.

**Three new ideas:**

| Term | Plain meaning |
| --- | --- |
| **Inference server** | A long-running program that loads a model once, then answers requests over HTTP. *Inference* means using a trained model to produce output. |
| **Weight storage and caching** | Where the model file lives before the server reads it, and which copies survive a restart. |
| **Cold-start time budget** | An itemized estimate of the time from "I need a copy" to "this copy can answer". |

**When this applies:** any service that must move or load something large before it can do work.

We use `llama-server`, the server from the llama.cpp project. It reads model files in **GGUF** format (one file holding the weights plus a description of the model). The project publishes a CPU server image tagged `server` and an NVIDIA GPU image tagged `server-cuda`, built with CUDA 12. Server flags change often. This unit was checked against the project documentation in December 2026. The files below have not been executed while writing, and timing numbers marked "assumed" are for practice, so measure your own. [github](https://github.com/ggml-org/llama.cpp/blob/master/docs/docker.md)

> [!question] Entry Prediction  
> A container first downloads a 491 MB model file (taking 40 s), then loads it. Five seconds after you deploy it, `kubectl get pods` says `Running`.
>
> 1. Would a request succeed right now?
> 2. With no readiness probe, would a Service send traffic to this pod?
> 3. You add only a liveness probe on the server's `/health` URL with default settings (every 10 s, 3 failures allowed). What happens?

> [!check]- Answer & Why
>
> 1. **No.** `Running` means a process was started. The server program has not even begun, so nothing is listening on the port.
> 2. **Yes.** Without a readiness probe, Kubernetes treats a started container as ready, so the pod joins the Service's endpoints and receives requests that fail.
> 3. **A restart loop.** Three failures arrive after roughly 20 to 30 s, before the 40 s download ends. The kubelet stops the container, and the new container starts the download again. You will likely see `CrashLoopBackOff` even though the code has no bug.

---

### Conceptual Why + Worked Example

#### Step 1: See "running" and "ready" come apart

In your lab VM, download one small model and check it. A **checksum** (here SHA-256) is a fingerprint of a file's bytes; if it matches, the file is complete and unaltered. This file is listed at 491 MB. [huggingface](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct-GGUF/blob/12145bd1d629190a4d44254073650877954d02c9/qwen2.5-0.5b-instruct-q4_k_m.gguf)

```bash
mkdir -p models && cd models
export MODEL_URL="https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct-GGUF/resolve/12145bd1d629190a4d44254073650877954d02c9/qwen2.5-0.5b-instruct-q4_k_m.gguf"
curl -fL -o qwen.gguf -w 'bytes per second: %{speed_download}\n' "$MODEL_URL"
echo "74a4da8c9fdbcd15bd1f6d01d621410d31c6fc00986f5eb687824e7b93d7a9db  qwen.gguf" | sha256sum -c -
cd ..
```

Write down the download speed. You will need it for the estimate. Now start the server and poll it:

```bash
docker run -d --name llm -p 8080:8080 -v "$PWD/models:/models:ro" \
  ghcr.io/ggml-org/llama.cpp:server \
  -m /models/qwen.gguf --host 0.0.0.0 --port 8080 --ctx-size 2048

while true; do
  code=$(curl -s -o /dev/null -w '%{http_code}' http://localhost:8080/health)
  echo "$(date +%T) $code"
  [ "$code" = 200 ] && break
  sleep 0.2
done
docker ps
```

An illustrative run:

```text
10:00:00 000    <- no HTTP answer yet
10:00:00 503    <- answering, but "still loading"
10:00:01 503
10:00:02 200    <- ready
```

`/health` returns 503 while the model is loading and 200 once it is loaded and ready. Status 503 means "service unavailable". Throughout this window `docker ps` reports the container as `Up`. With a small file you may catch only one 503, or none. [raw.githubusercontent.com](https://raw.githubusercontent.com/ggml-org/llama.cpp/HEAD/tools/server/README.md)

Two flags matter. By default the server listens only on `127.0.0.1`, on port 9931. Loopback is unreachable from outside the container, and many older examples assume port 8080. Set both explicitly. [raw.githubusercontent.com](https://raw.githubusercontent.com/ggml-org/llama.cpp/HEAD/tools/server/README.md)

Confirm that it generates text:

```bash
curl http://localhost:8080/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"Say hello"}],"max_tokens":16}'
docker rm -f llm
```

#### Step 2: Draw the whole chain

```mermaid
flowchart TD
  A[New pod wanted] --> B[Place on a node: may require creating one]
  B --> C[Pull image, unless the node already has it]
  C --> D[Container starts: startup probe clock begins]
  D --> E[Fetch weights, unless already cached]
  E --> F[Read weights into RAM]
  F --> G[Copy weights to GPU memory: GPU only]
  G --> H[Warmup: one empty practice run]
  H --> I["/health returns 200"]
  I --> J[Pod Ready: Service sends traffic]
```

The kernel knows that a process exists. It has no idea whether that process has a model loaded. Only the program can report that, which is why the probe must ask the program. Warmup, an empty run made before serving, is on by default. [raw.githubusercontent.com](https://raw.githubusercontent.com/ggml-org/llama.cpp/HEAD/tools/server/README.md)

> [!warning] Misconception 1: "The pod is Running, so the replica is ready"  
> `Running` describes the process. `Ready` describes the pod's permission to receive traffic. Only a readiness probe (with a startup probe in front of it) ties that permission to the model actually being loaded. Kubernetes also ignores any `HEALTHCHECK` written into an image, so you must declare probes in the manifest.

#### Step 3: Decide where the weights live

A **cache** is a saved copy that lets you skip repeating slow work.

| Strategy | Where the delay occurs | Copy survives a container restart? | On a brand-new node | Counted by the startup probe? |
| --- | --- | --- | --- | --- |
| Baked into the image | Image pull | Yes (node's image cache) | Pulled again | **No** |
| Downloaded at every start | Container start | No | Downloaded again | Yes |
| Downloaded once to a persistent volume | First container start | Yes | Reused if the volume can attach there | Yes, first time |

A fourth cache is automatic: the **page cache**, where the kernel keeps recently read file data in RAM. It makes a second start on the same node look faster than a truly cold one.

We choose the persistent volume, because model files change rarely and containers restart more often than models change.

#### Step 4: Estimate before you configure

$$
T_{\text{ready}} = T_{\text{place}} + T_{\text{pull}} + \underbrace{T_{\text{fetch}} + T_{\text{load}} + T_{\text{gpu}} + T_{\text{warm}}}_{W,\ \text{inside the startup window}}
$$

Each transfer takes $\text{time} = \text{bytes} / \text{rate}$. Networks are quoted in **bits** per second and files in **bytes**, so divide by 8: 1 Gbit/s is at most 125 MB/s.

**CPU estimate.** Assumed: typical download 50 MB/s, slow day 20 MB/s, volume read 200 MB/s, warmup 2 s.

| Term | Typical | Slow day |
| --- | --- | --- |
| Fetch: 491 MB | 491/50 ≈ 9.8 s | 491/20 ≈ 24.6 s |
| Load: 491 MB at 200 MB/s | 2.5 s | 2.5 s |
| Warmup | 2 s | 2 s |
| **Window $W$** | **≈ 14 s** | **≈ 29 s** |

Take the slow-day value and double it as a safety margin (a rule of thumb, not a law): about 58 s. Probing every 5 s:

$$
\text{failureThreshold} = \lceil 58 / 5 \rceil = 12 \quad (\text{a 60 s window})
$$

The symbol $\lceil\ \rceil$ means "round up". Why be generous? A window that is too long only delays noticing a stuck start. A window that is too short can kill every attempt, so the service **never** starts.

#### Step 5: Package the server

Two files in an empty folder. First, `start.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
file="/models/${MODEL_FILE}"

if [[ ! -f "$file" ]]; then
  echo "cache miss: downloading weights"
  curl -fL -o "${file}.part" "$MODEL_URL"
  echo "${MODEL_SHA256}  ${file}.part" | sha256sum -c -
  mv "${file}.part" "$file"
fi

echo "weights present: starting server"
exec /app/llama-server -m "$file" --host 0.0.0.0 --port 8080 --ctx-size 2048 "$@"
```

- **`.part`, then `mv`:** a rename within one filesystem happens all at once. A file with the final name is therefore always complete, even if a download was cut off.
- **`exec`:** the server replaces the shell as PID 1, so it receives `SIGTERM`.
- **`"$@"`:** passes along extra flags, which we use for the GPU.

Second, the `Dockerfile`:

```dockerfile
ARG BASE=ghcr.io/ggml-org/llama.cpp:server
FROM ${BASE}
RUN mkdir -p /models && chown 10001:10001 /models
COPY --chmod=0755 start.sh /app/start.sh
USER 10001
ENTRYPOINT ["/app/start.sh"]
```

The official server image already includes `curl` and places the server at `/app/llama-server`. For repeatable builds, pass `BASE` as a digest (`...@sha256:...`) that you have resolved, not a moving tag. Then build and push: [github](https://github.com/ggml-org/llama.cpp/blob/master/.devops/cpu.Dockerfile)

```bash
docker build -t registry.example.com/llm-server:cpu-v1 .
docker push registry.example.com/llm-server:cpu-v1
```

#### Step 6: Deploy on CPU with matching probes

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: llm-weights}
spec:
  accessModes: ["ReadWriteOnce"]        # one node at a time may mount it
  resources: {requests: {storage: 5Gi}}
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: llm}
spec:
  replicas: 1
  selector: {matchLabels: {app: llm}}
  strategy:
    rollingUpdate: {maxSurge: 0, maxUnavailable: 1}
  template:
    metadata: {labels: {app: llm}}
    spec:
      securityContext: {fsGroup: 10001}  # lets group 10001 write to the volume
      containers:
      - name: server
        image: registry.example.com/llm-server:cpu-v1
        env:
        - {name: MODEL_FILE, value: qwen.gguf}
        - {name: MODEL_URL, value: "https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct-GGUF/resolve/12145bd1d629190a4d44254073650877954d02c9/qwen2.5-0.5b-instruct-q4_k_m.gguf"}
        - {name: MODEL_SHA256, value: "74a4da8c9fdbcd15bd1f6d01d621410d31c6fc00986f5eb687824e7b93d7a9db"}
        ports: [{containerPort: 8080}]
        resources:
          requests: {cpu: "2", memory: 2Gi}
          limits: {memory: 2Gi}
        volumeMounts: [{name: weights, mountPath: /models}]
        startupProbe:
          httpGet: {path: /health, port: 8080}
          periodSeconds: 5
          failureThreshold: 12           # 60 s, from the estimate
        readinessProbe:
          httpGet: {path: /health, port: 8080}
          periodSeconds: 5
          failureThreshold: 2
        livenessProbe:
          httpGet: {path: /health, port: 8080}
          periodSeconds: 10
          timeoutSeconds: 5
          failureThreshold: 6            # about 60 s of failures
      volumes:
      - name: weights
        persistentVolumeClaim: {claimName: llm-weights}
```

Why these choices:

- **Startup probe** holds back the other two until it first succeeds. Slow booting gets 60 s without making later failure detection slow to configure.
- **Readiness** reacts quickly, because removing a pod from traffic is cheap and reversible.
- **Liveness** reacts slowly, because a restart throws away the loaded model and pays for loading again.
- **`maxSurge: 0`** stops a rollout from starting a second pod that may be unable to attach the single-node volume. The price with one replica is downtime during updates.

Check the estimate against reality:

```bash
kubectl apply -f llm.yaml
kubectl get pods -w            # 0/1 Running, later 1/1 Running
kubectl describe pod -l app=llm   # events: image pull time, probe failures
kubectl logs deploy/llm
```

A few `Startup probe failed` events during boot are expected. Compare the pod's scheduled time with its ready time (`kubectl get pod <name> -o yaml`, under `conditions`). Then delete the pod and time the replacement: the log should show no `cache miss`.

#### Step 7: Move to a GPU

First confirm the model fits: under 0.5 GB of weights plus KV cache and headroom is small for a data-center GPU. Build the GPU image from the same folder:

```bash
docker build --build-arg BASE=ghcr.io/ggml-org/llama.cpp:server-cuda \
  -t registry.example.com/llm-server:cuda-v1 .
```

Change these parts of the pod template. Your node pool's label and taint may be named differently.

```yaml
      nodeSelector: {pool: gpu}
      tolerations:
      - {key: nvidia.com/gpu, operator: Exists, effect: NoSchedule}
      containers:
      - name: server
        image: registry.example.com/llm-server:cuda-v1
        args: ["--n-gpu-layers", "all"]
        resources:
          requests: {cpu: "2", memory: 4Gi}
          limits: {memory: 4Gi, nvidia.com/gpu: 1}
```

A model is built of stacked **layers**, and this flag says how many go to the GPU. (These are unrelated to image layers.) The default is `auto`; asking for `all` states your intent. Confirm in the startup log that every layer was offloaded, because a server can answer correctly while running on the CPU. The log wording varies between versions. [raw.githubusercontent.com](https://raw.githubusercontent.com/ggml-org/llama.cpp/HEAD/tools/server/README.md)

The estimate changes shape. Assume a 2 GB compressed GPU image, a 100 MB/s network, and 10 s of GPU warmup. The pull is about 20 s plus unpacking, while fetching the model is only about 5 s. For a **small** model, the GPU software can outweigh the weights. Measure your image and do not guess.

---

### Faded Example

A GPU service uses an **8 GB** model (decimal) on a persistent volume, on a node that does not exist yet. All values are assumed:

| Item | Value |
| --- | --- |
| Create the node | 180 s |
| Compressed image (without weights) | 2 GB |
| Network, typical / slow | 100 / 50 MB/s |
| Unpack the image | 20 s |
| Read from volume | 400 MB/s |
| Copy to GPU | 4 GB/s |
| Warmup | 10 s |

One Deployment term is new: `progressDeadlineSeconds` (default 600) is how long a rollout may go without progress before Kubernetes reports it as failed.

> [!question] Fill in the blanks
>
> 1. $T_{\text{pull}} = \_\_\_$
> 2. $T_{\text{fetch}}$: typical $\_\_\_$, slow $\_\_\_$
> 3. $T_{\text{load}} + T_{\text{gpu}} = \_\_\_$
> 4. Slow-case window $W = \_\_\_$
> 5. With `periodSeconds: 10` and a margin of 2, `failureThreshold` $= \_\_\_$
> 6. Typical total on the fresh node $= \_\_\_$
> 7. Is the default progress deadline safe? $\_\_\_$
> 8. You now bake the weights into the image, and unpacking takes 60 s. Typical fresh-node total $= \_\_\_$

> [!check]- Answer & Why
>
> 1. $2000/100 + 20 = 40$ s. Pulling is download **and** unpack.
> 2. $8000/100 = 80$ s; $8000/50 = 160$ s.
> 3. $8000/400 + 8/4 = 22$ s. Adding them is slightly cautious, since the two can overlap.
> 4. $160 + 22 + 10 = 192$ s. Placement and pull are excluded because the container has not started.
> 5. $\lceil 2 \times 192 / 10 \rceil = 39$, a 390 s window.
> 6. $180 + 40 + (80 + 22 + 10) = 332$ s, about 5.5 minutes.
> 7. **No.** $180 + 40 = 220$ s before the container starts, plus a probe window of up to 390 s, is 610 s. A start that is still within its probe budget could be reported as a failed rollout. Use something like 900.
> 8. Pull: $(2000 + 8000)/100 + 60 = 160$ s. Window: $22 + 10 = 32$ s. Total: $180 + 160 + 32 = 372$ s. That is **slower** than 332 s here.

> [!warning] Misconception 2: "Baking the weights into the image removes cold-start delay"  
> The bytes still have to reach the node. Baking moves their cost from fetch into image pull, where the startup probe does not see it. On a warm node it can start quickly (32 s above), but a volume-cached copy does too. A new node pays in full.

Baking can still be a sound choice: one image digest then fixes both code and model, and startup needs no download site. If you bake, use a multi-stage build so the large file has its own cached layer:

```dockerfile
ARG BASE=ghcr.io/ggml-org/llama.cpp:server
FROM ${BASE} AS fetch
ARG MODEL_URL
ARG MODEL_SHA256
RUN curl -fL -o /tmp/model.gguf "$MODEL_URL" \
 && echo "$MODEL_SHA256  /tmp/model.gguf" | sha256sum -c -

FROM ${BASE}
COPY --from=fetch /tmp/model.gguf /models/model.gguf
COPY --chmod=0755 start.sh /app/start.sh
ENV MODEL_FILE=model.gguf
USER 10001
ENTRYPOINT ["/app/start.sh"]
```

The weights come **before** the script, so editing `start.sh` does not rebuild or re-upload the weight layer.

---

### Boundary Conditions & Failure Modes

The estimate is a sum of simple transfers. It misleads you when its assumptions break.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Storage or download site is slower than the network | You used the wrong rate | Use the slowest link; measure it |
| Several replicas start together and share one link | Each gets only part of the rate | Divide the rate and recompute |
| You timed a restart on the same node | Page cache and image cache hide the true cost | Time a start on a fresh node |
| A tight CPU limit | Throttling stretches load and warmup | Measure with the production limits |
| A volume is mounted on `/models` of a baked image | The mount hides the baked file | Mount elsewhere or drop the volume |
| `RUN chown` or `chmod` on a baked model file | Copy-up stores a second full copy in a new layer | Set it during `COPY` |
| More than one replica with one single-node volume | Pods on other nodes cannot attach it | Give each replica its own claim, as a StatefulSet does |
| Pod deleted during the download | The shell is PID 1 and ignores `SIGTERM`, so stopping waits out the grace period | Put a minimal init process in front |
| GPU rollout with `maxSurge` above 0 and no free GPU | The new pod stays `Pending` | Free a GPU first (`maxSurge: 0`) or add capacity |

A passing `/health` also has a limit: it tells you the model is loaded. It does not tell you that answers are fast or good.

---

### Exit Check (Unassisted Problem & Transfer)

Work both on paper before opening the answers.

> [!question] Problem: the restart loop  
> A GPU service downloads a 4.5 GB model into the container's own filesystem at every start. The network is 1 Gbit/s and achieves 80% of that. Reading the file takes place at 500 MB/s, the GPU copy takes 1 s, and warmup 9 s. The only probe is liveness: `initialDelaySeconds: 30`, `periodSeconds: 10`, `failureThreshold: 3`. The pod keeps restarting.
>
> 1. Compute the startup window.
> 2. Explain the loop.
> 3. Specify new probes.
> 4. Name the change that makes later restarts cheap.

> [!check]- Answer & Why
>
> 1. Rate: $1000/8 \times 0.8 = 100$ MB/s. Fetch $= 45$ s, load $= 9$ s, then $+1 + 9$, so $W = 64$ s.
> 2. Liveness fails at about 30, 40, and 50 s, so the kubelet decides to stop the container before the 64 s start can finish. The new container has a fresh filesystem, so it downloads all 4.5 GB again.
> 3. Add a startup probe on `/health` with at least $2 \times 64 = 128$ s, for example every 5 s with `failureThreshold: 26` (130 s). Add readiness so traffic waits for 200. Keep a lenient liveness probe; its initial delay is no longer needed. Raising only the liveness delay would be a weaker fix, because readiness still would not protect users.
> 4. Store the weights on a persistent volume, downloading to a temporary name and renaming after the checksum passes. A restart then costs about $9 + 1 + 9 = 19$ s.

> [!question] Transfer: a service with no language model  
> A product search service needs a 12 GB index file in memory before it can answer. The team baked the index into the image "to eliminate cold start". On nodes that ran it before, a pod is ready in 40 s. On newly added nodes it takes 6 minutes, the pod shows `ContainerCreating` for most of that time, and there are no probe failures. A colleague proposes raising the startup probe's `failureThreshold`.
>
> 1. Where is the time going?
> 2. Will the proposal help?
> 3. What would you measure and change?

> [!check]- Answer & Why
>
> 1. In the image pull: the new node has no cached layers, so it must download and unpack 12 GB plus the program.
> 2. **No.** The container has not started, so the startup probe has not begun. This is also why there are no failures. The threshold neither causes nor shortens the wait.
> 3. Read the pull duration from the pod's events and compare it with compressed image size divided by the real transfer rate, allowing for unpacking. Check any rollout deadline against the full total. To shorten it, reduce the bytes (a smaller index or base image), use a faster registry path in the same region, arrange for the data to already be near the node (such as a volume that can attach there), or have the image cached on nodes before they take work. Each moves or prepays the cost. Measure a fresh-node start after any change.

---

### Retention Anchors

**Decision triggers**

- "Big file needed before serving" → write the cold-start budget, term by term.
- "Where should weights live?" → ask which events must reuse the copy: a container restart, a pod replacement, or a new node.
- "Probe values?" → estimate $W$, use a slow-case rate, add margin, then measure.

**Invariants**

- Running ≠ loaded ≠ fast.
- The startup probe clock begins when the **container** starts, not when the pod is created.
- Caching and baking move or avoid transfers only for copies that already exist where they are needed.

**Common traps**

- Confusing Gbit/s with GB/s (a factor of 8).
- Timing a warm start and calling it cold.
- Listening on `127.0.0.1`, or assuming the old default port.
- Using liveness to cover slow booting.
- Forgetting that the GPU runtime image is itself large.
