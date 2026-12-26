## Why Average Tokens/sec Hides the User's Wait

### Advance Organizer

You are learning to read a **serving trace**, which is the per-request record of timestamps from a model server. So far you can extract each request's waits and summarize them with percentiles and histograms.

Dashboards often show one headline number instead, such as **"100 tokens/sec."** This unit shows what that number measures and what it cannot see.

- **TTFT, TPOT, E2E (refresher):** time to first token, average time per later output token, and total request time, where E2E = TTFT + (output tokens − 1) × TPOT.
- **p95 by nearest rank (refresher):** sort $n$ values and take the one at position $0.95 \times n$, rounded up.

The two new ideas are:

| Term | Plain meaning |
| --- | --- |
| **Aggregate throughput** | All output tokens from all requests, divided by the seconds of real time you watched |
| **System throughput vs per-request experience** | How much the server produces overall is a different question from how long each user waits |

> [!question] Entry Prediction  
> Two servers receive the same 20 requests. Both report **100 tokens/sec** over the same 20 seconds. How far apart can their p95 TTFT be?
>
> (a) Hardly at all (b) At most 2× (c) 10× or more
>
> Write down your choice and one reason before reading on.

> [!check]- Answer & Why  
> **(c).** The throughput figure uses only the token total and the length of the time window. It never looks at *when each request got its first token*, so those times can differ widely while the headline stays the same.

---

### Intuition to Formalism

#### 1. Concrete scene: two food counters

Picture two counters that each hand out the **same plates per hour**.

- At **Counter A, quick first bites** come first. The cook gives each customer a small portion, then goes around again.
- At **Counter B, one giant order** is finished first, while an **empty-handed line** waits.

