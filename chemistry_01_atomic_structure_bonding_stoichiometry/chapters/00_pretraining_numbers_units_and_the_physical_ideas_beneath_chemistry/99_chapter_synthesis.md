## Chapter 0 Synthesis: Pre-training: Numbers, Units, and the Physical Ideas Beneath Chemistry

This chapter gave you two toolkits. The first is a **number toolkit**: scientific notation, unit factors, ratios and percents, significant figures, and small systems of equations. The second is a **physical-idea toolkit**: charge, Coulomb's law, potential energy curves, vectors, and waves. Chemistry will ask you to use them together. A typical question reads a measurement, converts its units, applies a physical law, and reports an answer with honest precision.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    subgraph NT["Number toolkit"]
        SN["Scientific notation<br/>+ SI prefixes<br/>(it01)"]
        UF["Unit-factor method<br/>units cancel<br/>(it02)"]
        RP["Ratio, percent,<br/>isolate one unknown<br/>(it03)"]
        SF["Significant figures<br/>carry digits, round once<br/>(it04)"]
        LS["Small linear systems<br/>substitution<br/>(it05)"]
    end

    subgraph PT["Physical-idea toolkit"]
        CL["Charge + Coulomb's law<br/>F = k|q1q2|/r²<br/>(it06)"]
        PE["Potential energy curves<br/>minimum = stable<br/>(it07)"]
        VC["Vectors + symmetry<br/>net arrow or cancel<br/>(it08)"]
        WV["Waves + light<br/>v = λν<br/>(it09)"]
    end

    SN -->|"prefix becomes power of ten"| UF
    UF -->|"leftover unit = target unit"| RP
    RP -->|"formula rearranged for one unknown"| SF
    SF -->|"every substituted value is measured"| LS
    LS -->|"balance-style counting rules"| RP

    SN -->|"k, r², and nm-to-m"| CL
    UF -->|"nm to m, kJ to J"| WV
    RP -->|"rearrange F or v = λν"| CL
    RP -->|"rearrange"| WV

    CL -->|"opposite charges attract,<br/>energy falls as they approach"| PE
    PE -->|"several pairs act at once"| VC
    CL -->|"each force is an arrow"| VC
    VC -->|"net arrow = 0 or not"| PE

    SF -.->|"final answer precision"| WV
    SF -.->|"final answer precision"| PE
