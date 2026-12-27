## Coordination and Standoffs

### Advance Organizer

You already know two tools:

- **Dominance:** a choice that is best for you whatever the other side does.
- **Nash equilibrium:** an outcome where nobody can gain by changing only their own choice.

You also met **network effects**: a product becomes more useful to each user as more people use it.

This unit covers the situation those tools leave open. **What if a game has two or more equilibria?** The payoff table then shows which outcomes can *last*, but not which one will *happen*. You need this to reason about technical standards, new platforms, rival firms fighting over a small market, and regulations that pick a winner.

> [!question] Entry Prediction  
> Stall owners and office workers near a market need to use the same payment app to trade. Everyone already uses **OldPay**. A new app, **SwiftPay**, has lower fees, and both groups would earn more if both used it. Each group knows this.
>
> Will the market move to SwiftPay by itself? Lock in **yes**, **no**, or **not necessarily**, with one reason.

> [!check]- Answer & Why  
> **Not necessarily.** A group that switches *alone* cannot trade with the other group. Each may prefer SwiftPay and still stay on OldPay, because OldPay is the best choice while the other side is on it.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete scene

Treat all stall owners as one player and all workers as another. This is a simplification, but it keeps the logic visible.

A **payoff** is what a player gets from an outcome, here the weekly gain. In each cell, the **first number belongs to the sellers** and the **second to the buyers**.

| Sellers ↓ / Buyers → | SwiftPay | OldPay |
| --- | --- | --- |
| **SwiftPay** | 5, 5 | 0, 0 |
| **OldPay** | 0, 0 | 3, 3 |

#### Step 2: Worked example, testing every cell

Use the **unilateral deviation test**: move one player, hold the other still, and see whether the mover gains.

| Cell (sellers, buyers) | Test | Why it matters | Equilibrium? |
| --- | --- | --- | --- |
| Swift, Swift | Either side moving to OldPay drops from 5 to 0 | Leaving means losing your trading partner | **Yes** |
| Swift, Old | Sellers moving to OldPay rise from 0 to 3 | A mismatch gives someone a reason to move | No |
| Old, Swift | Sellers moving to SwiftPay rise from 0 to 5 | Same reason | No |
| Old, Old | Either side moving to SwiftPay drops from 3 to 0 | The better app is useless without the other side | **Yes** |

There are **two** equilibria. One is better for both players, and the worse one is just as stable against a lone mover.

This is a **coordination game**: each player does best by matching the other. Having more than one stable outcome is called **multiple equilibria**.

#### Step 3: What tips it?

Suppose sellers think there is only a 20% chance that buyers will use SwiftPay. Take the chance-weighted average of each choice:

- SwiftPay: $0.2 \times 5 = 1.0$
- OldPay: $0.8 \times 3 = 2.4$

Sellers stay with OldPay. Now suppose they think the chance is 80%:

- SwiftPay: $0.8 \times 5 = 4.0$
- OldPay: $0.2 \times 3 = 0.6$

Sellers switch. **The payoffs never changed. Only the expectation did.**

```mermaid
flowchart LR
    A["I expect others to pick option X"] --> B["My best response is X"]
    B --> C["Others see more people using X"]
    C --> A
```

This loop is why an expectation can make itself come true.

#### Step 4: The abstract rule

> When several outcomes each pass the deviation test, payoffs alone do not select one. Something that shapes **what each player expects the other to do** selects it.

| Selector | How it works | Example |
| --- | --- | --- |
| **History** | People expect what already happens | OldPay is already installed |
| **Rule or standard** | An authority tells everyone which one to expect | Sweden moved all traffic from the left side to the right in 1967 |
| **Focal point** | One option stands out, so people guess others will pick it | Two friends who lost contact both go to the main entrance |
| **Communication** | Players agree on one | Both groups announce a switch date |
| **An irreversible first move** | One side acts visibly and cannot undo it | A large buyer scraps its OldPay terminals |

A **focal point** is an outcome that players pick because it is obvious to *both of them*, even without talking. Obvious does not mean best. It depends on shared background, so strangers from different places may not see the same one.

### First-Principles Mechanism & Misconceptions

#### Why can a bad outcome hold?

Your best choice depends on what the other player does, and theirs depends on what you do. Improving from (3, 3) to (5, 5) requires **both** to move. The deviation test only asks whether **one** player gains by moving.

#### The second kind: the game of chicken

Two ride-hailing platforms enter the same city. Each either **Pushes** (pays costly driver bonuses to take over) or **Yields** (pays normal bonuses).

