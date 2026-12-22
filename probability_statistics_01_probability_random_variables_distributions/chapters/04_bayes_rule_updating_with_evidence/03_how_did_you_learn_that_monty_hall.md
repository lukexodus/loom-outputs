## How Did You Learn That? Monty Hall

A game show has three doors. One hides a car and two hide goats. You pick **door 1**. Then **door 3** is opened and you see a goat. You may stay with door 1 or switch to door 2.

Unless a case says otherwise, the car is equally likely to be behind each door, you always pick door 1, and the door you see opened is door 3.

### Advance Organizer

You already know how to **filter, then recount**: keep only the cases that match what happened, then take a share of those. You also know Bayes' rule as that same move written with fractions.

- **Refresher on trial functions:** a Python function plays one game, a loop repeats it, counters tally the results, and a random seed makes the run repeatable.
- **Refresher on Bayes' rule:** for each possible explanation, multiply its prior (starting probability) by its likelihood (chance of producing the evidence), then divide by the total over all explanations.

This unit asks where those likelihoods come from. Three new ideas answer that:

| New term | Plain meaning |
| --- | --- |
| **Evidence-generating protocol** | The rule that decides what you get to see, in every case, including cases that did not happen this time |
| **Likelihood of what was actually revealed** | For each car location, the chance that the rule shows you exactly what you saw |
| **Answer sensitivity to stated assumptions** | How much the final number moves when you change the rule or the starting probabilities |

> [!question] Entry Prediction  
> Write down your answers before reading on.
>
> 1. What is the probability the car is behind door 2: $1/3$, $1/2$, $2/3$, or "cannot say"?
> 2. Would your answer change if door 3 had swung open by accident?

> [!check]- Answer & Why
>
> 1. **Cannot say yet.** The story never tells you why door 3 was the one opened.
> 2. **It can.** A host who deliberately avoids the car gives $2/3$. A door opened blindly, which happens to show a goat, gives $1/2$. Both assume the details spelled out below.
>
> The picture in front of you is identical in both cases. The process that produced it is different.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: run two hosts

| Step | **Host K** (knows where the car is) | **Host B** (opens blindly) |
| --- | --- | --- |
| Your door | Never opens it | Never opens it |
| Which other door | Always a goat door. If both are goats, flips a coin | Flips a coin between doors 2 and 3 |
| Can the car be shown? | No | Yes. We discard those games, since you saw a goat |
| Switch offered? | Always | Whenever a goat is shown |

Each column is a **protocol**. You can play either one with a die and a coin. Roll the die to hide the car (1–2 means door 1, 3–4 means door 2, 5–6 means door 3), then follow the column.

The script below does the same thing many times. `random.choice` picks one item from a list, with each item equally likely.

```python
import random

def one_game(host_knows):
    car = random.choice([1, 2, 3])
    allowed = [2, 3]            # you picked door 1
    if host_knows:
        if car == 2:
            allowed = [3]       # must avoid the car
        if car == 3:
            allowed = [2]       # must avoid the car
    opened = random.choice(allowed)
    return car, opened

def run(host_knows, games=100_000):
    kept = 0
    switch_wins = 0
    for _ in range(games):
        car, opened = one_game(host_knows)
        if opened == 3 and car != 3:   # you saw door 3, with a goat
            kept += 1
            if car == 2:
                switch_wins += 1
    print(host_knows, kept, switch_wins / kept)

random.seed(1)
run(True)
run(False)
```

> [!question] Predict before you run it  
> Each line prints the host type, the number of games kept, and the share of kept games where switching wins. Will the two shares match? Will the two kept counts match?

> [!check]- Answer & Why  
> Neither matches.
>
> - Host K (`True`) keeps about 50,000 games, with a share near $0.667$.
> - Host B (`False`) keeps about 33,000 games, with a share near $0.500$.
>
> Both hosts open door 3 in about half of all games. Host B reveals the car in about a third of those openings, and the filter throws them away. Every game thrown away this way had the car behind door 3.

#### Representational, worked example: count Host K

Use 600 games, a number that splits evenly at every step.

```mermaid
flowchart TD
    A["600 games: you pick door 1"] --> C1["Car behind 1: 200"]
    A --> C2["Car behind 2: 200"]
    A --> C3["Car behind 3: 200"]
    C1 -->|coin flip| O12["Host opens 2: 100"]
    C1 -->|coin flip| O13["Host opens 3: 100 (KEEP, staying wins)"]
    C2 -->|forced| O23["Host opens 3: 200 (KEEP, switching wins)"]
    C3 -->|forced| O32["Host opens 2: 200"]
```

