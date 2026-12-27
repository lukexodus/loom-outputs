## Rationing Without Price

### Advance Organizer

**Where this fits.** In the last unit, a rent cap set below the market-clearing rent was *binding*: it created a **shortage**, with more people wanting flats than there were flats.

**The problem now.** The shortage does not say *who* gets a flat. Price is no longer allowed to settle that, so something else must. This unit follows who ends up housed, and what people use up while competing.

**Refresher on surplus.** A renter's surplus is the most they would pay minus what the flat costs them. The landlord's surplus is the rent minus the landlord's cost. Total surplus adds the two.

> [!question] Entry Prediction  
> A city caps rent at $600 a month. There are **3 identical flats** and **6 renters**. The flats go first come, first served.
>
| Renter | Most they would pay for the month | What one hour of their time is worth to them |
| --- | --- | --- |
| Ana | $1,100 | $50 |
| Ben | $1,000 | $10 |
| Cora | $900 | $25 |
| Dev | $800 | $5 |
| Eli | $750 | $5 |
| Fay | $700 | $20 |
>
> "What one hour is worth" is the opportunity cost: what the person gives up by spending that hour in a line.
>
> **Commit before reading on:** Which three get the flats? Do they pay only $600?

> [!check]- Answer & Why  
> **Ben, Dev and Eli** get the flats after a 12-hour wait, so each pays more than $600 once time is counted. Ana values a flat most but gets none, because each hour in line is very expensive for her. The line rewards a large gain *relative to the cost of waiting*.

### Intuition to Formalism (Concreteness Fading)

**Simplifying assumptions.** The number of flats stays at 3, so we can study only *who gets them*. Each lease lasts one month. The landlords have no extra cost for letting a flat. Winners live in the flats themselves.

#### Step 1: When price is allowed to decide

With no cap, rent rises until only three people still want a flat. That happens at any rent above $800 and up to $900. Take **$850**.

Ana, Ben and Cora rent the flats. Price did two jobs: it **picked who** got a flat, and it **collected** the payment.

With the cap at $600, all six want a flat. Six people want three flats, so the shortage is 3. The first job is now undone.

**Non-price rationing** means deciding who gets a scarce good by some rule other than who will pay more. Examples are a line, a lottery, personal connections, or a landlord choosing among applicants (called *screening*).

#### Step 2: Worked example, the line

Think of the line as bidding with **hours** instead of dollars.

**(a) How long would each person wait at most?** The gain from a flat is their value minus $600. Divide that by the cost of one hour.

$$
\text{maximum hours}=\frac{\text{value of flat}-600}{\text{cost of one hour}}
$$

| Renter | Gain before waiting | Hour cost | Maximum hours |
| --- | --- | --- | --- |
| Ben | $400 | $10 | **40** |
| Dev | $200 | $5 | **40** |
| Eli | $150 | $5 | **30** |
| Cora | $300 | $25 | 12 |
| Ana | $500 | $50 | 10 |
| Fay | $100 | $20 | 5 |

