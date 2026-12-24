## YAML and JSON by Hand

### Advance Organizer

**Goal.** Starting from a blank file, turn a plain-English description of some data into valid YAML and valid JSON, and predict the type of every value before a program reads it.

**Refresher (ch00.it09).** In Python, a **dictionary** looks up values by name, a **list** holds values in order, and `print` shows you what you have.

**When this applies.** Use it when you write or review a **configuration file**: a text file of settings that a program reads at startup. A **parser** is the code that reads that text and builds data from it.

- **YAML** is a text format that uses line layout to show structure.
- **JSON** is a text format that uses brackets and braces to show structure.

**Setup.** Python reads JSON with its built-in `json` module. For YAML, install the PyYAML package in your lab VM, using `sudo apt install python3-yaml` on Debian or Ubuntu. The YAML results below were checked with PyYAML 6.0.3.

> [!question] Entry Prediction  
> A program reads this with PyYAML. For each line, what value and type do you expect? Is `debug` inside `server`?
>
> 
>
```yaml
release: 1.10
country: NO
mode: 0644
start: 1:30
server:
  port: 8080
debug: no
```
>
> Write your guesses down before opening the answer.

> [!check]- Answer & Why
>
| Line | What PyYAML builds | Why |
| --- | --- | --- |
| `release: 1.10` | the number `1.1` | It looks like a decimal number, so the final zero carries no meaning. |
| `country: NO` | `False` | This parser treats `no` in several capitalizations as "false". |
| `mode: 0644` | the number `420` | A leading zero means base 8 (digits 0 to 7). |
| `start: 1:30` | the number `90` | This parser reads colon-separated digits in base 60: 1 × 60 + 30. |
| `port: 8080` | the whole number `8080` | Digits only. |
| `debug: no` | `False`, **not** inside `server` | It starts at the left edge, so it belongs to the top level. |
>
> None of these lines causes an error. You get data, just possibly not the data you meant.

### Conceptual Why + Worked Example

#### Three shapes

Both formats build data from three shapes.

| Shape | Meaning | Python result | JSON name |
| --- | --- | --- | --- |
| **Map** | names (**keys**), each with a **value** | `dict` | object |
| **List** | values in order | `list` | array |
| **Scalar** | one single value | see below | see below |

A scalar has a **type**, meaning the kind of value it is:

| Type | Python name | Example |
| --- | --- | --- |
| string (text) | `str` | `"hello"` |
| integer (whole number) | `int` | `8080` |
| float (number with a fractional part or exponent) | `float` | `1.5` |
| boolean (true or false) | `bool` | `true` |
| null (deliberately no value) | `NoneType` | `null` |

Maps and lists can hold other maps and lists. That is all the structure you need here.

#### The description

> A web server's settings. Its name is `hello`. Its release label is `1.10`. Its country code is `NO` (Norway). It has no log file. It listens on address 127.0.0.1, port 8080, with debugging off. It serves two routes, in order: `/` answers with status 200, and `/health` answers with status 204.

#### Step 1: Draw the tree

At each point, ask: **map, list, or scalar?** "Named settings" means a map. "Several of the same kind, in order" means a list.

```mermaid
graph TD
  T["top level (map)"]
  T --> N["name: string"]
  T --> R["release: string"]
  T --> C["country: string"]
  T --> L["log_file: null"]
  T --> S["server (map)"]
  T --> RT["routes (list)"]
  S --> H["host: string"]
  S --> P["port: integer"]
  S --> D["debug: boolean"]
  RT --> I1["first item (map)"]
  RT --> I2["second item (map)"]
  I1 --> A["path: string, status: integer"]
  I2 --> B["path: string, status: integer"]
```

Decide the types **now**, from the meaning. `1.10` is a label, so it is text: release 1.10 and release 1.1 are different releases.

#### Step 2: Turn the tree into YAML

