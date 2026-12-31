## From IRA to NTA: The Mandanas Shift

### Advance Organizer

You are in Chapter 4, following public money from the taxpayer to the local government unit (LGU). Three ideas carry over:

- **What moved down:** the 1991 Local Government Code handed LGUs services such as health, agriculture and social welfare.
- **Checks between branches:** the Supreme Court can strike down words in a law that conflict with the Constitution.
- **Shares:** a percentage means little until you know what it is a percentage *of*.

This unit solves one problem: **how big is the total pool of national tax money that all LGUs share in a given year?**

That pool used to be called the **Internal Revenue Allotment (IRA)**. It is now called the **National Tax Allotment (NTA)**.

> [!question] Entry Prediction  
> The 2021 pool (IRA) was ₱695.5 billion. The 2022 pool (NTA) was ₱959.04 billion, after a Supreme Court ruling took effect.
>
> 1. Did the LGUs' legal percentage rise above 40%?
> 2. Which year's tax collections produced the 2022 figure: 2022, 2021 or 2019?

> [!check]- Answer & Why
>
> 1. **No.** It stayed at 40%. The ruling widened the total that the 40% is applied to, called the **base**.
> 2. **2019.** The law looks at the third year before the budget year.
>
> The pool rose about 37.9%, but the ruling did not cause all of that. The collection year also moved from 2018 to 2019, so two things changed at once.

### Concrete-to-Abstract Model

#### A grounded case

Picture a hypothetical town in mid-2022. The mayor learns that the town's 2023 allotment will shrink, although national tax collections have started recovering from the pandemic. A councilor says the mayor failed to lobby hard enough.

