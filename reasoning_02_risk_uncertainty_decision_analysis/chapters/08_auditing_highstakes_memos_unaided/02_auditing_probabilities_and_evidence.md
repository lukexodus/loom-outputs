## Auditing Probabilities and Evidence

### Advance Organizer

**Goal.** Take each probability in a memo (a short document arguing for a decision), grade it **supported**, **wrongly updated** or **unsupported**, and replace every weak one with a range you can defend.

**When to use it.** Use it after you know what is being decided and before you calculate any expected value. A correct calculation on a bad probability gives a bad answer that looks precise.

**What you bring with you:**

- **Reconstructing the Real Decision:** find the actual choices (including doing nothing), the chance events, the consequences and who bears the downside.
- **Reference Classes and Base Rates:** a reference class is a group of similar past cases, and its base rate is how often the event happened in that group.
- **Your First Calibration Test:** how sure someone feels and how often they are right are measured separately.
- **Chains of Evidence and Echoes:** evidence that traces to one origin counts once.
- **Breaking Down and Combining Forecasts:** a big probability can be split into linked steps and multiplied along the path.
- **Learning a Failure Rate from a Short Record:** zero observed failures does not mean a zero failure rate.

> [!question] Entry Prediction  
> A memo says: "Our chief engineer has 25 years of experience and is 99% sure the new pump will run a full year without failing."
>
> Which would most change how much you trust the 99%?
>
> 1. Learning she has 30 years of experience, not 25.
> 2. Hearing her repeat it firmly in person.
> 3. A list of her earlier "99% sure" calls and what happened.
>
> Predict, and say why, before opening.

> [!check]- Answer & Why  
> **Option 3.** Suppose the list shows 20 such calls, of which 15 came true. Her hit rate is $15/20 = 75\%$, a calibration gap of 24 points below what she states.
>
> Years of experience and a firm voice describe the *person*. Only scored past calls describe how often her "99%" turns out right. **Confidence is a claim about accuracy, not a measurement of it.**

### The Three Checks

| Check | Question you ask | Failure it catches |
| --- | --- | --- |
| **1. Base-rate and track-record check** | What counted cases, or what scored past calls, back this number? | Confidence or assertion standing in for data |
| **2. Source-independence check** | How many separate origins does the evidence have? | One fact echoed and counted several times |
| **3. Updating check** | If I redo the update from the starting number and the evidence, do I get the memo's figure? | Reversed conditions, ignored base rates, faulty arithmetic |

A **track record** here means past resolvable forecasts, each with a stated confidence and a known result. A job title is not a track record.

Check 2 comes before check 3 because you must know how many pieces of evidence you have before you combine them.

```mermaid
flowchart TD
    A["One probability in the memo"] --> B{"Check 1: what backs it?"}
    B -->|"Only assertion, or counts contradict it"| U["UNSUPPORTED"]
    B -->|"A matching count, no new evidence"| S["SUPPORTED"]
    B -->|"Built from new evidence"| C{"Check 2: each origin counted once?"}
    C -->|"No"| W["WRONGLY UPDATED"]
    C -->|"Yes"| D{"Check 3: does redoing the update match?"}
    D -->|"No"| W
    D -->|"Yes, from a backed start"| S
    D -->|"Yes, but the start is unbacked"| U
    U --> R["Replace with a defended range"]
    W --> R
```

A **defended range** is a low and a high value where **each end has a named reason**: a count, a calculation or an openly stated assumption. "Somewhere between 20% and 80%" with no reasons is a shrug.

### Conceptual Why + Worked Example

**The memo.** A regional food company is deciding whether to launch a frozen-meal line. "Success" means breaking even within two years. The memo makes four claims.

#### Claim A: "The chance the packaging machine breaks down in month one is 10%."

**Check 1.** The file shows that 5 of 50 earlier installations of this machine model broke down in the first month: $5/50 = 10\%$.

*Why this is enough:* the count measures the same event on the same kind of machine, and no new evidence is being added.

**Grade: supported.** Keep 10%. Fifty cases still leave some small-sample noise, so it is not exact to the last point.

#### Claim B: "Success is 85%. Our head of marketing is highly confident."

**Check 1, base rate.** Of 40 comparable regional launches, 12 broke even: **30%**.

**Check 1, track record.** She has made 10 earlier "highly confident" calls (80% or more) before any consumer testing. Only 4 succeeded: **40%**.

*Why both:* the base rate is the outside view of launches like this one. Her record shows what her confidence has been worth.

Ten calls is a small record, so her true hit rate may not be exactly 40%. It is still strong evidence against 85%. If you simulate 10 random draws that each succeed with probability 0.85, a result of 4 or fewer appears only about once in 700 runs.

**Grade: unsupported.** **Defended range: 30% to 40%**, from the base rate to her scored hit rate.

#### Claim C: "The consumer test flags 75% of successful products. Ours was flagged, so success is 75%."

First, a warning sign. The memo said 85% before the test and 75% after *good* news. Those two numbers do not fit together.

