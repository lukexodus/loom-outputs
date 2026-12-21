## Sets, Bags and Tuples

### Advance Organizer

A database answers questions by handing back **rows** (a row is one line of a table). Sooner or later you must decide whether two answers are the same: an old query against a rewritten one, or yesterday's report against today's.

"Same" has three different meanings, and each one can give a different verdict. This unit gives you all three, plus two ways to combine collections of rows. Later work on queries depends on them.

**Refresher:** you will count and add whole numbers, and use fractions and percentages ($2/3$ means 2 parts out of 3, and a percentage is a fraction out of 100).

> [!question] Entry Prediction  
> Two shop tills print these order slips as (customer, drink, price).
>
> - Till 1: (Ana, tea, 3), (Ben, coffee, 4), (Ana, tea, 3)
> - Till 2: (Ben, coffee, 4), (Ana, tea, 3)
>
> Do the tills show "the same orders"? What total money does each show? Write down your answer and your reason.

> [!check]- Answer & Why  
> The totals are **10** and **7**. Whether the orders are "the same" depends on what you care about.
>
> If you only ask *which different slips appear*, they are the same. If you ask *how many of each*, they differ, because Till 1 has Ana's tea twice. The rest of the unit names these choices.

### Intuition to Formalism

#### Step 1: One row is a tuple

Take one slip. The bare text `(Ana, tea, 3)` leaves you guessing whether 3 is a price, a quantity or a table number. So we name each value:

`(customer: Ana, drink: tea, price: 3)`

This is a **tuple with named attributes**. An **attribute** is a named slot, such as `price`. The tuple is the whole filled-in slip.

Two tuples are equal when they have the same attribute names, with the same value under each name. The order in which you *write* the names does not matter: `(price: 3, drink: tea, customer: Ana)` is the same tuple.

#### Step 2: Three meanings of "same"

To keep things short, label the tuples:

- $r$ = (customer: Ana, drink: tea, price: 3)
- $s$ = (customer: Ben, drink: coffee, price: 4)
- $t$ = (customer: Cai, drink: juice, price: 5)

| Treat the collection as a... | What you care about | Everyday picture |
| --- | --- | --- |
| **set** | which tuples appear | a guest list: you are on it or you are not |
| **bag** (also called **multiset**) | which tuples, and how many copies of each | slips tossed loose into a box |
| **list** | which tuples, how many, and in what position | slips pushed onto a spike, one above another |

The number of copies of a tuple is its **count**. Below, square brackets show the order in which tuples are written down.

#### Worked Example 1: Are they equal?

Let $P = [r, s, r]$, $Q = [r, r, s]$ and $R = [s, r]$.

**Step A. Compare as lists, position by position.** We do this first because it is the strictest test.

| Position | $P$ | $Q$ | $R$ |
| --- | --- | --- | --- |
| 1 | $r$ | $r$ | $s$ |
| 2 | $s$ | $r$ | $r$ |
| 3 | $r$ | $s$ | (none) |

No two columns match, so all three are different lists.

**Step B. Compare as bags, by counting.** A bag ignores position, so we throw position away and keep a count of each tuple.

| Tuple | Count in $P$ | Count in $Q$ | Count in $R$ |
| --- | --- | --- | --- |
| $r$ | 2 | 2 | 1 |
| $s$ | 1 | 1 | 1 |

$P$ and $Q$ have matching counts, so they are equal bags. $R$ differs because it has one fewer $r$.

**Step C. Compare as sets, by presence.** A set ignores counts too, so any count above 0 becomes simply "present". All three contain $r$ and $s$ and nothing else. They are equal sets.

#### Worked Example 2: Union and difference

**Union** puts two collections together. **Difference** $A - B$ is what remains of $A$ after taking away what $B$ accounts for.

Let $A = [r, r, s]$ (morning) and $B = [r, t]$ (evening).

**Step A. Count first.** Position plays no part in set or bag results, so counting loses nothing we need.

**Step B. Apply each rule to one tuple at a time.**

