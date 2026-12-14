## Proton Transfer and Conjugate Pairs

### Advance Organizer

You can already tell **that** a reversible reaction settles into dynamic equilibrium. This unit looks at **what moves** in one very large family of reactions, the acid–base reactions.

The problem it solves: given an unfamiliar equation, you should be able to say who gave something away, who received it, and which particles are partners.

| Where you have been | This unit | Where this leads |
| --- | --- | --- |
| Particles, bonds, equilibrium | One small particle moves from one species to another | Water's equilibrium and the pH scale |

**Refreshers**

- **Particles, bonds, and phases (ch00.it01):** bonds hold atoms together *within* a particle, while weaker attractions act *between* particles.
- **Dynamic equilibrium (ch06.it01):** in a closed system, the forward and reverse reactions keep running at equal rates, so concentrations stay constant.

#### Prerequisites

We need these three ideas first, because the whole unit is about moving a charged particle from one bond to another.

| Term | Plain meaning | Example |
| --- | --- | --- |
| **Covalent bond** | Two atoms sharing a pair of electrons | The line in H–Cl |
| **Lone pair** | A pair of outer electrons on an atom that is *not* being used in a bond | Nitrogen in NH₃ has one |
| **Proton, H⁺** | A common hydrogen atom is 1 proton and 1 electron. Remove the electron and a proton is left. | H⁺ |

> [!question] Readiness check  
> A particle has the formula NH₃ and charge 0. It gains one H⁺. What are its new formula and charge?

> [!check]- Answer & Why  
> **NH₄⁺.** H⁺ brings one hydrogen nucleus, so the H count rises from 3 to 4. It also brings a charge of +1 and no electrons, so the charge goes from 0 to +1. Every step below uses this two-part bookkeeping: **H count and charge change together**.

> [!question] Entry Prediction  
> Hydrogen chloride gas, HCl, and ammonia gas, NH₃, are both colorless. When they meet, a white smoke of solid ammonium chloride, NH₄Cl, appears. There is no water, and NH₃ contains no OH.
>
> Commit to answers: (1) What moved, and from which molecule to which? (2) Would you call NH₃ a base?

> [!check]- Answer & Why  
> (1) An **H⁺ moved from HCl to NH₃**, leaving Cl⁻ and making NH₄⁺. The white solid is these two ions packed together.
>
> (2) **Yes.** In the model you are about to build, a base is whatever *accepts* the H⁺. NH₃ does that, with or without OH.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete event

Zoom in on one molecule of each gas. The two dots are nitrogen's lone pair.

```plaintext
H₃N:   +   H–Cl     ⇌     H₃N–H⁺     +     Cl⁻
 │           │              │               │
has a     will give      gained H⁺     kept both bond
lone pair   up H⁺                        electrons
```

1. The lone pair on N forms a new bond to the H.
2. The old H–Cl bond breaks.
3. Cl keeps **both** electrons from that old bond.

So only the hydrogen **nucleus** travels. That is why this is called **proton transfer**.

This gives the model its two definitions (it is called the **Brønsted–Lowry** model):

- An **acid** is a proton **donor**.
- A **base** is a proton **acceptor**.

#### Step 2: The ledger and the picture

Now try hydrogen fluoride, HF, in water:

$$
\text{HF} + \text{H}_2\text{O} \rightleftharpoons \text{F}^- + \text{H}_3\text{O}^+
$$

| Species | H count | Charge | What happened | Role |
| --- | --- | --- | --- | --- |
| HF → F⁻ | 1 → 0 | 0 → −1 | Lost H⁺ | Acid (donor) |
| H₂O → H₃O⁺ | 2 → 3 | 0 → +1 | Gained H⁺ | Base (acceptor) |

H₃O⁺ is called the **hydronium ion**.

**Diagram: who becomes what**

```mermaid
flowchart LR
    A["HF<br/>acid"] -->|"loses H⁺"| B["F⁻<br/>conjugate base of HF"]
    C["H₂O<br/>base"] -->|"gains H⁺"| D["H₃O⁺<br/>conjugate acid of H₂O"]
    A -. "H⁺ moves" .-> C
```

