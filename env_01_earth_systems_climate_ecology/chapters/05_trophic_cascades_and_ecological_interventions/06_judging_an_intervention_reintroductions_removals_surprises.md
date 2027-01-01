## Judging an Intervention: Reintroductions, Removals, Surprises

### Advance Organizer

**Where you are:** Chapter 5 is about effects that travel through food chains. You have traced them and coded them, and now you will judge claims about them.

**What you bring:**

- **Linked populations:** each population is a stock, and a change in one alters the inflows or outflows of another, sometimes after a delay.
- **Who is in control:** top-down control comes from the eaters, bottom-up control comes from supplies such as water and nutrients, and a keystone species has an outsized effect.

**The problem this solves:** someone says, "We added (or removed) a species, then the ecosystem changed, so we caused it." You need to work out what else the action could set off, and whether the evidence shows cause or only timing.

> [!question] Entry Prediction  
> Wolves were wiped out in Yellowstone National Park (USA) by the 1920s. Elk then **browsed** (ate the shoots and twigs of) streamside willow shrubs very heavily. Beavers, which depend on willow, largely disappeared from many small streams. Wolves were brought back in 1995–96.
>
> About two decades later, what would you expect of the willows on those small streams?
>
> - **A.** Tall again almost everywhere
> - **B.** Still short everywhere
> - **C.** Recovery that varies, depending on something besides wolves
>
> Commit to one and write down your reason.

> [!check]- Answer & Why  
> **C** fits best. Some willows grew taller, but many stayed short. Fewer bites help only if the plant has what it needs to grow, especially water. Choosing A assumes that putting the wolf back runs history backwards. Choosing B assumes that the wolf's return changed nothing.

### Concrete-to-Abstract Model

#### Start with a chain you know

In the otter case, fewer otters meant more urchins, and more urchins meant less kelp. An action has a **first-order effect** on whatever it touches directly. It then has **second-order effects**: changes that follow from that first change, and from how the rest of the system reacts to it. (Here "second-order" covers all the later links, including third and fourth.)

| Order | Wolf reintroduction: the proposed chain |
| --- | --- |
| Action | Put wolves back |
| First-order | Wolves kill elk |
| Second-order | Elk browse willow less |
| Further on | Willows grow, beavers return, dams hold water, streams change |

This chain became famous as "wolves changed the rivers." Every arrow in it has to hold for the last claim to be true.

#### Why the stream may not rewind

The **water table** is the level below which the ground is soaked with water. Beaver dams slow a stream and keep that level high, within reach of willow roots. When dams are abandoned and break, faster water can cut the stream bed deeper. The water table then drops with it.

<!-- tapestry-visual:start id=ch05.it06.v1 -->
![Two stream cross-sections. With a beaver dam, the water table is high and willow roots reach it. Without one, the stream bed is deeper and the water table lies below the roots.](Attachments/ch05_it06_v1.webp)
*Losing the dams can lower the water table, so the old growing conditions do not return by themselves.*
<!-- tapestry-visual:end id=ch05.it06.v1 -->

Now write willow height as a stock: **change in height = new growth − height bitten off**. These numbers are invented to show the logic, and each willow starts at 60 cm.

| Situation | Growth per year | Bitten off per year | Height after 10 years |
| --- | --- | --- | --- |
| Heavy browsing, low water | 25 cm | 25 cm | $60 + 0 \times 10 = 60$ cm |
| Less browsing, low water | 25 cm | 15 cm | $60 + 10 \times 10 = 160$ cm |
| Less browsing, high water | 40 cm | 15 cm | $60 + 25 \times 10 = 310$ cm |

Easing the outflow (bites) is top-down. Raising the inflow (growth) is bottom-up. The wolf acts mainly on the first, while the lost dams limit the second.

#### The structure

Solid arrows show the famous chain and its loop. Dashed arrows show other things acting on the same links.

```mermaid
graph TD
    W["Wolves return"] -->|"reduce"| E["Elk numbers and browsing"]
    H["Human hunting of elk"] -.->|"reduces"| E
    P["Cougars and grizzly bears"] -.->|"reduce"| E
    C["Drought and hard winters"] -.->|"affect"| E
    E -->|"holds down"| Wi["Willow height"]
    Bi["Bison browsing"] -.->|"holds down"| Wi
    Wi -->|"supports"| Bv["Beavers and dams"]
    Bv -->|"raise"| WT["Water table"]
    WT -->|"helps growth of"| Wi
```

Follow the loop of willow, beaver, water and willow. It is a **reinforcing feedback**, and it can run either way. Few willows means few beavers, which means low water, which means few willows.

