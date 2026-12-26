## Contiguous Reservation and Fragmentation

### Advance Organizer

You already know how to build a **GPU memory budget**: weights, runtime overhead and headroom come out of VRAM (the GPU's memory), and what remains holds the **KV cache** (the stored keys and values for every token of every running request). You also know **memory-limited concurrency**: the KV budget divided by the KV bytes of one request at a planning length.

That calculation can promise far more concurrency than a real server delivers. This unit explains one major reason: *how* the server sets memory aside.

Two plain-language terms come first:

- A **reservation** is memory set aside for one request. No other request may use it, whether or not anything has been written there.
- **Contiguous** means one unbroken stretch. Memory positions are numbered (these numbers are **addresses**), so a contiguous run is something like positions 100 through 199 with no gaps.

> [!question] Entry Prediction  
> An illustrative server snapshot is shown below. This server reserves room for its longest allowed request (8,192 tokens) for every request it lets start.
>
> 
>
```text
time=12:04:31 kv_budget_mib=6144 kv_reserved_mib=6144 kv_used_mib=875 running=6 waiting=4
time=12:04:31 req=g7 prompt_tokens=500 max_tokens=200 state=waiting
```
>
> Request `g7` will never exceed 700 tokens. Can it start now? Write down yes or no, and one reason.

> [!check]- Answer & Why  
> **No.** Only 875 of 6,144 MiB holds real data, but all 6,144 MiB is *reserved*. This server's rule asks for a full 8,192-token reservation, even for a 700-token request, and there is no unreserved memory left.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: price one token, then one reservation

Take a model with the shape of Llama 3.1 8B: 32 layers, 8 key/value heads, head dimension 128, and 2 bytes per element.

$$
\text{bytes per token} = 2 \times 32 \times 8 \times 128 \times 2 = 131{,}072 \text{ bytes} = 128 \text{ KiB}
$$

So 1,024 tokens take 128 MiB, and 8,192 tokens take exactly 1 GiB.

The GPU has 24 GiB. Using rounded figures:

$$
\text{KV budget} = 24 - 15\ (\text{weights}) - 1.5\ (\text{overhead}) - 1.5\ (\text{headroom}) = 6 \text{ GiB}
$$

#### Worked Example 1: where did the 6 GiB go?

**Step 1: Size one reservation.** The server cannot know how long an answer will be when a request arrives, so it plans for the longest allowed: $8{,}192 \times 128 \text{ KiB} = 1 \text{ GiB}$.

**Step 2: Count how many requests can start.** Each takes 1 GiB, so $6 \div 1 = 6$ requests. This matches `running=6`.

**Step 3: Count the real data.** The six requests currently hold 900, 1,400, 600, 2,100, 700 and 1,300 tokens, for a total of 7,000. At 0.125 MiB per token, that is 875 MiB.

**Step 4: Find the reserved but empty space.** $6{,}144 - 875 = 5{,}269$ MiB, or 85.8% of the budget. It holds nothing, yet no other request may use it.

This is **internal fragmentation**: space *inside* a reservation that is not being used.

**Step 5: Separate "not yet" from "never".** Suppose the six requests eventually finish at 1,100, 1,900, 800, 2,600, 1,000 and 1,600 tokens (9,000 total, or 1,125 MiB).

| Part of the 6,144 MiB | MiB | Share |
| --- | --- | --- |
| Holding data now | 875 | 14.2% |
| Empty now, filled later | 250 | 4.1% |
| Reserved and never filled | 5,019 | 81.7% |

In this course, internal fragmentation means all reserved-but-empty space at a given moment (the last two rows). Some papers use the term only for the "never" part, so check which definition a source uses.

#### Faded Example: your turn

> [!question] Same model, same 6 GiB, shorter maximum  
> The server's maximum is now **4,096 tokens**. Running requests hold 1,024 tokens each on average.
>
> 1. Reservation size (done for you): $4{,}096 \times 128 \text{ KiB} = 512 \text{ MiB}$
> 2. Requests that can start: ______
> 3. MiB holding data when all of them are running: ______
> 4. Internal fragmentation, in MiB and as a share of the budget: ______

> [!check]- Answer & Why  
> 2. $6{,}144 \div 512 = 12$ requests.  
> 3. Each holds $1{,}024 \times 0.125 = 128$ MiB, so $12 \times 128 = 1{,}536$ MiB.  
> 4. $6{,}144 - 1{,}536 = 4{,}608$ MiB, which is **75%**.
>
> **Why it matters:** halving the maximum doubled the number of running requests with the same hardware. Waste is still large because typical requests remain far below the maximum. The price is that requests longer than 4,096 tokens can no longer be served here.

#### Representational: a small memory you can simulate

Now change the rule. Each request reserves **its own** maximum: prompt tokens plus `max_tokens`. The prompt length is known on arrival, and `max_tokens` caps the output. Reservations now differ in size.

Use a toy 2 GiB memory. For drawing, mark it in units of 1,024 tokens (128 MiB each), giving 16 units. The marks are only a ruler; each reservation is one unbroken run. New requests take the first run from the left that is big enough.

- A, B, C and D arrive and reserve 4, 5, 3 and 4 units. The memory is full.
- A and C finish, so their reservations are released.
- E arrives with a 4,096-token prompt and `max_tokens=2048`. It needs 6,144 tokens, which is **6 units**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 270" role="img" style="max-width:100%;height:auto">  
<title>Sixteen-unit memory strip before and after requests A and C finish (svg_diagram)</title>  
<rect x="0" y="0" width="680" height="270" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="14" fill="`#1a202c`">  
<text x="10" y="63">Full</text>  
<text x="136" y="32" text-anchor="middle">A (4)</text><text x="307" y="32" text-anchor="middle">B (5)</text><text x="459" y="32" text-anchor="middle">C (3)</text><text x="592" y="32" text-anchor="middle">D (4)</text>  
<rect x="60" y="40" width="608" height="36" fill="`#bee3f8`" />  
<rect x="60" y="40" width="114" height="36" fill="`#2b6cb0`" /><rect x="212" y="40" width="76" height="36" fill="`#2b6cb0`" /><rect x="402" y="40" width="76" height="36" fill="`#2b6cb0`" /><rect x="516" y="40" width="38" height="36" fill="`#2b6cb0`" />  
<text x="10" y="143">Later</text>  
<text x="307" y="112" text-anchor="middle">B (5)</text><text x="592" y="112" text-anchor="middle">D (4)</text>  
<rect x="60" y="120" width="608" height="36" fill="`#bee3f8`" />  
<rect x="212" y="120" width="76" height="36" fill="`#2b6cb0`" /><rect x="516" y="120" width="38" height="36" fill="`#2b6cb0`" />  
<rect x="60" y="120" width="152" height="36" fill="`#ffffff`" /><rect x="402" y="120" width="114" height="36" fill="`#ffffff`" />  
<path d="M98 40v36M136 40v36M174 40v36M212 40v36M250 40v36M288 40v36M326 40v36M364 40v36M402 40v36M440 40v36M478 40v36M516 40v36M554 40v36M592 40v36M630 40v36M98 120v36M136 120v36M174 120v36M212 120v36M250 120v36M288 120v36M326 120v36M364 120v36M402 120v36M440 120v36M478 120v36M516 120v36M554 120v36M592 120v36M630 120v36" stroke="`#718096`" stroke-width="1" />  
<path d="M212 40v36M402 40v36M516 40v36M212 120v36M402 120v36M516 120v36" stroke="`#1a202c`" stroke-width="3" />  
<rect x="60" y="40" width="608" height="36" fill="none" stroke="`#1a202c`" /><rect x="60" y="120" width="608" height="36" fill="none" stroke="`#1a202c`" />  
<text x="136" y="174" text-anchor="middle">free run: 4</text><text x="459" y="174" text-anchor="middle">free run: 3</text>  
<text x="10" y="209">E</text>  
<rect x="60" y="188" width="228" height="32" fill="`#fbd38d`" stroke="`#1a202c`" />  
<text x="174" y="209" text-anchor="middle">needs 6 in one run</text>  
<rect x="60" y="240" width="16" height="16" fill="`#2b6cb0`" /><text x="82" y="253">holds data</text>  
<rect x="200" y="240" width="16" height="16" fill="`#bee3f8`" stroke="`#1a202c`" /><text x="222" y="253">reserved, empty</text>  
<rect x="380" y="240" width="16" height="16" fill="`#ffffff`" stroke="`#1a202c`" /><text x="402" y="253">free (unreserved)</text>  
</g>  
</svg>

In the "Later" row, **7 units are free** and E needs only **6**. Still, E cannot start: the longest free run is 4.

This is **external fragmentation**: free space *outside* all reservations that cannot serve a request because it is broken into pieces that are each too small.

#### Abstract: the rules

For a server with per-token size $b$, a request whose maximum length is $T_{max}$ tokens reserves one contiguous run:

$$
R = T_{max} \times b
$$

This is **maximum-length contiguous reservation**. At any moment, the budget splits into three parts:

$$
\text{budget} = \text{data} + \text{reserved but empty} + \text{free}
$$

A new request of size $S$ can start only if **some single free run** is at least $S$.

---

### First-Principles Mechanism & Misconceptions

#### Why reserve the maximum?

The causal chain has three links:

1. A request's cache is stored as a **tensor**, conventionally laid out as one unbroken array. The software finds a token's entry by calculating its offset from the start.
2. The cache grows by one token per generation step, and the final length is unknown until the model stops.
3. If the server reserved only today's length, a neighbor could occupy the space just past the end. The run could not grow in place.

So the server claims the worst case in advance. (The strip lumps all layers' keys and values into one run. Real software may keep a separate run per tensor, but the accounting works the same way.)

A 2023 study of serving systems that reserved memory this way ([Kwon et al., SOSP 2023](https://arxiv.org/abs/2309.06180)) found that only about 20% to 38% of KV memory held actual token data. Those figures apply to the systems and workloads it tested.

#### Misconception: "Free memory is always usable memory"

> [!question] Predict  
> A 12-unit memory holds X in units 1–3, Y in 4–7 and Z in 8–10. Units 11–12 are free. W needs 5 units in one run.
>
> (a) X finishes. Can W start?  
> (b) Start again from the original state, but Z finishes instead. Can W start?

> [!check]- Answer & Why  
> **(a) No.** Free runs are units 1–3 (3 units) and 11–12 (2 units). The total is 5, but the longest run is 3.
>
> **(b) Yes.** Z's units 8–10 touch the free units 11–12, forming one run of 5. W takes units 8–12.
>
> Both cases free 3 units and leave 5 free in total. Only the **position** of the free space differs.

**Refute:** "5 units free, W needs 5, so W fits" is false in case (a).  
**Repair:** compare the request with the **longest free run**, not with total free memory.

#### Diagnosing a waiting request

```mermaid
flowchart TD
    A["Request needs S bytes"] --> B{"Is one free run at least S?"}
    B -- Yes --> C["Reserve it and start"]
    B -- No --> D{"Is total free at least S?"}
    D -- Yes --> E["Wait: external fragmentation"]
    D -- No --> F{"Are existing reservations mostly empty?"}
    F -- Yes --> G["Wait: internal fragmentation is tying up memory"]
    F -- No --> H["Wait: memory is truly full of data"]
```

#### What the user feels

A waiting request accumulates **queue wait**, which is part of TTFT (time to first token). An illustrative histogram for 100 requests on the reserving server:

| TTFT bucket | Requests |
| --- | --- |
| under 0.5 s | 62 |
| 0.5 to 1 s | 8 |
| 1 to 2 s | 2 |
| 2 to 4 s | 3 |
| 4 to 8 s | 11 |
| 8 to 16 s | 14 |

The two humps suggest two hidden populations. The median is under 0.5 s, while the 95th percentile falls in the 8 to 16 s bucket. A histogram alone does not prove the cause. Confirm that the slow requests spent their time in queue wait, then compare reserved bytes with used bytes.

#### Boundary conditions

- **Equal-sized reservations** placed in vacated slots do not cause external fragmentation: any released slot fits the next request. Waste is then internal, plus any leftover too small to form a slot.
- **Sliding reservations together** could close gaps, but it means copying live data and adds complexity. It also does nothing about empty space inside reservations.
- **A lower `max_tokens`** shrinks reservations only if the server sizes them from it. If the server always reserves its global maximum, changing `max_tokens` frees nothing at admission. A cap set too low also cuts answers off.

---

### Contrasting Cases

#### Same six requests, two reservation rules

Under the per-request rule, suppose the prompts are 600, 1,200, 500, 1,800, 400 and 1,000 tokens, each with `max_tokens=1024`. The reservations total 11,644 tokens.

| At the same moment | Server-wide maximum | Prompt + `max_tokens` |
| --- | --- | --- |
| Reserved | 6,144 MiB | 1,455.5 MiB |
| Holding data | 875 MiB | 875 MiB |
| Internal fragmentation | 5,269 MiB | 580.5 MiB |
| Free | 0 MiB | 4,688.5 MiB |
| External fragmentation risk | Very low (equal slots) | Present (mixed sizes) |

The second rule wastes much less inside reservations. Its new hazard is that, as mixed-size requests come and go, the free space can break apart.

#### Example, example, non-example

| Snapshot | What you see | Verdict |
| --- | --- | --- |
| 1 | Nothing free; reservations 14% filled; requests waiting | Internal fragmentation |
| 2 | 7 units free, longest run 4; next request needs 6 | External fragmentation |
| 3 (**non-example**) | Nothing free; six requests each hold 8,000 of 8,192 tokens | **Not** mainly fragmentation: memory is full of real data |

In snapshot 3, changing how memory is reserved would recover little. You would need more memory, fewer bytes per request, or less traffic on this server.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why does contiguous storage, combined with unknown output length, lead a server to reserve the maximum? Which kind of waste follows directly?

> [!check]- Answer & Why  
> The cache must stay in one unbroken run and keeps growing by an unknown amount. Space beyond the run cannot be counted on later, so the server claims the worst case at the start. Requests that end early or are still short leave that claim partly empty, which is **internal fragmentation**.

> [!question] 2. Discrimination  
> Each server has a 6,144 MiB budget. Classify why the next request waits.
>
| Server | Reserved | Used | Free | Longest free run | Next needs |
| --- | --- | --- | --- | --- | --- |
| P | 4,944 | 4,700 | 1,200 | 1,200 | 1,536 |
| Q | 4,096 | 3,500 | 2,048 | 768 | 1,024 |
| R | 6,144 | 600 | 0 | 0 | 1,024 |

> [!check]- Answer & Why
>
> - **P: true shortage.** Total free (1,200) is less than the need (1,536), and reservations are about 95% filled.
> - **Q: external fragmentation.** Total free (2,048) exceeds the need, but the longest run (768) does not.
> - **R: internal fragmentation.** Everything is reserved, yet under 10% holds data.
>
> The order of tests matters: check the longest run, then total free, then how full the reservations are.

> [!question] 3. Novel transfer: gateway routing  
> You have two replicas, each with a 6 GiB KV budget. Traffic is 2 requests/s. Of these, 90% are short (at most 2,048 total tokens, 8 s in system) and 10% are long (at most 8,192 total tokens, 25 s in system). Each replica reserves its own server-wide maximum.
>
> Compare (a) both replicas set to 8,192 with mixed traffic against (b) a gateway (the front-door service that forwards requests) sending short requests to a 2,048 replica and long ones to an 8,192 replica. Assume time in system stays fixed.

> [!check]- Answer & Why  
> **Requests that need to be in flight** (Little's Law):
>
> - Short: $0.9 \times 2 \times 8 = 14.4$
> - Long: $0.1 \times 2 \times 25 = 5$
> - Total: 19.4
>
> **(a)** Each replica fits 6, for 12 total. Since 19.4 exceeds 12, the queue keeps growing.
>
> **(b)** A 2,048-token reservation is 256 MiB, so the short replica fits 24 (need: 14.4). The long replica fits 6 (need: 5). Both keep up on average.
>
> **Why:** short requests stop paying for long-request reservations. The long replica has little slack, so bursts could still queue there. Holding time in system fixed is a simplification, because more requests per batch can raise TPOT.

> [!question] 4. Spiral link: the memory budget  
> You move the original server (8,192 maximum) to a 32 GiB GPU with the same weights, overhead and headroom. How many requests can start? If request lengths stay the same, what happens to the share of the KV budget holding data?

> [!check]- Answer & Why  
> $\text{KV budget} = 32 - 15 - 1.5 - 1.5 = 14$ GiB, so **14 requests** can start, up from 6.
>
> The data share stays near **14%**. Each new reservation is as empty as the old ones. More memory buys more slots, not better use of each slot.

---

### Retention Anchors

**Primitives**

- **Maximum-length contiguous reservation:** one unbroken run sized for the longest the request may become.
- **Internal fragmentation:** empty space *inside* a reservation.
- **External fragmentation:** enough free space in total, but no single run large enough.

**Causal edges**

- Unbroken storage + unknown final length → reserve the maximum up front.
- Maximum far above typical length → large internal fragmentation → fewer running requests → more queue wait → worse tail TTFT.
- Mixed reservation sizes + requests finishing at different times → free space can split → external fragmentation.

**Refuted misconception**

- ~~Free memory is always usable memory.~~ A request needs one free run that is big enough.

**Next:** the following unit asks what changes if a request's cache no longer has to be one unbroken run.
