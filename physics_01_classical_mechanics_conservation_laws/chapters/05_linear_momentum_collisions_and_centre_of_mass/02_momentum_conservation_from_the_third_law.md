## Momentum Conservation from the Third Law

### Advance Organizer

**Where this fits.** Last unit you met momentum, $p = mv$, and impulse, the area under a force–time graph, with the rule *impulse = change in momentum*. This unit asks a bigger question: when does the **total** momentum of several bodies stay the same, and why?

**The problem it solves.** In many real situations (skaters pushing off, a launched ball, a quick bump) the forces between bodies are complicated and change from instant to instant. Conservation lets you skip those details entirely and still find final velocities.

**Refresher (two prerequisites).**

- *Third law pairs:* if body A pushes on body B, then B pushes back on A with an equal-size, opposite-direction force of the same type. The two forces act on **different bodies**, so they never cancel inside one body's $\Sigma F$.
- *Impulse and momentum:* impulse (force × time, or the area under the $F$–$t$ graph) equals the change in that body's momentum, $\Delta p$.

**Three new ideas** (defined as they appear):

1. Internal versus external forces
2. Cancellation of internal impulses
3. The axis-by-axis conservation condition

---

> [!question] Entry Prediction  
> Asha (50 kg) and Ben (80 kg) stand face to face on perfectly slippery (frictionless) ice, both at rest. Ben pushes Asha, and both glide apart.
>
> 1. Who ends up with the larger speed?
> 2. Take "right" as positive. Asha's momentum is $+200$ kg·m/s afterwards. What is Ben's momentum, and what is the **sum** of the two?
>
> Commit to an answer before reading on.

> [!check]- Answer & Why
>
> 1. Asha, the lighter skater, ends up faster ($4.0$ m/s versus $2.5$ m/s).
> 2. Ben's momentum is $-200$ kg·m/s and the sum is $0$, the same as before the push. The reasons come below. The key point is that Ben's push on Asha and Asha's push on Ben are a third-law pair, equal and opposite for exactly the same duration.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete scenario

Picture the push as a story. Ben's hands press on Asha for $0.5$ s. At every instant Asha's hands press back on Ben just as hard. Asha speeds up to the right, and Ben, who also feels a push, speeds up to the left.

#### Stage 2: Representational (the F–t graph)

Both skaters feel a force for the same stretch of time, the time their hands are in contact. The force changes during the push, but at every instant the pair is equal and opposite. So the two graphs are mirror images, and their areas (the impulses) are equal in size and opposite in sign.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 270" role="img" aria-labelledby="t1 d1" style="max-width:480px;width:100%;height:auto">  
 <title id="t1">(svg_diagram) Equal and opposite impulses during a third-law pair</title>  
 <desc id="d1">Force on Asha is a positive hump above the time axis; force on Ben is the same hump mirrored below it. The areas are equal in size and opposite in sign.</desc>  
 <line x1="40" y1="135" x2="450" y2="135" stroke="currentColor" stroke-width="1.5" />  
 <line x1="40" y1="20" x2="40" y2="250" stroke="currentColor" stroke-width="1.5" />  
 <text x="455" y="139" font-size="12" fill="currentColor">t</text>  
 <text x="44" y="16" font-size="12" fill="currentColor">F (N)</text>  
 <polygon points="80,135 130,75 190,55 250,75 300,135" fill="`#3b82f6`" fill-opacity="0.35" stroke="`#3b82f6`" stroke-width="1.5" />  
 <polygon points="80,135 130,195 190,215 250,195 300,135" fill="`#ef4444`" fill-opacity="0.35" stroke="`#ef4444`" stroke-width="1.5" />  
 <text x="165" y="105" font-size="12" fill="currentColor">on Asha: area = +J</text>  
 <text x="165" y="175" font-size="12" fill="currentColor">on Ben: area = −J</text>  
 <text x="80" y="152" font-size="11" fill="currentColor">contact begins</text>  
 <text x="245" y="152" font-size="11" fill="currentColor">contact ends</text>  
 <text x="310" y="60" font-size="12" fill="currentColor">Δp(Asha) = +J</text>  
 <text x="310" y="215" font-size="12" fill="currentColor">Δp(Ben) = −J</text>  
