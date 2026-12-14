## Power and Efficiency

### Advance Organizer

**Where you are:** Chapter 4, Work and Energy Conservation. You can already track **how much** energy moves. This unit adds **how fast** it moves, which you need when choosing a motor.

**Two refreshers:**

- **Rate of change as slope:** on a graph of a quantity against time, the steepness (rise ÷ run) tells you how fast the quantity is changing.
- **Full energy ledger:** every joule that enters a process must be accounted for, including joules that friction turns into thermal energy (warming).

**One link back:** work is energy transferred by a force along a displacement, $W = Fd\cos\theta$, where $\theta$ is the angle between the force and the motion.

**Problem solved here:** "What motor do I need to lift this load, or drive this cart, at this speed, given that the motor wastes some energy?"

Throughout, $g = 9.8\ \text{m/s}^2$ and cables are ideal (massless and unstretchable).

> [!question] Entry Prediction  
> Two winches (motor-driven drums that wind in a cable) each lift a 20 kg crate 3.0 m at steady speed. Winch A takes 4.0 s. Winch B takes 12 s.
>
> 1. Which winch does more work on its crate?
> 2. What, if anything, is three times bigger for A?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **Neither.** Both crates gain the same gravitational energy: $mgh = 20 \times 9.8 \times 3.0 = 588\ \text{J}$.
> 2. **The rate of energy transfer.** A moves those 588 J in one third of the time, so it moves three times as many joules each second.
>
> Speed changes how quickly the bill is paid. The total bill for this lift stays the same.

### Concrete-to-Abstract Model

#### Step 1: Watch the joules arrive

| Time (s) | 0 | 2 | 4 | 6 | 8 | 10 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Energy delivered by A (J) | 0 | 294 | 588 | done | done | done | done |
| Energy delivered by B (J) | 0 | 98 | 196 | 294 | 392 | 490 | 588 |

On an energy–time graph, both would be straight lines while lifting. A's line is steeper:

- A: $588\ \text{J} \div 4.0\ \text{s} = 147\ \text{J/s}$
- B: $588\ \text{J} \div 12\ \text{s} = 49\ \text{J/s}$

That slope has a name. **Power** is the rate of energy transfer:

$$
P_{\text{avg}} = \frac{\Delta E}{\Delta t}
$$

Its unit is the **watt**: $1\ \text{W} = 1\ \text{J/s}$. A **kilowatt** (kW) is 1000 W.

So A delivers 147 W and B delivers 49 W. Going the other way, the area under a power–time graph gives the energy transferred.

#### Step 2: The same answer from force and speed

Winch A raises the crate at $3.0 \div 4.0 = 0.75\ \text{m/s}$. The velocity is constant, so the net force is zero and the cable pulls with $T = mg = 196\ \text{N}$.

Multiply force by speed:

$$
196\ \text{N} \times 0.75\ \text{m/s} = 147\ \text{W}
$$

This matches the slope, and here is why. In a tiny time $\Delta t$, a force does work $\Delta W = F\,\Delta x \cos\theta$. Divide both sides by $\Delta t$:

$$
\frac{\Delta W}{\Delta t} = F \cos\theta \,\frac{\Delta x}{\Delta t}
$$

Shrink $\Delta t$ toward zero, and $\Delta x / \Delta t$ becomes the velocity at that instant:

$$
P = \vec F \cdot \vec v = Fv\cos\theta
$$

This is the dot product you know: **only the part of the force along the motion counts.**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 215" width="100%" style="max-width:480px" role="img" aria-label="Force at an angle to velocity (svg_diagram)">  
<text x="240" y="20" text-anchor="middle" font-size="14" fill="currentColor">Only the part of F along v transfers energy (svg_diagram)</text>  
<line x1="30" y1="175" x2="450" y2="175" stroke="currentColor" stroke-width="1" />  
<rect x="60" y="125" width="80" height="50" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="100" y="155" text-anchor="middle" font-size="13" fill="currentColor">sled</text>  
<line x1="140" y1="150" x2="311" y2="64.5" stroke="currentColor" stroke-width="3" />  
<polygon points="320,60 311.5,69.9 307.1,60.9" fill="currentColor" />  
<text x="205" y="98" font-size="13" fill="currentColor">F (rope)</text>  
<line x1="140" y1="150" x2="310" y2="150" stroke="currentColor" stroke-width="3" />  
<polygon points="320,150 308,145 308,155" fill="currentColor" />  
<text x="220" y="168" font-size="13" fill="currentColor">F cos θ</text>  
<line x1="320" y1="60" x2="320" y2="150" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4" />  
<text x="330" y="108" font-size="13" fill="currentColor">F sin θ: no power</text>  
<path d="M170,150 A30,30 0 0,0 166.8,136.6" fill="none" stroke="currentColor" />  
<text x="176" y="145" font-size="12" fill="currentColor">θ</text>  
<line x1="140" y1="195" x2="250" y2="195" stroke="currentColor" stroke-width="3" />  
<polygon points="260,195 248,190 248,200" fill="currentColor" />  
<text x="270" y="200" font-size="13" fill="currentColor">v (motion)</text>  
</svg>

