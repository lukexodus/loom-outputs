## Can soil store it all? Testing carbon-farming promises

### Advance Organizer

You've drawn the box around a food product from fertilizer plant to fork. Now one item inside that box needs care: a claim that farm soil **takes carbon out of the air** and cancels the farm's emissions. "Carbon farming" means managing land to do this. Buyers may pay for it, often as a **carbon credit** (a payment per tonne of CO2 said to be removed or avoided).

Three refreshers:

- **Organic matter** is the soil's sponge and pantry: decaying plant and animal material that holds water and releases nutrients.
- **Tillage** (ploughing) trades weed control against erosion risk and disturbance of the soil.
- **The box**: what you count depends on where you draw the system boundary.

| New term | Plain meaning |
| --- | --- |
| **Soil carbon storage** | A *rise* in the carbon held in a field's soil, drawn from the air by plants |
| **Saturation** | The rise slows and stops as soil reaches a new, higher level |
| **Reversibility** | Stored carbon can go back to the air |

One conversion to learn first. A CO2 molecule is one carbon atom (weight 12) plus two oxygen atoms (16 each), for a total of 44. So **1 tonne of stored carbon (C) = 44 ÷ 12 ≈ 3.67 tonnes of CO2**.

> [!question] Entry Prediction  
> A 100-hectare farm emits 200 tonnes of CO2-equivalent every year. It starts growing cover crops, and in year 1 its soil takes in carbon worth 183 tonnes of CO2. The practice and the weather stay the same. What does the soil take in during **year 20**?
>
> A) About 183 t B) More than 183 t, as the soil gets healthier C) About 70 t D) Exactly zero
>
> Commit to one, and say why.

> [!check]- Answer & Why  
> **C, about 70 t** in the example built below. The more carbon the soil holds, the more it loses each year, so the *net* gain shrinks. A is the tempting choice because it treats year 1 as a permanent rate. B overlooks the growing losses. D is where the field is heading, but it isn't there by year 20.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: One field

The farm's soil holds **40 tonnes of carbon per hectare** (t C/ha), and that number has been steady for years. Steady means that what goes in equals what goes out:

- **In:** 2.0 t C per hectare per year from roots, crop leftovers and manure.
- **Out:** decomposers (soil microbes and small animals) eat organic matter and breathe out CO2. Here they use up 5% of the stock each year: 0.05 × 40 = 2.0 t C.

Now the farmer plants cover crops in the gap between harvests. The input rises to **2.5 t C** per year. In year 1 the loss is still 2.0, so the soil gains 0.5 t C per hectare.

