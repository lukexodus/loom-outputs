## Manila Is Not the Country

### Advance Organizer

**Where you are:** Chapter 5, *Many Philippines*, Unit 28 of 51.

**What you bring:**

- **Output (ch00.it07):** gross regional domestic product (GRDP) is the value produced in a region, across agriculture, industry, and services.
- **Per-person figures (ch00.it06):** divide a total by the number of people, so that large and small places can be compared.
- **Four lenses (ch01.it03):** check the constitutional, dynastic, regional, and economic constraints. This unit sharpens the **regional** and **economic** ones.

**Problem this solves:** A bill, speech, or news item says "the Philippines" did something. You need to test *which parts of the Philippines* that statement actually fits.

> [!question] Entry Prediction  
> National output per person rose from about ₱197,100 in 2024 to ₱204,000 in 2025. There are 18 regions.
>
> 1. Did the figure rise in all 18?
> 2. How many regions were above ₱204,000: about half, or far fewer?
>
> Commit to both answers and give one reason before opening the next block.

> [!check]- Answer & Why  
> **It rose in 17 and fell in one (Bicol). Only 4 regions were above the national figure.**
>
> The national figure is all output divided by all people. One very large, high-output region can pull it well above most regions, and a rise in the combined total can hide a fall in one part.

### Concrete-to-Abstract Model

#### Concrete: one headline, three places

A reader in Metro Manila (the National Capital Region, or NCR), a reader in Bicol, and a reader in the Bangsamoro region (BARMM) all see: *"Output per person is about ₱204,000."*

| Place, 2025 | Output (₱ billion) | People (million) | Output per person (₱ thousand) |
| --- | --- | --- | --- |
| Philippines | 23,228.6 | 113.863 | 204.0 |
| NCR | 7,243.1 | 13.861 | 522.6 |
| Bicol | 644.1 | 6.334 | 101.7 |
| BARMM | 266.6 | 4.270 | 62.4 |

Billions divided by millions gives thousands, so $7{,}243.1 \div 13.861 \approx 522.6$, or about ₱522,600.

