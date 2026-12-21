## The Workbench: Server, Client and a Throwaway Database

### Advance Organizer

**Goal.** Starting from a blank terminal, you will connect to PostgreSQL, build a practice database from a file, find the line that broke, fix it and rebuild.

**What you already know.** You can edit a text file and run a terminal command that someone gives you. That is enough.

**When to use this procedure.** Use it whenever you want a safe place to experiment, or when your practice data is in a confusing half-built condition.

**Words you need first**

| Word | Plain meaning |
| --- | --- |
| **PostgreSQL** | A program that stores data and answers requests about it |
| **database** | A named container of data that PostgreSQL manages |
| **table** | A named grid inside a database. Each **row** is one entry and each **column** is one kind of detail |
| **SQL** | The language for asking the database to create, add or show things |
| **statement** | One complete SQL instruction |

**One-time setup.** This unit assumes PostgreSQL is already installed and running on your own computer. Outputs below were captured with PostgreSQL 16 on Linux, so other versions or systems may word or space things differently.

| Your system | Before you start |
| --- | --- |
| Linux | Run `sudo -u postgres createuser --superuser $USER` once, so your login name may manage this practice server |
| macOS (Homebrew or Postgres.app) | Usually nothing extra |
| Windows | Add `-U postgres` to every `psql` command and type the password chosen at installation |

> [!question] Entry Prediction  
> You start `psql`, type `SELECT 1` (no semicolon) and press Enter.
>
> 1. What appears next?
> 2. Later you create a table, quit `psql`, and start it again. Is the table still there?
>
> Write down both guesses before opening the answer.

> [!check]- Answer & Why
>
> 1. **No result appears.** The prompt changes from `postgres=#` to `postgres-#`. `psql` is still waiting for the statement to end. Typing `;` and pressing Enter runs it.
> 2. **Yes, it is still there.** `psql` never held the table. A separate program, the server, holds it.

### Conceptual Why + Worked Example

#### Two programs, not one

Start with something concrete. Type this in your terminal:

```bash
psql -d postgres
```

Here `-d postgres` means "connect to the database named `postgres`", which a standard installation already has. Then, at the new prompt, type:

```text
postgres=# \conninfo
You are connected to database "postgres" as user "learner" via socket in "/var/run/postgresql" at port "5432".
```

Your user name will differ, and newer versions may show this as a table. The message says that **something is connected to something else**. (A "socket" or "port" is the doorway used for that connection.) Type `\q` to quit.

```mermaid
flowchart LR
    U["You at the keyboard"] --> C["CLIENT: psql<br/>reads what you type<br/>obeys backslash commands itself"]
    F["Script file on your computer<br/>for example seed.sql"] --> C
    C -- "SQL statements" --> S["SERVER: PostgreSQL<br/>runs statements"]
    S -- "results or errors" --> C
    S --> D1[("database: postgres<br/>leave this one alone")]
    S --> D2[("database: workbench<br/>your throwaway")]
```

- The **server** is the program that keeps the data and runs statements. It runs in the background whether or not you are looking.
- A **client** is any program that sends requests to the server. `psql` is a text-based client that comes with PostgreSQL.

So `psql` is **not the database**. It is more like a telephone: hanging up does not erase the person at the other end.

#### Where does a statement end?

The **statement terminator** is the semicolon `;`. At the keyboard, Enter only starts a new line. `psql` keeps collecting text until it sees the terminator, and then sends the statement.

```text
postgres=# SELECT 1
postgres-# ;
 ?column? 
----------
        1
(1 row)
```

`?column?` is simply the heading used when a result column has no name. The prompt tells you what `psql` is waiting for:

| Prompt | Meaning | What to do |
| --- | --- | --- |
| `postgres=#` | Ready for a new statement | Type one |
| `postgres-#` | Statement not finished | Add the rest, then `;` |
| `postgres'#` | A quote `'` is still open | Close the quote, then `;` |
| `postgres(#` | A bracket `(` is still open | Close it, then `;` |

If you are lost, type `\r` to throw away the unfinished text. (If your user is not a superuser, you will see `>` instead of `#`.)

#### A database you are willing to destroy

A **SQL script** is a text file of statements that `psql` can run from top to bottom. A **disposable, resettable database** is one you can delete and rebuild from such files at any moment.

Why bother? Every experiment then starts from the same known condition. You never need to remember what you changed yesterday.

**Step 1: make a folder and two files.** Run `mkdir ~/workbench` and then `cd ~/workbench`. In your editor, create these files in that folder.

`reset.sql` removes the old database and makes an empty one:

```sql
DROP DATABASE IF EXISTS workbench;
CREATE DATABASE workbench;
```

`seed.sql` fills it with starting data. (This is called a **seed script**.) It contains **one deliberate mistake**, so type it exactly:

```sql
-- seed.sql : builds the practice table from nothing
CREATE TABLE books (
    book_id integer,
    title   text,
    copies  integer
);

INSERT INTO books (book_id, title, copies)
VALUES (1, 'Dune', 3);

-- second delivery
INSERT INTO books (book_id, title, copys)
VALUES (2, 'Emma', 2);

INSERT INTO books (book_id, title, copies)
VALUES (3, 'Ulysses', 1);
```

