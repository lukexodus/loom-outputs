## Loop Rule: Voltage Changes Sum to Zero

### Advance Organizer

**Goal.** You will learn to walk around any closed loop in a circuit and write down each change in electric potential (voltage) as a **rise** (+) or a **drop** (−). Setting the total to zero lets you solve for an unknown current. You will then label every point in the circuit with a voltage measured from a chosen zero point.

**Words to pin down first.**

- **Loop:** a closed path through wires and components that returns to where it started.
- **Node:** a spot where components meet. Points joined by plain wire count as one node.
- **Terminal:** one of the two marked ends of a battery, + or −.
- **Traverse:** to walk through a component in a direction you choose.

**Three refreshers.**

- *Voltage (ch02.it01, ch02.it02):* Potential $V$ is energy per unit charge at a location, so a potential difference is the energy per coulomb gained or lost between two locations ($1\ \text{V} = 1\ \text{J/C}$). It depends only on the two endpoints, not on the path taken.
- *Sources (ch03.it03):* A battery's EMF $\varepsilon$ is the energy it gives each coulomb as it pushes charge from the − terminal to the + terminal. A resistor obeys $V = IR$ and turns electrical energy into heat.
- *Junction rule (ch03.it04):* Charge does not pile up at a node, so current in equals current out. In a loop with no branches, every element therefore carries the same current $I$.

**When to use this.** Use it whenever a question asks for a current, a voltage across a component, or the voltage at a point, and a closed path exists. This unit introduces three ideas: *rises and drops*, **Kirchhoff's voltage law** (the loop rule), and *ground and node voltage*.

The one circuit we will use all unit:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 290" role="img" aria-label="Single-loop circuit: 12 V battery, R1 = 4 ohm, R2 = 2 ohm, current clockwise (svg_diagram)" width="100%" style="max-width:520px">  
 <title>Single-loop circuit with battery, R1 and R2 (svg_diagram)</title>  
 <g fill="none" stroke="currentColor" stroke-width="2">  
 <polyline points="80,230 80,155" />  
 <line x1="70" y1="155" x2="90" y2="155" />  
 <line x1="60" y1="135" x2="100" y2="135" />  
 <polyline points="80,135 80,60 170,60" />  
 <polyline points="170,60 185,44 203,76 221,44 239,76 257,44 275,76 290,60" />  
 <polyline points="290,60 380,60 380,110" />  
 <polyline points="380,110 365,122 395,138 365,154 395,170 380,182" />  
 <polyline points="380,182 380,230 80,230" />  
 <line x1="105" y1="80" x2="150" y2="80" marker-end="url(#arr)" />  
 <line x1="352" y1="190" x2="352" y2="215" marker-end="url(#arr)" />  
 <line x1="260" y1="212" x2="215" y2="212" marker-end="url(#arr)" />  
 </g>  
 <g fill="currentColor">  
 <circle cx="80" cy="60" r="4" />  
 <circle cx="380" cy="60" r="4" />  
 <circle cx="80" cy="230" r="4" />  
 </g>  
 <g fill="currentColor" font-family="sans-serif" font-size="14">  
 <text x="62" y="54" text-anchor="end">b</text>  
 <text x="390" y="54">c</text>  
 <text x="62" y="248" text-anchor="end">a</text>  
 <text x="106" y="140">+</text>  
 <text x="106" y="164">−</text>  
 <text x="14" y="150">12 V</text>  
 <text x="190" y="32">R1 = 4 Ω</text>  
 <text x="404" y="150">R2 = 2 Ω</text>  
 <text x="158" y="85">I = 2 A (clockwise)</text>  
 </g>  
</svg>

Node **a** is the whole bottom wire, which touches the battery's − terminal. Node **b** touches the + terminal. Node **c** is the top-right corner, between R1 and R2.

---

> [!question] Entry Prediction  
> A hiker starts at node **a**, walks clockwise through the battery, R1 and R2, and arrives back at **a**. Each step changes the "electrical altitude" (potential). The current is 2 A clockwise.
>
> **(a)** Adding every rise as + and every drop as −, what total do you expect for the full trip? Does it depend on where you start?
>
> **(b)** A friend walks the loop **counterclockwise** from **a** instead. Believing "a resistor is always a drop," they write −4 V for R2, −8 V for R1 and −12 V for the battery (walked + to −). What total do they get, and why can't that be right?

