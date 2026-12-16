## Reading Kinetic Parameters: Vmax, Km, kcat, and Specificity

### Advance Organizer

**Goal.** Given a table or curve of reaction rate $v$ against substrate concentration $[S]$, you will be able to:

1. Read off $V_{max}$ and $K_m$.
2. Convert $V_{max}$ into $k_{cat}$, the speed of one enzyme.
3. Rank substrates with $k_{cat}/K_m$.
4. Predict how the curve changes when you double the enzyme, halve it, or switch to a poorer substrate.

**Refresher on what you already have.**

- From the previous unit, an enzyme runs a three-state cycle: free enzyme E binds substrate S to form the complex ES, and ES either falls apart again or makes product P and releases free E. In shorthand, E + S ⇌ ES → E + P.
- The rate law is $v = V_{max}[S]/(K_m + [S])$. It rises roughly linearly when $[S]$ is far below $K_m$, hits half of $V_{max}$ at $[S] = K_m$, and plateaus when nearly all enzyme is in ES.
- From ch00.it01, concentrations span many orders of magnitude, from M down to nM, so unit conversions need care.

**New vocabulary, introduced one piece at a time.**

- **Turnover number, $k_{cat}$:** the number of substrate molecules *one* enzyme molecule converts to product per second when it is never starved of substrate. Its unit is $\text{s}^{-1}$, "per second".
- **Specificity constant, $k_{cat}/K_m$:** a single number that measures how well an enzyme uses a particular substrate. Its unit is $\text{M}^{-1}\text{s}^{-1}$, "per molar per second".

**When this procedure applies.** Use it when you have *initial rates*, meaning rates measured right after mixing, before much substrate is used up, for one enzyme under fixed conditions.

---

### Concrete Picture First: A Bank of Cashiers

Before any equations, take a supermarket.

- Each **cashier** is an enzyme molecule.
- Each **customer** is a substrate molecule.
- A cashier who always has a customer waiting scans at most a fixed number of customers per minute. That ceiling is $k_{cat}$.
- If there are 10 cashiers, the store's maximum throughput is 10 × that ceiling. That store-wide ceiling is $V_{max}$.
- $K_m$ is the line length at which, on average, half the cashiers are busy.

Two consequences are already visible:

- **Hiring more cashiers raises the store's ceiling but not how long a line you need to keep each cashier half-busy.** Each cashier still sees the same fraction of busy time at a given line length per cashier.
- **A store whose cashiers are quickly kept half-busy is not necessarily a fast store.** A slow cashier is kept busy by a short line, but is still slow.

That second point is the misconception this unit refutes.

> [!question] Entry Prediction  
> Two enzymes, X and Y, are each present at 1 nM and each given 1 mM (1000 µM) of its own substrate.
>
> - **Enzyme X:** $K_m = 5\ \mu\text{M}$, $k_{cat} = 50\ \text{s}^{-1}$.
> - **Enzyme Y:** $K_m = 500\ \mu\text{M}$, $k_{cat} = 5000\ \text{s}^{-1}$.
>
> A classmate says, "X has the lower $K_m$, so X is the faster enzyme." Which enzyme makes product faster at 1 mM substrate, and roughly by how much? Commit to a guess before opening the key.
>
> > [!check]- Answer & Why  
> > **Y is about 67× faster.** Work in µM and µM/s. 1 nM = 0.001 µM.
> >
> > - **X:** $V_{max} = 50 \times 0.001 = 0.05\ \mu\text{M/s}$. At 1000 µM, $v = 0.05 \times 1000/(5 + 1000) \approx 0.0498\ \mu\text{M/s}$.
> > - **Y:** $V_{max} = 5000 \times 0.001 = 5\ \mu\text{M/s}$. At 1000 µM, $v = 5 \times 1000/(500 + 1000) \approx 3.33\ \mu\text{M/s}$.
> >
> > X's low $K_m$ means it nearly saturates early, but it saturates at a very low ceiling. $K_m$ says *where along the $[S]$ axis* the curve bends. $k_{cat}$ sets *how high* the plateau sits.
> >
> > There is a hidden twist: both enzymes have $k_{cat}/K_m = 10^7\ \text{M}^{-1}\text{s}^{-1}$, so at very low $[S]$ they would run at the *same* rate. The two numbers describe different regimes, and the rest of the unit separates them.

