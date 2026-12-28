## FMEA: Fail It on Paper First

### Advance Organizer

**Goal.** Take a process you have never seen, list how it could go wrong before it does, decide which risks to act on first, and assign actions that prevent them.

**What you bring**

- From *Fixes That Hold*: changing a process so a mistake cannot happen (**mistake-proofing**) is stronger than reminding people to be careful.
- From *Typical, Spread and How Often*: how often something happens is a long-run fraction, the number of times it happened divided by the number of tries.

**When this applies.** Use it when a process is new or about to change, and there is still time to alter it before anyone is harmed.

> [!question] Entry Prediction  
> A meal-box kitchen opens on Monday. Nothing has gone wrong yet. The team lists four things that could, and gives each three marks from 1 to 10, where **higher is always worse**.
>
| What could go wrong | How bad | How often | How easily it slips past |
| --- | --- | --- | --- |
| Wrong allergy label, so a customer with a peanut allergy eats peanut | 10 | 2 | 7 |
| Lid not sealed, sauce leaks | 4 | 7 | 8 |
| Cutlery left out | 3 | 6 | 8 |
| Delivery address wrong | 5 | 3 | 4 |
>
> The team multiplies the three marks and works down from the biggest result. Where does the allergy label land? Would you accept that order?

> [!check]- Answer & Why  
> The results are leak 224, cutlery 144, **allergy label 140**, address 60. Multiplying puts a possibly fatal mistake below a forgotten fork.
>
> This happens because a low "how often" mark shrinks the product, however terrible the outcome is. You should not accept this order. Notice also that the team can see the problem *before the first box leaves*, while changing the process is still cheap and nobody has been hurt.

### Conceptual Why + Worked Example

#### Why work on paper first

In *One Wrong Label, Five Price Tags*, the same mistake cost more the farther it travelled from where it was made. The cheapest point of all is before it is ever made.

What the kitchen team is doing is called **Failure Mode and Effects Analysis (FMEA)**. It is a table you fill in while the design can still change. An FMEA completed only after a failure has lost its main purpose.

#### Three words for one chain

| Term | Plain meaning | Kitchen example |
| --- | --- | --- |
| **Failure mode** | The way a step fails to do its job | Box gets the wrong label |
| **Effect** | What that does to the customer or a later step | Allergic customer eats peanut |
| **Cause** | The condition that produces the failure mode | Loose labels for all dishes share one table |

A **current control** is any check or barrier that already exists, such as a packer glancing at the label.

```mermaid
flowchart LR
    C["Cause: loose labels for all dishes on one table"] -->|"Occurrence: how often?"| M["Failure mode: box gets wrong label"]
    M --> K{"Current control: packer glances"}
    K -->|"Caught"| R["Relabel before dispatch"]
    K -->|"Detection: how likely to slip past?"| E["Effect: allergic customer eats peanut"]
    E --> S["Severity: how bad?"]
```

#### Three ratings

Each link in the chain gets a rating from 1 to 10. This unit uses the scale below. Real teams write their own descriptions and agree on them before rating.

| Rating | **Severity (S)** of the effect | **Occurrence (O)** per attempt | **Detection (D)** by current controls |
| --- | --- | --- | --- |
| 1–2 | Barely noticed | Fewer than 1 in 1,000 | Automatically blocked every time |
| 3–4 | Annoyance, small fix | 1 in 1,000 up to 1 in 100 | Strong check catches nearly all |
| 5–6 | Customer loses what they paid for | 1 up to 3 in 100 | Check catches about half |
| 7–8 | Large loss, or injury needing care | 3 to 10 in 100 | Only a quick glance |
| 9–10 | Life-threatening, or breaks a safety law | More than 10 in 100 | No effective check |

Detection runs "backwards" from what the word suggests. A **high D means the failure is hard to catch**.

#### The score, and why it can mislead

The **risk priority score**, usually called the risk priority number (RPN), is the product:

$$
\text{RPN} = S \times O \times D
$$

It is a quick way to sort a long list, but it has a flaw. The ratings are **ranks, not measured amounts**. Severity 10 is not "twice as bad" as severity 5, yet multiplication treats it that way.

Very different risks can also tie. A rare deadly failure $(10 \times 2 \times 5)$ and a constant trivial one $(2 \times 10 \times 5)$ both score 100.

So this unit uses a two-part rule:

```mermaid
flowchart TD
    A["Rated rows"] --> B{"Severity 9 or 10?"}
    B -->|"Yes"| C["Act on it, whatever the score"]
    B -->|"No"| D["Sort by score, then check severity on close calls"]
    C --> F["Assign preventive action, owner and date"]
    D --> F
    F --> G["Rate again with the action in place"]
```

The cut-off of 9 is a team convention, not a law of nature. Some industry standards go further: the 2019 AIAG & VDA automotive handbook replaced the multiplied score with a lookup table that gives severity the most weight.

#### Worked example: the kitchen

**Step 1. Walk the process map and ask how each step could fail.**

Take order → cook → box → label → hand to courier.

*Why:* going step by step finds failures that memory alone would skip, including handoffs.

**Step 2. Write the effect and a cause you can change.**

*Why:* the effect sets how much the row matters, and the cause tells you where to act. As in *Past "Someone Made a Mistake"*, the why-chain does not stop at a person.

| Weak cause | Usable cause |
| --- | --- |
| Packer was careless | Loose labels for all dishes share one table, and boxes are labelled after closing |
| Cook forgot the seal | Nothing distinguishes a sealed lid from a resting one |

**Step 3. Rate using the scale and whatever counts you have.**

The team did a practice run before opening. It found 1 wrong label in 2,000 boxes (O = 2), and in a separate set of 200 boxes, 8 leaks (4 in 100, O = 7).

*Why:* counts keep O from being a mood. With few trials it is still an estimate.

**Step 4. Score, then apply the severity rule.**

| Failure mode | S | O | D | RPN | Order by score | Order by rule |
| --- | --- | --- | --- | --- | --- | --- |
| Wrong allergy label | 10 | 2 | 7 | 140 | 3rd | **1st** |
| Sauce leaks | 4 | 7 | 8 | 224 | 1st | 2nd |
| Cutlery left out | 3 | 6 | 8 | 144 | 2nd | 3rd |
| Wrong address | 5 | 3 | 4 | 60 | 4th | 4th |

*Why:* the rule stops a small O from hiding a large S.

**Step 5. Assign a preventive action to the top row.**

Print one label per order when the dish is portioned, put it on the box *before* filling, and have a scanner block any box whose label does not match the dish pot. The kitchen lead owns this, due before Monday.

*Why:* portioning one dish at a time attacks the cause (lowers O). The scanner block catches what remains (lowers D).

**Step 6. Rate again.** S = 10, O = 1, D = 3, so RPN = 30.

*Why S stays at 10:* if the wrong box still got through, the harm would be the same. **More checking never lowers severity.** Severity falls only if a design change makes the effect itself less harmful. This row stays on the watch list despite its low score.

A tempting alternative is to print a week of labels ahead so packers never wait. That stock is a buffer that *adds* risk: there are more loose labels to mix up, and old ones stay in use after a recipe changes.

### Faded Example

A shop rents out e-bikes. Returned bikes are wiped, recharged and rented again.

> [!question] Fill the gaps
>
| Failure mode | S | O | D | RPN |
| --- | --- | --- | --- | --- |
| Brake does not grip | 10 | 2 | 6 | ___ |
| Battery not charged | 5 | 6 | 5 | ___ |
| Seat left dirty | 3 | 8 | 7 | 168 |
>
> 1. Fill in the two missing scores.
> 2. Give the order of action using the two-part rule.
> 3. The draft cause for the brake row reads "attendant forgot to check". Rewrite it.
> 4. The team proposes a test stand that keeps the bike's lock shut until the wheel holds against the brake. Which rating changes?

> [!check]- Answer & Why
>
> 1. Brake: $10 \times 2 \times 6 = 120$. Battery: $5 \times 6 \times 5 = 150$.
> 2. **Brake, seat, battery.** The brake goes first because S = 10, even with the lowest score. The other two follow by score. Since 168 and 150 are close and the battery is more severe, putting battery second is also a defensible call. Ratings are too rough to treat a gap of 18 as meaningful.
> 3. Example: "No step requires a brake test before a bike is rented again, so the check depends on memory during busy periods." This points to something you can change.
> 4. **D falls** (to about 2), because the stand blocks a bad brake from reaching a rider. **O is unchanged**, since brakes wear and loosen as often as before. **S stays 10.** To lower O as well, act on the wear, for instance by replacing cables on a fixed schedule.

### Boundary Conditions & Failure Modes

