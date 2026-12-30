## Taxes and Transfers Together

### Advance Organizer

So far you have asked who really bears one tax. A government budget does many things at once: it **takes** money through taxes and **gives** money through payments. This unit puts both on one page for one household at a time.

**What you need first:**

- **Economic incidence:** who actually ends up poorer because of a tax, whoever hands the money to the government.
- **Average rate:** total tax divided by income.
- **Marginal rate:** the share taken from the *next* dollar earned, including any payment you lose by earning it.
- **Progressive / proportional / regressive:** the average rate rises, stays flat or falls as income rises.

**New everyday terms:**

- **Value-added tax (VAT):** a tax collected in stages as goods are made and sold. In our examples it ends up inside shop prices.
- **Cash transfer:** money the government pays a household without receiving a good or service in return.
- **Market income:** what a household receives before these taxes and transfers.

The households and policies in the worked examples are invented for teaching. Their results follow from the stated assumptions.

> [!question] Entry Prediction  
> A country adds a VAT that takes a **bigger share of income from poorer households**. In the same budget it pays every household the same cash amount.
>
> Must the poorest household be worse off? Must the package as a whole be regressive? Write down your answer and one reason.

> [!check]- Answer & Why  
> **No to both.** It depends on the sizes. The same cash amount is a larger share of a small income than of a large one. If the payment exceeds the VAT the poorest household bears, that household comes out ahead. You cannot tell from the tax alone.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Three households and one tax

Think of a bank statement. To know whether your balance rose, you read deposits as well as withdrawals.

Three households stand for three equally large **income groups**. Out of every $100 spent in shops, $10 is VAT. Assume the whole tax is passed to buyers, and nobody changes how much they earn or spend.

| Monthly | Ana (low) | Ben (middle) | Carla (high) |
| --- | --- | --- | --- |
| Market income | $1,000 | $3,000 | $10,000 |
| Spending | $1,000 | $2,700 | $8,000 |
| VAT borne (10% of spending) | $100 | $270 | $800 |
| VAT ÷ income | 10% | 9% | 8% |
| VAT ÷ spending | 10% | 10% | 10% |

**Burden by income group** means how much each group bears, usually as a share so that different incomes can be compared. The choice of "share of *what*" matters. Against income, this VAT is regressive. Against spending, it is proportional.

