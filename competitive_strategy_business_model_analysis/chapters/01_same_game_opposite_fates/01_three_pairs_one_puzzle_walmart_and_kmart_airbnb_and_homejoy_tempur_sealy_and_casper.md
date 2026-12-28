## Three Pairs, One Puzzle: Walmart and Kmart, Airbnb and Homejoy, Tempur Sealy and Casper

### Advance Organizer

You already have the measuring tools: profit margin, return on capital and business model. This chapter asks **why two firms playing what looks like the same game can end up far apart**.

This unit does not fully answer that. It teaches you to state the puzzle precisely and to throw out weak answers.

| Where you have been | This unit | Coming next |
| --- | --- | --- |
| Measuring one business | Comparing two businesses and filtering explanations | How rivals compete profit away |

**Refreshers**

- **Is this profit good enough?** A profit is good enough only if the return on invested capital beats the cost of capital.
- **Chains, channels and business models:** A business model is who pays, for what, through which route, and what it costs to deliver.
- **Reading company descriptions:** Separate what a firm *did* from the praise or blame attached to it.

---

> [!question] Entry Prediction  
> Write one likely cause for each winner's advantage. Keep your answers, because you will test them.
>
> 1. **Walmart and Kmart:** two US discount store chains, selling everyday goods at low prices.
> 2. **Airbnb and Homejoy:** two online platforms (services that connect two groups). Airbnb connects guests with hosts. Homejoy connected households with home cleaners.
> 3. **Tempur Sealy and Casper:** two mattress sellers. Casper became famous for selling a mattress online, squeezed into a box. Tempur Sealy was a long-established mattress maker.

> [!check]- Answer & Why  
> There is no grade yet. Common guesses are "better leaders", "moved first", "stronger brand", "better technology" and "more users".
>
> Each guess is only a candidate. It can explain a difference only if the winner had something that the loser lacked, or had clearly more of it. You cannot know that by looking at the winner alone.

---

### Intuition to Formalism

#### Concrete: two chains that looked like twins

