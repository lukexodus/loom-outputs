## The Reservoir That Flooded a Mine: Strict Liability

### Advance Organizer

In *The Unattended Barge* you weighed the burden of a precaution ($B$) against the expected harm ($P \times L$, chance times size). A person who skips a precaution worth taking has been careless and pays. That rule is called **negligence**.

This unit adds a second rule, under which you can take every reasonable precaution and still pay. The problem it addresses is this: **some accidents happen even when nobody does anything unreasonable. Who should pay for those, and how does the answer change behavior?**

| Where you are | Question the rule asks |
| --- | --- |
| Previous unit: negligence | Did you take reasonable care? |
| **This unit: liability without carelessness** | Did your activity cause the harm? |
| Next unit | What if the injured person's own conduct matters too? |

Throughout this unit, assume the injured neighbor can do nothing to change the risk.

> [!question] Entry Prediction  
> A mill owner wants water reservoirs on his land. Below a neighbor's side of the ground lies a working coal mine. A reservoir might break into it.
>
> Compare Rule N ("pay only if you were careless") with Rule S ("pay for any flood you cause").
>
> 1. Under which rule will he take more care with **each reservoir**?
> 2. Under which rule will he build **more reservoirs**?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why
>
> 1. In the basic model, **neither**. If the court sets the standard of care correctly and enforces it, both rules lead to the same precautions.
> 2. **Rule N.** A careful owner pays nothing for the floods that still happen, so each extra reservoir looks cheaper to him than it really is.
>
> If you answered "Rule S" to question 1, you hold a very common view. The worked examples below test it.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete case

This is *Rylands v Fletcher*, decided finally in England in 1868. Rylands paid contractors to build a reservoir to supply his mill. They found old coal shafts, loosely filled with soil, that connected to Fletcher's mine, and did not block them. Rylands had no way of knowing about them. The water broke through the shafts and flooded the mine, causing £937 of damage. [Wikipedia](https://www.wikipedia.org/wiki/Rylands_v_Fletcher)

<!-- tapestry-visual:start id=ch06.it03.v1 -->
![Cross-section showing water leaving a reservoir, dropping through old soil-filled shafts, and flowing through passages across a property boundary into a coal mine.](Attachments/ch06_it03_v1.jpg)
*The hazard lay under the reservoir, and the harm landed across the property boundary.*
<!-- tapestry-visual:end id=ch06.it03.v1 -->

The contractors had been careless, but Rylands himself had not. The first court sided with Rylands. Two higher courts held him liable anyway. In substance, someone who brings onto his land, for his own purposes, a thing likely to do damage if it escapes must "keep it in at his peril." The highest court also stressed that this was not an ordinary, natural use of the land.

The **holding** is that Rylands answered for the escape without any carelessness of his own. Hiring the work out did not move the risk off him.

This is **strict liability**: you pay for harm your activity causes, even if you took reasonable care. "Strict" means that carefulness is no defense. It does not mean the activity is banned.

```mermaid
flowchart TD
    A[Activity causes harm] --> B{Which rule applies?}
    B -->|Negligence| C{Reasonable care taken?}
    C -->|No| D[Actor pays]
    C -->|Yes| E[Injured neighbor bears the loss]
    B -->|Strict liability| D
```

The two rules differ on one branch: **harm that happens despite reasonable care**.

#### Step 2: Worked example on how carefully

The numbers below are invented for teaching and are not from the case. A flood costs $L$ = £100,000. Each row adds one precaution to the row above. All figures are per reservoir per year.

| Care taken | Total care cost $B$ | Floods per 100 reservoir-years | Expected harm $P \times L$ | $B + P \times L$ |
| --- | --- | --- | --- | --- |
| None | £0 | 10 | £10,000 | £10,000 |
| + seal visible shafts | £2,000 | 4 | £4,000 | £6,000 |
| **+ line the floor** | **£3,500** | **2** | **£2,000** | **£5,500** |
| + deep survey | £6,000 | 1 | £1,000 | £7,000 |

