## Chapter 7 Synthesis: Rolling and Angular Momentum

This chapter ran on two ideas. Shape decides how energy is shared between moving and spinning, and the choice of ledger and axis decides which equation you can trust. The map, table and problems below mix the units together on purpose.

### Cross-Unit Mental Model Map

```mermaid
graph TD
  A["Shape number c<br/>I = c M R²"] --> B["Spin energy<br/>K_spin = ½ I ω²"]
  N["No-slip contact<br/>v = R ω"] --> B
  B --> C["Rolling K = ½ M v² (1 + c)"]
  A --> D["From rest: v = √(2gh / (1 + c))<br/>mass and radius cancel"]
  C --> D
  F["Static friction at a fixed contact point"] --> G["Moves energy from translation to spin<br/>no net work, no heat"]
  G --> C
  S["Too steep or too slick<br/>μs < tanθ · c/(1 + c)"] --> K["Skid: v ≠ R ω<br/>heat = f_k × sliding distance"]
  K -. "breaks" .-> N

  P["Name a point O"] --> L["L about O<br/>particle: m v d<br/>rigid axis: I ω"]
  L --> T["τ_ext = ΔL / Δt"]
  T --> CL["τ_ext = 0 about O<br/>so L_i = L_f"]
  CL --> KK["K = L² / 2I<br/>I changes, so K changes"]

  H["Unknown external force<br/>hinge, axle, friction"] --> P
  CL --> LED["Three ledgers"]
  LED --> W["Work → K"]
  LED --> J["Impulse → p"]
  LED --> AJ["Torque about O → L"]
  K --> LED
```

**How to read it.** The top cluster is the energy story for rolling. The bottom cluster is the angular momentum story. They meet at the ledgers, where you ask which channel (work, impulse or torque) an outside agent can use. An unknown force such as a hinge, axle or contact friction tells you where to put the axis. Its torque then drops out.

### Side-by-Side Discrimination Table

| Confusable pair | Reach for A when… | Reach for B when… | Failure mode if you mix them up |
| --- | --- | --- | --- |
| **Translation-only $K$** vs **rolling $K$** | A: the object only slides or falls, with no spin | B: the object rolls, so use $\tfrac12Mv^2(1+c)$ | Using $\tfrac12Mv^2$ for a rolling object gives a speed that is too high. You forget the spin share $c/(1+c)$. |
| **No-slip rolling** vs **skidding** | A: $\mu_s \ge \tan\theta\,\frac{c}{1+c}$, so $v=R\omega$ and friction does no net work | B: friction is too weak, so $v\ne R\omega$ and heat $=f_k\times$ sliding distance | Using $v=\sqrt{2gh/(1+c)}$ on a skidding object. The formula needs no-slip. |
| **$K$ conserved** vs **$L$ conserved** (skater) | A: only when no energy-changing process occurs, which is rare in spin problems | B: when external torque about the axis is zero, even while $I$ changes | Saying "$K$ stays constant" when the skater pulls in. In fact $K=L^2/2I$ rises as $I$ falls. |
| **$p$ conserved** vs **$L$ conserved** (hinge) | A: no external force at all | B: an external force acts at the pivot but has zero torque about it | Using $p$ when a hinge, pivot or axle is external. The hinge's impulse changes $p$ while $L$ about the hinge survives. |
| **Axis at the centre of mass** vs **axis at the unknown force** | A: when all external forces are known | B: when a hinge, axle or friction force is unknown. Put the axis there so its torque vanishes | Choosing the centre of mass and letting the unknown force's torque creep in. |
| **$r$** vs **$d$** (lever arm) | A: $r$ is the distance from $O$ to the object | B: $d$ is the perpendicular distance from $O$ to the line of motion, and $L=mvd$ | Using $r$ for $d$. A ball moving straight at $O$ has large $r$ but $d=0$, so $L=0$. |

**Quick rule of thumb.** Before any algebra, split the problem into stages. For each stage ask three questions: is there external work, is there an external force (impulse), and is there an external torque about my axis? Only a ledger whose answer is "no" is conserved.

### Interleaved Practice Set

