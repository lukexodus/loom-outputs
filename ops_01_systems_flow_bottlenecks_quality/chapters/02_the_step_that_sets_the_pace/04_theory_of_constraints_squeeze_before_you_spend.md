## Theory of Constraints: Squeeze Before You Spend

### Advance Organizer

**Where you are:** Chapter 2, *The Step That Sets the Pace*, unit 15 of 44.

**What you bring:** From *Hunting the Constraint in Messy Evidence*, you can find the step that limits a line by checking where work piles up and which step has the most load for its capacity.

**What this unit solves:** You have found the bottleneck, and now you need to know what to do, in what order, before anyone spends money.

---

> [!question] Entry Prediction  
> A shop prints custom T-shirts on one heat press (a machine that fixes a design onto fabric using heat). Orders are 100 shirts a day, but only 90 get pressed. Shirts are piling up in front of the press.
>
> What should the owner do **first**?
>
> - **A.** Buy a second press for $3,000.
> - **B.** Ask the other steps to work faster.
> - **C.** Find out what the press is doing during each minute of the day.
>
> Choose one and give your reason before opening the answer.

> [!check]- Answer & Why  
> **C.** The press limits what the shop can ship, so first find out whether you are getting all the working time it could give. B does not help, because faster work at other steps cannot push more shirts through the press. A might be needed later, but right now you don't know whether the press you already own is being fully used.

---

### Concrete-to-Abstract Model

#### The shop

The shop runs one 8-hour day, which is 480 minutes. All figures below are daily averages.

| Step | Minutes per shirt | Capacity if it works all 480 min |
| --- | --- | --- |
| Prepare artwork | 2 | 240 shirts |
| **Press** | 4 | **120 shirts** |
| Fold and pack | 3 | 160 shirts |

On paper the press can do 120 a day, more than the 100 ordered. Yet it finishes only 90. The pile grows by $100 - 90 = 10$ shirts a day, so after five days 50 shirts are waiting.

A minute-by-minute log of the press shows why:

- **Lunch:** the press is switched off for 30 minutes because nobody covers it.
- **Changeovers** (re-setting the press for a different design, while nothing gets pressed): 6 per day at 10 minutes each, so 60 minutes.
- **Other duties:** the press operator answers the phone and helps pack for 30 minutes.

That is 120 lost minutes, leaving $480 - 120 = 360$ working minutes, and $360 \div 4 = 90$ shirts.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 170" role="img" style="width:100%;height:auto">  
<title>Press minutes before and after recovery (svg_diagram)</title>  
<desc>Today the press works 360 of 480 minutes. After recovery it works 450 minutes.</desc>  
<text x="0" y="40" font-size="14" fill="#888">Today</text>  
<rect x="100" y="18" width="450" height="34" fill="`#2f7d4f`" />  
<rect x="550" y="18" width="37.5" height="34" fill="`#a84b16`" />  
<rect x="587.5" y="18" width="75" height="34" fill="`#7b4391`" />  
<rect x="662.5" y="18" width="37.5" height="34" fill="`#4f5f6f`" />  
<text x="325" y="40" font-size="14" fill="#fff" text-anchor="middle">working 360 min = 90 shirts</text>  
<text x="568.75" y="40" font-size="13" fill="#fff" text-anchor="middle">L30</text>  
<text x="625" y="40" font-size="13" fill="#fff" text-anchor="middle">C60</text>  
<text x="681.25" y="40" font-size="13" fill="#fff" text-anchor="middle">O30</text>  
<text x="0" y="100" font-size="14" fill="#888">Recovered</text>  
<rect x="100" y="78" width="562.5" height="34" fill="`#2f7d4f`" />  
<rect x="662.5" y="78" width="37.5" height="34" fill="`#7b4391`" />  
<text x="381" y="100" font-size="14" fill="#fff" text-anchor="middle">working 450 min = 112.5 shirts</text>  
<text x="681.25" y="100" font-size="13" fill="#fff" text-anchor="middle">C30</text>  
<text x="100" y="145" font-size="13" fill="#888">L = lunch, C = changeovers, O = other duties (totals, not clock order)</text>  
</svg>

#### Recovering the minutes

The owner makes three changes:

1. The artwork person, who has plenty of spare time, runs the press over lunch (+30 minutes).
2. Orders with the same design are pressed together, cutting 6 changeovers to 3 (+30 minutes).
3. The artwork person takes the phone, and the packer does the packing (+30 minutes).

