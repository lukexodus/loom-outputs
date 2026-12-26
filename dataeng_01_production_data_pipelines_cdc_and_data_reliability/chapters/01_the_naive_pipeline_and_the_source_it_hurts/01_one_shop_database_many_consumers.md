## One Shop Database, Many Consumers

### Advance Organizer

An online shop keeps one database with four tables:

- `customers`
- `products`
- `orders` (with `ordered_at` and `status`)
- `order_items` (with `qty` and `unit_price`)

The app uses it to take orders. Then other people and programs want the same data for other jobs, and things start to break.

| Incident | What someone noticed | What had happened | What was wrong |
| --- | --- | --- | --- |
| A | Checkout crawled at 10:00 | The owner's two-year revenue report was running on the shop database | The request ran on an unsuitable system |
| B | Saturday's revenue was exactly doubled | A copy script ran twice and added the same rows both times | Not **correct** |
| C | Saturday's total disagreed with the cash register | A sale made at 23:58 arrived at 00:07, after the total was calculated at 00:00 | Not **complete** |
| D | Sunday's revenue showed 0 | A developer renamed `unit_price` to `price`, and the report's reader filled in its default of 0 | Not **correct** |
| E | The shop's chat assistant promised 30-day returns | The policy had changed to 14 days, but the assistant was searching the old text | Not **fresh** |

In B to E, no program needed to crash or report an error for the answer to be wrong.

**Where this fits.** This course is about moving data out of a live database without hurting it or corrupting the copy. This first unit answers two questions: *which system should serve a request?* and *what must the data satisfy for that request?* You build a copy by hand in the next unit. Techniques for keeping it right come later.

**Two refreshers.** `SELECT` with `WHERE`, `GROUP BY` and `SUM` lets you filter rows and total them. A transaction makes several changes take effect together at `COMMIT`, or not at all.

> [!question] Entry Prediction  
> The owner's report only reads data. It runs on the shop database every 60 seconds while customers are checking out. Which do you expect?
>
> - (a) No effect on checkout, because reading changes nothing.
> - (b) Checkout can slow down, although no row is changed by the report.
> - (c) The report will damage the stored orders.

> [!check]- Answer & Why  
> **(b).** Reading leaves the data unchanged, so (c) is wrong. But reading still takes work from the computer running the database, and checkout needs that same computer. "Changes nothing" and "costs nothing" are different claims, which is where (a) goes wrong.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete requests

Assume, for illustration, that the shop has 2,000,000 orders from the last two years, with about 3 items each. That makes about 6,000,000 rows in `order_items`.

| Request | Rows it touches (about) | Changes data? |
| --- | --- | --- |
| Save a new order with 3 items | 4 | Yes |
| Show a support agent order 5012 | 4 | No |
| Total revenue per month for two years | Over 6,000,000 | No |
| Count each customer's orders over two years | 2,000,000 | No |

The monthly report touches more than a million times as many rows as saving one order.

#### Step 2: Two kinds of work

A **workload** is the kind of requests a system has to serve. The table above contains two kinds.

|  | **Transactional (OLTP)** | **Analytical** |
| --- | --- | --- |
| Typical question | "What is happening with *this* order?" | "What is the pattern across *many* orders?" |
| Each request touches | A few rows | A large share of the rows, often much history |
| Number of requests | Many, all day | Usually fewer |
| Reads or writes | Both | Mostly reads |
| Answer needed | In a split second | Seconds or minutes are often acceptable |

**OLTP** stands for *online transaction processing*: the live, small, record-by-record work that runs the business. The database doing that work is often called the **production database**, meaning the real one that customers depend on.

These are typical shapes, with no exact row count separating them. Judge the **request**, not the person asking or the SQL keyword. `SUM` over the 3 items of one order is transactional work. `SUM` over 6,000,000 items is analytical work.

#### Step 3: Source, pipeline, sink

To keep the report away from checkout, you give it its own copy of the data.

- The **source** is where the pipeline takes data from. Here it is the shop database.
- The **pipeline** is the repeatable set of steps that copies data and often reshapes it.
- The **sink** is where the pipeline delivers the data. A report database is one example.

