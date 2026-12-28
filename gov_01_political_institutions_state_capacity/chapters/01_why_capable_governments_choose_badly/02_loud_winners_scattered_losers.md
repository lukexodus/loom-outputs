## Loud Winners, Scattered Losers

### Advance Organizer

This chapter asks why capable governments make choices that look bad. In the Crop Board unit, you tested the **ignorance story**: if officials choose badly only because they don't know better, good information should change the choice.

This unit gives you a rival **incentive explanation**, one that can hold even when everyone has the facts. It helps you predict **who will bother to fight** over a policy. In *Counting Who You Need*, you counted how many decision-makers a change requires. Now you ask who has a reason to work on them.

> [!question] Entry Prediction  
> A government rule raises the price of a food. Each year it costs about $3 billion, spread over about 340 million people. It delivers about $2 billion to about 14,000 farms. Government auditors publish these facts.
>
> Over the following years, is the rule more likely to be **repealed** or to **survive**? Write down your choice and one reason.

> [!check]- Answer & Why  
> **Survive.** These are rounded figures for the US sugar program. A 2025 law raised its raw cane sugar support rate from 19.75 to 24 cents a pound.  
> [world-grain](https://www.world-grain.com/articles/21635-us-farm-industry-groups-applaud-funding-megabill)  
> If you picked "repealed" because losers outnumber winners, hold on to that reasoning. You will test it below.

### Intuition to Formalism

#### Concrete: the sugar rule

The US government limits how much cheaper foreign sugar can enter the country and guarantees support for domestic sugar prices. The result is costlier sugar.

The Government Accountability Office (GAO), which audits programs for Congress, reported in 2023 that the program costs consumers about $2.5 to $3.5 billion a year, while producers gain about $1.4 to $2.7 billion. The losses exceed the gains by roughly $1 billion a year. [gao](https://www.gao.gov/assets/gao-24-106144-highlights.pdf)

So why would a rule that loses money overall keep going?

#### Worked example: divide before you compare

| Step | Winners | Losers | Why this step |
| --- | --- | --- | --- |
| 1. Take each total (rough midpoint) | $2 billion | $3 billion | Totals show how much is at stake overall |
| 2. Count who shares it | about 14,000 farms | about 340 million people | A total does not act; people and firms do |
| 3. Divide | about **$143,000** per farm | about **$9** per person | This is what each one has a reason to fight over |
| 4. Compare with the cost of acting | Worth paying someone to lobby | Not worth a free Saturday | Fighting takes time and money |
| 5. Predict | Organize and keep at it | Mostly stay quiet | Officials hear far more from one side |

"Lobby" means trying to persuade officials. A farm's stake is about 16,000 times a person's.

These are averages, so treat them as rough. GAO counted about 14,000 sugar farms in 2022, but farms differ greatly in size. Sugar processors share in the producer gain, and food manufacturers pay part of the consumer cost. The lesson survives the roughness because the gap is so large. [gao](https://www.gao.gov/assets/d24106144.pdf)

#### Representational: two paths from one rule

```mermaid
flowchart TD
    R["Rule keeps sugar prices high"]
    R --> G["Gain: about $2 billion<br/>shared by about 14,000 farms"]
    R --> L["Loss: about $3 billion<br/>shared by about 340 million people"]
    G --> GS["Large stake each<br/>about $143,000"]
    L --> LS["Small stake each<br/>about $9"]
    GS --> GA["Farms pay, organize, show up"]
    LS --> LA["Most people do nothing"]
    GA --> D["Lawmakers hear mainly from one side"]
    LA --> D
    D --> K["Rule is likely to stay"]
```

#### Abstract: the rule

$$
\text{stake per head} = \frac{\text{one side's total gain or loss}}{\text{number sharing it}}
$$

- **Concentrated benefits:** a gain shared by few, so each one gets a lot.
- **Diffuse costs:** a loss spread over many, so each one loses little. ("Diffuse" means thinly spread.)

**Prediction rule:** a side is more likely to organize when its stake per head is large compared with what acting costs. The bigger total and the bigger headcount do not settle this by themselves.

> [!question] Faded example: your turn  
> A town requires a $20 yearly windshield sticker that does nothing for safety. Only 8 approved garages may sell it. There are 40,000 drivers. Assume the garages keep the whole fee.
>
> 1. What is each driver's stake?
> 2. What is each garage's stake?
> 3. Who is likely to show up when repeal is debated?

> [!check]- Answer & Why
>
> 1. **$20** per driver.
> 2. The total is $40{,}000 \times 20 = 800{,}000$ dollars. Split 8 ways, that is **$100,000** per garage.
> 3. **The garages.** A lost evening is a poor trade for a $20 saving, but a sensible one for a $100,000 income. Drivers outnumber garages 5,000 to 1, which does not by itself get any driver to the meeting.

### First-Principles Mechanism & Misconceptions

#### Why small stakes produce silence

Suppose repeal succeeds. Sugar gets cheaper for **everyone**, including people who never lifted a finger. This creates the **free-rider problem**: when you get the benefit of a group's win whether or not you helped, you have a reason to let others do the work. If enough people reason that way, the work never gets done. The economist Mancur Olson made this argument influential in *The Logic of Collective Action* (1965).

So each person's question is not only "What do I gain if we win?" It is "**What does my joining change?**"

The odds and costs below are invented to show the logic:

|  | One person eating sugar | One sugar farm |
| --- | --- | --- |
| Stake per year | $9 | $143,000 |
| Chance its effort changes the result | 1 in 100,000 | 1 in 100 |
| Stake × chance | $0.00009 | $1,430 |
| Cost of joining | $30 | $1,000 |
| Worth joining? | No | Yes |

Even if the eater's odds were 100 times better, the expected gain would be under one cent.

Farms can free-ride too. But each has much more to lose, and in a smaller group it is easier to see who is not helping. Sugar growers also own almost all the processing facilities through cooperatives (member-owned businesses). [Inference] That existing network probably makes organizing cheaper. [aei](https://www.aei.org/american-boondoggle/the-us-sugar-program-a-grinch-who-raids-valentines-day-pockets-every-year/)

#### Why lawmakers respond

A policy needs enough **decision-makers**, not a direct vote of everyone affected. An organized group can return every year, supply arguments, donate to campaigns and mobilize voters in farm areas. A person losing $9 is unlikely to change their vote over it.

> [!question] Predict, then find the flaw  
> "Losers outnumber winning farms by about 24,000 to 1. In a democracy, whatever hurts the majority gets reversed, so this rule will be too."
>
> Which step in this argument fails?

> [!check]- Answer & Why  
> **Refute:** the argument treats a large number of losers as if it were a large number of *active opponents*. Being hurt does not make someone notice, care enough, organize or change their vote. The sugar program has a larger total loss and far more losers, yet its support rate was raised in 2025.
>
> **Repair:** ask "Who has a stake big enough to keep showing up, and can they get enough decision-makers?" A majority **can** win, but something has to make its members act.

#### Is it just ignorance?

Apply your information test. The costs have been public for decades: a GAO report from the early 1990s had already estimated an average yearly cost to sugar users of $1.4 billion. [Inference] Lack of information is therefore a weak explanation on its own. [gao](https://www.gao.gov/assets/rced-93-84.pdf)

A **rival explanation** deserves a test too. Defenders argue that the program protects a domestic food supply from unstable or subsidized foreign competition. Some lawmakers may sincerely believe this. To separate the two, ask a **counterfactual question**: would the support be as strong if the same total gain were thinly spread over millions of producers who never organized?

#### Where the model stops

- **It predicts who organizes, not who certainly wins.** People also act from duty, anger or loyalty.
- **It does not say a policy is bad.** Disaster aid can give a few people a lot at a small cost to many, and still be worth doing.
- **It can miss parts of a real case.** Food manufacturers are fewer and have larger stakes than households. Yet in 2025 the Sweetener Users Association, which represents buyers of sugar, supported the increase. The division above cannot explain why. [thefencepost](https://www.thefencepost.com/news/sugar-industry-wins-higher-support-prices-but-faces-other-problems)

### Contrasting Cases

**Nigeria, January 2012.** The government ended a petrol subsidy (public money that held the pump price down). The price roughly doubled, from 65 to about 140 naira a litre, and bus fares doubled. A nationwide strike led by labor unions and mass protests followed. The government cut the price to 97 naira, a partial reversal. [howwemadeitinafrica](https://www.howwemadeitinafrica.com/p/how-nigeria-s-fuel-price-increase-will-impact-inflation)[nvdatabase.swarthmore.edu](https://nvdatabase.swarthmore.edu/index.php/node/4825)

|  | US sugar (fits the pattern) | Nigeria petrol (losers mobilize) | Misprinted form (non-example) |
| --- | --- | --- | --- |
| Who gains? | Relatively few producers | Public budget, with effects spread widely | Nobody |
| Each loser's stake | Small and hard to notice | Large, sudden, visible | A few wasted minutes |
| Way to act together | Weak for households | Existing unions | Not much needed |
| What to expect | Rule persists | Strong pushback | Likely fixed once someone in charge notices |

The Nigerian losers were many, but their costs did **not feel small**. Unions also lowered the cost of acting together. A large group can overcome free-riding.

The government had a case for the change: it expected to save over 1 trillion naira in 2012. The model explains the pushback without deciding who was right. [CNN](https://edition.cnn.com/2012/01/06/world/africa/nigeria-fuel-protest-explained)

The misprinted form is not this pattern because no concentrated winner is defending it. If it survives, look for another explanation.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a person can want a rule repealed and still do nothing about it.

> [!check]- Answer & Why  
> The person receives the benefit of repeal **whether or not they helped**. Their own effort is unlikely to change the result, and it costs something. Leaving the work to others can therefore make sense for each person, even though the group would gain if many joined. This is the free-rider problem.

> [!question] 2. Discrimination  
> Which case best shows concentrated benefits and diffuse costs?
>
> - **A:** Five firms share a $50 million tax break, paid for by 10 million taxpayers.
> - **B:** Two million car owners each face a new $900 yearly fee that funds general public services.
> - **C:** A rule shifts $10 million from four shipping firms to five port companies.

> [!check]- Answer & Why  
> **A.** Each firm gains $10 million and each taxpayer pays $5.
>
> **B** spreads its costs widely, but $900 is a noticeable stake, so opposition is more plausible.
>
> **C** is concentrated on **both** sides, so expect both to organize.

> [!question] 3. Novel transfer  
> A city limits taxi permits. Its 1,200 permit holders each earn an extra $15,000 a year because of the limit. Its 3 million riders each pay an extra $8 a year. A reformer proposes ending the limit.
>
> Compare the totals, predict who organizes, and suggest one change that could improve the reform's chances.

> [!check]- Answer & Why  
> **Totals:** holders gain $18 million and riders pay $24 million.
>
> **Per head:** $15,000 against $8. Expect permit holders to organize even though riders outnumber them 2,500 to 1 and lose more in total.
>
> **Possible changes:** recruit an existing group with a larger stake (such as employers or hotels), make joining very cheap, or compensate permit holders while phasing out the limit. Each changes someone's stake or cost of acting. Publicizing the $8 may help, but it does not make the $8 larger.
>
> Compensation also raises a fairness question. Some holders may have paid heavily for permits, while taxpayers may object to paying them.

> [!question] 4. Spiral link: counting who you need  
> The taxi repeal needs 5 votes on a 9-member council. Three members firmly support it. The other six are undecided.
>
> How many must reformers win? How many must permit holders keep from supporting repeal? Why is 3 million riders not the number that decides it?

> [!check]- Answer & Why  
> Reformers need **2** of the six. Permit holders must keep **at least 5** of the six from voting yes, because winning over 2 would pass repeal.
>
> The **council** makes the decision. Riders matter to the extent that they affect members' choices. Organized holders may still succeed, but the count shows their task is demanding here: losing only two undecided members defeats them.

### Retention Anchors

**Primitives**

- **Concentrated benefits:** few winners, a large gain each.
- **Diffuse costs:** many losers, a small loss each.
- **Free-rider problem:** enjoying a group's win without helping, which tempts each member to leave the work to others.

**Causal edges**

- Large stake per head → more reason to organize.
- Small stake plus a shared win → more free-riding.
- Lopsided organization → decision-makers hear mostly from one side.
- Large visible losses or an existing organization → a big group is more likely to mobilize.

**Refuted misconception**

- "The majority is hurt, so the rule will be reversed." A majority has to **act** and reach the people who decide.

**Habit:** divide, compare each stake with the cost of acting, then count the decision-makers needed.
