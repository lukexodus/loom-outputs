## Simple Harmonic Motion: The Restoring Pattern

### Advance Organizer

**Where this fits.** Earlier units asked: given the forces, what does the motion do? Here we apply that question to motion that *repeats*, such as a mass on a spring or a vibrating string. Repeating back-and-forth motion is called **oscillation**. The problem for this unit is a spring-and-block system that bounces back and forth. Where is it fastest? Where does its speed change most? Does the time for one round trip depend on how far you pulled it?

**Two refreshers (one sentence each):**

- **Time-stepping (ch00.it07):** to follow something that keeps changing, repeat tiny steps of *new = old + rate × Δt*.
- **Hooke's law (ch03.it05):** an ideal spring exerts $F = -kx$, where $x$ is the displacement from its natural length, $k$ is the stiffness in N/m, and the minus sign means "opposes the displacement."

**Why these first.** We need time-stepping because "how long?" is a question about many steps added up. We need Hooke's law because it supplies the force for every step.

> [!question] Entry Prediction  
> A 1 kg block rests on a frictionless table, attached to a spring. You pull it 0.10 m to the right, hold it still, and release it. Commit to two guesses before reading on:
>
> 1. Where is the block moving fastest: far right, centre, or far left?
> 2. Next time you pull it 0.20 m instead. Is the time for one full back-and-forth longer, the same, or shorter?

> [!check]- Answer & Why
>
> 1. **Centre.** The spring force is biggest at the ends, but force sets how fast the speed *changes*, not the speed itself. The block keeps gaining speed all the way to the centre.
> 2. **The same.** A longer pull means a longer trip, but it also means a stronger force and a faster block. The trace below shows these effects cancel exactly. If you guessed otherwise, you are in good company; the unit tests that guess directly.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete scenario

**Defaults for this unit.** Block mass $m = 1$ kg, spring stiffness $k = 4$ N/m, frictionless horizontal table, time step $\Delta t = 0.1$ s. Right is positive. We put $x = 0$ where the spring is at its natural length. That position is the **equilibrium**: the place where the net force on the block is zero (the spring is neither stretched nor squeezed, and weight and normal force cancel).

The figure shows the force at three positions.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 300" role="img" aria-label="Horizontal spring and block shown at +A, at equilibrium, and at minus A, with the spring force always pointing toward equilibrium" style="max-width:100%;height:auto" font-family="sans-serif" font-size="13">  
<title>Restoring force at +A, 0 and −A for a horizontal spring and block (svg_diagram)</title>  
<line x1="30" y1="25" x2="30" y2="275" stroke="currentColor" stroke-width="5" />  
<line x1="340" y1="20" x2="340" y2="280" stroke="currentColor" stroke-dasharray="5 4" opacity="0.6" />  
<text x="340" y="14" text-anchor="middle" fill="currentColor">equilibrium (x = 0)</text>  
<polyline points="30,60 50,60 85,50 120,70 155,50 190,70 225,50 260,70 295,50 330,70 365,50 400,60 420,60" fill="none" stroke="currentColor" stroke-width="2" />  
<rect x="420" y="42" width="40" height="36" fill="none" stroke="currentColor" stroke-width="2" />  
<line x1="440" y1="32" x2="360" y2="32" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah)" />  
<text x="400" y="26" text-anchor="middle" fill="currentColor">F</text>  
<text x="480" y="56" fill="currentColor">x = +A = +0.10 m</text>  
<text x="480" y="74" fill="currentColor">F = −0.40 N (leftward), v = 0</text>  
<polyline points="30,150 50,150 75,140 100,160 125,140 150,160 175,140 200,160 225,140 250,160 275,140 300,150 320,150" fill="none" stroke="currentColor" stroke-width="2" />  
<rect x="320" y="132" width="40" height="36" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="480" y="146" fill="currentColor">x = 0 (equilibrium)</text>  
<text x="480" y="164" fill="currentColor">F = 0, but v is at its largest</text>  
<polyline points="30,240 50,240 65,230 80,250 95,230 110,250 125,230 140,250 155,230 170,250 185,230 200,240 220,240" fill="none" stroke="currentColor" stroke-width="2" />  
<rect x="220" y="222" width="40" height="36" fill="none" stroke="currentColor" stroke-width="2" />  
<line x1="240" y1="212" x2="320" y2="212" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah)" />  
<text x="280" y="206" text-anchor="middle" fill="currentColor">F</text>  
<text x="480" y="236" fill="currentColor">x = −A = −0.10 m</text>  
<text x="480" y="254" fill="currentColor">F = +0.40 N (rightward), v = 0</text>  
</svg>