> [!check]- Answer & Why  
> **(a)** The total is exactly **0 V**, wherever you start. Potential is a property of *location* (ch02.it02: ΔV depends only on endpoints). Returning to the starting location returns you to the starting potential, so the changes must cancel.
>
> **(b)** Your friend gets −24 V. That is impossible because it claims you finish 24 V "lower" at the same point you started. The error is the sign. Walking *against* the current through a resistor is a **rise** (+4 V and +8 V). The correct total is +4 + 8 − 12 = 0.

---

### Conceptual Why + Worked Example

#### Why the changes must cancel: the hiking loop

Picture a hiking loop that returns to its trailhead. Altitude is a property of each spot on the map. If you climb 300 m and descend 300 m, you are back at your starting altitude, so the ups and downs sum to zero. No trail can climb forever and still be a loop.

Electric potential works the same way. Potential energy per coulomb is the "altitude," and a coulomb of charge is the hiker. The battery acts like a **chairlift**: chemical energy lifts each coulomb up by $\varepsilon$. Each resistor is a **downhill trail** where the coulomb gives up energy as heat. Because $V$ depends only on position (ch02.it02),

$$
\Delta V_{\text{total}} = V_{\text{end}} - V_{\text{start}} = 0 \quad \text{when end = start.}
$$

You can see this by writing the three stages of our circuit as a sum:

$$
(V_b - V_a) + (V_c - V_b) + (V_a - V_c) = 0.
$$

Every node cancels once in and once out. This is **Kirchhoff's voltage law (the loop rule):** *the changes in potential around any closed loop sum to zero.*

#### The four sign moves

A change is a **rise** if the potential goes up as you walk, and a **drop** if it goes down.

| You walk… | Through… | Change |
| --- | --- | --- |
| from − to + | a battery | **+ε** (rise) |
| from + to − | a battery | **−ε** (drop) |
| *along* the current | a resistor | **−IR** (drop) |
| *against* the current | a resistor | **+IR** (rise) |

Why do the resistor signs behave this way? Inside a resistor the electric field points along the conventional current, and potential falls along the field (E is the negative slope of V, ch02.it02). Walking with the current goes downhill and walking against it goes uphill. The battery sign depends only on *which terminal you enter first*. The resistor sign depends on *your walking direction relative to the current*. These are two different tests.

#### Worked example: finding the current

**Step 1: choose conventions.** Assume the current is clockwise and walk clockwise, starting at **a**. Both choices are free. If the assumed current is wrong, the algebra returns a negative $I$ rather than an error. Choosing both the same way makes every resistor a drop.

**Step 2: battery.** We enter at the − terminal and leave at the + terminal, a rise of $+12$ V.

**Step 3: R1.** We walk along the current, so the change is $-I(4)$.

**Step 4: R2.** We walk along the current again, so the change is $-I(2)$.

**Step 5: close the loop.** We are back at **a**, so the sum is zero. The same current $I$ appears in both resistor terms, because the junction rule gave one current for the whole loop:

$$
+12 - 4I - 2I = 0 \;\Rightarrow\; 12 = 6I \;\Rightarrow\; I = 2\ \text{A}.
$$

This matches the 2 A in the prediction. The loop rule *predicted* it.

**Step 6: check by tracing the walk in code.**

```python
eps, R1, R2 = 12.0, 4.0, 2.0
I = eps / (R1 + R2)          # from the loop equation above
v = 0.0                      # start at node a
steps = [("battery, - to +", +eps),
         ("R1, along current", -I*R1),
         ("R2, along current", -I*R2)]
for name, dv in steps:
    v += dv
    print(f"{name}: change {dv:+.1f} V, altitude {v:.1f} V")
```

```
battery, - to +: change +12.0 V, altitude 12.0 V
R1, along current: change -8.0 V, altitude 4.0 V
R2, along current: change -4.0 V, altitude 0.0 V
```

The altitude ends at 0.0 V, exactly where it started.

**Step 7: verify the opposite walk.** Going counterclockwise from **a**, we cross R2 against the current (+4), R1 against the current (+8), then the battery from + to − (−12). The sum is $+4 + 8 - 12 = 0$, which agrees with the clockwise walk.

---

#### Ground and node voltage