1. **Split by car location: 200 each.** This is the prior, fixed before the host does anything.
2. **Apply the host's rule to each branch.** The rule needs the car's location, so each branch behaves differently.
3. **Keep only what you saw, "host opened door 3".** That leaves $100 + 200 = 300$ games.
4. **Recount.** Switching wins in $200$ of the $300$, so the probability is $2/3$.

The key is step 2. A car behind door 2 sends **all** its games to door 3. A car behind door 1 sends only **half** of them there.

#### Faded example: count Host B

> [!question] Fill the blanks
>
| Car behind | Games | Host opens door 3 | Of those, goat seen |
| --- | --- | --- | --- |
| 1 | 200 | 100 | ___ |
| 2 | 200 | ___ | ___ |
| 3 | 200 | ___ | ___ |
>
> Games kept: ___. Switching wins in ___ of them, so the probability is ___.

> [!check]- Answer & Why
>
| Car behind | Games | Host opens door 3 | Of those, goat seen |
| --- | --- | --- | --- |
| 1 | 200 | 100 | 100 |
| 2 | 200 | 100 | 100 |
| 3 | 200 | 100 | 0 |
>
> Games kept: $200$. Switching wins in $100$, so the probability is $1/2$.
>
> Host B's coin ignores the car. Doors 1 and 2 therefore send the same number of games into what you saw, and neither gains on the other.

#### Abstract: the invariant rule

Let $H_i$ mean "the car is behind door $i$". Let $E$ be **what was actually revealed, by this process**: "door 3 was opened and showed a goat."

$$
P(H_i \mid E) = \frac{P(H_i)\,P(E \mid H_i)}{\sum_j P(H_j)\,P(E \mid H_j)}
$$

The sum in the bottom runs over all three doors. Only the protocol can supply $P(E \mid H_i)$.

| Protocol | $P(E \mid H_1)$ | $P(E \mid H_2)$ | $P(E \mid H_3)$ | $P(H_2 \mid E)$ |
| --- | --- | --- | --- | --- |
| Host K | $1/2$ | $1$ | $0$ | $2/3$ |
| Host B | $1/2$ | $1/2$ | $0$ | $1/2$ |

For Host K:

$$
P(H_2 \mid E) = \frac{\frac13 \cdot 1}{\frac13 \cdot \frac12 + \frac13 \cdot 1 + \frac13 \cdot 0} = \frac{1/3}{1/2} = \frac23
$$

A row of likelihoods does not have to add to 1. Each entry answers a separate "if the car were here" question.

**Procedure:** write the protocol, write $E$ exactly, list the priors, find each likelihood, multiply, then divide by the total.

### First-Principles Mechanism & Misconceptions

#### Why the rule matters

Evidence shifts probability toward the explanations that were more likely to produce it. Under Host K, a car behind door 2 **forces** the opening of door 3, while a car behind door 1 produces it only half the time. So seeing door 3 opened favors door 2.

Under Host B, both surviving locations produce your observation equally often. The goat rules out door 3 and does nothing to separate doors 1 and 2.

#### Misconception 1: "Two closed doors remain, so it must be 50–50"

> [!question] Predict  
> With Host K there are 100 doors. You pick one. He opens 98 goat doors and leaves one other door closed. If your pick was the car, he chooses which door to leave closed at random, all equally. Is it 50–50?

> [!check]- Refute & Repair  
> **No.** Your first pick is right in $1$ game out of $100$. In the other $99$, Host K is forced to leave the car's door closed. Switching wins with probability $99/100$.
>
> **Repair:** two options get $1/2$ each only when something makes them equally likely. Counting the options is not enough.

The same error in the three-door game comes from filtering on the wrong event. "Door 3 has a goat" is true in 400 of Host K's 600 games. "Host K **opened** door 3" happens in only 300. The other 100 games have a goat behind door 3, but he opened door 2.

#### Misconception 2: "Only what was revealed matters, not how"

> [!question] Predict  
> Two friends watch different shows. Both see door 3 open on a goat. One show has Host K and the other Host B. Must the friends give door 2 the same probability?

