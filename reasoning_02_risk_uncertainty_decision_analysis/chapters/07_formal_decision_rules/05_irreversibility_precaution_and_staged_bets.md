## Irreversibility, Precaution and Staged Bets

### Advance Organizer

So far in this chapter you have **chosen among** options using expected value, expected utility, the value of information, maximin and minimax regret. This unit adds another move: **redesign the option itself**.

The problem it solves is a bet that looks good on average but can finish you if it goes wrong.

| Refresher | One sentence |
| --- | --- |
| Ruin and repeated exposure | A loss that ends your ability to keep playing can't be averaged back, and over $n$ independent exposures with ruin chance $p$ each, you survive with probability $(1-p)^n$. |
| What fattens a tail | Correlated failure, cascades and multiplicative growth make huge outcomes far more common than a bell curve suggests. |
| Choosing without trustworthy odds | When you can't trust the probabilities, you can still compare choices by their worst case or their largest regret. |

> [!question] Entry Prediction  
> Mara owns a food shop and has $100,000 in business savings. She can spend all of it building a second branch. She judges a 0.6 chance that demand is strong (she gains $200,000) and a 0.4 chance it is weak (she loses the $100,000, and her business closes).
>
> Would you take this bet? If not, what would you change about it? Write down both answers.

> [!check]- Answer & Why  
> The expected value is $0.6 \times 200{,}000 - 0.4 \times 100{,}000 = 80{,}000$, which is positive. But 4 paths in 10 close her business, with no money left to try again.
>
> A good answer keeps the chance to open a branch and removes the path that finishes her. "Take it" ignores ruin. "Refuse it" throws away the whole opportunity. This unit builds the third answer.

### Intuition to Formalism (Concreteness Fading)

#### Two doors

Picture walking through a door that clicks shut and locks behind you. Now picture a door that swings both ways: you step through, look around, and can step back.

<!-- tapestry-visual:start id=ch07.it05.v1 -->
![Left: a walker is locked past a closed one-way door with its latch engaged. Right: a walker stands past a swinging two-way door and can walk back.](Attachments/ch07_it05_v1.jpg)
*A one-way door commits you before you see what is beyond it; a two-way door lets you look first and return.*
<!-- tapestry-visual:end id=ch07.it05.v1 -->

The **one-way door** is a commitment you can't take back. The **latch that locks behind** is what makes it so: money spent, a building demolished, the only copy of a file erased. The **two-way door** is a trial step, and the **way back** is what you keep if the news is bad.

The analogy breaks in three places. Real reversibility comes in degrees, since going back usually costs something. Real doors rarely show which kind they are until you check the contract or the physics. And a one-way door is not automatically a bad one.

An **irreversible harm** is a loss that can't be undone, or only at such cost or delay that for this decision it may as well be permanent. Every absorbing state is an irreversible harm. The reverse is not true: losing a historic building is permanent even though life in the town goes on.

#### Worked example: four plans for Mara

Mara can run a small trial stall first, called a **pilot**. It passes with probability 0.9 if demand is strong, and 0.2 if demand is weak. All payoffs below are totals, counted from today.

| Plan | What she does | Strong demand | Weak demand |
| --- | --- | --- | --- |
| **A: all-in** | Build now for $100,000 | +$200,000 | −$100,000 |
| **B: pilot, then build** | $10,000 pilot; if it passes, spend the other $90,000 building | +$180,000 (opens later) | −$100,000 if pilot passes |
| **C: pilot, then lease** | $10,000 pilot; if it passes, spend $40,000 fitting out a rented site she can leave | +$150,000 (rent eats margin) | −$50,000 if pilot passes |
| **D: don't open** | Keep the single shop | $0 | $0 |

In B and C, a failed pilot means she stops and is down $10,000. Plan C's contract has an **exit clause** (a written right to leave at a known cost), so $50,000 is the most she can lose.

**Step 1: find the path probabilities.** Multiply along each path, because the pilot result depends on demand.

