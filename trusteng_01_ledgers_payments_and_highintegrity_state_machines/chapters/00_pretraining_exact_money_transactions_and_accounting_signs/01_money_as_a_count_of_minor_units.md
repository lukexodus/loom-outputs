## Money as a Count of Minor Units

### Advance Organizer

This course builds systems that move money between several parties, often through a **payment provider** (an outside company that moves the money for you). Later units handle messages that arrive twice, two requests spending the same funds, and records that disagree. All of that work rests on a more basic question: **what exactly is one amount of money inside a program?**

If the answer is wrong, a system can record a payment perfectly and still move the wrong value.

This unit gives you three ideas:

1. Store money as a whole number of the smallest unit.
2. Use each currency's own number of decimal places.
3. Never separate the number from its currency.

The one tool you need from arithmetic is division with a remainder: $1250 \div 100$ is 12 with remainder 50, because $1250 = 12 \times 100 + 50$.

> [!question] Entry Prediction  
> A marketplace program has one rule for every currency: *number to send = displayed amount × 100*. The payment provider reads each number as a count of that currency's smallest unit.
>
> - 1 US dollar (USD) is 100 cents.
> - 1 Kuwaiti dinar (KWD) is 1000 fils.
> - The Japanese yen (JPY) has no smaller unit in use here.
>
> Three customers should pay USD 50.00, KWD 5.000 and JPY 5000. What does the provider charge each one? Write down three answers before opening.

> [!check]- Answer & Why
>
| Intended | Program sends | Provider reads | Result |
| --- | --- | --- | --- |
| USD 50.00 | 5000 | 5000 cents = USD 50.00 | Correct |
| KWD 5.000 | 500 | 500 fils = KWD 0.500 | One tenth of the price |
| JPY 5000 | 500000 | JPY 500000 | 100 times the price |
>
> **Why:** the program chose the multiplier and the provider chose it differently. A team that tests only with US dollars sees every test pass, so the fault stays hidden until another currency appears.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: count the smallest pieces

Picture a cashier who writes down money only as a count of the smallest piece.

- A US drawer holding twelve and a half dollars is recorded as **1250 cents**.
- A Kuwaiti drawer holding twelve and a half dinars is recorded as **12500 fils**.
- A Japanese drawer holding 1250 yen is recorded as **1250 yen**.

Every record is a whole number, or **integer**. That smallest recorded piece is the **minor unit**. The familiar larger unit (dollar, dinar, yen) is the **major unit**. Storing the count of minor units is called storing a **minor unit integer**.

#### Representational: how far the decimal point moves

The number of decimal places between the major and minor unit is the **currency exponent**, written $e$. The international list of three-letter currency codes, ISO 4217, records it. The dollar's value is 2 and the yen's is 0, while the Kuwaiti dinar's is 3. [simple.wikipedia.com](https://simple.wikipedia.com/wiki/ISO_4217)[moneyconvert](https://moneyconvert.net/currency-codes/)

| Code | $e$ | Minor units in 1 major unit ($10^e$) | Displayed | Stored |
| --- | --- | --- | --- | --- |
| JPY | 0 | 1 | JPY 1250 | 1250 |
| USD | 2 | 100 | USD 12.50 | 1250 |
| KWD | 3 | 1000 | KWD 1.250 | 1250 |

Look at the last column. The stored integer is identical in all three rows, yet the amounts are completely different. The integer only means something when its code travels with it. This is an **amount paired with a currency code**, such as `(1250, "USD")`.

```mermaid
flowchart LR
    T["Text in: amount and code"] --> K{"Code known?"}
    K -- no --> X["Refuse"]
    K -- yes --> D{"Too many decimals?"}
    D -- yes --> X
    D -- no --> S["Stored pair: integer and code"]
    S --> A{"Adding: codes equal?"}
    A -- no --> X
    A -- yes --> R["Sum keeps the code"]
    R --> O["Text out: placed using exponent"]
```

#### Abstract: the invariant rule

An **invariant** is a rule that must be true at every moment. Here it is:

> Every amount inside the system is a pair (integer count of minor units, currency code). Arithmetic combines two amounts only when their codes match.

For a displayed amount with whole part $W$ and decimal digits read as the number $F$ (after padding to exactly $e$ digits), the stored count is

$$
n = W \times 10^{e} + F, \qquad 0 \le F < 10^{e}
$$

To go back, divide $n$ by $10^{e}$. The quotient is $W$ and the remainder is $F$.

#### Worked example: in and out

**Task A: store "12.5" KWD.**

