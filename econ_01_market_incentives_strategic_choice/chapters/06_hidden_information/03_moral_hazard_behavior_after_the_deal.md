## Moral Hazard: Behavior After the Deal

### Advance Organizer

**Where this fits:** Chapter 6 is about deals where one side knows something the other does not. This unit moves the missing information from *before* the deal to *after* it.

**The problem it solves:** A contract changes who pays when something goes wrong. That can change how carefully people act, even though the people themselves stay the same.

Two refreshers:

- **Paying for Performance (ch05.it06):** when a boss cannot watch effort directly, the pay rule determines how much of the result the worker gains or loses, and so what the worker does.
- **The Used Motorbike Nobody Trusts (ch06.it01):** when a seller knows a hidden fact about quality, wary buyers lower their offers, good sellers leave, and the market can unravel.

**Working assumptions:** All numbers are invented for teaching. Each insurance contract lasts one year, and its **premium** (the price paid for insurance) exactly covers the insurer's expected payouts, with no office costs or profit.

> [!question] Entry Prediction  
> Rina owns a motorbike worth $1,000. Chaining it properly costs her $30 a year in money and hassle. The yearly chance of theft is 10% without the chain and 4% with it.
>
> An insurer offers to pay the **full** $1,000 if the bike is stolen, and cannot check whether she chains it.
>
> Predict: (1) Will Rina still use the chain? (2) What happens to the premium? (3) Is she cheating anyone?

> [!check]- Answer & Why
>
> 1. **No**, if she weighs only her own costs and benefits. The chain still costs her $30, but now protects her from no money loss.
> 2. It must be **$100** (10\% of $1,000), not $40 (4\% of $1,000), because the insurer has to price the behavior the contract produces.
> 3. **No.** She has told no lie and broken no rule. The contract moved the benefit of her care to someone else.

### Intuition to Formalism

#### Step 1: Rina without insurance

Use marginal reasoning: compare what the chain **adds** in benefit with what it **adds** in cost.

1. The chain lowers the theft chance from 10% to 4%, a drop of 6 percentage points.
2. Rina bears the whole $1,000 loss, so the drop is worth $0.06 \times 1000 = 60$ to her, on average.
3. The chain costs $30.
4. Since $60 exceeds $30, **she chains the bike**.

#### Step 2: Rina with full insurance

1. The theft chance still falls by 6 points if she uses the chain.
2. Her own money loss from theft is now zero, so the benefit to her is $0.06 \times 0 = 0$.
3. The chain still costs $30.
4. Since zero is less than $30, **she skips the chain**.

The bike can still be stolen. The loss has only moved to the insurer, who recovers it through the premium.

#### Step 3: Count what is destroyed

Treat a stolen bike as value lost (stripped and wrecked). Compare the yearly cost on average:

| Situation | Expected theft loss | Cost of care | Total |
| --- | --- | --- | --- |
| Rina chains the bike | $40 | $30 | **$70** |
| Rina does not | $100 | $0 | **$100** |

Full insurance wastes $30 a year on average. A precaution that prevents $60 of loss for $30 of effort goes undone.

#### Step 4: Name what happened

- **Hidden action:** something one side does that affects the other side's costs or gains, and that the other side cannot see or prove. Here, whether Rina chains the bike.
- **Moral hazard:** the change in behavior that happens when a deal shields someone from the results of a hidden action. Here, she stops chaining because the insurer now bears the loss.

The name sounds like an accusation, but the idea is about incentives.

#### Step 5: The general rule

Let $\Delta p$ be how much care lowers the chance of the bad event, $c$ the cost of care, $L$ the full loss, and $L_{own}$ the part of the loss the actor pays.

The actor takes care when:

$$
\Delta p \times L_{own} \geq c
$$

Care is worth taking for everyone combined when:

$$
\Delta p \times L \geq c
$$

Moral hazard causes waste when the second is true but the first is false:

$$
\Delta p \times L_{own} < c \leq \Delta p \times L
$$

This is the gap between the private and social margin again. Part of the benefit of Rina's care now lands on someone else.

```mermaid
flowchart TD
    A["Contract covers more of the loss"] --> B["Actor pays less of it"]
    B --> C["Care is worth less to the actor"]
    C --> D["Care stops if its benefit falls below its cost"]
    D --> E["Bad events become more likely"]
    E --> F["Payouts rise"]
    F --> G["Premium rises for buyers"]
```

### First-Principles Mechanism & Misconceptions

#### Why it happens

Three conditions work together:

1. **The action matters.** It changes the chance or size of a loss.
2. **The action is hidden.** The contract cannot depend on it.
3. **The actor is shielded.** Someone else bears at least part of the result.

The outcome alone does not reveal the action. A chained bike is still stolen 4% of the time, so a theft does not prove that Rina was careless.

#### The market failure

Both sides would gain from this deal: "full coverage for $40, and Rina chains the bike." She would pay $70 in total instead of $100 and face no sudden loss.

But after paying $40, she still does better by skipping the chain. The insurer cannot check, so it cannot safely offer that price. A useful trade is lost.

#### Boundary conditions

