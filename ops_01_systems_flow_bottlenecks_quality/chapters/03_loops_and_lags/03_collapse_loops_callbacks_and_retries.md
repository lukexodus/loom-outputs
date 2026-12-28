## Collapse Loops: Call-Backs and Retries

### Advance Organizer

So far this chapter has shown that loops can amplify a change or push against it, and that delay can make a sensible correction overshoot. This unit looks at a damaging case: **a system that creates its own extra work because it is slow**.

- **From ch01.it02:** recovery time is backlog divided by spare capacity (capacity minus arrival rate), so a nearly full system recovers very slowly.
- **From ch03.it02:** in the slow shower, the effect of an action arrived late, so things looked fine or unchanged for a while.

The problem solved here: *the surge is over, the staff are busy, and the pile keeps growing. Why, and what breaks the pattern?*

> [!question] Entry Prediction  
> A city permit office has one staff member who returns phone messages. She can handle **12 messages per hour**. Normally **10 people per hour** leave a message asking for a call-back.
>
> One hour, a deadline announcement brings **36 people**. After that it is back to 10 per hour. Anyone not called back within about 1 hour **leaves another message**, and the old one stays on the list.
>
> When will the list be empty again?  
> A) In about 2 hours B) In about 12 hours C) Not while these rules hold

> [!check]- Answer & Why  
> **C.** The surge leaves 24 messages. With 2 spare call-backs per hour, you might expect $24 / 2 = 12$ hours (answer B). That would be right if nobody resent. Repeat messages raise the arrival rate above 12 per hour, so there is no spare capacity left. The sections below trace this hour by hour.

### Intuition to Formalism (Concreteness Fading)

#### The concrete office

The rules of this model are deliberately simple:

- Messages are handled first come, first served.
- A person still waiting sends one more message each hour, **at most 2 extra** (3 messages in total).
- Every message takes 5 minutes, even if that person was already helped. She dials, explains who she is, and finds there is nothing left to do. `[Inference]` Real duplicates may cost more or less than a first call.

Two words name what the callers are doing:

- **Timeout and retry:** a *timeout* is how long someone waits before deciding the request has failed. A *retry* is sending the same request again. Here the timeout is 1 hour.
- **Retry amplification:** the number of attempts that arrive for each real piece of work. Here it grows from 1 to 3 once waits are long.

#### The hour-by-hour table

| Hour | New people | Repeat messages | Total messages in | Handled | Messages waiting at end | Handled messages that helped someone |
| --- | --- | --- | --- | --- | --- | --- |
| 1 (surge) | 36 | 0 | 36 | 12 | 24 | 12 |
| 2 | 10 | 24 | 34 | 12 | 46 | 12 |
| 3 | 10 | 22 | 32 | 12 | 66 | 12 |
| 4 | 10 | 20 | 30 | 12 | 84 | about 4 |
| 5 | 10 | 20 | 30 | 12 | 102 | about 4 |

The update rule for each hour is:

$$
\text{waiting at end} = \text{waiting at start} + \text{new} + \text{repeats} - 12
$$

Look at hours 2 and 3. The staff member is still helping 12 people an hour, because she is working through the *original* messages from the surge. The damage is already in the list, behind them. In hour 4 she reaches the duplicates, and help drops from 12 people an hour to about 4.

She is busy 100% of the time throughout. **Busy is not the same as useful.**

#### The loop

```mermaid
flowchart LR
    U["Messages waiting"] -->|"+"| W["Wait for a call-back"]
    W -->|"+ after about 1 hour"| R["Repeat messages sent"]
    R -->|"+"| U
    R -->|"+"| D["Staff time spent on duplicates"]
    D -->|"-"| H["People actually helped per hour"]
    S["Handling rate, 12 per hour"] -->|"-"| U
```

Follow `Messages waiting → Wait → Repeats → Messages waiting`. Every link moves in the same direction (+), so this is a **reinforcing loop**. Its delay is the timeout: the extra load appears about an hour after the slowness does.

**Congestion collapse** is the name for this state: the system stays fully busy, useful throughput falls, and the overload keeps feeding itself.

#### The abstract rule

