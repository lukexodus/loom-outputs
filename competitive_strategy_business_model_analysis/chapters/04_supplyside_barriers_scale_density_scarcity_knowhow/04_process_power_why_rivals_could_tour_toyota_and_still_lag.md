## Process Power: Why Rivals Could Tour Toyota and Still Lag

### Advance Organizer

This chapter asks what stops a rival on the **supply side**, meaning in how a product gets made and delivered. This unit covers the barrier that is easiest to claim and hard to prove: "we're just better at making it."

Two ideas to carry in:

- **Operational effectiveness** (doing the same activities better) usually gets imitated, and the gains pass through to customers.
- **The entrant's cost handicap** from scale depends on how large an efficient operation must be compared with the size of the market.

The problem now is to **separate know-how that rivals need years to rebuild from best practices they can buy next quarter.**

> [!question] Entry Prediction  
> In 1984, General Motors (GM) and Toyota formed a **joint venture** (a business the two owned together) called NUMMI. It reopened a California car plant that GM had closed, one known for poor quality and bitter labour relations. Toyota ran the production methods, and GM could send its managers in to learn.
>
> Predict two things. Would the reopened plant improve much? Would GM's *other* plants match it within a few years? Write one reason for each.

> [!check]- Answer & Why  
> **The plant improved dramatically. GM's other plants were far slower to follow.** GM had access that most rivals could only dream of, so "they couldn't see how it worked" does not explain the lag. Keep your reasons and compare them with the mechanism below.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the cord anyone can install

Toyota factories have an **andon cord**, which a worker pulls to flag a problem, stopping the line if it cannot be fixed quickly. A visiting rival can buy a cord and hang it up within a week.

The cord only works if a chain of other things is true. Workers must trust that pulling it will not get them blamed. A team leader must arrive within seconds. Someone must trace the cause and fix it so that it does not recur. Managers must accept lost output today for fewer defects later. None of that comes in the box.

An MIT study using 1986 data compared three assembly plants:

| Plant | Adjusted labour hours per car | Defects per 100 cars |
| --- | --- | --- |
| GM Framingham (a typical GM plant) | 31 | 130 |
| NUMMI (Toyota methods, American workers) | 19 | 45 |
| Toyota Takaoka (Japan) | 16 | 45 |

NUMMI's gains came with heavy coaching: Toyota sent trainers, and hundreds of American team leaders trained in Japan. GM meanwhile spent heavily on robots and automation elsewhere, yet took many years to close much of the gap. `[Inference]` Slow transfer of unwritten routines was a major cause, alongside labour relations and management incentives.

#### Representational: what the visitor sees and misses

| Visible on a tour | What makes it work | Can a rival buy it? |
| --- | --- | --- |
| Andon cord | Trust and fast help | Cord yes, trust no |
| Small stocks of parts | Suppliers and teams that fix problems quickly | Rule yes, ability slowly |
| Written work instructions | Workers who keep rewriting them | Paper yes, habit slowly |

The right-hand column is **tacit know-how**: skill that people use but cannot fully write down, passed on mainly by working alongside those who have it. Its opposite is **codified** knowledge, meaning written or built into something, such as a manual or a machine.

This also extends **activity system and fit**: the pieces support each other, so copying one delivers little.

```mermaid
flowchart TD
    A[Firm makes more units] --> B[People find better ways]
    B --> C{Where does the improvement live?}
    C -->|Machine, manual or vendor| D[Rival buys or copies it]
    C -->|A few star employees| E[Stars can leave or demand the gain]
    C -->|Linked team routines, mostly unwritten| F[Rival must rebuild by practice]
    D --> G[Savings pass to customers]
    E --> H[Firm may not keep the value]
    F --> I[Gap can last years]
```

#### The learning curve: a worked example

A **learning curve** describes how cost per unit falls as **cumulative output** (all units ever made) rises. On an **80% curve**, each *doubling* of cumulative output leaves unit cost at 80% of what it was.

This differs from economies of scale, which depend on how much you make **per period**. Learning depends on how much you have made **in total**.

**Setup (invented numbers).** The 1,000th unit costs $100 to make. A leader has made 8,000 units and an entrant 1,000. Both are on the same 80\% curve, the price is $70, and all cost here is variable.

