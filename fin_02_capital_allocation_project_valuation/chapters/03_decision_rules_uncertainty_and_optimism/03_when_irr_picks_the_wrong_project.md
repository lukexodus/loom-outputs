## When IRR Picks the Wrong Project

### Advance Organizer

**Where you are:** Chapter 3, Decision Rules, Uncertainty and Optimism. You can already find an **internal rate of return (IRR)**, the discount rate at which a project's value minus price equals zero.

**The problem:** A committee often must pick **one** of several options, such as two buildings for the same plot of land. Options like this are **mutually exclusive**: choosing one rules out the others. Ranking them by IRR can pick the one that makes the firm less money.

**The tool:** choose on **value added**, meaning **net present value (NPV)**: today's value of the future cash, minus the price paid.

Throughout, the **required return** (what the money could earn elsewhere at similar risk) is 10% unless stated. Assume the firm can raise the money for any option shown.

---

### Entry Prediction

A capital spending memo reads: *"Kiosk IRR 50.0%, Store IRR 30.0%. Approve the Kiosk."* Both would use the same plot.

| Option | Pay today | Receive in 1 year |
| --- | --- | --- |
| Kiosk | 100 | 150 |
| Store | 1,000 | 1,300 |

> [!question] Entry Prediction  
> Which option leaves the firm richer? Commit to an answer and a one-line reason.

> [!check]- Answer & Why  
> **The Store.**
>
> - Kiosk NPV: $150/1.1 - 100 = 36.36$
> - Store NPV: $1300/1.1 - 1000 = 181.82$
>
> The Kiosk earns a higher rate on a small amount. The Store earns a lower rate, still well above 10%, on ten times the money.
>
> The "50.0%" is calculated correctly, but it answers the wrong question. A decimal place makes a number look precise without making the decision right.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete 1: Scale (how big)

Think of the Store as "the Kiosk, plus an extra step". The extra step is the Store's cash minus the Kiosk's cash.

| Cash flow | Today | Year 1 | IRR | NPV at 10% |
| --- | --- | --- | --- | --- |
| Kiosk | −100 | +150 | 50.0% | 36.36 |
| Extra step | −900 | +1,150 | 27.8% | 145.45 |
| Store (both together) | −1,000 | +1,300 | 30.0% | 181.82 |

The extra 900 earns 27.8% when it only needs to earn 10%. Refusing it to protect the 50% figure throws away 145.45 of value.

#### Concrete 2: Timing (how soon)

Now two options cost the same, but their cash arrives at different times.

| Option | Today | Year 1 | Year 2 | Year 3 | IRR |
| --- | --- | --- | --- | --- | --- |
| Early | −1,000 | +900 | +250 | +100 | about 18.3% |
| Late | −1,000 | +100 | +200 | +1,200 | about 16.2% |

**Worked steps at 10%:**

1. Discount each year, because later money is worth less today.
2. Early: $818.18 + 206.61 + 75.13 - 1000 = 99.92$
3. Late: $90.91 + 165.29 + 901.58 - 1000 = 157.78$
4. Choose **Late**. It adds more value even though its IRR is lower.

#### Representational: value against discount rate