The press now works 450 minutes, or $450 \div 4 = 112.5$ shirts a day on average. With orders still at 100, there are 12.5 shirts of spare capacity a day, so the 50-shirt pile clears in $50 \div 12.5 = 4$ days. No machine was bought.

These changes are cheap, but they still have costs. The artwork person needs press training, and a shirt may wait longer while its design group forms.

Notice how the log names causes: "nobody covers lunch", not "the operator is careless". A cause written as a gap in the process points to something you can change.

#### The pattern: the focusing cycle

What the owner did is part of the **Theory of Constraints**, an approach developed by Eliyahu Goldratt. A **constraint** is whatever currently limits what the whole system delivers. Its **focusing cycle** is a repeatable order of moves:

```mermaid
flowchart TD
    A["1. Identify the constraint"] --> B["2. Exploit: get more from what you have"]
    B --> C["3. Subordinate: other steps serve the constraint"]
    C --> D{"Meets demand with some spare?"}
    D -- "No" --> E["4. Elevate: add capacity"]
    D -- "Yes" --> F["5. Repeat: look for the next limit"]
    E --> F
    F --> A
```

| Move | Question to ask | In the shop |
| --- | --- | --- |
| **Identify** | What limits output? | The press |
| **Exploit the constraint** | How do we get more useful work from what we already own? | Cover lunch, cut changeovers, remove side duties |
| **Subordinate** | How should everything else behave to support it? | Artwork releases orders at the press's pace, grouped by design |
| **Elevate the constraint** | What must we add to raise its capacity? | A second press, or longer press hours |
| **Repeat** | What limits output now? | Check again after any change |

"Exploit" here means "use fully". It does not mean pushing people harder or skipping their breaks: the operator still gets lunch while someone else runs the press.

**The rule underneath:** the constraint sets system capacity. In this shop, daily capacity equals the press's working minutes divided by 4. Raising either the working minutes or the number of presses raises it, and recovering minutes is usually the cheaper and quicker of the two.

**Repeat, illustrated:** suppose orders later reach 200 a day. A second press with the same fixes would allow $2 \times 112.5 = 225$. Packing can do only 160, so the bottleneck shifts to packing, and you start again there.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: a blood-test clinic

The clinic is open 420 minutes a day, and 80 patients a day want tests.

| Step | Minutes per patient | Capacity on paper |
| --- | --- | --- |
| Check-in | 3 | 140 |
| Blood draw (one chair, one nurse) | 6 | 70 |
| Label and send | 2 | 210 |

**1. Identify.** The blood draw has the lowest capacity, and it is below demand. Its log shows 90 lost minutes: 42 on paperwork, 18 restocking and 30 on an uncovered break. It really delivers $(420 - 90) \div 6 = 55$ patients.  
*Why this first:* improving any other step would leave output at 55.

**2. Exploit.** The check-in clerk takes over the paperwork and restocks before opening, on paid time. A qualified colleague covers the nurse's break. Capacity becomes $420 \div 6 = 70$.  
*Why before buying:* 15 more patients a day come from a chair and nurse the clinic already pays for.

**3. Subordinate.** Book no more than about 65 patients a day for now, spread through the day, and offer others a later date.  
*Why:* arrivals and draw times vary, so booking all 70 would leave no spare capacity to recover from a slow patch. Checking in 140 people would only fill the waiting room.

**4. Elevate.** Demand of 80 still exceeds 70. Add a second chair and nurse for 2 hours a day, giving $(420 + 120) \div 6 = 90$.  
*Why now:* even with the lost minutes recovered, there is not enough capacity. The purchase is justified, and it is smaller than a full-day second chair.

**5. Repeat.** Check-in, even with its extra paperwork, can handle $(420 - 42) \div 3 = 126$. Labelling can handle 210. Both exceed demand, and so does the draw at 90. The limit is now **demand**, so buying more chair time would add nothing.

---

> [!question] Faded Practice: a bike repair shop  
> The day is 480 minutes, and 10 bikes a day arrive.
>
| Step | Minutes per bike |
| --- | --- |
| Intake | 10 |
| Repair (one mechanic, one stand) | 40 |
| Test and hand over | 15 |
>
> **Identify (done for you):** Repair is the constraint. The mechanic loses 50 minutes fetching parts, 30 on phone calls and 40 on lunch, so only 9 bikes get repaired. Six bikes are already waiting. The intake person is not qualified to repair.
>
> **Your turn:**
>
> 1. Exploit: which minutes can you recover, and what is the new capacity?
> 2. Subordinate: what should intake do?
> 3. Elevate: should the shop buy a second stand and hire a mechanic?

