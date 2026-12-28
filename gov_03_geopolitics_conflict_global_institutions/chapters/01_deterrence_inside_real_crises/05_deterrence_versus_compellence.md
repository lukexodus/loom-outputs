## Deterrence versus Compellence

### Advance Organizer

**Where this fits.** In *Cuba 1962: Reconstructing the Choices* you rebuilt what each leader could do at each moment. In *Deterrence as Changing the Calculation* you saw a threat work by changing which option looks best to the other side.

**The problem this unit solves.** "Do it and we will hurt you" and "Undo it or we will hurt you" sound alike, but they ask the target for very different things. When you meet a new crisis, your first job is to tell which one you are looking at.

**Coming next.** Korea in 1950 and the Falklands in 1982, two cases where deterrence failed.

---

> [!question] Entry Prediction  
> In August 1990 Iraq invaded and occupied its small neighbor Kuwait. A group of states led by the United States then made two demands, backed by largely the same military:
>
> - **Demand A:** Do not attack Saudi Arabia, Kuwait's neighbor.
> - **Demand B:** Leave Kuwait by 15 January 1991.
>
> Which demand is Iraq more likely to obey? Write one sentence on what Iraq must physically *do* to obey each one.

> [!check]- Answer & Why  
> **A is the easier one to obey.** Iraq obeys it by not moving. It can stay where it is and never admit that the threat changed anything.
>
> Obeying B means pulling an army out, in public, under a threat, and giving up something Iraq already holds. The army behind the two demands is similar. What differs is what compliance costs the target.

---

### Intuition to Formalism

#### Step 1: One crisis, two demands (concrete)

On 2 August 1990 Iraq invaded Kuwait, and soon declared it **annexed** (claimed as part of Iraq). The same day, the **UN Security Council** (the United Nations body that can make formal decisions about war and peace) demanded that Iraq withdraw.

The United States and others quickly sent forces to Saudi Arabia. This was called Operation Desert Shield. Its first message was preventive: *come no further*.

The harder message concerned Kuwait. Sanctions cut off much of Iraq's trade, but Iraq stayed. On 29 November the Council passed **Resolution 678** (a resolution is a formal Council decision). The vote was 12 in favor, 2 against (Cuba and Yemen), with China abstaining. It allowed states working with Kuwait to use "all necessary means", which includes force, unless Iraq fully complied by 15 January 1991. [en.wikisource.org](https://en.wikisource.org/wiki/United_Nations_Security_Council_Resolution_678)[digitallibrary.un.org](https://digitallibrary.un.org/record/102245)

That is an **ultimatum**: a demand, a time limit, and a consequence.

