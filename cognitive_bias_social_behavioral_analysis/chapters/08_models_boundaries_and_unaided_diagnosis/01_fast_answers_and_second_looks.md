## Fast Answers and Second Looks

### Advance Organizer

So far you have studied many ways judgment goes wrong, and several ways it goes right. A price shown first pulled an estimate. A good-fitting description hid how rare a group was. A room full of confident people changed what someone said.

This unit gives you one way to **retell** those cases by asking three questions:

1. What answer showed up first?
2. Did the person check it?
3. If so, what did the check do?

This helps you organize a diagnosis, but it does not finish one. You still have to name the specific cause. The next unit asks whether knowing that name protects you.

> [!question] Entry Prediction  
> A phone case and a screen film cost $110 together. The case costs $100 **more than** the film.
>
> 1. Write the first price for the film that comes to mind.
> 2. Then decide whether you trust it, and why.
> 3. Predict: when university students get a puzzle like this, do few, about half, or nearly all give the tempting wrong answer?

> [!check]- Answer & Why  
> The film costs **$5**. The case then costs $105, which is $100 more, and the total is $110.
>
> Many people first think **$10**. But then the case would be $100, only $90 more than the film.
>
> In Shane Frederick's 2005 report on the original bat-and-ball version, more than half of students at Harvard, MIT and Princeton gave the tempting wrong answer. At some other universities it was over 80%.
>
> The arithmetic is easy. A common explanation is that many people accept the first answer without testing it against both sentences.

---

### Intuition to Formalism

#### Step 1: Three concrete scenes

**Scene A, the puzzle.** An answer ($10) appears at once. A short check would expose it. Some people run the check and some do not.

**Scene B, the plain version.** "A case and a film cost $110 together. The case costs $100. What does the film cost?" The answer $10 appears just as quickly, and it is **correct**.

**Scene C, the lines.** In Asch's line experiments, the correct match was easy to see. When others in the room all gave the same wrong answer, participants went along on about one third of those trials. Some reported that they saw the right line but did not want to stand out.

Compare them. A quick answer can be wrong (A) or right (B). A person can also know the right answer and still say something else (C).

#### Step 2: Name what you saw

- **Intuitive processing** produces an answer with little deliberate effort. You do not work through steps, and it places little demand on working memory. It usually feels fast.
- **Reflective processing** is deliberate, step-by-step work that uses your limited working memory. It usually takes longer.
- **Override** happens when reflective processing **replaces** the first answer with a different one.

Together these form what researchers call a **dual-process account**: a description of judgment using two kinds of processing.

#### Step 3: The picture

```mermaid
flowchart TD
    A["Situation: puzzle, price, post, group"] --> B["First answer arrives<br/>(intuitive processing)"]
    B --> C{"Does a deliberate<br/>check start?"}
    C -- "No" --> D["First answer stands"]
    C -- "Yes" --> E["Step-by-step work<br/>(reflective processing)"]
    E -- "agrees" --> F["Keep it"]
    E -- "finds a different answer" --> G["Replace it<br/>(override)"]
    E -- "only seeks support" --> H["Defend it"]
    D --> I["What the person says or does<br/>(social pressure can act here too)"]
    F --> I
    G --> I
    H --> I
```

Notice the last box. A private answer and a public action are separate things.

#### Step 4: The abstract rule

> **First answer → check or no check → keep, replace or defend → act.**
>
> Which path was taken and whether the result is correct are **two separate questions**.

---

#### Worked Example: the ticket with late fees

A ticket is listed at $80. At checkout, fees of $12 and $8 appear. Another seller lists a matching seat at $95 with everything included. A buyer picks the $80 listing and pays.

| Step | What to say | Why this step |
| --- | --- | --- |
| 1. Observed behavior | Buyer paid $100 when $95 was available | Start with what happened, before explaining it |
| 2. First answer | "$80 is cheaper than $95" | The visible price invites this comparison |
| 3. What a check needs | $80 + $12 + $8 = $100, which is $5 more | This shows what reflection would have to do |
| 4. Did it change the choice? | No. We do not know whether the buyer added the fees | Behavior alone does not show what went on in someone's head |
| 5. Specific mechanism | Drip pricing: fees revealed late, so the low first price drives the comparison | This says what to change |
| 6. Rival explanation | The buyer preferred something about that seller or seat | Another cause could produce the same purchase |
| 7. Comparison condition | Randomly show buyers either late fees or all-in prices for the same tickets | Separates the display from buyer preferences |

A large randomized experiment on the ticket site StubHub did compare these displays (Blake and colleagues, 2021). Hiding fees until checkout raised revenue by roughly a fifth.

Look at steps 4 and 5. "The buyer thought too fast" would not tell the seller or a regulator what to change. "Fees were revealed late" does, and it predicts that showing the total up front should shrink the problem.

