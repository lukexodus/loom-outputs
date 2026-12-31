## Leverage Moves Risk Onto Owners

### Advance Organizer

**Goal.** Work out what owners earn in good and bad cases at different debt levels, then test whether a model charges for the extra risk.

**You already have:** debt is a fixed promise, owners (equity) get what is left, weighted scenarios, and from *Borrowing Into Fragility*, the danger of fixed payments against variable cash.

**Use this when** a deal memo, business case or concession bid says borrowing "boosts returns".

**The case.** A deal team wants to buy a cold-storage business for $100 million. Here is its **operating profit**, the yearly profit before any interest:

| Scenario | Weight | Operating profit | Return on the $100m (ROIC) |
| --- | --- | --- | --- |
| Bad | 25% | $4m | 4% |
| Normal | 50% | $12m | 12% |
| Good | 25% | $20m | 20% |

The memo proposes borrowing $80m at 8\% interest, so owners put in only $20m.

One new measure is needed. **Return on equity (ROE)** is the profit left for owners divided by the money owners put in.

The memo reports:

- Average ROE rises from 12% with no debt to **28%** with debt.
- Owners require 12% a year (what they could earn elsewhere on a purchase made without borrowing).
- A discounted cash flow (DCF) model values the owners' yearly profit at that 12%, giving a gain over their $20m of **$26.67m**.

To keep one effect in view, assume no tax, no growth, profit arrives as cash, the pattern repeats every year, and the loan requires interest only, indefinitely.

> [!question] Entry Prediction  
> Before calculating further: what do owners earn on their $20m in a **bad** year? Is the jump from 12% to 28% free?

> [!check]- Answer & Why  
> Interest is 8% × $80m = $6.4m. A bad year earns $4m, so owners get 4 − 6.4 = **−$2.4m**, which is **−12%** on $20m.
>
> The jump is not free. A business that never loses money at the operating level now produces losses for its owners one year in four (by the stated weights).
>
> A tempting shortcut is "owners put in one fifth, so multiply each return by 5". That gives +20% in the bad year. It fails because lenders are paid their interest before owners get anything.

### Conceptual Why + Worked Example

Borrowing to fund part of a purchase is called **financial leverage**. It changes how the business's profit is shared, in this order:

```mermaid
flowchart TD
    A["Operating profit varies<br/>bad / normal / good"] --> B["Lenders take the same interest<br/>in every case"]
    B --> C["Owners get whatever is left"]
    C --> D["That remainder is divided<br/>by a smaller owner stake"]
    D --> E["Owner return swings more widely"]
    E --> F["Owners require a higher return"]
```

Lenders' payment does not move, so every dollar of good or bad surprise lands on the owners. Fewer owner dollars are there to absorb it.

#### Steps 1 to 3: share out the profit, then divide

Compare three debt levels for the same business.

- **Step 1.** Find interest and owners' money. *Why:* interest is the fixed claim paid first.
- **Step 2.** Subtract interest from operating profit in each scenario. *Why:* owners hold the leftover claim.
- **Step 3.** Divide by owners' money. *Why:* it puts different stakes on a per-dollar basis.

Amounts are in $ millions; scenarios are listed as bad / normal / good.

|  | No debt | $50m debt | $80m debt |
| --- | --- | --- | --- |
| Interest at 8% | 0 | 4 | 6.4 |
| Owners' money | 100 | 50 | 20 |
| Owners' profit | 4 / 12 / 20 | 0 / 8 / 16 | −2.4 / 5.6 / 13.6 |
| **ROE** | 4% / 12% / 20% | 0% / 16% / 32% | −12% / 28% / 68% |

#### Step 4: report the average and the swing together

*Why:* the average alone hides what happens in the bad case. Here **swing** (or spread) means highest ROE minus lowest ROE, measured in **percentage points** (the plain gap between two percentages). This is a different "spread" from ROIC minus required return.

For $80m of debt:

$$
\text{Average} = 0.25(-12\%) + 0.50(28\%) + 0.25(68\%) = 28\%
$$

$$
\text{Swing} = 68\% - (-12\%) = 80 \text{ points}
$$