Lines starting with `--` are comments for humans. `integer` means a whole number and `text` means written characters.

**Step 2: reset.**

```bash
psql -v ON_ERROR_STOP=1 -d postgres -f reset.sql
```

```text
psql:reset.sql:1: NOTICE:  database "workbench" does not exist, skipping
DROP DATABASE
CREATE DATABASE
```

| Part of the command | Why it is there |
| --- | --- |
| `-d postgres` | You cannot delete the database you are connected to, so connect to a different one |
| `-f reset.sql` | Run the statements in this file |
| `-v ON_ERROR_STOP=1` | Stop at the first error instead of carrying on |

A `NOTICE` is information, not a failure.

**Step 3: load the seed.**

```bash
psql -v ON_ERROR_STOP=1 -d workbench -f seed.sql
```

```text
CREATE TABLE
INSERT 0 1
psql:seed.sql:13: ERROR:  column "copys" of relation "books" does not exist
LINE 1: INSERT INTO books (book_id, title, copys)
                                           ^
```

In `INSERT 0 1`, the last number is how many rows were added.

**Step 4: read the error one piece at a time.**

| Piece | What it tells you |
| --- | --- |
| `psql:seed.sql:13` | The file, and the line `psql` had reached when it sent the failing statement. Here that is the line with its `;` |
| `column "copys" ... does not exist` | What the server objected to. "Relation" here means table |
| `LINE 1: INSERT INTO ...` | A line **within the statement**, not line 1 of the file |
| `^` | The spot where the server noticed the problem |

The reliable method is to go to line 13, then look **at or just above it** for the text shown after `LINE`. That text is on file line 12, and `copys` should be `copies`.

**Step 5: inspect the damage.**

```bash
psql -d workbench -c "SELECT count(*) FROM books;"
```

Here `-c` runs one command given on the spot, and `count(*)` counts rows.

```text
 count 
-------
     1
(1 row)
```

The table is half-built: the statements before the error took effect, and nothing after it ran.

**Step 6: fix the file, then rebuild from nothing.** Change `copys` to `copies`, save, and run both commands:

```bash
psql -v ON_ERROR_STOP=1 -d postgres -f reset.sql
psql -v ON_ERROR_STOP=1 -d workbench -f seed.sql
psql -d workbench -c "SELECT count(*) FROM books;"
```

The count is now `3`.

**Why reset first?** Running `seed.sql` again over the old table fails at once with `relation "books" already exists`. A reset removes the leftovers.

**What this proves about the two programs.** Each `psql ...` command above started a new client, which did its job and exited. The last one still found three rows because the server kept them.

#### The same work from inside `psql`

Words beginning with a backslash are instructions to `psql` itself. They need no semicolon.

| Command | What `psql` does |
| --- | --- |
| `\c workbench` | Connects to that database |
| `\i seed.sql` | Reads and runs a script file |
| `\dt` | Lists the tables |
| `\conninfo` | Shows the current connection |
| `\q` | Quits |

### Faded Example

The procedure is the same, but now you supply the reasoning. Save this as `loans.sql`:

```sql
CREATE TABLE loans (
    loan_id integer,
    book_id integer
    days    integer
);

INSERT INTO loans (loan_id, book_id, days)
VALUES (1, 1, 14);
```

It was loaded **without** `ON_ERROR_STOP`:

```text
psql:loans.sql:5: ERROR:  syntax error at or near "days"
LINE 4:     days    integer
            ^
psql:loans.sql:8: ERROR:  relation "loans" does not exist
LINE 1: INSERT INTO loans (loan_id, book_id, days)
                    ^
```

A **syntax error** means the text does not follow the grammar of SQL.

> [!question] Fill the gaps
>
> 1. The error to investigate first is the one reported at file line ____ , because ____ .
> 2. The server gave up at the word ____ , but the actual mistake is ____ on file line ____ .
> 3. The second error happens because ____ .
> 4. After saving the fix, the two commands that rebuild from nothing and load this file are ____ and ____ .

> [!check]- Answer & Why
>
> 1. **Line 5**, because it came first. Later errors are often consequences of earlier ones.
> 2. It gave up at **`days`**. The mistake is a **missing comma after `book_id integer`** on **line 3**. The server could only notice trouble when the next word arrived where a comma or `)` was expected.
> 3. The `CREATE TABLE` failed, so `loans` was never made. Nothing is wrong with the `INSERT`.
> 4. 
>
   ```bash
   psql -v ON_ERROR_STOP=1 -d postgres -f reset.sql
   psql -v ON_ERROR_STOP=1 -d workbench -f loans.sql
   ```
>
>    The first connects to `postgres` so that `workbench` can be deleted. The second connects to the fresh `workbench`.

### Boundary Conditions & Failure Modes

#### When "no semicolon, nothing runs" bends

- At the **end of a script file**, `psql` sends the last statement even without `;`. The same is true for a single statement given with `-c`. In the **middle** of a file, a missing `;` glues two statements together. Always type the semicolon.
- A semicolon **inside quotes**, as in `'a;b'`, is ordinary text and ends nothing.
- A semicolon **after `--`** is part of the comment. `SELECT 1 -- hi;` leaves you at `postgres-#`.