---

### Conceptual Why + Worked Example

#### Why the parameters mean what they mean

Start from the cycle E + S ⇌ ES → E + P. Each molecule of ES makes product at a fixed per-second rate, $k_{cat}$. The total product rate is therefore:

$$
v = k_{cat}\,[ES]
$$

The rate equals the per-complex speed times how many complexes exist. The most ES you can ever have is when every enzyme molecule holds a substrate, so $[ES]_{max} = [E]_{total}$. That gives the first new relationship:

$$
V_{max} = k_{cat}\,[E]_{total}
$$

So $V_{max}$ is **not** a fixed property of the enzyme type. It scales with how much enzyme is in the tube, while $k_{cat}$ is the per-enzyme property.

The *fraction* of enzyme holding substrate is $[ES]/[E]_{total} = [S]/(K_m + [S])$. This fraction depends only on $[S]$ and $K_m$, not on how much enzyme is present. That is why doubling the enzyme moves the plateau but not the half-way point. It holds as long as $[S]$ is much larger than $[E]_{total}$, so binding barely depletes the free substrate.

**$K_m$** is the $[S]$ at which half of the enzyme is in ES, so $v = V_{max}/2$. A smaller $K_m$ means the enzyme reaches half-saturation at lower substrate, which loosely reads as tighter *apparent* binding. It is a rough inverse measure of apparent affinity, not a speed.

#### The procedure

```mermaid
flowchart TD
  A["Table or curve: v versus [S]"] --> B["Find the plateau: Vmax"]
  B --> C["Take Vmax / 2, find the [S] where v reaches it: Km"]
  B --> D["Divide Vmax by [E]total, same units: kcat"]
  C --> E["kcat / Km: specificity constant"]
  D --> E
  D --> F["Predict: change [E]total, Vmax and kcat-based plateau scale; Km unchanged"]
```

#### Worked example: one enzyme, two substrates

Enzyme E is at $[E]_{total} = 2\ \text{nM}$. With substrate A, a student measures:

| $[S]$ (µM) | 5 | 25 | 50 | 100 | 500 | 2000 |
| --- | --- | --- | --- | --- | --- | --- |
| $v$ (µM/s) | 0.91 | 3.33 | 5.00 | 6.67 | 9.09 | 9.76 |

**Step 1: Estimate $V_{max}$.** The rate is still creeping upward at the high end (9.09, then 9.76), with ever-smaller gains. This is the plateau signature, so $V_{max} \approx 10\ \mu\text{M/s}$. *Why:* the plateau is the "every enzyme is busy" limit, which a finite table approaches but never quite reaches. Never just copy the last value.

**Step 2: Estimate $K_m$.** Half of $V_{max}$ is 5 µM/s. The table shows $v = 5.00$ at $[S] = 50\ \mu\text{M}$, so $K_m \approx 50\ \mu\text{M}$. *Why:* $K_m$ is defined as the $[S]$ giving half-maximal rate.

**Step 3: Convert to $k_{cat}$.** Put everything in the same units first. $[E]_{total} = 2\ \text{nM} = 0.002\ \mu\text{M}$.

$$
k_{cat} = \frac{V_{max}}{[E]_{total}} = \frac{10\ \mu\text{M/s}}{0.002\ \mu\text{M}} = 5000\ \text{s}^{-1}
$$

*Why:* each enzyme molecule is doing $V_{max}/[E]_{total}$ turnovers per second. The µM cancels, leaving "per second". Each enzyme molecule makes about 5000 product molecules every second.

**Step 4: Specificity constant.**

$$
\frac{k_{cat}}{K_m} = \frac{5000\ \text{s}^{-1}}{50\ \mu\text{M}} = 100\ \mu\text{M}^{-1}\text{s}^{-1} = 1\times10^{8}\ \text{M}^{-1}\text{s}^{-1}
$$

*Why the conversion:* $1\ \mu\text{M}^{-1} = 10^{6}\ \text{M}^{-1}$, because dividing by a number a million times smaller multiplies by a million.

