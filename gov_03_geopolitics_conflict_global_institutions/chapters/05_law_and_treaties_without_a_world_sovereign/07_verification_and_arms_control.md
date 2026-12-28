## Verification and Arms Control

### Advance Organizer

Treaties can be breached, suspended, abandoned or left to expire. This unit asks the question that comes before all of those: **how would anyone know a promise was being broken, and would knowing in time change what the promiser does?**

This matters because no higher enforcer stands over states. A bare promise not to build a weapon is close to cheap talk. You will learn to test any arms agreement by asking:

1. What would cheating look like, and would anyone see it?
2. Would they see it soon enough to act?
3. Would the likely action make cheating a bad bet?

**Arms control** means agreed limits on weapons or on the means to make and use them.

> [!question] Entry Prediction  
> Which puts a tighter grip on a would-be cheater?
>
> - **A:** A ratified, legally binding treaty that bans a weapon but has no inspections.
> - **B:** A non-binding political promise, with cameras, seals and inspectors inside the factories.
>
> Commit to an answer and one reason.

> [!check]- Answer & Why  
> Usually **B**, if the goal is to stop secret cheating. Legal status decides whether cheating is *unlawful*. Inspection affects whether cheating is *discovered*. A cheater who expects to stay hidden loses little from breaking a binding rule. A is still not worthless: it sets a clear standard, and exposure by a defector or spy would carry a reputation cost. B has its own weakness, which is that a party can lawfully walk away from it.

### Intuition to Formalism

#### Concrete: the fuel that could become a bomb

Some terms first:

- **Uranium enrichment** raises the share of the rare kind of uranium that splits easily (U-235). Natural uranium has about 0.7%, power-reactor fuel about 3–5%, and weapons-grade about 90%.
- A **centrifuge** is a fast-spinning tube that does this sorting. Thousands are linked together.
- The **IAEA** (International Atomic Energy Agency) is the international body that inspects nuclear sites.
- A **declared site** is one the state has told inspectors about. A **hidden site** is one it has not.

Suppose a hypothetical state, Belos, keeps enrichment machines but promises to make only reactor fuel. Its rival, Arden, cannot read minds. Arden can only look for evidence.

**Verification** is the process of collecting and judging evidence on whether a party is keeping specific commitments. Its tools include:

- the state's own declarations of what it has;
- visits by inspectors;
- cameras, seals and sensors that watch continuously;
- swab samples that pick up tiny particles of nuclear material;
- satellite images and other intelligence.

Verification produces **evidence and judgments**. It does not arrest or punish anyone.

**Breakout time** is how long a state would need, after deciding to break its limits, to produce enough weapons-grade material for one weapon. It does *not* include building a warhead or fitting it to a missile.

#### Worked example: the race against the clock

*All numbers here are hypothetical.*

**Step 1: find the breakout time.** Belos has few machines and little stored uranium, so breakout takes 12 months. *Why it matters:* this is the whole window Arden has.

**Step 2: add detection and response.** Inspectors need 1 month to notice and confirm a violation. Arden and its partners need 4 months to organize pressure that could stop it. *Why add them:* noticing alone stops nothing.

**Step 3: compare.**

$$
12 - (1 + 4) = 7 \text{ months to spare}
$$

**Step 4: change one input.** Belos now has many more machines and a large stock of partly enriched uranium, so breakout takes 2.5 months.

$$
2.5 - (1 + 4) = -2.5 \text{ months}
$$

