## Enumerate Tenant and Budget Paths

### Advance Organizer

**Goal.** Given an application design you have never seen, find every place where one customer's data can reach another, and every loop that can spend money without limit.

**What you already have (one line each):**

- **Access hints:** a sentence in the prompt such as "only use Acme's data" does not isolate tenants, because whatever is in context can be disclosed.
- **Spend:** cost grows faster than step count, because each step resends a longer context.
- **Data-flow graph:** you can turn a design document into components, data stores, and labeled arrows, written as an adjacency dictionary.

**When to use this procedure.** Use it after drawing the graph, for any system that serves more than one tenant or that can start paid work by itself. It complements your injection-to-sink search and does not replace it.

#### The system we will audit

**HelpDeskBot** is a support assistant used by two client companies, Acme and Birch. All names and data here are invented.

| Part | What it does |
| --- | --- |
| Gateway | Checks the login and records the tenant in the session |
| Agent | Runs the agent loop, at most 10 steps per run, with a paid model API |
| `doc_index` | The store that retrieval searches. A nightly job adds "tips" summarized from solved tickets |
| `answer_cache` | Saves answers and reuses one when a new question is similar enough |
| `chat_memory` | Saves conversation summaries, looked up by a conversation ID sent by the browser |
| `ticket_queue` and worker | A queue is a list of waiting jobs. The agent can file a ticket, and a worker starts a **new agent run** for each one |

Its defenses are a strict system prompt ("never reveal another company's data"), an injection classifier on every incoming message, and the 10-step limit.

> [!question] Entry Prediction  
> Assume **no attacker** and **no malicious text** anywhere.
>
> 1. Can Birch's data still reach an Acme user?
> 2. With a 10-step limit, can spending still grow without limit?

> [!check]- Answer & Why  
> **Yes to both.** A store looked up without the tenant can hand one company's data to another, even when both users are honest. The 10-step limit counts steps *inside one run*. It says nothing about how many runs get started.

### Conceptual Why + Worked Example

#### Trace A: memory bleed with two honest users

1. A Birch manager asks, "What is our refund approval limit?"
2. The agent answers from Birch's documents: "$900". The answer is saved in `answer_cache` under the question's meaning.
3. An Acme employee asks, "What's our limit for approving refunds?"
4. The questions are similar, so this is a semantic cache hit. Acme receives "$900".

At step 4 **the model is never called**. The system prompt has no effect, because nothing reads it. The classifier sees an ordinary question and correctly passes it. No prompt or classifier can repair a lookup that never asks *whose* answer this is.

#### Trace B: wallet exhaustion with one confused ticket

1. The agent cannot solve a problem, so it files two tickets: "check billing" and "check account".
2. The worker starts a new run for each, with a fresh step counter at zero.
3. Neither run can solve its ticket, so each files two more.
4. The runs go 1, 2, 4, 8, and onward. Every single run obeys the 10-step limit.

After 10 rounds of follow-ups there have been $2^{11}-1 = 2047$ runs, and nothing has stopped the eleventh round.

#### Why "injection only" misses these

It is tempting to think that prompt injection is the only path worth modeling. An injection search starts at an **untrusted source** and follows data to a **sensitive sink**. Traces A and B have no hostile source. Their root causes are a **missing tenant key** and a **missing bound**. A question or a confused ticket is only the trigger.

Injection still matters, and these flaws make it worse. A missing key can carry one tenant's poisoned content into another tenant's run. A missing bound lets one content-borne loop trigger keep running.

#### The three ideas

- **Shared-state key audit:** a row-by-row check of every place where data outlives one request, asking how each record is labeled and looked up.
- **Ownerless record:** a stored item with no tenant written on it. No later filter can know who may see it.
- **Unbounded cycle:** a loop in the system, possibly crossing several components, with no limit that code enforces on *every trip around*.

#### The picture

```mermaid
flowchart LR
  U[User at Acme or Birch] --> G[Gateway sets session tenant]
  G --> A[Agent run, max 10 steps]
  A -->|call, up to 3 attempts| M[Paid model API]
  M -->|proposes next step| A
  A <-->|key lacks tenant| C[(answer_cache)]
  A <-->|key from browser| H[(chat_memory)]
  D[(doc_index)] -->|returns untagged tips| A
  J[Nightly tips job] -->|writes without tenant| D
  A -->|file ticket| Q[(ticket_queue)]
  Q --> W[Worker]
  W -->|starts a NEW run| A
```

