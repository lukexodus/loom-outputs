## Auditing a Test Advertisement

### Advance Organizer

**Goal.** Given an advertisement for a test, you will work out what a positive result would mean **for the people it is sold to**.

**Refresher (ch01.it05).** A second test adds the most when its errors are independent of the first test's errors, and moving a cutoff trades missed cases against false alarms.

**You also need** sensitivity (share of sick people who test positive), specificity (share of healthy people who test negative) and positive predictive value, or PPV (share of positive results that are right). In ch01.it03 you derived PPV from a crowd of people, and in ch01.it04 you saw it change when the same test met a different crowd.

**When to use this.** Use it whenever someone quotes a percentage to persuade you that a test works: a pharmacy box, a clinic poster, a news story or a proposal to screen employees. **Screening** means testing people who have no complaint.

> [!question] Entry Prediction  
> A box on a pharmacy shelf says: **"ClearCheck: 95% accurate!"** You feel fine, buy it, and test positive for Condition X.
>
> 1. What is the chance that you have Condition X? Write down a number, or write "cannot tell".
> 2. A blank strip that *always* reads negative is useless. Could it ever score higher than 95% "accurate"?

> [!check]- Answer & Why
>
> 1. **Cannot tell from the box.** "95% accurate" does not say how often positive results are right. In the worked example below, the answer for real buyers turns out to be about **6%**.
> 2. **Yes.** If only 1 buyer in 100 has the condition, the blank strip is correct for the other 99, so it is "99% accurate" while finding nobody.

### Conceptual Why: Three Ways One Number Misleads

#### 1. "Accurate" blends two different things

**Overall accuracy** is the share of all results that were correct:

$$
\text{accuracy} = \frac{\text{true positives} + \text{true negatives}}{\text{everyone tested}}
$$

It mixes performance on sick people with performance on healthy people. Whichever group is larger dominates the blend. Believing that one percentage tells you how good a test is, or what your result means, is the **single-accuracy-figure trap**.

#### 2. A score needs an answer key

To say a result was "correct", someone had to decide who was really sick. The method used to decide this is the **reference standard**. For example, a new quick strip might be scored against a full laboratory test, or against a tissue sample examined under a microscope.

Ask two things about it:

- **Is it good?** If the answer key is often wrong, the score is wrong too.
- **Is it independent?** If the person judging the answer key has already seen the new test's result, that result can sway the judgement. If both tests rely on the same body signal, they can share mistakes and agree while both are wrong.

#### 3. The people in the study may not be the people buying

A common shortcut is to test the product on **very sick patients** and **clearly healthy volunteers**. These two groups are the easiest possible to tell apart.

