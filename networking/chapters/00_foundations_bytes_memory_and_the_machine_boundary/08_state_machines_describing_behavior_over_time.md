## State machines: describing behavior over time

### Advance Organizer

**Where this fits.** So far you have worked with *static* things: bits, bytes, headers at fixed offsets, delimiters that mark where a message ends. Each one describes data sitting still in memory. Real systems also **behave over time**: they receive things, wait, give up, and try again. This unit gives you a small, precise tool for describing that behavior, called a *state machine*.

**The problem it solves.** Later in this chapter you will trace a message from memory out to the wire and diagnose what goes wrong. Many failures look like "it just hangs" or "it did the wrong thing the second time." You can't diagnose those with a list of steps. You need to ask: *what situation was the system in when this event arrived?*

**Prerequisite refresher.** You can read short code snippets at an audit level, meaning you can follow what each line does without running it.

**This unit introduces three ideas:**

1. **States, events, and transitions**
2. **Transition tables and diagrams**
3. **Timeouts as events**

---

> [!question] Entry Prediction  
> A sender transmits one message and starts a countdown. It is now waiting for a short confirmation reply (an *acknowledgment*) from the other side. Consider two situations:
>
> (a) The countdown reaches zero and no reply has arrived.  
> (b) A reply arrives, but the sender is not waiting for anything.
>
> Without any further definitions, what do you think a well-designed sender should do in (a) and in (b)? Is "the same thing" a plausible answer for both?

> [!check]- Answer & Why  
> It should do **different** things, and each answer depends on what the sender was doing when the event happened.
>
> In (a) the sender is waiting, and silence probably means the message or its reply was lost, so it should send the message again. In (b) the sender has nothing outstanding, so the reply is a leftover (perhaps a duplicate of one it already handled) and the safe action is to ignore it.
>
> The "same" event (something happens on the wire, or nothing does) has different consequences depending on the current situation. That dependence is what this unit formalizes. If you predicted a single fixed response, the next sections show why that can't work.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete scenario, a turnstile

A station turnstile is either **locked** or **unlocked**. Two things can happen to it: someone inserts a **coin**, or someone **pushes** the bar.

- Push while locked: nothing happens. The bar doesn't move.
- Coin while locked: it unlocks.
- Push while unlocked: you walk through, and it locks again behind you.
- Coin while unlocked: the coin is swallowed and nothing changes.

Notice that *push* has two different outcomes. The turnstile is not following a script. It is reacting, and the reaction depends on what condition it is in.

#### Step 2: Representational form, a table

Give names to what you just used:

- **State**: the condition the system is in right now, which summarizes everything from its past that still matters.
- **Event**: something that happens to the system from outside (a coin, a push, an arriving byte).
- **Transition**: the rule "in this state, on this event, do this action and move to that state."

| Current state | Event | Action | Next state |
| --- | --- | --- | --- |
| LOCKED | COIN | unlock the bar | UNLOCKED |
| LOCKED | PUSH | none | LOCKED |
| UNLOCKED | PUSH | let one person through | LOCKED |
| UNLOCKED | COIN | none (coin wasted) | UNLOCKED |

This is a **transition table**. It has one row for every combination of state and event. With 2 states and 2 events that is $2 \times 2 = 4$ rows.

#### Step 3: Abstract invariant

> **A state machine is a rule: (current state, event) → (action, next state).**  
> The table must have a row for *every* pair. A missing row means the designer never decided what happens, so the behavior is undefined.

The state is the system's only memory. Everything the machine "knows" about the past must be encoded in which state it is in.

---

### First-Principles Mechanism & Misconceptions

#### Why the state must exist

The same event can demand different responses. The machine can't tell which response is right by looking at the event alone, so it must carry a compact summary of history. Two states, LOCKED and UNLOCKED, are enough to summarize everything about coins and pushes.

#### Timeouts as events

Some important happenings are *absences*. A reply that never arrives produces no signal on its own. If the system only reacts to things that arrive, it would wait forever.

The fix is a **timer**, a countdown that an action can start. When it reaches zero, the system receives a **TIMEOUT event** that is treated like any other arrival. The silence has now become something the table can have a row for.

#### Misconception 1: "Behavior is a fixed sequence of messages"