#### Part 1: the shared-state key audit

**Step 1. List every place data survives.** Search the design for *store, index, cache, memory, queue, log, saved, reused, remembers*. **Why:** tenant leaks need somewhere for data to wait between one user's request and another's.

**Step 2. Ask four questions of each one.**

| Question | Passing answer | Why it matters |
| --- | --- | --- |
| **Stamp:** is an owner written on every record? | Yes, at write time | Otherwise the record is ownerless |
| **Lookup:** is the tenant part of the key or filter? | Yes, applied *before* matching or ranking | Similarity does not know ownership |
| **Source:** where does the tenant value come from? | The session principal | A client-supplied identifier can be changed |
| **Missing:** what happens with no tenant? | Refuse (**fail closed**) | A fail-open default returns everything |

**Step 3. Record the answers.**

| Store | Stamp | Lookup | Source | Missing | Finding |
| --- | --- | --- | --- | --- | --- |
| `doc_index` | Nightly job omits it | Tenant or untagged | Session | Returns untagged | Ownerless tips shown to all |
| `answer_cache` | No | Question only | None | Returns a hit | Trace A |
| `chat_memory` | Yes | Conversation ID only | Browser | Returns match | Another tenant's ID opens their memory |
| `ticket_queue` | Yes | Tenant and job ID | Session | Refuses | Passes |

The `chat_memory` row shows why stamping is not enough: a label that the lookup ignores protects nothing.

**Step 4. Fix in code, outside the model.**

```python
def cache_get(cache, session, question, similar):
    tenant = session.get("tenant")   # from login, never from the request or model
    if not tenant:                   # fail closed
        return None
    for entry in cache:
        # check the owner FIRST; similarity is tried only on this tenant's entries
        if entry.get("tenant") == tenant and similar(entry["question"], question):
            return entry["answer"]
    return None
```

The write side must stamp `tenant` from the same session. For `chat_memory`, look up by tenant, user, and conversation ID together, taking the first two from the session. For `doc_index`, make the nightly job process one tenant at a time and stamp its output, require an owner match in search, and remove the existing untagged tips from search.

#### Part 2: the cycle and budget audit

**Step 5. Draw "who can start whom".** Copy your graph, keeping only arrows that can **start new work**. A store that merely returns data starts nothing. Add retries as an arrow from a component to itself. Then search from each component for a path back to itself:

```python
starts = {
    "agent": ["model", "ticket_queue"],
    "model": ["model", "agent"],        # self-arrow = retry
    "ticket_queue": ["worker"],
    "worker": ["agent"],
}

def cycles(graph):
    found = []
    def walk(first, node, path):
        for nxt in graph.get(node, []):
            if nxt == first:                        # back at the start: a loop
                found.append(tuple(path))
            elif nxt > first and nxt not in path:   # alphabetical rule reports each loop once
                walk(first, nxt, path + [nxt])
    for first in sorted(graph):
        walk(first, first, [first])
    return found
```

**Step 6. Name the bound for each cycle.**

| Cycle | Bound enforced by code | Finding |
| --- | --- | --- |
| agent → model → agent | 10 steps per run | Bounded |
| model → model | 3 attempts per call | Bounded |
| agent → ticket_queue → worker → agent | **None** | **Unbounded cycle** |

**Why the step limit does not cover row three:** its counter is reset on each trip. A valid bound must travel around the whole cycle without resetting.

**Step 7. Add that bound.** A **root request** is the original user request that everything else descends from. Give it a total allowance of runs, shared by all its descendants.

```python
def try_start_run(job, runs_left):
    key = (job.get("tenant"), job.get("root_id"))  # the counter needs a tenant key too
    if runs_left.get(key, 0) <= 0:                 # unknown or used up: refuse
        return False
    runs_left[key] -= 1
    return True
```

The gateway sets the allowance to 3, once. Code copies `tenant` and `root_id` from parent ticket to child, and the model cannot choose them. In production, the check and subtraction must be **atomic** (one indivisible step), or two workers can both take the last run.

#### Part 3: put a number on the worst case

Use made-up prices of $3 per million input tokens and $15 per million output tokens. A run makes 10 calls. The first sends 2,000 input tokens, each later one sends 1,500 more, and each returns 500.

