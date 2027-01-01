## Why One Set of Wires

### Advance Organizer

Earlier you met the people in the power sector: **generators** make electricity, a **system operator** keeps supply and demand balanced, a **utility** delivers it, and a **regulator** (the commission) oversees prices. This unit asks why some of those jobs are done by competing firms and others by a single approved company.

You need two refreshers. A **fixed cost** is paid however much you produce, while **marginal cost** is the cost of one more unit. A **rate-case filing** is a utility's request to the commission to collect a certain amount of money, together with what that would do to customers' bills.

> [!question] Entry Prediction  
> A utility files to raise bills so it can pay for poles, wires and transformers. At the hearing, a resident says: "Let a second company string its own wires down our streets. Competition will cut our bills."
>
> If a second company does this, will the **total** yearly cost of delivering the town's power fall, stay about the same, or rise? Commit to an answer and a reason.

> [!check]- Answer & Why  
> It will most likely **rise, by a lot**. The town uses the same electricity as before, but now pays for two sets of poles and wires to deliver it. Competition can push a company to trim waste, but the trimming would have to be large enough to pay for an entire second network.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete town

Picture a street with six houses. One company's poles reach all six. A rival that wants to offer service to *any* of those houses must run its own poles past *all* of them, even if only three sign up.

<!-- tapestry-visual:start id=ch07.it01.v1 -->
![Left: six houses served by one pole line. Right: the same six houses with two parallel pole lines, each passing every house and connected to three of them.](Attachments/ch07_it01_v1.jpg)
*The houses and their electricity use are the same; only the amount of hardware changes.*
<!-- tapestry-visual:end id=ch07.it01.v1 -->

Now scale up to a town of 10,000 homes, each using 6 MWh a year, for 60,000 MWh in total. All figures are illustrative.

#### Worked Example: one network versus two

**Given.** One wires network has a fixed cost of $6,000,000 a year. This is the yearly payment that repays the construction money, plus upkeep. Its marginal cost is $5 per MWh delivered.

| Step | One network | Why this step |
| --- | --- | --- |
| 1. Fixed cost | $6,000,000 | The poles must exist before the first MWh moves. |
| 2. Delivery cost | 60,000 × $5 = $300,000 | This part grows with use. |
| 3. Total | $6,300,000 | Everything customers must cover. |
| 4. Per MWh | $6,300,000 ÷ 60,000 = **$105** | Spreads the total over what is delivered. |
| 5. Per home | $105 × 6 = **$630** | Turns it into a yearly bill. |

Now add a rival. Each company serves half the town. Each network costs a bit less than before, say $5,500,000, because it carries less power. It is not half price, because it still needs poles past every house.

| Step | Two networks | Why this step |
| --- | --- | --- |
| 1. Fixed cost | 2 × $5,500,000 = $11,000,000 | Most of the hardware is repeated. |
| 2. Delivery cost | $300,000 | Total electricity has not changed. |
| 3. Total | $11,300,000 |  |
| 4. Per MWh | about **$188** | Same 60,000 MWh, much more cost. |
| 5. Per home | **$1,130** | $500 more than with one network. |

**How much leaner would rivalry need to make them?** Total cost must fall from $11.3 million to below $6.3 million, a cut of about 44%. Even an impressive 10% saving leaves $10.17 million.

#### Step 2: The picture

The curve shows cost per MWh for one town network. The more energy crosses the same wires, the more thinly the fixed cost is spread.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 310" width="100%" role="img" aria-label="(svg_diagram) Cost per MWh of a town wires network falls as more energy crosses it">   
<title>(svg_diagram) Cost per MWh of a town wires network falls as more energy crosses it</title>   
<line x1="60" y1="260" x2="560" y2="260" stroke="currentColor" stroke-width="1.5" />   
<line x1="60" y1="260" x2="60" y2="20" stroke="currentColor" stroke-width="1.5" />   
<polyline points="120,28.6 140,85.7 180,142.9 220,171.4 260,188.6 300,200 360,211.4 420,219 540,228.6" fill="none" stroke="`#2563eb`" stroke-width="3" />   
<line x1="300" y1="260" x2="300" y2="152.4" stroke="currentColor" stroke-dasharray="4 4" />   
<circle cx="300" cy="200" r="5" fill="`#2563eb`" />   
<circle cx="300" cy="152.4" r="5" fill="`#dc2626`" />   
<text x="310" y="148" font-size="13" fill="currentColor">Two networks: about 188</text>   
<text x="310" y="194" font-size="13" fill="currentColor">One network: 105</text>   
<text x="180" y="278" font-size="12" text-anchor="middle" fill="currentColor">30,000</text>   
<text x="300" y="278" font-size="12" text-anchor="middle" fill="currentColor">60,000</text>   
<text x="420" y="278" font-size="12" text-anchor="middle" fill="currentColor">90,000</text>   
<text x="540" y="278" font-size="12" text-anchor="middle" fill="currentColor">120,000</text>   
<text x="310" y="300" font-size="13" text-anchor="middle" fill="currentColor">MWh delivered per year</text>   
<text x="66" y="16" font-size="13" fill="currentColor">USD per MWh (svg_diagram)</text>   
</svg>