Walmart and Kmart sold the same products, chased the same customers and both dated from 1962. As late as fiscal 1987 (a fiscal year is a company's 12-month accounting year), Kmart was well ahead, with $25.63 billion in sales against $15.96 billion, and 2,223 discount stores against 1,198. [college.cengage.com](https://college.cengage.com/accounting/resources/students/readings/06-read.html)

The larger chain is the one that later went bankrupt.

#### Worked example: Walmart and Kmart, step by step

**Step 1. Choose a fair pair.** Same trade, same period.  
*Why:* this holds the economy and the type of customer roughly constant, so they are less likely to explain the difference.

**Step 2. State the gap in numbers.** I use the year ending January 2001, the last full year before Kmart's bankruptcy year.

- Walmart had $191.3 billion in net sales and $6.3 billion in net income. [chiefmarketer](https://www.chiefmarketer.com/mass-merchandisers/)
- Kmart lost $244 million on $37 billion of sales. [baltimoresun](https://baltimoresun.com/news/bs-xpm-2002-05-16-0205160422-story.html)

$$
\text{Walmart margin} = \frac{6.3}{191.3} \approx 3.3\% \qquad \text{Kmart margin} = \frac{-0.244}{37.0} \approx -0.7\%
$$

The gap is about **4 percentage points** (the simple difference between two percentages). On Kmart's sales, that is roughly $1.5 billion a year.  
*Why:* "Walmart did better" cannot be tested. A number can.

**Step 3. Check that the gap lasts.**

- In fiscal 1987, one later essay drawing on company filings reports that Walmart kept 7.4% of sales as operating margin and Kmart 4.5%. Operating margin is profit before interest and tax, per dollar of sales. [linxule](https://linxule.com/writing/seam-02-the-saturday-meeting)
- In the year after our comparison, Kmart lost $2.42 billion and was pushed into bankruptcy. [baltimoresun](https://baltimoresun.com/news/bs-xpm-2002-05-16-0205160422-story.html)

*Why:* one bad year can be luck. A gap seen across many years needs a lasting explanation. These are selected years and two different measures, so this is good evidence, not a complete year-by-year record.

**Step 4. List causes, then test each against the loser.**

| First-guess cause | Did Kmart have it too? | Verdict |
| --- | --- | --- |
| Discount store format | Yes | Reject |
| Head start | Yes: same year, and more stores for a long time | Reject |
| Large size | Yes: larger in 1987 | Reject |
| Where stores were placed around warehouses | Not in the same way | **Keep as suspect** |
| Spending on trucks, warehouses and stock-tracking systems | Apparently much less effective | **Keep as suspect** |

The two suspects have support. Walmart invested heavily in trucks and distribution centers and placed its stores around them, which cut costs. A distribution center is a warehouse that restocks nearby stores. [college.cengage.com](https://college.cengage.com/accounting/resources/students/readings/06-read.html)

**Step 5. Stop at "suspect".** One pair can rule causes out. It cannot prove that a remaining cause did the work, or explain why Kmart did not do the same.

#### Representational: the filter

```mermaid
flowchart TD
    A["Choose a pair: same trade, comparable period"] --> B["State the profit gap in numbers"]
    B --> C{"Does the gap last?"}
    C -- "No or unknown" --> D["Gather more periods before explaining"]
    C -- "Yes" --> E["Name a first-guess cause"]
    E --> F{"Did the loser have it to a similar degree?"}
    F -- "Yes" --> G["Reject it"]
    G --> E
    F -- "No" --> H["Keep it as a suspect"]
    H --> I["Log it and test it in later chapters"]
```

#### Abstract: the rule

Three ideas make up the method.

- **Paired-case contrast:** compare a winner and a loser that attempted similar things under similar conditions.
- **Persistent profit gap:** a difference in profit margin or return on capital that lasts over several periods. This is the thing to be explained.
- **Survivorship trap:** drawing lessons about success from the survivors only, while the firms that failed are out of sight.

$$
\text{Cause } X \text{ is a suspect only if: winner had } X, \text{ and loser lacked it or had clearly less}
$$

Passing this test makes $X$ **possible**, not **proven**.

---

### First-Principles Mechanism and Misconceptions

#### Why the loser matters

A cause is something that changes the result. If both firms had trait $X$ and got opposite results, then $X$ by itself did not separate them.

There are two limits. First, a trait both firms had may still be **necessary**: both chains needed stores, but stores do not explain the gap. Second, it might matter **in combination** with something only the winner had. "Reject" means "reject as a stand-alone explanation".

#### Why winners alone mislead

The numbers below are **invented for illustration**. Suppose 100 startups try the same idea, and you ask whether each had bold founders.

|  | Had bold founders | Total firms | Share with the trait |
| --- | --- | --- | --- |
| Survived | 9 | 10 | 90% |
| Failed | 81 | 90 | 90% |

Interview only the 10 survivors and you find that 90% had bold founders. It looks like a secret of success. But the failures had it just as often, and 10% of firms survived in both the bold group (9 of 90) and the other group (1 of 10). The trait told you nothing.

<!-- tapestry-visual:start id=ch01.it01.v1 -->
![A few shopfronts with orange flags float above a waterline while many more shopfronts with the same flags are sunk beneath it.](Attachments/ch01_it01_v1.jpg)
*The flag looks like a winning trait only if you never look below the water.*
<!-- tapestry-visual:end id=ch01.it01.v1 -->

In the picture, floating shops are survivors, sunken shops are failures, and the flag is a shared trait. The analogy breaks in two places. Sunken shops sit intact, but failed firms often leave few records. Real firms also do not split neatly into afloat and sunk, since some limp on or get bought.

#### Misconception 1: "Winners win through better leaders, hustle or culture"

> [!question] Predict  
> A friend says, "Homejoy failed because its team did not work hard enough." What would you need to see before accepting this?

> [!check]- Answer & Why  
> **Refute:** You would need evidence that Airbnb's team did something observably different. "Worked harder" is usually judged *after* the result: winners get called determined and losers careless. Homejoy's chief executive was reportedly its first cleaner and cleaned houses herself, which does not look like a shortage of effort.  
> [Wikipedia](https://en.wikipedia.org/wiki/Adora_Cheung)  
> **Repair:** Leadership can matter, but name the **decision** the leader made. Then ask whether the loser made it too, and what it did to price, cost or repeat purchases.

#### Misconception 2: "Study the best firms and you learn what causes success"

The table of bold founders above refutes this. **Repair:** for each admired habit, go looking for failed firms that had it.

#### Three related shortcuts

| Shortcut | The case against it | Better question |
| --- | --- | --- |
| "Running things well *is* the strategy" | "Walmart was better run" mostly restates the gap. | What did it do differently, and why did Kmart not do the same? |
| "Moving first gives a lasting lead" | Kmart matched Walmart's start year and was bigger for years. | What did the head start build that the other firm could not get? |
| "Network effects protect you automatically" (a network effect means a service gets more useful as more people join) | Homejoy also had two groups that could attract each other. | After two people are matched, do they still need the service? |

One counterexample is enough to defeat "automatically" or "always". It does not show that running well, moving first or network effects never help.

---

### Contrasting Cases

#### Case A: Airbnb and Homejoy

**The gap.** Homejoy raised $40 million from investors and shut down in July 2015, unable to raise more. In 2025, Airbnb reported $12.2 billion in revenue and $2.5 billion in net income, a margin of about 21%. [Cleaning Startup Homejoy Shuts Down, Blames Worker Classification Lawsuits +2](https://www.entrepreneur.com/growing-a-business/cleaning-startup-homejoy-shuts-down-blames-worker/248579)

This gap is **weaker evidence** than Walmart and Kmart. The years differ, I have no comparable accounts for Homejoy, and Airbnb itself lost money for years.

**The loser's story.** Homejoy's chief executive called lawsuits over whether cleaners were really employees the deciding factor. Former employees pointed to repeat business: by their account, only about 15% to 20% of customers booked again within a month, while the rival Handy reported more than 35%. The same report notes that Homejoy sometimes kept close to half the fee, giving cleaners and customers a reason to deal directly. [Fox News](https://www.foxnews.com/us/cleaning-startup-homejoy-shuts-down-blames-worker-classification-lawsuits)[medium](https://medium.com/@sungmoon/why-quality-customers-matter-fc841806af04)

> [!question] Faded example: you do the filtering  
> Mark each candidate **reject** or **suspect**, and say why.
>
> 1. Online platform connecting two groups
> 2. Funded by outside investors
> 3. Customers have a reason to come back *through the platform* each time
> 4. Freedom from lawsuits about workers' employment status

> [!check]- Answer & Why
>
> 1. **Reject.** Both had it, so "it is a platform" cannot explain the split.
> 2. **Reject.** Both raised money from investors.
> 3. **Suspect.** A household that likes its cleaner can book the same person directly. A traveller often wants a different home in a different city, so the search service stays useful. **[Inference]** This contrast is a reasoned explanation, not something this comparison proves.
> 4. **Suspect.** It is the chief executive's own account. Airbnb faced legal fights too, over rental rules, so compare the *type and effect* of the legal problem and not just "had lawsuits".
>
> Two accounts of one failure can both remain suspects. Do not pick the tidier story just because it is tidier.

#### Case B: Tempur Sealy and Casper

In 2019, Casper had revenue of $439.3 million and a net loss of $93.0 million. Tempur Sealy had net sales of $3,106.0 million and net income of $189.5 million. The year before also showed a split: Casper lost $92.1 million on $357.9 million, while Tempur Sealy earned $100.5 million on $2,702.9 million. [businesswire](https://www.businesswire.com/news/home/20200319005169/en/Casper-Reports-Fourth-Quarter-and-Full-Year-2019-Results)[sec](https://www.sec.gov/Archives/edgar/data/1206264/000120626420000079/tpx-20191231x10k.htm)

Here is where each 100 cents of 2019 sales went. I calculated the shares from company figures: Casper's gross profit and selling and marketing cost, and Tempur Sealy's 43.2% gross margin and advertising and other selling costs. "Gross profit" is what remains after paying for the product itself. [Sec +2](https://www.sec.gov/Archives/edgar/data/1598674/000110465920035569/tm2013160d1_ex99-1.htm)

| Cents per dollar of sales | Tempur Sealy | Casper |
| --- | --- | --- |
| Left after product cost | 43.2 | 49.0 |
| Selling and marketing | 21.5 | 35.2 |
| Everything else (found by subtraction, including overheads, interest and tax) | 15.6 | 35.0 |
| Net profit or loss | +6.1 | −21.2 |

> [!question] Faded example: gap and filter
>
> 1. Calculate the net margin gap for 2019 and for 2018.
> 2. Test this claim: "Tempur Sealy won because it kept more of each sale after making the mattress."
> 3. Name one suspect.

> [!check]- Answer & Why
>
> 1. In 2019: $6.1 - (-21.2) = 27.3$ points. In 2018: Tempur Sealy $\approx 3.7\%$, Casper $\approx -25.7\%$, a gap of about **29.4 points**. It appears in both years.
> 2. **Reject.** Casper kept *more* after product cost, 49.0 cents against 43.2. The gap opens further down the table.
> 3. Possible suspects: Casper spent far more per sales dollar to win sales, or its other costs were spread over far fewer sales (think fixed cost). Its youth and drive to grow are also a competing suspect. The table shows **where** the money went, not yet **why**.

Casper was later bought by a private investment firm at $6.90 a share, and in 2024 became a subsidiary of the foam maker Carpenter. Tempur Sealy renamed itself Somnigroup International in 2025. [casper s new owner is betting on a comeback will it work +2](https://businessofhome.com/articles/casper-s-new-owner-is-betting-on-a-comeback-will-it-work.html)

Note what else fails the test. "Sold online" and "had its own stores" do not separate them alone, because Tempur Sealy also sold directly to shoppers and ran stores.

#### Examples beside non-examples

| Comparison | Valid paired-case contrast? | Why |
| --- | --- | --- |
| Walmart and Kmart, same years | Yes, strong | Same trade and period, with published accounts |
| Airbnb and Homejoy | Usable, weaker | Similar platform design, but different services, years and data |
| "Habits of ten great retailers" | **No** | No losers, so it invites the survivorship trap |
| Walmart and Airbnb | **No** | Different trades, so too many things differ at once |
| Two shops, one good week against one bad week | **No** | No lasting gap has been shown |

---

### Exit Check

Answer without looking back.

> [!question] 1. Mechanism recall  
> Why does a cause shared by winner and loser fail to explain the gap? What can you still *not* conclude about a cause that passes?

> [!check]- Answer & Why  
> If both had it and results differed, it did not separate them on its own. It may still be necessary, or matter in combination with something else. A cause that passes is only a suspect: it could be coincidence, or a result of success instead of its source. A rich firm can afford expensive technology *because* it already earns more.

> [!question] 2. Discrimination  
> Which study best avoids the survivorship trap?
>
> - A: Interview the founders of 20 thriving snack brands.
> - B: Follow all 20 snack brands that launched online in one year, including those that closed.
> - C: Compare the best snack brand with the best software firm.

> [!check]- Answer & Why  
> **B.** Membership is fixed at the start, so failures stay in view. A sees only survivors, however many it interviews. C has no loser and no common trade.

> [!question] 3. Novel transfer  
> PawPath, a dog-walking app, pitches: "We win because we launched first in our city, our founders work nonstop, and more walkers attract more owners."
>
> You learn that LeashLoop was first in a similar city, had hard-working founders and had many walkers and owners, then closed. Owners usually wanted the same walker every week.
>
> Which claims survive as explanations? What move by users could break PawPath's model, and what would you check?

> [!check]- Answer & Why  
> **None of the three survives as a stand-alone reason.** LeashLoop had a first-in-city launch, effort and both groups of users. That does not prove these are useless, only that the pitch has not shown why PawPath's result would differ.
>
> **The threat:** an owner and a walker meet through the app, then arrange payment directly and skip the fee. Check how often matched pairs keep booking through PawPath, and what the app gives them that direct dealing does not. PawPath's lasting profit is **unproven**, not disproven: you also have no profit figures yet.

> [!question] 4. Spiral link: return on capital  
> Firms X and Y each have $200 million in sales and $10 million in profit, every year for five years. X has $50 million of invested capital and Y has $200 million. The cost of capital is 10%. Is there a gap to explain?

> [!check]- Answer & Why  
> **Yes.** Both margins are $10/200 = 5\%$. But X returns $10/50 = 20\%$ and Y returns $10/200 = 5\%$. X is 10 points above its cost of capital and Y is 5 points below it, despite showing a profit. A margin comparison alone would miss a persistent gap of 15 points.

#### Your case log

Copy this and add your entry prediction. Revisit it as later chapters give you sharper tests.

| Pair | Gap to explain | My first guess | Did the loser have it? | Current suspect |
| --- | --- | --- | --- | --- |
| Walmart and Kmart | About 4 margin points (year to January 2001) |  |  |  |
| Airbnb and Homejoy | 21% margin (2025) against closure (2015) |  |  |  |
| Tempur Sealy and Casper | About 27 margin points (2019) |  |  |  |

---

### Retention Anchors

**Primitives**

- **Paired-case contrast:** a winner and a loser attempting similar things.
- **Persistent profit gap:** a lasting difference in margin or return on capital.
- **Survivorship trap:** learning only from firms still visible.

**Causal edges**

- Loser had it too → reject it as a stand-alone cause.
- Loser lacked it → suspect, not proof.
- Study only survivors → shared traits can pose as causes.

**Refuted shortcuts**

- Praise for leaders, hustle or culture is not a tested cause until you name what was done differently.
- A winners-only study cannot show what separates winners from losers.
- "Well run" restates success unless you identify the difference behind it.
- A head start does not guarantee a lasting lead.
- Having a network effect does not guarantee protection.
