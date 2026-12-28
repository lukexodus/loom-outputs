## 'Speed Limit 40' vs 'Drive Reasonably': Rules and Standards

### Advance Organizer

You have three tools already:

- **Law on paper vs law in action** (ch01.it01): what a sign says and what happens on the street can differ.
- **Risk allocation** (ch01.it02): the borrowed camera showed that a rule decides who bears a loss.
- **Purpose and loopholes** (ch01.it03): "No vehicles in the park" showed that words can catch too much, catch too little, or be met while the point is defeated.

This unit asks a design question. Before anyone breaks or enforces a rule, its writer chooses **what kind of line to draw**. That choice affects how easily the rule is dodged, what it costs to apply, how it handles odd situations, and who has to guess.

> [!question] Entry Prediction  
> Two streets run past two schools. Street A's sign says **"Speed Limit 40"** (km/h). Street B's sign says **"Drive Reasonably."** Each has the same fine and the same police officer.
>
> Commit to an answer for each:
>
> 1. On which street can a driver more easily do something dangerous and still obey the words?
> 2. On which street is a ticket cheaper to prove?
> 3. In thick fog, which sign protects children better?
> 4. On which street does a driver know less, before driving, about whether they are breaking the law?

> [!check]- Answer & Why
>
> 1. **Usually A.** At 40 in thick fog, a driver obeys the number while endangering people.
> 2. **A.** The officer measures a speed and compares it with 40. On B, the officer must also show why that speed was unreasonable there and then.
> 3. **Probably B, on paper.** "Reasonably" can demand 15 in fog. It helps only if drivers judge well or expect to be held to it.
> 4. **B.** The exact line is not known until someone judges the drive afterward.
>
> No sign wins all four. That trade is the subject of this unit.

---

### Intuition to Formalism

#### Stage 1: The concrete road

