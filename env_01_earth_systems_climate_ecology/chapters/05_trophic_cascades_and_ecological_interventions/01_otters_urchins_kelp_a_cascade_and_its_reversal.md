## Otters, Urchins, Kelp: A Cascade and Its Reversal

### Advance Organizer

**Where this fits:** Chapter 5 of 9, on chain reactions in nature and deliberate interventions in them.

**The problem it solves:** A plan says "we will only remove (or restore) one animal." You need to predict what else changes, including things that animal never touches.

**Two tools you already have:**

- **Ledger rule:** change in a stock = inflows − outflows.
- **Loops:** a reinforcing loop pushes a change further, and a balancing loop pushes back.

**Words for this unit:**

- **Ecosystem:** the living things in a place, together with their physical surroundings.
- **Kelp:** a large brown seaweed that can form underwater forests.
- **Sea urchin:** a slow, spiny animal that **grazes** (eats) seaweed.
- **Sea otter:** a sea mammal that eats urchins, among other animals.
- **Predator** and **prey:** the eater and the eaten.

> [!question] Entry Prediction  
> Sea otters eat urchins. They do not eat kelp. Hunters remove the otters from a coast. What happens to the kelp: more, less, or no change? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Usually less.** Fewer otters means fewer urchins get eaten. More urchins means more kelp gets eaten. The otter changes the kelp without ever touching it. "Usually" matters, and you will see when this fails.

---

### Intuition to Formalism

#### 1. Concrete: two seabeds

Picture the same rocky coast twice.

With otters, tall kelp fills the water, and the few urchins mostly stay tucked in cracks. Without otters, urchins can cover the floor and the kelp is gone. This stripped seabed is called an **urchin barren**: bare-looking rock, often with a thin pink crust, and many urchins.

<!-- tapestry-visual:start id=ch05.it01.v1 -->
![Side-by-side seabeds. With a sea otter present there is tall kelp, a few hidden urchins and small fish. With otters gone, many urchins cover bare rock and the kelp is missing.](Attachments/ch05_it01_v1.webp)
*Same rock, two states: kelp forest with otters, urchin barren without them.*
<!-- tapestry-visual:end id=ch05.it01.v1 -->

#### 2. Representational: draw the links

Each arrow carries a sign:

- **(−)** means more of the first gives less of the second (eating).
- **(+)** means more of the first gives more of the second (food supply or shelter).

Now follow a change along the arrows. A **(−)** arrow flips the direction. A **(+)** arrow keeps it.

| Start | 1 link: urchins | 2 links: kelp | 3 links: kelp fish |
| --- | --- | --- | --- |
| Otters **lost** ↓ | ↑ (flip) | ↓ (flip) | ↓ (keep) |
| Otters **return** ↑ | ↓ (flip) | ↑ (flip) | ↑ (keep) |

#### 3. The balance sheet: why kelp changes

Kelp on one square metre of seabed is a **stock**. Urchin grazing is one of its **outflows**. These numbers are invented to keep the arithmetic clear.

**Worked example.** The patch starts with 12 kg of kelp per m².

| Yearly flow (kg per m²) | Otters present | Otters gone |
| --- | --- | --- |
| Growth (in) | 8 | 8 |
| Storms and wear (out) | 6 | 6 |
| Urchin grazing (out) | 2 | 10 |
| **Change = in − out** | **0** | **−8** |
| Stock after one year | 12 | 4 |

1. **With otters:** $8 - 6 - 2 = 0$. The kelp is still being eaten and replaced, but the stock holds steady.
2. **Without otters:** only the grazing line changes, because urchins multiply or feed more openly.
3. **Result:** $8 - 6 - 10 = -8$, so the stock falls from 12 to 4, a change of about −67%.
4. **Limit of the sketch:** do not repeat −8 next year. A stock cannot go below zero, and growth and losses change as the kelp thins.

> [!question] Faded Example: your turn  
> Otters return to a thinned patch holding 4 kg per m². This year growth is 5, storm loss is 3, and urchin grazing has dropped to 1.  
> (a) Which way did the otters push urchins, kelp, and kelp fish?  
> (b) Find the change and the new stock.  
> (c) Is the gain as fast as the loss in the worked example?

> [!check]- Answer & Why  
> (a) Urchins ↓, kelp ↑, fish ↑. There are two (−) flips and then one (+) keep.  
> (b) $5 - 3 - 1 = +1$ kg per m², giving 5 kg per m².  
> (c) No: +1 per year against −8. Reversing the direction of the arrows does not mean the return runs at the same speed. Lower grazing only opens the door, and the kelp still has to grow.

