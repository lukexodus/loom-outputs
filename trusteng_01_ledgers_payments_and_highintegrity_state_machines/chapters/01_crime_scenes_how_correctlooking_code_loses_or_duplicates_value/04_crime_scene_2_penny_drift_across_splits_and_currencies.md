## Crime Scene 2: Penny Drift across Splits and Currencies

### Advance Organizer

**Goal.** Count exactly how many minor units a calculation creates or destroys, then write a split that does neither.

**Prerequisite refresher.**

- **ch00.it02:** binary floating point only approximates most decimal fractions, so money is held in exact types.
- **ch01.it01:** in the running case, one buyer payment for a marketplace order is shared among several parties.

**When this applies.** Use this procedure whenever one amount is divided into parts, or multiplied by something that can produce a fraction: a percentage, an exchange rate, or a charge spread over days.

**Terms used here**

| Term | Meaning |
| --- | --- |
| Rounding rule | The instruction that turns a fraction of a minor unit into a whole number |
| Floor | Drop the fraction (for amounts of zero or more) |
| Half-up | Go to the nearest whole; an exact half goes up |
| Half-even | Go to the nearest whole; an exact half goes to the even neighbor |
| Drift | What you got minus what you should have. Positive means units were **created**; negative means **destroyed** |

All figures and exchange rates in this unit are illustrative.

> [!question] Entry Prediction  
> An order totals ₱1,250.10, stored as the integer `125010` centavos. Code gives the seller 70%, the platform 15% and the courier 15%, rounding each share half-up. No floating point is used. What do the three stored parts add up to?

> [!check]- Answer & Why  
> **125,011 centavos.** One centavo has been created.
>
> The exact shares are 87,507, 18,751.5 and 18,751.5. Both halves round up, and neither calculation knows what the other did. Integers stored the results exactly, but the results themselves do not add up to the order.

### Conceptual Why + Worked Example

#### Why separate rounding drifts

Let $T$ be the total and $s_i$ each exact share, so $\sum s_i = T$. A stored part $p_i$ must be a whole number, so it carries a rounding error $e_i = p_i - s_i$. Therefore:

$$
\sum p_i = T + \sum e_i
$$

The drift is $\sum e_i$. A rounding rule limits the size of each $e_i$, but nothing in it forces the errors to cancel. This is **independent-rounding drift**: each part is rounded without regard to the others.

| Error source | Cause | Removed by integer minor units? |
| --- | --- | --- |
| Representation error (ch00.it02) | A binary fraction approximates a decimal value | Yes |
| Rounding drift (this unit) | A fraction is forced into a whole unit, separately for each part | **No** |

This refutes **"switching to integers removes every rounding problem."** Integers make storage and addition exact. Division still discards information.

#### Step 1: Measure the drift

```ts
// BigInt: exact whole numbers, written with an "n" suffix.
// Dividing two BigInts discards the fraction.
type Part = { name: string; percent: bigint };

const parts: Part[] = [
  { name: "seller", percent: 70n },
  { name: "platform", percent: 15n },
  { name: "courier", percent: 15n },
];

type Rounder = (total: bigint, percent: bigint) => bigint;

// Correct for amounts of zero or more
const floor: Rounder = (total, percent) => (total * percent) / 100n;
const halfUp: Rounder = (total, percent) => (total * percent + 50n) / 100n;

const drift = (total: bigint, round: Rounder) =>
  parts.reduce((sum, p) => sum + round(total, p.percent), 0n) - total;
```

For `total = 125010n`:

| Rule | Seller | Platform | Courier | Sum | Drift |
| --- | --- | --- | --- | --- | --- |
| Floor | 87,507 | 18,751 | 18,751 | 125,009 | **−1** |
| Half-up | 87,507 | 18,752 | 18,752 | 125,011 | **+1** |
| Half-even | 87,507 | 18,752 | 18,752 | 125,011 | **+1** |

Changing the rounding rule changes which wrong answer you get.

**Records versus real money.** The payment provider collected 125,010 centavos whatever your code computed. At +1, your records promise a centavo that does not exist. At −1, you hold a centavo that your records assign to nobody.

#### Step 2: Refute "it cancels out over time"

The direction of the error comes from the rule and the amounts, not from a coin toss.

- **Repeated price.** 10,000 orders of ₱1,250.10 under half-up create 10,000 centavos (₱100.00). Under floor they destroy ₱100.00.
- **Varied prices.** Run 20 consecutive totals:

```ts
let floorNet = 0n;
let halfUpNet = 0n;
for (let t = 125000n; t < 125020n; t++) {
  floorNet += drift(t, floor);
  halfUpNet += drift(t, halfUp);
}
// floorNet  === -28n
// halfUpNet ===   2n
```

Floor can never produce a positive error, so it has nothing to cancel against. Half-up produces errors in both directions here, but they still net to +2. Even a net of zero would not repair any individual order.

#### Step 3: Allocate instead of rounding independently