| Path | Probability |
| --- | --- |
| Strong, pilot passes | $0.6 \times 0.9 = 0.54$ |
| Strong, pilot fails | $0.6 \times 0.1 = 0.06$ |
| Weak, pilot passes (false alarm of success) | $0.4 \times 0.2 = 0.08$ |
| Weak, pilot fails | $0.4 \times 0.8 = 0.32$ |

The four add to 1, so every case is covered exactly once.

**Step 2: check that the pilot can change her action.** Prior odds of strong demand are $0.6/0.4 = 1.5$. A pass has likelihood ratio $0.9/0.2 = 4.5$, giving posterior odds $6.75$, or a probability of about $0.87$. A fail drops the probability to $0.06/0.38 \approx 0.16$. At 0.87 she should go on, and at 0.16 she does better by stopping. A trial that could not change her action would be money spent for nothing.

**Step 3: fold back.**

$$
EV_B = 0.54(180{,}000) - 0.08(100{,}000) - 0.38(10{,}000) = 85{,}400
$$

$$
EV_C = 0.54(150{,}000) - 0.08(50{,}000) - 0.38(10{,}000) = 73{,}200
$$

**Step 4: read more than the average.**

| Plan | Expected value | Worst loss | Chance of ruin | Best gain |
| --- | --- | --- | --- | --- |
| A | $80,000 | $100,000 | 0.40 | $200,000 |
| B | $85,400 | $100,000 | 0.08 | $180,000 |
| C | $73,200 | $50,000 | **0** | $150,000 |
| D | $0 | $0 | 0 | $0 |

**Step 5: choose, and say why.** Assume Mara's original shop can survive a $50,000 loss. She picks C. B has the highest average, but one misleading pilot still finishes her. C gives up $12,200 of expected value compared with B, and in exchange no path in the tree closes the business.

```mermaid
flowchart LR
    S["Start plan C: pay $10,000 pilot"] --> P(("Pilot result"))
    P -->|"fail 0.38"| X["Stop: -$10,000"]
    P -->|"pass 0.62"| G["Gate: fit out leased site"]
    G --> W(("Demand"))
    W -->|"strong 0.87"| U["+$150,000"]
    W -->|"weak 0.13"| L["Leave by exit clause: -$50,000"]
```

#### The abstract rule

Plan C uses two tools.

- **Staged commitment:** split a large, hard-to-undo commitment into steps, with a **gate** after each one, meaning a planned point where you continue or stop based on what you learned.
- **Capped downside with open upside:** arrange the deal so your greatest possible loss (the *downside*) is fixed at a survivable level, while large gains (the *upside*) remain reachable.

The invariant, a rule that holds across cases, is:

1. No path may end in a harm you can't recover from.
2. Among designs that pass rule 1, keep as much upside as you can.
3. Take cheap, reversible steps to learn before expensive, irreversible ones.

In symbols, rule 1 requires $L_{max} < S$, where $L_{max}$ is the largest loss on any path and $S$ is the largest loss you can recover from. Notice that no probability appears in that line.

#### Your turn (faded example)

Ben has $20,000 in savings. He could switch his whole farm to a new crop: with probability 0.7 it suits his land (+$30,000), otherwise he loses all $20,000.

His staged design is a $2,000 trial plot, which passes with probability 0.9 if the crop suits the land and 0.2 if it doesn't. After a pass he converts **half** the farm: +$20,000 if it suits, −$10,000 total if not. After a fail he stops at −$2,000.

> [!question] Faded step 1  
> What are the expected value and chance of ruin for switching the whole farm?

> [!check]- Answer & Why  
> $0.7(30{,}000) - 0.3(20{,}000) = 15{,}000$. Ruin chance is 0.3, because the bad branch takes all his savings. The positive average does not remove that branch.

> [!question] Faded step 2  
> Give the probabilities of "suits and passes", "doesn't suit but passes" and "trial fails".

