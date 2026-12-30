## Who Pays When Government Does Not

### Advance Organizer

You have traced who really bears a tax, tested whether debt can be sustained, and weighed spending cuts against tax rises. This unit covers the other route: the government **does not pay what it promised**.

That can happen openly, by changing the terms, or quietly, by letting prices rise so that the money repaid buys less. Either way, ask the question you ask of any tax: **who ends up poorer?**

Three refreshers:

- **Argentina, Greece, Japan:** the size of a debt alone does not settle the danger. Its currency and its lenders matter too.
- **Firms don't bear taxes, people do:** a company is a name on a contract, and its losses reach owners, workers or customers.
- **Prices and currencies:** debts are written in a currency, and inflation (a general rise in prices) cuts what each unit buys.

Four plain terms:

- A **bond** is a written IOU that a government sells to borrow.
- Its **holder** is whoever is owed.
- Its **face value** is the amount to be repaid at the end.
- A **default** is a failure to pay on the promised terms.

> [!question] Entry Prediction  
> A government says it will honour only 60 of every 100 it owes. A minister announces: "Foreign lenders will take the hit." Foreigners hold 25 of every 100 owed.
>
> 1. Of every 40 lost, how much falls first on people or firms at home?
> 2. Is the country as a whole certainly better off?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why
>
> 1. If everyone takes the same cut, home holders lose 75% of the 40, which is **30**. Foreigners lose 10.
> 2. **No.** The 30 is mostly a move from some residents to others. The gain from outside is only the 10, and later costs can exceed it.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete case

An invented country owes 100 billion, measured in today's value. It cuts every claim by 40%.

| Who holds the debt | Owed | Loses |
| --- | --- | --- |
| Home banks | 40 | 16 |
| Home pension fund | 25 | 10 |
| Home savers | 10 | 4 |
| Foreign lenders | 25 | 10 |
| **Total** | **100** | **40** |

The banks now have a problem. A bank's **capital** is the owners' cushion that absorbs losses before depositors are hit. A loss of 16 leaves that cushion too thin, so the government puts in 10 of new money. This is called **recapitalising** the banks.

Now redo the count:

| Group | Result compared with full repayment |
| --- | --- |
| Taxpayers | Owe 40 less, pay 10 to the banks: **gain 30** |
| Bank owners | Lose 16, get 10 back: **lose 6** |
| Pension fund members | **Lose 10** |
| Savers | **Lose 4** |
| Foreigners | **Lose 10** |

The losses (6 + 10 + 4 + 10) equal the taxpayers' gain of 30. Residents account for 20 of those losses. One person may be a taxpayer, a saver and a future pensioner all at once.

#### Step 2: The picture

```mermaid
flowchart TD
    A["Government pays less in real terms"]
    A --> B["Open route: terms rewritten"]
    A --> C["Quiet route: surprise inflation"]
    B --> D["First holders of the debt"]
    C --> D
    C --> K["Holders of cash and fixed pay"]
    D --> E["Banks"]
    D --> F["Pension funds"]
    D --> G["Home savers"]
    D --> H["Foreign lenders"]
    E --> E2["Bank owners, depositors, borrowers, workers"]
    F --> F2["Pensioners and contributors"]
    E2 -. "government rescue" .-> T["Taxpayers"]
    F2 -. "government top-up" .-> T
    A --> L["Later: dearer borrowing, scarcer credit"]
    L --> T
    L --> E2
```

#### Step 3: The general rule

> **A promise not kept in full works like a tax on whoever holds it. Trace it as you would a tax, then add what happens afterwards.**

Use four steps:

1. **Size** the loss.
2. Name the **first holder**.
3. Follow it to **people**.
4. Add the **aftermath**.

The first holder is like the statutory payer of a tax, the name the law picks. The final loser is the economic payer.

#### Sizing the open route: restructuring and haircuts

A **restructuring** is a rewrite of the debt's terms, by agreement or under pressure. It can cut the face value, lower the interest, or push payment dates later.

The **haircut** $h$ is the share of value the holder loses:

$$
h = 1 - \frac{PV_{\text{new}}}{PV_{\text{old}}}
$$

