## Audit an Industrial Policy, Unaided

### Advance Organizer

**Goal.** Given an industrial policy you have never seen, judge two things: whether its design makes sense, and whether the evidence shows it paid off.

An **industrial policy** is a government effort to grow particular industries, using tools such as tariffs, cheap loans, tax breaks or training.

**Refreshers**

- **Tariffs are taxes:** a tariff is a tax on imports, and much of it can land on buyers at home through higher prices.
- **Capture and exit:** supported firms lobby to keep their support, so a policy needs a believable way to stop.
- **Subsidy audit:** ask who really gains, what extra activity was bought, and at what cost. This is also "Compared to what?" again.
- **Binding constraint:** ask which shortage actually holds growth back before choosing a cure.

**When to use this procedure.** Use it when someone says a policy will build an industry, or has built one.

| Step | Question to ask | A good answer looks like |
| --- | --- | --- |
| 1. **Failure** | What gain do private buyers and sellers miss on their own? (a **market failure**) | A named one: skills that spill over to other firms, or investments that only pay if made together |
| 2. **Instrument** | Does the tool act on that failure? | It rewards the missing activity, with few side costs |
| 3. **Condition** | What must firms achieve, and when does support stop? | A measurable test, an end date and a believable exit |
| 4. **Comparison** | What happened to similar places or firms that got less? | A fair comparison group |
| 5. **Ledger** | Did the country gain more than it gave up? | Gains and costs both counted, in today's money |

Steps 1–3 are the **failure–instrument–condition design test**. You can run it before any results exist.

> [!question] Entry Prediction  
> A minister says: "We put a tariff on imported steel. Home steel output then rose 50%. The policy paid off."  
> Name **two** separate things missing from this argument.

> [!check]- Answer & Why  
> **1. A comparison.** Output might have risen anyway, for example because of a building boom. The 50% is the total change, not the change the tariff caused.
>
> **2. A cost count.** Even if the tariff caused all 50%, steel buyers may pay more, carmakers and builders face higher costs, and workers and machines were pulled from other uses.
>
> Fixing the first problem does not fix the second.

### Conceptual Why + Worked Example

#### The scene: cotton thread in wartime France

