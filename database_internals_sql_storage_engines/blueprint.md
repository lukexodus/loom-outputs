# Course Blueprint: Database Internals, SQL & Storage Engines

- **Expertise Level:** `novice`
- **Learning Goal:** Model normalized relational schemas and complex SQL queries, trace B-tree vs LSM-tree storage, WAL recovery, MVCC snapshots, and lock/isolation anomalies, and diagnose slow PostgreSQL EXPLAIN ANALYZE plans — unaided.
- **Assumed Prerequisites:** whole-number arithmetic, fractions and percentages, rearranging a single equation, reading short code or pseudocode, editing a text file and running a given terminal command
- **Detected Pre-Training Gaps:** client/server database workflow with psql, sets, bags, tuples and unordered collections, predicates, Boolean operators and for-every / there-exists statements, bytes, fixed-size blocks and the cost gap between memory and storage, page cache, write versus fsync, and crash loss, binary search, merging sorted lists and hashing into buckets, trees, directed graphs and cycle detection, interleaved execution and race conditions

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: The Workbench: Server, Client and a Throwaway Database"]
    ch00_it02["ch00.it02: Sets, Bags and Tuples"]
    ch00_it03["ch00.it03: Predicates and For-Every Questions"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Bytes, Blocks and the Price of a Trip to Storage"]
    ch00_it05["ch00.it05: write(), the Page Cache, fsync and What a Crash Erases"]
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Finding Things: Binary Search, Merging and Hash Buckets"]
    ch00_it07["ch00.it07: Trees, Directed Graphs and Cycles"]
    ch00_it08["ch00.it08: Two Workers, One Balance"]
    ch01_it01["ch01.it01: Relations, Schemas and Keys"]
    ch00_it01 --> ch01_it01
    ch00_it02 --> ch01_it01
    ch01_it02["ch01.it02: Selection and Projection: σ, π and SELECT–WHERE"]
    ch01_it01 --> ch01_it02
    ch00_it03 --> ch01_it02
    ch01_it03["ch01.it03: NULL and Three-Valued Logic"]
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Joins: Product, Then Filter"]
    ch01_it01 --> ch01_it04
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: Outer Joins and the ON versus WHERE Trap"]
    ch01_it03 --> ch01_it05
    ch01_it04 --> ch01_it05
    ch01_it06["ch01.it06: Set Operations"]
    ch00_it02 --> ch01_it06
    ch01_it02 --> ch01_it06
    ch01_it07["ch01.it07: Grouping and Aggregation"]
    ch01_it03 --> ch01_it07
    ch01_it04 --> ch01_it07
    ch01_it08["ch01.it08: The Logical Order of a Query"]
    ch01_it05 --> ch01_it08
    ch01_it07 --> ch01_it08
    ch01_it09["ch01.it09: From English to Algebra to SQL"]
    ch01_it06 --> ch01_it09
    ch01_it08 --> ch01_it09
    ch02_it01["ch02.it01: Subqueries: Scalar, IN and Derived Tables"]
    ch01_it03 --> ch02_it01
    ch01_it09 --> ch02_it01
    ch02_it02["ch02.it02: Correlated Subqueries, EXISTS and For-Every Questions"]
    ch02_it01 --> ch02_it02
    ch00_it03 --> ch02_it02
    ch02_it03["ch02.it03: Common Table Expressions"]
    ch02_it01 --> ch02_it03
    ch01_it07 --> ch02_it03
    ch02_it04["ch02.it04: Window Functions: Partition, Order, Rank"]
    ch01_it08 --> ch02_it04
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: Window Frames and Neighboring Rows"]
    ch02_it04 --> ch02_it05
    ch02_it06["ch02.it06: Recursive Queries over Hierarchies"]
    ch02_it03 --> ch02_it06
    ch01_it06 --> ch02_it06
    ch00_it07 --> ch02_it06
    ch02_it07["ch02.it07: Changing Data Safely"]
    ch01_it04 --> ch02_it07
    ch02_it01 --> ch02_it07
    ch03_it01["ch03.it01: Entities, Relationships and Cardinality"]
    ch01_it01 --> ch03_it01
    ch03_it02["ch03.it02: From Diagram to Tables"]
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Constraints: Making Bad States Unrepresentable"]
    ch03_it02 --> ch03_it03
    ch01_it03 --> ch03_it03
    ch02_it07 --> ch03_it03
    ch03_it04["ch03.it04: Redundancy and the Three Anomalies"]
    ch02_it07 --> ch03_it04
    ch03_it02 --> ch03_it04
    ch03_it05["ch03.it05: Functional Dependencies and Keys"]
    ch03_it04 --> ch03_it05
    ch00_it03 --> ch03_it05
    ch01_it01 --> ch03_it05
    ch03_it06["ch03.it06: First to Third Normal Form"]
    ch03_it05 --> ch03_it06
    ch03_it07["ch03.it07: BCNF and Lossless Decomposition"]
    ch03_it06 --> ch03_it07
    ch01_it04 --> ch03_it07
    ch03_it08["ch03.it08: Design Capstone and Deliberate Denormalization"]
    ch03_it03 --> ch03_it08
    ch03_it07 --> ch03_it08
    ch02_it03 --> ch03_it08
    ch04_it01["ch04.it01: A Row as Bytes"]
    ch00_it04 --> ch04_it01
    ch01_it03 --> ch04_it01
    ch04_it02["ch04.it02: The Slotted Page"]
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Heap Files, Free Space and Oversized Values"]
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: The Buffer Pool"]
    ch04_it02 --> ch04_it04
    ch00_it05 --> ch04_it04
    ch04_it05["ch04.it05: Counting Pages: Your First EXPLAIN"]
    ch04_it03 --> ch04_it05
    ch04_it04 --> ch04_it05
    ch00_it01 --> ch04_it05
    ch01_it08 --> ch04_it05
    ch05_it01["ch05.it01: B+Tree Search and Fan-Out"]
    ch04_it02 --> ch05_it01
    ch04_it05 --> ch05_it01
    ch00_it06 --> ch05_it01
    ch00_it07 --> ch05_it01
    ch05_it02["ch05.it02: B+Tree Insertion and Splits"]
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Deletion, Underflow and Index Bloat"]
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Composite Indexes and Key Order"]
    ch05_it01 --> ch05_it04
    ch01_it08 --> ch05_it04
    ch05_it05["ch05.it05: Covering, Partial and Expression Indexes"]
    ch05_it04 --> ch05_it05
    ch05_it06["ch05.it06: Choosing an Access Path"]
    ch05_it01 --> ch05_it06
    ch05_it05 --> ch05_it06
    ch04_it05 --> ch05_it06
    ch05_it07["ch05.it07: LSM Writes: Log, Memtable and SSTables"]
    ch00_it05 --> ch05_it07
    ch00_it06 --> ch05_it07
    ch05_it08["ch05.it08: LSM Reads: Newest Wins, Filters Skip"]
    ch05_it07 --> ch05_it08
    ch00_it06 --> ch05_it08
    ch05_it09["ch05.it09: Compaction: Tiered versus Leveled"]
    ch05_it08 --> ch05_it09
    ch05_it10["ch05.it10: B+Tree versus LSM: Counting Amplification"]
    ch05_it03 --> ch05_it10
    ch05_it09 --> ch05_it10
    ch06_it01["ch06.it01: Transactions: All or Nothing, and Kept"]
    ch02_it07 --> ch06_it01
    ch00_it05 --> ch06_it01
    ch06_it02["ch06.it02: Steal, No-Force and Why Redo and Undo Exist"]
    ch06_it01 --> ch06_it02
    ch04_it04 --> ch06_it02
    ch06_it03["ch06.it03: The Write-Ahead Rule"]
    ch06_it02 --> ch06_it03
    ch00_it05 --> ch06_it03
    ch06_it04["ch06.it04: Commit Latency and Torn Pages"]
    ch06_it03 --> ch06_it04
    ch06_it05["ch06.it05: Checkpoints"]
    ch06_it03 --> ch06_it05
    ch06_it06["ch06.it06: ARIES Analysis"]
    ch06_it05 --> ch06_it06
    ch06_it07["ch06.it07: ARIES Redo: Repeating History"]
    ch06_it06 --> ch06_it07
    ch06_it08["ch06.it08: ARIES Undo and Crashes During Recovery"]
    ch06_it07 --> ch06_it08
    ch06_it09["ch06.it09: PostgreSQL Recovery and Point-in-Time Restore"]
    ch06_it08 --> ch06_it09
    ch06_it04 --> ch06_it09
    ch07_it01["ch07.it01: Schedules and Serializability"]
    ch06_it01 --> ch07_it01
    ch00_it08 --> ch07_it01
    ch07_it02["ch07.it02: Conflicts and the Precedence Graph"]
    ch07_it01 --> ch07_it02
    ch00_it07 --> ch07_it02
    ch07_it03["ch07.it03: Dirty Reads, Non-Repeatable Reads and Lost Updates"]
    ch07_it02 --> ch07_it03
    ch07_it04["ch07.it04: Phantoms and Write Skew"]
    ch07_it03 --> ch07_it04
    ch01_it07 --> ch07_it04
    ch07_it05["ch07.it05: Isolation Levels in PostgreSQL"]
    ch07_it04 --> ch07_it05
    ch07_it06["ch07.it06: Shared, Exclusive and Two-Phase Locking"]
    ch07_it02 --> ch07_it06
    ch07_it03 --> ch07_it06
    ch07_it07["ch07.it07: PostgreSQL Row and Table Locks"]
    ch07_it06 --> ch07_it07
    ch07_it05 --> ch07_it07
    ch02_it07 --> ch07_it07
    ch07_it08["ch07.it08: Deadlocks and Retries"]
    ch07_it07 --> ch07_it08
    ch00_it07 --> ch07_it08
    ch07_it09["ch07.it09: Protecting Rows That Do Not Exist Yet"]
    ch07_it04 --> ch07_it09
    ch07_it07 --> ch07_it09
    ch03_it03 --> ch07_it09
    ch05_it01 --> ch07_it09
    ch08_it01["ch08.it01: Row Versions: xmin, xmax and ctid"]
    ch04_it02 --> ch08_it01
    ch02_it07 --> ch08_it01
    ch06_it09 --> ch08_it01
    ch08_it02["ch08.it02: Snapshots and the Visibility Test"]
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Read Committed versus Repeatable Read"]
    ch08_it02 --> ch08_it03
    ch07_it05 --> ch08_it03
    ch07_it07 --> ch08_it03
    ch08_it04["ch08.it04: The Write-Skew Hole in Snapshot Isolation"]
    ch08_it03 --> ch08_it04
    ch07_it04 --> ch08_it04
    ch07_it02 --> ch08_it04
    ch08_it05["ch08.it05: Serializable Snapshot Isolation"]
    ch08_it04 --> ch08_it05
    ch07_it08 --> ch08_it05
    ch07_it09 --> ch08_it05
    ch08_it06["ch08.it06: Dead Tuples, Vacuum and Bloat"]
    ch08_it02 --> ch08_it06
    ch04_it03 --> ch08_it06
    ch08_it07["ch08.it07: HOT Updates, the Visibility Map and Freezing"]
    ch08_it06 --> ch08_it07
    ch05_it05 --> ch08_it07
    ch09_it01["ch09.it01: Plan Trees and the Pull Model"]
    ch01_it08 --> ch09_it01
    ch00_it07 --> ch09_it01
    ch05_it06 --> ch09_it01
    ch09_it02["ch09.it02: Nested Loop Joins"]
    ch09_it01 --> ch09_it02
    ch01_it04 --> ch09_it02
    ch09_it03["ch09.it03: Hash Joins and Merge Joins"]
    ch09_it02 --> ch09_it03
    ch00_it06 --> ch09_it03
    ch09_it04["ch09.it04: Sorts, Aggregates and work_mem"]
    ch09_it03 --> ch09_it04
    ch01_it07 --> ch09_it04
    ch09_it05["ch09.it05: Statistics and Row Estimates"]
    ch05_it06 --> ch09_it05
    ch01_it07 --> ch09_it05
    ch09_it06["ch09.it06: The Cost Model and Plan Choice"]
    ch09_it05 --> ch09_it06
    ch09_it03 --> ch09_it06
    ch09_it07["ch09.it07: Reading EXPLAIN (ANALYZE, BUFFERS)"]
    ch09_it02 --> ch09_it07
    ch09_it04 --> ch09_it07
    ch09_it06 --> ch09_it07
    ch09_it08["ch09.it08: Diagnosing a Bad Plan"]
    ch09_it07 --> ch09_it08
    ch05_it05 --> ch09_it08
    ch09_it09["ch09.it09: Fix It and Prove It"]
    ch09_it08 --> ch09_it09
    ch07_it07 --> ch09_it09
    ch09_it10["ch09.it10: When the Plan Is Not the Problem"]
    ch09_it07 --> ch09_it10
    ch07_it07 --> ch09_it10
    ch08_it06 --> ch09_it10
    ch09_it11["ch09.it11: Capstone I: Rescue a Slow Workload"]
    ch09_it09 --> ch09_it11
    ch09_it10 --> ch09_it11
    ch03_it08 --> ch09_it11
    ch09_it12["ch09.it12: Capstone II: Incident Review Across the Engine"]
    ch09_it11 --> ch09_it12
    ch05_it10 --> ch09_it12
    ch06_it09 --> ch09_it12
    ch08_it05 --> ch09_it12
```

## Chapter 0: Pre-training: The Ground a Database Stands On *(Pre-Training)*

Short hand traces for the tooling, logic, storage, data structures and concurrency that every later chapter reuses.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | The Workbench: Server, Client and a Throwaway Database | `procedural` | server versus client (psql), SQL script and statement terminator, disposable, resettable database | editing a text file and running a given terminal command | psql is the database itself; Pressing Enter runs a statement even without a semicolon |
| `ch00.it02` | Sets, Bags and Tuples | `conceptual` | set versus bag (multiset), tuple with named attributes, order as an explicit extra property | whole-number arithmetic, fractions and percentages | Every collection of rows has a natural first row; Removing duplicates never changes a count or total |
| `ch00.it03` | Predicates and For-Every Questions | `procedural` | predicate, AND, OR, NOT truth tables, for-every and there-exists | ch00.it02 | NOT (A AND B) means (NOT A) AND (NOT B); The opposite of 'all passed' is 'none passed' |
| `ch00.it04` | Bytes, Blocks and the Price of a Trip to Storage | `mixed` | byte offset and KiB/MiB units, fixed-size block transfer, random versus sequential access cost | whole-number arithmetic, fractions and percentages | Reading one byte from storage transfers only one byte; SSDs make storage as fast as memory |
| `ch00.it05` | write(), the Page Cache, fsync and What a Crash Erases | `conceptual` | volatile page cache, fsync as a durability barrier, partial and reordered writes | ch00.it04 | A successful write() means the data is on disk; Writes reach disk in the order the program issued them |
| `ch00.it06` | Finding Things: Binary Search, Merging and Hash Buckets | `procedural` | binary search on sorted keys, merging sorted lists, hash function into buckets | reading short code or pseudocode, whole-number arithmetic, fractions and percentages | A hash table can efficiently return all keys between 10 and 20; Doubling the data doubles binary search steps |
| `ch00.it07` | Trees, Directed Graphs and Cycles | `conceptual` | root, child and leaf, directed edge and path, cycle | reading short code or pseudocode | Any two connected nodes form a cycle; Edge direction does not matter when looking for a cycle |
| `ch00.it08` | Two Workers, One Balance | `conceptual` | interleaving, race condition, mutual exclusion | reading short code or pseudocode | One line of code executes as one indivisible step; A bug that rarely appears is practically harmless |

## Chapter 1: Relations and Core SQL

On one small course-enrolment database, each query is a chain of operators that takes tables in, puts a table out and can be executed by hand.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Relations, Schemas and Keys | `conceptual` | relation and schema, candidate and primary key, foreign key reference | ch00.it01, ch00.it02 | A column unique in today's data is therefore a key; A foreign key must share its column name with the key it references |
| `ch01.it02` | Selection and Projection: σ, π and SELECT–WHERE | `mixed` | selection (row filter), projection (column choice), operator composition | ch01.it01, ch00.it03 | SQL's SELECT keyword is the algebra's selection operator; Projecting fewer columns can never produce duplicate rows |
| `ch01.it03` | NULL and Three-Valued Logic | `conceptual` | NULL as missing value, UNKNOWN truth value, IS NULL and COALESCE | ch01.it02 | NULL = NULL evaluates to true; WHERE score <> 50 returns rows whose score is NULL |
| `ch01.it04` | Joins: Product, Then Filter | `mixed` | Cartesian product, join predicate, inner join | ch01.it01, ch01.it03 | A join returns at most one row per left-table row; The database must build the full product before filtering |
| `ch01.it05` | Outer Joins and the ON versus WHERE Trap | `procedural` | preserved side, NULL padding, ON versus WHERE filtering | ch01.it03, ch01.it04 | A LEFT JOIN condition can move to WHERE without changing results; A LEFT JOIN returns exactly as many rows as the left table |
| `ch01.it06` | Set Operations | `procedural` | UNION versus UNION ALL, INTERSECT and EXCEPT, union compatibility | ch00.it02, ch01.it02 | UNION and UNION ALL differ only in speed; A EXCEPT B equals B EXCEPT A |
| `ch01.it07` | Grouping and Aggregation | `procedural` | grouping key, aggregate function, HAVING | ch01.it03, ch01.it04 | COUNT(column) counts every row; WHERE can filter on an aggregate result |
| `ch01.it08` | The Logical Order of a Query | `conceptual` | logical clause order, alias visibility, ORDER BY with LIMIT | ch01.it05, ch01.it07 | Clauses execute in the order they are written; LIMIT without ORDER BY returns the earliest inserted rows |
| `ch01.it09` | From English to Algebra to SQL | `procedural` | result grain (what one row means), join fan-out, hand-computed test case | ch01.it06, ch01.it08 | A query that runs without error answers the question; DISTINCT is the right repair for unexpected duplicates |

## Chapter 2: Complex SQL: Composing, Windowing, Recursing and Writing

Hard queries are small queries composed in named steps whose grain you check one at a time.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Subqueries: Scalar, IN and Derived Tables | `procedural` | scalar subquery, IN membership subquery, derived table in FROM | ch01.it03, ch01.it09 | NOT IN is always the safe opposite of IN; A scalar subquery silently takes the first of several rows |
| `ch02.it02` | Correlated Subqueries, EXISTS and For-Every Questions | `mixed` | correlation with the outer row, EXISTS / NOT EXISTS (semi- and anti-join), double negation for 'every' | ch02.it01, ch00.it03 | IN (required courses) means the student has all of them; The columns selected inside EXISTS change its answer |
| `ch02.it03` | Common Table Expressions | `procedural` | WITH clause, stepwise composition, intermediate grain check | ch02.it01, ch01.it07 | A CTE is always computed once and stored first; A CTE remains available to later statements |
| `ch02.it04` | Window Functions: Partition, Order, Rank | `procedural` | OVER with PARTITION BY, window ORDER BY, ROW_NUMBER, RANK, DENSE_RANK | ch01.it08, ch02.it03 | A window function collapses rows like GROUP BY; ROW_NUMBER and RANK agree when values tie |
| `ch02.it05` | Window Frames and Neighboring Rows | `procedural` | window frame, ROWS versus RANGE peers, LAG and LEAD | ch02.it04 | A running SUM always advances one row at a time; LAG reads the previously stored row of the table |
| `ch02.it06` | Recursive Queries over Hierarchies | `procedural` | anchor and recursive members, per-iteration working table, cycle guard | ch02.it03, ch01.it06, ch00.it07 | The recursive member sees every row produced so far; UNION ALL recursion always terminates by itself |
| `ch02.it07` | Changing Data Safely | `procedural` | INSERT, UPDATE, DELETE, BEGIN / ROLLBACK safety net, ON CONFLICT upsert with RETURNING | ch01.it04, ch02.it01 | DELETE without WHERE is rejected as unsafe; UPDATE ... FROM with several matches applies each match in turn |

## Chapter 3: Schema Design and Normalization

A good schema states each fact once and lets the database refuse impossible states.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Entities, Relationships and Cardinality | `conceptual` | entity and attribute, cardinality (1:1, 1:N, M:N), optional versus mandatory participation | ch01.it01 | Every noun in the requirements becomes a table; Cardinality can be read off the current data |
| `ch03.it02` | From Diagram to Tables | `procedural` | foreign key placement, junction table, surrogate versus natural key | ch03.it01 | In 1:N the foreign key belongs on the 'one' side; A many-to-many link can live in a comma-separated column |
| `ch03.it03` | Constraints: Making Bad States Unrepresentable | `procedural` | NOT NULL and CHECK, UNIQUE and PRIMARY KEY, foreign key delete actions | ch03.it02, ch01.it03, ch02.it07 | CHECK (age > 0) rejects a NULL age; PostgreSQL automatically indexes foreign key columns |
| `ch03.it04` | Redundancy and the Three Anomalies | `conceptual` | redundant fact, update anomaly, insertion and deletion anomalies | ch02.it07, ch03.it02 | Redundancy only wastes disk space; Any repeated value in a column is a design flaw |
| `ch03.it05` | Functional Dependencies and Keys | `conceptual` | functional dependency, attribute closure, candidate keys from dependencies | ch03.it04, ch00.it03, ch01.it01 | If A determines B then B determines A; A table has exactly one candidate key |
| `ch03.it06` | First to Third Normal Form | `procedural` | atomic values (1NF), partial dependency (2NF), transitive dependency (3NF) | ch03.it05 | 2NF can be violated when every candidate key is a single column; Adding an auto-increment id puts a table in 3NF |
| `ch03.it07` | BCNF and Lossless Decomposition | `procedural` | Boyce–Codd normal form, lossless-join test, dependency preservation | ch03.it06, ch01.it04 | Any split is safe because a join restores the table; 3NF and BCNF are two names for one rule |
| `ch03.it08` | Design Capstone and Deliberate Denormalization | `mixed` | denormalization trade-off, derived data upkeep, materialized view | ch03.it03, ch03.it07, ch02.it03 | Normalized schemas are inherently too slow for real systems; A materialized view updates itself when base tables change |

## Chapter 4: Pages, Heap Files and the Buffer Pool

A table is a file of fixed-size pages, and every query is paid for in pages touched.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | A Row as Bytes | `mixed` | tuple header and null bitmap, variable-length field, alignment padding | ch00.it04, ch01.it03 | A row occupies the sum of its declared column widths; A NULL column takes the same space as a value |
| `ch04.it02` | The Slotted Page | `procedural` | slot directory (line pointers), free space between slots and tuples, record id (page, slot) | ch04.it01 | The slot number is the row's byte offset; Deleting a row immediately shrinks the file |
| `ch04.it03` | Heap Files, Free Space and Oversized Values | `conceptual` | unordered heap file, free space map, out-of-line storage (TOAST) | ch04.it02 | Heap rows stay sorted by primary key; Every value is stored inside its row whatever its size |
| `ch04.it04` | The Buffer Pool | `conceptual` | buffer frame and pin, dirty page and deferred write, clock-sweep eviction | ch04.it02, ch00.it05 | A modified page reaches disk when the statement finishes; Every buffer miss is a physical disk read |
| `ch04.it05` | Counting Pages: Your First EXPLAIN | `procedural` | Seq Scan plan node, shared buffers hit versus read, pages per table | ch04.it03, ch04.it04, ch00.it01, ch01.it08 | Selecting one column reads fewer heap pages than SELECT *; A selective WHERE reads fewer pages even without an index |

## Chapter 5: Index Structures: B+Trees and LSM Trees

B+trees update sorted pages in place to favor reads, while LSM trees buffer, flush and merge to favor writes.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | B+Tree Search and Fan-Out | `procedural` | index entry pointing to a record id, separator keys and linked leaves, fan-out and height | ch04.it02, ch04.it05, ch00.it06, ch00.it07 | A B-tree is a binary tree; An index is a sorted copy of the whole table |
| `ch05.it02` | B+Tree Insertion and Splits | `procedural` | leaf split, separator promotion, root split | ch05.it01 | A B+tree grows taller by adding a level under the leaves; Every insert reorganizes the whole tree |
| `ch05.it03` | Deletion, Underflow and Index Bloat | `procedural` | underflow, borrow or merge, fill factor and bloat | ch05.it02 | Deleting rows immediately shrinks the index; Production engines always merge nodes that fall below half full |
| `ch05.it04` | Composite Indexes and Key Order | `mixed` | lexicographic key order, leading-column prefix, equality before range | ch05.it01, ch01.it08 | An index on (a, b) serves a filter on b alone just as well; Column order in a composite index does not matter |
| `ch05.it05` | Covering, Partial and Expression Indexes | `mixed` | covering index and index-only scan, partial index, expression index | ch05.it04 | A plain index on email serves WHERE lower(email) = ...; A partial index helps a query whatever its WHERE clause says |
| `ch05.it06` | Choosing an Access Path | `mixed` | selectivity as matching fraction, random heap fetches, bitmap heap scan | ch05.it01, ch05.it05, ch04.it05 | Using an index is always faster; A Seq Scan in a plan proves something is broken |
| `ch05.it07` | LSM Writes: Log, Memtable and SSTables | `procedural` | memtable, write log for recovery, flush to immutable SSTable, tombstone | ch00.it05, ch00.it06 | An update edits the existing SSTable in place; A delete removes the old value immediately |
| `ch05.it08` | LSM Reads: Newest Wins, Filters Skip | `procedural` | newest-to-oldest lookup, Bloom filter, sparse block index | ch05.it07, ch00.it06 | A Bloom filter 'maybe' means the key is present; Any file holding the key gives its current value |
| `ch05.it09` | Compaction: Tiered versus Leveled | `procedural` | compaction as multiway merge, tiered versus leveled layout, safe tombstone removal | ch05.it08 | Compaction is optional tidying with no effect on reads; Any compaction that meets a tombstone can discard it |
| `ch05.it10` | B+Tree versus LSM: Counting Amplification | `conceptual` | write amplification, read amplification, space amplification | ch05.it03, ch05.it09 | LSM trees are simply faster than B+trees; Sequential writes mean an LSM writes less total data |

## Chapter 6: Durability: Write-Ahead Logging and Recovery

Make the intent durable before the data, and a crash becomes a history that can be replayed.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Transactions: All or Nothing, and Kept | `conceptual` | atomicity, durability, commit versus abort | ch02.it07, ch00.it05 | Each statement inside BEGIN is permanent once it succeeds; ACID consistency means replicas show the same data |
| `ch06.it02` | Steal, No-Force and Why Redo and Undo Exist | `conceptual` | force versus no-force, steal versus no-steal, redo and undo obligations | ch06.it01, ch04.it04 | COMMIT writes every changed data page to disk; Uncommitted changes can never reach the data files |
| `ch06.it03` | The Write-Ahead Rule | `mixed` | log record with before and after images, LSN and page LSN, write-ahead rule, commit record flush | ch06.it02, ch00.it05 | The log is a diagnostic text file that is safe to delete; Logging must make commits slower than forcing the data pages |
| `ch06.it04` | Commit Latency and Torn Pages | `mixed` | group commit, asynchronous commit, torn page and full-page image | ch06.it03 | Turning off synchronous_commit can corrupt the database; Writing an 8 KiB page to disk is atomic |
| `ch06.it05` | Checkpoints | `conceptual` | fuzzy checkpoint, dirty page table, active transaction table | ch06.it03 | A checkpoint makes all earlier log records disposable; A checkpoint halts all transactions until every page is flushed |
| `ch06.it06` | ARIES Analysis | `procedural` | analysis pass, winner and loser transactions, recovery LSN (recLSN) | ch06.it05 | Recovery starts at the first record ever logged; A transaction whose pages reached disk counts as committed |
| `ch06.it07` | ARIES Redo: Repeating History | `procedural` | repeating history, page LSN test, redo start point | ch06.it06 | Redo replays only committed transactions; Reapplying every record blindly is always safe |
| `ch06.it08` | ARIES Undo and Crashes During Recovery | `procedural` | backward undo of losers, compensation log record (CLR), undo-next pointer | ch06.it07 | A crash during recovery requires undoing the undo; Undo restores whole pages to their pre-transaction image |
| `ch06.it09` | PostgreSQL Recovery and Point-in-Time Restore | `conceptual` | redo-only crash recovery, old row versions plus commit status, base backup plus WAL replay | ch06.it08, ch06.it04 | PostgreSQL implements ARIES, undo pass included; Archived WAL is a complete backup without any base backup |

## Chapter 7: Isolation: Schedules, Anomalies and Locks

Concurrency is fully correct when the outcome matches some one-at-a-time order, and each anomaly is a distinct way of failing that test.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Schedules and Serializability | `conceptual` | schedule, serial execution, serializable outcome | ch06.it01, ch00.it08 | Serializable means transactions physically run one at a time; Only the order in which transactions started counts as correct |
| `ch07.it02` | Conflicts and the Precedence Graph | `procedural` | conflicting operation pair, precedence graph, cycle test | ch07.it01, ch00.it07 | Two reads of the same row conflict; Transactions that never write the same row cannot form a cycle |
| `ch07.it03` | Dirty Reads, Non-Repeatable Reads and Lost Updates | `mixed` | dirty read, non-repeatable read, lost update | ch07.it02 | BEGIN and COMMIT alone prevent lost updates; Read-then-write in application code is as safe as one UPDATE |
| `ch07.it04` | Phantoms and Write Skew | `conceptual` | predicate read, phantom, write skew | ch07.it03, ch01.it07 | Write skew needs both transactions to update the same row; A phantom is another name for a dirty read |
| `ch07.it05` | Isolation Levels in PostgreSQL | `mixed` | Read Committed, Repeatable Read, Serializable | ch07.it04 | PostgreSQL defaults to Serializable; Read Uncommitted permits dirty reads in PostgreSQL |
| `ch07.it06` | Shared, Exclusive and Two-Phase Locking | `procedural` | shared and exclusive locks, compatibility matrix, strict two-phase locking | ch07.it02, ch07.it03 | Releasing a lock as soon as the row has been used is safe; Two-phase locking prevents deadlocks |
| `ch07.it07` | PostgreSQL Row and Table Locks | `procedural` | SELECT FOR UPDATE row lock, table lock modes, lock wait queue | ch07.it06, ch07.it05, ch02.it07 | FOR UPDATE blocks other sessions' plain SELECTs; A waiting ALTER TABLE cannot delay queries that arrive after it |
| `ch07.it08` | Deadlocks and Retries | `procedural` | wait-for graph, deadlock victim, consistent lock order and retry | ch07.it07, ch00.it07 | A deadlocked database hangs until restarted; Retrying only the failed statement is enough |
| `ch07.it09` | Protecting Rows That Do Not Exist Yet | `mixed` | predicate or range lock, parent-row lock (materialized conflict), constraint as a guard | ch07.it04, ch07.it07, ch03.it03, ch05.it01 | FOR UPDATE on an empty result stops matching inserts; Checking first in application code enforces uniqueness |

## Chapter 8: MVCC: Versions, Snapshots and Serializable

Writers add row versions instead of overwriting, so each reader sees the database as of its snapshot.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Row Versions: xmin, xmax and ctid | `procedural` | transaction id, xmin and xmax, version chain | ch04.it02, ch02.it07, ch06.it09 | UPDATE overwrites the row in place; A non-zero xmax proves the row is deleted |
| `ch08.it02` | Snapshots and the Visibility Test | `procedural` | snapshot of in-progress transactions, commit status lookup, visibility test | ch08.it01 | Every lower transaction id is visible to a higher one; Taking a snapshot copies the database |
| `ch08.it03` | Read Committed versus Repeatable Read | `mixed` | per-statement snapshot, per-transaction snapshot, concurrent-update serialization error | ch08.it02, ch07.it05, ch07.it07 | Under MVCC two writers of the same row never block; Repeatable Read freezes its view at BEGIN |
| `ch08.it04` | The Write-Skew Hole in Snapshot Isolation | `conceptual` | snapshot isolation guarantee, read-write antidependency | ch08.it03, ch07.it04, ch07.it02 | Consistent snapshots guarantee serializable results; PostgreSQL Repeatable Read prevents write skew |
| `ch08.it05` | Serializable Snapshot Isolation | `conceptual` | SIRead predicate locks, dangerous structure, abort-and-retry contract | ch08.it04, ch07.it08, ch07.it09 | PostgreSQL Serializable blocks like strict two-phase locking; A serialization failure is a bug rather than a signal to retry |
| `ch08.it06` | Dead Tuples, Vacuum and Bloat | `mixed` | dead tuple, removal horizon from old snapshots, table and index bloat | ch08.it02, ch04.it03 | DELETE frees disk space immediately; VACUUM always returns space to the operating system |
| `ch08.it07` | HOT Updates, the Visibility Map and Freezing | `mixed` | heap-only tuple (HOT) update, visibility map, freezing against id wraparound | ch08.it06, ch05.it05 | Updating an unindexed column never touches any index; Transaction ids can never run out |

## Chapter 9: Query Execution, Planning and Tuning

The planner runs the cheapest plan it can estimate, and tuning means finding where estimates, access paths or waiting go wrong.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch09.it01` | Plan Trees and the Pull Model | `conceptual` | operator tree, row-at-a-time pull, streaming versus blocking operator | ch01.it08, ch00.it07, ch05.it06 | Each node finishes entirely before its parent starts; LIMIT always makes a query cheap |
| `ch09.it02` | Nested Loop Joins | `procedural` | outer and inner input, inner index lookup, loops multiplier | ch09.it01, ch01.it04 | A nested loop is always the slow join; An inner node's printed time is already totalled across loops |
| `ch09.it03` | Hash Joins and Merge Joins | `procedural` | build and probe, merge join on sorted inputs, spill into batches | ch09.it02, ch00.it06 | A hash join works for any join condition; A merge join always needs explicit Sort nodes |
| `ch09.it04` | Sorts, Aggregates and work_mem | `mixed` | external merge sort, hash versus sorted aggregation, per-operation memory budget | ch09.it03, ch01.it07 | work_mem caps memory for the whole query; Raising work_mem globally costs nothing |
| `ch09.it05` | Statistics and Row Estimates | `mixed` | ANALYZE sample statistics, selectivity estimate, independence assumption | ch05.it06, ch01.it07 | The planner counts matching rows before choosing a plan; Statistics update instantly after each write |
| `ch09.it06` | The Cost Model and Plan Choice | `mixed` | cost units per page and tuple, startup versus total cost, join order search | ch09.it05, ch09.it03, rearranging a single equation | Cost is the predicted time in milliseconds; FROM-clause order dictates join order |
| `ch09.it07` | Reading EXPLAIN (ANALYZE, BUFFERS) | `procedural` | estimated versus actual rows, per-loop time and rows, per-node buffers, self time by subtraction | ch09.it02, ch09.it04, ch09.it06 | The node with the largest printed time is the culprit; EXPLAIN ANALYZE on an UPDATE changes nothing |
| `ch09.it08` | Diagnosing a Bad Plan | `procedural` | first large misestimate, index-unusable predicate, wasted work (removed rows, spills) | ch09.it07, ch05.it05 | Adding an index fixes every slow query; The topmost slow node is where the problem starts |
| `ch09.it09` | Fix It and Prove It | `procedural` | query rewrite, evidence-based index, extended statistics, before/after verification | ch09.it08, ch07.it07 | A faster query needs no check of its results; Creating an index has no effect on concurrent writers |
| `ch09.it10` | When the Plan Is Not the Problem | `mixed` | total versus mean time (pg_stat_statements), wait events and lock blocking, bloat as hidden cost | ch09.it07, ch07.it07, ch08.it06 | A good plan means the query cannot be slow in production; The slowest single execution is always the best tuning target |
| `ch09.it11` | Capstone I: Rescue a Slow Workload | `mixed` | workload triage, evidence-to-hypothesis chain, trade-off defense | ch09.it09, ch09.it10, ch03.it08 | Every slow query should get its own index; A plan tuned on tiny data behaves the same at scale |
| `ch09.it12` | Capstone II: Incident Review Across the Engine | `mixed` | symptom-to-layer mapping, history and log reconstruction, layered remedy | ch09.it11, ch05.it10, ch06.it09, ch08.it05 | A commit missing after a crash always means a database bug; Raising the isolation level fixes every correctness fault |