Output here is measured at **constant 2018 prices**: every year's goods and services are valued at 2018 price tags, so a change between years is not just prices going up. The figures come from the Philippine Statistics Authority's April 2026 regional accounts. The population column is worked back from its published totals and per-person figures. [psa](https://psa.gov.ph/system/files/pad/3_2025%20GRDP%20Publication-signed.pdf)

#### Representational: share of people against share of output

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 190" role="img" aria-label="NCR has about 12 percent of people and 31 percent of output">  
<title>(svg_diagram) NCR share of people versus share of output, 2025</title>  
<rect x="0" y="0" width="640" height="190" fill="`#ffffff`" />  
<text x="20" y="28" font-size="16" font-weight="bold" fill="`#111111`">(svg_diagram) NCR's slice, 2025</text>  
<text x="20" y="72" font-size="14" fill="`#111111`">People</text>  
<rect x="140" y="52" width="56" height="32" fill="`#b45309`" />  
<rect x="196" y="52" width="404" height="32" fill="`#d1d5db`" />  
<text x="168" y="73" font-size="12" text-anchor="middle" fill="`#ffffff`">12.2%</text>  
<text x="398" y="73" font-size="13" text-anchor="middle" fill="`#111111`">Everyone else: 87.8%</text>  
<text x="20" y="127" font-size="14" fill="`#111111`">Output</text>  
<rect x="140" y="107" width="143" height="32" fill="`#b45309`" />  
<rect x="283" y="107" width="317" height="32" fill="`#d1d5db`" />  
<text x="211" y="128" font-size="13" text-anchor="middle" fill="`#ffffff`">31.2%</text>  
<text x="441" y="128" font-size="13" text-anchor="middle" fill="`#111111`">All other regions: 68.8%</text>  
<text x="140" y="170" font-size="12" fill="`#111111`">Orange = National Capital Region. Grey = the other 17 regions.</text>  
</svg>

**Concept 1: metropolitan concentration (primacy).** One metropolitan area (a big city together with its neighbouring cities) holds far more of the economy than its share of people, and far more than any rival centre. NCR produced 31.2% of national output with about 12% of the people. The next largest regional economy, CALABARZON, had *more* people (about 17.2 million) but less than half of NCR's output. [psa](https://psa.gov.ph/system/files/pad/3_2025%20GRDP%20Publication-signed.pdf)

#### Abstract: two calculations you must not confuse

**Concept 2: regional product per person.**

$$
\text{regional figure} = \frac{\text{that region's output}}{\text{that region's residents}}
$$

**Concept 3: national average versus regional spread.** The national average combines everyone first:

$$
\text{national figure} = \frac{\text{all regions' output added}}{\text{all regions' residents added}}
$$

It is **not** the simple average of the regional figures, because bigger populations carry more weight. Take only NCR and BARMM:

- Combined correctly: $(7{,}243.1 + 266.6) \div (13.861 + 4.270) \approx 414.2$ thousand
- Simple average of the two: $(522.6 + 62.4) \div 2 = 292.5$ thousand

**Spread** is how far apart the regions are. In 2025, NCR's figure was about 8.4 times BARMM's. Only NCR, the Cordillera, Northern Mindanao, and Davao Region stood above the national figure. The other 14 were below it.

```mermaid
flowchart TD
    H["National headline"] --> T["Get output and residents for each region"]
    T --> P["Divide: output per person, region by region"]
    T --> N["Add all output and all residents, then divide"]
    P --> A{"Same year: is the region near, above, or below the nation?"}
    N --> A
    P --> B{"Same region: did it rise or fall since last year?"}
    A --> V["Name the regions where the headline is false"]
    B --> V
```

**The invariant (what always holds):** a national figure describes the combined whole. By itself it tells you neither the figure for any one region nor which way that region moved.

#### Why a bill reader cares

Suppose a hypothetical bill requires local governments to spend ₱1,000 per resident on a new service. That equals about **0.2%** of output per person in NCR, **1.0%** in Bicol, and **1.6%** in BARMM. The same peso rule is a much heavier lift where the local economy is smaller.

Regional output is **not** a local government's revenue, so treat this as a warning sign, then check actual local income and transfers. Remember too that the National Tax Allotment formula within provinces, cities, and municipalities uses population, land area, and equal shares. Output per person is not one of its inputs. Handing a duty to local governments therefore does not by itself show they can deliver it well.

### Worked → Faded Practice + Misconception Repair

#### Worked example

**Claim:** *"Filipinos in every region produced more per person in 2025."*

| Place | 2024 output (₱ bn) | 2024 people (m) | 2025 output (₱ bn) | 2025 people (m) |
| --- | --- | --- | --- | --- |
| Philippines | 22,249.1 | 112.885 | 23,228.6 | 113.863 |
| NCR | 6,941.1 | 13.788 | 7,243.1 | 13.861 |
| Bicol | 640.8 | 6.279 | 644.1 | 6.334 |
| BARMM | 253.9 | 4.203 | 266.6 | 4.270 |

**Step 1: divide every row, for both years.** *Why:* totals cannot be compared fairly across places with different populations.

| Place | 2024 (₱ thousand) | 2025 (₱ thousand) | Change |
| --- | --- | --- | --- |
| Philippines | 197.1 | 204.0 | +6.9 |
| NCR | 503.4 | 522.6 | +19.2 |
| Bicol | 102.1 | 101.7 | −0.4 |
| BARMM | 60.4 | 62.4 | +2.0 |

**Step 2: compare each region with itself.** *Why:* the claim is about movement. Bicol fell.

**Step 3: explain the surprise.** Bicol's total output **rose**, from 640.8 to 644.1. But its population also rose. To keep 2024's per-person figure with 2025's residents, it needed:

$$
102.05 \times 6.334 \approx 646.4
$$

It produced 644.1, which was not enough.

**Step 4: compare each region with the nation.** *Why:* "rising" does not mean "close to average." BARMM rose, yet stood at only about 31% of the national figure.

**Verdict:** The claim is false for Bicol. The national rise is still true. All 18 regional economies grew in total in 2025, which is exactly why you must check per person as well. [psa](https://psa.gov.ph/system/files/pad/3_2025%20GRDP%20Publication-signed.pdf)

#### Faded practice: take Manila out

> [!question] Your turn  
> Claim: *"Outside Metro Manila, output per person is also about ₱204,000."* Use the 2025 figures.
>
> - **Step 1 (done):** output outside NCR $= 23{,}228.6 - 7{,}243.1 = 15{,}985.5$ billion.
> - **Step 2 (you):** find the number of people outside NCR.
> - **Step 3 (you):** find output per person there, and judge the claim.

> [!check]- Answer & Why  
> **Step 2:** $113.863 - 13.861 = 100.002$ million.
>
> **Step 3:** $15{,}985.5 \div 100.002 \approx 159.9$, or about ₱159,900. The claim is **false**: the figure is about ₱44,000 lower.
>
> **Why subtract before dividing:** NCR's output and its residents must leave together. Removing just one would mix two different groups of people. Note that ₱159,900 is still a combined figure, so it does not describe each of the other 17 regions.

#### Misconception repair

**"What is true of Metro Manila is true of the Philippines."** False. Agriculture, forestry, and fishing are about 0.01% of NCR's output, but about 23% of SOCCSKSARGEN's and 29% of BARMM's. A farm measure that looks minor from Manila can be central elsewhere. NCR is mostly services, while CALABARZON was the one region where industry led. [psa](https://psa.gov.ph/system/files/pad/3_2025%20GRDP%20Publication-signed.pdf)

**"A rising national average means every region is rising."** False. Bicol in 2025 is your counterexample. A gain elsewhere can outweigh its fall in the combined figure.

**A trap to avoid next: "Bicol fell, so its people or officials failed."** The table shows **where** something happened, not **why**. Before blaming anyone, ask what rules, incentives, capacity, or events would have faced an honest successor too (the replacement test).

### Exit Check (Production & Transfer)

> [!question] An unseen country  
> These are invented figures, at fixed prices.
>
| Region | Year 1 output (₱ bn) | Year 1 people (m) | Year 2 output (₱ bn) | Year 2 people (m) |
| --- | --- | --- | --- | --- |
| Capital | 5,000 | 10 | 5,400 | 10 |
| Coast | 1,500 | 10 | 1,560 | 10 |
| Uplands | 1,000 | 10 | 1,040 | 10.5 |
>
> A legislator says: *"National output per person rose, so every region improved, and the typical region now matches the national figure. We can end the Uplands support fund."*
>
> 1. Compute the national and regional per-person figures for both years.
> 2. Which parts of the claim are false, and for whom?
> 3. Explain causally how the national figure can rise while one region falls.
> 4. Name one thing this table cannot settle.

> [!check]- Answer & Why  
> **1. Figures (₱ thousand)**
>
| Place | Year 1 | Year 2 |
| --- | --- | --- |
| National | $7{,}500 \div 30 = 250.0$ | $8{,}000 \div 30.5 \approx 262.3$ |
| Capital | 500 | 540 |
| Coast | 150 | 156 |
| Uplands | 100 | about 99.0 |
>
> **2.** The national rise is true. "Every region improved" is false for the Uplands. "The typical region matches the national figure" is false for both the Coast and the Uplands, which are far below it. Only the Capital is above.
>
> **3.** The national figure adds all output and all people before dividing. The Capital supplies 400 of the 500 billion in added output, which outweighs the Uplands' problem. In the Uplands, output rose but residents rose by proportionally more, so each resident's share shrank.
>
> **4.** Any one of these: *why* the Uplands fell; what households there actually *receive*, including money earned elsewhere and sent home; or whether the fund works. So the table does not justify ending the fund, and it does not by itself prove the fund should stay.

### Retention Anchors

**Core primitives**

- **Primacy:** one metro area's share of the economy far exceeds its share of people and dwarfs rival centres.
- **Regional product per person:** a region's output ÷ its residents.
- **Average versus spread:** total ÷ total gives the national figure; the regional rows show how far apart places are.

**Causal edges**

- A large, high-output NCR → national figure pulled above most regions.
- Population rising proportionally faster than output → output per person falls, even though total output rises.
- Gains in heavily weighted places → national figure can rise while a region falls.

**Boundary conditions**

- Output is counted where it is **produced**. It is not a paycheck or household income, and remittances from abroad can matter greatly.
- Use constant prices to compare years. At each year's own prices, Bicol's per-person figure *appears to rise*.
- A regional figure is also a combined figure. It does not describe every province or person inside the region.
- These 2025 figures use population projections based on the 2020 census, and this edition counts Sulu within Zamboanga Peninsula. Later revisions may change them. [psa](https://psa.gov.ph/system/files/pad/3_2025%20GRDP%20Publication-signed.pdf)

**One-line test:** *Which region, per how many people, compared with what?*