Let $\lambda$ be the rate of new people, $C$ the service capacity, and $a$ the attempts per person once waits exceed the timeout. A collapse can lock in when:

$$
\lambda < C < \lambda \times a
$$

In the office, $10 < 12 < 30$. The same office with the same callers has two very different conditions:

| Condition | Attempts per person | Load-to-capacity ratio | What happens |
| --- | --- | --- | --- |
| Waits under 1 hour | 1 | $10/12 = 0.83$ | Pile drains, stays healthy |
| Waits well over 1 hour | 3 | $30/12 = 2.5$ | Pile grows by 18 per hour, stays collapsed |

**Where is the tipping point?** A new message waits about (messages ahead) ÷ (handling rate). This is the Little's Law relationship applied to a first-come, first-served list. The wait passes 1 hour when the pile passes:

$$
C \times \text{timeout} = 12 \times 1 = 12 \text{ messages}
$$

The surge left 24, well past the line.

**Useful throughput in collapse**, if every copy gets worked, is about $C / a = 12 / 3 = 4$ people per hour.

### First-Principles Mechanism & Misconceptions

#### Why it happens

Three ingredients must be present together:

1. **People give up waiting and resend.**
2. **The abandoned copy still uses capacity.** This is what turns extra messages into wasted work.
3. **The amplified arrival rate exceeds capacity.**

Remove any one and the trap cannot sustain itself. For example, suppose each repeat is instantly merged into the first message, which keeps its place in line. The list then holds only real people, and the 24 left by the surge drain at 2 per hour. Recovery takes 12 hours: slow, but it ends.

`[Confirmed]` This also happens in computer networks. In October 1986, useful data rate on one short early-Internet path fell from 32 kilobits per second to 40 bits per second, and unnecessary resending was one of the causes (Van Jacobson, *Congestion Avoidance and Control*, 1988).

#### Misconception 1: "A collapse ends by itself once the surge passes"

> [!question] Predict  
> It is hour 5. The surge ended four hours ago and new callers are at the normal 10 per hour. What is the arrival rate the staff member actually faces?

> [!check]- Answer & Why  
> **30 messages per hour:** 10 new and 20 repeats. The surge only *started* the collapse. The repeats now keep it going.

**Refute:** in the table, demand from new people returns to normal in hour 2, yet the pile grows from 24 to 102.

**Repair:** ask "what is arriving *now*, including repeats?", not only "what caused this?" Removing the trigger does not remove the loop.

In real life some people eventually stop trying, or the office closes overnight. That can end the episode, but those people were not served. It is a failure that shrinks the list, not a recovery.

#### Misconception 2: "Accepting every request is always best for customers"

An **admission limit** is a cap on how many items may wait. Anyone beyond it is turned away immediately. Here, a recording says: *"The call-back list is full. Please call after 2 p.m."*

> [!question] Predict  
> Cap the list at 12 waiting messages. During hours 1 to 5, will the office help more people or fewer than it does with no cap?

> [!check]- Answer & Why  
> **More: 60 compared with about 44.** Some people are turned away, but everyone accepted is called within about an hour, so nobody on the list resends. All 12 handled messages each hour are useful.