**(b) How long must the winners wait?** The required wait grows until only three people still find it worthwhile. At 12 hours, Cora is just indifferent and walks away. We assume everyone can tell in advance how long the wait must be.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 310" width="100%" role="img" aria-label="Bar chart of the most hours each renter would wait, with a 12 hour cutoff">  
<title>Who outlasts the line (svg_diagram)</title>  
<g font-family="sans-serif" font-size="13" fill="currentColor">  
<text x="50" y="22" font-size="15" font-weight="bold">Maximum hours each would wait (svg_diagram)</text>  
<line x1="50" y1="250" x2="620" y2="250" stroke="currentColor" stroke-width="1.5" />  
<rect x="70" y="50" width="60" height="200" fill="currentColor" fill-opacity="0.55" />  
<rect x="160" y="50" width="60" height="200" fill="currentColor" fill-opacity="0.55" />  
<rect x="250" y="100" width="60" height="150" fill="currentColor" fill-opacity="0.55" />  
<rect x="340" y="190" width="60" height="60" fill="none" stroke="currentColor" />  
<rect x="430" y="200" width="60" height="50" fill="none" stroke="currentColor" />  
<rect x="520" y="225" width="60" height="25" fill="none" stroke="currentColor" />  
<line x1="50" y1="190" x2="620" y2="190" stroke="currentColor" stroke-width="2" stroke-dasharray="7 5" />  
<text x="620" y="178" text-anchor="end" font-weight="bold">required wait: 12 h</text>  
<g text-anchor="middle">  
<text x="100" y="43">40 h</text>  
<text x="190" y="43">40 h</text>  
<text x="280" y="93">30 h</text>  
<text x="370" y="183">12 h</text>  
<text x="460" y="212">10 h</text>  
<text x="550" y="218">5 h</text>  
<text x="100" y="270">Ben</text>  
<text x="190" y="270">Dev</text>  
<text x="280" y="270">Eli</text>  
<text x="370" y="270">Cora</text>  
<text x="460" y="270">Ana</text>  
<text x="550" y="270">Fay</text>  
<text x="190" y="297">filled: gets a flat</text>  
<text x="460" y="297">outlined: goes without</text>  
</g>  
</g>  
</svg>

**(c) What does each winner really gain?** Subtract both the rent and the value of 12 hours.

| Winner | Value | Rent | Waiting cost | Net gain |
| --- | --- | --- | --- | --- |
| Ben | $1,000 | $600 | 12 × $10 = $120 | $280 |
| Dev | $800 | $600 | 12 × $5 = $60 | $140 |
| Eli | $750 | $600 | 12 × $5 = $60 | $90 |
| **Total** | **$2,550** | **$1,800** | **$240** | **$510** |

#### Step 3: Add up the whole market

|  | Price decides ($850) | Cap plus line |
| --- | --- | --- |
| Renters' total gain | $450 | $510 |
| Landlords' total gain | $2,550 | $1,800 |
| **Total surplus** | **$3,000** | **$2,310** |

The $690 fall has two separate causes.

1. **Misallocation** is when a unit goes to someone who values it less than someone who went without. The three highest values add to $3,000, but the winners' values add to $2,550. The loss is **$450**.
2. **Search and waiting costs** are the time, money and effort spent finding the good and competing for it: queuing, travelling to viewings, filling in forms. Here the loss is **$240**. No landlord or other renter receives those hours.

#### Step 4: The general rule

$$
\text{total surplus}=\text{value to those who get the flats}-\text{search and waiting costs}
$$

This short form works because landlords have no extra cost here. Rent drops out of the total, since what the renter pays is what the landlord receives.

```mermaid
flowchart TD
    A["Binding rent cap"] --> B["Shortage: more renters than flats"]
    B --> C["A non-price rule picks winners"]
    C --> D["Who passes the rule?"]
    C --> E["What do people spend to pass it?"]
    D --> F["Possible misallocation"]
    E --> G["Search and waiting costs"]
    F --> H["Lower total surplus"]
    G --> H
```

**Invariant:** when a binding cap stops price from choosing, always ask two questions: *what test now picks the winners*, and *what does passing it use up?*

### First-Principles Mechanism & Misconceptions

**Why the costs appear.** A capped flat is worth more to many renters than it costs, so getting one is like winning a prize. People will spend time and effort on the prize as long as the expected benefit covers that cost. When there are too few prizes, this competition continues until enough people give up.

In the line, the first person shut out (Cora) sets the required wait. This is the "marginal buyer" idea again, with hours taking the place of dollars.

> [!question] Predict: does the neediest renter get the cheap flat?  
> Someone says, "The cap makes flats cheap, so they go to the people who need them most." Test this against the line.

