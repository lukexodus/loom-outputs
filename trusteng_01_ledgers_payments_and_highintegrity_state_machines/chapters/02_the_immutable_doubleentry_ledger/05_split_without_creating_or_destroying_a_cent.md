## Split without Creating or Destroying a Cent

### Advance Organizer

**Goal.** You will derive whole-number formulas for a percentage fee and an n-way split, and implement them so that the parts always add up to the total.

**What you already have:**

- **Penny drift (ch01.it04):** shares that are rounded separately can add up to more or less than the original amount.
- **Posting a multi-party sale (ch02.it04):** a sale becomes one journal entry whose posting lines (debits positive, credits negative) sum to zero in each currency.
- **Minor units (ch00.it01):** money is a whole-number count of the smallest unit, so $100.05 is stored as `10005` cents.

**When this procedure applies:** whenever one amount must become several, such as a platform fee and a seller's share, a bill shared among people, or a pool of credits shared among projects.

**One new word.** Fee rates are often written in **basis points** (bps). One basis point is one hundredth of a percent, or $1/10{,}000$. So 10% is `1000` bps and 2.9% is `290` bps. This lets a rate be a whole number too.

> [!question] Entry Prediction  
> A $10.05 sale (`1005` cents) is divided into a 10% platform fee and a 90% seller share. A developer rounds each one separately:
>
> 
>
```python
fee    = round(1005 * 0.10)   # wrong on purpose
seller = round(1005 * 0.90)   # wrong on purpose
```
>
> What is `fee + seller` in Python? Would the same logic in JavaScript, using `Math.round`, give the same answer?

> [!check]- Answer & Why  
> **Python gives 100 + 904 = 1004. One cent is destroyed.**  
> **JavaScript gives 101 + 905 = 1006. One cent is created.**
>
> The exact shares are 100.5 and 904.5 cents, so both sit exactly halfway between two whole numbers. Python's `round` sends a halfway value to the nearest *even* number. JavaScript's `Math.round` sends it *upward*. Neither language knows that the two results must add to 1005, because each call sees only one number.

### Conceptual Why + Worked Example

#### Why independent rounding cannot work

Rounding changes a number. If you round each share alone, you make several unrelated changes, and nothing forces them to cancel out.

| Split | Exact share | Rounding rule | Parts | Sum | Result |
| --- | --- | --- | --- | --- | --- |
| 100 cents, 3 ways | 33.33… | to nearest | 33, 33, 33 | 99 | 1 destroyed |
| 5 cents, 2 ways | 2.5 | halves go up | 3, 3 | 6 | 1 created |
| 5 cents, 2 ways | 2.5 | halves go to even | 2, 2 | 4 | 1 destroyed |

Changing the rounding rule moves the problem around but does not remove it. In a ledger, these parts become posting lines, so the entry no longer sums to zero. An invariant query would *detect* that afterward. We want to *prevent* it.

#### Idea 1: Declared rounding mode

A **rounding mode** is the rule for turning a fraction of a minor unit into a whole number. A **declared** rounding mode is one that you name in the specification and write visibly in the code.

| Exact value | Floor (down) | Ceiling (up) | Half-up | Half-even |
| --- | --- | --- | --- | --- |
| 100.4 | 100 | 101 | 100 | 100 |
| 100.5 | 100 | 101 | 101 | 100 |
| 101.5 | 101 | 102 | 102 | 102 |

This table covers amounts of zero or more. The choice decides **who gets the fraction**, so it belongs to the contract or the rules your business must follow. A language default is not that decision:

| Function | What it does with an exact half |
| --- | --- |
| Python 3 `round` | Goes to the even neighbor |
| JavaScript `Math.round` | Goes toward positive infinity |
| PostgreSQL `round` on `numeric` | Goes away from zero |

For a total $T$ and a rate of $b$ basis points, the exact fee is $T \times b / 10000$. In the following formulas, $\lfloor \cdot \rfloor$ means "round down", which is what `//` does in Python for non-negative integers.

