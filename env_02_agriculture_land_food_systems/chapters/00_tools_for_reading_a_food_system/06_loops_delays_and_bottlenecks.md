## Loops, delays and bottlenecks

### Advance Organizer

**Refresher:** a field works like a bank account, where a **stock** is what is held (water or nutrients in the soil), **flows** move it in or out, and change = in − out.

That account says *how much* changes. This unit adds three questions about *how the system behaves*:

| Question | Tool | Food-system use |
| --- | --- | --- |
| Which single step or supply is holding output back? | Bottleneck | Will more water or fertilizer raise the harvest? |
| Does an effect come back and change its own cause? | Feedback loop | Will a soil problem worsen itself or correct itself? |
| How long before an action shows results? | Delay | Why can a shortage be followed by a glut (far more than buyers want)? |

Next comes *Who can reach what: supply networks*.

> [!question] Entry Prediction  
> A one-hectare field has enough **water** to grow 5 tonnes of grain, but only enough **nitrogen** (a nutrient plants need to build protein, often supplied by fertilizer) to grow 3 tonnes. A new pump adds enough water for 2 more tonnes.
>
> What is the most the field can now harvest: 3, 5 or 7 tonnes? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **3 tonnes.** Grain needs water *and* nitrogen, and extra water cannot stand in for missing nitrogen. The field had spare water already, so the pump only adds to the spare.
>
> If you chose 5 or 7, you treated the supplies as if they add together or replace each other.

---

### Intuition to Formalism

#### 1. Bottleneck: the shortest supply sets the limit

**Concrete.** Use these illustrative numbers, chosen for easy arithmetic (real needs differ by crop and conditions):

- Each tonne of grain needs 100 mm of water over the hectare.
- Each tonne of grain needs 20 kg of nitrogen taken up by the crop.
- The crop can get 500 mm of water and 60 kg of nitrogen.

**Worked example**

| Step | Working | Why this step |
| --- | --- | --- |
| 1. What does water allow? | $500 \text{ mm} \div 100 \text{ mm per tonne} = 5$ tonnes | mm and kg cannot be compared directly, so turn each into tonnes of grain |
| 2. What does nitrogen allow? | $60 \text{ kg} \div 20 \text{ kg per tonne} = 3$ tonnes | Same conversion; the units cancel to tonnes |
| 3. Take the smallest | 3 tonnes | Growth stops when the first necessary supply runs out |
| 4. Add 200 mm of water | Water allows 7, nitrogen allows 3, harvest **3** | The change missed the limiting supply |
| 5. Instead, add 60 kg of nitrogen | Nitrogen allows 6, water allows 5, harvest **5** | The limit has **moved** from nitrogen to water |
| 6. Balance the nitrogen | $120 - (5 \times 20) = 20$ kg unused | It stays in the soil stock or leaves in water or air |

In step 5 the nitrogen supply rose by 100%, but the harvest rose only from 3 to 5 tonnes, about 67%.

**Abstract rule.** A **bottleneck** is the one step or supply that currently limits the output of the whole.

$$
\text{output} = \text{smallest of the amounts that each necessary step or supply allows}
$$

> [!question] Faded Example: water on its way to a field  
> Water passes through three steps in a row. Each figure is that step's **capacity**, the most it can handle in a given time.
>
> pump 80 litres per second → canal 50 litres per second → field inlet 70 litres per second
>
> 1. All three are already in the same unit.
> 2. Water reaching the field = ______
> 3. Pump upgraded to 120: water reaching the field = ______
> 4. Instead, canal widened to 90: water reaching the field = ______, and the new bottleneck is ______

> [!check]- Answer & Why  
> 2. **50 litres per second.** The canal has the smallest capacity.  
> 3. **Still 50.** A stronger pump cannot push more than the canal carries.  
> 4. **70 litres per second; the field inlet.** Widening the canal helps only until the next smallest step takes over, so the gain is 20, not 40.

