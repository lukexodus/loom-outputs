## Why Activity Clusters

### Advance Organizer

**Where you are.** The last unit showed three different regional livelihoods: tobacco and long-distance migration in Ilocos, typhoon-exposed farming in Bicol, and Maranao trading networks alongside Marawi's recovery in Lanao. This unit asks why factories, offices and jobs pile up in some places and not others.

**Spiral link.** *Manila Is Not the Country* taught you that a national average can hide wide regional differences. Now you will explain one source of those differences.

**The problem it solves.** A bill or speech says, "We will create an economic zone here, and jobs will follow." By the end, you should be able to predict whether firms will actually come, and name what is missing.

| Word | Plain meaning |
| --- | --- |
| **Firm** | A business that makes or sells something |
| **Economic zone (ecozone)** | A marked area where registered firms get special tax and customs treatment |
| **PEZA** | Philippine Economic Zone Authority, the national agency that runs the ecozone program |
| **Locator** | A firm that sets up inside a zone |
| **Proclamation** | A formal declaration by the President |
| **Logistics** | Moving, handling and storing goods |
| **Complement** | Something a zone needs *beside it* to work, such as power or a usable port |

> [!question] Entry Prediction  
> *Amihan is an invented island province.* The President proclaims an ecozone there with generous tax breaks. Amihan has a small pier, frequent power cuts, and one ship a week to a major port. Many of its young adults work in Manila.
>
> Five years later, which is most likely?
>
> - **A.** Many factories arrive, because lower taxes mean higher profit.
> - **B.** Few factories arrive, though a business tied to a local resource might.
> - **C.** Nothing can ever work there, because it is an island.
>
> Commit to one and give your reason.

> [!check]- Answer & Why  
> **B** is the best prediction. A tax break lowers *one* cost. It does not supply electricity, move cargo or train workers. A business that needs something Amihan already has, such as its coconuts or fish, may still find the move worthwhile.
>
> **A** counts the saving but not the new costs. **C** goes too far: Cebu is on an island and is a major hub.

---

### Intuition to Formalism

#### Concrete: the corn that stayed in Mindanao

