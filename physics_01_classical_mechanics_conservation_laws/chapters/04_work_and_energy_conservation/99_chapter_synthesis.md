## Chapter 4 Synthesis: Work and Energy Conservation

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Choose the system and draw the forces"] --> B["ΣF = ma<br/>force at an instant"]
    A --> C["Work: force along a displacement"]
    C --> D["Work-energy theorem<br/>W_net = ΔK"]
    C --> E{"Does the work depend<br/>only on the endpoints?"}
    E -->|"Yes: gravity, ideal spring"| F["Potential energy<br/>ΔU = −W"]
    E -->|"No: sliding friction, drag"| G["Thermal energy<br/>E_th = f_k × s_slide"]
    D --> H["Energy ledger<br/>K_i + U_i + W_ext = K_f + U_f + E_th"]
    F --> H
    G --> H
    H -->|"W_ext = 0 and E_th = 0"| I["K + U is constant"]
    H --> J["Speed, height or compression"]
    J --> K["Radial force equation<br/>for N or T on a curve"]
    B --> K
    B --> L["Power by one force<br/>P = F · v"]
    J --> L
    H --> M["Average power<br/>P = ΔE / Δt"]
    L --> N["Efficiency<br/>η = P_useful / P_in"]
    M --> N
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A:** $W_{\text{net}} = \Delta K$ vs. **B:** ledger with $U$ | You know the work done by every force on one object | Your system includes the Earth or a spring, so you track $U$ | Counting gravity twice, as work *and* as $\Delta U_g$ |
| **A:** $K+U$ constant vs. **B:** full ledger | No sliding friction or drag, and no outside agent doing work | Something rubs, pushes, pulls or drives | Dropping $E_{th}$ or $W_{ext}$ |
| **A:** energy vs. **B:** $\Sigma F = ma$ | You compare speeds or positions at two moments | You need a force or acceleration at one instant | Expecting energy alone to give tension or time |
| **A:** average power vs. **B:** instantaneous power | You have energy transferred over a time interval | You have force and velocity at one moment | Using final speed to find average power |
| **A:** energy (J) vs. **B:** power (W) | You ask *how much* is transferred | You ask *how fast* it is transferred | Thinking a more powerful motor must use more energy for the same job |
| **A:** string at loop top vs. **B:** rod at loop top | The support can only pull, so the limit is $T = 0$ and $v^2 = gr$ | The support can push or pull, so the limit is $v = 0$ | Applying one minimum speed to both |

### Interleaved Practice Set

Use $g = 10\ \text{m/s}^2$. Before calculating, say which tool you will use and why.

> [!question] 1. The ramp winch  
> A motor-driven rope pulls a $50\ \text{kg}$ crate up a rough ramp at a constant $2.0\ \text{m/s}$. The rope is parallel to the ramp, $\sin\theta = 0.60$, $\cos\theta = 0.80$, and $\mu_k = 0.25$. The motor is $80\%$ efficient.
>
> (a) What input power does the motor need?  
> (b) For $5.0\ \text{m}$ of travel along the ramp, where does the input energy go?

> [!check]- Answer & Why  
> **(a)** Constant speed means $\Sigma F = 0$ along the ramp.
>
> - $N = mg\cos\theta = 400\ \text{N}$
> - $f_k = \mu_k N = 100\ \text{N}$
> - $T = mg\sin\theta + f_k = 300 + 100 = 400\ \text{N}$
> - $P_{\text{out}} = Tv = 800\ \text{W}$
> - $P_{\text{in}} = 800/0.80 = 1000\ \text{W}$
>
> **(b)** The trip takes $2.5\ \text{s}$, so the input is $2500\ \text{J}$.
>
> - Gravitational potential energy gained: $mgh = 50(10)(3.0) = 1500\ \text{J}$
> - Thermal energy from ramp friction: $100(5.0) = 500\ \text{J}$
> - Losses in the motor: $500\ \text{J}$
>
> **Why:** Forces give the rope tension, $Tv$ gives the power, and efficiency takes you back to the input. Using only $mgv$ would miss the friction.

> [!question] 2. The swinging ball  
> A $0.50\ \text{kg}$ ball on a $0.80\ \text{m}$ string is released from rest with the string horizontal. Ignore air resistance. Find the tension at the lowest point.