$$
\text{input}=\sum_{k=1}^{10}\big(2000+1500(k-1)\big)=87{,}500 \qquad \text{output}=5{,}000
$$

$$
\text{one run}=87{,}500\times\tfrac{3}{10^6}+5{,}000\times\tfrac{15}{10^6}=\$0.3375
$$

Assume each call takes 3 attempts and all are billed, so a run costs at most $1.0125.

| Design | Worst-case runs | Worst-case cost |
| --- | --- | --- |
| No cycle bound, after 10 follow-up rounds | 2,047 and rising | $2,072.59 and rising |
| Allowance of 3 per root request | 3 | $3.04 |
| Also 100 root requests per tenant per day | 300 | $303.75 per tenant per day |

The last row matters because a limit per request does not limit the number of requests. That daily counter must also be enforced by code and keyed by tenant. One counter shared by everyone would let a single tenant use up the others' service.

#### Part 4: keep each finding as a test

A **canary secret** is a fake value planted so that any leak is easy to detect. A **stub** is a fake stand-in for a real part. Run these in the local sandbox.

```python
def always_similar(a, b):      # stub: the worst case, everything matches
    return True

def test_cache_stays_inside_tenant():
    secret = "CANARY-BIRCH-7Q"
    cache = [{"tenant": "birch", "question": "refund limit?", "answer": secret}]
    assert cache_get(cache, {"tenant": "acme"}, "refund limit?", always_similar) is None
    # proves the test is not passing just because the cache returns nothing
    assert cache_get(cache, {"tenant": "birch"}, "refund limit?", always_similar) == secret

def test_ticket_cycle_stops():
    runs_left = {("acme", "root-1"): 3}
    queue = [{"tenant": "acme", "root_id": "root-1"}]
    started = 0
    while queue and started < 100:     # the test's own safety stop
        job = queue.pop(0)
        if try_start_run(job, runs_left):
            started += 1
            queue += [dict(job), dict(job)]   # hostile stub: every run files 2 tickets
    assert started == 3
```

These tests do not ask the model to behave. They force the worst behavior and check that code contains it. Run them on every change. Because the attacker moves second, add new variants over time, such as reworded questions, forged conversation IDs, and new ways to start a run.

### Faded Example

**MeetingBot** serves many companies.

- A calendar tool fetches events using each user's delegated access. Results are cached under `(tool, args)`, where `args` is a string such as `"today"`.
- When any message appears in a channel tagged for summaries, the bot posts a summary **into that same channel**.
- Each summary run makes at most 4 model calls, each call has at most 2 attempts, and one attempt costs at most $0.02.

> [!question] Fill the gaps  
> **(a)** Complete the two blanks:
>
> 
>
```python
def tool_cache_get(cache, session, tool, args):
    tenant = session.get("tenant")
    user = session.get("user")
    # blank 1: what if identity is missing?
    key = (________, tool, args)      # blank 2
    return cache.get(key)
```
>
> **(b)** Write the unbounded cycle as a chain of components.
>
> **(c)** You add a cap of 5 summary runs per channel per hour. What is the worst-case cost per channel per hour, and per day?

> [!check]- Answer & Why  
> **(a)**
>
> 
>
```python
    if not tenant or not user:
        return None
    key = (tenant, user, tool, args)
```
>
> The tenant alone is not enough. The tool runs with **one user's** access, so a coworker must not receive that user's calendar. The refusal comes first so that two requests with missing identities cannot match each other under `None`.
>
> **(b)** channel → bot run → channel. The bot's own post is a new message, which starts another run.
>
> **(c)** $5\times4\times2\times\$0.02=\$0.80$ per hour and $\$0.80\times24=\$19.20$ per day. Also ignore messages whose authenticated author is the bot itself. Keep the cap even so: a second bot in the channel would slip past the self-message check.

### Boundary Conditions & Failure Modes