> [!check]- Answer & Why  
> $0.7 \times 0.9 = 0.63$, then $0.3 \times 0.2 = 0.06$, then $1 - 0.63 - 0.06 = 0.31$. Multiply along each path. "Fails" collects both ways of failing, since the payoff is the same.

> [!question] Faded step 3  
> Find the staged plan's expected value, worst loss and chance of ruin. What share of the all-in expected value does it keep?

> [!check]- Answer & Why  
> $0.63(20{,}000) - 0.06(10{,}000) - 0.31(2{,}000) = 11{,}380$. Worst loss is $10,000 and ruin chance is 0. It keeps $11{,}380 / 15{,}000 \approx 76\%$ of the average. The missing 24% is the price of making every path survivable.

### First-Principles Mechanism & Misconceptions

#### Why the design works

- **Little is exposed when you know least.** The first step risks $10,000, not $100,000.
- **Information arrives before the big step.** This is imperfect information with decision relevance: it can change what you do.
- **The cap comes from the structure, not the forecast.** A contract limits the loss whether or not your probability is right.

Suppose Mara's 0.6 was far too hopeful and the true figure is 0.2:

| Plan | EV at 0.6 | EV at 0.2 | Worst loss at either |
| --- | --- | --- | --- |
| A | $80,000 | −$40,000 | $100,000 |
| B | $85,400 | $9,800 | $100,000 |
| C | $73,200 | $12,400 | $50,000 |

The averages move a lot. The worst losses don't move at all. That matters most with fat tails, where the largest cases dominate and past data may not show them. A real cap means you don't need to estimate how bad the tail gets for **your own loss**.

#### Misconception: "Precaution always means doing nothing"

**Precaution** means acting before you are certain, to keep away a serious harm that you could not undo.

**Predict:** Maximin picks the option with the best worst case. Which of Mara's four plans does it pick?

**Refute:** It picks D, since a worst case of $0 beats −$50,000. Applied blindly, it rejects nearly any action that can lose something, and here it gives up $73,200 in expected value to avoid a loss she can survive.

Doing nothing can also *be* the irreversible path. If the only copy of a town's records sits on an ageing drive, waiting for proof that it will fail risks permanent loss. Precaution says copy it now.

**Repair:** Precaution means **removing unrecoverable paths**. That may call for acting, staging, capping or, sometimes, refusing. The 1992 Rio Declaration's Principle 15 takes a similar line for the environment: where serious or irreversible damage threatens, lack of full certainty should not postpone cost-effective prevention. Stronger versions, which demand proof of safety before anything proceeds, are disputed because blocking action can also cause harm.

#### Three related traps

| Predict | Refute | Repair |
| --- | --- | --- |
| "The average is $80,000, so that is what Mara can expect." | No single Mara receives $80,000. She gets +$200,000 or closure. If she staked everything this way five times in a row, the chance of surviving all five would be $0.6^5 \approx 0.08$. | The average across many people is not one person's path through time. |
| "A bell curve of past sales shows a disaster is practically impossible." | A road closure or a fire can cascade into months without income. Bell tails make such cases look far rarer than fat-tailed reality can. | Cap the loss instead of relying on the curve. |
| "I'm 95% sure, so a pilot is a waste." | Say 13 of her last 20 "95% sure" calls came true: a 65% hit rate. Twenty is a small sample, but confidence plainly isn't proof of accuracy. | Check the record, and keep the cap even when you feel sure. |

#### Where staging fails

- **The first step already does the damage.** Trying a toxic chemical "just once" in a real river is not a safe pilot.
- **The trial can't see the risk.** A three-month pilot says little about a once-in-50-years flood. Zero observed failures does not mean zero risk.
- **The stages are locked together.** If signing for step one binds you to step three, you have one commitment.
- **The cap leaks.** A personal guarantee on the lease, or an uninsured injury claim, could push Mara's loss past $50,000.
- **Delay is itself irreversible.** A failing drive or a closing deadline can make slow learning the riskier choice.

### Contrasting Cases