#### Step 3: The abstract rule

For total fixed cost $F$, marginal cost $m$ and quantity $Q$:

$$
\text{Total cost} = F + mQ \qquad \text{Cost per unit} = \frac{F}{Q} + m
$$

- **Economies of scale:** cost per unit falls as quantity rises. Here the cause is that $F/Q$ shrinks.
- **Natural monopoly:** one provider can serve the **whole market demand** at lower total cost than two or more providers could.

The word "natural" means the single-provider advantage comes from the cost structure itself. A law granting one company the territory does not create that advantage.

### First-Principles Mechanism & Misconceptions

#### Why rivalry over wires does not last

> [!question] Predict  
> Both companies have already built their networks. A home is deciding between them. What is the lowest price per MWh at which a company still gains by winning that home, and what happens if both chase customers that way?

> [!check]- Answer & Why  
> Just above **$5**, the marginal cost. The poles are already paid for or owed, so any price above $5 brings in something. If rivalry drives prices toward $5, neither company can cover its $5,500,000 fixed cost.
>
> Even if both held the price at $105, each would collect 30,000 × $105 = $3,150,000 against a cost of $5,650,000. The likely endings are failure, merger or a large price rise, which leaves one network or an expensive pair.

#### Refuting "competition lowers cost everywhere, wires included"

- **The claim:** rivalry makes firms efficient, so more rival firms means cheaper power.
- **Why it fails for wires:** rivalry may shrink some costs, but building a second network *adds* a large cost that serves no new demand.
- **The repair:** ask, "Does a second provider have to pay a large fixed cost again to serve the same customers?" If yes, duplication works against competition. If no, competition is possible.

Competition can still help with wires in another form. A utility or commission can collect bids from several firms to build or repair **one** line. Firms compete for the job without leaving behind two networks.

#### Why generation is different

A power plant also has a large fixed cost. Suppose a plant costs $30,000,000 a year, plus $30 per MWh to run, and can make at most 1,000,000 MWh a year.

| Output (MWh/year) | Cost per MWh |
| --- | --- |
| 250,000 | $150 |
| 500,000 | $90 |
| 1,000,000 (full) | $60 |

So a plant has economies of scale, but they run out when it is full. A region needing 10,000,000 MWh needs about ten such plants **whoever owns them**. Ten owners pay the same ten fixed costs as one owner would. Nothing is duplicated, so the owners can compete to sell. (Real systems also need spare plants to cover the peak and failures.)

