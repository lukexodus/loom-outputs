## Costs, Choices and Incentives

### Advance Organizer

You can now measure energy and power, read a power-versus-time graph, and trace feedback loops and networks. None of that says what a **person or company** will do.

Power cases keep asking exactly that. Will the owner run the plant tonight? Keep a spare one ready for emergencies? Repair old equipment or buy new?

This unit gives you one method: **compare what the decider gets and gives up under each choice.** That net result is called the **payoff**.

All numbers here are invented for illustration. We ignore *when* money arrives, which is the subject of the next unit.

> [!question] Entry Prediction  
> A company owns a **gas plant**, a power station that burns gas to make electricity.
>
> - Each day it pays $12,000 for staff, insurance and site rent, whether or not the plant runs.
> - Each megawatt-hour (MWh) it produces costs another $30 in gas and wear.
> - Today it has already agreed to sell 400 MWh at $70 each.
>
> A buyer now offers $45 per MWh for **100 MWh more**. The plant has room to produce it. Should the company accept? Write down your answer and your reason before opening the check.

> [!check]- Answer & Why  
> **Accept.** The extra sale brings in $4,500 and adds only $3,000 of cost, so the company ends the day $1,500 better off.
>
> If you said "refuse, because each MWh costs $60 and $45 is less," you used a tempting number that answers a different question. The next section shows why.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Split the bill

The plant's costs behave in two different ways.

- A **fixed cost** stays the same however much you produce, within the decision you are looking at. Here it is the $12,000 per day.
- A **variable cost** rises and falls with the amount you produce. Here it is $30 for each MWh.

| MWh in the day | Fixed cost | Variable cost | Total cost | Total ÷ MWh |
| --- | --- | --- | --- | --- |
| 100 | $12,000 | $3,000 | $15,000 | $150 |
| 400 | $12,000 | $12,000 | $24,000 | $60 |
| 500 | $12,000 | $15,000 | $27,000 | $54 |
| 800 | $12,000 | $24,000 | $36,000 | $45 |

The last column is the **average cost**: all the cost spread over all the units.

**Marginal cost** is something else. It is the *extra* cost of producing one more unit.

#### Worked Example: the extra 100 MWh

**1. Find the total cost without the new sale.** This is the starting point for comparison.

$$
\$12{,}000 + 400 \times \$30 = \$24{,}000
$$

**2. Find the total cost with it.** The fixed part does not move.

$$
\$12{,}000 + 500 \times \$30 = \$27{,}000
$$

**3. Subtract.** Only the difference is caused by saying yes.

$$
\$27{,}000 - \$24{,}000 = \$3{,}000, \quad \text{or } \$30 \text{ per extra MWh}
$$

**4. Compare with the extra money received.**

$$
100 \times \$45 - \$3{,}000 = +\$1{,}500
$$

**5. Check using the whole day.** Without the sale: $28,000 received minus $24,000 spent is $4,000. With it: $32,500 minus $27,000 is $5,500. The difference is again $1,500.

> [!question] Faded Example 1  
> Another plant has a fixed cost of $8,000 per day and a variable cost of $40 per MWh. It has already sold 200 MWh. A buyer offers $55 per MWh for 50 MWh more, and the plant has room.
>
> Step 1 is done for you: total cost now is $8,000 + 200 × $40 = $16,000, an average of $80 per MWh. Complete steps 2 to 4.

> [!check]- Answer & Why
>
> - Cost with the sale: $8,000 + 250 × $40 = $18,000.
> - Extra cost: $2,000, or $40 per MWh.
> - Gain: 50 × $55 − $2,000 = **+$750, so accept.**
>
> The offer is far below the $80 average, but the average includes $8,000 that the company pays either way. Refusing would not get any of it back.

#### Step 2: A cost that sends no bill

A company has a dam with a **reservoir**, a lake of stored water. It has enough spare water to make 100 MWh, and it can release that water only once today. Wear costs $2 per MWh.

