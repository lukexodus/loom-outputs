## Incentives and Feedback Loops

### Advance Organizer

You have seen how an ordinary market is meant to work: a price sends a signal, and an informed buyer can walk away. Health systems run on many other signals too, such as bonuses, fees, targets, insurance rules and fear of blame.

This unit gives you a way to take any such rule and ask two things:

1. **Who will act differently, and how?**
2. **Will the change feed itself, or will something push back?**

You will use this on outbreak curves, insurance plans and health-funding proposals.

> [!question] Entry Prediction  
> A city has long waiting lists at its clinics. Doctors earn a fixed salary. A new rule adds **a bonus for every patient visit**. The goal is shorter lists.
>
> Before reading on, write down what you expect to happen to (a) the number of visits, (b) the minutes per visit, and (c) the waiting list after several months.

> [!check]- Answer & Why  
> A sound prediction: (a) visits rise; (b) minutes per visit may well fall, because shorter visits are one easy way to fit in more; (c) the list may shrink at first and then shrink less than hoped.
>
> The rule named only *visits*. It also changed what a long visit "costs" the doctor, and a shorter list can change how many patients decide to join it. The worked example below shows both.

### Intuition to Formalism (Concreteness Fading)

*Refresher from Adding Versus Multiplying Over Time: adding the same amount each step gives a straight climb, while multiplying by the same factor gives growth that keeps steepening, or shrinking that keeps flattening.*

#### First idea: incentive

An **incentive** is a reward or cost that depends on what someone does, so it changes which choice looks best to them. It need not be money. Saved time, praise, hassle and blame all count.

#### Worked Example 1: the visit bonus

The numbers here are invented to show the reasoning. A doctor has 360 minutes of patient time a day.

| Step | Before bonus | After bonus | Why it changes |
| --- | --- | --- | --- |
| Minutes per visit | 20 | 12 | A long visit now means giving up bonus money |
| Visits per day | 360 ÷ 20 = **18** | 360 ÷ 12 = **30** | Same time, shorter slices |
| Share that are repeat visits | 1 in 9 | 1 in 3 | Rushed problems are more often left unfinished |
| Repeat visits | 2 | 10 | Share × visits |
| New problems dealt with | **16** | **20** | Visits − repeats |

Now read the headlines this could produce:

- "Visits up 67%" is correct: 12 extra on a start of 18.
- New problems dealt with rose only 25%: 4 extra on a start of 16.
- Repeat visits rose 400%: from 2 to 10, an absolute difference of 8.

A big percentage describes a change compared with its starting count. It does not tell you how much any one patient gained.

#### Second idea: stock and flow

A **stock** is an amount you could count if you froze time, such as the people on a waiting list right now. A **flow** is the amount entering or leaving per unit of time, such as people joining the list per day.

<!-- tapestry-visual:start id=ch00.it07.v1 -->
![Cutaway bathtub with a tap adding water, a drain removing it, and the depth of water marked as the stock.](Attachments/ch00_it07_v1.jpg)
*The level rises when the tap outpaces the drain and falls when the drain outpaces the tap.*
<!-- tapestry-visual:end id=ch00.it07.v1 -->

In the picture, the water level is the waiting list, the tap is people joining, and the drain is people leaving because their problem was dealt with. The analogy breaks in one important place: a tap does not look at the water and turn itself down. **People do.** That response is what creates a loop.

#### Third idea: balancing loop

Suppose 200 people are waiting. When the list is long, some people give up before joining. As it shortens, more of them join.

| Phase | Join per day | Leave per day | Change in list per day |
| --- | --- | --- | --- |
| Before bonus | 18 | 16 | +2 |
| Just after bonus | 18 | 20 | −2 |
| After word spreads | 20 | 20 | 0 |

If the list kept falling by 2 a day, 30 days would take it from 200 to 140. It does not keep falling, because the shorter wait draws more people in.