**Step 5: Compare with a poorer substrate B.** Same enzyme, same 2 nM, same conditions. Fitting the data gives $V_{max} = 8\ \mu\text{M/s}$ and $K_m = 400\ \mu\text{M}$.

- $k_{cat} = 8/0.002 = 4000\ \text{s}^{-1}$.
- $k_{cat}/K_m = 4000/400\ \mu\text{M} = 10\ \mu\text{M}^{-1}\text{s}^{-1} = 1\times10^{7}\ \text{M}^{-1}\text{s}^{-1}$.

The enzyme's top speed is nearly the same on B (4000 vs 5000 $\text{s}^{-1}$). Its $K_m$ is 8× worse, so $k_{cat}/K_m$ ranks **A about 10× better than B**.

**Step 6: Reshape the curve.**

| Change | $V_{max}$ | $K_m$ | $k_{cat}$ | Why |
| --- | --- | --- | --- | --- |
| Double enzyme (4 nM) | 20 µM/s | 50 µM | 5000 | Twice the cashiers; each is half-busy at the same line length per cashier |
| Halve enzyme (1 nM) | 5 µM/s | 50 µM | 5000 | Half the cashiers; same busy fraction |
| Switch A → B | 8 µM/s | 400 µM | 4000 | Different substrate changes both numbers |

#### Doubling substrate: the other misconception

Using the Step 1–2 curve for A ($V_{max} = 10$, $K_m = 50$):

| $[S]$ change | $v$ before → after | Rate multiplier |
| --- | --- | --- |
| 5 → 10 µM ($\ll K_m$) | 0.91 → 1.67 | **×1.83** (nearly doubles) |
| 50 → 100 µM (at $K_m$) | 5.00 → 6.67 | ×1.33 |
| 500 → 1000 µM ($\gg K_m$) | 9.09 → 9.52 | **×1.05** (barely moves) |

Doubling substrate roughly doubles the rate only when $[S] \ll K_m$. At low $[S]$, $v \approx (k_{cat}/K_m)[E][S]$, and this is where $k_{cat}/K_m$ gets its meaning. It is the speed per enzyme per unit substrate when substrate is scarce.

#### Why $k_{cat}/K_m$ has a ceiling

At low $[S]$, the rate is limited by how often E and S meet and then react. This is the "rate depends linearly on collision frequency" idea from earlier chapters. Molecules meet by random-walk diffusion, so even a perfect enzyme that converts every encounter into product cannot beat the diffusion rate. That sets a **ceiling near $10^{8}$ to $10^{9}\ \text{M}^{-1}\text{s}^{-1}$**. Substrate A's value of $10^{8}$ is therefore already near the best that physics allows, while B's $10^{7}$ is clearly worse.

#### Spiral link: transport carriers

In ch03.it04, a carrier's flux was $J = J_{max}[S]/(K_t + [S])$. The mapping is exact:

| Enzyme | Carrier |
| --- | --- |
| $V_{max} = k_{cat}[E]_{total}$ | $J_{max}$ scales with the number of carriers |
| $K_m$ | $K_t$ |
| $k_{cat}$ per enzyme | turnover per carrier |

Doubling the carriers doubles $J_{max}$ and leaves $K_t$ unchanged, just as doubling enzyme does here.

---

### Faded Example

An enzyme at $[E]_{total} = 0.5\ \text{nM}$ is tested with substrate P:

| $[S]$ (µM) | 10 | 40 | 160 | 1000 | 4000 |
| --- | --- | --- | --- | --- | --- |
| $v$ (µM/s) | 1.60 | 4.00 | 6.40 | 7.69 | 7.92 |

**Given (Steps 1–2).** The rate is leveling off near 8 µM/s, so $V_{max} \approx 8\ \mu\text{M/s}$. Half of that is 4 µM/s, reached at 40 µM, so $K_m \approx 40\ \mu\text{M}$.

**Your turn.**

1. Convert $[E]_{total}$ to µM and compute $k_{cat}$.
2. Compute $k_{cat}/K_m$ in $\text{M}^{-1}\text{s}^{-1}$. Is it within the diffusion ceiling?
3. Substrate Q gives the same $V_{max}$ but $K_m = 400\ \mu\text{M}$ with this enzyme. Which substrate is better, and by what factor?
4. If you raise the enzyme to 1 nM and keep substrate P, what are the new $V_{max}$ and $K_m$?

