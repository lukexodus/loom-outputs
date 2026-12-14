## Galvanic Cells

### Advance Organizer

You already know three things this unit joins together:

- **Redox:** one species loses electrons (oxidation) while another gains them (reduction), and balanced half-reactions track both.
- **Charge, current, voltage:** current is charge passing per second, and voltage is energy delivered per coulomb of charge.
- **Gibbs energy:** $\Delta G < 0$ gives the spontaneous direction, and $-\Delta G$ is the most non-expansion work you can get out.

**The problem this unit solves:** a spontaneous redox reaction in one beaker hands electrons directly from particle to particle, and the energy mostly leaves as heat. How can you make those electrons take a detour through a wire, where they can run a motor or light a bulb?

A device that does this is a **galvanic cell** (also called a voltaic cell): a spontaneous redox reaction arranged so that it produces an electric current. The next unit puts numbers on cell voltages. This one builds the machine.

Unless stated otherwise, solutions here are $1\ \text{M}$ and at $25\,^\circ\text{C}$.

### Entry Prediction

> [!question] Commit before reading on  
> Beaker 1 holds a zinc strip in zinc sulfate solution. Beaker 2 holds a copper strip in copper(II) sulfate solution. A metal wire joins the two strips. **Nothing else connects the beakers.**
>
> Given that $\text{Zn} + \text{Cu}^{2+} \rightarrow \text{Zn}^{2+} + \text{Cu}$ is spontaneous, what happens?
>
> (a) A steady current flows until a reactant runs out.  
> (b) No sustained current flows.  
> (c) Electrons cross through the air between the beakers.
>
> Write your choice and one reason.

> [!check]- Answer & Why  
> **(b).** A tiny number of electrons shifts, then the flow stops. Moving electrons from one beaker to the other leaves one solution positively charged and the other negatively charged, and nothing can cancel that buildup. A spontaneous reaction still needs a complete path before it can proceed.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: the concrete event, all in one beaker

Put a zinc strip directly into blue copper(II) sulfate solution. A dark reddish-brown coating of copper grows on the zinc, the blue color fades, and the beaker warms.

At the zinc surface, a $\text{Cu}^{2+}$ ion bumps into the metal and takes two electrons from it:

$$
\text{Zn(s)} \rightarrow \text{Zn}^{2+}\text{(aq)} + 2e^- \qquad \text{(oxidation)}
$$

$$
\text{Cu}^{2+}\text{(aq)} + 2e^- \rightarrow \text{Cu(s)} \qquad \text{(reduction)}
$$

The electrons travel only atomic distances. You cannot put a bulb in that path.

#### Step 2: separate the two halves

Four terms first:

- An **electrode** is a solid conductor where electrons leave or enter the chemistry.
- An **electrolyte** is a solution containing ions that can move.
- A **half-cell** is one electrode together with its electrolyte, hosting one half-reaction.
- A **salt bridge** is a tube of gel soaked in a salt, such as $\text{KNO}_3$, that joins the two solutions.

Now keep $\text{Zn}$ and $\text{Cu}^{2+}$ in different beakers. The $\text{Cu}^{2+}$ can no longer touch the zinc, so electrons can reach it only by going through the wire.

```mermaid
flowchart LR
    subgraph L["ANODE half-cell: oxidation, negative terminal"]
        Zn["Zn(s) electrode"]
        ZnS["Solution: Zn²⁺ and SO₄²⁻"]
    end
    subgraph B["Salt bridge: KNO₃ in gel"]
        N["NO₃⁻ anions"]
        K["K⁺ cations"]
    end
    subgraph R["CATHODE half-cell: reduction, positive terminal"]
        Cu["Cu(s) electrode"]
        CuS["Solution: Cu²⁺ and SO₄²⁻"]
    end
    Zn -->|"electrons through the WIRE"| Cu
    Zn -->|"Zn²⁺ enters solution"| ZnS
    CuS -->|"Cu²⁺ plates out"| Cu
    N -->|"anions move to anode side"| ZnS
    K -->|"cations move to cathode side"| CuS
```

#### Step 3: trace one reaction event

Follow one zinc atom and keep a charge ledger for each solution. This is a simplified net count: in a real cell, crowds of ions each shift a little, and no single ion has to cross the whole bridge.

| Order of bookkeeping | Zinc side solution | Wire | Copper side solution |
| --- | --- | --- | --- |
| $\text{Zn}$ leaves the strip as $\text{Zn}^{2+}$ | $+2$ | $2e^-$ set off | $0$ |
| $\text{Cu}^{2+}$ takes $2e^-$ and becomes $\text{Cu}$ | $+2$ | $2e^-$ arrive | $-2$ |
| $2\,\text{NO}_3^-$ net enter the zinc side | $0$ |  | $-2$ |
| $2\,\text{K}^+$ net enter the copper side | $0$ |  | $0$ |

