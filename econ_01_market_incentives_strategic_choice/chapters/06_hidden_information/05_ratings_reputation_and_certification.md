## Ratings, Reputation, and Certification

### Advance Organizer

**Where you are:** this is the last unit on hidden information, where one side of a deal knows something important that the other side cannot see.

**What you already have:**

- **The insurance spiral:** when buyers know their own risk and the insurer does not, a higher premium can drive out low-risk buyers and push the premium higher still.
- **Moral hazard:** once a deal is made, people may take less care if the other side cannot see what they do.
- **Signals and screens:** the informed side can send a costly signal, or the uninformed side can offer choices that lead people to reveal their type.

**The problem this unit solves:** the used-motorbike buyer could not tell a good bike from a lemon (a bike with hidden faults). Sellers, buyers, and outsiders invent fixes. You need to choose the fix that fits the gap, then predict how someone will exploit it.

> [!question] Entry Prediction  
> Two stalls sell refurbished phone batteries. One serves tourists who never return. The other serves neighbors who come back and talk to each other.
>
> 1. Which stall is more likely to sell a weak battery as a good one, and why?
> 2. If an app adds star ratings for both stalls, does the problem disappear?
>
> Write down your answers before opening the next block.

> [!check]- Answer & Why
>
> 1. **The tourist stall**, other things equal. Cheating a neighbor risks many later sales. Cheating a tourist risks almost none.
> 2. **No.** Ratings help tourists learn from strangers, which raises the cost of cheating. But a battery that fails after six months may never show up in a rating written on day one, and ratings can be faked.

---

### Concrete-to-Abstract Model

#### Fix 1: Reputation from repeat dealing

A dealer has a lemon. She can describe it honestly, or pass it off as good and pocket an extra $400.

If she cheats and is found out, she loses future customers. **Reputation** is what people expect from you based on how you dealt before. It disciplines a seller when bad behavior today costs sales tomorrow.

Four quantities decide it:

| Symbol | Meaning |
| --- | --- |
| $G$ | one-time gain from cheating |
| $p$ | chance the cheating is discovered and passed on |
| $m$ | profit on each future honest sale |
| $n$ | number of future sales lost if word gets out |

Honesty pays when the chance-weighted loss exceeds the gain:

$$
p \times m \times n > G
$$

This simple version treats a dollar earned later like a dollar today. If later money matters less to the seller, reputation is weaker than the formula suggests.

Reputation therefore fails when discovery is unlikely (low $p$), margins are thin (low $m$), the seller is leaving (low $n$), or she can cheaply reopen under a new name and recover the "lost" sales.

**Online ratings** are reputation carried between strangers. They can raise $p$, but only if raters notice the problem and report it truthfully.

#### Fix 2: Third-party certification

A private owner selling her only bike has no future sales to protect. **Third-party certification** means someone other than buyer or seller checks the product and vouches for a stated standard, for example a mechanic's inspection sticker.

A certificate is narrower than it looks. In the picture below, the engine and brakes were checked. The frame and battery were not. The result describes inspection day only, and says nothing about later care.

<!-- tapestry-visual:start id=ch06.it05.v1 -->
![A used motorbike with engine and brakes marked as checked, frame and battery marked as unchecked, a single inspection date, and later use marked as unseen.](Attachments/ch06_it05_v1.jpg)
*A certificate informs buyers only about what was tested, when it was tested.*
<!-- tapestry-visual:end id=ch06.it05.v1 -->

#### Fix 3 is really a warning: gaming the fix

**Gaming the fix** means improving the *mark* of quality without improving the quality the mark is supposed to reveal. Buying fake reviews and polishing only the parts an inspector looks at are examples.

```mermaid
flowchart TD
    A["Buyer cannot see something that matters"] --> B{"Will buyers find out later and tell others?"}
    B -->|"Yes"| C{"Does the seller need future business?"}
    B -->|"No"| D["Direct check: certification or audit"]
    C -->|"Yes"| E["Reputation and ratings"]
    C -->|"No"| D
    E --> F["Attack: fake, filter, or reset the record"]
    D --> G["Attack: target the test or sway the checker"]
    F --> H{"Does the mark still track the truth?"}
    G --> H
    H -->|"No"| I["Redesign or add a second safeguard"]
    I --> A
```

