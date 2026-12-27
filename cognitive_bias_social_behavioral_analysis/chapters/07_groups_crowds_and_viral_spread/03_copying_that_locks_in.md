## Copying That Locks In

### Advance Organizer

**Where you are:** Chapter 7 asks how choices spread through groups. You already know that other people's answers can pull on yours. This unit asks what happens when people choose **one at a time** and each can see what earlier people chose.

**Two refreshers:**

- **Chance from a tally:** a chance is the share of times something happens over many tries, and expected value is the average payoff per try.
- **Why people agree:** we may follow others because their answers seem to tell us something (informational influence) or because we don't want to stand out (normative influence).

**Problem solved:** "Thousands chose it" sounds like strong evidence. You will learn to work out how much evidence is actually in that number.

> [!question] Entry Prediction  
> A coin flip secretly picks one of two jars. The **Red jar** holds 2 red balls and 1 blue. The **Blue jar** holds 2 blue balls and 1 red.
>
> Players take turns. Each draws one ball, looks at it privately, puts it back, and announces which jar they think was picked. Everyone knows the rules and wants to be right. A player whose evidence is exactly even goes with their own ball.
>
> The two players before you said "Red." You draw **blue**.
>
> 1. Which jar should you guess?
> 2. If you and 997 later players all say "Red," how much surer should the next person be than you were about the first two guesses?

> [!check]- Answer & Why
>
> 1. **Red.** The first two guesses reveal two red balls, which outweigh your one blue ball.
> 2. **No surer at all.** You would have said "Red" with either color, so your guess tells nobody what you drew. The same is true of everyone after you.

### Concrete-to-Abstract Model

#### Start with a lawn

Picture a lawn between a gate and a door. The first two walkers happen to take a bending route. The next walker sees their footprints and follows. Soon there is a deep dirt path, while a shorter straight route lies untouched.

<!-- tapestry-visual:start id=ch07.it03.v1 -->
![A lawn with a deep curved dirt path full of walkers, while a shorter straight route across the grass is unused. A new walker at the gate looks at the first footprints.](Attachments/ch07_it03_v1.jpg)
*A few early steps can shape where many later people walk.*
<!-- tapestry-visual:end id=ch07.it03.v1 -->

**What matches:** the *first footprints* stand for early choices. The *new walker* reads them as a hint. The *worn path* is the growing record. The *shorter untried route* is information that never gets used.

**Where the picture breaks:**

- A worn path really does become easier to walk. In the jar game, more guesses do nothing to the jar or to the quality of the answer.
- Walkers can see the shortcut for themselves. In the jar game, other people's clues are hidden.
- Grass takes a long time to regrow. A locked-in belief can sometimes be unlocked quickly.

#### Trace the jar game

| New term | Plain meaning | In the jar game |
| --- | --- | --- |
| **Private clue** | Evidence only you see | Your ball's color |
| **Visible choice history** | The record of what earlier people chose, but not why | The announced guesses |
| **Information cascade** | The history outweighs your clue, so you sensibly choose the same way whatever your clue says | Saying "Red" with a red or a blue ball |

**Player 1** draws red and says "Red." Everyone can infer the ball was red.

**Player 2** also draws red and says "Red." A blue ball would have made the evidence even, and Player 2 would then have said "Blue." So everyone can infer a second red ball.

**Player 3** draws blue. Imagine 54 games, with 27 using each jar. Count how often the balls come out *red, red, blue*:

| Jar used | Games | Games showing red, red, blue |
| --- | --- | --- |
| Red jar | 27 | 4 |
| Blue jar | 27 | 2 |

Of those 6 games, 4 used the Red jar, a chance of 2 in 3. If a correct guess pays $3, saying "Red" is worth $2 on average, and saying "Blue" is worth $1.

**Player 4** knows Player 3 would have said "Red" either way. Player 4 therefore has the same two informative guesses that Player 3 had, and follows too. So does Player 1,000.

#### See the structure

```mermaid
flowchart TD
    c1["Private clue 1: red"] --> g1["Choice 1: Red"]
    c2["Private clue 2: red"] --> g2["Choice 2: Red"]
    g1 -->|"seen by player 2"| g2
    g1 --> h["Visible history reveals two red clues"]
    g2 --> h
    h --> g3["Choice 3: Red"]
    c3["Private clue 3: blue"] -.->|"outweighed"| g3
    g3 --> h2["Longer history, still only two revealed clues"]
    h2 --> g4["Choice 4 and later: Red"]
    c4["Later private clues"] -.->|"outweighed"| g4
    e["New public evidence: a blue ball shown to all"] -->|"can unlock"| h2
```

