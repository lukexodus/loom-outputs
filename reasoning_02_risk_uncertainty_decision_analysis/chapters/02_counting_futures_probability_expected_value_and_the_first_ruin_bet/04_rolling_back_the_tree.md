## Rolling Back the Tree

### Advance Organizer

**Goal.** By the end, you can take a decision tree with several stages, give every choice a value, strike out options that can be safely discarded, and state a complete plan.

**What you already have.**

- **Multiplying along paths, adding across them:** multiply the chances along one path to get that path's chance, then add the chances of separate paths that lead to the same result.
- **Expected value (EV):** multiply each net payoff by its chance and add the products, which gives the long-run average over many plays.

**Link back to Drawing a Decision Tree.** A **decision node** (drawn as a box) is a point where *you choose*. A **chance node** (drawn as a circle) is a point where *something you do not control happens*. A **leaf** is the end of a path and holds its net payoff.

**When this procedure applies.** Use it when you can list the choices, list the outcomes of each chance event, attach chances to those outcomes, and put a number on each leaf.

> [!question] Entry Prediction  
> Ana has a new drink. All amounts are in thousands of pesos.
>
> - **Open a stall now:** success (chance 0.4) earns +100, and failure loses 60.
> - **Run a weekend pop-up (temporary stall) first:** it costs 5. The result is good (chance 0.5) or bad (chance 0.5). She then chooses to open the stall or stop.
> - After a good pop-up, the stall succeeds with chance 0.7. After a bad one, the chance is 0.1.
>
> Opening now offers the biggest prize, +100. Does that make it the best first move? Commit to an answer and a reason.

> [!check]- Answer & Why  
> No. Opening now has an EV of +4. Running the pop-up first has an EV of +21, even though its biggest prize is only +95.
>
> The largest possible payoff is just one leaf. EV also counts how likely that leaf is, and what happens on all the other paths. The pop-up lets Ana stop after bad news and lose 5 instead of risking a loss of 65.

### Conceptual Why + Worked Example

#### Why work backwards?

The value of an early choice depends on what you will do later. You cannot value "run the pop-up" until you know whether you would open after a good result or a bad one.

So you start at the leaves and move toward the first choice (the **root**). This is the **fold-back procedure**, also called rolling back the tree:

1. **At a chance node,** take the probability-weighted average of its branches. You cannot pick the outcome, so every outcome counts according to its chance.
2. **At a decision node,** keep the branch with the highest value and strike out the rest. You *can* pick, so you never average your own choices.
3. **Carry the value back** one level and repeat until you reach the root.

This gives you the **expected value of each choice**: the value of everything that follows that choice, assuming you choose best at every later decision node.

#### The tree

A franchise company also offers Ana a kiosk deal. It sells the same drink, so it succeeds or fails on exactly the same event as her own stall. It pays +90 on success and loses 60 on failure.

```mermaid
flowchart LR
    R["DECISION 1: first move"]
    R -->|"Open stall now"| S(("Result"))
    R -->|"Kiosk deal"| K(("Result"))
    R -->|"Pop-up first"| P(("Pop-up"))
    R -->|"Do nothing"| N(["0"])
    S -->|"success 0.4"| S1(["+100"])
    S -->|"failure 0.6"| S2(["-60"])
    K -->|"success 0.4"| K1(["+90"])
    K -->|"failure 0.6"| K2(["-60"])
    P -->|"good 0.5"| G["DECISION 2a"]
    P -->|"bad 0.5"| B["DECISION 2b"]
    G -->|"Open"| GO(("Result"))
    G -->|"Stop"| GS(["-5"])
    GO -->|"success 0.7"| GO1(["+95"])
    GO -->|"failure 0.3"| GO2(["-65"])
    B -->|"Open"| BO(("Result"))
    B -->|"Stop"| BS(["-5"])
    BO -->|"success 0.1"| BO1(["+95"])
    BO -->|"failure 0.9"| BO2(["-65"])
```

#### Step 0: Check that every leaf is net

On the pop-up paths, the 5 is already subtracted: +100 becomes +95, −60 becomes −65, and stopping is −5.

*Why:* each leaf must hold the whole result of its path. Once the cost is in the leaves, **never subtract it again**.

#### Step 1: Strike dominated options

An option is **dominated** when another option does at least as well in every case and better in at least one.

| Case (same event for both) | Own stall | Kiosk |
| --- | --- | --- |
| Success | **+100** | +90 |
| Failure | −60 | −60 |

The own stall beats the kiosk on success and matches it on failure, so strike the kiosk.

*Why this is safe:* both options face the same cases with the same chances. No set of chances can give the kiosk a higher average. You did not even need to know that success has chance 0.4.

If two options match in *every* case, they are tied, and you can keep either one.

#### Step 2: Value the deepest chance nodes

Open after a **good** pop-up:

$$
0.7(95) + 0.3(-65) = 66.5 - 19.5 = 47
$$

Open after a **bad** pop-up:

$$
0.1(95) + 0.9(-65) = 9.5 - 58.5 = -49
$$

*Why these come first:* nothing further to the right of them needs deciding.

#### Step 3: Choose at the later decision nodes

| Situation | Open | Stop | Keep |
| --- | --- | --- | --- |
| Good pop-up | **+47** | −5 | Open, value +47 |
| Bad pop-up | −49 | **−5** | Stop, value −5 |

*Why no averaging:* Ana will see the pop-up result before she chooses, and she controls the choice.

#### Step 4: Fold back to the root

The pop-up result is a chance event, so average the two **kept** values:

$$
0.5(47) + 0.5(-5) = 23.5 - 2.5 = 21
$$

Opening now:

$$
0.4(100) + 0.6(-60) = 40 - 36 = 4
$$

| First move | Expected value | Largest possible payoff |
| --- | --- | --- |
| Open stall now | +4 | **+100** |
| Kiosk deal | struck (dominated) | +90 |
| **Pop-up first** | **+21** | +95 |
| Do nothing | 0 | 0 |

**The full plan:** run the pop-up, open if it goes well, and stop if it goes badly. A fold-back gives an instruction for every later situation, not only a first move.

#### Step 5: Check by following the paths

| Result under the plan | Path chance | Payoff | Chance × payoff |
| --- | --- | --- | --- |
| Good pop-up, success | 0.5 × 0.7 = 0.35 | +95 | +33.25 |
| Good pop-up, failure | 0.5 × 0.3 = 0.15 | −65 | −9.75 |
| Bad pop-up, stop | 0.50 | −5 | −2.50 |
| **Total** | 1.00 |  | **+21.00** |

**Link back to Good Decision, Bad Outcome.** The best plan still loses money with chance $0.15 + 0.50 = 0.65$. A loss would not show that the choice was poor. Also, Ana can never receive +21 in one try: she gets +95, −65, or −5. The EV is an average over many plays, not a forecast of her one result.

### Faded Example

A software team measures net payoff in engineer-days (days saved minus days spent).

- **Patch the old system:** a sure +20.
- **Rebuild now, in-house:** +90 if it succeeds, −30 if it fails. The success chance is 0.58.
- **Rebuild now, by contractor:** the same design and the same success or failure event, paying +80 or −30.
- **Test first,** at a cost of 4 days. The test passes (chance 0.6) or fails (chance 0.4). Then the team rebuilds in-house or patches. Rebuilding succeeds with chance 0.8 after a pass and 0.25 after a fail.

**Step A (done).** Net the leaves after testing: success $90 - 4 = 86$, failure $-30 - 4 = -34$, patch $20 - 4 = 16$.

**Step B (done).** Rebuild after a pass: $0.8(86) + 0.2(-34) = 62$. This beats patching (16), so rebuild.

> [!question] Fill the missing steps
>
> - **C.** Which option is dominated, and by what?
> - **D.** After a failed test, what is rebuilding worth, and what do you keep?
> - **E.** What is "test first" worth?
> - **F.** What is "rebuild now, in-house" worth?
> - **G.** State the full plan.

> [!check]- Answer & Why  
> **C.** The contractor rebuild is dominated by the in-house rebuild: 80 is worse than 90 on success, and −30 matches on failure.
>
> **D.** $0.25(86) + 0.75(-34) = 21.5 - 25.5 = -4$. Keep **patch** (+16), because at a decision node you take the higher value.
>
> **E.** $0.6(62) + 0.4(16) = 37.2 + 6.4 = 43.6$. The test result is chance, so you average the values you kept.
>
> **F.** $0.58(90) + 0.42(-30) = 52.2 - 12.6 = 39.6$.
>
> **G.** Test first (43.6 beats 39.6 and 20). Rebuild if it passes, and patch if it fails. The biggest leaf, +90, belongs to a choice that did not win.

### Boundary Conditions & Failure Modes

#### 1. Your choice changes the chances

Comparing case by case only works when the chances of the cases do not depend on which option you pick. Consider this table of how much you value each result:

| Option | Pass | Fail | Chance of passing |
| --- | --- | --- | --- |
| Study | 100 | 0 | 0.9 |
| Go out | 110 | 10 | 0.4 |

"Go out" looks better in both columns. But the values are $0.9(100) = 90$ for studying and $0.4(110) + 0.6(10) = 50$ for going out. Passing **depends** on the choice, so the dominance shortcut is invalid. Fold back using each option's own chances.

#### 2. A case is missing

"Beats it in every case" means every case *you listed*. Suppose a supplier collapse is possible, and the franchise company would cover the kiosk's losses. The kiosk would then do better in one case and would no longer be dominated. A rare, severe case left off the tree can change both dominance and EV.

#### 3. The later choice needs information you will not have