A **balancing loop** is a circle of cause and effect that pushes back against a change. Here: shorter list → more people join → list is pushed back up.

```mermaid
flowchart LR
    B["Bonus per visit<br/>(incentive)"] -->|same| V["Visits per day"]
    B -->|opposite| M["Minutes per visit"]
    M -->|opposite| R["Repeat visits"]
    V -->|same| L["People leaving list per day<br/>(flow out)"]
    R -->|opposite| L
    L -->|opposite| W[("Waiting list<br/>(stock)")]
    J["People joining per day<br/>(flow in)"] -->|same| W
    W -->|opposite| J
```

**How to read it:** "same" means that more of the first thing gives more of the second. "Opposite" means that more of the first gives less of the second. Only one path here closes into a circle: waiting list → joining → waiting list. The bonus is a push from outside that circle.

#### Worked Example 2: a loop that feeds itself

A voluntary health insurance plan charges everyone the same yearly price (the *premium*), set at the average cost per member. There are no other fees in this invented example.

- 80 members usually need little care: $100 a year each.
- 20 members need much care: $1,100 a year each.

| Round | Members (low + high cost) | Total cost | Premium | What happens next |
| --- | --- | --- | --- | --- |
| 1 | 80 + 20 = 100 | $30,000 | **$300** | 40 low-cost members find $300 a poor deal and leave |
| 2 | 40 + 20 = 60 | $26,000 | **about $433** | 20 more low-cost members leave |
| 3 | 20 + 20 = 40 | $24,000 | **$600** | The pressure to leave is even stronger |

Why each step happens:

1. The premium rises, so people who expect to need little care have more reason to leave.
2. Their leaving removes cheap members, so the *average* cost of those left rises.
3. The premium follows the average, which returns us to step 1.

This is a **reinforcing loop**: a circle that pushes a change further in the direction it is already going. Total cost fell, yet the price per person doubled.

#### The abstract rule

**Stocks** change only through flows:

$$
\text{new stock} = \text{old stock} + \text{flow in} - \text{flow out}
$$

**Loops** are classified by going once around the circle and counting the "opposite" links.

| Opposite links | Loop type | What a small change does |
| --- | --- | --- |
| 0, 2, 4, … | Reinforcing | Gets amplified |
| 1, 3, 5, … | Balancing | Gets pushed back |

Each "opposite" link flips the direction of the change, and two flips cancel. In the insurance loop: premium → low-cost members (opposite), low-cost members → average cost (opposite), average cost → premium (same). Two flips, so it is reinforcing.

**Your sketch routine:**

1. Name the stock.
2. Name the flows in and out.
3. List who controls each flow, and what reward or cost each person faces.
4. Ask what else they could do to get the reward or avoid the cost.
5. Follow the effects back to the start and count the opposite links.

#### Faded Example: an outbreak curve

A simplified outbreak starts with 100 ill people. Each week, every ill person passes the illness to 2 others on average, then recovers.

| Week | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Currently ill | 100 | 200 | 400 | 800 | ? | ? |

In week 4 people become alarmed and stay home more. From then on, each ill person passes it to only 0.5 others on average.

> [!question] Faded Step 1  
> Fill in weeks 5 and 6. In week 4 to week 5, what are the flow in and the flow out?

> [!check]- Answer & Why  
> Week 5 is **400** and week 6 is **200**. From week 4, the flow in is 800 × 0.5 = 400 new illnesses, and the flow out is 800 recoveries. The stock is 800 + 400 − 800 = 400. It falls because the flow out is now larger than the flow in.

> [!question] Faded Step 2  
> Which loop drove weeks 1 to 4? Which loop did the alarm add? What might happen once cases become very low?