The diagram is a first pass, not a law. Real markets often combine fixes, such as a certificate plus a refund warranty.

**The invariant:** a mark of quality stays informative only while getting the mark *without* the quality is harder or costlier than it is worth. This is the logic of costly signals from the previous unit.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the motorbike market

**Setup (assumed numbers).** Half the bikes are good and half are lemons. Buyers value a good bike at $1,000 and a lemon at $600. Good-bike owners will not sell below $850. Competing buyers pay the average value of whatever mix they expect.

**Step 1. Name the gap.** Quality already exists and the buyer cannot see it. Without a fix, buyers offer the chance-weighted average:

$$
0.5 \times 1000 + 0.5 \times 600 = 800
$$

Since $800 is below $850, good-bike owners leave. *Why it matters:* this is the unraveling you saw in the used-motorbike unit.

**Step 2. Test reputation for a dealer.** Let $G = 400$, $p = 0.5$, $m = 80$, $n = 20$:

$$
0.5 \times 80 \times 20 = 800 > 400
$$

She stays honest. If she plans to close soon and $n = 4$, the expected loss is only $160, so she cheats. *Why:* the same person behaves differently because the future at stake has changed.

**Step 3. Match a fix to the one-time seller.** Her $n$ is zero, so use an inspection costing $50. Suppose first that it is accurate. A certified good bike sells for $1,000, and the owner keeps $950. That beats $850, so good bikes return. Lemons would fail, so their owners do not pay.

**Step 4. Predict the attack.** Sellers choose the inspector, and one inspector passes anything for $50. Follow the chain:

| Stage | What happens | Why |
| --- | --- | --- |
| 1 | Lemon owners buy passes | A certified price beats $600 by more than the fee |
| 2 | Certified price falls to $800 once buyers learn the mix | The sticker now covers both types |
| 3 | Good owners leave | They net $800 - 50 = 750$, below $850 |
| 4 | Certified price falls to $600 | Only lemons remain |
| 5 | Buying the sticker stops | Netting $550 is worse than selling uncertified for $600 |

**Step 5. Repair, and price the repair.** Options include random re-inspections, refunds paid by the inspector for false passes, or letting the buyer choose the inspector. Each can raise costs. In this example, a good owner stays only if $1000 - \text{fee} \geq 850$, so the fee cannot exceed $150. A perfectly accurate test costing $200 would still fail to bring good bikes back.

#### Faded practice: the delivery rider

A delivery app sends fewer orders to riders with low ratings. Rushing saves a rider $2 of time on an order but may spill the food. A bad rating costs the rider $15 in lost future earnings. A rushed order draws a bad rating with probability 0.1.

- **Step 1, the gap (done):** care is a hidden action taken after the order is accepted. This is moral hazard.
- **Step 2, the fix (done):** ratings tie today's care to tomorrow's orders.

> [!question] Complete Steps 3 to 5  
> 3. Does the rider rush? What chance of a bad rating would make careful delivery just as good as rushing?  
> 4. Give one way riders could protect their rating without delivering more carefully.  
> 5. The app raises the rating cutoff sharply. Name one likely second-order effect.

> [!check]- Answer & Why  
> 3. **Yes, the rider rushes** if she cares only about the average money result. The expected loss is $0.1 \times 15 = 1.50$, less than the $2 gain. Break-even is $p \times 15 = 2$, so $p = 2/15$, about 0.13.  
> 4. Pressing customers for five stars, swapping favorable ratings with friends, or avoiding customers or areas known to rate harshly. Each raises the score without protecting the food.  
> 5. Riders may refuse hard orders (stairs, rain, spill-prone food) because one bad score now threatens their income. Ratings also punish riders for faults they did not cause, such as a restaurant packing badly. The score then measures luck as well as care.

#### Misconception repair: "Online ratings eliminate information asymmetry"