> [!check]- Answer & Why
>
> 1. Have the intake person gather parts the afternoon before and take the calls. This recovers 80 minutes: $(360 + 80) \div 40 = 11$ bikes a day. Lunch stays, since nobody else can do repairs.
> 2. Intake picks parts for the next jobs, handles calls, and passes bikes to the stand only as fast as it can take them. Intake still has ample capacity: $(480 - 80) \div 10 = 40$.
> 3. **Not yet.** Capacity of 11 against demand of 10 leaves 1 bike a day spare, so the 6-bike backlog clears in about 6 days. The spare is thin ($10 \div 11 \approx 91\%$ utilization), so expect queues when jobs run long. Keep watching, and elevate if demand grows or waits stay too long.

---

#### Misconception repair

> [!warning] "We have a bottleneck, so we need to buy or hire."  
> This skips a question: **how much of the existing capacity is being used?**
>
> In the T-shirt shop, a second press with the same leaks would give $2 \times 90 = 180$ shirts of capacity for 100 orders. It would cost $3,000 plus someone to run it, while the lunch gap and extra duties stayed in place. Recovering minutes gave 112.5, which was enough.
>
> Buying is sometimes right, as in the clinic. Exploiting first tells you **whether** to buy and **how much**.

> [!warning] "Keeping every step busy gets more out."  
> Recall *The Busy Trap*. If the artwork person prepared 240 shirts a day by working ahead on future orders, while the press finished 90, shipments would stay at 90 and the pile would grow by 150 a day. Subordinating means accepting idle time at other steps. A bigger pile does not add output, and it makes work wait longer.

---

### Exit Check (Production & Transfer)

> [!question] Transfer: a car wash  
> A car wash is open 600 minutes a day, and 48 cars a day arrive.
>
| Step | Minutes per car |
| --- | --- |
| Vacuum | 6 |
| Wash bay (one) | 12 |
| Dry and polish | 8 |
>
> The wash bay loses 60 minutes to an uncovered lunch, 40 to refilling soap, and 50 while the washer takes payments. The owner wants to buy a second bay.
>
> 1. **Explain:** why should recovering minutes come before buying the bay?
> 2. **Apply:** find current capacity, then give your exploit and subordinate moves.
> 3. **Extend:** demand later rises to 80 cars a day. What happens through elevate and repeat?

> [!check]- Answer & Why  
> **1. Explain.** The wash bay sets the capacity of the whole business. Some of its paid-for time produces nothing, so getting that time back raises output at little cost. It also shows how much extra capacity is truly needed. Buying first could mean paying for a bay to make up for gaps in scheduling.
>
> **2. Apply.** Current capacity is $(600 - 150) \div 12 = 37.5$ cars, so the queue grows by about 10.5 cars a day.
>
> - **Exploit:** the vacuum worker covers lunch and takes payments, and soap is refilled before opening. The bay can then reach $600 \div 12 = 50$.
> - **Subordinate:** vacuum cars only at the wash bay's pace. The vacuum worker can still handle $(600 - 110) \div 6 \approx 81$ cars.
> - **Elevate?** Not yet, since 50 exceeds 48. Spare capacity is very thin (96% utilization), so expect waits and slow backlog recovery. If customers will not tolerate them, that is a reason to consider adding capacity.
>
> **3. Extend.** Demand of 80 exceeds 50, so elevate: a second bay with its own washer allows up to 100. Then repeat. Dry and polish handles only $600 \div 8 = 75$, which is below demand. It is the new constraint, so exploit **its** lost minutes before buying anything for it.

---

### Retention Anchors

**Core primitives**

- **Focusing cycle:** identify, exploit, subordinate, elevate, repeat.
- **Exploit:** get more useful work from the constraint you already have.
- **Elevate:** add to the constraint's capacity, usually by spending money or staff time.
- **Subordinate:** other steps follow the constraint's pace and help it.

**Causal edges**

- Recovered constraint minutes → higher constraint capacity → higher system capacity.
- Release faster than the constraint can work → growing pile → longer waits, with no extra output.
- Constraint capacity raised enough → a different step, or demand, becomes the limit.

**Boundary conditions**

- If the constraint has few recoverable minutes, exploiting gains little and you move on to elevating sooner.
- If the limit is a rule (a policy constraint) or too few orders (a demand constraint), more equipment will not help.
- Capacity barely above average demand still produces queues, because arrivals and work times vary.
- Exploiting never justifies removing people's breaks or cutting safety steps.
