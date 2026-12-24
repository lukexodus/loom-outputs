## Code It: Small Decision Functions

### Advance Organizer

**Goal.** Starting from a blank file, you will write a function that answers `"allow"` or `"deny"`, predict which lines run for any input, and test every possible path.

**Prerequisite refresher.** You can edit a text file, save it, and run it as a program.

**When this applies.** Use this procedure whenever a server has received a request and must decide whether to carry it out. Being logged in tells the server *who* is asking, but not *what that person may do*.

**Setup.** This unit uses Python 3. Save your code as `decide.py` and run `python3 decide.py` (on some computers the command is `python` or `py`).

#### Words you need first

| Term | Meaning | Example |
| --- | --- | --- |
| Variable | A name that holds a value | `role = "admin"` |
| String | Text inside quotes | `"GET"` |
| `True`, `False` | The two yes/no values | `is_open = True` |
| `None` | "There is no value here" | `user = None` |
| `==`, `!=` | "is equal to", "is not equal to" | `role == "admin"` |
| `not`, `and` | Flip a yes/no; require both | `not user` |
| Indentation | Leading spaces that show which lines belong together | 4 spaces |
| `#` | A comment, which Python ignores | `# why this line exists` |

You will learn four ideas: **function inputs and return value**, **conditional with early return**, **set and dictionary lookup**, and **loop over a collection**.

---

> [!question] Entry Prediction  
> The author of this function meant: "admins get in, guests do not."
>
> 
>
```python
def decide(role):
    if role == "guest":
        return "deny"
    return "allow"
```
>
> What does it answer for `"Guest"`, for `""` (empty text), for `"intern"`, and for `None`?

> [!check]- Answer & Why  
> All four answer `"allow"`.
>
> The function only asks whether the text is exactly `"guest"`. `"Guest"` has a capital G, so it is different text. The other three are not `"guest"` either, so all of them reach the last line.
>
> **Why this matters:** inputs you did not think about are not handled sensibly by default. They go wherever your code happens to send "everything else". Here, everything else is let in. A safer version names who gets in:
>
> 
>
```python
def decide(role):
    if role == "admin":
        return "allow"
    return "deny"
```

---

### Conceptual Why + Worked Example

#### Start from a real request

A browser sends this:

```http
GET /documents/42 HTTP/1.1
Host: files.example.com
Cookie: session_id=k7Qm2x
```

The server uses the session ID to find the logged-in user, `ana`, whose role is `staff`. It also looks up document 42: `ben` owns it and has shared it with `ana`. The server must now answer yes or no.

| Fact | Value |
| --- | --- |
| `user` | `"ana"` |
| `role` | `"staff"` |
| `method` | `"GET"` |
| `owner` | `"ben"` |
| `shared_with` | `{"ana"}` |

#### Idea 1: Function inputs and return value

A **function** is a named set of steps. Its **inputs** (also called *parameters*) are the values you hand to it. Its **return value** is the single answer it hands back.

```python
def greet(name):              # "name" is the input
    return "Hello " + name    # this is the return value

message = greet("ana")        # message is now "Hello ana"
```

A decision function takes the facts in the table as inputs and returns `"allow"` or `"deny"`. It sends nothing and deletes nothing. That makes it easy to test, because you can call it with any facts you like without running a server. The server code around it turns the answer into a response, such as `200 OK` or `403 Forbidden`.

#### Idea 2: Conditional with early return

A **conditional** (`if`) runs its indented lines only when its test is true. A `return` ends the function **immediately**, so nothing below it runs. Using `return` inside an `if` is called an **early return**.

```python
def may_enter(user):
    if not user:          # true when user is None or ""
        return "deny"     # leave now
    return "allow"        # reached only if the test above was false
```

This small example treats "logged in" as "allowed". Real rules rarely stop there, as the worked example shows.

#### Idea 3: Set and dictionary lookup

A **set** is an unordered group of distinct values, written with braces. A **dictionary** pairs each *key* with a *value*. The word `in` asks whether something is present.

