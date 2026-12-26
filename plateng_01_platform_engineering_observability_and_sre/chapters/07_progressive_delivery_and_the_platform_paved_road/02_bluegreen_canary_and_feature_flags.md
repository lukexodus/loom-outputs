## Blue-Green, Canary and Feature Flags

### Advance Organizer

A new version of a service can be broken even when its tests and health checks pass. This unit is about controlling **who meets the new behaviour, and how quickly you can take it away again**.

Two earlier ideas carry into this one:

- **Rolling updates (ch07.it01):** you replace instances a few at a time, using readiness gating and connection draining, so old and new versions run side by side.
- **The bad canary (ch01.it05):** one new instance was failing while the combined numbers hid much of the damage.

For each of three strategies you will predict three things:

1. **Blast radius:** how much of your traffic a bad change can reach.
2. **Spare capacity:** how many extra instances you need.
3. **Rollback speed:** how long it takes to get users back to the old behaviour.

> [!question] Entry Prediction  
> A checkout service handles 900 requests per second. A new version fails 1 in 5 of them. The team builds a complete second set of instances running the new version and moves all traffic to it at once. They notice the problem after 5 minutes, and moving traffic back takes 10 seconds.
>
> 1. Roughly how many requests fail?
> 2. After traffic moves back, is everything as it was before?

> [!check]- Answer & Why
>
> 1. About **55,800**. Every request went to the new version, so 900 × 0.2 = 180 failed each second, for 310 seconds.
> 2. **Not necessarily.** Moving traffic changes where *future* requests go. Anything the new version already saved, charged or sent is still saved, charged or sent.
>
> If you expected the second set of instances to shield most users, hold on to that thought. It is the first misconception tested below.

---

### Intuition to Formalism

#### Concrete: a failure trace

A **router** (often called a load balancer) is the component that receives each request and picks an instance to handle it. The old version is v41 and the new one is v42.

```text
13:58:00  v42 set started: 10 new instances beside 10 running v41
14:00:00  all v42 instances pass readiness; they serve 0 user requests
14:00:05  router switches: v42 gets 900 req/s, v41 gets 0
14:00:05  about 180 checkouts per second start failing
14:05:05  alert has fired; the responding engineer decides to go back
14:05:15  router switches back: v41 gets 900 req/s
```

The readiness checks passed because they ask whether an instance can accept traffic. They do not prove that checkout works correctly.

This is a **blue-green traffic switch**. "Blue" is the complete set serving users now, and "green" is a complete second set running the new version. Releasing means making one routing change that moves **all** traffic from blue to green. Going back means reversing that change, which works quickly only while blue is still running.

#### Two other ways to limit exposure

A **canary traffic share** is the fraction of traffic the router sends to the new version. With a 5% share, 45 of the 900 requests each second go to v42 and 855 stay on v41.

A **feature flag** is a value the running code reads to decide which path to take, and which you can change without building new software. It separates two events:

- **Deploy:** the new code is running on your instances.
- **Release:** users actually get the new behaviour.

All instances can run v42 with the new path switched off. That is a deploy with no release.

<!-- tapestry-visual:start id=ch07.it02.v1 -->
![Three road panels. The first has two full-size bridges and one switch moving all cars to the new one. The second has a wide old road with many cars and a narrow new lane with a few. The third has one road with a new exit built but closed by a barrier.](Attachments/ch07_it02_v1.jpg)
*Blue-green duplicates the whole crossing and moves everyone; a canary adds a narrow lane for a few; a flag builds the exit and keeps it closed until opened.*
<!-- tapestry-visual:end id=ch07.it02.v1 -->

**How the picture maps:** cars are requests, a bridge or lane is a set of instances, and the closed exit is a code path that is deployed but not released.

**Where it breaks:** a car crosses once and leaves nothing behind. One user sends many requests, which may take different lanes, and a request can permanently change stored data.

#### Representational: what each strategy changes

| Strategy | Who chooses old or new | Share exposed at release | Extra instances (this service) | How you go back |
| --- | --- | --- | --- | --- |
| Blue-green | Router | 100% | 10 (a matching set) | Switch traffic back |
| 5% canary | Router | 5% of requests | 1 | Set share to 0% |
| Flag at 5% of users | Code inside each instance | 5% of users | 0 for a second copy | Set flag to 0% |

Each instance here can safely serve 120 requests per second. The canary's 45 requests per second therefore fit on one instance.

#### Abstract: the invariant

If traffic and the failure ratio stay steady, then:

$$
F = r \times s \times e \times (t_{\text{detect}} + t_{\text{undo}})
$$

| Symbol | Meaning |
| --- | --- |
| $F$ | failed requests |
| $r$ | request rate |
| $s$ | share of traffic that reaches the new behaviour |
| $e$ | failure ratio of the new behaviour |
| $t_{\text{detect}}$ | time to notice and decide |
| $t_{\text{undo}}$ | time for going back to take effect |

The strategy mainly controls $s$ and $t_{\text{undo}}$. It does not make the new code any less broken ($e$), and it does not notice the problem for you ($t_{\text{detect}}$).