**Check 2.** The test is a new measurement, separate from her earlier opinion. It counts once.

**Check 3.** The memo reversed the condition. "Flagged, given success" is not "success, given flagged." We also need how often *failures* get flagged: 7 of the 28 failed launches, a false-alarm rate of 25%.

Start with counts:

| Past launches | Flagged by test | Not flagged | Total |
| --- | --- | --- | --- |
| Succeeded | 9 | 3 | 12 |
| Failed | 7 | 21 | 28 |
| **Total** | **16** | **24** | **40** |

Among the 16 flagged products, 9 succeeded: $9/16 = 56\%$.

The same thing in odds form:

$$
\text{prior odds} \times \text{likelihood ratio} = \frac{3}{7} \times \frac{0.75}{0.25} = \frac{9}{7} \quad\Rightarrow\quad \frac{9}{16} = 56\%
$$

Now repeat from the other end of Claim B's range. A 40% prior is odds of $2/3$. Multiplying by 3 gives odds of 2, which is 67%.

**Grade: wrongly updated.** **Defended range: 56% to 67%.** This assumes the test works on this product as it did on past ones.

#### Claim D: "A trade article, a consultant and a distributor all say the big retailer is keen. Stocking is 98% certain."

**Check 1.** Of 20 comparable products pitched to this retailer, 10 were stocked: a 50% starting point. A buyer sounding keen came before 8 of the 10 stocked products and 2 of the 10 rejected ones, a likelihood ratio of 4.

**Check 2.** Trace each report back to where it began.

```mermaid
flowchart TD
    O["One chat with one retail buyer"] --> T["Trade article"]
    O --> K["Consultant report"]
    O --> E["Distributor email"]
    T --> M["Memo counts three confirmations"]
    K --> M
    E --> M
```

**Check 3.** The memo multiplied by 4 three times: odds of $1 \times 4 \times 4 \times 4 = 64$, or about 98%. There is one origin, so multiply once: odds of 4, or **80%**.

**Grade: wrongly updated.** **Defended range: 67% to 80%.** The high end treats this as a normal "keen" signal. The low end assumes that, arriving second-hand, it is worth a likelihood ratio of only 2.

#### Why the grades matter

The launch gains $2.0 million if it succeeds and loses $1.5 million if it fails. The break-even probability is $1.5 / (2.0 + 1.5) \approx 43\%$.

| Probability used | Expected value |
| --- | --- |
| Memo's 85% | about +$1.48 million |
| Before the test, 30% to 40% | −$0.45 to −$0.10 million |
| After the test, 56% to 67% | about +$0.47 to +$0.83 million |

Without the test, the honest range sits below break-even. With it, the range sits above, but the expected gain is far smaller than the memo implies.

### Faded Example

A second memo proposes switching to a new parts supplier. Step 1 is done for you. Finish steps 2 and 3.

**Step 1 (worked).** The memo says: "The chance of a late delivery in any month is below 1%, since there were none in the 12-month trial."

- A short clean record cannot show this. A true monthly rate of 10% would still give 12 clean months with probability $0.9^{12} \approx 28\%$.
- Comparable suppliers were late in 36 of 450 supplier-months (8%).
- Comparable suppliers *that also had a clean first year* were late in 9 of 300 later months (3%).
- **Grade: unsupported. Range: 3% to 8%.** The low end gives the clean trial its due, and the high end is the wider outside view.

> [!question] Steps 2 and 3  
> **Step 2.** The memo says: "They passed our factory audit, so the chance they meet quality targets is 90%." In past records, 60 of 100 suppliers met targets. Of those 60, 54 had passed the audit. Of the other 40, 16 had passed it.
>
> - Total suppliers that passed: ____
> - Share of those that met targets: ____
> - Grade and why: ____
>
> **Step 3.** The memo adds: "Three sources confirm their reliability." They are: (i) a customer's own delivery logs, (ii) a second customer who forwarded the supplier's brochure, and (iii) a news item rewritten from the supplier's press release.
>
> - Number of distinct origins: ____
> - Which are independent of the supplier's own claims? ____

> [!check]- Answer & Why  
> **Step 2.** $54 + 16 = 70$ passed, and $54/70 \approx 77\%$ met targets. **Wrongly updated.** The 90% is the share of good suppliers that pass, which reverses the condition. Passing raises the probability from 60% to about 77%.
>
> A reasonable range is about **71% to 82%**, if you state the assumption that the starting rate could be anywhere from 52% to 67% and keep the likelihood ratio at $0.9/0.4 = 2.25$.
>
> **Step 3.** **Two origins:** the first customer's logs, and the supplier itself (behind both the brochure and the news item). Only the **logs** are independent of the supplier's claims. The news item looks like a separate voice, but rewriting a press release adds no new observation.

### Boundary Conditions & Failure Modes

**No reference class fits cleanly.** Try two reasonable ones and let their base rates set the range. If none exists, this is deep uncertainty: grade the number unsupported, give a wide range and say why it cannot be narrowed.