| Hour | New people | Turned away | Handled | Waiting at end (cap) | Waiting at end (no cap) |
| --- | --- | --- | --- | --- | --- |
| 1 | 36 | 12 | 12 | 12 | 24 |
| 2 | 10 | 0 | 12 | 10 | 46 |
| 3 | 10 | 0 | 12 | 8 | 66 |
| 4 | 10 | 0 | 12 | 6 | 84 |
| 5 | 10 | 0 | 12 | 4 | 102 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 320" width="100%" role="img" aria-label="Messages waiting over five hours, with and without an admission limit" font-family="sans-serif" font-size="12" fill="currentColor">  
 <title>Messages waiting with and without a cap (svg_diagram)</title>  
 <text x="60" y="18" font-size="13">Messages waiting (svg_diagram)</text>  
 <g stroke="currentColor" stroke-width="1" fill="none">  
 <path d="M60 35 V260 H525" />  
 </g>  
 <g text-anchor="end">  
 <text x="52" y="264">0</text>  
 <text x="52" y="209">30</text>  
 <text x="52" y="154">60</text>  
 <text x="52" y="99">90</text>  
 <text x="52" y="44">120</text>  
 </g>  
 <g text-anchor="middle">  
 <text x="60" y="278">0</text>  
 <text x="152" y="278">1</text>  
 <text x="244" y="278">2</text>  
 <text x="336" y="278">3</text>  
 <text x="428" y="278">4</text>  
 <text x="520" y="278">5</text>  
 <text x="290" y="298">End of hour</text>  
 </g>  
 <path d="M60 238 H525" stroke="`#888888`" stroke-width="1" stroke-dasharray="3 4" fill="none" />  
 <text x="515" y="232" text-anchor="end">tipping level: 12</text>  
 <polyline points="60,260 152,216 244,175.7 336,139 428,106 520,73" fill="none" stroke="`#d9534f`" stroke-width="3" />  
 <polyline points="60,260 152,238 244,241.7 336,245.3 428,249 520,252.7" fill="none" stroke="`#2e86de`" stroke-width="3" stroke-dasharray="8 4" />  
 <text x="420" y="80" text-anchor="end">No cap (solid)</text>  
 <text x="300" y="257" text-anchor="middle">Cap of 12 (dashed)</text>  
</svg>

**Refute:** accepting a request is not the same as serving it. With no cap, the office accepts everyone and then spends most of its time on duplicates. This also shows that a longer waiting list is not automatically safer.

**Repair:** accept only what can be served before people give up. A starting size is:

$$
\text{cap} \approx C \times \text{timeout}
$$

#### Boundary conditions for the cap

- **Rejection must be nearly free.** A recording costs the staff member no time. If she had to answer and refuse each call herself, rejections would use up the constraint.
- **Not too large.** A cap of 100 would let waits pass 8 hours before it ever acted.
- **Not too small.** A cap of 0 or 1 can leave her idle between calls, and idle capacity cannot be saved. Keep a small constraint buffer.
- **Allow for variability.** `[Inference]` Because call lengths and arrivals vary, a cap somewhat below $C \times \text{timeout}$ is often safer.
- **An existing collapse needs cleanup too.** Capping a list of 102 does not remove its duplicates. Merge them, and keep merging new repeats.

Other ways to weaken the loop are to allow fewer retries, lengthen the gap before retrying, or tell people when to expect the call. In Theory of Constraints terms, stop wasting the constraint (*exploit* it) before paying for another staff member (*elevate* it). A second person would give 24 per hour, which is still below 30.

### Contrasting Cases

**Case A: permit call-backs.** 10 new per hour, capacity 12, three attempts when slow, old copies still worked.

**Case B: online payment portal.** 80 new requests per second, capacity 100. The app times out after 2 seconds and retries twice. The server finishes abandoned requests anyway.

**Case C: quiet office (non-example).** Same rules as A, but only 3 new people per hour.

**Case D: walk-in queue (non-example).** People who tire of waiting walk out, taking their place in line with them. Some return later and join at the back.

|  | A | B | C | D |
| --- | --- | --- | --- | --- |
| Do people try again? | Yes | Yes | Yes | Some |
| Do abandoned attempts still cost work? | Yes | Yes | Yes | No |
| Rule $\lambda < C < \lambda \times a$ | $10 < 12 < 30$ | $80 < 100 < 240$ | $3 < 12$, but $9 < 12$ | No leftover copies |
| Can a surge lock it into collapse? | **Yes** | **Yes** | **No** | **No** |

Case C matters: **retries alone do not make a collapse.** Its amplified load of 9 per hour is still below capacity, so a surge drains. Case D can have a long, unpleasant line, but leaving *removes* work instead of adding it.

#### Worked example, then your turn: diagnosing a server

A server handles **50 requests per second**. New requests arrive at **30 per second**. The app waits **4 seconds**, then resends once. Abandoned requests are still processed. After a brief stall, the server is at 100% but users see mostly errors.

**Step 1 (worked).** Check whether a trap is possible. Attempts per request are $a = 2$. Then $30 < 50 < 60$, so yes. *Why this step first:* it separates a surge that will drain from one that can sustain itself.

