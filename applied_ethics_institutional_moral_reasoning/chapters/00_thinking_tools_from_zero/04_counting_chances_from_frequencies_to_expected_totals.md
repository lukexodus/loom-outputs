## Counting Chances: From Frequencies to Expected Totals

### Advance Organizer

**Goal.** By the end, you can take a risky choice, work out how many people it would save or harm *on average*, and say what that one number leaves out.

**What you need.** Basic arithmetic: multiply to count equal groups, add to combine them, and divide to share a total evenly.

**When to use this.** Use it when a decision-maker has two or more options, the results are uncertain, and you can put rough chances on them. A hospital choosing a treatment is one example. So is a school buying an AI tool, or a town planning for floods.

> [!question] Entry Prediction  
> An illness has struck 100 people. A doctor must choose one treatment for all of them.
>
> - **Treatment A:** 40 people survive, for certain.
> - **Treatment B:** There is an even chance of two results. Either 90 survive, or nobody does.
>
> Someone says, "B saves 45 people, so it beats A." If the doctor picks B today, how many people will survive?

> [!check]- Answer & Why  
> **Either 90 or 0. It cannot be 45.**
>
> The 45 comes from imagining the choice made many times. In half of those times 90 survive, and in half nobody does, so the results *average* 45. No single time produces 45.
>
> The number 45 is useful for comparing options. It is not a forecast of what happens today.

### Conceptual Why + Worked Example

#### Idea 1: A chance is a count

"A 20 in 100 chance" means this: picture 100 situations just like this one, and expect the thing to happen in about 20 of them. A count of how often something happens is called a **frequency**.

For rare events, picture 1,000 situations. "3 in 1,000" is easier to work with than a tiny decimal.

"About" matters here. A real set of 100 situations might give 18 or 23. The figure 20 in 100 describes what happens over very many of them.

#### Idea 2: Why repeating the choice helps

One uncertain choice is hard to compare with another, because you don't know which result you will get. Imagining 100 repeats lets every possible result show up in proportion to its chance. You can then add up the people and divide by 100.

The answer is the **expected total**: the average number saved (or harmed) each time the choice is made.

#### Idea 3: What to report beside it

- **Worst-case outcome:** the worst result that can happen under an option.
- **Spread:** how far apart the best and worst results are.

#### Worked example: the outbreak ward

A hospital director has 200 patients with the same infection. The director is the decision-maker. The patients and their families are stakeholders, and so are future patients, who cannot speak up yet. All the figures below are invented estimates.

| Option | What can happen | Chance |
| --- | --- | --- |
| Older medicine | 120 survive | 100 in 100 |
| New medicine | Germ responds: 140 survive | 80 in 100 |
| New medicine | Germ resists, side effects do harm: 20 survive | 20 in 100 |
| Do nothing | 40 survive | 100 in 100 |

All 200 patients carry the same germ, so the new medicine works or fails for the whole ward together.

**Step 1. List every option, including doing nothing.** *Why:* doing nothing has results too, and it gives you a baseline.

**Step 2. Check that the chances for each option add to 100.** For the new medicine, $80 + 20 = 100$. *Why:* a smaller sum means a result is missing. A larger sum means something was counted twice.

**Step 3. Imagine 100 outbreaks and count the survivors.** *Why:* each result now appears as often as its chance says.

```mermaid
flowchart LR
    D["New medicine"] --> R["Imagine 100 outbreaks"]
    R --> W["80 outbreaks<br/>140 survive in each"]
    R --> F["20 outbreaks<br/>20 survive in each"]
    W --> WT["80 x 140 = 11,200"]
    F --> FT["20 x 20 = 400"]
    WT --> S["11,600 survivors in all"]
    FT --> S
    S --> E["Divide by 100<br/>Expected total: 116"]
```

**Step 4. Divide by the number of repeats.**

$$
\frac{(80 \times 140) + (20 \times 20)}{100} = \frac{11{,}600}{100} = 116
$$

*Why:* this turns a total over 100 outbreaks back into a figure for one outbreak. The older medicine gives 120, and doing nothing gives 40.

**Step 5. Report more than the average.** *Why:* options with similar averages can behave very differently.

