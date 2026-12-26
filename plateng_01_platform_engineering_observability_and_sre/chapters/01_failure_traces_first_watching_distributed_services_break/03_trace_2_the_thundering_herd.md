## Trace 2: The Thundering Herd

### Advance Organizer

This chapter watches distributed services break before building the tools to measure them. In **Trace 1, the retry storm**, a slow service made clients time out and retry, and the retries made it slower: a self-feeding loop.

This trace shows a different danger: a crowd that lands **almost all at once**.

| Trace | Where the extra load comes from | How it arrives |
| --- | --- | --- |
| 1. Retry storm | The same clients asking again | Builds up round after round |
| **2. Thundering herd** | Many clients acting at the same moment | A sudden spike |

The skill to gain is predicting that spike **before** it happens: how big it is, how long the damage lasts, and who else gets hurt.

Some words for the scene that follows:

- A **database** is the service that holds the data. One question sent to it is a **query**.
- A **cache** is a fast store that keeps a copy of an answer, so the database does not have to work it out again.
- **Cache expiry** means the copy is thrown away after a set lifetime, so that it cannot stay out of date forever.

> [!question] Entry Prediction  
> A shop's "today's deals" list is requested **500 times per second**. A cache holds a copy of the list for 10 minutes. Building the list takes the database **0.2 seconds**, and in this scene it works on one query at a time.
>
> Normally the database builds the list about once every 10 minutes. At the moment the copy expires, about how many queries for the list will reach the database?
>
> **A.** 1 **B.** 5 **C.** 100 **D.** It depends only on the 10-minute lifetime
>
> Commit to a letter and a reason before opening the answer.

> [!check]- Answer & Why  
> **C, about 100.** The first request after expiry finds no copy and asks the database. The new copy does not exist until that query finishes, 0.2 s later. Every request arriving in that gap also finds no copy: $500 \times 0.2 = 100$.
>
> **A** assumes the other requests somehow know that someone is already fetching the list. Nothing tells them unless you build it. **B** is how many of these queries the database can *finish* per second, not how many *arrive*. **D** misses that the lifetime sets how often this happens, not how large it is.

### Intuition to Formalism

#### Concrete: a crowd and one cashier

Two more ideas complete the picture.

- **Synchronized clients** are many independent clients that act at the same moment because something shared has lined up their timing. They never agreed to do so.
- A **stampede** (the thundering herd) is the burst of requests that hits a slower component when a cache entry expires or a dead service recovers. An *entry* is one stored answer.

In the picture below, the door opening stands for **expiry or recovery**, the crowd for **synchronized clients**, and the single cashier for the **database**. The second panel shows **staggered groups**: the same people, arriving at different times.

<!-- tapestry-visual:start id=ch01.it03.v1 -->
![Left, a crowd bursts through a shop door all at once and jams in front of one cashier. Right, the same people arrive in spaced small groups and the cashier keeps up.](Attachments/ch01_it03_v1.jpg)
*Same customers, same cashier: the timing of arrival decides whether a crush forms.*
<!-- tapestry-visual:end id=ch01.it03.v1 -->

**Where the analogy breaks:**

- Shoppers want different things. In a cache stampede, all 100 queries ask the **identical** question, so one answer would have served everyone.
- A shopper who gives up leaves the line. A database may keep running a query after the client has stopped waiting for it.
- After a cache expiry, nobody was waiting outside. A steady stream of requests is suddenly redirected from the cache to the database.

#### Concrete: the trace, step by step

The same database also handles **checkout** queries (paying for a basket):

| Fact | Value |
| --- | --- |
| Deals requests | 500 per second, steady |
| Deals query | 0.2 s of database work, so at most 5 per second |
| Checkout queries | 2 per second, 0.01 s of work each |
| Client timeout | 2 s |
| Database model | One query at a time, in arrival order |

Real databases run several queries at once. The one-at-a-time model keeps the arithmetic visible. We also ignore the small amount of time checkout queries add to the line.

**Step 1. Before expiry.** Every deals request finds the copy (a **hit**). *Why it matters:* the database is nearly idle, and nothing looks wrong.

**Step 2. At 0 s the copy expires.** The next request finds nothing (a **miss**) and sends a query.

**Step 3. From 0 s to 0.2 s, the misses pile up.** *Why:* the first answer is not back yet, so each new request also misses. That makes 100 queries.

**Step 4. At 0.2 s the copy is back.** New deals requests are hits again. *But* the other 99 queries are already in line, and the database will run each one.

**Step 5. The line takes until 20 s to clear.** *Why:* $99 \times 0.2 = 19.8$ more seconds of work.

**Step 6. Checkout gets hurt.** A checkout arriving at 1 s stands behind 95 deals queries, which is 19 s of work. Its client gives up after 2 s and shows an error.

#### Representational: what happened, as pictures and numbers

