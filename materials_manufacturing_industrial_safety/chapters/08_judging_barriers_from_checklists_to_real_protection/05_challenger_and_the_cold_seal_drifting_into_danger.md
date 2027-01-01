## Challenger and the Cold Seal: Drifting into Danger

### Advance Organizer

In the previous unit, *Why Ticked Boxes Do Not Stop a Blast*, you saw that a completed checklist shows paperwork was done, not that a safeguard will work when needed.

This unit asks how capable, careful people come to accept a safeguard that is visibly **not** working. The answer matters whenever you read an accident report or decide whether a cracked, leaking or out-of-tolerance item may stay in service.

```mermaid
flowchart LR
    A["Material limits"] --> D["Judge the real protection"]
    B["Process and tolerance choices"] --> D
    C["Barriers and their health"] --> D
    D --> E["This unit: how the judging standard itself can slip"]
```

**The case.** On 28 January 1986 the space shuttle Challenger broke apart 73 seconds after launch, killing all seven people aboard. Its two solid rocket boosters (the tall side rockets) were each built from steel segments. Each joint between segments was sealed by two **O-rings**, which are thin rubber loops squeezed into a groove to stop gas escaping. One was the main seal and one the backup.

> [!question] Entry Prediction  
> A seal is designed to suffer **no** damage. On the second shuttle flight it comes back partly burnt away by hot gas. The flight succeeds. Damage recurs on several later flights, and they all succeed too. After 24 successful flights, what does this history best support?
>
> - **A.** The seal has proved it can tolerate some damage.
> - **B.** Each success has made the next flight a little safer.
> - **C.** The seal is not behaving as designed, and its remaining margin is unknown.

> [!check]- Answer & Why  
> **C.** A success shows that the damage did not reach the breaking point *on that day, under those conditions*. It does not show how close it came, or what happens under different conditions. **A** treats luck as a test result. **B** confuses growing familiarity with growing safety: the hardware did not change just because people became used to it.

### Intuition to Formalism

#### Concrete: a rubber ring that must move fast

When a booster ignites, pressure inside it rises sharply and the steel case bulges. The bulge **opens the gap** at each joint in well under a second. The squeezed O-ring must spring back quickly enough to follow the moving steel.

Rubber is a polymer, made of long chains. From *Snapping Clips and Layered Fibers*: a polymer's behaviour depends strongly on temperature, especially on how close it is to its **glass transition temperature**, where it turns stiff and glassy.

