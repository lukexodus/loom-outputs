## Only Looking for Yes: Testing Beliefs

### Advance Organizer

**Where you are:** Chapter 4, on shortcuts for judging how likely something is. Earlier units looked at how a judgment can rest on what comes to mind easily or what seems typical. This unit asks what happens next, when you **go looking for evidence**.

**Refresher:** A *fair comparison* changes one thing at a time, so you can tell what made the difference.

**Problem solved:** A shop, a team, or a viral post can collect many examples that "prove" a belief that is false. You will learn to design a check that could actually catch the mistake.

> [!question] Entry Prediction  
> I have a secret rule for sets of three numbers. The set **2, 4, 6** fits it. You suspect the rule is "numbers go up by 2." You may test one more set, and I will answer yes or no. Which teaches you the most?
>
> A. 10, 12, 14  
> B. 100, 102, 104  
> C. 1, 2, 10
>
> Choose, and write one sentence saying why.

> [!check]- Answer & Why  
> **C.** Your guess says 1, 2, 10 should get a "no." If I say "yes," you have learned that your guess is wrong. A and B fit your guess, so you expect "yes." Many rules would also say yes to them, such as "all even numbers" or "any numbers getting bigger."

### Concrete-to-Abstract Model

#### Case 1: The number game

The psychologist Peter Wason ran a game like this in 1960. Players could test as many sets as they liked before announcing the rule. The secret rule was simply **any three increasing numbers**. Only 6 of 29 players announced it without first announcing a wrong rule.

Here is an illustrative player, Maya:

| Maya's test | Does it fit her guess "up by 2"? | Answer |
| --- | --- | --- |
| 8, 10, 12 | Yes | Yes |
| 20, 22, 24 | Yes | Yes |
| 51, 53, 55 | Yes | Yes |

She announces "up by 2" and is wrong. Every test was real and every answer was accurate. The tests just could not tell her guess apart from the true rule.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" width="100%" role="img" aria-label="Maya's guess sits inside the true rule (svg_diagram)">  
<title>Why agreeing tests cannot separate two rules (svg_diagram)</title>  
<ellipse cx="290" cy="180" rx="270" ry="150" fill="currentColor" fill-opacity="0.05" stroke="currentColor" stroke-width="2" />  
<ellipse cx="180" cy="200" rx="130" ry="75" fill="currentColor" fill-opacity="0.10" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
<g fill="currentColor" font-family="sans-serif" font-size="15" text-anchor="middle">  
<text x="290" y="65" font-weight="bold">True rule: any increasing numbers</text>  
<text x="180" y="165" font-weight="bold">Guess: up by 2</text>  
<text x="180" y="205">8, 10, 12 → yes</text>  
<text x="180" y="232">20, 22, 24 → yes</text>  
<text x="440" y="190" font-weight="bold">1, 2, 10 → yes</text>  
<text x="440" y="212">(guess said no)</text>  
<text x="565" y="338">6, 4, 2 → no</text>  
</g>  
</svg>

Every set inside the small oval is also inside the big one. Testing only inside the small oval can never produce a "no." Maya needed to step outside her own guess.

#### Separate what she did from why

| Level | In this case |
| --- | --- |
| Observed behavior | Maya tested only sets that fit her guess. |
| Candidate mechanism | **Confirmation bias** |
| Rival explanation | She used a habit that often works (test what you expect to succeed), and it failed in this setup. |
| Another rival | She hurried and did not care whether she was right. |

**Confirmation bias** is the tendency to seek, read, or remember evidence in ways that favor what you already believe. This unit focuses on *seeking*. One set of choices does not prove why someone made them.

A **disconfirming test** is a check with at least one possible result that would show your belief is wrong.

This does not mean "only test things you expect to fail." If Maya had guessed something too broad, such as "any three numbers," then testing a set her guess accepts, like 6, 4, 2, could get a "no" and correct her. The question to ask is: **"Is there a result here that would force me to drop my belief?"**

#### Case 2: Four cards

Each card below has a letter on one side and a number on the other. You see:

**E** · **K** · **4** · **7**

