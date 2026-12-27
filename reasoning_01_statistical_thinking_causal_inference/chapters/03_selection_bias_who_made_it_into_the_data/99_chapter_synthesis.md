## Chapter 3 Synthesis: Selection Bias: Who Made It Into the Data

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    T["Target population: whom the claim is about"] --> F["Gate 1: list actually sampled"]
    F -->|"on the list"| R["Gate 2: chooses to reply or join"]
    R -->|"takes part"| S["Gate 3: stays or survives to measurement"]
    S -->|"still there"| D["Gate 4: query, join or dropna keeps the row"]
    D --> V["Visible data"]

    F -.->|"not listed"| M["Missing cases"]
    R -.->|"silent"| M
    S -.->|"quit or lost"| M
    D -.->|"filtered out"| M

    A["Cause A: trait or treatment"] --> C{"Collider: getting in"}
    B["Cause B: trait or outcome"] --> C
    C -->|"keep only those who got in"| L["Link between A and B can be made or distorted"]
    L --> V

    M --> Q{"Do the missing differ on what the claim is about?"}
    Q -->|"yes"| X["Tilt: inflate, shrink, hide or flip"]
    Q -->|"no"| O["This gate does little harm to this claim"]
    Q -->|"unknown"| I["Get outside information"]
    X --> V
    V --> K["Claim"]
