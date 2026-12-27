## Known Chances, Contested Chances and Missing Branches

### Advance Organizer

In **ch01.it02: Drawing a Decision Tree**, you drew choices we control (squares), chance events we do not control (circles) and consequences (leaves), with branches that cover every case exactly once.

A tree can be neatly drawn and still mislead you in two ways:

1. A number on a branch may look known when it is not.
2. A branch may be missing altogether.

This unit teaches you to check both before you use any number. A **memo** here means a short document that recommends a decision.

### Entry Prediction

> [!question] Commit before reading on  
> A food co-op (a shop owned by its members) may build a cold-storage building beside a river. Its memo says:
>
> 1. "Chance the compressor (the motor that keeps the room cold) fails in year one: **4%**."
> 2. "Chance the river floods the site in a given year: **4%**."
> 3. "Chance home delivery makes our pickup depot useless within 10 years: **4%**."
>
> Are these three chances equally well known? Rank them, and write down what you would ask to see.

> [!check]- Answer & Why  
> The printed numbers match, but what stands behind them may not. A good first question is "4% **of what**?" You want to know which past cases were counted, whether they resemble this case, and whether another sensible method would give a similar figure. The memo lines alone cannot tell you.

### Intuition to Formalism

#### Step 1: Concrete, the trail behind each number

You ask the memo's author where each figure came from.

- **Compressor:** the maker's service records show that 200 of 5,000 identical units, used in the same climate and for the same work, failed in their first year. $200 \div 5000 = 0.04$.
- **Flood:** the author copied an older study. In its 25 years of river-level readings, water reached the site level in 1 year. $1 \div 25 = 0.04$. Land upstream was cleared 8 years ago, after the study ended. In those 8 years, water reached that level in 2 years. $2 \div 8 = 0.25$.
- **Delivery:** the strategy lead said, "It feels unlikely. Call it 4%."

Now see what **one more bad case** would do to each figure:

| Chance | Trail behind "4%" | With one more bad case | Label |
| --- | --- | --- | --- |
| Compressor fails | 200 of 5,000 matching units | 201 of 5,000 = 4.02% | **Well-founded** |
| River floods | 1 of 25 years, before the land changed | 2 of 25 = 8% | **Contestable** |
| Delivery takes over | One person's impression | There is no count to add to | **Indefensible** |

The compressor figure barely moves. The flood figure doubles. The delivery figure was never tied to any cases.

The flood record can also be read in three ways:

| Which years you count | Flood years | Chance per year |
| --- | --- | --- |
| The old study | 1 of 25 | 4% |
| Old and recent together | 3 of 33 | about 9% |
| Since the land was cleared | 2 of 8 | 25% |

The highest reading is $25 \div 4 = 6.25$ times the lowest. This does not prove that the true figure is 25%. Eight years is a short record, and they may simply have been wet ones. It shows that a sensible person could defend quite different numbers.

#### Step 2: Representational, the memo's tree

```mermaid
flowchart LR
  D["Choice: where to put cold storage?"]
  D -->|"Build by river"| C1(("Compressor, year one"))
  D -->|"Rent in town"| R["Leaf: higher rent, small space"]
  C1 -->|"fails: 4%, well-founded"| L1["Leaf: stock spoils"]
  C1 -->|"runs"| C2(("River, a given year"))
  C2 -->|"floods: 4%, contestable"| L2["Leaf: building damaged"]
  C2 -->|"stays dry"| C3(("Home delivery, 10 years"))
  C3 -->|"takes over: 4%, indefensible"| L3["Leaf: depot sits empty"]
  C3 -->|"does not"| L4["Leaf: cheap storage in use"]
```

#### Step 3: Abstract, the rule

> **A chance is only as good as the trail behind it. A tree is only as good as the branches in it.**

Here are the three new ideas:

- **Risk with well-founded chances:** you do not know what will happen, but you have solid grounds for the number. The grounds may be many matching past cases, or a known physical setup, such as 1 winning ticket among 500 in a fairly mixed drum.
- **Deep uncertainty:** you have no defensible basis for picking one number over a very different one. You may not even know what all the branches are.
- **Model error:** a **model** is a simplified stand-in for the world, such as a set of past cases, a formula or a tree. Model error is a gap between the stand-in and the world that matters for your decision.

