## The Zone of Agreement

### Advance Organizer

**A real failure to start from.** The Philippines began 2019 without a new national budget. The House and Senate disagreed over alleged "insertions" (items added into the spending bill), the President signed only on April 15, and until then the government ran on a reenacted 2018 budget. *Reenacted* means last year's budget carries over automatically. That carry-over is the **default outcome**, which is what happens if nobody agrees. [philstar](https://www.philstar.com/business/2020/01/02/1981318/business)

**Goal.** Given a reform, you will work out which proposals can pass, and which one the person writing the proposal will pick.

**Two refreshers:**

- **Status quo and preferred points:** on a line, the status quo is where things stand now, and each actor's preferred point is where that actor wants them. An actor accepts a change that lands closer to their preferred point than the status quo does.
- **Veto players:** these are the actors whose agreement is required, so any one of them can say no.

**Use this procedure when** the choice can be placed on one line (more or less of something), you know the default, and you know who must agree.

> [!question] Entry Prediction  
> A city's flood-control budget is 20 (million pesos), and it stays at 20 if there is no deal. The council chair wants 30. The mayor wants 90. Both must approve. A mediator proposes splitting the difference at 60. What happens?

> [!check]- Answer & Why  
> **The proposal fails and the budget stays at 20.** The chair compares two distances from 30. The offer of 60 is 30 away, while the default of 20 is only 10 away. The chair prefers no deal.
>
> The midpoint compares the two *wishes* and ignores the *default*. Each veto player compares the offer with what they get by saying no.

---

### Conceptual Why + Worked Example

#### Why mirroring works

Suppose a player wants $P$ and the default is $D$. Saying no leaves them a distance of $|P - D|$ from what they want. They will agree to anything that is no farther away than that, on either side of $P$.

So their **acceptance range** runs from the default to its mirror image on the other side of their preferred point:

$$
\text{from } D \text{ to } 2P - D
$$

The **win set** is the overlap of all the veto players' acceptance ranges. It holds every proposal that all of them will accept over the default.

*Tie rule used here:* a player who is exactly indifferent says yes. In practice, a proposer would move slightly inside the edge to be safe.

#### Who writes the offer

The **agenda setter** chooses which proposal gets voted on. If it is take-it-or-leave-it, the setter picks **the point in the win set closest to the setter's own preferred point**. The gain that comes from choosing the offer is the **agenda-setter advantage**.

#### Worked example: a school budget vote

The setting comes from real research on Oregon, where voters approved or rejected school budgets by referendum (a direct public vote). The numbers below are **illustrative**.

A school board proposes a budget. It passes by majority. We track the **deciding voter**, the middle voter whose yes creates the majority.

- The deciding voter wants **60**.
- The board wants **100**.
- If the vote fails, the schools get **20**.

