## Counting Who You Need

### Advance Organizer

**Goal.** Given a group and the number of supporters needed, you will build the groups that can win and work out one member's chance of being included.

**What you already have**

- From Choices Under Constraints: actors choose among the options their constraints leave open.
- The **closer-than-status-quo test**: an actor supports a proposal if it is closer to their preferred position than the status quo (the way things are now) is.
- Fractions and percentages.

**When to use this.** Use it when several people must back a choice and you want to know who is needed and who could be left out.

**The order we will follow**

1. Find the number needed, because you cannot tell which groups win without it.
2. Build the groups that reach that number.
3. Count how often one person appears in them.

All people and numbers in the examples are invented, except the sourced U.S. Senate rules.

> [!question] Entry Prediction  
> A mayor needs 4 council votes to fund water-pipe repairs. Exactly 4 members, including Ana, are willing to vote yes. Then a 5th member becomes willing. The mayor will still pick only 4 to share credit for the project, choosing at random. Is Ana's place now safer, the same, or less safe?

> [!check]- Answer & Why  
> **Less safe.** Before, there were 4 places for 4 willing people, so Ana had to be picked. Now there are 4 places for 5 people, so someone is left out, and it could be Ana.
>
> The *project* has a spare supporter. *Ana* has a rival for her place.

### Conceptual Why + Worked Example

#### Idea 1: Decision threshold

A council has 9 members. Its rule says a budget passes if more than half vote yes. Four yes votes fail, and five pass.

That 5 is the **decision threshold**: the smallest number of supporters needed for the choice to go through. Assume for now that everyone votes and each vote counts once.

| Rule | Group of 9 | Group of 10 |
| --- | --- | --- |
| More than half | 5 | 6 |
| At least two-thirds | 6 | 7 |
| Everyone | 9 | 10 |

"More than half" means the first whole number *above* half. "At least two-thirds" means two-thirds, rounded up if it is not already a whole number.

