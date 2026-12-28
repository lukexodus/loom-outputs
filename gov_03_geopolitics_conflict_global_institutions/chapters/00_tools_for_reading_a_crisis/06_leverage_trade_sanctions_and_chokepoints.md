## Leverage: Trade, Sanctions, and Chokepoints

### Advance Organizer

**Where you are:** Chapter 0, unit 6, the last tools before you take apart real crises.

**What you bring:** You can place actors, their interests and their capabilities (what they are able to do) on a timeline, and you can read a labeled map and a simple table.

**The problem this solves:** A government announces, "We will cut them off." You need to work out who gets hurt, how badly, and what the cut costs the government making it. The ability to hurt or help another actor in a way that could change its choices is called **leverage**.

> [!question] Entry Prediction  
> The Strait of Hormuz is the narrow sea exit from the Persian Gulf. Iran sits beside it, and Iran's own trade uses it too. Suppose Iran blocks other countries' ships there. Which do you predict?
>
> - **A.** Only the countries Iran aims at will lose.
> - **B.** Iran will lose as much as everyone else, automatically.
> - **C.** Iran's loss depends on whether it can keep its own ships moving, and on what others do next.

> [!check]- Answer & Why  
> **C.** A shared route does not mean an equal loss. Whoever controls a passage may be able to let its own ships through, which keeps its cost low for a while. That advantage can disappear if another actor responds by stopping those ships. **A** ignores the cutter and bystanders. **B** assumes the cutter cannot choose who passes.

### Concrete-to-Abstract Model

#### 1. Concrete: a map

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 350" role="img" style="width:100%;height:auto;font-family:sans-serif">  
<title>Schematic map of the Strait of Hormuz and two bypass pipelines (svg_diagram)</title>  
<rect x="0" y="0" width="680" height="350" fill="`#efe6cf`" />  
<path d="M70,70 L130,60 L220,105 L320,135 L400,130 L445,115 L485,125 L500,165 L560,190 L680,200 L680,350 L540,350 L500,260 L470,195 L455,142 L440,145 L425,170 L390,215 L320,235 L240,220 L170,170 L100,125 Z" fill="`#b9dcef`" />  
<path d="M265,235 L272,192 L292,190 L300,237 Z" fill="`#efe6cf`" />  
<polyline points="150,108 270,172 390,170 462,130 482,158 520,212 645,250" fill="none" stroke="`#0b3d66`" stroke-width="3" marker-end="url(#ah)" />  
<line x1="210" y1="245" x2="20" y2="300" stroke="`#7a3b00`" stroke-width="3" stroke-dasharray="8 5" />  
<line x1="375" y1="255" x2="484" y2="232" stroke="`#7a3b00`" stroke-width="3" stroke-dasharray="8 5" />  
<circle cx="465" cy="132" r="22" fill="none" stroke="`#b00020`" stroke-width="3" />  
<line x1="485" y1="120" x2="535" y2="92" stroke="`#b00020`" stroke-width="2" />  
<g fill="`#1a1a1a`" font-size="15" font-weight="bold">  
<text x="360" y="55">IRAN</text>  
<text x="12" y="35">IRAQ, KUWAIT</text>  
<text x="80" y="220">SAUDI ARABIA</text>  
<text x="258" y="258">QATAR</text>  
<text x="360" y="285">UAE</text>  
<text x="445" y="325">OMAN</text>  
<text x="515" y="84" fill="`#b00020`">STRAIT OF HORMUZ</text>  
</g>  
<g fill="`#1a1a1a`" font-size="13">  
<text x="275" y="155" font-style="italic">Persian Gulf</text>  
<text x="545" y="285">To open ocean</text>  
<text x="545" y="302">and Asian buyers</text>  
<text x="20" y="318">Pipeline to Red Sea</text>  
<text x="370" y="232">Pipeline</text>  
<text x="20" y="342">Solid = tanker route. Dashed = bypass. Not to scale.</text>  
</g>  
</svg>

