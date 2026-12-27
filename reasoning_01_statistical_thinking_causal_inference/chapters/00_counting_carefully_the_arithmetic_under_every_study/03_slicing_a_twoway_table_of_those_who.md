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
