## Clubs and Commons

### Advance Organizer

**Where you are:** Chapter 3, Public Goods, Spillovers, and Subsidies (Unit 23 of 56).

**Refresher from "The Flood Wall Nobody Wants to Fund":** a flood wall shelters payers and non-payers alike (**non-excludable**), and sheltering one more house takes nothing from the others (**non-rival**), so each household is tempted to free-ride.

**The problem this unit solves:** those two features can come apart. A good can have one without the other, and each mix fails in its own way. Before you can judge a plan to charge for something, fund it, privatise it or regulate it, you need to know which mix you are looking at.

> [!question] Entry Prediction  
> A fishing ground worked by many boats and an irrigation canal used by many farmers are both "shared".
>
> 1. Is the fish, or the water, the same kind of good as the flood wall's protection?
> 2. Must a shared resource end in ruin unless it is privatised or run by the state?
>
> Write down both answers and one reason for each.

> [!check]- Answer & Why
>
> 1. **No.** A fish caught or a bucket of water drawn is gone for everyone else. The flood wall's protection is not used up.
> 2. **No.** Ruin is a real risk, but some users have written and enforced their own rules for generations. Privatisation and state control are two options among at least three.

### Intuition to Formalism

#### Concrete: four things in a seaside town

- A **bakery loaf**. No payment, no bread. If you eat it, I cannot.
- A **ticketed cinema** with empty seats. No ticket, no entry. Your watching takes nothing from mine.
- An **open fishing ground**. Keeping boats out is hard. A fish you net is one I cannot.
- A **lighthouse beam**. Any passing ship can see it. One ship looking leaves it just as bright.

<!-- tapestry-visual:start id=ch03.it02.v1 -->
![Two-by-two grid. Top row, users can be shut out: a bakery loaf (used up) and a ticketed cinema with empty seats (not used up). Bottom row, users cannot easily be shut out: a fishing ground (used up) and a lighthouse beam (not used up).](Attachments/ch03_it02_v1.jpg)
*Rows ask whether non-payers can be kept out; columns ask whether one use leaves less for others.*
<!-- tapestry-visual:end id=ch03.it02.v1 -->

#### Representational: two questions, four boxes

1. **Can a non-payer be kept out at reasonable cost?** (excludability)
2. **Does one person's use leave less for others?** (rivalry)

|  | **Rival** (use leaves less) | **Non-rival** (use leaves the same) |
| --- | --- | --- |
| **Excludable** | **Private good**: bakery loaf | **Club good**: uncrowded cinema |
| **Non-excludable** | **Common-pool resource**: fishing ground | **Public good**: lighthouse beam |

#### Abstract: the rule

The box depends on **how the good behaves when used**. It does not depend on who owns it or who provides it.

- A **club good** is excludable but non-rival (at least until it gets crowded).
- A **common-pool resource** is rival but hard to exclude people from.

### First-Principles Mechanism & Misconceptions

#### Club goods: you *can* charge, but charging has a cost

Because people can be shut out, a seller can collect money. Because one more user costs almost nothing, any price above that near-zero cost turns away some people who would have gained.

**Worked example: an uncrowded toll bridge.**  
With a ₱50 toll, 1,000 crossings happen each day. With no toll, 1,400 would. An extra crossing adds roughly ₱0 in wear. Assume demand is a straight line between those two points.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Toll revenue | ₱50 × 1,000 = ₱50,000 | Money moved from drivers to the operator. A transfer, not a loss. |
| 2. Crossings lost | 1,400 − 1,000 = 400 | Compare with the no-toll baseline. |
| 3. Value destroyed | ½ × 400 × ₱50 = ₱10,000 | Each lost crossing was worth between ₱0 and ₱50 to someone and cost about nothing to allow. |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 260" role="img" style="max-width:520px;width:100%">  
<title>Lost-trade triangle on an uncrowded toll bridge (svg_diagram)</title>  
<line x1="60" y1="200" x2="490" y2="200" stroke="currentColor" />  
<line x1="60" y1="200" x2="60" y2="10" stroke="currentColor" />  
<polygon points="260,110 460,200 260,200" fill="currentColor" fill-opacity="0.2" />  
<line x1="60" y1="20" x2="460" y2="200" stroke="currentColor" stroke-width="2" />  
<line x1="60" y1="110" x2="260" y2="110" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="260" y1="110" x2="260" y2="200" stroke="currentColor" stroke-dasharray="5 4" />  
<text x="52" y="114" text-anchor="end" font-size="12" fill="currentColor">₱50</text>  
<text x="52" y="204" text-anchor="end" font-size="12" fill="currentColor">₱0</text>  
<text x="60" y="218" text-anchor="middle" font-size="12" fill="currentColor">600</text>  
<text x="260" y="218" text-anchor="middle" font-size="12" fill="currentColor">1,000</text>  
<text x="460" y="218" text-anchor="middle" font-size="12" fill="currentColor">1,400</text>  
<text x="270" y="240" text-anchor="middle" font-size="12" fill="currentColor">Crossings per day (axis starts at 600)</text>  
<text x="110" y="35" font-size="12" fill="currentColor">Demand</text>  
<text x="340" y="125" font-size="12" fill="currentColor">Lost value: ₱10,000</text>  
<line x1="345" y1="130" x2="305" y2="170" stroke="currentColor" />  
</svg>

