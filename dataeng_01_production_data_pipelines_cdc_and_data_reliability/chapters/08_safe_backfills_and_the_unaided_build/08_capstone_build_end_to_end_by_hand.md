## Capstone Build: End to End by Hand

A team builds four parts: a change reader, a log, a loader and a daily revenue table. Each passes its own tests. In the first week one order shows the wrong amount, although no part crashed and no row went missing. The fault was in what one part **assumed** about another.

This unit is about building the whole path yourself and proving that it holds together.

### Advance Organizer

**Goal.** Starting from blank files and a database you have never seen, build capture → log → bronze → silver → gold, with schema checks, contract gates and a backfill. Then pass tests that try to break it.

**What you bring.**

- **ch08.it07, design on an unseen database:** you profiled the source and wrote a decision record saying which tables to capture, how, and what must stay true.
- **ch04.it05, crash drills:** you stopped a pipeline at every step and checked that it recovered.

**When this procedure applies.** A transactional database feeds dashboards, ML features or a search index, and deletes, retries, late data and schema changes can all happen.

**Four incidents this build must survive**

| Incident | What people saw | Promise that broke |
| --- | --- | --- |
| A producer renames `amount_cents` to `total_cents`; the loader fills the missing field with 0 | Revenue quietly falls | Unknown shapes stop the pipeline |
| A loader writes, dies before saving its place, then appends again | Revenue is inflated | A retry changes nothing |
| An older change or a late order arrives after newer data | A daily total is wrong | Arrival order does not decide the answer |
| A job polls `updated_at` using locking reads in a long transaction | Checkout writes stall, and deleted orders live on | Capture neither blocks the source nor loses deletes |

On the last row: polling cannot safely capture deletes, because a hard-deleted row is never returned by the next `SELECT`. In PostgreSQL a plain `SELECT` does not block writers. The stall comes from locking reads such as `FOR UPDATE`, held open for a long time.

**Recap of log-based CDC.** It reads committed changes from the database's write-ahead log, so it sees deletes and in-between states without querying your tables. It can still **deliver a change more than once**.

**Two new ideas**

- **End-to-end position tracing:** every change carries its source position through every layer, so you can ask each layer, "Do you have it?"
- **Acceptance tests derived from invariants:** each promise becomes a test that attacks it.

> [!question] Entry Prediction  
> Your loader remembers, for each row, the commit position of the last change it applied. It applies a new change only if `new_position > stored_position`. Its unit tests pass.
>
> One source transaction, committed at position 110, sets order 3 to 800 and then to 900. What does your table show?

> [!check]- Answer & Why  
> It shows **800**. Both changes carry commit position 110. The first is applied, then the second fails the test `110 > 110` and is discarded as a "duplicate".
>
> The reader was right to report position 110, and the loader was right to reject repeats. Together they lose data. The position needs a second part: **(commit position, order within the transaction)**.

### Conceptual Why + Worked Example

#### Idea 1: trace one position through every hop

```mermaid
flowchart LR
    S["Source database<br/>saves: confirmed position"] -->|"change + (lsn, seq)"| L["Partitioned log<br/>partition, offset"]
    L --> B["Bronze<br/>raw, keyed by (lsn, seq)"]
    B --> G{"Contract gate"}
    G -->|pass| V["Silver<br/>one row per key + (lsn, seq)"]
    G -->|fail| Q["Quarantine<br/>(lsn, seq) + reason"]
    V --> D["Gold<br/>daily totals + through_lsn"]
    B -.->|"backfill up to a pinned position"| D
```

`lsn` is the log sequence number of the commit, and `seq` counts changes inside that transaction. The pair is the change's permanent name. A log offset is **not** permanent: append the same change twice and it gets two offsets.

Each hop saves its own cursor, and that cursor decides what a restart does.

| Hop | Saved cursor | Saved only after | On restart |
| --- | --- | --- | --- |
| Capture | Confirmed position, held by the source | The log is forced to disk | Source sends later commits again |
| Log consumer | Next offset per partition | In the same transaction as the data | Re-reads uncommitted work |
| Silver | `(lsn, seq)` per key | In that same transaction | Rejects old and repeated changes |

Every hop is **at-least-once**: it may repeat but must not skip. Exactly-once delivery does not happen by itself. The effect happens once only because the **sink is idempotent**.

