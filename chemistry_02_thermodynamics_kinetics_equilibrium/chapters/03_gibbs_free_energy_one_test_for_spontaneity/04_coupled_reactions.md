## Coupled Reactions

### Advance Organizer

**Where this fits.** In this chapter you learned one test for spontaneity: a change can go forward if $\Delta G < 0$, where $\Delta G = \Delta H - T\Delta S$. In the last unit you computed $\Delta G^\circ$ from tables and saw that it is the *standard* version of the test, not the one that applies at every actual mixture.

**The problem.** Many reactions you *need* have $\Delta G > 0$: building molecules in your body, pulling metal out of rock. By the test, they will not go on their own. Yet living cells and furnaces make them happen constantly. This unit shows how, and the answer is not "add energy from somewhere nearby." It is a precise bookkeeping rule plus a physical condition.

**New ideas (two):**

1. **Additivity of $\Delta G$**: the $\Delta G$ values of reactions can be added when the reactions are added.
2. **Coupling through a shared intermediate**: a species made by one reaction and used by the other, physically passing the "push" along.

**Pre-trained terms** (used below):

- **ATP** (adenosine triphosphate) is a molecule carrying a chain of three phosphate groups. **ADP** has two.
- **Pi** is a free phosphate ion floating in water.
- A **phosphoryl group** is one phosphate unit that can be handed from one molecule to another.
- An **enzyme** is a protein that provides a pathway for one specific reaction. It makes the reaction *happen* but does not change its $\Delta G$.

---

> [!question] Entry Prediction  
> Making glucose-6-phosphate (glucose with a phosphate attached) from glucose and Pi has $\Delta G \approx +13.8$ kJ/mol, so by itself it will not go. Splitting ATP into ADP and Pi has $\Delta G \approx -30.5$ kJ/mol, so it will. A cell puts both in the same container with the right enzyme.  
> **Predict:** (a) Does the glucose reaction now go? (b) If yes, what is the overall $\Delta G$? (c) Would it go just as well if the ATP were in a *different* beaker next door?
>
> > [!check]- Answer & Why  
> > (a) Yes. (b) About $+13.8 + (-30.5) = -16.7$ kJ/mol, which is negative. (c) No. The favorable reaction has to hand something to the unfavorable one, and a separate beaker cannot hand over anything. The details follow below.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete (a pulley)

Picture a heavy 10 kg weight on a high shelf and a 4 kg weight on the floor. The 4 kg weight will not rise by itself, because lifting it *costs* energy. Now tie both to one rope over a pulley and let the 10 kg weight fall.

- The falling weight loses more energy than the other weight gains, so the pair can move.
- The 4 kg weight rises *only because the rope connects them*.
- If you drop the 10 kg weight beside the pulley with no rope, nothing is lifted.

Two things made it work:

- **The totals add up:** energy lost by one + energy gained by the other is still a net loss.
- **There is a physical link:** the rope.

Coupled reactions follow the same two rules. The "rope" is a **shared intermediate**: a species that one reaction produces and the other consumes.

#### Step 2: Representational (a table and a diagram)

| Reaction | Role | $\Delta G$ (kJ/mol) |
| --- | --- | --- |
| glucose + Pi → glucose-6-phosphate + H₂O | uphill, "needs a lift" | $+13.8$ |
| ATP + H₂O → ADP + Pi | downhill, "does the lifting" | $-30.5$ |
| **Sum:** glucose + ATP → glucose-6-phosphate + ADP | what actually happens | $-16.7$ |

*(These are standard values for a cell-like pH of 7, written $\Delta G^{\circ\prime}$. Treat them as given table values.)*

```mermaid
flowchart LR
    ATP["ATP<br/>(three phosphates)"] -->|"phosphoryl group passed along"| SHARED(("shared<br/>intermediate:<br/>phosphoryl group"))
    SHARED -->|"attaches to"| GLC["glucose"]
    ATP -.->|"leaves behind"| ADP["ADP"]
    GLC -->|"becomes"| G6P["glucose-6-phosphate"]
```

