## Parts, Links, and What a System Does

### Advance Organizer

In 1892 the French neurologist Jules Dejerine reported on a man who had had a stroke (a loss of blood supply that damages part of the brain). The man could still write, but he **could no longer read by sight, not even what he had just written**.

How can someone write a sentence and be unable to read it back? By the end of this unit you will have a way to think about it.

This course aims to help you judge claims such as "Scientists find the brain's memory spot." The first step is knowing what it can mean to say that one part "does" something.

| Where you are | Question it answers |
| --- | --- |
| **This unit** | How do parts and the links between them produce what a whole does? |
| Next unit | What changes when there is more than one way through? |
| Later | How do brains do this, and how can claims about them be tested? |

> [!question] Entry Prediction  
> A café has three workers. **Ana** takes orders and writes each one on a paper ticket. **Ben** makes drinks from the tickets. **Cruz** takes each finished cup to the right customer.
>
> Today all three are present and skilled, but no ticket ever gets to Ben. There is no other way for him to learn an order, and he does not guess.
>
> Of the next 10 customers, how many get the drink they ordered: about 10, about 7, or 0? Pick one and say why.

> [!check]- Answer & Why  
> **0.** Ana can take all 10 orders and Ben can make any drink, but nothing carries the orders from her to him.
>
> "About 7" is tempting because two of the three workers seem unaffected. That treats the café's work as three separate shares that add up. It is really a chain of steps that depend on each other.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete café

These are the rules for this café. Each worker does only their own job, nobody fills in for anyone, and information travels only as shown.

| Worker | Receives | Does | Passes on |
| --- | --- | --- | --- |
| Ana | Spoken order | Records it | Ticket |
| Ben | Ticket | Makes the drink | Cup with a name on it |
| Cruz | Named cup | Finds the customer | Drink |

#### Step 2: The same café as a picture

```mermaid
flowchart LR
    S["Customer orders"] -->|spoken order| A["Ana: records"]
    A -->|ticket| B["Ben: makes drink"]
    B -->|named cup| C["Cruz: delivers"]
    C -->|drink| E["Customer is served"]
```

Three words describe this picture:

- A **component** (also called a **node**) is one of the parts: Ana, Ben, or Cruz.
- A **connection** (also called a **link**) is a way one part affects another or passes something to it: the ticket, or the named cup.
- A **system** is a set of components and connections that work together.

#### Step 3: Worked example

**Question:** Ben still makes every drink, but the hand-off from Ben to Cruz is removed. What happens?

| Reasoning step | Result | Why take this step |
| --- | --- | --- |
| 1. Name the job of the whole | Right drink reaches right customer | "It breaks" means nothing until you say what "it" does |
| 2. Mark the one change | Ben → Cruz link is gone | Change one thing so you can follow its effect |
| 3. Trace from the start: Ana | Gets the order, writes the ticket | Nothing she needs has changed |
| 4. Trace on: Ben | Gets the ticket, makes the drink | Nothing he needs has changed |
| 5. Trace on: Cruz | Gets no cup | Her only supply came through the removed link |
| 6. State the outcome | Drinks are made, but none are delivered | The job of the whole fails |

Notice that "coffee is being made" and "no customer gets coffee" are both true. Watching only Ben would tell you the café is fine.

#### Step 4: Your turn, with some support

> [!question] Faded Example  
> Several customers are waiting, each for a different drink. Ben still hands cups to Cruz, but **the names are no longer written on them**.
>
> 1. Job of the whole: right drink reaches right customer.
> 2. One change: the Ben → Cruz link no longer carries the name.
> 3. What do Ana and Ben do? ______
> 4. What does Cruz receive, and what is she missing? ______
> 5. What happens to the job of the whole? ______

> [!check]- Answer & Why  
> 3. Ana and Ben work as before, because everything they need still reaches them.  
> 4. Cruz receives correct drinks but cannot tell whose is whose.  
> 5. The job fails, apart from lucky guesses.
>
> A link does not have to vanish to cause trouble. **What it carries** matters too.

#### Step 5: The general rule

The café's **function** is what the whole gets done: getting the right drink to the right person. No worker does that alone. The function **emerges from interaction**, meaning it comes from the parts working *together* through their links.

> **Rule:** What a system does depends on what its parts can do **and** how they are connected. To predict the effect of a change, trace it along the links.

### First-Principles Mechanism & Misconceptions

#### Why the rule holds

A part can only work with what reaches it. Remove a part or a link, and everything that relied on it further along the arrows goes without. That is why a small change in one place can show up as a failure somewhere else.

The rule does **not** say that parts are unimportant. If Ben forgets how to make coffee, the café fails however good the links are.

It also has a limit: your prediction is only as good as your picture. If there were a second way for orders to reach Ben, the answer to the Entry Prediction could change.

#### Misconception 1: "List the parts and their jobs, and you have explained the whole"

**Predict.** A café employs an order-taker, a drink-maker and a money-handler. The money-handler leaves. Do customers still get drinks? Commit to yes, no, or can't tell.

**Refute.** You can't tell. Compare two cafés with those same jobs, where Ana handles both the order-taking or the money.

