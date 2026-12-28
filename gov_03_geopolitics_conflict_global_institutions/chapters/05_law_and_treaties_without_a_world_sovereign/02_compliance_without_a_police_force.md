## Compliance Without a Police Force

### Advance Organizer

The previous unit, *Where International Obligations Come From*, showed that states take on duties through **treaties** (written agreements) and **customary international law** (consistent practice that states treat as legally required), both resting on **state consent**. This unit asks what happens when a state breaks one of those duties.

Two refreshers:

- **Best response** (*When My Best Move Depends on Yours*): the choice that gives you the highest payoff, given what you expect the other side to do.
- **No world police** (*States, Sovereignty, and No World Police*): **anarchy** means no higher authority can reliably force a state to obey. It does not mean there are no rules or consequences.

You will add three tools: **reciprocity**, **reputation cost** and **countermeasure**. The next unit turns to courts and tribunals.

> [!question] Entry Prediction  
> State A signed a treaty promising low tariffs (import taxes) on State B's steel. A then raises them sharply to protect its own steelworkers. No world police exists. What happens next?
>
> 1. Nothing, because nobody can force A.
> 2. B may respond, and A might back down.
> 3. An international body sends officials to remove the tariffs.
>
> Pick one and name the fact that would most change your answer.

> [!check]- Answer & Why  
> **Option 2 is the best starting answer.** Nobody can physically remove A's tariffs, which rules out option 3. But B can make keeping them expensive, so option 1 does not follow.
>
> The key fact is whether **the cost A can expect to suffer is larger than what A gains** by keeping the tariffs.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Two broken duties, side by side

At home, suppose a court orders your neighbor to pay you and he refuses. An officer can seize his property. You do not have to hurt him yourself.

Between states, suppose one breaks a treaty. The officer's place is empty. Other states must decide whether to apply pressure, and each pays attention to its own interests.

<!-- tapestry-visual:start id=ch05.it02.v1 -->
![Left panel shows an officer seizing property under a court order. Right panel shows a broken treaty, an empty outline where the officer would be, and state delegates deciding whether to apply pressure.](Attachments/ch05_it02_v1.webp)
*Domestic law has someone to carry out the order. Between states, pressure happens only if states choose to apply it.*
<!-- tapestry-visual:end id=ch05.it02.v1 -->

#### Step 2: A real case

