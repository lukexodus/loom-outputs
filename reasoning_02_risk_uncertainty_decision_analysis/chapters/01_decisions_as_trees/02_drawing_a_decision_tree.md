## Drawing a Decision Tree

### Advance Organizer

**Goal:** Turn a plain paragraph into a picture that shows every way the story can go.

**Refresher from ch01.it01:** A *choice* is something you control, a *chance event* is something you do not control, and a *consequence* is what you end up with.

**When to use this:** Use it whenever a plan, bet or memo asks you to act before you know what will happen.

Start with a small case. You are leaving home. You can take an umbrella or leave it, and then it rains or it does not.

```mermaid
flowchart LR
  D["Umbrella?"]
  D -->|"Take it"| C1(("Rain?"))
  D -->|"Leave it"| C2(("Rain?"))
  C1 -->|"Yes"| L1(["Dry, carried umbrella"])
  C1 -->|"No"| L2(["Dry, carried it for nothing"])
  C2 -->|"Yes"| L3(["Wet"])
  C2 -->|"No"| L4(["Dry, hands free"])
```

This picture is a **decision tree**, read from left to right.

| Term | Meaning | How it is drawn here |
| --- | --- | --- |
| **Node** | A point where the story splits, starting with the leftmost one (the *root*) | A box or circle |
| **Decision node** | A split where *you* pick | Box |
| **Chance node** | A split where you do *not* pick | Circle |
| **Branch** | One line leaving a node | Labeled arrow |
| **Leaf** | An end point, holding a consequence | Rounded shape |
| **Path to a leaf** | All the branches from the root to one leaf, which make one complete story | "Leave it, then rain, then wet" |

The rule that takes the most care is this: **the branches leaving a chance node must cover every case exactly once.** A case that fits no branch is a *gap*. A case that fits two branches is an *overlap*.

> [!question] Entry Prediction  
> You can book a stall at Saturday's outdoor market, paying the fee up front, or stay home. A friend draws a chance node after "Book" with two branches: **"Sunny day"** and **"Heavy rain"**.
>
> 1. Describe one Saturday that fits neither branch.
> 2. Describe one Saturday that could fit both.
> 3. Before opening the answer, note how sure you are that you could repair the branches: very, somewhat or not.

> [!check]- Answer & Why  
> **Neither:** a cloudy, dry day. **Both:** a sunny morning followed by a downpour in the afternoon.
>
> **Repair:** split on one clear question, "Is there heavy rain at any time while the market is open?", with branches **Yes** and **No**. Every Saturday on which the market runs gets exactly one answer. If the organizer can cancel, ask first, "Does the market run?"
>
> **Why it matters:** two branches can sound like opposites without being opposites. If you felt very sure, still test your repair against awkward days. Feeling sure is not a test.

### Conceptual Why + Worked Example

#### The paragraph

> Before storm season, a clinic manager must decide whether to buy a backup generator. The town's power sometimes fails. Vaccines in the clinic's fridge stay safe for up to 4 hours without power and spoil after that. A generator usually works when needed, but not always.

This is a simplified teaching story. We read "4 hours" as 4 hours in a row.

#### Step 1: Sort the sentences

- **Do:** The choice is to buy or not buy. The chance events are how long the power cuts last and whether the generator works. The consequences are whether the vaccines survive and whether money was spent.
- **Why:** Each kind of item has its own place in the tree. Choices and chances become splits, and consequences go on leaves.

#### Step 2: Put the splits in time order

- **Do:** Buy first, then live through the season, then see whether the generator copes.
- **Why:** You must decide before knowing the weather. Drawing the weather first would suggest you can wait and see.

#### Step 3: Draw the decision node

- **Do:** Draw two branches, **Buy** and **Do not buy**.
- **Why:** "Do not buy" is a real option with its own consequences, so it gets a branch.

#### Step 4: Cut the chance branches cleanly

- **Tempting version:** "No cut", "short cut", "long cut".
- **Problem:** One season can have both a short cut and a long cut. That is an overlap.
- **Do:** Ask about the **longest** cut of the season: is it more than 4 hours?
- **Why:** A season has only one longest length. "No cuts at all" belongs under "4 hours or less, or none".

