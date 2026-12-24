## Chapter 2 Synthesis: Schemas, Grain, and History

The chapter comes down to one question: **can you still get a correct answer later, after data has been resent, things have changed and code has been upgraded?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Something happens"] --> B["Declare the grain"]
    B --> C["Assign stable event ID and event time"]
    P["Producer contract check"] -->|"blocks invalid or incompatible data"| D
    C --> D["Append to event log"]
    D -->|"old bytes stay unchanged"| E["Reader uses compatible schema and defaults"]
    E --> F["Deduplicate by event ID"]
    F --> G["Fact table at one grain"]
    H["An attribute changes"] --> I["Versioned dimension: valid_from, valid_to"]
    G --> J["As-of join on event time"]
    I --> J
    J --> K["Aggregate additive measures, then compute ratios"]
    K --> L["Historical report you can trust"]
```

Each step protects against a different failure, so passing one check does not cover the others.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if confused |
| --- | --- | --- | --- |
| **A:** Event record **B:** Current-state record | You record what happened | You need how things are now | Overwriting loses history |
| **A:** Event time **B:** Arrival time | You ask when it happened | You measure delay or ingestion | Late events land in the wrong period or version |
| **A:** Event ID **B:** Entity ID (`order_id`) | You detect a resent occurrence | You group records about one thing | Deduplicating by `order_id` deletes real events |
| **A:** Fact table **B:** Dimension table | You store measurements or events | You store attributes to filter and group by | Mixed grains repeat values |
| **A:** Additive measure **B:** Non-additive measure | You can sum it across the grouping | You must recompute it from its parts | Averaged ratios get the wrong weights |
| **A:** As-of join **B:** Current-version join | You ask "what was it then?" | You ask "what is it now?" | History is silently relabeled |
| **A:** Backward compatibility **B:** Forward compatibility | New readers must read old data | Old readers must read new data | A rollout or replay breaks |
| **A:** Structural check **B:** Meaning check | You verify fields and types | You verify units and definitions | Valid-looking data gives wrong answers |

### Interleaved Practice Set

> [!question] Problem 1: The inflated revenue  
> A table receives these records. The third one listed for O1 is a resend.
>
| event_id | order | line_amount_cents | order_total_cents |
| --- | --- | --- | --- |
| e1 | O1 | 3000 | 5000 |
| e2 | O1 | 2000 | 5000 |
| e2 | O1 | 2000 | 5000 |
| e3 | O2 | 4000 | 4000 |
>
> An analyst sums `order_total_cents` and gets 19000. What is the correct revenue, and what two problems caused the error?

> [!check]- Answer & Why  
> **Correct revenue is 9000 cents:** deduplicate by `event_id`, then sum `line_amount_cents` (3000 + 2000 + 4000).
>
> 1. **Resend:** e2 is counted twice.
> 2. **Mixed grain:** an order-level total is copied onto each order line.
>
> Fixing only the resend still gives 14000. Fixing only the column choice gives 11000.

> [!question] Problem 2: The order at midnight  
> Customer C7 has two versions (all times are in one time zone):
>
> - Cebu: from `2026-01-01 00:00` to `2026-03-01 00:00`
> - Davao: from `2026-03-01 00:00` to `NULL`
>
> Order X (1500 cents) happened at `02-28 23:50` and arrived at `03-01 00:05`. Order Y (2500 cents) happened at exactly `03-01 00:00`.
>
> Which city gets each order? What goes wrong with a current-version join?

> [!check]- Answer & Why  
> **X belongs to Cebu and Y belongs to Davao.**
>
> - X is matched by event time. Its later arrival does not matter.
> - Y matches only Davao because a version includes `valid_from` and excludes `valid_to`. `BETWEEN` would match both versions and duplicate Y.
>
> A current-version join reports Davao = 4000 and Cebu = 0. The grand total is still correct, which can hide the mistake.

> [!question] Problem 3: The replay that stops  
> A new consumer expects a field called `channel`, with no default. It is deployed and replays the log from the beginning. Old records have no `channel`.
>
> What happens? What would you change, and what else must you check while old and new versions are both running?

> [!check]- Answer & Why  
> **The new reader fails on the first old record.** The stored bytes were never upgraded. If the offset cannot safely advance, the backlog grows.
>
> Give `channel` a reader default such as `"unknown"`. A default of `"web"` would invent history unless you know all old records came from the web.
>
> Also check the other direction: old readers must be able to read new records, for example by ignoring the unknown field. A default on the new reader does not guarantee this.

> [!question] Problem 4: Two lines, two payments  
> Order O9 has two order-line events (600 and 400 cents) and two payment events (700 and 300 cents). A query joins lines to payments on `order_id`, then sums both amounts.
>
> What totals appear? A teammate suggests keeping only one row per `order_id`. Is that a fix?

> [!check]- Answer & Why  
> The join creates 2 × 2 = **4 rows**, so both sums show **2000** instead of 1000.
>
> Keeping one row per `order_id` is not a fix. It discards a real line or payment. These are different events that share an entity ID.
>
> Instead, deduplicate each input by `event_id`, aggregate each to one row per order, and then join. Each side now totals 1000.

### Novel Transfer Challenge

> [!question] The offline charging station  
> An electric vehicle charging company wants March revenue and average price per kWh by district, **as districts were when each session started**.
>
> - Station S1 was in district North until `03-15 00:00`, then was reassigned to Central.
> - Session A started `03-10`: 10 kWh, 20000 centavos.
> - Session B started `03-20`: 30 kWh, 45000 centavos.
> - The charger was offline, so A arrived late and was sent twice.
> - New charger software will add a `connector_type` field.
>
> Define the grain, identity, time and history design. Then calculate the district results and the overall price per kWh, and say how to roll out the new field.

> [!check]- Answer & Why  
> **Design**
>
> - **Grain:** one record per completed charging session.
> - **Identity:** an event ID created once by the charger and reused on every resend.
> - **Time:** session start time, stored separately from arrival time.
> - **Fact:** event ID, station, start time, energy and amount charged.
> - **Dimension:** versioned station rows holding district, joined as of session start.
>
> **Results after deduplication**
>
| District | Revenue (centavos) | Energy (kWh) | Centavos per kWh |
| --- | --- | --- | --- |
| North | 20000 | 10 | 2000 |
| Central | 45000 | 30 | 1500 |
| Overall | 65000 | 40 | **1625** |
>
> The overall price is total revenue divided by total energy. Averaging 2000 and 1500 gives 1750, which wrongly gives both sessions equal weight.
>
> **Rollout**
>
> - Give `connector_type` a default of `"unknown"` in the new reader.
> - Confirm that old readers can handle the added field.
> - Have the producer check the schema and records before append.
> - Check meaning separately. If the new software silently changed the units of the amount or energy field, a structural check could still pass.