**The base rate is not the automatic answer.** Outside view comes first, then case-specific adjustment. Strong independent evidence should move you, as the consumer test did.

**Extreme events.** A memo may say "a loss this large is a 1-in-10,000-year event," based on a bell-shaped curve fitted to ten years of data. No count or track record reaches that far, so do not grade it supported. The figure rests on the assumed shape. If the quantity has a fat tail, very large cases can be far more common than the bell curve says.

**A supported probability does not make a bet safe.** Suppose a bet really does win 90% of the time, and you stake everything on it repeatedly. The chance of surviving 10 rounds is $0.9^{10} \approx 35\%$. An attractive average across many players is not what one player gets over time, because ruin is an absorbing state.

**Agreement through a shared cause.** Five experts trained on the same dataset may sound independent while sharing its errors. Averaging them cannot remove an error they all have.

**Supported is not the same as true.** A well-backed 10% event still happens about one time in ten. Judge the number by the information available at the time.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem: The Rail Axle Memo  
> A transit agency memo makes three claims. Grade each one and give a defended range.
>
> **A.** "The sensor alarm fired. It detects 95% of cracked axles, so this axle is 95% likely to be cracked." Records put the share of cracked axles between 1% and 3%, with 2% as the middle figure. The sensor also alarms on 8% of sound axles.
>
> **B.** "The director is 90% sure the repair will finish within four weeks." Of her 30 earlier "90% sure" calls, 18 came true. Of 50 comparable repair contracts, 22 finished within the planned time.
>
> **C.** "Two engineers both report a clean scan, so the chance the other axles are all sound is 95%." Both read the **same scan file**. Before the scan, records put this chance at 60% to 80%, and the memo used 70%. A clean scan is 3 times as likely if the axles are sound as if they are not.

> [!check]- Answer & Why  
> **A: Wrongly updated.** The memo reversed the condition. Per 10,000 axles at a 2% base rate, 200 are cracked and 190 of them alarm. Of 9,800 sound axles, 784 alarm. So $190/(190+784) \approx 20\%$. At 1% the result is about 11%, and at 3% about 27%. **Range: 11% to 27%.** A low probability can still justify inspection, because a missed crack is severe.
>
> **B: Unsupported.** Her "90%" has come true $18/30 = 60\%$ of the time, and comparable contracts give $22/50 = 44\%$. **Range: 44% to 60%.** Her confidence level is a label she attaches. The hit rate shows what the label has been worth.
>
> **C: Wrongly updated.** One scan was counted twice: $(7/3) \times 3 \times 3 = 21$, about 95%. Counted once, the odds are 7, about 88%. Using the 60% and 80% starting points gives **82% to 92%**. The second engineer may catch a misreading, but cannot add information the file does not contain.

> [!question] Transfer: A New Setting  
> A farming co-op memo says: "Our agronomist is certain. We have had no crop-disease outbreak in 15 seasons, so next season's risk is effectively zero. Cancel the insurance."
>
> Regions growing the same crop recorded 24 outbreaks in 600 region-seasons. The subset with a climate like the co-op's recorded 14 in 200. No scored forecasts from the agronomist exist.
>
> 1. Grade the probability and give a range.
> 2. What does your range imply over 20 seasons, assuming seasons are independent?
> 3. Does this alone settle whether to cancel?

> [!check]- Answer & Why  
> **1. Unsupported.** Certainty with no scored record is assertion. Fifteen clean seasons cannot show a zero rate: with a true rate of 5%, they would still happen with probability $0.95^{15} \approx 46\%$. **Range: 4% to 7%** per season ($24/600$ and $14/200$). Your own clean record may argue for the lower end, but it does not justify zero.
>
> **2.** The chance of at least one outbreak is $1 - 0.96^{20} \approx 56\%$ up to $1 - 0.93^{20} \approx 77\%$. A small risk each season becomes more likely than not over a long stretch. Outbreaks that cluster across years would break the independence assumption and change these figures.
>
> **3. No.** You still need the premium, the size of the loss, whether the co-op could survive it and who bears it. A good probability is one input to the decision.

### Retention Anchors

**Decision triggers**

| When the memo says... | Do this |
| --- | --- |
| "Highly confident," "certain," "years of experience" | Ask for the base rate and the scored past calls |
| "Multiple sources confirm" | Trace each one to its origin |
| "The test detects X%, so the chance is X%" | Build the count table, including false alarms |
| "It has never happened" | Ask how many chances it had, and check a reference class |

**Invariants**

- Stated confidence and hit rate are different quantities.
- Evidence from one origin updates a probability once.
- An update needs a starting probability and a likelihood ratio.
- Every end of a range needs a named reason.

**Common error traps**

- Treating seniority or a firm tone as a track record.
- Redoing the arithmetic correctly from a starting number nothing backs.
- Treating a short clean record as proof of zero risk.
- Choosing a range so wide, or so unexplained, that it cannot inform the choice.
