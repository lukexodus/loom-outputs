## The Greenhouse Ledger: An Atmosphere That Absorbs and Re-emits

### Advance Organizer

**Where you are.** Chapter 1 builds Earth's energy balance sheet. You have sunlight coming in, heat going out, and a planet that settles at the temperature where the two match.

**The problem.** Run that balance for a planet like Earth with no heat-catching air and the surface settles near **−18 °C**. Earth's measured average surface temperature is about **15 °C**. A line is missing from the ledger.

**Refreshers**

- **Albedo** is the fraction of sunlight reflected, and reflected light never heats, so absorbed = incoming × (1 − albedo).
- **Warmer things glow harder**, so a planet warms or cools until what it gives off matches what it absorbs.
- **Atoms don't vanish**: they can move and rearrange, but the count is conserved.

**Numbers for this unit.** All flows are global averages in W/m². Absorbed sunlight is rounded to **240**. The table tells you how hard an ideal surface glows at a given temperature.

| Surface temperature | Infrared given off (W/m²) |
| --- | --- |
| −59 °C | 120 |
| −18 °C | 240 |
| 0 °C | 316 |
| 15 °C | 391 |
| 30 °C | 479 (call it 480) |

> [!question] Entry Prediction  
> A surface absorbs 240 W/m² of sunlight. You add a thin layer of air above it. The layer lets all sunlight through, absorbs **all** the infrared from the surface, and gives off infrared equally upward and downward.
>
> Once everything settles, how much does the surface give off?  
> (a) 240 (b) 360 (c) 480 (d) It rises forever

> [!check]- Answer & Why  
> **(c) 480.** The layer must send 240 upward to balance the sunlight coming in. Its two sides glow equally, so it also sends 240 down. The surface then receives 240 + 240 = 480.
>
> - (a) ignores the downward 240.
> - (b) adds half of the original 240 once, but the warmer surface then gives off more, so the layer receives more and sends more down. 360 is only a stop on the way.
> - (d) fails because the layer still sends energy to space, and that amount grows until it matches the sunlight.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The ingredient, gases that catch infrared

Dry air is mostly nitrogen (N₂, about 78%) and oxygen (O₂, about 21%). These barely absorb infrared.

Some gases do, including water vapour (H₂O), carbon dioxide (CO₂) and methane (CH₄). We call them **infrared-absorbing gases** (often "greenhouse gases"). Their molecules can bend or stretch in ways that take up infrared energy. CO₂ is only about 0.04% of the air, but a small share can matter when the other 99% lets infrared pass.

What happens to the energy:

1. A CO₂ molecule absorbs some infrared and vibrates more.
2. It bumps into neighbouring molecules and shares that energy, warming the air.
3. The warmed air gives off infrared **in all directions**, partly up and partly down.

The molecule is not used up. It can absorb again and again. Energy passes through; the atoms stay.

The part that reaches the ground is **downward radiation**, also called **back radiation**. It is not a mirror-like reflection. The air absorbs the energy first and then gives off its own infrared because it has a temperature.

#### Step 2: The picture

Simplify all that air into **one layer** that is invisible to sunlight and absorbs all surface infrared.

(The diagram shows the settled state.)

```mermaid
flowchart TB
    SUN["Sunlight absorbed after albedo"]
    LAYER["Air layer: in 480, out 240 + 240"]
    SURF["Surface: in 240 + 240, out 480"]
    SPACE["Space"]
    SUN -->|"240 passes through the layer"| SURF
    SURF -->|"480 infrared up"| LAYER
    LAYER -->|"240 infrared down"| SURF
    LAYER -->|"240 infrared up"| SPACE
```

#### Step 3: Worked example

Treat the surface and the layer as two separate stocks of energy. Once temperatures stop changing, each stock is steady, so for each one **inflow = outflow**.

Let $U$ be what the surface sends up, and $B$ what the layer sends out from **each** side.

| Step | Ledger line | Why |
| --- | --- | --- |
| 1. Layer balance | $U = 2B$ | It takes in $U$ and gives off $B$ up and $B$ down. |
| 2. Surface balance | $240 + B = U$ | It has two incomes, sunlight and downward radiation. |
| 3. Substitute | $240 + B = 2B$ | Step 1 says $U$ and $2B$ are the same amount. |
| 4. Solve | $B = 240$ | Subtract $B$ from both sides. |
| 5. Surface output | $U = 480$ | $U = 2 \times 240$. |
| 6. Temperature | about 30 °C | Read 480 from the table. |

Now look at the whole planet. It takes in 240 of sunlight and sends 240 to space. The planet's bank statement still reads zero change, **yet the surface is 48 °C warmer** than the bare one.

#### Step 4: The abstract rule

