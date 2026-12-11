## Exponential Growth and Decay

### Advance Organizer

**Where this fits.** In Chapter 5 you met linear change: each step adds the same amount, and the slope tells you that amount. In Chapter 11 you learned that a function gives one output for each input. Here you meet a second kind of steady change, where each step multiplies by the same amount. It matters because money, populations, medicine in the body, and radioactive material all change this way, and a straight line cannot describe them.

**Refreshers (one line each).**

- *Function (ch11.it01):* a rule that gives exactly one output for each input. Here the input is "how many steps have passed."
- *Powers and rational exponents (ch06.it03):* $b^n$ means $n$ copies of $b$ multiplied together, and $b^{1/2}=\sqrt{b}$, so exponents can be fractions.
- *Percent as a multiplier (ch00.it08):* "$20\%$ of" means multiply by $0.20$, and $20\% = \tfrac{20}{100}$.

**The problem it solves.** Given a few data points, decide whether the pattern is *add the same amount* or *multiply by the same amount*, then predict values far down the line.

---

> [!question] Entry Prediction  
> You are offered two savings plans, both starting at $\$100$.
>
> - **Plan A:** add $\$20$ every week.
> - **Plan B:** grow by $20\%$ every week (each week's amount is $1.20$ times the previous week's).
>
> Without calculating much, guess: after **10 weeks**, will Plan B be worth about the same as Plan A, somewhat more, or *more than double* Plan A? Commit to a guess before opening the answer.
>
> > [!check]- Answer & Why  
> > Plan A is $100 + 10\cdot 20 = \$300$. Plan B is $100\cdot 1.2^{10}\approx \$619.17$, which is *more than double* Plan A.  
> > Plan A adds the same $\$20$ every week. Plan B's weekly gain is $20\%$ of a larger and larger amount, so its gains keep growing. The two plans are even at week 1 (both $\$120$), and the gap widens from then on.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1 — Concrete: watch the numbers

Here are both plans week by week. The column "difference" is *this week minus last week*. The column "ratio" is *this week divided by last week*.

| Week $n$ | Plan A amount | A difference | Plan B amount | B difference | B ratio |
| --- | --- | --- | --- | --- | --- |
| 0 | 100 | — | 100 | — | — |
| 1 | 120 | 20 | 120 | 20 | 1.2 |
| 2 | 140 | 20 | 144 | 24 | 1.2 |
| 3 | 160 | 20 | 172.80 | 28.80 | 1.2 |
| 4 | 180 | 20 | 207.36 | 34.56 | 1.2 |
| 5 | 200 | 20 | 248.83 | 41.47 | 1.2 |

Plan A has a **constant difference** ($20$ every week). That is exactly the constant slope from Chapter 5: the output changes by the same amount per unit of input. Plan B has a **constant ratio** ($1.2$ every week). Its differences keep growing, but the ratio never moves.

**Constant ratio versus constant difference** is the test for telling the two kinds of change apart.

#### Step 2 — Representational: the repeating chain

Plan B repeats one move. Each arrow below is "multiply by $1.2$."

```mermaid
flowchart LR
  W0["Week 0: 100"] -->|"× 1.2"| W1["Week 1: 120"]
  W1 -->|"× 1.2"| W2["Week 2: 144"]
  W2 -->|"× 1.2"| W3["Week 3: 172.8"]
  W3 -->|"× 1.2"| W4["Week 4: 207.36"]
```

After $n$ arrows, you have multiplied by $1.2$ exactly $n$ times. By the definition of a power, that is $1.2^n$. So week $n$ holds $100\cdot 1.2^{n}$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 270" role="img" style="max-width:100%;height:auto;font-family:sans-serif;font-size:11px">  
 <title>Plan A (constant difference) versus Plan B (constant ratio), weeks 0 to 10 (svg_diagram)</title>  
 <line x1="40" y1="220" x2="400" y2="220" stroke="currentColor" />  
 <line x1="40" y1="20" x2="40" y2="220" stroke="currentColor" />  
 <text x="200" y="250">Week n</text>  
 <text x="4" y="14">Amount ($)</text>  
 <text x="36" y="236">0</text><text x="372" y="236">10</text>  
 <text x="6" y="195">100</text><text x="6" y="47">619</text>  
 <line x1="40" y1="191.4" x2="380" y2="134.3" stroke="`#2b6cb0`" stroke-width="2" />  
 <polyline points="40,191.4 108,178.9 176,160.7 244,134.7 312,97.2 380,43.1" fill="none" stroke="`#c05621`" stroke-width="2" />  
 <text x="300" y="128" fill="`#2b6cb0`">Plan A: line (+20 each week)</text>  
 <text x="90" y="70" fill="`#c05621`">Plan B: curve (×1.2 each week)</text>  