Real buyers include people with early or mild disease, who give weak signals. They also include people without the disease who have something else that looks similar. A test's sensitivity and specificity can change with this mix. That is the **spectrum effect**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 340" role="img" aria-label="In the advertiser study, healthy and sick people sit far apart on either side of the cutoff. Among real buyers they overlap, producing false alarms and missed cases.">  
<title>Spectrum effect (svg_diagram)</title>  
<rect x="0" y="0" width="680" height="340" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="14" fill="`#1f2937`">  
<text x="20" y="24" font-weight="bold">Spectrum effect (svg_diagram): schematic, not data</text>  
<text x="20" y="62">Advertiser's study: two extreme groups</text>  
<g fill="`#ffffff`" stroke="`#1d4ed8`" stroke-width="3">  
<circle cx="80" cy="90" r="9" /><circle cx="105" cy="100" r="9" /><circle cx="130" cy="86" r="9" /><circle cx="155" cy="98" r="9" /><circle cx="180" cy="90" r="9" />  
</g>  
<g fill="`#c2410c`">  
<circle cx="500" cy="90" r="9" /><circle cx="525" cy="100" r="9" /><circle cx="550" cy="86" r="9" /><circle cx="575" cy="98" r="9" /><circle cx="600" cy="90" r="9" />  
</g>  
<text x="20" y="152">Real buyers: a continuous mix</text>  
<g fill="`#ffffff`" stroke="`#1d4ed8`" stroke-width="3">  
<circle cx="80" cy="182" r="9" /><circle cx="130" cy="182" r="9" /><circle cx="180" cy="182" r="9" /><circle cx="235" cy="182" r="9" /><circle cx="290" cy="182" r="9" /><circle cx="375" cy="182" r="9" /><circle cx="410" cy="182" r="9" />  
</g>  
<g fill="`#c2410c`">  
<circle cx="265" cy="232" r="9" /><circle cx="310" cy="232" r="9" /><circle cx="380" cy="232" r="9" /><circle cx="440" cy="232" r="9" /><circle cx="510" cy="232" r="9" /><circle cx="590" cy="232" r="9" />  
</g>  
<text x="425" y="187">false alarms</text>  
<text x="160" y="237">missed cases</text>  
<line x1="345" y1="45" x2="345" y2="255" stroke="`#1f2937`" stroke-width="2" stroke-dasharray="7 5" />  
<text x="354" y="55">cutoff: positive to the right</text>  
<line x1="60" y1="275" x2="610" y2="275" stroke="`#1f2937`" stroke-width="2" />  
<polygon points="610,269 624,275 610,281" fill="`#1f2937`" />  
<text x="240" y="295">signal measured by the test (low to high)</text>  
<circle cx="180" cy="320" r="8" fill="`#ffffff`" stroke="`#1d4ed8`" stroke-width="3" />  
<text x="196" y="325">does not have it</text>  
<circle cx="380" cy="320" r="8" fill="`#c2410c`" />  
<text x="396" y="325">has it</text>  
</g>  
</svg>

In ch01.it04 you held sensitivity and specificity fixed and changed only the base rate. That isolated one effect. In real life, a new crowd can change **all three**.

#### This happens with real tests

