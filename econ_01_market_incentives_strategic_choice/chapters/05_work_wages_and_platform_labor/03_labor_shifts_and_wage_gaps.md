## Labor Shifts and Wage Gaps

### Advance Organizer

A **labor market** is the market for one kind of work in one area, such as cooks in one town. The "good" being traded is work, and its price is the **wage** (here, pay per hour).

You already have the three pieces needed:

- **Market-clearing price:** the price settles where the quantity wanted equals the quantity offered.
- **Why hire one more worker:** an employer keeps hiring while the extra revenue a worker brings in (marginal revenue product) covers the wage.
- **Supplying hours:** higher pay changes how much people choose to work, through the substitution and income effects.

This unit puts employers and workers in one picture. It answers questions like these: *If newcomers arrive, a machine appears, or a job becomes more dangerous, what happens to pay and to the number of people working?*

> [!question] Entry Prediction  
> A town has 800 cooks earning $20 an hour. Then 250 newcomers arrive who want to cook. How many of the original 800 will stop working as cooks?
>
> (a) 250, one for each newcomer  
> (b) Some number between 0 and 250  
> (c) None  
> (d) It could be any of these, or the original cooks could even increase
>
> Choose one and write down your reason.

> [!check]- Answer & Why  
> **(d).** The result depends on how strongly employers' hiring responds to the wage and on how much *new demand* for cooks the newcomers create. Answer (a) is correct only in one special case, which you will find below.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete town

In Bayside, restaurants want fewer cooks when the wage is higher. More people are willing to cook when the wage is higher.

| Hourly wage | Cooks employers want | Original cooks willing | Willing, including newcomers |
| --- | --- | --- | --- |
| $17.50 | 900 | 650 | **900** |
| $19.00 | 840 | 740 | 990 |
| $20.00 | **800** | **800** | 1,050 |

Before the newcomers arrive, the market clears at $20 with 800 cooks.

After they arrive, 1,050 people want to cook at $20, but employers want only 800. That surplus of willing workers pushes the wage down. At $17.50 the two sides match again, at 900 cooks.

Count who is cooking now:

- Total cooks rose from 800 to **900**, so employment grew.
- All 250 newcomers cook.
- Original cooks fell from 800 to 650, so **150** left cooking, not 250. They chose other work, or no work, at the lower wage.

#### Step 2: The newcomers also buy things

Newcomers eat meals. More meal orders make an extra cook worth more to a restaurant, so employers want more cooks **at every wage**. Suppose they want 150 more. The market now clears at $19 with 990 cooks.