| Step | Work | Why |
| --- | --- | --- |
| 1. Mark the default | $D = 20$ | Every "no" is measured against it |
| 2. Voter's range | $2(60) - 20 = 100$, so 20 to 100 | 100 is as far from 60 as 20 is |
| 3. Board's range | $2(100) - 20 = 180$, so 20 to 180 | The setter also will not propose something worse than the default for itself |
| 4. Win set | 20 to 100 | Only the overlap satisfies both |
| 5. Setter's offer | **100** | It is the point in the win set closest to the board's wish |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 230" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>School budget win set and setter offer (svg_diagram)</title>  
<rect x="0" y="0" width="700" height="230" fill="`#ffffff`" />  
<text x="20" y="22" font-size="14" font-weight="bold" fill="`#111111`">Win set and setter's offer (svg_diagram)</text>  
<text x="165" y="48" font-size="13" fill="`#111111`">Voter accepts 20 to 100</text>  
<rect x="160" y="55" width="400" height="14" fill="`#8ab6e8`" />  
<circle cx="360" cy="62" r="6" fill="`#1d4e89`" />  
<text x="360" y="48" font-size="12" text-anchor="middle" fill="`#1d4e89`">voter wants 60</text>  
<text x="165" y="92" font-size="13" fill="`#111111`">Board accepts 20 to 180 (runs off the chart)</text>  
<rect x="160" y="99" width="510" height="14" fill="`#f2c078`" />  
<polygon points="670,96 686,106 670,116" fill="`#f2c078`" />  
<text x="165" y="136" font-size="13" fill="`#111111`">Win set: 20 to 100</text>  
<rect x="160" y="143" width="400" height="16" fill="`#7cc58a`" />  
<circle cx="560" cy="151" r="8" fill="`#b3261e`" />  
<text x="560" y="136" font-size="12" text-anchor="middle" fill="`#b3261e`">board offers 100</text>  
<line x1="160" y1="40" x2="160" y2="185" stroke="`#111111`" stroke-width="2" stroke-dasharray="5 4" />  
<line x1="60" y1="185" x2="670" y2="185" stroke="`#111111`" stroke-width="1.5" />  
<g stroke="`#111111`"><line x1="60" y1="180" x2="60" y2="190" /><line x1="260" y1="180" x2="260" y2="190" /><line x1="360" y1="180" x2="360" y2="190" /><line x1="460" y1="180" x2="460" y2="190" /><line x1="560" y1="180" x2="560" y2="190" /><line x1="660" y1="180" x2="660" y2="190" /></g>  
<g font-size="12" text-anchor="middle" fill="`#111111`"><text x="60" y="204">0</text><text x="160" y="204">20</text><text x="260" y="204">40</text><text x="360" y="204">60</text><text x="460" y="204">80</text><text x="560" y="204">100</text><text x="660" y="204">120</text></g>  
<text x="160" y="222" font-size="12" text-anchor="middle" fill="`#111111`">default</text>  
</svg>

**Result:** 100 passes, although the deciding voter wanted 60. The average of the two wishes, 80, is not the outcome either.

#### Change only the default

Raise the fallback from 20 to 50. The voter's far edge becomes $2(60) - 50 = 70$, so the board can now get only **70**. Nobody changed their mind, yet the outcome fell by 30.

