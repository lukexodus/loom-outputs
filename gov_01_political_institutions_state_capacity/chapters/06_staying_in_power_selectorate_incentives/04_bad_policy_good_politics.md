## Bad Policy, Good Politics

### Advance Organizer

You can already ask who a leader needs in order to stay in power. This unit uses that question on a puzzle: **why would a leader keep a policy that is visibly making the country poorer?**

Two refreshers:

- **Loyalty norm:** when a leader needs only a few supporters out of a large pool, each supporter fears being left out by a replacement, and so tends to stay loyal.
- **Loud winners, scattered losers:** a small group with large gains organizes more easily than a large group with losses spread thinly.

Two new ideas:

- **Survival-driven harmful policy:** a policy that damages the country but is kept because it helps the leader stay in power.
- **Income independent of citizens:** money a leader can collect even when most citizens produce little, such as payments from a foreign-run oil field or some foreign aid.

> [!question] Entry Prediction  
> A government **crop board** is the only legal buyer of farmers' crop. It pays farmers far less than the world price and keeps the difference. The money pays the supporters the leader needs.
>
> Advisers prove to the leader that the low price is shrinking the harvest. What happens next?
>
> - A. He raises the price, because he now understands the damage.
> - B. He keeps the price low, because he does not care about money.
> - C. It depends on what raising the price would do to his hold on power.

> [!check]- Answer & Why  
> **C.** The report fixes a gap in knowledge. It does not change who must be paid this year. A fails if the leader already had reason to keep the price low. B is wrong because he may care a great deal about money, specifically the money that reaches his supporters.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete (worked example)

The numbers are invented and simplified. The crop sells abroad for **100 coins a sack**, the board has no running costs, and all the money it keeps goes to **40 needed supporters**.

| Situation | Board keeps per sack | Harvest (sacks) | Board's money | Per supporter | National crop value |
| --- | --- | --- | --- | --- | --- |
| Fair price | 10 | 1,000 | 10,000 | **250** | 100,000 |
| Squeeze, first year | 60 | 900 | 54,000 | **1,350** | 90,000 |
| Squeeze, some years on | 60 | 600 | 36,000 | **900** | 60,000 |
| Squeeze, much later | 60 | 100 | 6,000 | **150** | 10,000 |

**Reasoning, step by step**

1. **Find who matters for survival.** The leader needs 40 supporters. Farmers are many, scattered and not among them.
2. **Follow the money to those supporters.** In the first year the squeeze raises each share from 250 to 1,350, because farmers cannot abandon planted fields overnight.
3. **Compare with the country.** Some years on, the crop has lost 40% of its value, yet each supporter still gets 900, far above 250.
4. **Find the limit.** Much later, farmers have largely given up. The share is 150, which is worse than under the fair price. The squeeze has eaten its own source.
5. **Price the repair.** Suppose the leader now restores the fair price. The harvest is still 100 sacks in that first year, so the board gets $100 \times 10 = 1{,}000$, or **25 per supporter**. Recovery comes later, but the pay cut comes now, and a challenger can promise more than 25.

Step 5 is the trap. A repair that helps the country in later years can sink the leader before those years arrive.

#### Step 2: Representational

```mermaid
flowchart TD
    A["Harmful policy: low crop price"] --> B["Money and cheap goods collected now"]
    B --> C["Needed supporters paid"]
    B --> D["Dangerous groups kept quiet"]
    C --> E["Leader survives this period"]
    D --> E
    A --> F["Farmers produce less"]
    F --> G["Country gets poorer"]
    F -->|"eventually shrinks"| B
    H["Income independent of citizens"] -->|"tops up"| B
```

The diagram shows a second channel. A harmful policy can also **keep dangerous groups quiet**, meaning groups able to weaken the leader if angered. If the board sells part of the crop cheaply in the capital, city residents get low food prices. They are concentrated and close to government buildings. The farmers who bear the cost are scattered.

A historical anchor: Ghana's cocoa output fell heavily over the 1960s and 1970s, and by the early 1980s the industry was close to collapse. In Robert Bates's well-known reading, officials took a growing slice of cocoa's value to fund patronage, and growers responded by producing less. Price policy was not the only cause, since pest damage, weak world prices and the rise of Ivory Coast as a producer also belong in the account. Ghana also changed governments several times in those years, so squeezing farmers did not guarantee survival. [documents1.worldbank.org](https://documents1.worldbank.org/curated/ar/304221468001788072/930107812_201408252033945/additional/634310PUB0Yes0061512B09780821387450.pdf)[future-agricultures](https://www.future-agricultures.org/wp-content/uploads/pdf-archive/Amanor.pdf)

