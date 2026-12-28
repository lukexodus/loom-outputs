---
deck: Learning::ops_01_systems_flow_bottlenecks_quality
tags: [weave, ch01]
status: draft
---

Q: [When Lines Explode / Coffee Counter] A barista served only 9 customers in the past hour. Why doesn't this show that capacity is 9 per hour?
A: The barista may have run out of customers. Served count is limited by demand as well as capacity.
Extra: Served reveals capacity only when there is enough waiting work to keep the counter busy throughout.

---

Q: [When Lines Explode / Coffee Counter] Each order takes 90 seconds at a single counter, and 50 customers arrive per hour. How fast does the line grow?
A: By 10 customers per hour.
Extra: Flip time per item into a rate first: $c = 3600 / 90 = 40$ per hour.

---

Q: [When Lines Explode / Coffee Counter] A line is long right now. Why is that not enough to conclude the staff are slow?
A: Line length is backlog accumulated over time, not a measure of current service speed.
Extra: A fast counter can still hold a long line left over from an earlier burst.

---

Q: [When Lines Explode / After the Rush] A rush leaves 30 people waiting, then arrivals fall to exactly equal capacity. What happens to the line under steady rates with no walkouts?
A: It stays at 30.
Extra: Draining an existing line requires capacity above arrivals.

---

Q: [When Lines Explode / Flat Line] A line holds steady even though more people arrive than the counter can serve. What should you check?
A: Whether people are giving up and leaving.
Extra: A flat line can mean arrivals equal departures of all kinds, including walkouts.

---

Q: [When Lines Explode / Line Update] A step starts with 2 waiting, gets 5 arrivals and has capacity for 20, with no walkouts. How many are served?
A: 7.
Extra: Served cannot exceed capacity or the number of people there, so the line never goes below zero.

---

Q: [When Lines Explode / Nearly-Full Systems] Under steady rates, why can't a system at 100% utilization clear a surprise backlog?
A: All capacity is consumed by ordinary arrivals, leaving none for the backlog.
Extra: Spare capacity = capacity − arrival rate, which is zero here.

---

Q: [When Lines Explode / Nearly-Full Systems] With fixed capacity, why does moving from 90% to 95% utilization double the recovery time for the same backlog?
A: Spare capacity halves, from 10% of capacity to 5%.
Extra: Recovery time depends on the room left over, not on the size of the utilization step.

---

Q: [When Lines Explode / Recovery Time] A desk can handle 60 requests per hour, receives 54 per hour and has a backlog of 30. How long until the backlog clears?
A: 5 hours.
Extra: $30 / (60 - 54) = 5$, assuming both rates stay steady.

---

Q: [When Lines Explode / Repeated Surprises] A team finishes 100 tickets daily and normally receives 95. An extra 20 arrive every 2 days. What happens to the backlog over time?
A: It climbs by about 10 every 2 days.
Extra: Two days provide only 10 spare tickets of capacity against a 20-ticket surprise.

---

Q: [When Lines Explode / Same Average] A counter handles 10 per hour. From an empty start, 4 arrive in hour one and 16 in hour two. Why are 6 still waiting despite an average of 10?
A: Six units of capacity were lost in hour one and could not be used in hour two.
Extra: Idle capacity cannot be saved for later.

---

Q: [When Lines Explode / Order of Arrivals] Capacity is 10 per hour and the start is empty. How does receiving 16 then 4, instead of 4 then 16, change the line after two hours?
A: It ends at 0 instead of 6.
Extra: The early surplus waits and keeps the counter busy in hour two, so timing matters even with identical totals.

---

Q: [When Lines Explode / Sources of Unevenness] Patients arrive exactly every 10 minutes, most consults take 8 minutes, but some take 25. Which kind of variability creates the waiting?
A: Service-time variability.
Extra: Evenly spaced arrivals can still stack up behind an unusually long job.

---

Q: [When Lines Explode / Three Gauges] "A repair shop has 40 phones inside at noon." Is this throughput, WIP or flow time?
A: WIP.
Extra: WIP is a stock counted at an instant, whereas throughput is a rate measured over a window.

---

Q: [When Lines Explode / Exit Spacing] A repaired phone leaves the shop every 10 minutes. Why doesn't this mean each phone spends 10 minutes there?
A: Exit spacing describes how often finishes occur, while many phones may be inside at once.
Extra: Flow time follows one item from entry to exit.

---

Q: [When Lines Explode / Starting More Work] All workers are fully busy and a manager releases more jobs into the shop. Which rises, WIP or throughput?
A: WIP.
Extra: More starts can raise throughput only when there is idle capacity for them to use.

---

Q: [When Lines Explode / Flow Time] Why can average flow time for finished items look healthy while some work is badly stuck?
A: Unfinished items are not yet in the flow-time figures.
Extra: Also check the age of items still inside.

---

Q: [When Lines Explode / Boundary] Why is it wrong to combine WIP for a whole repair shop with throughput measured at its testing bench?
A: The two gauges describe different boundaries.
Extra: WIP, throughput and flow time must refer to the same start and end points.

---

Q: [When Lines Explode / Item-Minutes] Why does $\text{WIP} = \text{throughput} \times \text{flow time}$ hold without knowing the arrival pattern?
A: It counts the same total item-minutes in two ways, by item and by time.
Extra: Use long-run or boundary-matched averages with one boundary, one window and consistent units.

---

Q: [When Lines Explode / Using the Flow Relation] An office averages 24 applications inside and completes 8 per day in steady operation. What is the average time an application spends there?
A: 3 days.
Extra: $\text{flow time} = \text{WIP} / \text{throughput}$, with every entry eventually leaving by completion.

---

Q: [When Lines Explode / Matching Units] A step completes 30 items per hour, and each spends an average of 20 minutes inside. What is average WIP?
A: 10 items.
Extra: Convert 20 minutes to $1/3$ hour before multiplying.

---

Q: [When Lines Explode / Averages] The average repair flow time is 3 days. Why shouldn't you promise a particular customer exactly 3 days?
A: An average does not describe the wait of any one item.
Extra: Individual times can differ widely around the same average.

---

Q: [When Lines Explode / All Exits] A queue averages 20 people, with 8 served and 2 walking out per hour in steady operation. What is the average time inside across everyone who leaves?
A: 2 hours.
Extra: Exit throughput is 10 per hour; this average does not give the time for served customers alone.

---

Q: [When Lines Explode / Growing Queue] Why is current WIP divided by the current exit rate unreliable for predicting flow time while a queue is rapidly growing?
A: Conditions are changing, so the snapshot values are not matching averages for the items being predicted.
Extra: Apply the shortcut to reasonably steady flow, not to a queue that is still building or draining.