To label a chance node, ask three questions:

| Question | What to look for |
| --- | --- |
| **1. Count or setup?** | How many cases, out of how many? Or what physical arrangement fixes the chance? |
| **2. Same kind?** | Do those cases match this one, under conditions that still hold? |
| **3. Rival method?** | Would another sensible approach give about the same number? |

- **Well-founded:** all three hold up.
- **Contestable:** there is relevant evidence, but question 2 or 3 leaves room for noticeably different numbers.
- **Indefensible:** there is no relevant count, setup or tested explanation to support any particular number.

"Indefensible" describes the **number**. The event may still matter a great deal, and you may still have to decide.

### First-Principles Mechanism & Misconceptions

#### Why a printed number loses information

```mermaid
flowchart LR
  E["Evidence: cases counted"] --> M["Model: assumes those cases match ours"]
  M --> N["Number: 4%"]
  N --> P["Line in memo"]
  W["Conditions change"] -.->|"can break"| M
  M -.->|"also shapes"| B["Which branches get drawn"]
```

The memo keeps the final number and often drops the trail. A count of 5,000 matching units and a guess can both end up as "4%".

#### Misconception: "The memo prints a number, so the chance is known"

> [!question] Predict  
> A consultant revises the flood line to "4.00%, calculated using our proprietary model". Is the chance now better known?

> [!check]- Answer & Why  
> **Refute:** not on this information. Extra decimal places and a firm tone add no flood years to the record. The same old study may still sit underneath, and the land has still changed.
>
> **Repair:** ask for the trail. A model could improve the estimate, for instance if it accounts for the cleared land and has been checked against recent river levels. The name "model" alone does not show that.

#### Looking for missing branches

A record shows what happened in the cases counted. The deepest water in 33 years is **not** the deepest water the river can produce. "Floods" may hide both ankle-deep water and water up to the roof.

Walk along every path and ask:

1. **What else could happen** between the choice and the leaf?
2. **What could knock out the protection** we rely on? A flood might cut power and also stop the backup generator.
3. **Does one branch hide very different consequences?** Split shallow flooding from deep flooding.
4. **What could change** during the life of the decision? The memo gives a one-year flood figure, although the building will be used for many years.

For example, the building could stay dry while the road to it is under water. "Stays dry" hides that. A better river node has these branches:

- Water enters the building.
- The building stays dry, but the road is cut.
- The building stays dry, and the road stays open.

Each case now has exactly one place. A branch called "something else" can remind you that the list may be incomplete, but it is no substitute for naming the cases you can foresee.

#### Boundaries of the labels

- **A well-founded 4% can still happen to you.** A compressor failure does not by itself show that the number was wrong.
- **Labels can expire.** If the maker changes the compressor's design, the old 5,000 units may no longer match.
- **Deep uncertainty does not mean "very unlikely".** Deleting the delivery branch would treat the event as if it could not happen. Keep it, write "no defensible number" and note what evidence would help.

### Contrasting Cases

| Case | Trail | Label and reason |
| --- | --- | --- |
| A courier asks about a flat tyre on a van in a given week | 120 flats in 4,000 van-weeks, same vans and routes | **Well-founded:** many matching cases, $120 \div 4000 = 3\%$ |
| The same courier opens rural routes | Only the city-route count is available | **Contestable:** relevant vehicles, but different roads |
| A firm asks whether a not-yet-invented material will replace its product within 20 years | A director says "10%" | **Indefensible:** no matching cases or tested basis |
| **Non-example of model error:** one city van gets a flat | The city-route count still matches | A 3% event happened. This alone does not show a fault in the model |

The first two rows concern the same event. Their labels differ because the evidence fits one situation better than the other.

#### Faded Example

A ferry firm is deciding whether to buy a used boat. Its memo gives two chances.

**A: "A sailing day is cancelled for rough seas: 5%."** The port log shows 182 cancelled days out of 3,650, for this route and this type of boat.

- **Count:** $182 \div 3650$ is about 0.05.
- **Same kind:** same route and boat type. We are told of no change in conditions.
- **Rival method:** splitting the ten years into two halves gives similar figures.
- **Label:** well-founded, because all three checks hold up.

**B: "The engine needs a major repair this year: 5%."** The figure comes from the maker's records for new engines. This engine is 14 years old, and part of its service history is missing.