Rule: *If a card has a vowel on one side, it has an even number on the other.*

> [!question] Predict: Which cards must you flip?  
> Flip only the cards needed to find out whether the rule is broken.

> [!check]- Answer & Why  
> **E and 7.** Only one combination breaks the rule: a vowel with an odd number.
>
> - **E** could hide an odd number, so flip it.
> - **7** could hide a vowel, so flip it.
> - **K** is not a vowel, so the rule says nothing about it.
> - **4** is fine either way. The rule does not say that even numbers require vowels.

People often choose E alone, or E and 4. In typical studies, only about 1 in 10 or fewer get it right.

#### Case 3: The same logic in a bar

Now you are an officer checking a rule: *If a person is drinking beer, the person must be over 19.* Each card is one person, with a drink on one side and an age on the other:

**Beer** · **Cola** · **Age 22** · **Age 16**

> [!question] Predict: Will more people solve this than the letter cards?  
> Say which version does better, then pick the cards.

> [!check]- Answer & Why  
> **Far more people solve the bar version.** Flip **Beer** and **Age 16**, the only two who could be underage beer drinkers. In a 1982 study by Griggs and Cox, about 3 in 4 solved the drinking version, while almost none solved their letter-and-number version.

This is a **content effect on reasoning**: problems with the same logical shape are solved at different rates depending on what they are about and what the solver is asked to do.

#### The shared structure

Call the "if" part **P** and the "then" part **Q**. The only thing that breaks "if P, then Q" is **P together with not-Q**.

```mermaid
flowchart TD
    R["Rule: if P, then Q"] --> C["Look at the visible side of one card"]
    C --> D{"Could the hidden side complete the pair P with not-Q?"}
    D -- "Visible P: vowel or beer" --> F["Yes, so flip it"]
    D -- "Visible not-Q: odd number or age 16" --> F
    D -- "Visible not-P: consonant or cola" --> S["No, so skip it"]
    D -- "Visible Q: even number or age 22" --> S
```

**Invariant:** evidence can support a rule only if the check could have come out against it.

#### Why does the bar version help?

The two versions differ in several ways at once: familiarity, the kind of rule (permission), and the goal (catch a rule breaker). That is a confound, so this contrast alone cannot say which one matters.

- **Familiar topics are not enough.** A study using everyday rules about which food goes with which drink found no improvement (Manktelow and Evans, 1979).
- **Permission-style rules can help even with little everyday detail** (Cheng and Holyoak, 1985), though later work found that exact wording matters.
- **The deeper explanation is debated.** Proposals include learned patterns for permissions and duties, and a special sensitivity to cheaters.

A dependable prediction is narrower than "real-life examples are easier": **when a rule states what someone is allowed or required to do, and the task is to catch violators, people usually pick the right cases more often.**

### Worked → Faded Practice + Misconception Repair

#### Worked example: The banner that "works"

A shop team says, "Our free-shipping banner makes people buy." Their proof is 40 orders from shoppers who saw it. Free shipping itself applies to everyone.

| Step | Action | Why |
| --- | --- | --- |
| 1. Split behavior from cause | Observed: 40 buyers saw the banner. Claimed: the banner caused buying. | Seeing it and then buying does not show cause. |
| 2. Name the losing result | "If shoppers buy at the same rate or less with the banner, we are wrong." | This is written before looking, so it is harder to explain away later. |
| 3. Build a fair comparison | Randomly show the banner to half of new visitors. Change nothing else. | Random assignment helps make the groups alike. |
| 4. Count everyone | With banner: 40 of 500 bought, or 8%. Without: 40 of 500, or 8%. | The denominator includes people who did *not* buy. |
| 5. Conclude carefully | The difference is 0 percentage points. This test gives no support for the claim. | A small effect could still be missed, so repeat with more visitors if it matters. |

The 40 orders were true. They were also exactly what you would see in this test if the banner did nothing.

#### Faded practice 1: The planning meeting

A club believes, "People come to our events because we serve food." At the meeting, members take turns recalling crowded events that had food.