```mermaid
sequenceDiagram
    participant R as Requests
    participant C as Cache
    participant D as Database
    Note over C: Copy expires at 0 s
    R->>C: Request 1 asks
    C-->>R: Miss
    R->>D: Query 1 starts
    R->>C: Requests 2 to 100 ask before 0.2 s
    C-->>R: All miss
    R->>D: 99 identical queries join the line
    D-->>C: First answer stored at 0.2 s
    R->>C: Later requests ask
    C-->>R: Hit
    Note over D: Still running duplicate queries until 20 s
```

| Time after expiry | Copy in cache? | Deals queries unfinished | Wait for a checkout arriving now |
| --- | --- | --- | --- |
| Just before | Yes | 0 | 0.01 s |
| 0.2 s | Yes, refilled | 99 | about 19.8 s, fails |
| 1 s | Yes | 95 | about 19 s, fails |
| 10 s | Yes | 50 | about 10 s, fails |
| 18 s | Yes | 10 | about 2 s, at the limit |
| 20 s | Yes | 0 | 0.01 s |

Notice the odd part: the cache was fixed after **0.2 s**, but checkout stayed broken for about **18 s**.

#### Abstract: the invariant rule

Let $R$ be the request rate for the entry, $W$ the time the copy is missing, and $S$ the number of these queries the database can finish per second. If every miss sends its own query:

$$
N \approx R \times W \qquad\qquad \text{time to clear} \approx \frac{N}{S}
$$

$N$ is the number of queries in the stampede. Here $N = 500 \times 0.2 = 100$, and the time to clear is $100 / 5 = 20$ s.

If $R \times W$ is below 1, usually only one query goes through and there is no herd to speak of.

#### Faded example: you finish it

> [!question] Fill in steps 2 to 5  
> A news site's headline list gets **200 requests per second**. Its query takes **0.5 s**, the cache lifetime is 5 minutes, and the database model is the same as above.
>
> 1. Database finishing rate: $S = 1 / 0.5 = 2$ per second *(done for you)*
> 2. Queries in the stampede: ?
> 3. Time to clear the line: ?
> 4. Wait for an unrelated, very quick query arriving at 10 s: ?
> 5. Average headline queries per second over the 5 minutes: ?

> [!check]- Answer & Why  
> 2. $N = 200 \times 0.5 = 100$, because every request in the 0.5 s gap misses.  
> 3. $100 / 2 = 50$ s, because each duplicate still costs 0.5 s.  
> 4. By 10 s, 20 queries are done and 80 remain, so the wait is about $80 / 2 = 40$ s. The quick query is slow only because of what is **ahead** of it.  
> 5. $100 / 300 \approx 0.33$ per second, well under the capacity of 2. The average looks comfortable while the line is 50 s long.

### First-Principles Mechanism & Misconceptions

#### Why it happens

A stampede needs three things together:

1. **Many clients** wanting service.
2. **A shared moment** that lines them up, such as one expiry, one recovery or one clock time.
3. **A shared component** that cannot serve them all quickly.

The cache had been **hiding** the demand. The 500 requests per second were always there, and expiry exposed the database to them. This is **load amplification**: one missing answer became 100 database queries.

Recovery works the same way. While a service is down, clients collect in a waiting state. When it returns, they can all come back together.

The gap $W$ can also grow. A real database that slows down when crowded takes longer to produce the first answer, so more requests miss, which crowds it further. That is a self-feeding loop again.

#### Misconception: "average traffic fits, so we are safe"

> [!question] Predict  
> In the deals trace, the database received 100 deals queries in a 10-minute period and can finish 5 per second. Is its average load safe? Is the *service* safe?

> [!check]- Answer & Why  
> **The average is safe and the service is not.** The average is $100 / 600 \approx 0.17$ queries per second, 30 times below capacity. Yet checkout failed for about 18 s.
>
> **Refutation:** a database cannot use its idle time from five minutes ago to serve queries arriving now. All 100 came within 0.2 s, an arrival rate of 500 per second against a finishing rate of 5.
>
> **Repair:** compare arrival rate with finishing rate over **short windows**, especially at moments that line clients up. Just as a mean latency can hide a bad tail, an average rate can hide a bad second.

#### Breaking the herd

Each remedy attacks one of the causes.

| Remedy | What it changes | Limit |
| --- | --- | --- |
| Let one request refill the entry while the others wait for its answer | 100 queries become 1 | Waiting requests still need a timeout, and a failed refill must be handled |
| Serve the old copy while one request fetches a new one | Callers need not wait | Only if slightly out-of-date data is acceptable |
| Renew a popular entry before it expires | The gap never opens | Needs extra work to know what is popular |
| Give different entries slightly random lifetimes | They stop expiring together | Does **not** help one popular entry, whose readers still miss together |
| Have each client wait a random extra time before coming back | Recovery arrivals spread out | Some clients return later |
| Bound the database's queue | Excess queries are rejected quickly | Limits the damage, but the herd still arrives |

