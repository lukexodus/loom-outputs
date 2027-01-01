## Discounting the Future, One Year at a Time

### Advance Organizer

**Goal.** By the end, you can take a harm that lies far in the future, work out how much a decision-maker's chosen rate makes it count today, and sort the reasons behind that rate into forecasts and value judgments.

**What you already have**

- **Repeated division:** you can divide a number, then divide the result again, as many times as needed.
- **The dial (ch02.it03):** where to set a decision threshold is a moral choice, because it decides who bears which errors.
- **The long warning (ch04.it01):** some choices made now leave risks to people who cannot speak in today's meeting.

**When this procedure applies.** Use it when costs or benefits arrive at very different times and someone adds them up as though a later amount counts for less: waste storage, climate rules, disease prevention, data that will be kept for decades.

> [!question] Entry Prediction  
> A city report says a cheap waste pit will cause **1,000 serious illnesses 100 years from now**. It then "discounts at 3% a year, as any financial calculation would."
>
> Before calculating, guess how many of today's illnesses those 1,000 are counted as: about 970, about 700, about 50, or less than zero (since 100 years × 3% = 300%)?

> [!check]- Answer & Why  
> **About 52.** The 3% is not taken off the original 1,000 each year. Each year's step works on what is left after the previous step, so the number keeps shrinking but never drops below zero.
>
> Guessing 970 applies only one year. Guessing "less than zero" subtracts when you should divide repeatedly. If 52 surprised you, that surprise matters: a percentage that sounds tiny can almost erase a harm over a century.

---

### Conceptual Why + Worked Example

#### Start with money

Suppose a bank pays 5% **interest**, the extra it adds for leaving your money there. $100 today becomes $105 in a year, and $110.25 in two years.

Now run it backward. How much would you need today to have $105 next year? Divide by 1.05 and you get $100. To have $110.25 in two years, divide by 1.05 twice, and again you get $100.

Two terms name what you just did:

- The **discount rate** is the yearly percentage used to shrink the weight of something for each year it lies in the future.
- The **present value** is the amount today that is counted as equal to that future amount.

In shorthand, where $F$ is the future amount, $r$ is the rate, and $t$ is the number of years:

$$
\text{present value} = \frac{F}{(1+r)^t}
$$

The small raised $t$ means "multiply $t$ copies of $(1+r)$ together." Dividing by that product is the same as dividing $t$ times.

#### Now apply it to illnesses

At 3%, each year means dividing by 1.03. Twenty-five of those steps together amount to dividing by about 2.094. So a century is four divisions:

| Years ahead | Calculation | Counted today as |
| --- | --- | --- |
| 0 | start | 1,000 |
| 25 | 1,000 ÷ 2.094 | about 478 |
| 50 | 478 ÷ 2.094 | about 228 |
| 75 | 228 ÷ 2.094 | about 109 |
| 100 | 109 ÷ 2.094 | **about 52** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 190" width="100%" role="img" aria-label="Bars showing 1,000 illnesses shrinking to 52 over 100 years at 3 percent">  
<title>Shrinking weight of one harm at 3% a year (svg_diagram)</title>  
<g font-family="sans-serif" font-size="13" fill="`#808080`">  
<text x="0" y="18">Weight of 1,000 illnesses at 3% a year (svg_diagram)</text>  
<text x="0" y="48">Now</text><text x="0" y="78">Year 25</text><text x="0" y="108">Year 50</text><text x="0" y="138">Year 75</text><text x="0" y="168">Year 100</text>  
<text x="478" y="48">1,000</text><text x="269" y="78">478</text><text x="169" y="108">228</text><text x="122" y="138">109</text><text x="99" y="168">52</text>  
</g>  
<g fill="`#4a7fc1`">  
<rect x="70" y="35" width="400" height="18" />  
<rect x="70" y="65" width="191" height="18" />  
<rect x="70" y="95" width="91" height="18" />  
<rect x="70" y="125" width="44" height="18" />  
<rect x="70" y="155" width="21" height="18" />  
</g>  
</svg>