#### 2. Feedback loop: effects that come back around

**Concrete.** **Soil organic matter** is decayed plant and animal material in soil. It helps soil hold water and supply nutrients. A bigger crop can leave more stalks and roots behind, which builds organic matter, which supports a bigger crop.

Now a second case. Onions become expensive, so growers plant more. Months later more onions arrive, and they become cheaper.

**Representational.**

```mermaid
flowchart TB
    subgraph R["Reinforcing: soil"]
        A["Crop size"] -->|same way| B["Leftovers returned to soil"]
        B -->|same way| C["Soil organic matter"]
        C -->|same way| D["Water and nutrients held"]
        D -->|same way| A
    end
    subgraph Bal["Balancing: onions"]
        E["How expensive onions are"] -->|same way| F["Amount planted"]
        F -.->|"same way, DELAY of months"| G["Onions arriving"]
        G -->|opposite way| E
    end
```

"Same way" means that if the first goes up, the second goes up, and if the first goes down, so does the second. "Opposite way" means that one going up pushes the other down.

**Abstract rule.** A **feedback loop** is a circle of cause and effect that returns to where it started. To classify one, nudge any item upward and follow the arrows all the way round.

| Nudge comes back as | Type | Behaviour | Count of "opposite" arrows |
| --- | --- | --- | --- |
| A further push up | **Reinforcing** | Growth or decline feeds itself | 0, 2, 4, … |
| A push back down | **Balancing** | Change is resisted | 1, 3, 5, … |

"Reinforcing" does not mean "good". The soil loop also runs downward: a smaller crop leaves less behind, organic matter falls, and the next crop can be smaller still.

#### 3. Delay: acting before the last action has arrived

**Concrete.** A **delay** is the time between an action and its effect. Buyers want 100 tonnes of onions a month. A storm cuts arrivals to 80. Each month that growers see a shortage, they raise monthly planting by enough for 10 more tonnes. Each raise arrives **3 months later** and then continues every month.

**Worked example**

| Month | Arrives | What growers see | Action | Raises still growing in the field |
| --- | --- | --- | --- | --- |
| 1 | 80 | 20 short | Raise +10 | 10 |
| 2 | 80 | 20 short | Raise +10 | 20 |
| 3 | 80 | 20 short | Raise +10 | 30 |
| 4 | 90 | 10 short | Raise +10 | 30 |
| 5 | 100 | Enough | Stop | 20 |
| 6 | 110 | 10 too many | Too late to stop arrivals | 10 |
| 7 | 120 | 20 too many | Too late | 0 |

Why it happens:

1. By month 2, raises worth 20 tonnes were already planted. That was the whole gap.
2. Nothing new had arrived yet, so the market still looked exactly as short.
3. Growers responded to what they could **see**, not to what was **already on the way**.
4. They added 40 tonnes to fill a 20-tonne gap. This excess is **overshoot**.

**Abstract rule.**

$$
\text{new correction needed} = \text{gap} - \text{correction already on the way}
$$

In month 3 this gives $20 - 20 = 0$. Growers should have planted no further raise.

The glut can then make onions cheap, growers cut back, and the cut also arrives late. The market can swing repeatedly. Economists describe one such pattern in pig farming as the "hog cycle". Real swings also involve other things changing at the same time, such as weather and disease.

> [!question] Faded Example: a shorter delay  
> Buyers want 100 tonnes. Arrivals drop to 70. Growers raise by +10 each month they see a shortage, and raises arrive **2 months** later.
>
| Month | Arrives | Action |
| --- | --- | --- |
| 1 | 70 | Raise |
| 2 | 70 | Raise |
| 3 | 80 | Raise |
| 4 | ? | ? |
| 5 | ? | ? |
| 6 | ? | (observe) |
>
> Fill the gaps. How many raises were needed, and how many were made?

