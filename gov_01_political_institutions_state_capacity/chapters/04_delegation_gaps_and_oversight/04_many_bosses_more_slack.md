## Many Bosses, More Slack

### Advance Organizer

In April 2010 the Deepwater Horizon drilling rig exploded in the Gulf of Mexico, causing a huge oil spill. The US regulator for offshore drilling, the Minerals Management Service (MMS), had been given jobs that pulled against each other: managing the resource, protecting safety and the environment, and collecting revenue. [doi](https://www.doi.gov/node/14124)

**Where this fits.** In *The Gap Between Order and Action*, an overseer (the **principal**) struggled to see and control what the doer (the **agent**) did. In *Why Some Systems Freeze*, adding **veto players** (actors whose agreement is needed for change) who disagree made policy harder to move.

This unit joins the two ideas. An agency often has several principals. Even if they can see everything it does, how far can it go before they **jointly** reverse it?

> [!question] Entry Prediction  
> A safety agency decides how many of 100 high-risk worksites to inspect each year. The president wants **30**. The legislature wants **70**. The agency head wants **85**. Reversing the agency takes a new law that both president and legislature accept. Both can see exactly what the agency does.
>
> Where will a forward-looking agency settle: 30, 50, 70 or 85? Why?

> [!check]- Answer & Why  
> **70.** At 85, both principals would prefer a lower number, so they can agree to reverse it. At 70, any reduction makes the legislature worse off, so it refuses. The agency gets as close to 85 as it can without giving *both* of them a reason to act.
>
> The answer 50 assumes the agency must split the difference. Nothing in this setup requires that.

---

### Intuition to Formalism

#### 1. Concrete: try each choice

Once the agency acts, its choice becomes the **status quo**. It stays unless both principals agree on something closer to what each wants.

| Agency picks | President (wants 30) | Legislature (wants 70) | Reversed? |
| --- | --- | --- | --- |
| 85 | wants lower | wants lower | **Yes** |
| 70 | wants lower | is satisfied | No |
| 50 | wants lower | wants higher | No |
| 30 | is satisfied | wants higher | No |
| 15 | wants higher | wants higher | **Yes** |

Every number from 30 to 70 survives. The agency chooses the surviving number nearest its own wish.

#### 2. Representation: the line

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 190" width="100%" role="img" aria-label="Number line showing a discretion zone from 30 to 70 and an agency moving from 85 to 70">  
<title>Discretion zone (svg_diagram)</title>  
<text x="320" y="20" text-anchor="middle" font-size="15" fill="#888">Discretion zone (svg_diagram)</text>  
<rect x="208" y="90" width="224" height="40" fill="`#2f80ed`" fill-opacity="0.22" stroke="`#2f80ed`" />  
<line x1="40" y1="110" x2="600" y2="110" stroke="#888" stroke-width="2" />  
<text x="40" y="140" text-anchor="middle" font-size="13" fill="#888">0</text>  
<text x="600" y="140" text-anchor="middle" font-size="13" fill="#888">100</text>  
<text x="320" y="80" text-anchor="middle" font-size="14" fill="`#2f80ed`">Cannot be jointly reversed</text>  
<circle cx="208" cy="110" r="7" fill="`#2f80ed`" />  
<circle cx="432" cy="110" r="7" fill="`#2f80ed`" />  
<circle cx="516" cy="110" r="7" fill="none" stroke="`#d9822b`" stroke-width="3" />  
<path d="M514 100 Q478 58 437 101" fill="none" stroke="`#d9822b`" stroke-width="2" marker-end="url(#ah)" />  
<text x="540" y="62" text-anchor="middle" font-size="13" fill="`#d9822b`">Agency wants 85</text>  
<text x="208" y="152" text-anchor="middle" font-size="13" fill="#888">President 30</text>  
<text x="432" y="152" text-anchor="middle" font-size="13" fill="#888">Legislature 70</text>  
<text x="432" y="174" text-anchor="middle" font-size="13" fill="`#d9822b`">Agency settles here</text>  
</svg>

#### 3. Abstract: the rule

- **Multiple principals:** one agent answers to two or more overseers who can each instruct, monitor or pressure it, and who may disagree.
- **Discretion zone:** the set of agency actions that the actors able to reverse them cannot agree to replace.

On one line, when reversal needs everyone's agreement, the zone runs from the **lowest** principal position to the **highest**. The agency settles at the point in that zone closest to its own preference.

This is your earlier *zone of agreement* idea turned around. There you looked for changes all sides would accept. Here you look for agency positions from which **no** change is accepted by all.

---

### Worked Example: Two Governments, One River

*(Illustrative numbers.)* A river authority sets the percentage of river flow that farms may pump out. The upstream state government wants 60. The downstream state government wants 35. The authority's staff want 20. Changing the authority's figure needs both governments.

1. **Find who can reverse, and how.** Both states, acting together. This tells you whose positions form the edges.
2. **Mark the zone.** It runs from 35 to 60. Inside it, any change helps one state and hurts the other.
3. **Place the agency.** Staff want 20, so they set 35, the nearest safe point.
4. **Add perfect information.** Both states receive an excellent river study, but neither changes its preferred number. The result stays 35. The gap here comes from disagreement, so better information alone does not close it.
5. **Change a political incentive.** A drought hits downstream voters, and that government, needing their support to stay in office, now wants 25. The zone widens to 25–60, and the authority can move to 25.

Step 5 uses the **survival question**: what does each principal need in order to keep power? The answer helps locate its position.

> [!question] Faded Example  
> Now a president and two legislative chambers must **all** agree to reverse an agency. The president wants 25, the lower chamber 60, the upper chamber 75. The agency wants 10.
>
> 1. Zone: ___ to ___
> 2. Agency settles at: ___
> 3. An election brings in a president who wants 65. What is the new zone, and what happens to the old policy?

> [!check]- Answer & Why
>
> 1. **25 to 75.** The outermost positions set the edges.
> 2. **25.** It is the point in the zone nearest 10.
> 3. **60 to 75.** The old policy of 25 is now outside the zone, so all three prefer something higher. A forward-looking agency moves to **60**.
>
> The constitution did not change. An election changed a position, and that changed what the agency could get away with.

---

### First-Principles Mechanism

**Why the zone holds.** The agency moves first, so its action becomes the **default outcome**. Principals who dislike it must build agreement to replace it. If they want to move in opposite directions, the default stands.

**Why not overshoot?** Return to the inspection case and suppose the agency picks 85. The legislature (70) would accept anything strictly between 55 and 85, because that is closer to 70 than 85 is. The president would accept those numbers too. If the president gets to draft the replacement (**agenda-setter advantage**), the result could be 56. Picking 70 is safer for the agency than picking 85.

**Seeing is not reversing.** Police-patrol checks (routine inspection by overseers) and fire alarms (complaints from affected people) can reveal what an agency does. Neither creates agreement about what to do next.

**Text is not the whole story.** A constitution or law may say the legislature oversees an agency under a **separation of powers**. Practical control also depends on where the actors stand and what it takes to act. The same written rule can produce a wide zone under divided government and a narrow one when both branches agree.

#### Boundary conditions

- **Veto override.** If the legislature has enough votes to pass a law despite the president's veto, the president's point no longer limits reversal.
- **Solo powers.** If one principal can remove the agency head alone, it may pull the agency toward its side. Appointing a new political head can also change what the agency wants, even if career civil servants stay.
- **Courts.** A court that strikes down actions outside the law can make the usable range narrower than the political zone.
- **Model assumptions.** The agency knows the positions, cares where policy ends up, and expects reversal to happen when the principals agree. Delay or uncertainty can change its choice.

---

### Misconception: "More overseers means tighter control"

> [!question] Predict  
> In the inspection case (president 30, legislature 70, agency wants 85), reformers add a review council that must **also** agree to any reversal. The council wants 90. Does control get tighter?

> [!check]- Answer & Why  
> **Refute:** No. The zone grows from 30–70 to **30–90**. The agency can now choose 85, because the council will block any attempt to lower it.
>
> **Repair:** Ask what power the new overseer has. Another *required yes* for reversal cannot shrink this zone. It leaves the zone unchanged if its position is already inside, and widens it if outside. An overseer that can **act alone** works differently and may tighten control in its own direction.

**Real-world evidence.** Oversight of the US Department of Homeland Security has been reported to involve 108 congressional committees and subcommittees (small groups of legislators assigned to particular subjects). A study using a survey of federal executives found that Congress has less influence relative to the White House when more committees are involved. [cdn.vanderbilt.edu](https://cdn.vanderbilt.edu/t2-my/my-prd/wp-content/uploads/sites/411/2018/07/policy-brief-irony.pdf)[cdn.vanderbilt.edu](https://cdn.vanderbilt.edu/t2-my/my-prd/wp-content/uploads/sites/411/2018/07/Clinton_et_al-2014-American_Journal_of_Political_Science-1.pdf)

Possible reasons include the added time and resources needed for committees to work together and a **free-rider problem**, where each committee relies on the supposed efforts of the others. [news.vanderbilt.edu](https://news.vanderbilt.edu/2014/04/restructuring-congressional-oversight)[blogs.lse.ac.uk](https://blogs.lse.ac.uk/usappblog/2013/11/14/congressional-oversight-government-agencies/)

This evidence has limits. It measures officials' judgments of influence and shows an association, so it does not prove the line model. Some scholars also argue that more committees can raise congressional influence when they watch different things. The safe conclusion is that "more" does not automatically mean "tighter." [cdn.vanderbilt.edu](https://cdn.vanderbilt.edu/t2-my/my-prd/wp-content/uploads/sites/411/2018/07/Clinton_et_al-2014-American_Journal_of_Political_Science-1.pdf)

---

### Conflicting Mandates

A **mandate** is a job officially assigned to an agency. **Conflicting mandates** exist when doing more of one assigned job can require doing less of another.

This differs from multiple principals. One boss can give conflicting mandates, and several bosses can agree on one mandate.

**Back to MMS.** Consider a proposed drilling plan. Faster approval may serve development and revenue, while a longer review may serve safety. MMS also faced a 30-day deadline, set by Congress, to act on exploration plans. [doi](https://www.doi.gov/news/pressreleases/Salazar-Names-Senior-Interior-Officials-to-Lead-Minerals-Management-Service-Restructuring)

The **Goodhart** risk follows. Approval speed and money collected are easy to count. A disaster that was prevented is hard to count. When easy measures carry high stakes, expect **effort substitution**: work shifts toward what is scored. [Inference] This is what the model predicts for an agency like MMS; the facts here do not show how much it shaped any particular MMS decision.

After the spill, the Interior Department divided MMS's functions among three new bodies. A head of the transitional agency pointed to the conflicts combined with a chronic lack of resources. Lack of resources is a **rival explanation** to keep in view, and neither explanation alone accounts for the explosion. [doi](https://www.doi.gov/node/13760)[doi](https://www.doi.gov/news/pressreleases/Salazar-Bromwich-Announce-Next-Steps-In-Overhaul-of-Offshore-Energy-Oversight-and-Management)

**"Just run it like a firm."** Giving the director one score does not remove the other legal jobs or the other principals. A high score on approvals could coexist with failure on safety.

---

### Contrasting Cases

| Case | Multiple principals? | Conflicting mandates? | What to predict |
| --- | --- | --- | --- |
| President and legislature disagree on inspection levels | Yes | No | Wide discretion zone |
| Both branches want the same inspection level | Yes | No | Zone shrinks to about one point |
| Two coalition parties disagree on a ministry agency's policy, and both must approve reversal | Yes | Not necessarily | Zone lies between the parties |
| One owner demands lower cost **and** higher quality from a manager, with a trade-off | No | Yes | Effort may shift to the scored goal |
| **Non-example:** an inspector secretly skips visits and fakes logs for one supervisor | No | No | Information gap and record falsification |

**Coalition breakdown.** If one party leaves a government, ask who *now* has to agree to a reversal. Do not carry over the old zone. A new majority may have different positions, while a stalled or caretaker government may find it hard to act at all.

```mermaid
flowchart TD
    A[Agency takes or plans an action] --> B[Who can reverse it?]
    B --> C{Can one actor act alone?}
    C -->|Yes| D[Assess that actor's solo pressure]
    C -->|No| E[List everyone who must agree]
    D --> E
    E --> F[Mark their preferred positions]
    F --> G[Zone: lowest to highest position]
    G --> H[Agency picks nearest point to its wish]
    H --> I[Check mandates, scores, courts, information]
```

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why can an agency action survive even when **both** principals dislike it?

> [!check]- Answer & Why  
> They may want to move it in **opposite directions**. A president wanting 30 and a legislature wanting 70 both dislike 50, but no replacement is closer to both. Shared dissatisfaction is different from agreement on a change.

> [!question] 2. Discrimination  
> A forestry agency is told by one minister to increase timber sales and protect old forests. Field staff report sales accurately but hide forest damage. Which problems are present?

> [!check]- Answer & Why  
> **Conflicting mandates** (sales against protection, where they trade off) and **information asymmetry** (staff know about damage that the minister does not). The hiding suggests **moral hazard**: unseen conduct that serves the agent. The facts do not show **multiple principals**, since only one minister is described.

> [!question] 3. Novel transfer  
> *(Illustrative.)* A two-party coalition oversees a housing agency. Party A wants 2,000 new public homes a year and Party B wants 8,000. Both must approve any reversal. The agency wants 10,000.
>
> (a) Where does it settle? (b) Party B leaves. A new partner, C, wants 3,000, and A plus C can now act together. What changes?

> [!check]- Answer & Why  
> (a) The zone is 2,000–8,000, so the agency settles at **8,000**.
>
> (b) The zone becomes **2,000–3,000**. At 8,000, A and C both prefer fewer homes, so they can reverse it. The forward-looking agency moves to **3,000**. The coalition change shifted control without any change to the agency's wishes.

> [!question] 4. Spiral link  
> A reform adds a veto player whose position is far from the others. What happens to (a) the ease of passing a new law and (b) an agency's room to move? Why are these connected?

> [!check]- Answer & Why  
> (a) Passing a law becomes harder, or at least no easier, as in *Why Some Systems Freeze*. (b) The agency's zone widens toward the new position.
>
> The same fact causes both: fewer replacements satisfy everyone. A frozen lawmaking system can leave an agency considerable freedom to change what happens in practice.

---

### Retention Anchors

**Primitives**

- **Multiple principals:** several overseers, possibly disagreeing, over one agent.
- **Conflicting mandates:** assigned jobs that trade off.
- **Discretion zone:** actions that cannot be jointly replaced.

**Causal edges**

- Principals farther apart → wider zone → more room for the agency.
- Agency moves first → its choice becomes the default → reversal needs agreement.
- Election or coalition change → positions or required actors change → zone moves.
- Conflicting mandates plus one high-stakes score → risk of effort substitution.

**Refuted shortcuts**

- "More overseers means tighter control." Check whether each can act alone or only join a reversal.
- "Better information will fix it." It helps find deviations but may leave disagreement intact.
- "The written rules show who is in control." Also check positions, override rules and solo powers.
- "Run it like a firm with one score." The other mandates and principals remain.
