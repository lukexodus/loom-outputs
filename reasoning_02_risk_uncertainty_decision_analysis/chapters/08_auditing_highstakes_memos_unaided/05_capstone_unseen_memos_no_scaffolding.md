## Capstone: Unseen Memos, No Scaffolding

### Advance Organizer

**Position.** This is the last unit. Each earlier tool arrived with a label saying which one to use. A real memo (a short written recommendation that asks someone to approve something) has no such label.

**Two skills are new:**

- **Transfer** is using a tool on a problem that looks unlike the one where you learned it. A forecast, a business bet and a public policy can share one underlying structure.
- **Unprompted method selection** is deciding which tools a memo needs when nobody names them, and which it does not need.

**Prerequisite refreshers**

- *Writing a Defensible Verdict:* state the recommendation, the numbers and their sources, the flip points (input values where the answer changes), and the evidence that would change your mind.
- *Choosing Without Trustworthy Odds:* when probabilities cannot be defended, compare choices by their worst case and by their worst regret (how far each falls short of the best choice in hindsight).

All memos and figures below are invented for practice.

> [!question] Entry Prediction  
> Each memo has a favorable calculation behind it. Before computing anything, name the **one check** most likely to overturn each.
>
> - **A (strategic bet):** "Reinvest the whole fund every year. The average return is +17.5% a year."
> - **B (forecast):** "I am 90% sure the supplier will deliver on time, so accepting the order pays on average."
> - **C (policy):** "A flood above our wall is a four-standard-deviation event. Do not raise the wall."

> [!check]- Answer & Why
>
> - **A:** Check the **time average**, meaning what one fund experiences as results multiply year after year. An average across many funds can rise while the typical single fund shrinks.
> - **B:** Check **calibration**, meaning whether this person's "90%" comes true about 90% of the time. A stated confidence is a claim that needs its own evidence.
> - **C:** Check the **tail assumption**. "Four standard deviations" means "very rare" only if floods follow a bell-shaped pattern.
>
> The calculations can be arithmetically correct in all three. The weak point is what each calculation assumes.

---

### Concrete-to-Abstract Model

#### A grounded case

> "We are sure the night-market stall will pay. On average it returns 30% a month. Put next month's rent into it."

This short memo already raises four separate questions.

| Phrase in the memo | Question it should trigger | Tool |
| --- | --- | --- |
| "We are sure" | How often has "sure" been right? | Track record, base rate |
| "On average" | Average across many stalls, or along one person's months? | Time average |
| "Rent" | Can one bad result end the game? | Ruin screen |
| "Put ... into it" | What else could be done, including nothing? | Decision tree |

No phrase says "use Bayes" or "check for ruin." You infer the tool from the **structure**: where the probabilities come from, how outcomes accumulate, and how bad the worst one can be.

#### The structure for any memo

```mermaid
flowchart TD
    A["Unseen memo"] --> B["List every option, including doing nothing"]
    B --> C{"Where does each probability come from?"}
    C -->|"Stated confidence"| D["Check track record and base rate"]
    C -->|"New evidence"| E["Update once per independent clue"]
    C -->|"No defensible source"| F["Payoff table: worst case and regret"]
    D --> G["Expected value of each option"]
    E --> G
    G --> H{"Do results compound, or can one end the game?"}
    F --> H
    H -->|"Yes"| I["Time average, ruin screen, stake size"]
    H -->|"No"| J{"Can one outcome dwarf the typical one?"}
    I --> J
    J -->|"Yes"| K["Rerun with a heavier tail"]
    J -->|"No"| L["Verdict, flip points, rival reading"]
    K --> L
```

#### The invariant

Whatever the memo's subject, a verdict is defensible only if it survives four tests:

1. **Honest inputs:** probabilities rest on records or evidence.
2. **The right average:** it matches how this decision-maker actually receives outcomes.
3. **An honest tail:** rare large outcomes have not been assumed away.
4. **A rival reading:** the strongest opposing conclusion from the same facts has been stated and answered.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: Memo A, the strategic bet

> "Commit our entire 100 M growth fund to the new cold-storage line, and recommit it every year. Success chance is 75%. Success grows the fund by 50%. Failure loses 80%. Expected value is positive. Approve."
>
> **Appendix:** 12 of 20 comparable launches succeeded. Our pilot succeeded. Pilots succeed for 80% of launches that later succeed and 40% of those that later fail. The pilot manager is enthusiastic.

Assume the same chance applies independently each year.

**Step 1. Classify and list options.** The same capital is recommitted, so results multiply. That calls for a time average. The options are: commit all, commit part, or keep the cash. *Why:* the memo offers only "approve," which hides two alternatives.

