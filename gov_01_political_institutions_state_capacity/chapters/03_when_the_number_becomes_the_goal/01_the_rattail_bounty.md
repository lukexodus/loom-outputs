## The Rat-Tail Bounty

### Advance Organizer

**Where this fits:** You have seen that a policy can fail in more than one way. This chapter looks closely at one route to failure, which opens when a government steers by a number.

**The problem it solves:** Officials often cannot watch a goal directly, so they count something and reward the count. This unit teaches you to ask how someone could raise that count while leaving the goal untouched, or damaged.

**Refreshers:**

- **Choices under constraints:** people pick among the options open to them, weighing what each costs and what it brings.
- **Three ways a policy fails:** it is never adopted, it is adopted but not delivered, or it is delivered and backfires.

> [!question] Entry Prediction  
> A city is overrun with rats. It offers one cent for every rat tail handed in. A tail is easier to carry and count than a whole rat.
>
> Write down one way to collect the money that leaves the city with just as many rats, or more.

> [!check]- Answer & Why  
> Any of these works: cut off the tail and release the rat, breed rats, or bring rats in from elsewhere. The city pays for **tails**, and a tail can be produced without reducing the number of rats. If you predicted that the count would simply track dead rats, notice the assumption: every tail comes from a rat that died in the city.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: Hanoi, 1902

