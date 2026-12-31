## Brokers and Gatekeepers

### Advance Organizer

You are in Chapter 6 of 9, unit 34 of 47. **Refresher from "Power Is Dependence":** someone has power over you to the degree that you need what they control and cannot easily get it elsewhere (low substitutability).

This unit answers a practical question: **where in an organization do those needs actually run?** A chart of reporting lines shows who manages whom. It does not show whom people go to when they are stuck. By the end, you will be able to take a simple log of requests for help, sketch the connections, and spot who can delay, filter, or reframe what passes between groups.

> [!question] Entry Prediction  
> A company sells commercial kitchen equipment. To cut costs, it removes the job of Rosa, a sales support coordinator who manages nobody. Sales questions for Engineering will now go through a web form and, if needed, through the two department directors, as the reporting lines suggest they should.
>
> **Predict:** What happens to the time needed to answer a customer's request for a price on a custom order? Name the cause you expect.

> [!check]- Answer & Why  
> In this invented case, the typical time rose from 2 days to 9, and a large customer order stalled.
>
> Rosa's job title described support work. Her actual place in daily work was the route between two groups. The reorganization kept the people who sign off and removed the person who carried and translated questions. If you predicted "little change, since directors can pass messages along," you relied on the reporting lines to describe the traffic.

### Concrete-to-Abstract Model

#### The case: what the chart showed

```mermaid
graph TD
    COO["Operations chief"] --> M["Marcus: Sales director"]
    COO --> N["Nina: Engineering director"]
    M --> R["Rosa: support coordinator"]
    M --> S["Sales: Ana, Ben, Carl, Gil, Hana, Tess"]
    N --> E["Engineering: Dev, Eli, Fay"]
```

According to this chart, a question from Ana in Sales to Dev in Engineering goes up to Marcus, across to Nina, and down to Dev.

#### What the request log showed

The log below covers one month before the reorganization. Each row means "the first person asked the second for help."

| Asker → person asked | Times | Asker → person asked | Times |
| --- | --- | --- | --- |
| Ana → Tess | 6 | Ana → Rosa | 8 |
| Ben → Tess | 5 | Ben → Rosa | 7 |
| Carl → Tess | 4 | Rosa → Dev | 9 |
| Gil → Tess | 4 | Rosa → Eli | 5 |
| Hana → Tess | 3 | Fay → Dev | 4 |
| Carl → Ana | 2 | Eli → Dev | 3 |
| Gil → Ben | 2 | Hana → Gil | 2 |

Each repeated connection is a **network tie**: a link between two people through which something passes, such as help, information, or favors. Here the arrow points from the asker to the helper. So the arrow shows **who depends on whom**, and the answer travels back the opposite way.

```mermaid
graph LR
    subgraph SALES["Sales"]
        Tess
        Ana
        Ben
        Carl
        Gil
        Hana
    end
    subgraph ENG["Engineering"]
        Dev
        Eli
        Fay
    end
    Ana -->|6| Tess
    Ben -->|5| Tess
    Carl -->|4| Tess
    Gil -->|4| Tess
    Hana -->|3| Tess
    Carl -->|2| Ana
    Gil -->|2| Ben
    Hana -->|2| Gil
    Ana -->|8| Rosa
    Ben -->|7| Rosa
    Rosa -->|9| Dev
    Rosa -->|5| Eli
    Fay -->|4| Dev
    Eli -->|3| Dev
```

#### The pattern underneath

A **broker** is a person whose ties connect people or groups that otherwise have little or no direct contact. Rosa is one: every logged path between Sales and Engineering runs through her.

A **gatekeeper** is a person who controls whether, when, and in what form something gets through to someone else. A gatekeeper can do three things:

| Move | Meaning | What Rosa could do |
| --- | --- | --- |
| Delay | Hold it | Leave Ben's question until Friday |
| Filter | Pass only some of it | Send Dev the large orders and drop the small ones |
| Reframe | Change how the problem is described | Turn "the customer needs a new drain" into "Sales overpromised again" |

