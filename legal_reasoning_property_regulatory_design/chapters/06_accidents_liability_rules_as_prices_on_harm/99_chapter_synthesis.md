## Chapter 6 Synthesis: Accidents: Liability Rules as Prices on Harm

**The chapter in one sentence:** a liability rule influences behavior only through what people *expect to pay* when they choose how carefully, and how often, to act.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Injurer chooses care level and activity level"] --> R["Risk of harm"]
    V["Victim chooses own care and exposure"] --> R
    R --> H["Harm occurs"]
    H --> S{"Which liability rule applies?"}
    S -- "Negligence" --> N{"Duty owed and reasonable care breached?"}
    S -- "Strict liability" --> C{"Causation: did the breach or activity cause harm within its risk?"}
    N -- "No" --> L["Loss stays with the victim"]
    N -- "Yes" --> C
    C -- "No" --> L
    C -- "Yes" --> F{"Victim fault, assumed risk or valid waiver?"}
    F -- "Full bar" --> L
    F -- "Partial or no defense" --> B["Legal bill placed on injurer"]
    B --> E{"Claim brought and money reachable?"}
    E -- "Often not" --> P["Expected price is below expected harm"]
    E -- "Yes" --> Q["Expected price is closer to expected harm"]
    I["Insurance terms"] -.-> P
    I -.-> Q
    P -. "weaker signal for next choice" .-> A
    Q -. "stronger signal for next choice" .-> A
    F -. "shapes victim incentives" .-> V
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when asking... | Use the second when asking... | Failure mode |
| --- | --- | --- | --- |
| **Negligence** vs **strict liability** | Did the actor fall short of reasonable care? | Did this kind of activity cause the harm, even with care? | Calling any injury negligence, or letting care excuse strict liability |
| **Care level** vs **activity level** | *How carefully* is it done? | *How much* is it done? | Assuming careful conduct means the amount of it is worthwhile |
| **Breach** vs **causation** | Was the conduct unreasonable? | Did that shortfall make a difference to this harm? | "They were careless, so they pay" |
| **But-for cause** vs **foreseeable scope** | Would the harm have happened without the breach? | Is this the kind of risk that made the act careless? | Treating every but-for link as enough |
| **Contributory** vs **comparative fault** | Does any victim fault bar recovery? | Does the victim's share reduce recovery? | Forgetting that some comparative systems have cutoffs |
| **Assumed risk** vs **waiver** | Is the danger built into the activity? | Did this person sign away a claim, and is that legally allowed? | Treating a signature as unlimited, or binding someone who never signed |
| **Judgment-proof** vs **claim never brought** | Can the injurer pay? | Will anyone ask the injurer to pay? | Assuming a legal right equals money collected |
| **Legal bill** vs **expected price** | What does the rule say is owed? | What does the actor really expect to pay, and does it change with conduct? | Judging deterrence from the text of the rule alone |

### Interleaved Practice Set

All numbers are invented. Legal rules on fault, waivers and dangerous activities vary by place.

> [!question] 1. The hotel lobby  
> A hotel's lobby floor gets wet on rainy days. Monthly figures:
>
| Care level | Cost of care | Expected harm |
| --- | --- | --- |
| Nothing | 0 | 1,000 |
| Warning sign | 50 | 600 |
| Sign and mat | 200 | 300 |
| Sign, mat and full-time attendant | 700 | 150 |
>
> The hotel used only a sign. A guest hurrying through slipped and lost €10,000. A mat would probably have prevented the fall, and the guest is found 30% at fault.
>
> What can the guest recover under pure comparative fault? Under contributory fault?

> [!check]- Answer & Why  
> **€7,000 under pure comparative fault, and nothing under contributory fault.**
>
> - **Duty:** the hotel controls the lobby.
> - **Breach:** the mat costs 150 extra and removes 300 of expected harm, so it was required. The attendant costs 500 extra and removes only 150, so it was not.
> - **Check:** total costs are 1,000, 650, **500** and 850. Sign and mat is lowest.
> - **Causation and harm:** the mat would probably have prevented this fall.
> - **Victim fault:** $10{,}000 \times (1 - 0.3) = 7{,}000$.
>
> If the guest would have fallen even with a mat, the claim based on the missing mat fails, whatever the hotel's carelessness.

> [!question] 2. The quarry's fourth day  
> A quarry's blasting counts as unusually dangerous. It already uses reasonable care, but each blasting day still carries 400 of expected harm. The extra benefit to the quarry of each weekly blasting day, after paying for care, is 900, 600, 450 and 200.
>
> How many days will it blast under (a) negligence, (b) strict liability with full payment, and (c) strict liability where it expects to pay only 40% of harm? Assume care stays the same in all three.

