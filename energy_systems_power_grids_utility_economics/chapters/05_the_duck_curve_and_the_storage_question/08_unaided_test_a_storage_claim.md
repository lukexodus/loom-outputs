## Unaided: Test a Storage Claim

### Advance Organizer

**Where you are:** this unit pulls the storage chapter together. An announcement lands, and you decide what the equipment can do, with no help.

**Two refreshers:**

- **Curtailment** means switching off available solar or wind output because the grid cannot use or move it at that moment.
- **Which storage fits** depends on the time gap to be bridged: seconds, hours, or days to seasons.

**Why it matters:** the surplus is large. Across California's main grid, the wind and solar switched off during 2024 added up to 3.4 million MWh (utility-scale plants). Storage announcements often promise to help. Your job is to work out how much, and for how long. [eia](https://www.eia.gov/TodayinEnergy/detail.php?id=65364)

This unit judges what the equipment can physically do. Whether it is worth its price is a separate question.

> [!question] Entry Prediction  
> A press release says only: **"New battery will power 100,000 homes."** What can you estimate from this?
>
> A. Both how much power and how long  
> B. Roughly how much power, but not how long  
> C. How long, but not how much power  
> D. Neither, even with outside knowledge of typical homes

> [!check]- Answer & Why  
> **B.** A number of homes drawing electricity *at the same moment* is a rate, so it can be turned into megawatts (MW) if you assume how much each home draws. Nothing in the sentence says how many hours that rate can be kept up. That needs energy, in megawatt-hours (MWh).
>
> Even the MW estimate rests on an assumption: that the writer meant power, and did not divide some energy figure by a household number. You will meet that trap in the exit check.

---

### Concrete-to-Abstract Model

#### A real announcement