#### Idea 2: turn each promise into an attack

For each invariant, do four things:

1. Create the hostile condition.
2. Run the pipeline.
3. Compare with an answer computed **directly from the source**, without using pipeline code.
4. Remove the protection on purpose and confirm that the test fails. Call this a **sabotage check**.

| Invariant | Attack |
| --- | --- |
| I1. Silver and gold converge to source state | Updates, a delete, a late order, a date correction |
| I2. Replays change nothing | Resend everything; resend one old change alone |
| I3. A crash loses nothing and doubles nothing | Die at every step |
| I4. A damaged log tail does not poison later data | Leave a half-written line |
| I5. Unknown shapes are never confirmed | Rename a column |
| I6. Bad values never reach silver or gold | Send a negative amount |
| I7. Backfill is deterministic and applies the same rules | Rebuild from a pinned position while new data arrives |

#### Build order from blank files

Write the invariants first. Then build in the direction data flows: registry, log, capture, sink, backfill, trace. The five parts below join into one file, `pipeline.py`. It uses only Python's standard library, with SQLite as the warehouse.

#### Part 1: crash switch and schema registry

```python
import hashlib, json, os, sqlite3

class Crash(Exception): pass
class SchemaDrift(Exception): pass
class Breaker(Exception): pass

FUSE = None                          # tests set n: die at the n-th crash point reached
def crashpoint():
    global FUSE
    if FUSE is not None:
        FUSE -= 1
        if FUSE == 0:
            raise Crash

# ---------- 1. Registry: full + transitive compatibility ----------
TYPES = {"int": int, "str": str, "null": type(None)}

def can_read(reader, writer):
    for name, r in reader.items():
        if name not in writer:
            if "default" not in r:
                return False
        elif not set(writer[name]["type"]) <= set(r["type"]):
            return False
    return True

def register(registry, new):
    for old in registry:
        if not (can_read(new, old) and can_read(old, new)):
            raise ValueError("incompatible schema: block the deploy")
    registry.append(new)
    return len(registry)             # schema ID

def schema_id_for(registry, row):
    for sid in range(len(registry), 0, -1):
        s = registry[sid - 1]
        if set(row) == set(s) and all(
                type(row[f]) in [TYPES[t] for t in s[f]["type"]] for f in s):
            return sid
    raise SchemaDrift(f"unregistered row shape: {sorted(row)}")
```

**Why.** `register` checks both directions against **every** earlier version, because old data and old readers both still exist. `schema_id_for` demands an exact set of fields. A renamed column therefore raises an error instead of turning into nulls.

#### Part 2: the log

```python
# ---------- 2. Log: one append-only file per partition ----------
class Log:
    def __init__(self, folder, partitions=3):
        os.makedirs(folder, exist_ok=True)
        self.paths = [os.path.join(folder, f"p{i}.jsonl") for i in range(partitions)]
        for path in self.paths:
            open(path, "ab").close()
            with open(path, "rb+") as f:          # cut a half-written last line
                data = f.read()
                f.truncate(data.rfind(b"\n") + 1)

    def partition(self, key):        # hashlib: stable across restarts; hash() may not be
        return hashlib.sha256(str(key).encode()).digest()[0] % len(self.paths)

    def append(self, msg):
        with open(self.paths[self.partition(msg["key"])], "ab") as f:
            f.write((json.dumps(msg, sort_keys=True) + "\n").encode())
            f.flush()
            os.fsync(f.fileno())

    def read(self, p, offset):
        with open(self.paths[p], "rb") as f:
            lines = f.read().split(b"\n")[:-1]
        return [(i, json.loads(x)) for i, x in enumerate(lines)][offset:]
```

**Why.** One key always goes to one partition, which preserves that key's order. `fsync` forces the line to disk before anyone relies on it. A crash during a write can leave half a line. Without the cut, the next message is glued onto it. Cutting is safe because that change was never confirmed, so the source sends it again. This assumes a single writer process.

#### Part 3: capture

