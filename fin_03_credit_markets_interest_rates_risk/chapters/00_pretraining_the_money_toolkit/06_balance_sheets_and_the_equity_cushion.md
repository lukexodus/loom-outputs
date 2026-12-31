## Balance Sheets and the Equity Cushion

### Advance Organizer

In the debt contracts unit (ch00.it05), you looked at one promise at a time: who lends, who borrows, what must be repaid, and by when. A bank has a huge number of these promises running at once. It is the **lender** in some and the **borrower** in others.

This unit puts all of them on one page so you can answer a single question: **when something the bank owns loses value, who takes the hit?**

The question is a practical one. In March 2023, California regulators closed Silicon Valley Bank, a large US bank. Later units examine how banks get into trouble, and all of that work starts from the page you will build here.

You already have the two tools you need:

- **Row-by-row tables (ch00.it02):** each new row is the old row plus whatever the latest event changes.
- **Debt contracts (ch00.it05):** the borrower owes the lender principal (the amount lent), perhaps with coupons (interest payments). Default means failing to pay as promised, and collateral is property the lender can take if that happens.

> [!question] Entry Prediction  
> Harbor Bank's owners put in $10. Customers deposit $90. The bank lends $70 of that money and spends $5 on a building.
>
> Then a borrower who owes $6 of the $70 defaults, with no collateral. Which recorded numbers shrink: the bank's cash, the customers' deposits, or something else? Write down your answer before reading on.

> [!check]- Answer & Why  
> **The loans shrink by $6, and the owners' stake shrinks by $6.**
>
> Cash does not move, because that money left the bank when the loan was made. Deposits do not move, because the bank still owes customers $90. A borrower failing to pay the bank does not cancel what the bank owes someone else. The next section shows this line by line.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete story

Three words organise everything:

- **Assets** are what the bank owns, including money that others owe to it. Examples are cash, loans it has made, and its building.
- **Liabilities** are what the bank owes to others. A **deposit** (money a customer places with the bank and can ask to have back) is a liability.
- **Equity** is what would be left for the owners if you subtracted everything owed from everything owned.

A **balance sheet** is a snapshot of these three at one moment. In this unit, take the recorded value of each asset as given.

#### Step 2: Worked example, one event at a time

All amounts are in dollars.

| Step | Event | Cash | Loans | Building | Deposits | Equity | Assets = Liabilities + Equity |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Owners put in 10 | 10 | 0 | 0 | 0 | 10 | 10 = 0 + 10 |
| 2 | Customers deposit 90 | 100 | 0 | 0 | 90 | 10 | 100 = 90 + 10 |
| 3 | Bank lends 70 | 30 | 70 | 0 | 90 | 10 | 100 = 90 + 10 |
| 4 | Bank buys a building for 5 | 25 | 70 | 5 | 90 | 10 | 100 = 90 + 10 |
| 5 | 6 of loans default, no collateral | 25 | 64 | 5 | 90 | 4 | 94 = 90 + 4 |

Why each row changes the way it does:

1. **Owners put in money.** Cash arrives, and nobody has to be repaid on a promised date or amount. It all counts as the owners' stake.
2. **Customers deposit.** Cash arrives, *and* a debt of the same size is created. The owners are no richer.
3. **The bank lends.** Cash is swapped for a borrower's promise to repay. One asset becomes another.
4. **The bank buys a building.** This is another swap of one asset for another.
5. **A borrower defaults.** A promise the bank owned is now worth nothing. Nothing arrives to replace it, and nothing the bank owes has gone away. The difference must come out of equity.

#### Step 3: The picture