> [!question] Your answer  
> Work through all four before opening the key.
>
> > [!check]- Answer & Why
> >
> > 1. $0.5\ \text{nM} = 5\times10^{-4}\ \mu\text{M}$. $k_{cat} = 8 / (5\times10^{-4}) = 16{,}000\ \text{s}^{-1}$. Units must match before dividing, or the answer is off by a factor of 1000.
> > 2. $k_{cat}/K_m = 16{,}000\ \text{s}^{-1}/40\ \mu\text{M} = 400\ \mu\text{M}^{-1}\text{s}^{-1} = 4\times10^{8}\ \text{M}^{-1}\text{s}^{-1}$. This is inside the $10^{8}$–$10^{9}$ ceiling region, so the enzyme is very efficient on P, close to the diffusion limit.
> > 3. For Q, $k_{cat}/K_m = 16{,}000/400\ \mu\text{M} = 40\ \mu\text{M}^{-1}\text{s}^{-1} = 4\times10^{7}\ \text{M}^{-1}\text{s}^{-1}$. P is **10× better**. Both substrates have the same top speed, so the whole difference comes from $K_m$: Q needs 10× more substrate to fill half the enzyme.
> > 4. Doubling the enzyme doubles $V_{max}$ to 16 µM/s. $K_m$ stays 40 µM, because the busy fraction at a given $[S]$ does not depend on how much enzyme is present.

---

### Boundary Conditions & Failure Modes

| Failure | What goes wrong | Guard |
| --- | --- | --- |
| **Reading the last data point as $V_{max}$** | Underestimates $V_{max}$ if the curve is still rising; every later number inherits the error | Check whether successive points are still climbing noticeably; extend the $[S]$ range if so |
| **Unit mismatch** | Dividing µM/s by nM gives an answer off by 1000× | Convert $[E]_{total}$ and $V_{max}$ to the same concentration unit first |
| **Comparing $k_{cat}/K_m$ across different enzymes or conditions** | The constant is only a fair ranking of substrates for *one* enzyme under *the same conditions* | Rank substrates only within one enzyme and one set of conditions |
| **Assuming $[S] \gg [E]_{total}$ when it isn't** | If most substrate is bound to enzyme, free $[S]$ is not the amount you added, and the simple curve distorts | Check that substrate is much more abundant than enzyme |
| **Using late-time rates** | Substrate depletes, so $v$ falls for reasons unrelated to the enzyme | Use initial rates only |
| **Counting inactive enzyme** | If some enzyme molecules are damaged, real $k_{cat}$ is higher than $V_{max}/[E]_{total}$ suggests | Treat computed $k_{cat}$ as a lower bound if activity is uncertain |
| **Equating $K_m$ with binding tightness exactly** | $K_m$ reflects both unbinding and the chemistry step. It equals the dissociation constant ($K_d$) only when the product-forming step is much slower than unbinding | Call $K_m$ an *apparent* affinity |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> An enzyme at $[E]_{total} = 4\ \text{nM}$ is tested with two substrates, A and B, under identical conditions. Initial rates:
>
| $[S]$ (µM) | 2 | 10 | 50 | 250 | 1000 | 5000 | 20000 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $v_A$ (µM/s) | 3.33 | 10.0 | 16.7 | 19.2 | 19.8 | 20.0 | 20.0 |
| $v_B$ (µM/s) | 0.20 | 0.97 | 4.29 | 13.6 | 23.1 | 28.3 | 29.5 |
>
> (a) Estimate $V_{max}$ and $K_m$ for each substrate.  
> (b) Compute $k_{cat}$ for each.  
> (c) Compute $k_{cat}/K_m$ in $\text{M}^{-1}\text{s}^{-1}$ and say which substrate this enzyme prefers.  
> (d) Which substrate gives the faster rate at 2 µM? At 20,000 µM?  
> (e) The enzyme is halved to 2 nM. What are the new $V_{max}$ and $K_m$ for A?
>
> > [!check]- Answer & Why  
> > **(a)** A plateaus at about 20 µM/s. Half is 10, reached at 10 µM, so $K_m \approx 10\ \mu\text{M}$. B approaches about 30 µM/s. Half is 15, reached between 250 µM (13.6) and 1000 µM (23.1), a little above 250, so $K_m \approx 300\ \mu\text{M}$.
> >
> > **(b)** $4\ \text{nM} = 0.004\ \mu\text{M}$. $k_{cat,A} = 20/0.004 = 5000\ \text{s}^{-1}$ and $k_{cat,B} = 30/0.004 = 7500\ \text{s}^{-1}$.
> >
> > **(c)** $k_{cat}/K_m$ for A is $5000/10\ \mu\text{M} = 500\ \mu\text{M}^{-1}\text{s}^{-1} = 5\times10^{8}\ \text{M}^{-1}\text{s}^{-1}$, near the diffusion ceiling. For B it is $7500/300\ \mu\text{M} = 25\ \mu\text{M}^{-1}\text{s}^{-1} = 2.5\times10^{7}\ \text{M}^{-1}\text{s}^{-1}$. The enzyme prefers **A by about 20×**, even though B has the higher $k_{cat}$.
> >
> > **(d)** At 2 µM, A (3.33) beats B (0.20) by about 17×, which is the low-$[S]$ regime where $k_{cat}/K_m$ decides. At 20,000 µM, B (about 29.5) beats A (about 20), which is the saturated regime where $k_{cat}$ decides. The curves cross where $20S/(10+S) = 30S/(300+S)$, which gives $S \approx 570\ \mu\text{M}$.
> >
> > **(e)** Halving the enzyme halves $V_{max}$ to 10 µM/s, and $K_m$ stays 10 µM. $k_{cat}$ is unchanged at 5000 $\text{s}^{-1}$.
> >
> > The lesson is that "which substrate is better" depends on the regime. $K_m$ and $k_{cat}$ together, summarized at low $[S]$ by $k_{cat}/K_m$, tell you which.