For absorbed sunlight $S$ and one fully absorbing layer:

$$
B = S \qquad U = 2S
$$

**Invariant:** in a settled state, every part balances its own ledger. The surface must send out its sunlight **plus** whatever the air sends back.

> [!question] Faded Example  
> Average incoming sunlight is 400 W/m², albedo is 0.25, and there is one fully absorbing layer. Fill in: absorbed sunlight $S$ = ___, layer's output per side $B$ = ___, surface output $U$ = ___.

> [!check]- Answer & Why  
> $S = 400 \times (1 - 0.25) = 300$. Albedo acts first, because reflected light never enters either ledger as heat.
>
> $B = 300$, because the layer's upward side is the only route to space and must match what was absorbed.
>
> $U = 300 + 300 = 600$, the surface's two incomes. Check the layer: it takes in 600 and gives off 300 + 300.

### First-Principles Mechanism & Misconceptions

#### How does the surface get there?

Start with the surface at 240 and switch the layer on. To see the approach, use rounds: the surface sends up everything it just received, and the layer sends half back down.

```python
sun = 240
down = 0
for step in range(6):
    up = sun + down      # surface sends out what it received
    down = up / 2        # layer sends half down, half to space
    print(up, down, sun - down)
```

| Round | Surface up | Layer to space (= down) | Imbalance: sun in − out to space |
| --- | --- | --- | --- |
| 1 | 240 | 120 | 120 |
| 2 | 360 | 180 | 60 |
| 3 | 420 | 210 | 30 |
| 4 | 450 | 225 | 15 |
| 5 | 465 | 232.5 | 7.5 |
| 6 | 472.5 | 236.25 | 3.75 |

**The causal story.** At first the planet sends out less than it takes in. The difference is stored, so temperatures rise. Warmer things glow harder, so output to space rises too. The gap shrinks until it is gone. This is the self-restoring response you already know, settling at a new equilibrium temperature.

The **greenhouse effect** is this result: air that lets sunlight in, absorbs surface infrared and sends some back down leaves the surface warmer than it would otherwise be.

The rounds are a bookkeeping device. They do not tell you how many hours or years the change takes.

#### Does a colder layer warm a warmer surface?

In the settled state the layer gives off 240 per side, so it is colder than the surface. The surface sends 480 up and gets only 240 back, so the **net** flow is still from warm to cold. The downward 240 means the surface loses less on balance than a bare surface giving off the same amount would. No energy is created: all of it entered as sunlight.

#### Where the model stops

- Real air absorbs some sunlight.
- Some surface infrared passes straight to space.
- The surface also loses heat by evaporation and rising warm air.

So the model's 30 °C is not a prediction of Earth's 15 °C. It shows the mechanism. The name "greenhouse" is also loose: a glass greenhouse stays warm largely by stopping warm air from drifting away.

#### Misconception 1: "Greenhouse gases trap heat so that none escapes"

> [!question] Predict  
> If truly no energy could leave the planet while 240 W/m² of sunlight kept arriving, what would happen to the stock of energy?

> [!check]- Answer & Why  
> It would grow without limit, because change in stock = inflows − outflows, and the outflow would be zero. The planet would never settle.
>
> **Refute:** our layer absorbs *all* surface infrared, and 240 still leaves for space.
>
> **Repair:** greenhouse gases intercept infrared and pass it on, some downward and some onward. In the settled state the planet releases as much as it absorbs.

#### Misconception 2: "The ozone hole is the main cause of global warming"

> [!question] Predict  
> Ozone high in the atmosphere absorbs ultraviolet (UV), a higher-energy part of sunlight. If it thins, is that the same process as adding CO₂?

> [!check]- Answer & Why  
> **No.** The ozone hole is a seasonal thinning of high-altitude ozone over Antarctica. Its main danger is that more UV reaches the ground. Its effect on global temperature is small, and ozone loss on its own acts slightly toward cooling.
>
> **Repair:** the main human-caused warming comes from added infrared-absorbing gases, chiefly CO₂ and then methane.
>
> **Why they get confused:** CFCs (chemicals once common in fridges and spray cans) destroy ozone *and* absorb infrared. One chemical, two separate effects.

### Contrasting Cases

#### A layer that absorbs only part of the infrared

Let $f$ be the fraction of surface infrared the layer absorbs. The rest, $(1-f)U$, goes straight to space.

- Layer balance: $fU = 2B$, so $B = fU/2$.
- Surface balance: $S + B = U$.
- Substitute: $S + fU/2 = U$, so:

$$
U = \frac{S}{1 - f/2}
$$

#### Side by side, with $S = 240$

