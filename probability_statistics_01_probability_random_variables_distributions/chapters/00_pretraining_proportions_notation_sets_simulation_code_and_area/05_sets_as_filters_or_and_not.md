## Sets as Filters: OR, AND, NOT

### Advance Organizer

In unit ch00.it01 you asked **"out of what?"** to find the reference whole of a proportion. This unit answers the matching question, **"which ones are in the part?"**

The problem it solves is that everyday phrases such as "urgent or database tickets" and "everything that isn't urgent" can be read in more than one way. You will learn to read them as **filters**: rules that answer yes or no for each item, so that two people build the same list and get the same count.

**Refresher:** a proportion is a part divided by its reference whole, and in a table you find a value where a row and a column meet.

A help desk has these 12 support tickets. Each may carry the tag `urgent`, the tag `database`, both, or neither.

| Ticket | Tags | Ticket | Tags |
| --- | --- | --- | --- |
| 1 | none | 7 | none |
| 2 | urgent | 8 | urgent, database |
| 3 | urgent, database | 9 | database |
| 4 | none | 10 | none |
| 5 | urgent | 11 | urgent |
| 6 | database | 12 | none |

> [!question] Entry Prediction  
> Five tickets are tagged `urgent` and four are tagged `database`. Your teammate asks for every ticket that is **"urgent or database."**  
> Write down which ticket numbers you would send, and how many there are.

> [!check]- Answer & Why  
> In mathematics and programming, the list is **2, 3, 5, 6, 8, 9, 11**, which is **7** tickets.  
> "Or" keeps a ticket if **at least one** tag applies, so tickets 3 and 8 (both tags) are included. Each appears once, because the list records *which tickets* qualify, not how many reasons each one has.  
> If you said 9, you counted tickets 3 and 8 twice. If you said 5, you left both of them out.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete sorting

Pick up one ticket at a time and ask two yes/no questions: **Is it urgent? Is it about the database?**

```mermaid
flowchart TD
    T["Take one ticket"] --> Q1{"urgent?"}
    Q1 -- yes --> Q2{"database?"}
    Q1 -- no --> Q3{"database?"}
    Q2 -- yes --> R1["Both: 3, 8"]
    Q2 -- no --> R2["Urgent only: 2, 5, 11"]
    Q3 -- yes --> R3["Database only: 6, 9"]
    Q3 -- no --> R4["Neither: 1, 4, 7, 10, 12"]
```

Each question has one answer, so each ticket follows exactly one path and lands in exactly one pile. That gives a check you can always run:

$$
3 + 2 + 2 + 5 = 12
$$

If the piles do not add to 12, a ticket was lost or counted twice.

#### Stage 2: The same piles as pictures

A **Venn diagram** draws each tag as a circle inside a box. The box holds every item being discussed. An item sits inside a circle only if it has that tag.

