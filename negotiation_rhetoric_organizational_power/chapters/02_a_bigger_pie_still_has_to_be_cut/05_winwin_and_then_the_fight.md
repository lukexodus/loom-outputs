## Win-Win, and Then the Fight

### Advance Organizer

Mara runs two cafés. Teo runs the bakery that might supply them. For three weeks they have been stuck: she offers $1,900 a week for bread, he asks $2,400, and each new message repeats the last.

Then they look past the price:

- **Delivery time.** 6 a.m. delivery matters a lot to Mara and is a modest nuisance to Teo.
- **Contract length.** A 12-month contract matters a lot to Teo and only slightly limits Mara.

So they can trade: she gets early delivery, he gets the long contract. Both do better, and the deadlock seems to be over.

**Where this fits.** You can already find a *reservation point* (the worst deal you would still accept), haggle over one number, and build a *package trade* that raises *joint value* (the two sides' gains added together). This unit answers the next question: **after a good trade has been found, what is left to decide, and what decides it?** All people and firms here are invented.

> [!question] Entry Prediction
>
| Delivery and contract terms | Most Mara would pay per week | Least Teo would accept per week |
| --- | --- | --- |
| Old: 9 a.m., 3 months | $2,200 | $2,000 |
| Traded: 6 a.m., 12 months | $2,450 | $1,900 |
>
> Commit to an answer before opening the next box.
>
> 1. After the trade, is there **more**, **less**, or **the same** room to fight over price?
> 2. Could Mara finish *worse off* with the traded terms than with the old terms at $2,100?

> [!check]- Answer & Why
>
> 1. **More.** The zone of possible agreement (the prices both would accept) was $2,000 to $2,200, which is $200 wide. It is now $1,900 to $2,450, which is $550 wide. The trade created value, and nothing in it says who receives that value.
> 2. **Yes.** The old terms at $2,100 leave her $100 better than her fallback ($2,200 − $2,100). The traded terms at $2,400 leave her only $50 better ($2,450 − $2,400). The total grew while her share of it shrank.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Score the packages

A **gain** is how much better a deal is than your fallback, in money terms.

- Mara's gain = the most she would pay − the price.
- Teo's gain = the price − the least he would accept.

Suppose only three prices are on the table ($2,000, $2,200, $2,400). That makes 12 packages. Here are six:

| Package | Terms | Price | Mara's gain | Teo's gain | Total |
| --- | --- | --- | --- | --- | --- |
| A | 9 a.m., 3 months | $2,100 (an extra compromise price, for comparison) | 100 | 100 | 200 |
| B | 6 a.m., 3 months | $2,200 | 300 | 100 | 400 |
| C | 9 a.m., 12 months | $2,000 | 150 | 200 | 350 |
| D | 6 a.m., 12 months | $2,000 | 450 | 100 | 550 |
| E | 6 a.m., 12 months | $2,200 | 250 | 300 | 550 |
| F | 6 a.m., 12 months | $2,400 | 50 | 500 | 550 |

#### Step 2: Cross out the wasteful ones

A package wastes value if another one gives **at least one side more and neither side less**.

- **A loses to E.** Both do better in E. *Why cross it out?* Neither has a reason to settle for A when E is available.
- **B loses to D.** Teo gets 100 either way, but Mara gets 450 instead of 300. *Why does this count?* Value is being left unused, and taking it hurts nobody.
- **C loses to E.** Both do better in E.
- **D, E, and F survive.** To give one person more, you must take from the other.

(Of the packages not shown, each is either below someone's fallback or beaten in the same way.)

#### Step 3: See it as a map

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 420" width="100%" role="img" aria-label="Gain map for Mara and Teo (svg_diagram)" font-family="sans-serif" font-size="12" fill="currentColor">   
<title>Gain map for Mara and Teo (svg_diagram)</title>   
<line x1="70" y1="360" x2="530" y2="360" stroke="currentColor" stroke-width="1.5" />   
<line x1="70" y1="360" x2="70" y2="25" stroke="currentColor" stroke-width="1.5" />   
<text x="70" y="377" text-anchor="middle">0</text>   
<text x="220" y="377" text-anchor="middle">200</text>   
<text x="370" y="377" text-anchor="middle">400</text>   
<text x="520" y="377" text-anchor="middle">600</text>   
<text x="62" y="254" text-anchor="end">200</text>   
<text x="62" y="144" text-anchor="end">400</text>   
<text x="62" y="34" text-anchor="end">600</text>   
<text x="300" y="405" text-anchor="middle">Mara's gain (dollars per week)</text>   
<text x="20" y="195" text-anchor="middle" transform="rotate(-90 20 195)">Teo's gain (dollars per week)</text>   
<line x1="70" y1="57.5" x2="482.5" y2="360" stroke="currentColor" stroke-width="1.5" />   
<line x1="70" y1="250" x2="220" y2="360" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 4" />   
<text x="350" y="245">total 550</text>   
<text x="205" y="343">total 200</text>   
<circle cx="145" cy="305" r="6" fill="none" stroke="currentColor" stroke-width="2" />   
<text x="145" y="294" text-anchor="middle">A</text>   
<circle cx="295" cy="305" r="6" fill="none" stroke="currentColor" stroke-width="2" />   
<text x="295" y="294" text-anchor="middle">B</text>   
<circle cx="182.5" cy="250" r="6" fill="none" stroke="currentColor" stroke-width="2" />   
<text x="182.5" y="239" text-anchor="middle">C</text>   
<circle cx="407.5" cy="305" r="7" />   
<text x="420" y="300">D</text>   
<circle cx="257.5" cy="195" r="7" />   
<text x="270" y="190">E</text>   
<circle cx="107.5" cy="85" r="7" />   
<text x="120" y="80">F</text>   
<text x="230" y="55">Filled = no waste. Hollow = beaten.</text>   
<text x="230" y="75">Down the line favors Mara.</text>   
<text x="230" y="95">Up the line favors Teo.</text>   
</svg>

The trade pushes the reachable line outward, from the dashed one to the solid one. It does not pick a point on that line.

#### Step 4: The general rule

A **no-waste deal** is a deal both would accept, where no available deal gives one side more without giving the other less. (Elsewhere you may see it called *Pareto efficient*.)

**Claiming the created value** means influencing *which* no-waste deal gets chosen, and so who receives how much of the gain.

For two parties, call them $M$ and $T$, with $g$ for gain and $X$, $Y$ for any two no-waste deals:

$$
g_M(X) > g_M(Y) \;\Rightarrow\; g_T(X) < g_T(Y)
$$

In words: if I like $X$ better than $Y$, you must like it less.

| No-waste deal | Mara's share of 550 | Mara's ranking | Teo's ranking |
| --- | --- | --- | --- |
| D | about 82% | 1st | 3rd |
| E | about 45% | 2nd | 2nd |
| F | about 9% | 3rd | 1st |

### First-Principles Mechanism & Misconceptions

#### Why the rankings must be opposite

Suppose Mara preferred D to E, and Teo *also* preferred D, or did not care. Then D would give someone more and nobody less, so E would be wasteful. But we kept only deals that are not wasteful. So Teo must prefer E.

Working together removes waste. Once it is gone, there is no free improvement left, and every further step for one side comes out of the other.

<!-- tapestry-visual:start id=ch02.it05.v1 -->
![Two panels show Mara and Teo both gripping one bread knife, first over a small loaf and then over a much larger loaf, with the cut still undecided in each.](Attachments/ch02_it05_v1.webp)
*The trade makes a bigger loaf; both hands are still on the knife.*
<!-- tapestry-visual:end id=ch02.it05.v1 -->

In the picture, the loaf **after the trade** is larger, but the **cut is still undecided**. The image has limits: loaf sizes are not to scale, a knife can cut anywhere while these two have only certain packages, and each person will walk away from a slice smaller than their fallback.

#### What picks the point: the same forces as before

Start with D, E, and F open.

| Force | What happens | Why it moves the split |
| --- | --- | --- |
| **BATNA** (best alternative if talks fail) | A hotel offers Teo an order that improves his fallback by $150 a week. | His lowest price rises from $1,900 to $2,050. D now falls below it, leaving E and F. |
| **Anchor** (an early number that pulls later ones) | Teo opens at $2,400 with the traded terms. | Counteroffers tend to be judged against it, pulling the result toward F. It does not force that result. |
| **Commitment** (visibly limiting your own room to move) | Mara publishes a budget capping bread at $2,000 and says she will switch suppliers above it. | If believed, Teo's choice becomes D or no deal. |

The commitment has a weak spot. At $2,200 Mara would still gain $250, so walking away would cost her that. Teo may doubt the threat unless she can show a real supplier who makes leaving attractive.

#### Misconception 1: "We found a win-win, so the conflict is over"

- **Predict:** If both gain, they should now be on the same side.
- **Refute:** D and F are both win-wins. They differ by $400 a week to each person.
- **Repair:** The two share an interest in *removing waste*. They have opposed interests in *choosing among no-waste deals*.

#### Misconception 2: "Only crude, win-lose bargainers anchor or commit"

- **Predict:** The clever negotiator who invents the trade has risen above these tactics.
- **Refute:** Mara proposes the trade, then waits politely for a "fair" price. Teo anchors at $2,400 and she accepts. She gains $50, less than the $100 from the old terms at $2,100.
- **Repair:** Skill covers both jobs. Claiming need not mean shouting or lying. It can be a first number with a stated reason, an alternative the other side can check, and a *face-saving step* (a way for them to move without looking beaten).

#### Boundaries of the rule

- **One no-waste deal:** if a single deal is best for both, there is nothing to divide.
- **Three or more parties:** someone must still lose when you switch between two no-waste deals that give different gains, but two of the parties may rank them the same way.
- **Real talks:** you usually know your own scores and only estimate the other side's limit, so you may not know whether a deal is truly no-waste.

> [!question] Faded Example: finish the analysis  
> Lena and Sam have five possible packages. Gains are shown as (Lena, Sam), and all beat both fallbacks.
>
> J (40, 10) · K (30, 30) · L (20, 20) · M (10, 45) · N (25, 28)
>
> First step, done for you: **L is wasteful**, because K gives both of them more.
>
> Now finish. Which others are wasteful? How does each person rank the survivors? Who should care about the other's fallback?

> [!check]- Answer & Why  
> **N is wasteful:** K gives Lena 30 rather than 25 and Sam 30 rather than 28.
>
> **J, K, and M survive:** for each, any package that helps one person hurts the other.
>
> Lena ranks them J, K, M. Sam ranks them M, K, J.
>
> **Both** should care. A better fallback for either one can rule out the other's favorite, or make a threat to leave believable.

### Contrasting Cases

#### Case 1: The reorganization that stalled

Two support teams are merged. The new chart puts Omar over the combined team, with sign-off authority. The heads trade well: Ines keeps her team's weekend rules, which she values most, and Omar gets his ticket system. A memo calls it a win for both.

Six weeks later nothing has moved. Six new hires still have to be divided, and each head wants more. Ines's two specialists are the only people who can run the billing queue, and they can stay under their old reporting line if talks fail. That is tolerable for Ines and severe for Omar. She claims four of the six hires.

The chart showed who could sign. It did not show who could better afford no agreement.

#### Case 2: The early announcement

A software firm and a reseller settle a useful trade, but not the reseller's revenue share. Then the software firm's chief executive posts that the partnership is "done, and a win for everyone."

Walking away would now mean a public retraction for the software firm. Its no-deal consequence has worsened, while the reseller's has not. The reseller holds out for the highest share. Saying "talks are advanced" would have kept a way out.

#### Non-example: Emailed invoices

A supplier and a buyer switch from mailed invoices to email. Both save time, neither gives anything up, and no money changes hands between them. Both rank email first, so there is nothing to claim.

|  | Reorganization | Announcement | Emailed invoices |
| --- | --- | --- | --- |
| Value created? | Yes | Yes | Yes |
| Opposite rankings left? | Yes, over hires | Yes, over revenue share | No |
| What shaped the split? | Uneven fallbacks | A self-inflicted loss of room to leave | No split to make |

### Final Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why two parties must rank different no-waste deals in opposite order. Then say whether any two members of a three-party group must do the same.

> [!check]- Answer & Why  
> If one party prefers X to Y and the other does not prefer Y, then X helps someone and hurts neither, so Y is wasteful. That contradicts the starting condition. Therefore the other must prefer Y.
>
> With three parties, **no**. Gains of (30, 30, 10) and (20, 20, 40) can both be no-waste: the first two parties agree on their ranking, and the third pays for the switch. This is one reason two parties may side together against another.

> [!question] 2. Discrimination  
> Which situation is a choice among no-waste deals?
>
> - (a) Two managers swap meeting slots. Each gets a preferred time, and nothing else is affected or open.
> - (b) A landlord and tenant have settled the best possible terms on everything else. Several rents remain acceptable to both.
> - (c) Two partners split weekend duty and client calls evenly, although one would happily take more weekends to drop calls that the other enjoys.

> [!check]- Answer & Why  
> **(b).** A higher rent helps the landlord exactly by taking from the tenant, and all other waste is gone.
>
> (a) has created value and leaves nothing to divide. (c) still has waste: a trade could help one or both without hurting either, so look for it. The claiming question may follow.

> [!question] 3. Novel transfer  
> A memo reads: "Design and Engineering have agreed a trade that helps both. Only the split of 10 contractor weeks remains. As this is a win-win, we expect agreement by Friday."
>
> You also learn that Engineering has an outside vendor who could replace Design's help, while Design has a launch in two weeks and no substitute. Who is likely to claim more? Why is the memo mistaken? Name two honest moves for Design.

> [!check]- Answer & Why  
> **Engineering is likely to claim more.** It has a better alternative and less time pressure. This is a likely result, not a certain one.
>
> **The memo treats "both gain" as "both agree on the split."** Every contractor week given to one team is taken from the other.
>
> **Possible moves:** find a real substitute for Engineering's help (improves Design's BATNA); open first with a specific split and a reason tied to the work (anchor); offer Engineering something that lets it concede without appearing to back down (face-saving step). An invented substitute would be a bluff that could be checked and exposed.

> [!question] 4. Spiral link  
> Mara and Teo keep the traded terms, and price can now be any amount. State the zone of possible agreement, the surplus, and the price that splits it equally. What kind of bargaining remains?

> [!check]- Answer & Why  
> The zone runs from **$1,900 to $2,450**, so the surplus is **$550**. The equal split is **$2,175**, giving each $275.
>
> What remains is **distributive (fixed-total) bargaining**, the single-number contest from *Forty Rounds Over One Number*. The total was enlarged first and is now fixed. An equal split is one possible outcome; nothing in the trade requires it.

### Retention Anchors

**Primitives**

- **No-waste deal:** no available deal helps one side without hurting another.
- **Claiming the created value:** influencing which of those deals is chosen.

**Causal links**

- Priority differences → package trade → more joint value
- Waste removed → any further gain for one comes from the other (two parties)
- Better BATNA, believed commitment, or well-placed anchor → likely shift in the split
- Public promise made too early → harder to leave → weaker claiming position

**Refuted**

- "Win-win ends the conflict." It can widen the range being fought over.
- "Sophisticated negotiators do not claim." A creator who neglects claiming can end up with less than before.
- "The org chart tells you who gets more." Sign-off authority and fallback strength are different things.

**One line to keep:** Grow the loaf together, then watch the knife.