**Predict.** A sender's behavior is "send message, receive reply, done." What happens in this plan if the reply is received twice (a duplicate)?

**Refute.** The plan has no step for a second reply. In a state machine view, the duplicate arrives when the sender is *already done*. That is a different state from "waiting for a reply," so the sender can recognize it as leftover and discard it. The same event (a reply) is correct in one state and surplus in another, which a straight-line sequence can't express.

**Repair.** Replace "the steps are 1, 2, 3" with "in each state, here is what each possible event causes."

#### Misconception 2: "Only the expected events occur"

**Predict.** If the sender's table only has rows for "send" and "reply received," what happens when the reply is lost?

**Refute.** Nothing happens, forever. The sender is stuck in the waiting state, because the one event that would move it never arrives and no other row applies. Loss, duplication, and delay are ordinary events, not rare exceptions.

**Repair.** Design the table for *all* events that can occur, including timeouts and surplus arrivals, and fill in every cell, even if the action is "ignore."

> [!question] Check your grasp  
> A designer writes the turnstile table above but omits the row (UNLOCKED, COIN). A visitor inserts a coin into an unlocked turnstile. Name two different behaviors an implementation might show, and say why this is a design flaw rather than just an implementation choice.

> [!check]- Answer & Why  
> The implementation might swallow the coin and stay unlocked, or it might crash, or even re-trigger an unlock. The table promised nothing, so every one of these is "allowed." That makes it a flaw in the *specification*: each cell is a decision, and a blank cell means no one made the decision. Different implementations will then disagree, and failures will be hard to diagnose.

---

### Worked Example: A Stop-and-Wait Sender

A **stop-and-wait sender** sends one message, then stops and waits for an acknowledgment (ACK) before sending the next. Each message carries a one-bit **sequence number**, called `seq`, that alternates 0, 1, 0, 1, … so an ACK can say *which* message it confirms. You know XOR toggles a bit, so after each success: `seq = seq XOR 1`.

For this unit, assume a fixed timer of 2 seconds. How to choose that value is out of scope.

**States:** READY (nothing outstanding) and WAITING (one message sent, no ACK yet).

**Events:**

- `SEND_REQUEST`: the program above hands the sender data.
- `ACK_MATCH`: an ACK arrives whose number equals the current `seq`.
- `ACK_STALE`: an ACK arrives whose number differs from the current `seq`.
- `TIMEOUT`: the timer reaches zero.

The two-state table hides one detail: `seq` is a stored bit. The sender compares the ACK's number to `seq` first, which decides whether the event is `ACK_MATCH` or `ACK_STALE`. Then the table applies.

| State | Event | Action | Next state |
| --- | --- | --- | --- |
| READY | SEND_REQUEST | transmit with `seq`, start timer | WAITING |
| READY | ACK_MATCH | ignore | READY |
| READY | ACK_STALE | ignore | READY |
| READY | TIMEOUT | ignore (timer should be off) | READY |
| WAITING | SEND_REQUEST | refuse; program must wait | WAITING |
| WAITING | ACK_MATCH | stop timer, `seq = seq XOR 1` | READY |
| WAITING | ACK_STALE | ignore, keep waiting | WAITING |
| WAITING | TIMEOUT | retransmit same `seq`, restart timer | WAITING |

With 2 states and 4 events that is $2 \times 4 = 8$ rows, all filled.

```mermaid
stateDiagram-v2
    [*] --> READY
    READY --> WAITING : SEND_REQUEST / transmit and start timer
    WAITING --> WAITING : TIMEOUT / retransmit and restart timer
    WAITING --> WAITING : ACK_STALE / ignore
    WAITING --> WAITING : SEND_REQUEST / refuse
    WAITING --> READY : ACK_MATCH / stop timer and flip seq
    READY --> READY : ACK_MATCH or ACK_STALE or TIMEOUT / ignore
```

#### Trace, with causal rationale

Start: READY, `seq = 0`. Events arrive in this order:

| # | Event | State before | Why this row | Action | State after |
| --- | --- | --- | --- | --- | --- |
| 1 | SEND_REQUEST (data A) | READY | nothing outstanding, so accept | transmit A with seq 0, start timer | WAITING |
| 2 | TIMEOUT | WAITING | no ACK in 2 s, so assume loss | retransmit A with seq 0 | WAITING |
| 3 | ACK (number 0) → `ACK_MATCH` | WAITING | 0 equals `seq` | stop timer, `seq` becomes 1 | READY |
| 4 | ACK (number 0) → `ACK_STALE` | READY | duplicate reply to the retransmitted copy; 0 ≠ 1 | ignore | READY |
| 5 | SEND_REQUEST (data B) | READY | accept | transmit B with seq 1, start timer | WAITING |
| 6 | ACK (number 0) → `ACK_STALE` | WAITING | another leftover; 0 ≠ 1 | ignore, keep waiting | WAITING |
| 7 | ACK (number 1) → `ACK_MATCH` | WAITING | 1 equals `seq` | stop timer, `seq` becomes 0 | READY |

**Final state: READY, `seq = 0`.** A was transmitted twice and B once.

Step 6 is the important one. Treating that stale ACK as confirmation of B would make the sender believe B arrived when it hasn't. The `seq` bit prevents that.

---

### Faded Examples

> [!question] Faded Example 1: finish the trace  
> Start: READY, `seq = 0`. Events: (1) SEND_REQUEST, (2) ACK number 1, (3) ACK number 0, (4) SEND_REQUEST, (5) TIMEOUT, (6) TIMEOUT, (7) ACK number 1.
>
> Steps 1 and 2 are done for you: (1) READY → WAITING, transmit seq 0. (2) ACK number 1 ≠ 0, so `ACK_STALE`, ignore, still WAITING.
>
> Complete steps 3 to 7, giving the state after each step, and the final state and `seq`.

> [!check]- Answer & Why  
> 3. ACK number 0 equals `seq` (0), so `ACK_MATCH`: stop timer, `seq` becomes 1 → **READY**.  
> 4. SEND_REQUEST in READY: transmit with seq 1, start timer → **WAITING**.  
> 5. TIMEOUT in WAITING: retransmit seq 1, restart timer → **WAITING**.  
> 6. TIMEOUT again: retransmit seq 1 again → **WAITING**.  
> 7. ACK number 1 equals `seq` (1), so `ACK_MATCH`: stop timer, `seq` becomes 0 → **READY**.
>
> Final: READY, `seq = 0`. The machine keeps retransmitting while silence continues because TIMEOUT in WAITING always leads back to WAITING. Only a matching ACK exits the loop.

> [!question] Faded Example 2: spot the stuck machine  
> A student implements the table but forgets the (WAITING, TIMEOUT) row. The sender transmits A, and the *message* is lost on the wire. What state is the sender in after 60 seconds, and why does it never leave?

> [!check]- Answer & Why  
> WAITING. The only events that leave WAITING are `ACK_MATCH` (no ACK will ever come, since the receiver never saw A) and, in the full table, nothing else. Without a TIMEOUT row, silence is not an event the machine can react to. This is the "hangs forever" failure from Misconception 2.

---

### Contrasting Cases

|  | Turnstile | Stop-and-wait sender | Line scanner (reading bytes, ending a line at LF or CRLF) | **Non-example:** a fixed script |
| --- | --- | --- | --- | --- |
| States | LOCKED, UNLOCKED | READY, WAITING (plus `seq` bit) | NORMAL, SAW_CR | none |
| Events | COIN, PUSH | SEND_REQUEST, ACK_MATCH, ACK_STALE, TIMEOUT | each arriving byte: CR (0x0D), LF (0x0A), OTHER | none; steps run in order |
| Same event, different result? | PUSH: no-op vs. pass | ACK: finish vs. ignore | LF: ends the line either way, but CR then OTHER behaves differently from OTHER alone | never |
| Reacts to absence of input? | no | **yes**, via timer | no | no |

**What varies:** where events come from (a person, the wire, the bytes themselves) and whether the passage of time matters.

**What stays constant:** a lookup from (state, event) to (action, next state).

**The non-example:** a script "print the header, print the body, print the footer" has no events and no state. It doesn't change what it does based on anything that happens, so there is nothing to tabulate. The test for needing a state machine is whether the right response to an event depends on what happened before.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, write the row for (WAITING, TIMEOUT) in the stop-and-wait table, and explain in one or two sentences why a timeout counts as an *event* even though nothing arrives.

