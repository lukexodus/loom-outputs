## Chapter 3 Synthesis: DC Circuits, Kirchhoff's Rules & RC Transients

This sheet pulls the chapter into one picture. Two conservation laws (charge and energy per charge) sit underneath everything. Resistors, sources, equivalents and capacitors are all built on them. Use the map to see the links, the table to pick the right tool, and the practice problems to work with the units mixed together.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
E["E field in the wire<br/>from surface charges"]
I["Current I = dq/dt<br/>drift, J = I/A"]
Q["Charge conservation<br/>no pile-up in steady DC"]
EN["Energy per charge<br/>is conserved"]
R["Resistance<br/>R = V/I, R = rho L/A"]
S["Real source<br/>EMF and internal r<br/>Vt = EMF - Ir"]
J["Junction rule<br/>I in = I out"]
L["Loop rule<br/>sum of voltage changes = 0"]
SP["Series and parallel<br/>dividers, R equivalent"]
ML["Multi-loop systematic<br/>B unknowns, B equations"]
TH["Thevenin equivalent<br/>Vth, Rth, meter loading"]
CAP["Capacitor memory<br/>i = C dv/dt"]
RC["RC charging<br/>tau = R C"]
SW["Switching, discharge<br/>energy accounting"]
DL["Digital gate delay<br/>t half = tau ln 2"]