**Venn diagram of the 12 tickets (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 330" role="img" aria-label="Venn diagram of the 12 tickets (svg_diagram)">  
<title>Venn diagram of the 12 tickets (svg_diagram)</title>  
<rect x="5" y="5" width="510" height="320" fill="`#ffffff`" stroke="`#222222`" stroke-width="2" />  
<circle cx="200" cy="170" r="100" fill="`#3b82f6`" fill-opacity="0.18" stroke="`#1d4ed8`" stroke-width="2" />  
<circle cx="320" cy="170" r="100" fill="`#f59e0b`" fill-opacity="0.18" stroke="`#b45309`" stroke-width="2" />  
<g font-family="sans-serif" font-size="16" fill="`#111111`" text-anchor="middle">  
<text x="105" y="30">U: all 12 tickets</text>  
<text x="150" y="62">A: urgent</text>  
<text x="375" y="62">B: database</text>  
<text x="155" y="176">2, 5, 11</text>  
<text x="260" y="176">3, 8</text>  
<text x="368" y="176">6, 9</text>  
<text x="260" y="305">neither: 1, 4, 7, 10, 12</text>  
</g>  
</svg>

The same counts fit in a two-way table:

|  | database: yes | database: no | Row total |
| --- | --- | --- | --- |
| **urgent: yes** | 2 | 3 | 5 |
| **urgent: no** | 2 | 5 | 7 |
| **Column total** | 4 | 8 | 12 |

#### Stage 3: Names and symbols

A **set** is a collection in which each item is either in or out, with no repeats. Curly brackets list its contents.

- **Universe** $U$: the full set of items you have declared you are talking about. Here $U = \{1, 2, \dots, 12\}$.
- **Membership**: an item in a set is a **member** of it. $3 \in A$ reads "3 is in $A$", and $4 \notin A$ reads "4 is not in $A$".
- **Size**: $\lvert A\rvert$ is the number of members of $A$.

Let $A = \{2,3,5,8,11\}$ (urgent) and $B = \{3,6,8,9\}$ (database).

| Word | Name | Symbol | Keep an item if... | On the tickets |
| --- | --- | --- | --- | --- |
| OR | **union** | $A \cup B$ | it is in at least one | $\{2,3,5,6,8,9,11\}$ |
| AND | **intersection** | $A \cap B$ | it is in both | $\{3,8\}$ |
| NOT | **complement** | $A^c$ | it is in $U$ but not in $A$ | $\{1,4,6,7,9,10,12\}$ |

The small $c$ in $A^c$ stands for "complement". It is not an exponent.

#### Worked Example: combining filters

**Task 1:** list and count "database AND NOT urgent", written $B \cap A^c$.

1. **Declare the universe:** tickets 1 to 12. *Why:* "NOT urgent" needs a pool to choose from.
2. **Build the NOT part:** $A^c = \{1,4,6,7,9,10,12\}$. *Why:* AND compares two sets, so both must exist first.
3. **Keep what is in both:** go through $B = \{3,6,8,9\}$. Tickets 6 and 9 are in $A^c$, while 3 and 8 are not. *Why:* AND requires two yes answers.
4. **Count:** $\{6,9\}$, so the size is $2$. This matches the "database only" region.

**Task 2:** list and count "NOT (urgent OR database)", written $(A \cup B)^c$.

1. **Work inside the brackets first:** $A \cup B = \{2,3,5,6,8,9,11\}$. *Why:* the NOT applies to the whole bracket.
2. **Take what is left in $U$:** $\{1,4,7,10,12\}$. *Why:* these tickets failed the OR filter.
3. **Count and check:** $5 = 12 - 7$. This is the "neither" region.

#### Faded Example

> [!question] Finish the filter "urgent OR NOT database", written $A \cup B^c$  
> Step 1 (done for you): $B^c = \{1,2,4,5,7,10,11,12\}$.  
> Step 2: list $A \cup B^c$.  
> Step 3: count it, then check the count by naming which tickets were left out.

> [!check]- Answer & Why  
> **Step 2:** $\{1,2,3,4,5,7,8,10,11,12\}$. Start with $B^c$, then add the members of $A$ not already listed, which are 3 and 8. Tickets 2, 5 and 11 are already there, so do not write them again.  
> **Step 3:** the size is **10**. The only tickets left out are 6 and 9: they are not urgent, *and* they fail "not database". Check: $12 - 2 = 10$.

#### Check it with code

Python writes OR as `|`, AND as `&`, and "in the left set but not the right set" as `-`. `range(1, 13)` gives the whole numbers from 1 up to 12 (13 is excluded), `sorted` puts members in order, and `len` counts them.

> [!question] Predict all five printed lines, then run the script
>
> 
>
```python
universe = set(range(1, 13))
urgent   = {2, 3, 5, 8, 11}
database = {3, 6, 8, 9}

print(sorted(urgent | database))
print(sorted(urgent & database))
print(sorted(universe - urgent))
print(len(urgent | database))
print(len(urgent) + len(database))
```

> [!check]- Answer & Why
>
> 
>
```text
[2, 3, 5, 6, 8, 9, 11]
[3, 8]
[1, 4, 6, 7, 9, 10, 12]
7
9
```
>
> Line 3 has to say `universe - urgent`: the code cannot find "not urgent" until you tell it what to subtract from. The last two lines differ by 2, the number of tickets in both sets.

### First-Principles Mechanism & Misconceptions

#### Why the rules work

A set stores only one fact about each item in the universe: **in or out**. OR, AND and NOT build a new in-or-out answer from old ones. A ticket with two qualifying tags still gets a single "in", which is why it is never listed twice.

#### Misconception 1: "A or B" leaves out items in both

> [!question] Predict  
> A filter reads "urgent OR database". Ticket 3 has both tags. Does it pass?

> [!check]- Answer & Why: refute and repair  
> **It passes.** The rule asks for at least one yes, and ticket 3 gives two.  
> **Why the mistake is tempting:** in daily speech, "tea or coffee?" usually means pick one.  
> **Repair:** read OR as "at least one". If you mean **exactly one**, say so: $(A \cap B^c) \cup (A^c \cap B)$, which gives $\{2,5,11,6,9\}$, a list of 5 tickets.

#### Misconception 2: the size of a union is always the two sizes added

> [!question] Predict  
> Is $\lvert A \cup B\rvert$ equal to $5 + 4$ for the tickets? If not, what went wrong?

> [!check]- Answer & Why: refute and repair  
> **No.** The union has 7 members, not 9. Adding $5 + 4$ counts tickets 3 and 8 once as urgent and again as database.  
> **Repair:** subtract the overlap once, so each of those tickets is counted exactly once:
>
> $$
> \lvert A \cup B\rvert = \lvert A\rvert + \lvert B\rvert - \lvert A \cap B\rvert = 5 + 4 - 2 = 7
> $$
>
> **Boundary:** plain addition is correct only when the intersection has no members.

#### Where this model breaks

- **No declared universe.** "Not urgent" among these 12 tickets means 7 specific tickets. Among all tickets filed this year, it means a different collection with a different count. This is "out of what?" again.
- **No clear yes/no rule.** "The kind of important tickets" is not a usable set until someone states how to decide whether a ticket belongs.
- **Repeats matter.** If ticket 3 was reopened twice and you want to count *reopenings*, a set is the wrong tool, because it records ticket 3 only once.

### Contrasting Cases

In all three examples, the same size rule applies. What changes is the overlap.

| Case | Universe and sets | Overlap | Size of union |
| --- | --- | --- | --- |
| **Partial overlap** | Tickets 1 to 12: urgent, database | $\{3,8\}$ | $5+4-2=7$ |
| **No overlap** | Parcels 1 to 10, one label at most: red $\{1,2,3\}$, blue $\{7,8\}$ | no members | $3+2-0=5$ |
| **One set inside the other** | Numbers 1 to 10: "at least 7" $\{7,8,9,10\}$, "at least 9" $\{9,10\}$ | $\{9,10\}$ | $4+2-2=4$ |

**Non-example:** "List all the files that are not photos." Files in one folder? On your laptop? Across the company? Until the universe is named, there is no fixed list and no fixed count. "List all files **in the Downloads folder** that are not photos" repairs it, provided you also have a rule for what counts as a photo.

### Exit Check (Unassisted Production)

Answer on paper, without scrolling up or running code.

> [!question] 1. Mechanism recall  
> Explain why adding the sizes of two sets can give too large a count for their union, and why subtracting the intersection once fixes it.

> [!check]- Answer & Why  
> An item in both sets is counted once in each size, so it is counted twice in the sum, although the union holds it only once. Subtracting the intersection removes one of the two counts for each such item. Subtracting it twice would remove those items entirely.

> [!question] 2. Discrimination  
> Using the 12 tickets, list and count both filters, and say in words how they differ: $(A \cap B)^c$ and $A^c \cap B^c$.

> [!check]- Answer & Why  
> $(A \cap B)^c$ means "not both": $\{1,2,4,5,6,7,9,10,11,12\}$, size **10**. Only tickets 3 and 8 are removed.  
> $A^c \cap B^c$ means "not urgent and not database", or neither: $\{1,4,7,10,12\}$, size **5**.  
> Ticket 2 shows the difference: it is not *both*, but it is still urgent. Where the NOT sits changes the filter.

> [!question] 3. Novel transfer: build from a rule  
> $U$ is the whole numbers 1 to 15. $C$ is the numbers that are at least 10. $D$ is the even numbers.  
> List and count $C \cap D$, $C \cap D^c$ and $(C \cup D)^c$.

> [!check]- Answer & Why  
> $C = \{10,11,12,13,14,15\}$ and $D = \{2,4,6,8,10,12,14\}$.
>
> - $C \cap D = \{10,12,14\}$, size **3**, because these pass both rules.
> - $C \cap D^c = \{11,13,15\}$, size **3**, because these are at least 10 and not even.
> - $(C \cup D)^c = \{1,3,5,7,9\}$, size **5**, because these pass neither rule.
>
> Check: the union has $6 + 7 - 3 = 10$ members, and $15 - 10 = 5$.

> [!question] 4. Novel transfer: counts only  
> A club has 60 members. 35 attend on Monday, 28 attend on Thursday, and 9 attend on neither day. How many attend both days? How many attend Monday only?

> [!check]- Answer & Why  
> Members attending at least one day: $60 - 9 = 51$.  
> Let $x$ be the number attending both. Then $51 = 35 + 28 - x$, so $x = 63 - 51 = $ **12**.  
> Monday only: $35 - 12 = $ **23**.  
> Check all four regions: $23 + 12 + 16 + 9 = 60$, where $16 = 28 - 12$ is Thursday only. The universe of 60 is what lets "neither" become a union count.

> [!question] 5. Spiral link: out of what?  
> For the tickets, find (a) the proportion of **all** tickets that are urgent and database, and (b) the proportion of **urgent** tickets that are database.

> [!check]- Answer & Why  
> (a) $2/12 = 1/6 \approx 16.7\%$. (b) $2/5 = 40\%$.  
> The part is the same two tickets in both. The reference whole changes from all 12 tickets to the 5 urgent ones, so the proportion changes.

### Retention Anchors

**Primitives**

- **Universe:** the declared pool of items.
- **Member:** an item that is in a set, counted once.
- **OR** ($\cup$): at least one. **AND** ($\cap$): both. **NOT** ($^c$): in the universe but outside the set.

**Causal edges**

- Each item gets one in-or-out answer → a union never lists it twice.
- Adding two sizes counts the overlap twice → subtract the overlap once.
- NOT means "the rest of the universe" → no universe, no fixed complement.

**Refuted misconceptions**

- ~~"Or" excludes items in both.~~ It includes them.
- ~~Union size is always the two sizes added.~~ Only when there is no overlap.

**Next:** in ch00.it06 you write your first loop from a blank file.