The national record points elsewhere. The total pool fell from ₱959.0 billion in 2022 to ₱820.3 billion in 2023 because the base year, 2020, had lower collections during COVID-19. [dbm](https://www.dbm.gov.ph/wp-content/uploads/DBCC/2023/NG-Disbursements_April%202023_for%20posting.pdf)

Apply the **replacement test**: an honest, hardworking successor would have faced the same national drop. The cause is a rule about timing, not the mayor's character.

#### The ruling in plain words

The Constitution (Art. X, Sec. 6) gives LGUs a "just share, as determined by law, in the national taxes." The 1991 Code (Sec. 284) had narrowed this to national **internal revenue** taxes. In practice, the old allotment came only from collections of the Bureau of Internal Revenue (BIR). [business.inquirer.net](https://business.inquirer.net/?p=350564)

In the **Mandanas-Garcia** cases, decided in 2018 and affirmed in 2019, the Supreme Court declared the phrase "internal revenue" in Section 284 unconstitutional and deleted it. The base now includes money such as tariffs and customs duties collected by the Bureau of Customs. [elibrary.judiciary.gov.ph](https://elibrary.judiciary.gov.ph/thebookshelf/showdocs/1/65063)

#### Picture it

The figures below are hypothetical, in billions of pesos. "Customs" means everything the Bureau of Customs collects, including taxes on imports.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 250" width="100%" role="img" aria-label="The same 40 percent applied to a narrow base gives 300; applied to a wider base gives 400">  
<title>(svg_diagram) Same 40%, bigger base</title>  
<g fill="currentColor" font-family="sans-serif" font-size="14">  
<text x="40" y="28" font-weight="bold">(svg_diagram) OLD RULE: base = BIR only = ₱750</text>  
<rect x="40" y="40" width="375" height="40" fill="none" stroke="currentColor" stroke-width="2" />  
<rect x="415" y="40" width="125" height="40" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="6 5" />  
<rect x="40" y="40" width="150" height="40" fill="currentColor" fill-opacity="0.35" />  
<text x="425" y="65" font-size="12">Customs: ignored</text>  
<text x="40" y="100">Shaded: 40% × 750 = ₱300</text>  
<text x="40" y="150" font-weight="bold">SINCE 2022: base = BIR + Customs = ₱1,000</text>  
<rect x="40" y="162" width="375" height="40" fill="none" stroke="currentColor" stroke-width="2" />  
<rect x="415" y="162" width="125" height="40" fill="none" stroke="currentColor" stroke-width="2" />  
<rect x="40" y="162" width="150" height="40" fill="currentColor" fill-opacity="0.35" />  
<rect x="415" y="162" width="50" height="40" fill="currentColor" fill-opacity="0.35" />  
<text x="290" y="187" font-size="12">BIR ₱750</text>  
<text x="470" y="187" font-size="12">Customs ₱250</text>  
<text x="40" y="224">Shaded: 40% × 1,000 = ₱300 + ₱100 = ₱400</text>  
</g>  
</svg>

The shaded **fraction** of the base is identical in both rows. The **base** is what grew.

#### The invariant

An **invariant** is the relationship that stays true when the numbers change. For budget year $Y$:

$$
L_Y = 0.40 \times B_{Y-3}
$$

- $L_Y$ is the local pool in year $Y$.
- $B_{Y-3}$ is the includable national taxes actually collected three years earlier.

```mermaid
flowchart LR
    A["Year Y−3: national taxes collected"] --> B["BIR, Customs, Treasury certify totals"]
    B --> C["Take 40%"]
    C --> D["Year Y: NTA pool for all LGUs"]
    E["Constitution: share comes from national taxes"] -. "shapes the base" .-> B
    F["Congress: Local Government Code"] -. "sets 40% and 3-year lag" .-> C
```

Why look back three years? A finished year gives an actual, certified total instead of a forecast, so LGUs can plan ahead. [Inference]

#### Which rule sits where?

| Rule | Source | What it takes to change it |
| --- | --- | --- |
| The share comes from **national taxes** | Constitution | Constitutional change, or a new Court reading |
| **40%** of the base | Statute (Sec. 284) | A new law, and the share must still be "just" |
| **Third preceding year** | Statute (Sec. 284) | A new law |

### Worked -> Faded Practice + Misconception Repair

#### Worked example: rebuild the 2027 pool's base

**Given:** the 2027 pool includes ₱990.68 billion from BIR collections, ₱329.09 billion from Customs collections and ₱63.6 million from collections certified by the Treasury. These are the LGUs' portions, not total collections. [business.inquirer.net](https://business.inquirer.net/595205/lgus-get-p1-32-t-national-tax-share)

**Step 1. Find the base year.** $2027 - 3 = 2024$.  
*Why:* the year you are budgeting for is not the year the money was measured. The budget department confirms that the 2027 shares rest on actual 2024 collections. [dbm](https://www.dbm.gov.ph/wp-content/uploads/Issuances/2026/Local-Budget-Memorandum/LOCAL-BUDGET-MEMORANDUM-NO.-94.pdf)

**Step 2. Add the portions, using one unit.** ₱63.6 million is ₱0.06 billion.

$$
990.68 + 329.09 + 0.06 = 1{,}319.83 \text{ billion}
$$

*Why:* mixing millions with billions would wreck the total.

**Step 3. Solve the share equation for the base.**

$$
B_{2024} = \frac{1{,}319.83}{0.40} \approx 3{,}299.6 \text{ billion}
$$

*Why:* if 40% of the base is the pool, then dividing the pool by 0.40 recovers the base. The includable base was about ₱3.30 trillion. [Inference]

**Step 4. Roughly test a BIR-only world.** The BIR portion alone is ₱990.68 billion, only about **30%** of the full base. [Inference] This is an approximation, since the old computation also differed in smaller details.

*Why it matters:* adding Customs and other collections made the pool about one-third larger than the BIR portion alone, with the percentage still at 40. [Inference]

#### Faded practice: you finish it

> [!question] Explain the 2023 drop  
> The pool was ₱959.04 billion in 2022 and ₱820.27 billion in 2023.
>
> 1. The base year for 2023 was ______.
> 2. Implied base for 2022: $959.04 \div 0.40 =$ ______.
> 3. Implied base for 2023: ______.
> 4. The pool changed by ______%. The base changed by ______%.
> 5. Why do the two percentages in line 4 relate that way?

> [!check]- Answer & Why
>
> 1. **2020.**
> 2. **₱2,397.60 billion.**
> 3. $820.27 \div 0.40 \approx$ **₱2,050.68 billion.**
> 4. **Both fell about 14.47%.**
> 5. The rate stayed at 0.40 in both years. When you multiply by a fixed number, the result moves in the same proportion as the base. The whole fall therefore comes from the base.

#### Misconception 1: "Mandanas raised the local share above 40%"

It did not. The Court said that unless Congress amends the law, the rates already in Section 284 apply. [elibrary.judiciary.gov.ph](https://elibrary.judiciary.gov.ph/thebookshelf/showdocs/1/65063)

The confusion comes from using the **wrong denominator** (the number you divide by). Divide the new 2027 pool by the BIR-only base:

$$
\frac{1{,}319.83}{990.68 \div 0.40} \approx 53.3\%
$$

That 53.3% compares a new pool with an old base, so it is not the legal share. [Inference]

There was a real disagreement, though. Justice Leonen dissented, arguing that Congress had discretion to set both the base and the rate, and that deleting the words enlarged the LGUs' allocation beyond what Congress intended. The majority held that Congress may determine the just share, but may not replace the Constitution's base of national taxes with a narrower one. [elibrary.judiciary.gov.ph](https://elibrary.judiciary.gov.ph/thebookshelf/showdocs/1/65063)

#### Misconception 2: "This year's allotment comes from this year's collections"

It comes from collections **three years earlier**. The 2020 pandemic shock therefore showed up in the 2023 pool.

This also explains when the ruling took effect. It applied only going forward, starting with the 2022 budget, and LGUs' claims for past shortfalls were dismissed. The 2022 pool used 2019 collections, but it was computed under the new base. [elibrary.judiciary.gov.ph](https://elibrary.judiciary.gov.ph/thebookshelf/showdocs/1/65063)

#### Two limits on "all national taxes" and "more money"

- **Not literally every peso.** Collections going to special-purpose funds and certain allotments tied to natural resources are excepted. A portion of taxes collected in the Muslim Mindanao autonomous region is also reserved for that region. The ruling addressed the former region (ARMM), since replaced by the Bangsamoro (BARMM) under a newer law. [elibrary.judiciary.gov.ph](https://elibrary.judiciary.gov.ph/thebookshelf/showdocs/1/65063)
- **A bigger pool does not prove better services.** An executive order in 2021 responded to the ruling by ordering full devolution of certain national functions to LGUs. More money can arrive with more work. [elibrary.judiciary.gov.ph](https://elibrary.judiciary.gov.ph/thebookshelf/showdocs/5/93594)

### Exit Check (Production & Transfer)

> [!question] 1. Explain the mechanism  
> In three sentences or fewer, explain to a new councilor why the pool can grow under Mandanas while the percentage stays the same, and why this year's boom may not help this year's budget.

> [!check]- Answer & Why  
> **Model answer:** The law still gives LGUs 40%, but the Court required the 40% to be taken from national taxes generally, not just internal revenue taxes. A wider base makes 40% of it larger. The base is measured three years back, so this year's boom affects the pool three years from now.
>
> **Why this works:** it separates the three moving parts: **rate**, **base** and **timing**. If your answer said "the share increased," specify whether you mean the peso amount or the legal percentage.

> [!question] 2. Diagnose an unseen bill  
> A hypothetical bill says: "LGUs shall receive **45%** of national **internal revenue** taxes collected in the **third preceding** fiscal year." A sponsor calls it a raise.
>
> Assume that in the base year, all includable national taxes were ₱4,000 billion, of which internal revenue taxes counted under the bill were ₱3,000 billion.
>
> (a) Compare the pools. (b) Which constraint stops the bill first? (c) What one change in wording would alter your diagnosis?

> [!check]- Answer & Why  
> **(a)** Under the current rule: $0.40 \times 4{,}000 = 1{,}600$ billion. Under the bill: $0.45 \times 3{,}000 = 1{,}350$ billion. The "raise" **cuts** the pool by ₱250 billion, because the smaller base outweighs the higher rate.
>
> **(b)** The **constitutional constraint** binds first. The bill restores the narrower base that Mandanas rejected. Congress has room to set the rate by law, but not to shrink the base this way. The arithmetic is a further political problem for the sponsor, but it is not the legal defect.
>
> **(c)** Replace "national internal revenue taxes" with "national taxes." The base defect disappears, and 45% would give ₱1,800 billion. The question then becomes whether Congress is willing and able to give up the extra ₱200 billion for national spending.

### Retention Anchors

**Core primitives**

- **NTA:** the pool of national tax money shared by LGUs, formerly the IRA.
- **Rate:** 40%.
- **Base:** includable national taxes, not only BIR collections.
- **Base year:** budget year minus three.

**Causal edges**

- Words "internal revenue" deleted → wider base → larger pool at the same 40%.
- Collections rise or fall in year $Y-3$ → pool rises or falls in year $Y$.
- For 2027: 2024 collections → a pool of ₱1,319,834,557,000. [dbm](https://www.dbm.gov.ph/wp-content/uploads/Issuances/2026/Local-Budget-Memorandum/LOCAL-BUDGET-MEMORANDUM-NO.-94.pdf)

**Boundary conditions**

- "40% of the base" is **not** 40% of the national budget. The 2022 pool was about 19.10% of that year's national budget. [legacy.senate.gov.ph](https://legacy.senate.gov.ph/publications/SEPO/AAG%20IRA%20in%202022__21March2022.pdf)
- The law allows a reduction if the national government has an unmanageable public sector deficit. The President needs specified recommendations and consultations, and the allotment cannot go below 30% of the base. [elibrary.judiciary.gov.ph](https://elibrary.judiciary.gov.ph/thebookshelf/showdocs/1/65063)
- This formula gives the **total** pool only, not any one LGU's amount.
- A peso increase between two years can mix a rule change with ordinary growth in collections. Separate the two before assigning credit.