| Release the water | Price per MWh | Money in minus wear |
| --- | --- | --- |
| This afternoon | $40 | $3,800 |
| This evening (assume the price is known) | $90 | $8,800 |

Releasing in the afternoon *looks* like a $3,800 gain. But it uses up water that could have earned $8,800 later.

**Opportunity cost** is the value of the best alternative you give up by making a choice. The afternoon release has an opportunity cost of $8,800:

$$
\$3{,}800 - \$8{,}800 = -\$5{,}000
$$

So the company waits. Notice that what it stores is **water** (a stock). The electricity is made only when the water flows out.

> [!question] Faded Example 2  
> A plant owner bought a load of fuel last month for $20,000. Today the owner can either burn it and sell the electricity for $30,000, or resell the fuel unburned for $35,000. Ignore all other costs. What is the cost of burning it, and what should the owner do?

> [!check]- Answer & Why  
> The cost of burning is the **$35,000** resale money given up. Burning compares as $30,000 − $35,000 = −$5,000, so **resell**.
>
> The $20,000 purchase is the same whichever option is chosen, so it cannot decide between them. Comparing $30,000 with $20,000 makes burning look profitable while hiding a better choice.

#### Step 3: Change the pay, change the choice

A power company states its mission: "Reliable service at the lowest cost." Some old equipment needs attention. Both options below give equally reliable service:

- **Repair:** costs $2 million.
- **Replace:** costs $10 million.

Now try three different ways of paying the company.

| Pay rule | Payoff from repair | Payoff from replace | Money favours |
| --- | --- | --- | --- |
| Flat fee of $12 million; keep what is left | $10 million | $2 million | Repair |
| Costs paid back plus 10% extra | $0.2 million | $1.0 million | Replace |
| Costs paid back exactly | $0 | $0 | Neither |

The mission and the equipment are identical in every row. Only the pay rule changed.

An **incentive** is anything that makes one choice leave the decider better off than another, and so pushes toward it. Under "costs plus 10%", spending $8 million more earns $0.8 million more. That rule rewards **spending**, even when the spending adds nothing to the service.

#### The abstract rule

For any proposed step:

$$
\text{change in payoff} = \text{change in what is received} - \text{change in what is spent or given up}
$$

If the result is above zero, the decider is pushed to take the step. If it is below zero, the decider is pushed away. This is called deciding **at the margin**: looking only at what the step changes.

```mermaid
flowchart TD
    A["Who decides?"] --> B["Name the step and the best alternative"]
    B --> C["What money received differs?"]
    B --> D["What costs differ?"]
    B --> E["What is given up?"]
    C --> F["Change in payoff"]
    D --> F
    E --> F
    F -->|Above zero| G["Predict: takes the step"]
    F -->|Below zero| H["Predict: takes the alternative"]
    X["Amounts identical either way"] -.->|drop out| F
```

---

### First-Principles Mechanism & Misconceptions

#### Why identical amounts drop out

A choice is a comparison. Suppose both options carry the same fixed cost $F$, and they bring in net amounts $A$ and $B$ before that cost:

$$
(A - F) - (B - F) = A - B
$$