- **Care can survive insurance.** If theft also costs Rina weeks without transport, she still bears part of the loss. She may keep chaining if avoiding that trouble is worth enough.
- **Some events cannot be influenced.** If nothing the insured person does changes the chance or size of the loss, there is no moral hazard.
- **More risky behavior needs a response to the contract.** Someone who was never going to take care, with or without insurance, has not changed behavior because of it.

**Evidence:** In the RAND Health Insurance Experiment, run in the United States from the 1970s into the 1980s, people who paid most of their medical bills up to a yearly limit spent roughly 30% less than people with free care. Using more care when it is free is also called moral hazard, even when every visit is honest. Some of that extra care can be valuable, so more use is not automatically waste.

#### Misconception 1: "Moral hazard just means dishonesty"

> [!question] Predict  
> Suppose Rina tells the truth on every form and never files a false claim. Can moral hazard still occur?

> [!check]- Answer & Why  
> **Refute:** Yes. She skips the chain because its money benefit to her has vanished. No lie is needed.
>
> **Repair:** Ask "Who pays for the consequences of this choice, and can they see it?" Faking a theft is fraud, a different act. Moral hazard can happen among entirely honest people.

#### Misconception 2: "Adverse selection and moral hazard are the same"

```mermaid
flowchart LR
    T["Hidden trait<br/>true before the deal"] -->|"affects who buys"| C["Contract signed"]
    C -->|"affects what they do"| H["Hidden action<br/>chosen after the deal"]
    T -.- S["Problem: adverse selection"]
    H -.- M["Problem: moral hazard"]
```

> [!question] Predict  
> A law requires every rider to buy full theft insurance. Which problem does this reduce: careless or high-risk riders being overrepresented among buyers, or riders skipping the chain?

> [!check]- Answer & Why  
> **Refute:** It reduces only the first. With everyone required to buy, low-risk riders cannot leave the risk pool. It does nothing to make chaining worthwhile, and newly covered riders may now stop.
>
> **Repair:** Adverse selection is about **who enters** the deal. Moral hazard is about **what they do once covered**. A fix for one can leave the other untouched or worsen it.

#### Would competition solve it?

> [!question] Predict  
> Ten insurers compete for Rina. None can see the chain. Will one profitably offer full coverage for $40?

> [!check]- Answer & Why  
> No. Its full-coverage buyers would have no money reason to chain, so it would pay $100 on average while collecting $40. Competition can squeeze profit, but it does not reveal hidden actions.

### Deductibles and Monitoring

The insurer has two basic tools: make Rina bear part of the loss, or observe what she does.

#### Worked example: deductibles

A **deductible** is the part of a loss that the insured person pays before insurance pays the rest. With a $600 deductible, a $1,000 theft costs Rina $600 and the insurer $400.

1. Her benefit from chaining becomes $0.06 \times 600 = 36$.
2. Since $36 exceeds the $30 cost, she chains.
3. The theft chance is therefore 4%.
4. The premium is $0.04 \times 400 = 16$.

The smallest deductible that keeps her careful solves $0.06 \times D = 30$, so $D = 500$. At exactly $500 she is indifferent, and we assume she chains.

| Deductible | Chains? | Premium | Her expected theft cost | Chain cost | Expected total |
| --- | --- | --- | --- | --- | --- |
| $0 | No | $100 | $0 | $0 | $100 |
| $300 | No | $70 | $30 | $0 | $100 |
| $600 | Yes | $16 | $24 | $30 | $70 |
| $1,000 (no coverage) | Yes | $0 | $40 | $30 | $70 |

A $300 deductible only shifts money around, because it is too small to change the choice.

Why buy the $600 plan when no insurance has the same average cost? Many people will accept a predictable payment to avoid a large sudden loss. The plan limits Rina's loss after theft to $600, plus what she already paid. The trade-off is **more protection versus a stronger reason to take care**.

#### Worked example: monitoring

**Monitoring** means gathering information about the action so the contract can depend on it.

Suppose a sensor costs $10 a year and reliably records whether the bike was chained. The insurer pays in full only if it was.

1. Without the chain, Rina bears an expected loss of $0.10 \times 1000 = 100$.
2. With the chain, she bears no theft loss and pays $30 for care.
3. She therefore chains.
4. Her total is a $40 premium, plus $10 for the sensor, plus $30 of care: **$80**.

This costs $10 more on average than the $600 deductible, but removes the $600 exposure for a rider who chains. A sensor costing more than $30 would make this plan more expensive than unmonitored full coverage on average, although it would still prevent some thefts.

Real monitoring can be inaccurate, expensive or intrusive. Those costs belong in the comparison.

#### Faded example

> [!question] Your turn  
> A phone screen repair costs $200. Careful handling costs the owner $12 a year in hassle. It lowers the yearly chance of one break from 20% to 10%.
>
> 1. Care prevents an expected loss of $0.10 \times 200 = 20$, so it is worth its $12 cost. (Done for you.)
> 2. Does the owner take care with a $50 deductible?
> 3. What is the smallest deductible that produces care?
> 4. With a $150 deductible, what is the premium?