```python
shared_with = {"ana", "cy"}             # a set
"ana" in shared_with                    # True
"Ana" in shared_with                    # False: capital letters matter

ROLE_METHODS = {"auditor": {"GET"}}     # a dictionary: role -> set of methods
ROLE_METHODS["auditor"]                 # {"GET"}
ROLE_METHODS.get("intern", set())       # set(), an empty set
ROLE_METHODS["intern"]                  # crashes with KeyError
```

`.get(key, fallback)` gives back the fallback when the key is missing. An empty set is the right fallback here: an unknown role is granted no methods.

#### Worked example: one document

The rules, in plain words:

1. Nobody logged in: deny.
2. `admin` may GET, PUT, and DELETE any document, and `auditor` may GET any document.
3. An owner may GET, PUT, and DELETE their own document.
4. People on the share list may only GET.
5. Everything else: deny.

```python
ROLE_METHODS = {
    "admin":   {"GET", "PUT", "DELETE"},
    "auditor": {"GET"},
}

def decide(user, role, method, owner, shared_with):
    # Rule 1 comes first: no later rule should ever see a missing user.
    if not user:
        return "deny"

    # Rule 2: unknown roles get an empty set, so they match nothing.
    if method in ROLE_METHODS.get(role, set()):
        return "allow"

    # Rule 3: list the methods, so a new one like PATCH is not allowed by accident.
    if user == owner and method in {"GET", "PUT", "DELETE"}:
        return "allow"

    # Rule 4: being on the list grants reading and nothing more.
    if user in shared_with and method == "GET":
        return "allow"

    # Rule 5: no rule said yes, so the answer is no.
    return "deny"
```

#### See the paths

```mermaid
flowchart TD
    A["decide(user, role, method, owner, shared_with)"] --> B{"Is user missing or empty?"}
    B -- yes --> D1["return deny"]
    B -- no --> C{"Does the role grant this method?"}
    C -- yes --> A1["return allow"]
    C -- no --> E{"Owner, and method is GET, PUT or DELETE?"}
    E -- yes --> A2["return allow"]
    E -- no --> F{"On share list, and method is GET?"}
    F -- yes --> A3["return allow"]
    F -- no --> D2["return deny"]
```

**Why this shape works.** Every `"allow"` requires a specific positive match. Anything that matches nothing falls to the bottom and is denied. This is called **default deny**.

#### Trace ana's request

| Step | Test | Result |
| --- | --- | --- |
| Rule 1 | Is `"ana"` missing or empty? | No, continue |
| Rule 2 | Is `"GET"` in the empty set for `staff`? | No, continue |
| Rule 3 | Is `"ana"` equal to `"ben"`? | No, continue |
| Rule 4 | Is `"ana"` on the list, with `"GET"`? | **Yes, return `"allow"`** |

The server replies `200 OK`. If ana sends `DELETE /documents/42` instead, every test fails, rule 5 returns `"deny"`, and the server replies `403 Forbidden`.

#### Idea 4: Loop over a collection

A **loop** (`for`) repeats its indented lines once for each item in a collection, such as a list (`[a, b, c]`) or a set.

Now ana asks to download several documents at once:

```http
POST /documents/download HTTP/1.1
Cookie: session_id=k7Qm2x
Content-Type: application/json

{"ids": [42, 43]}
```

The rule is "allow only if she may read **every** one". The server looks up each document as a dictionary and passes in a list of them.

```python
def decide_download(user, role, documents):
    # With zero items the loop would never run, so decide this case on purpose.
    if not documents:
        return "deny"

    for doc in documents:
        # Reuse the single-document rules, so there is one place to fix them.
        answer = decide(user, role, "GET", doc["owner"], doc["shared_with"])
        if answer != "allow":
            return "deny"      # one bad item rejects the whole request

    return "allow"             # reached only after every item passed
```

Notice where the two `return` lines sit. `"deny"` is **inside** the loop, because one failure settles the matter. `"allow"` is **after** the loop, because success is known only once all items are checked.