```python
# ---------- 3. Capture: persist, THEN acknowledge ----------
def capture(source, log, registry):
    for lsn, changes in source.read_after(source.confirmed):
        msgs = [{"lsn": lsn, "seq": seq, "op": op, "key": key, "row": row,
                 "sid": None if op == "d" else schema_id_for(registry, row)}
                for seq, (op, key, row) in enumerate(changes)]
        for m in msgs:               # whole transaction validated before first append
            log.append(m)
            crashpoint()
        source.confirm(lsn)
        crashpoint()
```

**Why.** Confirming tells the source it may discard that part of its log. Confirm first and crash, and the change is gone. Append first and crash, and you merely get a duplicate, which the sink can absorb.

**Plugging in the real source.** The tests use a small in-memory `Source` with two methods, `read_after` and `confirm`. That boundary is where your ch03.it06 PostgreSQL reader connects, using its publication and replication slot.

- Take the initial snapshot at the consistent handoff position. In the tests it is the first transaction, with operation `r`.
- Confirm only the end position of a fully stored transaction.
- Treat a large column marked "unchanged" in an update as "keep the old value", never as null.

#### Part 4: bronze, gate, silver, gold

```python
# ---------- 4. Sink: bronze, gate, silver, gold ----------
def open_db(path):
    db = sqlite3.connect(path)
    db.executescript("""
    CREATE TABLE IF NOT EXISTS bronze(lsn INT, seq INT, msg TEXT, PRIMARY KEY(lsn, seq));
    CREATE TABLE IF NOT EXISTS quarantine(lsn INT, seq INT, key INT, reason TEXT,
        PRIMARY KEY(lsn, seq));
    CREATE TABLE IF NOT EXISTS silver(key INT PRIMARY KEY, customer INT, day TEXT,
        amount INT, status TEXT, discount INT, deleted INT, lsn INT, seq INT);
    CREATE TABLE IF NOT EXISTS gold(day TEXT PRIMARY KEY, revenue INT, orders INT,
        through_lsn INT);
    CREATE TABLE IF NOT EXISTS gold_previous(day TEXT, revenue INT, orders INT,
        through_lsn INT);
    CREATE TABLE IF NOT EXISTS offsets(p INT PRIMARY KEY, next INT);
    """)
    return db

def violation(m):                    # the data contract, as code
    if m["op"] == "d":
        return None
    r = m["row"]
    if not 0 < r["amount_cents"] <= 10_000_000:
        return "amount outside contract range"
    if r["status"] not in {"new", "paid", "refunded"}:
        return "unknown status"
    if not r["ordered_at"].endswith("Z"):
        return "ordered_at is not UTC"
    return None

def apply_silver(db, m):
    """Position-guarded apply. Returns the days whose totals may have changed."""
    old = db.execute("SELECT day, lsn, seq FROM silver WHERE key=?",
                     (m["key"],)).fetchone()
    if old and (m["lsn"], m["seq"]) <= (old[1], old[2]):
        return set()                                   # duplicate or stale
    new_day = None
    if m["op"] == "d":                                 # tombstone keeps the position
        db.execute("""INSERT INTO silver(key, deleted, lsn, seq) VALUES(?,1,?,?)
            ON CONFLICT(key) DO UPDATE SET deleted=1, lsn=excluded.lsn,
            seq=excluded.seq""", (m["key"], m["lsn"], m["seq"]))
    else:
        r = m["row"]
        new_day = r["ordered_at"][:10]                 # UTC business day
        db.execute("INSERT OR REPLACE INTO silver VALUES(?,?,?,?,?,?,0,?,?)",
            (m["key"], r["customer_id"], new_day, r["amount_cents"], r["status"],
             r.get("discount_cents"),                  # v1 row: unknown, not 0
             m["lsn"], m["seq"]))
    return {d for d in (old[0] if old else None, new_day) if d}
```

**Why.** The guard compares the full pair. A delete leaves a **tombstone**, a marker that remembers when the row died, so an old insert cannot bring it back. The function returns both the old and new day, because moving an order dirties two totals.

