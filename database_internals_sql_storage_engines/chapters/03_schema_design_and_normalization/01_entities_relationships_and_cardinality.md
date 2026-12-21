## Entities, Relationships and Cardinality

### Advance Organizer

So far you have queried tables that someone else designed. This chapter is about designing them, and this unit is the first step:

**plain-language requirements → entity–relationship (ER) sketch → tables (next unit)**

- **Requirements** are a written description of what the system must record and which rules it must obey.
- A **business rule** is a rule that comes from how the organisation works, such as "a copy is lent to only one person at a time".
- An **ER sketch** is a small drawing of the kinds of things we record and how they connect.

**The problem it solves:** if you misunderstand "how many of this can go with that", you build a database that rejects legitimate facts or accepts impossible ones.

**Refresher (ch01.it01):** a *relation* is a set of tuples with named attributes, its *schema* describes those attributes, and a *candidate key* is a smallest set of attributes whose values can never pick out two different tuples.

> [!question] Entry Prediction  
> A library's data today shows three members, each holding exactly one copy of a book. How many copies is one member *allowed* to hold?
>
> (a) exactly one (b) at most one (c) the data cannot tell you
>
> Commit to an answer and a one-sentence reason.

> [!check]- Answer & Why  
> **(c).** The data shows what has happened so far, not what is permitted. Ana could borrow a second copy this afternoon. Only the library's rule can say whether that is allowed.

---

### Intuition to Formalism (Concreteness Fading)

#### Start with particular things

Here are the requirements used throughout this unit. The sentences are numbered so that you can cite them.

1. The library records each book **title** with its ISBN (a catalogue number) and title text.
2. Each title has one or more **authors**. An author has an author number and a name, may have written many titles, and is listed only if at least one of their titles is listed.
3. The library may own several physical **copies** of a title. Each copy has a barcode and a shelf label, and is a copy of exactly one title. A title can be listed before any copy arrives.
4. Each **member** has a member number and a name. A copy is held by at most one member at a time. A member may hold several copies or none. Only the current holder is recorded.
5. A member may be given one locker. A locker has a number and goes to at most one member at a time. Some lockers are free.

Before naming anything, picture some actual objects and their links:

```mermaid
flowchart LR
    Ana["Member: Ana"] -->|holds| C1["Copy C1"]
    Ben["Member: Ben (holds nothing)"]
    C1 -->|is a copy of| Dune["Title: Dune"]
    C2["Copy C2 (on the shelf)"] -->|is a copy of| Dune
    Emma["Title: Emma (no copies yet)"]
```

Notice that Ben, C2 and Emma have "missing" links, and all three situations are legal.

#### Name the parts

| Term | Plain meaning | Library example |
| --- | --- | --- |
| **Entity** | A *kind* of thing we keep facts about, whose members we can tell apart | Copy |
| **Instance** | One particular member of that kind | copy C1 |
| **Attribute** | A named fact recorded about each instance | barcode, shelf label |
| **Relationship** | A named kind of link between entities | Copy *is a copy of* Title |

Watch the wording: a **relation** (ch01) is a set of tuples. A **relationship** is a link between kinds of things. They are different ideas with similar names.

#### Count in both directions

Take the link between Title and Copy. Ask four questions.

| Question | Answer | Instance that shows why |
| --- | --- | --- |
| Pick **one title**. *Fewest* copies allowed? | 0 | Emma has none (sentence 3) |
| Pick **one title**. *Most* copies allowed? | many | Dune has C1 and C2 |
| Pick **one copy**. *Fewest* titles allowed? | 1 | A copy of nothing is rejected |
| Pick **one copy**. *Most* titles allowed? | 1 | C1 cannot be both Dune and Emma |

#### The general rule