**A real case.** The U.S. Senate has 100 seats. To stop debate on most matters (a step called *cloture*), three-fifths of the full Senate must agree, which is 60 votes if no seat is empty. For nominations to jobs such as judgeships, changes made in 2013 and 2017 mean a simple majority is enough to end debate. A simple majority means more than half of those voting. [law.cornell.edu](https://www.law.cornell.edu/wex/cloture)[brookings](https://www.brookings.edu/policy2020/votervital/what-is-the-senate-filibuster-and-what-would-it-take-to-eliminate-it)

So one chamber can have different thresholds for different decisions. The cloture procedure comes from a Senate rule, Rule XXII, so reading the Constitution's text alone would not give you the number to count to. [law.cornell.edu](https://www.law.cornell.edu/wex/cloture)

> [!question] Checkpoint 1  
> A committee has 12 members. What is the threshold under "more than half"? Under "at least two-thirds"?

> [!check]- Answer & Why  
> **7** and **8**. Half of 12 is 6, and 6 is not *more than* half, so you need 7. Two-thirds of 12 is exactly 8, and "at least" allows 8 itself.

#### Idea 2: Coalition

A **coalition** is a set of actors who back the same choice together. A **winning coalition** has at least as many supporters as the threshold.

#### Idea 3: Share of a group as odds

If places in a coalition are filled from a group of willing people, and each person is equally likely to be picked, then:

$$
\text{one member's odds of inclusion} = \frac{\text{places in the coalition}}{\text{number of willing people}}
$$

Here "odds" means **chance**, written as a fraction or percentage. It does not mean betting odds such as "4 to 1."

```mermaid
flowchart TD
    A["Whole group"] --> B["Find the threshold"]
    B --> C["Find who is willing"]
    C --> D{"Willing at least equal to threshold?"}
    D -- "No" --> E["No winning coalition: status quo stays"]
    D -- "Yes" --> F["Build coalitions from the willing"]
    F --> G["Odds = places / willing"]
```

#### Worked example: the water-pipe vote

A 7-member council needs more than half to change its repair budget. On a scale of repair spending, the status quo is 2 and the proposal is 6. Each member's preferred position is:

| Member | Ana | Ben | Cruz | Dina | Eli | Farid | Gita |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Position | 9 | 7 | 6 | 5 | 5 | 3 | 1 |

**Step 1: Find the threshold.** Half of 7 is 3.5, so the threshold is **4**.  
*Why first:* it sets the size every winning coalition must reach.

**Step 2: Find who is willing.** The halfway point between 2 and 6 is 4. Anyone whose position is above 4 is closer to the proposal. That gives Ana, Ben, Cruz, Dina and Eli: **5 willing**.  
*Why:* the whole council has 7 people, but Farid and Gita would not join on these terms. They do not belong in the count of possible partners.

**Step 3: Build every coalition of exactly 4.** Choosing 4 of 5 people is the same as choosing 1 to leave out.

| Coalition | Left out | Includes Ana? |
| --- | --- | --- |
| Ben, Cruz, Dina, Eli | Ana | No |
| Ana, Cruz, Dina, Eli | Ben | Yes |
| Ana, Ben, Dina, Eli | Cruz | Yes |
| Ana, Ben, Cruz, Eli | Dina | Yes |
| Ana, Ben, Cruz, Dina | Eli | Yes |

*Why exactly 4:* these are the winning coalitions with no spare member. Remove anyone and they lose.

**Step 4: Count Ana.** She is in 4 of the 5 coalitions, so her odds are $\frac{4}{5} = 80\%$, assuming each coalition is equally likely.  
*Why the shortcut works:* there are 4 places for 5 similar candidates, and no one is favored, so each gets $\frac{4}{5}$.

#### What a bigger pool does

Keep 4 places and change only the number of willing people. (Pools above 7 need a larger council that still has a threshold of 4 under its own rule.)

| Willing people | 4 | 5 | 8 | 16 |
| --- | --- | --- | --- | --- |
| One member's odds | 100% | 80% | 50% | 25% |

It is tempting to think, "More supporters means my place is safer." This mixes up two questions:

- **Can a winning coalition be built?** Extra willing people give spares, so losing one need not sink the proposal.
- **Will *I* be in it?** With the number of places fixed and picks equally likely, extra willing people lower my odds.

> [!question] Checkpoint 2  
> In your own words: why can the same new supporter be good news for the mayor and bad news for Ana?

> [!check]- Answer & Why  
> The mayor cares about reaching 4, and a new supporter gives her another way to do it. Ana cares about being one of the 4, and the new supporter is another candidate for those same places.

### Faded Example

A 9-member health board needs more than half to extend clinic evening hours. The status quo is 4 hours a week and the proposal is 8.

| Member | Hana | Ivan | Jo | Kim | Luis | Mara | Noel | Oona | Pia |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Preferred hours | 10 | 9 | 9 | 8 | 8 | 7 | 5 | 4 | 2 |

**Step 1 (done for you):** more than half of 9 gives a threshold of **5**.

> [!question] Step 2: Who is willing?  
> Apply the closer-than-status-quo test.

> [!check]- Answer & Why  
> The halfway point is 6. **Hana, Ivan, Jo, Kim, Luis and Mara** are above it, so 6 are willing. Noel prefers 5, which is 1 hour from the status quo and 3 from the proposal, so he is not willing.

> [!question] Step 3: Coalitions and odds  
> How many coalitions of exactly 5 can be built? What are Ivan's odds of being included?

> [!check]- Answer & Why  
> **6 coalitions**, because each one leaves out a different one of the 6 willing people. Ivan is missing from only one, so his odds are $\frac{5}{6}$, about **83%**.

> [!question] Step 4: The pool grows  
> Noel and Oona change their preferred position to 7. What are Ivan's odds now, assuming picks are still equally likely?

> [!check]- Answer & Why  
> Both now pass the test, so 8 are willing. There are still 5 places: $\frac{5}{8} = 62.5\%$. The proposal gained spare support, while Ivan's chance of a place fell.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Someone is favored | Places ÷ willing assumes equal chances | Fill guaranteed places first. If Ana is always picked, the other four share 3 places: 75% each |
| The coalition has spare members | Using the threshold understates the odds | Use the number of places actually filled |
| Too few are willing | The fraction would exceed 100% | Stop: no winning coalition exists on these terms |
| Votes carry different weights | Counting heads misleads | Add up vote weights against the threshold |
| The rule counts only those present | A threshold based on all members may be wrong | Check what group the rule measures |
| Two separate bodies must approve | One combined count hides a shortfall | Count each body against its own threshold |

The odds describe chances under your stated assumptions. They do not tell you who will actually be picked or what any member will do next.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> An 11-member library board needs at least two-thirds of all members to change opening hours. The library is now open 40 hours a week, and the proposal is 52. Members prefer: 60, 58, 56, 54, 52, 52, 50, 50, 48, 47 and 40 hours.
>
> 1. What is the threshold?
> 2. How many members are willing?
> 3. If a coalition of exactly that threshold size is picked at random, what are one willing member's odds?

> [!check]- Answer & Why
>
> 1. **8.** Two-thirds of 11 is about 7.33, and 7 would fall short, so round up.
> 2. **10.** The halfway point is 46, and every position except 40 is above it.
> 3. $\frac{8}{10} = 80\%$. The top of the fraction is the number of places, and the bottom is the number of willing people, not all 11 members.

> [!question] Transfer: keeping a leadership post  
> A party leader keeps her post only if more than half of a 15-member committee backs her. She rewards exactly as many backers as she needs. At first, 8 members are willing to back her. Later, 4 more become willing. A long-time backer says, "Great. With more friends around, my reward is more secure." Is he right? What would you need to know to be sure of his odds?

> [!check]- Answer & Why  
> **Not under random picking.** The threshold is 8. At first, 8 willing people fill 8 places, so his odds are 100%. Later, 12 willing people compete for 8 places: $\frac{8}{12}$, about 67%.
>
> The leader now has 4 spare backers, which helps her keep the post. It does not protect his reward.
>
> You would need to know **how she picks**. If she always rewards long-time backers first, and there are no more than 8 of them, his place could still be certain. The fraction applies only when chances are equal.

### Retention Anchors

**Decision triggers**

- "This needs approval by..." means you should find the threshold and the group it is measured against.
- "We have lots of support" means you should ask two things: enough to win, and how many competing for each place?

**Invariants**

- A winning coalition has at least the threshold number of supporters.
- With equal chances, odds of inclusion = places ÷ willing people.
- With places fixed and chances equal, a larger pool lowers each member's odds.

**Error traps**

- Treating exactly half as "more than half."
- Counting unwilling members as possible partners.
- Confusing the proposal's safety with one supporter's safety.
- Using places ÷ willing when some people are favored.
