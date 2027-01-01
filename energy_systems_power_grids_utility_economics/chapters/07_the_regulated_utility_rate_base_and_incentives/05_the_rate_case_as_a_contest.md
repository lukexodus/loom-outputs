## The Rate Case as a Contest

### Advance Organizer

A **rate case** is the formal proceeding in which a utility asks permission to change what customers pay. In chapter 1 you read such a filing and saw who does what: the utility asks and the commission decides. In the last unit you built the number being asked for, the **revenue requirement** (the money the utility may collect in a year):

$$
RR = r \times RB + Dep + OE
$$

- $r$: weighted average cost of capital (WACC), the blended yearly return on debt and equity
- $RB$: rate base, the investment that earns that return
- $Dep$: depreciation, the yearly payback of that investment
- $OE$: operating expense, including pass-through costs such as fuel

Income taxes are left out throughout this unit. Real filings add tax on the equity return, so a cut to that return is worth more than shown here.

The organizing idea is that **every attack lands on one term of this equation, and each term needs its own kind of evidence.**

Three new terms:

| Term | Plain meaning |
| --- | --- |
| **Intervenor** | Someone other than the utility who formally joins the case. This lets them request documents, file evidence and question witnesses. A **consumer advocate** is an intervenor (a public office or nonprofit) whose job is to speak for customers, often households. |
| **Disallowance** | The commission refuses to let some cost be recovered from customers. |
| **Settlement** | Some or all parties agree on a package and ask the commission to approve it. |

> [!question] Entry Prediction  
> Riverbend Power (a made-up utility) files: rate base $2,000M, WACC 7.5\%, depreciation $90M, operating expense $260M. The arithmetic is correct.
>
> 1. What revenue requirement is it asking for?
> 2. Must the commission grant it?
> 3. Name one term you would attack, and what you would have to show.

> [!check]- Answer & Why
>
> 1. $0.075 \times 2000 + 90 + 260 = \$500\text{M}$.
> 2. **No.** Correct arithmetic does not make the inputs justified. The commission judges whether each input is reasonable.
> 3. Any term works if evidence is attached. For example, show that a plant in rate base was an imprudent purchase, that the requested return exceeds what similar-risk investments earn, or that an expense was a one-time event. "The bill is too high" is a complaint, not evidence about a term.

### Chunked Structure & Dual Coding

#### 1. Who is in the room

| Party | Main concern | Lines it often targets |
| --- | --- | --- |
| Utility | Recover costs and earn its return | Defends every line |
| Commission staff (in many states) | Rates that are fair to both sides | Accounting, return, test year |
| Consumer advocate | Lower, justified customer bills | Return on equity, questionable spending |
| Other intervenors (large factories, environmental groups) | Their own members or goals | Specific plants, how costs are shared |

These are tendencies. Read each party's filing to see what it actually contests.

```mermaid
flowchart TD
    A["Utility files its request"] --> B["Intervenors join and demand documents"]
    B --> C["Parties file written expert evidence"]
    C --> D{"Package agreed?"}
    D -->|"Yes, by all or some"| E["Settlement filed, objectors heard"]
    D -->|"No"| F["Hearing and judge's recommendation"]
    E --> G["Commission tests the result against the record"]
    F --> G
    G --> H["Order: approve, change or reject"]
    H --> I["Possible court appeal"]
    I -.->|"Ruling struck down, sent back"| G
```

The **record** is the body of evidence formally filed in the case. The judge here is usually an **administrative law judge (ALJ)**, who runs the hearing and recommends a decision. The commissioners can accept or change that recommendation.