In a real cell these happen together, so large charges never build up.

#### Step 4: worked example, building the cell with reasons

1. **Check direction.** Using formation values, $\Delta G^\circ = (-147.1) - (+65.5) = -212.6\ \text{kJ/mol}$. It is negative, so the reaction runs as written. *Why first:* electrode names depend on which way the reaction actually goes.
2. **Split into half-reactions.** Zinc loses $2e^-$ and $\text{Cu}^{2+}$ gains $2e^-$. *Why:* each half gets its own beaker.
3. **Name the electrodes.** The **anode** is where oxidation happens (Zn). The **cathode** is where reduction happens (Cu). *Why:* the names describe the reaction at each surface.
4. **Send the electrons.** They go from anode to cathode through the wire. *Why:* they are released at the zinc and consumed at the copper.
5. **Send the ions.** Anions move toward the anode side and cations toward the cathode side. *Why:* the anode solution is gaining positive charge and the cathode solution is losing it.
6. **Write the cell notation**, a one-line description of the cell:

```text
Zn(s) | Zn²⁺(aq, 1 M) || Cu²⁺(aq, 1 M) | Cu(s)
   anode half-cell           cathode half-cell
```

| Symbol | Meaning |
| --- | --- |
| Single bar | Boundary between phases, such as solid and solution |
| Double bar | Salt bridge |
| Comma | Two species in the same phase |
| Left to right | Anode first, cathode last |

#### Step 5: faded example, your turn

For $\text{Cu(s)} + 2\,\text{Ag}^+\text{(aq)} \rightarrow \text{Cu}^{2+}\text{(aq)} + 2\,\text{Ag(s)}$, $\Delta G^\circ = -88.7\ \text{kJ/mol}$.

> [!question] Faded step A: electrodes and electrons  
> The direction check is done for you. Write both half-reactions, name the anode and cathode, and give the electron direction.

> [!check]- Answer & Why  
> Anode: $\text{Cu} \rightarrow \text{Cu}^{2+} + 2e^-$. Cathode: $2\,\text{Ag}^+ + 2e^- \rightarrow 2\,\text{Ag}$. Electrons go from Cu to Ag through the wire.
>
> Copper is the *cathode* in the zinc cell and the *anode* here. The name belongs to the job the electrode does in a particular cell, not to the metal.

> [!question] Faded step B: ions and notation  
> Which way do $\text{K}^+$ and $\text{NO}_3^-$ move? Write the cell notation. Why would $\text{KCl}$ be a poor choice for this salt bridge?

> [!check]- Answer & Why  
> $\text{NO}_3^-$ moves toward the copper (anode) side, and $\text{K}^+$ toward the silver (cathode) side.
>
> `Cu(s) | Cu²⁺(aq) || Ag⁺(aq) | Ag(s)`
>
> Chloride from a $\text{KCl}$ bridge would meet $\text{Ag}^+$ and precipitate solid $\text{AgCl}$, removing a reactant. Bridge ions should carry charge without reacting with anything in the half-cells.

#### The invariant rule

For every galvanic cell:

- **Oxidation at the anode, reduction at the cathode.** A memory aid is "An Ox, Red Cat."
- **Electrons:** anode to cathode, through the wire.
- **Anions:** toward the anode. **Cations:** toward the cathode.
- **Terminals:** the anode is negative and the cathode is positive. A **terminal** is the point where the outside circuit connects.

### First-Principles Mechanism & Misconceptions

#### Why the loop must close

Suppose the bridge is missing. The first few electrons leave the zinc side, which makes that side positive, and arrive at the copper side, which makes that side negative. The positive side now pulls electrons back and the negative side pushes them away. Almost immediately this opposition balances the chemical tendency to transfer, and net flow stops.

The bridge lets ions cancel the buildup, so electrons can keep moving. The circuit is a **closed loop of moving charge**: electrons carry it through metal, and ions carry it through solution.

#### Misconception 1: "Electrons travel through the salt bridge"

> [!question] Predict  
> You replace the salt bridge with a copper wire dipped into both solutions. The original wire between the electrodes stays in place. Will the cell work as before?

