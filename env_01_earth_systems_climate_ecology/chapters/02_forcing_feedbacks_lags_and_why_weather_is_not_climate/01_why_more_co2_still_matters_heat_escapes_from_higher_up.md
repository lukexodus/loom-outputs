## Why More CO2 Still Matters: Heat Escapes From Higher Up

### Advance Organizer

In *The Greenhouse Ledger* (ch01.it05), you saw that infrared-absorbing gases soak up outgoing heat radiation and re-emit it both up and down. In *Reading Change* (ch00.it07), you read a slope as how much one quantity changes per unit of another; here it is how much temperature changes per kilometre of height.

This unit answers a challenge you will meet in reports and arguments: *"CO2 already absorbs all it can, so adding more does nothing."* To test it, you need three ideas:

1. **Air cools with altitude** (altitude means height above sea level).
2. **Effective emission height:** the typical height from which heat finally gets out to space.
3. **Reduced heat escape:** what happens when that height moves up.

> [!question] Entry Prediction  
> At some of the infrared "colours" that CO2 absorbs, the glow from the ground is soaked up within a very short distance. ("Colour" here means a particular kind of infrared, invisible to your eyes.) If we add still more CO2, what happens *at first* to the energy leaving Earth for space?
>
> - **A.** Nothing, because the absorbing is already complete.
> - **B.** More leaves, because there are more molecules to emit it.
> - **C.** Less leaves.
>
> Pick one and write down your reason.

> [!check]- Answer & Why  
> **C.** What reaches space depends on where the *last* emission happens, not on where the *first* absorption happens. More CO2 moves that last step higher, where the air is colder and glows less. If you chose A, you were tracking the bottom of the atmosphere. This unit moves your attention to the top.

### Intuition to Formalism

#### Concrete: looking down into fog

Picture a satellite looking down at Earth with infrared eyes. It is like looking down into fog: you see only as deep as the fog allows. Make the fog thicker, and the deepest layer you can see is higher up.

CO2 acts like that fog for some infrared colours. The glow the satellite receives at those colours comes from a layer high above the ground. Add CO2, and the satellite "sees" a layer that is higher still.

The analogy breaks in two places. Fog mainly scatters light, while CO2 **absorbs** infrared and **emits** its own. CO2's "thickness" also differs greatly from one colour to another.

In the picture below, compare the **warm ground** with the **cold air aloft**, then compare the two **escape levels**.

<!-- tapestry-visual:start id=ch02.it01.v1 -->
![Two columns of air, warm at the bottom and cold at the top. The column with more CO2 has its heat-escape level higher, in colder air, with a thinner arrow of heat going to space than the column with less CO2.](Attachments/ch02_it01_v1.webp)
*More CO2 lifts the escape level into colder air, so less heat leaves. Height change is exaggerated.*
<!-- tapestry-visual:end id=ch02.it01.v1 -->

#### Representational: a model Earth's balance sheet

In the lower atmosphere, temperature falls by about **6.5 °C for every kilometre** you climb, on average. Start with a simplified Earth:

| Altitude | Temperature | What is there |
| --- | --- | --- |
| 5 km | −18 °C | Effective emission height |
| 3 km | −5 °C | Air |
| 1 km | 8 °C | Air |
| 0 km | 14.5 °C | Ground |

You already know that warmer things glow harder. Here are the values near our temperatures, for an ideal glowing surface:

| Temperature of emitting level | Infrared sent out |
| --- | --- |
| −20 °C | 233 W/m² |
| −19 °C | 237 W/m² |
| −18 °C | 240 W/m² |
| −17 °C | 244 W/m² |

The balance sheet is drawn at the **space boundary**: absorbed sunlight comes in, infrared goes out.

#### Worked Example: lift the escape level by 0.3 km

This lift is exaggerated so the arithmetic is easy to see.

**Step 1: Check the starting balance.** In is 240 W/m², out is 240 W/m², so the imbalance is zero. *Why:* you need a balanced starting point to know what the change caused.

**Step 2: Add CO2 and move the escape level from 5.0 km to 5.3 km.** Leave all temperatures alone for now. *Why:* this separates the effect of the gas from the warming that follows.