#### Step 3: Add the second income stream

Now give the same leader **30,000 coins a year** from an oil field run by a foreign company.

| Much later stage | Without oil | With oil |
| --- | --- | --- |
| Per supporter, fair price and full harvest | 250 | 1,000 |
| Per supporter, squeeze and collapsed harvest | 150 | 900 |
| Loss to each supporter from the collapse | 40% | 10% |

The farm collapse is equally bad for the country in both columns. It matters far less to the people the leader must pay when oil is there.

#### Step 4: Abstract rule

$$
\text{Share per supporter} = \frac{\text{money taken through policy} + \text{independent income}}{\text{number of needed supporters}}
$$

> **Invariant:** national harm pushes a leader to reform only as far as it threatens his survival. A harmful policy tends to last when keeping it is safer for him than repairing it.

The formula covers paying supporters. Keeping dangerous groups quiet is a second item to check alongside it.

> [!question] Faded Example  
> A fish board is the only legal buyer. Fish sells abroad at 40 coins a crate. A leader needs 20 supporters and also receives 20,000 coins a year from copper mines.
>
| Policy | Board keeps per crate | Catch (crates) |
| --- | --- | --- |
| Fair | 5 | 2,000 |
| Squeeze | 30 | 500 |
>
> 1. National catch value falls from 80,000 to ______.
> 2. Share per supporter under the fair policy is ______.
> 3. Share per supporter under the squeeze is ______.
> 4. The leader's likely choice is ______ because ______.

> [!check]- Answer & Why
>
> 1. $500 \times 40 = 20{,}000$, a fall of three quarters.
> 2. $(2{,}000 \times 5 + 20{,}000) / 20 = 1{,}500$.
> 3. $(500 \times 30 + 20{,}000) / 20 = 1{,}750$.
> 4. **The squeeze**, because each needed supporter gets 250 more even though the fishery has shrunk badly. The copper money also means the country's loss does not cut off the leader's main income. This holds while the catch stays near 500. A further fall would change the sum.

### First-Principles Mechanism & Misconceptions

**Why harm and survival can separate.** A public good such as a sound farm economy is shared by everyone. A private good goes to chosen people. When few supporters are needed, each can receive a large private share that outweighs their portion of the national loss. When very many are needed, private shares become thin, and public goods become the cheaper way to keep support.