| Rate | 0% | 10% | about 14.2% | 16% | 18% |
| --- | --- | --- | --- | --- | --- |
| Early NPV | 250 | 99.9 | 47.2 | 25.7 | 3.1 |
| Late NPV | 500 | 157.8 | 47.2 | 3.6 | −41.3 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 360" role="img" aria-label="Value against discount rate for the Early and Late options. The lines cross near 14.2 percent." style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Value against discount rate (svg_diagram)</title>  
<text x="60" y="20" fill="currentColor">NPV against discount rate (svg_diagram)</text>  
<line x1="60" y1="40" x2="60" y2="310" stroke="currentColor" stroke-width="1" />  
<line x1="60" y1="265" x2="560" y2="265" stroke="currentColor" stroke-width="1" />  
<text x="30" y="44" fill="currentColor">500</text>  
<text x="44" y="269" fill="currentColor">0</text>  
<text x="50" y="330" fill="currentColor">0%</text>  
<text x="298" y="330" fill="currentColor">10%</text>  
<text x="548" y="330" fill="currentColor">20%</text>  
<line x1="310" y1="50" x2="310" y2="310" stroke="currentColor" stroke-dasharray="3 4" opacity="0.5" />  
<line x1="414.5" y1="50" x2="414.5" y2="310" stroke="currentColor" stroke-dasharray="3 4" opacity="0.5" />  
<text x="420" y="70" fill="currentColor">switch: 14.2%</text>  
<text x="240" y="70" fill="currentColor">required</text>  
<polyline points="60,152.5 160,181.6 260,207.8 360,231.7 460,253.4 560,273.3" fill="none" stroke="`#2563eb`" stroke-width="3" />  
<polyline points="60,40 160,108.4 260,167.5 360,218.7 460,263.4 560,302.5" fill="none" stroke="`#d97706`" stroke-width="3" stroke-dasharray="9 4" />  
<text x="70" y="172" fill="`#2563eb`">Early (solid)</text>  
<text x="100" y="62" fill="`#d97706`">Late (dashed)</text>  
<circle cx="517.5" cy="265" r="4" fill="`#2563eb`" />  
<circle cx="465" cy="265" r="4" fill="`#d97706`" />  
<text x="495" y="254" fill="`#2563eb`">18.3%</text>  
<text x="425" y="284" fill="`#d97706`">16.2%</text>  
</svg>

Each IRR is only where a line **hits zero**. Your decision is made at the **required return**, where you ask which line is **higher**.

The lines cross at about 14.2%. Below that rate, Late adds more. Above it, Early adds more (while its NPV is still positive).

---

#### Concrete 3: Asset life (how long)

A firm needs a packing machine for the foreseeable future.

| Machine | Price | Net cash per year | Life | NPV of one purchase |
| --- | --- | --- | --- | --- |
| Short | 100 | 55 | 3 years | 36.78 |
| Long | 200 | 52 | 7 years | 53.16 |

Long *appears* to win. But after year 3, Short's owner can buy another one. Comparing one purchase of each compares 3 years of work with 7.

**The repair** is to turn each NPV into an **equal yearly value**: the same amount in every year of the machine's life that is worth exactly its NPV today.

$$
\text{Equal yearly value} = \frac{\text{NPV}}{\text{sum of the yearly discount factors over its life}}
$$

1. Sum of 10% discount factors: 3 years = 2.4869, and 7 years = 4.8684.
2. Short: $36.78 / 2.4869 = 14.79$ per year.
3. Long: $53.16 / 4.8684 = 10.92$ per year.
4. Choose **Short**, because it adds more value for each year the job is done.

**Check by repetition:** over 21 years you would buy Short seven times or Long three times. The total values today are about 127.9 and 94.4. Short still wins.

This assumes the job continues and each replacement has the same price and cash flows. If the job truly ends after one machine, compare the actual cash flows over the period the job lasts.

---

#### Concrete 4: Sign changes (more than one IRR)

A private firm is offered a two-year **concession** (a time-limited right to run a public asset) for a temporary ferry landing. It pays to build, collects fares, then pays to restore the site when handing it back.

| Today | Year 1 | Year 2 |
| --- | --- | --- |
| −1,000 | +2,450 | −1,470 |

The signs go **minus, plus, minus**. That is two **sign changes**.

| Rate | 0% | 5% | 10% | 20% | 40% | 50% |
| --- | --- | --- | --- | --- | --- | --- |
| NPV | −20 | 0 | +12.4 | +20.8 | 0 | −20 |

There are **two IRRs: 5% and 40%**. "Accept if IRR beats 10%" says *reject* using 5% and *accept* using 40%. NPV gives one answer at 10%: **+12.4, accept**.

The restoration bill also does not vanish because a private firm signed for it. If the firm fails after collecting year 1 fares, the public site owner may be left paying. A public-private partnership (PPP) can therefore leave risk with the public side.

#### Abstract: the invariant rule

For mutually exclusive options:

```mermaid
flowchart TD
    A[List each option's cash flows] --> B[Set the required return for its risk]
    B --> C[Compute NPV for each]
    C --> D{Unequal lives AND the job repeats?}
    D -- Yes --> E[Convert to equal yearly value]
    D -- No --> F[Compare NPVs]
    E --> G{Is the best one above zero?}
    F --> G
    G -- Yes --> H[Choose the highest]
    G -- No --> I[Do nothing, if that is allowed]
```

$$
\text{NPV} = \sum_{t=0}^{n} \frac{CF_t}{(1+r)^t}
$$

Here $CF_t$ is the cash in year $t$, $r$ is the required return, $n$ is the last year, and $\sum$ means "add up over all years".

---

### First-Principles Mechanism & Misconceptions

#### Why the rankings split

- **IRR is a rate.** It drops the size of the investment. A large percentage of a small sum can be less than a small percentage of a large sum.
- **IRR ignores duration.** Earning 30% for one year and 30% for seven years add very different amounts.
- **Timing changes sensitivity.** Distant cash is divided by $(1+r)$ many times, so a higher rate shrinks it more.
- **Sign changes create opposing pulls.** In the ferry case, a higher rate shrinks the year 1 receipt, which lowers NPV. It also shrinks the year 2 bill, which raises NPV. NPV rises, then falls, and crosses zero twice.

#### Boundary conditions

- With **one** sign change there is exactly one IRR (above −100%).
- With several sign changes there can be several IRRs, one, or none. The number of sign changes is the **maximum**.
- For example, +100, −200, +150 has **no IRR**, yet its NPV at 10% is +42.15.
- IRR and NPV agree on a simple accept-or-reject decision when you pay first and receive afterwards. That agreement does not guarantee the same **ranking** of two options.
- Options with different risk need different required returns.

#### Misconception 1: "The highest IRR is always the best choice"

> [!question] Predict  
> Offer P: pay 10, receive 20 in a year. Offer Q: pay 1,000, receive 1,500 in a year. You may take only one. Which?

> [!check]- Answer & Why  
> **Refute:** P has a 100% IRR but NPV of only $20/1.1 - 10 = 8.18$. Q has a 50% IRR and NPV of $1500/1.1 - 1000 = 363.64$.
>
> **Repair:** IRR tells you the rate at which a project breaks even. NPV tells you how much richer it makes you. To choose between options, compare the second.

#### Misconception 2: "Compare one purchase of each machine"

> [!question] Predict  
> A 7-year machine has a larger NPV than a 3-year machine. The job continues indefinitely. Is that enough to choose the 7-year one?

> [!check]- Answer & Why  
> **Refute:** No. In the example above, Long had the larger one-purchase NPV (53.16 against 36.78) but the smaller yearly value (10.92 against 14.79).
>
> **Repair:** Put both on the same time basis. Use equal yearly value, or repeat each machine until their end dates match.
>
> Short also had the higher IRR here. That agreement is not a reason to trust IRR for this comparison in general.

---

### Contrasting Cases

| Case | Cash flows | What IRR suggests | What value added says |
| --- | --- | --- | --- |
| **Scale** | −100, +150 against −1,000, +1,300 | Small one | Large one |
| **Timing** | Early against Late | Early | Late, at 10% |
| **Loan-like** | +1,000 today, −1,200 in a year | "20% beats 10%" | NPV = −90.91, reject |
| **Two sign changes** | −1,000, +2,450, −1,470 | Contradicts itself | +12.4, accept |
| **Non-example (no conflict)** | −1,000, +1,300 against −1,000, +1,200 | First | First: 181.82 against 90.91 |

In the **loan-like** case you receive first and pay later, so the 20% is a cost of borrowing. A higher rate is worse.

In the **non-example**, price, timing and life all match, and one option pays more. Nothing can pull the two rules apart.

#### Faded example: buying a business

A board may buy **one** of two firms. The cash flows already include promised **synergies** (extra cash expected from combining the businesses), which are load-bearing assumptions to test.

| Deal | Today | Year 1 | Year 2 | IRR |
| --- | --- | --- | --- | --- |
| Small add-on | −500 | +300 | +360 | 20.0% |
| Large merger | −2,000 | +200 | +2,600 | about 19.1% |