| Option | Expected total | Most likely result | Worst case | Spread |
| --- | --- | --- | --- | --- |
| Older medicine | 120 | 120 | 120 | 0 |
| New medicine | 116 | 140 | 20 | 120 |
| Do nothing | 40 | 40 | 40 | 0 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 265" role="img" aria-label="Number line of survivors for two medicines (svg_diagram)"><title>Where the results land (svg_diagram)</title><rect x="0" y="0" width="680" height="265" fill="`#ffffff`" /><g font-family="sans-serif" font-size="13" fill="`#1a1a1a`"><text x="60" y="30" font-weight="bold">Where the results land (svg_diagram)</text><text x="60" y="62">Older medicine</text><line x1="60" y1="85" x2="620" y2="85" stroke="`#999999`" /><circle cx="480" cy="85" r="9" fill="`#1f5fa8`" /><text x="480" y="68" text-anchor="middle">120: every time</text><text x="60" y="122">New medicine</text><line x1="60" y1="170" x2="620" y2="170" stroke="`#999999`" /><circle cx="130" cy="170" r="9" fill="`#b5451b`" /><text x="130" y="150" text-anchor="middle">20: 20 in 100</text><circle cx="550" cy="170" r="9" fill="`#1f5fa8`" /><text x="550" y="150" text-anchor="middle">140: 80 in 100</text><circle cx="466" cy="170" r="8" fill="`#ffffff`" stroke="`#1a1a1a`" stroke-width="2" stroke-dasharray="3 2" /><text x="466" y="198" text-anchor="middle">expected 116: no outbreak lands here</text><line x1="60" y1="222" x2="620" y2="222" stroke="`#1a1a1a`" /><text x="60" y="240" text-anchor="middle">0</text><text x="200" y="240" text-anchor="middle">40</text><text x="340" y="240" text-anchor="middle">80</text><text x="480" y="240" text-anchor="middle">120</text><text x="620" y="240" text-anchor="middle">160</text><text x="340" y="258" text-anchor="middle">patients who survive</text></g></svg>

#### Reading the result

The *most likely* result favours the new medicine (140 against 120). The expected total favours the older one. A director who plans only around what usually happens ignores the 20 outbreaks in 100 that go badly. Over 100 outbreaks, that choice leaves 400 fewer survivors ($12{,}000 - 11{,}600$). Meaning well does not change the count.

Now suppose the chances were 90 and 10. The new medicine's expected total becomes 128, which beats 120. Its worst case is still 20.

Two people could then accept every number and still disagree. One holds that saving more people on average matters most. The other holds that avoiding a disaster matters more. Both are making **value claims**, and checking the arithmetic again will not settle which is right.

### Faded Example

An exam board is deciding how to catch cheating. It can keep human supervisors, or switch to an AI camera system that flags students. Here you count people **harmed**: students wrongly accused in one exam sitting.

| Option | What can happen | Chance |
| --- | --- | --- |
| Human supervisors (no change) | 6 wrongly accused | 1,000 in 1,000 |
| AI cameras | Works normally: 2 wrongly accused | 990 in 1,000 |
| AI cameras | Misreads the room: 300 wrongly accused | 10 in 1,000 |

> [!question] Fill in the missing steps
>
> 1. Imagine 1,000 sittings with AI cameras.
> 2. Normal sittings: $990 \times __ = __$
> 3. Misread sittings: $10 \times __ = __$
> 4. Expected total: $\_\_ \div \_\_ = \_\_$
> 5. Most likely result: __. Worst case: __. Spread: __.
> 6. Name one thing about the cameras that this number does not count.

> [!check]- Answer & Why  
> 2. $990 \times 2 = 1{,}980$  
> 3. $10 \times 300 = 3{,}000$  
> 4. $4{,}980 \div 1{,}000 = 4.98$  
> 5. Most likely: 2. Worst case: 300. Spread: $300 - 2 = 298$.  
> 6. For example, *every* student is recorded, including those never accused.
>
> **Why it matters.** The cameras look better on the expected total (4.98 against 6) and on the usual result (2 against 6). They are far worse in the worst case (300 against 6). The rare misreads produce more wrong accusations ($3{,}000$) than all the normal sittings combined ($1{,}980$). "4.98" also does not mean that about five students will be accused at any given sitting.

### Boundary Conditions & Failure Modes

| When it breaks | Why | What to do |
| --- | --- | --- |
| The chances are guesses, as with a new technology | The answer looks precise but is only as good as the guesses | Try several chances and see whether the best option changes |
| A possible result is left off the list | Both the average and the worst case come out wrong | Ask, "What else could happen, and to whom?" |
| The choice is made once and cannot be undone | There are no repeats to even things out | Give the worst case separate attention |
| The harms are different in kind | Deaths, lost pay and being watched do not add up on their own | Count each separately |
| You need to know *who* is harmed | The total says how many, not which people | List the stakeholders beside the number |

