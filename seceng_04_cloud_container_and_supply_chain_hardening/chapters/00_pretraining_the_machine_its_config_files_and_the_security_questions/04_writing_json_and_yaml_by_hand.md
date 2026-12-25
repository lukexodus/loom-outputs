## Writing JSON and YAML by Hand

### Advance Organizer

**Goal.** Starting from a blank file, you will write one nested structure in both JSON and YAML, and predict which parent each field has, including after an indentation change.

**Prerequisite refresher.** You can already create, edit and save plain-text files, and JSON and YAML files are both plain text.

**When this applies.** Use this procedure whenever a program reads its settings from a `.json`, `.yaml` or `.yml` file and you must write, review or fix that file. Later chapters give you deployment descriptions, access policies and build-pipeline files in these formats. A security setting under the wrong parent may protect nothing.

**One term first.** A **parser** is the part of a program that reads text and builds a structure from it. The program acts on that structure, not on how the file looks to you.

The examples here describe jobs for a made-up job runner, so that you can focus on the file's shape.

> [!question] Entry Prediction  
> These two files differ only in the spaces before the last line.
>
> File A
>
> 
>
```yaml
job:
  name: backup
  mount:
    path: /data
    read_only: true
```
>
> File B
>
> 
>
```yaml
job:
  name: backup
  mount:
    path: /data
  read_only: true
```
>
> Do they describe the same thing? Will File B fail to load? Commit to an answer before opening the key.

> [!check]- Answer & Why  
> **They differ.** In File A, `read_only` belongs to `mount`. In File B, it belongs to `job`, beside `name` and `mount`.
>
> **File B is valid YAML**, so the parser loads it. What happens next depends on the program using the result. It might reject a `read_only` directly under `job`, or ignore it without a message. If it ignores it, and mounts are writable by default, `/data` is mounted writable.
>
> In YAML, indentation is part of the meaning.

### Conceptual Why + Worked Example

#### Start with plain facts

> The job is named `nightly-backup`. Its process runs as user ID 1001 and group ID 1001. It gets two mounts, in this order: `/backup`, which is writable, and `/data`, which is read-only.

#### Draw the structure

(Tree of the job description: each arrow goes from a parent to something it directly holds.)

```mermaid
graph TD
    top["top level"] -->|job| job["job's contents"]
    job -->|name| name["nightly-backup"]
    job -->|run_as| ra["run_as contents"]
    job -->|mounts| ml["mounts contents"]
    ra -->|uid| uid["1001"]
    ra -->|gid| gid["1001"]
    ml -->|item 0| m0["first mount"]
    ml -->|item 1| m1["second mount"]
    m0 -->|path| p0["/backup"]
    m0 -->|read_only| r0["false"]
    m1 -->|path| p1["/data"]
    m1 -->|read_only| r1["true"]
```

#### Name the three ideas

| Idea | What it is | Question to ask | JSON | YAML |
| --- | --- | --- | --- | --- |
| **Key-value map** | A set of named slots. Each name (**key**) holds one **value**. | Does each piece have its own name? | `{ }` | `key: value` lines |
| **List** | An ordered series of values without names | Are these several things in a series? | `[ ]` | lines starting `-` |
| **Nesting** | A value that is itself a map or list | Does this slot hold more slots? | brackets inside brackets | deeper indentation |

The **parent** of an entry is the map or list that directly holds it. A **key path** records the route from the top, much like path lookup from the root directory. `job.mounts[1].read_only` means: take `job`, then `mounts`, then item number 1, then `read_only`. List items are counted from 0, so item 1 is the second one.

The order of keys in a map does not change what the map means. The order of items in a list does.

#### Worked example, part 1: JSON

JSON's rules are strict:

- Keys and text values go in double quotes.
- Numbers, `true`, `false` and `null` (meaning "no value") are written without quotes.
- Commas separate entries, with no comma after the last one.
- Comments are not allowed.
- Spaces and line breaks outside quotes are ignored.

Work **from the outside in**, typing each opening bracket together with its closing bracket.

