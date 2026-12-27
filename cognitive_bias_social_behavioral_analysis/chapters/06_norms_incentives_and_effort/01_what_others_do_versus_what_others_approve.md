## What Others Do Versus What Others Approve

### Advance Organizer

**Position:** Chapter 6 (Norms, Incentives, and Effort), Unit 35 of 52.

In *Only Three Left, Thousands Sold*, other people's choices worked as a cue. This unit asks a design question: **if you truthfully tell people about others, which way will they move?**

It applies to utility bills, park signs, app notifications, team reminders and angry viral posts. Each may report behavior, a judgment about behavior, or both.

> [!question] Entry Prediction  
> A utility wants a neighborhood to use less electricity. It tells each household how much it used and what similar neighbors used on average. Electricity is measured in **kWh** (kilowatt-hours, the units on a power bill).
>
> 1. What will an **above-average** household do next?
> 2. What will a **below-average** household do next?
> 3. What one small addition might change either answer?
>
> Write down a direction (up, down, same) before opening the answer.

> [!check]- Answer & Why  
> In a field experiment on this question, above-average households cut use by 1.22 kWh per day, while below-average households raised it by 0.89. The same average pulled one group the wanted way and the other group the unwanted way.  
> [thedecisionlab](https://thedecisionlab.com/es/intervention/how-social-norms-messaging-reduced-energy-usage-by-up-to-1.72-kwhday)  
> The addition was a face. A smiley showing approval stopped low users from increasing. The average told them what was common. The face told them their low use was still the better place to be. [scranton](https://www.scranton.edu/faculty/nolan/pdfs/social-norms-reprise_perspectives_schultz-et-al2018.pdf)

---

### Intuition to Formalism

#### Concrete 1: two park signs

Visitors were taking pieces of petrified wood (ancient wood turned to stone) from a US national park. Researchers put marked pieces along paths and changed the sign at the path entrance.

<!-- tapestry-visual:start id=ch06.it01.v1 -->
![Left sign shows three hikers taking petrified wood. Right sign shows one hiker taking wood, crossed out by a red circle and bar.](Attachments/ch06_it01_v1.jpg)
*Schematic of the two sign designs: one shows what others did, the other shows what is not acceptable.*
<!-- tapestry-visual:end id=ch06.it01.v1 -->

- **Sign A** said that many past visitors had removed wood, damaging the forest. It showed three people taking pieces.
- **Sign B** asked visitors not to remove wood, to protect the forest. It showed one person taking a piece, crossed out.

> [!question] Predict  
> Which sign leads to more marked pieces being stolen, and why?

> [!check]- Answer & Why  
> Sign A. Theft was 7.92% under Sign A and 1.67% under Sign B. Per 10,000 marked pieces, that is about 792 stolen against 167: a gap of 6.25 percentage points, or about 4.7 times as much.  
> [landandwaterpartnership](https://www.landandwaterpartnership.org/documents/Summit2010/1F-User_Conflicts-Effective_Wording_on_Signs.pdf)  
> Sign A meant to say "this is a problem". It also said "many people here do this".

**How far this goes.** The two signs differed in wording, picture and number of people shown, so this contrast alone cannot say which element did most of the work. Retellings also say Sign A was worse than no sign. Treat that more cautiously: normal theft had been estimated at 1–4% of visitors in earlier work, which is a different measure from a side-by-side sign comparison. [faculty.ucr.edu](https://faculty.ucr.edu/~eschwitz/SchwitzPapers/MoralMediocrity-181005.pdf)

#### Concrete 2: the energy bill

The study behind your entry prediction followed 290 households in San Marcos, California. Households were randomly assigned to get the neighborhood average alone, or the average plus a face (smile if below it, frown if above). [thedecisionlab](https://thedecisionlab.com/intervention/how-social-norms-messaging-reduced-energy-usage-by-up-to-1.72-kwhday)[sparq.stanford.edu](https://sparq.stanford.edu/solutions/emoticons-reduce-energy-use)

| Starting position | Average only | Average + face |
| --- | --- | --- |
| Above average | down 1.22 kWh/day | down 1.72 kWh/day |
| Below average | **up 0.89 kWh/day** | no significant increase |

A rival explanation deserves a check. A household that was unusually low one week may drift back up by itself. But random assignment spreads such drift across both message groups, so drift does not explain the **difference made by the face**.

#### Representation: a pull toward the middle

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 250" role="img" aria-label="Average-only feedback pulls low and high households toward the average; adding approval holds low households in place">  
<title>Pull toward the typical level (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<text x="320" y="20" text-anchor="middle">Neighborhood average (typical level)</text>  
<text x="20" y="55" font-weight="bold">Average only</text>  
<text x="20" y="145" font-weight="bold">Average + approval or disapproval</text>  
<circle cx="150" cy="85" r="10" />  
<circle cx="490" cy="85" r="10" />  
<circle cx="150" cy="175" r="10" />  
<circle cx="490" cy="175" r="10" />  
<text x="150" y="112" text-anchor="middle">low user</text>  
<text x="490" y="112" text-anchor="middle">high user</text>  
<text x="215" y="73" text-anchor="middle">up (unwanted)</text>  
<text x="430" y="73" text-anchor="middle">down (wanted)</text>  
<text x="215" y="180">smile: stays</text>  
<text x="415" y="163" text-anchor="middle">frown: down more</text>  
<text x="20" y="235">← less electricity</text>  
<text x="620" y="235" text-anchor="end">more electricity →</text>  
</g>  
<g stroke="currentColor" stroke-width="2.5" fill="none">  
<line x1="320" y1="30" x2="320" y2="210" stroke-dasharray="6 5" />  
<line x1="164" y1="85" x2="265" y2="85" marker-end="url(#ah)" />  
<line x1="476" y1="85" x2="385" y2="85" marker-end="url(#ah)" />  
<line x1="180" y1="160" x2="180" y2="190" stroke-width="5" />  
<line x1="476" y1="175" x2="345" y2="175" marker-end="url(#ah)" />  
</g>  
</svg>

*Schematic, not to scale.*

#### Abstract: name the parts

- A **descriptive norm** is information about **what people typically do**. "Your neighbors average 15 kWh a day."
- An **injunctive norm** is information about **what people approve or disapprove of**. A smile, a frown, "please don't".
- A **boomerang effect** is when a message pushes behavior **opposite to the sender's aim**. Here, low users increased.

Let $T$ be the typical level you report and $x$ a person's current level. The working prediction for a descriptive norm alone is:

$$
\text{pull} = \text{from } x \text{ toward } T
$$

Then compare that pull with the direction you want.

| Person compared with typical | Pull from descriptive norm | Risk | Role of an approval cue |
| --- | --- | --- | --- |
| Worse than typical | toward better | low | adds disapproval of staying there |
| Better than typical | toward worse | **boomerang** | says "stay where you are" |

This is a prediction rule for a candidate mechanism, not a law of nature.

---

### First-Principles Mechanism & Misconceptions

#### Why the two norms can separate

A descriptive norm is **social proof** with a stated level: others' behavior suggests what is sensible or normal. An injunctive norm points to others' **approval**, so it draws on the wish to be accepted (**normative influence**). The match is not exact, since knowing what is common can also create pressure to fit in.

Often the two agree: most people queue, and most approve of queuing. They separate when a disapproved act is described as common.

```mermaid
flowchart TD
    M["Message about other people"] --> D["What they do<br/>descriptive norm"]
    M --> I["What they approve<br/>injunctive norm"]
    D --> P{"Where is this person<br/>relative to typical?"}
    P -->|Worse than typical| G["Pulled toward better"]
    P -->|Better than typical| B["Pulled toward worse<br/>boomerang risk"]
    I --> C["Marks which direction is good"]
    C -.->|can counter| B
    C -.->|can strengthen| G
```

#### Misconception 1: "Show how many misbehave, and people will stop"

> [!question] Predict  
> A sign reads: "Thousands of riders dodge the fare every week. It's wrong!" Will the second sentence cancel the first?

> [!check]- Answer & Why  
> **Refute:** Do not count on it. The message disapproves of the act while reporting that it is widespread. In the park, a sign stressing how much theft occurred was the worse choice.
>
> **Repair:** Put attention on the disapproval ("Riders here expect everyone to pay") and drop the crowd of offenders. Say only what is true. If most riders pay, "most riders pay" is also an honest descriptive norm that pulls the right way.

#### Misconception 2: "It worked there, so it will work here"

> [!question] Predict  
> The energy boomerang appeared in San Marcos. Will every neighbor-comparison bill make low users increase?

> [!check]- Answer & Why  
> **Refute:** No. A much larger analysis of home energy reports, covering 600,000 treatment and control households, found an average 2.0% reduction. The heaviest-using tenth cut use by 6.3%, and the lightest tenth still cut by 0.3%, so no average boomerang appeared there. In that analysis, the approval categories also did little to keep low users from increasing.  
> [econpapers.repec.org](https://econpapers.repec.org/RePEc:eee:pubeco:v:95:y:2011:i:9-10:p:1082-1095)  
> **Repair:** Treat both the boomerang and its fix as possibilities to test. Check the audience, the starting levels, the exact message, and a comparison group that gets no norm message.

#### Misconception 3: "Once I can name it, it cannot move me or fool my design"

> [!question] Predict  
> If you ask residents which energy message motivates them most, will their answers identify the one that changes behavior most?

> [!check]- Answer & Why  
> **Refute:** Not reliably. In a 2008 study by Nolan and colleagues, residents rated the "what your neighbors do" message as least motivating, yet it produced the most conservation. People can miss this influence in themselves. The study did not test whether teaching the term protects anyone.
>
> **Repair:** Measure behavior against a comparison condition. Do not rely on a label, a hunch or self-report.

---

### Contrasting Cases

#### Case A: the same hotel message, two settings

Hotels asked guests to reuse towels. In a US study, saying most guests reused theirs beat a standard environmental appeal, 44.1% against 35.1%. Researchers then ran two studies in German hotels (724 and 204 in size). There, reuse was high overall, and both kinds of message beat no message, but the norm wording showed no clear edge over the standard appeal. [pmc.ncbi.nlm.nih.gov +2](https://pmc.ncbi.nlm.nih.gov/articles/PMC4118982)

One proposed reason is that when reuse is already common, "most guests reuse" moves people little. That explanation is plausible but was not isolated by comparing the two countries, which differ in many ways.

#### Cases side by side

| Case | What is reported | Pull | Better design (must be true) |
| --- | --- | --- | --- |
| Viral post: "Everyone is clearing the rice shelves before the storm. Shameful." | Hoarding is common, and disapproved | Non-hoarders may buy more | "Neighbors are asking each other to buy only a week's supply" |
| Team reminder: "Half of you still file timesheets late." | Lateness is common | On-time filers may relax | "The team expects timesheets by Friday." Follow up privately with late filers |
| App: "Most members return library e-books on time." | Good behavior is typical | Late returners move toward on-time | Keep it, with thanks to those already on time |
| **Non-example:** "Only 3 rooms left!" | Supply, not what people do or approve | No norm pull | This is a **scarcity cue** |

#### Worked example: a grocery campaign

**Message:** "Only 3 in 10 shoppers bring their own bag. Do better!" **Goal:** more own bags.

1. **Name the target behavior.** Bringing a bag. This fixes which direction counts as success.
2. **Extract the descriptive norm.** 7 in 10 do **not** bring one. The message makes not bringing look typical.
3. **Extract the injunctive norm.** "Do better" signals disapproval, but weakly and from the store.
4. **Split the audience.** Regular non-bringers hear they are ordinary. Regular bringers hear they are unusual, so some may bother less.
5. **State rivals.** Shoppers may ignore the sign, or forget bags whatever it says.
6. **Redesign.** "Thanks for bringing your bag. Shoppers here want less plastic waste." Use the second sentence only if a survey supports it.
7. **Test.** Randomly assign stores or weeks to the old sign, new sign or no sign. Compare the share of shoppers with bags.

#### Faded example: missed appointments

A clinic texts: "1 in 5 patients missed an appointment last month." It wants fewer missed appointments.

> [!question] Complete the diagnosis
>
> 1. Equivalent statement about attendance: ______
> 2. Typical behavior to put up front: ______
> 3. Who could still be pulled the wrong way by the rate? ______
> 4. Approval cue to add: ______

> [!check]- Answer & Why
>
> 1. **4 in 5 kept their appointment.** Both describe the same outcomes (an attribute framing pair).
> 2. **Keeping it**, because it is typical and matches the clinic's aim.
> 3. **Patients who never miss.** "4 in 5" may suggest that missing now and then is ordinary.
> 4. For example, "Thank you for keeping yours, or for telling us early so someone else can have the slot." This marks what is approved and gives a clear action.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why one truthful average can improve one person's behavior and worsen another's. Say what an approval cue adds.

> [!check]- Answer & Why  
> A descriptive norm pulls people toward the typical level. Someone worse than typical moves in the wanted direction. Someone better than typical can move the unwanted way (boomerang). An injunctive cue says which side of typical is approved, which can hold the better-than-typical person in place. It does not always work.

> [!question] 2. Discrimination  
> Label each: descriptive, injunctive, both, or neither.  
> a) "8 in 10 diners here finish their plates."  
> b) "Staff here think wasting food is wrong."  
> c) "Only 2 portions left."  
> d) "You used less water than your typical neighbor 👍"

> [!check]- Answer & Why  
> a) **Descriptive:** what people do.  
> b) **Injunctive:** what people disapprove of.  
> c) **Neither:** a scarcity cue about supply.  
> d) **Both:** the comparison reports typical use, and the thumbs-up signals approval.

