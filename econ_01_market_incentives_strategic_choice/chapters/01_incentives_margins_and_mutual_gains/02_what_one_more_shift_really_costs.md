## What One More Shift Really Costs

### Advance Organizer

**Where this fits:** Chapter 1 of 9, *Incentives, Margins, and Mutual Gains*.

**Refresher from *Four Markets That Surprise Us*:** a price or rule changes people's **incentives** (their reasons to act one way or another), so results can differ from a first guess.

**The problem this unit solves:** a ride-hailing app (a company that matches riders with passengers and keeps a cut of each fare) raises Sunday pay. *Who* shows up? To answer, you need to know what each person gives up by showing up.

**You will learn three ideas:** scarcity, trade-off and opportunity cost. All people and peso amounts below are invented for illustration.

> [!question] Entry Prediction  
> Jomar, a motorcycle taxi rider, has one free 5-hour block on Sunday. He can do **only one** of these:
>
> - Ride: ₱900 in fares after the app's cut, minus ₱150 for fuel
> - Tutor a neighbor's children: ₱600, no expenses
> - Help at his aunt's food stall: ₱400, no expenses
> - Rest: he says a free afternoon is worth ₱300 to him
>
> What does riding **really** cost him: ₱150, ₱600, ₱750 or ₱1,450? Commit to one before opening the answer.

> [!check]- Answer & Why  
> **₱750.** He pays ₱150 for fuel, and he also gives up the ₱600 he could have had from tutoring.
>
> - ₱150 misses what he could have done with the time.
> - ₱600 is what he gives up, but leaves out the fuel.
> - ₱1,450 adds tutoring, the stall and rest, although he could only ever have had one of them.
>
> Riding still wins: ₱900 is ₱150 more than ₱750.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete squeeze

Jomar would like the fare money, the tutoring money *and* the rest. He has only one 5-hour block.