> [!check]- Answer & Why  
> **(a) 4 days. (b) 3 days. (c) 4 days.**
>
> - **(a)** A careful quarry pays nothing for leftover harm. Every day has a positive benefit to it.
> - **(b)** Each day now costs 400. The fourth day brings only 200, so it is dropped.
> - **(c)** The expected bill is $0.4 \times 400 = 160$. The fourth day brings 200, so it returns.
>
> The fourth day is worth 200 but causes 400 of expected harm. Strict liability discourages it only if enough of that price reaches the quarry. In real life, care might also fall in (c).

> [!question] 3. The unlocked fuel drum  
> A depot leaves a fuel drum beside an open gate, in an area where teenagers are known to light fires. The *only* reason this is careless is the fire risk. Does the carelessness support liability in each case?
>
> - (a) Teenagers ignite the drum and a neighbor's shed burns.
> - (b) A worker stubs a toe on the drum.
> - (c) An arsonist burns the shed with his own petrol, never touching or relying on the drum or open gate.

> [!check]- Answer & Why
>
> - **(a) Likely yes**, if the other elements are proved. The teenagers' act is the very risk the depot should have guarded against, so it need not break the chain.
> - **(b) No.** Without the drum there would be no stubbed toe, so but-for cause exists. But a stubbed toe is outside the fire risk that made the conduct careless.
> - **(c) No.** The shed would have burned anyway, so but-for cause fails.
>
> A later person's act is not automatically a chain-breaker, and a careless act does not make someone pay for every nearby harm.

> [!question] 4. The mover's discount  
> A moving company can pay any claim against it. A precaution costs 300 a year and cuts expected customer harm from 2,000 to 1,200. Only half of the harm ever results in a paid claim.
>
> Does the company take the precaution (a) uninsured, (b) with full insurance at a fixed premium, or (c) with full insurance that gives a 250 discount for taking it? Assume liability applies to all this harm and there are no other consequences, such as reputation.

> [!check]- Answer & Why  
> **(a) Yes. (b) No. (c) No.**
>
> The precaution is worthwhile overall: it costs 300 and removes 800 of expected harm.
>
> - **(a)** The expected bill falls from 1,000 to 600. Saving 400 is worth paying 300.
> - **(b)** The company pays the same premium either way, so the precaution only costs it money.
> - **(c)** It would pay 300 to save 250.
>
> A discount above 300 would change the choice. Because the insurer's expected claims fall by 400, it has room to offer one, ignoring its other costs.

### Novel Transfer Challenge

> [!question] The delivery drones  
> A small start-up delivers medicine by drone. Its reachable assets are €50,000. A serious injury to a passerby would cost €500,000. A drone parachute costs €6,000 a year and cuts the yearly chance of such an injury from 4% to 1%. The firm is uninsured. Assume claims are always brought and proved.
>
> 1. Does reasonable care require the parachute?
> 2. Will the firm fit it under negligence? Under strict liability?
> 3. A law imposes strict liability and requires €500,000 of insurance. The premium equals expected claims. What happens?
> 4. A faulty latch drops a parcel through a skylight. A parachute would have made no difference. Does its absence make the firm liable for the skylight?
> 5. The firm's app makes customers waive injury claims. Does that stop an injured passerby who never used the app?

> [!check]- Answer & Why  
> **1. Yes.** Expected harm falls from $0.04 \times 500{,}000 = 20{,}000$ to $0.01 \times 500{,}000 = 5{,}000$. The parachute removes 15,000 for a cost of 6,000.
>
> **2. No under both, if money is the only motive.** The most the firm can lose is 50,000.
>
| Rule | Cost without parachute | Cost with parachute |
| --- | --- | --- |
| Negligence | $0.04 \times 50{,}000 = 2{,}000$ | 6,000 |
| Strict liability | 2,000 | $6{,}000 + 500 = 6{,}500$ |
>
> The firm is judgment-proof for most of the loss, so either rule sends too weak a price.
>
> **3. It fits the parachute.** Without it, the premium is 20,000. With it, the total is $6{,}000 + 5{,}000 = 11{,}000$. This works because the premium tracks conduct, which requires the insurer to be able to observe it. A fixed premium would give no saving for fitting the parachute. A firm that cannot cover the premium might also fly less or stop, so activity level changes too.
>
> **4. No, not on that basis.** The missing parachute is not a but-for cause. The latch fault needs its own analysis under negligence or whatever strict rule applies.
>
> **5. No.** A customer's waiver does not surrender a stranger's claim. The passerby also did not accept the risk just by walking down a street.
>
> **The synthesis:** finding the worthwhile precaution is only the first step. You also need to ask whether the rule, the collection of claims and the insurance terms give the decision-maker a reason to take it. Money paid afterward may still not fully repair a serious injury.

**Carry forward:** when liability sends too weak a price, what could act *before* the harm, such as a safety rule, a license, an inspection or an insurance requirement?
