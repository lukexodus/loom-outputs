## Two Generals: A Goal No Protocol Reaches

*Chapter 1 · Unit 18 of 67*

### Advance Organizer

| Earlier | **This unit** | Later |
| --- | --- | --- |
| Silence does not tell you why it is silent | Two parties must act together over a link that loses messages | Designs that promise less, and say exactly what they promise |

This unit answers one design question: **can two machines become certain that they will both do something, using a network that may lose messages?**

Three refreshers:

- **Arguing That It Can Never Happen:** to rule something out, assume it can happen (or that a solution exists) and follow the steps until something contradicts itself.
- **Slow or Dead?:** when a reply does not arrive before a timeout, the sender cannot tell which message or machine failed.
- **Safety and Liveness:** safety says something bad never happens, and liveness says something good eventually happens.

A **protocol** is the fixed set of rules each side follows: what to send, when to send it, and what to decide. An **acknowledgement** ("ack") is a message that means "I received yours."

> [!question] Entry Prediction  
> Two generals, A and B, camp on opposite hills. They win only if both attack at dawn. Messengers may be captured on the way. A sends "attack at dawn", B replies "got it", A replies to the reply, and so on.
>
> How many delivered messages make **both** generals certain? (a) 2, (b) 3, (c) a large number, (d) no number works.
>
> Write down your choice and one sentence of reasoning.

> [!check]- Answer & Why  
> **(d).** Whoever sends the latest message cannot know whether it arrived. Adding a message only hands that doubt to someone else. The rest of this unit turns this hunch into a proof, so check whether your sentence would survive a skeptic.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: The concrete story

Follow the messages one at a time, assuming each one so far has arrived.

| # | Message | What the arrival tells the receiver | What the sender does not yet know |
| --- | --- | --- | --- |
| 1 | A → B: "Attack at dawn" | B knows the plan | A: did B get the plan? |
| 2 | B → A: "Got it" | A knows B has the plan | B: does A know I have it? |
| 3 | A → B: "Got your reply" | B knows A got the reply | A: does B know I got it? |
| n | reply to message n−1 | Message n−1 got through | Did message n get through? |

The last row is the first new idea, **uncertainty about the last message**: after sending, you cannot tell "it arrived" apart from "it was lost" unless something later comes back.

For a software version, replace the generals with two servers that must both switch to a new configuration, or neither.

#### Stage 2: Two runs that look the same

A **run** is one complete history of what happened. Compare two runs that differ only in the fate of message 3.

```mermaid
sequenceDiagram
    participant A as General A
    participant B as General B
    A->>B: 1. Attack at dawn
    B->>A: 2. Got it
    alt Run X
        A->>B: 3. Got your reply
    else Run Y
        A--xB: 3. Got your reply (lost)
    end
    Note over A: A sends and receives the same things in X and Y
    Note over B: B can tell X from Y
```

A's experience is identical in X and Y. These are **indistinguishable executions** for A, so a rule that only looks at what A has seen must make A do the same thing in both.

#### Stage 3: The abstract rule

State exactly what we are asking for. Each side follows a deterministic protocol (same observations, same action).

| Demand | Meaning | Kind |
| --- | --- | --- |
| **Agreement** | It never happens that one attacks and the other does not | Safety |
| **Decision** | Each general eventually decides: attack or retreat | Liveness (safety if there is a fixed deadline) |
| **Usefulness** | In some run both attack, and if zero messages arrive, nobody attacks | Blocks cheats such as "always retreat" |
| **Hostile link** | Any message, or every message, may be lost | Assumption about faults |

> **Rule:** no deterministic protocol satisfies all four.

### First-Principles Mechanism & Misconceptions

#### Why it happens

A general learns about the other side only through messages that arrive. Sending a message teaches the sender nothing. So the sender of the last delivered message behaves the same whether that message arrives or not.

The second new idea is an **impossibility argument**: a proof that *no* protocol can meet the goal. This is stronger than saying every protocol we tried has failed.

#### Worked Example: the proof

| Step | Claim | Why the step is allowed |
| --- | --- | --- |
| 1 | Suppose protocol P meets all four demands | We aim to reach a contradiction |
| 2 | Take a run where both attack. Say k messages arrived before both had decided | Usefulness gives such a run. Decisions take finite time, so k is finite |
| 3 | Let m be the last of those k to arrive. Make a new run where m, and everything after it, is lost | The hostile link may lose anything |
| 4 | The sender of m still attacks | It received nothing after m arrived, so it sees no difference before deciding |
| 5 | The receiver of m also attacks | Agreement forces it. We never need to inspect its reasoning |
| 6 | There is now a run with k−1 delivered messages where both attack. Repeat steps 3 to 5 | Induction: each step removes one delivery |
| 7 | We reach zero delivered messages with both attacking | This contradicts usefulness, so P cannot exist ∎ |

#### Faded Example: break three "fixes"

Messages: 1 (A→B), 2 (B→A), 3 (A→B). Each is sent only if the one before it arrived.

**Version 1:** A attacks if it got message 2. B attacks if it got messages 1 and 3.

Done for you: lose only message 3. A got message 2 and attacks. B lacks message 3 and retreats. Agreement is broken.

