## What Is Information Worth?

### Advance Organizer

**Goal.** Work out the most you should pay for a study or test before you make a choice.

**Use this when** someone proposes to research, test, inspect, forecast or hire an expert before deciding.

**You need two earlier tools:**

- **Rolling back a tree:** work from the leaves toward the start. At a chance node, take the probability-weighted average. At a decision node, keep the best choice.
- **Bayes' rule:** after a result comes in, the updated chance of a state is the share of all cases with that result that are truly in that state.

**The running case** (money in thousands of dollars). A company can **launch** a product or **hold**.

- Launching has a 0.40 chance of success, with a net payoff of +500.
- It has a 0.60 chance of failure, with a net payoff of −200.
- Holding pays 0.

The expected value (EV) of launching is $0.40(500) + 0.60(-200) = 80$. Since 80 beats 0, the company would launch today.

> [!question] Entry Prediction  
> A customer survey costs $10k. In past records it came back "keen" for 60% of products that later succeeded, and for only 45% of those that failed. So it does tell you something.
>
> Is it worth more than $10k, less than $10k but above zero, or nothing? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **It is worth nothing here.** Picture 100 such products.
>
| Truth | "Keen" | "Not keen" | Total |
| --- | --- | --- | --- |
| Succeeds | 24 | 16 | 40 |
| Fails | 27 | 33 | 60 |
| Total | 51 | 49 | 100 |
>
> After "keen", the chance of success is $24/51 \approx 0.47$. After "not keen", it is $16/49 \approx 0.33$.
>
> Launching pays when $500p - 200(1-p) > 0$, so when $p > 2/7 \approx 0.29$. Both updated chances are above that, so you launch either way. Your expected value stays at 80, and paying the fee lowers it to 70.
>
> The tempting reasoning is "it changes my beliefs, so it has value." A change in belief earns money only if it changes what you **do**.

### Conceptual Why + Worked Example

#### Why comparing two trees works

A study changes the **order of events**.

- **Without it:** you choose first, then learn what happens.
- **With it:** you see a result first, then choose.

So build both trees and roll both back. The difference between them is what seeing the result adds.

$$
\text{value of information} = \text{EV when you choose after the result} - \text{EV when you choose now}
$$

Three terms name the pieces:

- **Value of perfect information:** this difference when the result reveals the truth with no errors.
- **Value of imperfect information:** this difference when the result can be wrong.
- **Decision relevance:** information is decision-relevant if at least one of its possible results would change your choice.

#### Step 1: Find the value of choosing now

This is the launch tree above: **80**.

*Why:* this is what you get for free. A study earns credit only for what it adds beyond this.

#### Step 2: Find the ceiling with a perfect test

Imagine a test that is never wrong. It says "success" 40% of the time, and you launch for +500. It says "failure" 60% of the time, and you hold for 0.

$$
0.40(500) + 0.60(0) = 200
$$

$$
\text{value of perfect information} = 200 - 80 = 120
$$

*Why:* no real study of the same question, with the same timing and payoffs, can beat knowing the answer. If a study costs more than 120, you can reject it without further work.

#### Step 3: Update the chances for each result

Now take a real market study. Its track record shows:

- Detection rate: it says "positive" for 0.80 of products that succeed.
- False-alarm rate: it says "positive" for 0.30 of products that fail.

| Truth (per 100) | Positive | Negative | Total |
| --- | --- | --- | --- |
| Succeeds | 32 | 8 | 40 |
| Fails | 18 | 42 | 60 |
| Total | 50 | 50 | 100 |

The chance of success is $32/50 = 0.64$ after a positive and $8/50 = 0.16$ after a negative.

*Why:* at the moment of choosing, you know the result but not the truth. You need the chance of success **given what you saw**. As you found when asking how many alarms are real, a "positive" can be false: here 18 of 50 are.

*Check:* $0.50(0.64) + 0.50(0.16) = 0.40$. The updated chances, weighted by how often each result appears, must average back to the prior (your starting chance).

#### Step 4: Choose again after each result

- **Positive:** launch is $0.64(500) + 0.36(-200) = 248$. This beats 0, so **launch**.
- **Negative:** launch is $0.16(500) + 0.84(-200) = -88$. This loses to 0, so **hold**.

*Why:* each result puts you at a different decision node, and each node gets its own best choice.

#### Step 5: Average over the results and subtract

$$
0.50(248) + 0.50(0) = 124
$$

$$
\text{value of this study} = 124 - 80 = 44
$$

*Why:* you do not yet know which result you will get, so you weight each by its chance. Pay **at most $44k**. A $30k fee is worth paying (net 94, against 80). A $60k fee is not (net 64).