**Step 1: Count the leader's doublings**, because cost falls per doubling and not per unit. Going 1,000 → 2,000 → 4,000 → 8,000 is three doublings.

**Step 2: Apply 80% three times.** Cost goes $100 → $80 → $64 → $51.20.

**Step 3: Compare contribution per unit.** The leader earns $70 − $51.20 = $18.80. The entrant loses $100 − $70 = $30. This is a real cost advantage today.

**Step 4: Run time forward.** The leader makes 8,000 more units, reaching 16,000. The entrant makes only 7,000 more, reaching 8,000.

- Leader: one more doubling, so $51.20 × 0.8 = $40.96.
- Entrant: three doublings, so $51.20.
- The gap falls from $48.80 to $10.24.

**Why:** the firm behind can double its experience with far fewer units than the firm ahead. The catch is that the entrant must survive the loss-making units first, and the leader can cut price to make that hurt more.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 330" role="img" aria-label="An 80 percent learning curve where each equal horizontal step is a doubling of cumulative output" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Learning curve: equal steps are doublings (svg_diagram)</title>  
<text x="300" y="20" text-anchor="middle" font-size="14" fill="currentColor">80% learning curve (svg_diagram)</text>  
<line x1="60" y1="270" x2="570" y2="270" stroke="currentColor" />  
<line x1="60" y1="40" x2="60" y2="270" stroke="currentColor" />  
<polyline points="80,50 190,94 300,129 410,157 520,180" fill="none" stroke="currentColor" stroke-width="2.5" />  
<circle cx="80" cy="50" r="5" fill="currentColor" />  
<circle cx="190" cy="94" r="3" fill="currentColor" />  
<circle cx="300" cy="129" r="3" fill="currentColor" />  
<circle cx="410" cy="157" r="5" fill="currentColor" />  
<circle cx="520" cy="180" r="5" fill="currentColor" />  
<text x="92" y="50" font-size="12" fill="currentColor">Entrant today: $100</text>  
<text x="202" y="90" font-size="12" fill="currentColor">$80</text>  
<text x="312" y="124" font-size="12" fill="currentColor">$64</text>  
<text x="370" y="142" font-size="12" fill="currentColor">Leader today: $51.20</text>  
<text x="410" y="182" text-anchor="middle" font-size="12" fill="currentColor">Entrant later: $51.20</text>  
<text x="515" y="204" text-anchor="middle" font-size="12" fill="currentColor">Leader later: $40.96</text>  
<text x="80" y="288" text-anchor="middle" font-size="12" fill="currentColor">1,000</text>  
<text x="190" y="288" text-anchor="middle" font-size="12" fill="currentColor">2,000</text>  
<text x="300" y="288" text-anchor="middle" font-size="12" fill="currentColor">4,000</text>  
<text x="410" y="288" text-anchor="middle" font-size="12" fill="currentColor">8,000</text>  
<text x="520" y="288" text-anchor="middle" font-size="12" fill="currentColor">16,000</text>  
<text x="315" y="312" text-anchor="middle" font-size="12" fill="currentColor">Cumulative units (each step doubles)</text>  
<text x="18" y="155" text-anchor="middle" font-size="12" fill="currentColor" transform="rotate(-90 18 155)">Cost per unit</text>  
</svg>

#### Your turn: faded example

> [!question] Finish the calculation  
> On a **90% curve**, the 2,000th unit costs $200. A leader has made 16,000 units, so its cost is $200 → $180 → $162 → $145.80. A follower has made 4,000.
>
> 1. What is the follower's cost now, and what is the gap?
> 2. The leader reaches 32,000 and the follower reaches 16,000. What is the new gap?
> 3. Who produced more units during that stretch?

> [!check]- Answer & Why
>
> 1. The follower has one doubling (2,000 → 4,000), so its cost is $200 × 0.9 = **$180**. The gap is **$34.20**.
> 2. The leader's cost is $145.80 × 0.9 = **$131.22**. The follower's is **$145.80**. The gap is **$14.58**.
> 3. The **leader** did: 16,000 units against 12,000. The follower still gained ground because it got two doublings while the leader got one.