> [!question] Your turn
>
> - **Version 2:** B is patched to attack as soon as it gets message 1. Which lost message breaks it?
> - **Version 3:** A is also patched to attack no matter what. Which lost message breaks it?
> - **Version 4:** B is also patched to attack no matter what. Which demand fails now?

> [!check]- Answer & Why
>
> - **Version 2:** lose message 2. B has message 1 and attacks, while A never gets its reply.
> - **Version 3:** lose message 1. A attacks, while B has heard nothing and retreats.
> - **Version 4:** usefulness. Both attack with zero messages delivered, so the protocol no longer coordinates anything.
>
> Each patch moves the dependence one message earlier. This is the proof's induction, performed by a frustrated engineer.

#### Misconception: "Enough acks eventually make both sides certain"

> [!question] Predict  
> Each message is lost independently with probability 0.2. Each general attacks only if every message due to them arrived. Among runs where **at least one** general attacks, what happens to the share of disagreements as the chain grows from 2 messages to 16?

> [!check]- Answer & Why  
> It stays at exactly 0.2. A longer chain makes disagreement rarer only because it makes *any attack* rarer too. The script and derivation below show this.

**Refute.** Save this as `generals.py` and run `python generals.py`.

```python
import random

def trial(k, p, rng):
    arrived = 0                       # messages that got through in a row
    while arrived < k and rng.random() >= p:
        arrived += 1
    sender_of_last = arrived >= k - 1   # does not wait for message k
    receiver_of_last = arrived == k     # needs message k
    return sender_of_last, receiver_of_last

rng = random.Random(7)
p, runs = 0.2, 100_000
for k in (1, 2, 4, 8, 16):
    both = split = 0
    for _ in range(runs):
        s, r = trial(k, p, rng)
        both += s and r
        split += s != r
    print(k, both / runs, split / runs, split / (split + both))
```

The exact values are below. Your simulated numbers will differ slightly.

| Messages k | Both attack | Only one attacks | Share of attacks that are split |
| --- | --- | --- | --- |
| 1 | 0.800 | 0.200 | 0.2 |
| 2 | 0.640 | 0.160 | 0.2 |
| 4 | 0.410 | 0.102 | 0.2 |
| 8 | 0.168 | 0.042 | 0.2 |
| 16 | 0.028 | 0.007 | 0.2 |

With loss probability $p$, both attack when all $k$ messages arrive, and they split when the first $k-1$ arrive and the last is lost:

$$
\frac{P(\text{split})}{P(\text{split}) + P(\text{both})} = \frac{(1-p)^{k-1}p}{(1-p)^{k-1}p + (1-p)^{k}} = p
$$

**Repair.** An ack moves the doubt to a newer message and never removes it. Other protocols, including ones that flip coins, can shrink the chance of disagreement as messages are added, but they cannot make it zero in every case. The table above describes this particular chain protocol.

#### Weakening the guarantee

The third new idea is **weakening the guarantee**: give up part of the goal on purpose, and state what you still promise and what you now assume.

| What you give up | What you can still offer | What it costs |
| --- | --- | --- |
| Certainty | Disagreement is unlikely (send many copies) | The risk is never zero, and linked losses ruin the estimate |
| A deadline and acting at the same moment | Both eventually act | The link must not stay cut forever |
| An equal say for both sides | One side's durable record *is* the decision | The other side may not know it for a long time |

Practical systems often combine the last two. Here an order service tells a warehouse to ship order 41.

| Step | Order service | Network | Warehouse |
| --- | --- | --- | --- |
| 1 | Writes "ship 41" to its write-ahead log and calls fsync. **Decided** |  |  |
| 2 | Sends SHIP 41 | Lost | Knows nothing |
| 3 | Times out, resends | Arrives | Durably adds 41 to its shipping list, replies OK |
| 4 | Still unsure | OK lost | Has the order |
| 5 | Times out, resends | Arrives | Sees 41 is already listed, adds nothing, replies OK |
| 6 | Receives OK, stops resending | Arrives |  |

Resending is safe because the request ID makes the operation idempotent. The demands have not all been met: there is no deadline, delivery depends on the link eventually working, and the warehouse cannot veto. If it could answer "out of stock", you would need to ask it before deciding, or provide an action that undoes the order.

#### Boundary conditions

- **Every message arrives within a known time limit:** the impossibility does not apply. One message is enough if it is sent early enough before dawn.
- **Every message arrives, with no time limit:** both can eventually attack, but no dawn deadline can be promised.
- **Delays are bounded but messages can vanish:** the impossibility still applies. Loss alone is enough to cause it.
- **No traitors are involved:** messages are never forged and generals follow the rules. This is not a Byzantine fault problem.
- **Safety alone is easy:** "always retreat" never disagrees. The difficulty is the combination of demands.
- **More than two parties:** a majority may be able to decide without everyone. That is a different goal from "every named party acts." With two parties, a majority is both of them.

### Contrasting Cases

