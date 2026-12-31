## What a Factory Faces: Power, Ownership, and Policy Tools

### Advance Organizer

**Where this fits.** You have seen that manufacturing's share of the economy shrank early, while growth came from services and remittances (ch07.it03). You have also seen that Article XII limits foreign ownership of land and certain enterprises (ch02.it05). This unit zooms in on one proposed factory. Next, you will diagnose a whole agrarian or industrial bill.

**The problem it solves.** A politician says, "We will build a nickel processing industry," or "We will make semiconductors." Your job is to answer two questions:

1. What stops this **first**?
2. Which government action changes **that** thing?

**Three new ideas**

| Idea | Plain meaning |
| --- | --- |
| **Input costs** | What a factory pays to make and move its product. This unit focuses on electricity and **logistics** (transport, storage, port handling). |
| **Foreign-ownership rules** | How much of a given business or asset a non-Filipino may own. |
| **Industrial policy tools** | Deliberate government actions to grow a chosen industry: tax **incentives** (tax breaks), special **zones**, government **procurement** (buying), and **skills** training. |

> [!question] Entry Prediction  
> A company plans a factory that uses a great deal of electricity. The Philippines offers several years with **no income tax** (an *income tax holiday*). A rival country offers no holiday, but its electricity is much cheaper.
>
> Where will the company probably build? Write down your choice and one reason.

> [!check]- Answer & Why  
> It **depends on the size of the two effects**, and the holiday can easily lose. A holiday removes tax on *profit*. Expensive power shrinks the profit itself. Zero tax on a small profit can leave less money than normal tax on a large one.
>
> If you chose "the Philippines, because it is tax-free", check the worked example below.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one factory, two sites

The electricity prices here are reported figures. The Department of Energy's August 2026 comparison of industrial rates, as quoted by the Senate President, put the Philippines at ₱10.03 per kilowatt-hour and Malaysia at ₱7.35. A **kilowatt-hour (kWh)** is the unit of electricity you are billed for. [philstar](https://www.philstar.com/opinion/2026/11/12/2569494/economy-bbms-record-vs-past-presidents)

**Everything else is invented for practice:**

- The factory uses 100 million kWh a year.
- It sells ₱3,000 million of goods a year.
- All other costs are ₱1,700 million at either site.
- Site A is in the Philippines, with a tax holiday.
- Site B pays the Malaysian power price and a made-up 25% tax. This is not Malaysia's actual tax rule.

| Step (₱ million per year) | Site A | Site B | Why this step |
| --- | --- | --- | --- |
| Sales | 3,000 | 3,000 | Same product, same buyers |
| Other costs | 1,700 | 1,700 | Held equal to isolate power |
| Electricity | 1,003 | 735 | 100 million kWh × price |
| Profit before tax | 297 | 565 | Sales minus all costs |
| Income tax | 0 | 141.25 | Holiday versus 25% |
| **Profit kept** | **297** | **423.75** | What the investor compares |

Site B wins by ₱126.75 million a year, even though Site A pays no income tax.

**How high would Site B's tax have to be for a tie?**

$$
565(1-t) = 297 \quad\Rightarrow\quad t = 1 - \frac{297}{565} \approx 0.47
$$

Site B would need a tax of about 47%.

> [!question] Your turn (faded step)  
> Keep Site A's tax holiday. What electricity price $p$ would let Site A keep the same ₱423.75 million as Site B? Start from $3000 - 1700 - 100p = 423.75$.

> [!check]- Answer & Why
>
> $$
> 100p = 1300 - 423.75 = 876.25 \quad\Rightarrow\quad p \approx 8.76
> $$
>
> Site A needs power at about **₱8.76 per kWh**, a cut of about ₱1.27. This tells a lawmaker how large a change the power-side tool must deliver. The holiday is already at its maximum effect, because the tax cannot go below zero.

#### A second tool on the same factory