| Case | What the layer does | Surface output | Surface temperature | Verdict |
| --- | --- | --- | --- | --- |
| A: full absorber | Passes sunlight, absorbs all infrared | 480 | about 30 °C | Strong greenhouse effect |
| B: half absorber | Passes sunlight, absorbs $f = 0.5$ | 320 | about 1 °C | Weaker greenhouse effect |
| C: **non-example** | **Absorbs** all sunlight, passes infrared | 120 | about −59 °C | No greenhouse effect |

**Why C flips.** The layer catches the 240 of sunlight and splits it, 120 to space and 120 down. The surface receives only 120, and its infrared passes straight out.

**What separates A and B from C** is selectivity: sunlight gets through, infrared gets caught. "The air absorbs energy" is not enough to say the surface will warm.

> [!question] Faded Example  
> A layer passes all sunlight and absorbs $f = 0.8$ of surface infrared, with $S = 240$. Find $U$, $B$, and the infrared escaping directly to space.

> [!check]- Answer & Why  
> $U = 240 / (1 - 0.4) = 400$. Then $B = 0.8 \times 400 / 2 = 160$, and direct escape is $0.2 \times 400 = 80$.
>
> To space: 80 + 160 = 240, matching the sunlight. The surface is a little above 15 °C. Choosing $f$ to land near Earth's temperature is tuning a simple model, not measuring the real atmosphere.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without equations, explain in three sentences or fewer why the surface under an infrared-absorbing layer ends up warmer, even though the planet sends the same amount to space.

> [!check]- Answer & Why  
> The layer absorbs infrared from the surface and gives some back downward. The surface now has two incomes, sunlight and downward radiation, so it must warm until it gives off their total. While it is warming, the planet stores energy, until output to space again matches absorbed sunlight.
>
> A complete answer needs the second income. "Heat gets trapped" alone does not explain the settled balance.

> [!question] 2. Discrimination  
> Two changes are proposed for a model planet. **X:** add a high haze that reflects some sunlight and has no effect on infrared. **Y:** add a gas that passes sunlight and absorbs infrared. Which creates or strengthens a greenhouse effect, and which way does each move surface temperature?

> [!check]- Answer & Why  
> **Only Y** strengthens the greenhouse effect: it adds downward radiation, so the surface warms. **X** raises albedo, which lowers absorbed sunlight, so the surface cools. Reflection removes an inflow before it can heat anything; absorption and re-emission of infrared adds an inflow at the surface.

> [!question] 3. Novel transfer  
> Stack **two** layers, each passing all sunlight and absorbing all infrared that reaches it from below or above. Each gives off equally up and down, and infrared reaches only the neighbouring level or space. With $S = 240$, find the output of the top layer (per side), the lower layer (per side), and the surface. *Hint: start with the only layer that can send energy to space.*

> [!check]- Answer & Why  
> **Top = 240, lower = 480, surface = 720.**
>
> - Only the top layer reaches space, so it sends 240 up and therefore 240 down.
> - Top ledger: it receives from the lower layer what it gives off, $2 \times 240 = 480$, so the lower layer sends 480 per side.
> - Lower ledger: income is $U + 240$, outgo is $2 \times 480 = 960$, so $U = 720$.
> - Surface check: $240 + 480 = 720$.
>
> More absorbing layers mean a warmer surface, with the same 240 leaving for space.

> [!question] 4. Spiral link  
> At the instant the single full layer is switched on, the surface is still at −18 °C. Using the planet's bank statement and "warmer things glow harder", state the sign of the energy imbalance and explain why it does not last.

> [!check]- Answer & Why  
> The imbalance is **positive**: 240 comes in, but only 120 leaves for space, so the stock grows by 120 W/m² at that moment. Growing stock means warming, warming means stronger glow, and stronger glow raises output to space. The gap closes at 240 out, with the surface near 30 °C.

### Retention Anchors

**Primitives**

- **Infrared-absorbing gases:** pass most sunlight, absorb infrared (H₂O, CO₂, CH₄).
- **Downward (back) radiation:** infrared the air gives off toward the surface.
- **Greenhouse effect:** a warmer surface because sunlight gets in and some infrared comes back down.

**Causal edges**

- Surface infrared → absorbed by air → air gives off up **and** down.
- Downward radiation → second surface income → warmer surface.
- Output to space below absorbed sunlight → stored energy → warming → balance restored.

**Ledger moves**

- Settled state: inflow = outflow for **each** part.
- One full layer: surface gives off $2S$.

**Refuted**

- "No heat escapes." In the settled state, out to space equals sunlight absorbed.
- "The ozone hole causes global warming." It is a UV problem; warming is driven mainly by added infrared-absorbing gases.
- "Back radiation is reflection or free energy." It is re-emitted energy that first arrived as sunlight.

**Next:** Audit a Broken Energy Budget, where you find the faulty line in someone else's ledger.