Picture one road at four times. The speed that is actually safe changes. The number on the sign does not.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 325" width="100%" role="img" aria-label="A flat speed limit of 40 compared with a safe speed that falls from 60 to 20 across four situations (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Flat rule versus changing safe speed (svg_diagram)</title>  
<line x1="70" y1="260" x2="610" y2="260" stroke="currentColor" stroke-width="1" />  
<line x1="70" y1="50" x2="70" y2="260" stroke="currentColor" stroke-width="1" />  
<text x="20" y="40" fill="currentColor">km/h (illustrative)</text>  
<line x1="70" y1="140" x2="610" y2="140" stroke="`#3b82f6`" stroke-width="3" stroke-dasharray="9 6" />  
<text x="76" y="158" fill="currentColor">sign: 40</text>  
<line x1="130" y1="80" x2="130" y2="140" stroke="`#f59e0b`" stroke-width="10" opacity="0.65" />  
<line x1="410" y1="140" x2="410" y2="185" stroke="`#ef4444`" stroke-width="10" opacity="0.65" />  
<line x1="550" y1="140" x2="550" y2="200" stroke="`#ef4444`" stroke-width="10" opacity="0.65" />  
<polyline points="130,80 270,140 410,185 550,200" fill="none" stroke="`#22c55e`" stroke-width="3" />  
<circle cx="130" cy="80" r="6" fill="`#22c55e`" /><circle cx="270" cy="140" r="6" fill="`#22c55e`" /><circle cx="410" cy="185" r="6" fill="`#22c55e`" /><circle cx="550" cy="200" r="6" fill="`#22c55e`" />  
<text x="130" y="68" fill="currentColor" text-anchor="middle">safe: 60</text>  
<text x="270" y="125" fill="currentColor" text-anchor="middle">safe: 40 (fits)</text>  
<text x="410" y="206" fill="currentColor" text-anchor="middle">safe: 25</text>  
<text x="550" y="222" fill="currentColor" text-anchor="middle">safe: 20</text>  
<text x="145" y="102" fill="currentColor">too strict:</text>  
<text x="145" y="119" fill="currentColor">bans safe driving</text>  
<text x="490" y="98" fill="currentColor" text-anchor="middle">too loose:</text>  
<text x="490" y="115" fill="currentColor" text-anchor="middle">allows danger</text>  
<text x="130" y="282" fill="currentColor" text-anchor="middle">Empty, clear night</text>  
<text x="270" y="282" fill="currentColor" text-anchor="middle">Dry afternoon</text>  
<text x="410" y="282" fill="currentColor" text-anchor="middle">School pickup</text>  
<text x="550" y="282" fill="currentColor" text-anchor="middle">Thick fog</text>  
<text x="340" y="312" fill="currentColor" text-anchor="middle">Dashed line = posted number. Solid line = speed that serves the purpose.</text>  
</svg>

The orange gap is **over-inclusion**: the rule forbids something its purpose does not care about. The red gaps are **under-inclusion**: the rule permits something its purpose is against.

#### Stage 2: When does the line get drawn?

```mermaid
flowchart TB
    subgraph R["Speed Limit 40"]
        R1["Lawmaker fixes the line: 40"] --> R2["Driver knows the line, then acts"] --> R3["Enforcer measures and compares"]
    end
    subgraph S["Drive Reasonably"]
        S1["Lawmaker states the goal"] --> S2["Driver estimates the line, then acts"] --> S3["Enforcer alleges it was unreasonable"] --> S4["Court or tribunal draws the line for these facts"]
    end
```

#### Stage 3: The general idea

- A **bright-line rule** fixes the line in advance, using facts that are easy to check. *"Over 40 is a violation."*
- An **open-ended standard** names a quality or goal and leaves the line to be judged case by case, after the conduct. *"Drive reasonably."*
- **Predictability versus fit** is the usual trade between them. *Predictability* means you can tell the legal result before you act. *Fit* means the results match the rule's purpose in the situations that actually arise.

| Usual tendency | Bright-line rule | Open-ended standard |
| --- | --- | --- |
| Predictability | Higher | Lower |
| Fit on unusual facts | Worse | Better, if the judge judges well |
| Easiest way to game it | Stay just inside the line while doing the harm | Dispute the facts and argue your conduct was fine |
| Cost to write | More: someone must pick the line | Less: state the goal |
| Cost to apply each time | Less | More |
| Main burden | Those in unusual situations get a poor result | Actors and affected people must guess |

These are tendencies, not guarantees. Many real rules sit between the two ends.

---

### First-Principles Mechanism and Misconceptions

#### Why the trade happens

A bright-line rule does the thinking **once, early**. The writer cannot foresee every fog, emergency, or empty road, so some cases will not fit.

A standard does the thinking **again in each case, late**. The judge can see the fog, but the driver could not know for certain what the judge would later say.

So the deciding question is often **how many similar cases there will be**. Suppose (invented numbers):

- A rule costs $60,000 to research and write, then $20 per case to apply.
- A standard costs $10,000 to write, then $220 per case.

For $n$ cases, the two cost the same when

$$
60{,}000 + 20n = 10{,}000 + 220n
$$

$$
200n = 50{,}000 \quad\Rightarrow\quad n = 250
$$

With 1,000 cases, the rule costs $80,000 and the standard $230,000. With 50 cases, the rule costs $61,000 and the standard $21,000.

**Boundary:** this counts only writing and applying costs. A cheap rule that often gives harmful results can still be the worse choice. Frequent, similar events favor rules. Rare, varied events favor standards.

#### Who bears the uncertainty?

Take a driver choosing 55 km/h, with a $150 fine. In 100 such trips, police stop the driver 20 times.

| Sign | Stops that end in a fine | Total fines per 100 trips | Expected fine per trip |
| --- | --- | --- | --- |
| Limit 40 | 20 of 20 | $3,000 | $30 |
| Drive Reasonably | 6 of 20 (assumed) | $900 | $9 |

The fine and the chance of being stopped are identical. The standard's expected fine is lower here because a stop does not reliably lead to losing.

A cautious driver may still slow down a lot under a standard, because the result cannot be known. A bold driver may treat the doubt as room to speed. In both cases, the driver carries the guessing before acting. Pedestrians also carry some of it, since they cannot tell what drivers will count as reasonable.

#### A real test: Montana

For a time after Congress repealed the federal speed limit in December 1995, Montana had no daytime number for cars. Its law told drivers to go no faster than was reasonable and proper under the conditions. [deseret](https://www.deseret.com/1998/12/24/19420381/montana-s-speed-law-too-vague-court-says-br-reasonable-and-proper-rule-called-unconstitutional)[caselaw.findlaw.com](https://caselaw.findlaw.com/mt-supreme-court/1110919.html)

A driver, Rudy Stanko, was ticketed for going 85 mph. In December 1998 the Montana Supreme Court ruled for him, 4 to 3. The holding was that the speed wording failed to tell drivers fairly how fast was too fast to be a punishable offense. One dissenting justice answered that 85 on that road, with its frost heaves, hills and curves, was plainly unreasonable. The legislature then set a daytime limit of 75 in 1999. [Please ensure Javascript is enabled for purposes of website accessibility +4](https://nclawyersweekly.com/?p=54478)

Do not over-read this case. It concerned a punishable traffic offense under Montana's constitution. It does not mean standards are unlawful in general. Claims for money after an injury very often ask whether someone acted with reasonable care.

#### Misconception: "A more precise rule is always a better rule"

> [!question] Predict  
> A council wants a better rule than "40." It proposes: "40 when dry, 33 in rain, 24 when visibility is under 100 metres, and 28 within 200 metres of a school from 2:45 to 3:30." Is this automatically better?

> [!check]- Answer & Why  
> **No.**
>
> **Refute:** The new rule is more precise, but drivers and officers must now check rain, visibility, distance, and time. Proof costs more. A child crossing at 3:31 is outside the school condition. Smoke, a stalled truck, or a street fair may not be covered at all.
>
> **Repair:** *Precise* describes how sharply the line is drawn. It does not say the line is in the right place. Judge a rule by predictability, fit, cost to apply, and behavior it produces.

#### Two related traps

**"A stricter rule always raises compliance."** Cut the limit from 40 to 20 and keep the same patrols. Obeying now costs each driver more time, while the chance of being caught is unchanged. In this compliance-as-a-choice model, some drivers who obeyed 40 will ignore 20. Average speed might still fall, but the share obeying can drop. [Inference]

**"The law is whatever the text says."** A crisp "40" that nobody enforces may change little. The wording sets what an enforcer *can* prove. Whether anyone acts affects what drivers *do*.

---

### Contrasting Cases

#### Worked example: a lease clause

A landlord wants neighbors to have quiet. Compare two clauses:

- **A:** "No more than 2 overnight guests on any night."
- **B:** "The tenant must not unreasonably disturb other residents."

| Step | Reasoning | Why this step matters |
| --- | --- | --- |
| 1. Find the purpose | Protect neighbors' quiet | Fit can only be measured against a purpose |
| 2. Locate the line | A: fixed at signing. B: judged after the disturbance | This separates rule from standard |
| 3. Try to game it | A: ten guests party loudly and leave at 1 a.m. None stays overnight | The words are met and the purpose is defeated |
| 4. Price the proof | A: count who stayed. B: noise, hour, frequency, witnesses | B usually costs more to enforce |
| 5. Try unusual facts | A: three silent relatives sheltering from a flood break it | A is over-inclusive here |
| 6. Locate the uncertainty | B: tenant and neighbors cannot be sure in advance | A trades that doubt for a risk of poor fit |

**Verdict:** A is more predictable, cheaper to prove, and easier to sidestep. B follows the purpose more closely but invites argument. A landlord could use both clauses together. The tenant would then have to satisfy each one.

#### Your turn: a shared driveway

Ana owns a strip of land. Ben has a right to drive across it to reach his house. So "owning the strip" is not one all-or-nothing right: Ana owns it, and Ben holds a particular use of it.

- **A:** "Ana may not park on the strip for more than 15 minutes."
- **B:** "Ana must not unreasonably block Ben's access."

Given: the purpose is Ben's ability to get through. A is fixed in advance, B is judged afterward, and A is cheaper to prove.

> [!question] Complete the last three steps
>
> 1. How could Ana game A?
> 2. Ben needs to rush to hospital. Ana has been parked there for 10 minutes and is away from her car. What does each clause say?
> 3. Who bears the uncertainty under B?

> [!check]- Answer & Why
>
> 1. She parks for 14 minutes, moves briefly, and parks again. She meets a per-stay reading of the words while Ben remains blocked much of the day.
> 2. A is not broken, because 10 is less than 15. This is under-inclusion. B may well be broken, but the answer depends on facts such as whether Ana knew of the need and could move quickly.
> 3. Both neighbors. Ana cannot be sure which stops are allowed, and Ben cannot be sure that he will win if he complains. Ben must also act to enforce it.

#### An agency rulemaking fight

A workplace safety agency is writing a fall-protection regulation (hypothetical).

- **Rule:** "Guardrails are required at any edge 1.2 metres or higher."
- **Standard:** "Employers must provide adequate protection against falls."

A worker group might favor the rule because a tape measure proves a breach. A roofing firm with unusual roofs might favor the standard because a safety line could protect better than a rail. Yet a small firm might prefer the number because it cannot afford to argue about "adequate." Which side a party takes depends on its facts, not on a fixed loyalty to rules or standards. [Inference]

The rule misses a 1.1 metre drop onto sharp metal. The standard can reach it.

#### Non-example: long and detailed is not the same as bright-line

> "The tenant shall keep all walls, floors, windows, fixtures, cupboards and appliances in a reasonably clean condition."

This lists many objects precisely, but **how clean is enough** is still judged later. It is a standard. Compare: "The tenant shall have the carpets professionally cleaned before leaving and give the landlord the receipt." That is a bright-line rule, because checking it is simple.

---

### Exit Check

Answer from memory before opening each box.

> [!question] 1. Mechanism recall  
> Why is a bright-line rule usually cheaper to apply but worse on unusual facts? Use the idea of *when* the line is drawn.

> [!check]- Answer & Why  
> The line is chosen before the conduct, so the enforcer only checks a few facts against it. For the same reason, the line cannot respond to circumstances the writer did not foresee or chose to leave out. Speed and narrowness of checking buy the savings and cause the misfit.

> [!question] 2. Discrimination  
> Label each a bright-line rule or an open-ended standard:  
> (a) "Return the car with a full tank."  
> (b) "Return the car in acceptable condition."  
> (c) "A seller must give notice of defects within a fair time."  
> (d) "A buyer has 7 days from delivery to report defects."

> [!check]- Answer & Why  
> (a) **Rule:** check the fuel gauge.  
> (b) **Standard:** "acceptable" must be judged.  
> (c) **Standard:** "fair time" depends on circumstances.  
> (d) **Rule:** count the days from delivery.
>
> The test is not the topic or the length. Ask whether the line was fixed in advance.

> [!question] 3. Novel transfer  
> A large landlord expects 400 disputes over wall damage.
>
> - **Rule:** "$5 is deducted for each nail hole." It costs $8,000 to set up and $30 per dispute.
> - **Standard:** "Deductions are allowed for damage beyond normal wear." It costs $2,000 to set up and $150 per dispute.
>
> Find the break-even number of disputes. Then say which is cheaper at 400, how a tenant might do harm the rule misses, and who carries uncertainty under the standard.

> [!check]- Answer & Why  
> $8{,}000 + 30n = 2{,}000 + 150n$ gives $120n = 6{,}000$, so $n = 50$.
>
> At 400 disputes, the rule costs $20,000 and the standard $62,000. The rule is cheaper to run.
>
> It misses damage that is not a nail hole, such as one large gouge (under-inclusion). It may also charge for tiny pin marks if they count as nail holes, even though they barely matter (possible over-inclusion).
>
> Under the standard, both tenant and landlord must guess what counts as normal wear. The tenant may feel it more if the landlord already holds the deposit, because the tenant must then act to recover it. A final design choice still depends on how costly the misfit is.

> [!question] 4. Spiral link  
> A town's "Speed Limit 40" is ignored because nobody patrols. A councillor says: "Replace it with 'Drive Reasonably' and the problem is solved." Evaluate this using law in action and the purpose behind the rule.

> [!check]- Answer & Why  
> It does not solve the stated problem. The missing piece is a realistic chance of enforcement, and changing the wording does not add it. A standard is also usually harder to prove, so enforcement may become even less likely.
>
> It could improve fit on paper, since "reasonably" covers fog and school pickup. For behavior to change, drivers need a reason to slow: their own judgment, social pressure, or an expected consequence. One option is to keep the number, add a duty to slow further in hazards, and enforce both. That gives a clear ceiling and covers some cases the number misses, at the price of some uncertainty below 40.

---

### Retention Anchors

**Primitives**

- **Bright-line rule:** the line is fixed before the conduct.
- **Open-ended standard:** the line is judged for the case afterward.
- **Predictability versus fit:** knowing the result early often costs accuracy in unusual cases.

**Causal edges**

- Fixed line → easy checking → cheaper application.
- Fixed line → unforeseen facts stay outside it → over-inclusion, under-inclusion, loopholes.
- Later judgment → responds to facts → actors must guess.
- Many similar cases → writing a good rule is more likely to pay off.
- No credible enforcement → either wording may do little.

**Refuted**

- More precise does not mean better.
- Stricter does not guarantee more compliance.
- Text alone does not tell you what people will do.
- Owning land is not one indivisible right: others can hold particular uses of it.

**Four checks to run on any clause:** How could it be gamed? What must be proved? What odd case breaks it? Who has to guess?
