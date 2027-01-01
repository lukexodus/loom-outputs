## Unaided: A Mixed Dossier With No Labels

### Advance Organizer

**Where you are.** This is unit 72 of 72. The last four units each gave you one kind of unseen case:

- **A generation proposal:** check what a plant can really deliver and at what cost.
- **A blackout post-mortem:** separate the trigger (the first event) from the conditions that let it spread.
- **A storage claim:** check power (how fast), energy (how much) and losses.
- **A tariff case:** trace who pays, who earns and what behaviour the rule rewards.

**The problem now.** Real files arrive mixed. One folder holds an outage log, a chart, a sales pitch and a request to raise bills, and nothing tells you which method to use.

**Two new skills.**

- **Choosing which lenses apply.** A *lens* is one set of questions you have already learned, such as "does the supply last long enough?"
- **Writing a cross-lens trade-off memo.** This is a short decision note that says what you gain, what you give up and what would change your mind.

> [!question] Entry Prediction  
> An island power grid lost its biggest generator one evening, and some customers were cut off. The utility now wants to buy a 100 MW battery. MW (megawatts) measures how fast it can deliver power.
>
> The biggest generator is 120 MW. Commit to one answer and give your reason. The battery will:
>
> 1. prevent a repeat of the outage,
> 2. replace the generator,
> 3. both, or
> 4. it depends on something not yet stated.

> [!check]- Answer & Why  
> **Option 4.** The battery *can* help prevent a repeat, but only if it holds back enough unused power and stored energy at the moment the generator fails. A battery already running flat out has nothing extra to give.
>
> It cannot fully replace the generator. A generator with fuel can run for days, while a battery runs out. Whether buying it is *wise* is a further question about cost and alternatives.

---

### Concrete-to-Abstract Model

#### The dossier

The island and all its figures are invented for practice. Read the four exhibits as they arrive.

**Exhibit A: an evening log.** The grid runs at 60 Hz. Hz (hertz) is the frequency of the alternating current, and it falls when supply is less than demand.

| Time | Event |
| --- | --- |
| 18:52:00 | Gas unit producing 120 MW **trips** (disconnects itself suddenly) |
| 18:52:01 | Other generators begin adding 60 MW of **spinning reserve** (spare output from machines already running) |
| 18:52:06 | Frequency reaches 59.1 Hz; automatic **load shedding** (deliberately cutting customers) removes 70 MW |
| 19:30 | A replacement unit is running and customers are restored |

**Exhibit B: a sunny day.** **Net load** is demand minus solar output: what everything else must supply. The gas plants cannot run below 100 MW in total and stay ready.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" role="img" aria-label="Net load dips to 50 MW at noon, below the 100 MW minimum, then climbs to 400 MW by 19:00" style="width:100%;height:auto;font-family:sans-serif;font-size:12px">  
<title>Island net load on a sunny day (svg_diagram)</title>  
<text x="60" y="18" fill="currentColor" font-weight="bold">Net load, MW (svg_diagram)</text>  
<line x1="60" y1="290" x2="625" y2="290" stroke="currentColor" />  
<line x1="60" y1="35" x2="60" y2="290" stroke="currentColor" />  
<g fill="currentColor" text-anchor="end"><text x="54" y="294">0</text><text x="54" y="234">100</text><text x="54" y="174">200</text><text x="54" y="114">300</text><text x="54" y="54">400</text></g>  
<g fill="currentColor" text-anchor="middle"><text x="60" y="308">06:00</text><text x="165" y="308">09:00</text><text x="270" y="308">12:00</text><text x="410" y="308">16:00</text><text x="515" y="308">19:00</text><text x="615" y="308">22:00</text></g>  
<polygon points="193,230 200,236 235,254 270,260 305,254 340,236 346,230" fill="`#f59e0b`" opacity="0.45" />  
<line x1="60" y1="230" x2="625" y2="230" stroke="`#3b82f6`" stroke-width="2" stroke-dasharray="6 4" />  
<polyline points="60,146 165,206 200,236 235,254 270,260 305,254 340,236 410,170 480,74 515,50 620,98" fill="none" stroke="`#e07b00`" stroke-width="3" />  
<circle cx="510" cy="53" r="5" fill="`#dc2626`" />  
<text x="502" y="45" fill="currentColor" text-anchor="end">18:52 trip</text>  
<text x="625" y="222" fill="currentColor" text-anchor="end">Gas minimum: 100 MW</text>  
<text x="270" y="280" fill="currentColor" text-anchor="middle">Surplus solar</text>  
<text x="420" y="130" fill="currentColor" text-anchor="end">Evening ramp</text>  
</svg>

