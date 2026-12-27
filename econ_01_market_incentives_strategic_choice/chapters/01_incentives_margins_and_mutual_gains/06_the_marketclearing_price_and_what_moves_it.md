## The Market-Clearing Price and What Moves It

### Advance Organizer

You have built two lists. **Demand** ranks buyers by *willingness to pay* (the most each would give up for one unit). **Supply** ranks units by *marginal cost* (the extra cost of providing one more). You have also found where two straight-line rules cross by setting their expressions equal.

This unit puts those tools together to answer one question: **when something in the world changes, which way do price and quantity go?**

| Already built | Added here | Next |
| --- | --- | --- |
| Demand and supply lines; crossing points | The price where the two sides match, the pressure when they don't, and what moves the lines | Scoring who gains |

> [!question] Entry Prediction  
> Many stalls at a Saturday market sell identical crates of tomatoes. Fuel gets dearer, so bringing **each** crate to market now costs growers $2 more.
>
> Once the market settles, does the price per crate rise by **more than $2**, **exactly $2**, or **less than $2**? Commit to an answer and a one-sentence reason.

> [!check]- Answer & Why  
> **Less than $2**, when buyers purchase fewer at higher prices and sellers offer more at higher prices. If the price rose by the full $2, growers would want to bring as many crates as before, but some buyers would no longer want one. Unsold crates would push the price back down. Worked Example B shows the numbers.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: an auction for tomatoes

Picture an auctioneer who calls out one price for all crates.

- At **$4**, buyers want 80 crates, but growers will bring only 40. Too many hands stay up, so she calls a higher price.
- At **$8**, growers will bring 80 crates, but buyers want only 40. Crates sit unsold, so she calls a lower price.
- At **$6**, buyers want 60 and growers bring 60. Neither side has a reason to push.

A real market usually has no auctioneer. Sellouts and leftovers send the same signals, often over several weeks, as growers decide how many crates to pick and haul.

#### Representational: the table

The demand rule is $Q_d = 120 - 10P$ and the supply rule is $Q_s = 10P$. Here $P$ is the price per crate, $Q_d$ is the number buyers want, and $Q_s$ is the number sellers offer.

| Price | Wanted $Q_d$ | Offered $Q_s$ | Gap | Pressure on price |
| --- | --- | --- | --- | --- |
| $4 | 80 | 40 | 40 too few | Up |
| $5 | 70 | 50 | 20 too few | Up |
| **$6** | **60** | **60** | **none** | **None** |
| $7 | 50 | 70 | 20 extra | Down |
| $8 | 40 | 80 | 40 extra | Down |

Three names for what you see:

- **Market-clearing price** (also called the *equilibrium* price): the price at which quantity wanted equals quantity offered. Here it is $6.
- **Shortage pressure:** more is wanted than offered, which pushes the price up.
- **Surplus pressure:** more is offered than wanted, which pushes the price down.

In this unit, the price is free to move, so these gaps are signals that change it. "Surplus" here means only *leftover units*. The next unit uses the same word differently.

```mermaid
flowchart TD
    A["Current price"] --> B{"Compare wanted with offered"}
    B -->|"Wanted is larger"| C["Shortage pressure"]
    B -->|"Offered is larger"| D["Surplus pressure"]
    B -->|"Equal"| E["Market clears: no push on price"]
    C --> F["Price is bid up"]
    D --> G["Price is cut"]
    F --> A
    G --> A
```

#### Abstract: the invariant rule

The market-clearing price $P^*$ solves

$$
Q_d(P^*) = Q_s(P^*)
$$

For our market:

$$
120 - 10P = 10P \;\Rightarrow\; P^* = 6, \quad Q^* = 60
$$

---

### First-Principles Mechanism & Misconceptions

#### Why the price moves

At $4, only 40 crates are offered. Reading the two lists at the 50th crate:

- The 50th buyer is willing to pay $7.
- The 50th crate costs $5 to provide.

That trade is not happening, yet **both sides would gain** at any price between $5 and $7. So the buyer has a reason to offer more than $4, and a grower has a reason to accept.

