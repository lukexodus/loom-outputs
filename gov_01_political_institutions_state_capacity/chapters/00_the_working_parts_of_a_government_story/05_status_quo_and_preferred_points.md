## Status Quo and Preferred Points

### Advance Organizer

**Goal.** Given one proposed change, you will work out whether a particular **actor** (a person or group that makes choices) would rather have the proposal or keep things as they are.

**Refresher.** In *Choices Under Constraints*, you saw that an actor chooses among the options actually open to them, not among everything they might wish for.

**When to use this.** Use it when all three are true:

- The issue can be measured along one line, such as a speed limit, a fee or a number of inspections.
- There is one specific proposal.
- The alternative to the proposal is known.

**A concrete starting point.** Limits that stand today can be changed tomorrow. In the United States, a 1974 federal law effectively barred speed limits above 55 miles per hour. States had a reason to go along, because Congress had tied federal money to compliance. Lawmakers later let rural freeways go up to 65 mph in 1987, and removed the national limit in 1995. Each change gave the next proposal a different starting point. [wikipedia +3](https://www.wikipedia.com/wiki/National_Maximum_Speed_Law)

**Three ideas**

| Idea | Plain meaning |
| --- | --- |
| **Status quo** | What stays in place if the proposal is turned down |
| **Preferred position** (also called a *preferred point*) | The spot on the line the actor would pick if they could pick anything |
| **Closer-than-status-quo test** | The actor favors the proposal over the status quo only if the proposal is nearer to their preferred position |

> [!question] Entry Prediction  
> A mayor's favorite speed limit for a school street is **40 km/h**. Today's limit is **50 km/h**. She clearly wants traffic to be slower. Someone proposes **25 km/h**. Will she prefer it to today's limit?

> [!check]- Answer & Why  
> **No.** Today's limit is $50 - 40 = 10$ km/h away from her favorite. The proposal is $40 - 25 = 15$ km/h away.
>
> The proposal moves in the direction she wants (slower), but it goes so far past her favorite that she ends up farther from it than she is now. "She wants slower, so she will accept anything slower" is the mistake this unit fixes.

---

### Conceptual Why + Worked Example

#### Why the test works

1. **Only two outcomes are on the table.** The actor gets the proposal or the status quo. Their favorite helps them judge these two, but it is not a third choice unless someone actually proposes it.
2. **The actor wants a small gap.** The farther a limit is from their favorite, the less they like it.
3. **So the smaller gap wins.** Direction alone cannot tell you this, because a move in the "right" direction can be too large.

We assume for now that the actor minds a gap **equally on both sides**: 10 km/h too fast bothers them as much as 10 km/h too slow.

#### Worked example

*The numbers here are invented.* Councillor Reyes prefers **40 km/h** on a road where the limit is **60 km/h**. Judge four separate proposals: 50, 30, 15 and 70.

**Step 1. Mark the favorite (40).** *Why:* every distance is measured from here.

**Step 2. Mark the status quo (60).** *Why:* this is what she keeps if she says no. Its gap is $60 - 40 = 20$.

**Step 3. Measure each proposal's gap from 40, and compare it with 20.** *Why:* 20 is the gap each proposal has to beat.

| Proposal | Gap from favorite | Smaller than 20? | Verdict |
| --- | --- | --- | --- |
| 50 | 10 | Yes | Accepts: a partial move toward her favorite |
| 30 | 10 | Yes | Accepts: **overshoots, but is still closer** |
| 15 | 25 | No | Rejects: overshoots too far |
| 70 | 30 | No | Rejects: moves the wrong way |

Compare 30 with 15. Both go past her favorite. Overshooting does not decide the answer; **distance does**.

#### The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 215" role="img" width="100%">  
<title>Which speed limits Councillor Reyes prefers to the status quo (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="215" fill="`#ffffff`" />  
<text x="320" y="20" font-size="14" text-anchor="middle" fill="`#111111`" font-weight="bold">Speed limit line, km/h (svg_diagram)</text>  
<rect x="120" y="100" width="320" height="40" fill="`#cdebd3`" />  
<text x="280" y="96" font-size="12" text-anchor="middle" fill="`#1d6b2f`">Accept: strictly between 20 and 60</text>  
<line x1="40" y1="120" x2="600" y2="120" stroke="`#333333`" stroke-width="2" />  
<line x1="120" y1="70" x2="440" y2="70" stroke="`#555555`" stroke-width="1" />  
<line x1="120" y1="64" x2="120" y2="76" stroke="`#555555`" />  
<line x1="280" y1="64" x2="280" y2="76" stroke="`#555555`" />  
<line x1="440" y1="64" x2="440" y2="76" stroke="`#555555`" />  
<text x="200" y="64" font-size="12" text-anchor="middle" fill="`#111111`">gap of 20</text>  
<text x="360" y="64" font-size="12" text-anchor="middle" fill="`#111111`">gap of 20</text>  
<text x="120" y="46" font-size="12" text-anchor="middle" fill="`#111111`">Mirror: 20</text>  
<text x="280" y="46" font-size="12" text-anchor="middle" fill="`#111111`" font-weight="bold">Favorite: 40</text>  
<text x="440" y="46" font-size="12" text-anchor="middle" fill="`#111111`" font-weight="bold">Status quo: 60</text>  
<circle cx="120" cy="120" r="6" fill="`#ffffff`" stroke="`#333333`" stroke-width="2" />  
<circle cx="280" cy="120" r="7" fill="`#1f5fbf`" />  
<rect x="434" y="114" width="12" height="12" fill="`#b23a2e`" />  
<g font-size="12" text-anchor="middle" fill="`#333333`">  
<text x="40" y="156">10</text>  
<text x="120" y="156">20</text>  
<text x="200" y="156">30</text>  
<text x="280" y="156">40</text>  
<text x="360" y="156">50</text>  
<text x="440" y="156">60</text>  
<text x="520" y="156">70</text>  
<text x="600" y="156">80</text>  
</g>  
<g stroke="`#333333`" stroke-width="2">  
<line x1="80" y1="120" x2="80" y2="180" />  
<line x1="200" y1="162" x2="200" y2="180" />  
<line x1="360" y1="162" x2="360" y2="180" />  
<line x1="520" y1="162" x2="520" y2="180" />  
</g>  
<g font-size="12" text-anchor="middle" fill="`#111111`">  
<text x="80" y="198">15: reject</text>  
<text x="200" y="198">30: accept</text>  
<text x="360" y="198">50: accept</text>  
<text x="520" y="198">70: reject</text>  
</g>  
</svg>

#### The same idea in symbols

Let $F$ be the favorite, $S$ the status quo and $P$ the proposal. The actor prefers the proposal when:

$$
|P - F| < |S - F|
$$

The upright bars mean "the size of the gap, ignoring any minus sign."

**Shortcut: the mirror point.** Go from the status quo to the favorite, then the same distance again. That lands on the **mirror point**:

$$
M = 2F - S
$$

For Reyes, $M = (2 \times 40) - 60 = 20$. She accepts anything **strictly between** 20 and 60.

```mermaid
flowchart TD
    A["Draw one line and label its unit"] --> B["Mark the favorite F"]
    B --> C["Ask what happens if the answer is no: mark S"]
    C --> D["Mark the proposal P"]
    D --> E{"Which is nearer to F?"}
    E -->|"P is nearer"| G["Prefers the proposal"]
    E -->|"S is nearer"| H["Prefers the status quo"]
    E -->|"Equal gaps"| I["No preference either way"]
```

---

### Faded Example

> [!question] Fill in the blanks  
> *Invented numbers.* A delivery firm's favorite highway limit is **80 km/h**. The limit today is **60 km/h**. Two separate proposals are **95** and **105**. This time the status quo is *below* the favorite.
>
> 1. Favorite $F = 80$. *Why:* distances are measured from it.
> 2. Status quo $S = 60$. Its gap is $80 - 60 = 20$.
> 3. Gap for 95: ____. Gap for 105: ____.
> 4. Verdict for 95: ____. Verdict for 105: ____.
> 5. Mirror point: ____. The firm accepts anything strictly between ____ and ____.
> 6. Explain in one sentence why "the firm wants faster" is not enough to answer step 4.

> [!check]- Answer & Why  
> 3. Gap for 95 is **15**. Gap for 105 is **25**.  
> 4. It **accepts 95**, because 15 is less than 20. It **rejects 105**, because 25 is more than 20.  
> 5. The mirror point is $(2 \times 80) - 60 = 100$. It accepts anything strictly between **60 and 100**.  
> 6. Both proposals are faster than today, but only one leaves the firm nearer to 80. The other overshoots by more than the firm's current shortfall.

---

### Boundary Conditions & Failure Modes

The test is only as good as what you put on the line.

| Where it can fail | What goes wrong | What to do |
| --- | --- | --- |
| **Equal gaps** | A proposal of 20 for Reyes is exactly as far from 40 as 60 is | Say the test shows no preference; do not guess |
| **Status quo already at the favorite** | No proposal can be closer | Expect the actor to prefer no change |
| **Lopsided dislike** | Someone may mind "too fast" far more than "too slow" | Do not rely on equal distances or the mirror shortcut; ask how bad each side is to them |
| **Two issues bundled** | A proposal changes both the speed limit and the fines | One line cannot capture both; you need to know how the actor weighs them |
| **Wrong status quo** | A temporary rule is about to expire | Compare with what will actually be in place if the answer is no |
| **Rule differs from practice** | The sign says 30, but drivers usually do 50 and nobody is fined | Check what the actor is judging: the formal rule or the informal norm, and what the proposal would really change |
| **A better offer is expected** | An actor may refuse a closer proposal while waiting for a still closer one | Note that the test assumes a choice between just this proposal and the status quo |

The test also does not tell you whether a limit is **safe or wise**. It tells you what an actor would prefer, given their favorite. It also does not tell you whether the proposal will be adopted or followed.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> *Invented numbers.* A street's limit is **50 km/h**. A proposal would make it **35 km/h**. Three actors have these favorites:
>
> - Parents' group: **30**
> - Bus operator: **55**
> - Residents' group: **45**
>
> (a) Which actors prefer the proposal to today's limit?  
> (b) What range of limits would the residents' group prefer to today's?

> [!check]- Answer & Why  
> **(a) Only the parents' group.**
>
| Actor | Gap today (50) | Gap for proposal (35) | Prefers |
| --- | --- | --- | --- |
| Parents (30) | 20 | 5 | Proposal |
| Bus operator (55) | 5 | 20 | Status quo |
| Residents (45) | 5 | 10 | Status quo |
>
> The residents do want a slower street than today's. They still reject 35, because it overshoots their favorite by more than today's limit misses it.
>
> **(b) Strictly between 40 and 50.** The mirror point is $(2 \times 45) - 50 = 40$. At exactly 40 they would have no preference.

> [!question] Transfer: a new setting  
> *Invented case.* A temporary rule requires **6 safety inspections per year** at each food business. It expires next month. If nothing new passes, the requirement returns to **2 per year**.
>
> An agency director's favorite is **3 per year**. A proposal would permanently require **5 per year**. A colleague says: "She will support it. Five is closer to three than six is."
>
> Is the colleague right? Explain.

> [!check]- Answer & Why  
> **No.** The colleague used the wrong status quo. Six is in place today, but it will not stay if the proposal is turned down. The real alternative is **2**.
>
> - Gap if the proposal fails: $3 - 2 = 1$
> - Gap if the proposal passes: $5 - 3 = 2$
>
> She prefers to let the temporary rule expire. Although 5 looks like a reduction from 6, the choice she actually faces is between an increase to 5 and a return to 2.

---

### Retention Anchors

**Decision triggers**

- "They want more (or less), so they will support it." **Stop and measure the distances.**
- "This is a reform in their direction." **Check whether it overshoots too far.**
- "The current rule is..." **Ask what will be in place if the proposal is rejected.**

**Invariants** (things that stay true whenever the test applies)

- Accept only if $|P - F| < |S - F|$.
- With equal dislike on both sides, the accepted range runs strictly between $S$ and $2F - S$.
- Equal gaps mean no preference.

**Common error traps**

| Trap | Correction |
| --- | --- |
| Right direction means acceptance | A big enough overshoot is rejected |
| Any overshoot means rejection | An overshoot is accepted if it is still closer than the status quo |
| Today's rule is always the status quo | Expiry or automatic changes can move it |
| The favorite is one of the choices | The choice is between the proposal and the status quo |
