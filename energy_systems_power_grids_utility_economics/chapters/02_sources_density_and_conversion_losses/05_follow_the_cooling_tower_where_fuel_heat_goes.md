## Follow the Cooling Tower: Where Fuel Heat Goes

### Advance Organizer

The last unit showed how something (falling water, wind, burning fuel) gets turned into electricity. This unit follows the fuel route and asks **where the rest of the energy goes**.

Start with a simplified, invented page from a utility's rate case. The utility is asking the commission to let customers pay for a coal plant.

| Item in the filing | Value at full output |
| --- | --- |
| Heat released by burning coal | 2,500 MW of heat |
| Electricity leaving the generator | about 970 MW |
| Also listed as equipment to be paid for | cooling tower and cooling-water system |

Coal goes in at a rate of 2,500 MW, but less than 1,000 MW comes out as electricity. The utility also wants money for equipment whose whole job is to throw heat away. This unit explains why.

> [!question] Entry Prediction  
> A well-run coal plant with a steam turbine receives 100 units of fuel heat. About how many leave as electricity: **90, 70 or 40**? Where do you think most of the rest goes: wires, friction, the chimney or the cooling system?

> [!check]- Answer & Why  
> About **40** (typically somewhere from a third to a bit under half). Most of the rest leaves through the **cooling system**. Friction and electrical losses in the machines are small. The large loss comes from how a steam loop has to work, which you will trace below.

### Intuition to Formalism (Concreteness Fading)

#### Two words first: heat and temperature

**Temperature** says how hot something is. **Heat** is energy that moves from a hotter thing to a colder one because their temperatures differ. It is measured in joules or watt-hours, like other energy.

A full warm bathtub can give off more heat than a cup of boiling water, even though the cup has the higher temperature.

Power engineers often measure temperature in **kelvin (K)**. The steps are the same size as Celsius degrees, but zero kelvin is the coldest temperature possible.

$$
T_{\text{kelvin}} = T_{\text{Celsius}} + 273
$$

(The exact offset is 273.15.) Steam at 540 °C is about 813 K. A condenser at 40 °C is about 313 K. The next unit needs kelvin for its arithmetic.

#### Concrete: walk one kilogram of water around the plant

1. **Boiler.** Burning coal heats water into very hot, high-pressure steam. Some heat escapes up the chimney with the combustion gases.
2. **Turbine.** The steam pushes through rows of blades and spins a shaft. As it pushes, its pressure and temperature fall. The turning shaft delivers **work**: energy passed on by a force that moves something.
3. **Generator.** The shaft spins the generator, which produces electricity.
4. **Condenser.** The spent steam meets tubes carrying cold water. It gives up heat and turns back into liquid. The two waters do not mix.
5. **Feed pump.** A pump pushes the liquid back into the high-pressure boiler, and the loop repeats.
6. **Cooling tower.** The water that ran through the condenser's tubes is now warmer. In a tower like this one, air cools it, partly by evaporating some of it.

<!-- tapestry-visual:start id=ch02.it05.v1 -->
![Cutaway coal power plant. Fuel heat enters the boiler, a little escapes up the chimney, the turbine and generator send out electricity, and the largest outgoing stream passes through the condenser to the cooling tower and into the air.](Attachments/ch02_it05_v1.jpg)
*More heat leaves through the condenser and cooling tower than leaves as electricity. Arrow widths are illustrative.*
<!-- tapestry-visual:end id=ch02.it05.v1 -->

#### Representational: the loop as nodes and links

```mermaid
flowchart LR
    F[Burning fuel] -->|heat| B[Boiler]
    B -->|hot gases| K[Chimney]
    B -->|high-pressure steam| T[Turbine]
    T -->|shaft work| G[Generator]
    G --> E[Electricity]
    T -->|low-pressure steam| C[Condenser]
    C -->|liquid water| P[Feed pump]
    P -->|high-pressure water| B
    C -->|rejected heat| S[Cooling tower, river or sea]
```

#### Worked example: balance the filing's 2,500 MW

Assume these shares for the illustration, and ignore the electricity the plant uses to run itself:

- The boiler passes 0.90 of fuel heat into the steam.
- The turbine turns 0.44 of the steam's heat into shaft work.
- The generator turns 0.98 of shaft work into electricity.

| Step | Calculation | Result | Why this step |
| --- | --- | --- | --- |
| Heat into steam | 2,500 × 0.90 | 2,250 MW | Only this heat reaches the turbine loop |
| Chimney and boiler loss | 2,500 − 2,250 | 250 MW | What the steam missed left here |
| Shaft work | 2,250 × 0.44 | 990 MW | The turbine's share |
| Heat out at condenser | 2,250 − 990 | 1,260 MW | Steam heat that did not become work must leave |
| Electricity | 990 × 0.98 | 970.2 MW | The generator's share |
| Generator loss | 990 − 970.2 | 19.8 MW | Friction and electrical heating |

Check that everything is accounted for:

$$
970.2 + 19.8 + 250 + 1{,}260 = 2{,}500 \text{ MW}
$$

The share of fuel heat that becomes electricity is the chain of fractions:

$$
0.90 \times 0.44 \times 0.98 \approx 0.388 = 38.8\%
$$

The condenser alone carries off 1,260 ÷ 2,500, or about **50%**.

#### Faded example: your turn

> [!question] Balance a second plant  
> A plant burns fuel at 1,000 MW of heat. Boiler share 0.88, turbine share 0.40, generator share 0.98. Find (a) the electricity, (b) the heat leaving at the condenser, and (c) the share of fuel heat that becomes electricity.

> [!check]- Answer & Why  
> Heat into steam: 1,000 × 0.88 = 880 MW. Shaft work: 880 × 0.40 = 352 MW.
>
> (a) Electricity: 352 × 0.98 ≈ **345 MW**.  
> (b) Condenser: 880 − 352 = **528 MW**. Subtract the shaft work from the *steam's* heat, not from the fuel heat, because the chimney loss never reached the turbine.  
> (c) 345 ÷ 1,000 = **34.5%**.

#### Abstract: the rule that survives any plant

A **heat engine** is a device that takes in heat from something hot, turns part of it into work, and passes the remainder to something colder. The part passed on is the **rejected heat**.

$$
\text{heat in} = \text{work out} + \text{rejected heat}
$$

This balance treats the engine by itself, with any stray leaks counted among the rejected heat. For the turbine loop above: 2,250 = 990 + 1,260.

### First-Principles Mechanism & Misconceptions

#### Why not skip the condenser?

Suppose you send the spent steam straight back to the boiler. The boiler is at high pressure and the spent steam is at low pressure, so you must squeeze it back up. That is like running the turbine backwards, and it would cost at least as much work as the turbine just delivered. Nothing would be left to sell.

Condensing changes the job. At typical condenser conditions, liquid water takes up roughly twenty thousand times less room than the same mass of steam. Pushing that small volume back into the boiler takes only a sliver of the turbine's work.

The price is that condensing releases a great deal of heat, and that heat only flows out into something **colder** than the steam. So the plant needs a cold side: air, a river or the sea.

This argument explains the steam loop. The broader rule, that a heat engine working in a repeating loop must reject some heat, is a firmly established law of physics. The next unit works out how the two temperatures limit the share.

#### Misconception 1: "Waste heat is just sloppy engineering"

> [!question] Predict  
> In the 2,500 MW plant, make the boiler and generator perfect (both shares 1.00) and leave the turbine at 0.44. What share becomes electricity, and what share still goes to the condenser?

> [!check]- Answer & Why  
> **Refute:** 1.00 × 0.44 × 1.00 = **44%** becomes electricity, and **56%** still goes to the condenser. Removing those two losses raises output only from 38.8% to 44%.
>
> **Repair:** Better turbine blades, hotter steam and a colder condenser can raise the turbine's share, so engineering matters. It cannot bring rejected heat to zero, because the loop still needs a cold side.

#### Misconception 2: "The white cloud from the tower is smoke"

> [!question] Predict  
> The same plant runs at the same output on a cool, humid morning and on a hot, dry afternoon. Would you expect the white plume to look the same?