The CREATE MORE Act (RA 12066) lets registered firms on its "enhanced deductions" option claim an extra 100% of power expenses as a deduction, up from 50%. A **deduction** is an amount subtracted from profit before tax is computed. These firms pay a 20% corporate income tax rate instead of 25%. [dof](https://www.dof.gov.ph/recto-create-more-law-is-a-win-win-for-both-businesses-and-the-filipino-people/)[Bloomberg](https://www.bloomberg.com/news/articles/2024-11-11/philippines-cuts-corporate-income-tax-rate-to-woo-investors)

Apply it to Site A, ignoring carry-over of losses to later years and all other deductions:

- **Without the extra deduction:** tax is 20% × 297 = ₱59.4 million.
- **With it:** the extra ₱1,003 million is larger than the ₱297 million profit, so tax falls to zero.
- **Actual value:** ₱59.4 million, not 20% × 1,003 = ₱200.6 million.
- **Result:** Site A keeps ₱297 million and still trails Site B.

A tax deduction is worth, at most, the tax you would otherwise have paid.

#### Representational: the four checks

```mermaid
flowchart TD
    P["Proposal: build industry X"] --> G1{"1. LAW: may this investor hold this asset?"}
    G1 -- "No" --> C1["Ownership constraint: lease, partner, or change the law"]
    G1 -- "Yes" --> G2{"2. COST: can it make and ship as cheaply as rival sites?"}
    G2 -- "No" --> C2["Input-cost constraint: act on power or transport"]
    G2 -- "Yes" --> G3{"3. CAPABILITY: enough trained people and suppliers?"}
    G3 -- "No" --> C3["Capability constraint: skills, supplier base, zones"]
    G3 -- "Yes" --> G4{"4. PAYOFF: is there a buyer and enough return?"}
    G4 -- "No steady buyer" --> C4["Demand constraint: procurement may help"]
    G4 -- "Close contest between sites" --> C5["Return constraint: incentives may help"]
    G4 -- "Yes" --> I["Investment is plausible"]
```

This is a **checking order**. A real project can fail several checks at once.

#### Abstract: the invariant rule

> **A tool helps only if it changes the binding constraint.** Name the constraint that stops the project first. Then name the exact quantity the tool moves. If they do not match, the tool misses.

In the factory's arithmetic:

$$
\text{profit kept} = (\text{sales} - \text{input costs}) \times (1 - \text{tax rate})
$$

Power and transport policy act inside the first bracket. Tax incentives act mainly on the second.

---

### First-Principles Mechanism & Misconceptions

#### Input costs: why a price gap matters

A factory selling to world buyers often cannot just charge more, because buyers can order elsewhere. A higher input cost then comes out of profit.

**Electricity.** Read price claims carefully. Ask *which month, which customers, and measured how*.

- A think tank, Ember, used Department of Energy data from March 2026 and reported a Philippine industrial price of ₱8.9 per kWh, third highest in Southeast Asia. This differs from the ₱10.03 for August. [businessmirror](https://businessmirror.com.ph/2026/05/28/phl-has-priciest-residential-electricity-in-sea-think-tank/)
- A 2022 consultancy study that examined Meralco, the largest power distributor, argued that several neighbors look cheaper partly because of large state subsidies. [energycentralph](https://energycentralph.info/manufacturing-growth-in-the-ph-hinges-on-steady-energy-supply/)

One government response is to widen supplier choice. Under **retail competition**, a large enough user picks its own electricity supplier. The minimum size was lowered from 500 to 100 kilowatts effective June 26, 2026. [philstar](https://www.philstar.com/opinion/2026/11/12/2569494/economy-bbms-record-vs-past-presidents)

**Logistics.** A Trade Department assessment put logistics costs at 27.2% of sales in the Philippines, against 16.3% in Vietnam and 11.1% in Thailand. The data cover 2017, so treat this as a dated picture. [philstar](https://www.philstar.com/opinion/2026/11/12/2569494/economy-bbms-record-vs-past-presidents)

#### Ownership: identify the asset before you answer

"Can foreigners invest?" is too vague. Ask what they want to **own**.

| Asset | General rule (December 2026) |
| --- | --- |
| Private land | No foreign ownership; long lease possible |
| Mine (extracting the mineral) | Constitutional limits, with an exception for large-scale agreements |
| Mineral processing plant | Permit open to foreign-owned firms |
| Ordinary manufacturing | Up to 100%, unless a law or the Negative List limits it |
| Solar, wind, or hydro plant | Open to full foreign ownership |

The evidence behind each row:

- **Land** remains closed to foreign owners, but qualifying investors may lease it for up to 99 years in total under RA 12252 (2025). [chamberlain](https://chamberlain.ph/resources/can-foreigners-buy-property-philippines/)
- **Mining:** agreements to co-produce or share output with the State require firms at least 60% Filipino-owned. The President may also sign large-scale technical or financial assistance agreements with foreign-owned corporations. [slideshare](https://www.slideshare.net/slideshow/article-xii/9623443)[insightplus.bakermckenzie.com](https://insightplus.bakermckenzie.com/bm/projects/philippines-renewable-energy-sector-is-now-open-to-full-foreign-ownership?os=io__)
- **Processing:** under the Mining Act, a foreign-owned corporation qualifies for a mineral processing permit. [elibrary.judiciary.gov.ph](https://elibrary.judiciary.gov.ph/thebookshelf/showdocs/10/43516)
- **Other activities:** the **Foreign Investment Negative List** is the official list of limited or barred areas. The current one, Executive Order 113, took effect on May 2, 2026. [ttfc](https://ttfc.law/blog/2026-06-09-13th-foreign-investment-negative-list-eo-113-2026-foreign-investors/)
- **Renewable power:** a 2022 Justice Department opinion concluded that the constitutional nationality limit should not apply to solar, wind, hydro, or ocean energy. A department opinion is not a Supreme Court ruling. [insightplus.bakermckenzie.com](https://insightplus.bakermckenzie.com/bm/projects/philippines-renewable-energy-sector-is-now-open-to-full-foreign-ownership?os=io__)

#### Policy tools: what each one moves

| Tool | What it changes | Fits when | Misses when |
| --- | --- | --- | --- |
| **Incentives** | Tax owed | A viable project is choosing between similar sites | There is little profit, or power is the gap |
| **Zones** (areas with special rules and services) | Permits, land access, shared facilities | Firms need those and can gather together | The zone lacks power, roads, or port access |
| **Procurement** | Government demand | A capable firm lacks a steady buyer | The product is mainly exported |
| **Skills** | Supply of trained workers | Firms cannot hire | The workers exist but costs are too high |

A fifth route is to **fix the input itself**: more reliable power supply, transmission lines, ports, and roads.

#### Misconception 1: "A tax holiday alone attracts lasting industry"

> [!question] Predict  
> If incentives are generous enough, will firms come and stay?

> [!check]- Answer & Why  
> **Refute.** A joint report by the IMF, OECD, UN, and World Bank found that in low-income countries tax incentives generally rank low in investment climate surveys and are often redundant, meaning the firm would have invested anyway. That finding concerns low-income countries broadly, so it is not a measurement of the Philippines.  
> [openknowledge.worldbank.org](https://openknowledge.worldbank.org/bitstreams/b2c53fc7-7228-5133-8c12-3b77b56c34f5/download)  
> **Boundary.** Incentives are not useless. A World Bank publication notes that they can matter at the final stage of choosing among shortlisted, similar sites.  
> [issuu](https://issuu.com/world.bank.publications/docs/9781464816833/s/12601546)  
> **Repair.** An incentive can tip a close contest. It does not create power, ports, or engineers. When it expires, a firm with no other reason to stay can leave.

#### Misconception 2: "Any protection for local producers is sound industrial policy"

**Protection** means shielding local firms from foreign competitors. A **tariff** (a tax on imports) is one form. A purchasing preference is another.

The Tatak Pinoy Act (RA 11981) gives preference to Philippine products and services in government procurement. A law firm's summary of the implementing rules says that in covered sectors, a domestic bidder can win if its bid is no more than 25% above the lowest foreign bid. On November 26, 2026, agencies signed an order applying preference to cement, steel, and other construction materials. [Nineteenth Congress +2](https://lawphil.net/statutes/repacts/ra2024/ra_11981_2024.html)

> [!question] Predict  
> The lowest foreign bid is ₱100 per unit and a local bid is ₱124. Who wins under a 25% margin? What happens to a fixed budget? Does this make local power cheaper?

> [!check]- Answer & Why  
> The **local bidder wins**, because ₱124 is within ₱125. A fixed budget then buys about $100/124 \approx 81\%$ as many units as at the foreign price.
>
> **Power does not get cheaper.** The preference creates demand. It helps if the missing piece is a steady buyer, and the extra cost may be worth paying if local firms become able to compete. It does not do that automatically.
>
> A tariff has a related problem. A tariff on steel can raise costs for local builders and appliance makers who **use** steel. Protecting one factory can add a constraint to the next.
>
> **Repair.** Ask what constraint the protection removes, and what it costs those who buy the protected good.

#### Misconception 3: "Factories do not come because people are bad"

Corruption and red tape can be real costs. Apply the **replacement test**: put an honest successor in office tomorrow. The grid, the distance between islands, and the number of trained engineers would still be there.

Local government matters too. Devolved powers do not automatically help a factory. An LGU with strong capacity may process permits well, while another may delay them or add charges.

#### Manila is not the country

These are **first guesses to test**, labeled [Inference]. The differences come from place and infrastructure, not from any community's character.

| Place | First thing to check |
| --- | --- |
| CALABARZON (many Tagalog speakers) | Power price and higher-level skills in an existing cluster |
| Cebu (Cebuano) | Grid reliability, land, and skills in the second hub |
| Negros and Iloilo (Hiligaynon; Negros also Cebuano) | Power and shipping costs between islands |
| Ilocos (Ilocano) | Supplier base, distance, and loss of workers to migration |
| Bicol (Bikolano) | Typhoon interruption to power and transport |
| Lanao (Maranao) | Security, recovery needs, finance, and connections |

Location can change the price too. In 2026, the Energy Department linked a high national average in June partly to plant shutdowns that tightened supply in the Visayas. [bworldonline](https://bworldonline.com/top-stories/2026/07/21/764693/doe-says-philippine-electricity-rates-highest-in-southeast-asia-in-june/)

---

### Contrasting Cases

#### Case A: nickel processing

```mermaid
flowchart LR
    M["Mine the ore<br/>Constitutional ownership limits"] --> P["Process the ore<br/>Foreign permit holder allowed"]
    P --> R["Refine to battery grade"]
    R --> C["Make battery cells"]
    M -- "Ship raw ore" --> A["Processing happens abroad"]
```

The Philippines has only two nickel processing plants, Coral Bay and Taganito. Both use **HPAL** (high-pressure acid leaching): acid, heat, and pressure pull nickel from low-grade ore. The result still needs further refining. [pcieerd.dost.gov.ph](https://pcieerd.dost.gov.ph/wp-content/uploads/2026/02/POLICY_BRIEF_Metallic_Ores-1-1.pdf)

Another route uses **electric furnaces**, which need very large, reliable supplies of power. [discoveryalert](https://discoveryalert.com/education/philippines-nickel-ore-export-ban-processing/)

Indonesia banned raw ore exports to force investment in domestic smelting. A Philippine ban was proposed, but it was left out of the 2025 mining tax law (RA 12253). The Chamber of Mines, an industry group, reported in 2026 that no third processing plant had broken ground. [Philippines pushes nickel processing ambitions amid demand surge +2](https://www.philstar.com/the-freeman/cebu-business/2026/05/15/2528113/philippines-pushes-nickel-processing-ambitions-amid-demand-surge)

**Diagnosis [Inference]:**

- **Furnace plant:** power price and reliability are the likely binding constraint. The tool must deliver cheaper, steadier electricity.
- **HPAL plant:** check long-term financing, stable policy, a safe waste site, and power. One industry analyst also argued that at current nickel prices, new HPAL investment is hard to attract. [manilatimes](https://www.manilatimes.net/2026/08/23/business/sunday-business-it/where-the-philippines-sits-in-the-battery-value-chain/2410284)
- **Export ban:** it changes where miners may sell. It does not lower the plant's costs.
- **Disconfirming evidence:** a new plant financed and built at current power prices would weaken the claim that power binds.

#### Case B: semiconductors

A **wafer fab** prints circuits onto thin silicon discs. **ATP** (assembly, test, and packaging) cuts, encases, and checks the chips afterward.

Semiconductors and electronics are the country's largest export sector, yet it lacks commercial wafer fabrication on the scale of the major chip centers. The government roadmap aims to raise the country's share of the world ATP market from 4% to 7%. [eetasia](https://www.eetasia.com/philippines-targets-higher-value-roles-in-semiconductor-supply-chain/)[canadianinquirer](https://canadianinquirer.net/2026/09/04/philippines-targets-bigger-global-semiconductor-share-under-new-industry-roadmap/)

The industry association says the country still lacks the workforce, supply chain, and track record to attract commercial chipmakers. A commercial fab would also need much more stable power. [pressreader](https://www.pressreader.com/philippines/businessmirror/20260810/281930254798529)

**Diagnosis [Inference]:**

- **Upgrading ATP:** specialized skills are a strong candidate. The OECD reported employers facing a shortage of skilled engineers. The matching tool is targeted training designed with firms. [oecd](https://www.oecd.org/content/dam/oecd/en/publications/reports/2024/12/promoting-the-growth-of-the-semiconductor-ecosystem-in-the-philippines_6e0445d6/01497fea-en.pdf)
- **Commercial wafer fab:** several constraints apply together. A tax holiday alone supplies neither engineers nor stable power.
- **Disconfirming evidence:** if firms fill engineering posts easily but still choose other countries over power bills, cost binds before skills.

#### Side by side, with non-examples

| Proposal | Is there a named constraint and matching tool? |
| --- | --- |
| Train process technicians where packaging firms report vacancies | **Yes:** skills tool for a skills gap |
| Improve reliable power for a planned furnace smelter | **Yes:** input fix for an input cost |
| "Declare chips a national priority" | **No:** a statement moves no cost or capability |
| "Give every industry the same tax holiday" | **Weak:** no particular constraint is targeted |

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Give one reason a tax holiday or deduction can be worth little or nothing.

> [!check]- Answer & Why  
> Its value is limited by the **tax the firm would otherwise owe**. A firm with little or no profit has little tax to remove. It may also be redundant if the firm would have invested without it. Either way, it leaves power prices and skills unchanged.

> [!question] 2. Discrimination  
> Name the constraint and a matching response for each.  
> a. A foreign firm wants to buy the lot under its factory.  
> b. A producer in Iloilo loses orders because shipping is costly.  
> c. A chip-testing firm cannot hire enough technicians.  
> d. A capable local supplier of school furniture lacks steady orders.

> [!check]- Answer & Why  
> a. **Ownership rule.** It cannot buy, but it may lease if it qualifies. A tax break would not make the purchase legal.
>
> b. **Logistics cost.** Improve the specific port, road, or shipping link that causes the expense.
>
> c. **Capability.** Train for the missing tasks. Check first whether low pay or workers leaving explains the vacancies.
>
> d. **Demand.** Procurement fits, subject to the procurement rules and quality requirements. Government is a likely large buyer of this product.

> [!question] 3. Novel transfer  
> A hypothetical bill would grow battery-cell plants in Negros. It offers an 8-year tax holiday, puts a 40% tariff on imported cells, and requires plants to be 60% Filipino-owned. Cell making uses much power. Local vehicle assemblers currently import cells.
>
> Name the likely binding constraint. Judge each provision, choose a better-targeted tool, and state what would change your mind.

> [!check]- Answer & Why  
> **Likely binding [Inference]:** power price and reliability, with specialized skills close behind. You need local data to confirm this.
>
> - **Holiday:** raises profit kept only if there is profit. It does not add power.
> - **Tariff:** can make assemblers pay more for cells, especially while local plants do not yet exist.
> - **60% requirement:** narrows the pool of investors and technology partners. Congress has constitutional room to reserve certain investment areas, upon the economic planning agency's recommendation, when national interest requires. Legal permission does not make the rule helpful.
> - **Better target:** secure reliable and cheaper supply for the site, plus training tied to the plant's actual jobs.
> - **What would change the diagnosis:** investors showing competitive power costs but refusing over financing, technology, or lack of buyers. [slideshare](https://www.slideshare.net/slideshow/article-xii/9623443)

> [!question] 4. Spiral link  
> A province creates a factory zone and grants local tax relief. No chip-related suppliers or trained workers are nearby. Using **agglomeration** and the constitutional gates, explain why the zone may stay empty. What should you still check for a foreign investor?

> [!check]- Answer & Why  
> **Agglomeration** means firms and workers gain from locating near each other. A new, isolated zone offers no nearby suppliers or experienced labor pool. A boundary and tax relief do not create them, although a zone paired with real infrastructure and an anchor firm may help a cluster begin.
>
> For the foreign investor, check the **activity** against current ownership rules, and treat **land** separately: it cannot be owned, but a qualifying long lease may be available.

---

### Retention Anchors

**Primitives**

- **Input cost:** what it takes to make and ship the product.
- **Ownership rule:** who may hold which asset or business.
- **Policy tools:** incentives, zones, procurement, skills.
- **Binding constraint:** what stops the plan first.

**Causal edges**

- High input cost → lower profit → weaker case for building here.
- Little profit → little tax owed → tax relief worth little.
- Skills gap → work cannot be done → targeted training.
- Import tariff → costlier inputs for firms that use the good.
- Fix one constraint → check for the next.

**Refuted**

- ✗ A tax holiday alone builds lasting industry.
- ✗ Any protection for local firms is good industrial policy.
- ✗ Better officials alone would solve power, distance, and skills.

**Five-question drill:** What activity and asset? What law? What cost compared with where? What capability is missing? Which tool moves that exact thing?

> [!info]- Sources checked (December 30, 2026)  
> Many legal and industry points rest on secondary summaries or search excerpts. Check the official law text before using them in legal or policy work.
>
> - [Philstar column quoting DOE and DTI figures](https://www.philstar.com/opinion/2026/11/12/2569494/economy-bbms-record-vs-past-presidents)
> - [BusinessMirror on Ember's price comparison](https://businessmirror.com.ph/2026/05/28/phl-has-priciest-residential-electricity-in-sea-think-tank/)
> - [DOF on CREATE MORE](https://www.dof.gov.ph/recto-create-more-law-is-a-win-win-for-both-businesses-and-the-filipino-people/)
> - [13th Negative List summary](https://ttfc.law/blog/2026-06-09-13th-foreign-investment-negative-list-eo-113-2026-foreign-investors/)
> - [Supreme Court e-library text on mining permits](https://elibrary.judiciary.gov.ph/thebookshelf/showdocs/10/43516)
> - [Baker McKenzie on renewable energy ownership](https://insightplus.bakermckenzie.com/bm/projects/philippines-renewable-energy-sector-is-now-open-to-full-foreign-ownership?os=io__)
> - [Joint IMF, OECD, UN, and World Bank report on incentives](https://openknowledge.worldbank.org/bitstreams/b2c53fc7-7228-5133-8c12-3b77b56c34f5/download)
> - [Tatak Pinoy Act text](https://lawphil.net/statutes/repacts/ra2024/ra_11981_2024.html)
> - [DOST-PCIEERD metallic ore policy brief](https://pcieerd.dost.gov.ph/wp-content/uploads/2026/02/POLICY_BRIEF_Metallic_Ores-1-1.pdf)
> - [EE Times Asia on semiconductors](https://www.eetasia.com/philippines-targets-higher-value-roles-in-semiconductor-supply-chain/)