At 3%, one illness today is counted as heavily as about **19 illnesses** a century later.

#### The full dilemma

A regional authority must deal with drums of old industrial solvent. The numbers below are invented for practice.

- **Do nothing:** the drums stay in a rusting shed and leak within five years. Everyone rejects this.
- **Pit:** bury them in a lined pit. Engineers forecast failure in 100 years and 1,000 serious kidney illnesses.
- **Vault:** build a sealed vault for $30 million *more* than the pit. No illnesses are forecast.

The authority's rule counts each prevented illness as worth $200,000 and uses a 3% rate.

**Step 1. State the harm, its size, its date, and who bears it.**  
1,000 illnesses, in year 100, borne by residents not yet born.  
*Why:* a single money total can hide that the payers and the sufferers are different people.

**Step 2. Convert, and label the value choice.**  
1,000 × $200,000 = $200 million, in year 100.  
*Why:* this allows comparison with the vault's price. But putting a price on an illness is already a value claim, not a measurement.

**Step 3. Divide at the proposed rate.**  
$200 million ÷ 19.2 = about $10.4 million.  
*Why:* 19.2 is 100 copies of 1.03 multiplied together. Since $10.4 million is less than $30 million, the rule says **pit**.

**Step 4. Turn the dial.**

| Rate | 1,000 illnesses count as | Present value of harm | Rule picks (vault costs $30M) |
| --- | --- | --- | --- |
| 0% | 1,000 | $200M | Vault |
| 1% | about 370 | $74M | Vault |
| 2% | about 138 | $28M | Pit |
| 3% | about 52 | $10M | Pit |
| 7% | about 1 | $0.23M | Pit |

*Why:* the engineering never changed, yet the decision did. It flips at about 1.9%. As with the threshold dial in ch02.it03, someone has to choose the setting, and the choice moves the burden.

#### What is inside the rate?

**Step 5. Unpack the rate into reasons, and test each one.** A single percentage can carry four quite different arguments.

```mermaid
flowchart TD
    R["A proposed yearly rate"] --> Q{"Which reason is inside it?"}
    Q --> A["Later people will be richer"]
    Q --> B["Money set aside now can grow"]
    Q --> C["The harm may never happen"]
    Q --> D["Later counts less just for being later"]
    A --> A2["Forecast plus a value claim about who needs more"]
    B --> B2["Forecast about money, needs a real fund"]
    C --> C2["Forecast, better stated as a chance"]
    D --> D2["Value judgment: pure time preference"]
```

1. **Richer people later.** If later residents will be much richer, a dollar may matter less to them. This needs a forecast (they will be richer) *and* a value claim (priority to the worst off). If they turn out poorer, the argument points the other way. It also fits money better than kidney failure, which wealth may not repair.
2. **Money grows.** $10.4 million invested at 3\% would become about $200 million in a century. So the authority could build the pit, create a fund, and spend less than on the vault. This is a serious argument. It depends on the returns arriving, the fund surviving 100 years of budget pressure, and money being enough to make up for illness.
3. **The harm may not happen.** Perhaps a cure arrives or the site is cleared. Say so directly: "60 chances in 100 that the harm occurs" gives an expected total of 600 illnesses. A chance need not shrink by the same percentage every year, so hiding it inside the rate can mislead.
4. **Later is simply less important.** **Pure time preference** means counting a benefit or harm for less *only because it comes later*, with everything else held the same.

To isolate the fourth, use the stipulation test. Suppose the illness is equally severe, certain to happen, to someone equally well off, and no money could be invested. Only the date differs. If you still count the later illness for less, that is pure time preference.

#### Is pure time preference defensible?

This is a value disagreement, so more data alone will not end it.

- **Against:** a person's date of birth seems as arbitrary a reason as their street address. The economist Frank Ramsey called such discounting "ethically indefensible" in 1928.
- **For:** people may owe more to those near to them, as parents owe more to their own children. Also, if every future person counts fully, the huge number of them might require the living to give up nearly everything.