**The core rule:** a choice tells you about someone's clue only if **a different clue would have led to a different choice**. Call this the **flip test**: flip the clue in your head and ask whether the choice flips too.

#### How a crowd locks in wrongly

Suppose the Red jar is the true one. Look at the first two balls across 9 typical games:

| First two balls | Games out of 9 | Result |
| --- | --- | --- |
| Red, red | 4 | Locks onto Red (right) |
| Blue, blue | 1 | Locks onto Blue (wrong) |
| One of each | 4 | They cancel, and the game starts over |

Among games that lock, the ratio is 4 right to 1 wrong. So in the long run, **1 crowd in 5 locks onto the wrong jar**, however large the crowd is.

One player guessing alone is right 2 times in 3, about 67%. This huge crowd is right only 4 times in 5, or 80%.

#### How new public evidence breaks the chain

After the lock, someone draws an extra ball and shows it to everyone. It is blue. The public evidence is now two red and one blue.

The next player's own ball matters again:

- With a blue ball, the evidence is even, so they say "Blue."
- With a red ball, they say "Red."

One public ball has not proved the Blue jar. Red is still ahead. But choices have started carrying information again. A crowd of 1,000 can be this easy to unlock because its agreement rests on only two clues.

#### Do real people do this?

In a laboratory version with paid guesses (Anderson and Holt, 1997), cascades formed in most rounds where the draws made one possible. People do not follow perfectly, though. A pooled analysis of many such experiments (Weizsäcker, 2010) found that when following others would have paid better than trusting one's own clue, players usually still failed to follow. The jar game shows what **can** happen, not what every crowd will do.

#### Connect to lines and lights

| Question | Obvious lines | Uncertain lights | Jar game |
| --- | --- | --- | --- |
| How good is your own evidence? | Very clear | Very unclear | Helpful but weak |
| Main reason to follow | Normative | Informational | Informational |
| What if your answer is private? | Following tends to drop | Others' estimates can still persuade | Following still makes sense if you saw the history |

### Worked → Faded Practice + Misconception Repair

#### Worked example: the two noodle stalls

Two new noodle stalls open on the same day with equal prices. Shoppers can see which line others join. By 1 p.m., Stall A has served 60 first-time buyers and Stall B has served 5. Stall A puts up a sign: "The lunch crowd's choice." Is A's food better?

| Step | Diagnosis | Why take this step |
| --- | --- | --- |
| 1. Find private clues | A friend's remark, the smell, a look at the menu | With no clue, a choice has nothing to reveal |
| 2. Find the visible history | Shoppers see the lines, not the reasons | This is what later people can copy |
| 3. Apply the flip test | An early shopper might switch if their clue changed; a later one may join A regardless | Only choices that could flip reveal a clue |
| 4. Count the evidence | Possibly far fewer than 60 useful judgments; the exact number is unknown | Head count and clue count can differ |
| 5. List rival explanations | Better food, a spot nearer the entrance, friends staying together, planted early customers | A long line alone does not prove a cascade |
| 6. Compare | On randomly chosen days, take orders at screens that hide which stall others pick | This removes the visible history |

**Prediction:** if a cascade is driving the gap, hiding the history should move A's share toward what shoppers' own clues would produce. If location or widely noticed quality is driving it, A should stay far ahead. Screens also hide waiting time, so a real study would need to account for that.

**Verdict:** a cascade is a candidate mechanism, not yet a proven one. The sign turns a head count into an advertisement, a form of social proof.

#### Faded step 1: who revealed a clue?

> [!question] Complete the trace  
> In the jar game, the first four guesses are **Blue, Red, Blue, Blue**. You are fifth and draw **red**.
>
| Player | Guess | Ball revealed | Blue's lead afterward |
| --- | --- | --- | --- |
| 1 | Blue | blue | 1 |
| 2 | Red | red | 0 |
| 3 | Blue | ? | ? |
| 4 | Blue | ? | ? |
>
> What should you guess? Will your guess reveal your ball?

> [!check]- Answer & Why
>
> - Player 3 reveals **blue**, giving Blue a lead of 1.
> - Player 4 also reveals **blue**, because a red ball would have made the evidence even and led to "Red." Blue now leads by 2.
> - Your red ball cuts Blue's lead to 1, so guess **Blue**.
> - Your guess reveals **nothing**, because you would say "Blue" with either color.
>
> In this game, a lead of 0 or 1 lets the next player's ball decide. A lead of 2 starts the cascade. This number depends on the game's rules and is not a law for all crowds.