> [!question] Your turn: label B  
> Apply the three questions.

> [!check]- Answer & Why  
> **Contestable.** There is a count and it concerns this engine design, so the figure has some relevance. It fails the "same kind" check: a 14-year-old engine with gaps in its history differs from a new one. Records of similar used engines, plus an inspection, would give better grounds. If none of the new-engine evidence could reasonably carry over, you could argue for "indefensible", but you would need to say why.

> [!question] Your turn: repair the tree  
> The memo's only branches for the engine are "major repair" and "no major repair". What is hidden inside "major repair"?

> [!check]- Answer & Why  
> Split it by where and how the failure happens: found at the dock, or breakdown at sea with passengers aboard. "No major repair" stays as the third branch. A dockside fault may mean lost sailings, while a breakdown at sea can also endanger people. Treat any repair found at the dock as one branch and any that begins at sea as the other, so the cases do not overlap.

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> Why can two identical printed chances deserve different labels? Name the three checks.

> [!check]- Answer & Why  
> A printed number hides how it was produced. Check for a **count or known setup**, whether the cases or setup are of the **same kind** under current conditions, and whether a **rival method** gives a similar figure. The label depends on that trail, not on the number's size or precision.

> [!question] 2. Discrimination  
> Label each chance.
>
> - **A:** Drawing your ticket from a fairly mixed drum of 1,000, where you hold one ticket.
> - **B:** "17.3% that a brand-new technology ends our industry within 25 years", with no source.
> - **C:** A new app's sign-up chance, taken from a similar app's launch in another country.

> [!check]- Answer & Why
>
> - **A: well-founded.** The physical setup fixes the chance at 1 in 1,000, even without past draws.
> - **B: indefensible.** The decimal looks precise, but nothing shown supports it over a very different number.
> - **C: contestable.** The other launch is relevant, but the country, users and competitors may differ.

> [!question] 3. Novel transfer  
> A school plans to move exams online for 2,000 students working from home. Its memo says: "Chance the exam system crashes: 1%. The seller ran 100 practice exams with 20 users each, and 1 crashed."
>
> Label the chance. Then propose at least two missing branches.

> [!check]- Answer & Why  
> The label is **not well-founded**. There is a count, but 20 users are not the same kind of case as 2,000 users at once. I would call 1% **indefensible for the full exam**, since no test came near that load. "Contestable" can be defended if you give evidence that the small tests still tell us something about the large case.
>
> Possible branches include: the system slows badly without crashing; some students lose home internet or power; logins fail at the start; exam questions leak. Good branches affect the consequence. When you add them to a tree, define them so that overlapping events are handled, for example "crashes", "stays up but is too slow to use" and "works normally".

> [!question] 4. Spiral link: trees and decision quality  
> A board rented in town instead of building by the river. No flood reached the site in the next three years. A member says, "Renting was clearly a bad decision."
>
> Does the outcome show that? Also check this proposed river node: "flood", "road cut", "dry".

> [!check]- Answer & Why  
> No. **Decision quality** depends on the reasoning and the information available at the time. **Outcome quality** is how things turned out. Three dry years do not by themselves show that renting was poor, nor that it was wise.
>
> The three branches also fail the coverage rule. A flood can cut the road, so "flood" and "road cut" overlap, and "dry" is unclear about the road. Use: water enters the building; building dry but road cut; building dry and road open.

### Retention Anchors

**Primitives**

- **Well-founded:** solid count or known setup that fits this case.
- **Contestable:** relevant evidence that supports more than one defensible number.
- **Indefensible:** no sound basis for a particular number.
- **Deep uncertainty:** the situation in which you cannot defend a number, and perhaps cannot list the branches.
- **Model error:** the stand-in differs from the world in a way that matters.

**Causal edges**

- Cases or setup → model → number → memo
- Conditions change → old cases may stop fitting → label must be checked again
- Missing branch → a possible consequence never enters the decision

**Refuted misconceptions**

- "It is printed, so it is known." Ask for the trail.
- "More decimals mean better knowledge." Precision is not evidence.
- "The worst on record is the worst possible." A record covers only the cases counted.
- "No defensible number means ignore it." Keep the branch and say what is unknown.

**The habit:** circle each chance node, ask "4% of what?", then ask "What else could happen?"
