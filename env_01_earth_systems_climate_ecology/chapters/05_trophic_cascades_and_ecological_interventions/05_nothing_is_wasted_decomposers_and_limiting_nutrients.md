## Nothing Is Wasted: Decomposers and Limiting Nutrients

### Advance Organizer

**Where this fits.** The energy pyramid showed how much *energy* reaches each feeding level. This unit follows the *atoms*. It lets you judge a statement like "extra fertilizer will only make this pond richer."

**Two refreshers**

- **Energy pyramid:** only a fraction of the energy at one feeding level (often about 10%) reaches the next, and much of the rest leaves as heat.
- **Atoms don't vanish:** atoms get rearranged into new molecules, but everyday processes neither create nor destroy them.

**Words you'll need**

| Word | Plain meaning |
| --- | --- |
| Algae | Tiny plant-like living things that float in water |
| Grazers | Small animals that eat algae, such as water fleas |
| Nitrogen (N), phosphorus (P) | Two kinds of atom that every living thing needs to build its body |
| Photosynthesis | Using sunlight to build body material from CO₂ and water, releasing oxygen |
| Respiration | Breaking down food for energy, using oxygen and releasing CO₂ |
| Dissolved oxygen | Oxygen gas mixed into water, measured in mg per litre (mg/L) |

> [!question] Entry Prediction  
> A pond has plenty of nitrogen and very little phosphorus. It is a calm summer. You may tip in **one** bag:
>
> - **Bag X:** 350 g of usable nitrogen
> - **Bag Y:** 20 g of usable phosphorus
>
> Which bag grows more algae? What happens to the oxygen near the bottom? Write down both guesses.

> [!check]- Answer & Why  
> **Bag Y**, although it is far lighter. The pond already has spare nitrogen, so more of it has nothing to pair with. Phosphorus is what's holding algae back. More algae later means more dead algae, and the microbes that break them down use up oxygen near the bottom. You'll calculate both effects below.

---

### Intuition to Formalism

#### Step 1: Follow one phosphorus atom

A phosphorus atom is dissolved in pond water. An alga takes it in. A water flea eats the alga, and a small fish eats the flea. The fish dies and sinks.

The atom is still there, locked inside a dead body. Algae can't use it in that form. Something has to take the body apart.

- **Decomposers** are living things, mainly bacteria and fungi, that feed on dead matter and waste. As they feed, they release nitrogen and phosphorus back into the water in forms algae can take up. Worms and snails help by shredding material into smaller pieces.
- **Nutrient recycling** is this loop: water → living things → dead matter and waste → decomposers → water.

```mermaid
flowchart LR
    IN["Runoff from land"] --> W["N and P in water"]
    W -->|taken up| A["Algae"]
    A -->|eaten| G["Grazers"]
    G -->|eaten| F["Fish"]
    A -->|die| D["Dead matter and waste"]
    G --> D
    F --> D
    D -->|food for| M["Decomposers"]
    M -->|release N and P| W
    W --> OUT["Outflow"]
    D --> MUD["Buried in mud"]
    S["Sunlight energy"] -.-> A
    A -.-> H["Heat leaves"]
    G -.-> H
    F -.-> H
    M -.-> H
```

**Solid arrows are atoms; dotted arrows are energy.** Atoms can go round the loop again and again. Energy passes through once and leaves as heat, so the pond needs fresh sunlight all the time.

"Nothing is wasted" applies to atoms. It does not mean energy is reused, or that every atom comes back quickly. Some stay buried in mud for a very long time.

#### Step 2: Write the pond's phosphorus statement

As with the carbon statement, list what went in, what left, and what stayed. Here is one summer for a small pond:

| Phosphorus in water and living things | Grams |
| --- | --- |
| At the start | 10 |
| Came in with runoff | +3 |
| Left through the outflow | −1 |
| Buried in mud (net) | −2 |
| **At the end** | **10** |

Closure check: $10 + 3 - 1 - 2 = 10$.

