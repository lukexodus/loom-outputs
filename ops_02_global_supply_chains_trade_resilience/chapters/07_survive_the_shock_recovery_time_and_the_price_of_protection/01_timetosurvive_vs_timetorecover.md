## Time-to-Survive vs. Time-to-Recover

### Advance Organizer

In March 2021, fire damaged part of a Renesas chip factory in Japan that supplied many carmakers. Production restarted in about four weeks, but full production capacity took about three months. A customer planning around "four weeks" would have planned around the wrong date.

**Goal:** For a failed point in a supply network, work out how long you can keep going, how long it takes for supply to return to you, and what the difference costs.

**Use this when** a supplier, plant, port or route stops delivering, or when you ask what would happen if it did.

**Three refreshers:**

- **A Ten-Minute Fire:** after a small fire at a Philips chip plant in 2000, the first estimate was about a week of delay. The disruption ran for months. Nokia acted quickly; Ericsson was slower to respond.
- **Shock Response:** you compare the cost of waiting with the cost of rerouting or flying goods in (an "air bridge").
- **Criticality Is Not Spend:** a cheap part can stop an expensive product.

> [!question] Entry Prediction  
> Your only chip supplier has a factory fire. You have 30 days of chips, counting your shelf and a shipment already on the way. The supplier says, "Repairs will take 30 days."
>
> How many days will your production line stand still: none, a few, or many? What is your reason?

> [!check]- Answer & Why  
> **Possibly many.** In the worked example below, it is 60 days.
>
> "30 days of stock, 30 days of repair" compares two different finish lines. Your stock is measured at **your line**. The repair estimate is measured at **the supplier's building**. A repaired factory still has to get back to speed, make the chips and ship them to you.

### Conceptual Why + Worked Example

#### Picture it first

A factory draws water from a tank. The pipe that fills the tank breaks. A crew starts repairing it while the tap keeps running. The question is which finishes first: **the water or the repair**.

<!-- tapestry-visual:start id=ch07.it01.v1 -->
![Two scenes. First, a tank drains to a factory tap while a crew repairs the broken inlet pipe beside a clock. Later, the tank and tap are dry and the factory is idle while repair continues.](Attachments/ch07_it01_v1.jpg)
*The tank empties before the pipe is working again. The dry spell between is the exposure gap.*
<!-- tapestry-visual:end id=ch07.it01.v1 -->

The mapping:

| In the picture | In a supply chain | New term |
| --- | --- | --- |
| Water left in the tank | How long you can keep meeting demand using supply that got past the failure | **Time-to-survive (TTS)** |
| Repair clock | How long until enough supply reaches you again | **Time-to-recover (TTR)** |
| Dry spell | Days you have run out but supply is not back | **Exposure gap** |

**Where the picture breaks:** water flows as soon as a pipe is fixed. Parts do not. They must be processed, shipped and cleared through customs after the repair. Parts also are not interchangeable like water, so one missing item can stop the whole line.

#### Worked example (hypothetical numbers)

You build 200 pump controllers a day. Each needs one chip from a single *fab* (a chip factory). A fire stops the fab on Day 0. Each controller you cannot build loses $45 of **margin**: the sale price minus the costs you avoid by not building it. Assume those sales are lost for good.

**Step 1. Fix the failed point and the start time.** The fab, Day 0. *Why:* both clocks must start at the same moment, or subtracting them means nothing.

**Step 2. Find TTS.** Count only usable chips that the fire cannot touch.

| Supply | Chips | Days at 200 a day |
| --- | --- | --- |
| On your shelf | 4,000 | 20 |
| Already shipped, lands Day 12 | 2,000 | 10 |
| **TTS** | **6,000** | **30** |

*Why:* the shipment counts because it has left the fab and lands before your shelf empties.

**Step 3. Find TTR.** Follow the recovery all the way to your dock.

| Stage after the fire | Days | Finishes on |
| --- | --- | --- |
| Repair and restart | 30 | Day 30 |
| Climb back to the needed rate | 15 | Day 45 |
| Make a new batch of chips from start to finish | 40 | Day 85 |
| Fly and clear customs | 5 | Day 90 |

So TTR is **90 days**. *Why:* a restart is not a delivery. To keep this first pass simple, we assume nothing usable arrives before the first full-rate batch.

**Step 4. Find the exposure gap.** $90 - 30 = 60$ days. *Why:* for the first 30 days you are covered, and from Day 90 you are supplied again. Only the stretch between is unserved.