```python
def write_day(db, day, revenue, orders, lsn):
    db.execute("""INSERT INTO gold VALUES(?,?,?,?) ON CONFLICT(day) DO UPDATE SET
        revenue=excluded.revenue, orders=excluded.orders,
        through_lsn=MAX(gold.through_lsn, excluded.through_lsn)""",
        (day, revenue, orders, lsn))

def refresh_day(db, day, lsn):       # recompute and overwrite, never increment
    revenue, orders = db.execute(
        """SELECT COALESCE(SUM(amount),0), COUNT(*) FROM silver
           WHERE day=? AND status='paid' AND deleted=0""", (day,)).fetchone()
    write_day(db, day, revenue, orders, lsn)

def consume(db, log, max_bad=2):
    for p in range(len(log.paths)):
        saved = db.execute("SELECT next FROM offsets WHERE p=?", (p,)).fetchone()
        batch = log.read(p, saved[0] if saved else 0)
        if not batch:
            continue
        with db:                     # data and offset: one transaction
            bad = 0
            for offset, m in batch:
                db.execute("INSERT OR IGNORE INTO bronze VALUES(?,?,?)",
                           (m["lsn"], m["seq"], json.dumps(m, sort_keys=True)))
                reason = violation(m)
                if reason:
                    bad += db.execute("INSERT OR IGNORE INTO quarantine VALUES(?,?,?,?)",
                        (m["lsn"], m["seq"], m["key"], reason)).rowcount
                    if bad > max_bad:
                        raise Breaker(reason)          # rolls the whole batch back
                    continue
                for day in apply_silver(db, m):
                    refresh_day(db, day, m["lsn"])
                crashpoint()
            db.execute("INSERT OR REPLACE INTO offsets VALUES(?,?)", (p, batch[-1][0] + 1))
            crashpoint()
        crashpoint()

def run(source, folder, registry):   # one "process lifetime"
    log = Log(os.path.join(folder, "log"))
    db = open_db(os.path.join(folder, "sink.db"))
    try:
        capture(source, log, registry)
        consume(db, log)
    finally:
        db.close()
```

**Why.** Gold is recomputed from silver, so running it twice gives the same total. Data and offset commit together, so a crash keeps both or neither. A few bad messages go to quarantine. Too many in one batch trip the circuit breaker, which halts for a person to look.

#### Part 5: backfill and trace

```python
# ---------- 5. Backfill: rebuild from bronze up to a pinned position ----------
def rebuild(db, pin):
    state = {}
    for (text,) in db.execute(
            "SELECT msg FROM bronze WHERE (lsn, seq) <= (?, ?) ORDER BY lsn, seq", pin):
        m = json.loads(text)
        if violation(m) is None:     # SAME gate as the live path
            state[m["key"]] = m      # later position replaces earlier
    days = {}
    for m in state.values():
        if m["op"] != "d" and m["row"]["status"] == "paid":
            day = m["row"]["ordered_at"][:10]
            revenue, orders = days.get(day, (0, 0))
            days[day] = (revenue + m["row"]["amount_cents"], orders + 1)
    return days

def backfill(db, expected_days):
    db.execute("BEGIN IMMEDIATE")    # hold the write lock: live writer waits
    with db:                         # commit all, or roll back all
        pin = db.execute("SELECT lsn, seq FROM bronze "
                         "ORDER BY lsn DESC, seq DESC LIMIT 1").fetchone()
        shadow = rebuild(db, pin)
        live = {d: (r, n) for d, r, n in
                db.execute("SELECT day, revenue, orders FROM gold WHERE orders > 0")}
        changed = {d for d in shadow.keys() | live.keys()
                   if shadow.get(d) != live.get(d)}
        if not changed <= expected_days:
            raise Breaker(f"unexplained differences: {changed - expected_days}")
        db.execute("DELETE FROM gold_previous")        # rollback copy
        db.execute("INSERT INTO gold_previous SELECT * FROM gold")
        for day in changed:
            write_day(db, day, *shadow.get(day, (0, 0)), pin[0])
    return pin, changed

# ---------- 6. Position tracing ----------
def trace(source, log, db, key):
    p = log.partition(key)
    silver = db.execute("SELECT lsn, seq, day FROM silver WHERE key=?", (key,)).fetchone()
    for offset, m in log.read(p, 0):
        if m["key"] != key:
            continue
        pos = (m["lsn"], m["seq"])
        def has(table):
            return db.execute(f"SELECT 1 FROM {table} WHERE lsn=? AND seq=?",
                              pos).fetchone() is not None
        print(f"{pos} {m['op']} confirmed={m['lsn'] <= source.confirmed} "
              f"log=p{p}@{offset} bronze={has('bronze')} "
              f"quarantined={has('quarantine')} "
              f"silver_holds={silver is not None and silver[:2] == pos}")
    if silver and silver[2]:
        print("gold", db.execute("SELECT * FROM gold WHERE day=?", (silver[2],)).fetchone())
```

