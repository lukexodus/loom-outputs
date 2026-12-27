# Reasoning 01 - Statistical Thinking & Causal Inference

## Syllabus

### Counting Carefully: The Arithmetic Under Every Study
- Out of How Many? Shares and Rates
- Gaps and Multiples: Two Ways to Report One Change
- Slicing a Two-Way Table: 'Of Those Who…'
- Averages, Spread, and Why Group Sizes Matter
- Squares and Square Roots From Tiles
- Chance as Long-Run Counting
- Who Is Each Dot? Reading Scatterplots

### What a Causal Claim Promises
- 'Reminder Users Study More!' Three Kinds of Claim
- 'I Took It and Got Better': The Road Not Taken
- '90% Recovered!' Compared to What?
- Arrow Sketches: Drawing What Nudges What
- Breakfast and Grades: Rival Stories Behind One Link
- Stress and Sleep: Loops That Unroll Over Time

### Confounding: The Third Thing Behind the Pattern
- Ice Cream, Drownings, and the Summer Sun
- Vitamin Fans and Sicker Patients: Which Way Is the Bias?
- Like With Like: Splitting Into Slices
- The Kidney Stone Table That Flips
- Rebuilding a Fair Overall Rate by Hand
- Split or Pool? The Arrows Decide

### Selection Bias: Who Made It Into the Data
- The Planes That Came Back
- Two Million Replies, Wrong Winner
- Inside the Hospital Door: Colliders
- The Dieters Who Quit
- Find the Filter: Audit a Dataset Cold

### Base Rates: Out of Which Group?
- The Positive Test That Is Probably Wrong
- Frequency Trees: Deriving Bayes by Counting
- The Prosecutor's Flipped Question
- 'Doubles Your Risk!' Of What?

### Noise: What Luck Alone Can Do
- Deal Again: Same Deck, Different Results
- Coin Steps: Why Noise Shrinks Like a Square Root
- Tiny Schools at the Top and the Bottom
- The Worst Stores Improved: Regression to the Mean
- Tight but Wrong: Noise Versus Bias

### p-Values Without Superstition
- The Shuffle Test: Could Random Labels Do This?
- What p < 0.05 Does Not Say
- Twenty Subgroups, One 'Discovery'
- Peeking and Forking Paths
- How Big, and How Sure?
- 'No Significant Difference' Is Not 'No Difference'

### Randomized Trials and A/B Tests: Why They Work, Where They Break
- Let a Coin Choose: Cutting the Arrows
- Sugar Pills and Hopeful Scorers
- After the Coin Flip: Quitters and Rule-Breakers
- When Test Groups Touch: Spillovers
- Audit an A/B Test Report
- True in the Trial, True for Us?

### Natural Experiments: Borrowing the World's Coin Flips
- Lottery Winners: When the World Flips the Coin
- Just Over the Line: Cutoff Comparisons
- Before, After, and a Twin Town
- Outside Nudges With Only One Door
- Stress-Test the 'As-If Random' Story

### Regression Headlines and the Unaided Verdict
- The Line Through the Cloud
- 'Controlling for Age': What It Really Does
- Where the Line Breaks
- Bad Controls and Backward Arrows
- Build Your Own Verdict Checklist
- Cold Cases: Judge Studies You Have Never Seen

---

# Counting Carefully: The Arithmetic Under Every Study

## Out of How Many? Shares and Rates

## Out of How Many? Shares and Rates

*Every school, town, company and number in this unit is invented for practice. You can check all the arithmetic yourself.*

### Advance Organizer

**Goal:** turn a bare count into a share of a clearly named group, and compare counts only after you know both groups.

**You already have:** adding, subtracting, multiplying and dividing whole numbers, and reading short news headlines.

**Use this when:** someone gives you a number of cases ("30 sick", "90 bitten") and invites you to decide which place or group has it worse.

**The path:** pieces of a whole, then the group behind a count, then rates, then comparing.

> [!question] Entry Prediction  
> Last week, 30 students at Riverside School caught a stomach bug. At Hillview School, 12 did.
>
> Headline: **"Stomach bug hits Riverside students harder."**
>
> Do you accept the headline? Write one sentence saying why, and name any number you wish you had.

> [!check]- Answer & Why  
> You can't tell yet. "Hits students harder" is about how common the bug is **among each school's students**. The counts 30 and 12 don't say how many students each school has.
>
> If you answered "yes, because 30 is more than 12", the weak step is comparing counts that come from groups of unknown size. The sizes appear below.

### Conceptual Why + Worked Example

#### First we need pieces of a whole

We need this first because every comparison in this unit asks **how big a piece** of a group something is.

A class has 20 students, and 3 are absent. The absent piece is 3 out of 20, written as a **fraction**:

$$
\frac{3}{20}
$$

The top number is the part you counted. The bottom number is the whole group.

Multiply top and bottom by the same number and the piece stays the same size:

$$
\frac{3}{20} = \frac{3 \times 5}{20 \times 5} = \frac{15}{100}
$$

You can write this piece in other ways:

- A **decimal** uses places after a point. The first place counts tenths and the second counts hundredths, so 15 hundredths is $0.15$. You also get it by dividing: $3 \div 20 = 0.15$.
- A **percentage** says how many out of 100. Here it is $15\%$. To get it from a decimal, multiply by 100.

A **share** is the piece of a group that has some feature. The fraction $\frac{3}{20}$, the decimal $0.15$ and the percentage $15\%$ all name the same share.

> [!question] Checkpoint 1  
> 7 of 25 students walk to school. Write the share as a fraction, a decimal and a percentage. Then say whether $0.05$ means 5% or 50%.

> [!check]- Answer & Why  
> $\frac{7}{25} = \frac{28}{100} = 0.28 = 28\%$. Multiplying top and bottom by 4 gives "out of 100" without changing the piece.
>
> $0.05$ is 5 hundredths, so it is **5%**. Fifty percent is $0.50$. The zero right after the point matters.

#### The group behind the count

A **raw count** is a number on its own, such as "30 sick". The **denominator** is the group that count comes out of. It is the bottom number of the fraction.

Now the school sizes: Riverside has 600 students and Hillview has 80.

| School | Sick (count) | Students (denominator) | Share |
| --- | --- | --- | --- |
| Riverside | 30 | 600 | $30 \div 600 = 0.05 = 5\%$ |
| Hillview | 12 | 80 | $12 \div 80 = 0.15 = 15\%$ |

Riverside has **more sick students**. Hillview has the **larger share** of students sick. The headline had it backwards.

So "more cases, so it must be worse there" does not follow. A large group can pile up a large count even when only a small piece of it is affected.

The picture below shows the same trap with smaller groups.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 450 225" width="100%" style="max-width:520px" role="img" aria-label="Group A has 6 filled dots out of 20, which is 30 percent. Group B has 10 filled dots out of 50, which is 20 percent.">  
 <title>More filled dots, smaller share (svg_diagram)</title>  
 <rect x="0" y="0" width="450" height="225" fill="`#ffffff`" />  
 <text x="225" y="24" text-anchor="middle" font-size="15" fill="`#111111`">More cases, smaller share (svg_diagram)</text>  
 <g fill="`#ffffff`" stroke="`#555555`" stroke-width="2">  
 <circle cx="40" cy="55" r="8" fill="`#b03a2e`" /><circle cx="64" cy="55" r="8" fill="`#b03a2e`" /><circle cx="88" cy="55" r="8" fill="`#b03a2e`" /><circle cx="112" cy="55" r="8" fill="`#b03a2e`" />  
 <circle cx="40" cy="79" r="8" fill="`#b03a2e`" /><circle cx="64" cy="79" r="8" fill="`#b03a2e`" /><circle cx="88" cy="79" r="8" /><circle cx="112" cy="79" r="8" />  
 <circle cx="40" cy="103" r="8" /><circle cx="64" cy="103" r="8" /><circle cx="88" cy="103" r="8" /><circle cx="112" cy="103" r="8" />  
 <circle cx="40" cy="127" r="8" /><circle cx="64" cy="127" r="8" /><circle cx="88" cy="127" r="8" /><circle cx="112" cy="127" r="8" />  
 <circle cx="40" cy="151" r="8" /><circle cx="64" cy="151" r="8" /><circle cx="88" cy="151" r="8" /><circle cx="112" cy="151" r="8" />  
 <circle cx="200" cy="55" r="8" fill="`#b03a2e`" /><circle cx="224" cy="55" r="8" fill="`#b03a2e`" /><circle cx="248" cy="55" r="8" fill="`#b03a2e`" /><circle cx="272" cy="55" r="8" fill="`#b03a2e`" /><circle cx="296" cy="55" r="8" fill="`#b03a2e`" /><circle cx="320" cy="55" r="8" fill="`#b03a2e`" /><circle cx="344" cy="55" r="8" fill="`#b03a2e`" /><circle cx="368" cy="55" r="8" fill="`#b03a2e`" /><circle cx="392" cy="55" r="8" fill="`#b03a2e`" /><circle cx="416" cy="55" r="8" fill="`#b03a2e`" />  
 <circle cx="200" cy="79" r="8" /><circle cx="224" cy="79" r="8" /><circle cx="248" cy="79" r="8" /><circle cx="272" cy="79" r="8" /><circle cx="296" cy="79" r="8" /><circle cx="320" cy="79" r="8" /><circle cx="344" cy="79" r="8" /><circle cx="368" cy="79" r="8" /><circle cx="392" cy="79" r="8" /><circle cx="416" cy="79" r="8" />  
 <circle cx="200" cy="103" r="8" /><circle cx="224" cy="103" r="8" /><circle cx="248" cy="103" r="8" /><circle cx="272" cy="103" r="8" /><circle cx="296" cy="103" r="8" /><circle cx="320" cy="103" r="8" /><circle cx="344" cy="103" r="8" /><circle cx="368" cy="103" r="8" /><circle cx="392" cy="103" r="8" /><circle cx="416" cy="103" r="8" />  
 <circle cx="200" cy="127" r="8" /><circle cx="224" cy="127" r="8" /><circle cx="248" cy="127" r="8" /><circle cx="272" cy="127" r="8" /><circle cx="296" cy="127" r="8" /><circle cx="320" cy="127" r="8" /><circle cx="344" cy="127" r="8" /><circle cx="368" cy="127" r="8" /><circle cx="392" cy="127" r="8" /><circle cx="416" cy="127" r="8" />  
 <circle cx="200" cy="151" r="8" /><circle cx="224" cy="151" r="8" /><circle cx="248" cy="151" r="8" /><circle cx="272" cy="151" r="8" /><circle cx="296" cy="151" r="8" /><circle cx="320" cy="151" r="8" /><circle cx="344" cy="151" r="8" /><circle cx="368" cy="151" r="8" /><circle cx="392" cy="151" r="8" /><circle cx="416" cy="151" r="8" />  
 </g>  
 <g font-size="14" fill="`#111111`" text-anchor="middle">  
 <text x="76" y="188">Group A: 6 of 20</text>  
 <text x="76" y="209">30%</text>  
 <text x="308" y="188">Group B: 10 of 50</text>  
 <text x="308" y="209">20%</text>  
 </g>  
</svg>

#### Rates: the same share, out of a bigger round number

Some shares are tiny. Suppose 18 people out of 240,000 have a rare illness:

$$
18 \div 240{,}000 = 0.000075 = 0.0075\%
$$

That is hard to read. A **rate per 1,000** or **per 100,000** says how many there would be in a group of that size with the same share.

$$
\text{rate per 100,000} = \frac{\text{count}}{\text{group size}} \times 100{,}000
$$

Here the rate is $0.000075 \times 100{,}000 = 7.5$ per 100,000. This does not mean half a person is ill. It is the share rewritten for a group of exactly 100,000.

#### The procedure, and why each step is there

```mermaid
flowchart TD
    A["A count in a claim"] --> B{"Is its group named, with a size?"}
    B -- No --> S["Stop: cannot compare yet"]
    B -- Yes --> C{"Is every counted case from that group?"}
    C -- No --> W["Wrong denominator: find the right group"]
    W --> B
    C -- Yes --> D["Divide count by group size"]
    D --> E["Write as percent or rate"]
    E --> F{"Same kind of group, time span and scale?"}
    F -- No --> S
    F -- Yes --> G["Compare"]
```

#### Worked example

Claim: **"Alder has the worse dog-bite problem. In 2025, 90 Alder residents reported a bite, but only 24 Birch residents did."** Alder has 45,000 residents and Birch has 6,000.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Name the count | Residents who reported a bite in 2025: 90 and 24 | You need to know exactly what was counted. |
| 2. Name the denominator | All residents: 45,000 and 6,000 | This is the group the reporters came out of. |
| 3. Check the match | Only residents are counted, each once, in the same year | The top must be a piece of the bottom. |
| 4. Divide | Alder: $90 \div 45{,}000 = 0.002$. Birch: $24 \div 6{,}000 = 0.004$ | This removes the effect of town size on the count. |
| 5. Use one scale | $\times 1{,}000$: Alder **2 per 1,000**, Birch **4 per 1,000** | Both are now out of the same number. |
| 6. Compare | Birch's rate is larger | Only now is the comparison fair. |

**Verdict:** the claim fails. Reported bites are more numerous in Alder but more common among residents in Birch.

You can also get Alder's rate with one equation:

$$
\frac{90}{45{,}000} = \frac{x}{1{,}000} \quad\Rightarrow\quad x = \frac{90 \times 1{,}000}{45{,}000} = 2
$$

> [!question] Checkpoint 2  
> A city of 1,200,000 people records 36 cases of an illness. Find the rate per 100,000, and say in your own words what it means.

> [!check]- Answer & Why  
> $36 \div 1{,}200{,}000 = 0.00003$, and $0.00003 \times 100{,}000 = 3$ per 100,000.
>
> It means that a group of 100,000 with the same share would contain 3 cases. The denominator of the original count is still the city's 1,200,000 people. The 100,000 is a scale chosen to make the number readable.

### Faded Example

Claim: **"The Red bus line is the one that runs late: 45 late trips last month, against 28 on the Blue line."** Red ran 900 trips and Blue ran 350.

> [!question] Fill the blanks  
> **Red (done for you):** the count is late trips. The denominator is all 900 Red trips last month. $45 \div 900 = 0.05 = 5\%$.
>
> **Blue:**
>
> 1. The denominator is ______.
> 2. $\text{share} = \_\_\_ \div \_\_\_ = \_\_\_ = \_\_\_\%$
> 3. As a rate: Red ______ per 1,000 trips, Blue ______ per 1,000 trips.
> 4. Verdict on the claim, and the reason: ______

> [!check]- Answer & Why
>
> 1. All 350 Blue trips run last month, because every late Blue trip is one of them.
> 2. $28 \div 350 = 0.08 = 8\%$.
> 3. Red is 50 per 1,000 trips and Blue is 80 per 1,000 trips.
> 4. The claim fails if "runs late" means how often a trip is late. Red has more late trips, but a larger share of Blue trips are late. Red's count comes out of many more trips.

### Boundary Conditions & Failure Modes

#### The top is not part of the bottom

A village has 500 residents, and its clinic treats 600 people for sunburn one summer. Then $600 \div 500 = 120\%$. A share of residents cannot pass 100%, so visitors must be in the count, or some people were counted more than once.

This mistake can also hide. If the clinic had treated 60 people, 12% would look reasonable even with visitors mixed in. Always check who was counted.

#### The group is named too loosely

"Out of how many?" can have more than one answer.

| Town | Bike crashes in a year | Residents | Bike rides | Per 1,000 residents | Per 1,000 rides |
| --- | --- | --- | --- | --- | --- |
| Elm | 20 | 10,000 | 40,000 | 2 | 0.5 |
| Fir | 30 | 10,000 | 120,000 | 3 | 0.25 |

Fir has more crashes per resident. Elm has more crashes per ride. Both calculations are correct, but they answer different questions. To ask how often a **ride** ends in a crash, divide by rides.

#### Other limits

- **Different time spans.** A count collected over four years cannot be compared directly with a count from one year. Get matching periods.
- **Very small groups.** With 4 people, one more case moves a share from 25% to 50%. With 400 people, one more case can move it from 1% to 1.25%. Report the count and group size beside the share.
- **Sometimes the count is what you need.** To decide how many sick-bay beds to set up, Riverside's 30 matters more than its 5%.
- **A rate does not say why.** It shows that bites were more commonly reported in Birch. It does not show what led to that, or whether residents of both towns report bites equally often.

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back.

> [!question] Problem  
> "Cedar Gym is where members get hurt more: 48 members were injured there in 2025, against 27 at Maple Gym." Cedar has 3,200 members and Maple has 900.
>
> Judge the claim. Give each result as a percentage and per 1,000, and explain your verdict in one sentence.

> [!check]- Answer & Why  
> Cedar: $48 \div 3{,}200 = 0.015 = 1.5\% = 15$ per 1,000.
>
> Maple: $27 \div 900 = 0.03 = 3\% = 30$ per 1,000.
>
> The claim fails: Cedar has more injured members, but injury is more common among Maple's members. This assumes the member numbers cover everyone who could appear in the injury counts during 2025.

> [!question] Transfer  
> In 2025, City Hospital recorded 90 patients who had a fall, out of 30,000 patients. Lakeside Clinic recorded 15 such patients. Its report gives no patient total.
>
> 1. Can you say where falls were more common?
> 2. How many patients would Lakeside need for the two rates to be equal?
> 3. What would it mean if Lakeside had fewer patients than that?

> [!check]- Answer & Why
>
> 1. No. Lakeside's denominator is missing, so its count cannot become a share. Its smaller count settles nothing.
> 2. City's rate is $90 \div 30{,}000 \times 1{,}000 = 3$ per 1,000. Set $\frac{15}{x} = \frac{3}{1{,}000}$, which gives $x = 5{,}000$.
> 3. The same 15 falls would come out of a smaller group, so Lakeside's rate would be **larger** than City's. With more than 5,000 patients, it would be smaller.

**Ready to move on?** Explain to someone, without formulas, why the place with more cases can have the smaller share. Then make up your own example. If that is hard, go back to the dot picture and count the filled dots and all the dots in each group.

### Retention Anchors

**Decision trigger:** when you see "more cases" or "most cases", ask **"Out of how many, who, and over what time?"**

**Invariants**

- Share = count ÷ group size.
- A percentage, a rate per 1,000 and a rate per 100,000 are one share written on different scales.
- A share of a group, with each member counted at most once, lies from 0% to 100%.

**Error traps**

- Comparing raw counts from groups of different sizes.
- Reading $0.05$ as 50%.
- Comparing a number per 1,000 with a number per 100,000.
- Dividing by a group that the counted cases did not come from.
- Guessing a missing denominator instead of saying "cannot compare yet".

**Your learning arc:** you went from a piece of a class, to the group behind a count, to a fair comparison between places. The next unit, **Gaps and Multiples**, starts with two rates like these and asks how to report the change from one to the other.

## Gaps and Multiples: Two Ways to Report One Change

## Gaps and Multiples: Two Ways to Report One Change

### Advance Organizer

**Goal:** when one rate moves from 2% to 3%, you can say that it is **1 point higher** and also **50% more**, and you can tell which version a headline chose.

**You already know:**

- **Shares and rates** (from *Out of How Many?*): divide the count by the size of the group it came from, called the **denominator**.
- **Rearranging a simple equation:** do the same thing to both sides until the unknown stands alone.

**Use this procedure when** two shares or rates of the same thing are compared, such as before and after, or users and non-users.

This unit is about how a difference is *reported*. It does not settle *why* the two numbers differ. All studies here are invented for practice.

> [!question] Entry Prediction  
> A report on a desk gadget finds that 2% of non-users had wrist pain, compared with 3% of users.
>
> - Headline A: "Gadget users have 1% more wrist pain."
> - Headline B: "Gadget users have 50% more wrist pain."
>
> Which headline is worded correctly? Commit to an answer before reading on.

> [!check]- Answer & Why  
> **B is worded correctly.** The extra 1 is half of the starting 2, so users' rate is 50% more.
>
> A has spotted a real gap but named it wrongly. The gap is **1 percentage point**. "1% more than 2%" would mean 1% *of the 2*, which gives only 2.02%.

### Conceptual Why + Worked Example

#### See it first: one extra dot

Picture 100 non-users and 100 users. Each dot is one person, and a colored dot is a person with wrist pain.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 235" width="100%" role="img" aria-label="One extra person, compared with all 100 or with the original 2 (svg_diagram)">  
<title>One extra dot, two comparisons (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="13" text-anchor="middle">  
<text x="103" y="20">Non-users: 2 of 100</text>  
<text x="313" y="20">Users: 3 of 100</text>  
<text x="210" y="197">Gap: 1 extra out of all 100 = 1 point</text>  
<text x="210" y="220">Multiple: 1 extra compared with 2 = 50% more</text>  
</g>  
<path d="M40 40h127M40 54h127M40 68h127M40 82h127M40 96h127M40 110h127M40 124h127M40 138h127M40 152h127M40 166h127M250 40h127M250 54h127M250 68h127M250 82h127M250 96h127M250 110h127M250 124h127M250 138h127M250 152h127M250 166h127" stroke="currentColor" stroke-opacity="0.25" stroke-width="9" stroke-linecap="round" stroke-dasharray="0 14" fill="none" />  
<g fill="`#e8590c`">  
<circle cx="40" cy="40" r="5" />  
<circle cx="54" cy="40" r="5" />  
<circle cx="250" cy="40" r="5" />  
<circle cx="264" cy="40" r="5" />  
</g>  
<circle cx="278" cy="40" r="5" fill="`#1c7ed6`" />  
<path d="M188 103h36m-8 -6l8 6l-8 6" stroke="currentColor" stroke-width="2" fill="none" />  
</svg>

The blue dot is the only change. It sounds small or large depending on what you hold it against:

- Against **all 100 people**, it is 1 in 100.
- Against **the 2 who would match the non-users' rate**, it is 1 in 2, or half again as many.

This is *Out of How Many?* once more. The same 1 sits over two different denominators.

#### Now name the two measures

The **starting rate** is the one you compare against. It is usually the earlier rate or the non-users' rate, the one that follows the word "than."

**Percentage-point difference** (also called the **absolute** difference) is plain subtraction of two percentages. "Points" is the short form.

$$
\text{gap in points} = \text{new percentage} - \text{starting percentage} = 3 - 2 = 1
$$

**Relative change** compares that gap with the starting rate. "Relative" means "measured against where you began."

$$
\text{relative change} = \frac{\text{new} - \text{starting}}{\text{starting}} \times 100\% = \frac{3-2}{2}\times 100\% = 50\%
$$

You can also divide new by starting: $3 \div 2 = 1.5$. The new rate is **1.5 times** the starting rate, which is the same as 50% more.

**Why both work:** subtraction tells you how many *extra people per 100* there are. Division tells you how big that extra is *compared with what was already there*.

#### Worked example: a broken chair study

A company tries new office chairs. Back pain is reported by 36 of 900 workers with new chairs and 20 of 800 workers with old chairs. The headline says: **"New chairs raise back pain by 80%."**

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Make the rates | New: $36 \div 900 = 4\%$. Old: $20 \div 800 = 2.5\%$ | The groups differ in size, so raw counts are not comparable |
| 2. Pick the start | Old chairs, 2.5% | The claim is that new chairs *raise* pain compared with old ones |
| 3. Find the gap | $4 - 2.5 = 1.5$ points | Extra people per 100 (15 per 1,000) |
| 4. Find the relative change | $1.5 \div 2.5 = 0.60 = 60\%$ more | Size of the gap compared with the start |
| 5. Test the headline | $36 \div 20 = 1.8$, so "80%" came from raw counts | It ignored the two denominators |
| 6. Check your answer | $2.5 \times 1.60 = 4$ | Start times the multiple should return the new rate |

**Repaired report:** "Back pain was reported by 4% with new chairs and 2.5% with old chairs: 1.5 points higher, or 60% more."

#### The procedure at a glance

```mermaid
flowchart TD
    A["Find each count and its group size"] --> B["Make both rates"]
    B --> C["Pick the starting rate"]
    C --> D["Gap: new minus start"]
    D --> E["Relative change: gap divided by start"]
    E --> F["Which one did the headline use?"]
    F --> G["Report both rates, the gap and the relative change"]
```

| Headline wording | Version chosen |
| --- | --- |
| "up 1 point," "1 more per 100" | Gap |
| "50% more," "1.5 times as high" | Relative change |
| "doubled" | Relative change (100% more) |
| "up 1%" | Unclear until you check the two rates |

#### "50% more" does not tell you how many people

Apply each change to a town of 100,000 people:

| Change in rate | Relative change | Gap | Extra people |
| --- | --- | --- | --- |
| 2 → 3 per 100,000 | 50% more | 1 per 100,000 | 1 |
| 2% → 3% | 50% more | 1 point | 1,000 |
| 40% → 60% | 50% more | 20 points | 20,000 |
| 40% → 42% | 5% more | 2 points | 2,000 |

The first three rows could carry the same headline, yet the extra people range from 1 to 20,000. The last row has a much smaller relative change than the second, but **twice as many** extra people.

### Faded Example

A delivery firm changes how it plans routes. Before, 40 of 800 parcels were late. After, 24 of 600 were late. The headline says: **"New routes cut late parcels by 1%."**

> [!question] Fill in steps 2 to 5
>
> 1. Starting rate: $40 \div 800 = 5\%$
> 2. New rate: ______
> 3. Gap in points: ______
> 4. Relative change: ______
> 5. A correctly worded headline: ______

> [!check]- Answer & Why  
> 2. $24 \div 600 = 4\%$. Each count goes over its own group.  
> 3. $5 - 4 = 1$ point **lower**.  
> 4. $1 \div 5 = 20\%$ **lower**. Divide by the starting rate, 5%.  
> 5. "Share of late parcels falls 1 point, from 5% to 4%" or "Share of late parcels falls 20%."
>
> The original headline used the gap but called it a percent. Read literally, "cut by 1%" means 5% fell to 4.95%. Also avoid comparing 40 with 24: that suggests a 40% drop only because fewer parcels were counted afterward.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Starting rate is 0 | You cannot divide by 0, so there is no relative change | Report the two rates and the gap |
| Very small counts, such as 1 case → 3 cases in same-sized groups | "200% more" rests on just 2 extra cases | Show the counts |
| No starting rate given | "50% more" cannot be turned into a gap | Find the starting rate, or say the size is unknown |
| Direction is reversed | 2 → 3 is 50% more, but 3 → 2 is about 33% less | Recheck which rate is the start |
| Rates are per 1,000 or 100,000 | A gap of 1 per 1,000 is **not** 1 point (it is 0.1 point) | Keep the "per" in the gap |
| The two rates count different things or time spans | Both calculations run but mean little | Match them first, for example per month with per month |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> An A/B test shows two versions of a web page, each to its own group of visitors. With version A, 120 of 4,000 visitors signed up. With version B, 100 of 2,500 signed up. The headline says: "Version A wins with 20% more sign-ups."
>
> Judge the headline. Then report how B compares with A in both ways.

> [!check]- Answer & Why
>
> - A: $120 \div 4{,}000 = 3\%$. B: $100 \div 2{,}500 = 4\%$.
> - B compared with A: **1 point higher**, and $1 \div 3 \approx 33\%$ **more**.
>
> **The headline has the winner backward.** A got 20% more sign-ups as a *count* only because more people saw it. Per visitor, B did better.

> [!question] Transfer: work backward  
> A news item says an illness rate **rose 50%** and is **now 6 per 100,000**. What was it before? In a city of 2,000,000, how many extra cases does the rise represent over the same time span?

> [!check]- Answer & Why
>
> - The new rate is 1.5 times the old: $1.5 \times \text{old} = 6$, so $\text{old} = 6 \div 1.5 = 4$ per 100,000.
> - Gap: $6 - 4 = 2$ per 100,000.
> - The city holds $2{,}000{,}000 \div 100{,}000 = 20$ groups of 100,000, so there are $20 \times 2 = 40$ **extra cases**.
>
> The tempting answer of 3 takes half off the *new* rate. But 50% more than 3 is only 4.5. The 50% belongs to the starting rate.

### Retention Anchors

**Core idea:** 2% → 3% is **+1 point** and **50% more**. Both describe the same change.

**Decision triggers**

- See "% more," "% less," or "times as high": ask **"Than what starting rate?"**
- See two counts: ask **"Out of how many?"** before comparing them.
- See a large relative change: work out **the gap and the extra people**.

**Always true**

- Gap = new − start.
- Relative change = gap ÷ start.
- New = start × multiple.

**Error traps**

- Writing "percent" when you mean "points."
- Dividing by the new rate instead of the starting rate.
- Assuming a big relative change means many people.
- Comparing counts from groups of different sizes.

## Slicing a Two-Way Table: 'Of Those Who…'

## Slicing a Two-Way Table: 'Of Those Who…'

### Advance Organizer

**Goal:** Turn a short story into a small table, then answer any "of those who…" question by picking the correct denominator.

**Refresher (ch00.it01):** A share is a part divided by the group it came out of (the **denominator**), written as a fraction, decimal or percentage.

**When this applies:** Use it when each person or thing is sorted **two ways at once**, such as *motorcycle or van* and *late or on time*.

Earlier you asked "Out of how many?" Here there are several possible answers to that question, and the wording tells you which one to use.

> [!question] Entry Prediction  
> A school newsletter reports: "50 students got an A. Of those, 40 used our study app. So most app users get an A!"
>
> Is the share of app users who got an A equal to 40 out of 50, or 80%? If you can't tell, which number is missing?

> [!check]- Answer & Why  
> You can't tell yet. In "40 out of 50", the 50 is the number of **A students**. A question about **app users** needs the number of app users underneath.
>
> Suppose 400 students used the app. Then the share is 40 out of 400, which is **10%**, so most app users did *not* get an A.
>
> Suppose also that 100 students did not use the app, and 10 of them got an A. That is also 10%. A students are mostly app users here simply because most students (400 of 500) are app users.

### Conceptual Why + Worked Example

#### Why one story has several answers

"Most professional basketball players are adults" is true. "Most adults are professional basketball players" is clearly false.

Both sentences are about the same people: adults who play professionally. What changes is the group you count them **out of**.

So **"Most Y are X" does not mean "most X are Y".**

#### The story

A delivery shop logged 200 orders last week:

- 160 went by motorcycle and the rest by van.
- 36 orders arrived late.
- 24 of the late orders went by motorcycle.

A manager says: "Two-thirds of our late orders are motorcycle orders. Motorcycles run late more often than vans."

#### Step 1: Name the two ways of sorting

Each order gets two answers: **which vehicle?** and **late or on time?**

*Why:* Picture 200 order slips. Every slip goes into exactly one of four piles: late motorcycle, on-time motorcycle, late van or on-time van.

#### Step 2: Draw the grid and enter what the story gives

A **two-way table** shows those four piles as four boxes (often called **cells**), with totals along the edges.

|  | Late | On time | Row total |
| --- | --- | --- | --- |
| Motorcycle | **24** | ? | **160** |
| Van | ? | ? | ? |
| Column total | **36** | ? | **200** |

*Why:* The totals are the possible denominators, so they need their own places.

#### Step 3: Fill the gaps by subtracting

|  | Late | On time | Row total |
| --- | --- | --- | --- |
| Motorcycle | 24 | 160 − 24 = **136** | 160 |
| Van | 36 − 24 = **12** | 40 − 12 = **28** | 200 − 160 = **40** |
| Column total | 36 | 200 − 36 = **164** | 200 |

*Why:* The boxes in any row or column must add up to its total, so one missing number can be found by subtraction.

**Check:** 136 + 28 = 164. The table agrees with itself.

#### Step 4: Find the group named by the question

**Question A: Of the late orders, what share went by motorcycle?**

The words after "of" are *the late orders*. Go to the Late **column** and divide by its total:

$$
\frac{24}{36} \approx 66.7\%
$$

**Question B: Of the motorcycle orders, what share were late?**

Now the named group is *motorcycle orders*. Go to the Motorcycle **row**:

$$
\frac{24}{160} = 15\%
$$

*Why:* The top number is 24 both times. The bottom number changes because the question changes which orders you are looking through. This is the **direction** of an "of those who…" question.

```mermaid
flowchart TD
    A["Late motorcycle orders: 24"]
    A -->|"Of the LATE orders (36)"| B["24 / 36 = about 66.7%"]
    A -->|"Of the MOTORCYCLE orders (160)"| C["24 / 160 = 15%"]
```

#### Step 5: Test the manager's claim

To say which vehicle runs late more often, find the late share **within each vehicle**:

- Motorcycle: 24 out of 160 = **15%**
- Van: 12 out of 40 = **30%**

The claim is backwards. Van orders ran late at **twice** the share of motorcycle orders. Motorcycles make up most of the late pile because the shop sends so many more orders by motorcycle.

The table does not say *why* vans were late more often. It only counts where the orders ended up.

#### The general pattern

When a box is divided by its row total, the result is a **row proportion** (a proportion is another word for a share). When it is divided by its column total, the result is a **column proportion**.

$$
\text{row proportion} = \frac{\text{box}}{\text{its row total}} \qquad \text{column proportion} = \frac{\text{box}}{\text{its column total}}
$$

In this table, Question A is a column proportion and Question B is a row proportion.

#### Reading the direction from a sentence

| Sentence | Group underneath |
| --- | --- |
| "**Of** the late orders, 24 went by motorcycle." | Late orders (36) |
| "**Among** motorcycle orders, 15% were late." | Motorcycle orders (160) |
| "**Most late orders** went by motorcycle." | Late orders (36) |
| "**Van orders** are usually on time." | Van orders (40) |
| "12% **of all orders** were late motorcycle orders." | All orders (200) |

A useful habit is to rewrite the sentence as "Of the ___, how many ___?" The first blank is your denominator.

### Faded Example

A repair shop fixed 300 phones. It used original parts in 200 and substitute parts in the rest. Later, 60 phones came back with a problem, and 36 of those had original parts.

**Done for you:** The two ways of sorting are *original or substitute* and *came back or did not*.

|  | Came back | Did not | Row total |
| --- | --- | --- | --- |
| Original | 36 | ? | 200 |
| Substitute | ? | ? | ? |
| Column total | 60 | ? | 300 |

> [!question] Step 1: Complete the table  
> Fill in all the missing numbers, then check that one column adds up correctly.

> [!check]- Answer & Why
>
|  | Came back | Did not | Row total |
| --- | --- | --- | --- |
| Original | 36 | 164 | 200 |
| Substitute | 24 | 76 | 100 |
| Column total | 60 | 240 | 300 |
>
> Each gap is a total minus the known part. Check: 164 + 76 = 240.

> [!question] Step 2: Two directions  
> (a) Of the phones that came back, what share had original parts?  
> (b) Of the phones with original parts, what share came back?

> [!check]- Answer & Why  
> (a) 36 out of 60 = **60%**. The named group is the returned phones.
>
> (b) 36 out of 200 = **18%**. The named group is the original-part phones.

> [!question] Step 3: Judge the claim  
> A customer says: "Most returned phones had original parts, so original parts come back more often." Which shares test this, and what do they show?

> [!check]- Answer & Why  
> Compare the share that came back **within each kind of part**: original 18%, substitute 24 out of 100 = **24%**.
>
> In these records, substitute parts came back more often, by 6 percentage points. Put as a relative change, the substitute share is one-third higher than the original share.
>
> The 60% mostly reflects how many original-part repairs there were. It does not compare the two kinds of part fairly, because their totals differ.

### Boundary Conditions & Failure Modes

**1. One direction does not give you the other.** "75% of late orders went by motorcycle" fits both of these shops, each with 40 late orders, 30 of them by motorcycle:

| Shop | All motorcycle orders | Of late, share motorcycle | Of motorcycle, share late |
| --- | --- | --- | --- |
| P | 40 | 30 / 40 = 75% | 30 / 40 = 75% |
| Q | 300 | 30 / 40 = 75% | 30 / 300 = 10% |

To reverse a statement, you need more information, here the total number of motorcycle orders.

**2. The two directions can match.** In Shop P they are equal because both denominators happen to be 40. The denominators still count different groups.

**3. Each item must fit exactly one box.** An order handled by both a van and a motorcycle, or one with unknown arrival time, breaks the four-box table. State how such cases were handled and how many there were.

**4. Missing records can block a direction.** If the shop wrote down the vehicle only for late orders, you can find the motorcycle share of late orders. You cannot find the late share of motorcycle orders.

**5. "Row" and "column" depend on the layout.** If someone swaps the table's sides, row proportions become column proportions. Trust the named group, not the position.

**6. The table counts but does not explain.** A gap between two shares tells you what happened in these records. It does not, by itself, tell you why.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A school has 400 students. 80 are in the chess club and 100 are on the honor roll. 30 are in both.
>
> 1. Build the two-way table.
> 2. Of honor roll students, what share are in chess club?
> 3. Of chess club members, what share are on the honor roll?
> 4. Of all students, what share are both?
> 5. Someone says: "Most honor roll students aren't in chess club, so chess members do worse at making the honor roll." Test this.

> [!check]- Answer & Why
>
|  | Honor roll | Not on it | Row total |
| --- | --- | --- | --- |
| Chess club | 30 | 50 | 80 |
| Not in club | 70 | 250 | 320 |
| Column total | 100 | 300 | 400 |
>
> - **2:** 30 out of 100 = **30%**. The group is honor roll students.
> - **3:** 30 out of 80 = **37.5%**. The group is chess members.
> - **4:** 30 out of 400 = **7.5%**. The group is everyone.
> - **5:** The claim is wrong. Among students not in the club, 70 out of 320, about **21.9%**, made the honor roll. Chess members made it at a higher share (37.5%). Most honor roll students are outside the club largely because most students are outside it.

> [!question] Transfer: A website test report  
> A team reports: "Of the shoppers who bought something, 70% had seen the new checkout button. The new button is clearly better at getting purchases."
>
> What would you need to know before you could compare the two buttons?

> [!check]- Answer & Why  
> The 70% is counted out of **buyers**. The claim is about what share of **button viewers** bought. You need the total number who saw each button, along with how many of each group bought.

> [!question] Transfer, continued  
> You learn that 1,750 shoppers saw the new button and 250 saw the old one. There were 200 buyers, 140 of whom had seen the new button. Each shopper saw only one button. What do the records show?

> [!check]- Answer & Why
>
> - New button: 140 out of 1,750 = **8%**, or 80 per 1,000.
> - Old button: 200 − 140 = 60 buyers, and 60 out of 250 = **24%**, or 240 per 1,000.
>
> The old button's viewers bought at **three times** the share, a gap of 16 percentage points. The new button led among buyers because far more shoppers saw it.
>
> This reverses the team's reading of the records. It still does not show why the two shares differ.

### Retention Anchors

**Decision triggers**

- When you see "of", "among" or "most ___ are", identify the group being counted out of.
- When a headline describes only the late, sick, successful or buying group, ask how big each group being compared was to begin with.

**Invariants**

- The four boxes add up to the grand total.
- Reversing an "of those who…" question keeps the same box on top and switches the group underneath.

**Common error traps**

- Treating "most Y are X" as "most X are Y".
- Comparing raw counts (24 late against 12 late) when the group sizes differ.
- Dividing by the grand total when the question names a smaller group.
- Assuming the denominator is always the row total.

**One line to keep:** *The words after "of" tell you what goes underneath.*

## Averages, Spread, and Why Group Sizes Matter

## Averages, Spread, and Why Group Sizes Matter

### Advance Organizer

**Where you are:** Chapter 0, *Counting Carefully*. You can already turn counts into shares. This unit asks what happens when you **combine** groups.

**Refreshers:**

- **Shares and rates (ch00.it01):** always ask "out of how many?" A share is the count that did something divided by the group it came from.
- **Rearranging an equation:** to find one unknown, do the same operation to both sides until the unknown stands alone.

**Problem solved:** Reports often squeeze many people into one number. That number can hide how different the people were, or how unequal the groups were.

> [!question] Entry Prediction  
> A school newsletter reports:
>
> - Morning section: 18 of 20 students passed (90%).
> - Evening section: 48 of 80 students passed (60%).
> - Headline: **"Our overall pass rate is 75%."**
>
> Before calculating, is the true overall rate exactly 75%, closer to 90%, or closer to 60%? Why?

> [!check]- Answer & Why  
> It is **closer to 60%**. In total, $18 + 48 = 66$ students passed out of $20 + 80 = 100$, which is **66%**.
>
> *Why:* 80 of the 100 students were in the evening section, so its results make up most of the overall figure. The headline treated 20 students as if they counted as much as 80.

### Concrete-to-Abstract Model

#### 1. The average: an equal split

Five customers at Help Desk A wait 9, 10, 10, 10 and 11 minutes.

The **average** (also called the **mean**) is the total divided by the number of values:

$$
\text{average} = \frac{9+10+10+10+11}{5} = \frac{50}{5} = 10 \text{ minutes}
$$

Think of it as pooling all the waiting time and dealing it out equally.

#### 2. Spread: how far values sit from the average

Help Desk B's five customers wait 2, 3, 3, 4 and 38 minutes. The total is also 50, so the average is also 10.

**Spread** describes how scattered the values are around the average. Two simple ways to see it are the lowest and highest values, and the average distance from the average. Distance ignores direction, so 8 below and 8 above both count as 8.

|  | Desk A | Desk B |
| --- | --- | --- |
| Waits (minutes) | 9, 10, 10, 10, 11 | 2, 3, 3, 4, 38 |
| Average | 10 | 10 |
| Lowest to highest | 9 to 11 | 2 to 38 |
| Distances from 10 | 1, 0, 0, 0, 1 | 8, 7, 7, 6, 28 |
| Average distance | $2 \div 5 = 0.4$ | $56 \div 5 = 11.2$ |

The average is a **balance point**. At Desk B, the distances below it ($8+7+7+6 = 28$) exactly balance the one distance above it (28).

Notice that **nobody at Desk B waited 10 minutes**. One very long wait pulled the average above what four of the five people experienced.

#### 3. A pass rate is also an average

Return to the morning section. Write 1 for each pass and 0 for each fail. You get eighteen 1s and two 0s:

$$
\text{average} = \frac{18}{20} = 0.90 = 90\%
$$

So a share is an average of yes-or-no results. No individual student "passed 90%". Each one passed or did not.

This also shows how to combine groups: **go back to the totals**.

| Section | Passed | Students | Pass rate |
| --- | --- | --- | --- |
| Morning | 18 | 20 | 90% |
| Evening | 48 | 80 | 60% |
| **Combined** | **66** | **100** | **66%** |

Add the passes and add the students. **Do not add or average the percentages.**

```mermaid
flowchart TD
    A["Morning: 18 passed out of 20"] --> P["Add the passes: 66"]
    B["Evening: 48 passed out of 80"] --> P
    A --> N["Add the students: 100"]
    B --> N
    P --> R["Divide: 66 / 100 = 66%"]
    N --> R
    S["Shortcut: midpoint of 90% and 60% = 75%"] -. "ignores group sizes" .-> X["Wrong overall rate here"]
```

#### 4. The balance beam: a weighted average

Picture each group as a block sitting at its pass rate. A block's size stands for its number of students. The overall rate is where the beam balances.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" role="img" aria-label="Balance beam with 80 students at 60 percent and 20 students at 90 percent, balancing at 66 percent" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
 <title>Balance-beam picture of a weighted average (svg_diagram)</title>  
 <line x1="60" y1="120" x2="560" y2="120" stroke="currentColor" stroke-width="4" />  
 <rect x="60" y="48" width="80" height="70" fill="currentColor" fill-opacity="0.2" stroke="currentColor" />  
 <rect x="500" y="83" width="40" height="35" fill="currentColor" fill-opacity="0.2" stroke="currentColor" />  
 <text x="100" y="38" text-anchor="middle" fill="currentColor">80 students</text>  
 <text x="520" y="73" text-anchor="middle" fill="currentColor">20 students</text>  
 <text x="100" y="140" text-anchor="middle" fill="currentColor">60%</text>  
 <text x="520" y="140" text-anchor="middle" fill="currentColor">90%</text>  
 <polygon points="184,123 168,150 200,150" fill="currentColor" />  
 <text x="184" y="168" text-anchor="middle" fill="currentColor">66%: balances</text>  
 <line x1="310" y1="105" x2="310" y2="150" stroke="currentColor" stroke-dasharray="5 4" />  
 <text x="340" y="168" text-anchor="middle" fill="currentColor">75%: midpoint, tips left</text>  
 <line x1="100" y1="192" x2="184" y2="192" stroke="currentColor" />  
 <line x1="184" y1="192" x2="520" y2="192" stroke="currentColor" />  
 <line x1="100" y1="185" x2="100" y2="199" stroke="currentColor" />  
 <line x1="184" y1="185" x2="184" y2="199" stroke="currentColor" />  
 <line x1="520" y1="185" x2="520" y2="199" stroke="currentColor" />  
 <text x="142" y="214" text-anchor="middle" fill="currentColor">6 points</text>  
 <text x="352" y="214" text-anchor="middle" fill="currentColor">24 points</text>  
</svg>

The beam balances because **size × distance** matches on both sides: $80 \times 6 = 480$ and $20 \times 24 = 480$.

A **weighted average** lets each group count in proportion to its size. The group's share of all people is called its **weight**:

$$
\text{combined rate} = \frac{\text{successes}_1 + \text{successes}_2}{\text{people}_1 + \text{people}_2}
$$

$$
= (\text{weight}_1 \times \text{rate}_1) + (\text{weight}_2 \times \text{rate}_2)
$$

For the school, $(0.20 \times 90\%) + (0.80 \times 60\%) = 18\% + 48\% = 66\%$.

Here "success" only means the thing being counted. It could be a pass, a complaint or an illness.

**The invariants (things that always hold when each person is in exactly one group):**

1. The combined rate lies between the lowest and highest group rates.
2. With two groups, it leans toward the larger one.
3. It equals the midpoint only if the two groups are the same size or have the same rate.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a flip in an A/B report

An **A/B report** shows results for two versions of something, here two checkout pages.

| Visitors on | Page A: bought / visitors | Page B: bought / visitors |
| --- | --- | --- |
| Laptop | 60 / 100 = **60%** | 450 / 900 = **50%** |
| Phone | 180 / 900 = **20%** | 10 / 100 = **10%** |
| **All** | 240 / 1,000 = **24%** | 460 / 1,000 = **46%** |

**Step 1: Read within each device.** A is ahead on laptops (60% vs 50%) and on phones (20% vs 10%).  
*Why:* each of these lines looks at visitors using the same kind of device.

**Step 2: Combine using totals.** A has $240 / 1{,}000 = 24\%$. B has $460 / 1{,}000 = 46\%$.  
*Why:* each overall rate needs its own total buyers and total visitors.

**Step 3: Check the weights.** A's visitors were 90% phone users. B's visitors were 90% laptop users.  
*Why:* this tells you which end of the beam each overall rate is pulled toward.

**Step 4: Explain the flip.** Laptop visitors bought at higher rates on both pages. B's overall rate is mostly laptop results, while A's is mostly phone results.

**Verdict:** "B converts better, 46% to 24%" is correct arithmetic but a poor way to judge the pages, because their visitor mixes differ sharply. This kind of flip is known as **Simpson's paradox**. These counts alone also do not settle whether switching pages would change what people buy.

#### Faded example: your turn

> [!question] Faded Step  
> A driving school reports first-try passes:
>
| Class | Passed | Students | Rate |
| --- | --- | --- | --- |
| Weekday | 24 | 30 | 80% |
| Weekend | 66 | 120 | 55% |
>
> 1. Which rate will the overall figure lean toward, and why?
> 2. Calculate the overall rate from totals.
> 3. Check it using weights.
> 4. **Run it backwards:** next term there are again 150 students, with the same class rates, and the overall rate is 70%. How many were in the weekday class?

> [!check]- Answer & Why
>
> 1. Toward **55%**, because the weekend class is four times as large.
> 2. $(24 + 66) / (30 + 120) = 90 / 150 = 60\%$.
> 3. $(0.20 \times 80\%) + (0.80 \times 55\%) = 16\% + 44\% = 60\%$. The weights are $30/150$ and $120/150$.
> 4. Let $w$ be the number of weekday students. 70% of 150 is 105 passes, so:
>
> $$
> 0.80w + 0.55(150 - w) = 105
> $$
>
> This gives $0.25w + 82.5 = 105$, then $0.25w = 22.5$, so $w = 90$.
>
> *Why it makes sense:* the overall rate is now closer to 80% than to 55%, so the weekday class must be the larger one (90 against 60). The class rates stayed the same. Only the mix changed.

#### Misconception repair

**"The overall rate is always the midpoint of the group rates."**

The school example gave 66%, not 75%. Now make both sections ten times bigger: $180/200$ and $480/800$. The overall rate is $660/1{,}000$, **still 66%**. More people in the same mix do not move it toward the midpoint. A big total does not repair a lopsided mix.

**"The average describes what happens to each typical individual."**

At Help Desk B, the average wait was 10 minutes, yet four people waited 4 minutes or less and one waited 38. An average describes the **group's total shared equally**. It may match no one. Ask for the spread before you picture a person.

### Exit Check (Production & Transfer)

> [!question] Part 1: Explain the mechanism  
> In your own words, why does a combined rate lean toward the larger group? Use the words "total" and "people".

> [!check]- Answer & Why  
> A strong answer: *The combined rate is total successes divided by total people. The larger group supplies more of the people in that total, so its rate applies to a bigger part of the whole.*
>
> *Why this matters:* if your answer only says "bigger groups matter more", add the link to the totals. That link is what lets you calculate the result.

> [!question] Part 2: Judge an unseen headline  
> A shop announces: **"Complaints down from 8.4 to 4.8 per 100 orders. Our service improved!"**
>
|  | Last year: complaints / orders | This year: complaints / orders |
| --- | --- | --- |
| Online | 80 / 800 | 24 / 200 |
| In store | 4 / 200 | 24 / 800 |
>
> 1. Check the overall figures.
> 2. What happened within each channel?
> 3. What would this year's overall rate be with last year's mix of 800 online and 200 in-store orders?
> 4. Does the headline's conclusion hold?

> [!check]- Answer & Why
>
> 1. Last year: $84/1{,}000 = 8.4$ per 100. This year: $48/1{,}000 = 4.8$ per 100. The arithmetic is correct.
> 2. **Both got worse.** Online rose from 10% to 12%. In store rose from 2% to 3%.
> 3. Online: 12% of 800 = 96. In store: 3% of 200 = 6. The total is $102/1{,}000 = 10.2$ per 100, which is **higher** than 8.4.
> 4. **No.** The overall rate fell because orders moved toward the store, where complaints were less common.
>
> *Why step 3 helps:* it holds the mix still, so the difference between 8.4 and 10.2 reflects only the changes in the channel rates. It does not tell you *why* those rates rose.

> [!question] Part 3: Look behind an average  
> You need a parcel within 4 days. Courier A's last five deliveries took 3, 3, 3, 3 and 3 days. Courier B's took 1, 1, 1, 2 and 10. Both advertise "3 days on average". Which record better fits your need?

> [!check]- Answer & Why  
> **Courier A.** Both averages are $15/5 = 3$ days, but all of A's deliveries arrived within 4 days, while one of B's five took 10.
>
> *Why:* your deadline depends on individual delivery times, so spread matters. Five deliveries are only a small record and do not guarantee what happens next.

### Retention Anchors

**Core primitives**

- **Average:** total ÷ number of values.
- **Spread:** how far values sit from the average.
- **Weighted average:** each group counts in proportion to its size.
- **Combined rate:** total successes ÷ total people.

**How changes carry through**

- Larger share of people in a group → stronger pull toward that group's rate.
- Change in the mix → the overall rate can move even when no group rate moves.
- Very unequal mixes → the overall comparison can point the opposite way from every group.
- One extreme value → it can pull the average away from most people.

**Boundary conditions**

- Add counts only when they measure the same thing in the same way, and count each person once.
- With only group percentages and no sizes or weights, you generally **cannot** find the overall rate. You only know it lies between the lowest and highest.
- A plain midpoint works for equal-sized groups.
- A correct overall rate can still be a misleading basis for comparison.

**Three questions for any headline:** Out of how many? What was the mix? How spread out were the values?

## Squares and Square Roots From Tiles

## Squares and Square Roots From Tiles

### Advance Organizer

**Goal.** By the end, you will be able to estimate a square root by hand. You will also be able to predict what happens to a square's side when its tile count is multiplied.

**What you need.** You need whole-number arithmetic. For example, $7 \times 7 = 49$ means 7 rows with 7 things in each row. Decimals will appear when we sharpen estimates.

**When this applies.** Use it when something fills a **square** and you know one of these two numbers:

- the **side**: how many tiles lie along one edge
- the **area**: how many same-sized tiles cover the whole shape

> [!question] Entry Prediction  
> A home magazine reports: "The family went from 25 patio tiles to 100, four times as many. Their square patio is now four times as long on each side."
>
> The old patio was 5 tiles along each side. How long is each side now? Commit to a number before opening the answer.

> [!check]- Answer & Why  
> Each side is **10 tiles**, which is twice as long.
>
> A side of 20 (four times as long) would need $20 \times 20 = 400$ tiles, and the family has only 100. The report missed that a square grows in **two directions at once**: longer and wider.

### Conceptual Why + Worked Example

#### Squaring: from side to tiles

Lay 3 rows of 3 tiles. You have built a square containing 9 tiles.

**Squaring** a number means multiplying it by itself:

$$
3^2 = 3 \times 3 = 9
$$

Read $3^2$ as "three squared." The small 2 means "use 3 twice in a multiplication." It does **not** mean $3 \times 2$.

#### Square root: from tiles back to side

Now start with 9 tiles and ask how long each side of the square will be. The answer is 3.

The **square root** of a number is the side length of a square with that area:

$$
\sqrt{9} = 3 \quad \text{because} \quad 3^2 = 9
$$

A **perfect square** is a tile count that makes a complete square from whole tiles. These are worth recognizing:

| Side | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Tiles | 1 | 4 | 9 | 16 | 25 | 36 | 49 | 64 | 81 | 100 | 121 | 144 | 169 |

Read down the table to square a number. Read up to take a square root.

#### Why four times the tiles only doubles the side

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 260" width="100%" role="img" aria-label="A 3 by 3 square beside a 6 by 6 square made of four copies of it">  
<title>Doubling the side makes four copies (svg_diagram)</title>  
<rect x="0" y="0" width="500" height="260" fill="`#ffffff`" />  
<rect x="50" y="130" width="90" height="90" fill="`#8ecae6`" />  
<path d="M50 130H140V220H50Z M80 130V220 M110 130V220 M50 160H140 M50 190H140" fill="none" stroke="`#1d3557`" stroke-width="1.5" />  
<rect x="260" y="40" width="90" height="90" fill="`#8ecae6`" />  
<rect x="350" y="40" width="90" height="90" fill="`#ffd166`" />  
<rect x="260" y="130" width="90" height="90" fill="`#ffd166`" />  
<rect x="350" y="130" width="90" height="90" fill="`#8ecae6`" />  
<path d="M290 40V220 M320 40V220 M380 40V220 M410 40V220 M260 70H440 M260 100H440 M260 160H440 M260 190H440" fill="none" stroke="`#1d3557`" stroke-width="1" />  
<path d="M260 40H440V220H260Z M350 40V220 M260 130H440" fill="none" stroke="`#1d3557`" stroke-width="3" />  
<path d="M160 175H235" stroke="`#1d3557`" stroke-width="2" />  
<polygon points="245,175 233,169 233,181" fill="`#1d3557`" />  
<g font-family="sans-serif" font-size="14" fill="`#111111`" text-anchor="middle">  
<text x="95" y="118">9 tiles</text>  
<text x="95" y="242">side 3</text>  
<text x="200" y="164">double side</text>  
<text x="350" y="28">36 tiles = 4 copies of 9</text>  
<text x="350" y="242">side 6</text>  
</g>  
</svg>

*Doubling the side gives 2 copies across and 2 copies down (svg_diagram).*

So $2 \times 2 = 4$ times the tiles. Running this backwards, **4 times the tiles gives 2 times the side**:

$$
\sqrt{4 \times 9} = \sqrt{36} = 6 = 2 \times \sqrt{9}
$$

The tempting rule "4 times the number means 4 times the root" fails this test. It would give $\sqrt{36} = 4 \times 3 = 12$, but a side of 12 needs 144 tiles.

The same reasoning shows that 3 times the side needs $3 \times 3 = 9$ times the tiles.

#### Worked example: estimate $\sqrt{40}$

The question is how long the side of a square holding 40 tiles' worth of area would be.

**Step 1: Trap it between neighbors.**  
$6^2 = 36$ is too small and $7^2 = 49$ is too big, so $\sqrt{40}$ is between 6 and 7.  
*Why:* a bigger square needs a longer side.

**Step 2: Find how far across the gap you are.**  
Growing from 36 to 49 takes $49 - 36 = 13$ extra tiles. You have $40 - 36 = 4$ of them.  
*Why:* this shows how much of the next layer you can fill.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 220" width="100%" role="img" aria-label="A 6 by 6 square with an L-shaped layer of 13 tile spaces, 4 of them filled">  
<title>Four of the thirteen tiles in the next layer (svg_diagram)</title>  
<rect x="0" y="0" width="460" height="220" fill="`#ffffff`" />  
<rect x="30" y="54" width="144" height="144" fill="`#8ecae6`" stroke="`#1d3557`" stroke-width="2" />  
<path d="M54 54V198 M78 54V198 M102 54V198 M126 54V198 M150 54V198 M30 78H174 M30 102H174 M30 126H174 M30 150H174 M30 174H174" stroke="`#1d3557`" stroke-width="1" fill="none" />  
<rect x="30" y="30" width="96" height="24" fill="`#ffd166`" />  
<path d="M30 30H126V54H30Z M54 30V54 M78 30V54 M102 30V54" stroke="`#1d3557`" stroke-width="1.5" fill="none" />  
<path d="M126 30H198V198H174 M150 30V54 M174 30V54 M174 54H198 M174 78H198 M174 102H198 M174 126H198 M174 150H198 M174 174H198 M126 54H174 M174 54V198" stroke="`#1d3557`" stroke-width="1" stroke-dasharray="4 3" fill="none" />  
<g font-family="sans-serif" font-size="14" fill="`#111111`">  
<text x="220" y="75">Blue: 6 × 6 = 36</text>  
<text x="220" y="110">Next layer: 6 + 6 + 1 = 13 spaces</text>  
<text x="220" y="145">Orange: 40 − 36 = 4 filled</text>  
</g>  
</svg>

*You have 4 of the 13 tiles needed to reach side 7 (svg_diagram).*

**Step 3: Turn that into a decimal.**

$$
\sqrt{40} \approx 6 + \frac{4}{13} \approx 6.31
$$

The symbol $\approx$ means "is about equal to."  
*Why:* we treat 4/13 of the extra tiles as roughly 4/13 of a step in side length. To stay square, you would slice those 4 tiles thin and spread them along two edges.

**Step 4: Check by squaring, then nudge.**

| Guess | Guess squared | Verdict |
| --- | --- | --- |
| 6.31 | 39.8161 | slightly low |
| 6.32 | 39.9424 | very close |
| 6.33 | 40.0689 | slightly high |

So $\sqrt{40}$ is between 6.32 and 6.33.  
*Why:* squaring undoes a square root, so it tests your answer directly.

**Step 5: Use the four-times rule.**  
Since $160 = 4 \times 40$, we expect $\sqrt{160} \approx 2 \times 6.32 = 12.64$. Check: $12.64^2 = 159.7696$, which is very close to 160.

```mermaid
flowchart TD
    A["Start with a number N"] --> B["Trap N between two neighboring perfect squares"]
    B --> C["Extra = N minus lower square<br/>Gap = upper square minus lower square"]
    C --> D["Guess = lower side + extra divided by gap"]
    D --> E["Square the guess"]
    E -->|"Too low"| F["Nudge guess up"]
    E -->|"Too high"| G["Nudge guess down"]
    F --> E
    G --> E
    E -->|"Close enough"| H["Report the estimate"]
```

### Faded Example

> [!question] Fill in the blanks  
> Estimate $\sqrt{75}$, then use it to estimate $\sqrt{300}$.
>
> 1. $\sqrt{75}$ lies between ___ and ___.
> 2. Extra tiles = ___. Full gap = ___.
> 3. First guess = ___.
> 4. Check: guess squared = ___.
> 5. Since $300 = 4 \times 75$, then $\sqrt{300} \approx$ ___.

> [!check]- Answer & Why
>
> 1. Between **8 and 9**, because $8^2 = 64$ and $9^2 = 81$ surround 75.
> 2. Extra $= 75 - 64 = $ **11**. Gap $= 81 - 64 = $ **17**.
> 3. $8 + 11/17 \approx$ **8.65**, because you are about 65% of the way across the gap.
> 4. $8.65^2 = $ **74.8225**, slightly under 75 and close.
> 5. $2 \times 8.65 = $ **17.30**. Four times the area doubles the side. Check: $17.3^2 = 299.29$.
>
> If you wrote 34.6 for step 5, you multiplied the side by 4. That side would give about 16 times the area of the 75-tile square.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| The shape need not stay square | 4 times the tiles could mean one side grows 4 times and the other stays put | Use "double the side" only when both sides grow equally |
| The tile count is not a perfect square, such as 20 | Whole tiles cannot make a full square | Picture cut tiles; the side is a decimal |
| The numbers are small, such as $\sqrt{2}$ | The gap method gives $1 + 1/3 \approx 1.33$, but $1.33^2 \approx 1.77$ | Keep nudging: $1.41^2 = 1.9881$ |
| You add areas | $\sqrt{9 + 16} = 5$, while $\sqrt{9} + \sqrt{16} = 7$ | Add the areas **first**, then take the root |
| The number is between 0 and 1 | The root is **larger** than the number: $\sqrt{0.25} = 0.5$ | Check by squaring: $0.5 \times 0.5 = 0.25$ |
| The area only doubles | The side does not double | The side is multiplied by about 1.41, a rise of about 41% |

The gap method usually lands a little low for numbers between perfect squares. Treat it as a first guess and use the squaring check.

In this unit, $\sqrt{\ }$ means a side length, so we take the answer that is zero or positive.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Estimate $\sqrt{130}$ by hand. Show the two neighboring squares, your guess, and your check.

> [!check]- Answer & Why
>
> - **Neighbors:** $11^2 = 121$ and $12^2 = 144$, so the root is between 11 and 12.
> - **Place it:** extra $= 9$ and gap $= 23$, so the guess is $11 + 9/23 \approx 11.39$.
> - **Check:** $11.39^2 = 129.7321$, slightly low.
> - **Nudge:** $11.4^2 = 129.96$, which is closer. So $\sqrt{130} \approx 11.4$.
>
> The check matters because it shows how close you are without a calculator's square root button.

> [!question] Transfer to a new case  
> A town report says: "Our square park will grow from 400 square meters to 3,600 square meters. Since that is 9 times the area, the fence around it will cost 9 times as much."
>
> A **square meter** is a tile 1 meter on each side. Fencing is priced per meter of length, and that price stays the same. Is the report right?

> [!check]- Answer & Why  
> **No.** The fence will cost **3 times** as much.
>
|  | Old park | New park | Times as large |
| --- | --- | --- | --- |
| Area (square meters) | 400 | 3,600 | 9 |
| Side (meters) | 20 | 60 | 3 |
| Fence, four sides (meters) | 80 | 240 | 3 |
>
> Fence cost follows **side length**, and the side is $\sqrt{\text{area}}$. In relative change, the fence bill rises by 200%, not 800%.
>
> Something priced per square meter, such as grass seed at a fixed rate, **would** cost 9 times as much. Always ask whether a quantity follows the side or the area.

### Retention Anchors

**Decision triggers**

- "How many tiles fill a square with this side?" **Square** the side.
- "How long is the side of a square with this many tiles?" Take the **square root**.
- No perfect match? **Trap, place, check.**

**Invariants**

- $\sqrt{N} \times \sqrt{N} = N$, where $N$ is zero or a positive number.
- Side × 2 means area × 4.
- Side × 3 means area × 9.

**Error traps**

- $6^2$ is $36$, not $12$.
- Four times the number gives **twice** the root.
- Twice the number gives about **1.41 times** the root.
- Roots do not simply add: find the total area first.

**One picture to keep:** a square doubled in side holds four copies of the original.

## Chance as Long-Run Counting

## Chance as Long-Run Counting

### Advance Organizer

In **Out of How Many? Shares and Rates**, you divided a count by the group it came out of (the denominator) and could restate that share per 1,000.

That described things already counted. This unit uses the same share to say **what to expect when something is repeated**. You need this to ask of any surprising result, "How often would luck alone produce this?"

The route is: one chance → the chance it does *not* happen → several things all happening → at least one happening.

> [!question] Entry Prediction  
> A fair coin (heads and tails equally likely) has just landed heads 5 times in a row.
>
> 1. Is the next flip more likely to be heads, tails, or neither?
> 2. You now flip 3 coins. Is the chance of *at least one* head (one or more) 50%, 100%, 150% or something else?
>
> Write down both answers and a reason before reading on.

> [!check]- Answer & Why
>
> 1. **Neither.** The coin keeps no record of earlier flips.
> 2. **Something else: 87.5%.** Of the 8 equally likely results of three flips, only one (tails, tails, tails) has no head, so 7 of the 8 have at least one.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: keep flipping and keep score

Here is a made-up but realistic record of one fair coin. H means heads and T means tails.

| Flips so far | Heads | Share of heads | Heads above or below exactly half |
| --- | --- | --- | --- |
| 10 | 7 | 0.70 | 2 above |
| 100 | 56 | 0.56 | 6 above |
| 1,000 | 508 | 0.508 | 8 above |
| 10,000 | 4,985 | 0.4985 | 15 below |

The share jumps around early, then settles near 0.5. The **chance** of something (also called its probability) is the share of repeats in which it happens, over a very long run of repeats done the same way. "Long-run frequency" means exactly this: how often, in the long run.

Look at the last column too. The share gets closer to one half even though the number of heads does **not** get closer to exactly half. A gap of 15 is tiny out of 10,000, while a gap of 2 is large out of 10.

#### The other side: it does not happen

Suppose something happens in 300 of every 1,000 repeats. It fails to happen in the other 700. The two groups cover every repeat with no overlap, so their shares add to 1:

$$
0.3 + 0.7 = 1
$$

So the chance that it does not happen is $1 - 0.3 = 0.7$.

#### Representational: several flips in a row

Picture 800 people who each flip a fair coin three times. In the long-run pattern, each flip splits every group in half.

```mermaid
flowchart TD
    S["800 people flip 3 times"] --> H["400: H"]
    S --> T["400: T"]
    H --> HH["200: HH"]
    H --> HT["200: HT"]
    T --> TH["200: TH"]
    T --> TT["200: TT"]
    HH --> HHH["100: HHH"]
    HH --> HHT["100: HHT"]
    HT --> HTH["100: HTH"]
    HT --> HTT["100: HTT"]
    TH --> THH["100: THH"]
    TH --> THT["100: THT"]
    TT --> TTH["100: TTH"]
    TT --> TTT["100: TTT"]
```

Follow the all-heads path: 800 → half is 400 → half of *those* is 200 → half of *those* is 100.

$$
\frac{100}{800} = \frac{1}{2} \times \frac{1}{2} \times \frac{1}{2} = \frac{1}{8}
$$

Now find **at least one head**. You could add up seven end boxes. It is quicker to find the one box with none (TTT, 100 people) and remove it: $800 - 100 = 700$, and $700/800 = 7/8$.

#### Abstract: the rules

Two events are **independent** when knowing how one turned out does not change the chance of the other. Let A and B stand for any two events.

$$
\text{chance of not A} = 1 - \text{chance of A}
$$

$$
\text{chance of A and B} = \text{chance of A} \times \text{chance of B} \quad \text{(only if independent)}
$$

$$
\text{chance of at least one} = 1 - \text{chance of none}
$$

### First-Principles Mechanism & Misconceptions

#### Why multiply?

You are taking a **share of a share**. A keeps only some of the repeats. B then keeps only some of the ones A left. If A makes no difference to B, then B keeps its usual share of that smaller group. So half of a half is a quarter.

#### Worked example: at least one six

You roll a fair six-sided die 3 times. What is the chance of at least one six?

1. **Turn the question around.** "At least one" covers one, two or three sixes. "None" is a single case, so it is easier to count.
2. **One roll with no six:** $1 - \frac{1}{6} = \frac{5}{6}$.
3. **Three rolls with no six:** the rolls are independent, so multiply: $\frac{5}{6} \times \frac{5}{6} \times \frac{5}{6} = \frac{125}{216}$.
4. **Return to the question:** $1 - \frac{125}{216} = \frac{91}{216}$, about 0.42.

Why not add $\frac{1}{6}$ three times to get 0.50? Adding counts a run with two sixes twice, once for each six. With 7 rolls, adding would give $\frac{7}{6}$, a "chance" above 1, which is impossible.

#### Your turn: faded example

> [!question] Fill in the missing steps  
> A fair spinner has 10 equal slices and 1 is red. You spin it twice. Find the chance of at least one red.
>
> 1. One spin with no red: ___
> 2. Two spins with no red: ___
> 3. At least one red: ___

> [!check]- Answer & Why
>
> 1. $1 - \frac{1}{10} = \frac{9}{10}$, because every spin is either red or not red.
> 2. $\frac{9}{10} \times \frac{9}{10} = \frac{81}{100}$, because one spin does not change the next.
> 3. $1 - \frac{81}{100} = \frac{19}{100}$. Adding $\frac{1}{10} + \frac{1}{10} = \frac{20}{100}$ would count the red-red result twice. That result happens 1 time in 100.

#### Misconception: "After several heads, tails is due"

> [!question] Predict  
> Out of 6,400 people who each flip 6 times, about how many start with five heads? Of those, how many get heads on flip six?

> [!check]- Answer & Why  
> **Refute:** Five heads has chance $\frac{1}{32}$, so about $6{,}400 / 32 = 200$ people get that start. Their sixth flip splits about **100 heads and 100 tails**. A streak does not tilt the next flip.
>
> **Repair:** The share settles because later flips *swamp* an early streak, not because they cancel it. Start with 10 heads in a row, then suppose the next 990 flips split evenly (495 heads). The total is $505 / 1{,}000 = 0.505$. No extra tails were needed.

**Where this stops applying:** it assumes you know the coin is fair. If you do not know that, a very long streak is a reason to suspect a bent coin, which would make *heads* more likely. More flips steady the share around the coin's true chance. They do not straighten a bent coin.

#### A broken claim: "Losing all our files is a 1 in 1,000 risk"

An office keeps three copies of its files, each on its own drive. Each drive has a 1 in 10 chance of failing this year. A report multiplies: $\frac{1}{10} \times \frac{1}{10} \times \frac{1}{10} = \frac{1}{1{,}000}$.

But all three drives sit in one room that floods with a chance of 1 in 20, and a flood destroys all of them. Across 1,000 such offices, about 50 would flood and lose everything. That is at least **50 in 1,000**, not 1 in 1,000.

The arithmetic was fine. The independence assumption was false: once you know one drive drowned, the others are no longer at their usual risk. **Before multiplying, ask what could take out several at once.**

#### One more boundary

"Long run" needs something that can be repeated, at least in principle, under similar conditions. Also, listing outcomes does not make them equally likely. "It snows in Manila tomorrow" and "it does not" are two outcomes, but the chance is nowhere near one half each.

### Contrasting Cases

A bag holds 2 red and 2 blue marbles. You draw twice and want red both times.

|  | Put the first marble back | Keep the first marble out |
| --- | --- | --- |
| Chance of red, first draw | $\frac{2}{4}$ | $\frac{2}{4}$ |
| Chance of red on the second, after a first red | $\frac{2}{4}$ | $\frac{1}{3}$ |
| Independent? | Yes | **No** |
| Chance of two reds | $\frac{1}{4}$ | $\frac{1}{6}$ |

The second column is the **non-example** for simple multiplying of the usual chances. The bag "remembers" because its contents changed. You can still take a share of a share, but the second share must be the updated one: $\frac{2}{4} \times \frac{1}{3} = \frac{1}{6}$. A coin has no contents to use up.

| Question | Method |
| --- | --- |
| Will it *not* happen? | 1 minus its chance |
| Will *all* of several independent things happen? | Multiply their chances |
| Will *at least one* happen? | 1 minus the chance of none |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, why do the chances of two independent events multiply?

> [!check]- Answer & Why  
> The first event keeps only a share of all repeats. The second keeps a share of what is left. Independence means that second share is the same as usual, so you have a share of a share, which is multiplication.

> [!question] 2. Discrimination  
> For which can you multiply the two usual chances?
>
> - (a) Two separate fair dice both show 6.
> - (b) Two houses on the same street both flood this week.
> - (c) Two cards drawn from one deck, without putting the first back, are both aces.

> [!check]- Answer & Why  
> **Only (a).** Neither die affects the other. In (b), one storm can flood both, so hearing that one flooded raises the chance for the other. In (c), removing an ace leaves fewer aces for the second draw.

> [!question] 3. Streak  
> A fair coin lands tails 8 times running. A friend bets big on heads because "it has to even out." What is wrong?

> [!check]- Answer & Why  
> The chance of heads is still 0.5. Evening out refers to the **share** over many flips, which happens as new flips swamp the streak. The coin does not owe any extra heads.

> [!question] 4. Novel transfer  
> A shop changes nothing important, then checks 3 separate web pages for a "sales win." Each check has a 1 in 10 chance of showing a win by luck alone, and the checks are independent. The team announces, "We found a win!" How often would luck alone give at least one?

> [!check]- Answer & Why  
> No win on one page: $0.9$. No win on all three: $0.9 \times 0.9 \times 0.9 = 0.729$. At least one: $1 - 0.729 = 0.271$, about **27 times in 100**. Looking in more places gives luck more tries, so ask how many checks were run before being impressed by the one that "won."

> [!question] 5. Spiral link: shares and rates  
> In 2,000 repeats under the same conditions, a machine jammed 30 times. Estimate the chance of a jam as a decimal and as a rate per 1,000. What is the estimated chance of no jam?

> [!check]- Answer & Why  
> $30 / 2{,}000 = 0.015$, or **15 per 1,000**. No jam: $1 - 0.015 = 0.985$. The denominator is all 2,000 repeats. These are estimates, since a different set of 2,000 would likely give a somewhat different count.

### Retention Anchors

**Primitives**

- Chance = long-run share of repeats.
- Not happening = 1 minus happening.
- Independent = learning one result does not change the other's chance.
- All of several independent events = multiply.
- At least one = 1 minus none.

**Links**

- More repeats → the share usually settles closer to the chance.
- Early streak + many more flips → the streak is swamped, not repaid.
- More tries → more room for luck to produce at least one "hit."
- Something that can hit several at once → independence fails.

**Refuted**

- "Tails is due." A fair coin has no memory.
- "Three tries at one half each make 150%." Adding counts overlaps more than once.
- "Separate objects must be independent." Three separate drives can share one flood.

## Who Is Each Dot? Reading Scatterplots

## Who Is Each Dot? Reading Scatterplots

### Advance Organizer

**Where you are:** You are in Chapter 0, "Counting Carefully." You can already work with rates, tables and averages. This unit adds a way to *see* two measurements at once.

**Quick refresher:** An average is a total divided by a count. It hides the spread (how far individual values sit from it) and the group size.

**Problem solved:** A headline says "Towns with more of X have more of Y." Before you believe anything about *yourself*, you need to know what was actually measured, and on whom.

> [!question] Entry Prediction  
> A newsletter studies three towns. Towns where people drink more coffee also have people who sleep longer, on average.
>
> Inside those towns, do the people who drink more coffee sleep longer?
>
> **A.** Yes, they must. **B.** No, they must sleep less. **C.** The town results alone cannot tell us.
>
> Pick one and say why before opening the answer.

> [!check]- Answer & Why  
> **C.** A town average blends many people into one number. It no longer records which person drank how much or slept how long. Many different sets of people can produce the same three town averages. Below, you will see a set where people *inside* each town show the opposite pattern.

### Concrete-to-Abstract Model

#### Concrete: six students

These data are invented to keep the arithmetic small.

| Student | Hours studied | Quiz score (out of 10) |
| --- | --- | --- |
| Ana | 1 | 3 |
| Ben | 2 | 5 |
| Cora | 3 | 4 |
| Dev | 4 | 7 |
| Eli | 5 | 6 |
| Fay | 6 | 9 |

#### Picture: one row becomes one dot

A **scatterplot** is a picture with one dot for each row. An **axis** is a numbered line along an edge. A dot's position *across* shows one measurement, and its position *up* shows the other.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 260" width="100%" style="max-width:480px" role="img">  
<title>Six students: hours studied against quiz score (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none"><path d="M50 15 V220 H340" /></g>  
<g fill="currentColor" font-size="11" font-family="sans-serif">  
<text x="87" y="234">1</text><text x="127" y="234">2</text><text x="167" y="234">3</text><text x="207" y="234">4</text><text x="247" y="234">5</text><text x="287" y="234">6</text>  
<text x="36" y="184">2</text><text x="36" y="144">4</text><text x="36" y="104">6</text><text x="36" y="64">8</text><text x="30" y="24">10</text>  
<text x="140" y="254">Hours studied (across)</text>  
<text x="14" y="170" transform="rotate(-90 14 170)">Quiz score (up)</text>  
<circle cx="90" cy="160" r="5" /><text x="96" y="173">Ana</text>  
<circle cx="130" cy="120" r="5" /><text x="118" y="108">Ben</text>  
<circle cx="170" cy="140" r="5" /><text x="176" y="153">Cora</text>  
<circle cx="210" cy="80" r="5" /><text x="198" y="68">Dev</text>  
<circle cx="250" cy="100" r="5" /><text x="256" y="113">Eli</text>  
<circle cx="290" cy="40" r="5" /><text x="296" y="44">Fay</text>  
</g>  
</svg>

The dots drift upward from left to right: students who studied more **tended** to score higher. But Cora studied more than Ben and scored lower.

#### Abstract: three names for what you just did

- **Unit of observation:** the thing that one row, or one dot, stands for. Here it is *one student*.
- **Variable:** something recorded for every unit that can differ between units. Here there are two: *hours studied* and *quiz score*.
- **Association** (also called **correlation**): certain values of one variable tend to go along with certain values of the other.
  - **Positive:** the dots tend upward.
  - **Negative:** the dots tend downward.
  - **No clear tilt:** neither direction stands out.

The dots can hug a trend tightly or be spread loosely around it. A tendency is not a rule for every pair of dots.

**The invariant (the routine that never changes):**

1. Name the dot: "Each dot is one ___."
2. Name across and up, including whether each number is one measurement, an average or a rate.
3. Describe the trend using the *same kind of unit* as the dot.
4. Stop. A description of which values go together does not say that either one causes the other.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: coffee and sleep in three towns

Again, the data are invented. Each town has three people.

| Town | Cups of coffee per day | Hours of sleep, same order |
| --- | --- | --- |
| Alder | 0, 1, 2 | 7, 6, 5 |
| Birch | 2, 3, 4 | 8, 7, 6 |
| Cedar | 4, 5, 6 | 9, 8, 7 |

**Step 1: Look inside one town.** *Why:* this compares person with person. In Alder, coffee goes 0, 1, 2 while sleep goes 7, 6, 5. That is a **negative** association. Birch and Cedar show it too.

**Step 2: Make one dot per town.** *Why:* this is what the newsletter did. For Alder:

$$
\text{coffee} = \frac{0+1+2}{3} = 1 \qquad \text{sleep} = \frac{7+6+5}{3} = 6
$$

The same method gives Birch (3 cups, 7 hours) and Cedar (5 cups, 8 hours).

**Step 3: Look across towns.** *Why:* the unit of observation has changed from a person to a town. Coffee goes 1, 3, 5 while sleep goes 6, 7, 8. That is a **positive** association.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 290" width="100%" style="max-width:480px" role="img">  
<title>Downward inside each town, upward across town averages (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none">  
<path d="M50 20 V220 H340" />  
<path d="M65 124 L149 188 M149 92 L233 156 M233 60 L317 124" />  
<path d="M107 156 L275 92" stroke-dasharray="6 4" stroke-width="2.5" />  
<circle cx="107" cy="156" r="11" /><circle cx="191" cy="124" r="11" /><circle cx="275" cy="92" r="11" />  
</g>  
<g fill="currentColor" font-size="11" font-family="sans-serif">  
<circle cx="65" cy="124" r="5" /><circle cx="107" cy="156" r="5" /><circle cx="149" cy="188" r="5" />  
<rect x="144" y="87" width="10" height="10" /><rect x="186" y="119" width="10" height="10" /><rect x="228" y="151" width="10" height="10" />  
<path d="M233 54 L239 65 L227 65 Z M275 86 L281 97 L269 97 Z M317 118 L323 129 L311 129 Z" />  
<text x="56" y="110">Alder</text><text x="134" y="78">Birch</text><text x="218" y="44">Cedar</text>  
<text x="62" y="234">0</text><text x="104" y="234">1</text><text x="146" y="234">2</text><text x="188" y="234">3</text><text x="230" y="234">4</text><text x="272" y="234">5</text><text x="314" y="234">6</text>  
<text x="36" y="192">5</text><text x="36" y="160">6</text><text x="36" y="128">7</text><text x="36" y="96">8</text><text x="36" y="64">9</text><text x="30" y="32">10</text>  
<text x="140" y="252">Cups of coffee per day</text>  
<text x="14" y="170" transform="rotate(-90 14 170)">Hours of sleep (starts at 4)</text>  
<text x="50" y="272">Solid line: people inside one town</text>  
<text x="50" y="286">Dashed line and rings: town averages</text>  
</g>  
</svg>

**Step 4: Write sentences that match the dots.**

- ✅ "Across these three *towns*, higher average coffee went with higher average sleep."
- ✅ "Inside each town, *people* who drank more coffee slept less."
- ❌ "People who drink more coffee sleep longer."
- ❌ "Coffee helps you sleep."

#### Why you cannot work backward from town dots

```mermaid
flowchart TD
    A["9 person dots<br/>each keeps one person's coffee and sleep"]
    B["3 town dots<br/>each keeps one town's two averages"]
    A -->|"average within each town"| B
    B -.->|"cannot rebuild: who had what is lost"| A
```

A town dot also hides how many people it stands for. A town of 200 and a town of 200,000 can look identical on the plot.

#### Faded practice

> [!question] Your turn: three sports clubs  
> Each player has weekly practice hours and points scored in a test game.
>
| Club | Practice hours | Points, same order |
| --- | --- | --- |
| North | 1, 2, 3 | 10, 12, 14 |
| East | 4, 5, 6 | 7, 9, 11 |
| West | 7, 8, 9 | 4, 6, 8 |
>
> **Done for you:** Inside North, more practice went with more points. North's club dot is (2 hours, 12 points).
>
> **You finish:**
>
> 1. Find the club dots for East and West.
> 2. Describe the trend inside East and West.
> 3. Describe the trend across the three club dots.
> 4. Write one honest sentence about clubs and one about players.

> [!check]- Answer & Why
>
> 1. East: hours $(4+5+6) \div 3 = 5$, points $(7+9+11) \div 3 = 9$. West: hours 8, points 6.
> 2. Both are positive, because players with more hours scored more.
> 3. Negative: hours rise 2, 5, 8 while points fall 12, 9, 6.
> 4. Clubs: "Clubs with more average practice had lower average points." Players: "Within each club, players who practiced more scored more."
>
> **Why:** The two sentences compare different things. Neither shows that practicing less would raise anyone's score.

#### Repair two tempting mistakes

**Mistake 1: "A trend in a group applies to every individual in it."**  
It does not. In the student plot, the trend went up, yet Cora studied more than Ben and scored 4 to his 5. A trend summarizes many dots, and single dots or pairs can run against it.

**Mistake 2: "A trend across towns or countries must hold for people."**  
It need not. The coffee trend was upward across towns and downward inside every town. It can also match for people, but you need person-level data to find out.

Notice one more thing. If you pool all nine people and ignore their towns, the dots drift slightly **upward**. So also say *which* people are being compared.

Adding more towns could make the town pattern clearer, but it would still be a pattern about towns.

### Exit Check (Production & Transfer)

> [!question] A new headline  
> A report on 40 countries (invented) plots **TV sets per 1,000 people** across and **average age at death** up. The dots tend upward. The headline reads: **"Own a TV, Live Longer!"**
>
> Without looking back:
>
> 1. What is the unit of observation, and what are the two variables?
> 2. Write one honest sentence describing the association.
> 3. Explain why the headline does not follow. Give two separate reasons.
> 4. What would each dot need to be to check the pattern among people inside one country?

> [!check]- Answer & Why
>
> 1. The unit is **one country**. The variables are TV sets per 1,000 people and average age at death.
> 2. "Among these 40 countries, those with more TV sets per 1,000 people tended to have a higher average age at death."
> 3. **Wrong unit:** the dots are countries, so they do not show whether TV owners live longer than non-owners. **Description is not cause:** even a person-level upward trend would only show that the two go together, not that getting a TV lengthens anyone's life.
> 4. **One person in that country**, recording how many TV sets the person had and the person's age at death.
>
> **Why this works:** naming the dot first stops you from quietly swapping "countries" for "you."

### Retention Anchors

**Core ideas**

- **Unit of observation:** who or what one dot is.
- **Variable:** a recorded feature that can differ between units.
- **Association (correlation):** a tendency for values of two variables to go together.

**Links to remember**

- One row → one dot → one unit.
- Averaging people → group dots → individual pairings are lost.
- Association → a description, **not** by itself evidence that one thing causes the other.

**Boundary conditions**

- A group trend may match, vanish or reverse among individuals.
- An individual-level trend still allows exceptions.
- A curve, such as a U shape, can show an association with no overall up or down tilt. "Correlation" often refers only to the straight-line kind, so look at the picture.

**Coming next:** With "Reminder Users Study More!", you will examine what different kinds of headline sentences promise.

## Chapter 0 Synthesis: Counting Carefully: The Arithmetic Under Every Study

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Decide who or what is being counted"] --> B["Share or rate = count ÷ group size"]
    S["Squares and roots: side and area scale differently"] -->|"area can be the group size"| B

    B --> C["Compare rates: gap and relative change"]
    B --> D["Two-way table: the words after 'of' set the denominator"]
    D -->|"group sizes give the mix"| E["Overall rate = weighted average of group rates"]
    E -->|"mixes differ"| F["Overall comparison can mislead or reverse"]
    E --> G["One summary number can hide spread"]
    S -.->|"tool used later to measure spread"| G

    B -->|"over many repeats"| H["Chance = long-run share"]
    D -->|"does knowing one result change the other share?"| I["Independent or not"]
    H --> I
    I -->|"if independent"| J["All: multiply. At least one: 1 − none"]
    H --> K["More repeats: share usually settles closer to the chance"]

    A --> L["Scatterplot: one dot per unit"]
    G -->|"group averages as dots lose individual pairings"| L
    L --> M["Association between variables"]
    M -.->|"not enough by itself to show"| N["Cause"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode | Quick check |
| --- | --- | --- | --- | --- |
| **Count** vs **rate** | You need the number of people affected, such as beds needed | You are comparing groups of different sizes | The bigger group looks worse only because it is bigger | "Out of how many, over what time?" |
| **Percentage points** vs **percent change** | Reporting new − start | Reporting (new − start) ÷ start | Calling 2% → 3% "a 1% increase" | "Than what starting rate?" |
| **Of A, share that are B** vs **of B, share that are A** | The group in question is A | The group in question is B | "Most late students walk" becomes "most walkers are late" | Put the words after "of" underneath |
| **Midpoint** vs **weighted average** | Groups are the same size | Group sizes differ | A small group counts as much as a large one | Total successes ÷ total people |
| **Overall rate** vs **group-by-group rates** | You want what happened to everyone together | You want like compared with like | A difference in mix is read as a difference in performance | "What was the mix?" |
| **Average** vs **spread** | You want total ÷ number | You want to know how far values sit from it | Assuming most people are near the average | Look for extreme values |
| **Scaling the side** vs **scaling the area** | A length is multiplied by $k$, so area is multiplied by $k^2$ | Area is multiplied by $m$, so side is multiplied by $\sqrt{m}$ | Thinking double side means double area | Picture the four copies |
| **All of** vs **at least one** | Every event must happen: multiply if independent | One success is enough: 1 − chance of none | Adding chances and passing 100% | "What does 'none' look like?" |
| **Independent** vs **linked events** | Learning one result leaves the other's chance unchanged | A shared cause or influence changes it | Multiplying chances for two things that fail together | Compare "B given A happened" with "B overall" |
| **Group dots** vs **individual dots** | The claim is about places, classes or other groups | The claim is about people | A town-level trend is read as a person-level trend | "Who is each dot?" |
| **Association** vs **cause** | Describing what tends to go together | Claiming that changing one would change the other, which needs more evidence | "Linked to" is read as "produces" | "What did the data actually record?" |

### Interleaved Practice Set

> [!question] 1. The fountain notice  
> A school notice says: "82% of the students who got stomach aches this week drank from the old fountain."
>
|  | Stomach ache | No stomach ache | Total |
| --- | --- | --- | --- |
| Drank from fountain | 36 | 264 | 300 |
| Did not drink | 8 | 92 | 100 |
>
> Is the 82% correct? How much more common were stomach aches among drinkers? Does this show the fountain caused them?

> [!check]- Answer & Why
>
> - **The 82% is correct.** Of the 44 students with aches, 36 drank: $36 \div 44 \approx 82\%$.
> - **The fair comparison runs the other way.** Drinkers: $36 \div 300 = 12\%$. Non-drinkers: $8 \div 100 = 8\%$.
> - **Gap:** 4 percentage points. **Relative change:** $4 \div 8 = 50\%$ more. At the non-drinkers' rate, 300 students would give 24 cases, so there are 12 extra.
> - **Cause is not shown.** This is an association. Drinkers may differ in other ways, such as being the students who play outside at lunch.
>
> **Why it matters:** 82% sounds huge partly because most students (300 of 400) drank from the fountain.

> [!question] 2. Two pumps  
> A building has two water pumps. Over 100 stormy days, pump A failed on 10, pump B failed on 10, and **both** failed on 8. A manager says: "Each fails 10% of the time, so both fail only 1% of the time." What is wrong, and on how many days did at least one fail?

> [!check]- Answer & Why
>
> - **The pumps are not independent.** B failed on $10 \div 100 = 10\%$ of all stormy days, but on $8 \div 10 = 80\%$ of the days when A failed.
> - **Multiplying does not apply.** $0.1 \times 0.1 = 0.01$ would mean about 1 day in 100. The record shows 8 days, which is 8 times as many (a gap of 7 points).
> - **At least one failed:** $10 + 10 - 8 = 12$ days. Subtract 8 because those days were counted twice.
>
> **Why it matters:** a backup protects less when it tends to fail at the same time as the thing it backs up. A shared power line would be one thing to check.

> [!question] 3. The review center's big year  
> A review center advertises: "Our pass rate jumped from 46% to 64%. Our teaching improved!"
>
|  | First-time takers | Repeat takers |
| --- | --- | --- |
| Year 1 | 80 people, 40% passed | 20 people, 70% passed |
| Year 2 | 20 people, 40% passed | 80 people, 70% passed |
>
> Check the numbers, describe the change two ways, and judge the claim.

> [!check]- Answer & Why
>
> - **Year 1:** $32 + 14 = 46$ passes out of 100. **Year 2:** $8 + 56 = 64$ out of 100. Both figures are correct.
> - **Change:** +18 percentage points, or $18 \div 46 \approx 39\%$ more.
> - **The claim is not supported.** Neither group's rate moved. Only the mix moved, toward the group with the higher rate.
> - **Midpoint trap:** $(40\% + 70\%) \div 2 = 55\%$ is neither year's result, because the groups were not equal in size.

> [!question] 4. Two square districts  
> In the same month, North District (a square with 2 km sides, 8,000 residents) had 60 fever cases. South District (a square with 6 km sides, 36,000 residents) had 180. A headline says: "South hit three times harder." Do you agree?

> [!check]- Answer & Why
>
| Measure | North | South |
| --- | --- | --- |
| Cases | 60 | 180 |
| Cases per 1,000 residents | $60 \div 8{,}000 = 7.5$ per 1,000 | $180 \div 36{,}000 = 5$ per 1,000 |
| Area | $2^2 = 4$ km² | $6^2 = 36$ km² |
| Cases per km² | 15 | 5 |
>
> - **South has three times the count**, but "hit harder" suggests risk to a resident, and that is higher in North: 2.5 more per 1,000, or 50% more.
> - **South's side is 3 times as long, so its area is 9 times as large**, not 3 times.
> - **The question picks the measure.** Use counts to plan medicine supplies, cases per resident to compare risk, and cases per km² to see how closely packed the cases are.

### Novel Transfer Challenge

> [!question] The seed flyer  
> A flyer promotes a new rice seed, "SunRise." Judge each claim.
>
> **Claim A.** "Our square test plot with 20 m sides gave 150 kg. The old seed's square plot with 10 m sides gave only 50 kg. Triple the harvest!"
>
> **Claim B.** "25% of SunRise farms had an excellent harvest, against 15% of old-seed farms."
>
| Excellent / total farms | SunRise | Old seed |
| --- | --- | --- |
| Irrigated | 24 / 80 | 7 / 20 |
| Rain-fed | 1 / 20 | 8 / 80 |
>
> **Claim C.** "We planted 3 showcase plots, and at least one had a bumper crop. With old seed, a plot has only a 20% chance of that."
>
> **Claim D.** A scatterplot with one dot per village shows that villages using more SunRise tend to have higher average income. "SunRise makes farmers richer."

> [!check]- Answer & Why  
> **A: the comparison reverses per square metre.**
>
> - Areas are $20^2 = 400$ m² and $10^2 = 100$ m², so the SunRise plot is 4 times as large.
> - SunRise gave $150 \div 400 = 0.375$ kg per m². Old seed gave $50 \div 100 = 0.5$ kg per m².
> - SunRise produced **25% less** for each square metre.
>
> **B: the totals are correct, but the mix drives them.**
>
> - Overall: $25 \div 100 = 25\%$ against $15 \div 100 = 15\%$.
> - Irrigated: **30%** against **35%**. Rain-fed: **5%** against **10%**. SunRise is 5 points lower in both.
> - Most SunRise farms were irrigated, where excellent harvests were more common with either seed.
> - With half of each land type, SunRise would give 17.5% and old seed 22.5%.
>
> **C: this result is unremarkable.**
>
> - If old-seed plots are independent, the chance of no bumper crop in 3 plots is $0.8^3 = 0.512$.
> - The chance of at least one is $1 - 0.512 = 0.488$, **about half**.
> - The flyer compares a three-plot result with a one-plot chance. Neighbouring plots may also share weather and soil, so ask how independent they are and how many of the 3 succeeded.
>
> **D: the plot shows a village-level association only.**
>
> - Each dot is a village, so it cannot show that the farmers who planted SunRise are the ones earning more.
> - Even farm-by-farm data showing the same link would not by itself show cause. Irrigation or existing wealth could be connected to both seed choice and income.
>
> **Bottom line:** the flyer does not show that SunRise is better. A and B point the other way in these numbers, although that alone does not prove SunRise is worse. A stronger test would compare the two seeds on plots of equal size and similar land under the same conditions, repeated many times.


# What a Causal Claim Promises

## 'Reminder Users Study More!' Three Kinds of Claim

## 'Reminder Users Study More!' Three Kinds of Claim

### Advance Organizer

This course builds one skill: deciding whether a study or headline has earned what it says. The first step is to work out **what it is saying**. A **claim** is a sentence that states something that could turn out right or wrong, and different kinds of claim need different kinds of support.

**Where this sits:** Chapter 1, *What a Causal Claim Promises*. Here you learn to tell three kinds of claim apart. Later units ask what evidence the strongest kind needs.

**Two refreshers:**

- A difference can be reported as a **gap** (percentage points) or as a **multiple** (such as "twice as likely").
- On a scatterplot, **each dot is one unit of observation**, such as one student or one town.

---

> [!question] Entry Prediction  
> StudyPing is an invented study app. It surveys 1,000 students about last week.
>
|  | Studied 5+ hours | Studied under 5 hours | Total |
| --- | --- | --- | --- |
| Reminders **on** | 240 | 160 | 400 |
| Reminders **off** | 180 | 420 | 600 |
| **Total** | 420 | 580 | 1,000 |
>
> The headline reads **"Reminder Users Study More!"** The company now plans to switch reminders on for all 600 students who had them off. How many of those 600 will study 5+ hours?
>
> **(a)** about 180 **(b)** about 360 **(c)** this table cannot tell us
>
> Pick one and write down your reason before opening the answer.

> [!check]- Answer & Why  
> **(c).** It is tempting to say: "60% of users study 5+ hours, and 60% of 600 is 360." That assumes the reminder itself produces the difference. The table only shows who studied how much among students who **already had** reminders on or off. As you will see below, 180 and 360 are both compatible with these exact counts.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete. One table, three sentences

First read the table by rows:

- Reminders on: $240 \div 400 = 60\%$ studied 5+ hours.
- Reminders off: $180 \div 600 = 30\%$ studied 5+ hours.
- The gap is **30 percentage points**, and the multiple is **2 times**.

The direction matters. "Of reminder users, 60% studied 5+ hours" is a row share. "Of those who studied 5+ hours, 57% had reminders on" ($240 \div 420$) is a column share and answers a different question.

Now three people look at the same table.

| Who speaks | What they say |
| --- | --- |
| A reporter | "Last week, 60% of reminder users studied 5+ hours, against 30% of the others." |
| A tutor | "This new student has reminders on, so I expect she is more likely to put in 5+ hours." |
| An app designer | "Switch reminders on and students will study more." |

The sentences sound alike, but each promises something different.

#### Step 2: Representational. What each sentence promises

| Kind of claim | The promise | What it is about | What would count against it |
| --- | --- | --- | --- |
| **Descriptive** | **What is** (or was) | Cases already looked at | A recount gives different numbers |
| **Predictive** | **What to expect** | A case whose answer you have not checked | Guesses for new, similar cases keep missing |
| **Causal** | **What would change if we acted** | The result of changing something | We change it and the outcome does not shift because of our change |

Checking that last box fairly is harder than it sounds, and much of this course is about how to do it.

#### Step 3: Abstract. The sorting rule

> **Sort a claim by what it asks you to believe, starting with the biggest promise: change, then expectation, then report.**

```mermaid
flowchart TD
    S["A factual claim from a headline or report"] --> Q1{"Does it say that changing one thing<br/>would change another?"}
    Q1 -->|Yes| C["CAUSAL<br/>What would change if we acted"]
    Q1 -->|No| Q2{"Does it say what to expect for<br/>a case not yet checked?"}
    Q2 -->|Yes| P["PREDICTIVE<br/>What to expect"]
    Q2 -->|No| D["DESCRIPTIVE<br/>What is"]
```

Words give clues:

- **Descriptive:** "was", "had", "of those surveyed".
- **Predictive:** "expect", "is likely to", "is a sign of".
- **Causal:** "boosts", "cuts", "leads to", "helps", "prevents", and advice such as "so you should try it".

These are only clues. "Reminder Users Study More!" could be a plain report, but many readers hear "reminders will make me study more." Ask what the writer wants you to **do** with the sentence.

#### Worked Example

**Headline:** *"Members who log meals lose more weight. Start logging today!"*

**Data (invented):** Of 200 members who logged meals, 90 lost at least 2 kg. Of 300 who did not log, 60 did.

| Step | What to do | Why |
| --- | --- | --- |
| 1 | Split it: "Members who log meals lose more weight" and "Start logging today!" | One headline can carry two different promises. |
| 2 | Compute the shares: $90 \div 200 = 45\%$ and $60 \div 300 = 20\%$. The gap is 25 points. | Compare shares, since the groups differ in size. |
| 3 | Label the first sentence **descriptive**. | It can be read as a report about these 500 members. The counts support it. |
| 4 | Label the advice as resting on a **causal** claim. | "Start logging" only makes sense if starting would change your weight loss. |
| 5 | Judge the advice: **not shown by these counts.** | These members chose whether to log. The counts do not show what happens when someone is moved from not logging to logging. |

A **predictive** use is also available: "a similar member who logs is more likely to have lost 2 kg than one who does not." The counts can support that, as long as new members resemble these ones and decide about logging in the same way.

#### Your Turn (Faded Example)

> [!question] Fill in the steps  
> *"Dog owners walk more. Want to get moving? Get a dog."*  
> Of 500 dog owners, 300 walk 30+ minutes a day. Of 1,000 non-owners, 350 do.
>
> 1. The two shares are ___ and ___, a gap of ___ points.
> 2. "Dog owners walk more" can be read as a ___ claim.
> 3. "Get a dog" rests on a ___ claim.
> 4. Do the counts show that claim? Why or why not?

> [!check]- Answer & Why
>
> 1. $300 \div 500 = 60\%$ and $350 \div 1{,}000 = 35\%$, a gap of **25 points**.
> 2. **Descriptive**: it reports what was seen in these 1,500 people.
> 3. **Causal**: it says that getting a dog would change how much you walk.
> 4. **No.** People who already enjoy walking might be the ones who choose to get dogs. The counts could look like this even if a new dog changed nothing. They also could look like this if dogs really do get people walking. The counts alone do not settle which.

---

### First-Principles Mechanism & Misconceptions

#### Why the same table can predict but not promise change

Here are two possible stories behind StudyPing's numbers. Both are imagined.

**Story 1: the reminder does the work.** The two groups of students are alike, and the reminder lifts the share from 30% to 60%. Switching it on for the other 600 gives about **360** who study 5+ hours.

**Story 2: keenness does the work.** Keen students like switching reminders on, and they also study more. The reminder itself does nothing. The app never asked who was keen.

| Reminders | Keen students (studied 5+ / all) | Other students (studied 5+ / all) | Everyone (studied 5+ / all) |
| --- | --- | --- | --- |
| On | 224 / 320 = 70% | 16 / 80 = 20% | **240 / 400 = 60%** |
| Off | 84 / 120 = 70% | 96 / 480 = 20% | **180 / 600 = 30%** |

Look inside each type of student: reminders on or off makes no difference. The overall 60% and 30% differ because the **mix** differs. The "on" group is 80% keen ($320 \div 400$), while the "off" group is only 20% keen ($120 \div 600$). Each overall share is a weighted average of 70% and 20%.

Switching reminders on for the other 600 leaves about **180** who study 5+ hours.

The app sees only the last column, which is identical in both stories.

| Sentence | Story 1 | Story 2 |
| --- | --- | --- |
| "60% of users studied 5+ hours" (descriptive) | True | True |
| "A student who chose reminders is more likely to study 5+ hours" (predictive) | True | True |
| "Switching reminders on raises studying" (causal) | True | **False** |

That is the core mechanism: **a pattern can be a reliable clue without being a working lever.**

#### Predict → Refute → Repair

> [!question] Predict  
> Seeing many people carry umbrellas in the morning is a decent sign that it will rain. A mayor wants rain, so she hands everyone an umbrella. What happens?

> [!check]- Answer & Why  
> Nothing happens to the rain. Umbrellas help you **expect** rain, but handing them out does not **produce** it.

**The misconception:** "If two things move together, changing one will change the other."

**Refutation:** Umbrellas and rain move together, and handing out umbrellas does not bring rain. In Story 2, reminders and study time move together, and switching reminders on does nothing.

**Repair:** Two things moving together (an association) can support a description and often a prediction. A claim about change needs its own evidence. An association also does **not** prove that there is no effect: Story 1 remains possible.

#### Would more data fix it?

> [!question] Predict  
> StudyPing surveys 100,000 students and finds exactly the same percentages. Is the causal claim now shown?

> [!check]- Answer & Why  
> **No.** Multiply every count in the Story 2 table by 100. The percentages stay the same, and reminders still do nothing. More students can make you surer that the pattern is not a fluke of a small group. They cannot tell you which story produced it. An official-sounding stamp such as "statistically verified" does not turn a pattern into a lever either.

#### Boundary conditions

- **A predictive claim need not be about the future.** "The street is wet, so it probably rained" is about the past, which you did not see.
- **A predictive claim can break when people act.** In Story 2, if everyone gets reminders, the "on" group is now all 1,000 students. Only $420 \div 1{,}000 = 42\%$ study 5+ hours, so the old 60% guess fails.
- **A descriptive claim has a limited reach.** The table describes 1,000 surveyed students in one week. It does not by itself describe all students.
- **The kind of claim is separate from its truth.** A description can be miscounted, and a causal claim can be correct. Sorting tells you what support to look for.

---

### Contrasting Cases

| Setting | Descriptive: what is | Predictive: what to expect | Causal: what would change |
| --- | --- | --- | --- |
| Home fires | "Last year the east side had 12 fires per 10,000 homes and the west side had 6." | "An east side home is more likely than a west side home to have a fire next year." | "Moving your family west will lower your fire risk." |
| Online shop | "Last month, shoppers with a wish list bought more often than others." | "This shopper has a wish list, so she is a likely buyer." | "Getting more shoppers to make wish lists will raise sales." |

**Non-example:** "Every student deserves a quiet place to study." This says what **ought** to be. Counting cannot settle it on its own, so it is none of the three kinds.

**Near miss:** "Turn on reminders!" A command is not true or false. Still, as study advice it leans on a hidden causal claim, and that claim is what you should examine.

---

### Exit Check (Unassisted Production)

Answer each one from memory before opening it.

> [!question] 1. Explain the mechanism  
> Why can one table support a prediction but fail to show that acting will change anything? Answer in two or three sentences.

> [!check]- Answer & Why  
> A prediction only needs the pattern to keep holding for similar cases arising in the same way. A causal claim says that the outcome will shift when we change something. Different stories, one where the thing does the work and one where it does nothing, can produce the same counts.

> [!question] 2. Tell them apart  
> Label each sentence.
>
> - **A.** "It rained on 18 of the 30 days last June."
> - **B.** "The lawn is soaked, so it probably rained overnight."
> - **C.** "Cut your screen time and you will sleep better."
> - **D.** "People who use screens late tend to report poor sleep, so expect this late-night user to report it too."

> [!check]- Answer & Why
>
> - **A: descriptive.** It counts days already observed.
> - **B: predictive.** It guesses something unchecked from a visible clue, even though the event is in the past.
> - **C: causal.** It promises that your action will change your sleep.
> - **D: predictive.** It is about what to expect from a person, with no promise that changing screen use would change sleep.

> [!question] 3. New case  
> In one city, brightly lit areas had 4 break-ins per 1,000 homes last year, and dimly lit areas had 10.
>
> - An insurer says: "Expect more claims from homes in dim areas."
> - The mayor says: "Add lamps and break-ins will fall. We counted 2 million homes, so this is proven."
>
> Give the gap and the multiple, label both statements, and judge the mayor's reasoning.

> [!check]- Answer & Why
>
> - **Gap and multiple:** dim areas had 6 more break-ins per 1,000 homes, which is 2.5 times the rate.
> - **Insurer: predictive.** The pattern can guide expectations while areas stay as they are.
> - **Mayor: causal.** The counts do not show it. For instance, richer areas might have both more lamps and more locks and alarms. Lamps might also help. These numbers cannot separate the two.
> - **The 2 million homes** make the recorded pattern better established. They do not show what new lamps would do.

> [!question] 4. Spiral link: read the dots  
> Each dot below is from an invented survey of students.
>
> What is one dot? Then write one descriptive, one predictive, and one causal sentence about the plot, and say which the plot cannot show by itself.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 370 270" width="100%" style="max-width:460px" role="img" aria-label="Scatterplot in which students with more reminder days tend to report more study hours">  
<title>Reminder days and study hours (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="11">  
<text x="190" y="12" text-anchor="middle">Reminder days and study hours (svg_diagram)</text>  
<path d="M40 20 V220 H355" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="33" y="224" text-anchor="end">0</text><text x="33" y="124" text-anchor="end">5</text><text x="33" y="28" text-anchor="end">10</text>  
<g text-anchor="middle"><text x="55" y="235">0</text><text x="95" y="235">1</text><text x="135" y="235">2</text><text x="175" y="235">3</text><text x="215" y="235">4</text><text x="255" y="235">5</text><text x="295" y="235">6</text><text x="335" y="235">7</text></g>  
<text x="195" y="257" text-anchor="middle">Days per week with reminders on</text>  
<text x="12" y="120" text-anchor="middle" transform="rotate(-90 12 120)">Hours studied per week</text>  
<circle cx="55" cy="180" r="4" /><circle cx="55" cy="160" r="4" /><circle cx="95" cy="190" r="4" /><circle cx="95" cy="140" r="4" /><circle cx="135" cy="160" r="4" /><circle cx="135" cy="120" r="4" /><circle cx="175" cy="150" r="4" /><circle cx="175" cy="100" r="4" /><circle cx="215" cy="140" r="4" /><circle cx="215" cy="80" r="4" /><circle cx="255" cy="110" r="4" /><circle cx="255" cy="60" r="4" /><circle cx="295" cy="120" r="4" /><circle cx="295" cy="70" r="4" /><circle cx="335" cy="90" r="4" /><circle cx="335" cy="40" r="4" />  
</g>  
</svg>

> [!check]- Answer & Why
>
> - **One dot** is one student, showing that student's reminder days and study hours.
> - **Descriptive:** "In this group, students with more reminder days tended to report more study hours."
> - **Predictive:** "A similar student with 6 reminder days will probably report more hours than one with 1 day." This is a tendency, not a guarantee for every pair.
> - **Causal:** "Giving a student more reminder days will raise their study hours."
>
> The plot **cannot show the causal sentence by itself**. A rising cloud shows that the two go together, not what happens when someone changes one of them.

---

### Retention Anchors

**Three primitives**

- **Descriptive claim:** what is.
- **Predictive claim:** what to expect for a case not yet checked.
- **Causal claim:** what would change if we acted.

**Key links**

- The same pattern can come from a story where acting works and a story where it does nothing.
- Advice to act leans on a causal claim.
- More cases sharpen a pattern but do not say what produced it.

**Refuted:** "They move together, so changing one will change the other."

**One question to carry:** *Is this sentence reporting, expecting, or promising change?*

**Next:** *'I Took It and Got Better'* takes the causal claim and looks closely at what it promises.

## 'I Took It and Got Better': The Road Not Taken

## 'I Took It and Got Better': The Road Not Taken

### Advance Organizer

**Where you are:** Chapter 1, *What a Causal Claim Promises*. You have sorted claims into three kinds. Now you look inside the third kind.

- **Refresher on claims:** a descriptive claim says what is, a predictive claim says what to expect, and a causal claim says what would change if something were done differently.
- **Refresher on averages:** an average turns many numbers into one, hides the spread around it, and tends to be steadier for larger groups.

**The problem this solves:** ads, friends and headlines say "I did X, then Y got better, so X works." To judge that, you need to know exactly what "X works" promises.

**Three new ideas:** the counterfactual, the individual effect and the average causal effect.

> [!question] Entry Prediction  
> Mia has a sore throat on Monday. She takes a new syrup. By Thursday she feels fine. She says, "That syrup works."
>
> Which is best supported: **(a)** the syrup helped her, **(b)** it did nothing, or **(c)** her story cannot settle it? Say what fact you would need.

> [!check]- Answer & Why  
> **(c).** You would need to know how Mia's Thursday would have gone if she had *not* taken the syrup, with everything else at the start the same. Her story doesn't contain that. Note that (b) also goes too far: "not shown to work" differs from "shown not to work."

### Intuition to Formalism

#### Concrete: one Monday, two roads

On Monday, Mia could take the syrup or leave it. She takes it. That road now happens, and you can record every step of it. The other road never happens.

<!-- tapestry-visual:start id=ch01.it02.v1 -->
![A forked path. The walked branch, taking syrup, ends with a well person on Thursday. The faint untaken branch ends in fog with a question mark. A dashed bracket marks the gap between the two endings.](Attachments/ch01_it02_v1.jpg)
*The effect for Mia is the gap between two endpoints, and only one endpoint is ever seen.*
<!-- tapestry-visual:end id=ch01.it02.v1 -->

**How the picture maps:** the fork is the choice, the solid branch is what happened, the faint branch is what would have happened otherwise, and the bracket is what the syrup did.

**Where the picture breaks:** on a real path you can walk back and try the other branch. Mia cannot get Monday back. Also, the bracket does not promise a gap: both roads might end the same way.

#### Representational: three hidden truths, one story

Suppose an all-knowing observer could see both roads. Here are three possible versions of Mia.

| Hidden version | Days to recover **with** syrup | Days to recover **without** | What the syrup did | What Mia says |
| --- | --- | --- | --- | --- |
| A | 3 | 6 | Saved 3 days | "I took it and was fine in 3 days." |
| B | 3 | 3 | Nothing | "I took it and was fine in 3 days." |
| C | 3 | 2 | **Cost** 1 day | "I took it and was fine in 3 days." |

The last column never changes. Her honest story fits a syrup that helps, does nothing, or slows recovery.

#### Abstract: the rule

A **counterfactual** is what would have happened otherwise: the outcome (the result you care about) for the *same* person at the *same* time, had one thing been done differently.

The **individual effect** is the gap between the two roads for one person:

$$
\text{effect} = \text{days with syrup} - \text{days without syrup}
$$

A negative result means fewer days sick. For Mia you have:

$$
\text{effect} = 3 - \text{(unknown)}
$$

That is one equation with two unknowns, the effect and the missing number. Rearranging cannot solve it. **The individual effect is never directly seen.**

#### From one person to the average

Now give the all-knowing observer five people.

| Person | With syrup (days) | Without (days) | Individual effect |
| --- | --- | --- | --- |
| Mia | 3 | 6 | −3 |
| Ben | 4 | 4 | 0 |
| Carla | 5 | 4 | +1 |
| Dino | 2 | 6 | −4 |
| Ella | 6 | 10 | −4 |
| **Average** | **4** | **6** | **−2** |

The **average causal effect** is the average of all the individual effects: here, $-10 \div 5 = -2$ days. You get the same number from the column averages, $4 - 6 = -2$.

It compares **the same five people** in two worlds: all of them take it, or none of them do. It does *not* say everyone saves 2 days. Ben gains nothing, and Carla does worse.

In real life, if all five take the syrup, the "without" column is five question marks. Averages can sometimes be *estimated* with a suitable study design, but testimonials alone don't do it.

### First-Principles Mechanism & Misconceptions

#### Why one person reveals only one road

Taking the syrup and not taking it, at the same moment, exclude each other. Choosing one means the other outcome is never produced, so there is nothing to record. Better instruments don't help.

- **Trying again next month** gives a different cold at a different time.
- **Asking Mia's twin** gives a different person's road.
- **Using how Mia felt on Monday** gives her starting point, not where the no-syrup road would have ended on Thursday.

That last one matters most. **A before-and-after change is not automatically the effect.** Colds often clear up with nothing done at all.

#### Boundary: when is a guess about the other road convincing?

You flip a switch in a dark room and the light comes on. You can be very confident the room would have stayed dark otherwise, because dark rooms with untouched switches tend to stay dark. "Before" is then a good guess for the unwalked road.

A sore throat, a pain level or a test score can change on its own. There, "before" is a weak guess. Either way, it is a guess backed by reasons, not an observation.

#### Worked example

**Claim:** "Jay turned on study reminders and his quiz score rose from 60 to 75. Reminders added 15 points."

| Step | Answer | Why this step |
| --- | --- | --- |
| 1. Who? | Jay, this month | An effect belongs to someone at some time. |
| 2. Which two worlds? | Reminders on vs. reminders off | "Added" says something would differ without them. |
| 3. Which outcome? | This month's quiz score | Both roads must be measured the same way. |
| 4. What is seen? | 75 | Jay walked the "on" road. |
| 5. What is missing? | His score this month with reminders off | That road never happened. |
| 6. What follows? | Effect = 75 − unknown | 60 is last month's score, not the missing one. |

**Verdict:** the 15-point rise may be real, but the story does not show that reminders caused 15 points of it. If Jay would have scored 72 anyway, the effect is 3 points.

#### Faded example: your turn

> [!question] Fill in the missing steps  
> Lito rates his knee pain 8 out of 10. He uses a cream for two weeks and then rates it 3. An ad says, "The cream removed 5 points of pain."
>
> 1. Who? *Lito, over these two weeks.*
> 2. Which outcome? *Pain rating at the end of two weeks.*
> 3. Which two worlds? ______
> 4. What is seen, and what is missing? ______
> 5. If an all-knowing observer said his rating without the cream would have been 4, what is the effect? ______

> [!check]- Answer & Why  
> 3. Lito uses the cream vs. the same Lito, same two weeks, does not.  
> 4. Seen: 3, with the cream. Missing: the rating after two weeks without it.  
> 5. $3 - 4 = -1$. The cream lowered his pain by 1 point, not 5. The other 4 points of the drop would have happened anyway. The starting 8 never enters the subtraction.

#### Misconception: "Getting better after taking something shows it worked"

> [!question] Predict  
> A website displays 2,000 honest reviews: "I took QuickWell and felt better within a week." Does the large number show that QuickWell works?

> [!check]- Answer & Why  
> **Refute:** no. You now have 2,000 walked roads and still none of the matching unwalked ones. If all 2,000 would have felt better within a week anyway, you would see exactly these reviews with an effect of zero.
>
> **Repair:** ask, "How would these same people have done without it?" More reviews can make it clearer that people who take it *often feel better*. That is a description. It does not fill in the missing road, however large the pile grows.

Here is the same point with all-knowing numbers for 1,000 people:

| World | Better within a week |
| --- | --- |
| All 1,000 take QuickWell | 700 |
| The same 1,000 take nothing | 650 |

The average causal effect is $70\% - 65\% = 5$ **percentage points**. So 700 people could truthfully say "I took it and got better," while the net gain is only 50 recoveries. The 50 is a *net* figure: more than 50 might be helped if some others are harmed.

#### A related trap: "They go together, so one causes the other"

Suppose people who take a vitamin report fewer colds than people who don't. That is an **association**, and it looks at *different people*, each on the road they walked. The causal claim asks about the *same people* on both roads. The association alone does not tell you that answer.

### Contrasting Cases

| Statement | Kind | What it compares or reports |
| --- | --- | --- |
| "The syrup shortened Mia's cold." | Causal, one person | Mia with syrup vs. the same Mia without |
| "Reminders raise these students' average study time." | Causal, average | All these students with reminders vs. the same students without |
| "The new checkout button increased this week's sales." | Causal, different setting | This week's visitors seeing the new button vs. the same visitors, same week, seeing the old one |
| **Non-example:** "30 of 40 syrup users recovered within a week." | Descriptive | Reports what happened; needs no unwalked road |

The first and last rows can both mention syrup and recovery. The difference is the promise. "Shortened" promises that something would have gone differently otherwise. "30 of 40 recovered" promises only a count.

### Exit Check

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Why can't Mia's individual effect be measured, even with perfect record-keeping?

> [!check]- Answer & Why  
> The effect needs her outcome with the syrup *and* without it, for the same time. Doing one rules out doing the other, so one outcome is never produced. The limit is not poor measurement.

> [!question] 2. Discrimination  
> Which of these is a causal claim? Name its two worlds.  
> (i) "Most people who drink ginger tea for a cold recover within 10 days."  
> (ii) "Ginger tea makes colds end sooner."

> [!check]- Answer & Why  
> **(ii).** The worlds are the same people with colds drinking ginger tea vs. not drinking it. "Makes" promises a difference between them. (i) only reports what happens to tea drinkers, and could be true even if the tea does nothing.

> [!question] 3. Average causal effect  
> An all-knowing observer lists days to recover (with, without): Ana (5, 9), Bo (3, 3), Cy (8, 7), Di (4, 13). Find the average causal effect. Does it describe everyone?

> [!check]- Answer & Why  
> Effects (with − without): −4, 0, +1, −9. The sum is −12, so the average is $-12 \div 4 = -3$ days. It does not describe everyone: Bo is unaffected and Cy is slowed. An average causal effect can hide very different individual effects.

> [!question] 4. Novel transfer  
> A farmer uses a new fertilizer. Her harvest goes from 40 sacks last season to 52 this season. A seller says, "Our fertilizer added 12 sacks." Could the true effect be smaller than 12? Could it be larger?

> [!check]- Answer & Why  
> Both are possible. The missing number is *this season's* harvest without the fertilizer. If it would have been 50, the effect is $52 - 50 = 2$ sacks. If it would have been 38 (say the weather turned bad), the effect is $52 - 38 = 14$ sacks. Last season's 40 is not that number.

> [!question] 5. Spiral link: three kinds of claim  
> Start from "Reminder users study more." Write it as a predictive claim and as a causal claim. Which one needs a counterfactual?

> [!check]- Answer & Why  
> **Predictive:** "If a student uses reminders, expect that student to study more than a non-user." **Causal:** "Turning reminders on would make a student study more than that same student would with them off." Only the causal claim needs the counterfactual. A prediction can be useful even if reminders change nothing, for example if keen students are the ones who tend to switch them on.

### Retention Anchors

**Core ideas**

- **Counterfactual:** what would have happened otherwise, to the same person at the same time.
- **Individual effect:** outcome with minus outcome without. It is never directly seen.
- **Average causal effect:** the average of those gaps, or equally, everyone-does minus no-one-does for the same group.

**Links to keep**

- Choose one road → the other road's outcome is never produced.
- One road missing → one person's story cannot reveal the effect.
- An average effect → says nothing certain about any one person.

**Beliefs to drop**

- "I got better after it, so it worked." You still need the other road.
- "Before-and-after shows the effect." *Before* is not *otherwise*.
- "Thousands of success stories settle it." They add walked roads only.
- "Things that go together must cause each other." Association alone does not compare the same people in two worlds.

**Next:** "90% Recovered!" sounds impressive. Compared to what?

## '90% Recovered!' Compared to What?

## '90% Recovered!' Compared to What?

### Advance Organizer

**Where this fits:** You are learning what a causal claim promises. It says that something would have gone differently without the action in question.

- **From "'I Took It and Got Better': The Road Not Taken":** you never see what would have happened to the same person without the treatment.
- **From "Slicing a Two-Way Table: 'Of Those Who…'":** the words after "of those who" tell you which group to divide by.

**The problem this unit solves:** if the untreated road is invisible, what can you use in its place, and when should you trust it?

Two everyday words first. A **treatment** is any action whose effect is in question, such as a pill, a class or a new website button. An **outcome** is the result you measure.

> [!question] Entry Prediction  
> An advert says: **"SootheDrops: 90% of users got over their cold within 10 days!"** The count is real: 180 of 200 users recovered.
>
> Do the drops work: **yes**, **no**, or **can't tell**? Write down the one extra number you would most want.

> [!check]- Answer & Why  
> **Can't tell.** You want the share of similar people who recovered within 10 days **without** the drops. Many colds clear up on their own, so 90% might be no better than doing nothing. It might even be worse.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete. One advert, three possible worlds

Each world has the same 200 users. Only the 200 non-users change.

| World | Users who recovered | Non-users who recovered | Gap (users minus non-users) | What it suggests |
| --- | --- | --- | --- | --- |
| A | 180 of 200 = 90% | 80 of 200 = 40% | +50 points | Drops may help |
| B | 180 of 200 = 90% | 180 of 200 = 90% | 0 points | No sign of help |
| C | 180 of 200 = 90% | 190 of 200 = 95% | −5 points | Drops may hinder |

The advert reads the same in all three worlds, so the advert alone cannot tell them apart.

The non-users are a **comparison group** (also called a **control group**). This is a group that did not get the treatment, or got the usual alternative, and whose outcome you set beside the treated group's outcome.

Notice the words "may help." The table is only as good as the non-users are as a substitute.

#### Step 2: Representational. What the comparison group is for

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 285" role="img" aria-label="A comparison group stands in for the unseen untreated outcome of the users" width="100%" font-family="sans-serif" font-size="14" fill="currentColor">  
<title>Comparison group as a stand-in (svg_diagram)</title>  
<text x="320" y="22" text-anchor="middle" font-weight="bold">The stand-in, World A (svg_diagram)</text>  
<line x1="40" y1="230" x2="600" y2="230" stroke="currentColor" />  
<rect x="60" y="77" width="110" height="153" fill="`#3b82f6`" />  
<text x="115" y="68" text-anchor="middle">90%</text>  
<rect x="265" y="60" width="110" height="170" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="7 5" />  
<text x="320" y="155" text-anchor="middle" font-size="38">?</text>  
<rect x="470" y="162" width="110" height="68" fill="`#d97706`" />  
<text x="525" y="154" text-anchor="middle">40%</text>  
<path d="M505 137 Q465 82 380 100" fill="none" stroke="currentColor" stroke-width="2" marker-end="url(#standin-head)" />  
<text x="462" y="80" text-anchor="middle">stands in for</text>  
<text x="115" y="250" text-anchor="middle">Users, with drops</text>  
<text x="115" y="269" text-anchor="middle">(seen)</text>  
<text x="320" y="250" text-anchor="middle">Same users, no drops</text>  
<text x="320" y="269" text-anchor="middle">(never seen)</text>  
<text x="525" y="250" text-anchor="middle">Other people, no drops</text>  
<text x="525" y="269" text-anchor="middle">(comparison group)</text>  
</svg>

What you want is the blue bar minus the dashed bar. What you can get is the blue bar minus the orange bar. The swap is fair only if the orange bar is about as tall as the dashed bar would have been.

That gives the key question, the **stand-in test**:

> **If the treatment had done nothing at all, would these two groups have ended up about the same anyway?**

#### Step 3: Abstract. The invariant rule

The **visible gap** is what the study shows you. It is made of two pieces:

$$
\text{visible gap} = \text{average effect on the treated} + \text{gap there would have been anyway}
$$

The visible gap tells you the effect only when the second piece is zero, or close enough not to matter. The stand-in test asks about that second piece.

---

### Worked Example: the revision app

**Headline:** "Students who use our revision app pass more often!"

A school offers the app to 200 students, and each one chooses whether to use it.

|  | Passed | Did not pass | Total |
| --- | --- | --- | --- |
| Used the app | 60 | 20 | 80 |
| Did not use it | 60 | 60 | 120 |

**Step 1. Find the treated group's rate.** Of those who used the app, $60 \div 80 = 75\%$ passed. You divide by users because the claim is about what happens to users.

**Step 2. Find the comparison group's rate.** Of those who did not use it, $60 \div 120 = 50\%$ passed. Without this number, 75% has nothing to be high or low against.

**Step 3. Take the gap.** $75 - 50 = 25$ percentage points. Using the app is **associated** with passing: the two go together.

**Step 4. Ask who decided the groups.** The students did. The researchers only watched and recorded. This is **observing**.

**Step 5. Run the stand-in test.** Students who choose a revision app might already study more. That would matter because studying affects passing, with or without any app.

The school checks last term's exam, taken **before the app existed**:

| Group (sorted by later app choice) | Passed last term |
| --- | --- |
| Later users | 56 of 80 = 70% |
| Later non-users | 54 of 120 = 45% |

**Step 6. Give a verdict.** The groups were already 25 points apart. If that head start simply carried over, it accounts for the whole visible gap, leaving an effect of zero. Last term is only a clue to what would have happened this term, so this does not prove the app is useless. It shows that **the 25-point gap cannot be read as the app's effect**.

One limit on this check: groups that *do* match beforehand are reassuring, but they could still differ in something that matters, such as how hard they plan to work this term.

---

### Observing Versus Intervening

- **Observing:** people or circumstances settle who gets the treatment, and you record what happens.
- **Intervening:** someone running a test deliberately sets who gets the treatment.

In the app study, the school could intervene by flipping a coin for each student: heads gets the app, tails does not (yet). The coin knows nothing about study habits, motivation or past marks. With many students, both sides of the coin should collect a similar mix, including things nobody thought to measure.

Intervening is not automatically fair. If a teacher hands the app to the students who "seem keen," someone has intervened, but keenness has still shaped the groups. **What matters is whether the deciding rule is unrelated to how people would have done anyway.**

```mermaid
flowchart TD
    A["A result for a treated group"] --> B{"Is there a comparison group?"}
    B -- "No" --> C["Cannot judge the claim yet"]
    B -- "Yes" --> D{"What settled who got treated?"}
    D -- "Own choice, circumstances or judgment" --> E["Look for reasons the groups would differ anyway"]
    D -- "A rule blind to the people, such as a coin" --> F["Check for bad luck, dropouts and switching"]
    E --> G{"Would they have matched anyway?"}
    F --> G
    G -- "Believably yes" --> H["Gap is a reasonable estimate of the effect"]
    G -- "No or unknown" --> I["Gap cannot yet be read as the effect"]
```

> [!question] Faded Example: your turn  
> A company offers a free morning stretch class. Workers choose whether to join. After six weeks, 40 of 50 joiners report less back stiffness. Among non-joiners, 90 of 150 report less.
>
> **Step 1 (done):** joiners' rate is $40 \div 50 = 80\%$.  
> **Your turn:** (2) non-joiners' rate, (3) the gap, (4) observing or intervening, (5) stand-in test, (6) verdict.

> [!check]- Answer & Why  
> 2. $90 \div 150 = 60\%$.  
> 3. $80 - 60 = 20$ percentage points.  
> 4. **Observing.** Offering the class was an action, but workers decided who actually got it.  
> 5. **Doubtful.** People who sign up for stretching may already exercise more or be more determined to fix their backs. Either could reduce stiffness without the class. Joiners may also report improvement because they expect it.  
> 6. **The 20-point gap cannot yet be read as the effect.** A better test: take everyone who signs up, then draw names to decide who joins now and who waits. Both groups wanted the class, so wanting it no longer separates them.

---

### First-Principles Mechanism & Misconceptions

**Why the method works:** you cannot rewind one person and try the other road. A group can fill in for that missing road *on average*. The substitute fails when whatever sorted people into groups is also tied to how they would have done anyway.

The groups do **not** need to be identical in every way. A difference in favourite colour is harmless if it has nothing to do with the outcome. They need to match in **what would have happened without the treatment**.

#### Misconception 1: "A high success rate shows it works"

> [!question] Predict  
> Treatment X has a 95% success rate. Treatment Y has a 30% success rate. Can you say which one helps more?

> [!check]- Answer & Why  
> **No.** Suppose 96% recover from X's illness untreated, while 5% recover from Y's illness untreated. Then X shows a gap of −1 point and Y a gap of +25 points.

**Refute:** a success rate mixes what the treatment did with what would have happened regardless.  
**Repair:** ask "compared with what?" and then judge that comparison.

#### Misconception 2: "Any untreated group is a fair comparison"

> [!question] Predict  
> SootheDrops users are compared with people in hospital with chest infections who took no drops. Users recover far more often. Fair?

> [!check]- Answer & Why  
> **No.** The hospital patients would probably have recovered less often even if both groups had taken nothing. The "anyway" gap is large.

**Refute:** "untreated" describes only what a group did not get. It says nothing about whether the group resembles yours.  
**Repair:** apply the stand-in test. This is also why "the two go together" does not by itself mean "one causes the other."

#### Misconception 3: "A big enough study fixes an unfair comparison"

Multiply the app study by 100: 6,000 of 8,000 users pass (75%), and 6,000 of 12,000 non-users pass (50%). The gap is still 25 points, with the same doubt about it.

**Refute:** more people chosen the same way repeats the same tilt.  
**Repair:** change **how the groups are formed**. More people do help reduce chance wobbles, which is a different problem.

Reports may also say a gap is "statistically significant" or show "p < 0.05". A later chapter explains these. For now: they are calculations about whether luck could plausibly produce such a result. They **do not check whether your groups would have matched**, and they do not certify that a claim is true.

#### Boundary conditions: even a coin flip can fail

| What goes wrong | Why the comparison weakens |
| --- | --- |
| Very small groups | Luck can put most of the keen students on one side |
| Many quit one group | Those left may no longer match those left in the other |
| People switch sides | Choice starts shaping who actually gets the treatment |
| People know their group and rate their own outcome | Expectations can change what they report or do |
| Result applied to very different people | A fair test on adults may not tell you about children |

Observing is not automatically worthless either. If a public lottery hands out places in a programme, you can simply watch winners and losers, and the comparison may be quite believable.

---

### Contrasting Cases

| Study | What settled the groups? | Stand-in verdict |
| --- | --- | --- |
| **A. Website test** (often called an "A/B test"): a coin flip shows each visitor the old or new button | A blind rule (intervening) | **Believable.** Visitor types should be similar on both sides |
| **B. Tutoring lottery:** 200 applicants, 100 places drawn by lot | A blind rule | **Believable** for applicants, if few drop out or switch |
| **C. Non-example:** people who installed a fitness app versus people who did not | Own choice (observing) | **Doubtful.** Installers may already be keener on exercise |
| **D. Non-example:** cold sufferers before the drops versus the same people a week later | The passage of time | **Fails.** Colds tend to improve with time anyway |

A believable comparison does not settle everything. Suppose in Case A that 60 of 1,000 visitors buy with the new button and 50 of 1,000 with the old. That is 6% versus 5%: a gap of 1 percentage point, or 20% more in relative terms. The groups were formed fairly, but a gap this small with these numbers could easily be luck.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Why is a comparison group needed, and what must be true for it to do its job?

> [!check]- Answer & Why  
> The treated group's untreated outcome can never be seen, so another group fills in for it. It does the job only if, had the treatment done nothing, the two groups would have ended up about the same. Otherwise the visible gap includes a difference that was there anyway.

> [!question] 2. Discrimination  
> A clinic tests a new exercise plan for knee pain. Which comparison is most believable?  
> (a) Patients who turned the plan down.  
> (b) The clinic's patients from five years ago.  
> (c) Willing patients who, by drawing names, were not given the plan yet.

> [!check]- Answer & Why  
> **(c).** All were willing, and a blind draw split them. In (a), people who refuse may differ in pain level or motivation. In (b), patients, care and record-keeping may all have changed.

> [!question] 3. Novel transfer  
> A shop invites users to try a new design. Of 100,000 who opt in, 40,000 buy something that month. Of 400,000 who do not, 100,000 buy. The headline says: **"New design lifts buying by 60%, proven on half a million users!"** Judge it.

> [!check]- Answer & Why  
> The rates are 40% and 25%: a 15-point gap, and 40 is 60% more than 25. The arithmetic is right, but **the causal claim does not hold up on this evidence**. Users chose their group (observing). Eager shoppers may be more likely to try new features and would buy more under either design. The huge size does not remove that difference. A better test shows the design to a coin-flip half of users. If the coin is flipped only among volunteers, the result speaks to people like those volunteers.

> [!question] 4. Spiral link: "of those who…"
>
|  | Recovered | Did not | Total |
| --- | --- | --- | --- |
| Took drops | 90 | 10 | 100 |
| No drops | 270 | 30 | 300 |
>
> A critic says: "Of those who recovered, only 25% took the drops, so the drops are useless." Check the number, then the reasoning.

> [!check]- Answer & Why  
> The number is right: $90 \div (90 + 270) = 25\%$. The reasoning is not. That share is low partly because only a quarter of all 400 people took drops. To compare outcomes, divide **along the treatment groups**: of those who took drops, 90% recovered; of those who did not, 90% recovered. The visible gap is zero. Whether that reflects no effect still depends on the stand-in test.

---

### Retention Anchors

**Primitives**

- **Comparison (control) group:** the substitute for the treated group's unseen untreated outcome.
- **Stand-in test:** would the groups have matched anyway?
- **Observing:** you record who got what. **Intervening:** a test sets who gets what.

**Cause-and-effect links**

- People sorted by something tied to the outcome → the visible gap mixes the effect with an "anyway" difference.
- A rule blind to the people, applied to large groups → the groups tend to match.
- More participants → smaller chance wobbles, but the same built-in tilt.

**Refuted misconceptions**

- "90% recovered, so it works." Compared with what?
- "They were untreated, so it's fair." Would they have matched?
- "They go together, so one causes the other." Not without a believable stand-in.
- "It's huge, so it's right." Size cannot repair how groups were formed.

**Next:** Arrow Sketches, a way to draw what nudges what.

## Arrow Sketches: Drawing What Nudges What

## Arrow Sketches: Drawing What Nudges What

### Advance Organizer

**Goal:** turn a study story into variables and arrows from memory, and say what every *missing* arrow claims.

**Refresher (ch01.it03):** "90% recovered!" means little until a comparison group stands in for what would have happened otherwise.

**When to use this procedure:** whenever a headline, A/B test report (two versions of something, compared) or study summary says one thing *changes*, *raises*, *cuts* or *improves* another.

**Spiral link (ch01.it02):** "I took it and got better" never showed the road not taken. A sketch records which roads you claim would differ.

> [!question] Entry Prediction  
> On days when more umbrellas are out, more rain tends to fall. A shop hands out 500 free umbrellas on a dry morning.
>
> 1. What happens to the chance of rain?
> 2. A classmate draws `Umbrellas — Rain` as a plain line meaning "these go together." What important fact does that line leave out?

> [!check]- Answer & Why
>
> 1. **Nothing changes.** Opening umbrellas does not reach into the sky.
> 2. It leaves out **which one responds when you change the other**. Making it rain would bring out umbrellas. Bringing out umbrellas would not make it rain. "Go together" reads the same in both directions, so a plain line cannot hold this difference.

### Conceptual Why + Worked Example

#### From "goes with" to "would shift"

To **wiggle** something means to imagine reaching in and changing it yourself. This is intervening, as opposed to observing.

A **causal arrow** `X → Y` claims that *if you wiggled X, Y would shift, at least for some units.* (A unit is one person, day, school or other thing being studied.)

<!-- tapestry-visual:start id=ch01.it04.v1 -->
![Turning on rain makes people open umbrellas, but opening umbrellas under a clear sky brings no rain.](Attachments/ch01_it04_v1.jpg)
*An arrow runs from the thing you change to the thing that responds.*
<!-- tapestry-visual:end id=ch01.it04.v1 -->

In the picture, the **hand** stands for your wiggle and the **response** stands for what the arrow promises. The picture breaks in two places: nobody has a real rain dial, so the wiggle is often only imagined, and many real causes shift only some units.

So an arrow does **not** mean "these two are correlated." Correlation (association) is something you *see*. An arrow is a claim about what would happen if you *did* something.

#### A broken study

> **"Flashcard app raises pass rates!"** Researchers watched 200 students. Of 100 app users, 70 passed. Of 100 non-users, 50 passed.

The gap is $70\% - 50\% = 20$ percentage points, and users' pass rate is 40% higher in relative terms. But students chose whether to use the app. The study **observed** and never wiggled. The arrow in the headline is something the writer added.

To judge it, first draw exactly what it would have to mean.

#### The five-step procedure

| Step | Do this | Why it works |
| --- | --- | --- |
| 1. Name | State the unit, then list the variables (things that can differ) | An arrow needs two clear things to connect |
| 2. Wiggle | For each pair, ask both ways: "If I changed X and pinned the other listed variables, would Y shift?" | Pinning separates a direct push from one passed along through another variable |
| 3. Draw | "Yes" gets an arrow. "No" both ways gets a gap | The sketch now holds your story |
| 4. Read gaps | Say each gap aloud as a claim | A gap is easy to overlook |
| 5. Check | Did the study wiggle the headline's cause, or only watch it? | This shows what the design supports and what you merely assumed |

#### Worked example

**Step 1.** The unit is one student. The story to test is "the app gets students to do more practice questions, practice helps them pass, and sleep also helps them pass." The variables are App use, Practice, Sleep and Pass.

**Steps 2 and 3.** Four variables make six pairs.

| Pair | Story's answer | Reason inside the story |
| --- | --- | --- |
| App, Practice | `App → Practice` | The app prompts more questions |
| Practice, Pass | `Practice → Pass` | Rehearsal builds skill |
| Sleep, Pass | `Sleep → Pass` | Rest helps recall |
| App, Pass | Gap | The app helps *only through* practice |
| App, Sleep | Gap | Neither one changes the other |
| Practice, Sleep | Gap | Neither one changes the other |

```mermaid
flowchart LR
  A[App use] --> P[Practice questions]
  P --> E[Exam pass]
  S[Sleep] --> E
```

This sketch is a **causal diagram**, also called a **DAG** (directed acyclic graph). *Directed* means each link has an arrowhead. *Acyclic* means that following arrowheads never brings you back to where you started.

You can follow arrows from App to Practice to Pass, so the story says changing app use can change passing.

**Step 4: a missing arrow is itself an assumption.** A gap does not mean "we didn't look" or "not sure." It says "no direct effect here."

- `App, Pass`: with practice pinned, giving or removing the app would not change passing. This would be wrong if the app's explanations teach something by themselves.
- `App, Sleep`: changing app use would not change sleep, and changing sleep would not change app use. Late-night phone use could make the first half wrong.
- `Practice, Sleep`: neither changes the other. A sensible person could dispute this, since extra practice might cut into sleep.

**Step 5.** Nobody wiggled app use. The 20-point gap is real as a description, but it does not by itself establish the trail of arrows.

> [!question] Quick check  
> The researchers now watch 200,000 students the same way and get 70% versus 50% again. Are the arrows proven?

> [!check]- Answer & Why  
> **No.** You now have far more records of students who *chose*. You still have no record of what happens when app use is changed for them. More of the same kind of watching does not turn "goes with" into "would shift."

### Faded Example

> **A/B test:** a delivery company flipped a coin for each of 2,000 users to decide who saw an estimated arrival time. Of 1,000 who saw it, 300 ordered again. Of 1,000 who did not, 250 ordered again.

The story: seeing the time lowers worry while waiting, less worry leads to reordering, and a higher delivery fee discourages reordering.

The unit is one user. Two arrows are filled in for you.

```mermaid
flowchart LR
  C[Coin flip] --> T[Sees arrival time]
  W[Worry while waiting]
  F[Delivery fee] --> R[Reorders]
```

> [!question] Fill the missing steps
>
> 1. Draw the two remaining arrows.
> 2. Turn these gaps into sentences: `Fee, Sees time` and `Sees time, Reorders`.
> 3. Which of those two gaps does the coin flip support?
> 4. Compare the reorder rates in percentage points and in relative terms.

> [!check]- Answer & Why
>
> 1. `Sees time → Worry` and `Worry → Reorders`. The whole sketch is `Coin → Sees time → Worry → Reorders ← Fee`. The arrows mean "would shift"; they do not show up or down. The story supplies that: seeing the time *lowers* worry.
> 2. **Fee, Sees time:** changing the fee would not change who sees the time, and seeing the time would not change the fee. **Sees time, Reorders:** with worry pinned, showing the time would not change reordering.
> 3. **Only the first, and only its "fee does not change who sees it" half.** The coin alone decides who sees the time, so nothing about the user or order gets a say. The coin does *not* show that the effect travels only through worry. Seeing the time might also help people plan meals.
> 4. $30\% - 25\% = 5$ percentage points. Relative to 25%, that is 20% higher.
>
> **Why this matters:** an experiment can support "showing the time changes reordering" while leaving "because it reduces worry" unproven.

### Boundary Conditions & Failure Modes

#### What an arrow does not say

- **Not how much, and not up or down.** `Sleep → Pass` says only that changing sleep would shift passing.
- **Not that everyone responds.** An individual effect is never directly seen. A comparison of groups speaks to the average causal effect.
- **Not that the arrow is true.** Your sketch records a story. Drawing it neatly adds no evidence.

#### Where the procedure struggles

- **Vague variables.** "Change someone's lifestyle" could mean many things. Name something specific, such as minutes walked per day.
- **Things left off the list.** A sketch speaks only about what is on it. Ask what you omitted.
- **Stories that run in a circle.** A DAG does not allow a trail of arrows back to its start, so this sketch cannot hold such a story as told.

#### By type of study

| Study | What it can support | Where to stay careful |
| --- | --- | --- |
| **Coin-flip experiment** (randomized trial) | Nothing about the units pushes them into their assigned group | Being *offered* an app differs from *using* it; results concern the people and version tested |
| **Natural experiment** (a lottery or outside rule does the deciding, without researchers arranging it for the study) | Similar support, *if* the deciding really was outside people's influence | That "if" must be argued, for example by checking whether people could get around the rule |
| **Regression headline** ("each extra hour of sleep goes with 4 more points") | A described pattern: how one number tends to differ as another differs | The calculation does not choose your arrows; watching alone did not wiggle sleep |

### Exit Check (Unassisted Problem & Transfer)

Cover the examples above and work from memory.

> [!question] Unassisted problem  
> **Headline:** "Each extra daily cup of coffee goes with 2 more tasks finished, survey of 5,000 office workers finds."
>
> The writer's story is that coffee raises alertness, alertness raises the number of tasks finished, and office noise lowers it.
>
> Name the unit and variables, draw the arrows, state every gap as a claim, pick one gap you would dispute, and say whether the headline's cause was wiggled.

> [!check]- Answer & Why  
> **Unit:** one office worker. **Variables:** cups of coffee, alertness, office noise, tasks finished.
>
> **Sketch:** `Coffee → Alertness → Tasks ← Noise`
>
> **Three gaps** (four variables make six pairs, and three have arrows):
>
> - `Coffee, Tasks`: with alertness pinned, changing coffee would not change tasks finished.
> - `Coffee, Noise`: neither changes the other.
> - `Alertness, Noise`: neither changes the other.
>
> **A fair dispute:** noise might change alertness, which would call for `Noise → Alertness`. Another defensible choice is a direct `Coffee → Tasks`, if a coffee break itself helps people reorganize their work.
>
> **Wiggled?** No. This was a survey, so people chose their own coffee. Surveying 5,000 people does not change that, and "2 more tasks" is a described pattern, not a promise about your next cup.

> [!question] Transfer: a new setting  
> A city lottery picks which streets get brighter lamps first. A report says: "Brighter lamps bring more people outdoors, and more people outdoors means fewer thefts."
>
> 1. Sketch the story, including the lottery.
> 2. A resident says, "Thieves avoid light even on an empty street." Which claim in your sketch does this challenge?
> 3. Lit streets had fewer thefts. Does the lottery prove the route through people outdoors?

> [!check]- Answer & Why
>
> 1. `Lottery → Brightness → People outdoors → Thefts`
> 2. It challenges the **missing** `Brightness → Thefts` arrow. That gap claims that with the number of people outdoors pinned, brighter lamps would not change thefts.
> 3. **No.** The lottery supports the claim that nothing else about a street decided whether it got lamps first. That helps in judging whether lamps changed thefts. It does not show *how* they did so; the direct route could be doing some or all of the work.

### Retention Anchors

**Decision triggers**

- You read *raises, cuts, boosts* or *leads to*: list variables and draw.
- You see two things that "go together": ask what would happen if you changed each one.
- You see a gap: finish the sentence "Changing ___ would not change ___ with the others pinned."

**Invariants**

- An arrow means "changing the tail would shift the head, for at least some units."
- A missing arrow is a claim you must be willing to defend.
- The arrows come from your story and the study's design, not from the size of a number.

**Error traps**

- Reading an arrow as "correlated with."
- Reading a gap as "unknown."
- Treating a bigger watched sample as if it were an experiment.
- Letting a coin flip or lottery vouch for arrows further down the chain.

**Recall drill:** without looking, say the five steps (*name, wiggle, draw, read gaps, check*), then redraw the flashcard sketch and state its three gaps.

**Next Steps:** ch01.it05, *Breakfast and Grades*, takes one observed link and asks what different arrow stories could produce it.

## Breakfast and Grades: Rival Stories Behind One Link

## Breakfast and Grades: Rival Stories Behind One Link

### Advance Organizer

**Where you are.** Chapter 1, *What a Causal Claim Promises*. You can already draw an arrow sketch, where **X → Y** means that wiggling X (deliberately changing it) would shift Y, and a missing arrow claims that it would not.

**The problem.** A study shows that two things go together, which we call an **association**. A headline then picks one arrow and announces it. Your job is to lay out the other stories that could produce the same numbers, and to say what evidence would tell them apart.

**The case.** A school handed out a wellness form and analysed the 200 forms that came back. All numbers in this unit are invented for teaching.

|  | B average or better | Below B | Total | Share with B or better |
| --- | --- | --- | --- | --- |
| Eats breakfast | 80 | 40 | 120 | about 67% |
| Skips breakfast | 40 | 40 | 80 | 50% |

The headline reads **"Breakfast Boosts Grades!"**

> [!question] Entry Prediction  
> Does this table show that getting a skipper to eat breakfast would raise that student's chance of a B? Commit to yes or no, then write down one other explanation for the 17-point gap.

> [!check]- Answer & Why  
> **No, not by itself.** The table describes who has which grades. It does not show what happens when someone's breakfast is *changed*. Breakfast may well help, but the same gap could arise in other ways. The rest of this unit builds the full list.

### Concrete-to-Abstract Model

#### Three claims hiding in one table

Recall *"Reminder Users Study More!"* and its three kinds of claim.

- **Descriptive:** among returned forms, 67% of breakfast eaters and 50% of skippers had a B or better. The table shows this.
- **Predictive:** knowing a student eats breakfast helps you guess their grade. This is reasonable for students whose data is collected the same way.
- **Causal:** changing breakfast would change grades. This is the part still in question.

In *"90% Recovered!"* you asked "compared to what?" Here there is a comparison group, the skippers. The next question is: **why do these two groups differ?**

#### Story 1, 2 and 3: which way do the arrows point?

**Story 1, breakfast helps grades.** A fed student concentrates better in morning classes and learns more.

**Story 2, grades affect breakfast.** A student who is doing badly feels worried, has no appetite in the morning, and skips. This is **reverse causation**: the arrow runs from the supposed result back to the supposed cause.

**Story 3, something else affects both.** Some homes have a settled routine: an adult is up early, food is ready, and there is a fixed time for homework. That routine leads to more breakfasts *and* better grades. This is a **common cause**, often labelled Z.

```mermaid
flowchart TB
    subgraph S1["Story 1: X to Y"]
        direction LR
        B1["Eats breakfast (X)"] --> G1["Better grades (Y)"]
    end
    subgraph S2["Story 2: reverse causation"]
        direction LR
        G2["Better grades (Y)"] --> B2["Eats breakfast (X)"]
    end
    subgraph S3["Story 3: common cause"]
        direction LR
        Z["Settled home routine (Z)"] --> B3["Eats breakfast (X)"]
        Z --> G3["Better grades (Y)"]
    end
```

Look at Story 3: there is **no arrow from breakfast to grades**. If that sketch is the whole truth, serving breakfast to every skipper would leave grades unchanged, even though eaters really do have better grades.

#### Story 4: coincidence

A **coincidence** is a gap that turns up by luck of who happened to land in each group. No arrow is needed.

With 10 students, two strong ones landing among the breakfast eaters could create a large gap. With 200, a gap of a given size is harder to get by luck alone. Luck also gets more chances when researchers check many things: compare grades against 40 different habits, and some habit may stand out for no lasting reason.

#### Story 5: filtered data

**Filtered data** means that something decided who got into your table, and that filter can shape the pattern you see.

Here is one possible world behind our 200 forms. The school handed out **400**. Across all 400 students, breakfast and grades have no link at all. But students who could proudly report both breakfast *and* good grades returned the form more often.

| Group | All students | Share who returned | Forms in the table |
| --- | --- | --- | --- |
| Eats, B or better | 100 | 80% | 80 |
| Eats, below B | 100 | 40% | 40 |
| Skips, B or better | 100 | 40% | 40 |
| Skips, below B | 100 | 40% | 40 |

Before filtering, 50% of eaters and 50% of skippers had a B or better. After filtering, the figures are 67% and 50%. **The filter manufactured the whole gap.**

```mermaid
flowchart TB
    X["Eats breakfast"] --> R["Form returned and counted"]
    Y["Better grades"] --> R
```

Breakfast and grades both affect who is counted, yet neither affects the other. We only look at the students who made it into the box at the bottom. This does not show that filtering *did* happen, only that the table cannot rule it out.

#### The invariant

> **One association, five stories to check:** X → Y, Y → X, common cause, coincidence, filtered data.

More than one can be at work together. Breakfast might truly help a little, while home routine and uneven form returns widen the gap.

#### Evidence that separates the stories

One powerful move is to **intervene** instead of only observing. Flip a coin for each student: heads means the school serves them breakfast, tails means their usual morning. Nobody is made to skip. The coin, and not the student's grades or home, decides who is offered breakfast.

| Story | What you would check | What would support the story |
| --- | --- | --- |
| X → Y | Coin-flip breakfast offer | The offered group ends up with better grades |
| Y → X | Offer extra tutoring to a coin-flip half, then track breakfast | Tutored students start eating breakfast more often |
| Common cause | Compare home routines of eaters and skippers | The routines differ, and routine also shifts grades |
| Coincidence | Repeat with fresh students | The gap shrinks away or changes direction |
| Filtered data | Follow up everyone who did not return the form | The gap changes when they are included |

Notice the third row is the **stand-in test**: would these groups have matched anyway? If their home lives differ, skippers are a poor stand-in for what eaters would have been without breakfast.

#### Where a coin-flip study stops

- Small groups can still differ by luck.
- If students drop out unevenly, the data becomes filtered again.
- It measures the effect of *offering* breakfast. Some offered students will not eat it.
- It speaks about students and breakfasts like those studied.
- A gain in the offered group supports X → Y. It does not show that the other stories added nothing to the original survey gap.

### Worked → Faded Practice + Misconception Repair

#### Worked example: "Reminder Users Study More!"

An app reports that users with reminders on study 6 hours a week on average, against 4 hours for users with reminders off.

**Step 1. Name X and Y.** X is having reminders on. Y is weekly study hours. *Why:* you cannot reverse an arrow until you know its two ends.

**Step 2. Read the claim.** "Reminders make you study 2 more hours" is causal. *Why:* it promises what would happen if reminders were switched on.

**Step 3. Walk all five stories.** *Why:* a list stops you from settling on the first story that sounds right.

| Story | In this case |
| --- | --- |
| X → Y | A ping prompts a study session |
| Y → X | People who already study a lot switch reminders on to organise it |
| Common cause | An approaching exam makes people both switch reminders on and study more |
| Coincidence | A few very heavy studiers happened to be in the reminder group |
| Filtered data | Only active users are counted. People who had reminders on but rarely studied got annoyed and deleted the app |

**Step 4. Name separating evidence.** Turn reminders on for a coin-flip half of *all* new users, and count everyone assigned, including those who quit (record a quitter's study hours by follow-up). *Why:* the coin stops study habits and exam dates from choosing the group, and keeping quitters limits filtering.

**Step 5. State the verdict.** "The link is reported. The claim that reminders cause the extra 2 hours is not yet established." *Why:* "not established" is different from "false".

#### Faded practice: "Buy Books, Raise Readers"

A survey at a weekend book fair finds that 45 of 60 children from homes with many books read at grade level, compared with 20 of 40 children from homes with few books.

> [!question] Faded step 1: the numbers  
> Find the two shares and the percentage-point gap. What does the headline promise?

> [!check]- Answer & Why  
> $45 \div 60 = 75\%$ and $20 \div 40 = 50\%$, a gap of **25 percentage points**. The headline promises that *adding books* would improve reading. The survey only compared homes that already differed.

> [!question] Faded step 2: the rival stories  
> Story 1 is "books improve reading." Story 4 is "luck of which children were surveyed." Supply reverse causation, a common cause and a filter, then name one piece of evidence.

> [!check]- Answer & Why
>
> - **Reverse causation:** a child who reads well asks for more books, so the home fills up.
> - **Common cause:** parents who enjoy reading both buy books and read aloud with their children.
> - **Filtered data:** only families who attend a book fair were asked. They may not resemble families who stay away.
> - **Evidence:** give free books to a coin-flip half of families, including families recruited away from the fair, and compare reading later. The coin keeps parents' habits and children's skill from deciding who gets the books.

#### Repair 1: "I found a story that fits, so I'm done"

A story that fits shows that it is *possible*. It does not show that the others are impossible. "Fed students concentrate better" fits the breakfast table, and so does the uneven-return world, where breakfast does nothing. **Drop a story only when you have evidence against it.**

#### Repair 2: "Correlation tells us nothing about causes"

Correlation does not by itself tell you that X causes Y. It is still a clue. If a link is neither a coincidence nor made by filtering, something causal is behind it: X → Y, Y → X or a common cause. That narrows the search and tells you what to test.

#### Repair 3: "Survey more students and the problem goes away"

Keep the same uneven return habits and collect ten times as many forms: 800 of 1,200 eaters and 400 of 800 skippers have a B or better. That is still 67% against 50%. **A larger sample reduces the room for luck. It does not turn arrows around, remove a common cause or undo a filter.**

### Exit Check (Production & Transfer)

> [!question] Explain it  
> A friend says, "The survey had 2,000 forms and the link is strong, so breakfast must raise grades." Reply in two or three sentences without saying breakfast is useless.

> [!check]- Answer & Why  
> A good reply: "Breakfast might help, but a big survey can show the same gap if struggling students skip breakfast, if home routine affects both, or if certain students returned the form more often. More forms mainly reduce luck. A coin-flip breakfast offer, with everyone followed up, would test whether changing breakfast changes grades."
>
> **Why it works:** it keeps the causal claim open, names specific rivals and offers a test.

> [!question] Transfer it  
> A company report says, "Daily stand-up meetings make teams ship more." It is based on the 12 teams that answered a voluntary survey. Teams with stand-ups shipped more features. Sketch the rival stories and name evidence that would separate them.

> [!check]- Answer & Why
>
| Story | Version here | Useful evidence |
| --- | --- | --- |
| X → Y | Stand-ups clear blockers, so more ships | Assign stand-ups to teams by coin flip |
| Y → X | Teams that are shipping well have time and news for a daily meeting, while swamped teams cancel it | Ask why teams started or stopped, and see whether a change in workload changes meeting habits |
| Common cause | An experienced manager introduces stand-ups and also plans work well | Compare managers' experience across the two groups |
| Coincidence | With 12 teams, one unusually productive team can swing the result | Repeat with other teams or another period |
| Filtered data | Proud teams with both stand-ups and good output were keener to answer | Collect records for every team, not just volunteers |
>
> **Verdict:** the causal claim is not established. With only 12 teams, even a coin-flip study could be uneven by luck, so it would need repeating or more teams.

### Retention Anchors

**Core primitives**

- **Reverse causation:** Y → X.
- **Common cause:** Z → X and Z → Y.
- **Coincidence:** a link produced by luck.
- **Filtered data:** a link shaped by who got counted.

**Routine for any headline**

1. Name X and Y.
2. Sketch X → Y, Y → X and a common cause.
3. Ask about luck and filtering.
4. Name what evidence would separate the stories.
5. Say what is shown and what is still open.

**Boundary conditions**

- A fitting story is a candidate, not a verdict.
- An association is a clue, not a direction.
- Bigger samples tame luck, not arrows or filters.
- Coin-flip studies are strong tests of what you change, but luck, dropouts and narrow settings still matter.

## Stress and Sleep: Loops That Unroll Over Time

## Stress and Sleep: Loops That Unroll Over Time

### Advance Organizer

In **Breakfast and Grades**, one link between two things could be told as several rival stories: A causes B, B causes A (reverse causation), a common cause drives both, or coincidence or filtered data produced the pattern.

This unit handles a harder case: **what if A causes B and B also causes A?** Stress can disturb sleep, and poor sleep can raise stress. Asking "which one is the cause?" then has no single answer.

The fix is to add **time** to your arrow sketch. This also exposes a tempting shortcut, "it happened first, so it caused it."

All names, diaries, and counts below are invented for teaching.

> [!question] Entry Prediction  
> Mia sleeps only 5 hours on Sunday night. On Monday she rates her stress 8 out of 10. Her friend says, "The bad sleep came first, so it caused the stress."
>
> Is the friend (A) right, (B) wrong, because stress must have caused the bad sleep, or (C) unable to tell from this timing alone? Commit to one and give your reason.

> [!check]- Answer & Why  
> **(C).** Sunday's sleep cannot have been caused by Monday's stress, because causes do not work backward in time. But two other stories remain open. Mia may already have been stressed on Saturday, or something else, such as a deadline, may be affecting both her sleep and her stress.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete diary

| When | What Mia recorded |
| --- | --- |
| Sunday night | slept 5 hours |
| Monday daytime | stress 8 out of 10 |
| Monday night | slept 5 hours |
| Tuesday daytime | stress 9 out of 10 |
| Tuesday night | slept 4 hours |

Mia says, "I'm stressed, so I sleep badly, so I get more stressed." This is a **feedback loop**: two or more things nudge each other, so a change in one can travel around and come back to affect it again.

#### Step 2: The loop sketch

Recall that a causal arrow means "wiggling this would shift that."

```mermaid
flowchart LR
    A["Stress"] -->|"more stress can cut sleep"| B["Sleep"]
    B -->|"less sleep can raise stress"| A
```

This sketch is a fair summary, but it has a problem. A causal diagram (DAG) does not allow you to follow arrows and arrive back where you started. Here you can: Stress, Sleep, Stress.

#### Step 3: Unroll it

Monday's stress and Tuesday's stress are different measurements at different times. Give each one its own box.

```mermaid
flowchart LR
    Z0["Sleep<br/>Sunday night"] --> S1["Stress<br/>Monday"]
    S1 --> Z1["Sleep<br/>Monday night"]
    Z1 --> S2["Stress<br/>Tuesday"]
    S2 --> Z2["Sleep<br/>Tuesday night"]
    S1 --> S2
```

This is a **time-unrolled diagram**: each variable gets a separate box for each time, and every arrow points from earlier to later. The loop is still there as a repeating zigzag, but no path leads back to its starting box.

The arrow from Monday's stress to Tuesday's stress says that stress can also carry over directly from one day to the next.

These arrows are **claims about how Mia works**. Writing the diary down does not prove them.

#### Step 4: The general rule

1. Stamp each variable with a time.
2. Draw arrows only forward in time.
3. Before believing "earlier A caused later B," check for **an even earlier B** and for **a common cause**.

The third check matters because **coming first is needed but not enough**. A cause has to come before its effect, but coming before something does not make it a cause.

### First-Principles Mechanism & Misconceptions

#### Why order matters, and why it falls short

A cause works by changing what happens next. Changing something today cannot alter what already happened yesterday. So timing can **rule out** an arrow that would point backward.

Timing cannot **rule in** an arrow. Countless things happen before Tuesday's stress: Mia's breakfast, a neighbor's dog barking, a bus arriving. Most have no effect on it.

#### Predict, refute, repair

> [!question] Predict  
> A barometer (a dial that shows air pressure) drops, and a few hours later a storm arrives. This happens again and again. If you hold the needle up with your finger, will you stop the storm? What does this say about "whatever happens first must be the cause"?

> [!check]- Answer & Why  
> **No.** The needle moves first, yet moving it yourself does nothing to the weather.
>
> **Refute:** "First" does not mean "cause."
>
> **Repair:** An incoming weather system changes the air pressure early and brings rain later. It is a common cause with a fast effect and a slow effect. The fast one will always appear first.

The same thing can happen to Mia. Suppose a project is announced on Monday morning and is due Friday. She works late on Tuesday night, and her stress peaks on Thursday as the due date gets close.

```mermaid
flowchart LR
    D["Project announced<br/>Monday"] --> Z["Short sleep<br/>Tuesday night"]
    D --> S["High stress<br/>Thursday"]
```

Short sleep came first. In this story, though, forcing Mia to sleep longer on Tuesday would not change Thursday's stress. The missing arrow is the story's **assumption**, which still needs evidence.

#### Worked example: judging a headline

> **Headline:** "Short sleep on Monday leads to stress on Thursday. Sleep more to stress less!"

A diary study followed 200 students:

| Monday night sleep | High stress Thursday | Not high | Total |
| --- | --- | --- | --- |
| Under 6 hours | 48 | 32 | 80 |
| 6 hours or more | 30 | 90 | 120 |

**Step 1: Read the link.** High stress appeared in $48/80 = 60\%$ of short sleepers and $30/120 = 25\%$ of the others. The gap is 35 percentage points. *Why:* first confirm what pattern needs explaining.

**Step 2: Use the timing.** Thursday's stress cannot have caused Monday's sleep. *Why:* this removes one backward arrow.

**Step 3: Look for earlier stress.** Monday daytime stress could have cut Monday's sleep and also carried on to Thursday. *Why:* ruling out *Thursday* stress as the cause does not rule out *stress*.

**Step 4: Look for another common cause.** A project due Friday could shorten sleep and raise stress. Suppose 60 of the 80 short sleepers had one (75%), compared with 30 of the 120 others (25%). *Why:* apply the stand-in test. These groups would probably not have matched on stress anyway.

**Step 5: Give a verdict.** Short sleep **predicts** later stress in this study. The study does **not establish** that sleeping more would reduce it. It also does not show that sleep has no effect.

#### Where the boundaries are

- **Recording order can differ from event order.** Stress may begin long before anyone writes it down.
- **Expecting something is a present cause.** Friday's exam cannot reach back to Monday. *Knowing on Monday* about the exam can affect Monday's sleep.
- **Coarse timing hides the zigzag.** One weekly score for each variable cannot show which changed first within the week.
- **More people do not repair the design.** With 20,000 students instead of 200, you would measure the gap more steadily, but a common cause could still produce it.
- **Intervening helps.** You could let a coin flip decide who gets a sleep-support plan, then measure later stress. A real difference would be evidence about **plan to later stress**, probably working through sleep. It would not show that stress never affects sleep.

#### Faded example: coffee and sleep

An office log covers 200 workers:

| Monday coffee | Slept under 6 hours Monday night | Total |
| --- | --- | --- |
| 3 or more cups | 30 | 50 |
| Fewer than 3 cups | 30 | 150 |

The first step is done: short sleep occurred in $30/50 = 60\%$ of the heavier drinkers and $30/150 = 20\%$ of the others, a gap of 40 percentage points.

> [!question] Finish the analysis
>
> 1. Which backward arrow does timing rule out?
> 2. What earlier event could drive both Monday's coffee and Monday night's sleep?
> 3. What may you conclude?
> 4. Sketch the possible loop over time.

> [!check]- Answer & Why
>
> 1. Monday night's sleep cannot cause Monday daytime coffee, because it happens later.
> 2. A bad Sunday night is one candidate: it could lead to more coffee on Monday and also reflect a sleep problem that continues on Monday night. A deadline is another.
> 3. Coffee and later short sleep are associated. Coffee may well affect sleep, but this table alone does not show how much of the gap it causes.
> 4. Sunday sleep → Monday coffee → Monday sleep → Tuesday coffee. Each arrow is a claim to test.

### Contrasting Cases

| Case | What happens over time | Feedback loop? | Lesson |
| --- | --- | --- | --- |
| Piano practice and confidence | practice → confidence → more practice | Yes, if each really nudges the other | A loop can build on itself |
| Heater and room temperature | heater on → warmer room → heater off → cooler room → heater on | Yes | A loop can also push back against change |
| **Non-example:** barometer and storm | needle drops, then rain arrives | No | Order without a causal arrow between them |

The first two cases differ in direction: one builds, the other corrects. Both send an effect back to influence its source later. The barometer case has an order but no return path.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> How can stress and sleep affect each other while the time-unrolled diagram still has no loop?

> [!check]- Answer & Why  
> Each time gets its own box. Monday's stress affects Monday night's sleep, which affects **Tuesday's** stress. The influence returns to the same kind of variable, but at a later time, so it never returns to the same box.

> [!question] 2. Discrimination  
> Classify each proposed story as a feedback loop, a common cause, or a one-way arrow.
>
> - (a) Loneliness leads to late scrolling, which leads to more loneliness the next day.
> - (b) A heat wave is forecast. Shops stock extra fans, and days later people feel hot.
> - (c) A power cut switches off a fridge. The fridge does nothing to the power supply.

> [!check]- Answer & Why
>
> - **(a) Feedback loop:** the effect of loneliness comes back to influence later loneliness.
> - **(b) Common cause:** the approaching hot weather produces the forecast that prompts stocking, and later makes people hot. Stocking fans came first but did not cause the heat.
> - **(c) One-way arrow:** nothing returns from the fridge to the power supply.

> [!question] 3. Novel transfer  
> A software company sees support tickets rise, and two weeks later cancellations rise. A manager says, "Tickets came first, so filing tickets makes people cancel. Hide the ticket button." Judge the claim.

> [!check]- Answer & Why  
> Timing shows that the later cancellations did not cause the earlier tickets. It does not show that filing tickets caused cancellations. A buggy release could produce tickets quickly and cancellations later. Hiding the button would leave the bug in place and might frustrate users more. Check release history and look for earlier signs that customers already intended to leave.

> [!question] 4. Spiral link: arrow sketches  
> Mia's unrolled diagram has no arrow from Sunday night's sleep to Monday night's sleep. What does that omission assume? Is it safe?

> [!check]- Answer & Why  
> It assumes Sunday's sleep has no **direct** effect on Monday's sleep, so any effect must travel through Monday's stress or other drawn arrows. That may be false: a very short night could make someone sleepier the following night whatever their stress level. A missing arrow is a claim, so justify it or draw the arrow.

### Retention Anchors

**Primitives**

- **Feedback loop:** an influence travels around and comes back to affect its source later.
- **Time-unrolled diagram:** one box per variable per time, with arrows pointing forward.
- **Coming first is needed but not enough:** timing can rule out an arrow but cannot prove one.

**Causal moves**

- Stress now → sleep tonight → stress tomorrow is a proposed zigzag.
- A common cause can produce one effect early and another late.
- For "A came first," ask: **Was B already under way? What could drive both? What happens if we intervene on A?**

**Refuted**

- "Whatever happens first must be the cause." The barometer moves before the storm, but holding its needle does not stop the rain.

## Chapter 1 Synthesis: What a Causal Claim Promises

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    L["Observed link: X goes with Y"]
    D["Descriptive claim: what is"]
    P["Predictive claim: what to expect"]
    C["Causal claim: what changes if we act"]
    CF["Counterfactual: same unit, same time, other road"]
    IE["Individual effect is never directly seen"]
    ACE["Average causal effect"]
    CG["Comparison group: would they have matched?"]
    R["Rival stories: X to Y, Y to X, common cause, luck, filtering"]
    AS["Arrow sketch, including missing arrows"]
    T["Time-unrolled diagram for loops"]
    I["Intervention: a blind rule sets X"]

    L -->|"can be reported as"| D
    L -->|"can guide"| P
    L -->|"is not enough alone for"| C
    C -->|"promises a difference defined by"| CF
    CF -->|"one road is never produced, so"| IE
    IE -->|"so we often aim for"| ACE
    ACE -->|"is estimated using"| CG
    L -->|"can be produced by"| R
    R -->|"are drawn as"| AS
    AS -->|"with feedback, becomes"| T
    R -->|"can spoil"| CG
    AS -->|"shows which variable to set in"| I
    I -->|"with large groups, tends to balance"| CG
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode | Quick test |
| --- | --- | --- | --- | --- |
| **A:** Predictive claim **B:** Causal claim | You want to anticipate a case you have not checked | You want to know what acting would change | Acting on a good predictor that moves nothing | "Am I watching X, or setting it?" |
| **A:** Before-and-after **B:** Counterfactual contrast | You are describing how something changed over time | You are claiming an action made a difference | Treating *before* as *otherwise* | "What would have happened anyway?" |
| **A:** Individual effect **B:** Average causal effect | You mean one unit's two outcomes | You mean the mean of those gaps across a group | Promising one person the group's average | "One unit, or a whole group?" |
| **A:** More participants **B:** Fair assignment | You need smaller chance wobbles | You need groups that would have matched | Trusting a huge but tilted comparison | "Is the problem noise or how groups formed?" |
| **A:** Reverse causation **B:** Common cause | Y pushes X | Z pushes both X and Y | Flipping the arrow and missing the third variable | "What would have to exist before both?" |
| **A:** Coincidence **B:** Filtered data | Luck produced the link | Who got counted shaped the link | Collecting more of the same filtered cases | "Does it show up in fresh cases? Who is missing?" |
| **A:** Missing arrow **B:** Unknown link | You claim changing the tail would not shift the head, others pinned | You have not yet committed either way | Leaving out an arrow without defending it | "Can I finish and defend the gap sentence?" |
| **A:** Feedback loop **B:** One-way reverse causation | Influence goes around and returns over time | Only Y pushes X | Drawing two arrows with no time labels | "Which variable, at which time?" |
| **A:** Coming first **B:** Causing | You are ruling out an arrow from later to earlier | You have support that intervening would shift the outcome | Crowning whatever moved first | "Would holding or setting the first thing change the second?" |

### Interleaved Practice Set

> [!question] Problem 1: The flashcard report  
> A school's learning app shows three sentences on one slide:
>
> 1. "Students who used flashcard mode scored 8 points higher."
> 2. "The next student we see using flashcards will probably score above average."
> 3. "Making flashcard mode compulsory will raise scores."
>
> Label each claim. Then give two rival stories for the 8-point gap, and write the gap sentence that would be true if flashcards did nothing.

> [!check]- Answer & Why  
> **Labels:** (1) descriptive, (2) predictive, (3) causal.
>
> **Rival stories** (any two):
>
> - **Common cause:** motivation → flashcard use, and motivation → score.
> - **Reverse causation:** an early good score → the student keeps using flashcards.
> - **Filtered data:** only students who finished the course were counted.
>
> **Gap sentence:** "Changing flashcard use would not change score with the other variables, such as motivation, pinned."
>
> **Why it matters:** sentence 2 can be useful even if flashcards do nothing. Sentence 3 cannot. The advice to make the mode compulsory rests entirely on sentence 3, which sentence 1 does not establish.

> [!question] Problem 2: Seeing both roads  
> Imagine you could see both outcomes for four students. In real life you cannot.
>
| Student | Score with tutor | Score without tutor | What they chose |
| --- | --- | --- | --- |
| Ana | 65 | 55 | Tutor |
| Ben | 60 | 54 | Tutor |
| Cy | 88 | 86 | No tutor |
| Dee | 80 | 80 | No tutor |
>
> (a) Find each individual effect and the average causal effect. (b) Find the gap an observer would see. (c) Explain why they differ.

> [!check]- Answer & Why  
> **(a)** Individual effects: Ana +10, Ben +6, Cy +2, Dee 0. Average causal effect: (10 + 6 + 2 + 0) / 4 = **+4.5**.
>
> **(b)** Tutored average: (65 + 60) / 2 = 62.5. Untutored average: (86 + 80) / 2 = 83. Observed gap: **−20.5**.
>
> **(c)** The groups would not have matched anyway. Without a tutor, Ana and Ben average 54.5, while Cy and Dee average 83. The observed gap mixes two things:
>
> - the tutor's average effect on those who chose it: +8
> - the "anyway" difference: −28.5
> - total: 8 − 28.5 = −20.5
>
> Here tutoring lowers nobody's score, yet tutored students look far worse. A coin flip would break the tie between prior struggle and getting a tutor, but with only four students the groups could still be badly unbalanced by chance.

> [!question] Problem 3: Ads and December  
> A chain of 60 shops sets each month's ad budget from the previous month's sales. Sales had been climbing since September. Ad spend jumped in November, and sales jumped in December. A manager says, "The ads came first, so they caused the jump."
>
> Unroll the story over time, name a rival, and design a test. Say what the test would not show.

> [!check]- Answer & Why  
> **Unrolled:** Sales (Oct) → Ad budget (Nov) → Sales (Dec)?
>
> The first arrow follows from the budget rule. The second is the manager's proposal.
>
> **Rival:** the holiday season → November ad spend (partly through rising sales), and holiday season → December sales. Sales were already climbing before the extra ads, so coming first does not settle it.
>
> **Test:** a coin flip decides which shops get extra November ads, regardless of their October sales. Compare December sales between the two groups, counting every shop that was flipped.
>
> **What it would not show:**
>
> - that higher sales raise profit (the coin did not set sales)
> - that every shop gains
> - that the result holds in a month like May
> - with only 60 shops, chance imbalance is still possible

> [!question] Problem 4: The desk plant finding  
> HR compares 40 office habits with promotion, using only staff who have stayed at least three years. One link stands out: people with desk plants are promoted more often. HR proposes giving everyone a plant, and offers to survey ten times as many current staff to be sure.
>
> Which explanations are still open, and what would the bigger survey fix?

> [!check]- Answer & Why  
> **Open explanations:**
>
> - **Coincidence:** with 40 habits checked, one may stand out by luck.
> - **Reverse causation:** promotion → own desk or office → plant.
> - **Common cause:** tenure → plant, and tenure → promotion.
> - **Filtered data:** people who left are missing.
> - **Plant → promotion:** still a candidate, but not shown.
>
> **What the bigger survey fixes:** it makes chance wobbles smaller. It does not set the arrow's direction, remove a common cause or bring back people who left.
>
> **Better next steps:** check the plant link on a fresh batch of staff to test luck. To test the action itself, assign plants by lottery and follow everyone assigned, including leavers.

### Novel Transfer Challenge

> [!question] The syrup and the hives  
> A beekeeping cooperative reviews one winter. Keepers chose which hives to feed with sugar syrup, mostly picking hives that felt light in October. They fed some again in February if the hive still seemed weak.
>
| Group | Hives on the March books | Survived | Survival rate |
| --- | --- | --- | --- |
| Fed | 120 | 84 | 70% |
| Not fed | 80 | 64 | 80% |
>
> Hives written off in December were deleted from the books. The chair says, "Syrup kills bees. Stop feeding."
>
> 1. What kind of claim is the chair making, and what does it promise for a single hive?
> 2. Draw the story over time.
> 3. Give the problems with the evidence.
> 4. Design a better test and state its limits.

> [!check]- Answer & Why  
> **1. Claim.** It is causal. For one hive it promises that survival without syrup would be better than survival with syrup, for the same hive in the same winter. Only one of those roads is ever produced. The table could at most speak to an average, so it could not settle any one hive.
>
> **2. Time-unrolled sketch.**
>
> - Strength (Oct) → Feeding (Oct)
> - Strength (Oct) → Strength (Feb)
> - Feeding (Oct) → Strength (Feb), *the effect in question*
> - Strength (Feb) → Feeding (Feb)
> - Strength (Feb) → Survival (Mar)
> - Feeding (Feb) → Survival (Mar), *the effect in question*
>
> **3. Problems.**
>
> - **Unfair stand-in:** light hives were more likely to be fed and may have been less likely to survive anyway.
> - **Loop:** weakness leads to feeding, which may affect later strength, which affects the next feeding decision.
> - **Filtered data:** December write-offs are missing. Without knowing which group they came from, you cannot tell which way this shifts the gap.
> - **Luck:** some of a 10-point gap could be chance.
>
> The table does not show that syrup harms. It also does not show that syrup helps. Syrup could be helping weak hives while the fed group still looks worse.
>
> **4. Test.** Among hives judged light in October, a coin flip decides which are fed, following a fixed schedule that keepers do not adjust. Count every flipped hive, including those lost in December.
>
> **Limits:**
>
> - It speaks to this feeding schedule, in light hives, in conditions like this winter.
> - It says nothing direct about heavy hives.
> - It does not show that extra survival leads to more honey.
> - It gives an average effect, not a verdict on any one hive.


# Confounding: The Third Thing Behind the Pattern

## Ice Cream, Drownings, and the Summer Sun

## Ice Cream, Drownings, and the Summer Sun

### Advance Organizer

In **Breakfast and Grades**, one link between two things had several rival stories: cause, reverse causation, common cause, coincidence, and filtered data. This unit zooms in on the **common cause**.

The problem it solves is this: a study shows that X and Y move together, and a headline says X causes Y. You need to check whether a third thing is producing the pattern.

All numbers in this unit are made up, so the arithmetic stays easy.

> [!question] Entry Prediction  
> A coastal report says: **"Days with high ice-cream sales had drownings nearly twice as often as days with low sales."**
>
> Suppose you compare *only days of similar temperature*. Will the gap between high-sales and low-sales days **grow**, **stay the same**, or **largely disappear**? Commit to one, and say why.

> [!check]- Answer & Why  
> **It largely disappears.** Hot weather sells ice cream and also sends more people into the water. Once the days being compared are about equally hot, high ice-cream sales no longer signal "this was a hotter day," and that signal was what linked sales to drownings.

---

### Intuition to Formalism (Concreteness Fading)

#### 1. The concrete scene

Picture one beach on a scorching afternoon. There is a **blazing sun**, a **long ice-cream queue**, and **crowded water** with a lifeguard watching closely. Before reading on, ask what is filling both the queue and the water.

<!-- tapestry-visual:start id=ch02.it01.v1 -->
![A sunny, very hot beach with a long line at an ice-cream cart on the left and many swimmers in the sea on the right, under a large blazing sun, with a lifeguard watching.](Attachments/ch02_it01_v1.jpg)
*One hot afternoon: what is filling both the queue and the water?*
<!-- tapestry-visual:end id=ch02.it01.v1 -->

The sun is doing two separate jobs. Heat makes people buy ice cream, and heat makes people swim. More swimmers means more chances for someone to get into trouble.

#### 2. Worked example: the numbers

**Step 1. Name the pieces.** The unit of observation is **one day**. The suspected cause (X) is high ice-cream sales. The outcome (Y) is whether at least one drowning happened that day. We have 200 days.

*Why:* you cannot judge a causal claim until you know what is being compared.

**Step 2. Compare all days together.**

| All 200 days | Days | Days with a drowning | Share |
| --- | --- | --- | --- |
| High sales | 100 | 27 | 27% |
| Low sales | 100 | 14 | 14% |

The gap is 13 percentage points, and the high-sales share is about 1.9 times the low-sales share.

*Why:* this is the headline's comparison, and the arithmetic is correct.

**Step 3. Run the stand-in test: would these two groups have matched anyway?**

|  | Hot days | Cool days | Share that were hot |
| --- | --- | --- | --- |
| High sales (100 days) | 80 | 20 | 80% |
| Low sales (100 days) | 20 | 80 | 20% |

*Why:* they would not have matched. The high-sales group is mostly hot days, so low-sales days are a poor stand-in for them.

**Step 4. Check that heat matters to drowning apart from sales.** Look only at low-sales days. Hot ones had a drowning on 6 of 20 (30%). Cool ones had a drowning on 8 of 80 (10%).

*Why:* ice-cream sales were low in both, yet heat still came with three times the drowning share.

**Step 5. Compare only days of similar temperature.**

| Temperature | High sales | Low sales | Gap |
| --- | --- | --- | --- |
| Hot days | 25 of 80 (about 31%) | 6 of 20 (30%) | about 1 point |
| Cool days | 2 of 20 (10%) | 8 of 80 (10%) | 0 points |

*Why:* now both sides of each comparison had similar weather. The 13-point gap has shrunk to about 1 point or nothing. With only 20 days in one group, a single extra drowning day would move its share by 5 points, so a 1-point gap is easily luck.

**Step 6. Judge.** "Ice-cream sales cause drownings" is not supported. Temperature accounts for nearly all of the gap.

#### 3. The sketch

```mermaid
flowchart TD
    Z["Hot weather"] --> X["Ice-cream sales"]
    Z --> Y["Drownings"]
```

There is no arrow from sales to drownings. A missing arrow is an assumption: here it says that changing sales alone would not shift drownings. The table in Step 5 supports that assumption but cannot prove it.

#### 4. The abstract rule

Three names for what you just saw:

- A **fork** is the shape `X ← Z → Y`: one cause with two effects.
- A **confounder** is the Z in that fork when you are asking whether X causes Y. It helps decide which units get X, and it also pushes on Y by its own route.
- A **spurious association** is a link that really appears in the data but does not come from X acting on Y.

> **Invariant:** to call Z a confounder, answer **yes to both** questions.
>
> 1. Does Z help decide who or what gets X?
> 2. Does Z push Y by a route of its own?

---

### First-Principles Mechanism & Misconceptions

#### Why a fork creates a link

When you learn that ice-cream sales were high, you learn something about the weather: it was probably hot. Hot days carry more drownings. So sales give you information about drownings without doing anything to them.

This is the difference between observing and intervening. **Observing** high sales tells you it is likely hot. **Intervening**, for example by handing out free ice cream on a cool day, does not warm the air. Under our diagram, drownings would not change.

The link is therefore still useful for a **predictive claim** (a busy ice-cream cart can warn of a risky day) and useless for this **causal claim** (closing the cart would save swimmers).

#### Predict → Refute → Repair

> [!question] Predict  
> Strong sea currents raise the chance of drowning. In the 200 days, 20 of the 100 high-sales days and 20 of the 100 low-sales days had strong currents. Is current a confounder of "ice-cream sales → drownings"?

> [!check]- Answer & Why  
> **No.** Current pushes on drownings (question 2 is yes), but it does not help decide sales (question 1 is no). Both sales groups got the same 20% dose of strong current, so current cannot be what makes one group's drowning share higher than the other's.

**The tempting wrong idea:** "Any extra variable is a confounder."

**The repair:** a confounder needs **both** connections. In the sketch below, only hot weather reaches both sales and drownings.

```mermaid
flowchart TD
    C["Two-for-one coupon"] --> X["Ice-cream sales"]
    Z["Hot weather"] --> X
    Z --> Y["Drownings"]
    W["Strong current"] --> Y
```

The coupon changes sales only. The current changes drownings only. Neither forms a fork between the two.

#### Three more traps

| Trap | Why it fails |
| --- | --- |
| "They move together, so one causes the other." | A fork produces the same pattern with no arrow between X and Y. |
| "Collect far more days and the problem goes away." | With 100 times as many days in the same mix, you would get 2,700 of 10,000 against 1,400 of 10,000. That is still 27% against 14%. More data steadies the wrong comparison. |
| "It passed p < 0.05, so the claim is true." | This research stamp roughly means a gap that big would be unusual if only luck were at work. It addresses coincidence. It does not tell you whether a fork made the gap. |

#### Boundary conditions

- **A fork does not rule out a real effect.** X can affect Y while Z affects both. Finding a confounder means the raw gap cannot be trusted as the effect of X.
- **Randomized experiments**, where a coin flip decides who gets X, cut the arrows from things like weather into X. In a small experiment, luck can still leave the groups uneven.
- **Natural experiments** use an outside accident that sets X, such as a broken freezer stopping sales. This works only if the accident is unrelated to Z. If freezers break more often in heat, weather is still mixed in.
- **Regression headlines** often say a study "controlled for" something, meaning a formula tried to compare like with like. Check that your suspected confounder is actually on the list.

---

### Contrasting Cases

#### Faded example: you finish it

A study of 200 children finds that **those with bigger shoes pass a reading test more often**. There are 100 six-year-olds and 100 ten-year-olds.

| Age | Big shoes: passed | Small shoes: passed |
| --- | --- | --- |
| Six | 6 of 20 | 24 of 80 |
| Ten | 65 of 80 | 16 of 20 |
| **All** | **71 of 100** | **40 of 100** |

> [!question] Fill the three gaps
>
> 1. The gap across all children is ___ percentage points.
> 2. The gaps among six-year-olds and among ten-year-olds are ___ and ___.
> 3. The fork is ___ ← ___ → ___.

> [!check]- Answer & Why
>
> 1. $71 - 40 = 31$ points.
> 2. Six: 30% against 30%, so **0 points**. Ten: about 81% against 80%, so **about 1 point**.
> 3. **Shoe size ← Age → Reading success.** Older children have bigger feet and have had more reading practice. Comparing children of the same age removes nearly all of the link, so buying bigger shoes is no reading plan.

#### Side by side

An **A/B test** is an experiment where a computer randomly picks which version each user sees.

| Case | X → Y being claimed | Third thing | Decides X? | Pushes Y itself? | Verdict |
| --- | --- | --- | --- | --- | --- |
| Fires | More fire trucks → more damage | Size of the fire | Yes | Yes | **Confounder** |
| Children | Bigger shoes → better reading | Age | Yes | Yes | **Confounder** |
| A/B test of two checkout pages | New page → more spending | Shopper's income | No, the computer picks at random | Yes | **Not a confounder** by design |
| Ice cream | Sales → drownings | Coupon | Yes | No | **Not a confounder** |

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking up, explain how hot weather can link two things that do not affect each other.

> [!check]- Answer & Why  
> Heat raises both ice-cream sales and swimming. A high-sales day is therefore more likely to be a hot day, and hot days have more drownings. The link comes from the shared driver (a fork), so changing sales alone would leave the weather, and the swimming, as they were.

> [!question] 2. Discrimination  
> Headline: **"Neighbourhoods with more streetlamps file more noise complaints."** Which of these is a confounder?
>
> - A. Number of residents, which affects how many lamps are installed and how many people can complain
> - B. Thickness of house walls, which affects complaints and is spread evenly across lamp levels
> - C. A supplier's discount, which affects how many lamps are bought and has no other link to noise

> [!check]- Answer & Why  
> **Only A.** It helps decide X and separately pushes Y. B touches only the outcome. C touches only the suspected cause. Neither B nor C forms a fork.

> [!question] 3. Novel transfer  
> A delivery company reports that shifts with its **new large bag** average 19.2 deliveries, against 13.6 with the small bag. Dispatchers mostly give large bags to downtown shifts.
>
| Zone | Large bag | Small bag |
| --- | --- | --- |
| Downtown | 80 shifts, average 21 | 20 shifts, average 20 |
| Suburbs | 20 shifts, average 12 | 80 shifts, average 12 |
>
> Should the company believe that the large bag adds about 5.6 deliveries per shift? Explain with a fork.

> [!check]- Answer & Why  
> **No.** The fork is **large bag ← zone → deliveries**. Zone decides who gets the bag, and downtown shifts complete more deliveries with either bag. Comparing within the same zone, the gap is only 1 delivery downtown and 0 in the suburbs. The 5.6 gap mostly reflects where the large bags were sent. These figures alone cannot say whether the leftover 1 is a real benefit or luck.

> [!question] 4. Spiral link: Breakfast and Grades  
> Students who eat breakfast get higher grades. Propose one possible confounder, then say what comparison would test your story and what result would count against it.

> [!check]- Answer & Why  
> One possibility: **a steady home routine** makes breakfast more likely and also supports sleep and study, which raise grades. Compare breakfast eaters and skippers among students with similarly steady routines. If the grade gap stays about as large, this confounder does not explain it. If it largely disappears, the fork is a strong rival to "breakfast raises grades." A surviving gap would still not prove breakfast works, since reverse causation or another common cause could remain.

---

### Retention Anchors

**Primitives**

- **Fork:** `X ← Z → Y`
- **Confounder:** decides X **and** separately pushes Y
- **Spurious association:** a real pattern in the data that does not come from X acting on Y

**Causal edges**

- Hot weather → ice-cream sales
- Hot weather → drownings
- Ice-cream sales → drownings: **no arrow** (an assumption the comparison supports)

**Refuted misconceptions**

- Moving together does not establish cause.
- Not every extra variable is a confounder.
- More data does not repair an unfair comparison.
- Passing a luck check does not show that a causal claim is true.

**One question to carry into any headline:** *What could have helped put these units in their groups and also changed their outcome?*

## Vitamin Fans and Sicker Patients: Which Way Is the Bias?

## Vitamin Fans and Sicker Patients: Which Way Is the Bias?

### Advance Organizer

**Where you are:** Chapter 2, on the hidden "third thing" behind a pattern.

**What you already have:**

- *Ice Cream, Drownings, and the Summer Sun:* a **confounder** (here, hot weather) causes two things, so they move together even if neither affects the other.
- *"90% Recovered!" Compared to What?:* a result means little without a comparison group that shows what would have happened otherwise.

**The problem this unit solves:** spotting a confounder is only half the job. You also need to say **which way it pushes** the answer. Does the study make the treatment look better than it is, or worse?

One term first. A **bias** is a push that tilts an answer in a particular direction. It is different from bad luck, which can fall either way.

> [!question] Entry Prediction  
> Patients taking a heart medicine had **more** heart attacks in a year than patients not taking it: 15 per 100 versus 9 per 100. Which of these is still possible?  
> (a) The medicine causes harm. (b) It does nothing. (c) It prevents heart attacks.  
> Commit to your choices before opening.

> [!check]- Answer & Why  
> **All three are possible.** The comparison tells you the groups differ, not why. If doctors give the medicine mainly to people already in danger, those people could have more heart attacks than others even while the medicine is protecting them.

### Concrete-to-Abstract Model

#### Study 1: the vitamin fans

*All numbers in this unit's studies are invented to keep the arithmetic clean.*

| Group | Got seriously ill in 5 years | Out of | Rate |
| --- | --- | --- | --- |
| Takes a daily vitamin | 80 | 1,000 | 8% |
| Does not | 140 | 1,000 | 14% |

Headline: **"Vitamin takers 43% less likely to get ill!"** The arithmetic is right: the gap is 6 percentage points, and $6 \div 14$ is about 43%.

Now run the stand-in test. If nobody had taken any vitamin, would these two groups have matched? Probably not. People who take a daily vitamin may also smoke less, exercise more and see a doctor sooner.

This is **healthy-user bias**: people who choose a health-protecting habit tend to be healthier in other ways too, so the habit collects credit that belongs to the rest of their lives.

#### Study 2: the sicker patients

In the heart medicine study, doctors chose who got the drug, and they chose people with worse hearts.

This is **confounding by indication**. An *indication* is the medical reason for giving a treatment. The reason for treating is itself a cause of the bad outcome.

```mermaid
flowchart TB
  subgraph A["Healthy-user bias"]
    H["Healthy habits"] -->|"more likely to take"| V["Daily vitamin"]
    H -->|"lowers"| S["Illness"]
    V -.->|"effect in question"| S
  end
  subgraph B["Confounding by indication"]
    I["Heart already in bad shape"] -->|"more likely to get"| D["Heart medicine"]
    I -->|"raises"| AT["Heart attack"]
    D -.->|"effect in question"| AT
  end
```

Each confounder has **two arrows out**: one into who gets treated, one into the outcome. If either arrow is missing, that factor cannot tilt the comparison in this way.

#### Splitting the gap into two parts

Imagine an all-knowing observer tells us what the vitamin takers' illness rate would have been **without** the vitamin: 9%. (You never get to see this in real life. It is the counterfactual.)

- **Real effect:** takers with the vitamin minus the same takers without it: $8 - 9 = -1$ point.
- **Built-in gap:** takers without it minus non-takers: $9 - 14 = -5$ points. This gap would exist even if the vitamin were a sugar pill.
- **Raw gap**, the one the study reports: $8 - 14 = -6$ points.

$$
\text{raw gap} = \text{real effect} + \text{built-in gap}
$$

Here $-6 = (-1) + (-5)$. A minus sign means the treated group had **fewer** bad events. Most of the headline was there before anyone swallowed a pill.

Do the same for the heart medicine. Suppose those patients would have had 21 heart attacks per 100 without it. The real effect is $15 - 21 = -6$. The built-in gap is $21 - 9 = +12$. The raw gap is $(-6) + 12 = +6$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 215" role="img" aria-label="(svg_diagram) Built-in gap plus real effect equals raw gap" style="max-width:100%;height:auto">  
<title>(svg_diagram) Heart medicine: built-in gap of plus 12, then real effect of minus 6, gives raw gap of plus 6</title>  
<g stroke="currentColor" fill="currentColor" font-family="sans-serif" font-size="14">  
<line x1="80" y1="170" x2="560" y2="170" stroke-width="1" />  
<line x1="140" y1="40" x2="140" y2="175" stroke-width="1" stroke-dasharray="3 4" />  
<line x1="320" y1="100" x2="320" y2="175" stroke-width="1" stroke-dasharray="3 4" />  
<line x1="500" y1="60" x2="500" y2="175" stroke-width="1" stroke-dasharray="3 4" />  
<line x1="140" y1="60" x2="490" y2="60" stroke-width="3" />  
<polygon points="500,60 488,54 488,66" stroke="none" />  
<line x1="500" y1="100" x2="330" y2="100" stroke-width="3" stroke-dasharray="8 4" />  
<polygon points="320,100 332,94 332,106" stroke="none" />  
<line x1="140" y1="145" x2="310" y2="145" stroke-width="6" />  
<polygon points="320,145 308,136 308,154" stroke="none" />  
<g stroke="none" text-anchor="middle">  
<text x="320" y="48">1. built-in gap: +12 (sicker people get the drug)</text>  
<text x="410" y="90">2. real effect: −6 (drug helps)</text>  
<text x="230" y="133">raw gap you see: +6</text>  
<text x="140" y="190">0</text>  
<text x="320" y="190">+6</text>  
<text x="500" y="190">+12</text>  
<text x="320" y="210">treated minus untreated, heart attacks per 100</text>  
</g>  
</g>  
</svg>

A medicine that **prevents** heart attacks looks like it **causes** them.

#### Three things a confounder can do

Hold a helpful real effect fixed at $-6$ and change only the built-in gap:

| Built-in gap | Raw gap you see | What happened |
| --- | --- | --- |
| $0$ | $-6$ | Fair comparison |
| $-4$ | $-10$ | **Inflate:** looks more helpful than it is |
| $+4$ | $-2$ | **Mask:** looks weaker than it is |
| $+6$ | $0$ | **Mask:** hidden completely |
| $+12$ | $+6$ | **Flip:** help looks like harm |

#### Reading the direction from the arrows

In real studies you usually see only the raw gap. But the two arrows tell you which way the built-in gap points.

| Confounder makes treatment... | Confounder makes the bad outcome... | Treated group starts out looking... |
| --- | --- | --- |
| more likely | less likely | healthier |
| more likely | more likely | sicker |
| less likely | more likely | healthier |
| less likely | less likely | sicker |

Then compare that push with the finding:

- **Push points the same way as the finding:** the finding is overstated. The truth may be smaller, zero or even reversed.
- **Push points the opposite way:** the finding is understated. The truth is stronger than it looks.

**The invariant:** the arrows give you the **direction** of the push, not its **size**. Without the size, "overstated" cannot be sharpened into "completely fake" or "reversed". This rule covers one confounder at a time; two that push opposite ways can leave the net direction unknown.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the dentist headline

> "People who get yearly dental checkups have fewer heart attacks: 3 per 100 versus 5 per 100."

| Step | What to do | Why |
| --- | --- | --- |
| 1. Raw gap | $3 - 5 = -2$ points | Know what is being claimed before judging it |
| 2. Candidate confounder | General care about one's health | It plausibly exists before the checkup habit |
| 3. Arrow to treatment | Careful people are **more** likely to get checkups | Without this arrow, the groups would not differ on it |
| 4. Arrow to outcome | Careful people are **less** likely to have heart attacks | Without this arrow, the difference would not matter |
| 5. Direction of push | Checkup group starts out healthier | More likely treated, less likely harmed |
| 6. Verdict | Benefit is **overstated** | Push and finding both point toward "fewer" |

The study does not show that checkups do nothing. If the built-in gap were $-1$, the real effect would be $(-2) - (-1) = -1$. If it were $-2$, the real effect would be zero.

#### Your turn: the nurse visits

> "Patients who got home nurse visits were readmitted to hospital more often: 24 per 100 versus 16 per 100." Nurses were mostly sent to patients who left hospital in worse shape.

Steps 1 to 3 are done: the raw gap is $+8$ points, the confounder is condition at discharge, and worse condition makes a visit **more** likely.

> [!question] Finish steps 4 to 6  
> Name the second arrow, the direction of the push and your verdict. Then suppose the visited patients would have had 30 readmissions per 100 without visits. What is the real effect?

> [!check]- Answer & Why  
> **Second arrow:** worse condition makes readmission more likely.  
> **Push:** the visited group starts out looking sicker, which pushes toward "visits go with more readmissions".  
> **Verdict:** the apparent harm is overstated, because push and finding point the same way.  
> **With the extra number:** built-in gap $= 30 - 16 = +14$. Real effect $= 8 - 14 = -6$. Visits **prevented** 6 readmissions per 100. The confounding flipped the result.

#### Misconception repair

**"Confounding only makes effects look bigger."** The direction table shows it can also shrink, erase or reverse an effect. It can even make a harmful thing look helpful: a real effect of $+2$ (harm) plus a built-in gap of $-5$ gives a raw gap of $-3$ (apparent benefit).

**"A huge study would fix this."** Take the vitamin study 100 times larger: 8,000 ill out of 100,000 versus 14,000 out of 100,000. The gap is still 6 points. More people reduce the wobble from luck, but they leave the arrows where they are.

**"The two things are linked, so one causes the other."** A link can come entirely from a confounder. Reports may also say "p < 0.05", a score meaning a gap this large would be fairly rare from chance alone if there were no real link. It does not tell you **why** the gap exists, so it cannot rule out confounding or prove a claim true.

**A real case.** [Confirmed] Observational studies linked higher beta-carotene intake and blood levels with less lung cancer. Large trials that assigned the supplement at random found **more** lung cancer among smokers who got it. [Inference] Healthier habits among people with high beta-carotene are a likely part of why the earlier picture looked so favorable.

#### When can you trust the comparison more?

| Method | What it does to the arrows | Where it can fail |
| --- | --- | --- |
| **Randomized trial** (chance decides who is treated) | Cuts the arrows **into** treatment, so groups differ only by luck beforehand | Comparing those who actually took it, not those assigned, lets health choose again. Small trials can be unbalanced by luck. Results may not carry to different people |
| **Natural experiment** (an outside rule or accident decides, such as a cutoff date) | Can act like a coin flip | Fails if the rule is related to health, or if people can steer around it |
| **Regression** (a formula fitted to collected data, often reported as "after controlling for...") | May reduce a push from things that were measured well | It is still observing. The formula does not remove an arrow just because the report sounds technical |

### Exit Check (Production & Transfer)

> [!question] 1. Explain  
> A friend says: "The study found no difference, so the treatment does nothing." Explain how that can be wrong, using two arrows.

> [!check]- Answer & Why  
> A confounder can push opposite to the real effect by the same amount. Example: sicker people are more likely to get a helpful drug (arrow 1) and more likely to do badly (arrow 2). The drug's benefit cancels their worse starting point, so the raw gap is zero. "No raw difference" means real effect plus built-in gap equals zero, not that each part is zero.

> [!question] 2. Transfer: the help button  
> An app has an optional tutorial button. Users who clicked it cancelled more often: 12 per 100 versus 5 per 100. Confused users are more likely to click. Should the company remove the tutorial? How would you test it?

> [!check]- Answer & Why  
> **Not on this evidence.** Confusion makes clicking more likely and cancelling more likely, so clickers start out looking worse. That push points the same way as the finding, so the apparent harm is overstated. The tutorial might do nothing or might even help.  
> **Test:** let a coin flip decide which users are **shown** the button. Compare everyone shown it with everyone not shown it, including those who never click. Comparing only clickers would let confusion choose the groups again.

> [!question] 3. Transfer: the water filter  
> Homes with a water filter and homes without had the same stomach illness rate, 7 per 100 each. Filters were mostly bought by homes with dirty water. Which way is the bias, and what do you conclude? What could undo your conclusion?

> [!check]- Answer & Why  
> Dirty water makes buying a filter more likely and illness more likely, so filter homes start out looking sicker. They ended up level anyway, so the filter's benefit is probably **masked**.  
> **What could undo it:** a second confounder pushing the other way. If filter buyers are also richer and richer homes get ill less for other reasons, the two pushes compete and the arrows alone cannot say which wins.

### Retention Anchors

**Core primitives**

- **Healthy-user bias:** people who choose protective habits were already likely to do better.
- **Confounding by indication:** people get treated because they are already at higher risk.
- **Direction of bias:** a confounder can inflate, mask or flip an effect.

**Causal edges**

- Confounder → who gets treated
- Confounder → outcome
- $\text{raw gap} = \text{real effect} + \text{built-in gap}$

**Four questions for any headline**

1. What could affect both who got it and how they turned out?
2. Does it make treatment more or less likely?
3. Does it make the bad outcome more or less likely?
4. Does that push run with the finding (overstated) or against it (understated)?

**Boundaries**

- Arrows give direction, not size.
- Several confounders can push against each other.
- A bigger sample does not remove bias.
- Random assignment protects the comparison **as assigned**.

**Next:** *Like With Like: Splitting Into Slices* starts on what you can do with a confounder once you have measured it.

## Like With Like: Splitting Into Slices

## Like With Like: Splitting Into Slices

### Advance Organizer

**Goal.** When you suspect a third thing is behind a pattern, split the data by that thing, compare inside each piece, and say what you still have not controlled.

**What you bring:**

- **Ice cream and drownings (ch02.it01):** hot weather pushes both up, so they move together without either causing the other.
- **"Of those who…" (ch00.it03):** that phrase tells you which row or column total to divide by.

**When this procedure applies:**

- You see a gap between two groups.
- You can name a suspected confounder (a common cause of who ends up in each group and of the result).
- That suspect was recorded for each person (or other unit) in the data.

The recipe has five moves: **Gap → Suspect → Split → Compare → Leftovers.**

> [!question] Entry Prediction  
> A headline says **"Coffee Drinkers Get More Than Twice as Much Lung Disease."** The study behind it (invented numbers):
>
|  | Lung disease | Total people |
| --- | --- | --- |
| Drinks coffee | 98 | 1,000 |
| No coffee | 46 | 1,000 |
>
> You learn that smokers tend to drink more coffee. If you look **only at people who never smoked**, what do you expect to happen to the gap between coffee drinkers and others? What would you need before you could be sure?

> [!check]- Answer & Why  
> The gap is 9.8% − 4.6% = 5.2 percentage points. If smoking is producing the pattern, it should **shrink** among never-smokers. If coffee does harm lungs by itself, some gap should remain.
>
> You cannot know which until you count the never-smokers. Suspecting a confounder gives you a reason to check, not a verdict. A link between coffee and disease does not by itself show that coffee causes disease.

### Conceptual Why + Worked Example

#### Why splitting works

Among people who never smoked, coffee drinkers and non-drinkers are alike on smoking. So smoking **cannot** explain any difference between them. You have made the two groups pass the stand-in test ("would they have matched anyway?") on that one feature.

Two names for what you are doing:

- A **stratum** (plural **strata**) is a slice of the data in which everyone falls in the same category of the suspect, such as "never smoked".
- A **within-slice comparison** compares the two groups using only people from the same stratum.

#### Worked example: the coffee headline

**Move 1, Gap.** Across the whole table: 9.8% versus 4.6%, a gap of 5.2 points.

**Move 2, Suspect.** Smoking. Assume for this example that people's smoking habits were settled before their coffee habits. Now check **both** links with numbers.

| Link to check | Comparison | Result |
| --- | --- | --- |
| Smoking goes with coffee | Share who smoke: coffee drinkers vs. others | 600 of 1,000 (60%) vs. 200 of 1,000 (20%) |
| Smoking goes with disease | Among non-drinkers: smokers vs. never-smokers | 30 of 200 (15%) vs. 16 of 800 (2%) |

*Why check both?* A suspect tied to only one side cannot act as the common cause. The second check looks only at non-drinkers so that coffee cannot muddy it.

```mermaid
flowchart TD
    S["Smoking (recorded)"] --> C["Coffee drinking"]
    S --> L["Lung disease"]
    C -. "claim under test" .-> L
    U["Something never recorded?"] -.-> C
    U -.-> L
```

**Move 3, Split.** Make one two-way table per stratum.

| Stratum | Group | Lung disease | Total | Rate |
| --- | --- | --- | --- | --- |
| Smokers | Coffee | 90 | 600 | 15% |
| Smokers | No coffee | 30 | 200 | 15% |
| Never smoked | Coffee | 8 | 400 | 2% |
| Never smoked | No coffee | 16 | 800 | 2% |

*Why is this still the same study?* The slices add back to it: 90 + 8 = 98 sick coffee drinkers, and 600 + 400 = 1,000 coffee drinkers.

**Move 4, Compare.** Stay inside one stratum at a time, dividing by that group's total **within the slice**.

- Smokers: 15% − 15% = **0 points**
- Never smoked: 2% − 2% = **0 points**

*Why not compare coffee-drinking smokers with never-smokers who skip coffee?* That changes two things at once, which brings the confounder straight back.

**Move 5, Leftovers.** A fair verdict reads:

> "The 5.2-point gap disappears once smokers are compared with smokers and never-smokers with never-smokers. Smoking accounts for the pattern in these data. Things the study did not record are still uncontrolled."

This does **not** prove coffee is harmless to lungs. It shows that this study's gap is no longer evidence of harm.

### Faded Example

**Headline:** "Balance Classes Cut Falls in Older Adults." In invented data, 13% of class members fell in a year (130 of 1,000), against 22.8% of non-members (228 of 1,000).

**Move 1, Gap (done):** 9.8 points.

**Move 2, Suspect (done):** age. Of class members, 80% are under 75, compared with 40% of non-members. Among non-members, falls are 12% under 75 and 30% at 75 or older.

**Move 3, Split (done):**

| Stratum | Group | Fell | Total |
| --- | --- | --- | --- |
| Under 75 | Class | 80 | 800 |
| Under 75 | No class | 48 | 400 |
| 75 or older | Class | 50 | 200 |
| 75 or older | No class | 180 | 600 |

> [!question] Your turn  
> **Move 4:** Under 75, the rates are 10% (class) and 12% (no class), a gap of 2 points. Now work out the two rates and the gap for **75 or older**.
>
> **Move 5:** Write a one- or two-sentence verdict, and name at least two things still uncontrolled.

> [!check]- Answer & Why  
> **75 or older:** class 50 ÷ 200 = 25%. No class 180 ÷ 600 = 30%. Gap = **5 points**.
>
> **Verdict:** Among people in the same age band, class members still fell less (by 2 and 5 points), but far less than the 9.8 points across the whole table. Age inflated the headline gap.
>
> **Still uncontrolled:**
>
> - Age differences **inside** each band.
> - Unrecorded things such as earlier falls, muscle strength or eyesight. People healthy and motivated enough to join may fall less anyway (healthy-user bias).
> - Coincidence.
>
> **Why report two gaps?** Each comes from a different set of people. The honest report shows both. The remaining gaps *might* be the class working, but this study cannot establish that.

### Boundary Conditions & Failure Modes

> [!warning] The tempting mistake: "I split on the confounder, so confounding is gone."  
> You dealt with **one** suspect, only as finely as you cut it.

#### 1. The slices are too coarse

"75 or older" lumps a 75-year-old with a 95-year-old. Suppose we cut that stratum again:

| Age | Class | No class |
| --- | --- | --- |
| 75 to 84 | 30 of 150 fell (20%) | 60 of 300 fell (20%) |
| 85 or older | 20 of 50 fell (40%) | 120 of 300 fell (40%) |

The 5-point gap vanishes. It came from class members in the "older" slice being **younger** than the non-members there.

#### 2. Some things were never recorded

- **Leftover confounding** (also called *residual*) comes from a suspect you did handle, but too roughly or with poor measurements.
- **Unmeasured confounding** comes from common causes that are not in the data at all. You cannot split on a column you do not have.

A study 100 times larger, with the same mix of people and rates, would give the **same percentages**. More data steadies chance wobble, but it does not repair a lopsided comparison.

#### 3. The slices get too thin, or one-sided

Five yes/no suspects make 2 × 2 × 2 × 2 × 2 = 32 strata. With 2,000 people, that averages about 62 per slice, before dividing them into two groups. Rates from tiny groups jump around by coincidence.

If everyone in some slice took the class, that slice has no comparison group. It runs into the "Compared to what?" problem from ch01.it03.

#### 4. What about other methods?

| Method | What it can do | Where it can fail |
| --- | --- | --- |
| **Randomized trial:** a coin flip or similar decides who gets the treatment | Tends to balance recorded **and unrecorded** causes | Small trials can be unbalanced by luck. If people ignore their assignment, the coin no longer decides who is treated. The result may not carry over to different people. |
| **Natural experiment:** an outside rule or event hands out the treatment, somewhat like a coin | Can get around some unrecorded causes | Only as good as the claim that the handout was coin-like |
| **Regression:** a statistical method that can hold several recorded things fixed at once | Helps when slicing would leave slices too thin | Relies on assumptions about the shape of the relationships, and cannot directly hold fixed what was never recorded |

So when a headline says "even after controlling for age and income," ask: *how well were those measured, and what else is missing?*

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A company announces: **"Students Using Our Study App Pass Far More Often."** (Invented data.) Students are sorted by last term's marks.
>
| Last term | Group | Passed | Total |
| --- | --- | --- | --- |
| High marks | App | 540 | 600 |
| High marks | No app | 176 | 200 |
| Low marks | App | 100 | 200 |
| Low marks | No app | 288 | 600 |
>
> Run all five moves. Does the app raise pass rates as much as the headline suggests?

> [!check]- Answer & Why  
> **Gap:** app 640 of 800 = 80%. No app 464 of 800 = 58%. The gap is 22 points.
>
> **Suspect:** earlier marks, which were set before this term's app use. High-mark students are 75% of app users (600 of 800) but 25% of non-users (200 of 800). Among non-users, high-mark students pass far more often (88% vs. 48%).
>
> **Split and compare:**
>
> - High marks: 90% vs. 88% = 2 points
> - Low marks: 50% vs. 48% = 2 points
>
> **Leftovers:** "Most of the 22-point gap goes away when students with similar earlier marks are compared. A 2-point gap remains in both slices."
>
> The remaining 2 points could reflect the app, rough high/low groupings, unrecorded motivation or study hours, or chance. In the high-mark, no-app group of 200, 2 points is only 4 students.
>
> **Why the headline fails:** it credits the app with a gap that largely reflects who was using it.

> [!question] Transfer: a new situation  
> A driving school reports: **"Extra Lessons Make No Difference."** Of 1,000 learners who bought extra lessons, 280 failed the test. Of 1,000 who did not, 280 also failed. (Invented data.)
>
| Starting skill (judged before any lessons were bought) | Group | Failed | Total |
| --- | --- | --- | --- |
| Strong | Extra lessons | 40 | 400 |
| Strong | No extra | 160 | 800 |
| Weak | Extra lessons | 240 | 600 |
| Weak | No extra | 120 | 200 |
>
> Is the headline justified? Say what happened and what remains unknown.

> [!check]- Answer & Why  
> **Whole table:** 28% vs. 28%, so no gap.
>
> **Suspect:** starting skill. Weak starters are 60% of extra-lesson buyers but only 20% of the others, and they fail more often.
>
> **Within slices:**
>
> - Strong: 10% vs. 20%, so 10 points less failure with extra lessons.
> - Weak: 40% vs. 60%, so 20 points less failure with extra lessons.
>
> **Verdict:** the headline is not justified. The confounder **masked** a difference. Those who needed more help bought more of it, the same pattern as confounding by indication.
>
> **Still unknown:** skill differences inside "strong" and "weak", unrecorded things such as nerves or private practice, and coincidence. The slices make a benefit more plausible but do not prove one.
>
> **Why this matters:** "no gap" does not show "no effect", just as "a gap" does not show "an effect".

### Retention Anchors

**Decision triggers**

- "People who do X have more Y" → Ask who ends up doing X, and why.
- A suspect is named and recorded → Split, then compare inside each slice.
- "We controlled for Z" → Ask how finely Z was measured and what is missing.

**Invariants**

- Inside a stratum, divide by that group's total **in that stratum**.
- Compare the two groups within the same slice.
- A fair verdict ends by naming what is still uncontrolled.

**Error traps**

| Trap | Correction |
| --- | --- |
| "They move together, so one causes the other." | A common cause, reverse causation or coincidence can also produce the link. |
| "I split once, so it's fixed." | Coarse slices and unrecorded causes can remain. |
| "The study is huge, so bias washes out." | Size steadies chance wobble, not mismatched groups. |
| "The gap vanished, so there is definitely no effect." | Other confounders may still be hiding one. |

**One line to keep:** *Compare like with like, then admit where "like" runs out.*

**Next:** The Kidney Stone Table That Flips, where slicing delivers a much bigger surprise.

## The Kidney Stone Table That Flips

## The Kidney Stone Table That Flips

### Advance Organizer

You have learned to split a comparison into slices so that a confounder is held fixed. This unit shows what can happen when you do: **the winner inside every slice can be the loser in the total.** A headline that reports only the total can then point you the wrong way.

Two ideas carry over:

- **Like with like (ch02.it03):** inside one stratum (slice), the patients are alike on the thing you sliced by.
- **Group sizes matter (ch00.it04):** an overall rate built from groups leans toward the rate of the bigger group.

The next unit, ch02.it05, shows how to rebuild a fair overall number. Here the job is to explain why the raw totals can mislead.

> [!question] Entry Prediction  
> Doctors compare two treatments, A and B. For **small** kidney stones (hard mineral lumps in the kidney), A succeeds more often than B. For **large** stones, A again succeeds more often than B. Every patient is in exactly one of these two groups.
>
> With all patients added together, which treatment has the higher success rate?  
> (a) It must be A. (b) It must be B. (c) It could be either.
>
> Commit to one, with a reason, before opening the answer.

> [!check]- Answer & Why  
> **(c).** The two slice results do not say how many patients of each kind got each treatment, and the totals depend on that. In the real study below, B comes out ahead overall. If you chose (a), your reasoning is right under one condition, which you are about to find.

### Intuition to Formalism (Concreteness Fading)

#### The concrete scene

Picture this headline: **"Keyhole removal beats open surgery: 83% success against 78%."**

The numbers come from a real study of kidney stone treatments (Charig and colleagues, 1986). Treatment A was open surgery. Treatment B removed the stone through a small "keyhole" cut in the back. The doctors did not assign treatments by chance. The researchers recorded what happened to patients.

#### The table

"Small" means a stone under 2 cm across.

| Stone size | A: successes / patients | A rate | B: successes / patients | B rate | Higher rate |
| --- | --- | --- | --- | --- | --- |
| Small | 81 / 87 | **93%** | 234 / 270 | 87% | A |
| Large | 192 / 263 | **73%** | 55 / 80 | 69% | A |
| **All patients** | 273 / 350 | 78% | 289 / 350 | **83%** | **B** |

- A **sliced comparison** reads the rows one at a time: small against small, large against large.
- A **pooled comparison** adds the slices together first and reads only the bottom row.

When the pooled comparison points the opposite way from every slice, it is called **Simpson's paradox**, or reversal on pooling.

#### Who got which cases?

| Share of each treatment's patients | A | B |
| --- | --- | --- |
| Small stones (higher success under both) | about 25% | about 77% |
| Large stones (lower success under both) | about 75% | about 23% |

This breakdown is the **case mix**: what share of each group's cases are easier or harder. Here it is very unequal. A mostly treated large stones, and B mostly treated small ones.

#### Picture it as two balance beams

<!-- tapestry-visual:start id=ch02.it04.v1 -->
![Two balance beams. Treatment A's small-stone and large-stone blocks are each further right than Treatment B's. A's heaviest block is the large-stone one and B's heaviest is the small-stone one, so A's balance point lies left of B's.](Attachments/ch02_it04_v1.jpg)
*Each A block sits right of B's matching block, but A's weight is mostly on harder cases, so its balance point ends up left of B's.*
<!-- tapestry-visual:end id=ch02.it04.v1 -->

How to read the picture:

- A block's **position** is the success rate in one slice.
- A block's **size** is the number of patients in that slice.
- The **balance point** is the overall rate.

**Where the analogy breaks:** it shows only the arithmetic. It cannot tell you why the heavy blocks landed where they did, whether luck moved a block, or whether a treatment caused any success.

#### The abstract rule

Each overall rate is a weighted average, where the weights are the shares:

$$
\text{overall rate} = (\text{share small} \times \text{rate small}) + (\text{share large} \times \text{rate large})
$$

- A: $0.25 \times 93 + 0.75 \times 73 \approx 78$
- B: $0.77 \times 87 + 0.23 \times 69 \approx 83$

**Invariant:** an overall rate always lies between its slice rates, closer to the slice with more cases.

A's total can be anywhere from 73% to 93%, and B's anywhere from 69% to 87%. These ranges overlap, so the shares can put either treatment on top.

#### Worked example: judging the headline

| Step | What you do | Why this step |
| --- | --- | --- |
| 1. Read the slices | A is ahead for small stones (93 vs 87) and large stones (73 vs 69). | Each row compares like with like on size. |
| 2. Read the pool | B is ahead overall (83 vs 78). | This is the number the headline used. |
| 3. Compare case mix | A had about 75% large stones, B about 23%. | Unequal shares mean the totals average different kinds of cases. |
| 4. Test the slicing variable | Size was there before treatment, is linked to which treatment was given, and affects success. | These make size a confounder, so the pooled gap mixes the effect of size with the effect of treatment. |
| 5. Give the verdict | The headline's causal claim does not hold. The slices lean toward A. | The slices remove the size difference. They do not remove other differences. |

#### Faded example: your turn

> [!question] Finish steps 3 to 5  
> A report says: "Airline Q is more punctual than Airline P."
>
| Airport | P: on time / flights | Q: on time / flights |
| --- | --- | --- |
| Clear-weather | 95 / 100 = 95% | 810 / 900 = 90% |
| Foggy | 720 / 900 = 80% | 75 / 100 = 75% |
| All | 815 / 1,000 = 81.5% | 885 / 1,000 = 88.5% |
>
> Steps 1 and 2 are done: P is ahead at both airports, and Q is ahead overall.  
> Now (3) compare the case mix, (4) say why airport weather is or is not a confounder, and (5) give a verdict.

> [!check]- Answer & Why  
> 3. P flew 90% of its flights from the foggy airport. Q flew only 10% from there.  
> 4. Weather is a confounder here. It affects punctuality, it is linked to which airline is flying, and the airline does not create it.  
> 5. The claim that Q's operations make flights more punctual is not supported. Q's total is high mainly because most of its flights are the easier kind. At each airport, P did better.

### First-Principles Mechanism & Misconceptions

#### Why the flip happens

Stone size does two jobs at once. It changes how likely success is, and it is linked to which treatment a patient got. That is a fork.

```mermaid
graph TD
  S["Stone size (there before treatment)"] --> T["Which treatment is given"]
  S --> Y["Success or failure"]
  T --> Y
```

A likely reason for the first arrow is that doctors used the bigger operation for the harder stones (confounding by indication). The table shows the imbalance but does not prove the reason for it.

The size of the two gaps explains the flip:

- **Between sizes,** under the same treatment, success differs by about 18 to 20 percentage points.
- **Between treatments,** for the same size, it differs by only about 4 to 6 points.

So who received the easy cases moved the totals more than which treatment was used. The direction of bias here is a **flip**.

A reversal needs both of these:

1. The slicing variable is linked to the outcome.
2. The treatments have unequal case mix on it.

Both together still do not guarantee a flip. The imbalance has to be big enough to outweigh the gap inside the slices.

#### The main misconception

> [!question] Predict  
> A classmate says: "A can't win both rows and lose the total. Someone added wrong." How would you check, and what do you expect to find?

> [!check]- Refute and Repair  
> **Refute:** recount. A has $81 + 192 = 273$ successes out of $87 + 263 = 350$. B has $234 + 55 = 289$ out of $270 + 80 = 350$. Every number is correct.
>
> **Repair:** "Winning every slice means winning overall" is guaranteed only when both treatments have the same case mix. Percentages cannot be added like counts. Each one carries the weight of its own group, and A and B put their weight in different places.

#### Three more traps

- **"More patients would fix it."** Multiply every count in the table by 100. Every percentage stays the same, and so does the flip. A larger study reduces the wobble from luck, but not an imbalance built into who gets what.
- **"B goes with more success, so B causes it."** The pooled table shows an association. The causal question is what would have happened to the *same* patients under the other treatment.
- **"Statistics proved it."** A label such as "p < 0.05" (a chance-related score covered later) does not show that two groups were alike, so it cannot by itself make a causal claim true.

#### How far can you trust "A is better"?

The slices are more informative than the pool here, but they are not final proof:

- Patients could differ in other ways, such as age or general health (leftover and unmeasured confounding).
- With groups of these sizes, luck could account for a good part of gaps of 4 to 6 points.
- Slices do not automatically beat totals. The argument here rests on size being a confounder.

| Study design | Protection against this problem | Where it stops |
| --- | --- | --- |
| **Randomized controlled trial** (chance, like a coin flip, assigns treatment) | Stone size cannot steer the assignment, so case mix tends to come out similar. | Small trials can be uneven by luck. Adding together trials that split patients in different proportions can bring unequal mix back. |
| **Natural experiment** (something outside patients' and doctors' choices splits people) | It helps if the split had nothing to do with stone size or other causes of success. | That "if" has to be checked. Start by comparing the case mix. |
| **Regression** (a computer method for comparing like with like on several variables) | It can account for recorded variables such as size, if set up suitably. | It cannot hold fixed what nobody recorded. |

### Contrasting Cases

**Case 1, a website test.** A new checkout page was shown mostly to computer visitors, who buy more often than phone visitors.

| Visitor | Old: bought / visits | New: bought / visits |
| --- | --- | --- |
| Phone | 80 / 800 = 10% | 16 / 200 = 8% |
| Computer | 60 / 200 = 30% | 224 / 800 = 28% |
| All | 140 / 1,000 = 14% | 240 / 1,000 = 24% |

The new page is worse for both kinds of visitor but looks 10 percentage points better overall.

**Case 2 (non-example) and Case 3 (near miss), two reading-lesson studies.** Each compares lesson X with lesson Y. The figures are pass rates.

|  | Case 1: checkout | Case 2: lessons, equal mix | Case 3: lessons, unequal mix |
| --- | --- | --- | --- |
| Mix of easier cases | Old 20%, New 80% | X 50%, Y 50% | X 90%, Y 10% |
| Stronger readers (X vs Y) | not applicable | 90% vs 85% | 90% vs 85% |
| Struggling readers (X vs Y) | not applicable | 50% vs 45% | 50% vs 45% |
| Gap inside slices | New 2 points behind | X 5 points ahead | X 5 points ahead |
| Pooled gap | New 10 points **ahead** | 70% vs 65%: X 5 ahead | 86% vs 49%: X **37** ahead |
| Diagnosis | Reversal | No distortion from reading level | Gap inflated, no reversal |

Case 3 matters: **the absence of a flip does not make a pooled comparison safe.** Unequal case mix can also exaggerate a gap.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain how a treatment can do better in every slice and worse overall.

> [!check]- Answer & Why  
> Each overall rate is a weighted average of slice rates, weighted by that treatment's own case mix. If the better treatment gets mostly hard cases, its total is pulled toward its hard-case rate. The other treatment's total is pulled toward its easy-case rate, which can be higher. A complete answer names both the **unequal mix** and the **different success rates of easy and hard cases**.

> [!question] 2. Discrimination  
> Which report shows Simpson's paradox?
>
|  | Easy: new vs old | Hard: new vs old | All: new vs old |
| --- | --- | --- | --- |
| Report X | 180/200 vs 40/50 | 20/50 vs 60/200 | 200/250 vs 100/250 |
| Report Y | 170/200 vs 45/50 | 25/50 vs 110/200 | 195/250 vs 155/250 |

> [!check]- Answer & Why  
> **Report Y.** New is behind on easy cases (85% vs 90%) and on hard cases (50% vs 55%), yet ahead overall (78% vs 62%).
>
> Report X has unequal mix too, but new is ahead everywhere: 90% vs 80%, 40% vs 30%, and 80% vs 40%. The total exaggerates the gap without reversing it.

> [!question] 3. Novel transfer  
> Headline: "Patients die far more often at City Hospital than at Town Clinic." How serious each patient's illness was is recorded on arrival.
>
| On arrival | City: deaths / patients | Town: deaths / patients |
| --- | --- | --- |
| Serious | 90 / 900 | 15 / 100 |
| Mild | 1 / 100 | 18 / 900 |
>
> Find the slice and overall death rates per 1,000. Does the table support avoiding City if you are seriously ill? Name one thing that could still mislead you.

> [!check]- Answer & Why
>
| Per 1,000 | City | Town |
| --- | --- | --- |
| Serious | 100 | 150 |
| Mild | 10 | 20 |
| All | 91 | 33 |
>
> **No.** City has the lower death rate in both slices. Its total is higher because 90% of its patients arrived seriously ill, against 10% at Town. Here a *lower* rate is better, so check the direction before naming a winner.
>
> Something that could still mislead: "serious" is a broad slice, and the two places may get different patients within it, or patients of different ages.

> [!question] 4. Spiral link (ch00.it04)  
> Treatment A succeeds in 93% of small-stone cases, 73% of large-stone cases, and 78% overall. Without using patient counts, work out roughly what share of its patients had large stones.

> [!check]- Answer & Why  
> **About three quarters.** Call the large-stone share $h$. Each step toward all-large moves the rate from 93 toward 73, a span of 20 points. So $93 - 20h = 78$, which gives $h = 0.75$. The total sits close to 73 because most of the weight is there.

### Retention Anchors

**Primitives**

- **Case mix:** the share of easier and harder cases in each group.
- **Sliced comparison:** like against like, one stratum at a time.
- **Pooled comparison:** all slices added together before comparing.
- **Simpson's paradox:** every slice points one way and the pool points the other.

**Causal edges (kidney stones)**

- Stone size → which treatment was given
- Stone size → success
- Treatment → success (the effect you want to judge)

**Refuted**

- "A reversal must be an arithmetic error." Correct counts can produce it.
- "A bigger sample removes it." The same imbalance at a larger size gives the same flip.
- "No reversal means the total is fine." The total can still exaggerate or hide a gap.
- "The slices prove causation." Other confounders may remain.

**One question to ask of any total:** *did the groups being compared get the same kinds of cases?*

## Rebuilding a Fair Overall Rate by Hand

## Rebuilding a Fair Overall Rate by Hand

**[Inference] This label covers the whole unit, because some parts are reasoned judgments rather than checked facts.** Those parts are marked where they appear, and practice studies marked "made up" are invented.

### Advance Organizer

**Goal.** Take two treatments that faced different kinds of cases and work out how they would compare if both faced the **same** kinds.

**What you already need.** In The Kidney Stone Table That Flips, one treatment won for small stones and for large stones but lost in the combined totals, because the two treatments got very different shares of hard cases.

**When to use this procedure.** Use it when all three are true:

1. You are comparing outcome rates between groups.
2. A recorded third thing (a confounder) affects both which group a case lands in and how it turns out.
3. You have each group's counts inside every slice of that third thing.

**The learning path.** First you will see that an overall rate is a weighted average. We need that first, because the whole method consists of changing the weights.

> [!question] Entry Prediction  
> Here are the kidney stone results. The data come from a 1986 study by Charig and colleagues.  
> [nlm.nih.gov](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9960320/)
>
| Stone size | Open surgery (success) | Keyhole removal (success) |
| --- | --- | --- |
| Small | 81 of 87 = 93.1% | 234 of 270 = 86.7% |
| Large | 192 of 263 = 73.0% | 55 of 80 = 68.8% |
| All | 273 of 350 = 78.0% | 289 of 350 = 82.6% |
>
> Suppose each treatment had faced the same blend: 357 small-stone and 343 large-stone patients. Will open surgery's overall rate be above or below 78.0%? Will keyhole removal's be above or below 82.6%?

> [!check]- Answer & Why  
> Open surgery should go **up**. It actually faced mostly large stones (263 of 350), so an evenly blended group is easier than the one it had.
>
> Keyhole removal should go **down**. It faced mostly small stones (270 of 350), so the blended group is harder than the one it had.

### Conceptual Why + Worked Example

#### Warm-up: one player, two records

A basketball player scores on 90% of easy shots and 30% of hard shots. Her skill never changes.

| Day | Easy shots | Hard shots | Expected baskets | Overall rate |
| --- | --- | --- | --- | --- |
| Monday | 8 | 2 | 7.2 + 0.6 = 7.8 | 78% |
| Tuesday | 2 | 8 | 1.8 + 2.4 = 4.2 | 42% |

The overall rate fell by 36 percentage points only because the **case mix** changed. A case mix is the share of each kind of case in a group.

An overall rate is therefore a **weighted average**: each slice's rate counts in proportion to that slice's share. That share is called its **weight**.

> [!question] Checkpoint  
> On Wednesday she takes 5 easy and 5 hard shots. What overall rate do you expect, and why?

> [!check]- Answer & Why  
> $0.5 \times 90\% + 0.5 \times 30\% = 60\%$. Each kind of shot makes up half the day, so each rate gets half the weight.

#### The idea: force both mixes to match

A **common case mix** (also called a **standard mix**) is one blend of cases that you apply to *every* group being compared.

An **adjusted rate** is the overall rate a group would have on that blend, assuming its rate inside each slice stayed the same.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 205" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="14">  
<title>Case mix of each treatment compared with the common mix (svg_diagram)</title>  
<text x="10" y="18" fill="currentColor" font-weight="bold">Who was in each group? (svg_diagram)</text>  
<text x="10" y="58" fill="currentColor">Open surgery</text>  
<rect x="170" y="38" width="99" height="32" fill="`#9ecae1`" />  
<rect x="269" y="38" width="301" height="32" fill="`#fdae6b`" />  
<text x="219" y="59" text-anchor="middle" fill="#111">small 87</text>  
<text x="420" y="59" text-anchor="middle" fill="#111">large 263</text>  
<text x="10" y="108" fill="currentColor">Keyhole removal</text>  
<rect x="170" y="88" width="309" height="32" fill="`#9ecae1`" />  
<rect x="479" y="88" width="91" height="32" fill="`#fdae6b`" />  
<text x="324" y="109" text-anchor="middle" fill="#111">small 270</text>  
<text x="524" y="109" text-anchor="middle" fill="#111">large 80</text>  
<line x1="10" y1="138" x2="570" y2="138" stroke="currentColor" stroke-dasharray="4 4" />  
<text x="10" y="172" fill="currentColor" font-weight="bold">Common mix</text>  
<rect x="170" y="152" width="204" height="32" fill="`#9ecae1`" />  
<rect x="374" y="152" width="196" height="32" fill="`#fdae6b`" />  
<text x="272" y="173" text-anchor="middle" fill="#111">small 357 (51%)</text>  
<text x="472" y="173" text-anchor="middle" fill="#111">large 343 (49%)</text>  
</svg>

The top two bars differ sharply. The bottom bar is the single blend both treatments will now be scored on.

#### Worked example: four steps

**Step 1. Get each rate inside each slice.**

|  | Small | Large |
| --- | --- | --- |
| Open surgery | 93.1% | 73.0% |
| Keyhole removal | 86.7% | 68.8% |

*Why:* inside a slice, stone size is roughly held fixed, so these comparisons are closer to like with like.

**Step 2. Choose one common mix.** Use everyone in the study:

- Small: 87 + 270 = 357 out of 700, a weight of 0.51.
- Large: 263 + 80 = 343 out of 700, a weight of 0.49.

*Why:* it describes the patients actually studied, and it favors neither treatment's own blend. Other choices are allowed, but you must state which you used.

**Step 3. Rebuild each overall rate with those same weights.**

First picture it in people. If open surgery treated all 700:

- Small: 93.1% of 357 is about 332 successes.
- Large: 73.0% of 343 is about 250 successes.
- Total: about 582 of 700, or about 83%.

Now write the same thing as a weighted average:

$$
\text{Open} = (93.1 \times 0.51) + (73.0 \times 0.49) = 83.3\%
$$

$$
\text{Keyhole} = (86.7 \times 0.51) + (68.8 \times 0.49) = 77.9\%
$$

*Why:* both lines now use identical weights, so a difference in stone-size mix can no longer create a gap.

**Step 4. Compare the adjusted rates.**

$$
83.3\% - 77.9\% = 5.4 \text{ percentage points in favor of open surgery}
$$

| Comparison | Open | Keyhole | Who is ahead |
| --- | --- | --- | --- |
| Raw (each on its own mix) | 78.0% | 82.6% | Keyhole by 4.6 points |
| Adjusted (same mix) | 83.3% | 77.9% | Open by 5.4 points |

*Why it matters:* the raw totals mixed two things, how well each treatment did and how hard its cases were. Step 3 removed the second, **as far as stone size measures it**.

#### The general rule

With two slices:

$$
\text{Adjusted rate} = (\text{rate}_1 \times \text{weight}_1) + (\text{rate}_2 \times \text{weight}_2)
$$

The weights add to 1 and are **the same for every group compared**. With more slices, add one term per slice.

### Faded Example

**Made-up study.** Two exercise routines for knee pain. "Success" means less pain after eight weeks.

| Starting pain | Routine P | Routine Q |
| --- | --- | --- |
| Mild | 18 of 20 = 90% | 68 of 80 = 85% |
| Severe | 48 of 80 = 60% | 10 of 20 = 50% |
| All | 66 of 100 = 66% | 78 of 100 = 78% |

> [!question] Fill in the missing steps
>
> - Step 1 (done): the slice rates are in the table.
> - Step 2: mild cases in total = 18 + ___ is **not** the right sum. Count patients, not successes. Mild patients = ___ , severe patients = ___ , so the weights are ___ and ___.
> - Step 3 (P started): adjusted P = (90 × ___) + (60 × ___) = ___
> - Step 3 (Q): write the whole line yourself.
> - Step 4: what is the gap, and what does it mean?

> [!check]- Answer & Why
>
> - Mild patients = 20 + 80 = 100. Severe = 80 + 20 = 100. The weights are **0.5 and 0.5**. Weights come from how many patients were in each slice, whatever their results.
> - P = (90 × 0.5) + (60 × 0.5) = **75%**.
> - Q = (85 × 0.5) + (50 × 0.5) = **67.5%**.
> - P is ahead by **7.5 points**, although Q led the raw totals by 12. Q looked better because it had far more mild cases.
>
> This adjusted gap is a fair causal estimate only if nothing else important differed between the two groups.

### Boundary Conditions & Failure Modes

#### Failure 1: The third thing was never recorded

**The tempting belief:** "We adjusted, so confounding is dealt with." This is false. The arithmetic can only re-weight slices that exist in your table.

```mermaid
flowchart TD
    S["Stone size (recorded)"] --> T["Treatment used"]
    S --> Y["Success"]
    T --> Y
    U["Something unrecorded"] -.-> T
    U -.-> Y
```

Re-weighting by stone size deals with the fork through stone size. It leaves the dashed fork in place.

Here is a **made-up** case where the true effect is zero. Motivated students pass 80% of the time and others 40%, whichever study app they use. Motivation is not recorded.

| App | Motivated | Others | Pass rate |
| --- | --- | --- | --- |
| X | 75 of its 100 users | 25 | 70% |
| Y | 25 of its 100 users | 75 | 50% |

If this same pattern appears in every school year, adjusting for school year still shows a 20-point gap. All of it is fake.

The kidney study has a real reason for caution. The open surgery cases date from 1972 to 1980, and the keyhole cases from 1980 to 1985. [Inference] Other things, such as general patient care, may have changed between those periods, and re-weighting by stone size cannot remove their influence. [scilit](https://scilit.com/publications/9908c9413f113371cdd1bd2536a12420)

#### Failure 2: A bigger study does not rescue it

Multiply every count in the app table by 1,000. The rates remain 70% and 50%. More data reduces luck-driven wobble, but it does not repair an unfair comparison.

A report may also say "p < 0.05." Roughly, this means a gap at least this large would be uncommon (under 5 times in 100) if there were no real difference **and the study's other assumptions held**. It does not check for a missing confounder, and it does not mean the claim is true.

#### Failure 3: The slices disagree about the winner

| Made-up | Easy | Hard |
| --- | --- | --- |
| Method A | 90% | 40% |
| Method B | 80% | 60% |

| Common mix | A | B | Ahead |
| --- | --- | --- | --- |
| 80% easy | 80% | 76% | A |
| 20% easy | 50% | 64% | B |

Here the choice of mix decides the winner. Report the slices separately: A did better on easy cases and B on hard ones.

#### Failure 4: Empty or tiny slices

If one method never treated a hard case, you have no hard-case rate to use. If it treated only two, the rate is very shaky, and a large weight would magnify that shakiness.

#### Limits of other study designs

| Approach | What it does | Where it can still fail |
| --- | --- | --- |
| Randomized trial | Chance, such as a computer draw, decides who gets which treatment | Small trials can get uneven mixes by luck; results may not carry over to very different kinds of cases |
| Natural experiment | Some outside event sorts people, somewhat like a draw | The sorting may be tied to other things that affect the outcome |
| Regression | Software fits a rule that can hold listed variables fixed | Unrecorded confounders remain; a poorly chosen rule can also mislead |

This unit assumes the slicing variable really is a confounder. Harder cases, where you must decide whether to split at all, come next.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Two repair shops (made up)
>
| Job type | Shop R fixed first time | Shop S fixed first time |
| --- | --- | --- |
| Simple | 45 of 50 | 135 of 150 |
| Complex | 90 of 150 | 30 of 50 |
>
> Shop S advertises a much higher overall success rate. Calculate the raw rates and the adjusted rates, using all jobs as the common mix. Is the advertisement's suggestion that S does better work supported?

> [!check]- Answer & Why  
> **Raw:** R = 135 of 200 = 67.5%. S = 165 of 200 = 82.5%. The gap is 15 points.
>
> **Common mix:** simple = 200 of 400 and complex = 200 of 400, so each weight is 0.5.
>
> **Adjusted:** R = (90 × 0.5) + (60 × 0.5) = 75%. S = (90 × 0.5) + (60 × 0.5) = 75%.
>
> The suggestion is **not supported**. The whole raw gap came from S taking more simple jobs. Adjustment can flip a gap, shrink it, enlarge it or, as here, remove it.

> [!question] Problem 2: Transfer (made up)  
> A headline says: "New seed raises harvests." The study covered 40,000 farms. Farmers chose their own seed. After adjusting for farm size, 72% of new-seed farms and 60% of old-seed farms had a good harvest, with p < 0.05.
>
> Is the causal claim justified? Name one specific rival explanation and one study that would test the claim better.

> [!check]- Answer & Why  
> **Not on this evidence.** Adjustment dealt with farm size only.
>
> **One rival:** soil quality. It could affect who buys the new seed and how good the harvest is. [Inference] If farmers with better soil chose the new seed more often, the 12-point gap overstates the seed's effect. If farmers with poorer soil chose it more often, the gap would understate it. The summary does not say which happened.
>
> **What does not help:** the 40,000 farms and the p-value do not show that the two groups were alike.
>
> **Better study:** let a random draw decide which farms or plots get the new seed, then compare harvests.

### Retention Anchors

**Decision triggers**

- "Group A did better overall" → ask what mix of cases each group faced.
- "After adjusting for…" → read the list, then name something important that is missing from it.

**The procedure:** slice rates → one common mix → weighted average for each group → compare.

**What must stay true**

- Every group gets the **same weights**.
- Weights count **cases**, not successes.
- If one group wins every slice, it wins under any common mix.

**Common error traps**

- Comparing rates that still use each group's own mix.
- Thinking adjustment handles things nobody recorded.
- Treating a large study or a small p-value as proof of a fair comparison.

**One sentence to keep:** give both groups the same mix, then compare, and remember that you have evened out only what you measured.

## Split or Pool? The Arrows Decide

## Split or Pool? The Arrows Decide

**Two things to bring with you**

- **The Kidney Stone Table That Flips (ch02.it04):** a treatment can win inside every slice yet lose when the slices are pooled (added together), because the two treatments got different mixes of easy and hard cases.
- **Arrow Sketches (ch01.it04):** an arrow from X to Y claims that wiggling X would shift Y.

### Advance Organizer

You have seen splitting rescue a comparison. A tempting habit follows: *"Always split. The more things you hold fixed, the better."* That habit can erase a real effect.

| You can already | This unit adds |
| --- | --- |
| Spot a **confounder** (a shared cause of treatment and outcome) | Spot a third thing that the treatment itself changes |
| Compare within slices | Decide **whether** to slice at all |

Throughout, the **treatment** is the thing whose effect we want to know, and the **outcome** is the result we care about.

> [!question] Entry Prediction  
> *This study is invented.* 700 people with sprained ankles are randomly assigned, 350 to Drug A and 350 to Drug B. After one week, a nurse records whether the swelling has gone. After one month, she records who has recovered.
>
| Recovered at one month | Drug A | Drug B |
| --- | --- | --- |
| Swelling gone at week 1 | 81 of 87 (93%) | 234 of 270 (87%) |
| Still swollen at week 1 | 192 of 263 (73%) | 55 of 80 (69%) |
| **Everyone** | **273 of 350 (78%)** | **289 of 350 (83%)** |
>
> A friend sprains an ankle. Which drug do you pick, and which rows did you use?

> [!check]- Answer & Why  
> **Drug B, using the "Everyone" row.** A wins in both slices, but B gets far more people to "swelling gone": 270 of 350, against 87 of 350. That is a result of taking B. If you compare only people with the same swelling, you throw that benefit away.
>
> If you picked A, you made a sensible move from the kidney stone unit. The next section shows why it fails here.

### Intuition to Formalism

#### Concrete: one table, two studies

Those numbers are the kidney stone numbers with new labels.

| Success or recovery | A | B |
| --- | --- | --- |
| Slice 1: **small stone** / **swelling gone** | 93% | 87% |
| Slice 2: **large stone** / **still swollen** | 73% | 69% |
| Everyone | 78% | 83% |

In the real kidney study (Charig and colleagues, 1986), A was open surgery and B removed stones through a small puncture. Doctors did not flip coins. Stone size helped decide which treatment a patient got.

In the ankle study, a random draw decided the drug. Swelling was measured *afterwards*.

#### Representational: draw the arrows

```mermaid
flowchart TB
    subgraph K["Kidney study: size comes before treatment"]
        S["Stone size"] --> T["Treatment chosen"]
        S --> O["Success"]
        T --> O
    end
    subgraph N["Ankle study: swelling comes after treatment"]
        R["Random draw"] --> D["Drug taken"]
        D --> W["Swelling at week 1"]
        W --> V["Recovery at month 1"]
        D --> V
    end
```

The top picture is the **fork** you know: stone size points into both treatment and success.

The bottom picture contains something new. A **chain** is three things in a row, where the first shifts the second and the second shifts the third: drug → swelling → recovery. The middle link is called a **mediator**. It is one of the routes by which the treatment does its work.

(The extra arrow from drug straight to recovery allows for other routes.)

#### What each analysis does

**Kidney study: split.** A got more of the large, difficult stones. To be fair, give both treatments the same mix. All 700 patients include 357 small stones and 343 large ones.

$$
\text{A: }\frac{357 \times 0.931 + 343 \times 0.730}{700} \approx 0.83 \qquad \text{B: }\frac{357 \times 0.867 + 343 \times 0.688}{700} \approx 0.78
$$

The adjusted rates favour **A by about 5 percentage points**. This assumes stone size is the only shared cause.

**Ankle study: pool.** The random draw already made the two drug groups alike at the start, apart from luck. The pooled rates favour **B by about 5 percentage points**.

Running the same adjustment here would ask, "How would A and B compare if the same share of each group lost their swelling?" But changing that share is much of what B does.

Holding fixed a mediator, and so removing part of the effect you wanted to measure, is called **over-adjustment**.

#### Abstract: the invariant rule

Here X is the treatment, Y is the outcome, and Z is the third thing.

| Shape | Arrows | Z is a | To get the whole effect of X on Y |
| --- | --- | --- | --- |
| Fork | $X \leftarrow Z \rightarrow Y$ | confounder | **Hold Z fixed** |
| Chain | $X \rightarrow Z \rightarrow Y$ | mediator | **Do not hold Z fixed** |

**Choosing what to hold fixed from the diagram** takes four steps:

1. State the question: "If we changed X, how much would Y change, by all routes together?"
2. Draw the arrows using knowledge of how the study happened. Do this before looking for the answer you like.
3. For each third thing, ask: does it help cause the treatment, or does the treatment help cause it?
4. Ask which shared causes were never recorded.

#### Worked example: does tutoring raise maths scores?

A school offers after-school tutoring and records last year's score, homework completed this year, and this year's final score. Teachers mostly send struggling students.

| Step | Decision | Why |
| --- | --- | --- |
| 1. Question | Would tutoring a student change their final score? | This fixes X (tutoring) and Y (final score). |
| 2. Last year's score | Last year's score → tutoring, and → final score. **Hold it fixed.** | It existed before tutoring and helped decide who got it. Otherwise tutored students start behind. |
| 3. Homework this year | Tutoring → homework → final score. **Leave it alone.** | If tutoring gets students doing homework, that gain is part of what tutoring achieved. |
| 4. What is missing? | Support at home was not recorded. | It could affect both joining and scores, so some confounding may be left over. |

**Conclusion:** compare tutored and untutored students who had similar scores last year. Do not also match them on homework. Report the result with the home-support caveat.

#### Your turn: a partly finished example

An exercise class aims to prevent falls in older adults. Doctors mostly refer people who are already frail. The study records frailty before the class, leg strength after three months, and falls over the next year.

- **Question:** would taking the class change a person's chance of falling?
- **Frailty:** frailty → joining the class, and frailty → falls. Hold it fixed.
- **Leg strength:** *yours to do.*

> [!question] Faded Example  
> (a) Draw the arrows for leg strength and decide whether to hold it fixed. (b) Without any split, would the class tend to look better or worse than it is?

> [!check]- Answer & Why  
> (a) Class → leg strength → falls. It is a mediator, so **leave it alone**. Building strength is a likely way the class prevents falls.
>
> (b) **Worse.** The class group starts out frailer, so it would tend to fall more even with no class. This bias could hide a benefit or even make the class look harmful. It is confounding by indication: the people who need help more are the ones who get it.

### First-Principles Mechanism & Misconceptions

#### Why the direction of one arrow matters

Holding Z fixed means comparing only people who are alike on Z.

- In a **fork**, a difference in Z is a head start or handicap that the treatment did not create. Removing it makes the comparison fairer.
- In a **chain**, a difference in Z is something the treatment produced. Removing it removes part of the result.

The table cannot tell you which case you are in. That information comes from outside the numbers: what happened first, how treatment was decided, and what is known about how things work.

#### Misconception 1: "Controlling for more variables always gets closer to the truth"

> [!question] Predict  
> Two drugs are randomly assigned, 400 people each. On either drug, 90% of people whose swelling goes recover, and 70% of those still swollen recover. Swelling goes in 100 people on A and 300 on B. What do the slices say, and what does the pooled comparison say?

> [!check]- Answer & Why  
> **Refute.** The slices show no difference at all: 90% against 90%, and 70% against 70%.
>
> Pooled, A has $90 + 210 = 300$ recoveries out of 400, which is **75%**. B has $270 + 70 = 340$ out of 400, which is **85%**. Splitting hid a 10 percentage-point benefit.
>
> **Repair.** Add a variable to the split only when the diagram gives a reason. "We controlled for 20 things" is a reason to ask *which* 20.

#### Misconception 2: "When results reverse, the split answer is the right one"

A reversal (Simpson's paradox) only tells you that the two analyses disagree. It does not pick a winner. The split answer suits the kidney diagram, and the pooled answer suits the ankle diagram.

Do not read the ankle slices as "A's effect by other routes" either. The random draw made the *whole drug groups* alike. It did not make "swelling gone on A" and "swelling gone on B" alike. The 87 who improved on A might be unusually fast healers.

#### Misconception 3: "A clear pattern from lots of data settles it"

> [!question] Predict  
> The kidney study is repeated with 70,000 patients, chosen for treatment in the same way, with the same percentages. Is the pooled answer now trustworthy?

> [!check]- Answer & Why  
> **No.** More patients reduce the wobble due to luck. They leave the arrow from stone size to treatment exactly where it was. You get the same misleading answer, more steadily.
>
> The same goes for "correlation shows causation": the pooled gap is a real association, and it still points the wrong way as a guide to treatment. You may also see the stamp "p < 0.05" in study summaries. It concerns how surprising a result would be if only luck were at work. It cannot tell you which way the arrows point, and it does not make a causal claim true.

#### Boundary conditions

| Study design or tool | What it can do | Where it stops |
| --- | --- | --- |
| **Randomised controlled trial (RCT):** chance assigns the treatment | Removes the arrows from patients' traits into treatment | Small trials can be unbalanced by luck. Splitting on anything measured *after* assignment can spoil the fair comparison. |
| **Natural experiment:** an outside event decides treatment, such as a pharmacy running out of Drug A for a month | Can act somewhat like a random draw | Fails if the groups differ anyway, or if the event affects recovery by another route |
| **Regression:** a formula often used to hold several variables fixed at once | Handles many variables together | It does not know a confounder from a mediator. The person choosing the variables must. |

Three more limits:

- **Timing:** swelling *before* the drug and swelling *after* it are separate points on a time-unrolled diagram. The earlier one may be a confounder. The later one may be a mediator.
- **Missing causes:** if an unrecorded shared cause remains, both the pooled and split answers can be wrong.
- **Luck:** this unit tells you which comparison to look at, not how sure to be of its size.

### Contrasting Cases

| Case | Third thing | Arrows | What to do |
| --- | --- | --- | --- |
| Daily vitamin users catch fewer colds | Health habits before starting vitamins | Habits → vitamins; habits → colds | **Split.** This is a confounder, here a case of healthy-user bias. |
| Randomised trial of a walking app and blood pressure | Daily steps during the trial | App → steps → pressure | **Do not split.** This is a mediator. |
| Same app trial | Daily steps *before* the trial | Steps before → pressure; no arrow into the random assignment | Not a confounder. Splitting is not needed to remove bias, though it can help when luck left the groups uneven. |
| **Non-example:** randomised ankle trial | Patient's age | Age → recovery only | Neither fork nor chain. Age matters to recovery but did not decide the drug, and the drug cannot change it. |

"It affects the outcome" is therefore not enough to make something a confounder.

### Exit Check

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> In two sentences, explain why you split on a confounder but not on a mediator.

> [!check]- Answer & Why  
> A confounder creates differences between treatment groups that the treatment did not cause, so splitting removes an unfair advantage or handicap. A mediator carries part of the treatment's effect, so splitting removes some of what you are trying to measure.

> [!question] 2. Same table, two stories
>
| Passed the exam | Reading app | No app |
| --- | --- | --- |
| Reads daily | 120 of 150 (80%) | 40 of 50 (80%) |
| Does not read daily | 30 of 50 (60%) | 90 of 150 (60%) |
| Everyone | 150 of 200 (75%) | 130 of 200 (65%) |
>
> **Story P:** the app was randomly assigned, and daily reading was recorded mid-term. **Story Q:** daily reading was recorded before term, and teachers mostly gave the app to daily readers. What did the app do in each? Assume no other shared causes and ignore luck.

> [!check]- Answer & Why  
> **P:** the app raised the pass rate by **10 percentage points**. Reading is a mediator (app → reading → passing), so pool. More app users became daily readers.
>
> **Q:** the app did **nothing** detectable. Reading is a confounder (reading → getting the app, and reading → passing), so split. The whole 10-point gap came from the unequal mix.

> [!question] 3. New headline  
> A report compares people who cycle to work with people who do not:
>
> - Raw comparison: cyclists take 3 fewer sick days a year.
> - Holding fixed health before they started cycling: 1 fewer.
> - Also holding fixed current fitness: 0 fewer.
>
> Headline: *"Once you account for everything, cycling does nothing."* Do you accept it?

> [!check]- Answer & Why  
> **No.** Earlier health can affect both who takes up cycling and how often they are sick, so hold it fixed. Current fitness is plausibly a route: cycling → fitness → fewer sick days. Holding it fixed is likely over-adjustment.
>
> Of the three figures, **1 fewer day** best fits the question. It is still not proof. Unrecorded shared causes, such as the type of job, could make it too large or too small.

> [!question] 4. Link back to arrow sketches  
> A pill is mostly prescribed to people with high blood pressure. A study records pressure before the prescription, pressure three months later, and heart attacks over five years. Sketch the arrows. Which pressure reading do you hold fixed? How would the raw comparison mislead?

> [!check]- Answer & Why  
> Pressure before → pill, and pressure before → heart attack. Pill → pressure later → heart attack. Pressure before also affects pressure later.
>
> **Hold the earlier reading fixed, not the later one.** The raw comparison would tend to make the pill look worse than it is, because pill takers started at higher risk (confounding by indication).

### Retention Anchors

**Primitives**

- **Chain:** X → Z → Y. The middle thing Z is a **mediator**.
- **Over-adjustment:** holding fixed something that carries the effect you want.
- **Choosing what to hold fixed:** state the question, draw the arrows, then choose.

**Causal edges**

- $Z \rightarrow X$ and $Z \rightarrow Y$: split on Z.
- $X \rightarrow Z \rightarrow Y$: do not split on Z when you want the whole effect.
- Same quantity before and after treatment: treat them as two separate points in time.

**Refuted**

- "More controls are always better." A badly chosen control can erase a real effect.
- "The split answer always wins a reversal." The diagram decides.
- "A bigger study or p < 0.05 settles causation." Neither one fixes wrong arrows.

**One line to keep:** *If the third thing helped choose the treatment and affects the outcome, split. If the treatment changed it on the way to the outcome, don't.*

## Chapter 2 Synthesis: Confounding: The Third Thing Behind the Pattern

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    P["Pattern: X and Y move together"] --> Q{"Where does the third thing Z sit?"}

    Q -->|"Z pushes X and Y"| F["Fork: Z is a confounder"]
    Q -->|"X changes Z, Z changes Y"| C["Chain: Z is a mediator"]

    H["Healthy-user bias:<br/>likely to do well, so chooses treatment"] --> F
    I["Confounding by indication:<br/>high risk, so gets treatment"] --> F

    F --> B["Built-in gap between groups"]
    B --> D["Effect inflated, masked or flipped"]
    B --> M["Unequal case mix"]
    M --> S["Simpson's paradox:<br/>slices and total point opposite ways"]

    F -->|"Z was measured"| ST["Split into strata:<br/>compare like with like"]
    ST --> W["Apply one common mix<br/>to both groups"]
    W --> L["Fair only for what was measured"]
    F -->|"Z was not measured"| L

    R["Random assignment"] -->|"stops Z from choosing the group"| A["Fair comparison as assigned,<br/>apart from chance"]

    C -->|"Split on Z while seeking the whole effect"| O["Over-adjustment:<br/>part of the effect is removed"]
    C -->|"Leave Z unsplit"| T["Whole effect stays in the comparison"]
```

### Side-by-Side Discrimination Table

| Confusable pair | First concept: use or recognize when | Second concept: use or recognize when | Test that separates them | Failure if confused |
| --- | --- | --- | --- | --- |
| **Confounder vs. mediator** | Z affects who gets X and separately affects Y | X changes Z, and Z then changes Y | Did X have a hand in this value of Z? | Leaving bias in, or removing part of the real effect |
| **Confounder vs. any other variable** | Z is tied to both group membership and the outcome through its own causes | Z relates to only one side, or to neither | Can you argue both arrows, not just one? | Controlling for long lists while missing what matters |
| **Healthy-user bias vs. confounding by indication** | People better placed to do well choose the treatment | People at higher risk are given the treatment | Who tends to get it: the better-off or the worse-off? | Guessing the direction of bias backwards |
| **Bias vs. chance** | The groups differ in a systematic way | A gap appears from the luck of who landed where | Would the same design at a much larger size still lean the same way? | Trusting a huge, precise and wrong number |
| **Stratifying vs. standardizing** | You want to see the comparison within each kind of case | You want one fair overall figure per group | Do you need separate verdicts or one summary? | Averaging each group over its own mix, which restores the imbalance |
| **Split vs. pooled answer** | Z is a confounder: use the split (or standardized) comparison | Z is a mediator and you want the total effect: use the pooled comparison, provided nothing else confounds it | What do the arrows say? The numbers alone cannot tell you | Picking whichever answer you liked first |
| **Statistical adjustment vs. random assignment** | Treatment was not assigned by you, and the confounders are recorded | You can assign treatment by chance | Who or what decided the groups? | Treating "we controlled for it" as equal to randomizing |

### Interleaved Practice Set

> [!question] Problem 1: Two couriers  
> A shop compares two couriers. Route length was fixed before a courier was picked.
>
| Route | Courier A on time | Courier B on time |
| --- | --- | --- |
| Short | 180 of 200 | 680 of 800 |
| Long | 480 of 800 | 100 of 200 |
>
> The manager says, "B is on time more often overall, so B is better." Check the claim and give one fair overall rate for each courier.

> [!check]- Answer & Why
>
|  | Courier A | Courier B |
| --- | --- | --- |
| Short | 90% | 85% |
| Long | 60% | 50% |
| Total | 660/1000 = 66% | 780/1000 = 78% |
>
> A wins in **both** slices, yet B wins the total: Simpson's paradox. A was handed mostly long routes, which are harder to finish on time.
>
> Common mix: there are 1,000 short and 1,000 long routes altogether, so each gets weight 0.5.
>
> - A: $0.5(90) + 0.5(60) = 75\%$
> - B: $0.5(85) + 0.5(50) = 67.5\%$
>
> With the same mix, A is ahead by 7.5 points. Route length is a confounder, so use the adjusted figures. Weather, traffic and time of day remain unchecked.

> [!question] Problem 2: Standing desks  
> In an office survey, standing-desk users report back pain 6 percentage points **more** often than other staff. Desks are mostly handed out to people who ask for them.
>
> 1. Name the likely bias and its direction.
> 2. Suppose a careful study showed that desk users would have had a rate 10 points higher than the others even without desks. What is the real effect?

> [!check]- Answer & Why
>
> 1. **Confounding by indication.** People with existing back trouble are more likely to ask for a desk and more likely to report pain later. This pushes toward the desks looking harmful, so it works against any real benefit.
> 2. $\text{raw gap} = \text{real effect} + \text{built-in gap}$, so $+6 = \text{effect} + 10$, and the effect is $-4$ points.
>
> The desks would be *reducing* pain even though users report more of it: the confounder flipped the sign. In real work the built-in gap is rarely handed to you, so without it you can usually argue only the direction of the bias.

> [!question] Problem 3: The study app  
> Students choose whether to use a study app. Those with strong earlier grades sign up more often. The app makes students answer more practice questions, which may raise exam scores. You want the app's **whole** effect on scores. An analyst proposes holding fixed both earlier grades and the number of practice questions answered during the term. What do you keep?

> [!check]- Answer & Why
>
> - **Earlier grades: split.** They existed before the app, affect sign-up and affect scores. They form a fork.
> - **Practice questions during the term: do not split.** App → practice → score is a chain. Comparing students with equal practice removes the route through which the app may work.
>
> Practice habits measured **before** sign-up would be a different variable in time, and a candidate to split on. Even after splitting on grades, motivation could still drive both sign-up and scores.

> [!question] Problem 4: Gym members and sick days  
> Smoking status was recorded **before** anyone joined the gym. The table counts people with five or more sick days in the following year.
>
|  | Members | Non-members |
| --- | --- | --- |
| Non-smokers | 80 of 800 | 40 of 400 |
| Smokers | 40 of 200 | 120 of 600 |
>
> What explains the overall gap? Does this show the gym does nothing? What changes if smoking had been recorded a year **after** joining?

> [!check]- Answer & Why  
> Totals: members 120/1000 = 12%, non-members 160/1000 = 16%. Inside the slices the rates match: 10% vs. 10% for non-smokers, 20% vs. 20% for smokers. The 4-point gap comes from case mix, since smokers make up 20% of members and 60% of non-members.
>
> This does **not** prove the gym does nothing. These data show no gap once smoking is held level, but another confounder could be hiding a benefit or a harm, and sick days are only one outcome.
>
> If smoking were recorded after joining, the gym might have helped some members quit. Smoking could then be a mediator, and splitting on it could erase a real effect.

### Novel Transfer Challenge

> [!question] The help desk that "should drop its senior staff"  
> A help desk labels each ticket routine or complex **at intake**, then a dispatcher sends it to a senior or junior agent. The measure is "resolved within one day".
>
| Ticket type | Senior | Junior |
| --- | --- | --- |
| Routine | 95 of 100 | 810 of 900 |
| Complex | 540 of 900 | 45 of 100 |
>
> A dashboard shows juniors far ahead. It also offers to "control for the number of follow-up messages", because seniors tend to need fewer of them.
>
> 1. Which way does the raw comparison mislead, and why?
> 2. Compute a fair overall rate for each group.
> 3. Should you hold follow-up messages fixed?
> 4. The team agrees to assign tickets by coin flip, but dispatchers may override it. How should the results be compared?

> [!check]- Answer & Why  
> **1. Direction.** Totals are 635/1000 = 63.5% for seniors and 855/1000 = 85.5% for juniors. Seniors get the hard tickets, which is confounding by indication in a new setting. It makes seniors look worse, and here it flips the result: seniors lead in both slices (95% vs. 90%, 60% vs. 45%).
>
> **2. Common mix.** There are 1,000 routine and 1,000 complex tickets, so each gets weight 0.5.
>
> - Senior: $0.5(95) + 0.5(60) = 77.5\%$
> - Junior: $0.5(90) + 0.5(45) = 67.5\%$
>
> Seniors are ahead by 10 points on this measure.
>
> **3. Follow-ups.** No, if you want the whole effect of who handles the ticket. Agent level → follow-ups → resolution time is a plausible chain, and asking better questions the first time may be part of what seniority does.
>
> **4. Trial.** Compare tickets by the group the **coin assigned**, including overridden ones. Regrouping by who actually handled them lets the dispatcher's judgment back in, and with it the confounding. The as-assigned result answers "what does following the coin's assignment do?", so heavy overriding can shrink the gap. Report the override rate alongside it.
>
> **Still open.** "Routine or complex" is coarse, so hard cases may still cluster with seniors within a slice. A one-day resolution rate also says nothing about whether the fix lasted.


# Selection Bias: Who Made It Into the Data

## The Planes That Came Back

## The Planes That Came Back

### Advance Organizer

In the confounding lessons, every case was in your table, but the groups you compared differed in some other way. This chapter asks an earlier question: **who got into the table at all?**

*Refresher:* in *Breakfast and Grades*, one rival story behind a link was filtered data, and this unit opens up that rival.

You will learn to spot a study where the visible numbers are correct but the conclusion is wrong, because the cases that would change it are not there.

---

**The scene.** It is the Second World War. Bombers fly out, and some return full of holes. Armor is heavy, so you can protect only one area. In the schematic below, the **wings** and **fuselage** (the plane's main body) carry many holes, while the **engines** carry few.

<!-- tapestry-visual:start id=ch03.it01.v1 -->
> [!info]- Visual Pending (`ch03.it01.v1` — failed)
> *Schematic, not real data: we can count holes only on planes that made it home.*
> Run `loom weave visuals reasoning_01_statistical_thinking_causal_inference` to retry rendering. (Visual render timed out after 240.0s)
<!-- tapestry-visual:end id=ch03.it01.v1 -->

> [!question] Entry Prediction  
> Where would you put the armor: wings, fuselage, or engines? Write down your choice and one sentence of reasoning before reading on.

> [!check]- Answer & Why  
> The **engines** are the best candidate. A hole you can see is a hit that a plane *survived*. If engines get hit about as often as their size suggests but rarely show holes among returners, the engine-hit planes are probably the ones that did not come home. The word "if" matters, and the sections below show why.

*History note:* the statistician Abraham Wald did write wartime memos on estimating aircraft vulnerability from damage on surviving planes. The dramatic argument with military officers, as often retold, is much less well documented. The numbers below are invented for teaching.

---

### Intuition to Formalism (Concreteness Fading)

#### 1. Concrete: count the planes

Suppose 200 planes are each hit exactly once. The mechanics on the ground can inspect only the 160 that return.

| Where hit | Holes seen on returners | Share of the 160 returners |
| --- | --- | --- |
| Engine | 16 | 10% |
| Fuselage | 72 | 45% |
| Wings | 72 | 45% |

Now pretend we could also see the 40 lost planes:

| Where hit | Returned | Lost | All hit |
| --- | --- | --- | --- |
| Engine | 16 | 24 | 40 |
| Fuselage | 72 | 8 | 80 |
| Wings | 72 | 8 | 80 |
| **All** | **160** | **40** | **200** |

Read the engine row two ways:

- **Of those that returned**, how many were hit in the engine? $16$ of $160$, which is **10%** (a column proportion).
- **Of those hit in the engine**, how many were lost? $24$ of $40$, which is **60%** (a row proportion).

For fuselage and wings, only $8$ of $80$ were lost, which is **10%**. An engine hit is 6 times as likely to bring a plane down, a gap of 50 percentage points. The most dangerous hit is the one you see least.

#### 2. Representational: the same evidence, two different worlds

Here is a second invented world. It also sends out 200 hit planes and gets back exactly the same 16, 72 and 72.

| Where hit (World B) | Returned | Lost | All hit | Share lost |
| --- | --- | --- | --- | --- |
| Engine | 16 | 4 | 20 | 20% |
| Fuselage | 72 | 18 | 90 | 20% |
| Wings | 72 | 18 | 90 | 20% |

In World B, engines are simply **hit less often**, and every hit is equally dangerous. Extra engine armor has no special value there.

So the returners alone **cannot tell World A from World B**. You need information from outside them: records of the lost planes, or a sound reason to know how often each area gets hit. If engines make up about a fifth of what enemy fire can strike, you expect about 40 engine hits in 200, which points to World A.

#### 3. Abstract: the rule

Here is the sorting that happened in World A. This picture follows cases; it is not a causal diagram.

```mermaid
flowchart LR
    A["All cases<br/>200 hit planes<br/>Engine hits: 40 (20%)"] --> F{"Selection filter<br/>Did it get home?"}
    F -->|"Yes: 160"| S["In the data<br/>Engine hits: 16 (10%)"]
    F -->|"No: 40"| M["Missing from the data<br/>Engine hits: 24 (60%)"]
```

Three names for what you just saw:

- A **selection filter** is whatever decides which cases end up in your data. Here it is "got home."
- **Survivorship bias** is the error from studying only the cases that lasted, as if they were all the cases.
- **Missing but crucial cases** are absent cases that could change your conclusion if you saw them. Here they are the lost planes.

For each kind of case:

$$
\text{number seen} = \text{number that existed} \times \text{share that passes the filter}
$$

For engine hits in World A, $16 = 40 \times 0.40$. You can rearrange this to recover what existed, $16 \div 0.40 = 40$, but **only if you know the passing share**.

> **Invariant:** the mix you see matches the mix that existed when every kind of case passes the filter at the same share. When the shares differ, the visible mix is tilted toward the kinds that pass more easily.

**Your three-question check:**

1. **Filter:** what did a case have to do to show up here?
2. **Missing:** which cases failed to do that?
3. **Tilt:** are those cases different on the thing being claimed? Would adding them shrink, hide, or flip the pattern?

---

### Worked Example, then Your Turn

#### Worked example: the fund advertisement

An invented company started 100 investment funds ten years ago. It advertises: "Our funds gain 8% a year on average." The 60 funds still open did average 8%. The other 40 were closed, and had averaged 1%. Each fund counts equally.

| Step | What we do | Why |
| --- | --- | --- |
| 1. Filter | "Still open today" | Only open funds appear in the advertisement |
| 2. Missing | The 40 closed funds | They were started too, and a buyer could have picked one |
| 3. Link | Weak funds are more likely to be closed | So passing the filter is tied to the gain being measured |
| 4. Restore | $(60 \times 8 + 40 \times 1) \div 100 = 5.2$ | A weighted average puts every fund back |
| 5. Verdict | 8% overstates it by 2.8 percentage points | The filter **inflated** the result |

The 8% is a true description of the funds *still open*. It is a poor guide to what happened to a fund *someone started with*.

#### Faded example: the bold café

A blog studies cafés still open after three years and finds that bold, unusual menus go with higher profit. It concludes: "Go bold to earn more." Invented records for all cafés that opened:

| Menu | Still open | Their average monthly profit | Closed | Their average monthly loss |
| --- | --- | --- | --- | --- |
| Bold | 30 | 6 thousand | 70 | 2 thousand |
| Plain | 80 | 3 thousand | 20 | 2 thousand |

**Done for you:** the filter is "still open after three years." Among those cafés, bold earns 6 and plain earns 3.

> [!question] Your turn  
> Find the average monthly result for **all** bold cafés and **all** plain cafés. What did the filter do to the comparison?

> [!check]- Answer & Why  
> **Bold:** $30 \times 6 = 180$ gained and $70 \times 2 = 140$ lost, so $(180 - 140) \div 100 = 0.4$ thousand.
>
> **Plain:** $80 \times 3 = 240$ gained and $20 \times 2 = 40$ lost, so $(240 - 40) \div 100 = 2$ thousand.
>
> The filter **flipped** the comparison. Bold cafés that lasted did very well, but far more bold cafés failed. Even the full table does not prove the menu *caused* the gap, because owners who choose bold menus may differ in other ways (confounding).

---

### First-Principles Mechanism & Misconceptions

**Why it happens.** A filter removes cases before you count. If removal is connected to what you are studying, it takes more of one kind than another. Every calculation afterward can be flawless and still describe the wrong mix.

**Why the tools from Simpson's paradox are not enough.** There, all the cases were present, so you could slice them or use a common case mix. Here, some rows are absent. Slicing the returners by crew, route, or weather does not bring back a lost plane.

**When a filter does *not* mislead:**

- **Loss unrelated to the question.** If a spill ruins every tenth sheet in a well-shuffled stack, you have less data but no reason to expect a tilt.
- **A claim only about the survivors.** "Funds open today averaged 8%" is a sound descriptive claim. Trouble starts when it is stretched to "starting a fund with us earns 8%."

#### Misconception 1: "The cases I can see fairly represent all cases"

> [!question] Predict  
> You interview 50 people who are over 90. Many say they ate whatever they liked. Does this show that diet does not affect reaching 90?

> [!check]- Answer & Why  
> **Refute:** no. Everyone interviewed passed the filter "lived past 90." You have not seen how many people ate the same way and died earlier.
>
> **Repair:** follow people from a younger age, including those who die, and compare the *share reaching 90* across eating habits. That comparison would still need checking for confounders.

#### Misconception 2: "Enough data will wash the bias out"

> [!question] Predict  
> You collect ten times as many returning planes, with the same filter. What happens to the 10% engine share?

> [!check]- Answer & Why  
> **Refute:** you would expect counts near 160, 720 and 720. The engine share is still $160 \div 1{,}600 = 10\%$.
>
> **Repair:** more data makes chance wobbles smaller, so you become steadier about the returners' mix. It does nothing to add the lost planes. You must change **who gets counted**, not just how many.

---

### Contrasting Cases

|  | Old houses | "Habits of famous authors" | Spilled coffee (non-example) |
| --- | --- | --- | --- |
| **Claim** | Builders used to do better work | Rising at 5 a.m. makes you successful | Average order size from the slips |
| **Filter** | Still standing | Became famous | Slip was not soaked in a shuffled stack |
| **Missing** | Houses that fell or were torn down | Early risers who never became famous | A random set of slips |
| **Linked to the claim?** | Yes: sturdy houses last longer | Cannot tell without them | No |
| **Verdict** | Old quality is likely overstated | No comparison, so no support | No tilt expected |

The first two do not prove the claims false. Old builders might have been better, and rising early might help. The filtered evidence just cannot show it.

---

### Exit Check (Unassisted Production)

Answer each without looking back.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why an area with few holes on returning planes might be the most dangerous place to be hit. State the condition needed for that conclusion.

> [!check]- Answer & Why  
> Holes on returners record only survived hits. A deadly hit removes the plane from the data, so that area looks rarely hit among survivors. The conclusion requires a reason to believe the area is in fact hit often enough, because an area that is rarely hit would also show few holes.

> [!question] 2. Discrimination  
> Which reports are likely to be tilted by a filter, and which of them is survivorship bias?
>
> **A.** "Most restaurants open for 20 years never advertised, so advertising is unnecessary."  
> **B.** "Of all building requests filed last year, approved and refused, 70% were approved."  
> **C.** "The receipt printer failed during the lunch rush. From the remaining receipts, here is the day's average purchase."

> [!check]- Answer & Why  
> **A** is survivorship bias: only restaurants that lasted are counted, and the ones that closed without advertising are crucial.
>
> **B** shows no filter problem for this claim, because both outcomes are counted and the claim is about last year's requests.
>
> **C** has a filter that is likely to tilt the average if lunch purchases differ from others. It is not about which cases lasted, so "selection filter" is the better name. Missing data matters because of *how* it went missing.

> [!question] 3. Novel transfer  
> After a new bike helmet law, a hospital ward admits 50 cyclists with head injuries, up from 30 the year before. A headline says: "Helmet law causes more head injuries." Name the filter, the missing cases, the possible tilt, and the records you would want.

> [!check]- Answer & Why  
> **Filter:** the cyclist reached the ward alive. **Missing:** those who died at the scene. **Possible tilt:** if helmets turn some deaths into treatable injuries, ward numbers rise *because* the law helps.
>
> One invented possibility: before the law, 30 admitted plus 40 deaths makes 70 serious cases; after it, 50 admitted plus 10 deaths makes 60. The ward count rose while total serious cases fell.
>
> **Records wanted:** deaths at the scene, and the number of riders in each year (the denominator). The ward figures alone neither prove harm nor prove benefit.

> [!question] 4. Spiral link: breakfast and grades  
> "Most students on the honor roll eat breakfast, so breakfast raises grades." What is wrong with the evidence, and what other rival stories remain even after you fix it?

> [!check]- Answer & Why  
> The filter is "made the honor roll." The missing students are everyone else. If they eat breakfast just as often, there is no link at all. "Most honor-roll students eat breakfast" also answers a different question from "what share of breakfast eaters make the honor roll?"
>
> After collecting all students, a link could still come from a common cause (for example, a settled home life), reverse causation, or coincidence. Restoring missing cases removes one rival, not all of them. A link is not yet a cause.

---

### Retention Anchors

**Primitives**

- **Selection filter:** what a case had to do to get into the data.
- **Survivorship bias:** treating those that lasted as if they were all that started.
- **Missing but crucial cases:** absent cases that could change the conclusion.

**Causal edges**

- Passing shares differ between kinds of cases → the visible mix is tilted.
- Outcome affects whether a case is recorded → a pattern can shrink, hide, flip, or appear from nowhere.
- Same visible data can fit different full worlds → you need outside information to choose.

**Refuted misconceptions**

- ✗ "What I can see is representative." ✓ First ask how it got there.
- ✗ "More data fixes it." ✓ The same filter gives the same tilt.
- ✗ "The survivors share a trait, so the trait caused success." ✓ Check how many non-survivors shared it.

**One line to carry:** *Before explaining what is there, ask who is not.*

## Two Million Replies, Wrong Winner

## Two Million Replies, Wrong Winner

### Advance Organizer

A study's numbers describe **the people who made it into the data**. Its headline is usually about **some larger group**. This chapter is about the gap between the two.

| You already know | What it asks |
| --- | --- |
| The planes that came back | Which cases are missing because they never returned? |
| Shares and rates | "57%" out of *how many*, and out of *whom*? |
| **This unit** | Who could be asked, and who chose to answer? |

A poll makes a **descriptive claim** (what share of people think X). The same gap can also damage causal claims, so the habit you build here carries over.

> [!question] Entry Prediction  
> In 1936 a magazine, the *Literary Digest*, mailed ballot cards asking Americans how they would vote for president. Millions came back, and they put the challenger, Landon, ahead of President Roosevelt.
>
> Suppose millions **more** cards had arrived, from the same mailing lists, with people deciding whether to reply in the same way. Would the forecast be (a) much closer to the truth, (b) slightly closer, or (c) about the same? Commit to one, with a reason.

> [!check]- Answer & Why  
> **(c), about the same.** A poll reports a share among repliers. Adding more repliers of the same mix makes the top and bottom of that share grow together. If you chose (a) or (b), you are in good company, and the town below shows where that intuition goes wrong.

---

### Intuition to Formalism

#### Concrete: a town with a known answer

In an invented town of 1,000,000 voters, 600,000 back **Rivera** and 400,000 back **Cole**. Rivera truly has **60%**.

A pollster mails cards to members of a shopping club. Here is the complete worked example.

| Step | Rivera | Cole | Rivera's share | Why this step matters |
| --- | --- | --- | --- | --- |
| 1. Everyone we want to know about | 600,000 | 400,000 | **60%** | This is the truth we are after. |
| 2. People on the club's list | 2,000 | 2,000 | **50%** | Only these people can be asked. Club members lean toward Cole more than the town does. |
| 3. Reply rate | 20% | 30% |  | Cole's backers are keener to answer. |
| 4. Cards returned | 400 | 600 | **40%** | Only these reach the result. |

The pollster announces that Cole wins, 60 to 40. The truth is the reverse.

Now mail **100 times** as many cards, with the same kind of list and the same reply habits:

| Cards returned | Rivera | Cole | Rivera's share |
| --- | --- | --- | --- |
| 1,000 | 400 | 600 | 40% |
| 100,000 | 40,000 | 60,000 | **40%** |

#### Name the pieces

- **Target population:** the whole group your claim is about (all 1,000,000 voters).
- **List actually sampled:** the people who had a chance to be asked (the club members). Your **sample** is whoever's answers you end up with.
- **Self-selection:** people decide for themselves whether they end up in the data. Mailing a card back is such a decision.
- **Nonresponse bias:** people who were asked and stayed silent differ, *on the thing being measured*, from people who answered, so the result leans one way.

**Bias** means a lean that pushes the same way each time you repeat the method.

> [!question] Faded Example: you finish it  
> An app company wants to know what share of **all 20,000 users** are satisfied. Only 10,000 gave an email address. On that email list, 7,000 are satisfied and 3,000 are not. Satisfied users reply at 10%, unsatisfied users at 35%.
>
> 1. What is the target population, and what is the list actually sampled?
> 2. What share of replies say "satisfied"?
> 3. How does that compare with the share on the list?
> 4. What would you expect from a list ten times as long, built and answered the same way?

> [!check]- Answer & Why
>
> 1. Target: all 20,000 users. List: the 10,000 with an email address.
> 2. Satisfied replies are $7{,}000 \times 0.10 = 700$. Unsatisfied replies are $3{,}000 \times 0.35 = 1{,}050$. The share is $700 / 1{,}750 = 40\%$.
> 3. The list is 70% satisfied, so silence and replying have moved the answer by 30 percentage points.
> 4. About 40% again. The reply habits that caused the lean are unchanged.
>
> We still don't know how satisfied the other 10,000 users (no email) are. That is a second, separate gap.

---

### Back to 1936

The magazine sent ten million ballots and got almost 2.4 million back, then predicted Landon would win with 54 percent. In fact Roosevelt obtained 61 percent of the vote. [stat.columbia.edu](https://statmodeling.stat.columbia.edu/2021/07/16/literary-digest/)[farwestresearch](http://www.farwestresearch.com/staff/dl/lusinchi-ssh-36(1)-2012.pdf)

The diagram below uses Roosevelt's share counting **only Roosevelt and Landon votes**, so the three figures can be compared fairly.

**Three nested groups (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" aria-label="Nested boxes showing all voters, the mailing list inside them, and the replies inside the list, with Roosevelt's share falling at each level">  
<title>Three nested groups (svg_diagram)</title>  
<rect x="10" y="10" width="620" height="310" rx="8" fill="currentColor" fill-opacity="0.03" stroke="currentColor" />  
<text x="26" y="36" font-size="15" fill="currentColor">Target population: all voters</text>  
<text x="26" y="58" font-size="15" font-weight="bold" fill="currentColor">Roosevelt 62.5%</text>  
<rect x="40" y="75" width="560" height="228" rx="8" fill="currentColor" fill-opacity="0.05" stroke="currentColor" />  
<text x="56" y="101" font-size="15" fill="currentColor">List actually sampled: about 10 million mailed</text>  
<text x="56" y="123" font-size="15" font-weight="bold" fill="currentColor">Roosevelt 56.6% (estimate)</text>  
<rect x="60" y="145" width="300" height="138" rx="8" fill="currentColor" fill-opacity="0.12" stroke="currentColor" stroke-width="2" />  
<text x="76" y="175" font-size="15" fill="currentColor">Replied: about 2.4 million</text>  
<text x="76" y="202" font-size="15" font-weight="bold" fill="currentColor">Roosevelt 42.9% (the poll)</text>  
<text x="76" y="226" font-size="15" fill="currentColor">Landon 57.1%</text>  
<text x="385" y="175" font-size="15" fill="currentColor">Did not reply</text>  
<text x="385" y="202" font-size="15" font-weight="bold" fill="currentColor">Roosevelt 60.9%</text>  
<text x="385" y="226" font-size="15" fill="currentColor">(estimate)</text>  
</svg>

*Box sizes are not to scale.*

| Step | Roosevelt's share | Points lost | Which gap |
| --- | --- | --- | --- |
| All voters | 62.5% |  |  |
| Mailing list | 56.6% | 5.9 | List differs from target |
| Replies | 42.9% | 13.7 | Repliers differ from the silent |

These estimates come from a historian's reanalysis of a May 1937 Gallup survey that asked people whether they had received and returned a ballot. Nearly one-third of Landon's supporters returned theirs, against only one-fifth of Roosevelt's. [farwestresearch](http://www.farwestresearch.com/staff/dl/lusinchi-ssh-36(1)-2012.pdf)

**A correction to the story often told.** Many textbooks say the magazine drew on phone and car owners, who were rich and backed Landon. The list did lean on those sources, but the 1937 data indicate that voters with telephones and cars backed Roosevelt as a group. The silent majority of the list did the larger damage. [farwestresearch](http://www.farwestresearch.com/staff/dl/lusinchi-ssh-36(1)-2012.pdf)

**How sure can we be?** [Inference] The split between the two gaps is a reconstruction from people's memories, months later, in an imperfect survey. Researchers disagree about how large each part was. The safer conclusion is that both gaps mattered, and that had everyone on the list replied, the magazine could have named the right winner. [farwestresearch](http://www.farwestresearch.com/staff/dl/lusinchi-ssh-36(1)-2012.pdf)

---

### First-Principles Mechanism & Misconceptions

#### Why size cannot help

$$
\text{share}=\frac{\text{Rivera replies}}{\text{all replies}}=\frac{400}{1{,}000}=\frac{400\times 100}{1{,}000\times 100}=40\%
$$

Who replies sets the **mix**. How many reply sets the **count**. A share depends on the mix.

Size does fix a different problem: **chance wobble**, the luck of which particular people you happen to get. Compare a lottery draw from the whole town (everyone has the same chance, and everyone drawn answers) with the club mailing.

| Replies | Lottery draw: Rivera usually lands in | Club mailing: Rivera usually lands in |
| --- | --- | --- |
| 100 | 50% to 70% | 30% to 50% |
| 1,000 | 57% to 63% | 37% to 43% |
| 100,000 | 59.7% to 60.3% | 39.7% to 40.3% |

("Usually" means about 19 times in 20.) Both columns tighten as size grows. The left one tightens around the truth. The right one tightens around **the wrong number**.

#### Predict, refute, repair

> [!question] Predict  
> A friend says: "The mailing list had quirks, sure. But with over two million replies, the quirks must cancel out." What is right or wrong here?

> [!check]- Answer & Why  
> **Refute:** Only quirks that push in *random* directions cancel. A reply habit tied to the answer pushes the same way for card number 10 and card number 2,000,000. In the town, going from 1,000 to 100,000 replies left Rivera at 40%.
>
> **Repair:** "A large sample shrinks chance wobble. It leaves bias where it is. I need to ask who is missing, and whether they would have answered differently."

#### Boundary conditions

**A low reply rate is a warning, not proof of bias.** In the town, if both camps had replied at 20%, the replies would have been 400 and 400, or 50%, matching the list exactly. The damage comes from a *difference* linked to the answer. But when 76% of a list is silent, there is a lot of room for such a difference.

**"More replies" differs from "the missing replies."** Sending more cards the same way adds the same mix. Going back to silent people until they answer changes the mix, and can help.

**Partial repair is possible.** If you know something about everyone, you can re-mix the replies to that common case mix. A later analysis re-mixed the 1936 replies using how people had voted in 1932: Roosevelt would have been projected to win, but the bias stayed very large. Re-mixing corrects only what you re-mix on. [econpapers.repec.org](https://econpapers.repec.org/RePEc:bpj:statpp:v:8:y:2017:i:1:p:65-84:n:4)

**Fancier methods have limits too.**

| Method | What it can help with | What it does not settle by itself |
| --- | --- | --- |
| Randomized trial (a lottery decides who gets the treatment) | Makes the compared groups alike apart from chance | Whether results from people who volunteered apply to everyone |
| Natural experiment (an outside accident, not personal choice, decides who gets what) | Can weaken confounding, if the accident really ignores who people are | Who is affected by the accident, and who shows up in the records |
| Regression (a formula fitted to data that holds listed variables fixed) | Compares cases alike on those variables | People who never entered the data, or differences nobody measured |

A lottery for **who gets asked** and a lottery for **who gets treated** solve different problems.

#### A checklist you can run in your head

```mermaid
flowchart TD
    A["Name the target population"] --> B["Name the list actually sampled"]
    B --> C{"Could left-out people differ<br/>on the thing measured?"}
    C -- "Plausibly yes" --> T["Risk of bias:<br/>more of the same will not fix it"]
    C -- "Good reason to say no" --> D{"Could silent people differ<br/>from repliers on it?"}
    D -- "Plausibly yes" --> T
    D -- "Good reason to say no" --> W["Mainly chance wobble:<br/>more replies help"]
```

"Plausibly yes" means the result is in doubt. It does not tell you the result is certainly wrong.

---

### Contrasting Cases

| Case | Who could be asked? | Who decided to be counted? | Verdict |
| --- | --- | --- | --- |
| A news website's "Vote now!" button on a new traffic rule gets 80,000 clicks. Target: all residents. | Site visitors only | Each clicker | **List gap and self-selection.** No one was chosen. 800,000 clicks of the same kind would not rescue it. |
| A city mails **every** resident about the same rule. 12% reply. | All residents | Each recipient | **No list gap, but high risk of nonresponse bias.** Mailing everyone does not mean hearing from everyone. |
| A researcher draws 500 residents by lottery from a complete register, follows up repeatedly, and 460 answer. | All residents | Mostly the lottery | **Non-example.** Little room for bias. Some chance wobble remains, despite being the smallest of the three. |

Gallup's 1936 poll used far fewer replies than the magazine's and gave Roosevelt 55.7 percent of the two-party vote, against an actual 62.5. It named the right winner and still missed by 6.8 points. A better method beat sheer size, without being perfect. [farwestresearch](http://www.farwestresearch.com/staff/dl/lusinchi-ssh-36(1)-2012.pdf)

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> In two sentences, explain why a Digest poll ten times as large, run the same way, would not have found the truth.

> [!check]- Answer & Why  
> The result is the share among those who reply, and Landon's supporters replied more readily than Roosevelt's, on top of a list that differed from all voters. Ten times the cards multiplies both camps' replies by about ten, so the share barely moves.
>
> A full answer names **who was missing** and **why that is tied to the answer**. "The sample was bad" names neither.

> [!question] 2. Discrimination  
> For each, is the main problem a list gap, nonresponse, or chance wobble? Would more of the same help?
>
> - A. An online-only form asks what share of a country's adults have internet access.
> - B. A firm draws 1,000 of its staff by lottery to ask about workload. Only 300 answer, and the busiest had little time to reply.
> - C. A school draws 10 of its 900 pupils by lottery. All 10 answer a question about lunch.

> [!check]- Answer & Why
>
> - **A: List gap.** People without internet can hardly be reached, and they differ on exactly the thing measured. More of the same does not help.
> - **B: Nonresponse.** The lottery was fair, but replying is tied to workload. Drawing more names with the same habits does not help. Chasing the silent 700 could.
> - **C: Chance wobble.** Everyone had the same chance and everyone answered. Here more pupils drawn the same way **does** help.

> [!question] 3. Novel transfer  
> Headline: "Sleep app works: 82% of 300,000 responding users say they sleep better. We aim for 3 million responses next year." The survey pops up inside the app, and answering is optional. Judge the claim that the app improves sleep.

> [!check]- Answer & Why  
> **The claim is not supported.**
>
> - **Target vs list:** The claim is about people who try the app. The pop-up reaches only those still opening it. People who quit because it did nothing are missing (survivorship).
> - **Self-selection:** Pleased users may be more willing to answer. You can't confirm this from the headline, but nothing rules it out.
> - **Size:** 3 million replies gathered the same way would repeat the problem with less wobble.
> - **Causal gap:** There is no comparison group. Even with every user's answer, you would not know how they would have slept without the app.

> [!question] 4. Spiral link: out of how many?  
> Use these rounded 1936 estimates. Of the mailing list, 24% replied, and 43% of repliers backed Roosevelt (two-party). The whole list was 56.6% for Roosevelt. What share of the **silent** 76% backed him? What was the denominator of the magazine's forecast?

> [!check]- Answer & Why  
> The list's share is a weighted average of the two groups:
>
> $$
> 56.6 = 0.24 \times 43 + 0.76 \times s
> $$
>
>
>
> $$
> s = \frac{56.6 - 10.32}{0.76} \approx 60.9\%
> $$
>
> The silent backed Roosevelt while repliers backed Landon. The forecast's denominator was **cards returned**, not cards mailed and not voters. Asking "out of whom?" exposes the leap.

---

### Retention Anchors

**Primitives**

- **Target population:** whom the claim is about.
- **List actually sampled:** who could be asked.
- **Self-selection:** people choose whether they are counted.
- **Nonresponse bias:** the silent differ from repliers on the thing measured.

**Causal edges**

- List differs from target on the answer → biased result.
- Willingness to reply is linked to the answer → biased result.
- More replies of the same mix → less wobble, same bias.

**Refuted**

- ~~"A big enough sample cancels out bias."~~ It can only make a biased answer look steadier.
- ~~"The 1936 failure was just rich phone owners."~~ The best available evidence points mainly to who replied.

**One question to carry:** *Who is missing, and would they have answered differently?*

## Inside the Hospital Door: Colliders

## Inside the Hospital Door: Colliders

### Advance Organizer

This chapter asks one question of any study: **who made it into the data?**

Three quick refreshers:

- **The planes that came back:** data can mislead because the cases that matter most never arrive.
- **Arrow sketches:** an arrow from one thing to another says that wiggling the first would shift the second.
- **"Of those who…":** the group after those words is your denominator.

So far you have met filters that *hide cases*. This unit shows something stranger: a filter can **create a link** between two things that have nothing to do with each other. It takes a third arrow shape, alongside the fork and the chain.

> [!question] Entry Prediction  
> Picture a street where chest illness and back injury are unrelated. A back injury is equally common among people with and without chest illness.
>
> A clinic admits **anyone who has either problem**, and nobody else.
>
> Inside the clinic, compared with patients who have chest illness, are patients *without* chest illness **more**, **equally**, or **less** likely to have a back injury? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **More likely.** In fact, all of them have one. A patient without chest illness needed some way through the door, and under this rule the only other way is a back injury. The street did not change. The rule for getting in produced the difference.

---

### Intuition to Formalism

#### A broken study

> *"Hospital records show chest illness goes with far fewer back injuries. Could a cough protect your spine?"*

The records are invented for this unit, and every count in them can be correct. The trouble is *whose* records they are.

#### Worked example: the street, then the door

**Step 1. Count the whole street.** There are 1,000 people. Chest illness affects 200 of them (20%), and back injury affects 100 (10%). The two are independent, so the share with both is 20% × 10% = 2%, or 20 people.

| Whole street | Back injury | No back injury | Total | Share with back injury |
| --- | --- | --- | --- | --- |
| Chest illness | 20 | 180 | 200 | 20 of 200 = **10%** |
| No chest illness | 80 | 720 | 800 | 80 of 800 = **10%** |

*Why start here?* This is the wider world that the headline claims to describe. The two shares match, so there is no association.

**Step 2. Apply the door rule.** Admit anyone with either problem. The 720 people with neither stay outside.

| Inside the hospital | Back injury | No back injury | Total | Share with back injury |
| --- | --- | --- | --- | --- |
| Chest illness | 20 | 180 | 200 | 20 of 200 = **10%** |
| No chest illness | 80 | **0** | 80 | 80 of 80 = **100%** |

*Why does only one row change?* Everyone with chest illness already had a ticket in. Among people without it, only those with a back injury got one.

**Step 3. Compare.** Inside, the gap is 100% − 10% = 90 percentage points. On the street, it is 0.

**Step 4. Judge the headline.** The gap exists among patients. It was made by admission, so it gives no support to "chest illness protects your back."

<!-- tapestry-visual:start id=ch03.it03.v1 -->
![A street where half of scarf wearers and half of non-wearers have back braces, beside a room where half of scarf wearers but all non-wearers have braces.](Attachments/ch03_it03_v1.jpg)
*Removing people with neither trait leaves a room where lacking a scarf guarantees a brace.*
<!-- tapestry-visual:end id=ch03.it03.v1 -->

In the picture, compare the two groups in each scene. On the **whole street**, both are **half braced**. **Behind the door**, the group with no **orange scarf** is **all** wearing a **blue brace**. The cartoon uses an evenly mixed crowd so you can count it easily; its numbers differ from the tables.

#### The shape behind it

```mermaid
flowchart TD
  A["Chest illness"] --> K["Admitted to hospital"]
  B["Back injury"] --> K
```

There is **no arrow** between chest illness and back injury. Two arrows meet at admission.

- A **collider** is a variable that two causes both point into (two causes, one effect). Here it is admission.
- **Selecting on a shared effect** means keeping cases according to their value on a collider. Here, only "admitted" people are studied.
- **Berkson's paradox** is a link made by that filter. Joseph Berkson raised the problem in 1946 for studies built on hospital records.

**The invariant rule:** when two things each help a case get in, looking only at those who got in can link them, even if they are unrelated outside.

---

### First-Principles Mechanism & Misconceptions

#### Why the link appears

Everyone inside needs a reason to be there. If you learn that a patient lacks one reason, the other reason has to carry more of the explanation.

The door did not give anyone a back injury. It changed **which people sit side by side** in your comparison.

The trade-off needs no arrow, no shared cause, and no reverse causation. It is a fourth way to get an association: the data were filtered.

#### Misconception 1: "A link inside the group reflects a link in the world"

> [!question] Predict  
> A researcher collects 1,000 times as many people: a street of 1,000,000, with the same mix and the same door. What happens to the 90-point gap inside?

> [!check]- Answer & Why  
> **Refute:** it stays at 90 points. Every count is multiplied by 1,000, so inside you compare 20,000 of 200,000 (10%) with 80,000 of 80,000 (100%).
>
> **Repair:** a larger sample gathered through the same door repeats the same distortion. Size does not remove bias. To learn about the street, you need data that did not require passing this door.

This is also why **correlation alone does not show causation**. Here is a real association in the data with no causal arrow between the two traits.

#### Misconception 2: "Holding more things fixed can only remove bias"

Real hospital doors are not strict. Suppose each kind of person has some chance of admission, including people who come in for other reasons.

| Kind of person | On the street | Chance of admission | Admitted | Not admitted |
| --- | --- | --- | --- | --- |
| Both problems | 20 | 3 in 4 | 15 | 5 |
| Chest illness only | 180 | 1 in 2 | 90 | 90 |
| Back injury only | 80 | 1 in 2 | 40 | 40 |
| Neither | 720 | 1 in 20 | 36 | 684 |

> [!question] Predict  
> A careful analyst holds admission fixed: compare within admitted people, compare within non-admitted people, then combine the two using a common case mix. Will this recover the true answer of 10% versus 10%?

> [!check]- Answer & Why  
> **Refute:** no. Here is the work.
>
| Stratum | Back injury share, chest illness | Back injury share, no chest illness |
| --- | --- | --- |
| Admitted (181 people) | 15 of 105 ≈ 14% | 40 of 76 ≈ 53% |
| Not admitted (819 people) | 5 of 95 ≈ 5% | 40 of 724 ≈ 6% |
>
> Weight each stratum by its share of the street (181 and 819 out of 1,000). The adjusted rates come to about **7%** for chest illness and **14%** without it.
>
> **Repair:** the unadjusted street comparison was already right. Adjusting for a collider *manufactured* a gap. Whether to hold something fixed depends on where it sits in the diagram.

#### Boundary conditions

- **The door rule matters.** "Either one is enough" produces a trade-off. A bar on a combined total usually does too.
- **Other rules can do other things.** If you need *both* to get in, everyone inside has both, leaving nothing to compare. Stranger rules can bend a link the other way.
- **A real link can be bent.** If two traits truly are linked, a collider filter can inflate, mask, or flip what you see.
- **Finding a collider does not prove "no link outside."** It means the inside comparison cannot settle the question by itself.

#### Where strong designs can still break

| Design | What it can protect | How a collider gets back in |
| --- | --- | --- |
| Randomized experiment (chance decides who gets the treatment) | The comparison of groups *as assigned* | You keep only cases based on something the treatment helped cause |
| Natural experiment (an outside event, such as a lottery, hands out the treatment) | Similar protection, if the event really ignores people's traits | The same later filtering |
| Regression (software that compares cases while holding chosen variables fixed) | Removes bias from well-chosen, measured confounders | A collider is put on the list of variables held fixed |

For example, a coin gives tutoring to half of 400 students. Each half has 100 well-prepared and 100 poorly prepared students. Suppose a student passes if **either** tutored **or** well prepared.

Among passers, 100 of 200 tutored students are well prepared (50%), compared with 100 of 100 untutored students (100%). The coin made the groups match. Looking only at passers unmatched them.

---

### Contrasting Cases

#### Worked diagnosis versus your turn

**Faded example.** A town has 500 restaurants: 100 have a great view and 150 have great food, independently. A guide lists a restaurant if it has either.

| Whole town | Great food | Not great food | Total |
| --- | --- | --- | --- |
| Great view | 30 | 70 | 100 |
| No great view | 120 | 280 | 400 |

> [!question] Fill the gaps
>
> 1. Which cell does the guide remove?
> 2. Among listed restaurants **with** a great view, what share has great food?
> 3. Among listed restaurants **without** one, what share has great food?
> 4. Should a diner conclude that views ruin cooking?

> [!check]- Answer & Why
>
> 1. The 280 with neither, because they have no way onto the list.
> 2. 30 of 100 = **30%**. This row is unchanged, since a view already got them all listed.
> 3. 120 of 120 = **100%**. Without a view, great food was the only way in.
> 4. **No.** In the whole town, great food occurs in 30 of 100 (30%) and 120 of 400 (30%). The listing rule made the 70-point gap.

#### Side by side: is it a collider filter?

| Case | Arrows into "getting in" | What to expect |
| --- | --- | --- |
| A talent agency signs people for striking looks **or** a great voice | Looks → signed ← voice | Among signed people, looks and voice can appear to trade off |
| A college admits on test score **plus** interview score | Test → admitted ← interview | Among admitted students, the two scores can appear to trade off |
| **Non-example:** admission chance depends on chest illness only (1 in 2 with it, 1 in 20 without) | Chest illness → admitted | No link is created with an unrelated back injury |

Check the non-example by counting. Admitted people with chest illness number 100, of whom 10 have back injuries. Admitted people without it number 40, of whom 4 do. Both shares are **10%**. A filter is not automatically a collider filter.

#### Three shapes, three moves

This is the arrow sketch from Chapter 1 doing the job you saw in "Split or Pool?": the arrows decide.

| Shape | Sketch | What holding the middle variable fixed does |
| --- | --- | --- |
| Fork (confounder) | A ← C → B | Removes the spurious link that C produces |
| Chain (mediator) | A → M → B | Blocks the effect that travels through M |
| Collider | A → K ← B | Can **create** a link between A and B |

**A test for any study headline:**

1. Who got into the data?
2. What could help a case get in?
3. Do *both* things in the headline, or something tied to each, feed into that?
4. If yes, ask what the comparison looks like among people who did not have to pass the filter.

---

### Exit Check (Unassisted Production)

Answer from memory before opening anything.

> [!question] 1. Mechanism recall  
> Without using the word "collider," explain why a door that admits "either one" makes two unrelated traits appear to trade off.

> [!check]- Answer & Why  
> The door removes people who have neither trait. Everyone left who lacks one trait must have the other. People who have one trait got in whether or not they had the second. The two groups were filtered differently, so their shares no longer match.

> [!question] 2. Discrimination  
> For each, name the shape and say whether to hold the middle variable fixed to learn the total effect of the first thing on the second.
>
> - (a) Hot weather raises both ice cream sales and swimming accidents. You study ice cream and accidents.
> - (b) Exercise lowers blood pressure, which lowers stroke risk. You study exercise and strokes.
> - (c) Speed and strength each help an athlete make a team. You study speed and strength.

> [!check]- Answer & Why
>
> - (a) **Fork.** Hold weather fixed, because it is a common cause.
> - (b) **Chain.** Do not hold blood pressure fixed, because that blocks part of the effect you want.
> - (c) **Collider.** Do not hold team membership fixed or study only team members, because either can create a link.

> [!question] 3. Novel transfer  
> A firm hires applicants who do well on a test **or** in an interview. Among hires, high test scorers have weaker interviews. A manager says: "Test practice damages social skill." Judge the claim and name the data you would ask for.

> [!check]- Answer & Why  
> The claim does **not** hold on this evidence. Test score and interview score both feed into hiring, so the hiring rule can create the trade-off by itself.
>
> Ask for both scores from **all applicants**, including those rejected. If the trade-off vanishes, the filter made it. If it remains, the hiring filter is not the whole story, but you still need to rule out confounding and reverse causation before saying practice *causes* weak interviews.

> [!question] 4. Spiral link: split or pool?  
> In a study of two unrelated illnesses, a colleague says: "Let's split by whether people were hospitalized, just to be safe." Sketch the arrows and reply.

> [!check]- Answer & Why  
> Illness A → hospitalized ← Illness B.
>
> **Do not split.** Hospitalization is a shared effect, so comparing within its strata can create a link. Unlike splitting on a confounder, this adds bias. Use the comparison across everyone, assuming the sketch is right and no other filter or common cause is at work.

---

### Retention Anchors

**Primitives**

- **Collider:** two causes, one effect.
- **Selecting on a shared effect:** keeping cases according to what happened at the collider.
- **Berkson's paradox:** a link made by the filter.

**Causal edges**

- Trait A → getting in ← Trait B.
- Either-one door → people with neither vanish → the traits appear to trade off inside.

**Refuted**

- ✗ "A link among those let in is a link in the world." The door may have made it.
- ✗ "A bigger sample will fix it." The same door gives the same bias.
- ✗ "Adjusting can only help." Adjusting for a collider can create bias.

**One line to carry:** before explaining why two things trade off, ask whether either one could have got a case through the door.

## The Dieters Who Quit

## The Dieters Who Quit

### Advance Organizer

**Where you are:** Chapter 3, Selection Bias: who made it into the data.

**What you already have:** In *The Planes That Came Back*, the damage anyone could count came only from planes that survived, so important cases were missing from the data. You also know about self-selection and about selecting on a shared effect.

**The problem this unit solves:** A report says, "People who completed our 12-week plan lost 6 kg." You need to decide what that tells someone who is about to *start* the plan.

> [!question] Entry Prediction  
> A company signs up 100 people for a diet. At week 12, 40 are still there, and they have lost 6 kg on average. The other 60 quit along the way.
>
> If all 100 had been weighed at week 12, would their average loss be **more than 6 kg**, **about 6 kg**, or **less than 6 kg**? Commit to an answer and give your reason.

> [!check]- Answer & Why  
> The report alone cannot tell you, because it says nothing about the 60. But if people tended to quit *because the scale was not moving*, the average for all 100 is **less than 6 kg**.
>
> "About 6 kg" assumes the quitters ended up just like the finishers. Nothing in the report supports that.

---

### Concrete-to-Abstract Model

#### The case, with the missing people restored

Suppose you could track down all 60 quitters and weigh them at week 12. These numbers are invented for illustration.

| Group | People | Average loss | Total loss |
| --- | --- | --- | --- |
| Finished | 40 | 6 kg | 240 kg |
| Quit | 60 | 1 kg | 60 kg |
| **Everyone who started** | **100** | **3 kg** | **300 kg** |

The headline figure of 6 kg is twice the 3 kg average for everyone who started. Each weight in the headline can be perfectly accurate, and the headline still misleads a new customer.

```mermaid
flowchart TD
    A["100 people start"] --> B{"Is the scale moving?"}
    B -->|"more often yes"| C["40 finish<br/>average loss 6 kg"]
    B -->|"more often no"| D["60 quit<br/>average loss 1 kg, unrecorded"]
    C --> E["Report on finishers only: 6 kg"]
    C --> F["All starters: 3 kg"]
    D --> F
```

Two names for what you just saw:

- **Attrition (dropout):** people who start a study but leave before the final measurement.
- **Completers-only analysis:** calculating the result from only the people who finished.

#### A plan that does nothing can still "work"

Now take a plan with **no effect at all**. Over 12 weeks, people's weights still move up or down for other reasons.

| What happened to weight | People | Change |
| --- | --- | --- |
| Went down | 50 | lost 2 kg |
| Went up | 50 | gained 2 kg |
| **Everyone** | **100** | **0 kg** |

If the 50 who gained get discouraged and quit, the finishers show an average loss of **2 kg**. The plan changed nobody's weight. It only affected which results were left to count.

Notice the direction of the arrow here. It is tempting to read "finishers lost weight" as "sticking with the plan causes weight loss." In this example it runs the other way: losing weight causes sticking with the plan. That is reverse causation.

#### The structure

```mermaid
flowchart LR
    P["Which diet plan"] -.->|"claim being tested"| W["Weight change"]
    P --> S["Stays to week 12"]
    W --> S
```

Staying can depend on the plan (how hard it is to follow) and on how your weight is going. That makes "stays to week 12" a shared effect, or collider. Keeping only finishers is selecting on that shared effect.

#### The invariant

The average for all starters is a weighted average of finishers and quitters. Rearranging it gives:

$$
\text{finisher average} - \text{everyone average} = \text{share who quit} \times (\text{finisher average} - \text{quitter average})
$$

In the diet case, $0.6 \times (6 - 1) = 3$ kg, which is exactly the gap between 6 and 3.

So the size of the distortion depends on two things: **how many quit** and **how differently they turned out**. If either is zero, there is no gap. The catch is that the quitter average is usually the number nobody recorded.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: two groups

**The report:** "A coin flip put 100 people on a new strict plan and 100 on usual advice. Among completers, the new plan's group lost 6 kg and the usual-advice group lost 3.5 kg. The new plan wins by 2.5 kg."

**Step 1. Recover the starting denominators: 100 and 100.**  
*Why:* The coin flip matched the groups as they *started*. You need to know whether that match survived.

**Step 2. Count who left.**

| Group | Started | Finished | Dropout |
| --- | --- | --- | --- |
| New plan | 100 | 40 | 60% |
| Usual advice | 100 | 80 | 20% |

*Why:* The dropout rates differ by 40 percentage points. This is **differential dropout**: the groups lose people in different amounts or for different kinds of reasons.

**Step 3. Ask who is likely missing.**  
A strict plan may drive away people who are struggling and seeing little result.  
*Why:* The 40 remaining on the new plan may be a more heavily filtered set than the 80 on usual advice. They fail the stand-in test: we cannot assume the two sets of finishers would have matched anyway.

**Step 4. Stress-test with a plausible guess.**  
Suppose every quitter, in both groups, would have shown a 1 kg loss at week 12.

| Group | Total loss | Average over all starters |
| --- | --- | --- |
| New plan | $40 \times 6 + 60 \times 1 = 300$ | 3 kg |
| Usual advice | $80 \times 3.5 + 20 \times 1 = 300$ | 3 kg |

*Why:* The 1 kg is an assumption, not data. It shows that the whole 2.5 kg "win" *could* come from who stayed.

**Step 5. Give the verdict.**  
The report has not shown that the new plan causes more weight loss. It also has not shown that the plan is useless. The answer depends on people whose results are missing.

#### Faded example: you finish it

**The report:** A coin flip assigns 200 people to a meal plan and 200 to a leaflet. Completers lost 5 kg on the meal plan and 2.5 kg with the leaflet.

- **Step 1:** Each group started with 200.
- **Step 2:** 120 finished the meal plan and 160 finished with the leaflet.
- **Step 3:** The meal plan is more demanding, so people seeing no progress may be more likely to leave it.

> [!question] Complete Steps 4 and 5  
> Find each group's dropout rate. Then assume every quitter lost 0 kg by week 12, find the average for all starters in each group, and give your verdict.

> [!check]- Answer & Why  
> **Dropout:** meal plan $80/200 = 40\%$; leaflet $40/200 = 20\%$. The difference is 20 percentage points.
>
> **All starters:**
>
> - Meal plan: $120 \times 5 / 200 = 3$ kg
> - Leaflet: $160 \times 2.5 / 200 = 2$ kg
>
> **Verdict:** Under this assumption, the advantage shrinks from 2.5 kg to 1 kg. The completers-only comparison would have inflated it. Some advantage remains here, so differential dropout does not automatically erase an effect.
>
> The 1 kg still depends on the guess about quitters. A different guess gives a different answer, so the real fix is to weigh them.

#### Misconception repair

> **The tempting idea:** "Quitters didn't really do the diet. Removing them gives the cleanest estimate of what the diet does."

It sounds reasonable, but it fails for three reasons:

1. **Finishing can depend on the result.** You would be using the outcome, in part, to decide whose outcomes to count.
2. **It can break a fair comparison.** A coin flip makes groups comparable at the start. It does not keep them comparable after different people leave.
3. **A customer cannot choose to be a success.** On day one, the useful question is what happens to people who *start*, including those who find they cannot continue.

"What does the plan do for people who can stick with it?" is a fair question. Simply comparing finishers does not answer it, because the two groups' finishers may be different kinds of people.

> [!question] Would a bigger study fix it?  
> The first diet company now signs up 10,000 people. Again 40% finish, losing 6 kg, and 60% quit, ending with a 1 kg loss. What happens to the gap between the headline and the truth for all starters?

> [!check]- Answer & Why  
> **It stays at 3 kg.** The headline is still 6 kg and the average for all starters is still 3 kg.
>
> The gap depends on the *share* who quit and how different they are, not on the headcount. A larger sample filtered the same way gives the same bias.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences, explain how a diet with no effect can show weight loss among its finishers.

> [!check]- Answer & Why  
> Weights go up and down for reasons unrelated to the diet. If people whose weight went up are more likely to quit, those left are weighted towards people whose weight went down. Their average shows a loss that the diet did not cause.
>
> A complete answer links **the result → the decision to stay → which results get counted**.

> [!question] 2. Transfer it  
> A coin flip offers tutoring to 100 students and no tutoring to another 100. Only students who finish the term take the final exam. In the tutoring group, 70 finish and average 78. In the other group, 95 finish and average 72. The headline says, "Tutoring raises scores by 6 points."
>
> Suppose tutoring-group quitters would have averaged 60, and other-group quitters 72. Does the headline survive?

> [!check]- Answer & Why  
> **Not under this assumption.**
>
> - Tutoring: $(70 \times 78 + 30 \times 60)/100 = 72.6$
> - No tutoring: $(95 \times 72 + 5 \times 72)/100 = 72$
>
> The gap falls from 6 points to 0.6. Dropout was 30% with tutoring and 5% without, and weaker students may have left the tutoring group, perhaps because of the extra workload.
>
> The quitter scores are hypothetical, so this does not prove tutoring does almost nothing. It shows that the 6-point claim depends heavily on an untested assumption.

> [!question] 3. Find the boundary  
> Another study loses 30% of *each* group. Does the equal dropout make a completers-only comparison safe?

> [!check]- Answer & Why  
> **No.** Equal counts do not mean similar people left. One group might lose people who saw no progress, while the other loses people who had already reached their goal. The remaining groups would then be filtered in different ways.
>
> Check both **how many** left and **why**.

---

### Retention Anchors

**Core ideas**

- **Attrition:** starters who leave before the final measurement.
- **Differential dropout:** groups lose people in different amounts or for different kinds of reasons.
- **Completers-only analysis:** only finishers' results are counted.

**Causal edges**

- Poor progress → quitting → missing from the finishers' average → the diet can look better than it is.
- Plan → staying ← progress: keeping only stayers is selecting on a shared effect.

**Boundary conditions**

- A completers-only result can match the all-starters result when very few quit, or when quitters would have ended up much like finishers. The second condition cannot be checked from finisher data alone.
- Dropout does not always flatter a program. If successful people leave early, finishers can make it look worse.
- A coin-flip trial can still be biased by dropout.
- Slicing finishers by age or starting weight cannot recover the results of people who were never measured.
- Even the average for all starters is not the diet's causal effect by itself. You still need a comparison group.

**Three questions to ask of any "those who completed" claim:** How many started? Who left, and why? Would the conclusion survive if the quitters had done poorly?

## Find the Filter: Audit a Dataset Cold

## Find the Filter: Audit a Dataset Cold

### Advance Organizer

**Goal.** Given a study, A/B test (two versions of something, compared on users) or headline you have never seen, find every filter between the real world and the data, then predict which way it tilts the result.

**Quick refreshers**

- **ch03.it02, Two Million Replies:** a huge reply count did not rescue a poll whose route to the data was skewed.
- **ch03.it03, Colliders:** keeping only cases that share an effect can create a link between its two causes.
- **ch03.it04, The Dieters Who Quit:** counting only finishers can flatter a plan when dropout differs between groups.

**Revisit:** the returning planes (ch03.it01) showed that missing cases matter. From ch02.it02, a bias can **inflate, mask or flip** a gap.

**When to use this.** Use it whenever a number comes from rows that had to *get into* a dataset. Watch for words like *users who, completed, active, respondents, admitted, still, published, valid rows*.

> [!question] Entry Prediction  
> A coin assigns 10,000 visitors to an old checkout page and 10,000 to a new, much heavier one. The dashboard says the new page converts better: **8.9% vs 8.2%** (converting means buying). A footnote reads: *conversion = purchases ÷ "page viewed" events*.
>
> It was a coin flip. Can you ship the new page? Name your reason before opening.

> [!check]- Answer & Why  
> **Not yet.** The coin made the two groups alike *when it flipped*. The dashboard then counts only visitors whose page sent a "page viewed" event, and a heavy page may fail to do that. Something after the coin decided who got counted, and the page version may affect it.

---

### Conceptual Why + Worked Example

#### Why a filter can fake a result

A comparison is fair when the two groups would have matched without the treatment. A filter can remove different *kinds* of people from each group. The survivors then differ even if the originals did not.

Selection bias therefore does **not** only happen in surveys. It can sit in an A/B test, a hospital record, a server log, or one line of code that drops incomplete rows.

#### The case, opened up

These are invented teaching numbers. Each page gets 7,000 people on fast phones and 3,000 on slow phones. On the new page, half of the slow-phone visitors give up before it loads, so they cannot buy.

#### Move 1: State the claim

- **Claim:** the new page *causes* more buying.
- **Treatment** (the thing being tried): page version.
- **Outcome** (the result measured): bought or not.
- **Claim is about:** everyone sent to the checkout, not only those who saw it load.

#### Move 2: Trace the path

The **path from the real world to the spreadsheet** is the ordered list of everything a case had to get through to become a row. Call each checkpoint a **gate**.

```mermaid
flowchart LR
  W["Shoppers in the real world"] --> G1{"Gate 1: visited<br/>during test week?"}
  G1 --> C["Coin assigns page"]
  C --> G2{"Gate 2: page-viewed<br/>event sent?"}
  G2 --> G3{"Gate 3: survived<br/>data cleanup?"}
  G3 --> R["Row in the dashboard"]
```

*Why list them in order?* A gate **before** the coin mostly limits who the result applies to. A gate **after** the coin can break the fairness the coin created.

#### Move 3: Ask what each gate is tied to

Ask two questions of every gate:

1. Does getting through depend on the **treatment**, or on what causes it?
2. Does getting through depend on the **outcome**, or on what causes it?

| Gate | Tied to treatment? | Tied to outcome? |
| --- | --- | --- |
| 1: visited that week | No, the coin comes later | Possibly (holiday shoppers buy differently) |
| 2: event sent | **Yes**, the heavy page fails more | **Yes**, slow-phone users buy less, and a failed load means no sale |
| 3: data cleanup | Unknown, ask for the rule | Unknown, ask for the rule |

Gate 2 is tied to both. That is the one to mark.

#### Move 4: Mark selection in the diagram

To **mark selection in a causal diagram**, add a node for "got into the data?", draw an arrow into it from everything that affects passing, box it, and write which value you kept.

```mermaid
flowchart LR
  V["Page version<br/>(coin flip)"] --> L[["GATE: Page loaded?<br/>kept: YES only"]]
  P["Phone speed"] --> L
  P --> B["Buys?"]
  L --> B
```

*Why this matters:* the diagram shows two problems at once.

- **Page → Loaded → Buys** is a chain. Part of the new page's real effect is that it stops some people from buying. Keeping only loaded pages holds that mediator fixed and hides the harm.
- **Page → Loaded ← Phone** is a collider. Keeping only loaded pages makes the new page's group richer in fast-phone users.

#### See it in the sliced table

| Phone | Old page | New page, dashboard | New page, everyone assigned |
| --- | --- | --- | --- |
| Fast | 700 / 7,000 = 10% | 700 / 7,000 = 10% | 700 / 7,000 = 10% |
| Slow | 120 / 3,000 = 4% | 60 / 1,500 = 4% | 60 / 3,000 = 2% |
| **All** | **820 / 10,000 = 8.2%** | **760 / 8,500 = 8.9%** | **760 / 10,000 = 7.6%** |

In the dashboard view, each phone slice is tied, yet the pooled new page looks better. The filter created an unequal case mix, the same ingredient behind Simpson's paradox.

Slicing by phone is still not enough. It says "no difference", while the truth across everyone assigned is that the new page is **worse** by 0.6 percentage points. Holding columns fixed cannot bring back missing rows.

#### Move 5: Predict the tilt

The **predicted direction of selection bias** is your call on which way the filtered gap has moved from the true one.

A **keep rate** is the share of one type of case that gets through the gate. Within each group, compare the keep rate for good outcomes with the keep rate for bad ones.

| Inside one group | That group looks |
| --- | --- |
| Good outcomes kept more often | **Better** than it is |
| Both kept equally often | Unchanged |
| Bad outcomes kept more often | **Worse** than it is |

*Why:* thinning out the failures raises the share of successes, even though no new success happened.

- **Old page:** buyers kept 100%, non-buyers kept 100%. Unchanged.
- **New page:** buyers kept 760 / 760 = 100%, non-buyers kept 7,740 / 9,240 ≈ 84%. Looks better.

**Verdict:** the gate tilts **toward the new page**. You could say this without knowing the exact counts: "the new page loses non-buyers that the old page keeps."

**Repair:** divide by everyone the coin assigned, whether or not their page loaded.

#### Would a bigger test fix it?

Multiply every count by 100. The dashboard shows 76,000 / 850,000, which is still 8.9%, against 8.2%. **A larger sample does not remove bias, because the gate grows with it.**

A report might also stamp this `p < 0.05`. Roughly, that stamp says a gap this large would be unusual if there were no real difference and the study's assumptions held. A broken gate breaks those assumptions. The stamp does not certify that the claim is true.

---

### Faded Example

No survey and no coin this time. A company reports: *"Remote staff are stronger performers: 67% rated high, against 44% of office staff."* The footnote says ratings cover **staff still employed at year-end**.

Invented full picture: each group began with 200 people, of whom 80 were high performers and 120 were not. All high performers stayed. Among the others, 40 remote and 100 office staff stayed.

> [!question] Fill the blanks
>
> 1. **Claim** (given): working remotely causes higher performance.
> 2. **Trail** (given): hired → works remote or office → still employed at year-end → rated.
> 3. **Ties:** the gate is tied to treatment because ______ and to outcome because ______.
> 4. **Mark:** arrows into "Still employed?" come from ______ and ______.
> 5. **Tilt:** remote keep rates are high ___%, other ___%. Office keep rates are high ___%, other ___%.
> 6. **Verdict:** the gap tilts toward ______. The true high-performer shares are ___ and ___.

> [!check]- Answer & Why  
> 3. Tied to **treatment** because lower performers leave more often under remote work, and tied to **outcome** because lower performers leave more often than high performers.  
> 4. **Work arrangement** and **performance**. The gate is a collider.  
> 5. Remote: **100%** and 40 / 120 ≈ **33%**. Office: **100%** and 100 / 120 ≈ **83%**.  
> 6. Both groups look better than they started, but remote lost far more of its lower performers, so the gap tilts **toward remote**. The true shares are 80 / 200 = **40% and 40%**. Check the filtered ones: 80 / 120 ≈ 67% and 80 / 180 ≈ 44%.
>
> **Why it matters:** the whole gap of about 23 points (using the rounded figures) came from who remained. When both groups are flattered, find which is flattered *more*, and compute if you have the counts.

---

### Boundary Conditions & Failure Modes

#### Not every gate biases a comparison

| Gate is tied to | What to expect |
| --- | --- |
| Neither side | Fewer rows, no predictable tilt |
| Treatment only | Group sizes change; each group's outcome share can still be fair |
| Outcome only, in the same way in both groups | Levels and the size of the gap can be wrong |
| A cause of the outcome only | The comparison may be fair for those kept but not fit those left out |
| Both | The gap can be inflated, masked, flipped or created from nothing |

"Tied" must mean a real route. Treatment-only also assumes nothing else links that gate to the outcome. In a diagram, a missing arrow is an assumption you have to defend.

#### Strong designs still have edges

**Randomized trial (RCT: a coin decides who gets the treatment).** The coin deals with confounding at the starting line. It does not prevent later dropout, exclusions or lost logs. Volunteers who joined before the flip may also differ from the people the headline is about.

**Natural experiment (an outside rule or event splits people, roughly as a coin might).** You must defend the "roughly as a coin" part. Also check recording. If a new rule changes which incidents get reported, the rule itself has changed the gate.

**Regression (a formula that compares outcomes while holding listed columns fixed).** It works on the rows it is given.

- It cannot recover people who never became rows.
- It cannot hold fixed what was not measured.
- "Controlling for" a mediator can erase a real effect.
- "Controlling for" a collider can create a false link.

#### When to say "direction unknown"

Say it when you don't know who is lost from which group, or when two gates push opposite ways. Then name the missing fact, for example: "I need the purchase count and visitor count for *everyone assigned*."

A clean gate audit also does **not** prove causation. Common causes, reverse causation and coincidence remain rivals. A correlation alone is not a causal finding.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. The tutoring program that "hurts"  
> A coin offers tutoring to 200 students and not to another 200. A report gives the pass rate **among students who sat the final exam**.
>
> - Tutored: all 200 sat, and 130 passed.
> - Not tutored: 140 sat, and 110 passed. The other 60 had dropped the course.
>
> Count a dropped student as not passing the course. Run all five moves. What does the report claim, which way is it tilted, and what is the fair comparison?

> [!check]- Answer & Why
>
> - **Claim:** tutoring lowers passing, since 65% passed with it against 110 / 140 ≈ 79% without.
> - **Trail:** enrolled → coin → stayed in the course → sat the exam → row.
> - **Ties:** sitting depends on tutoring, and on a student's readiness to pass.
> - **Mark:** Tutoring → **[Sat exam? kept: yes]** ← Readiness → Pass. Sitting also leads to passing, so it is partly how tutoring works.
> - **Tilt:** untutored passers were all kept (110 / 110). Untutored non-passers were kept at 30 / 90 ≈ 33%. That group looks better than it is, so the report tilts **against tutoring**.
> - **Fair comparison:** 130 / 200 = **65%** against 110 / 200 = **55%**, a gain of 10 percentage points.
>
> **Why:** tutoring kept struggling students in the course. Filtering to exam-sitters penalized it for doing so.

> [!question] 2. Transfer: the fee headline  
> *"High-fee funds do just as well as low-fee funds. Regression on 40,000 funds, holding fund size and region fixed, p < 0.05 for every listed factor, but no gap by fee."*
>
> The data come from a list of funds **open today**. A note says weak high-fee funds are closed more often than weak low-fee funds. Does "just as well" hold? Which way is it tilted, and what would you ask for?

> [!check]- Answer & Why  
> **It does not hold as stated.**
>
> - **Gate:** still open today.
> - **Ties:** fees (treatment) and returns (outcome). It is a collider, and also the survivorship problem of the returning planes.
> - **Tilt:** high-fee funds have more of their weak cases removed, so the surviving group is flattered. The tilt is **toward high-fee funds**.
> - **Reading:** an observed tie may be **masking** worse performance by high-fee funds. You cannot say how much without the closed funds.
> - **Ask for:** returns for every fund that existed at the start of the period, including closed ones.
>
> **Why the impressive details don't help:** fund size and region do not restore closed funds, 40,000 survivors are still survivors, and a p-value takes the rows as given. Even with every fund restored, fees were not assigned by a coin, so confounding still needs checking.

---

### Retention Anchors

**Five moves:** Claim → Trail → Ties → Mark → Tilt.

**Decision triggers**

- "Among those who…" means ask who is *not* among them.
- A denominator smaller than the number assigned means find out where the rest went.
- `WHERE`, an inner join or `dropna()` is a gate too.

**Invariants**

- A gate tied to both treatment and outcome is a warning.
- Losing more failures flatters a group; losing more successes penalizes it.
- More rows through the same gate give the same bias.

**Error traps**

- "It was randomized, so dropout cannot matter."
- "We controlled for it, so the missing people are covered."
- "Selection bias always inflates." It can also mask or flip.
- "I found no gate, so the claim is causal."

## Chapter 3 Synthesis: Selection Bias: Who Made It Into the Data

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    T["Target population: whom the claim is about"] --> F["Gate 1: list actually sampled"]
    F -->|"on the list"| R["Gate 2: chooses to reply or join"]
    R -->|"takes part"| S["Gate 3: stays or survives to measurement"]
    S -->|"still there"| D["Gate 4: query, join or dropna keeps the row"]
    D --> V["Visible data"]

    F -.->|"not listed"| M["Missing cases"]
    R -.->|"silent"| M
    S -.->|"quit or lost"| M
    D -.->|"filtered out"| M

    A["Cause A: trait or treatment"] --> C{"Collider: getting in"}
    B["Cause B: trait or outcome"] --> C
    C -->|"keep only those who got in"| L["Link between A and B can be made or distorted"]
    L --> V

    M --> Q{"Do the missing differ on what the claim is about?"}
    Q -->|"yes"| X["Tilt: inflate, shrink, hide or flip"]
    Q -->|"no"| O["This gate does little harm to this claim"]
    Q -->|"unknown"| I["Get outside information"]
    X --> V
    V --> K["Claim"]
```

### Side-by-Side Discrimination Table

These overlap. The first five describe **where** cases get lost, while collider selection describes **the causal shape** that can make a gate distort a link.

| Concept | The gate | Use this lens when | Don't confuse it with | Failure mode |
| --- | --- | --- | --- | --- |
| **Survivorship bias** | Lasting long enough to be seen | You see winners, survivors or things still around | Attrition, where you usually know who started | Crediting a survivor trait without checking the non-survivors |
| **List mismatch** | Being on the list you sampled | Some of the target could never be asked | Nonresponse, where people were asked and stayed silent | Surveying a bigger slice of the wrong list |
| **Self-selection** | Choosing to be counted | People opt in to a poll, review or program | Random assignment, which decides the group but not who stays or replies | Reading volunteers as typical |
| **Nonresponse bias** | Answering when asked | Silent people may differ on the thing measured | A low response rate alone, which is a warning and not proof of bias | Assuming repliers speak for the silent |
| **Differential attrition** | Remaining until the final measurement | Groups lose different amounts or kinds of people | Equal dropout *rates*, which can hide different *reasons* | Comparing finishers as if they were the original groups |
| **Collider selection** (Berkson) | An effect of two causes | Either of two things helps a case get in | A confounder, which is a shared *cause* | Explaining a trade-off that the gate created |

The key contrast for adjustment: controlling for a confounder can reduce bias, but conditioning on a collider can create it.

### Interleaved Practice Set

> [!question] Problem 1: The job-placement banner  
> A coding bootcamp advertises "92% of graduates who answered our survey work in tech." You learn that 400 people enrolled, 250 graduated, 100 answered and 92 of those work in tech.
>
> What is the lowest and highest possible tech-employment share among **graduates**? What share of **enrollees** is *known* to work in tech?

> [!check]- Answer & Why
>
> - **Among graduates:** the lowest is 92/250 = **36.8%** (none of the 150 silent graduates work in tech). The highest is (92 + 150)/250 = **96.8%** (all of them do).
> - **Among enrollees:** 92/400 = **23%** are known to work in tech.
>
> There are two gates: finishing the program and answering the survey. Both could be linked to employment. Even a complete count of all 400 would not show that the bootcamp *caused* the jobs, because you still need a comparison group.

> [!question] Problem 2: The two-year review  
> A company hired people who had a strong portfolio **or** a strong interview. It now studies only employees who have stayed two years, and finds that better interview scores go with weaker portfolios. A manager concludes, "Practicing for interviews makes people worse builders."
>
> What is wrong, and what data would you ask for?

> [!check]- Answer & Why  
> The hiring door can create this trade-off by itself. People weak on both were never hired, so a hire with a weak portfolio probably got in through the interview.
>
> Staying two years is a second gate. If it depends on either skill, it can distort the link further.
>
> Ask for scores for **all applicants**, including those rejected and those who left. Seeing the link among all applicants would tell you whether the gates made it. Even a link found there would not show that interview practice *causes* weaker building.

> [!question] Problem 3: The 4.8-star app  
> A fitness app asks for a rating only after a 30-day streak. Of 10,000 installs, 1,200 reached day 30 and 300 rated it, averaging 4.8 stars. The team says, "With 100,000 installs, the rating will be trustworthy as a measure of what users think."
>
> Are they right?

> [!check]- Answer & Why  
> No. Only **3%** of installs rated the app (300/10,000). Users had to survive 30 days (1,200, or 12%) and then choose to reply (25% of those prompted).
>
> People who disliked the app probably had less reason to keep a streak, so the rating likely runs high. The size of the tilt cannot be read from these ratings.
>
> Ten times the installs through the same gates gives a steadier number with the same bias. A better step is to ask a random sample of *all installers* early, then follow up with those who do not reply or stop using the app.

> [!question] Problem 4: The tutoring trial  
> Students are randomly assigned, 100 to tutoring and 100 to no tutoring. In the tutoring group, 30 leave before the exam, and 42 of the remaining 70 pass. In the control group, 5 leave, and 62 of the remaining 95 pass.
>
> Completer pass rates are 60% with tutoring and about 65% without. Did tutoring hurt?

> [!check]- Answer & Why  
> You can't tell from this. Count the possible results for all who started:
>
| Group | If no leaver would pass | If every leaver would pass |
| --- | --- | --- |
| Tutoring | 42% | 72% |
| Control | 62% | 67% |
>
> The ranges overlap. Suppose strong students left tutoring because they felt they did not need it, and 24 of those 30 would have passed. Tutoring's rate becomes 66%. If 3 of the 5 control leavers would have passed, control's rate becomes 65%, and the direction **flips**.
>
> Those leaver outcomes are assumptions, not data. Randomization made the groups comparable at the start, but dropout can undo that. Find out who left and why, and try to obtain their exam results.

### Novel Transfer Challenge

> [!question] The lender's model  
> A lender approves a loan if the applicant has **high income or long employment**. An analyst builds a repayment model using:
>
> 
>
```sql
SELECT * FROM applications a
JOIN loans l ON l.application_id = a.id
WHERE a.approved = TRUE;
```
>
> The analyst then runs `dropna()` on `final_status`. In the remaining rows, short-employment borrowers repay about as often as long-employment borrowers. The model also scores well on a held-out test set.
>
> The proposal is to remove employment length from the approval rule. Audit it using **Claim → Trail → Ties → Mark → Tilt**.

> [!check]- Answer & Why  
> **Claim:** Employment length does not matter for repayment among future applicants, so it can be dropped.
>
> **Trail:** Someone had to apply, be approved, take the loan (the inner join) and have a recorded final status (`dropna()`).
>
> **Ties:**
>
> - Approval depends on both income and employment length, so it is a shared effect of the two.
> - Taking the loan may depend on what other offers a person had.
> - A missing status may mean the loan is still open, was transferred or was lost in record-keeping. Some of these may be linked to repayment.
>
> **Mark:** Approval is the clearest warning. A short-employment borrower got in **only** through high income. The comparison is therefore between unusually high-income short-tenure people and a broader mix of long-tenure people. Check the join and `dropna()` by counting who disappeared at each step.
>
> **Tilt:** If income and long employment both help repayment, higher income among short-tenure borrowers can **hide** the value of employment length. The direction of the other gates is unknown without more information.
>
> **What can still be learned:** Among high-income applicants, the rule admits both short and long tenure, so comparing them *at similar incomes* is more informative. That holds only if approval and the later gates do not also depend on unrecorded things linked to repayment. It says nothing about applicants with low income and short employment, because none were approved.
>
> **Why the test score doesn't rescue it:** The held-out rows passed through the same gates. The score describes performance on people like those already selected, not on all applicants.
>
> **What would help:** Recover the missing statuses. If it is ethically, legally and financially acceptable, approve a small random sample of applicants who would otherwise be rejected, with capped loan sizes, and track **all** of them.


# Base Rates: Out of Which Group?

## The Positive Test That Is Probably Wrong

## The Positive Test That Is Probably Wrong

### Advance Organizer

So far you have checked how a study can mislead through its comparison (confounding) and through who ends up in the data (selection). This unit covers a third trap, **dividing by the wrong group**.

It appears whenever something **sorts** people or things and raises a flag: a medical test, a spam filter, a fraud alert, a cheating detector. A **screening test** is a quick check run on many people to find the few who may have a condition. A **positive result** means the test says "yes, flagged". It does not mean good news.

**Refresher:** an "of those who…" question picks its denominator from the words after "of those who", so in a two-way table you slice the row or column that those words name.

> [!question] Entry Prediction  
> A clinic report says:
>
> *"Our new screening test is 90% accurate: it flags 90% of people who have the illness and clears 90% of people who don't. So a patient who tests positive almost certainly has it."*
>
> About 1 in 100 people screened has the illness. **Out of 100 people who test positive, about how many are really ill:** about 90, about 50, or about 10? Commit to one before reading on.

> [!check]- Answer & Why  
> **About 8**, so "about 10" is closest. The 90% describes how the test treats people whose health is already known. The question starts from the positive results, which is a different group with a different denominator. The next section counts it.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: screen 1,000 people

Treat the report's percentages as playing out exactly. These are long-run counts, used to keep the arithmetic clear.

| Step | Count | Why this step |
| --- | --- | --- |
| 1. How many are ill? | 1% of 1,000 = **10** | The illness rate fixes the size of each group before any testing. |
| 2. How many are healthy? | 1,000 − 10 = **990** | Everyone else can only be cleared correctly or flagged by mistake. |
| 3. Ill people flagged | 90% of 10 = **9** | The 90% applies to the ill group only. |
| 4. Healthy people flagged | 10% of 990 = **99** | Clearing 90% of healthy people leaves 10% flagged wrongly. |
| 5. All positives | 9 + 99 = **108** | A positive result can come from either group. |
| 6. Of those who tested positive, how many are ill? | 9 out of 108, about **8%** | The denominator is now the positives. |

The report turned 8% into "almost certainly".

#### A picture to hold on to

Imagine sweeping a huge haystack with a sensitive metal detector. A few needles are hidden in it, along with many scraps of foil. The detector beeps at most needles, but there is so much more foil that most beeps come from foil.

<!-- tapestry-visual:start id=ch04.it01.v1 -->
![A large haystack with a few needles and many foil scraps. A metal detector beeps mostly over foil, occasionally over a needle, and misses one needle.](Attachments/ch04_it01_v1.jpg)
*Most beeps come from foil because there is far more foil than there are needles.*
<!-- tapestry-visual:end id=ch04.it01.v1 -->

**How the picture maps:**

| Picture | Screening |
| --- | --- |
| Needle | Ill person |
| Foil scrap | Healthy person who gets flagged |
| Plain hay | Healthy person who is cleared |
| Beep | Positive result |
| Missed needle | Ill person the test clears |

**Where it breaks:** foil is visibly different once you dig it up, and it will set off the detector again. A wrongly flagged person may look just like an ill one until a different check is done, and a repeat test may or may not flag them again.

#### Representational: the same 1,000 as a two-way table

|  | Tests positive | Tests negative | Row total |
| --- | --- | --- | --- |
| **Ill** | 9 | 1 | 10 |
| **Healthy** | 99 | 891 | 990 |
| **Column total** | **108** | 892 | 1,000 |

- Slice the **Ill row**: of those who are ill, 9 out of 10 test positive (90%).
- Slice the **Positive column**: of those who test positive, 9 out of 108 are ill (about 8%).

The top-left cell, 9, is the same in both. Only the denominator changed.

#### Abstract: three numbers, three denominators

| Term | Plain meaning | Denominator | Here |
| --- | --- | --- | --- |
| **Base rate** | Share of the whole group that truly has the condition, before looking at any test | Everyone | 10 of 1,000 = 1% |
| **Detection rate of real cases** (sensitivity) | Share of real cases that get flagged | Those who **have** it | 9 of 10 = 90% |
| **False-alarm rate** | Share of non-cases that get flagged anyway | Those who **don't** have it | 99 of 990 = 10% |

The positive pile is fed by two streams. For $N$ people, with base rate $B$, sensitivity $S$ and false-alarm rate $F$:

$$
\text{true detections} = N \times B \times S
$$

$$
\text{false alarms} = N \times (1 - B) \times F
$$

**Invariant rule:** before trusting a flag, work out both streams and compare them. Then slice the positives.

### First-Principles Mechanism & Misconceptions

#### Why it happens

A percentage is a share **of something**, and its size in people depends on how big that something is. Here 10% of a large group (99 people) is far bigger than 90% of a tiny group (9 people).

A positive result also has more than one possible cause:

```mermaid
flowchart LR
    A["Real illness"] --> C["Positive result"]
    B["Something else that sets off the test"] --> C
```

The arrows run **into** the result. Seeing a positive result tells you that something set off the test, but not which cause did it. The illness and the result are associated, yet how strongly a flag points to illness depends on how common each cause is.

#### Misconception: "A 90% accurate test means a positive result is 90% likely to be right"

**Predict:** this test is right for 90% of ill people and 90% of healthy people. It is also right for 90% of everyone: $(9 + 891) / 1000 = 90\%$. Surely a positive is then 90% trustworthy?

**Refute:** the positive column holds 9 correct results and 99 wrong ones. The overall 90% is mostly made of the 891 healthy people correctly cleared, who are not in the positive column at all.

A further check: a useless "test" that says **negative to everyone** would be right for 990 of 1,000 people, or 99%. It scores higher on "accuracy" and finds nobody.

**Repair:** replace "How accurate is the test?" with "**Of those flagged, how many are real?**" To answer it you need the base rate, the detection rate and the false-alarm rate.

#### Misconception: "Screen far more people and the problem goes away"

Screen 100,000 instead of 1,000 and every count is 100 times larger: 900 true detections and 9,900 false alarms. The share of positives who are ill is still 900 out of 10,800, about 8%. More people do not change the mix.

#### Boundary conditions: when is a flag more trustworthy?

Keep the same test (90% detection, 10% false alarms) and change only the base rate, with 1,000 people each time.

| Base rate | True detections | False alarms | Of positives, share ill |
| --- | --- | --- | --- |
| 1% | 9 | 99 | about 8% |
| 10% | 90 | 90 | 50% |
| 50% | 450 | 50 | 90% |

- The "90% likely" answer happens to be right for **this** test when the base rate is 50%. It fails badly when the condition is rare.
- If the false-alarm rate were exactly zero, every positive would be real, however rare the condition.
- The base rate must match the group **actually tested**. People sent for testing because they have symptoms are a different group from everyone walking past a free screening booth.
- Detection and false-alarm rates can also differ between groups. A test tried only on very sick patients may catch fewer mild cases in ordinary use.

### Contrasting Cases

#### Worked case: a factory scanner with perfect detection

A scanner checks 10,000 parts. Of these, 0.5% are defective. It catches **100%** of defective parts and wrongly flags 2% of good ones.

1. Defective: 0.5% of 10,000 = 50. All 50 are flagged.
2. Good: 10,000 − 50 = 9,950.
3. False alarms: 2% of 9,950 = 199.
4. Of those flagged (50 + 199 = 249), 50 are defective, about **20%**.

Perfect detection did not rescue the flag, because detection says nothing about how many good parts get caught up.

#### Faded case: you finish it

> [!question] Email filter  
> Of 1,000 emails, 5% are scams. A filter flags 80% of scams and 10% of ordinary emails.
>
> - Scam emails: 50
> - Ordinary emails: 950
> - Scams flagged: ?
> - Ordinary emails flagged: ?
> - Of those flagged, share that are scams: ?

> [!check]- Answer & Why
>
> - Scams flagged: 80% of 50 = **40**.
> - Ordinary flagged: 10% of 950 = **95**.
> - Share: 40 out of 40 + 95 = 135, about **30%**.
>
> The 80% used the 50 scams as its denominator. The final question uses the 135 flagged emails. Most of the flagged pile is ordinary mail because the ordinary group is 19 times larger than the scam group.

#### Side by side, with a non-example

| Situation | Base rate | What happens | Is this the trap? |
| --- | --- | --- | --- |
| General screening for a rare illness | 1% | 9 real, 99 false | **Yes**, if someone quotes 90% as the trust in a positive |
| Same test, symptom clinic where half are ill | 50% | 450 real, 50 false | The quoted 90% happens to match here |
| **Non-example:** reviewers check all 200 flagged bank accounts and find 150 are fraud | Not needed | 150 of 200 = 75% | **No.** The flagged group was counted directly |

In the non-example, the question "of those flagged, how many are real?" already has its own numerator and denominator. You need the three-number method when a report gives you rates from the *other* direction.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A false-alarm rate (5%) is much smaller than a detection rate (95%). Explain how false alarms can still outnumber true detections.

> [!check]- Answer & Why  
> The two rates apply to groups of different sizes. If the condition is rare, the non-case group is huge, and 5% of it can be more people than 95% of the small real-case group. Comparing the percentages alone ignores the base rate.

> [!question] 2. Discrimination  
> Name each figure: base rate, detection rate, or false-alarm rate.
>
> - (a) "3% of bags with no banned item still set off the scanner."
> - (b) "2 in every 1,000 bags contain a banned item."
> - (c) "The scanner flags 97% of bags that contain a banned item."

> [!check]- Answer & Why
>
> - (a) **False-alarm rate.** Its denominator is bags *without* the item.
> - (b) **Base rate.** Its denominator is all bags, with no reference to the scanner.
> - (c) **Detection rate.** Its denominator is bags *with* the item.
>
> The words that name the denominator decide the answer, not the size of the number.

> [!question] 3. Novel transfer  
> Headline: *"Detector catches 95% of AI-copied essays, so a flagged student is 95% sure to have cheated."* The detector also flags 5% of honest essays. Suppose 2% of 2,000 essays are AI-copied.
>
> - (a) Does the headline's conclusion hold?
> - (b) Would checking 200,000 essays fix it?

> [!check]- Answer & Why  
> **(a) No.**
>
> - AI-copied: 2% of 2,000 = 40. Flagged: 95% of 40 = 38.
> - Honest: 1,960. Wrongly flagged: 5% of 1,960 = 98.
> - Of those flagged (136), 38 copied, about **28%**.
>
> Most flagged essays are honest, so a flag is a reason to look further, not proof. The headline used the detection rate, whose denominator is copied essays, to answer a question about flagged essays.
>
> **(b) No.** Both streams grow 100 times (3,800 and 9,800), so the share stays about 28%.

> [!question] 4. Spiral link: slicing the table
>
|  | Flagged | Not flagged | Total |
| --- | --- | --- | --- |
| Banned item | 18 | 2 | 20 |
| No banned item | 48 | 432 | 480 |
| Total | 66 | 434 | 500 |
>
> Find (a) of those with a banned item, the share flagged, and (b) of those flagged, the share with a banned item.

> [!check]- Answer & Why
>
> - (a) 18 out of 20 = **90%**. Slice the "Banned item" row.
> - (b) 18 out of 66, about **27%**. Slice the "Flagged" column.
>
> Both use the cell 18. They differ because "of those who…" picks a different denominator. Here (a) is the detection rate, and (b) is what a person holding a flag wants to know.

### Retention Anchors

**Primitives**

- **Base rate:** how common the condition is in the group tested.
- **Detection rate (sensitivity):** of real cases, the share flagged.
- **False-alarm rate:** of non-cases, the share flagged.

**Causal edges**

- Real condition → positive result ← other things that set off the test.
- Rarer condition → larger non-case group → false alarms take up more of the positive pile.

**Refuted**

- ✗ "90% accurate means a positive is 90% likely right." Check the positive column.
- ✗ "High overall accuracy means flags are trustworthy." A test that flags nobody can score 99%.
- ✗ "Testing more people fixes it." The counts grow, but the mix stays.

**One line to keep:** *Out of which group? Picture 1,000, split off the few, then count the flags from both sides.*

## Frequency Trees: Deriving Bayes by Counting

## Frequency Trees: Deriving Bayes by Counting

### Advance Organizer

**Goal.** Given a test, alarm or study result that says "yes", work out how often that "yes" is right. You will build the picture from head counts and then get the formula from it.

**What you need**

- **From the unit on the positive test that is probably wrong:** when a condition is rare, false alarms from the large group without it can outnumber the real detections.
- **Equation skill:** you can rearrange a single simple equation to find one unknown.

**When to use this procedure.** Use it when the truth is yes or no, the result is yes or no (a "positive" means the result said yes), and you have three numbers:

| Number | Question it answers |
| --- | --- |
| **Base rate** | Out of everyone checked, what share really has the thing? |
| **Detection rate** (sensitivity) | Of those who have it, what share test positive? |
| **False-alarm rate** | Of those who do *not* have it, what share test positive? |

> [!question] Entry Prediction  
> A headline says: "New test is 99% accurate." Here that means it catches 99% of real cases and falsely flags 1% of people without the condition. The condition affects 1 in 1,000 people tested.
>
> Someone tests positive. Is the chance they really have it closest to **99%, 50% or 10%**? Commit to an answer first.

> [!check]- Answer & Why  
> **Closest to 10%** (about 9%).
>
> Picture 100,000 people. 100 have the condition and 99 of them test positive. The other 99,900 don't, yet 1% of them (999 people) also test positive. Only 99 of the 1,098 positives are real.
>
> **Why 99% feels right:** 99% describes people who *have* the condition. The question is about people who *tested positive*, which is a different group.

---

### Conceptual Why + Worked Example

**The broken claim.** A bank reports: "Our fraud alarm catches 90% of fraud and wrongly flags only 5% of honest payments, so a flagged payment is very likely fraud." Fraud is 2% of payments. Does the claim hold?

The tool for checking it is a **natural-frequency tree**: start with a crowd of whole cases, split it by what is *really true*, then split each branch by what the *test said*. Every box holds a count.

| Step | Do this | Why it works |
| --- | --- | --- |
| 1 | Pick a round crowd: 10,000 payments | Any size gives the same final share; a big one avoids fractions of a payment |
| 2 | Split by truth: 2% of 10,000 = **200 fraud**, so **9,800 honest** | The other two rates are shares *of these groups*, so the groups must exist first |
| 3 | Split the fraud branch: 90% of 200 = **180 alarms**, 20 quiet | The detection rate applies only to fraud |
| 4 | Split the honest branch: 5% of 9,800 = **490 alarms**, 9,310 quiet | The false-alarm rate applies only to honest payments |
| 5 | Collect every alarm: 180 + 490 = **670** | A person seeing an alarm doesn't know which branch it came from |
| 6 | Divide: 180 / 670 ≈ **27%** | Of all alarms, this is the portion that is real |

```mermaid
flowchart TD
    A["10,000 payments"] -->|"2% fraud"| B["200 fraud"]
    A -->|"98% honest"| C["9,800 honest"]
    B -->|"90% caught"| D["180 alarms: REAL"]
    B -->|"10% missed"| E["20 quiet"]
    C -->|"5% flagged"| F["490 alarms: FALSE"]
    C -->|"95% passed"| G["9,310 quiet"]
    D --> H["670 alarms in all"]
    F --> H
```

The result of step 6 is the **share of positives that are real** (medical reports call it the *positive predictive value*). Here about 73% of alarms are false, so the bank's claim fails.

The lines in this tree mean "splits into". They are **not** causal arrows like those in a causal diagram.

#### The same counts as a two-way table

The four end boxes of the tree are the four cells of a table.

|  | Alarm | Quiet | Total |
| --- | --- | --- | --- |
| **Fraud** | 180 | 20 | 200 |
| **Honest** | 490 | 9,310 | 9,800 |
| **Total** | 670 | 9,330 | 10,000 |

This is your "of those who…" slicing again:

- **Of those who are fraud**, what share set off the alarm? Read across the row: 180 / 200 = 90%.
- **Of those who set off the alarm**, what share are fraud? Read down the column: 180 / 670 ≈ 27%.

The top number is 180 both times. The group you divide by changes.

#### From branches to one line

Replace the numbers with letters: $N$ for the crowd, $b$ for base rate, $s$ for detection rate and $f$ for false-alarm rate, with the rates written as decimals.

- Real positives (follow the top branches): $N \times b \times s$
- False positives (follow the other branches): $N \times (1-b) \times f$

You multiply along a path because it takes **a share of a share**. The second share is measured *inside* the first group.

Now divide the real positives by all positives:

$$
\text{share of positives that are real} = \frac{N\,b\,s}{N\,b\,s + N\,(1-b)\,f} = \frac{b\,s}{b\,s + (1-b)\,f}
$$

This is **Bayes' rule**. It is your tree written on one line.

**Check it:** $\dfrac{0.02 \times 0.90}{0.02 \times 0.90 + 0.98 \times 0.05} = \dfrac{0.018}{0.067} \approx 0.27$. It matches the count.

Two things to notice:

- **$N$ cancels.** Checking a million payments instead of 10,000 makes both alarm piles 100 times bigger and leaves the share unchanged.
- **The bottom is a weighted average.** It is the overall alarm rate: the two groups' alarm rates (90% and 5%), weighted by group size (2% and 98%). It comes to 6.7%. The honest group is so large that the overall rate sits close to *its* rate.

#### What happens as the base rate falls

Keep the same alarm (90% detection, 5% false alarms) and change only how common fraud is.

| Base rate | Real alarms per 10,000 | False alarms per 10,000 | Share of alarms that are real |
| --- | --- | --- | --- |
| 20% | 1,800 | 400 | about 82% |
| 2% | 180 | 490 | about 27% |
| 0.2% | 18 | 499 | about 3.5% |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 200" role="img" aria-label="Three equal bars representing all alarms. The real portion is 82 percent at a 20 percent base rate, 27 percent at 2 percent, and 3.5 percent at 0.2 percent.">  
<title>Real share of alarms as the base rate falls (svg_diagram)</title>  
<text x="0" y="18" font-size="14" font-weight="bold" fill="currentColor">Inside the alarm pile (svg_diagram)</text>  
<text x="0" y="55" font-size="13" fill="currentColor">Base rate 20%</text>  
<rect x="110" y="38" width="400" height="24" fill="`#9ca3af`" fill-opacity="0.35" stroke="currentColor" />  
<rect x="110" y="38" width="327" height="24" fill="`#2563eb`" />  
<text x="518" y="55" font-size="13" fill="currentColor">82%</text>  
<text x="0" y="95" font-size="13" fill="currentColor">Base rate 2%</text>  
<rect x="110" y="78" width="400" height="24" fill="`#9ca3af`" fill-opacity="0.35" stroke="currentColor" />  
<rect x="110" y="78" width="107" height="24" fill="`#2563eb`" />  
<text x="518" y="95" font-size="13" fill="currentColor">27%</text>  
<text x="0" y="135" font-size="13" fill="currentColor">Base rate 0.2%</text>  
<rect x="110" y="118" width="400" height="24" fill="`#9ca3af`" fill-opacity="0.35" stroke="currentColor" />  
<rect x="110" y="118" width="14" height="24" fill="`#2563eb`" />  
<text x="518" y="135" font-size="13" fill="currentColor">3.5%</text>  
<rect x="110" y="166" width="14" height="14" fill="`#2563eb`" />  
<text x="130" y="178" font-size="13" fill="currentColor">Real alarm</text>  
<rect x="240" y="166" width="14" height="14" fill="`#9ca3af`" fill-opacity="0.35" stroke="currentColor" />  
<text x="260" y="178" font-size="13" fill="currentColor">False alarm</text>  
</svg>

**Why it moves this way:** a falling base rate shrinks the real pile in step with it. The false pile barely changes, because almost everyone was already honest. It can never exceed 5% of the crowd (500 alarms).

> [!question] Predict: which lever helps more?  
> At a 0.2% base rate, you may make **one** upgrade: (A) raise detection from 90% to a perfect 100%, or (B) cut false alarms from 5% to 2.5%. Which raises the real share more?

> [!check]- Answer & Why  
> **B.**
>
> - A: real alarms go from 18 to 20, so the share is 20 / (20 + 499) ≈ **3.9%**.
> - B: false alarms drop to about 250, so the share is 18 / (18 + 250) ≈ **6.7%**.
>
> When the thing is rare, the alarm pile is mostly false alarms, so shrinking that pile matters most.

#### "But surely a very accurate test makes the base rate irrelevant?"

It does not. Take the 99% test from the Entry Prediction and change only the group being tested.

| Who is tested | Base rate | Share of positives that are real |
| --- | --- | --- |
| People with telling symptoms | 30% | about 98% |
| Everyone, symptoms or not | 0.1% | about 9% |

It is the same test giving the same "positive", with very different meanings. A better test lowers the base rate at which trouble starts, but does not remove the problem.

The one exception is a test with a false-alarm rate of **exactly zero**. Then every positive is real, however rare the condition (as long as the test catches some cases).

---

### Faded Example

A camera on a bottling line flags cracked bottles. It catches 96% of cracked bottles and wrongly flags 8% of good ones. Currently 5% of bottles are cracked.

> [!question] Fill in the missing steps
>
> 1. Crowd: 10,000 bottles.
> 2. Split by truth: 500 cracked and 9,500 good.
> 3. Cracked branch: 96% of 500 = 480 flagged.
> 4. Good branch: ______ flagged.
> 5. All flagged bottles: ______.
> 6. Share of flags that are real: ______.
> 7. Write steps 2 to 6 as one line using $b$, $s$ and $f$: ______.
> 8. A new supplier cuts cracked bottles to 1%. **Predict** up or down, then recount: ______.

> [!check]- Answer & Why  
> 4. 8% of 9,500 = **760**. The false-alarm rate applies to *good* bottles, not all 10,000.  
> 5. 480 + 760 = **1,240**. Flags come from both branches.  
> 6. 480 / 1,240 ≈ **39%**.  
> 7. $\dfrac{0.05 \times 0.96}{0.05 \times 0.96 + 0.95 \times 0.08} = \dfrac{0.048}{0.124} \approx 0.39$  
> 8. **Down.** Now 100 bottles are cracked (96 flagged) and 9,900 are good (792 flagged). The share is 96 / 888 ≈ **11%**.
>
> The camera did not get worse. Better bottles left it fewer real cracks to find among about as many false alarms.

---

### Boundary Conditions & Failure Modes

The arithmetic is exact for the numbers you feed it. It goes wrong when those numbers or the question don't fit.

| Failure | What goes wrong | What to do |
| --- | --- | --- |
| **Base rate from the wrong group** | A rate for clinic patients gets applied to the general public | Ask "out of which group did this case come?" |
| **Test rates from the wrong group** | Detection was measured only on severe, obvious cases, so it overstates how well mild ones are caught | Check that the group studied matches the group tested; testing more of the wrong group won't fix it |
| **Unclear results dropped** | Cases with no clear yes or no vanish, much like a completers-only analysis | Give them their own branch and count them |
| **Base rate unknown** | One confident answer hides a guess | Run the tree at a low and a high plausible base rate |
| **Treating a flag as a cause** | "The flag predicts it" becomes "the flagged feature causes it" | Keep predictive and causal claims separate |

**Testing twice.** A second positive can help a lot. In the Entry Prediction, the new crowd is the 1,098 first-time positives: 99 real and 999 false. Test them again and about 98 real and 10 false stay positive, so the share rises to about 91%.

This works **only if the second test's mistakes are unrelated to the first's**. If something in a person's blood fooled the first test, it may fool the repeat too.

#### Study results are "positives" too

| Source of the "yes" | What the design can help with | What it cannot promise |
| --- | --- | --- |
| **Randomized A/B test** (chance decides who sees which version) | Balances confounders on average | A "winner" can still be a false alarm; uneven dropout can bring selection back |
| **Natural experiment** (a rule or accident sorts people roughly by luck) | Can stand in for randomizing | Fails if the sorting was related to who the people were |
| **Regression headline** (a formula compares cases while holding listed variables fixed) | Holds measured confounders fixed, if the formula suits the data | Unmeasured confounding remains; a link is not automatically a cause |

If the design is flawed, ideas with no real effect get a "yes" more often than advertised. That raises $f$, and the share of findings that are real falls.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above. Draw your own tree.

> [!question] Unassisted problem  
> A watch app advertises: "Detects 98% of irregular heartbeats, so take every alert seriously: it's almost certainly right." It falsely alerts 3% of people with normal rhythm. Among its users, 0.5% have an irregular rhythm.
>
> 1. Build the tree and find the share of alerts that are real.
> 2. Check your answer with the one-line formula.
> 3. The app is now sold to teenagers, where the base rate is 0.1%. Predict the direction, then compute.
> 4. At what base rate would an alert be a 50–50 call?

> [!check]- Answer & Why  
> **1.** Take 100,000 users. 500 have it, and 490 are alerted. 99,500 don't, and 2,985 are alerted. The share is 490 / 3,475 ≈ **14%**. The advertised conclusion fails: about 6 of every 7 alerts are false.
>
> **2.** $\dfrac{0.005 \times 0.98}{0.005 \times 0.98 + 0.995 \times 0.03} \approx 0.14$
>
> **3.** **Down.** 100 have it (98 alerted) and 99,900 don't (2,997 alerted). The share is 98 / 3,095 ≈ **3%**.
>
> **4.** A 50–50 call means the two piles are equal:
>
> $$
> b\,s = (1-b)\,f \;\Rightarrow\; b\,(s+f) = f \;\Rightarrow\; b = \frac{f}{s+f} = \frac{0.03}{1.01} \approx 3\%
> $$
>
> Below about 3%, most alerts are false. An alert can still justify a follow-up check, because it raised the chance from 0.5% to about 14%. It is far from "almost certainly".

> [!question] Transfer: a new kind of "positive"  
> Many journals treat a result marked **p < 0.05** as a pass. Roughly, the rule is built so that an idea with *no* real effect still passes about 5% of the time, if the study is run as planned.
>
> Suppose 10% of the ideas a field tests are real, and studies detect a real one 80% of the time. (These are illustrative numbers.)
>
> 1. A study passes. What share of such passes are real?
> 2. A colleague says, "Make every study huge and passes will be trustworthy." With detection at 100%, what is the share?

> [!check]- Answer & Why  
> **1.** Out of 1,000 ideas, 100 are real and 80 pass. 900 are not, and 45 pass. The share is 80 / 125 = **64%**. So 36% of passing results are false here, not 5%.
>
> The 5% is "of the ideas with no effect, how many pass". The 36% is "of the passes, how many have no effect".
>
> **2.** 100 / (100 + 45) ≈ **69%**. A bigger study catches more real effects, but this pass rule still lets through 5% of the empty ideas.
>
> Size also does **not** remove bias. If the comparison is confounded, a huge study can detect the confounded gap very reliably and report it as a finding.

---

### Retention Anchors

**Decision triggers**

- "The test is X% accurate, so a positive means X%." → Draw the tree.
- An alarm, screen or "significant finding" for something rare. → Ask for the base rate.
- "Accurate" with no detail. → Ask for the detection rate and false-alarm rate separately.

**The procedure in five words:** crowd, truth, result, collect, divide.

**Invariants**

- Split by **truth first**, then by result.
- The bottom of the fraction holds **all** positives, real and false.
- Changing the crowd size doesn't change the answer.
- With the test rates fixed (and false alarms above zero), a **lower base rate means a lower share of real positives**.

**Error traps**

| Trap | Fix |
| --- | --- |
| Reporting the detection rate as the answer | Divide by those who tested positive, not by those who have it |
| Applying the false-alarm rate to the whole crowd | Apply it only to those **without** the thing |
| "A great test beats a low base rate" | Compare the real pile with the false pile |
| "More people tested will fix it" | $N$ cancels |

## The Prosecutor's Flipped Question

## The Prosecutor's Flipped Question

### Advance Organizer

In this chapter you keep asking **"out of which group?"** Last unit, you built frequency trees to find what share of positive results are real. This unit uses the same counting on a courtroom argument where two sentences sound alike but count inside different groups.

You need three things first:

- **Denominator:** the group a count comes out of.
- **Row versus column proportion:** one two-way table can be read across or down.
- **Frequency tree (refresher):** start with a whole number of people, split them into branches, and count who lands where.

All people, cases and numbers in this unit are invented for practice.

> [!question] Entry Prediction  
> A trace left at a crime scene matches a man named Ravi. A lab expert says that a person who did **not** leave the trace has only a 1 in 1,000,000 chance of matching.
>
> The prosecutor concludes: "So there is only a 1 in 1,000,000 chance that Ravi did not leave it."
>
> The city has 10,000,000 residents, any of whom could have left it, and nothing else is known. What is the chance Ravi did **not** leave it?
>
> A. 1 in 1,000,000 · B. About 10% · C. About 50% · D. About 90%

> [!check]- Answer & Why  
> **D, about 90%.** Around 10 residents who did not leave the trace would match anyway, plus the 1 who did. Ravi could be any of those 11. The count is built step by step below.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A flip you can already see

> [!question] Warm-up  
> Are these the same claim? "Most professional basketball players are tall." "Most tall people are professional basketball players."

> [!check]- Answer & Why  
> **No.** The first looks inside the small group of players. The second looks inside the huge group of tall people, nearly all of whom do something else. Swapping the group changes the answer.

The courtroom version is harder to spot because "match" and "innocent" don't come with an obvious picture of group sizes. So we draw one.

#### Step 2: Count the city

Assume the person who left the trace lives in the city, the lab always matches that person, and nothing else points to anyone.

- **Did not leave it:** 9,999,999 people. One in a million of them match, which is about **10 people** on average.
- **Left it:** 1 person, who matches.
- **Total who match:** about **11 people**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 260" width="100%" role="img" aria-label="Inside a city of ten million, eleven people match: one left the trace and ten did not">  
 <title>Who matches in the city (svg_diagram)</title>  
 <rect x="10" y="10" width="620" height="240" rx="10" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <text x="320" y="36" text-anchor="middle" font-size="15" fill="currentColor">All 10,000,000 residents (almost all do not match)</text>  
 <rect x="100" y="55" width="440" height="155" rx="10" fill="none" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 5" />  
 <text x="320" y="78" text-anchor="middle" font-size="14" fill="currentColor">The 11 who match</text>  
 <circle cx="175" cy="125" r="13" fill="`#d9822b`" />  
 <text x="175" y="185" text-anchor="middle" font-size="13" fill="currentColor">1 left the trace</text>  
 <g fill="`#5b8dbf`">  
 <circle cx="300" cy="112" r="13" /><circle cx="345" cy="112" r="13" /><circle cx="390" cy="112" r="13" /><circle cx="435" cy="112" r="13" /><circle cx="480" cy="112" r="13" />  
 <circle cx="300" cy="150" r="13" /><circle cx="345" cy="150" r="13" /><circle cx="390" cy="150" r="13" /><circle cx="435" cy="150" r="13" /><circle cx="480" cy="150" r="13" />  
 </g>  
 <text x="390" y="185" text-anchor="middle" font-size="13" fill="currentColor">10 did not</text>  
 <text x="320" y="236" text-anchor="middle" font-size="14" fill="currentColor">Inside the dashed box, 10 of 11 did not leave it (not to scale)</text>  
</svg>

The same count as a frequency tree:

```mermaid
flowchart TD
    A["10,000,000 residents"] --> B["1 left the trace"]
    A --> C["9,999,999 did not"]
    B --> D["1 match"]
    B --> E["0 non-matches"]
    C --> F["About 10 matches"]
    C --> G["About 9,999,989 non-matches"]
    D --> H["About 11 matches in all"]
    F --> H
```

#### Step 3: One table, two questions

|  | Match | No match | Total |
| --- | --- | --- | --- |
| Left the trace | 1 | 0 | 1 |
| Did not leave it | **10** | 9,999,989 | 9,999,999 |
| Total | 11 | 9,999,989 | 10,000,000 |

- **Read across the "did not" row:** of those who did not leave it, what share match? $10 / 9{,}999{,}999$, about 1 in 1,000,000.
- **Read down the "match" column:** of those who match, what share did not leave it? $10 / 11$, about 91%.

The top number is the same **10**. The bottom number is completely different.

#### Step 4: Name the pattern

A **conditional chance** is a chance worked out inside one named group. The word "given" names that group. In symbols, the bar $\mid$ means "given." Here "innocent" is shorthand for "did not leave the trace."

$$
P(\text{match}\mid\text{innocent}) \approx \frac{1}{1{,}000{,}000} \qquad P(\text{innocent}\mid\text{match}) \approx \frac{10}{11}
$$

A **flipped conditional** swaps the group you count inside with the thing you count.

The **prosecutor's fallacy** (a fallacy is a reasoning mistake) treats the chance of the evidence *given innocence* as if it were the chance of innocence *given the evidence*.

**The rule that carries over to any case:**

$$
\text{chance innocent, given a match}=\frac{\text{innocent matches}}{\text{innocent matches}+\text{true matches}}
$$

#### Worked Example: a locked storeroom

The same kind of trace is found in a storeroom. Other evidence shows that it was left by one of 1,000 staff who hold keys. The match chance is still 1 in 1,000,000.

| Step | Count | Why this step |
| --- | --- | --- |
| 1. Fix the group | 1,000 key holders | The other evidence rules out everyone else |
| 2. Innocent people | 999 | One of the 1,000 left the trace |
| 3. Innocent matches | $999 / 1{,}000{,}000 \approx 0.001$ | Apply the match chance only to innocent people |
| 4. True matches | 1 | The lab always matches the true source |
| 5. Innocent share of matches | $0.001 / 1.001 \approx 0.1\%$ | Now count inside the matches |

An average of 0.001 means that across 1,000 storerooms like this, you would expect about 1 innocent match in total.

The evidence against the matching person is now very strong. The prosecutor's figure is still wrong: the answer is about 1 in 1,000, not 1 in 1,000,000.

#### Faded Example: your turn

> [!question] Fill the blanks  
> A region has 4,000,000 residents. The match chance for an innocent person is 1 in 100,000. The true source lives there, the lab always matches that person, and nothing else is known.
>
> 1. Innocent people: 3,999,999
> 2. Expected innocent matches: ____
> 3. Total matches: ____
> 4. Chance a matching person is innocent: ____

> [!check]- Answer & Why  
> 2. **About 40**, because $3{,}999{,}999 / 100{,}000 \approx 40$.  
> 3. **About 41**, the 40 innocent matches plus the 1 true source.  
> 4. **40/41, about 98%.** You count inside the matches, so 41 is the denominator, not 4,000,000.

### First-Principles Mechanism & Misconceptions

#### Why the flip fails

Both questions count the same overlap: people who are innocent **and** match. They divide it by different groups. "All innocent people" is enormous, while "all matching people" is tiny. There is no reason the two shares should be equal.

This connects to last unit's terms. A match is a **positive result**, 1 in 1,000,000 is the **false-alarm rate**, and the **base rate** before any evidence is 1 true source in 10,000,000 residents.

#### Misconception: "One in a million match means one in a million chance of innocence"

> [!question] Predict  
> Suppose all 10,000,000 residents were tested. Could the prosecutor's sentence be true of every person who matched?

> [!check]- Answer & Why  
> **Refute:** about 11 people would match. The prosecutor could say of each one, "there is only a one in a million chance this person is innocent." But only one of them left the trace, so about 10 of the people described that way are innocent. The sentence cannot be right.
>
> **Repair:** say, "**If** Ravi did not leave the trace, the chance he would match anyway is 1 in 1,000,000." Then ask how many others could also match.

#### The opposite mistake: "So the match is worthless"

It is not. Before the match, Ravi's chance of being the source was 1 in 10,000,000. Afterwards it is about 1 in 11. That is strong evidence, but it is not enough by itself.

#### A bigger group does not rescue the argument

| People who could have left it | Expected innocent matches | Chance a matching person is innocent |
| --- | --- | --- |
| 1,000 | 0.001 | About 0.1% |
| 1,000,000 | 1 | About 50% |
| 10,000,000 | 10 | About 91% |
| 100,000,000 | 100 | About 99% |

Searching more people turns up more coincidental matches.

#### Boundary conditions: check these before using the numbers

- **Other evidence changes the group.** It has to be real evidence that narrows who could have done it. If police found Ravi only by searching a large list for a match, the match is the filter that picked him.
- **Lab mistakes count too.** A mix-up is another route to a false match, so the overall false-alarm rate can be higher than the quoted figure.
- **Relatives may differ.** For inherited features such as DNA, close relatives have a higher chance of matching than unrelated people.
- **Source is not the same as guilty.** Someone may have left a trace for an innocent reason. A match links a person to a trace and does not show that the person caused the harm.
- **"About 10" is an average.** One particular city could have somewhat more or fewer.

### Contrasting Cases

A subscription app reports: "80% of people who cancelled had opened the help page."

|  | Cancelled | Stayed | Total |
| --- | --- | --- | --- |
| Opened help | 400 | 3,600 | 4,000 |
| Did not open help | 100 | 5,900 | 6,000 |
| Total | 500 | 9,500 | 10,000 |

Of cancellers, $400/500 = 80\%$ opened help. Of help openers, only $400/4{,}000 = 10\%$ cancelled.

| Case | Claim | Verdict | What decides it |
| --- | --- | --- | --- |
| City trace | "Match, so 1 in a million innocent" | Flipped | 10 of about 11 matches are innocent |
| App report | "80% of help openers cancel" | Flipped | The data show 80% of cancellers opened help |
| Expert (non-example) | "1 in a million innocent people would match" | Not flipped | The stated group, innocent people, fits the number |

The app table does show an association: 10% of help openers cancelled, compared with about 1.7% of others. It does not show that the help page **causes** cancelling. A billing problem could send people to the help page and also make them cancel, which is a common cause.

### Exit Check (Unassisted Production)

Answer each one before opening it. If Question 1 is hard to explain, go back to the table in Step 3.

> [!question] 1. Mechanism recall  
> Why can "chance of a match if innocent" be tiny while "chance of innocence if matched" is large?

> [!check]- Answer & Why  
> They share a top number (innocent people who match) but have different denominators. One divides by all innocent people, a huge group. The other divides by all matching people, a small group that can consist mostly of innocent ones.

> [!question] 2. Discrimination  
> For each statement, say which group you are counting inside.
>
> a. "1 in 500 healthy people test positive."  
> b. "1 in 500 positive tests come from healthy people."  
> c. "A matching person is very unlikely to be innocent."

> [!check]- Answer & Why  
> a. **Healthy people.** This is the chance of a positive, given healthy.  
> b. **Positive tests.** This is the chance of healthy, given positive, the flip of (a).  
> c. **Matching people.** This is a claim about innocence given a match, and a match chance alone cannot support it.

> [!question] 3. Novel transfer  
> A school checks 50,000 essays, of which 100 were copied. Its software flags every copied essay and also flags 1 in 1,000 honest ones. A teacher says, "This essay was flagged, so there is a 99.9% chance it was copied." Judge the claim.

> [!check]- Answer & Why  
> **The claim is flipped.** Honest essays number 49,900, giving about 50 false flags. Add 100 true flags for about 150 in all. A flagged essay is honest with chance $50/150$, about 33%, so the chance it was copied is about **67%**, not 99.9%. The flag justifies a closer look, not a verdict.

> [!question] 4. Spiral link: "Of those who…"
>
|  | Late | On time | Total |
| --- | --- | --- | --- |
| Cycled | 6 | 54 | 60 |
| Did not cycle | 24 | 116 | 140 |
| Total | 30 | 170 | 200 |
>
> Find (a) of those who were late, the share who cycled, and (b) of those who cycled, the share who were late.

> [!check]- Answer & Why  
> a. $6/30 = 20\%$. "Those who were late" names the Late column.  
> b. $6/60 = 10\%$. "Those who cycled" names the Cycled row.
>
> The cell is the same and the denominator changes. That is the same move as separating the two courtroom questions.

### Retention Anchors

- **First question:** out of which group?
- **Flipped conditional:** same overlap, different denominator.
- **Prosecutor's fallacy:** reading $P(\text{match}\mid\text{innocent})$ as $P(\text{innocent}\mid\text{match})$.
- **Counting route:** fix the group → count innocent matches → add true matches → find the innocent share.
- **Causal edges:** larger group of innocent people searched → more coincidental matches. Better independent evidence → smaller group to consider.
- **Refuted:** "one in a million match" does not mean "one in a million chance of innocence."
- **Also refuted:** a match that is not proof can still be strong evidence.

## 'Doubles Your Risk!' Of What?

## 'Doubles Your Risk!' Of What?

### Advance Organizer

You are in Chapter 4, *Base Rates: Out of Which Group?* This unit turns a dramatic headline into a count of people.

**What you already have:**

- A positive test can mislead when you ignore the **base rate**, which is how common the thing was to begin with.
- One change can be reported as a **gap** (percentage points) or as a **multiple** (relative change).
- A causal effect compares what happened with what **would have happened otherwise**.

**The problem:** "Doubles your risk!" gives a multiple and hides the starting point. Here, **risk** means the share of a group that gets a particular bad outcome within a stated time.

> [!question] Entry Prediction  
> A headline says a new pill **doubles** the risk of a blood clot. If 7,000 people switch to it, how many **extra** people will get a clot? Assume the pill really causes the increase.
>
> (a) About 7,000 (b) About 3,500 (c) Exactly 1 (d) The headline cannot tell you

> [!check]- Answer & Why  
> **(d).** "Doubles" means "multiply the starting number by 2", and the starting number is missing.
>
> If 1 in 7,000 had a clot before, doubling adds 1 person. If 700 in 7,000 had one before, doubling adds 700. Both deserve the same headline.

---

### Concrete-to-Abstract Model

#### A real case: the 1995 pill warning

In 1995, a UK safety committee warned that newer ("third-generation") contraceptive pills doubled the risk of a type of blood clot. The underlying figures were about 1 clot per 7,000 women on the older pills and 2 per 7,000 on the newer ones, per year. [stat.berkeley.edu](https://www.stat.berkeley.edu/~aldous/157/Papers/health_stats.pdf)[aiha](https://www.aiha.org/blog/frequencies-and-fact-boxes-techniques-in-science-communication?amp)

| How it can be said | Calculation | Result |
| --- | --- | --- |
| Multiple | 2 ÷ 1 | "Risk doubled" (100% higher) |
| Gap | 2 − 1, out of 7,000 | 1 extra woman per 7,000 |

Both rows are true. Many women stopped taking the pill, and an estimated 13,000 additional abortions followed in England and Wales the next year. [stat.berkeley.edu](https://www.stat.berkeley.edu/~aldous/157/Papers/health_stats.pdf)

#### Picture it: same multiple, different crowd

The next picture uses made-up numbers. Each square is one person out of 100.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 310" width="100%" role="img" aria-label="Two grids of 100 people. In the first, a doubled risk adds 1 person. In the second, a doubled risk adds 20 people.">  
<title>Same "doubled" headline, different number of extra people (svg_diagram)</title>  
<rect x="0" y="0" width="480" height="310" rx="8" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="13" fill="`#1a202c`" text-anchor="middle">  
<text x="240" y="20" font-weight="bold">Both "DOUBLED" (svg_diagram)</text>  
<text x="120" y="48">Rare outcome</text>  
<text x="360" y="48">Common outcome</text>  
<text x="120" y="278">1 → 2 per 100: 1 extra</text>  
<text x="360" y="278">20 → 40 per 100: 20 extra</text>  
<text x="240" y="300">Blue: happens without the exposure · Orange: extra</text>  
</g>  
<rect x="20" y="60" width="200" height="200" fill="url(#nntGray)" />  
<rect x="20" y="60" width="20" height="20" fill="url(#nntBlue)" />  
<rect x="40" y="60" width="20" height="20" fill="url(#nntOrange)" />  
<rect x="260" y="60" width="200" height="200" fill="url(#nntGray)" />  
<rect x="260" y="60" width="200" height="40" fill="url(#nntBlue)" />  
<rect x="260" y="100" width="200" height="40" fill="url(#nntOrange)" />  
</svg>

The orange area is what changes people's lives. Its size depends on the multiple **and** on the blue area.

#### Name the parts

- **Baseline risk:** the risk **without** the treatment or exposure, read from the comparison group. It is the base rate of the outcome.
- **Absolute risk change:** risk with it minus risk without it. This is your percentage-point gap, counted here as people per 1,000.
- **Number needed to treat (NNT):** how many people must get the treatment for there to be one fewer bad outcome.

You can derive NNT without memorizing it. Suppose treating 1,000 people prevents 20 bad outcomes. Split the 1,000 into 20 equal teams, one for each prevented outcome. Each team has 50 people, so you treat 50 per outcome prevented.

$$
\text{NNT} = \frac{1000}{\text{fewer cases per 1,000 treated}}
$$

For a harm, the same division uses **extra** cases and is called the **number needed to harm (NNH)**.

**The invariant:** a multiple becomes a count of people only after you attach it to a baseline.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example

*Invented study:* A coin flip decides which adults get a drug. The headline reads **"Drug cuts heart attacks by 25%!"** Without the drug, 80 per 1,000 had a heart attack over 5 years.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Check the causal claim | The researchers assigned the drug | People did not choose it, so their habits did not sort them into groups |
| 2. Find the baseline | 80 per 1,000 | The 25% is 25% **of this** |
| 3. Find the risk with the drug | 25% of 80 is 20, and 80 − 20 = 60 per 1,000 | Turns the multiple into people |
| 4. Subtract | 80 − 60 = **20 fewer per 1,000** (2 percentage points) | This is the absolute risk change |
| 5. Derive NNT | 1,000 ÷ 20 = **50** | One team of 50 per prevented heart attack |

**Full sentence:** "For adults like these, treating 50 people for 5 years means about 1 fewer heart attack."

**Change only the baseline.** Take people whose risk is 8 per 1,000, and *assume* the drug still cuts it by 25%. The risk becomes 6 per 1,000, the gap is 2, and the NNT is 1,000 ÷ 2 = **500**. The headline is identical, but you treat ten times as many people for one benefit.

> [!question] Faded Step A: finish the last two moves  
> A coin flip decides who uses a nasal spray for one winter. Without it, 200 per 1,000 catch a cold. The spray cuts colds by 30%, so **with** it, 140 per 1,000 catch one.
>
> Find the absolute risk change and the NNT.

> [!check]- Answer & Why  
> **Change:** 200 − 140 = **60 fewer per 1,000**. You subtract the two risks because only the difference is people the spray spared.
>
> **NNT:** 1,000 ÷ 60 = 16.7, so about **17**. By convention you round up for a benefit, since you cannot treat part of a person.

> [!question] Faded Step B: now the side effect  
> The heart drug from the worked example also **doubles** serious stomach bleeding, from 3 per 1,000 without it over 5 years.
>
> Find the NNH. Then compare harm and benefit in the high-risk group (baseline 80) and the low-risk group (baseline 8). Assume both groups have the same bleeding risk.

> [!check]- Answer & Why  
> Bleeding goes from 3 to 6 per 1,000, which is **3 extra**. NNH = 1,000 ÷ 3, about **333**.
>
| Per 1,000 treated | Heart attacks prevented | Extra bleeds |
| --- | --- | --- |
| High-risk | 20 | 3 |
| Low-risk | 2 | 3 |
>
> "Doubles bleeding" sounds far worse than "cuts heart attacks by 25%". In the high-risk group, the benefit still outnumbers the harm. In the low-risk group, extra bleeds outnumber prevented heart attacks. How serious each outcome is also matters, and counting alone does not settle that.

#### Misconception: "A big relative risk means a big danger to me"

| Headline (invented, both causal) | Without → with | Extra cases | One extra case per |
| --- | --- | --- | --- |
| "TRIPLES your risk!" | 1 → 3 per 100,000 | 2 per 100,000 | 50,000 people |
| "Raises risk 10%" | 200 → 220 per 1,000 | 20 per 1,000 | 50 people |

The quieter headline affects **1,000 times** as many people per head.

NNT also cannot name **who** benefits. An NNT of 50 describes an average causal effect across a group. You never see what would have happened to one person both ways.

#### Misconception: "I computed an NNT, so the effect is real"

*Invented broken study:* 10,000 people who chose to take a vitamin are compared with 10,000 who did not. Heart attacks run at 30 versus 50 per 1,000. The arithmetic gives 20 fewer per 1,000 and an "NNT" of 50.

Now slice by exercise:

| Slice | Vitamin takers: heart attacks / people | Non-takers: heart attacks / people | Risk per 1,000 |
| --- | --- | --- | --- |
| Exercisers | 150 / 7,500 | 50 / 2,500 | 20 vs 20 |
| Non-exercisers | 150 / 2,500 | 450 / 7,500 | 60 vs 60 |
| **Pooled** | **300 / 10,000** | **500 / 10,000** | **30 vs 50** |

```mermaid
flowchart TD
    E[Exercises regularly] --> V[Chooses to take vitamin]
    E --> H[Heart attack risk]
```

There is no arrow from the vitamin to heart attacks. Exercise is a **confounder**: the takers included more exercisers. Within each slice the gap is zero, so the "NNT of 50" describes no treatment effect at all.

A study 100 times larger with the same mix would show the same 30 versus 50. **More people does not remove confounding.**

---

### Exit Check (Production & Transfer)

> [!question] 1. An A/B test from an online shop  
> A coin flip decides whether each visitor sees the old or new checkout button. The report says **"New button lifts purchases 50%!"** The old button produced 4 purchases per 1,000 visitors.
>
> Write the absolute change, the number of visitors who must see the new button per extra purchase, and one sentence explaining why "50%" alone was not enough.

> [!check]- Answer & Why  
> **With the new button:** 4 + 2 = 6 per 1,000.  
> **Absolute change:** **2 extra per 1,000** (0.2 percentage points).  
> **Visitors per extra purchase:** 1,000 ÷ 2 = **500**. This is the NNT idea applied to a button.
>
> **Why:** 50% is a share of the baseline. On a baseline of 4 it adds 2 purchases per 1,000, but on a baseline of 400 it would add 200. A shop might still value 2 per 1,000 if it has millions of visitors.

> [!question] 2. A survey headline  
> **"Standing desks HALVE back pain!"** A survey found back pain in 50 per 1,000 people who had chosen a standing desk and 100 per 1,000 who had not.
>
> Should you report "give 20 people a standing desk to prevent one case"? Explain the cause-and-effect problem.

> [!check]- Answer & Why  
> **No.** The division is correct (100 − 50 = 50, and 1,000 ÷ 50 = 20), but the causal assumption behind it is unsupported.
>
> People chose their desks. Those who choose standing desks may already exercise more, and exercise may lower back pain. That is healthy-user bias, and it would inflate the apparent benefit.
>
> To judge the claim, compare desk users with non-users within slices of similar exercise, keeping in mind that unmeasured differences can remain. Better still, run a trial where a coin flip assigns the desks.

---

### Retention Anchors

**Core primitives**

- **Baseline risk:** how often the outcome happens without the exposure.
- **Absolute risk change:** risk with minus risk without.
- **NNT or NNH:** 1,000 divided by the change per 1,000.

**The chain:** causal support → baseline → risk with → gap → NNT.

**Causal edges**

- With the same relative change, a higher baseline means a larger gap.
- A larger gap means a smaller NNT.

**Boundary conditions**

| Source of the number | What to check before using the NNT |
| --- | --- |
| Trial assigned by coin flip | It applies to similar people, the same outcome and the same time span. Dropout can still damage the comparison. |
| Natural experiment (an outside event decided who was exposed) | Would the groups have matched anyway? Does the result carry over to people unlike those affected? |
| Regression (a method that compares while holding listed variables fixed) | Unmeasured confounders can remain, and holding a mediator fixed can block part of the effect. You still need a baseline. |

If the gap is zero, there is no NNT. If the headline gives no baseline, your answer is: **"Doubles from what?"**

## Chapter 4 Synthesis: Base Rates: Out of Which Group?

Every percentage is a share **of some group**. In this chapter, mistakes come from losing track of that group, or from quoting a relative change without its starting point.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    Q["Ask: out of which group?"] --> BR["Base rate in the group"]
    BR --> CASES["Number of real cases"]
    BR --> NON["Number of non-cases"]
    CASES -->|"times detection rate"| TP["Real positives"]
    NON -->|"times false-alarm rate"| FP["False positives"]
    TP --> SHARE["Share of positives that are real"]
    FP --> SHARE
    SEARCH["Search more innocent people for one culprit"] --> NON
    EVID["Independent evidence narrows the group"] --> BR
    SHARE --> ACT["How many flagged people can benefit from action"]
    CAUSE["Causal support for an effect"] --> GAP["Absolute risk change"]
    BASE["Baseline risk"] --> GAP
    REL["Relative change such as doubles or halves"] --> GAP
    GAP --> NNT["NNT or NNH"]
    ACT --> NET["Real-world payoff and harm"]
    NNT --> NET
    FLIP["Flipped conditional: wrong denominator"] -.->|"misreads"| SHARE
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when you ask… | Use B when you ask… | Failure mode |
| --- | --- | --- | --- |
| **A:** Detection rate **B:** Share of positives that are real | "Of real cases, how many get flagged?" | "Of flagged people, how many are real cases?" | Quoting "detects 90%" as "a positive is 90% likely right" |
| **A:** False-alarm rate **B:** Share of positives that are false | "Of non-cases, how many get flagged?" | "Of flagged people, how many are non-cases?" | The prosecutor's fallacy |
| **A:** Overall accuracy **B:** Share of positives that are real | "Of everyone, how many were sorted correctly?" | "How far can I trust a flag?" | A rare condition lets a useless test score high accuracy |
| **A:** Relative change **B:** Absolute change | "How many times as large is the risk?" | "How many more or fewer people per 1,000?" | "Doubles!" sounds large even when the gap is tiny |
| **A:** Base rate **B:** Baseline risk | "How common is the condition in the group tested?" | "How often does the outcome happen without the exposure?" | Plugging in a number from a different group |
| **A:** Screening more of the same population **B:** Searching more innocent people for one culprit | Cases and non-cases grow together, so the mix stays | Only non-cases grow, so the share of true matches falls | Assuming "a bigger search" always works the same way |

### Interleaved Practice Set

> [!question] Problem 1: Screen, then treat  
> A condition affects 20 in 1,000 people. A test detects 90% of cases and has a 5% false-alarm rate. In a coin-flip trial among people **with** the condition, a drug cut the 5-year risk of a complication from 10% to 5%.
>
> Everyone who tests positive gets the drug. How many people are treated for each complication prevented? Assume the drug does nothing for people without the condition.

> [!check]- Answer & Why  
> **Tree, per 1,000 screened:**
>
> - 20 have the condition, and 18 test positive.
> - 980 don't, and 49 test positive.
> - 67 are treated, of whom only 18 (about 27%) have the condition.
>
> **Benefit:** the risk gap is 5 percentage points, so 18 × 0.05 = 0.9 complications prevented.
>
> **Answer:** 67 ÷ 0.9 ≈ **74 treated per complication prevented**.
>
> **Why:** the trial's NNT is 1,000 ÷ 50 = 20, but that applies to people who **have** the condition. False positives add treated people without adding benefit. This also assumes that cases found by screening resemble the trial's patients.

> [!question] Problem 2: The database hit  
> A DNA profile matches 1 in 100,000 innocent, unrelated people. Police search 500,000 records and get a hit. The prosecutor says, "There is only a 1 in 100,000 chance this person is innocent." The defense says, "So the match is worthless."
>
> Who is right? Assume the culprit is in the database, would certainly match, and there is no other evidence.

> [!check]- Answer & Why  
> **Neither.**
>
> - Expected innocent matches: about 500,000 × 1/100,000 = **5**.
> - True matches: **1**.
> - With nothing else to separate the matching people, the chance that a given one is innocent is about 5/6, or **83%**.
>
> The prosecutor flipped the conditional. The defense is also wrong: the match shrank the field from 500,000 people to about 6.
>
> **Extension:** if independent evidence had already narrowed the field to 200 people including the culprit, expected innocent matches would be about 199/100,000 = 0.002. The innocent share among matches would then be about **0.2%**.

> [!question] Problem 3: "Half the false alarms!"  
> A condition affects 10 in 1,000 people. A test detects 90% of cases. An upgrade cuts its false-alarm rate from 10% to 5%, with detection unchanged. Does this halve the chance that a positive is wrong? Use a crowd of 2,000.

> [!check]- Answer & Why  
> There are 20 cases (18 flagged) and 1,980 non-cases.
>
|  | False positives | Share of positives that are real | Share that are wrong |
| --- | --- | --- | --- |
| Before | 198 | 18/216 ≈ 8% | 92% |
| After | 99 | 18/117 ≈ 15% | 85% |
>
> **No.** The number of false alarms halves, but the share of positives that are wrong falls only from 92% to 85%. "Halves" was out of the **non-cases**, not out of the positives. In absolute terms, there are 99 fewer false alarms per 2,000 screened.

> [!question] Problem 4: Same headline, two patients  
> "Drug doubles clot risk!" The finding comes from a regression study. The yearly baseline is 2 in 10,000 for a young, healthy group and 30 in 1,000 for a high-risk group. Assume the doubling holds in both. Find each NNH and say what you would still question.

> [!check]- Answer & Why
>
| Group | Risk per 1,000, without → with | Gap per 1,000 | NNH for one year |
| --- | --- | --- | --- |
| Young, healthy | 0.2 → 0.4 | 0.2 | **5,000** |
| High-risk | 30 → 60 | 30 | **about 33** |
>
> **Still question:**
>
> - **Causation:** unmeasured confounders may remain after regression, so these NNH values hold only if the effect is causal.
> - **Transfer:** "doubling in both groups" was an assumption you were given. Check it before relying on it.
> - **Benefit:** harm alone can't settle whether to take the drug.

### Novel Transfer Challenge

> [!question] The AI-writing detector  
> A school runs 2,000 essays through a detector. About 5% were AI-written. The detector catches 90% of those and falsely flags 2% of honest essays.
>
> 1. The vendor says, "A flagged student has only a 2% chance of being innocent." Check this.
> 2. For students writing in a second language, the false-alarm rate is 10%. With the same base rate and detection rate, what share of their flags are innocent?
> 3. The school adds an oral check for flagged students. It confirms AI use for 80% of actual users and wrongly confirms it for 10% of honest students. Assume its errors are independent of the detector's. Among the original 2,000, what share of **confirmed** students are innocent, and what is the cost of this step?
> 4. The vendor adds, "AI use fell from 10% to 5% the year after schools adopted our tool." Can you compute an NNT from this?

> [!check]- Answer & Why  
> **1. False.** There are 100 AI essays (90 flagged) and 1,900 honest ones (38 flagged). The innocent share is 38/128 ≈ **30%**. The 2% is the share of **honest essays** that get flagged.
>
> **2.** Picture 200 such essays: 10 AI (9 flagged) and 190 honest (19 flagged). The innocent share is 19/28 ≈ **68%**. Most flags in this group are wrong, so one overall figure hides a serious unfairness.
>
> **3.** Of the 90 real flags, 72 are confirmed. Of the 38 false flags, about 4 are confirmed. The innocent share is about 4/76, or **5%**.
>
> The cost is that 18 more AI users slip through, for 28 missed out of 100. Independent evidence makes a confirmation far more trustworthy, but catches fewer users. If the oral check also penalized second-language speakers, the independence assumption could fail and 5% would be too optimistic.
>
> **4. Not yet.** The absolute drop is 5 per 100, but a before-and-after figure with no comparison group does not show that the tool caused it. Rules or assignment formats may have changed, and you need to know how AI use was measured. If the detector itself did the measuring, students may simply have learned to evade it. Establish causal support first, then use the gap.


# Noise: What Luck Alone Can Do

## Deal Again: Same Deck, Different Results

## Deal Again: Same Deck, Different Results

### Advance Organizer

A shop shows 10 visitors an old checkout button (A) and 10 others a new one (B). A coin flip decides which button each visitor sees. With A, 4 buy. With B, 6 buy. The report announces: **"New button lifts sales by 50%!"**

The arithmetic is right, because 6 is 50% more than 4. The open question is whether the *button* made the difference.

You already know several rivals to "the button did it": a common cause, reverse causation, and a filter on who got counted. This chapter studies another rival, **luck**.

| What can put a gap in your data? | Where you meet it |
| --- | --- |
| A real causal effect | The claim being tested |
| A confounder (a third thing that affects both) | Earlier units |
| A selection filter (who got into the data) | Earlier units |
| **The luck of who happened to be counted** | **This unit** |

**Two refreshers.** A count means little without its group size: 6 out of 10 and 6 out of 1,000 are very different. A *chance* is the share of times something happens over many, many repeats.

> [!question] Entry Prediction  
> A small deck has 20 cards: **8 red and 12 black**, so 40% are red. You shuffle, deal 10 cards, count the red ones, and put all the cards back. You do this 100 times.
>
> In about how many of the 100 deals will you see **exactly 4 red** (exactly 40%)?
>
> A) Nearly all 100 B) About 90 C) About 35 D) About 5
>
> Write down your choice and one reason before reading on.

> [!check]- Answer & Why  
> **C, about 35.** Four red is the single most common result, yet most deals give some other count. The shuffle decides which 10 cards you see, and many different mixes can land in your hand.
>
> If you chose A or B, you expected a hand to be a small copy of the deck. The rest of this unit replaces that picture.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete, the cards on the table

If you have playing cards, take 8 red and 12 black and try it. Here is one illustrative record of 12 deals. All cards went back and were shuffled after every deal.

| Deal | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Red cards (of 10) | 5 | 4 | 3 | 5 | 4 | 4 | 6 | 4 | 5 | 4 | 2 | 3 |
| Percent red | 50 | 40 | 30 | 50 | 40 | 40 | 60 | 40 | 50 | 40 | 20 | 30 |

The deck never changed, yet the hands ran from 20% red to 60% red.

#### Step 2: Representational, stack the results

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 230" role="img" aria-label="Dot plot of twelve deals. One deal gave 2 red cards, two gave 3, five gave 4, three gave 5, and one gave 6. The true value is 4.">  
 <title>Twelve deals from one unchanged deck (svg_diagram)</title>  
 <text x="260" y="20" text-anchor="middle" font-size="14" font-weight="bold" fill="currentColor">Twelve deals, one unchanged deck (svg_diagram)</text>  
 <line x1="260" y1="50" x2="260" y2="170" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
 <text x="260" y="44" text-anchor="middle" font-size="12" fill="currentColor">true value: 4 red</text>  
 <line x1="40" y1="170" x2="480" y2="170" stroke="currentColor" stroke-width="1.5" />  
 <g fill="`#3b82f6`">  
 <circle cx="160" cy="157" r="9" />  
 <circle cx="210" cy="157" r="9" /><circle cx="210" cy="136" r="9" />  
 <circle cx="260" cy="157" r="9" /><circle cx="260" cy="136" r="9" /><circle cx="260" cy="115" r="9" /><circle cx="260" cy="94" r="9" /><circle cx="260" cy="73" r="9" />  
 <circle cx="310" cy="157" r="9" /><circle cx="310" cy="136" r="9" /><circle cx="310" cy="115" r="9" />  
 <circle cx="360" cy="157" r="9" />  
 </g>  
 <g font-size="12" text-anchor="middle" fill="currentColor">  
 <text x="60" y="190">0</text><text x="110" y="190">1</text><text x="160" y="190">2</text><text x="210" y="190">3</text><text x="260" y="190">4</text><text x="310" y="190">5</text><text x="360" y="190">6</text><text x="410" y="190">7</text><text x="460" y="190">8</text>  
 <text x="260" y="215">Red cards in a hand of 10 (each dot is one deal)</text>  
 </g>  
</svg>

The dots **scatter around** the true value. They bunch near it, and they do not all sit on it.

Twelve deals is a short record. Counting every possible hand gives the long-run pattern (you do not need to know how to do that count):

| Red cards in the hand | 2 or fewer | 3 | **4** | 5 | 6 or more |
| --- | --- | --- | --- | --- | --- |
| About how often, per 1,000 deals | 85 | 240 | **350** | 240 | 85 |

#### Step 3: Abstract, name the parts

- The **true value** is the number you are really after, the one for the whole source. Here it is 40% red in the deck.
- An **estimate** is the number one sample gives you. A **sample** is the part you actually looked at, here one hand.
- **Sampling variability** means that different samples from the same unchanged source give different estimates.
- **Noise** is the up-and-down in results that comes from the luck of which cases landed in your sample.

For a fair shuffle, you can write:

$$
\text{estimate} = \text{true value} + \text{luck's miss}
$$

Rearranged, the miss is the estimate minus the true value. Deal 7 gave 60%, so its miss was $60 - 40 = +20$ percentage points. Deal 11 missed by $-20$.

In a real study you see the estimate, but **you usually cannot see the true value**. So you cannot read the miss off the page.

**The rule:** nothing has to change in the world for the number in a study to change.

```mermaid
flowchart LR
    D["Unchanged deck<br/>true value: 40% red"] --> S["Shuffle<br/>(luck)"]
    S --> H1["Hand 1<br/>estimate: 50%"]
    S --> H2["Hand 2<br/>estimate: 40%"]
    S --> H3["Hand 3<br/>estimate: 30%"]
```

### First-Principles Mechanism & Misconceptions

#### Why does the scatter happen?

A hand holds only **part** of the deck. The shuffle decides which part. A different shuffle puts different cards in your hand, so the count can differ even though the deck is identical. No one miscounted and no hidden force acted.

**Where the scatter vanishes (boundary conditions):**

- If you count **all 20 cards**, you get 40% every time. There is no leftover part for luck to choose.
- If every card is red, every hand is all red. With no variety in the source, there is nothing to vary.
- Counting everyone settles only a question about *those* people. If a shop counts every visitor this week but claims something about how the button works *in general*, this week is still one deal.

#### Misconception 1: "The sample result is the true value"

> [!question] Predict  
> A poll of one sample finds that 30% of people like a new bus route. Can you say that 30% of the whole town likes it?

> [!check]- Answer & Why  
> **Refute:** Our deck was 40% red, and deal 3 said 30%. Reading that hand as the truth would have been wrong.
>
> **Repair:** Say "this sample gave 30%". The town's true value may be higher or lower, even if the poll was run fairly.

#### Misconception 2: "A random sample should match almost exactly"

> [!question] Predict  
> A deal from the 40% deck shows 6 red. Does this prove the shuffle was unfair?

> [!check]- Answer & Why  
> **Refute:** A fair shuffle gives 6 or more red about 85 times in 1,000. That is uncommon but entirely possible.
>
> **Repair:** *Random* means no one steers which cards you get. It does not promise a miniature copy of the deck.

#### Noise is not the same as a tilted draw

Suppose someone secretly removes 4 black cards before you deal. Now 8 of the remaining 16 cards are red. Your hands still scatter, but around **50%**, while the deck you care about is 40% red. That is a selection filter.

Recall *Two Million Replies, Wrong Winner*. The 1936 *Literary Digest* poll had over two million replies and still picked the wrong president, because of who was on its lists and who chose to reply. **A larger sample does not remove selection bias.** Dealing more cards through the same filter leaves the filter in place.

| Deal again and ask... | Luck of the draw | Tilted draw or confounder |
| --- | --- | --- |
| Does it push the same way each time? | No, sometimes up and sometimes down | Yes, the same push tends to return |
| Do many repeats center on the true value? | Yes, for a fair draw | Not necessarily |
| Can one study have both? | Yes | Yes |

#### Boundary conditions for stronger-looking studies

No calculation or official-sounding stamp turns one deal into the true value. Study design matters, but each design protects against only certain rivals.

| Study type, in plain words | What it can help with | What can still go wrong |
| --- | --- | --- |
| **Randomized controlled trial (RCT):** a coin flip or similar decides who gets the treatment | People's traits do not steer who is treated | The flip is itself a deal, so groups can differ by luck. Uneven dropout can also break the match. |
| **Natural experiment:** some outside event, not the people themselves, sorts who is exposed | Can reduce self-selection | The sorting may not really be like a coin flip. Luck still acts. |
| **Regression:** a calculation that estimates how an outcome differs with one factor while holding other listed factors fixed | Holds fixed the confounders that were measured and included properly | Unmeasured confounders remain. Its output comes from a sample, so it is also an estimate. |

### Contrasting Cases

#### Case 1: Nothing differs, but the hands do

One 40% deck is dealt twice. The first hand has 4 red and the second has 6. The gap is **20 percentage points**, and nothing caused it except the draw.

This is not rare. About **34 in every 100 pairs** of hands from this deck differ by 2 or more red cards.

#### Case 2: The decks differ, but the hands hide it

Deck A has 8 red of 20 (40%). Deck B has 10 red of 20 (50%). One hand from A shows 5 red, and one hand from B shows 4.

The hands point the **wrong way**. Noise can make a gap look bigger, hide it, or flip it, and you cannot tell which from the direction you hoped for.

#### Non-example: A reversal that luck did not create

A clinic compares two treatments. Doctors mostly give the new one to severely ill patients.

| Patients | New treatment: recovered | Old treatment: recovered |
| --- | --- | --- |
| Mild | 90 of 100 (**90%**) | 720 of 900 (80%) |
| Severe | 360 of 900 (**40%**) | 30 of 100 (30%) |
| **Pooled** | 450 of 1,000 (45%) | 750 of 1,000 (**75%**) |

The new treatment does better in each slice but looks far worse when pooled. This is Simpson's paradox, produced here by an unequal case mix.

```mermaid
flowchart TD
    V["Severity"] --> T["Which treatment"]
    V --> R["True chance of recovery"]
    T --> R
    R --> O["Observed recovery rate"]
    L["Luck of which patients<br/>and outcomes we saw"] --> O
```

Each rate in the table still carries some noise. But if the same doctors treat a new batch of patients, they will again send the severe cases to the new treatment. **Luck reshuffles, while the doctors' habit repeats.**

This also shows why a gap between groups (a *correlation*, or association) does not by itself show causation. Here the pooled gap points against the within-slice comparison.

### Exit Check (Unassisted Production)

#### Worked example first: the checkout button

**Claim:** "The new button raised sales by 50%." A had 4 buyers of 10, and B had 6 of 10. A coin flip assigned buttons, and every visitor was counted.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Name the samples | Two groups of 10, giving 40% and 60% | These are estimates, not true values |
| 2. Restate the headline | +20 percentage points, or +50% relative change | "50%" sounds large but rests on 2 extra buyers |
| 3. Ask the deal-again question | Could two samples from one unchanged source differ this much? Our deck shows that a 20-point gap in groups of 10 can easily happen. | This puts luck on trial |
| 4. Check other rivals | The coin flip blocks self-choice of button, and no one dropped out | Ruling out one rival does not rule out the others |
| 5. Give a verdict | **Not established.** The button may help, but this result is too easy to get by luck to show it. | "Not shown" differs from "shown to do nothing" |

The deck is a stand-in, not an exact copy of shoppers. Real shoppers are not cards, and their true buying rate is unknown. The deck shows the kind of scatter to expect.

#### Faded example: your turn

> [!question] Complete steps 3 to 5  
> **Claim:** "Our routing app cuts late deliveries by 40%."
>
> 1. Samples: app users were late on 3 of 20 deliveries, and non-users on 5 of 20. Drivers chose whether to install the app.
> 2. Restated: 15% against 25%, which is 10 percentage points lower, or 40% lower in relative terms.
> 3. Deal-again question: ______
> 4. Other rivals: ______
> 5. Verdict: ______

> [!check]- Answer & Why  
> 3. The gap is only 2 deliveries. Two samples from one unchanged source can easily differ by that much.  
> 4. Drivers chose for themselves. More careful or experienced drivers might both install apps and run late less often. That is a possible confounder.  
> 5. **Not established.** Both luck and self-selection are live rivals. The app could still work.

#### Now without support

> [!question] 1. Mechanism recall  
> A friend says, "The deck did not change, so if the red count changed, someone miscounted." Explain what is wrong.

> [!check]- Answer & Why  
> Each hand is only part of the deck, and the shuffle decides which part. Different parts can contain different counts of red. The source stayed the same while the sample changed.

> [!question] 2. Discrimination  
> For each case, name the most prominent concern: luck of the draw, confounding, or selection.
>
> a) Three fair scoops of 20 screws from one large, well-mixed, unchanged bin contain 1, 3, and 0 faulty screws.  
> b) Gym members have lower blood pressure than non-members.  
> c) A survey of people still using an app after a year finds that most love it.

> [!check]- Answer & Why  
> a) **Luck of the draw.** The source is unchanged and each scoop catches different screws.  
> b) **Confounding.** Age or general health habits could affect both gym joining and blood pressure. Reverse causation is also possible, since health may affect who can join. Luck may add to the gap.  
> c) **Selection.** People who disliked the app had likely more reason to leave before the survey.

> [!question] 3. Novel transfer  
> "Reading program raises pass rate by 15 points." At School A, which chose to use the program, 14 of 20 pupils passed. At School B, which did not, 11 of 20 passed. Does the causal claim hold? Give your reasons.

> [!check]- Answer & Why  
> **It is not established.**
>
> - The rates are 70% and 55%, a gap that rests on 3 pupils. Luck of which pupils were in these classes is a live rival.
> - The school chose the program. Funding, teaching, or earlier reading skill could differ between the schools.
> - There is one school per side, so "the program" is tangled with everything else about that school.
>
> A stronger study would let chance decide which of many schools use the program. That addresses self-choice, though results would still carry noise.

> [!question] 4. Spiral link: chance and the *Literary Digest*  
> Imagine repeating the *Digest* poll many times, using the same kind of lists and the same voluntary replies, with voters' opinions unchanged. Thinking of chance as long-run counting, what would vary and what would persist?

> [!check]- Answer & Why  
> The exact percentages would **vary** somewhat, because different people would end up replying. The **tilt would tend to persist**, because the same filter would be at work. The repeats would center on the opinions of those likely to be listed and to reply, which need not match those of all voters.

### Retention Anchors

**Key Points**

- **True value:** what you want to know about the whole source.
- **Estimate:** what one sample says.
- **Sampling variability:** new samples from an unchanged source give different estimates.
- **Noise:** movement in results due to the luck of which cases you saw.

**Causal Edges**

- Source and draw process → what tends to show up in samples
- Luck of the draw → how one estimate misses
- Selection filter → a tilt that tends to return on every repeat
- Confounder → a gap between groups that the treatment did not create

**Refuted Misconceptions**

- "The sample result is the true value." It is one estimate.
- "A random sample matches almost exactly." In our deck, exact matches happen only about 35 times in 100.
- "A bigger sample removes bias." It does not remove a selection filter.
- "A gap between groups shows causation." Luck, confounding, selection, and reverse causation must be considered.

**The question to carry:** *If nothing had changed and we dealt again, could we see a gap like this?*

**Next Steps:** *Coin Steps* examines how the size of luck's misses depends on how many cases you count.

## Coin Steps: Why Noise Shrinks Like a Square Root

## Coin Steps: Why Noise Shrinks Like a Square Root

### Advance Organizer

You are in the chapter on **noise**, meaning what luck alone can do. So far you have seen that dealing from the same deck again gives different results. This unit answers the next question: **how different?**

Three earlier ideas do the work:

- A **chance** is the long-run share of times something happens.
- **Squaring** a number builds a square of tiles from a side length.
- A **square root** recovers the side length from the tile count.

By the end, you will be able to look at a percentage in a report and estimate in your head how far luck could have pushed it.

> [!question] Entry Prediction  
> Commit to both answers, with a one-line reason for each.
>
> 1. You flip a fair coin and record the **gap** between the number of heads and tails. Going from 100 flips to 400 flips, does the usual size of the gap shrink, stay the same, double, or grow four times?
> 2. A random poll of 100 people can easily be off by about 10 percentage points through luck. How many people would cut that to about 5 points: 200, 400, or 1,000?

> [!check]- Answer & Why
>
> 1. **It doubles**, from about 10 to about 20. The gap grows with the square root of the number of flips, and $\sqrt{400}$ is twice $\sqrt{100}$.
> 2. **400.** Halving the luck in a percentage takes four times as many people. If you chose 200, you expected noise to shrink in step with sample size. The derivation below shows why it shrinks more slowly.

---

### Concrete-to-Abstract Model

#### A report to doubt

> **BUS LANE SUPPORT SURGES FROM 45% TO 55% IN ONE WEEK**  
> Each figure comes from a new random poll of 100 residents.

A **random poll** gives every person in the town the same chance of being picked. Suppose exactly half the town supports the lane, both weeks. Then each person picked works like a coin flip: heads for "support", tails for "oppose". How far from 50% can 100 such flips land?

#### The coin-step walk

Start at 0. Each head is one step up (+1), and each tail is one step down (−1). This is a **coin-step walk**, also called a random walk. Where you stand is always heads minus tails.

```mermaid
flowchart TD
    S["Start<br/>gap 0, squared 0"]
    S -->|tails| A["gap -1, squared 1"]
    S -->|heads| B["gap +1, squared 1"]
    A -->|tails| C["gap -2, squared 4"]
    A -->|heads| D["gap 0, squared 0<br/>(two routes arrive here)"]
    B -->|tails| D
    B -->|heads| E["gap +2, squared 4"]
```

The plain average of the gap is 0, because the plus and minus results cancel. That says nothing about how far from 0 you usually are. **Squaring** removes the minus sign, so we track the squared gap.

After two flips there are four equally likely routes, with squared gaps 4, 0, 0 and 4. Their average is **2**.

#### What one more flip does

Say the gap is currently 3, so the squared gap is 9 tiles. The next flip moves the gap to 4 or to 2.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 430 180" role="img" aria-label="A 3 by 3 square of tiles loses 5 tiles after tails or gains 7 tiles after heads (svg_diagram)" style="max-width:100%;height:auto;color:inherit">  
<title>One flip from a gap of 3 (svg_diagram)</title>  
<g fill="`#4a90d9`" fill-opacity="0.45" stroke="currentColor">  
<rect x="30" y="76" width="22" height="22" /><rect x="52" y="76" width="22" height="22" /><rect x="30" y="98" width="22" height="22" /><rect x="52" y="98" width="22" height="22" />  
<rect x="170" y="54" width="22" height="22" /><rect x="192" y="54" width="22" height="22" /><rect x="214" y="54" width="22" height="22" /><rect x="170" y="76" width="22" height="22" /><rect x="192" y="76" width="22" height="22" /><rect x="214" y="76" width="22" height="22" /><rect x="170" y="98" width="22" height="22" /><rect x="192" y="98" width="22" height="22" /><rect x="214" y="98" width="22" height="22" />  
<rect x="310" y="54" width="22" height="22" /><rect x="332" y="54" width="22" height="22" /><rect x="354" y="54" width="22" height="22" /><rect x="310" y="76" width="22" height="22" /><rect x="332" y="76" width="22" height="22" /><rect x="354" y="76" width="22" height="22" /><rect x="310" y="98" width="22" height="22" /><rect x="332" y="98" width="22" height="22" /><rect x="354" y="98" width="22" height="22" />  
</g>  
<g fill="`#e8913a`" fill-opacity="0.65" stroke="currentColor">  
<rect x="310" y="32" width="22" height="22" /><rect x="332" y="32" width="22" height="22" /><rect x="354" y="32" width="22" height="22" /><rect x="376" y="32" width="22" height="22" /><rect x="376" y="54" width="22" height="22" /><rect x="376" y="76" width="22" height="22" /><rect x="376" y="98" width="22" height="22" />  
</g>  
<g fill="none" stroke="currentColor" stroke-dasharray="3 3">  
<rect x="30" y="54" width="22" height="22" /><rect x="52" y="54" width="22" height="22" /><rect x="74" y="54" width="22" height="22" /><rect x="74" y="76" width="22" height="22" /><rect x="74" y="98" width="22" height="22" />  
</g>  
<g stroke="currentColor" fill="none">  
<path d="M160 87 H108 M116 82 L108 87 L116 92" />  
<path d="M248 87 H300 M292 82 L300 87 L292 92" />  
</g>  
<g fill="currentColor" font-size="12" text-anchor="middle" font-family="sans-serif">  
<text x="134" y="78">tails</text><text x="274" y="78">heads</text>  
<text x="63" y="140">gap 2: 4 tiles</text><text x="63" y="158">lose 5</text>  
<text x="203" y="140">gap 3: 9 tiles</text><text x="203" y="158">now</text>  
<text x="354" y="140">gap 4: 16 tiles</text><text x="354" y="158">gain 7</text>  
</g>  
</svg>

Heads gains 7 tiles and tails loses 5. Each happens half the time, so the average change is $(7 - 5) / 2 = 1$ tile. The same thing happens from other starting points:

| Gap now | Squared now | After heads | After tails | Average after | Change |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 1 | 1 | 1 | **+1** |
| 3 | 9 | 16 | 4 | 10 | **+1** |
| 10 | 100 | 121 | 81 | 101 | **+1** |

**Why it always works:** for a gap of size $d$, moving outward adds two strips of $d$ tiles plus 1 corner tile. Moving inward removes two strips of $d$ tiles, but the two strips share a corner, so you remove one tile fewer than $2d$.

$$
\text{average change} = \frac{(2d + 1) - (2d - 1)}{2} = \frac{2}{2} = 1
$$

The strips cancel, and exactly 1 is left.

#### The rule that stays fixed

The walk starts at 0, and every flip adds 1 **on average** to the squared gap, wherever the walk happens to be. So after $n$ flips:

$$
\text{average squared gap} = n
$$

Take the square root to get back from tiles to steps. We call the result the **typical wiggle** of the gap:

$$
\text{typical wiggle} = \sqrt{n}
$$

This is a typical size, not a promise about one run. It is also slightly different from the plain average distance (for 4 flips, the typical wiggle is 2 and the plain average distance is 1.5).

#### From the gap to a percentage

With 400 flips, the typical gap is 20. A gap of 20 means 210 heads and 190 tails, which is 52.5% heads. That is **2.5 points** from 50%.

A gap of 20 puts heads only 10 above half. In general, the share of heads moves by half the gap, divided by $n$:

$$
\text{typical wiggle of the share} = \frac{\sqrt{n}}{2n} = \frac{1}{2\sqrt{n}}
$$

One typical wiggle is not a generous allowance, since luck often goes further. A standard result, which we use here without deriving it, is that for reasonably large samples about 95 results in 100 land within **two** typical wiggles. Two of them give the **rough luck margin**:

$$
\text{rough luck margin} \approx \frac{1}{\sqrt{n}}
$$

| People or flips ($n$) | Typical gap | Typical wiggle of share | Rough luck margin |
| --- | --- | --- | --- |
| 100 | 10 | 5 points | 10 points |
| 400 | 20 | 2.5 points | **5 points** |
| 1,600 | 40 | 1.25 points | 2.5 points |
| 10,000 | 100 | 0.5 points | 1 point |

**Back to the bus lane.** With 100 people, the margin is about 10 points. Results of 45% and 55% are each only one typical wiggle from 50%. Support may have risen, but these two polls do not show it.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example

**Report:** "A random poll of 400 voters, all of whom answered, finds 53% support. A majority backs the measure."

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Check the draw | Random, and everyone answered | The coin model needs luck to decide who gets in. |
| 2. Take the root | $\sqrt{400} = 20$ | Luck scales with the square root of $n$. |
| 3. Find the margin | $1/20 = 0.05$, or 5 points | This covers about two typical wiggles. |
| 4. Build the range | 53 − 5 to 53 + 5, so 48% to 58% | These are roughly the true values that fit the result. |
| 5. Judge the claim | 50% is inside the range | A true split of half or slightly less could produce 53%. |

**Verdict:** the poll leans toward support but does not establish a majority.

#### Your turn

> [!question] Faded step  
> **Report:** "A random poll of 2,500 residents, all of whom answered, finds 46% support. Fewer than half back the plan."
>
> Step 1 is done: the draw is random and complete. Supply $\sqrt{n}$, the margin, the range and the verdict.

> [!check]- Answer & Why
>
> - $\sqrt{2{,}500} = 50$.
> - The margin is $1/50 = 0.02$, or 2 points.
> - The range is 44% to 48%.
> - **Verdict:** the whole range is below 50%, so luck of the draw is a poor explanation for the shortfall. The claim holds up.
>
> The sample is large enough that the margin (2 points) is smaller than the distance from 46% to 50% (4 points).

#### Misconception: "Doubling the sample halves the noise"

A newsroom raises its sample from 400 to 800, expecting the margin to fall from 5 points to 2.5.

| Sample | $\sqrt{n}$ | Rough margin |
| --- | --- | --- |
| 400 | 20 | 5 points |
| 800 | about 28 | about 3.5 points |
| 1,600 | 40 | 2.5 points |

Doubling cuts the margin by less than a third. A square with twice as many tiles has a side only about 1.4 times as long. To double the side, you need **four times** the tiles, so halving the margin takes four times the sample.

#### Where the rule stops

| Limit | What happens |
| --- | --- |
| **People are not randomly drawn** (self-selection, nonresponse) | The margin does not cover who is missing. A larger sample can settle very steadily on the wrong number. |
| **Answers are not independent** (whole households answer alike) | 400 answers can be worth fewer than 400 separate flips, so the real margin is wider. |
| **The share is near 0% or 100%** | The rule is too generous. At 10% with 400 people, the margin is nearer 3 points than 5. It works best for shares of about 30% to 70%. |
| **You are comparing two groups** | $1/\sqrt{n}$ is for one percentage. The gap between two percentages needs its own margin, not derived here. |
| **You treat the margin as a wall** | About 5 random polls in 100 miss by more than two typical wiggles. |

---

### Exit Check (Production & Transfer)

> [!question] Explain it  
> A classmate says: "Noise shrinks with more flips. So after 10,000 flips, heads and tails must be nearly tied, and if heads is ahead, tails is due."
>
> Correct this. Compare 100 flips with 10,000 flips, and explain what grows and what shrinks.

> [!check]- Answer & Why
>
> - The typical **gap in counts** grows from 10 to 100, because it follows $\sqrt{n}$.
> - The typical **wiggle in the share** shrinks from 5 points to 0.5 points, because the gap grows much more slowly than the number of flips it is divided by.
> - Tails is not "due". From any gap, the next flip is still equally likely to go up or down. The share settles because later flips **dilute** an early lead, not because they pay it back.

> [!question] Apply it  
> A software company reports two studies of a new screen layout.
>
> - **Study A:** 100 users picked at random from all accounts, all of whom answered. 57% prefer the new layout.
> - **Study B:** a pop-up shown only inside the new layout, answered by 10,000 users who chose to respond. 57% prefer it.
>
> The company says both show that most users prefer the new layout. Judge each study. Then find how many random users Study A would need for a margin of about 2.5 points.

> [!check]- Answer & Why
>
> - **Study A:** the margin is $1/\sqrt{100}$, or 10 points, giving 47% to 67%. Half or less is still inside, so a majority is not established.
> - **Study B:** the arithmetic gives a margin of 1 point, but it does not apply. Users who disliked the layout and switched back or left never see the pop-up, and the rest decide for themselves whether to answer. The large sample does nothing to bring the missing users back. The claim about all users is not supported.
> - **Sample needed:** set $1/\sqrt{n} = 0.025$. Then $\sqrt{n} = 40$ and $n = 1{,}600$.
>
> The order of judgment matters: first ask **who got in**, then ask **how far luck could move the number**.

---

### Retention Anchors

**Core primitives**

- Coin-step walk: +1 for heads, −1 for tails.
- Each flip adds 1, on average, to the squared gap.
- Typical wiggle of the gap: $\sqrt{n}$.
- Rough luck margin for a percentage: $1/\sqrt{n}$.

**Cause and effect**

- More flips → typical gap in **counts** grows, like $\sqrt{n}$.
- More flips → typical wiggle in the **share** shrinks, like $1/\sqrt{n}$.
- Four times the sample → half the margin.

**Boundary conditions**

- The margin describes the luck of a random, independent draw.
- It is roughest for tiny samples and for shares far from the middle.
- It says nothing about self-selection, nonresponse, or what caused a difference.

**One number to carry:** a random poll of 400 has a luck margin of about 5 points.

## Tiny Schools at the Top and the Bottom

## Tiny Schools at the Top and the Bottom

### Advance Organizer

**Domain map:** Chapter 5, *Noise: What Luck Alone Can Do*.

**What you already have:** In *Coin Steps*, the drift in a **count** grew like $\sqrt{n}$, so the wiggle in a **percentage** shrank like about $1/\sqrt{n}$, where $n$ is the number of cases.

**Problem solved here:** Rankings of schools, hospitals, towns, stores and products invite you to copy whoever is on top. This unit shows what a ranking looks like when groups differ only in size and luck.

> [!question] Entry Prediction  
> A district has 160 small schools (4 exam takers each) and 160 large schools (16 exam takers each). Teaching and pupils are identical everywhere: every pupil passes with chance 1/2, like a coin flip.
>
> Schools are ranked by pass rate. Which size will mostly fill the **top**? Which will mostly fill the **bottom**?

> [!check]- Answer & Why  
> **Small schools will mostly fill both.** With only 4 pupils, one or two lucky or unlucky results move the rate a long way. A rate far from 50% with 16 pupils needs many results to lean the same way, which happens much less often.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a broken study

> **"Small schools get the best results."** A reporter lists the district's top scorers, finds mostly small schools, and recommends splitting up the large ones.

The reporter looked at only one end of the ranking. That is a **selection filter**: the middle and bottom never reached the story.

A small school has 16 equally likely pass/fail patterns (2 × 2 × 2 × 2):

| Pupils passing | Pass rate | Patterns out of 16 | Expected schools out of 160 |
| --- | --- | --- | --- |
| 0 | 0% | 1 | 10 |
| 1 | 25% | 4 | 40 |
| 2 | 50% | 6 | 60 |
| 3 | 75% | 4 | 40 |
| 4 | 100% | 1 | 10 |

About 10 small schools will score a perfect 100%. For a large school, the chance of 16 passes out of 16 is 1 in 65,536, so you should expect none.

#### Representational: the whole ranking

The large-school figures below come from the same kind of pattern counting, applied to 16 pupils.

| Pass rate | Small (4 pupils) | Large (16 pupils) |
| --- | --- | --- |
| 75% or higher | 50 | about 6 |
| Between 25% and 75% | 60 | about 148 |
| 25% or lower | 50 | about 6 |
| **Total** | **160** | **160** |

Read it in both directions:

- **Of the small schools**, 50 of 160 (about 31%) land in the top band. Of the large schools, about 6 of 160 (about 4%) do.
- **Of the top-band schools**, 50 of 56 (about 89%) are small, although small schools are only 50% of all schools.
- **The bottom band looks the same:** about 89% small.
- **The expected average is 50% for both sizes.** Size changed the spread, not the level.

#### Abstract: three ideas

1. **Small-sample volatility:** a rate built from few cases can swing far from the underlying chance through luck alone.
2. **Extremes cluster in small groups:** when groups of different sizes are ranked by rate, luck alone puts a disproportionate number of small groups at **both** ends.
3. **Funnel-shaped scatter:** plot each group's rate against its size, and the dots spread widely on the small side and narrow toward the average on the large side.

For rates near 50%, most luck-only results (roughly 19 in 20) fall within the shared rate plus or minus about $1/\sqrt{n}$:

| Group size $n$ | Luck margin | Funnel edges around 50% |
| --- | --- | --- |
| 16 | 25 points | 25% to 75% |
| 100 | 10 points | 40% to 60% |
| 400 | 5 points | 45% to 55% |
| 1,600 | 2.5 points | 47.5% to 52.5% |

Making the group **4 times** larger only **halves** the margin.

The plot below uses illustrative data. Schools **S** and **L** both score 70%, but only L is far outside the funnel.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" width="100%" role="img" aria-label="Funnel-shaped scatter of school pass rate against pupils tested">  
<title>Funnel-shaped scatter of pass rate by school size (svg_diagram)</title>  
<g stroke="currentColor" fill="none" stroke-width="1">  
<path d="M60 30 V300 H610" />  
<path d="M60 165 H600" stroke-dasharray="5 5" opacity="0.6" />  
<path d="M195 300 v5 M330 300 v5 M465 300 v5 M600 300 v5 M55 30 h5 M55 165 h5 M55 300 h5" />  
</g>  
<polyline fill="none" stroke="currentColor" stroke-width="2" opacity="0.7" points="65.4,30 72.2,75 81.6,97.5 93.8,111 108.6,120 146.4,131.3 195,138 324.6,145.7 405.6,148.1 600,151.5" />  
<polyline fill="none" stroke="currentColor" stroke-width="2" opacity="0.7" points="65.4,300 72.2,255 81.6,232.5 93.8,219 108.6,210 146.4,198.8 195,192 324.6,184.3 405.6,181.9 600,178.5" />  
<g fill="currentColor" opacity="0.65">  
<circle cx="70.8" cy="97.5" r="3.5" /><circle cx="70.8" cy="232.5" r="3.5" /><circle cx="73.5" cy="84" r="3.5" /><circle cx="76.2" cy="232.5" r="3.5" /><circle cx="81.6" cy="197.4" r="3.5" /><circle cx="84.3" cy="127.2" r="3.5" /><circle cx="92.4" cy="210.9" r="3.5" /><circle cx="100.5" cy="138" r="3.5" /><circle cx="114" cy="197.4" r="3.5" /><circle cx="124.8" cy="132.6" r="3.5" /><circle cx="141" cy="186.6" r="3.5" /><circle cx="168" cy="146.1" r="3.5" /><circle cx="208.5" cy="181.2" r="3.5" /><circle cx="249" cy="151.5" r="3.5" /><circle cx="303" cy="175.8" r="3.5" /><circle cx="357" cy="156.9" r="3.5" /><circle cx="411" cy="170.4" r="3.5" /><circle cx="492" cy="159.6" r="3.5" /><circle cx="546" cy="173.1" r="3.5" /><circle cx="586.5" cy="162.3" r="3.5" />  
</g>  
<circle cx="87" cy="111" r="6" fill="`#2b7bba`" />  
<circle cx="465" cy="111" r="6" fill="`#d9534f`" />  
<path d="M92 107 L130 75" stroke="currentColor" fill="none" />  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="134" y="73">S: 14 of 20 passed (inside)</text>  
<text x="465" y="95" text-anchor="middle">L: 210 of 300 passed (outside)</text>  
<text x="260" y="133">luck-only funnel edge</text>  
<text x="600" y="203" text-anchor="end">dashed line: shared rate</text>  
<text x="50" y="34" text-anchor="end">100%</text>  
<text x="50" y="169" text-anchor="end">50%</text>  
<text x="50" y="304" text-anchor="end">0%</text>  
<text x="195" y="320" text-anchor="middle">100</text>  
<text x="330" y="320" text-anchor="middle">200</text>  
<text x="465" y="320" text-anchor="middle">300</text>  
<text x="600" y="320" text-anchor="middle">400</text>  
<text x="330" y="342" text-anchor="middle">pupils tested in the school</text>  
<text transform="translate(14 165) rotate(-90)" text-anchor="middle">pass rate</text>  
</g>  
</svg>

### First-Principles Mechanism & Misconceptions

#### Why it happens

In a group of 4, each pupil is worth 25 percentage points. In a group of 400, each pupil is worth a quarter of a point. A large group contains many lucky and unlucky results that partly cancel. The count can still drift further in a large group, but the drift grows more slowly than the group does.

The headline and the luck account are two different causal stories:

```mermaid
flowchart LR
  subgraph H["Headline story: size changes the level"]
    S1["Small school"] --> Q["Pupils learn more"]
    Q --> T1["Crowds the top"]
    Q --> B1["Scarce at the bottom"]
  end
  subgraph L["Luck story: size changes the spread"]
    S2["Small school"] --> W["Rate swings widely"]
    W --> T2["Crowds the top"]
    W --> B2["Crowds the bottom"]
  end
```

**Discriminating test:** look at the bottom. Both stories predict small schools at the top, but they disagree about the other end.

#### Misconception: "An extreme rate reveals something special"

> [!question] Predict  
> Hillview School had 5 exam takers and all 5 passed. It ranks first among 320 schools of the same size. The district-wide chance of passing is 1/2. Should the district copy Hillview's methods?

> [!check]- Answer & Why  
> **Refute:** this result is not good enough grounds. The chance of 5 passes out of 5 is $1/2 \times 1/2 \times 1/2 \times 1/2 \times 1/2 = 1/32$. Among 320 such schools, you expect about 10 perfect scores with nothing special going on.
>
> **Repair:** ask how many cases produced the rate, whether it lies outside the funnel, and whether small groups also fill the bottom. Hillview *may* have excellent teaching. This number alone cannot show it.

#### Repairing the school-size comparison

Compare **all** pupils in small schools with **all** pupils in large schools, using totals. In the district above, that means 640 pupils against 2,560. The luck margins are about 4 points and 2 points, far tighter than any single school's.

#### Boundary conditions

| Situation | What still holds, and what changes |
| --- | --- |
| Small schools really are better | Both things can be true. Size can raise the level **and** widen the swings, so check the pooled totals as well as the ends. |
| "We have a huge sample" | More cases shrink luck. They do **not** remove confounding or a selection filter. If small schools are mostly in richer areas, millions of pupils will not separate size from income. |
| A dot lies outside the funnel | Investigate it. It is not proof of quality: unequal case mix, selective admission or cheating could explain it. Among many dots, some also fall outside by luck. |
| Outcomes move together | A flu outbreak can affect a whole class at once. Swings can then be wider than the coin-flip funnel shows. |
| Rates far from 50%, especially rare events | The pattern remains, but $1/\sqrt{n}$ is a poor guide and is much too wide for very rare events. Compare expected and observed counts. |
| Experiments, where a coin flip decides who gets what | Random assignment does not stop small groups from swinging. With 10 people per group, large gaps can arise by luck. |

A published real-data account is Howard Wainer's 2007 article *The Most Dangerous Equation*, which describes this pattern in school test scores and in county kidney-cancer rates.

### Contrasting Cases

#### Worked example: rank order is not surprise order

Two clinics are compared with a shared recovery rate of 50%. Aster has 11 recoveries among 16 patients. Birch has 248 among 400. A headline praises Aster as the better clinic.

| Step | Aster | Birch | Why this step |
| --- | --- | --- | --- |
| 1. Compute the rate | about 69% | 62% | Puts different sizes on one scale |
| 2. Find the margin, $1/\sqrt{n}$ | 1/4 = 25 points | 1/20 = 5 points | Size sets how far luck can reach |
| 3. Find the funnel edges | 25% to 75% | 45% to 55% | Shows the usual luck-only range |
| 4. Compare | inside | outside | Separates "high" from "hard to get by luck" |

**Verdict:** Aster ranks higher, but Birch is the result that needs an explanation. Even for Birch, check which patients it treats before crediting its care.

> [!question] Faded Example  
> The shared rate is 50%. Cedar has 38 recoveries among 64 patients (about 59%). Dahlia has 912 among 1,600 (57%). Find each margin and funnel range, then say which result needs an explanation.

> [!check]- Answer & Why
>
> - **Cedar:** margin $1/8$ = 12.5 points, range 37.5% to 62.5%. About 59% is **inside**.
> - **Dahlia:** margin $1/40$ = 2.5 points, range 47.5% to 52.5%. 57% is **outside**.
>
> Dahlia needs the explanation despite ranking below Cedar, because a gap of 7 points is hard for luck to produce with 1,600 patients. It does not yet tell you the cause.

#### Two examples and a non-example

|  | Example: disease rates | Example: product ratings | Non-example: large outlier |
| --- | --- | --- | --- |
| Observation | Towns of 1,000 top and bottom a disease ranking | "100% positive" from 3 reviews tops a list | A hospital has 12% complications over 4,000 operations; the average is 5% |
| Luck check | At a true rate of 1 per 1,000, about 37 in 100 such towns expect zero cases, and about 8 in 100 expect 3 or more | If each review is positive with chance 0.8, three in a row occurs about half the time (0.8 × 0.8 × 0.8 = 0.512) | The gap is far larger than the usual swing for this many cases |
| Reading | Zero and triple rates need no special cause | A perfect score is weak evidence of a special product | Small-group luck is not a credible explanation; investigate case mix and care |

For comparison, a city of 1,000,000 at the same disease rate expects 1,000 cases, with a typical drift of only a few dozen. Its rate stays close to 1 per 1,000.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A school of 2,500 pupils can drift by more **pupils** than a school of 25. Why does its pass **rate** still swing less? Use numbers, with a shared rate of 50%.

> [!check]- Answer & Why  
> For 25 pupils, the margin is $1/5$ = 20 points, or 5 pupils. For 2,500 pupils, it is $1/50$ = 2 points, or 50 pupils. The count margin grew 10 times while the school grew 100 times, so the share margin became 10 times smaller.

> [!question] 2. Discrimination  
> The shared rate is 50%. School A scores 64% with 36 pupils. School B scores 64% with 900 pupils. Do they provide the same evidence that something beyond luck is involved?

> [!check]- Answer & Why  
> **No.** A's margin is $1/6$, about 17 points, giving roughly 33% to 67%, so 64% is inside. B's margin is $1/30$, about 3 points, giving roughly 47% to 53%, so 64% is far outside. The rates match but the sizes do not. B still needs a check for case mix or other causes.

> [!question] 3. Novel transfer  
> A retail report says: "9 of our 10 branches with the lowest complaint rates are among the smallest. We should shrink every branch." What should you check before accepting this?

> [!check]- Answer & Why
>
> - **Check the 10 highest complaint rates.** If small branches crowd that end too, wider luck swings explain the clustering.
> - **Pool totals by size:** total complaints divided by total customers, for all small and all large branches.
> - **If a gap remains, look for confounders** such as location or the kind of products sold. A gap between pooled rates is still only an association. It does not show that shrinking a branch would reduce complaints.

> [!question] 4. Spiral link  
> Ice cream sales and drownings rise together. Small schools and high scores appear together in a top-10 list. Why does neither pattern show direct causation, and how do the explanations differ?

> [!check]- Answer & Why  
> **Ice cream and drownings:** hot weather is a common cause that raises both.
>
> **Top-10 schools:** no common cause is required. Small size widens the swing in rates, and looking only at the top filters out the small schools at the bottom. Size need not change the average score at all.

### Retention Anchors

**Primitives**

- Always ask: **"This rate is out of how many?"**
- Rough luck margin near 50%: $1/\sqrt{n}$.
- Four times the cases gives half the margin.
- A funnel is wide for small groups and narrow for large ones.

**Causal edges**

- Fewer cases → wider swings in rates → more small groups at **both** ends.
- Looking at only one end → a misleading link between size and performance.

**Refuted misconceptions**

- "The top rate marks the most special group." Rank is not the same as surprise.
- "Small groups appear at the top, so smallness helps." Check the bottom and the pooled totals.
- "Outside the funnel proves quality." It only justifies looking for a cause.
- "A large sample fixes everything." It shrinks luck, not confounding or selection.

## The Worst Stores Improved: Regression to the Mean

## The Worst Stores Improved: Regression to the Mean

### Advance Organizer

You are in **Noise: What Luck Alone Can Do**. In *Deal Again*, you saw that the same deck can give different results. Here, luck meets a **choosing rule**: someone picks the worst (or best) cases and then watches what happens to them.

This solves a common headline problem: *"We helped the strugglers, and they improved!"*

**The path:** first averages and luck, then scores built from two parts, then what picking the lowest scores does, and finally how to test a claim of improvement. We need luck and averages first because the whole effect comes from how luck averages out.

All stores, studies and numbers in this unit are invented for teaching.

> [!question] Prerequisite Check
>
> 1. What is the average of 40, 55 and 55?
> 2. A card says −15, 0 or +15, each equally likely. Over very many draws, what is the average card?

> [!check]- Answer & Why
>
> 1. **50**, because $150 \div 3 = 50$.
> 2. **0**. Each value turns up about one third of the time, so the −15s and +15s cancel.
>
> If either felt shaky, redo it with real slips of paper before continuing. Everything below rests on these two ideas.

> [!question] Entry Prediction  
> A chain's stores average 70 points on a monthly sales score. The three lowest stores average 50. Suppose **nobody helps them**. Next month, what would you expect their average to be?
>
> (a) about 50 (b) somewhere between 50 and 70 (c) about 70
>
> Choose one and say why.

> [!check]- Answer & Why  
> Usually **(b)**, when scores are partly lasting quality and partly luck.
>
> (a) would be right if luck played no part. (c) would be right if the scores were *all* luck. The next section shows why the mix lands in between.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A score has two parts

Think of each month's score as:

- **Usual level** (call it "skill"): what stays with the store from month to month, such as its location or staff.
- **Luck**: what does not repeat, such as one rainy week or a surprise bulk order.

This is the idea of **a score as skill plus luck**.

Our chain has 9 stores, with usual levels of 55, 70 or 85. Each month, each store draws a fresh luck card: −15, 0 or +15. To make counting easy, suppose Month 1 gave each luck card exactly once to each kind of store.

| Usual level | Luck −15 | Luck 0 | Luck +15 |
| --- | --- | --- | --- |
| 55 | **40** | **55** | 70 |
| 70 | **55** | 70 | 85 |
| 85 | 70 | 85 | 100 |

The bold scores are the **three worst stores**.

#### Step 2: Worked example, the worst three

| Store | Usual level | Month 1 luck | Month 1 score | Possible Month 2 scores | Long-run Month 2 average |
| --- | --- | --- | --- | --- | --- |
| A | 55 | −15 | 40 | 40, 55, 70 | 55 |
| B | 55 | 0 | 55 | 40, 55, 70 | 55 |
| C | 70 | −15 | 55 | 55, 70, 85 | 70 |
| **Average** | **60** | **−10** | **50** |  | **60** |

1. **Split the group's score.** $50 = 60 + (-10)$. These stores are somewhat weaker than average, *and* they had a bad month.
2. **Ask what carries over.** The usual level of 60 stays, because nothing has changed the stores.
3. **Ask what does not carry over.** The −10 was last month's luck. The new cards average 0.
4. **Conclude.** Expected Month 2 average: $60 + 0 = 60$.

The group rises 10 points **with no help at all**. It does not reach 70, because these stores really are weaker on average.

Any single month can come out higher or lower than 60. The 60 is the average over many repeats of Month 2.

> [!question] Faded Example: the best three  
> The top three scored 100, 85 and 85. Their usual levels are 85, 85 and 70. Nothing is done to them.
>
> 1. Average Month 1 score?
> 2. Average usual level?
> 3. Average Month 1 luck?
> 4. Expected Month 2 average, and why?

> [!check]- Answer & Why
>
> 1. **90**
> 2. **80**
> 3. **+10**, because $90 - 80 = 10$.
> 4. **80**. The usual level stays, while the new luck averages 0.
>
> The best fall by 10 for the same reason the worst rise by 10. If you got 70, you removed the skill along with the luck. Return to the worked example, step 2.

#### Step 3: The picture

**Drift with no help (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 330" width="100%" role="img">  
<title>Drift with no help (svg_diagram): top and bottom groups move toward the overall average</title>  
<text x="150" y="35" text-anchor="middle" font-size="14" fill="`#888888`">Month 1 (groups picked)</text>  
<text x="430" y="35" text-anchor="middle" font-size="14" fill="`#888888`">Month 2 (no help)</text>  
<line x1="150" y1="190" x2="430" y2="190" stroke="`#888888`" stroke-width="2" stroke-dasharray="6 5" />  
<line x1="150" y1="90" x2="430" y2="140" stroke="`#d9822b`" stroke-width="3" />  
<line x1="150" y1="290" x2="430" y2="240" stroke="`#2f80ed`" stroke-width="3" />  
<circle cx="150" cy="90" r="6" fill="`#d9822b`" /><circle cx="430" cy="140" r="6" fill="`#d9822b`" />  
<circle cx="150" cy="290" r="6" fill="`#2f80ed`" /><circle cx="430" cy="240" r="6" fill="`#2f80ed`" />  
<circle cx="150" cy="190" r="6" fill="`#888888`" /><circle cx="430" cy="190" r="6" fill="`#888888`" />  
<text x="135" y="95" text-anchor="end" font-size="14" fill="`#d9822b`">Top three: 90</text>  
<text x="135" y="195" text-anchor="end" font-size="14" fill="`#888888`">All nine: 70</text>  
<text x="135" y="295" text-anchor="end" font-size="14" fill="`#2f80ed`">Bottom three: 50</text>  
<text x="445" y="145" font-size="14" fill="`#d9822b`">80</text>  
<text x="445" y="195" font-size="14" fill="`#888888`">70</text>  
<text x="445" y="245" font-size="14" fill="`#2f80ed`">60</text>  
</svg>

#### Step 4: The general rule

**Selecting on extremes** means choosing cases *because* their scores were unusually high or low.

**Regression to the mean** means that such cases are expected to score closer to the average next time. ("Regression" here means moving back, and "mean" means average.)

$$
\text{score} = \text{usual level} + \text{luck}
$$

$$
\text{expected change with no help} = 0 - \text{picked group's average luck at picking}
$$

For our worst three: $0 - (-10) = +10$.

This rule assumes that usual levels stay the same and that each new round of luck is fresh and averages zero.

### First-Principles Mechanism & Misconceptions

#### Why it happens

A very low score is easier to get if you are weak **and** unlucky. So when you collect the lowest scores, you also collect more bad luck than good.

```mermaid
flowchart LR
  S["Usual level (stays)"] --> M1["Month 1 score"]
  L1["Month 1 luck (does not repeat)"] --> M1
  M1 --> P["Picked as worst"]
  P --> C["Coaching"]
  S --> M2["Month 2 score"]
  L2["Month 2 luck (fresh)"] --> M2
  C -. "effect? this is the claim" .-> M2
```

The Month 1 score has two causes, so it is a **collider**. Picking stores by that score is selecting on a shared effect. The filter leaves you with a group whose Month 1 luck leans bad.

Next month's luck is not "paying the stores back." It owes them nothing. It is simply no longer filtered to be bad.

#### Boundary conditions

| Situation | What to expect |
| --- | --- |
| Scores are all usual level, no luck | No drift |
| Scores are all luck | The picked group's expected score returns fully to the overall average |
| A mix of both | Partial drift; a bigger role for luck means more drift |
| Cases picked by coin flip | No drift caused by picking |
| Luck lingers, such as months of roadworks | Less drift while it lasts |

#### Misconception: "The worst ones improved after help, so the help worked"

Now picture 900 stores following the same pattern. The worst 300 average 50.

> [!question] Predict  
> All 300 get coaching. Next month they average 60. How many of those 10 points did coaching cause?

> [!check]- Answer & Why  
> **You cannot tell from this.** In our model, 60 is exactly what happens with no help.
>
> In a real chain you would not know that number. Coaching might add to the drift, do nothing, or even hurt while the drift hides the harm.

**Refute.** Coaching and improvement appear together, but that association does not show cause. The picking rule alone can produce the improvement.

**A bigger group does not fix it.** With 300 stores the group average wobbles less than with 3, so the drift from 50 to 60 shows up *more reliably*.

**A tempting wrong repair:** compare with the other 600 stores. In our model, those stores average 80 in Month 1 and are expected to average 75 in Month 2.

- Coached worst stores: $+10$
- Other stores: $-5$
- Apparent gain from coaching: $10 - (-5) = 15$ points, even though coaching did **nothing**

Those stores fail the stand-in test. They do not show what would have happened to the worst stores.

**Repair.** Take the 300 equally extreme stores and let a coin flip decide which get coaching.

| Group (about 150 each) | Month 1 | Month 2 | Change |
| --- | --- | --- | --- |
| Worst stores, coached | 50 | 66 | +16 |
| Worst stores, not coached | 50 | 60 | +10 |

Both groups drift. The **extra 6 points** is the estimate of coaching's average effect. It is still an estimate, because luck can leave some gap between two groups, especially small ones.

### Contrasting Cases

| Case | Picked for an extreme score? | Does the score include luck? | Reading |
| --- | --- | --- | --- |
| Lowest quiz scorers get tutoring, then score higher | Yes, low | Yes (guesses, a bad night) | A rise is expected even without tutoring |
| Road junctions with last year's most crashes get cameras, then have fewer | Yes, high | Yes (crash counts vary by chance) | A fall is expected even without cameras |
| Best seller gets a bonus, then sells less | Yes, high | Yes | A fall does not show the bonus backfired |
| **Non-example:** shortest adults measured Monday, again Tuesday | Yes, low | Hardly any | Expect almost no drift |

In the first three cases the help, or the bonus, may still have an effect. The before-and-after change just cannot measure it.

### Exit Check (Unassisted Production)

Write each answer before opening it.

> [!question] 1. Mechanism recall  
> Without looking back, explain why the lowest scorers tend to improve with no help. Use "usual level" and "luck."

> [!check]- Answer & Why  
> Picking the lowest scores collects cases with low usual levels, bad luck, or both, so the group's luck leans bad. The usual level carries over. The bad luck does not, because new luck is fresh. The expected score therefore moves toward the average.
>
> If your answer was "luck has to balance out," revisit "Why it happens." Nothing is owed.

> [!question] 2. Discrimination  
> Coaching does nothing and usual levels are stable. In which design is a rise expected?
>
> (a) Pick the worst stores by October's score, then measure change from October to November.  
> (b) Pick the worst stores by October's score, then measure change from November to December.  
> (c) Pick stores by coin flip, then measure change from October to November.

> [!check]- Answer & Why  
> **Only (a).** October's bad luck helped choose the stores *and* sits in the starting score.
>
> In (b), October's luck was used for picking, but November and December both have fresh luck. No change is expected between them. In (c), picking has nothing to do with luck.

> [!question] 3. Novel transfer  
> Headline: *"Reading app works! The 200 lowest scorers out of 5,000 students rose from 42 to 51."*
>
> Judge the claim. Then say what evidence you would want.

> [!check]- Answer & Why  
> The headline does not establish that the app works. The students were picked for extreme low scores, and test scores include luck, so some rise is expected anyway. A group of 200 does not remove that drift.
>
> Ask for equally low scorers, split by coin flip into app and no-app groups, tested the same way. Compare the two changes. If the no-app group rose from 42 to 48, the estimated app effect would be 3 points, not 9.

> [!question] 4. Spiral link  
> (i) How does this connect to *"90% Recovered!" Compared to What?*  
> (ii) How is this filter like, and unlike, the one in *The Planes That Came Back*?

> [!check]- Answer & Why  
> (i) "They went from 50 to 60" has no comparison. The counterfactual is what **these same kinds of cases** would have done without help, and it may well be improvement.
>
> (ii) In both, a filter decides which cases get your attention, and ignoring the filter misleads you. With the planes, the crucial cases were missing from view. Here, every store may be on record, but you follow a group chosen partly by its luck.

If questions 1 and 2 were not solid, rebuild the nine-store table from memory before moving on.

### Retention Anchors

**Primitives**

- Score = usual level + luck.
- Selecting on extremes means picking cases *because* of very high or low scores.
- Regression to the mean is the expected drift toward the average.

**Causal edges**

- Usual level → every month's score.
- One month's luck → that month's score only, in this model.
- Extreme score → getting picked → group whose luck leans the same way.

**Refuted**

- "They improved after help, so it worked." The same rise can happen with no help.
- "A bigger group removes the drift." It only makes the group average steadier.
- "Luck owes them a good month." New luck is just fresh.
- "Any untreated group will do." It must be similarly extreme.

**The question to ask:** *Were they picked for being extreme, and what happened to equally extreme cases that got no help?*

## Tight but Wrong: Noise Versus Bias

## Tight but Wrong: Noise Versus Bias

### Advance Organizer

You have met two kinds of trouble. **Confounding** and **selection** can push a result away from the truth. **Luck** can make a small sample bounce around. This unit separates them, because they need different cures.

When you read a study, you will ask two questions, not one:

1. How much could luck have moved this number?
2. Is the method leaning one way, whatever luck does?

> [!question] Entry Prediction  
> A town has 200,000 adults. Suppose we secretly know that **40%** of them support building a new park.
>
> - **Method A:** Pick 100 adults by chance from the full list of residents. All of them answer.
> - **Method B:** Ask 2,500 people walking into the existing park. All of them answer.
>
> Which result will probably land closer to 40%: **A**, **B**, or about the same? Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **Method A**, almost certainly, even though it asks 25 times fewer people.
>
> A's rough luck margin is $1/\sqrt{100} = 1/10$, or about 10 points. B's is $1/\sqrt{2500} = 1/50$, or about 2 points. But people walking into a park probably like parks more than the typical adult does. B's small margin is wrapped around the wrong number.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: run each poll several times

Imagine running each method four times with fresh people. These numbers are made up to show the pattern.

| Method | Run 1 | Run 2 | Run 3 | Run 4 | Average | Truth |
| --- | --- | --- | --- | --- | --- | --- |
| A: full list, 100 people | 46% | 33% | 42% | 39% | 40% | 40% |
| A: full list, 2,500 people | 41% | 39% | 40% | 40% | 40% | 40% |
| B: park entrance, 100 people | 76% | 63% | 72% | 69% | 70% | 40% |
| B: park entrance, 2,500 people | 71% | 69% | 70% | 70% | 70% | 40% |

Read **down** from 100 people to 2,500: the runs bunch together for both methods. Read **across** to the average: B stays 30 points too high at either size.

#### Why B leans

```mermaid
flowchart LR
    E["Enjoys using parks"] --> S["Supports a new park"]
    E --> V["Walks into the existing park"]
    V --> F[["Selection filter: gets asked by Method B"]]
```

Enjoying parks affects both the answer and the chance of being asked. Asking more people at the same entrance sends every one of them through the same filter.

#### Representational: the archery picture

Each **arrow** is the result of one whole run of a poll. The **bullseye** is the truth.

- **Left target:** small polls from the full list. The arrows are scattered, but centered on the bullseye.
- **Middle target:** large park-entrance polls. The arrows are tightly grouped, but off-center.
- **Right target:** many more park-entrance polls. The group gets denser and no closer.

<!-- tapestry-visual:start id=ch05.it05.v1 -->
![Three targets. The first has widely scattered arrows centered on the bullseye. The second has a tight group away from the bullseye. The third has a much denser group in the same off-center place.](Attachments/ch05_it05_v1.jpg)
*Tight grouping is precision. Landing near the bullseye is accuracy. Extra arrows from the same crooked aim do not fix the aim.*
<!-- tapestry-visual:end id=ch05.it05.v1 -->

If you combined all the arrows on the right target into one giant poll, you would pin down the middle of that cluster very sharply. The middle would still be in the wrong place.

**Where the picture breaks:** an archer can see the bullseye and correct the aim. A researcher usually cannot see the truth. A tight group looks reassuring whether or not it is centered, so you have to find the lean by checking **how the data were collected**.

#### Abstract: name the two parts

- **Random error** (noise, or *scatter*): the part of a miss that changes unpredictably from one run to the next.
- **Systematic error** (**bias**, or *tilt*): the part that keeps pushing the same way when you repeat the study the same way.
- **Precision:** how close repeated results are to **each other**.
- **Accuracy:** how close results are to the **truth**.

$$
\text{miss} = \text{estimate} - \text{truth} = \text{tilt} + \text{scatter}
$$

Here tilt is the long-run average of the method minus the truth. Scatter is one result minus that long-run average.

For Run 1 of the small park poll: the miss is $76 - 40 = 36$ points. The tilt is $70 - 40 = 30$ points, and the scatter is $76 - 70 = 6$ points.

**The invariant rule:** collecting more data in the same way shrinks scatter and leaves tilt where it is.

### First-Principles Mechanism & Misconceptions

#### Why size works on one and not the other

Chance pushes some answers up and others down. As you add people, these pushes partly cancel. The total wiggle in the **count** grows like $\sqrt{n}$, but you divide by $n$ to get a percentage. So the wiggle in the percentage shrinks, roughly like $1/\sqrt{n}$. Four times the sample gives about half the luck margin.

Tilt does not cancel, because it has a direction. If the filter lets in too many park lovers, it does so for the first hundred people and for the next million.

#### Misconception 1: "A large enough sample removes bias"

> [!question] Predict  
> In 1936 the *Literary Digest* poll got about 2.3 million replies. It gave Roosevelt about 43% of the vote. Roughly how large was its luck margin, and how large was its actual miss?

> [!check]- Answer & Why  
> **Refute:** $\sqrt{2{,}300{,}000}$ is about 1,500, so the rough luck margin was about $1/1500$, **under 0.1 of a point**. Roosevelt actually got about 61%, a miss of about **18 points**, more than 200 times that margin.
>
> **Repair:** The huge sample dealt with scatter. It did nothing about who was on the mailing list or who chose to reply.

#### Misconception 2: "A narrow margin of error means the number is right"

Reports often call the luck margin the **margin of error**. The name suggests it covers every error. The $1/\sqrt{n}$ margin does not.

> [!question] Predict  
> A report says: "70% support the new park, margin of error 2 points." It used Method B. What does the "2 points" tell you?

> [!check]- Answer & Why  
> **Refute:** It does not mean the truth is near 70%. The truth in our town is 40%.
>
> **Repair:** It says roughly how much **this method** would wobble by luck. It says nothing about where the method is centered. A narrow margin is evidence of precision, not accuracy.

#### Tilt depends on the question

Recall ice cream and drownings. More days of data can measure their **association** more precisely. As a description ("days with more ice cream sales have more drownings"), that can be accurate.

As an answer to "how many drownings does ice cream **cause**?", it is tilted by summer heat. Confounding is a source of systematic error in a causal claim, and more days of the same data will not remove it.

#### Boundary conditions

- **Asking everyone on a list** removes luck from picking who is asked. It can still be biased if the list misses people or the question leads them.
- **A small biased study** has both problems: scatter and tilt.
- **One lucky run** of a biased method can land near the truth, when scatter happens to offset tilt. The method is still biased.
- **A method with no tilt** can still give a badly wrong single result if the sample is small.
- **Reducing bias** takes a change in method, such as fixing who gets reached or comparing like with like. More of the same is not enough.

#### Worked example: the library survey

**Claim:** "85% of adults in our town read a book last month." A library handed 400 forms to people at its front desk, and all were returned.

| Step | Reasoning | Why this step |
| --- | --- | --- |
| 1. Name the target | All adults in town | Bias is judged against what you want to know |
| 2. Trace the path | Adult → visits library → gets form → reports own reading | Filters and measurement problems hide along the path |
| 3. Size the scatter | $1/\sqrt{400} = 1/20$, about 5 points | This is what luck could plausibly do |
| 4. Find the tilt | Library visitors likely read more than typical adults | A filter linked to the answer leans the result **upward** |
| 5. Check measurement | Some people may claim reading to look good | This also leans **upward** |
| 6. Ask "what if 4 times bigger?" | Margin falls to about 2.5 points; both tilts remain | This separates scatter from tilt |

**Verdict:** The town figure is probably below 85%. These data tell us the likely direction of the error, but not its size.

#### Faded example: the delivery report

A company reports that 70% of orders arrive on time, based on 2,500 orders where the customer tapped "Received." Customers who cancel because an order is very late never tap it.

> [!question] Complete the steps
>
> 1. The rough luck margin is ______.
> 2. The missing cases are ______.
> 3. The reported share is probably too ______.
> 4. With 10,000 orders logged the same way, the margin becomes ______ and the tilt ______.

> [!check]- Answer & Why
>
> 1. About **2 points**, since $1/\sqrt{2500} = 1/50$.
> 2. **Very late orders that were cancelled.** They drop out because of the very thing being measured.
> 3. Too **high**, because late orders are removed from the bottom of the fraction (the denominator) while on-time ones stay.
> 4. About **1 point**, and the tilt **stays**. New orders pass through the same filter.

### Contrasting Cases

| Case | If repeated the same way | Would 10 times more of the same help? | Verdict |
| --- | --- | --- | --- |
| A shop checks 100 receipts picked by chance from all of last month's | Results land above and below the truth | Yes, scatter shrinks | **Random error** |
| A blood pressure cuff reads 8 units high every time | Every reading leans high | No | **Systematic error** from the instrument |
| A walking app finds that users who turn on reminders walk more, across 3 million users, and credits the reminders | The same kind of motivated people choose reminders | No | **Systematic error** in the causal claim |
| A cuff's readings jump 8 units up or down unpredictably | Readings spread around the true value | Yes, averaging more readings helps | **Random error** from the instrument |
| **Non-example:** support was 40% in March and 55% in June because opinion really changed | The truth itself differs | Not the issue | **Not an error** by either poll |

A single miss cannot tell you which kind you have. Ask what the **method** would do over many runs.

The two properties can occur in any combination:

|  | Little tilt | Large tilt |
| --- | --- | --- |
| **Little scatter** | Precise and accurate | Precise but inaccurate: the dangerous one |
| **Large scatter** | Imprecise; right on average | Imprecise and off-center |

### Exit Check (Unassisted Production)

Answer from memory before opening each one.

> [!question] 1. Mechanism recall  
> Explain why more data shrinks random error but not systematic error.

> [!check]- Answer & Why  
> Random pushes go in both directions, so they partly cancel as observations pile up. A systematic push goes in one direction for observations collected the same way, so there is nothing to cancel it.

> [!question] 2. Discrimination  
> Label each mainly **scatter** or **tilt**:  
> (a) A thermometer always reads 2 degrees high.  
> (b) A poll asks 50 people picked by chance from the full list, and all answer.  
> (c) A diet report counts weight loss only among the 100,000 people who finished the program.

> [!check]- Answer & Why  
> (a) **Tilt:** the error repeats in one direction.  
> (b) **Scatter:** the method has no evident lean, but 50 is small, with a margin of about 14 points.  
> (c) **Tilt:** this is a completers-only analysis. People who saw poor results were probably more likely to quit, which makes the program look better. The large count does not repair that.

> [!question] 3. Novel transfer  
> A ride-hailing company reports: "Drivers who switched on our route tool hit their weekly target 12 percentage points more often. We studied 40,000 drivers; margin of error about 1 point." Drivers chose whether to switch it on. Does this show the tool **causes** the gain?

> [!check]- Answer & Why  
> **No, not on this evidence.** The narrow margin suggests luck is an unlikely explanation for most of the 12-point gap. It does not address who chose the tool. Full-time or experienced drivers may be both more likely to switch it on and more likely to hit targets, which would inflate the gap.
>
> A better check compares users and non-users **within** slices of similar hours and experience. Unmeasured differences could still remain. The tool might work; this comparison does not settle it.

> [!question] 4. Spiral link  
> What do "ice cream causes drownings" and the 1936 *Literary Digest* miss have in common? Would 10 times more of the same data rescue either?

> [!check]- Answer & Why  
> Both involve **systematic error**, from different sources. Ice cream and drownings share a common cause (hot weather), so the causal reading is confounded. The *Digest* had a sample that differed from the voters it wanted to describe. More of the same data would give a sharper version of each misleading answer.

### Retention Anchors

**Primitives**

- Random error = scatter. Systematic error (bias) = tilt.
- Precision = close to each other. Accuracy = close to the truth.
- miss = tilt + scatter

**Causal edges**

- More observations → less scatter (roughly $1/\sqrt{n}$ for a percentage)
- Same leaky filter, more observations → same tilt
- Unhandled common cause → tilted causal estimate
- Better collection or fairer comparison → can reduce tilt

**Refuted**

- ✗ "A bigger sample removes bias." It mainly tightens the scatter.
- ✗ "A narrow margin means a correct number." It can be a tight margin around the wrong answer.
- ✗ "A precisely measured association shows cause." Precision does not remove confounding.

**Reading habit:** *How much could luck move it? Which way could the method lean?*

## Chapter 5 Synthesis: Noise: What Luck Alone Can Do

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    S["Source with a true value"] --> D["Draw or collection process"]
    D --> E["Estimate from the cases you saw"]

    L["Luck of the draw"] --> N["Noise: random scatter"]
    C["Number of cases, n"] -->|"more cases, less scatter in shares"| N
    N --> E

    F["Selection filter"] --> B["Bias: a tilt that tends to repeat"]
    K["Confounder"] -->|"tilts causal comparisons"| B
    B --> E

    N -->|"small groups swing more"| X["Extreme rates at both ends"]
    X --> P["Cases picked for being extreme"]
    P -->|"new luck is fresh"| R["Regression to the mean"]

    E --> Q{"Could luck alone produce this gap?"}
    R --> G["Compare with equally extreme untreated cases"]
    G --> Q
    Q -->|"Yes, easily"| U["Cause still unclear"]
    Q -->|"Rarely"| V["Look for a reason: effect, bias or confounder"]
```

The short version is **miss = tilt + scatter**. More cases mainly shrink the scatter. Better collection and fairer comparisons deal with the tilt.

### Side-by-Side Discrimination Table

| Confusable pair | Think of the first when... | Think of the second when... | Failure if you mix them up |
| --- | --- | --- | --- |
| **Noise** vs **bias** | Results bounce around from one fresh draw to the next | The method keeps leaning the same way | Collecting more data through the same leaky filter |
| **Precision** vs **accuracy** | You ask whether repeated results are close to each other | You ask whether results are close to the truth | Trusting a tight margin around a wrong answer |
| **Gap in counts** vs **gap in shares** | You subtract one total from another (typical luck grows like $\sqrt{n}$) | You compare percentages (luck shrinks like $1/\sqrt{n}$) | Believing luck must "even out" the counts |
| **Highest or lowest rank** vs **surprising result** | You only know the order of the rates | You know each rate *and* how many cases it rests on | Praising or blaming tiny groups for luck |
| **Regression to the mean** vs **treatment effect** | Extreme cases drift back, even without help | Helped cases improve *more* than equally extreme unhelped ones | Giving the treatment credit for the whole rebound |
| **Selection filter** vs **confounder** | *Which cases got into your data* is tilted | A *common cause* affects both the treatment and the outcome | Applying the wrong fix |

### Interleaved Practice Set

> [!question] 1. The coffee chain  
> A chain has many branches, and 60% of all its ratings are five stars. Last month:
>
> - Branch A got 36% five stars from 25 ratings.
> - Branch B got 52% five stars from 400 ratings.
>
> (a) Which result is more surprising?  
> (b) Branch A was coached because of its score, and next month it reached 56%. Did coaching work?

> [!check]- Answer & Why  
> **(a) Branch B**, even though Branch A has the lower rate.
>
> - A's rough luck margin is $1/\sqrt{25} = 20$ points. It missed 60% by 24 points, or **1.2 margins**.
> - B's margin is $1/\sqrt{400} = 5$ points. It missed by 8 points, or **1.6 margins**.
>
> Both deserve a look, but neither is proven to be worse. With many branches, a few can land outside the margin by luck.
>
> **(b) We can't tell.** A was picked for an extreme score, so we would expect it to drift toward its usual level even with no coaching. Compare it with equally low, similar-sized branches that were not coached.

> [!question] 2. Two polls  
> A town is debating a bike lane. A voluntary online poll of 40,000 people shows 70% support. A random poll of 400 residents, with nearly everyone responding, shows 52%. A councillor says, "The online poll is 100 times bigger, so use it." Do you agree?

> [!check]- Answer & Why  
> **No.** The online poll lets people select themselves, perhaps mostly those who care strongly about bike lanes. Its large size cannot remove that filter, and the $1/\sqrt{n}$ margin does not describe its possible error.
>
> The random poll is noisier, with a margin of about 5 points (roughly 47% to 57%). It is the better estimate, but it **cannot settle whether a majority supports the lane**.
>
> To narrow the margin to about 2.5 points, randomly sample about **1,600** residents.

> [!question] 3. Tutoring the lowest scorers  
> The 60 lowest scorers on a test are split **at random** into two groups of 30. Both start with an average of 52. After a term, the tutored group averages 63 and the untutored group averages 59.
>
> A computer then shuffles the 60 score changes into two groups many times. A gap of 4 points or more, in either direction, appears 22 times in 100. What can you conclude?

> [!check]- Answer & Why
>
> - The tutored group rose 11 points, but the untutored group also rose **7 points**. That rise might reflect regression to the mean, a term of ordinary learning or familiarity with the test.
> - The extra rise with tutoring is $11 - 7 = 4$ points.
> - Luck in the random split produces a gap that large fairly often (22 times in 100).
>
> So the study **has not clearly shown** that tutoring works. It also has not shown that tutoring does nothing. A larger randomized study could measure the effect more precisely.
>
> Notice that $1/\sqrt{n}$ was not used here. That shortcut is for percentages, not average test scores.

> [!question] 4. Two coin experiments  
> Ana gets 60 heads in 100 flips. Ben gets 5,100 heads in 10,000 flips. Ben says, "My heads-minus-tails gap is ten times yours, so my evidence of an unfair coin is much stronger." Is he right?

> [!check]- Answer & Why  
> **No.** Compare each gap with the typical luck for that number of flips.
>
|  | Heads minus tails | Typical wiggle, $\sqrt{n}$ | Size of the gap |
| --- | --- | --- | --- |
| Ana | 20 | 10 | 2 wiggles |
| Ben | 200 | 100 | 2 wiggles |
>
> Their results are **about equally surprising** for a fair coin.
>
> If Ben kept getting 51% heads over 1,000,000 flips, the gap would be 20,000 against a typical wiggle of 1,000. That would be very hard to blame on luck. A small difference in share can be convincing when there are enough cases.

### Novel Transfer Challenge

> [!question] The beekeepers' miracle feed  
> Beekeepers report their winter hive losses on a voluntary online form. The average loss is 30%. An association picks the 10 apiaries with the highest loss rates, each with about 5 hives, and gives them a new feed.
>
> The next winter, **6 of the 10** send in reports. Their average loss has fallen from 70% to 30%. The newsletter announces, "New feed cuts losses by more than half!"
>
> Give at least three reasons to doubt the headline, then design a better test.

> [!check]- Answer & Why  
> **Reasons for doubt**
>
> 1. **Tiny groups:** with about 5 hives, one hive changes an apiary's loss rate by 20 points. Extreme rates can easily happen by luck.
> 2. **Regression to the mean:** the apiaries were picked *because* their losses were extreme. A fall toward 30% could happen with no new feed.
> 3. **Missing reports:** 4 apiaries disappeared. If keepers with heavy losses quit or stayed silent, the remaining six would look better than the full group.
> 4. **Unfair before-and-after:** the first average covers 10 apiaries, while the second covers only 6.
> 5. **No comparison:** a milder winter could have reduced losses everywhere.
>
> **A better test**
>
> - Enroll many high-loss apiaries *before* giving any feed.
> - **Randomly** assign half to the new feed and half to the usual care.
> - Follow both groups through the same winter and chase every report, including reports from keepers who quit.
> - Compare the two groups, then ask: *"If the feed did nothing and we dealt again, how often would we see a gap this large?"*
>
> **A subtle point:** hives in the same apiary share weather and disease, so they are not independent draws. Counting every hive as a separate case in $1/\sqrt{n}$ would likely make the result look more certain than it is. Adding more apiaries helps more than adding hives to the same few.
>
> **Verdict:** the feed might work, but this evidence cannot show it.

**Four questions to carry out of this chapter:**

1. Out of how many?
2. How far could luck move it?
3. Which way could the method lean?
4. Were these cases picked for being extreme?


# p-Values Without Superstition

## The Shuffle Test: Could Random Labels Do This?

## The Shuffle Test: Could Random Labels Do This?

### Advance Organizer

**Goal.** A report says "Group A did better than Group B." You will learn to check, by hand, how easily **luck in who got which label** could produce a gap that big.

**When the procedure applies.** You have two groups, one result for each person or thing, and a gap between the groups.

All studies and numbers in this unit are invented for teaching.

**What you need first**

- **Deal Again (ch05.it01):** dealing again from the same deck gives different results, even though the deck has not changed.
- **Chance as long-run counting (ch00.it06):** a chance is the share of times something happens over many repeats.

**The path**

1. **The "nothing is going on" story.** We need this first, because a shuffle needs a rule for what stays fixed and what moves.
2. **The shuffle test.** This acts out that story with cards.
3. **The p-value.** This is a share counted from those shuffles.

> [!question] Prerequisite Check  
> A deck has 10 cards, 3 of them red. You shuffle and draw one card, over and over. What share of draws will be red in the long run? If you deal 5 cards twice, must you get the same number of reds?

> [!check]- Answer & Why  
> About $3/10$ of draws will be red, because 3 of the 10 equally likely cards are red. Two deals of 5 need not match: the deck stays fixed, but which cards land in your hand changes. That second idea drives this whole unit.

### Entry Prediction

Six students take a quiz. Three used flashcards and three reread their notes.

| Group | Scores | Total |
| --- | --- | --- |
| Flashcards | 9, 8, 6 | 23 |
| Reread | 7, 5, 4 | 16 |

> [!question] Entry Prediction  
> Suppose the study method made **no difference at all**. You split these same six scores into two groups of three. Can the two totals come out equal?

> [!check]- Answer & Why  
> No. The six scores add to 39, which is an odd number, so it cannot split into two equal whole-number totals. **Some gap appears even when the label does nothing.** So "there is a gap" tells you very little. The useful question is how often a gap *this big* appears.

### Conceptual Why + Worked Example

#### Step 0: the story to test

Start by supposing the boring explanation is true:

> Each student would have scored exactly the same with either study method.

This is the **"nothing is going on" story**. Its short name is the **null** (null means "nothing").

The null is something we *assume* in order to see what follows. We have not observed it. As you learned earlier, one student's individual effect is never directly seen.

#### Why shuffling acts out the null

If the null is true, each score belongs to the **student**, and the label is just a sticker. The sticker "flashcards" could have landed on any three students, and their scores would not change.

So we write each score on a card, shuffle, and deal three cards to "flashcards" and three to "reread." Each deal is one result that luck in labeling could have produced. This is the **shuffle test**.

It is *Deal Again* with one twist: the deck is your own data, and what gets re-dealt is the labels.

```mermaid
flowchart TD
    A["Real data: record the real gap"] --> B["Assume the null: each result stays with its owner"]
    B --> C["Shuffle the labels and keep the same group sizes"]
    C --> D["Record the gap for this deal"]
    D --> E{"All deals listed, or enough shuffles?"}
    E -- "No" --> C
    E -- "Yes" --> F["p = share of gaps at least as extreme as the real gap"]
```

> [!question] Checkpoint: write a null  
> Five plants got a new fertilizer and five did not. The fertilized plants grew taller. State the null, and say what you would write on the cards.

> [!check]- Answer & Why  
> Null: each plant would have reached the same height with or without the fertilizer. Write each plant's **height** on a card. The heights stay fixed, and only the labels "fertilizer" and "none" get re-dealt. If you changed the heights, you would no longer be acting out "the label does nothing."

#### Step 1: record the real gap

The real gap is $23 - 16 = 7$ total points.

*Why totals are fine here:* both groups have 3 students, so a bigger gap in totals always means a bigger gap in averages.

#### Step 2: deal every possible way

With six cards we can list everything. There are 20 ways to choose which three get "flashcards." They form 10 pairs of groups, and each pair counts twice because either side could get the flashcard label.

| One group | Other group | Gap in totals | Deals |
| --- | --- | --- | --- |
| 9, 8, 7 | 6, 5, 4 | **9** | 2 |
| 9, 8, 6 | 7, 5, 4 | **7** (the real one) | 2 |
| 9, 8, 5 | 7, 6, 4 | 5 | 2 |
| 9, 7, 6 | 8, 5, 4 | 5 | 2 |
| 9, 8, 4 | 7, 6, 5 | 3 | 2 |
| 9, 7, 5 | 8, 6, 4 | 3 | 2 |
| 9, 5, 4 | 8, 7, 6 | 3 | 2 |
| 9, 7, 4 | 8, 6, 5 | 1 | 2 |
| 9, 6, 5 | 8, 7, 4 | 1 | 2 |
| 9, 6, 4 | 8, 7, 5 | 1 | 2 |

#### Step 3: see the pile

**Figure (svg_diagram): all 20 deals, one dot each**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 175" width="100%" role="img" aria-label="Dot plot of the flashcard total minus the reread total for all 20 deals. Four dots sit at gaps of minus 9, minus 7, plus 7 and plus 9.">  
<title>(svg_diagram) All 20 deals of the six score cards</title>  
<line x1="18" y1="125" x2="502" y2="125" stroke="#888" stroke-width="2" />  
<g fill="`#d9730d`"><circle cx="40" cy="110" r="10" /><circle cx="88" cy="110" r="10" /><circle cx="424" cy="110" r="10" /><circle cx="472" cy="110" r="10" /></g>  
<g fill="none" stroke="#888" stroke-width="2"><circle cx="136" cy="110" r="10" /><circle cx="136" cy="86" r="10" /><circle cx="184" cy="110" r="10" /><circle cx="184" cy="86" r="10" /><circle cx="184" cy="62" r="10" /><circle cx="232" cy="110" r="10" /><circle cx="232" cy="86" r="10" /><circle cx="232" cy="62" r="10" /><circle cx="280" cy="110" r="10" /><circle cx="280" cy="86" r="10" /><circle cx="280" cy="62" r="10" /><circle cx="328" cy="110" r="10" /><circle cx="328" cy="86" r="10" /><circle cx="328" cy="62" r="10" /><circle cx="376" cy="110" r="10" /><circle cx="376" cy="86" r="10" /></g>  
<g fill="#888" font-size="14" text-anchor="middle"><text x="40" y="143">-9</text><text x="88" y="143">-7</text><text x="136" y="143">-5</text><text x="184" y="143">-3</text><text x="232" y="143">-1</text><text x="280" y="143">+1</text><text x="328" y="143">+3</text><text x="376" y="143">+5</text><text x="424" y="143">+7</text><text x="472" y="143">+9</text><text x="260" y="166">Flashcard total minus reread total (filled = 7 or more either way)</text></g>  
</svg>

#### Step 4: count the deals at least as extreme

**At least as extreme** means a gap as big as the real one, or bigger. Here that is 7 or 9.

In this unit we count **both directions** unless a question says otherwise: a 7-point lead for rereading is just as lopsided as a 7-point lead for flashcards. That gives the 4 filled dots.

#### Step 5: turn the count into a share

$$
p = \frac{\text{deals with a gap at least as extreme as the real one}}{\text{all deals}} = \frac{4}{20} = 0.20
$$

This share is the **p-value**.

**Correct reading:** *If the method made no difference to anyone, random labels would produce a gap of 7 or more in 20% of deals.*

So luck in labeling makes a gap like this fairly often. These data do not separate "flashcards help" from "luck of the deal" very well.

**With bigger groups**, listing every deal is impractical. A computer shuffles many times, say 1,000, and you use the share among those shuffles. That share is an estimate of the all-deals share, so it wiggles a little from run to run.

#### What p is NOT

Two tempting readings are both wrong:

- ✗ "There is a 20% chance this result was due to chance."
- ✗ "There is a 20% chance flashcards do nothing."

We **assumed** "flashcards do nothing" before dealing a single card. A number calculated inside that assumption cannot also tell you how likely the assumption is.

This is the **flipped conditional** you met earlier:

| Question | Does the shuffle answer it? |
| --- | --- |
| Of worlds where nothing is going on, what share give a gap this big? | **Yes.** This is p. |
| Of gaps this big, what share come from worlds where nothing is going on? | **No.** |

#### Proof with two coin drawers

You flip a coin 10 times and get 9 or more of the same side. For a fair coin, this happens in 22 of 1,024 equally likely flip sequences, so $p \approx 0.02$.

- **Drawer A holds only fair coins.** Any coin that gave this result is fair. The chance that nothing odd is going on is **100%**.
- **Drawer B holds only two-headed coins.** A coin from it gives 10 heads every time. The chance that it is fair is **0%**.

The result can be 10 heads in both cases, with the same p-value, yet the chance that the coin is fair is completely different. That chance depends on what was in the drawer (the **base rate**), and the p-value never looks in the drawer.

> [!question] Checkpoint  
> A study reports $p = 0.03$. Rewrite "there is only a 3% chance the treatment does nothing" so that it is correct.

> [!check]- Answer & Why  
> "**If** the treatment did nothing, a gap at least this large would turn up about 3% of the time through luck in the labels." The condition "if the treatment did nothing" has to come first, because the 3% is a share of *those* deals. It is not a share of treatments that do nothing.

### Faded Example

Eight seeds are tested. Four were soaked first and four were planted dry.

| Group | Sprouted | Did not sprout |
| --- | --- | --- |
| Soaked | 4 | 0 |
| Dry | 1 | 3 |

Write **1** on a card for "sprouted" and **0** for "did not." That gives five 1-cards and three 0-cards. There are 70 ways to deal four of the eight cards to "soaked."

> [!question] Fill the missing steps
>
> 1. State the null.
> 2. Fill in the gap sizes.
>
| Sprouted, soaked | Sprouted, dry | Gap size | Deals (of 70) |
| --- | --- | --- | --- |
| 4 | 1 | 3 | 5 |
| 3 | 2 | ___ | 30 |
| 2 | 3 | ___ | 30 |
| 1 | 4 | ___ | 5 |
>
> 3. Which rows are at least as extreme as the real result?
> 4. Calculate p.
> 5. Write the one-sentence reading.

> [!check]- Answer & Why
>
> 1. Each seed would have sprouted, or not, the same way whether soaked or dry.
> 2. The gaps are 1, 1 and 3. Gap size ignores which group is ahead.
> 3. The first and last rows, both with a gap of 3. The last row favors dry planting, but it is just as lopsided.
> 4. $p = (5 + 5)/70 = 10/70 \approx 0.14$. Using only the first row gives $5/70$, which drops one direction.
> 5. If soaking made no difference to any seed, random labels would give a gap of 3 or more sprouts in about 14% of deals.
>
> Notice that "4 out of 4 against 1 out of 4" looks dramatic, yet luck produces a gap that size about 1 time in 7.

### Boundary Conditions & Failure Modes

The shuffle test answers **one** question: could random labels easily do this? It does not say *why* the real groups differ.

Suppose app users **choose** whether to turn reminders on, and those users finish more lessons.

```mermaid
flowchart LR
    M["Motivation"] --> R["Turns reminders on"]
    M --> L["Finishes more lessons"]
    R -. "Claimed effect: p alone cannot show it" .-> L
```

A tiny p here says the link is hard to explain by label luck. Motivation, a **confounder**, could still create the whole link. Correlation is not causation, however small p is.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Confounding or self-selection | The real labels were not handed out by luck | Draw the causal diagram, and compare within slices |
| Huge but biased sample | More data shrinks luck wiggle, but **not bias** | Ask how people got into each group |
| Dropouts or filtered data | Shuffling reuses the same filtered cards | Ask who is missing |
| Linked cards, such as whole classes given one method | Shuffling students pretends each got a label separately | Shuffle class labels, the unit that was labeled |
| Same person measured under both labels | Shuffling across people breaks the pairs | Swap labels only within each person |
| Very small groups | Even a clean split may not give a small p | Do not read a large p as "no effect" |
| Helps some and harms others | The average gap can cancel out | Do not read a large p as "affects nobody" |

For the small-group row: with scores 9, 8, 7 against 6, 5, 4, the groups do not overlap at all, yet $p = 2/20 = 0.10$. Six distinct scores split 3 and 3 cannot give anything lower when both directions count.

Many reports calculate p-values with formulas instead of shuffles. Read them the same way: *assuming the null, how often would a result at least this extreme appear?* Each formula also brings assumptions of its own.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A shop shows a new "Buy" button to 200 visitors and the old one to 200 others. With the new button, 38 bought. With the old one, 26 bought. The labels are shuffled 1,000 times:
>
| Gap in buyers (new minus old) | Shuffles |
| --- | --- |
| −12 or lower | 68 |
| −10 or −8 | 101 |
| −6 to +6 | 663 |
| +8 or +10 | 102 |
| +12 or higher | 66 |
>
> State the null, find p, and reply to a manager who says, "So there is about a 13% chance the new button does nothing."

> [!check]- Answer & Why  
> **Null:** each visitor would have bought, or not, the same way with either button.
>
> **Real gap:** $38 - 26 = 12$.
>
> **p:** count both ends, so $(68 + 66)/1000 = 0.134$. Counting only the top row gives 0.066 and ignores equally lopsided deals the other way.
>
> **Reply:** "If the button made no difference, random labels would give a gap of 12 or more buyers about 13% of the time." The 13% was calculated *assuming* no difference, so it cannot be the chance of no difference. Luck in labeling remains a believable explanation, and this does not prove the button is useless.

> [!question] Transfer: a headline  
> "Reminders make people study more!" An app compared 5,000 users who turned reminders on with 5,000 who did not. The reminder group finished more lessons. None of 1,000 shuffles produced a gap as large. Does the causal claim hold?

> [!check]- Answer & Why  
> **The claim is not established.**
>
> - **What the shuffles show:** random labels rarely make a gap this big. Report this as "fewer than 1 in 1,000 shuffles," not as "p is zero," because the real labeling is itself one possible deal.
> - **What they do not show:** the cause. Users chose their own group. Motivated users may turn reminders on *and* study more. Past study habits could also lead people to turn reminders on (reverse causation).
> - **Sample size:** 10,000 users reduces luck wiggle but leaves this bias in place.
> - **A better next step:** compare users with similar past study activity. Unmeasured differences, such as motivation today, could still remain.

### Retention Anchors

**Decision triggers**

- You see a gap between two groups: ask, "Could random labels easily do this?"
- You see a p-value: begin your reading with "**If nothing were going on**, ..."
- You see a tiny p-value: next ask, "How did people get their labels, and who is missing?"

**Invariants**

- Results stay fixed, and labels move.
- Group sizes stay the same in every shuffle.
- p is the share of deals at least as extreme as the real one, including ties.

**Error traps**

| Trap | Correction |
| --- | --- |
| "p is the chance the result was due to chance" | Chance-only is assumed while calculating p |
| "p = 0.03 means a 3% chance of no effect" | That flips the conditional |
| "Small p, so the claim is true" | Confounding and selection can still explain the gap |
| "Large p, so nothing is going on" | The data may be too few to tell |
| "Big sample, so no bias" | Size reduces noise, not systematic error |

## What p < 0.05 Does Not Say

## What p < 0.05 Does Not Say

### Advance Organizer

In the shuffle test unit you built a **p-value**: the share of random label shuffles that give a gap at least as extreme as the real one. It answers one question: *if nothing is going on, how often would luck alone do this well?*

This unit asks what you may **believe** once that share is small. It joins two tools you already have:

| Tool you have | What it handles | Its job here |
| --- | --- | --- |
| Shuffle test and p-value | Noise | Flags results that luck rarely produces |
| Frequency tree | Base rates | Counts how many flagged results are real |

Two new terms:

- A **significance threshold** is the line you compare p against, by convention 0.05. A result below the line gets the label "statistically significant."
- A **false positive** is a result that clears the line although nothing is going on.

> [!question] Entry Prediction  
> A headline says: "Humming before an exam raises scores (p = 0.03)." Commit to one answer. The chance that humming really raises scores is:
>
> A) 97% B) 95% C) 3% D) Cannot be worked out from p alone

> [!check]- Answer & Why  
> **D.** The p-value was calculated entirely inside a pretend world where humming does nothing. It says how rarely that world produces a gap this big. It does not say how likely you are to be living in that world. For that you also need to know how believable the idea was before the study, and the tree below shows why.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one detector, two fields

Sweep a metal detector over two fields. It has the same habits in both: it beeps at most gold, and now and then it beeps at worthless scrap.

In the **gold-rich field**, there is plenty of gold to find, so most **beep flags** mark gold. In the **nearly barren field**, there is so much **scrap** and so little **gold** that even occasional false beeps can outnumber the real finds. The detector did not get worse. The ground changed.

<!-- tapestry-visual:start id=ch06.it02.v1 -->
![Two field cross-sections. In the gold-rich field, eight flags sit over gold and one over scrap. In the nearly barren field, one flag sits over gold and two over scrap.](Attachments/ch06_it02_v1.jpg)
*Same detector habits, different ground: most flags on the left mark gold, most on the right mark scrap. Illustrative counts, not a 5% false-beep rate.*
<!-- tapestry-visual:end id=ch06.it02.v1 -->

The mapping is: a beep is a significant result, gold is a true idea, scrap is an idea with nothing going on, and the richness of the field is how often ideas of this kind are true.

The analogy breaks in one important place. With a detector you can dig and check straight away. With a study, the beep is often all you have.

#### Representational: push 1,000 ideas through a tree

Imagine 1,000 separate studies, each testing one idea once. Assume:

- **100** ideas are true and **900** have nothing going on.
- The test catches **80 of every 100** true ideas (its detection rate, an assumed round number).
- The threshold is 0.05, so **5 of every 100** nothing-ideas clear the line by luck. This is the test's false-alarm rate.

```mermaid
flowchart TD
    A["1,000 tested ideas"] --> T["100 true"]
    A --> N["900 nothing going on"]
    T --> TS["80 significant: real finds"]
    T --> TN["20 not significant: missed"]
    N --> NS["45 significant: false positives"]
    N --> NN["855 not significant"]
    TS --> S["125 significant results"]
    NS --> S
    S --> F["45 of 125 are false = 36%"]
```

The same counts as a two-way table:

|  | p below 0.05 | p not below 0.05 | Total |
| --- | --- | --- | --- |
| Idea true | 80 | 20 | 100 |
| Nothing going on | **45** | 855 | 900 |
| Total | 125 | 875 | 1,000 |

The number 45 gives two very different shares:

- **Row share:** of the 900 nothing-ideas, $45 / 900 = 5\%$ came out significant. The threshold controls this.
- **Column share:** of the 125 significant results, $45 / 125 = 36\%$ are nothing. A reader of headlines needs this.

Same top number, different denominator.

#### Change only the field

Keep the test identical and change how many of the 1,000 ideas are true.

| True ideas out of 1,000 | Real finds | False positives | All significant | False share |
| --- | --- | --- | --- | --- |
| 500 (plausible field) | 400 | 25 | 425 | about 6% |
| 100 | 80 | 45 | 125 | 36% |
| 20 (long shots) | 16 | 49 | 65 | about 75% |
| 0 (all wrong) | 0 | 50 | 50 | 100% |

#### Abstract: the invariant rule

Call the share of tested ideas that are true the **plausibility** of the field. It is a base rate.

$$
\text{False share of significant findings} = \frac{\text{false positives}}{\text{false positives} + \text{real finds}}
$$

With the detector held fixed, **the rarer true ideas are, the larger the false share**. The threshold stays at 5% while the false share can sit far below it or far above it.

### First-Principles Mechanism & Misconceptions

#### Why the threshold cannot tell you the false share

Suppose nothing is going on. Then your real result is just one more shuffle. A result gets p below 0.05 only by landing among the most extreme 5% of shuffles, so this happens to nothing-ideas about 5 times in 100.

That reasoning never asks how many ideas are true. It looks only at the bottom branch of the tree (the 900). The false share depends on **both** branches.

#### Worked example: the humming headline

"Humming before an exam raises scores (p = 0.03)."

| Step | What you do | Why |
| --- | --- | --- |
| 1. Judge plausibility | Assume about 40 in 1,000 ideas like this are true | Humming is a long shot. This is a judgement, so state it openly |
| 2. Count real finds | $40 \times 80\% = 32$ | Only true ideas can produce real finds |
| 3. Count false positives | $960 \times 5\% = 48$ | Nothing-ideas still clear the line by luck |
| 4. Find the false share | $48 / (32 + 48) = 60\%$ | The headline is one of the 80 significant results, so they form the denominator |
| 5. State a verdict | "Interesting, but I would not believe it yet" | Among claims like this, more significant results are false than real |

> [!question] Faded example: you finish it  
> A team tests menu changes. Out of 1,000 ideas like theirs, assume **200** are true. Detection rate is 80% and the threshold is 0.05. Real finds are $200 \times 80\% = 160$.
>
> What are the false positives, and what is the false share of significant results?

> [!check]- Answer & Why  
> False positives: $800 \times 5\% = 40$. The 5% applies to the **800 nothing-ideas**, not to all 1,000.
>
> False share: $40 / (160 + 40) = 20\%$. The denominator is every result that cleared the line. So about 1 in 5 of this team's "wins" is luck, four times the 5% many people expect.

#### Boundaries of the tree

- **It describes a batch.** The false share is for all results below the line taken together. A result at p = 0.049 is weaker evidence than that batch average, and one at p = 0.001 is stronger.
- **Plausibility is a judgement.** No study hands it to you. Try a generous value and a stingy one, and see whether your verdict changes.
- **It counts only luck.** It assumes chance is the only way a nothing-idea gets through, and that the shuffles fit how the data arose. Confounding and selection open other doors.
- **"Not significant" does not mean "nothing."** In the first tree, 20 true ideas were missed.

#### Refutation 1: "p < 0.05 means 95% likely to be true"

> [!question] Predict  
> A result has p below 0.05. Using the long-shot row (20 true ideas per 1,000), are 95 in 100 such results real?

> [!check]- Answer & Why  
> **Refute:** Only 16 of 65 are real, about 25 in 100.
>
> **Why the mistake happens:** "5% of nothing-ideas look significant" gets flipped into "5% of significant results are nothing." This is the flipped conditional again.
>
> **Repair:** Read p < 0.05 as "luck alone would rarely do this." Then ask, "How often are claims like this true?"

#### Refutation 2: "A significant association shows cause"

> [!question] Predict  
> Phone owners who use a step-counter app have lower blood pressure than those who do not (p = 0.001). Does the app lower blood pressure?

> [!check]- Answer & Why  
> **Refute:** Not shown. People already keen on their health may both install the app and have lower blood pressure (healthy-user bias, a common cause). Low p makes luck a weak explanation and leaves that fork untouched.
>
> **Repair:** A small p addresses noise only. Check common causes, reverse causation and selection separately.

#### Refutation 3: "A much larger sample would remove the bias"

> [!question] Predict  
> The app study grows from 2,000 people to 200,000, recruited the same way. What happens to the noise, and to the bias?

> [!check]- Answer & Why  
> **Refute:** Noise shrinks, roughly as $1/\sqrt{n}$. Bias stays, because health-keen people are still the ones installing the app.
>
> **Repair:** More data gives a more precise answer to the comparison you set up. If that comparison is unfair, you get a precise wrong answer, often with a tiny p.

### Contrasting Cases

|  | Case A: long shot | Case B: plausible idea | Non-example: unfair comparison |
| --- | --- | --- | --- |
| Claim | Humming raises scores | Appointment reminders reduce no-shows | A physio programme harms recovery |
| p | 0.01 | 0.04 | below 0.001 |
| Main doubt | True ideas of this kind are rare | Less doubt from the base rate | Severe injuries crowd into the programme |
| Verdict | Wait for more evidence | More believable than A, if the comparison is fair | Claim fails |

A has the smaller p, yet B can easily be the safer bet. A p-value cannot rank claims whose starting plausibility differs widely.

#### Inside the non-example

| Recovered | Programme | No programme |
| --- | --- | --- |
| Mild injury | 180 of 200 (90%) | 680 of 800 (85%) |
| Severe injury | 480 of 800 (60%) | 110 of 200 (55%) |
| **Pooled** | **660 of 1,000 (66%)** | **790 of 1,000 (79%)** |

```mermaid
flowchart LR
    S["Injury severity"] --> J["Joins programme"]
    S --> R["Recovery"]
    J --> R
```

The pooled gap is 13 points **against** the programme, far too large for shuffling to produce. Yet within each severity slice, the programme does 5 points **better**. This is Simpson's paradox. The small p correctly says the pooled gap is not luck. It cannot say the gap was caused by the programme.

The within-slice result favours the programme, though unmeasured differences could still remain.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory: the 5% threshold and the false share of significant findings have different denominators. Name each, and say which one changes with plausibility.

> [!check]- Answer & Why  
> The 5% is out of **ideas with nothing going on**. The false share is out of **all significant results**, which mixes real finds with false positives. The false share changes with plausibility because plausibility sets how many real finds enter that mix.

> [!question] 2. Discrimination  
> A study reports p = 0.02. Which statement is justified?
>
> A) There is a 2% chance that nothing is going on.  
> B) If nothing were going on, a gap at least this extreme would arise about 2% of the time.  
> C) There is a 98% chance the treatment caused the gap.

> [!check]- Answer & Why  
> **B.** It starts by assuming nothing is going on and describes the data. A reverses the direction, turning "data, given nothing" into "nothing, given data." C makes the same reversal and also adds a causal claim that no p-value can supply.

> [!question] 3. Transfer: count it  
> A company tries 2,000 website ideas, each in its own A/B test. About 5% of such ideas truly work. Detection rate is 80% and the threshold is 0.05. A manager says, "Our winners are 95% reliable." Judge this.

> [!check]- Answer & Why  
> True ideas: 100, giving 80 real finds. Nothing-ideas: 1,900, giving 95 false positives. False share: $95 / 175$, about **54%**.
>
> The manager is wrong: more than half of the "winners" are luck. The 95% describes how nothing-ideas are screened out, not how reliable the winners are.

> [!question] 4. Transfer: judge a headline  
> "In 120,000 app users, those who switched on dark mode slept longer (p < 0.001). Dark mode improves sleep." Does the causal claim hold?

> [!check]- Answer & Why  
> **Not established.** Luck is an unlikely explanation, but users chose dark mode themselves. People who care about sleep may turn it on and also go to bed earlier (common cause). People with regular evening routines might be more likely to use it (another possible common cause). The large sample shrinks noise and does nothing to make the two groups comparable.

> [!question] 5. Spiral link: the flipped question  
> In court, "a 1 in 10,000 chance of a match if innocent" gets misread as "a 1 in 10,000 chance of innocence." Write the matching pair of statements for p < 0.05, and say what missing ingredient connects them.

> [!check]- Answer & Why  
> What the threshold gives: "If nothing is going on, p falls below 0.05 about 5% of the time."
>
> The misreading: "If p falls below 0.05, there is a 5% chance nothing is going on."
>
> The missing ingredient is the **base rate**: how common true ideas are, just as the court needs to know how many people could have been the source. A frequency tree turns the first statement into an answer to the second question, using that base rate and the detection rate.

### Retention Anchors

**Primitives**

- **Significance threshold:** the line for p, conventionally 0.05.
- **False positive:** clears the line although nothing is going on.
- **Plausibility:** how often ideas of this kind are true.

**Causal edges**

- Rarer true ideas → fewer real finds → larger false share.
- Larger sample → less noise. It does not remove bias.

**Refuted**

- p < 0.05 does **not** mean true, or 95% likely to be true.
- Significant association does **not** mean causation.
- A huge sample does **not** repair an unfair comparison.

**Three questions for any "significant" headline**

1. How believable was this before the study?
2. Could a fork, reverse arrow or filter have made the gap?
3. Which denominator is the speaker using?

## Twenty Subgroups, One 'Discovery'

## Twenty Subgroups, One 'Discovery'

### Advance Organizer

**Where you are:** Chapter 6, *p-Values Without Superstition*, unit 36 of 56.

**What you bring:**

- A p-value from a shuffle test is the share of "nothing is going on" shuffles that give a gap at least as extreme as the real one, and p < 0.05 does not say the claim is true.
- A chance is a long-run count: a 5% chance means about 5 times in every 100 tries.

**The problem this solves:** A report shows you one striking result with p < 0.05. How much that result is worth depends on something the headline may never mention: how many results the researchers could have shown you instead.

> [!question] Entry Prediction  
> A tea has **no effect at all** on sleep. Researchers test it separately in 20 groups of people who do not overlap. In each group, "p < 0.05" counts as a hit.
>
> What is the chance that **at least one** group gives a hit?
>
> A. About 5% B. About 20% C. About 64% D. 100%
>
> Commit to a letter before opening the answer.

> [!check]- Answer & Why  
> **C, about 64%.**
>
> - **5%** is the chance for *one* test chosen in advance. You have 20 chances to get lucky.
> - **100%** comes from adding 5% twenty times. Adding does not work here, because some sets of 20 tests produce two or three hits while others produce none.
>
> The derivation is below, and it needs only multiplication and subtraction.

### Concrete-to-Abstract Model

#### A broken study

A team asks whether a nightly cup of ginger tea helps adults sleep. They compare 1,000 tea drinkers with a comparison group of 1,000 non-drinkers. Assume the two groups are well matched, so confounding is not today's problem.

|  | Slept well | Total | Share |
| --- | --- | --- | --- |
| Tea | 520 | 1,000 | 52.0% |
| No tea | 515 | 1,000 | 51.5% |

The gap is 0.5 percentage points, with p ≈ 0.82. Gaps this large turn up all the time from luck alone.

The team then keeps looking. They cut the people into **subgroups** (smaller slices of those studied): 5 age bands × 2 sexes × 2 sleep habits (early bird or night owl). That makes 20 slices, and each person sits in exactly one.

One slice stands out, night-owl men aged 40 to 49:

|  | Slept well | Total | Share |
| --- | --- | --- | --- |
| Tea | 34 | 50 | 68% |
| No tea | 23 | 50 | 46% |

Here p ≈ 0.04. The headline reads: **"Ginger tea helps night-owl men in their 40s sleep."**

#### What happened, as a picture

Imagine someone who fires wildly at a barn wall, walks up, finds the tightest cluster of holes, and paints a bullseye around it.

<!-- tapestry-visual:start id=ch06.it03.v1 -->
![Left, a barn wall with scattered bullet holes and no target. Right, the same holes, with a marksman painting a bullseye around the closest cluster and leaving the rest outside it.](Attachments/ch06_it03_v1.jpg)
*The holes did not move. Only the target was added, after seeing where they landed.*
<!-- tapestry-visual:end id=ch06.it03.v1 -->

**How the picture maps to the study:**

- Each shot is one subgroup's test.
- The whole wall is all 20 tests.
- The painted bullseye is the decision, made after seeing results, that night-owl men in their 40s were the question.
- The other holes are the 19 slices the headline leaves out.

**Where the analogy breaks:** A visitor to the barn can see every hole, but a reader of a headline may see only the bullseye. Also, painting late does not prove the cluster was luck. It means the cluster can no longer show skill, and a fresh shot at that target is needed.

#### The structure

This is a **selection filter** applied to results instead of people. In the world we are imagining, there is no arrow from tea to sleep.

```mermaid
flowchart TD
    L["Luck in who happens to sleep well"] --> G["20 gaps, one per slice"]
    G --> F{"Filter: is p below 0.05?"}
    F -->|"Yes"| H["Reported as a discovery"]
    F -->|"No"| D["Left out of the headline"]
```

Running many tests and being able to report whichever one stands out is the problem of **multiple comparisons**.

#### Deriving the 64%

Take one test where nothing is going on.

- Chance of a false alarm: 0.05
- Chance of no false alarm: 1 − 0.05 = 0.95

For all 20 slices to stay quiet, the first must be quiet **and** the second **and** so on. The slices share no people, so treat the tests as **independent** (one result tells you nothing about another). Independent chances multiply.

$$
\text{chance all 20 are quiet} = 0.95^{20}
$$

The small 20 means "multiply twenty copies of 0.95 together." You can do this by squaring your way up:

| Tests | How to get it | Chance all quiet |
| --- | --- | --- |
| 1 | start | 0.95 |
| 2 | 0.95 squared | 0.9025 |
| 4 | previous row squared | about 0.815 |
| 5 | previous row × 0.95 | about 0.774 |
| 10 | previous row squared | about 0.599 |
| 20 | previous row squared | about 0.358 |

"At least one hit" is everything except "all quiet":

$$
1 - 0.358 = 0.642 \approx 64\%
$$

#### Check it by counting

Picture 1,000 research teams, each testing a useless tea in 20 slices. That is 20,000 tests, and 5% of them, about **1,000 tests**, are false alarms. So the average is one hit per team.

The hits are unevenly spread. About 358 teams get none, and about 642 teams share all 1,000 hits, some getting two or three. An average of 1 hit is therefore compatible with a 64% chance of at least one.

#### The general rule

With $k$ independent tests where nothing is going on:

$$
\text{chance of at least one false alarm} = 1 - 0.95^{k}
$$

| Tests behind the report | 1 | 5 | 10 | 20 | 40 |
| --- | --- | --- | --- | --- | --- |
| Chance of at least one hit | 5% | 23% | 40% | 64% | 87% |

So before weighing any reported hit, ask: **how many tests stand behind it?**

#### The repair: paint the target first

**Pre-registration** means writing down, in a dated record made before looking at the results, which group, which outcome, and which test will answer the question. A reader can then separate the planned **main result** (the question the study set out to answer) from whatever turned up along the way.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the checkout button

An **A/B test** shows two versions of something to two groups and compares them. A report says: *"The green checkout button raised purchases among Android users on weekends (p = 0.03)."* An appendix shows that 10 non-overlapping user slices were tested and only this one had p < 0.05. No slice was named in advance.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Name the claim | Green button causes more purchases in one slice | You cannot judge a claim until you know whom it is about. |
| 2. Count the tests | 10 | The reported p-value treats this as if it were the only test. |
| 3. Expected false alarms if the button does nothing | 10 × 0.05 = 0.5 | This is the long-run average number of hits from luck. |
| 4. Chance of at least one | 1 − 0.599 ≈ 40% | This is how often a useless button would hand you something to report. |
| 5. Planned or found? | Found afterward | The target was painted after the shots. |
| 6. Verdict | A lead, not an established effect | One hit in 10 is unsurprising with no effect at all. |
| 7. Next move | Write down "Android, weekends, purchases," then test on new users | New data did not help choose the target, so a false alarm is back to about 5%. |

#### Faded practice: your turn

A news story says blueberries reduce headaches in one particular slice of people. The full study tested **40** non-overlapping slices, none named in advance, and **2** had p < 0.05.

- Step 1, claim: blueberries cause fewer headaches in that slice.
- Step 2, number of tests: 40.

> [!question] Complete steps 3 to 5  
> 3. How many false alarms would you expect on average if blueberries do nothing?  
> 4. What is the chance of at least one? (Use 0.358 for 20 quiet tests.)  
> 5. What is your verdict on the 2 hits?

> [!check]- Answer & Why  
> **3.** 40 × 0.05 = **2**.
>
> **4.** All 40 quiet means the first 20 quiet and the second 20 quiet: 0.358 × 0.358 ≈ 0.128. At least one hit is 1 − 0.128 ≈ **87%**.
>
> **5.** Two hits is just what "blueberries do nothing" predicts on average, so the hits give little reason to believe an effect. This does **not** prove there is none. Treat each hit as a lead and test it on new people, with the slice written down first.

#### Misconception repair

> [!warning] Tempting but wrong  
> "The subgroup has p < 0.05, so it is as trustworthy as a planned main result."

The two can show the identical number and still come from very different procedures:

| Procedure, when the treatment does nothing | Chance it produces a "significant" headline |
| --- | --- |
| One test, named in advance | 5% |
| Best of 20 independent slices, chosen afterward | 64% |

The p = 0.04 in the tea study answers this question: *if this one slice had been the only test, how often would luck produce such a gap?* It does not account for the search that found the slice.

Three rescue attempts that fail:

- **"But there is a good explanation."** A story about why night owls respond to ginger is easy to invent once you know which slice won. A reason stated beforehand carries more weight, because it could have turned out wrong.
- **"A much bigger study would solve this."** Give every slice 100 times more people and each test of nothing still has about a 5% false-alarm chance. Twenty of them still give about 64%. A larger sample shrinks luck-sized gaps, but the 0.05 bar shrinks with them. It also does nothing to remove bias.
- **"Slicing is good practice. We did it for confounders."** It is. There you pick the slices from the causal diagram to make fair comparisons, and you look at all of them. Here the slices are searched and the winner is announced.

A well-known real case: a large 1988 study of aspirin after heart attacks (ISIS-2) found a clear overall benefit. Its authors also showed that patients born under Gemini or Libra appeared not to benefit. They reported this deliberately, to warn readers how far subgroup hunting can mislead.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Two reports each show p = 0.04. One tested a single question written down in advance. The other picked its best result from 20 subgroups. In two or three sentences, explain why the second deserves less trust.

> [!check]- Answer & Why  
> A good answer links the **search** to the **chance of a false alarm**. When nothing is going on, one planned test produces a hit about 5% of the time, but picking the best of 20 independent tests produces one about 64% of the time. A hit that would often appear with no effect does little to separate "real effect" from "luck."
>
> "Subgroups are small" is not enough. A properly run shuffle test already allows for group size. The missing allowance is for the number of tries.

> [!question] 2. A new case  
> Schools that **volunteered** to use a tutoring app were compared with schools that did not. The pre-registered main question, pass rates across all students, gave p = 0.40. The report then checked 12 districts separately, with no students shared between them. One district showed higher pass rates with p = 0.02. The headline: *"Tutoring app boosts pass rates."*
>
> Using the rounded value 0.599 for 10 quiet tests, judge the headline. What would you do next, and what problem would remain even after that?

> [!check]- Answer & Why  
> **Count the tests.** All 12 quiet is 0.599 × 0.9025 ≈ 0.54, so the chance of at least one district hit from nothing is about **46%**. (The 12 district tests are the search; the planned main test is separate.)
>
> **Judge the headline.** It is not supported. The planned question showed no clear gap, and the claim rests on a district found afterward. Its p = 0.02 is below 0.05, but it was still selected from 12 tries. The p = 0.40 also does not prove the app does nothing.
>
> **Next step.** Write down that district, the pass-rate outcome, and the test, then check them on a new group of students.
>
> **What remains.** Volunteering is self-selection. Eager schools may have had stronger teachers or more resources, a common cause of both using the app and passing. A successful fresh test would make luck a weaker explanation, but it would **not** turn this association into a causal effect.

### Retention Anchors

**Core primitives**

- **Multiple comparisons:** many tests, any of which could become the reported one.
- **At least one false alarm:** $1 - 0.95^{k}$ for $k$ independent tests of nothing. For 20 tests, about 64%.
- **Pre-registration:** the group, outcome, and test are fixed in writing before looking.

**Causal edges**

- More tests → more chances for luck to clear the bar.
- Report filtered on p < 0.05 → the reader sees the hits and may miss the search.
- Target fixed in advance → the search can no longer choose the question.

**Boundary conditions**

- The formula assumes nothing is going on in every test and that the tests are independent.
- With overlapping groups or related outcomes, the exact figure changes. It stays between 5% and $k \times 5\%$ (capped at 100%).
- A subgroup found afterward is not proven false. It is a lead that needs a new test.
- Pre-registration does not make a result true. A planned test can still be a false alarm, and 20 planned tests are still 20 tests.
- Neither counting tests nor pre-registering removes confounding or selection bias.

**The question to carry:** *How many tests stand behind this one, and was it chosen before or after the results were seen?*

## Peeking and Forking Paths

## Peeking and Forking Paths

### Advance Organizer

You already know that a **p-value** is the share of shuffles at least as extreme as what was observed, in a world where nothing is going on. You also know from *Twenty Subgroups, One 'Discovery'* that running many tests raises the chance that at least one crosses 0.05 by luck.

This unit covers two quieter ways of taking many chances, often without reporting them:

- **Optional stopping:** checking the p-value as data arrive, and stopping when it looks good.
- **Forking paths:** choosing *how* to analyze the data after seeing it.

When you read a study or test report, this is the question to add to your checklist: **how many chances did this result have to appear?**

> [!question] Entry Prediction  
> An **A/B test** compares two versions of something, such as two web pages. Suppose 1,000 teams each test two pages that are **identical**, so nothing is going on. Each team gets the same number of new visitors daily, checks the p-value every day for 10 days, and stops the first time it drops below 0.05.
>
> About how many teams announce a winner: **50, 190, or 500**? Commit to a number.

> [!check]- Answer & Why  
> **About 190.** One planned check would give about 50 false winners (5% of 1,000). Ten checks give ten chances to catch a lucky streak.
>
> It is not 500, because each day's check reuses all the earlier data, so the ten chances overlap heavily.

### Intuition to Formalism (Concreteness Fading)

#### A broken study

A team writes: *"Green button beats blue, p = 0.04. We planned 14 days, but the result was clear on day 6, so we shipped it."*

The number 0.04 may be calculated correctly. The trouble is that day 6 was picked **because** it showed 0.04. Had day 6 shown 0.30, the test would have continued.

#### Shrink it to coin flips

You suspect a coin is lopsided. It is actually fair. You check after 6 flips, again after 9, and stop if a check gives p < 0.05.

Here you need no shuffling, because you can count every equally likely sequence of heads (H) and tails (T). The p-value is the share of sequences at least as lopsided as yours.

| Check | Results that give p < 0.05 | p at the edge of that rule | False alarm chance for this check alone |
| --- | --- | --- | --- |
| After 6 flips | 6 H or 6 T | 2/64 = 0.031 | 3.1% |
| After 9 flips | at least 8 of one side | 20/512 = 0.039 | 3.9% |

Each check by itself stays under 5%. Now use **both**.

#### Worked example: two chances

Count out of all 512 sequences of 9 flips.

1. **Stopped at flip 6.** 2 of the 64 six-flip sequences trigger a stop. Each has 8 possible continuations, so this is $2 \times 8 = 16$ out of 512. You count them because you already announced a result.
2. **New alarms at flip 9, heads side.** You need 8 heads without having had 6 out of 6. So you had 5 heads in the first 6 (6 sequences), then 3 heads in a row (1 sequence). That gives 6.
3. **Tails side.** By the same reasoning, 6 more.
4. **Total.** $16 + 6 + 6 = 28$ out of 512, or **5.5%**.

Two checks, each below 5%, together exceed 5%. The second check can **add** false alarms, but it cannot take back the ones you already announced.

#### Your turn: add a third check

> [!question] Faded Example  
> You also check after 12 flips, where at least 10 of one side gives p < 0.05. There are 4,096 sequences of 12 flips.
>
> - The 28 out of 512 alarms so far equal how many out of 4,096?
> - A new heads alarm needs exactly 7 heads after 9 flips, then 3 more heads. There are 36 nine-flip sequences with 7 heads, but 3 of them had already stopped at flip 6.
> - What is the total false alarm chance after three checks?

> [!check]- Answer & Why
>
> - $28 \times 8 = 224$ out of 4,096.
> - New heads alarms: $36 - 3 = 33$. Only one of the 8 endings (HHH) works, so they add 33. Tails add another 33.
> - Total: $224 + 66 = 290$ out of 4,096, or about **7.1%**.
>
> The 3 are removed so that no sequence is counted twice: you had already stopped on them. The rate climbed from 3.1% to 5.5% to 7.1% with a perfectly fair coin.

#### The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 320" role="img" aria-label="A running gap wanders, briefly crosses the significance line, then returns toward zero" style="max-width:100%;height:auto;font-family:sans-serif;font-size:14px">  
<title>Peeking at a test with no real difference (svg_diagram)</title>  
<line x1="60" y1="25" x2="60" y2="290" stroke="currentColor" />  
<line x1="60" y1="170" x2="620" y2="170" stroke="currentColor" stroke-opacity="0.4" />  
<polyline points="80,40 120,80 180,110 280,128 400,139 520,145 610,148" fill="none" stroke="`#d9822b`" stroke-width="2" stroke-dasharray="7 5" />  
<polyline points="80,300 120,260 180,230 280,212 400,201 520,195 610,192" fill="none" stroke="`#d9822b`" stroke-width="2" stroke-dasharray="7 5" />  
<polyline points="60,170 80,150 110,185 140,160 170,135 200,140 225,125 250,108 275,135 290,150 330,175 370,165 420,185 470,158 520,172 560,166 610,174" fill="none" stroke="`#3b82c4`" stroke-width="2.5" />  
<circle cx="250" cy="108" r="7" fill="none" stroke="`#d64545`" stroke-width="3" />  
<circle cx="610" cy="174" r="5" fill="`#3b82c4`" />  
<text x="266" y="96" fill="currentColor">Peeker stops here: "winner!"</text>  
<text x="440" y="132" fill="currentColor">p = 0.05 line</text>  
<text x="610" y="235" text-anchor="end" fill="currentColor">Planned end: nothing there</text>  
<text x="68" y="22" fill="currentColor">Gap between A and B (as a share)</text>  
<text x="340" y="312" text-anchor="middle" fill="currentColor">More data collected →</text>  
</svg>

*Schematic, not real data.* The orange funnel is the edge of "p < 0.05". The blue line is one test in which nothing is going on.

#### The abstract rule

> **A p-value threshold of 0.05 limits false alarms to about 5% only if the stopping point and the analysis would have been the same whatever the data showed.**

- **Optional stopping** (peeking until significant): the data decide when you stop.
- **Forking paths:** the data decide which analysis you report.

### First-Principles Mechanism & Misconceptions

#### Why peeking works so "well"

Early in a test, the gap between groups swings widely, like the small samples you met earlier. The luck margin shrinks as data grow (roughly $1/\sqrt{n}$ for a percentage), so the p = 0.05 line tightens too. The gap keeps wandering, and every new look is another chance to catch it outside the line.

Standard calculations for equally spaced looks, when nothing is going on:

| Looks taken (stop at first p < 0.05) | False winners per 1,000 tests |
| --- | --- |
| 1 | 50 |
| 2 | 83 |
| 5 | 142 |
| 10 | 193 |
| 20 | 248 |

With unlimited looks and unlimited data, a p below 0.05 is bound to turn up eventually.

#### Misconception: "Checking and stopping when it turns significant is harmless"

- **Predict:** "Looking does not change the data, so it cannot change the result."
- **Refute:** With 10 looks, false winners rise from 50 to about 193 per 1,000.
- **Repair:** Looking changes no data. Letting the look **decide when to stop** changes which moment gets reported.

#### Forking paths

Say a team studies whether an evening app harms sleep. After seeing the data, they can pick the outcome, the age group, how to treat extreme values, and more.

```mermaid
flowchart LR
    D["One dataset"] --> O1["Measure: hours slept"]
    D --> O2["Measure: sleep rating"]
    O1 --> A["All ages: p = 0.31"]
    O1 --> B["Under 30: p = 0.18"]
    O2 --> C["All ages: p = 0.44"]
    O2 --> E["Under 30: p = 0.03"]
    E --> H["Headline: app harms young people's sleep"]
```

*The p-values are made up to show the pattern.*

This is the problem of twenty subgroups again, with one twist: the other paths may never appear in the report. They may never even be **run**. If a researcher glances at a chart, sees that young people look different, and runs only that one test, the data still chose the test.

> [!question] Count the forks  
> A study offers 2 outcomes, 3 age choices, and 2 rules for extreme values. How many paths are there? If they were independent tests with nothing going on, what is the chance of at least one p < 0.05? Use $0.95^{12} \approx 0.54$.

> [!check]- Answer & Why  
> $2 \times 3 \times 2 = 12$ paths, and $1 - 0.54 = 0.46$, about **46%**.
>
> Real paths share data, so they are not independent and the true figure is usually lower. It is still above 5%, because each extra path that can disagree with the others adds a chance.

A well-known 2011 paper by Simmons, Nelson and Simonsohn showed by computer simulation that combining a few such choices can push false alarms to about 60%.

#### Forks can flip the direction, not only the p-value

A checkout page test reports purchases:

| Device | Old page | New page |
| --- | --- | --- |
| Phone | 20/200 = 10% | 120/800 = 15% |
| Computer | 240/800 = 30% | 70/200 = 35% |
| **Pooled** | **260/1,000 = 26%** | **190/1,000 = 19%** |

The new page is 5 points better on each device but 7 points worse pooled. This is Simpson's paradox. An analyst free to choose afterward could report either "helps" or "hurts".

```mermaid
flowchart TD
    V["Device"] --> P["Page seen"]
    V --> B["Purchase"]
    P --> B
```

Device affects both which page was seen (the new page went mostly to phones) and purchasing. It is a confounder, so compare **within** device. The diagram should settle this, ideally written down before the results are seen. Which answer is more exciting should play no part.

#### Three more traps

| Tempting belief | Why it fails | Repair |
| --- | --- | --- |
| "p < 0.05, so the claim is true." | Take 1,000 ideas, 100 of them real, and suppose all 100 get flagged. At a 5% false alarm rate, 45 of the other 900 are flagged too, so 45/145 ≈ 31% of "discoveries" are false. At a 19% rate from peeking, that is 171/271 ≈ 63%. | Ask how plausible the idea was and how many chances it had. |
| "A bigger sample removes the problem." | Multiply every count in the device table by 100 and the pooled reversal stays. More data also allows more peeks. | Size shrinks noise. Design and comparison choices deal with bias. |
| "The groups are linked, so one causes the other." | Even a pre-planned, significant link can come from a common cause or reverse causation. | Check the causal diagram separately. |

#### Boundary conditions

- **Looking is allowed.** Watching a test for broken pages is fine if significance does not decide when you stop.
- **Planned looks can be valid.** A rule fixed in advance can use a stricter line at each look. One standard rule for 5 equally spaced looks requires p below about 0.016 each time, which keeps the overall false alarm rate near 5%.
- **Stopping for harm can be right.** Protecting people matters more than a tidy p-value, but the usual reading of that p-value no longer applies unless the stopping rule was planned.
- **Exploring is useful.** Label what you find as a lead, then test it once on **new** data.
- **No study type is immune.** This applies to A/B tests, to *natural experiments* (where an outside event happens to create comparison groups), and to *regressions* (software calculations that compare cases while holding chosen variables fixed). The last two can involve many choices about groups, time windows, or variables.
- **A flexible analysis does not prove the claim false.** It means the reported p-value overstates the evidence.

### Contrasting Cases

|  | Case A | Case B | Non-example |
| --- | --- | --- | --- |
| **Report** | "p was 0.07 with 40 people, so we added 20. Now p = 0.04." | "Coffee is linked to poor sleep among night workers under 30 (p = 0.03)." No plan was filed. | "We fixed 14 days and one outcome. We checked daily for crashes and tested once, on day 14." |
| **What the data decided** | When to stop | Possibly which group to report | Neither |
| **Diagnosis** | Optional stopping | Suspected forking paths | Planned analysis |
| **What to ask for** | A sample size fixed in advance, on fresh data | The plan, all groups tried, and a repeat on new data | Still check confounding and selection |

Case A feels responsible, since more data is usually good. The flaw is that more data was added **only because** the result fell short.

In Case B you cannot prove forking from the headline. A very narrow group with no stated plan is a warning sign.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Each daily p-value is calculated correctly. In your own words, why does stopping at the first one below 0.05 still produce too many false alarms?

> [!check]- Answer & Why  
> You get many chances for luck to cross the line, and you keep the first crossing. A later return above 0.05 is never seen. So the 5% that applies to **one planned check** does not apply to **any of many checks**.

> [!question] 2. Discrimination  
> Label each as optional stopping, forking paths, or neither.
>
> - (a) A test ends on its planned date with p = 0.20, and that is reported.
> - (b) After seeing a chart, an analyst drops weekends and runs one test.
> - (c) A team meant to run for a month but stops on the first Tuesday that shows p < 0.05.

> [!check]- Answer & Why
>
> - (a) **Neither.** The result did not change the stopping point or the analysis.
> - (b) **Forking paths.** Only one test was run, but the data suggested which one. (Excluding weekends would be fine if planned for a stated reason.)
> - (c) **Optional stopping.** The result decided when the test ended.

> [!question] 3. Novel transfer  
> Headline: *"Tutoring app raises math scores."* Students chose whether to use it. The school planned one term, saw no clear result, and extended twice until p = 0.048. Reading scores were also measured but are not in the headline. Does the causal claim hold?

> [!check]- Answer & Why  
> **It is not established.** There are three separate problems.
>
> - **Self-selection and confounding:** motivated students may both choose the app and improve more.
> - **Optional stopping:** the term was extended until the result crossed 0.05.
> - **Forking paths:** math appears to have been featured while reading was left out.
>
> The app may still work. Better evidence needs a fixed end date and outcome, plus a comparison in which the groups would plausibly have matched anyway. Fixing only the p-value problems would leave the confounding in place.

> [!question] 4. Spiral link: Twenty Subgroups  
> Report X says, "We tested 20 subgroups and one gave p = 0.03." Report Y shows only that one subgroup, chosen after looking through charts of all 20. With nothing going on and independent subgroups, what is the chance that at least one of 20 tests gives p < 0.05? Use $0.95^{20} \approx 0.36$. Which report is more dangerous?

> [!check]- Answer & Why  
> $1 - 0.36 = 0.64$, about **64%**.
>
> **Report Y** is more dangerous. The search had many chances in both, but X tells you so. Y looks like a single planned test, so you cannot discount it properly. Looking through charts is an informal form of testing many things.

### Retention Anchors

**Primitives**

- **Optional stopping:** the data decide when to stop.
- **Forking paths:** the data decide which analysis to report.
- **The reader's question:** would the stopping point and analysis have been the same if the data had looked different?

**Causal edges**

- More looks → more chances to cross 0.05 by luck → more false alarms.
- More analysis choices made after seeing data → more chances for a "finding".
- Plan fixed in advance → those extra chances are limited.

**Refuted misconceptions**

- "Peeking and stopping is harmless." Ten looks give about 19% false alarms, not 5%.
- "p < 0.05 means it is true." Plausibility and the number of chances matter.
- "More data fixes it." It does not remove confounding, and it can offer more chances to peek.
- "One reported test means one chance." The data may have chosen that test.

## How Big, and How Sure?

## How Big, and How Sure?

### Advance Organizer

**Where you are:** Chapter 6, *p-Values Without Superstition*. A p-value helps you ask whether luck alone could easily produce a gap. It does not tell you **how big** the gap is, or whether anyone should care.

**What you bring:**

- **Shuffle test:** shuffle the group labels many times; the share of shuffles with a gap at least as extreme as the real one is the p-value.
- **Square-root noise:** the typical wiggle of a coin-step walk grows like $\sqrt{n}$, so a percentage's rough luck margin is about $1/\sqrt{n}$.
- **Two ways to report a change:** subtract for the gap (percentage points), or divide for the multiple (relative change).

**The problem solved:** A headline says "significant improvement!" You will learn to reply, "Improvement of what size, within what range, and is that enough to act on?"

> [!question] Entry Prediction  
> A school can adopt one of two programs. They cost the same, and you may assume both comparisons are fair. The school wants at least **5 extra passes per 100 students**.
>
| Program | Students per group | Pass rate without → with | p-value |
| --- | --- | --- | --- |
| A | 250,000 | 60.0% → 60.5% | below 0.001 |
| B | 100 | 50% → 66% | about 0.02 |
>
> Which gives the stronger reason to believe it helps *at all*? Which might help *enough*?

> [!check]- Answer & Why  
> **A** gives stronger evidence of *some* gain, because its p-value is far smaller. But that gain is about half a student per 100, well short of 5.
>
> **B** might help enough. Its best guess is 16 per 100, but with only 100 students per group, the true figure could be much smaller or larger.
>
> If you picked A because of its p-value, you used a "could this be luck?" number to answer a "how big?" question.

### Concrete-to-Abstract Model

#### Step 1: Size (count the extra people)

Picture 200 students using Program A. Compared with no program, about **1** extra student passes. Picture 200 using Program B: about **32** extra pass.

This is the **effect size**: how big the difference is, in units a decision-maker cares about, such as percentage points, days, kilograms, or cases per 1,000.

|  | Gap in points | Relative change | Students per extra pass |
| --- | --- | --- | --- |
| A | 0.5 | under 1% more passes | 200 |
| B | 16 | 32% more passes | about 6 |

Lead with the gap in real units. A multiple alone can mislead: "doubles" might mean 1 in 100,000 became 2 in 100,000.

The name "effect size" does not prove there is an effect. If the comparison is confounded, it is only the size of a gap.

#### Step 2: Range (how far could luck have moved it?)

One percentage has a luck margin of about $1/\sqrt{n}$. A gap involves **two** noisy percentages, so it wiggles more.

Think of each group as its own coin-step walk of $n$ steps. Subtracting the second walk means taking its steps backwards, and a backwards coin step is still a fair coin step. So the gap wiggles like one walk of $2n$ steps. Since $\sqrt{2n}$ is about $1.4 \times \sqrt{n}$, a rough margin for the gap is:

$$
\text{gap margin} \approx \frac{1.4}{\sqrt{n}} \qquad (n = \text{people in each group})
$$

| People per group | 100 | 400 | 2,500 | 10,000 | 40,000 | 250,000 |
| --- | --- | --- | --- | --- | --- | --- |
| Margin (points) | 14 | 7 | 2.8 | 1.4 | 0.7 | 0.28 |

Now write **estimate ± margin**, meaning "from estimate minus margin up to estimate plus margin":

- **A:** 0.5 ± 0.28, so about **0.2 to 0.8** points
- **B:** 16 ± 14, so **2 to 30** points

This is the **compatible range**: the values of the true gap that fit reasonably well with the data. Reports often call it a "95% confidence interval."

- Values near the middle fit better than values near the ends. The ends are fuzzy, not walls.
- In fair studies, ranges built this way capture the true value about 95 times in 100. That describes the method, and is not a guarantee about any one range.
- A range that stays clear of zero usually goes with p below 0.05.

#### Step 3: Does it matter? (draw the line)

**Practical importance** asks whether the effect is big enough to change a decision. Choose the smallest gain worth acting on, ideally **before** seeing results. Call it the **worth-it line**. It comes from costs, harms and goals, not from the data.

Here the line is 5 points. Program C, for comparison, raised passes from 45% to 62% with 400 students per group: 17 ± 7.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 260" role="img" aria-label="Range A lies wholly below the 5-point line, range B crosses it, range C lies wholly above it" font-family="sans-serif" font-size="13">  
<title>Three ranges against zero and a 5-point worth-it line (svg_diagram)</title>  
<rect x="0" y="0" width="680" height="260" fill="`#ffffff`" />  
<text x="20" y="20" font-weight="bold" fill="`#111111`">Ranges vs. worth-it line (svg_diagram)</text>  
<line x1="180" y1="48" x2="180" y2="205" stroke="`#777777`" stroke-width="1.5" stroke-dasharray="4 4" />  
<line x1="255" y1="48" x2="255" y2="205" stroke="`#c2410c`" stroke-width="2.5" />  
<text x="184" y="42" text-anchor="end" fill="`#555555`">zero</text>  
<text x="250" y="42" fill="`#c2410c`">worth-it line: 5</text>  
<line x1="183" y1="75" x2="192" y2="75" stroke="`#1d4ed8`" stroke-width="8" />  
<text x="268" y="80" fill="`#111111`">A: 0.2 to 0.8, too small</text>  
<line x1="210" y1="125" x2="630" y2="125" stroke="`#1d4ed8`" stroke-width="6" />  
<circle cx="420" cy="125" r="7" fill="`#1d4ed8`" />  
<text x="420" y="113" text-anchor="middle" fill="`#111111`">B: 2 to 30, can't tell yet</text>  
<line x1="330" y1="175" x2="540" y2="175" stroke="`#1d4ed8`" stroke-width="6" />  
<circle cx="435" cy="175" r="7" fill="`#1d4ed8`" />  
<text x="435" y="163" text-anchor="middle" fill="`#111111`">C: 10 to 24, big enough</text>  
<line x1="150" y1="205" x2="660" y2="205" stroke="`#111111`" stroke-width="1" />  
<g fill="`#111111`" text-anchor="middle">  
<text x="180" y="222">0</text>  
<text x="255" y="222">5</text>  
<text x="330" y="222">10</text>  
<text x="480" y="222">20</text>  
<text x="630" y="222">30</text>  
<text x="405" y="245">gain in pass rate (percentage points)</text>  
</g>  
</svg>

**Look at both ends of the range, not just the middle.**

#### The invariant

```mermaid
flowchart TD
    F{"Is the comparison fair?"}
    F -- "No or doubtful" --> X["Range may surround<br/>the wrong number"]
    F -- "Plausibly yes" --> E["Effect size:<br/>gap in real units"]
    E --> R["Compatible range:<br/>gap ± margin"]
    R --> W{"Where are BOTH ends<br/>vs. worth-it line?"}
    W -- "Both above" --> Y["Big enough to matter"]
    W -- "Both below" --> N["Too small to matter"]
    W -- "One each side" --> U["Cannot tell yet"]
```

The report sentence is: "The gap is about ___ (compatible range ___ to ___). We need at least ___, so ___."

This version is for gains. For harms you want to reduce, measure the size of the **reduction**.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the checkout button

> **Headline:** "New button significantly boosts purchases!"  
> Old button: 12,000 purchases from 40,000 visitors. New button: 12,320 from 40,000. p ≈ 0.01.

Before testing, the team said a new button needs at least **2 extra points** to repay its upkeep. Assume the two visitor groups are comparable.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Rates | 30.0% and 30.8% | Counts need denominators. |
| 2. Effect size | +0.8 points (8 more per 1,000) | This is the size in real units. |
| 3. Margin | $\sqrt{40{,}000} = 200$, so $1.4/200 = 0.007 = 0.7$ points | This is how far luck plausibly moves the gap. |
| 4. Range | 0.1 to 1.5 points | Gives both ends to judge. |
| 5. Compare | Both ends are below 2 | The decision depends on the line. |

**Verdict:** The data suggest a real gain, but one too small to repay the upkeep. "Significant" and "not worth it" are both true.

#### Your turn: the reading program

> [!question] Faded step  
> Of 400 students in a reading program, 208 reached the target. Of 400 students not in it, 160 did. The school's worth-it line is **4 points**. Students chose whether to join.
>
> Step 1 is done: 52% − 40% = **12 points**.
>
> Find the margin, the range and the size verdict. Then say whether you would credit the program.

> [!check]- Answer & Why  
> $\sqrt{400} = 20$, so the margin is $1.4/20 = 0.07$, or **7 points**. The range is **5 to 19 points**. Both ends are above 4, so a gap this size would matter.
>
> Do not credit the program yet. Students chose to join, so keen or well-supported readers may have joined more often. That is self-selection. The range measures luck, not who walked through the door.

#### Misconception 1: "Statistically significant means large or important"

Keep the same tiny gap, 60.0% against 60.5%, and collect more data:

| Per group | p-value | Compatible range (points) |
| --- | --- | --- |
| 10,000 | about 0.47 | −0.9 to 1.9 |
| 250,000 | below 0.001 | 0.2 to 0.8 |
| 1,000,000 | far below 0.001 | 0.36 to 0.64 |

The p-value collapses and the range tightens, but the estimate stays at **0.5**. More data sharpens the picture without enlarging the thing pictured.

Importance also depends on the decision. If a change were free and reached millions of people, a worth-it line of 0.1 point might be sensible, and A would pass it.

#### Misconception 2: "p < 0.05 means the claim is true"

A small p-value says that "luck alone" explains the gap poorly. It does not say **why** the gap exists. False positives also happen, especially after many comparisons, peeking, or choosing the analysis after seeing the data.

#### Misconception 3: "A huge sample removes bias"

A coaching company reports on 20,000 students:

| Prior preparation | Coached: passed / students | Not coached: passed / students | Gap (points) |
| --- | --- | --- | --- |
| Strong | 5,600 / 8,000 = 70% | 1,500 / 2,000 = 75% | −5 |
| Weak | 600 / 2,000 = 30% | 2,800 / 8,000 = 35% | −5 |
| **Pooled** | **6,200 / 10,000 = 62%** | **4,300 / 10,000 = 43%** | **+19** |

The pooled range is 19 ± 1.4, or **17.6 to 20.4**. It is narrow, far from zero, and badly misleading. This is Simpson's paradox: mostly strong students got coached.

```mermaid
flowchart LR
    P["Prior preparation"] --> C["Joins coaching"]
    P --> S["Passes"]
    C -->|"effect in question"| S
```

Within each slice, coaching goes with **fewer** passes. Using the smaller group of 2,000 to get a cautious margin of about 3 points, each slice gives roughly **−8 to −2**.

A tight range means **precise**, not **accurate**. Other unmeasured differences, such as motivation, could still distort even the sliced result.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A friend says, "The p-value is 0.0001, so the effect must be huge." Explain how a tiny gap can produce a tiny p-value.

> [!check]- Answer & Why  
> A p-value reflects how unusual the gap is **compared with luck's wiggle**. With huge groups, the wiggle is very small, so even a tiny gap can stand far outside it. The p-value can shrink because the gap is large, because the sample is large, or both. To learn the size, look at the gap and its range.

> [!question] 2. New setting: standing desks  
> "Standing desks **significantly** cut sick days (p < 0.001)." With 100,000 workers per group, yearly sick days averaged 5.9 with desks and 6.0 without. The reported range for the reduction is 0.06 to 0.14 days. The company will buy only if desks save at least 1 day. Workers chose whether to get a desk.
>
> Write your report sentence, give the verdict, and name one reason to doubt the cause.

> [!check]- Answer & Why  
> "Desk users took about 0.1 fewer sick days a year (compatible range 0.06 to 0.14). We need at least 1 day, so the gap is too small to justify buying."
>
> **Reason to doubt:** people who ask for standing desks may already be more health-conscious (healthy-user bias). Office type or job role could also affect both desk choice and sick days.
>
> Notice that the range came from the report. You do not use the percentage rule on an average number of days.

> [!question] 3. New setting: sleep course  
> In a study, 58 of 100 course users slept well, against 40 of 100 non-users. You need a gain of at least 10 points. Assume the comparison is fair. Give the range and verdict. Roughly how many people per group would halve the margin, and how would you collect them honestly?

> [!check]- Answer & Why  
> The gap is 18 points and the margin is $1.4/\sqrt{100}$, or 14 points. The range is **4 to 32**. It crosses the line at 10, so you **cannot tell yet** whether the gain is large enough.
>
> Halving the margin takes **four times** the data: 400 per group gives about 7 points. This is the square-root rule.
>
> Run a new study with its size and worth-it line fixed in advance. Adding people until the answer looks good is optional stopping.

### Retention Anchors

**Core primitives**

- **Effect size:** how big the gap is, in real units.
- **Compatible range:** estimate ± luck margin.
- **Practical importance:** where both ends fall against the worth-it line.

**Causal edges**

- More people → smaller luck wiggle → narrower range.
- More people does **not** → larger effect.
- More people does **not** → less confounding or selection bias.
- Costs, harms and goals → where the worth-it line goes.

**Boundary conditions**

| Situation | What to remember |
| --- | --- |
| Using $1.4/\sqrt{n}$ | It is a rough rule for two equal-sized groups of separate individuals, with percentages away from 0% and 100%. |
| Rare outcomes | The rule can be far too wide. Use the reported range, and state the gap per 1,000 or 100,000. |
| Regression headline (a computer method that holds chosen variables fixed) | Its range does not cover confounders that were left out or badly measured. |
| Any study design | The range describes luck. Bias needs a separate check. |
| Many tests, peeking, or chosen analyses | The reported range can make the finding look more secure than it is. |

**Carry this sentence:** *How big, how far could luck move it, and would either end change what I do?*

## 'No Significant Difference' Is Not 'No Difference'

## 'No Significant Difference' Is Not 'No Difference'

### Advance Organizer

You read this:

> **"New review method makes no significant difference to exam pass rates (p = 0.57)."**

The study behind it had 25 students per group. With the usual method, 12 passed (48%). With the new method, 15 passed (60%).

Many readers conclude that the method does nothing. This unit shows why the study cannot tell you that.

**Where this fits.** You already have two tools:

- **p-value:** the share of shuffles, in a "nothing is going on" world, that give a gap at least as extreme as yours. It is not the chance that a claim is true.
- **Compatible range:** the estimate plus or minus the luck margin. These are the true effect sizes that fit reasonably well with the data.

Now you will ask a new question: **if a real effect existed, would this study have been likely to catch it?**

Throughout, assume the two groups would have matched without the change. The stand-in test passes, so **luck** is the only problem left to study.

### Entry Prediction

> [!question] Entry Prediction  
> Suppose the new method **really does** raise the pass rate from 50% to 60%. That is a modest, useful gain.
>
> 1,000 schools each run their own study with 25 students per group. About how many get p < 0.05 in favor of the new method?
>
> **A)** 950 **B)** 500 **C)** 250 **D)** 75
>
> Commit to one before opening the answer.

> [!check]- Answer & Why  
> **D, about 75 of 1,000.** The effect is real in all 1,000 schools, yet more than 900 studies do not find a significant gain.
>
> With only 25 per group, luck moves the gap around by far more than 10 points. A true 10-point gain is too small to stand out from that noise.

### Intuition to Formalism

#### Concrete: the bar a gap must clear

To count as significant, a gap must be too big for luck to produce easily. Call that minimum size **the bar**.

From coin steps you know that the luck margin for one percentage is about $1/\sqrt{n}$. A gap between *two* noisy percentages wobbles more, about 1.4 times as much. So a rough bar is:

$$
\text{bar} \approx \frac{1.4}{\sqrt{n}} \quad (n = \text{people in each group})
$$

This works for rates in the middle range, roughly 20% to 80%.

For 25 per group, $\sqrt{25} = 5$, and $1.4 / 5 = 0.28$. The bar is about **28 points**, but the true gain is only **10**. Since students come in whole numbers (each is 4 points), a study actually needs an 8-student gap, or 32 points.

So a study succeeds only if luck adds a large bonus on top of the real effect.

#### Representational: 1,000 studies piled up

Each block below shows how many of the 1,000 studies landed on each observed gap. Both piles come from the **same** true 10-point gain. Orange studies cleared the bar.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 400" role="img" aria-label="With 25 per group the observed gaps spread widely and only a thin right tail clears the bar; with 400 per group they cluster near 10 and most clear it" style="max-width:100%;font-family:sans-serif;font-size:12px" fill="currentColor">  
<text x="320" y="16" text-anchor="middle" font-weight="bold">Same true effect, two study sizes (svg_diagram)</text>  
<g fill="currentColor" fill-opacity="0.25">  
<rect x="67" y="179.1" width="24" height="0.9" /><rect x="93" y="178" width="24" height="2" /><rect x="119" y="176.2" width="24" height="3.8" /><rect x="145" y="173.4" width="24" height="6.6" /><rect x="171" y="169.3" width="24" height="10.7" /><rect x="197" y="164.1" width="24" height="15.9" /><rect x="223" y="158" width="24" height="22" /><rect x="249" y="152" width="24" height="28" /><rect x="275" y="147" width="24" height="33" /><rect x="301" y="144.1" width="24" height="35.9" /><rect x="327" y="144" width="24" height="36" /><rect x="353" y="146.6" width="24" height="33.4" /><rect x="379" y="151.5" width="24" height="28.5" /><rect x="405" y="157.6" width="24" height="22.4" /><rect x="431" y="163.8" width="24" height="16.2" />  
<rect x="256" y="342.3" width="24" height="7.7" /><rect x="282" y="292.2" width="24" height="57.8" />  
</g>  
<g fill="`#e07b24`">  
<rect x="457" y="169.2" width="24" height="10.8" /><rect x="483" y="173.5" width="24" height="6.5" /><rect x="509" y="176.4" width="24" height="3.6" /><rect x="535" y="178.2" width="24" height="1.8" /><rect x="561" y="179.2" width="24" height="0.8" />  
<rect x="308" y="215.6" width="24" height="134.4" /><rect x="334" y="253" width="24" height="97" /><rect x="360" y="328.6" width="24" height="21.4" /><rect x="386" y="348.6" width="24" height="1.4" />  
</g>  
<g stroke="currentColor">  
<line x1="30" y1="180" x2="625" y2="180" /><line x1="30" y1="350" x2="625" y2="350" />  
<line x1="326" y1="65" x2="326" y2="180" stroke-dasharray="5 4" /><line x1="326" y1="235" x2="326" y2="350" stroke-dasharray="5 4" />  
</g>  
<g stroke="`#e07b24`" stroke-width="3">  
<line x1="456" y1="65" x2="456" y2="180" /><line x1="307" y1="235" x2="307" y2="350" />  
</g>  
<text x="30" y="57" font-weight="bold">25 per group</text>  
<text x="625" y="85" text-anchor="end" fill="`#e07b24`">About 75 clear it</text>  
<text x="30" y="227" font-weight="bold">400 per group</text>  
<text x="625" y="255" text-anchor="end" fill="`#e07b24`">About 790 clear it</text>  
<g text-anchor="middle">  
<text x="131" y="195">-20</text><text x="261" y="195">0</text><text x="326" y="195">10</text><text x="456" y="195">30</text><text x="586" y="195">50</text>  
<text x="131" y="365">-20</text><text x="261" y="365">0</text><text x="326" y="365">10</text><text x="456" y="365">30</text><text x="586" y="365">50</text>  
<text x="320" y="388">Observed gap (points). Dashed: truth. Orange line: bar.</text>  
</g>  
</svg>

Notice two things. The small-study pile is **wide**, and only its far right tail is orange. Those orange studies all reported gaps far above the truth.

#### Three names for what you just saw

- **Power** is the chance that a study catches a real effect of a given size, meaning it reaches significance. It is a long-run frequency: 75 of 1,000 is a power of 7.5%.
- An **underpowered study** has a low chance of catching an effect big enough to matter. A common planning target is at least 80%. That figure is a convention, not a law of nature.
- The **winner's curse** is the tendency of small studies that *do* reach significance to overstate the effect.

| Per group | Rough bar | Catches per 1,000 (power) | Average gap among the catches | Truth |
| --- | --- | --- | --- | --- |
| 25 | 28 points | about 75 | about 36 points | 10 |
| 100 | 14 points | about 260 | about 19 points | 10 |
| 200 | 10 points | about 520 | about 14 points | 10 |
| 400 | 7 points | about 790 | about 11 points | 10 |
| 1,600 | 3.5 points | nearly all | about 10 points | 10 |

Look at the 200 row. When the bar equals the true effect, luck pushes about half the studies above it and half below. Power is then only about 50%.

#### Abstract: the invariant rule

> **A non-significant result says the study could not separate the effect from zero. To learn what it rules out, read the whole compatible range.**

| What the compatible range contains | Verdict |
| --- | --- |
| Zero **and** effects big enough to matter | **Inconclusive.** The study cannot tell. |
| Zero and **only** effects too small to matter | Good evidence that any effect is **small**. |
| Only positive values, or only negative values | Significant. Then ask how big, and whether it may be inflated. |

#### Worked Example

*A clinic tries text reminders, with 100 patients per group. Without reminders 50 keep their appointment, and with them 58 do (p ≈ 0.3). Headline: "Reminders don't work." Before the study, the clinic decided that a 10-point gain would be worth the cost.*

1. **Find the gap:** $58\% - 50\% = +8$ points. *Why:* this is the study's best single estimate, and it is not zero.
2. **Find the luck margin:** $1.4/\sqrt{100} = 1.4/10 = 14$ points. *Why:* this is how far luck could easily have pushed the estimate.
3. **Build the range:** $8 - 14 = -6$ and $8 + 14 = +22$. *Why:* we need every effect that still fits, not just a yes or no.
4. **Check zero:** it is inside. *Why:* this is what "not significant" reports.
5. **Check the effect that matters:** +10 is inside too, and so is +20. *Why:* this decides whether "doesn't work" is justified.
6. **Check the study's chances:** if the true gain were 10 points, only about 260 of 1,000 such studies would catch it. *Why:* a miss was the expected outcome.

**Verdict:** inconclusive. The headline claims far more than the data show.

#### Faded Example

> [!question] Your turn  
> A shop compares two checkout pages, with 400 visitors each. On the old page 30% buy, and on the new page 33% buy (p ≈ 0.4). The smallest gain that matters to the shop is 5 points.
>
> 1. Gap = ____
> 2. Luck margin = $1.4/\sqrt{400}$ = ____
> 3. Range = ____ to ____
> 4. Does it contain zero? Does it contain 5? ____
> 5. Verdict: ____

> [!check]- Answer & Why
>
> 1. **+3 points.**
> 2. $1.4/20 = 0.07$, so **7 points**.
> 3. **−4 to +10 points.**
> 4. **Both.**
> 5. **Inconclusive.** The page could be slightly worse, useless, or better by twice what the shop needs.
>
> 800 visitors sounds like a lot. Whether it is enough depends on the size of effect you need to detect.

### First-Principles Mechanism & Misconceptions

#### Why small studies miss, and why their hits are too big

Every observed gap has two causes: the true effect and the luck of this particular sample.

```mermaid
flowchart LR
    T["True effect"] --> G["Observed gap"]
    L["Luck of this sample"] --> G
    G --> F{"Clears the bar?"}
    F -->|"Yes"| Y["Reported as a finding, with its size"]
    F -->|"No"| N["Reported as 'no difference', or not reported"]
```

**Why misses happen.** In a small study the bar sits above the true effect. An ordinary amount of luck leaves the gap below it.

**Why hits are inflated.** To clear a high bar, a study needs luck pushing in its favor. Keeping only the winners is a **selection filter** on luck. You have met this as *selecting on extremes*.

**What follows.** Repeat a lucky study and the luck will usually not return. Expect the second result to be smaller. This is **regression to the mean**.

The curse fades as power rises. When nearly every study clears the bar, the filter removes almost nothing.

A tiny study can even win in the **wrong direction**. At 25 per group, about 2 of our 1,000 studies would find the new method significantly *worse*.

#### Misconception: "Not significant proves there is no effect"

> [!question] Predict  
> Return to the opening study: 48% against 60%, p = 0.57. Does this show that the new method has no effect?

> [!check]- Answer & Why  
> **No.**
>
> **Refute:** the range is $12 \pm 28$, or **−16 to +40** points. It contains zero, but it also contains +10 and +30. A method that does nothing and a method that transforms results both fit these data.
>
> **Repair:** say "This study was too small to tell." Do not say "There is no difference."
>
> The p of 0.57 is also **not** a 57% chance that the method does nothing. It only says that gaps this large are common when luck acts alone.

#### Low power also weakens the "yes" results

Imagine testing 1,000 ideas, of which 100 really work. At a 0.05 threshold, about 45 of the 900 dud ideas pass by luck.

| Power | Real hits | False hits | False share of findings |
| --- | --- | --- | --- |
| 80% | 80 | 45 | 45 of 125 = 36% |
| 20% | 20 | 45 | 45 of 65 = about 69% |

So p < 0.05 never makes a claim true by itself. It is weaker still when the study had little chance of catching anything real.

#### Boundary conditions

- **Rare outcomes need huge groups.** Say a rate truly rises from 1 to 1.5 per 1,000. With 10,000 people per group, you expect only about 10 against 15 cases. Fewer than 1 in 5 such studies would detect the rise.
- **Slicing lowers power.** "No significant effect among women" may only mean that the slice was small. The same caution applies to adjusted comparisons, including "regression" headlines (adjustment for several things at once by formula).
- **A big sample does not remove bias.** It shrinks luck only. A huge study with healthy-user bias can report a wrong gap with a very small p-value.
- **Power does not establish cause.** A well-powered association can still come from a common cause or reverse causation.
- **Plan power before looking.** Choose the sample size from the smallest effect that would matter. Do not compute power from whatever gap happened to appear.
- **Peeking is not a shortcut.** Adding people until p drops below 0.05 raises the false-alarm rate.

### Contrasting Cases

In all three, suppose the smallest gain that matters is **5 points**.

|  | Study A | Study B (not a case of low power) | Study C |
| --- | --- | --- | --- |
| Per group | 25 | 10,000 | 25 |
| Result | 48% vs 60% | 50.0% vs 50.2% | 36% vs 72% |
| Gap | +12 | +0.2 | +36 |
| Range | −16 to +40 | −1.2 to +1.6 | +8 to +64 |
| Significant? | No | No | Yes |
| Reading | **Cannot tell** | **Any gain is too small to matter** | **Signal, size probably inflated** |

A and B would get the **same headline**, yet they mean very different things. B rules out every gain worth having. A rules out almost nothing you care about.

C deserves attention, but do not budget for a 36-point gain. Ask for a larger repeat study and expect a smaller number.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a small study that reaches significance tends to overstate the effect.

> [!check]- Answer & Why  
> A small study has a high bar, often higher than the true effect. To clear it, luck must add to the real effect. Looking only at studies that cleared the bar therefore selects the ones with favorable luck.

> [!question] 2. Discrimination  
> Both results are "not significant." Study P has 49 people per group and a gap of 5 points. Study Q has 19,600 per group and a gap of 0.1 points. Which one supports "any effect is tiny"?

> [!check]- Answer & Why  
> **Only Q.**
>
> P: margin $1.4/7 = 20$ points, so the range is −15 to +25. Large effects in either direction still fit.
>
> Q: margin $1.4/140 = 1$ point, so the range is −0.9 to +1.1.
>
> The verdict "not significant" is the same. The range carries the information.

> [!question] 3. Novel transfer  
> A safety report says: "No significant increase in serious side effects." There were 2 cases among 500 people without the drug and 4 among 500 with it (p ≈ 0.7). Is the drug shown to be safe on this count?

> [!check]- Answer & Why  
> **No.** The observed rate doubled, from 4 to 8 per 1,000. A difference of 2 cases can easily arise from luck, so the doubling is not established either.
>
> With so few events, the study had little chance of telling "no increase" apart from a serious one. A sound reading is "not enough information." A thousand participants is not large when the outcome is rare.
>
> The rough $1.4/\sqrt{n}$ rule is not used here, because these rates are far from the middle range.

> [!question] 4. Spiral link: coin steps and p-values  
> A study has 100 per group. (a) How many per group are needed to halve the bar? (b) If it reports p = 0.30, is there a 70% chance that the effect is real?

> [!check]- Answer & Why  
> **(a) 400 per group.** Noise shrinks like $1/\sqrt{n}$, so halving it takes **4 times** as many people, not twice. The bar falls from 14 points to 7.
>
> **(b) No.** The p-value is calculated inside the "nothing is going on" world. It gives the share of shuffles at least as extreme. It does not give the chance that the effect is real or unreal.

### Retention Anchors

**Primitives**

- **Power:** the chance of catching a real effect of a stated size.
- **Underpowered:** likely to miss an effect that matters.
- **Winner's curse:** significant results from small studies run too big.
- **Rough bar:** $1.4/\sqrt{n}$, with $n$ per group, for rates in the middle range.

**Causal edges**

- More people → less luck noise → lower bar → more power.
- True effect + luck → observed gap → significance filter → reported finding.
- High bar + keeping only winners → inflated sizes.

**Refuted**

- ✗ "Not significant means no effect." → Read the compatible range.
- ✗ "Significant means the reported size is right." → Small-study winners run high.
- ✗ "p < 0.05 means the claim is true." → Low power raises the false share.
- ✗ "A larger sample fixes everything." → It reduces luck, not bias.

**The question to carry:** *If an effect that matters were really there, would this study probably have seen it?*

## Chapter 6 Synthesis: p-Values Without Superstition

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    DES["How people got their labels,<br/>and who is missing"] --> BIAS["Bias: confounding,<br/>reverse arrow, selection"]
    TRUE["True effect, if any"] --> GAP["Observed gap"]
    BIAS --> GAP
    N["Sample size"] --> NOISE["Luck noise"]
    NOISE --> GAP
    GAP --> P["p-value: share of shuffles<br/>at least as extreme"]
    NOISE --> P
    NOISE --> RANGE["Compatible range"]
    GAP --> RANGE
    RANGE --> DECIDE["Compare both ends<br/>with the worth-it line"]
    N --> POWER["Power to catch an effect<br/>of a stated size"]
    P --> FILTER["Significance filter:<br/>p under 0.05"]
    CHANCES["Extra chances: subgroups,<br/>peeking, forking paths"] --> FILTER
    FILTER --> REPORT["Reported finding"]
    PLAUS["Plausibility of the idea"] --> TRUST["How much to believe<br/>the finding"]
    POWER --> TRUST
    CHANCES --> TRUST
    BIAS --> TRUST
    REPORT --> TRUST
    POWER -->|"low power plus filter"| CURSE["Winner's curse:<br/>reported size runs high"]
    FILTER --> CURSE
    CURSE --> REPORT
```

Read the map as three separate questions: could luck do this (p), how big could it be (range), and is the comparison fair (design). A good answer to one does not answer the others.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first to ask | Use the second to ask | Failure if you swap them |
| --- | --- | --- | --- |
| **p-value** vs **chance there is no effect** | If nothing were going on, how often would a gap this extreme appear? | Given this result, how likely is it that nothing is going on? (p cannot tell you) | Reading p = 0.03 as "97% likely to be real" |
| **5% threshold** vs **false share of findings** | Among tests of nothing, how many clear the bar? | Among results that cleared the bar, how many are tests of nothing? | Claiming only 5% of significant findings are false |
| **p-value** vs **effect size and range** | Is this gap hard for random labels to produce? | How big is it, and does that matter? | Treating a tiny, useless gap as important |
| **Luck noise** vs **bias** | Would a new random draw move the result? | Would the result stay wrong even with far more people? | Trusting a huge but unfair comparison |
| **Not significant** vs **no meaningful effect** | Did the gap fail to clear the bar? | Does the whole compatible range sit below what matters? | Dropping something that may work |
| **Many subgroups** vs **peeking** vs **forking paths** | Were many groups or outcomes tested? | Did the data decide when to stop, or which analysis to report? | Counting one reported test as one chance |
| **Pre-registration** vs **random assignment** | Was the question fixed before looking? | Were the groups made comparable by chance? | Believing a written plan removes confounding |

### Interleaved Practice Set

> [!question] Problem 1: The tutoring verdict  
> A school assigns 200 students by coin flip: 100 get tutoring and 100 do not. Pass rates are 60% with tutoring and 50% without, with p ≈ 0.16. The principal says, "Tutoring doesn't work." The school would pay for it if it raised pass rates by at least 5 points.
>
> What does the study show, and about how many students per group would shrink the luck margin to 5 points?

> [!check]- Answer & Why  
> The study is inconclusive. The luck margin is about $1.4/\sqrt{100} = 0.14$, or 14 points, so the compatible range is roughly **−4 to +24 points**. That includes no effect, slight harm and a very large benefit.
>
> The coin flip makes this a fair comparison, but it cannot make a small study precise.
>
> For a 5-point margin: $n = (1.4/0.05)^2 = 28^2 = 784$ per group. This is still not generous. If the true effect were exactly 5 points, a study of that size would clear the bar only about half the time.

> [!question] Problem 2: The Tuesday breakthrough  
> A new sign-up button shows no clear gain overall. The team then tests 12 separate, non-overlapping user groups. One group, with 50 users per version, shows a 22-point gain with p = 0.03. The report mentions only that group.
>
> What does p = 0.03 mean here, and why should you doubt both the discovery and its size?

> [!check]- Answer & Why  
> **Meaning:** if the button made no difference in that group, about 3% of shuffles would give a gap at least this extreme.
>
> **The discovery:** that 3% describes one test, but there were 12 chances. If nothing were going on anywhere, the chance of at least one false alarm would be $1 - 0.95^{12} \approx 46\%$.
>
> **The size:** with 50 per group, the rough bar is $1.4/\sqrt{50}$, about 20 points. Only a very large gap could be called significant, so a small real gain could appear in the report only if luck inflated it. The range is also wide, about 2 to 42 points.
>
> The group is a lead. Test it again with the group and outcome fixed in advance.

> [!question] Problem 3: The very confident sleep app  
> A company compares 40,000 people who chose to use its app with 40,000 who did not. "Felt rested" is 52% among users and 50% among non-users, with a tiny p-value. You would pay for the app only if it helped by at least 5 points.
>
> Should you buy it?

> [!check]- Answer & Why  
> This study gives no good reason to buy it.
>
> - The margin is about $1.4/\sqrt{40{,}000} = 0.7$ points, so the range is roughly **1.3 to 2.7 points**. Both ends fall below your 5-point line.
> - The tiny p says random labels would rarely produce this gap. But the labels were not random, because people chose them.
> - Users may already care more about sleep. That could create some or all of the gap, and a larger sample would not remove it.
>
> The range does not settle what the app truly causes. It describes luck around an observed difference that may be biased.

> [!question] Problem 4: One thousand ideas  
> A lab tests 1,000 ideas, of which 100 are true. It uses p < 0.05 and has 80% power for the true ones. A colleague says, "So only 5% of our significant results are false."
>
> Find the expected false share. What happens if power drops to 40%?

> [!check]- Answer & Why
>
| Power | True finds | False alarms | False share of significant results |
| --- | --- | --- | --- |
| 80% | 80 | 900 × 0.05 = 45 | 45 / 125 = **36%** |
| 40% | 40 | 45 | 45 / 85 ≈ **53%** |
>
> The colleague used the wrong denominator. The 5% applies to the 900 false ideas, not to the list of significant results. Lower power loses true finds while the expected number of false alarms stays the same. The true finds that survive the filter will also tend to look bigger than they are.

### Novel Transfer Challenge

> [!question] The beekeepers' winter syrup  
> A beekeeping club tries a new winter syrup. Members choose which hives get it, and many pick their healthiest-looking ones. Spring survival is 32 of 40 hives with syrup and 24 of 40 without.
>
> Members also checked honey yield and mite counts, split hives into shaded and sunny, and looked at results at four inspections. The newsletter announces: "Syrup cuts mites in shaded hives, p = 0.01!"
>
> The club would use the syrup if it improved survival by at least 10 points.
>
> 1. What can you say about survival?
> 2. How much weight should the headline get?
> 3. What study would you run next?

> [!check]- Answer & Why  
> **1. Survival.** The rates are 80% and 60%, a 20-point gap. The rough margin is $1.4/\sqrt{40} \approx 22$ points, giving a range of about **−2 to +42 points**. It runs from no benefit to a huge one, and crosses your 10-point line.
>
> There is a bigger problem: healthier hives were more likely to get syrup. They might have survived more often anyway. Also, hives in the same yard share weather and disease, so they are not fully separate and the real luck margin may be wider.
>
> **2. The headline.** Treat it as a lead only. Three outcomes, three views (all, shaded, sunny) and four inspections allow up to 36 looks. These tests overlap, so $1 - 0.95^{36}$ is not the exact false-alarm chance. Still, p = 0.01 was picked from many opportunities, and the unfair assignment affects mite counts too.
>
> **3. Next study.**
>
> - Assign syrup by coin flip, separately within each yard.
> - Write down one main outcome (spring survival), one analysis and one end date before starting.
> - Plan the size around the 10-point line. A margin of 10 points needs about $(1.4/0.10)^2 = 196$ hives per group, and reliably catching a 10-point effect needs considerably more, roughly double.
> - Report the gap and its range, whatever p turns out to be.
>
> If the club cannot reach that many hives, it could join with other clubs. A smaller trial can still be reported honestly, but it should not be expected to settle the question.


# Randomized Trials and A/B Tests: Why They Work, Where They Break

## Let a Coin Choose: Cutting the Arrows

## Let a Coin Choose: Cutting the Arrows

### Advance Organizer

You can already spot a confounder and split data into slices to hold it fixed. Slicing has one hard limit: **you can only slice by something that was written down.** This unit gives you a tool that also handles the traits nobody recorded or even thought of.

Three refreshers:

- **Arrow sketches:** an arrow from A to B claims that wiggling A would shift B.
- **Like with like:** compare treated and untreated people inside the same slice, such as severe cases with severe cases.
- **Deal again:** repeat a chance process and the result changes from deal to deal.

Two plain-word definitions: the **treatment** is whatever you want the effect of (a program, a pill, a web page), and an **A/B test** is an experiment in which each app or website user is given version A or version B.

### Entry Prediction

> [!question] Commit before reading on  
> A clinic offered a back-pain program. Patients chose whether to join.
>
| Patients | Joined: recovered | Did not join: recovered |
| --- | --- | --- |
| Severe pain | 48 of 160 (30%) | 8 of 40 (20%) |
| Mild pain | 28 of 40 (70%) | 96 of 160 (60%) |
| **Everyone** | **76 of 200 (38%)** | **104 of 200 (52%)** |
>
> Now rewind. A coin flip decides who joins, for the same 400 patients. Of these, 200 have severe pain, and 120 sleep badly (nobody records sleep).
>
> 1. About how many severe patients land in the program?
> 2. About how many bad sleepers?
> 3. Will the program still look worse than no program?

> [!check]- Answer & Why
>
> 1. About 100 of the 200 severe patients.
> 2. About 60 of the 120 bad sleepers, even though nobody knows who they are.
> 3. No. It should look about 10 points better.
>
> The coin does not look at pain or sleep before it lands. Every patient has the same 1-in-2 chance of joining, so each kind of patient tends to split about evenly. "About" matters: one real round of flips will not split exactly.

### Intuition to Formalism

#### Step 1: Why the clinic study is broken

The table is **Simpson's paradox**. The program looks 10 points *better* inside each slice and 14 points *worse* for everyone pooled. The cause is unequal case mix: 160 of the 200 joiners were severe, against 40 of the 200 non-joiners.

That arithmetic assumes severity is the only thing that differs. Now suppose bad sleepers were also keener to join, and bad sleep slows recovery. Then even the sliced numbers are off, and you cannot repair them, because there is no sleep column to slice by.

#### Step 2: Take the choice away from the patients

Flip a coin for each patient: heads joins, tails does not. On average over many repeats, each group gets 100 severe and 100 mild patients. Using the same recovery rates:

| Group (average mix) | Severe recover | Mild recover | Total |
| --- | --- | --- | --- |
| Program | 30 of 100 | 70 of 100 | **100 of 200 = 50%** |
| No program | 20 of 100 | 60 of 100 | **80 of 200 = 40%** |

The simple pooled comparison now shows +10 points, which is the true effect.

In the picture below, each badge is a trait a patient carries. When **patients choose**, triangle (severe pain) and circle (poor sleep) badges pile up in the **program queue**. When a **coin decides**, both kinds spread across the program and no-program queues, roughly but not perfectly.

<!-- tapestry-visual:start id=ch07.it01.v1 -->
![Left: people choose their own queue and most badge wearers end up in the program queue. Right: a coin sends people into two queues and both kinds of badge appear in similar, not identical, numbers.](Attachments/ch07_it01_v1.jpg)
*Self-choice lets traits pile up on one side. A coin spreads them out, close to evenly but not exactly.*
<!-- tapestry-visual:end id=ch07.it01.v1 -->

#### Step 3: The same move as a sketch

**Before (patients choose):**

```mermaid
graph TD
  S[Severe pain] --> T[Joins program]
  S --> R[Recovers]
  H[Poor sleep, unrecorded] --> T
  H --> R
  T --> R
```

**After (coin decides):**

```mermaid
graph TD
  C[Coin flip] --> T[Joins program]
  S[Severe pain] --> R[Recovers]
  H[Poor sleep, unrecorded] --> R
  T --> R
```

Pain and sleep **still affect recovery**. What vanished is their say over who joins, so the fork through each of them is broken.

#### Step 4: The rule

- **Random assignment:** a chance device alone decides who gets which treatment.
- **Cutting arrows into treatment:** because chance decides, no trait of the person can. Erase every arrow into the treatment and draw one from the coin.
- **Hidden traits balance on average:** across many possible deals, each group gets the same mix of every earlier trait, measured or not. In any one deal, the differences are luck.

#### Worked example: a study-reminder app

An app reports that learners who turned reminders on finished the course far more often. Of 2,000 learners, half are keen and half casual, and the app records neither. Without reminders, 60% of keen and 20% of casual learners finish. Suppose reminders truly add 5 points to each.

| Move | Result | Why this move |
| --- | --- | --- |
| 1. Sketch it | Keenness → reminders; keenness → finishing | Keenness is a common cause, so a confounder. |
| 2. Read the self-chosen data | On: 800 keen + 200 casual give 520 + 50 = **57%**. Off: 200 keen + 800 casual give 120 + 160 = **28%** | The 29-point gap mixes the reminder effect with who chose it. |
| 3. Redraw with a coin | Erase keenness → reminders; add coin → reminders | The learner no longer decides. |
| 4. Predict the average mix | 500 keen + 500 casual in each group | The coin cannot see keenness. |
| 5. Recompute | On: 325 + 125 = **45%**. Off: 300 + 100 = **40%** | The mix now matches, leaving the 5-point effect. |
| 6. Name what remains | Luck | Each percentage, from about 1,000 people, has a margin of roughly $1/\sqrt{1000}$, about 3 points. |

Here self-choice **inflated** the effect. In the clinic it **flipped** it.

#### Faded example: your turn

> [!question] Complete the redraw  
> Teachers choose who attends a reading club. They send 80 of the 100 struggling readers and 20 of the 100 strong readers. Without the club, 30% of struggling and 80% of strong readers pass a test. The club truly adds 10 points to each. Also, 60 of the 200 pupils have few books at home, which nobody records.
>
> Pooled result today: club 50% pass, no club 70%.
>
> Now 100 pupils are drawn by lottery for the club.
>
> 1. Which arrows into "attends club" do you erase?
> 2. On average, how many struggling readers and few-books pupils are in each group?
> 3. What pass rates do you expect in each group?

> [!check]- Answer & Why
>
> 1. Erase reading level → club (through the teachers' choice) and any arrow from home books → club. Draw lottery → club. Keep the arrows into passing.
> 2. 50 struggling and 30 few-books pupils in each, because every pupil has the same chance of being drawn.
> 3. Club: $20 + 45 = 65\%$. No club: $15 + 40 = 55\%$. The +10 appears without slicing. The old −20 came from teachers sending weaker readers.

### First-Principles Mechanism & Misconceptions

A confounder needs **two** arrows: one into treatment and one into outcome. Slicing works by holding the confounder fixed, so you must know it and record it. That includes adjustment done by software, often reported as "regression". A coin removes the arrow into treatment for every earlier trait at once, so you need no list of suspects.

#### Misconception 1: "Randomized groups are identical"

> [!question] Predict  
> A trial has 8 patients, 4 of them severe. You flip a coin for each. What is the chance that all 4 severe patients join the program?

> [!check]- Answer & Why  
> $\frac12 \times \frac12 \times \frac12 \times \frac12 = \frac1{16}$. The flips are independent, so the chances multiply. A completely lopsided split is uncommon but entirely possible.

**Refute:** even the 400-patient trial can deal 110 severe patients to the program and 90 to no program. With the same recovery rates, that gives 48% against 42%, a 6-point gap where the truth is 10.

**Repair:** random assignment makes the *procedure* fair, not each deal equal. Larger trials make lopsided shares less likely:

| Severe patients being dealt | Rough luck margin on the share joining |
| --- | --- |
| 4 | 50% ± 50 points |
| 100 | 50% ± 10 points |
| 400 | 50% ± 5 points |
| 10,000 | 50% ± 1 point |

#### Misconception 2: "Random sampling and random assignment are the same"

> [!question] Predict  
> A survey picks 50,000 adults at random and finds that coffee drinkers sleep less. Does the random picking show that coffee cuts sleep?

> [!check]- Answer & Why  
> No. Chance decided who was *surveyed*, not who *drinks coffee*. Long work hours could still push people toward coffee and away from sleep.

**Refute and repair:** the two coins act at different doors.

|  | Random sampling | Random assignment |
| --- | --- | --- |
| Chance decides | Who gets into the study | Who gets which treatment |
| Makes alike, apart from luck | The sample and the list it was drawn from | The treatment groups |
| Helps you claim | "This describes that population" | "The treatment caused this difference" |
| Cuts arrows into treatment? | No | Yes |

A study can have either, both or neither. A coin-assigned trial of volunteers can support a causal claim about those volunteers, but the coin does not make them resemble everyone else.

#### Misconception 3: "A big enough study doesn't need a coin"

Run the self-chosen clinic study on 400,000 patients with the same habits of choosing. You still get about 38% against 52%, now with a tiny luck margin. That is **tight but wrong**: size shrinks noise and leaves bias untouched.

A small p-value does not rescue it. It says shuffling alone rarely produces such a gap. It cannot say *which* non-luck explanation is responsible: the program, severity or something else. Even in a coin-assigned trial, p < 0.05 does not make a claim true, since false positives happen.

#### Where the coin stops working

- **The flip must actually decide.** If a staff member can redo or override flips they dislike, their judgment is an arrow into treatment again.
- **Only the coin-decided thing is protected.** A test that deals page colors by chance supports claims about color. If the same data show that heavy clickers buy more, clicking was not dealt, so that link can still be confounded.
- **Luck remains.** You still need a compatible range, and small trials still swing widely.

### Contrasting Cases

| Case | Random sampling? | Random assignment? | What you can conclude |
| --- | --- | --- | --- |
| A shop's computer draws a random number to show each visitor the old or new checkout | No | **Yes** | A gap beyond luck is evidence the new checkout caused it, for these visitors. |
| A random sample of adults reports vitamin use and health | **Yes** | No | It describes the sampled population; healthy-user bias threatens "vitamins cause health". |
| 300 volunteers are dealt by coin to a new or usual exercise plan | No | **Yes** | It supports a causal claim for the volunteers. |
| **Non-example:** Monday patients get the program, Tuesday patients do not | No | **No** | The day could be linked to who shows up, such as workers or urgent cases. A schedule is not a chance device. |

"We didn't have any particular reason for who got what" is also not random assignment. Unnoticed habits can still steer the choice.

### Exit Check

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> A trial deals 600 people by coin. Nobody measured their genes. Why is this less of a worry than in a study where people chose their treatment?

> [!check]- Answer & Why  
> The coin does not consult genes, so genes have no arrow into group membership. Gene mixes match on average, and any difference in this deal is luck. Luck can be weighed with a p-value or compatible range. Under self-choice, genes might steer the choice itself, and more data would not remove that.

> [!question] 2. Discrimination  
> Which of these use random assignment?
>
> - A) Randomly dialled adults are asked about night shifts and sleep.
> - B) A computer deals 90 volunteers to a meditation app or a waiting list.
> - C) A manager gives a new sales script to the staff she expects to use it well.

> [!check]- Answer & Why  
> Only B. A uses random *sampling*, so who works nights was not dealt. In C the manager's expectation is an arrow into treatment, and skill probably affects both her choice and sales.

> [!question] 3. Novel transfer  
> A firm surveys a random sample of its staff. Those with standing desks report less back pain. The headline says "Standing desks cut back pain." Judge the claim, then redesign the study and say what your design changes in the sketch.

> [!check]- Answer & Why  
> The claim is not established. Fitness or seniority could affect both getting a desk and back pain, or pain could decide who asks for a desk (reverse causation). Random sampling fixes none of these.
>
> Redesign: among staff in the study, a lottery decides who gets a standing desk. This erases all arrows into "has standing desk", including the one from earlier back pain, and adds lottery → desk. Earlier traits then differ between groups only by luck.

> [!question] 4. Find two errors  
> "We flipped coins for 24 people per group, so the groups were identical. With p = 0.04, the effect is proven."

> [!check]- Answer & Why  
> First, coins balance on average, not in every deal, and 24 per group leaves plenty of room for lopsidedness. Second, p = 0.04 is not proof. A gap that large or larger can arise by shuffling alone about 4 times in 100. A small study that crosses the threshold may also overstate the effect (winner's curse).

> [!question] 5. Spiral link  
> (a) Ice cream sales and drownings rise together. If a coin decided who eats ice cream today, what would you expect? (b) In "I took it and got better", what does a coin-assigned comparison group supply?

> [!check]- Answer & Why  
> (a) The coin cuts summer heat → eating ice cream. Heat can still send people swimming, but eaters and non-eaters would have similar swimming exposure on average. If ice cream has no effect on drowning, the two groups' drowning risks should differ only by luck.
>
> (b) A stand-in for the road not taken. You still never see one person's individual effect, but the other group estimates what would have happened *on average* without the treatment.

### Retention Anchors

**Primitives**

- Random assignment: chance alone decides who gets what.
- Redraw: erase every arrow **into** treatment, add coin → treatment, keep the rest.
- Balance: on average, for recorded and unrecorded traits alike.

**Causal edges**

- Choice: trait → treatment and trait → outcome, which allows confounding.
- Coin: coin → treatment → outcome, while the trait still points to the outcome only.

**Refuted**

- "Randomized means identical." No: one deal can be lopsided by luck.
- "Random sample means random assignment." No: one picks who is studied, the other who is treated.
- "Bigger removes bias." No: it shrinks noise.
- "p < 0.05 means true." No: it speaks to how surprising the gap would be under luck alone.

## Sugar Pills and Hopeful Scorers

## Sugar Pills and Hopeful Scorers

### Advance Organizer

**Refresher:** letting a coin choose who gets a treatment cuts every arrow *into* treatment, so hidden traits balance out on average.

That protects the **start** of a study. This unit is about what happens **next**. After the coin lands, people may find out which group they are in. Patients may feel hopeful, staff may act differently, and whoever records the results may lean one way.

**Where this sits:** coin flip (last unit) → **who knows the result of the flip (this unit)** → quitters and rule-breakers (next unit).

**Problem it solves:** deciding whether a randomized study tested *the thing itself*, or the thing plus everyone's feelings about it.

> [!question] Entry Prediction  
> A coin assigns 2,000 people with sore knees to "new pill" or "no pill." Everyone knows their group. After a month, clearly more pill-takers *say* their knees feel better. Luck is a very unlikely explanation.
>
> Which conclusion is justified?
>
> - **A.** The pill's ingredient reduces knee pain.
> - **B.** Being given this pill, and knowing it, raised reports of feeling better.
> - **C.** Nothing, because the groups probably differed at the start.

> [!check]- Answer & Why  
> **B.** The coin makes C unlikely, since the groups should be alike at the start. But two things differ afterward: one group swallows the ingredient, and that same group *knows* it is being treated. The study cannot separate these, so A goes too far.

---

### Intuition to Formalism (Concreteness Fading)

#### Scene 1: Three groups of sore knees

A **placebo** is a fake treatment made to look and feel like the real one, such as a sugar pill shaped like the real pill.

A coin-style random draw splits 1,200 patients into three groups of 400. The numbers are invented to keep the arithmetic clean.

| Group | What patients know | Felt "much better" | Share |
| --- | --- | --- | --- |
| No pill | "I got nothing" | 120 of 400 | 30% |
| Sugar pill | "I might have the real one" | 180 of 400 | 45% |
| Real pill | "I might have the real one" | 240 of 400 | 60% |

**Worked example, step by step**

1. **No pill: 30%.** These people improved with no pill at all. Knees can heal, and people often join a study on a bad week, so regression to the mean pulls them back.
2. **Sugar pill minus no pill: 45 − 30 = 15 points.** The sugar has no active ingredient, so the extra comes from believing you may be treated. This is the **placebo effect**.
3. **Real pill minus sugar pill: 60 − 45 = 15 points.** Both groups had the same belief, so it cancels. What is left is the ingredient.
4. **The trap:** real pill versus no pill gives 30 points, **twice** the ingredient's share.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 260" role="img" aria-label="Stacked bars splitting improvement into three parts (svg_diagram)" style="max-width:420px;width:100%">  
<title>Where the improvement comes from (svg_diagram)</title>  
<line x1="30" y1="220" x2="400" y2="220" stroke="currentColor" stroke-width="1.5" />  
<rect x="55" y="130" width="90" height="90" fill="`#4b5563`" />  
<rect x="170" y="130" width="90" height="90" fill="`#4b5563`" />  
<rect x="170" y="85" width="90" height="45" fill="`#b45309`" />  
<rect x="285" y="130" width="90" height="90" fill="`#4b5563`" />  
<rect x="285" y="85" width="90" height="45" fill="`#b45309`" />  
<rect x="285" y="40" width="90" height="45" fill="`#1d4ed8`" />  
<g font-family="sans-serif" font-size="13" text-anchor="middle" fill="`#ffffff`">  
<text x="100" y="180">anyway 30</text>  
<text x="215" y="180">anyway 30</text>  
<text x="215" y="112">placebo 15</text>  
<text x="330" y="180">anyway 30</text>  
<text x="330" y="112">placebo 15</text>  
<text x="330" y="67">ingredient 15</text>  
</g>  
<g font-family="sans-serif" font-size="13" text-anchor="middle" fill="currentColor">  
<text x="100" y="122">30%</text>  
<text x="215" y="77">45%</text>  
<text x="330" y="32">60%</text>  
<text x="100" y="240">No pill</text>  
<text x="215" y="240">Sugar pill</text>  
<text x="330" y="240">Real pill</text>  
</g>  
</svg>

Note that the sugar-pill group's full 45% is **not** the placebo effect. Most of it would have happened anyway. (The neat stacking assumes the parts simply add, which real bodies need not do.)

#### Scene 2: The hopeful scorer

A coin splits 200 students into essay coaching or no coaching, 100 each. The teacher who *designed* the coaching grades every essay as pass or fail, with names and groups visible.

Then other graders, who cannot see the groups, grade the **same essays** again.

| Grader | Coached pass | Uncoached pass | Gap |
| --- | --- | --- | --- |
| Designer, sees groups | 70 of 100 | 50 of 100 | 20 points |
| Others, groups hidden | 58 of 100 | 52 of 100 | 6 points |

**Worked example, step by step**

1. **The essays did not change** between gradings, so a shift in the gap comes from the graders.
2. **The gap shrank by 20 − 6 = 14 points.** A likely reason: on borderline essays, the designer gave coached students the benefit of the doubt. She need not be cheating, since hope can steer judgment without anyone noticing.
3. **Check the luck margin.** With 100 per group, it is about $1/\sqrt{100}$, or 10 points. The remaining 6-point gap is too small to tell apart from noise.

This is **biased outcome measurement**: the recorded result drifts from the true result, and drifts *differently* in the two groups.

Keeping people from knowing who is in which group is called **blinding**. The second grading was blinded.

#### Your turn (faded example)

> [!question] Fill in the missing steps  
> A random draw splits 1,200 poor sleepers into three groups of 400. "Slept better" is reported by 120 with no gummy, 200 with a look-alike fake gummy, and 232 with the real gummy.
>
> 1. The three shares are ___, ___, ___.
> 2. The placebo effect is ___ points.
> 3. The ingredient's effect is ___ points.
> 4. An advert compares real gummy with no gummy. It overstates the ingredient by ___ points.

> [!check]- Answer & Why
>
> 1. **30%, 50%, 58%.**
> 2. **50 − 30 = 20 points.** Fake versus nothing isolates the effect of believing you are treated.
> 3. **58 − 50 = 8 points.** Real versus fake holds belief equal.
> 4. **28 − 8 = 20 points.** The advert's gap (58 − 30) bundles the placebo effect with the ingredient.

#### The picture: two leaks after the coin

```mermaid
flowchart LR
    Coin[Coin flip] --> Group[Assigned group]
    Group --> Ing[Active ingredient]
    Ing --> True[How the patient really is]
    True --> Rec[What gets written down]
    Group -.->|blinding blocks| PK[Patient knows group]
    Group -.->|blinding blocks| SK[Scorer knows group]
    PK --> Feel[Hope and behavior]
    Feel --> True
    SK --> Judge[Lenient or harsh judgment]
    Judge --> Rec
```

The two leaks differ:

- **Patient leak:** how people really feel or act can change. The effect may be genuine, but it does not come from the ingredient.
- **Scorer leak:** only the *record* changes. The spreadsheet moves while the patient does not.

When patients score themselves ("rate your pain"), both leaks run through the same person.

#### The invariant rule

> A coin flip makes groups alike **before** treatment. To credit the ingredient, they must also be handled and scored alike **after** it, apart from the ingredient.

As rough bookkeeping:

$$
\text{observed gap} = \text{ingredient} + \text{knowing} + \text{scoring} + \text{luck}
$$

Each part can be positive or negative. A scorer who *doubts* a new treatment can grade it harshly and hide a real effect.

---

### First-Principles Mechanism & Misconceptions

#### Why the coin cannot help here

A coin can only balance what exists **when it is flipped**. Knowledge of the result appears **afterward**, and it is caused by the flip. It sits on a chain: group → knowing → outcome.

Could you fix it later by comparing within slices? No. If everyone who got the pill knows it, and everyone without it knows that too, there is no slice holding "what you know" fixed while the pill varies. The fix has to be **built into the design**.

Blinding with a placebo does not *remove* the placebo effect. It gives it to **both** groups equally, so it cancels when you subtract.

#### Misconception: "It was randomized, so it is free of bias"

> [!question] Predict  
> Rerun the essay study with 1,000,000 students per group. The designer still grades with groups visible and has the same lean. What happens to the 14 extra points?

> [!check]- Answer & Why  
> **Refute:** they stay at about 14 points. More students shrink random wobble, but every coached essay still meets the same hopeful grader. You get a very *precise* wrong answer, as in "Tight but Wrong."
>
> **Repair:** randomizing deals with differences at the start. Large samples deal with noise. Unequal scoring needs a third tool: blinding, or a measure that leaves no room for judgment.

#### Three shortcuts to reject

| Tempting claim | Why it fails |
| --- | --- |
| "The two move together, so the ingredient caused it." | Without a coin, confounders may explain the link. With a coin but no blinding, the cause may be *knowing*. |
| "p < 0.05, so the claim is true." | A small p-value says shuffle luck rarely makes such a gap. It cannot say **what** made the gap. |
| "The study is huge, so bias washes out." | Size shrinks noise. A lean that differs by group remains. |

#### Boundary conditions

- **Judgment matters.** Pain ratings and essay grades leave room to lean. Death or a machine-logged purchase leaves far less. Hope could still change behavior, but it has less room to distort the record.
- **Participants cannot always be blinded.** Nobody can hide from you that you are doing daily exercise. You can often still hide groups from the **scorer**.
- **Blinding can fail.** A side effect, such as a dry mouth, may tell patients they got the real drug.
- **Sometimes knowing is the point.** If a shop is testing a visible new checkout button, seeing it *is* the treatment.
- **Placebo effects have limits.** Reviews by Hróbjartsson and Gøtzsche comparing placebo with no treatment found little effect on objective outcomes. The clearer effects were modest and mostly on self-reported ones such as pain, where biased reporting is hard to rule out.

---

### Contrasting Cases

| Case | Who could lean? | Verdict |
| --- | --- | --- |
| **Pretend knee surgery** (Moseley and colleagues, 2002): 180 patients randomly given real keyhole surgery or only skin cuts; patients and assessors not told which | Both leaks largely blocked | Real surgery did no better on pain or function |
| **Exercise class versus waiting list**, self-rated energy | Patients, who are also the scorers | Gap may be partly or wholly from knowing |
| **Blood pressure pill**, nurse knows groups and may re-take high readings only for pill-takers | Scorer, even though the number comes from a device | Biased measurement is possible |
| **Non-example:** new checkout button, purchases logged by the server | Visible button is what is tested; no human scorer | No placebo needed to judge the button |
| **Non-example:** vitamin users report better health in a survey, no coin | Healthier people may choose vitamins | The first problem is confounding, which blinding a scorer cannot fix |

The surgery case also shows a limit. It had no untreated group, so it cannot tell how much of the patients' change was placebo effect, natural course, or regression to the mean.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back: why can a perfectly randomized trial still give a biased answer?

> [!check]- Answer & Why  
> Randomizing balances the groups at the start. If people then learn their group, that knowledge can change behavior or how results are scored. These paths begin **after** the coin and differ by group, so the coin cannot balance them.

> [!question] 2. Discrimination  
> Two randomized weight-loss studies each use a faulty scale.
>
> - **Study A:** one scale, reading 2 kg heavy, weighs everyone.
> - **Study B:** that heavy scale weighs only the comparison group. The treated group gets an accurate one.
>
> Which study's *gap between groups* is biased, and in which direction?

> [!check]- Answer & Why  
> **Study B.** The comparison group looks 2 kg heavier than it is, so the treatment looks 2 kg better than it is. In A, the same error hits both groups and cancels when you subtract, although each recorded weight is still wrong.

> [!question] 3. Novel transfer  
> A company randomly gives half its support agents a new AI helper. Agents know which group they are in, and each marks their own tickets "solved" or "not solved." The helper group marks 8 points more as solved, p < 0.01, over 50,000 tickets. Does "the helper solves more problems" hold? What would you change?

> [!check]- Answer & Why  
> **Not established.** Agents are the scorers and know their group. Those with the helper may be quicker to mark "solved." They may also work harder because they were picked, or feel they should show results. The small p-value and many tickets make luck a weak explanation but say nothing about these paths.
>
> **Change:** have reviewers who cannot see the group judge the tickets, after removing signs of the helper. Or record something with less judgment, such as whether the customer reopens the problem within a week. That addresses scoring. Changes in agent effort may remain, so the honest claim is about *giving agents the helper, knowingly*.

> [!question] 4. Spiral link: noise versus bias  
> Blind graders each grade somewhat erratically but favor neither group. A sighted grader is very consistent but favors the coached group. Which problem does a much larger study fix?

> [!check]- Answer & Why  
> **The erratic blind graders.** Their errors are noise, which tends to average out over many essays. The sighted grader's lean is systematic error. More essays only pin down the tilted answer more tightly.

---

### Retention Anchors

**Primitives**

- **Placebo effect:** change caused by believing you are treated. Estimate it as fake treatment minus no treatment.
- **Blinding:** keeping group membership hidden. Always ask *hidden from whom?*
- **Biased outcome measurement:** recorded results lean differently by group.

**Causal edges**

- Coin → group: cuts arrows **into** treatment.
- Group → knowing → behavior → real outcome.
- Group → knowing → scoring → recorded outcome.
- Real versus placebo, scored blind: isolates the ingredient, apart from luck and failures of blinding.

**Refuted**

- "Randomized means unbiased."
- "A huge sample or a tiny p-value rules out a hopeful scorer."

**One question to carry:** *After the coin landed, who knew, and could that change what happened or what got written down?*

## After the Coin Flip: Quitters and Rule-Breakers

## After the Coin Flip: Quitters and Rule-Breakers

### Advance Organizer

**Where you are:** Chapter 7, Randomized Trials and A/B Tests, Unit 42 of 56.

**What you bring:**

- **Let a Coin Choose:** random assignment cuts the arrows from people's traits into their group, so hidden traits balance on average.
- **The Dieters Who Quit:** if dropout differs between groups, comparing only the people who finished can mislead.

**The problem:** A coin decides which group people are *put in*. It does not control what they *do* next. Some skip the pill, close the tutorial, or get the other group's treatment. What should the analyst do with them?

> [!question] Entry Prediction  
> In a large trial, men with heart disease were randomly given either a real drug or a **placebo** (a dummy pill with no active ingredient). Look only at the dummy group. Some men took most of their dummy pills, and others did not. Over five years, what do you predict?
>
> A. Both kinds of men died at about the same rate, because the pill does nothing.  
> B. The faithful pill-takers died less often.  
> C. The faithful pill-takers died more often.

> [!check]- Answer & Why  
> **B.** This was the Coronary Drug Project, published in 1980. It counted a man as faithful if he took at least 80% of his pills. Among men on the dummy, five-year death rates were 15.1% for the faithful and 28.3% for the rest.  
> [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/6999345/)  
> Swallowing more of an inert pill is very unlikely to be what saved them. A more believable story is that **the kind of man who keeps taking his pills already differs** from the kind who stops, perhaps in general health or other habits. If you chose A, you assumed that "took it" and "didn't take it" are comparable groups. No coin made those two groups. The men made them.

### Concrete-to-Abstract Model

#### The case: a tablet that does nothing

The numbers here are invented so that we can see the hidden truth.

A coin splits 2,000 people into a tablet group and a dummy group. Each group gets 600 sturdy and 400 frail people. Over a year, 10% of sturdy people and 30% of frail people visit a hospital, **whichever group they are in**.

The tablet tastes awful and upsets weak stomachs. Half of the frail people in the tablet group stop taking it. To keep things simple, everyone in the dummy group keeps going.

| Group | Sturdy visits | Frail visits | All visits |
| --- | --- | --- | --- |
| Dummy, everyone | 60 of 600 | 120 of 400 | 180 of 1,000 = **18%** |
| Tablet, everyone assigned | 60 of 600 | 120 of 400 | 180 of 1,000 = **18%** |
| Tablet, followers only | 60 of 600 | 60 of 200 | 120 of 800 = **15%** |
| Tablet, quitters | none | 60 of 200 | 60 of 200 = **30%** |

Drop the quitters and a useless tablet appears to cut hospital visits from 18% to 15%. Nothing happened to anyone's health. You removed 200 frail people from one side only.

#### Name what happened

**Non-compliance** means a person does not do what their assigned group called for. It runs both ways: assigned the treatment but not taking it, or assigned the comparison group but getting the treatment anyway.

It differs from **attrition** (dropout). A quitter in attrition is missing from your results. A rule-breaker may still be fully measurable: you can still find out whether they visited a hospital.

#### The picture

```mermaid
flowchart LR
    C(["Coin flip"]) --> A["Assigned group"]
    A --> T["Actually takes it"]
    H["Frailty (unseen)"] --> T
    H --> Y["Hospital visit"]
    T -. "only if the tablet works" .-> Y
    T --> F{{"Filter: keep followers only"}}
```

Read the arrows:

- Only the coin points into **Assigned group**. Comparing assigned groups is a fair test.
- Two things point into **Actually takes it**: the assignment and frailty. That makes it a **collider** (a shared effect of two causes).
- Keeping only followers selects on that collider. Among the people left, being in the tablet group is now linked with being less frail.

**Post-assignment filtering breaks randomization.** This means that removing or regrouping people based on anything that happens *after* the coin flip throws away the coin's guarantee. The hidden traits the coin balanced can come back as confounders.

#### The fix

**Analyze as assigned**, usually called **intention-to-treat**: count every person in the group the coin gave them, whatever they did afterward. In the table, that is 18% against 18%, which is the truth here.

> **The invariant:** The coin makes the *assigned* groups comparable. It makes no promise about any group that people's own behavior helped to build.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the answer flips

Keep the same people, but now let the tablet be slightly **harmful**: it adds 2 percentage points of risk to anyone who keeps taking it. Quitters get no harm. Treat the percentages as long-run risks, with luck set aside.

**Step 1. Count the dummy group.**  
$60 + 120 = 180$ visits out of 1,000, so 18%.  
*Why:* this shows what happens without the tablet.

**Step 2. Count everyone assigned the tablet.**

| Who | People | Risk | Visits |
| --- | --- | --- | --- |
| Sturdy, took it | 600 | 12% | 72 |
| Frail, took it | 200 | 32% | 64 |
| Frail, quit | 200 | 30% | 60 |
| **All assigned** | **1,000** |  | **196 = 19.6%** |

*Why:* quitters stay in, so both groups still have the same 600/400 mix the coin gave them.

**Step 3. Compare as assigned.**  
19.6% − 18% = **1.6 points more visits**. The harm shows up.  
*Why it is below 2:* 200 of the 1,000 never got the harm, which waters down the gap.

**Step 4. Now see what dropping quitters does.**  
Followers have $72 + 64 = 136$ visits out of 800, or 17%. Against 18%, the harmful tablet looks **helpful**.  
*Why:* the followers are 3/4 sturdy, while the dummy group is only 3/5 sturdy. This is unequal case mix.

**Step 5. Check inside each slice.**  
Sturdy: 12% against 10%. Frail: 32% against 30%. The tablet is worse in **both** slices yet better when pooled, which is Simpson's paradox.  
*Why this check is not enough in real life:* we could slice by frailty only because this invented story lets us see it.

Regrouping people by what they actually took (reports call this **as-treated**) does even worse. The 800 takers have 17% visits. The 1,200 non-takers, made of the dummy group plus the quitters, have $240/1200 = 20\%$. The harmful tablet now seems to help by 3 points.

#### Faded practice: the tutorial test

An **A/B test** (a randomized trial run on a product) assigns 10,000 new app users by coin: 5,000 are shown a tutorial and 5,000 are not. The report says, "Users who finished the tutorial came back more often: 60% versus 40%!"

| Group | Users | Came back next week |
| --- | --- | --- |
| No tutorial | 5,000 | 2,000 |
| Tutorial assigned, finished | 3,000 | 1,800 |
| Tutorial assigned, skipped | 2,000 | 200 |

> [!question] Faded Step  
> **Given:** the report compared $1800/3000 = 60\%$ with $2000/5000 = 40\%$.
>
> 1. Which people did it remove, and did the removal happen before or after the coin flip?
> 2. Compute the as-assigned comparison: ___ % against ___ %.
> 3. What may you conclude about showing the tutorial?

> [!check]- Answer & Why
>
> 1. It removed the 2,000 skippers, **after** the flip, and only from the tutorial group. The no-tutorial group still contains the people who *would have* skipped.
> 2. $(1800 + 200)/5000 = 40\%$ against **40%**.
> 3. This test shows **no gain from showing the tutorial**. The 60% figure is well explained by keener users both finishing tutorials and coming back. That does not prove the tutorial does nothing for any individual: it could help some people and hurt others. It does mean the report's causal claim does not hold.

#### Misconception repair

**"Excluding people who did not follow instructions gives the purest test."**

It sounds right because you want to test the *tablet*, and quitters barely got it. But a causal test needs two things: a difference in treatment **and** groups that would otherwise match. Filtering makes the treatment difference cleaner while damaging the match.

Three tempting rescues also fail:

| Tempting thought | Why it fails |
| --- | --- |
| "Followers did better, so following caused it." | An association among self-made groups can come entirely from a common cause. |
| "The p-value is tiny, so it's real." | A tiny p-value says luck alone is a poor explanation. It does not say which cause is at work. In the 1980 trial, the dummy-group gap had a p-value of about 0.00000000000000047, and it still was no evidence that dummy pills save lives. [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/6999345/) |
| "A bigger study will fix it." | Run the worked example with 100 times as many people. Followers still show 17% against 18%. You get the same wrong answer with a smaller luck margin. |

Also, a small p-value from a fair as-assigned comparison still does not make a claim certain. False positives happen, especially when the idea was a long shot or many comparisons were tried.

#### Which way does the bias lean?

Think back to **Vitamin Fans and Sicker Patients**: ask who ends up taking the treatment.

| Who stops or switches | Followers-only tends to make the treatment look |
| --- | --- |
| Frailer people stop the treatment | Better than it is (healthy-user pattern) |
| People who feel recovered stop, sicker ones continue | Worse than it is |
| Worsening people in the comparison group switch to treatment | Worse, if you regroup by what they got (sicker people get treated) |

These are predictions about direction, assuming the other group is not filtered in the same way. Real studies can have several of these at once.

### Exit Check (Production & Transfer)

> [!question] Explain It  
> A friend says, "Those people never took the pill. Keeping them in is silly." Reply in two or three sentences, using the words **coin** and **after**.

> [!check]- Answer & Why  
> A good answer: "The **coin** made the two assigned groups match on average, including on traits we can't see. Who keeps taking the pill is decided **after** the flip and may depend on those traits, so removing non-takers can leave two groups that no longer match."
>
> The key link is *filter on behavior → behavior depends on a trait → trait affects the outcome*. "It reduces the sample size" misses the point, since a huge filtered sample can still be biased.

> [!question] New Case  
> Patients with a heart problem are assigned by coin to surgery or medicine, 2,000 each. Everyone assigned surgery has it. In the medicine group, 500 get worse and are moved to surgery. Every patient is followed for two years.
>
| Group | Patients | Bad outcomes |
| --- | --- | --- |
| Assigned surgery | 2,000 | 300 |
| Assigned medicine, stayed on it | 1,500 | 200 |
| Assigned medicine, moved to surgery | 500 | 200 |
>
> A headline says: "Medicine beats surgery: 13% bad outcomes against 20%." The 20% counts everyone who had surgery. Does the claim hold? What would you report instead?

> [!check]- Answer & Why  
> **The claim does not hold.** The headline regrouped people by treatment received:
>
> - Surgery: $(300 + 200)/2500 = 20\%$
> - Medicine: $200/1500$, about 13%
>
> The patients who were getting worse were moved **out of** medicine and **into** surgery. That flatters medicine and burdens surgery.
>
> **As assigned:** surgery $300/2000 = 15\%$, medicine $(200 + 200)/2000 = 20\%$. Being assigned to surgery led to fewer bad outcomes, by 5 percentage points. The rough luck margin for 2,000 people is about 2 points, so luck is an unlikely explanation for a gap this size.
>
> **Say it precisely:** this compares "start with surgery" against "start with medicine, and switch if needed." It is not a comparison of surgery for all against medicine with no surgery ever.
>
> Deleting the switchers would not help either. It would give 15% against 13% and again favor medicine, because the worst-off patients vanish from one side only.

### Retention Anchors

**Core ideas**

- **Non-compliance:** people do not do what their assigned group called for.
- **Intention-to-treat:** analyze everyone as assigned.
- **Post-assignment filtering:** removing or regrouping by later behavior can undo randomization.

**Causal edges**

- Coin → assigned group, with nothing else pointing in.
- Assigned group → what people actually do ← hidden traits → outcome.
- Selecting on "what people actually do" links the assigned group to those hidden traits.

**Boundary conditions**

- **It answers a specific question.** As-assigned analysis estimates the effect of being *assigned* (offered, told, shown). It does not by itself give the effect of actually taking the treatment.
- **Watering down cuts both ways.** Heavy non-compliance can shrink real benefits *and real harms* and lower the study's power. "No difference" is then weak reassurance.
- **You still need outcomes.** If quitters also vanish from the records, you are back to the attrition problem, and keeping their names in a group does not restore their data.
- **Filtering is not always biased, but it is no longer protected.** Selecting on something fixed *before* the flip, such as age at sign-up, keeps a randomized comparison within that slice. Trying many slices still raises the chance of a false alarm.
- **Adjustment is not a coin.** Headlines that say a study "controlled for" traits (often using a method called regression) hold only *listed, measured* traits fixed. In the 1980 trial, adjusting for 40 starting characteristics still left a 9.4-point gap between faithful and unfaithful dummy takers. A later re-analysis also used information gathered during follow-up and newer methods, and shrank the gap to 2.5 points (95% range: −2.1 to 7.0). So careful adjustment can help a great deal, but its success depends on having measured the right things, which the data alone cannot promise. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC4942353)

## When Test Groups Touch: Spillovers

## When Test Groups Touch: Spillovers

### Advance Organizer

An **A/B test** is a randomized trial: a coin decides who gets the new thing (the **treated** group) and who does not (the **control** group). From *Let a Coin Choose* (ch07.it01), the coin cuts every arrow *into* treatment, so hidden traits balance on average.

This unit covers a problem the coin does not solve. **What if what happens to one group changes what happens to the other?**

| Threat to a causal claim | Does a coin flip handle it? | Does more data handle it? |
| --- | --- | --- |
| Confounding | Yes, on average | No |
| Noise | No | Yes, it shrinks |
| **Groups affecting each other** | **No** | **No** |

> [!question] Entry Prediction  
> A ride app flips a coin for each of 1,000 riders in one town. Half get a discount. That evening:
>
> - Discount riders: **14.4** completed trips per 100 riders
> - Full-price riders: **9.6** completed trips per 100 riders
>
> The manager says, "That's 50% more. Give everyone the discount and trips will rise 50%."
>
> One more fact: the number of drivers is fixed, and they can complete only 120 trips that evening.
>
> If **everyone** gets the discount, do total trips rise by about 50%, 25%, or 0%? Write down your answer and one reason.

> [!check]- Answer & Why  
> **0% in this town.** A discount can create more ride *requests*, but it cannot create more *drivers*. Without the discount, the town already fills all 120 trips. The test's 50% gap came largely from how one fixed supply was split between the two groups. The count below shows exactly how.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one evening, 120 trips to share

The town is made up, and the numbers are exact averages with no luck involved. Its rules:

- Each half of town (500 riders) makes **60 requests** at full price, or **90** with the discount.
- Drivers can complete at most **120 trips**.
- Every request has an equal chance of getting a driver.

**Worked example: the coin-flip test**

| Step | Count | Why this step |
| --- | --- | --- |
| 1. Total requests | $90 + 60 = 150$ | Both groups call on the same drivers, so count them together. |
| 2. Chance a request is filled | $120 / 150 = 4/5$ | 150 requests compete for 120 trips. |
| 3. Discount trips | $90 \times 4/5 = 72$, or 14.4 per 100 riders | More requests win a bigger share. |
| 4. Full-price trips | $60 \times 4/5 = 48$, or 9.6 per 100 riders | Their chance fell because *other people* got a discount. |
| 5. Test gap | $14.4 - 9.6 = 4.8$ points ($72/48$ is 50% more) | This is what the report shows. |

Now compare the test with the two worlds the manager actually cares about.

| World | Total requests | Total trips | Trips per 100 riders |
| --- | --- | --- | --- |
| Nobody gets the discount | 120 | 120 | 12 |
| Everybody gets the discount | 180 | 120 | 12 |
| Coin-flip test | 150 | 120 | 14.4 discount, 9.6 full price |

Launching to everyone changes trips by **zero**. In the test, the discount group gained 12 trips compared with a no-discount evening (72 instead of 60). The full-price group lost exactly 12 (48 instead of 60). The trips moved from one group to the other.

#### Representational: follow one driver

Take two riders. The coin gives rider T a discount and rider C full price.

Nothing points into either coin, so the coin did its job. The trouble is the thick path, which runs from **T's treatment** to **C's outcome**.

This is the time-unrolled drawing from *Stress and Sleep* (ch01.it06). Requests drain free drivers, long waits make some people give up, and giving up changes later requests. Putting times on the boxes turns that loop into a chain of arrows you can follow.

#### Abstract: the rule

Write $R$ for the trip rate. The manager wants the first quantity. The test measures the second.

$$
\text{Launch effect} = R_{\text{everyone treated}} - R_{\text{no one treated}}
$$

$$
\text{Test gap} = R_{\text{treated, in the mix}} - R_{\text{control, in the mix}}
$$

> **Invariant:** You can count on the test gap to estimate the launch effect only if each unit's outcome does not depend on what *other* units were assigned.

Here a "unit" is whatever gets its own coin flip, such as one rider. Three terms name what you just traced:

- **Spillover:** one unit's treatment changes another unit's outcome.
- **Contamination through a shared resource:** a spillover that travels through a common supply (drivers, stock, seats). The control group no longer shows what an untreated world looks like.
- **Randomizing whole clusters:** flipping the coin for whole groups that share a supply, such as entire towns, instead of for individuals inside them.

### First-Principles Mechanism & Misconceptions

#### What the coin promises, and what it doesn't

The coin makes the groups alike **before** treatment, on average. It builds no wall between them **after** treatment. Whether one person's action can reach another depends on how the world is wired: who meets whom, and what they draw from.

The test gap is still a real causal result. It shows the effect of getting the discount *while half the town competes with you without it*. The mistake is reading it as the answer to a different question, "What happens if everyone gets it?"

> [!question] Predict, then check  
> A colleague says: "Assignment was random, so the control group shows what would have happened without the discount." Is this right? Use a number from the town to support your answer.

> [!check]- Answer & Why  
> **Refute:** Without any discount, full-price riders complete 12 trips per 100. During the test they completed 9.6. The control group was pushed down by the treatment it never received.
>
> **Repair:** "Random assignment makes the groups comparable at the start. The control group shows the no-discount world only if treated riders cannot affect it."

#### Why a bigger test does not help

Scale the town up 1,000 times, drivers included. The rough luck margin for each group's percentage is about $1/\sqrt{n}$.

| Riders per group | Rough luck margin | Test gap | True launch effect |
| --- | --- | --- | --- |
| 500 | about 4.5 points | 4.8 points | 0 |
| 500,000 | about 0.14 points | 4.8 points | 0 |

The large test would give a p-value far below 0.05. That says luck alone is a poor explanation for the *gap*. It does not say that the *launch claim* is true. More riders shrink noise, but the bias from the leak stays the same size.

#### Which way does the bias go?

For a treatment that helps the person who gets it:

| How units are connected | What happens to control | Test gap compared with launch effect |
| --- | --- | --- |
| They compete for a shared supply | Ends up worse off | Usually **inflated** |
| The benefit passes along (tips shared, fewer germs) | Gets some of the benefit | Usually **masked** (too small) |
| No contact and nothing scarce shared | Unaffected | No spillover problem |

#### Choosing the unit: where does the sharing stop?

Ask two questions. **What do the units share? Where does that sharing end?** Then flip the coin at that boundary.

In the picture below, compare the single pool of **shared drivers** with the two **separate driver pools** divided by a **town boundary**.

<!-- tapestry-visual:start id=ch07.it04.v1 -->
![Left panel: mixed discount and full-price riders draw from one driver pool. Right panel: two separated towns, each with one rider type and its own drivers.](Attachments/ch07_it04_v1.jpg)
*Flip riders and the groups share cars. Flip whole towns and the leak has far less room to travel.*
<!-- tapestry-visual:end id=ch07.it04.v1 -->

Run the toy model with two identical towns of 1,000 riders, each with its own 120-trip limit. The discount town completes 120 trips and the full-price town completes 120. The gap is **0**, which matches the launch effect.

| Coin flipped for each... | Room to leak | Number of coin flips available |
| --- | --- | --- |
| Rider | Large: same drivers | Very many |
| Neighborhood in one city | Some: drivers cross borders | Dozens |
| Separate city | Small | Few |

Clusters have a price and a limit:

- **More noise.** 500,000 riders in 10 cities means **10 coin flips**, not 500,000. Riders in one city share its weather, traffic and drivers, so their results move together. Compare city-level results. Few clusters can leave the test underpowered.
- **Too few clusters.** With one treated city and one control city, any difference between the two cities is mixed up with the discount.
- **Leaks can remain.** If drivers move into discount cities to find more work, control cities lose drivers. A boundary limits spillover only as well as the shared supply respects it.

> [!question] Your turn: finish the count  
> Same town, but now drivers can complete **135** trips. Full-price halves still make 60 requests and discount halves 90.
>
> Step 1 is done for you: in the coin-flip test there are 150 requests, so each has a $135/150 = 9/10$ chance of being filled.
>
> 2. Find the trips per 100 riders in each group, and the test gap.
> 3. Find the launch effect (everyone versus no one).
> 4. Explain why they differ.

> [!check]- Answer & Why  
> 2. Discount: $90 \times 9/10 = 81$ trips, or 16.2 per 100. Full price: $60 \times 9/10 = 54$ trips, or 10.8 per 100. **Gap: 5.4 points.**  
> 3. No one treated: 120 trips, or 12 per 100. Everyone treated: 180 requests but only 135 trips, or 13.5 per 100. **Launch effect: 1.5 points.**  
> 4. In the test, discount riders compete partly against full-price riders and take drivers from them. After launch, they compete against other discount riders. The discount still helps, because there were spare drivers, but far less than the test suggests.

### Contrasting Cases

| Study | What is shared? | What goes wrong | Better design |
| --- | --- | --- | --- |
| **A.** An online market puts a "Featured" badge on a random half of listings. | The same shoppers and their money | Badged items can take sales from unbadged ones, so the gap is inflated. | Flip whole markets whose shoppers do not overlap. |
| **B.** A random half of the children in each classroom get hand-washing coaching. | Air, desks, germs | Uncoached classmates catch less too, so the gap is masked. | Flip whole classrooms, or whole schools if classes mix. |
| **Non-example 1.** Random users see a redesigned password-reset page. | Nothing scarce, no contact | One user's reset does not plausibly change another's success. | Flipping each user is fine. |
| **Non-example 2.** Riders choose whether to switch a discount on. | Possibly drivers, but the first problem is *who chose* | Frequent riders may be more likely to switch it on: self-selection and a common cause. | Assign by coin first, then check for spillover. |

In non-example 2, "discount users ride more" is an association and does not show that the discount caused the rides. Using whole cities would not help if riders still chose for themselves.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how a coin-flip test can show a large gap when giving the treatment to everyone would change nothing.

> [!check]- Answer & Why  
> Treated and control units draw from the same limited supply. Treated units take a bigger share, which raises their results and lowers the control group's. The gap reflects that transfer. When everyone is treated, there is no untreated group to take from and the supply has not grown.

> [!question] 2. Discrimination  
> Which study is most at risk from spillover, and why?
>
> - (a) A bank sends random customers one of two wordings of a monthly statement and records who reads it.
> - (b) A delivery app gives free delivery at dinner time to a random half of customers in one city.
> - (c) A quiz site shows random visitors a larger font and times their reading.

> [!check]- Answer & Why  
> **(b).** Both groups share the same couriers during a busy period. Extra orders from the free-delivery group can slow or block orders from the control group. In (a) and (c), one person's treatment uses up nothing that another needs. Customers in (a) could talk to each other, but that is a much weaker route.

> [!question] 3. Novel transfer  
> A headline says: "Coaching raises employment by 10 points." In one town, a random half of job seekers got coaching. After six months, 30 per 100 coached people had jobs, against 20 per 100 uncoached. The town had a limited number of openings.
>
> Judge the claim that coaching *everyone* would raise employment by 10 points. Then say whether testing 10 times as many people in the same way would settle it, and propose a better design.

> [!check]- Answer & Why  
> **The claim is not established.** Coached people may have taken jobs that uncoached people would otherwise have got. Some of the gap could be real new hiring, for example if coaching fills openings that would have stayed empty, but this study cannot separate the two.
>
> **A larger version does not settle it.** It reduces noise and leaves the competition for jobs in place, even with a very small p-value.
>
> **Better:** flip a coin for many separate towns, coach job seekers in the chosen towns, and compare town employment rates. The number of towns, more than the number of people, limits how precise this can be.

> [!question] 4. Spiral link: unroll the loop  
> In study 2(b), free delivery leads to more orders, which ties up couriers. Delays make some customers cancel, which frees couriers again. Write this as a timed chain and mark where the effect crosses from treated to control customers.

> [!check]- Answer & Why  
> Treated customers order (7:00) → fewer free couriers (7:05) → **control customer's delivery is delayed** (7:15) → control customer cancels (7:25) → a courier is free again (7:30).
>
> The crossing is the path from treated orders, through courier supply, to the control customer's delay. Time stamps let a loop be drawn as one-way arrows, with each cause coming before its effect.

### Retention Anchors

**Primitives**

- **Spillover:** my treatment changes your outcome.
- **Shared-resource contamination:** the change travels through a common supply.
- **Cluster randomization:** flip whole groups, at the boundary where sharing mostly stops.

**Causal edges**

- Coin → treatment (no other arrows in)
- Treated unit's demand → shared supply → control unit's outcome (the leak)
- Fewer clusters → more noise

**Refuted**

- ✗ "Randomized, so the groups cannot affect each other." The coin balances groups before treatment and does not separate them afterward.
- ✗ "Huge sample and p < 0.05, so the launch claim is true." Spillover bias does not shrink with more units.

**Audit question:** *If everyone got this, would each person still get what the treated group got in the test?*

## Audit an A/B Test Report

## Audit an A/B Test Report

### Advance Organizer

**Goal.** Given an unfamiliar A/B test report, decide on your own whether to believe its claimed gain.

An **A/B test** shows some people the old version (A) and others the new version (B), then compares what they do. The **lift** is how far B's result sits above A's.

**What you already have:**

- **Quitters and rule-breakers (ch07.it03):** compare people in the groups they were assigned to, and be wary of filtering them after assignment.
- **Spillovers (ch07.it04):** one group's treatment can leak into the other and distort the comparison.
- **Peeking and forking paths (ch06.it04):** stopping when the result looks good, or choosing the analysis after seeing data, raises the false-alarm rate.
- **How big, how sure (ch06.it05):** report the effect size with its compatible range.

**When to use this procedure:** whenever someone says "we tested it, and B won."

> [!question] Entry Prediction  
> A test planned a 50/50 split. Out of 1,000,000 users, 507,000 ended up in A and 493,000 in B. B's purchase rate is higher. A manager says, "The groups are nearly equal and the sample is huge, so we're safe."
>
> Do you agree? Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **No.** A received 50.7% of users. From coin steps (ch05.it02), the rough luck margin for a percentage is $1/\sqrt{n} = 1/1000$, or 0.1 percentage points. The gap from 50% is 0.7 points, **seven times** that margin.
>
> Fair coin flips essentially never produce this, so something other than the flip decided who got counted. The huge sample does not repair that. It only makes it clearer that the gap is not luck.

---

### Conceptual Why + Worked Example

Random assignment works because a coin flip cuts every other arrow into "which version you saw." Hidden traits then balance on average.

That protection has to survive all the way to the spreadsheet. A test can start with a fair flip and still lose users afterwards. The label "A/B test" tells you what someone *intended*, not what happened.

#### The report

> **"New checkout page lifts purchases from 10% to 11% (p = 0.001). Ship it!"**

| Item | Plan | What happened |
| --- | --- | --- |
| Assignment | Computer coin flip per visitor, 50/50 | A: 20,600 recorded. B: 19,400 recorded |
| Duration | 14 days | Stopped after 4 days (Thursday to Sunday) |
| Purchases | Main measure | A: 2,060 (10.0%). B: 2,134 (11.0%) |
| Refunds | Must not rise by more than 1 per 1,000 visitors | A: 82. B: 149 |

#### Step 0: Was there really a coin flip?

Here the report says a computer flipped for each visitor. **Why ask:** if users or staff chose the version, you are looking at an ordinary observational comparison, where correlation does not establish causation.

#### Step 1: Check the split against luck

- Total recorded: $20{,}600 + 19{,}400 = 40{,}000$
- A's share: $20{,}600 / 40{,}000 = 51.5\%$
- Luck margin: $1/\sqrt{40{,}000} = 1/200 = 0.5$ points
- Gap from plan: 1.5 points, which is **3 margins**

**Why this comes first:** every later number is computed from these two groups. If the groups are damaged, a small p-value only says the difference is unlikely to be shuffle luck. It does not say the *version* caused it.

This failure is called **sample ratio mismatch (SRM)**: the group counts are off the planned split by more than luck can reasonably explain.

Use this hand rule for a 50/50 plan:

| Gap from 50% | Reading |
| --- | --- |
| Up to 1 margin | Ordinary luck can explain it |
| Between 1 and 2 margins | Suspicious: investigate (a fair flip does this less than 1 time in 20) |
| More than 2 margins | Mismatch: do not trust the result until it is explained |

These cutoffs are a rough teaching rule. Testing software runs a formal check, often with a strict cutoff such as p < 0.001. The problem is not rare: Microsoft researchers reported in 2019 that about 6% of their A/B tests showed it.

<!-- tapestry-visual:start id=ch07.it05.v1 -->
![A stream splits equally into two pipes. The lower pipe leaks before reaching its meter, so the two recorded amounts differ.](Attachments/ch07_it05_v1.jpg)
*A fair split at the start does not guarantee fair groups at the meter.*
<!-- tapestry-visual:end id=ch07.it05.v1 -->

In the picture, water stands for visitors, the splitter for the coin flip, and the meters for the recorded data. The analogy breaks in one important way: every drop of water is alike, but lost visitors are often a *particular kind* of person.

#### Trace the leak

Suppose the team checks the path from visitor to spreadsheet (ch03.it05: find the filter). The new page is heavy. On old, slow phones it loads so slowly that some visitors leave before they are recorded.

```mermaid
flowchart LR
    V["Version shown (coin flip)"] -->|heavier page| R["Visitor is recorded (FILTER: only these are analyzed)"]
    D["Old, slow phone"] --> R
    D --> P["Buys something"]
    V -->|effect we want| P
```

"Recorded" is a **collider**: the version and the phone both affect it. Looking only at recorded visitors links version to phone age, even though the coin flip did not.

**How much could this matter?** Try a what-if. Say 1,200 visitors are missing from B and they would have bought at only 2%, which is 24 purchases.

$$
\frac{2{,}134 + 24}{19{,}400 + 1{,}200} = \frac{2{,}158}{20{,}600} \approx 10.5\%
$$

The 1-point lift shrinks to about 0.5 points. The 2% is assumed, not observed. Missing buyers could push the answer either way, which is why the fix is to repair the recording and **rerun**. Trimming A down to 19,400 would not bring back B's lost visitors.

#### Step 2: Check the stopping rule

The plan said 14 days, but the test stopped at day 4. **Why it matters:** if the team stopped because the result looked good, that is peeking. Chance highs get frozen into the headline, and the reported p = 0.001 no longer means what it claims.

#### Step 3: Check the run length

Four days, Thursday to Sunday, include no Monday-to-Wednesday shoppers. The list actually sampled is not the population the team cares about. Run the planned length, in whole weeks.

Short tests also miss the **novelty effect**: people react to something *because it is new*, and the reaction fades as they get used to it. Here is what that can look like in a separate, longer button test:

| Week | 1 | 2 | 3 |
| --- | --- | --- | --- |
| Lift (points) | +2.0 | +1.0 | +0.2 |

**Why it matters:** the random comparison may be perfectly fair for week 1 and still be a poor guide to month 3. The reverse can also happen, with regular users stumbling over a change at first and adjusting later.

#### Step 4: Check for harm elsewhere

**Guardrail metrics** are measures, chosen before the test, that must not get meaningfully worse even if the main measure improves. Examples include refunds, crashes, page load time and unsubscribes.

- A refunds: $82 / 20{,}600 \approx 4.0$ per 1,000 visitors
- B refunds: $149 / 19{,}400 \approx 7.7$ per 1,000 visitors
- Rise: about 3.7 per 1,000, against a limit of 1

**Why per visitor, not per order?** Buyers are a group formed *after* assignment. The new page may change who buys, so comparing only buyers breaks the random comparison.

#### Step 5: Verdict

**Do not ship on this evidence.** The split is mismatched, the test stopped early, it covered only part of a week, and recorded refunds breached the limit. Fix the recording, investigate refunds, and rerun as planned.

#### The procedure in one picture

```mermaid
flowchart TD
    Z{"0. Version chosen by a random draw?"} -->|No| X["Treat as observational: hunt confounders"]
    Z -->|Yes| S{"1. Split matches the plan, within luck?"}
    S -->|No| Y["Stop: find the leak, fix, rerun"]
    S -->|Yes| T{"2. Stopped by a rule fixed in advance?"}
    T -->|No| W["Distrust the headline size and p-value"]
    T -->|Yes| U{"3. Full planned weeks, lift holding up?"}
    U -->|No| N["Lasting effect unknown: run longer"]
    U -->|Yes| G{"4. Guardrails within limits?"}
    G -->|No| H["Weigh the harm: a lift alone is not enough"]
    G -->|Yes| L["Now read the lift and its compatible range"]
```

If one check fails, still run the others. A rerun should fix every problem at once.

---

### Faded Example

A language app shows existing users a new home screen. The headline says: **"+3 points more users complete a lesson each week."**

- A computer randomly assigned users, planned 50/50: A has 5,030 and B has 4,970.
- The planned length was 21 days, and it ran exactly 21 days.
- The guardrail: unsubscribes may rise by at most 2 per 1,000 users. A had 60 and B had 65.

| Week | 1 | 2 | 3 |
| --- | --- | --- | --- |
| A: completed a lesson | 30% | 30% | 30% |
| B: completed a lesson | 36% | 33% | 30.5% |

> [!question] Fill in the blanks
>
> - **Step 0:** A computer assigned users at random. Pass.
> - **Step 1:** A's share is 50.3%. The luck margin is ______, so the split ______.
> - **Step 2:** It ran the planned 21 days. Pass.
> - **Step 3:** The weekly lifts are ______. This pattern suggests ______.
> - **Step 4:** The rise in unsubscribes per 1,000 is ______, so the guardrail ______.
> - **Verdict:** ______

> [!check]- Answer & Why
>
> - **Step 1:** $1/\sqrt{10{,}000} = 1$ point. The gap is 0.3 points, so the split **passes**. Unequal counts are normal, because coin flips rarely split exactly.
> - **Step 3:** The lifts are +6, +3 and +0.5. This suggests a **novelty effect**. Each group has about 5,000 users, for a margin of about 1.4 points, so the week 3 gap of 0.5 could easily be luck. The steady shrinking from a large first gap is what draws attention.
> - **Step 4:** A has about 11.9 per 1,000 and B about 13.1. The rise is about 1.2, so it is **within the limit**.
> - **Verdict:** The new screen plausibly raised lesson completion during the early weeks, but "+3 points" should not be promised going forward. It averages a fading effect. Run longer to see where the lift settles. A comparison among brand-new users, who never saw the old screen, would help if it is named before looking.

---

### Boundary Conditions & Failure Modes

**A passed split check is not a certificate.** Equal counts can hide trouble. Both sides might lose the same *number* of users but different *kinds*. A non-random method can also produce a perfect 50/50.

**The hand rule has limits.**

- It is built for 50/50 plans. For a 90/10 plan it is too forgiving, so use a formal check.
- Small tests can hide real leaks. A 51.5% share is unremarkable with 400 users and alarming with 40,000.
- Count the unit that was randomized. If stores were assigned, count stores, not customers.
- For rare outcomes such as crashes, $1/\sqrt{n}$ is far too wide and can hide real harm.

**A changing split can reverse a result.** Suppose B got 1% of visitors on Friday and 50% on Saturday:

| Day | A: buyers / visitors | B: buyers / visitors | Winner |
| --- | --- | --- | --- |
| Friday | 2,000 / 99,000 = 2.02% | 23 / 1,000 = 2.30% | B |
| Saturday | 500 / 50,000 = 1.00% | 600 / 50,000 = 1.20% | B |
| **Pooled** | 2,500 / 149,000 = **1.68%** | 623 / 51,000 = **1.22%** | **A** |

This is **Simpson's paradox**. A's visitors come mostly from Friday, a high-buying day, while B's come mostly from Saturday. Compare within each period, or use a common case mix. Check each period's split against the plan in force at the time.

**Other limits:**

- Stopping early to halt serious harm can be sensible. That does not make an early "win" trustworthy. Some methods are designed for repeated looks, but their rule must be set in advance.
- Two full weeks cannot reveal a fade that takes months.
- "No clear harm" is not "no harm." Check the compatible range for each guardrail.
- With many guardrails, some will look bad by luck. Name the important ones and their limits in advance.
- Spillovers between users can bias a test that passes all of these checks.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: two reports, one decision each  
> Both used a computer coin flip with a planned 50/50 split.
>
> **Report X:** "Banner lifts sign-ups by 8%." Planned and ran 14 days. A: 101,200 users, 5.0% signed up. B: 98,800 users, 5.4% signed up. No other measures reported.
>
> **Report Y:** "New video feed wins (p = 0.02)." Planned 28 days, stopped on day 9 when p first fell below 0.05. A: 8,040 users. B: 7,960 users. Users hitting a crash: A 40, B 72. The preset limit was a rise of 1 per 1,000 users.
>
> For each, do you believe the claim? Show your checks.

> [!check]- Answer & Why  
> **Report X: not yet.**
>
> - A's share is 50.6%. The margin is $1/\sqrt{200{,}000} \approx 0.22$ points, so the 0.6-point gap is nearly 3 margins. This is a sample ratio mismatch, even though the counts *look* close.
> - The stopping rule and whole weeks are fine, but they cannot rescue damaged groups.
> - No guardrails are reported, so harm is unknown.
> - "8%" is a relative change. The absolute lift is only 0.4 points.
>
> **Report Y: no.**
>
> - A's share is 50.25% with a margin of about 0.8 points, so the split passes.
> - It stopped at the first good-looking result, which is optional stopping.
> - Nine days is far short of the plan and leaves novelty untested.
> - Crashes went from about 5.0 to 9.0 per 1,000, a rise of 4 against a limit of 1. Fix the crashes before any rerun.

> [!question] Transfer: a new setting  
> A bakery chain announces: "A/B test proves digital menu boards raise pastry sales 12%." Managers of 20 stores volunteered to install them. The other 20 stores kept paper boards. The split is exactly 20 and 20, the test ran 8 full weeks as planned, and food waste (the guardrail) did not rise.
>
> Do you believe the boards caused the increase?

> [!check]- Answer & Why  
> **Not from this evidence.** It fails Step 0. Managers chose their own group, so this is self-selection wearing an A/B label.
>
> Keen managers might both volunteer for new boards *and* push pastries harder or run busier stores. That common cause could produce some or all of the 12%.
>
> The tidy 20/20 split tells you nothing here, because no coin flip produced it. A large number of customers would not help either. To test the boards, randomly assign which stores get them and analyze stores as assigned.

---

### Retention Anchors

**Decision trigger:** when you see "B beat A," first ask *who decided which version each unit got?*

**Then check the four S's before believing the lift:**

| Check | Question | Red flag |
| --- | --- | --- |
| **Split** | Do the counts match the plan, within luck? | Gap over 2 margins |
| **Stopping** | Was the end rule fixed in advance? | "We stopped once it was significant" |
| **Span** | Full planned weeks, with the lift holding? | A few days, or a fading lift |
| **Side effects** | Did preset guardrails stay within limits? | Harm, or nothing reported |

**Invariant:** random assignment protects only the comparison that is actually preserved, from the coin flip to the spreadsheet.

**Error traps:**

- "It's called an A/B test, so it was randomized." A label is not a method.
- "The counts are close enough." Judge the gap against $1/\sqrt{n}$, not by eye.
- "p < 0.05, so it's true." A p-value does not detect a broken split.
- "Millions of users, so bias washes out." More data shrinks noise, not bias.
- "The main number went up, so ship." Check what went down.

## True in the Trial, True for Us?

## True in the Trial, True for Us?

### Advance Organizer

You know why a fair coin is powerful. When chance decides who gets a treatment, it cuts every arrow *into* the treatment, so hidden traits balance on average. You also know how to ask how big an effect is and how sure we can be of it.

This unit adds a third question: **what, exactly, is that answer about?** A trial tests certain people, in certain conditions, with a certain amount of treatment, and counts a certain result. Headlines often change one of those four without saying so.

> [!question] Entry Prediction  
> After a heart attack, people who have many irregular extra heartbeats are more likely to die suddenly. A new drug reliably reduces those extra beats.
>
> Will people taking the drug die less often, more often, or about the same? Commit to an answer and one reason.

> [!check]- Answer & Why  
> In the large randomized test of this idea, people on the drugs died **more** often. "Extra beats predict death" is a fact about what we *observe*. It does not tell us what happens when we *intervene* to remove the beats. The first scene below shows the numbers.

### Intuition to Formalism (Concreteness Fading)

#### Scene 1: The heartbeats improved and the patients did not

The Cardiac Arrhythmia Suppression Trial (CAST, early report 1989) enrolled heart-attack survivors with extra beats. Two of the drugs it tested were encainide and flecainide. Patients whose extra beats the drug successfully reduced were then randomly assigned to the drug or to a placebo (a dummy pill). Over about 10 months:

| Group | Deaths | Patients | Share who died |
| --- | --- | --- | --- |
| Encainide or flecainide | 56 | 730 | 7.7% |
| Placebo | 22 | 725 | 3.0% |

That is 4.7 percentage points more deaths, or about one extra death for every 21 or 22 people treated.

The extra beats were a **stand-in** for what patients cared about, which was staying alive. The drugs improved the stand-in and worsened the real thing.

```mermaid
flowchart LR
  H["Damaged heart"] --> B["Extra beats (stand-in)"]
  H --> D["Death (what matters)"]
  X["Drug"] -->|"reduces"| B
  X -->|"raises by another route"| D
```

In this sketch, a damaged heart is a common cause of both extra beats and death. So the beats can *warn* of death even if removing them does nothing to prevent it. The drug also has its own route to death. The leading explanation is that these drugs can trigger fatal heart rhythms [Inference: the trial measured the deaths, while the exact route inside the body is an interpretation].

#### Scene 2: The drug that left the trial

A different trial, RALES (1999), tested a drug called spironolactone in people with severe heart failure (a badly weakened heart pump). It counted deaths, so no stand-in was involved. Over about two years, 46% died on placebo and 35% on the drug. That is a large benefit.

The drug has a known danger: it can push potassium in the blood to harmful levels, especially when the kidneys are weak. Researchers then looked at older heart-failure patients in Ontario, Canada, as prescribing spread after publication.

|  | Inside the trial | Everyday use afterward |
| --- | --- | --- |
| Who | Severe heart failure; clearly weak kidneys excluded | A broader, older group |
| Monitoring | Potassium checked on a set schedule | Often less closely checked [Inference] |
| Amount | Low dose, adjusted under trial rules | Not held to trial rules |
| Hospital stays for high potassium, per 1,000 patients | Serious cases were uncommon | Rose from 2.4 (1994) to 11.0 (2001) |

The Ontario figures compare before with after. No coin was flipped, so they are strong warning evidence rather than proof on their own. They also do not show that RALES was wrong. They suggest that its favorable balance of benefit and harm **depended on who took the drug and how they were looked after**.

#### Scene 3: How the average can change (worked example)

These numbers are invented to show the arithmetic. A trial splits its patients into two slices (strata) by kidney health.

| Slice | Deaths per 1,000 without drug | Deaths per 1,000 with drug | Change |
| --- | --- | --- | --- |
| Healthy kidneys | 200 | 150 | 50 fewer |
| Weak kidneys | 300 | 340 | 40 more |

The average effect is a weighted average of the two changes, weighted by how many people fall in each slice. Write "fewer deaths" as a negative number.

**Step 1. Trial mix: 90% healthy, 10% weak.** We use these weights because they describe who was enrolled.

$$
0.9\times(-50) + 0.1\times(+40) = -41 \text{ per } 1{,}000
$$

**Step 2. Your clinic: 40% healthy, 60% weak.** The slice effects stay, and only the weights change.

$$
0.4\times(-50) + 0.6\times(+40) = +4 \text{ per } 1{,}000
$$

**Step 3. Interpret.** The same drug saves lives on average in the trial mix and slightly costs lives on average in your clinic.

This calculation assumes each slice behaves in your clinic as it did in the trial. It also needs the trial to have *included* weak-kidney patients. If it excluded them, the second row would be blank, and no arithmetic could fill it.

> [!question] Faded step: your turn  
> A third clinic has 70% healthy kidneys and 30% weak. What is the average change per 1,000? Then find the share of weak-kidney patients at which the average benefit becomes zero.

> [!check]- Answer & Why  
> Average: $0.7\times(-50) + 0.3\times(+40) = -35 + 12 = -23$, so 23 fewer deaths per 1,000.
>
> For the zero point, let $w$ be the weak-kidney share: $-50(1-w) + 40w = 0$, so $90w = 50$ and $w \approx 0.56$. Above about 56% weak kidneys, the drug does net harm in this invented example. The drug did not change between clinics. The **mix of people** did.
>
> Even where the average is a benefit, the weak-kidney patients are still harmed as a group. An average can hide that.

#### The rule, without the story

- **External validity** is whether a result found in one study also holds for the people, place, and treatment you want to apply it to.
- A **surrogate outcome** (or proxy) is a measure that stands in for the outcome people care about, usually because it shows up sooner or is easier to count.

Before accepting a headline, fill in four boxes.

| Box | Ask of the trial | Ask of the headline |
| --- | --- | --- |
| **Population** (which people) | Who got in, and who was kept out? | Does it name people who were never tested? |
| **Setting** (surrounding conditions) | Where, when, and with how much support? | Would those conditions exist here? |
| **Dose** (how much, how often, how long) | What exactly was given? | Does it assume more, less, or longer? |
| **Outcome** (what was counted) | What was actually measured? | Did a stand-in turn into the real thing? |

**The invariant:** a trial directly supports a claim about *its* population, setting, dose, and outcome. Every step beyond that needs its own reason.

### First-Principles Mechanism & Misconceptions

#### Why the coin does not carry the result everywhere

The coin makes the two groups *inside the trial* alike on average. It does not make the trial's participants alike to *your* people.

```mermaid
flowchart LR
  C["Coin flip"] --> T["Treatment"]
  T --> Y["Outcome"]
  K["Kidney health, age, care received"] -->|"also affect"| Y
  K -.->|"can change how strongly T acts"| Y
```

No arrow runs from those traits into treatment, so the comparison is fair. The traits can still change how strongly the treatment acts. (The dashed arrow is a teaching note about that, not a separate cause.) Balance between groups cannot remove this, because both groups came from the same enrolled pool.

#### Misconception 1: "A randomized result applies to everyone everywhere"

> [!question] Predict  
> A trial with 100,000 healthy adults aged 20 to 40 finds a clear benefit, with p well below 0.05. How much does this tell you about 85-year-olds?

> [!check]- Answer & Why  
> **Refute:** Very little directly. The large size shrinks the luck margin around the effect *for people like those enrolled*. A small p-value says the result would be surprising if the treatment did nothing in this trial. Neither one observes a single 85-year-old. A small p-value also does not make even the original claim certain.
>
> **Repair:** Say "shown in adults aged 20 to 40." Applying it to older people requires a further argument, such as knowledge of how the treatment works or, better, a trial that includes them.

The opposite error is also possible. A difference between populations does not prove the effect vanishes. It means you must ask whether the difference plausibly **changes how the treatment works**. Eye color probably would not matter for this kidney drug, while kidney health clearly would.

Individuals differ too. Even within the tested group, an average benefit does not show that every person benefited.

#### Misconception 2: "Improving the proxy means improving what it stands for"

> [!question] Predict  
> Across many patients, those with better scores on marker M live longer. A pill improves M. Must the pill lengthen life?

> [!check]- Answer & Why  
> **Refute:** No. The link between M and survival is an association. M could be a side signal of some deeper illness, like a warning light. The pill could also harm through a route that bypasses M, as in CAST.
>
> **Repair:** Say "the pill improved M." To claim longer life, you need evidence that counts survival, or strong repeated evidence that changing M *with this kind of treatment* changes survival.

Stand-ins are not useless. Many randomized trials show that lowering high blood pressure with several kinds of medicine also reduces strokes, so that stand-in has earned considerable trust. The trust comes from trials that counted strokes, not from the association alone, and it does not pass automatically to every new treatment.

#### When you cannot, or should not, run the experiment

Experiments have **ethical and practical limits**.

| Limit | Example | What it means |
| --- | --- | --- |
| Harm | Assigning teenagers to smoke | Unethical, however informative |
| Withholding known help | Denying a proven treatment to form a control group | Usually unethical |
| Rare events | A harm striking 1 in 10,000, with 1,000 people treated | About 0.1 cases expected, so usually none appear |
| Long delays | Childhood diet and illness at age 70 | Costly, with much dropout |
| No way to assign | A person's birth year | No coin can set it |

So "there is no randomized trial" does **not** mean "there is no causal effect." The case that smoking causes lung cancer was built without randomly assigning people to smoke. It also does not license believing any association. It means the claim must survive the rivals you know: confounding, reverse causation, selection, and chance.

### Contrasting Cases

| Study | What it supports | Headline | Verdict |
| --- | --- | --- | --- |
| **A.** A/B test: a new button raises clicks among phone users during one week | More clicks, phone users, that week | "New button will raise yearly revenue" | **Stretches** outcome (clicks to money), population, and time |
| **B.** Trial: 8 weeks of a sleep program in university students improves self-rated sleep | Better self-ratings, students, 8 weeks | "Program cures insomnia in retirees" | **Stretches** population, duration, and outcome (rating to cure) |
| **C.** Trial in adults with high blood pressure counts strokes over 5 years on a set dose | Fewer strokes, such adults, that dose and period | "In adults like those tested, this dose reduced strokes over 5 years" | **Non-example:** stays inside the four boxes |
| **D.** The same trial as C | Same as C | "Doubling the dose will prevent twice as many strokes" | **Stretches** dose: an untested amount, and benefit and harm need not grow in step |

Notice that A can be a perfectly run experiment. Its flaw is in the sentence written afterward.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Explain why random assignment can give a fair comparison and still fail to tell you what will happen in your town.

> [!check]- Answer & Why  
> Chance balances traits, on average, **between the groups inside the study**. It does not choose which people, setting, or dose are in the study. If traits that change the effect are distributed differently in your town, the average effect there can differ, or even reverse.

> [!question] 2. Discrimination  
> Which box is stretched most clearly in each?  
> (a) A drug lowers cholesterol; the headline says it prevents heart attacks.  
> (b) A tutoring trial with daily one-to-one sessions works; a district plans weekly sessions for groups of 30.

> [!check]- Answer & Why  
> (a) **Outcome.** Cholesterol is a stand-in and heart attacks are the target. Some cholesterol treatments have been shown to prevent heart attacks, but this study, as described, did not count them.
>
> (b) **Dose**, and also **setting**. Both the frequency and the form of teaching changed, so the district is planning something that was never tested.

> [!question] 3. Novel transfer  
> A report says: "In a randomized test on desktop visitors during a holiday sale, the new page raised 'add to cart' clicks from 100 to 120 per 1,000. It will boost sales 20% for all customers." Judge it. State the supported claim and name the gaps.

> [!check]- Answer & Why  
> **Supported:** for desktop visitors during that sale, the new page raised add-to-cart clicks by 20 per 1,000, a 2 percentage-point or 20% relative increase (assuming the test was run properly and the gap exceeds the luck margin).
>
> **Gaps:** clicks are a stand-in for completed sales; phone users were not tested; holiday shoppers may behave differently; a new page may draw clicks partly because it is new.
>
> **Next step:** test across device types in ordinary weeks and count completed purchases, with refunds watched as a guardrail.

> [!question] 4. Spiral link: Two Million Replies, Wrong Winner  
> In 1936, the *Literary Digest* gathered over two million replies and still picked the wrong presidential winner. What warning does this carry for a huge trial of volunteers, and where does the comparison break?

> [!check]- Answer & Why  
> **Warning:** more people shrink random error but do not turn the wrong group into the right one. A huge volunteer trial can give a very precise answer about volunteers.
>
> **Where it breaks:** the poll tried to estimate a *share in a population* from a lopsided set of replies. A randomized trial still has a fair *comparison* among its volunteers. The open question is whether that effect carries to non-volunteers, which depends on whether they differ in ways that change the effect.

> [!question] 5. Limits of experiments  
> Someone says, "Nobody has randomized people to breathe heavily polluted air for 20 years, so we know nothing about whether it harms them." Respond.

> [!check]- Answer & Why  
> Such a trial would be unethical and impractical, but its absence is not evidence of safety. We can still study observed exposure, compare within slices, check timing, and look for rival explanations. Shorter or indirect studies can add pieces, though each has its own limits of dose, duration, or outcome. The conclusion should match the strength of that combined evidence.

### Retention Anchors

**Primitives**

- Four boxes: **population, setting, dose, outcome**.
- **External validity:** does the result carry to the case you care about?
- **Surrogate outcome:** a stand-in for what people actually care about.
- **Experimental limits:** some questions are unethical or impractical to randomize.

**Causal edges**

- Coin → treatment assignment → fair comparison *within* the study.
- Traits that change the effect + a different mix of people → a different average effect.
- Treatment → proxy does not establish treatment → real outcome.

**Refuted**

- "Randomized means universal." The trial tested particular people under particular conditions.
- "Better proxy means better outcome." Count the outcome, or show that the link holds under this kind of treatment.
- "Bigger sample or smaller p fixes it." Neither adds people, doses, or outcomes that were never studied.

**One sentence to carry:** *"This shows that [dose] changed [outcome] in [population] under [setting]; anything beyond that needs another reason."*

## Chapter 7 Synthesis: Randomized Trials and A/B Tests: Why They Work, Where They Break

### Cross-Unit Mental Model Map

Solid arrows are causes or the flow of information. Dotted arrows show where a safeguard or check acts. No arrow runs from traits into the assigned group, because the coin removed it.

```mermaid
flowchart TD
    C["Coin flip"] --> G["Assigned group"]
    T["Traits, recorded or not"] --> D["What people actually do"]
    T --> O["Real outcome"]
    G --> D
    G --> K["Who knows the group"]
    K --> D
    D --> O
    O --> M["Recorded outcome"]
    K --> M
    G --> P["Shared supply or contact"]
    P --> N["Other group's outcome"]
    N --> M
    M --> A["Comparison in the spreadsheet"]
    A --> I["Claim about the people tested"]
    I --> E["Claim about your case"]

    BL["Blinding"] -.->|"hides group"| K
    CL["Cluster flip"] -.->|"limits leak"| P
    ITT["As-assigned analysis"] -.->|"keeps coin groups"| A
    S4["Split, stopping, span, side effects"] -.->|"audits"| A
    BOX["Population, setting, dose, outcome"] -.->|"limits"| E
```

**Read it as a chain.** The coin gives you a fair start. Each later step can break the fairness or narrow what the result means.

### Side-by-Side Discrimination Table

| Confusable pair (A / B) | Use A when | Use B when | Failure if you mix them up |
| --- | --- | --- | --- |
| Random **assignment** / random **sample** | Asking if the treatment caused the gap | Asking if the people studied represent a larger group | A fair test on volunteers gets sold as true for everyone |
| **Noise** / **bias** | Luck could move the result either way | The design pushes the result systematically | You add more users and get a very precise wrong answer |
| **Placebo effect** / **biased scoring** | Belief changes what really happens | Knowledge changes what gets written down | You add a fake pill but let a hopeful scorer know the groups |
| **Non-compliance** / **missing outcomes** | People did not do what was assigned | You do not know what happened to them | You think keeping a name in its group restores lost data |
| **As-assigned** / **as-behaved** comparison | Estimating the effect of the offer | Only describing people who did something, without a causal claim | Motivation gets credited to the treatment |
| **Non-compliance** / **spillover** | A person skips or swaps their own treatment | One person's treatment changes another's outcome | You fix the analysis when the design needed cluster flips |
| **Individual** / **cluster** flip | Units do not noticeably affect each other | Units share supply or contact | Leaks bias the gap, or too few clusters leave it very noisy |
| **Stopping** / **span** | Asking if the end rule was set in advance | Asking if the test covered the planned cycle and the lift held | A planned but too short test passes unnoticed |
| **Surrogate** / **guardrail** | A stand-in for the goal you care about | A watch for harm you must not cause | A rise in clicks hides a rise in refunds |
| **Internal fairness** / **external validity** | Asking if the result is right for this study | Asking if it carries to another case | "Randomized" gets read as "universal" |

### Interleaved Practice Set

Write your answer before opening each one.

> [!question] Problem 1: The reminder that "adds 8 points"  
> A coin splits 2,000 learners into two groups of 1,000. One group is offered daily study reminders. Only 400 of them switch the reminders on. Everyone takes the same machine-scored quiz at the end.
>
> - All learners offered reminders average 72.
> - The 400 who switched them on average 78.
> - The group with no offer averages 70.
>
> A manager says, "Reminders add 8 points." Compute the fair comparison. Then work out the average for the 600 who did not switch reminders on, and say what it suggests.

> [!check]- Answer & Why  
> **Fair comparison:** 72 − 70 = **2 points**. This is the effect of being *offered* reminders, assuming the gap is more than luck.
>
> **The other 600:** total points for the offered group are 1,000 × 72 = 72,000. The 400 account for 400 × 78 = 31,200. That leaves 40,800 ÷ 600 = **68**.
>
> **What it suggests:** the 600 score below the no-offer group, and the 400 score well above it. A likely reason is that switching reminders on sorted people by motivation or habits. The "8 points" compares a self-picked slice with a whole coin-made group.
>
> **What is fine here:** machine scoring removes the hopeful scorer, and everyone has an outcome.

> [!question] Problem 2: The faster delivery feature  
> A delivery app flips a coin for each of 20,000 customers. "Priority" customers go to the front of the driver queue. The counts are 10,050 priority and 9,950 standard, as planned at 50/50. Priority waits average 22 minutes and standard waits 30. The report says p < 0.001 and concludes, "Launch to everyone and cut waits by 8 minutes."
>
> Check the split. Then decide whether the conclusion holds, and design a better test.

> [!check]- Answer & Why  
> **Split:** 1/√20,000 is about 0.7 percentage points. The priority share is 50.25%, only 0.25 points from plan. The split passes.
>
> **Conclusion:** it does not hold. Both groups draw on the **same drivers**. Moving priority customers forward pushes standard customers back. If everyone has priority, nobody is ahead of anybody.
>
> **Better test:** flip whole areas or area-by-time blocks, chosen so drivers rarely cross between the two conditions. Compare waits for *all* customers in each block. Expect more noise, because the number of clusters is now what limits you.
>
> **Lesson:** a clean split and a tiny p-value do not detect spillover.

> [!question] Problem 3: The knee patch  
> A coin assigns patients to a new pain patch or to nothing. A nurse who knows each group asks, "How is your knee today?" and writes down a score. In the patch group 25% quit, many because of skin irritation. In the other group 5% quit. The analysis drops all quitters and reports less pain with the patch.
>
> Name three separate faults. For each, give the repair.

> [!check]- Answer & Why
>
| Fault | Why it matters | Repair |
| --- | --- | --- |
| No placebo | Believing you are treated can change the pain felt | Give a fake patch that looks the same |
| Scorer knows the group | Questions or recording may lean toward the patch | Hide group from the nurse and patient; use a fixed script |
| Quitters dropped, unevenly | The remaining groups are no longer the coin's groups | Analyze as assigned, and keep measuring pain in those who stop the patch |
>
> **Also:** skin irritation is a harm, so report it as a preset side-effect measure. It may also reveal who has the real patch, so check whether blinding held.
>
> **Trap:** "analyze as assigned" cannot help with patients whose pain was never recorded. The direction of that error is unknown without more information.

> [!question] Problem 4: The flashcard purchase  
> A two-week coin-flip trial among volunteer university students found that a new app raised *cards reviewed per day* by 40%. A school wants to buy it to raise end-of-year exam grades for 10-year-olds.
>
> Write the one honest sentence the trial supports. Then say which of the four boxes differ.

> [!check]- Answer & Why  
> **Honest sentence:** "This shows that offering the app for two weeks raised daily cards reviewed among volunteer university students in that study; anything beyond that needs another reason."
>
| Box | Trial | School's case |
| --- | --- | --- |
| Population | Volunteer university students | 10-year-olds |
| Setting | University study, as run | School use |
| Dose | Two weeks | A school year |
| Outcome | Cards reviewed | Exam grades |
>
> Cards reviewed is a **surrogate**. More reviews might mean faster, shallower tapping. Volunteering does not spoil the coin-flip comparison, but it limits who the result describes.

### Novel Transfer Challenge

> [!question] The mosquito repeller  
> A company tests a plug-in mosquito repeller on a crowded street block where homes share walls.
>
> - A coin assigns 2,000 homes: 1,000 get a repeller and 1,000 get nothing.
> - Residents count their own bites in a diary.
> - The plan was 8 weeks. The company stopped at 2 weeks because "the result was already significant."
> - Usable diaries came from 960 repeller homes and 700 other homes.
> - Repeller homes reported 6 bites a week and other homes 10.
> - No side effects are mentioned.
>
> The headline says, "Our repeller cuts dengue risk by 40%. Every city should buy it."
>
> 1. Check the split in the analyzed data.
> 2. Find as many separate threats as you can. Say which direction each pushes, if you can know it.
> 3. Redesign the study.
> 4. Rewrite the headline honestly.

> [!check]- Answer & Why  
> **1. Split.** There are 1,660 usable diaries. The repeller share is 960 ÷ 1,660 ≈ 57.8%, so the gap from 50% is about 7.8 points. The margin 1/√1,660 is about 2.5 points, and two margins are about 4.9. The split **fails**. The coin may have worked, but 30% of the comparison homes vanished against 4% of repeller homes.
>
> **2. Threats**
>
| Threat | Direction |
| --- | --- |
| Uneven missing diaries | Unknown: it depends on which homes stopped reporting |
| No dummy device, self-counted bites | Likely favors the repeller, through expectation and hopeful counting |
| Mosquitoes driven next door | Comparison homes get more bites, so the gap is inflated |
| Stopping on significance | Raises the chance of a false alarm and tends to exaggerate the lift |
| Two of eight weeks | Unknown whether the effect lasts or survives other weather |
| Bites stand in for dengue | A 40% drop in bites does not establish a 40% drop in illness |
| No side effects reported | Unknown harm: silence is not evidence of safety |
| One crowded block | Other housing, seasons and mosquito types may respond differently |
>
> If the device *killed* mosquitoes, neighbors would benefit too, and the gap would likely **shrink**. You need the mechanism to guess a spillover's direction.
>
> **3. Redesign**
>
> - Flip many well-separated blocks, not single homes.
> - Give comparison blocks identical dummy devices, hidden from residents and data collectors.
> - Measure mosquitoes with traps counted by people who do not know the group.
> - Fix the end date in advance and cover the planned season.
> - Analyze everyone as assigned and follow up missing homes.
> - Preset the side effects to watch.
> - To claim anything about dengue, count dengue cases, likely in a much larger study.
>
> **4. Honest headline:** "In a two-week test on one block, repeller homes recorded fewer bites; flaws prevent saying the repeller caused this."

**Carry forward:** ask who decided the groups, what happened after the flip, and how far the result can travel.


# Natural Experiments: Borrowing the World's Coin Flips

## Lottery Winners: When the World Flips the Coin

## Lottery Winners: When the World Flips the Coin

### Advance Organizer

In ch07.it01 you let a coin choose who got the treatment, which cuts every arrow *into* the treatment, so hidden traits balance out on average.

Often you can't flip that coin. You can't hand strangers fortunes to study money and health, or force families to drink dirty water. But sometimes the world has already done the sorting in a coin-like way, and a careful observer can borrow it.

| How people got sorted | What you can do |
| --- | --- |
| They chose, or someone chose for them | Hold measured confounders fixed, and worry about the rest |
| **Something coin-like sorted them, and you only watched** | **Compare them almost as you would an experiment (this unit)** |
| You flipped the coin | Run a randomized experiment |

The problem this unit solves is telling a real borrowed coin from a fake one.

> [!question] Entry Prediction  
> A town raffle draws its winners at random. A year later:
>
|  | People | In good health |
| --- | --- | --- |
| Won | 600 | 360 (60%) |
| Did not win | 1,400 | 970 (about 69%) |
>
> The draw was honest. Does winning damage health? Commit to **yes**, **no**, or **I need to know something first**, and if it is the third, write down what.

> [!check]- Answer & Why  
> **You need to know something first:** did everyone have the same chance of winning? An honest draw picks among *tickets*. If some people bought more chances than others, then buyers helped decide their own odds, and that choice may be linked to their health.

### Intuition to Formalism (Concreteness Fading)

All numbers in the windfall and raffle examples are invented for teaching.

#### A broken study

A survey finds that 80% of people who received a large sum of money report good health, against 60% of those who did not. The headline says "Money buys health."

Two rivals are waiting. A **common cause**: a comfortable family may supply both the money (through inheritance) and the health. **Reverse causation**: healthy people can work more and so end up with more money. The people who got money were never sorted by anything like a coin.

#### Opening up the raffle

A **windfall** is sudden money, and a raffle hands out windfalls by draw. This raffle sold two things: a **single** ticket (wins 1 time in 10) and a **bundle** (wins 1 time in 2). Each person bought one or the other.

| Bought | Result | People | Good health a year later |
| --- | --- | --- | --- |
| Single | Won | 100 | 85 (85%) |
| Single | Lost | 900 | 720 (80%) |
| Bundle | Won | 500 | 275 (55%) |
| Bundle | Lost | 500 | 250 (50%) |
| **All** | **Won** | **600** | **360 (60%)** |
| **All** | **Lost** | **1,400** | **970 (about 69%)** |

Winners do **5 percentage points better** among single buyers and 5 points better among bundle buyers, yet about 9 points *worse* when everyone is pooled. This is **Simpson's paradox**.

The cause is unequal case mix. Most winners (500 of 600) are bundle buyers, who in this town were in worse health anyway. Most losers (900 of 1,400) are single buyers. Give both groups the same half-and-half mix and you get:

- Winners: $(85 + 55) \div 2 = 70\%$
- Losers: $(80 + 50) \div 2 = 65\%$

#### The causal sketch

```mermaid
flowchart TD
    C["Buyer's life circumstances"] --> T["Single or bundle"]
    C --> H["Health a year later"]
    T --> W["Winning"]
    D["The draw"] --> W
    W -->|"effect we want"| H
```

There is a back route from Winning to Health: Winning ← Ticket type ← Circumstances → Health. Comparing people **with the same ticket type** blocks it.

Now look at what is *missing*: no arrow runs from a person's circumstances into the draw. That missing arrow is the whole argument.

#### Naming the pieces

The **exposure** is the thing whose effect you are asking about (here, winning).

- A **natural experiment** is a study where a process the researcher did not run sorted people into exposed and unexposed in a coin-like way.
- **"As-if random" assignment** means that, among the people being compared, the chance of being exposed has nothing to do with anything else that affects the outcome.
- A **balance check on earlier traits** compares the groups on things that were already settled *before* the sorting. A coin flip should leave them looking alike.

A fair raffle is truly random among equal tickets. Other sorting processes are not literal draws, so "as-if random" is a claim that someone has to argue for.

#### The balance check in action

Suppose we also know who was in good health the year **before** the draw.

| Compared | Winners, before | Losers, before | Looks balanced? |
| --- | --- | --- | --- |
| Single buyers | 80% | 80% | Yes |
| Bundle buyers | 50% | 50% | Yes |
| Everyone pooled | 55% | about 69% | **No** |

The pooled groups differed by about 14 points before anyone had won anything. Winning cannot have caused that. (Real data would wiggle a little; these matches are tidier than life.)

#### The invariant rule

Ask these in order:

1. **What exactly did the sorting?**
2. **Who could choose or steer it?** Check the people exposed, officials, staff, and anyone who knew something about them.
3. **Among whom were the chances equal?** Compare only within those groups.
4. **Were the groups alike on earlier traits?**
5. **Who dropped out or was filtered out afterwards?**

Balance supports the case. It cannot rescue a sorting process that someone could steer.

#### Worked example: John Snow and London's water, 1854

Two companies piped water to many London homes. Lambeth had moved its intake upstream, away from the city's sewage. Southwark and Vauxhall still drew from the polluted stretch of the Thames. Snow counted cholera deaths over the first seven weeks of the 1854 epidemic.

**Step 1: Name the exposure and the sorter.** The exposure is which company's water reached a house. The sorter was the history of which pipe had been connected to it.  
*Why:* you cannot judge the coin until you know what the coin was.

**Step 2: Ask who could choose.** Snow argued that residents mostly had not chosen: connections were often made years earlier or by landlords, and many people did not know their supplier. The intake move also came after most of those connections.  
*Why:* people could hardly pick a pipe to suit a difference in water that did not yet exist.

**Step 3: Check balance.** Snow reported that in mixed districts the two companies served the same streets, rich and poor, large houses and small, with similar occupations.  
*Why:* this is evidence that wealth and neighborhood were not lined up with the water. It was a description, not a full table of measurements.

**Step 4: Compare rates.** The unit of observation is the **house**.

| Company | Houses | Cholera deaths | Deaths per 10,000 houses |
| --- | --- | --- | --- |
| Southwark and Vauxhall | 40,046 | 1,263 | about 315 |
| Lambeth | 26,107 | 98 | about 37 |

*Why:* the companies served different numbers of houses, so raw death counts would mislead.

**Step 5: Give a verdict with its limits.** The rate was about 8 times higher with the dirtier water, which is very hard to explain by chance or by modest imbalances. One limit: these totals cover *all* houses each company supplied, including areas outside the intermingled streets, where the as-if random argument is weaker.

#### Faded example: school places by draw

A popular school has 600 applicants for 300 places and offers them by random draw.

|  | Offered a place (300) | Not offered (300) |
| --- | --- | --- |
| Earlier average test score | 61 | 61 |
| Has a university-educated parent | 40% | 39% |
| Graduated | 240 | 210 |

Of the 300 offered, 200 attended (175 graduated) and 100 declined (65 graduated).

Steps 1 and 2 are done for you: the sorter is the draw, and applicants could choose to *apply* but could not steer *who was drawn*.

> [!question] Your turn: steps 3 to 5  
> Write out: (a) the balance verdict, (b) which two groups you compare and the gap in percentage points, (c) why comparing the 200 attenders with the non-offered is wrong.

> [!check]- Answer & Why  
> **(a)** Balanced. The test scores match, and a 1-point parent gap is well inside the luck margin for 300 people (about $1/\sqrt{300}$, roughly 6 points).
>
> **(b)** Compare **as assigned**: offered $240/300 = 80\%$ against not offered $210/300 = 70\%$, a gap of **10 percentage points**. This is the effect of being *offered* a place.
>
> **(c)** Attending was a choice. The attenders graduated at $175/200 = 87.5\%$, but they were filtered out of the offered group after the draw, perhaps for being more motivated. The non-offered group was never filtered that way, so the 17.5-point gap mixes school with self-selection.

### First-Principles Mechanism & Misconceptions

#### Why borrowing a coin works

A gap between two groups can come from the exposure, from other differences between the groups, or from luck. A coin-like sorter has no arrows coming into it from people's traits, so it removes **systematic** differences, including ones nobody measured. It does **not** remove luck, so you still need the luck margin.

Unlike in an experiment you run, you only **observed**. You did not watch the coin being flipped under your own rules, so you must argue that it really was one.

#### Misconception: "Any policy change or real-world event is a natural experiment"

> [!question] Predict  
> A city installs speed cameras on the 20 streets that had the most crashes last year. No resident volunteered. Is this a natural experiment? Decide, and say why.

> [!check]- Answer & Why  
> **No.** Residents could not choose, but **officials could**, and they chose using the very thing being measured.

**Refute.** Suppose camera streets averaged 12 crashes last year and other streets averaged 3. The balance check fails at once. Now suppose camera streets average 8 this year. A headline says "Cameras cut crashes from 12 to 8." But streets picked for an extreme year tend to fall back anyway: **regression to the mean**.

**Repair.** "Imposed from outside" is not the test. The test is whether **anyone** could steer exposure using information related to the outcome. If 40 streets had qualified equally and the city had drawn 20 names from a hat, comparing those two sets *would* be a natural experiment.

#### Three more traps

> [!question] Predict all three
>
> 1. The pooled raffle shows winning linked to *worse* health. Does that link show winning causes harm?
> 2. That pooled gap has $p < 0.05$. Is the harm claim now established?
> 3. The town is 100 times bigger, with the same proportions. Does the pooled gap disappear?

> [!check]- Answer & Why
>
> 1. **No. Correlation does not imply causation.** Here the link is negative while the within-ticket effect is positive.
> 2. **No.** A small p-value says a gap that large would be rare under shuffling if nothing were going on. It does not say *why* the groups differ. Confounding can produce tiny p-values.
> 3. **No. A larger sample does not remove bias.** The luck margin shrinks, leaving you very precise about the wrong number: still about $-9$ points.

#### Boundary conditions

| Design | What protects you | What can still break it |
| --- | --- | --- |
| Randomized experiment | Your own coin | Differential dropout, non-compliance handled wrongly, filtering after assignment, spillover |
| Natural experiment | Someone else's coin, which you must defend | All of the above, plus secret steering of the coin |
| Statistical adjustment (reports say "controlled for", often using a tool called *regression*) | Holding **measured** confounders fixed | Unmeasured confounders, holding a mediator fixed, selecting on a collider |

Balance checks have limits too:

- **Passing is not proof.** Unmeasured traits may differ.
- **Small groups hide gaps.** With 100 people, the luck margin is about 10 points.
- **One odd row can be luck.** Check 20 independent traits at the 0.05 threshold, and the chance of at least one false alarm is $1 - 0.95^{20}$, about 64%.
- **Use only earlier traits.** Something measured afterwards may have been changed by the exposure.

A clean result also has limited **external validity**. A raffle tells you about people who buy tickets, at those prize sizes. A large enough inheritance for a non-gambler may act differently. Real lottery researchers face this: a study of Swedish lottery players, comparing people with similar ticket holdings, found little clear effect of the extra wealth on adult death rates. That does not show that money never matters for health.

### Contrasting Cases

| Case | Who could steer? | Verdict |
| --- | --- | --- |
| Raffle winners vs losers **with the same ticket type** | No one, if the draw is honest | **Natural experiment** (a literal draw) |
| Snow's intermingled households | Residents rarely chose, and not on the basis of the later water difference | **Plausible natural experiment** (argued, not drawn) |
| Emergency arrivals get new care on odd-numbered dates and old care on even ones | Patients can hardly time an emergency; check that staff cannot shift records | **Plausible**, pending balance and staff checks |
| *Non-example:* booked patients get new care on odd-numbered dates | Staff and patients can pick the date | **Not as-if random** |
| *Non-example:* a new government savings account, joiners vs non-joiners | Each person chose to join | **Not a natural experiment**, despite being a new policy |

The third and fourth rows use the same odd/even rule. What changes the verdict is whether anyone can see it coming **and act on it**.

### Exit Check (Unassisted Production)

Write each answer before opening it.

> [!question] 1. Mechanism recall  
> Without looking up, explain why a fair draw lets you read a gap as a causal effect. Include *among whom* and one thing the draw does not remove.

> [!check]- Answer & Why  
> A good answer says: among people with equal chances, nothing about them influences who is drawn, so the groups match on average on measured and unmeasured traits. A remaining gap is therefore the effect of the exposure **plus luck**. The draw does not remove noise, and it does not protect against filtering afterwards.

> [!question] 2. Discrimination  
> Which is the strongest natural experiment? Give a reason for rejecting each of the other two.
>
> - (a) Towns that voted to add fluoride to water, compared with towns that voted not to
> - (b) Families on one waiting list, given new apartments by computer draw, compared with those not drawn
> - (c) Schools whose principals banned phones, compared with schools whose principals did not

> [!check]- Answer & Why  
> **(b).** Neither families nor officials control the draw. In (a), voters chose, and towns that vote yes may differ in income or dental care. In (c), principals chose, perhaps *because* their schools already had problems.

> [!question] 3. Novel transfer  
> "Renovation slashes asthma: 70 asthma visits per 1,000 tenants in renovated buildings against 130 elsewhere. 50,000 tenants, $p < 0.001$." Landlords applied for the renovation money. Before the program, 15% of the applying buildings had damp complaints, against 35% of the others.
>
> Write: your verdict, the likely direction of bias, the absolute and relative differences, and a better design.

> [!check]- Answer & Why  
> **Verdict:** the causal claim is not established. Landlords chose, and the groups already differed in damp, which can plausibly affect asthma.
>
> **Direction:** likely **inflates** the benefit, since renovated buildings started out drier. It might account for part or all of the gap.
>
> **Differences:** $130 - 70 = 60$ fewer visits per 1,000 (6 percentage points if each visit is a different tenant), or about 46% lower.
>
> **Why size and p do not help:** they address luck, not who chose.
>
> **Better design:** draw by lot among eligible applicants, check balance, and compare as assigned.

> [!question] 4. Spiral link  
> "90% of raffle winners say they are happy. Winning makes people happy." Using ch01.it03 ("compared to what?") and ch07.it01 (cutting arrows), say what is missing and what comparison you would run.

> [!check]- Answer & Why  
> There is **no comparison group**. Losers might be 88% happy, which would leave a gap of only 2 points. Compare winners with losers **holding the same number of chances**. Within that group, the draw leaves no arrow from a person's traits into winning. You did not flip it yourself, so also check earlier happiness and who failed to answer the follow-up. If unhappy losers stop replying, the comparison is filtered.

### Retention Anchors

**Primitives**

- **Natural experiment:** a coin-like sorting you did not run.
- **As-if random:** exposure chances are unrelated to anything else affecting the outcome.
- **Balance check:** were the groups alike on traits fixed beforehand?

**Causal edges**

- Draw → exposure → outcome: the route you want.
- Traits → chooser → exposure, with traits → outcome: the route that breaks the claim.
- Ticket type → winning: compare within ticket type.

**The two questions:** Who could choose? Did the groups look alike beforehand?

**Refuted**

- "A new policy is a natural experiment." Not if someone could steer it.
- "Correlation shows causation." It can even point the wrong way.
- "$p < 0.05$ means the claim is true." It does not test who chose.
- "Big samples fix bias." They only shrink luck.
- "Balanced on what we measured means balanced on everything." It does not.

## Just Over the Line: Cutoff Comparisons

## Just Over the Line: Cutoff Comparisons

### Advance Organizer

In *Lottery Winners*, a lottery handed out a treatment. That gave us a **natural experiment**: nobody designed a study, but the assignment was **as-if random**, meaning it behaved much like a coin flip.

Most programs don't use lotteries. They use a line: a scholarship for scores of 70 or more, extra help for scores below 40. That line is called a **cutoff**.

This unit answers one question: **when can a cutoff stand in for a coin flip, and who does the answer apply to?**

> [!question] Entry Prediction  
> A national exam awards a scholarship to everyone scoring 70 or more out of 100. A headline says: **"Winners graduate from college at 80%, others at 50%. Scholarship lifts graduation by 30 points!"**
>
> Is the scholarship's effect about 30 points, probably much less, or probably much more? Commit to one, and give a reason.

> [!check]- Answer & Why  
> **Probably much less.** Students who score higher tend to be better prepared, and better-prepared students are more likely to graduate *with or without* money. Preparation is a confounder: it affects both who gets the scholarship and who graduates. The 30-point gap mixes the scholarship's effect with that head start. The headline alone cannot say how much belongs to each.

### Intuition to Formalism (Concreteness Fading)

#### Start with a height bar

A ride admits children who reach a bar. One child clears it by a finger's width. Another falls short by a finger's width. A third towers over it, and a fourth is far below.

The first two children are nearly alike, yet one rides and one doesn't. The tall and short children differ in many ways besides riding, such as age.

<!-- tapestry-visual:start id=ch08.it02.v1 -->
![Two children of almost equal height at a ride's height bar, one let on and one kept waiting, with a much taller child and a much shorter child standing far away.](Attachments/ch08_it02_v1.webp)
*The rule splits near-twins. Compare them, not the far-apart children.*
<!-- tapestry-visual:end id=ch08.it02.v1 -->

**How the picture maps:** the height bar is the cutoff score. "Just over" and "Just under" are students scoring 70 and 69. The far-off children are the top and bottom scorers.

**Where it breaks:** an exam score contains much more luck than a child's height. Also, the method compares *groups* near the line, not one pair, because one person's effect is never directly seen.

#### Now the scores

Here are invented numbers for the scholarship exam.

| Score band | Scholarship? | Students | Graduated | Graduation rate |
| --- | --- | --- | --- | --- |
| 0–63 | No | 20,000 | 9,550 | about 48% |
| 64–66 | No | 2,500 | 1,450 | 58% |
| 67–69 | No | 2,500 | 1,500 | **60%** |
| **— cutoff: 70 —** |  |  |  |  |
| 70–72 | Yes | 2,500 | 1,650 | **66%** |
| 73–75 | Yes | 2,500 | 1,700 | 68% |
| 76–100 | Yes | 7,500 | 6,650 | about 89% |

#### Worked Example: from headline to judgment

**Step 1: Test the headline's comparison.** All winners: 10,000 of 12,500 graduated (80%). All others: 12,500 of 25,000 (50%).  
*Why it fails:* the two groups differ hugely in exam score, and so in preparation. They would not have matched anyway.

**Step 2: Find the rule and ask who could bend it.** The exam is machine-scored, with no appeals or retakes.  
*Why it matters:* nobody can choose to land on 70 instead of 69.

**Step 3: Compare only the neighbors.** 67–69 graduated at 60%, and 70–72 at 66%. The gap is 6 percentage points.  
*Why it is fairer:* these students have very similar scores. One lucky guess or one headache could have moved a student across.

**Step 4: Allow for the gentle climb.** Away from the line, each 3-point band adds about 2 points of graduation (58 to 60, and 66 to 68). Across the line it adds 6.  
*Why it matters:* about 2 of the 6 would be expected from slightly higher scores alone. That leaves a jump of **about 4 points**.

**Step 5: Check the noise.** With 2,500 students, each percentage has a luck margin of about $1/\sqrt{2500}$, or 2 points. A gap between two percentages wobbles somewhat more than that.  
*Why it matters:* read the result as "a few points", not "exactly 4".

**Step 6: Say who it is about.** For students scoring near 70, the scholarship appears to raise graduation by a few points.

#### The rule underneath

This is a **cutoff comparison**, formally called **regression discontinuity**. "Discontinuity" means a sudden break. "Regression" names a family of statistical tools you don't need here, and it is not the same thing as regression to the mean.

$$
\text{effect near the line} \approx \text{jump in the outcome at the cutoff}
$$

A simple first estimate is the rate just above minus the rate just below, then corrected for any gentle climb. Researchers use finer tools for that correction, but the logic is the same. A classic early example is Thistlethwaite and Campbell's 1960 study of students on either side of a merit-award score.

### First-Principles Mechanism & Misconceptions

#### Why the line works

A score is **skill plus luck**. Far apart, skill differs a lot. Very close to the line, skill is nearly the same on average, and luck largely decides the side.

```mermaid
flowchart LR
    Prep["Preparation"] --> Score["Exam score"]
    Luck["Exam-day luck"] --> Score
    Score -->|"rule: 70 or more"| Schol["Scholarship"]
    Schol -->|"effect we want"| Grad["Graduation"]
    Prep --> Grad
    Push["Families who appeal"] -.->|"only if gaming is possible"| Score
    Push -.-> Grad
```

Follow the solid arrows. Preparation reaches the scholarship **only through the score**, because the rule looks at nothing else. Comparing students with nearly the same score therefore holds that path almost fixed.

Preparation changes gradually from score to score. The scholarship switches all at once at 70. A sudden jump right there is hard to blame on something gradual.

#### Gaming the cutoff

**Gaming the cutoff** means that people can push themselves, or be pushed, across the line with fairly precise control. This is the dashed path in the diagram.

Suppose appeals are allowed, and determined families get 500 children regraded from just under 70 to just over. Assume the scholarship does **nothing at all**.

| Near the line | Families who appeal | Other families | Everyone |
| --- | --- | --- | --- |
| 67–69, no scholarship | 160 of 200 (80%) | 990 of 1,800 (55%) | 1,150 of 2,000 (**57.5%**) |
| 70–72, scholarship | 960 of 1,200 (80%) | 990 of 1,800 (55%) | 1,950 of 3,000 (**65%**) |

Within each kind of family, the scholarship changes nothing. Pooled together, it seems to add 7.5 points. This is unequal case mix, the engine behind Simpson's paradox, created by the gaming itself.

With thousands of students, that false gap would easily get $p < 0.05$. A small p-value says luck is a poor explanation for the gap. It does **not** say the scholarship is the right explanation.

How to look for gaming:

- **Ask about the process.** Could anyone see the score and change it, retake until passing, or choose the cutoff after seeing the scores?
- **Count people at each score.** A dip just below the line with a pile-up just above is a warning.
- **Run a balance check.** Family income and earlier grades should not jump at the line.

Passing these checks is reassuring, but it cannot prove that no gaming happened. Note also that merely *knowing* the cutoff and studying harder is not the problem. The comparison survives if students still cannot control which side of 69/70 they land on.

#### Misconception 1: "All above versus all below is just as fair"

> [!question] Predict  
> A classmate says: "Use all 37,500 students. More data beats a small slice near the line." Is the bigger comparison better?

> [!check]- Answer & Why  
> **Refute:** No. It gives 30 points, far from the few points seen among neighbors. It compares students with very different preparation.
>
> **Repair:** A larger sample shrinks random error. It does not remove systematic error. The full comparison gives a very *precise* answer to the wrong question. Winning is strongly associated with graduating, but that association is mostly not the scholarship's doing.

The choice of **window** (how far from the line you look) is a trade-off:

| Window | Students per side | Noise | Are the sides alike? |
| --- | --- | --- | --- |
| 1 score each side | about 800 | More | Most alike |
| 3 scores each side | 2,500 | Less | Very alike |
| Everyone | 12,500 and 25,000 | Least | Very unlike |

#### Misconception 2: "The effect at the line applies to everyone"

> [!question] Predict  
> An official says: "The scholarship adds about 4 points, so giving it to every student will add 4 points across the board." Does the study show that?

> [!check]- Answer & Why  
> **Refute:** No. The study compared students scoring near 70. It contains no fair comparison for students scoring 40 or 95. A top scorer might graduate anyway and gain little. A low scorer might gain more, or might face obstacles that money doesn't solve. These are possibilities, not findings.
>
> **Repair:** A cutoff effect is **local**: it is an average effect for people near the line. It is good evidence about lowering the cutoff slightly, say to 67, and weak evidence about giving the award to everyone.

#### Boundaries of each tool

| Tool | What makes groups comparable | Who the result is most directly about | What can break it |
| --- | --- | --- | --- |
| Randomized trial | Designed coin flip | People in the trial | Dropout, spillover, people not taking what was assigned |
| Lottery | As-if random draw | People who entered | A flawed draw, differential dropout |
| Cutoff | Near-luck at the line | People near the line | Gaming, too few people nearby |
| "We adjusted for…" | Slicing on measured traits | People in the data | Unmeasured confounding, holding the wrong things fixed |

If some winners turn the money down, still compare by **side of the line** (analyze as assigned). That estimates the effect of being *offered* the scholarship.

### Contrasting Cases

|  | A: Reading help | B: Free shipping | C (non-example): Honors program |
| --- | --- | --- | --- |
| Rule | Help if a machine-scored test is below 40 | Free if the basket is $50 or more | Counselor picks, "usually around 85+" |
| Can people choose their side? | Hardly | Easily, by adding one item | The counselor can |
| Fair neighbors? | Yes, if the checks pass | No: those who add an item may differ | No: there is no firm line |
| Verdict | Cutoff comparison, local to scores near 40 | Gaming | Ordinary observational comparison |

Notice that in case A the treatment sits **below** the line. The method needs a firm rule, not a particular direction.

#### Faded Example: finish the analysis

In case A, suppose the cutoff was unannounced and no retakes were allowed. The outcome is reading at grade level one year later.

| Score band | Got help? | Children | At grade level |
| --- | --- | --- | --- |
| 34–36 | Yes | 900 | 52% |
| 37–39 | Yes | 900 | 55% |
| 40–42 | No | 900 | 50% |
| 43–45 | No | 900 | 53% |

> [!question] Your turn  
> **Step 1 (done for you):** Gaming is unlikely, since the scoring is automatic and the line was unknown.  
> **Step 2:** Which two bands do you compare first?  
> **Step 3:** Away from the line, how much does the rate climb per band? What jump does that imply at the line?  
> **Step 4:** Which children is your conclusion about?

> [!check]- Answer & Why  
> **Step 2:** 37–39 against 40–42, because they are the closest neighbors on opposite sides.
>
> **Step 3:** The rate usually climbs about 3 points per band (52 to 55, and 50 to 53). Without help, 40–42 should therefore beat 37–39 by about 3. Instead it trails by 5. The jump in favor of help is about $5 + 3 = 8$ points. The luck margin for each percentage is about $1/\sqrt{900}$, roughly 3 points, so treat 8 as approximate.
>
> **Step 4:** Children scoring near 40. It does not show what help would do for a child scoring 15 or 80.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words: why can students at 69 and 70 be compared, but not students at 40 and 95? What must be true about control over the score?

> [!check]- Answer & Why  
> Near the line, preparation is nearly the same and luck largely decides the side, so the just-below group stands in for what the just-above group would have done without the award. At 40 and 95, preparation differs greatly. The argument requires that nobody can precisely control which side they land on. Otherwise the two sides may be different kinds of people.

> [!question] 2. Discrimination  
> Which is the strongest setup for a cutoff comparison?  
> (a) A loan is approved automatically at 650 or above, using a formula applicants cannot see or adjust.  
> (b) A bonus goes to sales staff who log 100 sales, and staff enter their own sales.  
> (c) A clinic offers a program to patients a nurse judges "high risk".

> [!check]- Answer & Why  
> **(a).** It has a firm line and little room to push across it. In (b), a worker at 99 can find or invent one more sale, which is gaming. In (c), there is no numeric line, and the nurse's judgment may track how sick patients are (confounding by indication).

> [!question] 3. Novel transfer  
> Restaurants scoring 90 or more on inspection post an "A" sign. A report says: "Restaurants at 90 earn 12% more than those at 89, so the sign boosts sales ($p < 0.05$)." Restaurants per score: 87 has 110, 88 has 100, **89 has 40**, **90 has 260**, 91 has 150. Judge the claim.

> [!check]- Answer & Why  
> **Not established.** The dip at 89 and pile-up at 90 suggest that inspectors round some restaurants up, perhaps after owners argue. Those moved up might be busier, better connected, or better run, and could earn more without any sign. The small p-value does not repair this bias. You would want a scoring process that inspectors cannot adjust after seeing the total, plus a check that earlier sales did not already differ at the line. Even a sound result would be about restaurants scoring near 90.

> [!question] 4. Spiral link: ice cream and the summer sun  
> In *Ice Cream, Drownings, and the Summer Sun*, what plays the role of the summer sun in the scholarship headline? How does the cutoff deal with it?

> [!check]- Answer & Why  
> **Preparation** is the common cause, raising both the chance of a scholarship and the chance of graduating, just as hot weather raises both ice cream sales and swimming. Comparing near the line is like comparing days with nearly the same temperature. The bonus is that it can also balance hidden parts of preparation, *provided* there is no gaming.

> [!question] 5. Spiral link: true for us?  
> A well-run study finds the scholarship effect at a cutoff of 70. Your region wants a similar award with a cutoff of 90 and half the money. What do you say, using *True in the Trial, True for Us?*

> [!check]- Answer & Why  
> The evidence transfers weakly. **Who** differs (students near 90, not 70), the **dose** differs (half the money), and **where** may differ (costs and colleges). The study supports the idea that such money *can* matter. It does not supply the size of the effect in your setting.

### Retention Anchors

**Primitives**

- **Cutoff comparison (regression discontinuity):** compare people just above and just below a firm line.
- **Gaming the cutoff:** people can precisely push across, so the two sides stop being alike.
- **Local effect:** the estimate is about people near the line.

**Causal edges**

- Preparation → score → scholarship
- Preparation → graduation
- Scholarship → graduation (the effect being tested)
- Gaming: a hidden trait → side of the line, and the same trait → outcome

**Refuted**

- "All above versus all below is just as fair." It brings the confounder back.
- "A bigger sample fixes it." It shrinks noise, not bias.
- "$p < 0.05$ at the line proves the effect." Gaming can produce it.
- "The effect applies to everyone." It is measured near the line.

**Five-question habit:** Is there a firm line? Could anyone push across? Do counts and earlier traits look smooth? Is the jump bigger than the gentle climb and the noise? Who is near the line?

## Before, After, and a Twin Town

## Before, After, and a Twin Town

### Advance Organizer

**Goal.** Estimate what a policy did when nobody flipped a coin, and say what has to be true for that estimate to be trusted.

**Refresher.** In *Lottery Winners*, a real lottery flipped the coin, so winners and losers matched on average. A town that adopts a policy was not picked that way.

**When this procedure applies.** You need all of these:

- A policy starts in one place (the **treated** town) but not in another (the **twin**, your comparison group).
- The same outcome is measured in both places.
- You have numbers from both before and after the policy started.

The twin does not have to be identical to the treated town. You will see exactly what it does have to do.

> [!question] Entry Prediction  
> A headline says: **"New street lamps slash burglaries."**
>
| Burglaries per 1,000 homes | Year before | Year after |
| --- | --- | --- |
| Lamp town | 50 | 38 |
| Twin town (no lamps) | 30 | 22 |
>
> How much of a change would you credit to the lamps? Write one number, and one thing you had to assume.

> [!check]- Answer & Why  
> A defensible estimate is **4 fewer burglaries per 1,000 homes**, not 12.
>
> The lamp town fell by 12, but the twin fell by 8 with no lamps at all. The estimate assumes that, without lamps, the lamp town would also have fallen by 8.
>
> If you answered 12, you treated everything that happened after the lamps as caused by the lamps.

### Conceptual Why + Worked Example

#### Two broken studies

**Broken study 1: before versus after.** "Burglaries fell from 50 to 38, so lamps prevented 12."

This is the problem from *'I Took It and Got Better'*: you never see the road not taken. Mild weather, more jobs, or anything else that changed that year is mixed into the 12.

**Broken study 2: lamp town versus twin, afterwards only.** "The lamp town has 38 and the twin has 22, so lamps are linked to 16 **more** burglaries."

The lamp town already had more burglaries before any lamp was installed. This association is not the effect of the lamps.

Each study is broken in a different way, and that lets us combine them.

```mermaid
flowchart LR
    T["Fixed town traits<br/>size, layout"] -->|"removed by comparing a town with itself"| Y["Burglary rate"]
    S["That year's shared conditions<br/>weather, jobs"] -->|"removed by subtracting the twin"| Y
    L["Lamps installed"] -->|"the effect we want"| Y
    D["A town's own private drift"] -->|"survives both subtractions"| Y
    D -.->|"danger: may also prompt the policy"| L
    T -.-> L
```

A town's **own private drift** is a change over time that is happening to that town and not to the other.

#### Worked example: the lamps

**Step 1. Lay out four numbers.** Use the same outcome, in the same units, for both towns at both times.

**Step 2. Find the treated town's change.** $38 - 50 = -12$.  
*Why:* comparing the town with itself removes its fixed traits. The 12 still contains both the lamp effect and whatever else happened that year.

**Step 3. Find the twin's change.** $22 - 30 = -8$.  
*Why:* the twin had no lamps, so its change is our reading of "whatever else happened."

**Step 4. Subtract the twin's change from the treated change.** $(-12) - (-8) = -4$.  
*Why:* this takes the shared change out of the lamp town's change.

**Step 5. Say the counterfactual aloud.** Without lamps, the lamp town would have gone from 50 to $50 - 8 = 42$. It actually reached 38.  
*Why:* this exposes the assumption. The number 42 was never observed. We built it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 360" role="img" aria-label="Twin-town comparison (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif" font-size="14" fill="currentColor">  
<title>Twin-town comparison (svg_diagram)</title>  
<text x="20" y="22" font-size="15">Burglaries per 1,000 homes (svg_diagram)</text>  
<line x1="90" y1="320" x2="520" y2="320" stroke="currentColor" stroke-width="1" />  
<line x1="160" y1="70" x2="440" y2="130" stroke="`#2f80ed`" stroke-width="3" />  
<line x1="160" y1="170" x2="440" y2="210" stroke="`#d9822b`" stroke-width="3" />  
<line x1="160" y1="70" x2="440" y2="110" stroke="`#2f80ed`" stroke-width="2" stroke-dasharray="7 6" />  
<circle cx="160" cy="70" r="4" />  
<circle cx="440" cy="130" r="4" />  
<circle cx="440" cy="110" r="4" fill="none" stroke="currentColor" />  
<circle cx="160" cy="170" r="4" />  
<circle cx="440" cy="210" r="4" />  
<text x="148" y="75" text-anchor="end">50</text>  
<text x="148" y="175" text-anchor="end">30</text>  
<text x="452" y="108">42 assumed</text>  
<text x="452" y="140">38 seen</text>  
<text x="452" y="215">22 seen</text>  
<path d="M540 110 H550 V130 H540" fill="none" stroke="currentColor" />  
<text x="558" y="125">effect: −4</text>  
<text x="300" y="70" fill="`#2f80ed`">Lamp town without lamps (dashed)</text>  
<text x="230" y="128" fill="`#2f80ed`">Lamp town, actual</text>  
<text x="260" y="174" fill="`#d9822b`">Twin town, actual</text>  
<text x="160" y="342" text-anchor="middle">Before</text>  
<text x="440" y="342" text-anchor="middle">After</text>  
</svg>

The dashed line runs parallel to the twin's line. The estimate is the space between the dashed point and the real one.

#### Why the subtraction works, and when it does not

Write each change as its parts:

- Treated change = **policy effect** + the treated town's change without the policy
- Twin change = the twin's change

Subtract the second line from the first:

$$
\text{estimate} = \text{policy effect} + (\text{treated town's no-policy change} - \text{twin's change})
$$

The estimate equals the policy effect only when the bracket is zero.

This procedure is called **difference-in-differences**: take each town's difference over time, then the difference between those two differences.

Making the bracket zero is the **parallel-trends assumption**: without the policy, both towns would have changed by the same amount. A *trend* is simply how a number is moving over time. In the diagram above, this assumption says the two towns have no private drifts that differ.

**Step 6. Check the earlier years.**

| Year | Lamp town | Twin | Gap |
| --- | --- | --- | --- |
| 1 | 58 | 38 | 20 |
| 2 | 54 | 34 | 20 |
| 3 (last before lamps) | 50 | 30 | 20 |
| 4 (lamps on) | 38 | 22 | **16** |

The gap held at 20, then dropped to 16. A steady earlier gap makes the assumption believable. It does not prove it, because year 4 without lamps is never seen.

**Step 7. State the claim with its condition.** "Lamps reduced burglaries by about 4 per 1,000 homes, **if** the towns would otherwise have kept moving together."

### Faded Example

> [!question] Fill the gaps  
> City A cut bus fares after year 3. City B did not. The numbers are weekly rides per 1,000 residents.
>
| Year | City A | City B |
| --- | --- | --- |
| 1 | 180 | 130 |
| 2 | 190 | 140 |
| 3 | 200 | 150 |
| 4 (cheap fares in A) | 260 | 180 |
>
> 1. Outcome and groups: rides per 1,000 residents; A is treated, B is the twin.
> 2. Treated change: $260 - 200 = +60$.
> 3. Twin change: ______
> 4. Estimate: ______
> 5. City A without the fare cut would have reached: ______
> 6. Gaps in years 1 to 3: ______
> 7. The claim holds only if: ______

> [!check]- Answer & Why  
> 3. $180 - 150 = +30$. Ridership rose even where fares did not change.  
> 4. $60 - 30 = +30$ rides per 1,000 residents.  
> 5. $200 + 30 = 230$. The estimate is $260 - 230$.  
> 6. 50, 50, 50. Both cities had been rising by 10 a year, so the earlier years support the assumption.  
> 7. Without the fare cut, A would have risen by the same 30 as B in year 4.
>
> "Ridership jumped 60 after the cut" is true as a description. As a causal claim it credits the fare cut with twice the estimate.

### Boundary Conditions & Failure Modes

#### 1. The towns were already drifting apart

Keep the last two years of the lamp example exactly the same, and change only the history.

| Year | Lamp town | Twin | Gap |
| --- | --- | --- | --- |
| 1 | 66 | 38 | 28 |
| 2 | 58 | 34 | 24 |
| 3 | 50 | 30 | 20 |
| 4 (lamps on) | 38 | 22 | 16 |

The estimate is still $-4$. But the gap was **already** shrinking by 4 every year. Drift alone would produce exactly what we saw, so these data give no reason to credit the lamps.

The four numbers in the headline cannot tell these two stories apart. You need the history.

#### 2. The town acted because of a spike

| Year | Lamp town | Twin | Gap |
| --- | --- | --- | --- |
| 1 | 38 | 30 | 8 |
| 2 | 38 | 30 | 8 |
| 3 (spike, lamps ordered) | 50 | 30 | 20 |
| 4 (lamps on) | 38 | 30 | 8 |

Using year 3 as "before" gives an estimate of $-12$. Yet the town merely returned to its usual level. This is **regression to the mean**, as in *The Worst Stores Improved*. The twin cannot cancel it, because the twin was not picked for having an extreme year.

#### 3. The twin is touched by the policy

Suppose burglars leave the lit town and work in the twin. The twin then falls by only 5 instead of 8, and the estimate becomes $(-12) - (-5) = -7$. This spillover **inflates** the apparent benefit. If the benefit leaks into the twin instead, the estimate shrinks.

#### 4. Different people are being counted

If households move in or out unevenly after the policy starts, "before" and "after" describe different groups. A selection filter can then create or hide a change.

#### 5. "Same change" depends on the scale

The twin fell from 30 to 22. You could read that as "8 points" or as "keeping 22/30 of its burglaries."

- Same **points**: the lamp town would have reached 42, so the estimate is $-4$.
- Same **share**: it would have reached $50 \times 22 \div 30 \approx 36.7$, so the estimate is about $+1.3$.

The sign flips. These are two different assumptions. In the steady history above, the point gap stayed at 20 while the ratio between towns kept changing, so points is the better-supported choice.

#### 6. Luck and reach

- Small towns bounce around a lot, so $-4$ may sit inside the luck margin.
- More data shrinks that margin but leaves drift untouched. A larger sample does not remove bias.
- A p-value below 0.05 says a result would be unusual if nothing were going on. It does not say the policy produced it.
- Even a sound estimate comes from particular towns. External validity (who, where, what dose) still needs its own argument.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Clinic R began sending text reminders after year 3. Clinic S did not. The numbers are the share of appointments missed.
>
| Year | Clinic R | Clinic S |
| --- | --- | --- |
| 1 | 26% | 20% |
| 2 | 25% | 19% |
| 3 | 24% | 18% |
| 4 (reminders in R) | 15% | 14% |
>
> a) Estimate the effect of reminders.  
> b) State what Clinic R's year 4 would have been without them.  
> c) How many appointments must be booked under reminders to gain one extra kept appointment?

> [!check]- Answer & Why  
> a) $(15 - 24) - (14 - 18) = (-9) - (-4) = -5$ percentage points.
>
> b) $24 - 4 = 20\%$. The observed 15% is 5 points below that.
>
> c) $1 \div 0.05 = 20$ appointments.
>
> The gap held at 6 points for three years, then fell to 1, which supports parallel trends. The claim still depends on R having followed S in year 4 without reminders. Reporting all 9 points would include the 4-point fall that S had without any reminders.

> [!question] Transfer case  
> A report says: **"Cycle lanes boost shop sales. Based on 2 million receipts, p < 0.001."** District A got lanes after year 3. District B did not. Sales are shown as an index, meaning each district's year 1 is set to 100.
>
| Year | District A | District B |
| --- | --- | --- |
| 1 | 100 | 100 |
| 2 | 106 | 101 |
| 3 | 112 | 102 |
| 4 (lanes in A) | 118 | 103 |
>
> Compute the difference-in-differences. Then judge the headline.

> [!check]- Answer & Why  
> The calculation gives $(118 - 112) - (103 - 102) = 6 - 1 = +5$ index points.
>
> The headline is not supported. The gap went 0, 5, 10, 15, so A was already pulling ahead by 5 points a year **before** any lane existed. The "effect" of 5 is just that drift continuing.
>
> The 2 million receipts and the small p-value argue that the difference is not luck. They say nothing about whether lanes caused it.
>
> Stronger evidence would be a gap that stayed steady for years and then jumped when the lanes opened. You would still need to ask whether shoppers had simply moved from B to A.

### Retention Anchors

**Decision triggers**

- "Since the policy began, X fell": ask what happened to X where there was no policy.
- "Town P has less X than town Q": ask what the gap was before.
- "The policy was a response to a bad year": suspect regression to the mean.

**Invariants**

- Estimate = treated change − twin change.
- The twin may start at a different level. It must stand in for the treated town's **change**.
- Parallel trends concerns a world you never observe. Earlier years can support or undermine it, but cannot prove it.

**Error traps**

- Treating everything after a policy as its effect.
- Accepting four numbers without asking for the history.
- Letting a huge sample or a tiny p-value stand in for a believable twin.
- Ignoring whether the policy spilled into the twin.
- Switching between points and shares without noticing.

## Outside Nudges With Only One Door

## Outside Nudges With Only One Door

### Advance Organizer

**Where you are.** In a lottery-style natural experiment, the world hands out the treatment by something like a coin flip. Often the coin does less than that. It only *nudges* people toward the treatment, and they still choose.

**Two refreshers:**

- **Natural experiment:** something outside the researcher's control sorts people "as if at random", so hidden traits should balance on average.
- **Quitters and rule-breakers:** when people ignore their assigned group, compare groups **as assigned**, because re-sorting by what people actually did lets self-selection back in.

**The problem this solves.** You want to know what a treatment does, but motivated, sick or struggling people choose it for themselves. A good outside nudge can get around that, if you know what to check and whose effect you end up with.

> [!question] Entry Prediction  
> Students who live near a tutoring center attend far more often than students who live far away. Near students also pass more often. Is "living near" as good as a coin flip for learning what tutoring does? Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **Not on this evidence.** Living near does shift who attends, but that is only one requirement. Families choose where to live, so near and far students may differ in income or family support. Living near might also help passing in other ways, such as a shorter commute and more sleep.

### Intuition to Formalism (Concreteness Fading)

#### A broken study first

A school's records show tutored students passing *less* often than untutored ones. All numbers in this unit are invented for illustration.

| Earlier grades | Tutored: passed | Not tutored: passed | Tutored minus not |
| --- | --- | --- | --- |
| Struggling | 220 of 400 = 55% | 40 of 100 = 40% | +15 points |
| Strong | 95 of 100 = 95% | 320 of 400 = 80% | +15 points |
| **Everyone pooled** | **315 of 500 = 63%** | **360 of 500 = 72%** | **−9 points** |

This is Simpson's paradox. Most tutored students were struggling to begin with, so pooling compares unlike mixes. The pooled link does not show that tutoring harms anyone.

Slicing by grades helps, but +15 is not automatically the causal effect either. Motivation and family help were never recorded, and you cannot slice by what you did not record.

#### Now add a nudge: a worked example

A different program has 1,000 applicants. A lottery offers 500 of them a free tutoring seat.

|  | Offered a seat (500) | Not offered (500) |
| --- | --- | --- |
| Got tutoring (from anywhere) | 400 = 80% | 100 = 20% |
| Passed | 340 = 68% | 310 = 62% |

**Step 1. Compare by offer, not by attendance.**  
$68\% - 62\% = 6$ points.  
*Why:* the lottery decided the offer. Students decided attendance.

**Step 2. Find how many the offer moved.**  
$80\% - 20\% = 60$ points, or 300 of every 500 students.  
*Why:* the other students did the same thing with or without an offer.

**Step 3. Assign the gap to the people who moved.**  
The offer produced 30 extra passes per 500 students. If it worked only by getting people tutored, those 30 came from the 300 who moved.

$$
0.06 = 0.60 \times \text{effect on movers} \quad\Rightarrow\quad \text{effect on movers} = \frac{0.06}{0.60} = 0.10
$$

For students the offer moved, tutoring raised the pass rate by **10 percentage points** on average.

#### See the three kinds of students

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 230" width="100%" role="img" font-family="sans-serif" font-size="12">  
 <title>Offered and not-offered groups split into three kinds of students (svg_diagram)</title>  
 <rect x="0" y="0" width="660" height="230" fill="`#ffffff`" />  
 <text x="330" y="22" text-anchor="middle" font-size="14" fill="`#111111`">Only the middle block differs (svg_diagram)</text>  
 <text x="10" y="73" fill="`#111111`">Offered</text>  
 <text x="10" y="133" fill="`#111111`">Not offered</text>  
 <rect x="100" y="45" width="90" height="46" fill="`#a9d0f5`" stroke="`#333333`" />  
 <rect x="190" y="45" width="270" height="46" fill="`#a9d0f5`" stroke="`#d35400`" stroke-width="4" />  
 <rect x="460" y="45" width="90" height="46" fill="`#e4e4e4`" stroke="`#333333`" />  
 <rect x="100" y="105" width="90" height="46" fill="`#a9d0f5`" stroke="`#333333`" />  
 <rect x="190" y="105" width="270" height="46" fill="`#e4e4e4`" stroke="`#d35400`" stroke-width="4" />  
 <rect x="460" y="105" width="90" height="46" fill="`#e4e4e4`" stroke="`#333333`" />  
 <g text-anchor="middle" fill="`#111111`">  
 <text x="145" y="64">Go anyway 100</text><text x="145" y="81">80 pass</text>  
 <text x="325" y="64">Movers 300, tutored</text><text x="325" y="81">210 pass</text>  
 <text x="505" y="64">Never go 100</text><text x="505" y="81">50 pass</text>  
 <text x="145" y="124">Go anyway 100</text><text x="145" y="141">80 pass</text>  
 <text x="325" y="124">Movers 300, not tutored</text><text x="325" y="141">180 pass</text>  
 <text x="505" y="124">Never go 100</text><text x="505" y="141">50 pass</text>  
 </g>  
 <text x="562" y="73" fill="`#111111`">Total 340</text>  
 <text x="562" y="133" fill="`#111111`">Total 310</text>  
 <rect x="100" y="170" width="14" height="14" fill="`#a9d0f5`" stroke="`#333333`" />  
 <text x="120" y="182" fill="`#111111`">tutored</text>  
 <rect x="200" y="170" width="14" height="14" fill="`#e4e4e4`" stroke="`#333333`" />  
 <text x="220" y="182" fill="`#111111`">not tutored</text>  
 <rect x="330" y="170" width="14" height="14" fill="`#ffffff`" stroke="`#d35400`" stroke-width="3" />  
 <text x="350" y="182" fill="`#111111`">moved by the offer</text>  
 <text x="330" y="215" text-anchor="middle" font-size="13" fill="`#111111`">30 extra passes ÷ 300 movers = 10 points</text>  
</svg>

This picture shows more than a researcher can see. You cannot point to a particular student and know they are a mover, because you never see what they would have done with the other lottery result. You *can* count how big the mover share is.

> [!question] Faded Example: you finish it  
> A lottery offers job training. Of 1,000 people offered, 500 enroll and 560 have jobs a year later. Of 1,000 not offered, 100 enroll and 520 have jobs. Assume the offer affects jobs only through training.
>
> 1. Gap in job rate by offer = ?
> 2. Share moved by the offer = ?
> 3. Effect = ?, and for whom?

> [!check]- Answer & Why
>
> 1. $56\% - 52\% = 4$ points. Compare by offer because only the offer was random.
> 2. $50\% - 10\% = 40$ points. This is the share whose enrollment the offer changed.
> 3. $0.04 / 0.40 = 0.10$, so **10 points, for people who enroll because of the offer and would not otherwise**. It does not tell you the effect on people who would enroll anyway or never enroll.

#### Name the parts

- **Instrument:** an outside nudge that makes some people more (or less) likely to get the treatment. Here it is the lottery offer.
- **One-door condition:** the instrument reaches the outcome **only through the treatment**.
- **Effect applies to those the nudge moved:** the calculation describes the movers, not everybody.

```mermaid
flowchart LR
  Z["Lottery offer (instrument)"] --> T["Tutoring (treatment)"]
  T --> Y["Passing (outcome)"]
  U["Motivation and family help (hidden)"] --> T
  U --> Y
  U -.->|"must be absent: coin flip"| Z
  Z -.->|"must be absent: one door"| Y
```

The solid arrows are the causal story. The two dashed arrows must **not** exist, and each missing arrow is an assumption you have to defend.

**The working rule.** A nudge can stand in for a coin flip only if it passes all three checks:

| Check | Ask | How to examine it |
| --- | --- | --- |
| It moves treatment | Did uptake clearly differ? | Count uptake in each group |
| It is as-if random | Is it free of common causes with the outcome? | Know how it was handed out; check balance on earlier traits |
| It has one door | Can it affect the outcome any other way? | List other routes; measure whether the nudge changed other behavior |

Then, provided nobody does the reverse of the nudge (skips tutoring *because* they were offered it):

$$
\text{effect on movers} = \frac{\text{outcome gap between nudge groups}}{\text{treatment uptake gap between nudge groups}}
$$

### First-Principles Mechanism & Misconceptions

#### Why dividing works

"Go anyway" students are tutored in both groups. "Never go" students are untutored in both. With one door, the offer changes nothing for them, so on average their results cancel between groups. The whole gap comes from movers, diluted by everyone who did not move. Dividing undoes the dilution.

#### Why a second door is so damaging

Suppose winners also get a free meal card. The cancellation now breaks, because the card can help *every* winner, tutored or not.

Say the card adds 3 points to winners' pass rate and tutoring truly adds 5 points for movers:

$$
\text{gap} = 3 + (0.60 \times 5) = 6 \text{ points}
$$

You observe the same 6 as before and wrongly report $6 / 0.60 = 10$. The general pattern is:

$$
\text{your answer} = \text{true effect on movers} + \frac{\text{side-door leak}}{\text{share moved}}
$$

A weak nudge makes this worse. If only 10% move, a 1-point leak becomes a 10-point error. Luck gets divided by the same small share, so the noise is magnified too.

A leak can inflate, mask or flip an effect. The pass rates alone cannot tell you it is there: "tutoring works" and "meal cards work, tutoring does nothing" can both produce 68% against 62%.

#### Misconception: "Anything that shifts who gets treated works as a natural coin flip"

> [!question] Predict  
> A study covers 200,000 person-days. People exercise on 30% of rainy days and 50% of dry days. They report a good mood on 54% of rainy days and 60% of dry days, with p < 0.001. The authors say: "Exercise raises the chance of a good mood by $6/20$, or 30 points." Do you accept it?

> [!check]- Answer & Why  
> **Refute: no.** Rain clearly shifts exercise, but it has many other doors to mood: gloomy light, cancelled plans, slow travel. If those alone lower good mood by 6 points, exercise could be doing nothing.
>
> - **The huge sample** shrinks luck in the 6-point gap. It does nothing to remove a side door, which is systematic error.
> - **p < 0.001** says a gap this large would be rare if rain and mood were unconnected. It does not say the authors' explanation is true.
>
> **Repair:** a shift in treatment is only the first check. The nudge must also arrive like a coin flip and have one door. Rain fails the third, and it would need care on the second too, since rainy and dry seasons differ in other ways.

#### Boundary conditions

- **Randomized trials with rule-breakers.** Random assignment is itself a nudge. Comparing as assigned gives the effect of being *offered*. Dividing by the uptake gap estimates the effect of *taking* it, for movers. One door can still fail: people who know they lost may give up or seek other help. Blinding, where possible, guards against this.
- **Natural experiments.** "Random" does not guarantee "one door". The Vietnam-era draft lottery shifted who served in the military, but researchers have noted that a bad number could also push men to stay in school to avoid service. That would be a second route to later earnings.
- **Holding traits fixed.** Slicing handles only measured traits. A valid instrument also gets around hidden ones, but answers only for movers and usually with more noise.
- **Other people, other nudges.** A free bus pass might move different students than a free seat does. Both studies could be right and report different effects.

### Contrasting Cases

The question in the first two rows is what a flu shot does to flu rates.

| Nudge | Moves treatment? | Like a coin flip? | One door? | Usable? |
| --- | --- | --- | --- | --- |
| Random text: "Your flu shot is ready" | Yes | Yes | Plausible | Yes, for people the text moved |
| Random text: "Get your shot, wash hands, avoid sick friends" | Yes | Yes | **No:** advice changes other habits | Not for the shot alone |
| Living near a clinic (for effect of check-ups on health) | Yes | **Doubtful:** people choose neighborhoods | **Doubtful:** nearby pharmacy, urgent care | Not without much more support |
| Random poster: tutoring goes from 20% to 21% | **Barely** | Yes | Plausible | No: leaks and noise get hugely magnified |
| **Non-example:** a student's own eagerness to be tutored | Yes | **No** | **No** | No: this *is* the confounder |

The first two rows differ only in what the message says. That is enough to open a second door.

### Exit Check (Unassisted Production)

> [!question] 1. Explain the mechanism  
> Why do "go anyway" and "never go" people drop out of the gap between nudge groups? What must be true for that to happen?

> [!check]- Answer & Why  
> Their treatment is the same whichever group they land in. Random assignment puts about the same mix of them in each group, and one door means the nudge cannot change their outcomes some other way. So their results cancel on average, leaving the movers' effect diluted across everyone.

> [!question] 2. Discriminate  
> You want the effect of a later school start time on grades. Which nudge is safer?  
> (a) A lottery for admission to a different school that starts later.  
> (b) A lottery that puts students into an early or late schedule within one school, with the same courses and teachers.

> [!check]- Answer & Why  
> **(b).** Both are lotteries, so both can pass the coin-flip check. In (a), winning also changes teachers, classmates and resources, which are all other doors to grades. (b) closes many of them, though you would still ask whether the schedule changes things like sports practice or class size.

> [!question] 3. Transfer to a new headline  
> "Bus-pass lottery proves library visits lift reading for all children by 25 points." There were 400 children per group. Weekly library visits were 30% with a free pass and 10% without. The share meeting the reading target was 55% with a pass and 50% without. Find at least three problems.

> [!check]- Answer & Why  
> The arithmetic is $5/20 = 25$ points, but:
>
> 1. **Side door:** a bus pass also gets children to tutoring, museums or relatives.
> 2. **Wrong people:** even with one door, 25 points describes only children whose library visits the pass changed, not "all children".
> 3. **Noise:** the rough luck margin for one group of 400 is $1/\sqrt{400} = 5$ points, as large as the whole gap. Dividing by 0.20 magnifies that uncertainty about fivefold.
>
> "Proves" is far too strong.

> [!question] 4. Spiral link: ice cream and drownings  
> Someone uses heat waves as a nudge into eating ice cream, to measure whether ice cream causes drownings. Heat waves clearly raise ice cream sales. What breaks?

> [!check]- Answer & Why  
> **One door.** Heat also sends people swimming, giving a route from heat to drownings that skips ice cream. The summer sun that acted as a common cause in the original puzzle cannot be rescued by calling it an instrument.

> [!question] 5. Spiral link: rule-breakers  
> In the tutoring lottery, an analyst drops winners who skipped and losers who got tutored anyway, then compares who is left. What is wrong?

> [!check]- Answer & Why  
> This filters on behavior *after* assignment. The remaining winners are movers plus "go anyway" students, while the remaining losers are movers plus "never go" students. The groups no longer match, so the lottery's protection is lost. Keep everyone, compare by offer, then divide by the uptake gap.

### Retention Anchors

**Primitives**

- **Instrument:** an outside nudge into treatment.
- **Three checks:** it moves treatment, it is as-if random, it has one door.
- **Ratio:** outcome gap ÷ uptake gap.
- **Whose effect:** the people the nudge moved.

**Causal edges**

- Required: nudge → treatment → outcome.
- Allowed: hidden traits → treatment and outcome.
- Forbidden: hidden traits → nudge, and nudge → outcome by any route that skips the treatment.

**Refuted**

- "It shifts who gets treated, so it is a coin flip." Shifting is only one of three checks.
- "Two things move together, so one causes the other." A mixed-up comparison can even reverse the direction.
- "p < 0.05, so the claim is true." A side door can produce a very small p-value.
- "A bigger sample fixes it." Size reduces luck, not bias.

## Stress-Test the 'As-If Random' Story

## Stress-Test the 'As-If Random' Story

### Advance Organizer

**Goal.** Take any "natural experiment" claim and, without help, do three things:

1. List what else could have caused the gap.
2. Name a place, period, group or outcome where no effect should show.
3. Rewrite the claim so it covers only what the evidence reaches.

**Prerequisite refreshers**

| Method | One-sentence refresher |
| --- | --- |
| Cutoff comparison (ch08.it02) | Compare people just above and just below a line that decides who gets the treatment. |
| Difference-in-differences (ch08.it03) | Subtract the twin group's change from the treated group's change, assuming both would otherwise have moved alike. |
| Outside nudge, or instrument (ch08.it04) | Use something that pushes people into treatment and reaches the outcome through no other route. |

**When this applies.** A study says that the world did the coin flip: a rule, date, border, lottery or other outside nudge decided who got what.

All studies and numbers in this unit are invented for practice.

> [!question] Entry Prediction  
> Households with an income score **below 50** get a cash grant. A study compares scores 45–49 with scores 50–54.
>
| Group | Children | Had a yearly check-up | Share |
| --- | --- | --- | --- |
| Just below 50 (grant) | 400 | 280 | 70% |
| Just above 50 (no grant) | 400 | 220 | 55% |
>
> Child age, household size and parents' schooling match on both sides. Nobody could fake a score. The same rule **also** enrolls households below 50 in free health insurance.
>
> Does the cash grant raise check-ups by 15 percentage points?

> [!check]- Answer & Why  
> **The study cannot show that.** Crossing 50 switches on two things: cash and insurance. Either one, or both, could produce the 15-point gap.
>
> **Why the balance check missed it:** a balance check compares traits that existed *before* the line took effect. Insurance arrives *because of* the line, so earlier traits can match perfectly while a second treatment rides along.
>
> A defensible claim: "Qualifying for the grant-plus-insurance package raised check-ups by about 15 points for households near score 50."

---

### Conceptual Why + Worked Example

#### Move 1: hunt for a second change

In a randomized trial, chance decides who gets the treatment, which cuts the arrows from people's traits and choices into that treatment. In a natural experiment, a person or institution drew the line for their own reasons, and they may have attached other things to it.

This is **a second change arriving at the same time**: something other than your treatment that switches on along the same split and can move the outcome.

```mermaid
flowchart LR
  L["The line, date, or nudge"] --> T["Treatment in the headline"]
  L --> R["Second change"]
  T --> Y["Outcome"]
  R --> Y
```

A rival must pass **all three** tests:

| Test | Question | If the answer is no |
| --- | --- | --- |
| Same split | Does it hit one side much more than the other? | Both sides share it, so the comparison cancels it. |
| Same timing | Is it in force when the gap appears? | It cannot have made this gap. |
| Can reach the outcome | Is there a believable arrow to what was measured? | It is irrelevant. |

For instruments, this is the one-door condition: a second change is a second door.

#### Move 2: look where no effect should appear

A **placebo test** reruns the same comparison somewhere the treatment *cannot* work. The expected gap is about zero, give or take luck. A clear gap there means something else is making gaps.

This differs from the *placebo effect*, where people respond to believing they were treated.

| Kind of placebo test | Example | What it can expose |
| --- | --- | --- |
| Fake date | Compare two years before the policy. | Groups that were already drifting apart |
| Fake line | Compare around a score where no rule applies. | A method that finds jumps where there is no rule |
| Untouched group | Study people who cannot get the treatment. | Another change that also reaches them |
| Untouched outcome | Measure something the treatment cannot affect. | Another change that also affects it |

**Aim the test at your suspect.** A useful placebo test is one where the treatment is absent but the rival is still present.

#### Move 3: shrink the claim to its true scope

The **scope of the claim** is exactly who, where, when, what change and which outcome the evidence covers.

> Among **[who]**, in **[where and when]**, **[what was changed]** shifted **[measured outcome]** by about **[amount]**, compared with **[what]**.

This extends *True in the Trial, True for Us?* (ch07.it06). Natural experiments add their own limits: a cutoff speaks about people near the line, and a nudge speaks about people it moved.

#### Worked example: breakfast and absences

**Headline:** "Natural experiment proves free breakfast cuts school absence by 24 per 1,000."

Town Alon started free breakfast for all public elementary pupils. Twin town Bato did not. Figures are absences per 1,000 pupil-days (one pupil on one school day counts as one pupil-day).

| Elementary pupils | Year 1 | Year 2 | Change |
| --- | --- | --- | --- |
| Alon | 90 | 60 | −30 |
| Bato | 80 | 74 | −6 |

**Step 1: State the borrowed coin flip.**  
$(-30) - (-6) = -24$.  
*Why:* the 24 counts as breakfast's effect only if, without breakfast, Alon would have changed as Bato did.

**Step 2: List rival events.** Town news for the start of Year 2 shows:

| Event | Alon more than Bato? | Same time? | Can move absence? | Keep? |
| --- | --- | --- | --- | --- |
| National holiday calendar changed | No | Yes | Yes | Drop |
| Alon repainted its town hall | Yes | Yes | No believable route | Drop |
| Alon started a free school bus for students living over 2 km away | Yes | Yes | Yes | **Keep** |

*Why:* the bus passes all three tests. A larger sample would only measure the combined breakfast-and-bus gap more precisely.

**Step 3: Aim a placebo test at the bus.** The bus serves elementary **and** high school students. Breakfast serves only elementary pupils.

```mermaid
flowchart LR
  S["Alon's start of Year 2"] --> B["Free breakfast"]
  S --> V["Free bus, over 2 km"]
  B --> N["Elementary, near"]
  B --> F["Elementary, far"]
  V --> F
  V --> H["High school"]
```

The report puts the luck margin for each difference-in-differences below at about ±4.

| High school students | Year 1 | Year 2 | Change |
| --- | --- | --- | --- |
| Alon | 100 | 82 | −18 |
| Bato | 96 | 92 | −4 |

The gap is $(-18) - (-4) = -14$, where breakfast is absent. **The placebo test fails.** Something besides breakfast is lowering Alon's absences.

*Why not report $24 - 14 = 10$?* That assumes the bus affects elementary and high school students equally, which nothing shows.

**Step 4: Find a slice with only one door.** Elementary pupils within 2 km get breakfast but no bus. Each town's elementary pupil-days are half near, half far.

| Elementary slice | Alon change | Bato change | Difference-in-differences |
| --- | --- | --- | --- |
| Near (breakfast only) | 70 → 56: −14 | 68 → 63: −5 | **−9** |
| Far (breakfast and bus) | 110 → 64: −46 | 92 → 85: −7 | −39 |

*Why:* holding bus access fixed removes the bus from the near-pupil comparison. An earlier fake-date test on near pupils gave +1, inside the luck margin.

That fake-date test alone would **never have caught the bus**, because the bus did not exist yet.

**Step 5: Restate at true scope.**

> Among Alon's public elementary pupils living within 2 km of school, offering free breakfast lowered absences in Year 2 by about 9 per 1,000 pupil-days (roughly 5 to 13), relative to Bato's pattern, assuming no other Alon-only change reached them.

This says nothing firm about far pupils, high school students, other towns or later years. For far pupils, breakfast may help, but its share cannot be separated from the bus.

---

### Faded Example

**Headline:** "Free laptops raise first-year completion by 12 points."

A province gives a free laptop to every entering student who scores **75 or higher** on an entrance exam.

| Exam score | Students | Finished first year | Share |
| --- | --- | --- | --- |
| 75–77 (laptop) | 200 | 150 | 75% |
| 72–74 (no laptop) | 200 | 126 | 63% |

The handbook adds that students scoring 75 or higher also enter an honors section with smaller classes.

**Step 1 (given).** The gap is $75 - 63 = 12$ percentage points. The claimed coin flip is that students a point or two either side of 75 are alike.

> [!question] Step 2: Name the second change  
> What is it, and does it pass all three rival tests?

> [!check]- Answer & Why  
> The **honors section**. It splits at the same score, is in force during the first year, and smaller classes could plausibly affect completion. The line opens two doors to the outcome.

> [!question] Step 3: Design and read a placebo test  
> The honors section existed before the laptop program. Which comparison would you request? Then read this result: in the last pre-laptop batch, 148 of 200 students scoring 75–77 finished, against 128 of 200 scoring 72–74.

> [!check]- Answer & Why  
> Compare the same score bands in a period with honors but **no laptops**. This keeps the suspect and removes the treatment.
>
> $148/200 = 74\%$ and $128/200 = 64\%$, so the gap was already 10 points. The placebo test fails: the line produced a large gap without laptops.
>
> The leftover $12 - 10 = 2$ points is not a secure laptop effect. It assumes the honors effect stayed the same across batches. With 200 students per group, each share also has a rough luck margin of $1/\sqrt{200}$, about 7 points, so 2 points cannot be told apart from zero.

> [!question] Step 4: Restate the claim  
> Write one sentence giving who, what and how much.

> [!check]- Answer & Why  
> "For students scoring near 75, qualifying for the laptop-plus-honors package went with about 12 points higher first-year completion; the study does not show how much, if any, came from the laptop."
>
> **Why:** the cutoff speaks only about students near 75, and it changed a package. A student scoring 95 or 50 is outside what was compared.

---

### Boundary Conditions & Failure Modes

#### A natural experiment is not automatically a randomized trial

| Issue | Randomized trial | Natural experiment |
| --- | --- | --- |
| Who assigns treatment | Chance, run by the researchers | A rule, date, place or outside event |
| Hidden traits | Balance on average | Balance only if the as-if-random story holds |
| Other things attached to assignment | Still possible, such as extra staff visits for one group | Often likely, because rule-makers bundle changes |
| Scope | The people, setting and dose tested | Also narrowed to those near the line or moved by the nudge |

A well-run lottery can be very strong. A rollout chosen by officials needs much more checking. Trials also remain open to dropout, spillover and limited external validity.

#### A passed placebo test is not proof

- It may miss the rival. A fake date cannot detect a change that had not yet begun.
- It may be too small. With 40 people per side, each share has a rough margin of $1/\sqrt{40}$, about 16 points. "No clear gap" then says very little.
- Many tests produce false alarms. At a 0.05 threshold, 20 independent placebo tests with nothing going on have about a 64% chance of at least one failure. Choose them before looking.

A result with $p < 0.05$ speaks against luck as the explanation. It does not say which of two simultaneous changes caused the gap.

#### The second change may be who gets counted

A clinic starts a new treatment routine. That same month, a nearby hospital begins taking most severe cases.

| Patients | Before: recovered / total | After: recovered / total |
| --- | --- | --- |
| Mild | 90 / 100 = 90% | 153 / 180 = 85% |
| Severe | 40 / 100 = 40% | 7 / 20 = 35% |
| **All** | **130 / 200 = 65%** | **160 / 200 = 80%** |

The pooled share rises 15 points while both slices fall 5: Simpson's paradox. The second change altered the case mix. As in *Find the Filter* (ch03.it05), ask who entered the spreadsheet on each side of the date.

#### When the procedure does not rescue a claim

- **The changes always arrive together.** You can study the package, but this comparison cannot split its parts.
- **No outside force assigned treatment.** Comparing people who chose differently, even with software adjustments, borrows no coin flip. Start with confounders and selection.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the helmet law  
> **Headline:** "Helmet law prevents 18 head injuries per 10,000 riders."
>
> Town C passed a helmet law in March; twin Town D did not. Injuries are per 10,000 riders in the year before and after.
>
| Injury | Town C | Town D |
| --- | --- | --- |
| Head | 50 → 30 | 48 → 46 |
| Arm and leg | 50 → 39 | 48 → 47 |
>
> Local news from March: Town C began night-time drunk-driving checkpoints and adopted a new town logo. Fuel prices rose nationwide. The luck margin for each difference-in-differences is about ±4.
>
> Identify the rival, explain the placebo test, and restate the claim.

> [!check]- Answer & Why  
> **Rival:** the checkpoints. They hit only Town C, began with the law and could reduce crashes. The logo has no believable route to injuries, and fuel prices hit both towns.
>
> **Placebo outcome:** arm and leg injuries. Helmets do not protect limbs, but fewer crashes would reduce limb injuries.
>
> - Head: $(30 - 50) - (46 - 48) = -18$
> - Arm and leg: $(39 - 50) - (47 - 48) = -10$
>
> The placebo test fails, since −10 is well outside ±4. Something besides helmet protection is reducing injuries.
>
> **Restated:** "In Town C, the year after March brought 18 fewer head injuries per 10,000 riders than Town D's pattern predicts, during both a helmet law and new checkpoints."
>
> The larger drop in head injuries may reflect helmet protection. Calling it $18 - 10 = 8$ assumes checkpoints cut head and limb injuries equally, which the data do not establish.

> [!question] Transfer: the gym lottery  
> A company had 1,000 employees apply for 500 free gym memberships, awarded by lottery. Of winners, 300 attended regularly; of losers, 50 did. Payroll records show winners averaged 4 sick days the next year and losers 5, a gap the report says is well outside luck.
>
> **Headline:** "Every employer should require gym attendance: it prevents sick days."
>
> What rival would you look for, what placebo test would you run, and what can be claimed?

> [!check]- Answer & Why  
> **Rivals:** ask whether winning brought anything else, such as a health check, coaching or time off work. None is reported, which is different from proof that none happened. The lottery makes the starting groups much more trustworthy than a self-chosen comparison.
>
> **Placebo test:** compare winners' and losers' sick days in the year **before** the lottery. The expected gap is about zero, because winning cannot affect the past. This checks the starting balance; it would not detect an extra perk handed out with the membership.
>
> **Restated:** "Among employees at this company who applied, winning a free membership led to about one fewer sick day on average the following year."
>
> **Scope:** attendance rose from 10% to 60%, not from 0% to 100%. Any conclusion about attending applies to people whose attendance the lottery moved, and it needs winning to affect sick days only through the gym. The study does not cover non-applicants, other employers or *required* attendance.

---

### Retention Anchors

**Decision triggers**

| When you see | Ask |
| --- | --- |
| "After the new policy…" | What else started then, for that group? |
| "Just above the cutoff…" | What else does this score unlock? |
| "A lottery or nudge showed…" | Does it have a second door, and whom did it move? |
| "A placebo test passed" | Could that test have seen my suspect, and was it large enough? |
| "Therefore everyone should…" | Who, where and what change were actually studied? |

**Invariants**

- **Rival:** same split, same timing, can reach the outcome.
- **Placebo test:** treatment absent, suspect present, expected gap about zero.
- **Scope:** who, where, when, what change, which outcome, compared with what.

**Error traps**

- "It is a natural experiment, so it is as good as a trial."
- "The balance check passed, so nothing else differs."
- "The sample is huge, so the rival disappears."
- "$p < 0.05$, so the headline's cause is true."
- "The groups differ, so the named treatment caused the difference."
- "Subtracting the placebo gap always leaves the true effect."

**Carry this sentence:** *What else crossed the line, where should nothing happen, and how far does the claim reach?*

## Chapter 8 Synthesis: Natural Experiments: Borrowing the World's Coin Flips

The chapter comes down to one move. When people choose their own treatment, find something **outside that choice** that sorted them, then try hard to break the story that it was as good as a coin flip.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    H["Hidden traits"] --> C["Who gets the treatment"]
    H --> O["Outcome"]
    C -->|"effect we want to learn"| O

    C --> Q{"What sorted people, apart from their own choice?"}

    Q -->|"a draw"| L["Lottery<br/>compare within ticket type"]
    Q -->|"a firm line"| R["Cutoff<br/>just above vs just below"]
    Q -->|"a policy in one place"| D["Twin town<br/>change minus change"]
    Q -->|"an outside nudge"| I["Instrument<br/>outcome gap / uptake gap"]

    L -->|"not every winner takes it up"| I
    R -->|"crossing only raises the chance"| I

    L --> S["Rival: what else split the same way at the same time?"]
    R --> S
    D --> S
    I --> S

    S --> P["Placebo: where should nothing happen?"]
    P --> K["Scope: who, where, when, what change?"]
    K --> V["A claim no wider than the evidence"]
```

### Side-by-Side Discrimination Table

**Which design?**

| Design | Use it when | It works only if | Typical failure | Whom it tells you about |
| --- | --- | --- | --- | --- |
| **Lottery** | A draw decided who got the offer | The draw was fair and you compare like tickets | Comparing across ticket types; comparing users with non-users | People who entered the draw |
| **Cutoff** | A firm score, age or size line decides | Nobody can precisely push across, and nothing else switches at the line | Gaming, or a second benefit at the same line | People near the line |
| **Twin town** | A policy starts in one place and not another | Without the policy, both would have **changed** alike | A bad-year start, different trends, spillover | The treated place, in that period |
| **Instrument** | A nudge shifts uptake but does not force it | It moves uptake, is as-if random and has one door | A side door, or hidden traits linked to the nudge | People the nudge moved |

**Which check?**

| Check | What it asks | What passing does **not** show |
| --- | --- | --- |
| **Balance check** | Were the groups alike on traits fixed beforehand? | That unmeasured traits match, or that nothing else happened afterwards |
| **Gaming check** | Are counts and earlier traits smooth at the line? | That no other rule uses the same line |
| **Earlier-trends check** | Did treated and twin move alike before? | That they would have kept doing so |
| **Placebo test** | With treatment absent and the suspect present, is the gap about zero? | Much, if the test is small or cannot see the suspect |
| **p-value** | Would a gap this large be surprising if luck alone were at work? | That the comparison is free of bias |

### Interleaved Practice Set

> [!question] Problem 1: The gym voucher  
> A city gives gym vouchers by lottery to 1,000 of 2,000 applicants. Among winners, 60% go regularly; among losers, 20% do. Winners average 6.0 sick days a year and losers 6.8.
>
> A report compares regular gym-goers with everyone else and finds a gap of 3 sick days. What is your estimate of the effect, and whom does it describe?

> [!check]- Answer & Why  
> **Do not use the 3-day gap.** People chose whether to go, so health and motivation are mixed into it.
>
> Start with the draw:
>
> - Outcome gap: $6.0 - 6.8 = -0.8$ sick days
> - Uptake gap: $0.60 - 0.20 = 0.40$
> - Ratio: $-0.8 / 0.40 = -2.0$ sick days
>
> Regular gym use cuts about 2 sick days **for people who go regularly because they won**. It says little about people who would go anyway or would never go.
>
> This needs one door. If the voucher also came with a free health check, winning could reduce sick days without any gym visits, and the ratio would no longer measure the gym alone.

> [!question] Problem 2: Laptops below 50  
> This year, students scoring below 50 get a laptop **and** tutoring. Those at 45–49 later score 7 points higher than those at 50–54, despite starting just below them. Last year the same line gave tutoring but no laptops, and the gap was 4 points in the same direction.
>
> What can you say about laptops?

> [!check]- Answer & Why  
> The 7-point gap belongs to the **package**, since two things switch at the same line.
>
> Last year works as a placebo: laptops absent, tutoring present. The expected gap for "it was all laptops" reasoning would be zero, but it was 4.
>
> A working estimate for laptops is $7 - 4 = 3$ points. It assumes that tutoring would have produced the same 4 points this year, that the two effects simply add, and that nothing else changed at the line. If laptops make tutoring work better, the 3 points includes that teamwork.
>
> Before believing it, check for scores bunching just below 50, especially once laptops were announced. The result concerns students near 50, not top scorers.

> [!question] Problem 3: The helmet campaign  
> Town A started a helmet campaign in 2024, right after a terrible 2023. Town B had no campaign.
>
| Head injuries | 2021 | 2022 | 2023 | 2024 |
| --- | --- | --- | --- | --- |
| Town A | 52 | 50 | 80 | 50 |
| Town B | 40 | 40 | 40 | 30 |
>
> The mayor says the campaign prevented 20 injuries. Do you agree?

> [!check]- Answer & Why  
> The mayor's arithmetic is $(50 - 80) - (30 - 40) = -20$. The **starting point** is the problem.
>
> The campaign was a response to an unusual spike, so much of the fall may be regression to the mean. Against A's 2021–22 average of 51, A changed by $-1$ while B changed by $-10$. That version gives $-1 - (-10) = +9$.
>
> This does not show that the campaign caused injuries. It shows that the answer swings widely with the baseline, so these data give no solid support for a benefit.
>
> Also ask why B fell in 2024. If A's campaign reached B's residents, B is no longer an untreated twin. If something unrelated happened only in B, it is a poor stand-in.

> [!question] Problem 4: "The placebo passed"  
> A study uses living near a college as a nudge toward attending. Nearby residents attend more and earn 3,000 more per year. As a placebo, the authors compare near and far among 40 people who left school too early to attend. The gap is 200, with a plausible range of $-4{,}800$ to $5{,}200$. They report "no significant side door." Are you reassured?

> [!check]- Answer & Why  
> **No.** The placebo's range includes zero, but it also includes 3,000, which is the whole gap being explained. A side door from better local jobs could account for all of it, and this test could easily miss that.
>
> "Not significant" is not the same as "shown to be about zero." You need a larger placebo group whose range is narrow around zero. You would also ask whether early leavers work in the same job market as the people who could attend.
>
> A huge main sample would not help: it shrinks luck in the 3,000, not bias from where people live.

### Novel Transfer Challenge

> [!question] The fertilizer coupon  
> In early 2024, Province X announces fertilizer coupons for farms **under 2 hectares**. Neighbouring Province Y offers none. In both provinces, an older irrigation rule also favours farms under 2 hectares. It was assigned from the 2023 land registry and has not been updated.
>
> Yield gaps are "just under minus just over," in tonnes per hectare.
>
> **Using current registered size:**
>
> - X's gap was 0.2 in 2023 and 0.8 in 2024.
> - In 2024, coupon use is 50% just under the line and 0% just over.
> - Farms just under rose from 400 to 520; farms just over fell from 400 to 280.
>
> **Using each farm's 2023 size:**
>
> - X's 2024 gap is 0.55.
> - Coupon use is 50% for farms originally under and 15% for farms originally over.
> - Y's gap was 0.2 in both years.
>
> The minister says: "Coupons raise yields by 1.2 tonnes per hectare on every farm." What do you conclude?

> [!check]- Answer & Why  
> **1. Find the minister's number.** The gap changed by $0.8 - 0.2 = 0.6$, and $0.6 / 0.5 = 1.2$.
>
> **2. Check for gaming.** The counts show about 120 farms moving under the line, probably by splitting or re-registering land. Current size is now partly a choice, so the two sides may differ in hidden ways.
>
> **3. Go back to a sorting they could not steer.** The 2023 sizes were recorded before the announcement. Use them as the nudge, even though some farms later moved.
>
> **4. Remove the rival.** The irrigation rule uses the same line. Its 2023 gap was 0.2, so the change linked to coupons is $0.55 - 0.2 = 0.35$. Y's steady 0.2 supports, but cannot prove, that the irrigation gap would have stayed put.
>
> **5. Divide by the uptake gap.** $0.35 / (0.50 - 0.15) = 0.35 / 0.35 = 1.0$ tonne per hectare.
>
> **6. Limit the claim.** A better estimate is about 1.0, for Province X farms near 2 hectares that used coupons because of their original size, in 2024. It does not cover every farm.
>
> **What could still break it:** splitting a farm might change yields by itself, which would be a second door. Compare farms that split without using coupons, remembering that they chose this and may differ from other farms.

**Carry out of this chapter:** *Who could choose, what else moved with the split, and whom does the answer describe?*


# Regression Headlines and the Unaided Verdict

## The Line Through the Cloud

## The Line Through the Cloud

### Advance Organizer

**Where you are:** Chapter 9 of 10, on regression headlines. A **regression** is a method that draws a summary line through data.

**What you bring:** You can average a group, say who each dot in a scatterplot is, and tell apart descriptive, predictive and causal claims.

**Problem solved:** Headlines say "Each extra X is **associated with** more Y." By the end, you can sketch the line behind that sentence, work out its number, and say what it does and does not claim.

> [!question] Entry Prediction  
> Remember "Reminder Users Study More!"? A follow-up says: *"Each extra daily reminder is associated with 6 more minutes of study."*
>
> Ana uses 0 reminders. She is about to switch on 4. Which statement does the headline support?
>
> - **A.** Ana will study about 24 more minutes.
> - **B.** Students with 4 reminders average about 24 more minutes than students with none.
> - **C.** Both.
>
> Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **B.** The headline compares *different students* who have different numbers of reminders. A and C describe what happens when *one student changes*, which is a causal claim. The sentence "associated with" does not make that claim.

### Concrete-to-Abstract Model

#### Concrete: fifteen students

Each dot will be **one student**. These are invented teaching data.

| Reminders per day (X) | Minutes studied by each student (Y) | Group average |
| --- | --- | --- |
| 0 | 9, 18, 36 | 21 |
| 1 | 11, 19, 45 | 25 |
| 2 | 17, 27, 52 | 32 |
| 3 | 21, 45, 51 | 39 |
| 4 | 27, 49, 53 | 43 |

The groups overlap a lot. One student with no reminders studies 36 minutes, while one with four reminders studies only 27. Yet the *averages* climb steadily.

#### Representational: averages, then a ruler

First mark the average of each column. Then lay a ruler so that it runs close to those five averages.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 380" role="img" aria-label="Scatterplot of reminders against study minutes with group averages and a fitted line (svg_diagram)">  
<title>A line through the group averages (svg_diagram)</title>  
<rect x="0" y="0" width="560" height="380" fill="`#ffffff`" />  
<text x="280" y="22" text-anchor="middle" font-size="14" fill="`#111111`">Line through group averages (svg_diagram)</text>  
<text x="280" y="40" text-anchor="middle" font-size="12" fill="`#333333`">circle = one student · square = group average</text>  
<line x1="60" y1="320" x2="540" y2="320" stroke="`#333333`" />  
<line x1="60" y1="320" x2="60" y2="50" stroke="`#333333`" />  
<g font-size="12" fill="`#333333`" text-anchor="middle">  
<text x="90" y="340">0</text><text x="195" y="340">1</text><text x="300" y="340">2</text><text x="405" y="340">3</text><text x="510" y="340">4</text>  
<text x="300" y="362">Reminders per day</text>  
<text x="45" y="324">0</text><text x="45" y="234">20</text><text x="45" y="144">40</text><text x="45" y="54">60</text>  
<text x="17" y="185" transform="rotate(-90 17 185)">Minutes studied</text>  
</g>  
<g fill="`#8a8a8a`">  
<circle cx="90" cy="279.5" r="4" /><circle cx="90" cy="239" r="4" /><circle cx="90" cy="158" r="4" />  
<circle cx="195" cy="270.5" r="4" /><circle cx="195" cy="234.5" r="4" /><circle cx="195" cy="117.5" r="4" />  
<circle cx="300" cy="243.5" r="4" /><circle cx="300" cy="198.5" r="4" /><circle cx="300" cy="86" r="4" />  
<circle cx="405" cy="225.5" r="4" /><circle cx="405" cy="117.5" r="4" /><circle cx="405" cy="90.5" r="4" />  
<circle cx="510" cy="198.5" r="4" /><circle cx="510" cy="99.5" r="4" /><circle cx="510" cy="81.5" r="4" />  
</g>  
<line x1="90" y1="230" x2="510" y2="122" stroke="`#1f5fbf`" stroke-width="3" />  
<g fill="`#111111`">  
<rect x="85" y="220.5" width="10" height="10" /><rect x="190" y="202.5" width="10" height="10" /><rect x="295" y="171" width="10" height="10" /><rect x="400" y="139.5" width="10" height="10" /><rect x="505" y="121.5" width="10" height="10" />  
</g>  
<path d="M 247.5 189.5 L 457.5 189.5 L 457.5 135.5" fill="none" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="6 4" />  
<g font-size="12" fill="`#c0392b`">  
<text x="352" y="207" text-anchor="middle">run = 2 reminders</text>  
<text x="464" y="168">rise = 12</text>  
</g>  
</svg>

#### Abstract: three ideas

**1. Fitted line.** This is the ruler line, "fitted" to the data. Read it as a **smoothed average of Y at each X**. Small groups have jumpy averages, and the line irons out the jumps. When group sizes differ, bigger groups get more say.

A spreadsheet uses a precise rule to pick its line. For these dots its steepness is 5.8, so our ruler line is close.

**2. Slope.** The slope is the line's steepness. Pick two points **on the line**, then divide the change in height (**rise**) by the change sideways (**run**):

$$
\text{slope}=\frac{\text{rise}}{\text{run}}=\frac{41-29}{3.5-1.5}=\frac{12}{2}=6 \text{ minutes per reminder}
$$

The whole line is: estimated average minutes $= 20 + 6 \times$ reminders. The 20 is the line's height at zero reminders.

**3. "Associated with."** This means the average of Y differs between people who have different values of X.

> **Invariant:** A slope says, "People who differ by 1 in X differ by about this much in Y, on average."

| Claim kind | What this line offers |
| --- | --- |
| Descriptive: what do we see? | Yes. It summarizes these students. |
| Predictive: what would I guess for a similar student? | A rough guess, with wide spread around it. |
| Causal: what would changing X do? | The line alone cannot say. |

#### What the line cannot see

The data show who *had* reminders. They do not show why. Motivated students might switch on more reminders **and** study more anyway.

```mermaid
flowchart TD
    M["Motivation (not recorded)"] --> R["Reminders switched on"]
    M --> S["Minutes studied"]
    R -. "effect unknown" .-> S
```

Motivation is a **confounder**: a common cause of both X and Y. The same upward line can appear whether the dotted arrow helps, hurts or is absent.

### Worked → Faded Practice + Misconception Repair

#### Worked example

**Headline:** "Each weekly gym visit is associated with fewer sick days."

| Gym visits per week | People | Average sick days per year |
| --- | --- | --- |
| 0 | 200 | 10 |
| 1 | 150 | 8 |
| 2 | 100 | 7 |
| 3 | 50 | 6 |
| 4 | 6 | 6 |

**Step 1: Name the dot.** One dot is one person. *Why:* the slope will compare people.

**Step 2: Read the averages and group sizes.** Sick days mostly fall as visits rise. *Why sizes matter:* the last average comes from only 6 people, so it can swing widely by luck.

**Step 3: Lay the ruler.** A reasonable line runs from $(0, 10)$ to $(4, 4)$. *Why it misses the last average:* the larger groups deserve more say.

**Step 4: Compute rise over run.**

$$
\frac{4-10}{4-0}=\frac{-6}{4}=-1.5
$$

*Why the minus sign:* the line goes down.

**Step 5: Translate.** "People who go one more time per week have, on average, about 1.5 fewer sick days a year." *Why this wording:* it compares people and promises nothing to any one person.

**Step 6: Name a rival.** Underlying health could affect both gym visits and sick days. This is healthy-user bias, so the causal claim is not established.

#### Faded practice

A study of adults records evening phone use (hours) and sleep (hours). Its fitted line passes through $(1, 8.0)$ and $(5, 6.4)$. Each dot is one adult.

> [!question] Your turn
>
> 1. Compute the slope. Give it in minutes of sleep per extra hour of phone use.
> 2. Write one correct "associated with" sentence.
> 3. Judge this rewrite: "Put your phone down one hour earlier and you'll gain 24 minutes of sleep."

> [!check]- Answer & Why
>
> 1. $\frac{6.4-8.0}{5-1}=\frac{-1.6}{4}=-0.4$ hours, which is $-0.4 \times 60 = -24$ minutes. It is negative because the line falls.
> 2. "Adults who use their phones one hour longer in the evening sleep about 24 minutes less, on average."
> 3. Not supported by the line. It turns a comparison between adults into a change within one adult. Stress, for example, could lead to both more phone use and less sleep.

#### Misconception repair: "The slope tells me what will happen if I change my X"

**Why it tempts:** "Each extra reminder" sounds like adding a reminder to one person.

**Why it is wrong:** The slope compares different people. To see it break, imagine a world with 100 students at each reminder level. Suppose motivation is the only common cause.

| Reminders | Low-motivation average | High-motivation average | Share highly motivated | Everyone's average |
| --- | --- | --- | --- | --- |
| 1 | 18 | 50 | 25% | **26** |
| 2 | 16 | 48 | 50% | **32** |
| 3 | 14 | 46 | 75% | **38** |

For the first row, the overall average is $0.75 \times 18 + 0.25 \times 50 = 26$.

- **Pooled together:** each extra reminder goes with **6 more** minutes.
- **Within either motivation group:** each extra reminder goes with **2 fewer** minutes.

This is Simpson's paradox. In this world, adding reminders *lowers* study time, even though the overall line rises. The overall line is still a correct description. The mistake is reading it as an instruction.

Even a true average effect would not tell you Ana's own effect, because we never see her both with and without the change.

#### Two false rescues

**"The study had 150,000 students."** More students make the line wiggle less from sample to sample. They do not remove the motivation confounder. You can get a very precise estimate of a misleading comparison.

**"The slope had p < 0.05."** This means that if nothing were going on, a slope at least this steep would appear in under 5% of shuffles. It does not give the chance that the claim is true, and it does not show cause.

#### When can a slope support a causal claim?

The design of the study decides this. The arithmetic of the line is the same each time.

| How students got their reminders | What the slope can support | Limits |
| --- | --- | --- |
| They chose | A comparison of different students | Confounding can inflate, mask or flip it |
| Random assignment | The average effect of being *assigned* more reminders | Applies to similar students and the amounts tested; dropout or spillover can damage it |
| Natural experiment, such as an outside default that is "as-if random" | An effect for those whose reminders the default moved | Needs the as-if-random and one-door conditions to be believable |

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In your own words: how can an upward line appear when reminders do nothing at all?

> [!check]- Answer & Why  
> Motivation raises both the number of reminders chosen and the minutes studied. So the high-reminder groups contain more motivated students. Their averages are higher because of *who is in them*, and no arrow from reminders to studying is needed.

> [!question] 2. New headline  
> Across 50 towns, X is km of bike lane per 10,000 residents and Y is the percentage of residents who cycle to work. The fitted line passes through $(2, 5\%)$ and $(10, 9\%)$.
>
> A headline says: "Build 4 more km per 10,000 residents and 2% more of your neighbors will cycle."
>
> Find the slope, say who each dot is, rewrite the headline, and name one rival explanation.

> [!check]- Answer & Why  
> **Slope:** $\frac{9-5}{10-2}=0.5$ percentage points per extra km per 10,000 residents.
>
> **Dot:** one town, not one person.
>
> **Rewrite:** "Towns with 4 more km of lane per 10,000 residents have cycling shares about 2 *percentage points* higher, on average."
>
> **Rival:** flat ground could make lanes easier to build and cycling easier to do. The line compares towns, so it does not show what building lanes would do in your town.
>
> **Wording:** "2% more" is unclear, because it could mean a relative change. The line gives a percentage-point difference.

### Retention Anchors

**Core ideas**

- **Fitted line:** a smoothed average of Y at each X.
- **Slope:** rise divided by run, using points on the line, with units.
- **Associated with:** people who differ in X differ in average Y.

**Causal edges**

- X → Y is *one possible* reason for a slope.
- X ← confounder → Y can also produce, hide or reverse it.

**Boundaries**

- A slope about groups of people is not a forecast for one person's change.
- A bigger sample reduces noise, not bias.
- A small p-value is not proof of truth or cause.
- Causal support comes from how X was set, and it keeps the limits of that design.

**One sentence to carry:** *Read a slope as "people who differ," then ask what else differs between them.*

**Next:** what a headline means when it says it "controlled for age."

## 'Controlling for Age': What It Really Does

## 'Controlling for Age': What It Really Does

### Advance Organizer

**Where this fits.** You can already read a fitted line's slope as "how much higher the average outcome is for each one-unit step in X." Headlines often add a reassuring phrase: *"...even after controlling for age."* This unit shows what that phrase does, using only counting and averaging.

**Two refreshers:**

- **The line through the cloud (ch09.it01):** a slope is rise over run, and it describes an association, which may or may not be causal.
- **Rebuilding a fair overall rate (ch02.it05):** you can compare groups fairly by averaging their slice-by-slice results using the same mix of slices for both.

**Vocabulary.** "Controlled for age," "adjusted for age" and "holding age fixed" mean the same thing here. An **age band** is an age range, such as 40 to 59.

> [!question] Entry Prediction  
> In an invented town, researchers study 1,200 adults. The headline says: *"Each daily cup of coffee is linked to 0.85 more doctor visits a year."* A footnote adds: *"After controlling for age, the figure is 0.2."*
>
> Which reading is best? Pick one and write one reason.
>
> - **A.** Coffee causes 0.2 extra visits per cup, because age has been removed.
> - **B.** 0.2 is what remains after comparing people of similar recorded age. Other differences may still be inside it.
> - **C.** 0.85 is better, because it uses everyone without slicing them up.

> [!check]- Answer & Why  
> **B.** Adjustment makes the compared people more alike on the thing that was adjusted for. It does not make them alike on everything else, so A claims too much. C is wrong because 0.85 also uses a comparison in which the coffee drinkers are much older.

---

### Intuition to Formalism

#### Concrete: the broken comparison

Half the town drinks no coffee and half drinks 2 cups a day.

| Group | People | Average visits per year |
| --- | --- | --- |
| 0 cups | 600 | 3.0 |
| 2 cups | 600 | 4.7 |

The slope is the rise divided by the run:

$$
\frac{4.7-3.0}{2-0}=0.85 \text{ visits per cup}
$$

Now look at who is in each group.

| Age band | 0 cups | 2 cups |
| --- | --- | --- |
| Under 40 | 300 | 100 |
| 40 to 59 | 200 | 200 |
| 60 and over | 100 | 300 |

Only 100 of the 600 non-drinkers are 60 or over, compared with 300 of the 600 drinkers. Older people here both drink more coffee and visit doctors more. That is a **fork**: one cause with two effects.

```mermaid
graph LR
    A["Age"] --> C["Cups of coffee"]
    A --> V["Doctor visits"]
    C -. "effect in question" .-> V
```

#### Representational: the sorting tray

Picture a tray with one compartment per age band. Drop each person into the matching compartment. Then, **inside each compartment only**, put coffee drinkers on one side and non-drinkers on the other.

<!-- tapestry-visual:start id=ch09.it02.v1 -->
![Three-compartment tray sorted by age band. Each compartment separates non-drinkers from coffee drinkers, while moon tags for short sleep and coin tags for higher income remain scattered inside, with more moons among drinkers.](Attachments/ch09_it02_v1.webp)
*Sorting by age band leaves everything you did not sort on, such as sleep and income, still mixed inside each compartment.*
<!-- tapestry-visual:end id=ch09.it02.v1 -->

The moon and coin tags stand for short sleep and income. The tray sorts by age band and ignores both. The picture has one limit: you can *see* the tags, but a real researcher who never asked about sleep or income has no tags to look at.

#### Worked example: adjusting by hand

**Step 1. Sort into bands, and find the average visits for each side.**

**Step 2. Find the slope inside each band.** *Why:* both sides are in the same band, so a difference *between bands* cannot create this gap.

| Age band | 0 cups: average | 2 cups: average | Slope per cup |
| --- | --- | --- | --- |
| Under 40 (400 people) | 2.0 | 2.4 | $0.4 \div 2 = 0.2$ |
| 40 to 59 (400 people) | 3.0 | 3.6 | $0.6 \div 2 = 0.3$ |
| 60 and over (400 people) | 6.0 | 6.2 | $0.2 \div 2 = 0.1$ |

**Step 3. Combine the slopes, weighting by band size.** *Why:* a band with more people should count for more.

$$
\frac{400(0.2)+400(0.3)+400(0.1)}{1200}=0.2
$$

**Step 4. Name what no band captured.** Sleep, income, and anything else not sorted on.

#### Abstract: the rule

The **adjusted slope** is found by comparing within slices and then combining those comparisons. With $n$ for the number of people in a band and $s$ for the slope inside it:

$$
\text{adjusted slope}=\frac{n_1s_1+n_2s_2+n_3s_3}{n_1+n_2+n_3}
$$

Regression software (the tool that fits the lines) does the same kind of job with its own weights, giving more say to bands where the coffee groups are closer in size. Here it would report about 0.21 instead of 0.2.

It usually prints **one** slope. If the bands had very different slopes, that single number would hide the difference.

#### Your turn: a faded example

> [!question] Phones and sleep  
> A study compares people using a phone 1 hour or 3 hours each evening. The outcome is poor-sleep nights per month. The unadjusted slope is about 1.6 nights per hour.
>
| Age band | 1 hour | 3 hours |
| --- | --- | --- |
| Under 30 | 100 people, 6 nights | 300 people, 8 nights |
| 30 and over | 300 people, 3 nights | 100 people, 4 nights |
>
> (1) Find each band's slope. (2) Combine them. (3) Name one thing no band captured.

> [!check]- Answer & Why
>
> 1. Under 30: $(8-6)\div 2=1.0$. Aged 30 and over: $(4-3)\div 2=0.5$.
> 2. Each band has 400 people, so $(400 \times 1.0+400\times 0.5)\div 800=0.75$.
> 3. Stress is one example. If stressed people use phones longer and also sleep worse for other reasons, 0.75 is still too high.
>
> The drop from about 1.6 to 0.75 shows that age mix accounted for much of the raw slope. It does not show that the remaining 0.75 is caused by phones.

---

### First-Principles Mechanism & Misconceptions

**Why adjustment works at all.** A confounder creates a false or distorted link because the groups differ on it. Inside a slice where both groups have the same value, that difference is gone. Adjustment therefore works only as far as the slices really do hold the value the same, and only for things that were sliced.

> [!question] Predict before reading on  
> The researchers "controlled for age." Is age confounding now fully gone?

> [!check]- Answer & Why  
> **Not necessarily.** It depends on how finely age was recorded and used. The next section shows the same town giving a different adjusted slope with wider bands.

#### Leak 1: crude measurement

Suppose the researchers had used only two bands, "under 60" and "60 and over." Merging the two younger bands gives this:

| Band | 0 cups | 2 cups | Slope per cup |
| --- | --- | --- | --- |
| Under 60 (800 people) | 500 people, 2.4 | 300 people, 3.2 | 0.4 |
| 60 and over (400 people) | 100 people, 6.0 | 300 people, 6.2 | 0.1 |

$$
\frac{800(0.4)+400(0.1)}{1200}=0.3
$$

The same people now give **0.3** instead of 0.2. Within "under 60," the drinkers are still older: 200 of 300 drinkers are aged 40 to 59, compared with 200 of 500 non-drinkers.

| Method | Slope per cup |
| --- | --- |
| No adjustment | 0.85 |
| Two age bands | 0.3 |
| Three age bands | 0.2 |

This is **leftover confounding from crude measures**: the right variable was adjusted for, but too roughly. Three bands can leak too, since drinkers aged 40 to 59 might lean toward 59. The same applies to recording smoking as just "yes or no," which lumps 2 a day with 30 a day.

Finer bands help with this leak, but each band then holds fewer people, so its slope gets noisier. A band with no non-drinkers at all offers no comparison.

#### Leak 2: the omitted variable

An **omitted variable** is one left out of the adjustment. It distorts the slope when it is tied to coffee amount *within the bands* and also affects doctor visits.

Suppose that in this town, night-shift work causes short sleep, which leads people both to drink more coffee and to visit doctors more. (We assume the coffee is not what causes the short sleep.) Here is the hidden contents of the 40 to 59 compartment:

| 40 to 59 | Short sleep | Enough sleep | Everyone |
| --- | --- | --- | --- |
| 0 cups | 40 people, 3.8 | 160 people, 2.8 | 200 people, 3.0 |
| 2 cups | 100 people, 4.1 | 100 people, 3.1 | 200 people, 3.6 |

Short sleepers make up 40 of 200 non-drinkers but 100 of 200 drinkers. Compare like with like on sleep:

- Short sleep: $(4.1-3.8)\div 2=0.15$
- Enough sleep: $(3.1-2.8)\div 2=0.15$

The band's slope was 0.3, and **half of it was sleep**. The researchers could not draw this table, because they never asked about sleep.

```mermaid
graph LR
    A["Age: recorded"] --> C["Cups of coffee"]
    A --> V["Doctor visits"]
    S["Short sleep: not recorded"] --> C
    S --> V
    C -. "effect in question" .-> V
```

**Which way does it push?**

| The omitted trait goes with more coffee and... | The adjusted slope is... |
| --- | --- |
| more visits | too high |
| fewer visits | too low, possibly hiding or flipping an effect |

#### Refuting the tempting repairs

> [!question] Would more data or a small p-value fix it?  
> A new study has 120,000 people instead of 1,200. It asks the same questions, gets an adjusted slope of 0.2 again, and reports $p<0.05$. Has it shown that coffee causes more visits?

> [!check]- Answer & Why  
> **No.**
>
> - **A larger sample** shrinks the luck margin. It adds no information about sleep, so it can give a very precise estimate that is still biased.
> - **$p<0.05$** means that if nothing were going on, a result at least this extreme would turn up less than 5% of the time. (In a shuffle test, you would shuffle coffee labels *within* each age band.) It does not give the chance that the claim is true, and it does not test for omitted variables.
> - **The adjusted slope** is still a correlation, meaning an association. Adjusting removes some rival explanations, not all of them.
>
> **Repair:** say "Among people in the same age band, each daily cup was associated with about 0.2 more visits a year."

#### Where each approach stops

| Approach | How it handles unrecorded traits | Where it can break |
| --- | --- | --- |
| Regression adjustment | Does not handle them, except as far as they travel with recorded ones | Omitted variables, crude measures, slices with no comparison |
| Randomized experiment | Random assignment balances them on average | Chance imbalance in small groups, dropout, filtering after assignment, spillover; results may not carry to other people or doses |
| Natural experiment | Relies on assignment being "as-if random" | People gaming the rule, a second change at the same time; effect may apply only to those near the cutoff or moved by the nudge |

---

### Contrasting Cases

**Case 1: the link shrinks.** Coffee and visits went from 0.85 to 0.2.

**Case 2: the link flips.** Another invented town compares weekly walking with days of knee ache per month.

| Age band | 0 hours of walking | 4 hours of walking | Slope per hour |
| --- | --- | --- | --- |
| Under 50 | 300 people, 4 days | 100 people, 2 days | −0.5 |
| 50 and over | 100 people, 10 days | 300 people, 8 days | −0.5 |
| **Everyone pooled** | 400 people, 5.5 days | 400 people, 6.5 days | **+0.25** |

Pooled, walkers ache more. Within both bands, walkers ache less. This is **Simpson's paradox**: the walkers are mostly older. The adjusted slope is −0.5. That still does not prove walking helps, since past injuries and body weight were not held fixed.

**Non-example: "weighted to match the national age mix."** A survey counts some age bands more heavily so that the whole sample resembles the country. This addresses *who the sample represents*. By itself it does not compare drinkers with non-drinkers of the same age, so it is not controlling for age in the sense used here.

| Question to ask | Cases 1 and 2 | Non-example |
| --- | --- | --- |
| Are coffee or walking groups compared *inside* age bands? | Yes | No |
| What is being fixed? | An unfair comparison between groups | A mismatch between sample and population |

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Explain "controlled for age" to a friend in three steps. Then name two ways confounding can survive it.

> [!check]- Answer & Why  
> Sort people into age bands, find the slope inside each, and combine the slopes. Confounding can survive because age was measured or grouped too roughly, or because another confounder was left out. Both happen because adjustment only equalizes what was recorded, as finely as it was used.

> [!question] 2. Discrimination  
> Label each as crude measure, omitted variable, or neither.
>
> - **(a)** A study adjusts for smoking, recorded only as "ever" or "never."
> - **(b)** A study of a pill adjusts for age. Doctors gave the pill to sicker patients, and illness severity was not recorded.
> - **(c)** A "randomized controlled trial" assigns the pill by coin flip.

> [!check]- Answer & Why
>
> - **(a) Crude measure.** Smoking was included, but light and heavy smokers are lumped together.
> - **(b) Omitted variable.** This is confounding by indication. It would tend to make the pill look worse than it is.
> - **(c) Neither.** "Controlled" here means there is a comparison group. Random assignment balances severity and other traits on average, without needing to record them.

> [!question] 3. Novel transfer  
> A headline says: *"Tutoring raises scores, even after controlling for earlier grades."* Scores are compared for 0 or 5 hours of tutoring a week.
>
| Earlier grades | 0 hours | 5 hours |
| --- | --- | --- |
| Weaker | 100 students, score 50 | 300 students, score 60 |
| Stronger | 300 students, score 70 | 100 students, score 75 |
>
> Find the unadjusted and adjusted slopes. Then judge the word "raises."

> [!check]- Answer & Why  
> **Unadjusted:** the 0-hour average is $(100\times50+300\times70)\div400=65$. The 5-hour average is $(300\times60+100\times75)\div400=63.75$. The slope is $(63.75-65)\div5=-0.25$ points per hour.
>
> **Adjusted:** the band slopes are $10\div5=2$ and $5\div5=1$. With 400 students in each, the combined slope is **1.5**.
>
> Tutoring looked harmful because weaker students sought it more often. But **"raises" is not established**:
>
> - Two grade bands are crude. If tutored students were weaker *even within a band*, 1.5 would be too low.
> - Motivation is omitted. If keen students seek tutoring and would score higher anyway, 1.5 would be too high.
>
> These can push in opposite directions, so the net error is unknown from this table. A fair wording is "associated with higher scores among students with similar earlier grades."

> [!question] 4. Spiral link: a common case mix  
> Return to the coffee town. Give **both** coffee groups the same age mix, 400 people in each band, as in ch02.it05. Find each group's adjusted average and the slope.

> [!check]- Answer & Why  
> With equal band sizes, take the plain average of the three band results.
>
> - 0 cups: $(2.0+3.0+6.0)\div3\approx3.67$
> - 2 cups: $(2.4+3.6+6.2)\div3\approx4.07$
>
> The gap is 0.4, so the slope is $0.4\div2=0.2$. It matches the combined band slopes. Splitting into like-with-like slices (ch02.it03) and rebuilding with one shared mix (ch02.it05) is the hand version of adjustment.

---

### Retention Anchors

**Primitives**

- **Adjusted slope:** slope inside each slice, then a weighted combination.
- **Leftover confounding from crude measures:** the variable was included, but too roughly.
- **Omitted variable:** left out of the adjustment; it distorts when tied to both X (within slices) and Y.

**Causal edges**

- Age → coffee and age → visits: slicing by age reduces this distortion.
- Short sleep → coffee and short sleep → visits: slicing by age leaves whatever part of this is not tied to age.

**Refuted misconceptions**

- ~~"Controlled for" means confounding is gone.~~ It is reduced only for what was recorded, as finely as it was used.
- ~~An adjusted link is a causal link.~~ It is still an association.
- ~~A bigger sample removes bias.~~ It mainly shrinks luck.
- ~~$p<0.05$ means the claim is true.~~ It speaks to the "nothing is going on" story, not to omitted variables.

**One line to carry:** *Controlled for what, measured how finely, and what stayed mixed inside the compartments?*

## Where the Line Breaks

## Where the Line Breaks

### Advance Organizer

In *The Line Through the Cloud* you saw that a fitted line is a smoothed average of Y at each X, and that its slope is rise over run.

A headline usually keeps only the slope: "each extra unit of X goes with this much more Y." This unit shows three ways that one number can mislead:

- The claim reaches past the data.
- The real pattern bends.
- One unusual point drives the line.

You can check all three by hand. The next unit turns from the shape of the line to what went into it.

> [!question] Entry Prediction  
> A gardener randomly assigns plots to get 0, 2 or 4 scoops of fertilizer. Average tomato yields are 10, 18 and 26 kg per plot.
>
> A headline says: "Each scoop adds 4 kg, so 10 scoops will give 50 kg."
>
> Pick one before opening the answer: **(A)** about 50 kg, **(B)** less than 50 kg, **(C)** this study does not tell us.

> [!check]- Answer & Why  
> **C.** The arithmetic $10 + 4 \times 10 = 50$ is correct, but no plot got more than 4 scoops. Nothing in the study shows what happens at 10.
>
> You may suspect B, since too much fertilizer can damage plants. That is a sensible worry from outside knowledge, but this study neither confirms nor measures it.

### Intuition to Formalism (Concreteness Fading)

#### 1. Reaching past the data

Suppose a second trial later tests larger doses under the same conditions.

| Scoops | 0 | 2 | 4 | 6 | 8 | 10 |
| --- | --- | --- | --- | --- | --- | --- |
| Line's forecast, $10 + 4 \times$ scoops (kg) | 10 | 18 | 26 | 34 | 42 | 50 |
| Measured average (kg) | 10 | 18 | 26 | 30 | 28 | 20 |
| Forecast minus measured | 0 | 0 | 0 | 4 | 14 | 30 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 345" width="100%" role="img" aria-label="A straight line fitted on 0 to 4 scoops is extended to 10 scoops, while later measurements rise, peak and fall">  
<title>Line stretched past the data (svg_diagram)</title>  
<rect x="0" y="0" width="520" height="345" fill="`#ffffff`" />  
<rect x="60" y="40" width="168" height="250" fill="`#e3f2e1`" />  
<line x1="60" y1="290" x2="490" y2="290" stroke="`#333333`" />  
<line x1="60" y1="290" x2="60" y2="30" stroke="`#333333`" />  
<g font-family="sans-serif" font-size="12" fill="`#222222`">  
<text x="290" y="18" text-anchor="middle" font-size="14">Stretched line vs. second trial (svg_diagram)</text>  
<text x="10" y="22">kg per plot</text>  
<text x="270" y="334" text-anchor="middle">Fertilizer (scoops per plot)</text>  
<text x="60" y="308" text-anchor="middle">0</text>  
<text x="144" y="308" text-anchor="middle">2</text>  
<text x="228" y="308" text-anchor="middle">4</text>  
<text x="312" y="308" text-anchor="middle">6</text>  
<text x="396" y="308" text-anchor="middle">8</text>  
<text x="480" y="308" text-anchor="middle">10</text>  
<text x="52" y="244" text-anchor="end">10</text>  
<text x="52" y="194" text-anchor="end">20</text>  
<text x="52" y="144" text-anchor="end">30</text>  
<text x="52" y="94" text-anchor="end">40</text>  
<text x="52" y="44" text-anchor="end">50</text>  
<text x="144" y="60" text-anchor="middle">first trial: 0 to 4</text>  
<text x="468" y="40" text-anchor="end">line says 50</text>  
<text x="488" y="214" text-anchor="end">measured: 20</text>  
</g>  
<line x1="60" y1="240" x2="228" y2="160" stroke="`#1f5fbf`" stroke-width="3" />  
<line x1="228" y1="160" x2="480" y2="40" stroke="`#1f5fbf`" stroke-width="3" stroke-dasharray="7,6" />  
<polyline points="228,160 312,140 396,150 480,190" fill="none" stroke="`#d95f02`" stroke-width="3" />  
<g fill="`#1f5fbf`"><circle cx="60" cy="240" r="5" /><circle cx="144" cy="200" r="5" /><circle cx="228" cy="160" r="5" /></g>  
<g fill="`#d95f02`"><circle cx="312" cy="140" r="5" /><circle cx="396" cy="150" r="5" /><circle cx="480" cy="190" r="5" /></g>  
</svg>

**Extrapolating beyond the data** means using a line to say something about X values smaller or larger than any it was built from. Here the data cover 0 to 4 scoops, and the 10-scoop claim is far outside.

The causal diagram shows why random assignment does not rescue the claim:

```mermaid
flowchart LR
    R["Random draw"] -->|"sets the dose"| F["Fertilizer dose, 0 to 4 scoops"]
    F -->|"changing dose shifts yield"| Y["Tomato yield"]
    O["Soil, sun, other traits"] --> Y
```

The random draw cuts other arrows into the dose, so the effect within 0 to 4 scoops is causal. But the arrow from dose to yield has **no shape**. It does not say the effect stays 4 kg per scoop at every dose.

#### 2. A bend forced straight

Now students are randomly assigned to rooms at five temperatures and solve puzzles.

| Room temperature (°C) | 14 | 18 | 22 | 26 | 30 |
| --- | --- | --- | --- | --- | --- |
| Average score | 40 | 70 | 80 | 70 | 40 |
| Best straight line | 60 | 60 | 60 | 60 | 60 |
| Score minus line | −20 | +10 | +20 | +10 | −20 |

The straight line is flat because each rise on the cool side is matched by a fall on the warm side. A headline could announce "temperature makes no difference," yet moving from 14 °C to 22 °C doubles the average score.

A **curved relationship forced straight** is a bending pattern summarized by one slope. The same results can give three different headlines:

| Rooms studied | Slope (points per degree) | Tempting headline |
| --- | --- | --- |
| 14 to 22 °C only | +5 | "Warmer is better" |
| 22 to 30 °C only | −5 | "Warmer is worse" |
| All five | 0 | "Temperature does not matter" |

The clue is in the last row of the first table. The gaps run below, above, above, above, below. Scattered luck tends to mix the signs without such an orderly arc.

**Hand check:** group X into bands, average Y in each band, and see whether each step up in X changes Y by about the same amount.

#### 3. One point that pulls

A chain reports: "Each extra $1,000 of ads goes with $2,000 more in weekly sales."

| Store | A | B | C | D | Flagship |
| --- | --- | --- | --- | --- | --- |
| Ad spend ($ thousands) | 1 | 1 | 3 | 3 | 12 |
| Weekly sales ($ thousands) | 4 | 6 | 4 | 6 | 26 |

The line a computer fits to all five is $\text{sales} = 1.2 + 2 \times \text{ads}$. Now cover the flagship with your thumb. The other stores average 5 at an ad spend of 1, and 5 at an ad spend of 3. Their slope is **zero**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 345" width="100%" role="img" aria-label="Four clustered stores show a flat line; adding one far flagship store produces a steep line">  
<title>One far store tilts the line (svg_diagram)</title>  
<rect x="0" y="0" width="520" height="345" fill="`#ffffff`" />  
<line x1="60" y1="290" x2="490" y2="290" stroke="`#333333`" />  
<line x1="60" y1="290" x2="60" y2="35" stroke="`#333333`" />  
<g font-family="sans-serif" font-size="12" fill="`#222222`">  
<text x="280" y="20" text-anchor="middle" font-size="14">One far store tilts the line (svg_diagram)</text>  
<text x="10" y="28">Sales</text>  
<text x="270" y="334" text-anchor="middle">Ad spend (thousands)</text>  
<text x="60" y="308" text-anchor="middle">0</text>  
<text x="120" y="308" text-anchor="middle">2</text>  
<text x="180" y="308" text-anchor="middle">4</text>  
<text x="240" y="308" text-anchor="middle">6</text>  
<text x="300" y="308" text-anchor="middle">8</text>  
<text x="360" y="308" text-anchor="middle">10</text>  
<text x="420" y="308" text-anchor="middle">12</text>  
<text x="480" y="308" text-anchor="middle">14</text>  
<text x="52" y="204" text-anchor="end">10</text>  
<text x="52" y="114" text-anchor="end">20</text>  
<text x="408" y="52" text-anchor="end">flagship (12, 26)</text>  
<text x="245" y="148" text-anchor="end">all 5 stores: slope 2</text>  
<text x="290" y="266">4 small stores: slope 0</text>  
</g>  
<line x1="75" y1="245" x2="435" y2="245" stroke="`#d95f02`" stroke-width="3" stroke-dasharray="7,6" />  
<line x1="60" y1="279.2" x2="435" y2="54.2" stroke="`#1f5fbf`" stroke-width="3" />  
<g fill="`#222222`"><circle cx="90" cy="254" r="5" /><circle cx="90" cy="236" r="5" /><circle cx="150" cy="254" r="5" /><circle cx="150" cy="236" r="5" /><circle cx="420" cy="56" r="5" /></g>  
</svg>

An **outlier** is a point far from the rest. Its **pull** is how much it changes the line. A point far out along X works like a hand on the end of a seesaw: a small group near the middle cannot resist the tilt.

Position matters. If that store had sales of 26 but an ad spend of 2, in the middle of the others, the slope would stay zero. The whole line would just shift up from 5 to 9.2.

#### The abstract rule

A slope is a summary of particular points. Trust its reading only as far as those points support it:

- **Range:** is the claimed X inside the values observed, with data near it?
- **Shape:** do equal steps in X bring roughly equal changes in average Y?
- **Pull:** does the slope survive covering any single unusual point?

The ad example also shows why "inside the range" needs "with data near it." No store spent between 3 and 12, so a forecast at 7 rests on nothing measured there.

### First-Principles Mechanism & Misconceptions

**Why the arithmetic never warns you.** The equation accepts any X and returns a number. The real process that turns X into Y can level off, reverse or hit a physical limit where you have no points. The line carries no record of where its data stopped.

#### Worked example

> A survey of adults taking 2,000 to 8,000 steps a day finds average sick days per year of 14 at 2,000 steps, 8 at 5,000 and 2 at 8,000. Headline: "Walk 30,000 steps and you will never be sick."

| Step | Work | Why this step |
| --- | --- | --- |
| Find the observed range | 2,000 to 8,000 steps | This is all the line was built from |
| Find the slope | $(2-14)/(8-2) = -2$ days per 1,000 steps | It states the pattern inside the range |
| Check the shape | 14, 8, 2: equal drops | A straight summary fits these averages |
| Locate the claim | 30,000 is 22,000 past the last data | This is extrapolation |
| Push the arithmetic | $2 - 2 \times 22 = -42$ days | A negative count shows the line has broken |

**Conclusion:** the headline is unsupported. An impossible answer is a helpful alarm, but its absence proves nothing: the 50 kg tomato forecast looked possible.

This survey also only observed people, so even the in-range slope is an association. Healthier people may simply walk more.

#### Faded example

> [!question] Your turn  
> Volunteers are randomly assigned 0 to 4 cups of coffee. Average typing speeds in words per minute are:
>
| Cups | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Speed | 40 | 50 | 58 | 58 | 50 |
>
> A headline draws a line from the first average to the last: "Each cup adds 2.5 words per minute, so 8 cups will add 20."
>
> Given: the observed range is 0 to 4 cups. You supply: (1) the change at each one-cup step, (2) what the shape tells you, (3) what the study says about 8 cups.

> [!check]- Answer & Why
>
> 1. The changes are +10, +8, 0 and −8.
> 2. The pattern bends: gains shrink, stop, then reverse. The figure of 2.5 blends large gains with a loss and describes none of the steps well.
> 3. Nothing was measured past 4 cups. The headline extrapolates, and it does so in the direction opposite to where the last measured step was heading.

#### Misconception: "The relationship keeps going"

> [!question] Predict  
> Children measured from ages 4 to 10 average 102 cm at age 4 and 138 cm at age 10, growing steadily. What does this line give for age 30? Would measuring a million children fix it?

> [!check]- Answer & Why  
> **Refute:** the slope is $(138-102)/6 = 6$ cm per year, so the line gives $102 + 6 \times 26 = 258$ cm. Growth stops in early adulthood, and the line cannot know that from ages 4 to 10.
>
> A million children would pin down the average growth from 4 to 10 very precisely. The forecast would still be about 258 cm. Larger samples shrink random noise, not the error of applying a pattern where it does not hold.
>
> **Repair:** "about 6 cm a year **between ages 4 and 10**." A claim outside that range needs data from outside it.

#### Two tempting shortcuts

- **"p < 0.05, so the line is right."** A small p-value says a slope this large would rarely appear under the "nothing is going on" story. It does not test whether the pattern is straight, whether one point drives it, or whether it continues.
- **"The line fits well, so X causes Y."** A straight, in-range slope with no dominant point can still come from confounding.

#### Boundary conditions

| Study design | What it can support | Where to stop |
| --- | --- | --- |
| Randomized trial | The effect across the doses and people tested | With only two doses, a straight line always joins them, so a bend between them is invisible |
| Cutoff comparison | The effect for people near the cutoff | It does not carry to people far away, and straight lines forced onto a curve can fake a jump at the cutoff |
| Adjusted regression | A slope comparing within slices | Adjusting for confounders does not add data outside the range, straighten a bend or remove an outlier's pull |

An outlier is **not** automatically an error to delete. Check that it was recorded correctly, ask why it differs, and report the slope with and without it. A real but unusual case can carry useful information.

### Contrasting Cases

| Case | What you see | Diagnosis |
| --- | --- | --- |
| Olympic 100 m times. A 2004 article in *Nature* extended the trend lines and projected women overtaking men around 2156 | Lines stretched about 150 years; extended far enough, they reach zero seconds | **Extrapolation** |
| A medicine's benefit rises quickly at low doses, then levels off; a report quotes one gain per milligram | The average gain overstates the benefit of adding more at high doses | **Bend forced straight** |
| Across 20 towns, more gyms go with higher income; without one very rich city the slope vanishes | One place supplies the trend | **Outlier pull** |
| **Non-example:** students randomly get 0, 10, 20 or 30 minutes of tutoring and average 60, 63, 66, 69; no single student drives the pattern. Claim: 25 minutes beats 5 by about 6 points | Inside the range, even steps, $20 \times 0.3 = 6$ | **None of the three problems** |

The non-example relies on a mild assumption: the pattern does not jump around between tested doses. It would **not** support a claim about 3 hours of tutoring.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back: why can collecting far more data fail to fix an extrapolation or a bend forced straight?

> [!check]- Answer & Why  
> More data of the same kind reduces random noise. It adds nothing about X values never observed, so the extrapolation stays unsupported. With a bend, more data estimates the straight-line summary more precisely, but a straight line is still the wrong shape.

> [!question] 2. Discrimination  
> Name the problem in each, or say that none of the three appears.
>
> - **A.** Tables of 1 to 6 diners tip steadily more per added person, so a table of 200 is forecast from the same line.
> - **B.** Across 30 districts, more parks go with higher rent. Cover the downtown district and the line turns flat.
> - **C.** Plant growth climbs fast from 2 to 6 hours of light, then levels off by 12. A report says each hour adds the same amount.
> - **D.** Delivery time rises evenly from 1 to 8 km across many orders. It is used to estimate the average time at 5 km.

> [!check]- Answer & Why
>
> - **A: extrapolation.** 200 diners is far past 6, and a banquet may follow different tipping rules.
> - **B: outlier pull.** The slope depends on one district.
> - **C: bend forced straight.** Later hours add less than early ones.
> - **D: none of the three.** The estimate is inside the range, the steps are even and many orders support it. It is a prediction about delivery time, which is a modest use of a line.

> [!question] 3. Novel transfer  
> An A/B test randomly assigns 10,000 users each to 1, 3 or 5 app reminders a day. The shares still using the app after a month are 20%, 32% and 20%. A report says: "The fitted slope is zero, so reminder frequency does not matter." Judge the claim.

> [!check]- Answer & Why  
> The claim is wrong. The pattern rises by 12 percentage points from 1 to 3 reminders, then falls by 12 from 3 to 5. The two cancel in one straight slope. Because users were randomly assigned, these differences support a causal effect of frequency, apart from luck, which is small here with 10,000 per group. Among the doses tested, 3 did best. The test does not show that exactly 3 is the best possible number, since 2 and 4 were not tried.

> [!question] 4. Spiral link  
> Adults aged 20 to 40 are randomly assigned 0 to 30 minutes of daily jogging. In a scatterplot, each extra 10 minutes goes with a resting heart rate 2 beats lower. Headline: "Retirees who jog 2 hours a day will lower theirs by 24 beats."
>
> (a) Who or what is each dot, and what are X and Y? (b) Which questions about carrying a trial to new settings does the headline skip?

> [!check]- Answer & Why  
> (a) Each dot is one adult. X is assigned jogging minutes and Y is resting heart rate.
>
> (b) **Who:** retirees were not in a trial of adults aged 20 to 40. **What dose:** 120 minutes is four times the largest dose tested. The figure $12 \times 2 = 24$ assumes the effect stays the same for new people at untested doses. Random assignment supports neither assumption.

### Retention Anchors

**Primitives**

- **Extrapolation:** a claim about X values outside the data.
- **Bend forced straight:** one slope standing in for a changing pattern.
- **Outlier pull:** one unusual point changing the line, especially when it is far out along X.

**Causal edges**

- An arrow from X to Y says changing X shifts Y. It does not say by the same amount everywhere.
- Random assignment supports the effect for what was tested. It does not reveal untested doses.

**Refuted misconceptions**

- "The relationship keeps going." Outside the data, that is an assumption.
- "A bigger sample will fix it." It reduces noise, not a wrong shape or a missing range.
- "Zero slope means no effect." A rise and a fall can cancel.
- "p < 0.05 means the line is right." It does not check range, shape or pull.

**One line to carry:** *Where are the dots, what shape do they make, and is one of them doing all the work?*

## Bad Controls and Backward Arrows

## Bad Controls and Backward Arrows

### Advance Organizer

You are learning to judge **regression headlines**. A *regression* is the software recipe that produces fitted lines and adjusted slopes. You don't need to run one to judge what it claims.

You already have three tools:

- **"Controlling for Age":** to control for something is to compare people who are alike on it, then combine those comparisons.
- **Split or Pool?:** the causal arrows, not the table, decide whether splitting is right.
- **Inside the Hospital Door:** a collider has two causes, and looking only within it can create a link between them.

**The problem this unit solves:** reports often say "even after controlling for 12 factors," as if a longer list meant a stronger result. Some controls repair a comparison, some damage it, and none of them tells you which way the main arrow points.

All studies below are invented for practice.

> [!question] Entry Prediction  
> A lottery decides which students get free tutoring. Tutored students pass an exam more often. A second analyst then controls for "number of practice sets finished," and the tutoring advantage disappears.
>
> Which analysis better answers "Does tutoring raise passing?" Commit to the first or second before reading on.

> [!check]- Answer & Why  
> **The first.** The lottery already made the two groups comparable at the start. Practice sets are finished *after* tutoring begins, and finishing more of them may be exactly how tutoring helps. Holding them fixed removes the thing you are trying to measure.

### Concrete-to-Abstract Model

#### Case 1: The control that erases an effect

There are 200 students in each lottery group.

| Group | Finished the sets: passed | Did not finish: passed | Everyone: passed |
| --- | --- | --- | --- |
| Tutoring | 120 of 150 (80%) | 20 of 50 (40%) | **140 of 200 (70%)** |
| No tutoring | 40 of 50 (80%) | 60 of 150 (40%) | **100 of 200 (50%)** |

Read down the last column: tutoring adds 20 percentage points. Now read down either middle column: the difference is zero.

The arithmetic is right both times. Tutoring moved students from the 40% column into the 80% column: 150 finished instead of 50. Comparing only within a column hides that movement.

```mermaid
graph LR
  L["Lottery"] --> T["Tutoring"]
  T --> P["Practice sets finished"]
  P --> Y["Pass the exam"]
```

**Mediator as a bad control:** a mediator is a middle step on the route from cause to outcome. If you want the *whole* effect, do not hold it fixed.

If tutoring also helped by a second route, holding practice sets fixed would leave a difference, but not the whole one. Even that leftover can mislead if something hidden, such as motivation, affects both finishing and passing. This table assumes nothing like that.

#### Case 2: The control that invents a link

A school has 400 students. Half take music lessons, and half are strong at math. In this school the two are unrelated: 50% are strong at math with or without lessons. A scholarship favors students who have either strength.

A report now "controls for scholarship status":

| Slice | Music lessons: strong at math | No lessons: strong at math | Difference |
| --- | --- | --- | --- |
| Scholarship | 80 of 130 (62%) | 50 of 70 (71%) | about −10 points |
| No scholarship | 20 of 70 (29%) | 50 of 130 (38%) | about −10 points |
| **Everyone, unsplit** | 100 of 200 (50%) | 100 of 200 (50%) | **0** |

```mermaid
graph LR
  M["Music lessons"] --> S["Scholarship"]
  A["Math skill"] --> S
```

Why does a link appear? Among scholarship winners, a student *without* music lessons needed some other route in, often math. So winners without lessons look stronger at math. The lessons did nothing to anyone's math.

**Collider as a bad control:** holding fixed a shared effect can create a link that was not there, or distort a real one. At the hospital door, the filter decided who got into the data. Here everyone is in the data, but slicing does the same damage.

#### Case 3: The arrow that controls cannot turn around

Headline: "Sleep apps linked to worse sleep, even after controlling for age, job, and income."

```mermaid
graph LR
  A["Uses a sleep app"] -.->|"headline's story"| B["Poor sleep"]
  B -->|"rival story"| A
```

**Reverse causation hiding in a regression:** people who already sleep badly may be the ones who download the app. You met this rival in *Breakfast and Grades*. A regression does not remove it. A slope says how two things go together after the chosen adjustments, but it carries no arrowhead. Typing "sleep" in as the outcome does not make it the effect.

Checking which came first helps. It is not enough on its own, since a shared cause could still produce both.

#### The invariant

**Judge a control by the arrows touching it, not by its name or by how much it changes the answer.** Here X is the suspected cause, Y is the outcome, and Z is the control.

| Role of Z | Sketch | Hold Z fixed? | What a wrong choice does |
| --- | --- | --- | --- |
| Confounder | X ← Z → Y | Yes | Leaving it out mixes Z's influence into the answer |
| Mediator | X → Z → Y | No, for the whole effect | Holding it erases part or all of the effect |
| Collider | X → Z ← Y | No | Holding it manufactures or distorts a link |

A collider need not be caused by X and Y directly. It can be caused by things *linked to* each of them.

Use three moves:

1. **Sketch** the question, X → Y, and add each listed control with its arrows.
2. **Sort** each control as confounder, mediator, collider, or something else.
3. **Flip** the main arrow and ask whether a believable story runs from Y to X.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

> "Cycling to work does not lower blood pressure, study of 80,000 adults finds. Results controlled for age, income, and current body weight."

**Step 1: State the question.** Does taking up cycling change blood pressure by *any* route? "Does not lower" is a claim about the whole effect.

**Step 2: Sketch it,** with weight split by time.

```mermaid
graph LR
  G["Age"] --> C["Cycling"]
  G --> B["Blood pressure"]
  I["Income"] --> C
  I --> B
  W0["Weight before cycling"] --> C
  W0 --> W1["Current weight"]
  C --> W1
  W1 --> B
  C --> B
```

**Step 3: Sort the controls.**

- **Age: hold it.** It can affect both who cycles and blood pressure, so it is a confounder.
- **Income: hold it,** on the assumption that it shapes both commuting choices and health.
- **Current weight: do not hold it.** Cycling may change weight, which changes blood pressure, so it is a mediator.
- **Earlier weight: should be held, but was not listed.** It may affect who starts cycling and later blood pressure.

The same measurement, weight, plays different roles at different times.

**Step 4: Flip the arrow.** Could blood pressure affect cycling? Yes. If people with high readings are told to avoid hard exercise, cyclists will look healthier than cycling made them. If high readings push people to *start* cycling, a real benefit will be hidden.

**Step 5: Rewrite the claim.** "Among adults alike in age, income, and current weight, cycling showed little link with blood pressure." That sentence does not support "cycling does not lower it," because one route was blocked and the direction of the arrow was not settled.

#### Your turn

> [!question] Faded Practice  
> "Staff who use the company gym take fewer sick days." The analysis controls for:
>
> - **Job type** (done for you: it can affect both gym access and illness, so it is a confounder and should be held).
> - **Wellness Star award,** which is more likely for people with high gym use *or* few sick days.
>
> Complete the rest: (a) What role does the award play? (b) Which way is holding it likely to tilt the result? (c) Tell a backward-arrow story.

> [!check]- Answer & Why  
> **(a) Collider.** Gym use and few sick days both feed into the award. Do not hold it fixed.
>
> **(b) It will likely shrink, hide, or even reverse a gym benefit.** A winner who rarely used the gym probably qualified through few sick days. That makes non-users look healthy within the winners. The exact tilt depends on how the award is given out.
>
> **(c)** Ill or injured staff may stop going to the gym. Then sick days cause low gym use, which would make the gym look more protective than it is.
>
> Notice that (b) and (c) push in opposite directions. Removing the bad control does not settle the arrow.

#### Misconception repair

**"A regression with more controls is more causal."** Both tables disprove it. One added control turned a real 20-point effect into 0. Another turned no link into a 10-point gap. A control earns its place from the diagram. Keep the good ones: dropping every control would leave confounding in place.

**"A huge sample will fix it."** Give the tutoring study 20,000 students per group, with the same percentages. The rough luck margin, $1/\sqrt{n}$, falls from about 7 points to about 0.7 points. The within-column difference is still zero. You now have a much more precise answer to the wrong question.

**"p < 0.05 means the claim is true."** A large enough version of the music study could easily pass that threshold. The p-value asks how often shuffling alone would give a link this large. It does not say whether an arrow caused the link or your control created it.

**"They're linked, so one causes the other."** The sleep-app link can be perfectly real while the headline's arrow is backward.

#### Where stronger designs stop protecting you

| Design | What it can protect against | Where the protection ends |
| --- | --- | --- |
| Randomized trial | Confounding and backward arrows into assignment | Holding or filtering on things that happen *after* assignment can break it |
| Natural experiment | The same, if assignment really is "as-if random" | A second change at the same time can mislead; the effect applies to those the nudge moved or those near the cutoff |
| Regression on observed data | Confounders that are listed and well measured | Unmeasured confounders, bad controls, and backward arrows can remain |

A variable fixed before X began cannot be a mediator of X's effect. It *could* still be a collider of two hidden causes, so timing is a useful clue rather than a proof.

### Exit Check (Production & Transfer)

> [!question] Explain it  
> A friend says, "Controlling for something can't hurt. At worst it does nothing." In two or three sentences, explain the error using arrows.

> [!check]- Answer & Why  
> A sample answer: "If the control is a middle step (X → Z → Y), holding it fixed removes the effect that travels through it. If it is a shared effect (X → Z ← Y), holding it fixed can create a link that neither variable caused."
>
> A complete answer names *what changes* in each case. Saying only "some controls are bad" does not explain why.

> [!question] Apply it  
> "Weekly manager check-ins drive people out: teams with them have more resignations." The analysis controlled for **department** and **team morale measured after check-ins began**.
>
> Sort both controls, check the arrow, and say whether the word "drive" is supported.

> [!check]- Answer & Why  
> **Department:** a plausible confounder, since departments may differ in both check-in habits and turnover. Hold it.
>
> **Morale:** do not hold it for the whole effect. Check-ins may change morale, which may change resignations (a mediator). Resignations may also lower morale, which would make morale a collider as well.
>
> **Arrow:** managers may *start* check-ins because people are already leaving. Resignation counts from before the check-ins began bear directly on this.
>
> **"Drive" is not supported** by this analysis. That does not show check-ins are harmless or helpful. It shows that this comparison does not establish the claimed arrow.

### Retention Anchors

**Three moves:** sketch, sort the controls, flip the main arrow.

**Three shapes:**

- X ← **Z** → Y: confounder, hold it.
- X → **Z** → Y: mediator, leave it free for the whole effect.
- X → **Z** ← Y: collider, leave it alone.

**Backward arrow:** if Y → X is believable, adding controls does not by itself rule it out.

**Boundaries:**

- Your sorting is only as good as your diagram, and every missing arrow is an assumption.
- One measurement can play different roles depending on *when* it was taken.
- Large samples and small p-values do not repair a wrong diagram.

## Build Your Own Verdict Checklist

## Build Your Own Verdict Checklist

### Advance Organizer

**Goal.** Rebuild, from memory, one ordered set of questions that takes any study to a justified verdict.

**When to use it.** Use it whenever a headline, A/B test report (a trial of version A against version B), or regression result (a fitted-line summary) asks you to believe something.

**What you bring with you:**

- **Where the line breaks:** a fitted line can mislead through outliers, curves, or stretching past the data.
- **Bad controls and backward arrows:** holding the wrong thing fixed, or reading an arrow backwards, distorts a regression.
- **"Doubles your risk":** always ask what the starting risk was.
- **"No significant difference":** this does not show that there is no difference.
- **A/B audits:** check group counts, early peeking, and harm to other measures.
- **"As-if random":** a natural experiment's claim of luck has to be tested.

> [!question] Entry Prediction  
> A study of 40,000 app users reports that each extra weekly reminder is associated with 12 more minutes of exercise ($p < 0.001$). The headline says **"Reminders make you exercise."** Users chose their own number of reminders.
>
> A friend says: "Huge sample, tiny p-value. It's true." Do you agree? If not, is the headline therefore false?

> [!check]- Answer & Why  
> Neither verdict is earned. People who already want to exercise may set more reminders, so motivation could produce the whole link.
>
> - **The large sample** shrinks random luck. It does nothing to make the two groups comparable.
> - **The tiny p-value** says a pattern this strong would be rare if only chance were at work. It does not say *which* non-chance explanation is right.
> - **"False" is also unearned**, because reminders might still help. The right answer is **cannot tell**.

### Start With Broken Studies

Each of these sounds convincing until one particular question is asked.

| Claim | What is actually going on | Question that catches it |
| --- | --- | --- |
| "Towns that send more firefighters suffer more fire damage, so send fewer." | Bigger fires draw more firefighters *and* do more damage. | What else could explain it? |
| "Firms still open after ten years took big risks, so take big risks." | Risk-takers that closed are not on the list. | Who is missing? |
| "You tested positive, so you very likely have it." (1 in 100 have it; the test catches 90% of cases and falsely flags 9% of others.) | Of 1,000 people, about 9 true positives and 89 false ones. Only about 9% of positives are real. | Out of how many? |
| "The top school is tiny, so tiny schools teach better." | Small groups swing widely and often fill the bottom of the table too. | Could it be luck? |

A fixed set of questions, asked in a fixed order, stops you from checking only the flaw that happens to catch your eye. This is **ordered triage of failure modes**. *Triage* means working through things in a set order, and a *failure mode* is one particular way a study goes wrong.

### The Seven Checks

| # | Check | Ask yourself | What to look for |
| --- | --- | --- | --- |
| 1 | **Claim** | What exactly is said? | Descriptive, predictive, or causal |
| 2 | **Comparison** | Compared with whom? | Comparison group, how people got into each group, correct denominator |
| 3 | **Arrows** | What else could make this pattern? | Common cause, reverse causation, bad control, pooling reversal |
| 4 | **Filters** | Who is missing? | Self-selection, survivors, nonresponse, dropouts, collider |
| 5 | **Base rate** | Out of how many? | Starting risk, percentage points, counts behind a positive test |
| 6 | **Noise** | Could it be luck? | Sample size, compatible range, many tries, peeking |
| 7 | **Design limits** | How far does it travel? | Design assumptions, who was studied, dose, outcome measured |

**Why this order?**

- The **claim** comes first because it decides what evidence is needed. A prediction can be good even when a causal story is wrong.
- **Comparison, arrows, and filters** come before noise because they concern bias. A very precise number from a lopsided comparison is still wrong ("tight but wrong").
- **Base rate** tells you how big the finding really is before you ask whether it is luck.
- **Design limits** come last, because you need to know what was found before asking where else it applies.

### Three Verdicts, Not Two

While walking the checks, mark each one as **passed**, **broken** (the report itself shows the claim's support is wrong), or **open** (a specific rival story could be true, and the report cannot settle it).

```mermaid
flowchart TD
    subgraph W["Walk the checks in order"]
        direction TB
        A["1. Claim"] --> B["2. Comparison"]
        B --> C["3. Arrows"]
        C --> D["4. Filters"]
        D --> E["5. Base rate"]
        E --> F["6. Noise"]
        F --> G["7. Design limits"]
    end
    W -->|"a check is broken"| X["FAILS"]
    W -->|"reach the end"| H{"Any check open?"}
    H -->|"yes"| J["CANNOT TELL"]
    H -->|"no"| K["HOLDS, within its scope"]
```

| Verdict | What it means | What it does **not** mean | You must state |
| --- | --- | --- | --- |
| **Holds** | The rival stories have been closed | Proven for everyone, forever | The scope |
| **Fails** | The report shows the support is broken | The opposite is true | The broken check |
| **Cannot tell** | A named rival is still open | "I give up" | The rival and the missing fact |

Every verdict ends with **evidence that would change it**. Name a fact that could actually be collected and say what each result would do. "More research is needed" does not count. "Assign reminder numbers by coin flip; if the gap remains, the claim gains support, and if it vanishes, it fails" does.

### Conceptual Why + Worked Example

**Report.** A university tracked all 4,000 students in a course. Optional help sessions were offered. Headline: **"Help sessions hurt: attendees pass less often."**

| Group | Attended: passed | Skipped: passed |
| --- | --- | --- |
| Struggling before term | 800 of 1,600 = **50%** | 160 of 400 = **40%** |
| Strong before term | 360 of 400 = **90%** | 1,280 of 1,600 = **80%** |
| **Everyone pooled** | 1,160 of 2,000 = **58%** | 1,440 of 2,000 = **72%** |

Pooled, attendees do 14 points worse. Inside *each* group, they do 10 points better. This is Simpson's paradox.

**Check 1, claim.** "Hurt" is causal: it says attending changes whether you pass.  
*Why this step:* a causal claim has to survive rival explanations.

**Check 2, comparison.** Attendees are compared with skippers, and students chose which to be.  
*Why:* when people choose their own group, the groups may differ before anything happens.

**Check 3, arrows.** Struggling students attend far more often (1,600 of 2,000 attendees) and pass less often.

```mermaid
flowchart LR
    P["Struggling before term"] -->|"raises"| S["Attends sessions"]
    P -->|"lowers"| Y["Passes course"]
    S -.->|"effect in question"| Y
    M["Motivation, not recorded"] -.-> S
    M -.-> Y
```

*Why:* prior struggle is a common cause, fixed *before* the sessions, so the arrows say to split by it. Giving both rows a half-and-half student mix yields 70% for attending and 60% for skipping. The headline's direction was produced by unequal case mix.

**Verdict on "sessions hurt": FAILS at check 3.**  
**What would change it:** finding that "struggling" was actually judged *after* sessions began. The split could then be holding fixed something the sessions had changed.

#### Now judge the flipped claim: "Sessions help"

A failed headline does not make its opposite true, so this new claim needs its own walk.

| Check | Finding | Mark |
| --- | --- | --- |
| 1 Claim | Causal | Noted |
| 2 Comparison | Self-chosen groups, split by prior struggle | Continue to arrows |
| 3 Arrows | Within each group, motivated students may both attend and pass | **Open** |
| 4 Filters | All 4,000 counted; withdrawals counted as not passing | Passed |
| 5 Base rate | 40% to 50% and 80% to 90%: 10 points in each | Passed |
| 6 Noise | Smallest group is 400, so rough margin $1/\sqrt{400}$ = 5 points; both groups show a 10-point gap | Passed |
| 7 Design limits | Scope: this course at this university | Passed for that scope |

**Verdict on "sessions help": CANNOT TELL.** The open rival is motivation.  
**What would change it:** a lottery for session places. If lottery winners pass more often, the claim gains real support. If they pass at the same rate, motivation is the better explanation for the within-group gaps.

### Faded Example

**Report.** 800 people were split by coin flip: 400 to a six-week sleep program and 400 to a waiting list. A wrist sensor recorded who slept at least seven hours. Headline: **"Program lifts good sleepers from 50% to 70%."**

The main result counts only those who finished:

| Group | Finished | Good sleepers among finishers |
| --- | --- | --- |
| Program | 200 | 140 |
| Waiting list | 380 | 190 |

An appendix says everyone who quit was still measured. Good sleepers numbered 60 of the 200 program quitters and 10 of the 20 waiting-list quitters.

> [!question] Fill in the missing steps
>
> - **Check 1:** Causal claim.
> - **Check 2:** Coin-flip groups of 400 each.
> - **Check 3:** Random assignment cuts outside arrows into *who was assigned*.
> - **Check 4:** ______ (Rebuild both groups as assigned and compare.)
> - **Verdict:** ______
> - **Evidence that would change it:** ______
> - **Twist:** What if there were no appendix?

> [!check]- Answer & Why  
> **Check 4 is broken.**
>
> - Program: $(140 + 60)/400 = 200/400 = 50\%$
> - Waiting list: $(190 + 10)/400 = 200/400 = 50\%$
>
> Keeping only finishers removed far more people from one group than the other, and the program's quitters slept worse. The coin flip protected the groups *as assigned*, not the groups that remained.
>
> **Verdict: FAILS.** The claimed 20-point lift disappears. This does not prove the program does nothing: a small effect could still hide within the luck margin.
>
> **What would change it:** finding that the appendix miscounted the quitters, and that a corrected as-assigned comparison shows a clear gap.
>
> **Twist: CANNOT TELL.** If none of the 200 program quitters slept well, the program rate is 35%. If all did, it is 85%. The waiting list cannot move far (only 20 are missing), so the answer could go either way.

### Boundary Conditions & Failure Modes

A strong design closes some doors, not all of them.

| Design | What it helps with | Where it can still break |
| --- | --- | --- |
| **Randomized trial or A/B test** | Balances hidden traits on average at assignment | Dropout, group counts off plan, spillover, peeking, stand-in outcomes, different people or doses elsewhere |
| **Cutoff comparison** | People just either side of a line are alike | Gaming the line; effect applies near the line |
| **Difference-in-differences** | Subtracts change that both groups share | Trends would not have stayed parallel; a second change arrives |
| **Instrument (outside nudge)** | Uses a push unrelated to hidden traits | The nudge reaches the outcome another way; effect applies to those it moved |
| **Regression** | Compares within slices of measured variables | Omitted or crudely measured variables, bad controls, reverse causation, outliers, curves, extrapolation |

**Three shortcuts that wreck a verdict:**

- **"They move together, so one causes the other."** Checks 2 to 4 exist to test the rival stories.
- **"$p < 0.05$, so it's true."** Suppose 1,000 ideas are tested, 100 are real, and each real one has an 80% chance of detection. You expect 80 true hits and $900 \times 0.05 = 45$ false ones. So 45 of 125 significant findings, or 36%, are false.
- **"The sample is enormous, so bias washes out."** Multiply every count in the help-session table by 100 and the pooled headline is just as backwards.

**Where the checklist itself stops.** It judges what a report supports. It cannot reveal invented data or results the authors never mention. It also depends on the exact wording: "Attendees pass less often" holds as a *description* of these students, while "sessions make you fail" does not.

### Exit Check (Unassisted Problem & Transfer)

Close or cover the sections above. Write the seven checks from memory before opening either problem's answer.

> [!question] Problem 1: A/B test report  
> A shop split visitors by coin flip between an old and a new checkout button. The plan was 5,000 visitors per group. The team checked results daily and stopped on day 9, the first time $p$ fell below 0.05.
>
> Every assigned visitor was counted. Purchases were 50 of 1,000 (old) and 74 of 1,000 (new), with $p = 0.03$. Headline: **"The new button raises purchases."**
>
> Give the verdict, the deciding check, and the evidence that would change it.

> [!check]- Answer & Why  
> **Verdict: CANNOT TELL, left open at check 6 (noise).**
>
> - **Checks 1 to 4:** causal claim, coin-flip comparison, no dropped visitors.
> - **Check 5:** purchases rose from 5.0% to 7.4%, or 2.4 percentage points.
> - **Check 6:** stopping at the first "significant" day gives luck many chances to cross the line. The reported 0.03 understates how easily this could happen with no real effect. Early stops also tend to overstate the size.
> - **Check 7:** any result applies to this shop's visitors and this button.
>
> It is not "Fails," because the button may well work. **What would change it:** a fresh test with the sample size fixed in advance. A clear gap would move the claim to Holds (for this shop). A range tightly around zero would count against any worthwhile effect.

> [!question] Problem 2: A new setting  
> A city had 5,000 applicants for free transit passes and drew 2,000 winners by lottery. Before the draw, 30% of each group had jobs. Tax records followed every applicant. A year later, 1,080 winners and 1,380 non-winners had jobs.
>
> Judge both headlines:
>
> - **A:** "Winning a free pass raised employment among applicants."
> - **B:** "Free passes for all residents would raise city employment by 8 points."

> [!check]- Answer & Why  
> Winners: $1{,}080/2{,}000 = 54\%$. Non-winners: $1{,}380/3{,}000 = 46\%$. The gap is 8 points.
>
> **A: HOLDS.** The lottery supplies the comparison and cuts outside arrows into winning. Earlier employment is balanced, nobody is missing, and the gap is well beyond a rough margin of about 2 points. The claim is about *winning*, so it stands even if some winners never used the pass.
>
> *What would change it:* evidence that officials overrode the draw for favored applicants would reopen the comparison.
>
> **B: CANNOT TELL, at check 7.** Applicants may benefit more than residents who never applied. A citywide offer could also leave more people competing for the same jobs.
>
> *What would change it:* a citywide rollout compared with similar cities, with parallel earlier trends. A similar rise would support B; little or no rise would count against it.

### Retention Anchors

**The seven questions to carry:**

> **What is said? Against whom? What else? Who is missing? Out of how many? Could it be luck? How far does it travel?**

**Decision triggers**

| When you read... | Look hard at... |
| --- | --- |
| "People who..." | Comparison and arrows |
| "Among those who finished / survived / replied" | Filters |
| "Doubles the risk" or "tested positive" | Base rate |
| "Tiny study," "first significant result," "one of 20 measures" | Noise |
| "So everyone should..." | Design limits |

**Invariants**

- Judge the claim as worded.
- More data reduces noise, not bias.
- Fails does not prove the opposite.
- Cannot tell must name the open rival.
- Every verdict names evidence that could change it.

**Common error trap:** forcing each study into "true" or "false." First ask whether the report shows a break, leaves a door open, or closes the rival stories.

The next unit, **Cold Cases**, has you apply this from memory to studies you have never seen.

## Cold Cases: Judge Studies You Have Never Seen

## Cold Cases: Judge Studies You Have Never Seen

### Advance Organizer

**Goal.** You will read a study you have never seen, with no hints about its flaws, and reach a verdict you can defend by hand.

**What you bring.** In the last unit, you built an ordered checklist that ends in **holds**, **fails**, or **cannot tell**.

**When to use this.** Use it whenever a headline, A/B test report (a comparison of two versions of something), or regression result (a fitted-line summary) says that one thing *changes* another.

What is new is that real studies often have several problems at once, and nobody tells you which ones matter.

> [!question] Entry Prediction  
> A clinic randomly picks 4,000 patients to be sent a reminder text and 4,000 to be sent none. Missed appointments are 12% in the text group and 16% in the other. Then you learn that 3 in 10 people in the text group never saw the message. Everyone is still counted in the group they were assigned to.
>
> A reader says, "The study is flawed, so the texts don't work." Is the effect of actually *seeing* a text probably smaller than 4 points, about 4 points, or larger?

> [!check]- Answer & Why  
> **Probably larger.** The 4-point gap is spread across everyone who was *sent* a text, including people who never saw it. If unseen texts do nothing, the whole gain came from the 7 in 10 who saw one, so the effect on them is about $4 / 0.7 \approx 5.7$ points.
>
> The flaw is real, but it **waters down** the gap. It does not create it. Finding a flaw is the start of the question. You still have to ask which way it pushes, and how hard.

---

### Conceptual Why + Worked Example

#### Why the steps come in this order

A study offers a gap between groups. A **rival explanation** is any other story that could produce that gap, such as luck, missing people, or a third factor that affects both things. Your job is to find out whether a rival can do it.

```mermaid
flowchart TD
    A["1. State the claim"] --> B["2. Build its best case"]
    B --> C["3. List rivals"]
    C --> D{"4. Can a rival produce a gap this size, in this direction?"}
    D -- "No: ruled out or too weak" --> H["Holds, within limits"]
    D -- "Yes: a check shows it does" --> F["Fails"]
    D -- "Possibly: not yet checked" --> T["Cannot tell"]
    H --> E["5. State confidence and what would change it"]
    F --> E
    T --> E
```

**Best case first.** Before attacking a claim, write the strongest honest version of it: what exactly is claimed, what the study did well, and why the effect could be real. This keeps you from knocking down a claim nobody made. It also shows you what *must be true* for the claim to work, which is the thing to test.

**Stacked flaws.** When a study has several problems, give each one two labels:

- **Direction:** does it inflate the gap, shrink it, or is that unknown?
- **Size:** could it plausibly account for the whole gap?

Don't just count flaws. Three tiny ones may matter less than one large one. Flaws that push in opposite directions cannot be cancelled against each other unless you know their sizes.

**Calibrated confidence** means your stated sureness matches how often you turn out to be right. A working scale (a convention, not a calculation):

| You say | You expect to be right about |
| --- | --- |
| High | 9 times in 10 |
| Moderate | 7 times in 10 |
| Low | 6 times in 10 or less |

**A quick luck screen.** For a percentage from $n$ people, the rough luck margin is $1/\sqrt{n}$. Take the smaller group. A gap more than twice that margin is hard to blame on luck. A gap smaller than one margin easily could be luck. In between, you can't settle it by eye. This screen is cautious for percentages far from 50%.

#### Worked example (an invented study)

> **"StudyBuddy app lifts exam pass rates by 10 points (p < 0.001)."**  
> App users: 360 of 500 passed (72%). Non-users: 620 of 1,000 passed (62%). Students chose whether to use it. Another 300 who signed up but quit before week 4 were left out.

**Step 1: State the claim.** "Using StudyBuddy *causes* more students to pass than would have passed without it."  
*Why:* "lifts" is a causal word. A gap between users and non-users is only an association.

**Step 2: Build the best case.** Extra practice could well improve scores. The gap is large. A p-value below 0.001 means a gap this big would be very rare if users and non-users were just randomly shuffled labels. What must be true: without the app, the two groups would have passed at about the same rate.  
*Why:* that last sentence is the stand-in test, and it is now your target.

**Step 3: List rivals.** Students with good earlier grades may be more likely both to use the app and to pass. Quitters were also removed.

```mermaid
flowchart LR
    G["Earlier grades"] --> U["Signs up for app"]
    G --> P["Passes exam"]
    U -. "claimed effect?" .-> P
    G --> S["Stays 4+ weeks"]
    U --> S
    S --> R["Counted as a user in report"]
```

*Why draw it:* earlier grades form a fork (one cause, two effects), and they also help decide who gets counted.

**Step 4a: Check the common cause** by comparing within slices.

| Earlier grades | Users who passed | Non-users who passed |
| --- | --- | --- |
| Strong | 312 of 400 = **78%** | 320 of 400 = **80%** |
| Weak | 48 of 100 = **48%** | 300 of 600 = **50%** |
| All together | 360 of 500 = **72%** | 620 of 1,000 = **62%** |

Users are 2 points *behind* in each slice, yet 10 points ahead overall. This is Simpson's paradox, the same flip as in the kidney stone table. Here, 80% of users had strong grades, compared with 40% of non-users.

To compare fairly, give both groups the same mix (800 strong and 700 weak, out of 1,500):

$$
\text{Users: } \frac{800(78\%) + 700(48\%)}{1500} = 64\% \qquad \text{Non-users: } \frac{800(80\%) + 700(50\%)}{1500} = 66\%
$$

*Why:* the 10-point lead disappears once the case mix matches.

**Step 4b: Check the second flaw.** If quitters were mostly struggling students, dropping them made users look **better**. So repairing this would probably not rescue the claim. That direction is an assumption, since some may have quit because they didn't need help.

**Step 4c: Check luck.** Within slices, the luck margins are about 5 points (400 users) and 10 points (100 users). A 2-point deficit is no evidence of harm. The p < 0.001 applied to the *pooled* gap. It told us that gap was unlikely to be luck, and nothing about *what else* produced it.

**Step 5: Verdict. Fails.** The evidence offered for the headline does not support it.

- **Confidence:** high that the 10-point gap is not a measure of the app's effect. Low about what the app really does.
- **Still possible:** the app helps a little. Within a slice, students who were worried about failing may have sought it out, which would hide a benefit.
- **What would change it:** randomly offer the app to some students and not others, then compare everyone as assigned, quitters included.

---

### Faded Example

An invented A/B report:

> **"New Buy button lifts clicks 9% (p = 0.03). Roll it out to boost sales."**
>
> - Visitors were to be split 50/50 at random for 14 days, with *completed purchases* as the main measure.
> - The team stopped on day 5, the first time p fell below 0.05.
> - Counted visitors: 9,200 new, 10,000 old. The new page failed on some older phones, and those visits were not logged.
> - Clicks: 1,104 new (12.0%), 1,100 old (11.0%).
> - Purchases: 460 new (5.0%), 500 old (5.0%).

**Step 1, claim (done):** "The new button causes more completed purchases than the old one."

**Step 2, best case (done):** assignment was random, a clearer button could plausibly help, and a click comes before a purchase.

> [!question] Step 3: Are the two groups still comparable?  
> Use the visitor counts. Is the split just luck? If not, which way would the problem push?

> [!check]- Answer & Why  
> There are 19,200 visitors, so an even split is 9,600 each. The new group's share is $9{,}200 / 19{,}200 \approx 47.9\%$, which is 2.1 points from 50%. The luck margin is $1/\sqrt{19{,}200} \approx 0.7$ points. The miss is about three margins, so this is a **sample ratio mismatch** and not believable as luck.
>
> Visitors with older phones vanished from one group only. If they tend to buy less, the new group now looks **better** than it should. Random assignment protected the groups at the start, but filtering afterward broke that protection.

> [!question] Step 4: What else is stacked here?  
> Name two more problems and say what each does to the claim.

> [!check]- Answer & Why  
> **Peeking.** Stopping at the first p below 0.05 gives luck many chances to cross the line, so p = 0.03 overstates the evidence.
>
> **Surrogate outcome.** Clicks stand in for purchases. The report switched away from its planned measure, and purchases show no gap (5.0% and 5.0%).

> [!question] Step 5: Give a verdict, a confidence, and the evidence that would change it.

> [!check]- Answer & Why  
> **Cannot tell** whether the button raises purchases. The report certainly does not establish that it does.
>
> **Confidence:** high in "cannot tell," because the groups are broken. The purchase tie cannot be trusted either, although the likely bias favored the new button and it *still* showed no lead.
>
> **What would change it:** fix the phone failure, rerun for the full 14 days with a 50/50 split, and judge on completed purchases, decided in advance.

---

### Boundary Conditions & Failure Modes

A strong design removes *some* rivals. It never removes all of them.

| Evidence type | What it can handle | Where it can still break |
| --- | --- | --- |
| Randomized experiment | Common causes and reverse causation at assignment | Filtering afterward, spillover, peeking, surrogates, different people or dose elsewhere |
| Natural experiment | Common causes, *if* assignment is as good as random | People gaming a cutoff, a second change at the same time, unequal trends, a nudge with a second route to the outcome |
| Regression | Confounders that were measured well and adjusted for | Unmeasured or crude confounders, bad controls, reverse causation, outliers, forced straight lines, extrapolation |

**A huge sample is not a cure.** With 1,000,000 people, the luck margin is only $1/\sqrt{1{,}000{,}000} = 0.1$ points. If the sample is tilted toward healthy volunteers, a million of them give you a very precise wrong answer. More data shrinks noise, not bias.

**A small p-value is not proof.** It asks how surprising the data would be if nothing were going on. It does not give the chance the claim is true, and it cannot detect confounding or missing people.

**Association is not causation**, but it isn't evidence of *no* causation either.

> [!question] Check: the regression that "adjusts for everything"  
> "After adjusting for age, income, and blood pressure, exercise is linked to almost no drop in heart disease. Exercise barely matters." What is wrong?

> [!check]- Answer & Why  
> Blood pressure may be a **mediator**, a middle step: exercise lowers blood pressure, which lowers heart disease. Holding it fixed blocks part of the very effect being asked about, so the result may **understate** it. The verdict on "exercise barely matters" is cannot tell. Ask for the estimate without that adjustment, and remember that it is still observational.

**Where the procedure itself can go wrong:**

- **Missing information.** If you can't tell how people got into each group, say "cannot tell" and name the missing fact. Don't invent it.
- **Automatic doubt.** If you answer "cannot tell" to everything, you aren't judging. Some rivals are too weak to matter.
- **Verdict versus decision.** "Cannot tell" doesn't mean "do nothing." A cheap, safe, reversible action may still be worth trying.

---

### Exit Check (Unassisted Problem & Transfer)

Work all five steps before opening either answer.

> [!question] Unassisted problem  
> A store chain reports:
>
> "Our scanner catches 90% of thieves, so a flagged shopper is very likely a thief. We installed it in the 10 stores with the most theft last month. Their average theft cases fell from 40 to 20."
>
> Company data: 1 in 100 shoppers steals, and the scanner also flags 5% of honest shoppers.
>
> Judge **both** claims.

> [!check]- Answer & Why  
> **Claim A, "a flagged shopper is very likely a thief": fails.**  
> Out of 10,000 shoppers, 100 are thieves and 90 of them are flagged. Of the 9,900 honest shoppers, 5% are flagged, which is 495. So $90 / (90 + 495) = 90/585 \approx 15\%$ of flags are real. The claim confuses "flagged, given thief" with "thief, given flagged" and ignores the low base rate. Confidence: high, assuming the company's figures are right.
>
> **Claim B, "the scanner reduced theft": cannot tell.**  
> *Best case:* a visible scanner could easily deter theft, and a halving is large.  
> *Rivals:* the stores were chosen for an extreme month, so they would likely improve anyway (**regression to the mean**). Other changes, such as added guards or a new way of recording theft, could also have arrived at the same time.  
> *Confidence:* high that this comparison can't settle it.  
> *What would change it:* take the 20 worst stores, choose 10 at random for scanners, and compare the change in both sets.
>
> Note that the scanner being wrong about most flagged people does **not** show that it fails to deter theft. These are separate claims.

> [!question] Transfer: a new setting  
> A district had 800 applicants for 400 summer reading seats and drew winners by lottery. Earlier reading scores were alike in winners and losers. In each group, 384 took the fall test: 261 winners passed (68%) and 215 losers passed (56%). About 1 in 10 winners never attended but were counted as winners. No losers attended.
>
> Headline: "Summer school would raise reading for every child in the country."

> [!check]- Answer & Why  
> **Best case:** the lottery handles family motivation and earlier ability, since all applied and chance picked the winners. The balance check agrees.
>
> **Stacked flaws, each tested:**
>
> - *Luck:* $1/\sqrt{384} \approx 5$ points, and the 12-point gap is more than twice that.
> - *Non-attendance:* this shrinks the gap. If winning matters only through attending, the effect on attenders is about $12 / 0.9 \approx 13$ points.
> - *Missing tests:* 16 per group. Take the worst case for the claim: all missing winners fail and all missing losers pass. Winners are then $261/400 \approx 65\%$ and losers $231/400 \approx 58\%$. A gap of about 7 points remains, so missing tests alone don't erase the direction.
>
> **Verdict, in two parts:**
>
> - "Winning a seat raised pass rates among these applicants": **holds**, with high confidence.
> - "It would raise reading for every child in the country": **cannot tell**. Families who didn't apply, other districts, and programs run at national scale were never tested.
>
> **What would change the second verdict:** similar lottery results across varied districts, including children who would not normally apply.

---

### Retention Anchors

**Decision triggers**

| When you see | Ask |
| --- | --- |
| "Boosts," "cuts," "lifts" | Compared with what would have happened otherwise? |
| People chose their own group | What else differs, such as earlier grades or health? |
| Some people are missing | Who left, from which group, and which way does that push? |
| "Worst," "best," "top 10" | Would they have drifted back anyway? |
| "90% accurate" or a flag | How common is the thing being detected? |
| "Doubles your risk" | From what starting risk? |
| "Adjusted for" | Was anything a middle step, or a shared effect? |
| "Significant" | Were the test, measure, and stopping time fixed beforehand? |

**Invariants**

1. Make the best case before you attack.
2. Every flaw gets a **direction** and a **size**.
3. A verdict has a confidence, limits, and something that would change it.
4. Judge each claim separately.

**Common error traps**

- "I found a flaw, so the claim is false."
- "p < 0.05, so it's settled."
- "The sample is enormous, so bias has washed out."
- "It was randomized, so nothing else can go wrong."

**The one-line habit:** state the claim, name its strongest rival, test whether that rival is big enough, then say how sure you are.

## Chapter 9 Synthesis: Regression Headlines and the Unaided Verdict

A headline hands you a slope and a story. Your job is to separate the two, test the story against its rivals, and say how sure you are.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Headline with a slope or effect"] --> B["State the claim as worded"]
    B --> C["Read the slope: people who differ in X differ in average Y"]
    C --> D{"Does the line fit the claim?"}
    D -->|"Outside the data"| E["Extrapolation"]
    D -->|"Wrong shape"| F["Bend forced straight"]
    D -->|"One far point"| G["Outlier pull"]
    C --> H{"What else could make this pattern?"}
    H --> I["Confounder: X ← Z → Y"]
    H --> J["Backward arrow: Y → X"]
    H --> K["Filter or collider: X → Z ← Y"]
    H --> L["Luck: few cases or many tries"]
    I --> M["Adjust: compare within slices of Z"]
    M --> N["Still open: crude measures and omitted variables"]
    H -.->|"Do not mistake for a rival"| O["Mediator: X → Z → Y is part of the effect"]
    E --> P["Weigh each flaw: direction and size"]
    F --> P
    G --> P
    J --> P
    K --> P
    L --> P
    N --> P
    Q["Random assignment of X"] -.->|"Guards against"| I
    Q -.->|"Guards against"| J
    P --> R["Verdict: confidence, limits, what would change it"]
```

### Side-by-Side Discrimination Table

| Confusable pair | How to tell them apart | What to do | Failure if you swap them |
| --- | --- | --- | --- |
| **Confounder vs. mediator** | Does Z affect X, or does X affect Z? | Hold a confounder. Leave a mediator free if you want the whole effect. | Holding a mediator can erase part of a real effect. |
| **Confounder vs. collider** | Do the arrows leave Z, or point into it? | Hold the confounder. Leave the collider alone. | Holding or filtering on a collider can create a link that was not there. |
| **Confounder vs. backward arrow** | Is a third thing driving both, or is Y driving X? | Adjust for the third thing. For direction, check timing or design. | Adding controls and believing direction is now settled. |
| **Crude measure vs. omitted variable** | Was it recorded too roughly, or left out? | Ask for finer measurement, or for the missing variable. | Reading "controlled for" as "gone." |
| **Extrapolation vs. forced-straight bend** | Is the claim outside the X range, or is the pattern curved inside it? | Check the range, then the shape. | Trusting a line because its slope is precise. |
| **Noise vs. bias** | Would more data collected the same way shrink it? Noise yes, bias no. | Get more data for noise. Change the collection or design for bias. | "The sample is huge, so it's right." |
| **Cannot tell vs. fails** | Is a rival merely open, or does the evidence break the claim as worded? | Name the open rival, or name the break. | Treating a flaw as proof of the opposite. |

### Interleaved Practice Set

> [!question] Problem 1: The gym headline  
> A company surveys 500 employees. Gym visits range from 0 to 4 per week. Overall, each extra weekly visit goes with **1.1 fewer** sick days per year. Sliced by age:
>
> - Under 40 (300 people): 0.2 fewer sick days per visit
> - 40 and over (200 people): 0.6 fewer sick days per visit
>
> The headline says: "Go 10 times a week and cut 3.6 sick days."
>
> Weight the slices by group size. Where does 3.6 come from, and what is wrong with the headline?

> [!check]- Answer & Why  
> **Adjusted slope:** $(300 \times 0.2 + 200 \times 0.6) / 500 = 0.36$ fewer sick days per visit. The headline multiplied this by 10.
>
> - **Confounding:** the slope shrank from 1.1 to 0.36, about two thirds smaller, once age was held. Other variables, such as existing health, may shrink it further.
> - **Backward arrow:** sick people may skip the gym.
> - **Hidden variation:** one combined number hides that the slope differs between the two age groups.
> - **Extrapolation:** nobody in the data went more than 4 times.
> - **Wording:** "go and cut" promises a personal change. The data compare different people.
>
> **Verdict:** the association is supported in this survey. The causal claim is **cannot tell** (open rivals: prior health and reverse direction). The 10-visit figure is unsupported.

> [!question] Problem 2: The app that "does nothing"  
> A trial randomly assigns 200 people to an exercise app and 200 to no app. Only 120 app users and 180 controls return for the final blood pressure reading.
>
> Among returners, the app group is 8 mmHg lower. An analyst then "controls for minutes exercised during the trial," the gap falls to 1 mmHg, and reports: "The app has no real effect."
>
> Judge both the 8 and the 1.

> [!check]- Answer & Why  
> **The 1 mmHg:** exercise minutes are a likely **mediator** (app → exercise → blood pressure). Holding them removes the very route the app is supposed to work through. "No real effect" does not follow.
>
> **The 8 mmHg:** assignment was random, but the returners are not a random remainder. Dropout was $80/200 = 40\%$ with the app and $20/200 = 10\%$ without. If less motivated or less healthy people quit the app, the benefit is **inflated**. That direction is an assumption to check, and the size is unknown from this report.
>
> **Verdict:** the app may well help, with low to moderate confidence in the size. Follow-up readings from the 100 missing people could change this.

> [!question] Problem 3: The burnout flag  
> A one-time questionnaire flags students for burnout. It catches 90% of true cases and correctly clears 90% of non-cases. About 2% of 1,000 students are truly burned out. All flagged students get counselling, and their average score improves a month later.
>
> The school announces: "Our 90% accurate tool finds burnout, and counselling fixes it."
>
> Judge each claim separately.

> [!check]- Answer & Why  
> **Claim 1, the flag:**
>
> - True cases: 20, of which **18** are flagged.
> - Non-cases: 980, of which **98** are flagged.
> - Share of flags that are real: $18/116 \approx 16\%$.
>
> The tool does pick out a higher-risk group (16% against 2%). Still, most flagged students do not have burnout, so a flag should lead to a closer check, not a label.
>
> **Claim 2, counselling:** students were chosen for having high scores. Some had a bad week and would score lower next time anyway (**drifting back**). There is no comparison group.
>
> **Verdict:** **cannot tell** whether counselling worked. It could help. Randomly ordering who gets counselling first, among flagged students, and comparing after a month would test it, as long as waiting is safe and urgent cases are seen at once.

> [!question] Problem 4: Streetlights and theft  
> Across 12 barangays, more streetlight spending goes with fewer thefts ($p = 0.04$). One barangay spends five times more than any other and has very little theft. Without it, the line is nearly flat. Theft was one of 20 outcomes checked.
>
> The report says: "Every barangay should double its lighting budget."

> [!check]- Answer & Why
>
> - **Outlier pull:** one far-out point is producing most of the slope.
> - **Luck:** if all 20 outcomes had no real link and the tests were independent, the chance of at least one $p < 0.05$ would be $1 - 0.95^{20} \approx 64\%$.
> - **What else:** the big spender may also have more patrols or wealthier residents.
> - **Travel:** "every barangay should double" reaches past what one unusual place can show, and it ignores cost.
>
> **Verdict:** the recommendation is **unsupported**. This does **not** show that lights are useless. A trial across many barangays, with theft named in advance as the outcome, could change the verdict.

### Novel Transfer Challenge

> [!question] The farm hotline  
> A rice advisory hotline has 800 registered farms. At season's end, 650 report their harvest. Calls per farm range from 0 to 8.
>
> Each extra call goes with a **0.1 ton per hectare lower** yield ($p < 0.001$), after controlling for farm size and total pesticide spending over the season.
>
> The headline says: "Hotline advice hurts: farmers who call 10 times lose a ton."
>
> 1. What is the strongest rival story, and which way does it push?
> 2. Is pesticide spending a good control?
> 3. What about the 150 missing farms?
> 4. Give your verdict and one study that could change it.

> [!check]- Answer & Why  
> **1. Strongest rival:** pest or disease trouble leads to more calls **and** lower yields. This is a common cause. Put another way, a poor crop prompts the calls, not the reverse. It pushes the slope **downward**, and could even hide a helpful effect. The report cannot tell us how large this push is.
>
> **2. Pesticide spending:** it is measured over the whole season, so it plays mixed roles.
>
> - Spending driven by pests is a rough stand-in for pest trouble, so holding it helps only partly.
> - Spending that follows hotline advice is a **mediator**, so holding it removes part of the advice's effect.
>
> A better control is pest pressure measured **before** the first call.
>
> **3. Missing farms:** 150 of 800 is about 19%. If failed crops went unreported, the direction of the distortion depends on how often those farms called. Frequent callers would make the slope steeper once included. Non-callers would flatten or even reverse it. The hotline should have their call logs, so this can be checked.
>
> **4. Verdict:**
>
> - **Association:** holds among reporting farms. The tiny p-value makes pure luck an unlikely explanation, but does nothing about bias.
> - **"Advice hurts":** **cannot tell**. Pest trouble remains an open rival.
> - **"10 calls lose a ton":** unsupported. It goes beyond the 8-call range and turns a between-farm comparison into a personal loss.
>
> **A study that could change it:** randomly invite some farms to use the hotline, then compare **all invited** with **all not invited**, including failed harvests. This tests the effect of the invitation, not of each extra call. It works only if invited farms actually call noticeably more.

**One line to carry out of the course:** *State the claim, name its strongest rival, weigh which way it pushes and how hard, then say how sure you are.*

