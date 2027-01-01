## Voltage: The Other Way a Grid Goes Unstable

### Advance Organizer

You already have one health check for a grid: **frequency**. It tells you whether power going in matches power coming out, and inertia slows how fast it moves when they don't match. You also know from the last unit why long lines run at high voltage: less current means less $I^2R$ loss.

This unit adds the second health check, **voltage**. It answers a question frequency cannot: *is the electrical "pressure" in this particular place within safe limits?*

|  | Frequency | Voltage |
| --- | --- | --- |
| Where is it read? | Essentially the same across the connected grid | Differs from place to place |
| What mainly moves it? | Balance of real power (MW) | Balance of **reactive power** (defined below) |
| Unit | hertz (Hz) | kilovolt (kV) on big lines |

The case you will work from is the blackout of 28 April 2025, when Spain and Portugal lost power.

> [!question] Entry Prediction  
> It is a sunny spring day around noon. A 400 kV grid's voltage is already creeping upward. Within one minute, several large solar plants reduce their output by 500 MW in total.
>
> Does the voltage go **down** (less is being pushed in), **stay put**, or go **up**? Commit to one, and write one sentence saying why.

> [!check]- Answer & Why  
> In the Iberian case it went **up**. Many of those plants were pulling voltage down in proportion to their output, so less output meant less pull. Lighter flow on the lines also pushed voltage up. If you said "down", you were treating voltage like a supply shortage. That instinct belongs to frequency.

### Intuition to Formalism

#### Concrete: the last minutes over Spain

