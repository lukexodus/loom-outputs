## The Value Driver Formula and Competitive Fade

[Inference] Parts of this unit rest on judgment and not on proof, chiefly how competition affects high returns and what return to assume far in the future. All companies and figures are invented for teaching, and you can check the arithmetic line by line.

### Advance Organizer

**Where you are.** You can already value the distant future with a **terminal value**: one number standing for all cash flows after the last year you forecast in detail. This unit tests whether that number makes economic sense.

**What you need first.** We need these two ideas first, because the new formula is what you get by joining them.

| From | Idea | In symbols |
| --- | --- | --- |
| Growth Must Be Bought (ch04.it03) | Growth comes from putting part of profit back into the business. | $g = \text{reinvestment rate} \times R$ |
| Terminal Value (ch04.it05) | A cash flow growing steadily forever can be valued in one step. | $V = \dfrac{\text{next year's cash flow}}{r-g}$ |

The symbols used throughout:

- **NOPAT** is after-tax operating profit.
- $g$ is the yearly growth rate of that profit.
- $r$ is the **required return**, meaning what the money could earn elsewhere at similar risk.
- $R$ is the **return on new capital**: the extra yearly profit earned per unit of new money invested.

**The problem solved.** A spreadsheet can make a business grow forever without paying for that growth, and still report a value to one decimal place. The precise figure does not make it accurate.

> [!question] Entry Prediction  
> Three firms each expect NOPAT of 100 next year, and each has $r = 10\%$. Their returns on new capital are 8%, 10% and 20%.
>
> All three raise long-run growth from 2% to 4%. For each firm, does value rise, fall or stay the same? Write down your answer and one reason.

> [!check]- Answer & Why
>
| Return on new capital | Value at 2% growth | Value at 4% growth | Result |
| --- | --- | --- | --- |
| 8% | 937.5 | 833.3 | **Falls** |
| 10% | 1,000 | 1,000 | **No change** |
| 20% | 1,125 | 1,333.3 | **Rises** |
>
> **Why:** growth has a price, which is the money reinvested. It adds value only if what that money earns is more than the required return. The next section shows this one year at a time.

---

### Concrete-to-Abstract Model

#### The concrete case: buying 4 units of extra profit

A firm earns 100 and wants next year's profit to be 104. How much must it invest? That depends on $R$.

Each extra 4 per year, received forever, is worth $4 / 0.10 = 40$ when the required return is 10%. (A level payment forever is called a **perpetuity**.)

| $R$ | Must invest to gain 4 per year | Worth of the gain | Net value created |
| --- | --- | --- | --- |
| 8% | 50 | 40 | $-10$ |
| 10% | 40 | 40 | $0$ |
| 20% | 20 | 40 | $+20$ |

All three firms grow by the same 4%. One gets poorer, one stands still and one gets richer.

[Inference] The first row is the mechanism behind The Chain That Grew Itself Poorer (ch04.it01): more business, bought with money that earned less than it needed to.

#### The structure

```mermaid
flowchart TD
    N["Next year's NOPAT"] --> I["Reinvested share = g / R"]
    N --> F["Free cash flow share = 1 - g / R"]
    I --> G["New profit, so NOPAT grows at g"]
    F --> V["Value = free cash flow / (r - g)"]
    G --> V
    C{"Is R above r?"}
    C -->|"Above"| P["More growth raises value"]
    C -->|"Equal"| Z["More growth changes nothing"]
    C -->|"Below"| M["More growth lowers value"]
    K["Competition"] -.->|"may push R toward r"| C
```

#### The formula, in three moves

**Move 1.** Rearrange the growth rule to find how much must be reinvested:

$$
\text{reinvestment rate} = \frac{g}{R}
$$

**Move 2.** Free cash flow is what is left after reinvesting:

$$
\text{FCF} = \text{NOPAT} \times \left(1 - \frac{g}{R}\right)
$$

**Move 3.** Put that into the growing perpetuity:

$$
\boxed{V = \frac{\text{NOPAT}_{\text{next}} \times \left(1 - \dfrac{g}{R}\right)}{r - g}}
$$

This is the **value driver formula**. It is named for the things that drive value: profit, growth, return on new capital and required return.

#### The invariant: what stays true whatever the numbers

Set $R = r$:

$$
V = \frac{\text{NOPAT} \times \dfrac{r-g}{r}}{r-g} = \frac{\text{NOPAT}}{r}
$$

The $g$ cancels. **When new capital earns exactly the required return, growth adds nothing.** The firm gets bigger, but its value today is the same as if it did not grow.

(svg_diagram) Value against growth for three returns on new capital

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 360" role="img">  
<title>(svg_diagram) Value against growth: rises when R exceeds r, flat when equal, falls when below</title>  
<line x1="70" y1="300" x2="500" y2="300" stroke="#888" stroke-width="1.5" />  
<line x1="70" y1="40" x2="70" y2="300" stroke="#888" stroke-width="1.5" />  
<polyline points="70,213 142,201 213,186 285,167 357,141 428,105 500,51" fill="none" stroke="`#2e8b57`" stroke-width="3" />  
<polyline points="70,213 500,213" fill="none" stroke="#888" stroke-width="3" stroke-dasharray="8 5" />  
<polyline points="70,213 142,219 213,227 285,236 357,249 428,268 500,295" fill="none" stroke="`#d9534f`" stroke-width="3" stroke-dasharray="2 4" />  
<g fill="#888" font-size="13" font-family="sans-serif">  
<text x="508" y="55">R = 20%</text>  
<text x="508" y="217">R = r = 10%</text>  
<text x="508" y="297">R = 8%</text>  
<text x="30" y="217">1,000</text>  
<text x="66" y="318">0%</text>  
<text x="205" y="318">2%</text>  
<text x="349" y="318">4%</text>  
<text x="492" y="318">6%</text>  
<text x="240" y="343">Long-run growth g</text>  
<text x="20" y="28">Value</text>  
</g>  
</svg>

All three lines start at 1,000, where there is no growth. The gap between $R$ and $r$ decides which way each line goes.

#### Competitive fade: why $R$ rarely stays high for free

Picture a food stall earning unusually well on a busy corner. Others notice and set up nearby. Prices drop or customers split, and the *next* stall the owner opens earns less than the first.

**Competitive fade** is this drift of unusually high returns back toward the required return.

[Inference] Competition tends to cause fade, but the speed varies widely, and a business with a hard-to-copy advantage may stay above $r$ for a long time.

Fade makes the same growth more expensive. Here $g = 4\%$ and NOPAT is 100:

| Stage of an assumed fade | $R$ | Reinvestment needed | Free cash flow |
| --- | --- | --- | --- |
| Today's advantage | 18% | 22.2 | 77.8 |
| Rivals arrive | 16% | 25.0 | 75.0 |
| Advantage thinning | 13% | 30.8 | 69.2 |
| Fully faded | 10% | 40.0 | 60.0 |

The **terminal year** is the steady-state year on which the terminal value is built. If you expect fade, show it in the detailed forecast years and let the terminal year start where the fade ends.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: auditing a broken valuation

**The case.** Kestrel Packaging is offered for sale at 1,450 (all figures in millions).

- The five forecast years are worth 300 today.
- NOPAT in year 6 is 120.
- $r = 10\%$ and $g = 4\%$.
- The forecast shows new capital earning 18%.
- The seller's model has a terminal value of $120 / (0.10 - 0.04) = 2{,}000$.
- A value at the end of year 5 is turned into today's value by multiplying by $1/1.10^5 = 0.6209$.

**Step 1: Look for free growth.**  
The model divides all 120 of NOPAT by $r - g$. Nothing is reinvested, yet profit grows 4% forever.  
*Why this matters:* $1 - g/R$ equals 1 only if $R$ is unlimited. The model assumes growth costs nothing.

**Step 2: Charge for growth, with no fade ($R = 18\%$).**

$$
V_5 = \frac{120 \times (1 - 0.04/0.18)}{0.06} = 1{,}555.6
$$

*Why:* this gives the seller the benefit of today's return lasting forever.

**Step 3: Apply full fade ($R = r = 10\%$).**

$$
V_5 = \frac{120 \times (1 - 0.04/0.10)}{0.06} = 1{,}200
$$

*Check:* $120 / 0.10 = 1{,}200$. Growth has cancelled out, as it should.

**Step 4: Bring each to today and compare with the price.**

| Version | Terminal value today | Total value | Value minus price |
| --- | --- | --- | --- |
| Free growth (broken) | 1,241.8 | 1,541.8 | $+91.8$ |
| 18% forever | 965.9 | 1,265.9 | $-184.1$ |
| Fully faded | 745.1 | 1,045.1 | $-404.9$ |

*Why:* the broken model says buy. Once growth is paid for, both other versions say the buyer overpays.

**Step 5: Ask what must be true** (The Diagnostic Question, ch01.it06).  
To justify 1,450, the terminal value must be $(1{,}450 - 300)/0.6209 \approx 1{,}852$. Solve for $R$:

$$
120 \times \left(1 - \frac{0.04}{R}\right) = 1{,}852 \times 0.06 \;\Rightarrow\; R \approx 54\%
$$

*Why:* the argument is now a plain business question. Can new investment earn about 54% forever, when the forecast itself shows 18%?

#### Faded example: your turn

> [!question] Finish the audit  
> Atlas Clinics has next year's NOPAT of 80, $r = 12\%$ and $g = 3\%$. Its forecast return on new capital is 15%. The analyst's terminal value is $80/0.09 = 888.9$.
>
> Step 1 is done: the analyst has reinvested nothing, so growth is free.
>
> 2. Find the terminal value if 15% lasts forever.
> 3. Find it with full fade.
> 4. State how much of the 888.9 depends on each assumption.

> [!check]- Answer & Why  
> **Step 2:** the reinvestment rate is $3/15 = 20\%$, so free cash flow is 64 and $V = 64/0.09 = 711.1$.
>
> **Step 3:** $R = r = 12\%$, so the reinvestment rate is 25%, free cash flow is 60 and $V = 60/0.09 = 666.7$. This equals $80/0.12$.
>
> **Step 4:**
>
> - Free growth accounts for $888.9 - 711.1 = 177.8$.
> - Assuming the 15% never fades accounts for a further $711.1 - 666.7 = 44.4$.
>
> **Why:** the bigger error here is failing to charge for growth at all. Fade matters less because 15% is fairly close to 12%. These are values at the end of the forecast period, so they still need discounting to today.

#### Misconception repair: "Raising terminal growth always raises value"

**Why it feels true.** In $\text{FCF}/(r-g)$, a higher $g$ makes the bottom smaller, so the answer grows.

**The hidden mistake.** That holds FCF fixed. Faster growth needs more reinvestment, so FCF must fall. Both the top and the bottom of the fraction change.

**Which effect wins** depends only on $R$ compared with $r$:

- If $R > r$, value rises.
- If $R = r$, value is unchanged.
- If $R < r$, value falls.

**A second trap.** $R = r$ does **not** mean the firm stops growing or stops making profit. It means the *new* investments earn just enough and no more.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without quoting the formula, explain to a colleague why a company can grow 5% a year forever and be worth no more for it.

> [!check]- Answer & Why  
> A strong answer links three things:
>
> - Growth has to be bought by reinvesting profit.
> - The reinvested money earns only what investors could have earned elsewhere at similar risk.
> - So the extra future profit is worth exactly what was given up to get it.
>
> **Why:** "profits are bigger" is not enough. Value depends on what you get compared with what you pay.

> [!question] 2. New case  
> A gym chain has next year's NOPAT of 50, $r = 9\%$ and $R = 7\%$. A buyer's adviser raises long-run growth from 2% to 5% to justify a higher bid. Calculate both terminal values and respond.

> [!check]- Answer & Why  
> **At 2%:** $50 \times (1 - 2/7) / 0.07 = 510.2$
>
> **At 5%:** $50 \times (1 - 5/7) / 0.04 = 357.1$
>
> Value **falls** by about 153.
>
> **Why:** each unit reinvested earns 7% when 9% is required, so faster expansion destroys more value. The adviser's change argues for a *lower* bid. The better plan is to stop expanding until returns improve.

> [!question] 3. Find the hidden assumption  
> A report gives a terminal value of 900, using next year's NOPAT of 60, $r = 10\%$ and $g = 4\%$. What return on new capital does it assume? How much of the 900 depends on beating the required return?

> [!check]- Answer & Why  
> $900 \times 0.06 = 54$, so $1 - 0.04/R = 54/60 = 0.9$. That gives $R = 40\%$.
>
> With full fade, the value is $60/0.10 = 600$. So 300, or **one third**, depends on new capital earning 40% forever.
>
> **Why:** working backwards turns a number into a claim you can challenge. Ask what would stop rivals from copying a 40% return.

**Ready to move on?** You should be able to answer question 1 in your own words and do questions 2 and 3 without looking back. If question 1 is hard, return to the "buying 4 units of extra profit" table first.

---

### Retention Anchors

**Core primitives**

- Reinvestment rate $= g/R$
- $V = \text{NOPAT}_{\text{next}} \times (1 - g/R) / (r - g)$
- Full fade: $V = \text{NOPAT}_{\text{next}} / r$

**Causal edges**

- Higher $g$ means more reinvestment and less free cash flow now.
- $R$ compared with $r$ decides whether growth creates or destroys value.
- [Inference] Competition tends to pull high returns toward $r$.

**Boundary conditions**

- $g$ must be below $r$, and $R$ must be positive.
- Use **next** year's NOPAT. The result sits one year earlier, so discount it to today.
- $R$ is the return on **new** capital, not the average return on all capital.
- Setting $R = r$ still assumes existing profit lasts forever. If rivals will erode that too, lower the NOPAT as well.
- $g$, $r$ and $R$ must all include inflation, or all exclude it.
- [Inference] A terminal $R$ well above $r$ needs a stated, specific reason why competitors cannot close the gap.

**The one audit question:** *What return on new capital must be true for this terminal value?*