$F$ cancels. It affects **how rich or poor** the company is, but not **which option is better**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="13">  
<title>Average cost and marginal cost of the gas plant (svg_diagram)</title>  
<line x1="70" y1="300" x2="615" y2="300" stroke="currentColor" />  
<line x1="70" y1="30" x2="70" y2="300" stroke="currentColor" />  
<polyline fill="none" stroke="currentColor" stroke-width="3" points="137.5,46.9 171.3,114.4 205,148.1 272.5,181.9 340,198.8 407.5,208.9 475,215.6 542.5,220.4 610,224.1" />  
<line x1="70" y1="249.4" x2="610" y2="249.4" stroke="currentColor" stroke-width="3" stroke-dasharray="10 5" />  
<line x1="70" y1="224.1" x2="610" y2="224.1" stroke="currentColor" stroke-dasharray="2 4" />  
<circle cx="340" cy="198.8" r="5" fill="currentColor" />  
<text x="215" y="138" fill="currentColor">Average cost (falls as output grows)</text>  
<text x="350" y="192" fill="currentColor">60 at 400 MWh</text>  
<text x="80" y="218" fill="currentColor">Offer: 45</text>  
<text x="420" y="269" fill="currentColor">Marginal cost: 30</text>  
<text x="62" y="304" text-anchor="end" fill="currentColor">0</text>  
<text x="62" y="253" text-anchor="end" fill="currentColor">30</text>  
<text x="62" y="203" text-anchor="end" fill="currentColor">60</text>  
<text x="62" y="51" text-anchor="end" fill="currentColor">150</text>  
<text x="137.5" y="318" text-anchor="middle" fill="currentColor">100</text>  
<text x="340" y="318" text-anchor="middle" fill="currentColor">400</text>  
<text x="610" y="318" text-anchor="middle" fill="currentColor">800</text>  
<text x="340" y="342" text-anchor="middle" fill="currentColor">MWh produced in the day</text>  
<text x="20" y="20" fill="currentColor">USD per MWh</text>  
</svg>

*The offer line sits below the average cost at 400 MWh but above the marginal cost. The second comparison decides whether to accept.*

#### Misconception 1: "Average cost is the cost of one more"

> [!question] Predict  
> At 400 MWh, the gas plant's average cost is $60. What does producing MWh number 401 add to the bill?

> [!check]- Answer & Why  
> **Refute:** it adds $30, not $60. Total cost goes from $24,000 to $24,030.
>
> **Repair:** average cost answers "what did each unit cost, all bills shared out?" Marginal cost answers "what changes if I make one more?" Use the second for a next-step decision. The average falls here because the same $12,000 is shared over more units.

#### Misconception 2: "An organisation follows its mission however it is paid"

> [!question] Predict  
> A company with a sincere lowest-cost mission moves from the flat fee to "costs plus 10%". Over many years of repair-or-replace choices, what would you expect?

> [!check]- Answer & Why  
> **Refute:** expect a lean toward replacing. The mission did not change, but every extra dollar spent now earns ten cents. Borderline cases become easy to justify as "more reliable."
>
> **Repair:** missions, laws, penalties and reputation do matter, and all can change the payoff or limit the choice. An incentive is a push, not a guarantee. But never predict from the mission statement alone. Check how the decider is paid.

This also means a rule that pays a percentage on spending does **not**, by itself, reward using money carefully.

#### Where the rule needs care

- **Marginal cost can jump.** If the plant is already full, one more MWh may need a second, more expensive unit, or may be impossible.
- **"Fixed" depends on the decision.** Insurance is fixed for today's extra sale. It may be avoidable when deciding whether to keep the plant open next year.
- **A good next step is not a healthy business.** If prices stay above marginal cost but below average cost, the company loses money overall. In time it may close the plant or decline to build another.
- **Money used has an opportunity cost.** Suppose each dollar could earn 4% elsewhere. Replacing then nets $1.0 − $0.4 = $0.6 million, against $0.12 million for repair, so replacing still wins. If each dollar could earn 12% elsewhere, both options lose compared with that alternative, and replacing loses more. The pull toward spending depends on the extra payment beating the next-best use of the money.

---

### Contrasting Cases

**Case A, a start-up cost.** A gas plant is switched off. Starting it costs $5,000, then $30 per MWh. The price is $60.

- To sell 100 MWh: $6,000 − $8,000 = −$2,000. Stay off.
- To sell 300 MWh: $18,000 − $14,000 = +$4,000. Start.

The start-up cost does not grow with each MWh, yet it counts because **starting** causes it.

**Case B, a spare plant.** A backup plant costs $1,000,000 a year to keep ready. In a normal year, its rare sales earn $50,000 above fuel and wear.

| Pay rule | Payoff from keeping it (closing = $0) | Prediction |
| --- | --- | --- |
| Paid only for MWh sold | −$950,000 | Close it |
| Also paid $1,200,000 a year for being ready | +$250,000 | Keep it |