| Tuple | Count in $A$ | Count in $B$ | Set union | Bag union | Set $A - B$ | Bag $A - B$ |
| --- | --- | --- | --- | --- | --- | --- |
| $r$ | 2 | 1 | 1 | $2+1=3$ | 0 | $2-1=1$ |
| $s$ | 1 | 0 | 1 | $1+0=1$ | 1 | $1-0=1$ |
| $t$ | 0 | 1 | 1 | $0+1=1$ | 0 | 0 |

**Step C. Read down each result column, with the reason for each rule.**

- **Set union** is $\{r, s, t\}$. Anything present on either side appears once. Curly brackets mean order is ignored.
- **Bag union** has 5 slips: three $r$, one $s$, one $t$. Each slip was a real slip, so the counts add.
- **Set difference** is $\{s\}$. Tuple $r$ is present in $B$, so it is removed entirely, however many copies $A$ had.
- **Bag difference** is one $r$ and one $s$. Each copy in $B$ cancels only *one* copy in $A$. For $t$, $0 - 1$ would be negative, and you cannot hold $-1$ slips, so the result is 0.

Difference has a direction. Here $B - A$ is just $t$, under both set and bag rules.

#### Faded Example: your turn

> [!question] Fill in the blanks  
> Let $x$ = (item: pen, price: 2), $y$ = (item: pad, price: 5) and $z$ = (item: ink, price: 7).
>
> Let $C = [x, y, x, x]$ and $D = [y, z, y, x]$.
>
| Tuple | $C$ | $D$ | Set union | Bag union | Set $C - D$ | Bag $C - D$ |
| --- | --- | --- | --- | --- | --- | --- |
| $x$ | 3 | 1 | 1 | 4 | 0 | 2 |
| $y$ | 1 | 2 | ? | ? | ? | ? |
| $z$ | ? | ? | ? | ? | ? | ? |
>
> Then find the total price of the bag union.

> [!check]- Answer & Why
>
| Tuple | $C$ | $D$ | Set union | Bag union | Set $C - D$ | Bag $C - D$ |
| --- | --- | --- | --- | --- | --- | --- |
| $y$ | 1 | 2 | 1 | 3 | 0 | 0 |
| $z$ | 0 | 1 | 1 | 1 | 0 | 0 |
>
> For $y$, bag difference is 0 because $D$ has more copies than $C$. For $z$, there is nothing in $C$ to keep.
>
> The set difference is **empty**, yet the bag difference is $\{x, x\}$.
>
> The bag union total is $4 \times 2 + 3 \times 5 + 1 \times 7 = 30$.

#### Step 3: The general rule

Let $m$ be a tuple's count in $A$, and $n$ its count in $B$. The expression $\max(a, b)$ means "the larger of $a$ and $b$".

| Operation | Set rule (result is 0 or 1) | Bag rule (result is a count) |
| --- | --- | --- |
| Equal? | each tuple is present in both or in neither | $m = n$ for each tuple |
| Union | 1 if present in at least one side | $m + n$ |
| Difference $A - B$ | 1 if $m > 0$ with $n = 0$, otherwise 0 | $\max(m - n, 0)$ |

The diagram shows what each kind of collection remembers.

```mermaid
flowchart LR
    L["LIST: which tuples, how many, what position"]
    B["BAG: which tuples, how many"]
    S["SET: which tuples"]
    L -- "forget position" --> B
    B -- "forget counts" --> S
    B -. "an explicit sort creates positions" .-> L
```

### First-Principles Mechanism & Misconceptions

**Why the verdicts differ:** each kind of collection keeps only certain information. Two collections are equal when the *kept* information matches.

Equal lists must be equal bags, because matching positions force matching counts. Equal bags must be equal sets, because matching counts force matching presence. Neither statement works in reverse.

#### Misconception 1: "Every collection of rows has a natural first row"

> [!question] Predict  
> You add Ana's slip to an empty database table, then Ben's. You ask for all the rows without requesting any sorting. Which row must come first?

> [!check]- Answer & Why  
> **Neither is promised.** Ana's may well appear first, perhaps many times in a row, but an observed habit is not a guarantee.

**Refute:** a table is treated as a bag, or as a set if repeats are ruled out. Neither has positions. PostgreSQL's documentation states that without sorting, result order is unspecified. The numbering you see on screen belongs to that one printout.

