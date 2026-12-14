---
deck: Learning::physics_01_classical_mechanics_conservation_laws
tags: [weave, ch04]
status: draft
---

Q: [Ch4 / Work] A shelf holds a heavy box motionless all day. Why does the shelf do zero work on it?
A: The point where the force is applied has no displacement, so $W = 0$.
Extra: Muscle fatigue is internal energy use and is not evidence of mechanical work on the load.

---

Q: [Ch4 / Work] A normal force from a level table versus from a rising lift floor: which does work on a box, and why?
A: The lift floor does positive work because the box moves along the force. A stationary table does none.
Extra: A normal force does zero work only when it is perpendicular to the displacement of its point of application.

---

Q: [Ch4 / Work] You pull a sled $4\ \text{m}$ horizontally with $50\ \text{N}$ directed $60^\circ$ above the horizontal. How much work does your pull do?
A: $W = (50)(4)\cos 60^\circ = 100\ \text{J}$
Extra: Only the component along the displacement transfers energy through work.

---

Q: [Ch4 / Work] A force along the motion rises linearly from $0$ to $10\ \text{N}$ over $4\ \text{m}$. What work does it do?
A: $20\ \text{J}$, the triangular area under the force–position graph.
Extra: $W = Fd$ with the final force would overcount because the force was smaller earlier in the path.

---

Q: [Ch4 / Work-Energy] A net force acts only perpendicular to a particle's velocity. Why does its kinetic energy stay constant?
A: The net work is zero, so $\Delta K = 0$. Only the direction of the velocity changes.
Extra: Nonzero acceleration does not imply changing speed.

---

Q: [Ch4 / Work-Energy] A car skids $10\ \text{m}$ to rest from $30\ \text{km/h}$. With the same braking force, how far does it skid from $90\ \text{km/h}$?
A: $90\ \text{m}$
Extra: For fixed mass and stopping force, $d \propto v^2$, so tripling speed gives nine times the distance.

---

Q: [Ch4 / Work-Energy] A rigid sliding block versus a skater pushing off a wall: why can't the skater's $\Delta K$ be credited to work by the wall?
A: The wall's contact point does not move, so it does no work. The energy comes from the skater's internal stores.
Extra: The particle form of the work-energy theorem needs care for self-propelled or deforming bodies.

---

Q: [Ch4 / Potential Energy] Why can gravity have a potential energy but kinetic friction cannot?
A: Gravity's work depends only on the endpoints. Friction's work depends on the path taken.
Extra: A single stored value per configuration exists only for conservative forces.

---

Q: [Ch4 / Potential Energy] A book sits below your chosen zero height, so $U_g < 0$. Why is this not a problem?
A: The zero level is arbitrary, and only $\Delta U$ has physical effect.
Extra: Keep the same zero for every snapshot in one problem.

---

Q: [Ch4 / Springs] An ideal spring's stretch is increased from $x$ to $2x$. How does the energy added compare with the energy used to reach $x$?
A: It is three times as much: $\tfrac12k(2x)^2 - \tfrac12kx^2 = 3\left(\tfrac12kx^2\right)$.
Extra: Each additional bit of stretch acts against a larger spring force.

---

Q: [Ch4 / Energy Conservation] Two frictionless ramps have the same vertical drop but different steepness. How do the final speeds of blocks released from rest compare?
A: They are equal.
Extra: The height change fixes the change in $v^2$; the normal force does no work on a fixed ramp.

---

Q: [Ch4 / Energy Conservation] Two frictionless tracks give the same final speed from the same height. Why can't an energy bar chart say which trip is faster?
A: Energy snapshots compare states and contain no time information.
Extra: Travel time depends on the speed along the whole path.

---

Q: [Ch4 / Energy Conservation] A block starts from rest $5.0\ \text{m}$ above the bottom of a frictionless ramp. What is its speed at the bottom? Use $g = 9.8\ \text{m/s}^2$.
A: $v = \sqrt{2(9.8)(5.0)} \approx 9.9\ \text{m/s}$
Extra: Mass cancels because every energy term in this problem contains $m$.

---

Q: [Ch4 / Energy Conservation] A block is released from rest at height $h$ above an uncompressed vertical spring and compresses it by $x$ before stopping. What is the energy equation?
A: $mg(h + x) = \tfrac12kx^2$
Extra: Gravity keeps doing work during compression, so the total drop is $h + x$.

