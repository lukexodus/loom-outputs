## Cold Case: Governance

### Advance Organizer

**Where you are.** This is a cold case, meaning a dilemma you haven't seen before and must diagnose without hints. Here the decision-maker is a **public authority**, such as a mayor, agency director or health office, whose decisions bind people who never agreed to them.

**What you bring.** Your diagnostic routine from earlier in this chapter, used here in compact form:

1. Separate factual claims from value claims.
2. Name the decision-maker and the options, including doing nothing.
3. List stakeholders, including absent ones.
4. Find the competing reasons and the crux.
5. Check incentives.
6. Give a conditional verdict.

**The problem this unit solves.** Public arguments often run: "The measure works, so do it." That answers only one question. You will learn to ask two:

- **Does it work?**
- **May it be imposed, by whom, and within what limits?**

> [!question] Entry Prediction  
> A city is running short of water. An appointed city manager wants to fit heavy-using homes with remote **flow limiters** (devices that cap how much water a home can draw). A trial shows they save enough water to last until the rains. Does the trial settle whether she may order them?
>
> A. Yes. Preventing a dry city is what matters.  
> B. No. It leaves open who may order this, how, and with what limits.  
> C. No, but any majority vote would settle it.
>
> Commit to one and give your reason.

> [!check]- Answer & Why  
> **B.** The trial is evidence about what the devices *do*. It says nothing about whether this official is entitled to order them, what happens to a home where someone needs extra water for medical care, how a mistake gets corrected, or when the devices come out.
>
> **A** treats a good result as permission. **C** adds a decision-maker but forgets limits: a majority could vote to cut all water to an unpopular street.

---

### Concrete-to-Abstract Model

#### Concrete: the Port Alder drought

Port Alder's reservoir holds 840 million litres. The city uses 10 million a day, and rain is forecast in 105 days. A forecast is not a promise.

- At current use, water lasts $840 \div 10 = 84$ days, which is 21 days short.
- With limiters, use falls to 8 million a day, and water lasts $840 \div 8 = 105$ days.

So the measure works, if the forecast holds. The city manager now says, "This is an emergency. I will order it tonight without the elected council."

Notice what is at stake before naming any theory:

- Running dry would harm everyone, especially hospitals and frail residents.
- A home with a person on home dialysis may need more water than its neighbours.
- A large family can look "wasteful" simply because it is large. Total household use is a poor **proxy** for waste.
- The council can meet in 10 days.

#### First new idea: political legitimacy

**Political legitimacy** is a public authority's moral standing to make a particular decision and impose it, even on people who disagree.

It is not the same as effectiveness, popularity or legality. Ask:

| Part | Plain question | Port Alder |
| --- | --- | --- |
| **Who** | Is this body entitled to decide, and can it be held to account? | The manager runs the water system, but capping homes may belong to the council. |
| **How** | Are reasons public? Are affected people heard? Can they challenge errors? | An overnight order gives no hearing or appeal. |
| **Limits** | What may not be done, how far, how long, and for what purpose? | No medical exemption or end date yet. |

Philosophers disagree about what grounds legitimacy. Some stress consent, some fair democratic procedure, and some how well an authority serves people's needs. So results can *count toward* legitimacy. The mistake is to think they settle it alone.

#### Second new idea: emergency exception

An **emergency exception** is a temporary permission to depart from ordinary procedure because following it would let serious harm happen.

It needs all of these:

1. **Real threat:** serious harm, supported by evidence.
2. **No time:** the ordinary process cannot act soon enough to prevent it.
3. **Least needed:** no milder step would do, and the response is proportionate.
4. **Bounded:** narrow in purpose, with an automatic end date.
5. **Checked:** someone other than the person gaining the power can review and stop it.

Now test "no time." Suppose Port Alder waits 10 days, still using 10 million litres a day. That leaves $840 - 100 = 740$ million litres for 95 days, or $740 \div 95 \approx 7.8$ million a day.

If the limiters can be set that tight and people can safely live on that amount, the delay can be made up. The emergency is real, but it **does not justify skipping the council**.

Change one fact. If the council could not meet for 60 days, only 240 million litres would remain for 45 days, about 5.3 million a day. Now waiting does serious damage, and a temporary, reviewable order has a much stronger case.

#### Representational: the structure