**Find reasonable care one step at a time.**

1. Sealing costs £2,000 and removes £6,000 of expected harm. Take it.
2. Lining costs £1,500 more and removes £2,000 more. Take it.
3. The survey costs £2,500 more and removes only £1,000 more. Skip it.

So reasonable care means sealing and lining. Even then, 2 floods per 100 reservoir-years remain.

**Now ask what the owner himself pays at each level.** A court applying negligence treats "seal and line" as the required standard.

| Care taken | Owner's cost under negligence | Owner's cost under strict liability |
| --- | --- | --- |
| None | £10,000 | £10,000 |
| Seal | £6,000 | £6,000 |
| **Seal and line** | **£3,500** | **£5,500** |
| Seal, line, survey | £6,000 | £7,000 |

The cheapest row is the same under both rules. The owner seals and lines either way. Only the size of his bill differs: £2,000, exactly the expected harm that reasonable care leaves behind.

#### Step 3: Worked example on how often

Now the owner chooses **how many** reservoirs to run. Each extra one earns him less than the one before. Assume each carries the same risk and the expected harms add up.

| Reservoir | Its yearly benefit | Build under negligence? (price £3,500) | Build under strict liability? (price £5,500) | Joint gain (benefit − £5,500) |
| --- | --- | --- | --- | --- |
| 1st | £12,000 | Yes | Yes | +£6,500 |
| 2nd | £8,000 | Yes | Yes | +£2,500 |
| 3rd | £5,000 | Yes | **No** | −£500 |
| 4th | £4,000 | Yes | **No** | −£1,500 |

1. **Negligence:** he builds 4, each one carefully. The joint gain for owner and neighbor together is $6{,}500 + 2{,}500 - 500 - 1{,}500 = 7{,}000$ pounds.
2. **Strict liability:** he builds 2, each one carefully. The joint gain is £9,000.
3. **Why:** the 3rd reservoir earns £5,000 but costs £5,500 once the neighbor's risk is counted. Under negligence the owner never sees that last £2,000.

#### Step 4: Your turn (faded example)

> [!question] The quarry  
> A quarry uses explosives beside some houses. Reasonable care costs £400 per blast. Even with that care, expected harm to the houses is £900 per blast. The 1st to 4th weekly blasts earn £2,000, £1,500, £1,100 and £600.
>
> Under each rule, how many blasts happen each week, and what is the joint gain?

> [!check]- Answer & Why  
> **Negligence:** the price per careful blast is £400. All four earn more than that, so there are **4 blasts**.
>
> **Strict liability:** the price is £400 + £900 = £1,300. Only the first two earn more, so there are **2 blasts**.
>
> **Joint gain,** counting the full £1,300 cost of each blast:
>
> - Strict liability: $700 + 200 = 900$ pounds.
> - Negligence: $700 + 200 - 200 - 700 = 0$ pounds.
>
> The last two careful blasts destroy as much value as the first two create. Nobody broke the standard of care. The loss comes entirely from how often the blasting happens.

#### Step 5: The invariant rule

You have just used two different choices:

- **Care level:** how carefully each act is done (seal, line, survey).
- **Activity level:** how much of the act is done (number of reservoirs, blasts, trips).

For a careful actor:

$$
\text{Price per act under negligence} = B
$$

$$
\text{Price per act under strict liability} = B + P \times L
$$

The actor does one more act while its benefit to him exceeds its price to him.

### First-Principles Mechanism & Misconceptions

#### Why care matches but activity differs

**Care.** Negligence works like a cliff: meet the standard and your liability drops to zero. Strict liability works like a running meter: each reduction in expected harm lowers your expected bill. Both reward every precaution that is worth its cost.

**Activity.** A negligence court usually asks *how* you did the act, rarely *whether this was one act too many*. Judging that would require knowing what each extra reservoir or blast was worth. So under negligence, leftover harm costs a careful actor nothing.