---

Q: [Ch4 / Energy Ledger] A block slides $3\ \text{m}$ out and $3\ \text{m}$ back on a rough floor under constant $f_k$. Which distance sets the thermal energy?
A: The sliding distance, $6\ \text{m}$, so $E_{th} = f_k(6\ \text{m})$.
Extra: Net displacement is zero, but kinetic friction dissipates energy on both legs.

---

Q: [Ch4 / Energy Ledger] You include $E_{th} = f_ks$ on the final side of a ledger. Why must friction be left out of $W_{ext}$?
A: Its effect is already counted in $E_{th}$, so adding it again double-counts it.
Extra: With both sliding surfaces inside the system, friction redistributes energy without changing the total.

---

Q: [Ch4 / Energy Ledger] An outside agent pushes a crate at constant speed across a level rough floor. Where does the work of the push end up?
A: In thermal energy: $W_{ext} = E_{th}$.
Extra: Constant speed and level ground give $\Delta K = 0$ and $\Delta U = 0$.

---

Q: [Ch4 / Energy Ledger] A block slides down a rough incline at angle $\theta$ for distance $s$, with no other forces besides gravity and contact. What is $E_{th}$?
A: $E_{th} = \mu_k mg\cos\theta\, s$
Extra: Here $N = mg\cos\theta$, not $mg$.

---

Q: [Ch4 / Power] $P = \vec F\cdot\vec v$ versus $P_{avg} = \Delta E/\Delta t$: what does each describe?
A: $\vec F\cdot\vec v$ is one force's transfer rate at an instant. $\Delta E/\Delta t$ is the average rate over an interval.
Extra: An instantaneous value can stand for the average when the power stays constant.

---

Q: [Ch4 / Power] A motor lifts $200\ \text{kg}$ at a constant $0.50\ \text{m/s}$ with efficiency $0.80$. What input power does it need? Use $g = 9.8\ \text{m/s}^2$.
A: $P_{in} = \dfrac{(200)(9.8)(0.50)}{0.80} \approx 1.2\ \text{kW}$
Extra: Divide the useful power by $\eta$ because the input must also cover losses.

---

Q: [Ch4 / Power] Why does a hoist need more power at a given speed while accelerating upward than while moving at constant velocity?
A: Its force must be $m(g+a)$ instead of $mg$, so $Fv$ is larger.
Extra: The extra power goes into increasing kinetic energy.

---

Q: [Ch4 / Power] A constant net force accelerates a cart from rest along a straight line. How does the final instantaneous net power compare with the average?
A: The final power is twice the average.
Extra: $v$ grows linearly in time, so $P = Fv$ does too; size a motor for the peak.

---

Q: [Ch4 / Tool Choice] A bead-like particle "just barely" completes a vertical loop on the inside of a track. What condition applies at the top?
A: $N = 0$, so $mg = mv^2/r$ and $v^2 = gr$.
Extra: A track that can only push inward cannot hold the particle on the circle at a lower speed.

---

Q: [Ch4 / Tool Choice] String versus light rigid rod: why is the minimum top speed for a vertical circle different?
A: A string needs $v_{top}^2 \ge gr$; a rod allows $v_{top}$ to approach $0$.
Extra: A rod can push as well as pull, so it can support the weight at low speed.

---

Q: [Ch4 / Tool Choice] A frictionless particle must just complete a loop of radius $r$. From what height above the loop's bottom should it be released from rest?
A: $h = \tfrac52 r$
Extra: Chain $v_{top}^2 = gr$ with $mgh = mg(2r) + \tfrac12mv_{top}^2$; a rolling ball would need more height.

---

Q: [Ch4 / Tool Choice] A pendulum is released from rest with its string horizontal. What is the tension at the lowest point?
A: $T = 3mg$
Extra: Energy gives $v^2 = 2gL$, then the radial equation gives $T - mg = mv^2/L$.

---

Q: [Ch4 / Tool Choice] Why can't constant-acceleration kinematics give the speed at the bottom of a curved frictionless track, while energy conservation can?
A: The tangential acceleration changes along the curve, but gravity's work depends only on the height change.
Extra: The energy method assumes the normal force stays perpendicular to the motion and nothing else does work.