The O-ring rubber was not cold enough to turn glassy on launch day. It was cold enough to be **sluggish**: its chain segments rearranged slowly, so it recovered its shape slowly. In tests after the accident, the material sprang back about five times more readily at 24 °C than at −1 °C.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 250" role="img">  
<title>Cold seal schematic (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="250" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="14" text-anchor="middle" fill="`#111111`">  
<text x="120" y="25" font-weight="bold">1. Before ignition</text>  
<text x="360" y="25" font-weight="bold">2. Warm seal, gap opens</text>  
<text x="600" y="25" font-weight="bold">3. Cold seal, gap opens</text>  
</g>  
<g fill="`#9aa5b1`" stroke="`#333333`">  
<rect x="30" y="60" width="180" height="40" />  
<rect x="30" y="130" width="180" height="40" />  
<rect x="270" y="60" width="180" height="40" />  
<rect x="270" y="150" width="180" height="40" />  
<rect x="510" y="60" width="180" height="40" />  
<rect x="510" y="150" width="180" height="40" />  
</g>  
<g fill="`#222222`">  
<ellipse cx="120" cy="115" rx="26" ry="15" />  
<ellipse cx="360" cy="125" rx="22" ry="25" />  
<ellipse cx="600" cy="135" rx="26" ry="15" />  
</g>  
<g stroke="`#d9480f`" stroke-width="5" fill="none">  
<path d="M275 125 L325 125" />  
<path d="M515 110 L675 110" />  
</g>  
<g fill="`#d9480f`">  
<polygon points="336,125 322,117 322,133" />  
<polygon points="688,110 673,102 673,118" />  
</g>  
<g font-family="sans-serif" font-size="13" text-anchor="middle" fill="`#111111`">  
<text x="120" y="85">steel</text>  
<text x="120" y="155">steel</text>  
<text x="120" y="212">O-ring squeezed tight</text>  
<text x="360" y="212">Ring springs back</text>  
<text x="360" y="230">Gas is stopped</text>  
<text x="600" y="212">Ring lags behind</text>  
<text x="600" y="230">Hot gas gets past</text>  
</g>  
</svg>

*Simplified, not to scale, showing one of the two rings. Orange marks hot gas.*

The backup ring sat in the **same cold joint with the same opening gap**. One condition could defeat both, which is a common-cause failure.

#### Representational: what the flight record showed

"Damage" here means either **erosion** (rubber burnt away) or **blow-by** (hot gas getting past a ring, leaving soot). The table covers the joints between booster segments on the 23 earlier flights for which the hardware was recovered and examined.

| Seal temperature at launch | Flights | Flights with damage |
| --- | --- | --- |
| Below about 18 °C (65 °F) | 4 | 4 |
| About 18 °C and above | 19 | 3 |

**Worked Example 1: reading the record**

1. **Cold group:** $4 \div 4 = 100\%$ had damage.
2. **Warmer group:** $3 \div 19 \approx 16\%$ had damage.
3. **Why compare rates?** The warmer group has three damaged flights and the cold group four. Those counts look similar until you divide by how many flights were in each group.
4. **Why keep the clean flights?** The 16 undamaged flights were all in the warmer group. Listing only damaged flights hides this. The eve-of-launch discussion did not lay out the full record.
5. **Check the range:** the coldest earlier seal was about 12 °C (53 °F). The estimate for launch morning was about −1 °C (31 °F), far outside anything flown.
6. **Conclusion:** the record pointed towards cold making damage more likely. Four cold flights cannot fix an exact failure temperature, and nothing showed that −1 °C was safe.

#### Representational: how the standard slid

On the evening before launch, engineers at Thiokol, the booster maker, advised against launching with seals colder than 12 °C. NASA managers challenged the advice. Thiokol's managers then reversed it. One of the engineers, Roger Boisjoly, later testified that they had been put in the position of having to prove the launch was unsafe.

```mermaid
flowchart TD
    A["Design expectation: no seal damage"] --> B["Damage appears"]
    B --> C["Flight succeeds anyway"]
    C --> D["Damage is explained as acceptable"]
    D --> E["'Normal' now includes damage"]
    E -->|"next flight"| B
    E --> F["New condition: severe cold"]
    F --> G["Team must prove danger, not safety"]
    G --> H["Launch proceeds and the seal fails"]
```

#### Abstract: three rules

| Term | Plain meaning | Test question |
| --- | --- | --- |
| **Normalization of deviance** (a term from sociologist Diane Vaughan) | A departure from the expected condition is survived repeatedly until people treat it as normal. | "Was this acceptable *before* we saw it happen and get away with it?" |
| **Reversed burden of proof** | "Show it is safe to proceed" turns into "prove it is unsafe, or we proceed." | "If nobody can settle the question, what happens by default?" |
| **Stop-work authority** | Anyone involved may halt a task they believe is unsafe, without punishment, until safety is properly shown. | "Can this person actually stop it, and who must show what before restarting?" |

The invariant: **when the evidence cannot settle a safety question, the default should be the safe state.**

### First-Principles Mechanism & Misconceptions

#### Why success is weak evidence

Suppose each flight truly had a 1 in 25 chance of disaster, the same every time and independent of the others. The chance of 24 successes in a row would be:

$$
\left(\frac{24}{25}\right)^{24} = 0.96^{24} \approx 0.38
$$

So a system that dangerous would still produce this clean-looking streak more than one time in three. These are illustrative numbers, not an estimate of the shuttle's risk.

#### Misconception: "It has not hurt anyone yet, so it is acceptable"

> [!question] Predict  
> A manager says: "One ring burnt only a third of the way through. So we have a safety factor of three." Do you agree?

> [!check]- Answer & Why  
> **Refute:** a safety factor compares what a part can withstand with what it is designed to experience, using a failure process that is understood. These rings were designed to experience **no** burning. A burn one third deep means an unplanned process is already under way, and nothing guarantees it stops at one third next time.
>
> **Repair:** treat unexpected damage as a finding that needs a mechanism (*why* is it happening?), a known worst case and a fix. Survival supplies none of these. The physicist Richard Feynman, a member of the presidential commission that investigated the accident, made this criticism.

#### Why the burden of proof decides the outcome

New conditions usually come with little data. Some warm flights had also shown blow-by, including one at about 24 °C, so the engineers could not *prove* that cold would cause failure.

| Who must prove their case? | Evidence is unclear | Result |
| --- | --- | --- |
| Those wanting to proceed must show safety | Safety not shown | Wait |
| Those objecting must show danger | Danger not proved | Launch |

The data are identical in both rows. Only the default differs.

#### Where stop-work authority fails

The Thiokol engineers had a voice, but their managers could overrule it. Stop-work authority is a **procedural barrier**: it works only if people use it and others honour it. Schedule pressure can weaken the person objecting, the reviewer and the decision-maker at once. A design that seals reliably in the cold ranks higher in the hierarchy of controls than relying on someone to win an argument at night.

#### Boundary: changing a limit is not always drift

Limits can be revised legitimately. The revision needs an understood mechanism, evidence covering the conditions of use, competent independent review and a written decision **before** the exposure. Drift lets past survival stand in for these.

#### The Swiss cheese view

| Slice | Hole |
| --- | --- |
| Joint design | Gap opened under pressure (latent condition) |
| Backup ring | Exposed to the same cold and movement (common cause) |
| Flight reviews | Repeated damage accepted |
| Launch decision | Burden of proof reversed |

The flight readiness review had been completed. A passed review did not make the seal work.

### Contrasting Cases

|  | **Columbia, 2003** | **Cracked press frame (hypothetical)** | **Non-example: porous casting (hypothetical)** |
| --- | --- | --- | --- |
| Departure | Foam broke off the fuel tank and struck shuttles on earlier flights. | A fatigue crack is found. | A pore exceeds the drawing limit. |
| Reasoning | Strikes became treated as a repair nuisance. | "It has run for months like that." | The flaw is measured and compared with the critical size, allowing for detection limits and growth. |
| Burden | Concerned engineers were pressed to show a danger to the flight. | The mechanic is asked to prove it will break. | Acceptance requires showing adequate margin. |
| Verdict | Both drift and reversed burden. Damaged wing; breakup on return. | Both. Fatigue cracks grow stepwise and can look quiet until sudden final fracture. | **Neither**, if independently reviewed, documented and limited to that part. |

#### The same shortcut in material and process choices

| Claim | Why it fails | Put the burden back |
| --- | --- | --- |
| "The stronger steel must be tougher." | Raising strength often lowers toughness and can raise susceptibility to hydrogen embrittlement. | "Show its fracture toughness and resistance in this environment." |
| "We printed 20 good parts, so printing scales like molding." | Printing lacks molding's steep fall in unit cost with quantity. | "Show the cost and process consistency at full quantity." |
| "Every box is ticked, so a disaster is prevented." | A tick can coexist with a barrier that will not work. | "Show field evidence that it works when demanded." |

For the printing claim, assume a mold costs $12,000 and each molded part $0.50, while each printed part costs $8 with negligible setup. The crossover is $12{,}000 \div (8 - 0.50) = 1{,}600$ parts. At 20,000 parts, molding costs $22,000 and printing $160,000. More printers add capacity, not savings.

#### Worked Example 2: a weeping flange

*A pipe joint carrying flammable solvent has dripped for six weeks. A supervisor says, "Keep running unless you can show it will fail."*

| Step | Judgment | Why |
| --- | --- | --- |
| 1. Name the expectation | The joint should not leak. | Deviance is measured against the intended condition, not last week's. |
| 2. Spot the drift | Six weeks of dripping has become routine. | Time survived has replaced an engineering reason. |
| 3. Spot the burden | Stopping requires proof of failure. | Uncertainty now favours continuing. |
| 4. Identify the limit | The leak could grow and vapor could ignite. | Today's drip does not bound tomorrow's leak. |
| 5. Act | Use stop-work authority, make the area safe, isolate by the approved method. | Halting must not create a new hazard. |
| 6. Set the restart test | Find the mechanism, repair, verify and have it competently reviewed. | Restart requires evidence of safety. |

> [!question] Faded Example  
> A high-level alarm on a storage tank has sounded falsely many times. Operators now silence it and carry on filling. The expectation is that the alarm means "check the level now." Complete the rest: **(a)** where is the drift, **(b)** what would a reversed burden sound like, and **(c)** what should happen before filling continues?

> [!check]- Answer & Why  
> **(a)** Silencing without checking has become normal because earlier alarms were false. **(b)** "Keep filling unless you can prove this one is real." **(c)** Stop the filling safely, confirm the level by an independent means, then repair and proof-test the alarm (deliberately check that it responds correctly). A false alarm is itself a fault: it trains people to ignore the true one.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a run of successful operations does not show that a known deviation is safe.

> [!check]- Answer & Why  
> Each success shows only that failure did not occur under that occasion's conditions. It does not reveal the remaining margin, cover conditions never experienced or show that the damage process is bounded. A dangerous system can produce many successes in a row.

> [!question] 2. Discrimination  
> Classify each as drift, reversed burden, or sound practice.
>
> - **P.** "These parts are always 0.1 mm oversize. Just force them in."
> - **Q.** A new supplier's material is proposed. The team says, "Use it unless testing staff can show it is worse."
> - **R.** A tolerance is widened after assembly trials and worst-case stack-up show the function is protected, with independent approval.

> [!check]- Answer & Why  
> **P: drift.** A repeated departure is handled by a habit, with no evidence about the stress that forcing adds. **Q: reversed burden.** It is reversed even without any history of anomalies, because an unproved change proceeds by default. **R: sound practice.** The limit changed on evidence about function, through review, not because nothing had gone wrong yet.

> [!question] 3. Novel transfer  
> A welded steel lifting bracket outdoors has a small crack at the weld toe. It has carried loads for two summers. Tonight will be −25 °C, far colder than any earlier use. The steel's Charpy (impact) test results at that temperature are unknown. The site lead says, "It has never failed. Show me it will." Give your judgment and action.

> [!check]- Answer & Why  
> **Do not lift with it.** This has both drift (a crack treated as normal) and a reversed burden. The material limits are serious: repeated loading can grow the crack, the weld toe concentrates stress and may hold residual stress, and many structural steels become brittle below a transition temperature. Past warm-weather service does not cover this condition.
>
> Use stop-work authority, make any suspended load safe and tag the bracket out. Returning it to service needs the crack assessed by non-destructive testing, a proper repair or replacement, evidence of adequate toughness at the service temperature and competent review. You do not need to prove it *will* break.

> [!question] 4. Spiral link: polymers  
> Why could cold defeat the O-ring even without cracking or shattering it?

> [!check]- Answer & Why  
> Sealing depended on **how fast** the rubber recovered, not only on whether it stayed intact. Cold slowed the movement of its polymer chain segments, so it could not follow the opening gap quickly enough. A polymer can lose its function well above its glass transition temperature.

> [!question] 5. Spiral link: Flixborough  
> At Flixborough in 1974, a temporary bypass pipe ran for about two months before it failed, and the explosion killed 28 people. Why was that period of operation not evidence that the pipe was adequate?

> [!check]- Answer & Why  
> Surviving two months did not replace a design calculation, a suitable test or competent review of the modification. It showed only that the failing combination of conditions had not yet done its damage. A temporary change needs to be shown safe **before** use, through management of change.

### Retention Anchors

**Primitives**

- **Normalization of deviance:** survived departures become "normal."
- **Reversed burden of proof:** "prove danger" replaces "show safety."
- **Stop-work authority:** the power to halt, with evidence of safety required to restart.

**Causal edges**

- Anomaly + success + no understood mechanism → wider sense of "normal."
- Unclear evidence + burden on the objector → work proceeds.
- Cold → slower rubber recovery → seal cannot follow the gap.
- Shared condition → main and backup seals can both be defeated.

**Refuted shortcuts**

- "No harm yet" does not mean acceptable.
- "Stronger" does not mean tougher.
- Printing does not gain molding's economies of scale.
- A ticked checklist does not prove a working barrier.

**Carry this question:** *"What shows this is safe under the conditions it is about to face?"*
