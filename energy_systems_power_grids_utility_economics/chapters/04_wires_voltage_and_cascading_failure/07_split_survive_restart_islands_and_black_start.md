## Split, Survive, Restart: Islands and Black Start

### Advance Organizer

You have watched one trip become a regional blackout: lines overload, protection opens them, and the flow piles onto whatever is left. Load shedding (switching off some customers to save the rest) and generator self-protection trips are the last moves in that sequence.

This unit asks what happens next. When the breaking lines cut a grid into pieces, **which pieces stay lit, and how do you relight the dark ones?**

> [!question] Entry Prediction  
> A storm cuts a region into two pieces that are no longer connected.
>
| Piece | Generation running inside it | Demand inside it |
| --- | --- | --- |
| City | 900 MW | 1,600 MW |
| Hills | 220 MW | 200 MW |
>
> 1. Which piece is more likely to stay lit?
> 2. The City goes dark. Can you fix it by closing every switch at once when a power source returns?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why
>
> 1. **The Hills.** It has 20 MW too much, a small correction. The City is 700 MW short, which is about 44% of its demand. Having more generators matters less than the mismatch inside the piece.
> 2. **No.** A restarting grid is small and fragile, and a huge sudden demand knocks it over again. You will see why below.

---

### Intuition to Formalism

#### Concrete: South Australia, 28 September 2016

South Australia's grid was joined to the neighbouring state of Victoria mainly by the **Heywood interconnector**. An *interconnector* is a large transmission link between two regional grids. A second, smaller link carried direct current.

A severe storm damaged transmission lines. Then:

- Nine wind farms had a protection setting that cut their output after repeated voltage dips. Together they shed 456 MW in under seven seconds. [thenewdaily](https://www.thenewdaily.com.au/news/state/sa/2017/03/28/aemo-blames-wind-farm-settings-sa-blackout-report)
- Extra power immediately rushed in from Victoria. Heywood's flow peaked around 890 MW, against a nominal capacity of 650 MW. [aer](https://www.aer.gov.au/system/files/Fact%20sheet%20-%20Black%20System%20Event%20Compliance%20Report%20-%20Investigation%20into%20the%20pre-event%20system%20restoration%20and%20market%20suspension%20aspects%20surrounding%20the%2028%20September%202016.pdf)
- Protection detected that the two sides were about to stop keeping time with each other (*loss of synchronism*) and opened the link.
- South Australia was now alone. Its frequency collapsed, and the state went black, cutting off 850,000 customers. [en.wikipedia.com](https://en.wikipedia.com/wiki/2016_South_Australian_blackout)

A piece of grid that has been cut off and must balance by itself is called an **island**.

#### Representational: keep the island's books

**Worked example.** Just before the trouble, 883 MW of wind, 330 MW of gas and 613 MW of imports were serving demand. Of the imports, 114 MW came over the direct-current link. [aemc](https://www.aemc.gov.au/sites/default/files/content/c689a94d-57e7-4821-bf11-56318c481165/Letter-to-John-Pierce-Review-of-Black-System-Event-Dec-16.PDF)[nerc](https://www.nerc.com/pa/rrm/ea/Lessons%20Learned%20Document%20Library/LL20170701_Loss_of_Wind_Turbines_due_to_Transient_Voltage_Disturbances.pdf)

| Step | Calculation | Result | Why this step |
| --- | --- | --- | --- |
| 1. Check the starting balance | 883 + 330 + 613 | 1,826 MW = demand | Supply must equal demand at every instant |
| 2. Remove the lost wind | 883 − 456 + 330 | 757 MW local generation | This is what remains inside the state |
| 3. Cut the main link, keep the small one for now | 757 + 114 | 871 MW supply | Only supply that can still reach the island counts |
| 4. Find the gap | 1,826 − 871 | **955 MW short** | This must be closed almost instantly |
| 5. Compare with demand | 955 ÷ 1,826 | **about 52%** | Shows how severe the shock is |

This bookkeeping is approximate. It ignores losses and other second-by-second changes, and it lands close to the roughly 890 MW measured on Heywood. Either way, the island lost about half of its supply.

Automatic load shedding existed for exactly this kind of event. However, the frequency changed too fast for the load-shedding scheme to work, and the operator (AEMO, the Australian Energy Market Operator) concluded that after separation the blackout was inevitable. [wecanfigurethisout](https://www.wecanfigurethisout.org/ENERGY/Web_notes/Wind/Wind_Supporting_Files/AEMO%20releases%20final%20report%20into%20SA%20blackout%20-%20blames%20wind%20farm%20settings%20for%20state-wide%20power%20failure%20-%20Australian%20Broadcasting%20Corp.pdf)

#### Abstract: the island rule

$$
\text{gap} = \text{demand inside} - (\text{generation inside} + \text{imports still connected})
$$

- **Short** (gap above zero): frequency falls. The island lives only if spare output raised quickly, plus load shed in time, covers the gap.
- **Surplus** (gap below zero): frequency rises. The island lives only if generators can turn down, or some can be disconnected, quickly enough.
- **Near balance:** ordinary frequency response can absorb it.

A shortcut follows: **the power that was flowing into a piece over the lines that broke is the shock it must survive.**

```mermaid
flowchart TD
    A["Lines open: an island forms"] --> B{"Demand vs supply inside"}
    B -->|Short| C["Frequency falls"]
    B -->|Surplus| D["Frequency rises"]
    B -->|Near balance| E["Small correction: lit"]
    C --> F{"Spare output plus shedding covers gap in time?"}
    D --> G{"Turn-down plus trips covers excess in time?"}
    F -->|Yes| H["Lit, with some customers off"]
    F -->|No| I["Dark"]
    G -->|Yes| J["Lit"]
    G -->|No| I
```

Passing this test is necessary but not a guarantee. Voltage must also stay in its operating band, and protection must not trip something unexpected.

#### Your turn: three islands

The picture shows an invented region broken into three islands. Island A is near balance, B is short and C has a surplus.

<!-- tapestry-visual:start id=ch04.it07.v1 -->
![Map of a region split into three islands. A has matched generation and demand and is lit, B has too little generation and is dark, and C has extra generation, is lit, and shows rising frequency.](Attachments/ch04_it07_v1.jpg)
*What sits inside each fragment when the lines break decides its fate. A surplus island stays lit only if it can reduce output in time.*
<!-- tapestry-visual:end id=ch04.it07.v1 -->

Assume every response listed arrives in time.

| Island | Generation | Demand | What it can do quickly |
| --- | --- | --- | --- |
| A | 510 MW | 500 MW | Turn down 20 MW |
| B | 300 MW | 700 MW | Raise 60 MW, shed 210 MW of demand |
| C | 450 MW | 300 MW | Turn down 60 MW, disconnect a unit producing 100 MW |

**A is worked:** the gap is 500 − 510 = −10 MW, a 10 MW surplus. It can turn down 20 MW, so it stays lit.

> [!question] Faded Step 1: Island B  
> Find the gap and the total it can close. Lit or dark?

> [!check]- Answer & Why  
> Gap = 700 − 300 = 400 MW short. It can close 60 + 210 = 270 MW. That leaves 130 MW uncovered, so frequency keeps falling until generators protect themselves by tripping. **Dark.** Shedding helps only if it is large enough *and* fast enough.

> [!question] Faded Step 2: Island C  
> Which way does frequency move, and can C survive?

> [!check]- Answer & Why  
> Gap = 300 − 450 = −150 MW, so frequency **rises**. C can remove 60 + 100 = 160 MW, which is enough. **Lit**, with a slight shortfall of 10 MW afterwards that must be covered by raising the remaining output again. Too much supply is also an emergency.

---

### First-Principles Mechanism & Misconceptions

#### Why one wire both helps and harms

While grids are joined, their spinning generators are locked to a shared frequency. Lose a generator anywhere and machines everywhere slow slightly and contribute. This is **mutual aid**: each region can lean on its neighbours' reserves.

The same physics makes **contagion** possible. A disturbance on one side pulls power from the other, and that flow can overload the next path, as in the cascades you studied. Splitting destroys the shared frequency: each island now has its own signal and only its own resources to answer it.

> [!question] Misconception check: "More interconnection only ever makes a grid safer"  
> **Predict:** South Australia had a link that could instantly send help. Did that help remove the danger?

> [!check]- Answer & Why  
> **Refute:** The link did cover the lost wind at first. But the help grew past what the link could carry stably, protection opened it, and the state then had to replace the whole flow by itself.
>
> **Repair:** A link is a source of help *and* a possible single large loss. Ask two questions. Can the neighbour's help get through when something fails? How big is the shock if the link itself vanishes while heavily used? Interconnection usually adds valuable security, but it does not remove the need for a plan to survive separation.

Note the trigger-versus-condition distinction. The storm and the damaged lines started it. The wind farms' repeated-dip setting and the heavy reliance on imports shaped the outcome. The wind did not stop blowing; equipment reduced its output to protect itself.

#### Black start: relighting from nothing

Most large power stations need electricity *before* they can make any. Their pumps, fans and controls (together called **auxiliaries**) must run first. A **black-start** source is one that can start with no help from the grid, for example a hydro plant or a generator with its own diesel starter.

There is no tank of ready-made electricity to pour back in. What a black-start plant keeps ready is water or fuel, plus the means to get a machine turning.

The **restoration order** follows from what each step needs:

```mermaid
flowchart LR
    S1["1 Make safe: isolate damage, open switches"] --> S2["2 Get one live source"]
    S2 --> S3["3 Energise a path to a big station"]
    S3 --> S4["4 Run auxiliaries, start big generators"]
    S4 --> S5["5 Add load in small blocks"]
    S5 -->|"Frequency and voltage steady"| S5
    S5 --> S6["6 Synchronise islands and rejoin"]
```

The live source can be a black-start plant or a healthy neighbour. If a neighbour supplies it, rejoining happens early, at step 2. When two live islands are joined, their frequency, voltage and wave timing must first be matched. This check is called **synchronising**.

**Worked example (invented island, no neighbour).** It has a 40 MW black-start hydro plant, a 200 MW gas station needing 12 MW for auxiliaries, an 8 MW hospital area and 150 MW of total demand including the hospital. Hydro alone can absorb a sudden step of 10 MW.

| Action | Why now |
| --- | --- |
| Open the switches to all customer areas | Stops the whole town reconnecting the moment a line goes live |
| Start the hydro plant | Nothing else can start itself |
| Energise a line to the gas station and connect the 8 MW hospital | Critical load, within the 10 MW step, and it helps keep a nearly empty line's voltage from rising too high |
| Start gas auxiliaries one motor at a time | 8 + 12 = 20 MW fits within hydro's 40 MW, and each step stays small |
| Start the gas unit and synchronise it | Adds capacity and spinning mass |
| Add suburbs in blocks of 15 MW, now that a 25 MW step is tolerable | The remaining 142 MW takes 10 blocks, with a pause after each for frequency to settle |

> [!question] Misconception check: "Just switch everything back on at once"  
> **Predict:** In the island above, only the hydro plant is running. All 150 MW is connected in one action. What happens?

> [!check]- Answer & Why  
> **Refute:** The step is 150 MW against a tolerance of 10 MW and a capacity of 40 MW. Frequency plunges, the hydro plant trips to protect itself, and you are black again.
>
> Real load can be even worse than the pre-blackout figure. Motors draw a brief starting surge (*inrush*), and many fridges, pumps and air conditioners try to start together.
>
> **Repair:** Grow generation and load together, in steps the island can absorb, and confirm that it has recovered before the next step.

**What really happened in South Australia.** The plan used a local restart plant together with supply from Victoria. The local route failed: at Quarantine Power Station, a circuit breaker tripped repeatedly due to in-rush current, and the large unit needed could not be started. The other contracted restart generator had suffered storm damage and was poorly placed to help anyway. [en.wikipedia.com](https://en.wikipedia.com/wiki/2016_South_Australian_blackout)

The repaired Victorian path, through the same Heywood link, supplied the restart, and the first customers had power back by 19:00. Areas with physical line damage waited much longer. [aer](https://www.aer.gov.au/system/files/Fact%20sheet%20-%20Black%20System%20Event%20Compliance%20Report%20-%20Investigation%20into%20the%20pre-event%20system%20restoration%20and%20market%20suspension%20aspects%20surrounding%20the%2028%20September%202016.pdf)

---

### Contrasting Cases

| Case | Island with a balance to manage? | Outcome | What decides it |
| --- | --- | --- | --- |
| South Australia, September 2016 | Yes, very short | Dark | Huge gap, frequency too fast for shedding |
| Other South Australian separations | Yes | Stayed alive | More spinning generators online meant slower frequency change than in 2016 |
| Invented Island C | Yes, surplus | Lit | Output removed in time |
| **Non-example:** a suburb whose only supply line falls, with no generation inside | No | Dark | Simply disconnected; there is nothing to balance |
| **Non-example:** a house with ordinary grid-tied rooftop solar and no backup system | No | Usually dark | Its inverter is designed to shut off, so it does not energise lines that workers believe are dead [wecanfigurethisout](https://www.wecanfigurethisout.org/ENERGY/Web_notes/Wind/Wind_Supporting_Files/AEMO%20releases%20final%20report%20into%20SA%20blackout%20-%20blames%20wind%20farm%20settings%20for%20state-wide%20power%20failure%20-%20Australian%20Broadcasting%20Corp.pdf) |

The first two rows matter most. Separation does not automatically mean blackout. The size of the gap and the speed of the frequency change decide it.

---

### Exit Check

Answer from memory before opening each check.

> [!question] 1. Mechanism recall  
> Why does the flow on a link just before it opens tell you so much about what happens next?

> [!check]- Answer & Why  
> That flow was part of the instant-by-instant balance. When the link opens, the importing side is suddenly short by about that amount and the exporting side has about that much surplus. Each side's frequency then moves until local responses close the gap or protection trips.

> [!question] 2. Discrimination  
> Which is an island? (a) Operators switch off a neighbourhood for an hour to save the grid. (b) A factory disconnects from a failing grid and keeps running on its own generator. (c) A fallen pole cuts power to one street.

> [!check]- Answer & Why  
> **(b).** It is separated and balancing its own generation against its own demand. In (a) and (c), load is simply disconnected. The rest of the grid carries on, and the dark area has no balance of its own to manage.

> [!question] 3. Novel transfer: test a claim  
> A proposal says: "With our new link, the region no longer needs local backup." On a typical night, demand is 2,000 MW, local generation is 1,300 MW and the link imports 700 MW. If the link opens, local plants can raise 50 MW and automatic shedding can drop 500 MW in time. Evaluate the claim.

> [!check]- Answer & Why  
> Gap = 700 MW. Closable = 50 + 500 = 550 MW. The island is **150 MW short**, so it goes dark under these assumptions. The claim counts the link's help but ignores its loss.
>
> Fixes include at least 150 MW more fast local response (or fast shedding), or limiting imports to 550 MW. Even a successful rescue here would leave 500 MW of demand switched off. Real engineering would also check speed and voltage.

> [!question] 4. Novel transfer: restart  
> Put these in order: (P) add suburbs in blocks; (Q) power a large station from a healthy neighbour; (R) isolate damaged lines and open switches; (S) run auxiliaries and start the station's generators. Then: there is 240 MW of normal load, the island tolerates a 30 MW step, and reconnected blocks first draw 1.5 times normal. What is the fewest number of blocks?

> [!check]- Answer & Why  
> **R → Q → S → P.** Each step needs the one before. In practice, a little load may be connected earlier to hold voltage down.
>
> The largest block in normal terms is 30 ÷ 1.5 = 20 MW, so 240 ÷ 20 = **12 blocks**. Using 30 MW blocks would cause 45 MW steps and risk another collapse.

> [!question] 5. Spiral link  
> Earlier you met networks of independent parts that coordinate through a shared signal. What happens to that signal when a grid splits, and how does it connect to load shedding and generator trips?

> [!check]- Answer & Why  
> The one shared frequency becomes a separate frequency in each island. Each part still reacts to what it measures locally, without waiting for a central command. In a short island, falling frequency triggers shedding. If shedding is too small or too slow, generator self-protection trips follow, which widens the gap and darkens the island. In a connected network, partial failure can be contained, but only if the surviving part has enough resources of its own or can still receive help.

---

### Retention Anchors

**Primitives**

- **Interconnection:** one link carries both help and trouble.
- **Island:** a cut-off piece of grid that must balance itself.
- **Black-start order:** make safe → live source → big station auxiliaries → generators → load in blocks → synchronise and rejoin (earlier if the neighbour is the source).

**Causal edges**

- Link opens → the flow it carried becomes a shortage on one side and a surplus on the other.
- Big gap and little spinning mass → fast frequency change → shedding may be too slow.
- Large load step on a small island → frequency collapse → blackout again.

**Refuted misconceptions**

- "Switch everything on at once." Restore in blocks the island can absorb.
- "More interconnection is only ever safer." It adds shared reserves, and also dependence and paths for trouble to travel.
