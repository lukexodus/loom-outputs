## Cache Affinity: Routing Requests to Where Their Prefix Lives

### Advance Organizer

You already know that reusing a cached prefix skips prefill and lowers TTFT. This unit asks what happens to that saving when you run **several replicas**.

- **Refresher, replicas:** several copies of a model server can sit behind one address, and each request is handled by one of them.
- **Refresher, savings:** the TTFT saved by a cache hit is roughly the cached token count divided by the effective prefill speed.

The component that chooses the replica is called the **router**. Its choice decides whether a request finds its prefix already computed, and also how long the request waits in line.

> [!question] Entry Prediction  
> One replica serves 40 customers, each with its own long system prompt. You grow to 4 replicas, and the router takes turns (0, 1, 2, 3, 0, …), which is called **round-robin**.
>
> 1. Does the cache hit rate rise because you now have four times the memory?
> 2. You then send each customer to one fixed replica. If one customer's traffic jumps, what breaks first: hit rate or p95 TTFT?

> [!check]- Answer & Why
>
> 1. **Not necessarily.** Each replica sees every customer, so each tries to store the same 40 prompts. Four memories full of copies hold little more variety than one.
> 2. **p95 TTFT.** The popular prefix stays cached, so hit rate looks healthy while requests pile up in one replica's queue.

---

### Concrete-to-Abstract Model

#### Step 1: How big is one cached prefix?

Take a model with 32 layers, 8 key/value heads, head dimension 128, and FP16 values (2 bytes each).

$$
\text{KV bytes per token} = 2 \times 32 \times 8 \times 128 \times 2 = 131{,}072 = 128\text{ KiB}
$$

The workload:

| Quantity | Value |
| --- | --- |
| System prompt per customer (stable) | 4,096 tokens |
| User question (changes every request) | 1,000 tokens |
| Output | 500 tokens |
| KV memory per replica | 16 GiB |
| Of which available for cached prefixes | 8 GiB |
| Of which used by running requests' own tokens | 8 GiB |

One system prompt occupies $4{,}096 \times 128\text{ KiB} = 0.5\text{ GiB}$. All 40 need **20 GiB**, but one replica has room for only 8 GiB, or **16 prompts**.

#### Step 2: Each replica has a separate cache

A replica's KV cache lives in its own GPU memory. In the standard setup assumed here, replica 1 cannot read what replica 0 computed.

This router log shows one customer, `acme`, on fresh replicas with no queue (prefill speed 8,000 tokens/s):

```text
ROUND-ROBIN
req1 acme -> replica0  cached=0     prefilled=5096  TTFT=0.64s
req2 acme -> replica1  cached=0     prefilled=5096  TTFT=0.64s
req3 acme -> replica2  cached=0     prefilled=5096  TTFT=0.64s
req4 acme -> replica3  cached=0     prefilled=5096  TTFT=0.64s
req5 acme -> replica0  cached=4096  prefilled=1000  TTFT=0.13s

FIXED HOME
req1 acme -> replica2  cached=0     prefilled=5096  TTFT=0.64s
req2 acme -> replica2  cached=4096  prefilled=1000  TTFT=0.13s
req3 acme -> replica2  cached=4096  prefilled=1000  TTFT=0.13s
```

The warm-up cost is only part of the problem. The lasting problem is **memory**: when you take turns, every replica competes to hold every prompt. In the picture below, "same copies everywhere" wastes room, while "one home each" lets different replicas hold different prompts.

<!-- tapestry-visual:start id=ch05.it06.v1 -->
![Left, four replicas store duplicate prefix blocks and overflow. Right, four replicas store different prefix blocks with no overflow.](Attachments/ch05_it06_v1.png)
*Equal memory, different variety: copies crowd out other prefixes.*
<!-- tapestry-visual:end id=ch05.it06.v1 -->

#### Step 3: Prefix-hash affinity routing

**Affinity** means deliberately sending related requests to the same place. **Prefix-hash affinity routing** does it in three moves:

1. Take the first $K$ tokens of the prompt, the part that stays stable.
2. Turn them into a large number with a hash.
3. Take the remainder after dividing by the replica count $N$ (written `% N` in code). That replica is the prefix's **home**.

```python
import hashlib

N = 4      # replicas, numbered 0..3
K = 4096   # length of the stable prefix, in tokens

def home_replica(token_ids):
    prefix = token_ids[:K]                  # stable part ONLY
    digest = hashlib.sha256(str(prefix).encode()).hexdigest()
    return int(digest, 16) % N
```