#### Faded Example: the burning phone

A video shows one phone of Brand K catching fire. A viewer instantly thinks "Brand K is dangerous" and shares it. A reply then reports 3 fires among 1,500,000 Brand K phones and 4 fires among 1,000,000 Brand M phones. The viewer reads it, writes "Still, you saw that video," and keeps the post up.

Steps 1 and 2 are done for you: the viewer **shared and kept** a danger claim, and the first answer was "Brand K is dangerous."

> [!question] Complete the diagnosis  
> 3. What would a check compute?  
> 4. Did the viewer override, keep or defend?  
> 5. Name one specific mechanism.  
> 6. Name a rival explanation and a comparison condition.

> [!check]- Answer & Why  
> 3. **Rates with matching denominators.** Brand K has 2 fires per million and Brand M has 4 per million. On these figures, K's rate is lower.  
> 4. **Defended.** The viewer saw the other figures and returned to the video for support. Reading a correction is not the same as overriding.  
> 5. **Availability heuristic driven by vividness.** An example that is easy to picture stands in for how often fires happen.  
> 6. **Rival:** the viewer distrusts the reply's source or knows of other K failures. **Comparison:** randomly assign people to see the video or the same single fire in plain text, then ask how dangerous the brand is. This tests the effect of vividness, though not every reason for sharing.

---

### First-Principles Mechanism & Misconceptions

#### Why would there be a first answer at all?

Deliberate work is costly. Working memory holds only a little, and you cannot carefully recompute every face, word and price. A ready answer lets you act while attention goes elsewhere.

A check is more likely to start when something signals trouble: the answer feels doubtful, two facts clash, or someone challenges you. It also needs time, free attention and a **method**. Without the method, more thinking may only circle the first answer.

#### Retelling earlier cases

| Earlier case | First answer | What a check can and cannot do | Mechanism you still need |
| --- | --- | --- | --- |
| Sure thing or gamble | Take the sure gain, but gamble to avoid a sure loss | An outcome equivalence check can expose that the two wordings match | Framing: gain-loss coding around a reference point |
| Number you should ignore | An estimate near the number just seen | The person may adjust and still stop too close | Anchoring: insufficient adjustment or anchor-consistent recall |
| It looks the part | "Fits the description, so belongs to the group" | A natural-frequency tree can bring the group sizes back | Representativeness with base-rate neglect |
| Shortcuts that work | Choose by one familiar, useful cue | A check may simply agree | Ecological rationality: the cue fits this environment |
| Going along with a group | Your own reading of the evidence | You may check carefully and still publicly agree | Informational or normative influence |

The account supplies the outline. The last column supplies the explanation.

#### Misconception 1: "Fast is wrong, slow is right"

> [!question] Predict  
> People must answer a bat-and-ball style puzzle quickly while also holding something else in memory. Later they may take their time. Were most eventual correct solvers wrong at first?

> [!check]- Answer & Why  
> **Refute:** Often they were not. In work by Bago and De Neys (2019), many people who finally answered correctly had already done so in the hurried first response.
>
> Slow work can also fail. Motivated reasoning and asymmetric scrutiny can use effort to protect a preferred answer. In the plain price puzzle, someone who suspects a trick might change a correct $10 to $5. That is an override that makes things worse.
>
> **Repair:** Judge the answer against the evidence. Speed and effort describe how it was produced, not whether it is true.

#### Misconception 2: "These are two places in the head"

> [!question] Predict  
> A child works out 6 × 7 by adding sevens. Years later the same person just knows 42. Did multiplication need to move from one brain compartment to another for us to describe this change?

> [!check]- Answer & Why  
> **Refute:** No. The labels describe **how an answer is being produced** on a given occasion. Practice can turn step-by-step work into a ready answer. The dual-process account does not require one "fast spot" and one "slow spot," or two little decision-makers.
>
> **Repair:** Say "this answer came through intuitive processing," not "the intuitive part of the brain did it." Researchers also disagree about whether two sharply separate kinds of processing is the best description, or whether judgments vary more by degree.

#### Misconception 3: "Name the bias, or pay more, and it goes away"

> [!question] Predict  
> Someone knows the word "anchoring" and is offered a large reward for an accurate estimate. Is the anchor's pull now removed?

> [!check]- Answer & Why  
> **Refute:** Neither step guarantees it. A name is not a method, and the pull can continue through what comes to mind. In experiments in Nairobi (Enke and colleagues, 2023), very large stakes led people to spend much more time on reasoning tasks, with little or no gain on many of them.
>
> **Repair:** Ask what the person would actually have to **do** differently. Money can help when effort improves the result. It cannot supply a missing method, and in some settings payment crowds out other motives.