</svg>

#### Stage 3: Abstract invariant

Let $J$ be the area under Asha's graph. Then:

$$
\Delta p_{\text{Asha}} = +J, \qquad \Delta p_{\text{Ben}} = -J \quad\Longrightarrow\quad \Delta p_{\text{Asha}} + \Delta p_{\text{Ben}} = 0.
$$

The **total** momentum $p_{\text{Asha}} + p_{\text{Ben}}$ does not change, even though each individual momentum does.

---

### Worked Example: Full Reasoning, Every Step Justified

Take **right as positive**. Suppose Ben pushes with an average force of $400$ N for $0.5$ s.

| Step | What we do | Why |
| --- | --- | --- |
| 1. Choose system | System = Asha + Ben | Their pair of pushes will then lie *inside* the system. |
| 2. Impulse on Asha | $J = 400 \times 0.5 = 200$ N·s | Impulse is the area under the $F$–$t$ graph. |
| 3. Impulse on Ben | $-200$ N·s | Third law: same size, opposite direction, same duration. |
| 4. Convert to $\Delta p$ | Asha $+200$, Ben $-200$ kg·m/s | Impulse equals $\Delta p$. Check units: N·s = (kg·m/s²)·s = kg·m/s. |
| 5. Velocities | $v_A = 200/50 = +4.0$ m/s, $v_B = -200/80 = -2.5$ m/s | They started at rest, so $\Delta p$ equals the final $p$, and $v = p/m$. |
| 6. Total | $(+200) + (-200) = 0$ | The same as the initial total, $0 + 0$. |

Tip-to-tail, this is a $+200$ arrow followed by a $-200$ arrow, and it lands back where you started.

---

### First-Principles Mechanism & Misconceptions

#### The causal chain

```mermaid
flowchart TD
    A["Third law: force on A by B = minus force on B by A (at every instant)"] --> B["Both forces last exactly as long as the contact"]
    B --> C["Impulse on A = minus impulse on B (equal areas, opposite signs)"]
    C --> D["Impulse = change in momentum, so Δp_A = minus Δp_B"]
    D --> E["Sum of Δp over the system = 0 for these internal forces"]
    F["External forces (from outside the system)"] --> G["Net external impulse along the axis"]
    G --> H{"Is it zero or negligible?"}
    H -- "yes" --> I["Total momentum along that axis is conserved"]
    H -- "no" --> J["Total momentum along that axis changes by that impulse"]
    E --> H
```

#### Three definitions

- **System:** the collection of bodies you decide to track. You choose it.
- **Internal force:** a force exerted by one body in the system on another body in the system. Its third-law partner is also inside the system.
- **External force:** a force from anything *outside* the system. Its partner acts on something outside, so it is not cancelled by anything inside.

For Asha + Ben on frictionless ice:

| Force | Internal or external? |
| --- | --- |
| Ben's push on Asha, and Asha's push on Ben | Internal (both bodies are in the system) |
| Gravity on each skater (Earth pulls) | External (Earth is outside) |
| Normal force from the ice on each skater | External (the ice is outside) |

#### The condition, axis by axis

Momentum is a vector, so check **one axis at a time**. For a chosen system and axis:

$$
\Delta p_{\text{total},x} = J_{\text{ext},x} + \underbrace{J_{\text{int},x}}_{=\,0 \text{ (pairs cancel)}}.
$$

So total momentum along $x$ is conserved when the external force along $x$ is zero. Here the vertical forces (gravity and normal) cancel each other and act along a different axis from the pushes. The horizontal axis has no external force at all.

**Boundary conditions.**

- If an external force is present, the external impulse (force × time) simply adds to the total. It is not "ignored".
- If the interaction is very brief, a modest external force has almost no time to build up impulse. Two carts touch for $0.02$ s. The internal push averages $150$ N, so each cart receives about $3$ N·s. Track friction totals about $1.0$ N, giving $1.0 \times 0.02 = 0.02$ N·s, under $1\%$ of $3$ N·s. During that brief contact the external impulse is negligible.

#### Misconception 1: "Each body's momentum is conserved separately"

