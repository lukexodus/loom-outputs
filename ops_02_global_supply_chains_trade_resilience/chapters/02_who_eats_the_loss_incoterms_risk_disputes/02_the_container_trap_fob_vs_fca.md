## The Container Trap: FOB vs. FCA

### Advance Organizer

**Where this sits.** In **Three Handoffs, Not One**, you separated three questions: where *cost* passes, where *risk* passes, and who holds *title* (ownership), which the contract settles separately.

**The problem now.** A container is wrecked somewhere between a factory and a ship. The seller says "that was yours," and the buyer says "you never delivered it." This unit settles that argument for two Incoterms rules (standard trade shorthand, here the 2020 edition):

- **FOB**, "Free On Board"
- **FCA**, "Free Carrier"

Two terms before the case:

- **Risk passes** means that from this moment, accidental damage is the buyer's problem. The buyer must still pay the price, even for wrecked goods.
- A **container terminal** is the fenced port yard where containers wait, often for days, before cranes load them onto a ship.

> [!question] Entry Prediction  
> A chip packager in Penang sells a container of car microcontrollers to a buyer in Hamburg. The seller trucks it to the Penang terminal. Three days before loading, a yard vehicle crushes it.
>
> 1. Under **FOB Penang**, who bears the loss?
> 2. Under **FCA Penang container terminal**, is the answer the same?
>
> Commit to both answers and one reason before opening.

> [!check]- Answer & Why
>
> 1. **The seller.** The goods were not yet on board, so risk had not passed.
> 2. **No, the buyer bears it.** The seller had already handed the goods over at the named terminal to the side the buyer chose.
>
> The accident is identical. The contract places the finish line of the seller's delivery at two different points.

---

### Concrete-to-Abstract Model

#### The case

This is an illustrative case. The chips are worth $400,000. After the crush, 25% are still usable.

$$
\text{Loss} = \$400{,}000 - (0.25 \times \$400{,}000) = \$300{,}000
$$

The buyer booked the ocean voyage. The seller drove the container to the terminal, where it was received for the buyer's **carrier** (the company that will transport it). From then on, the seller no longer controlled how it was stacked or moved.

The picture below shows the stretch where the two rules disagree.

<!-- tapestry-visual:start id=ch02.it02.v1 -->
![Container port side view with a truck at the terminal, a crushed container in the yard, a crane and a ship. One marker at the truck shows where FCA passes risk, and one on the ship deck shows where FOB passes risk.](Attachments/ch02_it02_v1.jpg)
*Between terminal handover and on board, FCA puts the risk on the buyer while FOB leaves it on the seller.*
<!-- tapestry-visual:end id=ch02.it02.v1 -->

#### The structure

```mermaid
flowchart LR
    A["Factory"] --> B["Seller's truck on road"]
    B --> C["At named terminal, ready to unload"]
    C --> D["Waiting in yard: CRUSH"]
    D --> E["Crane lift"]
    E --> F["On board ship"]
    X["FCA terminal: risk passes here"] -.-> C
    Y["FOB: risk passes here"] -.-> F
```

#### The two rules

| Question | FOB | FCA |
| --- | --- | --- |
| When does risk pass? | When goods are **on board** the buyer's chosen ship | When goods are **handed over** to the buyer's carrier or other chosen receiver |
| Named place | A port of shipment | The seller's premises or another place, such as a terminal |
| Who arranges the main voyage? | Buyer | Buyer |
| Which transport? | **Sea and inland waterway only** | **Any mode**: truck, rail, air, sea, or a mix |

Under FCA, the named place decides what "handed over" means:

- **At the seller's premises:** delivery happens once the goods are **loaded onto the buyer's vehicle**.
- **Anywhere else:** delivery happens when the goods arrive **on the seller's vehicle, ready to be unloaded**, and are made available to the buyer's carrier or chosen receiver.

Under both rules, the cost-transfer point follows the same delivery event. Title does not.

#### The invariant

> **Find the delivery event named by the rule and place. Damage before it falls on the seller. Damage after it falls on the buyer.**

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the crane drop

**Contract:** FOB Kaohsiung, Incoterms 2020. A container of power chips worth $240,000 is dropped by the crane onto the quay (the dockside) before it reaches the ship. One third of the value is recovered.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Read rule and place | FOB, port of Kaohsiung | The rule sets the type of delivery event, and the place says where |
| 2. Name the delivery event | Goods placed on board | This is the only point where FOB moves risk |
| 3. Locate the accident | During the lift, **before** on board | Being near the ship, or hanging from the crane, is not on board |
| 4. Assign and calculate | Seller bears $\$240{,}000 - \$80{,}000 = \$160{,}000$ | Delivery had not happened |

**Consequence:** the seller has not yet delivered. It cannot demand the price as though it had, and it must deal with the damaged goods and its promise to supply.

> [!question] Faded Step: the highway rollover  
> **Contract:** FCA Tainan container terminal, Incoterms 2020. The seller's own truck overturns 20 km before the terminal. Goods worth $90,000 are a total loss.
>
> - Step 1 (given): FCA, named place is a terminal, not the seller's premises.
> - Step 2: The delivery event is ______.
> - Step 3: The accident happened ______ that event.
> - Step 4: ______ bears $______.
>
> Then change one thing: the contract says **FCA seller's factory**, and the *buyer's* truck overturns at the same spot. Who bears the loss?