The real cases point the same way. Before 1987, Oregon districts held these votes with a fallback that was often zero or very low. Romer and Rosenthal's work is reported to have found budgets 16.5 to 43.6 percent above what the middle voter preferred. When a later "safety net" changed the fallback, researchers found it sharply limited the setter's ability to use that threat to win large budgets. [www.russellsage.org +2](https://www.russellsage.org/node/4668)

#### The procedure

```mermaid
flowchart TD
    A["1. Find the default"] --> B["2. List who must agree and what each wants"]
    B --> C["3. Mirror the default across each wish"]
    C --> D["4. Overlap the ranges: win set"]
    D --> E{"Anything besides the default in the overlap?"}
    E -- "No" --> F["Deadlock: default stays"]
    E -- "Yes" --> G["5. Setter picks the point nearest its own wish"]
```

---

### Faded Example

A city is revising a regulated fare. The mayor writes a take-it-or-leave-it proposal. A transport board and a council committee must both approve.

- Default fare: **10** pesos
- Board wants **13**, committee wants **16**, mayor wants **20**

**Step 1 (done).** $D = 10$.  
**Step 2 (done).** Board's range: $2(13) - 10 = 16$, so 10 to 16.

> [!question] Your turn: Steps 3 to 5  
> 3. What is the committee's acceptance range?  
> 4. What is the win set?  
> 5. What does the mayor offer? Would the average of all three wishes pass?

> [!check]- Answer & Why  
> **3.** $2(16) - 10 = 22$, so **10 to 22**.
>
> **4.** The overlap is **10 to 16**. The board's upper edge is reached first, so the board limits the deal.
>
> **5.** The mayor offers **16**, the closest point to 20 that still passes.
>
> The average of the wishes is $(13 + 16 + 20) / 3 \approx 16.33$. It **fails**: it is about 3.33 from the board's wish, while the default is only 3 away. An average can look fair and still fall outside the win set.

---

### Boundary Conditions & Failure Modes

| When this happens | What goes wrong | What to do |
| --- | --- | --- |
| Players want moves in opposite directions from the default | The win set contains only the default | Predict no change unless the default or the wishes shift |
| A player wants exactly the default | Their range is that single point | They will block any change |
| Others can amend the offer | The setter loses the take-it-or-leave-it power | Check who can edit last |
| The setter misjudges others' ranges | An offer overshoots and is rejected | Treat the predicted offer as uncertain |
| One bill bundles many issues | A single line hides possible trades | Separate the issues, or do not force a prediction |
| Voters do not know the true default or budget | Ignorance may also explain the result | Test it as a rival explanation |

That last row matters for Oregon. Later researchers reported that voters seemed poorly informed about grants their school districts received. High spending therefore need not come from the setter's threat alone. [cesifo](https://www.cesifo.org/DocDL/cesifo1_wp2430.pdf)

#### The written rules are only the start

In 2019, the Senate objected that the House had moved funds around after both chambers had already ratified the joint conference report (the agreed House-Senate version). The President then vetoed ₱95.3 billion in public works projects. [rappler](https://www.rappler.com/nation/227880-duterte-to-sign-2019-budget-april-15)[newsinfo.inquirer.net](https://newsinfo.inquirer.net/1107139/duterte-signs-budget-vetoes-house-changes)

[Inference] A constitution may say which bodies pass a budget, but that does not tell you who actually gets to edit it last. Trace what happens to the text, step by step. [Inference] The delay also cannot be pinned on the mirror rule alone, because a budget has thousands of items and does not fit on one line.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: pollution limit  
> The legal limit is **50** units and stays there without agreement. An environment committee wants **35**. An industry committee wants **40**. Both must approve. A minister, who wants **10**, writes the only proposal. Find the win set and the offer. Would the average of the three wishes pass?

> [!check]- Answer & Why  
> **Environment range:** $2(35) - 50 = 20$, so 20 to 50.  
> **Industry range:** $2(40) - 50 = 30$, so 30 to 50.  
> **Win set:** 30 to 50.  
> **Offer:** **30**, the point closest to 10.
>
> The mirror can fall *below* the default, and the method stays the same. The industry committee limits how far the minister can go.
>
> The average, about 28.3, **fails**: it is about 11.7 from the industry committee's wish, while the default is only 10 away.

> [!question] Problem 2: a coalition under a new expiry rule  
> Parties X and Y govern together, and both must approve any change. A health subsidy now stands at **60**. X wants **40**. Y wants **70**. Y's finance minister writes the bill.
>
> **(a)** If no bill passes, spending stays at 60. What happens?  
> **(b)** A new rule makes the subsidy expire (fall to **0**) if no bill passes. Preferences are unchanged. What happens now?

> [!check]- Answer & Why  
> **(a)** X accepts 20 to 60. Y accepts 60 to 80. The only shared point is **60**, so there is deadlock. X wants less and Y wants more.
>
> **(b)** X now accepts 0 to 80. Y accepts 0 to 140. The win set is 0 to 80, so Y offers its own wish, **70**.
>
> X wanted a cut and instead accepts an increase, because 70 is closer to 40 than 0 is. To diagnose a sudden "compromise," ask **who changed the default** and **who writes the offer**. The new rule strengthened Y without moving anyone's preferences.

---

### Retention Anchors

**Decision triggers**

- "They should just meet in the middle": check each side's range first.
- "If this fails, the program ends": the default has moved, so redraw every range.
- "Take it or leave it": look for an offer near the edge of the win set.

**Invariants**

- The default is always acceptable to everyone under the tie rule.
- Each range is centered on the player's wish, with the default as one edge.
- The offer is the win set point nearest the setter's wish. It is at the setter's exact wish if that lies inside.

**Error traps**

| Trap | Correction |
| --- | --- |
| Splitting the difference always passes | It passes only if it lies inside every range |
| The result is the average of the wishes | The default and the setter shape the result |
| A wide range means the player likes every point in it | It means only that each point is no worse than saying no |
| The setter always gets its wish | Only if that wish lies inside the win set |

**One-line recall:** *Mirror the default, overlap the ranges, then let the setter choose.*