|  | No debt | $50m debt | $80m debt |
| --- | --- | --- | --- |
| Average ROE | 12% | 16% | 28% |
| Swing | 16 points | 32 points | 80 points |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" width="100%" role="img" aria-label="(svg_diagram) Range of owner return widens as debt rises" fill="currentColor" font-family="sans-serif" font-size="13">  
<title>(svg_diagram) Owner return: range and average by debt level</title>  
<text x="320" y="16" text-anchor="middle" font-weight="bold">Owner return by debt level (svg_diagram)</text>  
<line x1="70" y1="240" x2="600" y2="240" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" />  
<text x="62" y="244" text-anchor="end">0%</text>  
<line x1="170" y1="180" x2="170" y2="228" stroke="currentColor" stroke-width="10" />  
<line x1="340" y1="144" x2="340" y2="240" stroke="currentColor" stroke-width="10" />  
<line x1="510" y1="36" x2="510" y2="276" stroke="currentColor" stroke-width="10" />  
<circle cx="170" cy="204" r="8" fill="`#e8872b`" />  
<circle cx="340" cy="192" r="8" fill="`#e8872b`" />  
<circle cx="510" cy="156" r="8" fill="`#e8872b`" />  
<text x="185" y="184">20%</text>  
<text x="185" y="208">avg 12%</text>  
<text x="185" y="232">4%</text>  
<text x="355" y="148">32%</text>  
<text x="355" y="196">avg 16%</text>  
<text x="355" y="236">0%</text>  
<text x="525" y="41">68%</text>  
<text x="525" y="160">avg 28%</text>  
<text x="525" y="280">−12%</text>  
<text x="170" y="320" text-anchor="middle">No debt</text>  
<text x="340" y="320" text-anchor="middle">50 debt</text>  
<text x="510" y="320" text-anchor="middle">80 debt</text>  
<text x="320" y="348" text-anchor="middle">Bar = bad to good year. Dot = weighted average.</text>  
</svg>

The dot climbs, and the bar stretches with it.

#### Step 5: check the stretch with one ratio

Interest is identical in good and bad years, so it cancels when you subtract one from the other. The gap in owners' profit stays at $16m, but it is spread over fewer owner dollars:

$$
\frac{\text{Swing with debt}}{\text{Swing without debt}} = \frac{\text{Total money}}{\text{Owners' money}}
$$

With $80m of debt, 100 ÷ 20 = 5, and 16 points × 5 = 80 points.

The average follows a matching rule, where $D$ is debt, $E$ is owners' money and $i$ is the interest rate:

$$
\text{ROE} = \text{ROIC} + \frac{D}{E}\,(\text{ROIC} - i)
$$

*Why:* owners keep the business's return on their own money, plus the gap between ROIC and interest on each borrowed dollar. Here, 12 + 4 × (12 − 8) = 28%.

#### Step 6: repair the model

The memo moved to a payoff with five times the swing and kept the required return at 12%. An investor who can earn 12% on the unborrowed version would not accept the stretched version on the same terms. **Owners' required return rises with debt**, because the fair alternative is now a much riskier one.

This unit does not derive how much it rises. Suppose investors say they need 16% at $50m of debt and 30\% at $80m. These are **assumptions**, chosen for illustration.

Because the yearly profit is level and lasts indefinitely, value is average owners' profit ÷ required return. The gain is that value minus owners' money.

| Gain to owners ($m) | No debt | $50m debt | $80m debt |
| --- | --- | --- | --- |
| Memo: always 12% | 12 ÷ 0.12 − 100 = **0** | 8 ÷ 0.12 − 50 = **16.67** | 5.6 ÷ 0.12 − 20 = **26.67** |
| Rate rises: 12%, 16%, 30% | **0** | 8 ÷ 0.16 − 50 = **0** | 5.6 ÷ 0.30 − 20 = **−1.33** |

The memo's $26.67m is precise to two decimals and rests on an unsupported rate. Under these assumptions it becomes a small loss.

**Reverse-solve it:** the gain at $80m of debt is zero when owners require 5.6 ÷ 20 = 28%. So the question to ask the team is, "Why would owners accept this swing for less than 28%?"

This also tests the slogan "debt is always cheaper than equity". The 8% interest is the visible price of debt. A higher requirement on the remaining owners' money is a second price that the slogan leaves out.

### Faded Example

> [!question] Fill the missing steps  
> A toll-bridge concession (the right to run the bridge and collect tolls) costs $200m. Lenders provide $150m at 8%. Use the same simplifying assumptions.
>
| Scenario | Weight | Operating profit | ROIC | Owners' profit | ROE |
| --- | --- | --- | --- | --- | --- |
| Low traffic | 30% | $10m | 5\% | 10 − 12 = −$2m | −4% |
| Base | 50% | $22m | 11% | ? | ? |
| High | 20% | $30m | 15% | ? | ? |
>
> 1. Complete the table.
> 2. Find the average ROE and the swing.
> 3. Check the swing with the money ratio.
> 4. The bidder values owners' profit at 10%, the average ROIC. What gain does it claim, and what required return would erase it?

> [!check]- Answer & Why
>
> 1. Base: 22 − 12 = $10m, so ROE is **20\%**. High: 30 − 12 = $18m, so ROE is **36%**. Owners' money is 200 − 150 = $50m.
> 2. Average: 0.3(−4) + 0.5(20) + 0.2(36) = **16%**. Swing: 36 − (−4) = **40 points**.
> 3. Without debt the swing is 15 − 5 = 10 points. The ratio is 200 ÷ 50 = 4, and 10 × 4 = 40. ✓
> 4. Average owners' profit is 16% × 50 = $8m. At 10\% the value is $80m, a claimed gain of **$30m**. A required return of **16%** erases it.
>
> *Why it matters:* 10% was matched to the unborrowed bridge. Applying it to a claim with four times the swing creates a gain inside the spreadsheet without any change to the bridge or its traffic.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| ROIC is below the interest rate | Borrowing **lowers** ROE | Check each scenario, as well as the average |
| Lenders charge more at higher debt | 8% no longer fits every debt level | Use the rate quoted for each level |
| Interest rises in bad years | The money-ratio check understates the swing | Compute interest scenario by scenario |
| Losses exceed what owners put in | Owners can usually walk away, so lenders or a guarantor take the rest | Trace who pays beyond the owners' stake |
| Heavy debt damages operations | Operating profit is no longer the same across debt levels | Revise the scenarios for each level |
| Returns compound over years | Average yearly return overstates growth: +60% then −40% averages +10%, yet 1.6 × 0.6 = 0.96 | Track the money year by year |

Tax is left out here to isolate one effect, so do not carry that shortcut into a real appraisal.

Also, not every kind of swing need raise the required return equally. That question comes next.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem A: the acquisition pitch  
> A buyer pays $120m for a rival, using $90m of debt at 10%. Operating profit is $3.6m (bad, 25\%), $9.6m (normal, 50%) or $18m (good, 25%). Use the same simplifying assumptions.
>
> The pitch says, "Borrowing doubles our return, from 15% to 30%." Compute ROE with and without debt, the averages and the swings. Give a verdict on the claim.

> [!check]- Answer & Why  
> Interest is $9m and owners' money is $30m.
>
|  | Bad | Normal | Good | Average | Swing |
| --- | --- | --- | --- | --- | --- |
| No debt | 3% | 8% | 15% | 8.5% | 12 points |
| With debt | −18% | 2% | 30% | 4% | 48 points |
>
> **Reject the claim.** It quotes the good case only. Average ROE **falls** from 8.5% to 4% because the business's 8.5% average return is below the 10% interest rate. The swing is four times as wide (120 ÷ 30). Owners get a lower average and more risk, so a sound model cannot justify this borrowing on return grounds.

> [!question] Problem B: "All the risk is private"  
> A rail link built as a public-private partnership (PPP) costs $500m. Private owners put in $50m and lenders provide $450m at 7\%. Operating profit is $15m (bad, 25%), $40m (normal, 50\%) or $55m (good, 25%).
>
> If the concession collapses, the government must repay the lenders and takes back the line. Officials say all traffic risk has moved off the public balance sheet.
>
> Compute owners' returns. Then judge the officials' statement: who bears a long run of bad years?

> [!check]- Answer & Why  
> Interest is $31.5m. Owners' profit is −$16.5m, $8.5m or $23.5m, so ROE is **−33%, 17% or 47%**. The average is **12%**, against 7.5% ROIC. The swing is **80 points**, ten times the unborrowed 8 points.
>
> **The statement is not supported.** Owners carry the first losses, but their stake is only $50m. A bad year leaves a $16.5m gap in interest. Their original money is already in the line, so covering the gap takes fresh cash, which they may refuse to provide. The result can be default, collapse and a public repayment of up to $450m, offset by whatever the returned line is worth to the government.
>
> How this appears in government accounts depends on the accounting rules. The economic exposure exists either way. Ask for the termination terms, the chance of collapse and the value of the line in that case.

### Retention Anchors

**Decision triggers**

- "Leverage boosts returns": ask for ROE in the bad case.
- Debt rises but the owners' discount rate does not: reverse-solve the rate that erases the gain.
- "Risk is transferred": compare the owners' stake with the possible loss, then find who pays the rest.

**Invariants** (when interest is the same in every scenario and the business is unchanged)

- Swing multiplier = total money ÷ owners' money.
- Borrowing raises ROE when ROIC is above the interest rate and lowers it when ROIC is below.

**Error traps**

- Multiplying ROIC by the money ratio and forgetting interest.
- Reporting an average without the worst case.
- Treating a higher ROE as value before raising the required return.
- Trusting decimal places more than the discount-rate assumption.