#### Test every branch

A **branch** is one possible path through the function. `assert` states something that must be true. If it is true, nothing happens. If it is false, the program stops with `AssertionError` and shows the line.

Add this below both functions:

```python
nobody = set()

# decide: one test for each return
assert decide(None,  "admin", "GET",    "ben", nobody)  == "deny"    # rule 1
assert decide("zed", "admin", "DELETE", "ben", nobody)  == "allow"   # rule 2
assert decide("ben", "staff", "PUT",    "ben", nobody)  == "allow"   # rule 3
assert decide("ana", "staff", "GET",    "ben", {"ana"}) == "allow"   # rule 4
assert decide("ana", "staff", "DELETE", "ben", {"ana"}) == "deny"    # rule 5

# inputs the rules never mention
assert decide("cy",  "intern", "GET",   "ben", nobody) == "deny"
assert decide("ben", "staff",  "PATCH", "ben", nobody) == "deny"
assert decide("zed", "Admin",  "GET",   "ben", nobody) == "deny"
assert decide("",    "admin",  "GET",   "ben", nobody) == "deny"

# decide_download: empty, all pass, one fails
mine   = {"owner": "ana", "shared_with": set()}
theirs = {"owner": "ben", "shared_with": set()}
assert decide_download("ana", "staff", [])             == "deny"
assert decide_download("ana", "staff", [mine])         == "allow"
assert decide_download("ana", "staff", [mine, theirs]) == "deny"

print("all checks passed")
```

In `[mine, theirs]`, the bad item is deliberately **second**. That catches a loop that stops after looking at the first item.

---

### Faded Example

A meeting-room booking service receives `DELETE /bookings/7`. The rules are:

1. Nobody logged in: deny.
2. A user on the blocked list: deny, whatever else applies.
3. A role may use its listed methods on any booking.
4. The person who made a booking may GET or DELETE it.
5. Everything else: deny.

A request to cancel several bookings succeeds only if **every** one may be cancelled. An empty request is denied. The role `bot` belongs to an automated script that has its own login.

> [!question] Fill blanks 1 to 6, then predict each test result
>
> 
>
```python
BLOCKED = {"mallory"}
ROLE_METHODS = {
    "manager": {"GET", "DELETE"},
    "bot":     {"GET"},
}

def decide_booking(user, role, method, booked_by):
    if ___1___:
        return "deny"
    if ___2___:
        return "deny"
    if method in ROLE_METHODS.get(___3___):
        return "allow"
    if user == booked_by and method in {"GET", "DELETE"}:
        return "allow"
    ___4___

def decide_cancel_many(user, role, bookings):
    if not bookings:
        return "deny"
    for booking in bookings:      # each looks like {"booked_by": "ana"}
        if decide_booking(user, role, "DELETE", ___5___) != "allow":
            return "deny"
    ___6___
```
>
> Predict `"allow"` or `"deny"`:
>
> - A. `decide_booking("mallory", "manager", "DELETE", "ana")`
> - B. `decide_booking("Mallory", "manager", "DELETE", "ana")`
> - C. `decide_booking("nightly-script", "bot", "DELETE", "ana")`
> - D. `decide_booking("ana", "intern", "DELETE", "ana")`
> - E. `decide_cancel_many("ana", "staff", [{"booked_by": "ana"}, {"booked_by": "ben"}])`

