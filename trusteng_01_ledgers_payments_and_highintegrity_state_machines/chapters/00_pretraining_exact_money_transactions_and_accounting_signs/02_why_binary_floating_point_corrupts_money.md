## Why Binary Floating Point Corrupts Money

*Examples use Python 3. The same behaviour appears in any language using the same standard number format.*

### Advance Organizer

**Where you are.** This course builds toward a ledger (a permanent record of money movements) that cannot silently lose or duplicate value. Such a record is useless if its numbers are slightly wrong before they are even saved.

**What you already have.** In *Money as a Count of Minor Units*, you stored ₱12.50 as the integer `1250`, paired with the code `PHP`. The **currency exponent** says how many decimal places the minor unit uses: 2 for PHP, 0 for JPY, 3 for KWD.

**The problem this unit solves.** You know *what* to store. Now you will see *why* the tempting shortcut, storing `12.50` as a fractional number, fails, and how that failure turns into wrong decisions.

Three terms first:

- **Binary** is base 2, which uses only the digits 0 and 1. A **bit** is one of those digits.
- **Floating point** is a computer's format for fractional numbers. It keeps a limited number of significant digits, plus a scale saying where the point goes.
- A **double** is the common 64-bit floating-point format (IEEE 754 binary64). Python's `float` is a double.

> [!question] Entry Prediction  
> A citizen pays a ₱1.00 fee in ten 10-centavo coins. What do these two `print` lines show?
>
> 
>
```python
total = 0.0
for _ in range(10):
    total += 0.10
print(total == 1.00)
print(f"{total:.2f}")   # show with 2 decimal places
```
>
> Commit to both answers, and to a reason, before opening.

> [!check]- Answer & Why  
> It prints `False`, then `1.00`.
>
> The stored total is `0.9999999999999999`. The comparison uses that stored value, so the fee is "not equal to ₱1.00". The display rounds it, so a person reading the screen sees `1.00`. **The screen and the program's decision disagree.**

### Concrete-to-Abstract Model

#### The concrete case, one addition at a time

Printing `total` inside that loop gives:

| Coins paid | Floating-point total | Integer centavos |
| --- | --- | --- |
| 1 | `0.1` | 10 |
| 2 | `0.2` | 20 |
| 3 | `0.30000000000000004` | 30 |
| 7 | `0.7` | 70 |
| 8 | `0.7999999999999999` | 80 |
| 10 | `0.9999999999999999` | 100 |

The integer column is exact every time. The floating-point column wanders above and below the true value. Even the clean-looking `0.1` is not exactly one tenth: Python prints a short form of what it stored.

#### Why one tenth has no finite binary form

In decimal, the places after the point are worth 1/10, 1/100, 1/1000. In binary they are worth 1/2, 1/4, 1/8, 1/16.

To find the binary digits of 1/10, do long division: keep a remainder, **double** it, and ask whether 10 fits. If it fits, write 1 and subtract 10. If not, write 0.

| Step | Remainder before | Doubled | Digit | Remainder after |
| --- | --- | --- | --- | --- |
| 1 | 1 | 2 | 0 | 2 |
| 2 | 2 | 4 | 0 | 4 |
| 3 | 4 | 8 | 0 | 8 |
| 4 | 8 | 16 | 1 | 6 |
| 5 | 6 | 12 | 1 | **2** |

Remainder 2 has appeared before (after step 1). The same remainder always produces the same next digits, so steps 2 to 5 repeat forever:

$$
\tfrac{1}{10} = 0.0\,0011\,0011\,0011\ldots \text{ (binary)}
$$

**A shorter proof.** Any binary number that stops after $n$ places equals some whole number $k$ divided by $2^n$. Suppose $\frac{1}{10} = \frac{k}{2^n}$. Rearranging gives $2^n = 10k$. The right side is divisible by 5, but $2^n$ is built only from 2s. So no such $k$ exists.

This is **binary fraction approximation**: a double keeps 53 significant bits, rounds off the rest, and stores a nearby number instead. For `0.1`, the stored value is exactly:

```
0.1000000000000000055511151231257827021181583404541015625
```

Of the 100 centavo values from `.00` to `.99`, only four (`.00`, `.25`, `.50`, `.75`) can be stored exactly in binary.

#### How small errors pile up

There are two sources of error:

1. **On entry:** the value you typed is replaced by a nearby double.
2. **On each calculation:** the result is rounded again to fit 53 bits.

The second is **accumulating representation error**. Errors may partly cancel, but nothing guarantees it. Notice that `0.1` is stored slightly *high*, yet ten of them total slightly *low*, because the rounding after each addition also counts.

#### The structure