Read the diagram as the rope: the same phosphoryl group that leaves ATP lands on glucose. The two reactions are linked by that one handed-over piece.

---

### Intuition to Formalism, continued

#### Step 3: Abstract (the invariant rule)

> **Additivity of $\Delta G$.** If reaction 3 is the sum of reactions 1 and 2, then $\Delta G_3 = \Delta G_1 + \Delta G_2$.  
> Reversing a reaction flips the sign of $\Delta G$. Multiplying a reaction by $n$ multiplies $\Delta G$ by $n$.

**Why this is allowed.** $G = H - TS$ is built from $H$ and $S$, which are state functions (they depend only on the start and end states, not the path). So $G$ is a state function too. This is exactly the logic of Hess's law from Unit ch01.it05, applied to $\Delta G$ instead of $\Delta H$.

> **Coupling through a shared intermediate.** An uphill reaction is driven by a downhill reaction when (1) the **sum** has $\Delta G < 0$ **and** (2) a real **species is passed** from one to the other so they happen as one linked process.

#### Worked Example (fully narrated)

**Task:** Can one ATP drive an uphill step with $\Delta G = +22$ kJ/mol?

| Step | Action | Why |
| --- | --- | --- |
| 1 | Write both: $+22$ and $-30.5$ | Additivity needs both $\Delta G$ values for the same amount of reaction (1 mol each) |
| 2 | Add: $+22 + (-30.5) = -8.5$ kJ/mol | Sum of reactions means sum of $\Delta G$ |
| 3 | Test the sign: $-8.5 < 0$ | The direction test is $\Delta G < 0$ |
| 4 | Ask: is there a shared species? | A negative sum only says the *net* change is allowed. Coupling needs a real link, such as a phosphoryl group passed from ATP to the other molecule |

**Conclusion:** allowed on paper, and it will actually be driven *if* an enzyme provides the phosphoryl-passing pathway.

---

### First-Principles Mechanism & Misconceptions

#### Why the total matters

$\Delta G < 0$ means the system's $G = H - TS$ goes *down*. Equivalently (from earlier in this chapter), total entropy of system plus surroundings goes up. Each reaction by itself either helps or hurts that total. In a coupled pair, only the *combined* before-and-after states are compared. Ending at lower total $G$ than the start means the combined change is allowed. The uphill part is paid for inside the same accounting.

#### Why the link matters

The sum tells you the *net* change is allowed. It does not tell you *how* the atoms get there. Without a pathway that passes a species along, the favorable reaction proceeds on its own, wasting its $\Delta G$, and the uphill one just sits there.

#### Misconception 1: "Any nearby favorable reaction drives an unfavorable one"

> [!question] Predict  
> A candle burns (very negative $\Delta G$) right beside a beaker of water. Splitting water into H₂ and O₂ needs about $+474$ kJ. The candle's burning releases far more than that in total. Does the water start splitting?
>
> > [!check]- Answer & Why (Refute → Repair)  
> > **No.** The candle and the water share **no species**; nothing is passed between them. The candle's $\Delta G$ cannot be "spent" on the water. The only thing crossing the gap is heat, which is not the same as coupling.  
> > **Repair:** being near, or even having a big negative total on paper, is not enough. A favorable reaction drives an unfavorable one only through a shared intermediate that links them into one process.

#### Misconception 2: "ATP releases energy because breaking its phosphate bond releases energy"