Around 1803, British firms led the world in spinning cotton thread by machine. During the Napoleonic Wars, a blockade disrupted British trade with the French Empire. It worked unevenly. Napoleon's control on land made it bite in the north, while British bases and Spain's 1808 uprising left southern routes more open. [e.u-tokyo.ac.jp](https://www.cirje.e.u-tokyo.ac.jp/research/workshops/emf/paper2015/emf0217.pdf)

So some French districts were suddenly shielded from British thread much more than others. Economist Réka Juhász studied what happened next.

#### Why this comparison is informative

A **natural experiment** is an accident of history that splits similar places into more-exposed and less-exposed groups, although nobody set up a trial. A **natural-experiment comparison** uses that split.

The key is *why* a place was protected. If officials protect the districts they expect to boom, later growth may reflect their good guess. Here, war geography did the sorting.

The arithmetic is called **difference-in-differences**:

$$
\text{Effect} = (\text{change in more-protected}) - (\text{change in less-protected})
$$

The second bracket stands in for what would have happened to the first group without the extra protection.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 320" width="100%" role="img" aria-label="Difference-in-differences with invented numbers. The more protected group rises from 30 to 90. The more exposed group rises from 40 to 55. Without the shock the protected group would have reached 45, so the gap is 45." font-family="sans-serif" font-size="12" fill="currentColor">  
<title>Difference-in-differences, invented numbers (svg_diagram)</title>  
<text x="20" y="22" font-size="14">Spindles per 1,000 people, invented numbers (svg_diagram)</text>  
<line x1="100" y1="270" x2="420" y2="270" stroke="currentColor" stroke-width="1" />  
<line x1="100" y1="204" x2="420" y2="72" stroke="currentColor" stroke-width="3" />  
<line x1="100" y1="182" x2="420" y2="149" stroke="currentColor" stroke-width="1.5" />  
<line x1="100" y1="204" x2="420" y2="171" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 5" />  
<line x1="408" y1="77" x2="408" y2="170" stroke="currentColor" stroke-width="1" />  
<line x1="402" y1="77" x2="414" y2="77" stroke="currentColor" />  
<line x1="402" y1="170" x2="414" y2="170" stroke="currentColor" />  
<text x="398" y="127" text-anchor="end" font-size="14">Effect = 45</text>  
<text x="92" y="208" text-anchor="end">30</text>  
<text x="92" y="186" text-anchor="end">40</text>  
<text x="428" y="76">More protected: 90</text>  
<text x="428" y="153">More exposed: 55</text>  
<text x="428" y="175">Protected, no shock: 45</text>  
<text x="100" y="292" text-anchor="middle">1803</text>  
<text x="420" y="292" text-anchor="middle">1812</text>  
</svg>

The protected group rose by 60 and the exposed group by 15, so the effect is $60 - 15 = 45$. The groups may start at different levels. The method needs them to have been likely to *change* alike without the shock.

#### Run all five steps

**Step 1, failure.** A plausible one is **learning-by-doing spillovers**: mills get better by operating machines, and the know-how spreads to other firms. *Why this step:* if each mill kept all the gains, investors would have a reason to pay for the learning themselves.

**Step 2, instrument.** A blockade acts like a very steep tariff. It does reward home spinning. It also raises costs for every thread buyer, including weavers. *Why:* a tool can reach the target and still hit many bystanders.

**Step 3, condition.** There was no performance test and no planned exit. This was war, not a designed programme. *Why:* you cannot credit it as a model of good policy design.

**Step 4, comparison.** The real findings:

- Districts that were better shielded added more machine-spinning capacity than exposed ones. [aeaweb](https://www.aeaweb.org/doi/10.1257/aer.20151730)
- France's total count of spindles (the rods that each twist one thread) went from about 380,000 to about 1.4 million. That total is **not** the effect. The effect is the gap between districts. [e.u-tokyo.ac.jp](https://www.cirje.e.u-tokyo.ac.jp/research/workshops/emf/paper2015/emf0217.pdf)
- Wool yarn and leather showed no similar response. This is a **placebo check**: something protection should not move did not move, so a general regional boom is a less likely explanation. [e.u-tokyo.ac.jp](https://www.cirje.e.u-tokyo.ac.jp/research/workshops/emf/paper2015/emf0217.pdf)
- Before the blockade, there was a small difference in trends, which vanished after accounting for market size. Checking earlier **pre-trends** asks whether the groups were already drifting apart. [e.u-tokyo.ac.jp](https://www.cirje.e.u-tokyo.ac.jp/research/workshops/emf/paper2015/emf0217.pdf)
- The advantage lasted. Higher industrial income per person showed up into the later 1800s, then faded. [aeaweb](https://www.aeaweb.org/doi/10.1257/aer.20151730)

**Step 5, ledger.** Here you must separate two claims.

- **Output success:** the targeted activity grew, or became more capable, because of the policy.
- **Net national gain:** everything the country gained exceeds everything it gave up.

$$
\text{Net gain} = PV(\text{gains}) - PV(\text{value destroyed and extra resources used})
$$

$PV$ means present value. A higher price that simply moves money from a French buyer to a French mill is a **transfer**. It matters for who pays, but it is not itself a national loss.

The research above does not hand you this net number. To practise, **invent** one: protection destroys value worth 200 today, and learning yields 500 arriving in 20 years.

| Interest rate | Present value of 500 | Net gain |
| --- | --- | --- |
| 4% | $500 / 1.04^{20} \approx 228$ | $228 - 200 = +28$ |
| 6% | $500 / 1.06^{20} \approx 156$ | $156 - 200 = -44$ |

*Why this step:* the benefit looks two and a half times the cost, yet late gains can be worth less than early losses.

**Verdict.** Output success is supported by a strong comparison. Net national gain is not established by that finding alone. The design was blunt and unconditional.

Two cautions matter. France kept barriers against British goods after 1815, so lasting survival inside France does not by itself prove the mills could match free-trade prices. Juhász also reports export growth, which helps, but stresses that existing skills and an established cotton industry were in place. This is no blanket case for protection. [e.u-tokyo.ac.jp](https://www.cirje.e.u-tokyo.ac.jp/research/workshops/emf/paper2015/emf0217.pdf)

### Faded Example

**Korea's Heavy and Chemical Industry drive, 1973–1979.** Korea targeted steel, nonferrous metals, electronics, machinery, chemicals and shipbuilding. Tools included tax cuts, industrial complexes and government-backed foreign loans that let chosen firms borrow far more cheaply than at home. [nber](https://nber.org/digest-202111/south-koreas-industrial-policy-growth-inefficiency)[nber](https://www.nber.org/digest/202111/south-koreas-industrial-policy-growth-inefficiency)

**Step 1, failure (filled in).** [Inference] Two candidates are learning-by-doing, and **coordination failure**: a shipyard needs local steel, while a steel mill needs local buyers.

**Step 2, instrument (filled in).** Cheap credit lowers the cost of large early investments. It also steers lending toward firms the government picks, which may not be the best users of it.

> [!question] Your turn: Step 3, condition  
> The drive stopped after the president was assassinated in 1979. Does that show the design had a credible exit? [ora.ox.ac.uk](https://ora.ox.ac.uk/objects/uuid:2b8c31bb-7907-49f9-9c16-3ef0627a80be)

> [!check]- Answer & Why  
> **No.** It shows that support ended, not that an exit was built in. An end caused by a political shock differs from a published rule such as "firms that miss the target lose credit."
>
> To finish Step 3 you would need the programme's performance tests, and evidence that failing firms actually lost support. The facts given here do not settle that.

> [!question] Your turn: Step 4, comparison  
> Use invented output indexes. Targeted industries go from 100 to 260. Other manufacturing goes from 100 to 170. What is the estimated effect, and what must you check before believing it?

> [!check]- Answer & Why  
> $(260-100) - (170-100) = 160 - 70 = 90$ index points.
>
> **Check** that the two groups were moving alike before 1973, and that the targets were not chosen because they were already taking off. Also ask whether the policy changed the comparison group, for example by draining its workers or selling it cheaper inputs. Otherwise "other manufacturing" is not a clean picture of life without the policy.

> [!question] Your turn: Step 5, ledger  
> Sort each finding into **output success** or **evidence about net national gain**. Then give one verdict.
>
> - **A. Nathan Lane (2025):** targeted industries expanded and grew more competitive abroad, and industries buying their products benefited. The author makes no claim about net welfare (how much better off people are overall).
> - **B. Kim, Lee and Shin (2021):** individual plants became more productive, but workers, machines and money were spread worse across plants (**misallocation**). Targeted industry-regions as a whole gained no productivity relative to others. Productivity here means output from all inputs combined.
> - **C. Choi and Levchenko:** a model fitted to firm data estimates that without the drive, Korea's welfare would have been 3–4% lower. [arxiv +3](https://arxiv.org/abs/2505.20566v1)

> [!check]- Answer & Why  
> **A is output success.** It is strong evidence that the targeted and linked industries changed, but it does not subtract the programme's costs.
>
> **B is a warning about efficiency.** Faster plant-level productivity did not add up to faster industry-region productivity. It is not a complete national ledger either.
>
> **C is evidence about net gain**, and it points to a positive one. It rests on a model's assumptions. Earlier versions of the same research reported much larger figures, such as 22–31% and 13–21%, so treat the size with care.  
> [nber](https://www.nber.org/system/files/working_papers/w29263/revisions/w29263.rev0.pdf)[conference.nber.org](https://conference.nber.org/conf_papers/f170536.pdf)  
> **Verdict:** output success is well supported. A net national gain is supported by one model-based estimate, while another study finds serious waste inside the targeted sectors. These measure different things, so they do not simply cancel. "Korea proves industrial policy works" claims more than this shows.

### Boundary Conditions & Failure Modes

#### When the comparison breaks

| Problem | What goes wrong | What to do |
| --- | --- | --- |
| Targets were already rising | The gap includes momentum | Compare earlier trends |
| Resources move from comparison to target | The gap overstates the national gain | Check the national total |
| Comparison firms buy cheaper inputs from targets | The gap understates the effect | Trace buyers and suppliers |
| Benefits arrive slowly | Early results look like failure | State what has not yet had time to appear |
| Every similar firm got the policy | No clean comparison exists | Say the causal effect is unknown |

The second row is the sneakiest. If a policy merely moves 10 jobs from industry X to industry Y, the measured gap is $(+10) - (-10) = 20$, while the national gain in jobs is zero.

#### Why one flagship settles nothing

A programme backs several firms. Judge the **whole set**, against its whole cost.

| Invented programme | Firm results (net value) | Total |
| --- | --- | --- |
| Famous collapse | $-50, +20, +20, +20, +20$ | $+30$ |
| Famous champion | $+80, -30, -30, -30, -30$ | $-40$ |

The collapse appears in the programme that gained overall. The champion appears in the one that lost.

#### When a good study does not travel

A sound comparison tells you what happened *there*. Before applying it elsewhere, check that the same failure exists, that skills and suppliers are present, and that the government can actually withdraw support.

#### The procedure as a map

```mermaid
flowchart TD
    A["Policy proposal or record"] --> B["Design test: failure, instrument, condition"]
    B --> C{"Fair comparison available?"}
    C -->|No| D["Causal effect unknown"]
    C -->|Yes| E{"Gap survives the checks?"}
    E -->|No| F["Effect not shown"]
    E -->|Yes| G["Output success"]
    G --> H{"Full ledger counted?"}
    H -->|No| I["Net gain unproven"]
    H -->|Yes, gains exceed costs| J["Net national gain"]
    H -->|Yes, costs exceed gains| K["Net loss despite growth"]
```

A weak design does not prove a loss, and a strong design does not prove a gain. Report design and evidence separately.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the battery programme  
> The invented country of Tavora puts a tariff on imported battery cells and gives cell makers cheap loans. The stated reason is "batteries are the future." There is no end date, and struggling firms get new loans.
>
> **Output index (two equal five-year periods)**
>
|  | Five years before | At start | Five years after |
| --- | --- | --- | --- |
| Battery cells | 70 | 100 | 180 |
| Similar unprotected parts | 90 | 100 | 130 |
>
> **Money (millions, present value unless noted)**
>
> - E-bike makers and other buyers pay 90 more for cells. Of this, 60 goes to cell firms and the government, and 30 is destroyed or wasted in costlier production.
> - The loan subsidy costs the treasury 40. Raising each 1 of public money destroys a further 0.25.
> - The ministry predicts learning gains worth 90, arriving in 10 years. Use 5% interest.
> - A trading partner retaliates against Tavora's wine, destroying 20.
>
> Run all five steps. Who pays, what did the policy cause, and is there a net national gain?

> [!check]- Answer & Why  
> **1. Failure:** none is named. "The future" does not explain why private investors would miss the gain.
>
> **2. Instrument:** the tariff raises costs for industries that *use* cells. Even if learning spillovers exist, this is a broad tool.
>
> **3. Condition:** no test, no end date, and repeat loans. This invites a **soft budget constraint**, where firms expect rescue.
>
> **4. Comparison:** after the start, the gap is $(180-100)-(130-100) = 50$. But cells were already pulling ahead: $(100-70)-(100-90) = 20$. If that earlier difference would have continued, the policy effect is about $50 - 20 = 30$, not 80. That "if" is an assumption.
>
> **5. Ledger:**
>
> - Learning: $90/1.05^{10} \approx 55$
> - Buyer-side loss: 30
> - Cost of raising funds: $40 \times 0.25 = 10$
> - Retaliation: 20
> - Net: $55 - 30 - 10 - 20 = -5$
>
> The 60 and the 40 are transfers, so they are not subtracted again. They still tell you who pays: cell buyers (who may pass some on to their customers) and taxpayers.
>
> **Verdict:** some output effect is plausible, the design is poor, and even the ministry's own learning forecast does not give a net gain. That forecast has not been measured. Leaving out retaliation would wrongly show $+15$.

> [!question] Transfer: a new setting  
> A region gives 12 medical-device firms a shared testing lab and training, costing 8 million. Each firm must win export approval within four years or lose access. Eligibility follows an old postal boundary drawn for unrelated reasons.
>
> Jobs just inside the boundary rose from 400 to 520. Jobs just outside rose from 400 to 480. Investigators find that 15 jobs moved from outside to inside *because of the programme*.
>
> The best-known firm then went bankrupt. The opposition says, "Total failure." The government says, "Inside jobs rose by 120, so total success."
>
> Judge both claims. Find the cost per additional job.

> [!check]- Answer & Why  
> **Design:** there is a plausible shared-investment failure (no single small firm may afford a lab). The tools act on it directly, and there is a test with an exit. This is promising, provided the rule is enforced.
>
> **Comparison:** the boundary may give a natural experiment. The raw gap is $(520-400)-(480-400) = 40$.
>
> **Correct for movement:** the 15 moved jobs raised the inside figure and lowered the outside figure, so they inflate the gap twice. The corrected gap is $40 - 15 - 15 = 10$ jobs.
>
> **Cost per additional job:** $8{,}000{,}000 / 10 = 800{,}000$. The uncorrected figure of 200,000 makes it look four times cheaper.
>
> **The claims:** one bankruptcy does not show total failure, and losing weak firms may be the exit rule working. The rise of 120 does not show success, because most of it also happened outside or was relocation.
>
> **Still needed:** pre-trends on both sides, export and productivity results for all 12 firms, and a valuation of the gains against the cost, including the cost of raising the money. Jobs alone cannot establish a net gain.

### Retention Anchors

**Decision triggers**

- "Output rose after the policy" → Ask: **compared with what?**
- "It will create a new industry" → Ask: **which failure, which tool, what condition?**
- "The programme worked" → Ask: **output success, or net national gain?**
- "Look at what happened to the famous firm" → Ask: **what happened to the whole set?**

**Invariants**

- A total change is not a causal effect.
- A causal effect on the target is not yet a net gain.
- Transfers show who pays. Destroyed value and used-up resources reduce the national total.
- Later gains must be converted to present value.
- Design quality and measured results are separate judgments.

**Error traps**

- Treating targeted-industry growth as proof of payoff.
- Calling a tariff free because no subsidy appears in the budget.
- Trusting a comparison group that the policy itself changed.
- Turning one country, firm or war into a general rule.
