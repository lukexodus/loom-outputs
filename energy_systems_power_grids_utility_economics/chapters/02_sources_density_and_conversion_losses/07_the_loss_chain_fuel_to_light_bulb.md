## The Loss Chain: Fuel to Light Bulb

Riverbend Power, an invented utility, files a rate case asking customers to pay its fuel bill. One line of testimony says:

> "For every kilowatt-hour on your meter, we had to burn about three kilowatt-hours of fuel."

A customer objects: "A kilowatt-hour is a kilowatt-hour. Where did the other two go?" This unit lets you check the utility's figure yourself.

### Advance Organizer

**Goal.** Write code that multiplies stage efficiencies and reports how much fuel heat one delivered kWh required.

**When to use it.** Use it whenever energy passes through several steps in a row and a claim compares what went in with what came out.

**Refreshers**

- **Chains:** each stage keeps a fraction of what *reached it*, so you multiply the fractions.
- **Code:** a `for` loop visits each item in a list, and an `if` condition acts only when a test is true.
- **Heat rate:** this is the fuel heat used per kWh of electricity generated, so plant efficiency is 3600 kJ divided by the heat rate in kJ/kWh (1 kWh = 3600 kJ).

**Three new terms**

| Term | Plain meaning |
| --- | --- |
| **Primary energy** | Energy at the start, before conversion. Here it is the heat from burning fuel. |
| **Delivered energy** | Energy that arrives at the customer's meter. |
| **Grid delivery losses** | Electricity that leaves the plant but does not reach a meter. |

The fourth idea ties them together. **End-to-end efficiency** is the fraction of the starting energy that survives to the end of the chain you have chosen.

> [!question] Entry Prediction  
> A plant turns 36% of its fuel heat into electricity. Transmission (the long high-voltage lines) then loses 2%, and distribution (the local lines) loses 5% of what reaches it. About how much fuel heat does 1 kWh at the meter require?
>
> A) 1 kWh B) 2.78 kWh C) 2.98 kWh D) 3.45 kWh

> [!check]- Answer & Why  
> **C, 2.98 kWh.**
>
> - **A** treats a kWh of electricity as equal to a kWh of fuel heat. They are the same *amount* of energy, but making the first took much more than one of the second.
> - **B** is $1/0.36$. It stops at the plant and forgets the wires.
> - **D** adds losses: $64 + 2 + 5 = 71$, leaving 29%. The 2% and 5% apply only to the electricity still left, not to the original fuel.

### Conceptual Why + Worked Example

#### Why multiply?

Start with 100 kWh of fuel heat. The plant passes on 36 kWh. Transmission never sees the other 64, so it can only lose part of the 36. Each stage takes its share from a **smaller pile**.

```mermaid
flowchart LR
    F["Fuel heat<br/>100 kWh<br/>PRIMARY"] -->|"plant keeps 36%"| G["Leaves plant<br/>36.0 kWh"]
    G -->|"transmission keeps 98%"| T["After transmission<br/>35.3 kWh"]
    T -->|"distribution keeps 95%"| M["At the meter<br/>33.5 kWh<br/>DELIVERED"]
    M -->|"LED keeps 30%"| L["Light<br/>10.1 kWh"]
    F -.->|"64.0 kWh"| X["Heat rejected at plant"]
    G -.->|"0.7 kWh"| Y["Warmed lines and transformers"]
    T -.->|"1.8 kWh"| Y
    M -.->|"23.5 kWh"| Z["Heat from the bulb"]
```

The largest loss happens at the plant, through the cooling tower, chimney and equipment you traced earlier. Much of it is forced by physics: the Carnot limit keeps any heat engine below 100%.

#### Worked example

The plant's heat rate is 10,000 kJ/kWh. All values here are round teaching numbers.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Plant efficiency | $3600 / 10000 = 0.36$ | Turns a heat rate into a fraction kept. |
| 2. Turn losses into fractions kept | $1 - 0.02 = 0.98$ and $1 - 0.05 = 0.95$ | You multiply what survives, not what is lost. |
| 3. Fuel to meter | $0.36 \times 0.98 \times 0.95 = 0.335$ | This is the end-to-end efficiency up to the meter. |
| 4. Fuel per delivered kWh | $1 / 0.33516 = 2.98$ kWh | We want input per unit of output, so we divide 1 by the efficiency. |