> [!question] Predict  
> Recall from Unit ch01.it04: does *breaking* a bond absorb or release energy? Then decide whether the statement above can be right.
>
> > [!check]- Answer & Why (Refute → Repair)  
> > Breaking a bond **absorbs** energy (spiral link: bond breaking costs, bond forming pays). So breaking the terminal phosphate bond cannot itself be the source of the release.  
> > **Repair:** the negative $\Delta G$ of ATP hydrolysis (reaction with water) comes from comparing the *whole* before and after: the products are collectively more stable and the mixture gains disorder. For novices: three crowded negative charges in ATP's chain repel each other and ease when the chain splits. [Inference at this level of detail; the net $\Delta G$ value itself is measured fact.] "High-energy bond" is a label for "reaction with a very negative $\Delta G$," not "bond that releases energy when snapped."

---

### Contrast: Kinetic Control vs. Thermodynamic Control

Two different questions govern what you actually see:

| Question | Answered by | Name |
| --- | --- | --- |
| *Which direction could this go, and which outcome is lowest in $G$?* | $\Delta G$ | **thermodynamic control** (outcome set by stability) |
| *Which change actually happens fast enough to notice?* | the speed of the available pathway | **kinetic control** (outcome set by speed) |

($\Delta G$ is a direction test, not a speedometer. How speed works is the subject of the next chapter, so here we only use the idea that some reactions have no fast pathway.)

**Concrete cases where the two disagree:**

- **Diamond → graphite:** $\Delta G^\circ \approx -2.9$ kJ/mol, so diamond is "unstable" by the test, yet it lasts for ages.
- **ATP in plain water:** its hydrolysis is strongly favorable, yet ATP survives hours to days without an enzyme.
- **Sugar in air:** burning is hugely favorable, yet a sugar bowl does not ignite.

Enzymes and sparks supply or speed up *pathways*. They do not change $\Delta G$.

#### Misconception 3 (equilibrium): "$\Delta G < 0$ means the reaction runs until all reactants are gone"

> [!question] Predict  
> You start with $\Delta G^\circ < 0$ for A → B. Recall that actual $\Delta G$ depends on the actual mixture. As B builds up, should actual $\Delta G$ stay the same, get more negative, or move toward zero?
>
> > [!check]- Answer & Why (Refute → Repair)  
> > It moves **toward zero**. Standard conditions are a fixed reference mixture; the real mixture changes as the reaction proceeds. Net change stops when actual $\Delta G = 0$.  
> > **Repair:** $\Delta G < 0$ says "this direction is allowed now," not "to completion" and not "quickly." (We will quantify the stopping point in the equilibrium chapter.) In cells, a high ATP-to-ADP ratio keeps actual $\Delta G$ for ATP hydrolysis even more negative than $-30.5$ kJ/mol, so ATP stays a strong driver. [Approximate; varies by cell.]

---

### Contrasting Cases

| Case | Uphill piece | Downhill piece | Sum | Shared species? | Does coupling work? |
| --- | --- | --- | --- | --- | --- |
| **A. Glucose + ATP** (with enzyme) | $+13.8$ | $-30.5$ | $-16.7$ | Yes: phosphoryl group passed ATP → glucose | **Yes** |
| **B. Thermite:** Fe₂O₃ + 2Al → Al₂O₃ + 2Fe | Fe₂O₃ → 2Fe + 3/2 O₂: $+742.2$ | 2Al + 3/2 O₂ → Al₂O₃: $-1582.3$ | $-840.1$ | Yes: oxygen, passed from iron to aluminum in contact | **Yes** (once started; it needs a spark because a path must first get going, a speed matter) |
| **C. Candle by water** | $+474$ (water splitting) | very negative (burning) | negative **on paper only** | **No** | **No** (the non-example) |

**What varies:** biochemistry versus metallurgy; the shared piece is a phosphoryl group in A and oxygen in B. **What stays fixed:** a negative sum **plus** a real passed species. Case C has a big negative number but no link, so it fails. In Case B, the O₂ written in the equations is bookkeeping that cancels; in practice the oxygen moves directly between the metals.