#### Step 5: Add the generator where it matters

- **Do:** After a long cut on the **Buy** side, split into "generator protects the fridge every time" and "at least once it does not". "Protects" means the fridge never goes more than 4 hours without power.
- **Why:** The second branch catches every reason for failure: no start, empty tank, a stall, or something nobody has thought of. The generator does not appear on the "Do not buy" side because there is none.

#### Step 6: Finish each path with a leaf

```mermaid
flowchart LR
  D["Buy a generator?"]
  D -->|"Buy"| C1(("Longest cut?"))
  D -->|"Do not buy"| C2(("Longest cut?"))
  C1 -->|"4 hours or less, or none"| L1(["Vaccines safe, money spent"])
  C1 -->|"More than 4 hours"| C3(("Fridge protected?"))
  C3 -->|"Every time"| L2(["Vaccines safe, money spent"])
  C3 -->|"At least once not"| L3(["Vaccines spoil, money spent"])
  C2 -->|"4 hours or less, or none"| L4(["Vaccines safe, nothing spent"])
  C2 -->|"More than 4 hours"| L5(["Vaccines spoil, nothing spent"])
```

There are **five leaves, so there are five paths**. Two leaves read the same ("safe, money spent"), but they are reached by different stories, so keep both.

#### Step 7: Attack your own branches

Invent awkward cases. Each must fit **exactly one** branch at every chance node it reaches.

| Awkward case | Where it goes | Branches that fit |
| --- | --- | --- |
| No cuts all season | 4 hours or less, or none | 1 |
| One cut of exactly 4 hours | 4 hours or less, or none | 1 |
| A 1-hour cut and a 10-hour cut | More than 4 hours | 1 |
| Generator runs out of fuel 6 hours before power returns | At least once not | 1 |

#### "The unlikely case is too small to draw"

This is a mistake. Suppose you leave off "At least once not" because generators usually work. The tree now says that buying a generator *guarantees* safe vaccines. Nobody claimed that, but your picture does.

A rare branch may lead to the worst leaf. Draw it, and write "rare" beside it if you have good reason to. **Rare and impossible are different things.**

### Faded Example

> A letter invites you to put **all your savings** into one cargo voyage. "If the ship is in port on the payout date with a full cargo, you receive double your money. If it is in port with at least half a cargo but not a full one, you receive your money back." The small print adds: "If the ship is lost, investors receive nothing."

```mermaid
flowchart LR
  D["Invest all savings?"]
  D -->|"Decline"| L0(["Savings unchanged"])
  D -->|"Invest"| C1(("In port on payout date?"))
  C1 -->|"Yes"| C2(("Cargo?"))
  C1 -->|"No"| C3(("Why not?"))
  C2 -->|"Full"| L1(["Money doubles"])
  C2 -->|"At least half, not full"| L2(["Money returned"])
  C2 -->|"BLANK A"| L3(["BLANK B"])
  C3 -->|"Ship is lost"| L4(["BLANK C"])
  C3 -->|"BLANK D"| L5(["BLANK E"])
```

> [!question] Fill blanks A to E  
> Use only what the letter says. If it does not give a consequence, say so.

> [!check]- Answer & Why
>
> - **A:** Less than half a cargo, including an empty ship. *Why:* the two named cargo branches leave this gap.
> - **B:** Not stated. *Why:* inventing "you lose half" would add a promise the letter never made.
> - **C:** All savings lost.
> - **D:** Any other reason, with the ship not lost (delayed, held by officials and so on). *Why:* "not in port" includes more than sinking.
> - **E:** Not stated.
>
> **What the tree reveals:** the letter leads with two comfortable results. Your tree has five paths after "Invest": one doubles your money, one returns it, one loses everything and two are unexplained.
>
> However well other investors do as a group, **you travel exactly one path**. If yours ends with all savings lost, you have nothing left to invest next time. That leaf has to be on the page.

### Boundary Conditions & Failure Modes

