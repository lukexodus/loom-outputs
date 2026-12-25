## Anatomy of a Workflow File

### Advance Organizer

**Goal:** write a small build workflow from a blank file and, for a given event, predict whether it runs, on which machines, and what code executes.

**Why it matters here:** to trace how a build pipeline gets compromised, you first need to know what runs where.

**What you already have**

- **YAML (ch00.it04):** you write key-value maps with `key: value`, lists with `-`, and show nesting by indentation.
- **Commits, pull requests, forks (ch07.it01):** a commit is a saved snapshot, a branch is a movable name pointing to a commit, a fork is your own copy of a repository (project), and a pull request (PR) asks to merge changes into a branch.

**When this applies:** whenever you read or write a file in a repository's `.github/workflows/` folder. The examples use GitHub Actions syntax. Other CI systems ("continuous integration": automatic building and testing of code) have similar ideas, but check their sharing rules separately.

> [!question] Entry Prediction  
> This file is valid. The second job is told to wait for the first. A new commit is pushed. What does `cat` print?
>
> 
>
```yaml
on: push
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo hello > app.txt
  check:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: cat app.txt
```

> [!check]- Answer & Why  
> It prints an error, `No such file or directory`, and `check` fails.
>
> `build` and `check` run on two different machines. `needs: build` controls **order** only. It copies no files. The `app.txt` you wrote is on the first machine's disk.

### Conceptual Why + Worked Example

#### Four ideas, read from the file

A **workflow** is one YAML file describing automated work. It uses four ideas.

| Idea | Plain meaning | Where you see it | Why it exists |
| --- | --- | --- | --- |
| **Event trigger** | The happening that starts a run | `on:` | Automation needs a start condition |
| **Job and step** | A job is a group of steps on one machine. A step is one action or one script | `jobs:`, `steps:` | Splits work into ordered units |
| **Runner** | The machine that executes a job | `runs-on:` | Commands need a kernel, disk, and network |
| **Reusable action** | Packaged code that a step calls by name | `uses:` | Avoids rewriting common tasks |

A step with `run:` hands text to a **shell** (the program that reads commands). A step with `uses:` calls an action.

The shape, in your YAML terms: the top level is a map. `jobs` is a map whose keys are job names you choose. `steps` is a list.

#### The structure as a picture

```mermaid
flowchart TD
    E["Event happens"] --> M{"Does 'on:' match?"}
    M -- "no" --> N["No run"]
    M -- "yes" --> R["Workflow run"]
    R --> A1
    R -- "waits for first job if 'needs:'" --> B1
    subgraph VM1["Runner 1: its own kernel and disk"]
        A1["Step 1"] --> A2["Step 2: sees Step 1's files"]
    end
    subgraph VM2["Runner 2: its own kernel and disk"]
        B1["Step 1: does not see Runner 1's files"]
    end
```

With GitHub's own hosted runners, each run gets a newly created virtual machine, one per job. Jobs run in parallel unless you declare a dependency between them. Steps in one job run on the same runner, so they can share data. [docs.github.com](https://docs.github.com/en/enterprise-cloud@latest/enterprise-onboarding/github-actions-for-your-enterprise/actions-components)[docs.github.com](https://docs.github.com/en/enterprise-server@3.21/actions/get-started/understand-github-actions)

#### Worked example: write it from a blank file

Save this as `.github/workflows/build.yml`.

```yaml
name: build                  # 1. A label shown in the run list
on:                          # 2. Event triggers
  push:
    branches: [main]         #    a push that updates main
  pull_request:
    branches: [main]         #    a PR that targets main
jobs:
  build:                     # 3. Job name (your choice)
    runs-on: ubuntu-latest   # 4. Runner: a fresh Linux VM
    steps:
      - uses: actions/checkout@v7   # 5. Fetch the repository files
      - run: |                      # 6. First script
          export MODE=release
          mkdir -p out
          cd out
          echo "built in $MODE mode" > app.txt
      - run: |                      # 7. Second script
          echo "MODE is ${MODE:-unset}"
          pwd
          cat out/app.txt
```

**Why each choice works**