The two roles often overlap, but they differ. **Broker** describes where someone sits. **Gatekeeper** describes what someone can control. An assistant who screens one director's email is a gatekeeper even without linking two groups.

**The rule to keep:** when traffic between groups depends on one person and there is no easy substitute route, that person has leverage over the traffic, whatever their rank.

### Worked → Faded Practice + Misconception Repair

#### Worked example: reading Rosa's log

**Step 1. Draw one arrow per row, from asker to helper.**  
*Why:* a consistent direction keeps dependence readable.

**Step 2. Box each person into a group.**  
*Why:* brokering is about what crosses between groups, so you need the edges of each group.

**Step 3. Find the arrows that cross a box.**  
Ana and Ben ask Rosa, and Rosa asks Dev and Eli. No one in Sales asks anyone in Engineering directly. Neither director appears in the log.  
*Why:* these crossings are the actual routes observed.

**Step 4. Cover one person with your thumb.**  
Cover Rosa, and Sales has no logged path to Engineering. Cover Tess instead, and Sales stays connected: Hana can still reach Gil, then Ben, then Rosa.  
*Why:* this tests substitutability, meaning whether another route already exists.

**Step 5. Name concrete ways to delay, filter, or reframe.**  
These are the three entries in the table above.  
*Why:* "Rosa is important" cannot be checked. "Rosa decides which questions reach Dev" can.

**Step 6. Separate what you saw from what you inferred.**  
The log shows who asked whom. It does not show that Rosa ever held back or distorted anything. Her position gives her the **opportunity**, which is different from evidence of **use**. The log also misses hallway and lunch conversations.

The slowdown could also have a rival explanation, such as a surge in orders. To tell them apart, compare request types. If only Sales-to-Engineering questions slowed, losing Rosa is the better explanation. If all work slowed, suspect the surge.

#### Misconception repair

**"Information flows along reporting lines."** The chart routed questions through Marcus and Nina, yet the log shows no help requests to either. The chart still matters, because it shows formal authority, such as who can sign off. It is just a poor record of daily traffic. The new web form supplied a channel, but a form does not know whom to chase or how to turn a customer's wording into an engineering question.

**"The person with the most contacts is always the most powerful."** Tess has five contacts, and Rosa has four. Tess receives 22 requests, and Rosa receives 15 from Sales. Tess may well have real informal influence inside Sales. But removing her leaves the route to Engineering intact, while removing Rosa breaks it. Count contacts, then ask **what depends on each one and what other route exists**.

#### Faded practice: the statement that backfired

A food company announces, "We have received no reports of glass in our jars." Two days later, customers publish complaint emails sent two weeks earlier. All names and details are invented.

| Asker → person asked | Times |
| --- | --- |
| Jo (customer service) → Marco (shift lead) | 12 |
| Kim (customer service) → Marco | 10 |
| Lee (customer service) → Marco | 9 |
| Jo → Kim | 5 |
| Marco → Sam (quality lab) | 2 |
| Uma (quality lab) → Sam | 6 |
| Pat (writes public statements) → Marco | 3 |

Steps 1 to 3 are done: the groups are Customer Service (including Marco), Quality, and Communications. The crossing ties are Marco → Sam and Pat → Marco.

> [!question] Complete steps 4 to 6  
> 4. Cover Marco. What gets cut off?  
> 5. Give one way he could have delayed, filtered, or reframed the glass complaints.  
> 6. What does this log **not** prove? Name one record you would check.

