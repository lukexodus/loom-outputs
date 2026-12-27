## Cross Currencies without Mixing Them

### Advance Organizer

**Where you are:** Chapter 2, The Immutable Double-Entry Ledger. In *Journal Entries Whose Postings Sum to Zero* you learned that each currency in a journal entry must sum to zero on its own.

**Refresher from *Split without Creating or Destroying a Cent*:** divide a total into whole minor units and hand out the remainder by a declared rule, so the parts add up to the total by construction.

**The problem:** a conversion takes in one currency and gives out another. The *Penny Drift* crime scene showed how value can appear or vanish when currencies and rounding meet. This unit shows how to record a conversion so that it balances, stays balanced, and hides nothing.

Assume the caller is already signed in and allowed to make the request. All exchange rates here are made up for illustration.

> [!question] Entry Prediction  
> A user converts US$100.00 into ₱5,812.34. A developer records two posting lines, using **debit positive, credit negative** and integer minor units (cents and centavos):
>
| Account | Currency | Amount |
| --- | --- | --- |
| User wallet | USD | +10000 |
| User wallet | PHP | −581234 |
>
> Does this entry satisfy your zero-sum rule? If not, what is the smallest addition that fixes it without changing either line?

> [!check]- Answer & Why  
> It fails twice. USD sums to +10000 and PHP sums to −581234. Dollars cannot cancel pesos, because they are different units.
>
> Add **one line in each currency**: −10000 USD and +581234 PHP. Both go to accounts that belong to the platform, because the platform is the other side of the trade. It accepted dollars and gave out pesos.

### Concrete-to-Abstract Model

#### Concrete: a money-changer with two drawers

You hand a money-changer US$100. The bill goes into the **dollar drawer**. ₱5,812.34 comes out of the **peso drawer**. No dollar turned into a peso. Each drawer changed in its own currency, and a **rate slip** records why those two changes belong together.

<!-- tapestry-visual:start id=ch02.it06.v1 -->
![A counter with two walled-off drawers. Dollars enter one, pesos leave the other, and a single rate slip spans both.](Attachments/ch02_it06_v1.jpg)
*Two drawers, two movements, one slip that ties them together.*
<!-- tapestry-visual:end id=ch02.it06.v1 -->

In the ledger, each drawer's side of the trade is a **foreign-exchange (FX) position account**, and the rate slip is data stored on the entry. The picture breaks in one place: a real drawer cannot hold less than nothing, while a position account can carry either sign.

#### Representational: two balanced halves in one entry

```mermaid
flowchart LR
    subgraph E["One journal entry. Rate: 58.1234 PHP per 1 USD"]
        subgraph U["USD half, sums to 0"]
            W1["User wallet USD<br/>+10000"] --- P1["FX position USD<br/>-10000"]
        end
        subgraph H["PHP half, sums to 0"]
            P2["FX position PHP<br/>+581234"] --- W2["User wallet PHP<br/>-581234"]
        end
    end
    P1 -. "joined by entry and stored rate" .- P2
```

The wallet is a liability (money the platform owes the user). The +10000 debit means "we owe you fewer dollars". The −581234 credit means "we owe you more pesos".

#### The position account

An **FX position account** is the platform's own account that takes the other side of a conversion. Keep one per currency. Its balance, derived from its postings, reads like this:

| Balance sign | Meaning from conversions |
| --- | --- |
| Negative (credit) | The platform has, on net, taken in this currency |
| Positive (debit) | The platform has, on net, given out this currency |