- **Scarcity** means there is not enough of something (time, money, space) for every use you have for it.
- A **trade-off** is what scarcity forces: more of one thing means less of another. An hour spent riding is an hour not spent tutoring.
- **Opportunity cost** is the value of the best option you give up. A standard textbook puts it as the value of the next best alternative. [lib.umn.edu](https://publishing.lib.umn.edu/openmicro/02_choice_with_scarcity.html)

#### Step 2: The picture

"Take-home" means money in minus money out.

| Option | Money in | Money out | Take-home or value to Jomar |
| --- | --- | --- | --- |
| Ride | ₱900 | ₱150 | ₱750 |
| Tutor | ₱600 | ₱0 | **₱600** (best one given up) |
| Food stall | ₱400 | ₱0 | ₱400 |
| Rest | none | ₱0 | ₱300 |

```mermaid
flowchart TD
    S["One 5-hour block"] --> R["Chosen: ride<br/>take-home ₱750"]
    S -. given up .-> T["Tutor: ₱600"]
    S -. given up .-> V["Food stall: ₱400"]
    S -. given up .-> N["Rest: ₱300"]
    T == "best one given up" ==> OC["Opportunity cost<br/>of riding: ₱600"]
    R --> D{"Is 750 more than 600?"}
    OC --> D
    D -- yes --> Y["Ride: ahead by ₱150"]
```

#### Step 3: The rule

Let $E$ be what the shift earns, $F$ the money the shift makes you spend, and $A$ the take-home (or value) of the best option you give up. $A$ is the opportunity cost.

Take the shift when its take-home beats that option:

$$
E - F > A
$$

Add $F$ to both sides:

$$
E > F + A
$$

The right side, $F + A$, is the **full cost** of the shift: money paid out plus opportunity cost. It is the bar that pay must clear. If $E$ equals $F + A$, the person is equally happy either way.

Some accounts fold the money paid out into "opportunity cost" as well. Economists have noted that different ways of doing this accounting exist. This unit keeps $F$ and $A$ separate. Whichever you use, count each peso once. [econpapers.repec.org](https://econpapers.repec.org/RePEc:wly:soecon:v:79:y:2012:i:2:p:248-256)

### First-Principles Mechanism & Misconceptions

#### Why it works this way

Scarcity is the cause. Because the 5 hours can be used only once, choosing one use removes all the others. But without the shift, Jomar would not have enjoyed all the others. He would have picked **one**, presumably the best. That one is what the shift actually takes from him.

Three limits on the rule:

1. **Only real options count.** A tutoring job that nobody is offering on Sunday is not given up.
2. **Value need not be cash.** Rest, safety and family time count, at the value the chooser puts on them.
3. **The cost belongs to the person.** The same shift can cost two riders very different amounts.

#### Misconception 1: "Cost means only the money I pay out"

> [!question] Predict  
> Next Sunday, fares and fuel are the same, but tutoring now pays ₱850. Jomar says: "The shift still costs ₱150, so nothing has changed." Is he right?

> [!check]- Answer & Why  
> **Refute:** riding still takes home ₱750, but tutoring now gives ₱850. Riding leaves him ₱100 worse off than he could be. Counting only fuel cannot see any difference between the two Sundays.
>
> **Repair:** full cost is now 150 + 850 = ₱1,000, which is more than the ₱900 the shift earns. He should tutor. A cost can rise without a single extra peso leaving his pocket.

#### Misconception 2: "Add up everything I give up"

> [!question] Predict  
> Back to the first Sunday. A friend now offers Jomar ₱100 to wash a motorcycle during the same block. Does riding become ₱100 more expensive?

> [!check]- Answer & Why  
> **No.**
>
> **Refute:** if costs added up, every poor offer would make riding dearer. A long enough list of tiny jobs would make any shift look like a bad deal, though nothing better had appeared.
>
> **Repair:** Jomar would never wash the bike while tutoring is on offer, so riding does not take it from him in any way that matters. The opportunity cost stays ₱600.

People with training can slip here too. In a 2005 study, only 21.6% of 199 PhD economists chose the intended answer to an opportunity cost question. Later authors argued that the question's framing was flawed and that every answer to the multiple‐choice question is defensible. The safe habit is to write down each option and say what you are counting. [news.gallup.com](https://news.gallup.com/businessjournal/107584/relearning-economics.aspx)[econpapers.repec.org](https://econpapers.repec.org/RePEc:wly:soecon:v:79:y:2012:i:2:p:248-256)

### Predicting Who Takes the Shift

#### Worked example

Four riders are offered the same Sunday shift. Each pays ₱150 for fuel and is free to say no.

**Step 1: find each person's best other option.** This is where people differ.

**Step 2: add fuel to get the bar, $F + A$.** This is the pay that leaves them equally happy either way.

| Rider | Best other option ($A$) | Bar ($150 + A$) |
| --- | --- | --- |
| Ana | Tutoring, ₱600 | ₱750 |
| Ben | Rest, worth ₱300 | ₱450 |
| Carla | Selling food, ₱850 | ₱1,000 |
| Dan | Family day, worth ₱1,100 | ₱1,250 |

**Step 3: compare pay with each bar.** A person rides only if pay is above it.

| Shift pay | Who rides | Why the group changed |
| --- | --- | --- |
| ₱900 | Ana, Ben | Only their bars are below 900 |
| ₱1,100 | Ana, Ben, Carla | Pay passed Carla's bar |
| ₱1,300 | All four | Pay passed Dan's bar |

**Step 4: change an alternative, holding pay at ₱900.** If Ana's tutoring rises to ₱800, her bar becomes ₱950 and she stops riding. The app changed nothing, yet it lost a rider.

```mermaid
flowchart LR
    P["Shift pay rises"] --> C["Pay passes more<br/>people's bars"]
    C --> M["Riders can only<br/>stay or increase"]
    A["Other options improve"] --> B["Some bars rise"]
    B --> L["Riders can only<br/>stay or decrease"]
```

A change moves someone only if it takes pay from one side of their bar to the other. Each arrow assumes everything else stays the same.

#### Faded example 1: uncertain pay

> [!question] Finish the calculation  
> Ella's shift earns ₱1,000 on a dry day (chance 0.7) and ₱600 on a rainy day (chance 0.3). Fuel is ₱150. Her other options are a laundry job at ₱500 or rest worth ₱350.
>
> **Given:** the chance-weighted average of her earnings is $0.7 \times 1000 + 0.3 \times 600 = 880$.
>
> **You do:** find $A$, the full cost, her choice and how far ahead she is on average.

> [!check]- Answer & Why
>
> - $A = 500$. Laundry is the better of the two options she gives up. Rest is not added.
> - Full cost $= 150 + 500 = 650$.
> - She rides, because $880 > 650$.
> - She is ahead by ₱230 **on average**.
>
> On a rainy day she would get 600 − 150 = ₱450, less than the laundry job. This calculation uses the average only. Someone who badly needs a sure ₱500 might reasonably choose laundry.

#### Faded example 2: a bonus

> [!question] You do all the steps  
> Shift pay is ₱900. Using the four riders' original table, what bonus would bring in Carla? What bonus would bring in all four?

> [!check]- Answer & Why
>
> - **Carla:** more than ₱100, since 900 + 100 only equals her ₱1,000 bar.
> - **All four:** more than ₱350, since Dan's bar is ₱1,250.
>
> The person with the best other option is the hardest to attract.

### Contrasting Cases

A barangay (village district) is deciding whether to use its covered court for a free Saturday vaccination drive. The drive would use ₱200 of electricity.

|  | Case A: a league wants the court | Case B: no one else wants it | Non-example of the rule |
| --- | --- | --- | --- |
| What else could happen | League pays ₱3,000 and uses ₱200 of power | Court sits locked | Adding the league, a dance class and a fair together |
| Opportunity cost | ₱2,800 | About ₱0 | Wrong, because only one could use the slot |
| Full cost of the drive | ₱3,000 | ₱200 | Overstated |
| Real trade-off over the court? | Yes | No | Miscounted |

In all cases the barangay charges nothing for the drive, and the building is identical. What differs is what the court could otherwise do.

A high opportunity cost does **not** mean "cancel the drive." In Case A, it means the drive should be worth more than ₱3,000 to the community to be the better use. That value includes health benefits that bring in no cash.

### Exit Check (Unassisted Production)

Answer each one before opening it.

#### Mechanism recall

> [!question] Question 1  
> Explain, starting from scarcity, why opportunity cost counts only the best option given up.

> [!check]- Answer & Why  
> Time, money or space is limited, so it cannot serve every use. That forces a trade-off. Without the chosen option, the resource could still have gone to only **one** other use, and the best of those is what was really lost.

#### Discrimination

> [!question] Question 2  
> Lito has a free ticket to a Sunday game. Going means giving up either a shift with ₱700 take-home or rest worth ₱250. He says: "The ticket was free, so going costs nothing." What is the opportunity cost of going?

> [!check]- Answer & Why  
> **₱700.** A free ticket means no money paid for entry, but the afternoon could still have been used for the shift. It is not ₱950, because he could not both ride and rest. He should go only if the game is worth more than ₱700 to him, ignoring any travel expense.

#### Novel transfer

> [!question] Question 3  
> A warehouse starts offering ₱800 for packing work in the same Sunday block, with no expenses. All four riders in the original table can take it. Who rides at ₱900? Who rides at ₱1,100?

> [!check]- Answer & Why  
> Replace a person's $A$ only if packing beats their old best option.
>
| Rider | New $A$ | New bar | Rides at ₱900? | Rides at ₱1,100? |
| --- | --- | --- | --- | --- |
| Ana | 800 | 950 | No | Yes |
| Ben | 800 | 950 | No | Yes |
| Carla | 850 | 1,000 | No | Yes |
| Dan | 1,100 | 1,250 | No | No |
>
> At ₱900, **nobody** rides. At ₱1,100, the same three ride as before. The new job raised bars, but that changes behavior only where a bar moves past the pay.

#### Spiral link: second-order effects

> [!question] Question 4  
> Pay is ₱900 in fares, with Ana and Ben riding. The app adds a ₱200 bonus. With a third rider on the road sharing the same passengers, each rider's fares fall to ₱850. What is the **first-order effect** (the immediate response) and the **second-order effect** (the knock-on response)? Does Carla still ride?

> [!check]- Answer & Why
>
> - **First-order:** pay looks like 900 + 200 = ₱1,100, which clears Carla's ₱1,000 bar, so she signs up.
> - **Second-order:** more riders mean fewer passengers each, so actual pay is 850 + 200 = ₱1,050.
> - **Carla still rides**, but her advantage over selling food shrinks from ₱100 to ₱50.
>
> If fares fell below ₱800, pay would drop below ₱1,000 and riding would no longer be worth it to her. An incentive can weaken itself through the response it causes.

### Retention Anchors

**Primitives**

- **Scarcity:** not enough for every use.
- **Trade-off:** more of one means less of another.
- **Opportunity cost:** value of the best option given up.
- **The bar:** money paid out plus opportunity cost.

**Causal links**

- Scarcity → trade-off → every choice gives something up.
- Higher pay → passes more bars → as many riders or more.
- Better alternatives → higher bars → as many riders or fewer.
- More riders sharing the same passengers → lower fares each → weaker pull.

**Refuted**

- ~~Cost is only the money paid out.~~ Time and space have other uses.
- ~~Add up every option given up.~~ You could have had only one.
- ~~A shift costs everyone the same.~~ Their other options differ.

**Next:** *One More Trip: Deciding at the Margin* zooms in from a whole shift to a single extra trip.