> [!check]- Answer & Why  
> **Refuted.** The line never asks about need. It selects people whose gain is large compared with the cost of their time. Eli wins and Ana loses, although Ana values a flat $350 more.
>
> **A careful limit:** "value" here means willingness to pay, which depends on income as well as need. A high-paying renter is not necessarily a needy one, so price rationing does not find the neediest either.
>
> **Repair:** identify the test (price, patience, luck, friendship, landlord's preference), then ask what that test actually measures.

> [!question] Predict: is waiting free?  
> Dev stands in line for 12 hours and hands over no money for his place. What did the place cost him?

> [!check]- Answer & Why  
> **It cost him $60**, the value of what he gave up, such as part of a paid shift. So his flat really costs $660.
>
> **Repair:** real cost = rent paid + search and waiting costs. Unlike rent, the waiting cost reaches no one.

**Does the cap help every renter it targets?** No. Compare each person's gain with the $850 market.

| Renter | Market rent | Cap plus line | Result |
| --- | --- | --- | --- |
| Ana | $250 | $0 | worse off |
| Ben | $150 | $280 | better off |
| Cora | $50 | $0 | worse off |
| Dev | $0 | $140 | better off |
| Eli | $0 | $90 | better off |
| Fay | $0 | $0 | unchanged |

Renters as a group gain $60 here ($450 to $510), but that total hides winners and losers.

#### What research shows

The usual textbook analysis of price controls assumes goods still reach the right people despite shortages. Glaeser and Luttmer (2003) tested this for New York City and concluded that a significant share of apartments appears to be misallocated across demographic groups. [econpapers.repec.org](https://econpapers.repec.org/RePEc:aea:aecrev:v:93:y:2003:i:4:p:1027-1046)

For waiting, Deacon and Sonstelie (1989) studied price controls with lines. Their abstract argues that the costs of competing, including queuing time, may exceed the amount the controls shift from suppliers to consumers. Note the word "may": it is not true of every line. I checked both studies through their abstracts, not their full texts. [ideas.repec.org](https://ideas.repec.org/a/oup/ecinqu/v27y1989i2p179-96.html)

### Contrasting Cases

The six renters and three flats stay the same. Only the rule or the numbers change.

**Equal time costs.** Suppose every renter's hour is worth $10. The maximum waits become 50, 40, 30, 20, 15 and 10 hours. The required wait is 20 hours, set by Dev. Ana, Ben and Cora win, and each burns $200.

**Connections.** The building manager hands the flats to her friends Dev, Eli and Fay. Assume nobody spends anything to befriend her.

| Rule | Winners | Misallocation | Waiting cost | Total surplus |
| --- | --- | --- | --- | --- |
| Price at $850 | Ana, Ben, Cora | $0 | $0 | $3,000 |
| Line, unequal time costs | Ben, Dev, Eli | $450 | $240 | $2,310 |
| Line, equal time costs | Ana, Ben, Cora | $0 | $600 | $2,400 |
| Connections | Dev, Eli, Fay | $750 | $0 | $2,250 |

The equal-cost line reaches the "right" people and still wastes $600. Each winner's real cost is $800, far above the $600 cap.

**Screening.** A landlord picks applicants who seem least likely to pay late. This selects on what matters to the landlord, which need not match who values the flat most. Applicants may also spend time gathering documents and attending viewings. The size of each loss depends on the details.

**Non-example.** Set the cap at $950 instead. The $850 market rent is below it, so the cap is **not binding**. Price still picks Ana, Ben and Cora, and the cap causes no non-price rationing.

> [!question] Faded Example: a lottery  
> The city draws three names at random. Entering requires a 2-hour visit to register.
>
> **Step 1 (done for you).** If all six enter, each has a 3/6 = 0.5 chance. Ana's expected gain is 0.5 × $500 = $250. Her entry cost is 2 × $50 = $100. She enters.
>
> **Step 2.** Does Fay enter?
>
> **Step 3.** Find the total entry cost for all six.
>
> **Step 4.** Find the expected total value of the flats to the winners, then the expected total surplus.

> [!check]- Answer & Why  
> **Step 2:** Yes. Her expected gain is 0.5 × $100 = $50, above her cost of $40. Checking the others the same way shows that all six enter.
>
> **Step 3:** $100 + $20 + $50 + $10 + $10 + $40 = **$230**. Losers pay this too.
>
> **Step 4:** Each value has a 0.5 chance of receiving a flat: 0.5 × $5,250 = **$2,625**. Expected total surplus is $2,625 − $230 = **$2,395**. Expected misallocation is $375.
>
> Here the lottery beats the unequal-cost line ($2,310) but not the price outcome ($3,000). The ranking between non-price rules depends on the numbers.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a binding cap can lower total surplus even when the number of flats does not change.

> [!check]- Answer & Why  
> More people want flats than can have them, so a non-price rule must choose. The rule may give flats to people who value them less than others who go without (**misallocation**). People may also use up time and money to pass the rule (**search and waiting costs**). Both can happen with the same number of flats.

> [!question] 2. Discrimination  
> Which of these is non-price rationing caused by a shortage?  
> (a) A theatre raises ticket prices until demand just matches the seats.  
> (b) A free clinic has 30 slots a day, far fewer than the people wanting them, and serves whoever arrives first.  
> (c) A shop has stock for every customer at its price, but has a short line at the single cashier.

> [!check]- Answer & Why  
> **Only (b).** Arrival order decides who gets a scarce slot. In (a), price does the choosing. In (c), the line costs time, but everyone still gets the good, so it is not deciding who goes without.

> [!question] 3. Novel transfer  
> Two concert tickets sell at $20 each to the first in line.
>
| Person | Value of ticket | Hour cost |
| --- | --- | --- |
| P | $120 | $40 |
| Q | $80 | $10 |
| R | $60 | $5 |
| S | $50 | $15 |
>
> Find the winners, the required wait, the total waiting cost and the misallocation.

> [!check]- Answer & Why  
> Maximum waits: P = 100/40 = 2.5 h, Q = 60/10 = 6 h, R = 40/5 = 8 h, S = 30/15 = 2 h.
>
> **Q and R** win. The third-longest wait, P's **2.5 hours**, sets the line.
>
> **Waiting cost:** 2.5 × $10 + 2.5 × $5 = **$37.50**.
>
> **Misallocation:** the best pair is P and Q, worth $200. The winners' values are $140, so the loss is **$60**. P values the ticket most but has the most expensive time.

> [!question] 4. Spiral link: one more shift  
> Return to the flats. Dev is offered extra work, so his hour is now worth $20. Who wins, how long is the wait, and does a shorter line mean less is burned?

> [!check]- Answer & Why  
> Dev's maximum wait falls to $200 / $20 = **10 hours**. The ranking is now Ben 40, Eli 30, Cora 12, then Ana and Dev at 10. The required wait falls to **10 hours**, and **Ben, Eli and Cora** win.
>
> **Waiting cost:** $100 + $50 + $250 = **$400**, up from $240.
>
> The line is **shorter but more expensive**, because Cora's hours are worth more than Dev's. Count the value of the time, not only the hours. A change in one person's opportunity cost changed both the winners and the wait.

### Retention Anchors

**Primitives**

- **Non-price rationing:** a rule other than willingness to pay more picks who gets the scarce good.
- **Search and waiting costs:** what people use up to find the good and compete for it.
- **Misallocation:** someone who values the unit less gets it while someone who values it more goes without.

**Causal edges**

- Binding cap → shortage → another rule must choose.
- Rule → who wins → possible misallocation.
- Rule → what competitors spend → lost surplus.
- Time is costlier to someone → they will wait fewer hours.

**Refuted misconceptions**

- "The cheap flat goes to whoever needs it most." The rule selects for whatever it tests.
- "Waiting costs nothing." The time has an opportunity cost.
- "A cap helps every renter it targets." Some gain, some lose, and some are unaffected.