**Repair:** if you need a first row, say what "first" means. In SQL, `ORDER BY price` sorts the result by price, smallest first.

**Boundary (ties):** suppose Ana and Dee both paid 3. `ORDER BY price` settles that both come before a price of 4, but not which of the two comes first. `ORDER BY price, customer` settles that too. A sort creates order only as far as its listed attributes can tell the tuples apart.

#### Misconception 2: "Removing duplicates never changes a count or total"

A **duplicate** is an extra copy of a tuple that is already there.

> [!question] Predict  
> For $A = [r, r, s]$, what happens to the number of orders, the total money and the share of orders that were tea when you remove duplicates?

> [!check]- Answer & Why
>
| Measure | As a bag | Duplicates removed |
| --- | --- | --- |
| Number of orders | 3 | 2 |
| Total money | $3+3+4=10$ | $3+4=7$ |
| Share that were tea | $2/3$, about 67% | $1/2$, or 50% |
>
> All three change. The total falls by 3 out of 10, which is 30%.

**Refute:** removing duplicates lowers counts, and totals are built from those counts.

**Repair:** ask what a repeated tuple means. Two teas actually sold must both stay. One sale recorded twice by a faulty till should be counted once. These slips alone cannot tell you which happened. An extra attribute, such as a ticket number, would help.

**Boundary:** if no tuple appears more than once, removing duplicates changes nothing.

#### Run it in your disposable database

`CREATE TEMP TABLE` makes a table that disappears when your session ends. `INSERT` adds rows. `SELECT * FROM morning` asks for all of them.

> [!question] Predict before running  
> How many rows will each of the four combining statements return?

```sql
CREATE TEMP TABLE morning (customer text, drink text, price integer);
CREATE TEMP TABLE evening (customer text, drink text, price integer);
INSERT INTO morning VALUES ('Ana','tea',3), ('Ana','tea',3), ('Ben','coffee',4);
INSERT INTO evening VALUES ('Ana','tea',3), ('Cai','juice',5);

SELECT * FROM morning UNION ALL SELECT * FROM evening;   -- bag union
SELECT * FROM morning UNION     SELECT * FROM evening;   -- set union
SELECT * FROM morning EXCEPT ALL SELECT * FROM evening;  -- bag difference
SELECT * FROM morning EXCEPT     SELECT * FROM evening;  -- set difference

SELECT * FROM morning ORDER BY price, customer;          -- a list
```

Save it as `sets.sql`, then run this, replacing `your_database` with your database's name:

```plaintext
psql -d your_database -f sets.sql
```

> [!check]- Answer & Why  
> The four results have **5, 3, 2 and 1** rows, matching Worked Example 2. In SQL, `ALL` keeps bag counting. Plain `UNION` and `EXCEPT` use set rules.
>
> Compare the first four outputs as bags, since their row order is not promised. Only the last statement asks for an order.

#### Where this model needs care

- **Columns in SQL:** our tuples match values by name, but `UNION` and `EXCEPT` line columns up by **position**. Write the columns in the same order on both sides.
- **Exact values:** in a default PostgreSQL setup, `'Tea'` and `'tea'` are different text values, so their tuples differ.
- **The word "union":** some mathematics texts define bag union using the larger count, $\max(m, n)$. This course uses the database meaning, $m + n$, as in `UNION ALL`.
- **Missing values:** every attribute here has a value. These rules are not yet enough for blanks.

### Contrasting Cases

**Which model fits the question?**

|  | Example: a bill | Example: who visited | Non-example: unsorted output |
| --- | --- | --- | --- |
| Data | two identical tea charges | Ana scans her badge twice | rows printed Ana, then Ben |
| Question | How much is owed? | Who came in? | Who ordered first? |
| Right reading | bag: both charges count | set: Ana is one visitor | **not a list:** screen position records nothing about ordering time |

To answer the third question, the data would need an attribute such as `ordered_at`, followed by a sort on it.

**What is the same tuple?**

| Pair | Verdict | Why |
| --- | --- | --- |
| (customer: Ana, price: 3) and (price: 3, customer: Ana) | same | each name has the same value |
| (customer: Ana, price: 3) and (customer: Ana, price: 4) | different | `price` differs |
| (Ana, 3) on a scrap of paper | cannot decide as a named tuple | nothing says what 3 means |