So Riverbend's "about three" is consistent with these inputs.

To go on to light, multiply by the bulb: $0.335 \times 0.30 = 0.101$. About 10 of every 100 kWh of fuel heat becomes light. With an old filament bulb at 5%, it would be under 2.

#### The same steps in code

```python
stages = [0.36, 0.98, 0.95]    # plant, transmission, distribution

chain = 1.0                    # before any stage, everything is left
for stage in stages:
    if stage > 1:
        print("Check input: write 36% as 0.36")
    chain = chain * stage      # a running product, like a running total

fuel_kwh = 1 / chain           # fuel heat for 1 delivered kWh

print("End-to-end efficiency:", round(chain * 100, 1), "%")
print("Fuel heat per delivered kWh:", round(fuel_kwh, 2), "kWh")
```

Printed result:

```text
End-to-end efficiency: 33.5 %
Fuel heat per delivered kWh: 2.98 kWh
```

`chain` starts at 1, not 0, because anything multiplied by 0 stays 0.

#### Is one point always worth the same?

Improve one stage at a time by one percentage point and rerun the chain:

| Change | Fuel per delivered kWh | Fuel heat saved |
| --- | --- | --- |
| No change | 2.984 kWh | none |
| Plant 36% → 37% | 2.903 kWh | 0.081 kWh |
| Transmission 98% → 99% | 2.954 kWh | 0.030 kWh |
| Distribution 95% → 96% | 2.953 kWh | 0.031 kWh |

The plant point saves about **2.6 times** as much. Going from 36 to 37 raises that stage by 1/36 of itself, while going from 95 to 96 raises it by only 1/95.

A 1% *relative* improvement (multiplying any one stage by 1.01) would save the same fuel at every stage. Always ask which kind of "1%" a claim means. Fuel saved also does not settle which upgrade to buy, since their costs differ.

### Faded Example

A combined-cycle gas plant (one that reuses its hot exhaust to make more electricity) has a heat rate of 7,200 kJ/kWh. Transmission loses 3% and distribution loses 8%.

> [!question] Fill the three blanks, then predict the printed line
>
> 
>
```python
heat_rate = 7200
losses = [0.03, 0.08]          # transmission, distribution

chain = ________               # (1) plant efficiency
for loss in losses:
    chain = ________           # (2) apply one grid stage
fuel_kwh = ________            # (3) fuel heat per delivered kWh

print("Fuel heat per delivered kWh:", round(fuel_kwh, 2), "kWh")
```

> [!check]- Answer & Why
>
> 1. `3600 / heat_rate` gives 0.50. The chain starts at the plant's own fraction.
> 2. `chain * (1 - loss)` keeps what survives. Writing `chain * loss` would keep only the lost part.
> 3. `1 / chain` turns "output per unit of fuel" into "fuel per unit of output".
>
> The result is $0.50 \times 0.97 \times 0.92 = 0.4462$, so it prints `Fuel heat per delivered kWh: 2.24 kWh`.

### Boundary Conditions & Failure Modes

#### Where the arithmetic goes wrong

- **Wrong base for a loss.** An 8% loss of what was *sent* means sending $1/0.92 = 1.087$ kWh per delivered kWh, not 1.08.
- **Counting the plant's own use twice.** Plants use some of their electricity for pumps and fans. A "net" heat rate already includes this, while a "gross" one does not, so check which you have.
- **Averaging efficiencies.** Suppose half the electricity leaving two plants comes from a 36% plant and half from a 50% plant. Take the weighted average of *fuel per kWh*: $0.5(1/0.36) + 0.5(1/0.50) = 2.39$. That is an efficiency of 41.9%, not 43%.

#### Where the model stops