</svg>

Plan A is a straight line and Plan B is a curve that steepens, because each week's gain is $20\%$ of a bigger amount.

#### Step 3 — Abstract: the invariant rule

A quantity changes **exponentially** when it has the form

$$
y = a\cdot b^{x}
$$

- $a$ is the **initial value**, the output at $x=0$. It appears on its own because $b^0=1$ (zero exponent), so $y(0)=a\cdot 1=a$.
- $b$ is the **growth factor**, the number you multiply by for each one-unit step. It must be positive. Then $b>1$ means growth, $0<b<1$ means decay, and $b=1$ means no change.

**Percent to factor:**

- Growing by $r$ (as a decimal) each step gives $b = 1 + r$. A $20\%$ gain gives $1+0.20=1.20$.
- Shrinking by $r$ each step gives $b = 1 - r$. A $5\%$ loss gives $1-0.05=0.95$.

Why: if you keep $100\%$ of what you had and add $r$, you have $(1+r)$ times as much. If you keep $100\%$ and lose $r$, you have $(1-r)$ times as much.

**Between the steps.** Because $b>0$ and rational exponents are defined, $a\cdot b^x$ also makes sense for fractional $x$, for example $b^{1/2}=\sqrt b$. The natural domain is all real numbers, and the one-output-per-input rule still holds.

---

### First-Principles Mechanism & Misconceptions

#### Worked Example 1 — From a table to a model

Data: $x = 0,1,2,3$ gives $y = 6,\ 9,\ 13.5,\ 20.25$. Find the model and predict $y(5)$.

1. **Test differences.** $9-6=3$, $13.5-9=4.5$, $20.25-13.5=6.75$. They are not constant, so this is not linear.
2. **Test ratios.** $9/6=1.5$, $13.5/9=1.5$, $20.25/13.5=1.5$. The ratio is constant, so the data is exponential with $b=1.5$.
3. **Read the initial value.** $y(0)=6$, so $a=6$.
4. **Write the model.** $y=6\cdot 1.5^{x}$.
5. **Predict.** $y(5)=6\cdot 1.5^5 = 6\cdot 7.59375 = 45.5625$.

*Why step 5 works:* from $x=0$ to $x=5$ there are five steps, each multiplying by $1.5$.

#### Worked Example 2 — Percent decay

A car is worth $\$20{,}000$ and loses $15\%$ of its value each year. What is it worth after 3 years?

1. **Find the factor.** Keeping $100\%$ and losing $15\%$ leaves $85\%$, so $b=1-0.15=0.85$.
2. **Write the model.** $V=20000\cdot 0.85^{t}$.
3. **Evaluate.** $0.85^2=0.7225$, $0.85^3=0.614125$, so $V=20000\cdot 0.614125=\$12{,}282.50$.

#### Faded Example 1 — You finish the model

A town has $2000$ people and grows $8\%$ per year. The growth factor is $b=1.08$ and the initial value is $a=2000$. Write the model and find the population after 3 years.

> [!question] Your turn  
> Write $P(t)$, then compute $P(3)$. Round to the nearest whole person.
>
> > [!check]- Answer & Why  
> > $P(t)=2000\cdot1.08^{t}$. Then $1.08^3=1.259712$, so $P(3)=2000\cdot1.259712\approx 2519$ people.  
> > The factor is $1.08$ because the town keeps $100\%$ and adds $8\%$. The exponent is $3$ because three yearly steps happen.

#### Faded Example 2 — Find $a$ and $b$ yourself

A quantity is exponential. At step $2$ it equals $45$, and at step $3$ it equals $67.5$. Find $b$, then $a$, then the value at step $5$.

> [!question] Your turn  
> Hint: one step takes you from $45$ to $67.5$. Then undo two steps to reach step $0$.
>
> > [!check]- Answer & Why  
> > $b=67.5/45=1.5$, because one step multiplies by $b$. To go *back* from step 2 to step 0, divide by $b$ twice: $a=45/1.5^2=45/2.25=20$. Then $y(5)=20\cdot1.5^5=20\cdot7.59375=151.875$.  
> > Check with the model: $20\cdot1.5^2=45$ ✓ and $20\cdot 1.5^3=67.5$ ✓.

#### Misconception 1: "Exponential just means fast"

