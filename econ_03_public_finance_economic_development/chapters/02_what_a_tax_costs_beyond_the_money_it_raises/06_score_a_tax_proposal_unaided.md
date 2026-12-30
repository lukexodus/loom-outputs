## Score a Tax Proposal, Unaided

### Advance Organizer

**Goal.** You will take a tax proposal you have never seen and write a judgement that says what is gained, what is given up, and by whom.

**When to use this.** Use it whenever someone proposes to add, remove, raise, lower or swap a tax.

**Three things you already have:**

- **Double the rate, more than double the harm:** the value destroyed by lost trades grows roughly with the *square* of the tax rate.
- **Revenue is a rate times a moving base:** the base (the thing being taxed) can shrink or grow when the rate changes.
- **Taxes and transfers together:** judge what each household pays minus what it gets back.

**Two new tools:**

- The **four-lens scorecard** asks four separate questions about one proposal.
- A **trade-off verdict** is a short conclusion that names the gain, the sacrifice, the people on each side, and the priority that decides between them.

| Lens | Question | Tools you already have |
| --- | --- | --- |
| **Incidence** | Who *really* ends up paying, or being relieved? | Elasticity (how strongly people respond to price), capitalisation (future taxes built into today's asset price), short run and long run |
| **Efficiency** | Which worthwhile activity stops or starts? | Tax wedge, deadweight loss, marginal rate |
| **Revenue** | How much money arrives after people respond? | Rate times moving base |
| **Fairness** | How do the gains and losses line up with people's ability to pay? | Progressive or regressive, net of transfers |

```mermaid
flowchart TD
    A["Tax proposal"] --> B["Start: name the baseline and every change"]
    B --> C["Lens 1, Incidence: who pays or is relieved?"]
    C --> D["Lens 2, Efficiency: what activity stops or starts?"]
    D --> E["Lens 3, Revenue: rate times the base after response"]
    E --> F["Lens 4, Fairness: how does the pattern match ability to pay?"]
    C -->|"supplies the names"| F
    F --> G["Trade-off verdict: gain, sacrifice, for whom, what would change the call"]
```

> [!question] Entry Prediction  
> The town of Riverbend (invented figures) taxes property at 1% a year. Its land is worth $400 million and its buildings $600 million, so the tax raises $10 million.
>
> The mayor proposes taxing **land only**. An aide says: "Easy. 2.5% of $400 million is still $10 million, and since nobody can make less land, nobody is hurt."
>
> Predict: will 2.5% raise $10 million? Is anyone hurt?

> [!check]- Answer & Why  
> **No, and yes.** A higher yearly tax on land makes land less valuable to own, so its price falls. The base shrinks, and 2.5% raises only $8 million.
>
> Today's landowners are hurt, because the price of what they own drops.
>
> The aide mixed up two claims. "The tax does not reduce the amount of land" is about **efficiency**. It says nothing about **who loses** or **how much money arrives**.

### Conceptual Why + Worked Example

**Why four lenses?** Each can give a different answer for the same tax. A tax can destroy very little value and still land heavily on people with little cash. If you ask only one question, you miss the others.

**Why this order?** Incidence tells you who reacts and whose asset prices move. Those reactions decide what activity changes, which decides how much money arrives. Fairness comes last because it needs the names and amounts.

#### Start: baseline and changes

The baseline is what happens without the reform: the 1% property tax stays. The swap makes **two** changes, and you must score both.

1. The tax on buildings goes from 1% to zero.
2. The tax on land goes from 1% to a new rate, $t$.

Assume money can earn 5% a year elsewhere, and that the rent land earns before tax does not change. "Rent" here means what the use of the land is worth each year, whether the owner collects it from a tenant or enjoys it directly.

#### Lens 1: Incidence

A buyer of land pays a price $P$ at which the rent left after tax, $R - tP$, equals a 5% return:

$$
R - tP = 0.05P \quad\Longrightarrow\quad P = \frac{R}{0.05 + t}
$$

Today $P = 400$ and $t = 0.01$ (money in millions), so $R = 400 \times 0.06 = 24$.

- **The higher land tax** falls on whoever owns land when the reform is announced. It is capitalised: the price drops at once. In this model tenants pay no extra, because the amount of land is unchanged and so is what people will pay to use it.
- **The removed building tax** first helps owners of existing buildings, since they cannot be copied overnight. Over years, more construction pushes rents down and passes much of the gain to tenants.

This is the lesson of *Short Run, Long Run, and Prices of Assets*: the name on the tax bill does not settle who bears the tax, and the answer can change with time.

#### Lens 2: Efficiency

Take a building that costs $1,000,000. With no building tax, it needs $50,000 a year in rent to be worth building (5%). With the 1% tax, it needs $60,000.

A project that would earn $55,000 is worthwhile but **does not get built** under the old tax. That is a lost trade, and removing the tax recovers it. (Upkeep and wear are ignored here.)

The land tax is the same whether the owner builds or leaves the lot empty. Changing behaviour does not shrink the bill, so in this model it creates no deadweight loss. **Efficiency: gain.**

<!-- tapestry-visual:start id=ch02.it06.v1 -->
![Left, a short building with dashed unbuilt floors under a building tax. Right, an empty lot and a built lot of equal size carrying equal land tax tags.](Attachments/ch02_it06_v1.webp)
*A building tax can be avoided by building less; a land tax cannot.*
<!-- tapestry-visual:end id=ch02.it06.v1 -->

#### Lens 3: Revenue

First test the aide's 2.5%: $P = 24 / 0.075 = 320$, so revenue is $0.025 \times 320 = 8$. That is **$2 million short**.

Now solve for the rate that raises 10:

$$
t \times \frac{24}{0.05 + t} = 10 \;\Rightarrow\; 24t = 0.5 + 10t \;\Rightarrow\; t \approx 3.57\%
$$

**Plug-in check:** the land price is $24 / 0.0857 = 280$, and $3.57\%$ of 280 is 10.

So revenue can be matched, but only at a much higher rate than the aide said. **Revenue: unchanged, if the rate is set correctly.**

#### Lens 4: Fairness

Compare four properties, each worth $1,000,000 today. The last column is the short-run change in what the owner's property would sell for.

| Property (land + building) | Yearly bill now | Yearly bill after | Change in value |
| --- | --- | --- | --- |
| Apartment block ($200k + $800k) | $10,000 | $5,000 | +$100,000 |
| Town-average mix ($400k + $600k) | $10,000 | $10,000 | 0 |
| House on a big lot ($600k + $400k) | $10,000 | $15,000 | −$100,000 |
| Vacant lot ($1,000k + $0) | $10,000 | $25,000 | −$300,000 |

*Why the values move:* every land price falls 30% (400 to 280). Existing building prices rise 20% at first, because a yearly return of 6% before tax is now kept in full where only 5% is needed.

Building-heavy properties win and land-heavy properties lose. This does **not** yet tell you whether the reform is progressive or regressive, because property type is not income. A retired couple with a small pension and a big lot could be hit hard. A wealthy owner of a tall block could gain.

#### The trade-off verdict

> Compared with keeping the property tax, the land-only tax **gains** more worthwhile construction and, over time, is likely to lower rents for tenants, with the same revenue at about 3.57%. It **sacrifices** the wealth of today's land-heavy owners, including vacant-lot holders and some households with little cash. I would back it if more building matters more to you than shielding current landowners, ideally letting cash-poor owners delay payment until they sell. I would change my call if assessors could not value land separately from buildings, or if the losers turned out to be mostly low-income households.

Notice that the verdict does not add the lenses into one score. **A good proposal does not have to win on every lens.** This one improves efficiency, holds revenue steady, and imposes a real loss on an identifiable group. Whether that trade is worth it depends on a priority, so state the priority openly.

### Faded Example: "Make the Tourists Pay"

Harbour City proposes raising its hotel tax from $5 to $10 per room-night and sharing the extra money equally among its 100,000 households.

**Given:**

- Before tax, a room sells for $100 today, and 1,000,000 nights are sold.
- In the short run, supply elasticity is 0.5 and demand elasticity is 1.5 (sizes, ignoring minus signs).
- Under the new tax, nights fall to 982,000.
- With straight-line curves, having no tax at all would mean 1,018,000 nights.

**Start (done for you):** the baseline is the $5 tax. The changes are a tax rise of $5 and a new equal rebate.

> [!question] Fill in the missing steps  
> **A. Incidence.** How much of the extra $5 do guests bear in the short run? Who bears the rest?
>
> **B. Revenue.** What is the *extra* revenue, and the rebate per household?
>
> **C. Efficiency.** A lost-trade triangle is half × tax × nights lost compared with no tax. Find it at $5 and at $10.
>
> **D. Long run and fairness.** What changes once hotel supply can adjust? Who gains and who loses?
>
> **E. Verdict.** Write two or three sentences: gain, sacrifice, for whom.

> [!check]- Answer & Why  
> **A.** The guest share is supply elasticity divided by the sum of both: $0.5 / (0.5 + 1.5) = 25\%$. Guests bear $1.25 and hotels bear $3.75. Hotels cannot quickly move their rooms elsewhere, so they have the weaker outside option. "Make the tourists pay" is mostly false in the short run.
>
> **B.** New revenue is $10 \times 982{,}000$, or $9.82 million. Old revenue was $5 million. The extra $4.82 million is about **$48 per household**. Doubling the tax did not quite double revenue, because the base moved.
>
> **C.** At $5: $0.5 \times 5 \times 18{,}000$, or $45,000. At $10: $0.5 \times 10 \times 36{,}000$, or $180,000. The loss is four times as large, so the reform adds $135,000. Most of the money collected is moved from one group to another; this part is destroyed.
>
> **D.** Supply becomes more elastic as fewer hotels are built or kept open. More of the tax then shifts to guests, nights fall further, revenue is lower, and hotel workers may lose hours or jobs. Residents gain an equal rebate, which is a larger share of a small income. Hotel owners, staff and guests carry the cost.
>
> **E.** Sample: "Residents gain about $48 per household in the short run. Hotel owners bear most of the new burden at first, guests a quarter, with a modest efficiency loss that could grow as supply adjusts. I would back it if a transfer to residents outweighs the risk to hotel jobs, and reconsider if nights fell much faster than forecast."

### Boundary Conditions & Failure Modes

| Failure | What goes wrong | Repair |
| --- | --- | --- |
| No baseline | "It raises $10 million" sounds like new money | Ask "compared with what?" |
| Scoring half a swap | You see the tax removed and miss the one added | List every change first |
| Trusting the legal payer | "Hotels remit it, so hotels pay it" | Run your incidence audit |
| Frozen base | The 2.5% error | Recompute the base after people respond |
| Mixing time horizons | Short-run winners presented as permanent | Label each claim short run or long run |
| Ignoring rebates and phase-outs | A benefit that shrinks as income rises raises the effective marginal rate | Score taxes and transfers together |
| Forcing one total score | Your priorities get hidden inside the arithmetic | State the deciding priority in words |

**Where the Riverbend result weakens:**

- If an owner's "land value" assessment rises when they build, it works partly like a building tax again.
- If removing the building tax raises demand for land, land rent rises. The price drop and the required rate would then be smaller than calculated.

**Where the scorecard is incomplete:** it does not judge what the money is spent on. It also needs more than this when the purpose of a tax is to discourage the taxed activity itself.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: Exempting food  
> Lowland charges a 10% sales tax on all spending: $200 million on food and $800 million on other goods. It proposes to exempt food and raise the rate on other goods to 12.5%, "keeping revenue the same."
>
| Household | Income | Total spending | Of which food |
| --- | --- | --- | --- |
| Lower-income | $20,000 | $20,000 | $8,000 |
| Higher-income | $100,000 | $60,000 | $9,000 |
>
> Spending figures are before tax. Score all four lenses and write a verdict.

> [!check]- Answer & Why  
> **Baseline and changes:** compared with 10% on everything, food goes to zero and other goods go to 12.5%.
>
> **Incidence:** if the tax change passes fully into prices, buyers of food are relieved and buyers of other goods pay more. Full pass-through is an assumption. Shops may pass a tax cut on less completely than a tax rise, so sellers could keep part of the food relief.
>
> **Efficiency:** likely a loss. The base is narrower and the rate higher, and harm grows faster than the rate. Food demand usually responds little to price, so removing its tax recovers little.
>
> **Revenue:** 12.5% of $800 million is $100 million only if other spending does not fall. A higher rate is likely to shrink that base, so the needed rate is probably **above 12.5%**.
>
> **Fairness** (holding spending fixed, at 12.5%):
>
| Household | Bill before | Bill after | Share of income |
| --- | --- | --- | --- |
| Lower-income | $2,000 | $1,500 | 10% → 7.5% |
| Higher-income | $6,000 | $6,375 | 6% → about 6.4% |
>
> The tax becomes **less regressive, but is still regressive**: the lower-income household still pays a larger share of its income.
>
> **Verdict:** "The exemption gains relief for households that spend heavily on food. It sacrifices a broad base and low rate, costs heavy buyers of other goods more, and may fall short of revenue. I would back it if protecting food budgets outweighs the added lost trades and no workable rebate is available."
>
> A strong answer may also compare a third option: keep the broad base and pay lower-income households a rebate.

> [!question] Transfer: A claim of total victory  
> A minister proposes scrapping a 4% tax charged each time a home is sold, and replacing it with a yearly land tax raising the same amount. She says: "It wins on every count." Test the claim.

> [!check]- Answer & Why  
> **Incidence:** today's landowners bear the new yearly tax through lower land prices. Removing the sale tax relieves some mix of buyers and sellers, depending on who has the weaker outside options.
>
> **Efficiency:** likely a gain. A sale tax blocks worthwhile moves. A worker who would gain $15,000 by moving closer to a better job will stay put if the move triggers $16,000 in tax. A yearly land tax is owed whether or not the home changes hands.
>
> **Revenue:** it can be matched only after allowing for the fall in land prices. It would probably be steadier than a sale tax, since sales rise and fall sharply `[Inference]`.
>
> **Fairness:** here the claim fails. Someone who recently paid the 4% now pays a yearly tax as well. An owner who never planned to sell gets a new bill and little relief.
>
> **Verdict:** "The swap gains easier moving and probably steadier revenue. It sacrifices the position of recent buyers and long-staying landowners. I would back it with a credit for sale tax recently paid, if mobility is the priority." The efficiency gain may be large, but it is not a win for everyone.

### Retention Anchors

**Decision triggers**

- "This raises the same revenue" → check whether the base was recalculated.
- "Companies, landlords or tourists will pay" → test incidence.
- "Everybody wins" → look for the person whose bill rises or whose asset loses value.

**Invariants**

- A swap has two sides. Score both.
- The legal payer does not by itself tell you who bears the burden.
- Winning on efficiency does not settle fairness.
- "Unknown, and here is the data I need" is a valid score.

**Verdict sentence to reuse**

> Compared with ___, this gains ___ for ___ and sacrifices ___ from ___. I would support it if ___ matters more than ___. I would change my call if ___.

**Common error traps:** judging from one lens, freezing the base, treating "less regressive" as "progressive", and presenting your own priority as if the numbers had chosen it.