$PV$ is present value: what future payments are worth today.

**Worked example.** A bond promises 110 next year. The new terms promise 100 in five years with no interest. Use a discount rate of 10%.

| Step | Calculation | Why |
| --- | --- | --- |
| Old value | $110 / 1.10 = 100$ | Value the original promise |
| New value | $100 / 1.10^5 = 62.1$ | Waiting longer is worth less |
| Haircut | $1 - 62.1/100 = 37.9\%$ | Compare the two in today's money |

The face value is still 100, yet the holder has lost about 38%. "We did not cut the principal" does not mean nobody lost.

---

### First-Principles Mechanism & Misconceptions

#### Why the loss cannot disappear

The government planned to collect money from some people and hand it to holders. If it hands over less, taxpayers or users of public services keep more, and holders get less. That is a **transfer**.

The fight around the transfer can also **destroy value**. Banks lend less, firms cannot borrow, and jobs are lost.

#### Domestic vs. foreign loss-bearers

A **domestic loss-bearer** lives in the defaulting country. A **foreign** one does not. What counts is where the final loser lives, not where the bond was sold.

- A loss to a resident mostly shifts wealth **within** the country.
- A loss to a foreigner shifts wealth **into** the country.

The country as a whole, compared with full repayment, gets:

$$
\text{Net gain} = (h \times D \times s_F) - C_{\text{borrow}} - C_{\text{damage}}
$$

$D$ is the value of the debt, $s_F$ the foreign share, $C_{\text{borrow}}$ the extra cost of future borrowing, and $C_{\text{damage}}$ the lost income from disruption. All are in today's money. The formula assumes an equal haircut for all holders.

#### Misconception 1: "Default is free because foreigners take the loss"

**Predict.** In the case above, foreigners lose 10. Does the country come out 10 ahead?

**Refute.** Suppose the government will carry 60 of borrowing for five years and must now pay 1.5 percentage points more. That is 0.9 a year, worth about 3.9 today at a 5% discount rate. Suppose the bank squeeze also costs 8. The result is $10 - 3.9 - 8 = -1.9$. The country is **worse off**.

