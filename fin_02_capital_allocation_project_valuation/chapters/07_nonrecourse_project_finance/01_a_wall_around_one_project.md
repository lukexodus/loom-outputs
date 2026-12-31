## A Wall Around One Project

### Advance Organizer

Two ideas carry over. From *Lenders and Owners*, a lender holds a fixed promised claim that is paid first, and an owner gets what is left. From *Borrowing Into Fragility*, fixed debt payments set against uncertain cash can push a company into distress.

This unit solves a problem those ideas create. A company wants to build something so large that, if it failed, repaying the loan could wreck the whole company. **Can it borrow for the project without putting everything else it owns behind the loan?**

Four everyday words are needed first.

| Word | Plain meaning |
| --- | --- |
| **Recourse** | A lender's right to go after someone, or something, to get repaid |
| **Collateral** | Property a lender may take and sell if the loan is not repaid |
| **Sponsor** | The company that sets up a project and puts owner's money into it |
| **Limited liability** | A company's owners can lose what they put in, but do not automatically owe the company's debts |

> [!question] Entry Prediction  
> Northfield Energy owns assets worth $5,000 million. It builds a power plant through a new company, Delta Power. The plant costs $1,000 million: banks lend Delta $700 million, and Northfield puts in $300 million as owner. Northfield signs **no promise** to repay the loan.
>
> A spreadsheet valued the plant at $1,180.4 million. Demand for its power then fell far short of forecast. The plant and Delta's cash now fetch only $450 million.
>
> Who absorbs the missing $250 million of the loan: Northfield, the banks, or both?

> [!check]- Answer & Why  
> **The banks.** They lent to Delta, so they can collect from what Delta has. Northfield loses the $300 million it put in, but its other assets are not behind this loan.
>
> Notice also that the decimal in "1,180.4" bought no safety. A valuation can be very precise and very wrong, and a lender is repaid from what the plant is actually worth.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Picture the wall

Imagine a walled compound. Inside are one **power plant** and its own **project cash box**. The **sponsor's money** has been carried inside. The **parent's other assets** stand outside. **Lenders** can reach what is inside the **project company wall**, but their claim does not pass through it to the sponsor's other property.

<!-- tapestry-visual:start id=ch07.it01.v1 -->
![A walled compound holds a power plant, a cash box and the sponsor's invested money. An arrow from lenders reaches into the compound and stops at the far wall, leaving the parent company's other buildings outside its reach.](Attachments/ch07_it01_v1.webp)
*The lenders' claim reaches what is inside the project company and stops at its boundary.*
<!-- tapestry-visual:end id=ch07.it01.v1 -->

**Where the picture misleads:** the wall is made of law and signed documents, not concrete. A sponsor's promise can cut a door in it. It also does nothing to protect money the sponsor has already carried inside.

#### Step 2: Draw the claims

```mermaid
flowchart LR
  L["Lenders"] -->|"loan 700"| V["Delta Power<br/>plant and cash"]
  P["Northfield, the sponsor"] -->|"owner's money 300"| V
  V -->|"paid first"| L
  V -->|"gets what is left"| P
  P --- O["Northfield's other assets"]
  L -. "no claim without a promise" .-x O
```

The diagram contains three new ideas.

- A **special purpose vehicle (SPV)**, or *project company*, is a separate company created for one project. It owns the assets, borrows the money and collects the cash. Delta Power is the SPV.
- **Non-recourse debt** is repaid only from the SPV's cash, its assets and any other collateral pledged for that loan. **Limited-recourse debt** adds specific sponsor promises that are capped, conditional or both.
- **Sponsor's equity at risk** is the owner's money the sponsor has put in, or is bound to put in, and can lose if the project fails.

So what can Delta's lenders seize?

| Under the basic non-recourse loan | Can they take it? |
| --- | --- |
| Delta's plant and cash, where pledged as collateral | Yes |
| Northfield's shares in Delta, if pledged | Yes, so they can gain ownership of Delta |
| Northfield's other factories, cash and buildings | **No** |

#### Step 3: Worked example, one failure under three structures

The plant cost 1,000 and now fetches 450. The loan is 700. All figures are in millions. To isolate the idea, assume nothing has been repaid and ignore interest and legal costs.

1. **Find the total loss.** $1000 - 450 = 550$. This comes first because a legal structure does not change what the plant is worth.
2. **Find the lenders' shortfall after the sale.** $700 - 450 = 250$. This is the amount they might try to collect elsewhere.
3. **Check what the sponsor promised.** That promise, if any, decides how much of the 250 crosses the wall.
4. **Add the sponsor's money already lost.** The sale does not cover the loan, so nothing is left for the owner. Northfield has lost its 300.