Only potential *differences* have physical meaning (ch02.it01). To label points individually, we pick one point and declare it **ground**, meaning 0 V. Think of it as choosing sea level. The **node voltage** of any other node is its potential relative to ground. Using the trail log from the code, with ground at **a**:

| Node | Ground at **a** | Ground at **c** |
| --- | --- | --- |
| a | 0 V | −4 V |
| b | +12 V | +8 V |
| c | +4 V | 0 V |
| $V_b - V_a$ | 12 V | 12 V |
| $V_c - V_a$ | 4 V | 4 V |

Moving the ground shifts every label by the same amount. Every difference, and therefore every current ($I = 2$ A either way), is unchanged. Choosing ground changes the *names* of the altitudes, not the hill.

**Misconception 1: "A resistor is always a drop."** A resistor is a drop only when you walk *along* the current, and a rise when you walk against it. You choose the walking direction, so the sign depends on that choice. Step 7 showed both directions give the same physics.

**Misconception 2: "Ground soaks up current no matter what."** The ground symbol only means "call this point 0 V." Suppose a real ground wire is attached at node **a** only. That wire is a dead end, since it leads nowhere that completes a loop. By the junction rule, current into a dead-end wire must equal current out of it, which is zero. The loop's 2 A is untouched. Grounding *two different points* of a circuit does create a new path between them through the earth. That is a different circuit, not a case of ground "soaking up" current.

---

### Faded Example

A single loop contains **two opposing batteries**. Going clockwise from **a**:

- battery 1, $\varepsilon_1 = 12$ V, with its − terminal at **a** and its + terminal at **b**;
- R1 = 3 Ω from **b** to **c**;
- battery 2, $\varepsilon_2 = 4$ V, with its **+ terminal at c** and its − terminal at **d**;
- R2 = 1 Ω from **d** back to **a**.

Assume clockwise current $I$, walk clockwise from **a**, and ground **a**.

| Step | Element | Change | Altitude |
| --- | --- | --- | --- |
| 1 (given) | battery 1, − to + | $+12$ | $V_b = 12$ |
| 2 (given) | R1, along current | $-3I$ | $V_c = 12 - 3I$ |
| 3 | battery 2, entering at **c** | **?** | $V_d = $ **?** |
| 4 | R2, along current | **?** | back at **a** |

**5.** Write the loop equation and solve for $I$.  
**6.** Put numbers on $V_b$, $V_c$, $V_d$, and confirm the altitude returns to 0 at **a**.

> [!question] Fill in steps 3–6  
> What is the sign and size of the battery 2 change? What are $I$, $V_c$ and $V_d$?

> [!check]- Answer & Why  
> **Step 3:** We enter battery 2 at its + terminal and leave at its −, so it is a **drop of 4 V**. This is the battery rule in the table. The *terminals* decide the sign, not the current.  
> **Step 4:** R2 is along the current, so the change is $-1\cdot I$.  
> **Step 5:** $12 - 3I - 4 - I = 0 \Rightarrow 8 = 4I \Rightarrow I = 2$ A. Battery 2 pushes against battery 1, so only the net 8 V drives current through 4 Ω in total.  
> **Step 6:** $V_b = 12$ V. $V_c = 12 - 3(2) = 6$ V. $V_d = 6 - 4 = 2$ V. Crossing R2 drops $1(2) = 2$ V, so we reach $2 - 2 = 0$ V at **a**. ✓ The loop closes.
>
> If you had assumed *counterclockwise* current, you would get $I' = -2$ A. The minus sign means the true current is the opposite of your assumption, which is again 2 A clockwise.

---

### Boundary Conditions & Failure Modes

**The big boundary: changing magnetic flux.** The loop rule works because potential is a property of location, which requires the electric field to be conservative. If the magnetic flux through the loop is *changing*, Faraday's law produces an induced EMF around the loop. The field is then no longer conservative, and the sum of changes is not zero. In ordinary DC circuits the flux is constant, so the rule holds. We revisit this in ch05.

