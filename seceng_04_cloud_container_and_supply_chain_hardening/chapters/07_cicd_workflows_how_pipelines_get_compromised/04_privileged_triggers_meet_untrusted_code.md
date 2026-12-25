## Privileged Triggers Meet Untrusted Code

### Advance Organizer

In ch07.it03 you saw that a pipeline job can hold **authority**: secrets, plus an automatic repository token whose power is set by the permissions block. This unit asks who decides what code runs while the job holds that authority.

The problem is a real tension. A project wants to test code from strangers, and it also wants automation that can label, comment or publish. Mix the two in one job and a stranger's code gets your keys.

Terms used throughout:

| Term | Meaning |
| --- | --- |
| **Base repository** | The repository a pull request asks to change (yours). |
| **Fork** | The contributor's own copy, which they fully control. |
| **Default branch** | The repository's main line, often `main`. |
| **Head commit** | The newest commit on the contributor's pull request branch. |
| **Merge commit** (here) | A trial commit the service builds by combining the head with your branch. |
| **Workspace** | The folder on the runner where checkout puts files. |

The syntax below is GitHub Actions. The three ideas apply to any pipeline system that runs jobs for outside contributions.

> [!question] Entry Prediction  
> This workflow is on `main`. Branch protection requires review for any change to it, and the outside contributor cannot edit it. Assume the service lets it run and the checkout succeeds.
>
> 
>
```yaml
on: pull_request_target
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          ref: ${{ github.event.pull_request.head.sha }}   # the PR's head commit
          allow-unsafe-pr-checkout: true
      - run: ./scripts/test.sh
        env:
          REGISTRY_PASSWORD: ${{ secrets.REGISTRY_PASSWORD }}
```
>
> Can the contributor obtain `REGISTRY_PASSWORD`? Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **Yes.** The reviewed file only says *run `./scripts/test.sh`*. The checkout step replaced the workspace with the contributor's files, so the script that runs is **theirs**. It runs with the password in its environment.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two ways to start a job for a fork's pull request

Picture a workshop. In one room, a visitor brings their own tools and instructions, but the room holds nothing valuable. In a second room, the safe is open, so only staff instructions and staff tools should be allowed in.

- **`pull_request` is the first room.** The workflow file comes from the pull request's merge commit, so a fork contributor controls it. In exchange, the run gets a read-only token and no other secrets. [docs.github.com](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target.md)
- **`pull_request_target` is the second room.** The workflow file, and any checkout without a `ref`, come from the base repository's default branch. The job gets the base repository's token and access to its secrets. [docs.github.com](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target.md)

#### Representational: what each run holds

| Question | `pull_request` from a fork (public repo) | `pull_request_target` |
| --- | --- | --- |
| Who controls the workflow file? | Contributor can change it | Base repository |
| What does checkout fetch by default? | Contributor's changes (merged) | Default branch only |
| Repository secrets? | Withheld | Available |
| Automatic token? | Read-only | Base token, can have write |
| What keeps it safe? | **Nothing valuable inside** | **Nothing untrusted executes inside** |

```mermaid
flowchart TD
    PR["Fork pull request opened"] --> T{"Which trigger?"}
    T -->|"pull_request"| R["Contributor file and code, read-only token, no secrets"]
    T -->|"pull_request_target"| B["Base file, secrets and base token"]
    B --> C{"Does a step fetch PR content?"}
    C -->|"No"| S["Only base code runs"]
    C -->|"Yes"| X{"Can anything execute that content?"}
    X -->|"No"| D["Contributor files stay as data"]
    X -->|"Yes"| P["Contributor code holds base authority"]
```

#### Abstract: three ideas and one invariant

1. **Restricted pull-request run:** a run for an outside contribution where the *platform* withholds secrets and write access, whatever the workflow file asks for.
2. **Trigger that runs with base-repository authority:** an event whose run can use your secrets and token, even though an outsider can cause the event.
3. **Checkout of contributor-controlled code:** any step that puts the fork's content on a runner, by any tool.

Let $E$ mean "this job can execute contributor-controlled content" and $A$ mean "this job holds a secret or a write permission". The invariant for every job is:

$$
\text{not } (E \text{ and } A)
$$

