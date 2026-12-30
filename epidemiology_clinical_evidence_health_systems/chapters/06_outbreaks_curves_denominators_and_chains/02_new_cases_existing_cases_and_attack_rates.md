## New Cases, Existing Cases, and Attack Rates

### Advance Organizer

**Goal.** Given a disease or outbreak figure, you will say whether it counts people who **have** an illness or people who **newly got** it, and you will choose the correct bottom number (the denominator) yourself.

**Refreshers**

- **Reading an outbreak curve:** a chart of cases by the day symptoms began shows the timing and shape of an outbreak, and the newest days may be incomplete because reports arrive late.
- **The "99% accurate" test:** what a positive result means depends heavily on how common the illness is among the people tested.
- **Incentives and feedback loops:** a stock is an amount that builds up, flows fill or drain it, and people tend to improve whatever number they are rewarded for.

**When to use this.** Reach for this procedure whenever someone says "cases are up," "the rate is falling," "one in four got sick," or "it spreads easily at home."

> [!question] Entry Prediction  
> In a town of 10,000, the number of people living with a lifelong illness rose from 500 to 585 over two years. A headline says, "Spread is accelerating."
>
> Must the headline be true? Name one other way the number could rise.

> [!check]- Answer & Why  
> No. The 585 counts everyone who **currently has** the illness, not how many **newly got** it. The count can rise while new cases fall, if people with the illness now die less often and so stay counted for longer. Worked Example A shows exactly this.

### Conceptual Why + Worked Example

#### The tub

Picture a bathtub. The water in it is everyone who has the illness right now. The tap adds people who have just become ill. One drain removes people who recover, and another removes people who die.

<!-- tapestry-visual:start id=ch06.it02.v1 -->
![A bathtub filled by a tap labeled new cases and emptied by two drains labeled recovery and death; the water level is labeled current cases.](Attachments/ch06_it02_v1.jpg)
*The tap is incidence; the water level is prevalence.*
<!-- tapestry-visual:end id=ch06.it02.v1 -->

The tap is **incidence**: new cases appearing during a stated period, compared with the people who could have become new cases. It is a flow.

The water level is **prevalence**: all current cases at one moment, compared with everyone in the population at that moment. It is a stock. This is the "base rate" you used for test results.

The analogy breaks in two places. Water drops don't infect each other, but with a contagious illness, more sick people can produce more new cases (a reinforcing loop). People can also move into or out of town, which the picture leaves out.

$$
\text{level at end} = \text{level at start} + \text{new} - \text{recovered} - \text{died}
$$

#### Worked Example A: the headline (invented numbers)

Assume the population stays at 10,000, nobody recovers, and nobody with the illness moves in or out. A better treatment arrives in Year 2.

| Step | Year 1 | Year 2 | Why this step |
| --- | --- | --- | --- |
| Sick at start | 500 | 540 | The water already in the tub |
| Add new cases | +60 | +50 | The tap |
| Subtract deaths | −20 | −5 | The death drain |
| Sick at end | 540 | 585 | The new water level |
| **Prevalence** at end (÷ 10,000) | 54 per 1,000 | 58.5 per 1,000 | Everyone counts in the bottom number |
| At risk at start (10,000 − sick) | 9,500 | 9,460 | Someone who already has it cannot newly get it |
| **Incidence** (new ÷ at risk) | 6.3 per 1,000 per year | 5.3 per 1,000 per year | This measures how fast new cases appear |

New cases **fell**, yet prevalence **rose**. The tap slowed a little, but the death drain slowed much more. More people living with the illness is partly a sign of success here.

The level depends on both **how fast people enter** and **how long they stay**. Suppose 10 people fall ill every week and the pattern has settled:

| Each illness lasts | Sick at any one time |
| --- | --- |
| 1 week | about 10 |
| 8 weeks | about 80 |

The tap is identical in both rows.

#### Worked Example B: attack rate