- **Line 2:** without a matching event, nothing runs.
- **Line 4:** you must say what kind of machine you need.
- **Line 5:** a new runner does not yet hold your repository. An action fetches it. Version 7 was the latest major version of this action at the time of writing. [releasealert](https://releasealert.dev/github/actions/checkout)
- **Line 6:** `|` keeps the following lines as one multi-line script. `export` sets an **environment variable**, a named value that a process passes to the processes it starts.
- **Line 7:** `${MODE:-unset}` is shell syntax meaning "the value of `MODE`, or the word `unset` if it has none".

#### Predict the second script's output

Each `run` step starts a **new shell process**. A process's variables and current directory end with it. Files stay on disk.

```text
MODE is unset                      <- variable did not carry over
/home/runner/work/shop/shop        <- back at the starting folder, not out/
built in release mode              <- the file did carry over
```

(This assumes the repository is named `shop`.)

#### Predict which events start it

Read the event **type** first, then the branch filter. For `push`, the filter checks the branch that was updated. For `pull_request`, it checks the branch the PR wants to merge **into**.

| What happens | Runs? | Why |
| --- | --- | --- |
| Commit pushed to `main` | Yes | `push` to `main` |
| Commit pushed to branch `feature`, no PR | No | Branch does not match |
| PR opened from a fork, targeting `main` | Yes | `pull_request`, target matches |
| New commit added to that open PR | Yes | A PR update is also a `pull_request` event |
| PR opened targeting `release` | No | Target does not match |
| PR merged into `main` | Yes | The merge updates `main`, which is a `push` |

These predictions assume Actions is enabled and nothing else is holding or skipping the run.

#### Probe the separation between jobs

You can test the "separate machines" claim with a check that is able to fail. Linux gives each kernel boot a random ID at `/proc/sys/kernel/random/boot_id`.

```yaml
on: push
jobs:
  first:
    runs-on: ubuntu-latest
    steps:
      - run: |
          cat /proc/sys/kernel/random/boot_id
          echo hi > /tmp/marker
  second:
    needs: first
    runs-on: ubuntu-latest
    steps:
      - run: |
          cat /proc/sys/kernel/random/boot_id
          test ! -e /tmp/marker && echo "marker absent"
```

Illustrative output:

```text
first:   3f1c9a52-...
second:  b84e07d1-...
second:  marker absent
```

Different IDs mean different booted kernels. This is stronger than two containers on one host, which would share a kernel and show the same ID. If the marker had been there, `test` would fail and so would the step.

#### What runs is more than what you see

The `build` workflow has one `uses:` line with no visible commands. Yet its log looks like this (trimmed, illustrative):

```text
Set up job                        <- runner downloads actions/checkout
Run actions/checkout@v7           <- the action's main program
Run export MODE=release
Run echo "MODE is ${MODE:-unset}"
Post Run actions/checkout@v7      <- a cleanup program you never wrote
Complete job
```

An action is described by a file named `action.yml`. The checkout action's file names both a main program and a post program. A post program runs at the end of the job, after the main one has finished. [github](https://github.com/actions/checkout/compare/actions:11d5960...actions:d23441a.patch)[docs.github.com](https://docs.github.com/en/actions/reference/workflows-and-actions/metadata-syntax)

An action can also be a list of steps, called a **composite** action. Here is one stored in your own repository at `.github/actions/report/action.yml`:

```yaml
name: report
description: Print facts about this machine
runs:
  using: composite
  steps:
    - run: id && uname -r
      shell: bash
```

The workflow calls it with `- uses: ./.github/actions/report`. The workflow shows no `id` command, but `id` runs. Because this action lives in your repository, a checkout step must come **first**, or the runner has no `action.yml` to read.

A visible command can hide work too. `run: make` executes whatever the file named `Makefile` says.

#### The procedure

1. **Name the event:** its type and branch.
2. **Match `on:`** in each workflow file.
3. **List the jobs** and draw a `needs:` arrow wherever one exists.
4. **Give each job its own runner.**
5. **Open every step.** For `run:`, read the script and each script or build file it calls. For `uses:`, read that version's `action.yml` and the code it names. If an inner step has another `uses:`, repeat.
6. **Track what carries over** between steps and between jobs.

### Faded Example

> [!question] Fill the four blanks  
> The workflow must start on a push to `release`, **or** when a person starts it by hand (the event is called `workflow_dispatch`). It uses the `report` action from above.
>
> 
>
```yaml
name: release-notes
on:
  # BLANK 1: the two triggers
jobs:
  make:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: mkdir -p out && date > out/stamp.txt
      - run: ______          # BLANK 2: print the stamp
  verify:
    needs: make
    runs-on: ubuntu-latest
    steps:
      # BLANK 3: a missing step
      - uses: ./.github/actions/report
      - run: test -e out/stamp.txt
```
>
> **BLANK 4:** after you fix blank 3, does the last step pass? Assume `out/` is not committed to the repository.

> [!check]- Answer & Why  
> **1.**
>
> 
>
```yaml
on:
  push:
    branches: [release]
  workflow_dispatch:
```
>
> `on` is a map with one key per event type. `workflow_dispatch` needs no settings here, so its value is empty. The manual start button appears only if the workflow file is on the repository's default (main) branch.
>
> **2.** `cat out/stamp.txt`. It is in the same job, so the same disk. The path starts from the repository folder because each new step starts there.
>
> **3.** `- uses: actions/checkout@v7`. `verify` has a new runner. The local action's `action.yml` is not there until you fetch the repository. The checkout in `make` does not help.
>
> **4.** It fails. Checkout brings back committed files only. `stamp.txt` was created on the other runner. `needs:` gave you ordering, nothing more.

### Boundary Conditions & Failure Modes

| Situation | What changes | What to do |
| --- | --- | --- |
| A step writes `NAME=value` into the file whose path is in `GITHUB_ENV` | **Later steps in the same job** receive that variable | Search scripts and actions for `GITHUB_ENV` |
| A step fails (a command reports an error) | Later ordinary steps are skipped, and jobs that `need` this one are skipped by default. Action cleanup can still run | Trace the failure path separately |
| The PR has a merge conflict, or the commit message contains `[skip ci]` | An expected run may not start | Check these before blaming the `on:` block |
| A runner that someone else operates, not GitHub-hosted | "Fresh VM per job" may not be true | Find out how that machine is set up |
| A job or action runs inside a container on the runner | That container shares the runner's kernel | Do not treat it as VM-grade separation |
| `@v7` or `ubuntu-latest` | Both are names that can later point to different contents, like mutable image tags | Record what actually ran, using the log |
| `uses:` written directly under a job, not inside `steps:` | It calls a whole workflow, which is a different feature from an action | Read the called file as its own set of jobs |
| A general YAML tool reads your file | Some treat the key `on` as the boolean `true` | Expect this when checking the file outside GitHub |

**Security reading of a job:** steps in a job are **not** isolated from each other. They share a disk, and on GitHub-hosted Linux runners a step can use `sudo` without a password to become root. Code in an early step, including an action's code, can change the files or tools that later steps use. Treat the whole job as one trust boundary.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: write from a blank file  
> Without looking back, write a workflow that:
>
> - runs only for PRs targeting `main`;
> - has a job `lint` that runs `./scripts/lint.sh`;
> - has a job `unit` that runs `make test`, only after `lint` succeeds.
>
> Then answer: does it run when someone pushes straight to `main`? Which code runs that your file does not show?

> [!check]- Answer & Why
>
> 
>
```yaml
name: test
on:
  pull_request:
    branches: [main]
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: ./scripts/lint.sh
  unit:
    needs: lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: make test
```
>
> - **Both jobs need checkout** because each has its own runner.
> - **A direct push does not run it.** There is no `push` key. Merging a PR would not run it either.
> - **Unshown code:** the checkout action's main and post programs, the contents of `lint.sh`, and the `Makefile` recipe for `test`.
> - `./scripts/lint.sh` also needs its execute permission bit set, or the shell reports `Permission denied`.

> [!question] Problem 2: an unfamiliar bundle  
> A commit is pushed to `main`. The file `app` is not committed. `make` normally builds it.
>
> 
>
```yaml
# .github/workflows/ship.yml
on:
  push:
    branches: [main]
jobs:
  compile:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: ./.github/actions/prep
      - run: make
  report:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: |
          echo "CC=${CC:-unset}"
          ls -l app
```
>
> 
>
```yaml
# .github/actions/prep/action.yml
name: prep
description: Prepare tools
runs:
  using: composite
  steps:
    - run: |
        export CC=clang
        curl -fsS https://tools.example.com/setup.sh | bash
      shell: bash
```
>
> (`CC` names the compiler. `curl ... | bash` downloads text and runs it as a script.)
>
> 1. How many runners are used, and in what order do the jobs run?
> 2. List what executes in `compile`.
> 3. What does `report` print, and does it pass?
> 4. Can you say for certain what environment `make` sees?

> [!check]- Answer & Why  
> **1.** Two runners. There is no `needs:`, so the jobs may run at the same time.
>
> **2.** In order:
>
> - job setup, which downloads the checkout action;
> - checkout's main program;
> - the composite step: the `export`, then `curl`, then **whatever the downloaded script contains**;
> - `make`, following the `Makefile`;
> - checkout's post program.
>
> **3.** It prints `CC=unset`, then `ls` reports that `app` does not exist, and the job fails. `app` is built on the other runner. Adding `needs: compile` would fix the timing but still not move the file.
>
> **4.** No. The `export` ends with its own shell, so that line does not reach `make`. But the downloaded script is not in the bundle. It could write to the `GITHUB_ENV` file or replace tools on the disk, and either would affect the later `make` step. The honest finding is "unknown, depends on unreviewed code that shares this job".

### Retention Anchors

**Decision triggers**

| When you see | Ask |
| --- | --- |
| `on:` | Which event type, and which branch does the filter check? |
| A new key under `jobs:` | New runner: how do its files get there? |
| `needs:` | What must finish first? (It moves no data.) |
| `run:` | Which other scripts or build files does this call? |
| `uses:` | What is in `action.yml`, including `post` and inner steps? |

**Invariants** (for GitHub-hosted runners and jobs running directly on them)

- One job, one fresh VM.
- Same job: files persist between steps. A plain `export` or `cd` does not.
- Different jobs: neither files nor variables are shared automatically.

**Error traps**

- "`needs:` means the second job can read the first job's files." It cannot.
- "The workflow runs only the commands I can read in it." Actions, scripts, build files, and downloads all add code.
- "Each step is sandboxed from the others." The job is the boundary, not the step.