```mermaid
flowchart TD
    A["Amount arrives as text: 0.10 PHP"] --> B["Parse as double"]
    A --> C["Parse as decimal, scale by currency exponent"]
    B --> D["Nearby value, not exactly 0.10"]
    D --> E["Each sum is rounded again"]
    E --> F["Comparison or rounding can give the wrong answer"]
    C --> G["Integer 10 with code PHP"]
    G --> H["Integer sums stay exact"]
    H --> I["Comparison uses the true amount"]
```

#### The invariant

An **invariant** is a rule that must stay true at every point in a program:

> **Money never passes through binary floating point.** It enters as text or as an integer, is calculated in exact types, and always travels with its currency code.

Two **exact types** can do this in Python:

| Type | What is exact | Typical use |
| --- | --- | --- |
| `int` (count of minor units) | Adding, subtracting, multiplying by whole numbers, at any size | Storing and summing money |
| `Decimal` (base-10 number) | Decimal fractions such as `0.10`, within its precision (28 significant digits by default) | Reading amount text, applying rates |

Build a `Decimal` from **text**. `Decimal("0.1")` is one tenth. `Decimal(0.1)` faithfully copies the double's error, because the damage happened before `Decimal` saw it.

### Worked → Faded Practice + Misconception Repair

#### Worked example: three currencies, no floats

A *dictionary* below is a lookup from a name (the currency code) to a value.

```python
from decimal import Decimal

EXPONENT = {"PHP": 2, "JPY": 0, "KWD": 3}

def to_minor(text, currency):
    scaled = Decimal(text) * 10 ** EXPONENT[currency]   # 1
    if scaled != scaled.to_integral_value():            # 2
        raise ValueError(f"too many places: {text} {currency}")
    return int(scaled)                                  # 3

payments = [("0.10", "PHP")] * 10 + [("500", "JPY"), ("1.005", "KWD")]
totals = {}
for text, currency in payments:
    amount = to_minor(text, currency)
    totals[currency] = totals.get(currency, 0) + amount  # 4
print(totals)   # {'PHP': 100, 'JPY': 500, 'KWD': 1005}
```

1. **Scale in decimal, by the currency's own exponent.** A fixed `* 100` would be wrong for JPY and KWD.
2. **Refuse leftover fractions.** `0.105` PHP is not a whole number of centavos. Silently rounding it would change someone's money without a stated rule.
3. **Convert to `int` only after the check.** `int()` chops off any fraction, which is now known to be zero.
4. **Keep a separate total per currency.** Adding 500 yen to 100 centavos produces a number with no meaning.

#### Faded practice: a voucher limit

A voucher allows ₱0.30 in total. It is used three times, ₱0.10 each. That should be allowed.

> [!question] Fill the blanks, then predict all three outputs
>
> 
>
```python
used_float = 0.0
used_centavos = 0
for _ in range(3):
    used_float += 0.10
    used_centavos += ____                  # A
print(used_float > 0.30)                   # over limit?
print(used_centavos > ____)                # B: over limit?
pesos, cents = ____(used_centavos, 100)    # C: quotient and remainder
print(f"₱{pesos}.{cents:02d}")
```

> [!check]- Answer & Why  
> **A** is `10`, **B** is `30`, **C** is `divmod`. The outputs are `True`, `False`, `₱0.30`.
>
> The float total is `0.30000000000000004`, so the program reports a valid use as over the limit. Here the error goes *upward*, while the ten-coin case went *downward*. You cannot fix both by nudging in one direction. The integer comparison `30 > 30` is correctly false, and division with remainder formats it without creating a float. (This formatting is for non-negative amounts; handle a minus sign separately.)

#### Misconception repair 1: "Floats are fine if I round for display"

Display rounding changes what you **see**, not what the program **holds**. Comparisons and later sums use the held value.

Rounding can also expose a tiny error as a whole centavo. By hand, 2.675 rounds to 2.68 (under both round-half-up and round-half-even). Python's `round(2.675, 2)` gives `2.67`, because the stored double is slightly below the halfway point.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 180" width="100%" role="img" font-family="sans-serif" font-size="14" fill="currentColor">  
<title>Why a tiny error moves a whole centavo (svg_diagram)</title>  
<text x="320" y="22" text-anchor="middle" font-weight="bold">Why a tiny error moves a whole centavo (svg_diagram)</text>  
<line x1="60" y1="100" x2="580" y2="100" stroke="currentColor" stroke-width="2" />  
<line x1="80" y1="90" x2="80" y2="110" stroke="currentColor" stroke-width="2" />  
<line x1="320" y1="65" x2="320" y2="120" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
<line x1="560" y1="90" x2="560" y2="110" stroke="currentColor" stroke-width="2" />  
<text x="80" y="132" text-anchor="middle">2.67</text>  
<text x="320" y="138" text-anchor="middle">2.675 (halfway)</text>  
<text x="560" y="132" text-anchor="middle">2.68</text>  
<circle cx="292" cy="100" r="6" />  
<text x="292" y="55" text-anchor="end">stored double</text>  
<line x1="270" y1="62" x2="290" y2="90" stroke="currentColor" />  
<path d="M280 100 L100 100" stroke="currentColor" stroke-width="5" fill="none" />  
<path d="M95 100 L110 92 L110 108 Z" />  
<text x="180" y="165" text-anchor="middle">rounds down</text>  
<text x="320" y="165" text-anchor="middle">(gap not to scale)</text>  
</svg>