A last meeting between the US and Iraqi foreign ministers, in Geneva on 9 January, produced no significant progress. Iraq did not leave. The **coalition** (the states acting together) began bombing on the night of 16–17 January. [en.wikipedia.com](https://en.wikipedia.com/wiki/Geneva_Peace_Conference)

#### Step 2: See the difference (representational)

```mermaid
flowchart TD
    I["2 Aug 1990: Iraq takes Kuwait"]
    I --> A["Demand A: do not enter Saudi Arabia"]
    I --> B["Demand B: leave Kuwait by 15 Jan"]
    A --> A1{"Iraq stays put"}
    B --> B1{"Iraq stays put"}
    A1 --> A2["Demand is MET"]
    A2 --> A3["Coalition can simply keep waiting"]
    B1 --> B2["Demand is REFUSED"]
    B2 --> B3["Coalition must act or visibly back down"]
```

| Question | Demand A: hold still | Demand B: reverse |
| --- | --- | --- |
| Has the target made the move yet? | No | Yes |
| What does obeying look like? | Nothing visible | A visible withdrawal |
| If the target does nothing | Demand is met | Demand is refused |
| Who must act next? | The target, if it wants change | The side making the threat |
| Is a time limit needed? | Usually not | Usually yes |

#### Step 3: The rule (abstract)

You already know **deterrence**: a threat meant to stop a move that has not happened.

**Compellence** is a threat (or limited use of force) meant to make the target *change what it is doing or give up what it has taken*. The economist Thomas Schelling is known for drawing this distinction between compellence and deterrence. [carnegieendowment](https://carnegieendowment.org/middle-east/posts/2017/05/book-review-the-limited-power-of-nuclear-threats)

A **deadline** is the stated time by which the target must comply, after which the threatened action may follow.

The **cost of visible reversal** is what the target loses *by being seen to back down*, over and above losing the object itself. It can include reputation, support at home, or even a government's hold on power.

> **The sit-still test.** If the target carries on exactly as it is doing now, has it obeyed?
>
> - **Yes:** the demand is **deterrent**.
> - **No:** the demand is **compellent**.

Apply the test to behavior **at the moment of the demand**. The coalition saw itself as protecting the old status quo, a free Kuwait. On the ground, though, Iraq already held Kuwait, so the demand to leave was compellent.

---

### First-Principles Mechanism & Misconceptions

#### Why reversal is usually harder than prevention

1. **Obeying is visible.** A state that never attacks can say it never meant to. A state that withdraws after a threat has a much harder time saying the threat made no difference.
2. **Giving up hurts more than not getting.** One argument scholars make is that states are more motivated to avoid losing what they have than to gain something new. [armscontrol](https://www.armscontrol.org/act/2017-05/book-reviews/book-review-limited-power-nuclear-threats)
3. **Time favors sitting still.** Without a deadline, the target can wait. With one, it can still stall, bargain, or try to split the other side.
4. **The threatener carries the next move.** When the deadline passes, the side that issued it must fight or be seen to retreat.

A deadline is also hard to set. Too distant, and it invites delay. Too close, and the target may be physically unable to comply. In the Gulf case, Iraq pushed for the Geneva meeting to be held close to the 15 January limit. [en.wikipedia.com](https://en.wikipedia.com/wiki/Geneva_Peace_Conference)

#### Worked Example: the same threat, two results

The numbers below are **invented to show the logic**. They are not estimates of Iraq.

- $V = 40$: value to the target of holding the territory
- $D = 60$: extra damage it suffers if the threat is carried out
- $R = 30$: cost of visible reversal
- $p$: the target's estimate that the threat will be carried out

Assume that if the threat is carried out, the target loses the territory **and** suffers $D$. Score the world before any invasion as $0$.

**Step 1: Before the invasion (deterrence).** Staying home scores $0$. Invading scores $(1-p)V - pD$. *Why:* the target keeps the prize only if the threat is not carried out.

**Step 2: Find the credibility threshold.** The target stays home when invading scores below zero:

$$
(1-p)V - pD < 0 \quad\Rightarrow\quad p > \frac{V}{V+D} = \frac{40}{100} = 0.40
$$

**Step 3: After the invasion (compellence).** Holding on still scores $(1-p)V - pD$. Withdrawing no longer scores $0$. It scores $-R$. *Why:* the target returns to its old borders but has now backed down in public.

**Step 4: Find the new credibility threshold.** The target withdraws when:

$$
-R > (1-p)V - pD \quad\Rightarrow\quad p > \frac{V+R}{V+D} = \frac{70}{100} = 0.70
$$

**Step 5: Compare.** Suppose $p = 0.55$. That is enough to prevent the invasion ($0.55 > 0.40$) but not enough to reverse it ($0.55 < 0.70$). The threat and the damage are unchanged. Only the timing, and so $R$, differs.

Notice also that if $R$ is larger than $D$, the credibility threshold rises above 1. In this model, even a threat the target is *certain* will be carried out then fails.

> [!question] Faded Example  
> Let $V = 50$, $D = 150$, $R = 40$.
>
> 1. Find the credibility threshold for deterrence.
> 2. Find it for compellence.
> 3. The threatening side offers a face-saving exit that cuts $R$ to $10$. What is the new compellence threshold?

> [!check]- Answer & Why
>
> 1. $50/200 = 0.25$
> 2. $(50+40)/200 = 0.45$
> 3. $(50+10)/200 = 0.30$
>
> The exit makes compellence easier **without making the threat any bigger or more believable**. It works on the cost of obeying. It may carry its own price for the side offering it, such as appearing to reward the original move.

#### Misconception: "Every threat is deterrence"

> [!question] Predict  
> On 22 October 1962, President Kennedy demanded that Soviet missiles be removed from Cuba. He also warned that any nuclear missile launched from Cuba would bring full retaliation against the Soviet Union. Are both of these deterrence, since both are threats meant to protect the United States?

> [!check]- Answer & Why  
> **Refute:** No. Run the sit-still test on each. If the Soviets do nothing, they have obeyed the launch warning but refused the removal demand.
>
> **Repair:** The launch warning is deterrent. The removal demand is compellent. A protective *motive* does not make a threat deterrent. What counts is what the target must do. One speech can contain both kinds.

#### Boundary conditions: how strong is "usually"?

"Harder" does not mean "impossible". Compellence gets easier when the demand is small, the threatened damage is large and believed, or the target can back down quietly.

The evidence needs care. In one dataset of 210 military compellent threats from 1918 to 2001, challengers got full compliance in 87 cases (41.4%). That shows compellence often fails, but sometimes succeeds. It does not by itself compare the two kinds of threat. Successful deterrence is hard to count, because the result is that nothing happens. [Foreign Policy](https://foreignpolicy.com/articles/2013/10/02/threat_of_failure)

Why did Iraq stay? Historians and analysts weigh several reasons. One scholar, Phil Haun, argues that a hasty retreat threatened the survival of Saddam Hussein's government. In model terms, $R$ was enormous. `[Inference]` Doubts about how far the coalition would go, or how damaging war would be, may also have mattered. [sup](https://www.sup.org/books/politics/coercion-survival-and-war/excerpt/introduction)

A second ultimatum fits the pattern. On 22 February, with bombing already under way, the coalition required Iraq to start a large-scale withdrawal by noon New York time the next day and finish within one week. No withdrawal was detected, and the ground offensive followed. Not every ultimatum is designed to succeed: some contemporary reporting argued this one was intended to be unacceptable. [govinfo](https://www.govinfo.gov/content/pkg/PPP-1991-book1/html/PPP-1991-book1-doc-pg168.htm)[Newsweek](https://www.newsweek.com/why-diplomacy-failed-201344)

#### What the UN did, and did not do

Resolution 678 did not send a UN army or a world police force. It **authorized member states**, which used their own forces. International law supplied a shared demand and permission. The power to carry it out came from members. A veto by any of the five permanent Council members would have blocked the resolution.

#### Analyst's check: did deterrence work at the Saudi border?

| Type | Statement |
| --- | --- |
| Observation | Coalition forces arrived, and Iraq did not launch a major invasion of Saudi Arabia. |
| Inference | The forces may have deterred an attack. |
| Assumption needed | Iraq would otherwise have attacked, or seriously considered it. |

**Judgment:** *uncertain*. Iraq's intentions are disputed. A large army near the border showed **capability**, not necessarily **intention**. You can classify Demand A as deterrent with confidence. You cannot claim with the same confidence that it *caused* Iraq to stop.

---

### Contrasting Cases

| Case | Demand or action | Sit still = obeyed? | Classification | Result |
| --- | --- | --- | --- | --- |
| Gulf, August 1990 | Do not enter Saudi Arabia | Yes | Deterrent | No major invasion; cause uncertain |
| Gulf, ultimatum | Leave Kuwait by 15 January | No | Compellent | Failed |
| Cuba, 1962 | Launch no missile from Cuba | Yes | Deterrent | No launch |
| Cuba, 1962 | Remove the missiles | No | Compellent | **Succeeded** |
| Non-example | Condemn an invasion, with no demand backed by consequences | Does not apply | Neither | A statement of position |
| Non-example | Troops physically push an occupier out | Does not apply | Direct force | The target's agreement is not needed |

**Cuba versus Kuwait.** Khrushchev did reverse course. He could point to a public US pledge not to invade Cuba. There was also a private assurance that US missiles in Turkey would be removed. These plausibly lowered his cost of visible reversal. The demand on Iraq called for unconditional withdrawal, with no comparable reward.

This is not the only difference between the cases. The danger of nuclear war, for example, made $D$ far larger in 1962.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without looking back, give three reasons why reversing a move is usually harder than preventing it.

> [!check]- Answer & Why  
> Any three of these:
>
> - Obeying a compellent demand is visible.
> - Backing down adds a cost of visible reversal.
> - The target must give up something it holds.
> - Doing nothing favors the target, so a deadline is needed.
> - The threatener must act or retreat when the deadline passes.
>
> The common thread: under deterrence, inaction is compliance. Under compellence, inaction is refusal.

> [!question] 2. Discrimination  
> Classify each demand.
>
> - (a) "Do not begin building on the disputed island."
> - (b) "Stop the building now under way on the island."
> - (c) "Do not hold the independence vote before June."
> - (d) "Release the seized ship by Friday."

> [!check]- Answer & Why
>
> - (a) **Deterrent.** Carrying on as now, with no building, obeys it.
> - (b) **Compellent.** Carrying on means continuing to build. "Stop" demands a change, even if no land must be handed back.
> - (c) **Deterrent**, assuming no vote is under way. The date does not make it compellent.
> - (d) **Compellent.** The ship is already held, and keeping it refuses the demand.

> [!question] 3. Novel transfer  
> The state of Veltria has just moved troops into a border valley held until last week by Oskan. Oskan threatens air strikes unless Veltria leaves within 48 hours. Veltria's army needs at least five days to withdraw. Its president announced on television that the valley "will never be given back".
>
> Use $V = 20$, $D = 80$, $R = 40$, $p = 0.5$.
>
> 1. Classify the demand.
> 2. Would this threat have deterred the move? Does it compel withdrawal?
> 3. Name one flaw in the deadline and one change that would improve Oskan's chances.

> [!check]- Answer & Why
>
> 1. **Compellent.** Sitting still keeps the valley.
> 2. The deterrence threshold is $20/100 = 0.2$. Since $0.5 > 0.2$, the threat would have deterred, assuming Veltria had estimated $p$ the same way beforehand. The compellence threshold is $(20+40)/100 = 0.6$. Since $0.5 < 0.6$, it fails to compel.
> 3. The deadline is physically impossible: 48 hours against at least five days. Allow enough time, or require withdrawal to *start* within 48 hours. Also lower $R$, for example through a mutual pullback that Veltria can present as a bargain. From $(20+R)/100 < 0.5$, you need $R < 30$.
>
> The television statement is a reason to think $R$ is high. A public promise makes backing down more visible.

> [!question] 4. Spiral link: Cuba 1962  
> Return to the choices you reconstructed for Cuba. The US naval "quarantine" stopped ships carrying offensive weapons to Cuba. Why could blocking new shipments not, by itself, meet Kennedy's goal?

> [!check]- Answer & Why  
> Blocking shipments could **prevent additions**, which works like denial. It could not remove missiles already there. That required Khrushchev to choose to reverse course, which is the compellent part of the crisis. The threat of further action and the face-saving terms both bore on that choice.

---

### Retention Anchors

**Primitives**

- **Deterrence:** do not start.
- **Compellence:** change course or give it back.
- **Deadline:** the time by which the target must comply.
- **Cost of visible reversal:** the extra loss from being seen to back down.

**Causal edges**

- Move already made → sitting still means refusal → the threatener must act or retreat.
- Higher cost of visible reversal → higher credibility threshold → compellence is harder.
- Face-saving exit → lower reversal cost → compliance becomes more attractive.

**Refuted**

- "Every threat is deterrence." Run the sit-still test.
- "A defensive motive makes a demand deterrent." Look at what the target must do.
- "Compellence never works." Cuba 1962 is a counterexample.
- "A UN resolution enforces itself." Member states supplied the force.

**One-line transfer habit:** *What happens if the target does nothing?*