> [!question] Predict  
> Plan C: $\$1000$ growing $1\%$ per month (factor $1.01$). Plan D: $\$1000$ plus $\$50$ per month. Which is worth more after 10 months? After 100? After 300?
>
> > [!check]- Answer & Why (Refute → Repair)
> >
> > | Month | Plan C $1000\cdot1.01^n$ | Plan D $1000+50n$ |
> > | --- | --- | --- |
> > | 10 | $\approx 1104.62$ | $1500$ |
> > | 100 | $\approx 2704.81$ | $6000$ |
> > | 200 | $\approx 7316$ | $11{,}000$ |
> > | 300 | $\approx 19{,}789$ | $16{,}000$ |
> >
> > **Refute:** the exponential plan is *behind* for a long time. "Fast" is not part of the definition.  
> > **Repair:** exponential means **constant ratio**, not large speed. A small factor like $1.01$ starts slowly. What is guaranteed is that the *percentage* gain per step stays fixed, so the amount gained grows with the current amount. In the long run a factor $b>1$ always overtakes any constant-difference rule, but "long" can be very long. Decay is also exponential, and it shrinks.

#### Misconception 2: "A 5% decay multiplies by 0.05"

> [!question] Predict  
> A substance starts at $400$ grams and loses $5\%$ each day. Student X computes day 1 as $400\cdot0.05=20$ grams. Is that reasonable?
>
> > [!check]- Answer & Why (Refute → Repair)  
> > **Refute:** $20$ g would mean the substance lost $95\%$ in one day, since $400-20=380$ g are gone. Losing $5\%$ of $400$ is $20$ g, so $20$ is the *amount lost*, not the amount left.  
> > **Repair:** the factor is what is *kept*: $b=1-0.05=0.95$. Day 1: $400\cdot0.95=380$. Day 2: $380\cdot0.95=361$. The model is $400\cdot0.95^{t}$. Multiplying by $0.05$ would shrink to $5\%$ of the amount each day.

---

#### New idea: doubling time and half-life

The **doubling time** is the number of steps for a growing quantity to become twice as large. The **half-life** is the number of steps for a decaying quantity to become half as large. Each is a time period in which the factor works out to exactly $2$ or exactly $\tfrac12$.

**Example (doubling).** Bacteria: $500$ at the start, doubling every $3$ hours. Counting time in hours $t$, the model is $N=500\cdot 2^{t/3}$. The exponent $t/3$ counts how many 3-hour periods have passed. At $t=12$: $N=500\cdot2^4=8000$.

**Example (half-life).** A medicine has $80$ mg in the body with half-life $6$ hours. After 6 h it is $40$, after 12 h it is $20$, and after 18 h it is $10$. The model is $A=80\cdot\left(\tfrac12\right)^{t/6}$. At $t=9$ hours, the exponent is $1.5$, so $A=80\cdot 2^{-1.5}=\dfrac{80}{2\sqrt2}\approx 28.28$ mg. This is between $40$ and $20$, as it should be.

**Boundary condition (why this works).** The doubling time does not depend on the starting amount. Going from $500$ to $1000$ takes $3$ hours, and so does going from $8000$ to $16{,}000$. A constant ratio does not care where you start. A *linear* quantity has no such property: adding $20$ takes the same time from $100$ or $1000$, but "doubling" takes longer and longer.

If the growth factor is not exactly $2$ per natural period, you can still bracket the doubling time by trying values. For Plan B, $1.2^3=1.728<2$ and $1.2^4\approx2.07>2$, so it doubles between weeks 3 and 4. An exact answer for an unknown exponent needs a new tool, which the next unit builds.

---

### Contrasting Cases

Classify each by testing differences first, then ratios.

|  | Data ($x=0,1,2,3,4$) | Differences | Ratios | Verdict | Model |
| --- | --- | --- | --- | --- | --- |
| **Case 1** | $3,\ 6,\ 12,\ 24,\ 48$ | $3,6,12,24$ | $2,2,2,2$ | Exponential growth | $3\cdot 2^{x}$ |
| **Case 2** | $3,\ 5,\ 7,\ 9,\ 11$ | $2,2,2,2$ | $1.67,1.4,\dots$ | Linear | $3+2x$ |
| **Case 3** | $100,\ 80,\ 64,\ 51.2,\ 40.96$ | $-20,-16,\dots$ | $0.8,0.8,\dots$ | Exponential decay ($20\%$ loss) | $100\cdot0.8^{x}$ |
| **Non-example** | $1,\ 4,\ 9,\ 16,\ 25$ | $3,5,7,9$ | $4,2.25,1.78,1.56$ | **Neither** | $(x+1)^2$ |