```mermaid
flowchart LR
    subgraph NOW["Without the study: worth 80"]
        D0["Choose now"] -->|launch| C0(("EV 80"))
        D0 -->|hold| H0(["0"])
        C0 -->|success 0.40| W0(["+500"])
        C0 -->|failure 0.60| F0(["-200"])
    end
    subgraph STUDY["With the study: worth 124"]
        C1(("Result<br/>EV 124")) -->|positive 0.50| D1["Choose: launch"]
        C1 -->|negative 0.50| D2["Choose: hold"]
        D1 -->|launch| C2(("EV 248"))
        D1 -->|hold| H1(["0"])
        C2 -->|success 0.64| W1(["+500"])
        C2 -->|failure 0.36| F1(["-200"])
        D2 -->|launch| C3(("EV -88"))
        D2 -->|hold| H2(["0"])
        C3 -->|success 0.16| W2(["+500"])
        C3 -->|failure 0.84| F2(["-200"])
    end
```

*Rectangles are decisions, circles are chance events, and rounded ends are payoffs.*

#### Where the value comes from

A positive result leaves you doing what you would have done anyway. All the value comes from the negative branch, where you switch from launch to hold and avoid an expected loss of 88:

$$
0.50 \times 88 = 44
$$

This connects to **flip points**, the value of a number at which your choice changes. Here the flip point is a success chance of 0.29. A study has value when some result can carry you across it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 205" role="img" style="max-width:100%;height:auto">  
<title>Market study results straddle the flip point; weak survey results do not (svg_diagram)</title>  
<line x1="202.9" y1="28" x2="202.9" y2="175" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
<text x="202.9" y="18" text-anchor="middle" font-size="13" fill="currentColor">flip point 0.29</text>  
<text x="130" y="40" text-anchor="middle" font-size="13" fill="currentColor">← hold</text>  
<text x="290" y="40" text-anchor="middle" font-size="13" fill="currentColor">launch →</text>  
<text x="60" y="66" font-size="13" font-weight="bold" fill="currentColor">Market study</text>  
<line x1="60" y1="80" x2="560" y2="80" stroke="currentColor" />  
<circle cx="140" cy="80" r="6" fill="currentColor" />  
<circle cx="260" cy="80" r="6" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="380" cy="80" r="6" fill="currentColor" />  
<text x="140" y="101" text-anchor="middle" font-size="12" fill="currentColor">negative 0.16</text>  
<text x="260" y="101" text-anchor="middle" font-size="12" fill="currentColor">prior 0.40</text>  
<text x="380" y="101" text-anchor="middle" font-size="12" fill="currentColor">positive 0.64</text>  
<text x="60" y="131" font-size="13" font-weight="bold" fill="currentColor">Weak survey</text>  
<line x1="60" y1="145" x2="560" y2="145" stroke="currentColor" />  
<circle cx="223" cy="145" r="6" fill="currentColor" />  
<circle cx="260" cy="145" r="6" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="295" cy="145" r="6" fill="currentColor" />  
<text x="210" y="166" font-size="12" fill="currentColor">not keen 0.33</text>  
<text x="300" y="132" text-anchor="middle" font-size="12" fill="currentColor">keen 0.47</text>  
<text x="60" y="195" text-anchor="middle" font-size="12" fill="currentColor">0</text>  
<text x="560" y="195" text-anchor="middle" font-size="12" fill="currentColor">1</text>  
<text x="310" y="195" text-anchor="middle" font-size="12" fill="currentColor">chance of success</text>  
</svg>

*Filled dots are updated chances; hollow dots are the prior. Only the market study reaches the other side of the line.*

### Faded Example

An organiser can rent a tent for $2,000, which fully protects an outdoor event. Without it, rain causes a $10,000 loss. The chance of rain is 0.30. A forecast says "rain" on 0.90 of rainy days and on 0.20 of dry days.

**Step 1 (done).** Choosing now: renting gives −2,000. Skipping the tent gives $0.30(-10{,}000) = -3{,}000$. Rent: **−2,000**.

**Step 2 (done).** With a perfect forecast you rent only when rain is coming: $0.30(-2{,}000) + 0.70(0) = -600$. The ceiling is $-600 - (-2{,}000) = 1{,}400$.

> [!question] Your Turn: Steps 3 to 5  
> 3. Per 100 days, how often does the forecast say "rain" and "dry"? What is the chance of rain after each?  
> 4. What do you do after each result?  
> 5. What is the most you should pay for the forecast?

> [!check]- Answer & Why  
> **Step 3.** Of 30 rainy days, 27 are forecast "rain" and 3 "dry". Of 70 dry days, 14 are forecast "rain" and 56 "dry".  
> So "rain" appears 41 times, with a rain chance of $27/41 \approx 0.66$. "Dry" appears 59 times, with a rain chance of $3/59 \approx 0.05$.
>
> **Step 4.** The flip point is where $10{,}000p = 2{,}000$, so $p = 0.20$.  
> After "rain", rent (−2,000). After "dry", skip the tent: $(3/59)(-10{,}000) \approx -508$.
>
> **Step 5.** $0.41(-2{,}000) + 0.59(-508) \approx -1{,}120$. The value is $-1{,}120 - (-2{,}000) = 880$. Pay at most **$880**.
>
> **Why:** both payoffs are costs, but the rule is unchanged: subtract "choose now" from "choose after". The value is positive because "dry" moves you below the flip point and you stop renting. It is below 1,400 because the forecast makes mistakes.