### Exit Check

Answer from memory, on paper, before opening any key.

> [!question] 1. Mechanism recall  
> What does each of list, bag and set remember? Why can two collections that are equal as bags never be unequal as sets?

> [!check]- Answer & Why  
> A list remembers tuples, counts and positions. A bag remembers tuples and counts. A set remembers only which tuples are present.
>
> Presence can be worked out from counts: a tuple is present when its count is above 0. Matching counts therefore force matching presence.

> [!question] 2. Discrimination  
> Let $a$ = (city: Cebu, degrees: 31) and $b$ = (city: Davao, degrees: 33).
>
> Let $E = [a, b, b]$, $F = [b, a, b]$, $G = [a, b]$ and $H = [a, a, b]$.
>
> Compare $E$ with each of $F$, $G$ and $H$ as lists, bags and sets.

> [!check]- Answer & Why
>
| Pair | List | Bag | Set | Reason |
| --- | --- | --- | --- | --- |
| $E, F$ | no | yes | yes | only positions differ |
| $E, G$ | no | no | yes | the count of $b$ is 2 against 1 |
| $E, H$ | no | no | yes | same size, but the individual counts are swapped |
>
> The last pair shows that equal sizes do not make equal bags.

> [!question] 3. Unassisted production  
> Let $u$ = (part: bolt, grams: 10), $v$ = (part: nut, grams: 4) and $w$ = (part: gear, grams: 25).
>
> Monday's scans are $M = [u, u, v, u]$. Tuesday's are $T = [v, w, u, v]$.
>
> Find the set union, bag union, set $M - T$, bag $M - T$ and bag $T - M$. Then find the total grams in each of the two unions.

> [!check]- Answer & Why  
> The counts are: $u$ is 3 and 1, $v$ is 1 and 2, $w$ is 0 and 1.
>
> - Set union: $\{u, v, w\}$, totalling $10+4+25=39$ grams.
> - Bag union: four $u$, three $v$, one $w$, totalling $40+12+25=77$ grams.
> - Set $M - T$: empty, since both of Monday's tuples also appear on Tuesday.
> - Bag $M - T$: two $u$.
> - Bag $T - M$: one $v$ and one $w$.

> [!question] 4. Novel transfer  
> A teammate rewrites a query. They run `old EXCEPT new` and `new EXCEPT old`, get nothing both times, and declare the results identical. (`old` and `new` stand for the two queries' results.)
>
> Give a counterexample and a better test. What does your better test still not check?

> [!check]- Answer & Why  
> **Counterexample:** old is $[r, r, s]$ and new is $[r, s]$. Both plain differences are empty because `EXCEPT` uses set rules. Yet the totals are 10 and 7.
>
> **Better test:** use `EXCEPT ALL` in both directions. An empty $\max(m-n, 0)$ means $m$ is not larger than $n$. The reverse check means $n$ is not larger than $m$. Together they force $m = n$.
>
> **Still unchecked:** row order. That matters only if a sorted list was required, and then you must compare position by position.

> [!question] 5. Link to your disposable database  
> You reset your database, rebuild the same data and rerun an unsorted query. The rows print in a different order from before. Has the answer changed?

> [!check]- Answer & Why  
> Not on that evidence. Without a requested sort, position is not part of the answer. Compare the two results as bags, by counting each tuple or by using `EXCEPT ALL` both ways on saved copies.
>
> If readers need a fixed order, add `ORDER BY` with enough attributes to settle ties.

**Ready to move on** when you can do questions 2, 3 and 4 without looking back.

### Retention Anchors

- **Tuple:** named values. Writing order of the names is irrelevant.
- **Set:** presence. **Bag:** presence and counts. **List:** presence, counts and positions.
- **Equality:** equal lists → equal bags → equal sets, never automatically in reverse.
- **Bag union:** $m + n$. **Bag difference:** $\max(m - n, 0)$.
- **Set difference:** one appearance in $B$ removes the tuple altogether.
- **Refuted:** "Rows have a natural first one." Position needs an explicit sort, and ties need settling.
- **Refuted:** "Removing duplicates is harmless." It can change counts, totals and percentages.