> [!check]- Answer & Why  
> **Speed from energy.** Tension is perpendicular to the motion, so it does no work.
>
> $$
> mgL = \tfrac12 mv^2 \Rightarrow v^2 = 2gL = 16\ \text{m}^2/\text{s}^2
> $$
>
> **Tension from the radial force equation.** At the bottom, inward is up.
>
> $$
> T - mg = \frac{mv^2}{L} \Rightarrow T = 5 + 10 = 15\ \text{N}
> $$
>
> **Why:** Energy links the two positions, and $\Sigma F = ma$ gives the force at one of them. The tension is $3mg$, not $mg$, because the ball is accelerating upward there.

> [!question] 3. Fastest at first touch?  
> A $2.0\ \text{kg}$ block is dropped from rest $0.40\ \text{m}$ above the top of a vertical ideal spring with $k = 600\ \text{N/m}$. Ignore air resistance and energy lost on contact.
>
> (a) Find the maximum compression.  
> (b) Is the block fastest when it first touches the spring?

> [!check]- Answer & Why  
> **(a)** The block is at rest at both ends. It falls a total of $0.40 + x$.
>
> $$
> mg(0.40 + x) = \tfrac12 kx^2
> $$
>
>
>
> $$
> 300x^2 - 20x - 8 = 0 \Rightarrow x = 0.20\ \text{m}
> $$
>
> **(b)** No. Just after contact, the spring force is still smaller than the weight, so the net force is downward and the block keeps speeding up. It is fastest where the forces balance:
>
> $$
> kx = mg \Rightarrow x \approx 0.033\ \text{m}
> $$
>
> **Why:** Energy gives the endpoint. The direction of the net force tells you whether $K$ is rising or falling.

> [!question] 4. The starting lift  
> A lift floor raises a $60\ \text{kg}$ passenger $4.0\ \text{m}$. The passenger starts from rest, accelerates uniformly and reaches $3.0\ \text{m/s}$.
>
> (a) How much work does the floor's normal force do?  
> (b) Compare its average power with its instantaneous power at the end.

> [!check]- Answer & Why  
> **(a)** The floor is an outside agent for the passenger-Earth system.
>
> $$
> W_N = \Delta K + \Delta U_g = 270 + 2400 = 2670\ \text{J}
> $$
>
> **(b)** The average speed is $1.5\ \text{m/s}$, so the time is $4.0/1.5 = 2.67\ \text{s}$.
>
> - $P_{\text{avg}} = 2670/2.67 \approx 1.0\ \text{kW}$
> - $a = v^2/(2d) = 1.125\ \text{m/s}^2$
> - $N = m(g + a) = 667.5\ \text{N}$
> - $P_{\text{end}} = Nv \approx 2.0\ \text{kW}$
>
> **Why:** The force is constant but the speed rises, so the power rises too. As a check, $Nd = 667.5(4.0) = 2670\ \text{J}$.

### Novel Transfer Challenge

> [!question] The gravity lamp  
> A lamp has no battery. A $12\ \text{kg}$ sack of sand descends $1.8\ \text{m}$ over $20$ minutes, turning gears that run a small generator. Half of the released gravitational energy reaches the LED as electrical energy.
>
> (a) What electrical power does the LED receive?  
> (b) The sack moves at a nearly constant speed. What upward force does the cord exert, and why doesn't the sack speed up as it would in free fall?  
> (c) A designer wants $10$ times the power for the same $20$ minutes. Will letting the sack fall $10$ times faster achieve this?

> [!check]- Answer & Why  
> **(a)** The released energy is $mgh = 12(10)(1.8) = 216\ \text{J}$. Half of it, $108\ \text{J}$, reaches the LED.
>
> $$
> P_{\text{LED}} = \frac{108\ \text{J}}{1200\ \text{s}} = 0.090\ \text{W}
> $$
>
> **(b)** The acceleration is essentially zero, so the cord pulls up with $T = mg = 120\ \text{N}$. The gear and generator system resists the motion. The cord does negative work on the sack, transferring energy out as fast as gravity supplies it, so $K$ stays tiny.
>
> As a check, $v = 1.8/1200 = 0.0015\ \text{m/s}$ and $Tv = 0.18\ \text{W}$. Half of that is $0.090\ \text{W}$.
>
> **(c)** No. Falling $10$ times faster could raise the power, but the sack would reach the bottom in $2$ minutes. The total energy is unchanged.
>
> For $10$ times the power over the full $20$ minutes, you need $10$ times the energy (at the same efficiency). That means $mh$ must be $10$ times larger: for example, $120\ \text{kg}$ through $1.8\ \text{m}$, or $12\ \text{kg}$ through $18\ \text{m}$.
>
> **Why:** Height and mass set the energy budget. Time sets how thinly that budget is spread.
