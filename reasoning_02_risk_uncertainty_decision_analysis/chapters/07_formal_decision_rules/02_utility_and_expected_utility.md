## Utility and Expected Utility

### Advance Organizer

**Where you are:** Chapter 7, Formal Decision Rules. You can already ask what sure amount a gamble is worth to you. This unit shows one way to calculate that and to rank several gambles consistently.

**What you bring:**

- **Certainty equivalent:** the sure amount you would accept as equal to a gamble. The **risk premium** is the expected value minus that amount.
- **Multipliers and roots:** repeated gains and losses multiply, so for a 50/50 bet the typical per-round growth factor is $\sqrt{\text{win factor} \times \text{loss factor}}$.
- **How much to stake:** the growth-optimal (Kelly) fraction gives the fastest long-run growth, and betting far above it can shrink your wealth.

**The problem solved:** expected value treats every dollar as equally important. A person who could lose their rent money usually does not.

> [!question] Entry Prediction  
> Ana has 10,000 dollars in total. She picks one option. Each coin is fair.
>
> - **Keep:** end with 10,000 for sure.
> - **Steady venture:** end with 16,900 or 8,100.
> - **Bold venture:** end with 22,500 or 3,600.
>
> Suppose Ana gives each final amount a score equal to its square root, then picks the highest average score. What order will she put the options in? Will it match the order by average money?

> [!check]- Answer & Why  
> By average score the order is **Steady, Bold, Keep**. By average money it is **Bold, Steady, Keep**.
>
> Bold has the biggest money average. Its extra upside adds fewer score points than its deeper downside takes away.

### Concrete-to-Abstract Model

#### Step 1: The same money can matter differently

Score wealth by its square root and add 10,000 dollars at three starting points.

| Wealth before | Wealth after | Score before | Score after | Points gained |
| --- | --- | --- | --- | --- |
| 0 | 10,000 | 0 | 100 | 100 |
| 10,000 | 20,000 | 100 | 141 | 41 |
| 90,000 | 100,000 | 300 | 316 | 16 |

The money added is identical, but the points added keep falling. This is the **diminishing value of money**: an extra dollar adds less when you already have more.

#### Step 2: Name the score and average it

The **utility of an outcome** is a number saying how much that outcome is worth to a particular decision maker. Here Ana's utility is $U(x) = \sqrt{x}$, where $x$ is her **final total wealth**.

**Expected utility** is the average of the utilities, weighted by their probabilities. You score each leaf of the tree first, then fold back.

```mermaid
flowchart LR
  D["Ana chooses<br/>(has 10,000)"] -->|Keep| K["10,000<br/>utility 100"]
  D -->|Steady| S(("fair coin"))
  D -->|Bold| B(("fair coin"))
  S -->|"win 0.5"| S1["16,900<br/>utility 130"]
  S -->|"lose 0.5"| S2["8,100<br/>utility 90"]
  B -->|"win 0.5"| B1["22,500<br/>utility 150"]
  B -->|"lose 0.5"| B2["3,600<br/>utility 60"]
```

#### Step 3: See why the bend matters

