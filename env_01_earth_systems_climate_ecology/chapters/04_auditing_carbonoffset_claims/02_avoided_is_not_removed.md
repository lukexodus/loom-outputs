## Avoided Is Not Removed

### Advance Organizer

In the last unit you asked whether a payment changed anything at all. This unit asks a second question: **what kind of change did it make?**

The problem shows up in claims like "Your flight is carbon neutral because we protected a forest." To audit that sentence, you need to know which flows of CO₂ actually happen.

Two refreshers:

- **Additionality:** a project counts only for the difference between the world with the payment and the world without it (the *counterfactual baseline*).
- **Net zero and concentration:** net-zero CO₂ emissions does not freeze the CO₂ concentration, because natural sinks keep taking CO₂ up.

Three working terms:

- A **tonne (t)** is 1,000 kg.
- A **fossil emission** is CO₂ from burning coal, oil or gas. It moves carbon from rock into the fast cycle.
- A **carbon credit** is a certificate claiming a climate benefit of one tonne of CO₂. Using it to claim you cancelled your own emission is **offsetting**.

> [!question] Entry Prediction  
> Your flight emits 1 t of CO₂. You pay to protect a patch of forest that would otherwise have been cleared, releasing 1 t. Assume the payment is fully additional.
>
> Counting only these flows, compared with just before the flight, does the air end up with (a) the same amount of CO₂, (b) 1 t more, or (c) 1 t less?

> [!check]- Answer & Why  
> **(b) 1 t more.** The flight really put 1 t into the air. The forest stayed where it was, so it put in nothing and, in this example, took out nothing. The payment stopped a *second* tonne from arriving. It did not touch the first.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: taps and a drain

Picture the air as a bathtub and CO₂ as the water. Your flight is a running tap. Forest clearing is a second tap that someone was about to open. Paying to protect the forest keeps that second tap shut. The water from your flight's tap is still in the tub. Only a drain takes water out.

<!-- tapestry-visual:start id=ch04.it02.v1 -->
![Bathtub with a running fossil tap, a closed clearing tap, and a drain leading to a storage tank representing carbon removal.](Attachments/ch04_it02_v1.webp)
*A tap you keep shut adds no water, but it also drains none.*
<!-- tapestry-visual:end id=ch04.it02.v1 -->

The analogy breaks in two places. The real air already has natural drains (land and ocean sinks) that this picture leaves out. A removal also does not fish out *your* molecules; it takes out an equal mass of CO₂.

#### Representational: the balance sheet

Now write each flow as a row. Positive means into the air, and negative means out of it. Assume a mature forest whose carbon stock is steady, and a removal method that emits no CO₂ while operating.

| Flow (t CO₂) | A: buy nothing | B: protect forest | C: buy removal | D: protect and remove |
| --- | --- | --- | --- | --- |
| Your flight | +1 | +1 | +1 | +1 |
| Forest clearing | +1 | 0 | +1 | 0 |
| Removal (air → store) | 0 | 0 | −1 | −1 |
| **Actual change in air** | **+2** | **+1** | **+1** | **0** |
| Difference from A | 0 | −1 | −1 | −2 |

Look at B and C. Each leaves the air with 1 t less than world A, so **a real avoided tonne is worth something**.

They differ in *which row changed*. C puts a −1 beside your +1. B only turns someone else's +1 into 0. Your flight row has nothing to cancel it.

#### Abstract: the invariant rule

- **Emission avoidance** is an action that stops CO₂ from entering the air when it otherwise would have. It makes an inflow smaller than its baseline.
- **Carbon removal** is a deliberate action that takes CO₂ already in the air and puts it into a store. It creates an outflow.

For a stated set of activities over a stated period, let $E$ be actual emissions and $R$ actual removals:

$$
\text{net CO}_2 = E - R
$$

**What a net-zero claim requires:** $E - R = 0$. Every tonne still emitted must be matched by a tonne removed. Avoidance never adds anything to $R$. So if $R = 0$, the only route to net zero is $E = 0$.