A decision node may use only what is known at that point. "Open the stall if it is going to succeed" is not a choice Ana can make. She can respond to the pop-up result, not to the future.

#### 4. One bad leaf may matter more than the average

EV does not show whether you could cope with the worst result. If losing 65 would leave Ana unable to pay rent, report that alongside the EV.

#### 5. The inputs are doubtful

Fold-back is exact arithmetic on your inputs. A chance of 0.7 may be only a degree of belief, and feeling sure about it does not make it accurate. Under deep uncertainty, where chances have no good basis, a value such as +21 can look far more precise than it is.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A game studio measures net payoff in millions of pesos.
>
> - **Launch now:** a hit (chance 0.3) earns +200, and a flop loses 50.
> - **Co-publishing deal:** the same hit or flop event, paying +150 or −50.
> - **Sell the idea:** a sure +28.
> - **Release a demo first,** at a cost of 10. It is popular (chance 0.4) or unpopular (chance 0.6). The studio then launches or cancels. A launch is a hit with chance 0.6 after a popular demo and 0.1 after an unpopular one. Cancelling earns nothing and loses nothing beyond the demo cost.
>
> Strike any dominated option, value every remaining choice, and state the full plan.

> [!check]- Answer & Why  
> **Dominance:** strike the co-publishing deal. Launching now does better on a hit and the same on a flop.
>
> **Net leaves after the demo:** hit +190, flop −60, cancel −10.
>
> **Popular demo:** launching is $0.6(190) + 0.4(-60) = 90$, which beats −10. Launch.
>
> **Unpopular demo:** launching is $0.1(190) + 0.9(-60) = -35$, which is worse than −10. Cancel.
>
> **Demo first:** $0.4(90) + 0.6(-10) = 30$.
>
> **Launch now:** $0.3(200) + 0.7(-50) = 25$.
>
> **Sell:** 28.
>
> **Plan:** release the demo, launch if it is popular, and cancel if it is not. Its EV of 30 beats 28 and 25. "Launch now" has the largest prize but ranks last of the three. The winning plan still ends in a loss with chance $0.4(0.4) + 0.6 = 0.76$, so that risk belongs in the recommendation.

> [!question] Transfer: audit a policy memo  
> A city office is protecting a market for one wet season. Net payoffs are in millions of pesos.
>
| Option | Dry (0.7) | Moderate flood (0.2) | Severe flood (0.1) |
| --- | --- | --- | --- |
| Do nothing | 0 | −20 | −100 |
| Sandbags | −2 | −14 | −92 |
| Pumps | −8 | −10 | −50 |
| Rented barriers | −9 | −14 | −60 |
| Flood wall | −25 | −25 | −30 |
>
> 1. The memo says: "Do nothing, since it has the best possible result." Evaluate this and find the best option in the table.
> 2. A new option, **clearing the drains,** pays −6, −26, and −106 in the three cases. It changes the chances to 0.85 dry, 0.12 moderate, and 0.03 severe. An analyst says, "Strike it, because doing nothing is better in every column." Is the analyst right?

> [!check]- Answer & Why  
> **1.** First, rented barriers are dominated by pumps, which do better in all three cases.
>
| Option | Expected value |
| --- | --- |
| Do nothing | −14.0 |
| Sandbags | −13.4 |
| **Pumps** | **−12.6** |
| Flood wall | −25.5 |
>
> The memo is wrong. Doing nothing has the best single result (0), but pumps have the higher EV. The memo looked at one column and ignored the losses and their chances. All values are negative, so "best" means the smallest expected loss.
>
> **2.** The analyst is wrong. Clearing the drains changes the flood chances, so comparing column by column is invalid. Using its own chances:
>
> $$
> 0.85(-6) + 0.12(-26) + 0.03(-106) = -5.10 - 3.12 - 3.18 = -11.4
> $$
>
> This beats pumps (−12.6), so it is now the best option by EV. The office should also check how well the new chances are supported, and report that a severe flood would still cost 106.

### Retention Anchors

**Decision triggers**

- A choice comes after a chance event: fold back from the leaves.
- Two options face the same cases: check for dominance first.
- An option changes the chances: skip the column comparison and calculate its EV with its own chances.

**Invariants (always true)**

- **Circles average, boxes choose.**
- Every leaf is a net payoff, so each cost is counted exactly once.
- Chances leaving one circle add to 1.
- A dominated option never has a higher EV than the option that dominates it, provided the choice does not change the chances.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "Biggest prize means best option" | Weigh every leaf by its chance. |
| Averaging the branches of a box | Keep the best one. |
| Averaging options you would reject later | Carry back only the kept value. |
| Subtracting a cost twice | Put it in the leaves once. |
| "EV is what I will get" | It is a long-run average. One play gives one leaf. |
| "The calculation is exact, so the answer is reliable" | It is only as good as the cases, chances, and payoffs. |