#### Step 3: Read it backward

The system is at dynamic equilibrium, so the reverse reaction is also happening. Read right to left: H₃O⁺ **gives** an H⁺, and F⁻ **takes** it. The reverse reaction is a proton transfer too, with its own acid and base.

That means the four species fall into two partnerships:

- HF and F⁻
- H₃O⁺ and H₂O

A **conjugate acid–base pair** is two species that differ by **exactly one H⁺**. "Conjugate" here means "linked as partners."

- The member **with** the extra H⁺ is the conjugate acid.
- The member **without** it is the conjugate base.

#### Step 4: The abstract rule

For an acid written HA and a base written B:

$$
\underset{\text{acid 1}}{\text{HA}} + \underset{\text{base 2}}{\text{B}} \rightleftharpoons \underset{\text{base 1}}{\text{A}^-} + \underset{\text{acid 2}}{\text{BH}^+}
$$

The charges shown assume HA and B start neutral. The rule that always holds is:

- **Donor:** one fewer H, charge goes **down** by 1.
- **Acceptor:** one more H, charge goes **up** by 1.

#### Worked Example: ammonia in water

$$
\text{NH}_3 + \text{H}_2\text{O} \rightleftharpoons \text{NH}_4^+ + \text{OH}^-
$$

| Step | Action | Why |
| --- | --- | --- |
| 1 | Compare NH₃ with NH₄⁺: it gained one H and +1 charge | Following one species across the arrow shows what it did |
| 2 | Label NH₃ the **base** | It accepted H⁺ |
| 3 | Compare H₂O with OH⁻: it lost one H and +1 charge | The H⁺ that NH₃ gained must come from somewhere |
| 4 | Label H₂O the **acid** | It donated H⁺ |
| 5 | Pairs: NH₄⁺/NH₃ and H₂O/OH⁻ | Each pair differs by exactly one H⁺ |

#### Faded Example

> [!question] Your turn: steps 2 to 4 are blank
>
> $$
> \text{HNO}_2 + \text{CO}_3^{2-} \rightleftharpoons \text{NO}_2^- + \text{HCO}_3^-
> $$
>
> 1. HNO₂ → NO₂⁻: lost one H, charge 0 → −1. So HNO₂ is the **acid**.
> 2. CO₃²⁻ → ______ : ______ . So CO₃²⁻ is the ______ .
> 3. Pair 1 (acid/base): ______ / ______
> 4. Pair 2 (acid/base): ______ / ______

> [!check]- Answer & Why  
> 2. CO₃²⁻ → **HCO₃⁻**: gained one H, charge −2 → −1. It is the **base**. The charge rose by 1 even though it stayed negative.  
> 3. **HNO₂ / NO₂⁻**  
> 4. **HCO₃⁻ / CO₃²⁻**
>
> Pairs always link one species on the left with one on the right. HNO₂ and CO₃²⁻ are reaction partners, **not** a conjugate pair.

#### Step 5: One species, two roles

Look at what water did in the two examples above.

| Partner | Water's action | Water becomes | Water's role |
| --- | --- | --- | --- |
| HF | Accepts H⁺ | H₃O⁺ | Base |
| NH₃ | Donates H⁺ | OH⁻ | Acid |

A species that can act as either acid or base is **amphoteric**. (The narrower word **amphiprotic** means specifically "can donate or accept a proton," which is the sense used here.)

To do both, a species needs:

- an H it can give away, **and**
- a lone pair that can take another H⁺.

Having both makes it a *candidate*. Whether it really does each depends on the partner.

> [!question] Checkpoint before moving on  
> Explain in your own words why "Is water an acid or a base?" has no answer until you know the reaction.

> [!check]- Answer & Why  
> "Acid" and "base" name **what a species does in a particular transfer**. Water accepts H⁺ from HF but donates H⁺ to NH₃. The partner decides which way the proton goes.

### First-Principles Mechanism & Misconceptions

#### Why the proton moves this way