A **consumer** is whatever uses the delivered data.

```mermaid
flowchart LR
    A["Checkout and support apps"] <-->|"small reads and writes"| S[("Shop database: SOURCE")]
    S --> P["PIPELINE: copy and reshape"]
    P --> R[("Report tables: SINK")]
    P --> F[("Feature table: SINK")]
    P --> E[("Embedding store: SINK")]
    R --> D["Dashboard"]
    F --> M["ML model"]
    E --> H["Shop assistant"]
```

Read it from left to right: data starts in the source, and each consumer sees only what has reached its sink. "Source" and "sink" are roles. A report table is a sink for this pipeline, and it can be the source for another one.

#### Step 4: Three consumers

**Dashboard.** A screen of totals and charts that people use to make decisions.

**ML features.** A machine learning (ML) **model** is a program that learned a rule from past examples. A **feature** is one input it is given, such as "orders by this customer in the last 30 days".

**Embedding retrieval.** An **embedding** is a list of numbers that a model produces from a piece of text, so that texts with similar meanings get similar lists. **Retrieval** finds the stored texts whose lists are closest to the question's list. The assistant then answers using those texts.

#### Step 5: The rule

For every consumer, state three requirements:

| Requirement | Plain question | Broken in |
| --- | --- | --- |
| **Fresh** | How old may the data be before it causes a wrong decision? | E |
| **Complete** | Is everything that should be included actually there? | C |
| **Correct** | Do the values match what really happened, with the intended meaning? | B, D |

> **Rule:** Route each request by its shape. Then state what *this consumer*, asking *this question*, needs in order to be fresh, complete and correct.

#### Worked example: the owner's daily revenue

**Request:** "Show revenue for each day this month. Yesterday's figure must be ready by 08:00."

The query is ordinary SQL. `ordered_at` is the event time, stored in UTC, and the shop defines its day in UTC.

```sql
SELECT DATE(o.ordered_at) AS day,
       SUM(i.qty * i.unit_price) AS revenue
FROM orders o
INNER JOIN order_items i ON i.order_id = o.order_id
WHERE o.status = 'paid'
  AND o.ordered_at >= '2026-12-01'
  AND o.ordered_at <  '2027-01-01'
GROUP BY DATE(o.ordered_at);
```

| Step | Decision | Why |
| --- | --- | --- |
| 1. Shape | Analytical | It reads about 8,000 item rows for every day in the month, and changes none |
| 2. System | A report database, not the shop database | The dashboard may be opened often, and repeated large reads would compete with checkout |
| 3. Path | Source: shop tables. Pipeline: a program starting at 02:00. Sink: report tables. Consumer: dashboard | The query now runs against the sink |
| 4. Fresh | A run that finishes by 03:00 is enough | The deadline is 08:00, and the question is about finished days |
| 5. Complete | Saturday means every paid sale with event time in [Saturday 00:00, Sunday 00:00) | A sale belongs to the day it happened, even if it arrived later |
| 6. Correct | Each sale counted once, cancelled orders left out, one unit of money | Any of these mistakes changes the total without raising an error |

Step 5 has a limit. A sale that arrives after 02:00 misses this run. The dashboard should show "data as of 02:00", and the pipeline needs a planned way to add late sales afterwards.

**How old can the data get?** Suppose each run reflects the source as it was when the run started, and runs never overlap. Just before a new result appears, the old result has its greatest age:

$$
\text{maximum age} = \text{time between starts} + \text{run duration}
$$

For a daily run lasting 1 hour, that is $24 + 1 = 25$ hours. This suits a report on finished days. It does not suit "sales so far today".

#### Faded example: a feature used at checkout

A model decides whether to offer free shipping. One input is the customer's number of paid orders in the 30 days before now, written as [now − 30 days, now). The model learned from two years of past orders.