Suppose algae took up 40 g of phosphorus over that summer. The pond never held more than about 10 g at a time, so an average atom was used about 4 times. That is recycling expressed as a number: a small **stock** can support a large **flow**.

#### Step 3: Which ingredient runs out first?

A sandwich needs 2 slices of bread and 1 slice of cheese. With 20 slices of bread and 3 of cheese, you can make 3 sandwiches. More bread changes nothing.

Algae have a recipe too. On average, they contain about 16 nitrogen atoms for every 1 phosphorus atom. A nitrogen atom has a mass of about 14 and a phosphorus atom about 31, so by mass:

$$
\frac{16 \times 14}{31} \approx 7 \text{ g of N for every 1 g of P}
$$

The real ratio varies between kinds of algae and conditions, so treat 7 as a working average.

The **limiting nutrient** is the one that runs out first *compared with what the recipe needs*. It caps how much can grow.

#### Worked Example 1: The algae ceiling

The pond holds 10 g of usable P and 350 g of usable N. We measure the amount of algae by the grams of P locked inside them.

1. **How much algae could the P support?** 10 g of P supports 10 g-of-P worth of algae.
2. **How much could the N support?** Each gram of algal P needs 7 g of N, so $350 \div 7 = 50$.
3. **Take the smaller number.** Every alga needs both, so growth stops when the first one is gone. The ceiling is **10**, and P is limiting.
4. **Find the leftover.** The algae use $10 \times 7 = 70$ g of N, leaving 280 g unused.

Now test the two bags:

| Scenario | P supports | N supports | Ceiling (g of algal P) | Limiting |
| --- | --- | --- | --- | --- |
| Starting pond | 10 | 50 | **10** | P |
| Add 350 g N | 10 | 100 | **10** | P |
| Add 20 g P | 30 | 50 | **30** | P |

#### The general rule

$$
\text{Algae ceiling (in g of P)} = \text{the smaller of } P \text{ and } \frac{N}{7}
$$

Adding the limiting nutrient raises the ceiling until something else runs out. Adding only the other one leaves this ceiling where it was.

---

### First-Principles Mechanism & Misconceptions

#### Why one nutrient can't cover for the other

A nitrogen atom cannot turn into a phosphorus atom. Each has its own jobs inside a cell, so a surplus of one cannot fill a shortage of the other.

#### From algae to oxygen

On calm summer days, warm water floats on top of cooler water and the two layers barely mix. Picture the pond in two parts.

<!-- tapestry-visual:start id=ch05.it05.v1 -->
![Cross-section of a layered pond. Algae make oxygen in the warm top layer and some escapes to the air. Dead algae sink into the cool bottom layer, where decomposers use oxygen, and mud releases phosphorus.](Attachments/ch05_it05_v1.webp)
*Oxygen is made at the top but used up at the bottom, where little can replace it.*
<!-- tapestry-visual:end id=ch05.it05.v1 -->

- **Top:** sunlight drives photosynthesis. Oxygen is plentiful, and much of the extra escapes into the air.
- **Bottom:** dead algae sink into dim water. Decomposers break them down using respiration, which consumes oxygen. Little new oxygen arrives.

#### Worked Example 2: The bottom-water oxygen budget

**Setup and assumptions**

- The pond holds 1,000 m³. Its bottom 200 m³ (200,000 L) is cut off from the top.
- Bottom water starts at 8 mg/L of oxygen.
- Half of the algae sink and are fully broken down there before the layers mix again.
- Breaking down algae uses about 100 g of oxygen for each 1 g of algal P (a rounded, slightly low figure).
- No new oxygen reaches the bottom. This is a worst case.

**Steps**

1. **Find the starting stock**, because a budget needs one: $8 \text{ mg/L} \times 200{,}000 \text{ L} = 1{,}600{,}000 \text{ mg} = 1{,}600 \text{ g}$.
2. **Find the outflow**, which depends on how much algae sinks.
3. **Subtract**, then divide by the volume to get mg/L again.

