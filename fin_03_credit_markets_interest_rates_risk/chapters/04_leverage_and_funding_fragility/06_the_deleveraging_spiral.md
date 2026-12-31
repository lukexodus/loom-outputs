## The Deleveraging Spiral

### Advance Organizer

**Goal.** Given a borrower that must get its leverage back down, you will calculate how much it has to sell, what that selling does to prices, and whether the damage stops.

**What you already have**

- **Row rules (ch00.it02):** you write a formula once, then apply it row by row, with each row feeding the next.
- **Leverage (ch04.it01):** leverage $L$ is assets divided by equity, so a price fall of fraction $f$ costs equity about $L \times f$ of its value.
- **Repo and haircuts (ch04.it05):** a repo lender lends less than the collateral is worth, and that gap (the haircut) caps your leverage.

**Three new terms**

| Term | Plain meaning |
| --- | --- |
| **Forced deleveraging** | Selling assets to repay debt because a lender, a rule or a cash shortage leaves you little choice |
| **Price impact** | The fall in price caused by the selling itself |
| **Loss spiral** | A loop: loss → forced sale → price impact → new loss |

**A real case.** In September 2022, UK government bond yields jumped, so their prices fell sharply. Some pension-linked funds had used borrowed money to **hedge** (offset) the pensions' interest-rate risk. The funds faced urgent demands for cash and collateral. Selling bonds to meet them pushed prices down further, which triggered more demands. The Bank of England stepped in on 28 September and bought bonds to break the loop.

The hedge did not remove all risk. It left a need for cash *now*, the same timing problem you met in **The Hedge That Ran Out of Cash** (ch01.it03).

**When this procedure applies:** a holder is leveraged, must restore a limit or raise cash, and is selling enough to move the price.

> [!question] Entry Prediction  
> A fund holds $1,000m of bonds, funded by $100m of equity and $900m of debt (10× leverage). Bond prices fall 2%. The fund must get back to 10×.
>
> 1. Must it sell about $20m, $180m or $200m?
> 2. If its selling pushes prices down, is it finished after that sale?

> [!check]- Answer & Why
>
> 1. **$180m.** Equity falls to $80m, so 10× allows only $800m of assets. The fund holds $980m and must sell $180m. Selling only the $20m lost would leave $960m on $80m of equity, which is 12×.
> 2. **No.** A further price fall hits the $800m still held. Equity drops again, leverage is above 10× again, and another sale is needed.

### Conceptual Why + Worked Example

#### Step 1: One round, in numbers

The sale cash repays debt. We assume for now that the sold bonds fetch the current price.

| Balance sheet ($m) | Start | After 2% fall | After sale |
| --- | --- | --- | --- |
| Assets | 1,000 | 980 | 800 |
| Debt | 900 | 900 | 720 |
| Equity | 100 | 80 | 80 |
| Leverage | 10× | 12.25× | 10× |

Notice two things. The **price fall** reduces equity. The **sale** does not, at this instant: it removes $180m of assets and $180m of debt together.

#### Step 2: Why the sale is $(L-1) \times f \times A$

Start at leverage $L$ with assets $A$, so equity is $A/L$. Prices fall by fraction $f$.

1. The loss is $fA$, so new equity is $A/L - fA$. *Lenders are owed the same, so equity takes the whole loss.*
2. Allowed assets are $L \times \text{new equity} = A - LfA$. *This rearranges the leverage ratio.*
3. Assets currently held are $A - fA$. *The bonds are now worth less.*
4. The sale is what you hold minus what you may hold:

$$
S = (A - fA) - (A - LfA) = (L-1)\,f\,A
$$

Check: $(10-1) \times 0.02 \times 1000 = \$180\text{m}$.

In words, **each $1 of loss forces $(L-1)$ dollars of sales.** Here $20m of loss forces $180m of sales.

#### Step 3: Add price impact

Suppose each $100m the fund sells pushes the price down another 0.5\%. Per $1m sold, the fall is $k = 0.00005$ (that is, 0.005%).

The $180m sale therefore causes a fall of $180 \times 0.00005 = 0.9\%$. It hits the $800m still held, for a loss of $7.2m.

```mermaid
flowchart TD
    A["Outside price fall"] --> B["Loss reduces equity"]
    B --> C{"Any equity left?"}
    C -- No --> D["Insolvent: spiral ends in ruin"]
    C -- Yes --> E["Leverage above limit: sell (L-1) x loss"]
    E --> F["Selling pushes price down"]
    F --> G["Remaining assets lose value"]
    G --> B
```

#### Step 4: Write the row rules

For each round, with $A$ and $E$ taken from the start of that round:

| Order | Quantity | Rule |
| --- | --- | --- |
| 1 | Price fall $f$ | Round 1: the outside shock. Later: $k \times$ previous sale |
| 2 | Loss $X$ | $f \times A$ |
| 3 | Equity left | $E - X$. **If zero or less, stop.** |
| 4 | Sale $S$ | $(L-1) \times X$ |
| 5 | Next round's assets | $L \times$ equity left |

Applying them ($m, rounded):

| Round | Price fall | Assets at start | Loss | Equity left | Sale | Assets after |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 2.000% | 1,000.0 | 20.00 | 80.00 | 180.00 | 800.0 |
| 2 | 0.900% | 800.0 | 7.20 | 72.80 | 64.80 | 728.0 |
| 3 | 0.324% | 728.0 | 2.36 | 70.44 | 21.23 | 704.4 |
| 4 | 0.106% | 704.4 | 0.75 | 69.69 | 6.73 | 696.9 |
| 5 | 0.034% | 696.9 | 0.23 | 69.46 | 2.11 | 694.6 |
| Where it settles | → 0 | about 693.5 | total about 30.6 | about **69.4** | total about **276** | about 693.5 |

One 2% shock did not produce one $20m loss. It produced about **$30.6m** of losses and $276m of sales.

It stops here because each sale is much smaller than the one before. The ratio of the next sale to this one is $(L-1) \times k \times \text{assets remaining}$. In round 2 that is $9 \times 0.00005 \times 800 = 0.36$, and indeed $64.8 = 0.36 \times 180$.

#### Step 5: Did selling make the fund safer?

Compare with holding on, *if lenders would allow it*, and assuming no one else sells.

| After the 2% shock | Sell back to 10× | Hold |
| --- | --- | --- |
| Equity | about $69.4m | $80m |
| Assets | about $693.5m | $980m |
| Leverage | 10× | 12.25× |
| Sudden further fall that wipes out equity | 10% | about 8.2% |

Selling bought more distance from ruin, but it **cost about $10.6m of equity**. If the further fall were smaller than about 3.7%, the holder would end with more equity than the seller. If larger, the seller would be better off. So "selling always makes a leveraged firm safer" is false: it lowers leverage, but price impact can destroy the equity you are trying to protect.

### Faded Example

> [!question] Fill the missing steps  
> A fund has $500m of assets and $100m of equity, and must stay at 5×. Prices fall 4%. Each $50m it sells pushes the price down another 1\%, so $k = 0.0002$ per $1m.
>
| Round | Price fall | Assets at start | Loss | Equity left | Sale | Assets after |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 4% | 500 | 20 | 80 | ? | ? |
| 2 | ? | ? | ? | ? | ? | ? |
| 3 | ? | ? | ? | ? | ? | ? |
>
> Then decide: are the rounds dying out?

> [!check]- Answer & Why
>
| Round | Price fall | Assets at start | Loss | Equity left | Sale | Assets after |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 4% | 500 | 20 | 80 | 80 | 400 |
| 2 | 1.6% | 400 | 6.40 | 73.60 | 25.60 | 368 |
| 3 | 0.512% | 368 | 1.88 | 71.72 | 7.54 | 358.6 |
>
> - **Sale:** $(5-1) \times 20 = 80$. The multiplier is $L-1 = 4$, not $L = 5$.
> - **Next price fall:** $80 \times 0.0002 = 1.6\%$. It comes from the sale, not from the loss.
> - **Next loss:** apply 1.6% to the $400m *still held*, not to the original $500m.
> - **Dying out:** yes. $25.6 / 80 = 0.32$, and $7.54 / 25.6 \approx 0.29$. Equity settles near $71m.

### Boundary Conditions & Failure Modes

#### When the spiral kills

Take 20× leverage: $1,000m of assets, $50m of equity, a 2% fall, and $k = 0.00015$.

| Round | Price fall | Loss ($m) | Equity left ($m) | Sale ($m) |
| --- | --- | --- | --- | --- |
| 1 | 2% | 20 | 30 | 380 |
| 2 | 5.7% on $600m | 34.2 | **gone** | none possible |

The sale ratio is $19 \times 0.00015 \times 600 = 1.71$, so the next round is *bigger*. Without its own sale, and with no further price move, this fund would still have had $30m of equity. A ratio above 1 is a danger signal, not proof of ruin, because it falls as assets shrink. Run the rows.

#### When the simple formula changes

| What changes | What to do |
| --- | --- |
| Price fall $f \ge 1/L$ | Equity is already gone. Do not apply the sale formula as a rescue. |
| Lender raises the haircut | The leverage limit falls. Use $S = \text{current assets} - L_{new} \times \text{current equity}$. In the first example, moving from 10× to 8× gives $980 - 8 \times 80 = \$340\text{m}$, not $180m. |
| Others sell the same asset | Price fall $= k \times$ **everyone's** sales. |
| Sales fetch less than the current price | The seller takes an extra loss, so this model understates the damage. |
| New equity, patient lending or a large buyer arrives | The loop can weaken or stop, as with the Bank of England's purchases. |