> [!question] Predict  
> Asha and Ben both started with momentum $0$. After the push, is *Asha's* momentum still $0$? Is *Ben's*? What does that say about "each body keeps its own momentum"?

> [!check]- Answer & Why  
> Asha ends at $+200$ and Ben at $-200$ kg·m/s, so neither stayed at $0$. Each one received an impulse from the other. Only the **sum** is unchanged. **Repair:** conservation applies to the *total of a system* whose internal impulses cancel, not to each body.

#### Misconception 2: "Momentum is conserved for any system you pick"

> [!question] Predict  
> A $0.50$ kg ball is dropped from rest. After $1.0$ s its momentum is $p = mgt = 0.50 \times 9.8 \times 1.0 = 4.9$ kg·m/s downward. If you include the Earth in the system, what is the total momentum then? (Earth's mass is about $6.0 \times 10^{24}$ kg, meaning 6.0 followed by 24 powers of ten.)

> [!check]- Answer & Why  
> With the ball alone, gravity is an **external** force. Its impulse $mg \times 1.0$ s changes the ball's momentum, so the ball's momentum is not conserved. With ball + Earth, gravity becomes an **internal** third-law pair, so the Earth gains $4.9$ kg·m/s *upward*. The total stays $0$. The Earth's speed is $4.9/(6.0\times10^{24}) \approx 8.2\times10^{-25}$ m/s, far too small to notice. This assumes the ball and Earth are the only things interacting. **Repair:** momentum conservation is a statement about a *well-chosen system*. A bad choice leaves an external impulse out of the books.

---

### Faded Example: You Take Over

Two carts, A ($2.0$ kg) and B ($3.0$ kg), sit at rest on a frictionless horizontal track with a compressed spring between them. When released, A moves left at $3.0$ m/s. Take **right as positive**. Find B's velocity.

*Step 1 (done for you):* system = both carts, axis = horizontal. The spring forces are internal.

> [!question] Faded Step 2: List the external forces and decide whether the horizontal momentum is conserved  
> Which forces act on the system from outside, and do any have a horizontal component?

> [!check]- Answer & Why  
> Gravity and the track's normal force are external, and both are vertical, so they have no horizontal component. The track is frictionless, so no horizontal external force exists. Horizontal momentum is therefore conserved. The spring pushes are an internal pair and contribute zero net impulse.

> [!question] Faded Step 3: Write and solve the conservation equation  
> Total initial momentum is $0$. Write final total momentum $= 0$ and solve for $v_B$.

> [!check]- Answer & Why  
> $m_A v_A + m_B v_B = 0 \Rightarrow 2.0(-3.0) + 3.0\,v_B = 0 \Rightarrow v_B = +2.0$ m/s. The sign is positive because A went left, so B must go right to cancel. The result also shows that the lighter cart is faster.

> [!question] Faded Step 4: Sanity check  
> Compare the *sizes* of the two final momenta, and check the sign of each velocity.

> [!check]- Answer & Why  
> $|p_A| = 2.0 \times 3.0 = 6.0$ and $|p_B| = 3.0 \times 2.0 = 6.0$ kg·m/s, equal in size and opposite in direction, so they sum to $0$ as they must. This is the same pattern as the skaters: equal and opposite momenta, with the lighter body faster.

---

### Contrasting Cases

| # | System | Axis | External force along that axis? | Total momentum conserved? |
| --- | --- | --- | --- | --- |
| 1 | Asha + Ben on frictionless ice | horizontal | None (gravity and normal are vertical) | **Yes** |
| 2 | Asha alone, same event | horizontal | Yes: Ben's push is now external | **No** (changes by $+200$ kg·m/s) |
| 3 | Ben pushes off a fixed wall, system = Ben alone | horizontal | Yes: the wall's push | **No**: Ben gains momentum |
| 4 | Falling ball alone | vertical | Gravity | **No** |
| 5 | Falling ball + Earth | vertical | None (gravity is now internal) | **Yes** |
| 6 | Flying ball, no air drag, system = ball | horizontal | None | **Yes** (horizontal velocity is constant) |
| 7 | Same ball | vertical | Gravity | **No** (vertical velocity changes) |

**What varies, and what stays the same.** Cases 1 and 2 are the *same physical event* with different system choices and opposite verdicts. Rows 6 and 7 are the *same system* with different axes and opposite verdicts. The deciding question each time is: **is there a net external force on this system, along this axis?**

**Non-example worth noticing (case 3).** The wall does not "have" momentum to give. The wall pushes Ben, so it is external to a Ben-only system. Include the wall and the Earth it is attached to, and the pair is again internal, with the Earth recoiling negligibly.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why the internal forces between two skaters cannot change the total momentum of the pair. Use three linked facts: the third law, the equal contact time, and impulse = $\Delta p$.

> [!check]- Answer & Why  
> At every instant the force on A by B equals the force on B by A in size but points opposite, and both last exactly as long as the contact. Equal sizes and equal durations mean equal and opposite impulses. Impulse equals $\Delta p$, so the two changes in momentum are equal and opposite and sum to zero. **Why it works:** it relies on the pair acting on *different* bodies, which is exactly what lets them cancel in a system containing both.

> [!question] 2. Discrimination  
> For each case, is total momentum along the stated axis conserved? Answer yes or no and name the deciding force.  
> (a) A book slides to rest on a rough table; system = book; horizontal.  
> (b) A skater on frictionless ice throws a ball horizontally; system = skater + ball; horizontal.  
> (c) Same event as (b); system = skater + ball; vertical.  
> (d) A ball thrown straight upward, rising; system = ball; vertical.

> [!check]- Answer & Why  
> (a) No. Table friction is an external force opposing the motion.  
> (b) Yes. The throw forces are an internal pair, and there is no external horizontal force.  
> (c) Yes. Gravity and the ice's normal force are external but cancel, so the net external vertical force is zero. Vertical momentum stays at its initial value of $0$, assuming the throw is horizontal and nobody jumps.  
> (d) No. Gravity is external and acts along this axis, so the ball's momentum changes steadily.

> [!question] 3. Novel transfer  
> An astronaut (88 kg including suit) floats at rest far from any planet. She throws a 2.0 kg wrench so that it moves at $15$ m/s away from her, measured in the frame where she started at rest. Take the wrench's direction as positive. What happens to the astronaut?

> [!check]- Answer & Why  
> System = astronaut + wrench. With no external forces in this idealisation, momentum is conserved and the initial total is $0$. $2.0(15) + 88\,v = 0 \Rightarrow v = -30/88 \approx -0.34$ m/s. She drifts backward at about $0.34$ m/s. Her recoil is small because her mass is large, so the same-size momentum gives a small speed.

> [!question] 4. Spiral link (ch02.it03 and ch02.it04)  
> Sketch the free-body diagram for **Asha alone** during the push, then for the **two-skater system**. For each, state whether the net horizontal force is zero and which third-law partner forces are visible.

> [!check]- Answer & Why  
> Asha alone: weight down, normal force up, and Ben's push horizontally. The net horizontal force is nonzero, so her momentum changes. Two-skater system: only the external forces appear (two weights, two normals), all vertical, so the net horizontal force is zero. The pair "Ben pushes Asha / Asha pushes Ben" does not appear, because both forces are internal. The pair never cancels in either one skater's $\Sigma F$ (different bodies). It cancels only when both skaters are in the system.

---

### Retention Anchors

**Lean primitives**

- System = what you choose to track. Internal force = the exerter and receiver are both in the system. External force = anything from outside.
- $\Delta p_{\text{total}} = J_{\text{ext}}$ (external impulse only), checked **one axis at a time**.

**Causal edges**

- Third law (different bodies, equal and opposite) → equal contact time → equal and opposite impulses → $\Delta p$ cancel in the sum.
- Zero or negligible *external* impulse along an axis → total momentum along that axis is conserved.
- Brief interaction → small external force × tiny time = negligible external impulse.

**Refuted misconceptions**

- ✗ "Each body keeps its own momentum." Both skaters start at $0$ and end moving. Only the total is unchanged.
- ✗ "Any system conserves momentum." A falling ball alone gains momentum, because gravity is external. Add the Earth and the total is conserved.
