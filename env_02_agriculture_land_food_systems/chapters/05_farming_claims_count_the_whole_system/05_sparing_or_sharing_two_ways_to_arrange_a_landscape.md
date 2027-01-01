## Sparing or sharing: two ways to arrange a landscape

### Advance Organizer

You have compared expansion (more field) with intensification (more from each field). This unit applies that choice to a **whole region** and asks:

> If we must grow a fixed harvest, which arrangement of land keeps more wildlife?

There are two basic answers.

| Term | Plain meaning |
| --- | --- |
| **Land sparing** | Farm a smaller area for high yields, and keep the rest as wild habitat. |
| **Land sharing** | Farm a larger area more gently, at lower yields, so that wildlife can live among the crops. |

Two refreshers:

- **What was there before the field:** a farm's cost to nature depends on the habitat and stored carbon that were given up to make it.
- **Two scoreboards:** a method can look gentle per hectare and still do more damage per tonne.

> [!question] Entry Prediction  
> A region has 1,000 hectares of forest that could be farmed. It must grow 3,000 tonnes of grain a year.
>
> - **Plan 1:** grow 6 tonnes per hectare on 500 ha and keep 500 ha of forest.
> - **Plan 2:** grow 3 tonnes per hectare on all 1,000 ha, with hedges, ponds and scattered trees.
>
> Which plan keeps more forest birds? Commit to Plan 1, Plan 2, or "I need to know something else", and say what.

> [!check]- Answer & Why  
> **You need to know how each kind of bird responds to farming.** A bird that cannot cope with fields at all gains most from the 500 ha of forest. A bird that does nearly as well in gentle farmland as in forest may gain more from Plan 2. The harvest is identical, so the difference comes from where the birds can live.

### Intuition to Formalism

#### Step 1: Picture it

<!-- tapestry-visual:start id=ch05.it05.v1 -->
![Two top-down views of the same region. In the sparing view, intensive crop blocks fill half and an intact forest reserve fills the other half. In the sharing view, small fields mixed with hedges, trees and ponds cover the whole region.](Attachments/ch05_it05_v1.jpg)
*One region, one harvest, two arrangements: concentrate the farming or spread it out.*
<!-- tapestry-visual:end id=ch05.it05.v1 -->

In the picture, the **intensive fields** hold few wild things, but they leave room for the **intact reserve**. The **wildlife-friendly fields** hold more life than intensive ones, but they use up the room a reserve would have had. Real regions are messier than these two plans and often mix them.

#### Step 2: Worked example

The harvest is fixed at 3,000 t. We count two imaginary birds, in pairs per hectare.

| Bird | Forest | Gentle farm (3 t/ha) | Intensive farm (6 t/ha) |
| --- | --- | --- | --- |
| A: forest specialist | 2 | 0.4 | 0 |
| B: adaptable | 2 | 1.5 | 0.1 |

**1. Find the farmed area.** Area = harvest ÷ yield.

- Sparing: 3,000 t ÷ 6 t/ha = 500 ha farmed, so 500 ha stays forest.
- Sharing: 3,000 t ÷ 3 t/ha = 1,000 ha farmed, so no forest block remains.

*Why first:* yield decides how much land is left over.

**2. Count every hectare.** Total = area × pairs per hectare, added across land types.

| Bird | Sparing | Sharing | Winner |
| --- | --- | --- | --- |
| A | (500 × 2) + (500 × 0) = **1,000** | 1,000 × 0.4 = **400** | Sparing |
| B | (500 × 2) + (500 × 0.1) = **1,050** | 1,000 × 1.5 = **1,500** | Sharing |

*Why both land types:* judging only the farmed hectares ignores the forest that gentle farming used up.

**3. Read the result.** One landscape plan can help one species and hurt another.

#### Step 3: See the shape