#### Cash trouble and insolvency feed each other

**Illiquidity** means you cannot raise cash in time. **Insolvency** means assets are worth less than debts. In a panic you cannot treat them separately: a cash demand forces a sale, the sale lowers prices, and lower prices can erase equity.

Silicon Valley Bank in March 2023 shows a related loop. It announced a loss of about $1.8 billion from selling securities, together with a plan to raise equity. Depositors then tried to withdraw about $42 billion in a day, and the bank was closed the next morning. That loop ran mainly through **depositor confidence**, not the price-impact rule used here.

A safety label does not switch the loop off. A "AAA" grade is an opinion that the borrower is very unlikely to default. It does not promise that the price cannot fall sharply when many leveraged holders sell at once. Rare, very large losses (**tail risk**) can still occur.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: a bond fund after a rate shock  
> A fund holds $600m of bonds with modified duration 8, funded with $100m of equity and the rest by repo. It must stay at 6×. Yields rise by 0.50 percentage points. Each $100m the fund sells pushes yields up another 0.10 percentage points.
>
> Use the first-order price rule. Run rounds until a round's loss is below $1m. Report the equity left and total sales, and say whether the spiral is dying out.

> [!check]- Answer & Why  
> **Convert yields to prices.** The initial fall is $8 \times 0.50\% = 4\%$. Each $100m sold causes $8 \times 0.10\% = 0.8\%$, so $k = 0.00008$ per $1m.
>
| Round | Price fall | Assets at start | Loss | Equity left | Sale | Assets after |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 4% | 600.0 | 24.00 | 76.00 | 120.00 | 456.0 |
| 2 | 0.960% | 456.0 | 4.38 | 71.62 | 21.89 | 429.7 |
| 3 | 0.175% | 429.7 | 0.75 | 70.87 | 3.76 | 425.2 |
>
> After round 3, equity is about **$70.9m** and total sales about **$146m**. Each sale is under one fifth of the one before, so the spiral is dying out. Round 3's sale still has a small effect, and equity settles near $70.7m.
>
> **Why the steps matter:** duration turns a yield move into a price fall, and leverage turns the loss into a sale five times as large. The first-order rule ignores convexity, so these are approximations.

> [!question] Transfer: the fund that had no bad news  
> Fund X has just sold $180m and now holds $800m with $80m of equity (10×). Its sale pushes the price down 0.9\%. Fund Y holds $300m of the same bond with $15m of equity (20×). Y suffered no earlier shock.
>
> Each $100m sold by anyone lowers the price 0.5%.
>
> 1. What must Y sell after the 0.9% fall?
> 2. Both funds now sell what they need to restore their limits. What is the next price fall, and how does it compare with X selling alone?
> 3. Y's manager says, "We are still solvent. This is only a cash problem." What is wrong with relying on that?

> [!check]- Answer & Why
>
> 1. Y loses $0.9\% \times 300 = \$2.7\text{m}$, leaving $12.3m of equity. It sells $19 \times 2.7 = \$51.3\text{m}$ and keeps $246m.
> 2. X loses $0.9\% \times 800 = \$7.2\text{m}$ and sells $64.8m. Total sales are $64.8 + 51.3 = \$116.1\text{m}$, so the next fall is about **0.58%**. With X alone it would be about 0.32%. This is **contagion**: the shared price carries one fund's trouble to another, with no loan between them.
> 3. Y is solvent *now*, but selling lowers the value of what it and X still hold. Further rounds reduce equity, so a cash problem can become a solvency problem. Y needs to run the rows with everyone's sales included.

### Retention Anchors

**Decision triggers**

- "Must restore leverage," "margin call" or "lender raised the haircut": calculate the forced sale.
- "Many holders own the same thing": add up **all** sales before calculating price impact.
- "It is hedged": ask where cash comes from if the hedge demands it first.

**Invariants** (true under this model)

- With an unchanged limit, $S = (L-1) \times \text{loss}$.
- After a completed round, assets $= L \times$ equity.
- Next price fall $= k \times$ total sales.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Sell the amount you lost." | Sell $(L-1)$ times the loss. |
| "Selling is always safer." | It cuts leverage but can cost equity, or all of it. |
| "One shock means one loss." | Each sale can start another round. |
| Applying the new price fall to the old assets | Apply it only to what is still held. |
| Continuing after equity reaches zero | Stop. The firm is insolvent. |