A force that always points back toward equilibrium, and grows the farther the block is from it, is a **restoring force**. Hooke's law $F = -kx$ is exactly that: at $x = +0.10$ m, $F = -(4)(0.10) = -0.40$ N. Check the units: N/m × m = N ✓.

#### Step 2: Representational. A worked trace of the loop

Each step of the loop does four things, in this order. Velocity updates first, then position uses the *new* velocity.

```mermaid
flowchart LR
  X["position x"] -->|"F = -k x"| F["force F"]
  F -->|"a = F / m"| A["acceleration a"]
  A -->|"v = v + a Δt"| V["velocity v"]
  V -->|"x = x + v Δt"| X
```

**Worked example, step 1** (start $x = 0.1000$, $v = 0$):

1. Force: $F = -kx = -(4)(0.1000) = -0.400$ N. The negative sign means toward equilibrium.
2. Acceleration: $a = F/m = -0.400/1 = -0.400$ m/s².
3. Velocity first: $v = 0 + (-0.400)(0.1) = -0.0400$ m/s. The force acts during the step, so the block picks up its push before it moves.
4. Then position: $x = 0.1000 + (-0.0400)(0.1) = 0.0960$ m.

**Step 2** repeats with the new $x$: $a = -4(0.0960) = -0.384$; $v = -0.0400 + (-0.384)(0.1) = -0.0784$; $x = 0.0960 + (-0.0784)(0.1) = 0.0882$.

Notice that the acceleration *shrank* ($-0.400 \to -0.384$) while the speed *grew* ($0.0400 \to 0.0784$). Acceleration is how fast the speed changes, not the speed itself. Continuing the loop gives this table (each row's $a$ comes from that row's $x$):

| $t$ (s) | $x$ (m) | $a = -4x$ (m/s²) | $v$ (m/s) |
| --- | --- | --- | --- |
| 0.0 | 0.1000 | −0.400 | 0 |
| 0.1 | 0.0960 | −0.384 | −0.0400 |
| 0.2 | 0.0882 | −0.353 | −0.0784 |
| 0.3 | 0.0768 | −0.307 | −0.1137 |
| 0.4 | 0.0624 | −0.249 | −0.1444 |
| 0.5 | 0.0454 | −0.182 | −0.1693 |
| 0.6 | 0.0267 | −0.107 | −0.1875 |
| 0.7 | 0.0069 | −0.027 | −0.1982 |
| 0.8 | −0.0132 | +0.053 | −0.2009 |

