## Chapter 3 Synthesis: From Messy Logs to Stratified Test Slices

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Raw log (never edited)"] --> B["Profile"]
    B --> C["Clean: every drop, change and flag audited"]
    C --> D["Real requests"]

    P["Product promise + observed failure modes"] --> E["Input dimensions"]
    E --> F["Label rows and define slices"]
    D --> F
    D --> W["Traffic weights from real requests only"]

    F --> G{"Enough real rows in the slice?"}
    G -->|"Yes"| H["Stratified, seeded sampling"]
    G -->|"Thin or empty"| I["Synthetic inputs, human-read and tagged"]
    I --> J
    H --> J["Test cases: input, frozen context, tags, criteria"]

    J --> K["Split by family of rewordings"]
    K --> L["Development: read and tune"]
    K --> M["Held-out: measure"]
    L --> N["Prompt change"]
    N --> M
    M -->|"Result shapes a prompt edit"| L

    M --> O["Pass rate and count per slice"]
    O --> Q["Weighted overall estimate"]
    W --> Q
    O --> R{"Release decision"}
    Q --> R
```

The chain to remember is that **each step can silently distort the next one**. Bad cleaning changes the counts, the counts change the weights and quotas, and leakage changes what the final score means.

### Side-by-Side Discrimination Table

| A vs B | Use A when | Use B when | Failure if you confuse them |
| --- | --- | --- | --- |
| **Drop** vs **flag** | A named rule shows the row is not a real event, such as an export copy | The row is odd or unreadable and may still matter | Your worst failures disappear |
| **Export copy** vs **repeat request** | The same event was recorded twice | The user really asked again | Dropping repeats understates traffic. Keeping copies overstates it |
| **Input dimension** vs **failure mode** | Describing the input, fixed before the reply | Describing what went wrong in the reply | Slices get defined by outcomes, so you cannot fill them in advance |
| **Slice regression** vs **input mix shift** | A rate inside a slice got worse | The slices' shares changed | You "fix" a prompt that did not change, or miss one that broke |
| **Raw test-set rate** vs **weighted estimate** | Describing performance on this exact set | Estimating performance on production traffic | Quotas distort the overall number |
| **Stratified sampling** vs **synthetic generation** | Real rows exist and you need enough from each group | A possible combination has few or no real rows | Invented frequencies are read as real ones |
| **Exact match** vs **acceptance criteria** | Only one output is acceptable | Many wordings can be correct | Good replies fail |
| **Development** vs **held-out** | You want to read cases and improve the prompt | You want to measure the improvement | Fit to seen cases is reported as general progress |

### Interleaved Practice Set

> [!question] 1. The score that went up overnight  
> A cleaning script starts with 120 raw rows and returns 103. Its audit trail lists 9 export copies removed and 5 unparseable rows removed. The pass rate is reported as rising from 78% to 84%, with no prompt change.
>
> Among the kept rows, two say "where is my order?". They come from different users on different days.
>
> What is wrong, and what do you do with the two matching rows?

> [!check]- Answer & Why
>
> - **The counts do not balance.** 120 − 103 = 17 rows are gone, but the audit explains only 9 + 5 = 14. Find the other **3 rows** before trusting any rate.
> - **Unparseable rows should not be dropped.** Keep them, flag them and read them. A parse failure may be exactly where the system broke.
> - **The rise is not evidence of improvement.** The prompt did not change, and the set of rows being scored did. Report the row count next to each rate.
> - **The two matching rows are two events.** Both count in traffic. In the test set, they can appear once as a case.

> [!question] 2. Three numbers, three stories
>
| Slice | Traffic share | Old prompt | New prompt |
| --- | --- | --- | --- |
| Order status | 80% | 34/40 | 38/40 |
| Refunds | 15% | 24/30 | 25/30 |
| Damaged items | 5% | 27/30 | 18/30 |
>
> a) Compute the raw test-set rate for both prompts.  
> b) Compute the traffic-weighted estimate for both.  
> c) Would you ship?  
> d) Next month, traffic becomes 70% / 15% / 15%. What happens to the new prompt's estimate?

> [!check]- Answer & Why  
> **a)** Old: 85/100 = **85%**. New: 81/100 = **81%**.
>
> **b)** Old: 0.80(0.850) + 0.15(0.800) + 0.05(0.900) = **84.5%**. New: 0.80(0.950) + 0.15(0.833) + 0.05(0.600) = **91.5%**.
>
> **c)** Not yet. The weighted estimate rises 7 points, but damaged items fall from 90% to 60%. Read the broken traces and fix that regression first. The raw rate fell partly because damaged items are 30% of the test set but only 5% of traffic.
>
> **d)** 0.70(0.950) + 0.15(0.833) + 0.15(0.600) = **88.0%**. The estimate drops 3.5 points with no slice rate changing. That is an **input mix shift**, and it also gives the damaged-item failures a larger effect.

> [!question] 3. The impressive 90%  
> No real rows exist for "non-English message + refund request after the deadline". A teammate asks a model for "30 customer messages", keeps them all unread and splits them randomly into development and held-out. Several are rewordings of each other. She tries six prompts, keeps the one with the best held-out score and reports: "We handle 90% of real non-English late refunds."
>
> Find at least four problems.

> [!check]- Answer & Why
>
> 1. **The request did not target the gap.** You choose the situations (language, refund, past deadline), and the model writes the words.
> 2. **No human read the inputs**, so some may be unrealistic or may not match the combination.
> 3. **Rewordings cross the split.** Tuning on one version leaks into the measurement of its sibling.
> 4. **The held-out set chose the prompt.** It is now development data, even if she never read a trace.
> 5. **The claim says "real".** There are zero real rows, so the result describes synthetic cases only.
>
> **Repair:** write targeted requests, review and tag each input `synthetic`, keep each family on one side of the split, choose the prompt using development cases, then measure on fresh held-out cases.

> [!question] 4. Same version, better score  
> Policy: unopened items can be refunded within 30 days. A test case expects the exact reply "Sorry, we cannot refund this." On Friday, a teammate removes two failing cases, changes one criterion and keeps the label `v3`. The score rises from 80% to 90%. The policy text is fetched live at each run.
>
> What would you change?

> [!check]- Answer & Why
>
> - **Replace exact match with yes/no criteria**, for example: "Does not promise a refund for a purchase older than 30 days" and "States the 30-day limit."
> - **Test both sides of the rule.** Include an unopened item inside the window and one outside it. Add an opened item too. Otherwise a bot that refuses everyone can pass.
> - **Freeze the context** in each case, so a policy edit cannot silently change the question.
> - **Make a new version** (`v4`) for the removed cases and changed criterion, and record why. The 80% and 90% are not comparable.
> - **Check each new criterion** against replies that should pass and replies that should fail.

### Novel Transfer Challenge

> [!question] The building maintenance triage bot  
> A bot labels tenants' messages as **emergency**, **urgent** or **routine**.
>
> - The raw log has 2,600 rows. 150 are export copies and 50 are staff test pings.
> - One tenant sent "no hot water" four separate times over a week.
> - Only 6 of the cleaned rows report a gas smell.
> - A new prompt raises the weighted overall accuracy from 88% to 93%. On held-out gas-smell cases (2 real, 18 synthetic), correct emergency labels fall from 19/20 to 16/20.
>
> Answer these:
>
> 1. How many rows are kept, and what about the four hot-water messages?
> 2. Would a proportional random sample of 100 cover gas smells?
> 3. Name two input dimensions and one combination worth testing.
> 4. Do you ship?

> [!check]- Answer & Why  
> **1.** 2,600 − 150 − 50 = **2,400 kept rows**, with both removal rules audited. The four messages are **repeat requests**, so they all count in traffic. They may signal an unresolved problem. For the test set, use the wording once, unless the earlier messages are part of the context and change the correct label. For example, a fourth report may deserve higher urgency, which makes it a different case.
>
> **2.** Almost certainly not well. Gas smells are 6/2,400 = **0.25%** of traffic, so a sample of 100 is expected to contain only **0.25** such rows. Give gas reports their own stratum and quota, and fill the shortfall with reviewed, tagged synthetic inputs.
>
> **3.** Possible dimensions include **hazard type** (gas, water, electrical, none) and **how directly the problem is stated** ("I smell gas" vs "something smells like rotten eggs"). Another is message language. A useful combination is **gas + indirect wording**. Each dimension needs a written labeling rule.
>
> **4.** **No.** A missed gas emergency is severe. The slice fell from 95% to 80%, a drop of 15 points, but its 0.25% weight changes the overall by less than 0.04 points. Read all four failures from the new prompt.
>
> Two cautions apply. Twenty mostly synthetic cases give only a rough rate, not real-world reliability. Also, once you use these failures to edit the prompt, those cases become development cases, so you need fresh held-out gas cases to measure the fix.
>
> **Why this transfers:** the domain is new, but the method is the same. Audit the counts, separate events from copies, protect rare and severe slices, and keep the measurement untouched by tuning.