**Step 3: Find the temperature at the new level.**

$$
0.3\ \text{km} \times 6.5\ \tfrac{°\text{C}}{\text{km}} \approx 2\ °\text{C colder}
$$

The new level is at about −20 °C. *Why:* the emitting air is now higher, and higher air is colder.

**Step 4: Read the new outflow.** At −20 °C, out is 233 W/m². *Why:* colder things glow less.

**Step 5: Close the ledger.**

| Moment | In | Out | In − out |
| --- | --- | --- | --- |
| Before | 240 | 240 | 0 |
| Just after adding CO2 | 240 | 233 | **+7** |
| After the column warms | 240 | 240 | 0 |

A surplus of 7 W/m² means 7 extra joules stay behind each second on every square metre. Change in stock = in − out, so stored energy rises.

**Step 6: Warm until the ledger closes.** The level at 5.3 km must climb back from about −20 °C to −18 °C. If the cooling rate per kilometre stays the same, every height warms by that same 2 °C, and the ground goes from 14.5 °C to about **16.5 °C**. *Why:* air in the lower atmosphere is mixed up and down, so the column tends to warm together.

> [!question] Faded Example  
> Same starting Earth. Added CO2 lifts the escape level by only **0.15 km**. Find:
>
> 1. The temperature at the new level, just after the lift.
> 2. The new outflow and the imbalance.
> 3. The ground temperature once balance returns.

> [!check]- Answer & Why
>
> 1. $0.15 \times 6.5 \approx 1$ °C colder, so about **−19 °C**. Height converts to temperature through the cooling rate.
> 2. Out is **237 W/m²**, so in − out is **+3 W/m²**. The colder level glows less while sunlight is unchanged.
> 3. About **15.5 °C**. The new level must return to −18 °C, so the whole column warms by about 1 °C.

#### Abstract: the invariant rule

> **If air gets colder with height, then lifting the escape level reduces the heat leaving. Energy builds up until the air at the new level is warm enough to send out as much as comes in.**

With a steady cooling rate:

$$
\text{warming} \approx \text{cooling per km} \times \text{rise in emission height (km)}
$$

### First-Principles Mechanism & Misconceptions

**Why is air colder higher up?** Sunlight mostly heats the ground, and the ground warms the air from below. Air pressure (the push from the weight of air above) is lower higher up. So rising air spreads out, and as it spreads out it cools.

**Why does more CO2 raise the escape level?** Infrared emitted low down is likely to be absorbed again before it gets out. It escapes easily only where there is little absorbing gas left overhead. With more CO2, you must go higher to reach that point.

```mermaid
flowchart TD
    A["More CO2 in the air"] --> B["Infrared escapes only from higher up"]
    B --> C{"Is the air colder up there?"}
    C -->|"Yes"| D["Escaping layer glows less"]
    D --> E["In exceeds out, so energy builds up"]
    E --> F["The column warms"]
    F --> G["Out rises until it matches in"]
    C -->|"No difference"| H["Outflow unchanged"]
```

#### Boundary conditions

- **The single height is a stand-in.** Real infrared leaves from many heights, including straight from the ground at some colours and from cloud tops. The *effective* emission height is the one level that would give the same total outflow.
- **Only CO2 was changed.** Sunlight, albedo, the other gases and the cooling rate were held fixed. The real Earth adjusts some of these as it warms, so this rule alone does not give the final real-world warming.
- **Real lifts are modest.** Doubling CO2, with everything else held fixed, raises the effective level by roughly 150 m.
- **The rule says where things end up, not how fast.**

#### Misconception: "CO2 is saturated, so more changes nothing"

**Predict.** A tube of CO2 absorbs nearly all the infrared at a certain colour. You double the CO2 in the tube. Almost no extra light is blocked. Does this show that adding CO2 to the atmosphere does nothing?

**Refute.** No. The observation about the tube can be correct, but the atmosphere is not one tube with a detector at the far end. It is a stack of layers, and each absorbs *and re-emits*. Energy absorbed low down can be passed upward. What counts is the temperature of the layer that finally sends it to space. Satellite measurements taken decades apart show less infrared leaving at some of CO2's colours, as this mechanism predicts.