After this trade the platform is up $100.00 and down ₱5,812.34. That gap matters because its worth changes when the rate changes. This course files position accounts under equity (the platform's own stake) in the chart of accounts.

> [!note] Design decision: one position account per currency, or one per currency pair?  
> **Recommended default: per currency** (`FX position USD`, `FX position PHP`). It is simpler, and the rate on each entry already says which pair was traded. Split by pair only if a business report needs that separation.

#### The rate captured on the entry

Store the rate **on the journal entry**, as it was when the trade happened:

- the number, as an exact decimal: `58.1234`
- its direction: **PHP per 1 USD** (without this, nobody knows whether to multiply or divide)
- the rounding mode: **half-even** (an exact half goes to the even neighbor)

With source amount $m_{src}$, rate $r$, and currency exponents $e_{src}$ and $e_{dst}$:

$$
m_{dst} = \text{round}\left(m_{src} \times r \times 10^{\,e_{dst} - e_{src}}\right)
$$

This gives you two separate checks. **Each currency sums to zero**, and **the converted amount equals a fresh calculation from the stored rate**, exactly.

```python
from decimal import Decimal, ROUND_HALF_EVEN

def convert(minor, rate, src_exp, dst_exp):
    exact = Decimal(minor) * rate * Decimal(10) ** (dst_exp - src_exp)
    return int(exact.quantize(Decimal("1"), rounding=ROUND_HALF_EVEN))

def unbalanced(lines):                      # lines: (account, currency, amount)
    totals = {}
    for _, currency, amount in lines:
        totals[currency] = totals.get(currency, 0) + amount
    return {c: t for c, t in totals.items() if t != 0}   # {} means balanced

assert convert(10000, Decimal("58.1234"), 2, 2) == 581234
```

The first check alone is not enough. If both PHP lines said 581235, PHP would still sum to zero. The recalculation catches it.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: one buyer, three sellers

A buyer pays US$30.00 from a USD wallet for three items at $10.00 each. Each seller is promised **their own price** converted to pesos at 58.1234, rounded half-even. The conversion itself is done once, on the $30.00 total.

**Step 1. Convert what each seller was promised.** 1000 × 58.1234 = 58123.4, which rounds to **58123**. *Why:* each promise is a separate amount owed, so each is rounded separately. Together they come to 174369.

**Step 2. Convert the total.** 3000 × 58.1234 = 174370.2, which rounds to **174370**. *Why:* this is what the single conversion actually gives out.

**Step 3. Notice the gap.** 174370 − 174369 = 1 centavo. Rounding three times does not give the same result as rounding once.

**Step 4. Post the gap where people can see it.** An **explicit rounding-residual account** is a platform account, one per currency, that receives only the whole minor units left over by rounding.

| Account | Currency | Amount | Why |
| --- | --- | --- | --- |
| Buyer wallet | USD | +3000 | We owe the buyer $30.00 less |
| FX position USD | USD | −3000 | Platform took in dollars |
| FX position PHP | PHP | +174370 | Platform gave out pesos |
| Seller A payable | PHP | −58123 | Owed to A |
| Seller B payable | PHP | −58123 | Owed to B |
| Seller C payable | PHP | −58123 | Owed to C |
| Rounding residual PHP | PHP | −1 | Platform keeps 1 centavo |

USD: 3000 − 3000 = 0. PHP: 174370 − 174369 − 1 = 0.

**Step 5. Limit what may count as rounding.** With $n$ parts rounded to nearest, the gap can be at most $(n+1)/2$ minor units, rounded down. Anything larger is a bug and must not be posted.

```python
def residual_amount(total, parts):
    amount = sum(parts) - total             # signed posting amount
    if abs(amount) > (len(parts) + 1) // 2:
        raise ValueError("too large to be rounding")
    return amount

assert residual_amount(174370, [58123, 58123, 58123]) == -1
```

The fraction smaller than a centavo (the .4 and the .2) is never posted. It can be recalculated at any time from the source amounts, the stored rate and the rounding mode.

> [!note] Design decision: allocate the remainder, or post a residual?  
> If the sellers are promised **shares of one converted total**, allocate the leftover centavo by your declared rule, as in the split unit. No residual line is needed. If each seller is promised **an individually converted amount**, post the residual. **Recommended default:** allocate when the business terms allow it, and never change a promised amount just to avoid a residual line.

#### Faded step

> [!question] Complete the PHP half  
> Same rate and rules, but each of the three items costs $20.00. The USD half is +6000 and −6000. Work out each seller line, the FX position PHP line, and the residual line with its sign. Who bears the difference?

> [!check]- Answer & Why  
> Each seller: 2000 × 58.1234 = 116246.8, rounds to **116247**. Total: 6000 × 58.1234 = 348740.4, rounds to **348740**.
>
| Account | Amount (PHP) |
| --- | --- |
| FX position PHP | +348740 |
| Three seller payables | −116247 each |
| Rounding residual PHP | **+1** |
>
> 348740 − 348741 + 1 = 0. The residual is a debit, so **the platform pays** the extra centavo. The sellers each round up, while the single total rounds down. A residual account must therefore accept both signs.

#### Misconception 1: "Store the amounts and convert at report time using today's rate"

Take the two wallet amounts from the first example and check them against whatever the rate is when the report runs:

| Report runs | Rate | ₱5,812.34 in USD | Apparent gap against $100.00 |
| --- | --- | --- | --- |
| Trade day | 58.1234 | $100.00 | none |
| Next day | 58.6000 | $99.19 | $0.81 |

Nothing happened to the money, yet the "books" changed. What was traded is a fixed historical fact, so it must use the stored rate.

Today's rate does have a legitimate use: **valuation**, a clearly labeled report of what holdings are worth now. At 58.60, the $100.00 the platform took in is worth ₱5,860.00 against the ₱5,812.34 it gave out, a ₱47.66 gain on paper. That report reads the entry and never rewrites it.

#### Misconception 2: "It balances if the converted values look equal"

Suppose your check converts pesos **back** to dollars, rounds to the cent and compares, even using the correct stored rate:

- ₱5,812.34 gives $100.00 and passes.
- ₱5,812.63, which is 29 centavos too much, gives $100.00 and **passes**.
- ₱5,812.05, which is 29 centavos too little, gives $100.00 and **passes**.

One US cent is worth about 58 centavos here, so 59 different peso amounts all look like $100.00. The check can miss created or destroyed money on every trade. Require zero in each currency, then recalculate **forward** from source to target with no tolerance.

#### Keep the rate out of floating point

In Python, `100 * 1.005` gives `100.49999999999999`, although the true value is 100.5. Under a round-half-up rule, that changes 101 into 100. Floating-point types are not safe for currency math, including rates. Build the rate from text, `Decimal("58.1234")`, and never from a float.

### Exit Check (Production & Transfer)

> [!question] Explain, then build  
> **A.** A teammate says: "My two-line USD and PHP entry is balanced, because the values are equal at the stored rate." Explain what goes wrong causally.
>
> **B.** A freelancer withdraws US$100.00 into Japanese yen (JPY, exponent 0). The platform keeps a US$1.00 fee in dollars and converts the rest at 150.25 JPY per 1 USD. You promise the freelancer a half-even result. The conversion provider drops fractions and confirms ¥14,874. Write every posting line and list what the entry must capture.
>
> **C.** The next day the rate is 152. Finance asks you to update the entry. What do you do?

> [!check]- Answer & Why  
> **A.** "Equal in value" depends on a calculation with rounding, so many different target amounts can pass it. It also leaves neither currency at zero, so no plain sum can show whether dollars or pesos were created or lost. Two halves give each currency its own exact test, and the stored rate gives a separate forward test.
>
> **B.** The amount converted is 9900 cents. 9900 × 150.25 × 10⁻² = 14874.75, so half-even promises ¥14,875.
>
| Account | Currency | Amount |
| --- | --- | --- |
| Freelancer wallet | USD | +10000 |
| Platform fee revenue | USD | −100 |
| FX position USD | USD | −9900 |
| FX position JPY | JPY | +14874 |
| Freelancer payable | JPY | −14875 |
| Rounding residual JPY | JPY | +1 |
>
> USD: 10000 − 100 − 9900 = 0. JPY: 14874 − 14875 + 1 = 0.
>
> *Why:* the fee never crossed currencies, so it stays entirely in the USD half. The yen has no smaller unit, so the exponent term divides by 100. The platform absorbs 1 yen to keep its promise, and the line shows it.
>
> Capture the rate `150.25`, its direction (JPY per 1 USD), your half-even rule, and the provider's confirmed amount of 14874. The fresh calculation must match the 14875 promised, and the provider's figure explains the residual.
>
> **C.** Leave the entry unchanged. It records a trade made at 150.25, and overwriting it would be a destructive update. If finance wants to know what the position is worth at 152, produce a separate valuation report.

### Retention Anchors

**Core primitives**

- **FX position account:** the platform's other side of a conversion, one per currency.
- **Captured rate:** exact decimal, direction and rounding mode, stored on the entry.
- **Rounding-residual account:** a visible, bounded home for leftover whole minor units.

**Causal edges**

- Currencies are different units → each needs its own zero sum → a conversion needs two halves in one entry.
- Rates change → converting at report time changes apparent history → store the rate used.
- Converting backward and rounding loses detail → wrong amounts pass → recalculate forward and compare exactly.
- Rounding parts and totals separately can differ → post the difference where it can be seen.

**Boundary conditions**

- The residual account is not for fees, rate differences or unexplained mismatches. Over the bound means stop.
- Different currency exponents require the $10^{e_{dst}-e_{src}}$ factor.
- A balanced entry can still be **recorded twice** after a duplicate delivery.
- Balanced entries do not stop a **double-spend**: two concurrent requests can both see the same $100.00 and both convert it.
