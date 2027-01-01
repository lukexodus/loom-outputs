## Who Is in Control? Keystones, Top-Down, Bottom-Up

### Advance Organizer

In **ch05.it01**, otters, urchins and kelp showed that an effect can travel down a chain of eaters and can sometimes be reversed. In **ch05.it02**, the energy pyramid showed that each trophic level (feeding step) passes only a fraction of its energy to the level above.

This unit asks two new questions:

1. **Direction:** is a level's size set mainly by its eaters above or by its food supply below?
2. **Influence:** can a species that makes up very little of the living mass still reshape the whole community (the set of species living together in one place)?

The answers matter when judging an intervention. "Bring back the predator" and "stop the fertiliser washing off the farms" are different fixes for different kinds of control.

### Entry Prediction

> [!question] Commit before reading on  
> On a rocky shore, mussels, barnacles, seaweeds, snails and a few sea stars share the rock. The sea stars eat mussels and are a tiny share of the living mass. A researcher keeps removing every sea star from one stretch for several years. What happens?
>
> - **A.** Very little, because there are so few sea stars.
> - **B.** Mussels spread and several other species disappear from that stretch.
> - **C.** Everything increases, because there is one less eater.
>
> Write your choice and one sentence of reasoning.

> [!check]- Answer & Why  
> **B.** The ecologist Robert Paine ran this experiment on the coast of Washington State, starting in 1963. Where sea stars were removed, mussels took over the rock and the number of species in the study fell from 15 to 8. A nearby stretch left alone did not collapse this way.
>
> **A** judges influence by amount. **C** forgets that the mussels, once no longer eaten, take space that others need.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: take something away

The sea stars lived in the **intertidal** zone, the strip of shore that is covered at high tide and exposed at low tide. Space on the rock is what residents there compete for.

Mussels are very good at taking that space. Sea stars kept eating them, especially along the lower edge of the mussel band, which left bare patches where other species could settle.

<!-- tapestry-visual:start id=ch05.it04.v1 -->
![Two shore cross-sections: with sea stars, a narrow mussel band above a varied community; without sea stars, mussels cover most of the rock.](Attachments/ch05_it04_v1.webp)
*With sea stars, mussels are held back and others find space. Without them, mussels spread downward.*
<!-- tapestry-visual:end id=ch05.it04.v1 -->

The untouched stretch serves as the **counterfactual baseline**: it stands in for what the removal stretch would have done with its sea stars still there.

#### Concrete: add something

The other test is **enrichment**, which means adding to the supply at the bottom. Picture fertiliser washing off farmland into a bay. Algae (simple water plants) get more of what they need to grow. If their growth then feeds more snails, and more snails feed more fish, the push has travelled **upward**.

#### Representational: two different fingerprints

Take a three-level chain: predators eat grazers (plant eaters), and grazers eat producers (plants and algae, which build food from sunlight).

| What you do | Predators | Grazers | Producers | Pattern |
| --- | --- | --- | --- | --- |
| Remove predators | gone | rise ↑ | fall ↓ | directions **alternate** down the chain |
| Enrich producers | rise ↑ | rise ↑ | rise ↑ | **same direction** up the chain |

These are the clean, idealised patterns. Real results are often weaker or mixed.

```mermaid
flowchart BT
    F["Sunlight and added fertiliser"] -->|"support growth"| P["Producers"]
    P -->|"food supply: bottom-up"| G["Grazers"]
    G -->|"food supply: bottom-up"| C["Predators"]
    C -.->|"eating: top-down"| G
    G -.->|"eating: top-down"| P
```

#### Abstract: the invariant rule

Each level is a **stock**. It is filled by growth, which depends on food or supplies from below. It is drained by being eaten from above, and by other losses.

$$
\text{change in stock} = \underbrace{\text{growth}}_{\text{fed from below}} - \underbrace{\text{eaten}}_{\text{taken from above}} - \text{other losses}
$$

- **Bottom-up control:** the size of a level is set mainly by the supply from below. Changing the supply changes the level.
- **Top-down control:** the size of a level is set mainly by its eaters. Changing the eaters changes the level.
- **Keystone species:** a species whose effect on the community is large, and *far larger than its share of the living mass would suggest*.

The word comes from the wedge-shaped stone at the top of an arch: take it out and the structure changes. The comparison breaks down in two places. An arch falls at once, while ecological change can take years. A stone's role is fixed by the design, while a species' role can differ from place to place.

#### A rough "punch for weight" score

To compare influence with amount, divide one percentage by another:

$$
\text{punch for weight} = \frac{\text{size of the percent change after removal}}{\text{species' percent share of living mass}}
$$

A score near 1 means the effect is about in proportion to the amount. A score far above 1 points to a keystone. This simplifies an index proposed by Power and colleagues (1996), and there is no sharp cut-off score.

For Paine's shore, species number fell by $7/15 \approx 47\%$. **Suppose**, for illustration, that sea stars were 1% of the living mass. The score is $47 / 1 = 47$.

#### Worked Example: which control dominates?

These are **illustrative** numbers for four-level accounting in a set of outdoor tanks: added fertiliser, algae, water fleas (tiny grazing animals) and small fish. Values are grams of living mass per tank after the same length of time.

| Tank | Algae | Water fleas | Fish |
| --- | --- | --- | --- |
| Untouched | 50 | 20 | 10 |
| Fish removed | 20 | 44 | 0 |
| Fertiliser added | 60 | 24 | 12 |

**Step 1: compare each treatment with the untouched tank.** *Why:* the untouched tank is the counterfactual baseline.

- Fish removed: water fleas $+120\%$, algae $-60\%$.
- Fertiliser added: algae $+20\%$, water fleas $+20\%$, fish $+20\%$.

**Step 2: read the fingerprints.** *Why:* the pattern of directions shows how the effect travelled. Removal gave alternating changes (top-down). Enrichment gave changes in the same direction (bottom-up). **Both controls are operating.**

**Step 3: compare strengths for one chosen level.** *Why:* "which dominates" needs a named outcome. For algae, removing fish caused a 60% change and fertiliser caused a 20% change. Top-down dominates **for algae, at this fertiliser dose**. A much larger dose might give a different ranking.

**Step 4: score the fish.** Their share of living mass was $10 / 80 = 12.5\%$. The score for their effect on algae is $60 / 12.5 = 4.8$, so their influence is well above their weight.

**Step 5: name the next test.** Add fertiliser to tanks with and without fish. *Why:* this shows whether the eaters above change what happens to the extra growth.

#### Faded Example

> [!question] Did the fertiliser do nothing?  
> Illustrative stream data, in grams per square metre. Fertiliser was added to one channel and a matching channel was left alone.
>
| Channel | Algae | Insects that graze algae | Trout |
| --- | --- | --- | --- |
| Untouched | 40 | 10 | 4 |
| Fertiliser added | 41 | 18 | 5 |
>
> A report says: "Algae barely changed, so the fertiliser had no effect." Calculate the three percent changes, judge the report, and name one test.

> [!check]- Answer & Why  
> Algae $+2.5\%$, insects $+80\%$, trout $+25\%$. The report is wrong. The push appears in the levels **above** the algae.
>
> **Why algae stayed almost flat:** their inflow (growth) could rise while their outflow (being eaten by more insects) rose too. A nearly unchanged stock does not mean unchanged flows. This reading suggests strong top-down pressure on algae together with a bottom-up effect on insects.
>
> **Test:** add fertiliser with and without the grazing insects. If grazers are absorbing the extra growth, algae should rise much more where insects are kept out.

### First-Principles Mechanism & Misconceptions

#### Why the directions differ

Removing predators cuts an **outflow** from grazers. Grazers increase, which raises the outflow from producers, so producers fall. Each step flips the direction.

Enrichment raises an **inflow** at the bottom. Producers have more to offer grazers, and grazers have more to offer predators. The direction stays the same, although the push usually gets diluted or absorbed along the way.

#### Why a few animals can matter so much

Influence depends on **what a species does and to whom**, as well as how much of it there is. Sea stars ate the one competitor able to cover nearly all the rock. Each mouthful protected living space for many other species.

The energy pyramid tells you that predators hold little of the energy or mass. It does **not** tell you how strongly their eating shapes the levels below.

#### Misconception: "The most abundant species is always the most influential"

> [!question] Predict  
> **Illustrative case.** Species M is 60% of a shore's living mass. Species S is 1%. Removing M changes the species count by 60%. Removing S changes it by 47%. Which is the keystone?

> [!check]- Answer & Why  
> **Refute:** M has the slightly bigger total effect, but its score is $60/60 = 1$. S scores $47/1 = 47$.
>
> **Repair:** M is abundant **and** influential. S is the keystone because its influence is far out of proportion to its amount. Abundance alone tells you neither that a species matters most nor that a rare one can be ignored. A removal test, compared with an untouched area, tells you more.

#### Boundary conditions

- **Not every predator is a keystone.** Other predators may do the same job, or the prey may not be shaping the community much.
- **Place matters.** Menge and colleagues (1994) found that sea star predation had a strong keystone effect at wave-exposed sites in Oregon, but a much weaker one at sheltered sites.
- **Control can be mixed.** It can differ between levels, seasons and sites.
- **One season is not a pattern.** Just as one hot day is weather and not climate, one unusual year of urchin or algae counts is not a long-run trend.
- **Putting a species back may not rewind the system.** Paine and colleagues (1985) found that mussels which grew large during a removal could persist after sea stars returned, because large mussels are harder to eat. Recovery need not retrace the path of the damage.

### Contrasting Cases

| Case | Test and observation | Verdict | Why |
| --- | --- | --- | --- |
| Sea stars on Paine's shore | Removal: mussels spread, species lost | Keystone, strong top-down | Small share, large community change |
| Sea otters in kelp forests | Loss of otters: urchins rise, kelp falls | Keystone, strong top-down in many such forests | Otters limit the animals that strip kelp |
| **Illustrative** bay receiving farm fertiliser | Algae, grazers and fish all rise; removing some fish changes algae little | Mainly bottom-up | Changes follow the supply from below |
| **Non-example:** mussels on the shore | Very abundant and covering much rock | Influential, but not a keystone on that evidence | Large effect can be expected from large amount |

The last row is the key discrimination: **important** and **keystone** are not synonyms.

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> Using inflows and outflows, explain how removing a predator can shrink the plants, even though the predator never eats plants.

> [!check]- Answer & Why  
> Removing the predator reduces losses from the grazer stock, so grazers increase. More grazers eat more, which increases the outflow from the plant stock. If that outflow exceeds plant growth, the plant stock falls. The effect is indirect, passing through the grazers.

> [!question] 2. Discrimination  
> Classify each **illustrative** result.
>
> - **A.** Fertilising a meadow raises grass by 50%, grasshoppers by 45% and birds by 30%. Removing the birds raises grasshoppers by 4%.
> - **B.** Removing a crab that is 3% of living mass triples the snails and cuts seaweed by 70%.
> - **C.** Removing a grass that is 70% of living mass cuts plant-eating animals by 70%.

> [!check]- Answer & Why
>
> - **A: mainly bottom-up** under these treatments. Enrichment moves all levels the same way, while bird removal has little effect on grasshoppers.
> - **B: top-down, and a likely keystone for seaweed.** The directions alternate, and the score is $70/3 \approx 23$.
> - **C: abundant and influential, not a keystone on this evidence.** The score is $70/70 = 1$. The effect travels upward through the food supply.

> [!question] 3. Novel transfer  
> A developer's study of an estuary (where a river meets the sea) says: "Seagrass is 80% of living mass, so it is the only thing we must protect. Large fish are 2%, so removing them all will not matter." Evaluate this and state what observation would test it.

> [!check]- Answer & Why  
> The conclusion about fish is **not supported**. A 2% share says little about influence. Large fish might eat crabs that would otherwise reduce the small grazers that keep algae off seagrass leaves, or they might have little effect. The mass figure cannot tell these apart.
>
> **Test:** keep large fish out of some plots and leave similar plots open. Track crabs, grazers, leaf algae and seagrass over several years. Alternating changes and a large seagrass effect would indicate strong top-down control and possibly a keystone role. Little change would weaken that idea for this place. Adding fertiliser in some plots would also test bottom-up control.
>
> Seagrass can still deserve protection. The error is "the **only** thing".

> [!question] 4. Spiral link: cascades and carbon  
> A seller says: "We will return otters to this coast. Kelp will recover as it did elsewhere, so each credit we sell is guaranteed carbon removal." Give a verdict (supported, overstated or unverifiable) and the evidence you would request.

> [!check]- Answer & Why  
> **Overstated.** A known cascade makes kelp recovery plausible, but it does not guarantee recovery here, and more kelp does not guarantee carbon stays out of the air.
>
> Request:
>
> - **Local evidence** that urchins are holding kelp back and that otters would reduce them.
> - A **counterfactual baseline**: would otters or kelp have returned anyway? This tests additionality.
> - **Measured** carbon, not only promised growth, including where the kelp's carbon ends up and for how long.
> - A plan for **reversal risk**, such as heat, storms or renewed urchin grazing, and a buffer reserve.

### Retention Anchors

**Primitives**

- Bottom-up: supply from below sets the level.
- Top-down: eaters above set the level.
- Keystone: influence far greater than share of mass.

**Causal edges**

- Predator removed → grazers ↑ → producers ↓
- Producers enriched → grazers ↑ → predators ↑ (when the push passes upward)
- Flat stock + busier level above → check the flows before saying "no effect"

**Test**

- Remove to probe top-down, enrich to probe bottom-up, and compare each with an untouched area.

**Refuted**

- Most abundant does not automatically mean most influential.
- Restoring a species does not guarantee a straight return to the old state.
