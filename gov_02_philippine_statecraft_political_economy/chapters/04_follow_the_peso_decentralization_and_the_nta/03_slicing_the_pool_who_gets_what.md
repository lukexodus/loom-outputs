## Slicing the Pool: Who Gets What

### Advance Organizer

**A puzzle first.** Davao City and Manila have almost the same number of residents: 1,848,947 and 1,902,590 in the 2024 census. Yet the indicative 2027 National Tax Allotment (NTA) gives Davao ₱11.23 billion and Manila ₱6.75 billion. That is about ₱6,070 per Davao resident and ₱3,550 per Manila resident. By the end of this unit you can explain the gap. [Wikipedia](https://en.wikipedia.org/wiki/2024_Philippine_census)[bworldonline](https://bworldonline.com/top-stories/2026/06/25/758932/lgus-tax-allotments-to-rise-11-in-2027/)

**Goal.** Compute a municipality's share by hand, and predict who gains or loses when population, land area or the number of cities changes.

**Refreshers**

- **From IRA to NTA:** local governments now share in 40% of all national taxes, based on collections from the third year before.
- **Shares and per-person figures:** a part's share is part ÷ whole, and a per-person figure is total ÷ population.

**When to use this procedure.** Use it when a news report, bill or local complaint is about how much NTA a province, city or municipality receives. A **pool** here means a fixed amount set aside for one group to divide.

> [!question] Entry Prediction  
> A toy country has five municipalities. San Alon has 60,000 residents on 50 km². Bundok has 20,000 residents on 450 km². San Alon has three times the people. Does it get three times the money, more than that, or less? Write a guess and a reason.

> [!check]- Answer & Why  
> In this toy country they get **exactly the same total**. Bundok's much larger land area makes up for San Alon's larger population, and both get an identical equal slice. The naive rule "money follows people" fails because people are only half of the formula. The worked example shows the arithmetic.

### Conceptual Why + Worked Example

#### Cut 1: across the four levels

The NTA is first divided among levels of local government: provinces 23%, cities 23%, municipalities 34% and barangays 20%. A municipality therefore never competes with a province or a city for the same slice. [lawyerly](https://lawyerly.ph/laws/l1782b)

| Level | Cut | Indicative 2027 pool | Number of units |
| --- | --- | --- | --- |
| Provinces | 23% | ₱303.56 billion | 83 |
| Cities | 23% | ₱303.56 billion | 149 |
| Municipalities | 34% | ₱448.74 billion | 1,491 |
| Barangays | 20% | ₱263.97 billion | 41,912 |

The pool figures and unit counts come from a Department of Budget and Management (DBM) memorandum as reported in June 2026. On average that is about ₱2.04 billion per city and ₱301 million per municipality. An average is not what any one place gets. [philstar](https://www.philstar.com/nation/2026/06/25/2537674/lgus-get-higher-shares-national-revenues)

#### Cut 2: within a level

For provinces, cities and municipalities, each pool is cut into three slices: 50% by population, 25% by land area and 25% in equal parts. [rappler](https://www.rappler.com/?p=97735)

```mermaid
flowchart TD
    N["NTA: total local share"] --> P["Provinces 23%"]
    N --> C["Cities 23%"]
    N --> M["Municipalities 34%"]
    N --> B["Barangays 20%: different formula"]
    M --> F1["Slice 1: 50% by population"]
    M --> F2["Slice 2: 25% by land area"]
    M --> F3["Slice 3: 25% split equally"]
    F1 --> S["One municipality's share"]
    F2 --> S
    F3 --> S
    M -. "new city: old amount moves for 3 years" .-> C
```

Provinces and cities get the same three-way cut inside their own pools.

**Why three slices?** More residents means more people to serve. More land means services must reach farther. The equal slice ensures every local government has a share. [dbm](https://www.dbm.gov.ph/index.php/management-2/4323-sec-kim-bigger-nta-for-some-lgus-covered-by-a-formula-set-by-law-never-based-on-favoritism)

In symbols, for one municipality:

$$
S = M\left(0.50\times\frac{p}{P} + 0.25\times\frac{a}{A} + 0.25\times\frac{1}{N}\right)
$$

- $S$ is its share and $M$ is the municipal pool.
- $p$ and $a$ are its population and land area.
- $P$ and $A$ are the totals for **all municipalities in the country**, not only those in its province.
- $N$ is the number of municipalities.

#### Worked example: San Alon and Bundok

The toy NTA is ₱1,000 million. All five municipalities together have 200,000 residents and 1,000 km².

**Step 1. Find the right pool.** $0.34 \times 1000 = 340$, so the pool is ₱340 million.  
*Why:* a municipality draws only from the municipal pool.

**Step 2. Cut the pool.** Population gets ₱170 million, land gets ₱85 million, and the equal slice gets ₱85 million.  
*Why:* each factor has its own fixed pot, so land never eats into the population pot.

**Step 3. Apply each place's ratio to each pot.**

| Part (₱ million) | San Alon | Bundok |
| --- | --- | --- |
| Population | (60/200) × 170 = 51.00 | (20/200) × 170 = 17.00 |
| Land area | (50/1000) × 85 = 4.25 | (450/1000) × 85 = 38.25 |
| Equal | 85/5 = 17.00 | 85/5 = 17.00 |
| **Total** | **72.25** | **72.25** |

*Why:* each ratio answers "what fraction of this pot's measure is mine?"

**Step 4. Divide by residents.**

- San Alon: ₱72,250,000 ÷ 60,000 ≈ **₱1,204 per resident**.
- Bundok: ₱72,250,000 ÷ 20,000 ≈ **₱3,613 per resident**.

*Why:* equal totals can hide very unequal resources per person.

Bundok gets three times as much per resident. That does not prove it is better served, because it also has nine times the area to cover.

#### Back to Davao and Manila

Both are cities, so their equal slices are identical. Manila has slightly more residents, so its population part is slightly larger. In the formula, only **land area** is left to put Davao far ahead, and Davao's territory is dozens of times larger than Manila's. Quezon City, with far more residents than Davao, also gets less, at ₱10.88 billion. Manila's prominence earns it no extra weight. [bworldonline](https://bworldonline.com/top-stories/2026/06/25/758932/lgus-tax-allotments-to-rise-11-in-2027/)

#### Is it political favor?

The split of the NTA is not negotiated town by town. The DBM states that it follows a formula prescribed by law, not political favoritism. Do not rest on the agency's word alone: you can recompute a share from population and land data. [dbm](https://www.dbm.gov.ph/index.php/management-2/4323-sec-kim-bigger-nta-for-some-lgus-covered-by-a-formula-set-by-law-never-based-on-favoritism)

Politics can still enter elsewhere. Congress writes the formula, Congress decides which towns become cities, and other funds outside the NTA can be allotted with more discretion.

### Faded Example

A new census shows San Alon has grown to **110,000** residents. Nothing else changes. The national total of municipal residents is now 250,000.

> [!question] Fill the blanks
>
> 1. Population pot: ₱___ million (did the pot change?)
> 2. San Alon: (___/___) × ___ + 4.25 + 17 = ₱___ million
> 3. Bundok: (___/___) × ___ + 38.25 + 17 = ₱___ million
> 4. San Alon per resident: ₱___
> 5. Who lost money without changing at all, and why?

> [!check]- Answer & Why
>
> 1. ₱170 million. The pot is fixed at half of ₱340 million, however many people there are.
> 2. (110/250) × 170 + 4.25 + 17 = **₱96.05 million**.
> 3. (20/250) × 170 + 38.25 + 17 = **₱68.85 million**.
> 4. ₱96,050,000 ÷ 110,000 ≈ **₱873**, down from ₱1,204.
> 5. Bundok and the other three towns. Bundok's residents did not move, but they are now a smaller fraction of the total.
>
> San Alon's population rose about 83%, but its money rose only about 33%, because the land and equal parts did not grow.

### City Conversion: Changing the Number of Claimants

A **component city** is a city that remains part of its province. When a municipality becomes one, it leaves the municipal pool and joins the city pool.

Under Republic Act 11683, there is a transition rule called **NTA portability**. For three years from conversion into cityhood, the new city's most recent municipal amount moves into the city pool. The implementing rules subtract it from the municipalities' total and add it to the cities' total. The enlarged city pool is then shared by formula, so the new city does **not** simply keep its old amount. [lawphil](https://lawphil.net/statutes/repacts/ra2022/ra_11683_2022.html)[lawyerly](https://lawyerly.ph/laws/l1782b)

This happens in real budgets. When Carmona in Cavite became a city, ₱286,373,393 went with it into the city allotment. That transfer ended for 2027, having reached the three-year limit. [dbm](https://www.dbm.gov.ph/wp-content/uploads/Issuances/2023/Local-Budget-Memorandum/LOCAL-BUDGET-MEMORANDUM-NO-87-A-DATED-DECEMBER-28-2023.pdf)[dbm](https://www.dbm.gov.ph/wp-content/uploads/Issuances/2026/Local-Budget-Memorandum/LOCAL-BUDGET-MEMORANDUM-NO.-94.pdf)

#### Worked example: San Alon becomes a city

Return to the **original** figures, with San Alon at 60,000 residents. The toy country has two existing cities, each with 45,000 residents and 75 km². The city pool starts at ₱230 million, so each gets ₱115 million.

**Step 1. Move the old amount.** The city pool becomes $230 + 72.25 = 302.25$. The municipal pool becomes $340 - 72.25 = 267.75$.

**Step 2. Recount the claimants.** There are now three cities (150,000 residents, 200 km²) and four municipalities (140,000 residents, 950 km²).

**Step 3. Recut each pool 50/25/25.**

- San Alon: 302.25 × (0.50×60/150 + 0.25×50/200 + 0.25×1/3) = **₱104.53 million**.
- Bundok: 267.75 × (0.50×20/140 + 0.25×450/950 + 0.25×1/4) = **₱67.57 million**.

**Step 4. After year three,** nothing is moved. The pools return to ₱230 million and ₱340 million, but San Alon stays a city.

| ₱ million | Before | Years 1–3 | Year 4 onward |
| --- | --- | --- | --- |
| San Alon | 72.25 | 104.53 | 79.54 |
| Each old city | 115.00 | 98.86 | 75.23 |
| Bundok | 72.25 | 67.57 | 85.80 |
| Other three towns together | 195.50 | 200.18 | 254.20 |

**Reading the table**

- **Old cities** lose in both periods. In years 1–3, together they lose exactly what San Alon draws above the ₱72.25 million it brought.
- **Remaining towns** can move either way in years 1–3. Recutting the smaller pool 50/25/25 leaves less in the land pot for land-heavy Bundok.
- **From year 4,** every remaining town gains, because the full pool has one fewer claimant.
- **San Alon** faces a drop in year 4 and should not treat its year 1 figure as permanent.

**Why towns still want cityhood.** Using the 2027 pools, my rough calculation of the equal slice alone is about ₱75 million per municipality and ₱509 million per city. Real city shares also depend on population and land, and transition transfers shift these figures somewhat.

**Why existing cities object.** When Congress passed laws making 16 towns into cities, including Batac, Carcar and Lamitan, the League of Cities challenged them partly because its members' allotment would shrink. The Supreme Court reversed itself repeatedly and finally upheld the laws. That dispute came before the 2022 portability rule. [rappler](https://www.rappler.com/nation/34247-league-cities-philippines-recognizes-new-cities)[Wikipedia](https://en.wikipedia.org/wiki/League_of_Cities_of_the_Philippines_v._COMELEC)

### Boundary Conditions & Failure Modes

- **Barangays use another formula.** There is ₱80,000 for each barangay with at least 100 residents, and the balance is split 60% by population and 40% equally. Never apply 50/25/25 to a barangay. [lawyerly](https://lawyerly.ph/laws/l1782b)
- **Conversion does not always touch the province.** A component city's population and land area still count toward its province. A highly urbanized city is independent of its province, so do not assume the same result there. [phalga](http://phalga.org/assets/downloads/19thVGC/Presentation%20on%20LBM%20No.%2094%20and%20FAQs%20on%20Barangay%20Budgeting_PHALGA_Iloilo.pdf)
- **Published figures can be revised.** Court rulings and updated certifications can change the computation. The 2027 numbers above are indicative, so check for a later DBM memorandum.
- **Inputs can be disputed.** A boundary ruling or new land survey changes the result even when the formula does not.
- **The formula itself can change by law.** For example, a House bill filed in 2025 seeks to add municipal waters as a factor. A filed bill is not law. [congress.hrep.online](https://docs.congress.hrep.online/legisdocs/basic_20/HB02847.pdf)
- **Money is not service.** The formula sizes an allotment. It does not show that a clinic opened or a road was repaired, so a larger share does not by itself mean better local government.

### Exit Check (Unassisted Problem & Transfer)

Work both on paper before opening the answers.

> [!question] Unassisted problem  
> Another toy country has an NTA of ₱2,000 million and 10 municipalities, with 400,000 residents and 2,000 km² in total.
>
> - Kawayan: 40,000 residents, 400 km²
> - Dalampasigan: 80,000 residents, 100 km²
>
> (a) Compute each town's share and per-resident amount.  
> (b) A boundary ruling moves 100 km² of uninhabited land from Kawayan to Dalampasigan. Recompute. What happens to the other eight towns?

> [!check]- Answer & Why  
> The municipal pool is 0.34 × 2,000 = ₱680 million. The pots are 340 (population), 170 (land) and 170 (equal).
>
> **(a)**
>
> - Kawayan: 34 + 34 + 17 = **₱85 million**, or **₱2,125** per resident.
> - Dalampasigan: 68 + 8.5 + 17 = **₱93.5 million**, or about **₱1,169** per resident.
>
> **(b)**
>
> - Kawayan: 34 + 25.5 + 17 = **₱76.5 million**.
> - Dalampasigan: 68 + 17 + 17 = **₱102 million**.
>
> The other eight are unchanged. Total land, total population and the number of towns stayed the same, so ₱8.5 million simply moved between the two parties. This is why a boundary line is also a money dispute.

> [!question] Transfer: a new bill and an accusation  
> Start again from the figures in (a). A bill would make Dalampasigan a component city, and it is enacted and ratified by local vote.
>
> 1. Compute Kawayan's share during the three-year transition and in year 4.
> 2. What happens to the province and to existing cities?
> 3. In the transition, Kawayan's mayor says the drop proves the national government is punishing him. Diagnose the claim. What evidence would change your answer?

> [!check]- Answer & Why  
> **1. Transition:** the pool is 680 − 93.5 = 586.5. There are now 9 towns, with 320,000 residents and 1,900 km².  
> $586.5 \times (0.50\times40/320 + 0.25\times400/1900 + 0.25\times1/9) \approx 83.82$, so **₱83.82 million**, slightly below ₱85 million.  
> **Year 4:** $680 \times$ the same bracket $\approx 97.18$, so **₱97.18 million**.
>
> **2.** The province's share does not change on this account, since a component city still counts in it. From year 4, existing cities lose because one more claimant shares the 23% pool. During the transition, they lose as a group only if Dalampasigan's city share exceeds the ₱93.5 million it brought. You cannot tell without city data.
>
> **3.** The formula fully reproduces the drop, so the drop alone is no evidence of punishment. The binding cause is the conversion rule. Your diagnosis should change if the official figure differs from a recomputation using certified data, and no lawful adjustment explains the difference. Even that shows an unexplained gap first, not a motive. A claim about other, more discretionary funds needs separate evidence.

### Retention Anchors

**Decision triggers**

- "How much NTA?" → Which level? Then which pool? Then which formula?
- "A town is becoming a city" → Which year after conversion?
- "They got more than us" → Compare population, area and per-resident figures before suspecting favor.

**Invariants**

- Across levels: **23 / 23 / 34 / 20**.
- Within provinces, cities and municipalities: **50 / 25 / 25**.
- A pool is shared out completely, so with a fixed pool and formula, one claimant's gain is another's loss.
- What matters is your **fraction** of the total. Growing more slowly than the others can shrink your share.

**Common error traps**

- Applying 34% directly to one municipality.
- Using provincial totals as the denominator instead of national totals for that level.
- Treating equal totals as equal resources per person.
- Forgetting that the city transition lasts only three years.
- Letting the new city keep exactly its old amount.