A 2021 report on the Moss Landing battery in California rated it at 400 megawatts and matched 250,000 homes with a span of four hours. (Part of the site later burned, in January 2025. We are testing the announcement, not today's plant.) [ibew](https://ibew.org/worlds-largest-grid-storage-project-comes-online-in-california/)

Pull the sentence apart:

| Question | Answer | How |
| --- | --- | --- |
| How fast can it deliver? | 400 MW | stated |
| For how long? | 4 h | stated |
| How much energy? | 1,600 MWh | 400 MW × 4 h |
| Power assumed per home? | 1.6 kW | 400,000 kW ÷ 250,000 homes |

This announcement gave the hours. Without "four hours", the last two thirds of the picture would be missing.

#### The procedure

**Claim decomposition** means rewriting an announcement as five separate items (power, energy, duration, losses, use pattern) and only then judging it.

```mermaid
flowchart TD
    A["Announcement"] --> P["1. Power in MW<br/>how fast"]
    A --> E["2. Energy in MWh<br/>how much"]
    P --> D["3. Duration = MWh / MW<br/>how long"]
    E --> D
    E --> L["4. Losses<br/>how much must go in"]
    D --> U["5. Use pattern<br/>when it charges and discharges"]
    L --> U
    U --> R{"Which time gap<br/>does it bridge?"}
    R --> S["Seconds:<br/>steady the frequency"]
    R --> H["Hours:<br/>midday to evening"]
    R --> W["Days to seasons:<br/>long shortfall"]
```

The **homes-powered check** tests any "powers N homes" line. A typical US home uses about 10,500 kWh of electricity a year. A year has 8,760 hours, so: [eia](https://www.eia.gov/energyexplained/use-of-energy/electricity-use-in-homes.php?os=app)

$$
\text{average draw per home}=\frac{10{,}500 \text{ kWh}}{8{,}760 \text{ h}}\approx 1.2 \text{ kW}
$$

Then ask three things:

1. **Homes to MW:** number of homes × 1.2 kW.
2. **Fast enough?** Is the battery's MW rating at least that large?
3. **How long?** Divide its MWh by that MW.

#### What stays true in every case

$$
\text{hours}=\frac{\text{energy (MWh)}}{\text{power actually drawn (MW)}}\qquad \text{energy in}=\frac{\text{energy out}}{\text{round-trip efficiency}}
$$

**Round-trip efficiency** is the fraction of the energy put in that you get back out. A homes count can stand in for MW. It cannot stand in for MWh.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: Sunridge

> *"Sunridge's 200 MW / 800 MWh lithium battery will power 150,000 homes and put an end to wasted solar."*

**Grid facts (invented for practice).** On a spring day, solar is curtailed from 10:00 to 16:00. The hourly surplus is 100, 300, 400, 400, 200 and 100 MW.

**Steps 1 to 3: size**

| Step | Result | Why this step |
| --- | --- | --- |
| 1. Power | 200 MW | Caps how fast it can charge or discharge |
| 2. Energy | 800 MWh | Caps the total. We assume all 800 MWh can be delivered to the grid, since the release does not say |
| 3. Duration | 800 ÷ 200 = **4 h** | How long it lasts at full output |

**Step 4: homes-powered check.** 150,000 × 1.2 kW = 180 MW. This is within the 200 MW rating, and 800 ÷ 180 ≈ **4.4 h**.

*Why be careful:* 1.2 kW is a year-round average. If homes drew 2 kW each on a busy evening, they would need 300 MW, more than the battery can deliver.

**Step 5: losses.** The release gives none, so we assume 85% round-trip efficiency.

$$
800 \div 0.85 \approx 941 \text{ MWh in},\qquad 941-800=141 \text{ MWh lost}
$$

*Why:* the battery does not hold electricity as such. It converts it to chemical energy and back, and each conversion loses some. We treat extra losses while waiting a few hours as negligible.

**Step 6: use pattern.** One cycle a day: charge at midday, discharge from 17:00 to 21:00. Each hour, the battery can absorb the surplus or 200 MW, whichever is smaller, until it is full.

| Hour starting | 10 | 11 | 12 | 13 | 14 | 15 | Total (MWh) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Surplus | 100 | 300 | 400 | 400 | 200 | 100 | **1,500** |
| Charged | 100 | 200 | 200 | 200 | 200 | 41 | **941** |
| Still curtailed | 0 | 100 | 200 | 200 | 0 | 59 | **559** |

The picture shows **net load** (demand minus solar and wind). The dashed line marks how low the other power plants can be turned down while staying on.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" role="img" aria-label="Net load over one spring day with battery charging at midday and discharging in the evening (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Sunridge spring day (svg_diagram)</title>  
<text x="60" y="18" font-size="13" fill="currentColor">Sunridge spring day, net load in MW (svg_diagram)</text>  
<line x1="60" y1="280" x2="610" y2="280" stroke="currentColor" />  
<line x1="60" y1="35" x2="60" y2="280" stroke="currentColor" />  
<g fill="`#2e9e5b`" fill-opacity="0.75">  
<rect x="289.2" y="160" width="22.9" height="24" />  
<rect x="312.1" y="160" width="22.9" height="48" />  
<rect x="335" y="160" width="22.9" height="48" />  
<rect x="357.9" y="160" width="22.9" height="48" />  
<rect x="380.8" y="160" width="22.9" height="48" />  
<rect x="403.8" y="160" width="22.9" height="9.8" />  
</g>  
<g fill="`#e07b24`" fill-opacity="0.85">  
<rect x="312.1" y="208" width="22.9" height="24" />  
<rect x="335" y="208" width="22.9" height="48" />  
<rect x="357.9" y="208" width="22.9" height="48" />  
<rect x="403.8" y="169.8" width="22.9" height="14.2" />  
</g>  
<g fill="`#3b7dd8`" fill-opacity="0.7">  
<rect x="449.6" y="76" width="22.9" height="48" />  
<rect x="472.5" y="52" width="22.9" height="48" />  
<rect x="495.4" y="40" width="22.9" height="48" />  
<rect x="518.3" y="59.2" width="22.9" height="48" />  
</g>  
<line x1="60" y1="160" x2="610" y2="160" stroke="currentColor" stroke-dasharray="5 4" />  
<path d="M60,124 H82.9 V131.2 H105.8 V136 H151.7 V131.2 H174.6 V116.8 H197.5 V100 H220.4 V88 H243.3 V112 H266.3 V140.8 H289.2 V184 H312.1 V232 H335 V256 H380.8 V208 H403.8 V184 H426.7 V131.2 H449.6 V76 H472.5 V52 H495.4 V40 H518.3 V59.2 H541.3 V83.2 H564.2 V102.4 H587.1 V116.8 H610" fill="none" stroke="currentColor" stroke-width="2" />  
<g font-size="11" fill="currentColor">  
<text x="66" y="112">Net load</text>  
<text x="66" y="175">Plants' minimum output: 500</text>  
<text x="54" y="284" text-anchor="end">0</text>  
<text x="54" y="164" text-anchor="end">500</text>  
<text x="54" y="44" text-anchor="end">1000</text>  
<text x="60" y="296" text-anchor="middle">00:00</text>  
<text x="197.5" y="296" text-anchor="middle">06:00</text>  
<text x="335" y="296" text-anchor="middle">12:00</text>  
<text x="472.5" y="296" text-anchor="middle">18:00</text>  
<text x="610" y="296" text-anchor="middle">24:00</text>  
<text x="86" y="330">Charged: 941 MWh</text>  
<text x="256" y="330">Still curtailed: 559 MWh</text>  
<text x="456" y="330">Discharged: 800 MWh</text>  
</g>  
<rect x="68" y="320" width="12" height="12" fill="`#2e9e5b`" />  
<rect x="238" y="320" width="12" height="12" fill="`#e07b24`" />  
<rect x="438" y="320" width="12" height="12" fill="`#3b7dd8`" />  
</svg>

**Step 7: the ruling**

| Claim or question | Verdict |
| --- | --- |
| "Powers 150,000 homes" | Holds for about 4.4 h **at average draw** |
| "Ends wasted solar" | **False.** It takes 941 of 1,500 MWh, about 63%, on this day |
| Hours | Moves midday surplus into the evening, easing the evening ramp |
| Seconds | A battery can respond very fast, but the release does not say it is set up or holding charge to do so |
| Days | Does not cover a long shortfall |

It is also **not a power source**. Over each cycle it consumes 141 MWh more than it returns.

#### Your turn: Harbor Ridge

> *"Harbor Ridge will pump water uphill to store energy. It powers 500,000 homes and will carry us through windless weeks."*

Given: power 600 MW, deliverable energy 6,000 MWh, so duration = 10 h. Round-trip efficiency is 78%.

> [!question] Finish the decomposition
>
> 1. Run the homes-powered check.
> 2. How much energy must go in for one full discharge, and how much is lost?
> 3. Rule on "windless weeks". Test a 5-day stretch for the 500,000 homes, with no recharging.

> [!check]- Answer & Why
>
> 1. 500,000 × 1.2 kW = **600 MW**. This exactly matches the rating, so there is no spare power for a busier-than-average evening. At that draw it lasts 6,000 ÷ 600 = **10 h**.
> 2. 6,000 ÷ 0.78 ≈ **7,692 MWh in**, so about **1,692 MWh lost**. The loss comes from pumping and then generating, both imperfect conversions.
> 3. 5 days = 120 h, and 600 MW × 120 h = **72,000 MWh**. That is 12 times the store, so the claim **fails**. It can bridge hours, such as an evening and much of a night, but not days. A larger pipe and turbine (more MW) would not help; the shortage is stored MWh.

#### Misconception repair: "Powers 100,000 homes" tells you how long

It feels complete because it sounds like a description of a service: these homes are taken care of. But it only describes how many can be supplied **at once**. All three projects below could honestly use that headline, needing 100,000 × 1.2 kW = 120 MW:

| Project (all at least 120 MW) | Energy | Lasts |
| --- | --- | --- |
| A | 60 MWh | 0.5 h |
| B | 480 MWh | 4 h |
| C | 12,000 MWh | 100 h |

Same headline, a 200-fold difference in energy. **Repair:** every time you read "homes", ask "for how many hours?" and look for MWh.

**A related trap: storing electricity like fuel.** A delivery of fuel arrives already holding energy from a primary source. A battery or reservoir has to be filled using power from elsewhere, returns less than it took in, and is sized in the examples above to run for hours or a few days, depending on its MWh and the load.

---

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> In two or three sentences, explain to a neighbor why "powers 80,000 homes" cannot tell them how long the lights would stay on.

> [!check]- Answer & Why  
> A strong answer: "Homes using electricity at the same moment add up to a rate, about 96 MW here. How long that rate lasts depends on how much energy is stored, in MWh, which the headline does not give. A small store and a huge one can both supply 96 MW, for very different times."
>
> The key causal link is **duration = stored energy ÷ rate of draw**. With only the rate, one of the two numbers is missing.

> [!question] Unseen claim  
> *"Northgate's new 300 MWh battery can power 250,000 homes and will protect the town through multi-day winter outages."*
>
> Fine print: 75 MW maximum output, 88% round-trip efficiency. Assume all 300 MWh is deliverable, 1.2 kW per home, and a 3-day outage.
>
> Decompose it, rule on both claims, name one job it could do, and name one thing you would ask.

> [!check]- Answer & Why  
> **Size:** 75 MW, 300 MWh, so 300 ÷ 75 = **4 h** at full output.
>
> **Homes check:** 250,000 × 1.2 kW = 300 MW, four times the rating, so the first claim **fails**. At most 75,000 kW ÷ 1.2 kW = **62,500 homes**, for 4 h. A likely source of the error is that 300,000 kWh ÷ 1.2 kWh gives 250,000 "homes for one hour", but delivering that would take 300 MW.
>
> **Losses:** 300 ÷ 0.88 ≈ **341 MWh in**, about **41 MWh lost** per full cycle.
>
> **Multi-day claim:** even for the 62,500 homes, 75 MW × 72 h = **5,400 MWh**, which is 18 times the store. It **fails**.
>
> **A job it could do:** shift energy into a few evening hours, or respond to a sudden loss of generation with up to 75 MW.
>
> **Worth asking:** How much charge is held back for emergencies? Energy already spent on the evening peak is not there when an outage starts. Also ask whether the battery could still reach the homes if local lines were down, and whether it is designed to run an islanded (cut-off) section of grid at all.

---

### Retention Anchors

**Core primitives**

- **MW** is how fast. **MWh** is how much. **Hours = MWh ÷ MW**.
- **Claim decomposition:** power → energy → duration → losses → use pattern → ruling.
- **Homes-powered check:** homes × 1.2 kW → compare with MW → divide MWh by it.

**Causal edges**

- Higher MW rating → more homes at once, or faster soaking up of surplus.
- More MWh → longer duration, or more surplus absorbed before full.
- Round-trip losses → more energy goes in than comes out.
- Charge spent on one job → less left for another.

**Boundary conditions**

- 1.2 kW is a US yearly average per home. Use local and peak-hour figures when you have them.
- Quoted duration is at full output. Drawing half the power lasts about twice as long.
- Check whether quoted MWh is what was built or what can be delivered.
- A verdict of "helps for hours" says nothing yet about price, or about covering days.
