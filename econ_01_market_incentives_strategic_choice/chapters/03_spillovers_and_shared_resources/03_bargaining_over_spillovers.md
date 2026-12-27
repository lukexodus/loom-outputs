## Bargaining over Spillovers

### Advance Organizer

In *The Generator Next Door*, you saw that an **external cost** (a cost landing on someone who did not choose the activity) can make an activity run past the efficient level. You also met two public fixes: a per-unit charge and a tradable permit cap.

This unit asks whether **the neighbors can fix the problem themselves**. You will learn to predict three things:

- the level they end up at
- who pays whom
- when no deal happens at all

**One refresher:** in *Why Both Sides of a Trade Can Gain*, a trade helps both sides when the buyer's willingness to pay is above the seller's willingness to accept, at any price in between.

Three new terms:

| Term | Plain meaning |
| --- | --- |
| **Property-right assignment** | The rule saying who gets to decide, such as "Ben may run his generator" or "Ana is entitled to quiet" |
| **Coase bargaining** | A voluntary deal where one side pays the other to change how much of the spillover happens (named after economist Ronald Coase) |
| **Transaction costs** | What it costs to make and keep a deal, beyond the payment itself: finding people, meeting, measuring harm, writing terms, enforcing them |

### Entry Prediction

> [!question] Commit before reading on  
> Ben runs a generator in the evening to keep his shop open. The noise and fumes disrupt Ana's tutoring next door.
>
| Hour of running | Ben's extra benefit | Ana's extra harm |
| --- | --- | --- |
| 1st | $50 | $15 |
| 2nd | $40 | $20 |
| 3rd | $25 | $30 |
| 4th | $10 | $35 |
>
> Ana and Ben can talk easily. How many hours will the generator run if **Ben** has the right to run it? How many if **Ana** has the right to quiet? Write down both numbers and who pays.

> [!check]- Answer & Why  
> **2 hours in both cases.** If Ben holds the right, Ana pays him to cut hours 3 and 4. If Ana holds the right, Ben pays her to allow hours 1 and 2.
>
> The level matches because both deals compare the same benefit and harm for each hour. The money flows in opposite directions.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Find the efficient level

An hour adds to total surplus only if Ben's benefit is at least Ana's harm.

- Hour 1: $50 against $15, so it adds $35.
- Hour 2: $40 against $20, so it adds $20.
- Hour 3: $25 against $30, so it loses $5.
- Hour 4: $10 against $35, so it loses $25.

The efficient level is **2 hours**, with a total net benefit (benefits minus harms) of $55.

#### Step 2: Worked example, Ben holds the right

1. **Starting point: 4 hours.** Every hour benefits Ben, and Ana's harm does not come out of his pocket.
2. **Hour 4:** Ben would accept anything above $10 to switch off. Ana would pay up to $35. A deal exists.
3. **Hour 3:** Ben needs at least $25. Ana would pay up to $30. A deal exists.
4. **Hour 2:** Ben needs at least $40. Ana would pay only $20. No deal.
5. **Result:** 2 hours, and **Ana pays Ben**.

#### Step 3: Worked example, Ana holds the right

1. **Starting point: 0 hours.** Ana chooses quiet unless she is paid.
2. **Hour 1:** Ben would pay up to $50. Ana would accept anything above $15. A deal exists.
3. **Hour 2:** Ben would pay up to $40. Ana needs at least $20. A deal exists.
4. **Hour 3:** Ben would pay only $25. Ana needs at least $30. No deal.
5. **Result:** 2 hours, and **Ben pays Ana**.