The diagram is simplified. Rivals can only compete if all of them can use the shared wires on fair, equal terms. Economists describing US restructuring have noted that transmission and distribution still look largely like natural monopolies, while efficient power plants are small enough for generators to compete. [justice](https://www.justice.gov/atr/public/eag/232692.htm)

#### The regulatory compact

One network is cheapest, but a sole seller could charge far more than cost, because customers have nowhere else to go. The usual answer is a **regulatory compact**: an understanding, built from laws and commission decisions more than from one signed contract, that trades protection for obligations.

| The utility gets | The utility owes |
| --- | --- |
| An **exclusive service territory** (no rival wires) | Service to everyone in that territory who qualifies |
| A chance to recover reasonable costs | Prices that the commission must approve |
| A chance to earn a fair payment on money it has tied up | Reliability and safety standards |

Note the word *chance*: the compact does not guarantee a profit.

In the town, the commission might approve $105 per MWh, which collects $105 × 60,000 = $6,300,000. The rate-case filing is this compact in action: the utility shows its costs and asks, and the commission decides.

**Regulated does not mean rewarded for thrift.** If prices are set to cover spending, a utility that cuts costs may simply see its next approved price come down. The bare promise therefore gives weak reason to economize. The next units examine how the payment is built and what it rewards.

#### Boundary conditions

- **One network is not one line.** A grid can have parallel paths so that it survives losing one (N−1). A planned spare is different from a rival's duplicate.
- **Falling sales raise the unit price.** If town deliveries drop to 48,000 MWh and everything is collected per MWh, the price becomes $6,240,000 ÷ 48,000 = $130.
- **A cheap plant is only part of the bill.** A generator's levelized cost (LCOE) does not include the town's wires or everything needed to keep the system reliable.
- **"Can compete" does not mean "will be cheaper."** A review of twenty years of US restructuring found real efficiency gains in generation, but disappointment over promised price cuts, with fuel prices and technology moving rates more than restructuring did. [nber](https://www.nber.org/papers/w21113)

### Contrasting Cases

#### Faded example: your turn

> [!question] Complete the calculation  
> A town has 4,000 homes, each using 5 MWh a year. One network has a fixed cost of $2,000,000 a year. With two networks, each has a fixed cost of $1,900,000. Marginal cost is $10 per MWh.
>
> Find the cost per MWh with one network and with two. Then say what share of the two-network cost would have to disappear to match one network.

> [!check]- Answer & Why  
> Demand is 4,000 × 5 = 20,000 MWh, so delivery cost is $200,000 in both cases.
>
> - One network: $2,200,000 ÷ 20,000 = **$110**.
> - Two networks: $3,800,000 + $200,000 = $4,000,000, or **$200** per MWh.
> - Required cut: (4,000,000 − 2,200,000) ÷ 4,000,000 = **45%**.
>
> The delivery cost cancels out of the comparison. The whole gap of $1,800,000 comes from paying fixed costs twice instead of once.

#### Side by side

| Case | Would a second provider duplicate fixed cost for the same demand? | Verdict |
| --- | --- | --- |
| Street wires in a town | Yes, nearly all of it | Natural monopoly |
| Many plants in a large regional market | No, each serves a different slice of demand | Competition is possible |
| Plants on a small island needing 400,000 MWh | Yes, one plant could cover it all | Can be a natural monopoly |
| **Non-example:** firms selling and billing power over shared wires | Little, since no new wires are built | Not a natural monopoly on these grounds |

The island uses the plant from the table above. One plant costs $30,000,000 ÷ 400,000 + $30 = **$105** per MWh. Two plants splitting the demand cost $60,000,000 ÷ 400,000 + $30 = **$180**. The label "generation" does not settle the question. **Market size relative to fixed cost** does. A real island may still need a second unit for backup, which is paid for reliability.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why local wires are usually run by one regulated company.

> [!check]- Answer & Why  
> Wires have a large fixed cost and a small marginal cost. A rival must repeat most of that fixed cost to reach the same customers, so two networks cost far more than one. Because the single provider then faces no rival, a commission oversees its prices and service.
>
> A complete answer needs both halves: why there is **one** provider, and why that provider is **regulated**.

> [!question] 2. Discrimination  
> A factory's cost per unit falls until it makes 50,000 units a year, then stops falling. The market buys 5,000,000 units a year. Are there economies of scale? Is it a natural monopoly?

> [!check]- Answer & Why  
> **Yes** to economies of scale, up to 50,000 units. **No** to natural monopoly, because about 100 full-sized factories fit in the market without pushing up cost per unit. Natural monopoly requires the single-provider advantage to hold across the whole market demand.

> [!question] 3. Novel transfer  
> A new industrial park receives two proposals: (a) two firms each lay their own underground cables to every warehouse; (b) several firms bid to install rooftop solar, each on different warehouses. Where does competition make sense?

> [!check]- Answer & Why  
> **(b)**. Each solar system sits on its own roof and supplies its own share of energy, so another installer does not repeat hardware already there. **(a)** puts two cable networks where one could serve every warehouse. A better design takes bids to build one cable network and then regulates or contracts its prices.
>
> Winning on rooftop price still does not settle the costs of the cables or of supply after dark.

> [!question] 4. Spiral link: who does what  
> In a restructured region, an independent company builds a new power plant. Who owns the business risk of the plant, who keeps the system balanced, who delivers power on the local street, and whose delivery price does the commission approve?

> [!check]- Answer & Why  
> The **generator** owns the plant's business risk. The **system operator** keeps supply and demand balanced. The **distribution utility** delivers power on the street, and its delivery price is what the commission approves. Competition changes who makes the energy; it does not give the town a second set of wires or remove the need for one coordinator of the balance.

### Retention Anchors

**Primitives**

- **Economies of scale:** cost per unit falls as quantity rises.
- **Natural monopoly:** one provider serves the whole market more cheaply than several could.
- **Regulatory compact:** an exclusive territory and a chance to recover costs, in exchange for service duties and approved prices.

**Causal edges**

- Large fixed cost + same customers → a rival duplicates hardware → total cost rises.
- One provider → no competitive check on price → commission oversight.
- Plants small compared with demand → several can run full without duplication → generators can compete.

**Refuted misconceptions**

- "Competition lowers cost everywhere." A second set of wires can add more cost than rivalry saves.
- "Generation is always competitive." A small isolated market may support only one efficient plant.
- "Regulation by itself rewards efficiency." Covering costs is a different thing from rewarding lower costs.
