## The Memo as a Move

*[Unverified] This label covers the whole unit. The companies, people and point scores are invented unless I name Netflix. My readings of what a message makes harder, and the simple scoring model, are teaching inferences rather than tested findings. The Netflix facts are cited to sources.*

### Advance Organizer

In the last part of this chapter you read **what a memo's words say and hide**. Now you read **what sending it does**. A memo can change what people are able to do next, even before anything in the workplace has changed.

The problem this solves is that you can understand every sentence of a memo and still miss that your best moment to object has passed, or is about to.

**What you need first:**

- **'Final Offer' and Other Corners:** a commitment tactic makes your own backing down costly, which can make you more believable but can also trap you.
- **The Realignment Memo Read Four Ways:** wording can hide who acted, leave things out, hedge, and speak to several audiences at once.
- **Fallback:** your BATNA is the best thing you can do if no agreement is reached.

> [!question] Prerequisite check  
> A buyer says "I will not pay more than $90" in front of her whole team. Why might this be harder to take back than the same words said to the seller alone?

> [!check]- Answer & Why  
> Her team heard it, so paying $95 now costs her face with people whose opinion matters to her. The words did not change what the item is worth. They changed the **price of backing down**. If that step is unclear, review the 'Final Offer' unit before going on.

### Entry Prediction

> [!question] Commit to an answer before reading on  
> Dana runs operations and has sign-off authority to reorganize two support teams. Their leads, Raj and Mei, dislike the idea.
>
> **Version A**, sent only to Raj and Mei: "I'm considering merging the two teams. Thoughts by Friday?"
>
> **Version B**, sent to all 60 staff: "From 1 March, Day and Night Support will be one team. I have promised this to our largest client. New schedules are already posted. No roles will be cut."
>
> Name **two things** that are harder for someone to do after B than after A.

> [!check]- Answer & Why  
> Possible answers:
>
> - **Dana** will find it harder to drop the merger, because staff and a client have heard her promise it.
> - **Raj and Mei** will find it harder to rally staff around job fears, because B answered that worry first.
> - **Everyone** must now argue to *undo* posted schedules, not just to *stop* an idea.
>
> If you answered "nothing, B just gives more information", keep that answer in mind. The rest of the unit tests it.

### Intuition to Formalism

#### Step 1: Concrete, one sentence at a time

| Sentence in Version B | What becomes harder afterward | For whom |
| --- | --- | --- |
| "I have promised this to our largest client." | Reversing without looking unreliable | Dana |
| "No roles will be cut." | Gathering opposition around job fears | Raj and Mei |
| "New schedules are already posted." | Stopping the change before it starts | Anyone opposed |

Each row has a name.

- **Public commitment:** stating a plan or position where people who matter to you can see it, so that stepping back costs you face or trust.
- **Preemption:** moving first so that another person's likely move becomes harder or less useful before they make it. Here Dana answers the job-cut objection before anyone raises it.
- **Fait accompli** (French for "accomplished fact"): a change already carried out, fully or partly, before others can respond. Opposing it now means undoing it.

"From 1 March" alone is **not** a fait accompli, because nothing has been done yet. Posting the schedules is a *partial* one.

> [!question] Checkpoint  
> In one sentence each: which of the three acts mainly on the sender, which on the critics' next move, and which on what has already been done?

> [!check]- Answer & Why  
> Public commitment mainly binds the **sender**. Preemption gets ahead of the **critics' next move**. A fait accompli changes **what has already been done**. Keeping these targets separate lets you spot each one, even when a single memo uses all three.

#### Step 2: Representational, a worked example with points

Treat these as invented money-equivalent scores for Dana.

- $G = 30$: what the merger is worth to her, compared with keeping two teams.
- $O = 40$: what it costs her to push ahead against opposition.
- $R$: what it costs her in face and trust to reverse.
- $U$: what it costs to undo work already done.

She compares **push ahead** ($G - O$) with **drop it** ($-(R+U)$).

| Situation | $R$ | $U$ | Push ahead | Drop it | She chooses |
| --- | --- | --- | --- | --- | --- |
| Private question (A) | 0 | 0 | −10 | 0 | Drop |
| Public promise | 25 | 0 | −10 | −25 | Push |
| Promise + schedules posted | 25 | 15 | −10 | −40 | Push |

**Why the choice flips:** the merger did not become any better, and the opposition did not shrink. Dropping it simply became more expensive than pushing ahead.