The **unallocated remainder** is the number of whole units left over after every part has been floored:

$$
\text{leftover} = T - \sum \lfloor s_i \rfloor
$$

With three parts whose percentages total 100, each floor discards less than 1 unit. The leftover is therefore a whole number below 3: it is 0, 1 or 2. The procedure is:

1. Floor every share.
2. Subtract the sum of the floors from the total.
3. Hand out the leftover, one unit at a time, by a written rule.

The rule used here is **largest remainder**: the parts that lost the biggest fractions receive a unit first, and ties follow the listed order.

```ts
function allocate(total: bigint, parts: Part[]): bigint[] {
  // Guards: the reasoning above depends on both
  if (total < 0n) throw new Error("allocate non-negative amounts only");
  if (parts.some(p => p.percent < 0n) ||
      parts.reduce((s, p) => s + p.percent, 0n) !== 100n) {
    throw new Error("percentages must be non-negative and total 100");
  }

  // Floor each share and remember what was dropped (in hundredths)
  const rows = parts.map((p, i) => ({
    i,
    units: (total * p.percent) / 100n,
    lost: (total * p.percent) % 100n,
  }));

  // Count the whole units that no part holds yet
  let leftover = total - rows.reduce((s, r) => s + r.units, 0n);

  // Largest dropped fraction first; list position settles ties
  const order = [...rows].sort((a, b) =>
    a.lost === b.lost ? a.i - b.i : a.lost > b.lost ? -1 : 1);

  for (const r of order) {
    if (leftover === 0n) break;
    r.units += 1n;   // same object as in rows
    leftover -= 1n;
  }
  return rows.map(r => r.units);
}
```

Trace for 125,010: the floors are 87,507 / 18,751 / 18,751 and the dropped hundredths are 0 / 50 / 50. The leftover is 1. Platform and courier tie, and platform is listed first. The result is **87,507 / 18,752 / 18,751 = 125,010**.

```mermaid
flowchart TD
  T["Order total: 125,010"] --> A["Round each share half-up"]
  T --> B["Floor each share"]
  A --> A1["87,507 + 18,752 + 18,752"]
  A1 --> A2["125,011: one centavo created"]
  B --> B1["87,507 + 18,751 + 18,751 = 125,009"]
  B1 --> B2["Leftover: 1"]
  B2 --> B3["Written rule gives it to platform"]
  B3 --> B4["125,010: drift is zero"]
```

The guarantee comes from step 2. The leftover is computed **from the total**, so the parts are forced back to it.

#### Step 4: Currency conversion rounding

**Currency conversion rounding** happens when a converted amount must land on a whole minor unit of the destination currency. Take 1 USD = ₱58.00, so 1 US cent is worth 58 centavos. Use half-up, with the same rate in both directions.

```ts
const toUsCents = (centavos: bigint) => (centavos + 29n) / 58n; // rounds
const toCentavos = (usCents: bigint) => usCents * 58n;          // exact
```

| Start (centavos) | Exact US cents | Stored US cents | Returned (centavos) | Drift |
| --- | --- | --- | --- | --- |
| 100,000 | 1,724.14 | 1,724 | 99,992 | **−8** |
| 100,030 | 1,724.66 | 1,725 | 100,050 | **+20** |

```mermaid
flowchart LR
  P["100,000 centavos"] -->|"divide by 58, round"| U["1,724 US cents"]
  U -->|"multiply by 58"| R["99,992 centavos"]
  R --> G["8 centavos missing"]
```

One rounding step in the coarser unit is worth many units of the finer one. Every starting amount from 99,963 to 100,020 centavos becomes the same 1,724 cents, so converting back cannot recover which one you had.

The procedure for conversions is:

1. Store the original amount and currency, the rate, the rounding rule and the converted amount.
2. Reverse a transaction from the **stored original**, never by converting back.
3. If value really is converted back at the rounded figure, record the difference as an explicit amount with a named owner.

### Faded Example

Split ¥1,005 as 50% seller, 30% platform, 20% courier. The yen has currency exponent 0, so one minor unit is ¥1. Ties follow the listed order. Then convert ₱500.00 to yen and back at ¥1 = 38 centavos, half-up.

| Step | Seller | Platform | Courier |
| --- | --- | --- | --- |
| Floor | 502 | 301 | 201 |
| Dropped hundredths | ___ | ___ | ___ |
| Final allocation | ___ | ___ | ___ |

```ts
const leftover = 1005n - ______;
const yen = (50000n + ____) / ____;
const returned = yen * 38n;
```

> [!question] Fill the blanks  
> Complete the table and code. Then state the drift of the split under independent half-up rounding, and the drift of the currency round trip.

