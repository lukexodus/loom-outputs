## Money Already Gone: Sunk Costs and Mental Accounts

### Advance Organizer

So far you have seen how the **description** of a choice (frames, reference points, anchors, menus, price displays) can move people. This unit looks at how their **own past spending** can move them.

| Where you are | The question it answers |
| --- | --- |
| Framing and reference points | "Compared with what?" |
| Menus and price displays | "What is on offer, and how is it shown?" |
| **This unit** | **"What have I already paid, and should it count?"** |
| Next: pricing page teardown | "Which of these forces is at work on a real page?" |

Two quick refreshers. People often judge results as gains or losses measured from a **reference point** (a starting mark), not only as final totals. People also often ask more to give up something once they **own** it than they would pay to get it.

> [!question] Entry Prediction  
> A show ticket costs $20. Consider two evenings.
>
> - **Evening A:** You have not bought a ticket yet. At the door, you find you have lost a $20 bill.
> - **Evening B:** You bought a ticket yesterday. At the door, you find you have lost it. It cannot be refunded or replaced for free.
>
> You still have enough money. On which evening are people more likely to buy a ticket? Write down your guess and one reason.

> [!check]- Answer & Why  
> **Evening A.** In a 1981 study, Tversky and Kahneman asked separate groups versions of this question, using a $10 ticket. About **88%** said they would buy after losing cash. Only **46%** said they would buy after losing the ticket. These were answers to an imagined situation, not observed purchases.
>
> The money lost is the same. What differs is what people seem to *count it against*.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: check where you end up

Run an outcome equivalence check: write the final result of each choice on both evenings.

| Your choice at the door | Evening A (lost cash) | Evening B (lost ticket) |
| --- | --- | --- |
| Buy a ticket | Down $40 in total, see the show | Down $40 in total, see the show |
| Go home | Down $20 in total, no show | Down $20 in total, no show |

The rows match exactly. On both evenings the live question is: **"Is seeing this show worth $20 to me now?"**

#### Representational: two imaginary folders

A **mental account** is a category in your head where you record money for one purpose, such as "rent", "fun" or "tonight's show", and judge that category on its own.

```mermaid
flowchart TD
    subgraph A["Evening A: lost cash"]
        A1["Lost $20 bill"] --> A2["Recorded under general money"]
        A2 --> A3["Show account: still $0"]
        A3 --> A4["Ticket feels like it costs $20"]
    end
    subgraph B["Evening B: lost ticket"]
        B1["Lost $20 ticket"] --> B2["Recorded under tonight's show"]
        B2 --> B3["Show account: already $20"]
        B3 --> B4["Second ticket feels like the show costs $40"]
    end
```

The diagram is a proposed explanation. The answers are what was measured; nobody can see the folders.

#### Abstract: name the parts, then the rule

- A **sunk cost** is money, time or effort already spent that **no choice available now can get back**.
- A **forward-looking comparison** compares your options using only what can still change: what you will pay from now on, and what you will get from now on.

For each option:

$$
\text{net value} = \text{benefit still to come} - \text{cost still to pay}
$$

Pick the option with the larger net value. A sunk amount $S$ is lost under **every** option, so subtracting it from all of them cannot change which is larger.

This rule says what to do to serve your goals from here. It does not say what people actually do.

#### Worked example

Mia paid $90, non-refundable (she cannot get it back), for a group hike. On the morning, it is raining. A friend invites her to a free indoor lunch. To her, the rainy hike is now worth about $20 and needs a $15 bus fare. The lunch is worth about $30.

| Step | What Mia does | Why this step matters |
| --- | --- | --- |
| 1. List the options | Hike, or lunch | A cost is only relevant compared with another option |
| 2. Set aside what is gone | The $90 | Neither option returns it |
| 3. Count what is ahead for the hike | $20 - 15 = 5$ | The fare can still be avoided, so it counts |
| 4. Count what is ahead for lunch | $30 - 0 = 30$ | Same method for both options |
| 5. Compare | $30 > 5$, so lunch | She ends up with more of what she values |
| 6. Test the rule | $5 - 90 = -85$ and $30 - 90 = -60$ | Lunch still wins, so the $90 changes nothing |

#### Faded example