E -->|"drives drift"| I
I -->|"same I along one path"| Q
I -->|"ratio of V to I"| R
S -->|"lifts energy per coulomb"| EN
S -->|"r acts like a series resistor"| SP
Q --> J
EN --> L
R -->|"drop of I times R"| L
J -->|"share one I"| SP
L -->|"share one V"| SP
J --> ML
L --> ML
SP -->|"reduction stalls on bridges or several sources"| ML
SP -->|"collapse the network behind two terminals"| TH
ML --> TH
TH -->|"Rth seen by the capacitor"| RC
CAP --> RC
L -->|"KVL plus i = C dv/dt"| RC
RC -->|"v is continuous at the flip"| SW
EN -->|"half becomes heat when charging"| SW
SW -->|"driver is a Thevenin source, load is C_L"| DL
```

### Side-by-Side Discrimination Table

| Pair | Reach for the first when… | Reach for the second when… | What goes wrong if you swap them |
| --- | --- | --- | --- |
| **Junction rule** vs **loop rule** | You need *currents* at a node or boundary (charge conservation, $\sum I_{in}=\sum I_{out}$) | You need *voltages* around a closed path (energy per charge, $\sum \Delta V=0$) | Writing $\sum V$ at a node or $\sum I$ around a loop. Applying the junction rule around a charging plate without $dq/dt$. Applying the loop rule through changing magnetic flux (ch05) |
| **EMF $\mathcal{E}$** vs **terminal voltage $V_t$** | You want the source's energy per coulomb, the "chemistry" number | You want what the load actually sees: $V_t=\mathcal{E}-Ir$ while delivering | Assuming the load gets the full $\mathcal{E}$. Forgetting that $V_t=\mathcal{E}+Ir$ when current enters the $+$ terminal (absorbing) |
| **$R=V/I$** vs **$R=\rho L/A$** | You are measuring or using one object at one operating point | You are asking how *shape and material* set $R$ for a uniform wire | Saying $R$ depends on $V$ or $I$. Treating diodes or hot filaments as constant-$R$. Forgetting mm² → $10^{-6}$ m² |
| **Series** vs **parallel** (and which divider) | Two elements share *one node and nothing else*: same $I$, voltage splits in proportion to $R$ (voltage divider) | Two elements span the *same two nodes*: same $V$, current splits in proportion to $1/R$ (current divider, other resistor on top) | Judging by how the drawing looks, not the node letters. Using the voltage divider when the middle node feeds a third branch. Thinking a new parallel branch adds resistance |
| **Reduce the network** vs **write equations** | One source, and series and parallel steps collapse it to one $R_{eq}$ | Sources in several branches, or a bridge. Use node voltages when there are few nodes, and branch currents when you need most branch currents | Forcing a reduction on a bridge. Adding loops that repeat earlier ones. Calling a negative current "wrong" when it is just opposite to your arrow |
| **Finding $V_{th}$** vs **finding $R_{th}$** (and the real meter) | $V_{th}$: remove the load and find the open-circuit voltage at the terminals | $R_{th}$: replace ideal voltage sources by *wires* and find $R$ at the terminals. Then compare $R_m$ with $R_{th}$ to see if a meter is loading the circuit | Turning a voltage source into an open circuit. Leaving the load in place. Trusting a voltmeter when $R_m$ is comparable to $R_{th}$ |
| **Capacitor at $t=0^+$** vs **$t\to\infty$** | Just after a switch: the capacitor keeps its old voltage (an uncharged one acts like a wire) | After a long time: current stops, the capacitor acts like a break | Setting $v(0^+)=0$ after "connecting a discharge resistor". Assuming currents are continuous (only $v_C$ is) |
| **Charging energy** vs **discharging energy** | Charging from rest: the battery supplies $CV_s^2$, the capacitor keeps half, half is heat, for *any* $R$ | Discharging: the capacitor's stored $\tfrac12CV^2$ becomes heat, and $R$ only sets the *time* | Saying "the battery's energy ends up in the capacitor". Thinking a larger $R$ wastes less energy |
| **$\tau=R_{th}C$** vs **$t_{1/2}=\tau\ln2$** | $\tau$ is the natural clock: 63% of the way after one $\tau$, about 90% after $2.3\tau$ | $0.69\,\tau$ is only for a 50% threshold | Using $\ln2$ for other thresholds. Reusing the old $R$ after a switch changes the circuit. Thinking the capacitor is "done" at $\tau$ |
| **Field-change speed** vs **drift speed** | Asking how fast the *push* (the field) reaches the bulb: nearly instant | Asking how fast the *carriers* move: mm/s, from $I=n|q|Av_d$ | "Electrons race from the switch to the bulb". "Current is used up" (energy is transferred, charge passes through) |

### Interleaved Practice Set

> [!question] **Problem 1: The sagging battery**  
> A 12 V battery with internal resistance $r = 1.0\ \Omega$ is connected across two resistors, $3.0\ \Omega$ and $6.0\ \Omega$, with both resistors joined to the same two battery terminals.  
> (a) What is the terminal voltage?  
> (b) What current flows in each resistor? Check it against the current leaving the battery.  
> (c) How much power is wasted as heat inside the battery, and how much does the battery deliver in total?  
> (d) The $3.0\ \Omega$ element is a uniform wire $2.0$ m long with cross-section $0.50\ \text{mm}^2$. What is its resistivity?  
> (e) The $3.0\ \Omega$ wire is swapped for one of the same material and area but twice as long. Does $V_t$ go up or down? By how much?

> [!check]- Answer & Why  
> **(a)** The two resistors share the same two nodes, so they are parallel: $R_{load} = (3\cdot 6)/(3+6) = 2.0\ \Omega$. The battery's $r$ is in series with that, so $I = 12/(2+1) = 4.0$ A. Then $V_t = \mathcal{E} - Ir = 12 - 4(1) = 8.0$ V. Check: $I R_{load} = 4(2) = 8$ V ✓.
>
> **(b)** Both resistors see $8.0$ V. $I_3 = 8/3 = 2.67$ A and $I_6 = 8/6 = 1.33$ A. Together they make $4.00$ A, matching the battery current (junction rule). The split is *not* 2 A and 2 A, because only the sum is guaranteed.
>
> **(c)** Internal heat is $I^2r = 16$ W. The battery delivers $\mathcal{E}I = 48$ W in total, of which $V_tI = 32$ W reaches the resistors. And $32 + 16 = 48$ ✓.
>
> **(d)** $\rho = RA/L = (3.0)(0.50\times10^{-6})/2.0 = 7.5\times10^{-7}\ \Omega\cdot$m. The key step is converting mm² to m².
>
> **(e)** The wire doubles to $6.0\ \Omega$, so the load becomes $6\|6 = 3.0\ \Omega$. Then $I = 12/(3+1) = 3.0$ A and $V_t = 12 - 3 = 9.0$ V. So $V_t$ goes *up* by 1 V. More load resistance means less current, which means less internal sag.
>
> **Tools used:** EMF and $r$, parallel reduction, junction rule, power, resistivity.

> [!question] **Problem 2: A divider, a meter and a capacitor**  
> A 9.0 V ideal battery drives a divider: $100\ \text{k}\Omega$ from the battery's $+$ terminal to node X, then $100\ \text{k}\Omega$ from X to the negative terminal (take that as ground).  
> (a) Find the Thévenin equivalent seen at X and ground.  
> (b) A voltmeter with $R_m = 1.0\ \text{M}\Omega$ is connected from X to ground. What does it read, and by what percentage is it off?  
> (c) Instead of the meter, a $2.0\ \mu$F capacitor, initially uncharged, is connected from X to ground at $t=0$. What is its voltage at $t = 0.10$ s, and what voltage does it approach?

> [!check]- Answer & Why  
> **(a)** Remove the load and use the divider: $V_{th} = 9.0\cdot\frac{100}{100+100} = 4.5$ V. For $R_{th}$, replace the ideal battery with a *wire*, so the two $100\ \text{k}\Omega$ resistors become parallel: $R_{th} = 50\ \text{k}\Omega$.
>
> **(b)** $V_{read} = V_{th}\dfrac{R_m}{R_{th}+R_m} = 4.5\cdot\dfrac{1000}{1050} \approx 4.29$ V. That is about $4.8\%$ low. The meter is not invisible, because $R_m$ is only 20 times $R_{th}$.
>
> **(c)** The capacitor sees $V_{th}$ and $R_{th}$, so $\tau = R_{th}C = (50\times10^{3})(2.0\times10^{-6}) = 0.10$ s. At $t=0.10$ s (one $\tau$): $v = 4.5(1-e^{-1}) \approx 2.84$ V. It approaches $4.5$ V, *not* 9 V.
>
> **Common slips:** using $100\ \text{k}\Omega$ or $200\ \text{k}\Omega$ for $R_{th}$, or opening the battery instead of shorting it.
>
> **Tools used:** voltage divider, Thévenin, real meters, RC charging.

> [!question] **Problem 3: Two batteries, one shared node**  
> Three branches join the same two nodes, $a$ (top) and $b$ (bottom, call it 0 V).  
> Branch 1: an ideal 10 V battery ($+$ toward $a$) in series with $1.0\ \Omega$.  
> Branch 2: an ideal 4 V battery ($+$ toward $a$) in series with $2.0\ \Omega$.  
> Branch 3: a single $2.0\ \Omega$ resistor.  
> (a) Why can't series-parallel reduction finish this?  
> (b) Find $V_a$ and the current in each branch. Use arrows pointing *into* $a$ for branches 1 and 2, and *down* from $a$ through branch 3.  
> (c) Which battery absorbs power? Show that the total power balances.

> [!check]- Answer & Why  
> **(a)** Two different branches contain sources, so no pair of elements can be collapsed into a single equivalent with one source.
>
> **(b)** There are 3 branches but only 2 nodes, so node voltage is the cheap method. It has one unknown, $V_a$. Junction rule at $a$ (in = out):  
> $\dfrac{10-V_a}{1}+\dfrac{4-V_a}{2}=\dfrac{V_a}{2}$.  
> This gives $12 = 2V_a$, so $V_a = 6.0$ V. The currents are $I_1 = 4.0$ A, $I_2 = (4-6)/2 = -1.0$ A, and $I_3 = 6/2 = 3.0$ A. Junction check: $4 + (-1) = 3$ ✓.
>
> **(c)** The negative $I_2$ is not an error. It means 1.0 A actually flows *down* branch 2, entering the $+$ terminal of the 4 V battery, so that battery *absorbs* $4\times1 = 4$ W (it is being charged). Battery 1 delivers $10\times4 = 40$ W. The resistors dissipate $4^2(1) + 1^2(2) + 3^2(2) = 16 + 2 + 18 = 36$ W. And $36 + 4 = 40$ ✓.
>
> **Tools used:** multi-loop strategy, junction rule, sign interpretation, power absorbed vs delivered.

> [!question] **Problem 4: How fast is a gate?**  
> A logic gate's output acts like a 1.0 V source in series with $R = 2.0\ \text{k}\Omega$. It drives a wire of $C_0 = 20$ fF plus $N = 4$ gate inputs of $10$ fF each. The output starts at 0 V and is then driven high.  
> (a) Find $C_L$ and $\tau$.  
> (b) How long until the output reaches the 0.5 V threshold?  
> (c) Fan-out rises to $N=8$. Does the delay double?  
> (d) For the rising transition, how much energy comes from the supply, and how much is lost as heat in the driver? When the output later falls back to 0 V, how much energy is dissipated?

> [!check]- Answer & Why  
> **(a)** $C_L = C_0 + NC_{in} = 20 + 4(10) = 60$ fF. $\tau = RC_L = (2000)(60\times10^{-15}) = 120$ ps.
>
> **(b)** Set $v = V(1-e^{-t/\tau}) = 0.5V$. This gives $t = \tau\ln2 \approx 0.69(120) \approx 83$ ps.
>
> **(c)** With $N=8$, $C_L = 100$ fF and $\tau = 200$ ps, so $t \approx 139$ ps. That is about $1.67\times$ longer, not $2\times$. Delay rises linearly with fan-out but is not proportional to it, because the fixed $C_0$ is always there.
>
> **(d)** Rising: the supply provides $CV^2 = (60\ \text{fF})(1.0\ \text{V})^2 = 60$ fJ. Half (30 fJ) is stored on the capacitor and half (30 fJ) is heat in the driver. Falling: the stored $\tfrac12CV^2 = 30$ fJ is dissipated. Neither number depends on $R$. The resistor only sets *how fast*.
>
> **Tools used:** RC charging, digital delay, discharge and energy accounting.

### Novel Transfer Challenge

> [!question] **The farm-gate sensor**  
> A sensor box at the far end of a field is powered by a 12 V battery pack with internal resistance $r = 0.50\ \Omega$. The two copper wires together run 100 m, with cross-section $1.0\ \text{mm}^2$ and $\rho_{Cu}=1.7\times10^{-8}\ \Omega\cdot$m. A $1000\ \mu$F capacitor sits across the sensor box terminals to smooth its radio bursts. At first the sensor is switched *off* (it draws no current), and the capacitor is uncharged when the cable is plugged in.  
> (a) Find the cable resistance and the Thévenin resistance the capacitor sees.  
> (b) Find $\tau$, the plug-in current at $t=0^+$, and the capacitor voltage at $t = 2\tau$.  
> (c) Once fully charged, how much heat was produced in total during charging, and how is it split between the cable and the battery's internal resistance?  
> (d) After a long time, the sensor switches on and acts like a $20\ \Omega$ resistor across the capacitor. What voltage does the capacitor settle to, with what time constant, and what are the battery current and the sensor current at the instant of switch-on?  
> (e) Estimate the drift speed during the plug-in current peak ($n = 8.5\times10^{28}\ \text{m}^{-3}$). Does the sensor have to wait for those electrons to travel down the cable?

> [!check]- Answer & Why  
> **(a)** $R_{cable} = \rho L/A = (1.7\times10^{-8})(100)/(1.0\times10^{-6}) = 1.7\ \Omega$. With the sensor drawing nothing, the battery's $r$ and the cable are in series, and the capacitor sees $V_{th} = 12$ V and $R_{th} = 0.50 + 1.7 = 2.2\ \Omega$.
>
> **(b)** $\tau = R_{th}C = (2.2)(1.0\times10^{-3}) = 2.2$ ms. At $t=0^+$ the uncharged capacitor acts like a wire, so $I = 12/2.2 \approx 5.5$ A. At $2\tau = 4.4$ ms: $v = 12(1-e^{-2}) \approx 10.4$ V.
>
> **(c)** The battery's EMF does $CV^2 = (10^{-3})(144) = 0.144$ J of work. The capacitor keeps half, $0.072$ J, and the other $0.072$ J becomes heat. The same current flows through both series resistances, so heat splits in proportion to $R$. The cable gets $\tfrac{1.7}{2.2}(0.072) \approx 0.056$ J and the battery's internal resistance gets about $0.016$ J.
>
> **(d)** Switch-on uses the recipe $v(t)=v_f+(v_i-v_f)e^{-t/\tau'}$. The capacitor starts at $v_i = 12$ V and cannot jump. The final value is a divider: $v_f = 12\cdot\frac{20}{22.2}\approx 10.8$ V. With the source zeroed, the capacitor sees $2.2\ \Omega$ in parallel with $20\ \Omega$, which is $\approx 1.98\ \Omega$, so $\tau' \approx 2.0$ ms. At $t=0^+$ the battery current is $(12-12)/2.2 = 0$, and the capacitor alone supplies $12/20 = 0.60$ A to the sensor. Currents can jump, but $v_C$ cannot. Eventually the battery supplies $12/22.2 \approx 0.54$ A.
>
> **(e)** $v_d = \dfrac{I}{nqA} = \dfrac{5.45}{(8.5\times10^{28})(1.6\times10^{-19})(1.0\times10^{-6})} \approx 4\times10^{-4}$ m/s, about 0.4 mm/s. At that speed a single electron would need about $2.5\times10^{5}$ s (roughly three days) to cross 100 m. The sensor does *not* wait for that, because the field change travels down the cable far faster than the carriers drift, and the wire is already full of charges ready to move.
>
> **Tools used:** resistivity, EMF and $r$, series sharing, Thévenin, RC charging, capacitor continuity at a switch, energy accounting, drift.