For a relationship between entities A and B, and in **every state the rules allow** (not only today's):

$$
\text{for every } a \text{ in } A:\quad \text{min} \le (\text{number of } B \text{ instances linked to } a) \le \text{max}
$$

Then repeat from B's side. This gives two separate properties.

**Cardinality** comes from the two *maximums*. "M" and "N" both mean "many"; two letters show that the counts need not match.

| Most B per one A | Most A per one B | Name |
| --- | --- | --- |
| 1 | 1 | **1:1** (one-to-one) |
| many | 1 | **1:N** (one A, many B) |
| many | many | **M:N** (many-to-many) |

**Participation** comes from the *minimums*. A's participation is **mandatory** if every A must have at least one link (min = 1), and **optional** if an A may have none (min = 0).

#### Drawing it: crow's-foot notation

Each end of a line carries two marks: a minimum and a maximum.

| Marks at an end | Mermaid text (left end / right end) | Meaning |
| --- | --- | --- |
| bar, bar | `||` / `||` | exactly 1 |
| circle, bar | `|o` / `o|` | 0 or 1 |
| bar, three-pronged "foot" | `}|` / `|{` | 1 or more |
| circle, foot | `}o` / `o{` | 0 or more |

**Reading rule:** the marks next to box B answer "for **one A**, how many B?" You look across the line to the far end.

#### Worked example: from paragraph to sketch

**Step 1: Sort the nouns.** We do this first because lines can only connect entities.

| Noun | Verdict | Reason |
| --- | --- | --- |
| title, author, copy, member, locker | entity | Many instances to tell apart, each with facts or links of its own |
| ISBN, barcode, shelf label, name | attribute | A single recorded fact about one instance |
| library | neither | There is only one, and the requirements record nothing about it |
| "book" | ambiguous | It could mean Title or Copy, which follow different rules |

A locker has only a number, yet it is an entity: free lockers must exist even with no member.

**Step 2: Name the links.** Title *has* Copy, Author *writes* Title, Member *holds* Copy, Member *is assigned* Locker. Verbs in the requirements are good clues.

**Step 3: Get all the numbers, each with a justification.** Title and Copy are done above. Here are the other three.

| For one… | min..max | Justifying instance or forbidden case |
| --- | --- | --- |
| Author → titles | 1..many | An author with no listed title is rejected; one may have two |
| Title → authors | 1..many | A title with no author is rejected; two co-authors are fine |
| Member → held copies | 0..many | Ben holds none; Ana may hold C1 and C2 |
| Copy → holders | 0..1 | C2 is on the shelf; C1 cannot be with Ana and Ben at once |
| Member → lockers | 0..1 | Ben has none; nobody gets two |
| Locker → members | 0..1 | A locker may be free; two members cannot share it |

"May be given one locker" is read here as *at most* one. In a real project, write that assumption down and confirm it.

**Step 4: Draw.** The drawing is last because it only records decisions already justified.

```mermaid
erDiagram
    AUTHOR }|--|{ TITLE : "writes"
    TITLE ||--o{ COPY : "has"
    MEMBER |o--o{ COPY : "currently holds"
    MEMBER |o--o| LOCKER : "is assigned"
    AUTHOR {
        int author_no
        string name
    }
    TITLE {
        string isbn
        string title_text
    }
    COPY {
        string barcode
        string shelf_label
    }
    MEMBER {
        int member_no
        string name
    }
    LOCKER {
        int locker_no
    }
```

#### Faded example: you finish it

> [!question] Complete the blanks  
> "A music school records students and teachers. Every student has exactly one mentor teacher. A new teacher may have no students yet, and an experienced one may mentor several. Each student has a main instrument, such as cello; nothing else is recorded about instruments."
>
> Given: Student and Teacher are entities. One student → teachers is **1..1**.
>
> 1. One teacher → students is ***..***
> 2. The cardinality name is ___
> 3. Whose participation is mandatory, and whose is optional?
> 4. What is "instrument", and why?

> [!check]- Answer & Why
>
> 1. **0..many.** A new teacher is the instance with zero. A teacher with two students is the instance with many.
> 2. **1:N**, one Teacher to many Students. The two maximums are "many students per teacher" and "one teacher per student".
> 3. **Student is mandatory** (every student needs a mentor). **Teacher is optional** (a teacher may have none).
> 4. **An attribute of Student.** It is one recorded value, and the school keeps no facts or other links about instruments.

---

### First-Principles Mechanism & Misconceptions

#### Why ask in both directions?

One direction does not determine the other. "Each copy is of exactly one title" is true whether a title may have one copy or fifty. You need a second rule to settle that.

#### Why it matters for queries

Cardinality tells you about join fan-out before you write any SQL:

- **Max is many:** joining from Title to its copies can repeat Dune once per copy. The result grain becomes one row per title–copy pair.
- **Max is 1:** that join step cannot multiply rows.
- **Min is 0:** an inner join can drop instances such as Emma. Make Title the preserved side of an outer join to keep it.

#### Misconception 1: "Every noun becomes a table"

**Predict:** "Copies have shelf labels." Does *shelf label* need its own box?

**Refute:** The library records nothing about a shelf except the label written on a copy. A separate box would have only that value in it and would answer no new question. "Library" is a noun too, with nothing to tell apart. "Book" is one noun hiding two entities.

**Repair:** Ask two things. Are there distinct instances to tell apart? Do we need facts or links about them beyond a single value? This is a judgement guide, not a mechanical law. If the library starts recording each shelf's floor and capacity, or must list empty shelves, **Shelf becomes an entity**.

#### Misconception 2: "I can read cardinality from the data"

**Predict:** What is the largest `copies_held` this query returns? Does that prove a limit? It is safe to run in `psql`; `VALUES` writes rows directly into the query, so no table is created or changed.

```sql
WITH holding(member_no, barcode) AS (
    VALUES (1, 'C1'), (2, 'C2'), (3, 'C3')
)
SELECT member_no, COUNT(*) AS copies_held
FROM holding
GROUP BY member_no
ORDER BY member_no;
```

**Refute:** Every count is 1. Now add `, (1, 'C4')` after `(3, 'C3')` and run it again. Member 1's count becomes 2. Sentence 4 always allowed this; the first set of rows simply had not shown it.

**Repair:** A legitimate record with two links **disproves** "at most one". No number of one-link records can **prove** it. The same holds for minimums: every current title having a copy does not make copies mandatory, because tomorrow's new title may have none. Use data to raise questions, and business rules to answer them.

#### Boundary conditions

- **Time scope matters.** "At a time" and "ever" can give different cardinalities (see below).
- **Requirements can be silent.** State an assumption and ask whoever owns the rule.
- **"One or many" is coarse.** A rule such as "at most 5 copies" needs a written note beside the line.
- **Rules change.** A sketch is correct only relative to the rules it was drawn from.

---

### Contrasting Cases

| Case | Rule | Sketch result |
| --- | --- | --- |
| **A. Current holder** | Only who has each copy *now* | Member to Copy is **1:N**; both sides optional |
| **B. Loan history** | Keep every past loan and its date | Over time, Member to Copy is **M:N** |
| **C. Locker** | At most one each way | **1:1**; both sides optional |
| **Non-example** | "Every copy has one barcode" | **Not a relationship**: barcode is an attribute |

**Look closer at B.** Ana can borrow C1 in March and again in June. A plain "Ana borrowed C1" link says only that the pair is connected; it cannot hold two separate occasions. So the occasion itself becomes an entity, **Loan**, with its own loan number and date:

```mermaid
erDiagram
    MEMBER ||--o{ LOAN : "makes"
    COPY ||--o{ LOAN : "is lent in"
```

Each loan involves exactly one member and one copy. Members and copies may each have zero or many loans. A noun that looked like a simple verb ("borrows") earned a box because each occurrence has its own identity and facts.

---

### Exit Check (Unassisted Production)

Answer without scrolling up.

> [!question] 1. Mechanism recall  
> Why can observed data disprove "at most one" but never prove it?

> [!check]- Answer & Why  
> "At most one" is a claim about **every allowed state**, including future ones. One legitimate instance with two links is a counterexample, so the claim is false. Records with one link show only that two has not happened yet. (If the two-link record might be a data-entry error, check it against the rule before changing the design.)

> [!question] 2. Discrimination  
> Give the cardinality and participation for each rule set.
>
> A. "A parking permit covers exactly one car. A car has at most one permit, and old permits are deleted."
>
> B. "A parking permit covers exactly one car. A car collects a new permit each year, and all are kept."

> [!check]- Answer & Why  
> **A: 1:1.** Permit is mandatory (it must cover a car). Car is optional (it may have no permit).
>
> **B: 1:N**, one Car to many Permits. Participation is unchanged. Only the maximum on the permits-per-car side changed, because keeping history lets one car have several.

> [!question] 3. Novel transfer  
> Draw the sketch, and give one justifying instance for each maximum and minimum.
>
> "A conference is held in Cebu. Each talk has a title and length, and is given by one or more speakers. A speaker has a name and email, and is recorded only once they have a talk; they may give several. A talk is placed in at most one room and may be unscheduled. A room has a name and capacity, and hosts any number of talks, including none."

> [!check]- Answer & Why  
> **Entities:** Talk, Speaker, Room. Title, length, name, email and capacity are attributes. Cebu and the conference are not entities: there is only one conference, and nothing is asked about cities.
>
> 
>
```mermaid
erDiagram
    SPEAKER }|--|{ TALK : "gives"
    ROOM |o--o{ TALK : "hosts"
```
>
| For one… | min..max | Why |
| --- | --- | --- |
| Speaker → talks | 1..many | No talk means not recorded; two talks allowed |
| Talk → speakers | 1..many | A talk needs a speaker; a pair can co-present |
| Room → talks | 0..many | An empty room is fine; so are three talks |
| Talk → rooms | 0..1 | Unscheduled is allowed; two rooms are not |
>
> Speaker to Talk is **M:N**, mandatory on both sides. Room to Talk is **1:N**, optional on both sides.

> [!question] 4. Spiral link (ch01.it01)  
> For Copy instances with attributes barcode, ISBN of the title, and shelf label: today all three columns happen to have no repeated values. Which can you trust as a candidate key, assuming barcodes are never shared between copies? Why is this like reading cardinality?

> [!check]- Answer & Why  
> **Barcode**, because the stated rule forbids two copies from sharing one. ISBN cannot be a key: sentence 3 allows two copies of one title. A shelf label can also repeat, since nothing limits a shelf to one copy. A key, like a maximum of one, is a promise about **all allowed states**. Today's lack of repeats proves neither.

---

### Retention Anchors

**Primitives**

- Entity: a kind of thing with instances to tell apart. Attribute: one recorded fact about an instance.
- Relationship: a kind of link between entities.
- Cardinality: the two maximums (1:1, 1:N, M:N).
- Participation: the minimums (0 is optional, 1 is mandatory).

**Causal edges**

- Business rule → allowed states → minimum and maximum.
- Maximum of many → a join can fan out.
- Minimum of zero → an inner join can lose instances.
- Repeated occasions with their own facts → the occasion becomes an entity.

**Refuted**

- ~~Every noun is a table.~~ Some nouns are attributes, some are neither, and some hide two entities.
- ~~Current rows reveal cardinality.~~ Rows can disprove a limit but cannot establish one.

**Next:** ch03.it02, *From Diagram to Tables*, turns this sketch into relations.