> [!check]- Answer & Why  
> **Refute:** No. It is usually much bigger on the cool, humid morning, although the fuel being burned is unchanged.
>
> **Repair:** The plume is mostly **tiny droplets of liquid water**. Warm, wet air leaves the tower, cools, and some of its water vapor condenses, much like your breath on a cold day. Combustion gases leave through a separate **chimney**, and they can carry pollutants even when they are hard to see.

#### Boundary conditions

- **Rejected heat can be useful.** Some plants send it to warm buildings or supply factories. It still did not become work at the turbine, and supplying it hotter usually costs some electricity.
- **No tower does not mean no rejected heat.** A coastal plant can pass it straight into seawater.
- **The cold side can limit the grid's supply.** In hot summers, including 2022, France cut output at some riverside nuclear reactors to stay within river temperature limits. Warmer cooling water also tends to reduce a turbine's output.

### Contrasting Cases

| Case | Heat engine? | Where rejected heat goes | What to notice |
| --- | --- | --- | --- |
| Coal plant with wet tower | Yes | Mostly condenser to tower to air; some up the chimney | Plume and chimney are different streams |
| Nuclear plant on a river | Yes | Condenser to river, or to a tower | No burning, but the same steam loop |
| Simple gas turbine | Yes | Hot exhaust gas | No condenser, yet heat is still rejected |
| **Non-example:** hydroelectric dam | No | Not applicable | Falling water turns the turbine with no heat step; it still has some losses |
| **Non-example:** household gas water heater | No | Not applicable | It delivers heat and produces no work |

The test is simple: **is heat being turned into work?** A cooling tower is one clue, but the test works without it.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words: why does a steam plant turn its spent steam back into liquid, and what does that cost?

> [!check]- Answer & Why  
> Pumping liquid back to boiler pressure takes very little work, while squeezing steam back would use up the turbine's output. The cost is that condensing releases a large amount of heat, which must be passed to something colder.

> [!question] 2. Discrimination  
> A neighbor points at a nuclear plant's tower and says, "Look at all that smoke from burning the fuel." Name two errors.

> [!check]- Answer & Why  
> First, the plume is mostly water droplets formed from the tower's warm, wet air. Second, a nuclear reactor does not burn its fuel; it releases heat by splitting atoms. That heat still drives a steam loop that must reject heat.

> [!question] 3. Novel transfer  
> A proposal describes a desert plant where mirrors concentrate sunlight to make steam for a turbine. It says: "No fuel is burned, so there is no waste heat and no cooling system is needed." Evaluate the claim.

> [!check]- Answer & Why  
> "No fuel is burned" is true, but the rest does not follow. Heat is being turned into work, so this is a heat engine and needs a cold side. The plant could use **air cooling** to save water, but it would still reject heat. On hot afternoons the warmer condenser would tend to reduce output. Ask the developer for the cooling design and the expected hot-day output.

> [!question] 4. Spiral link: loss chains and weighted averages  
> One utility runs both plants from this unit at full output: 2,500 MW of fuel heat at 38.8%, and 1,000 MW at 34.5%. What share of its total fuel heat becomes electricity? Why is it not the simple average?

> [!check]- Answer & Why  
> Electricity: 970.2 + 345.0 = 1,315.2 MW. Fuel heat: 3,500 MW. The share is 1,315.2 ÷ 3,500 ≈ **37.6%**.
>
> The simple average is about 36.7%. It is wrong here because it gives both plants equal say, while the first burns 2.5 times as much fuel. Weight each share by its fuel heat.

### Retention Anchors

**Primitives**

- Temperature is how hot; heat is energy moving from hotter to colder.
- Kelvin ≈ Celsius + 273.
- Heat engine: heat in = work out + rejected heat.

**Causal edges**

- Hot, high-pressure steam → turbine → shaft work → electricity.
- Need to pump the water back cheaply → condense the steam → reject heat to something colder.
- Warmer cold side → tends to lower output.

**Refuted misconceptions**

- Better engineering can shrink rejected heat but cannot remove it from a heat engine.
- A cooling tower's white plume is mostly water droplets, not smoke.

**Next:** How much of the heat could the best possible engine turn into work, given its hot and cold temperatures?