Read the map by asking who has another way out. Before 2026, about a quarter of the world's oil traded by sea and a fifth of its liquefied natural gas (gas chilled into liquid for shipping) used this strait. Only Saudi Arabia and the UAE had other export routes, and those were limited. Iran itself depended on the strait for energy exports and food imports. [Wikipedia](https://en.wikipedia.org/wiki/2026_United_States_naval_blockade_of_Iran)[Wikipedia](https://en.wikipedia.org/wiki/Economic_impact_of_the_2026_Iran_war)

#### 2. Representational: three words for the flows

- **Imports and exports.** *Exports* are what a country sells abroad. *Imports* are what it buys from abroad. One sale is one country's export and the other's import.
- **Tariff and sanction.** A *tariff* is a tax a government charges on imports. A *sanction* is a deliberate restriction on trade or money, aimed at a target to punish it or change its behavior, such as banning sales to it or blocking its bank payments.
- **Chokepoint.** A narrow link that much of a flow must pass through and that is hard to replace. It can be a strait, or it can be the only supplier of a needed part.

```mermaid
flowchart TD
    C["One actor cuts a flow"] --> T["Target loses what it cannot replace"]
    C --> S["Cutter loses what it cannot replace"]
    C --> O["Others on the flow lose or gain"]
    T --> R["Target chooses its response"]
    R -->|"may add new costs"| S
```

#### 3. Abstract: the invariant

A trade usually happens because both sides expect to gain from it. **Cutting it therefore takes something from both.** Leverage comes from the *difference* in what each side cannot replace.

Ask four questions:

1. **Flow:** Who sells what to whom, and by which route?
2. **Size:** How much of each side's total depends on it?
3. **Replacement:** How much can each side replace, and how soon?
4. **Reaction:** Who else is affected, and how can the target hit back?

For questions 2 and 3, use this rough measure:

$$
\text{unreplaced share} = \text{share of your total that is cut} \times (1 - \text{fraction of the cut you replace})
$$

### Worked -> Faded Practice + Misconception Repair

#### Worked example: soybeans, 2018

The United States raised tariffs on Chinese goods. China **retaliated** (hit back) with tariffs on American goods, including soybeans.

| US soybean exports | 2017 | 2018 |
| --- | --- | --- |
| To China | $12.2 billion | $3.1 billion |
| China's share of all US soybean exports | 57% | 18% |

