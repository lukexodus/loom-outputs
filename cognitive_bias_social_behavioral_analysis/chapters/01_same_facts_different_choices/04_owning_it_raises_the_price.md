## Owning It Raises the Price

> [Unverified] **This label covers the whole unit, because not all of it could be checked.** Cited study results were checked through searches, mostly as excerpts rather than full papers. Scenarios marked *Invented* are made up for teaching, and **[Inference]** marks my own reasoning from the evidence.

### Advance Organizer

**Where this fits.** In *Gain or Loss Compared With What?*, the reference point (the starting position you compare an outcome with) decided whether something counted as a gain or a loss. Here, simply **owning something** can move that starting position.

**The problem it solves.** Why might an owner ask much more for an item than someone else would pay for it, and when should you *not* expect that?

**Refreshers**

- **Fair comparison:** change one thing at a time, so you can tell what caused a difference.
- **Gain-loss coding:** the same final result can count as a gain or a loss, depending on the reference point.

**Three everyday terms**

- **Asking price:** the *lowest* amount an owner will accept to give an item up.
- **Offer:** the *highest* amount a non-owner will pay to get it.
- **Median:** the middle answer when all answers are lined up from low to high.

**Your path:** see a price gap, make the comparison fair, name the pattern, then find where it weakens.

> [!question] Entry Prediction  
> Students are randomly split into groups. One group is given a university mug and states asking prices. Another gets no mug and states offers.
>
> Will the two median prices be about equal? If not, which is higher, and by how much? Commit to numbers before opening the answer.

