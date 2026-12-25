## Chapter 7 Synthesis: CI/CD Workflows: How Pipelines Get Compromised

*Untagged statements follow the unit anchors. **[Inference]** marks reasoning that goes beyond them.*

**The chapter in one sentence:** a pipeline is compromised when **code or text someone else controls** runs where it can reach **something valuable**.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    OUT["Outsider"]
    OUT -->|"opens a fork pull request"| PR["Proposed files"]
    OUT -->|"chooses text"| TXT["Event fields such as titles and branch names"]
    OUT -->|"gains control of an upstream project"| DEP["Borrowed code: actions, packages, downloads"]

    PR -->|"a job runs them before any merge"| EXEC["Hostile code runs inside a job"]
    TXT -->|"pasted into a script, then read as code"| EXEC
    DEP -->|"mutable name delivers new code"| EXEC

    EXEC --> Q{"What can this job reach?"}
    Q -->|"automatic token"| TOK["Whatever the permissions block grants"]
    Q -->|"referenced secrets"| SEC["Secret theft"]
    Q -->|"cache, artifact, persistent runner"| CH["Poisoned channel"]

    TOK -->|"contents: write and unprotected main"| MAIN["main is altered"]
    PR -->|"stale approval or admin bypass"| MAIN
    CH -->|"privileged job reads and uses it"| PRIV["Privileged job is compromised"]
    MAIN -->|"later jobs run altered code"| PRIV
    PRIV --> SEC

    C1["env pass-through and quoted variable"] -.->|"blocks"| TXT
    C2["Full commit hashes and hashed lockfile"] -.->|"freezes"| DEP
    C3["Keyless job for outsider code"] -.->|"removes the prize"| Q
    C4["Minimal permissions"] -.->|"shrinks"| TOK
    C5["Separation, or a check the writer cannot control"] -.->|"guards"| CH
    C6["Branch protection, dismiss stale approvals"] -.->|"guards"| MAIN
```

### Side-by-Side Discrimination Table

| Confusable pair | A: what it does, when to use it | B: what it does, when to use it | Failure if you mix them up |
| --- | --- | --- | --- |
| **`needs:`** vs **artifact** | `needs:` sets the order of jobs | An artifact moves files between jobs | Expecting files that never arrive, or trusting files because the order looked right |
| **Step** vs **job** | A step organizes work inside one machine | A job is the isolation boundary on hosted runners | A secret "for one step" is exposed to hostile code elsewhere in the job |
| **Restricted PR run** vs **base-authority trigger** | Runs contributor code with authority withheld. Use it for testing | Holds your authority. Use it only for narrow work on trusted code | Contributor code runs next to your keys |
| **Permissions block** vs **secrets** | Limits the automatic repository token | Are limited by which jobs reference them and by environment rules | "Read-only" permissions, yet the deploy key still leaks |
| **`${{ }}` in a script** vs **`env` + `"$NAME"`** | Pastes text into the code. Avoid it for outsider text | Hands the text over as data. Use it | Outsider text runs as commands |
| **Full commit hash** vs **lockfile with hashes** | Freezes one action's own files | Freezes listed dependencies and checks what arrives | Believing one pin also freezes downloads and transitive code |
| **Cache** vs **artifact** | Reused by name to save time. Keep it out of privileged jobs | Hands a specific output to another job. Treat it as data from its producer | "Our pipeline made it" becomes "it is safe" |
| **Approval to run** vs **approval to merge** | Lets a proposed change execute in CI | Lets the change reach a protected branch | Treating one click as a review of everything that follows |

### Interleaved Practice Set

> [!question] Problem 1: The friendly greeter
>
> 
>
```yaml
on:
  issues:
    types: [opened]
permissions:
  contents: write
jobs:
  greet:
    runs-on: ubuntu-latest
    steps:
      - run: echo "New issue: ${{ github.event.issue.title }}"
```
>
> There is no checkout and no secret. A teammate says, "The title is inside quotes, so this is safe." Who can attack this, what can they gain, and what two changes would you make?

> [!check]- Answer & Why  
> **Who:** anyone who can open an issue.
>
> **How:** `${{ }}` is replaced before the shell reads the script, so a crafted title can close the quote and add commands. No checkout is needed.
>
> **Gain:** the job's automatic token exists even though no step mentions it, and it has `contents: write`. If `main` is unprotected, the attacker can change it, and the altered code can later reach other jobs' secrets.
>
> **Two changes:** pass the title as data, and remove permissions the job does not use.
>
> 
>
```yaml
permissions: {}
jobs:
  greet:
    runs-on: ubuntu-latest
    steps:
      - env:
          TITLE: ${{ github.event.issue.title }}
        run: echo "New issue: $TITLE"
```
>
> The first change closes this injection path. The second limits the damage if something else goes wrong.

> [!question] Problem 2: The preview deployer
>
> 
>
```yaml
on: pull_request_target
jobs:
  preview:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<full-commit-hash>
      - env:
          PR: ${{ github.event.pull_request.number }}
          GH_TOKEN: ${{ github.token }}
        run: gh pr checkout "$PR"
      - run: npm ci && npm run build
      - env:
          DEPLOY_KEY: ${{ secrets.DEPLOY_KEY }}
        run: ./deploy-preview.sh
