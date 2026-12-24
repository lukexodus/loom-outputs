## Redis: Expiry and Atomicity

### Advance Organizer

**Where you are.** You know that a cache stores a copy under a **key** (a lookup name), and that a **TTL** limits how stale that copy can get. You know Postgres constraints can enforce rules, and that two concurrent writers can cause a lost update.

**The problem.** Several app processes often need to share small, short-lived facts, such as a one-time code, a view counter or a "this job is taken" marker. A variable inside one Node.js process is invisible to the others.

**Redis** is a separate server program that holds data in **memory** (RAM: fast, but emptied when the machine loses power). Your app is a **client**: it sends a **command** over the network and gets a **reply**.

We go in this order, because each step needs the one before it:

1. Value types, because they decide which commands work.
2. Expiry, because writes can change a key's deadline.
3. Atomicity, meaning which steps other clients cannot interrupt.
4. Durability, meaning what survives a crash.

**Lab setup**

```bash
docker run --name redis-lab -p 6379:6379 -d redis:8
docker exec -it redis-lab redis-cli    # an interactive prompt for typing commands
```

> [!question] Entry Prediction  
> One key, two clients. `EX 60` means "delete this key after 60 seconds". The commands arrive in this order:
>
> 1. Setup: `SET views 10 EX 60`
> 2. Client A: `GET views`
> 3. Client B: `GET views`
> 4. Client A: `SET views 11`
> 5. Client B: `SET views 11`
>
> Two visits happened. Write down the final value **and** how long the key will now live.

> [!check]- Answer & Why  
> The value is `11`, not `12`, and the key now has **no expiry at all**.
>
> Both clients read `10` before either wrote, so one visit was lost. A plain `SET` also replaces the whole key, including its deadline. Steps 2 and 3 below take these two bugs apart.

### Concrete-to-Abstract Model

#### Step 1: Every key holds a value of one type

Type these into `redis-cli`. The `#` notes are explanations, so leave them out.

```text
SET greeting "hi"                   # String
HSET user:7 name Ana plan free      # Hash: named fields under one key
HGET user:7 plan                    # "free"
SADD online 7 9 7                   # Set: unique members
SCARD online                        # 2  (the number of members)
INCR greeting                       # error: not an integer
LPUSH greeting x                    # error: WRONGTYPE (greeting is not a list)
```

| Type | Shape | Typical use | Sample command |
| --- | --- | --- | --- |
| String | one value (text, number or bytes) | token, counter, JSON text | `SET`, `GET`, `INCR` |
| Hash | field → value pairs | one small record | `HSET`, `HGET` |
| List | ordered items | a simple queue | `LPUSH`, `RPOP` |
| Set | unique members, unordered | "who is online" | `SADD`, `SCARD` |
| Sorted set | unique members, each with a score | leaderboard | `ZADD`, `ZRANGE` |

**Principle:** the key is the name, the value has a type, and each command works on particular types.

#### Step 2: TTL is a deadline attached to a key

`TTL key` asks how many seconds remain. Run this and watch the deadline:

| Time | Command | Reply | Why |
| --- | --- | --- | --- |
| 0 s | `SET otp:7 493021 EX 60` | `OK` | value and deadline set together |
| 0 s | `TTL otp:7` | `60` | 60 seconds left |
| 20 s | `TTL otp:7` | `40` | time passed |
| 20 s | `SET otp:7 111111` | `OK` | replaced, **deadline removed** |
| 20 s | `TTL otp:7` | `-1` | exists, never expires |
| 20 s | `SET otp:7 222222 EX 60` | `OK` | new deadline |
| 20 s | `SET otp:7 333333 KEEPTTL` | `OK` | new value, same deadline |
| 20 s | `TTL nope` | `-2` | no such key |