- COVID-19 rapid antigen tests (home-style swab strips) were scored against laboratory tests that detect the virus's genetic material. A 2022 review found average sensitivity of 73.0% in people with symptoms and 54.7% in people without them. A 2025 update focused on people without symptoms found that sensitivity was generally lower in screening use. [research.birmingham.ac.uk](https://research.birmingham.ac.uk/en/publications/rapid-point-of-care-antigen-tests-for-diagnosis-of-sars-cov-2-inf-2/)[nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/41312797/)
- A 1978 paper reviewed tests that were welcomed and later proved disappointing, including a blood marker called carcinoembryonic antigen. It warned that a narrow range of study patients can make a test look falsely good, and that the test reading and the true diagnosis should be judged independently. [scilit](https://scilit.net/publications/f6156648f8ac6f503c9c56f6faaf834d)[nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/692598)

### The Procedure

```mermaid
flowchart TD
    A["Claim: one impressive percentage"] --> B["1. WHICH number is it?<br/>Find sensitivity AND specificity"]
    B --> C["2. Against WHAT truth?<br/>Check the reference standard"]
    C --> D["3. Tested on WHOM?<br/>Check the spread of people"]
    D --> E["4. Sold to WHOM?<br/>Find their base rate"]
    E --> F{"Study people like buyers?"}
    F -- "Yes" --> G["5. Rebuild the crowd<br/>and compute PPV"]
    F -- "No" --> H["Seek a study in people like buyers.<br/>Without one, say the PPV is uncertain"]
    H -- "Study found" --> G
```

### Worked Example: ClearCheck

The small print says:

- The study had 100 hospital patients with **advanced** Condition X and 100 **healthy young volunteers**.
- 98 patients tested positive. 92 volunteers tested negative.
- The box is sold to adults with no symptoms. About **1 in 100** of them has Condition X.

**Step 1: Which number is it?**  
Sensitivity is $98/100 = 98\%$. Specificity is $92/100 = 92\%$. The "95%" is $(98+92)/200$.  
*Why:* separating the blend shows that the healthy group gets 8 false alarms per 100.

**Step 2: Against what truth?**  
The patients were already diagnosed by hospital doctors. The volunteers were simply *assumed* healthy.  
*Why this matters:* the two groups had different answer keys, and one group was never checked.

**Step 3: Tested on whom?**  
Only the two extremes: nobody with early disease and nobody with a look-alike illness.  
*Why:* this is the setting where a spectrum effect is likely.

**Step 4: Sold to whom?**  
People without symptoms, with a base rate of 1 in 100. These are very different from the study groups.  
*Why:* the study figures may not carry over.

**Step 5: Rebuild the crowd.**  
Suppose a second study in people like the buyers, using an independent laboratory reference standard for everyone, finds **sensitivity 60%** and **specificity 90%**. (You cannot work these out from the box. They have to be measured.)

Take 10,000 buyers. Then 100 have the condition and 9,900 do not.

| 10,000 buyers | Has condition | Does not | Row total |
| --- | --- | --- | --- |
| Tests positive | 60 | 990 | 1,050 |
| Tests negative | 40 | 8,910 | 8,950 |
| Column total | 100 | 9,900 | 10,000 |

$$
\text{PPV} = \frac{60}{1050} \approx 5.7\%
$$

*Why read across the positive row:* a buyer holding a positive strip knows the result, not the truth.

**Verdict.** About 6 in 100 positives are right, and 40 of every 100 real cases are missed. Overall accuracy here is $(60+8910)/10000 \approx 89.7\%$, while the blank always-negative strip scores **99%**.

For comparison, carrying the box's own figures (98% and 92%) over to buyers gives $98/(98+792) \approx 11\%$. Even the advertiser's best case is nowhere near 95%.

### Faded Example: LiverSense

*"LiverSense finger-prick: 93% accurate for liver scarring."*

- The study had 80 patients with severe liver damage, of whom 72 tested positive.
- It also had 120 amateur athletes, of whom 114 tested negative.
- The doctor who decided which patients truly had damage had already seen the strip results.
- The test is sold at health fairs, where 5 in 100 adults have scarring.
- A separate study in similar adults, using tissue samples judged without seeing the strip, found sensitivity 70% and specificity 85%.

> [!question] Fill the blanks
>
> 1. Sensitivity in the ad's study = ____. Specificity = ____.
> 2. Reference standard problem: ____.
> 3. Spectrum problem: ____.
> 4. In 2,000 fair-goers: 100 have scarring and 1,900 do not. True positives = **70**. False positives = ____.
> 5. PPV = ____ / ____ = ____.

> [!check]- Answer & Why
>
> 1. Sensitivity $72/80 = 90\%$. Specificity $114/120 = 95\%$. The advertised 93% is $186/200$, a blend of the two.
> 2. The judge was **not independent**. Seeing the strip result can pull the diagnosis toward agreeing with it.
> 3. Severe cases against athletes are **two extremes**. Early scarring and other liver trouble are missing.
> 4. $15\%$ of $1{,}900 = 285$. The 15% is what specificity 85% leaves over.
> 5. $70/(70+285) = 70/355 \approx 20\%$. About 1 in 5 positives is right, so a positive is a reason to **confirm**, not a diagnosis.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| No study in people like the buyers | You may be tempted to invent a "realistic" sensitivity | Say the PPV for buyers is unknown. Label any carried-over figure an assumption |
| The reference standard is imperfect | A better new test can be marked wrong when it disagrees | Treat the score as agreement with that standard, not with the truth |
| Only PPV is quoted | PPV belongs to the study's crowd. With ClearCheck's half-sick study, it is $98/106 \approx 92\%$ | Recompute it with the buyers' base rate |
| Sensitivity and specificity come from different cutoffs | The pair describes no setting you can actually use | Require both at the same cutoff |
| The study used a wide, realistic mix | Assuming the figures must be inflated | Accept that they are more likely to carry over, then check the rest |

A spectrum effect has no guaranteed direction. Extreme study groups **often** flatter a test, but you need data from the intended users to know by how much.

#### A good PPV does not show that screening helps

This audit asks whether a result is **right**. It does not ask whether knowing the result makes anyone **better off**. "Screening always saves lives" is false as a general rule: a test can find disease when no useful action exists, and false alarms can lead to worry, cost and risky follow-up. Benefit needs its own evidence.

#### Why the market does not correct the ad by itself

With a toaster, you soon see whether it works, and you can walk away. With a screening strip, you usually cannot tell whether your result was right. A seller has an **incentive** to quote the most flattering study. A false alarm that leads to a clear follow-up can even feel like a lucky escape, which may encourage more buying. The informed buyer who would normally discipline the seller is often missing.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: GlandGuard  
> *"96% accurate!"* The study had 150 patients with obvious, long-standing disease (141 positive) and 150 healthy students (147 negative).
>
> The strip is sold in pharmacies to adults, of whom 20 in 1,000 have the condition. A study of similar adults, scored against a full laboratory blood test read without seeing the strip, found sensitivity 75% and specificity 92%.
>
> Audit the claim. What does a positive result mean for a buyer? Compare the strip's accuracy among buyers with an always-negative strip.

> [!check]- Answer & Why
>
> - **Which number:** 96% is $(141+147)/300$. It hides sensitivity 94% and specificity 98%.
> - **Tested on whom:** obvious disease against students, so a spectrum effect is likely. Use the study in similar adults.
> - **Truth:** that second study has a full laboratory standard, judged independently.
> - **Rebuild with 5,000 buyers:** 100 are sick, giving 75 true positives and 25 missed. 4,900 are not, giving 392 false positives and 4,508 true negatives.
> - **PPV:** $75/(75+392) = 75/467 \approx 16\%$. A positive needs confirmation.
> - **Accuracy:** $(75+4508)/5000 \approx 91.7\%$, while always-negative scores $4900/5000 = 98\%$. The blank strip "wins" while finding none of the 100 cases, which shows that accuracy alone cannot rank tests.

> [!question] Transfer: A workplace screening proposal  
> A company plans to screen 10,000 staff for a blood vessel condition. The vendor says: *"99% sensitive!"*
>
> - That figure came from heart-ward patients, scored against the vendor's older strip.
> - A study of working adults with an independent standard found sensitivity 80% and specificity 90%.
> - About 1 in 100 staff has the condition.
> - Every positive goes to the vendor's own clinic for a $300 follow-up, paid by the company.
>
> What is wrong with the claim? What would the follow-ups cost, and who gains from false alarms?

> [!check]- Answer & Why
>
> - **One figure only:** specificity is missing. A strip that reads positive for everyone is 100% sensitive.
> - **Truth:** an older strip from the same vendor may share the new strip's mistakes, so agreement proves little.
> - **People:** heart-ward patients do not represent working adults.
> - **Counts:** 100 staff are sick, giving 80 true positives. 9,900 are not, giving 990 false positives. PPV is $80/1070 \approx 7.5\%$.
> - **Cost:** $1{,}070 \times \$300 = \$321{,}000$, of which $\$297{,}000$ follows false alarms. That is about $4,000 in follow-ups per true case found, before paying for any strips.
> - **Incentive:** the vendor earns from every positive, right or wrong. Lowering the cutoff would raise its follow-up income. Staff pay nothing at the visit and the company cannot judge individual results, so pressure to reduce false alarms is weak.
> - **Still unanswered:** whether finding these cases improves anyone's health.

### Retention Anchors

**Decision trigger:** when you see one impressive percentage, ask **Which number? What truth? Tested on whom? Sold to whom? What does a positive mean?**

**Invariants**

- A score is only as trustworthy as its reference standard.
- Sensitivity and specificity describe a test *as measured in particular people, at a particular cutoff*.
- PPV must be computed for the buyers' own crowd.

**Error traps**

- "95% accurate, so my positive is 95% likely to be right."
- "It separated very sick from very healthy, so it will catch early cases."
- "The study's PPV is my PPV."
- "A correct result must be a helpful result."

**Next:** headlines such as "Cuts your risk in half!" raise a related question: half of *what*?