Equal prefixes give equal hashes, so they reach the same home without the router storing a customer list. A fixed hash such as SHA-256 is used because Python's built-in `hash()` can give different results for the same text in different processes.

Suppose the hash places 10 customers on each replica (real placement is lumpier). Each home now needs $10 \times 0.5 = 5$ GiB, which fits inside 8 GiB.

| Routing | Chance the prefix is cached | Token-weighted hit rate |
| --- | --- | --- |
| Round-robin | $16/40 = 40\%$ | $0.40 \times 4096/5096 \approx 32\%$ |
| Prefix affinity | about 100% after warm-up | $4096/5096 \approx 80\%$ |

The 40% assumes all customers are equally popular, arrive in random order, and are evicted least-recently-used.

#### Step 4: The popular customer

Each request takes about $0.125 + 499 \times 0.020 \approx 10$ s from start to finish. Memory for running requests allows:

$$
\frac{8\text{ GiB}}{1{,}500 \text{ tokens} \times 128\text{ KiB}} \approx 43 \text{ running requests per replica}
$$

So a full replica completes about $43 / 10 = 4.3$ requests per second (Little's Law, rearranged).

The fleet receives 8 requests/s, or 2 per replica. Then `acme`, whose home is replica 2, jumps from 0.2 to 4.2 requests/s. Here are the gauges and counters 60 s later:

| Replica | Arrivals/s | Running | Waiting | Token-weighted hit rate |
| --- | --- | --- | --- | --- |
| 0 | 2 | 20 | 0 | 80% |
| 1 | 2 | 20 | 0 | 80% |
| **2** | **6** | **43** | **≈100** | 80% |
| 3 | 2 | 20 | 0 | 80% |

Replica 2 receives 6 requests/s but finishes 4.3, so its queue grows by about 1.7 every second. For requests arriving in the **second** minute, an idealized TTFT histogram looks like this:

| TTFT bucket | Requests |
| --- | --- |
| ≤ 0.25 s | 360 (replicas 0, 1, 3) |
| 0.25 to 20 s | 0 |
| 20 to 30 s | ≈ 96 (replica 2) |
| 30 to 50 s | ≈ 264 (replica 2) |

These two humps are two hidden populations. The p50 is still about 0.13 s, while p95 is about **45 s**. The fleet as a whole is at only $12 / (4 \times 4.3) \approx 70\%$ of capacity.

This is the gauge blind spot you met earlier. Average running requests across replicas is about 26 of 43, which looks comfortable. Only **per-replica** waiting counts show the fire. If clients time out, also count those incomplete requests, or the histogram will look better than reality.

#### Step 5: The invariant

**Affinity vs load balance** is a trade: affinity saves prefill work by concentrating requests, while load balance saves queue time by spreading them.

> Stay home while the expected wait at home is **shorter** than the prefill time the cache saves. Otherwise, spill over.

**Spill-over** means sending a request to a backup replica when its home is too busy.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: add spill-over to the router

**1. What does a hit save?** This is the price of going to a cold replica.

$$
4{,}096 / 8{,}000 \approx 0.51 \text{ s}
$$

**2. How many waiting requests cost that much time?** The wait is the number waiting divided by the completion rate, so rearrange:

$$
\text{break-even waiting} = 0.51\text{ s} \times 4.3\text{ req/s} \approx 2.2
$$

*Why:* with 3 or more already waiting, a cold replica with a free slot delivers the first token sooner.

**3. Set the cap.** A replica's **in-flight** count includes running and waiting requests. So `CAP = 43 running + 2 waiting = 45`.

**4. Use a fixed backup order:** home, then the next number, and so on. *Why:* overflow from one prefix keeps landing on the same backup, which computes it once and then has it cached. Random spill-over would warm the prefix everywhere and recreate the duplication problem.

```python
CAP = 45
in_flight = {0: 0, 1: 0, 2: 0, 3: 0}

def route(token_ids):
    home = home_replica(token_ids)
    for step in range(N):                 # home, home+1, home+2, ...
        replica = (home + step) % N
        if in_flight[replica] < CAP:
            in_flight[replica] += 1
            return replica
    in_flight[home] += 1                  # all full: wait at home
    return home

def finished(replica):                    # call when a request ends
    in_flight[replica] -= 1
```

Call `finished` for **every** ending, including errors, timeouts and disconnects. Otherwise the count only climbs and a healthy replica looks full forever.

**5. Check the spike again.** Replica 2 keeps about 4.3 requests/s and passes about 1.7 requests/s to replica 3. Replica 3 now handles $2 + 1.7 = 3.7$ requests/s, or about 37 in flight, which is under its limit. The worst wait at home is about $2/4.3 \approx 0.5$ s, so TTFT stays near 0.6 s where it had been about 45 s.

#### Faded practice

> [!question] Faded step: set the cap and the hash length  
> **A.** A replica runs at most 64 requests, each taking 8 s. The cached prefix is 2,048 tokens and prefill speed is 10,000 tokens/s. Fill in:
>
> - Time a hit saves = ______ s
> - Completion rate = ______ req/s
> - `CAP` = 64 + ______
>
> **B.** Prompts are laid out as: 800-token platform preamble (same for everyone), then a 3,000-token customer manual, then the question. What should $K$ be?

> [!check]- Answer & Why  
> **A.** A hit saves $2{,}048/10{,}000 \approx 0.205$ s. The completion rate is $64/8 = 8$ req/s. Break-even is $0.205 \times 8 \approx 1.6$, so round down and use `CAP = 64 + 1 = 65`. Two waiting requests would mean a 0.25 s wait, which is more than the hit saves.
>
> **B.** Use $K = 3{,}800$, assuming every manual is at least 3,000 tokens.
>
> - With $K = 800$, every customer has the same hash, so **all traffic goes to one replica**.
> - With $K$ covering the whole prompt, each new question changes the hash, so requests scatter and affinity is lost.
>
> A shorter $K$ above 800 also works if the manuals already differ within that range.

#### Misconception repair

**"Round-robin keeps hit rates high across replicas."** It can, but only if every replica has room for every active prefix and reuses each one before evicting it. In our workload that needs 20 GiB per replica against 8 GiB available, so the token-weighted hit rate falls from about 80% to 32%.

**"Always routing to the cached replica is optimal."** A cache hit saves 0.51 s here. Waiting 45 s to collect that saving is a bad trade. Hit rate is a means to lower TTFT, so judge the router by per-replica queue wait and tail TTFT as well.

---

### Exit Check (Production & Transfer)

> [!question] Explain, then apply
>
> 1. In one causal chain, explain how a fleet can show an 80% hit rate and a p95 TTFT of 45 s at once.
> 2. An agent product sends: 2,000 tokens of tool instructions (same for everyone), then a session's first message (at least 1,000 tokens), then a history that grows each step. What $K$ would you hash?
> 3. One session now has 18,000 reusable tokens cached at home. Home completes 5 req/s and has 6 waiting. Other replicas are free but cold. Prefill speed is 10,000 tokens/s. Stay or spill?

> [!check]- Answer & Why
>
> 1. A popular prefix hashes to one home → affinity sends all its requests there → arrivals exceed that replica's completion rate → its queue grows. The hit rate counts reused tokens and says nothing about waiting, so it stays high.
> 2. Any $K$ above 2,000 and no more than 3,000, such as 2,500. It must reach past the shared instructions so sessions differ. It must also fit inside the first request, so later steps hash the same tokens and keep the same home.
> 3. **Stay.** A hit saves $18{,}000/10{,}000 = 1.8$ s, while the expected wait is $6/5 = 1.2$ s. Break-even is $1.8 \times 5 = 9$ waiting requests. The longer the cached prefix, the longer waiting is worthwhile, so one fixed `CAP` is only an approximation.
>
> Check that the prefix is still cached: at 128 KiB per token, this one session holds about 2.2 GiB, so a few long sessions can trigger eviction.

---

### Retention Anchors

**Core primitives**

- **Separate cache per replica:** a prefix computed on one replica does not help another in the standard setup.
- **Prefix-hash affinity:** `home = hash(first K tokens) % N`.
- **Spill-over:** when home exceeds its cap, try the next replica in a fixed order.

**Causal edges**

- Taking turns → duplicated prefixes → more eviction → fewer hits → more prefill → higher TTFT.
- Affinity → one home per prefix → more hits, but a popular prefix can overload that home.
- Break-even waiting = prefill time saved × completion rate.

**Boundary conditions**

- If all active prefixes fit on every replica and are reused often, round-robin loses little.
- A $K$ that is too short herds unrelated requests together. A $K$ that reaches into changing text scatters related ones.
- Spill-over cannot fix a full fleet. That needs more capacity or less load.
- With `% N`, changing the replica count moves most prefixes to new homes, causing a burst of cold misses. Schemes such as *consistent hashing* move far fewer.
- Several router copies that each count only their own requests will underestimate load.
- Systems that can share or transfer cache between replicas change the break-even point.