<!-- tapestry-visual:start id=ch01.it06.v1 -->
![Two food counters with equal output. On the left every customer has a small portion and a large order is still unfinished. On the right one customer's huge order is being built while a line waits with empty plates.](Attachments/ch01_it06_v1.png)
*Equal output per hour, very different waits: the order of service decides who gets something first.*
<!-- tapestry-visual:end id=ch01.it06.v1 -->

At Counter A, the **big order finishes later**. That is the price of feeding everyone early.

The mapping is: cook = server, customer = request, first bite = first token, plates per hour = aggregate throughput. The analogy breaks in one place. Here, switching between customers is free and never changes the cook's total speed. A real server's total output can change with how it mixes requests.

#### 2. The same scene as a server trace

This is a **toy server**, simplified on purpose:

- It works in turns of **0.1 s**. Each turn writes **10 tokens** for one request and sends them when the turn ends. That is 100 tokens/sec.
- All 20 requests arrive at time 0: **19 short questions** (S1–S19, 50 output tokens each) and **1 long report** (L, 1,050 output tokens).
- Prompt-reading (prefill) time is ignored, so only the order of work matters.

**System A** takes turns: S1, S2, …, S19, L, then around again, skipping finished requests. **System B** finishes L first, then S1 to S19 one at a time.

Selected trace records (times in seconds):

```json
{"sys":"A","req":"S1",  "out":50,   "arrive":0.0, "first_token":0.1,  "done":8.1}
{"sys":"A","req":"S19", "out":50,   "arrive":0.0, "first_token":1.9,  "done":9.9}
{"sys":"A","req":"L",   "out":1050, "arrive":0.0, "first_token":2.0,  "done":20.0}
{"sys":"B","req":"L",   "out":1050, "arrive":0.0, "first_token":0.1,  "done":10.5}
{"sys":"B","req":"S1",  "out":50,   "arrive":0.0, "first_token":10.6, "done":11.0}
{"sys":"B","req":"S19", "out":50,   "arrive":0.0, "first_token":19.6, "done":20.0}
```

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 220" role="img" aria-label="(svg_diagram) Order of work in System A and System B">  
<title>(svg_diagram) Order of work in System A and System B</title>  
<rect x="0" y="0" width="720" height="220" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="12" fill="`#222222`">  
<rect x="120" y="10" width="14" height="10" fill="`#2b6cb0`" /><text x="140" y="19">19 short requests</text>  
<rect x="270" y="10" width="14" height="10" fill="`#dd6b20`" /><text x="290" y="19">1 long request</text>  
<text x="8" y="70">A: take turns</text>  
<text x="8" y="145">B: long first</text>  
<g fill="`#2b6cb0`"><rect x="120" y="50" width="53.2" height="32" /><rect x="176" y="50" width="53.2" height="32" /><rect x="232" y="50" width="53.2" height="32" /><rect x="288" y="50" width="53.2" height="32" /><rect x="344" y="50" width="53.2" height="32" /><rect x="414" y="125" width="266" height="32" /></g>  
<g fill="`#dd6b20`"><rect x="173.2" y="50" width="2.8" height="32" /><rect x="229.2" y="50" width="2.8" height="32" /><rect x="285.2" y="50" width="2.8" height="32" /><rect x="341.2" y="50" width="2.8" height="32" /><rect x="397.2" y="50" width="2.8" height="32" /><rect x="400" y="50" width="280" height="32" /><rect x="120" y="125" width="294" height="32" /></g>  
<line x1="173.2" y1="32" x2="173.2" y2="92" stroke="`#222222`" stroke-width="2" stroke-dasharray="4 3" />  
<text x="179" y="42">A p95 TTFT = 1.9 s</text>  
<line x1="654.8" y1="105" x2="654.8" y2="167" stroke="`#222222`" stroke-width="2" stroke-dasharray="4 3" />  
<text x="649" y="117" text-anchor="end">B p95 TTFT = 19.1 s</text>  
<line x1="120" y1="180" x2="680" y2="180" stroke="`#222222`" />  
<g text-anchor="middle"><text x="120" y="196">0</text><text x="260" y="196">5</text><text x="400" y="196">10</text><text x="540" y="196">15</text><text x="680" y="196">20</text><text x="400" y="213">seconds</text></g>  
</g>  
</svg>

Both bars end at 20 seconds and contain the same work. Only the **arrangement** differs.

#### 3. Worked example: compute both views

**Step 1: aggregate throughput.** Add every output token, then divide by the real time elapsed.

$$
19 \times 50 + 1050 = 2000 \text{ tokens}, \qquad \frac{2000}{20.0} = 100 \text{ tokens/sec}
$$

*Why this way:* the server's clock ran for 20 seconds once. You do not add up the 20 request durations, because those overlap. A and B both get **100**.

**Step 2: TTFT per request.** Subtract arrival time from first-token time. *Why:* each user's wait starts when *their* request arrives.

- A: 0.1, 0.2, …, 1.9, 2.0 s
- B: 0.1 s (the report), then 10.6, 11.1, …, 19.6 s

**Step 3: p95.** The position is $0.95 \times 20 = 19$. *Why a percentile:* it reports the wait near the slow end, which one server-wide rate cannot.

- A: the 19th value is **1.9 s**
- B: the 19th value is **19.1 s**, about **10× longer**

**Step 4: read what each user lived through.** *Why:* TTFT covers only the start of the wait.

|  | A: short | A: report | B: short | B: report |
| --- | --- | --- | --- | --- |
| TTFT | 0.1–1.9 s | 2.0 s | 10.6–19.6 s | 0.1 s |
| Done at | 8.1–9.9 s | 20.0 s | 11.0–20.0 s | 10.5 s |
| Pause between 10-token sends | 2.0 s | 2.0 s early, then 0.1 s | 0.1 s | 0.1 s |
| TPOT | about 163 ms | about 17 ms | about 8 ms | about 10 ms |

For an A short request, TPOT = (E2E − TTFT) ÷ (tokens − 1) = 8.0 ÷ 49 ≈ 0.163 s. Sending tokens in groups of 10 makes B's short TPOT look slightly under the 10 ms the server spends per token.

**Verdict: who does each system fail?**

- **B fails the 19 short-question users.** They stare at a blank screen for 10.6 to 19.6 seconds.
- **A fails the report user**, who finishes at 20.0 s instead of 10.5 s. It also fails anyone who needs smooth text, because short replies freeze for 2 seconds between sends.

TPOT is itself an average. A's 163 ms suggests a steady drip, but the screen actually shows a burst and then silence.

#### 4. Faded example: a third order

**System D** uses the same toy server and requests. It finishes S1 to S19 one at a time (0.5 s each), then runs L.

> [!question] Fill the blanks
>
> 1. Aggregate throughput = ____ ÷ ____ = ____ tokens/sec
> 2. TTFT of S1 = ____ s, of S19 = ____ s, of L = ____ s
> 3. p95 TTFT = ____ s

> [!check]- Answer & Why
>
> 1. 2,000 ÷ 20.0 = **100**. The work and the window are unchanged.
> 2. S1 = **0.1**. S19 waits for 18 requests of 0.5 s each, then one turn: **9.1**. L waits for 9.5 s, then one turn: **9.6**.
> 3. The 19th smallest value is **9.1**, because only L is larger.
>
> D has no 2-second freezes, yet its p95 TTFT is far worse than A's. Three orders give one throughput and three different experiences.

#### 5. See it as a histogram

In [Latency Histograms: Seeing the Shape of Waiting], you counted waits into buckets. Do that for TTFT:

| TTFT bucket | System A | System B |
| --- | --- | --- |
| up to 1 s | 10 | 1 |
| over 1 to 2 s | 10 | 0 |
| over 2 to 10 s | 0 | 0 |
| over 10 to 15 s | 0 | 9 |
| over 15 to 20 s | 0 | 10 |

B shows **two separated groups**: the report user, who went first, and everyone stuck behind that report. The throughput number has no shape at all.

#### 6. The general rule

$$
\text{aggregate throughput} = \frac{\text{output tokens delivered in the window}}{\text{window length in seconds}}
$$

```mermaid
flowchart LR
    K["Output tokens from all requests"] --> T["Aggregate throughput: one number per window"]
    W["Window length"] --> T
    O["Order of work"] --> S["Each request's first-token time"]
    R["Each request's arrival time"] --> F["TTFT: one number per request"]
    S --> F
    F --> P["Sort all TTFTs and read p95"]
```

**Invariant:** if the token total and window stay fixed, throughput stays fixed, however the first-token times are arranged inside that window.

---

### First-Principles Mechanism & Misconceptions

**Why it happens.** Throughput adds all tokens into one pile and divides once. Adding discards *whose* token it was and *when* it arrived. A user's wait depends on exactly those two facts, and the order of work sets them.

#### Misconception: "Average tokens/sec captures the user's TTFT"

Here "average tokens/sec" means aggregate throughput.

> [!question] Predict  
> **System C** is faster: it writes **150** tokens/sec, 50% more than A. It uses B's order, with the report first. Is its p95 TTFT lower than A's 1.9 s?

> [!check]- Answer & Why  
> **No.** The report takes 1,050 ÷ 150 = 7.0 s. The 19th-smallest TTFT belongs to S18, which also waits for 17 short requests of 50 ÷ 150 ≈ 0.333 s each, then one turn of about 0.067 s:
>
> $$
> 7.0 + 17 \times 0.333 + 0.067 \approx 12.7 \text{ s}
> $$
>
> C produces 50% more per second and has a p95 TTFT about **6.7× worse** than A.

**Refute:** higher throughput did not mean shorter waits.

**Repair:** ask two separate questions and report both answers.

| Question | Read |
| --- | --- |
| How much work does the system finish? | Aggregate throughput |
| How long does a user wait to see something? | TTFT percentiles |
| How fast does the reply then flow? | TPOT percentiles, plus actual pauses if the trace has them |

#### Boundary conditions

- **Throughput and waiting are connected, but one does not give you the other.** Suppose requests keep bringing 120 tokens of work per second to a 100 tokens/sec server. Throughput stays flat at 100, while unfinished work grows by 20 tokens every second. After 60 s, that is 1,200 tokens. A newcomer served in arrival order waits 1,200 ÷ 100 = **12 s** before starting.
- **Check the definition.** Some tools count output tokens only, while others count prompt plus output. This unit counts output only.
- **Another number has a similar name.** Averaging each request's own tokens-per-second gives a different result from dividing the total by the window. Find out which one your dashboard shows.
- **Replicas:** over the same window, throughputs add. p95 values do not add or average, so merge the histogram buckets first.

---

### Contrasting Cases

**Case 1: one request at a time.** X and Y each produce 101 tokens in 10 s, or 10.1 tokens/sec.

- X: TTFT 8 s, then TPOT 20 ms, so 8 + 100 × 0.020 = 10 s
- Y: TTFT 0.5 s, then TPOT 95 ms, so 0.5 + 100 × 0.095 = 10 s

Even with no other users, one rate blends waiting with writing.

|  | Case 1: X vs Y | Case 2: C vs A | Non-example: overnight pile |
| --- | --- | --- | --- |
| Situation | One user each | Faster server, long request first | 1,000,000 tokens of summaries due by morning, server kept busy |
| Throughput says | Identical | C is better | 100 tokens/sec gives 10,000 s |
| Per-request view says | X makes the user wait 16× longer to start | C's p95 TTFT is far worse | No one is watching for a first token |
| Is throughput enough? | No | No | **Yes**, for "will it finish in time?" |

The non-example matters. Throughput is the right tool for a question about **total work**.

---

### Exit Check

Answer from memory, on paper, before opening each block.

> [!question] 1. Mechanism recall  
> In two sentences, why can't aggregate throughput tell you p95 TTFT?

> [!check]- Answer & Why  
> Throughput uses only the total tokens and the window length. p95 TTFT depends on when each individual request received its first token, which changes with the order of work even when both throughput inputs stay fixed.

> [!question] 2. Discrimination  
> System P: 100 tokens/sec, p95 TTFT 0.8 s. System Q: 200 tokens/sec, p95 TTFT 6 s. Which do you pick for (i) a person waiting for the first words, and (ii) 1,000,000 output tokens due overnight, with the server kept busy at its listed rate?

> [!check]- Answer & Why  
> (i) **P**, because that user feels TTFT. (ii) **Q**, which needs 5,000 s against P's 10,000 s. If the deadline were long enough for both, throughput alone would not force the choice.

> [!question] 3. Novel transfer: build the pair yourself  
> A server writes **50 tokens/sec**. Ten requests arrive at time 0, with **3,000 output tokens** in total. Construct two orders of work with the same throughput over 60 s and at least a **10×** gap in p95 TTFT. Choose the request sizes. Say which users each system fails.

> [!check]- Answer & Why  
> One valid solution uses 9 requests of 100 tokens and 1 of 2,100, with 10 tokens per 0.2 s turn.
>
> - **P (take turns, long request last in each round):** first tokens at 0.2, 0.4, …, 2.0 s. The position is 0.95 × 10 = 9.5, rounded up to 10, so p95 = **2.0 s**.
> - **Q (long request first):** the long one runs for 42 s. Each short one then takes 2 s, so the last first token is at 42 + 8 × 2 + 0.2 = **58.2 s**, which is the p95.
> - **Both** deliver 3,000 tokens in 60 s, or **50 tokens/sec**. The p95 gap is about 29×.
> - **Q fails** the nine short-request users, who wait 42 s or more to see anything.
> - **P fails** the long-request user, who finishes at 60 s instead of 42 s. Its short requests also pause about 2 s between sends.
>
> Your numbers may differ. Check that tokens and window match, p95 uses the nearest rank, the ratio is at least 10, and you named who is hurt in **both** systems.

> [!question] 4. Spiral link: histograms across replicas  
> Over one shared window, replica 1 delivers 100 tokens/sec, and all 100 of its requests have TTFT up to 1 s. Replica 2 also delivers 100 tokens/sec, and all 20 of its requests have TTFT from 10 to 20 s. What are the combined throughput and the p95 TTFT bucket? What shape appears?

> [!check]- Answer & Why  
> Throughput is **200 tokens/sec**. The merged histogram holds 120 requests, and the p95 position is 0.95 × 120 = 114. The first 100 are in the fast bucket, so the 114th is in the **10–20 s** bucket. There are **two humps**, which suggests two different populations. Here they match the two replicas, so investigate replica 2.

---

### Retention Anchors

**Primitives**

- Aggregate throughput = output tokens ÷ window seconds: one number for the system.
- TTFT and TPOT: one value per request, summarized by percentiles.

**Causal edges**

- Order of work → who gets a first token when → TTFT shape and p95.
- More work arriving than the server can write → unfinished work grows → TTFT climbs while throughput stays flat.

**Refuted**

- ✗ "Same tokens/sec means the same wait."
- ✗ "More tokens/sec means a shorter wait."

**One habit:** whenever someone quotes tokens/sec, put p95 TTFT beside it and name the user who waits longest.