```yaml
# settings for the hello web server
name: hello          # key, colon, SPACE, value
release: "1.10"      # quoted: a label, not a number
country: "NO"        # quoted: otherwise it becomes false
log_file: null       # deliberately nothing
server:              # no value here: the indented lines below are the value
  host: 127.0.0.1    # two dots, so it cannot be read as a number
  port: 8080         # bare: we want an integer
  debug: false       # bare: we want a boolean
routes:              # the value is a list
  - path: /          # "- " starts a new list item
    status: 200      # lines up with "path", so it is the same item
  - path: /health    # next item
    status: 204
```

The causal rule is this: **a line's column decides which map or list owns it.** A `#` preceded by a space, or at the start of a line, begins a **comment**, which the parser ignores.

#### Step 3: The same tree as JSON

```json
{
  "name": "hello",
  "release": "1.10",
  "country": "NO",
  "log_file": null,
  "server": {"host": "127.0.0.1", "port": 8080, "debug": false},
  "routes": [
    {"path": "/", "status": 200},
    {"path": "/health", "status": 204}
  ]
}
```

JSON marks maps with `{}` and lists with `[]`, so indentation here only helps human readers. Keys and strings need **double** quotes. Commas go *between* entries, never after the last one. JSON has no comments.

#### Step 4: Check what was built

Save the two files as `app.yaml` and `app.json`, and this as `check.py`:

```python
import json
import yaml

a = yaml.safe_load(open("app.yaml"))   # open() hands the file to the parser
b = json.load(open("app.json"))

for key, value in a.items():
    print(key, type(value).__name__, repr(value))   # repr puts quotes around strings
print("same data:", a == b)
```

`safe_load` builds only ordinary data, so make it your default. Running `python3 check.py` prints:

```text
name str 'hello'
release str '1.10'
country str 'NO'
log_file NoneType None
server dict {'host': '127.0.0.1', 'port': 8080, 'debug': False}
routes list [{'path': '/', 'status': 200}, {'path': '/health', 'status': 204}]
same data: True
```

Two different spellings, one set of data.

### Misconception 1: "YAML indentation is cosmetic"

It is not. These three files differ only in leading spaces.

| File text | Data PyYAML builds |
| --- | --- |
| `server:` `··port: 8080` `··debug: false` | `{'server': {'port': 8080, 'debug': False}}` |
| `server:` `··port: 8080` `debug: false` | `{'server': {'port': 8080}, 'debug': False}` |
| `server:` `port: 8080` `debug: false` | `{'server': None, 'port': 8080, 'debug': False}` |

(Each `·` stands for one space.)

All three are **valid**. The last two silently move settings out of `server`. A program looking for `server` → `port` would not find it.

Some slips do fail loudly. Indenting `debug` by three spaces or by one space under a two-space `port` is an error. So is using a tab to indent: YAML does not allow it.

The habit to build: use two spaces per level, and keep sibling keys in exactly the same column.

### Misconception 2: "Unquoted `no` or `1.10` stays a string"

A bare (unquoted) scalar has no label saying what type it is, so the parser **guesses from its spelling**. Changing a value's type this way is called **type coercion**.

The rules depend on the YAML version. PyYAML follows **YAML 1.1**. The newer **YAML 1.2** has a standard rule set (its "core schema") that guesses less.

| You write | PyYAML (1.1) | YAML 1.2 core | To force text |
| --- | --- | --- | --- |
| `no`, `NO`, `off` | `False` | string | `"NO"` |
| `yes`, `on` | `True` | string | `"on"` |
| `true`, `false` | boolean | boolean | `"true"` |
| `null`, `~`, or nothing | null | null | `"null"` |
| `1.10` | float `1.1` | float `1.1` | `"1.10"` |
| `3.10.1` | string | string | already text |
| `0644` | int `420` | int `644` | `"0644"` |
| `1:30` | int `90` | string | `"1:30"` |
| `1e3` | string | float `1000.0` | `"1e3"` |
| `2026-12-24` | date object | string (some libraries still give a date) | `"2026-12-24"` |