Source for the table: US International Trade Commission briefing. [usitc](https://www.usitc.gov/publications/332/executive_briefings/us-chinasoyebot_hammerchoemontgomery.pdf)

**Step 1: Name the flow.** American farmers sell soybeans to Chinese buyers, and China is the side restricting it.  
*Why:* "Trade war" is too vague to measure. One flow can be measured.

**Step 2: Size the cut.** Total US soybean exports were about $12.2 / 0.57 = 21.4$ billion dollars in 2017. Sales to China fell by 9.1 billion, which is about 43% of that total.  
*Why:* A dollar figure means little until you compare it with the whole.

**Step 3: Find the replacement.** Total exports in 2018 were about $3.1 / 0.18 = 17.2$ billion. So sales to everyone except China rose from 9.2 to 14.1 billion, a gain of 4.9 billion. That is about 54% of the lost China sales.  
*Why:* Buyers and sellers reshuffle. Counting only the lost China sales overstates the damage. [Inference] Treating the whole rise elsewhere as "replacement" is a reading of the totals, and these values also reflect price changes.

**Step 4: Compute.** $0.43 \times (1 - 0.54) \approx 0.20$. US soybean export value fell by roughly a fifth.

**Step 5: Turn the question around.** Chinese buyers had to switch suppliers, especially to Brazil, and Brazilian soybeans became more expensive relative to American ones.  
*Why:* The cutter gave up a supplier it had been choosing to use.

**Step 6: Look for others.** Brazil's sellers gained. The US government also paid for part of the damage: $23 billion to affected farmers across 2018 and 2019, covering soybeans and other farm goods. [gao](https://www.gao.gov/products/gao-22-468)

#### Faded practice: Hormuz, 2026

**Given (flow and size):** The war began when the US and Israel attacked Iran on 28 February, and Iran responded with missiles and drones and by blocking trade through the strait. [Wikipedia](https://en.wikipedia.org/wiki/2026_Iran_war)

**Phase 1, March:** Iran choked off its Arab neighbors' oil exports while its own crude kept shipping largely uninterrupted. [iranintl](https://www.iranintl.com/en/202603152504)

**Phase 2, from April:** After talks failed, the US imposed a **naval blockade** on Iran (warships stopping traffic to and from its ports). It paused for some weeks in mid-year. The International Monetary Fund, which monitors member economies, assessed that by December Iran's oil exports by sea had gone from about 1.8 million barrels a day to zero. [Wikipedia](https://en.wikipedia.org/wiki/2026_Iran_war)

> [!question] Your steps
>
> 1. In Phase 1, why was Iran's oil cost small?
> 2. In Phase 2, what changed in the invariant's terms?
> 3. Name one group outside the fighting that stood to lose.

> [!check]- Answer & Why
>
> 1. Iran could be selective. The share of *its own* oil flow being cut was close to zero, even though the route was disrupted for others.
> 2. The target side used its own capability to cut Iran's flow. Iran now lost whatever it could not send by another route. A cost that looks low today can rise after the other side responds.
> 3. Asian buyers are one. China, India, Japan and South Korea normally took three quarters of the region's oil exports. Gulf neighbors are also acceptable if you treat them as not fighting Iran by choice. [Wikipedia](https://en.wikipedia.org/wiki/2026_Iran_war_fuel_crisis)

**Leverage can shrink as people find other routes.** One tracking firm reported that in the week to 18 October, Middle Eastern oil exports, counting alternative routes, were above the pre-war level. That is one week's oil figure. It does not show that the strait was back to normal or that the earlier damage was undone. [Wikipedia](https://en.wikipedia.org/wiki/2026_Strait_of_Hormuz_crisis)

#### Misconception repair: "Cutting trade hurts only the target"

This fails because a cut removes a sale *and* a purchase. In 2018, Chinese buyers had to change suppliers, and American farmers lost sales after their own government's tariffs drew retaliation. Studies of those US tariffs also found that American buyers paid most of the added tax. A cut can still be **lopsided**, with one side losing far more. Lopsided is different from free.

#### Link back: when my best move depends on yours

Suppose two governments each rank four outcomes from 4 (best) to 1 (worst). Each entry is (A's rank, B's rank).

|  | B keeps trade open | B restricts |
| --- | --- | --- |
| **A keeps trade open** | 3, 3 | 1, 4 |
| **A restricts** | 4, 1 | 2, 2 |

Under these rankings, restricting is each side's best response to either choice, and both land on (2, 2), a mutually worse outcome. The rankings are an **assumption**. A trade table alone cannot tell you what a government values most.

#### Two more traps

**"Countries that trade heavily will not fight."** Britain and Germany were major customers of each other in 1914 and went to war. Trade raises the price of a break. A government can still decide to pay it, or expect the other side to suffer more.

**"International law or a global body will step in and enforce."** States have no higher enforcer. The main treaty on the law of the sea provides for passage through straits like Hormuz, but Iran and the US have not ratified it (formally accepted it as binding), and Iran disputes how passage rules apply. What institutions can do depends on their design and their members.

|  | UN Security Council | World Trade Organization (WTO) |
| --- | --- | --- |
| Job | Peace and security | Trade rules and disputes among members |
| How action can stall | Any of five permanent members can **veto** (block with one "no") | A losing side can appeal to a panel of judges that has lacked enough members since 2019 |
| Who applies pressure | Member states | The winning member, using permitted tariffs of its own |

- **Security Council:** On 7 April 2026, a draft decision on protecting Hormuz shipping got 11 votes in favour and two abstentions, but Russia and China voted against, so it failed. They argued it was biased against Iran. [thenationalnews](https://www.thenationalnews.com/news/us/2026/04/07/un-security-council-to-vote-on-resolution-addressing-irans-threats-to-shipping-in-strait-of-hormuz/)[Al Jazeera](https://aljazeera.com/news/2026/4/7/russia-and-china-block-un-resolution-on-strait-of-hormuz)
- **WTO:** In 2020 a WTO panel found that US tariffs on Chinese goods broke its rules. The US appealed to the judges who could not sit, so the ruling never became binding. The US had itself blocked new appointments.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences: why does a trade cut usually cost the cutter, and what can make that cost small?

> [!check]- Answer & Why  
> The cutter was trading because it expected to gain, so ending the trade removes that gain. The cost is small if the flow is a small share of its total, if it can quickly find another buyer, supplier or route, or if it can cut the other side's traffic while keeping its own. A strong answer also notes that the target's response can raise the cost later.

> [!question] 2. Apply it to a new case  
> Vessa and Korin are invented states. All of Korin's shipping uses the Sele Strait, which runs along Vessa's coast.
>
> 
>
```mermaid
flowchart LR
    V["Vessa"] -->|"fertilizer"| S["Sele Strait"]
    S --> K["Korin (island)"]
    K -->|"pump parts"| S
    S --> V
```
>
| Flow | Seller depends on it | Buyer depends on it | Replacement within a year |
| --- | --- | --- | --- |
| Fertilizer, Vessa to Korin | 40% of Vessa's exports | 25% of Korin's fertilizer | Vessa can resell 25%; Korin can replace 80% |
| Pump parts, Korin to Vessa | 5% of Korin's exports | 90% of Vessa's pump parts | Korin can resell 70%; Vessa can replace 10% |
>
> Vessa proposes banning fertilizer sales to Korin.
>
> - (a) Compute each side's unreplaced share.
> - (b) Who holds the stronger lever if Korin hits back with pump parts?
> - (c) Label "Korin will give in" as an observation, inference or assumption.
> - (d) Vessa could close the strait instead. What must you learn before judging its own cost?

> [!check]- Answer & Why  
> **(a)** Vessa: $0.40 \times (1 - 0.25) = 0.30$, so 30% of its exports. Korin: $0.25 \times (1 - 0.80) = 0.05$, so 5% of its fertilizer. These measure different totals, but Vessa's exposure is clearly heavy and Korin's is modest.
>
> **(b)** Korin. Vessa would lose $0.90 \times (1 - 0.10) = 0.81$, or 81% of its pump parts. Korin would lose $0.05 \times (1 - 0.70) = 0.015$, or 1.5% of its exports. Vessa's proposed ban invites a much stronger reply.
>
> **(c)** As stated, without supporting reasons, it is an **assumption**. It would become an **inference** if you argued for it from evidence, and it would still be open to error. It is not an observation, because it has not happened. Hardship alone does not tell you what Korin's government will choose.
>
> **(d)** Find out whether Vessa's own ships need the strait or have another route, whether it can let them pass while stopping Korin's, and who else uses the strait and could respond. The diagram shows the two-country flows only, so it cannot settle these.

### Retention Anchors

**Core primitives**

- **Exports and imports:** what is sold abroad and what is bought from abroad.
- **Tariff:** a tax on imports. **Sanction:** a deliberate trade or money restriction on a target.
- **Chokepoint:** a hard-to-replace link carrying much of a flow.

**Causal edges**

- Cut a flow → both ends lose a gain → damage depends on size and replacement.
- Cut by one side → response by the other → the first side's cost can rise.
- New routes and suppliers → less leverage over time.

**Boundary conditions**

- The unreplaced-share figure is a rough measure of exposure. It does not predict who will give in.
- Selective control can keep a cutter's cost low, but only while others cannot or do not stop its own flow.
- Heavy trade and international rules shape costs and choices. Neither guarantees peace or compliance.

**Next:** Chapter 1 opens with Cuba 1962, where you will rebuild what each side could do and what it knew at each step.