|  | Starting pond | After adding 20 g P |
| --- | --- | --- |
| Algae ceiling (g of P) | 10 | 30 |
| Sinks to bottom (half) | 5 | 15 |
| Oxygen used (× 100) | 500 g | 1,500 g |
| Oxygen left (from 1,600 g) | 1,100 g | 100 g |
| Concentration | **5.5 mg/L** | **0.5 mg/L** |

Many fish do well above about 5 mg/L and are in serious trouble below about 2 mg/L, though species differ. The extra phosphorus turns livable bottom water into water most fish cannot use.

#### Misconception: "Adding nutrients always makes an ecosystem healthier"

**Predict.** The tempting chain is: more nutrients → more algae → more food and more oxygen → a healthier pond.

**Refute.** Algae do release oxygen as they grow. Breaking them down later can use about that much again. The problem is **where and when**. Oxygen released at the sunny surface can escape to the air, while the demand falls later, in the cut-off bottom water. Thick algae also block light to plants below and use oxygen themselves at night.

**Repair.** A nutrient raises how much *can grow*. Whether that helps depends on where the growth goes. In very nutrient-poor water, a little extra may support more fish. Past what grazers can eat and the oxygen budget can absorb, it does harm. So ask: **Is this the limiting nutrient? How much is added? Where will the dead material be broken down?**

#### Why the pond may not simply rewind

Mud often holds phosphorus tightly while the water just above it has oxygen. When that oxygen runs out, some of the phosphorus comes loose.

```mermaid
flowchart TD
    L["Phosphorus from land"] --> P["More phosphorus in water"]
    P --> A["More algae"]
    A --> S["More dead algae sink"]
    S --> D["Decomposers use more oxygen"]
    D --> O["Bottom oxygen runs out"]
    O --> R["Mud releases stored phosphorus"]
    R --> P
```

This is a **reinforcing feedback**. Stopping the runoff removes the first arrow, but the loop can keep running on phosphorus already in the mud. Recovery can take years and need not retrace the path down.

#### Boundary conditions

- **The limiting nutrient differs between places.** Phosphorus often limits lakes, and nitrogen often limits coastal seas. Sometimes adding both does far more than adding either.
- **Some microbes can capture nitrogen gas from the air**, which can gradually ease a nitrogen shortage. Whole-lake experiments in Canada support controlling phosphorus, but researchers still debate when nitrogen must be cut too.
- **The rule gives a ceiling, not a forecast.** Low light, cold, fast flushing or hungry grazers can keep algae well below it.

---

### Contrasting Cases

|  | **Case A** | **Case B** | **Non-example C** | **Non-example D** |
| --- | --- | --- | --- | --- |
| Situation | P-limited lake gets P from leaking sewage | N-limited bay gets N from farm runoff | P-limited lake gets N only | Fish that eat grazers are stocked |
| Ceiling from nutrients | Rises | Rises | Unchanged | Unchanged |
| Algae | Can bloom | Can bloom | Little change expected | Can rise toward the ceiling |
| Why | Limiting nutrient added | Same rule, different nutrient | No extra P to pair with | Fewer grazers eat algae |
| Control | Bottom-up | Bottom-up | No bottom-up push | Top-down (trophic cascade) |

C shows that "a nutrient was added" is not enough. D shows that "there are more algae" does not prove nutrients were added.

#### Your turn (faded example)

> [!question] Complete the budget  
> The same pond has 8 g of P and 140 g of N. Runoff adds 16 g of P and no N.
>
> 1. Before: the N supports ___, so the ceiling is ___ and ___ is limiting.
> 2. After: the ceiling is ___ and ___ is limiting.
> 3. Using Worked Example 2's assumptions, bottom oxygen before is ___ mg/L and after is ___ mg/L.