**Step 2. Audit the 75%.** The base rate is $12/20 = 0.60$, or odds of $1.5$ to $1$. The pilot's likelihood ratio (how much more often this evidence appears when the claim is true) is $0.80/0.40 = 2$.

$$
\text{posterior odds} = 1.5 \times 2 = 3 \quad\Rightarrow\quad p = \tfrac{3}{4} = 0.75
$$

*Why:* the 75% holds up. The manager's enthusiasm comes from the same pilot, so counting it again would be double counting.

**Step 3. Fold back the tree** (compute the average at the chance node).

$$
0.75 \times 150 + 0.25 \times 20 = 117.5 \text{ M}
$$

*Why:* expected value beats holding 100 M. A reader who stops here approves.

**Step 4. Follow one fund through time.** In a typical 8-year run at this success rate, there are 6 successes and 2 failures.

$$
1.5^6 \times 0.2^2 \approx 0.46
$$

The average across all possible funds is $1.175^8 \approx 3.63$. The typical fund loses more than half. *Why:* a few very lucky paths lift the average. Order does not matter, since multiplication gives the same result either way.

**Step 5. Size the stake.** Let part of the fund ride and keep the rest as cash. Over four typical years (3 successes, 1 failure), the yearly growth factor is the fourth root of (success factor)³ × (failure factor).

| Stake each year | Success factor | Failure factor | Average across funds | Typical single fund |
| --- | --- | --- | --- | --- |
| 0% | 1.00 | 1.00 | 1.000 | 1.000 |
| 25% | 1.125 | 0.80 | 1.044 | 1.033 |
| 44% | 1.22 | 0.648 | 1.077 | 1.042 (peak) |
| 100% | 1.50 | 0.20 | 1.175 | 0.906 |