> [!question] Faded Example 1 (finish the thermite check)  
> Using the table above: the two $\Delta G$ values are $+742.2$ and $-1582.3$ kJ. (i) Add them. (ii) Say what the sign tells you. (iii) Name the shared species.
>
> > [!check]- Answer & Why  
> > (i) $+742.2 + (-1582.3) = -840.1$ kJ. (ii) Negative, so the net change is allowed. (iii) Oxygen. The $\Delta G$ values are for the *same* 3/2 mol of oxygen, so the amounts match and the O₂ cancels when the equations are added.

> [!question] Faded Example 2 (scaling and reversing, fill in the missing step)  
> An uphill step needs $+50$ kJ/mol. One ATP gives $-30.5$. **Step 1:** Does one ATP suffice? **Step 2:** What if the cell uses *two* ATP per step? (Multiply $-30.5$ by the coefficient first.)
>
> > [!check]- Answer & Why  
> > Step 1: $+50 - 30.5 = +19.5 > 0$, so one ATP is not enough. Step 2: $2 \times (-30.5) = -61$; $+50 - 61 = -11 < 0$, so two ATP work. Coefficients scale $\Delta G$, just as they scaled $\Delta H$ in Hess's law.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> State the two conditions a favorable reaction must meet to drive an unfavorable one, and say which one the number alone cannot show.
>
> > [!check]- Answer & Why  
> > (1) The $\Delta G$ values must add to a negative total, and (2) a shared intermediate must physically link the two reactions. The number alone cannot show the second: a negative sum can exist on paper with no pathway, as with the candle and the water.

> [!question] 2. Discrimination  
> Which of these is a genuine coupling? (a) A hot plate heats a beaker in which an uphill reaction sits. (b) An enzyme moves a phosphoryl group from ATP to a sugar. (c) Two reactions in one flask have a negative $\Delta G$ sum but share no species and no enzyme links them.
>
> > [!check]- Answer & Why  
> > Only (b). (a) delivers heat, not a shared species. (c) has a negative sum on paper but no passing of a species, so no coupling.

> [!question] 3. Novel transfer  
> A cell must make a product with $\Delta G = +45$ kJ/mol. Using ATP hydrolysis at $-30.5$ kJ/mol: can one ATP drive it? Can two? Then say what the enzyme contributes.
>
> > [!check]- Answer & Why  
> > One: $+45 - 30.5 = +14.5 > 0$, not allowed. Two: $+45 - 61 = -16 < 0$, allowed. The enzyme does not change either $\Delta G$; it supplies the pathway that passes the group so the paper sum becomes a real process.

> [!question] 4. Spiral link  
> (a) Why is it valid to *add* $\Delta G$ values, and which earlier idea is this the same as? (b) Does breaking the terminal phosphate bond in ATP release energy?
>
> > [!check]- Answer & Why  
> > (a) $G$ is a state function, so only start and end matter, the same reasoning as Hess's law for $\Delta H$. (b) No. Breaking a bond absorbs energy (Unit ch01.it04). ATP's favorable $\Delta G$ comes from the net before-and-after comparison, including the new bonds formed.

---

### Retention Anchors

- **Primitive:** $\Delta G_{\text{total}} = \sum \Delta G_{\text{steps}}$ when equations are summed; reversal flips sign; coefficients scale it.
- **Causal edge:** $G$ is a state function, so $\Delta G$ adds, as $\Delta H$ did in Hess's law.
- **Causal edge:** a negative sum is *necessary*, not sufficient. The pair must be joined by a shared intermediate that is passed along (the rope).
- **Causal edge:** $\Delta G$ gives direction and stability, not speed. Thermodynamic control is set by stability; kinetic control is set by what happens fast.
- **Refuted:** "Any nearby favorable reaction drives an unfavorable one." It needs a shared species, not proximity.
- **Refuted:** "ATP releases energy by breaking its bond." Breaking absorbs energy; the net $\Delta G$ comes from the whole before-and-after change.
- **Refuted:** "$\Delta G < 0$ means fast or complete." It means allowed now; actual $\Delta G$ drifts toward 0 as the mixture changes.