This echoes *The Fully Covered Rental Car*. Someone shielded from a cost has less reason to limit the behavior that creates it. Here the careful actor is shielded from leftover accidents.

**Who bears unpreventable accidents?** Under negligence, the injured neighbor. Under strict liability, the person running the activity. Whether that person is also the **best risk bearer** (best able to pool or insure the loss) is a separate question to check.

#### Misconception: "Stricter means more careful"

> [!question] Predict  
> A lawmaker says: "Strict liability is tougher than negligence, so owners will always take more care with each reservoir." Suppose the neighbor can actually make the owner pay in only half of the floods where the rule applies. Using Step 2's numbers, what care does the owner choose under each rule?

> [!check]- Answer & Why  
> Halve the expected harm the owner pays.
>
| Care taken | Negligence | Strict liability |
| --- | --- | --- |
| None | £5,000 | £5,000 |
| Seal | £4,000 | **£4,000** |
| Seal and line | **£3,500** | £4,500 |
>
> Under negligence he still seals and lines. Under strict liability he **only seals**. Here the "tougher" rule produces **less** care.
>
> **Refute:** strict liability does not command any level of care. It attaches a price to harm, and a price that is collected half the time pushes half as hard.
>
> **Repair:** with full enforcement and a correct standard, both rules give the same care. With weak enforcement, compare what the actor really expects to pay.
>
> **Caution:** this holds the chance of enforcement equal. A strict liability claimant has no carelessness to prove, which can make enforcement *more* likely than under negligence. The written rule alone does not settle the result.

#### When "same care" holds

The equal-care result depends on all of these:

- The court sets the standard at the right step and applies it without error.
- The rule is actually enforced against the actor.
- The actor knows the risks roughly and responds to costs.
- The injured person cannot change the risk.

#### What property has to do with it

Owning land is not one all-purpose permission. Rylands had a right to **use** his land, but that right did not include sending water into the mine for free. Strict liability protects the neighbor with a **liability rule**: no consent is needed before the reservoir is filled, but harm must be paid for afterward.

#### Which activities get this rule?

Most accidents are still judged by negligence. Strict liability is reserved for particular categories. In American law, a central one is **unusually dangerous activities** (also called "abnormally dangerous"). The usual modern test asks for both of these:

1. The activity carries a very significant risk of physical harm even with reasonable care. [law.cornell.edu](https://www.law.cornell.edu/wex/Abnormally_dangerous_activity)
2. It is not common usage, meaning not something many people in the community ordinarily do. [law.cornell.edu](https://www.law.cornell.edu/wex/Abnormally_dangerous_activity)

The first condition picks out cases where leftover harm is large, so activity level matters most. The second is more disputed. One scholar, Steven Shavell, argues that it wrongly lets common activities escape strict liability however dangerous they are. [law.harvard.edu](https://laweconcenter.law.harvard.edu/wp-content/uploads/2024/11/Shavell_983.pdf)

The *Rylands* rule has since travelled differently. England keeps it, in a narrow form: in the *Transco* case the judges agreed it remains part of the law. Australia's highest court folded it into negligence in 1994. [repub.eur.nl](https://repub.eur.nl/pub/8254/transovStockportZEuP2005no3.PDF)

### Contrasting Cases

| Case | Large risk despite care? | Common activity? | Likely rule under the American test |
| --- | --- | --- | --- |
| Blasting rock beside homes | Yes | No | Strict liability |
| Everyday driving (**non-example**) | Yes, serious crashes still happen | Yes | Negligence |
| A rare but gentle hobby, such as restoring clocks (**non-example**) | No | No | Negligence |

Danger alone is not enough, and rarity alone is not enough.

**An English contrast.** In *Transco*, a water pipe supplying a block of flats leaked and caused damage. The claim under *Rylands* failed. A reservoir and a supply pipe both hold water, but an ordinary domestic supply is a normal use of land. [repub.eur.nl](https://repub.eur.nl/pub/8254/transovStockportZEuP2005no3.PDF)

**A contract contrast.** Parties can allocate leftover risk themselves through an indemnity (one party covers the other's claims).

| Clause | Wording | Who covers a careful blast that cracks a house? |
| --- | --- | --- |
| A | "Blaster covers all claims arising from its blasting." | Likely the blaster, since no fault is mentioned |
| B | "Blaster covers claims arising from its negligent blasting." | Not the blaster under this clause |

One added word moves the leftover risk *between the contracting parties*. It does not by itself take away the homeowner's own claim, because the homeowner never agreed to the contract.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why negligence and strict liability can produce the same care but different activity levels.

> [!check]- Answer & Why  
> Under both rules, the actor gains by taking every precaution that costs less than the harm it prevents: negligence because meeting the standard removes liability, strict liability because the actor pays for harm directly.
>
> They differ after care is taken. Negligence leaves leftover harm with the neighbor, so the actor's price per act is $B$. Strict liability makes it $B + P \times L$. A lower price means more acts.

> [!question] 2. Discrimination  
> A firm fills a building with poison gas to kill termites. Gas sometimes escapes to neighbors despite all reasonable care, and few people do this work. A second firm mows lawns, and mowers sometimes fling stones despite care. Which is the stronger candidate for strict liability, and why?

> [!check]- Answer & Why  
> **The gas firm.** It meets both conditions: serious leftover risk and an uncommon activity.
>
> Mowing is very common, and its leftover risk is usually modest. It would ordinarily be judged by negligence. "Sometimes causes harm despite care" is not enough on its own.

> [!question] 3. Novel transfer  
> An agency rule says: "Gas treatment firms pay for escape harm regardless of care. A firm that completes the agency checklist is exempt."
>
> Completing the checklist is reasonable care and costs £300 per job. Leftover expected harm is £500 per job. Four possible jobs earn £1,500, £900, £700 and £400. What does the exemption do? Assume the rule is fully enforced.

> [!check]- Answer & Why  
> The exemption turns strict liability into something that works like negligence for firms that complete the checklist.
>
> - **Without it:** the price is £800, so the firm does 2 jobs. Joint gain is $700 + 100 = 800$ pounds.
> - **With it:** the price is £300, so the firm does 4 jobs. Joint gain is $800 - 100 - 400 = 300$ pounds.
>
> **Risk:** leftover harm moves to the neighbors. **Loophole:** a firm meets the words and multiplies the very exposure the rule was meant to price. **Enforcement:** someone must check that "completed" reflects work actually done.

> [!question] 4. Spiral link  
> (a) Suppose barge owners were strictly liable. Would that change whether an attendant worth his cost is kept aboard? What else might change?  
> (b) Under which rule is a careful actor most like the fully covered renter?

> [!check]- Answer & Why  
> (a) In the basic model, the attendant decision is unchanged: if $B < P \times L$, he is worth keeping under either rule. What may change is how often barges are moved or moored in risky places, because each occasion now carries its leftover expected harm.
>
> (b) **Negligence.** Once careful, the actor is shielded from the cost of remaining accidents, so he has less reason to cut back. The analogy has a limit: the renter's cover is bought by contract, while this shield comes from the liability rule.

### Retention Anchors

**Primitives**

- **Negligence:** pay if you failed to take reasonable care.
- **Strict liability:** pay for harm your activity causes, even with reasonable care.
- **Care level:** how carefully. **Activity level:** how much.
- **Unusually dangerous activity:** very significant risk despite care, and not common usage.

**Causal edges**

- Correct standard plus full enforcement → same care under both rules.
- Strict liability → leftover harm enters the actor's price → less of the risky activity.
- Negligence → careful actor pays no leftover harm → possibly too much activity.
- Weak enforcement → weaker price → possibly less care, whatever the text says.

**Refuted**

- "Strict liability always produces more care per act." It need not: the two rules match in the basic model, and weak enforcement can leave strict liability behind.
- "Taking care means never paying." Not under strict liability.
- "Owning land permits any use at no cost." The right to use it can carry a duty to pay for harm.
