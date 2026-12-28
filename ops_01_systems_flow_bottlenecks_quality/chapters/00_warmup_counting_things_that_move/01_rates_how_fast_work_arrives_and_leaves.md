## Rates: How Fast Work Arrives and Leaves

### Advance Organizer

**Goal.** By the end of this unit you can turn "minutes per order" into "orders per hour", and find a quantity, a rate or a time when you know the other two.

**What you need already:**

- **Whole-number and decimal arithmetic:** you can work out values such as $60 \div 2.5 = 24$.
- **Rearranging one equation:** if $a = b \times c$, you can divide both sides by $c$ to get $b = a \div c$.

**When to use this procedure:** whenever something is counted against a clock, such as drinks made, people joining a line, forms filled in or photos processed. Unless a problem says otherwise, assume a **steady pace** (every item takes the same time) and **one item at a time**.

> [!question] Entry Prediction  
> A drink stall has one worker who takes **4 minutes to make each order**. At lunchtime, **18 new orders come in every hour**.
>
> Can the worker finish orders as fast as they come in? Write down your answer and the two numbers you compared.

> [!check]- Answer & Why  
> **No.** The worker finishes 15 orders in an hour, and 18 come in during that hour.
>
> The tempting shortcut is to compare 4 with 18. Those numbers answer different questions. The 4 counts **minutes for one order**, while the 18 counts **orders in one hour**. You can compare them only after both describe the same thing: orders per hour.

### Conceptual Why + Worked Example

#### Start by watching the clock

Follow the worker from the moment the first order is started.

| Minutes passed | 0 | 4 | 8 | 12 | 20 | 40 | 60 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Orders finished | 0 | 1 | 2 | 3 | 5 | 10 | 15 |

Every 4 minutes adds one finished order. To find how many orders fit into an hour, ask how many 4-minute blocks fit into 60 minutes.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 150" role="img" aria-label="One hour cut into 15 equal blocks of 4 minutes, each block holding one order">  
<title>One hour at 4 minutes per order (svg_diagram)</title>  
<text x="330" y="24" text-anchor="middle" font-size="15" fill="currentColor">One hour at 4 minutes per order (svg_diagram)</text>  
<rect x="30" y="50" width="600" height="40" fill="none" stroke="currentColor" stroke-width="2" />  
<path d="M70 50V90 M110 50V90 M150 50V90 M190 50V90 M230 50V90 M270 50V90 M310 50V90 M350 50V90 M390 50V90 M430 50V90 M470 50V90 M510 50V90 M550 50V90 M590 50V90" stroke="currentColor" stroke-width="1" fill="none" />  
<g font-size="13" text-anchor="middle" fill="currentColor">  
<text x="50" y="75">1</text><text x="90" y="75">2</text><text x="130" y="75">3</text><text x="170" y="75">4</text><text x="210" y="75">5</text><text x="250" y="75">6</text><text x="290" y="75">7</text><text x="330" y="75">8</text><text x="370" y="75">9</text><text x="410" y="75">10</text><text x="450" y="75">11</text><text x="490" y="75">12</text><text x="530" y="75">13</text><text x="570" y="75">14</text><text x="610" y="75">15</text>  
<text x="50" y="108">4 min</text>  
<text x="30" y="132">0 min</text>  
<text x="630" y="132">60 min</text>  
<text x="330" y="132">60 ÷ 4 = 15 orders</text>  
</g>  
</svg>

#### Name what you just did

A **rate** is how many of something happen in **one** unit of time. The word **per** means "for each one", so "15 orders per hour" means 15 orders for each hour.

The same pace can be described in two ways:

| Description | Question it answers | Stall value | A faster worker has |
| --- | --- | --- | --- |
| **Time per item** | How long does one order take? | 4 minutes per order | a **smaller** number |
| **Items per time** (a rate) | How many orders in one unit of time? | 0.25 orders per minute | a **bigger** number |

To get from one to the other, **divide 1 by the number** and swap the units. If 4 minutes make 1 order, then 1 minute makes $1 \div 4 = 0.25$ of an order.

#### Change the time unit