At $8, the logic runs in reverse. A grower with an unsold crate that would cost $5 to bring does better by asking $7 than by not selling.

At $6, the **marginal buyer and seller** (the last pair who trade) have a value and a cost of $6. The next buyer values a crate at slightly less than $6, while the next crate costs slightly more. No further trade benefits both.

#### Movement along versus shift

This is the distinction that does most of the work.

- **Movement along a curve:** the good's own price changes, and people respond using the *same* list of values or costs.
- **Shift of a curve:** something *other than this price* changes values or costs, so the list is rewritten. The quantity is different at **every** price.

Ask: **whose values or costs changed?**

| What changed | Curve that shifts | Price | Quantity |
| --- | --- | --- | --- |
| Buyers value the good more | Demand, rightward | Up | Up |
| Buyers value the good less | Demand, leftward | Down | Down |
| Sellers' costs fall | Supply, rightward | Down | Up |
| Sellers' costs rise | Supply, leftward | Up | Down |

"Rightward" means more units at each price. For supply, a cost increase moves the line *up* on the graph, which is the same as moving it *left*.

#### Worked Example A: buyers' values change

A popular recipe makes shoppers keener on tomatoes. Demand becomes $Q_d = 150 - 10P$.

1. **Who changed?** Buyers' values. Growers' costs did not. So demand shifts and supply stays.
2. **Check the old price.** At $6, buyers want 90 and growers offer 60. There is shortage pressure of 30 crates.
3. **Solve again.** $150 - 10P = 10P$, so $P = 7.50$ and $Q = 75$.
4. **Trace the response.** The higher price leads growers to offer 75 instead of 60. This is a movement *along* supply. It also trims the amount wanted from 90 to 75, a movement *along the new* demand line.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 390" role="img" aria-label="Demand shift (svg_diagram): demand moves right, price rises from 6 to 7.5 and quantity from 60 to 75" style="max-width:520px;width:100%;font-family:sans-serif">  
<title>Demand shift (svg_diagram)</title>  
<rect width="520" height="390" fill="`#ffffff`" />  
<text x="260" y="20" text-anchor="middle" font-size="14" fill="`#111111`">Demand shift (svg_diagram)</text>  
<path d="M60 32 V340 H490" stroke="`#111111`" stroke-width="1.5" fill="none" />  
<path d="M60 208 H240 V340 M60 175 H285 V340 M330 208 V340" stroke="`#888888`" stroke-dasharray="4 4" fill="none" />  
<line x1="60" y1="76" x2="420" y2="340" stroke="`#1f5fbf`" stroke-width="2.5" />  
<line x1="150" y1="76" x2="480" y2="318" stroke="`#1f5fbf`" stroke-width="2.5" stroke-dasharray="9 5" />  
<line x1="60" y1="340" x2="420" y2="76" stroke="`#b5521b`" stroke-width="2.5" />  
<line x1="240" y1="208" x2="330" y2="208" stroke="`#b00020`" stroke-width="5" />  
<path d="M125 120 H200 M192 115 L202 120 L192 125" stroke="`#111111`" stroke-width="1.5" fill="none" />  
<circle cx="240" cy="208" r="4.5" fill="`#111111`" />  
<circle cx="285" cy="175" r="4.5" fill="`#111111`" />  
<g font-size="12" fill="`#111111`">  
<text x="66" y="68">D1 before</text>  
<text x="154" y="68">D2 after</text>  
<text x="426" y="74">Supply</text>  
<text x="196" y="202">E1</text>  
<text x="285" y="162" text-anchor="middle">E2</text>  
<text x="342" y="205">gap of 30 at old price</text>  
<text x="52" y="212" text-anchor="end">6</text>  
<text x="52" y="179" text-anchor="end">7.5</text>  
<text x="240" y="356" text-anchor="middle">60</text>  
<text x="285" y="356" text-anchor="middle">75</text>  
<text x="330" y="356" text-anchor="middle">90</text>  
<text x="275" y="380" text-anchor="middle">Crates per Saturday</text>  
<text x="18" y="190" text-anchor="middle" transform="rotate(-90 18 190)">Price per crate</text>  
</g>  
</svg>