```
>
> Three defenses are offered: (a) "Checkout is pinned." (b) "Only the last step gets the key." (c) "We will require approval before outsiders' runs." Which one closes the hole? How should the workflow be redesigned, and how would you test it?

> [!check]- Answer & Why  
> **None of them.**
>
> - (a) The pin freezes the checkout action. It says nothing about the fork files that `gh` fetches afterward.
> - (b) Steps share one machine. Hostile code from `npm ci` can tamper with what runs later. Also, `deploy-preview.sh` now comes from the fork, so the attacker may simply rewrite it.
> - (c) Approval only starts a job. It does not reduce what the job holds.
>
> **Redesign:**
>
> 1. A `pull_request` workflow builds the contributor code with no secrets and uploads the output as an artifact.
> 2. A separate privileged workflow (for example, on `workflow_run`) holds the key, runs only your trusted deploy script, and uploads the artifact **as files, never executing them**.
>
> **[Inference]** The preview site can still serve hostile web content, so host it on a domain that shares no cookies or logins with your real site.
>
> **Test:** plant a harmless fake value (a canary) where the real key would be and try to steal it through a fork pull request. First show that your test *can* detect a deliberate leak, or a clean result proves nothing.

> [!question] Problem 3: The harmless lint job  
> On every push to `main`, a lint job runs `uses: some-org/linter@v2` with `contents: read` and no secrets. It shares a dependency cache with the release job. The release job pins every action to a full commit hash, holds the publishing token, and restores that cache before building. Is the release safe?

> [!check]- Answer & Why  
> **No.** The chain is:
>
> 1. `v2` is a mutable name, so whoever controls it can point it at new code with no commit from you.
> 2. That code runs in the lint job on `main`.
> 3. It writes a bad entry to the cache. A read-only repository token does not protect the cache, because cache access is controlled separately.
> 4. The release job restores the entry by name and uses it, next to the publishing token.
>
> **Fix:** stop the release job from restoring caches, which removes the path entirely. Also pin the linter to a full commit hash, remembering that anything it downloads or borrows may still change.
>
> **Lesson:** "this job has nothing to steal" is not enough. Ask what it can **write** that a more trusted job will **read**.

> [!question] Problem 4: One last small commit  
> You approve a fork pull request. The contributor then pushes one more commit that adds a package with an install-time script. The commit's author line shows your teammate's name. Old approvals are kept. PR tests run without secrets, but the release on `main` runs `npm ci` in a job that holds a publishing token. What can happen, and what should change?

> [!check]- Answer & Why
>
> - **Before merge:** the pipeline may run the new install script in the PR tests. Its authority is restricted, but the code still executes.
> - **At merge:** the old approval still counts, so unreviewed content can reach `main`. The teammate's name proves nothing, since the author line is typed text until verified.
> - **After merge:** the install script runs in the release job, which can reach the publishing token.
>
> **Changes:**
>
> - Dismiss old approvals when new commits arrive, or require approval of the latest push.
> - Review changes to dependencies and lockfiles, since a locked hostile package is still hostile.
> - Build in a job with no token, and publish from a separate fresh job that handles the built package as data and does not execute it.

### Novel Transfer Challenge

> [!question] The benchmark bot  
> A project adds a chat-style command. You have not seen this design in the chapter.
>
> 1. A maintainer reads a fork pull request and comments `/benchmark`.
> 2. An `issue_comment` workflow confirms the commenter is a maintainer, fetches the pull request's **latest** commit, and runs its benchmark script on a **self-hosted runner** that stays on between jobs. The release job uses the same runner.
> 3. The benchmark writes `results.md` and `pr.txt` (the PR number), uploaded as an artifact.
> 4. A `workflow_run` workflow with `pull-requests: write` downloads the artifact and runs:
>
> 
>
```yaml
- run: echo "PR=$(cat pr.txt)'' >> ''$GITHUB_ENV"
- run: gh pr comment "$PR" --body-file results.md
  env:
    GH_TOKEN: ${{ github.token }}
```
>
> Find at least four weaknesses, then redesign it.

> [!check]- Answer & Why  
> **Weaknesses**
>
> 1. **The code can change after review.** "Latest" is a moving target. The contributor can push a new commit after the maintainer reads the old one.
> 2. **Outsider code runs under a base-authority trigger.** The maintainer check controls *who starts* the job, not *what the code does*.
> 3. **The runner is a channel.** Hostile code can leave a changed tool or a background process that affects the later release job.
> 4. **The artifact is untrusted.** The benchmark script chooses the contents of both files. "Our pipeline made it" does not help.
> 5. **[Inference] `pr.txt` can inject settings.** `GITHUB_ENV` is read line by line, so a file with extra lines can set extra environment variables for later steps, in a job holding a write token.
> 6. **[Inference] A valid number can still be the wrong one.** The attacker can direct the comment to another pull request and post misleading text there.
>
> **Redesign**
>
> - Have the maintainer name the **full commit hash** (`/benchmark <hash>`) and run exactly that commit.
> - Run it on a **fresh, disposable runner** that never serves release jobs, with no secrets and no write permissions.
> - If the command workflow needs authority to read the comment, split it so the job that runs contributor code is separate and has none.
> - In the commenting job, do not write artifact text into `GITHUB_ENV`. Read the number into a shell variable, reject anything that is not digits, and compare it with a trusted record of which pull request and commit were requested.
> - Treat `results.md` as untrusted text: post it as data, limit its size, and label it as output from contributor code.
>
> **Why this works:** each fix removes one link between outsider control and authority. Where a link must stay, such as the results file, the privileged side treats it only as data.

**Carry forward:** for every job, ask **who controls what runs here, what it can reach, and what it leaves behind for a more trusted job.**