$$
\text{floor: } \left\lfloor \frac{Tb}{10000} \right\rfloor \qquad \text{half-up: } \left\lfloor \frac{Tb + 5000}{10000} \right\rfloor \qquad \text{ceiling: } \left\lfloor \frac{Tb + 9999}{10000} \right\rfloor
$$

Adding 5000 is adding one half before rounding down. No binary fraction ever appears, so no representation error can creep in. A float such as `0.10` is only an approximation, and it has no place in money arithmetic.

#### Idea 2: Conservation by construction

**Conservation** means the parts add up to the original. **By construction** means the way you calculate the parts makes this true for every valid input.

For two parts, round **one** and get the other by subtraction:

$$
\text{net} = T - \text{fee}
$$

Then $\text{fee} + \text{net} = T$, whichever rounding mode produced the fee.

#### Idea 3: Remainder allocation

To split an amount $N$ among $n$ people, use division with a remainder:

$$
N = nq + r, \qquad 0 \le r < n
$$

Everyone gets $q$. That leaves $r$ units, called the **remainder**. **Remainder allocation** hands them out, one each, in a stated order. The sum is:

$$
r(q+1) + (n-r)q = nq + r = N
$$

No unit is left over and none is invented. No two shares differ by more than one unit.

#### Worked example: one sale, one fee, three sellers

**Situation.** A buyer pays $100.05 for a bundle from three sellers. The platform keeps 10%, rounded half-up. The sellers share the rest equally, and extra cents go in ascending seller ID order.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Use integers | $T = 10005$, $b = 1000$ | Keeps every value exact |
| 2. Compute the fee | $(10005 \times 1000 + 5000)$ `//` $10000 = 1001$ | Applies the declared half-up mode to 1000.5 |
| 3. Subtract | $10005 - 1001 = 9004$ | Fee and net must conserve the total |
| 4. Divide | $9004 = 3 \times 3001 + 1$ | Finds the base share and the leftover |
| 5. Allocate | A: 3002, B: 3001, C: 3001 | A is first by ID, so A gets the 1 extra cent |
| 6. Check | $1001 + 3002 + 3001 + 3001 = 10005$ | Guards against a coding mistake |

```mermaid
flowchart TD
    T["Total: 10005 cents"] --> F["Fee, rounded half-up: 1001"]
    T --> N["Net = total - fee: 9004"]
    F --> N
    N --> D["Divide by 3: q = 3001, r = 1"]
    D --> A["Seller A: 3002"]
    D --> B["Seller B: 3001"]
    D --> C["Seller C: 3001"]
    F --> S{"Parts sum to 10005?"}
    A --> S
    B --> S
    C --> S
```

The journal entry follows directly:

| Account | Signed amount (USD cents) |
| --- | --- |
| Provider receivable | +10005 |
| Seller A payable | −3002 |
| Seller B payable | −3001 |
| Seller C payable | −3001 |
| Platform fee revenue | −1001 |
| **Sum** | **0** |

#### The implementation

```python
def fee_half_up(total: int, bps: int) -> int:
    return (total * bps + 5_000) // 10_000        # declared mode: half-up

def split_equal(amount: int, ids) -> dict:
    ids = sorted(ids)                             # stated, stable order
    if amount < 0 or not ids or len(set(ids)) != len(ids):
        raise ValueError("bad split input")       # repeated IDs would lose money
    q, r = divmod(amount, len(ids))
    return {pid: q + (1 if i < r else 0) for i, pid in enumerate(ids)}

def split_sale(total: int, fee_bps: int, seller_ids) -> dict:
    if type(total) is not int or type(fee_bps) is not int:
        raise ValueError("integers only")
    if total < 0 or not 0 <= fee_bps <= 10_000:
        raise ValueError("out of range")
    fee = fee_half_up(total, fee_bps)
    shares = split_equal(total - fee, seller_ids) # conservation by subtraction
    assert fee + sum(shares.values()) == total    # a guard, not the mechanism
    return {"fee": fee, "sellers": shares}
```