**Step 5. Price it.** Daily margin lost is $200 \times \$45 = \$9{,}000$. Over the gap, $60 \times \$9{,}000 = \$540{,}000$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 230" width="100%" role="img" aria-label="Worked example timeline (svg_diagram): supply lasts 30 days, recovery takes 90 days, leaving a 60 day exposure gap" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Worked example timeline (svg_diagram)</title>  
<text x="8" y="45">Supply left</text>  
<rect x="110" y="25" width="180" height="30" fill="`#3b82f6`" fill-opacity="0.3" stroke="currentColor" />  
<text x="200" y="45" text-anchor="middle">TTS = 30 days</text>  
<text x="8" y="95">Recovery</text>  
<rect x="110" y="75" width="180" height="30" fill="`#f59e0b`" fill-opacity="0.3" stroke="currentColor" />  
<rect x="290" y="75" width="90" height="30" fill="`#f59e0b`" fill-opacity="0.3" stroke="currentColor" />  
<rect x="380" y="75" width="240" height="30" fill="`#f59e0b`" fill-opacity="0.3" stroke="currentColor" />  
<rect x="620" y="75" width="30" height="30" fill="`#f59e0b`" fill-opacity="0.3" stroke="currentColor" />  
<text x="200" y="95" text-anchor="middle">repair 30</text>  
<text x="335" y="95" text-anchor="middle">climb 15</text>  
<text x="500" y="95" text-anchor="middle">make 40</text>  
<text x="635" y="95" text-anchor="middle">5</text>  
<text x="660" y="95">TTR = 90</text>  
<text x="8" y="145">Your line</text>  
<rect x="110" y="125" width="180" height="30" fill="`#22c55e`" fill-opacity="0.25" stroke="currentColor" />  
<rect x="290" y="125" width="360" height="30" fill="`#ef4444`" fill-opacity="0.35" stroke="currentColor" />  
<text x="200" y="145" text-anchor="middle">running</text>  
<text x="470" y="145" text-anchor="middle">exposure gap: 60 days stopped</text>  
<line x1="110" y1="185" x2="650" y2="185" stroke="currentColor" />  
<line x1="290" y1="20" x2="290" y2="190" stroke="currentColor" stroke-dasharray="4 4" />  
<line x1="650" y1="70" x2="650" y2="190" stroke="currentColor" stroke-dasharray="4 4" />  
<text x="110" y="208" text-anchor="middle">Day 0: fire</text>  
<text x="290" y="208" text-anchor="middle">Day 30</text>  
<text x="650" y="208" text-anchor="middle">Day 90</text>  
</svg>

#### The general rule

$$
\text{Exposure gap} = \text{TTR} - \text{TTS} \quad (\text{use } 0 \text{ if the result is negative})
$$

$$
\text{Lost margin} = \text{gap days} \times \text{daily margin lost}
$$

David Simchi-Levi and colleagues developed this pairing and applied it at Ford. Some uses of "time-to-recover" stop when the failed site is working again. **This unit measures it at your line.** If someone hands you a TTR, ask where it was measured.

Two consequences matter:

- **Stock is time, not immunity.** You held 30 days of chips and still lost 60 days.
- **A low quote can hide this.** A unit price, or a cost ledger built on normal months, may show nothing about this $540,000.

The figure also feeds your expedite-versus-wait decision. An action that brought supply back 10 days sooner would recover $10 \times \$9{,}000 = \$90{,}000$ of margin, so compare its cost with that.

### Faded Example

In 2021 the grounded ship *Ever Given* blocked the Suez Canal for about six days, and schedule disruption continued after it was freed. The same logic applies to the hypothetical port closure below.

An e-bike assembler builds 80 bikes a day and loses $150 of margin for each bike not built. Its motors come from one plant through one port. The port closes on Day 0. The plant is undamaged.

- The shelf holds 18 days of motors.
- Motors already at sea cover 30 days of use and land steadily over Days 1 to 30.
- The port stays closed for 25 days.
- Waiting cargo then takes another 10 days to get aboard.
- Sailing and delivery take 30 days.

> [!question] Complete steps 2 to 4
>
> 1. **TTS** (done for you): $18 + 30 = 48$ days. The motors at sea are already past the closed port.
> 2. **TTR** = ____ + ____ + ____ = ____ days
> 3. **Exposure gap** = ____ days
> 4. **Lost margin** = ____

> [!check]- Answer & Why  
> 2. **TTR** $= 25 + 10 + 30 = 65$ days. Reopening only lets cargo start moving.  
> 3. **Gap** $= 65 - 48 = 17$ days. The line stops from Day 48 to Day 65.  
> 4. **Lost margin** $= 17 \times (80 \times \$150) = 17 \times \$12{,}000 = \$204{,}000$.
>
> "The closure is 25 days and we have 48, so we are safe" leaves out the queue and the voyage. "The closure is 25 days and the shelf holds 18, so we lose 7" also leaves out the motors at sea. Each shortcut measures only part of one clock.