Plot each bird's numbers against farm yield, with forest as yield zero. Each line joins only our three points.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 380" width="100%" role="img" aria-label="Bird density against farm yield for a forest specialist and an adaptable bird">  
<title>Two bird responses to farm yield (svg_diagram)</title>  
<line x1="70" y1="320" x2="480" y2="320" stroke="currentColor" stroke-width="1.5" />  
<line x1="70" y1="320" x2="70" y2="45" stroke="currentColor" stroke-width="1.5" />  
<line x1="70" y1="60" x2="470" y2="320" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 6" opacity="0.6" />  
<polyline points="70,60 270,268 470,320" fill="none" stroke="`#d9534f`" stroke-width="3" />  
<polyline points="70,60 270,125 470,307" fill="none" stroke="`#2a9d8f`" stroke-width="3" />  
<circle cx="270" cy="268" r="5" fill="`#d9534f`" />  
<circle cx="270" cy="125" r="5" fill="`#2a9d8f`" />  
<circle cx="270" cy="190" r="4" fill="currentColor" />  
<g fill="currentColor" font-size="14" font-family="sans-serif">  
<text x="70" y="340" text-anchor="middle">0 (forest)</text>  
<text x="270" y="340" text-anchor="middle">3</text>  
<text x="470" y="340" text-anchor="middle">6</text>  
<text x="270" y="365" text-anchor="middle">Farm yield (t/ha)</text>  
<text x="60" y="65" text-anchor="end">2</text>  
<text x="60" y="195" text-anchor="end">1</text>  
<text x="60" y="325" text-anchor="end">0</text>  
<text x="20" y="30">Bird pairs per ha</text>  
<text x="295" y="110">B: bulges above → sharing</text>  
<text x="190" y="298">A: sags below → sparing</text>  
<text x="285" y="185">dashed: straight line</text>  
</g>  
</svg>

The dashed line shows what you would get if each step up in yield removed the same number of birds.

#### Step 4: The general rule

Here the gentle farm yields half as much as the intensive one, so sparing leaves half the region wild. Sharing wins only if the gentle farm holds **more than the average of forest and intensive farm**.

- Bird A: the average is (2 + 0) ÷ 2 = 1. Gentle farm holds 0.4, so **spare**.
- Bird B: the average is (2 + 0.1) ÷ 2 = 1.05. Gentle farm holds 1.5, so **share**.

For other yields, first find the spared share of the region, assuming gentle farming needs all of it:

$$
\text{spared share} = 1 - \frac{\text{gentle yield}}{\text{intensive yield}}
$$

Sharing wins when:

$$
\text{gentle density} > (\text{spared share} \times \text{wild density}) + (\text{farmed share} \times \text{intensive density})
$$

Here "density" means animals or plants per hectare, and farmed share is 1 minus spared share.

> [!question] Faded Example  
> A 2,000 ha region must grow 8,000 t. Gentle farms yield 4 t/ha and intensive farms 10 t/ha. Frogs per hectare: wild land 5, gentle farm 2, intensive farm 0.5.
>
> 1. Sparing uses ___ ha for farming and leaves ___ ha wild.
> 2. Total frogs under sparing: ___
> 3. Total frogs under sharing: ___
> 4. Which wins?

> [!check]- Answer & Why
>
> 1. 8,000 ÷ 10 = **800 ha** farmed, leaving **1,200 ha** wild.
> 2. (1,200 × 5) + (800 × 0.5) = **6,400 frogs**.
> 3. Gentle farms need 8,000 ÷ 4 = 2,000 ha, so 2,000 × 2 = **4,000 frogs**.
> 4. **Sparing.** The spared share is 0.6, so gentle farms would need more than (0.6 × 5) + (0.4 × 0.5) = 3.2 frogs per hectare. They hold only 2.

A 2011 study by Phalan and colleagues counted birds and trees in south-west Ghana and northern India. For a given harvest, more species were projected to keep larger populations under sparing than under sharing. That is strong evidence for those places and species. It does not show that sparing wins everywhere or for every species.

### First-Principles Mechanism & Misconceptions

#### Why the answer can go either way

Every hectare does one of two jobs in this model: it grows more food or it offers better habitat. Raising yield frees hectares, but usually makes each farmed hectare poorer for wildlife. The winner depends on whether the freed habitat is worth more than the life lost from the farmed land.