**Why.** The rebuild reads only bronze up to the pin, so its output depends only on declared inputs and code. Here `shadow` is an in-memory stand-in for a shadow table. It is compared with live gold, and any difference you did not predict aborts the swap. Choose the pin only after every partition has been consumed up to it, as is true here after `run` finishes.

#### The attack file: `test_pipeline.py`

The first block sets up a hostile source and an independent expected answer.

```python
import copy, json, os, sqlite3, tempfile
import pipeline as P

V1 = {f: {"type": [t]} for f, t in [("order_id", "int"), ("customer_id", "int"),
      ("amount_cents", "int"), ("status", "str"), ("ordered_at", "str")]}
V2 = {**V1, "discount_cents": {"type": ["int", "null"], "default": None}}
REG = []
P.register(REG, V1); P.register(REG, V2)

class Source:                        # stand-in for Postgres + replication slot
    def __init__(self):
        self.txns, self.confirmed = [], 0
    def commit(self, lsn, *changes):
        self.txns.append((lsn, list(changes)))
    def read_after(self, lsn):
        return [t for t in self.txns if t[0] > lsn]
    def confirm(self, lsn):
        self.confirmed = lsn
    def rows(self):                  # the truth, computed without pipeline code
        out = {}
        for _, changes in self.txns:
            for op, key, row in changes:
                if op == "d": out.pop(key, None)
                else: out[key] = row
        return out

def order(op, key, cust, cents, status, at, **extra):
    return (op, key, {"order_id": key, "customer_id": cust, "amount_cents": cents,
                      "status": status, "ordered_at": at, **extra})

def hostile():
    s = Source()
    s.commit(100, order("r", 1, 7, 1200, "paid", "2026-12-20T09:00:00Z"),   # snapshot
                  order("r", 2, 8, 500, "paid", "2026-12-20T23:50:00Z"),
                  order("r", 3, 7, 800, "new", "2026-12-21T10:00:00Z"))
    s.commit(110, order("u", 3, 7, 800, "paid", "2026-12-21T10:00:00Z"),    # twice in
                  order("u", 3, 7, 900, "paid", "2026-12-21T10:00:00Z"))    # one txn
    s.commit(120, ("d", 2, None))                                           # delete
    s.commit(130, order("c", 4, 9, 2000, "paid", "2026-12-20T22:00:00Z",    # late, v2
                        discount_cents=100))
    s.commit(140, order("u", 1, 7, 1200, "paid", "2026-12-21T00:05:00Z"))   # moves day
    return s

def expected_gold(rows):
    days = {}
    for r in rows.values():
        if r["status"] == "paid":
            d = r["ordered_at"][:10]
            revenue, n = days.get(d, (0, 0))
            days[d] = (revenue + r["amount_cents"], n + 1)
    return days

def check(source, folder):
    db = sqlite3.connect(os.path.join(folder, "sink.db"))
    got = {k: (c, a, s, d) for k, c, a, s, d in db.execute(
        "SELECT key, customer, amount, status, day FROM silver WHERE deleted=0")}
    want = {k: (r["customer_id"], r["amount_cents"], r["status"], r["ordered_at"][:10])
            for k, r in source.rows().items()}
    assert got == want, ("silver differs", got, want)
    gold = {d: (r, n) for d, r, n in db.execute(
        "SELECT day, revenue, orders FROM gold WHERE orders > 0")}
    assert gold == expected_gold(source.rows()), ("gold differs", gold)
    db.close()
```

The second block holds the attacks.