#### Backslash commands stop at `psql`

A **driver** is a code library that lets your own program act as a client. It sends text to the server, and the server does not understand backslash commands. Sending `\c workbench` through a Python driver gives:

```text
syntax error at or near "\"
LINE 1: \c workbench
        ^
```

So `\c`, `\i` and `\dt` are **not SQL**.

#### Failures that are not mistakes in your seed script

| Message contains | Cause | Fix |
| --- | --- | --- |
| `connection to server ... failed` | The client could not reach the server, often because it is not running | Start the server and check the connection details |
| `cannot drop the currently open database` | You are connected to the database you want to delete | `\c postgres` first |
| `is being accessed by other users` | Another window or program is still connected to it | Close that connection (`\q`), then reset |

#### Limits of "reset"

- `DROP DATABASE` **permanently deletes** that database's contents, with no undo. Use this routine only on practice data, and read the database name before you press Enter.
- A reset replaces only `workbench`. User accounts belong to the whole server and stay.
- `ON_ERROR_STOP` stops the script, but it does not remove what already ran. You still need the reset.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem A: diagnose and rebuild  
> Close your terminal and open a new one. Do this without looking back if you can.
>
> Save this as `club.sql` in your `workbench` folder:
>
> 
>
```sql
-- club.sql : members and their fees
CREATE TABLE members (
    member_id integer,
    name      text
);

INSERT INTO members (member_id, name)
VALUES (1, 'Ana')

-- fees come next
CREATE TABLE fees (
    member_id integer,
    amount    integer
);

INSERT INTO fees (member_id, amount)
VALUES (1, 20);
```
>
> 1. Reset, then load it **without** `ON_ERROR_STOP`.
> 2. State which line you must edit and why the message points somewhere else.
> 3. Explain the second error.
> 4. Fix, rebuild, and show that each table has one row.

> [!check]- Answer & Why  
> **Commands**
>
> 
>
```bash
cd ~/workbench
psql -v ON_ERROR_STOP=1 -d postgres -f reset.sql
psql -d workbench -f club.sql
```
>
> **Output**
>
> 
>
```text
CREATE TABLE
psql:club.sql:14: ERROR:  syntax error at or near "CREATE"
LINE 4: CREATE TABLE fees (
        ^
psql:club.sql:17: ERROR:  relation "fees" does not exist
LINE 1: INSERT INTO fees (member_id, amount)
                    ^
```
>
> **Line to edit: 8.** Add `;` after `VALUES (1, 'Ana')`. Without it, the `INSERT` and the following `CREATE TABLE` reached the server as one statement. The server noticed only at `CREATE`, on line 11.
>
> Line 14 is where that glued statement finally ended. Also notice that counting four lines from the `INSERT` lands on the comment, not on `CREATE`. Search for the quoted text instead of counting.
>
> **Second error:** `CREATE TABLE fees` was swallowed by the broken statement, so the table never existed.
>
> **Rebuild and prove**
>
> 
>
```bash
psql -v ON_ERROR_STOP=1 -d postgres -f reset.sql
psql -v ON_ERROR_STOP=1 -d workbench -f club.sql
psql -d workbench -c "SELECT count(*) FROM members;"
psql -d workbench -c "SELECT count(*) FROM fees;"
```
>
> Both counts are `1`.

> [!question] Problem B: a new situation  
> A teammate's Python program reads a file and sends its text to the server through a driver. The file is:
>
> 
>
```text
\c workbench
CREATE TABLE tags (tag text);
```
>
> It fails. The teammate says: "It works when I use `psql -f`. Also, I closed `psql`, so the database must be empty now."
>
> Explain the failure, give a fix, and correct the second claim.

> [!check]- Answer & Why  
> **Failure:** `\c` is an instruction that only `psql` carries out. The driver sends it to the server as if it were SQL, which produces `syntax error at or near "\"`.
>
> **Fix:** delete that line from the file, and choose `workbench` in the program's connection settings (for example `dbname=workbench`). Choosing the database is part of connecting.
>
> **Second claim:** closing `psql` ends one client's connection. The server still holds the database and its tables. To empty it on purpose, run the reset script.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| Prompt ends in `-#`, `'#` or `(#` | Finish the statement, or `\r` to discard it |
| Several errors | Fix the **first** one, then reset and reload |
| `psql:file:N:` | Go to line N and search at or above it for the quoted text |
| Syntax error at a line that looks fine | Check just **before** it for a missing `;`, `,` or closing mark |
| Half-built practice database | Reset, then seed. Do not patch by hand |

**Invariants (always true)**

- The server holds the data. A client only sends requests and shows replies.
- Backslash commands belong to `psql`. SQL goes to the server.
- Your script files are the recipe. The throwaway database can always be rebuilt from them.

**Error traps**

- "I closed `psql`, so my data is gone." It is not.
- "I pressed Enter, so it ran." Look at the prompt.
- "`LINE 1` means the first line of my file." It refers to the statement that was sent.