The left column of each pair is what the bank owns. The right column shows who has a claim on it. The two columns are always the same height.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" role="img" aria-label="Balance sheet before and after a 6 dollar default: loans and equity both shrink by 6, deposits stay at 90" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>(svg_diagram) One default of 6: before and after</title>  
<rect x="0" y="0" width="640" height="340" fill="`#ffffff`" />  
<text x="165" y="22" text-anchor="middle" font-size="14" font-weight="bold" fill="`#111111`">Before default</text>  
<text x="475" y="22" text-anchor="middle" font-size="14" font-weight="bold" fill="`#111111`">After default of 6</text>  
<rect x="60" y="50" width="100" height="12" fill="`#d9d9d9`" stroke="`#333333`" />  
<text x="110" y="60" text-anchor="middle" font-size="10" fill="`#111111`">Building 5</text>  
<rect x="60" y="62" width="100" height="168" fill="`#a9cce3`" stroke="`#333333`" />  
<text x="110" y="150" text-anchor="middle" font-size="13" fill="`#111111`">Loans 70</text>  
<rect x="60" y="230" width="100" height="60" fill="`#d4e6f1`" stroke="`#333333`" />  
<text x="110" y="265" text-anchor="middle" font-size="13" fill="`#111111`">Cash 25</text>  
<rect x="170" y="50" width="100" height="24" fill="`#f5b041`" stroke="`#333333`" />  
<text x="220" y="67" text-anchor="middle" font-size="12" fill="`#111111`">Equity 10</text>  
<rect x="170" y="74" width="100" height="216" fill="`#d7bde2`" stroke="`#333333`" />  
<text x="220" y="185" text-anchor="middle" font-size="13" fill="`#111111`">Deposits 90</text>  
<rect x="370" y="64.4" width="100" height="12" fill="`#d9d9d9`" stroke="`#333333`" />  
<text x="420" y="74" text-anchor="middle" font-size="10" fill="`#111111`">Building 5</text>  
<rect x="370" y="76.4" width="100" height="153.6" fill="`#a9cce3`" stroke="`#333333`" />  
<text x="420" y="157" text-anchor="middle" font-size="13" fill="`#111111`">Loans 64</text>  
<rect x="370" y="230" width="100" height="60" fill="`#d4e6f1`" stroke="`#333333`" />  
<text x="420" y="265" text-anchor="middle" font-size="13" fill="`#111111`">Cash 25</text>  
<rect x="480" y="64.4" width="100" height="9.6" fill="`#f5b041`" stroke="`#333333`" />  
<text x="586" y="73" font-size="12" fill="`#111111`">Equity 4</text>  
<rect x="480" y="74" width="100" height="216" fill="`#d7bde2`" stroke="`#333333`" />  
<text x="530" y="185" text-anchor="middle" font-size="13" fill="`#111111`">Deposits 90</text>  
<line x1="370" y1="50" x2="580" y2="50" stroke="`#c0392b`" stroke-width="1.5" stroke-dasharray="5 4" />  
<text x="475" y="43" text-anchor="middle" font-size="12" fill="`#c0392b`">missing slice = loss of 6</text>  
<text x="110" y="310" text-anchor="middle" font-size="12" fill="`#111111`">Assets 100</text>  
<text x="220" y="310" text-anchor="middle" font-size="12" fill="`#111111`">Claims 100</text>  
<text x="420" y="310" text-anchor="middle" font-size="12" fill="`#111111`">Assets 94</text>  
<text x="530" y="310" text-anchor="middle" font-size="12" fill="`#111111`">Claims 94</text>  
</svg>

#### Step 4: The abstract rule

Write $A$ for total assets, $L$ for total liabilities and $E$ for equity. Equity is defined as the **residual**, meaning the leftover:

$$
E = A - L
$$

Rearranging gives the **balance-sheet identity** (an identity is an equation that is true by construction):

$$
A = L + E
$$

---

### First-Principles Mechanism & Misconceptions

#### Why equity absorbs the loss

A liability is a debt contract. The amount owed is set by that contract, not by how well the bank's own loans turn out. Owners have no such fixed amount. They get whatever remains.

So suppose assets fall by an amount $F$ while liabilities stay the same:

$$
E_{\text{new}} = (A - F) - L = (A - L) - F = E - F
$$

Equity falls by exactly the size of the loss. This is why it is called a **cushion**: it takes the hit before the amounts owed to others are threatened.

#### Where the cushion runs out

Go back to Harbor Bank before the default, with $A = 100$, $L = 90$ and $E = 10$.

- A loss of 6 leaves $E = 4$. Assets (94) still exceed what is owed (90).
- A loss of 10 leaves $E = 0$. Assets exactly match what is owed.
- A loss of 14 leaves $E = -4$. The bank owes 90 but owns only 86.

