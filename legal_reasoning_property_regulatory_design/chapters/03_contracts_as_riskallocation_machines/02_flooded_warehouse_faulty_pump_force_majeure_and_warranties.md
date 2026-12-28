## Flooded Warehouse, Faulty Pump: Force Majeure and Warranties

> [Inference] **Label for the whole unit:** it includes reasoned predictions about how people behave, marked where they appear. The companies, clauses and numbers are invented for teaching. Real outcomes depend on the exact wording and the local law.

### Advance Organizer

**Where you are.** A contract is a machine for deciding who takes a loss. Last unit covered gaps; this one covers two tools parties use to fill them.

**What you need first:**

- **AND, OR, UNLESS:** check whether *all* conditions or just *any one* must be met, then look for exceptions.
- **Gaps and default rules:** when a contract is silent, a rule that applies unless changed may decide who pays.

**The problem solved.** Something goes wrong and nobody meant it to. You need to say who absorbs the loss, and what care each side now has reason to take.

### Start with the contract

Harbor Pumps agrees to sell Mira's Warehouse a drainage pump for $10,000.

> **Clause 7.** Neither party is liable for delay or failure to perform to the extent that it is prevented by an event beyond its reasonable control, including flood, fire, war or strike. This excuse applies only if that party gives written notice within 5 days and takes reasonable steps to limit the effect.
>
> **Clause 8.** Harbor warrants that for 12 months after delivery the pump will move at least 500 litres per minute and be free from manufacturing defects.
>
> **Clause 9.** Harbor gives no other warranty, stated or unstated, including any warranty of merchantability or fitness for a particular purpose.

"Liable" means legally answerable, usually by having to pay. "Perform" means do what you promised. The other new words are explained below.

> [!question] Entry Prediction  
> A flood destroys the pump in Harbor's storeroom before delivery. Harbor can buy an identical pump elsewhere for $13,000 and still deliver on time. "Flood" is listed in Clause 7. Is Harbor excused? Commit to yes or no, with a reason.

> [!check]- Answer & Why  
> **No.** A listed event happened, but the clause also requires that Harbor be **prevented** from performing. Harbor can still deliver; it just costs more. The flood passes one test and fails another, and all of them are required.

### Concrete-to-Abstract Model

#### Two different floods

The same water can raise two very different questions.

- **Flood 1:** a river floods Harbor's storeroom, so Harbor cannot deliver. The flood is the *cause* of a broken promise. Ask whether Harbor is **excused**.
- **Flood 2:** the delivered pump cracks, so Mira's warehouse floods. The flood is the *result* of a bad product. Ask what Harbor **promised** about the pump.

<!-- tapestry-visual:start id=ch03.it02.v1 -->
![Left, a river floods a storeroom holding a crated pump. Right, an installed pump with a cracked seal sits in a flooded warehouse.](Attachments/ch03_it02_v1.webp)
*Left: ask about excuse. Right: ask about the promise.*
<!-- tapestry-visual:end id=ch03.it02.v1 -->

#### Name the three tools

A **force majeure clause** (French for "superior force") excuses a party when specified events outside its control stop or disrupt performance, on the clause's terms. Clause 7 is one.

A **warranty** is a promise that a fact is true or that something will meet a quality standard. Clause 8 is one. If the promise turns out false, it is broken *even if the seller was careful*.

A **disclaimer** is a statement refusing to give a promise. Clause 9 is one. It leaves that risk with the buyer, unless another term or rule protects them.

#### The structure

```mermaid
flowchart TD
    E["Something goes wrong"] --> Q{"Which problem?"}
    Q -->|"An event disrupts performance"| F1{"Covered event beyond control?"}
    F1 -->|No| S["No excuse under this clause"]
    F1 -->|Yes| F2{"Did it actually prevent performance?"}
    F2 -->|No| S
    F2 -->|Yes| F3{"Notice given AND reasonable steps taken?"}
    F3 -->|No| S
    F3 -->|Yes| X["Excused only to the extent prevented"]
    Q -->|"The product disappoints"| W1{"Warranty covers this complaint?"}
    W1 -->|No| B["Buyer bears it unless another rule helps"]
    W1 -->|Yes| W2{"Was the promise broken?"}
    W2 -->|No| B
    W2 -->|Yes| V["Seller answers, careful or not"]
```

**The invariant** (what stays the same across cases): find the words that cover the problem, test every condition, say where the loss lands, then ask who now has a reason to prevent it.