**Bayside cook market (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 360" role="img" aria-label="Labor market for cooks. Supply shifts right and lowers the wage from 20 to 17.50 dollars, then demand shifts right and raises it to 19 dollars.">  
<title>Bayside cook market (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none"><path d="M70 25 L70 300 L520 300" /></g>  
<g stroke="currentColor" stroke-width="1" stroke-dasharray="3 4" opacity="0.5" fill="none"><path d="M70 120 L258.6 120 L258.6 300" /><path d="M70 195 L321.4 195 L321.4 300" /><path d="M70 150 L378 150 L378 300" /></g>  
<g stroke-width="2.5" fill="none"><path d="M208.3 60 L384.3 270" stroke="`#d9534f`" /><path d="M302.6 60 L478.6 270" stroke="`#d9534f`" stroke-dasharray="8 5" /><path d="M107.7 240 L334 60" stroke="`#2b7bbb`" /><path d="M227.1 270 L453.4 90" stroke="`#2b7bbb`" stroke-dasharray="8 5" /></g>  
<g fill="currentColor"><circle cx="258.6" cy="120" r="5" /><circle cx="321.4" cy="195" r="5" /><circle cx="378" cy="150" r="5" /></g>  
<g fill="currentColor" font-size="13" font-family="sans-serif"><text x="190" y="50">D0</text><text x="290" y="50">D1</text><text x="338" y="56">S0</text><text x="458" y="90">S1</text><text x="253" y="108">A</text><text x="316" y="216">B</text><text x="387" y="154">C</text><text x="42" y="124">20</text><text x="42" y="154">19</text><text x="30" y="199">17.50</text><text x="247" y="317">800</text><text x="310" y="317">900</text><text x="367" y="317">990</text><text x="240" y="342">Cooks employed</text><text x="18" y="18">Hourly wage (dollars)</text></g>  
</svg>

*Wage is on the vertical axis, and the axes do not start at zero. D is employers' demand and S is workers' supply. Solid lines are "before" and dashed lines are "after". The market moves from A (start) to B (more workers) to C (more workers and more spending).*

#### Step 3: The general rule

Write $L^D(w)$ for the number of workers employers want at wage $w$, and $L^S(w)$ for the number willing to work at that wage. The **equilibrium wage** $w^*$ is the wage at which they match:

$$
L^D(w^*) = L^S(w^*)
$$

Bayside started with $L^D = 1600 - 40w$ and $L^S = 60w - 400$. Setting them equal gives $w^* = 20$ and 800 cooks.

A **labor supply or demand shift** means the number willing to work, or wanted, changes *at every wage*. A change in the wage alone only moves you *along* a line.

| Shift | Typical causes | Wage | Employment |
| --- | --- | --- | --- |
| Supply right (more willing) | Migration, job becomes safer, other jobs pay less | Down | Up |
| Supply left | Workers leave town, job becomes riskier, other jobs pay more | Up | Down |
| Demand right (more wanted) | Product sells for more, tools make workers more valuable | Up | Up |
| Demand left | Product sells for less, machines take over tasks | Down | Down |

When supply and demand both shift right, employment rises, but the wage can go **either way**. The bigger shift decides.

---

### First-Principles Mechanism & Misconceptions

#### Why the wage moves

```mermaid
flowchart TD
    A[Change in the world] --> B{What changes at the old wage?}
    B -->|Who is willing to work| C[Supply shifts]
    B -->|Who employers want| D[Demand shifts]
    C --> E[Shortage or surplus of workers]
    D --> E
    E --> F[Wage moves until the two sides match]
    F --> G[Second-order effects: spending, business openings, job switching]
    G --> B
```

The loop matters. The first shift is rarely the whole story, so always ask: **"Who now buys more, invests more, or switches jobs?"**

#### Misconception: "There is a fixed number of jobs"

> [!question] Predict  
> Someone says, "Bayside has 800 cooking jobs. If 250 newcomers get hired, 250 locals must lose out." What would have to be true for this to be right?

> [!check]- Answer & Why  
> Employers would have to want exactly 800 cooks **at every wage**, and the newcomers' arrival would have to create no new demand for cooks.

**Refute.** The number of jobs is a *result* of the wage and of demand, not a fixed stock. Here is the same 250-person supply shift with three different employer responses, all starting from 800 cooks at $20:

| Employers' response to a lower wage (no new spending) | New wage | Total cooks | Original cooks who leave |
| --- | --- | --- | --- |
| None: always want 800 | about $15.83 | 800 | 250 |
| Moderate (Bayside) | $17.50 | 900 | 150 |
| Strong (very elastic demand) | $19.00 | 990 | 60 |

**Repair.** One-for-one replacement is the extreme case of completely unresponsive (perfectly inelastic) demand. The more elastic the demand, the more the adjustment shows up as **extra jobs** and the less as **lower pay**. New spending then shifts demand right and offsets more of the loss.

Using Bayside's moderate demand:

| Extra cooks wanted because of new spending and businesses | Wage | Original cooks still cooking |
| --- | --- | --- |
| 0 | $17.50 | 650 |
| 150 | $19.00 | 740 |
| 250 | $20.00 | 800 |
| 400 | $21.50 | 890 |

#### Who gains and who loses

"Jobs are not fixed" does **not** mean "nobody loses." Workers who can easily replace one another are **substitutes**, and newcomers add competition for them. Workers whose work goes *together* with the newcomers' work are **complements**. For example, more cooks can raise the demand for restaurant managers.

Real evidence fits this pattern. A 2017 US National Academies review found that immigration's long-term effect on native-born workers' overall wages and employment is very small. Where losses appear, they fall mostly on earlier immigrants and native-born workers without a high school diploma, who are often the closest substitutes. This is evidence from one country, and researchers still debate the size of effects for particular groups and time spans. [nationalacademies](https://www.nationalacademies.org/our-work/economic-and-fiscal-impact-of-immigration)[nationalacademies](https://www.nationalacademies.org/news/new-report-assesses-the-economic-and-fiscal-consequences-of-immigration)

#### Boundaries of the model

This model assumes that many employers compete for workers, the wage is free to move, and workers can switch jobs. It compares the market **before and after**. It does not show the path between, where a displaced worker may face real search and waiting costs. The next unit, on a one-employer town, removes the first assumption.

---

### Automation: A Worked Example

A chopping machine arrives in Bayside's kitchens. Start again from $L^D = 1600 - 40w$ and $L^S = 60w - 400$.

**Step 1: Find the task effect.** The machine now does some chopping, so restaurants need 300 fewer cooks at each wage. *Why:* for that task, the machine is a substitute for a cook.

**Step 2: Find the new-demand effect.** Meals become cheaper to make. Their price falls, customers buy more, and kitchens need 100 more cooks at each wage. *Why:* more meals still need cooking, plating, and checking.

**Step 3: Add the two shifts.** $-300 + 100 = -200$, so $L^D = 1400 - 40w$.

**Step 4: Clear the market.**

$$
1400 - 40w = 60w - 400 \;\Rightarrow\; w = 18
$$

Employment is $1400 - 40(18) = 680$.

**Step 5: Read the result.** The wage falls by $2 and employment falls by 120. Demand fell by 200, but employment fell by less, because the cheaper wage led employers to keep or hire some cooks.

> [!question] Faded Example: you finish it  
> Now customers respond very strongly to cheaper meals, so the new-demand effect is **+400** instead of +100. The task effect is still -300. Find the new demand rule, wage, and employment. Why does the direction change?

> [!check]- Answer & Why  
> The net shift is $+100$, so $L^D = 1700 - 40w$. Setting $1700 - 40w = 60w - 400$ gives $w = 21$ and 860 cooks. **Both rise.** The machine still removed tasks, but meal sales grew so much that the need for the remaining tasks outweighed the loss. This is more likely when demand for the product is elastic.

So "automation destroys jobs" and "automation creates jobs" are both incomplete. You need the **size of each channel**.

---

### Wage Gaps: Which Ones Close and Which Ones Last?

#### Gaps that draw workers across

Suppose newcomers push cooks' pay below the pay in a similar job, such as hotel cleaning. Some cooks switch. Cooking supply shifts left, which raises cooks' pay. Cleaning supply shifts right, which lowers cleaners' pay. The gap **shrinks**, and part of the effect of migration spreads into a second market.

#### Gaps that can persist

Now take two cleaning jobs that need the same skills: ground-floor windows and high-tower windows. Five workers need different amounts of **extra** hourly pay before they will take the tower job. This is their willingness to accept the risk.

| Worker | Ana | Ben | Caro | Dev | Eli |
| --- | --- | --- | --- | --- | --- |
| Minimum extra pay per hour | $1 | $2 | $3 | $5 | $9 |

Employers want 3 tower cleaners if the extra pay is $3. Ana, Ben, and Caro accept, so the market clears at **$3 extra**.

A **compensating differential** is the extra pay that makes a less pleasant or riskier job just as attractive as a comparison job **to the marginal worker**. Here the marginal worker is Caro. Ana needed only $1 but gets $3, so she gains a $2 surplus.

#### When the risk changes

> [!question] Predict before reading on  
> Tower work becomes riskier, and every worker now needs $2 more than before. Employers would want only 2 tower cleaners at $4 extra. Does the differential rise by the full $2?

> [!check]- Answer & Why  
> **No, it rises by $1, to $4.** The new minimums are $3, $4, $5, $7, and $11. At $4, Ana and Ben accept, which matches the 2 wanted. Supply shifted left, so pay rose and employment fell from 3 to 2. Employers cut back, and the marginal worker is now Ben instead of Caro.

A compensating differential applies when you compare **similar workers**, who know about the risk and can choose the other job. It does not say that every dangerous job pays well. Workers with poor alternatives have a low opportunity cost and may accept risk for little pay.

---

### Contrasting Cases

| Case | What shifts first | Wage | Employment | Second-order question |
| --- | --- | --- | --- | --- |
| Many working-age cooks arrive | Cook supply right | Down | Up | How much new meal demand do they bring? |
| Many retirees arrive and dine out | Cook demand right | Up | Up | Do higher wages draw workers from other jobs? |
| Machine replaces a task, few extra sales | Cook demand left | Down | Down | Where do displaced cooks move? |
| Tool lets each cook serve more, many extra sales | Cook demand right | Up | Up | Do new restaurants open? |
| Kitchen becomes riskier | Cook supply left | Up | Down | How large is the differential? |
| **Non-example:** wage rises and more people apply | **No shift** | Already changed | Movement along supply | What caused the wage to rise? |

**Second non-example:** a famous chef earns more because customers pay more to eat her food. That gap reflects a higher marginal revenue product, not payment for unpleasant or risky work.

---

### Exit Check (Unassisted Production)

Answer each one from memory before opening it.

> [!question] 1. Mechanism recall  
> Give three reasons why 250 newcomers need not push 250 original workers out of their jobs.

> [!check]- Answer & Why
>
> 1. The lower wage makes employers hire more, which is a movement along demand.
> 2. Newcomers spend money, which shifts labor demand right in the markets where they buy.
> 3. Complementary work and new businesses can raise demand further.
>
> Each one breaks the idea that the job count is fixed. Some original workers can still lose pay or switch jobs, especially close substitutes.

> [!question] 2. Discrimination  
> A new guard makes industrial ovens much safer for bakers. Is this a shift in supply or demand? What happens to bakers' pay, employment, and any compensating differential? Assume the guard does not change how much a baker produces.

> [!check]- Answer & Why  
> **Supply shifts right**, because more people are willing to bake at each wage. Pay falls, employment rises, and the differential shrinks because there is less unpleasantness to make up for. Demand does not shift, since a baker's output is unchanged. Lower pay does not show that bakers are worse off: the job itself is now better.

> [!question] 3. Novel transfer: calculate  
> For bus drivers, $L^D = 500 - 10w$ and $L^S = 30w - 300$. Attacks on drivers increase, and 80 fewer people are willing to drive at every wage. Find the wage and employment before and after.

> [!check]- Answer & Why  
> **Before:** $500 - 10w = 30w - 300$, so $w = 20$ with 300 drivers.
>
> **After:** $L^S = 30w - 380$. Then $500 - 10w = 30w - 380$, so $w = 22$ with 280 drivers.
>
> Risk shifts supply left. The higher pay is a compensating differential, and employers respond by hiring fewer drivers.

> [!question] 4. Novel transfer: two markets  
> Many software engineers move to a city. Most have young children. Forecast pay and employment for childcare workers and for the city's existing engineers. State what you cannot determine.

> [!check]- Answer & Why  
> **Childcare:** the engineers mainly add demand, so pay and employment should both rise. Higher pay may then draw workers from other jobs, which moderates the rise.
>
> **Engineers:** supply shifts right. Their spending, new firms, and teamwork with existing engineers may also shift demand right. Employment should rise, but the wage could go either way, depending on which shift is larger. Existing engineers who do very similar work face the most downward pressure.

> [!question] 5. Spiral link: trade and market clearing  
> Hiring a newcomer is a voluntary trade that benefits both the employer and the worker. Why does that not guarantee that everyone in town gains?

> [!check]- Answer & Why  
> Both sides of *that trade* gain compared with not making it. Other people are affected through the **market-clearing wage**: a close substitute may now be paid less, while employers, customers, and complementary workers may benefit. Gains from trade do not mean the economy is a fixed pie, and they also do not mean every person gets a larger slice.

---

### Retention Anchors

**Primitives**

- **Equilibrium wage:** the wage where workers wanted equals workers willing.
- **Shift:** the quantity changes at every wage. A wage change alone is a movement along a line.
- **Compensating differential:** extra pay that makes the marginal worker willing to take the less attractive job.

**Causal edges**

- More workers → wage down and employment up, *before* new demand is counted.
- Newcomers' spending → labor demand right → offsets some, all, or more than all of the wage drop.
- Automation → task loss (demand left) plus cheaper output (demand right) → compare the sizes.
- Higher job risk → supply left → wage up, employment down.

**Refuted**

- "There is a fixed number of jobs." The count depends on supply, demand, and the wage.
- "So nobody can lose." Close substitutes can lose even when total employment rises.

**Forecasting routine:** Which side shifts? Which way? How responsive is the other side? What new demand or job switching follows?