```mermaid
flowchart TD
    A["Public authority proposes a measure"] --> B{"Good evidence it works?"}
    B -->|No| X["Do not impose as designed"]
    B -->|Yes| C{"Right body, fair process?"}
    C -->|Yes| F{"Within limits on rights, scope, time and purpose?"}
    C -->|No| D{"Would waiting for that cause serious harm?"}
    D -->|No| E["Use the ordinary process"]
    D -->|Yes| G["Only a temporary, narrow, reviewable step"]
    G --> F
    F -->|No| H["Redesign or refuse"]
    F -->|Yes| I["May impose, for this scope and period"]
```

#### Abstract: the invariant

> **Evidence that a measure works is one test of whether it may be imposed, never the whole test. An emergency may shorten a procedure only as far as the clock requires.**

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: cameras on night buses

**The case.** There were 30 assaults on night buses in six months. The appointed transit director wants face-matching cameras on every bus, comparing riders with a list of people wanted for violent offences. She plans to use emergency powers, with no end date.

**Step 1. Test whether it works.** *Why first: a measure that fails here needs no further defence.*

Suppose 20,000 people ride each night and 2 of them are on the list. The system catches 90 in 100 listed people and wrongly flags 1 in 1,000 others.

- Correct flags: about $2 \times 0.9 = 1.8$ a night.
- False alarms: about $20{,}000 \times 0.001 = 20$ a night.
- Only about 8 in 100 flags are correct.

**Step 2. Stipulate success.** *Why: this separates the factual dispute from the value dispute.* Assume for argument that assaults would fall from 30 to 18 per six months. Would disagreement remain? Yes. People can accept that number and still dispute whether every rider may be scanned.

**Step 3. Test legitimacy.** *Why: benefits don't show that this person may create this power.*

- **Who:** Running buses does not clearly include identifying every passenger. This is a **rule gap**.
- **How:** Riders had no hearing. Night workers who depend on the bus cannot meaningfully consent by boarding.
- **Limits:** With no end date or purpose limit, the system could later track protesters or debtors. This is the "today's safeguard, tomorrow's tool" problem, **function creep**.

**Step 4. Test the emergency exception.** *Why: "urgent" and "no time to ask" are different claims.*

The harm is serious. But it has been building for six months, and the council can hear the proposal in six weeks. Guards on the worst routes are a milder step available meanwhile. The exception fails for this system.

**Step 5. Name the reasons and the crux.** *Why: this shows what each side protects.*

| Family of reasons | What it sees | What it may miss alone |
| --- | --- | --- |
| Consequentialism: judge by results | Fewer assaults | Whether some treatment is off limits |
| Deontology: rights and duties constrain | Claims against being tracked | The cost of inaction to victims |
| Care ethics: dependency and relationships | Night riders who have no other way home | Rules for strangers at large scale |
| Contractualism: rules no one could reasonably reject | Both assault victims' and falsely flagged riders' objections | It may not say which objection is stronger |

The **crux** is whether a reduction in assaults can justify scanning everyone under a power that one official controls.

**Step 6. Check incentives.** The director is judged on assault figures, gains the new power, and decides when the emergency ends. Good intentions don't remove this conflict. A safeguard needs an **independent check**, a way to contest flags and an end that happens automatically.

**Step 7. Give a conditional verdict.** Do not impose the system by emergency order. Add guards now and take the proposal to the council.

*What would change my mind:* evidence of a specific attack expected before the council could act could justify a narrow, short, independently reviewed use against that threat.

**Moral remainder:** during the six weeks, someone may be harmed whom the cameras might have protected. The verdict does not erase that.

#### Faded practice: the outbreak app

**The case.** An elected governor, acting under an emergency law, required a contact-tracing app. The order limits data to health use, deletes it after 21 days and ends on day 60 unless the elected lawmakers renew it.

On day 55, daily cases have fallen from 400 to 20. The lawmakers can meet tomorrow. The governor plans to extend the order herself, and police want app data to solve thefts. A data officer objects. Her colleagues say, "Loyal team members don't make trouble."

**Done for you:**

- **Works:** assume the app helped reduce spread. Falling cases alone don't prove that.
- **Original order:** it had a named authority, a purpose, an end date and a route to renewal.
- **Change:** the proposal alters both who extends the power and what the data is for.

> [!question] Your Turn
>
> 1. Does the emergency exception support the governor's extension?
> 2. May police use the data for thefts?
> 3. What should the officer do first, and next if that fails?