> [!check]- Answer & Why  
> (WAITING, TIMEOUT) → action: retransmit the same message with the same `seq`, restart the timer; next state: WAITING.
>
> It counts as an event because the timer, started by an earlier action, delivers a signal when it reaches zero. That turns "nothing arrived for a while" into something the table can react to. Without that, a lost message or lost ACK would leave the sender waiting forever.

> [!question] 2. Discrimination  
> Which of these needs a state machine to describe correctly? Say why for each.  
> (a) A function that converts a 2-byte value to network byte order.  
> (b) A door lock that opens when the correct 4-digit code is entered in order, and resets on a wrong digit.  
> (c) A program that runs `ls`, then `pwd`, then `date`.

> [!check]- Answer & Why  
> Only **(b)**. It must remember how many correct digits have been entered so far, so a digit's meaning depends on prior digits (a digit may advance progress or reset it). (a) is a fixed transformation of its input with no memory between uses. (c) is a fixed sequence that responds to no events and has no behavior that depends on earlier events.

> [!question] 3. Novel transfer  
> Modify the sender so it gives up after the **third** TIMEOUT for one message and tells the program it failed. Without redrawing every row, say what new state(s) you need, how the TIMEOUT rows change, and how many rows the complete table has if the events stay the same.

> [!check]- Answer & Why  
> The machine must *remember how many timeouts have occurred*, and the only memory a state machine has is its state. Replace WAITING with WAITING_1, WAITING_2, WAITING_3 (attempt counts), and add FAILED, giving states READY, WAITING_1, WAITING_2, WAITING_3, FAILED.
>
> TIMEOUT rows: WAITING_1 → WAITING_2 (retransmit), WAITING_2 → WAITING_3 (retransmit), WAITING_3 → FAILED (report failure to the program). `ACK_MATCH` from any WAITING_k → READY. `ACK_STALE` keeps the state.
>
> With 5 states and 4 events the table has $5 \times 4 = 20$ rows. [Inference] A real system would also need rows defining how FAILED returns to READY; leaving that out would be another undefined cell.

> [!question] 4. Spiral link: bytes as events  
> You already know framing by delimiter. Use this line scanner:
>
> - NORMAL + OTHER → append the byte to the line, stay NORMAL.
> - NORMAL + CR → SAW_CR (append nothing yet).
> - NORMAL + LF → end the line, NORMAL.
> - SAW_CR + LF → end the line, NORMAL.
> - SAW_CR + OTHER → append CR and the byte, NORMAL.
> - SAW_CR + CR → append the earlier CR, stay SAW_CR.
>
> Start NORMAL. Feed the bytes `41 0D 0D 0A` (that is `A`, CR, CR, LF). Give the state after each byte and the finished line.

> [!check]- Answer & Why
>
> - `41` (`A`, OTHER): append, **NORMAL**.
> - `0D` (CR): **SAW_CR**.
> - `0D` (CR again): append the earlier CR, stay **SAW_CR**.
> - `0A` (LF): end the line, **NORMAL**.
>
> The line is `A` followed by one CR byte (0x0D). The first CR was treated as ordinary data once a second CR showed it was not part of the line ending. The scanner needed the SAW_CR state because the meaning of a CR byte depends on what comes next, and it can only decide after seeing it.

---

### Retention Anchors

**Primitives**

- **State** = the system's compact memory of its history. **Event** = something that happens to it. **Transition** = (state, event) → (action, next state).
- A **transition table** lists every (state, event) pair. A blank cell is an undecided behavior.
- A **timeout** is an event produced by a timer an earlier action started, so silence becomes something the table can react to.

**Causal edges**

- Same event, different responses → the machine needs distinct states.
- No TIMEOUT row → a lost message leaves the sender stuck in WAITING.
- The `seq` bit (flipped by XOR) lets the sender tell a fresh ACK from a stale one.
- To remember "how many times," add states.

**Refuted misconceptions**

- ~~"Behavior is a fixed sequence of messages."~~ It is a response that depends on the current state.
- ~~"Only the expected events occur."~~ Loss, duplicates, and timeouts are ordinary events and need rows.

**Next:** ch00.it09 builds on this by asking what one component promises to another, and what it deliberately does not.
