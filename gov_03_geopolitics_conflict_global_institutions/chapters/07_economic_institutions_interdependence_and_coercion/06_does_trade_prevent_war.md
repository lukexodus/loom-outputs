## Does Trade Prevent War?

### Advance Organizer

**Position:** Chapter 7, Economic Institutions, Interdependence, and Coercion (unit 51 of 57).

**Problem:** Two states in a crisis also buy from and sell to each other. An analyst must judge whether that tie holds them back, hardly matters, or pushes one of them to act.

| Prior unit | One-sentence refresher |
| --- | --- |
| ch00.it05, Likelihood as Counts | A chance can be stated as "so many out of 100 similar cases". |
| ch00.it06, Leverage | Control over trade, sanctions, or a chokepoint that another state needs gives bargaining power. |
| ch01.it02, Deterrence | Deterrence works by changing the other side's comparison so that attacking looks worse than holding back. |

**New ideas in this unit:**

- **Opportunity cost of war:** the value of peace, including its trade, that a state gives up by fighting.
- **Trade expectations:** what leaders believe their access to trade will be in the future, which can differ from what it is today.
- **Asymmetric dependence:** one side would lose much more than the other if the trade stopped.
- **Reverse causation:** the cause runs opposite to the direction first assumed, here from peace or conflict to trade.

Next, ch07.it07 takes up sanctions.

> [!question] Entry Prediction  
> Two pairs of states trade the same large amount today. In Pair 1, both expect the trade to continue. In Pair 2, one state has learned that its main supply will be cut off.
>
> 1. Which pair is more likely to fight?
> 2. Britain and Germany traded heavily before 1914. Japan relied on American oil before 1941. Did trade restrain, matter little, or add pressure in each?

> [!check]- Answer & Why
>
> 1. Pair 2, other things equal. Today's trade volume is identical, but peace is worth less to a state that expects to lose what it depends on.
> 2. For Japan, the loss and feared continued loss of supply added pressure to act. The 1914 case is disputed: heavy trade clearly did not stop the war, but historians and political scientists disagree on whether trade failed, barely mattered to the outbreak, or added pressure through German pessimism.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two houses, shared water

House A and House B pass water to each other through pipes with shut-off valves. When each house controls half the valves, closing them hurts both about equally. When House B controls most of them and announces a closure, House A faces a dry tap while House B loses little.