> [!check]- Answer & Why
>
> 1. **No.** Some risk may remain, but the lawmakers can meet before day 60. There is time for the required process, so the governor has no ground to replace it. They may renew if the evidence supports it.
> 2. **No, not under this order.** It limits data to health use. People accepted or obeyed the rule under that limit, and a theft inquiry is function creep. A proposed change would need its own public justification and lawful approval.
> 3. **Climb an escalation ladder** (start with the narrowest effective channel). Record the facts and raise the concern in writing with her manager or the privacy lead. If that fails, go to an authorized outside reviewer, such as a privacy regulator or lawmakers' oversight committee. Disclose no more personal data than necessary. Public disclosure needs strong evidence, serious harm and failed or unsafe channels, and it must still weigh legal duties and retaliation risk.
>
> Loyalty to colleagues has weight, but it does not require helping them defeat the purpose of their work. A **moral remainder** may be strained trust or a theft that stays unsolved.

#### Misconception repair: "It works, so we may impose it"

Searching every home at random might recover stolen goods. That effectiveness would not show that officials may do it.

The two questions can come apart in every direction:

|  | Proper authority, process and limits | One of these is missing |
| --- | --- | --- |
| **Works** | Strong case for imposing it | Effective, but not yet permitted |
| **Does not work** | Fair process for a poor measure | Fails on both counts |

Three related errors also lead diagnosis astray:

- **"They only disagree about facts."** Step 2 showed that agreement on results can leave a disagreement about rights and power.
- **"A rule settles it."** A rule allowing "necessary measures" still requires judgment about what is necessary and whom it may burden.
- **"They mean well, so it is safe."** A sincere official can renew a temporary power again and again until it feels normal.

One further check: imagine you don't know whether you will be the official, an assault victim, a night worker or a wrongly flagged rider. Which emergency rule could you accept? This **veil of ignorance** exposes burdens you might otherwise overlook, though it does not by itself decide every case.

---

### Exit Check (Production & Transfer)

> [!question] Explain the Causal Link  
> Why can an authority be right that a measure works and still be wrong to impose it? Use the words *evidence*, *authority* and *limits*.

> [!check]- Answer & Why  
> **Evidence** shows the likely effects of a measure. It does not give an official the **authority** to order it or remove the **limits** on what may be done to people. An effective order can therefore come from the wrong body, deny any challenge, override a protected claim or outlast its reason. Results matter, but they answer only part of the question.

> [!question] Cold Transfer: the winter power plan  
> After severe blackouts, an energy minister expects another shortage in 10 months. She wants emergency powers to approve a fuel-burning power plant without the usual public hearings. It takes 4 years to build and would run for 40 years. Temporary generators could cover the shortage and need 8 months to arrive. Assume both options would supply power once working.
>
> Diagnose the case. What may she do, through what process, and what would change your verdict?

> [!check]- Answer & Why  
> **Separate the questions.** The plant would work eventually, but 4 years is 48 months. It cannot address a shortage 10 months away.
>
> **Test the emergency.** The threat is serious. Generators allow $10 - 8 = 2$ months before they must be ordered. If the ordinary process can approve them in that time, use it. If it cannot, a temporary order for generators may be justified, with a narrow purpose, an end date and independent review. The permanent plant gets no emergency approval.
>
> **Name the trade-off.** Reliable power protects people now, including those who depend on powered medical equipment. A 40-year plant may lock pollution and costs onto residents and future people who had no say. A consequence-based view compares those harms and benefits. A rights or contractual view also asks what burdens may be imposed without a fair hearing.
>
> **Check incentives.** The minister may gain from visible action, while later costs fall after she leaves office.
>
> **Conditional verdict.** Act temporarily for this winter and put the plant through hearings. Your view of the generators should change if a milder option, such as planned reductions in demand, would protect people adequately. Your view of emergency action on the plant would change only with strong evidence that a specific step could not wait for hearings without causing serious harm. Even then, it would cover that step, not automatically the whole 40-year project.

---

### Retention Anchors

**Core primitives**

- **Political legitimacy:** the moral standing to decide and impose.
- **Emergency exception:** a bounded, temporary departure from ordinary procedure when waiting would allow serious harm.
- **Four checks:** works, who, how, limits.

**Causal edges**

- Urgency **can shorten** process when delay would cause serious harm.
- Control over when an emergency ends **creates a temptation** to extend it.
- Broad purpose and no end date **raise the risk** of function creep.
- Independent review and automatic expiry **make** misuse easier to stop, though they cannot guarantee it.

**Boundary conditions**

- A real emergency does not justify every response.
- A legal order is not automatically legitimate.
- A fair vote does not remove every moral limit.
- An ineffective measure does not become justified because the right body chose it.
- Doing nothing is also a choice and needs a reason.

**Carry this into any cold case:** *"Suppose it works. Who may impose it, how, on whom, and until when?"*