**Where preemption fits:** suppose "No roles will be cut" lowers $O$ from 40 to 20. Then pushing ahead scores $+10$, and she would proceed even without the other two moves. That sentence is also a new public commitment, so cutting roles later would now cost her.

> [!question] Faded example  
> Now $G = 50$ and $O = 60$.
>
> 1. Only three people have heard the plan: $R = 5$, $U = 0$. What does Dana do?
> 2. She announces it widely: $R = 20$. What now?
> 3. She also moves desks: $U = 10$. How large must $O$ be before she reverses?

> [!check]- Answer & Why
>
> 1. Push ahead scores $50-60=-10$ and dropping scores $-5$, so she **drops** it.
> 2. Dropping now scores $-20$, which is worse than $-10$, so she **pushes ahead**.
> 3. Dropping costs $20+10=30$. She reverses only if $50-O < -30$, so $O$ must be **more than 80**.
>
> The opposition in step 1 was enough. The very same opposition is no longer enough after step 2.

#### Step 3: The structure

```mermaid
flowchart LR
    M["Memo and the acts around it"] --> PC["Public commitment"]
    M --> PE["Preemption"]
    M --> FA["Fait accompli"]
    PC --> R["R rises: reversing costs face"]
    PE --> O["O falls: opposing gets harder"]
    FA --> U["U rises: must undo, not stop"]
    R --> T{"Is O greater than G + R + U?"}
    O --> T
    U --> T
    T -->|Yes| V["Sender reverses"]
    T -->|No| K["Sender pushes ahead"]
```

#### Step 4: The rule

In this simplified model, the sender reverses only when:

$$
O > G + R + U
$$

In words: **to read an announcement, ask what it does to the cost of opposing, the cost of stepping back, and the cost of undoing.** Real people rarely calculate this precisely. The model shows the direction of each push.

### First-Principles Mechanism & Misconceptions

#### Why it works

An announcement changes **what others know and expect**. Staff start planning around it, and a client may rely on it. Reversing then disappoints people who had no reason to care before.

Timing matters too. Before an announcement, objectors need only persuade Dana to leave things alone. After a fait accompli, "no agreement" may mean the new schedules simply continue. That can weaken Raj and Mei's fallback.

#### When the effect is weak

- **Small audience or hedged wording:** "we may" commits to very little.
- **Very strong opposition:** $O$ can still exceed $G+R+U$.
- **A face-saving exit exists:** "after hearing from you, we are adjusting" can lower $R$.
- **Rules require a process first:** a contract or law may require consultation. I cannot verify what applies in any particular case.
- **Clumsy preemption:** [Speculation] "This is not about layoffs" might put layoffs in the minds of people who had not thought of them.

#### Misconception 1

> [!question] Predict  
> "A memo just reports a decision. The deciding is over, so the memo itself changes nothing." True or false? Give a reason.

> [!check]- Answer & Why  
> **Refute:** in the worked example, Dana would drop the plan after a private question but keep it after a public promise. The message itself changed which choice was better for her.
>
> **Repair:** a memo can report a decision *and* make it harder to reopen. Ask who now pays more to change course.

#### Misconception 2

> [!question] Predict  
> Dana has sign-off authority and has announced the merger. Is it now certain to happen?

> [!check]- Answer & Why  
> **Refute:** no. Sign-off allows her to decide and announce. The work of merging still has to be done, and opposition can grow past $G+R+U$. With $G=30$, $R=25$ and $U=15$, an opposition cost of 75 beats the total of 70, so she reverses.
>
> **Repair:** announcing **raises the cost of stopping** a change. It does not carry the change out.

#### Three nearby traps

- **"A sound argument will overcome it."** A logical memo may not move staff who see the merger as a threat to who they are or to their pay or hours.
- **"A win-win announcement ends the fight."** Even when a deal creates surplus, a public statement can claim the larger share of it first.
- **"The chart settles it."** A reporting line shows who reports to whom. It does not show that an announced change will be carried through.

### Contrasting Cases

#### Case 1: A public reversal (real)