A proton has no electrons of its own, so to be attached to anything it needs someone else's electron pair. The acceptor supplies a lone pair. The donor keeps the pair from the broken bond.

This one fact explains both halves of the bookkeeping: the positive charge leaves the donor and arrives at the acceptor.

#### Misconception 1: "A base must contain OH⁻"

> [!question] Predict  
> The carbonate ion, CO₃²⁻, contains no H at all. Can it be a base?

> [!check]- Answer & Why  
> **Refute:** Yes, it can. In CO₃²⁻ + H₂O ⇌ HCO₃⁻ + OH⁻, carbonate accepts H⁺.
>
> **Repair:** The test for a base is "**Can it accept H⁺?**", which requires an available lone pair. OH⁻ is one base among many. Here OH⁻ appears as a **product**, left behind after water gave up a proton.

#### Misconception 2: "Bare H⁺ ions drift freely in water"

> [!question] Predict  
> An acid releases H⁺ into water. Picture that H⁺ one instant later. Is it floating by itself?

> [!check]- Answer & Why  
> **Refute:** No. A bare proton is tens of thousands of times smaller across than an atom, with a full +1 charge packed into that tiny space. It attaches at once to a lone pair on a neighboring water molecule.
>
> **Repair:** Write **H₃O⁺**. Even that is a simplification: H₃O⁺ is surrounded by other water molecules, and the extra proton is passed from one to another. When you see "H⁺(aq)" in a book, read it as shorthand for this.

#### Where the model applies and where it breaks

| Situation | What to do |
| --- | --- |
| An H⁺ moves from one species to another, in any phase | Use this model |
| No proton moves, such as BF₃ + NH₃ → F₃B–NH₃ | This model cannot label it. A broader model (the **Lewis** model) is needed and is outside this unit. |
| A formula contains several H atoms | Do not assume all can leave. In CH₃COOH, the H on oxygen transfers in water; the three on carbon ordinarily do not. |
| You want to know *how far* the transfer goes | Donor and acceptor labels alone do not tell you |

#### How far versus how fast

These are separate questions, and you have met both.

|  | Thermodynamic control | Kinetic control |
| --- | --- | --- |
| What decides the mixture you see | Which state has the lowest G | Which route has the lowest barrier |
| Typical condition | Reaction is reversible and has time to equilibrate | Reverse or competing steps are too slow to equilibrate |
| Example | HF exchanging protons with water | Diamond persisting instead of turning into graphite |

Proton transfers to and from oxygen and nitrogen in water are typically very fast, so these mixtures usually reach equilibrium quickly. Speed still says nothing about *where* that equilibrium lies. A fast reaction can end with mostly reactants.

### Contrasting Cases

#### Same species, opposite roles, and one non-example

| Case | Reaction | What moves | Verdict |
| --- | --- | --- | --- |
| A | HCO₃⁻ + OH⁻ ⇌ CO₃²⁻ + H₂O | H⁺ from HCO₃⁻ to OH⁻ | HCO₃⁻ is the **acid** |
| B | HCO₃⁻ + H₃O⁺ ⇌ H₂CO₃ + H₂O | H⁺ from H₃O⁺ to HCO₃⁻ | HCO₃⁻ is the **base** |
| C | HCl(g) + NH₃(g) ⇌ NH₄Cl(s) | H⁺ from HCl to NH₃ | Proton transfer **without water** |
| Non-example | BF₃ + NH₃ → F₃B–NH₃ | A new bond forms; **no H⁺ changes owner** | Not a proton transfer |

A and B together show that HCO₃⁻ is amphoteric. The non-example still has H atoms present, but every H stays on nitrogen.

#### Pair or not a pair?

| Two species | Difference | Conjugate pair? |
| --- | --- | --- |
| H₂O and OH⁻ | One H⁺ | Yes |
| H₃O⁺ and H₂O | One H⁺ | Yes |
| H₃O⁺ and OH⁻ | Two H⁺ | **No** |
| NH₃ and BF₃ | Different atoms entirely | **No** |

### Exit Check (Unassisted Production)

Write each answer before opening its key.