Experts have set it differently. The 2006 Stern Review on climate change used 0.1% a year for pure time preference, while the economist William Nordhaus used about 1.5%. Over 100 years, those settings alone leave a harm with about 90% or about 23% of its weight.

Governments turn this dial too, though their official rate bundles several reasons together. In 2023 the US budget office set a default rate of 2%, down from 3%, and dropped a 7% rate it had also advised. In early 2025 it rescinded that update and reinstated the 2003 version. [bidenwhitehouse.archives.gov](https://bidenwhitehouse.archives.gov/omb/briefing-room/2023/11/09/biden-harris-administration-releases-final-guidance-to-improve-regulatory-analysis)[resolve.cambridge.org](https://resolve.cambridge.org/core/services/aop-cambridge-core/content/view/86DCFC2C8C99478DEAA5EC58BB67DB39/S2194588825100341a.pdf/comparing-the-draft-and-final-circular-a-4.pdf)

**Step 6. Name the incentive and the missing voice.** The $30 million appears in this year's budget, under officials who must answer for it now. The illnesses appear in no current official's term. Sincere concern for the future does not remove that pull. Someone should be assigned to argue for the later residents, and the rate and its reasons should be published.

**Diagnosis.** "The pit is cheaper" is not a finding of engineering or finance alone. It depends on a price for illness, a rate above about 1.9%, and reasons for that rate that the authority has not yet stated.

---

### Faded Example

A mining company can pay **$25 million now** to seal a waste pond. Otherwise, forecasts say it will cause **600 serious illnesses in 50 years**. Use $200,000 per illness.

The finance officer says: *"We use 5% because that's what our investments earn. Besides, nobody really cares as much about people 50 years out."*

> [!question] Complete steps 3 to 6  
> **Step 1 (done).** 600 illnesses, year 50, borne by future neighbours of the pond.  
> **Step 2 (done).** 600 × $200,000 = $120 million in year 50.  
> **Step 3.** At 5%, 25 years means dividing by 3.39. Find the present value. What does the rule pick?  
> **Step 4.** At 2%, 25 years means dividing by 1.64. Find the present value. What does the rule pick now?  
> **Step 5.** Sort the officer's two reasons. What would each need in order to hold?  
> **Step 6.** Name the incentive problem.

> [!check]- Answer & Why  
> **Step 3.** 120 ÷ 3.39 = 35.4, then 35.4 ÷ 3.39 = **about $10.4 million**. This is below $25 million, so the rule picks leaving the pond. Two divisions are needed because 50 years is two blocks of 25.
>
> **Step 4.** 120 ÷ 1.64 = 73.2, then 73.2 ÷ 1.64 = **about $45 million**. Now the rule picks sealing. The choice depends on the dial.
>
> **Step 5.** "Our investments earn 5%" is a claim about money growing. It helps the future neighbours only if the company actually sets money aside, earns that return, still exists in 50 years, and pays them. "Nobody cares as much" is first a factual claim about people's attitudes. To justify the decision, it needs the unstated premise that such attitudes *should* settle how much others' illnesses count. That is a defence of pure time preference, and it has to be argued.
>
> **Step 6.** The company saves money now, chooses the rate itself, and may be gone when the harm arrives. Accountability is weak, and the power asymmetry is large.

---

### Boundary Conditions & Failure Modes

**The arithmetic cannot choose the rate.** Division tells you what follows *from* a rate. A rule such as "always use 3%" makes decisions consistent, but the value judgment has only moved into the rule.

**A zero pure time preference does not mean a zero discount rate.** You might count all lives equally across time and still discount money because later people are likely to be richer.

**Treating lives differently from money has its own puzzle.** If you shrink future costs but not future health benefits, delaying a health program can always look better, because the cost shrinks while the benefit does not. Each delay then seems to justify another. So "lives are not money" opens the question and does not close it.

**Forecasts can fail in both directions.** Later people may be poorer, the harm may arrive sooner, or the fund may be spent on something else.

**Some losses are not repaid by a fund.** Compensation after kidney failure is different from preventing it. Even a justified choice may leave a moral remainder.

**A low rate does not settle fairness today.** If the vault money would come from a clinic serving very poor residents now, priority to the worst off pulls against spending it on the future. Check the full option set, including who pays.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted problem  
> A health ministry can fund only one program.
>
> - **Program Now** cures 100 people this year.
> - **Program Later** vaccinates children and prevents 300 equally serious illnesses, 40 years from now.
>
> At 3%, ten years means dividing by 1.344. At 1%, ten years means dividing by 1.105.
>
> (a) Which program has the larger present value at each rate?  
> (b) Which reasons for discounting apply here, and which are doubtful?

> [!check]- Answer & Why  
> **(a)** Forty years is four divisions.  
> At 3%: 300 → 223 → 166 → 124 → **about 92**. Program Now (100) wins.  
> At 1%: 300 → 271 → 246 → 222 → **about 201**. Program Later wins.  
> The decision flips at a rate just under 3%.
>
> **(b)** The chance that the vaccine protects for less time than expected, or that a cure appears, is a fair forecast to raise. It is best stated directly as a chance. "Money grows" matters only if funds saved by delaying or switching would really be invested in health. "They will be richer" does little to show that an illness will be less bad.
>
> Pure time preference is especially awkward here: many of the later patients are children alive today. Discounting by date alone would count a child's own illness at 45 for much less than an adult's illness now. A defender would have to say why that is acceptable.
>
> Neither program is free of cost. Choosing Later leaves 100 identifiable people uncured, and that remainder should be acknowledged.

> [!question] 2. Transfer  
> A city plans face-recognition cameras. A consultant reports: *"Theft falls immediately. Possible misuse of the stored face records arises around year 30. Applying the standard 7% rate, that harm is minor, so the case is clearly positive."* Over 30 years at 7%, you divide by about 7.6.
>
> Diagnose the reasoning. Give at least four distinct problems and one better way to proceed.

> [!check]- Answer & Why  
> **What the rate does:** 1 ÷ 7.6 leaves the later harm with about **13%** of its weight.
>
> Strong answers include at least four of these:
>
> - **"Standard" is not "neutral."** A rate used for money does not automatically apply to loss of privacy. The reasons need to be stated.
> - **Chance and date are mixed together.** How likely is misuse? Estimate that separately. Misuse could also start in year 3 through function creep, not year 30.
> - **Money growth has no clear role** unless a real fund exists and money could repair the harm.
> - **Possible pure time preference** is shrinking harm to later residents only because it is later.
> - **Reversibility and consent are missing.** A face cannot be replaced like a password, and later residents never agreed.
> - **Incentives:** officials can claim lower theft now, while successors face the misuse. A vendor may gain from records being kept.
>
> **Better way:** show results at several rates including 0%, state the chance of misuse openly, and widen the option set (no cameras, no stored faces, automatic deletion, or an expiry date requiring fresh approval). Name who is accountable and who speaks for later residents.
>
> This does not prove the cameras should be rejected. It shows that "clearly positive" has not been established.

---

### Retention Anchors

**Decision triggers.** Run the procedure when you hear "in today's terms," "discounted," "standard rate," or "that's decades away."

**The procedure**

1. State the harm, size, date and bearer.
2. Label any price put on it.
3. Divide at the proposed rate.
4. Turn the dial and find where the choice flips.
5. Unpack the rate: wealth, money growth, chance, pure time preference.
6. Name the incentive and the missing voice.

**Invariants**

- A positive rate shrinks later amounts, and more years or a higher rate shrinks them more.
- A forecast can inform a rate. It cannot by itself decide whose harm counts for how much.

**Error traps**

| Trap | Correction |
| --- | --- |
| "The rate is a financial fact." | A market return can be measured. Using it to weigh people's harms is a choice. |
| "Money and lives are obviously the same." | Money can be invested. An illness cannot, though spending choices still link the two. |
| "Any discounting means future people don't matter." | Some reasons are forecasts. Only pure time preference lowers weight for date alone. |
| "We mean well, so our method is fine." | An inherited rate can erase a harm regardless of anyone's intentions. |