On 18 September 2011, Netflix announced it would split off its DVD business under the name Qwikster. On 10 October, it backtracked, keeping one website, one account and one password. The same statement kept an earlier move: the July price change, which it called necessary. [thenextweb](https://thenextweb.com/news/netflix-isnt-spinning-its-dvd-business-off-as-qwikster-after-all)

The CEO, Reed Hastings, said, "There is a difference between moving quickly and moving too fast". [NPR](https://www.npr.org/2011/10/10/141211639/netflix-backpedals-on-qwikster-service)

- **Observation:** a public announcement was reversed within weeks.
- [Inference] His wording may have served as a face-saving exit, admitting a fault of speed.
- [Inference] The price change may have stayed because it was already in effect (a fait accompli), or because it was worth much more to Netflix (a rival explanation). These sources do not settle which.

#### Case 2: A stuck supplier deal (invented)

Talks over price are deadlocked. The supplier then emails **all its customers**: "From June, prices rise 8%. This is below our own cost increase."

The first sentence is a public commitment, because giving one buyer 3% would now be awkward. The second is preemption, because it answers "you are overcharging" before the buyer says it. It is **not** yet a fait accompli, since no June invoice has gone out.

#### Non-example: Sounds firm, closes little

"We are deeply committed to exploring how our teams work together."

"Deeply committed" is attached to *exploring*, not to any outcome. Dana could merge, split or do nothing without contradicting it.

| Case | What is fixed in public? | Already carried out? | Room to move |
| --- | --- | --- | --- |
| Netflix split | A specific plan | Users not yet split | Reversed, at a visible cost |
| Supplier price | A number and date | Not yet | Narrower |
| "Exploring" | No outcome | No | Wide |

### Exit Check

Answer without looking back.

> [!question] 1. Mechanism recall  
> For each of public commitment, preemption and fait accompli, say what it makes harder and why.

> [!check]- Answer & Why
>
> - **Public commitment:** makes reversing harder, because others saw the promise and backing down costs face.
> - **Preemption:** makes another's likely move harder or less useful, because you got there first.
> - **Fait accompli:** makes opposition harder, because people must undo something instead of preventing it.

> [!question] 2. Discrimination  
> Label each sentence.  
> a. "I told the board this will be finished by June."  
> b. "The old system was switched off this morning."  
> c. "Some of you may worry about pay. Nobody's pay will change."  
> d. "We are reviewing team structures."

> [!check]- Answer & Why  
> a. **Public commitment**, assuming staff now know the board was told. The sender would have to go back to the board.  
> b. **Fait accompli.** The act is done.  
> c. **Preemption**, which also creates a commitment about pay.  
> d. **None clearly.** No outcome is fixed and nothing is done. It may still be a signal worth watching.

> [!question] 3. Novel transfer  
> Northwind and Bayside are negotiating a joint product. Nothing is signed, and both want to lead design. Northwind posts publicly: "Thrilled to announce our partnership with Bayside, with Northwind leading design. Our engineers started Monday."
>
> What has become harder, for whom, and what could Bayside still do?

> [!check]- Answer & Why
>
> - **Public commitment:** Northwind will find it harder to give up the design lead.
> - **Preemption:** Northwind has described the leadership split first, so Bayside now has to *dispute* it instead of simply proposing its own.
> - **Pressure on Bayside:** refusing may now look like breaking a partnership. That makes walking away cost more, which worsens Bayside's fallback.
> - **Partial fait accompli:** Northwind's own engineers have started. That does not by itself bind Bayside.
>
> **Bayside's options:** raise it privately and early, or say publicly, "We look forward to agreeing roles." That keeps the lead open and gives Northwind a face-saving exit. Waiting lets others grow used to Northwind's version. A shared gain from the product does not remove the contest over who leads it.

> [!question] 4. Spiral link  
> How is "This is our final offer" across a private table like a company-wide announcement, and how can they differ?

> [!check]- Answer & Why  
> Both are attempts to make stepping back costly. A wider audience can raise that cost, which may make the statement more believable. It also makes retreat harder if the speaker turns out to be wrong. An announcement can also preempt others or report a fait accompli, which the words "final offer" alone do not necessarily do.

### Retention Anchors

**Primitives**

- **Public commitment:** "I can't easily step back."
- **Preemption:** "I moved before you could."
- **Fait accompli:** "It's done; now you must undo it."

**Causal links**

- Wider, clearer promise → higher reversal cost
- Objection answered first → it may be harder to rally around
- Work already done → opposition must aim at undoing
- Opposition greater than $G+R+U$ → reversal, in the simple model

**Refuted**

- "Memos merely report decisions." They can change the cost of later choices.
- "Announcing makes it happen." Announcing and carrying out are separate steps.

**Question to take into the cold read:** *After this message, what is harder to do, and for whom?*
