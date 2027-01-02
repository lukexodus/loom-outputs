## Chapter 7 Synthesis: Dopamine Beyond Pleasure

**Chapter thesis:** Dopamine helps drive pursuit and learning. What it does depends on where it acts, on which receptor, and in what context.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    CUE["Cue and context"] --> ACT["Action or pursuit"]
    ACT --> SYN["Cortex-to-striatum synapses recently active"]
    ACT --> OUT["Outcome"]
    OUT --> LIKE["Liking: pleasure reaction"]
    OUT --> ERR["Prediction error: received minus expected"]
    CUE --> EXP["Expectation"]
    EXP --> ERR
    ERR --> DA["Dopamine change: burst, dip, or little change"]
    DA --> REC["Effect depends on place, receptor, context"]
    REC --> GATE["Gate: recent activity plus dopamine change"]
    SYN --> GATE
    GATE --> PLAS["Connection strength adjusts"]
    PLAS --> NEXT["Chance of repeating the action changes"]
    NEXT -->|"much repetition"| HAB["Habit: less tied to current outcome value"]
    DA --> WANT["Wanting: stronger or weaker pursuit"]
    WANT --> ACT
    ERR -->|"updates"| EXP
    DA -.->|"not required for"| LIKE
```

The map is a teaching simplification. "Dopamine change" stands for activity in particular neurons and targets, not one brain-wide level.

### Side-by-Side Discrimination Table

| A vs B | Use A when asking | Use B when asking | Test that separates them | Failure mode |
| --- | --- | --- | --- | --- |
| **Wanting vs Liking** | How hard is it pursued? | How is it received once there? | Measure effort and pleasure reaction separately | "Works harder, so enjoys it more" |
| **Reward vs Prediction error** | What was received? | How did it differ from expectation? | Give the same reward when expected and when unexpected | "Bigger reward, always bigger burst" |
| **Behaviour now vs Plasticity** | What is the circuit doing at this moment? | What will it do differently later? | Check again on a later occasion | Treating every change in behaviour as learning |
| **Goal-directed action vs Habit** | Is the action guided by the outcome's current value? | Is it triggered by the cue with less regard to that value? | Reduce the outcome's value, then test before new outcomes are delivered | "Repeated often, so it must be a habit" |
| **Chemical vs Receptor effect** | What was released? | What will the target cell do? | Identify the receptor, place, and context | "One chemical, one emotion" |
| **BOLD signal vs Dopamine measurement** | Where did blood-oxygen signals change? | Did dopamine release or signaling change? | Ask which method recorded what | "The area lit up, so dopamine flooded it" |
| **Unsupported vs False** | Was the mechanism left unmeasured? | Is there evidence against it? | Look for a direct test | "They never measured it, so it is wrong" |

### Interleaved Practice Set

> [!question] 1. The juice lever  
> A rat presses a lever for juice. In a simple learning model, the juice is worth 10 units, the starting expectation is 0, and the learning fraction is 0.5.
>
> a) Find the error on trials 1, 2, and 3, and the expectation after trial 3.  
> b) On trial 4 the juice is left out. Find the error and the new expectation.  
> c) Suppose that, instead, the rat trains for months, then drinks juice until full, and still presses in a test where no juice is delivered. What does this suggest?

> [!check]- Answer & Why  
> **a)**
>
| Trial | Expected | Received | Error | New expectation |
| --- | --- | --- | --- | --- |
| 1 | 0 | 10 | +10 | 5 |
| 2 | 5 | 10 | +5 | 7.5 |
| 3 | 7.5 | 10 | +2.5 | 8.75 |
>
> The reward stays the same while the surprise shrinks.
>
> **b)** $0 - 8.75 = -8.75$. New expectation: $8.75 + 0.5 \times (-8.75) = 4.375$. The model predicts a dip.
>
> **c)** It suggests a habit: the cue drives pressing with less dependence on what juice is worth right now. It does not show that the full rat still likes or wants the juice much. Those need their own measures.

> [!question] 2. Two labs, one headline  
> Lab A raises dopamine signaling in mice. They work harder for sweet pellets, but their facial reactions to sweetness do not change. The headline reads "Food now more pleasurable." Lab B applies dopamine at a different site, on cells with a different receptor, sees the opposite effect on cell activity, and says Lab A must be wrong. Judge both claims.

> [!check]- Answer & Why  
> **Headline:** not supported. Pursuit (wanting) rose, while the measured pleasure reaction (liking) did not.
>
> **Lab B:** its result does not overturn Lab A's. The same chemical can have different, even opposite, effects at another place or receptor. Lab B also measured cell activity, while Lab A measured behaviour.
>
> **Ask:** Where did it act? On which receptor? In what context?

> [!question] 3. The silent "hit"  
> Your phone chimes and a routine message appears, just as you expected. A friend says: "No surprise means no dopamine burst at the message, so you can't enjoy it. And a brain scan lit up at the chime, which proves a dopamine hit." What is right, and what is wrong?

> [!check]- Answer & Why
>
> - **Partly reasonable:** if the chime reliably predicts the message, the model expects little error at the message. A burst can occur at the chime instead, if the chime itself signals something better than was expected a moment earlier.
> - **Wrong:** little or no burst does not mean no liking.
> - **Wrong:** a BOLD scan measures neither dopamine nor neuron firing directly.
> - **Still open:** what your dopamine neurons actually did. Nobody recorded them.
>
> A chime followed by no message should give a negative error. A much better message than usual should give a positive one.

> [!question] 4. The two-week break  
> People removed a game app for two weeks. Afterward they reported opening it less and feeling better. A blog concludes: "One day off resets your dopamine, so games feel fun again." Audit the claim.

> [!check]- Answer & Why
>
> - **Supported, within limits:** reported use and mood changed over two weeks. Without a comparison group, even the break's role is uncertain.
> - **Not supported:** a one-day effect, because one day was not tested.
> - **Not measured:** dopamine, so "reset" is an untested mechanism. Unmeasured is not the same as false, but it cannot be presented as shown.
> - **Not established:** that games feel more fun. Opening an app less is about pursuit or habit, and feeling better overall is not a rating of liking the game.
> - **Other explanations:** fewer cues, a broken routine, more sleep, or expecting to feel better.

### Novel Transfer Challenge

> [!question] The mystery chest  
> A language app adds a chest after each lesson. It holds 10 gems with probability 1/4 and nothing otherwise. After the change, learners start more lessons, but their ratings of how much they enjoy receiving gems stay the same. The company says: "Our chests flood the brain with dopamine and increase joy."
>
> 1. Once a learner's expectation settles near the average, what are the errors for a full and an empty chest?
> 2. Why might the chests keep teaching even after many lessons?
> 3. Which parts of the company's claim are supported?
> 4. Design a test for whether lesson-starting has become a habit.

> [!check]- Answer & Why  
> **1.** Expected value: $0.25 \times 10 + 0.75 \times 0 = 2.5$. Full chest: $10 - 2.5 = +7.5$. Empty chest: $0 - 2.5 = -2.5$. Across many chests the errors average to zero: $0.25(7.5) + 0.75(-2.5) = 0$.
>
> **2.** Every outcome differs from 2.5, so each chest still produces a positive or negative error. An average error of zero does not mean each error is zero. In the simple learning rule, expectation keeps moving around the average.
>
> **3.** More lesson-starting supports increased pursuit, provided a fair comparison rules out other changes. Unchanged ratings do not support increased joy from gems. The dopamine "flood" was not measured. Prediction error offers a plausible explanation, not a demonstrated one.
>
> **4.** Make gems worthless for one randomly chosen group (for example, nothing can be bought with them), tell them so, and compare lesson-starting with a group whose gems keep their value. Test **before** they experience many new chests.
>
> - A clear drop suggests the action is still guided by gem value.
> - Little change is consistent with habit, but first rule out other reasons to continue, such as wanting to learn the language or protecting a streak.
>
> Simply removing the chests and seeing a few more lessons would not settle it, because expectations may not have updated yet.