| Platform A ↓ / Platform B → | Push | Yield |
| --- | --- | --- |
| **Push** | −2, −2 | 5, 1 |
| **Yield** | 1, 5 | 3, 3 |

A **game of chicken** is a standoff where each side wants to be the one that pushes while the other yields, and both pushing is the worst result. The name comes from drivers heading toward each other, each hoping the other swerves.

> [!question] Faded Example  
> Two cells are done for you, one fully and one halfway. Finish the table.
>
| Cell (A, B) | Test | Equilibrium? |
| --- | --- | --- |
| Push, Push | A moving to Yield rises from −2 to 1 | No |
| Yield, Yield | A moving to Push goes from 3 to ___ | ___ |
| Push, Yield | ___ | ___ |
| Yield, Push | ___ | ___ |

> [!check]- Answer & Why
>
| Cell (A, B) | Test | Equilibrium? |
| --- | --- | --- |
| Yield, Yield | A rises from 3 to 5 | **No**: restraint by your rival makes pushing pay |
| Push, Yield | A moving to Yield drops from 5 to 3. B moving to Push drops from 1 to −2 | **Yes** |
| Yield, Push | A moving to Push drops from 1 to −2. B moving to Yield drops from 5 to 3 | **Yes** |
>
> Both equilibria are **lopsided**. The fair-looking outcome (3, 3) does not hold. You must test both players in a cell before calling it an equilibrium.

<!-- tapestry-visual:start id=ch07.it04.v1 -->
![A one-lane bridge with one truck crossing and another waiting in a side bay.](Attachments/ch07_it04_v1.jpg)
*One crosses and one waits, but the picture does not say which.*
<!-- tapestry-visual:end id=ch07.it04.v1 -->

In the picture, the **bridge** stands for a market with room for only one aggressive firm, the **trucks** are the firms, and the **waiting bay** is yielding. The analogy breaks in one way: drivers can see each other and adjust, while our platforms choose without seeing the other's choice.

**What selects in chicken?** The same kinds of forces, but now the players **disagree** about which equilibrium they want:

- An established platform may be expected to keep pushing (history).
- A regulator may license only one firm to run bonuses (rule).
- One firm may sign bonus contracts it cannot cancel, visibly removing its own option to yield (irreversible first move).

Merely *saying* "we will never back down" costs nothing and ties no one's hands. If both believe the other will give way, both push and land on (−2, −2). Equilibrium tells you what is stable, not what must happen.

#### Misconception 1: "Every game has exactly one equilibrium"

> [!question] Predict  
> A student finds that (SwiftPay, SwiftPay) passes the deviation test and stops there. What is the risk?

> [!check]- Answer & Why  
> **Refute:** (OldPay, OldPay) also passes. The student would miss the outcome the market is currently stuck in.
>
> **Repair:** Finding one equilibrium says nothing about the others. Test **every cell**. The number of equilibria is something you count, never assume.

#### Misconception 2: "Players will naturally land on the best equilibrium"

> [!question] Predict  
> Both groups are fully informed and know SwiftPay gives (5, 5). Is knowledge enough to get them there?

> [!check]- Answer & Why  
> **Refute:** No. Knowing that (5, 5) exists does not tell sellers that buyers will move. If they doubt it, OldPay is their sensible choice.
>
> **Repair:** Ask two separate questions. Which outcomes are stable? What would make each side *expect* the other to move? "Best for everyone" answers neither one on its own.

#### Boundary conditions and second-order effects

- **A mandate can end a mismatch and create a new problem.** First-order effect: everyone uses SwiftPay. Second-order effect: its owner now faces users with nowhere else to go and may raise fees.
- **A mandate can pick the worse option.** Network effects and switching costs then help keep it in place.
- **The payoffs cover only the players in the table.** An outcome that suits two firms may still harm buyers or drivers.

### Contrasting Cases

| Feature | Coordination | Chicken | **Non-example:** prisoner's dilemma |
| --- | --- | --- | --- |
| Scene | Choosing which side of the road to drive on | Two trucks, one-lane bridge | Two rival sellers deciding whether to run costly ads |
| If the other picks X, you want to | Pick the **same** | Do the **opposite** | Ignore X and use your dominant choice |
| Equilibria here | Two matching outcomes | Two lopsided outcomes | **One** |
| Main problem | Agreeing on which one | Deciding **who gives way** | Private interest defeats joint interest |
| Typical fix | A signal, rule or standard | A rule or an irreversible move that assigns roles | **Change the payoffs** |

The prisoner's dilemma can *feel* like a standoff because both sides end up fighting. But there is nothing to select: each player has a dominant strategy. Announcing "let's both cooperate" does not help, since each still gains by breaking the agreement.