An **attack rate** is the share of people at risk at the start of an outbreak who became ill during it. Despite the name, it is a proportion, not a speed per day.

Chickenpox reaches a dormitory of 300. One student arrives already sick. Of the other 299, 179 had chickenpox before and are treated as protected. During the outbreak, 30 more fall ill.

| Step | Calculation | Why |
| --- | --- | --- |
| Remove the already sick | 300 − 1 = 299 | She cannot become a new case |
| Remove the protected | 299 − 179 = 120 | They could not catch it |
| Count new cases | 30 | Only illness that started in this group |
| Attack rate | 30 ÷ 120 = **25%** | Risk for someone who could catch it |

The naive figure, 31 ÷ 300 = 10%, mixes in people who faced essentially no risk. It would badly understate the danger to an unprotected student.

#### Worked Example C: secondary attack rate

The **primary case** is the first person to fall ill in a group, such as a household. **Contacts** are the people closely exposed to that person. The **secondary attack rate** is the share of at-risk contacts who then became ill within the incubation period expected after that exposure.

Ten households hold 50 people. Each has one primary case. Of the 40 contacts, 8 are already protected, and 8 others fall ill in the expected time window.

| Step | Calculation | Why |
| --- | --- | --- |
| Remove primary cases | 50 − 10 = 40 | They brought the illness in; they did not catch it from themselves |
| Remove protected contacts | 40 − 8 = 32 | Only at-risk contacts can show spread |
| Secondary attack rate | 8 ÷ 32 = **25%** | Chance of spread to an at-risk contact |

The naive figure, 18 ill ÷ 50 people = 36%, counts the 10 who started the chains as if they were evidence of spread within the home.

#### Choosing the right number

```mermaid
flowchart TD
    Q["What is being asked?"] --> A["How many have it now?"]
    Q --> B["How quickly do new cases appear?"]
    Q --> C["What share caught it in this outbreak?"]
    Q --> D["What share of close contacts caught it?"]
    A --> A1["Prevalence: current cases / everyone"]
    B --> B1["Incidence: new cases / people at risk, per time period"]
    C --> C1["Attack rate: outbreak cases / at risk at the start"]
    D --> D1["Secondary attack rate: ill contacts / at-risk contacts"]
```

### Faded Example

A camp has 250 campers. Four arrive already ill. Of the other 246, 150 are protected. During the outbreak, 24 more fall ill.

The 4 early cases sleep in 4 separate cabins of 8. Among their 28 cabin mates, 16 are protected, and 6 of the unprotected ones fall ill within the expected window. By Friday, 18 of all the ill campers have recovered, nobody has died, and nobody has left.

> [!question] Fill the blanks
>
> 1. At risk at the start: 250 − 4 − 150 = **96**
> 2. Attack rate: _____ ÷ _____ = _____
> 3. At-risk cabin mates: 28 − _____ = _____
> 4. Secondary attack rate: _____ ÷ _____ = _____
> 5. Campers currently ill on Friday: _____
> 6. Prevalence on Friday: _____ ÷ _____ = _____

> [!check]- Answer & Why  
> 2. $24 \div 96 = 25\%$. The top counts only new cases, and the bottom only those who could become one.  
> 3. $28 - 16 = 12$.  
> 4. $6 \div 12 = 50\%$. The 4 early cases appear in neither the top nor the bottom. With only 12 contacts, chance could move this figure a lot.  
> 5. $4 + 24 - 18 = 10$.  
> 6. $10 \div 250 = 4\%$. Protected and recovered campers **stay in** this bottom number, because prevalence asks what share of everyone is ill now.
>
> The attack rate (25%) and prevalence (4%) describe the same outbreak. They answer different questions.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| People move in or out | Prevalence changes without any new illness or recovery | Count arrivals and departures as extra flows |
| You can catch it again | "People" and "illness episodes" give different counts | State which you counted; return people to the at-risk group once they can catch it again |
| Protection is unknown | Using everyone exposed may understate the risk to unprotected people | Report the denominator and say protection was not known |
| Contacts shared the same food or water | Their illness gets blamed on person-to-person spread | Check the outbreak curve and timing; cases starting too soon after the primary case may share its source |
| Several people fall ill first, together | Picking one as primary inflates spread | Treat them all as primary cases and remove them from both numbers |
| Follow-up lengths differ | Simple proportions compare unequal amounts of time | Use a person-time rate |
| Recent reports are still arriving | New cases appear to fall | Treat the newest period as incomplete |