| Scenario | Must two parties act together? | Can messages be lost? | Verdict |
| --- | --- | --- | --- |
| Server A hands a nightly billing job to server B: not twice, not zero times | Yes, one stops and one starts | Yes | **Same trap.** Certainty by a deadline is unreachable |
| You pay online and the "success" reply vanishes | The server's record can decide alone | Yes | **Same doubt, weaker goal.** Ask again later with the same request ID |
| Friends text: "7 pm?", "OK", "Great" | Yes, if neither will go alone | Yes | **Same trap.** People accept a small risk and go |
| Non-example: two threads in one process claim a job using atomic compare-and-set | One shared value decides | No messages are involved | **Not this problem** |

The test is not whether a network is present. Ask: *must separate parties each know the other will act, when what they tell each other can be lost?*

### Exit Check (Unassisted Production)

Close the material above before answering.

> [!question] 1. Mechanism recall  
> Reconstruct the impossibility argument in at most six sentences. Name the demand that forces the *receiver* of the removed message to keep attacking.

> [!check]- Answer & Why  
> Assume a working protocol and take a run where both attack after finitely many deliveries. Lose the last delivered message and everything after it. Its sender sees no difference, so it still attacks. **Agreement** forces the receiver to attack too. Repeat until no message is delivered. Both still attack, which contradicts usefulness.
>
> The receiver *can* see the difference, so indistinguishability alone does not cover it. Agreement does.

> [!question] 2. Discrimination  
> Which system allows certain agreement by a deadline?
>
> - (a) The link delivers every message within 50 ms, guaranteed.
> - (b) The link delivers in under 1 ms, but loses 1 message in a million.
>
> Assume neither machine crashes.

> [!check]- Answer & Why  
> **(a).** Send the decision more than 50 ms before the deadline, and both can act. System (b) is faster and very reliable, but any message may still be the lost one. A small risk is still a risk, so (b) offers probability and not certainty.

> [!question] 3. Novel transfer: face the hostile reviewer  
> Your design moves the job of serving requests from A to B:
>
> 1. A sends HANDOFF.
> 2. B replies READY.
> 3. A receives READY, stops serving, and sends GO.
> 4. B receives GO and starts serving.
>
> (a) What happens if GO is lost?  
> (b) A reviewer says: "Let B start if GO has not arrived after 5 seconds." Break this.  
> (c) Propose a repair and state what it still does not promise.

> [!check]- Answer & Why  
> **(a)** Nobody serves. "Never two servers" holds, but progress has stopped.
>
> **(b)** Lose READY instead. A never stops, B times out and starts, and both serve (split-brain). B cannot tell a lost READY from a lost GO, because in both it sent READY and heard nothing.
>
> **(c)** A durably records that it has stopped *before* sending GO, then resends GO until B acknowledges it. B treats repeats as harmless. The durable record stops a restarted A from serving again. This keeps "never two". It promises a server only *eventually*, assuming the link recovers and crashed machines return. It promises no maximum gap.

> [!question] 4. Code it unaided  
> Messages alternate as before, so A receives even-numbered messages and B receives odd-numbered ones. A attacks once at least `a_needs` messages have arrived, and B once at least `b_needs` have. A value of 0 means "attack no matter what".
>
> Write `find_split(a_needs, b_needs, n)` for a chain of `n` messages. Return the first count of arrived messages at which exactly one general attacks, or `None` if there is no such count. Then say when `None` can happen.

> [!check]- Answer & Why
>
> 
>
```python
def find_split(a_needs, b_needs, n):
    for arrived in range(n + 1):      # 0 through n
        a_attacks = arrived >= a_needs
        b_attacks = arrived >= b_needs
        if a_attacks != b_attacks:
            return arrived
    return None
```
>
> Check your version: `find_split(2, 3, 3)` returns 2, `find_split(2, 1, 3)` returns 1, and `find_split(0, 0, 3)` returns `None`.
>
> A's nonzero thresholds are even and B's are odd, so they can never be equal. `None` therefore happens only if both values are 0 (attack regardless) or both exceed `n` (never attack). Neither coordinates anything.

> [!question] 5. Spiral link  
> How does "Slow or Dead?" reappear here? What statement did the proof carry by induction?

> [!check]- Answer & Why  
> In both, one party's observations fit two different realities, so no rule based on those observations can separate them. There it was a slow versus a dead peer. Here it is a delivered versus a lost last message.
>
> The statement carried down was: "there is a run with j delivered messages in which both attack." It holds for j = k, and if it holds for j it holds for j−1. It therefore holds for j = 0, where the contradiction appears.

### Retention Anchors

**Primitives**

- **Uncertainty about the last message:** sending teaches the sender nothing about arrival.
- **Impossibility argument:** rules out every protocol, under stated assumptions.
- **Weakening the guarantee:** choose what to give up and name what you now assume.

**Cause → effect**

- Last message lost → its sender cannot tell → sender acts the same → agreement forces the receiver to act the same → one delivery can be removed.
- Resend + durable record + request ID → repeats are harmless → both eventually act, if the link recovers.

**Refuted**

- "More acks bring certainty." They only move the doubt.
- "A fast, reliable link is enough." Certainty needs guaranteed delivery, not merely rare loss.
- "Two Generals makes dependable systems impossible." It rules out one combination of promises.