The picture below shows the Bold venture. The blue curve is the utility of sure amounts. The orange straight line shows the averages you get by mixing the losing and winning outcomes.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" aria-label="Square-root utility curve for the Bold venture. Expected utility 105 sits below the curve. The certainty equivalent 11,025 is left of the expected value 13,050." style="max-width:100%;height:auto;font-family:sans-serif;font-size:12px">  
<title>Utility curve and the Bold venture (svg_diagram)</title>  
<text x="340" y="18" text-anchor="middle" fill="currentColor" font-size="13">Bold venture on a square-root curve (svg_diagram)</text>  
<path d="M70 30 V310 H620" fill="none" stroke="currentColor" stroke-width="1.5" />  
<polyline points="70,310 72.2,292.5 78.6,275 104.6,240 147.8,205 208.2,170 286,135 381,100 493.4,65 556,47.5 610,33.3" fill="none" stroke="`#3b82f6`" stroke-width="2.5" />  
<line x1="147.8" y1="205" x2="556" y2="47.5" stroke="`#d97706`" stroke-width="2" />  
<line x1="351.9" y1="126.25" x2="351.9" y2="310" stroke="currentColor" stroke-dasharray="4 4" opacity="0.6" />  
<line x1="308.1" y1="126.25" x2="308.1" y2="310" stroke="currentColor" stroke-dasharray="4 4" opacity="0.6" />  
<line x1="308.1" y1="126.25" x2="351.9" y2="126.25" stroke="`#dc2626`" stroke-width="3" />  
<circle cx="147.8" cy="205" r="4" fill="`#d97706`" />  
<circle cx="556" cy="47.5" r="4" fill="`#d97706`" />  
<circle cx="351.9" cy="126.25" r="5" fill="`#d97706`" />  
<circle cx="308.1" cy="126.25" r="5" fill="`#3b82f6`" />  
<text x="158" y="218" fill="currentColor">lose: 3,600 scores 60</text>  
<text x="550" y="38" text-anchor="end" fill="currentColor">win: 22,500 scores 150</text>  
<text x="362" y="142" fill="currentColor">expected utility 105</text>  
<text x="362" y="200" fill="currentColor">red gap: risk premium 2,025</text>  
<text x="90" y="80" fill="`#3b82f6`">blue: utility of sure amounts</text>  
<text x="90" y="98" fill="`#d97706`">orange: mixes of lose and win</text>  
<text x="304" y="326" text-anchor="end" fill="currentColor">CE 11,025</text>  
<text x="356" y="326" fill="currentColor">EV 13,050</text>  
<text x="70" y="326" text-anchor="middle" fill="currentColor">0</text>  
<text x="502" y="326" text-anchor="middle" fill="currentColor">20,000</text>  
<text x="62" y="226" text-anchor="end" fill="currentColor">50</text>  
<text x="62" y="139" text-anchor="end" fill="currentColor">100</text>  
<text x="62" y="51" text-anchor="end" fill="currentColor">150</text>  
<text x="345" y="348" text-anchor="middle" fill="currentColor">final wealth (dollars)</text>  
<text x="22" y="170" text-anchor="middle" transform="rotate(-90 22 170)" fill="currentColor">utility</text>  
</svg>

The curve bends over, so the straight line runs **below** it. The gamble's average score (105) is therefore less than the score of its average money ($\sqrt{13{,}050} \approx 114$). This bend produces risk aversion.

#### Step 4: The rule that stays the same

For any choice with outcomes $x_1, x_2, \dots$ and probabilities $p_1, p_2, \dots$:

$$
\text{Expected utility} = p_1 \times U(x_1) + p_2 \times U(x_2) + \dots
$$

Choose the option with the highest result. To translate a result back into money, find the sure amount with that same utility. That is the certainty equivalent. For a square-root score, you square the expected utility.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: one tree, three rankings

**1. Write final wealth at each leaf.** Why: utility here describes where Ana ends up, not the gain or loss alone.

**2. Score every leaf, then average.** Why: scoring after averaging would erase the effect of the bend.

- Keep: $\sqrt{10{,}000} = 100$
- Steady: $0.5 \times 130 + 0.5 \times 90 = 110$
- Bold: $0.5 \times 150 + 0.5 \times 60 = 105$

**3. Convert back to money.** Why: "110 points" is hard to interpret. Squaring gives certainty equivalents of 10,000, 12,100 and 11,025.

**4. Find the expected values.** Why: this shows what the money average alone would recommend.

- Keep: 10,000
- Steady: $0.5 \times 16{,}900 + 0.5 \times 8{,}100 = 12{,}500$
- Bold: $0.5 \times 22{,}500 + 0.5 \times 3{,}600 = 13{,}050$