> [!check]- Answer & Why  
> **Refute:** no, it will not sustain the current as the bridge did. A metal wire moves electrons but cannot deliver $\text{K}^+$ or $\text{NO}_3^-$ into a solution. If electrons were what the bridge carried, a wire would be an excellent replacement.
>
> (The dipped wire's ends can develop chemistry of their own, but it is still not an ion path.)
>
> **Repair:** the bridge carries **ions only**. Free electrons do not travel through water over these distances. Electrons stay in the metal parts, and ions stay in the solutions and bridge.

#### Misconception 2: "The anode is always the positive terminal"

> [!question] Predict  
> In the Zn–Cu cell, you connect a voltmeter. Which strip is the negative terminal, and why?

> [!check]- Answer & Why  
> **Refute:** the anode, zinc, is **negative** here. Oxidation releases electrons into the zinc, and that electrode pushes them out into the wire.
>
> **Repair:** define the anode by its reaction (oxidation), never by a sign. In a galvanic cell that makes it the negative terminal. The label "anode" sounds like it should carry a fixed sign, but the sign depends on the kind of device, while the reaction-based definition always holds.

Conventional current, the direction positive charge *would* flow, runs opposite to the electrons: in the wire it goes from cathode (+) to anode (−).

#### Kinetic limits versus thermodynamic limits

Two setups can both show "nothing happening" for completely different reasons:

| Setup | $\Delta G^\circ$ | Why nothing happens | Would a path or faster route help? |
| --- | --- | --- | --- |
| Zn and $\text{Cu}^{2+}$ in separate beakers, no bridge | $-212.6\ \text{kJ/mol}$ | The route is blocked | Yes. Add the bridge and current flows |
| Cu strip in $\text{Zn}^{2+}$ solution | $+212.6\ \text{kJ/mol}$ | The forward direction is unfavorable | No. A better route cannot reverse the sign of $\Delta G$ |

The first is **kinetic** blockage: the system is **metastable**, able to lower its Gibbs energy but lacking a usable route. The second is a **thermodynamic** limit.

So **no current does not mean equilibrium**. A cell with its bridge in place but its wire disconnected has $\Delta G < 0$ for the overall reaction. A voltmeter, which draws almost no current, still reads about $1.10\ \text{V}$ for the Zn–Cu cell. Close the circuit and the reaction proceeds.

#### Boundary: real voltage sags under load

A **load** is whatever the cell is powering. When current is drawn, the measured voltage drops below the no-current reading for three reasons:

- Ions take effort to push through the solutions and bridge.
- Electron transfer at each surface happens at a finite rate.
- Reactant ions right next to an electrode can be used up faster than fresh ones arrive.

Suppose (illustrative numbers) the reading falls from $1.10\ \text{V}$ to $0.80\ \text{V}$. For $10\ \text{C}$ of charge, the load receives $8\ \text{J}$ instead of nearly $11\ \text{J}$. The shortfall leaves as heat.

$\Delta G$ sets the **ceiling** on useful work. The rate processes decide how much current you get and how far below that ceiling you operate.

The model also has limits: it needs an ionic path, the bridge ions must be unreactive, and the bridge's supply and contact are finite. A porous divider can serve as the ionic path in place of a tube.

### Contrasting Cases

| Case | Electron route | Ion path | Result |
| --- | --- | --- | --- |
| A: Zn–Cu cell | Through the wire | Salt bridge | Galvanic cell, sustained current |
| B: Cu with $\text{Fe}^{3+}/\text{Fe}^{2+}$ | Through the wire | Salt bridge | Galvanic cell, needs an inert electrode |
| Non-example C: Zn dipped in $\text{Cu}^{2+}$ | Directly at the zinc surface | Same solution | Spontaneous reaction, no usable current |
| Non-example D: two beakers and a wire | Wire present | None | No sustained current |

**Case B in detail.** The reaction $\text{Cu} + 2\,\text{Fe}^{3+} \rightarrow \text{Cu}^{2+} + 2\,\text{Fe}^{2+}$ has $\Delta G^\circ = -82.9\ \text{kJ/mol}$. Both iron species are dissolved ions, so that half-cell has no metal of its own to carry electrons. It uses an **inert electrode**, usually platinum, which conducts electrons without being consumed:

```text
Cu(s) | Cu²⁺(aq) || Fe³⁺(aq), Fe²⁺(aq) | Pt(s)
```

A solid iron electrode would be wrong here, because iron metal could itself react.

**A versus C.** Both run the same overall reaction with the same $\Delta G^\circ$. Under standard conditions, C releases about $219\ \text{kJ}$ of heat per mole of zinc. A can deliver **up to** $212.6\ \text{kJ}$ per mole as electrical work. The separation changes the route, which changes what you can get out of it.

### Exit Check (Unassisted Production)

Answer on paper before opening any key.

> [!question] 1. Mechanism recall  
> A working cell's salt bridge is lifted out. Explain the causal chain that stops the current. Then state whether the system has reached equilibrium.

> [!check]- Answer & Why  
> Electrons moving from anode to cathode leave the anode solution increasingly positive and the cathode solution increasingly negative. With no ions able to cancel this, the charge separation opposes further transfer and net current stops.
>
> It is **not** at equilibrium for the overall reaction. $\Delta G$ for that reaction is still negative, and replacing the bridge restarts the current. The route was removed, not the driving force.

> [!question] 2. Discrimination  
> Which of these can deliver a sustained current? Explain each.
>
> - (i) Two half-cells joined by a wire and a gel soaked in $\text{KNO}_3$.
> - (ii) Two half-cells joined by a wire and a tube of pure sugar gel.
> - (iii) Two half-cells joined by two metal wires and no bridge.
> - (iv) A zinc strip in copper(II) sulfate, with a bulb wired between two points on the strip.
>
> Assume the reaction in (i) to (iii) is spontaneous.

> [!check]- Answer & Why  
> Only **(i)**.
>
> - (ii) Sugar dissolves as neutral molecules, so it provides essentially no ions to carry charge.
> - (iii) Wires carry electrons, not ions, so the solutions cannot stay neutral.
> - (iv) Electrons pass directly from zinc to $\text{Cu}^{2+}$ at the surface. The reaction is not separated, so nothing forces them through the bulb.

> [!question] 3. Novel transfer  
> You are given $2\,\text{Ag(s)} + \text{Ni}^{2+}\text{(aq)} \rightarrow 2\,\text{Ag}^+\text{(aq)} + \text{Ni(s)}$ with $\Delta G^\circ = +199.8\ \text{kJ/mol}$.
>
> Design the galvanic cell these chemicals can form. Give the spontaneous reaction, anode, cathode, terminal signs, electron direction, ion directions with a $\text{KNO}_3$ bridge, cell notation, and which strip gains mass.

> [!check]- Answer & Why
>
> - **Spontaneous reaction:** reverse the given one: $\text{Ni} + 2\,\text{Ag}^+ \rightarrow \text{Ni}^{2+} + 2\,\text{Ag}$, with $\Delta G^\circ = -199.8\ \text{kJ/mol}$. A galvanic cell only runs in the spontaneous direction.
> - **Anode:** nickel, where oxidation occurs. It is negative.
> - **Cathode:** silver, where reduction occurs. It is positive.
> - **Electrons:** from Ni to Ag through the wire.
> - **Ions:** $\text{NO}_3^-$ toward the nickel side, $\text{K}^+$ toward the silver side.
> - **Notation:** `Ni(s) | Ni²⁺(aq) || Ag⁺(aq) | Ag(s)`
> - **Mass:** the silver strip gains mass as $\text{Ag}^+$ plates onto it. The nickel strip loses mass.

> [!question] 4. Spiral link: energy and coupling  
> A Zn–Cu cell runs a small motor that lifts a weight. It supplies $0.050\ \text{A}$ for $200\ \text{s}$ at a steady $0.90\ \text{V}$. Its no-current reading was $1.10\ \text{V}$.
>
> - (a) How much charge passed, and how much energy reached the motor?
> - (b) Why is that less than the ceiling for this charge?
> - (c) What is the shared go-between that couples the two half-reactions?

> [!check]- Answer & Why
>
> - (a) $q = It = (0.050)(200) = 10\ \text{C}$. Energy $= Vq = (0.90)(10) = 9.0\ \text{J}$.
> - (b) At the no-current voltage the same charge would correspond to $11\ \text{J}$. The missing $2.0\ \text{J}$ is lost as heat because drawing current involves ion movement and surface reactions at finite rates.
> - (c) **Electrons.** One half-reaction releases them and the other consumes them, so they cancel in the overall equation, just as a shared intermediate does in coupled reactions. Routing them through the motor lets part of the Gibbs energy decrease become lifting work.

### Retention Anchors

**Primitives**

- Half-cell: one electrode plus its electrolyte.
- Anode: oxidation. Cathode: reduction.
- Wire: carries electrons. Salt bridge: carries ions.
- Notation: anode on the left, cathode on the right, double bar for the bridge.

**Causal edges**

- Separating the half-reactions → electrons must use the wire.
- Electron transfer → charge starts to build up → ions migrate to cancel it.
- No ionic path → opposing charge separation → no sustained current.
- $\Delta G < 0$ → direction and work ceiling, but not the size of the current.
- Drawing current → voltage sags → less work and more heat.

**Refuted misconceptions**

- ✗ Electrons cross the salt bridge. ✓ Only ions do.
- ✗ The anode is always positive. ✓ The anode is where oxidation occurs, and it is negative in a galvanic cell.
- ✗ No current means equilibrium. ✓ The route may simply be blocked.