| Case | Hard-to-undo step | Can you stop or adapt after learning? | Verdict |
| --- | --- | --- | --- |
| **Records system switch:** run old and new side by side, move one office first | Switching off the old system | Yes, the old system still works until checks pass | Staged and capped |
| **Flood wall:** build now on foundations strong enough to be raised later | Laying the foundations | Partly: the wall stays, but its height can respond to new evidence | Acts now and keeps upside of learning open |
| **Non-example:** a non-cancellable contract paid in three yearly instalments | Signing | No, all the money is owed whatever you learn | Only the payments are split, not the commitment |

The test is not "Are there several steps?" It is "After bad news, can I still avoid the rest of the loss?"

The flood wall also shows that upside is not always money from a gain. Here it is the freedom to adjust cheaply later.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why does plan C protect Mara even if both her demand estimate and her pilot's accuracy are wrong?

> [!check]- Answer & Why  
> Her $50,000 limit comes from how much she spends at each step and from the exit clause. Neither number is a probability. Wrong estimates change how *often* she lands on each path, and so change the expected value, but they don't make any path's loss larger. This holds only if the cap is real, with no guarantee or liability outside it.

> [!question] 2. Discrimination  
> Which of these is precaution by staging?  
> (a) Sign for 200 devices, delivered in four batches, with no cancellation.  
> (b) Buy 20 devices, test them in daily use, then decide on the other 180.  
> (c) Postpone any decision while the current devices, which hold unsaved field data, keep breaking.

> [!check]- Answer & Why  
> Only (b). Its gate comes before most of the money is committed, and the result can change the action. In (a) the deliveries are staged but the commitment isn't. In (c) waiting looks cautious, but data may be lost for good while you wait. Backing up the data is the urgent precaution.

> [!question] 3. Novel transfer  
> An office plans to scan 40 years of paper files and then shred all the originals to free a storage room. Redesign the plan.

> [!check]- Answer & Why  
> The irreversible step is shredding, so put learning in front of it. Scan one batch and check it against the paper for missing or unreadable pages. Keep at least two backups in places unlikely to fail together, and test that they can be restored. Hold originals for a set period before destroying them in batches, and keep any that must legally or historically survive as paper.
>
> Much of the upside (searchable files, freed space) remains, while one bad scan or one server failure no longer destroys the only record. The cost is time and temporary storage.

> [!question] 4. Spiral link: repeated exposure  
> Someone says, "The unstaged version has only a 5% yearly chance of ruin, which is small." What is the chance of surviving 20 years, assuming the years are independent?

> [!check]- Answer & Why  
> $0.95^{20} \approx 0.36$, so the chance of ruin over 20 years is about 64%. A risk that looks small once becomes likely with repetition, so a ruinous path needs to be capped, not just called unlikely.

> [!question] 5. Spiral link: hidden common cause  
> Ben suggests replacing his single trial plot with five new-crop fields in the same dry valley, saying five separate fields make him safe. What is wrong?

> [!check]- Answer & Why  
> One drought can hit all five together. That common cause makes the fields' failures dependent, which fattens the tail of his total loss. Five fields also commit more money than one trial plot. Counting fields is not the same as capping the loss.

### Retention Anchors

**Primitives**

- **Irreversible harm:** can't be undone on any timescale or cost that matters to the decision.
- **Staged commitment:** step, learn, gate, then commit more or stop.
- **Capped downside with open upside:** survivable worst loss, large gains still reachable.

**Causal edges**

- Small first step → less exposed while ignorant.
- Informative trial → better action at the gate.
- Structural cap → worst loss doesn't depend on the forecast.
- Extra safety → often some expected value or speed given up.

**Refuted**

- "Precaution means doing nothing." Inaction can itself cause permanent harm.
- "Several payments or deliveries mean it's staged." Only if you can still stop.
- "A good average makes the bet safe for me." You live one path.
- "The bell curve rules out disaster." Tails can be fat.
- "I feel sure, so no cap is needed." Confidence is not accuracy.