**5. Find the growth factors.** Why: this asks what happens to one person who repeats the same proportional gamble, rolling all wealth forward each time.

- Keep: 1.00
- Steady: $\sqrt{1.69 \times 0.81} = 1.17$
- Bold: $\sqrt{2.25 \times 0.36} = 0.90$

| Ranking rule | First | Second | Third |
| --- | --- | --- | --- |
| Expected value | Bold | Steady | Keep |
| Expected utility (square root) | Steady | Bold | Keep |
| Growth factor | Steady | Keep | Bold |

Square-root utility puts Bold above Keep. Yet repeating Bold shrinks the typical path by 10% per round. **Expected utility is still an average across possible worlds. It does not by itself protect one path through time.**

After 10 rounds of Bold, the mean wealth is about 143,000 dollars, while the median is only about 3,500.

#### Revisit: how much to stake

A fair coin pays 2 dollars of profit per dollar staked on a win, and loses the stake otherwise. You stake a fraction of your wealth. Utility is the square root of the final wealth multiple.

| Fraction staked | Expected wealth multiple | Expected utility | Growth factor |
| --- | --- | --- | --- |
| 0 | 1.000 | 1.000 | 1.000 |
| 0.25 | 1.125 | 1.045 | **1.061** |
| 0.50 | 1.250 | **1.061** | 1.000 |
| 0.75 | 1.375 | 1.041 | 0.791 |
| 1.00 | **1.500** | 0.866 | 0.000 |

Read down each column separately. Expected value picks all-in. Square-root utility picks one half. Growth picks one quarter, the Kelly fraction. Here the square-root chooser stakes twice Kelly and gets no long-run growth.

#### Misconception repair: "Utility is just money under another name"

This is false, and three tests show it.

1. **Proportion:** doubling Ana's money from 10,000 to 20,000 raises utility only from 100 to about 141.
2. **Order of steps:** the utility of Bold's average money is about 114, but Bold's average utility is 105.
3. **Units:** utility points are not dollars. Multiplying every score by 10, or adding 50 to every score, leaves the ranking unchanged. Squaring the scores changes their shape, turning them back into money and restoring the expected-value ranking.

#### Where a stated utility table comes from

A utility curve need not be a square root. A decision maker can state one. Set the worst outcome to 0 and the best to 100. Then ask which chance of the best (otherwise the worst) feels equal to a sure middle amount.

A bakery owner says a sure 50 thousand dollars equals a 70% chance of 200 thousand, otherwise nothing. So her utility for 50 thousand is 70. Repeating this question gives her table:

| Final wealth (thousands of dollars) | 0 | 20 | 40 | 50 | 100 | 200 |
| --- | --- | --- | --- | --- | --- | --- |
| Utility | 0 | 40 | 62 | 70 | 90 | 100 |

> [!question] Faded Step: the bakery  
> She has 50 thousand and three options.
>
| Option | Final wealth | Expected value | Expected utility | Growth factor |
| --- | --- | --- | --- | --- |
| Stay | 50 for sure | 50 | 70 | 1.00 |
| Refit | 100 or 40, each 0.5 | 70 | 76 | 1.26 |
| Expand | 200 with 0.8, or 0 with 0.2 | ? | ? | ? |
>
> Fill in Expand. Give all three rankings and explain any disagreement.

> [!check]- Answer & Why
>
> - Expected value: $0.8 \times 200 + 0.2 \times 0 = 160$
> - Expected utility: $0.8 \times 100 + 0.2 \times 0 = 80$
> - Growth factor: **0**, because repeating it keeps exposing all her wealth to a zero multiplier.
>
> Expected value and expected utility both rank **Expand > Refit > Stay**. Growth ranks **Refit > Stay > Expand**.
>
> **Why:** the table gives losing everything a finite score of 0, so an 80% chance of 100 points can outweigh it. But zero wealth is an absorbing state: she cannot bet her way back. If she repeated Expand 10 times, her survival probability would be $0.8^{10} \approx 11\%$.
>
> Diminishing value of money therefore does **not** guarantee that ruin is rejected.