> [!check]- Answer & Why  
> In one well-known study of this design, median prices were $7.12 for sellers and $2.87 for buyers. The owners' figure is about 2.5 times the buyers'.  
> [ucl](https://www.ucl.ac.uk/bartlett/sustainable/give-it-back-thats-mine-endowment-effect-loss-aversion-and-status-quo-bias)  
> Why is this surprising? Chance decided who got a mug, so the two groups should have contained similar numbers of mug fans.

### Intuition to Formalism

#### Step 1: Concrete. Add a third group

Sellers and buyers differ in two ways. Sellers own a mug and buyers do not. Also, sellers would *receive* money while buyers would *spend* it. We need a fairer comparison first, because otherwise we cannot tell which difference matters.

The study had a third group, **choosers**. They got no mug. At each of a series of money amounts, they picked either the mug or that money.

> [!question] Checkpoint 1  
> A seller and a chooser can each leave with either the mug or some money. Will choosers' median price be nearer $7.12 or $2.87? Why?

> [!check]- Answer & Why  
> It was $3.12 for choosers, near the buyers.  
> [ucl](https://www.ucl.ac.uk/bartlett/sustainable/give-it-back-thats-mine-endowment-effect-loss-aversion-and-status-quo-bias)  
> Run the **outcome equivalence check**: sellers and choosers face the same final results (leave with the mug, or leave with money). What differs is the start. For a seller, taking money means *giving up* a mug. For a chooser, it means getting money *instead of* a mug.

| Group | Starts with mug? | Decision | Median price |
| --- | --- | --- | --- |
| Sellers | Yes | Keep mug or take money | $7.12 |
| Choosers | No | Get mug or get money | $3.12 |
| Buyers | No | Pay for mug or not | $2.87 |

- Sellers minus choosers: $7.12 - 3.12 = 4.00$ dollars. Ownership differs, while the final options match.
- Choosers minus buyers: $3.12 - 2.87 = 0.25$ dollars. This is a much smaller difference.

**Now the first name.** The **endowment effect** is the pattern in which owning an item makes people require more to give it up than they would pay or forgo to get it. Your *endowment* is simply what you already have.

#### Step 2: Representational. Trace the proposed cause

The endowment effect is the **observed behavior**. A leading **candidate mechanism** is **loss aversion**: a loss counts for more than a gain of the same size, both measured from the reference point.

```mermaid
flowchart TD
    A["Random assignment"] --> B["Gets a mug to keep"]
    A --> C["Gets no mug"]
    B --> D["Reference point: I have it"]
    C --> E["Reference point: I do not have it"]
    D --> F["Giving it up counts as a LOSS"]
    E --> G["Getting it counts as a GAIN"]
    F --> H["Loss weighs more: higher asking price"]
    G --> I["Lower offer or choosing price"]
    J["Item held only to pass on"] -. "weakens loss coding" .-> F
```

#### Step 3: A small model, then the rule

*Invented numbers.* Suppose getting a mug is worth $3 to you. Let $w$ be the **loss weight**: how many times more a loss counts than an equal gain.

| Loss weight $w$ | Offer (gain) | Asking price (loss) | Gap |
| --- | --- | --- | --- |
| 1 | $3 | $1 \times 3 = 3$ dollars | $0 |
| 1.5 | $3 | $1.5 \times 3 = 4.50$ dollars | $1.50 |
| 2 | $3 | $2 \times 3 = 6$ dollars | $3 |

In this simplified model:

$$
\text{asking price} = w \times \text{offer}
$$

The model assumes that money changing hands as planned gets no extra loss weight. Do not read the mug study's price ratio as a universal value of $w$.

**Working rule [Inference]:** Expect an asking-versus-offer gap when the owner holds an item to **keep or use** and giving it up registers as a loss. Expect a smaller gap when the item is held **for resale**, or when the owner is an **experienced trader**.

#### Worked example: two bicycle owners

*Invented scenario.* Ana rides her bicycle to work. Ben buys bicycles to resell at his stall. Each is asked to name a selling price for a similar bicycle.

| Step | Ana | Ben | Why take this step? |
| --- | --- | --- | --- |
| 1. Starting point | Has a bike | Has a bike | Both are owners |
| 2. Held for | Riding | Selling | This separates use goods from exchange goods |
| 3. Trading practice | Little | Much | Experience is a possible limit |
| 4. **[Inference]** Prediction | Larger pull to ask high | Smaller pull to ask high | Ben planned to give the bike up |
| 5. Rival explanations | Knows of recent repairs | Needs a profit to stay open | A high price alone does not show loss aversion |

**[Inference]** To test for an endowment effect, compare each owner's asking price with what a similar non-owner, with the same information, would offer. Ben charging more than he paid is profit-seeking, which is a different comparison.

An **exchange good** is something held in order to trade it, such as a shop's stock or the money in a shopper's wallet. The **exchange-good boundary** is the proposal that such goods, given up as intended, do not show loss aversion. Its authors described their support for it as preliminary. [cir.nii.ac.jp](https://cir.nii.ac.jp/crid/1361981469692416512)

> [!question] Faded example  
> *Invented scenario.* A raffle gives identical concert tickets to Carla, who wants to attend, and Dev, who entered only to resell a ticket.
>
> Fill in: (1) starting point, (2) what each holds it for, (3) who should show the stronger endowment effect, (4) one thing you still need to know.

> [!check]- Answer & Why
>
> 1. Both start as owners.
> 2. Carla holds it to use. Dev holds it to exchange.
> 3. **[Inference]** Carla, because selling means losing the night out she now has. Dev planned to hand the ticket over.
> 4. Possible answers: how much each likes the band, what they think tickets sell for, and how often Dev has traded. The raffle randomizes who *wins*, but Carla and Dev were not randomly given their *purposes*.

### First-Principles Mechanism & Misconceptions

#### Why could owning change the price?

The proposed chain has three links:

1. Ownership sets the reference point at "I have this."
2. Selling is then coded as losing the item.
3. A loss gets more weight than a matching gain, so more money is needed to make up for it.

Notice that no gamble is involved. This differs from choosing between a sure result and a risky one.

The studies above show a price pattern. They do not by themselves settle *why* losses would weigh more, and the explanation is disputed. A later review reports that researchers remain far from agreement about the gap. [acle.uva.nl](https://acle.uva.nl/asset/literature-review-zeiler-on-valuation-gaps-2016-pdf)

| Rival explanation | What it says |
| --- | --- |
| Study procedure | Plott and Zeiler changed how prices were collected and observed no gap between asking prices and offers for mugs or lotteries |
| Market beliefs | **[Inference]** Sellers may avoid taking less than they think an item is worth, and buyers may avoid overpaying. Valuations do respond to market price information. [resolver.caltech.edu](https://resolver.caltech.edu/CaltechAUTHORS:PLOaer05)[nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC7983076) |

#### Misconception: "Loss aversion has the same strength everywhere"

> [!question] Predict  
> Students trade tokens that the experimenter will exchange for a stated amount of cash. Will owners hold on to them the way mug owners held on to mugs?

> [!check]- Answer & Why  
> No. In the token markets, trading reached the predicted volume. A token was valued only for the cash it could be redeemed for. In the mug markets, trade was well below the expected half of the mugs. [ideas.repec.org](https://ideas.repec.org/a/ucp/jpolec/v98y1990i6p1325-48.html)[web.mit.edu](https://web.mit.edu/curhan/www/docs/Articles/15341_Readings/Behavioral_Decision_Theory/Kahneman_et_al_1990_Experimental_tests.pdf)

**Refute.** Strength can depend on the item, the person and the task.

- **Item:** tokens and mugs behaved differently.
- **Person:** in one set of studies, more knowledge and experience went with lower loss aversion, though all levels still showed it. [researchportal.bath.ac.uk](https://researchportal.bath.ac.uk/en/publications/moderating-loss-aversion-loss-aversion-has-moderators-but-reports/)
- **Stake:** this is disputed. One study of gambles found very weak loss aversion for average losses of $40 and clearer loss aversion at $100. Another found it at both small and high stakes, with only a small effect of stake size. [doaj](https://doaj.org/article/e322847f65484a20bd50f9e130d83195)[cambridge](https://cambridge.org/core/product/E36163758B43A3AF57F91DD60E46BF33/core-reader)

A large pooled analysis put the average loss weight near 1.955. An average across studies is not a constant for every person and purchase. [aeaweb](https://www.aeaweb.org/doi/10.1257/jel.20221698)

**Repair.** Ask: *What is the item held for? Who holds it? How much is at stake, and how was the price collected?*

#### Misconception: "I know the name, so I am immune"

**[Inference]** Nothing in the evidence here shows that learning the words "endowment effect" removes the gap. The changes discussed involve the item, the procedure or trading experience. Treat the name as a prompt to compare prices, not as protection.

### Contrasting Cases

#### Swapping at a sports card show

Economist John List gave people one of two collectibles and offered a swap for the other.

**[Inference]** Because chance decides which item you get, ownership making no difference would mean the two swap rates should add to about 100%. For example, if 70% prefer item B, then about 70% of A-holders and 30% of B-holders should swap.

| Traders | Swapped A for B | Swapped B for A | Sum |
| --- | --- | --- | --- |
| Everyone pooled | 32.8% | 34.6% | 67.4% |
| Dealers | 45.7% | 43.6% | 89.3% [web.stanford.edu](https://web.stanford.edu/~niederle/Individual%20Choice%20BehaviorPart2.pdf) |

The dealers' sum is much closer to 100%. List concluded that market experience plays a significant role in eliminating the endowment effect. This study measured swapping, not asking prices. [econreadinggroup.github.io](https://econreadinggroup.github.io/assets/List%20(2003,%20QJE).pdf)

#### Side by side

| Case | What differs | What to conclude |
| --- | --- | --- |
| Mug to keep or use | Ownership, randomly assigned | Gap found in the classic study |
| Cash-redeemable token | Item exists only to be exchanged | Trade matched prediction |
| Experienced dealer | Much trading practice | **[Inference]** Expect a weaker effect |
| **Non-example:** shop sells a mug for more than it paid | Purchase cost versus selling price | Ordinary markup alone is not evidence of an endowment effect |

### Exit Check

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Using sellers and choosers, explain how owning could raise a price.

> [!check]- Answer & Why  
> Both can end with either the mug or money. Sellers start with the mug, so taking money means a loss of the mug. Choosers start without it, so the mug is only a possible gain. If losses weigh more, sellers need more money. That is the loss aversion explanation, and it remains a candidate mechanism with rivals.

> [!question] 2. Discrimination  
> *Invented cases.* Which one best shows an endowment effect?
>
> - A. Randomly chosen people receive tote bags and ask more for them than people without bags offer.
> - B. A bakery charges more for bread than the flour cost.
> - C. A person takes a sure $50 over a coin flip for $100 or nothing.
> - D. A seller asks more because only she knows the watch was recently serviced.

> [!check]- Answer & Why  
> **A.** It compares owners with non-owners, with chance deciding ownership.
>
> B compares cost with selling price. C is risk aversion for gains, with no owned item being given up. D has a rival explanation: unequal information.

> [!question] 3. Novel transfer  
> *Invented campaign.* "Take these headphones home for 30 days. Return them if you like." A store owner expects customers to value them more after having them.
>
> What could produce this? Name one rival explanation and one condition where you would expect a weaker endowment effect.

> [!check]- Answer & Why
>
> - **[Inference]** Endowment: customers may start treating the headphones as theirs, so returning them feels like a loss.
> - **[Inference]** Rival: a month of use may teach them that the headphones sound good or fit well. That is new information.
> - **[Inference]** Weaker effect: a reseller takes the stock intending to pass it on.
>
> A return count alone cannot separate these explanations.

> [!question] 4. Spiral link: fair comparisons  
> Dealers show a weaker effect than other people. Does that alone prove trading practice *caused* the difference? How would you test it?

> [!check]- Answer & Why  
> No. People who become dealers may already differ, for example by being more willing to swap. That is a confound.
>
> Randomly assign newcomers to gain trading practice or not, then give both groups the same swap task. List reported an experiment that made experience randomly assigned in a working paper, and concluded that experience alone can eliminate the effect. [nber](https://www.nber.org/papers/w16908.pdf)

### Retention Anchors

**Primitives**

- **Endowment effect:** the observed owner versus non-owner difference.
- **Loss aversion:** a candidate mechanism in which losses weigh more than equal gains.
- **Exchange-good boundary:** items given up as planned are proposed not to trigger that extra weight.

**Causal edges [Inference]**

- Own to use → giving up is a loss → higher asking price.
- Hold to resell → giving up is planned → smaller gap.
- More trading experience → weaker reluctance to trade.

**Refuted or unsupported beliefs**

- "It is equally strong for every item and person." The evidence shows limits.
- "A high asking price proves loss aversion." Information, profit and market beliefs can also explain it.
- "Knowing the name protects me." Nothing here establishes that.