> [!question] **Problem 1: Race and grip**  
> A solid cylinder ($c=\tfrac12$) and a thin hoop ($c=1$) are released from rest at the same height, $h=0.90\ \text{m}$, on a $30^\circ$ ramp. Take $g=9.8\ \text{m/s}^2$.  
> (a) If both roll without slipping, which wins, and what are the bottom speeds? Does their mass matter?  
> (b) Find the minimum $\mu_s$ each needs to roll without slipping. The ramp has $\mu_s=0.25$. Which object skids?

> [!check]- Answer & Why  
> **(a)** The cylinder wins. Use $v=\sqrt{2gh/(1+c)}$:
>
> - Cylinder: $\sqrt{17.64/1.5}\approx 3.43\ \text{m/s}$.
> - Hoop: $\sqrt{17.64/2}\approx 2.97\ \text{m/s}$.
>
> Mass and radius cancel, so they do not matter. Only the shape number $c$ does. The hoop puts more mass far from the axis, so a larger share of its energy goes into spin ($c/(1+c)=\tfrac12$ versus $\tfrac13$), leaving less for forward speed.
>
> **(b)** The requirement is $\mu_s\ge\tan\theta\,\frac{c}{1+c}$, with $\tan30^\circ\approx0.577$:
>
> - Cylinder: $0.577\times\tfrac13\approx0.19$, which is below $0.25$, so it rolls.
> - Hoop: $0.577\times\tfrac12\approx0.29$, which is above $0.25$, so it skids.
>
> The hoop needs more grip because friction must supply a bigger spin share. Once it skids, $v=R\omega$ is broken and heat appears, so the $2.97\ \text{m/s}$ formula no longer applies.

> [!question] **Problem 2: The skater's extra energy**  
> A skater spins with arms out: $I=3.0\ \text{kg·m}^2$, $\omega=2.0\ \text{rad/s}$. She pulls her arms in so that $I=1.5\ \text{kg·m}^2$. Ice friction is negligible.  
> (a) Find her new $\omega$.  
> (b) Compare her kinetic energy before and after. Is $K$ conserved? Where does any change come from?

> [!check]- Answer & Why  
> **(a)** No outside torque acts about her axis, so $L$ is conserved. $L=3.0\times2.0=6.0\ \text{kg·m}^2/\text{s}$, so $\omega_f=6.0/1.5=4.0\ \text{rad/s}$.
>
> **(b)** $K_i=\tfrac12(3.0)(2.0)^2=6\ \text{J}$ and $K_f=\tfrac12(1.5)(4.0)^2=12\ \text{J}$. As a check, $K=L^2/2I=36/3=12\ \text{J}$.
>
> $K$ doubled, so it is **not** conserved. Her muscles do internal work pulling her arms inward against the "outward" tendency of the spinning arms. The energy is not mysterious. The conserved quantity in a spin problem is $L$, not $K$.

> [!question] **Problem 3: Clay on a hinged rod**  
> A uniform rod ($M=2.0\ \text{kg}$, $\ell=1.0\ \text{m}$) hangs at rest from a frictionless hinge at its top end. About the hinge, $I_{\text{rod}}=\tfrac13M\ell^2\approx0.667\ \text{kg·m}^2$. A $0.50\ \text{kg}$ lump of clay moving horizontally at $4.0\ \text{m/s}$ hits the bottom tip and sticks. The swing is so brief that gravity's torque can be ignored.  
> (a) Which axis do you choose, and why?  
> (b) Find the rod's angular speed just after impact.  
> (c) How much kinetic energy is lost?  
> (d) Is $p$ conserved? Check numerically.

> [!check]- Answer & Why  
> **(a)** Put the axis at the hinge. The hinge force is unknown, and its torque about the hinge is zero, so it drops out.
>
> **(b)** $L_i=mv\ell=0.50\times4.0\times1.0=2.0\ \text{kg·m}^2/\text{s}$. Afterwards the clay's own $m\ell^2$ joins the rotating mass: $I_f=0.667+0.50(1.0)^2\approx1.167\ \text{kg·m}^2$. So $\omega=2.0/1.167\approx1.71\ \text{rad/s}$.
>
> **(c)** $K_i=\tfrac12(0.50)(4.0)^2=4.0\ \text{J}$ and $K_f=L^2/2I=4.0/2.33\approx1.71\ \text{J}$. About $2.3\ \text{J}$ is lost, which is the cost of sticking.
>
> **(d)** No. Just before impact $p=0.50\times4.0=2.0\ \text{kg·m/s}$. Just after, the rod's centre moves at $\omega\ell/2\approx0.86\ \text{m/s}$ and the clay at $\omega\ell\approx1.71\ \text{m/s}$, so $p_f=2.0(0.86)+0.50(1.71)\approx2.57\ \text{kg·m/s}$. The extra $\approx0.57\ \text{N·s}$ came from the hinge's impulse. The hinge changed $p$ but left $L$ about itself alone, which is why we chose it as the axis.

