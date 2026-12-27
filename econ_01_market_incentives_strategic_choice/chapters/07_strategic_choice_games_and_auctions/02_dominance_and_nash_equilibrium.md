## Dominance and Nash Equilibrium

### Advance Organizer

**Where you are:** In *Two Stalls, One Street*, you used a payoff table to find a stall's **best response**, the choice that earns it the most against one particular choice by its rival.

**The new problem:** Rosa's best price depends on what Ben does, and Ben's depends on what Rosa does. This unit shows how to find a combination of choices where neither has a reason to move.

**Route:** one stall fight → an arrow diagram → a general test → rider bonuses, rent-capped flats and warehouse hiring.

> [!question] Entry Prediction  
> Rosa runs a large juice stall and Ben a small one next door. Each must choose today's price, **Regular** or **Discount**, without seeing the other's choice. Both know the table below, and they cannot make an enforceable deal.
>
> Each cell shows daily profit in dollars: **Rosa first, Ben second**.
>
| Rosa ↓ / Ben → | Regular | Discount |
| --- | --- | --- |
| **Regular** | 90, 70 | 60, 80 |
| **Discount** | 110, 30 | 80, 20 |
>
> Which cell do you expect them to end up in? Write down your reason before opening the answer.

> [!check]- Answer & Why  
> **Rosa Discount, Ben Regular: (110, 30).**
>
> Rosa earns more by discounting if Ben stays Regular (110 rather than 90), and also if Ben discounts (80 rather than 60). Ben can work this out. With Rosa discounting, he earns 30 at Regular and 20 at Discount, so he stays Regular.
>
> If you chose Regular/Regular because 90 + 70 = 160 is the biggest total, notice that Rosa can gain 20 there by changing only her own price.

### Concrete-to-Abstract Model

#### Step 1: Is there a choice that wins either way?

Here a **strategy** simply means one of the choices a player can make, such as Discount.

A **dominant strategy** is a choice that pays *you* strictly more (more, not merely the same) than each of your other choices, **whatever the others do**.

| Player | If the rival picks Regular | If the rival picks Discount | Dominant strategy? |
| --- | --- | --- | --- |
| Rosa | Discount (110 > 90) | Discount (80 > 60) | **Yes: Discount** |
| Ben | Discount (80 > 70) | Regular (30 > 20) | **No** |

Ben has no all-purpose choice. His best response changes with Rosa's price. Because Rosa's does not change, he can predict her first and then answer.

#### Step 2: Who wants to switch?

Now test each cell. Hold one stall's price fixed and ask whether the *other* stall earns more by changing. Each arrow below is a profitable solo switch.

```mermaid
flowchart TD
    A["Rosa Regular, Ben Regular<br/>90, 70 (total 160)"]
    B["Rosa Regular, Ben Discount<br/>60, 80 (total 140)"]
    C["Rosa Discount, Ben Regular<br/>110, 30 (total 140)<br/>STABLE: no arrow leaves"]
    D["Rosa Discount, Ben Discount<br/>80, 20 (total 100)"]
    A -->|"Rosa switches: +20"| C
    A -->|"Ben switches: +10"| B
    B -->|"Rosa switches: +20"| D
    D -->|"Ben switches: +10"| C
```

Every cell except one has a way out. The cell with no outgoing arrow is where the incentives to move stop.

#### Step 3: The general rule

- The **unilateral deviation test**: *unilateral* means one player acting alone, and *deviation* means switching away from the current choice. Freeze everyone else, let one player switch, and compare only that player's payoffs. Repeat for each player.
- A **Nash equilibrium** (named after the mathematician John Nash) is a combination of choices, one per player, where **no player can gain by switching alone**.

In symbols, the starred choices form a Nash equilibrium when, for every player $i$ and every other choice $s_i$ open to that player:

$$
u_i(s_i^*, s_{-i}^*) \ge u_i(s_i, s_{-i}^*)
$$

Here $u_i$ is player $i$'s payoff, $s_i^*$ is that player's choice in the cell being tested, and $s_{-i}^*$ means everyone else's choices, held frozen. With three firms, you freeze two and test the third, then rotate.

**Link between the two ideas:** if every player has a dominant strategy, the cell where they all play it is a Nash equilibrium. A Nash equilibrium does **not** require anyone to have one.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a rider-bonus fight

Two delivery apps each choose a weekly bonus for riders: None, Modest or Big. A bigger bonus pulls riders from the other app but costs money. Payoffs are weekly profit in thousands of dollars, App A first.

**Step 1: Mark App A's best response in each column** with ★. *Why columns?* A column freezes App B's choice, so only A is moving.

**Step 2: Mark App B's best response in each row** with ◆. *Why rows?* A row freezes App A's choice.

| A ↓ / B → | None | Modest | Big |
| --- | --- | --- | --- |
| **None** | 42, 42 | 35, 65◆ | 25★, 55 |
| **Modest** | 65★, 35 | **45★, 45◆** | 20, 30 |
| **Big** | 55, 25◆ | 30, 20 | 10, 10 |