**Step 1.** The whole document is a map with one key, `job`, whose value is another map.

```json
{
  "job": {}
}
```

**Step 2.** Add the job's three slots, leaving the nested ones empty. `run_as` has named parts, so it is a map. `mounts` is a series, so it is a list.

```json
{
  "job": {
    "name": "nightly-backup",
    "run_as": {},
    "mounts": []
  }
}
```

**Step 3.** Fill the empty brackets. Each mount has two named properties, so each list item is a map.

```json
{
  "job": {
    "name": "nightly-backup",
    "run_as": {
      "uid": 1001,
      "gid": 1001
    },
    "mounts": [
      {
        "path": "/backup",
        "read_only": false
      },
      {
        "path": "/data",
        "read_only": true
      }
    ]
  }
}
```

**Why this order works:** the file is complete and valid after every step. If it stops loading, the mistake is in what you just typed.

#### Worked example, part 2: YAML

The same structure uses indentation in place of most brackets:

- Put a space after the colon in `key: value`.
- A key with nothing after its colon takes the indented block below as its value.
- `-`  starts a list item.
- Indent with spaces, never tabs.
- Keys in the same map start in the same column.
- `#` starts a comment.

A line's **column** here means the number of spaces before its first character.

```yaml
job:                      # column 0: top-level key
  name: nightly-backup    # column 2: inside job
  run_as:                 # empty after the colon: value is the block below
    uid: 1001             # column 4: inside run_as
    gid: 1001             # same column: same map as uid
  mounts:                 # back to column 2: run_as has ended
    - path: /backup       # dash at column 4; the key "path" is at column 6
      read_only: false    # column 6: same list item as the path above
    - path: /data         # new dash: new item
      read_only: true
```

#### The procedure for finding a parent

1. Note your line's column.
2. Look upward, skipping blank and comment-only lines, for the first line that starts further left.
3. If that line is a `key:` line, your line is inside that key's value.
4. If that line starts with a dash, compare your column with that of the key **after** the dash. The same column means you are its neighbor in that list item. A deeper column means you are inside that key's value.

**One exception:** YAML also lets dashes sit in the same column as the key that owns the list. These items still belong to `mounts`:

```yaml
mounts:
- path: /backup
- path: /data
```

Apply the procedure to `gid`: the first line further left is `run_as:`, so `gid` is inside `run_as`. For the last `read_only`, it is `- path: /data`, and the columns of `read_only` and `path` match, so both are in the same item.

#### Predict a move

Take the last line, `read_only: true`, and change only the spaces before it.

| Spaces | Result | Why |
| --- | --- | --- |
| 8 | Error | `path` already has a value, so it cannot also hold a key below it. |
| 6 | `job.mounts[1].read_only` | Intended: a neighbor of `path`. |
| 5 or 4 | Error | The column fits no structure that can accept this line. |
| 2 | `job.read_only` | **Loads.** It is now a neighbor of `mounts`. |
| 0 | top-level `read_only` | **Loads.** It is now a neighbor of `job`. |

Check the lines **below** a moved line too. Moving the *first* mount's `read_only` to column 2 ends the list early. The next dash then has nowhere to belong, and the file fails to load.

In JSON, adding or removing spaces before a field moves nothing. To change its parent, you must move it across a bracket.

#### Will the program catch a misplaced field?

Not necessarily. A file passes through separate stages.

(How a settings file is processed: passing one stage says nothing certain about the next.)

```mermaid
flowchart TD
    text["Text file"] --> parse{"Parser: can a structure be built?"}
    parse -->|no| syntax["Syntax error"]
    parse -->|yes| known{"Program: is every key expected here?"}
    known -->|"no, strict program"| reject["Rejected"]
    known -->|"no, lenient program"| ignore["Key ignored, default may apply"]
    known -->|yes| act["Accepted and acted on, even if you meant something else"]
```

Suppose the last line moves to `job.read_only`:

| The program's rules | Outcome |
| --- | --- |
| Strict, and `job` has no `read_only` setting | Rejected, so you notice. |
| Lenient about unknown keys | Ignored. If mounts default to writable, `/data` is writable. |
| `job` has its **own** `read_only` setting, with another meaning | Accepted, even if strict. `/data` still lacks its setting. |

The kernel enforces the mount it was asked to make. It does not know what you intended to write in the file.

#### See what the parser built

For JSON, this shell command reports a syntax error or prints the file neatly:

```bash
python3 -m json.tool job.json
```

For YAML, this prints the parsed structure as JSON, so brackets show each parent. It needs the PyYAML library, which is installed separately from Python.

```bash
python3 -c 'import sys, json, yaml; print(json.dumps(yaml.safe_load(sys.stdin), indent=2))' < job.yaml
```

Another program's YAML parser may read some values differently, as the Boundary Conditions section shows.

### Faded Example

> The job is named `log-archiver`. It runs as user ID 2002 and group ID 2002, with extra group IDs 4 and 1500. It has one mount, `/var/log/app`, which is read-only.

> [!question] Fill the gaps  
> **1. JSON.** Replace every `____`.
>
> 
>
```plaintext
{
  "job": {
    "name": "log-archiver",
    "run_as": ____
      "uid": 2002,
      "gid": 2002,
      "extra_gids": ____ 4, 1500 ____
    ____
    "mounts": ____
      {
        "path": "/var/log/app",
        "read_only": ____
      }
    ____
  }
}
```
>
> **2. YAML.** These lines have lost their indentation. Restore it.
>
> 
>
```plaintext
job:
name: log-archiver
run_as:
uid: 2002
gid: 2002
extra_gids:
- 4
- 1500
mounts:
- path: /var/log/app
read_only: true
```
>
> **3. Predict.** After restoring it, you move `extra_gids:` and both of its items two spaces left. Does the file load? What is the new key path?

> [!check]- Answer & Why  
> **1.** In order, the blanks are `{`, `[`, `]`, `},` then `[`, `true`, `]`. Named parts need braces. A series needs square brackets, even if it has only one item, as `mounts` does. The comma after `}` separates `run_as` from `mounts`.
>
> **2.**
>
> 
>
```yaml
job:
  name: log-archiver
  run_as:
    uid: 2002
    gid: 2002
    extra_gids:
      - 4
      - 1500
  mounts:
    - path: /var/log/app
      read_only: true
```
>
> `extra_gids` is a list of single values, so its items need no keys.
>
> **3.** It loads, and the path changes from `job.run_as.extra_gids` to `job.extra_gids`. A program that looks only under `run_as` will not find the extra groups. A strict one may reject the key, while a lenient one may run the process without those groups.

### Boundary Conditions & Failure Modes

The indentation procedure covers the block style shown above. YAML also accepts JSON-like `{ }` and `[ ]`, inside which brackets and commas set the structure.

| Trap | What can happen | Defense |
| --- | --- | --- |
| Tab used to indent YAML | Syntax error | Set your editor to insert spaces. |
| `uid:1001` without a space | Not read as a key and value. Under `run_as:`, the lines `uid:1001` and `gid:1001` merge into one text value, with **no error**. | Put a space after the colon. |
| A key with no value and nothing indented below | Value is `null`, and lines meant as children may become neighbors | Indent the children. Write `{}` or `[]` for an intentionally empty map or list. |
| Unquoted `yes`, `no`, `on`, `off` | Parsers following older YAML 1.1 rules may read them as true or false | Use `true` or `false` for those meanings, and quote text. |
| `mode: 0755` | A 1.1-style parser may read the number 493, while 1.2 rules give 755 | Use the form the program documents; quote it if text is expected. |
| `version: 1.10` | Read as the number 1.1 | Write `"1.10"`. |
| The same key twice in one map | Invalid in YAML and unreliable in JSON; some parsers silently keep the last | Search the map before adding a key. |
| Trailing comma, comment or single quotes in JSON | Rejected by standard JSON parsers | Follow the strict rules unless the program documents otherwise. |

