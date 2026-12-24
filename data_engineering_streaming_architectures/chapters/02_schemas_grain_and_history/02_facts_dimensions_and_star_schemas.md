## Facts, Dimensions, and Star Schemas

### Advance Organizer

In the last unit (ch02.it01: Event Design) you gave each event an identity, a time and a **grain**, which is the exact thing one row stands for. From ch00.it04 (Joins and Row Multiplication), a join repeats a row once for every row it matches on the other side.

This unit uses both ideas to design tables that people *read* to answer questions such as "What was revenue by category last month?"

The problem is that a table can be easy to read and still easy to total wrongly. The query runs, returns a number, and shows no error.

Three working words:

- A **schema** is a set of tables, their columns and how they connect.
- An **aggregate** combines many rows into one value, such as `SUM` or `AVG`.
- A **workload** is the mix of reads and writes a database has to handle.

> [!question] Entry Prediction  
> A shop exports its orders as one wide table. Each row is one product line on an order. Money is in whole currency units.
>
| order_id | line_no | customer | city | product | category | qty | unit_price | line_amount | shipping_fee |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1001 | 1 | Ana | Cebu | Notebook | Stationery | 10 | 2 | 20 | 6 |
| 1001 | 2 | Ana | Cebu | Desk lamp | Lighting | 1 | 30 | 30 | 6 |
| 1001 | 3 | Ana | Cebu | Pen | Stationery | 10 | 1 | 10 | 6 |
| 1002 | 1 | Ben | Davao | Desk lamp | Lighting | 2 | 30 | 60 | 4 |
>
> Shipping is charged **once per order**. Before reading on, write down:
>
> 1. What does `SUM(shipping_fee)` return, and is that the shipping actually charged?
> 2. What does `AVG(unit_price)` return, and is that the average price paid per item?

> [!check]- Answer & Why
>
> 1. It returns $6+6+6+4 = 22$. The shop charged $6+4 = 10$. Order 1001 has three lines, so its single fee appears three times.
> 2. It returns $(2+30+1+30)/4 = 15.75$. The customers bought 23 items for 120, so they paid $120/23 \approx 5.22$ per item. `AVG` gave each *line* equal weight, whether it held 1 lamp or 10 pens.

### Intuition to Formalism (Concreteness Fading)

#### Worked Example: split the export

**Step 1: Name what happened, and its grain.** Two different things happened:

- A product line was sold (four times).
- An order was shipped (twice).

*Why first:* a number can only be totalled safely if you know what one copy of it describes.

**Step 2: Sort the columns.** Ask of each one: is this a *measurement of the event*, or a *description of something involved in it*?

- Measurements: `qty`, `unit_price`, `line_amount`, `shipping_fee`. A numeric value you record in order to analyze it is called a **measure**.
- Descriptions: customer name, city, product name, category.

*Why:* measures get calculated with. Descriptions are what you filter and group by.

`unit_price` stays with the sale because the price charged on that line is part of what happened.

**Step 3: Build the two kinds of table.**

- A **fact table** has one row per event or measurement, at one declared grain. It holds the measures, the event time and keys pointing to the descriptions.
- A **dimension table** has one row per thing (a customer, a product). It holds that thing's descriptive columns.

A column holding another table's primary key, used to point at a row there, is called a **foreign key**.

**Step 4: Put each measure at its own grain.** `shipping_fee` describes an order, not a line, so it goes in a second fact table with one row per order.

#### The result

`fact_order_line` (grain: one product line on one order)

| order_id | line_no | customer_id | product_id | qty | unit_price | line_amount |
| --- | --- | --- | --- | --- | --- | --- |
| 1001 | 1 | C1 | P1 | 10 | 2 | 20 |
| 1001 | 2 | C1 | P2 | 1 | 30 | 30 |
| 1001 | 3 | C1 | P3 | 10 | 1 | 10 |
| 1002 | 1 | C2 | P2 | 2 | 30 | 60 |

`fact_order` (grain: one order)

| order_id | customer_id | shipping_fee |
| --- | --- | --- |
| 1001 | C1 | 6 |
| 1002 | C2 | 4 |

`dim_customer` (one row per customer)

| customer_id | customer_name | city |
| --- | --- | --- |
| C1 | Ana | Cebu |
| C2 | Ben | Davao |

`dim_product` (one row per product)

| product_id | product_name | category |
| --- | --- | --- |
| P1 | Notebook | Stationery |
| P2 | Desk lamp | Lighting |
| P3 | Pen | Stationery |

Both fact tables also carry `ordered_at`, the event-time field, left out above to save width.

#### The shape