```

Read the map in two directions. The number tools on the left are the **grammar** for every answer. The physical ideas on the right are the **content** of chemistry. Coulomb's law gives a force, the energy curve turns force into stability, vectors combine several forces, and waves connect light to energy changes.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode if you mix them up |
| --- | --- | --- | --- |
| **Adding exponents** vs **matching exponents** | A (add exponents): you are **multiplying** powers of ten | B (match exponents first): you are **adding or subtracting** numbers in scientific notation | Writing $3\times10^{4}+2\times10^{3}=5\times10^{7}$ |
| **Prefix m** vs **prefix µ** (and nm vs pm) | m is $10^{-3}$ | µ is $10^{-6}$ | Off by a factor of 1000 |
| **Linear factor** vs **powered factor** | Length: $1\ \text{m}=100\ \text{cm}$ | Volume: $1\ \text{m}^3=10^{6}\ \text{cm}^3$ (cube the whole factor) | Using 100 for a cubic conversion |
| **Part** vs **whole** in percent | The whole is the thing after "percent **of**" | The part is the piece you are told about | Dividing by the wrong number, or multiplying when you should divide in reverse-percent problems |
| **Measured** vs **exact** numbers | Measured: sets sig figs (a ruler reading, a balance reading) | Exact: counted or defined (12 beakers, 1000 g/kg) and never limits the answer | Rounding a result to 1 sig fig because of "1000 g/kg" |
| **Multiply/divide rule** vs **add/subtract rule** for sig figs | Multiply/divide: keep the **fewest sig figs** | Add/subtract: keep the **fewest decimal places** | Keeping too many or too few digits |
| **Attraction** vs **repulsion** | Opposite signs attract | Same signs repel | Predicting a minimum in the energy curve for like charges |
| **Force** vs **potential energy** | Force: how hard the pair pushes or pulls at distance $r$ (falls as $1/r^{2}$) | Energy: how much is stored in the arrangement (the stable arrangement is at the minimum) | Saying "stable means unreactive", or thinking far apart means stronger force |
| **Adding lengths** vs **adding vectors** | Lengths add only when arrows point the **same** way | Vectors add head-to-tail or by components | Adding the sizes of forces at an angle |
| **Cancellation** vs **no cancellation** | Cancels: equal magnitudes **and** exact symmetry | Leftover arrow: one arrow unequal, missing, or misplaced | Assuming symmetry holds when one arrow differs |
| **Wavelength** vs **frequency** (and **period**) | λ is length per repeat (m) | ν is repeats per second (Hz); $T = 1/\nu$ | Assuming a longer λ means higher ν. They move in **opposite** directions at fixed speed |
| **Amplitude** vs **frequency** | Amplitude: height of the wave | Frequency: crests per second | Putting amplitude into $v=\lambda\nu$ |

### Interleaved Practice Set

> [!question] Problem 1: Orders of magnitude, units, and precision  
> A violet light wave has a wavelength of $4.05\times10^{2}$ nm. A microwave has a wavelength of $12.2$ cm.  
> (a) Convert each wavelength to metres in scientific notation.  
> (b) How many orders of magnitude longer is the microwave wavelength than the violet one? (Estimate with the exponents.)  
> (c) Compute the frequency of the violet light using $c = 3.00\times10^{8}$ m/s, reporting the correct number of significant figures.

> [!check]- Answer & Why  
> **(a)** Violet: $4.05\times10^{2}\ \text{nm}\times\dfrac{10^{-9}\ \text{m}}{1\ \text{nm}}=4.05\times10^{-7}\ \text{m}$.  
> Microwave: $12.2\ \text{cm}\times\dfrac{10^{-2}\ \text{m}}{1\ \text{cm}}=1.22\times10^{-1}\ \text{m}$ (coefficient adjusted into $1\le a<10$).
>
> **(b)** Divide the sizes and subtract the exponents: $\dfrac{1.22\times10^{-1}}{4.05\times10^{-7}}\approx0.30\times10^{6}=3.0\times10^{5}$. The wavelengths differ by about **five orders of magnitude** (the result is roughly $3\times10^{5}$, so "about 5 orders" is an approximation, not an exact value).
>
> **(c)** From $v=\lambda\nu$, rearrange to $\nu=c/\lambda$ (isolate one unknown):  
> $\nu=\dfrac{3.00\times10^{8}\ \text{m/s}}{4.05\times10^{-7}\ \text{m}}=7.407\ldots\times10^{14}\ \text{s}^{-1}$.  
> Both inputs have **3 sig figs**, so report $7.41\times10^{14}\ \text{Hz}$.
>
> **Why:** The nm-to-m conversion has to happen before $c$ is used so that length units cancel. The prefix becomes a power of ten, the unit factor does the conversion, and the sig-fig rule for division decides the final digits. Carry the extra digits during the calculation and round once at the end.

> [!question] Problem 2: Coulomb's law with proportional reasoning  
> Two small charged spheres attract each other with a force of $0.80$ N at a separation of $r$. Without using a calculator:  
> (a) What is the force if the separation is tripled?  
> (b) What is the force if one charge is doubled **and** the separation is halved?  
> (c) A student claims, "The farther apart they are, the stronger the pull, because there is more room for the field." Identify and correct the error.

> [!check]- Answer & Why  
> **(a)** Distance ×3 → force ÷9: $0.80/9\approx0.089$ N.
>
> **(b)** One charge ×2 → force ×2. Distance ×½ → force ×4 (because $1/(\tfrac12)^2=4$). Combined factor: $2\times4=8$, so $F=8\times0.80=6.4$ N.
>
> **(c)** The claim is false. The force **falls** as $1/r^{2}$. Greater separation means a weaker pull.
>
> **Why:** Coulomb's law is a proportion. Each change to a variable multiplies the force by a factor, and you can combine the factors. The check for reasonableness is direction: closer should give a bigger force, farther a smaller one. The "ratio" thinking from the percent and proportion unit applies directly, and so does the squared-relationship warning (do not scale a squared relationship as if it were linear).

> [!question] Problem 3: Energy curve plus unit conversion  
> Two ions sit at the minimum of their energy-versus-distance curve, where $E=-450$ kJ/mol (zero reference: far apart). Pulling them apart to infinite separation requires supplying that much energy. A second pair of ions has the same charge magnitudes but the same sign.  
> (a) How many joules per mole is the well depth of the first pair, in scientific notation?  
> (b) What does the curve for the second pair look like, and why is there no stable separation?  
> (c) A student says, "The first pair is stable, so it will never react." Evaluate.

> [!check]- Answer & Why  
> **(a)** $450\ \text{kJ/mol}\times\dfrac{10^{3}\ \text{J}}{1\ \text{kJ}}=4.50\times10^{5}\ \text{J/mol}$. The well depth is the energy needed to pull the pair from the minimum to far apart.
>
> **(b)** Same-sign charges repel at every distance, so the energy only rises as they approach. There is **no minimum** and no well, hence no stable pair. Bigger charge product makes a deeper well only for **opposite** charges.
>
> **(c)** The student confuses stability with reactivity. **Stable** means lower in energy than the alternative arrangement. **Reactivity** depends on barriers. A low-energy pair can still react if a path with an accessible barrier exists.
>
> **Why:** The sign comes from Coulomb's law (opposite attract, same repel), the curve shape comes from long-range attraction plus short-range push-back, and the unit factor handles kJ to J. Positive energy released means $E_{\text{start}}-E_{\text{end}}>0$.

> [!question] Problem 4: Vectors, symmetry, and a counting rule  
> Three equal-magnitude forces of $5.0$ N pull on a central point at angles $0^{\circ}$, $120^{\circ}$, and $240^{\circ}$.  
> (a) What is the net force?  
> (b) One of the three forces is removed. What are the magnitude and direction of the leftover net force?  
> (c) Separately, a compound has atoms A, B, and C with these rules: "A has twice as many as C," and "B has three times as many as C." Find the smallest whole-number counts for A, B, C by anchoring C at 1, then explain why anchoring would be wrong if a rule were "A + C = 10."

> [!check]- Answer & Why  
> **(a)** Equal magnitudes at $120^{\circ}$ spacing cancel. The x components are $5.0(1+\cos120^{\circ}+\cos240^{\circ})=5.0(1-0.5-0.5)=0$, and the y components are $5.0(0+\sin120^{\circ}+\sin240^{\circ})=0$. **Net force = 0 N.**
>
> **(b)** Remove one arrow and the leftover is **equal in size and opposite in direction** to the removed arrow: **5.0 N**, pointing opposite to the removed force.
>
> **(c)** Anchor $c=1$. "A is twice C" gives $a=2c=2$. "B is three times C" gives $b=3c=3$. The smallest whole-number answer is **A : B : C = 2 : 3 : 1**, which has no common factor. Verify against the original rules: $2=2\times1$ ✓, $3=3\times1$ ✓.  
> Anchoring fails for "A + C = 10" because that rule is not a pure comparison. It fixes a total, so scaling all unknowns together would break it.
>
> **Why:** Cancellation needs equal magnitudes **and** exact symmetry, and removing one arrow leaves its opposite. The linear-system habit (write one equation per rule, anchor, substitute, verify against the original rules) works because pure-comparison rules survive scaling.

### Novel Transfer Challenge

> [!question] An unfamiliar scenario: a laser pointer pulling on a charged speck  
> A student models a tiny charged speck of dust, with charge $+2.0\times10^{-9}$ C, held near a second fixed speck with charge $-3.0\times10^{-9}$ C. The student also notes that the dust is lit by a laser pointer of wavelength $532$ nm.
>
> Use $k=9.0\times10^{9}\ \text{N}\,\text{m}^{2}/\text{C}^{2}$ and $c=3.00\times10^{8}$ m/s.
>
> (a) The two specks are $2.0$ mm apart. Find the magnitude of the attractive force, with correct sig figs and units. Is the force attractive or repulsive?  
> (b) The student moves the specks so that they are $4.0$ mm apart. By what factor does the force change? Verify using your answer from (a).  
> (c) Find the frequency of the laser light.  
> (d) Three identical copies of the $+2.0\times10^{-9}$ C speck are placed at $120^{\circ}$ spacing around the $-3.0\times10^{-9}$ C speck, each $2.0$ mm away. What is the net force on the central speck? Then one outer speck is removed: what is the net force now?

> [!check]- Answer & Why  
> **(a)** First convert distance: $2.0\ \text{mm}\times\dfrac{10^{-3}\ \text{m}}{1\ \text{mm}}=2.0\times10^{-3}\ \text{m}$.  
> $F=\dfrac{k|q_1q_2|}{r^{2}}=\dfrac{(9.0\times10^{9})(2.0\times10^{-9})(3.0\times10^{-9})}{(2.0\times10^{-3})^{2}}$.  
> Numerator: $9.0\times2.0\times3.0=54$, and the exponents give $10^{9-9-9}=10^{-9}$, so $54\times10^{-9}=5.4\times10^{-8}$.  
> Denominator: $(2.0\times10^{-3})^{2}=4.0\times10^{-6}$.  
> $F=\dfrac{5.4\times10^{-8}}{4.0\times10^{-6}}=1.35\times10^{-2}$ N. All inputs have 2 sig figs, so report $\mathbf{1.4\times10^{-2}\ N}$ (0.014 N). The charges have **opposite signs**, so the force is **attractive**.
>
> **(b)** Distance ×2 means force ÷4. $1.35\times10^{-2}/4\approx3.4\times10^{-3}$ N, which rounds to $3.4\times10^{-3}$ N. (Using the rounded 0.014 N would give 0.0035 N; this is why you carry digits and round once.)
>
> **(c)** $\nu=\dfrac{c}{\lambda}=\dfrac{3.00\times10^{8}}{532\times10^{-9}}=\dfrac{3.00\times10^{8}}{5.32\times10^{-7}}=5.639\ldots\times10^{14}$. Three sig figs: $\mathbf{5.64\times10^{14}\ Hz}$. This frequency lies in the visible range (the wavelength falls between red and violet in the spectrum ordering radio → … → visible → … → gamma).
>
> **(d)** Each outer speck attracts the central one with the same magnitude $1.35\times10^{-2}$ N, and the three force arrows point toward the outer specks at $120^{\circ}$ spacing. Equal magnitudes plus exact symmetry means they **cancel**: **net force = 0**. Remove one outer speck and the leftover net force is **equal in size and opposite in direction to the removed speck's pull**, so about $1.4\times10^{-2}$ N pointing **away from the removed speck's position** (that is, toward the two remaining specks' side, along the line through the removed one).
>
> **Why this works:** The answer chains four units of the chapter. The prefix and unit-factor tools convert mm and nm to metres. Scientific-notation exponent rules handle the products and the squared denominator. Coulomb's proportional reasoning gives the factor of 4 in (b) without redoing the arithmetic. Significant-figure rules set the reported digits (two for the force, three for the frequency). The wave relation $\nu=c/\lambda$ is a rearrangement for one unknown. The vector symmetry argument in (d) removes the need for any component arithmetic. The laser light in (c) is a distractor for (a), (b), and (d). Spotting which given numbers a particular question does not need is part of the skill. Note the boundary: Coulomb's law is exact for still point charges in vacuum, which is why this idealised model works.