> [!question] Calibration Check: is 0.8 earned?  
> The owner is "80% sure" Expand will succeed. In a record of 20 similar forecasts she made with 80% confidence, 13 came true. Use 13 out of 20 as a test value. What happens to the expected-utility ranking?

> [!check]- Answer & Why  
> The hit rate is $13/20 = 0.65$, so Expand's expected utility is $0.65 \times 100 = 65$. The ranking becomes **Refit (76) > Stay (70) > Expand (65)**.
>
> **Why:** confidence is not accuracy. Expected utility uses whatever probability you give it and cannot detect a calibration gap. Twenty forecasts is a small sample, so 0.65 is a rough test value rather than a settled probability. It is enough to show that the ranking depends heavily on the 0.8.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Bold has a higher expected value than Steady but a lower expected utility. Explain why by comparing their winning branches and their losing branches.

> [!check]- Answer & Why
>
> - **Winning branch:** Bold ends 5,600 dollars higher than Steady, which adds 20 points (150 instead of 130).
> - **Losing branch:** Bold ends 4,500 dollars lower, which costs 30 points (60 instead of 90).
>
> With equal probabilities, Bold gains more money than it gives up but loses more utility than it gains. The cause is the diminishing value of money: dollars lost lower down the curve carry more points than dollars added higher up.

> [!question] Transfer: a policy memo  
> A health office must keep clinics open through one storm season. Its stated utility table is:
>
| Clinics open | 0 | 6 | 8 | 10 |
| --- | --- | --- | --- | --- |
| Utility | 0 | 70 | 90 | 100 |
>
> Plan A keeps 8 open for sure. Plan B keeps 10 open with probability 0.55 and 6 open with probability 0.45.
>
> The memo says: "Choose B. It averages more clinics, and utility is only the clinic count renamed." Evaluate this. Can you also rank the plans by growth rate?

> [!check]- Answer & Why  
> **Expected clinics:** A gives 8. B gives $0.55 \times 10 + 0.45 \times 6 = 8.2$. B ranks first.
>
> **Expected utility:** A gives 90. B gives $0.55 \times 100 + 0.45 \times 70 = 86.5$. A ranks first.
>
> The memo's claim is wrong. Under this table, going from 8 clinics down to 6 costs 20 points, while going from 8 up to 10 adds only 10. Utility records that difference, and a clinic count does not. B's certainty equivalent lies between 6 and 8 clinics.
>
> **Growth rate:** nothing here supports that ranking. The memo describes one season, not a quantity that is multiplied forward round after round. To use growth, you would need to know how one season's result compounds into the next.
>
> The verdict for A rests on the stated table and probabilities, so both deserve checking.

### Retention Anchors

**Core primitives**

- **Utility of an outcome:** what that outcome is worth to a particular decision maker, on a score scale.
- **Expected utility:** score each outcome, weight by probability, then add.
- **Diminishing value of money:** equal extra amounts add less utility as wealth rises.

**Causal edges**

- Diminishing value → losses weigh more than equal-sized gains → certainty equivalent below expected value.
- A different utility table → possibly a different ranking from the same money and probabilities.
- Score before averaging. Averaging money first removes the effect you are trying to measure.

**Three questions, three rankings**

| Rule | Question it answers |
| --- | --- |
| Expected value | Which has the highest average amount? |
| Expected utility | Which has the highest average worth to this decision maker? |
| Growth factor | Which grows one repeatedly exposed path fastest? |

**Boundary conditions**

- A high expected utility can still include ruin. Check zero branches and repeated exposure separately.
- Growth ranking applies when results compound.
- A utility table belongs to the person or organization that stated it.
- The calculation inherits your errors. A confident probability can be poorly calibrated, and assuming a bell-shaped pattern can understate extreme outcomes when the tail is fat.
