## Groups Inside Groups: The 'Of Those' Move

### Advance Organizer

**Goal:** turn a worded description into a small grid of counts, then answer "what share of *which* group?"

**Refresher:** as in *Out of 1,000 People*, you can picture 30% as 300 people out of every 1,000.

**Use this procedure when** people are sorted by two yes-or-no questions at once, such as *Owns a dog? Jogs?* or *Has the condition? Tested positive?*

Three ideas do the work:

- A **nested subgroup** is a smaller group sitting entirely inside a bigger one, like the joggers *among* dog owners.
- A **two-way table** is a grid that sorts the same people by both questions at once.
- **Switching denominators** means changing which group is the whole, which is the bottom number of your fraction.

> [!question] Entry Prediction  
> A screening test (a test given to people without symptoms) comes back positive for 90% of people who have a certain condition.
>
> Does this mean that 90% of people with a positive result have the condition? Commit to yes or no, and say what else you would want to count.

> [!check]- Answer & Why  
> **No, it does not mean that.** The 90% is a share *of the people who have the condition*. The question asks for a share *of the people who tested positive*. Those are different groups.
>
> To answer it, you also need to know how many people have the condition and how many people *without* it test positive anyway. You will count this in the Faded Example.

### Conceptual Why + Worked Example

**The problem:** A survey covers 1,000 adults. 300 own a dog. Of those dog owners, 40% jog. Altogether, 200 of the 1,000 adults jog.

Find (a) the share of dog owners who jog and (b) the share of joggers who own a dog.

#### Step 1: Follow the words "of those"

"Of those dog owners, 40% jog" tells you the 40% is taken from the 300, not from the 1,000.

$$
40\% \text{ of } 300 = 0.40 \times 300 = 120
$$

```mermaid
flowchart TD
    A["All 1,000 adults"] --> B["Own a dog: 300"]
    A --> C["No dog: 700"]
    B -->|"of those"| D["Jog: 120"]
    B -->|"of those"| E["Do not jog: 180"]
    C -->|"of those"| F["Jog: 80"]
    C -->|"of those"| G["Do not jog: 620"]
```

The tree shows groups inside groups. Its limit is that the joggers are split across two branches (120 and 80). A table keeps both kinds of group visible.

#### Step 2: Build the table and enter what you were told

Write the three given facts first (300, 200, 1,000), along with the 120 you just found.

#### Step 3: Fill the gaps by subtracting

Every adult lands in **exactly one** inner box. So each row and each column must add up to its total, and you can recover any missing box.

- Dog owners who do not jog: $300 - 120 = 180$
- Joggers without a dog: $200 - 120 = 80$
- Adults without a dog: $1000 - 300 = 700$
- No dog and no jogging: $700 - 80 = 620$
- All non-joggers: $1000 - 200 = 800$

|  | Jogs | Does not jog | **Total** |
| --- | --- | --- | --- |
| **Owns a dog** | 120 | 180 | **300** |
| **No dog** | 80 | 620 | **700** |
| **Total** | **200** | **800** | **1,000** |

**Check:** $180 + 620 = 800$. The table agrees with itself.

#### Step 4: Pick the whole before you divide

Ask, "Share **of whom**?" That group's total goes on the bottom.

- **Dog owners who jog:** stay in the dog-owner *row*.

$$
\frac{120}{300} = 40\%
$$

- **Joggers who own a dog:** stay in the jogging *column*.

$$
\frac{120}{200} = 60\%
$$