*The demand line moves from D1 to D2. The market then travels up the unchanged supply line from E1 to E2.*

#### Worked Example B: sellers' costs change

Now return to the original demand and add $2 to the cost of every crate.

1. **Who changed?** Growers' costs, so supply shifts. Shoppers value tomatoes as before.
2. **Rewrite supply.** Each quantity now needs a price $2 higher: $Q_s = 10(P - 2) = 10P - 20$.
3. **Check the old price.** At $6, buyers want 60 and growers offer 40. There is shortage pressure of 20.
4. **Solve.** $120 - 10P = 10P - 20$, so $P = 7$ and $Q = 50$.

Costs rose by $2, but the price rose by only **$1**. The other $1 comes out of what growers keep per crate after the added cost. The one-half split is specific to these lines: in general it depends on their slopes.

> [!question] Faded Example: finish the reasoning  
> Start again from the original market. A new tool **lowers** the cost of every crate by $2.
>
> **Step 1 (done):** Growers' costs changed, so supply shifts to $Q_s = 10P + 20$.
>
> **Step 2:** What pressure exists at the old price of $6?
>
> **Step 3:** Find the new price and quantity.
>
> **Step 4:** Which side shifted, and which side only moved along its line?

> [!check]- Answer & Why  
> **Step 2:** Growers offer 80 and buyers want 60, so there is surplus pressure of 20. Crates that are now cheaper to provide are worth selling even at a somewhat lower price.
>
> **Step 3:** $120 - 10P = 10P + 20$ gives $P = 5$ and $Q = 70$.
>
> **Step 4:** Supply shifted. Buyers moved along their unchanged demand line, buying 70 instead of 60 *because* the price fell.

#### Misconception 1: "A higher price shifts the demand curve"

> [!question] Predict  
> In Worked Example B, the price rose from $6 to $7 and fewer crates sold. Did demand fall?

> [!check]- Answer & Why  
> **No.** The demand rule is still $120 - 10P$. No shopper's willingness to pay changed.

**Refute.** The demand line already answers "how many would be wanted at $7?" The answer is 50. Moving from the $6 row to the $7 row reads a different entry from the same list. It does not rewrite the list.

**Repair.** Say "**quantity demanded** fell" for a movement along the line. Keep "**demand** fell" for a shift. A useful causal order is: *outside change → one curve shifts → price adjusts → the other side moves along its curve.*

**Boundary.** If a price rise makes people *expect* even higher prices next week, they may value buying today more. Demand for today can then shift. The cause is the changed expectation, which alters willingness to pay.

#### Misconception 2: "Competitive sellers can charge whatever they choose"

A **competitive market** here means many sellers offer the same thing, none is large enough to set the going price, and buyers can easily compare them.

> [!question] Predict  
> Every other stall charges $6. One stall asks $8 for an identical crate. What happens? What if *all* stalls agree to ask $8?

> [!check]- Answer & Why  
> The lone $8 stall loses its buyers to neighbors charging $6. If all ask $8, sellers offer 80 crates but buyers want 40. A seller left with stock, whose cost is below the price, gains by undercutting the others, so the agreement tends to break.

**Refute.** A seller can write any number on a sign, but cannot make anyone buy.

**Repair.** Competition limits the price through two choices: buyers can go elsewhere, and rival sellers can undercut.

**Boundary.** This conclusion weakens when there are few sellers, the goods differ, comparing is costly, sellers can enforce an agreement, or buyers cannot judge quality. The match-up model should not be assumed to fix problems caused by hidden information.

---

### Contrasting Cases

A delivery app connects many customers with many riders. To keep it simple, assume the fee moves freely and goes entirely to the rider. Customers are the buyers and riders are the sellers.

