## How Organizations Steer People

### Advance Organizer

In **Mapping a Case** you learned to ask who decides, what the options are (including doing nothing), and who is affected (including people who are absent or voiceless).

This unit adds the next question: **which option is the decision-maker being pushed toward?**

| You can already ask | This unit adds |
| --- | --- |
| Who decides? | What position are they deciding from? |
| What are the options? | Which options does that position make easy or costly? |
| Who is affected? | Which of them can make the decision-maker explain? |

This matters because an organization can be full of decent people and still hurt someone. To see how, you have to look at the positions they occupy as well as their characters.

> [!question] Entry Prediction  
> A hospital's emergency department announces a target: **95 of every 100 patients must be seen within 30 minutes.** A patient counts as "seen" when a nurse records a first contact. Managers review any month that misses the target. The nurses care deeply about patients.
>
> After a few months, what is the most likely change?
>
> - **A.** Seriously ill patients get treatment much sooner.
> - **B.** Staff make sure a quick first contact is recorded, whether or not treatment starts sooner.
> - **C.** Nothing changes, because caring nurses already do their best.
>
> Commit to one and give a reason.

> [!check]- Answer & Why  
> **B is the safest prediction.** [Inference: it describes a tendency, not a certainty.]
>
> The target checks the *recorded first contact*. A brief hello satisfies it. Faster treatment may need more staff or beds, which a nurse cannot create. So the recorded number can improve while the patient's wait for treatment stays the same.
>
> A could happen if the hospital also added staff. C ignores that the announcement changed what nurses must answer for.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete scene

Nurse Dana works at the front desk of that department. She is halfway through helping a confused elderly man when a new patient's 30-minute clock reaches minute 28.

Dana could stay with the man, or step away to record a first contact with the newcomer. If she stays, the miss appears in the monthly report and her manager asks about it. If she leaves, the man's extra confusion appears in no report.

Dana cares about both people. But only one of her two choices produces a question from someone above her.

#### Step 2: Name the four parts

| Term | Plain meaning | In Dana's case |
| --- | --- | --- |
| **Role** | A position someone fills, with duties that belong to the position whoever holds it | Front-desk nurse: assess arrivals and keep them safe |
| **Rule** | A stated instruction about what must, may, or must not be done | Record first contact within 30 minutes |
| **Incentive** | Anything that makes an option more or less attractive to the chooser | Avoiding a review, keeping colleagues' respect, finishing the shift on time |
| **Accountability** | Someone can require you to explain what you did, and can respond with consequences | The manager questions missed times |

An incentive can pull you toward an option (a reward) or push you away from it (a punishment).

#### Step 3: See the structure

```mermaid
flowchart LR
    R["Role and rules: what is required"] --> P["Person in the position, with their own intentions"]
    I["Incentives: what is rewarded or punished"] --> P
    A["Accountability: who can ask, and what they can see"] --> P
    P --> O["Likely choice"]
    O --> S1["Effects someone checks"]
    O --> S2["Effects nobody checks"]
    S1 -->|"report comes back"| A
    S2 -.->|"often no report"| A
```

Follow the two arrows at the bottom. Checked effects come back to someone who can act on them. Unchecked effects often do not, so the harm can continue for a long time.

#### Step 4: The general rule

To predict what someone in a position is likely to do, ask four questions:

1. **Require:** What do the role and rules demand?
2. **Reward:** What does each option earn them?
3. **Punish:** What does each option cost them?
4. **Answer:** Who can make them explain, and what can that person actually see?

> **Working rule:** People in a position tend to drift toward the choice that is rewarded, safe from punishment, and easy to explain to whoever can question them. Effects that touch none of these are easy to neglect, even by people who care.

Then add one check: **who is affected but appears in none of the four answers?** That is where to look for harm.

### Worked Example: Loyalty or Speaking Up

Mara is a junior engineer. She discovers that a safety test on a children's car seat was skipped. Her manager wants to ship on Friday.

**Map the case first.** Mara decides what to do about what she knows. Her options are to stay silent, tell her manager, tell a senior safety officer, or tell a regulator (a government office that checks businesses). The affected people include Mara, her team, the company, and the children who will use the seat.

**1. Require.** Her role is to check quality. One company rule says to report defects to your manager. Another says not to share company information outside the company. *Why it matters:* the rules give her a clear first step, but not a clear second step if the manager ignores her.

**2. Reward.** Silence keeps the team's goodwill and helps her chance of promotion. *Why it matters:* loyalty is a real incentive, though no money changes hands.