> [!check]- Answer & Why
>
> 1. N supports $140 \div 7 = 20$. The smaller of 8 and 20 is **8**, so **P** limits.
> 2. P is now 24 g, but N still supports only 20. The ceiling is **20** and **N** now limits. Adding enough of one nutrient can hand the limit to the other.
> 3. Before: 4 g sinks, using 400 g and leaving 1,200 g, or **6 mg/L**. After: 10 g sinks, using 1,000 g and leaving 600 g, or **3 mg/L**.
>
> The added 16 g of P raised the ceiling by only 12 g, because N ran out first.

---

### Exit Check

Answer from memory before opening any box.

> [!question] 1. Mechanism recall  
> Algae produce oxygen. Explain how more algae can still leave a pond's bottom water with less of it.

> [!check]- Answer & Why  
> Oxygen is produced near the sunlit surface, where much of the extra can escape to the air. Dead algae sink, and decomposers use oxygen to break them down in bottom water that barely mixes with the top. The production and the use happen in different places and at different times.

> [!question] 2. Discrimination  
> A pond has 12 g of P and 42 g of N. Which nutrient is limiting? Which addition would raise the ceiling?

> [!check]- Answer & Why  
> N supports $42 \div 7 = 6$, which is less than 12, so **nitrogen** limits, even though there are more grams of N than of P. Adding N raises the ceiling, up to 12 g of algal P, where P takes over. Adding only P changes nothing. Compare each nutrient with the recipe, not gram against gram.

> [!question] 3. Novel transfer  
> A fish-farm proposal says: "Our waste adds mainly nitrogen. Bacteria will recycle it, and more algae simply means more food." The sheltered, layered bay holds 1,400 kg of usable N and 500 kg of usable P. The farm would add 1,400 kg of usable N. Is the claim supported, overstated or unverifiable? What would you ask for?

> [!check]- Answer & Why  
> The claim of no harm is **not supported**, and "more food" is at best **overstated**.
>
> - Before, the bay is N-limited: the smaller of 500 and $1{,}400 \div 7 = 200$ is 200.
> - After, the smaller of 500 and $2{,}800 \div 7 = 400$ is 400. The ceiling **doubles**.
> - Recycling does not remove nitrogen. It returns it to the water, where it can be used again.
> - More algae becomes more fish food only if grazers eat it. What sinks uses oxygen.
>
> Ask for bottom-water oxygen through summer, how often the layers mix, how fast water is flushed from the bay, and how much of the algae grazers are likely to eat.

> [!question] 4. Spiral link: close the books  
> A lake starts summer with 30 g of P in its water and living things. Runoff brings 12 g, the outflow removes 4 g, and it ends with 33 g.  
> (a) How much is unaccounted for, and what can you conclude?  
> (b) Could the lake's energy be recycled the way its phosphorus is?

> [!check]- Answer & Why  
> (a) $30 + 12 - 4 - 33 = 5$ g. The atoms did not vanish. Burial in mud is a likely destination, but until it is measured, this is an **unexplained residual**. Birds or anglers removing fish, or measurement error, could account for some of it.
>
> (b) No. Energy does not vanish either, but living things cannot reuse the heat they release to drive photosynthesis. Phosphorus loops; energy passes through.

---

### Retention Anchors

**Primitives**

- **Decomposers:** bacteria and fungi that break down dead matter and waste, releasing nutrients.
- **Nutrient recycling:** the same atoms are used again and again.
- **Limiting nutrient:** the first to run out compared with the recipe (about 7 g N to 1 g P for algae).

**Causal edges**

- More limiting nutrient → higher algae ceiling, until something else limits.
- More dead algae in cut-off water → more decomposer respiration → less oxygen.
- No bottom oxygen → mud can release P → more algae.

**Refuted misconceptions**

- "More nutrients always means healthier." It depends on which nutrient, how much, and where the growth ends up.
- "Fewer grams means limiting." Compare with the recipe.
- "Stop the runoff and the pond snaps back." Stored phosphorus can delay recovery.
- "Recycled means gone." Recycled nutrients are still in the system.