In the last case, the page still balances: $86 = 90 + (-4)$. **A balance sheet that balances does not prove the bank is healthy.** The identity holds even when the lenders, including depositors, cannot all be paid from these assets. Who finally bears that shortfall depends on laws and protection schemes outside this unit.

The cushion can also be stated as a percentage. Harbor Bank's assets can fall by $10/100 = 10\%$ before equity reaches zero.

#### The general row rule

The symbol $\Delta$ means "change in". For any event:

$$
\Delta E = \Delta A - \Delta L
$$

```mermaid
flowchart TD
    A["An event happens"] --> B["Update every asset and liability it touches"]
    B --> C{"Change in assets minus change in liabilities"}
    C -->|"Zero"| D["Equity unchanged"]
    C -->|"Positive"| E["Gain: equity grows"]
    C -->|"Negative"| F{"Is the loss bigger than equity?"}
    F -->|"No"| G["Equity absorbs all of it"]
    F -->|"Yes"| H["Equity goes below zero: assets cannot cover what is owed"]
```

#### Misconception 1: "Equity is a pile of cash set aside for emergencies"

> [!question] Predict  
> A bank has equity of 10. It then lends out every dollar of cash it holds. What is its equity now?

> [!check]- Answer & Why  
> **Still 10.**
>
> **Refute:** If equity were a pile of cash, lending out all the cash would destroy it. But lending swaps one asset (cash) for another (a loan). Total assets and total liabilities do not change, so $A - L$ does not change.
>
> **Repair:** Equity is not an item you can find in a vault. It is the result of a subtraction. It sits on the claims side of the page and says how much of the assets belongs to the owners after debts. Cash sits on the assets side. A bank can have large equity and little cash, or lots of cash and little equity.

#### Misconception 2: "Customer deposits are the bank's own money"

> [!question] Predict  
> Customers deposit another $1,000 in cash. The bank now holds that cash and may lend it. How much richer are the bank's owners at that moment?

> [!check]- Answer & Why  
> **Not at all.**
>
> **Refute:** $\Delta A = +1000$ and $\Delta L = +1000$, so $\Delta E = 1000 - 1000 = 0$.
>
> **Repair:** The bank does control the cash and can use it, so it is correctly listed as an asset. But it arrives attached to an equal debt. In the language of ch00.it05, the depositor is the **lender** and the bank is the **borrower**.

---

### Contrasting Cases

In each case below, something worth 6 changes hands or disappears. Compare what happens to equity.

| Case | Event | $\Delta A$ | $\Delta L$ | $\Delta E$ | Loss? |
| --- | --- | --- | --- | --- | --- |
| Example 1 | A bank's borrower defaults on 6, no collateral | −6 | 0 | −6 | Yes |
| Example 2 | A flood wrecks a bakery's uninsured oven, recorded at 6 | −6 | 0 | −6 | Yes |
| Example 3 | A borrower who owes 10 defaults, and the bank takes collateral worth 6 | −10 + 6 = −4 | 0 | −4 | Yes, but only 4 |
| Non-example 1 | A depositor withdraws 6 in cash | −6 | −6 | 0 | No |
| Non-example 2 | A bank lends 6 in cash | −6 + 6 = 0 | 0 | 0 | No |

- **Examples 1 and 2** look different (a bank and a bakery) but have the same structure.
- **Example 3** shows that default and loss are not the same size. Collateral replaces part of what was lost.
- **Non-example 1** is the important trap. Assets fall, yet there is no loss, because the debt falls by the same amount.

The precise rule is therefore: **equity absorbs any fall in assets that is not matched by a fall in liabilities.**

---

### Faded Example

Lighthouse Bank's first three events are done for you.

| Step | Event | Cash | Loans | Property taken | Deposits | Equity |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Owners put in 8 | 8 | 0 | 0 | 0 | 8 |
| 2 | Customers deposit 72 | 80 | 0 | 0 | 72 | 8 |
| 3 | Bank lends 60 | 20 | 60 | 0 | 72 | 8 |
| 4 | A borrower repays 10 of principal plus a coupon of 1, in cash | ? | ? | ? | ? | ? |
| 5 | A borrower owing 15 defaults, and the bank takes collateral worth 9 | ? | ? | ? | ? | ? |