> [!question] Your turn  
> Raj paid $200 for a cooking course. If he quits today, he gets $50 back. Attending the remaining classes will cost $20 in bus fares, and he thinks those classes are worth $40 to him.
>
> 1. Options: stay, or quit.
> 2. How much of the $200 is sunk? ______
> 3. Net value of staying: ______
> 4. Net value of quitting: ______
> 5. What should he do? Would your answer change if the classes were worth $90 to him?

> [!check]- Answer & Why  
> 2. **$150** is sunk. The other $50 depends on what he does now, so it is not sunk.  
> 3. Staying: $40 - 20 = 20$.  
> 4. Quitting: **50** (the refund).  
> 5. **Quit**, because $50 > 20$. If the classes were worth $90, staying gives $90 - 20 = 70$, which beats 50, so he should **stay**.
>
> Count the refund once: as a benefit of quitting. Also notice that continuing after paying can be correct.

### First-Principles Mechanism & Misconceptions

#### Why might past spending pull on us?

```mermaid
flowchart TD
    S["Money, time or effort spent"] --> M["Recorded in a mental account"]
    M --> L["Account shows a cost not yet matched by a benefit"]
    L --> Q["Quitting feels like accepting a loss or wasting"]
    Q --> C["Pull to continue"]
    M --> F["Forward-looking comparison"]
    F --> D["Decide using only future costs and benefits"]
```

Two candidate reasons fit with what you know. Stopping can feel like locking in a **loss**, and losses tend to weigh heavily. People may also want to avoid **seeming wasteful**, to others or to themselves. These are candidate mechanisms; showing that the behavior occurs does not by itself show which one caused it.

**A behavioral experiment.** Arkes and Blumer (1985) randomly gave some theater season-ticket buyers a surprise discount at the ticket counter. In the first half of the season, full-price buyers attended about 4.1 of 5 plays, while discounted buyers attended about 3.3. Because chance decided who got the discount, keener theater fans should not have been concentrated in the full-price group. This was a small study, and the difference faded in the second half of the season.

#### Misconception 1: "A dollar is a dollar, so people treat it the same"

> [!question] Predict  
> Sam says: "Money has no labels. Losing $20 in cash and losing a $20 ticket must affect the next purchase in the same way." Is Sam describing how people *should* reason, how they *do* reason, or both?

> [!check]- Answer & Why  
> **Refute:** As a description of behavior, Sam is wrong. The ticket study found 88% against 46%, although the final outcomes matched.
>
> **Repair:** Any dollar can *buy* the same things, so there is a good reason to treat dollars alike. People often do not, because they record dollars under different purposes. Mental accounts can also help, for example by protecting rent money. Using them is not automatically a mistake.

#### Misconception 2: "Continuing after spending is always a sunk-cost error"

> [!question] Predict  
> Lina has spent $800 building a shed. Finishing needs $200 more. The finished shed is worth $500 to her, and the unfinished one is worth nothing. The total cost, $1,000, is more than $500. Should she stop?

> [!check]- Answer & Why  
> **Refute:** No. Finishing gives $500 - 200 = 300$. Stopping gives 0. She should finish.
>
> **Repair:** Starting may have been a poor choice, but that is a different question from what to do now. Her earlier spending also bought real progress, so **less remains to be paid**. If finishing needed $600, then $500 - 600 = -100$, and she should stop.

To diagnose a sunk-cost effect, ask: **"If only the already-spent amount changed, would the choice change?"** Future costs, benefits and information must stay the same. Watching someone continue is not enough. Rival explanations include new information, a penalty for quitting, a promise to others, or simple enjoyment.

#### Boundaries: three more tempting claims

| Tempting claim | Why it fails | Better version |
| --- | --- | --- |
| "I know the name *sunk cost*, so I am immune." | Arkes and Blumer also reported that having taken an economics course did not reduce the effect. | Practice the steps. A training study (Larrick, Morgan and Nisbett, 1990) found that teaching cost-benefit rules could shift people's reported choices. |
| "Charging more always makes people use a product more." | In a randomized study in Zambia (Ashraf, Berry and Shapiro, 2010), paying more for a water-cleaning solution showed no clear effect of *the payment itself* on use. Higher prices did screen who bought it. | A pattern from one setting needs testing in another. |
| "Adding money to a choice always increases the effort you want." | In a study of daycare centers in Israel (Gneezy and Rustichini, 2000), adding a small fine for late pickup was followed by **more** late pickups. | A charge can change what an act seems to mean. Check what actually happens. |