> **Misconception: "The commission must accept the utility's numbers as filed."**  
> It need not. The utility is the one asking, so it generally has to justify the request. California, for example, puts on the applicant the burden of proof, meaning the job of showing that what it asks is just and reasonable.  
> [cpuc.ca.gov](https://docs.cpuc.ca.gov/published/Final_decision/168807-04.htm)  
> The opposite belief is also wrong. The commission cannot cut whatever it likes. A cut needs a legal basis and support in the record.

#### 2. The attack map

| Term under attack | Typical attack | Evidence that can move the commission | If it succeeds |
| --- | --- | --- | --- |
| $RB$ (an asset) | Imprudent, or not used and useful | What managers knew **when they spent**; cheaper options actually open then; whether the asset serves customers | Disallowance |
| $r$ (return on equity) | Higher than needed to attract investors | Returns for similar-risk companies; current interest rates; financial models | Lower allowed return |
| $OE$ | Test year is not typical | Several years of history; proof a cost was one-time | Expense removed or spread over years |
| $Dep$ | Asset life assumed too short | Engineering studies; how long similar assets have lasted | Smaller yearly charge |

A full disallowance of an asset removes **both** its return and its depreciation:

$$
\Delta RR = r \times \Delta RB + \Delta Dep
$$

The money has already been spent, so the utility's shareholders absorb the loss.

#### 3. Worked example: Riverbend

The filing assumes 50% debt at 5% and 50% equity at 10%:

$$
r = 0.5 \times 5\% + 0.5 \times 10\% = 7.5\%
$$

It asks for $500M against current revenue of $450M, an increase of $50M (11.1%). Suppose the commission accepts three attacks.

| Step | What happens | Why | Change in $RR$ |
| --- | --- | --- | --- |
| A | Return on equity set at 9%, so $r = 7.0\%$ | Evidence on similar-risk returns | $0.005 \times 2000 = -\$10\text{M}$ |
| B | $200M of cost overrun found imprudent (20-year life) | It was avoidable with what was known then | $-(0.07 \times 200 + 10) = -\$24\text{M}$ |
| C | $15M storm cleanup spread over 5 years | One storm does not recur every year | $-15 + 3 = -\$12\text{M}$ |

Step B uses the **new** 7.0% return, because step A has already happened. This avoids counting the same dollars twice.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 320" width="100%" role="img" aria-label="Waterfall showing a requested increase of 50 million reduced by 10, 24 and 12 million to 4 million" font-family="sans-serif" font-size="13" fill="currentColor">  
 <title>(svg_diagram) Riverbend: requested increase to allowed increase, USD millions</title>  
 <text x="300" y="20" text-anchor="middle" font-weight="bold">Riverbend: change in yearly revenue, USD millions (svg_diagram)</text>  
 <line x1="30" y1="250" x2="570" y2="250" stroke="currentColor" stroke-width="1.5" />  
 <rect x="45" y="50" width="70" height="200" fill="`#4a7fc1`" />  
 <rect x="155" y="50" width="70" height="40" fill="`#d9822b`" />  
 <rect x="265" y="90" width="70" height="96" fill="`#d9822b`" />  
 <rect x="375" y="186" width="70" height="48" fill="`#d9822b`" />  
 <rect x="485" y="234" width="70" height="16" fill="`#3f9c6d`" />  
 <line x1="115" y1="50" x2="155" y2="50" stroke="currentColor" stroke-dasharray="4 3" />  
 <line x1="225" y1="90" x2="265" y2="90" stroke="currentColor" stroke-dasharray="4 3" />  
 <line x1="335" y1="186" x2="375" y2="186" stroke="currentColor" stroke-dasharray="4 3" />  
 <line x1="445" y1="234" x2="485" y2="234" stroke="currentColor" stroke-dasharray="4 3" />  
 <text x="80" y="43" text-anchor="middle">+50</text>  
 <text x="190" y="43" text-anchor="middle">−10</text>  
 <text x="300" y="83" text-anchor="middle">−24</text>  
 <text x="410" y="179" text-anchor="middle">−12</text>  
 <text x="520" y="227" text-anchor="middle">+4</text>  
 <text x="80" y="270" text-anchor="middle">Requested</text>  
 <text x="190" y="270" text-anchor="middle">Lower return</text>  
 <text x="300" y="270" text-anchor="middle">Disallowance</text>  
 <text x="410" y="270" text-anchor="middle">Storm cost</text>  
 <text x="520" y="270" text-anchor="middle">Allowed</text>  
 <text x="300" y="302" text-anchor="middle">Zero line = current revenue of 450</text>  
</svg>

Check by rebuilding: $0.07 \times 1800 + 80 + 248 = \$454\text{M}$. The increase falls from $50M to $4M (0.9%).

#### 4. Your turn (faded example)

> [!question] Finish the Hillcrest case  
> Hillcrest files rate base $1,000M, 50\% debt at 4\% and 50\% equity at 10\% ($r = 7\%$), depreciation $50M, operating expense $180M. Total: $300M. Current revenue: $280M.
>
> - **Step 1 (done for you):** equity return cut to 9%, so $r = 6.5\%$. Change: $-\$5\text{M}$.
> - **Step 2 (yours):** $100M of plant with a 25-year life is disallowed. Find the change.
> - **Step 3 (yours):** find the new revenue requirement and the allowed increase.

> [!check]- Answer & Why  
> **Step 2:** $-(0.065 \times 100 + 100/25) = -(6.5 + 4) = -\$10.5\text{M}$. Both the return and the yearly payback disappear.
>
> **Step 3:** $300 - 5 - 10.5 = \$284.5\text{M}$, an increase of $4.5M (1.6%) instead of $20M (7.1%).
>
> **Check:** $0.065 \times 900 + 46 + 180 = 284.5$.

#### 5. Settlement: ending the contest by agreement

A litigated case is a gamble for everyone. A settlement lets parties trade, for instance a lower return in exchange for keeping a disputed plant in rate base. Each side gives up its best outcome to avoid its worst.

It is a **proposal**, not a decision. California's commission rejects any settlement, disputed or not, unless it fits the whole record, the law and the public interest. Kansas courts likewise allow a deal that not everyone signed, provided the commission makes its own finding, backed by substantial evidence. [cpuc.ca.gov](https://docs.cpuc.ca.gov/published/Final_decision/168807-04.htm)[16jd.kscourts.gov](https://16jd.kscourts.gov/Cases-Decisions/Decisions/Published/Citizens-Utility-Ratepayer-Bd-v-Kansas-Co-1)

#### 6. A real contest: Arizona Public Service (APS), filed 2019

APS first sought $184M more per year, then trimmed the ask to $169M. Here is where different participants landed. [abc15](https://abc15.com/news/region-phoenix-metro/central-phoenix/corporation-commission-approves-aps-rate-decrease-company-prepares-to-sue)

| Position | Yearly revenue change |
| --- | --- |
| APS (revised ask) | +$169M |
| Commission staff | +$59.8M |
| Consumer advocate (Arizona calls it RUCO) | −$50.1M |
| ALJ recommendation | +$3.6M |
| **Commission decision** | **−$4.8M** |

The company's filings report the staff and advocate figures and the ALJ and final figures. These are totals including separate bill charges. Base rates alone fell by much more. [sec](https://www.sec.gov/Archives/edgar/data/7286/000076462222000093/R19.htm)[sec](https://www.sec.gov/Archives/edgar/data/7286/000076462221000076/final2021investordeckv2.htm)

Two attacks show what evidence does:

- **Return on equity.** APS's own analysis supported 9.54% to 10.42%, while RUCO's ran from 6.71% to 8.99%. The commission took RUCO's 8.9% as its starting figure, then subtracted 0.2 points over customer service. [law.counselstack.com](https://law.counselstack.com/opinion/aps-v-acc-arizctapp-2023)
- **Disallowance.** It also refused $215.5 million spent on pollution controls at the Four Corners coal plant, ruling the spending imprudent partly because the plant's expected service life had since shrunk. [law.counselstack.com](https://law.counselstack.com/opinion/aps-v-acc-arizctapp-2023)

Then APS appealed. In 2023 the court struck down the disallowance and returned the matter to the commission. Its reasons are the lesson: [law.counselstack.com](https://law.counselstack.com/opinion/aps-v-acc-arizctapp-2023)

- Prudence had to be judged as of the time of the investment, but the commission leaned on later information. [law.counselstack.com](https://law.counselstack.com/opinion/aps-v-acc-arizctapp-2023)
- Arizona starts by presuming investments prudent, and only clear and convincing evidence overturns that. Where this presumption starts differs by state. [law.counselstack.com](https://law.counselstack.com/opinion/aps-v-acc-arizctapp-2023)
- Nothing in the record showed that APS could have cancelled the project. [law.counselstack.com](https://law.counselstack.com/opinion/aps-v-acc-arizctapp-2023)

The court let the 8.9% stand but threw out the 0.2-point penalty as outside the commission's ratemaking power. The dispute ended in a settlement that the commission approved 4–1 in June 2023, with APS collecting the lost revenue over four years without interest. It added about $1.84 to the average monthly bill. [law.counselstack.com +2](https://law.counselstack.com/opinion/aps-v-acc-arizctapp-2023)

### Discriminative Contrast

| Confusable pair | First | Second | Tell them apart by asking |
| --- | --- | --- | --- |
| Disallowance vs. lower return | Removes **particular dollars** (an asset or expense) | Lowers the rate earned on **all** equity-funded rate base | "Is one item targeted, or the price of capital?" |
| Prudent vs. used and useful | Was the decision reasonable **then**? | Is the asset serving customers **now**? | "Which date does the evidence describe?" |
| Commission staff vs. consumer advocate | Examines the whole case for the commission | Argues for customers, often households | "Whose interest is this filing written for?" |
| Settlement vs. order | The parties' **proposal** | The commission's **decision** | "Can this still be rejected by the commission?" |

### Exit Check (Retrieval & Discrimination)

> [!question] 1. The quiet power plant  
> A utility's new gas plant ran only 40 hours last year. The consumer advocate asks to disallow it as not used and useful. Is the low running time enough? What evidence would help each side?

> [!check]- Answer & Why  
> **Not by itself.** A plant can be valuable by being available in the few tightest hours, or as cover for the loss of a large unit.
>
> - **Advocate:** show that reserve targets were met comfortably without it, or that cheaper resources could have covered the same hours.
> - **Utility:** show the forecast shortfall in peak hours and that the plant fills it.
>
> The question is about **capacity needed for adequacy**, not energy produced.

> [!question] 2. Hindsight  
> An advocate argues: "Fuel prices fell three years after the utility built this plant, so building it was imprudent." Predict the weakness and name better evidence.

> [!check]- Answer & Why  
> This is **hindsight**. Prudence concerns what was known or reasonably knowable at the time of the decision. Better evidence would be forecasts available then that already pointed to lower prices, ignored cheaper bids, or a point where the utility could still have stopped and did not.

> [!question] 3. Which saves customers more?  
> Rate base is $4,000M, 50\% equity-funded, and WACC is 7\%. Option A cuts return on equity by 0.5 points. Option B disallows $100M of plant whose depreciation is $5M a year. Compare the first-year effects.

> [!check]- Answer & Why  
> **A:** $0.5 \times 0.005 \times 4000 = \$10\text{M}$.
>
> **B:** $0.07 \times 100 + 5 = \$12\text{M}$.
>
> B saves slightly more. A small change in the return applies to a large base, so it can nearly match the removal of a whole asset. Check both before deciding where to fight.

> [!question] 4. The almost-unanimous deal  
> The utility, staff and factory customers sign a settlement. The consumer advocate refuses. Is the case over?

> [!check]- Answer & Why  
> **No.** The settlement is still only a proposal. The advocate can contest it, and the commission must judge whether the result is reasonable on the evidence. Many signatures may be persuasive, but they do not replace that finding.

### Retention Anchors

- **Attack a term, bring its evidence:** $r$, $RB$, $Dep$, $OE$.
- **Filed is not allowed.** The utility asks, and the commission tests.
- **Disallow an asset, lose two things:** its return and its payback.
- **Prudence has a date:** judge it by what was knowable then.
- **Settlement proposes, commission disposes.**
- **No record, no durable cut:** an unsupported win can be reversed on appeal.
- **Contrast pair:** disallowance removes dollars, a return cut changes the rate.