**Repair.** Replace "Is the infrared already absorbed near the ground?" with **"From what height does it escape, and how cold is it there?"**

The claim does contain some truth. At the most strongly absorbed colours, escape already happens very high, where this cooling-with-height pattern no longer holds. Much of the added effect comes from the weaker colours on either side. So each extra amount of CO2 does somewhat less than the one before. **Less is not zero.**

### Contrasting Cases

In all three model cases, CO2 is added and the escape level rises by the same amount. Only the temperature pattern differs.

|  | Case 1: colder higher up | Case 2 (non-example): same temperature at all heights | Case 3: warmer higher up |
| --- | --- | --- | --- |
| New escape level is | Colder | Unchanged in temperature | Warmer |
| Outflow at first | Falls | Stays the same | Rises |
| Result | Warming | No greenhouse change | Cooling of the emitting level |

Case 2 shows that absorbing gas alone is not enough: **the temperature difference with height does the work.**

Case 3 reverses the direction. Higher up, in the layer called the stratosphere, temperature does rise with height, and that layer has been observed to cool as CO2 increases. The full explanation there involves more than this simple picture.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> In four links or fewer, explain how adding CO2 leads to a warmer ground.

> [!check]- Answer & Why  
> More CO2 → heat escapes from higher up → that air is colder, so less leaves than arrives → energy builds up and the column, ground included, warms until balance returns.
>
> The key link is "colder, so glows less." Without it, a higher escape level would have no effect on the ledger.

> [!question] 2. Discrimination  
> Added gas lifts the escape level by 0.25 km on two planets. On Planet P, air cools 8 °C per km. On Planet Q, temperature is the same at all heights. How much does each ground warm, with everything else fixed?

> [!check]- Answer & Why  
> **P: about 2 °C** ($0.25 \times 8$). **Q: 0 °C.** On Q, the higher level is just as warm and sends out just as much. The same lift has different results because the temperature patterns differ.

> [!question] 3. Novel transfer: an impact assessment  
> A report on a proposed gas-fired power plant says: *"Laboratory tests show that CO2 already absorbs essentially all infrared at its main colour. The plant's emissions therefore cannot cause any warming."* What is wrong, and what question should a reviewer ask instead?

> [!check]- Answer & Why  
> The conclusion does not follow from the test. A laboratory path measures how much gets *through*. Warming depends on how much finally gets *out to space* after repeated absorbing and emitting. The reviewer should ask how added CO2 changes the height, and so the temperature, of escape across all of CO2's colours.
>
> One plant's effect on the global ledger would be very small. "Very small" is a claim about size that needs a calculation. It is not the same as "cannot."

> [!question] 4. Spiral link  
> A student's sheet for the moment after adding CO2 reads: *In: 240 sunlight + back radiation. Out: 233. The warming will go on forever.* Find both errors, using ch01.it04 and ch01.it05.

> [!check]- Answer & Why  
> **Error 1:** Back radiation does not cross the space boundary. It moves energy between the atmosphere and the surface, *inside* the boundary. Adding it to the space ledger mixes two accounts, so the closure check fails. In is just 240.
>
> **Error 2:** Warmer things glow harder. As the column warms, outflow climbs from 233 back toward 240. The imbalance shrinks and warming settles at a new equilibrium temperature. This is the self-restoring response.

### Retention Anchors

**Primitives**

- **Air cools with altitude:** about 6.5 °C per km on average in the lower atmosphere.
- **Effective emission height:** one stand-in level for where heat escapes to space.
- **Reduced heat escape:** a higher, colder level sends out less.

**Causal edges**

- More CO2 → higher escape level
- Higher level in colder air → less outflow
- In greater than out → warming
- Warmer column → more outflow → balance restored

**Refuted misconception**

- "Saturated near the ground, so no further effect." Escape to space, not absorption near the ground, sets the ledger.

**One-line test for any claim:** *Where does the heat escape from, and how cold is it there?*

**Next:** you now know the direction of the push. The next unit, ch02.it02, puts a size on it.