> [!question] Transfer Case  
> A cell line is engineered to make **twice as many** glucose uniporters (carriers) in its plasma membrane. Nothing else changes. Predict the new $J_{max}$, the new $K_t$, and the flux when outside glucose is far below $K_t$. Then state the enzyme parameter each carrier quantity maps onto.
>
> > [!check]- Answer & Why  
> > $J_{max}$ **doubles** and $K_t$ is **unchanged**. This is the same logic as doubling enzyme: each carrier faces the same busy fraction at a given $[S]$, and there are twice as many. At low $[S]$, flux is roughly $(J_{max}/K_t)[S]$, so it also doubles, because the slope $J_{max}/K_t$ doubled. $J_{max}$ maps onto $V_{max}$, $K_t$ onto $K_m$, and the low-$[S]$ slope onto the $k_{cat}/K_m$ regime. The carrier's per-carrier turnover (its $k_{cat}$ analog) is unchanged, because each carrier is the same molecule.

---

### Retention Anchors

**Decision triggers**

- You have a $v$ vs $[S]$ table: find the plateau first, then half of it, then the matching $[S]$.
- You need a per-enzyme speed: divide $V_{max}$ by $[E]_{total}$ *after* matching units.
- You need to rank substrates: use $k_{cat}/K_m$, for one enzyme under one set of conditions.
- $[S] \ll K_m$: expect rate roughly proportional to $[S]$. $[S] \gg K_m$: expect nearly no response to more substrate.

**Invariants**

- $V_{max} = k_{cat}[E]_{total}$: enzyme amount changes $V_{max}$ but not $k_{cat}$ or $K_m$.
- $K_m$ is the $[S]$ at half-maximal rate, a position on the axis and not a speed.
- $k_{cat}/K_m \lesssim 10^{8}$–$10^{9}\ \text{M}^{-1}\text{s}^{-1}$ because encounters are limited by diffusion.
- At low $[S]$: $v \approx (k_{cat}/K_m)[E][S]$.

**Common error traps**

- "Lower $K_m$ means faster." No: $K_m$ is where the curve bends, $k_{cat}$ is how high it goes.
- "Double the substrate, double the rate." Only when $[S] \ll K_m$.
- "Double the enzyme halves $K_m$." No: $K_m$ stays put, $V_{max}$ doubles.
- Forgetting nM → µM conversion before computing $k_{cat}$.
- Reading $V_{max}$ off a point that is still rising.