| Hour starting | 10:00 | 11:00 | 12:00 | 13:00 | 14:00 |
| --- | --- | --- | --- | --- | --- |
| Net load (MW) | 90 | 60 | 50 | 60 | 90 |
| **Curtailed** solar (MW thrown away) | 10 | 40 | 50 | 40 | 10 |

Each column is one hour, so the wasted energy is $10+40+50+40+10 = 150$ MWh. MWh (megawatt-hours) measures an *amount* of energy.

**Exhibit C: a developer's pitch** for a 100 MW, 200 MWh battery that returns 85% of the energy put in:

1. "It stores wasted sunshine like a fuel tank."
2. "It makes outages like 18:52 impossible."
3. "It replaces the 120 MW gas unit."
4. "Solar is our cheapest energy, so the whole system gets cheaper."

**Exhibit D: the utility's filing** to the commission (the public body that approves its prices):

- Add the $80 million battery to the **rate base** (the investment on which the utility may earn a return).
- Finance it half with debt at 6% and half with shareholder money (**equity**) at 10%.
- Spread the cost over 16 years (**depreciation**). Yearly upkeep is $1.6 million. Ignore taxes.
- An alternative is noted: pay large customers to drop 60 MW automatically when frequency falls (**demand response**), for $3 million a year.

#### Choosing which lenses apply

Do not sort the *folder* into one subject. Split it into single claims, then test each lens against each claim.

| Lens | Question it answers | Clues that call for it | What it cannot tell you |
| --- | --- | --- | --- |
| Energy and conversion | How much energy, stored how densely, with what losses? | fuel, storage, efficiency | whether to buy |
| Seconds (stability) | Can supply and demand stay balanced right after a failure? | trip, frequency, reserve | whether energy lasts for hours |
| Network | Can the lines and voltages carry it? | line limits, voltage, cascade | whether enough power is generated |
| Hours to seasons | Is there enough when it is needed? | net load, curtailment, "replaces" | what happens in the first second |
| Cost and system value | What does it cost, and what does it avoid? | "cheaper", capital cost | who profits |
| Rules and incentives | Who decides, pays and earns? | filing, rate base, bills | whether it is physically possible |

**The selection rule:** open a lens if a believable answer from it could change your verdict. If you skip one, write down why.

For this dossier, **network** is skipped for now: no exhibit reports a line limit, voltage problem or spreading line failure. A report that the battery sits behind a crowded line would reopen it.

Compare the blackout of **14 August 2003** from chapter 1. Overheated or sagging lines touching trees, a failed alarm system and a cascade across a large interconnection were central. There, the network and operator-awareness questions lead. A battery bought on the strength of Exhibit A's logic would not by itself give blind operators their view back.

#### The structure

```mermaid
flowchart TD
    D["Unlabeled dossier"] --> C["Split into single claims"]
    C --> T{"Could this lens change the verdict?"}
    T -->|No| S["Skip it and record why"]
    T -->|Yes| P["Possibility: physics, seconds, network, hours"]
    T -->|Yes| M["Choice: cost, rules, incentives"]
    P --> X["Find where the findings pull apart"]
    M --> X
    X --> V["Memo: choice, sacrifice, what would flip it"]
    V -.->|"New evidence"| T
```