```

### Side-by-Side Discrimination Table

These overlap. The first five describe **where** cases get lost, while collider selection describes **the causal shape** that can make a gate distort a link.

| Concept | The gate | Use this lens when | Don't confuse it with | Failure mode |
| --- | --- | --- | --- | --- |
| **Survivorship bias** | Lasting long enough to be seen | You see winners, survivors or things still around | Attrition, where you usually know who started | Crediting a survivor trait without checking the non-survivors |
| **List mismatch** | Being on the list you sampled | Some of the target could never be asked | Nonresponse, where people were asked and stayed silent | Surveying a bigger slice of the wrong list |
| **Self-selection** | Choosing to be counted | People opt in to a poll, review or program | Random assignment, which decides the group but not who stays or replies | Reading volunteers as typical |
| **Nonresponse bias** | Answering when asked | Silent people may differ on the thing measured | A low response rate alone, which is a warning and not proof of bias | Assuming repliers speak for the silent |
| **Differential attrition** | Remaining until the final measurement | Groups lose different amounts or kinds of people | Equal dropout *rates*, which can hide different *reasons* | Comparing finishers as if they were the original groups |
| **Collider selection** (Berkson) | An effect of two causes | Either of two things helps a case get in | A confounder, which is a shared *cause* | Explaining a trade-off that the gate created |

The key contrast for adjustment: controlling for a confounder can reduce bias, but conditioning on a collider can create it.

### Interleaved Practice Set

> [!question] Problem 1: The job-placement banner  
> A coding bootcamp advertises "92% of graduates who answered our survey work in tech." You learn that 400 people enrolled, 250 graduated, 100 answered and 92 of those work in tech.
>
> What is the lowest and highest possible tech-employment share among **graduates**? What share of **enrollees** is *known* to work in tech?

> [!check]- Answer & Why
>
> - **Among graduates:** the lowest is 92/250 = **36.8%** (none of the 150 silent graduates work in tech). The highest is (92 + 150)/250 = **96.8%** (all of them do).
> - **Among enrollees:** 92/400 = **23%** are known to work in tech.
>
> There are two gates: finishing the program and answering the survey. Both could be linked to employment. Even a complete count of all 400 would not show that the bootcamp *caused* the jobs, because you still need a comparison group.

> [!question] Problem 2: The two-year review  
> A company hired people who had a strong portfolio **or** a strong interview. It now studies only employees who have stayed two years, and finds that better interview scores go with weaker portfolios. A manager concludes, "Practicing for interviews makes people worse builders."
>
> What is wrong, and what data would you ask for?

> [!check]- Answer & Why  
> The hiring door can create this trade-off by itself. People weak on both were never hired, so a hire with a weak portfolio probably got in through the interview.
>
> Staying two years is a second gate. If it depends on either skill, it can distort the link further.
>
> Ask for scores for **all applicants**, including those rejected and those who left. Seeing the link among all applicants would tell you whether the gates made it. Even a link found there would not show that interview practice *causes* weaker building.

> [!question] Problem 3: The 4.8-star app  
> A fitness app asks for a rating only after a 30-day streak. Of 10,000 installs, 1,200 reached day 30 and 300 rated it, averaging 4.8 stars. The team says, "With 100,000 installs, the rating will be trustworthy as a measure of what users think."
>
> Are they right?

> [!check]- Answer & Why  
> No. Only **3%** of installs rated the app (300/10,000). Users had to survive 30 days (1,200, or 12%) and then choose to reply (25% of those prompted).
>
> People who disliked the app probably had less reason to keep a streak, so the rating likely runs high. The size of the tilt cannot be read from these ratings.
>
> Ten times the installs through the same gates gives a steadier number with the same bias. A better step is to ask a random sample of *all installers* early, then follow up with those who do not reply or stop using the app.

> [!question] Problem 4: The tutoring trial  
> Students are randomly assigned, 100 to tutoring and 100 to no tutoring. In the tutoring group, 30 leave before the exam, and 42 of the remaining 70 pass. In the control group, 5 leave, and 62 of the remaining 95 pass.
>
> Completer pass rates are 60% with tutoring and about 65% without. Did tutoring hurt?

> [!check]- Answer & Why  
> You can't tell from this. Count the possible results for all who started:
>
| Group | If no leaver would pass | If every leaver would pass |
| --- | --- | --- |
| Tutoring | 42% | 72% |
| Control | 62% | 67% |
>
> The ranges overlap. Suppose strong students left tutoring because they felt they did not need it, and 24 of those 30 would have passed. Tutoring's rate becomes 66%. If 3 of the 5 control leavers would have passed, control's rate becomes 65%, and the direction **flips**.
>
> Those leaver outcomes are assumptions, not data. Randomization made the groups comparable at the start, but dropout can undo that. Find out who left and why, and try to obtain their exam results.

### Novel Transfer Challenge

> [!question] The lender's model  
> A lender approves a loan if the applicant has **high income or long employment**. An analyst builds a repayment model using:
>
> 
>
```sql
SELECT * FROM applications a
JOIN loans l ON l.application_id = a.id
WHERE a.approved = TRUE;
```
>
> The analyst then runs `dropna()` on `final_status`. In the remaining rows, short-employment borrowers repay about as often as long-employment borrowers. The model also scores well on a held-out test set.
>
> The proposal is to remove employment length from the approval rule. Audit it using **Claim → Trail → Ties → Mark → Tilt**.

> [!check]- Answer & Why  
> **Claim:** Employment length does not matter for repayment among future applicants, so it can be dropped.
>
> **Trail:** Someone had to apply, be approved, take the loan (the inner join) and have a recorded final status (`dropna()`).
>
> **Ties:**
>
> - Approval depends on both income and employment length, so it is a shared effect of the two.
> - Taking the loan may depend on what other offers a person had.
> - A missing status may mean the loan is still open, was transferred or was lost in record-keeping. Some of these may be linked to repayment.
>
> **Mark:** Approval is the clearest warning. A short-employment borrower got in **only** through high income. The comparison is therefore between unusually high-income short-tenure people and a broader mix of long-tenure people. Check the join and `dropna()` by counting who disappeared at each step.
>
> **Tilt:** If income and long employment both help repayment, higher income among short-tenure borrowers can **hide** the value of employment length. The direction of the other gates is unknown without more information.
>
> **What can still be learned:** Among high-income applicants, the rule admits both short and long tenure, so comparing them *at similar incomes* is more informative. That holds only if approval and the later gates do not also depend on unrecorded things linked to repayment. It says nothing about applicants with low income and short employment, because none were approved.
>
> **Why the test score doesn't rescue it:** The held-out rows passed through the same gates. The score describes performance on people like those already selected, not on all applicants.
>
> **What would help:** Recover the missing statuses. If it is ethically, legally and financially acceptable, approve a small random sample of applicants who would otherwise be rejected, with capped loan sizes, and track **all** of them.