| Structure | Extra paid by Northfield | Northfield's total loss | Lenders' loss | Total |
| --- | --- | --- | --- | --- |
| Non-recourse | 0 | 300 | 250 | 550 |
| Limited: guarantee up to 100 | 100 | 400 | 150 | 550 |
| Full recourse: guarantees the whole loan | 250 | 550 | 0 | 550 |

A *guarantee* is a promise to pay if the borrower does not. The full-recourse row assumes Northfield is able to pay.

**Read the last column.** The wall changes who bears the loss. It does not make the loss smaller.

#### Step 4: Faded examples

> [!question] Faded Example A  
> The loan is non-recourse, but the plant fetches **800**.  
> Total loss = ____. Lenders' shortfall = ____. Northfield gets back ____. Northfield's loss = ____.

> [!check]- Answer & Why  
> Total loss $= 1000 - 800 = 200$. Shortfall $= 0$. Northfield gets back $800 - 700 = 100$, so it loses $300 - 100 = 200$.
>
> The owner absorbs the first losses. The lenders are untouched because the plant still fetches more than they are owed.

> [!question] Faded Example B  
> Northfield guarantees up to **100**. The plant fetches **650**. How much does the guarantee pay, and who loses what?

> [!check]- Answer & Why  
> The shortfall is $700 - 650 = 50$. The guarantee pays **50**, not 100, because a cap is the most that can be paid, not an automatic payment. Northfield loses $300 + 50 = 350$ and the lenders lose 0.

#### Step 5: The general rule

Let $C$ be project cost, $D$ the debt, $E = C - D$ the sponsor's money, $A$ what the assets and cash fetch, and $G$ the guarantee cap. For a failed project where $A \le C$:

$$
\text{shortfall } S = \max(0,\ D - A)
$$