> [!check]- Answer & Why  
> 2. **No.** The private benefit is $0.10 \times 50 = 5$, below 12.  
> 3. **$120**, from $0.10 \times D = 12$. Below this, the owner keeps too little of the loss to justify the effort.  
> 4. **$5.** The owner takes care, so the break-chance is 10\%, and the insurer pays $200 - 150 = 50$. Thus $0.10 \times 50 = 5$.

### Contrasting Cases

| Case | What is hidden? | When is it determined? | Diagnosis |
| --- | --- | --- | --- |
| An hourly delivery rider uses a company motorbike and hits potholes faster because the firm pays repairs | How carefully they ride | After hiring | **Moral hazard** |
| A borrower receives a loan for a food stall, then puts it into a much riskier venture that the lender cannot observe | Use of the money | After lending | **Moral hazard:** the borrower gets the upside, while the lender shares the downside |
| People who already know they often drop phones are more likely to buy screen insurance | Their existing habit | Before buying | **Adverse selection** |
| A traveller insures against a storm delaying a flight | Nothing they do changes the storm | Not applicable | **Non-example:** no action affecting this risk |
| A landlord under rent control visibly stops repainting | Nothing: the tenant can see the paint | After the cap | **Non-example:** an incentive to cut quality, but no hidden action |

The phone habit shows why timing needs care. A habit that already exists and drives the purchase is selection. A person becoming rougher **because** they are now covered is moral hazard. One market can have both.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why full coverage can reduce care. Give the three required conditions and the actor's decision rule.

> [!check]- Answer & Why  
> The action must affect the loss, be hidden from the other side, and have consequences that the actor is partly shielded from. The actor takes care if $\Delta p \times L_{own} \geq c$. Coverage lowers $L_{own}$, so care can stop being worth its cost to the actor even when it remains worthwhile overall.

> [!question] 2. Discrimination  
> Classify each: (a) a person who already knows their roof leaks buys repair coverage that the insurer cannot inspect for; (b) a covered renter starts leaving windows open during rain, unseen by the insurer; (c) a driver deliberately stages a crash to claim money.

> [!check]- Answer & Why
>
> - **(a) Adverse selection:** the hidden condition existed before the deal and motivated the purchase.
> - **(b) Moral hazard:** coverage weakens the reason to prevent damage through a hidden action.
> - **(c) Fraud:** the driver creates a false claim of an accident. It involves hidden action, but it is deliberate deception, and moral hazard does not require that.

> [!question] 3. Novel transfer: a new pricing policy  
> A scooter rental firm charges renters for damage. A damaging incident costs $200. Careful riding costs $6 per rental in extra time and lowers the chance of damage from 5% to 1%.
>
> The firm introduces an optional "pay nothing for damage" add-on. It cannot observe riding.
>
> Diagnose the riding response, the break-even add-on price, the likely buyers, and a deductible that would restore care.

> [!check]- Answer & Why
>
> - **Before:** care is worth $0.04 \times 200 = 8$ to the renter, above its $6 cost, so they ride carefully.
> - **With the add-on:** the money benefit of care to the renter is zero, so they ride faster. This is moral hazard.
> - **Price:** it must cover at least $0.05 \times 200 = 10$, not the careful rider's 2.
> - **Buyers:** riders who already know they are rough have extra reason to buy. That is adverse selection, and it could push the needed price above $10.
> - **Deductible:** $0.04 \times D \geq 6$, so at least $150, assuming the same numbers apply to the buyers.
> - **Second-order effect:** a higher add-on price can drive away lower-risk renters, raising the average risk of those left and starting a premium spiral.

> [!question] 4. Spiral link: Paying for Performance  
> A delivery firm switches from hourly pay, with all repairs covered, to pay per delivery, with riders paying part of each repair. Which incentive improves, and which new problem could appear?

> [!check]- Answer & Why  
> Paying part of repairs works like a deductible: the rider now gains more from protecting the bike. But pay per delivery also rewards speed, which can work against that incentive and worsen safety. This is **multitasking distortion**: the measured task, deliveries, gets attention at the expense of harder-to-measure care. The net effect on damage depends on which incentive is stronger. The rider also carries more risk and may require higher expected pay to accept the job.

### Retention Anchors

**Primitives**

- **Hidden action:** a consequential choice the other side cannot see or prove.
- **Moral hazard:** protection from consequences changes that hidden behavior.
- **Deductible:** the insured person keeps part of the loss.
- **Monitoring:** the contract gains information about the action.

**Causal edges**

- More coverage → smaller private benefit from care → possibly less care.
- Less care → more expected loss → higher break-even premium.
- Larger deductible → stronger reason for care, but less protection.
- Better monitoring → terms can depend on action, at some cost.

**Refuted**

- "It requires dishonesty." Honest people respond to incentives too.
- "It is adverse selection." Selection concerns who joins; moral hazard concerns what they do afterward.
- "Competition will fix it." Competitors face the same information gap.

**Diagnostic question:** *After the deal, who chooses, who pays, and who can see?*

**Next:** ch06.it04 asks how people can reveal or draw out information that the other side lacks.