**3. Punish.** Going outside risks her job, her reputation, and her friendships. These costs would arrive soon and fall on her. *Why it matters:* the possible harm to a child is uncertain and happens to a stranger.

**4. Answer.** Her manager can question her. The regulator can question the company, but only if it learns of the problem. The children cannot question anyone.

**Prediction.** Most people in Mara's position would probably raise it with the manager, and many would stop there if told "it's fine." [Inference]

**Change one thing.** Suppose a safety office exists that the manager does not control, and it has a real record of protecting people who report to it. Speaking up now costs less, so you should expect more people to do it.

**What this does not settle.** "Mara will probably stop at her manager" is a factual claim about likely behavior. "Mara should go further" is a value claim. Predicting what she will do does not tell you what she ought to do.

### Faded Example: Scoring Software

A call center uses AI software that times every customer call. A supervisor's yearly rating depends on her team's **average call length**: shorter is better. The stated company rule is "solve the customer's problem."

- **Require:** Solve problems; keep the team working.
- **Reward:** Short averages earn a better rating.
- **Punish:** *your turn*
- **Answer:** *your turn*

> [!question] Complete the last two steps, then predict  
> What is punished? Who can make the supervisor explain, and what do they see? What will she probably encourage her team to do with a customer whose problem takes 40 minutes?

> [!check]- Answer & Why  
> **Punish:** Long calls lower her rating and may bring criticism, even when the long call fixed the problem.
>
> **Answer:** Her manager can question her and mainly sees the software's numbers. A customer can complain, but may simply hang up or call again.
>
> **Prediction:** She will probably encourage quick endings or transfers. [Inference]
>
> **Why:** The rule says "solve," but the score measures "finish fast." When a stated rule and a checked number point different ways, expect the checked number to have strong pull. The AI timer does not need to decide anything about customers to change how they are treated. It changes what the supervisor must answer for.

### First-Principles Mechanism and Misconceptions

#### Why positions steer people

A person has limited time and attention. Their position keeps sending them signals: this was noticed, that was praised, this got you questioned. Over time, the noticed things get done first.

The pattern also survives staff changes. If Dana leaves, her replacement meets the same clock and the same manager.

**Where the model stops.** It predicts tendencies. Some people refuse the easy path at great cost to themselves. Habit, fear, friendship, and conscience also matter, and some of these are incentives too. Treat your prediction as "more of the people in this position will do X," never as "this person must."

#### Misconception 1: "Incentives mean money"

> [!question] Predict  
> A surgeon's pay is fixed. A public list now shows how many of each surgeon's patients die after surgery. Has any incentive changed?

> [!check]- Answer & Why  
> **Refute:** Yes, although pay is unchanged.
>
> **Repair:** Reputation is now at stake. A surgeon may become more careful, which helps patients. A surgeon may also avoid very sick patients, whose deaths would worsen the list. Praise, blame, status, time, comfort, belonging, and fear can all act as incentives.

#### Misconception 2: "Good people make a good organization"

> [!question] Predict  
> Every employee at a bank sincerely wants to treat customers honestly. Staff must also hit hard sales targets or risk their jobs. Will the bank treat customers honestly?

> [!check]- Answer & Why  
> **Refute:** Good intentions alone do not protect customers.
>
> **Repair:** At Wells Fargo, a large US bank, employees under sales pressure opened accounts that customers had not asked for. Regulators fined the bank $185 million in 2016. The lesson is to examine what staff were required to hit and what happened if they missed. It does not follow that everyone involved was innocent: people remain responsible for what they do.

#### Misconception 3: "A good enough rule settles it"

Give Dana two rules: "Record every arrival within 30 minutes" and "Never leave a patient who is unsafe alone." With one nurse, a confused man, and a clock at minute 28, she may be unable to satisfy both. Someone still has to judge which matters more here, and why.

A better rule can help. It cannot foresee every case, and two sensible rules can pull apart.

#### Misconception 4: "If we agreed on the facts, we would agree on what to do"

Two managers may both accept that the call timer shortens calls and leaves some problems unsolved. One says serving more callers matters more. The other says finishing each caller's problem matters more. Their factual claims match, while their value claims still differ.

### Contrasting Cases

#### Same job, different accountability

|  | **Inspector A** | **Inspector B** |
| --- | --- | --- |
| Role | Check a factory's safety | Check a factory's safety |
| Who can question them | A manager rewarded for output | An outside safety agency |
| Cost of stopping the line | High and immediate | Lower, if the agency backs the decision |
| Likely pull | Treat borderline faults as acceptable | Report borderline faults |