**The trade-off:** removing the toll recovers that ₱10,000 of value, but upkeep and construction still need money, and a replacement tax has its own lost-trade triangle and its own people who bear it.

**Boundary condition:** at rush hour each extra car slows the others. The bridge is now **rival**, and a toll does useful work by rationing scarce road space. Rivalry can change with crowding, and excludability can change with technology such as electronic toll readers.

> [!question] Your turn (faded)  
> A fenced, uncrowded park charges ₱40. It gets 500 visitors a day; free entry would bring 700. An extra visitor costs about ₱0. Step 1, revenue, is ₱40 × 500 = ₱20,000. Complete steps 2 and 3, assuming straight-line demand.

> [!check]- Answer & Why  
> Step 2: 700 − 500 = **200** visits lost. Step 3: ½ × 200 × ₱40 = **₱4,000** of value destroyed per day. The ₱20,000 is not part of the loss because it only changes hands. The ₱4,000 goes to nobody.

#### Common-pool resources: why sensible people overfish

Hard to exclude plus rival creates a trap. What I take is all mine. The damage from taking it is spread across everyone who uses the resource.

**Worked example: ten boats, one stock.** One extra tonne is worth ₱100,000 to the boat that lands it. Removing it from the breeding stock lowers the fleet's future catches by ₱150,000 in present value, shared equally.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. My gain | ₱100,000 | I keep the whole catch. |
| 2. My share of the damage | ₱150,000 ÷ 10 = ₱15,000 | Nine-tenths of the loss lands on others. |
| 3. My net | ₱100,000 − ₱15,000 = **+₱85,000** | So I take the tonne. |
| 4. Fleet's net | ₱100,000 − ₱150,000 = **−₱50,000** | The tonne destroys value overall. |
| 5. All ten do it | 10 × (−₱50,000) = **−₱500,000** | Each gains ₱100,000 but bears ₱150,000 of damage. |

Holding back alone does not rescue me. If the other nine fish and I abstain, I lose ₱135,000 instead of ₱50,000. This trap is often called the **tragedy of the commons**.

```mermaid
flowchart TD
    A["Hard to shut users out"] --> C["A fish I leave may be taken by another boat"]
    B["Each catch is rival"] --> D["Future loss is spread over all boats"]
    C --> E["Each boat takes more than is good for the group"]
    D --> E
    E --> F["Breeding stock shrinks"]
    F --> G["Future catches fall"]
```

> [!question] Change one number  
> Keep the figures but use 2 boats, then 1. Does a boat take the extra tonne?

> [!check]- Answer & Why  
> With 2 boats, my share of the damage is ₱75,000, still below ₱100,000, so I **take it**. With 1 boat, I bear all ₱150,000, so I **leave it**. Overuse comes from the gap between what a user gains and what that user bears. A single owner closes the gap. So can a rule that makes a breach costly.

#### Community governance of commons: the third route

**Community governance** means the users themselves decide who may take, how much, who does the upkeep, and what happens to rule-breakers.

