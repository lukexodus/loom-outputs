---
deck: Learning::ops_01_systems_flow_bottlenecks_quality
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / Forward pass] A task needs two predecessors, finishing on day 6 and day 9. When can it start at the earliest, and why?
A: Day 9, because it needs both inputs, so the later one controls.
Extra: Going forward, take the largest incoming finish. Assumes days are counted as elapsed time, so day 9 means 9 days have passed.

---

Q: [Ch06 / Backward pass] A task feeds two successors whose latest starts are day 12 and day 15. What is its latest finish?
A: Day 12.
Extra: Finishing later than the smallest outgoing start would delay the tighter successor, and with it the end date.

---

Q: [Ch06 / Critical path] A project has two parallel paths: one 9-day task, and a 5-day task followed by a 6-day task. A manager wants to shorten the 9-day task. What happens to the end date?
A: Nothing. The 11-day path controls it.
Extra: Criticality belongs to the longest path, not to the longest single task.

---

Q: [Ch06 / Path shift] The two full paths through a project take 15 and 13 days. You cut 5 days from a task found only on the 15-day path. How many days does the project save?
A: 2 days.
Extra: The path now takes 10 days, so the 13-day path takes control.

---

Q: [Ch06 / Slack] A task has 4 days of slack and slips 6 days, with no other changes. How late is the project?
A: 2 days.
Extra: For a single slip, delay is slip minus slack, never below zero.

---

Q: [Ch06 / Shared slack] Tasks A then B form a chain, and each shows 4 days of slack. Both slip 3 days. Why is the project 2 days late?
A: The two tasks share the same 4 days, and together they used 6.
Extra: Slack shown on tasks in one chain cannot simply be added together.

---

Q: [Ch06 / Merge-point delay] Three independent paths must all arrive for a step to start. Each has an 80% chance of being on time. What is the chance the step can start on time?
A: About 51% (0.8 × 0.8 × 0.8).
Extra: Independence permits the multiplication; paths with shared causes need a different calculation.

---

Q: [Ch06 / Merge averages] Two independent paths each take 4 or 6 days with equal chance. Why does their merge start later than day 5 on average?
A: It starts on day 4 only if both take 4 days, so the average start is day 5.5.
Extra: A merge takes the later arrival, so one path's early finish cannot offset the other's late one.

---

Q: [Ch06 / Early finishes] A task finishes 2 days early, but the next task has a fixed start date. What happens to the gain?
A: It is lost, because the successor does not start sooner.
Extra: Lateness can still travel downstream, so fixed starts let delays accumulate while gains disappear.

---

Q: [Ch06 / Padding] Why can a plan with extra time on every task still finish late?
A: Unused early time is not passed on, while overruns beyond the padding are.
Extra: Protection helps the project only when whichever step needs it can use it.

---

Q: [Ch06 / Multitasking] One person has two projects of 10 work-days each. With no switching cost, what changes if they alternate daily instead of doing one and then the other?
A: The first finish moves from day 10 to day 19; the second stays at day 20.
Extra: Each project's span now contains the other's work, although total effort is unchanged.

---

Q: [Ch06 / Switching cost] How does switching cost differ from the delay caused by interleaving itself?
A: Switching cost adds reloading work; interleaving stretches each project's span even when reloading takes no time.
Extra: Frequent switching with a reload cost therefore hurts in two ways.

---

Q: [Ch06 / Active-project cap] A team is at its active-project limit and someone idle proposes starting another "to get ahead." What should the team try first?
A: Help finish an open project before pulling the next one.
Extra: Starting adds no capacity; if nobody can help because of a real constraint, check the limit and the work mix.

---

Q: [Ch06 / Critical chain] What does a critical chain account for that a task-dependency-only critical path leaves out?
A: Waiting for shared people or other shared resources.
Extra: Two tasks with no output dependency must still queue if both need the same specialist.

---

Q: [Ch06 / Chain revision] A specialist is newly assigned to tasks on two parallel paths. Why must you recheck the longest chain?
A: Those tasks may now have to run one after the other, creating a longer chain.
Extra: Changes to staffing can move the constraint even when task estimates stay the same.

---

Q: [Ch06 / Pooled buffer] Why pool safety time into a project buffer instead of hiding it inside each task?
A: Any delayed task on the chain can draw on it, and its use is visible.
Extra: A pooled buffer is weaker protection when many delays share one cause, and it is never a guarantee.

---

Q: [Ch06 / Buffer signal] A project has used 60% of its buffer with 30% of the critical chain done. What does this signal?
A: Buffer use is running well ahead of progress, so investigate, or act if the agreed limit is crossed.
Extra: The buffer percentage means little without the chain progress it is compared against.

---

Q: [Ch06 / Constraint] A shared specialist is limiting the schedule. What should you try before paying for more of that capacity?
A: Make better use of the specialist's existing time.
Extra: For example, remove work others can do; expand only if the constraint still limits the date.

---

Q: [Ch06 / Onboarding vs coordination] After adding people to a late project, which drag mainly fades with time and which can persist?
A: Teaching newcomers mainly fades; coordinating the larger team can persist.
Extra: Judge an added person by the net sound work returned before the deadline.

---

Q: [Ch06 / Late hiring] When is adding people to a late project likely to make it later?
A: When teaching and coordination cost more sound work before completion than the newcomers return.
Extra: This is conditional: independent, quick-to-learn work with enough time left can still benefit.

---

Q: [Ch06 / Schedule pressure] A rush causes many items to be marked done, but checks were skipped. Why might the remaining pile grow later?
A: Flaws surface as rework and return items to the to-do pile.
Extra: The apparent gain arrives before the cost, which can tempt a team to push even harder.

---

Q: [Ch06 / Progress measure] "Items marked done" versus "sound work": which shows whether a rescue is working, and why?
A: Sound work, because flawed items still have work left in them.
Extra: A rising done count can hide a growing backlog of undiscovered rework.