#### Step 4: See both paths

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 220" width="100%" role="img" aria-label="Two bargaining paths meet at two hours. When Ben holds the right, the level falls from four hours to two. When Ana holds the right, it rises from zero hours to two.">  
<title>Two starting points, one destination (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<line x1="80" y1="115" x2="560" y2="115" />  
<line x1="80" y1="108" x2="80" y2="122" />  
<line x1="200" y1="108" x2="200" y2="122" />  
<line x1="320" y1="108" x2="320" y2="122" />  
<line x1="440" y1="108" x2="440" y2="122" />  
<line x1="560" y1="108" x2="560" y2="122" />  
<line x1="320" y1="40" x2="320" y2="104" stroke-dasharray="5 5" />  
<line x1="320" y1="148" x2="320" y2="180" stroke-dasharray="5 5" />  
<line x1="560" y1="75" x2="336" y2="75" />  
<line x1="80" y1="165" x2="304" y2="165" />  
</g>  
<g fill="currentColor">  
<polygon points="324,75 340,68 340,82" />  
<polygon points="316,165 300,158 300,172" />  
<circle cx="560" cy="75" r="5" />  
<circle cx="80" cy="165" r="5" />  
<g font-size="14" text-anchor="middle" font-family="sans-serif">  
<text x="320" y="28">Efficient level: 2 hours</text>  
<text x="445" y="62">Ben has right: Ana pays</text>  
<text x="195" y="192">Ana has right: Ben pays</text>  
<text x="80" y="140">0 h</text>  
<text x="200" y="140">1 h</text>  
<text x="320" y="140">2 h</text>  
<text x="440" y="140">3 h</text>  
<text x="560" y="140">4 h</text>  
</g>  
</g>  
</svg>

#### Step 5: The general rule

A unit of activity changes hands through bargaining when:

$$
\text{buyer's willingness to pay} > \text{seller's willingness to accept}
$$

- **The right sets the starting point and the direction of payment.** The side without the right pays the side with it.
- **The benefits and harms set the destination.** Bargaining continues until no further change helps both sides.
- **Transaction costs decide whether the trip happens.** A deal is worth making only if its total gain exceeds the cost of making it.

#### Faded example: your turn

> [!question] Complete the steps  
> Carlo's woodshop is next to Dina's photo studio. **Dina has the right to quiet.**
>
| Hour of sawing | Carlo's extra benefit | Dina's extra harm |
| --- | --- | --- |
| 1st | $70 | $10 |
| 2nd | $55 | $20 |
| 3rd | $40 | $30 |
| 4th | $15 | $45 |
>
> Given: the start is 0 hours. For hour 1, a deal exists at any price between $10 and $70.
>
> Now find: (a) the final number of hours, (b) who pays whom, (c) the price range for the 3rd hour, and (d) what changes if Carlo holds the right.

> [!check]- Answer & Why  
> (a) **3 hours.** Hours 2 and 3 have benefit above harm, while hour 4 does not ($15 against $45).
>
> (b) **Carlo pays Dina**, because she holds the right he needs.
>
> (c) **Between $30 and $40.** Below $30 Dina refuses, and above $40 Carlo refuses.
>
> (d) The start becomes 4 hours, and Dina pays Carlo between $15 and $45 to drop the 4th hour. The level is still 3.

### First-Principles Mechanism & Misconceptions

#### Why bargaining can work

If the current level is inefficient, one more change would create more value for one side than it takes from the other. That difference is money left on the table. A payment can split it so both sides come out ahead of where they started.

This is a gain from trade. The thing traded is **permission to make noise, or a promise to stop**.

#### Why a clear right matters

You cannot sell what nobody knows you own. If Ana and Ben disagree about who may decide, they argue about who should pay before they can discuss hours. Courts, laws and contracts make the right clear and the deal enforceable.

#### Misconception 1: "Only a government mandate can correct a spillover"

> [!question] Predict  
> Instead of letting Ana and Ben bargain, a council orders **zero** generator hours. Compare the total net benefit with their deal.

> [!check]- Refute & Repair  
> **Refute:** the ban gives a total of $0. Their deal gives $55. The ban removes Ana's harm but also removes benefits that were larger than that harm.
>
> **Repair:** a mandate is one tool among several. It can work well when bargaining fails, but choosing the right level requires knowing the benefits and harms. Government can also help by defining and enforcing the right, then letting people trade.

#### Misconception 2: "Same level, so it matters to nobody who holds the right"

> [!question] Predict  
> Suppose each hour's price is set halfway between the two sides' limits. Measured against a silent evening with no payments, how does each person do under each assignment?

> [!check]- Refute & Repair  
> **Refute:**
>
| Who holds the right | Payment | Ben's result | Ana's result | Total |
| --- | --- | --- | --- | --- |
| Ben | Ana pays $22.50 + $27.50 = $50 | $90 + $50 = **$140** | −$35 − $50 = **−$85** | $55 |
| Ana | Ben pays $32.50 + $30 = $62.50 | $90 − $62.50 = **$27.50** | −$35 + $62.50 = **$27.50** | $55 |
>
> Ben is $112.50 better off when he holds the right, and Ana is that much worse off.
>
> **Repair:** separate two questions. **Efficiency** asks how large the total is. **Distribution** asks who gets it. Bargaining can give the same answer to the first and very different answers to the second. Which assignment is *fair* is not settled by the efficiency calculation.

#### When bargaining collapses

In Ben and Ana's case, moving from Ben's starting point to 2 hours gains $30. Moving from Ana's starting point to 2 hours gains $55.

Now suppose making any deal costs $40:

- **Ben holds the right:** $30 is less than $40, so there is no deal. The generator runs **4 hours**.
- **Ana holds the right:** $55 is more than $40, so they deal. It runs **2 hours**.

So when transaction costs are large enough to matter, **the assignment can change the level, not only the money**.

Large numbers are a common source of such costs. Suppose a factory has the right to run a night shift worth $3,000 to it. The shift causes $5,000 of harm, so stopping it would gain $2,000.

| Who bears the $5,000 harm | Cost of organizing, at $15 per household | Result |
| --- | --- | --- |
| 2 households | $30 | Gain exceeds cost, so a deal is likely |
| 200 households | $3,000 | Cost exceeds the $2,000 gain, so the shift runs |

The total harm is identical. What changes is the number of people who must be found, informed, collected from and kept to the terms.


```mermaid
flowchart TD
    A["A spillover between parties"] --> B{"Is the right clear and enforceable?"}
    B -- "No" --> C["Dispute: unclear what can be bought or sold"]
    B -- "Yes" --> D{"Is the gain from a deal larger than the cost of making it?"}
    D -- "Yes" --> E["Bargain: the side without the right pays, level moves toward efficient"]
    D -- "No" --> F["Level stays where the right holder chooses"]
```

#### Boundary conditions

The prediction of "same level either way" is weaker when:

- **Money limits or attitudes change the values.** Ana might be unable to pay much for quiet, yet demand a lot to give up quiet she already has.
- **Each side misjudges or bluffs about the other's limit.** Even two people can then fail to agree.
- **Someone affected is left out.** A deal between Ana and Ben ignores harm to a third neighbor.
- **The parties can change over time.** A second-order effect of paying people to tolerate noise could be that more people set up where they can collect payment.

### Contrasting Cases

| Case | What is present | Prediction | Why |
| --- | --- | --- | --- |
| **A.** A farm's runoff harms one fish pond downstream; a contract can be checked with a water test | Two parties, clear right, cheap to verify | Deal likely | The gain can easily exceed the cost of dealing |
| **B.** Exhaust from thousands of drivers harms thousands of residents | Huge numbers, hard to trace harm to each driver | Private bargaining very unlikely | Transaction costs swamp the process; a charge or other public rule may do better |
| **C.** Two neighbors dispute whether a shared wall may carry loud speakers | Two parties, unclear right | Deal may stall | Neither knows who should be paying |
| **Non-example.** A new bakery sells cheaper bread and the old bakery loses customers | A loss that arrives through buyers' choices and prices | Not the kind of spillover this unit treats | The old seller's lost sales move to the new seller and buyers gain from the lower price; no pollution-like harm bypasses the market |

Small numbers help, but they are not enough on their own. Compare A with C.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why bargaining can reach the same level under either assignment. What condition must hold?

> [!check]- Answer & Why  
> Under either assignment, a change happens only when it is worth more to one side than it costs the other. Both deals therefore compare the same benefits and harms. The right changes the starting point and who pays.
>
> Key conditions: the right is clear, transaction costs are small compared with the gain, and the assignment does not substantially change how much each side values the hours.

> [!question] 2. Discrimination  
> Which is most likely to be solved by private bargaining?  
> (i) A café's late music bothers the one tenant upstairs, and the lease says the tenant is entitled to quiet after 10 pm.  
> (ii) Airport noise affects 40,000 homes.  
> (iii) Two shop owners disagree about who controls an alley where one parks a noisy truck.

> [!check]- Answer & Why  
> **(i).** It has two parties and a clear right, so the café knows whom to pay. Case (ii) faces large organizing costs. Case (iii) has few parties but an unclear right.

> [!question] 3. Novel transfer  
> A gym's evening classes shake a clinic below.
>
| Class | Gym's extra benefit | Clinic's extra harm |
| --- | --- | --- |
| 1st | $80 | $30 |
| 2nd | $50 | $35 |
| 3rd | $20 | $60 |
>
> Making any deal costs $50 in legal work. For each assignment, find the number of classes and the total net benefit after deal costs. Is reaching the efficient class count always better here?

> [!check]- Answer & Why  
> **Gym holds the right:** it starts at 3 classes. Dropping the 3rd gains $60 − $20 = $40, which is less than $50. No deal occurs. Total: $150 − $125 = **$25**.
>
> **Clinic holds the right:** it starts at 0. Allowing two classes gains ($80 − $30) + ($50 − $35) = $65, which exceeds $50. They deal. Total: $65 − $50 = **$15**.
>
> **No.** The clinic-right case reaches 2 classes but uses $50 to get there. The gym-right case stays at 3 and ends with more net benefit. Deal costs use up real time and effort, so they count in the total.

> [!question] 4. Spiral link to gains from trade  
> Ben holds the right, and Ana pays him $30 to drop the 4th hour (benefit to Ben $10, harm to Ana $35). Someone says, "Ben gained $30, so Ana must have lost." Evaluate.

> [!check]- Answer & Why  
> Compare each with **no deal**. Ben receives $30 and gives up $10, so he gains $20. Ana pays $30 and avoids $35 of harm, so she gains $5. Both are better off, and the total gain is $25.
>
> The $30 payment is a transfer. The $25 gain comes from stopping an hour whose harm was larger than its benefit. Ana can still resent that Ben holds the right, but agreeing to the deal improves her position given that rule.

### Retention Anchors

**Primitives**

- **Property-right assignment:** who gets to decide.
- **Coase bargaining:** paying to change the level of a spillover.
- **Transaction costs:** the costs of making and keeping the deal.

**Causal edges**

- Clear right → a known starting point and a known payer.
- Gain larger than deal cost → movement toward the efficient level.
- More affected parties → usually higher deal costs → bargaining more likely to fail.
- High deal costs → the assignment can determine the level.

**Refuted misconceptions**

- "Only a mandate works." Private deals can work when rights are clear and dealing is cheap.
- "Same level means the right doesn't matter." It can shift large sums between people.

**Next:** *The Crowded Fishing Bay*.
