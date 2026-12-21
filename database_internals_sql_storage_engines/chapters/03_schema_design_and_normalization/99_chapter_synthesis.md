## Chapter 3 Synthesis: Schema Design and Normalization

### Cross-Unit Mental Model Map

The chapter is one chain: **business rules** tell you what may be true, and the design makes the database hold exactly that.

```mermaid
flowchart TD
    R["Business rules"] --> E["Entities, relationships, cardinality"]
    R --> F["Functional dependencies"]
    E --> T["Tables, foreign keys, junction tables"]
    F --> K["Closures and candidate keys"]
    T --> C["Constraints reject bad states"]
    K --> C
    C -->|"rows pass, but facts may still repeat"| A["Redundancy and anomalies"]
    F -->|"determinant is not a key"| A
    A --> N["Normalize: 1NF, 2NF, 3NF, BCNF"]
    N --> L["Test each split: lossless? rules preserved?"]
    L -->|"declare keys on the pieces"| C
    L --> S["Base design: each source fact stored once"]
    S -->|"an important read costs too much"| D["Deliberate denormalization"]
    D --> U["Upkeep, staleness limit, detection query"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or suspect A when | Use or suspect B when | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **A:** cardinality / **B:** participation | You ask "at most how many?" | You ask "must there be one?" | Surprise fan-out, or rows lost in an inner join |
| **A:** foreign key / **B:** junction table | The relationship is 1:N or 1:1 | It is M:N | Comma-separated id lists, or an unwanted limit of one partner |
| **A:** pair as key / **B:** event key | A pair can occur only once | The same pair can happen again | Valid repeat events are rejected |
| **A:** `CHECK` / **B:** `NOT NULL` | A present value must satisfy a condition | A value must be present | `NULL` slips past the `CHECK` |
| **A:** superkey / **B:** candidate key | The columns determine every column | They do so **and** none can be removed | Unnecessary columns weaken the uniqueness rule |
| **A:** 2NF violation / **B:** 3NF violation | A non-key column depends on part of a candidate key | A non-key column depends on another determinant that is neither a superkey nor part of a key | Wrong diagnosis, often from checking only the primary key |
| **A:** 3NF / **B:** BCNF | You allow a non-superkey determinant whose target is part of a key | Every determinant must be a superkey | Either leftover redundancy or a rule that is harder to enforce |
| **A:** lossless / **B:** dependency-preserving | You ask "does the join give back exactly the original?" | You ask "can every rule still be checked within the pieces?" | False rows from the join, or bad data accepted on write |
| **A:** historical value / **B:** derived copy | It records what was agreed or true then | It must keep agreeing with a source | History gets overwritten, or a copy goes stale |
| **A:** stored counter / **B:** materialized view | Every write can maintain it | Readers accept data as old as the last refresh | Drift from a missed write path, or unexpected staleness |

### Interleaved Practice Set

Try each one before opening the answer.

> [!question] 1. The library that lends only once  
> A member may borrow the same physical copy again after returning it. An open loan has no return date. Every loan must have a borrow date and a due date.
>
> 
>
```sql
CREATE TABLE loan (
  member_id   int REFERENCES member,
  copy_id     int REFERENCES book_copy,
  borrowed_on date,
  due_on      date,
  returned_on date,
  PRIMARY KEY (member_id, copy_id),
  CHECK (due_on >= borrowed_on),
  CHECK (returned_on >= borrowed_on)
);
```
>
> What is wrong? Does the second `CHECK` need changing for open loans? Can these tools enforce "at most 5 open loans per member"?

> [!check]- Answer & Why
>
> - **The key is wrong.** It allows each member to borrow a given copy only once, ever. A loan is an event, so give it its own key.
> - **Dates are missing `NOT NULL`.** A `CHECK` does not require a value.
> - **The second `CHECK` is fine.** With `returned_on` null, the result is UNKNOWN, and `CHECK` accepts it.
> - **The limit of 5 cannot be enforced** with this chapter's constraint tools, because it depends on several rows.
>
> 
>
```sql
CREATE TABLE loan (
  loan_id     int  PRIMARY KEY,
  member_id   int  NOT NULL REFERENCES member,
  copy_id     int  NOT NULL REFERENCES book_copy,
  borrowed_on date NOT NULL,
  due_on      date NOT NULL,
  returned_on date,
  CHECK (due_on >= borrowed_on),
  CHECK (returned_on >= borrowed_on)
);
```
>
> Removing the old composite key also removes its `NOT NULL` effect, so both foreign key columns now need it stated. Neither is indexed automatically.

> [!question] 2. The clinic with two ways to name a row  
> Table: `appointment(patient_id, appt_time, doctor_id, patient_phone, doctor_name)`
>
> Rules:
>
> - A patient has one phone number, and a doctor has one name.
> - A patient has at most one appointment at a given time.
> - A doctor sees at most one patient at a given time.
>
> Find all candidate keys, name the highest of 1NF, 2NF or 3NF that the table meets (assume it is in 1NF), and fix it.

> [!check]- Answer & Why  
> **Candidate keys:** `(patient_id, appt_time)` and `(doctor_id, appt_time)`.
>
> **Highest form: 1NF.** `patient_id → patient_phone` depends on part of the first key. `doctor_id → doctor_name` depends on part of the second. Both break 2NF.
>
> If you checked only `(patient_id, appt_time)`, you would wrongly call the doctor rule a transitive dependency.
>
> **Fix:**
>
> - `patient(patient_id PK, patient_phone)`
> - `doctor(doctor_id PK, doctor_name)`
> - `appointment(patient_id, appt_time, doctor_id)` with `PRIMARY KEY (patient_id, appt_time)`, `UNIQUE (doctor_id, appt_time)`, `doctor_id NOT NULL`, and foreign keys to both parents
>
> Each split is lossless because the shared id is the key of the new parent table. Every original rule still has a key that enforces it.

> [!question] 3. The total that drifted  
> `product(product_id, price)`, `orders(order_id, total)` and `order_line(order_id, product_id, qty, unit_price)`. The app keeps `total` up to date. Yesterday someone deleted a line by hand.
>
> A teammate says, "`unit_price` is the redundant column, so drop it." Do you agree? Write a query that finds wrong totals.

> [!check]- Answer & Why  
> **No, if `unit_price` is the price agreed at purchase.** It is a source fact, and `product.price` may change later. `total` is the derived value, and the hand-typed delete skipped its upkeep.
>
> 
>
```sql
SELECT o.order_id
FROM orders o
LEFT JOIN order_line l ON l.order_id = o.order_id
GROUP BY o.order_id, o.total
HAVING o.total IS DISTINCT FROM COALESCE(SUM(l.qty * l.unit_price), 0);
```
>
> `LEFT JOIN` matters: if the deleted line was the order's last one, an inner join would hide the broken order. A row-level `CHECK` cannot catch this, since the sum lives in another table.

> [!question] 4. The tutor split  
> Table: `tutoring(student_id, subject, tutor_id)`. Each tutor teaches one subject. A student has at most one tutor per subject.
>
> A classmate splits it into `(student_id, subject)` and `(subject, tutor_id)`. Is that safe? What would you do instead, and what does it cost?

> [!check]- Answer & Why  
> **The classmate's split is lossy.** The shared column, `subject`, is a key of neither piece. Start with `(S1, Math, T1)` and `(S2, Math, T2)`. The join also returns `(S1, Math, T2)` and `(S2, Math, T1)`, which are false.
>
> **The original** has candidate keys `(student_id, subject)` and `(student_id, tutor_id)`. It is in 3NF but not BCNF, because `tutor_id → subject` and `tutor_id` is not a superkey.
>
> **A BCNF split** is `tutor(tutor_id, subject)` and `student_tutor(student_id, tutor_id)`. It is lossless because `tutor_id` is the key of `tutor`.
>
> **The cost:** `(student_id, subject) → tutor_id` can no longer be enforced by a key on either table. You can keep the 3NF table and accept the repeated subject, or use BCNF and enforce that rule some other way.

### Novel Transfer Challenge

> [!question] The parcel lockers  
> `delivery_log(parcel_id, station_id, locker_no, station_address, size, list_fee, agreed_fee, dropped_at, collected_at)`
>
> Rules:
>
> - A parcel is delivered exactly once.
> - A station has one address.
> - Locker numbers repeat across stations, and each locker has one size.
> - Each size has one current list fee.
> - The fee agreed at drop-off never changes for that delivery.
> - No two parcels enter the same locker at the same moment.
> - Collection cannot come before drop-off.
>
> A station map, viewed constantly, shows free lockers by size and may be one minute old.
>
> 1. Find the candidate keys and normal form violations.
> 2. Design the tables and constraints.
> 3. Name one physical rule your design still does not enforce.
> 4. Choose a way to speed up the map and defend it.

> [!check]- Answer & Why  
> **1. Keys and violations**
>
> The candidate keys are `parcel_id` and `(station_id, locker_no, dropped_at)`. Assuming 1NF:
>
> - `station_id → station_address` is a partial dependency (2NF).
> - `(station_id, locker_no) → size` is a partial dependency (2NF).
> - `size → list_fee` is a non-key determinant (3NF).
>
> **2. Design**
>
| Table | Keys and constraints |
| --- | --- |
| `size_fee(size, list_fee)` | `PRIMARY KEY (size)`; `list_fee NOT NULL` |
| `station(station_id, station_address)` | `PRIMARY KEY (station_id)`; address `NOT NULL` |
| `locker(station_id, locker_no, size)` | `PRIMARY KEY (station_id, locker_no)`; `size NOT NULL`; references `station` and `size_fee` |
| `delivery(parcel_id, station_id, locker_no, dropped_at, collected_at, agreed_fee)` | `PRIMARY KEY (parcel_id)`; `UNIQUE (station_id, locker_no, dropped_at)`; all but `collected_at` are `NOT NULL` |
>
> `delivery` also needs `CHECK (collected_at >= dropped_at)` and a two-column foreign key, `(station_id, locker_no)`, to `locker`.
>
> The pieces are in BCNF, the splits are lossless and the dependencies are preserved. `agreed_fee` stays on the delivery because it is history, not a copy of `list_fee`.
>
> **3. The gap**
>
> Two stays in one locker can still **overlap** if their drop times differ. The `UNIQUE` constraint blocks only identical start times.
>
> **4. The map**
>
> Use a materialized view over this query:
>
> 
>
```sql
SELECT l.station_id, l.size,
       COUNT(*) FILTER (WHERE d.parcel_id IS NULL) AS free_count
FROM locker l
LEFT JOIN delivery d
  ON d.station_id = l.station_id
 AND d.locker_no = l.locker_no
 AND d.collected_at IS NULL
GROUP BY l.station_id, l.size;
```
>
> - **Read:** the constantly viewed station map.
> - **Write burden:** drop-offs and pickups do no extra upkeep, but periodic refreshes add database load.
> - **Upkeep:** a scheduled job runs `REFRESH MATERIALIZED VIEW`.
> - **Staleness:** at most one minute, so schedule often enough to include the refresh's own running time.
> - **Detection:** alert if the last successful refresh is too old. To check the contents, compare the view with a fresh run using `EXCEPT` in both directions; differences since the last refresh are expected.
>
> Assigning an actual locker should check the base tables, not the possibly stale map.