**Average versus typical growth by stake (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" role="img" aria-label="(svg_diagram) Average growth rises in a straight line with stake size, while typical growth peaks near 44 percent and falls below break-even near 78 percent.">  
<title>(svg_diagram) Average versus typical yearly growth by stake</title>  
<line x1="70" y1="300" x2="590" y2="300" stroke="#888" stroke-width="1.5" />  
<line x1="70" y1="40" x2="70" y2="300" stroke="#888" stroke-width="1.5" />  
<line x1="70" y1="202.5" x2="590" y2="202.5" stroke="#888" stroke-width="1" stroke-dasharray="5 5" />  
<line x1="70" y1="202.5" x2="590" y2="60.3" stroke="`#2f7ed8`" stroke-width="3" />  
<polyline points="70,202.5 122,189.6 174,179.5 226,172.5 297.5,168.8 330,169.6 382,175 434,186.2 486,205 538,234 590,278.5" fill="none" stroke="`#d9534f`" stroke-width="3" />  
<circle cx="297.5" cy="168.8" r="5" fill="`#d9534f`" />  
<text x="297.5" y="152" fill="#888" font-size="13" text-anchor="middle">peak near 44%</text>  
<text x="575" y="52" fill="`#2f7ed8`" font-size="13" text-anchor="end">average across funds</text>  
<text x="515" y="275" fill="`#d9534f`" font-size="13" text-anchor="end">typical single fund</text>  
<text x="62" y="207" fill="#888" font-size="12" text-anchor="end">1.00</text>  
<text x="62" y="64" fill="#888" font-size="12" text-anchor="end">1.175</text>  
<text x="70" y="318" fill="#888" font-size="12" text-anchor="middle">0%</text>  
<text x="330" y="318" fill="#888" font-size="12" text-anchor="middle">50%</text>  
<text x="590" y="318" fill="#888" font-size="12" text-anchor="middle">100%</text>  
<text x="330" y="340" fill="#888" font-size="13" text-anchor="middle">share of fund staked each year</text>  
</svg>

Staking more always raises the blue line. The red line rises, peaks, then falls: this is overbetting.

**Step 6. Find the flip points.**

- Expected value turns negative below $p \approx 0.62$. The base rate alone (0.60) would fail, so the pilot carries the case.
- A full stake grows the typical fund only if $p$ is about 0.80 or higher.
- A 25% stake grows it only if $p$ is above about 0.65.

**Step 7. Verdict and rival reading.**

> **Verdict:** Reject the full recommitment. Stake at most 25% a year and re-estimate after each result. Stop if the estimate falls below 0.65.
>
> **Rival:** "The average is +17.5%. Holding back throws money away."
>
> **Answer:** That average is received by someone spread across many small, independent ventures. This is one fund reusing its own capital. If the memo showed genuine spreading across independent bets, the verdict would change.

The 25% sits below the 44% peak on purpose. It gives up little typical growth (1.033 against 1.042) and leaves room for an overestimated $p$.

*Not needed:* a heavy-tail rerun, because the memo caps the yearly loss at 80%. Whether that cap is real is still worth asking.

#### Faded practice 1: Memo B, the forecast

> "I am 90% sure the supplier delivers on time. Accept the order."
>
> **Appendix (thousands):** Accepting earns 40 if delivery is on time and loses 100 if late. A standby supplier can be reserved, giving +30 if on time and −20 if late. Of this forecaster's last 20 "90%" claims, 14 came true. Comparable contracts were on time in 12 of 24 cases.

Given: the options are decline (0), accept, or accept with standby. At the stated 90%, accept is worth $+26$ and standby $+25$.

> [!question] Complete the audit
>
> 1. What is the calibration gap?
> 2. Recompute both options using the forecaster's actual hit rate.
> 3. At what probability does plain accepting overtake standby?
> 4. Write the verdict and answer one rival reading.

> [!check]- Answer & Why
>
> 1. The hit rate is $14/20 = 70\%$, so the gap is $90 - 70 = 20$ points of overconfidence.
> 2. Accept: $0.7 \times 40 - 0.3 \times 100 = -2$. Standby: $0.7 \times 30 - 0.3 \times 20 = +15$.
> 3. Set $40p - 100(1-p) = 30p - 20(1-p)$. This gives $90p = 80$, so $p \approx 0.89$.
> 4. **Verdict:** accept **with** standby. It also stays positive at the 50% base rate $(+5)$, and beats declining whenever $p > 0.40$.
>
> **Rival:** "Twenty claims is a small sample. The true rate could still be near 90%."  
> **Answer:** It is a small, noisy sample. But plain accepting wins only above 89%, and at exactly 90% its advantage is just 1. The possible gain from skipping standby is small and the possible loss is large.
>
> **Why this works:** the forecaster's confidence is replaced by evidence about that confidence, then the choice is tested across the plausible range.

#### Faded practice 2: Memo C, the policy

> "Our wall stops floods up to 4 m. Annual peaks average 2.0 m with a standard deviation of 0.5 m, so exceeding 4 m is a four-standard-deviation event, about 1 year in 31,600. No flood has topped 4 m in 40 years. Do not spend 30 M raising the wall to 6 m."
>
> **Appendix:** A hydrologist's fit to comparable rivers gives a yearly chance of exceeding height $h$ metres of $0.04 \times (3/h)^3$. Overtopping causes 200 M of damage. The planning period is 50 years.

> [!question] Audit it unaided up to the verdict
>
> 1. What does the hydrologist's fit give for 4 m and for 6 m?
> 2. Does the 40-year record separate the two models?
> 3. Build the 50-year cost table for "keep" and "raise" under both models. Ignore that later money is worth less than money now.
> 4. Apply worst case and worst regret, find the flip point, and state the verdict.

> [!check]- Answer & Why  
> **1.** For 4 m: $0.04 \times (3/4)^3 \approx 1.69\%$ a year. For 6 m: $0.04 \times (1/2)^3 = 0.5\%$. The bell model gives about $0.003\%$ for 4 m. This is a **fat tail**: extremes stay far more likely than a bell curve predicts.
>
> **2.** No. Even under the heavier tail, 40 years with no overtopping has probability $(1 - 0.0169)^{40} \approx 0.51$. A clean record is roughly a coin flip.
>
> **3.** Expected 50-year cost in M, including construction:
>
| Choice | Bell model | Heavy tail |
| --- | --- | --- |
| Keep 4 m | 0.3 | 168.75 |
| Raise to 6 m | 30 | 80 |
>
> **4.** Worst cost: keep 168.75, raise 80. Worst regret: keep $168.75 - 80 = 88.75$, raise $30 - 0.3 = 29.7$. Both rules say **raise**.
>
> **Flip point:** raising repays 30 M if it lowers the yearly overtopping chance by at least $30/(200 \times 50) = 0.3$ points. The fit says about 1.19 points, roughly four times the threshold.
>
> **Verdict:** raise the wall. Under the heavy tail, the chance of at least one overtopping in 50 years falls from about 57% to 22%. It does not reach zero, so keep emergency plans.
>
> **Rival:** "The comparison rivers may not resemble ours."  
> **Answer:** That is the right challenge, and it would change the verdict if local evidence showed the drop in yearly risk is below 0.3 points. The bell fit to ordinary years cannot show this.

#### Misconception repair: "Expected value settles every high-stakes decision"

It is tempting because expected value gives one clean number, and for many small, repeated, independent, survivable bets it is an excellent guide. The three memos break it in three different ways.

| Memo | What the first calculation said | What it assumed | Why that failed |
| --- | --- | --- | --- |
| A | Commit everything | The fund receives the average | One compounding path is **non-ergodic**: its time average differs from the average across funds |
| B | Accept the order | 90% confidence means 90% accuracy | The record showed 70% |
| C | Keep the wall | Floods follow a bell curve | The verdict reverses under a heavier tail |

The repair is **not** to discard expected value. You used it in all three. Treat it as one station in the audit: check what goes into it, and whether that average is what the decision-maker will actually live through.

---

### Exit Check (Production & Transfer)

> [!question] Part 1: Causal explanation  
> In your own words, explain how a memo can contain a correct expected-value calculation and still recommend the wrong action. Give three distinct causes.

> [!check]- Answer & Why
>
> - **Wrong average:** results compound along one path, and large losses drag the typical outcome below the average across paths. Ruin, an absorbing state, ends later opportunities altogether.
> - **Wrong probability:** confidence, a neglected base rate or double-counted evidence distorts the input. The arithmetic faithfully passes the error on.
> - **Wrong shape:** a thin-tailed model assigns almost no chance to a large event that a fat-tailed one treats as realistic.
>
> Also valid: an omitted alternative, such as a standby supplier or a partial stake. The best option cannot be chosen if it was never listed.

> [!question] Part 2: Novel memo, no scaffolding  
> Write a full verdict with a rival reading.
>
> > "All 40 farms in our cooperative should plant all their land with a new seed, every season. The vendor, having seen our test plot, is 95% sure of a good season. A good season multiplies a farm's wealth by 1.4 and a bad one by 0.2. The average is strongly positive."
> >
> > **Appendix:** In regional trials, 35 of 50 new varieties did well. Our test plot did well. Test plots do well for 90% of good varieties and 45% of poor ones. Of the vendor's last 20 "95% sure" claims, 15 came true.

> [!check]- Answer & Why  
> **Classification:** a repeated, compounding stake with a doubtful stated confidence and a shared cause. Options are none, part or all of the land.
>
> **Probability:** the prior odds are $35:15 = 7/3$. The test plot's likelihood ratio is $0.90/0.45 = 2$. Posterior odds are $14/3$, so $p = 14/17 \approx 0.82$. Do not add the vendor's claim as a second clue: it follows from seeing the same plot. The vendor's 75% record is a useful stress value.
>
> **Expected value:** $(14 \times 1.4 + 3 \times 0.2)/17 \approx 1.19$. It favors planting.
>
> **Time average:** over 17 typical seasons (14 good, 3 bad), $1.4^{14} \times 0.2^3 \approx 0.89$. Planting everything shrinks the typical farm despite the +19% average.
>
> **Stake:** with one third of the land, the factors are about 1.133 and 0.733. The same 17 seasons multiply wealth by about 2.3. At the stress value of 0.75, $1.133^3 \times 0.733 \approx 1.07$ over four seasons, so it still grows.
>
> **Common cause:** all 40 farms use one seed, so they fail together. Their number provides no pooling.
>
> **Verdict:** plant about one third now, then update on the results. Reduce it if $p$ falls below about 0.71. Plant none below about 0.67, where expected value turns negative. Shrink further if quality is fixed across seasons (one bad variety would fail repeatedly) or if a loss could force a farm to close.
>
> **Rival:** "The vendor is 95% sure, and at 95% planting everything grows the typical farm strongly."  
> **Answer:** The second clause is true, which is why the input matters. The vendor's record supports about 75%, and at 75% a full planting shrinks the typical farm sharply: $1.4^3 \times 0.2 \approx 0.55$ over four seasons.
>
> **Evidence that would change the verdict:** more independent local plots, several seasons of results, or members' land split across varieties that do not fail together.

---

### Retention Anchors

**Core primitives**

- Options, including doing nothing and doing part.
- Probability source: record, base rate, evidence, or none defensible.
- Expected value: the average across possible paths.
- Time average: the typical growth along one compounding path.
- Tail shape: how quickly extreme outcomes become rare.
- Verdict: recommendation, flip points, changing evidence, rival answered.

**Causal edges**

- Results multiply → large losses drag down the typical path → a positive average can accompany shrinkage.
- Larger stake → higher average, but typical growth eventually peaks and falls.
- Unchecked confidence → wrong probability → wrong expected value.
- Thin-tail model → extreme risk understated → protection looks wasteful.
- Shared cause → failures arrive together → more participants do not mean diversification.

**Boundary conditions**

- Expected value is a strong guide when bets are small, numerous, independent and survivable, with trustworthy probabilities.
- A clean record does not show that a rare event is impossible.
- When probabilities cannot be defended, use payoff tables, staged commitment and limits on the downside.
- A growth-optimal stake is only as reliable as the probability behind it.

**One-line recall:** *Who gets this average, where did these odds come from, how bad can it get, and what would the strongest opponent say?*
