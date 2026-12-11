## From Words to Equations

### Advance Organizer

So far, someone has handed you the equation and you've solved it. Real problems arrive as sentences, so now you **build** the equation, solve it, and test whether the answer makes sense in the situation. This closes Chapter 3.

**What you're building on:**

- **Solving linear equations (ch03.it02):** apply the same operation to both sides to collect the unknown on one side, then undo what surrounds it.
- **Percents and proportion (ch00.it08):** a percent is a multiplier, so $20\%$ of $p$ is $0.20p$.
- **Variables and substitution (ch01.it01):** a letter stands for a number, and you can test an equation by putting numbers in for it.

Two terms for this unit: a **quantity** is something you can count or measure, and its **unit** says what is being counted (students, pesos, meters, years).

> [!question] Entry Prediction  
> A school has six students for every professor. Let $S$ be the number of students and $P$ the number of professors.  
> Which is right: **(A)** $6S = P$ or **(B)** $S = 6P$? Commit to one, and name a test that could prove you wrong.

> [!check]- Answer & Why  
> **(B)** $S = 6P$. Test it with 2 professors, which means 12 students.
>
> - (B) says $12 = 6 \times 2$, which is true.
> - (A) says $6 \times 12 = 2$, which is false.
>
> There are more students than professors, so the *smaller* count $P$ is the one that must be multiplied by 6 to match the larger one.

### Concrete-to-Abstract Model

#### Concrete: count some cases

| Professors | Students |
| --- | --- |
| 1 | 6 |
| 2 | 12 |
| 3 | 18 |
| $P$ | $6P$ |

#### Representational: draw the relationship