#### 4. Abstract: the rule and its three names

- A **predator–prey link** is one animal eating another. It works both ways: more predators push prey down (−), and more prey means more food for predators (+).
- An **indirect effect** is a change passed through at least one go-between. Otter → kelp is one, with urchins as the go-between.
- A **trophic cascade** is a chain of indirect effects that starts with a predator and passes down through feeding links. *Trophic* means "to do with feeding." The kelp-to-fish shelter link carries the consequences one step further.

**The rule:** start with the predator's direction of change, flip it at every (−) link, and keep it at every (+) link.

The rule gives **direction**. It does not give size or timing.

---

### First-Principles Mechanism & Misconceptions

#### Misconception 1: "A species affects only what it eats and what eats it"

> [!question] Predict  
> A report says: "Otters eat no kelp, so otter numbers are irrelevant to kelp." What is wrong with the reasoning?

> [!check]- Answer & Why  
> It checks only for a **direct** link. Otters control part of the urchin numbers, and urchins control part of the kelp's outflow. A missing arrow from otter to kelp does not mean a missing path.

**Refute:** In southeast Alaska, after otters returned, surveys found a 99% fall in urchin biomass density and a rise of more than 99% in kelp density across the region. (**Biomass** is the total mass of living material.) [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC8767212)

**Repair:** Ask "what does this species change, and what does *that* change?" Keep going while the links stay strong.

#### Misconception 2: "Bring the predator back and everything snaps back"

The next example comes from Australia, with a different urchin species and no otters. Researchers changed urchin numbers themselves.

> [!question] Predict  
> In that experiment, kelp was completely stripped at 8 or more urchins per m². You visit a patch with 6 urchins per m². Will you find kelp or a barren?

> [!check]- Answer & Why  
> **Either one, depending on the patch's history.** A kelp bed that has not reached 8 can still hold on. A barren needs urchins pushed down to 4 or fewer before kelp recovers, so at 6 it stays bare.

In that study, 8 or more urchins per m² led to complete overgrazing, while kelp recovered only at 4 or fewer. The road back is different from the road out. A wider review of 13 reef systems found that the collapse and recovery thresholds differ by roughly tenfold in urchin biomass. [doaj](https://doaj.org/article/6afcfc2305f944aab7788c7dcd956435)[agris.fao.org](https://agris.fao.org/search/en/providers/122672/records/671224c67f591113e2a47e25)

**Why does a barren hold on?**

- **Urchins do not simply die off.** After the kelp is gone, they grow more slowly and switch to poorer food such as crusts and microscopic algae. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC4247405)
- **Young kelp gets eaten early.** Many hungry urchins remain to graze each new sprout.
- **A feeding habit feeds a loop.** In a healthy forest, falling kelp scraps let urchins wait in cracks. When scraps run short, they come out and roam.

This reinforcing loop also runs the other way: more kelp, more scraps, less roaming, more kelp. So **each state can hold itself in place**.

**Repair:** A predator's return predicts which way the system is *pushed*. Whether it gets all the way back is a separate question.

#### Boundary conditions: when the arrows mislead