The written duty is identical. The difference lies in who can make the inspector answer. Inspector B's setup has its own risk: if the agency punishes only missed faults, B may stop the line over trivial ones.

#### Risk that arrives later

A mayor must choose between repairing a flood wall ($4 million a year) and building a popular new park with that money. These numbers are invented. Without repair, the chance of failure is 2 in 100 each year, and failure costs $500 million. Assume repair removes that risk.

The expected yearly loss from skipping repair is $2 \div 100 \times 500 = 10$ million dollars, more than the $4 million repair.

Yet during one three-year term, the chance of failure is only about 6 in 100. In about 94 of 100 such terms, the mayor who built the park sees no flood. Voters can see the park today. Children who will live behind the wall in 30 years cannot vote now.

So the pull is toward the park, although the expected total favors repair and the worst case is severe.

#### Non-example: the slogan

A company hangs posters reading **"Safety Is Our Heart."** Nothing else changes: no duty, reward, punishment, or person to answer to.

The poster states a value the company says it has. On these facts, it gives you little reason to predict different behavior. If reporting a hazard became part of each shift leader's duties, and someone checked that reports were acted on, you would have a reason.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> How can caring people in an organization produce a harm that none of them wants?

> [!check]- Answer & Why  
> Their positions require, reward, and punish particular things, and those who can question them see only some effects. Each person can respond sensibly to these pressures while an unchecked effect builds up. The harm does not require anyone to intend it.

> [!question] 2. Discrimination  
> Label each as mainly **role**, **rule**, **incentive**, or **accountability**.
>
> - (a) "No phones in the operating room."
> - (b) A school principal must explain exam results to a board that can remove her.
> - (c) Being the school librarian, who looks after the collection and helps readers.
> - (d) The fastest team gets first choice of holiday dates.

> [!check]- Answer & Why
>
> - **(a) Rule:** it states what must not be done.
> - **(b) Accountability:** someone can demand an explanation and impose a consequence.
> - **(c) Role:** the duties belong to the position.
> - **(d) Incentive:** it makes speed more attractive without money.
>
> These can overlap. The board's power in (b) also creates an incentive to raise results.

> [!question] 3. Novel transfer  
> A delivery app pays riders per delivery and lowers their rating for late arrivals. Low ratings mean fewer jobs. The app's rules say "Obey all traffic laws," but it never checks speed. Predict rider behavior, name who bears risk, and propose one change.

> [!check]- Answer & Why  
> **Prediction:** More riders will probably speed or take risky shortcuts, especially when running late. [Inference]
>
> **Why:** Pay and ratings reward speed immediately. The traffic rule exists, but the app holds no one to it. Police might, though only if they catch the rider.
>
> **Risk:** Riders and people on the road, including pedestrians who never used the app.
>
> **One change:** Do not lower ratings for delays caused by traffic or slow food preparation, and allow realistic delivery times. This weakens the reason to speed. A reminder to "drive safely" would leave that reason in place. Your change may differ, but it should alter a requirement, reward, punishment, or line of accountability.

> [!question] 4. Spiral link to Mapping a Case  
> Return to the flood wall. Give the decision-maker, the option set, and one stakeholder who is easy to miss. Then say why the four questions make that stakeholder easy to neglect.

> [!check]- Answer & Why  
> **Decision-maker:** the mayor, though in a real city a council might share the decision.
>
> **Option set:** repair the wall; build the park; do neither; or look for money to do both, fully or partly.
>
> **Easy to miss:** future residents.
>
> **Why:** They give no reward now, impose no punishment now, and cannot question the current mayor. An engineer's public yearly report could give present voters a way to raise the matter on their behalf.

### Retention Anchors

**Building blocks**

- **Role:** duties attached to a position.
- **Rule:** what must, may, or must not be done.
- **Incentive:** what makes a choice more or less attractive.
- **Accountability:** who can require an explanation and respond with consequences.

**Cause and effect**

- Rewarded and punished effects → more attention.
- Effects nobody sees → easier neglect.
- New lines of accountability → different likely behavior.

**Four questions:** Require? Reward? Punish? Answer to whom? Then ask who is missing.

**Drop these beliefs**

- Incentives are only money.
- Good intentions guarantee good organizational behavior.
- Rules remove the need for judgment.
- Agreement on facts guarantees agreement on action.