$$
\text{sponsor's loss} = E - \max(0,\ A - D) + \min(G,\ S)
$$

$$
\text{lenders' loss} = S - \min(G,\ S)
$$

The two losses always add to $C - A$. Non-recourse means $G = 0$. A full guarantee means $G$ is large enough to cover any shortfall. For limited recourse, apply $G$ only if the condition in the promise has occurred.

---

### First-Principles Mechanism & Misconceptions

#### Why the wall holds

It needs **both** of these:

1. **A separate borrower.** The SPV's debts are its own, and limited liability means its owner does not automatically owe them.
2. **No sponsor promise that reaches around it.** A separate company with a parent guarantee offers the parent no protection from that loan.

The wall also works in the other direction. If Northfield itself runs into trouble, its creditors do not ordinarily own Delta's plant. They can reach Northfield's shares in Delta, which are worth only what is left after Delta's debts, subject to any claim already held over those shares.

#### Why sponsors choose it

- **A known limit on damage.** One failed project is less likely to drag the parent into distress.
- **Room for a large project.** A sponsor can attempt something that would be dangerous to back with its whole business.
- **Cleaner partnerships.** Several sponsors can each limit what they stand to lose.

The price is real. Lenders with no fallback usually charge more, ask for more say and require more legal work. They agree because they can study one project closely and because the sponsor's money takes losses first. Here, the value can fall from 1,000 to 700, a 30% drop, before the lenders lose principal (the amount lent).

#### The central misconception: "The parent must repay if the project fails"

> [!question] Predict  
> Delta fails. Northfield still has plenty of money. The banks ask it for the missing 250 under the basic non-recourse loan. Must it pay?

> [!check]- Answer & Why  
> **No.** **Refute:** having money is different from owing money. The banks lent to Delta and accepted that Northfield would not stand behind the loan.
>
> **Repair:** the parent owes only what it has promised or what the law separately imposes on it. Check for guarantees, promises to add money and extra collateral. Fraud, false statements or mixing Delta's money with Northfield's can also expose the parent. It may *choose* to rescue Delta, but choice is not duty.

#### Four neighboring traps

**"Non-recourse means the sponsor risks nothing."** Northfield lost 300. Its downside is limited, not removed.

**"The SPV's debt is automatically off the parent's books."** Recourse and accounting are separate questions. If the parent controls the SPV, rules such as IFRS 10 generally require the group's combined accounts to include the SPV's debt.

**"A public-private partnership (PPP) through an SPV removes all public risk."** The government may not owe the banks. But if people need the service, it may pay to keep the project going, or it may already have given promises of its own. The private sponsor's wall does not automatically protect taxpayers.

**"Debt is cheaper than equity, so borrow as much as possible."** Suppose there is a 1-in-10 chance that the assets fetch only 450, and otherwise the loan is fully repaid.

| Non-recourse loan | Loss to lenders if it fails | Scenario-weighted loss |
| --- | --- | --- |
| 700 | 250 | $0.10 \times 250 = 25$ |
| 800 | 350 | $0.10 \times 350 = 35$ |

Lenders need to be paid for that risk. More borrowing also leaves a thinner owner's cushion, so the quoted price of debt cannot be assumed to stay the same.

---

### Contrasting Cases

| Case | What the sponsor promised | What lenders can reach | Label |
| --- | --- | --- | --- |
| **A.** A solar farm held by an SPV | Nothing beyond its owner's money | Pledged project assets, cash and shares | Non-recourse |
| **B.** A toll road held by an SPV | Up to 100 for construction overspending | The same, plus up to 100 if overspending occurs | Limited recourse |
| **C. Non-example:** a warehouse subsidiary borrows | Parent guarantees the whole loan | The subsidiary and the parent | Full recourse |
| **D. Non-example:** a company builds a plant and borrows in its own name | The company is the borrower | Its assets, subject to other lenders' claims and order of payment | Ordinary company borrowing |

Case B contains a trap. A promise covering construction overspending does **not** pay merely because traffic is weak. Read the trigger as well as the cap.

Case C shows that a separate company name is not enough.

For an unfamiliar deal, ask:

1. Who is the borrower?
2. What else has the sponsor promised, up to what amount, and triggered by what?
3. What would the assets and cash be worth if the forecast failed?

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain what stops a lender from reaching the parent's other assets. Name two necessary conditions.

> [!check]- Answer & Why  
> The borrower must be a **separate company**, and the parent must have given **no promise or collateral that opens a route to those assets**. Separation keeps the SPV's debts its own. A guarantee creates a new debt-like duty for the parent.

> [!question] 2. Discrimination  
> A subsidiary borrows. Classify each arrangement.
>
> - (i) The parent will add up to 60 if the subsidiary runs short.
> - (ii) The parent will repay any part the subsidiary cannot.
> - (iii) The parent signs no payment promise but pledges its head office as collateral.

> [!check]- Answer & Why
>
> - (i) **Limited recourse:** the parent's extra duty is capped and conditional.
> - (ii) **Full recourse:** the promise covers the whole shortfall.
> - (iii) **Limited recourse:** lenders can reach one named outside asset, though not everything the parent owns.

> [!question] 3. Novel transfer  
> A water treatment plant costs 800: lenders provide 600 to an SPV and two sponsors provide 200. Harbor provides 60% of that 200 and Cove 40%. Harbor alone guarantees up to 50 of any loan shortfall. The plant fails, and its assets and cash fetch 380. Nothing has been repaid. Ignore interest and costs. Who loses what?

> [!check]- Answer & Why  
> Total loss is $800 - 380 = 420$. Loan shortfall is $600 - 380 = 220$.
>
> - Harbor loses $120 + 50 = 170$.
> - Cove loses 80.
> - Lenders lose $220 - 50 = 170$.
>
> The check is $170 + 80 + 170 = 420$. Harbor's guarantee does not create a duty for Cove.

> [!question] 4. Spiral link: the toll road that came back  
> Return to Wreck 3. Suppose the road's SPV borrowed without recourse, traffic fell far below forecast and the government took the road back. An official says, "The private side carried all the risk, so the public carried none." Test that claim.

> [!check]- Answer & Why  
> The sponsor's owner's money normally takes the first loss, then the lenders absorb any unpaid amount. The sponsor's other assets remain protected unless something opens a route to them.
>
> The claim about the public **does not follow**. Check whether the government paid compensation, took on debt, gave a guarantee or now spends money to keep the road running. Also compare what the public expected to receive with what it received. A wall around the sponsor is not evidence that the public lost nothing.

---

### Retention Anchors

**Primitives**

- **SPV:** one separate company holding one project.
- **Non-recourse debt:** repayment comes only from the project company and collateral pledged for the loan.
- **Limited recourse:** specified extra routes to the sponsor.
- **Sponsor's equity at risk:** owner's money put in or committed that can be lost.

**Causal edges**

- Separate borrower + no outside promise → lenders' claim stops at the wall.
- Sponsor guarantee → some or all of the shortfall crosses the wall.
- Assets worth less → owner's cushion is used up first → lenders lose next.
- No fallback to the parent → more lender risk → usually a higher charge.

**Refuted**

- ✗ The parent must always repay a failed project's loans.
- ✗ Non-recourse means the sponsor cannot lose.
- ✗ The wall makes a bad project less bad.
- ✗ A PPP's company structure removes all public risk.

**Question to carry forward:** if lenders can rely on only one project, what could make its future cash dependable enough to lend against?