A **trip** is an automatic disconnection that protects equipment. Before the first one, operators were busy calming slow back-and-forth swings in power flow. They lowered exports to France and closed internal lines, which worked on the swings but nudged voltage upward. [powermag](https://www.powermag.com/anatomy-of-a-blackout-findings-from-the-spain-portugal-grid-collapse-final-report/)

| Time | What happened |
| --- | --- |
| 12:32:00 | Voltage starts climbing. Large renewable plants shed roughly 500 MW of output over the next 48 seconds [powermag](https://www.powermag.com/anatomy-of-a-blackout-findings-from-the-spain-portugal-grid-collapse-final-report/) |
| 12:32:57 | Overvoltage takes out a transformer near Granada, and 355 MW goes with it [powermag](https://www.powermag.com/anatomy-of-a-blackout-findings-from-the-spain-portugal-grid-collapse-final-report/) |
| 12:33:16 | Another 727 MW of solar drops off around Badajoz [powermag](https://www.powermag.com/anatomy-of-a-blackout-findings-from-the-spain-portugal-grid-collapse-final-report/) |
| 12:33:17 to 18 | A further 928 MW of wind and solar disconnects [powermag](https://www.powermag.com/anatomy-of-a-blackout-findings-from-the-spain-portugal-grid-collapse-final-report/) |
| 12:33:19 onward | Iberia falls out of step with the European grid, frequency drops, and the peninsula goes dark within seconds [powermag](https://www.powermag.com/anatomy-of-a-blackout-findings-from-the-spain-portugal-grid-collapse-final-report/) |

Notice the order. **Voltage went wrong first. Frequency went wrong afterward**, because so much generation had already disconnected.

#### New idea 1: the voltage operating band

A grid is built to run near a **nominal** (design) voltage, here 400 kV. The **voltage operating band** is the allowed range around it, with a floor and a ceiling.

- **Too high:** insulation is stressed, and protection trips equipment to save it.
- **Too low:** more current is needed to deliver the same power ($P = V \times I$), so wires heat more, motors struggle, and protection may act.

The common European range at this level is 380 to 420 kV. Spain's rules permitted as high as 435 kV. A higher permitted ceiling leaves less room between "allowed" and "equipment trips." [digitalsubstation](https://digitalsubstation.com/en/article/n25-iberian-blackout-entso-e)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 360" role="img" aria-label="Voltage operating band for a 400 kilovolt grid, with items that push voltage up on the left and items that pull it down on the right" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Voltage band and what moves voltage (svg_diagram)</title>  
<text x="340" y="20" text-anchor="middle" font-size="15" font-weight="bold">400 kV grid: band and movers (svg_diagram)</text>  
<rect x="245" y="163" width="70" height="134" fill="`#2e9e5b`" opacity="0.30" />  
<rect x="245" y="113" width="70" height="50" fill="`#e0a100`" opacity="0.35" />  
<rect x="245" y="40" width="70" height="73" fill="`#d64545`" opacity="0.30" />  
<rect x="245" y="297" width="70" height="40" fill="`#d64545`" opacity="0.30" />  
<line x1="245" y1="59" x2="325" y2="59" stroke="currentColor" stroke-dasharray="4 3" />  
<line x1="245" y1="113" x2="325" y2="113" stroke="currentColor" />  
<line x1="245" y1="163" x2="325" y2="163" stroke="currentColor" />  
<line x1="245" y1="230" x2="325" y2="230" stroke="currentColor" stroke-width="2" />  
<line x1="245" y1="297" x2="325" y2="297" stroke="currentColor" />  
<text x="332" y="63">451 kV: peak that day</text>  
<text x="332" y="117">435 kV: Spain's ceiling</text>  
<text x="332" y="167">420 kV: common ceiling</text>  
<text x="332" y="234">400 kV: design value</text>  
<text x="332" y="301">380 kV: floor</text>  
<text x="20" y="130" font-weight="bold">PUSH VOLTAGE UP ↑</text>  
<text x="20" y="158">Capacitor banks</text>  
<text x="20" y="182">Lightly loaded lines</text>  
<text x="20" y="206">Machines or inverters</text>  
<text x="20" y="224">supplying Mvar</text>  
<text x="20" y="248">Losing an absorber</text>  
<text x="500" y="130" font-weight="bold">PULL VOLTAGE DOWN ↓</text>  
<text x="500" y="158">Reactors (big coils)</text>  
<text x="500" y="182">Heavily loaded lines</text>  
<text x="500" y="206">Running motors</text>  
<text x="500" y="230">Machines or inverters</text>  
<text x="500" y="248">absorbing Mvar</text>  
</svg>

The 451 kV peak comes from the final minute of the cascade. [arxiv](https://arxiv.org/html/2612.27637)

#### New idea 2: reactive power as voltage support

Alternating current reverses many times a second. Motors, transformers and lines must build up magnetic and electric fields and release them again, every cycle. Energy sloshes into those fields and back out. Over a full cycle it does no useful work, but the current that carries it is real.

That sloshing is **reactive power**, measured in **Mvar** ("megavars"). For this course, you need one bookkeeping rule:

- A device that **supplies** (injects) reactive power pushes local voltage **up**.
- A device that **absorbs** reactive power pulls local voltage **down**.

It cannot be stockpiled for later like a tank of fuel. It has to be balanced at every instant, close to where the voltage problem is.

#### Worked example 1: one line, two personalities

A transmission line does both jobs at once:

1. Its wires, sitting at high voltage, hold an electric field. This **supplies** reactive power, a roughly steady amount while voltage is near 400 kV.
2. Its current makes a magnetic field. This **absorbs** reactive power, in proportion to current **squared**.

Take an illustrative 200 km line that supplies 120 Mvar and absorbs 15 Mvar when carrying 200 MW. With voltage held near 400 kV, current rises in step with power, so:

$$
\text{net supply (Mvar)} = 120 - 15 \times \left(\frac{P}{200\ \text{MW}}\right)^2
$$

| Flow $P$ | Absorbed | Net | Effect on voltage |
| --- | --- | --- | --- |
| 200 MW | $15 \times 1 = 15$ | $+105$ | Pushes up |
| 400 MW | $15 \times 4 = 60$ | $+60$ | Pushes up, less |
| 600 MW | $15 \times 9 = 135$ | $-15$ | Pulls down slightly |
| 900 MW | $15 \times 20.25 \approx 304$ | $\approx -184$ | Pulls down hard |

**Why it matters:** cutting exports lightened the lines. Closing extra lines spread the flow thinner across more of them. Both moves turned lines into stronger pushers of voltage.

> [!question] Faded step  
> The same line's flow falls from 600 MW to 300 MW. Find the new net value, then the size and direction of the change.

> [!check]- Answer & Why  
> Absorption is $15 \times (300/200)^2 = 33.75$ Mvar, so net is $120 - 33.75 = +86.25$ Mvar. It moved from $-15$ to $+86.25$, a swing of about **101 Mvar upward**. Nobody added equipment. The line changed its behaviour because its current fell, and absorption depends on current squared.

#### Worked example 2: plants on a fixed ratio

A plant on **fixed power factor** exchanges reactive power as a set fraction of its real output, whatever the voltage is doing. Spanish renewables were run this way, mostly absorbing. A recent preprint (not yet peer reviewed) reports utility solar there operating at roughly 0.994 power factor, which works out to about 0.11 Mvar absorbed per MW. [arxiv](https://arxiv.org/pdf/2612.27637)

- **Step 1.** Write the rule: absorption $\approx 0.11 \times P$. *Why:* the ratio is fixed, so output alone sets it.
- **Step 2.** Apply it to the 500 MW reduction: $0.11 \times 500 = 55$ Mvar of absorption vanished. *Why it matters:* losing downward pull acts like an upward push.
- **Step 3.** Add the line effect. *Why:* less flow also means less absorption in the wires (example 1).

A voltage-controlling plant would have done the opposite: seen voltage rise and absorbed **more**.

> [!question] Faded step  
> The three trips in the timeline removed 355, 727 and 928 MW. **Assume** all of it was absorbing at 0.11 Mvar per MW. This is a teaching assumption, not a measured figure. How much absorption disappeared?

> [!check]- Answer & Why  
> $355 + 727 + 928 = 2{,}010$ MW, and $0.11 \times 2{,}010 \approx 221$ Mvar. A trip meant to protect one site made overvoltage **worse for its neighbours**. The lighter lines added still more upward push.

#### The invariant rule

> **In each area:** if reactive supply exceeds absorption, voltage rises. If absorption exceeds supply, voltage falls.  
> **Across the whole connected grid:** if real power in is less than real power out, frequency falls.

These are two separate ledgers. One can be badly wrong while the other still looks fine.

### First-Principles Mechanism & Misconceptions

#### New idea 3: overvoltage and voltage collapse

Both are cases of **reinforcing feedback**: the response to a problem enlarges the problem. A chain of trips, each making the next more likely, is called a **cascade**.

**Overvoltage cascade**, as in Iberia:

```mermaid
flowchart TD
    A[Local voltage rises] --> B[Protection trips a generator]
    B --> C[Its Mvar absorption disappears]
    B --> D[Nearby lines carry less power]
    C --> E[More surplus Mvar]
    D --> E
    E --> A
    B --> F[Real power is lost]
    F --> G[Frequency falls later]
    G --> H[Automatic load shedding]
    H --> E
```

**Voltage collapse** runs the other way. Heavy flows make lines absorb more. Voltage sags. Motors draw **more** current to do the same work, which absorbs still more. Capacitor banks weaken too, because their output scales with voltage squared: at 90% voltage they give only $0.9^2 = 81\%$. The sag feeds itself until equipment stalls or trips.

#### Why the support must be local and fast

Sending reactive power down a long, loaded line is wasteful, since the line absorbs much of it on the way. So each area needs its own support.

| Tool | Raises, lowers, or both | Speed and limit |
| --- | --- | --- |
| Capacitor bank | Raises | Switched in steps |
| Reactor (large coil) | Lowers | Switched in steps |
| Spinning generator with voltage control | Both | Automatic and continuous, only if running |
| **Synchronous condenser** (a spinning machine with no engine) | Both | Automatic and continuous |
| Inverter set to control voltage (includes solid-state devices called STATCOMs) | Both | Very fast, limited by current rating |

In Iberia the step devices lagged. Plenty of reactor capacity sat unconnected because people had to switch it by hand. The continuous tools fell short too: the grid operator reports that plants required to regulate voltage failed to take in the reactive power expected of them. [powermag](https://www.powermag.com/anatomy-of-a-blackout-findings-from-the-spain-portugal-grid-collapse-final-report/)[ree](https://www.ree.es/en/press-office/news/press-release/2025/06/red-electrica-presents-report-incident-28-april-and-proposes-recommendations)

#### Misconception 1: "Grid stability is about frequency and inertia"

> [!question] Predict  
> Would much more spinning mass, and so more inertia, have saved the Iberian grid that day?

> [!check]- Answer & Why  
> **Refute:** No, on the evidence available. The European expert panel's simulations indicated that extra rotating mass would still have left Iberia losing synchronism.  
> [powermag](https://www.powermag.com/anatomy-of-a-blackout-findings-from-the-spain-portugal-grid-collapse-final-report/)  
> **Repair:** Inertia resists changes in **speed**, and therefore in frequency. It does not absorb reactive power. A spinning generator can do both jobs, but through different parts: its heavy **rotor** gives inertia, while the adjustable **electromagnet** on that rotor controls voltage. Seeing one machine do both is why the two get confused.

#### Misconception 2: "Only low voltage is dangerous"

> [!question] Predict  
> Frequency has fallen and automatic load shedding starts disconnecting customers. In an overvoltage emergency, does that help voltage?

> [!check]- Answer & Why  
> **Refute:** It can hurt. Disconnected customers stop absorbing reactive power, and the lines feeding them carry less. A published analysis judges that shedding arguably made the overvoltage worse in Iberia. The same work reports that switching it off would still not have averted the collapse.  
> [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC13577958/)  
> **Repair:** High voltage destroys and disconnects equipment just as surely as low voltage starves it. Shedding load is a remedy for a **shortfall**. Surplus reactive power needs **absorption**.

#### Boundary conditions and fair attribution

- **One reading is not the whole grid.** Granada's 400 kV reading was only 417.2 kV just before the first trip, yet the trip came from overvoltage on the 220 kV side of the transformer. [arxiv](https://arxiv.org/html/2612.27637)
- **Settings matter.** The panel also found that some overvoltage protection was set to act under the legal limits. [pv-magazine](https://www.pv-magazine.com/?p=336625)
- **No single cause.** The first trip is the **trigger**. Contributing conditions include fixed-ratio operation, weak response from voltage-control plants, manual reactors and a high ceiling.
- **Not simply "solar did it."** The problem was who was obliged and set up to control voltage. Inverters can do that job when required and configured to.

### Contrasting Cases

|  | Iberia, April 2025 | Tokyo, July 1987 | Large plant fails (illustrative) | Overloaded line sags (non-example) |
| --- | --- | --- | --- | --- |
| Starting problem | Surplus reactive power | Shortage of reactive power as air-conditioner demand climbed | Shortage of real power | Too much current heating a wire |
| First warning | Voltage high and rising | Voltage low and falling | Frequency falling | Line at its thermal limit |
| Helpful action | Absorb Mvar | Supply Mvar, reduce load | Add real power, shed load if needed | Move or reduce the flow |
| Effect of shedding load | Can worsen it | Helps | Helps | Can help |

The fourth column is not a voltage instability, although it can also end in a blackout. Its limit is temperature. Voltage and frequency may both look normal while the wire droops.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Give two ways a generator trip can push local voltage **up**. Then say what the same trip does to frequency.

> [!check]- Answer & Why  
> (1) If the generator was absorbing reactive power, that absorption vanishes. (2) Lines carrying its output are now lighter, so they absorb less and their steady supply wins. Meanwhile the lost real power pushes frequency **down**. One event moves the two ledgers in different directions. Note that a generator which had been **supplying** reactive power would lower voltage by leaving, so check what it was doing.

> [!question] 2. Discrimination  
> Diagnose each and name a first response.
>
> - **A:** Frequency drops from 50.00 to 49.3 Hz in seconds. Voltage holds near 400 kV.
> - **B:** Midday, light demand. Frequency 50.00 Hz. Voltage climbs from 405 to 431 kV in a minute.
> - **C:** Hot afternoon, heavy demand. Frequency 49.99 Hz. Voltage slides from 392 to 371 kV with all capacitors already on.

> [!check]- Answer & Why  
> **A** is a real-power shortfall: call on frequency response, and shed load if the fall continues. **B** is overvoltage: switch in reactors and order machines and inverters to absorb. Do not shed load. **C** is heading toward voltage collapse: get more reactive supply **in that area**, and be ready to shed load there. B and C both have healthy frequency, so frequency alone would have told you nothing.

> [!question] 3. Novel transfer: a rate-case filing  
> A utility asks its commission to add a $40 million STATCOM to its **rate base** (the investment on which it may earn a return), repaid over 20 years at 8\%. An alternative is to pay existing generator owners $3 million a year for voltage control. The utility says: "Regulation rewards us for spending efficiently, so our choice must be the efficient one."
>
> Compare the yearly costs and judge the claim.

> [!check]- Answer & Why  
> Level annual payment:
>
> $$
> 40 \times \frac{0.08}{1 - 1.08^{-20}} \approx \$4.07 \text{ million per year}
> $$
>
> That is about $1.07 million a year more than the contract, on capital repayment alone.
>
> **The claim is wrong as reasoning.** Under rate-of-return regulation, the utility typically earns a return on equipment it owns, and usually no comparable profit on a service it buys. That is an incentive to **build**, not proof of thrift.
>
> **It does not follow that the STATCOM is a bad buy.** Ask whether the contracted generators will be running when needed, what it costs to keep them running, whether they are close enough to the weak spot, and whether they respond as fast. Also ask for running costs of the STATCOM. A generator's low cost per megawatt-hour of energy answers none of these, because energy price does not include voltage support.

> [!question] 4. Spiral link to inertia  
> A proposal says: "Install flywheels that add inertia, and April 2025 cannot happen again." The flywheels connect through fixed-ratio inverters. Evaluate it.

> [!check]- Answer & Why  
> The claim fails. Stored spinning energy can slow or cushion a **frequency** change. The April 2025 problem began as surplus reactive power, and an inverter locked to a fixed ratio does not respond to rising voltage. Ask for **voltage-controlling** capability: how many Mvar it can absorb, how fast, and where. A synchronous condenser with voltage control could supply that along with some inertia, but the voltage benefit would come from the control, not the mass.

### Retention Anchors

**Primitives**

- **Voltage operating band:** a local floor and ceiling around the design voltage.
- **Reactive power (Mvar):** supplying it raises voltage, absorbing it lowers voltage.
- **Overvoltage / voltage collapse:** self-feeding runaway upward / downward.

**Causal edges**

- Lighter line flow → less absorption → voltage up
- Overvoltage trip of an absorbing plant → less absorption → higher voltage → more trips
- Heavy flow → more absorption → sag → motors draw more current → deeper sag
- Real-power shortfall → frequency down (a separate ledger)

**Refuted**

- ✗ "Stable frequency and ample inertia mean a stable grid." → Voltage must be controlled too, place by place.
- ✗ "Only low voltage is dangerous." → High voltage trips equipment and can cascade.
- ✗ "Return on rate base rewards efficient spending." → It can reward owning more capital.

**One-line diagnostic:** *Which moved first, frequency or voltage, and which way?*