**Step 1 (done for you):** Discount factors at 10% are 0.9091 for year 1 and 0.8264 for year 2.

> [!question] Step 2  
> Compute both NPVs, then choose.

> [!check]- Answer & Why
>
> - Small: $272.73 + 297.52 - 500 = 70.25$
> - Large: $181.82 + 2148.76 - 2000 = 330.58$
>
> Choose the **Large merger**. Its IRR is slightly lower, but it earns above 10% on far more money for longer. This holds only if the forecast cash, including synergies, is believable.

> [!question] Step 3  
> Find the cash flows of the "extra step" from Small to Large, and its NPV. What does it tell you?

> [!check]- Answer & Why  
> Large minus Small: **−1,500, −100, +2,240**.
>
> NPV $= -1500 - 90.91 + 1851.24 = 260.33$, which equals $330.58 - 70.25$.
>
> The extra spending is worth doing on its own, so moving up to the Large merger adds value.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In two or three sentences, explain how a project can have a higher IRR and a lower NPV than its rival.

> [!check]- Answer & Why  
> IRR is a break-even **rate**, while NPV is an **amount** measured at the required return. A rival can add more because it puts more money to work, or keeps it working longer. With different timing, the two value lines can also cross between the required return and the IRRs.

> [!question] 2. Discrimination  
> Which stream **can** have more than one IRR?
>
> - A: −50, +20, +20, +20
> - B: −50, −20, +60, +60
> - C: −50, +120, +10, −90
> - D: +50, −60

> [!check]- Answer & Why  
> **Only C.** It changes sign twice (minus to plus, then plus to minus).
>
> A and B each change sign once. Two payments at the start of B do not add a sign change. D also changes once, but it is loan-like, so a high IRR is bad.

> [!question] 3. Novel transfer  
> A city must run a bus route indefinitely. Both fleets provide the same service. Required return is 10%.
>
| Fleet | Price | Running cost per year | Life | Sum of discount factors |
| --- | --- | --- | --- | --- |
| Diesel | 300 | 100 | 4 years | 3.1699 |
| Electric | 600 | 40 | 8 years | 5.3349 |
>
> Which should it buy, and why can't IRR decide?

> [!check]- Answer & Why  
> **Electric.**
>
> - Diesel cost today: $300 + 100 \times 3.1699 = 616.99$, or $194.64$ per year.
> - Electric cost today: $600 + 40 \times 5.3349 = 813.40$, or $152.47$ per year.
>
> Electric has the larger one-purchase cost but the **lower yearly cost**, because it covers twice as many years.
>
> All the cash flows are costs, so there is no sign change and **no IRR**.

> [!question] 4. Spiral link: valuing a stream of cash (ch01.it02)  
> For the Early and Late options, why does raising the rate from 10% to 16% hurt Late more?

> [!check]- Answer & Why  
> Each cash flow is divided by $(1+r)^t$. Most of Late's cash arrives in year 3, so the higher rate is applied three times over. Most of Early's cash arrives in year 1. Late's NPV falls from 157.8 to 3.6, while Early's falls from 99.9 to 25.7.

---

### Retention Anchors

**Lean primitives**

- **NPV:** how much value is added, at the required return.
- **IRR:** where NPV equals zero.
- **Extra step:** larger option minus smaller option.
- **Equal yearly value:** NPV divided by the sum of discount factors.

**Causal edges**

- Bigger or longer investment → a lower rate can still mean more value.
- Later cash → NPV is more sensitive to the discount rate.
- Two or more sign changes → there may be several IRRs, one, or none.
- Unequal lives and a repeating job → compare yearly values.

**Refuted misconceptions**

- ✗ "Highest IRR wins." → Choose the highest value added.
- ✗ "One purchase of each is a fair comparison." → Match the time basis first.
- ✗ "A precise IRR is a reliable answer." → Precision repairs neither weak forecasts nor the wrong decision rule.

**Related Topics:** Valuing a Stream of Cash (ch01.it02) · IRR: Hunting for the Break-Even Rate (ch03.it02)