> [!check]- Refute & Repair  
> **No.** The counts are $200/300$ for Host K and $100/200$ for Host B.
>
> **Repair:** condition on "I was shown this, by this rule". Assuming that the opened door has nothing to do with the car's location is exactly Host B's rule. The story has to justify that assumption.

#### Misconception 3: reading the condition backward

Host K's 600 games, as a two-way table:

|  | Opens 2 | Opens 3 | Total |
| --- | --- | --- | --- |
| Car behind 1 | 100 | 100 | 200 |
| Car behind 2 | 0 | **200** | 200 |
| Car behind 3 | 200 | 0 | 200 |
| Total | 300 | 300 | 600 |

The bold cell has two different shares:

- **Row share:** $P(\text{opens 3} \mid H_2) = 200/200 = 1$
- **Column share:** $P(H_2 \mid \text{opens 3}) = 200/300 = 2/3$

"If the car is at 2 he must open 3" does **not** mean "if he opens 3 the car must be at 2".

#### Misconception 4: forgetting the base rate

Suppose this studio puts the car behind door 1 half the time, and behind doors 2 and 3 a quarter each. The host follows rule K.

> [!question] Predict  
> Opening door 3 is twice as likely if the car is at 2 as if it is at 1. Is door 2 now twice as probable as door 1?

> [!check]- Refute & Repair  
> **No, they are equal.**
>
| Car | Prior | Likelihood | Product |
| --- | --- | --- | --- |
| 1 | $1/2$ | $1/2$ | $1/4$ |
| 2 | $1/4$ | $1$ | $1/4$ |
| 3 | $1/4$ | $0$ | $0$ |
>
> So $P(H_2 \mid E) = 1/2$. **Repair:** door 1's larger prior exactly offsets door 2's larger likelihood. You need both.

#### Sensitivity: change one assumption

Keep Host K, but drop the fair coin. When the car is behind door 1, he opens door 3 with probability $q$. Only one likelihood changes:

$$
P(H_2 \mid E) = \frac{\frac13 \cdot 1}{\frac13 \cdot q + \frac13 \cdot 1} = \frac{1}{1+q}
$$

| Host K's habit when both doors are goats | $q$ | $P(H_2 \mid E)$ |
| --- | --- | --- |
| Always opens door 2 | $0$ | $1$ |
| Fair coin | $1/2$ | $2/3$ |
| Always opens door 3 | $1$ | $1/2$ |

So "the host knows" is still not enough to get $2/3$.

Notice two different questions. **Across all games**, always switching wins $2/3$ of the time for every $q$, because it wins whenever your first pick was not the car. **Given that you saw door 3**, the answer is $1/(1+q)$.

#### Boundary conditions

- **The model applies** when the priors and the full protocol are stated, or openly assumed.
- **It has no single answer** when the protocol is unstated. Say so, then give the answer under each protocol you consider.
- **The model is wrong** if you observe something it says is impossible. If "Host K" ever reveals the car, he is not following rule K.

### Contrasting Cases

All cases show the same scene: door 3 open, goat visible, switch offered, equal priors.

| Case | How door 3 came to be open | $P(E \mid H_1), P(E \mid H_2), P(E \mid H_3)$ | Switch wins |
| --- | --- | --- | --- |
| A: careful host | Rule K with a fair coin | $1/2,\ 1,\ 0$ | $2/3$ |
| B: blind host | Coin flip between doors 2 and 3 | $1/2,\ 1/2,\ 0$ | $1/2$ |
| C: trickster | Opens a goat door and offers a switch **only if you picked the car** (coin flip between goats) | $1/2,\ 0,\ 0$ | $0$ |
| Non-example | "A door opened and there was a goat." | Cannot be filled in | No single number |

In case C, the **offer itself** is evidence. You only receive it when your first pick is right. The non-example is an incomplete problem, and calling it 50–50 would quietly add an assumption.

### Exit Check (Unassisted Production)

Close the material above. Use paper.

> [!question] 1. Mechanism recall  
> Backstage, you hear the producer tell the host where the car is and say, "Never show it." You pick door 1. She opens door 3, shows a goat, and offers a switch.
>
> Write a knowing-host protocol and a blind-host protocol. Compute both probabilities for door 2. Which does the story support, and what are you still assuming?