**Step 3: Look for dominance.** A's best response is Modest against None or Modest, but None against Big. So A has no dominant strategy. The payoffs mirror each other, so neither does B.

**Step 4: Find cells with both marks.** Only Modest/Modest has ★ and ◆. *Why both?* One mark means one app is content while the other still wants to move.

**Step 5: Verify.** At (45, 45), with B held at Modest, A would get 35 from None or 30 from Big. Both are lower than 45. The same holds for B. **Modest/Modest is the Nash equilibrium.**

#### Faded example: repairs under a rent cap

A rent cap that holds rent below the market-clearing level leaves a waiting line of tenants. Two landlords, Kim and Lee, choose whether to **Repair** their flats or **Defer** repairs. Repairs cost money but can attract more careful tenants from the line.

| Kim ↓ / Lee → | Repair | Defer |
| --- | --- | --- |
| **Repair** | 40, 30 | 35, 38 |
| **Defer** | 52, 22 | 44, 16 |

> [!question] Complete steps 2 to 4
>
> 1. **Kim (done for you):** Defer beats Repair against Repair (52 > 40) and against Defer (44 > 35). Defer is dominant.
> 2. **Lee:** What is his best response to each of Kim's choices? Is either choice dominant?
> 3. **Prediction:** Which cell is the Nash equilibrium?
> 4. **Verification:** Run the unilateral deviation test on both landlords.

> [!check]- Answer & Why  
> 2. If Kim repairs, Lee defers (38 > 30). If Kim defers, Lee repairs (22 > 16). His best response changes, so he has **no dominant strategy**.  
> 3. Kim will defer, so Lee repairs: **(Defer, Repair) = (52, 22)**.  
> 4. Kim switching alone to Repair falls from 52 to 40. Lee switching alone to Defer falls from 22 to 16. Neither gains.
>
> This cell also has the largest total (74). That is a feature of these numbers, not part of the test. You found it without adding anything across players.

#### Misconception repair: "Equilibrium is the outcome with the largest total"

**This is false.** In the juice-stall table, Regular/Regular has the largest total, 160, but it is not stable. Rosa gains 20 by discounting. The fact that Ben loses 40 does not enter *her* comparison, because his profit is not part of her payoff.

| Question | What you compare |
| --- | --- |
| Which cell has the largest total? | Sum of all payoffs in each cell |
| Is this cell a Nash equilibrium? | Each player's own payoff before and after a solo switch |

Two related traps:

- **"Equilibrium means everyone is happy."** Ben earns 30 in equilibrium and would prefer the 70 at Regular/Regular. He cannot get there by changing only his own price.
- **"Dominant means beating the rival."** It compares your choices with *your other choices*, not your profit with your rival's.

### Exit Check (Production & Transfer)

> [!question] Warehouse hiring  
> Workers have become scarce. Warehouse North chooses a wage. Warehouse South chooses a shift schedule. They choose separately, both know the table, and North's payoff is listed first.
>
| North ↓ / South → | Day shifts | Flexible shifts |
| --- | --- | --- |
| **Low wage** | 45, 70 | 30, 55 |
| **Middle wage** | 62, 45 | 48, 52 |
| **High wage** | 55, 40 | 40, 44 |
>
> 1. Does either warehouse have a dominant strategy?
> 2. Find every Nash equilibrium and verify it.
> 3. A consultant predicts Low wage/Day shifts "because it creates the most total profit." Explain causally why that prediction fails, including how South responds to North's move.

> [!check]- Answer & Why
>
> 1. **North: yes, Middle wage.** Against Day shifts, 62 beats 45 and 55. Against Flexible shifts, 48 beats 30 and 40. **South: no.** It prefers Day shifts when North pays Low (70 > 55), but Flexible shifts when North pays Middle (52 > 45) or High (44 > 40).
> 2. **Middle wage/Flexible shifts (48, 52)** is the only one. North would fall to 30 or 40 by switching alone. South would fall to 45 by switching alone. Every other cell uses a wage other than Middle, where North gains by moving to Middle, or is Middle/Day, where South gains by moving to Flexible.
> 3. Low/Day totals 115, compared with 100 at equilibrium, but North can raise its own profit from 45 to 62 by moving to Middle. That is the first move. Once North pays Middle, South earns 52 from Flexible shifts and 45 from Day shifts, so it changes too. This second-order response leads to (48, 52). The total never enters either warehouse's solo comparison.

### Retention Anchors

**Core primitives**

- **Dominant strategy:** strictly your best choice against everything the others might do.
- **Unilateral deviation test:** freeze the others, move one player, compare that player's own payoffs.
- **Nash equilibrium:** no player passes that test with a gain.

**Causal edges**

- A profitable solo switch exists → that cell is not stable.
- One player has a dominant strategy → predict it first → find the other's best response.
- Every player has a dominant strategy → playing them together is a Nash equilibrium.

**Boundary conditions**

- These examples are one-time choices, made without seeing the other's move and without enforceable deals.
- The test finds stable cells. It does not show that they are fair or have the largest total, or explain how players learn to reach them.
- Lacking a dominant strategy does not mean lacking a best response.
- Check the whole table. Do not stop just because one choice or total looks attractive.