#### Faded step 2: the meeting

> [!question] Diagnose the group failure  
> A committee speaks in order. Ana ran a small trial and recommends Supplier X. Ben read a brochure and agrees. Carla's own trial found late deliveries, but she says "X" after hearing two colleagues. Dev and Ed follow. The notes record "5 of 5 support X."
>
> What did the group lose, and what one change would help?

> [!check]- Answer & Why  
> The group lost Carla's **unique information**. Five matching verdicts hide a relevant finding, much as in a hidden profile. Dev and Ed may have added no evidence either.
>
> **Change:** collect each person's findings and reasons in writing *before* anyone hears a verdict. Collecting only private votes would miss the reasons.
>
> **Rival explanation:** if Ana is the boss, authority or fear of standing out could produce the same agreement. A private response helps test for that pressure.

#### Repair: "1,000 matching choices mean 1,000 independent judgments"

|  | Guess without seeing others | Guess in order, seeing others |
| --- | --- | --- |
| What each guess depends on | That player's ball | After the lock, the history |
| What 1,000 guesses look like | A split, roughly two-thirds for the true jar | Everyone agrees after the lock |
| Evidence in the guesses | About 1,000 separate clues | As few as 2 clues |
| Chance the final answer is wrong | Extremely small, using the majority | 1 in 5 |

The messy split is far more informative than the neat agreement. Before counting people, run an **independence check**: what did each person know that did not come from the others?

#### Three more traps

**"I know it's a cascade, so I'm immune."** Naming it does not give you other people's clues. In the jar game, an expert holding a blue ball after two red guesses should still say "Red." The improvement comes from changing what can be seen: collect clues first, share reasons, or run a public test.

**"Paying for correct answers will fix it."** Pay for your own correct guess can reward copying. It does not reward showing what you privately know. What is rewarded matters: one experiment (Hung and Plott, 2001) found that paying players according to whether the group majority was right led them to rely more on their own draws. An incentive does not automatically draw out the effort or information you want.

**"Every popular thing is a cascade."** The jar game has one-at-a-time choices, hidden clues, visible guesses, a shared goal, and equally reliable balls. Real cases may differ. People may have different tastes, choose all at once, see detailed reasons, or learn by trying the product.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why can the 500th matching choice add no evidence, even if the 500th person is careful and sensible?

> [!check]- Answer & Why  
> The history already outweighs any single private clue. The careful person would make the same choice whichever clue they had, so observers cannot work out the clue from the choice. Good reasoning by each person can therefore leave the group using very little of what its members know.

> [!question] 2. Transfer to a viral product  
> A clip is claimed to save motorcycle fuel. The first 20 users got it free in return for posting praise. The seller now shows "12,000 ordered," and most of those people ordered before anyone they knew had tried it. An independent tester then publishes matched road tests showing no fuel saving.
>
> 1. What does "12,000 ordered" show about whether the clip works?
> 2. Name one rival explanation for the sales and one comparison.
> 3. Why might the public test matter more than a private message to one buyer?

> [!check]- Answer & Why
>
> 1. **Very little by itself.** An order placed before use is not a report of saved fuel. The free posts may be a manufactured signal, and later buyers may be copying.
> 2. **Rival:** a low price or a "limited stock" message may drive orders. **Comparison:** randomly show some shoppers the order count and hide it from others, keeping price and messages the same. A higher order rate with the count would show that the count affects buying. It would not show that the clip works.
> 3. A public test gives everyone who sees it the same direct evidence, and people know that others can see it. A private message informs one person, while the visible history stays the same. The public test *can* break the chain, but some people may miss or distrust it.

### Retention Anchors

**Core ideas**

- **Private clue:** what one person knows that others cannot see.
- **Visible choice history:** what people chose, without necessarily why.
- **Information cascade:** copying makes sense whatever your own clue says.

**Cause chain**

- Early choices reveal clues → the history outweighs the next clue → that person follows → their clue stays hidden → the crowd grows faster than its evidence.

**Diagnostic questions**

- Would this choice flip if the clue flipped?
- How many separate clues support the crowd?
- Could quality, price, defaults, authority, or social pressure explain the pattern?
- What happens if the history is hidden or new evidence is shown to everyone?

**Limits**

- A cascade can be right or wrong.
- Agreement alone does not show that one occurred.
- "Two matching choices" is enough only under particular conditions, such as this jar game's rules.