**The invariant (what stays true in every case):** physics limits what *can* happen; costs and rules shape what *gets chosen* and who pays. A verdict on a real proposal usually needs both.

#### The memo has five lines

1. **Decision:** what exactly is being approved?
2. **Findings:** one result per opened lens, with units.
3. **Conflict:** where do the findings point different ways?
4. **Choice and sacrifice:** what you recommend, and who loses something.
5. **Flip condition:** what evidence would reverse you?

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example, step 1: the first seconds

The failure removed 120 MW, and reserve replaced 60 MW:

$$
120 - 60 = 60 \text{ MW uncovered}
$$

The log shows 70 MW of customers cut, which covers that gap. A battery holding **60 MW** in reserve would raise fast cover to $60+60 = 120$ MW.

**Why this step:** claim 2 is about an event lasting seconds, so annual costs cannot test it.

**Verdict on claim 2:** "impossible" is too strong. The battery might prevent shedding for *this size* of failure, if it responds fast enough and has been kept ready. A larger or double failure could still cause shedding.

#### Step 2: hours and days

The battery's **duration** at full power is:

$$
\frac{200 \text{ MWh}}{100 \text{ MW}} = 2 \text{ hours}
$$

Now suppose the gas unit is needed through three cloudy days:

$$
120 \text{ MW} \times 72 \text{ h} = 8{,}640 \text{ MWh}
$$

That is about 43 full batteries, with little spare sunshine to refill them.

**Why this step:** "replaces a plant" is a claim about *lasting*, so matching MW is not enough. **Claim 3 fails.**

#### Step 3: is it like a fuel tank?

To make those 8,640 MWh from gas at 40% efficiency takes $8{,}640 / 0.40 = 21{,}600$ MWh of fuel heat, or 77,760 GJ (gigajoules). Gas holds roughly 50 GJ per tonne, so that is about **1,560 tonnes of fuel**.

Assume a battery holds 0.15 MWh per tonne, a round figure. Holding 8,640 MWh would take about **57,600 tonnes of battery**.

**Why this step:** energy per kilogram shows how far the tank comparison stretches. A battery also loses energy on the way in and out. Here, 150 MWh of surplus returns $150 \times 0.85 = 127.5$ MWh. **Claim 1 is misleading.**

#### Step 4: one battery, two jobs

The battery cannot discharge at 100 MW for the evening peak *and* keep 60 MW spare. A workable split is:

| Job | Power | Energy |
| --- | --- | --- |
| Stand ready for a failure | 60 MW | 40 MWh held back (60 MW for 40 minutes) |
| Move surplus solar to evening | 40 MW | 127.5 MWh delivered, over about 3.2 hours |

The 40 MWh reserve plus at most 150 MWh of incoming surplus fits within 200 MWh.

**Why this step:** two benefits can be added together only if the same megawatt and megawatt-hour are not counted twice.

#### Step 5: money and incentives

The financing rate is the weighted average: $0.5 \times 6\% + 0.5 \times 10\% = 8\%$.

First-year amount collected from customers (the **revenue requirement** for this battery):

$$
\underbrace{\$6.4\text{M}}_{8\% \text{ return}} + \underbrace{\$5.0\text{M}}_{\text{depreciation}} + \underbrace{\$1.6\text{M}}_{\text{upkeep}} = \$13.0\text{M}
$$

The return falls as the investment is paid down, so also compare a **level** yearly payment over 16 years. Repaying $80M at 8\% takes about $9.0M a year, or $10.6M with upkeep.

Fuel saved, assuming 250 such sunny days and gas fuel costing $120 per MWh of electricity:

$$
127.5 \times 250 \times \$120 \approx \$3.8\text{M per year}
$$

| Yearly figures, level basis | Battery | Demand response |
| --- | --- | --- |
| Cost | $10.6M | $3.0M |
| Fuel saved | $3.8M | none assumed |
| **Net cost** | **$6.8M** | **$3.0M** |
| Shareholder earnings, first year | $4.0M | $0 |

