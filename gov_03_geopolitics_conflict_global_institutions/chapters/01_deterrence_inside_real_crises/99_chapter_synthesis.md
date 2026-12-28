## Chapter 1 Synthesis: Deterrence Inside Real Crises

**Labels:** **[Verified]** means checked against a linked source for this sheet. **[Inference]** means my synthesis or extension. **[Unverified]** means carried from a unit without rechecking. All numbers in the practice problems are invented.

**Notation correction [Inference]:** the unit anchors reuse letters. "W" means *waiting* in the calculation unit, but the threshold formulas need a separate unopposed-win payoff. The Korea and Falklands anchor uses "R", which I read as the resisted result. This sheet uses:

| Symbol | Meaning |
| --- | --- |
| $S$ | Payoff from waiting (status quo) |
| $V$ | Payoff from acting unopposed |
| $F$ | Payoff from acting and being fought |
| $p$ | Challenger's belief that the defender will fight |
| $A = pF + (1-p)V$ | Expected payoff from acting |
| $p^* = G/(G+L)$ | Threshold, where $G = V - S$ and $L = S - F$ |

This threshold assumes $V > S > F$. In the denial and punishment test, $G$ means something different: the **whole value of the prize**.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Date the status quo; list actors, options and stakes"] --> B{"If the target does nothing, is the demand met?"}
    B -->|Yes| C["Deterrence: do not start"]
    B -->|No| D["Compellence: change course by a deadline"]
    C --> E["Challenger compares acting with waiting"]
    D --> F["Target compares holding out with complying"]
    G["Denial: lower chance of success or raise fighting cost"] --> E
    H["Punishment: a price the target believes it may pay"] --> E
    I["Worse status quo"] -->|raises| J["Belief needed to stop the challenger"]
    K["Cost of visible reversal"] -->|raises| L["Belief needed to make the target comply"]
    X["Face-saving exit"] -->|lowers| K
    E --> M{"Is belief above the threshold?"}
    F --> M
    J --> M
    L --> M
    M -->|Yes| N["Target holds back or complies"]
    M -->|No| O["Target acts or refuses"]
    O --> P["Diagnose: unclear commitment, misjudged resolve, unacceptable status quo"]
    Q["Accidents, third parties, new records"] -.->|limit the model| M
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A: Deterrence / B: Compellence** | Doing nothing satisfies the demand | Doing nothing refuses the demand | Classifying by the threatener's motive |
| **A: Denial / B: Punishment** | The threat blocks the prize or raises fighting cost | The threat adds a price even if the prize is taken | Assuming a bigger penalty is always more believable |
| **A: $p$ / B: $p^*$** | Describing what the challenger believes | Calculating what belief would be needed | Calling a threat "credible" with no payoffs stated |
| **A: Lower $F$ / B: Lower $S$** | Fighting looks worse, so deterrence gets easier | Waiting looks worse, so deterrence gets harder | Treating all pressure on a rival as deterrent |
| **A: Unclear commitment / B: Misjudged resolve** | The defender left its intention open | The challenger underrated the intention, whether or not it was clearly stated | Inferring what was believed from what was said |
| **A: Deterrence worked / B: No attack occurred** | Evidence shows the threat changed the choice | You only observe that nothing happened | Crediting the threat when the challenger never meant to act |

### Interleaved Practice Set

> [!question] 1. The defences and the sanctions  
> A challenger has $S = 40$, $V = 70$, $F = 20$ and believes $p = 0.5$.  
> (a) Does it act?  
> (b) The defender builds known defences, so $F = 5$. What changes?  
> (c) The defender then adds harsh sanctions that apply even if the challenger waits, so $S = 25$. What happens?

> [!check]- Answer & Why  
> **(a)** $p^* = 30/(30+20) = 0.60$. Since $0.5 < 0.6$, it **acts** ($A = 45 > 40$).
>
> **(b)** $p^* = 30/(30+35) \approx 0.46$. Now it **holds back** ($A = 37.5 < 40$). Denial worked without changing the belief.
>
> **(c)** $p^* = 45/(45+20) \approx 0.69$. It **acts** ($37.5 > 25$).
>
> **Why:** pressure deters when it is conditional on the act. A penalty paid either way can make waiting less attractive. Here the sanctions leave $F$ at 5, as a stated assumption.

> [!question] 2. Two reefs, two demands  
> Country N occupies Reef 1 and has not touched Reef 2. Country S says: "Leave Reef 1 within ten days, and do not occupy Reef 2."  
> For N, holding out unopposed is worth 60, quiet compliance 40 and a fight 10.  
> (a) Classify each demand.  
> (b) Find the threshold for leaving Reef 1 if visible retreat costs an extra 10.  
> (c) What if an exit cuts that cost to 5?

