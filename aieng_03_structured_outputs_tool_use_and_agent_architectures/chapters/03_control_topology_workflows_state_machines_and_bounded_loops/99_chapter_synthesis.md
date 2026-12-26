## Chapter 3 Synthesis: Control Topology: Workflows, State Machines, and Bounded Loops

The chapter comes back to one question: **who picks the next step, and what can code still refuse?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    Q{"Who picks the next step?"}
    Q -->|code| WF["Code-defined workflow"]
    Q -->|model| LP["Model-driven loop (ReAct)"]

    WF --> SH["Shapes: chain, router, parallel, orchestrator-worker"]
    WF --> FSM["State machine: transition table"]
    SH -->|parallel branches| MG["Merge: complete, matching, agreeing, within limits"]

    LP --> PT["More reachable paths"]
    PT --> VAR["More variance, harder to test"]
    LP --> HIS["History grows and is resent"]
    HIS --> COST["Input cost grows faster than step count"]
    COST --> BUD["Budgets: steps, tokens, money, time"]
    LP --> STALL["Stall checks: fingerprint and progress score"]
    BUD --> ENDING["Named ending: state, reason, usage, writes"]
    STALL --> ENDING

    SH --> GATE["Gate: parse, validate, then act"]
    MG --> GATE
    FSM --> GATE
    LP -->|proposes| GATE
    GATE --> EV["Outside evidence where a claim needs checking"]
    EV --> WR["Code performs the write"]
    WR -->|outcome unknown| NH["NEEDS_HUMAN"]

    MOD["Modular states sharing one record"] --> FSM
    ROLE["Role-playing agents"] -->|retelling| LOSS["Handoff loss"]

    VAR --> PICK["Choose the simplest topology that is sufficient"]
    LOSS --> PICK
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Code workflow **B:** Model loop | You can list the steps and moves now | The next step depends on findings you cannot list ahead, and results can be checked | A loop adds needless paths, or a workflow drops an unusual case into its default branch |
| **A:** Gate **B:** Router | You must decide whether a value may **proceed** | You must decide **which steps** an input needs | A valid route label is mistaken for a correct one |
| **A:** Retry cap **B:** Step budget | Limiting attempts at one stage | Limiting the whole run | Every stage obeys its cap, but the run goes on too long |
| **A:** Per-call timeout **B:** Run deadline | Limiting one wait | Limiting total elapsed time | Many calls each finish in time, but together they are late |
| **A:** Fingerprint **B:** Progress score | Asking "did I just do this?" | Asking "am I closer?" | Reworded repeats slip past the fingerprint |
| **A:** Self-critique **B:** Grounded check | You want another pass at wording or reasoning | A fact must be confirmed before acting | The critic approves the same mistake |
| **A:** `FAILED` **B:** `NEEDS_HUMAN` | You know nothing changed | A write's outcome is unknown | A blind retry repeats a payment or booking |
| **A:** Parallel wave **B:** Serial steps | Branches are independent and safe to overlap | One needs another, writes conflict, or order matters | Lost updates, or actions in the wrong order |
| **A:** Role-playing agents **B:** Modular states | A separate role has a need you can name and test | Stages need their own instructions and tools but share exact facts | Details vanish as each agent retells the case |

### Interleaved Practice Set

Try each one before opening the answer.

> [!question] 1. The research helper that keeps searching  
> A loop's first model call sends 1,000 input tokens. History grows by 500 tokens per step. Count input tokens only.
>
> 1. What is the input total for 6 steps? For 12 steps?
> 2. The run has a 20,000 input-token budget and a 12-step budget. How many calls can it make?
> 3. The model runs `search("refund policy")` twice, then `search("policy for refunds")`. Which check catches which repeat?

> [!check]- Answer & Why  
> **1.** Use $nc + g\frac{n(n-1)}{2}$, with $c = 1000$ and $g = 500$.
>
> - 6 steps: $6{,}000 + 500 \times 15 = 13{,}500$
> - 12 steps: $12{,}000 + 500 \times 66 = 45{,}000$
>
> Doubling the steps made the input total about 3.3 times larger.
>
> **2. Seven calls.** After 7 calls the total is 17,500. Call 8 would send 4,500 tokens and bring it to 22,000. Code checks **before** the call, refuses it, and ends with `budget_exhausted`.
>
> **3.** The fingerprint catches the exact second search before it runs. It misses the reworded one, because the arguments differ. If that search records nothing that brings the goal closer, the progress score sets no new best and the idle count keeps rising. The budgets remain the backstop.

> [!question] 2. The expense claim  
> A chain has three stages, each correct 90% of the time, and all three must succeed. Attempts are unrelated.
>
> 1. What is end-to-end success with no retries?
> 2. The first two stages get trustworthy gates with one retry each. What is it now?
> 3. After the chain, code sends a payment and the call times out. A teammate says, "Mark it `FAILED` and retry." What should happen?