Elinor Ostrom studied long-lasting cases and found no single rulebook that was best everywhere. What she did find were recurring design features. In plain words, the main ones are: [pressbooks](https://pressbooks.pub/cisi/chapter/sustaining-the-commons-11/)

| Feature | Question to ask | Why it works |
| --- | --- | --- |
| Clear boundaries | Who is in, and what is covered? | Restraint is not handed to outsiders. |
| Burdens match benefits | Do those who take more contribute more? | Members see the deal as fair. |
| Users shape the rules | Can those affected change them? | Rules fit local conditions. |
| Monitoring | Who checks, and do they answer to users? | Cheating gets seen. |
| Graduated penalties | Do punishments rise with repeat offences? | Cheating stops paying, without expelling people for one slip. |
| Cheap dispute settlement | Where do quarrels go? | Conflicts do not break the group. |

These are conditions that tend to accompany survival. They are not a guarantee.

#### Misconception 1: "Shared resources and public goods are the same thing"

> [!question] Predict  
> A village pond and a street lamp are both free to everyone. Ten times as many people start using each. What happens?

> [!check]- Answer & Why  
> **Refute:** the lamp lights ten times as many walkers about as well as before. The pond's water or fish run short.
>
> **Repair:** "shared" or "free" only answers the exclusion question. Ask the rivalry question too. A public good's main danger is **too little provision** (free-riding on the cost). A common-pool resource's main danger is **too much use**.

#### Misconception 2: "A commons is doomed unless privatised or state-run"

> [!question] Predict  
> Which would you expect to last longer: a fishery under a national government's catch limits, or canals run by the farmers themselves?

> [!check]- Answer & Why  
> **Refute:** it depends on how the rules work, not on the label. Canada's state-managed cod fishery collapsed, while some farmer-run canals in the Philippines have lasted for generations. Both are examined below.
>
> **Repair:** ask whether limits match the resource, whether breaches are seen and punished, and whether those in charge act on what users know. A state, an owner or a community can pass or fail that test.

### Contrasting Cases

#### Case A: Newfoundland's northern cod

This was not a lawless free-for-all. Canada had pushed its fishing limit out to 200 miles in 1977, and foreign fishing fell. Domestic fishing then swelled, with Newfoundland's fishers rising from 15,000 in 1975 to 35,000 in 1980. [thecanadianencyclopedia](https://thecanadianencyclopedia.ca/en/article/cod-moratorium-of-1992)

Government catch limits were too generous. Federal scientists had overestimated the stock, and officials also lifted quotas for economic reasons. Inshore fishers challenged the numbers, and scientists later advised halving the quota, advice Ottawa did not follow. [thecanadianencyclopedia](https://thecanadianencyclopedia.ca/en/article/cod-moratorium-of-1992)

By 1992 the breeding stock was down to about 1% of its estimated peak. A ban that July cost nearly 30,000 people in the province their jobs. It stayed in place until 2024, some 32 years later. [thecanadianencyclopedia +2](https://thecanadianencyclopedia.ca/en/article/cod-moratorium-of-1992)

Overfishing is the central story. The simultaneous collapse of capelin and other species suggests that ocean conditions may also have played a part. `[Inference]` [communities.springernature.com](https://communities.springernature.com/posts/climate-hiccups-and-fisheries-management-headaches)

#### Case B: the *zanjeras* of Ilocos

*Zanjeras* are irrigation societies in Ilocos Norte that govern themselves. Some trace back to the Spanish era, one to 1774. [lib.asu.edu](https://keep.lib.asu.edu/system/files/c160/Collaborative_resilience_to_episodic_2015.pdf)[opinion.inquirer.net](https://opinion.inquirer.net/?p=90020)

In Zanjera Danum, a membership share (*atar*) bundles rights with duties: water and a vote on one side, maintenance work on the other. Two design choices stand out: [seslibrary.asu.edu](https://seslibrary.asu.edu/sites/default/files/seslibrary/cases/zanjera_danum_irrigation_system_philippines_0.pdf)

- A holder's plots are scattered across different blocks, so no one's fortune rests on a single spot along the canal. [seslibrary.asu.edu](https://seslibrary.asu.edu/sites/default/files/seslibrary/cases/zanjera_danum_irrigation_system_philippines_0.pdf)
- Leaders are paid with plots at the tail end. Their pay is only worth something if water reaches the farthest fields. [seslibrary.asu.edu](https://seslibrary.asu.edu/sites/default/files/seslibrary/cases/zanjera_danum_irrigation_system_philippines_0.pdf)

Lasting does not mean isolated or invincible. A 30-year study of another zanjera found that partly linking up with the national irrigation agency was crucial to its success, and that the link had to be renegotiated repeatedly. The group faced new strain in the 2010s. [mdpi](https://www.mdpi.com/2076-0760/4/3/469)[www2.mdpi.com](https://www2.mdpi.com/2076-0760/4/3/469)

#### Side by side

|  | Northern cod before 1992 | Zanjera canals |
| --- | --- | --- |
| Good | Common-pool | Common-pool water, plus canals needing upkeep |
| Who set limits | Federal officials | Member-based associations |
| User knowledge | Warnings discounted | Built into local rules |
| Burden tied to benefit | Weakly `[Inference]` | Shares carry both |
| Outcome | Collapse | Long survival, with adaptation |

This is a comparison of two cases, not proof that communities always beat governments.

#### Sorting test, including a non-example

| Case | Shut out? | Rival? | Box |
| --- | --- | --- | --- |
| Uncrowded subscription video library | Yes | No | Club good |
| Free city street in a traffic jam | Not cheaply | Yes | Common-pool |
| Groundwater under many private wells | Not cheaply | Yes | Common-pool |
| **Non-example:** cheap rice sold by a government agency | Yes | Yes | **Private good** |

The rice is the trap. Government provides it, but that does not make it a public good.

### Exit Check (Unassisted Production)

Answer each without looking back.

> [!question] 1. Mechanism recall  
> Every fisher knows the stock is shrinking. Why does knowing this not stop the overfishing?

> [!check]- Answer & Why  
> Each fisher keeps the whole gain from an extra catch but bears only a share of the damage. A fish left behind may be taken by someone else. Information alone changes neither fact. Something must change what a user gains or bears, or limit what a user may take.

> [!question] 2. Discrimination  
> Classify: (a) a half-empty gym with members only; (b) a forest anyone nearby can cut; (c) a storm warning broadcast on radio; (d) a seat on a full provincial bus.

> [!check]- Answer & Why  
> (a) **Club good**: excludable, non-rival while uncrowded. (b) **Common-pool**: hard to exclude, and a felled tree is gone. (c) **Public good**: anyone can tune in, and one listener takes nothing from another. (d) **Private good**: fare required, and an occupied seat is unavailable.

> [!question] 3. Put a number on the rule  
> In the ten-boat example, a fisher nets ₱85,000 by taking the forbidden tonne. How large must a fine be to deter this if every breach is caught? If only one breach in two is caught?

> [!check]- Answer & Why  
> Caught every time: **more than ₱85,000**. Caught half the time: the fine averages out to half its size per breach, so it must be **more than ₱170,000**. Weak monitoring demands harsher fines, which is why checking and penalties have to be designed together.

> [!question] 4. Novel transfer  
> A lake fishery used by 60 households is shrinking. Plan A sells the lake to one company. Plan B has a national agency set quotas. Plan C gives a village association the power to make rules. Classify the good, then name one thing you would check for each plan.

> [!check]- Answer & Why  
> It is a **common-pool resource**.
>
> - **A:** A sole owner bears the future losses, so has a reason to conserve. But check who bears the burden: the 60 households may lose their livelihood. An owner facing high interest rates, to whom future fish are worth little today, may also fish the lake down.
> - **B:** Check whether stock estimates are sound, whether quotas hold under political pressure, and whether anyone enforces them. Cod shows that a quota on paper is not enough.
> - **C:** Check boundaries (can outsiders be kept out?), monitoring, penalties and whether members share burdens fairly.
>
> No plan wins by its label.

> [!question] 5. Spiral link  
> A zanjera has both a flood-wall problem and a fishing-ground problem. Identify each, and explain how a share tackles both.

> [!check]- Answer & Why  
> **Flood-wall problem:** repairing the dam and canals helps all members, so each is tempted to skip the work. **Fishing-ground problem:** water is rival, so each is tempted to take too much. A share ties a **limited claim on water** to a **duty to work**: you cannot keep the benefit while dodging the cost. This still depends on someone enforcing the duty and the limit.

### Retention Anchors

**Primitives**

- Two questions: can non-payers be kept out, and does use leave less for others?
- Club good: excludable and non-rival.
- Common-pool resource: non-excludable and rival.
- Community governance: users make and enforce the rules.

**Causal edges**

- Near-zero cost of one more user + a price → lost trades.
- Crowding → a club good turns rival → a charge can ration it.
- Private gain + shared damage → overuse.
- Monitoring + rising penalties + fitting limits → restraint pays.

**Refuted**

- "Shared" does not mean "public good".
- A commons is not automatically doomed, and neither privatisation nor state control automatically saves it.
- Government provision does not decide which box a good belongs in.