**Why the income source matters.** A leader who lives on taxes or crop sales needs citizens to keep working. A leader with independent income needs that much less, so roads, schools and fair prices do less for his survival. Research by Bueno de Mesquita and Smith links how much a government supplies in public goods partly to where its revenue comes from. [nyudri](https://www.nyudri.org/assets/publications/2009/politicalsurvival.pdf)

**Misconception: a leader presiding over decline must simply be incompetent.**

> [!question] Predict  
> A leader has ignored three accurate reports on a collapsing harvest. Does this show he cannot understand them?

> [!check]- Refute and Repair  
> **Refute:** ignoring a report is also what a leader who understands it would do, if acting on it would cut his supporters' pay. The worked example produced decline with every calculation correct.
>
> **Repair:** run the **information test**. Would better information change the choice? Then test the incentive explanation: change who gets paid, or the independent income, and see whether the choice should change. Incompetence remains a possible **rival explanation**. Decline alone cannot settle it.

**Boundary conditions**

- Some leaders do err honestly. Survival logic is a hypothesis to test, not a default verdict.
- Squeezing has limits, because it can destroy the money it collects.
- Independent income can dry up.
- Oil or minerals do not force bad policy. Studies argue that where institutions already hold leaders firmly to account, resource money need not undermine democracy. [core](https://core.ac.uk/download/156646218.pdf)
- Paying supporters does not guarantee that a leader survives.

### Contrasting Cases

**Zaire.** Mobutu Sese Seko ruled from 1965 until 1997. The country had large mineral wealth, yet income per person fell by close to two thirds after independence. As money weakened, he relied even more on rewarding loyal strongmen instead of building state agencies. The limit showed late in his rule: copper earnings shrank from US$1.4 billion in 1988 to US$218 million in 1994. [journals.flvc.org +2](https://journals.flvc.org/ASQ/article/download/136500/141079/263248)

**Equatorial Guinea.** Despite oil wealth, the World Bank reported in 2025 that close to half of residents remain poor by the national standard. The economy also shrank in 2025, while the political order around President Obiang showed no change as of September 2026. [worldbank +2](https://www.worldbank.org/en/news/press-release/2025/11/24/from-wealth-to-inclusion-pathways-for-poverty-reduction-and-middle-class-expansion-in-equatorial-guinea?utm)

`[Inference]` Both cases fit the model. Neither proves that survival incentives were the only cause.

**Non-example: Norway.** Oil gives the government large income that does not depend on most citizens' output. But governments there need broad electoral support, so private payments to a tiny group cannot secure office. Independent income **alone** does not produce this pattern.

| What you observe | Likely diagnosis | Telling test |
| --- | --- | --- |
| Leader keeps a damaging price that funds a few backers | Survival-driven harmful policy | Would the repair cut supporter pay or anger a dangerous group? |
| Minister drops a damaging rule once shown a forecasting error | Ignorance | Did information alone change the choice? |
| Two governments each block the other's road plan | Deadlock between veto players | Do both prefer some change but fail to agree on one? |
| Schools raise pass rates by excluding weak pupils | Goodhart's Law and gaming | Did the measure improve while the real goal did not? |
| Leader funds a clinic reform but medicine never arrives | Delivery failure | Where in the implementation chain did it stop? |

All five can leave citizens worse off. Only the first is explained mainly by what the leader gains from keeping the harm.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In three or four sentences, explain how a leader can gain from a policy that shrinks the national economy.

> [!check]- Answer & Why  
> A strong answer links these: the policy collects money or cheap goods; these pay needed supporters or quiet dangerous groups; the cost falls mainly on people the leader does not need; the leader keeps it while repair is riskier to him than harm. Saying only "the leader is greedy" is not enough, because it leaves out survival and who bears the cost.

> [!question] 2. Discrimination  
> Which case is most clearly survival-driven?
>
> - A. A government bans a useful pesticide after a lab mistake, then lifts the ban when the mistake is shown.
> - B. A ruler gives a few army-linked families the sole right to import rice. Prices double. He has read the price reports.
> - C. A city and a province both want a new bus line but cannot agree on the route.

> [!check]- Answer & Why  
> **B.** The harm creates a private gain for people the ruler plausibly needs, and knowing about prices does not move him. A is ignorance, since information reversed it. C is deadlock: both want change, so the status quo survives through disagreement.

> [!question] 3. Novel transfer  
> A president earns most state revenue from gas sold by a foreign firm. She keeps electricity nearly free in the capital and pays senior officers large bonuses. Rural clinics and farm roads decay. Then the gas price falls by half.
>
> Diagnose why the decay was tolerated, and predict what the price fall changes. State one thing you would still need to know.

> [!check]- Answer & Why  
> **Diagnosis:** gas is income largely independent of citizens, so rural decay does little to her revenue. Officer bonuses are private goods, and cheap power may keep city residents quiet. Rural people bear scattered costs.
>
> **Prediction:** the money for bonuses and cheap power tightens. She must cut something, collect more from citizens, or find other income. Needing citizens' output more could strengthen the case for farm roads, but roads pay off slowly and a repair may come too late to help her. The price fall alone does not guarantee reform.
>
> **Need to know:** which groups she cannot afford to lose, what other income exists, or whether officials can actually deliver the repairs. Any one is a good answer.

> [!question] 4. Spiral link  
> Return to the crop board. Farmers lose heavily as a group. Why might they still not organize, and why is this a different question from why the leader keeps the policy?

> [!check]- Answer & Why  
> Farmers are scattered, organizing is costly, and each can hope others will do the work (**free-rider problem**). This explains weak resistance. The leader's motive is explained by what the policy gives him: supporter pay and quiet in the capital. A complete diagnosis needs both the gain from keeping the policy and the weakness of those who lose.

### Retention Anchors

**Primitives**

- Survival-driven harmful policy
- Income independent of citizens

**Causal edges**

- Few needed supporters → large private shares possible
- Harmful policy → supporters paid or dangerous groups quiet → policy kept
- Independent income → less reliance on citizens' output → weaker pressure to repair
- Repair costs now, benefits later → reform can endanger the leader

**Refuted misconceptions**

- "Decline proves incompetence." Test information and incentives.
- "Resource money always causes bad policy." Who must be kept loyal, and what holds leaders to account, also matter.