Line up one student beside each professor. That makes a block of $P$ students. The school needs six such blocks.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 150" width="100%" role="img">  
<title>Tape model: S is six blocks of size P (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<rect x="140" y="20" width="60" height="32" />  
<rect x="140" y="72" width="60" height="32" />  
<rect x="200" y="72" width="60" height="32" />  
<rect x="260" y="72" width="60" height="32" />  
<rect x="320" y="72" width="60" height="32" />  
<rect x="380" y="72" width="60" height="32" />  
<rect x="440" y="72" width="60" height="32" />  
<path d="M140 112 v8 h360 v-8" />  
</g>  
<g fill="currentColor" font-size="14" text-anchor="middle">  
<text x="70" y="41">Professors</text>  
<text x="70" y="93">Students</text>  
<text x="170" y="41">P</text>  
<text x="170" y="93">P</text>  
<text x="230" y="93">P</text>  
<text x="290" y="93">P</text>  
<text x="350" y="93">P</text>  
<text x="410" y="93">P</text>  
<text x="470" y="93">P</text>  
<text x="320" y="140">S = 6P (svg_diagram)</text>  
</g>  
</svg>

#### Abstract: three ideas

**1. Name the unknown with units.** A letter stands for a *number*, never for a thing.

| Vague | Precise |
| --- | --- |
| $P$ = professors | $P$ = the **number** of professors |
| $m$ = Maria | $m$ = the **amount** Maria saved, in pesos |
| $t$ = time | $t$ = Ana's age now, in years |

**2. Translate the relationship, not the word order.** English word order and equation order need not match. "5 less than $x$" means start at $x$ and take away 5, so it is $x - 5$, not $5 - x$. Before writing symbols, ask: *which amount is built from which, and how?*

**3. Check reasonableness.** Ask four questions about your answer:

- **Unit:** does it answer what was asked, in the right unit?
- **Kind:** if it counts people or tickets, is it a whole number that isn't negative?
- **Size:** is it believable next to the other numbers in the story?
- **Story:** does it satisfy every sentence of the *original wording*?

#### The invariant

An equation claims that two expressions are **the same amount**, in the same unit. To build one, find one amount that you can describe in two ways.

```mermaid
flowchart TD
    A["Read the story: what is asked?"] --> B["Name the unknown, with its unit"]
    B --> C["Write other amounts using that letter"]
    C --> D["Find one amount described two ways"]
    D --> E["Write the equation"]
    E --> F["Solve, giving a reason for each line"]
    F --> G{"Does the answer fit the original story?"}
    G -->|Yes| H["Answer in a sentence with units"]
    G -->|No| I["Recheck translation, algebra, and the story's data"]
    I --> B
```

### Worked → Faded Practice + Misconception Repair

#### Worked example

> Maria and Jun saved 850 pesos together. Maria saved 140 pesos less than twice what Jun saved. How much did each save?

**Name:** let $j$ be the amount Jun saved, in pesos. We choose Jun because Maria's amount is described *in terms of his*.

**Translate:** "twice what Jun saved" is $2j$. "140 less than" that is $2j - 140$, which is Maria's amount.

**Two descriptions of one amount:** the combined savings are $j + (2j - 140)$, and they are also 850.

| Line | Reason |
| --- | --- |
| $j + (2j - 140) = 850$ | Jun's amount plus Maria's amount is the total |
| $3j - 140 = 850$ | Combine like terms |
| $3j = 990$ | Add 140 to both sides |
| $j = 330$ | Divide both sides by 3 |

Maria saved $2(330) - 140 = 520$ pesos.

**Check against the story:** $330 + 520 = 850$. Twice Jun's amount is 660, and 140 less than that is 520. Both amounts are positive and smaller than the total.

**Answer:** Jun saved 330 pesos and Maria saved 520 pesos.

#### Faded step 1: a percent

> [!question] Complete the model  
> After a $20\%$ discount, a bag costs 960 pesos. What was the original price?  
> **Given:** let $p$ be the original price in pesos.  
> **You supply:** the equation, the solution, and a check against the story.

> [!check]- Answer & Why  
> The discount is $20\%$ **of the original price**, so it is $0.20p$.
>
| Line | Reason |
| --- | --- |
| $p - 0.20p = 960$ | Original minus discount is the sale price |
| $0.80p = 960$ | Combine like terms |
| $p = 1200$ | Divide both sides by 0.80 |
>
> **Check:** $20\%$ of 1200 is 240, and $1200 - 240 = 960$.
>
> Adding $20\%$ of 960 gives 1152, which is wrong because it takes the percent of the sale price. Testing it shows this: $20\%$ off 1152 is 921.60, not 960.

#### Faded step 2: a ratio

> [!question] Build all of it  
> A library has 3 fiction books for every 2 nonfiction books, and 450 books in total. Every book is one of the two. How many of each are there?  
> **Hint only:** decide which count is larger before writing anything.

> [!check]- Answer & Why  
> Let $n$ be the number of nonfiction books. Fiction is the larger count: 3 for every 2 means it is $\frac{3}{2}n$.
>
| Line | Reason |
| --- | --- |
| $n + \frac{3}{2}n = 450$ | The two counts make the total |
| $\frac{5}{2}n = 450$ | Combine like terms |
| $n = 180$ | Multiply both sides by $\frac{2}{5}$ |
>
> Fiction: $450 - 180 = 270$.
>
> **Check:** 270 and 180 are 90 groups of 3 and 90 groups of 2, so the ratio holds. Writing $3f = 2n$, with $f$ for the number of fiction books, would copy the word order and make fiction the *smaller* count.

#### Misconception repair 1: "Six students per professor means $6S = P$"

The mistake is tempting because "six students" looks like $6S$, as if $S$ were a label meaning "student". But $S$ is a number, so $6S$ means six times the number of students. This reversal is well documented in mathematics education research as the "students and professors problem".

Checking your algebra will **not** catch it. Suppose there are 70 people, all students or professors:

|  | Reversed model | Correct model |
| --- | --- | --- |
| Equations | $P = 6S$ and $S + P = 70$ | $S = 6P$ and $S + P = 70$ |
| Solution | $S = 10,\ P = 60$ | $S = 60,\ P = 10$ |
| Satisfies its own equations? | Yes | Yes |
| Fits the story? | **No:** 60 professors, 10 students | Yes |

Substituting into your equation tests the **solving**. Returning to the story tests the **translating**.

#### Misconception repair 2: "The keyword tells me the operation"

"More means add" and "of means multiply" fail because a word does not tell you **which amount is unknown**.

| Story | Equation | To find $x$ |
| --- | --- | --- |
| Ben has 5 pesos more than Ana, who has 20. Ben has $x$. | $x = 20 + 5$ | Add |
| Ben has 5 pesos more than Ana. Ben has 20, Ana has $x$. | $20 = x + 5$ | Subtract |
| $x$ is $30\%$ of 200 | $x = 0.30 \times 200$ | Multiply |
| 60 is $30\%$ of $x$ | $60 = 0.30x$ | Divide |
| 6 identical pens total 90 pesos; one costs $x$ pesos | $6x = 90$ | Divide |

Keywords are clues about a relationship. You still have to work out the whole relationship.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A classmate substitutes an answer into their own equation, gets a true statement, and declares the problem solved. Why is that not enough?

> [!check]- Answer & Why  
> The substitution only shows that the number solves **that equation**. If the equation misrepresents the story, a correct solution of it can still be wrong for the story. The classmate must test the number against the original sentences, as the 70-people example shows.

> [!question] 2. Apply it somewhere new  
> A show sold 40 tickets: adult tickets at 150 pesos each and child tickets at 100 pesos each. Sales totaled 4,700 pesos.  
> **(a)** How many of each were sold? Name your unknown, build, solve, and check.  
> **(b)** A second report keeps everything the same but gives sales of 4,730 pesos. What do you conclude?

> [!check]- Answer & Why  
> **(a)** Let $a$ be the number of adult tickets. The rest are child tickets, so there are $40 - a$ of them.
>
| Line | Reason |
| --- | --- |
| $150a + 100(40 - a) = 4700$ | Adult money plus child money is total sales |
| $150a + 4000 - 100a = 4700$ | Distribute 100 |
| $50a + 4000 = 4700$ | Combine like terms |
| $50a = 700$ | Subtract 4000 from both sides |
| $a = 14$ | Divide both sides by 50 |
>
> There were 14 adult and 26 child tickets. **Check:** $14 + 26 = 40$, and $2100 + 2600 = 4700$ pesos.
>
> **(b)** Now $50a = 730$, so $a = 14.6$. The algebra is valid, but you cannot sell 14.6 tickets. The report's conditions cannot all be true, so one of the total, the ticket count, or the prices is wrong. Rounding to 15 would hide the problem: $15 \times 150 + 25 \times 100 = 4750$, not 4730.

### Retention Anchors

**Core primitives**

- A letter is a number with a stated meaning and unit.
- An equation says that two expressions are the same amount.
- Translate the relationship, then test it with small numbers.

**Causal links**

- Vague naming leads to letters used as labels, which leads to reversed equations.
- Copying word order or reacting to one keyword loses track of which amount is built from which.
- Substitution catches solving errors. Rereading the story catches translation errors.

**Boundary conditions**

- Counts of people or objects must be whole numbers. Measurements such as length or money can have fractional parts.
- A negative result is impossible for a count, but can be meaningful for something like a temperature.
- A believable size does not prove an answer correct. Check every sentence of the story.
- If your equation turns out to be a contradiction, the story's conditions conflict or your translation is wrong. If it is an identity, your equation does not pin down the unknown.

**Next:** Chapter 4 begins with order and the moves allowed on inequalities.
