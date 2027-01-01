## Counts, Shares, and Base Rates

> **[Unverified] This label covers the whole unit for one reason.** The Facebook figures below are the company's own estimates, reported to the US Congress in 2017. I cannot verify them independently. The other cases are invented for practice and marked as such.

### Advance Organizer

**Goal.** Turn a big raw number into a share of a stated total, then compare two shares correctly.

**What you need first.** You need to add, subtract, multiply and divide with a calculator, here mostly dividing a smaller number (the part) by a larger one (the whole).

**When to use this.** Use it whenever a headline, campaign report or platform statement says "millions saw it", "posts doubled" or "most of them were X".

Three warm-ups come first, because everything later depends on them.

- **Big numbers.** A million is 1,000,000. A billion is a thousand millions. A trillion is a thousand billions.
- **Decimals.** If you scroll past 20 posts and 5 are from news outlets, then $5 \div 20 = 0.25$. The result is below 1 because the part is smaller than the whole.
- **The word "share".** Here it means *a part measured against its whole*. It does not mean the share button.

> [!question] Entry Prediction
>
> 1. Facebook estimated that about 126 million people may have been served at least one story from Pages tied to a Russian organization, the Internet Research Agency, over about two years. Of all the stories Americans were served on Facebook in that period, how many in every 100 do you guess came from those Pages: about 30, about 5, or less than 1?
> 2. Support for something rises from 2% to 3%. By what percent did the number of supporters grow, if the group stays the same size? [judiciary.senate.gov](https://www.judiciary.senate.gov/download/stretch-responses-to-questions-for-the-record?download=1)

> [!check]- Answer & Why
>
> 1. **Less than 1**, and by a very wide margin. A large number of people getting *at least one* story is different from those stories filling much of anyone's feed.
> 2. **50%.** Out of 1,000 people, supporters go from 20 to 30. The 10 extra people are half of the original 20.
>
> If you guessed differently, that is the gap this unit closes.

### Conceptual Why + Worked Example

#### Step A: Count versus rate

A **count** says how many: 40 complaints. A **rate** says how many *relative to something else*: 40 complaints per 2,000 customers. A share is one kind of rate, where the part sits inside the whole.

Why bother? The same count can be huge or tiny depending on the whole.

<!-- tapestry-visual:start id=ch00.it03.v1 -->
![A small jar and a huge tank contain the same number of red marbles; red fills much of the jar but is barely visible in the tank.](Attachments/ch00_it03_v1.webp)
*Same count, different whole, different share.*
<!-- tapestry-visual:end id=ch00.it03.v1 -->

In the picture, red marbles are the posts you care about, and all the marbles are everything served. The picture breaks down in one way: marbles stay in one container, but one post can be served to many people many times.

Here is the routine for every case in this unit.

```mermaid
flowchart TD
    A["A headline gives a count"] --> B["Name what is counted"]
    B --> C{"Is there a matching total?"}
    C -- "No" --> D["Stop: the share is unknown"]
    C -- "Yes" --> E["Divide part by whole"]
    E --> F["Multiply by 100 or 1,000"]
    F --> G["Compare with another share or a base rate"]
```

A **matching** total counts the same kind of thing, in the same place, over the same period.

#### Worked Example 1: The 126 million

Facebook's general counsel, Colin Stretch, gave Congress these figures:

- The organization's Pages made about 80,000 posts. [judiciary.senate.gov](https://www.judiciary.senate.gov/download/stretch-responses-to-questions-for-the-record?download=1)
- About 126 million people may have been served something from those Pages.
- From 2015 to 2017, Americans on Facebook were served over 33 trillion stories. [intelligence.house.gov](https://intelligence.house.gov/UploadedFiles/Prepared_testimony_of_Colin_Stretch_from_Facebook.pdf)
- The organization's content was about 1 out of 23,000 pieces of content in News Feed. [judiciary.senate.gov](https://www.judiciary.senate.gov/download/stretch-responses-to-questions-for-the-record?download=1)

**1. Name what each number counts.** 126 million counts *people*. 33 trillion counts *stories served*. 80,000 counts *posts written*.  
*Why:* you cannot divide people by stories. The answer would describe nothing.

**2. Use the matched share.** Facebook reported 1 in 23,000, comparing content with content.  
*Why:* this answers "how much of the feed was it?"

**3. Convert it.**

$$
1 \div 23{,}000 \approx 0.0000435
$$

**4. Scale it.** **Percent** means "per hundred", so multiply by 100: about $0.0043\%$. A **per-thousand figure** means "out of every 1,000", so multiply by 1,000: about $0.043$ stories per thousand.  
*Why:* scaling changes how the share is written, not its size.

**5. Ask the people question separately.** "What share of people got at least one?" has people on top and people on the bottom. NBC News described 126 million as roughly one-third of the nation's population. [NBC News](https://www.nbcnews.com/news/us-news/russian-backed-election-content-reached-126-million-americans-Facebook*-says-n815791)

| Question | Unit | Answer |
| --- | --- | --- |
| How many people may have been served at least one? | People | Roughly a third of the population |
| How much of all served content was it? | Stories | About 1 in 23,000 |

**The misconception to drop:** "126 million, so it was a large part of what people saw." The count was large *and* the share of content was tiny. Both can be true.

"Served" also does not mean "seen". Facebook's testimony acknowledged that it does not know how many of those people actually saw one. [CBS News](https://cbsnews.com/philadelphia/news/facebook-estimates-126-million-people-were-served-content-from-russia-linked-pages)

**Incentive check.** These figures came from the platform that carried the content. [Inference] A platform answering for a problem on its own service may prefer the figure that sounds smallest. That is a reason to check which whole was chosen, and it does not show the figure is wrong.

> [!question] Checkpoint 1  
> In your own words: why can "a third of people" and "1 in 23,000 stories" describe the same campaign without contradicting each other?

> [!check]- Answer & Why  
> They have different wholes. One asks how many *people* got at least one story. The other asks how many of *all stories* came from the campaign. A person can get one such story among many thousands of others. If this is unclear, reread Step A before going on, since the next steps compare shares.

#### Step B: Percent versus percentage point

We need this now because once you have two shares, you will want to say how far apart they are. There are two different ways to say it.

**Invented case.** A local news outlet finds that 2% of its readers pay for a subscription. A year later, 3% do. It has 1,000 readers both years.

|  | Year 1 | Year 2 |
| --- | --- | --- |
| Share paying | 2% | 3% |
| People paying (of 1,000) | 20 | 30 |

- **Percentage points** measure the *gap* between two percents: $3 - 2 = 1$ point.
- **Percent change** measures the gap *compared with where you started*: $1 \div 2 = 0.5$, and $0.5 \times 100 = 50\%$.

*Why it matters:* at the same price per subscriber, subscription revenue rose by half. Calling this "a 1% increase" is wrong. A 1% increase on 20 payers would give only 20.2 payers on average.

> [!question] Checkpoint 2  
> A share falls from 10% to 8%. Give the change in points and in percent.

> [!check]- Answer & Why  
> It fell **2 percentage points**, which is a **20% fall**. The gap is $10 - 8 = 2$. Compared with the start, $2 \div 10 = 0.2$. Always divide by the *starting* value.

#### Step C: Base rate

The **base rate** is how common something is in the whole relevant group, before you zoom in on special cases. You need it to judge whether a share is surprising.

**Invented case.** A report says: "80% of accounts spreading a false rumor were under a year old. New accounts are the problem!"

**1. Find the base rate.** On this app, 75% of *all* accounts are under a year old.  
*Why:* if new accounts are most of the app, they will tend to be most of almost any group on it.

**2. Compare.** $80\% - 75\% = 5$ percentage points. The rumor spreaders are only somewhat newer than usual.

**3. Check with per-thousand figures.** Suppose there are 1,000,000 accounts and 500 spread the rumor.

| Account age | All accounts | Spreaders | Per thousand |
| --- | --- | --- | --- |
| Under a year | 750,000 | 400 | $400 \div 750{,}000 \times 1{,}000 \approx 0.53$ |
| A year or more | 250,000 | 100 | $100 \div 250{,}000 \times 1{,}000 = 0.40$ |

New accounts spread it somewhat more often, and older accounts spread it too.

If the base rate had been 10% instead, the same 80% would be 8 times the usual share. **The 80% means little until you know the base rate.**

### Faded Example

**Invented case.** A video app finds a group of fake accounts working together. The headline reads: "Fake group's videos nearly double!"

|  | Week 1 | Week 2 |
| --- | --- | --- |
| Videos shown from the group | 8,000 | 15,000 |
| All videos shown | 2,000,000 | 2,500,000 |

> [!question] Fill in the blanks
>
> 1. Week 1 share: $8{,}000 \div 2{,}000{,}000 = 0.004$, which is $0.4\%$, or $4$ per thousand. *(done for you)*
> 2. Week 2 share: ______ %, or ______ per thousand.
> 3. Change in percentage points: ______
> 4. Percent change in the share: ______
> 5. Why does the share grow less than the count? ______

> [!check]- Answer & Why  
> 2. $15{,}000 \div 2{,}500{,}000 = 0.006$, which is **0.6%**, or **6 per thousand**.  
> 3. $0.6 - 0.4 =$ **0.2 percentage points**.  
> 4. $0.2 \div 0.4 = 0.5$, a **50% rise**.  
> 5. The count rose by 7,000 on a start of 8,000, which is 87.5%. The total number of videos grew too, so part of the count's rise came from a bigger whole.
>
> A fair headline: "Fake group's share of videos rises from 0.4% to 0.6%."

### Boundary Conditions & Failure Modes

| When the routine breaks | What goes wrong | What to do |
| --- | --- | --- |
| No total is given | You are tempted to guess one | Say the share is unknown |
| Units differ | People get divided by stories | Match people with people, content with content |
| Periods differ | A two-year count sits over a one-day total | Match the time window |
| The start is very small | 2 complaints becoming 6 is "up 200%" | Report the counts beside the percent |
| One overall share | It can hide that some people got far more than others | Ask for shares within groups |
| Share is read as effect | "Tiny share, so harmless" or "millions, so brainwashed" | Treat effect as a separate question |

The last row matters most. A share tells you **how much was served**. It does not tell you whether anyone noticed it, believed it or changed their mind. Neither the 126 million nor the 1 in 23,000 settles that.

### Exit Check (Unassisted Problem & Transfer)

Work these without looking back.

> [!question] Problem (invented case)  
> A platform is criticized after its report shows it removed 3,000,000 rule-breaking posts this month, up from 2,000,000 last month. Total posts went from 500,000,000 to 1,000,000,000. A headline says: "Rule-breaking surges 50%." Assess it using shares, percentage points and percent change.

> [!check]- Answer & Why
>
> - Last month: $2{,}000{,}000 \div 500{,}000{,}000 = 0.4\%$, or 4 per thousand.
> - This month: $3{,}000{,}000 \div 1{,}000{,}000{,}000 = 0.3\%$, or 3 per thousand.
> - The share of posts removed **fell 0.1 percentage points**, a **25% fall**.
>
> The count of removals did rise 50%, but total posting doubled. Also, these are *removed* posts. A change in how strictly the platform finds and removes posts could move this number, so it does not measure all rule-breaking.

> [!question] Transfer (invented case)  
> A news site's manager says: "Of 1,000 new subscribers, 700 came from a social app and 300 from search. The app is much better at turning visitors into subscribers, so let's spend our budget there." Visitors were 80,000 from the app and 20,000 from search. Is the manager right?

> [!check]- Answer & Why  
> **No.** The 70% must be compared with the app's base rate among visitors, which is $80{,}000 \div 100{,}000 = 80\%$.
>
> - App: $700 \div 80{,}000 \times 1{,}000 = 8.75$ per thousand.
> - Search: $300 \div 20{,}000 \times 1{,}000 = 15$ per thousand.
>
> Search visitors subscribed more often. The app supplied more subscribers because it supplied far more visitors. This alone does not settle the budget: you would also need each source's cost and how many more visitors the money would bring.

### Retention Anchors

**Decision triggers**

- You see "millions": ask **"out of how many, of what?"**
- You see "up X%": ask **"from what starting value, and did the total change?"**
- You see "most of them were X": ask **"how common is X in the whole group?"**

**Things that stay true**

- Share = part ÷ whole, with matching units, place and period.
- Percent is per 100. A per-thousand figure is per 1,000.
- Points are the gap between two percents. Percent change is that gap divided by the start.

**Error traps**

- A large count is not automatically a large share.
- 2% to 3% is **1 point** and a **50% increase**.
- A share of content is not a measure of persuasion.