**Reading the table.** The block crosses $x = 0$ between 0.7 s and 0.8 s. Straight-line interpolation puts that at about 0.73 s. (A smaller $\Delta t$ shifts this value slightly. We only compare it across cases, so that doesn't matter.)

> [!question] Faded Example 1: one more row  
> Using the same loop, compute the row at $t = 0.9$ s. Start from $x = -0.0132$, $v = -0.2009$, $a = +0.053$. Do velocity first, then position, then the acceleration for the new row. Does the speed rise or fall?

> [!check]- Answer & Why  
> $v = -0.2009 + (+0.053)(0.1) = -0.1956$ m/s. Then $x = -0.0132 + (-0.1956)(0.1) = -0.0328$ m. Then $a = -4(-0.0328) = +0.131$ m/s².
>
> The speed fell from 0.2009 to 0.1956. Once $x$ is negative, $a$ is positive and opposes the leftward motion. The block is past the centre, so the restoring force now slows it.

#### Step 3: Abstract. Naming the pattern

The table shows the pattern in three parts:

- **Speed** rises while $x$ keeps one sign, because $a$ keeps the same sign as the push toward the centre. It peaks as $x$ crosses 0.
- **Acceleration** is largest at the ends (−0.400 at release) and passes through zero at the centre.
- **At the centre** the force is zero, so $v$ stops *changing* but is not zero. Newton's first law carries the block through.

Now we name the quantities we need to describe a repeating motion:

- **Amplitude** $A$: the largest distance from equilibrium. Here $A = 0.10$ m, because the block starts from rest at $x = +0.10$ m.
- **Period** $T$: the time for one full **cycle**, meaning back to the same position *and* moving in the same direction. We need "same direction" because the block passes $x = 0.05$ m once going left and once going right, and those are different moments in the cycle.
- **Frequency** $f = 1/T$: cycles per second. Its unit is the **hertz** (Hz), where 1 Hz = 1 cycle/s.

> [!question] Checkpoint: new words  
> A student counts 5 full cycles of a bouncing block in 12.0 s. Find $T$ and $f$, and confirm they are consistent.

> [!check]- Answer & Why  
> $T = 12.0\text{ s}/5 = 2.4$ s per cycle. $f = 1/T = 1/2.4 \approx 0.42$ Hz, which is the same as $5/12$ cycles per second. Consistency check: $f \times T = 0.42 \times 2.4 \approx 1$, as it must be, because "cycles per second" times "seconds per cycle" leaves a pure count of 1 cycle.

### First-Principles Mechanism & Misconceptions

**The causal chain.** The displacement $x$ sets the force. The force sets the acceleration (Newton's second law). The acceleration changes the velocity. The velocity changes the displacement, which sets a new force. This is a feedback loop, and the *sign* of the feedback is what makes it repeat. Because the force always opposes the displacement, a positive $x$ pushes the velocity negative, and a negative $x$ pushes it positive. The block can never run away, and it can never rest anywhere except $x = 0$ with $v = 0$.

**Misconception 1: "Speed is greatest at the extremes, where the force is biggest."**

- **Predict.** The force is largest at $x = \pm A$, so surely the block is fastest there.
- **Refute.** Look at the table's first row. At $t = 0$ the force is the largest it ever gets (−0.400 N), yet $v = 0$. For the block to turn around, its velocity must go from one sign to the other, so it must pass through zero. The turning points are the *slowest* moments. A ball tossed upward does the same thing: at the apex $v = 0$ while $a = -g$ is still acting.
- **Repair.** Force is not speed. Force sets the *rate of change* of speed. The speed accumulates all the acceleration the block has had so far, so it is largest where the accumulating stops, at the centre. This also refutes the impetus idea that motion is "stored force." Here the force is zero exactly when the speed peaks.

**Misconception 2: "A bigger amplitude means a longer period, because there is farther to go."** We test this by timing two amplitudes in the loop.

> [!question] Faded Example 2: time a bigger swing  
> Run the loop from $x = 0.2000$ m, $v = 0$ (same $m$, $k$, $\Delta t$). Fill in the rows for $t = 0.1$ and $t = 0.2$ (compute $a$, then $v$, then $x$). Then compare each number with the $A = 0.10$ table. What do you notice?

> [!check]- Answer & Why
>
| $t$ (s) | $x$ (m) | $a$ (m/s²) | $v$ (m/s) |
| --- | --- | --- | --- |
| 0.0 | 0.2000 | −0.800 | 0 |
| 0.1 | 0.1920 | −0.768 | −0.0800 |
| 0.2 | 0.1763 | −0.705 | −0.1568 |
>
> Every entry is **twice** the matching entry from the $A = 0.10$ table (0.1763 is 2 × 0.08816 before rounding). Twice the displacement gives twice the force, twice the acceleration, twice the velocity change per step, and twice the position change per step.

**Why the period cannot change.** Each loop rule is linear: scale the input by 2 and the output scales by 2. So the whole $A = 0.20$ trace is the $A = 0.10$ trace with every number doubled, row by row. The block crosses $x = 0$ when $x$ changes sign, and doubling a number does not change its sign. The crossing therefore happens in the *same* step. The bigger swing travels twice as far but moves twice as fast; peak speed is about 0.40 m/s instead of about 0.20 m/s.

- **Repair.** Period is independent of amplitude *because the force is proportional to displacement*. In the loop this is exact, not approximate.

**Boundary conditions.** The model needs (1) a restoring force proportional to displacement on both sides of equilibrium, and (2) negligible damping, meaning friction and drag are ignored. A vertical spring qualifies if you measure $x$ from the hanging-at-rest position, as the next section shows.

### Contrasting Cases

| Scenario | Force vs. position | Time to reach centre when $A$ doubles | Does our model apply? |
| --- | --- | --- | --- |
| **A.** Block on horizontal ideal spring ($k = 4$, $m = 1$) | $F = -kx$ | Unchanged (same step count) | **Yes** |
| **B.** Mass hanging on a vertical ideal spring ($k = 98$ N/m, $m = 1$ kg, $g = 9.8$) | Net force $= -k\,(\text{distance below hanging position})$ | Unchanged | **Yes**, with $x$ measured from the hanging position |
| **C.** Non-example: a track that pushes the block toward the centre with a *constant* 0.40 N | Magnitude does not grow with $x$ | Changes: 0.71 s for $A = 0.10$, 1.00 s for $A = 0.20$ | **No**. Restoring, but not proportional |
| **D.** Non-example: spring plus strong drag (ch03.it06) | Spring term plus a speed-dependent term | Amplitude shrinks each swing | **No**. Damping is not negligible |

**Checking B.** At rest the spring stretches $mg/k = 9.8/98 = 0.10$ m, where spring pull cancels weight. Pull the mass 0.05 m lower, to a stretch of 0.15 m. The net upward force is $98(0.15) - 9.8 = 4.9$ N, which equals $k \times 0.05$. Weight and spring cancel at the hanging position, so moving away from it changes only the spring's part. The same pattern appears with $x$ measured from there.

**Checking C.** With constant $a_0 = 0.40$ m/s², starting from rest, $\Delta x = \tfrac{1}{2}a_0t^2$ (the trapezium area under a rising $v$–$t$ line). Setting $\Delta x = A$ gives $t = \sqrt{2A/a_0}$, which is 0.71 s for $A = 0.10$ and 1.00 s for $A = 0.20$. A constant force does not double when the distance doubles, so the speed-up does not keep pace with the longer trip. The spring does keep pace, and that is the difference.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Same system ($k = 4$ N/m, $m = 1$ kg). At one instant $x = -0.05$ m and the block is moving to the right. (a) Find the force and acceleration, with signs. (b) Is the speed rising or falling? (c) What changes about this once the block passes $x = 0$?

> [!check]- Answer & Why  
> (a) $F = -4(-0.05) = +0.20$ N, so $a = +0.20$ m/s². Positive means rightward, toward equilibrium. (b) The velocity is rightward (positive) and the acceleration is positive, so they agree and the speed is **rising**. (c) Past $x = 0$, $x$ is positive, so $a$ is negative while $v$ is still positive. They now disagree, so the speed **falls**. At $x = 0$ the acceleration is zero, so the speed is at its peak there.

> [!question] 2. Discrimination  
> Double the amplitude in each system. Which keep the same time to reach the centre? (i) horizontal ideal spring; (ii) constant 0.40 N push toward a centre line; (iii) mass hanging on an ideal spring, with $x$ measured from the hanging position.

> [!check]- Answer & Why  
> **(i) and (iii).** In both, the net force is proportional to the distance from equilibrium, so the whole trace scales and the sign change happens in the same step. In (ii) the force does not grow with distance, so the time grows by about 1.41 (the square root of 2).

> [!question] 3. Novel transfer  
> A 2 kg block is attached to a spring with $k = 8$ N/m on a frictionless table and released from rest at $x = 0.30$ m. (a) Find the initial acceleration. (b) Find $v$ and $x$ after the first $\Delta t = 0.1$ s step. (c) Without running the loop further, estimate the time to reach $x = 0$ and the peak speed, using the $A = 0.10$ table. Explain your reasoning.

> [!check]- Answer & Why  
> (a) $a = -kx/m = -(8)(0.30)/2 = -1.2$ m/s². (b) $v = -0.12$ m/s, and $x = 0.30 + (-0.12)(0.1) = 0.288$ m. (c) The acceleration rule is $a = -4x$, the same as before: doubling $m$ exactly cancels doubling $k$. So this trace is the $A = 0.10$ table multiplied by 3 (check: $3 \times 0.0960 = 0.288$ ✓). The time to the centre is therefore the same, about 0.73 s, and the peak speed is about $3 \times 0.20 = 0.60$ m/s.

> [!question] 4. Spiral link: drag versus restoring force  
> In the terminal-velocity loop (ch03.it06), $a$ was zero once the drag balanced the pull, and the object stayed that way. In the spring loop, $a$ is also zero at $x = 0$ while $v$ is nonzero. Why does the spring-mass not "settle" at that moment the way the falling object does? Also say which input of the $a$-line differs between the two loops.

> [!check]- Answer & Why  
> In the drag loop, $a$ depends on $v$. When $a = 0$, $v$ stays unchanged, so the balance persists and the object coasts at constant speed. In the spring loop, $a$ depends on $x$. At $x = 0$, $a = 0$ only for an instant, because the nonzero $v$ moves the block to $x \neq 0$ on the very next step, and a force reappears. That force opposes the motion and slows the block, then reverses it. The balance is momentary, not sustained, so nothing holds the block at the centre.

### Retention Anchors

**Lean primitives**

- Equilibrium: the position where the net force is zero. Measure $x$ from there.
- Restoring force: always points toward equilibrium and grows with distance, as $F = -kx$.
- Amplitude $A$: the largest distance from equilibrium. Period $T$: the time for one cycle (same place, same direction). Frequency $f = 1/T$ in Hz.

**Causal edges**

- $x \to F \to a \to v \to x$, a loop whose opposing sign makes the motion repeat.
- Force is zero at the centre, so $v$ stops changing there and sits at its peak.
- Force is proportional to $x$, so the whole trace scales and the period is independent of amplitude.

**Refuted misconceptions**

- "Fastest at the extremes": no. $v = 0$ at the turning points even though $|a|$ is largest there.
- "Bigger swing, longer period": no. A doubled swing takes the same time to reach the centre, because the force doubles too (valid only for a force proportional to $x$ and negligible damping).

**Next:** ch08.it02 offers a second way to see this same motion. Today we used only the force-and-loop view.