A restricted run makes $A$ false. A safe privileged run keeps $E$ false.

---

### First-Principles Mechanism & Misconceptions

#### Why one bad step is enough

A workflow file is a list of instructions, and many instructions name **other files**. `./scripts/test.sh`, `make test` and a build tool reading its configuration all take behavior from whatever is in the workspace.

Checking out the head does not by itself execute anything. A later step that runs the checked-out content completes the vulnerability. This pattern is commonly called a **pwn request**. [docs.github.com](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target.md)

#### Worked example: trace the path

Assumptions: a public repository, an Actions policy that allows `pull_request_target`, and a maintainer who added the unsafe opt-out to make a failing checkout pass.

```yaml
# .github/workflows/pr-check.yml   (VULNERABLE)
on: pull_request_target
permissions:
  contents: write
  pull-requests: write
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          ref: ${{ github.event.pull_request.head.sha }}
          allow-unsafe-pr-checkout: true
      - run: ./scripts/test.sh
        env:
          REGISTRY_PASSWORD: ${{ secrets.REGISTRY_PASSWORD }}
```

The contributor's fork contains this harmless demonstration as `scripts/test.sh`:

```sh
#!/bin/sh
echo "password length: ${#REGISTRY_PASSWORD}"   # non-zero means it is readable
```

Using the precondition-action-gain form from ch03.it01:

| # | Precondition | Action | Gain | Evidence |
| --- | --- | --- | --- | --- |
| 1 | Trigger carries base authority | Open a fork pull request | A run holding your token | `on:`, `permissions:` |
| 2 | `ref` points at the PR head | Checkout fetches it | Contributor files in workspace | `ref:`, opt-out line |
| 3 | A later step runs a workspace file | `./scripts/test.sh` | Contributor code executes | `run:` |
| 4 | Secret is in the environment | Script reads it | Registry password | `env:` |

There is a second gain. By default, checkout leaves the token where later Git commands can use it. The script can therefore also write to the repository, within what `contents: write` and branch protection allow.

**Boundary condition: treat the whole job as exposed.** Moving `env:` to a later step is not a fix. All steps of a job share one machine, and on GitHub-hosted Linux runners a step can become root without a password. Earlier code can tamper with what later steps run or read their processes. Assume contributor code can reach every secret the job references.

#### Worked example: the job split

Separate the work by the authority it needs. Use two workflow files.

```yaml
# pr-test.yml: runs contributor code, holds nothing valuable
on: pull_request
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false   # do not leave the token for later commands
      - run: ./scripts/test.sh
```

```yaml
# pr-label.yml: holds write access, runs no contributor code
on: pull_request_target
permissions:
  pull-requests: write
jobs:
  label:
    runs-on: ubuntu-latest
    steps:                             # deliberately no checkout
      - run: gh api --method POST "repos/$REPO/issues/$PR/labels" -f "labels[]=needs-review"
        env:
          GH_TOKEN: ${{ github.token }}
          REPO: ${{ github.repository }}
          PR: ${{ github.event.pull_request.number }}
```

Why each choice:

1. **Tests move to `pull_request`.** This cuts step 1 of the path: contributor code never meets base authority.
2. **Labeling stays privileged.** It needs write access but none of the contributor's files.
3. **Permissions are narrowed in both.** This limits the gain if a later edit reopens a path.
4. **The test loses `REGISTRY_PASSWORD`.** Use public or fake test services for forks. Run tests that truly need the secret after review and merge.

The privileged job also takes nothing that the test job produced.

#### Verify it with a probe that can fail

In a **test fork**, edit `pr-test.yml` to ask for more than it should get, then open a pull request. First create a dummy secret named `CANARY` (a harmless value used only to detect exposure).

```yaml
permissions:
  contents: read
  pull-requests: write        # deliberately over-asking
# ...then add this step to the test job:
      - env:
          CANARY: ${{ secrets.CANARY }}
          GH_TOKEN: ${{ github.token }}
          REPO: ${{ github.repository }}
          PR: ${{ github.event.pull_request.number }}
        run: |
          echo "canary length: ${#CANARY}"
          gh api --method POST "repos/$REPO/issues/$PR/labels" -f "labels[]=needs-review"
```