In 2002 the United States put emergency tariffs on imported steel. The World Trade Organization (WTO), whose members agree to shared trade rules, later found that the tariffs, as high as 30%, broke those rules. The European Union (EU) prepared to tax American goods in return, including politically sensitive items such as Florida citrus. [mg](https://mg.co.za/?p=483613)[rte](https://www.rte.ie/news/business/2003/1205/44926-wto-business)

The United States lifted the tariffs 16 months early, days before the EU planned to impose $2.2 billion in tariffs on American imports. [mg](https://mg.co.za/?p=483613)

#### Step 3: The same case as a table

| Who can respond | Tool | Why it might bite |
| --- | --- | --- |
| The harmed partner | Treat you as you treated it | You lose a benefit you were receiving |
| The harmed partner | Break a duty it owes *you*, within legal limits | You pay until you comply |
| Anyone watching | Trust you less | Your future deals get harder or costlier |
| An institution | Only what its members set it up to do | Depends on design and member support |

#### Step 4: The three ideas, named

**Reciprocity** means each side's good behavior depends on the other's: comply and I comply; break your side and expect matching treatment. Example: every state that hosts foreign diplomats also has diplomats abroad who can be treated the same way.

**Reputation cost** is what a violator loses because others now expect it to keep promises less reliably. Partners may demand stricter terms or refuse deals. This differs from **audience cost**, where a leader's *own public* punishes a retreat.

A **countermeasure** is an act that would normally be illegal, but is permitted to a harmed state as a response to another state's prior violation, in order to get that state to comply. The harmed state is called the **injured state**.

Reciprocity and countermeasures can overlap. Reciprocity describes *matching*. Countermeasure describes *legal permission* to do something otherwise forbidden.

#### Step 5: The invariant rule

Let $G$ be the violator's gain from continuing to break the rule. For each source of pressure $i$, let $C_i$ be the cost to the violator and $p_i$ the probability that the cost really happens.

$$
\text{Expected cost} = \sum_i p_i C_i
$$

The symbol $\sum$ means "add up across all sources."

- If $\sum p_i C_i > G$, expect a change in behavior to be more likely.
- If $\sum p_i C_i < G$, expect the violation to continue.

Count only costs the violator can **avoid by complying**. A penalty that stays in place either way gives no reason to change.

```mermaid
flowchart TD
    V["State breaks an obligation"] --> Q{"Who can respond?"}
    Q --> I["Injured state"]
    Q --> O["Other states"]
    Q --> M["Institution with tools from members"]
    I --> R["Answer in kind: reciprocity"]
    I --> C["Countermeasure, within limits"]
    I --> U["Lawful unfriendly steps"]
    O --> U
    I --> P["Trust less: reputation cost"]
    O --> P
    M --> D["Whatever its design allows"]
    R --> E{"Expected avoidable cost larger than gain?"}
    C --> E
    U --> E
    P --> E
    D --> E
    E -->|Yes| Y["Change is more likely"]
    E -->|No| N["Violation likely continues"]
```

### First-Principles Mechanism & Misconceptions

#### Why pressure can work without an enforcer

A violator is an **actor with interests**. It does not need to be physically forced. It only needs complying to become its best response.

But $p_i$ is not automatic. Retaliation often hurts the responder too: taxing imports raises prices at home. So estimate $p_i$ the way you assess a deterrent threat. Would the responder really prefer to act when the moment arrives?

#### Which tools are lawful

**Unfriendly but already legal steps** need no special permission. A state may expel a foreign diplomat, end voluntary aid, decline a new deal or criticize publicly.

**Countermeasures** need permission because they break a duty. The main general statement of the conditions is a 2001 text by the United Nations' International Law Commission, an expert drafting body. It is not a treaty, but much of it is treated as reflecting custom.

1. There must be a prior violation by the target state.
2. The injured state normally calls on it to comply and gives notice first. Urgent protective steps are an exception.
3. The response must be **proportionate**, meaning in keeping with the injury suffered.
4. It must aim at compliance rather than punishment, be reversible as far as possible, and stop once compliance returns.
5. It may not use or threaten force, violate basic human rights, or breach the protected safety of diplomats and their premises and papers.

Condition 4 follows the incentive logic: the violator needs a way to make the cost stop.

#### Boundary conditions

- **A mistaken accusation is risky.** If there was no violation, the "countermeasure" is itself a violation.
- **Special treaties can set their own route.** WTO members must use the WTO process before retaliating over WTO rules.
- **States that were not injured** can use lawful unfriendly steps. Whether they may also take countermeasures remains unsettled.
- **Reciprocity can fail.** One government's abuse of its own citizens cannot lawfully or sensibly be answered by another abusing its citizens.
- **Weak injured states** may have no response that costs a strong violator much.
- **Responses can spiral** if each side sees the other's answer as a new violation.

#### Worked Example 1: Predict, then check the steel case

**Step 1, identify the breach.** The WTO process found the tariffs broke trade rules. *Why it matters:* this establishes the permission to respond.

**Step 2, identify responders.** The EU, Japan and other harmed exporters. *Why:* they can attach costs under WTO rules.

**Step 3, assess $C$.** The EU chose goods whose producers had political weight. *Why:* the same amount of tariffs can cost a government more depending on whom it hits.

**Step 4, assess $p$.** The list was ready and had a near date. *Why:* preparation makes follow-through more believable.

**Step 5, compare.** Removing tariffs avoided the whole retaliation. Predict that change is likely.

**Step 6, test the explanation like an analyst.** A matching outcome does not prove the threat caused it.

| Evidence | Threat drove it | Home economic harm drove it | Tariffs had done their job |
| --- | --- | --- | --- |
| Lifted just before retaliation | Expected | Possible, timing unexplained | Possible, timing unexplained |
| Lifted long before planned end | Expected | Expected | Possible |
| Official denies the threat mattered | Expected | Expected | Expected |

The US trade representative said that neither political calculations nor the EU threat directly contributed. This is weakly diagnostic, because a government would likely say so even if pressure had worked. It is close to cheap talk. [Fox News](https://www.foxnews.com/story/steel-tariff-removal-opens-electoral-struggle.print)

**Judgment** [Inference]: the retaliation threat *likely* contributed to the timing. Analytic confidence is **moderate**, because domestic harm from the tariffs may also have mattered, and private deliberations are a collection gap.

#### Worked Example 2: Adding the costs

Veld and Aster have a treaty giving each other's trucks free passage. Veld starts charging Aster's trucks and collects 60 (million per year). So $G = 60$, which is also Aster's loss.

| Pressure | Cost to Veld | Probability | Expected cost |
| --- | --- | --- | --- |
| Aster charges Veld's trucks (reciprocity) | 40 | 0.9 | 36 |
| Aster also ends a treaty-promised power discount (countermeasure) | 20 | 0.5 | 10 |
| Neighbor Cora refuses a new transit deal (reputation) | 50 | 0.4 | 20 |

1. **Check legality first.** Aster gives notice and asks Veld to comply. Its responses total 60, matching its loss. *Why:* proportionality limits how hard Aster may push.
2. **Add.** $36 + 10 + 20 = 66$.
3. **Compare.** $66 > 60$, so Veld is predicted to drop the charge.
4. **Stress-test.** Without Cora, expected cost is 46 and Veld continues. *Why:* the prediction depends on a third party that owes Aster nothing.
5. **Find the threshold.** $36 + 10 + 50p = 60$ gives $p = 0.28$. Cora's refusal must be more than 28% likely.

These numbers are invented and tidy. Real estimates are ranges, and reputation is especially hard to measure.

#### Faded Example: Your turn

> [!question] Fill the missing steps  
> Tarn restricts Lumo's diplomats to the capital city, breaking a treaty duty to allow travel. Tarn values this at 8. Lumo can impose the same limit on Tarn's diplomats, costing Tarn 12, with probability 0.75. Other states' lowered trust costs Tarn 2, with probability 0.5.
>
> - Step 1, breach: Tarn broke a travel duty.
> - Step 2, main tool: ______
> - Step 3, expected cost: ______
> - Step 4, prediction: ______
> - Step 5: Now Tarn has very few diplomats in Lumo, so matching limits cost it only 3. New prediction: ______

> [!check]- Answer & Why
>
> - **Tool:** reciprocity. Diplomatic law specifically allows matching a restrictive application of its rules.
> - **Expected cost:** $0.75 \times 12 + 0.5 \times 2 = 9 + 1 = 10$.
> - **Prediction:** $10 > 8$, so Tarn is likely to relax the limit.
> - **Changed case:** $0.75 \times 3 + 1 = 3.25 < 8$, so Tarn likely keeps it. Reciprocity weakens when the two sides are exposed unequally.

#### Misconception 1: "International law has police, like domestic law"

> [!question] Predict  
> The WTO finds that a member broke a rule. Who physically removes the offending tariff?

> [!check]- Answer & Why  
> **Nobody outside that government.** The WTO can authorize the injured member to retaliate, but it cannot reach into the violator's customs offices.
>
> **Repair:** replace "Who will enforce this?" with "Who can attach which lawful cost, and will they?"

#### Misconception 2: "With no enforcer, law never changes behavior"

> [!question] Predict  
> If this were true, what should the United States have done when the steel finding and the EU list arrived?

> [!check]- Answer & Why  
> **It should have had no reason to adjust.** Yet it lifted the tariffs well before the planned date. One case does not show that law always works, and the cause is an inference, but it is strong reason to reject "never."
>
> **Repair:** law changes behavior more readily when it organizes a believable, avoidable cost larger than the gain. Some compliance also happens because the rule already serves the state's interest.

#### Two related traps

**"Trade partners will not go to war."** Losing trade adds to the cost of conflict, but that cost can be outweighed or misjudged. Heavy European purchases of Russian gas did not prevent Russia's full-scale invasion of Ukraine in 2022.

**"International bodies act on their own, above state power."** Consider the WTO's own appeals body. It has been unable to hear cases since December 2019 because the United States blocked new appointments. Panels still hear disputes, but in many cases a losing member can appeal to the empty body and leave the finding in limbo. Some members use a stand-in appeals arrangement among themselves. [english.newstrack.com](https://english.newstrack.com/world-news/china-targets-trump-administration-over-trade-rules-flags-12-areas-of-alleged-wto-violations-657429)[maseconomics](https://maseconomics.com/the-wto-explained-rules-rounds-and-dispute-settlement/)

#### Eight designs, different levers

| Body | What it can add against a member | Where member power shows |
| --- | --- | --- |
| United Nations (UN) | Security Council can order economic sanctions | Major powers can stop action |
| World Trade Organization | Can authorize targeted trade retaliation | Appeals depend on members appointing people |
| International Monetary Fund (IMF) | Can cut off loans, and in serious cases voting rights | Votes are weighted by financial share |
| Association of Southeast Asian Nations (ASEAN) | Can limit who attends top meetings | Members must broadly agree |
| European Union | Money penalties and withheld funds | Strong shared law, but no EU force seizes a government |
| Asia-Pacific Economic Cooperation (APEC) | Peer reporting and discussion | Commitments are voluntary |
| African Union (AU) | Shuts out governments that took power unconstitutionally | Application depends on members |
| North Atlantic Treaty Organization (NATO) | Mutual defense against attack; no written penalty for falling short | Allies pressure one another directly |

### Contrasting Cases

| Case | Pressure | Outcome | Lesson |
| --- | --- | --- | --- |
| Matching diplomatic travel limits | Reciprocity | Can restrain both sides | Works best with mirrored exposure |
| US steel, 2002–2003 | Authorized countermeasure | Tariffs lifted | A targeted, ready response can matter |
| Russia's war on Ukraine, 2022 onward | Sanctions and reputation loss | War continuing | Large cost is not automatically large enough |
| ASEAN and Myanmar after the 2021 coup | Limited attendance | Restriction still in place | Exclusion may produce little change |

On Russia, the EU adopted its 22nd sanctions package on December 17, 2026. [Inference] Russia's leadership values the stakes above the costs imposed so far, or expects those costs to weaken. Sanctions may still limit capability without ending the war. Many such sanctions come from states that were not directly attacked, so the legal basis for any that break existing duties is debated. [sofiaglobe](https://sofiaglobe.com/2026/12/17/eu-adopts-22nd-package-of-sanctions-against-russia/)

On Myanmar, ASEAN leaders meeting in November 2026 kept the exclusion from full political representation for now, while saying they may gradually restore it if there is progress on their peace plan. That offers a way to make the cost stop. [diplomacy](https://www.diplomacy.edu/updates/asean-myanmar-five-point-consensus/)

**Non-examples**

- A statement of "deep concern" with no consequence is cheap talk. It may frame a later response, but by itself adds little cost.
- Seizing the violator's ships by force to answer a trade breach is **not** a countermeasure. Countermeasures exclude force. Self-defense against armed attack is a separate legal question.

### Exit Check (Unassisted Production)

Answer from memory before opening each box.

> [!question] 1. Mechanism recall  
> Name the three new tools. Then state when pressure is likely to change a violator's behavior, and why the cost must be removable.

> [!check]- Answer & Why  
> **Reciprocity** (matching conduct), **reputation cost** (lost trust and future opportunities) and **countermeasure** (an otherwise illegal response permitted to an injured state to secure compliance).
>
> Change becomes more likely when expected avoidable cost, $\sum p_i C_i$, exceeds the gain $G$. If the cost stays after compliance, complying buys the violator nothing.

> [!question] 2. Discrimination  
> Classify each act:
>
> - (a) A state expels two diplomats from a country that broke a trade deal.
> - (b) After notice, an injured state blocks the violator's airlines despite an air treaty, until compliance.
> - (c) An uninvolved state demands stricter terms in a new pact, citing the broken promise.
> - (d) The injured state sinks the violator's patrol boat.

> [!check]- Answer & Why
>
> - **(a) Lawful unfriendly step.** It breaks no duty, so it needs no countermeasure justification.
> - **(b) Countermeasure**, assuming it is proportionate. It breaks a treaty duty in response to a breach.
> - **(c) Reputation cost.** Expected reliability has fallen, so the terms worsen.
> - **(d) None of the three lawful tools.** Countermeasures exclude force.

> [!question] 3. Novel transfer  
> Upstream Sul and downstream Nordia share a river under treaty. Images show less water reaching Nordia. If Sul is diverting it, Sul gains 100 and Nordia loses 90. Nordia could close a treaty-protected port route, costing Sul 80, with probability 0.5 (Nordia earns fees from it). Lender states' lost trust would cost Sul 70, with probability 0.6.
>
> (i) What must an analyst do before Nordia responds? (ii) Why not answer in kind? (iii) If diversion is confirmed, what do you predict? (iv) What port-closure probability would change the prediction?

> [!check]- Answer & Why  
> **(i)** Separate observation from inference. Low flow is observed; diversion is an explanation. Compare it with drought, upstream measurement error or other users, and look for diagnostic evidence such as new canals or rainfall records. A response to a nonexistent breach would itself be a violation.
>
> **(ii)** Water flows downhill. Nordia cannot withhold the same water from upstream Sul, so it needs a different lever.
>
> **(iii)** $0.5 \times 80 + 0.6 \times 70 = 40 + 42 = 82 < 100$. Sul is likely to continue. Nordia must still give notice and keep its response proportionate.
>
> **(iv)** $80p + 42 = 100$, so $p = 0.725$. Above about 73%, expected cost exceeds Sul's gain. Nordia would need to make follow-through more believable, for example by reducing how much it depends on port fees.

> [!question] 4. Spiral link  
> A leader says, "We will respect the ceasefire." Another signs a treaty with mirrored duties that other states are watching. Which promise tells you more, and why, given no world police?

> [!check]- Answer & Why  
> **Usually the treaty.** Cheap talk costs little to say or abandon. Breaking the treaty puts reciprocal benefits and reputation at risk, and may open the way to countermeasures. Those stakes exist without police.
>
> It is still not proof of intention. If the gain from breaking it becomes large enough, or responders are unlikely to act, the state may break it anyway.

### Retention Anchors

**Primitives**

- **Reciprocity:** my compliance depends on yours.
- **Reputation cost:** broken promises make future dealings harder.
- **Countermeasure:** a limited, otherwise illegal response by an injured state to restore compliance. No force.

**Causal chain**

- Violation → who can respond → which lawful tool → cost and probability → compare with gain.
- Self-harm to the responder → less likely follow-through.
- Cost stops on compliance → a reason to comply.

**Refuted**

- No world police does **not** mean no consequences.
- Consequences do **not** guarantee compliance.
- Trade ties do **not** guarantee peace.
- Institutions do **not** float free of member power.
