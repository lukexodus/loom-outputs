## Location TCO and the Break-Even Tariff

### Advance Organizer

A chip plant shows why relocating is more than a price comparison. TSMC, a Taiwanese chipmaker, pushed production at its planned Arizona plant from late 2024 to 2025, pointing to a shortage of skilled workers and higher costs than in Taiwan. A new site does not start at full speed on day one, and that gap costs money. [Bloomberg](https://www.bloomberg.com/news/articles/2023-07-20/tsmc-to-delay-us-fab-production-until-2025-over-worker-shortages)

**Goal:** compare distant, nearby and home-country production on one basis, then find the import duty rate that makes two of them cost the same.

**Three location moves**

| Term | Meaning | Watch for |
| --- | --- | --- |
| **Reshoring** | Bringing production back to the home country where you sell | A new plant, new workers, possibly the same imported parts |
| **Nearshoring** | Moving production to a country close to the home market | Shorter transit, but still an import |
| **Friendshoring** | Moving production to a country seen as a trusted political partner | It may be far away, so transit savings may not appear |

Here, **offshore** means made in a distant country and shipped in. A **tariff** is an import duty. In this unit it is a percentage of the **customs value** (the value the customs authority charges duty on).

**What you already know**

- *The cheapest price can be the costliest supplier:* total cost of ownership (TCO) adds every cost that a choice causes.
- *Relevant cost and break-even volume:* count only costs that differ between the choices, and leave out sunk (already spent) money.
- *Break-even reasoning:* set two totals equal and solve for the one unknown.

**Use this procedure** when a plan proposes moving a source and someone claims that a tariff, a wage gap or a disruption settles the question.

> [!question] Entry Prediction  
> A distant supplier charges $40 for a circuit board. Making it at home costs $44 in materials, labor and energy. A manager says: "That is 10% more, so any tariff above 10% makes home production cheaper."
>
> Predict: is the true break-even tariff exactly 10%, higher, lower, or impossible to tell? Name one missing cost on each side.

> [!check]- Answer & Why  
> **It is impossible to tell from these two numbers.** The $40 leaves out freight, clearance, inventory and quality losses, which make offshore dearer. The $44 leaves out the plant's yearly fixed cost and the cost of getting it running, which make home production dearer. In the worked example below, the full answer is 13.75%, and even above that rate home production is still not the cheapest option.

### Conceptual Why + Worked Example

#### Two new ideas

**Ramp-up and transition cost** is the extra money spent to get from the old source to a working new one. It includes qualifying the new source, training workers, scrap while the process is still unreliable, and running old and new sources side by side.

The **break-even tariff rate**, $t^*$, is the duty rate at which two options have equal TCO per unit.

A tariff adds nothing to home production's efficiency. It only raises the cost of the dutied import. So you first need each option's cost **without** duty, then ask how much duty would close the gap.

```mermaid
flowchart TD
    A["1. Fix one basis: unit, delivery point, volume, years"] --> B["2. Build each option's cost before duty"]
    B --> C["3. Spread one-time ramp-up cost over units"]
    C --> D["4. Add duty only where it is actually charged"]
    D --> E["5. Set two totals equal and solve for t*"]
    E --> F["6. Stress-test volume, ramp-up and disruption"]
    F --> G["7. Judge risk separately from average cost"]
```

#### The case

A pump maker buys 100,000 motor-control boards a year and evaluates over 5 years (the **horizon**). Holding stock costs 25% of its value per year.

The offshore quote is **FCA**: the seller hands the goods to the buyer's carrier, and the buyer pays the main freight and import duty. The customs value here is the $40 price. Some customs authorities also add freight and insurance, so check the rule that applies.

#### Steps 1 to 3: one ledger

Every column ends at the same place, the buyer's assembly dock.

| Cost per unit | Offshore | Nearby | Home | Why it is there |
| --- | --- | --- | --- | --- |
| Price, or variable production cost | $40.00 | $46.00 | $44.00 | The visible number |
| Freight and insurance | 3.00 | 1.00 | 0.00 | Distance costs money |
| Clearance and handling | 0.50 | 0.50 | 0.00 | Imports cross a border |
| In-transit stock | 1.10 | 0.22 | 0.00 | 40, 7 and 0 days at sea or on the road |
| Buffer stock | 1.64 | 0.47 | 0.30 | 60, 15 and 10 days of cover |
| Poor quality | 1.20 | 1.00 | 0.80 | Scrap, rework, returns |
| Expected disruption loss | 0.56 | 0.31 | 0.40 | Frequency times loss, per unit |
| Yearly fixed plant cost | 0.00 | 0.00 | 5.00 | $500,000 ÷ 100,000 units |
| Ramp-up and transition | 0.00 | 1.00 | 3.00 | One-time cost ÷ 500,000 units |
| **Total before duty** | **$48.00** | **$50.50** | **$53.50** |  |

Two calculations show the method:

- Offshore in-transit stock is $\$40 \times 0.25 \times 40/365 = \$1.10$.
- Home ramp-up is $\$1{,}500{,}000 \div (100{,}000 \times 5) = \$3.00$. The nearby ramp-up is $500,000, or $1.00 per unit.

Offshore has no transition cost because it is the current source. Home-plant inbound freight is already inside the $44.

#### Steps 4 and 5: add duty and solve

Assume offshore boards pay the tariff and nearby boards enter duty-free. That is an assumption to verify in a real case.

$$
\text{Offshore} = 48 + 40t \qquad \text{Nearby} = 50.50 \qquad \text{Home} = 53.50
$$

**Home against offshore:**

$$
48 + 40t = 53.50 \;\Rightarrow\; t^* = \frac{53.50 - 48}{40} = 13.75\%
$$

The top of the fraction is the cost gap to close. The bottom is the value the duty is charged on. Do not divide by the $48 total, because customs does not charge duty on your inventory or quality costs.

**Nearby against offshore:**

$$
t^* = \frac{50.50 - 48}{40} = 6.25\%
$$

| Tariff on offshore boards | Cheapest option | Why |
| --- | --- | --- |
| Below 6.25% | Offshore | Duty is too small to close either gap |
| Above 6.25% | Nearby | It crosses offshore first |
| Above 13.75% | Still nearby | Home now beats offshore, but not nearby ($53.50 > $50.50) |

So a tariff can push production **away from offshore without bringing it home**.

A real case shows the same pattern. US duties on washing machines from South Korea in 2012 led production to move to China, and US washer prices fell. When 2018 tariffs covered nearly all sources, foreign producers did shift some work to the US, and washer prices rose nearly 12 percent. [The Production Relocation and Price Effects of U.S. Trade Policy: The Case of Washing Machines +2](https://www.nber.org/index%2Ephp/papers/w25767)

#### Step 6a: is it mainly about wages?

Labor is $10 of the home cost and an estimated $4 of the offshore price. Here is the whole home-minus-offshore gap.

| Source of difference | Home minus offshore |
| --- | --- |
| Labor | +$6.00 |
| Other production cost | −2.00 |
| Freight and clearance | −3.50 |
| Inventory | −2.44 |
| Quality and disruption | −0.56 |
| Yearly fixed plant cost | +5.00 |
| Ramp-up and transition | +3.00 |
| **Net gap before duty** | **+$5.50** |

Wages matter, but fixed and ramp-up costs together ($8.00) outweigh them, while distance-related lines pull the other way.

#### Step 6b: move volume and ramp-up

At other volumes, assume the other per-unit lines stay unchanged. Home cost is then $45.50 + 800{,}000/Q$, where $Q$ is annual volume. The $800,000 is the $500,000 yearly fixed cost plus one fifth of the ramp-up.

**Break-even tariff falls as volume rises (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 370" role="img" aria-label="Break-even tariff against annual volume (svg_diagram). The home versus offshore break-even rate falls from 33.75 percent at 50,000 units to zero at 320,000 units. The nearby versus offshore rate falls more gently. The two cross at 175,000 units." width="100%" font-family="sans-serif" font-size="13">  
<title>Break-even tariff against annual volume (svg_diagram)</title>  
<line x1="70" y1="290" x2="620" y2="290" stroke="currentColor" />  
<line x1="70" y1="40" x2="70" y2="290" stroke="currentColor" />  
<g fill="currentColor" text-anchor="end"><text x="62" y="294">0%</text><text x="62" y="234">10%</text><text x="62" y="174">20%</text><text x="62" y="114">30%</text><text x="62" y="54">40%</text></g>  
<g fill="currentColor" text-anchor="middle"><text x="70" y="310">50k</text><text x="160" y="310">100k</text><text x="295" y="310">175k</text><text x="430" y="310">250k</text><text x="556" y="310">320k</text><text x="345" y="338">Annual volume (units)</text></g>  
<polyline fill="none" stroke="`#2563eb`" stroke-width="3" points="70,87.5 92.5,135.5 115,167.5 160,207.5 205,231.5 250,247.5 295,258.9 340,267.5 430,279.5 556,290" />  
<polyline fill="none" stroke="`#d97706`" stroke-width="3" stroke-dasharray="7 5" points="70,237.5 115,247.5 160,252.5 250,257.5 340,260 430,261.5 556,262.8" />  
<circle cx="160" cy="207.5" r="5" fill="`#2563eb`" />  
<circle cx="295" cy="258.9" r="5" fill="currentColor" />  
<g fill="currentColor"><text x="172" y="202">13.75% at 100k</text><text x="105" y="100">Solid: home vs offshore</text><text x="440" y="250">Dashed: nearby vs offshore</text><text x="285" y="228">Curves cross at 175k</text></g>  
<line x1="315" y1="233" x2="297" y2="253" stroke="currentColor" />  
</svg>

- At 50,000 units, home needs a **33.75%** tariff to match offshore.
- Above **175,000** units, home production is cheaper than nearby.
- At **320,000** units, home matches offshore with **no tariff**. This is a break-even volume.

For ramp-up at 100,000 units a year, each extra $500,000 adds $1.00 per unit and raises $t^*$ by 2.5 percentage points. Doubling ramp-up to $3 million gives 21.25\%. Keeping it at $1.5 million but shortening the horizon to 3 years gives 18.75%.

### Faded Example

A sensor maker needs 50,000 units a year over 4 years. Stock costs 20% per year. The tariff applies only to the offshore unit.

| Given, per unit unless stated | Value |
| --- | --- |
| Offshore price and customs value | $30.00 |
| Offshore freight and clearance | $4.00 |
| Offshore in-transit stock (36.5 days) | $0.60 |
| Offshore buffer stock (73 days) | $1.20 |
| Offshore quality and expected disruption | $1.20 |
| Home production, including quality, inventory and disruption | $36.00 |
| Home yearly fixed cost (total) | $200,000 |
| Home one-time ramp-up (total) | $400,000 |

> [!question] Fill the missing steps
>
> 1. Offshore total before duty = ______
> 2. Home fixed cost per unit is $4.00. Ramp-up per unit = ______
> 3. Home total = ______
> 4. $t^*$ = ______. Who is cheaper at a 25% tariff?
> 5. Ships now take a longer route, as when carriers avoided the Red Sea. Transit grows by 14.6 days and freight by $1.50. Hold buffer stock fixed. Find $t^*$ if this lasts all 4 years, and if it lasts only 1 of the 4.

> [!check]- Answer & Why
>
> 1. $30 + 4 + 0.60 + 1.20 + 1.20 = \$37.00$.
> 2. $400{,}000 \div (50{,}000 \times 4) = \$2.00$. Divide by **all units in the horizon**, not one year's units.
> 3. $36 + 4 + 2 = \$42.00$.
> 4. $(42 - 37)/30 = 16.7\%$. At 25%, offshore is $37 + 7.50 = \$44.50$, so home wins by $2.50.
> 5. Extra in-transit cost is $30 \times 0.20 \times 14.6/365 = \$0.24$. With freight, offshore rises by $1.74.
>    - All 4 years: offshore is $38.74, so $t^* = 3.26/30 = 10.9\%$.
>    - 1 year of 4: the average rise is $0.435, so $t^* \approx 15.2\%$.
>
> **Why it matters:** applying a crisis freight rate to every year of a long decision overstates the case for moving.

### Boundary Conditions & Failure Modes

#### When the simple formula breaks

$t^* = \text{cost gap} \div \text{customs value}$ works only when the duty hits **one side**.

| Situation | What goes wrong | Repair |
| --- | --- | --- |
| Home plant imports parts that pay duty | Both totals rise with $t$ | Write both as functions of $t$, then solve |
| Same duty rate hits offshore and nearby | The pricier import pays more duty. Here $50.50 + 46t$ always exceeds $48 + 40t$ | Compare the two equations, not only the totals before duty |
| $t^*$ is negative and only offshore is dutied | Home is already cheaper with no duty | Do not credit the move to the tariff |
| Duty is a fixed amount per unit | A percentage is not needed | Break-even duty equals the cost gap |
| Supplier cuts price, or home rivals raise theirs | Your inputs move when the tariff does | Recalculate with the new prices |

#### Contract trap: who actually pays the new duty?

Suppose the supplier quoted **DDP** (delivered duty paid), and the tariff then rises. The seller owes the duty under DDP, so do not add it to the buyer's TCO a second time. The buyer's price changes only if the contract allows it, for example through a price-adjustment clause, or when the contract is renegotiated. Under FCA, the buyer pays the higher duty.

#### What $t^*$ does not tell you

- **Whether the tariff will last.** A plant may run for many years while a duty changes within months. Test a range of rates.
- **Whether ramp-up will go to plan.** Test a delay and a low-output case.
- **Timing of money.** Ramp-up is paid early and savings arrive later. Spreading it evenly ignores opportunity cost, so it usually makes $t^*$ look **too low**.
- **Whether risk falls.** One home plant can be a single point of failure. Two suppliers that buy from the same tier-2 chip fab (your supplier's supplier) can stop together.
- **Whether the policy is wise.** Arguments about security or jobs need their own evidence. In the washer study, the authors estimated about 1,800 added jobs, at a yearly consumer cost near $815,000 each. [aeaweb](https://www.aeaweb.org/research/washing-machines-2018-tariffs-effect)

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A firm buys 80,000 units a year and evaluates over 5 years.
>
> - **Offshore, FCA:** price and customs value $50.00, freight and insurance $5.00, clearance $0.80, inventory $2.20, quality and expected disruption $1.00.
> - **Home:** production including quality, inventory and disruption $54.00, yearly fixed cost $600,000, one-time ramp-up $2,400,000. A $1,000,000 site study has already been paid for.
> - **Nearby:** $62.00 all-in, duty-free.
>
> (a) Find $t^*$ for home against offshore.  
> (b) Which of the three is cheapest at a 25% tariff?  
> (c) Volume doubles to 160,000. Hold nearby at $62.00. Recompute (a) and (b).

> [!check]- Answer & Why  
> **(a)** Offshore is $59.00. Home is $54 + 7.50 + 6.00 = \$67.50$. So $t^* = 8.50/50 = 17\%$. The site study is sunk, so it is left out.
>
> **(b)** Offshore is $59 + 12.50 = \$71.50$, home is $67.50 and nearby is $62.00. **Nearby wins**, although the tariff is well above 17%. Passing one break-even rate only settles that one pair.
>
> **(c)** Home is $54 + 3.75 + 3.00 = \$60.75$, so $t^* = 1.75/50 = 3.5\%$. At 25%, **home now wins**. The fixed and ramp-up costs are shared over twice as many units.

> [!question] Transfer: the imported chip  
> An offshore finished module has a customs value of $60 and costs $68 before duty. Assembling it at home costs $80 before duty, including ramp-up. The home plant still imports a chip with a customs value of $36. The same tariff rate applies to modules and chips. Both routes get the chip from one foundry.
>
> Find $t^*$. Who is cheaper at 25%? Does reshoring remove the chip risk?

> [!check]- Answer & Why  
> **Break-even:**
>
> $$
> 68 + 60t = 80 + 36t \;\Rightarrow\; 24t = 12 \;\Rightarrow\; t^* = 50\%
> $$
>
> Ignoring the duty on the chip would give $12/60 = 20\%$, which is badly wrong. The tariff's net help to home assembly applies only to the $24 difference in dutied value.
>
> **At 25%:** offshore is $83 and home is $89, so offshore is still cheaper.
>
> **Risk:** the chip chokepoint remains. A foundry stoppage can halt both routes, and using two module assemblers that both depend on it would not help. Options that address it include chip buffer stock, reserved capacity, or a design that accepts a substitute chip.
>
> If the imported parts were worth as much as the finished module or more, no positive tariff rate at this equal rate would close the gap.

### Retention Anchors

**Decision triggers**

| When you hear | Do this |
| --- | --- |
| "The tariff makes home production cheaper" | Calculate $t^*$, then check duty on imported parts |
| "It comes down to wages" | Write out every line of the cost gap |
| "Our volume will grow" | Recalculate at low, expected and high volume |
| "Moving home removes the risk" | Trace tier 2 and check for one shared point of failure |

**Invariants**

- Same unit, delivery point, volume and horizon for every option.
- Duty is charged on customs value, not on TCO.
- With one-sided duty: $t^* = (\text{other option's TCO} - \text{dutied option's TCO before duty}) \div \text{customs value}$.
- More ramp-up cost raises the home option's $t^*$. More volume usually lowers it, because fixed costs are shared.
- Check all pairs, including nearby.

**Error traps**

- Comparing a factory price with a delivered cost.
- Dividing ramp-up by one year's volume.
- Adding duty to a DDP price that already includes it.
- Counting sunk money.
- Treating a lower average cost as proof of lower risk.

The duty-free assumption for the nearby option raises the next question: what decides which country a product counts as coming from?