A fact table in the middle with dimensions around it is a **star schema**. In the diagram, `||--o{` means one row on the left can be referenced by zero or many rows on the right.

```mermaid
erDiagram
    DIM_CUSTOMER ||--o{ FACT_ORDER_LINE : "customer_id"
    DIM_PRODUCT ||--o{ FACT_ORDER_LINE : "product_id"
    DIM_CUSTOMER ||--o{ FACT_ORDER : "customer_id"
    DIM_CUSTOMER {
        text customer_id PK
        text customer_name
        text city
    }
    DIM_PRODUCT {
        text product_id PK
        text product_name
        text category
    }
    FACT_ORDER_LINE {
        int order_id PK
        int line_no PK
        text customer_id FK
        text product_id FK
        timestamptz ordered_at
        int qty
        numeric unit_price
        numeric line_amount
    }
    FACT_ORDER {
        int order_id PK
        text customer_id FK
        timestamptz ordered_at
        numeric shipping_fee
    }
```

#### Run it (Postgres)

Save this as `star.sql` and run `psql -d your_database -f star.sql`. The `TEMP` tables disappear when the session ends.

```sql
CREATE TEMP TABLE dim_customer (
  customer_id text PRIMARY KEY, customer_name text, city text);
CREATE TEMP TABLE dim_product (
  product_id text PRIMARY KEY, product_name text, category text);
CREATE TEMP TABLE fact_order (
  order_id int PRIMARY KEY,
  customer_id text REFERENCES dim_customer,
  ordered_at timestamptz, shipping_fee numeric);
CREATE TEMP TABLE fact_order_line (
  order_id int, line_no int,
  customer_id text REFERENCES dim_customer,
  product_id text REFERENCES dim_product,
  ordered_at timestamptz, qty int,
  unit_price numeric, line_amount numeric,
  PRIMARY KEY (order_id, line_no));

INSERT INTO dim_customer VALUES ('C1','Ana','Cebu'), ('C2','Ben','Davao');
INSERT INTO dim_product VALUES ('P1','Notebook','Stationery'),
  ('P2','Desk lamp','Lighting'), ('P3','Pen','Stationery');
INSERT INTO fact_order VALUES
  (1001,'C1','2026-03-01 09:00+00',6),
  (1002,'C2','2026-03-01 14:30+00',4);
INSERT INTO fact_order_line VALUES
  (1001,1,'C1','P1','2026-03-01 09:00+00',10,2,20),
  (1001,2,'C1','P2','2026-03-01 09:00+00',1,30,30),
  (1001,3,'C1','P3','2026-03-01 09:00+00',10,1,10),
  (1002,1,'C2','P2','2026-03-01 14:30+00',2,30,60);

SELECT p.category,
       SUM(f.line_amount) AS revenue,
       SUM(f.qty) AS units,
       ROUND(SUM(f.line_amount) / SUM(f.qty), 2) AS price_per_unit
FROM fact_order_line AS f
JOIN dim_product AS p ON p.product_id = f.product_id
GROUP BY p.category
ORDER BY p.category;
```

Expected rows, worked out from the data above:

| category | revenue | units | price_per_unit |
| --- | --- | --- | --- |
| Lighting | 90 | 3 | 30.00 |
| Stationery | 30 | 20 | 1.50 |

The pattern is typical of a star: **filter and group by dimension columns, aggregate fact measures.**

#### Faded Example: video plays

> [!question] Your turn  
> A streaming service exports one row per play:
>
> `play_id, started_at, user_id, user_country, video_id, video_title, channel_name, video_length_s, seconds_watched, percent_watched`
>
> The grain is given: **one play**. Fill in:
>
> 1. Fact table columns: ______
> 2. Dimension tables and their columns: ______
> 3. Which numeric columns may be summed across plays to give a watched-time total? ______
> 4. Play A watches 100 s of a 100 s video. Play B watches 100 s of a 1000 s video. Compute the average of `percent_watched`, and also total watched divided by total length: ______

> [!check]- Answer & Why
>
> 1. `fact_play(play_id, started_at, user_id, video_id, seconds_watched, percent_watched)`. These identify or measure this particular play.
> 2. `dim_user(user_id, user_country)` and `dim_video(video_id, video_title, channel_name, video_length_s)`. Video length is a number, but it *describes the video* and is the same for every play of it.
> 3. Only `seconds_watched`. Each second belongs to exactly one play. Percentages do not add.
> 4. The average of percentages is $(100\% + 10\%)/2 = 55\%$. The ratio of totals is $200/1100 \approx 18.2\%$. The first answers "how much of a video does a typical *play* cover?" The second answers "what share of all the video time started was watched?" Name the question before choosing the formula.