| What goes wrong | Example | Repair |
| --- | --- | --- |
| **Two things can happen together** | "Rain" and "Supplier is late" drawn as sister branches | Use two chance nodes, one after the other |
| **A measured amount has fuzzy edges** | "Under 5 days late" and "over 5 days late" omit exactly 5 | Write "5 days or fewer" and "more than 5 days" |
| **The catch-all hides big differences** | "Anything else" contains both a short delay and total loss | Split it, because the consequences differ |
| **The tree grows too large** | "Drizzle" and "cloudy" lead to identical later splits and consequences | Merge them into one wider branch, such as "no heavy rain" |
| **You get to choose again later** | After seeing early sales, you may order more stock | Add a second decision node *after* that chance result |

Merging is safe when the cases stay inside a branch. Deleting removes them from the tree.

An "anything else" branch closes a gap, but it does not tell you what that case would do. Label its leaf **"unknown"** when that is the truth. Also write your assumptions under the tree, such as "the fridge itself does not break". An assumption that could easily be false deserves its own branch.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Draw the tree unaided  
> "A baker can accept or decline a large wedding cake order due Saturday. If she accepts, she buys $400 of ingredients today. The couple will pay on delivery, although customers sometimes pay late."
>
> Draw the full tree. Then test it with at least three awkward cases.

> [!check]- Answer & Why  
> One sound tree:
>
> - **Decline** → no order, $400 not spent
> - **Accept** → chance: *What happens by Saturday?*
>   - Couple cancels before delivery → $400 spent, refund or payment not stated
>   - Couple does not cancel, but cake is not delivered → $400 spent, rest not stated
>   - Cake is delivered → chance: *What has been paid within 3 months?*
>     - Full price, all by delivery day → paid on time
>     - Full price, completed after delivery day → paid late
>     - Some, but less than full price → partly unpaid
>     - Nothing → cake and ingredients gone, no payment
>
> **Why:** the paragraph mentions only paying on time or late, which leaves out cancellation, failed delivery and non-payment. The 3-month cut-off is an added assumption. Without some cut-off, "late" and "never" cannot be told apart.
>
> **Awkward cases:** payment in advance counts as "all by delivery day". Half on Saturday and half a week later counts as "completed after". A dropped cake with no cancellation counts as "not delivered".
>
> Your wording may differ. It passes if every case you can invent has exactly one path.

> [!question] Problem 2: Repair someone else's tree  
> A team is updating software on many office computers. A colleague's memo draws one chance node with three branches:
>
> 1. "Update installs cleanly"
> 2. "Update fails and is undone"
> 3. "Some users report slowness"
>
> Find one overlap and one gap, then redraw.

> [!check]- Answer & Why  
> **Overlap:** the update can install cleanly *and* users can report slowness.
>
> **Gap:** the update can fail and the attempt to undo it can fail too.
>
> **Redraw:**
>
> - Chance: *Does every computer install the update?*
>   - **Yes** → chance: *Any reports of slowness?* Yes / No
>   - **No** → chance: *Is every failed computer restored?*
>     - **Yes** → chance: *Any reports of slowness?* Yes / No
>     - **No** → chance: *Any reports of slowness?* Yes / No
>
> **Why:** installation, restoring and slowness are separate questions. Giving each its own node lets them happen together without overlap. This tree has six paths.
>
> "Many computers" also matters. "Installs" and "fails" can both be true on different machines, so the branches must say **every** computer or **not every** computer.

### Retention Anchors

**Decision triggers**

- A paragraph says "we could..." → look for a decision node.
- It says "might", "may" or "usually" → look for a chance node.
- It names only two or three possible results → ask, "What else could happen?"

**Invariants** (things that must always be true)

- Every case fits exactly one branch at each chance node.
- Every path ends in a leaf, even if the leaf says "not stated" or "unknown".
- Splits run in the order you would live through them.

**Error traps**

- **"It's unlikely, so leave it off."** Your tree then treats it as impossible.
- **"These sound like opposites."** Test a mixed case and an in-between case.
- **"I'm sure the list is complete."** Try to break it before trusting it.