The top number is **the same 120 people**. Only the bottom changed, so the answer changed.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" aria-label="Overlapping circles of dog owners and joggers (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif">  
 <title>One overlap, two different wholes (svg_diagram)</title>  
 <rect x="10" y="22" width="620" height="298" rx="10" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <text x="22" y="44" font-size="14" fill="currentColor">All 1,000 adults</text>  
 <circle cx="250" cy="185" r="115" fill="`#3b82f6`" fill-opacity="0.18" stroke="`#3b82f6`" stroke-width="3" />  
 <circle cx="390" cy="185" r="100" fill="`#f59e0b`" fill-opacity="0.18" stroke="`#f59e0b`" stroke-width="3" stroke-dasharray="8 5" />  
 <text x="225" y="55" font-size="16" text-anchor="middle" fill="currentColor">Dog owners: 300</text>  
 <text x="425" y="70" font-size="16" text-anchor="middle" fill="currentColor">Joggers: 200</text>  
 <text x="207" y="190" font-size="20" text-anchor="middle" fill="currentColor">180</text>  
 <text x="327" y="185" font-size="20" font-weight="bold" text-anchor="middle" fill="currentColor">120</text>  
 <text x="327" y="205" font-size="13" text-anchor="middle" fill="currentColor">both</text>  
 <text x="432" y="190" font-size="20" text-anchor="middle" fill="currentColor">80</text>  
 <text x="560" y="290" font-size="20" text-anchor="middle" fill="currentColor">620</text>  
 <text x="560" y="308" font-size="13" text-anchor="middle" fill="currentColor">neither</text>  
</svg>

*The overlap (120) is 40% of the solid circle but 60% of the dashed circle. Circles are not drawn to scale.*

#### Translating sentences

| The sentence says | Whole (bottom) | Part (top) | Result |
| --- | --- | --- | --- |
| "Of dog owners, what share jog?" | 300 dog owners | 120 | 40% |
| "Among joggers, what share own a dog?" | 200 joggers | 120 | 60% |
| "What share of adults do both?" | 1,000 adults | 120 | 12% |

**Why "A that are B" is not "B that are A":** both use the same overlap on top, but one divides by all of A and the other by all of B. When some people are in both groups, the two shares match only if A and B are the same size.

### Faded Example

Now return to screening. These numbers are invented for practice.

1,000 people are screened. 20 of them have the condition. Of those 20, 90% test positive. Of the people **without** the condition, 10% also test positive. (Assume careful follow-up has shown who truly has it.)

**Step 1 (done):** $1000 - 20 = 980$ people do not have the condition.

**Step 2 (done):** $90\% \text{ of } 20 = 18$ test positive, so $20 - 18 = 2$ test negative.

|  | Tests positive | Tests negative | **Total** |
| --- | --- | --- | --- |
| **Has condition** | 18 | 2 | **20** |
| **No condition** | ? | ? | **980** |
| **Total** | ? | ? | **1,000** |

> [!question] Your turn: Steps 3 to 5  
> 3. Fill the "No condition" row. What group is the 10% taken from?  
> 4. Fill the column totals.  
> 5. Find the share of people with the condition who test positive, and the share of positive results that belong to people with the condition.

> [!check]- Answer & Why  
> **Step 3:** The 10% is taken from the 980 without the condition. That gives $0.10 \times 980 = 98$ positive and $980 - 98 = 882$ negative.
>
> **Step 4:** Positives are $18 + 98 = 116$. Negatives are $2 + 882 = 884$. Together they make 1,000.
>
> **Step 5:**
>
> - Of those **with the condition**: $\frac{18}{20} = 90\%$ test positive.
> - Of those **who test positive**: $\frac{18}{116} \approx 16\%$ have the condition.
>
> **Why so far apart?** The group without the condition is very large, so even 10% of it is 98 false alarms. Those 98 crowd the 18 correct positives inside the "tests positive" column. Here, a positive result calls for follow-up and is far from a settled diagnosis.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| You know only the totals: 300 dog owners, 200 joggers, 1,000 adults | The overlap could be anywhere from 0 to 200 | Find one more fact about the overlap or another inner box. Do not guess. |
| The numbers come from different sets of people | Rows and columns need not fit together | Check that every count describes the same group. |
| You surveyed **only joggers** | You can find the share of joggers with dogs, but not the share of dog owners who jog | You also need information about dog owners who do not jog. |
| A question has three or more answers | A 2-by-2 grid cannot hold them | Add rows or columns, with each person in exactly one box. |
| A sentence gives a percentage with no clear "of" | You may divide by the wrong group | Identify the whole before calculating. |

**What the table cannot tell you:** it shows who overlaps, not why. It does not show that owning a dog makes anyone jog. The screening table also does not show that anyone lived longer or felt better because they were screened. That needs separate evidence about what happened to people afterwards.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: clinic visits  
> Among 1,000 adults, 600 have health insurance. Of those insured, 30% visited a clinic last month. Altogether, 240 of the 1,000 adults visited.
>
> Fill a two-way table. Then find:
>
> 1. The share of insured adults who visited.
> 2. The share of visitors who were insured.
> 3. The share of uninsured adults who visited.

> [!check]- Answer & Why  
> $30\% \text{ of } 600 = 180$ insured visitors. Subtraction fills the rest.
>
|  | Visited | Did not visit | **Total** |
| --- | --- | --- | --- |
| **Insured** | 180 | 420 | **600** |
| **Uninsured** | 60 | 340 | **400** |
| **Total** | **240** | **760** | **1,000** |
>
> 1. $\frac{180}{600} = 30\%$. The whole is the insured adults.
> 2. $\frac{180}{240} = 75\%$. The whole is the visitors.
> 3. $\frac{60}{400} = 15\%$. The whole is the uninsured adults.
>
> "Most visitors are insured" is true here. "Most insured people visited" is false. The table also does not say *why* the two groups visited in different shares.

> [!question] Transfer: a picnic outbreak  
> 80 people attended a picnic and 25 became sick. Of the sick people, 80% had eaten the potato salad. Altogether, 50 attendees ate the salad.
>
> A message says, "So 80% of the people who ate the salad got sick." Test this claim. Then find the share of people who became sick among those who did **not** eat the salad.

> [!check]- Answer & Why  
> $80\% \text{ of } 25 = 20$ people ate the salad and became sick.
>
|  | Sick | Not sick | **Total** |
| --- | --- | --- | --- |
| **Ate salad** | 20 | 30 | **50** |
| **No salad** | 5 | 25 | **30** |
| **Total** | **25** | **55** | **80** |
>
> **The claim is false.** It switched the denominator.
>
> - Of the **sick**, $\frac{20}{25} = 80\%$ ate the salad.
> - Of the **salad eaters**, $\frac{20}{50} = 40\%$ became sick.
>
> Among those who skipped the salad, $\frac{5}{30} \approx 17\%$ became sick.
>
> **Why check both rows?** A food that nearly everyone ate would show up in most sick people even if it were harmless. Here, a larger share of salad eaters than non-eaters became sick. That makes the salad a suspect, but these counts alone do not prove it caused the illness.

### Retention Anchors

**Decision triggers**

- When you see "of those," "among," or "who," stop and name the whole.
- When two yes-or-no questions appear together, draw the two-way table.

**Invariants (things that must always hold)**

- Each person belongs in exactly one inner box.
- Inner boxes add up to their row and column totals.
- Both directions share the overlap on top. The bottom is whichever group follows "of."

**Error traps**

- Reading "80% of sick people ate it" as "80% of eaters got sick."
- Taking a subgroup percentage from the grand total.
- Reading "90% of people with the condition test positive" as "90% of positives have the condition."

**One line to keep:** *Before asking "what percent?", ask "percent of whom?"*