> [!check]- Answer & Why
>
| Blank | Code | Why |
| --- | --- | --- |
| 1 | `not user` | Covers both `None` and `""` |
| 2 | `user in BLOCKED` | Must come before any `"allow"`, or a blocked manager returns early with yes |
| 3 | `role, set()` | Without the fallback, an unknown role gives `None`, and `method in None` crashes |
| 4 | `return "deny"` | Default deny |
| 5 | `booking["booked_by"]` | Judge each booking by its own owner |
| 6 | `return "allow"` | Must be outside the loop, after all items passed |
>
| Test | Result | Why |
| --- | --- | --- |
| A | `"deny"` | Stopped by the blocked check |
| B | **`"allow"`** | `"Mallory"` is not `"mallory"`, so the block is missed and the manager rule says yes |
| C | `"deny"` | The script may only read, and it did not make the booking |
| D | `"allow"` | The unknown role grants nothing, but the ownership rule still applies |
| E | `"deny"` | ana does not own the second booking |
>
> Test B is a real flaw. Default deny protects you from unknown values in **allow** rules. A **block** list does the opposite: a value it does not recognize slips past. If your system treats `Mallory` and `mallory` as the same person, convert names to one spelling (`user.lower()`) before comparing.

---

### Boundary Conditions & Failure Modes

A function **fails closed** when a mistake ends in deny, and **fails open** when a mistake ends in allow. Each trap below looks reasonable on the page.

#### Traps in comparing values

| Code | What Python does | Fix |
| --- | --- | --- |
| `role in ("admin")` | `("admin")` is just a string, so `""` and `"min"` count as "in" it | Use a set: `{"admin"}` |
| `user == owner` with both `None` | `None == None` is `True`, so a logged-out visitor "owns" an ownerless item | Reject a missing user first |
| `if is_admin:` where `is_admin = "False"` | Any non-empty string counts as true | Compare exactly: `is_admin == True` |
| `"Mallory" in BLOCKED` | `False`, so the block is skipped | Agree on one spelling before comparing |

#### Traps in returning and reading answers

A function that reaches its end without a `return` gives back `None`:

```python
def decide(role):
    if role == "admin":
        return "allow"
    # forgot the final return "deny"

if decide("intern") != "deny":     # None != "deny" is True
    print("deleting...")           # this runs
```

Two rules prevent this: end every function with `return "deny"`, and have the caller test `== "allow"`.

Also, `"deny"` is a non-empty string, so it counts as true:

```python
if decide("intern"):               # WRONG: runs for "allow" AND "deny"
assert decide("intern")            # WRONG: passes for either answer
assert decide("intern") == "deny"  # right
```

#### Traps in loops

| Mistake | Effect |
| --- | --- |
| `return "allow"` inside the loop | Only the first item is ever judged |
| No check for an empty collection | The loop runs zero times, and the `"allow"` after it is returned |
| Looping over what was *supplied* when the rule is about what is *required* | A missing item is never examined |

#### Where the procedure stops helping

- **`assert` is for tests only.** Running `python3 -O` removes every `assert`, so never use one to block a request.
- **A missing dictionary key** (`doc["owner"]`) raises an error instead of returning an answer. The server must treat any error as a refusal.
- **The function protects only what calls it.** If one route deletes documents without calling `decide`, the rules do not apply there.
- **Tests cover only what you wrote down.** Passing asserts show those cases behave, not that the rules themselves are right.

---

### Exit Check (Unassisted Problem & Transfer)

Write both from a blank file, without scrolling up. Run your tests before opening the answers.

> [!question] Problem 1: Photo albums  
> Write `decide_album(user, role, method, owner, members)`:
>
> - Nobody logged in is denied everything.
> - The album's owner may GET, POST, and DELETE.
> - People in `members` may GET and POST.
> - Role `moderator` may GET and DELETE any album.
> - Everything else is denied.
>
> Then write `decide_zip(user, role, albums)`, which allows downloading several albums only if the user may GET every one. An empty request is denied. Each album is a dictionary with `"owner"` and `"members"`.
>
> Include asserts for every branch and at least three inputs the rules never mention.