Inspectors still notice. The response now arrives too late. *Why:* the same inspection system became inadequate because the thing it was racing got faster.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 250" role="img" aria-label="Two timelines comparing breakout time with detection plus response time">  
<title>Breakout race (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="250" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="13" fill="`#111111`">  
<text x="10" y="22" font-weight="bold">Breakout race (svg_diagram)</text>  
<text x="10" y="62">Breakout</text>  
<rect x="120" y="50" width="480" height="16" fill="`#c9c9c9`" />  
<text x="360" y="62" text-anchor="middle">12 months</text>  
<text x="10" y="86">Our clock</text>  
<rect x="120" y="74" width="40" height="16" fill="`#f2b134`" />  
<rect x="160" y="74" width="160" height="16" fill="`#5b8def`" />  
<text x="140" y="104" text-anchor="middle">detect</text>  
<text x="240" y="104" text-anchor="middle">respond</text>  
<text x="460" y="87" text-anchor="middle">7 months spare</text>  
<text x="10" y="146">Breakout</text>  
<rect x="120" y="134" width="100" height="16" fill="`#c9c9c9`" />  
<text x="170" y="146" text-anchor="middle">2.5 months</text>  
<text x="10" y="170">Our clock</text>  
<rect x="120" y="158" width="40" height="16" fill="`#f2b134`" />  
<rect x="160" y="158" width="160" height="16" fill="`#5b8def`" />  
<line x1="220" y1="126" x2="220" y2="184" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="4 3" />  
<text x="332" y="170" fill="`#c0392b`">response lands 2.5 months late</text>  
<line x1="120" y1="212" x2="600" y2="212" stroke="`#111111`" />  
<text x="120" y="230" text-anchor="middle">0</text>  
<text x="240" y="230" text-anchor="middle">3</text>  
<text x="360" y="230" text-anchor="middle">6</text>  
<text x="480" y="230" text-anchor="middle">9</text>  
<text x="600" y="230" text-anchor="middle">12</text>  
<text x="360" y="246" text-anchor="middle">months after Belos decides to cheat</text>  
</g>  
</svg>

#### Representational: three gates

```mermaid
flowchart TD
  A["Choose one cheating path"] --> B{"Gate 1: Would it be seen?"}
  B -- "No" --> X["Verification does not deter this path"]
  B -- "Yes" --> C{"Gate 2: Seen and answered before breakout?"}
  C -- "No" --> Y["Warning comes too late"]
  C -- "Yes" --> D{"Gate 3: Is expected cost larger than expected gain?"}
  D -- "No" --> Z["Cheating still pays"]
  D -- "Yes" --> E["This path is deterred"]
```

#### Abstract: the deterrence test

Give complying a payoff of 0. Let:

- $G$ = the cheater's gain if the cheating succeeds;
- $L$ = its loss if caught and answered;
- $q$ = the chance of being caught **and** answered in time.

The expected value of cheating is $(1-q)G - qL$. Cheating is a losing bet when this is below zero. Rearranged:

$$
q > \frac{G}{G+L}
$$

With $G = 10$ and $L = 30$, the threshold is $10/40 = 0.25$. If detection is 0.9 likely and a timely response is then 0.7 likely, $q = 0.9 \times 0.7 = 0.63$. That clears 0.25, so this path is deterred.

In the 2.5-month case, that slow response cannot arrive in time, so $q$ for it is about 0.

**Invariant rule:** test each cheating path separately. A regime that shuts one door but leaves another open has not stopped a determined cheater.

#### Faded example: the hidden site

> [!question] Your turn  
> Belos considers building a hidden site. Construction takes 3 years. In each year, Arden has a 0.2 chance of discovering it, with each year treated as independent. $G = 10$ and $L = 15$.
>
> 1. What is the chance of discovery at some point in the 3 years?
> 2. If a response is certain after discovery, is Belos deterred?
> 3. If Belos thinks a response is only 50% likely after discovery, what changes?

> [!check]- Answer & Why
>
> 1. The chance of missing it all 3 years is $0.8 \times 0.8 \times 0.8 = 0.512$. Discovery is $1 - 0.512 = 0.488$. A weak yearly chance **accumulates**.
> 2. The threshold is $10/25 = 0.4$. Since $0.488 > 0.4$, yes, though not by much.
> 3. $q = 0.488 \times 0.5 = 0.244$, which is below 0.4. No. The inspections and intelligence are unchanged, but a doubtful response destroys the deterrent. Detection and resolve **multiply**.
>
> Independence is a strong assumption. If Belos's concealment fools Arden the same way every year, the real cumulative chance is lower.

### First-Principles Mechanism & Misconceptions

#### Treaty or political commitment?

- A **treaty** is an agreement states intend to be legally binding under international law. Breaking it is unlawful, and its own clauses usually govern exit.
- A **political commitment** is a promise states intend to honor but do not make legally binding. Leaving may carry heavy political costs, but it does not breach the promise as a matter of law.

The 2015 Iran nuclear deal (the **JCPOA**, Joint Comprehensive Plan of Action) was the second kind. The US State Department told Congress that it was neither a treaty nor an executive agreement, and was never signed. A UN Security Council resolution endorsed it and gave some surrounding measures legal effect, so "non-binding" does not mean that no law was involved. [Wikipedia](https://www.wikipedia.org/wiki/Trump_and_JCPOA)

Legal form and verification strength are **separate dials**:

|  | Detailed verification | Little or none |
| --- | --- | --- |
| **Treaty** | US–Russia New START (as first carried out) | Biological Weapons Convention |
| **Political commitment** | Iran deal, 2016–2018 | 2018 US–North Korea Singapore summit statement |

Why choose the weaker legal form? It can be agreed faster and may avoid a ratification fight that would sink it. In the US, a treaty needs approval by two-thirds of the Senate. The price is durability, because a later leader can leave more easily.

#### What the Iran deal could see

The deal cut Iran's enrichment machines sharply, capped its stockpile at 300 kg and enrichment at 3.67%, and aimed to stretch breakout time from about 2–3 months to at least a year during the first decade. That works on **both sides of the race**: the limits slow breakout, and monitoring speeds detection. [manchin.senate.gov](https://manchin.senate.gov/download/overview-of-the-iran-dealpdf&download=1)

| Cheating path | Visibility under the deal `[Inference]` |
| --- | --- |
| Enriching too far at a declared site | High |
| Removing declared material | High |
| Building a hidden enrichment site | Lower |
| Weapon design work using no nuclear material | Lowest |

For hidden sites, inspectors could request access, and a dispute process set a 24-day limit for getting in. Critics argued that this left time to clean up. Defenders answered that swab sampling can find microscopic nuclear traces even after removal attempts. Both points matter: traces of nuclear material can linger, while work that uses no nuclear material leaves none. [manchin.senate.gov](https://manchin.senate.gov/download/overview-of-the-iran-dealpdf&download=1)[armed-services.senate.gov](https://armed-services.senate.gov/download/moniz_07-29-15?download=1)

#### Misconception 1: "Verification must be perfect to be worthwhile"

> [!question] Predict  
> Inspectors would catch only 4 in 10 cheaters in time, and every caught cheater is answered. Is the system useless?

> [!check]- Answer & Why  
> **Refute:** Not necessarily. With $G = 10$ and $L = 30$, deterrence needs only $q > 0.25$, and $q = 0.4$ clears it.
>
> **Repair:** Ask whether detection is good enough *for these stakes and this timeline*. The threshold stays below 1 whenever being caught costs something. But if the gain is enormous, say a leader believes a weapon is vital to survival, the threshold climbs close to 1 and even good inspections may fail.

#### Misconception 2: "An agreement without inspections constrains as much as one with them"

> [!question] Predict  
> A state ratifies a binding ban on biological weapons with no inspection system. What stops a secret program?

> [!check]- Answer & Why  
> **Refute:** Sometimes very little. The Biological Weapons Convention entered into force in 1975 without a formal verification system. The Soviet Union, a party to it, ran a large secret biological weapons program for years, which Russia's President Yeltsin acknowledged in 1992.
>
> **Repair:** Without inspections, $q$ rests on spies, defectors, satellites and accidents. That is above zero but often low. The ban still shapes states that have no wish to cheat and gives others grounds to object. It constrains a *determined, secretive* cheater far less.

#### Misconception 3: "Once cheating is found, international law enforces itself"

The IAEA can report and refer a case. It cannot force open a door. Whether anything follows depends on states choosing to pay the cost of countermeasures, sanctions or other pressure. The inspection body's reach also depends on the access member states actually give it. Gate 3 is a matter of **interests and resolve**.

#### Boundary conditions

- **A freeze needs a baseline.** A June 2026 US–Iran memorandum said Iran would keep its nuclear program as it then stood. If inspectors cannot establish what exists, "unchanged" is very hard to check. The memorandum fell apart within a month amid renewed fighting and mutual blame. [Axios](https://www.axios.com/2026/06/17/read-full-us-iran-deal-memorandum-understanding)[Al Jazeera](https://aljazeera.com/news/2026/8/17/us-iran-memorandum-of-understanding-expires-how-and-why-it-fell-apart)
- **Verification also reassures.** It lets a complying state show that it is complying, which can ease a security dilemma.
- **Access has a price.** Inspectors may learn military secrets, so states bargain hard over where they can go.
- **The formula is a thinking tool.** Real values of $G$, $L$ and $q$ are uncertain estimates.

### Contrasting Cases

| Question | Iran deal (JCPOA) | New START | Biological Weapons Convention (non-example of a verification regime) |
| --- | --- | --- | --- |
| Legal form | Political commitment | Treaty | Treaty |
| What is limited | Uranium, machines, sites | Deployed long-range nuclear weapons | A whole weapon type is banned |
| How checked | IAEA monitoring and access | Data exchanges and on-site inspections | No formal inspection system |
| Main weakness shown | A party could leave | A party could halt inspections | Secret cheating |

**Iran deal.** Before the United States withdrew in 2018, the IAEA had reported that Iran was carrying out its nuclear commitments. **Good verification did not keep a dissatisfied party in.** Iran began exceeding limits in 2019 and later enriched to 60%, and US officials estimated in 2024 that breakout time had fallen to about one or two weeks. UN sanctions were reimposed in September 2025, and the deal is effectively no longer in force. [wikiwand](https://www.wikiwand.com/en/articles/United_States_withdrawal_from_the_Joint_Comprehensive_Plan_of_Action)[everycrsreport](https://www.everycrsreport.com/reports/IF11583.html)

**New START.** This treaty capped each side at 1,550 deployed long-range warheads. Russia stopped allowing on-site inspections by 2023 and announced a suspension, which the United States called unlawful. **Binding form did not get inspectors back in.** The treaty expired in February 2026. [nukes without limits a new era after the end of new start +2](https://cfr.org/articles/nukes-without-limits-a-new-era-after-the-end-of-new-start)

**A case still open (as of late December 2026).** Iran remains a party to the Nuclear Non-Proliferation Treaty, which carries a legal duty to accept IAEA inspection. After strikes on its nuclear sites in June 2025 and from February 2026, the IAEA reported that it could not establish the size, makeup or location of Iran's enriched uranium. The stock in question includes about 440 kg enriched to 60%. A legal duty and physical access are different things. [photonews](https://photonews.com.pk/iran-uranium-transfer-talks-eslami/)[petersworld](https://petersworld.org/iran/nuclear-program/)

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, name the three gates. Then explain in one sentence why imperfect detection can still deter.

> [!check]- Answer & Why  
> Would cheating be **seen**? Would it be seen and answered **before breakout**? Does the expected loss **outweigh** the expected gain? Imperfect detection can deter because the cheater weighs the risk of loss against the gain, so $q$ only has to exceed $G/(G+L)$, which is less than 1 when $L > 0$.

> [!question] 2. Discrimination  
> Proposal P is a ratified treaty capping enrichment machines, checked only by the state's own annual report. Proposal Q is a non-binding pledge with the same cap and continuous IAEA monitoring. Which better prevents a surprise breakout? Which is harder to leave lawfully?

> [!check]- Answer & Why  
> **Q** better prevents surprise, because it produces independent evidence quickly. A self-report is close to cheap talk if the state intends to cheat. **P** is harder to leave lawfully, because it creates a legal duty. Neither guarantees compliance. A strong design would try to combine both.

> [!question] 3. Novel transfer  
> Two rivals are negotiating. State C's breakout time is 4 months. Inspectors would need 1.5 months to confirm a violation, and partners would need 3 months to act. Does the plan work? Give two different fixes and one limit of each.

> [!check]- Answer & Why  
> It fails on timing: $4 - (1.5 + 3) = -0.5$ months.
>
> - **Lengthen breakout** by cutting stockpiles or machines. Limit: C may refuse, or demand large rewards.
> - **Speed detection** with continuous monitoring. Cutting it below 1 month makes the margin positive. Limit: it needs intrusive access, and does little about hidden sites.
> - **Speed the response** by agreeing on penalties in advance, which helps tie hands. Limit: partners may still back out, and a hasty response to a false alarm can escalate.
>
> A positive margin only passes Gate 2. You must still check hidden paths (Gate 1) and whether the penalty is large and believable enough (Gate 3).

> [!question] 4. Spiral link: warning and deception  
> A headline reads: "Inspectors cannot account for the uranium, so it has been moved into a bomb program." Separate observation from inference, and write a better analytic judgment.

> [!check]- Answer & Why  
> **Observation:** inspectors cannot establish where the material is or what state it is in. **Inference not yet supported:** it has been moved into weapons work. Competing hypotheses include buried or inaccessible under damaged sites, destroyed or altered in part, stored unused, or deliberately hidden. This is a **collection gap**. It neither shows diversion nor rules it out.
>
> A better judgment: "We cannot determine the stockpile's status. We have low confidence in any single explanation." Then name diagnostic indicators, such as movement of containers from the sites, new enrichment equipment elsewhere, or sample results after access returns. Consider denial and deception, and do not mirror-image the other side's choices.

> [!question] 5. Spiral link: how agreements break  
> Label each: (a) the US leaves the Iran deal in 2018; (b) Russia announces it is suspending New START in 2023; (c) New START ends in February 2026.

> [!check]- Answer & Why  
> (a) **Withdrawal from a political commitment.** It was not exit under a treaty clause. (b) **A claimed suspension** of a treaty, whose lawfulness was disputed. Saying "suspended" does not settle that it was lawful. (c) **Expiry.** The treaty ran out on its schedule, which is different from breach or withdrawal.

### Retention Anchors

**Primitives**

- **Verification:** evidence and judgment about whether specific commitments are kept.
- **Breakout time:** time from the decision to cheat until enough weapons-grade material for one weapon.
- **Treaty versus political commitment:** legally binding versus promised without legal obligation.

**Causal edges**

- Tighter limits → longer breakout → more time to respond.
- Better access → higher chance and speed of detection.
- Detection × believable response → deterrent effect.
- Higher stakes for the cheater → higher detection and response needed.

**The one test:** For each cheating path, ask: *Seen? In time? Costly enough?*

**Refuted**

- "It must be perfect." It must be good enough for the stakes and the clock.
- "Inspections add little to a signed ban." Without them, secret cheating is much easier.
- "A treaty enforces itself." States decide whether to act, and whether to stay.