With the same detection time, the 5% canary in the trace gives $900 \times 0.05 \times 0.2 \times 310 = 2{,}790$ failures instead of 55,800.

---

### First-Principles Mechanism & Misconceptions

#### Why going back can be fast

A rolling update changes *what is running*. Undoing it means replacing instances again. At 60 seconds each, one at a time, 10 instances take about 10 minutes.

Blue-green, canary and flags keep the old behaviour **already running or already loaded**. Undoing only changes a choice: the router's or the code's. That takes as long as the new choice needs to take effect. A flag that instances re-read every 30 seconds can take up to about 30 seconds.

A flag check looks like this:

```python
def checkout(request):
    # stable_bucket gives each user a fixed number from 0 to 99
    if stable_bucket(request.user_id) < flag_percent("new_discount"):
        return checkout_new_discount(request)
    return checkout_old(request)
```

`stable_bucket` must give the same answer for the same user on every instance, so that a user does not flip between old and new. (Python's built-in `hash()` varies between processes for text, so it would not do.)

```mermaid
flowchart LR
    R["Router"] --> I["Instance running v42<br/>both code paths loaded"]
    I --> Q{"User's bucket below<br/>the flag percent?"}
    Q -- "yes" --> N["New discount path"]
    Q -- "no" --> O["Old discount path"]
    F["Flag value<br/>changed without a new build"] -.-> Q
```

A flag protects only what sits behind it. If v42 also contains a memory leak outside the `if`, turning the flag off leaves the leak running.

#### Misconception 1: "Blue-green limits how many users a bad release reaches"

> [!question] Predict  
> Green has passed every readiness check. You switch. What share of users can now hit a bug that appears only with real customer carts?

> [!check]- Answer & Why  
> **All users who send an affected request.** *Refute:* the second set of instances is spare capacity and a way back. It is not a filter on traffic. Before the switch, green serves no users; after it, green serves all of them.
>
> *Repair:* blue-green shortens **how long** a bad release is exposed, through a small $t_{\text{undo}}$. It does not reduce **how widely**, because $s = 1$. A canary or a flag reduces $s$.

A second boundary applies to the switch itself. Green can start with empty caches and then receive full load in one step, which risks a stampede on the database. Readiness checks alone do not guarantee warm caches.

#### Misconception 2: "Rollback is instant for any change, including data changes"

> [!question] Predict  
> Blue and green share one database. Green saves orders with the wrong discount for 5 minutes. You switch back in 10 seconds. What happens to those orders?

> [!check]- Answer & Why  
> **They stay wrong.** *Refute:* the switch changes routing, and routing does not rewrite stored rows. The same applies to emails already sent and cards already charged.
>
> *Repair:* treat "stop doing more damage" and "repair the damage done" as two separate jobs. Only the first is as fast as a switch. If v42 changes the table schema or the meaning of a column, v41 may not even work when traffic returns. This is why changes to data follow the expand, backfill, contract order.

```mermaid
sequenceDiagram
    participant R as Router
    participant B as Blue v41
    participant G as Green v42
    participant D as Shared database
    R->>G: All traffic after the switch
    G->>D: Save orders with wrong discount
    Note over R,G: Engineer switches back
    R->>B: All traffic again
    B->>D: Save new orders correctly
    Note over D: Earlier wrong rows remain
```

#### Boundary: share of requests is not share of users

If the router chooses at random for **each request**, a user who sends 10 requests through a 5% canary has a $1 - 0.95^{10} \approx 40\%$ chance of hitting the new version at least once. Pinning each user to one side keeps the exposed group small and stable.

Also, a share is something you **configure**. If you add 1 new instance to 10 old ones and the router spreads requests evenly, the canary receives 1/11, about 9%, not 5%.

---

### Worked Example: same bug, two strategies

An image-resizing service receives 400 requests per second on 8 instances, each safe up to 70 per second. A new version fails 10% of requests. Compare blue-green with a 10% canary.

| Step | Blue-green | 10% canary | Why |
| --- | --- | --- | --- |
| 1. Exposed share $s$ | 1.0 | 0.1 | The switch moves everything; the canary moves only its share. |
| 2. Extra instances | 8 | 1 | Green matches blue to keep the same headroom. The canary needs 40 req/s, which fits on one. |
| 3. Time to notice (assumed) | 120 s | 360 s | Overall errors are about 10% versus about 1%, so the smaller signal takes longer to stand out. |
| 4. Time to go back | 10 s | 10 s | Both are routing changes. |
| 5. Failed requests | 400 × 1 × 0.1 × 130 = **5,200** | 400 × 0.1 × 0.1 × 370 = **1,480** | Apply the invariant. |

The canary still causes fewer failures, although noticing took three times as long. Its advantage is smaller than the tenfold difference in $s$ suggests.

**Final check, always:** did the bad version save anything? If it stored corrupted images, those remain after either undo and must be regenerated.

### Faded Example: your turn

> [!question] Complete steps 2 to 4  
> A ticketing service receives 200 requests per second. A new seat-hold path is deployed behind a flag and released to 2% of users, who produce 2% of requests. Half of the new-path requests **save a seat hold and then return an error**. Noticing takes 4 minutes. The flag change takes 30 seconds to reach all instances.
>
> 1. *(Done for you)* Exposed share: $s = 0.02$.
> 2. How many requests fail?
> 3. How many extra instances does a second copy of the service need?
> 4. What is still wrong after the flag is off?

> [!check]- Answer & Why  
> 2. $200 \times 0.02 \times 0.5 \times (240 + 30) = 540$. The 30 seconds count because users keep failing until instances see the new value.  
> 3. **None.** The old and new paths are in the same running instances. If the new path used much more memory or CPU, those instances would still have to absorb it.  
> 4. About **540 seat holds** remain saved, one per failed request. Turning the flag off stops new ones; releasing the existing ones is separate repair work.

---

### Contrasting Cases

**Case A: a wrong tax calculation inside the new path.**

- Behind a flag, turning it off stops the wrong calculation without replacing any instance.
- With a canary, setting the share to 0% also stops it.
- With blue-green, switching back stops it, after all traffic has been exposed.
- In all three, invoices already created stay wrong.

**Case B: a memory leak from an upgraded library that every request uses.**

- With a canary, only the new instances leak and may enter a crash-restart loop. Setting the share to 0% removes users from them.
- With blue-green, all of green leaks while serving everyone. The leak may take a long time to show, so blue may already have been shut down, and with it the fast way back.
- With a flag around some other feature, turning it off does **nothing**, because the leak is not behind the flag.

**Non-examples**

| Looks like | But is not, because |
| --- | --- |
| A new instance that receives only health probes, called a "canary" | No user traffic reaches it, so it tells you nothing about real requests. |
| `NEW_CHECKOUT = False` written in the code and changed only by a new build | Releasing still requires a deploy, so the two are not separated. |
| Two full sets, with traffic moved over a little at a time, called a plain "switch" | The exposure is controlled by a canary share. Only the capacity cost resembles blue-green. |

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why can blue-green usually go back in seconds when a rolling update takes minutes? What must be true for this to work?

> [!check]- Answer & Why  
> The old version is **still running**, so going back is only a routing change. A rolling undo must start instances and replace them in turn. For the fast switch to work, blue must still be running with enough capacity for full load, and must still be able to work with the shared data.

> [!question] 2. Discrimination  
> Name the strategy in each, or say "none".
>
> a. All instances run the new build, and only support staff see the new screen.  
> b. The router sends 2% of requests to instances running the new build.  
> c. A second full set is started, then all traffic moves in one change.  
> d. A new build replaces all instances in place, three at a time.

> [!check]- Answer & Why  
> a. **Feature flag:** the code chooses who gets the behaviour.  
> b. **Canary:** the router limits the share.  
> c. **Blue-green:** two complete sets and one switch.  
> d. **None of the three; it is a rolling update.** Old and new run together, but exposure grows as instances are replaced, not by a share you set independently.

> [!question] 3. Novel transfer  
> A fare-estimate service gets a new version on a 5% canary. The new version is very slow. Callers time out and retry, the retries pile onto a shared database, and soon old-version requests fail too. You set the canary to 0%, but errors stay high. Explain why, and name what you would do next.

> [!check]- Answer & Why  
> The canary was the **trigger**, and removing it does not necessarily end the **sustaining loop**. Timeouts cause retries, retries add load, and load causes more timeouts, so the system can stay in a stable bad state.
>
> Next, break the loop: limit retries with a retry budget, or shed load until the database recovers. Then confirm from telemetry that offered load has fallen and completed throughput has returned.
>
> Note also that a 5% share limits **direct** exposure only. Shared dependencies can spread harm to everyone, so the invariant above undercounts in this case.

> [!question] 4. Spiral link to the bad canary (ch01.it05)  
> A canary takes 1% of requests and fails 40% of them. The old version fails 0.1%. What is the overall error ratio, and why can this mislead you?

> [!check]- Answer & Why  
> $0.01 \times 40\% + 0.99 \times 0.1\% = 0.4\% + 0.099\% \approx 0.5\%$.
>
> The overall figure looks mild, although users on the canary fail **4 times in 10**. The aggregate hides a failing subset. A small share reduces total damage and also dilutes the evidence. Grouping request events by build ID shows the failing group. The next unit takes up how to judge what a canary tells you.

---

### Retention Anchors

**Primitives**

- **Blue-green traffic switch:** two full sets, with one change moving all traffic.
- **Canary traffic share:** the configured fraction that meets the new version.
- **Deploy versus release:** a flag lets code run before users get its behaviour.

**Causal edges**

- Larger exposed share → more failed requests per second.
- Smaller share → less damage, but a fainter signal in combined numbers.
- Old behaviour kept running or loaded → fast undo of routing or choice.
- Full second set → full extra capacity.
- Data already written → survives every traffic switch and flag flip.

**Refuted**

- ✗ "Blue-green limits how many users a bad release reaches." It moves everyone and limits duration if you act.
- ✗ "Rollback is instant for any change." Routing and flags can change fast; stored data and side effects need separate repair.
