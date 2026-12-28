## Sanctions and Weaponized Networks

### Advance Organizer

**Position:** Chapter 7 asks what economic ties can and cannot do in a crisis. This unit turns those ties into a tool of pressure.

**Two refreshers:**

- **Deterrence versus compellence** (ch01.it05): deterrence aims to stop an action not yet taken, while compellence aims to make an actor stop or reverse what it is doing.
- **Does trade prevent war?** (ch07.it06): trade can raise the opportunity cost of war, but interdependence does not by itself prevent it.

You already know a **sanction** and a **chokepoint** (ch00.it06). The problem now is prediction: **when a government is hit with economic pressure, will it actually change what it does?**

> [!question] Entry Prediction  
> Government A faces sanctions expected to shrink its economy by 8%. The demand is that it give up a region its leaders treat as essential to national survival.
>
> Government B faces sanctions expected to shrink its economy by 2%. The demand is that it drop a minor import rule.
>
> Which is more likely to give in? Commit to an answer and one causal reason.

> [!check]- Answer & Why  
> **B is more likely to give in.** A suffers more, but giving in would also cost A far more. B loses little by complying. The size of the pain tells you nothing until you compare it with the price of obeying.

### Concrete-to-Abstract Model

#### Grounded case: Britain at Suez, 1956

Egypt took control of the Suez Canal. Britain, France and Israel then attacked. The United States opposed the operation.

Britain had a money problem. Traders were selling British pounds, and Britain was facing fears that it could not hold the pound's fixed value. It needed outside support, including from the International Monetary Fund (IMF), where the United States held great voting weight. Eisenhower pressed the IMF to deny Britain financial help, and Britain accepted a ceasefire. [imf](https://www.imf.org/external/pubs/ft/fandd/2001/09/boughton.htm)[iwm](https://www.iwm.org.uk/history/what-was-the-suez-crisis)

Four things made this pressure effective:

| Question | Suez answer |
| --- | --- |
| What would giving in cost Britain? | Serious humiliation and loss of influence, but not national survival |
| Could Britain replace the support? | Not quickly |
| Would anyone else rescue it? | No partner able and willing to replace the United States |
| Could the United States afford to keep pressing? | Yes, at modest economic cost to itself |