#### Refutation 1: "Higher yields automatically save wild land"

> [!question] Predict  
> Our intensive farmers reach 6 t/ha. The plan says 500 ha of forest is now safe. The crop becomes more profitable and can also be sold for animal feed and fuel. What happens to the forest if nothing protects it?

> [!check]- Answer & Why  
> **It can shrink.** Higher yield raises the harvest and revenue from each hectare. If the extra revenue exceeds the extra cost, clearing another hectare now pays better than before. Yield changes how much land a given demand *needs*. It does not stop anyone using more.

**Refute.** "Spared" land on paper is only the land you *would not need if demand stayed the same*.

**Repair.** This is **rebound**: higher yields invite expansion, which cancels some, all, or more than all of the expected land saving.

The diagram below shows the causal paths.

```mermaid
flowchart TD
    Y[Yield rises] --> L[Less land needed for the old demand]
    Y --> M[Margin per hectare may rise]
    Y --> P[Cost per tonne falls, so price may fall]
    P --> D[Buyers use more: food, feed, fuel]
    P -. lower price trims margin .-> M
    M --> E[Clearing more land may pay]
    D --> E
    L --> S[Possible land saving]
    E --> N[Actual farmed area]
    S --> N
    G[Enforced limit on clearing] -. holds back .-> E
```

#### How large can rebound be?

Use the same region, where 1,000 ha grew 3,000 t at 3 t/ha. Yield doubles to 6 t/ha.

| What demand does | Farmed area | Forest left | Bird A pairs | Bird B pairs |
| --- | --- | --- | --- | --- |
| Stays at 3,000 t | 500 ha | 500 ha | 1,000 | 1,050 |
| Rises to 4,800 t | 800 ha | 200 ha | 400 | 480 |
| Rises to 6,000 t | 1,000 ha | 0 ha | 0 | 100 |

Compare these with sharing at 3,000 t: 400 pairs of A and 1,500 of B. At 4,800 t, the sparing advantage for bird A has vanished, although the region now supplies more food or other goods.

Rebound is likely to be **stronger** when buyers readily use much more of a cheaper crop, as with crops sold into large feed, fuel or export markets. It is likely to be **weaker** when people would not eat much more of it. A price spike, such as the one in 2007–08, can add pressure by raising the margin on newly cleared land.

A study of national data for 1970–2005 (Rudel and colleagues, 2009) found that rising yields were generally *not* matched by flat or falling cropland area. The exceptions tended to be countries that imported grain and paid to set land aside. Other things changed at the same time, so this pattern alone does not prove what yields caused.

#### What must hold for spared land to stay spared

| Condition | If it fails |
| --- | --- |
| Clearing limits are enforced, or owners are reliably paid not to clear | Profitable farms spread into the reserve |
| The reserve is real habitat, large enough and preferably connected | Land is "saved" but supports few of the target species |
| Extra demand does not push clearing elsewhere | Leakage moves the loss out of sight |
| High yields can be sustained by the soil and water | Falling yields create pressure for more land |
| Farm inputs stay largely out of the reserve | Nitrogen runoff or heavy water pumping damages it |

The last two rows matter because high yields often depend on more nitrogen and water. Matching supply to crop demand can reduce nitrogen surplus. Pumping faster than recharge can lower a water table that wild wetlands also rely on.

#### Refutation 2: "Lower-input farming automatically has a smaller footprint"

> [!question] Predict  
> A low-input farm does less damage on each hectare. Must it do less damage for the same harvest?

> [!check]- Answer & Why  
> **No.** If it yields less, it needs more hectares, and the extra land has its own cost. **Refute:** impact per hectare is only one scoreboard. **Repair:** compare total footprint for the same harvest, including what the extra land was before. Low-input farming can still come out ahead when its yield penalty is small or its local benefits are large.

**Boundary of the model:** it compares land arrangements for a fixed harvest. It does not tell you whether hungry people can get or afford that food. A larger harvest alone does not solve a distribution failure.

### Contrasting Cases

These are simplified, illustrative cases.