```python
def fresh():
    return tempfile.mkdtemp()

def test_converges():
    s, f = hostile(), fresh()
    P.run(s, f, REG); check(s, f)

def test_full_redelivery():
    s, f = hostile(), fresh()
    P.run(s, f, REG); s.confirmed = 0; P.run(s, f, REG); check(s, f)

def test_lone_stale_message():
    s, f = hostile(), fresh()
    P.run(s, f, REG)
    log = P.Log(os.path.join(f, "log"))
    old = next(m for _, m in log.read(log.partition(2), 0) if m["key"] == 2)
    log.append(old)                  # an old insert of a row since deleted
    P.run(s, f, REG); check(s, f)

def test_crash_everywhere():
    n = 0
    while True:
        n += 1
        s, f = hostile(), fresh()
        P.FUSE = n
        try:
            P.run(s, f, REG)
            break                    # fuse longer than the run: all points covered
        except P.Crash:
            pass
        finally:
            P.FUSE = None
        P.run(s, f, REG); check(s, f)
    print("   crash points exercised:", n - 1)

def test_torn_tail():
    s, f = hostile(), fresh()
    log = P.Log(os.path.join(f, "log"))
    with open(log.paths[log.partition(1)], "ab") as fh:
        fh.write(b'{"lsn": 10')
    P.run(s, f, REG); check(s, f)

def test_drift_halts():
    s, f = hostile(), fresh()
    P.run(s, f, REG)
    bad = {"order_id": 5, "customer_id": 7, "total_cents": 10, "status": "paid",
           "ordered_at": "2026-12-22T00:00:00Z"}
    s.commit(150, ("c", 5, bad))
    try:
        P.run(s, f, REG); raise AssertionError("drift was accepted")
    except P.SchemaDrift:
        pass
    assert s.confirmed == 140
    renamed = {("total_cents" if k == "amount_cents" else k): v for k, v in V2.items()}
    try:
        P.register(copy.deepcopy(REG), renamed); raise AssertionError("rename registered")
    except ValueError:
        pass

def test_gate_and_backfill():
    s, f = hostile(), fresh()
    P.run(s, f, REG)
    s.commit(150, order("u", 4, 9, -2000, "paid", "2026-12-20T22:00:00Z",
                        discount_cents=100))
    P.run(s, f, REG)
    db = P.open_db(os.path.join(f, "sink.db"))
    assert db.execute("SELECT key FROM quarantine").fetchall() == [(4,)]
    assert db.execute("SELECT amount FROM silver WHERE key=4").fetchone() == (2000,)
    assert db.execute("SELECT discount FROM silver WHERE key=1").fetchone() == (None,)
    assert P.backfill(db, set())[1] == set()          # rebuild agrees with live
    with db:                                          # simulate an old gold bug
        db.execute("UPDATE gold SET revenue = revenue * 100 WHERE day='2026-12-21'")
    pin, changed = P.backfill(db, {"2026-12-21"})
    assert changed == {"2026-12-21"}
    before = P.rebuild(db, pin)
    s.commit(160, order("c", 6, 9, 50, "paid", "2026-12-21T01:00:00Z",
                        discount_cents=None))
    P.run(s, f, REG)
    assert P.rebuild(db, pin) == before               # pinned: new input ignored
    db.close()

if __name__ == "__main__":
    for name, fn in list(globals().items()):
        if name.startswith("test_"):
            try:
                fn(); print("PASS", name)
            except Exception as e:
                print("FAIL", name, type(e).__name__, str(e)[:150])
```

Running `python3 test_pipeline.py` passes all seven tests and exercises 25 crash points.

#### Follow order 3 through the pipeline

Calling `trace(source, log, db, 3)` after a hostile run prints:

```text
(100, 2) r confirmed=True log=p0@0 bronze=True quarantined=False silver_holds=False
(110, 0) u confirmed=True log=p0@1 bronze=True quarantined=False silver_holds=False
(110, 1) u confirmed=True log=p0@2 bronze=True quarantined=False silver_holds=True
gold ('2026-12-21', 2100, 2, 140)
```

Silver holds `(110, 1)`, the second change in that transaction. When a number looks wrong, walk these lines and find the **first hop where the expected position is missing or differs**. `through_lsn` is the latest commit position that caused that day to be recomputed. It does not prove that every earlier change has arrived.

#### Why a clean demo proves nothing

I removed one protection at a time and ran both a clean demo (two inserts) and the hostile suite.

| Protection removed | Clean demo | Caught by |
| --- | --- | --- |
| Position guard | Passes | Lone stale message only |
| `seq` in the guard | Passes | Convergence, replay, crash, torn-tail and backfill tests |
| Tombstone (row physically deleted) | Passes | Lone stale message only |
| Append before confirm | Passes | Crash test only |
| Cut of the torn line | Passes | Torn-tail test only |
| Recompute of the old day | Passes | Convergence, replay, crash, torn-tail and backfill tests |
| Gate inside backfill | Passes | Backfill test only |