Shareholder earnings are $\$80\text{M} \times 50\% \times 10\% = \$4$M.

**Why this step:** the filing asks customers for money, and the utility's preference may differ from theirs.

#### Step 6: the memo

> **Decision:** whether to put an $80M battery into the rate base.
>
> **Findings:** 60 MW of extra fast cover is needed to match this failure. The battery can supply it and recover 127.5 MWh on a sunny day. It cannot cover a multi-day loss. Its net yearly cost is about $6.8M, against $3.0M for demand response.
>
> **Conflict:** the battery does two physical jobs; demand response does one, more cheaply. The utility earns from the first and not the second.
>
> **Choice and sacrifice:** do not approve as filed. Require a live test of 60 MW demand response first. Customers would save about $3.8M a year, but surplus solar would still be wasted and participating businesses would face interruptions.
>
> **Flip condition:** choose the battery if demand response fails the test, or if the battery's additional verified benefits exceed about $3.8M a year.
>
> **Missing evidence:** response speeds, a frequency simulation, how often units trip, and multi-year weather data.

#### Faded step 1: more solar

> [!question] You finish it  
> The developer adds: "New solar costs only $50 per MWh." That figure is the **levelized cost of electricity (LCOE)**: lifetime cost divided by MWh produced, with money timed properly. It assumes all output is used.
>
> A study says 40% of the *new* farm's output would be curtailed. (a) What is the cost per **used** MWh? (b) At what curtailed share does it reach the $120 gas fuel cost? (c) Which other lens must you open before calling the farm a replacement for gas?

> [!check]- Answer & Why  
> **(a)** Only 60% is used: $50 / 0.60 \approx \$83$ per used MWh.
>
> **(b)** Solve $50/(1-c) = 120$, giving $c = 1 - 50/120 \approx 58\%$.
>
> **(c)** The hours-to-seasons lens. Solar gives nothing at the 19:00 peak.
>
> **Why:** curtailment leaves the cost unchanged but shrinks the useful output. At 40% the farm may still save money on fuel, so "LCOE is incomplete" does not mean "solar is uneconomic". It means $50 was the wrong number for this decision.

#### Faded step 2: a settlement offer

> [!question] You finish it  
> In a **settlement** (a negotiated agreement the commission must approve), the utility would run demand response and keep 20% of the yearly saving compared with the battery. Using level net costs, what does it earn? What do customers pay in total? Does this remove the pull towards the battery?

> [!check]- Answer & Why  
> The saving is $6.8 - 3.0 = $3.8$M. The utility keeps $0.2 \times 3.8 = $0.76$M. Customers pay $3.0 + 0.76 = $3.76$M net, still well below $6.8M.
>
> It weakens the pull but may not remove it, since the battery offers $4.0M in first-year shareholder earnings. These are not pure gain, because investors need some return for their money. The pull depends on how far the allowed 10% exceeds that required return. The commission still needs to test whether the spending is **prudent** (a reasonable choice on what was known at the time).

#### Misconception repair

**"Each case is either engineering or economics."** Test it on this dossier. An engineering-only reading says the battery can cover the failure, so buy it. A cost-only reading says demand response is cheaper, so buy that without testing whether it can act within seconds. Neither is a complete verdict. The physics removes options that do not work; the economics and rules compare the ones that do.

**"LCOE captures the full system cost."** It omits *when* the energy arrives, curtailment, backup for scarce hours and network or balancing needs.

**"Electricity can be stored like fuel."** A battery converts electricity into chemical energy and back. It has a power limit, an energy limit, a **state of charge** (how full it is) and losses.

**"Earning a regulated return rewards capital efficiency."** Under rate-of-return rules, a larger approved investment means a larger earnings base. If this battery cost $100M instead of $80M and were fully approved, first-year shareholder earnings would rise from $4M to $5M. Disallowance (refusing to let a cost into bills), prudence tests and performance rewards are checks against that pull.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why can two correctly calculated analyses of the same proposal reach opposite verdicts? What must your memo do about it?

