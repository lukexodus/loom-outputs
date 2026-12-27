## Moving First: Threats and Commitment

### Advance Organizer

**Where you are:** Chapter 7, Strategic Choice. You can already read a payoff table and test it for equilibrium. Now the players move **one after another**, and the later player can see what the earlier one did.

**Two refreshers:**

- **Why rivals show up:** profit attracts new firms, and barriers to entry keep them away.
- **Nash equilibrium:** a pair of plans where neither player gains by changing alone.

**The problem this unit solves:** a firm already in a market (the **incumbent**) warns a would-be newcomer (the **entrant**), "Come in and I'll start a price war." A **price war** means cutting prices sharply to hurt the rival, even though it also cuts your own profit. Should the newcomer believe it?

> [!question] Entry Prediction  
> Rosa owns the only bakery in town. Ben is thinking of opening a second. Rosa announces loudly, "If you open, I will slash prices until you regret it."
>
> Monthly profits, in thousands of dollars:
>
| What happens | Ben | Rosa |
| --- | --- | --- |
| Ben stays out | 0 | 10 |
| Ben opens, Rosa shares the market at normal prices | 3 | 4 |
| Ben opens, Rosa starts a price war | −2 | 1 |
>
> Does Ben open? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Ben opens.** Once his shop exists, Rosa chooses between 4 (share) and 1 (fight). She shares. Ben can work this out in advance, so he expects 3, which beats 0.
>
> If you said "he stays out because a war would cost him money," you checked what the war does to Ben but not whether Rosa would actually choose it.

### Concrete-to-Abstract Model

#### Draw the order of moves

A **game tree** is a branching diagram showing who chooses, in what order, and what each player ends up with. Each branching point is one decision.

```mermaid
flowchart TD
    B{"Ben chooses first"}
    B -->|Stay out| O["Ben 0 · Rosa 10"]
    B ==>|Open| R{"Rosa chooses second"}
    R -->|Price war| F["Ben −2 · Rosa 1"]
    R ==>|Share| S["Ben 3 · Rosa 4"]
```

*Thick arrows show the predicted path.*

**Backward induction** means solving the tree from the last decision to the first:

1. **Go to the last chooser.** Rosa compares 4 with 1 and picks Share.
2. **Cross out what she won't do.** The price-war branch is gone.
3. **Step back.** Ben now compares Open (3) with Stay out (0). He opens.

This is deciding at the margin again, as in "One More Trip." When Rosa's turn arrives, Ben's shop is already there. She compares only what she can still change. Her earlier announcement adds nothing to either option.

#### Why the Nash test is not enough

Write the same story as a table of plans made in advance:

|  | Rosa plans to fight if Ben opens | Rosa plans to share if Ben opens |
| --- | --- | --- |
| **Ben opens** | Ben −2, Rosa 1 | Ben 3, Rosa 4 |
| **Ben stays out** | Ben 0, Rosa 10 | Ben 0, Rosa 10 |

Two cells pass the Nash test: (Open, Share) and **(Stay out, Fight)**.

The second one passes because, if Ben stays out, Rosa's war plan is never used, so changing it gains her nothing. But it works only if Ben believes she would do something that hurts her when the moment came.

A **credible threat** is one the threatener would actually want to carry out when the time comes. Rosa's is not credible. Backward induction removes equilibria that rest on such threats.

> **Invariant:** to judge a threat, go to the moment it must be carried out and compare the threatener's payoffs **there**.

#### Changing what you will want later

Rosa cannot make her threat believable by repeating it. She can make it believable by changing her own payoffs before Ben chooses.

A **commitment** is an action taken in advance, hard to reverse, that limits or changes your own later choice. The aim is to change what the other player does.

Picture an army that lands and burns its own boats. The opposing side now knows these soldiers cannot retreat, so it must expect a hard fight and may choose to avoid one.