Notice the first row. A full replay **in order** ends in the right state even without a guard. Only a stale change arriving alone exposes the hole.

The same table answers "but every component passed." The backfill and the live gate can each be correct alone, yet a backfill that skips the gate brings quarantined values back.

**Row counts are not enough either.** The backfill test multiplies one day's revenue by 100. Its order count is unchanged, so a count check passes. Comparing values finds it. Even value comparison cannot catch a source that itself sends the wrong unit, because the pipeline copies it faithfully. That needs contract range rules, business invariants and comparison with recent history, each with blind spots.

### Faded Example

The ML team wants a `spend` feature per customer. An order can be reassigned from one customer to another.

Add this table in `open_db`:

```sql
CREATE TABLE IF NOT EXISTS gold_customer(customer INT PRIMARY KEY, spend INT);
```

> [!question] Fill the blanks  
> Then call this function in `consume` instead of `apply_silver`.
>
> 
>
```python
def apply_with_customer(db, m):
    old = db.execute(________).fetchone()     # (1) read what? why on this line?
    days = apply_silver(db, m)
    new = None if m["op"] == "d" else m["row"]["customer_id"]
    for c in ________:                        # (2) which customers are dirty?
        db.execute(________)                  # (3) make c's total correct
    return days
```
>
> (4) Commit position 150 reassigns order 3 (900, paid) from customer 7 to customer 9 in the hostile source. What totals must your test expect for customers 7, 8 and 9?

> [!check]- Answer & Why
>
> 
>
```python
def apply_with_customer(db, m):
    old = db.execute("SELECT customer FROM silver WHERE key=?",
                     (m["key"],)).fetchone()
    days = apply_silver(db, m)
    new = None if m["op"] == "d" else m["row"]["customer_id"]
    for c in {old[0] if old else None, new} - {None}:
        db.execute("""INSERT OR REPLACE INTO gold_customer
            SELECT ?, COALESCE(SUM(amount),0) FROM silver
            WHERE customer=? AND status='paid' AND deleted=0""", (c, c))
    return days
```
>
> 1. Read the old customer **before** applying, because applying overwrites it.
> 2. Both old and new customers are dirty. After a delete only the old one exists.
> 3. Recompute and overwrite. A stale message then does harmless extra work.
> 4. Customer 7: **1200**. Customer 9: **2900** (900 + 2000). Customer 8: **0**, because order 2 was deleted.
>
> Your test must derive these from `source.rows()`. This table holds **current** values only. Training on past labels needs history with validity intervals, or future data leaks in.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| The source drops log data that your slot still needed | An unrecoverable gap | Detect it, re-snapshot, and remove rows deleted during the gap |
| Capture halts on drift for a long time | The source keeps log data and its disk fills | Alert on retention, and fix the schema promptly |
| A source restore or failover to a different history | Old and new positions may not compare | Treat it as a possible gap and re-snapshot unless continuity is proven |
| The set of captured tables changes | `seq` for a replayed transaction may shift | Drain and confirm before changing the set |
| One transaction spans several partitions | Gold briefly shows half of it | Route the group to one partition, or publish only up to a completed position |
| A value is quarantined | Silver deliberately keeps an older value | Report the difference until a later good change or a repair |
| The breaker trips | That batch and its quarantine entries roll back | The log still holds them; earlier partitions stay committed |
| Meaning changes but shape does not | The registry accepts it | Use producer ownership and semantic checks |

**Scale.** The example reads whole files and holds the write lock during the whole rebuild. At real size, build a shadow table in chunks with a checkpoint, without the lock. Then lock only to catch up and cut over. If the backfill introduces new logic, the live path must switch to that logic at the same cutover.

**Late data.** Recomputing from silver accepts an order however late it arrives. An event-time watermark is then used to label a day *provisional* or *final*. If a closed day may not change, send late events to a side output and define who handles them.