> [!check]- Answer & Why  
> Weeks 1 to 4 show a **reinforcing loop**: more ill → more new illness → more ill. The growth multiplies.
>
> The alarm adds a **balancing loop**: more ill → more caution → less spread → fewer ill. It has one opposite link (caution → spread).
>
> When cases get low, caution may fade and spread may rise again. Because people react late, a balancing loop with a delay can overshoot and produce repeated waves instead of settling smoothly.

### First-Principles Mechanism & Misconceptions

#### Why effects spill past the rule

A rule does not operate on behavior directly. It changes the rewards and costs that people face. They then choose among **all** the options open to them, including ones the rule's author never listed.

Common ways people adapt:

- **More:** do more of what is rewarded.
- **Thinner:** put less time or care into each one.
- **Choosier:** favor easy cases and avoid hard ones.
- **Shifted:** move effort away from things nobody measures.
- **Relabeled:** change how an event is recorded.

#### Misconception: "A new rule changes only the behavior it names"

> [!question] Predict  
> Hospitals are publicly rated on how long patients wait, with consequences for managers who miss the target. Will the only change be shorter waits?

> [!check]- Answer & Why  
> **Refute:** No. England tried ratings of this kind in the early 2000s. Reported performance on ambulance response times and surgery waiting lists improved greatly, but Bevan and Hood also concluded that targets lead to gaming. *Gaming* means making the number look good without fully delivering what the number was meant to show.  
> [eurekalert](https://www.eurekalert.org/news-releases/916162)  
> **Repair:** A rule can produce real improvement *and* workarounds at the same time. The same research program found that targets backed by penalties can work when they measure something important and are hard to manipulate. So do not conclude that targets always fail. Ask what people can change besides the thing you wanted. [lse](https://www.lse.ac.uk/research/research-impact-case-studies/improving-public-services-ambitious-targets-tough-sanctions-for-failure)

#### Misconception: "Healthcare is just another consumer market"

| Feature | Buying apples | An insured clinic visit |
| --- | --- | --- |
| Price felt when choosing | The full price | Often only part, or none |
| Can the buyer judge the product? | Mostly yes | Often not |
| Who suggests what to buy? | The buyer decides | The provider advises, and may be paid per item |
| Can the buyer walk away? | Easily | Hard when ill or in an emergency |

> [!question] Predict  
> Families must start paying part of each medical bill. Will they mainly drop the care that does little good and keep the care that does a lot?

> [!check]- Answer & Why  
> **Refute:** A large US experiment run by RAND from the 1970s assigned families to different insurance plans. Those with entirely free care spent roughly 50% more than those on the plan that made them pay most of the bill up to a yearly cap, so price did matter. But paying a share cut helpful and less helpful services by about the same amount. The study reported no harm to health on average, with the exception of the poorest and sickest participants.  
> [rand](https://www.rand.org/pubs/papers/P6997.html)[rand](https://www.rand.org/health/projects/HIE-40.html)  
> **Repair:** Patients do respond to price, but not like expert shoppers. A proposal to "make patients pay more so they choose wisely" needs evidence about *which* care gets dropped, and by *whom*.

#### Where predictions can fail

- An incentive is a push, not a guarantee. Professional duty, habit and trust also shape choices.
- A reward that is tiny, unnoticed or impossible to act on may do little.
- Several loops can run at once. Loop type gives the direction of each push; you need numbers to know which is stronger.
- Neither loop type is automatically good. Reinforcing loops can spread a useful habit or a disease. Balancing loops can stabilize a system or block a needed improvement.

### Contrasting Cases

| Case | The circle | Verdict |
| --- | --- | --- |
| Panic buying of medicine | Emptier shelves → more worry → more buying → emptier shelves | **Reinforcing** |
| Ordinary market price | Higher price → fewer purchases → downward pressure on price | **Balancing** |
| Crowded clinic | Longer queue → more people go elsewhere → shorter queue | **Balancing** |
| Shrinking insurance plan | Higher premium → cheap members leave → higher average cost → higher premium | **Reinforcing** |
| **Non-example:** a one-time gift of 500 masks | Gift → more masks in stock, and nothing feeds back to cause another gift | **No loop** |

The non-example matters. A chain of causes is a loop only if the effect eventually changes one of its own causes.

#### A screening case

*Screening* means checking people who feel well for hidden disease. A funder pays clinics for each screening test.

The fee rewards **tests performed**. Clinics may test whoever is easiest to reach, or test the same people more often than useful. A rising test count does not show that lives are being saved. That also depends on who gets tested, what follows a concerning result, and whether earlier treatment helps. Screening does not automatically save lives.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> In your own words, why can a rule change behavior that it never mentions?

> [!check]- Answer & Why  
> A rule changes rewards and costs. People then pick from all their options, so they may do more, do it thinner, choose easier cases, neglect unmeasured work or record things differently. The key step is that the rule acts on the *choice*, not only on the named action.

> [!question] 2. Discrimination: stock or flow?  
> 1,000 people are ill. New cases fell from 500 last week to 400 this week, while 300 people recovered this week. A headline says, "Fewer people are now ill." Is it right?

> [!check]- Answer & Why  
> No. The stock is 1,000 + 400 − 300 = **1,100**. The flow in has fallen, but it is still larger than the flow out, so the number ill keeps rising. A falling flow is not the same as a falling stock.

> [!question] 3. Discrimination: which loop?  
> (a) More people use a health app → more reviews appear → more people use it.  
> (b) More patients use a free hotline → callers wait longer → fewer people call.

> [!check]- Answer & Why  
> (a) **Reinforcing:** there are no opposite links, so growth feeds more growth.
>
> (b) **Balancing:** there is one opposite link (longer waits → fewer calls), so rising use is pushed back.

> [!question] 4. Novel transfer  
> A government proposes paying hospitals one fixed amount per admission, however many days the patient stays. It says this will "cut costs without affecting anything else." Use your sketch routine: name a stock, a flow, two likely adaptations and one possible loop back.

> [!check]- Answer & Why  
> **Stock:** beds occupied. **Flows:** admissions in, discharges out.
>
> **Incentive:** each extra day now costs the hospital without adding payment, while each admission brings payment.
>
> **Likely adaptations:** earlier discharge; admitting milder cases; preferring patients expected to leave quickly; splitting one episode into two admissions.
>
> **Possible loop back:** more occupied beds → pressure to discharge sooner → fewer occupied beds, which is balancing. Early discharge can also send some patients back, adding to the flow in and partly undoing the gain.
>
> The claim "without affecting anything else" is unsupported. The policy may still save money, but you would want to track readmissions, patient health, who gets turned away and *total* spending.

> [!question] 5. Spiral link to ordinary markets  
> In an ordinary market, a higher price tends to cause its own pushback. Why did the higher premium in the insurance example push the price further up instead?

> [!check]- Answer & Why  
> In the ordinary market, fewer buyers puts downward pressure on the price: a balancing loop. In the insurance plan, *which* buyers leave changes the cost of serving the rest. The low-cost members go, the average rises and the premium follows: a reinforcing loop. It depends on who leaves. If members left without regard to their costs, the average would not rise for this reason.

### Retention Anchors

**Primitives**

- **Incentive:** a reward or cost that depends on what someone does.
- **Stock and flow:** an amount now, and what enters or leaves it over time.
- **Reinforcing loop:** a change feeds itself.
- **Balancing loop:** a change meets pushback.

**Causal edges**

- Rule → new rewards and costs → people adapt → flows change → stock changes.
- A stock can keep rising while its inflow falls, as long as inflow exceeds outflow.
- Count "opposite" links: even means reinforcing, odd means balancing.

**Misconceptions refuted**

- A rule does not change only what it names.
- More visits or tests does not by itself mean more health.
- Patients facing a price do not reliably drop only low-value care.

**Next:** why a test sold as "99% accurate" can be usually wrong when it flags someone.