One more caution: a puzzle built so that the first answer fails shows that this failure **can** happen. It does not show how often shoppers or voters fail in daily life. Familiar settings with useful cues and quick feedback can produce very good intuitive answers.

---

### Contrasting Cases

|  | Case 1: the price tag | Case 2: the club vote | Non-example: the fruit stall |
| --- | --- | --- | --- |
| Scene | A shopper treats $199 as much cheaper than $200 | A member sees a budget error, watches everyone nod, then votes yes | A regular buyer spots spoiled fruit at a glance and is right |
| First answer | "It is in the hundreds, so it is cheaper by a lot" | "Something here does not add up" | "That one is bad" |
| Check | None that changes the judgment | Recomputes and confirms the error | A closer look agrees |
| Override? | No | No, the private answer was **kept** | No, none was needed |
| Specific account | Left-digit effect | Normative influence: public compliance without private acceptance | Valid cues learned through experience |

Case 2 is the trap for this model. It is tempting to say "the member did not think." In this scene the member thought and reached the right answer. The failure occurred between the private judgment and the public vote.

The fruit stall is a non-example of **error**. Quick judgment alone is no evidence of bias.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Define intuitive processing, reflective processing and override. Then explain why "intuitive processing caused it" is an incomplete diagnosis.

> [!check]- Answer & Why  
> **Intuitive processing** yields an answer with little deliberate effort. **Reflective processing** is step-by-step work using working memory. **Override** is reflection replacing the first answer.
>
> The label says roughly how an answer arose. It does not say what pulled it, such as an anchor, a frame or a vivid example. So it cannot tell you what to change or what should happen after the change.

> [!question] 2. Discrimination  
> Which case shows an override?
>
> A. Ana adds a bill slowly and confirms her first total.  
> B. Ben first thinks a club is very safe, counts its injuries per member, and changes his judgment.  
> C. Cara reads strong evidence against her first view and spends an hour finding reasons to reject only that evidence.

> [!check]- Answer & Why  
> **Only B.** Reflection replaced the first answer.
>
> A is reflection that **kept** the answer. C is reflection used to **defend** it, with asymmetric scrutiny. Long effort alone is not override. Nothing here requires B's new judgment to be correct either; that depends on whether the count was sound.

> [!question] 3. Novel transfer  
> An app offers Basic at $100, Plus at $195, and Premium at $200. Premium includes everything in Plus and more. Dee picks Premium at once. Eli compares all three features for ten minutes and also picks Premium. An ad manager says, "Dee was fooled by fast thinking; Eli was rational." Diagnose the claim.

> [!check]- Answer & Why  
> The claim does not follow. Neither choice is shown to be an error, since either person may value Premium's features.
>
> The menu suggests a specific candidate: the **attraction (decoy) effect**. Plus is dominated by Premium, which costs only $5 more and offers more. This may make Premium look especially good next to it, and careful comparison need not remove that pull.
>
> Test it by randomly showing people menus **with or without Plus** and comparing the share choosing Premium over Basic. A rise when Plus is present would support a decoy effect across the group. It would not show what happened inside Dee or Eli individually.

> [!question] 4. Spiral link  
> You start with $200. Version 1: keep $80 for sure, or take a 40% chance of keeping all $200 (otherwise nothing). Version 2: lose $120 for sure, or take a 60% chance of losing all $200 (otherwise nothing lost).
>
> Fay takes the sure option in Version 1 and the gamble in Version 2. She then sees that the versions match and switches her second choice. Retell this and name the mechanism. Is the sure option the one correct choice?

> [!check]- Answer & Why  
> Both sure options leave $80. Both gambles give a 40\% chance of $200 and a 60% chance of nothing, with an expected value of $80.
>
> Her first answers fit **framing**: risk aversion when the outcomes are coded as gains and risk seeking when coded as losses, relative to a reference point. Her outcome equivalence check led to an **override** of the second choice.
>
> The sure option is **not** uniquely correct. Choosing the gamble in both versions would also be consistent. The check exposed a reversal caused by wording, not a required level of risk.

---

### Retention Anchors

**Primitives**

- **Intuitive processing:** a ready answer with little deliberate effort.
- **Reflective processing:** deliberate steps that load working memory.
- **Override:** reflection replaces the first answer.

**Causal edges**

- Situation and past experience → first answer.
- Doubt, conflict or challenge + time, attention and a method → a more useful check becomes possible.
- Check → keep, replace or defend.
- Social pressure → public action may differ from private judgment.

**Refuted**

- ~~Fast is wrong and slow is right.~~ Either can be right or wrong.
- ~~There are two places in the head.~~ These are descriptions of processing.
- ~~A name or a reward guarantees correction.~~ Ask what changes the judgment.

**One line to keep:** *What came first, what did the check do, and which specific mechanism explains it?*
