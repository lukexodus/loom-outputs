## When My Best Move Depends on Yours

### Advance Organizer

**Where you are:** Chapter 0, Unit 3 of 57. You are still building tools for reading a crisis.

**What you bring:**

- From the last unit, you can place actors, their interests (what they want) and their capabilities (what they can do) on a timeline.
- From arithmetic, you only need to compare the whole numbers 1 to 4.
- From Unit 1, states are sovereign and there is no world police, so each side makes its own choice and no higher power can make it choose differently.

**The problem this solves:** A timeline shows who did what. It does not show why two sides that both prefer calm can both end up armed. A small table can.

### Concrete-to-Abstract Model

#### The case

Arlen and Borza are invented neighbouring states. Each keeps missiles far from their shared border. Each can either **hold back** or **move them forward**, and each chooses without knowing what the other is choosing.

Arlen's leaders order the possible results like this:

1. **Most wanted:** Arlen moves forward while Borza holds back, giving Arlen an edge.
2. **Next:** both hold back, which is calm and cheap.
3. **Next:** both move forward, which is tense and costly, but Arlen is not outmatched.
4. **Least wanted:** Arlen holds back while Borza moves forward.

Borza's leaders order them the same way from their own side.

> [!question] Entry Prediction  
> Both sides like "both hold back" more than "both move forward." Where will they end up: both holding back, only one moving, or both moving forward? Write down your choice and one reason.

> [!check]- Answer & Why  
> **Both move forward.** Whatever Borza does, Arlen gets a result it likes better by moving. The same is true for Borza. Neither needs to want tension for tension to be the result. The steps below show why.

#### Step 1: Rank the four results

A **payoff** is what a side ends up with in one result. A **payoff ranking** puts the results in order for one side, with 4 for most wanted and 1 for least wanted.

|  | **Borza holds back** | **Borza moves forward** |
| --- | --- | --- |
| **Arlen holds back** | Arlen 3, Borza 3 | Arlen 1, Borza 4 |
| **Arlen moves forward** | Arlen 4, Borza 1 | Arlen 2, Borza 2 |

Arlen picks a row. Borza picks a column. The box where they meet is what happens.

The numbers are places in a queue, not amounts. A 4 is not "twice as good" as a 2. Do not add them, and do not compare Arlen's 3 with Borza's 3 as if they measured the same happiness.

#### Step 2: Find each best response

A **best response** is the choice that gets you your higher-ranked result, *given one particular choice by the other side*. Hold the other side's choice still, then compare your own two numbers.

| Suppose the other side... | Your two ranks (hold, move) | Your best response |
| --- | --- | --- |
| holds back | 3, 4 | Move forward |
| moves forward | 1, 2 | Move forward |

This table works for both Arlen and Borza because their rankings match.

#### Step 3: Test each box

In the diagram, each arrow shows one side doing better by changing **only its own** choice. The arrows test the boxes; they are not a record of events over time.

```mermaid
flowchart LR
    HH["Both hold back<br/>Arlen 3, Borza 3"]
    AM["Only Arlen moves<br/>Arlen 4, Borza 1"]
    BM["Only Borza moves<br/>Arlen 1, Borza 4"]
    MM["Both move forward<br/>Arlen 2, Borza 2"]
    HH -->|"Arlen switches: 3 to 4"| AM
    HH -->|"Borza switches: 3 to 4"| BM
    AM -->|"Borza switches: 1 to 2"| MM
    BM -->|"Arlen switches: 1 to 2"| MM
```

No arrow leaves "Both move forward." If either side alone holds back there, its rank falls from 2 to 1.

Yet both rank "Both hold back" higher. That makes "Both move forward" a **mutually worse outcome**: a result that both sides rank below some other result in the same table.

#### The method

1. Name two sides and two choices for each.
2. Rank the four boxes separately for each side, using its interests.
3. Find each side's best response to each of the other's choices.
4. Find any box where **both** choices are best responses. Neither side gains by switching alone.
5. Ask whether another box is ranked higher by **both**. If so, sensible choices have left both worse off.

Here "sensible" (often called **rational**) means only that each side picks its best response using its own ranking. It does not mean kind, wise or good.

### Worked → Faded Practice + Misconception Repair

#### Worked example: patrols at a reef

Cedra has a large coast guard and Doran a small one. Each can **send** patrols to a disputed reef or **stay away**.

|  | **Doran stays away** | **Doran sends** |
| --- | --- | --- |
| **Cedra stays away** | Cedra 2, Doran 4 | Cedra 1, Doran 3 |
| **Cedra sends** | Cedra 4, Doran 2 | Cedra 3, Doran 1 |

**1. Check Cedra, one column at a time.** If Doran stays away, sending beats staying (4 over 2). If Doran sends, sending still wins (3 over 1). *Why:* its larger force means it would rather be present in either case.