The spare gives **redundancy** that may help prevent a blackout. Its usefulness to everyone else does not automatically pay its owner. A readiness payment should also be lost if the plant fails when called. Otherwise the owner could collect it while neglecting upkeep.

**Case C, a full reservoir.** Rain is coming, and water not released now will spill over the dam unused. The opportunity cost of releasing is now about zero. Even a $40 price beats the $2 wear cost, so release.

**Non-example, a change that does not move the choice.** The gas plant's daily insurance rises, lifting fixed cost from $12,000 to $20,000. Should it still accept 100 MWh at $45?

Yes. The day's result goes from −$4,000 without the sale to −$2,500 with it. The company is poorer, but the gain from accepting is still $1,500.

| Case | What matters at the margin | Does it change the choice? |
| --- | --- | --- |
| Start-up | Start cost, fuel, amount sold | Yes |
| Spare plant | Readiness payment and yearly upkeep | Yes |
| Full reservoir | Alternative use of water disappears | Yes |
| Higher insurance (for today's sale) | Nothing new | **No** |

---

### Exit Check (Unassisted Production)

Answer each one from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain why a cost paid under both options cannot tip a choice between them.

> [!check]- Answer & Why  
> Choosing means comparing the options' payoffs. The shared cost is subtracted from both, so it cancels in the difference. It still affects whether the company makes money overall.

> [!question] 2. Discrimination  
> A plant owner is deciding whether to run one extra hour today. Which of these count?
>
> (a) gas burned in that hour, (b) this year's insurance, already owed, (c) extra wear, (d) money the same gas could fetch if resold instead of burned.
>
> Would your answer about insurance change if the question were whether to own the plant next year?

> [!check]- Answer & Why  
> **(a), (c) and (d)** count. When the gas could be resold, its resale value in (d) *is* the cost of burning it in (a), so count it once, not twice.
>
> (b) does not count for this hour. For next year it can count, because closing or selling the plant could avoid that insurance.

> [!question] 3. Novel transfer  
> A wind farm has no fuel cost. Assume running adds no wear. Its stated mission is "clean power when society needs it."
>
> The price is **−$10 per MWh**, meaning the seller must pay $10 to deliver each MWh. A government also gives the farm a $25 bonus for each MWh delivered.
>
> Does it keep delivering? What if the price falls to −$30?

> [!check]- Answer & Why  
> At −$10: −10 + 25 = **+$15 per MWh, so it keeps delivering**, even though the price signals that extra electricity is unwanted just then.
>
> At −$30: −30 + 25 = **−$5 per MWh, so it has a reason to stop.**
>
> The bonus changes the payoff at the margin. The farm's building cost and mission statement do not appear in this next-MWh calculation.

> [!question] 4. Link back to feedback and delay  
> Many owners are paid only for MWh sold, so they close spare plants. Assume shortages then raise the price. What kind of feedback loop could follow, and why might blackouts still occur?

> [!check]- Answer & Why  
> It could be a **balancing loop**: fewer spares → shortages → higher price → spares pay better → more spares kept or built.
>
> There is a **delay**, because building or restoring a plant takes time. Shortages and blackouts can happen before the correction arrives. The loop also weakens if rules stop the price rising enough, or if owners doubt that high prices will last.

---

### Retention Anchors

**Primitives**

- **Fixed cost:** unchanged by the amount produced, for the decision at hand.
- **Variable cost:** changes with the amount produced.
- **Marginal cost:** the extra cost of one more unit.
- **Opportunity cost:** the value of the best alternative given up.
- **Incentive:** what makes one choice pay the decider better than another.

**Causal edges**

- Same amount under every option → cancels → cannot tip the choice.
- A valuable later use → higher opportunity cost of using something now.
- Pay rule changes → payoff at the margin changes → predicted choice can change.
- Useful to others but unpaid to the owner → the owner may not provide it.

**Refuted**

- "Average cost is the cost of one more." Compare total cost before and after the step.
- "The mission settles the choice, whatever the pay." Check payments, penalties and alternatives.

**The question to carry forward:** *Who decides, and what changes for them if they take this step?*