| Step | Result | Why this step |
| --- | --- | --- |
| 1. Look up the exponent | $e = 3$ | The code, not habit, sets the scale |
| 2. Split at the dot | $W = 12$, digits `5` | Handle the two parts as whole numbers |
| 3. Pad digits on the **right** to length 3 | `500` | `.5` means 500 thousandths, not 5 |
| 4. Combine | $12 \times 1000 + 500 = 12500$ | Express everything in fils |
| 5. Attach the code | `(12500, "KWD")` | The number alone has no meaning |

**Task B: display `(1005, "KWD")`.**

| Step | Result | Why this step |
| --- | --- | --- |
| 1. Look up the exponent | $e = 3$ | Same source of truth in both directions |
| 2. Divide with remainder by 1000 | 1, remainder 5 | Separates dinars from leftover fils |
| 3. Pad the remainder on the **left** to length 3 | `005` | 5 fils is 0.005; writing `1.5` would mean 500 fils |
| 4. Join and label | KWD 1.005 | The reader also needs the code |

#### Faded example: you fill the steps

> [!question] Store and display
>
> 1. Store "7" KWD. Give $e$, the padded digits and the stored pair.
> 2. Store "0.05" USD.
> 3. Display `(5, "KWD")`.
> 4. Store "1250" JPY. How many digits do you pad?

> [!check]- Answer & Why
>
> 1. $e = 3$, padded digits `000`, pair `(7000, "KWD")`. A missing decimal part still occupies three places.
> 2. $0 \times 100 + 5 = 5$, giving `(5, "USD")`. The zero inside `05` matters: "0.5" would be 50 cents.
> 3. $5 \div 1000$ is 0 remainder 5, giving **KWD 0.005**.
> 4. $e = 0$, so no digits are padded: `(1250, "JPY")`. There is no dot in the output either.

#### The same rule as code

These examples use Python. As a deliberate simplification, the reader function accepts only digits with an optional dot: no minus sign and no thousands separators.

```python
EXPONENT = {"JPY": 0, "USD": 2, "KWD": 3}

def is_digits(s):
    return s != "" and all(c in "0123456789" for c in s)

def to_minor(text, code):
    e = EXPONENT[code]                  # unknown code: stops with an error
    whole, dot, frac = text.partition(".")
    if not is_digits(whole) or (dot and not is_digits(frac)):
        raise ValueError("not a plain amount: " + text)
    if len(frac) > e:
        raise ValueError(code + " allows at most " + str(e) + " decimal places")
    padded = frac + "0" * (e - len(frac))
    return (int(whole + padded), code)  # "12" + "500" becomes 12500

def to_display(amount):
    minor, code = amount
    e = EXPONENT[code]
    sign = "-" if minor < 0 else ""
    whole, frac = divmod(abs(minor), 10 ** e)   # quotient, remainder
    if e == 0:
        return code + " " + sign + str(whole)
    return code + " " + sign + str(whole) + "." + str(frac).zfill(e)

def add(a, b):
    if a[1] != b[1]:
        raise ValueError("cannot add " + a[1] + " to " + b[1])
    return (a[0] + b[0], a[1])
```

Note that `to_minor` never produces a number with a fractional part, even briefly. It joins digit text and then reads one integer.

### First-Principles Mechanism & Misconceptions

#### Why this works

A number of money is a **count**, and a count needs a unit. "Five" could be five yen, five cents or five fils.

Counting minor units means each amount is a whole number of indivisible steps. Adding or subtracting whole numbers always gives a whole number, so no partial cent can appear from those operations.

Division is different, because it can leave a remainder. Integers do not remove that leftover. They make it **visible**, so your program must decide who receives it.

The code is required because it determines two things: which currency the value is in, and which exponent turns the integer back into a displayed amount.

#### Misconception 1: "Every currency has 100 minor units"

- **Predict:** someone holding this belief stores KWD 2.375 as displayed × 100. What happens?
- **Refute:** $2.375 \times 100 = 237.5$, which is not a whole number of anything. The third digit has nowhere to go. For yen, the same rule invents a unit 100 times too small.
- **Repair:** look up $e$ for the code. If the code is unknown, **refuse**. Never fall back to 2.

#### Misconception 2: "The amount is the number"

- **Predict:** a daily report adds stored values 5000 (USD), 5000 (KWD) and 5000 (JPY) and prints 15000.
- **Refute:** 15000 of what? The inputs are USD 50.00, KWD 5.000 and JPY 5000. No currency makes 15000 a correct total.
- **Repair:** keep the pair together in variables, files and messages. Total each currency separately. Changing one currency into another is an exchange, which needs a rate and a rounding rule; it is not addition.

#### Boundary conditions