> [!check]- Answer & Why
>
> - **Step 2:** arrival at the Tainan terminal, on the seller's truck, ready for unloading and available to the buyer's carrier.
> - **Step 3:** before.
> - **Step 4:** the **seller** bears **$90,000**. Leaving the factory did not count, because the contract put delivery at the terminal.
>
> **Changed contract:** the **buyer** bears it. Delivery was completed when the goods were loaded onto the buyer's truck at the factory, so the whole road journey came after it.

#### Repair 1: "FOB is the natural default for any export"

It is not, and containers show why.

- **Control and risk come apart.** The seller gives up the box at the terminal, but FOB leaves the seller carrying its risk until it is on board.
- **The dividing line is hard to prove.** A sealed container may not be opened until Hamburg. Showing whether the chips broke before or after loading can be very difficult.
- **The rule's own guidance says so.** The International Chamber of Commerce, which publishes Incoterms, points to FCA when containers are handed over at a terminal.

FOB still fits cargo the seller really does deliver onto the ship, such as grain poured into the hold.

Note the two separate tests. A container voyage passes the **transport test** for FOB (it goes by sea) but can fail the **handover test** (the seller lets go before loading).

A seller may want FOB because it needs a bill of lading showing the goods are on board. FCA 2020 lets the parties agree that the buyer will instruct its carrier to issue one to the seller. That document does not move the FCA risk point.

#### Repair 2: "Risk always passes when goods leave the seller's gate"

The gate has no special status. The contract's delivery event does.

| Contract | Truck crashes just outside the factory gate | Why |
| --- | --- | --- |
| FOB port | Seller's loss | Not on board |
| FCA named terminal, seller's truck | Seller's loss | Not yet at the terminal |
| FCA seller's premises, buyer's truck | Buyer's loss | Already loaded onto the buyer's vehicle |

The third row may *look* like a gate rule. The risk actually passed at loading, moments before the truck reached the gate.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without using the words "because the rule says so," explain to a new buyer why one yard crush lands on the seller under FOB and on the buyer under FCA terminal.

> [!check]- Answer & Why  
> A strong answer has this chain: **each rule defines when the seller has finished delivering → risk moves at that moment → the crush happened in the yard.**
>
> Under FCA terminal, the seller finished when it handed the container to the buyer's side, so the yard wait is the buyer's risk. Under FOB, the seller finishes only when the goods are on board, so the yard wait is still the seller's risk, even though the seller no longer controls the box.
>
> If your answer relied on who owned the chips or whose employee caused the crush, revisit it. Neither one moves the risk point.

> [!question] 2. A rerouted sourcing plan  
> A sea chokepoint closes, so a buyer moves urgent sensors from ship to air freight. The purchase order still reads **FOB Singapore**. The sensors are damaged in the airport cargo warehouse. What is wrong, and what should the order have said?

> [!check]- Answer & Why  
> **What is wrong:** FOB is a sea and inland waterway rule. It moves risk when goods are on board a ship, and this shipment has no ship. The order gives no workable delivery point, which invites a dispute with an uncertain outcome.
>
> **Better wording:** **FCA [named Singapore air cargo terminal], Incoterms 2020**. Risk then passes at a real handover. For damage after that handover, the buyer bears the loss.
>
> When a disruption changes the transport mode, recheck the trade term along with the route and lead time.

> [!question] 3. The cheaper quote  
> A buyer will take 24 containers a year, each carrying $200,000 of chips. Supplier A quotes FOB. Supplier B quotes FCA terminal, $100 cheaper per container. Assume a yard or loading accident destroys 1 container in 1,000 over the long run, and everything else is equal.
>
> Which quote costs the buyer less on average? Does choosing A make the accident less likely?

> [!check]- Answer & Why  
> Under B, the buyer takes on the yard and loading risk:
>
> $$
> \text{Expected loss per container} = \frac{1}{1{,}000} \times \$200{,}000 = \$200
> $$
>
> B saves $100 but adds $200 of expected loss, so **B costs $100 more per container**, or $24 \times \$100 = \$2{,}400$ a year. The lowest quoted price is not the lowest total cost.
>
> **A does not make the accident less likely.** It only changes who pays. The buyer's production may still stop while replacement chips are made. Also, $200 is a long-run average: the buyer under B loses $0 on most containers and $200,000 on a bad one.
>
> "Everything else is equal" is a simplification made to isolate the risk effect.

---

### Retention Anchors

**Core primitives**

- **FOB:** risk passes when goods are **on board**. Sea and inland waterway only.
- **FCA:** risk passes on **handover to the buyer's carrier or chosen receiver** at the named place. Any mode.

**Causal edges**

- Rule + named place → delivery event → risk transfer
- Accident before delivery → seller's loss. Accident after delivery → buyer's loss.
- Container surrendered at a terminal + FOB → seller holds risk without control
- Changing the term → moves who bears the loss, not how often accidents happen

**Boundary conditions**

- These rules apply because the contract adopts them. Read any clause that changes them.
- Write the full form: **rule + exact place + "Incoterms 2020."** A phrase such as "FOB factory" may follow a different national usage or cause a dispute.
- The examples assume the buyer arranges its carrier and that carrier performs on time.
- Risk passing does not tell you who holds title.
- Who bears the loss between seller and buyer is separate from whether money can be recovered from whoever caused the damage.

**One-line recall:** *Ask where delivery happened, then ask whether the damage came before or after.*