- **Losses change with load.** Lines generally lose a larger percentage when heavily loaded, so an average figure can understate losses at the evening peak.
- **Not every "loss" is heat.** A utility's reported system loss may include theft and metering errors. That electricity was used but never properly billed.
- **The chain's start is a choice.** This one begins at the plant's burner. Extracting and transporting fuel would add earlier stages.
- **No fuel burned.** Wind and solar still face grid losses, but statistical agencies use different conventions for stating their "primary energy". Check the convention before comparing totals.

#### What the number does not tell you

- **A kWh is not equally useful from every source.** An electric heater turns 1 delivered kWh into about 1 kWh of heat, but here that took about 3 kWh of fuel. A gas heater keeping 85% would need only about 1.2 kWh.
- **A plant-gate price is incomplete.** A lifetime cost per kWh measured where power leaves the plant (often called LCOE, levelized cost of electricity) leaves out delivery losses and other system costs.
- **Regulation may not reward saving.** Where rules pass fuel and losses through to customers, while utility profit comes from money invested in equipment, burning less fuel does not automatically earn the utility more. Some commissions cap the losses that can be charged, so read the actual tariff.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: build it unaided  
> A coal plant has a heat rate of 10,800 kJ/kWh. Transmission loses 3% and distribution loses 12%.
>
> 1. Write code that prints the fuel heat for one delivered kWh.
> 2. Which saves more fuel: raising plant efficiency by one percentage point, or cutting distribution loss from 12% to 11%? Explain why.

> [!check]- Answer & Why
>
> 
>
```python
heat_rate = 10800
losses = [0.03, 0.12]

chain = 3600 / heat_rate
for loss in losses:
    chain = chain * (1 - loss)

print("Fuel heat per delivered kWh:", round(1 / chain, 2), "kWh")
```
>
> It prints `3.51 kWh`.
>
> Raising the plant from 33.3% to 34.3% gives 3.41 kWh, saving about 0.10 kWh. Cutting distribution loss gives 3.48 kWh, saving about 0.04 kWh.
>
> **Why:** one point is a much bigger proportional gain on a stage keeping 33% than on one keeping 88%.

> [!question] Problem 2: a storage claim  
> A vendor says: "Our battery stores night-time power for the evening. Electricity is stored just like fuel in a tank, so it costs no extra fuel."
>
> The battery returns 85 kWh for every 100 kWh put in. It is charged from the 36% plant and sits between transmission (98% kept) and distribution (95% kept).
>
> 1. Find the fuel heat per delivered kWh through the battery.
> 2. If the alternative is running a 28% gas turbine in the evening, using the same lines and no battery, which path burns less fuel heat?

> [!check]- Answer & Why  
> **1.** The battery is another stage: $0.36 \times 0.98 \times 0.85 \times 0.95 = 0.285$, so fuel is $1/0.285 = 3.51$ kWh. Without the battery it was 2.98 kWh. The "no extra fuel" claim is false. A sealed fuel tank hands back the fuel you put in, but this battery hands back only 85%.
>
> **2.** The turbine path needs $1/(0.28 \times 0.98 \times 0.95) = 3.84$ kWh. The battery path burns about 0.33 kWh **less**.
>
> **Why both are true:** the battery loses energy, yet it can still save fuel by replacing a less efficient plant. Compare whole chains, not the number of stages. This compares fuel heat only, not money or emissions.
>
> If the battery were instead charged with solar output that would otherwise be curtailed, charging would burn no extra fuel. The 15% storage loss would still occur.

### Retention Anchors

**Decision triggers**

- "Per kWh delivered" means trace the chain back to the fuel.
- "Saves 1%" means ask: one percentage point or 1% relative, and at which stage?
- "Stored" means add a storage stage.

**Invariants**

- End-to-end efficiency = product of the fractions kept.
- Fuel heat per delivered kWh = 1 ÷ end-to-end efficiency to the meter.
- Every comparison needs the same starting and ending points.

**Error traps**

- Adding loss percentages.
- Treating electric kWh and fuel-heat kWh as interchangeable.
- Stopping at the plant when the question is about the meter.
- Averaging efficiencies instead of fuel per kWh.