Hanoi was then under French colonial rule. Rats started coming up out of the drains, and the government hired Vietnamese hunters to go down into the sewers and kill them for a fee per rat. Officials then added a **bounty**, a payment to anyone for each item handed in. It paid one cent per rat, with the severed tail as proof. [atlasobscura](https://www.atlasobscura.com/articles/hanoi-rat-massacre-1902)[Wikipedia](https://www.wikipedia.org/wiki/Great_Hanoi_Rat_Massacre)

Tails arrived in large numbers. Then officials began to see rats with no tails. Catchers had been cutting off tails and releasing the animals to breed. People also smuggled rats into the city and farmed them. The bounty was cancelled. [Great Hanoi Rat Massacre +2](https://www.wikipedia.org/wiki/Great_Hanoi_Rat_Massacre)

<!-- tapestry-visual:start id=ch03.it01.v1 -->
![A clerk pays for a bundle of rat tails and marks a filling ledger, while live rats without tails scurry outside the window.](Attachments/ch03_it01_v1.jpg)
*Illustrative reconstruction: the desk records success while living rats run past the window.*
<!-- tapestry-visual:end id=ch03.it01.v1 -->

In the picture, **tails handed in** and the **rising tally** are what the city could see at its desk. The **tailless rats, still alive** are what it actually cared about.

#### Representational: same count, different results

| Way to get a tail | Paid now? | What happens next | Effect on the goal (fewer rats) |
| --- | --- | --- | --- |
| Catch and kill a city rat | Yes | That rat is gone | Helps |
| Cut the tail, release the rat | Yes | It can breed, giving future tails | Keeps the breeders alive |
| Breed rats | Yes | A steady supply of tails | Creates more rats |
| Bring rats in from outside | Yes | Tails from rats that were never the problem | No help, and harm if any escape |

At the desk, all four tails look the same and earn the same cent.

```mermaid
flowchart LR
    G["Goal: fewer rats"] -. "stood in for by" .-> P["Count: tails handed in"]
    P --> R["Reward: 1 cent per tail"]
    R --> K["Kill the rat"]
    R --> L["Cut tail, release"]
    R --> F["Breed or import rats"]
    K --> KE["Count up, goal served"]
    L --> LE["Count up, breeders survive"]
    F --> FE["Count up, rats added"]
```

#### Abstract: the rule and its three terms

- A **proxy measure** is something you can count that stands in for a goal you cannot easily count. *Here: tails stand in for "fewer rats."*
- **Gaming** is raising the count in ways that obey the counting rule but do not serve the goal. *Here: the tails are real and the payment rule is met, yet the rat survives.*
- A **perverse incentive** is a reward that pays people to act against the goal it was created to serve. *Here: the cent per tail makes rat farming profitable.*

Gaming describes **what people do**. A perverse incentive describes **what the reward pays them to do**.

**The invariant:** a reward pays for what is counted, not for what was meant. Wherever a route raises the count without serving the goal, and that route is open and worth taking, expect some people to take it.

#### The cheapest-route test

1. **Goal:** What do we actually want?
2. **Count:** What exactly earns the reward?
3. **Cheapest route:** What is the easiest way to get one more unit of the count without the goal?
4. **Result:** Does that route leave the goal flat or push it backward?

"Cheapest" covers money, time, effort, and risk.

**Worked Example: paying per pothole**

A city pays a repair crew for each pothole (a hole in the road surface) that it fills.

| Step | Answer | Why this step matters |
| --- | --- | --- |
| 1. Goal | Smooth, safe roads | It gives you something to compare the count against. |
| 2. Count | Each fill logged | The pay attaches to filling, not to how long the fill lasts. |
| 3. Cheapest route | A thin, loose patch | It takes less material and time, and still counts as a fill. |
| 4. Result | The hole reopens and can be filled for pay again | The count rises with repeat visits while the road stays bad. |

The patch is **gaming**. Because a failed patch earns a second payment, the rule is also a **perverse incentive** against durable repairs.

> [!question] Faded Example: finish the test  
> An agency runs a help line and gives clerks a bonus for each call they finish.
>
> 1. **Goal:** callers get their problems solved.
> 2. **Count:** calls finished.
> 3. **Cheapest route:** ______
> 4. **Result:** ______

> [!check]- Answer & Why  
> **Cheapest route:** end calls quickly, for example by giving a brief non-answer and hanging up.
>
> **Result:** the count rises, problems stay unsolved, and callers may have to ring again, which adds still more calls to finish. The rule pays for **ending** a call, so solving the problem is extra work that earns nothing more.

### First-Principles Mechanism & Misconceptions

#### Why it happens

The causal chain has four links:

1. The goal is hard to observe, so officials choose a proxy.
2. A reward is attached to the proxy.
3. People compare the routes to that reward, within their constraints.
4. If a route that skips the goal costs less than the honest one, the count and the goal come apart.

Gaming does not require everyone to cheat. Many Hanoi tails may well have come from rats that were killed. The problem is that the count alone could not tell the two apart.

**Boundary conditions.** Expect less gaming when:

- every practical way of raising the count also serves the goal;
- the shortcut costs more than doing the job properly;
- a formal rule or an informal norm (such as professional pride) effectively closes the shortcut.

A proxy is not bad in itself. Counting tails to learn roughly how hunting is going is different from paying for each tail, because the payment gives people a reason to manufacture them.

#### Misconception: "A clear numeric target guarantees progress"

> [!question] Predict  
> The Hanoi rule was perfectly clear: one tail, one cent. Would making it even clearer, for instance by defining exactly what counts as a tail, have stopped the problem?

> [!check]- Answer & Why  
> **Refute:** no. A tail cut from a released rat, or from a farmed rat, is still a perfectly good tail. Clarity settles **what gets counted**. It does not settle **whether counting it means the goal moved**.
>
> **Repair:** a clear target guarantees only that people know what will be rewarded. Before trusting it, run the cheapest-route test.

#### Was this just ignorance?

It is tempting to say the officials simply did not know enough. Apply the information test: who would act differently if told more?

- Telling hunters that rats can spread disease would leave the payment unchanged, so anyone hunting for money would still have the same reason to release or breed rats. That points to an **incentive explanation**.
- Officials did change course after learning what was happening. Their gap was in **foreseeing how people would respond to the rule**.

So ignorance played a part in the design, but the reward drove the behavior.

**Limit of the evidence:** the account shows actions that work against rat control. It does not establish how much the city's total rat population changed because of the bounty. `[Unverified]`

### Contrasting Cases

**Second case: a family-doctor target.** In England, the government set a goal in 2000 that by 2004 patients would see a family doctor within 48 hours, and practices meeting it earned a bonus. Some doctors stopped taking advance bookings. A patient asked to return in a week could be told to call back later. Prime Minister Tony Blair was confronted about this on live television in 2005. [publicfinance](https://www.publicfinance.co.uk/node/7869)[irishtimes](https://www.irishtimes.com/news/blair-admits-nhs-targets-have-been-too-crude-1.436523)

|  | Hanoi tail bounty | 48-hour doctor target | Non-example: unpaid rat count | Non-example: empty cash box |
| --- | --- | --- | --- | --- |
| Goal | Fewer rats | Timely care | Fewer rats | Fewer rats |
| Proxy | Tails | Share seen within 48 hours | Rats caught, recorded for information | Tails |
| What happens | Release and breeding | Advance booking refused | No one gains by inflating it | Bounty announced, no coins to pay, hunting stops |
| Gaming? | Yes | Yes, where practices did this | No sign of it, and no reward to prompt it | No |
| Perverse incentive? | Yes | Yes, for patients needing a later date | No | No |
| Diagnosis | Backfire | A gain for quick access, with a backfire for planned visits | A proxy without a reward | Delivery failure |

The doctor case shows that a target can produce **real improvement and gaming at once**. Quicker access mattered to people with urgent needs, and not every practice restricted booking.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how a bounty meant to reduce rats could reward people for keeping rats alive.

> [!check]- Answer & Why  
> The city paid for tails as a proxy for dead rats. A rat can lose its tail and live, so people could earn the reward and keep the animal to breed. The pay followed the proxy, while the goal depended on the rat dying.

> [!question] 2. Discrimination  
> Which of these is gaming?
>
> - **A.** Drivers get a bonus for on-time bus arrivals, so they skip stops where passengers are waiting.
> - **B.** Under the same bonus, drivers leave the depot on schedule instead of late, and serve every stop.
> - **C.** A town counts library visits but rewards no one, and visits fall.

> [!check]- Answer & Why  
> Only **A**. It raises the count by sacrificing the goal of carrying passengers. **B** raises the count by doing the job better. **C** is a proxy reporting a change, with no reward and no action to inflate it.

> [!question] 3. Novel transfer  
> A regional government wants more forest. It pays each town government for every young tree planted. Diagnose the design with all four steps, and use the terms from this unit.

> [!check]- Answer & Why  
> **Goal:** lasting forest. **Count (proxy):** young trees planted. **Cheapest route:** pack cheap seedlings into easy ground and never water them. **Result:** payments and planting totals rise while little forest survives.
>
> Doing this is **gaming**. If towns can also earn by clearing healthy trees to make room for new paid plantings, the reward is a **perverse incentive**, because it pays for destroying the thing it was meant to create.

> [!question] 4. Spiral link: three ways to fail  
> Classify each: (a) a council votes down a rat bounty; (b) the bounty passes but the payment office never opens; (c) the office opens and people start breeding rats.

> [!check]- Answer & Why  
> **(a) Adoption failure:** the policy never takes effect. **(b) Delivery failure:** it exists on paper but is not carried out. **(c) Backfire:** it is carried out, and the response to it works against the goal. Gaming and perverse incentives help explain **why** (c) happens.

### Retention Anchors

**Key Points**

- **Proxy measure:** the count standing in for the goal.
- **Gaming:** the count rises through moves that do not serve the goal.
- **Perverse incentive:** the reward pays for moves against the goal.

**Causal edges**

- Hard-to-see goal → proxy → reward → search for the easiest route → possible gap between count and goal.

**Refuted**

- "A clear target guarantees progress." Clarity tells people what earns the reward, not that the goal will move.

**Carry this question:** *What is the cheapest way to raise this number without doing what we wanted?*

**Next Steps:** The next unit states this pattern as general laws about what happens to numbers once they become targets.