Real studies meet the same issue. An OECD study of 27 member countries found that VAT looks regressive when measured against income. Measured against spending, it was roughly proportional or slightly progressive in most of them, though even a roughly proportional VAT could push some households into poverty. [search.oecd.org](https://search.oecd.org/ctp/reassessing-the-regressivity-of-the-vat-b76ced82-en.htm)[dx.doi.org](https://dx.doi.org/10.1787/b76ced82-en)

#### Step 2: Add the payment

The VAT raises $100 + $270 + $800 = **$1,170**. The government pays each household $200 ($600 in total) and keeps $570 for other spending.

| Monthly | Ana | Ben | Carla |
| --- | --- | --- | --- |
| VAT borne | $100 | $270 | $800 |
| Minus cash received | $200 | $200 | $200 |
| **Net tax** (VAT − cash) | **−$100** | **+$70** | **+$600** |
| Net tax ÷ market income | −10% | +2.3% | +6% |
| Compared with no VAT and no payment | gains $100 | loses $70 | loses $600 |

A **negative** net tax means the household receives more than it pays.

**Why each step:**

1. **Fix the comparison.** Here it is "no VAT and no payment". "Gains" has no meaning without it.
2. **Trace the tax** to the people who bear it.
3. **Subtract the cash**, because a household lives on what is left after both.
4. **Divide by income** to compare households of different sizes of income.

#### Step 3: The picture

```mermaid
flowchart LR
    S["Shop sends VAT to treasury"] -->|"trace who bears it"| H["Household bears the tax in prices"]
    H -->|"money taken"| G["Government budget"]
    G -->|"cash transfer"| R["Household receives cash"]
    G -->|"money kept"| K["Other spending, not counted here"]
    H -->|"subtract"| N["Net tax = tax borne minus cash received"]
    R --> N
    N --> Q1["Sign: who gains or loses?"]
    N --> Q2["Share of income: progressive or not?"]
```

#### Step 4: The general rule

Let $Y$ be market income, $T$ the taxes a household **really bears**, and $B$ the cash it receives.

$$
\text{Net tax} = T - B \qquad \text{Net tax rate} = \frac{T - B}{Y}
$$

$$
\text{Income after taxes and transfers} = Y - T + B
$$

Working this out for households across the income range is **net fiscal incidence**. "Fiscal" means to do with the government budget.

It answers two different questions:

| Question | What to look at |
| --- | --- |
| Does this household gain or lose? | The **sign** of $T - B$ |
| Is the package progressive? | Whether $(T-B)/Y$ **rises** with income |

> [!question] Faded Example  
> Same three households. A new **fuel tax** costs Ana $80, Ben $180 and Carla $300 after incidence is traced. Every household gets $120.
>
> Ana is done: $80 - 120 = -40$, which is −4% of income. Complete Ben and Carla. Then say whether the package is progressive all the way up.

> [!check]- Answer & Why
>
> - **Ben:** $180 - 120 = +60$, which is **+2%** of $3,000.
> - **Carla:** $300 - 120 = +180$, which is **+1.8%** of $10,000.
>
> The rates run −4%, +2%, +1.8%. The package is progressive from Ana to Ben but slightly **regressive from Ben to Carla**. Check every step up the income range. One comparison of bottom with top would hide what happens in the middle.

---

### First-Principles Mechanism & Misconceptions

#### Why netting can reverse the picture

A tax that follows spending takes **more dollars** from those who spend more. An equal payment gives **the same dollars** to everyone. Put together, money can move from high spenders to low spenders even though the tax alone looked regressive.

#### Misconception 1: "One regressive tax makes the whole budget regressive"

> [!question] Predict  
> The VAT above takes 10%, 9% and 8% of income. Is the VAT-plus-$200 package regressive?

> [!check]- Answer & Why  
> **Refute:** The net rates are −10%, +2.3% and +6%. They **rise** with income, so the package is progressive.
>
> **Repair:** "Regressive" describes whatever you measured. A label for one tax does not carry over to the whole set of taxes and payments.

#### Misconception 2: "Seeing who pays tells you who gains overall"

> [!question] Predict  
> Ana pays VAT every time she shops. The shop sends the money to the treasury. Who is the loser here: the shop, Ana, both or neither?

> [!check]- Answer & Why  
> **Refute:** Under our full pass-through assumption, the shop sends the money but Ana bears the $100 through prices. She also receives $200, so overall she **gains** $100.
>
> **Repair:** There are three separate questions. Who *sends* the tax? Who *bears* it? After payments, who *comes out ahead*? As in "Firms Don't Bear Taxes, People Do", the first does not settle the second. The second does not settle the third.

#### The equity–efficiency trade-off

**Equity** here means how fairly income or burdens are shared. People can disagree about what is fair. **Efficiency** means losing as little value as possible to changed behaviour, the deadweight loss you met earlier.

Suppose the government wants Ana to gain **$500**, while still keeping $570.

**Design P (phased out):** VAT stays at 10%. Ana gets $600. The payment shrinks by 30 cents for each dollar earned above $1,000, reaching zero at $3,000.

**Design U (universal):** Everyone gets the same payment $P$, funded by a VAT share $t$ of spending. Total spending is $11,700.

Ana's target is $P - 1{,}000t = 500$, so $P = 500 + 1{,}000t$. The budget must satisfy:

$$
11{,}700t = 3P + 570
$$

Substituting gives $8{,}700t = 2{,}070$, so $t \approx 23.8\%$ and $P \approx \$738$.

|  | Design P | Design U |
| --- | --- | --- |
| Ana's net gain | $500 | $500 |
| VAT share of spending | 10% | about 23.8% |
| Taken from Ana's next $100 earned | $37 | about $23.80 |
| Who faces the higher rate | those in the phase-out range | everyone who spends |

**Where $37 comes from:** Ana earns $100 more and loses $30 of payment. She spends the remaining $70, which includes $7 of VAT. So $30 + 7 = 37$.

The **equity–efficiency trade-off** is this tension: moving more to poorer households can require rates that discourage earning, buying or trading.

- Design P costs less in total, but puts a high marginal rate on lower-middle earnings.
- Design U avoids the phase-out, but needs a much higher VAT on all spending.

The tables alone cannot say which loses less value. That depends on how strongly people respond (elasticity) and how many face each rate.

**Boundary conditions:**

- These tables are the **mechanical** effect. If people work or spend differently, revenue and burdens change.
- They count cash only. Whatever the $570 buys, such as schools or clinics, could also help households and is left out.
- A badly designed policy may leave room to improve fairness *and* efficiency together. The trade-off does not mean every fairer change must cost efficiency.

> [!question] Checkpoint  
> In one or two sentences: why is "Design P is cheaper, so it has no efficiency cost" wrong?

> [!check]- Answer & Why  
> Withdrawing the payment works like a tax on extra earnings. Ana loses $37 of her next $100 even though the VAT share is only 10%. A smaller budget cost does not mean a small marginal rate.

---

### Contrasting Cases

Same households and same 10% VAT. Only the payment changes.

|  | **Case A: $200 each** | **Case B: $50 each** |
| --- | --- | --- |
| Ana's net tax | −$100 (−10\%) | +$50 (+5%) |
| Ben's net tax | +$70 (+2.3\%) | +$220 (+7.3%) |
| Carla's net tax | +$600 (+6\%) | +$750 (+7.5%) |
| Progressive? | Yes | Yes |
| Does Ana gain? | **Yes** | **No** |

Case B is the trap: a package can be progressive and still leave the poorest household with less money.

This happens in measured data too. Higgins and Lustig studied 17 developing countries. In 15, the tax and transfer system was progressive and reduced poverty. Yet in 10 of those, at least a quarter of poor people paid more in taxes than they received in transfers. [sciencedirect](https://www.sciencedirect.com/science/article/pii/S0304387816300220)

**Non-example:** "Carla pays $800 of the $1,170 VAT, about 68%, so the VAT system is good for Ana."

This is **not** net fiscal incidence. It shows who supplies the revenue. It leaves out what Ana receives and what the $100 means relative to her income.

**Averages can hide households.** If some families at Ana's income never receive the $200, they are $100 worse off. An average for the group could still look positive. Ask both "what happens to the group?" and "who inside it is missed?"

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Explain how a tax that is regressive against income can be part of a package that helps poorer households.

> [!check]- Answer & Why  
> The household's position depends on tax borne **minus** cash received. An equal payment is a larger share of a small income, and it can exceed the tax a low-spending household bears. It *can* help, but only if the payment is large enough and actually reaches the household.

> [!question] 2. Discrimination  
> Net taxes are $30 on an income of $1,000, $150 on $3,000 and $900 on $10,000. Is the package progressive? Does the poorest household gain?

> [!check]- Answer & Why  
> The rates are 3%, 5% and 9%, so it is **progressive**. The poorest household still **loses** $30. Progressive compares shares across households. Gain or loss depends on the sign for each one.

> [!question] 3. Novel transfer  
> A government considers removing the 10% VAT on rice. Ana, Ben and Carla spend $300, $600 and $900 on rice. Assume prices fall by the full tax and purchases are unchanged.
>
> Compare this with keeping the VAT and using the same money for equal cash payments.

> [!check]- Answer & Why
>
|  | Ana | Ben | Carla |
| --- | --- | --- | --- |
| Saving from rice exemption | $30 | $60 | $90 |
| Saving ÷ income | 3% | 2% | 0.9% |
| Equal cash instead | $60 | $60 | $60 |
>
> The exemption costs $180. It helps Ana most **as a share of income**, but gives Carla the most **dollars**. Equal cash costs the same, doubles Ana's help, leaves Ben's unchanged and gives Carla less.
>
> The result depends on cash reaching households. A family that buys far more rice than others at its income could also do better under the exemption.

The real-world evidence points in a similar direction, with a condition. A World Bank paper drawing mainly on OECD evidence concludes that reduced VAT rates support poorer households less effectively than cash payments aimed at them, where a government can deliver such payments. A separate study found that fully compensating every poor household for losing reduced rates is very difficult. [openknowledge.worldbank.org](https://openknowledge.worldbank.org/bitstreams/cfab3d8a-fb71-4af5-97c4-d5fad3fc2c60/download)[openaccess.wgtn.ac.nz](https://openaccess.wgtn.ac.nz/articles/thesis/The_Distributional_Effects_of_Value-Added_Taxes_in_OECD_Countries/17151065)

> [!question] 4. Spiral link: incidence, average and marginal  
> (a) A minister says, "Shops pay the VAT, so households bear nothing." Suppose only 60% is passed into prices. What happens to the other 40%?
>
> (b) Under Design P, Ana's average net tax rate is −50%, yet her marginal rate is 37%. How can both be true?

> [!check]- Answer & Why  
> **(a)** Ana bears $60 through prices, not $100. The other 40% does not vanish. It falls on people behind the shops and suppliers, such as owners or workers. Add it to *their* households. The legal duty to send the tax does not tell you this split.
>
> **(b)** The average rate describes her whole position: $(100 - 600)/1{,}000 = -50\%$. The marginal rate describes what happens to the **next** $100. A household can be a large net receiver and still keep only $63 of an extra $100.

---

### Retention Anchors

**Primitives**

- Net tax = tax **borne** − cash received.
- Burden by income group needs a stated denominator: income or spending.
- Net fiscal incidence applies the netting across the income range.

**Causal edges**

- Who sends the tax → *trace incidence* → who bears it → *subtract cash* → who gains or loses.
- Larger equal payment → needs more revenue if other spending is protected.
- Faster phase-out → higher marginal rate in that range.

**Refuted shortcuts**

- A regressive tax does **not** by itself make the budget regressive.
- A list of who pays does **not** show who gains.
- Progressive does **not** guarantee that the poorest gain.

**One-line recall:** *Trace it, net it, divide it, then check the next dollar.*

**Next:** Score a Tax Proposal, Unaided.