#### The abstract rule

- An **additive measure** can be summed over any grouping of rows and still mean something: `line_amount`, `qty`, `seconds_watched`.
- A **non-additive measure** cannot be meaningfully summed: unit prices, percentages, ratios.

For an overall ratio weighted by size, keep the parts and divide *after* summing:

$$
\text{price per unit} = \frac{\sum \text{line\_amount}}{\sum \text{qty}}
$$

A sum of a measure is trustworthy only when both of these hold:

1. The quantity is additive.
2. Each real quantity appears in exactly one of the rows being summed.

### First-Principles Mechanism & Misconceptions

#### Why joining a dimension is safe

`product_id` is the primary key of `dim_product`, so each fact row matches **at most one** product row. A match cannot create extra copies of `line_amount`.

This guarantee has two limits:

- **Duplicate dimension keys** (possible if nothing enforces the key) multiply fact rows.
- **Missing dimension rows** make an inner join silently drop facts. A left join keeps them, with `NULL` descriptions.

The `REFERENCES` clauses above make Postgres reject a fact row that points nowhere. Many analytical engines and lakehouse table formats do not enforce such checks, so you cannot assume this protection.

#### Why joining two fact tables is not safe

```sql
SELECT SUM(o.shipping_fee)
FROM fact_order AS o
JOIN fact_order_line AS f ON f.order_id = o.order_id;   -- 22, not 10
```

One order matches many lines, so this join rebuilds the wide table and its error. Instead, aggregate each fact table to the same level **first**, then join the results. Each query inside parentheses below produces a temporary table.

```sql
SELECT m.city, m.merchandise, s.shipping
FROM (SELECT c.city, SUM(f.line_amount) AS merchandise
      FROM fact_order_line AS f
      JOIN dim_customer AS c ON c.customer_id = f.customer_id
      GROUP BY c.city) AS m
JOIN (SELECT c.city, SUM(o.shipping_fee) AS shipping
      FROM fact_order AS o
      JOIN dim_customer AS c ON c.customer_id = o.customer_id
      GROUP BY c.city) AS s ON s.city = m.city
ORDER BY m.city;
```

This gives Cebu 60 and 6, and Davao 60 and 4. Each side has one row per city before the join, so nothing multiplies.

#### Misconception 1: "Every numeric column can be summed"

> [!question] Predict  
> Count the distinct customers in each category, then add the two counts. Do you get the number of customers?

> [!check]- Answer & Why  
> **Refute:** Stationery has 1 customer (Ana). Lighting has 2 (Ana and Ben). The sum is 3, but there are only 2 people, because Ana is counted in both groups.
>
> **Repair:** a distinct count is non-additive. Recompute it from the fact rows at each level you report, using `COUNT(DISTINCT customer_id)`, which counts each different ID once. Being a number says nothing about whether adding it makes sense.

#### Misconception 2: "Maximum normalization is best for every workload"

**Normalizing** means splitting tables so each piece of information is stored in only one place.

> [!question] Predict  
> Products belong to categories, and categories belong to departments. A fully normalized design uses three tables: product, category, department. Is it automatically better for a revenue-by-department report than one `dim_product` table that repeats the category and department names on every product row?

> [!check]- Answer & Why  
> **Refute:** the normalized report must join line → product → category → department. The star needs one join, line → `dim_product`. Every extra join is more for a report author to get right, and more work for the engine to plan.
>
> **Repair:** choose by workload. The star deliberately repeats descriptions (it is **denormalized**) to make reads simple.

|  | Transactional writes (taking orders) | Analytical reads (reporting) |
| --- | --- | --- |
| Typical operation | Change a few specific rows | Scan and aggregate many rows |
| Usual design | Normalized | Star schema |
| Renaming a department | Update 1 row | Update every product row in it |
| Main risk avoided | Copies that disagree | Long, error-prone join chains |

These are defaults, not laws. Speed depends on the engine and data, so measure it.

#### Boundary conditions

- **Some measures add in only some directions.** You can add account balances across accounts at one instant. Adding Monday's and Tuesday's balance for one account is meaningless. Such a measure is called **semi-additive**.
- **`NULL` is unknown, not zero.** `SUM` skips `NULL`s, so a total with unknown fees covers only the known ones.
- **Units must match.** Amounts in different currencies need conversion before summing.
- **Descriptions are assumed fixed here.** If a product moves to another category, overwriting its row changes how old sales are reported. The next unit handles that.

### Contrasting Cases

#### Four numbers that look summable