> [!check]- Answer & Why
>
> - **Knowing:** never opens your door or the car, flips a coin between two goats, always offers. Likelihoods are $1/2, 1, 0$, so door 2 gets $2/3$.
> - **Blind:** flips a coin between doors 2 and 3, and games showing the car are discarded. Likelihoods are $1/2, 1/2, 0$, so door 2 gets $1/2$.
>
> The story supports the **knowing** protocol, because she has the information and an instruction to use it. You are still assuming equal priors, a fair coin between goats, that she never opens your door, and that she offers the switch whatever you picked.

> [!question] 2. Discrimination  
> A host never shows the car or your door. When both other doors hide goats, she opens door 3 with probability $3/4$. You see door 3 open. What is the probability for door 2?

> [!check]- Answer & Why  
> The likelihoods are $3/4, 1, 0$.
>
> $$
> P(H_2 \mid E) = \frac{1}{1 + 3/4} = \frac47
> $$
>
> Check by counting 600 games: door 3 is opened $150$ times with the car at 1 and $200$ times with the car at 2, giving $200/350 = 4/7$. Her preference for door 3 makes seeing it opened weaker evidence for door 2 than with a fair coin.

> [!question] 3. Novel transfer  
> A bag holds three cards: red/red, red/white, and white/white (front/back). One card is drawn, each equally likely. You see one red face. Find the probability the other face is red when:
>
> - (a) the face shown was chosen by coin flip;
> - (b) a friend looks at both faces and shows red whenever the card has any red.

> [!check]- Answer & Why  
> "Other face is red" means the card is red/red.
>
| Protocol | Likelihood of seeing red: RR, RW, WW | $P(\text{RR} \mid \text{red seen})$ |
| --- | --- | --- |
| (a) coin flip | $1,\ 1/2,\ 0$ | $2/3$ |
| (b) friend prefers red | $1,\ 1,\ 0$ | $1/2$ |
>
> Here the blind process gives $2/3$ and the knowing one gives $1/2$, the reverse of cases A and B. Do not memorize "knowing means $2/3$". Compute the likelihoods.

> [!question] 4. Spiral link: filter, then recount  
> Here is a log of 12 games with a Host K. Each entry is (car door, opened door).
>
> (2,3) (1,2) (3,2) (2,3) (1,3) (3,2) (3,2) (2,3) (1,2) (3,2) (1,3) (2,3)
>
> You see door 3 opened. Find the share of matching games where switching wins. Then find what you get if you wrongly keep every game where door 3 hides a goat.

> [!check]- Answer & Why
>
> - **Correct filter, opened = 3:** six games, of which four have the car at 2. The share is $4/6 = 2/3$.
> - **Wrong filter, car ≠ 3:** eight games, of which four have the car at 2. The share is $4/8 = 1/2$.
>
> The wrong filter lets in two games where the host opened door 2. You did not see those happen.

> [!question] 5. Spiral link: assumptions and counterexamples  
> Claim: "Whenever a host who knows the car's location opens a goat door, the other closed door has probability $2/3$." Disprove it, then repair it.

> [!check]- Answer & Why  
> **One counterexample is enough.** A knowing host who opens door 3 whenever he is allowed to gives $1/2$ when you see door 3. The trickster in case C gives $0$.
>
> **Repaired claim:** *if* the car is equally likely behind all three doors, and the host never opens your door or the car, picks evenly between two goats, and always offers the switch, *then* the other closed door has probability $2/3$.
>
> Running the script supports this for the rule you coded. The counting argument shows why it must hold under those assumptions.

### Retention Anchors

**Primitives**

- **Protocol:** the rule that produces what you see.
- **Likelihood of the reveal:** $P(\text{I am shown exactly this} \mid \text{hypothesis})$.
- **Sensitivity:** change an assumption and recompute.

**Causal links**

- Car location + host rule → which door opens
- Unequal likelihoods of that opening → probability shifts between the closed doors
- Prior × likelihood, divided by the total → posterior
- Missing protocol → missing likelihoods → no single answer

**Refuted**

- "Two doors means 50–50." Options need not be equally likely.
- "Only what was revealed matters." How it was revealed sets the likelihoods.
- "He must open 3 if the car is at 2, so 3 opening means the car is at 2." This reverses the condition.
- "The larger likelihood wins." The prior counts too.

**Carry forward:** under Host K, learning which door opened changed the probability for door 2 from $1/3$ to $2/3$. The next unit asks directly: does knowing B change A?