> [!question] Complete rows 4 and 5  
> Fill in each row, then check that assets equal liabilities plus equity.

> [!check]- Answer & Why  
> **Row 4:** cash 31, loans 50, property 0, deposits 72, equity 9. Check: $31 + 50 = 72 + 9 = 81$.
>
> Cash rises by 11. The loan falls by only 10, because that is the principal paid back. The extra 1 is a gain to the owners, so equity rises by 1.
>
> **Row 5:** cash 31, loans 35, property 9, deposits 72, equity 3. Check: $31 + 35 + 9 = 72 + 3 = 75$.
>
> The full 15 loan leaves the page and property worth 9 enters it. The net loss of 6 comes out of equity. Deposits stay at 72.

---

### Exit Check (Unassisted Production)

Answer each one without looking back.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why a loan default lowers equity and not deposits.

> [!check]- Answer & Why  
> The default destroys part of an asset the bank owns. The amount the bank owes depositors is fixed by a separate contract, which the default does not change. Since equity is assets minus liabilities, the whole net loss shows up in equity.
>
> A complete answer mentions both that the debt is **unchanged** and that equity is the **leftover**.

> [!question] 2. Discrimination  
> Which of these events change a bank's equity, and by how much?
>
> - (a) A customer deposits 30.
> - (b) A borrower repays 5 of principal.
> - (c) The bank pays depositors 2 of interest in cash (not previously recorded as owed).
> - (d) A borrower owing 8 defaults, and the bank takes collateral worth 8.

> [!check]- Answer & Why  
> **Only (c): equity falls by 2.**
>
> - (a) Cash and deposits both rise by 30.
> - (b) Cash rises by 5 and loans fall by 5.
> - (c) Cash falls by 2 and the amount owed in deposits is unchanged, so the owners bear it.
> - (d) A loan of 8 is replaced by property worth 8. There is a default but no loss on this balance sheet.

> [!question] 3. Novel transfer  
> A new ferry company's owners put in 40. It borrows 160 and spends 180 on boats. A storm then destroys an uninsured boat recorded at 50.
>
> Build the balance sheet before and after. What is the largest percentage fall in total assets that equity could have absorbed? What happened here?

> [!check]- Answer & Why  
> **Before:** cash $40 + 160 - 180 = 20$, boats 180, so $A = 200$. Liabilities are 160 and equity is 40.
>
> **Largest fall absorbed:** $40/200 = 20\%$.
>
> **After:** cash 20, boats 130, so $A = 150$. Liabilities are still 160, so $E = -10$.
>
> The loss of 50 was 25% of assets, more than the 20% cushion. Equity absorbs the first 40. The remaining 10 is a shortfall: the company owes more than it owns. The 20 of cash is not an extra cushion, because it is already counted in $A$.

> [!question] 4. Spiral link to debt contracts  
> A bank makes a home loan and also accepts a deposit. For each contract, name the lender, the borrower and the side of the bank's balance sheet. Which one can the home buyer's default shrink directly?

> [!check]- Answer & Why
>
> - **Home loan:** the bank is the lender, the home buyer is the borrower, and it is an **asset** of the bank.
> - **Deposit:** the customer is the lender, the bank is the borrower, and it is a **liability** of the bank.
>
> The home buyer's default shrinks the **loan** directly (net of any collateral taken). It does not shrink the deposit, because the depositor's contract is with the bank, not with the home buyer.

---

### Retention Anchors

**Primitives**

- **Assets:** what is owned, including what others owe you.
- **Liabilities:** what you owe others.
- **Equity:** the residual, $E = A - L$.
- **Identity:** $A = L + E$.

**Causal edges**

- Unmatched fall in assets → equity falls by the same amount.
- Matched fall in assets and liabilities → equity unchanged.
- One asset swapped for another of equal value → equity unchanged.
- Loss larger than equity → equity below zero → assets cannot cover what is owed.

**Refuted misconceptions**

- ~~Equity is emergency cash.~~ It is the result of a subtraction, not an object in a vault.
- ~~Deposits are the bank's own money.~~ The bank holds the cash but owes an equal amount.