| Case | One-row meaning | Is `SUM` valid? | Why |
| --- | --- | --- | --- |
| `line_amount` on order lines | Money for this line | Yes | Additive, stored once |
| `unit_price` on order lines | Price of one item | No | Non-additive |
| `shipping_fee` copied onto lines | Fee for the *whole order* | No | Additive quantity at the wrong grain |
| `shipping_fee` on orders | Fee for this order | Yes | Same quantity, correct grain |

The last two rows matter most. The fix for the third is to move the measure, not to ban summing fees.

#### Fact or dimension?

| Table | One row is | Kind | Why |
| --- | --- | --- | --- |
| Transit taps | One card tap, with fare charged | Fact | An event with a measure |
| Stations | One station: name, zone, platform count | Dimension | Describes a thing, despite containing a number |
| **Non-example** | A tap row mixed with a day's total rider count | Neither cleanly | Two grains; the daily total repeats on every tap |

### Exit Check (Unassisted Production)

Close the material above and answer on paper before opening any key.

> [!question] 1. Mechanism recall  
> Why does joining a fact table to a dimension normally leave `SUM` unchanged? Name two things that break this.

> [!check]- Answer & Why  
> The dimension key is unique, so each fact row matches one dimension row and appears once. A duplicate key multiplies fact rows. A missing dimension row removes fact rows under an inner join.

> [!question] 2. Discrimination  
> Label each as additive, non-additive, semi-additive, or additive but at the wrong grain:  
> (a) `tickets_sold`, one row per film showing  
> (b) `ticket_price`  
> (c) `occupancy_percent`  
> (d) `booking_fee`, charged once per booking but copied onto each ticket row  
> (e) `account_balance`, recorded at the end of each day

> [!check]- Answer & Why  
> (a) Additive: each ticket belongs to one showing.  
> (b) Non-additive: it is a rate per ticket.  
> (c) Non-additive: recompute it from tickets sold and seats offered.  
> (d) Wrong grain: a three-ticket booking counts its fee three times.  
> (e) Semi-additive: add across accounts on one day, not across days.

> [!question] 3. Novel transfer  
> A courier exports one row per delivered parcel:  
> `route_id, driver_id, driver_name, depot, parcel_id, delivered_at, weight_kg, route_fuel_litres, on_time`
>
> Each route has one driver, each driver one depot, and `on_time` is 0 or 1.
>
> Route R1 (driver Mia) used 20 litres, with 4 parcels, 3 on time. Route R2 (driver Raj) used 10 litres, with 1 parcel, on time.
>
> Design the tables and state each grain. Then compute what goes wrong with `SUM(route_fuel_litres)` on the export, and with averaging the two drivers' on-time percentages.

> [!check]- Answer & Why
>
> - `fact_parcel(parcel_id, route_id, driver_id, delivered_at, weight_kg, on_time)`: one delivered parcel.
> - `fact_route(route_id, driver_id, fuel_litres)`: one route.
> - `dim_driver(driver_id, driver_name, depot)`: one driver.
>
> Fuel summed on the export is $4 \times 20 + 10 = 90$ litres instead of 30, because route fuel repeats per parcel.
>
> The driver percentages average to $(75\% + 100\%)/2 = 87.5\%$, but 4 of 5 parcels were on time, which is 80%. Use `SUM(on_time)` divided by the parcel count. The 0/1 flag is additive: its sum counts on-time parcels.

> [!question] 4. Spiral link (joins and row multiplication)  
> In the shop data, total `line_amount` is 120. What would an inner join to `dim_product` total if:  
> (a) P1 appeared twice in `dim_product` (no primary key)?  
> (b) P2 were missing from `dim_product`?  
> What would a left join show in case (b)?

> [!check]- Answer & Why  
> (a) 140. P1's one line, worth 20, matches twice.  
> (b) 30. Both P2 lines, worth $30 + 60 = 90$, disappear.  
> A left join in case (b) still totals 120, with 90 grouped under a `NULL` category, which makes the gap visible.

### Retention Anchors

**Primitives**

- **Fact table:** events or measurements at one declared grain.
- **Dimension table:** one row per thing, holding what you filter and group by.
- **Additive measure:** safe to sum across any grouping. **Non-additive:** recompute from its parts.

**Causal edges**

- Unique dimension key → at most one match → no fan-out.
- Coarse-grain measure copied to finer rows → repeated values → inflated sum.
- Two facts joined directly → row multiplication. Aggregate each first.
- Ratio averaged per row → equal weight per row, not per item.

**Refuted**

- "If it is numeric, I can sum it." Check additivity and grain.
- "Most normalized is always best." Normalize for transactional writes; consider a star for analytical reads.