**Unit conversion** means writing the same amount or pace using a different unit. An hour holds 60 minutes, so an hour fits 60 times as much work as a minute:

$$
\frac{0.25 \text{ orders}}{1 \text{ min}} \times \frac{60 \text{ min}}{1 \text{ h}} = 15 \text{ orders per hour}
$$

The fraction $\frac{60 \text{ min}}{1 \text{ h}}$ equals 1, because its top and bottom are the same length of time. Multiplying by it changes the units but not the pace. "min" appears once on the bottom and once on the top, so it cancels.

#### From counting to one equation

At 15 orders per hour, repeated counting gives:

| Hours | Count the orders | Shorter way |
| --- | --- | --- |
| 1 | 15 | $15 \times 1$ |
| 2 | 15 + 15 = 30 | $15 \times 2$ |
| 3 | 15 + 15 + 15 = 45 | $15 \times 3$ |

Adding the same rate once for each hour is multiplication:

$$
\text{quantity} = \text{rate} \times \text{time}
$$

Rearranging gives the other two forms:

$$
\text{rate} = \frac{\text{quantity}}{\text{time}} \qquad \text{time} = \frac{\text{quantity}}{\text{rate}}
$$

```mermaid
flowchart TD
    A["Read the given pace"] --> B{"Which form is it?"}
    B -->|"Time per item"| C["Divide 1 by it to get items per time"]
    B -->|"Items per time"| D["It is already a rate"]
    C --> E["Convert to the time unit you need"]
    D --> E
    E --> F{"What is unknown?"}
    F -->|"Quantity"| G["rate × time"]
    F -->|"Time"| H["quantity ÷ rate"]
    F -->|"Rate"| I["quantity ÷ time"]
```

#### Complete worked example: the print desk

A print desk takes **2.5 minutes to make one booklet**. Requests for booklets come in at **0.3 per minute**.

**(a) How many booklets can the desk finish per hour?**

$$
\frac{1 \text{ booklet}}{2.5 \text{ min}} \times \frac{60 \text{ min}}{1 \text{ h}} = 24 \text{ booklets per hour}
$$

*Why:* 2.5 is a time per item, so it goes on the **bottom** of the rate. Multiplying by 60 then changes "per minute" into "per hour".

**(b) Is the desk faster than the requests?**

$$
0.3 \times 60 = 18 \text{ requests per hour}
$$

Since 24 is greater than 18, the desk can finish booklets faster than requests come in.

*Why:* both numbers now count booklets per hour. Comparing 2.5 with 0.3 would compare minutes per booklet with booklets per minute.

**(c) How many booklets can it make in 2.5 hours?**

$$
24 \times 2.5 = 60 \text{ booklets}
$$

*Why:* the rate is per hour and the time is in hours, so the units match.

**(d) How long do 84 booklets take?**

$$
84 \div 24 = 3.5 \text{ hours} = 3 \text{ hours } 30 \text{ minutes}
$$

*Why:* each hour covers 24 booklets, so we ask how many groups of 24 are in 84. The 0.5 means half an hour, which is 30 minutes, not 50.

**Check:** $84 \times 2.5 = 210$ minutes, and 210 minutes is 3.5 hours.

### Faded Example

Two teams pack relief bags, each team working on its own.

- **Team A** takes **1.2 minutes per bag**.
- **Team B** packs **0.9 bags per minute**.

> [!question] Fill in the blanks
>
> 1. Team A is given as a time per item. Its rate per hour is $60 \div 1.2 = $ ______ bags per hour.
> 2. Team B is already a rate. Per hour it is $0.9 \times$ ______ $=$ ______ bags per hour.
> 3. The faster team is ______ , because ______ .
> 4. For Team A to pack 175 bags: time $=$ ______ $\div$ ______ $=$ ______ hours.
> 5. In 2.5 hours, Team B packs ______ bags.

> [!check]- Answer & Why
>
> 1. **50 bags per hour.** This counts how many 1.2-minute blocks fit into 60 minutes.
> 2. $0.9 \times 60 = $ **54 bags per hour.** Each of the 60 minutes adds 0.9 of a bag.
> 3. **Team B**, because 54 is more than 50 in the same hour. The raw numbers 1.2 and 0.9 mislead, since one is minutes per bag and the other is bags per minute.
> 4. $175 \div 50 = $ **3.5 hours** (3 hours 30 minutes). Divide the quantity by the rate to find how many hours' worth of packing it is.
> 5. $54 \times 2.5 = $ **135 bags.** The rate and the time both use hours.

