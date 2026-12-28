---
deck: Learning::ops_01_systems_flow_bottlenecks_quality
tags: [weave, ch00]
status: draft
---

Q: [Ch00 / Rates] A clerk takes 4 minutes per order, one order at a time, without pause. What is the hourly rate?
A: 15 orders per hour.
Extra: "Minutes per order" is time per item, so invert it (¼ order per minute) before scaling to an hour.

---

Q: [Ch00 / Rates] Station A finishes one item every 90 seconds, and Station B finishes 35 items per hour. Which is faster?
A: Station A, at 40 items per hour.
Extra: Paces are comparable only when both are items per the same time unit.

---

Q: [Ch00 / Rates] An oven bakes 12 muffins per batch, each batch takes 20 minutes, and batches run back to back. What is the muffin rate per hour?
A: 36 muffins per hour.
Extra: 1 ÷ 20 gives batches per minute, so you must still multiply by the batch size.

---

Q: [Ch00 / Rates] You must process 105 forms at a steady 30 per hour. How long will it take, in hours and minutes?
A: 3 hours 30 minutes.
Extra: 105 ÷ 30 = 3.5 hours, and the 0.5 is half of 60 minutes, not 50 minutes.

---

Q: [Ch00 / Rates] Why does rewriting 30 items per hour as 0.5 items per minute not describe a slower process?
A: The number and the time unit change together, so the pace is identical.
Extra: A smaller number means a slower pace only when the units match.

---

Q: [Ch00 / Work Paths] Why can an organization chart mislead you about how a request gets completed?
A: It shows reporting lines, not the steps and handoffs the work actually goes through.
Extra: Pick one work item and follow what is done to it and who holds it.

---

Q: [Ch00 / Work Paths] One barista takes a payment and then pours that customer's drink. Has a handoff occurred between those actions?
A: No. It is a new step, but the same person still holds the work.
Extra: A step changes what is done to the item, while a handoff changes who has it.

---

Q: [Ch00 / Work Paths] A help desk receives 50 requests today and finishes 32 of today's requests. What is today's demand?
A: 50 requests.
Extra: Demand is what was asked for, so counting only completions hides unfinished work.

---

Q: [Ch00 / Work Paths] The same three people now check an order's details before preparing it instead of afterward. Has the work path changed?
A: Yes, the order of steps has changed.
Extra: A path is defined by what happens to the work and in what sequence, not by the staff roster.

---

Q: [Ch00 / Stocks and Flows] Why can a backlog keep growing while arrivals are falling?
A: Arrivals can fall and still exceed departures.
Extra: The sign of inflow minus outflow sets the direction, not the trend in inflow alone.

---

Q: [Ch00 / Stocks and Flows] A waiting line measures 10 people both at the start and at the end of an hour. Why can't you conclude that nothing moved?
A: Equal numbers of people may have joined and left.
Extra: A stock records how much is there, not how much passed through.

---

Q: [Ch00 / Stocks and Flows] Tickets arrive at 3 per 15 minutes and are closed at 10 per hour, both steadily. What is the net flow?
A: +2 tickets per hour.
Extra: Convert arrivals to 12 per hour before subtracting outflow.

---

Q: [Ch00 / Stocks and Flows] An upstream step is sped up, but the next step is already working at its limit. What changes?
A: The pile before the limited step grows faster, while finished output does not rise.
Extra: This holds as long as the downstream limit stays the same.

---

Q: [Ch00 / Update Rules] A period starts with 2 waiting, 3 arrive before service, and up to 8 can be served. What are Out and End?
A: Out = 5 and End = 0.
Extra: Actual Out cannot exceed Start + In, however much capacity is available.

---

Q: [Ch00 / Update Rules] Starting empty, with capacity for 10 per period, 4 arrive in period 1 and 16 in period 2, each before service. How many remain?
A: 6.
Extra: Period 1's unused capacity cannot be saved, so subtracting total capacity from total arrivals wrongly gives 0.

---

Q: [Ch00 / Update Rules] Why must an update rule state whether arrivals come before or after service in each period?
A: It determines whether new arrivals can be served in that same period.
Extra: Starting empty with 5 arrivals and enough capacity, End is 0 if they arrive first and 5 if they arrive after service.

---

Q: [Ch00 / Update Rules] A recorded stock calculation produces −3 physical items. Why not immediately replace it with zero?
A: The negative result may reveal bad records or a wrong rule.
Extra: A zero guard can hide errors, and some quantities (such as an overdraft balance) can meaningfully be negative.

---

Q: [Ch00 / Change Graphs] A backlog graph is still high but sloping downward. What is happening?
A: The backlog is large but shrinking because outflow exceeds inflow.
Extra: Height shows the amount now, while slope shows the direction of change.

---

Q: [Ch00 / Change Graphs] A pile starts empty. Inflows over four steps are 9, 8, 6 and 3, with 5 leaving each step. After which step is the pile largest?
A: After step 3.
Extra: The pile rises while inflow exceeds outflow, even though inflow has been falling since step 1.

---

Q: [Ch00 / Change Graphs] On a stock graph with equal time steps, how do the steepest climb and the highest point differ in meaning?
A: The steepest climb is the fastest net build-up, while the highest point is the largest amount.
Extra: A stock can continue rising after its fastest growth has passed.

---

Q: [Ch00 / Typical Values] Job times are 2, 3, 3, 4 and 18 minutes. Why is the average (6) well above the median (3)?
A: The one long job raises the total, but barely affects which value is in the middle.
Extra: The median describes the middle case, while the average shares the whole total equally.

---

Q: [Ch00 / Typical Values] To estimate the total work time for many similar jobs, should you multiply the job count by the average or the median?
A: The average.
Extra: Average × count rebuilds the total, provided future jobs resemble the recorded ones.

---

Q: [Ch00 / Spread] Task times are 5, 5, 5, 5 on Line A and 2, 2, 8, 8 on Line B. With a 7-minute limit, why is "both average 5" not enough?
A: Line B exceeds the limit on half its tasks, while Line A never does.
Extra: An average can stay within a limit while individual values cross it.

---

Q: [Ch00 / Spread] The lists 1, 5, 5, 5, 9 and 1, 1, 5, 9, 9 both have a range of 8. What does the range fail to show?
A: How the values are arranged between the extremes.
Extra: The range uses only the largest and smallest values.

---

Q: [Ch00 / How Often] In a long, representative record, 15% of orders need rework. About how many of the next 200 should you plan for?
A: About 30.
Extra: This is an expected count, not a guarantee, and it assumes conditions stay the same.

---

Q: [Ch00 / How Often] Why can 2 late jobs out of 5 be a poor estimate of how often jobs are late in the long run?
A: With so few tries, one different outcome shifts the percentage by 20 points.
Extra: More tries under unchanged conditions tend to give a steadier estimate.