```mermaid
flowchart TB
    subgraph P["Café 1: order and pay at the front"]
        direction LR
        P1["Customer"] --> P2["Ana: takes money and writes ticket"]
        P2 -->|ticket| P3["Ben: makes drink"]
        P3 --> P4["Cruz: delivers"]
    end
    subgraph Q["Café 2: order at the bar, pay at the exit"]
        direction LR
        Q1["Customer"] -->|order| Q2["Ben: makes drink"]
        Q2 --> Q3["Cruz: delivers"]
        Q3 --> Q4["Ana: takes money"]
    end
```

Remove Ana. In Café 1 no drinks arrive. In Café 2 drinks arrive as usual, but nobody collects the money.

**Repair.** List the parts **and** who passes what to whom.

#### Misconception 2: "If removing a part stops something, that part does that thing"

**Predict.** In Café 1, Ana goes home and drinks stop. Was Ana the drink-maker?

**Refute.** She never made a single drink. Ben did, and Ben is still there with nothing to work from.

**Repair.** "Removing Ana stops the drinks" shows that drinks **depend on** Ana in this arrangement. It does not show that she produces them by herself.

#### Back to the man who could write but not read

The same thinking applies to brains, where different areas have to pass information to one another. Dejerine examined the man's brain after his death and argued that the damage had **cut the route** from seeing to knowledge of words.

```mermaid
flowchart LR
    V["Areas that handle sight"] --x|"route cut by damage"| W["Areas that handle word knowledge"]
    T["His own thoughts, or dictation"] --> W
    W --> H["Areas that guide the writing hand"]
```

This is a much simplified sketch. It shows why writing could survive: that path did not need the cut link. Reading did. The man had lost the right half of his view but could still see with the left half, so this was not simple blindness.

Later research shows that damage to a particular patch of the brain, low down and toward the back on the left, can also cause a very similar reading problem. So a lost ability can come from damage to a **part** or to a **link**. The symptom alone may not tell you which. Either way, reading relies on several areas working together, not on one self-contained "reading box."

### Contrasting Cases

| Case | What changes | What happens | What it teaches |
| --- | --- | --- | --- |
| Café 1 | Remove Ana | No drinks | Later steps depended on her |
| Café 2 | Remove Ana | Drinks, but no payment | Same worker, different arrangement, different result |
| Café 1 | Remove only the tickets | No ordered drinks | Every worker can be fine while the whole fails |
| **Non-example:** jar of 20 coins | Remove 1 coin | 19 coins remain | No coin passes anything to another, so the total is simple adding up |

The coin jar is where listing the parts *is* enough. The café is where it is not.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Explain the mechanism  
> How can a whole system fail when every one of its parts is still working?

> [!check]- Answer & Why  
> A part can only work with what reaches it. If a needed link is cut, a perfectly good part gets nothing to act on, and the steps after it go without too. The function depended on the parts **interacting**.

> [!question] 2. Tell them apart  
> Which one has a function that depends on how its parts are linked?  
> (a) A box of 12 pencils.  
> (b) A line of people passing buckets of water from a tap to a garden.

> [!check]- Answer & Why  
> **(b).** Water reaches the garden only if each person receives a bucket and passes it on. Move one person out of reach and the delivery stops. In (a), removing a pencil leaves 11 pencils, and no other pencil is affected.

> [!question] 3. Judge a new headline  
> This headline is invented: *"Brain's song-naming centre found: people with damage to this spot can't name familiar tunes."*  
> What does the finding support, what does it not support, and what would you want to know?

> [!check]- Answer & Why  
> **Supports:** naming tunes depends in some way on that spot.
>
> **Does not support:** that the spot names tunes all by itself. It could be one component in a chain, or it could hold a link between components.
>
> **Worth knowing:** Can these people still hear the tune? Do they recognise it as familiar? Can they name other things, such as pictures? The answers help show which step or hand-off is failing.

> [!question] 4. Link to your own experience  
> This is the first unit, so the link is to everyday forgetting. You meet someone, and the next day you cannot say their name. A friend says, "Your name part is faulty." Give a better analysis.

> [!check]- Answer & Why  
> Saying a name later takes several steps: catching it when spoken, keeping it, connecting it to the face, and getting it out when you see that face. Trouble at any step or hand-off could give the same result. Perhaps the room was noisy and you never caught the name. One failure does not show that a single "name part" exists or is faulty.

### Retention Anchors

**Primitives**

- **Component (node):** a part.
- **Connection (link):** how one part passes something to, or affects, another.
- **Function:** what the whole gets done, emerging from parts interacting.

**Causal edges**

- Change a part or link → whatever relies on it further along is affected.
- Same parts, different links → possibly a different result from the same removal.
- To predict: name the job → make one change → trace the links → state the outcome.

**Refuted misconceptions**

- ✗ "A list of parts explains the whole." ✓ You also need the links.
- ✗ "Removing X stops Y, so X does Y." ✓ Y depends on X; X may only supply or connect.
- ✗ "One brain area is a self-contained box for one ability." ✓ Abilities such as reading rely on areas working together.