### Boundary Conditions & Failure Modes

The simple subtraction assumes that all supply of the item stops, then returns in full. Check these cases before using it.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Only part of supply is lost | TTS is understated if you assume a total stop | Divide stock days by the share lost. Losing a 60% supplier stretches 12 days of stock to $12 / 0.6 = 20$ days, if the other supplier keeps delivering. Daily margin lost is then 60% of the full figure. |
| Two suppliers share a sub-supplier | "We have two sources" hides one common failure | Put the failed point at the shared sub-supplier. Both supplies stop. |
| Supply returns in stages | One restart date misstates the loss | Calculate each stage using the units still short per day. |
| Many parts | An average stock figure hides the shortage | Find TTS for each part affected. The line stops when the first required part runs out. |
| Stock is damaged, unsuitable or behind the failure | TTS is overstated | Count only stock you can actually receive and use. |
| Customers will wait | Not every delayed sale is lost | Count only margin truly lost, then add catch-up costs such as overtime. |
| You notice late | Actions that depend on you start late | Include that delay in TTR. |
| TTR is uncertain | One estimate gives false precision | Calculate a likely case and a late case. |

**Insurance does not make parts appear.** Under CIF (seller pays freight and insurance to the destination port), risk passes to the buyer once goods are on board at origin. If motors are damaged at sea, the buyer may have an insurance claim, but those motors still come out of TTS. Who bears the cargo loss and when you run out are separate questions.

The result is also the loss **if** this failure happens. It does not tell you how often it will happen.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted problem  
> A device maker builds 100 units a day, each using one $3 sensor. Each unit not built loses $120 of margin. A flood stops the only sensor plant on Day 0.
>
> - 1,200 good sensors are on the device maker's shelf.
> - 900 left the plant before the flood and will land on Day 5.
> - 600 are in the plant's flooded warehouse and are ruined.
> - Repairs take 35 days, climbing back to rate takes 10, making a new batch takes 14, and shipping with customs takes 4. These happen one after another, with no usable output earlier.
>
> Find TTS, TTR, the exposure gap and the lost margin.

> [!check]- Answer & Why
>
> - **TTS** $= (1{,}200 + 900) / 100 = 21$ days. The ruined sensors do not count.
> - **TTR** $= 35 + 10 + 14 + 4 = 63$ days.
> - **Gap** $= 63 - 21 = 42$ days.
> - **Lost margin** $= 42 \times 100 \times \$120 = \$504{,}000$.
>
> The $3 price does not enter the loss, because a missing sensor stops the sale of a whole device. Counting the ruined stock and using only repair time would give an 8-day gap and $96,000, far too low.

> [!question] 2. Transfer  
> A drink bottler buys bottle caps equally from two makers, one of them only 30 km away. Both cap makers buy resin (the raw plastic) from the same single chemical plant. That plant stops on Day 0.
>
> - The bottler holds 8 days of caps.
> - The cap makers' resin can supply another 6 days of the bottler's full demand, with no break in deliveries.
> - The chemical plant needs 20 days for repair and 6 to climb back to rate. Resin delivery then takes 3 days, and making and delivering caps takes 2.
> - Lost margin is $20,000 a day.
>
> A manager says, "We have two suppliers, one nearby, and stock on hand. We are protected." Test the claim.

> [!check]- Answer & Why
>
> - **TTS** $= 8 + 6 = 14$ days.
> - **TTR** $= 20 + 6 + 3 + 2 = 31$ days.
> - **Gap** $= 31 - 14 = 17$ days.
> - **Lost margin** $= 17 \times \$20{,}000 = \$340{,}000$.
>
> **The claim fails.** Both cap makers depend on the failed plant, so they run out together. The nearby maker's short delivery distance does not restore its resin. The stock delays the stoppage by days but does not last until recovery. Adding a third cap maker that used the same plant would leave this shared weakness in place.

### Retention Anchors

**Decision trigger:** when you hear "They will be fixed in X days" or "We have Y days of stock," ask: **Measured from when, and at whose door?**

**Procedure:** failed point → time-to-survive → time-to-recover → exposure gap → lost margin.

**Invariants:**

- Both clocks start at the same failure.
- Both are judged at the same place: your line.
- A negative gap counts as zero.

| Error trap | Correction |
| --- | --- |
| "Their repair time is our downtime." | Add the stages after repair, then subtract TTS. |
| "We hold inventory, so we are protected." | Compare how many days it lasts with TTR. |
| "Two suppliers means two independent sources." | Trace both upstream. |
| "The part is cheap, so the loss is small." | Price the margin on what you cannot sell. |
| "The cargo is insured." | Insurance may pay money, but it adds no days of supply. |