Note the `1.10` row: **changing versions does not save you.**

**Writing rule:** if you mean text, quote it. If you mean a number, boolean, or null, leave it bare and use a plain spelling: `8080`, `true`, `false`, `null`.

### Faded Example

> [!question] Fill the six blanks  
> Description: a backup job named `backup` runs as user ID 1001. Its file mode label is `0640`, kept as text. It starts at `1:30`, kept as text. It is enabled. It saves the folders `/etc` and `/home/ana`, in that order. Its owner is named Ana, with team code `on` (short for Ontario).
>
> 
>
```yaml
name: backup
run_as_uid: ___1___
file_mode: ___2___
start_at: ___3___
enabled: ___4___
folders:
___5___
owner:
  name: Ana
___6___
```
>
> Then write the JSON version from blank.

> [!check]- Answer & Why
>
> 
>
```yaml
name: backup
run_as_uid: 1001
file_mode: "0640"
start_at: "1:30"
enabled: true
folders:
  - /etc
  - /home/ana
owner:
  name: Ana
  team: "on"
```
>
> 
>
```json
{
  "name": "backup",
  "run_as_uid": 1001,
  "file_mode": "0640",
  "start_at": "1:30",
  "enabled": true,
  "folders": ["/etc", "/home/ana"],
  "owner": {"name": "Ana", "team": "on"}
}
```
>
> 1. A user ID is a number, so it stays bare.
> 2. Bare `0640` would become `416` in PyYAML, or `640` under 1.2.
> 3. Bare `1:30` would become `90` in PyYAML.
> 4. `true` is a boolean under both versions. `"true"` would be text.
> 5. Each item starts with `-` , and the two dashes share a column.
> 6. `team` lines up with `name`, so it belongs to `owner`. Bare `on` would become `True`.

### Boundary Conditions & Failure Modes

| Situation | What happens | What to do |
| --- | --- | --- |
| `key:value` with no space | Not a key and value. Alone, it is just one string. | Write `key: value`. |
| `msg: error: disk` | Error, because the second `:`  looks like another key. | Quote the whole value. |
| `path: *.log` | Error, because a leading `*` has a special meaning in YAML. | Write `"*.log"`. |
| `note: a #b` | The value is only `a`. The rest is a comment. | Write `"a #b"`. |
| Same key twice in one map | The formats expect unique names, but PyYAML and Python's `json` silently keep the last one. | Search for duplicates. |
| `-`  items at the same column as their parent key | Valid YAML. The list still belongs to that key. | Recognize it when reading. |
| JSON with `True`, `'text'`, `0644`, or a trailing comma | Error in all four cases. | Use `true`, `"text"`, `644` or `"0644"`, and no final comma. |
| JSON number `1.10` | Read as `1.1`, the same trap as YAML. | Write `"1.10"`. |

**Where the model stops.** "It parsed" only proves the text is readable. It does not prove the keys are spelled as the program expects or that the types are right. Parsers can also differ even when they claim similar rules, so test with the one your program really uses. YAML has further features (multi-line text, reusable references) that this unit does not cover.

YAML 1.2 was designed so that JSON text is also valid YAML. PyYAML is a 1.1 parser, so do not assume this holds in every detail: it reads `1e3` as a string.

### Exit Check (Unassisted Problem & Transfer)

Work without looking back. Run your files only after you have written down your predictions.

> [!question] Problem A: write from blank  
> A program named `report` has version label `2.0`. It runs as user ID 1001. It is not enabled. It has no log file. It has two outputs, in order: format `csv` in folder `/srv/csv`, then format `json` in folder `/srv/json`. Its country list is NO, SE, DK.
>
> Write the YAML and the JSON. Name the type of every value.

