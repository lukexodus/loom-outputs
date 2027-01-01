## Why Decent Colleagues Stay Quiet

### Advance Organizer

In *How Organizations Steer People*, you saw that roles, rules, incentives and accountability shape what people do. In *The Buried Test Result*, you weighed loyalty to people against loyalty to purpose, and asked when silence becomes complicity.

This unit asks a different question: **not "Should someone speak?" but "Will they?"** A reporting system built for fearless people with clear heads will fail the people who actually work in it. By the end, you should be able to look at a situation and predict where silence is likely, and why.

> [!question] Entry Prediction  
> On a hospital ward, two nurses must both check certain dangerous medicines before a patient gets them. Jon, a well-liked senior nurse, has been signing as second checker without actually looking. Mira, a newer nurse, has seen this. No harm is known so far.
>
> In which situation is it more likely that **someone** reports it?
>
> - (a) Only Mira has seen it.
> - (b) Six nurses, including Mira, have seen it.
>
> Commit to (a), (b) or "it depends," and write down your reason.

> [!check]- Answer & Why  
> **It depends.** Six witnesses give six chances for a report. But each nurse may also feel less need to act, because five others could. The group result turns on *how much* each person's willingness drops. It can drop so far that six witnesses are worse than one. You will calculate this below.

### Intuition to Formalism (Concreteness Fading)

#### The concrete scene