<!-- tapestry-visual:start id=ch07.it06.v1 -->
![Two panels of two houses linked by water pipes. In the first, valve control is equal. In the second, House B holds most valves and announces closure while House A's tank runs low.](Attachments/ch07_it06_v1.webp)
*The same pipes restrain both houses when control is balanced, and squeeze one house when control is lopsided and closure is expected.*
<!-- tapestry-visual:end id=ch07.it06.v1 -->

| In the picture | In world politics |
| --- | --- |
| Houses | States |
| Water through the pipes | Goods, money, and services traded |
| Who holds the valves | Who can cut the flow |
| Closure notice | A change in trade expectations |
| A's tank running low | A dependent state's shrinking stockpile |

**Where the picture breaks:** neighbours can call the police or a court with power to enforce. States live under anarchy, with no higher enforcer to keep the valves open. A state can also sometimes find another supplier, and a seller who closes a valve loses sales.

#### Representational: how lopsided is the tie?

The following figures are illustrative.

| Measure | State A | State B |
| --- | --- | --- |
| What the tie supplies | 8 of every 10 barrels of A's oil come from B | Sales to A are 5 of every 100 units of B's exports |
| Immediately at risk from a cut | 80% of oil supply | 5% of export sales |
| Room to threaten a cut | Little | Much |

The two percentages measure different things, so their ratio is not a precise score. They show who is more exposed. A fuller judgment asks how vital the good is, how fast a substitute can be found, and how long stocks last.

#### Representational: the same trade, two futures

A leader compares peace with war using expected value.

- $H$: value of peace if trade stays open
- $L$: value of peace if trade is cut
- $p$: expected chance that trade stays open
- $W$: expected value of war

$$
V_{peace} = pH + (1-p)L
$$

$V_{peace}$ is the opportunity cost of war: what fighting gives up. Scores below are invented to show the logic, with $H = 100$, $L = 20$, and $W = 40$.

| Expectation | Value of peace | Compared with war (40) |
| --- | --- | --- |
| $p = 0.8$ | $0.8(100) + 0.2(20) = 84$ | Peace is far better: **restraint** |
| $p = 0.1$ | $0.1(100) + 0.9(20) = 28$ | War scores higher: **pressure** |

Current trade never changed. Only the expected future did.

Setting $V_{peace} = W$ and solving for $p$ gives the tipping point:

$$
p^* = \frac{W - L}{H - L} = \frac{40 - 20}{100 - 20} = 0.25
$$

Below a 1 in 4 chance of continued access, war looks better than waiting in this model.

#### Abstract: the conditional rule

| Dependence | Expected future trade | Likely effect |
| --- | --- | --- |
| Heavy | Continuing | Restrains |
| Heavy | Being cut, and force seems able to secure supply | Adds pressure |
| Light, or easily replaced | Either | Matters little |

Heavy dependence **raises the stakes of expectations**. It does not point toward peace or war by itself. Even heavy trade can be outweighed by other stakes, such as territory, survival, or an ally.

```mermaid
flowchart TD
    P["Political relations between the states"] -->|shape| X["Expected future trade"]
    X --> D{"Heavy, hard-to-replace dependence?"}
    D -->|No| M["Trade matters little"]
    D -->|"Yes, access expected to last"| R["Peace stays valuable: restraint"]
    D -->|"Yes, access expected to be lost"| S["Peace loses value: pressure to act"]
    R -->|"peace lets trade continue"| P
    S -->|"threats or seizure worsen relations"| P
```

The arrows back to political relations are the warning about reverse causation: relations affect trade as well as the other way round.

### First-Principles Mechanism & Misconceptions

#### Why the mechanism works

1. War usually disrupts trade between the fighters, so expected trade gives peace extra value.
2. Leaders decide looking forward. Past and present trade matter mainly as clues to future access.
3. A dependent state that expects a cutoff faces a worsening status quo. A shrinking stockpile creates a deadline.
4. The less dependent side gains leverage. Using it can make the dependent side more desperate as well as more cautious.

**Boundary conditions:**

- The cost that restrains is the cost leaders **expect**. A leader who expects a short war, or quick restoration of trade, will count less of it.
- Force must appear able to fix the supply problem. Otherwise a cutoff gives a reason for alarm without a reason to fight.
- Institutions can steady expectations only as far as members keep their commitments. For example, a losing party's appeal into the void can leave a trade ruling without final effect.

#### Misconception 1: "Trade interdependence prevents war"

**Predict:** If this were true, heavily trading great powers (the strongest states) would not fight each other.

**Refute:** Britain and Germany fought in 1914 despite large trade ties. The writer Norman Angell is often remembered as saying such war was impossible. He actually argued that war was possible, and that the illusion lay in its supposed benefits. [gutenberg](https://www.gutenberg.org/files/38535/38535-h/38535-h.htm)

**Repair:** "Trade can lower the chance of war" is a weaker and different claim. If a tie cut the count from 4 wars in 100 similar disputes to 2 in 100 (illustrative), wars would still occur. One war disproves "prevents", but cannot by itself disprove "lowers the chance".

#### Misconception 2: "Trade has no bearing on war"

**Predict:** If this were true, cutting a vital supply would leave a state's choice between war and peace unchanged.

**Refute:** In 1941, the loss of American oil changed what waiting would cost Japan and how long it could wait.

**Repair:** Trade is one input to the comparison. Its weight depends on dependence, substitutes, expectations, and the other stakes.

#### How contested is the evidence?

Large studies compare many pairs of states over many years. Keshk, Pollins, and Reuveny (2004) found that conflict reduces trade, while trade does not measurably reduce conflict. Hegre, Oneal, and Russett (2010), with more data and different methods, answered that trade does reduce conflict. Barbieri's work goes further against the peace claim, finding that interdependence can raise the likelihood of militarized disputes. [arxiv](https://arxiv.org/html/2509.17303)[wto](https://www.wto.org/english/res_e/booksp_e/pathways_sustainable_tfp_e.pdf)

**Assessment:** that conflict can damage trade is well supported. How strongly trade restrains conflict, and under which conditions, remains disputed. Treat the conditional rule above as a reasoned framework, not a law.

### Contrasting Cases

#### Worked Example: Japan, 1941

**Step 1. Measure dependence.** More than 80 percent of Japan's imported oil came from the United States. *Why first:* without heavy dependence, later steps would carry little weight. [thehistorytrail](https://thehistorytrail.com/things/why-japan-attacked-pearl-harbor/)

**Step 2. Check for asymmetry.** The oil was vital to Japan's economy and military. Sales to Japan mattered far less to the United States. *Why:* this shows who could impose a cutoff at lower cost to itself.

**Step 3. Trace expectations.** After Japan moved into southern Indochina, the United States froze Japanese assets on July 26, 1941 (blocked Japan's access to its funds there), and an oil embargo (a ban on sales) followed. Stocks were limited: about three years of oil, and only half that at wartime rates of use. *Why:* the question is whether Japan expected access to return in time. [ebsco](https://www.ebsco.com/research-starters/military-history-and-science/freezing-japanese-assets/)[history](https://www.history.com/this-day-in-history/july-26/united-states-freezes-japanese-assets)

**Step 4. Price the way back.** On 26 November the American proposal offered normal trade in exchange for Japanese withdrawal from China and Indochina. *Why:* restored trade was possible, but at a price Japan's leaders rejected. On 1 December they approved war against the United States, Britain, and the Netherlands. [thehistorytrail](https://thehistorytrail.com/things/why-japan-attacked-pearl-harbor/)[Wikipedia](https://en.wikipedia.org/wiki/Hull_note)

**Step 5. Test the direction of cause.** Japan's expansion brought the embargo, and the embargo then worsened Japan's expectations. *Why:* the sequence is a loop (conflict, then trade cut, then more pressure), so "trade caused the war" is too simple.

**Judgment:** trade expectations **added pressure**. Copeland argues that falling expectations pushed Japanese leaders into a war they would otherwise have preferred to avoid. A critic in a scholarly discussion of his book questioned how much difference those expectations really made to the chance of war. Japan's aims in China were central to why the price of restored trade looked unacceptable. [issforum](https://issforum.org/roundtables/8-11-economic-interdependence)

#### Side by side: 1914 and two comparisons

| Case | Trade tie | What happened | What it supports |
| --- | --- | --- | --- |
| Japan and the United States, 1941 | Heavy and lopsided | Cutoff, then war | Pressure, inside a wider conflict |
| Britain, Germany, and the other powers, 1914 | Heavy among several | General war | Trade is no guarantee; its role is disputed |
| France and Germany, Morocco crisis of 1911 | Substantial | Settled by a territorial trade-off | Possible restraint; one case cannot isolate trade |
| **Non-example** (invented): K and L settle a border, then trade triples in ten peaceful years | Grew after settlement | No war | Not proof of restraint: peace may have produced the trade |

#### Three readings of 1914

| Reading | Claim | Main difficulty |
| --- | --- | --- |
| Trade failed | Trading powers fought anyway | One war does not show that trade never lowers risk |
| Trade did not really fail | Gartzke and Lupu argue the war began in a weakly integrated part of Europe, and alliances drew in the integrated powers | Those powers still went to war despite their ties |
| Pessimism added pressure | Copeland argues that gloomy German trade expectations reinforced motives to fight before decline set in | A reviewer argues growth of the Russian army drove Germany more than fear of a trade shutdown [Trading on Preconceptions: Why World War I Was Not a Failure of Economic Interdependence +2](https://www.belfercenter.org/publication/trading-preconceptions-why-world-war-i-was-not-failure-economic-interdependence) |

These readings are not wholly exclusive. Trade can restrain some pairs while an alliance carries them into a war that started elsewhere.

#### Faded Example

Tarn buys most of its grain from Ibe. Ibe's government says it may stop sales next year. Use invented scores $H = 80$, $L = 20$, $W = 50$.

> [!question] Complete the analysis  
> Step 1, dependence: heavy (given). Step 2, asymmetry: Ibe has many other buyers (given).
>
> 1. Find the tipping point $p^*$.
> 2. Tarn's leaders put $p = 0.3$. Find the value of peace and name the effect.
> 3. Ibe offers a credible long contract that raises $p$ to 0.7. What changes?

> [!check]- Answer & Why
>
> 1. $p^* = (50 - 20)/(80 - 20) = 30/60 = 0.5$.
> 2. $0.3(80) + 0.7(20) = 24 + 14 = 38$. This is below 50, so there is **pressure**. It is not a forecast of war: concessions, new suppliers, or an off-ramp may offer better choices than the two compared.
> 3. $0.7(80) + 0.3(20) = 56 + 6 = 62$. Peace now exceeds war, so there is **restraint**. The work is done by the contract being believed; cheap talk would not move $p$ much.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain why two states with identical trade today can face opposite pressures. Use opportunity cost and trade expectations.

> [!check]- Answer & Why  
> War gives up the value of peace, including expected future trade. A state expecting continued access gives up a lot by fighting. A dependent state expecting a cutoff sees peace as worth much less, so war may compare favorably. Today's volume alone cannot tell these apart.

> [!question] 2. Discrimination  
> Classify each as restraint, pressure, matters little, or cannot tell. Give the reason.
>
> - (a) X buys a minor, easily replaced good from Y. A border crisis erupts.
> - (b) Two states have traded more and fought less since signing a peace agreement.
> - (c) Z relies on one supplier for fuel. The supplier has announced an end to sales, and Z's leaders are discussing seizing fuel fields.

> [!check]- Answer & Why
>
> - (a) **Matters little.** Losing the trade barely changes the value of peace.
> - (b) **Cannot tell.** The agreement may have caused both the trade and the calm (reverse causation). Look for evidence that trade stakes changed a specific decision.
> - (c) **Pressure.** Dependence is heavy, expectations are bad, and force is being considered as a fix. It is still not certain war: feasibility, substitutes, and the defender's resistance matter.

> [!question] 3. Novel transfer  
> Vell gets 70% of its gas from Orsa. These sales are 4% of Orsa's exports. Orsa announces that supply will end in 18 months. A replacement terminal needs 30 months. Use invented scores $H = 90$, $L = 30$, $W = 45$, with $p$ falling from 0.9 to 0.2.
>
> Judge the effect of the trade tie, then name one development that would reverse your judgment.

> [!check]- Answer & Why
>
> - **Asymmetry:** Vell is far more exposed than Orsa.
> - **Before:** $0.9(90) + 0.1(30) = 84$, well above 45: restraint.
> - **After:** $0.2(90) + 0.8(30) = 42$, slightly below 45: pressure.
> - **Deadline:** supply ends 12 months before the replacement is ready ($30 - 18 = 12$).
> - **Reversal:** a bridging supply that raises $L$ to 40 gives $0.2(90) + 0.8(40) = 50$, above 45. A believable reversal by Orsa would also work by raising $p$.
>
> The margin of 3 points is small and the scores are invented, so the sound conclusion is "pressure has risen sharply", not "war is coming". Check also why Orsa acted: if Vell's conduct prompted the cutoff, conflict is driving trade as well.

> [!question] 4. Spiral link  
> In Korea in 1950 and the Falklands in 1982, the attacker doubted that the defender would fight. How does Japan in 1941 differ, and how can a trade crisis become a security dilemma spiral?

> [!check]- Answer & Why  
> Japan struck American forces directly, so its plan did not depend on the United States standing aside. The main problem was that holding back looked unacceptable; Japan also misjudged by hoping the United States would later settle. A threat of punishment can fail when the status quo it asks a state to accept looks worse than fighting.
>
> Spiral: one state fears a cutoff and moves to secure supply. The other reads this as a threat and restricts more trade. The first becomes more pessimistic and acts again. Each step may look defensive to the side taking it. Whether fear or expansionist aims drive the moves requires motive-diagnostic evidence.

### Retention Anchors

**Primitives**

- **Opportunity cost of war:** the peace value given up by fighting.
- **Trade expectations:** believed future access.
- **Asymmetric dependence:** unequal harm from a cutoff.
- **Reverse causation:** relations shaping trade, not only trade shaping relations.

**Causal edges**

- Heavy dependence + expected access → peace worth more → restraint.
- Heavy dependence + expected loss + usable force → peace worth less → pressure.
- Light dependence → small stakes → trade matters little.
- Conflict or mistrust → less trade → worse expectations → possible spiral.

**Refuted**

- "Trade prevents war": it offers no guarantee (1914).
- "Trade is irrelevant": a vital cutoff can change the choice (1941).

**Analyst's four questions:** Who depends on whom? What do they expect next? Can force or concession restore access? Which way does the cause run?

**Evidence status:** the size and conditions of any peace effect are contested.