> [!check]- Answer & Why
>
> 
>
```python
ROLE_METHODS = {"moderator": {"GET", "DELETE"}}

def decide_album(user, role, method, owner, members):
    if not user:
        return "deny"
    if method in ROLE_METHODS.get(role, set()):
        return "allow"
    if user == owner and method in {"GET", "POST", "DELETE"}:
        return "allow"
    if user in members and method in {"GET", "POST"}:
        return "allow"
    return "deny"

def decide_zip(user, role, albums):
    if not albums:
        return "deny"
    for album in albums:
        if decide_album(user, role, "GET", album["owner"], album["members"]) != "allow":
            return "deny"
    return "allow"

a = {"owner": "ben", "members": {"ana"}}
b = {"owner": "cy",  "members": set()}

# every branch
assert decide_album(None,  "moderator", "GET",    "ben", set())   == "deny"
assert decide_album("mo",  "moderator", "DELETE", "ben", set())   == "allow"
assert decide_album("ben", "member",    "DELETE", "ben", set())   == "allow"
assert decide_album("ana", "member",    "POST",   "ben", {"ana"}) == "allow"
assert decide_album("ana", "member",    "DELETE", "ben", {"ana"}) == "deny"

# unmentioned inputs
assert decide_album("ben", "member",    "PUT",    "ben", set()) == "deny"
assert decide_album("dee", "Moderator", "DELETE", "ben", set()) == "deny"
assert decide_album("",    "member",    "GET",    "",    set()) == "deny"

assert decide_zip("ana", "member", [])     == "deny"
assert decide_zip("ana", "member", [a])    == "allow"
assert decide_zip("ana", "member", [a, b]) == "deny"
```
>
> **Why:** the missing-user check is first, each allow rule names its methods, and the last line denies. In `decide_zip`, allow comes only after the loop. The test with `user=""` and `owner=""` proves that two empty values do not count as ownership.

> [!question] Problem 2 (transfer): Publishing software  
> A build service lets an automated account named `release-bot` publish a new version of a program. No other caller may publish. Every name in `required_checks` (a set) must appear in `results` (a dictionary of check name to outcome) with the outcome `"passed"`. If no checks are required, something is misconfigured, so deny.
>
> Write `decide_publish(caller, required_checks, results)` and its tests. Which collection should you loop over, and why?

> [!check]- Answer & Why
>
> 
>
```python
def decide_publish(caller, required_checks, results):
    if caller != "release-bot":
        return "deny"
    if not required_checks:
        return "deny"
    for name in required_checks:
        if results.get(name) != "passed":   # a missing check gives None
            return "deny"
    return "allow"

need = {"tests", "lint"}
good = {"tests": "passed", "lint": "passed"}

assert decide_publish("ana", need, good) == "deny"
assert decide_publish("release-bot", set(), {}) == "deny"
assert decide_publish("release-bot", need, {"tests": "passed"}) == "deny"
assert decide_publish("release-bot", need, {"tests": "passed", "lint": "skipped"}) == "deny"
assert decide_publish("release-bot", need, good) == "allow"
```
>
> **Why loop over `required_checks`:** the rule is about what *must* be there. If you looped over `results` and `lint` never ran, there would be no `lint` entry to inspect, and the function would allow the release.
>
> **Why `!= "passed"`:** testing `== "failed"` would let `"skipped"`, a misspelling, or a missing result through. Name the one acceptable value and reject all others.

---

### Retention Anchors

**Decision triggers**

| When you notice... | Do this |
| --- | --- |
| "The user is logged in, so..." | Ask what this user may do, with this method, on this item |
| A rule that blocks someone | Put it above every `"allow"` |
| "All of these must be OK" | Deny inside the loop, allow after it, handle empty first |
| A dictionary key that may be unknown | Use `.get` with a fallback that grants nothing |

**Invariants** (things that must always be true)

- Every `"allow"` is reached through a specific positive match.
- The last line of a decision function is `return "deny"`, except after a loop that has checked every required item.
- The caller proceeds only when the answer `== "allow"`.
- Every `return` has at least one `assert` that reaches it.

**Common error traps**

- Assuming unexpected inputs are handled sensibly. You must decide where they land, then test it.
- `("admin")` where you meant `{"admin"}`.
- Two missing values comparing as equal.
- Writing `if decide(...):` instead of `if decide(...) == "allow":`.