> [!check]- Answer & Why  
> **(a)** Leaving Reef 1 is **compellence**, because sitting still refuses it. Staying off Reef 2 is **deterrence**.
>
> **(b)** Compliance is now worth 30. So $G = 30$, $L = 20$ and $p^* = 0.60$. Without the retreat cost it would be 0.40.
>
> **(c)** Compliance is worth 35. So $G = L = 25$ and $p^* = 0.50$.
>
> **Why:** the exit reduces the belief S needs to create. **[Verified]** In Cuba, Kennedy's approach on 27 October paired a public-letter non-invasion offer with private assurances that US missiles would leave Turkey. **[Inference]** This made withdrawal easier to accept. [nsarchive.gwu.edu](https://nsarchive.gwu.edu/nsa/cuba_mis_cri/moment.htm)

> [!question] 3. Which upgrade?  
> An attacker values an island at $G = 100$, has success chance $s = 0.8$ and fighting cost $C = 30$. The threatened penalty is $P = 100$, believed with chance $r = 0.2$.  
> Compare: (a) doubling $P$; (b) known defences that cut $s$ to 0.4; (c) the same defences kept secret.

> [!check]- Answer & Why  
> **Now:** $80 - 30 - 20 = 30$, so attack.
>
> **(a)** $80 - 30 - 40 = 10$. Still attack, even if the bigger threat is believed just as much.
>
> **(b)** $40 - 30 - 20 = -10$. Deterred.
>
> **(c)** If the attacker still thinks $s = 0.8$, its choice is unchanged. It attacks.
>
> **Why:** denial also lowers the belief punishment needs, from $r^* = 0.5$ to $r^* = 0.1$. A capability shapes the decision only through what the attacker knows or suspects.

> [!question] 4. Did a speech cause a war?  
> A student writes: "Acheson's January 1950 speech left South Korea out of the US defence perimeter. North Korea attacked in June. So the speech caused the war." What is missing?

> [!check]- Answer & Why  
> **[Verified]** The omission is real, but historians still debate how much it mattered. The communist leaders also had many other reasons to doubt the US commitment.  
> [cfr](https://www.cfr.org/blog/did-dean-acheson-unintentionally-encourage-start-korean-war)  
> **What is missing [Inference]:**
>
> - Evidence that decision-makers read the speech **and** changed their estimate because of it.
> - Rival explanations, such as a shift in the military balance or in Soviet and Chinese calculations.
> - Separate judgements for Stalin, Kim and Mao.
> - A statement of what would change your mind.
>
> **Why:** order in time is consistent with causation but does not establish it.

### Novel Transfer Challenge

> [!question] The river gates  
> Upstream state Oru may close a dam to force concessions from downstream state Vell.
>
> - Value of the concessions: $G = 100$
> - Chance closure wins them: $s = 0.7$
> - Lost power revenue from closure: $C = 10$
> - Vell's threatened penalty: $P = 120$, believed with $r = 0.3$
> - Waiting is worth 0
>
> A third state, Marr, lies farther downstream.
>
> 1. Does Oru close the gates?
> 2. Vell builds known reservoirs, cutting $s$ to 0.3. Now?
> 3. A drought threatens Oru's government, so waiting is worth $-30$. Now? What belief $r$ would restore deterrence?
> 4. Oru closes the gates. Vell says, "Reopen by Friday." What kind of demand is this, and what would you add to it?
> 5. What might the calculation miss?

> [!check]- Answer & Why  
> **[Inference] Extension:** the unit test compares acting with zero. More generally, Oru is deterred when $s \times G - C - r \times P < S$.
>
> 1. $70 - 10 - 36 = 24 > 0$. Oru **closes**.
> 2. $30 - 10 - 36 = -16 < 0$. Oru is **deterred** by denial added to the existing punishment threat.
> 3. $-16 > -30$. Oru **closes**, although closing still has a negative value. It is the less bad option. Deterrence requires $20 - 120r < -30$, so $r > 0.42$ (rounded).
> 4. It is **compellence**. Add a face-saving exit, such as a jointly announced water-sharing schedule with drought relief. Relief helps with the pressure behind the act, while the schedule can lower the cost of visible reversal.
> 5. Marr has its own stakes and options. A local operator might close gates without orders. Oru may not believe the reservoirs work. The drought payoff and $r$ are assumptions that new evidence could overturn.
>
> **Why:** a threat that was enough before the drought can fail afterward with no change in Vell's strength or Oru's belief.

**Final routine [Inference]:** date the baseline → run the sit-still test → compare the target's options → ask what it knows and believes → look for who and what your model left out.