> [!question] Fill in the missing steps
>
> 1. Shape of *preparing the learning examples* for all customers: **analytical** (given).
> 2. Shape of *getting the number for one customer* during checkout: ______
> 3. Where should each of these run? ______
> 4. What does "fresh" mean for the checkout request? ______
> 5. Name one way the number could be incorrect even though the program runs without errors: ______

> [!check]- Answer & Why  
> 2. **Transactional in shape.** It concerns one customer, touches few rows and is needed immediately.  
> 3. Prepare the learning examples from an **analytical sink**, because they read much history. At checkout, use a quick lookup of one customer, either in a feature table kept up to date by a pipeline or through a small query on the shop database. Which is better depends on how old the number may be.  
> 4. It depends on the decision. If an order placed five minutes ago should count, a number updated nightly is too old.  
> 5. Any of these: an order is counted twice; cancelled orders are included; learning used 90 days while checkout uses 30. The last one gives the model a different quantity under the same name.
>
> One feature produced two requests with different shapes. That is why you classify requests rather than features.

### First-Principles Mechanism & Misconceptions

#### Misconception 1: "Analytics can safely run straight against the production database"

**Predict:** you made your prediction at the start.

**Refute:** A database runs on a computer with limited processor time, memory and disk speed. Suppose it can process 200,000 item rows per second for the owner's report:

$$
\frac{6{,}000{,}000 \text{ rows}}{200{,}000 \text{ rows per second}} = 30 \text{ seconds}
$$

If the report starts every 60 seconds, it is running half of the time. Checkout must share the computer during those periods. A large read can also push frequently used data out of memory, so that checkout has to fetch it again from the slower disk. Many databases let a plain read proceed without stopping writes, but the shared resources are still used.

**Repair:** Send large, repeated analytical requests to a separate sink.

**Boundary:** A small shop, or a single modest query at a quiet hour, may cause no noticeable harm. "It was fine once" does not show it will stay fine as data and users grow. The separate sink also has a price: it lags behind the source, and someone must keep it correct.

#### Misconception 2: "Models and search indexes will average out bad records"

> [!question] Predict  
> A copy error doubles the orders of 10 customers out of 1,000. Each of them really has 2 recent orders. A teammate says, "It is only 1%, so the model will average it out." What happens to those 10 customers?

> [!check]- Answer & Why  
> The model receives **4** for each of them. When it decides about one customer, it uses that customer's inputs, not an average of everyone's. If it treats 3 or more orders as "loyal", all 10 can be classified wrongly.

**Refute:** The overall average barely moves:

$$
\frac{990 \times 2 + 10 \times 4}{1000} = 2.02
$$

The average **hides** the error while the affected customers remain wrong. Copying errors also tend to push in one direction, since duplicates only add, so they need not cancel out. Some small random noise in learning examples can partly wash out, but you cannot assume a pipeline bug behaves that way.

Retrieval has no averaging step to rescue you either. If the old 30-day return policy is the closest match, the assistant can repeat it (incident E).

**Repair:** Check data before consumers use it, and keep the text that retrieval searches up to date.

#### A related trap: matching row counts

|  | Stored prices (one item each) | `COUNT` | `SUM` |
| --- | --- | --- | --- |
| Source before the change, in dollars | 20, 35, 45 | 3 | 100 |
| After the app switches to cents | 2000, 3500, 4500 | 3 | 10,000 |

The column has the same name and is still a whole number. A schema check on names and types passes, and a row count passes. The **meaning** changed, so a report that reads these as dollars is 100 times too high.

Incident D is related. The writer renamed `unit_price` to `price`. The reader still expected `unit_price` and had a default of 0, so the schema rules allowed it to fill in 0. A schema can be compatible and the business answer can still be wrong.

### Contrasting Cases

#### Similar-looking requests

| Request | Kind | Deciding feature |
| --- | --- | --- |
| Total price of order 5012 | Transactional | Uses `SUM`, but over one order |
| Revenue by product over two years | Analytical | Summarizes much history |
| Is one item of this product still available, before selling it? | Transactional | Needs the current value of one record at the moment of the sale |
| Which customers placed no order in the last 90 days? | Analytical | Compares all customers with many orders, even if run only once |