Money was not the only pressure. The UN General Assembly had also called for a ceasefire and withdrawal, and there was opposition inside Britain. A careful judgment calls financial pressure a major cause, not the sole one. [imf](https://www.imf.org/external/pubs/ft/fandd/2001/09/boughton.htm)

#### Three ideas to name

**Economic compellence** is using economic pressure, or a threat of it, to make a target change its behavior.

A **network chokepoint** is a point in a web of payments, technology or supply that many users depend on and that a particular actor can control. It extends the chokepoint idea from sea lanes to systems.

One example is **SWIFT**, the messaging service banks use to send each other payment instructions across borders. A bank cut off from it can still try other routes, but they are usually slower, costlier or riskier.

```mermaid
flowchart LR
    T["Target's banks"] -->|"main route: cheap, fast"| H{"Hub the sender can control"}
    H --> W["Most of the world's banks"]
    S["Sender government"] -->|"legal order: block the target"| H
    T -.->|"workaround: slow, costly"| P["Partner's banks"]
    P -.-> W2["Some outside markets"]
```

**Target adaptation** is what the target does to reduce the damage: finding substitutes, turning to partners, making goods at home, smuggling or using less.

Control of a hub comes from **member and state power**. A government can order only those firms and bodies that its laws or its market can reach. There is no world sovereign doing the enforcing.

#### Structure of the decision

```mermaid
flowchart TD
    A["Sanction imposed"] --> B["Initial pain"]
    C["Substitutes and partners"] -->|"reduce"| D["Pain that remains"]
    B --> D
    E["Sender's own costs"] -->|"can shorten"| F["How long pressure is expected to last"]
    D --> G["Cost of holding out"]
    F --> G
    H["Stakes: cost of giving in"] --> I{"Is holding out costlier than giving in?"}
    G --> I
    I -->|"No"| J["Target holds out"]
    I -->|"Yes"| K{"Will giving in actually bring relief?"}
    K -->|"No"| J
    K -->|"Yes"| L["Concession becomes likely"]
```

As a thinking tool:

$$
\text{Cost of holding out} = \text{yearly pain} \times (1-\text{share replaced}) \times \text{expected years}
$$

Suppose, with invented units, yearly pain is 10, the target can replace 60%, and it expects 3 years of pressure. The cost of holding out is $10 \times 0.4 \times 3 = 12$. If giving in costs 30, it holds out. If giving in costs 8, concession becomes likely.

Real crises do not supply exact numbers. The formula tells you **which facts to look for**.

**Invariant:** pressure changes behavior only when the cost that compliance would *avoid* exceeds the cost of complying, as judged by those who decide.

"Those who decide" matters. Leaders may be able to push the pain onto ordinary people and feel little of it themselves.

### Worked → Faded Practice + Misconception Repair

#### Worked example: Russia after its 2022 invasion of Ukraine

**Demand:** stop the war and reverse the invasion.

**Pressure:** a coalition froze roughly $300 billion of Russia's central bank reserves (national savings held partly abroad), cut major banks off from SWIFT and restricted technology exports.

**Step 1: Weigh the stakes.** Russia's leadership appears to treat the war as a core interest. [Inference] Reversal would also carry a high cost of visible reversal. *Why first:* this sets the bar the pressure must clear.

**Step 2: Check substitutes and partners.** Russia turned toward China and India for its energy exports. *Why:* every replaced sale shrinks the pain that remains. [aa](https://www.aa.com.tr/en/asia-pacific/russia-s-war-economy-slows-as-sanctions-enter-5th-year/3841981)

**Step 3: Check institutions.** Russia holds a permanent-member veto, so the Security Council cannot pass a Chapter VII resolution imposing sanctions on it. *Why:* states outside the coalition have no UN duty to join, which leaves outlets open.

**Step 4: Check the sender's costs.** Senders lose trade and face energy costs. In December 2026 the EU nonetheless extended its economic sanctions for three years. *Why:* a longer commitment makes it harder for Russia to simply wait them out. [consilium.europa.eu](https://www.consilium.europa.eu/en/press/press-releases/2026/12/17/22nd-package-of-sanctions-eu-extends-sanctions-for-three-more-years-and-cuts-off-russia-s-financial-networks-revenue-streams-and-access-to-the-eu/)

**Step 5: Separate damage from compliance.** The damage is real. Growth in 2026 was expected to be under 1%, with inflation back above 7%. War spending and Ukrainian strikes also contribute, so sanctions cannot be credited with all of it. As of late December 2026, the war continues. [themoscowtimes](https://www.themoscowtimes.com/2026/12/25/how-russias-wartime-economic-boom-ran-out-of-steam-in-2026-a812615)

**Judgment:** high stakes and significant outlets made rapid compliance unlikely. Sanctions may still **limit capability** or add bargaining weight. Those are different aims from forcing a reversal, so judge each separately.

#### Faded practice: Iran in two periods

**Period 1, 2012–2015.** Oil and banking sanctions were tight, including SWIFT disconnection. Support was broad, including the EU and earlier UN Security Council measures. The central demand was limits and inspections on the nuclear program, in return for defined sanctions relief.

> [!question] Faded step 1  
> Stakes were high but the demand left Iran a civilian nuclear program. Substitutes were limited and partners were cooperating with the pressure. Fill in the last two links: **Will relief follow compliance? What do you predict?**

> [!check]- Answer & Why  
> Relief was written into the offer, so compliance could avoid real cost. A **negotiated, limited concession** becomes plausible. Iran accepted nuclear limits in the 2015 agreement.
>
> Economic pressure was not the only cause. A change of Iranian president and diplomatic compromise also mattered. The demand being narrow enough to accept was essential to the logic.

**Period 2, from 2018.** The United States left the agreement although inspectors had reported Iran meeting its nuclear limits. It reimposed severe sanctions and demanded far wider changes, including to missiles and regional activity. Major European states, China and Russia opposed the withdrawal.

> [!question] Faded step 2  
> Work through **stakes, adaptation, sender durability and relief**. Then predict.

> [!check]- Answer & Why
>
> - **Stakes:** much higher, since the demands reached core security policy.
> - **Adaptation:** Iran could use covert oil sales, especially to China, though at a heavy discount and loss.
> - **Partners and sender:** the coalition was narrower. The United States could press hard through the dollar system, so pain stayed large.
> - **Relief:** doubtful. Iran had just seen relief withdrawn while it was complying.
>
> **Prediction:** serious pain without acceptance of the broad demands. Iran did not accept them, and from 2019 it moved beyond the agreement's nuclear limits. A powerful chokepoint can produce pain without producing compliance.

#### Misconception repair: "Enough pain will make them give in"

This is **not reliable**. Iraq in the 1990s suffered extreme sanctions, with its economy shrinking by nearly half over five years, yet its government still had not given way. [wilsonquarterly](https://www.wilsonquarterly.com/quarterly/undefined/sanctions-dud)

Broader research is disputed but sobering. A major study counted success in 40 of 115 cases, about 34%. The political scientist Robert Pape argued that only 5 of those successes held up. They disagree partly about what counts as success and how to separate sanctions from military force. [muse.jhu.edu](https://muse.jhu.edu/article/446920/summary)

One trap affects such counts. A target that expects to give in may do so **when merely threatened**, before any sanction is imposed. Some researchers argue that sanctions, where they work, work mainly at this threat stage. The imposed cases are then weighted toward targets already willing to resist. [pik-potsdam](https://pik-potsdam.de/members/dsprinz/homepage/resolveuid/1a555889df0e4c468ecbc79a1402837d)

#### The chokepoint can point both ways

A sender may depend on the target too. In April 2025, during a tariff fight with the United States, China began requiring export licenses for seven rare earths, metals important for powerful magnets and advanced equipment. [cruxinvestor](https://www.cruxinvestor.com/posts/us-china-truce-extension-leaves-rare-earth-supply-tied-to-chinese-licenses)

A later truce paused some wider Chinese controls, but not that April licensing rule. On 23 December 2026 the two sides agreed to extend the truce to 10 July 2027. The dispute over export controls remained unresolved. [cruxinvestor](https://www.cruxinvestor.com/posts/us-china-truce-extension-leaves-rare-earth-supply-tied-to-chinese-licenses)[theoregongroup](https://theoregongroup.com/latest-news/us-china-extend-trade-truce-july-10-2027-rare-earth-curbs/)

The lesson: before predicting success, ask **what the target can cut off in return**.

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> Explain why a sanction can cause large economic losses and still fail. Use **target adaptation**, **stakes** and **relief**.

> [!check]- Answer & Why  
> A target compares the cost of holding out with the cost of giving in. Adaptation reduces the future pain. High stakes raise the price of giving in. If the target expects sanctions to continue even after it complies, giving in avoids little or nothing. Large total losses can therefore coexist with refusal, because losses already suffered are sunk and do not by themselves make compliance worthwhile.

> [!question] Novel application  
> Veland cuts Orsa off from a payment hub and from chip-design software. It demands that Orsa stop supplying weapons to rebels in a neighboring state.
>
> - Orsa's leaders value the rebels as leverage but do not see them as vital to survival.
> - A large partner can replace most payment services but not the software.
> - Veland's software firms lose major sales and are lobbying for an end to the ban.
> - Veland has not said what would lift the sanctions.
>
> Predict Orsa's near-term behavior. Name one change that would raise the chance of compliance, and one indicator you would watch.

> [!check]- Answer & Why  
> **Prediction:** Orsa is unlikely to comply fully in the near term. It may reduce or hide deliveries while testing Veland's resolve. Confidence is moderate at most, since the pain and timing are unknown.
>
> - **Stakes** are limited, which leaves room for a deal.
> - **Payments** are a weaker lever because a partner supplies a substitute.
> - **Software** is the stronger chokepoint if Orsa cannot replace it.
> - **Sender costs** give Orsa a reason to wait for Veland to retreat.
> - **Relief** is unclear, so compliance has an uncertain reward.
>
> **A change that helps:** Veland states a narrow, verifiable demand and exactly which restrictions will be lifted when it is met. A face-saving concession could lower Orsa's cost of reversing.
>
> **Indicators:** whether Veland grants broad exemptions to its firms (weakening pressure), or whether Orsa finds usable replacement software (strengthening adaptation).

### Retention Anchors

**Core primitives**

- **Economic compellence:** economic pressure used to change behavior.
- **Network chokepoint:** a controllable point many users depend on.
- **Target adaptation:** substitutes, partners and workarounds that reduce damage.

**Causal edges**

- Higher stakes → compliance less likely.
- More substitutes and partners → less remaining pain.
- Higher sender costs → pressure may be harder to sustain.
- Credible relief → giving in becomes more worthwhile.

**Boundary conditions**

- Pain is not the same as compliance.
- Damaging capability is not the same as changing a decision.
- A chokepoint can weaken as users build other routes.
- UN sanctions depend on member agreement and member enforcement.
- Success after sanctions does not show sanctions were the only cause.

**Four-question recall:** What is at stake? What can replace the loss? Can the sender keep going? Will compliance bring relief?
