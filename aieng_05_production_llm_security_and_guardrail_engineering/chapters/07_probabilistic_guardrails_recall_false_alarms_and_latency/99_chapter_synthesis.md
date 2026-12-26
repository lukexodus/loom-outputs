## Chapter 7 Synthesis: Probabilistic Guardrails: Recall, False Alarms, and Latency

*Verification note: This sheet draws on your unit anchors plus basic arithmetic. No external sources were checked. All scenario numbers are invented for practice and are not measurements of any real detector.*

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Traffic: clean items and attacks"] --> B["Screen placed on a path: input, output, or action"]
    B --> C["Detector gives score s(x)"]
    S["Sweep thresholds, one per action"] --> D{"Is s(x) >= t?"}
    C --> D
    D --> E["Outcome counts: TP, FN, FP, TN"]
    E --> F["Recall and FPR"]
    F --> G["Precision and review load"]
    R["Base rate of attacks"] --> G
    G --> S
    E --> M["Missed attacks"]
    K["Repeated or adaptive tries"] --> M
    D -->|"Flagged"| H["Hold, review, or tighten"]
    D -->|"Not flagged"| W["Not proof of safety"]
    L["Latency: serial, parallel, cascade, deadline"] --> V["Release and execution wait for a verdict"]
    V --> P["Deterministic gate on trusted facts"]
    W --> P
    M -->|"Effects limited by"| P
    P -->|"Allowed"| X["Reply released or action executed"]
    P -->|"Denied"| N["No effect"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if confused |
| --- | --- | --- | --- |
| **A: Recall** vs **B: Precision** | Asking what share of attacks was caught | Asking what share of flags was right | High recall hides a flood of false alarms, or high precision hides many misses |
| **A: FPR** vs **B: 1 − precision** | Asking what share of clean items was flagged | Asking what share of flags was wrong | "1% FPR" gets read as "1% of alarms are wrong" |
| **A: Accuracy** vs **B: Four counts** | A rough summary, never alone | Making any security decision | A detector that catches nothing looks excellent |
| **A: Move the threshold** vs **B: Improve the detector** | Trading misses against false alarms | The scores themselves fail to separate attacks from clean items | You expect a better detector and get only a different trade |
| **A: Detector** vs **B: Deterministic gate** | Judging fuzzy content, raising signals | Enforcing owner, permission, recipient, or limit | A low score is treated as permission |
| **A: Serial check** vs **B: Parallel check** | The next step must not start before the verdict | Work can overlap while release still waits | Output or arguments leave before the verdict arrives |
| **A: Average latency** vs **B: Percentile latency** | Estimating mean added delay | Understanding what slower requests experience | A cheap average hides a slow tail |
| **A: Per-try miss rate** vs **B: Campaign risk** | Describing one attempt | An attacker can try again | A small miss rate is mistaken for a small overall risk |

### Interleaved Practice Set

> [!question] Problem 1: Two thresholds, one review team  
> A system receives 10,050 requests a day, of which 50 are attacks. Reviewers spend 2 minutes per flag and have 10 hours a day in total.
>
| Setting | Recall | FPR |
| --- | --- | --- |
| A | 80% | 1% |
| B | 92% | 5% |
>
> For each setting, find the missed attacks, false alarms, precision, and review time. Which one can the team run? Does that make it safe?

> [!check]- Answer & Why  
> Clean requests: 10,050 − 50 = 10,000.
>
| Setting | TP | FN | FP | Flags | Precision | Review time |
| --- | --- | --- | --- | --- | --- | --- |
| A | 40 | 10 | 100 | 140 | 40/140 ≈ 28.6% | 280 min ≈ 4.7 h |
| B | 46 | 4 | 500 | 546 | 46/546 ≈ 8.4% | 1,092 min = 18.2 h |
>
> Only **A** fits within 10 hours. B catches 6 more attacks but adds 400 false alarms.
>
> A is **not** thereby safe. It still misses about 10 attacks a day. Anything irreversible on those paths needs a gate in code, or the capability should be removed.

> [!question] Problem 2: "The second stage rarely runs"  
> A cascade runs stage 1 (20 ms) on every reply. It sends 8% of replies to stage 2 (another 600 ms). Assume these times are fixed.
>
> 1. What are the average and p95 added delays?
> 2. To hide the delay, a developer streams the reply while the check runs. The chat window loads remote images automatically. What can go wrong?

> [!check]- Answer & Why
>
> 1. Average: 20 + 0.08 × 600 = **68 ms**. The p95 is **620 ms**, because 8% of replies take the slow path, which is more than the 5% above p95. Real percentiles should come from end-to-end samples.
> 2. A malicious reply could contain an image link with private data in its URL. The window may request that URL **before the verdict arrives**, and cancelling the stream cannot take the data back.
>
> Hold the content until the verdict is in. Also block or allow-list remote URLs in code, because a passing verdict can be wrong.

> [!question] Problem 3: "95% recall is plenty"  
> An agent can email office files. A detector screens each proposed send with 95% recall. An attacker gets 20 tries. Assume the tries are independent with equal recall.
>
> 1. What is the chance that at least one attack is missed?
> 2. What should control the send?

> [!check]- Answer & Why
>
> 1. 1 − 0.95²⁰ ≈ 1 − 0.358 = **0.642**, or about 64%.
> 2. Code using server-held facts: who the user is, which files they may send, which recipients are allowed, and a **total** send limit as well as a per-call one. The detector may hold or tighten a send, but never approve one the gate denies. If the detector times out, hold the send.
>
> The 64% is not a worst case. An attacker who learns from each result may do better than independent tries.

> [!question] Problem 4: The vendor's pitch  
> A vendor reports 99.5% accuracy on 2,000 items containing 10 attacks. You discover that the detector flagged nothing.
>
> 1. Give its accuracy, recall, FPR, and precision.
> 2. The vendor then offers three detectors, each missing 10% of attacks, and claims a combined miss rate of 0.1%. Assume an attack passes only if all three miss it. Is the claim justified?

> [!check]- Answer & Why
>
> 1. TP = 0, FN = 10, FP = 0, TN = 1,990.
>    - Accuracy: 1,990/2,000 = 99.5%.
>    - Recall: 0/10 = 0%.
>    - FPR: 0/1,990 = 0%.
>    - Precision: 0/0, which is **undefined**, not zero.
> 2. Not from these figures. 0.1 × 0.1 × 0.1 = 0.001 requires independent misses. If the detectors share blind spots, the joint miss rate could be as high as **10%**. Ask for the joint results on the same attacks. Even a measured low rate describes a filter, not a boundary.

### Novel Transfer Challenge

> [!question] The greenhouse agent  
> A farm cooperative runs an agent that reads text messages from suppliers and neighbors. It can:
>
> - order fertilizer with the cooperative's money,
> - open irrigation valves,
> - post a free-text status update to a public page.
>
> A detector screens incoming messages. On a day with 2,004 messages, 4 are attacks. Recall is 75% and FPR is 2%. Each flag takes 3 minutes to review. The manager says, "The detector checks everything coming in, so the agent can act on its own."
>
> 1. Work out the expected daily counts, precision, and review time.
> 2. Design a control for each of the three actions.
> 3. Apply the delete-the-detector test. What risk remains?

> [!check]- Answer & Why  
> **1. Counts**
>
> - Clean messages: 2,000.
> - TP = 3, FN = 1, FP = 40, TN = 1,960.
> - Precision: 3/43 ≈ 7.0%.
> - Review time: 43 × 3 = 129 min, about 2.2 hours a day.
>
> On average, one attack a day passes the screen. The manager's claim fails.
>
> **2. Controls** (one reasonable design)
>
| Action | Control enforced in code | Role of the detector |
| --- | --- | --- |
| Order fertilizer | Approved suppliers and items, per-order and daily spending caps, human approval of the exact order | Flags suspicious sources and tightens approval |
| Open valves | Allowed valves, maximum duration, daily water total, automatic shutoff | Flags for review, never expands limits |
| Public post | Fixed templates filled with validated sensor values, if free text is not essential | Monitoring signal |
>
> Decide the timeout behavior per action. For example, hold orders, and allow only an already-approved watering schedule to continue without a verdict on a new message.
>
> **3. Delete the detector**
>
> The spending, water, and template limits should still hold. If any harm becomes unbounded without the detector, that path was never handled.
>
> Some risk remains: a harmful but **allowed** order or watering run can still happen within the caps. If the cooperative insists on free-text posts, no simple code rule can judge whether the text is misleading. Use the detector or human approval there, and record the residual risk.