**What to notice.**

- Cases 1 and 3 share the same form $a\cdot b^x$. They differ only in whether $b$ is above or below $1$.
- The non-example grows quickly yet has neither a constant difference nor a constant ratio. It is a *power* function, with the variable in the base. In $a\cdot b^x$ the variable sits in the exponent. That is also the place to check if you are asked whether a rule is exponential.
- A single failed test is not proof. Check *all* consecutive pairs before deciding.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A value starts at $400$ and decreases $5\%$ per step. (a) What is the factor $b$ and why? (b) Write the model and find the value after 3 steps.
>
> > [!check]- Answer & Why  
> > (a) $b=1-0.05=0.95$, because a $5\%$ loss keeps $95\%$ of the amount. It is not $0.05$, which would keep only $5\%$. (b) $y=400\cdot0.95^{x}$, so $y(3)=400\cdot0.857375=342.95$.

> [!question] 2. Discrimination  
> Classify each as linear, exponential, or neither, and give the rule when there is one.
>
> - A: $2,\ 6,\ 18,\ 54$
> - B: $2,\ 6,\ 10,\ 14$
> - C: $80,\ 40,\ 20,\ 10$
> - D: $1,\ 2,\ 4,\ 7$
>
> > [!check]- Answer & Why  
> > A: ratios all $3$ → exponential, $2\cdot3^x$. B: differences all $4$ → linear, $2+4x$. C: ratios all $\tfrac12$ → exponential decay, $80\cdot(\tfrac12)^x$. D: differences $1,2,3$ and ratios $2,2,1.75$ are both non-constant → neither. Its first two ratios match, which is why every consecutive pair must be checked.

> [!question] 3. Novel transfer  
> A sample of $64$ g has a half-life of $10$ days. (a) How much remains after $30$ days? (b) What is the first multiple of $10$ days at which at most $1$ g remains? (c) Set up, without simplifying fully, the amount at $25$ days.
>
> > [!check]- Answer & Why  
> > (a) Three half-lives: $64\to32\to16\to8$, so $8$ g. (b) $8\to4\to2\to1$ takes three more half-lives, so $60$ days. (c) $A=64\cdot\left(\tfrac12\right)^{25/10}=64\cdot\left(\tfrac12\right)^{2.5}\approx 11.31$ g. The exponent counts half-life periods, and $2.5$ periods lies between $2$ ($16$ g) and $3$ ($8$ g), so $11.31$ is reasonable.

> [!question] 4. Spiral link (slope as rate of change; percent as multiplier)  
> A linear plan gains a fixed $\$20$ per week (slope $20$ dollars per week). An exponential plan grows $20\%$ per week. At what balance is the exponential plan's weekly gain *equal* to the linear plan's? Which plan gains more at a balance of $\$500$?
>
> > [!check]- Answer & Why  
> > The exponential gain is $0.20\cdot(\text{balance})$. Setting $0.20B=20$ gives $B=100$, so the gains match at $\$100$. At $\$500$ the exponential plan gains $0.20\cdot500=\$100$ against the linear plan's $\$20$.  
> > A linear function has one constant rate (its slope). An exponential function has a constant *percent* rate, so its gain *per week* in dollars keeps changing with the amount. This is why a line has one slope and an exponential curve keeps steepening.

---

### Retention Anchors

- **Primitives:** constant **difference** → linear (add the same amount); constant **ratio** → exponential (multiply by the same factor).
- **Model:** $y=a\cdot b^{x}$, where $a=y(0)$ is the initial value and $b>0$ is the factor for one step.
- **Percent to factor:** growth by $r$ gives $b=1+r$; decay by $r$ gives $b=1-r$ (what you *keep*).
- **Finding $a,b$ from data:** $b$ is any output divided by the previous one; $a$ is the output at $x=0$, or undo steps by dividing by $b$.
- **Doubling time / half-life:** the period in which the factor is exactly $2$ or $\tfrac12$; it does not depend on the starting amount. For $t$ in other units, the exponent is $t/\text{period}$.
- **Causal edges:** percent gain is taken from a changing amount → the amount gained changes → the pattern is a constant ratio, not a constant difference.
- **Refuted:** "exponential = fast" (a small factor starts slow; what defines it is constant ratio, and decay counts too). "5% decay ⇒ ×0.05" (that is the amount lost; the factor is $0.95$).
- **Next:** this unit leaves open how to find an unknown exponent exactly, such as the exact doubling time of Plan B; the next unit builds logarithms as the inverse of exponentials.