> [!check]- Answer & Why  
> **Step 4:** Customer Service loses its logged path to Quality, and Pat loses the path to both. Marco is a broker among all three groups.
>
> **Step 5:** He could have held complaints until he had several (delay), sent only those with photos to Sam (filter), or recorded them as "packaging feedback" (reframe). He might also have told Pat "nothing confirmed," which Pat shortened to "no reports." That drops the hedge and changes the claim, and it would be a change made at Pat's step, not Marco's.
>
> **Step 6:** The log does not prove that Marco did any of this. Many requests coming in and few going to the lab could mean he filtered them, or that most were routine questions he could answer himself. Check the dated complaint records: which mentioned glass, when Marco received them, what he sent Sam, and what he told Pat.
>
> **Why it matters:** blaming "the communications team's wording" alone would leave the narrow route in place. A useful repair adds a second path, for example requiring any safety complaint to go to both Marco and the lab the same day.

### Go-Betweens Have Interests Too

Recall the agent from "The Agent Who Wants You to Say Yes." A broker may also know more than either side and have a personal incentive. An account manager paid only when a deal closes may soften a client's firm refusal into "a few concerns."

So ask two questions about any go-between: **What passes through them?** and **What are they rewarded or blamed for?**

A helpful broker can find a trade that benefits both sides, but the gains still have to be divided, and the broker may influence who claims more. A well-reasoned memo also achieves little if it stops with a gatekeeper who has a reason not to pass it on.

### Exit Check (Production & Transfer)

> [!question] A deadlocked supply deal  
> A buyer wants 1,000 units in 4 weeks. The supplier says 7 weeks. Nadia, the supplier's sales representative, is paid only if the deal closes. Jonas, in the buyer's operations team, has told Nadia that only 200 units are urgent.
>
| Asker → person asked | Times |
| --- | --- |
| Iris (buyer purchasing) → Nadia | 8 |
| Jonas (buyer operations) → Nadia | 3 |
| Nadia → Oscar (supplier factory manager) | 5 |
| Rui (buyer) → Iris | 6 |
| Sara (buyer) → Iris | 5 |
| Tom (buyer) → Iris | 4 |
| Jonas → Iris | 4 |
| Vic (factory planner) → Oscar | 4 |
>
> 1. Sketch the ties. Who can delay, filter, or reframe what passes between buyer and factory?
> 2. Explain why the person with the most contacts is not the key link here.
> 3. Nadia wants the deal to close. Why might Jonas's message still fail to reach Oscar intact?
> 4. Propose one test and one action, without accusing anyone.

> [!check]- Answer & Why  
> **1. Nadia** is the only logged route between the buyer and the factory. She can delay Jonas's update, pass on "4 weeks" without "200 urgent units," or describe the problem as "the buyer is being rigid."
>
> **2.** Iris has five contacts (Rui, Sara, Tom, Jonas, Nadia), while Nadia has three (Iris, Jonas, Oscar). Iris may matter greatly inside the buyer's company, but she has no logged tie to the factory.
>
> **3.** Wanting a close does not guarantee accurate relaying. Nadia might fear that offering a split delivery reopens the price, or she may not see that the detail matters. These are possibilities to test. The log establishes neither motive nor conduct.
>
> **4. Test:** ask Oscar, through a message Nadia is included on, "Could you deliver 200 units by week 4 and the rest later?" If this is news to him, the detail had not reached him. If he has already considered it and cannot do it, a real capacity limit is the stronger explanation. **Action:** hold a short call with Jonas, Oscar, and Nadia. This creates a direct tie while giving Nadia a face-saving role. Even if a split delivery works, price and extra shipping costs still have to be negotiated.

### Retention Anchors

**Core ideas**

- A **network tie** is a connection through which help, information, or favors pass.
- A **broker** connects people or groups with little or no other contact.
- A **gatekeeper** can delay, filter, or reframe what gets through.

**Cause and effect**

- Groups rely on one link → few substitutes → leverage for the person in that position.
- That link is removed without a replacement → requests stall or lose meaning.
- A go-between has a personal incentive → check what they pass on and how they describe it.

**Limits**

- A request log shows asking, not motives or misconduct.
- A short log can miss rare but important ties and informal conversations.
- A broker's leverage shrinks when a second usable route appears.
- Contact count alone does not measure power.
- Reporting lines show formal authority, which still counts, but they do not show all the traffic.