**The rule to keep:** an intervention pushes on particular arrows, and the system answers with the stocks and loops it has **now**, which may differ from those it had when the damage began.

### Cause, Coincidence and Rivals

Two things happening in the same years is a **coincidence** until something more connects them. **Causal evidence** is an observation that would come out differently if the proposed cause were not doing the work.

| Evidence offered | What it can tell you |
| --- | --- |
| "B happened after A" | A could be the cause, and so could anything else from those years |
| Each link in the chain was measured | The proposed route is plausible, or it breaks somewhere |
| Rivals predict something different, and the data disagree with them | Those rivals lose ground |
| Someone changed one thing on purpose and left other plots untouched | Much stronger evidence about that one thing |

A **competing explanation** is another cause that could produce the same observation. Rivals are not always either-or. Several can act together, so the real question is often how much each contributes.

#### What the evidence says here

**The experiment.** Researchers in Yellowstone used fences to reduce browsing and built imitation beaver dams to add water. Over 20 years, willows reached the heights expected of a restored community only where they had both. [phys](https://phys.org/news/2024-02-apex-predators-quick-ecosystems-year.html)[scribd](https://www.scribd.com/document/944278967/Hobbs-et-al-2024)

**The bold claim.** A 2025 paper by Ripple and colleagues reported about a 1,500 percent rise in willow crown volume (the space filled by a shrub's leafy top). A 1,500% rise means 16 times the starting amount. [scienceblog](https://scienceblog.com/m-yellowstone-wolves-change-rivers-trophic-cascade-debate/)

**The challenge.** Other scientists argued that the method was flawed. Their objections included a circular volume calculation and leaving out causes such as human hunting. The circularity charge is that volume was calculated from height, so the calculation could look strong without showing real growth. Ripple stands by the original conclusion. [digitalcommons.usu.edu](https://digitalcommons.usu.edu/aspen_bib/8115)[yahoo](https://www.yahoo.com/news/articles/did-reintroducing-wolves-yellowstone-really-163500045.html)

So the dispute is mainly about **how strong** the cascade is and **which causes** deserve the credit. One of the critics, Daniel MacNulty, says scientists widely agree that some cascade exists. [yahoo](https://www.yahoo.com/news/articles/did-reintroducing-wolves-yellowstone-really-163500045.html)

### Worked → Faded Practice + Misconception Repair

Use four moves on any intervention claim:

1. **Trace** the first-order and second-order effects.
2. **List** the competing explanations.
3. **Separate** them by finding where their predictions differ.
4. **Judge** it as supported, overstated or unverifiable, and request the missing evidence.

#### Worked example: "Bringing back wolves restored the willows"

**Move 1, trace.** Wolves → fewer elk bites → taller willows → beavers → higher water → still taller willows.  
*Why:* writing each link shows what has to be true. A break at any link stops the effects beyond it.

**Move 2, list rivals.** Hunting, cougars and bears could explain fewer elk. Changes in water supply could explain where willows grew. Bison could explain where they did not, since bison became abundant as elk declined.  
*Why:* if another cause also lowered elk numbers, the wolf cannot take all the credit. [nrel.colostate.edu](https://www.nrel.colostate.edu/category/investigators/n-thompson-hobbs)

**Move 3, separate.** Here is an invented result from a four-plot version of the fence-and-dam experiment. The values are willow heights after 20 years, and "restored" means at least 200 cm.

|  | No dam | Dam |
| --- | --- | --- |
| **No fence** | 90 cm | 120 cm |
| **Fence** | 150 cm | 260 cm |

The untouched plot (90 cm) is our counterfactual, the world with neither change.

- Fence alone adds $150 - 90 = 60$ cm.
- Dam alone adds $120 - 90 = 30$ cm.
- Both together add $260 - 90 = 170$ cm, more than $60 + 30 = 90$ cm.

*Why:* changing things on purpose shows what each one does. Here they help each other, and only the combination passes 200 cm.

Notice the limit. Wolves were present around **all four** plots. The experiment tests whether conditions after their return were enough. It does not measure what Yellowstone would look like with no wolves.

**Move 4, judge.** "Wolves restored the willows" is **overstated** for these small streams. A defensible version is: "Wolf return is one of several influences, and willow recovery also depends on water." The evidence request is for estimates of how much each predator and human hunting contributed to the elk decline, plus willow and water-table measurements from the same places.

#### Faded practice: a removal with a surprise

Macquarie Island lies between Australia and Antarctica. People had introduced both cats and rabbits. Cats ate rabbits and also seabirds. A rabbit disease, the Myxoma virus, was deliberately released to hold rabbit numbers down.

To protect seabirds, managers removed the cats. The last one was killed in 2000, after which rabbit numbers climbed and badly damaged the vegetation. Releases of the virus had also been reduced, and plants had been recovering for years, giving rabbits more food. [eurekalert](https://www.eurekalert.org/news-releases/519017)

> [!question] Complete moves 2–4  
> Move 1 is done for you: cats removed → fewer rabbits eaten → more rabbits → less vegetation.
>
> Judge the claim "**Removing the cats alone caused the damage**."
>
> 2. Name two competing explanations for the rabbit increase.
> 3. Name one observation that would help separate them from cat removal.
> 4. Give a verdict.

> [!check]- Answer & Why  
> **Rivals:** fewer virus releases, and more food from recovered plants. Weather is another. Critics of the cat-only account proposed that these acted together with release from cat predation.  
> [zoology.ubc.ca](https://www.zoology.ubc.ca/~krebs/papers/243.pdf)  
> **Separating observation:** when did rabbits start increasing? A rise that began while cats were still common could not be explained by the cats' absence. Records of rabbit numbers in years with different virus releases would also help.
>
> **Verdict:** "cats alone" is **overstated**. This does not clear cat removal of any role. The original researchers maintained that cats had been holding rabbits down from the top. The damage was real, and the open question is how to divide the cause.  
> [zoology.ubc.ca](https://www.zoology.ubc.ca/~krebs/papers/243-reply.pdf)  
> **Why it matters:** removing one introduced species can release another. A plan should ask in advance what the removed animal was holding down.

#### Misconception repair

**"Restoring a lost predator rewinds the ecosystem."**  
It restores one player. It does not automatically refill lost stocks, raise a fallen water table or remove newer pressures. Reversal can happen, but you have to show it. Ask: *what changed while the predator was gone, and is that change now holding itself in place?*

**"A vivid cascade story is settled science."**  
A story is vivid when you can picture it. A claim is well supported when it survives tests against its rivals. A long, smooth chain can feel convincing even though each extra arrow is one more thing that must be true. Avoid the opposite mistake too: "the strength is disputed" does **not** mean "wolves had no effect."

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In three or four sentences, explain why removing the original cause of damage may not undo the damage. Use *stock* or *inflow*, and *reinforcing feedback*.

> [!check]- Answer & Why  
> **Model answer:** While the predator was absent, heavy browsing shrank the willow stock and beavers were lost, so the water table fell. A reinforcing feedback then linked few willows, few beavers and low water. Bringing the predator back may reduce the outflow from browsing, but willow inflow stays small while water is scarce. The stock can therefore recover slowly, partly or not at all.
>
> **Why this works:** it names what still limits the system. "Ecosystems are complicated" would be true but would predict nothing.

> [!question] 2. A new case  
> A group removes introduced foxes from an island. Seabird nests number 500 that year and 700 three years later. The group says, "Fox removal caused a 40% increase."
>
> You also learn that these birds first breed at about age 5, the small fish they eat were unusually plentiful during those three years, and introduced rats remain on the island.
>
> (a) Can chicks hatched after the removal explain the new nests?  
> (b) Give one competing explanation and one possible unwanted second-order effect.  
> (c) Give a verdict and an evidence request.

> [!check]- Answer & Why  
> **(a)** No. Those chicks are at most about 3 years old, below breeding age. The extra nests must come from birds already alive: more of them surviving, arriving or choosing to breed.
>
> **(b)** *Rival:* plentiful fish let more adults breed. *Second-order risk:* if foxes had been eating rats, rats may increase and eat more eggs and chicks. That could show up in nest counts years later.
>
> **(c)** The arithmetic is right, since $(700-500)/500 = 40\%$. The causal claim is **unverifiable** from this information. Request evidence that foxes had been killing adults or destroying nests, records of adult survival, records of how nesting varied with fish supply, and rat numbers.
>
> Fox removal may well have helped. A correct percent change still does not show what produced it.

### Retention Anchors

**Core primitives**

- **Second-order effects:** what follows from the first change, including how the system reacts.
- **Causal evidence:** observations that would differ if the proposed cause were not acting.
- **Competing explanations:** other causes of the same observation, which may act together.

**Causal edges**

- Predator → prey → plants: the cascade an intervention hopes to restart.
- Willows → beavers → water table → willows: a feedback that can sustain recovery or decline.
- Removing a predator, even an introduced one → possible release of its prey.

**Boundary conditions**

- Fewer bites help most when water and other supplies allow growth.
- An experiment answers only the question its changes test.
- A disputed effect size is not the same as no effect.
- Verdict words: **supported, overstated, unverifiable**, each with an evidence request where something is missing.