> [!question] **Problem 4: Name the ledger**  
> For each situation, say which ledger answers the question (energy, momentum or angular momentum), name the axis if one is needed, and say what is *not* conserved.  
> (a) A solid ball ($c=\tfrac25$) rolls without slipping from rest down a ramp of height $1.4\ \text{m}$. What is its bottom speed?  
> (b) A lump of clay is dropped vertically onto a spinning horizontal turntable and sticks. What is the turntable's new spin rate?  
> (c) A ball hits a door near the handle, and the door swings on its hinges.

> [!check]- Answer & Why  
> **(a) Energy ledger.** Rolling friction does no work on a fixed surface, so no heat term appears. $v=\sqrt{2gh/(1+c)}=\sqrt{27.44/1.4}\approx4.43\ \text{m/s}$. No axis is needed. Nothing needs to be conserved about a point here.
>
> **(b) Angular momentum ledger**, with the axis through the turntable's axle. The axle's force has zero torque about the axle. The falling clay has no angular momentum about a vertical axis, so only the turntable's $L$ is counted. Afterwards the clay adds its own $mr^2$ to $I$, so $\omega$ drops. $K$ is not conserved because sticking costs mechanical energy.
>
> **(c) Angular momentum ledger**, with the axis at the hinge. The hinge force is unknown and its torque about the hinge is zero. $p$ is not conserved because the hinge pushes. $K$ is not conserved if the ball sticks or the door squashes it.

### Novel Transfer Challenge

> [!question] **The bowling ball that starts without spin**  
> A solid ball ($I=\tfrac25MR^2$, so $c=\tfrac25$) slides onto a rough lane at $v_0=5.0\ \text{m/s}$ with no spin. Kinetic friction at the contact point spins it up until it rolls without slipping.  
> Friction's size is unknown, and you are not told how long the skid lasts.  
> (a) Find the ball's final rolling speed.  
> (b) What fraction of the initial kinetic energy ends up in the rolling motion? Where does the rest go?  
> (c) Is $p$ conserved? Is $K$?
>
> *Hint:* take your axis at a point on the floor, in line with the ball's centre. About that point, treat the ball's total angular momentum as $L = MvR + I\omega$. The first term is the whole mass moving with $d=R$, and the second is the spin.

> [!check]- Answer & Why  
> **Axis choice.** Friction is the unknown force. It acts along the floor, so its line of action passes through our floor point and its torque about that point is zero. Gravity and the normal force both act along the same vertical line through the ball's centre, so they cancel in torque. With no net external torque, $L$ about that floor point is conserved. We never need to know the friction.
>
> **(a)** Initially there is no spin, so $L_i=Mv_0R$. At the end (pure rolling, $\omega=v/R$): $L_f=MvR+\tfrac25MR^2\cdot\frac vR=MvR(1+\tfrac25)$. Setting $L_i=L_f$ gives $v=\dfrac{v_0}{1+c}=\dfrac{5.0}{1.4}\approx3.57\ \text{m/s}$.
>
> **(b)** $K_f=\tfrac12Mv^2(1+c)=\dfrac{\tfrac12Mv_0^2}{1+c}$, so the fraction kept is $\dfrac1{1+c}=\tfrac1{1.4}\approx71\%$. The other $\approx29\%$ is dissipated as heat during the skid, equal to $f_k\times$ sliding distance. Once the ball is rolling, friction stops doing net work and nothing more is lost. A hoop ($c=1$) would end at $v_0/2$ and keep only $50\%$ of its energy.
>
> **(c)** $p$ is not conserved. Friction is an external horizontal force, and the ball's momentum drops from $Mv_0$ to about $0.71\,Mv_0$. $K$ is not conserved either, because of the skid. Only $L$ about the friction line survives, and choosing the axis where the unknown force acts is what made the problem solvable.