<!-- tapestry-visual:start id=ch07.it06.v1 -->
![Left, an army's boats burn on a beach as an opposing commander watches and holds back. Right, a baker stands by a permanent brick oven as a would-be rival looks in and walks away.](Attachments/ch07_it06_v1.jpg)
*Burned boats and a built-in oven: a visible step that cannot be undone changes the rival's forecast.*
<!-- tapestry-visual:end id=ch07.it06.v1 -->

**How the picture maps:** the army is Rosa, the burning boats are money sunk into an oven she cannot resell, and the watching opponent is Ben.

**Where it breaks:** burning boats removes the retreat option. Rosa's oven does **not** remove the option to share. It only helps if it makes fighting pay her more than sharing.

### Worked → Faded Practice + Misconception Repair

#### Worked example: Rosa's oven

Before Ben decides, Rosa may install a large built-in oven. It cannot be resold, and Ben can see it.

- It costs her 2 per month **whatever happens**.
- In a price war she sells far more bread, and the oven saves her 4 in baking costs.
- If she shares the market or has it to herself, the extra oven sits idle.

**Step 1. Recalculate Rosa's payoffs with the oven.** The cost applies to every outcome, and the saving applies only to a war.

| Outcome | Rosa without oven | Rosa with oven |
| --- | --- | --- |
| Ben stays out | 10 | 10 − 2 = **8** |
| Share | 4 | 4 − 2 = **2** |
| Price war | 1 | 1 − 2 + 4 = **3** |

**Step 2. Solve Rosa's last choice.** With the oven, war (3) beats sharing (2). The threat is now credible.

**Step 3. Step back to Ben.** Opening leads to a war and −2. Staying out gives 0. He stays out.

**Step 4. Step back to Rosa's first choice.** With the oven she ends with 8. Without it, Ben opens and she gets 4. She installs it.

**Why it worked:** the 2 is paid in every outcome, so once spent it is a sunk cost and cannot tip the later choice. The **4 saved only during a war** is what flips it.

#### Your turn: Nora's laundromat

Leo is thinking of opening a laundromat near Nora's. Without any investment:

| Outcome | Leo | Nora |
| --- | --- | --- |
| Leo stays out | 0 | 12 |
| Leo opens, Nora shares | 4 | 5 |
| Leo opens, price war | −3 | 2 |

Nora can first install extra built-in washers that cannot be resold and that Leo can see. They cost 3 per month in every outcome and save her 2 during a price war only.

> [!question] Faded Step  
> Step 1 is done for you: with washers, Nora gets **9** if Leo stays out, **2** if she shares, and 2 − 3 + 2 = **1** in a war.
>
> Finish it. What does Nora do if Leo opens? What does Leo do? Should Nora install the washers? How large would the war saving need to be to change the result?

> [!check]- Answer & Why
>
> - **Nora shares**, because 2 beats 1. The threat is still not credible.
> - **Leo opens**, because 4 beats 0.
> - **Nora should not install.** She would get 2 instead of 5. She pays for the washers and deters nobody.
> - **The saving must exceed 3.** War must beat sharing: 2 − 3 + saving > 5 − 3, so saving > 3.
>
> Spending a lot is not the same as committing. The spending must change which later choice is best.

#### Misconception repair: "A loud enough threat will scare them off"

**This is false when carrying out the threat would hurt the threatener and the rival knows it.** Volume changes no payoff. A Rosa who would fight and a Rosa who would not can both shout the same words at no cost, so the words do not separate them.

Talk could be backed by something real. Suppose Ben is unsure whether Rosa enjoys beating rivals so much that she would fight anyway. If he puts that chance at $p$, his chance-weighted profit from opening is:

$$
p(-2) + (1-p)(3) = 3 - 5p
$$

He stays out if $p > 0.6$. What deters him here is his **belief about what Rosa will want**, and it takes evidence to move that belief.

#### Who else is affected?

Rosa's commitment protects her profit by acting as a barrier to entry. Buyers may lose a second bakery and lower prices, and the oven uses resources mainly to keep a rival away. This is why competition authorities may care about some entry-blocking investments. An investment that also lowers everyday costs or improves the product is much harder to judge.

### Exit Check (Production & Transfer)

> [!question] Explain and Apply  
> A city council is voting on a new per-order fee for a delivery platform. The platform announces, "Pass it and we leave."
>
| Outcome | City's benefit score | Platform's profit (millions) |
| --- | --- | --- |
| No fee | 4 | 9 |
| Fee, platform stays | 8 | 5 |
| Fee, platform leaves | 1 | 0 |
>
> 1. Predict the vote and the platform's response. Explain causally why the announcement does or does not matter.
> 2. Before the vote, the platform signs a public, unbreakable contract: it must pay investors 7 million if it operates under any such fee. Solve again.
> 3. Name one change to that contract that would destroy its effect.

> [!check]- Answer & Why  
> **1. The council passes the fee and the platform stays.** After the fee passes, staying earns 5 and leaving earns 0, so the threat is not credible. The council compares 8 (fee, platform stays) with 4 (no fee). The announcement changes neither of the platform's later payoffs.
>
> **2. The council rejects the fee.** Staying now earns 5 − 7 = −2, so leaving (0) is better. The council compares 1 (fee, platform leaves) with 4 (no fee). The platform keeps 9 and never pays the penalty.
>
> Rosa paid for her oven in every outcome. This penalty is paid only if the platform backs down, so a commitment can work without costing anything on the predicted path.
>
> **3. Any one of these:** the platform can cancel it after the vote, the council never learns of it, or the penalty is below 5, which leaves staying better than leaving.

### Retention Anchors

**Core primitives**

- **Game tree:** who moves, in what order, with what payoffs.
- **Backward induction:** solve the last choice first, then step back.
- **Credible threat:** one the threatener will want to carry out when the time comes.
- **Commitment:** an earlier, hard-to-reverse action that changes or limits your later choice.

**Causal chain**

Visible, irreversible action → later payoffs change → later best choice changes → rival's forecast changes → rival's choice changes.

**Boundary conditions**

- A commitment must be **seen**, **hard to undo**, **strong enough** to flip the later choice, and **worth its cost**.
- The predictions here assume a one-time encounter where both players know the payoffs and care about what the numbers show.
- A firm facing many newcomers in turn may fight to build a reputation. One small tree does not capture that.
- If the later chooser gains exactly the same from both options, the tree alone does not settle the prediction.

**One question to carry forward:** "When the time comes, would they really want to do it?"