- **Step 1 (done):** Observed: some events with food were crowded. Claimed: food caused attendance.
- **Step 2 (done):** The meeting collected only agreeing examples. Adding more speakers added more of the same kind.
- **Step 3 (yours):** What should the club check, and what result would count against the belief?

> [!question] Complete step 3  
> Name the comparison and the losing result.

> [!check]- Answer & Why  
> Compare similar events **with and without food**, keeping topic, day, time, and advertising alike. If possible, decide by coin flip which events get food. The belief loses support if attendance without food is about the same or higher. Looking up past food-free events is a useful start, but those may differ in other ways.

#### Faded practice 2: The gym audit

Rule: *A member who pays the student price must have a student ID on file.* Four records show one fact each: **student price**, **full price**, **ID on file**, **no ID**.

> [!question] Which records must be opened?  
> Identify P and not-Q first.

> [!check]- Answer & Why  
> P is "pays student price." Not-Q is "no ID on file." Open **student price** (the ID may be missing) and **no ID** (the person may be paying the student price). A full-price member cannot break the rule, and neither can a member with an ID.

#### Misconception repair

| Tempting idea | Repair |
| --- | --- |
| "Enough agreeing examples establish a rule." | Maya could collect 1,000 yes answers and still not separate "up by 2" from "increasing." Ask what each example could have ruled out. |
| "People who fail the card puzzle will fail this way everywhere." | Content and task change performance. A result from an abstract puzzle has limits. Success in the bar version also does not show that someone will test their own favorite belief well. |
| "I know the name confirmation bias, so I am protected." | A name is not a procedure. In one study, a semester-long logic course barely improved card-task performance. Write down the losing result before you look. |
| "A large enough reward will make people test properly." | Rewards sometimes improve performance and often do not. In a 2001 experiment where information choices affected earnings, people still favored confirming information, even with practice. Trying harder with the same strategy may not help. |

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A friend says, "I passed all 6 exams where I wore my blue shirt, so the shirt helps." Explain why this record cannot show that, and design a better check.

> [!check]- Answer & Why  
> All six cases include the shirt, so there is nothing to compare them with. The friend might pass just as often in any shirt. A disconfirming test would flip a coin before each of many future exams to decide on the blue shirt or another one, keep preparation as similar as possible, and record every result. About equal or lower pass rates with blue would count against the claim. A few exams would leave much room for chance.

> [!question] 2. Transfer to a new problem  
> A warehouse rule says, *If a parcel is marked FRAGILE, it must be padded.* Group A is asked, "Is the sentence 'if a card has a star, it has a stripe' true?" Group B is asked, "You are the inspector. Catch any packer who broke the parcel rule."
>
> (a) Which group should choose correctly more often? (b) What should Group B inspect? (c) Can this comparison show that rule-breaker wording caused the gap?

> [!check]- Answer & Why  
> **(a)** Group B is predicted to do better, because the task concerns a requirement and asks them to catch violations.
>
> **(b)** Inspect parcels **marked FRAGILE** (are they padded?) and **unpadded** parcels (are they marked FRAGILE?).
>
> **(c)** No. Topic and instructions both changed. To isolate the wording, give both groups the same parcels and rule, randomly assign them, and change only "check whether this sentence is true" versus "catch a packer who broke it." The effect of that single change could be smaller than the gap between A and B.

### Retention Anchors

**Core primitives**

- **Confirmation bias:** favoring what you already believe when seeking, reading, or remembering evidence.
- **Disconfirming test:** a check that has a possible result that would defeat the belief.
- **Content effect on reasoning:** the same logic is solved at different rates in different contents and tasks.

**Causal edges and test logic**

- Testing only cases where "yes" is guaranteed → no chance to discover the error.
- Stating the losing result first → a clearer standard for judging the evidence.
- Permission or duty rule plus a search for violators → usually better card choices.
- "If P, then Q" → check **P** and **not-Q**.

**Boundary conditions**

- Testing an expected "yes" is useful when it could come back "no."
- Familiar content alone does not guarantee better reasoning.
- One behavior does not prove that confirmation bias caused it.
- One test can miss a small effect, so sample size and replication still matter.