**2. Check Doran, one row at a time.** If Cedra stays away, Doran prefers to stay away (4 over 3). If Cedra sends, Doran still prefers to stay away (2 over 1). *Why:* meeting the larger force is its worst result.

**3. Put the best responses together.** Cedra sends and Doran stays away, giving ranks of 4 and 2.

**4. Compare with the other boxes.** No box is higher for both, since Cedra already has its 4. This result is lopsided, but it is **not** mutually worse.

#### Faded example: missile tests

Esra and Falk each choose to **pause** or **test** a new missile.

|  | **Falk pauses** | **Falk tests** |
| --- | --- | --- |
| **Esra pauses** | Esra 3, Falk 4 | Esra 1, Falk 2 |
| **Esra tests** | Esra 4, Falk 1 | Esra 2, Falk 3 |

Esra's part is done for you: testing is its best response whether Falk pauses (4 over 3) or tests (2 over 1).

> [!question] Finish the analysis  
> What are Falk's two best responses? Which box has two best responses? Is it mutually worse?

> [!check]- Answer & Why
>
> - **If Esra pauses, Falk pauses** (4 over 2).
> - **If Esra tests, Falk tests** (3 over 1).
> - **Both test** is the box with two best responses, because Esra tests either way and Falk's best reply to that is testing.
> - **It is mutually worse.** "Both pause" gives Esra 3 instead of 2, and Falk 4 instead of 3.
>
> Falk likes a shared pause best, but it cannot get there alone. One side's pull toward testing was enough to draw both into it.

#### Two mistakes to repair

**"One side can choose the outcome alone."** Arlen can choose to hold back, but that only chooses a row. Borza's choice then decides whether Arlen gets its 3 or its 1. You control your move, not the whole box.

**"If both sides are rational, the result must be good for both."** Arlen and Borza each chose a best response and both landed on 2. No step asked either side to pick what was best for the pair. Rational choices do not guarantee a bad result either, as the reef case shows.

#### Would a written promise fix it?

A **treaty** is a written agreement between states. With no world police, signing one does not by itself change what a side gains by breaking it. It can make a real difference when it changes the rankings, for example if breaking it is quickly noticed, answered by the other side, or costly to a state's reputation.

A real case shows a written limit ending. [Confirmed] The New START treaty, which capped the United States and Russia at 1,550 deployed nuclear warheads each, expired on 5 February 2026. The expiry alone does not tell you what either will do next. To use this tool, you would still need a supported ranking for each side. [cfr](https://www.cfr.org/articles/nukes-without-limits-a-new-era-after-the-end-of-new-start)

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Arlen's leader is sure Borza will hold back. Both sides like shared restraint better than a shared build-up. Why does the table still not point to Arlen holding back?

> [!check]- Answer & Why  
> With Borza's choice held at "hold back," Arlen compares 3 (hold) with 4 (move), so moving is its best response. Liking shared restraint more than a shared build-up does not help, because the choice in front of Arlen is between shared restraint and **having the edge**.

> [!question] 2. Apply it to a changed case  
> Arlen and Borza now agree to inspections, so any forward move is seen at once and answered. Each side now ranks the results like this:
>
> - 4: both hold back
> - 3: it moves forward while the other holds back
> - 2: both move forward
> - 1: it holds back while the other moves forward
>
> Draw the table. Find the best responses. Can you say whether the sides will end up mutually worse off?

> [!check]- Answer & Why
>
|  | **Borza holds back** | **Borza moves forward** |
| --- | --- | --- |
| **Arlen holds back** | 4, 4 | 1, 3 |
| **Arlen moves forward** | 3, 1 | 2, 2 |
>
> (Arlen's rank is listed first.)
>
> - If the other side holds back, hold back (4 over 3).
> - If the other side moves forward, move forward (2 over 1).
>
> **Two boxes** have two best responses: both hold back, and both move forward. The table alone cannot say which will happen. It depends on what each side expects the other to do.
>
> If they end at "both move forward," they are mutually worse off. If they end at "both hold back," they are not. The changed rankings make restraint able to last, but do not guarantee it. You would next want to know whether each side believes the other will hold back.

### Retention Anchors

**Core ideas**

- **Payoff ranking:** one side's order of the possible results.
- **Best response:** your better choice against one particular choice by the other side.
- **Mutually worse outcome:** a result both sides rank below another available result.

**Causal chain**

Interests → rankings → best responses → the box or boxes where neither gains by switching alone → compare with the other boxes.

**Limits of the tool**

- This version has two sides, two choices and one round, with neither seeing the other's move first.
- Ranks show order only, not the size of a gain or loss.
- A table may have one box with two best responses, two such boxes, or none.
- Repeated dealings or changed rankings can change the prediction.
- A wrong ranking can give a wrong prediction. The invented rankings here are for practice; in a real crisis you must support them.

**Next:** you will check where claims like these rankings come from and how much support each one has.