**Testing your guesses.** In the outbreak ward, the new medicine's expected total passes 120 only when its chance of working is at least 84 in 100. At 83 it gives 119.6, and at 84 it gives 120.8. If your evidence can't tell 80 from 90, the arithmetic has not picked a winner.

**Same average, different danger.** "5 people harmed every time" and "500 people harmed 1 time in 100" both have an expected total of 5. Their worst cases are 5 and 500.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the sea wall  
> A town council is planning for the next 100 years. Picture 1,000 towns in the same position.
>
> - **Keep the old wall:** in 900 towns nobody is harmed. In 100 towns a flood harms 2,000 people.
> - **Build a high wall:** more families then move in behind it. In 990 towns nobody is harmed. In 10 towns the wall breaks and 5,000 people are harmed.
>
> (a) Find each expected total.  
> (b) Give each option's most likely result and worst case.  
> (c) A councillor says, "With the high wall, 50 people will be harmed." Correct this.  
> (d) Name a stakeholder who cannot speak up, and one value claim someone would need in order to choose.

> [!check]- Answer & Why  
> **(a)** Old wall: $(100 \times 2{,}000) \div 1{,}000 = 200$. High wall: $(10 \times 5{,}000) \div 1{,}000 = 50$.
>
> **(b)** For both, the most likely result is that nobody is harmed. The worst case is 2,000 for the old wall and 5,000 for the high wall.
>
> **(c)** The high wall will harm either nobody or 5,000 people. The figure of 50 is an average over many towns.
>
> **(d)** People not yet born who may live behind the wall. A value claim might be "we should not expose future residents to a larger disaster, even to lower the average harm." The opposite claim, that lowering average harm comes first, is also a value claim.
>
> **Why it matters.** Looking only at the most likely result makes the two walls seem identical. The expected total favours the high wall, and the worst case favours the old one. You need all three to see the choice.

> [!question] Transfer: the faulty machine  
> A worker finds a fault in a machine. Reporting outside the company feels to her like letting her team down. Picture 1,000 workplaces like hers.
>
> - **Say nothing:** the fault has a 5 in 100 chance of injuring 40 people.
> - **Tell her manager:** the manager fixes it in 600 workplaces and ignores it in 400. Where ignored, the same 5 in 100 chance applies.
> - **Tell a safety inspector:** the fault is always fixed, but the site closes for a week and 30 coworkers always lose that week's pay.
>
> Compare the three options. (Hint: for the manager, count in two stages.)

> [!check]- Answer & Why  
> **Say nothing:** 5 in 100 of 1,000 is 50 workplaces. $(50 \times 40) \div 1{,}000 = 2$ expected injuries. Worst case: 40 injured.
>
> **Tell the manager:** 400 workplaces ignore it. 5 in 100 of 400 is 20. $(20 \times 40) \div 1{,}000 = 0.8$ expected injuries. Worst case: still 40.
>
> **Tell the inspector:** 0 injuries, and 30 people lose a week's pay every time.
>
> **Why it matters.**
>
> - For all three options, the most likely number of injuries is zero. That hides the differences between them.
> - Do not add $0 + 30$ and call the inspector "30 harmed, so worst." Lost pay and injury are different kinds of harm. Weighing them takes a value claim.
> - Loyalty to the team does not appear in any of these numbers. It may still matter, and it needs to be argued openly.
> - Telling the manager is well meant, yet it leaves some risk in place because 400 managers in 1,000 do nothing.

### Retention Anchors

**Use this when** you see words like *might*, *risk*, *chance*, or "it usually works."

**The procedure**

1. List the options, including doing nothing.
2. List each result and its chance. Check that the chances add to 100 or 1,000.
3. Imagine that many repeats. Multiply, add, then divide.
4. Report the expected total, most likely result, worst case and spread.
5. Say what still needs a value claim.

**Always true**

- An expected total is an average over imagined repeats. It may be a result that can never happen.
- A rare result can change the average a great deal if it is large enough.

**Traps**

- "We expect 116 survivors, so 116 will survive."
- "It usually goes well, so the bad case can be ignored."
- "The numbers have settled what we ought to do."