> [!check]- Answer & Why
>
> 
>
```yaml
name: report
version: "2.0"
run_as_uid: 1001
enabled: false
log_file: null
outputs:
  - format: csv
    folder: /srv/csv
  - format: json
    folder: /srv/json
countries:
  - "NO"
  - SE
  - DK
```
>
> 
>
```json
{
  "name": "report",
  "version": "2.0",
  "run_as_uid": 1001,
  "enabled": false,
  "log_file": null,
  "outputs": [
    {"format": "csv", "folder": "/srv/csv"},
    {"format": "json", "folder": "/srv/json"}
  ],
  "countries": ["NO", "SE", "DK"]
}
```
>
> The top level is a map. `outputs` is a list of maps and `countries` is a list of strings. `run_as_uid` is an integer, `enabled` a boolean, and `log_file` null. Everything else at the ends of the tree is a string. The two traps are `"2.0"`, which would become a float, and `"NO"`, which PyYAML would turn into `False`.

> [!question] Problem B: predict under both versions  
> Give the value and type under PyYAML and under YAML 1.2 core.
>
> 
>
```yaml
a: 2.0
b: 007
c: off
d: 12:00
e: "12:00"
f: 02139
```

> [!check]- Answer & Why
>
| Key | PyYAML | 1.2 core | Why |
| --- | --- | --- | --- |
| `a` | float `2.0` | float `2.0` | It is spelled like a decimal number. |
| `b` | int `7` | int `7` | Leading zeros are lost. |
| `c` | `False` | string `"off"` | Only 1.1 treats `off` as a boolean. |
| `d` | int `720` | string `"12:00"` | Base 60: 12 × 60 + 0. |
| `e` | string | string | Quotes settle it. |
| `f` | string `"02139"` | int `2139` | 9 is not a base-8 digit, so 1.1 gives up and keeps text. 1.2 reads it as a decimal number. |
>
> Row `f` is risky because a similar code, `02134`, becomes `1116` in PyYAML. Quote all codes.

> [!question] Transfer: a new failure  
> A teammate's script reads this file with PyYAML, then runs `config["on"]["signal"]`. It raises `KeyError`, the exception for a missing dictionary key. The versions and countries also look wrong. Explain all three problems and fix the file.
>
> 
>
```yaml
on:
  signal: SIGTERM
python_versions: [3.9, 3.10]
countries: [SE, NO]
```
>
> (YAML also allows the `[ ]` style for lists.)

> [!check]- Answer & Why  
> PyYAML builds:
>
> 
>
```text
{True: {'signal': 'SIGTERM'}, 'python_versions': [3.9, 3.1], 'countries': ['SE', False]}
```
>
> - **Keys are guessed too.** The key `on` became the boolean `True`, so there is no string key `"on"`.
> - `3.10` became the float `3.1`, which names a different Python version.
> - `NO` became `False`.
>
> Fix:
>
> 
>
```yaml
"on":
  signal: SIGTERM
python_versions: ["3.9", "3.10"]
countries: [SE, "NO"]
```
>
> A 1.2 parser would keep `on` and `NO` as text, but would **still** turn `3.10` into `3.1`.

**Pass mark:** both files in Problem A load to equal data, you predict all of Problem B, and you explain all three transfer faults. If you miss one, redo it from a blank file.

### Retention Anchors

**Decision triggers**

- Named settings → map. Ordered items → list. One value → scalar.
- Is it a label, code, version, mode, or time that must stay text? → quote it.
- Are you about to trust a file? → load it and print each value's type.

**Invariants**

- In the indented YAML style, column position is structure.
- Bare values are guessed from spelling, and the guess depends on the parser.
- In JSON, keys and strings always take double quotes.

**Common traps:** `NO`, `on`, `1.10`, `0644`, `1:30`, a missing space after `:`, a tab, and a trailing comma in JSON.

**Next:** ch00.it12, Units, Rates, Latency, and Throughput, covers what the numbers in settings and measurements mean.