> [!question] 3. Novel transfer  
> A fitness app tells every user, truthfully, "Members skip 3 planned workouts a week on average." User A skips 1 and User B skips 5. Predict each, redesign the message, and describe a test.

> [!check]- Answer & Why  
> **A** may skip more, moving toward 3 (boomerang). **B** may skip fewer, also moving toward 3.
>
> **Redesign:** Tailor by starting position. Show A approval ("Great consistency, keep it up"). For B, show the comparison with encouragement toward fewer skips.
>
> **Test:** Among users like A, randomly assign the old message, the new message or no comparison, then count skips over the same period. Do the same for B. Separate groups matter because an overall average can hide opposite movements.

> [!question] 4. Viral narrative  
> A widely shared post shows a parking lot full of loose shopping carts: "NOBODY returns carts anymore. Disgusting." Diagnose it and propose one check and one rewrite.

> [!check]- Answer & Why  
> The post claims not returning is typical while disapproving of it. The vivid photo can also make the behavior seem more frequent (availability heuristic).
>
> **Check:** Out of all shoppers using carts, how many left theirs loose? One photo gives no denominator.
>
> **Rewrite (if the count supports it):** "Most shoppers here return their carts. Thanks for being one of them."

> [!question] 5. Spiral link  
> A household uses 12 kWh a day. Predict the pull if told the neighbor average is 15, then if told it is 9. Connect this to *Gain or Loss Compared With What?* What would you ask before trusting a "Thousands of homes like yours use 9" claim?

> [!check]- Answer & Why  
> Against 15, the pull is **up**. Against 9, it is **down**. The household's use is unchanged, but the comparison point differs, just as a reference point changes whether one outcome reads as a gain or a loss.
>
> Ask whether the signal is informative or manufactured: which homes, how similar, measured over what period, and by whom. A selected or invented comparison group is not good evidence of what is typical.

---

### Retention Anchors

**Primitives**

- **Descriptive norm:** what people do.
- **Injunctive norm:** what people approve or disapprove of.
- **Boomerang effect:** the message moves behavior opposite to the aim.

**Causal edges**

- Typical level reported → possible pull toward it.
- Better than typical + descriptive norm only → boomerang risk.
- Approval cue → may counter that risk.
- "This bad act is common" → may make the act seem normal.

**Refuted misconceptions**

- Stressing widespread misbehavior is not a safe deterrent.
- A result from one setting does not guarantee the same result elsewhere.
- Naming an effect does not replace measuring behavior.

**Diagnostic sequence:** Aim → what others do → what others approve → each person's starting side → rival explanations → comparison test.