An upfront fee and a reward or penalty are also different things. A fee already paid stays the same whatever you do next. A deposit returned only if you attend still depends on your future action, so it belongs in the forward-looking comparison.

### Contrasting Cases

| Case | Gone already | Still open | Diagnosis |
| --- | --- | --- | --- |
| **1. Concert in a storm.** "I paid $60, so I must go," although staying home now seems better. | $60 | Travel, discomfort, enjoyment | **Sunk-cost pull** |
| **2. Gift money.** Someone buys a luxury with birthday cash but would refuse to use salary for it. | Nothing relevant | Buy or save | **Mental account**, with no sunk cost |
| **3. Club event.** A $500 deposit is gone. Running the event costs $700 more and should bring in $400. Members say, "We cannot waste the deposit." | $500 | $400 - 700 = -300$ if run | **Sunk-cost pull in a group**, if money is the only goal |
| **4. Delivery pass.** After paying $99 for a year, someone orders more often. | $99 | Each delivery is now free | **Not enough to diagnose** |
| **Non-example: nearly done course.** Two hours remain, and the certificate is worth more to the student than those two hours. | Earlier study time | Two hours for a certificate | **Sound forward-looking choice** |

Case 4 is the tricky one. Extra orders could come from wanting to "get my money's worth". They could also come from the lower cost of each new order. To separate these, randomly vary what people paid for the **same** pass, then compare how often they order.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Explain to a friend why losing a ticket can deter buying again more than losing the same amount of cash.

> [!check]- Answer & Why  
> The lost ticket is likely recorded in the same **mental account** as the new one, so the show seems to cost twice as much. Lost cash is more likely recorded under general money, leaving the show's price unchanged. The final outcomes are the same. This account-based explanation is a proposed mechanism.

> [!question] 2. Discrimination  
> Which person shows the clearer sunk-cost pull?
>
> - **Omar** keeps watching a dull film only because he paid for it. He would rather leave, and no refund is possible.
> - **Pia** keeps watching a film she paid for because the ending now interests her.

> [!check]- Answer & Why  
> **Omar.** His stated reason is money that neither leaving nor staying can recover, and it overrides what he prefers from now on. Pia stays for a benefit still to come. Both paid and both stayed, so behavior alone would not separate them.

> [!question] 3. Novel transfer  
> A furniture shop says: "You paid a $40 non-refundable hold fee. Don't lose it!" The fee comes off the $400 price if you buy there. Another shop sells the identical item for $330, with the same delivery and terms. Where should you buy, and what is the message doing?

> [!check]- Answer & Why  
> **Buy at the other shop.** The $40 is gone. From now, the first shop costs $400 - 40 = 360$, and the other costs 330. Total spending would be $370 instead of $400.
>
> The message directs attention to the hold account and presents leaving as a loss. The credit still matters because it lowers the remaining price at the first shop. If the other shop charged $380, staying would be better.

> [!question] 4. Spiral link: equivalent frames  
> Compare: **(a)** "Cancel now and you throw away the $300 you invested." **(b)** "The $300 is spent whether you continue or cancel." Do these change any future outcome? What should you write next?

> [!check]- Answer & Why  
> Assuming there is no refund or later recovery, **no future outcome changes**. Sentence (a) ties the spent money to cancelling, which invites a feeling of loss. Sentence (b) shows that the loss belongs to both options. Next, write each option's **future costs and future benefits**. A neutral wording can help you inspect the choice, but it does not guarantee that the pull disappears.

### Retention Anchors

**Primitives**

- **Sunk cost:** already spent, and no current choice can recover it.
- **Mental account:** a purpose-based category in which money is tracked and judged.
- **Forward-looking comparison:** compare only the costs and benefits still affected by the choice.

**Causal edges**

- Spending assigned to a purpose → that purpose seems more costly → less willingness to pay again.
- Past spending not yet "earned back" → quitting feels like loss or waste → possible pull to continue.
- Same sunk amount under every option → it cannot change which option is better from here.

**Refuted misconceptions**

- "People treat all money alike." Purpose labels can change choices.
- "Continuing after spending is always an error." Check what remains.
- "Knowing the name protects me." Run the comparison.

**One-line test:** *What can my choice still change?*