The diagram fits Clauses 7 to 9. Another contract may use "delayed" or "hindered" instead of "prevented", or set no notice rule, so read before you run it.

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: the flood, three ways

Assume an undelivered pump is still Harbor's loss if destroyed. Harbor's pump is custom-built this time, and rebuilding takes 6 weeks. Mira must rent a temporary pump at $500 a week.

| Step | What to check | Finding |
| --- | --- | --- |
| 1 | Covered event? | Flood is listed |
| 2 | Beyond control? | Assume Harbor could not reasonably avoid it or its effects |
| 3 | Prevented? | Yes, for 6 weeks; no substitute exists |
| 4 | Conditions? | Notice on day 2; rebuilding starts at once |
| 5 | Effect? | The 6-week delay is excused |

**Who absorbs what, and why:**

- Harbor loses the destroyed pump and pays to rebuild. Clause 7 excuses the delay; it does not make Mira pay for Harbor's pump or cancel the delivery.
- Mira absorbs $6 \times \$500 = \$3{,}000$ in rent, because Harbor is not liable for the excused delay.

**Care going forward.** [Inference] Harbor has reason to store finished pumps above likely water levels, since it loses the pump either way. Mira has reason to line up a backup or insure against delay.

**Change one fact:** notice arrives on day 12. Clause 7 says "only if", so the excuse is lost and Harbor answers for the delay. The flood was just as real.

#### Worked Example 2: the price spike

No flood. Materials become expensive, and Harbor's cost of building the pump rises 40%, from $8,000 to $11,200.

1. **Covered event?** A price rise is not listed. Harbor might argue it is another event beyond its control.
2. **Prevented?** No. Harbor can still build and deliver.
3. **Result:** no excuse. Harbor absorbs a $\$11{,}200 - \$10{,}000 = \$1{,}200$ loss instead of earning $2,000.

**Why this makes sense as risk allocation:** a fixed price is what Mira bought. If it moved whenever Harbor's costs rose, Mira would still carry the risk she agreed a price to avoid.