A World Bank study dated November 2002 traced farm goods out of Northern Mindanao. Traders there reported corn selling at ₱8.00 per kilo in Mindanao but ₱7.40 in Manila, so sellers no longer shipped it north. Logistics made up about 20 percent of the delivered cost in Cagayan de Oro, against about 40 percent in Manila. [openknowledge.worldbank.org](https://openknowledge.worldbank.org/server/api/core/bitstreams/d4cc7ad9-0975-58e2-ada9-301b739fc923/content)

Now picture a tomato crate. The same study put logistics at about 16 percent of delivered cost for local tomato markets and 25 percent for Luzon, before counting spoilage losses of 2 to 15 percent. [documents1.worldbank.org](https://documents1.worldbank.org/curated/en/137181468759026205/pdf/278400vol1030PH0Logistics0Study.pdf)

Follow the crate in the picture. It pays for the **haul to the road**, **truck fuel to port**, **port lifting fees**, **sea crossing fuel** and the **truck to market**. It loses value while **waiting for the ship**, and some of it ends up as **spoiled produce**.

<!-- tapestry-visual:start id=ch05.it05.v1 -->
![A tomato crate moves from an island farm by cart and truck to a pier, crosses water inside a ship, and reaches a city market on another island. Labels mark hauling, fuel, waiting, lifting fees and spoiled produce.](Attachments/ch05_it05_v1.webp)
*Every transfer between cart, truck, pier and ship adds cost, delay or damage.*
<!-- tapestry-visual:end id=ch05.it05.v1 -->

#### Representational: opening up one shipping bill

The study also itemised a 20-foot container of corn sent from Cagayan de Oro to Manila, door to door. The items below are grouped from its freight table. These are old prices, so read them for their *structure*, not as today's rates. [documents1.worldbank.org](https://documents1.worldbank.org/curated/en/137181468759026205/pdf/278400vol1030PH0Logistics0Study.pdf)

| Cost part | Pesos | Share of total |
| --- | --- | --- |
| Sea freight | 13,845 | 66.9% |
| Trucking at both ends | 5,253 | 25.4% |
| Port handling and port fees at both ends | 1,558 | 7.5% |
| Stamp and weighing | 43 | 0.2% |
| **Total** | **20,699** | **100%** |

About one third of the bill (32.9%) arises on land and at the piers. A faster ship alone would leave that third untouched.

> **Inter-island connectivity cost** is the extra money, time and risk of moving goods, people or services across water between islands.

Compare a second product from the same study. Electronics made around Cavite reached the airport in about two hours, and logistics were under 5 percent of delivered price. [documents1.worldbank.org](https://documents1.worldbank.org/curated/en/137181468759026205/pdf/278400vol1030PH0Logistics0Study.pdf)

The lesson: connectivity cost hurts most when goods are **heavy or bulky for their price**, **spoil quickly**, or **must cross water more than once** (parts in, finished goods out).

#### Why the Cavite side keeps getting more

Imagine you make electronic parts. Near Laguna, your material suppliers are a short drive away, experienced technicians already live there, and many firms share the cost of roads and port services. In Amihan you would be first, so you would have to bring or build all of that yourself.

> **Agglomeration** means firms and workers locating near each other because being close lowers their costs or raises what they can produce.

```mermaid
flowchart TD
    A[More firms and workers in one place] --> B[More suppliers nearby]
    A --> C[Larger pool of skilled workers]
    A --> D[More users to share ports, power and services]
    B --> E[Lower cost per firm]
    C --> E
    D --> E
    E -->|attracts more| A
    A --> F[Crowding: costlier land and more traffic]
    F -.->|works against| E
```

The loop feeds itself, so an early lead can widen. Crowding is the brake, and it often pushes firms to the *edge* of a cluster before it pushes them to a distant province.

Recent ecozone proclamations fit this pattern. Seven of the ten zones proclaimed from January to August 2026 were in CALABARZON. The other three were in Cebu, Iloilo and Sarangani. [context](https://context.ph/2026/11/06/calabarzon-leads-2026-ecozone-additions-46-projects-draw-p141-2b/)

#### Abstract: the invariant rule

A firm moves to a new zone only if it expects to be better off *after all costs*:

$$
\text{Net gain} = \text{savings} - \text{extra connectivity cost} - \text{cost of filling missing complements}
$$

- **Savings:** lower taxes, cheaper land or wages, closeness to a raw material.
- **Missing complements:** what the firm must buy, build or do without.
- **Decision:** if net gain is zero or negative, expect the firm to stay away.

The rule is a simplification. Real firms also weigh risk, such as typhoons or sudden policy changes, over many years.

#### Worked example: the parts maker and Amihan

*All numbers are invented, in pesos per year.* A firm in Laguna considers moving to Amihan.

| Step | What you do | Why | Result |
| --- | --- | --- | --- |
| 1 | Count savings | This is what the zone offers | +12 million |
| 2 | Count extra shipping and delay | Parts come in and products go out across water | −9 million |
| 3 | Count the generator it must run | Public power is unreliable | −5 million |
| 4 | Count training and bringing in technicians | The skills are not there yet | −4 million |
| 5 | Add them up | The firm judges the whole package | **−6 million: stays in Laguna** |

**Test the repairs one at a time.**

- Reliable power removes the 5 million generator cost. Net gain becomes −1 million. Still no.
- A better port and more sailings also cut extra shipping from 9 million to 4 million. Net gain becomes +4 million. Now the move can make sense.

One repair was not enough. Complements often work as a **package**.

**Replacement test.** Would an honest, hardworking governor, replacing a lazy one, change these numbers by character alone? No. Better leadership matters when it changes power, transport, skills or rules.

> [!question] Faded example: a coconut processor  
> A firm that turns coconuts into oil compares the same move. Savings from tax breaks are 12 million. Being next to the coconuts also **saves** 7 million in hauling. Extra shipping of the finished oil costs 5 million, a generator 4 million, and training 2 million.
>
> 1. What is the net gain?
> 2. Why can this firm come when the parts maker would not?
> 3. If typhoon damage cut the local coconut supply so that the hauling saving disappeared, what is left?

> [!check]- Answer & Why
>
> 1. $12 + 7 - 5 - 4 - 2 = +8$ million.
> 2. Its main input is already in Amihan. Processing near the farm avoids hauling raw material elsewhere, and it has less need of a nearby cluster of parts suppliers.
> 3. $8 - 7 = +1$ million. The firm is now barely ahead, so one more problem could stop it. A local resource helps only while the supply is dependable.

---

### First-Principles Mechanism and Misconceptions

#### The law already names the complements

Republic Act 7916, the Special Economic Zone Act of 1995, sets criteria for establishing new zones beyond those it first listed. PEZA evaluates a detailed feasibility and engineering study, and the President issues the proclamation. [lawphil](https://lawphil.net/statutes/repacts/ra1995/ra_7916_1995.html)

| The law looks for | Question you should ask |
| --- | --- |
| A regional growth center named in national or regional plans | Is this place already a planned hub? |
| Required infrastructure such as roads, ports and airports | Can cargo get in and out? |
| Water and electric power | Can a factory run all day? |
| Land for the zone and for worker housing | Where will firms and workers go? |
| Trainable labor nearby | Who will do the work? |
| A significant advantage over existing zones | Why here and not Laguna or Cebu? [lawphil](https://lawphil.net/statutes/repacts/ra1995/ra_7916_1995.html) |

The law also asks for a strategic location and workable controls against smuggling.

There is an important exception. An area that fails the criteria may still become a zone if it is developed only through local government or private initiative, without national financial exposure. It must still be securable and reach substantial development after five years. So a proclaimed zone is not by itself proof that the complements exist. Later laws have changed the Act's tax incentives, so check current text before relying on those. [lawphil](https://lawphil.net/statutes/repacts/ra1995/ra_7916_1995.html)

#### Misconception 1: "Declare a zone and jobs appear"

**Predict.** A 1995 law names your province as an ecozone site. Are jobs now assured?

**Refute.** The Act listed Dumaguete City and Negros Oriental among its first identified areas. A Cebu business columnist wrote in 2024 that no successful ecozone had been developed there, pointing first to the lack of infrastructure. This is one writer's assessment, but it shows why you must check what was built, not only what was named. [lawphil](https://lawphil.net/statutes/repacts/ra1995/ra_7916_1995.html)[philstar](https://philstar.com/cebu-business/2024/08/03/2375128/ecozones-locators-apprehensions)

**Repair.** A declaration changes the *legal* treatment of land. Jobs need a firm to expect a positive net gain.

#### Who can fix which part?

| Constraint | What to check for a zone |
| --- | --- |
| **Constitutional** | Art. XII states that all regions should get the best chance to develop. `[Inference]` Treat this as a policy goal needing laws and money, not an order for a zone in your town. Foreign locators also remain bound by limits on owning land. |
| **Dynastic** | Who owns the land, and do officeholders' families gain if its value rises? This is a question to verify, not an assumption of wrongdoing. |
| **Regional** | Which language communities and islands are involved, and what skills and trade links do they already have? |
| **Economic** | Do the savings exceed the connectivity and missing-complement costs? |

Authority is split. Congress holds the power of the purse for national projects. Provinces and towns can use their National Tax Allotment and other funds for local needs, but a governor alone cannot build a national power grid or run a shipping industry. **Decentralization does not automatically deliver results.** It moves some decisions and money closer, while capacity and priorities still matter.

#### Migration as a household strategy

Now look from a family's side. A Bicolano household keeps its farm, while a daughter works in Manila and a son works abroad. When a typhoon ruins the crop, not every earner is hit at once.

> **Migration as a household strategy** means a family places members in different places to raise income and spread risk.

A study of Philippine households with overseas migrants found that remittances replaced roughly 60 percent of drops in household income. Another natural experiment found that when exchange-rate changes made migrants' earnings worth more, the added money went largely into schooling and household business activity. `[Inference]` Similar family logic can apply to moves to Manila, though these findings concern overseas work and should not be copied over as measurements. [econpapers.repec.org](https://econpapers.repec.org/RePEc:oup:wbecrv:v:21:y:2007:i:2:p:219-248)[nber](https://www.nber.org/reporter/2025number1/international-migration-remittances-and-economic-development)

Money sent home supports spending there, but it is not counted in that region's product, which measures value *produced* there.

#### Misconception 2: "Leaving for Manila means not valuing home"

**Predict.** A nurse from Ilocos moves to Manila. What does this tell you about her loyalty?

**Refute.** By itself, nothing. Moving can be the way she pays for a sibling's schooling or repairs the family house.

**Repair.** Ask what jobs and risks her household faced, and where the money and family ties still go.

**Two boundary conditions.** Not every move is a shared family plan: some people move for study or safety, or to get away. And migration can feed agglomeration: workers who move to a hub deepen its labor pool and may thin the skills available at home.

The Constitution also protects the liberty to choose and change residence, within limits set by law, and the right to travel (Art. III, Sec. 6). A policy to spread jobs should improve people's options, not simply order them to stay.

---

### Contrasting Cases

| Case | What draws activity | Main lesson |
| --- | --- | --- |
| **Cavite–Laguna electronics** | Suppliers, workers, access to Manila's airport and ports | A cluster reinforces itself |
| **Cebu–Mactan** | A second hub with its own workers, port and international airport | An island can be well connected |
| **Bukidnon pineapple** | Plantation land, large processing operations, shipping through Cagayan de Oro | A local resource plus organised logistics can work far from Manila |
| **Non-example: several mines beside one ore deposit** | The ore is there | Being side by side is not enough to show agglomeration; ask whether closeness itself lowers costs [documents1.worldbank.org](https://documents1.worldbank.org/curated/en/137181468759026205/pdf/278400vol1030PH0Logistics0Study.pdf) |

Services sent over the internet, such as call center work, depend less on cargo ports. They still need reliable power, connections and trained people.

A zone can also exist and yet stay cut off from local suppliers. A PIDS paper argued that benefits are greatest when zones are integrated into the local economy rather than run as enclaves. [pids](https://pids.gov.ph/details/ecozones-seen-as-distribution-hubs)

---

### Exit Check (Unassisted Production)

Answer before opening each block.

> [!question] 1. Mechanism recall  
> Explain why a successful cluster can keep attracting firms, and why a tax break may fail to start a new one.

> [!check]- Answer & Why  
> Nearby firms support suppliers, skilled workers and shared services. These lower costs, which attracts more firms. A new zone begins without that loop. Its tax saving may be smaller than the extra cost of shipping, power, training and missing suppliers. Crowding can weaken an old cluster, but that does not automatically make a distant site the next choice.

> [!question] 2. Discrimination  
> Name the main idea in each.
>
> - (a) A garment supplier moves beside its buyers because trained sewers and repair shops are already there.
> - (b) Fish spoils while waiting for a ship to another island.
> - (c) One sibling farms at home while another works in Cebu, so the family has two income sources.

> [!check]- Answer & Why
>
> - (a) **Agglomeration:** closeness to others lowers costs.
> - (b) **Inter-island connectivity cost:** the water crossing adds delay and loss.
> - (c) **Migration as a household strategy:** income risk is spread across places.

> [!question] 3. Novel transfer: a real proposal  
> In December 2026, news reporting said PEZA was eyeing an initial 4,000 hectares of the Iwahig penal colony in Palawan for possible ecozone development, and that government-led zones could offer cheaper land rates. Palawan Island is also on the 1995 Act's initial list.  
> [context](https://context.ph/2026/12/09/peza-earmarks-p3b-to-develop-five-public-ecozones/)  
> What would you predict, what would you check, and what evidence would change your mind?

> [!check]- Answer & Why  
> **A defensible conditional prediction:** cheap land alone will probably not attract many firms that depend on outside parts and markets. Firms using local resources are more plausible early candidates.
>
> **Check:** power and water; port capacity and sailing frequency; roads; trained workers and housing; which firms have a reason to be there; who pays for each missing item; and who must approve land use, including effects on current occupants and the environment.
>
> **Binding constraint:** you cannot name it from these facts. It could be power, shipping, land readiness or lack of a suitable firm. Saying so is better than guessing.
>
> **Evidence that would change the forecast:** firm commitments from several locators, funded and scheduled port and power works, or data showing shipping costs low enough for their products.
>
> This is a proposal under study, so these are questions to investigate, not findings about Palawan.

> [!question] 4. Spiral link: *Manila Is Not the Country*  
> A government spokesperson reported that 43 of 46 ecozones approved in this administration are outside the capital. Does this show that new activity is evenly spread across the country? [context](https://context.ph/2026/11/06/calabarzon-leads-2026-ecozone-additions-46-projects-draw-p141-2b/)

> [!check]- Answer & Why  
> No. "Outside Metro Manila" includes neighbouring CALABARZON, part of the Manila-centred industrial belt. The same report gives 29 zones in Luzon, 12 in the Visayas and 5 in Mindanao. A count of zones also does not show how many firms operate or how many people they employ. Manila versus "everywhere else" is too coarse a comparison. [context](https://context.ph/2026/11/06/calabarzon-leads-2026-ecozone-additions-46-projects-draw-p141-2b/)

---

### Retention Anchors

**Three ideas**

- **Agglomeration:** closeness lowers costs or raises output, which draws more firms and workers.
- **Inter-island connectivity cost:** water adds money, time, handling and risk.
- **Migration as a household strategy:** families spread earners to raise income and reduce risk.

**Causal edges**

- Existing cluster → suppliers, skills and services → lower costs → more firms
- Poor connections → higher cost and delay → smaller net gain
- Job gaps and risk → some members move → money flows home
- Tax break **plus** enough complements → a firm *may* come

**Refuted**

- ~~Declaring a zone creates jobs.~~ Firms must expect a gain after all costs.
- ~~Moving to Manila means rejecting home.~~ Moving may be how someone supports it.
- ~~Island location dooms a province.~~ Connections, resources and capabilities matter.

**One question to carry:** *Which firm would come, why here, and what must exist beside the zone first?*