**Why sorting matters.** A payment provider may deliver the same webhook twice. A split is **deterministic** if the same inputs always give the same outputs. Sorting by ID ensures that a retry gives the same seller the same extra cent, even if the IDs arrive in a different order. This does **not** stop the sale from being recorded twice, which needs a separate protection.

You can test the split across many inputs instead of trusting a few examples:

```python
for total in range(2001):
    for n in range(1, 8):
        parts = split_equal(total, range(n)).values()
        assert sum(parts) == total
        assert max(parts) - min(parts) <= 1
```

#### Unequal shares

Suppose shares follow **weights**, such as 50 : 30 : 20. Let $W$ be the sum of the weights.

1. For each person, compute `T * w // W` (the base share) and `T * w % W` (that person's own remainder, where `%` gives what is left after division).
2. Count the leftover: $T$ minus the sum of the base shares.
3. Give one unit each to the people with the **largest remainders**, breaking ties by ID.

For 101 cents:

| Person | Weight | Base share | Remainder | Final share |
| --- | --- | --- | --- | --- |
| X | 50 | 50 | 50 | **51** |
| Y | 30 | 30 | 30 | 30 |
| Z | 20 | 20 | 20 | 20 |

The leftover is always smaller than the number of people, because each person's rounding down loses less than one unit.

### Faded Example

> [!question] Fill the blanks  
> A delivery costs $25.99. The platform fee is 7.5%, using **floor** rounding. Four couriers share the rest equally, with extra cents going in ascending ID order.
>
> 
>
```python
total, bps, ids = 2599, 750, ["d", "b", "a", "c"]

fee    = ______                 # declared mode: floor
net    = ______
q, r   = ______
shares = {pid: q + (______)
          for i, pid in enumerate(______)}
```
>
> Before running it, work out `fee`, each courier's share, and the signed journal lines.

> [!check]- Answer & Why
>
> 
>
```python
fee    = (total * bps) // 10_000          # 194
net    = total - fee                      # 2405
q, r   = divmod(net, len(ids))            # (601, 1)
shares = {pid: q + (1 if i < r else 0)
          for i, pid in enumerate(sorted(ids))}
```
>
> Shares are **a: 602, b: 601, c: 601, d: 601**.
>
| Account | Signed amount |
| --- | --- |
| Provider receivable | +2599 |
| Courier a payable | −602 |
| Courier b payable | −601 |
| Courier c payable | −601 |
| Courier d payable | −601 |
| Platform fee revenue | −194 |
>
> **Why:** the exact fee is 194.925. Floor gives 194, while half-up would give 195, so the declared mode changes who gets that cent. Courier `a` receives the extra unit even though `d` appears first in the input, because the order is defined by sorting.

### Boundary Conditions & Failure Modes

#### Inputs outside the procedure

| Case | What goes wrong | Response |
| --- | --- | --- |
| Negative totals | Python gives `-7 // 2 = -4`, but Java gives `-7 / 2 = -3` | Reject negatives here, and define a separate rule before handling them |
| Very large amounts | `total * bps` can exceed the exact or safe range of the number type | In JavaScript use `BigInt`; in fixed-size integer languages check for overflow |
| Rate converted from a float | `int(0.29 * 100)` gives `28`, not `29` | Store and load rates as integers |
| Fewer units than people | Some shares are zero | Decide whether zero lines are omitted from the entry |
| Flat fee larger than the sale | Net becomes negative | Reject the sale, or apply a declared cap |
| Mixed currencies | Cents and yen are added as if they were the same unit | Run one split per currency |

#### Results that add up but are still wrong

**"The last person gets whatever is left" can fail badly.** Split 5 units among 10 people. Each exact share is 0.5. If the first nine are rounded half-up to 1, the last gets $5 - 9 = -4$. The sum is correct, but the result is nonsense. Subtraction is suitable for the two-part fee calculation with a rate from 0% to 100%. For many shares, round down and allocate the remainder.

**Where you round changes the answer.** Take a 10% half-up fee on three items costing 105 cents each:

- Rounding per item gives $11 + 11 + 11 = 33$.
- Rounding once on the 315-cent order gives $32$.

Both can conserve money. Declare which level you use, because a partner using the other one will report a different fee.

**A fixed order can favor the same person.** If seller A is always first, A receives the extra cent whenever A takes part and there is one. If that is unacceptable, use a fairer rule that is still deterministic, such as rotating the starting position based on a fixed sale number.

**A correct sum does not prove a correct fee.** A fee of zero would also conserve the total. Test the fee against its declared rule as well as testing the sum.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A ticket sells for $87.53. The platform fee is **2.9% rounded half-up, plus a flat 30 cents**. Six performers share the rest equally, with extra cents in ascending ID order (P1 to P6).
>
> 1. Compute the fee and all six shares.
> 2. Write the journal entry and check its sum.
> 3. What should your code do with a 20-cent ticket?

> [!check]- Answer & Why  
> **1.** Percentage part: `(8753 * 290 + 5000) // 10000 = 254`. Total fee: $254 + 30 = 284$. The flat part is already a whole number, so it needs no rounding.
>
> Net: $8753 - 284 = 8469$. Then $8469 = 6 \times 1411 + 3$.
>
> P1, P2 and P3 get **1412**. P4, P5 and P6 get **1411**.
>
> **2.** Provider receivable +8753; P1–P3 payable −1412 each; P4–P6 payable −1411 each; platform fee revenue −284.
>
> $8753 - 4236 - 4233 - 284 = 0$.
>
> **3.** The fee would be $1 + 30 = 31$ cents, which exceeds the 20-cent total. Reject it unless the business has declared a cap. Posting a negative seller share would silently turn a payment to the seller into a charge. Note that `split_sale` as written has no flat fee, so your new version needs this check.

> [!question] Transfer: entitlements instead of money  
> A subscription grants **10,000 API credits** (units of permitted use) each month. Projects A, B and C share them with weights **1 : 4 : 4**. Credits cannot be fractional.
>
> 1. How many credits does each project get?
> 2. The grant is triggered by a webhook. On a retry, your program reads the projects in the order C, A, B. What must be true for the shares to stay the same?

> [!check]- Answer & Why  
> **1.** $W = 9$.
>
| Project | Base | Remainder | Final |
| --- | --- | --- | --- |
| A | 1111 | 1 | **1111** |
| B | 4444 | 4 | **4445** |
| C | 4444 | 4 | **4444** |
>
> The base shares total 9999, leaving one credit. B and C tie for the largest remainder, so ascending ID order gives it to B. The final sum is 10,000.
>
> **2.** Ties must be broken by a stable property such as project ID, never by arrival order. The total and weights used for this grant must also be the same on the retry. If someone changes the weights between deliveries, the same formula can give a different result. Separately, the grant must still be protected from being recorded twice.

### Retention Anchors

**Decision triggers**

- "This amount becomes several amounts" means you need a split procedure.
- "Percentage" means you need an integer rate and a declared rounding mode.
- "Equally" or "in proportion" means you need remainder allocation.

**Invariants** (statements that must always be true)

- The parts sum exactly to the total, in one currency or unit type.
- No share is negative for a valid non-negative split.
- The same inputs and rules give the same shares.

**Procedure:** integers → declare the mode and level of rounding → compute the fee → subtract → divide → allocate the remainder in a stated order → check.

**Error traps**

| Tempting thought | Correction |
| --- | --- |
| "Rounded shares will add back up." | Separate rounding can create or destroy units. |
| "The default `round` is fine." | Defaults differ and are not your money policy. |
| "The sum matches, so it is correct." | Also check each share and the fee rule. |
| "A float is close enough." | Use integers or exact decimal types for money. |

**Next:** every split here stayed within one currency. The next unit covers how to cross currencies without mixing them.