| Where it breaks | What happens | What to do |
| --- | --- | --- |
| Nobody imagines the failure | It never gets a row | Include people who do each step, and walk the real process |
| Two or more things fail together | One-row-at-a-time thinking misses the combination | Trace how the layered defenses could all miss at once |
| Trouble comes from system behaviour | Retry amplification or a growing backlog is overlooked | List overload and delay as failure modes too |
| Data are thin | Zero failures in 50 tries looks like "never" | Treat O as provisional and rate again as counts grow |
| A new check sits at the bottleneck | System output falls | Place it before the constraint, or prevent the cause instead |
| The process changes | The table describes a process that no longer exists | Redo the affected rows before the change goes live |

After a real failure, use your why-chain to find its causes, then **update the FMEA**. The table is a living prediction, corrected by what actually happens.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the dog boarding kennel  
> A kennel is about to start giving medication. Staff will copy each owner's instructions onto a whiteboard and take pills from one shared shelf.
>
> - A dog could get another dog's pills, which could kill it. A similar kennel recorded 2 such mix-ups in 5,000 doses. The only check is a glance at a handwritten name.
> - An evening dose could be skipped, causing a setback that needs a vet visit. Expect this in 2 of 100 doses. Nothing records whether a dose was given.
> - A blanket could go home with the wrong owner. This happens in 5 of 100 stays. Staff take a quick look at checkout.
>
> Build the table with causes, ratings and scores. Order the rows. Assign a preventive action to the first one and say which ratings move. Then judge the manager's idea: "Fill a week of unlabelled pill cups every Sunday so evening staff never wait."

> [!check]- Answer & Why  
> Your ratings may differ by a point within the scale bands.
>
| Failure mode | Possible cause | S | O | D | RPN |
| --- | --- | --- | --- | --- | --- |
| Wrong dog's pills | All pills share one shelf | 10 | 2 | 8 | 160 |
| Evening dose skipped | No record or signal shows a dose is still due | 7 | 5 | 9 | 315 |
| Blanket swapped | Blankets carry no owner tag | 3 | 7 | 8 | 168 |
>
> **Order: wrong pills, skipped dose, blanket.** By score alone the deadly row would come last.
>
> **Action:** replace the shared shelf with one locked, photo-labelled pill box per dog, with only one box open at a time, and name an owner and date. This lowers O by removing the chance to pick from a mixed shelf. Matching the photo to the dog also lowers D. S stays 10. "Tell staff to be careful" would be a weak action because the shared shelf remains.
>
> **Manager's idea:** reject it. Unlabelled cups multiply the items that can be swapped, hide which dog each belongs to, and go out of date when instructions change. Having stock ready is not the same as having less risk.

> [!question] Transfer: review this draft  
> A software team plans a nightly script that permanently deletes closed customer records. Their note says: "We will fill in the FMEA after the first month, using whatever goes wrong." Their early draft is:
>
| Failure mode | Cause | S | O | D | RPN |
| --- | --- | --- | --- | --- | --- |
| Deletes active records | Developer typed the wrong date | 5 (was 10; we added an email alert sent after each run) | 2 | 4 | 40 |
| Morning reports load slowly | Script runs past opening time | 4 | 6 | 5 | 120 |
>
> They plan to work on slow reports first. Find the errors, then propose a fix that could honestly lower severity.

> [!check]- Answer & Why
>
> - **Timing.** The FMEA must come before the first run. A month of waiting could mean records are already gone.
> - **Severity.** An alert does not make lost data less harmful, so S goes back to 10.
> - **Detection.** An email sent *after* permanent deletion reports the harm but does not stop it, so D is about 9.
> - **Cause.** "Developer typed wrong" stops at a person. A usable cause is: "The script accepts a hand-typed date and deletes live records with no preview and no limit."
> - **Priority.** Deleting active records comes first. The corrected score is $10 \times 2 \times 9 = 180$, and S = 10 requires action regardless.
>
> **Fix:** let the script remove only records already marked closed, and stop it if the count is unusually large. To lower severity, keep deleted records restorable for 30 days before erasing them. The effect then changes from permanent loss to a temporary disruption, so S could fall to about 6, provided restoring has been tried and works.

### Retention Anchors

**Decision triggers**

- A process is new or changing: build the table **before** it runs.
- A row has S of 9 or 10: act on it, whatever its score.

**Invariants**

- The chain runs cause → failure mode → effect.
- Higher D means **harder** to catch.
- Prevention lowers O, better checks lower D, and only a change to the effect lowers S.

**Common traps**

- Sorting by RPN and stopping there.
- Writing "human error" or "carelessness" as the cause.
- Lowering severity because a check was added.
- Calling extra stock "risk reduction" without asking what new chances for failure it creates.
- Treating the table as a form to file after something breaks.
