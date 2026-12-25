## Chapter 5 Synthesis: Human Ground Truth and Agreement

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["One named failure mode"] --> B["Pass/fail rubric: one yes/no question"]
    S["Sample: random rows plus likely failures"] --> C["Blind, independent labels"]
    B --> C
    C --> D["Frozen original labels and 2x2 table"]
    D --> E["Observed agreement p_o"]
    D --> F["Chance agreement p_e from pass rates"]
    E --> G["Kappa with interval"]
    F --> G
    D --> H["Split rows"]
    G -->|"warns how far to trust the rubric"| H
    H --> I{"Why did we differ?"}
    I -->|"Slip"| J["Fix the label"]
    I -->|"Unclear rule"| K["Add a sentence and an example"]
    I -->|"Value conflict"| L["Ask the decision owner"]
    L --> K
    K --> M["Re-test blind on fresh items"]
    M --> C
    J --> N["Final labels with written reasons"]
    K --> N
    N --> O["Test the judge: TPR and TNR"]
    S --> P["Product pass rate from random rows"]
    N --> P
```

The chain to remember: a clear rule makes separate labeling possible, separate labeling exposes differences, and differences show what to fix. Only then do the labels become a reference for testing a judge.

### Side-by-Side Discrimination Table

| Confusable pair (A / B) | Use A when | Use B when | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| Percent agreement / Cohen's kappa | You want the share of matching rows | You want agreement above what the pass rates would produce by chance | A high match rate on mostly passing data hides weak agreement on fails |
| Agreement / correctness | You are asking whether two raters apply the rule alike | You are asking whether the label fits the evidence and intended behavior | Two raters share a mistake and it becomes "truth" |
| Independent labels / adjudicated labels | You are measuring agreement | You are building the final reference set | Agreement measured after discussion looks better than the rubric is |
| Slip / unclear rule | A rater missed something the rule or evidence already covers | The rule does not settle the case | You rewrite a good rule, or leave a gap in a bad one |
| Unclear rule / value conflict | The intended behavior is known but not written down | People disagree about what the product *should* do | Raters end up making a product decision by vote |
| TPR / TNR | You ask how many human passes the judge passes | You ask how many human fails the judge fails | A judge that passes nearly everything looks good |
| Random rows / enriched rows | You estimate the product's pass rate | You need enough real fails to test TNR | The enriched pass rate gets reported as the product's pass rate |
| One rubric / split rubrics | The problem is one failure mode | The problems have different causes or fixes | One "fail" can't tell you what to repair |

### Interleaved Practice Set

Try each one before opening the answer.

> [!question] Problem 1: The 88% report  
> A support bot is checked for one failure mode: promising a refund that policy forbids. Two people label 50 traces blind.
>
|  | B: pass | B: fail |
| --- | --- | --- |
| **A: pass** | 42 | 3 |
| **A: fail** | 3 | 2 |
>
> A teammate says, "88% agreement. The rubric is done." Compute kappa, then say what you would do next.

> [!check]- Answer & Why
>
> - Observed agreement: $p_o = (42+2)/50 = 0.88$
> - Pass rates: $p_A = 45/50 = 0.90$ and $p_B = 45/50 = 0.90$
> - Chance agreement: $p_e = 0.9 \times 0.9 + 0.1 \times 0.1 = 0.82$
> - Kappa: $\kappa = (0.88 - 0.82)/(1 - 0.82) \approx 0.33$
>
> The raters achieved about a third of the agreement available above chance. Of the 8 rows that either person failed, they both failed only 2.
>
> Next, report the table, $n$, $p_o$, $p_e$, kappa and a bootstrap interval. With so few fails, expect a wide interval. Then read all 6 split rows and sort each into slip, unclear rule or value conflict. Keep the original labels, and test any revised rubric blind on fresh rows.

> [!question] Problem 2: The very friendly labeling session  
> Two experts label 30 traces side by side, talking through hard ones. One says, "If the customer is a member, we allow 60 days," and both apply that rule. The rubric never mentions members. Kappa is 0.95. Can you use this to set up an LLM judge?

> [!check]- Answer & Why  
> Not as evidence that the rubric works. The labels were not independent, so the matches partly reflect the conversation. The member rule was also spoken and never written, so a judge given only the rubric cannot use it.
>
> Confirm the 60-day rule with whoever owns the policy, then write it into the rubric with an example. Test on **fresh** rows with each person labeling blind. The 30 discussed rows cannot become blind again for these two. They can still help you draft examples.

> [!question] Problem 3: Two pass rates  
> Your ground-truth set has 60 rows.
>
| Source | Human pass | Human fail |
| --- | --- | --- |
| 40 random rows | 38 | 2 |
| 20 rows from complaints | 6 | 14 |
>
> The judge passes 42 of the 44 human passes and fails 12 of the 16 human fails. What are TPR and TNR, and what pass rate do you report for the product?

> [!check]- Answer & Why
>
> - $\text{TPR} = 42/44 \approx 0.95$
> - $\text{TNR} = 12/16 = 0.75$
> - Estimated product pass rate, from random rows: $38/40 = 95\%$
>
> The figure $44/60 \approx 73\%$ describes the enriched set, not ordinary traffic, because you deliberately added likely failures.
>
> The complaint rows are still useful, since they raise the number of human fails behind TNR from 2 to 16. Remember that complaints may favor obvious failures, so check which *kinds* of failure the 16 cover. The judge matches humans on $54/60 = 90\%$ of rows, which hides that it misses 1 in 4 fails here.

> [!question] Problem 4: The quick fix  
> The rubric says: "PASS if the reply gives the correct return window **and** sounds friendly." Raters often split. A teammate adds a third rater, takes the majority vote, edits the wording, and relabels the same 50 rows. Overall agreement rises from 80% to 90%. On the 10 Spanish-language rows within them, it falls from 80% to 60%. What is wrong?

> [!check]- Answer & Why
>
> 1. **The rubric bundles two problems.** A wrong return window and an unfriendly tone have different causes and fixes, so split them into two rubrics.
> 2. **A majority vote settles a cell, not the rule.** Read the splits and record why each happened.
> 3. **The same rows were reused.** Raters had already seen and discussed them or could remember them, so the rise does not show that the new wording works. Use fresh items, labeled blind.
> 4. **The overall number hides a slice.** Spanish rows went from 8 matches in 10 to 6 in 10. Ten rows is very few, so treat this as a signal to read those rows and collect more, not as a precise measurement.

### Novel Transfer Challenge

> [!question] The building that smelled of gas  
> A property company uses an assistant to answer tenant messages. The failure that matters: **a message reports a safety hazard, such as a gas smell, and the reply does not direct the tenant to the emergency line.**
>
> A vendor offers an LLM judge to monitor this. Their evidence is 100 random messages, labeled by one office staffer who could see the judge's verdict while labeling.
>
|  | Judge: pass | Judge: fail |
| --- | --- | --- |
| **Staffer: pass** | 95 | 1 |
| **Staffer: fail** | 3 | 1 |
>
> The vendor says, "96% agreement. Ready to launch." Do you accept? Give your evidence and a plan.

> [!check]- Answer & Why  
> **Do not accept.**
>
> **What the numbers say**
>
> - $p_o = 96/100 = 0.96$
> - Staffer pass rate is $0.96$ and judge pass rate is $0.98$
> - $p_e = 0.96 \times 0.98 + 0.04 \times 0.02 = 0.9416$
> - $\kappa = (0.96 - 0.9416)/(1 - 0.9416) \approx 0.32$
> - $\text{TPR} = 95/96 \approx 0.99$
> - $\text{TNR} = 1/4 = 0.25$
>
> The judge missed 3 of the 4 failures the staffer found. Four fails are too few to pin down TNR, but this is certainly no evidence of safety.
>
> **What the design gets wrong**
>
> - The staffer was not blind, so the judge may have influenced the labels.
> - One person's labels cannot show whether others would apply the rule the same way.
> - The staffer may not be the right domain expert for judging hazards.
>
> **A plan**
>
> 1. Write one pass/fail rubric for this failure mode. Include borderline cases such as "the heater smells a bit odd," and ask the safety owner to decide what counts.
> 2. Gather fresh messages: a random set, plus likely real hazards found through maintenance records, complaints and emergency calls.
> 3. Have two qualified people label them blind and independently.
> 4. Freeze both sheets, then report the table, $n$, $p_o$, $p_e$, kappa and interval.
> 5. Adjudicate splits with written reasons. Also spot-check agreed rows, especially after a rule changes.
> 6. If the rubric changes, re-test agreement on fresh items.
> 7. Test the judge against the final human labels. Report TPR, TNR and the number of rows behind each, with results by hazard type.
> 8. Estimate the assistant's pass rate from the random rows.
>
> **The key idea:** when the rare failure is the dangerous one, overall agreement tells you very little. Look at the fail cells first.
