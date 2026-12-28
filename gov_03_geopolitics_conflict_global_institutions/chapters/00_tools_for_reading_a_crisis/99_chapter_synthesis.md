## Chapter 0 Synthesis: Tools for Reading a Crisis

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Anarchy: no higher enforcer"] --> B["No guaranteed remedy"]
    B --> C{"Who can and will make them?"}
    T["Dated timeline: actors, interests, capabilities"] --> O["Sort: observed, inferred, assumed"]
    T --> C
    L["Leverage: trade, sanctions, chokepoints"] --> C
    O --> R["Supported payoff rankings"]
    L -->|"changes costs"| R
    R --> G["Best responses: stable box or boxes, or none"]
    O --> S["Named event, time window and sign"]
    S --> P["Counts with base rate and false alarms"]
    C --> J["Dated judgment with stated assumptions"]
    G --> J
    P --> J
    J -->|"new evidence"| T
    L -->|"new routes and suppliers over time"| W["Less leverage"]
    W -->|"may change rankings"| R
```

### Side-by-Side Discrimination Table

| A vs B | Use A when | Use B when | Failure if confused |
| --- | --- | --- | --- |
| Anarchy vs chaos | Saying no higher enforcer exists | Describing actual disorder | Expecting constant war, or thinking rules never matter |
| Ruling vs enforcement | Saying what was decided | Saying who can and will compel it | Treating "illegal" as "will be stopped" |
| Capability vs decision | Listing what an actor can do | Showing what it has chosen to do | Reading a buildup as proof of attack |
| Statement vs fact stated | Recording who said what, and when | Independent evidence supports the content | Accepting a denial or threat at face value |
| Inferred vs assumed | Evidence plus a bridging assumption supports it | It has not yet been shown here | Presenting a guess as a finding, or calling it false |
| Best response vs mutually better result | Asking what one side does against a given choice | Comparing boxes for both sides | Expecting both to reach a good box because both prefer it |
| Sign given event vs event given sign | Asking how often past events showed the sign | Asking how often the sign was followed by the event | Flipping the direction and inflating the risk |
| Tariff vs sanction | Naming a tax on imports | Naming a deliberate restriction on a target | Treating every trade cost as punishment of a target |
| Exposure vs giving in | Measuring the unreplaced share | Judging the target's likely choice | Predicting surrender from dependence alone |

On the veto: a permanent member's abstention or absence does not count as a veto. [Wikipedia](https://en.wikipedia.org/wiki/United_Nations_Security_Council_veto_power)

### Interleaved Practice Set

All countries and figures below are invented.

> [!question] Problem 1: The border buildup  
> Satellite images dated 2 May show 30,000 Varo troops near Lenn. On 3 May, Varo's spokesperson calls it an exercise. A commentator says: "9 of the last 10 attacks had a buildup like this, so attack is 90% likely."
>
> In 200 comparable past cases, 10 ended in attack within 30 days. A buildup appeared in 9 of those 10, and in 38 of the 190 quiet cases.
>
> 1. What is observed, and what is not yet shown?
> 2. What share of buildups were followed by attack?
> 3. What is wrong with the commentator's figure?

> [!check]- Answer & Why
>
> 1. **Observed:** the images show troops at that place on 2 May, and the spokesperson said "exercise" on 3 May. **Not yet shown:** that it is an exercise, or that Varo plans to attack. The troops give a capability, not a decision.
> 2. $9 / (9 + 38) = 9 / 47$, about **19 in 100**, if these past cases are comparable. The base rate was 5 in 100.
> 3. The direction is flipped. "90% of attacks had a buildup" is not "90% of buildups bring attack." The commentator left out the 38 false alarms.
>
> The sign matters, raising the figure from about 5 to about 19 in 100, but attack still did not follow most buildups.

> [!question] Problem 2: The closed strait  
> A tribunal rules that Dessa must reopen a strait. Dessa refuses. A permanent member of the Security Council says it will veto any measure against Dessa. A coalition considers its own sanction. Treat the two choices as made at the same time, once. Ranks are (coalition, Dessa), with 4 best.
>
|  | Dessa reopens | Dessa keeps closed |
| --- | --- | --- |
| **Coalition sanctions** | (3, 1) | (2, 2) |
| **Coalition holds back** | (4, 3) | (1, 4) |
>
> 1. Find the stable box or boxes.
> 2. Is there a box both sides rank higher?
> 3. Does the veto end all pressure?
> 4. Dessa sells 80 units of exports in total, 60 of them to the coalition. The sanction stops all 60, and Dessa can redirect 45 elsewhere. What share of its total exports is unreplaced?

> [!check]- Answer & Why
>
> 1. Dessa keeps the strait closed against either choice (2 over 1, and 4 over 3). The coalition's best response to that is to sanction (2 over 1). The only stable box is **sanction and keep closed, (2, 2)**.
> 2. Yes. **Hold back and reopen, (4, 3)** is better for both. It is not stable, because Dessa would gain by switching to closed. The stable result is mutually worse.
> 3. No. It blocks that Security Council route. The coalition may still be able to act outside it, if it has enough strength and decides to use it.
> 4. $(60 - 45) / 80 = 15 / 80$, about **19%**. This measures exposure. It does not say whether Dessa will give in.

> [!question] Problem 3: Three reports
>
> - 3 March: Dessa's navy commander announces the strait is closed.
> - 4 March: Dessa's foreign ministry says all shipping is welcome.
> - 6 March: Analysts learn that on 1 March Dessa's president ordered fuel reserves filled.
>
> An aide writes: "On 6 March Dessa began preparing for a long closure, so its mixed messages are clearly a deliberate trick."
>
> Find the errors, then rewrite "Dessa is preparing for a long closure" using *Judgment / Seen / Assumes / Also fits*.

> [!check]- Answer & Why  
> **Errors**
>
> - **Dates:** the order was given on 1 March and discovered on 6 March.
> - **One mind:** the navy and the foreign ministry are different actors. The difference may reflect disagreement or poor coordination.
> - **Hidden inference:** "clearly a deliberate trick" claims intention without showing it.
>
> **Rewrite (one acceptable version)**
>
> - **Judgment:** Dessa may be preparing for a long closure.
> - **Seen:** A report that the president ordered reserves filled on 1 March, and the navy's announcement on 3 March.
> - **Assumes:** The report is accurate and the order was connected to a closure.
> - **Also fits:** Routine restocking, preparation for price rises, or caution about another disruption.

### Novel Transfer Challenge

> [!question] The river gates  
> Ostra is upstream of Mirel on a river. A panel has ruled that Ostra must keep water flowing. Ostra's exports leave through Mirel's port.
>
> - 8 June: Ostra's water minister says, "Not one drop will be withheld."
> - 10 June: Ostra's dam authority tests the gates.
>
> **Water:** Mirel uses 100 units, 90 from the river. Wells could replace 10 now. In five years, wells and new plants together could replace 60.
>
> **Past record:** In 1,000 comparable dry-season months, flow was cut within 60 days in 20. A gate test appeared in 16 of those 20, and in 98 of the other 980.
>
> **Ranks** (Ostra, Mirel), 4 best, chosen at the same time, once:
>
|  | Mirel keeps port open | Mirel closes port |
| --- | --- | --- |
| **Ostra releases water** | (3, 4) | (2, 3) |
| **Ostra withholds water** | (4, 1) | (1, 2) |
>
> Advisor A says: "The ruling and the denial mean we are safe." Advisor B says: "The test means they will cut."
>
> Write Mirel's assessment: judge both advisors, estimate the risk, say what the table predicts, and explain how leverage changes over time.

> [!check]- Answer & Why  
> **Advisor A is unsupported.** The ruling does not enforce itself. The denial shows what the minister said, not what Ostra will do. The dam authority's test must be read alongside it.
>
> **Advisor B overstates.** $16 / (16 + 98) = 16 / 114$, so about **14 in 100** gate tests were followed by a cut. The base rate was 2 in 100. The risk is well above usual, but most tests were not followed by a cut.
>
> **The table has no stable box.** Against an open port, Ostra prefers to withhold. Mirel then prefers to close. Against a closed port, Ostra prefers to release. Mirel then prefers to open, and the cycle restarts. This one-round tool gives no single prediction, and the ranks themselves still need support.
>
> **Leverage**
>
> - If the whole river flow stopped now, the unreplaced share of Mirel's water would be $(90 - 10) / 100 = 80\%$.
> - In five years, with the planned capacity, it would be $(90 - 60) / 100 = 30\%$.
> - Mirel's port gives it a response. Ostra's cost of cutting water stays low only if Mirel cannot or does not stop Ostra's exports.
> - Neither trade ties nor the ruling guarantees restraint.
>
> **Assessment:** Treat a cut within 60 days of 10 June as a real but minority risk, about 14 in 100 if the past months are comparable. Check why the gates were tested, who can order a cut, and whether Mirel would really close the port. Start replacement capacity now, because it takes time.