> [!check]- Answer & Why
>
| Month | Arrives | Action |
| --- | --- | --- |
| 4 | 90 | Raise |
| 5 | 100 | Stop |
| 6 | 110 | (observe) |
>
> Three raises were needed and **four** were made. Overshoot still occurs, but it is 10 tonnes. With a 3-month delay, the same 30-tonne gap would lead to five raises and a 20-tonne overshoot. Under the same behaviour, a longer delay leaves more time to pile up unnecessary action.

---

### First-Principles Mechanism & Misconceptions

#### Why a bottleneck limits everything

In a chain of steps in a row, each tonne must pass through every step. Mass balance then shows what happens around the narrowest one:

- **Before it**, material arrives faster than it leaves, so a stock builds up.
- **After it**, steps receive less than they could handle, so they sit partly idle.

A growing pile followed by idle equipment is a strong clue to where the bottleneck is.

#### Misconception: "Improving any step of a chain improves the output"

> [!question] Predict  
> Rice goes from harvest crews (50 tonnes of grain a day) to dryers (30) to a mill (40), which removes the husks. Ignore the weight lost in drying and milling. The owner replaces the mill with one that handles 60.
>
> How much more rice comes out each day?

> [!check]- Refute & Repair  
> **Refute: none.** Output was 30 tonnes a day and remains 30, because the dryers still pass only 30. The new mill is idle for half of its capacity.
>
> **Repair:** to raise output, find the bottleneck and raise *that*. Dryers upgraded to 60 would lift output to 40 under the old mill, or 50 under the new one, where the harvest crews become the limit.
>
> Meanwhile wet grain piles up at $50 - 30 = 20$ tonnes per day of harvesting, and wet grain left waiting can heat and go mouldy.

The picture below shows the same chain as a pipe. Pipe width stands for capacity, and the crowd of grain stands for the growing stock.

<!-- tapestry-visual:start id=ch00.it06.v1 -->
![Pipe with wide, narrow and medium sections; rice grains crowd before the narrow section and flow thinly after it.](Attachments/ch00_it06_v1.jpg)
*The narrowest section sets the flow: widening the mill alone changes nothing.*
<!-- tapestry-visual:end id=ch00.it06.v1 -->

**Where the picture breaks:** grain in a real chain can spoil while waiting, machines can break down, and capacities change with weather and staffing.

#### Boundary conditions

| Rule | Where it needs care |
| --- | --- |
| Smallest capacity sets output | Applies to steps **in a row**. Two dryers side by side add their capacities. |
| Improving other steps does not raise output | Refers to capacity. Reducing **spoilage or leaks** after the bottleneck does raise output. Other upgrades may still save fuel or labour. |
| Scarcest supply sets the harvest | A first approximation. In real fields water and nitrogen can interact, and both may limit growth together. |
| Delay causes overshoot | Needs repeated correction that ignores what is on the way. One correctly sized action followed by waiting does not overshoot. |

#### Why delays matter for soil and water

Slow stocks hide results. Building soil organic matter usually takes years. Nitrogen washed below the roots can take years or even decades to appear in some wells and rivers. "No change after one season" is therefore weak evidence that an action had no effect.

---

### Contrasting Cases

#### Same extra input, different bottleneck

|  | Field A | Field B |
| --- | --- | --- |
| Water allows | 5 tonnes | 3 tonnes |
| Nitrogen allows | 3 tonnes | 5 tonnes |
| Add water for 2 more tonnes | Harvest stays 3 | Harvest rises 3 → 5 |
| Remove nitrogen for 1 tonne | Harvest falls 3 → 2 | Harvest stays 3 |

"Use more" and "use less" have no automatic result. It depends on which supply is limiting. The table shows harvest only, not every environmental effect.

#### Loops and a non-loop