#### Misconception repair 2: "A double has so many digits that errors never reach a cent"

A double carries roughly 15 to 17 significant decimal digits. That still fails in three ways.

**One value is enough.** `int()` chops rather than rounds:

```python
print(int(0.29 * 100))    # 28, because the product is 28.999999999999996
print(int(19.99 * 100))   # 1998
```

**Many additions drift.** This loop runs 100 million times, so give it a little while:

```python
float_total = 0.0
centavo_total = 0
for _ in range(100_000_000):
    float_total += 0.10
    centavo_total += 10
print(f"{float_total:.2f}")   # 9999999.98    (2 centavos missing)
print(centavo_total)          # 1000000000    (exactly ₱10,000,000.00)
```

Use an explicit loop to see this. Since Python 3.12, the built-in `sum()` uses a more careful method for floats that can hide the drift. That improves the addition but does not make `0.10` exact.

**Large values get coarse.** Doubles are spaced farther apart as numbers grow. From $2^{46}$ (about 70 trillion) upward, neighbouring doubles are more than 0.01 apart, so not every centavo amount has its own value.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says: "Switch to a format with twice as many bits and `0.10` will be exact." Are they right? Explain using remainders or factors.

> [!check]- Answer & Why  
> No. In the long division, remainder 2 recurs, so the binary digits repeat forever. Equivalently, $2^n = 10k$ is impossible because of the factor 5. Any finite number of bits cuts off a repeating pattern. More bits make the error **smaller**, never **zero**, and a small error can still sit on the wrong side of a comparison or rounding boundary.

> [!question] 2. Apply it to a new case  
> A payment provider sends your server a **webhook** (an automatic message reporting that something happened). Your stored expected amount is `435` centavos.
>
> 
>
```python
import json
payload = json.loads('{"amount": 4.35, "currency": "PHP"}')
amount_minor = int(payload["amount"] * 100)
```
>
> (a) What is `amount_minor`? (b) Find two design faults. (c) Repair the code.

> [!check]- Answer & Why  
> **(a)** `434`. `json.loads` turns `4.35` into a double by default, the product is `434.99999999999994`, and `int()` chops it. A correct payment now looks one centavo short.
>
> **(b)** First, the amount passes through binary floating point. Second, `100` is hard-coded, so a KWD amount would be 10 times too small and a JPY amount 100 times too large.
>
> **(c)** Reusing `to_minor` from the worked example:
>
> 
>
```python
from decimal import Decimal
raw = '{"amount": 4.35, "currency": "PHP"}'
payload = json.loads(raw, parse_float=Decimal)   # no double is created
amount_minor = to_minor(payload["amount"], payload["currency"])   # 435
```
>
> Replacing `int` with `round` would give 435 here, but it keeps the float, depends on every code path remembering to round, and can silently alter an amount with too many places.
>
> Also check the provider's documentation: some send amounts **already in minor units**, and scaling those again would be a serious error.

### Retention Anchors

**Core primitives**

- **Binary fraction approximation:** most decimal fractions, including 0.1, are stored as nearby values.
- **Accumulating representation error:** each calculation may round again, and the errors can build up.
- **Exact integer and decimal types:** `int` minor units for storing and summing; `Decimal` built from text for parsing and rates.

**Causal edges**

- Factor 5 in the denominator → repeating binary digits → rounded storage.
- Rounded storage + comparison, chopping, or rounding → a possible whole-centavo error or wrong decision.
- Exact parsing + currency exponent → integer minor units → exact totals.

**Boundary conditions**

- Display rounding does not repair a stored value.
- Exact types do not choose a rounding rule. ₱100.00 split three ways is `10000 // 3 = 3333` centavos each, **remainder 1**. Your program must say who gets that centavo.
- `Decimal` is not exact for everything: 1/3 must still be rounded.
- Check the boundaries of your program: a JSON reader, library, or other language may turn exact text into a double before your code sees it.