| Case | Whose values or costs changed? | What shifts | Fee | Deliveries |
| --- | --- | --- | --- | --- |
| **A.** Exam week: more students want dinner delivered | Customers' values | Demand, right | Up | Up |
| **B.** School break: many students become riders | The set of people willing to ride grows | Supply, right | Down | Up |
| **C.** Fuel gets dearer | Riders' costs | Supply, left | Up | Down |
| **Non-example.** The app raises the fee; nothing else changes | Nobody's | **Neither curve** | Higher by the app's choice | Down, with more riders waiting |

- **A versus B:** deliveries rise in both, but the fee moves in opposite directions. Quantity alone cannot tell you which curve shifted.
- **A versus the non-example:** both show a higher fee. In A, customers want more deliveries at every fee. In the non-example, they order fewer because the fee is higher, while more riders seek work. That is surplus pressure.
- **A second-order effect:** in A, the higher fee draws more riders online. This is movement along supply, not a supply shift.

**When both curves shift.** If A and B happen together, deliveries rise for certain. The fee could rise, fall, or stay the same, depending on which shift is stronger.

---

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> Without using the words "shortage" or "the model says," explain why $4 cannot last in the tomato market when the price is free to move.

> [!check]- Answer & Why  
> At $4, buyers want 80 crates and growers offer 40. Some buyers who go without value a crate above what it would cost a grower to provide one more. Both gain by trading at a higher price, so buyers offer more and growers ask more. A full answer names **who** acts and **why it benefits them**.

> [!question] 2. Discrimination  
> For each, name the curve that shifts, or say "movement along."
>
> 1. Frost destroys part of a coffee crop.
> 2. A theater cuts its ticket price and more people attend.
> 3. A widely believed study says coffee improves memory (coffee market).
> 4. Bakers get cheaper-to-run ovens (bread market).

> [!check]- Answer & Why
>
> 1. **Supply left.** Fewer units are available at each price.
> 2. **Movement along demand.** Only the ticket's own price changed for buyers.
> 3. **Demand right.** Buyers' values rose.
> 4. **Supply right.** The cost of providing bread fell.

> [!question] 3. Novel transfer: a labor market  
> Many cafés hire baristas of similar skill, and wages move freely. A new employer in town offers attractive jobs that many baristas could take.
>
> 1. What happens to the café wage and the number of baristas employed?
> 2. At the same time, a tourism boom makes cafés want more baristas. What can you now say for certain?

> [!check]- Answer & Why  
> Here **workers are sellers** of labor and cafés are buyers.
>
> 1. Working at a café now has a higher opportunity cost. Labor supply shifts left, so the wage rises and café employment falls.
> 2. Labor demand also shifts right. Both changes push the **wage up**. Employment is **uncertain**: the supply shift lowers it and the demand shift raises it.

> [!question] 4. Spiral link: lines and margins  
> A market has $Q_d = 90 - 5P$ and $Q_s = 10P - 30$.
>
> 1. Find the market-clearing price and quantity.
> 2. What are the marginal buyer's willingness to pay and the marginal seller's cost?
> 3. What pressure exists at a price of $10?

> [!check]- Answer & Why
>
> 1. $90 - 5P = 10P - 30$ gives $P = 8$ and $Q = 50$.
> 2. Both are **$8**, because the 50th unit sits where the demand and supply lists meet.
> 3. Buyers want 40 and sellers offer 70. Surplus pressure of 30 pushes the price down.

---

### Retention Anchors

**Primitives**

- **Market-clearing price:** quantity wanted equals quantity offered.
- **Shortage pressure:** wanted exceeds offered, pushing a free price up.
- **Surplus pressure:** offered exceeds wanted, pushing a free price down.
- **Movement versus shift:** own price moves you along a line; other changes to values or costs move the line.

**Causal edges**

- Values up → demand right → price up, quantity up.
- Costs up → supply left → price up, quantity down.
- One curve shifts → price adjusts → the other side moves along its curve.
- Both curves shift → one of price or quantity may be uncertain without sizes.

**Refuted misconceptions**

- ✗ "A higher price shifts demand." ✓ It changes the quantity demanded along the same line.
- ✗ "Competitive sellers charge what they like." ✓ Buyers can leave and rivals can undercut.

**One question to carry forward:** *Whose values or costs changed?*