#### Is it a pipeline?

| Case | Pipeline? | Why |
| --- | --- | --- |
| A program copies paid orders into report tables every night | Yes | It has a source, repeatable steps and a sink |
| A program turns changed product descriptions into embeddings and saves them | Yes | It reshapes source text and delivers it to a sink |
| A dashboard queries the shop database directly and displays the result | **No** | The consumer reads the source itself, and no copy is delivered to a sink |

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> Explain to a colleague how a query that changes no rows can still make checkout slow. Then name what you give up by moving it to a separate sink.

> [!check]- Answer & Why  
> The query uses the same limited processor time, memory and disk that checkout needs. The more it reads and the more often it runs, the more they compete. Moving it gives up immediate freshness: the sink holds the data as of an earlier moment. You also take on a pipeline that can leave things out, add them twice or change their meaning.

> [!question] 2. Discrimination  
> Classify each request as transactional or analytical: (i) change one customer's delivery address; (ii) find the average number of items per order for last year; (iii) list the 5 latest orders of the customer who is on the phone now.

> [!check]- Answer & Why  
> (i) **Transactional:** it writes one current record.  
> (ii) **Analytical:** it reads a year of orders to produce a summary.  
> (iii) **Transactional:** although it reads past orders, it needs only a few rows for one customer, immediately.
>
> "Involves history" alone does not make a request analytical. The amount read and the purpose matter.

> [!question] 3. Novel transfer  
> A library has one database for loans. It wants:
>
> - (a) to check whether a particular copy is on the shelf while a member waits;
> - (b) a monthly chart of loans by subject over five years;
> - (c) an assistant that answers questions from the library's rule documents.
>
> For each, say what should serve it, and give the requirement you would worry about most, with a reason.

> [!check]- Answer & Why
>
> - (a) **The loan database.** Freshness: a copy borrowed a minute ago must not appear available.
> - (b) **An analytical sink** fed by a pipeline. Completeness and correctness matter: every loan in each month should be counted once. A day's delay is probably acceptable.
> - (c) **An embedding store** fed by a pipeline from the rule documents. Freshness and correctness matter: after a rule changes, the old text must stop being used to answer.
>
> Other priorities can be defensible if you tie them to a decision that would go wrong.

> [!question] 4. Spiral link: transactions  
> A pipeline inserts an order into the sink and runs `COMMIT`. It then crashes before inserting that order's items. The shop database saved both together. What does the revenue dashboard see, and how would you prevent this state?

> [!check]- Answer & Why  
> The sink has an order with no items. With the inner join above, that order contributes **nothing** to revenue, and no error appears. Insert the order and its items into the sink in **one transaction**. Atomicity in the source does not carry over to the sink; the pipeline's own transaction has to provide it. This prevents the half-saved order, but it does not by itself protect against running the whole script twice.

> [!question] 5. Spiral link: filtering and aggregating  
> Source and sink both report 500 orders for Saturday. Does this show that Saturday's revenue is right? Give one further comparison.

> [!check]- Answer & Why  
> **No.** Matching counts can hide wrong prices, wrong quantities, changed units, or one missing order offset by one duplicate. Compare `SUM(i.qty * i.unit_price)` in source and sink, using the same `status` filter and the same half-open interval for Saturday. A match is stronger evidence, though still not proof, because errors can offset each other and both sides could share the same wrong rule.

### Retention Anchors

**Primitives**

- **Transactional:** small, live requests on particular records.
- **Analytical:** large reads that find patterns across many records.
- **Source → pipeline → sink → consumer.**
- **Consumers:** dashboards, ML features, embedding retrieval.
- **Data needs:** fresh, complete, correct.

**Causal edges**

- Large repeated reads on the shop database → shared resources are used → checkout can slow.
- Separate sink → less competition with checkout → possible delay and copying errors.
- Bad record → wrong feature or retrieved text → wrong decision or answer.

**Refuted**

- "Reading is harmless to production."
- "Models and search will average out bad records."
- "Matching row counts mean the data is right."