| Case | Loop? | Delay | Likely behaviour |
| --- | --- | --- | --- |
| Farmer watches the field's water level and works a nearby gate | Balancing | Short | Settles near the target |
| Same farmer and gate, but water takes hours to travel down a long canal | Balancing | Long | Overfills if the gate stays open until the level looks right |
| Crop leftovers building soil organic matter | Reinforcing | Years | Slow start, then gains that support further gains, up to other limits |
| **Non-example:** heavy rain → river rises → field floods | No | Present | A one-way chain, because the flooded field does not change the rain in this account |

The last row shows that a delay or a long chain does not make a loop. The effect must return to influence its own cause.

---

### Exit Check

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Explain, without using an example, why a balancing loop with a delay can overshoot.

> [!check]- Answer & Why  
> The actor corrects a visible gap, but the correction takes time to arrive. During the wait the gap still looks open, so the actor adds more. The earlier corrections then arrive together and carry the result past the target. The essential cause is **ignoring what is already on the way**.

> [!question] 2. Discrimination  
> Label each as reinforcing, balancing, or no loop.
>
> a. More pests → more eggs laid → more pests  
> b. Drier soil → more irrigation (adding water to the field) → wetter soil → less irrigation  
> c. Hotter day → ice delivered to a fish stall melts faster

> [!check]- Answer & Why  
> a. **Reinforcing:** an increase returns as a further increase.  
> b. **Balancing:** the response pushes against the dryness that started it.  
> c. **No loop:** as described, melting ice does not change the day's temperature.

> [!question] 3. Transfer: a free-fertilizer programme  
> A government promises that free fertilizer will raise a district's harvest. This season the water there allows 2 tonnes per hectare and existing nitrogen allows 3. Evaluate the claim. What happens to the added nitrogen? What would change your verdict?

> [!check]- Answer & Why  
> Water is the bottleneck, so the harvest stays near **2 tonnes** however much nitrogen is added. Unused nitrogen adds to the soil stock or leaves in water or air.
>
> The verdict changes if irrigation or rainfall raises what water allows above 3 tonnes. Nitrogen then becomes limiting, and extra fertilizer can raise the harvest. The claim cannot be judged without knowing the bottleneck.

> [!question] 4. Transfer: eggs  
> A town is short 20 trays of eggs a day. Young hens already bought, but not yet laying, will add 15 trays a day. A supplier urges buying enough for 20 more. What would you advise?

> [!check]- Answer & Why  
> Buy enough for only **5** more trays: $20 - 15 = 5$. Buying for 20 would give 35 extra trays against a gap of 20, assuming nothing else changes. Young hens take months to lay, so this error would show up late.

> [!question] 5. Connect back to stocks and flows  
> Soil holds 40 kg of nitrogen. In one season fertilizer adds 90 kg, the harvest removes 80 kg, and 30 kg is lost to water and air. Find the ending stock. Then suppose a water bottleneck cuts harvest removal to 50 kg, with the other flows unchanged.

> [!check]- Answer & Why  
> First case: $40 + 90 - 80 - 30 = 20$ kg.  
> Second case: $40 + 90 - 50 - 30 = 50$ kg.
>
> The water bottleneck leaves 30 kg more behind. In a real field, some of that extra could also be lost, so holding losses fixed is a simplifying assumption.

---

### Retention Anchors

**Primitives**

- **Bottleneck:** the step or supply that currently limits the whole.
- **Feedback loop:** cause and effect that returns to its start. Reinforcing amplifies; balancing resists.
- **Delay:** the time between action and effect.

**Causal edges**

- Relieve the bottleneck → output rises until the next limit takes over.
- Steps in a row, faster supply than the bottleneck can take → stock piles up before it.
- Balancing loop + delay + ignoring what is on the way → overshoot and possible swings.
- Supply unused because something else is limiting → remains in a stock or flows elsewhere.

**Refuted**

- ✗ "Improving any step improves output." Raising capacity off the bottleneck does not.
- ✗ "Nothing has happened yet, so do more." The earlier action may still be on the way.

**Three questions for any food claim:** What is limiting? What comes back around? How long until it shows?