A successful load shows only that the parser built **a** structure. Check separately that each key has the right path, each value has the right type, and the program documents that key at that path.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Part 1: from two blank files  
> Without looking back, write this in JSON and in YAML.
>
> The job is named `report-builder`. Its command arguments, in order, are `--input`, `/data`, `--quiet`. It runs as user ID 3000 and group ID 3000. It has two mounts, in order: `/tmp/work`, writable, and `/data`, read-only.
>
> Use the keys `job`, `name`, `args`, `run_as`, `uid`, `gid`, `mounts`, `path`, `read_only`, keeping that order. In YAML, indent each level, including list dashes, by two spaces.
>
> Then predict what happens if your last YAML line has 4 spaces before it, and then 2.

> [!check]- Answer & Why
>
> 
>
```json
{
  "job": {
    "name": "report-builder",
    "args": ["--input", "/data", "--quiet"],
    "run_as": { "uid": 3000, "gid": 3000 },
    "mounts": [
      { "path": "/tmp/work", "read_only": false },
      { "path": "/data", "read_only": true }
    ]
  }
}
```
>
> 
>
```yaml
job:
  name: report-builder
  args:
    - "--input"
    - "/data"
    - "--quiet"
  run_as:
    uid: 3000
    gid: 3000
  mounts:
    - path: /tmp/work
      read_only: false
    - path: /data
      read_only: true
```
>
> The order of `args` matters because it is a list. Line breaks in JSON are your choice.
>
> **4 spaces:** syntax error, because a plain key in the dash column fits neither the list nor the `job` map. **2 spaces:** the file loads with `job.read_only`, and the `/data` mount has no `read_only` setting.

> [!question] Part 2: transfer to an unfamiliar file  
> A made-up cleanup program deletes files in each target. `dry_run: true` means "report only, delete nothing." It is allowed directly under `cleanup`, where it covers all targets, or inside one target, where it overrides the wider setting. The default is `false`. The program ignores unknown keys.
>
> A teammate wants the cache cleaned and the reports left alone. They write:
>
> 
>
```yaml
cleanup:
  targets:
    - path: /var/tmp/cache
    - path: /srv/reports
  dry_run: true
```
>
> They say, "It loads without errors, so it does what I wanted."
>
> 1. What does this file do?
> 2. Correct it, and write the JSON form.
> 3. Predict the result of putting 0, 4, 6 or 8 spaces before `dry_run`.

> [!check]- Answer & Why  
> **1.** The setting is `cleanup.dry_run`, so it covers **both** targets. The reports are safe, but the cache is not cleaned. The program accepts the key because it is legitimate there, so even strict key checking would not reveal the mistake.
>
> **2.**
>
> 
>
```yaml
cleanup:
  targets:
    - path: /var/tmp/cache
    - path: /srv/reports
      dry_run: true
```
>
> 
>
```json
{
  "cleanup": {
    "targets": [
      { "path": "/var/tmp/cache" },
      { "path": "/srv/reports", "dry_run": true }
    ]
  }
}
```
>
> **3.**
>
> - **0 spaces:** it loads as an unknown top-level key, which is ignored. Both targets use `false`, so **the reports are deleted**.
> - **4 spaces:** syntax error.
> - **6 spaces:** the intended result, covering only the reports.
> - **8 spaces:** syntax error, because `path` already has a value.
>
> The errors are visible. The dangerous cases are the files that load and mean something else.

### Retention Anchors

**Decision triggers**

- Pieces with names form a map. A series forms a list.
- After any indentation edit in YAML, re-trace the parent of each line you moved.
- When a setting seems to have no effect, check its full key path before blaming its value.

**Rules that always hold**

- In block-style YAML, indentation determines structure.
- In JSON, brackets determine structure.
- The program acts on the parsed structure.
- "It loads" and "it means what I intended" are separate claims.

**Common error traps**

- Treating YAML indentation as cosmetic.
- Expecting every misplaced field to be rejected.
- Forgetting that a new dash starts a new list item.
- Omitting the space after a colon.