A real English case ran this way. In *Thames Valley Power v Total Gas* (2005), a sharp rise in gas prices made supplying completely uneconomic for Total, which relied on a clause releasing a party rendered unable to perform. The court rejected that: being costly and burdensome is not the same as being impossible. [hfw](https://hfw.com/downloads/HFW-Market-volatility-driving-oil-prices-November-2014.pdf)[hfw](https://www.hfw.com/?p=32888)

#### Misconception repair

**Wrong idea:** "Force majeure excuses anything that makes performance harder or costlier."

**Repair:** it excuses what *this clause* says it excuses. Harder is not the same as prevented. A clause *can* expressly cover price rises, but someone has to write that in.

**A second trap:** "Delete Clause 7. A stricter deal will force Harbor to be more careful." [Inference] Extra liability may improve storage, but no care by Harbor stops a river rising. Harbor might instead raise its price, buy insurance, or refuse the deal. Stricter does not automatically mean safer.

#### Worked Example 3: the faulty pump

At month 3 a factory-defective seal cracks, and water ruins $30,000 of Mira's stock.

1. **Warranty?** Clause 8 covers manufacturing defects.
2. **Within limits?** Yes, month 3 is inside 12 months.
3. **Broken?** Yes, whether or not Harbor was careless.
4. **Loss:** assume the applicable rules count the ruined stock as caused by this breach. Harbor answers for it.

Now compare changed facts:

| Changed fact | Likely result under these clauses | Why |
| --- | --- | --- |
| Seal cracks at month 14 | Mira bears it | The 12-month promise has ended |
| Pump moves 500 litres, but Mira's site needs 800 | Mira bears it | No promise of 800; suitability was disclaimed |
| Pump moves only 350 litres in month 2 | Harbor answers | The stated number was not met |

**Real-law note.** In US sales of goods, a merchant's sale carries an unstated promise that goods are fit for their ordinary use, unless waived or changed. This is "merchantability". To exclude it, the wording generally has to name merchantability and, if written, stand out, though phrases such as "as is" can also work. Some protections for consumers cannot simply be signed away; Kansas, for example, restricts such exclusions. [www.nycourts.gov +3](https://www.nycourts.gov/reporter/3dseries/2012/2012_50972.htm)

#### Who now has a reason to take care?

Suppose that out of 100 untested pumps, 4 seals fail, each causing $30,000 of harm. The expected loss per pump is:

$$
\frac{4 \times \$30{,}000}{100} = \$1{,}200
$$

Testing costs $200 per pump and cuts failures to 1 in 100, so expected loss becomes $300.

Now count what **Harbor** expects to spend, looking only at money:

| Chance Harbor actually has to pay after a failure | Skip testing | Test |
| --- | --- | --- |
| Always | $1,200 | $\$200 + \$300 = \$500$ |
| 1 time in 10 | $120 | $\$200 + \$30 = \$230$ |

[Inference] With reliable enforcement, Harbor tests. At 1 in 10, a money-minded Harbor skips the test, although Clause 8 has not changed by one word. Reputation or safety rules could change that choice.

**A promise on paper is only as strong as the chance someone makes the promisor honor it.**

#### Faded Practice: the strike

> [!question] Your turn  
> Harbor's workers strike after Harbor unlawfully stops paying them. No pumps can be built for 3 weeks, and no substitute exists. Harbor gives notice on day 1. "Strike" is listed. Run steps 1 to 5: is the delay excused, who absorbs Mira's rental cost, and what care follows?

> [!check]- Answer & Why
>
> 1. **Listed:** yes, strike.
> 2. **Beyond reasonable control:** no. Harbor's own unlawful non-payment brought about the strike.
> 3. **Prevented:** yes, but this alone is not enough.
> 4. **Conditions:** notice was timely, but notice cannot repair a failed control test.
> 5. **Result:** no excuse. Harbor answers for the delay, including rental cost that the applicable rules count as caused by it.
>
> **Why:** the words "beyond its reasonable control" govern the listed examples too. Harbor is the cheapest risk avoider here: it can pay wages lawfully. [Inference] Leaving the risk on Harbor gives it a reason to do so.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Why can a warranty give a seller a reason to prevent defects even though the buyer never has to prove carelessness? When might that reason be weak?

> [!check]- Answer & Why  
> The seller has promised a **result**. If the result fails, the seller answers, so spending on prevention can lower its own expected cost. [Inference] The reason is weak if buyers rarely complain, cannot afford to pursue the claim, or the seller cannot pay or be found. It is also weak if prevention costs more than the expected payment it avoids.

> [!question] Apply it to a new contract  
> A builder agrees to install a cold room for a farm group.
>
> - **Clause A:** "The Builder is not liable for delay to the extent that an event beyond its reasonable control prevents the work, including storm or government order. A rise in the Builder's costs is not such an event. This excuse applies only if written notice is given within 3 days."
> - **Clause B:** "The Builder warrants that the room will stay at 4°C or colder for 2 years in normal use. No warranty is given about electricity use."
>
> For each event, say who absorbs the loss and what care follows:
>
> 1. A government road closure stops all work for 10 days. Notice is sent on day 2.
> 2. The price of insulation doubles.
> 3. The room stays at 3°C but uses twice the electricity the farm expected.

> [!check]- Answer & Why
>
> 1. **The delay is excused**, assuming the closure was beyond the Builder's control. It is listed, it prevents work, and notice was timely. The farm absorbs its delay loss; the Builder still bears its own idle costs. Clause A sets no "reasonable steps" condition, so do not import one from Harbor's contract (other legal rules might still matter). [Inference] The farm has reason to arrange temporary cold storage or schedule spare time.
> 2. **The Builder absorbs it.** The clause says cost rises do not count. [Inference] The Builder has reason to lock in material prices early or include the risk in its price.
> 3. **The farm absorbs it**, on these terms and absent another protective rule. The temperature promise was kept, and electricity use was disclaimed. [Inference] Before signing, the farm has reason to check expected power use or bargain for a specific promise.

### Retention Anchors

**Core primitives**

- **Force majeure clause:** an excuse for listed or described events, on stated conditions.
- **Warranty:** a promise about facts or quality.
- **Disclaimer:** a refusal to give a promise.

**Causal edges**

- Event covered + every condition met → performance excused to the stated extent → the other side absorbs that part of the loss.
- Warranty broken → seller answers, even if careful.
- Valid disclaimer → that promise is absent → the buyer has more reason to check or protect itself.
- Lower chance of enforcement → weaker money reason to take care.

**Boundary conditions**

- Costlier is not automatically prevented.
- A listed event is not automatically an excuse.
- An excused delay does not automatically end the contract.
- A disclaimer may fail because of its wording or a mandatory rule.
- Always finish with two answers: **who absorbs the loss**, and **who now has a reason to do what**.