> [!check]- Answer & Why
>
| Step | Seller | Platform | Courier |
| --- | --- | --- | --- |
| Dropped hundredths | 50 | 50 | 0 |
| Final allocation | 503 | 301 | 201 |
>
> - `leftover = 1005n - 1004n`, which is 1. Seller and platform tie at 50, and seller is listed first.
> - Independent half-up gives 503 + 302 + 201 = 1,006, so **¥1 is created**.
> - `yen = (50000n + 19n) / 38n`, which is 1,316. Adding half the divisor before dividing produces half-up.
> - `returned` is 50,008 centavos, so **8 centavos are created**.
>
> The split can be forced back to its total because the total is known. A converted amount alone does not contain the original.

### Boundary Conditions & Failure Modes

#### Arithmetic traps

- **Dividing too early.** `(total / 100n) * 70n` gives 87,500 instead of 87,507, destroying 7 centavos before any rule applies. Multiply first and divide last.
- **Negative amounts.** BigInt division cuts toward zero, which is not floor for negative values. Allocate the non-negative amount, then apply the debit or credit sign to each part.
- **Floats re-entering.** A floating-point percentage or rate brings representation error back, even if the result is later stored as an integer. No currency calculation is made safe by a final rounding of a float. Hold a rate such as 58.1234 as `581234n / 10000n` or in an exact decimal type.

#### Limits of the guarantee

- **Partial refunds.** Refund ₱1,250.10 in two halves of 62,505. Allocating each half gives 43,753 / 9,376 / 9,376 both times. The two add up to 87,506 / 18,752 / 18,752. The total is right, but the seller is 1 centavo short and the courier 1 over compared with the original split.
  - **Fix:** this refund's parts = `allocate(refunded so far including this one)` minus the parts already refunded.
  - Under largest remainder, some percentage mixes can give a party *less* from a larger total. Reject or specially handle a negative part.
- **Tie bias.** A fixed tie order favors the same party every time. The total is conserved, but who benefits is a business decision that belongs in writing.
- **Tiny totals.** One centavo among three parties leaves two with zero. Decide whether that is acceptable.
- **Fixed fees.** Subtract a fixed fee first, then allocate what remains by percentage.
- **External conversion.** When a payment provider performs the conversion, record the amount it reports. Your own recalculation may use a different rate or rounding rule.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> An order of USD 88.86 (`8886` cents) is split 60% seller, 25% platform, 15% courier.
>
> 1. Find the drift under floor and under half-up.
> 2. Allocate by largest remainder.
> 3. Over 5,000 identical orders, how much does each independent rule create or destroy?
> 4. Convert ₱250.00 to US cents and back at 1 US cent = 57 centavos, half-up. Find the drift, and the largest drift this rate and rule can produce in either direction.

> [!check]- Answer & Why  
> Exact shares: 5,331.6 / 2,221.5 / 1,332.9.
>
> 1. Floor: 5,331 + 2,221 + 1,332 = 8,884, so **−2**. Half-up: 5,332 + 2,222 + 1,333 = 8,887, so **+1**.
> 2. The leftover is 2 and the dropped hundredths are 60 / 50 / 90. Courier and seller receive one each: **5,332 / 2,221 / 1,333 = 8,886**.
> 3. Floor destroys 10,000 cents (USD 100). Half-up creates 5,000 cents (USD 50). The same input repeats the same error.
> 4. 25,000 / 57 = 438.6, which rounds to 439 cents. That returns 25,023 centavos, so **+23**. The largest drift is **28 centavos** either way, because rounding to the nearest cent moves at most just under half of 57.

> [!question] Transfer: spreading a subscription over days  
> A ₱999.00 subscription (`99900` centavos) entitles a customer to 31 days of service. Revenue is recorded per day.
>
> 1. A job records `halfUp(99900 / 31)` each day. What is the drift after 31 days?
> 2. Design daily amounts with zero drift.
> 3. The customer cancels after day 10. A colleague calculates the refund as `halfUp(99900 × 21 / 31)`, while days 1–10 used your daily amounts. Is value conserved?

> [!check]- Answer & Why
>
> 1. 99,900 / 31 = 3,222.58, which rounds to 3,223. Multiplied by 31 this is 99,913, so **13 centavos are created**.
> 2. Floor is 3,222, and 31 × 3,222 = 99,882. The leftover is 18. Give days 1–18 **3,223** and days 19–31 **3,222**. All fractions tie, so date order is the written rule.
> 3. **No.** Days 1–10 total 32,230. The colleague's refund is 67,674, and together they make 99,904: **4 centavos created**. The correct refund is the sum of the unused daily amounts, 99,900 − 32,230 = **67,670**.
>
> The structure matches the order split: 31 parts instead of 3. Two related figures calculated by independent formulas need not add back to the whole.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| `× percent`, `÷ n`, proration | Floor, count the leftover, assign it by a written rule |
| Exchange rate | Store both amounts, the rate and the rounding rule |
| Refund or reversal | Start from stored amounts, not a fresh formula |

**Invariant:** `sum(parts) === total`, exactly, with no tolerance. Check it in code before saving the parts.

**Error traps**

- "We use integers, so rounding is solved."
- "It is only one centavo and it averages out."
- "Half-even will make the parts add up."
- "Converting back returns the original."