A herd is a **reliability fault**: legitimate clients doing what they were programmed to do. It can resemble an attack on a traffic graph, but studying attackers belongs to SecEng 05.

### Contrasting Cases

**Case A, expiry:** the deals list above.

**Case B, recovery:** a chat server restarts, and 6,000 phone apps each need to log in again. The server completes 200 logins per second, and each app gives up after 5 s.

| Arrival pattern | Arrival rate | What happens |
| --- | --- | --- |
| All within 1 s | 6,000 per second | Only about 1,000 are answered within 5 s. The other 5,000 time out and retry, so a retry storm starts on top of the herd |
| Spread evenly over 60 s | 100 per second | Below 200 per second, so no lasting line forms |

There is no cache in Case B. The **recovery** is the shared moment.

**Non-example:** traffic climbs smoothly from 100 to 300 requests per second over two hours as people wake up. It might still exceed capacity, but no shared moment lined anyone up. That is ordinary growth, and spreading clients by a few seconds would not remove it.

| Question to ask | Expiry herd | Recovery herd | Ordinary growth |
| --- | --- | --- | --- |
| Sharp jump at the database? | Yes | Yes | No |
| Did user demand itself jump? | No | Not necessarily | It rose gradually |
| What lined clients up? | One copy vanishing | Service returning | Nothing |

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Why can one expiring entry send many queries to the database instead of one? What two quantities set how many?

> [!check]- Answer & Why  
> The new copy does not exist until the first query finishes, and until then every request misses and asks the database itself. The count is about **request rate × time the copy is missing**. Lifetime does not appear: it controls how often the gap opens, while rate and refill time control how many fall into it.

> [!question] 2. Discrimination  
> Name the pattern in each database graph.
>
> - **X:** near zero, a burst of 500 queries within one second, near zero again, repeating about every 10 minutes. User traffic is flat.
> - **Y:** 100, 140, 200, 290, 420 queries per second over successive intervals. New user actions stay flat, while timeouts rise.
> - **Z:** 100 to 300 queries per second over two hours, matching a rise in users.

> [!check]- Answer & Why
>
> - **X is an expiry stampede.** The sharp, regularly spaced burst points to a timer, and the spacing suggests the entry's lifetime. Confirm it by checking that cache misses line up with the bursts, since a scheduled job could draw a similar shape.
> - **Y is a retry storm.** Load climbs although users are not asking for more, and timeouts rise with it, so repeats are the likely source.
> - **Z is ordinary growth.** Database load follows user demand, with no jump.

> [!question] 3. New situation  
> 1,200 smart thermostats each upload a reading at exactly the start of every hour. The server completes 40 uploads per second, and a thermostat gives up after 10 s. Assume they all arrive together. How long is the line, how many first attempts fail, and what would you change?

> [!check]- Answer & Why  
> The line takes $1200 / 40 = 30$ s to clear. About $40 \times 10 = 400$ uploads finish in time, so about **800 fail**, and their retries add load.
>
> The average is only $1200 / 3600 \approx 0.33$ per second. The problem is that the clock synchronizes the clients. Give each thermostat its own random offset: spreading them over 5 minutes gives 4 per second on average. A bigger server would shorten the line but keep the needless burst. No cache is involved, yet the mechanism is the same.

> [!question] 4. Link back to Trace 1 and error budgets  
> In the deals trace, checkouts fail for about 18 s in every 10 minutes, at a steady 2 checkouts per second, with no retries.
>
> (a) With a 99.9% success target, what is the burn rate if this keeps repeating?  
> (b) Suppose clients now retry on timeout. Why do deals retries made after 2 s not restart the herd, while checkout retries add database load?

> [!check]- Answer & Why  
> **(a)** Each 10 minutes has $2 \times 600 = 1200$ checkouts, and $2 \times 18 = 36$ fail. The failure ratio is $36 / 1200 = 3\%$. The allowed ratio is $0.1\%$, so the burn rate is $3 / 0.1 = 30$. A 30-day error budget would be gone in about **1 day**, even though each burst is short.
>
> **(b)** The deals copy was restored at 0.2 s, so a deals retry at 2 s is a cache hit and never reaches the database. Checkout has no cached answer, so every retry is another query in the same line. That is Trace 1's load amplification. If the first refill had *failed*, deals retries would miss too, and the herd could feed itself.

### Retention Anchors

**Primitives**

- **Cache:** a fast store of copied answers.
- **Expiry:** the moment a copy stops being used.
- **Synchronized clients:** independent clients lined up by a shared moment.
- **Stampede:** the burst that follows an expiry or recovery.

**Causal edges**

- Entry expires → requests miss until it is refilled → about $R \times W$ duplicate queries.
- Duplicate queries → a long line → unrelated work times out.
- Service recovers → waiting clients return together → possible retry storm.
- Spread arrivals or share one refill → smaller spike.

**Refuted**

- "Average traffic fits capacity, so the backend is safe." The **backend** (the machinery behind what users see, here the database) must survive the busiest short moment, not just the average one.