> [!question] Faded steps 2 to 4  
> 2. At what queue length does it tip?  
> 3. What is the useful throughput once collapsed?  
> 4. What admission limit would you start with, and what must be true of a rejection?

> [!check]- Answer & Why  
> 2. **200 requests** ($50 \times 4$). Beyond this, a new request waits longer than the timeout.  
> 3. **About 25 per second** ($50 / 2$), because half the processing goes to abandoned copies.  
> 4. **At most 200, preferably somewhat lower** to allow for variability. Rejection must cost the server very little, and the app must not resend immediately on being rejected.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how staff can be 100% busy while the number of people helped falls.

> [!check]- Answer & Why  
> Waits exceed the timeout, so people resend. The old copies stay and still take capacity. A growing share of busy time goes to duplicates, so utilization stays at 100% while useful throughput falls. The extra messages lengthen waits, which causes more resending.

> [!question] 2. Discrimination  
> Which of these is a congestion collapse?  
> a) A bank has a long line at noon that clears by 2 p.m.  
> b) A records system is slow, so clerks press *Search* again. Each press starts a new search while the old one keeps running, and searches now rarely finish while anyone is still watching.  
> c) A printer is busy all afternoon and finishes every job once.

> [!check]- Answer & Why  
> **b.** Abandoned work still uses capacity, and slowness creates more of it. **a** is a temporary backlog that drains. **c** is high utilization doing useful work, which recovers slowly from surges but does not manufacture its own load.

> [!question] 3. Novel transfer  
> An office printer prints **6 jobs per minute**. Staff send **4 per minute**. If nothing appears within **3 minutes**, they send the job once more, and every copy prints. A jam stops the printer for 6 minutes. The incident report says: *"Root cause: impatient staff."*
>
> Predict what happens after the jam is cleared, give the highest-leverage fix, and respond to the report.

> [!check]- Answer & Why  
> **Prediction:** it does not recover. $4 < 6 < 8$, and the tipping level is $6 \times 3 = 18$ jobs. The jam leaves at least 24 jobs waiting, so resending continues and the pile grows by about 2 per minute, with only about 3 useful jobs per minute.
>
> **Fix:** make the queue reject or merge duplicate jobs *as a standing rule*, and cap or display the queue. With duplicates blocked, 24 jobs drain at $6 - 4 = 2$ per minute, in about 12 minutes. A one-time purge of duplicates is not enough: 24 jobs still means a 4-minute wait, so people would resend.
>
> **The report:** resending is a predictable response to a system that gives no status. The chain should continue: why did they resend? Nothing showed the job was queued. Why did that cause damage? The queue accepted copies without limit. Those are things the office can change.

> [!question] 4. Spiral link  
> Use the ch01.it02 recovery-time idea on the permit office, starting from: (i) 24 waiting with repeats merged, (ii) 12 waiting under the cap, (iii) 24 waiting with repeats not merged.

> [!check]- Answer & Why  
> (i) $24 / (12 - 10) = 12$ hours.  
> (ii) $12 / 2 = 6$ hours.  
> (iii) **No recovery time.** Spare capacity is negative once repeats arrive ($12 - 30 = -18$), so the pile grows. In the ch01.it01 coffee counter terms, arrivals exceed capacity, except that here the system is producing many of those arrivals itself.

### Retention Anchors

**Primitives**

- **Timeout and retry:** give up waiting, send again.
- **Retry amplification:** attempts per real piece of work ($a$).
- **Congestion collapse:** fully busy, little useful output, self-feeding.
- **Admission limit:** a cap on waiting work, with cheap and immediate rejection beyond it.

**Causal edges**

- More waiting → longer wait → (after the timeout) more repeats → more waiting.
- More repeats that still get worked → less useful throughput.
- Trap condition: $\lambda < C < \lambda \times a$.
- Tipping level and starting cap: about $C \times$ timeout.

**Refuted**

- "It will clear once the surge passes." The repeats can outlast the surge.
- "Accept everything for the customer's sake." Accepting more than you can serve in time can mean serving fewer.
- "Fully busy means productive." Check what the busy time is producing.