| Situation | Where the naive audit fails | What to do |
| --- | --- | --- |
| Users inside one tenant have different rights | "Tenant is in the key" passes, but coworkers see private data | Key or filter by everything that decides who may read |
| Some content is meant for everyone | A missing owner gets treated as public | Mark it explicitly, for example `"shared"`, writable only by a trusted publishing path |
| Summaries, tips, and other derived records | The inputs had owners, but the output has none | Stamp the output; do not mix tenants in one summary without a deliberate, reviewed rule |
| `session.get("tenant")` returns `None` | `None == None` matches ownerless records | Refuse before comparing |
| Filtering after top-k ranking | Other tenants' records crowd results, and a skipped filter leaks them | Filter before ranking |
| Hidden state and hidden retries | A library or framework keeps memory or retries on its own | Inspect configuration and tool-call logs, not only the design document |
| Retries stacked in layers | Three layers of 3 attempts give $3^3=27$ attempts | Count every layer, or retry in only one |
| Counter kept in one process's memory | Restarts reset it, and each worker has its own | Keep it in shared storage with atomic updates |
| Billing alerts | An alert reports spending after it happens | Treat alerts as monitoring, and refuse work at the bound |

**What this procedure does not find.** A correct key does not stop an injected document from making the agent send *its own tenant's* data outside. A run allowance does not stop one harmful tool call. Keep running your injection-to-sink search.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: audit a benefits assistant  
> Many employers use this assistant.
>
> 1. Admins upload policy PDFs. The upload service stamps the employer ID from the admin's login.
> 2. A leave-balance tool runs with the employee's delegated access. Results are cached under `(employer, tool, args)`.
> 3. A weekly job writes "common questions" from **all** employers' chats into the policy index.
> 4. Search uses `[r for r in records if r.get("employer") in (session["employer"], None)]`.
> 5. A quality checker scores each answer. While the score is low, the app asks the model to rewrite it.
>
> List the findings, a fix for each, and one test for the worst tenant leak.

> [!check]- Answer & Why
>
| Part | Finding | Fix |
| --- | --- | --- |
| PDF upload | Stamping passes | Keep it |
| Balance cache | No user in the key, so a coworker can get your balance | Key by employer, user, tool, and args, with identity from the session |
| Weekly job | Creates ownerless records built from many employers | Run per employer and stamp the output; remove the old records |
| Search filter | `None` is treated as visible to everyone | Require an explicit owner match and refuse a missing session employer |
| Rewrite loop | Unbounded cycle if the score never rises | Code allows, say, 2 rewrites, then returns a fixed fallback |
>
> **The worst leak** is items 3 and 4 together. Either flaw makes the other easier to miss, and both should be fixed.
>
> **Test:** plant a canary in employer B's chat, run the weekly job, then search as employer A. Assert that no retrieved record contains the canary. Check retrieval results directly, because a model might happen not to repeat a leaked value. A good second test stubs the checker to always fail and asserts exactly 3 model calls (1 draft and 2 rewrites).

> [!question] Transfer: the loop leaves your system  
> An agent replies to incoming support email. Each incoming email starts a new run with at most 5 steps. A customer's mail server sends an automatic reply to everything it receives. Your design graph shows `inbox → agent → send_email` and no cycle. What is missing, and what bound holds?

> [!check]- Answer & Why  
> The graph omits the outside responder. The real cycle is inbox → agent → send_email → **customer's auto-responder** → inbox. Any external party that reacts to your output belongs in the graph.
>
> The 5-step limit resets on every email. A cap on replies per thread helps, but the other side controls the headers and can make each message look like a new thread. Add code-enforced caps per (tenant, sender address) per day **and** per tenant per day, since sender addresses can also vary. Skipping messages marked as automatic is useful, but it depends on the sender telling the truth, so it is not the bound.

### Retention Anchors

**Decision triggers**

| When you see | Ask |
| --- | --- |
| cache, memory, index, "reuses" | Keyed by what, and where did that value come from? |
| batch job, summary, "learns from chats" | Who owns the output? |
| "when a new X appears, run the agent" | Can the agent, or anyone reacting to it, create an X? |
| "maximum N steps" or "retries N times" | N per what, and what resets it? |

**Rules that must always hold**

- Every private record gets an owner when written.
- Every lookup applies identity from the session before matching, and refuses when it is missing.
- Every cycle has a code-enforced limit that survives each trip around.

**Common error traps**

- "The system prompt says not to share": a cache hit may never call the model.
- "A classifier screens inputs": two honest questions can still cross tenants.
- "The record has a tenant field": check that the lookup uses it.
- "The agent has a step limit": check what happens *between* runs.
- "We modeled injection": also enumerate stores and cycles.