**Crash realism.** The `Crash` exception is a simulation. Before calling your build done, repeat the drill by killing the real process, as in ch04.it05.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted build: an unseen reservations database  
> Start from blank files. The table is `reservations(res_id, room_id, night, price_cents, state)`. Gold reports confirmed revenue and confirmed rooms per night.
>
| Position | Changes in one transaction (all nights are in 2026) |
| --- | --- |
| 200, snapshot | Res 1: room 101, Dec 30, 9000, confirmed. Res 2: room 102, Dec 30, 7000, confirmed |
| 210 | Res 1 price becomes 9500, then res 1 night becomes Dec 31 |
| 220 | Res 2 deleted |
| 230 | Res 3 inserted: room 103, Dec 30, 6000, confirmed |
| 240 | Res 3 cancelled |
| 250 | Res 4 inserted: room 101, Dec 31, 8000, confirmed |
>
> Then deliver everything again, and deliver res 2's snapshot insert once more on its own.
>
> Build the pipeline and tests. **Before running**, write down the expected gold rows. Also state anything your suite should flag.

> [!check]- Answer & Why  
> **Gold**
>
> - Dec 30: revenue 0, rooms 0. Res 1 moved away, res 2 was deleted and res 3 was cancelled.
> - Dec 31: revenue 17500, rooms 2.
>
> If Dec 30 still shows money, check old-night recomputation and tombstones. If res 1 is at 9500 but still on Dec 30, your guard probably ignores `seq`.
>
> **What to flag:** res 1 and res 4 are both confirmed for **room 101 on Dec 31**. Each row is valid, counts match and the pipeline copied the source faithfully. Only a business invariant finds it, such as grouping confirmed rows by room and night with `HAVING COUNT(*) > 1`. Report it to the producer. Do not silently discard one booking, since you do not know which is real.
>
> **Passing bar**
>
> - An expected answer computed without pipeline code.
> - Replay, lone-stale, crash-everywhere and torn-line tests.
> - A renamed column halts capture without confirming.
> - An invalid price is quarantined.
> - Backfill is pinned, uses the live gate and refuses unexplained differences.
> - A sabotage check shows that each test can fail.
> - A trace explains res 1 from source position to gold.

> [!question] Transfer: a search index  
> A `help_articles` table feeds an embedding search index. Each article is split into several text chunks. The index is a separate service, so it **cannot** share a transaction with your offset. After a restart, a deleted article appears in search again.
>
> Design the sink and name three tests.

> [!check]- Answer & Why  
> **Likely cause:** an older insert or update was replayed, and nothing remembered that the article had since been deleted.
>
> **Design**
>
> - Give each article a version, `(lsn, seq)`, and reject older versions. Keep a tombstone for deletes.
> - Use chunk IDs built from `(article_id, chunk_number)`, so a retry overwrites rather than adds.
> - When an article shrinks or is deleted, remove the surplus chunks too.
> - Commit the offset only **after** the index confirms the write. A crash in between causes a repeat, which must be harmless.
> - If the index cannot compare versions, keep them in your own table, use one writer per partition, and record the version after the index write succeeds.
>
> **Tests**
>
> 1. Crash between the index write and the offset commit.
> 2. Redeliver a pre-delete version on its own.
> 3. Reconcile article and chunk IDs in the index against the source.
>
> The transfer: without a shared transaction, safety comes from **idempotent, versioned writes followed by the cursor commit**.

### Retention Anchors

**Decision triggers**

- Saving a cursor? Ask what must already be durable.
- Comparing positions? Include the order within the transaction.
- Updating an aggregate? Find the old **and** new groups, then recompute.
- Running a backfill? Pin the input, reuse the live rules and explain every difference.
- A sink outside your transaction? Version the writes, then commit the offset.

**Invariants**

- Every accepted change can be traced by `(lsn, seq)` from source to output.
- Replaying or restarting does not change the final answer.
- Every difference between source and silver is explained, for example by quarantine or by lag.

**Error traps**

| The thought | The correction |
| --- | --- |
| "Each part passed, so the pipeline works." | Test the assumptions between parts. |
| "The demo looked right." | Clean data exercises almost no protection. |
| "The row counts match." | Compare values and business rules. |
| "The log delivers exactly once." | Make the sink's effect idempotent. |
| "Polling `updated_at` catches everything." | Hard deletes never show up. |

**Next:** ch08.it09 puts your build under a chaos test, and you write its incident runbook.