- **Expected for the fork:** length `0`, then a permission-denied error (HTTP 403).
- **Positive control:** the same change from a branch inside the base repository should show a non-zero length and add the label. This proves the probe can detect access.

This probe tests only the restricted run. For the privileged file, review every step and confirm that none fetches or executes pull request content.

#### Misconception 1: "A trusted workflow file means only trusted code executes"

> [!question] Predict  
> A privileged workflow checks out the PR head into a subfolder with `path: pr`, then runs `make -C pr test`. The workflow file is reviewed and protected. Is this safe?

> [!check]- Answer & Why  
> **Refute:** No. `make -C pr` reads the contributor's `Makefile`. A subfolder is only a location, not an isolation boundary.
>
> **Repair:** Trust the **content that executes**, not just the file that starts it. For each step, ask where every script and configuration file it uses came from.

#### Misconception 2: "Fork pull requests can never reach secrets"

> [!question] Predict  
> A private repository uses only `pull_request`. Can a fork's run ever receive secrets?

> [!check]- Answer & Why  
> **Refute:** Yes. Private and internal repositories have optional settings that send write tokens, and separately all secrets, to fork pull request workflows. The contributor controls the workflow file in that run, so they can simply request a secret.  
> [docs.github.com](https://docs.github.com/zh/enterprise-server@3.15/admin/policies/enforcing-policies-for-your-enterprise/enforcing-policies-for-github-actions-in-your-enterprise)  
> **Repair:** The restriction is a **platform behavior under specific conditions**, not a property of forks. Check the trigger *and* the repository, organization and enterprise settings. In public repositories, `pull_request_target` is the other obvious route to secrets.

#### What the 2026 guardrails do and do not cover

GitHub has added two protections:

- `actions/checkout` v7 refuses to fetch fork pull request code under `pull_request_target`, and under `workflow_run` (a run started by another run finishing) when a pull request event began the chain. The `allow-unsafe-pr-checkout` input turns this off. [blog.github.com](https://blog.github.com/changelog/2026-06-18-safer-pull_request_target-defaults-for-github-actions-checkout/)
- GitHub announced that from 2 December 2026, `pull_request_target` is blocked by default in public repositories unless an Actions event policy allows it. Private and internal repositories are not affected. [blog.github.com](https://blog.github.com/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/)

These reduce risk but do not establish your invariant. A policy may allow the trigger. The checkout guard does not cover code fetched with `git fetch` or `gh pr checkout`. You still have to trace. [docs.github.com](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target.md)

---

### Contrasting Cases

| Case | Trigger | Content that executes | Authority | Verdict |
| --- | --- | --- | --- | --- |
| A. Ordinary fork test (public) | `pull_request` | Contributor's | Read-only, no secrets | **Contained:** $A$ is false |
| B. Labeler with no checkout | `pull_request_target` | None from the PR | Write | **Safe on this path:** $E$ is false |
| C. Checkout with no `ref`, then `./lint.sh` | `pull_request_target` | Default branch's | Secrets | **Safe, but does not lint the PR** |
| D. Private repo, "send secrets" enabled | `pull_request` | Contributor's | Secrets | **Exposed** |
| E. `/test` comment, then `gh pr checkout` and tests | `issue_comment` | Contributor's | Secrets or write | **Exposed** |

A and B show that neither untrusted code nor a privileged trigger is a breach by itself. E shows that the rule is wider than one trigger name: any run with secrets that fetches and executes untrusted code can be a pwn request. [docs.github.com](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target.md)

#### Faded example

```yaml
on:
  issue_comment:
    types: [created]          # anyone who can comment can cause this
permissions:
  contents: write
jobs:
  bench:
    if: github.event.issue.pull_request   # only comments on pull requests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: gh pr checkout "$PR_NUMBER"
        env:
          GH_TOKEN: ${{ github.token }}
          PR_NUMBER: ${{ github.event.issue.number }}
      - run: ./bench.sh
```

> [!question] Complete the trace
>
> 1. Base authority plus a comment on a fork pull request → a privileged run starts.
> 2. ________ → ________
> 3. ________ → ________
> 4. ________ → ________
>
> Also: `bench.sh` has no `env:` block. Why does it still matter that the job has `contents: write`? Does the checkout v7 guard stop this?

> [!check]- Answer & Why  
> 2. `gh pr checkout` runs → contributor files replace the workspace content.  
> 3. `./bench.sh` runs → contributor code executes, because the script now comes from the fork.  
> 4. The first checkout left the token usable by Git → the script can write to the repository within the token's permissions and branch protection.
>
> The missing `env:` block removes one convenient copy of the token, not the job's authority. The v7 guard does **not** stop this, because the first checkout fetches the default branch and the fork code arrives through `gh`.
>
> **Fix:** run the benchmark under `pull_request` with `contents: read`. If someone needs to post a privileged comment, that step must not fetch or run PR content.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why can `pull_request` tolerate a contributor-edited workflow file, while `pull_request_target` cannot tolerate one contributor-edited test script?

> [!check]- Answer & Why  
> In a restricted run, safety comes from the platform withholding authority, so even hostile instructions find no secrets or write access. In a base-authority run, the authority is present, so safety depends entirely on nothing contributor-controlled executing.

> [!question] 2. Discrimination  
> All four run under an allowed `pull_request_target` and hold a secret in the job. Which are exploitable?
>
> - (a) Check out the head into `pr/`, then `wc -l pr/README.md` (count its lines).
> - (b) Check out the head into `pr/`, then `make -C pr docs`.
> - (c) Check out with no `ref`, then `make docs`.
> - (d) Check out the head, then `./scripts/approved-check.sh`, a script maintainers reviewed on `main`.

> [!check]- Answer & Why  
> **(b) and (d).**
>
> - (a) reads contributor content as data and executes none of it. It is fragile, since one added step could change that.
> - (b) executes the contributor's `Makefile`.
> - (c) builds the default branch.
> - (d) runs the **head's copy** of that path. The review applied to the content on `main`, not to the file name.

> [!question] 3. Novel transfer  
> A documentation preview runs under `pull_request_target` with `contents: read`. It checks out the default branch, runs `git fetch origin "pull/$PR_NUMBER/head"` and `git checkout FETCH_HEAD`, then runs `make html` and uploads the result using `DEPLOY_KEY`, all in one job. Trace the attack, name the cut, and give the split.

> [!check]- Answer & Why  
> **Trace:** a fork pull request starts a run with secrets → `git fetch` and `git checkout` place fork content in the workspace → `make html` executes the fork's `Makefile` → that code can reach `DEPLOY_KEY`, even if only the upload step references it.
>
> **Why the guardrails miss it:** the fetch bypasses the checkout guard, and `contents: read` limits the token but not the deploy key.
>
> **Cut and split:** build fork documentation under `pull_request` with `contents: read` and no key. Upload only from code already merged, for example on a `push` to `main`. A labeling or notice job may stay privileged if it fetches no PR content. You give up pre-merge hosted previews for forks under this design.

> [!question] 4. Spiral link (ch03.it01)  
> A teammate keeps the privileged trigger and runs `make html` inside a container with all capabilities dropped. The workspace is bind-mounted writable, and a later step on the runner uses `DEPLOY_KEY`. Is the attack path cut?

> [!check]- Answer & Why  
> **No.** The contributor's code can change files in the writable workspace. If the later step runs or trusts any of them, the code crosses from the container into the step that holds the key, without any kernel exploit.
>
> Dropping capabilities narrows what the process can do to the kernel. It does not make workspace files trustworthy, and a container still shares the runner's kernel. Cutting at the trigger removes the need to rely on any of this.

---

### Retention Anchors

**Primitives**

- **Restricted pull-request run:** contributor code, with authority withheld by the platform.
- **Base-authority trigger:** outsiders can cause it, and it holds your keys.
- **Contributor checkout:** fork content arriving by any route, including `git` and `gh`.

**Causal edges**

- Base authority + fork content + execution of that content → compromise.
- Privileged step anywhere in a job → treat the whole job's authority as reachable.
- Job split → code that needs testing gets no keys, and the job with keys runs no contributor code.

**Refuted**

- "Trusted workflow file, so trusted code." The file can run untrusted scripts and configuration.
- "Forks never reach secrets." Privileged triggers and private-repository settings can provide them.
- "The platform guardrails fixed it." They cover specific routes and can be switched off.