| Force compared with velocity | Sign of $P$ | Meaning |
| --- | --- | --- |
| Has a part along $\vec v$ | positive | force is feeding energy to the object |
| Perpendicular to $\vec v$ | zero | force transfers no energy at that instant |
| Has a part against $\vec v$ | negative | force is taking energy from the object |

Units check: $\text{N} \times \text{m/s} = \text{J/s} = \text{W}$.

#### Step 3: Real motors waste some

Suppose winch A draws 245 J of electrical energy each second but gives the crate only 147 J each second. The other 98 J warms the motor and gears.

```mermaid
flowchart LR
    S["Electrical supply<br/>245 W in"] --> M["Motor and gears"]
    M -->|"147 W useful"| U["Crate's gravitational energy"]
    M -->|"98 W wasted"| T["Thermal energy in motor and gears"]
```

**Efficiency**, written $\eta$ (the Greek letter "eta"), is the fraction of the input that does the job you wanted:

$$
\eta = \frac{\text{useful output energy}}{\text{total input energy}} = \frac{P_{\text{useful}}}{P_{\text{in}}}
$$

Here $\eta = 147/245 = 0.60$, or 60%. It has no unit and cannot exceed 1, because the ledger forbids getting out more than you put in.

To find what you must supply, **divide** by the efficiency:

$$
P_{\text{in}} = \frac{P_{\text{useful}}}{\eta}
$$

The input is always at least as large as the useful output.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: Driving up a ramp

A 300 kg electric cart climbs a straight ramp at a steady 2.0 m/s. The ramp angle has $\sin\theta = 0.10$. Resistive forces (axles, tyres, air) total 66 N against the motion. The motor and drive system are 80% efficient. Find the electrical input power.

Choose **up the ramp** as positive. The forces along the ramp are:

- the forward **drive force** $F$ (the ground pushes the cart forward as the motor turns the wheels),
- the weight component $mg\sin\theta$, down the ramp,
- the resistance, down the ramp.

The normal force is perpendicular to the motion, so it delivers no power.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Force balance | $F - mg\sin\theta - 66 = 0$ | Steady velocity means zero acceleration |
| 2. Drive force | $F = 300(9.8)(0.10) + 66 = 360\ \text{N}$ | The motor must match both backward forces |
| 3. Useful power | $P_{\text{useful}} = 360 \times 2.0 = 720\ \text{W}$ | $F$ is along $v$, so $\cos 0^\circ = 1$ |
| 4. Include losses | $P_{\text{in}} = 720 / 0.80 = 900\ \text{W}$ | Only 80% of the input reaches the wheels |

**Ledger check, per second:**

| Destination | Joules each second |
| --- | --- |
| Gravitational energy: $294\ \text{N} \times 2.0\ \text{m/s}$ | 588 |
| Warming caused by resistance: $66\ \text{N} \times 2.0\ \text{m/s}$ | 132 |
| Warming in motor and drive: $900 - 720$ | 180 |
| **Total input** | **900** |

Here "useful" means mechanical output at the wheels. Always state what you count as useful, since changing that choice changes the efficiency.

#### Faded Example: Your turn

> [!question] Lift with rail friction  
> A motor raises a 500 kg elevator car at a steady 1.5 m/s. The guide rails exert 600 N of friction. The motor system is 75% efficient. There is no counterweight.
>
> **Step 1 (done for you):** up is positive, and steady velocity gives $T - mg - f = 0$.
>
> **Step 2:** find the cable tension $T$.  
> **Step 3:** find the useful power, counted as the power delivered by the cable.  
> **Step 4:** find the electrical input power.

> [!check]- Answer & Why  
> **Step 2:** $T = 500(9.8) + 600 = 5500\ \text{N}$. Friction acts downward because the car moves upward, so the cable must overcome it as well as the weight.
>
> **Step 3:** $P_{\text{useful}} = Tv = 5500 \times 1.5 = 8250\ \text{W}$.
>
> **Step 4:** $P_{\text{in}} = 8250 / 0.75 = 11\,000\ \text{W} = 11\ \text{kW}$. Multiplying by 0.75 would give less input than output, which is impossible.

#### Worked Example 2: When the speed changes

Now the 20 kg crate starts from rest and accelerates upward at $0.50\ \text{m/s}^2$ for 4.0 s. Ignore motor losses and look only at the cable.

1. **Tension:** $T - mg = ma$, so $T = 20(9.8 + 0.50) = 206\ \text{N}$. The cable now exceeds the weight because the crate is speeding up.
2. **Speed:** $v = v_0 + at$, giving 1.0 m/s at 2 s and 2.0 m/s at 4 s.
3. **Power at an instant:** $P = Tv$ gives 206 W at 2 s and **412 W** at 4 s.
4. **Average power:** the rise is $\tfrac12(0.50)(4.0)^2 = 4.0\ \text{m}$, so $W = 206 \times 4.0 = 824\ \text{J}$. Then $P_{\text{avg}} = 824/4.0 = $ **206 W**.