This matches the standard scientific wording, in which net zero is a balance of human-caused CO₂ emissions and removals over a specified period. [jws](https://jws.com.au/insights/articles/2021-articles/the-language-of-zero-cop26-glossary)

To classify a credit, ask two questions in order:

```mermaid
flowchart TD
    Q1{"Does the payment change anything compared with the baseline?"}
    Q1 -- "No" --> N["Not additional: counts for 0 t"]
    Q1 -- "Yes" --> Q2{"Does CO2 leave the air and enter a store?"}
    Q2 -- "Yes" --> R["Carbon removal: an outflow that can balance an emission"]
    Q2 -- "No" --> A["Emission avoidance: an inflow that is smaller than it would have been"]
```

### First-Principles Mechanism & Misconceptions

#### Why the subtraction fails

The air responds only to flows that happen. An avoided tonne is **not a flow**. It is the gap between a flow in an imagined world and the flow in the real one.

The balance sheet already records the benefit: the clearing row reads 0 instead of +1. If you then subtract that tonne from your flight as well, you use the same benefit a second time. The claimed total is 0 t, while the air gained 1 t. The sheet fails its closure check.

#### Misconception: "Protecting the forest pulls my flight's CO₂ back out"

> [!question] Predict  
> Because of your payment, how many tonnes of CO₂ move from the air into the protected forest to cancel the flight?

> [!check]- Answer & Why  
> **Refute:** none. The payment prevents cutting. Carbon already in the trees stays in the trees, and no extra carbon is moved there from the air.
>
> **Repair:** say "My flight added 1 t. My payment prevented a different 1 t." Both statements can be true, and they do not add up to "my flight added nothing."

#### Boundary conditions

- **A standing forest may still absorb CO₂.** That natural uptake is part of the land sink already in the global budget. The usual definition of removal leaves out natural uptake that people did not directly cause. [www5.open.ac.uk](https://www5.open.ac.uk/sustainability/sites/www.open.ac.uk.sustainability/files/files/Sustainability%20Glossary.pdf)
- **"Flight plus payment" can match "no flight, no payment."** Both leave the air at +1 t here. That shows the combination is no worse than one baseline. It does not show that emissions and removals balance.
- **Avoidance still matters.** Fewer cumulative tonnes mean less warming than otherwise. Reaching net zero needs most emissions to stop, with removals covering what remains.
- **A removal label is not a pass.** A removal that would have happened anyway is not additional.

One widely used set of guidelines, the Oxford Offsetting Principles, advises organisations using credits to raise the share from removals, reaching 100% by the global net-zero date. [intelligent-earth.ox.ac.uk](https://intelligent-earth.ox.ac.uk/node/4538601)

### Contrasting Cases

Assume each action is additional unless the row says otherwise.

| Case | Does CO₂ leave the air? | Classification |
| --- | --- | --- |
| Paying a landowner not to clear forest | No | Avoidance |
| A wind farm that replaces coal power | No | Avoidance |
| Catching CO₂ in a coal plant's chimney and storing it underground | No, it never reached the air | **Avoidance**, although it looks like removal |
| Machines that extract CO₂ from open air and store it underground | Yes | Removal |
| New trees on land that would have stayed bare, which have taken up CO₂ | Yes | Removal |
| **Non-example:** protecting a forest nobody planned to clear | No | Neither: counts for 0 t |

The word "capture" or "forest" does not decide the class. The direction of the flow does.

#### Worked example

A delivery company emits 500 t of fossil CO₂ a year. It buys 300 t of avoidance credits and 200 t of removal credits, then claims net zero. Assume all credits are additional.

1. **List actual emissions:** $E = 500$ t. Why: these tonnes really entered the air.
2. **List actual removals:** $R = 200$ t. Why: only these move CO₂ out of the air.
3. **Set avoidance aside:** 300 t is reported separately as "helped prevent elsewhere." Why: it is not an outflow.
4. **Compute:** $500 - 200 = 300$ t per year. The net-zero claim fails.
5. **Carry it forward:** over 5 unchanged years, $300 \times 5 = 1{,}500$ t of net emissions build up. Why: a continuing emission adds to the cumulative total every year.

#### Faded example

An airline emitted 80,000 t last year. This year it cut its own fuel burn so that it emitted 60,000 t. It also bought 45,000 t of avoidance credits and 15,000 t of removal credits, and claims net zero.

> [!question] Step 1  
> What are $E$ and $R$ for this year? Where does the airline's own 20,000 t cut show up?

> [!check]- Answer & Why  
> $E = 60{,}000$ t and $R = 15{,}000$ t. The cut already appears as a smaller $E$. Subtracting 20,000 again would use it twice.

> [!question] Step 2  
> Find the net emissions, and the extra removals needed for net zero if $E$ stays the same.

> [!check]- Answer & Why  
> Net $= 60{,}000 - 15{,}000 = 45{,}000$ t, so it needs **45,000 t more removal**. The 45,000 t of avoidance happens to equal the gap, so $60{,}000 - 45{,}000 - 15{,}000$ looks like zero. That subtraction treats avoidance as an outflow.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In two sentences, explain why avoidance credits alone cannot bring a continuing fossil emission to net zero.

> [!check]- Answer & Why  
> A continuing fossil emission is a positive flow into the air, and only an outflow can balance it. Avoidance keeps some other inflow from happening but creates no outflow, so your emission remains unmatched.

> [!question] 2. Discrimination  
> Classify each additional action: (a) closing a coal plant early and replacing it with solar power; (b) spreading crushed rock that reacts with CO₂ from the air and locks it into minerals; (c) catching CO₂ from a gas power station's chimney.

> [!check]- Answer & Why  
> (a) **Avoidance:** less CO₂ enters the air. (b) **Removal:** CO₂ already in the air moves into a store. (c) **Avoidance:** the CO₂ is intercepted before it reaches the air.

> [!question] 3. Novel transfer  
> A city projects that its emissions will fall from 10 Mt to 2 Mt of CO₂ a year (Mt = million tonnes). It plans to buy 2 Mt of avoidance credits yearly and call itself net zero. Audit the claim over 10 years at the 2 Mt level.

> [!check]- Answer & Why  
> The cut of 8 Mt a year is a large, real reduction in $E$. But $R = 0$, so net emissions are still 2 Mt a year, or **20 Mt over 10 years**. The city needs 2 Mt of removal a year, zero emissions, or a mix that makes $E - R = 0$.

> [!question] 4. Spiral link  
> A world emits 40 Gt of CO₂ a year (Gt = billion tonnes) with no removals. A programme holds it at 40 Gt when it would otherwise have risen to 50 Gt. Is this net zero? What would the CO₂ concentration do if net zero were reached and held?

> [!check]- Answer & Why  
> **No.** The programme avoids 10 Gt a year, but net emissions are still 40 Gt, so cumulative emissions and warming keep rising. Under sustained net zero, the concentration would **gradually fall** as natural sinks keep absorbing CO₂, while temperature would stay roughly steady. Net zero is neither "less than the baseline" nor "a frozen concentration."

### Retention Anchors

**Primitives**

- **Avoidance:** an inflow made smaller than its baseline.
- **Removal:** a deliberate outflow from the air into a store.
- **Net zero:** actual emissions minus actual removals equals zero.

**Causal edges**

- Fossil burning → CO₂ enters the air → only an outflow can balance it.
- Additional avoidance → less CO₂ than the baseline → less warming than otherwise.
- Avoidance with no removal → a continuing emission stays unmatched → cumulative total keeps rising.

**Refuted**

- "Protecting a forest pulls my flight's CO₂ back out." It prevents a different tonne from arriving.

**Audit reflex:** find the outflow. If there is none, the credit is not removing anything.