Here is more about Mira. She is on a trial contract. The charge nurse (the nurse running the ward's shifts) decides whether to renew it, and is Jon's close friend. Last spring, when Mira's father was ill, Jon covered three of her shifts.

At 3 a.m. she watches Jon sign without looking. Three thoughts arrive:

1. *"If I report him, I could lose this job."*
2. *"The others have seen it too. Someone more senior should raise it."*
3. *"He has done this for twenty years. It's basically checked."*

None of these is the thought of a person who does not care about patients. Each one points to a different force.

#### Naming the three forces

**Retaliation risk** is the chance, and the size, of being punished for speaking. Punishment can be formal, such as losing a job. It can also be informal, such as bad shifts, being left out, or being called disloyal. Laws and policies against retaliation may lower this risk, but informal punishment is often hard to prove.

**Diffusion of responsibility** means that when many people could act, each one feels the duty less as *their own*.

**Motivated reasoning** is thinking that leans toward the answer you want to be true. You demand little proof for the comfortable answer and a lot for the uncomfortable one. It usually feels like ordinary good sense from the inside.

| Force | Question to ask | In Mira's case | Warning sentence |
| --- | --- | --- | --- |
| Retaliation risk (**Cost**) | What could speaking cost this person? | Contract, friendships, reputation | "It's not worth it." |
| Diffusion of responsibility (**Crowd**) | Who else could speak? | Five other nurses | "Someone else will." |
| Motivated reasoning (**Comfort**) | What would this person prefer to believe? | Jon's experience makes the check unnecessary | "It's probably fine." |

#### How the forces feed each other

```mermaid
flowchart TD
    N["A person notices a problem"] --> C["Cost: speaking could bring punishment"]
    N --> W["Crowd: others could speak instead"]
    C --> P["Wish that it is not really a problem"]
    P --> M["Comfort: motivated reasoning finds it is probably fine"]
    C --> S["Person stays silent"]
    W --> S
    M --> S
    S --> O["Others see that nobody has objected"]
    O --> M
```

Notice the loop at the bottom. Mira's silence becomes Ana's evidence that nothing is wrong, and Ana's silence becomes Mira's.

#### The arithmetic of the crowd

These numbers are invented to show the logic. Assume each nurse decides separately, without knowing what the others will do.

**One witness:** suppose 60 out of 100 people in Mira's position would report when they alone have seen it. Then someone reports in **600 out of 1,000** such wards.

**Six witnesses:** suppose each one's willingness falls to 10 out of 100. So each stays silent with chance 0.9. For *nobody* to report, all six must stay silent:

$$
0.9 \times 0.9 \times 0.9 \times 0.9 \times 0.9 \times 0.9 \approx 0.53
$$

Nobody reports in about 531 wards out of 1,000, so someone reports in only **469**. Six witnesses did worse than one.

| Witnesses | Each person's chance of reporting | Wards out of 1,000 where someone reports |
| --- | --- | --- |
| 1 | 60 in 100 | 600 |
| 6 | 20 in 100 | about 738 |
| 6 | 10 in 100 | about 469 |

The honest conclusion is not "crowds always fail." It is that **a crowd guarantees nothing**. More witnesses add chances, while diffusion shrinks each chance. Either effect can win.

#### The abstract rule

> **Each person becomes less likely to speak as the cost to them rises, as more others could speak, and as they more strongly wish the problem were not real.** Whether *anyone* speaks also depends on how many people there are.

#### Worked example: diagnosing Mira

**Step 1: State the trade-off.** Loyalty to Jon, and keeping her own job, pull against loyalty to the ward's purpose, which is safe patients.  
*Why first:* without a real pull in both directions, you cannot explain why a caring person hesitates.

**Step 2: Price the cost.** She risks her contract, and the person who decides it is Jon's friend.  
*Why:* who controls the punishment matters as much as how large it is. This is power asymmetry.

**Step 3: Count the crowd.** Six nurses have seen it, and no one is named as responsible for raising it.  
*Why:* a duty that belongs to "the team" is easy for each member to hand to another.

**Step 4: Find the comfort, then test it.** "His experience makes the check safe." Now change one thing: would Mira accept this about a senior nurse she *disliked*? If not, liking Jon is doing the work that evidence should do.  
*Why:* this is controlled case variation turned on your own reasoning.

**Step 5: Predict.** Silence is likely, since all three forces push the same way.

**Step 6: Find a proportionate first move.** Mira could tell Jon at the next check, "Let's both read this one." If it continues, she could go to a patient safety officer, avoiding the conflicted charge nurse.  
*Why:* a low rung on the escalation ladder lowers the cost of starting. It does not remove her duty to climb if the danger remains.

### First-Principles Mechanism & Misconceptions

#### Why the forces work

**Cost and benefit land on different people.** The speaker carries the punishment personally. The benefit goes to patients who are absent from the decision and may never know they were protected. A harm that *might* happen to a stranger easily feels weaker than a cold reception at work tomorrow.

**Shared duty has no owner.** Each person can picture someone else who is better placed: more senior, more certain, less exposed. If everyone can picture that person, there may be no such person in fact.

**Belief can remove the problem.** Speaking is costly, and silence with a clear view of the danger is painful. Deciding "it's probably fine" escapes both. That is why the comfortable belief is so attractive exactly when the cost is high.

#### Misconception 1

> [!question] Predict  
> "People stay silent mainly because they are bad or indifferent." What would you expect a silent witness to *feel* if this were true?

> [!check]- Answer & Why  
> **Predicted by the claim:** calm and lack of concern.
>
> **Refute:** In a small 1968 laboratory study by John Darley and Bibb Latané, students heard what they believed was another student having a seizure. Many who did not go for help still appeared nervous and worried. They had not simply stopped caring. Mira is the same kind of case: she can care about patients and stay silent.
>
> **Repair:** Ask what the situation does to someone who *does* care: cost, crowd, comfort. Some people are indeed indifferent or self-serving, but you need evidence for that. Explaining silence also does not excuse it. Mira still has a role obligation, and continued silence can make her complicit.

#### Misconception 2

> [!question] Predict  
> "If many people know about a problem, someone is sure to report it." In the study above, would a student be more likely to seek help when believing they alone heard, or that four others heard too?

> [!check]- Answer & Why  
> **Refute:** About 85 in 100 went for help before the recording ended when they thought they alone heard. Only about 31 in 100 did when they thought four others heard.
>
> **Repair:** Knowing is not reporting. Count the witnesses, then ask who *owns* the duty.
>
> **Limits:** This was a sudden emergency in a lab, not misconduct at work, so applying it to workplaces is `[Inference]`. Later research also finds that the effect tends to be weaker when danger is clear. And a lower chance per person does not always mean a lower chance that *anyone* helps, as your table showed.

#### Three shortcuts that fail here

- **"They only disagree about facts."** Jon and Mira could agree on every fact and still disagree about how much loyalty to a colleague should count. That is a value disagreement.
- **"A rule will fix it."** "All concerns must be reported" does not remove retaliation risk. It also leaves room to decide that this is not really a "concern."
- **"Our people mean well, so we are safe."** Six well-meaning nurses can produce a ward where nobody speaks.

#### What an institution can change

| Target | Possible change | Trade-off to watch |
| --- | --- | --- |
| Cost | A reporting route outside the ward; reports without names | Nameless reports are harder to check and may raise false alarms |
| Crowd | Name one person per shift who must log skipped checks | Others may now feel it is *only* that person's job |
| Comfort | Agree in advance what counts as a skipped check | No list covers every case, so rule gaps remain |

### Contrasting Cases

| Case | Cost | Crowd | Comfort | Diagnosis |
| --- | --- | --- | --- | --- |
| **A.** One computer technician finds that her manager uses a security tool to read staff's private messages. | High: the manager controls her job | None: only she can see it | "Maybe it's allowed." | Cost leads. A protected outside route matters most. |
| **B.** 200 employees get a link to a customer list that anyone on the internet could open. | Low: a quick note to the help desk | Very large | "Surely it's already reported." | Crowd leads. A named owner and a visible "already reported" notice would help. |
| **Non-example.** A bookkeeper says nothing about false bills because he receives a share of the money. | Speaking would end his gain and expose him | Irrelevant to his motive | He knows what is happening | This is chosen participation, not a well-meaning person failing to report. |

A second boundary: **not every delay is a failure.** Someone who is still gathering evidence, has set a date to decide, and is protecting people meanwhile may be acting proportionately. "I need more proof" becomes suspect when no amount of proof is ever named.

#### Faded example: the queue

> [!question] Complete the diagnosis  
> An emergency department uses triage, which means sorting patients by who needs treatment first. A senior doctor moves a major donor's relative up the queue. Fifteen staff can see the queue screen. A junior nurse, whose training place the doctor will grade, notices.
>
> - **Step 1, trade-off (done):** Trust in the doctor and her own training place pull against fair treatment for patients still waiting.
> - **Step 2, cost (done):** A poor grade from the person she would be reporting.
> - **Step 3, crowd:** ______
> - **Step 4, comfort and test:** ______
> - **Step 5, prediction and first move:** ______

> [!check]- Answer & Why  
> **Crowd:** Fifteen people can see the screen, and none may feel it is theirs to question. Each may assume a senior colleague already has.
>
> **Comfort:** "The doctor must know something medical that I don't." This could be true, so test it rather than dismiss it. Would she assume a hidden medical reason if the patient were *not* linked to a donor?
>
> **Prediction and move:** Silence is likely. A proportionate first move is to ask, "What changed this patient's priority? I want to record it." This seeks the missing fact at lower cost than an accusation. If there is no medical reason, she has grounds to escalate to someone who does not grade her.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> A lone witness reports with chance 50 in 100. With four witnesses, each reports with chance 10 in 100, deciding separately. Is a report more or less likely with four? Explain the two opposing effects.

> [!check]- Answer & Why  
> **Less likely.** Nobody reports with chance $0.9 \times 0.9 \times 0.9 \times 0.9 \approx 0.656$. Someone reports in about 344 cases out of 1,000, compared with 500 for the lone witness. Extra witnesses add chances, but diffusion shrinks each one. Here the shrinking wins.

> [!question] 2. Discrimination  
> Which force leads in each?
>
> - (i) "My best friend couldn't have meant it. It must be a typing error," said without checking.
> - (ii) "I know it's wrong, but they cut the hours of the last person who complained."
> - (iii) "There were thirty of us in that meeting. It isn't really on me."

> [!check]- Answer & Why
>
> - (i) **Motivated reasoning:** a welcome explanation is accepted without a test.
> - (ii) **Retaliation risk:** she believes there is a problem, but speaking looks costly.
> - (iii) **Diffusion of responsibility:** the number of others is being used to shrink a personal duty.
>
> The useful clue is *what the sentence gives up*: the problem itself (i), the willingness to pay (ii), or ownership of the duty (iii).

> [!question] 3. Novel transfer  
> A school uses software that flags essays as written by AI. Twelve teachers have noticed it seems to flag students still learning English more often. The principal championed the purchase. Teachers on yearly contracts say nothing. Predict why, propose one change for each force, and name one value trade-off.

> [!check]- Answer & Why  
> **Cost:** questioning the principal's purchase may endanger a contract. **Crowd:** twelve teachers can each expect another to raise it. **Comfort:** "I check the flags myself, so no student is really hurt."
>
> **Possible changes:** a review route the principal does not control; a named person who collects disputed flags each month; a comparison of false alarm rates between student groups, with the worrying level agreed beforehand.
>
> **Trade-off:** catching cheating against the burden of false accusations on particular students. Collecting language background to check this also raises a privacy question about appropriate information flow.
>
> The pattern teachers noticed is a reason to investigate, not yet proof of unequal error rates.

> [!question] 4. Spiral link: *Today's Safeguard, Tomorrow's Tool*  
> To stop fake reports, a firm's "anonymous" reporting app begins recording which phone sent each one. How could this safeguard be turned to another use, and what happens to each person's willingness to speak?

> [!check]- Answer & Why  
> Records kept to filter fake reports could later be used to find out who complained. That is **function creep**. Because managers control the records and staff cannot check their use, there is a **power asymmetry**. Once a reporter is identified, the exposure may be impossible to reverse.
>
> Perceived retaliation risk rises, even if no one has misused the data yet, which can produce a **chilling effect**. Possible limits include not collecting phone identity at all, or separating control of records from managers. Either may make abuse of the app harder to trace or add cost, so the trade-off does not vanish.

### Retention Anchors

**Primitives**

- **Retaliation risk:** what speaking could bring back on the speaker.
- **Diffusion of responsibility:** many possible speakers, weaker sense of personal duty.
- **Motivated reasoning:** the wished-for answer gets an easier test.

**Causal edges**

- Higher cost → more silence, and a stronger wish that nothing is wrong.
- More witnesses → more chances, but often a smaller chance per person.
- Others' silence → "it must be fine" → more silence.

**Refuted**

- "Silent people don't care." Caring people can be held back by cost, crowd and comfort.
- "Many know, so someone will tell." A crowd guarantees nothing.

**Carry this with you:** *Cost, Crowd, Comfort.* What would speaking cost? Who else could speak? What would this person rather believe?