- **A weak link weakens everything after it.** Otters rarely eat urchins under about 15–20 mm across, so a flood of young urchins can slip past them. [pubs.usgs.gov](https://pubs.usgs.gov/publication/1007935)
- **Other flows share the ledger.** Storms, warm water, or disease can change kelp or urchins with no help from otters.
- **One event is not a trend.** A single winter storm that strips kelp is weather. It is not evidence of a climate trend, and it is not a cascade.

---

### Contrasting Cases

**Case A, return (southeast and Aleutian Alaska).** As otters spread, urchin biomass fell by nearly 100% in southeast Alaska but by 50% in the Aleutian Islands. Kelp rose sharply in the first region, and much less and more slowly in the Aleutians. [pubs.usgs.gov](https://pubs.usgs.gov/publication/1007935)

**Case B, loss (Aleutians, 1990s).** At Adak Island, otters declined steeply, and urchin biomass rose eight-fold over ten years, while kelp density fell to about one twelfth. The researchers judged killer whales eating more otters to be the likely cause. That adds a link above the otter. Why the whales changed diet is still debated. [1998 Estes et al Science +2](https://werc.ucsc.edu/Estes/Estes%20Publications/1998%20Estes%20et%20al%20Science.pdf)

**Non-example (Prince William Sound, Alaska).** Otter numbers were reduced in an oil-spill area, yet researchers found no change in kelp abundance. A predator declined, but no cascade to kelp appeared. [library.unt.edu](https://webarchive.library.unt.edu/eot2008/20090507014454/http://alaska.usgs.gov/staff/biology/pdfs/Dean_Bodkin_Jewett_Monson_Jung_2000.pdf)

| Case | Predator change | Did the chain carry to kelp? | Lesson |
| --- | --- | --- | --- |
| Southeast Alaska | Otters return | Yes, strongly | Direction as predicted |
| Aleutian return | Otters return | Yes, weakly and slowly | Size and speed vary |
| Aleutian loss | Otters decline | Yes, strongly | Chains can have more links |
| Prince William Sound | Otters reduced | No change seen | Check that each link actually moved |

#### A flawed impact assessment

This excerpt is invented:

> "Removing most otters will protect a shellfish harvest. Effects are limited to otters and shellfish. Kelp is excluded because otters do not eat it."

- **Problem:** the study boundary stops at direct feeding links.
- **Verdict:** the claim of limited effects is **unverifiable** as written, and the reason given for excluding kelp is wrong.
- **Evidence request:** urchin numbers and sizes, how many urchins otters eat there, current kelp cover, and whether nearby barrens have recovered.

---

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> Explain how losing otters reduces kelp. Name the go-between and the ledger flow that changes.

> [!check]- Answer & Why  
> With fewer otters, fewer urchins are eaten, so urchins increase or feed more openly. **Urchins** are the go-between. The **grazing outflow** from the kelp stock grows. When outflows exceed inflow, the stock falls.

> [!question] 2. Discrimination  
> Which one is a trophic cascade?  
> (a) A storm tears out kelp, and kelp fish decline.  
> (b) Wolves are removed, deer increase, and young trees decline.  
> (c) An otter eats more urchins, and urchins decline.

> [!check]- Answer & Why  
> **(b).** It starts with a predator and passes down two feeding links. (a) has a knock-on effect on fish, but it starts with physical damage and not a predator. (c) is a single direct predator–prey link with no go-between.

> [!question] 3. Novel transfer  
> In a lake, pike eat small fish. Small fish eat water fleas (tiny swimming animals). Water fleas eat algae floating in the water. All the pike are removed. Predict all three changes, then name one reason the last one might not happen.

> [!check]- Answer & Why  
> Small fish ↑, water fleas ↓, algae ↑, so the water likely turns greener. Each eating link flips the direction. The last change might fail if water fleas were already scarce, or if something else, such as low light, held the algae back. Direction follows from the arrows only when the links are strong.

> [!question] 4. Intervention and offset claim  
> "Releasing otters will restore our kelp and guarantee removal of 10,000 tonnes of CO₂ in ten years." Give a verdict and two evidence requests.

> [!check]- Answer & Why  
> **Overstated.** "Restore" and "guarantee" go beyond what the arrows show.
>
> - A barren may resist recovery, and recovery speed varies.
> - More living kelp is not the same as net removal. You need the difference from the counterfactual (the same coast without the release), and how much carbon stays out of the air, and for how long.
> - Storms, warm water, or otter losses can reverse the gain.
>
> Useful requests: urchin density and size now, recovery records from similar coasts, the baseline without release, and measurements of where the kelp's carbon ends up.

> [!question] 5. Spiral link  
> A kelp patch gains 7 kg per m² a year from growth, loses 4 to storms, and loses 9 to grazing. It holds 10 kg per m². Find the stock after one year. Then say which kind of loop makes further loss more likely.

> [!check]- Answer & Why  
> $10 + 7 - 4 - 9 = 4$ kg per m². A **reinforcing** loop: less kelp means fewer scraps, so urchins roam and remove still more kelp.

---

### Retention Anchors

**Primitives**

- **Predator–prey link:** predator pushes prey down, and prey supplies the predator.
- **Indirect effect:** change passed through a go-between.
- **Trophic cascade:** a predator's change carried down through feeding links.

**Causal edges**

- Otters **(−)** urchins **(−)** kelp **(+)** kelp fish.
- Flip at each (−), keep at each (+).
- Grazing is an outflow in the kelp ledger.

**Refuted**

- "A species affects only what it eats and what eats it." Effects travel along paths.
- "Put the predator back and it snaps back." The way back can need a much lower urchin level, and it can be slow.
- "The arrows tell you how much." They tell you which way, if the links hold.