The borrowing penalty has evidence behind it. One study of restructurings found that bigger haircuts go with higher later borrowing costs and longer lock-outs from lending markets. This is a pattern across cases, so it does not prove the haircut caused the whole difference. [cepr](https://cepr.org/article/bad-haircut-not-forgotten-quickly)

**Repair.** Foreign losses are one line in the account. Add home losses, rescues and the aftermath.

**Boundary.** These numbers assume full repayment was possible. If it was not, compare default with the realistic alternative: harsh cuts, high inflation, or a later and messier default. Restructuring may then be the **least costly** choice.

#### The quiet route: inflation erosion of debt

**Inflation erosion** means rising prices shrink what a fixed money debt can buy.

A saver lends 100 at 5% interest, expecting 3% inflation. Actual inflation is 20%.

|  | Repaid in money | Worth in starting prices |
| --- | --- | --- |
| Expected | 105 | $105/1.03 = 101.9$ |
| Actual | 105 | $105/1.20 = 87.5$ |

Every payment arrived on time, yet the saver lost 14.4 of purchasing power.

**The surprise is essential.** A lender who expects high inflation demands high interest beforehand.

#### Misconception 2: "Inflation makes debt vanish and nobody pays"

**Predict.** The government's debt became lighter. Where did the gain come from?

**Refute.** It came from the saver's 14.4. Others can lose too: people holding cash, and workers or pensioners whose money income does not keep up.

**Repair.** Surprise inflation is a levy that needs no vote on a tax law and sends no bill.

**Boundary.** Erosion is weak or absent when:

- the debt is in **foreign currency** (a falling home currency usually makes it heavier);
- payments are **indexed**, meaning they rise with prices;
- the debt falls due **soon** and must be replaced at new, higher rates.

---

### Contrasting Cases

| Case | How the loss was imposed | Main lesson |
| --- | --- | --- |
| Greece, 2012 | Terms rewritten | Equal-looking rules can give unequal losses |
| Ghana, 2022–23 | Home-held debt exchanged | Who is included is a political fight |
| United States, 1946–74 | Inflation and held-down rates | Holders can lose without a missed payment |
| **Non-example:** routine refinancing | Old bond paid in full with new borrowing | No holder takes a cut |

#### Greece: a written haircut

- The 2012 exchange covered 97% of eligible privately held bonds, cutting face value by 53.5%. Measured in present value, estimates of the average loss run from 59% to 65%. [esm.europa.eu](https://www.esm.europa.eu/sites/default/files/esmdp11.pdf)[cesifo](https://www.cesifo.org/DocDL/cesifo1_wp4333.pdf)
- Losses were uneven: 75% or more on bonds due within a year, under 50% on those due after 2025. [economic-policy](https://www.economic-policy.org/wp-content/uploads/2013/04/zettelmeyer.pdf)
- Greek banks held many of the bonds. Rebuilding their capital cancelled a significant part of the debt reduction. [piie](https://www.piie.com/sites/default/files/publications/pb/pb13-3.pdf)

Outside options matter here, as with taxes. Most bonds sat with banks and other investors open to pressure from regulators and governments. A holder who cannot easily refuse is easier to load with the loss. [topcat.aeaweb.org](https://topcat.aeaweb.org/conference/2014/retrieve.php?pdfid=1084)

#### Ghana: choosing the losers

- Individual bondholders were first left out of the exchange, then brought in after pension funds were exempted. [theconversation](https://theconversation.com/ghanas-domestic-debt-restructuring-has-stalled-four-reasons-why-198239)
- A ratings agency warned that the exchange would significantly weaken banks' capital. [kitco](https://www.kitco.com/news/off-the-wire/2023-02-15/ghana-debt-exchange-apossignificantly-weakenapos-some-banks-says-fitch)

Exempting one group does not remove the need for relief. To save the same amount, others must lose more, or the government must tax more or spend less.

#### United States: no missed payment

- Federal debt fell from 106% of GDP in 1946 to 23% in 1974. [aeaweb](https://www.aeaweb.org/doi/10.1257/mac.20230357)
- Economists Acalin and Ball estimate that government surpluses before interest explain about 30 points of the fall, while distorted interest rates account for about 40. [aeaweb](https://www.aeaweb.org/research/wwii-debt-growth-us)
- Those distortions were surprise inflation and a pre-1951 cap holding interest rates down. [aeaweb](https://www.aeaweb.org/doi/10.1257/mac.20230357)

So growth helped, but holders of government debt also paid part of the bill.

#### Faded example: finish the audit

> [!question] Complete steps 2 and 3  
> A country owes 200: home banks 80, a home pension fund 60, foreigners 60. All take a 30% haircut. The government then puts 15 into the banks.
>
> - **Step 1 (done):** losses are banks 24, pensions 18, foreigners 18, for a total of 60.
> - **Step 2:** What do bank owners finally lose, and what do taxpayers gain? Check that the two sides balance.
> - **Step 3:** Extra borrowing costs are 6 and disruption costs are 14. Is the country better off than under full repayment (assumed possible)?

> [!check]- Answer & Why  
> **Step 2:** Bank owners lose $24 - 15 = 9$. Taxpayers gain $60 - 15 = 45$. Losses are $9 + 18 + 18 = 45$, so the sides balance. The rescue moves part of the loss from bank owners back to taxpayers.
>
> **Step 3:** $18 - 6 - 14 = -2$. The country is slightly worse off. Only the foreign loss brings wealth in, and the two later costs exceed it.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why does surprise inflation move wealth from lenders to a borrowing government, while correctly expected inflation largely does not?

> [!check]- Answer & Why  
> The interest rate is agreed beforehand. If inflation turns out higher than expected, the fixed repayment buys less than the lender bargained for, and the borrower's real burden falls. Expected inflation is already built into a higher rate, so the lender is compensated. Old loans can still carry rates set before expectations changed.

> [!question] 2. Discrimination  
> Which holders lose?
>
> - (a) A bond due to pay 110 next year will instead pay 100 in five years.
> - (b) A government repays 110 on time by borrowing at today's market rate.
> - (c) Home inflation hits 30% when 4% was expected, and all government debt is in US dollars.

> [!check]- Answer & Why
>
> - **(a) Lose.** Less money arrives, and later, so present value falls.
> - **(b) Do not lose.** The promise is kept. The new lender agrees to today's terms.
> - **(c) Dollar bondholders are not eroded by home inflation.** They are still owed dollars. Residents with cash or fixed local pay do lose. The government may now find the dollar debt harder to pay.

> [!question] 3. Novel transfer  
> A city owes 50 million. Residents hold 70%, largely through a local retirees' fund, and outsiders hold 30%. It imposes a 40% haircut. Higher future borrowing costs are worth 7 million today. The mayor says, "Outside investors are paying." Judge the claim, assuming full repayment was possible and there is no other damage.

> [!check]- Answer & Why  
> The total loss is 20 million: **14 million** on residents and **6 million** on outsiders. The city as a whole gets $6 - 7 = -1$ million.
>
> The claim is misleading. Residents bear most of the direct loss, and the borrowing penalty more than wipes out what outsiders give up. Retirees may lose heavily even though other taxpayers gain. If the fund is topped up from city taxes, part of the loss moves again.

> [!question] 4. Link back to tax incidence  
> A law states that "banks will absorb the whole loss." Name three kinds of people who might bear it, and say what decides the split.

> [!check]- Answer & Why  
> Possible bearers include **owners** (lower share value), **depositors** (lower interest on savings), **borrowers** (dearer or scarcer loans), **workers** (lower pay or lost jobs) and **taxpayers** (through a rescue).
>
> The split depends on who can get away. Borrowers or depositors with few alternatives are easier to pass costs to. Government rescue rules also matter. The law names the bank as first holder, but that does not settle who finally pays.

---

### Retention Anchors

**Primitives**

- **Restructuring:** rewriting what is owed or when.
- **Haircut:** present value lost, $1 - PV_{\text{new}}/PV_{\text{old}}$.
- **Inflation erosion:** unexpected price rises shrink fixed money claims.
- **Domestic vs. foreign:** ask where the final loser lives.

**Causal links**

- Unpaid promise → holder's loss → owners, savers, pensioners, borrowers or taxpayers.
- Bank losses → rescue or less lending.
- Bigger haircut → likely dearer and harder borrowing later.
- Inflation surprise → gain to fixed-rate, home-currency borrowers → loss to their lenders.

**Refuted ideas**

- "Foreigners take the loss, so it is free." Count home losses, rescues and the aftermath.
- "Inflation makes debt vanish." The holder pays through lost purchasing power.

**One line to keep:** *Size it, find the holder, follow it to people, then add what comes next.*

Sources:

- [ESM: The 2012 private sector involvement in Greece](https://www.esm.europa.eu/sites/default/files/esmdp11.pdf)
- [Zettelmeyer, Trebesch and Gulati: The Greek Debt Restructuring](https://www.cesifo.org/DocDL/cesifo1_wp4333.pdf)
- [Zettelmeyer, Trebesch and Gulati: The Greek Debt Exchange](https://www.economic-policy.org/wp-content/uploads/2013/04/zettelmeyer.pdf)
- [Zettelmeyer and others: conference version](https://topcat.aeaweb.org/conference/2014/retrieve.php?pdfid=1084)
- [Peterson Institute policy brief 13-3](https://www.piie.com/sites/default/files/publications/pb/pb13-3.pdf)
- [The Conversation: Ghana's domestic debt restructuring](https://theconversation.com/ghanas-domestic-debt-restructuring-has-stalled-four-reasons-why-198239)
- [Reuters via Kitco: Fitch on Ghana's banks](https://www.kitco.com/news/off-the-wire/2023-02-15/ghana-debt-exchange-apossignificantly-weakenapos-some-banks-says-fitch)
- [CEPR: Haircuts and the cost of sovereign default](https://cepr.org/article/bad-haircut-not-forgotten-quickly)
- [Acalin and Ball: World War II debt](https://www.aeaweb.org/doi/10.1257/mac.20230357)
- [AEA research highlight on Acalin and Ball](https://www.aeaweb.org/research/wwii-debt-growth-us)