### Boundary Conditions & Failure Modes

"More information is always worth getting" is false. Information that costs nothing, causes no delay and is used correctly cannot lower your expected value, because you could ignore it. It can still add exactly zero, and real information often has costs.

#### Fees and delay

If waiting for a study lets a rival move first, the payoffs in the with-study tree must shrink. Compare that smaller tree, minus the fee, with choosing now.

#### Ruin changes the flip point

Expected value is an average across many imagined companies. One company lives through one sequence over time. If it has only $150k, a 200 loss ends it, and ruin is an absorbing state with no next round.

A cautious owner should then use expected utility, which often demands a higher success chance before launching. If the flip point rose to 0.35, the weak survey's "not keen" result (0.33) would cross it, and the survey would have value. To price it, subtract the fee from every with-survey payoff and compare expected utilities.

#### Confidence is not accuracy

A consultant who is "90% confident" in a method has not shown a 0.90 detection rate. Take both error rates from resolved past cases. If the market study's true rates were 0.60 and 0.45, its value would fall from 44 to **0**, since it would be the weak survey.

#### Extreme losses

One number for "failure" can hide a fat tail, where rare huge losses dominate the average. A bell-curve assumption or a short record can badly understate it.

Suppose the average failure loss is really 400. Launching now has EV $200 - 240 = -40$, so you would hold. After "keen", launching is worth about $+24$, so the weak survey now changes your choice. It is worth $0.51 \times 24 \approx 12$. **Value depends on the information and the decision together**, so test your payoff numbers.

#### Overlap and luck

A second study built on the same customers is not independent evidence. Counting it as fresh double counts.

Value is also an average computed *before* the result. After a positive market study, the launch still fails 36% of the time. A bad outcome alone does not show that buying the study or launching was a bad decision.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Drill or hold  
> Drilling finds gas with chance 0.25, for a net +$800k. A dry hole nets −$200k. Holding pays 0. A seismic test reads positive on 0.80 of gas sites and on 0.20 of dry sites. It costs $90k and causes no delay. Judge by expected value. Do you buy it?

> [!check]- Answer & Why  
> **Choose now:** $0.25(800) + 0.75(-200) = 50$, so drill.
>
> **Ceiling:** $0.25(800) - 50 = 150$. The fee of 90 is below this, so keep going.
>
> **Update, per 100 sites:**
>
> - Positive: 20 gas and 15 dry, so the chance of gas is $20/35 \approx 0.57$. Drilling is worth about $+371$.
> - Negative: 5 gas and 60 dry, so the chance of gas is $5/65 \approx 0.08$. Drilling is worth about $-123$, so hold.
>
> **With the test:** $0.35(371) + 0.65(0) = 130$. Its value is $130 - 50 = 80$.
>
> **Do not buy**, because $80 < 90$. Drill without testing.
>
> **Why:** the test is decision-relevant and valuable, but not valuable enough. The ceiling of 150 can only rule studies *out*. Passing it does not justify a purchase.

> [!question] Transfer: Two versions of a memo  
> A memo asks for $40k to learn whether a rival will enter a town before your firm opens a branch there. The rival's chance of entering is 0.50. Opening nets +$300k if the rival stays out. Not opening pays 0.
>
> **Version A:** if the rival enters, opening still nets +$50k.  
> **Version B:** if the rival enters, opening nets −$100k. The report is right 90% of the time, whether the rival will enter or not.
>
> Approve the spending in each version?

> [!check]- Answer & Why  
> **Version A: reject.** Opening beats holding whether or not the rival enters, so holding is a dominated option. No report on this question, even a perfect one, can change the choice. Its value is 0.
>
> **Version B: reject, for a different reason.**
>
> - Opening now is worth $0.5(-100) + 0.5(300) = 100$.
> - The report says "enter" half the time. The rival chance is then 0.90, opening is worth −60, and you hold.
> - It says "stay out" half the time. The rival chance is then 0.10, and opening is worth 260.
> - With the report: $0.5(0) + 0.5(260) = 130$.
>
> The value is 30, below the 40 fee. A perfect report would be worth $150 - 100 = 50$, so a fee above 30 could be justified only by a more accurate report.
>
> **Why:** A fails on decision relevance. B passes that test but fails on price. These are two separate checks.

### Retention Anchors

**Decision trigger.** When you hear "let's study it first", ask: *Which result would make us act differently?*

**Procedure:**

1. Roll back the tree for choosing now.
2. Find the perfect-information ceiling.
3. Update the chances for each possible result.
4. Choose again after each result.
5. Average, subtract step 1, then compare with the fee.

**Invariants** (judging by expected value, before fees, with no delay):

- $0 \le$ value of imperfect information $\le$ value of perfect information.
- Updated chances, weighted by how often each result appears, average back to the prior.
- If every result leads to the same choice as before, the value is zero.

**Error traps:**

- Treating "it changes my belief" as "it has value".
- Paying up to the perfect-information ceiling for an imperfect study.
- Using the detection rate as the updated chance.
- Trusting stated confidence in place of a track record.
- Applying plain expected value when one branch ruins you.