#### Abstract: the invariant rule

With $C_0$ as the starting unit cost, $r$ as the share of cost left after each doubling (0.8 on an 80% curve), and $n$ as the number of doublings:

$$
C_n = C_0 \times r^{n}
$$

**Process power** is an advantage built into how an organisation works, giving lower cost or a better product, that rivals can match only through long, sustained effort. Strategy writer Hamilton Helmer uses the term in *7 Powers* and treats it as rare.

It must pass the **benefit-and-barrier test**:

1. **Benefit:** a measurable cost or quality gap that persists.
2. **Barrier:** it sits in many linked routines and tacit know-how.
3. **Slow rebuild:** a funded, motivated rival needs years, even when it can look.

**A learning curve is a path of cost reduction. Process power is a barrier to travelling that path.** You can have the first without the second.

### First-Principles Mechanism & Misconceptions

#### Why money cannot simply compress the time

Each routine is learned by solving real problems, and many routines depend on one another. A supplier's reliability lets a team hold fewer parts, fewer parts expose problems sooner, and exposed problems teach the team. A rival can fund all of this but cannot order the accumulated practice for delivery. Even the willing learner must often unlearn old habits first.

#### Misconception 1: "Any well-run operation has process power"

> [!question] Predict  
> A **direct-to-consumer** seller (one selling straight to shoppers, with no retail store in between) hires an outside warehouse firm and buys its routing software. Delivery drops from five days to two, and profit margin rises. Is this process power?

> [!check]- Answer & Why  
> **Refute:** No. There is a benefit but no barrier. Any rival can sign a similar contract, perhaps next quarter.
>
> **Repair:** Ask "what stops a rival from buying this?" before asking how impressive it is. As rivals adopt it, expect the gain to reach shoppers as faster delivery or lower prices. It was operational effectiveness, worth doing but not a moat.

This is the loom lesson again. Operational excellence is not automatically strategy. Process power is the narrow case where excellence is *so slow to copy* that it protects profit.

#### Misconception 2: "Whoever starts down the learning curve first stays ahead forever"

> [!question] Predict  
> A memory-chip maker leads in early production. Name two ways a later rival could erase its cost advantage.

> [!check]- Answer & Why  
> **Refute:** Intel was an early leader in DRAM, a common type of memory chip, yet left that business in 1985 as Japanese producers overtook it. Several forces were at work, including heavy rival investment and falling prices. A study of DRAM makers by Irwin and Klenow found that:
>
> - firms learned from each other's production, though more from their own
> - learning carried over only weakly from one chip generation to the next
>
> **Repair:** An early lead lasts only if learning stays inside the firm *and* stays relevant. Common answers are leakage (hired staff, equipment vendors, consultants), a new generation that restarts the curve, and the follower's faster doublings.

#### Boundary conditions: where process power breaks

| Break point | What happens | Possible counter-move by a rival |
| --- | --- | --- |
| New production technology | Old practice matters less | Start the new curve early |
| Know-how can be transplanted | Coaches carry routines across | Partner with or hire experienced teams |
| Growth outruns teaching | Routines thin out | Press on quality while the leader is stretched |
| Staff loss or production pauses | Knowledge is forgotten | Recruit the departing people |

On the third row, Toyota's president told the US Congress in 2010, amid large safety recalls, that he feared the company had grown too quickly. Rivals also narrowed Toyota's productivity lead over the following decades of adopting similar methods. A slow-to-copy advantage can still erode.

### Contrasting Cases

| Question | Toyota production system | Early DRAM leader | Well-run mattress seller (invented non-example) |
| --- | --- | --- | --- |
| Benefit? | Fewer hours, fewer defects | Lower cost from experience | Cheaper, faster shipping |
| Where does know-how live? | Linked team routines | Partly in process and equipment, partly in people | Vendor contract and software |
| How does a rival get it? | Years of practice and coaching | Own output, leakage, next generation | Signs the same contract |
| What happens to profit? | Advantage lasted for years, then narrowed | Lead proved fragile | Gains competed away |
| Verdict | **Process power** | **Learning curve, weak barrier** | **Best practice, no barrier** |