> [!check]- Answer & Why  
> Each lens answers a different question over a different time span, and leaves something out. "Can it cover 60 MW in seconds?" can be yes while "is it the cheapest way to do so?" is no.
>
> The memo should not average the two or pick a favourite subject. It should name the conflict, rule out what is physically unworkable, compare the remaining options, state who bears the sacrifice and give a flip condition.

> [!question] 2. A new dossier  
> A town is fed by two power lines, each able to carry 50 MW. Peak demand is 62 MW. Demand exceeds 50 MW for at most 3 hours a day, on about 20 winter evenings. Average demand on those days is 40 MW.
>
> - A utility wants a third line: $40M in rate base, level payment about $3.35M a year.
> - A developer offers a contract at $2.5M a year for **pumped storage**: water is pumped uphill, then released through a turbine. It has 200,000 m³ of water, 100 m of height, a 15 MW turbine-pump, 90% generating efficiency and 80% round-trip efficiency.
> - The developer says it "can power the town for a full day".
>
> Choose your lenses, test the claim and write the memo. Each cubic metre of water has a mass of 1,000 kg, and use $g = 9.81$ m/s².

> [!check]- Answer & Why  
> **Lenses:** energy, network, hours, cost and rules. Skip frequency for now: no sudden generator failure is at issue.
>
> **Energy density and losses:**
>
> $$
> 2\times10^8 \times 9.81 \times 100 \approx 1.96\times10^{11}\text{ J} \approx 54.5\text{ MWh}
> $$
>
> After 90% generating efficiency, about **49 MWh** can be delivered. The town uses $40 \times 24 = 960$ MWh a day, so the pond supplies about 5%. **The full-day claim is false.**
>
> **Network:** the **N−1 test** asks whether service survives the loss of any one important part. Losing a line leaves 50 MW against a 62 MW peak, a 12 MW shortfall.
>
> **Hours:** the shortfall is at most $12 \times 3 = 36$ MWh. The pond holds 49 MWh and its 15 MW turbine exceeds 12 MW, so it can do *the actual job*. Refilling takes $36/0.80 = 45$ MWh, which needs spare line capacity overnight.
>
> **Money:** the contract costs about $0.85M a year less on a level basis. The line's first-year shareholder earnings would be $40 \times 0.5 \times 10% = $2$M, assuming the same financing as before. The contract adds nothing to rate base.
>
> **Memo:** prefer the storage contract, provided it guarantees a full pond on risk evenings and night-time refilling works even with one line out. The utility gives up an earning investment, and the town accepts reliance on an energy-limited source. Flip to the line if demand growth or longer peaks push the shortfall beyond 15 MW or the needed energy beyond 49 MWh.
>
> **Why this matters:** a claim can be false while the asset is still useful. Judge the job the system needs done, not the slogan.

---

### Retention Anchors

**Core primitives**

- A **lens** is a question set with limits on what it can answer.
- **MW** asks "how fast?"; **MWh** asks "how much, and so for how long?"
- A **trade-off memo** states the decision, findings, conflict, choice and sacrifice, and flip condition.

**Causal edges**

- Sudden supply loss → frequency falls → reserve responds → customers are shed if cover is too small.
- More midday solar + a gas minimum → more curtailment → higher cost per used MWh.
- Larger approved investment → larger rate base → more shareholder earnings and higher required revenue.
- Capacity held in reserve → less capacity available to shift energy.

**Boundary conditions**

- Open a lens when its answer could change the verdict, and record why you skip one.
- A skipped lens can reopen when new evidence arrives.
- A cost figure holds only under its stated output, financing and lifetime assumptions.
- A first-year cost and a level cost differ, so compare like with like.

**The three cases you started with.** The 2003 timeline teaches you to ask how failure spread. The duck-curve chart teaches you to ask *when* energy is available. The rate filing teaches you to ask who pays and who earns. An unlabeled dossier may require all three.