**Link to testing.** Prevalence is a sensible starting chance for a randomly chosen person. A contact with symptoms has a much higher pre-test probability, so the same positive result means more for that person.

**Link to incentives.** Suppose a health program is paid for lowering prevalence. It could "improve" if sick people left its area or died sooner. Neither prevents a single illness.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A care home has 80 residents. On Monday, 5 have a stomach illness. Of the other 75, 30 recently had it and are treated as protected.
>
> Over 10 days, 18 more become ill. By day 10, 17 of all the ill residents have recovered and 1 has died. Nobody else has arrived or left.
>
> The first 5 cases are in 5 separate rooms with 10 roommates in total. Four roommates are protected, and 3 of the others fall ill in the expected window.
>
> Find the attack rate, the secondary attack rate and the prevalence on day 10. For each, say who is in the bottom number.

> [!check]- Answer & Why  
> **Attack rate:** at risk = $80 - 5 - 30 = 45$, so $18 \div 45 = 40\%$. The bottom holds those who could newly catch it at the start.
>
> **Secondary attack rate:** at-risk roommates = $10 - 4 = 6$, so $3 \div 6 = 50\%$. The bottom excludes the first cases and protected roommates. The group is very small, so the figure is imprecise.
>
> **Prevalence:** currently ill = $5 + 18 - 17 - 1 = 5$. Living residents = 79, so $5 \div 79 \approx 6.3\%$. The bottom is everyone present at that moment, protected or not.

> [!question] Transfer: a financing proposal  
> An insurer asks for a bonus: "Our program cut a lifelong illness from 90 to 70 per 1,000 members."
>
> Membership stayed at 10,000. At the start, 900 members had the illness. Over two years, 150 members newly developed it, 40 members who already had it joined, 50 with it died, and 340 with it left after their premiums rose.
>
> Verify the claim, then judge whether the program earned the bonus.

> [!check]- Answer & Why  
> **The arithmetic is right:** $900 + 150 + 40 - 50 - 340 = 700$, or 70 per 1,000.
>
> **The conclusion is unsupported.** The fall comes mainly from the 340 who left. Had they stayed, with membership still 10,000, the count would be 1,040, or 104 per 1,000: a **rise**.
>
> **Incidence** is roughly $150 \div 9{,}100 \approx 16$ per 1,000 over two years (approximate, because membership turned over). With no earlier figure or comparison group, you cannot tell whether the program changed it.
>
> **Incentive flaw:** paying for low prevalence rewards losing sick members. A better test compares incidence with a similar group without the program, and reports who left and why.

### Retention Anchors

| When you hear | Ask |
| --- | --- |
| "Cases are up" | New cases, or current cases? |
| "More people are living with it" | Did entry rise, or did people stay longer? |
| "10% of the group got sick" | How many in that group could actually catch it? |
| "It spreads at home" | Were first cases and protected contacts removed? |

**Invariants**

- Incidence is the tap; prevalence is the water level.
- In incidence and both attack rates, everyone in the top must come from the at-risk group in the bottom.
- Prevalence uses everyone present, including people who cannot catch the illness.

**Traps**

- Rising prevalence alone does **not** show that spread is accelerating.
- An attack rate is a share, not a speed.
- A correct number can still support a wrong conclusion if people left the denominator.