**Asymmetric information** remains whenever one side still knows more. Ratings can shrink the gap, but they leave holes.

Consider fake reviews. A shop has 40 genuine reviews averaging 3.5 stars and adds 60 fake five-star reviews:

$$
\frac{40 \times 3.5 + 60 \times 5}{100} = 4.4
$$

The buyer sees 4.4, although every genuine experience averaged 3.5.

| Hole in the rating | Example |
| --- | --- |
| Buyers cannot judge, even afterward | Was that replaced motorbike part really broken? |
| Harm arrives after the review | A battery fails months later |
| Only some customers post | Mostly delighted or angry ones |
| Raters hold back | They fear an awkward reply or a bad rating in return |
| No history exists | A new honest seller looks risky |
| History can be discarded | A bad seller opens a new account |

Adding more sellers does not close these holes by itself. Competition helps buyers who can tell offers apart. If they cannot, a careful seller may lose to a cheaper one who only looks careful.

**What research has found:**

- Posted restaurant hygiene grades in Los Angeles were followed by better inspection scores and fewer hospitalizations for food-borne illness (Jin and Leslie, 2003). Disclosure can work.
- Comparisons of hotel review sites found patterns consistent with fake reviewing where anyone could post (Mayzlin, Dover, and Chevalier, 2014).
- Published report cards for heart surgery led providers to favor healthier patients, with worse results for sicker ones (Dranove and coauthors, 2003). A measure can change *whom* a seller serves, not just how well.

---

### Exit Check (Production & Transfer)

> [!question] A. Explain the cause  
> A repair shop has behaved honestly for years. The owner announces privately to her family that she will close next month. Customers cannot easily tell whether replacement parts are new. Why might her behavior change even though her rating is still excellent? What fix would fit now?

> [!check]- Answer & Why  
> Her rating records the **past**, but honesty was supported by the **future** sales she could lose. With closure near, $n$ is small, so $p \times m \times n$ may fall below the gain from cheating. Customers who do not know she is leaving still trust the old record.
>
> A fit: check the parts directly, such as sealed parts with verifiable serial numbers or an independent inspection. A shop warranty is weak here unless someone will still honor it after she closes. Possible attacks include copied seals or swapping parts after inspection.

> [!question] B. Transfer to a new policy  
> A government pays job-training centers a bonus and grants a "certified quality" label if at least 80% of graduates find work within three months.
>
> 1. What information gap is the label meant to close?
> 2. Predict two ways a center could earn it without teaching better.
> 3. Propose one repair and identify its cost or weakness.

> [!check]- Answer & Why
>
> 1. Applicants and the government cannot easily see **how much a center improves a person's job prospects**.
> 2. A center could admit only applicants who would likely find work anyway, push graduates into very short jobs that count at the three-month check, or discourage weak students from finishing so they are not counted. These raise the measured rate without raising skill.
> 3. One repair is to compare each graduate's outcome with outcomes for similar applicants, count everyone who enrolled, and check employment again later. This costs more, takes longer, and "similar" applicants may still differ in motivation or other traits nobody recorded. Centers may then target whatever the new formula misses.
>
> **Why this matters:** an 80% employment rate is not the same as the training's effect. Some graduates would have found jobs without it.

---

### Retention Anchors

**Core ideas**

- **Reputation from repeat dealing:** future business at risk can discourage cheating today.
- **Third-party certification:** an outsider vouches for a specific standard at a specific time.
- **Gaming the fix:** the mark improves while the hidden quality does not.

**Causal chains**

- More likely discovery, fatter future margins, or more future sales → stronger reputation pressure.
- Cheap-to-fake mark → low-quality sellers obtain it → buyers trust it less → good sellers may leave.

**Boundaries to check**

- Is the seller staying, and can she shed a bad record?
- Can buyers ever discover the fault?
- Who chooses and pays the checker?
- What is left unmeasured, and who gets turned away to protect the score?
- Does the fix cost more than the trade it rescues?

**Five-step diagnosis:** name the gap → match the fix → check the incentive → predict the attack → price the repair.