| Failure mode | Symptom | Fix |
| --- | --- | --- |
| Resistor always written as −IR | Sum won't close; impossible totals like −24 V | Sign comes from walking direction *relative to the current* |
| Battery sign taken from the current | Wrong net EMF when batteries oppose | Use terminals: − to + is +ε, + to − is −ε |
| Negative $I$ treated as an error | Confusion that the setup is "broken" | A negative result only means the true direction is opposite to your assumption |
| Absolute node voltages assumed meaningful | Disagreement over "the" voltage at a point | State the ground; only differences are physical |
| Ground treated as a current sink | Phantom current drawn through the ground symbol | A single grounded point is a dead end and carries no current |
| Wires and batteries treated as ideal | Small mismatches with real measurements | Add a battery's internal resistance as an extra resistor in the loop |

**Scope limit.** One loop gives one equation, enough for one unknown current. Circuits with branches need the junction rule working together with the loop rule, which later units build up.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A 10 V battery (+ terminal at **b**, − terminal at **a**) is connected in a single loop with R1 = 3 Ω from **b** to **c**, then R2 = 2 Ω from **c** back to **a**. Take clockwise current.
>
> **(a)** Use the loop rule to find $I$.  
> **(b)** With **c** grounded, find $V_a$, $V_b$ and $V_c$.  
> **(c)** Now ground **a** instead. What are $V_b$ and $V_c$, and what happens to the current?

> [!check]- Answer & Why  
> **(a)** $+10 - 3I - 2I = 0 \Rightarrow I = 2$ A.  
> **(b)** From **b** to **c** the potential falls by $IR_1 = 6$ V, so $V_b = +6$ V. From **c** to **a** it falls by $IR_2 = 4$ V, so $V_a = -4$ V (**a** is 4 V *below* **c**). $V_c = 0$ V. Check: $V_b - V_a = 10$ V, which equals the battery's rise. ✓  
> **(c)** Grounding **a** shifts every label up by 4 V: $V_b = 10$ V and $V_c = 4$ V. The current is still 2 A, because ground is a choice of zero and not a component.

> [!question] Transfer: a battery being charged  
> A 12 V battery's + terminal connects through a 2 Ω resistor to the **+ terminal of a 6 V battery**. The 6 V battery's − terminal connects back to the 12 V battery's − terminal. Treat the batteries as ideal.
>
> **(a)** Find the current and its direction.  
> **(b)** Is the 6 V battery supplying energy to the loop or absorbing it? Per coulomb, where does the 12 V battery's energy go?  
> **(c)** Verify with a walk *against* the current.

> [!check]- Answer & Why  
> **(a)** The batteries oppose each other. Walking along the current from the 12 V battery's + terminal, we pass the resistor (drop $-2I$), enter the 6 V battery at its + terminal (drop $-6$), and return to the 12 V battery's − terminal. Climbing through the 12 V battery adds $+12$:  
> $+12 - 2I - 6 = 0 \Rightarrow I = 3$ A. The current leaves the + terminal of the 12 V battery and enters the + terminal of the 6 V battery.  
> **(b)** Along the current, the 6 V battery is a drop of 6 V. Each coulomb *gives up* 6 J there, so it is **absorbing** energy (it is charging). Of the 12 J supplied per coulomb, 6 J is stored in the charging battery and $IR = 6$ J is lost as heat in the resistor.  
> **(c)** Start at the 12 V battery's − terminal and walk against the current. Through the 6 V battery from − to + is $+6$. Through the resistor against the current is $+IR = +6$. Through the 12 V battery from + to − is $-12$. The sum is $+6 + 6 - 12 = 0$. ✓ Both directions give the same $I$, and the resistor was a *rise* in this walk.

---

### Retention Anchors

**Decision triggers**

- A closed path exists and you need a current or a voltage → write the loop rule.
- A battery is crossed → check *which terminal you enter first*.
- A resistor is crossed → check *which way the current points relative to your walk*.
- Asked for the voltage "at a point" → state the ground first.

**Invariants**

- Around any closed loop in steady DC: $\sum \Delta V = 0$.
- Walking direction and assumed current direction are free choices. The physical answers do not depend on them.
- Moving the ground shifts every node voltage equally and leaves all differences and currents unchanged.

**Common error traps**

- "Resistor = always −IR." Walking against the current makes it +IR.
- "Current direction sets the battery sign." The terminals you cross set it.
- "Ground draws current." It is just 0 V, and a single dead-end connection carries none.
- Forgetting the boundary: changing magnetic flux through the loop breaks the rule (ch05).

**Looking ahead.** ch03.it06 uses this rule to derive how resistors share one current or one voltage.