|  | Forest frontier | Old hay meadows | Non-example: "paper sparing" |
| --- | --- | --- | --- |
| **Starting point** | Intact tropical forest | Meadows mown lightly for generations | Farmland beside unprotected forest |
| **Wildlife response** | Many species decline sharply with any farming | Many target species depend on light mowing | Forest species need the forest |
| **Change** | Raise yields on existing fields *and* enforce the forest boundary | Keep light mowing across a wide area | Raise yields and announce that land is "saved" |
| **Likely result** | Sparing favoured | Sharing favoured | No secured saving; forest may be cleared |
| **Deciding feature** | Sensitive species and protected habitat | Gentle farming *is* the habitat | Nothing keeps the land unfarmed |

The meadow case shows why "what was there before" and "which species do we care about" both matter. Abandoning or intensifying those meadows could each remove the habitat. Mixed plans are also possible, with reserves for sensitive species and gentle farmland for species that depend on it.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Explain why a gentle farm can have more birds per hectare than an intensive farm, yet leave a region with fewer birds for the same harvest.

> [!check]- Answer & Why  
> It needs more hectares to grow that harvest, so less wild land remains. If the birds gained on gentle farmland do not make up for the birds lost with the wild land, the regional total is lower.

> [!question] 2. Discrimination  
> Classify each: sparing, sharing, or neither secured.
>
> - (a) Farmers add hedges and ponds, accept lower yields, and farm more land to keep output constant.
> - (b) Yields rise on one block while a neighbouring marsh is legally protected and the rule is enforced.
> - (c) A firm sells better seed and claims the unused land is saved, with no rule or payment.

> [!check]- Answer & Why
>
> - (a) **Sharing:** habitat is mixed into farmland, and output is held equal.
> - (b) **Sparing:** high yield is paired with habitat that is actually kept.
> - (c) **Neither secured:** a calculated land saving does not prevent expansion.

> [!question] 3. Novel transfer  
> A ministry subsidises fertiliser and seed to raise maize yield from 2 to 3 t/ha. Current demand is 20,000 t from 10,000 ha. It claims about 3,333 ha will return to nature. New feed mills may raise demand to 33,000 t.
>
> - (a) Test the claim at both demand levels.
> - (b) Name two further things that must hold.

> [!check]- Answer & Why  
> (a) At 20,000 t, farming needs 20,000 ÷ 3 ≈ 6,667 ha, so about 3,333 ha *could* be spared. At 33,000 t, it needs 11,000 ha, which is 1,000 ha *more* than today. Demand rose 65% while yield rose 50%.
>
> (b) Any two: enforced protection or reliable payment; freed land becomes useful habitat; clearing does not move elsewhere; soil and water sustain the yield; surplus fertiliser does not damage nearby habitat. Even at unchanged demand, the subsidy alone does not make farmers retire land.

> [!question] 4. Spiral link  
> Two regions each gain the same extra harvest by clearing 100 ha. One clears old forest; the other uses previously ploughed land that has little habitat. How does this differ from raising yield on existing fields, and why is "100 ha" not enough information?

> [!check]- Answer & Why  
> Clearing is expansion; raising yield is intensification. The same 100 ha can carry very different costs because old forest gives up more habitat and stored carbon. Intensification avoids that direct clearing, but you must still check rebound and damage from extra water or nitrogen.

### Retention Anchors

**Lean primitives**

- **Land sparing:** higher yield on less land, with the rest kept as habitat.
- **Land sharing:** gentler, lower-yield farming on more land, with wildlife living within it.
- **Rebound:** higher yields invite expansion that erodes the expected saving.

**Causal edges**

- Higher yield → less land needed, *if demand is unchanged*.
- Higher yield → possibly better margin or cheaper crop → more expansion or more use.
- Wildlife drops sharply with light farming → favours sparing.
- Wildlife tolerates light farming but drops at high yields → favours sharing.
- Enforced protection plus high yield → a better chance that spared land stays spared.

**Refuted**

- "Higher yields automatically save wild land."
- "Gentler per hectare means smaller total footprint."
- "One arrangement is best for all wildlife."