The useful contrast is not good management against bad. The DRAM leader and the mattress seller may both be skilled. The difference is **how long a capable rival needs to get the same result**.

A quick **imitation-cost audit** for any "we execute better" claim:

1. What is the measured gap in cost or quality?
2. Can a rival buy it, hire it or read it?
3. Who has tried to copy it, for how long, and with what result?
4. What change would restart the curve?

### Exit Check (Unassisted Production)

Answer from memory before opening each check.

> [!question] 1. Mechanism recall  
> Why can a rival copy every visible tool in a factory and still have higher costs?

> [!check]- Answer & Why  
> The tools are the visible, codified part. Results also depend on tacit know-how and on routines that support each other, which are rebuilt only through practice. A full answer names both **tacitness** and **interdependence**. "The leader keeps it secret" misses the point, since Toyota allowed visitors.

> [!question] 2. Discrimination  
> Which is the strongest process-power candidate?
>
> - **A.** A café chain cut queues using new ordering software.
> - **B.** A glass maker has had half its rivals' defect rate for 12 years, although rivals bought the same furnaces and hired two of its engineers.
> - **C.** A restaurant depends on one chef whose skill nobody can copy.

> [!check]- Answer & Why  
> **B.** It shows a lasting benefit plus failed, funded attempts to copy it. You would still check for other explanations, such as better raw materials that only it can get.
>
> **A** can be bought. **C** involves tacit know-how, but it lives in one person, who can leave or demand higher pay. That is at most a cornered resource, and only if the restaurant keeps some of the value.

> [!question] 3. Novel transfer  
> A maker of custom dental aligners pitches: "We have made 400,000 sets and our nearest rival 50,000. Our unit cost is $60. They can never catch up." Both follow an 80% curve.
>
> (a) Estimate the rival's cost. (b) Find the gap once the leader reaches 800,000 and the rival 400,000. (c) Judge the pitch, and name one counter-move and one piece of evidence you would request.

> [!check]- Answer & Why  
> **(a)** From 50,000 to 400,000 is three doublings, so $0.8^3 = 0.512$. The rival's cost is $60 ÷ 0.512 ≈ **$117.19**, a gap of about $57.19.
>
> **(b)** The leader falls to $60 × 0.8 = **$48**. The rival reaches **$60**. The gap is **$12**.
>
> **(c)** The advantage is real today, but "never" is unsupported. Counter-moves include buying newer printing equipment that already embeds the improvements, hiring the leader's process staff, or starting on a newer method with its own curve. Request evidence that the cost gap comes from internal routines: for example, the history of rivals who used the same equipment and still lagged. Also ask whether the rival can fund its losses while catching up, because if it cannot, the lead may hold longer.

> [!question] 4. Spiral link  
> A textile mill installs a faster loom. Toyota builds its production system. Both cut costs. Why might only one keep much of the gain? How does learning differ from scale?

> [!check]- Answer & Why  
> Rival mills can buy the same loom, so competition tends to pass the saving to customers. Toyota's routines could not be bought as a package, so it could keep part of the gain while rivals rebuilt them. Scale depends on output **per period**, while learning depends on **total output to date**. A small, old producer can therefore have much experience but little scale.

### Retention Anchors

**Primitives**

- **Learning curve:** unit cost falls as cumulative output doubles.
- **Tacit know-how:** skill that cannot be fully written down.
- **Process power:** a lasting benefit from embedded routines that takes rivals years to rebuild.

**Causal edges**

- More cumulative output → opportunities to learn → lower cost, if the firm actually captures the lessons.
- Tacit, linked routines → slow imitation → possible lasting profit gap.
- Buyable or leaking know-how → imitation → gains pass to customers.
- New technology → new curve → old experience loses value.

**Refuted misconceptions**

- ~~A well-run operation has process power.~~ It also needs a barrier measured in years.
- ~~An early lead on the learning curve is permanent.~~ Followers can double faster, learn from leaks or jump to a new curve.
- ~~Operational excellence is strategy.~~ Usually it is copied. Slow-to-copy excellence is the exception to prove, not assume.

**One-line test:** *If a rival could buy it next quarter, it is not process power.* Failing to be buyable is necessary, but you still need a measured benefit and evidence that rebuilding is slow.