The rule behind the table: `SET` replaces the value and clears the expiry, whereas commands that change a value in place, such as `INCR` or `HSET`, leave the expiry alone. [upstash](https://upstash.com/docs/redis/commands/generic/expire)

```mermaid
stateDiagram-v2
    state "Missing (TTL gives -2)" as Missing
    state "No expiry (TTL gives -1)" as Forever
    state "Has deadline (TTL gives seconds left)" as Timed
    [*] --> Missing
    Missing --> Forever: SET or INCR
    Missing --> Timed: SET with EX
    Forever --> Timed: EXPIRE
    Timed --> Timed: INCR, or SET with KEEPTTL
    Timed --> Forever: plain SET, or PERSIST
    Timed --> Missing: deadline passes, or DEL
    Forever --> Missing: DEL
```

**What happens at the deadline?** Redis removes expired keys in two ways: when a client touches a key and Redis finds it has expired, and through an active background process. From your app's point of view, an expired key is missing. [raw.githubusercontent.com](https://raw.githubusercontent.com/redis/redis-doc/master/commands/expire.md)

Two boundaries apply. `EXPIRE` covers the whole key (Redis 7.4 added separate per-field expiry for hashes, not used here). A key can also vanish early if Redis is configured to remove keys to free memory, which is called **eviction**. [metacpan](https://metacpan.org/pod/Web::Session::Store::Redis)[packtpub](https://www.packtpub.com/en-us/product/instant-redis-optimization-how-to-1-9781782164807/chapter/instant-redis-optimization-how-to/optimizing-memory-intermediate)

> [!question] Checkpoint  
> You run `SET hits 5 EX 60`, then immediately `INCR hits`. What are the value and the TTL? What would change if the second command were `SET hits 6`?

> [!check]- Answer & Why  
> After `INCR`, the value is `6` and the TTL is still about 60, because `INCR` edits the value in place. After `SET hits 6`, the value is also `6`, but the TTL is `-1`, because `SET` replaced the key. Equal values can hide different lifetimes.

#### Step 3: One command is indivisible, two commands are not

**Atomic** means indivisible: no other client can act halfway through. Picture a clerk who finishes one request slip at a time. Each slip is handled completely, but if your task takes two slips, someone else's slip can be handled between them.

```mermaid
sequenceDiagram
    participant A as Request A
    participant R as Redis
    participant B as Request B
    Note over R: views = 10
    A->>R: GET views
    R-->>A: 10
    B->>R: GET views
    R-->>B: 10
    A->>R: SET views 11
    B->>R: SET views 11
    Note over R: views = 11, one visit lost
```

You can produce this in one Node.js program, because each `await` is a suspension point where other tasks run. Prepare the project on your own machine:

```bash
mkdir redis-code && cd redis-code && npm init -y
npm i redis
npm i -D typescript @types/node
```

```ts
// race.mts
import { createClient } from 'redis';

const redis = createClient();                 // defaults to localhost:6379
redis.on('error', console.error);
await redis.connect();

async function unsafeView(): Promise<void> {
  const raw = await redis.get('views');       // read
  const next = Number(raw ?? '0') + 1;        // decide
  await redis.set('views', String(next));     // write
}

await redis.del('views');
await Promise.all(Array.from({ length: 50 }, () => unsafeView()));
console.log('GET then SET:', await redis.get('views')); // 1

await redis.del('views');
await Promise.all(Array.from({ length: 50 }, () => redis.incr('views')));
console.log('INCR:', await redis.get('views'));         // 50

await redis.close();
```

Run it with `node race.mts`. All 50 unsafe calls read an empty counter before any of them writes, so all 50 write `1`. `INCR` reads, adds and writes as **one** command.

> **Invariant:** if a write depends on a read, both must happen inside one indivisible step at Redis.

This connects to what you learned about Postgres:

| Postgres idea | Closest Redis tool | Where the comparison breaks |
| --- | --- | --- |
| `SET n = n + 1` in one `UPDATE` | `INCR` | Redis durability depends on configuration |
| Unique constraint | `SET key value NX` (write only if absent) | the claim ends when the key expires or is lost |
| Transaction | `MULTI`/`EXEC` or a script | no rollback |

### Worked -> Faded Practice + Misconception Repair

#### Choose the smallest tool that does the whole job

| Need | Tool |
| --- | --- |
| Add to or subtract from a number | `INCR`, `DECR` |
| Create only if absent, with a deadline | `SET key value NX EX seconds` |
| Read a value and delete it | `GETDEL` |
| Read, **decide**, then write | a script |

A **script** is a short program, written in a language called **Lua**, that you send to Redis to run. Redis runs it atomically and blocks other server activity for its whole runtime. [redis](https://redis.io/docs/latest/develop/programmability/eval-intro/)

The Lua you need here:

- `local x = ...` creates a variable, and `if ... then ... end` is a conditional.
- `redis.call('GET', KEYS[1])` runs a Redis command.
- `KEYS[1]` is the first key name you passed, and `ARGV[1]` is the first other argument. Lua counts from 1.

#### Worked example: a one-time code must succeed only once

**1. State the rule.** A correct code works once. A wrong guess must not delete it. (This isolates atomicity and is not a complete verification-code design.)

**2. Find the gap.** `GET`, compare, then `DEL` is three steps. Two requests can both pass the comparison before either deletes.

**3. Try a single command.** `GETDEL` is atomic, but it would delete the code even on a wrong guess. We need a decision, so we need a script.

**4. Write and type it.**

```ts
// consume.mts
import { createClient } from 'redis';

const redis = createClient();
redis.on('error', console.error);
await redis.connect();

async function consumeBroken(userId: string, code: string): Promise<boolean> {
  const key = `verify:${userId}`;
  const stored = await redis.get(key);
  if (stored !== code) return false;
  await redis.del(key);                        // too late: others already read it
  return true;
}

const CONSUME_CODE = `
  if redis.call('GET', KEYS[1]) == ARGV[1] then  -- compare inside Redis
    redis.call('DEL', KEYS[1])                   -- delete before anyone else runs
    return 1
  end
  return 0
`;

async function consumeCode(userId: string, code: string): Promise<boolean> {
  const reply: unknown = await redis.eval(CONSUME_CODE, {
    keys: [`verify:${userId}`],               // becomes KEYS
    arguments: [code],                        // becomes ARGV
  });
  return reply === 1;                         // narrow unknown to boolean
}

for (const consume of [consumeBroken, consumeCode]) {
  await redis.set('verify:7', '493021', { expiration: { type: 'EX', value: 600 } });
  const results = await Promise.all([consume('7', '493021'), consume('7', '493021')]);
  console.log(consume.name, results);
}

await redis.close();
```

**5. Read the result.** The broken version prints `[ true, true ]`, so one code was used twice. The script prints `[ true, false ]`.

**Three script rules**

- Keep scripts short, because everyone else waits while one runs.
- Pass every key name the script touches as a key argument, and pass other data through `ARGV`. Never glue user input into the script text. This is the same separation as SQL parameters. [redis](https://redis.io/docs/manual/programmability/lua-api)
- Atomic does **not** mean rollback. If a script writes and then hits an error, the earlier write stays.

#### Faded example: the last seat

`DECR seats:9` is atomic, but on a count of `0` it happily produces `-1`. The rule "only if a seat is left" needs a decision.

> [!question] Fill the three blanks, then predict
>
> 
>
```ts
const TAKE_SEAT = `
  local left = tonumber(redis.call('GET', KEYS[1]) or '0')
  if ____ then            -- blank 1: when must we refuse?
    return 0
  end
  redis.call('____', KEYS[1])   -- blank 2
  return 1
`;

async function takeSeat(eventId: string): Promise<boolean> {
  const reply: unknown = await redis.eval(TAKE_SEAT, { keys: [`seats:${eventId}`] });
  return reply === ____;  // blank 3
}
```
>
> With `seats:9` set to `1`, two calls run through `Promise.all`. What do they return, and what value remains?

> [!check]- Answer & Why  
> Blank 1 is `left <= 0`, blank 2 is `DECR`, and blank 3 is `1`.
>
> The result is `[ true, false ]` and the value is `0`. The second script cannot start until the first has finished, so it sees `0`. For a missing key, `GET` gives Lua a false value, so `or '0'` treats it as sold out. `tonumber` turns the stored text into a number.

#### Misconception 1: "`GET` followed by `SET` is atomic"

It is tempting because each command is atomic and the two lines sit next to each other. The guarantee covers each command **separately**. `race.mts` showed 49 lost updates with just one program and one client.

The same trap appears with expiry. `SET key value NX` followed by `EXPIRE key 30` is two commands. If your app crashes between them, the key stays with no deadline. Use `SET key value NX EX 30`.

**What about `MULTI`/`EXEC`?** It queues commands and runs them together, and no other client is served in the middle. A queued `GET` returns no value until `EXEC`, so your code cannot use it to decide the next queued write. Redis transactions also have no rollback. [redis](https://redis.io/docs/latest/develop/using-commands/transactions/index.html.md)[redis](https://redis.io/docs/develop/using-commands/transactions/)

#### Misconception 2: "Redis replied `OK`, so it is as safe as a Postgres commit"

`OK` means Redis accepted the write. Whether it survives a crash depends on **persistence**, which is how Redis copies memory to disk. There are two mechanisms:

- **RDB snapshots** save the whole dataset at intervals.
- **AOF** (append-only file) logs each write. A setting controls how often the log is forced onto the disk.

| Configuration | What a crash can cost you |
| --- | --- |
| No persistence | everything |
| RDB snapshots only | all writes since the last snapshot, possibly minutes |
| AOF, `appendfsync everysec` | about the last second |
| AOF, `appendfsync always` | the smallest window of these, at a speed cost |

According to the Redis documentation, snapshotting alone loses the latest data if the machine stops or the process is force-killed. With `always`, the log is forced to disk before replies are sent. For safety comparable to PostgreSQL, the documentation advises using both mechanisms. [redis](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)

Check your own server instead of assuming:

```text
CONFIG GET appendonly
CONFIG GET save
```

My test server answered `no` for AOF and `3600 1 300 100 60 10000` for snapshots. That means a snapshot after 1 hour if at least 1 key changed, after 5 minutes if at least 100 changed, or after 60 seconds if at least 10000 changed.

**Design rule:** keep in Redis what you can afford to lose or rebuild. Put a record that must survive in Postgres.

### Exit Check (Production & Transfer)

Answer all three before opening any key.

> [!question] 1. Predict values and lifetimes  
> All keys start out missing. These run at time 0, in order:
>
> 
>
```text
A: SET job:5 A NX EX 30
B: SET job:5 B NX EX 30
A: SET tries 1 EX 100
B: INCR tries
B: INCR tries
A: SET color red EX 50
B: SET color blue
```
>
> (a) At 10 seconds, give the value and TTL of all three keys.  
> (b) At 40 seconds, B repeats its `job:5` command. What happens, and why?

> [!check]- Answer & Why  
> (a)
>
| Key | Value | TTL | Why |
| --- | --- | --- | --- |
| `job:5` | `A` | 20 | B's `NX` write was refused (reply `(nil)`) |
| `tries` | `3` | 90 | `INCR` keeps the deadline |
| `color` | `blue` | -1 | plain `SET` removed the deadline |
>
> (b) B gets `OK`. A's key expired at 30 seconds, so it is missing and `NX` succeeds. Expiry says nothing about whether A finished its work. A claim with a TTL is time-limited permission, not proof that only one worker ever ran the job.

> [!question] 2. Fix it unaided  
> Keep the best score for a game. Only a higher score may replace it. The key must disappear one hour after the **first** score was recorded. Find both bugs, then write a typed function that fixes them.
>
> 
>
```ts
const current = await redis.get(key);
if (current === null || score > Number(current)) {
  await redis.set(key, String(score));
}
```

> [!check]- Answer & Why  
> **Bug 1 (race):** two requests can read the same old score. With scores 90 and 70, the 70 can be written last and replace the 90.
>
> **Bug 2 (expiry):** the first write sets no deadline, and a later plain `SET` would remove any deadline that existed.
>
> 
>
```ts
const RECORD_SCORE = `
  local current = redis.call('GET', KEYS[1])
  if not current then
    redis.call('SET', KEYS[1], ARGV[1], 'EX', ARGV[2])
    return 1
  end
  if tonumber(ARGV[1]) <= tonumber(current) then
    return 0
  end
  redis.call('SET', KEYS[1], ARGV[1], 'KEEPTTL')
  return 1
`;

async function recordScore(gameId: string, score: number): Promise<boolean> {
  if (!Number.isInteger(score)) throw new Error('score must be an integer');
  const reply: unknown = await redis.eval(RECORD_SCORE, {
    keys: [`best:${gameId}`],
    arguments: [String(score), '3600'],
  });
  return reply === 1;
}
```
>
> The script makes the read, decision and write one step. `EX` starts the hour once, and `KEEPTTL` stops later scores from restarting or removing it. The integer check is a runtime guard: TypeScript's `number` type also allows values such as `NaN`.

> [!question] 3. Explain the consequence  
> A teammate records "payment request `abc` was processed" **only** with `SET paid:abc 1 NX EX 86400`, on a server using snapshots only. The server loses power a few seconds later, and the client sends the request again. What can happen, why, and what would you change?

> [!check]- Answer & Why  
> The key may not be in any snapshot. After a restart, `NX` then succeeds and the payment can be processed **twice**. `NX` prevents duplicates only while the key exists, and the 24-hour TTL does not make it durable.
>
> Store the idempotency key in Postgres under a unique constraint, committed in the same transaction as the payment record. Turning on AOF narrows the loss window, but it does not put the Redis claim and the Postgres write into one transaction.

**Ready to move on?** You should be able to explain why `INCR` is safe while `GET` then `SET` is not, and fix a new race without looking. If question 2 was hard, redraw the sequence diagram with its two scores first.

### Retention Anchors

**Core primitives**

- Types: string, hash, list, set, sorted set.
- Deadlines: `EX`, `TTL`, `KEEPTTL`. A TTL of `-1` means no expiry, and `-2` means no key.
- Atomic tools: a single command (`INCR`, `SET NX EX`, `GETDEL`), or a script when you must decide.

**Causal edges**

- Read, `await`, write → another client can act in between → lost update or double use.
- Plain `SET` → key replaced → deadline removed.
- Script runs alone → decision stays valid until its write → but a slow script stalls everyone.
- Data in memory, partly copied to disk → a crash can lose acknowledged writes.

**Boundary conditions**

- Atomic means no interleaving. It does not mean rollback or durability.
- A script cannot make a Redis write and a Postgres write atomic together.
- TTL limits lifetime. It does not prove that work finished.

*How this was checked:* the TypeScript behaviour and command results were run on Redis 7.0.15, node-redis 6.4.0, TypeScript 7.1.2 and Node.js 22.24. The Docker command above uses Redis 8, which I did not test. The crash-loss descriptions come from the Redis documentation, not from a crash test of mine.