> [!check]- Answer & Why  
> **1.** $0.9^3 = 0.729$, about 73%.
>
> **2.** Each gated stage becomes $1 - 0.1^2 = 0.99$. The chain is $0.99 \times 0.99 \times 0.9 \approx 0.882$, about 88%. This is optimistic, since hard inputs tend to fail twice. The third stage is still the weak one.
>
> **3.** Move to `NEEDS_HUMAN`. A timeout does not show that nothing happened, and `FAILED` means **known unchanged**. Do not resend the payment. Retries belong around model calls, not writes.

> [!question] 3. The fast return desk  
> A return needs an order lookup (2 s), a customer history lookup (3 s) and a model's photo check (8 s). None depends on another.
>
> 1. How long do they take in series and in parallel?
> 2. Two later branches each read a store credit balance of 100, add an amount (20 and 30), and write the result. What can go wrong?
> 3. A second model rereads the photo check's summary and says "approved." Is the refund now verified?

> [!check]- Answer & Why  
> **1.** Series: 13 s. Parallel: 8 s, the slowest branch. The photo check limits how much you can save.
>
> **2. A lost update.** Both read 100, so the final balance is 120 or 130 instead of 150. Run the writes one after another, or have the database add to the current value: `SET credit = credit + 20`. Rerunning the wave could still add credit twice, so record which credits have already been applied.
>
> **3. No.** The reviewer saw only a summary and got no new outside information. Code should check facts it can check, such as the order record and the return window. If a required check cannot run, the verdict is `cannot_check`, never `pass`.

> [!question] 4. The four-agent proposal  
> A team proposes Intake → Policy → Critic → Refund agents. The Critic may send work back to Policy as often as it likes. Each agent passes a written summary. The refund steps are fully known in advance.
>
> What are the risks, and what would you build?

> [!check]- Answer & Why  
> **Risks:**
>
> - There are three forward handoffs, and each can drop a detail.
> - The send-back is a fourth path for information, and it has no cap.
> - The Critic is not verification unless it brings outside evidence.
> - If the Refund agent can call the refund tool directly, a model controls a write.
>
> **Build:** one code-held record and a transition table. Each model state gets its own instruction, readable fields, tools and legal events. Cap every backward arrow. Put verification in its own state, and let only code perform the refund.
>
> Known steps do not justify a model-driven loop. Model calls can still make judgments **inside** the states.

### Novel Transfer Challenge

> [!question] The night-shift greenhouse  
> You are designing a program that looks after four greenhouse zones overnight.
>
> - It reads soil sensors and a weather forecast.
> - If a zone is dry for no obvious reason, it investigates. Possible causes include a clogged nozzle, a bad sensor or a leak. The useful next test depends on the last result.
> - It can open water valves. Water cannot be taken back, and a valve command can time out.
> - Each zone may request at most 40 L, and the tank allows 100 L per night.
> - The run deadline is 60 s.
>
> 1. Which parts should be a workflow, and which might be a loop?
> 2. All four zones request 40 L. Each request passes its own check. What happens?
> 3. Someone proposes "number of sensor readings collected" as the progress score. Is that good?
> 4. At 50 s, a valve command that can take up to 15 s is next. What should the program do?

> [!check]- Answer & Why  
> **1. Keep the outer job as a code-controlled state machine.**
>
> - **Parallel reads:** sensors and forecast, if they are independent.
> - **Gates:** parse and validate readings before using them.
> - **Investigation:** this one segment **may** justify a bounded loop with read-only tools. Compare it with a simpler workflow on the same cases first.
> - **Writes:** the model proposes watering. Code checks the limits, saves the new state, then commands the valve.
> - **Verification:** code checks outside evidence, such as a flow meter, to confirm that water moved. That does not prove the diagnosis was right.
> - **Unknown outcome:** a timed-out command goes to `NEEDS_HUMAN`, with no blind resend.
>
> A valve that shuts itself off after a set time adds protection if the program crashes.
>
> **2. The combined request is 160 L, over the 100 L allowance.** Valid parts can make an invalid whole. The merge step must check the total **before any valve opens**, then apply a written rule or ask a person. If two runs could overlap, each must also reserve water in shared storage before using it.
>
> **3. No.** Readings can pile up while the program learns nothing. A better score counts possible causes **ruled out by code checks**. Only a new best resets the idle count. Keep fingerprints and budgets too. A fresh reading after time has passed may be a legitimate repeat, so your repeat rule must allow for that.
>
> **4. Do not start it.** $50 + 15 = 65$ s, which exceeds the deadline. End as `budget_exhausted` and report the state, reason, usage and any writes already made. Flag the zone that still needs water so it is not mistaken for finished.

**Carry this forward:** let the path you know set the structure. Give the model freedom only where a named case needs it, and keep limits, permissions and writes in code.
