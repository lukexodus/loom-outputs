## Upper-Middle Income, Unevenly

### Advance Organizer

On July 1, 2026, the World Bank moved the Philippines from lower-middle-income to upper-middle-income status, using estimates for 2025. The news is true, but many claims built on it are not. [philstar](https://www.philstar.com/business/2026/07/02/2539313/philippines-lifted-upper-middle-income-status)

**Goal:** given any speech, bill, or briefing that uses this upgrade, say what the number measures, what it can support, and what it cannot.

**What you already have:**

- **Testing a regional claim:** ask who, where, and measured how, then separate level from growth and averages from distribution.
- **Thinned industrialization:** Philippine growth leaned on services and remittances while manufacturing's role stayed weak.
- **Output versus income:** production *in* a place differs from income received *by* its residents.
- **Manila is not the country:** a national total can be heavily shaped by one region.

**Use this procedure when** someone moves from "the country is upper-middle income" to a conclusion about families, places, or policy.

> [!question] Entry Prediction  
> The national income figure is $4,850 per person. A commentator says: "So a family of four now receives about $19,400 a year, including families in the Bangsamoro region." Which two jumps in this sentence fail?

> [!check]- Answer & Why  
> **Jump 1, from a national average to what a family receives.** The figure divides all residents' income, including company and government income, by the number of people. It is not anyone's paycheck.
>
> **Jump 2, from the nation to a region.** A country-wide number carries no information about how far any one region sits above or below it.

---

### Conceptual Why + Worked Example

#### Concept 1: Income classification by national income per person

The World Bank sorts whole economies into groups using **gross national income (GNI) per capita**: the income residents receive in a year, at home or from abroad, divided by the population, children included.

To express it in US dollars, the Bank uses its **Atlas method**. This smooths the exchange rate over several years and adjusts for inflation, so one unusual currency year matters less.

| Group (classification released July 2026) | GNI per person |
| --- | --- |
| Low income | $1,175 or less |
| Lower-middle income | $1,176 to $4,635 |
| **Upper-middle income** | **$4,636 to $14,375** |
| High income | above $14,375 |

The Philippines rose to $4,850 in 2025 from $4,470 a year earlier. That clears the $4,636 line by $214: [business.inquirer.net](https://business.inquirer.net/598349/ph-attains-upper-middle-income-rank-world-bank)[bworldonline](https://bworldonline.com/top-stories/2026/07/02/760634/philippines-now-an-upper-middle-income-country-world-bank-says/)

$$
\frac{4{,}850 - 4{,}636}{4{,}636} \times 100 \approx 4.6\%
$$

The country is inside the group, but near its bottom edge. The range is wide: its top is about three times its floor.

```mermaid
flowchart TD
    A["GDP: income from production inside the country"] --> E["GNI: income received by residents"]
    B["Plus pay and property income from abroad"] --> E
    C["Minus property income paid to non-residents"] --> E
    E --> F["Divide by total population"]
    F --> G["Convert to US dollars by Atlas method"]
    G --> H["Compare with the World Bank line"]
    H --> I["One label for the whole economy"]
    T["Money gifts from emigrants"] --> P["Family budgets"]
    T -. "not counted in GNI" .-> E
    I -. "gives no label to" .-> R["Any region or household"]
```

#### Concept 2: Remittances inside national income

**Gross domestic product (GDP)** counts production inside the country. GNI adds **net primary income from abroad**: pay and property income coming in, minus property income going out. ("Property income" means earnings such as interest and dividends.)

For 2025, the Philippine Statistics Authority (PSA) figures are GDP of about ₱28.0 trillion and net primary income from abroad of about ₱4.2 trillion: [bsp](https://www.bsp.gov.ph/Statistics/Real%20Sector%20Accounts/tab29_giu.aspx)

$$
\text{GNI} \approx 28.01 + 4.19 = 32.20 \text{ trillion pesos}
$$

So about $4.19 \div 32.20 \approx 13\%$ of national income is this net inflow. Without it, the income measure would be much lower.

"Remittances" covers two kinds of money that the accounts treat differently:

| Money | Accounting label | In GNI? |
| --- | --- | --- |
| Pay earned abroad by a worker still counted as a Philippine resident | Primary income (pay for work) | Yes |
| Money sent by a relative who has settled abroad and is no longer counted as a resident | Transfer (money given, not earned here or by a resident) | No |

The PSA's net primary income includes estimated pay of overseas Filipino workers (OFWs). Its method has counted that pay whether or not it is sent home. [sec](https://www.sec.gov/Archives/edgar/data/1030717/000119312515002950/d840177d424b5.htm)[unstats.un.org](https://unstats.un.org/unsd/tradeserv/TSG%2009-04-Paris/tsg0409-21.pdf)

Two cautions follow. First, net primary income is **not** a remittance total, because it also includes property income. Second, the central bank (BSP) publishes its own remittance series, $36.6 billion in personal remittances for 2025, built with its own residency rules. Do not add it to GNI or subtract it from GNI. [asianjournal](https://asianjournal.com/philippines/philippine-cash-remittances-hit-record-35-634-billion-in-2025/)

#### Concept 3: Average versus typical household

The **average** (mean) shares the total equally on paper. The **median** is the middle household when all are lined up from poorest to richest. The median is the better picture of a "typical" household.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 170" role="img">  
<title>Average versus middle household (svg_diagram)</title>  
<text x="40" y="18" font-size="13" fill="currentColor">Five households, thousand pesos per month (svg_diagram)</text>  
<line x1="40" y1="90" x2="610" y2="90" stroke="currentColor" stroke-width="1.5" />  
<circle cx="82" cy="90" r="7" fill="currentColor" />  
<circle cx="103" cy="90" r="7" fill="currentColor" />  
<circle cx="128" cy="90" r="7" fill="currentColor" />  
<circle cx="163" cy="90" r="7" fill="currentColor" />  
<circle cx="600" cy="90" r="7" fill="currentColor" />  
<g font-size="12" fill="currentColor" text-anchor="middle">  
<text x="82" y="75">12</text>  
<text x="103" y="75">18</text>  
<text x="128" y="75">25</text>  
<text x="163" y="75">35</text>  
<text x="600" y="75">160</text>  
</g>  
<line x1="128" y1="98" x2="128" y2="130" stroke="currentColor" stroke-dasharray="4 3" />  
<text x="128" y="147" font-size="12" fill="currentColor" text-anchor="middle">middle household: 25</text>  
<line x1="215" y1="45" x2="215" y2="105" stroke="currentColor" stroke-width="2" />  
<text x="220" y="48" font-size="12" fill="currentColor">average: 50</text>  
</svg>

These are invented numbers. The average is $250 \div 5 = 50$, yet four of the five households earn less than that. If the richest household's income doubles to 320, the average jumps to 82 while the median stays at 25. **An average can rise with no change for the middle household.**

Real Philippine evidence points to a gap between the national label and family security:

- GNI per person was about ₱282,800 in 2025 (₱32.20 trillion over about 113.9 million people). Four times that is about ₱1.13 million. The PSA's family survey found average annual family income of ₱411,350. These measure different things, so GNI per person cannot stand in for household income. Even the survey figure is an average, not a median. [bangsamoro](https://bangsamoro.gov.ph/news/latest-news/barmm-posts-biggest-drop-in-family-poverty-incidence-nationwide-psa-says/)
- A 2026 World Bank study using 2023 data found that fewer than a quarter of Filipinos were securely middle class. [documents1.worldbank.org](https://documents1.worldbank.org/curated/en/099060426001524962/pdf/P500812-2582c9fc-6fb2-483e-aa7f-50090e31a48f.pdf)
- The same study found almost 60 percent living below $8.30 a day, a poverty line typical of upper-middle-income countries, measured in dollars adjusted for local prices. [documents1.worldbank.org](https://documents1.worldbank.org/curated/en/099060426001524962/pdf/P500812-2582c9fc-6fb2-483e-aa7f-50090e31a48f.pdf)

Poverty by the national line did fall sharply, to 6.4 percent of families and 9.7 percent of individuals in 2025 (preliminary). Both findings can be true, because **not poor is not the same as securely middle class**. [psa](https://psa.gov.ph/sites/default/files/phdsd/Press%20Release_Full%20Year%202025%20Official%20Poverty%20Statistics.pdf)

#### Worked Example: a bill built on the label

*Hypothetical case:* a House bill would end a national nutrition top-up everywhere. Its preamble says: "The Philippines is now upper-middle income; therefore Filipino families in every region are now middle class."

| Question | Finding | Why this step matters |
| --- | --- | --- |
| 1. What is measured? | National GNI per person, 2025 | A claim cannot exceed its measure. |
| 2. What unit does it describe? | The whole economy | A label for a nation is not a label for a family. |
| 3. What money is inside? | Domestic production plus net income from abroad | Income from abroad does not reach all households or places equally. |
| 4. How is it spread? | See the regional figures below | An average hides position around it. |
| 5. Verdict | The first clause holds; the "therefore" does not | Separate the true fact from the added conclusion. |

For question 4, use **gross regional domestic product (GRDP)** per person, the value produced in a region divided by its residents. Poverty is shown beside it as a household-based check.

| Region (2025) | GRDP per person | % of national | Families poor |
| --- | --- | --- | --- |
| Metro Manila (NCR) | ₱631,279 | 256.6 | 0.6% |
| CALABARZON | ₱232,423 | 94.5 | 2.7% |
| Central Visayas | ₱229,518 | 93.3 | 8.7% |
| Negros Island Region | ₱176,179 | 71.6 | 14.3% |
| Western Visayas | ₱173,343 | 70.5 | 5.2% |
| Ilocos | ₱172,668 | 70.2 | 4.0% |
| Bicol | ₱124,630 | 50.7 | 16.8% |
| Bangsamoro (BARMM) | ₱78,874 | 32.1 | 12.8% |
| **Philippines** | **₱245,997** | **100** | **6.4%** |

Sources: PSA regional accounts for 2025, at current prices, and PSA 2025 poverty statistics. [psa](https://psa.gov.ph/system/files/pad/3_2025%20GRDP%20Publication-signed.pdf)[psa](https://psa.gov.ph/sites/default/files/phdsd/Regional%20and%20Provincial%20Press%20Release_%202025%20Full%20Year%20Poverty%20Statistics_0.pdf)

NCR's output per person is about eight times BARMM's. Only four of the 18 regions are above the national figure: NCR, the Cordillera, Northern Mindanao, and Davao.

To see how much NCR lifts the average, remove its output and its people (about 13.9 million):

$$
\frac{28.01 - 8.75 \text{ trillion}}{113.86 - 13.86 \text{ million}} \approx ₱192{,}600
$$

The rest of the country is about 22% below the national ₱246,000.

**Conclusion for the bill:** the upgrade is not evidence that the top-up is no longer needed. Congress would need household and regional data on who receives it, their nutrition outcomes, and what happens if it ends. The World Bank label itself changes no Philippine appropriation or local tax share.

---

### Faded Example

> [!question] Complete the missing steps  
> An invented country, Isla, has 100 residents. All amounts are yearly and already converted for classification.
>
| Item | Amount |
| --- | --- |
| GDP | $400,000 |
| Pay from abroad earned by resident workers | $80,000 |
| Property income received from abroad | $10,000 |
| Property income paid to non-residents | $30,000 |
| Money gifts from settled emigrants | $50,000 |
>
> **Step 1 (done):** GNI = GDP + pay from abroad + property income received − property income paid.
>
> **Step 2:** GNI = ______ ; GNI per person = ______
>
> **Step 3:** Against the $4,636 line, Isla is ______ .
>
> **Step 4:** An official adds the gifts to GNI. The result becomes ______ , which is wrong because ______ .
>
> **Step 5:** Five households have incomes of 2, 3, 4, 5, and 26 (thousand dollars). Average = ______ ; median = ______ .

> [!check]- Answer & Why  
> **Step 2:** $400{,}000 + 80{,}000 + 10{,}000 - 30{,}000 = 460{,}000$, or $4,600 per person.
>
> **Step 3:** Lower-middle income, $36 short of the line.
>
> **Step 4:** $5,100 per person, which would wrongly move Isla up. Gifts from non-residents are transfers. They help family budgets but are not primary income of residents.
>
> **Step 5:** Average = 8; median = 4. One high income pulls the average to twice the middle household's income.

---

### Boundary Conditions & Failure Modes

**The label can change.** The World Bank updates the groups every July 1. The margin is small, and exchange rates, inflation, growth, data revisions, and the moving line all matter. [business.inquirer.net](https://business.inquirer.net/598349/ph-attains-upper-middle-income-rank-world-bank)

**GRDP is not regional GNI.** It records where production happens, not where all the income ends up. Do not convert BARMM's GRDP into dollars and compare it with $4,636. The World Bank classification gives regions no group at all.

**Prices differ by place.** A peso may buy different amounts in Manila and in Bicol, so an eightfold output gap is not automatically an eightfold living-standard gap.

**"Middle class" needs a definition.** A Philippine government think tank (PIDS) uses a broad band of 2 to 12 times the poverty line. The World Bank's "securely middle class" asks about risk of falling back. Different definitions give different shares. [remotestaff](https://www.remotestaff.ph/blog/how-to-make-dollars-online-ph-middle-class/)

**Loan effects are not instant.** Cheaper-than-market ("concessional") lending may shrink over time. In July 2026, officials said the country would keep access to concessional loans for the next three years, and the World Bank said the upgrade would not affect its lending program for the country. Other lenders set their own rules. [mb](https://mb.com.ph/2026/07/06/balisacan-reversal-of-philippine-wealth-status-now-quite-remote)[philstar](https://www.philstar.com/business/2026/07/17/2542597/world-bank-lending-program-philippines-intact-despite-umic-upgrade)

**A regional gap is not a verdict on character.** It does not show that poorer regions work less or that their people chose badly. Look at industry location, connectivity, typhoon exposure, conflict history, and government capacity.

**Devolution does not guarantee catch-up.** A larger national tax share does not ensure better services. The World Bank study notes that the sharing formula leaves highly urbanized cities with higher budgets per person, while most poor and vulnerable people live elsewhere. Local ability to spend well also varies. [documents1.worldbank.org](https://documents1.worldbank.org/curated/en/099060426001524962/pdf/P500812-2582c9fc-6fb2-483e-aa7f-50090e31a48f.pdf)

| The upgrade **can** support | It **cannot**, by itself, support |
| --- | --- |
| National GNI per person crossed the line for 2025 | The typical family is middle class |
| The measured figure rose from 2024 | Every household's income rose |
| The economy now sits in a higher World Bank group | Every region reached upper-middle income |
| Some financing terms may change later | All cheap loans and grants ended in July 2026 |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A speaker says: "BARMM has a lower family poverty rate than Bicol, so it is economically richer. And since the country is upper-middle income, both regions are too."
>
> Use these 2025 figures. GRDP per person: BARMM ₱78,874, Bicol ₱124,630, national ₱245,997. Family poverty: BARMM 12.8% (26.0% in 2023), Bicol 16.8%.
>
> Judge each claim, calculate one comparison, and name one piece of missing evidence.

> [!check]- Answer & Why  
> **"Richer": not supported.** Bicol's output per person is $124{,}630 \div 78{,}874 \approx 1.58$ times BARMM's. BARMM is at about 32% of the national figure. A poverty rate counts the share of families below a line, while GRDP per person averages production. They can rank regions differently.
>
> **"Both are upper-middle": not supported.** The classification applies to the national economy only.
>
> **What the data do show:** BARMM's measured poverty roughly halved between 2023 and 2025. That is a large change, but it does not by itself show the cause.
>
> **Useful missing evidence (any one):** median household income, income sources including money from elsewhere, local prices and poverty lines, how close non-poor families are to the line, or provincial differences within each region.

> [!question] Novel case: a foreign-service dilemma  
> *Hypothetical:* you are a Philippine diplomat. A partner government plans to end a grant for maternal health in several poorer provinces, saying: "You are upper-middle income now."
>
> What do you concede, what do you contest, what evidence do you send, and what finding would change your advice? Consider who delivers the service at home.

> [!check]- Answer & Why  
> **Concede:** the national classification is real, and the partner may have its own eligibility rules that use it. Manila cannot simply override the partner's decision about its grant.
>
> **Contest:** the inference that these provinces no longer need support. A national average describes neither them nor their typical household.
>
> **Send:** provincial poverty and health outcomes, coverage of the program, current local and national funding, and the gap left if the grant ends. A phased exit with measurable conditions is a reasonable fallback.
>
> **Check delivery:** health services are largely devolved to local governments. Do not assume their larger national tax share will fill the gap. Check each province's budget, spending priorities, and capacity.
>
> **Would change the advice:** reliable evidence that the covered provinces have secure household incomes and good maternal-health access, and that funding is already in place to continue the service.

---

### Retention Anchors

**Decision trigger:** you hear "We are upper-middle income now, **so**..." Stop at "so" and test what follows.

**Five questions:** What is measured? Which unit? What money is inside? How is it spread? What does the evidence actually support?

**Invariants:**

- The classification is a **national, per-person, one-year** income average compared with a line.
- Pay earned by resident workers abroad is in GNI. Gifts from non-resident emigrants are not.
- A national label never assigns a label to a region or household.

**Error traps:**

- Reading "upper-middle-income **country**" as "upper-middle-class **family**".
- Treating GDP, GNI, GRDP, and household income as interchangeable.
- Reading lower poverty as proof of a secure middle class.
- Letting Metro Manila's figures speak for the whole country.