That rate is realistic in size. One global review found a mean of 0.56 tonnes of carbon per hectare per year from cover cropping. Another, using different data, found 0.32. Rates vary a lot between places. [osti](https://www.osti.gov/biblio/1688423)[adsabs.harvard.edu](https://ui.adsabs.harvard.edu/abs/2015AgEE..200...33P)

But next year the stock is 40.5, so decomposers have more to eat and the loss is slightly larger.

#### Step 2: The picture

```mermaid
flowchart LR
    A[CO2 in the air] -->|plants capture it| P[Plants]
    P -->|roots and residue: IN| S[(Soil carbon STOCK)]
    S -->|decomposers breathe: OUT| A
    S -.->|bigger stock means bigger OUT| S
```

Picture a water tank with a hole near the bottom. Turn the tap up and the level rises. A higher level pushes water out of the hole faster, until outflow matches the tap again.

<!-- tapestry-visual:start id=ch05.it06.v1 -->
![Two leaking tanks: the one with the stronger tap settles at a higher level and leaks faster.](Attachments/ch05_it06_v1.webp)
*More inflow gives a higher resting level, not a tank that fills forever.*
<!-- tapestry-visual:end id=ch05.it06.v1 -->

**What maps:** tap = carbon input, water = soil carbon, leak = decomposition. **Where it breaks:** decomposers are living things, so their "hole size" changes with temperature, moisture and ploughing. The resting level is also not the tank's rim.

#### Step 3: Let the update rule run

```python
stock = 40.0                      # t C per hectare
for year in range(1, 51):
    inflow = 2.5                  # with cover crops
    outflow = 0.05 * stock        # loss grows with the stock
    stock = stock + inflow - outflow
    if year in (1, 10, 20, 50):
        print(year, round(stock, 1), round(inflow - outflow, 2))
```

| Year | Stock (t C/ha) | Gain that year (t C/ha) | CO2 taken in, 100 ha (t) | Share of the 200 t emitted |
| --- | --- | --- | --- | --- |
| 1 | 40.5 | 0.50 | 183 | 92% |
| 10 | 44.0 | 0.32 | 116 | 58% |
| 20 | 46.4 | 0.19 | 69 | 35% |
| 50 | 49.2 | 0.04 | 15 | 7% |

The stock heads toward **50**, where loss (0.05 × 50 = 2.5) equals input (2.5).

The figure below also shows what happens if the cover crops stop at year 20.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" role="img" aria-label="Soil carbon rises toward 50 if cover crops continue, and falls back toward 40 if they stop at year 20" style="max-width:100%;height:auto;color:inherit" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>(svg_diagram) Soil carbon: practice kept versus stopped at year 20</title>  
<text x="70" y="20" font-size="14">(svg_diagram) Soil carbon, t C per hectare</text>  
<path d="M70 40 V290 H610" stroke="currentColor" fill="none" />  
<path d="M70 75.7 H610" stroke="currentColor" stroke-dasharray="4 4" opacity="0.5" />  
<path d="M70 254.3 H610" stroke="currentColor" stroke-dasharray="4 4" opacity="0.5" />  
<text x="42" y="258">40</text><text x="42" y="187">44</text><text x="42" y="116">48</text><text x="42" y="80">50</text>  
<text x="66" y="308">0</text><text x="153" y="308">10</text><text x="243" y="308">20</text><text x="333" y="308">30</text><text x="423" y="308">40</text><text x="513" y="308">50</text><text x="603" y="308">60</text>  
<text x="250" y="335">Years since cover crops began</text>  
<polyline points="70,254.3 115,213.9 160,182.7 205,158.4 250,139.6 340,114.1 430,98.7 520,89.5 610,84" fill="none" stroke="`#2e8b57`" stroke-width="3" />  
<polyline points="250,139.6 295,165.5 340,185.7 430,213.2 520,229.6 610,239.6" fill="none" stroke="`#d2691e`" stroke-width="3" stroke-dasharray="8 4" />  
<circle cx="250" cy="139.6" r="4" />  
<text x="400" y="68">New resting level: 50</text>  
<text x="400" y="118">Kept: rises, then flattens</text>  
<text x="380" y="195">Stopped at year 20: falls</text>  
<text x="80" y="272">Old resting level: 40</text>  
</svg>

#### Step 4: The rule that carries to any field

$$
\text{yearly change} = \text{in} - k \times \text{stock}
$$

Here $k$ is the fraction of the stock lost each year. The stock stops changing when loss equals input:

$$
\text{resting level} = \frac{\text{in}}{k} \qquad \text{total extra storage} = \frac{\text{extra input}}{k}
$$

For our field, $0.5 \div 0.05 = 10$ t C/ha. The units check out: (t C per ha per year) ÷ (per year) = t C per ha.

**A lasting change in practice buys a one-time rise in the stock, not a yearly removal that lasts forever.** This is the simplest useful model. Real soils have faster and slower parts, but the shape of the argument holds.

So test any promise with three questions: **How fast? When does it stop? What undoes it?**

#### Worked example

*Claim: "Our 50-hectare farm stores carbon in its soil, so it is climate neutral for good."* It emits 90 t CO2e a year. The first-year gain is 0.4 t C/ha, and $k = 0.04$.

1. **How fast?** 0.4 × 3.67 × 50 ≈ **73 t CO2** in year 1. We convert first because emissions and storage must be in the same unit before comparing. Even at its best, storage covers only 73 ÷ 90 ≈ 81%.
2. **How fast later?** The gain shrinks by 4% a year. After ten such steps, 0.4 has fallen to about 0.27 t C/ha, or about **49 t CO2** (54% of emissions). We check this because year 1 is the most flattering year.
3. **When does it stop?** Total room is 0.4 ÷ 0.04 = 10 t C/ha. That is 10 × 3.67 × 50 ≈ **1,833 t CO2**, equal to only about **20 years** of emissions. Emissions recur, but this room is used once.
4. **What undoes it?** Dropping the practice lets the extra carbon drain back. The claim therefore depends on future farmers too.
5. **Honest restatement:** "Our soil can offset part of our emissions for some decades, if the practice continues."

> [!question] Faded example: finish it  
> A 200-hectare farm emits 300 t CO2e a year. A new practice gains 0.3 t C/ha in year 1, and $k = 0.03$.  
> Step 1 is done: 0.3 × 3.67 × 200 ≈ 220 t CO2, or 73% of emissions.  
> **You do:** (2) the total extra storage in t CO2, (3) how many years of emissions it equals, and (4) name one thing that undoes it.

> [!check]- Answer & Why  
> (2) Room = 0.3 ÷ 0.03 = 10 t C/ha. Then 10 × 3.67 × 200 ≈ **7,340 t CO2**. You divide by $k$ because the rise ends when the extra loss equals the extra input.  
> (3) 7,340 ÷ 300 ≈ **24 years' worth**. It takes much longer than 24 years to fill that room, because the gain keeps shrinking.  
> (4) Any one of: stopping the practice, returning to ploughing, drought that cuts plant growth (less in), or conditions that speed decomposers (higher $k$).

---

### First-Principles Mechanism & Misconceptions

#### Why the gain stops

The main reason in our model is a **feedback loop**: more stock leads to more loss, which slows further gain. There may be a second limit. Some carbon is shielded by clinging to clay and other fine mineral particles, and that surface is finite. Scientists have argued both for and against how important this mineral ceiling is. You don't need to settle that debate to expect a slowing gain. [ec.europa.eu](https://publications.jrc.ec.europa.eu/repository/handle/JRC141410)

How long it takes varies. An IPCC report put the capacity as reachable after 15 to 60 years, and IPCC bookkeeping uses twenty years as default. That default is an accounting convention, not a switch inside the soil. One cover-crop study modelled a new steady level only after 155 years. [IPCC Fourth Assessment Report: Climate Change 2007 +2](https://archive.ipcc.ch/publications_and_data/ar4/wg3/en/ch8s8-6-2.html)

#### Why it can be undone

Storage lasts only while the conditions holding it last. The same IPCC report warns that a change in management can reverse the gains over a similar period. Loss can also be quicker than gain, a pattern a French research institute calls "slow in - fast out". [archive.ipcc.ch](https://archive.ipcc.ch/publications_and_data/ar4/wg3/en/ch8s8-6-2.html)[inrae](https://www.inrae.fr/sites/default/files/pdf/Policy%20Brief%20C%20Neutrality%20AFOLU%20integrity.pdf)

In our field, stopping at year 20 loses 2.0 − 0.05 × 46.4 ≈ −0.32 t C/ha in the first year. That adds about 118 t CO2 across the farm, **on top of** its usual 200. If ploughing also raised $k$, the loss would be faster.

This is where tenure matters. A new tenant, a sale or a payment contract that ends can all change the practice.

#### Misconception: "Soil can keep absorbing farm emissions indefinitely"

> [!question] Predict  
> Our field has had cover crops for 100 years and now rests at about 50 t C/ha. The farm still emits 200 t CO2e a year. How much does the soil offset now? Is the practice now pointless?

> [!check]- Answer & Why  
> **Refute:** it offsets almost **nothing**. Loss (0.05 × 50 = 2.5) equals input (2.5), so the stock no longer rises. A large stock is not a large inflow.  
> **Repair:** the practice still matters, because it *holds* the extra 10 t C/ha in the ground. Stop it and that carbon starts to leave. Storage is a one-time gain that needs continuing care.

#### Where the simple picture needs care

- **Starting point.** A worn-out, carbon-poor field usually has more room than one already rich in carbon.
- **Water and nutrients.** Dry or nutrient-starved fields grow less, so less goes in. New organic matter also locks up nitrogen, roughly 1 part for every 10 parts carbon. Our 10 t C needs about 1 t of nitrogen per hectare, which has to come from somewhere.
- **Yield.** If a practice cuts the harvest, food may be grown elsewhere, possibly on newly cleared land. That leakage can cancel some or all of the gain. "Fewer inputs" does not automatically mean a smaller total footprint.
- **Depth.** No-till can concentrate carbon near the surface. Shallow samples may then overstate the gain for the whole soil.
- **Measurement.** A 0.5 t change on a 40 t stock is about 1%. Patchy fields can hide that for years.
- **Other gases.** The same practice can raise or lower nitrous oxide, so count it inside the box too.

---

### Contrasting Cases

| Case | Storing new carbon? | Stops? | Can be undone? | Watch for |
| --- | --- | --- | --- | --- |
| Cover crops on a carbon-poor field | Yes, fastest early | Yes | Yes | Water used by the cover crop, effect on yield |
| Old pasture, management unchanged | Little or none, despite a **large stock** | Already near rest | Ploughing can release much carbon | Protecting it is not the same as new removal |
| Cropland turned into grass | Often yes | Yes | Yes, if ploughed again | Lost food may be grown elsewhere |
| **Non-example:** compost trucked in from another farm | Mostly carbon **moved**, not newly removed | Stock still levels off | Yes | What would have happened to the compost otherwise |
| **Non-example:** cutting surplus nitrogen to reduce nitrous oxide | No. This is an **avoided emission** | No storage ceiling; each year's saving counts | Restarting raises future emissions but does not release past savings | Effect on yield |

The last row is the key contrast. A storage gain fades and can be handed back. An avoided emission can be earned year after year, as long as the old practice really would have emitted more.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each check.

> [!question] 1. Mechanism recall  
> Why does yearly carbon gain shrink even when the farmer keeps adding the same amount?

> [!check]- Answer & Why  
> Loss grows with the stock. Input stays fixed, so the gap between in and out narrows until it closes. The farmer has not failed and the practice has not stopped working: the soil is approaching its new resting level.

> [!question] 2. Discrimination  
> Farm X says: "We built up soil carbon over the past 15 years." Farm Y says: "We cut nitrous oxide each year for 15 years by trimming surplus nitrogen." Both quit today. Which past benefit can be lost?

> [!check]- Answer & Why  
> **Farm X's.** Its benefit sits in a stock, which can drain back to the air. Farm Y's past emissions never happened, so quitting cannot release them. Y only loses *future* savings.

> [!question] 3. Novel transfer  
> A cracker company says: "Our suppliers' 1,000 hectares switched to no-till and gained 0.3 t C/ha last year. That covers our 1,100 t CO2e a year, so our crackers are permanently carbon neutral." Wheat yields fell 5%. Test the promise.

> [!check]- Answer & Why  
> **How fast:** 0.3 × 3.67 × 1,000 ≈ 1,100 t CO2, so the arithmetic for *last year* works, if the measurement is sound.  
> **When it stops:** later gains should shrink, while emissions of 1,100 t recur. One year cannot support "every year".  
> **What undoes it:** a return to ploughing, a change of supplier or farmer, or drought cutting inputs. "Permanently" is unsupported.  
> **Also:** the 5% yield loss may shift wheat production and land clearing elsewhere, and shallow sampling under no-till may overstate the gain.  
> A defensible version: "Our suppliers' fields gained soil carbon last year."

> [!question] 4. Spiral link: stocks, sponge and pantry  
> Using the bank-account idea, what is the deposit, the withdrawal and the balance here? If the balance of organic matter falls, what does the farmer lose besides stored carbon?

> [!check]- Answer & Why  
> Deposit = carbon from roots, residue and manure. Withdrawal = decomposer losses (plus erosion, which carries carbon off the field, though not all of it reaches the air). Balance = soil carbon stock. A falling balance also weakens the **sponge** (water holding) and the **pantry** (nutrient release). One difference from a savings account: here, withdrawals grow as the balance grows.

---

### Retention Anchors

**Primitives**

- Soil carbon is a **stock**; storage is its **rise**.
- 1 t C ≈ 3.67 t CO2.
- Resting level = input ÷ loss fraction.

**Causal edges**

- More input → stock rises → loss rises → gain shrinks → **saturation**.
- Practice stops, less grows, or decomposition speeds up → stock falls → **reversibility**.
- Yield falls → production may move elsewhere → gain partly or wholly cancelled.

**Refuted misconceptions**

- ✗ "Soil absorbs farm emissions indefinitely." → The gain is limited and slows.
- ✗ "A carbon-rich soil must be absorbing a lot." → Stock is not flow.
- ✗ "Once stored, it stays stored." → It stays only while the conditions holding it stay.

**Three questions to carry into the next unit's claim test:** How fast? When does it stop? What undoes it?