> [!question] 1. Mechanism recall  
> Without looking back: in a proton transfer, what does the acceptor contribute, what happens to the donor's bonding electrons, and how does each charge change?

> [!check]- Answer & Why  
> The acceptor contributes a **lone pair** to form the new bond. The donor **keeps both electrons** of the broken bond. The donor's charge falls by 1 and the acceptor's rises by 1, because only a positive nucleus moved and total charge is conserved.

> [!question] 2. Discrimination  
> Which of these are conjugate pairs? Justify each.  
> (a) H₂SO₄ / HSO₄⁻ (b) HSO₄⁻ / SO₄²⁻ (c) H₂SO₄ / SO₄²⁻ (d) NH₄⁺ / NH₂⁻

> [!check]- Answer & Why  
> **(a) and (b) are pairs**: each differs by exactly one H⁺. **(c) and (d) are not**: each differs by two H⁺, which takes two separate transfers. HSO₄⁻ is the conjugate base in (a) and the conjugate acid in (b).

> [!question] 3. Novel transfer  
> In liquid ammonia, with no water present:
>
> $$
> \text{NH}_4^+ + \text{NH}_2^- \rightleftharpoons 2\,\text{NH}_3
> $$
>
> Label the acid and base, give both conjugate pairs, and say what this shows about NH₃.

> [!check]- Answer & Why  
> **NH₄⁺ is the acid** (becomes NH₃). **NH₂⁻ is the base** (becomes NH₃). Pairs: **NH₄⁺/NH₃** and **NH₃/NH₂⁻**.
>
> One of the two product NH₃ molecules is a conjugate base and the other a conjugate acid. NH₃ is **amphoteric**: it sits in the middle of the two pairs. Neither water nor OH⁻ is needed.

> [!question] 4. Spiral link: bonds (ch00.it01)  
> In HF + H₂O ⇌ F⁻ + H₃O⁺, which bond *within* a particle breaks and which forms? Is this the same kind of change as liquid water boiling?

> [!check]- Answer & Why  
> An **H–F bond breaks** and an **O–H bond forms**, so the particles' identities change. Boiling only overcomes attractions *between* water molecules; each molecule stays H₂O.

> [!question] 5. Spiral link: equilibrium (ch06.it01)  
> An HF solution has reached equilibrium and its concentrations are constant. A classmate says: "Proton transfer has stopped, and the double arrow means half the HF has reacted." Correct both claims.

> [!check]- Answer & Why  
> **Transfer has not stopped.** HF keeps donating to water, and H₃O⁺ keeps donating back to F⁻, at equal rates. Constant concentrations come from that balance.
>
> **⇌ does not mean half.** It says both directions occur. The equilibrium amounts depend on K, and equal *rates* do not require equal *concentrations*.

> [!question] 6. Spiral link: rate versus extent  
> A proton transfer is extremely fast. Can you conclude that it produces mostly products? Would a catalyst change the answer?

> [!check]- Answer & Why  
> **No.** Speed depends on the barrier, while the equilibrium composition depends on the Gibbs energy difference (through K). A catalyst lowers the barrier and speeds the approach in both directions, but leaves K unchanged.

**Ready to advance** when you can answer questions 1 to 3 unaided and explain each answer. If pair questions go wrong, return to the H count and charge ledger in Step 2.

### Retention Anchors

**Primitives**

- Acid = H⁺ donor. Base = H⁺ acceptor.
- Conjugate pair = two species differing by exactly one H⁺.
- Amphoteric (here, amphiprotic) = can donate or accept, depending on the partner.

**Causal edges**

- Lone pair on acceptor → new bond to H⁺.
- Donor keeps the bond electrons → donor charge −1, acceptor charge +1.
- Reverse reaction is also a transfer → every proton transfer has two conjugate pairs.
- Barrier sets how fast; K sets how far.

**Refuted misconceptions**

- ~~A base must contain OH⁻~~ → A base must be able to accept H⁺.
- ~~Bare H⁺ drifts in water~~ → It attaches to water; write H₃O⁺.
- ~~Equilibrium means transfer has stopped~~ → Both directions continue at equal rates.