A motor chosen using only the 206 W average would fall short near the end, where 412 W is needed. $P = \vec F\cdot\vec v$ describes **one instant**. Average power is **total energy ÷ total time**.

#### Misconception Repair

**"Power and energy are the same thing."**  
Watts describe **how fast** joules move. A 100 W lamp running for 10 h uses $100 \times 36\,000 = 3.6$ million J. A 1000 W heater running for 1 h uses $1000 \times 3600 = 3.6$ million J. The energy is equal, while the power differs tenfold. (Electricity bills call this amount 1 kilowatt-hour, which is a unit of energy.)

**"A more powerful motor does more work on the same lift."**  
For the same crate raised the same height, starting and ending at rest, with no friction on the load, the work is $mgh$. The more powerful motor can do it in **less time**. Its rating is the most it is designed to deliver, and a light or slow job may use only part of that.

**A related force trap:** "The cable must pull harder than the weight to keep the crate moving up." At constant velocity, $T = mg$ for a freely hanging crate. Extra pull is needed to **speed it up**, or to overcome friction if there is any.

### Exit Check (Production & Transfer)

Work unaided. Write your reasoning before opening each answer.

> [!question] 1. Explain the cause  
> A classmate says, "Motor B has twice the power rating of motor A, so B does twice the work raising the same load to the same floor." Correct this in two or three sentences. State what can differ.

> [!check]- Answer & Why  
> Both motors give the load the same gain in gravitational energy, $mgh$, so with no friction and the same start and end speeds, they do the same work on it. B can transfer that energy at up to twice the rate, so at full power it can finish in about half the time. The electrical energy each one draws depends on its **efficiency**, which the power rating alone does not tell you.

> [!question] 2. New setting: a water pump  
> A pump raises 5.0 kg of water every second through a height of 12 m. It is 65% efficient. Ignore the kinetic energy of the water. Find (a) the input power and (b) the input energy used in 10 minutes.

> [!check]- Answer & Why  
> **(a)** Each second the water gains $mgh = 5.0(9.8)(12) = 588\ \text{J}$, so $P_{\text{useful}} = 588\ \text{W}$. Then $P_{\text{in}} = 588/0.65 \approx 905\ \text{W}$.
>
> **(b)** $E_{\text{in}} = P_{\text{in}}\,\Delta t \approx 905 \times 600 \approx 5.4 \times 10^5\ \text{J}$.
>
> No single object is being tracked here. The definition of power as energy per time handles a steady flow directly.

> [!question] 3. Build the model: faster driving  
> A car drives on a level road at steady speed. The resisting force in newtons is $200 + 0.40v^2$, with $v$ in m/s. The first term is a constant resistance and the second is air drag. The drive system is 80% efficient.
>
> (a) Find the input power at 15 m/s and at 30 m/s.  
> (b) Find the input energy needed to travel 1.0 km at each speed.  
> (c) Explain why the two ratios differ.

> [!check]- Answer & Why  
> Steady velocity means the drive force equals the resisting force.
>
| Speed | Drive force | Useful power | Input power | Input energy for 1.0 km |
| --- | --- | --- | --- | --- |
| 15 m/s | 290 N | 4350 W | about 5.4 kW | about 360 kJ |
| 30 m/s | 560 N | 16 800 W | 21 kW | 700 kJ |
>
> Input energy is $F \times d / \eta$.
>
> **(c)** Power rises about 3.9 times because **both** the force and the speed increase: $P = Fv$. Energy per kilometre rises only about 1.9 times, the same factor as the force, because the faster car spends half as long covering that distance.

### Retention Anchors

**Core primitives**

| Idea | Relation | Plain meaning |
| --- | --- | --- |
| Average power | $P_{\text{avg}} = \Delta E/\Delta t$ | joules moved per second, over an interval |
| Instantaneous power | $P = \vec F\cdot\vec v$ | rate at which one particular force transfers energy now |
| Efficiency | $\eta = P_{\text{useful}}/P_{\text{in}}$ | fraction of the input that does the wanted job |

**Causal chain for motor problems**

Draw the forces → use $\Sigma F = ma$ to find the motor-driven force → multiply by the speed along that force → divide by $\eta$.

**Boundary conditions**

- $\vec F\cdot\vec v$ is instantaneous. It equals the average only if it stays constant over the interval.
- For changing power, use total energy ÷ total time for the average, and check the **peak** when sizing a motor.
- $P_{\text{useful}} = mgv$ applies to a vertical lift at **constant speed** with no friction. Acceleration or friction changes the required force.
- Real efficiency can change with load and speed. Treat a single value of $\eta$ as valid only for the stated operating condition.