**Quick diagnostic:** ask, "If the other side turns aggressive, do I do better by fighting or by giving way?" Giving way points to chicken. Fighting, when you would *also* fight a peaceful rival, points to a dominant strategy.

### Exit Check (Unassisted Production)

Write each answer before opening it.

> [!question] 1. Mechanism recall  
> Without looking back, explain in two or three sentences why an outcome that everyone dislikes compared with another can still persist.

> [!check]- Answer & Why  
> In a coordination game, each player's best choice is to match the other. At the worse matching outcome, a player who switches alone creates a mismatch and loses. Reaching the better outcome needs both to expect the other to move.
>
> A complete answer mentions **lone switching** and **expectations**.

> [!question] 2. Discrimination  
> Classify each game and list its equilibria. Payoffs are (first player, second player).
>
| Game | Both choose first option | First only chooses first option | Second only chooses first option | Both choose second option |
| --- | --- | --- | --- | --- |
| **X:** Advertise / Don't | 2, 2 | 7, 1 | 1, 7 | 5, 5 |
| **Y:** Saturday / Sunday market | 6, 6 | 1, 1 | 1, 1 | 4, 4 |
| **Z:** Build big plant / Wait | −3, −3 | 9, 1 | 1, 9 | 4, 4 |

> [!check]- Answer & Why
>
> - **X is a prisoner's dilemma.** Advertising is dominant (2 beats 1, and 7 beats 5). The only equilibrium is (Advertise, Advertise).
> - **Y is a coordination game.** The equilibria are (Saturday, Saturday) and (Sunday, Sunday), because matching beats mismatching.
> - **Z is chicken.** The equilibria are (Build, Wait) and (Wait, Build). If the rival builds, waiting (1) beats building (−3). If the rival waits, building (9) beats waiting (4).

> [!question] 3. Novel transfer: regulation and rivalry  
> Two device makers choose a charging plug. A regulator is considering a single required plug.
>
| Maker A ↓ / Maker B → | Plug A | Plug B |
| --- | --- | --- |
| **Plug A** | 8, 5 | 3, 3 |
| **Plug B** | 0, 0 | 5, 8 |
>
> (a) Find the equilibria. (b) What conflict remains? (c) Predict the effect of requiring Plug A, including one second-order effect.

> [!check]- Answer & Why  
> **(a)** (A, A) and (B, B). In each, a lone switch lowers the switcher's payoff. In the other two cells, someone gains by switching to match.
>
> **(b)** Both want a shared plug, but each prefers **its own**. This is still a coordination game, with a fight over which equilibrium.
>
> **(c)** The rule selects (A, A), giving 8 and 5. Possible second-order effects: Maker A gains an advantage it may use to charge licensing fees, both firms may spend money lobbying over which plug is chosen, or a better future plug may be slower to arrive.

> [!question] 4. Spiral link: platforms  
> A new two-sided marketplace needs sellers and buyers.
>
| Sellers ↓ / Buyers → | Join | Stay out |
| --- | --- | --- |
| **Join** | 4, 4 | −2, 0 |
| **Stay out** | 0, −2 | 0, 0 |
>
> (a) Find the equilibria. (b) The platform pays sellers 3 whenever they join. What happens now, and why?

> [!check]- Answer & Why  
> **(a)** (Join, Join) and (Stay out, Stay out). The second is the "no one comes because no one is there" trap.
>
> **(b)** Sellers now get 7 if buyers join and 1 if they do not. Both beat 0, so joining is **dominant** for sellers. Buyers, expecting sellers, get 4 by joining instead of 0. Only (Join, Join) remains.
>
> This **cross-side subsidy** works by changing payoffs, which removes the bad equilibrium. The platform must recover the cost later, perhaps through fees once switching has become costly.

### Retention Anchors

**Primitives**

- **Multiple equilibria:** more than one outcome passes the deviation test.
- **Coordination game:** each side wants to match.
- **Focal point:** an option that stands out to both sides.
- **Game of chicken:** each side wants the other to give way, and both pushing is worst.

**Causal edges**

- Expectation → best response → observed behavior → stronger expectation.
- History, rules, focal points, communication and irreversible moves → expectations → which equilibrium occurs.
- Network effects and switching costs → a worse standard can last.

**Refuted**

- ✗ "A game has exactly one equilibrium." ✓ Test every cell and count.
- ✗ "Players will find the best one." ✓ Better is not the same as expected.
- ✗ "Every standoff is a prisoner's dilemma." ✓ Check whether you would yield to an aggressive rival.