### Boundary Conditions & Failure Modes

The equation is simple. Most mistakes come from using it where its assumptions do not hold.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| **Several items are made at once.** An oven bakes 12 buns together in 20 minutes. | $60 \div 20 = 3$ counts batches per hour, not buns. | Count what comes out in each time block: $12 \times 3 = 36$ buns per hour. |
| **Several workers.** Two people each take 4 minutes per order. | One order still takes 4 minutes, but the pair finishes more than 15 per hour. | Add their rates: $15 + 15 = 30$ orders per hour, if they do not get in each other's way. |
| **The pace changes.** 15 per hour for 1 hour, then 12 per hour for 2 hours. | No single rate covers all 3 hours as given. | Work out each stretch and add: $15 + 24 = 39$. |
| **There is nothing to work on.** Only 6 orders come in during an hour. | The worker does not finish 15. | Read 15 per hour as the pace **while there are orders to make**. |
| **Part of an item.** 10 minutes at 4 minutes per order. | The equation gives 2.5 orders. | Only 2 orders are finished, and the third is half made. |
| **"Per day" is unclear.** | A day could mean 8 working hours or 24 hours. | State the hours before converting. |

Time per item is also different from the time you spend waiting in a line. The stall's 4 minutes covers making your order, not the time you stand behind other people.

### Exit Check (Unassisted Problem & Transfer)

Try both without looking back.

> [!question] Unassisted Problem  
> A clerk takes **90 seconds to process one form**. An office receives **360 forms in an 8-hour day**, at a steady pace.
>
> 1. How many forms per hour can the clerk process?
> 2. How many forms per hour come in?
> 3. How long would the clerk need to process one day's forms?

> [!check]- Answer & Why
>
> 1. **40 forms per hour.** 90 seconds is 1.5 minutes, and $60 \div 1.5 = 40$. You can also use seconds: $3600 \div 90 = 40$.
> 2. **45 forms per hour.** $360 \div 8 = 45$. Here you know a quantity and a time, so divide to get the rate.
> 3. **9 hours.** $360 \div 40 = 9$. This is longer than the 8-hour day, which agrees with forms coming in faster (45 per hour) than the clerk processes them (40 per hour).

> [!question] Transfer: a software report  
> A teammate writes: "The old program took **0.25 seconds per photo**. The new one does **5 photos per second**. We went from 0.25 to 5, so it is **20 times faster**."
>
> Is the claim right? How long does each version take to process 9,000 photos?

> [!check]- Answer & Why  
> **The claim is wrong.** It divides items per second by seconds per item. The old rate is $1 \div 0.25 = 4$ photos per second. The new rate is 5 photos per second, so it is $5 \div 4 = 1.25$ times as fast.
>
> - Old: $9000 \div 4 = 2250$ seconds, which is **37.5 minutes**.
> - New: $9000 \div 5 = 1800$ seconds, which is **30 minutes**.
>
> A version that really was 20 times faster would process $4 \times 20 = 80$ photos per second.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| "minutes per ___" | It is a time per item. Divide 1 by it to get a rate. |
| Two paces to compare | Write both as items per the **same** time unit. |
| "How many?" | rate × time |
| "How long?" | quantity ÷ rate |
| "How fast?" | quantity ÷ time |

**What always holds**

- **quantity = rate × time**, when the pace is steady and the time units match.
- A faster pace means **less** time per item and **more** items per time.
- Converting units changes the numbers used to describe a pace, not the pace itself.

**Common error traps**

- Treating 4 minutes per order as 4 orders per minute.
- Comparing a per-minute number with a per-hour number.
- Reading 3.5 hours as 3 hours 50 minutes.
- Dividing 1 by a batch's baking time and forgetting how many items are in the batch.

**One-line memory check:** before comparing or calculating, say the units aloud: "___ **per** ___."