- **Refuse extra digits.** "12.505" USD is not silently turned into 12.50 or 12.51. Any rounding must be a stated business rule, applied on purpose.
- **A provider may use its own scale.** ISO's exponent and a provider's number format can differ. For example, Stripe's documentation says that charging 5 Icelandic króna (ISK) means sending 500, although ISO 4217 lists ISK with exponent 0. Read each provider's currency rules and convert at the point where data leaves or enters your system. [docs.stripe.com](https://docs.stripe.com/currencies)[library.unt.edu](https://webarchive.library.unt.edu/web/20141206124325/http://en.wikipedia.org/wiki/ISO_4217)
- **Do not hold money in floating-point numbers,** the usual "number with a decimal point" type in many languages. This applies even to temporary values. The next unit shows why.

### Contrasting Cases

| Case | Verdict | What differs |
| --- | --- | --- |
| "5" JPY → `(5, "JPY")` | Valid | $e = 0$ |
| "5" USD → `(500, "USD")` | Valid | $e = 2$ |
| "5" KWD → `(5000, "KWD")` | Valid | $e = 3$ |
| `(500,"USD") + (250,"USD")` → `(750,"USD")` | Valid | Codes match |
| `(500,"USD") + (500,"JPY")` | **Non-example: refuse** | Equal integers, different codes |
| A field holding only `1999` | **Non-example: incomplete** | No code, so no value |
| "5.0" JPY given to `to_minor` | **Refused** | This strict reader allows zero decimal places, even a zero digit |

The first three rows show one displayed number producing three stored integers. The fifth row shows the reverse trap: matching integers that must not be combined.

### Exit Check (Unassisted Production)

Close the material above and answer from memory.

> [!question] 1. Mechanism recall  
> Write an `add` function for two amounts. Then name the two things a currency code tells you about a stored integer.

> [!check]- Answer & Why
>
> 
>
```python
def add(a, b):
    if a[1] != b[1]:
        raise ValueError("currency codes differ")
    return (a[0] + b[0], a[1])
```
>
> The code tells you **which currency** the value is in and **which exponent** places the decimal point. The check comes before the arithmetic because the integers alone cannot reveal a mismatch: adding them would succeed and give a meaningless number.

> [!question] 2. Discrimination  
> Which of these are acceptable stored amounts? For each rejected one, say why.
>
> - (a) `1999`
> - (b) `(1999, "USD")`
> - (c) `("19.99", "USD")`
> - (d) `(1999.0, "JPY")`

> [!check]- Answer & Why  
> Only **(b)** is acceptable.
>
> - (a) has no code, so it could be yen, cents or fils.
> - (c) holds display text, not a count of minor units. Convert it once, where it enters the system.
> - (d) uses a number with a decimal point. Having `.0` today does not make that type acceptable for money.

> [!question] 3. Novel transfer  
> A provider's end-of-day file lists a payout as the text "250.5" with code BHD (Bahraini dinar, $e = 3$), written in major units. Three sellers must share it equally.
>
> Give the stored pair, each seller's share and anything your program must decide.

> [!check]- Answer & Why  
> $250 \times 1000 + 500 = 250500$, so the pair is `(250500, "BHD")`.
>
> $250500 = 3 \times 83500 + 0$, so each seller gets `(83500, "BHD")`, shown as BHD 83.500. Nothing is left over.
>
> The program must **add BHD to its exponent list** first; the code above would stop with an error, which is the intended behavior. It must also confirm that the file really uses major units. If the file already held minor units, converting again would multiply the value by 1000.

> [!question] 4. Link to division with remainder  
> Split `(10000, "KWD")` among three sellers without creating or losing any value. Then explain why the condition $0 \le F < 10^{e}$ lets division recover $W$ and $F$.

> [!check]- Answer & Why  
> $10000 = 3 \times 3333 + 1$. The shares are **3334, 3333, 3333** fils, which total 10000. Which seller receives the extra fils must be a stated rule, such as "the first seller listed". Giving everyone 3333 loses 1 fils, and giving everyone 3334 creates 2.
>
> Because $F$ is smaller than $10^{e}$, it can never make up another whole major unit. So dividing $n$ by $10^{e}$ gives exactly one answer: quotient $W$, remainder $F$. It is the same fact you used to share the payout.

### Retention Anchors

**Primitives**

- **Minor unit integer:** money is a whole count of the smallest recorded unit.
- **Currency exponent $e$:** JPY 0, USD 2, KWD 3.
- **Amount:** always (integer, currency code).

**Causal edges**

- Code → exponent → where the decimal point goes.
- Matching codes → addition has meaning.
- Division → possible remainder → an explicit rule for who gets it.
- Provider boundary → check its number format → convert there.

**Refuted**

- ✗ "Every currency has 100 minor units." JPY has none in use here, and KWD has 1000.
- ✗ "The number is the amount." The same 1250 is three different values under JPY, USD and KWD.
