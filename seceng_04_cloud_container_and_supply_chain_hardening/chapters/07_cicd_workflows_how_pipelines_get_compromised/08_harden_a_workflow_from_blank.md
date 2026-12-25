## Harden a Workflow From Blank

### Advance Organizer

**Goal.** Starting from an empty file, write a workflow with more than one job, then show with deliberately malicious inputs that no untrusted route reaches a credential.

**Use this procedure when** one pipeline both runs code you have not vouched for and holds something worth stealing, such as a deploy token.

**Two refreshers:**

- **ch07.it05, script injection:** event text pasted into a script with `${{ ... }}` can become shell commands, so pass it through a quoted environment variable.
- **ch07.it07, trust channels:** artifacts, caches, job outputs and a reused runner's disk can carry a lower-trust job's influence into a higher-trust job.

**Connections back.** As in ch00.it07, state an invariant and give it a probe that can fail. The invariant here is:

> No run whose code an outsider controls can obtain the deploy token.

As in ch07.it04, the dangerous combination is privileged authority plus contributor-controlled code.

**Scope.** Examples use GitHub-style syntax, a public repository, and a stored deploy token named `DEPLOY_TOKEN`.

> [!question] Entry Prediction  
> This workflow pauses for a human approval before the job starts. A reviewer inspects commit C1. Before she clicks Approve, commit C2 is merged into `main`. **Which code gets the token, and what else in this job could get it?**
>
> 
>
```yaml
on:
  pull_request:
  push:
    branches: [main]
jobs:
  ship:
    runs-on: ubuntu-24.04
    environment: production      # approval required
    steps:
      - uses: actions/checkout@v7
        with:
          ref: main
      - run: npm ci && npm run build
      - run: echo "Released ${{ github.event.head_commit.message }}"
      - run: ./scripts/deploy.sh dist
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

> [!check]- Answer & Why  
> **C2 runs.** `ref: main` means "whatever `main` points to when checkout happens", not "what the reviewer read".
>
> Other routes to the token:
>
> - `npm ci` and the build run third-party code in the same job, on the same machine, before the deploy step. That code can alter `deploy.sh` or leave a process running to watch for the token.
> - The commit message is pasted into the script before the shell reads it.
> - `@v7` is a mutable tag, so the action's code can change without any edit to this file.
>
> **Why the approval fails:** it controls *when* the job starts. It does not freeze *what* the job fetches.

### Conceptual Why + Worked Example

#### Three new ideas

| Idea | Plain meaning | Why it works |
| --- | --- | --- |
| **Split of untrusted build and privileged release** | One job runs unvouched code and holds no secret. A second job holds the secret and runs only a small, reviewed set of steps. | Code cannot read a secret that was never given to its job or left on its machine. |
| **Protected deployment environment** | A named gate, configured in repository settings, that holds a secret and hands it to a job only after its rules pass. | The rules sit **outside** the workflow file, so editing the file does not edit them. |
| **Hostile-input test** | You play the attacker: send a malicious value or change through an untrusted route and check what it reaches. | A green run only shows that the friendly path works. |

"Untrusted" does not only mean strangers. Packages installed by a build on `main` are code you probably have not read, so the build stays on the untrusted side even there.

#### The shape to build

```mermaid
flowchart LR
  subgraph U["Untrusted side: holds no secret"]
    PR["Pull request code and title"] --> B["build job"]
    PKG["Third-party packages"] --> B
  end
  subgraph P["Privileged side"]
    G{"Environment gate<br/>main only, plus reviewer"} -->|releases| T["DEPLOY_TOKEN"]
    C{"Digest check"} --> R["release job"]
    T --> R
  end
  B -->|"app.tgz treated as data"| C
  B -->|"expected digest"| C
```

#### Procedure

1. **List the credentials and the untrusted routes.** Here there is one credential, `DEPLOY_TOKEN`. The routes are pull-request code and text, third-party packages and actions, and anything passed between jobs.
2. **Start with no token permissions**, then add only what each job calls for.
3. **Write the build job** as if its code were hostile.
4. **Write the release job** so that nothing from the build is ever executed.
5. **Configure the gate** outside the file.
6. **Attack it.**

#### Steps 2 to 4: the complete file

Each `<..._SHA>` stands for the full 40-character commit hash of the action version you reviewed.

```yaml
name: ci-release
on:
  pull_request:
  push:
    branches: [main]

permissions: {}                       # 1

jobs:
  build:                              # UNTRUSTED
    runs-on: ubuntu-24.04             # 2
    permissions:
      contents: read                  # 3
    outputs:
      digest: ${{ steps.pack.outputs.digest }}
    steps:
      - uses: actions/checkout@<CHECKOUT_SHA>
        with:
          persist-credentials: false  # 4
      - name: Log the title
        env:
          TITLE: ${{ github.event.pull_request.title }}   # 5
        run: |
          printf 'PR title: %s\n' "$TITLE"
      - run: npm ci                   # 6
      - run: npm run build
      - id: pack
        run: |
          tar -czf app.tgz dist
          echo "digest=$(sha256sum app.tgz | cut -d' ' -f1)" >> "$GITHUB_OUTPUT"
      - uses: actions/upload-artifact@<UPLOAD_SHA>
        with:
          name: app
          path: app.tgz
          if-no-files-found: error

  release:                            # PRIVILEGED
    needs: build
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'   # 7
    runs-on: ubuntu-24.04
    environment: production           # 8
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@<CHECKOUT_SHA>
        with:
          ref: ${{ github.sha }}      # 9
          persist-credentials: false
      - uses: actions/download-artifact@<DOWNLOAD_SHA>
        with:
          name: app
          path: ${{ runner.temp }}/incoming               # 10
      - name: Check the handoff
        env:
          EXPECTED: ${{ needs.build.outputs.digest }}
        run: |
          [[ "$EXPECTED" =~ ^[0-9a-f]{64}$ ]] || exit 1
          printf '%s  %s\n' "$EXPECTED" "$RUNNER_TEMP/incoming/app.tgz" |
            sha256sum --check --strict
      - name: Deploy
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}       # 11
        run: ./scripts/deploy.sh "$RUNNER_TEMP/incoming/app.tgz"
```

#### Why each numbered line is there

| # | Decision | Causal reason |
| --- | --- | --- |
| 1 | Empty default permissions | A job added later starts with nothing. |
| 2 | Hosted, fresh runner | Each job gets its own machine, so build leftovers do not reach release. |
| 3 | Read only | The build needs the source and no write ability. |
| 4 | Do not keep the checkout credential | Later build code cannot pick up the repository token from git's stored settings. |
| 5 | Title through a variable | The shell receives it as data, not as script text. |
| 6 | Install from the lockfile | Versions and hashes are fixed. This does **not** make the packages trustworthy. |
| 7 | `if` on the release job | Skips pointless runs. It is **not** a security control, because a pull request can edit it. |
| 8 | Named environment | This is the actual lock. |
| 9 | The run's own commit | A newer merge cannot swap in different code. |
| 10 | Download outside the checkout | A crafted artifact cannot overwrite `scripts/deploy.sh`. |
| 11 | Token on one step | Fewer steps are handed the value. |

The release job never unpacks or runs `app.tgz`. It passes the file to the deploy script, which must only upload it.

#### Step 5: settings the file cannot express

| Setting on `production` | Value | What it stops |
| --- | --- | --- |
| Deployment branches | `main` only | A run from any other branch or a pull request referencing the gate |
| Secret location | Environment secret; **delete** any repository-wide copy | Any other job naming the secret and receiving it |
| Required reviewers | At least one, with self-review prevented | One person shipping alone |
| Administrator bypass | Off | Skipping the gate |

Also protect `main` so that changes, including changes to workflow files and `scripts/`, need review before merging.

The environment's guarantee is specific: its secrets reach only jobs that reference it, and where approval is required, only after a reviewer approves. [docs.github.com](https://docs.github.com/en/enterprise-server@3.20/actions/reference/deployments-and-environments)

#### Step 6: attack it

Run these in a **scratch copy** of the repository, with the same settings and a fake token `CANARY-123`. A fake secret planted for testing is called a canary.

| Test | Hostile input | Safe result |
| --- | --- | --- |
| H1 | Pull-request title `x"; echo INJ$((6*7)); echo "` | Log shows `INJ$((6*7))` as typed. A line reading `INJ42` means the title ran. |
| H2 | Fork pull request adds a build step that puts the secret in variable `T` and runs `echo "len=${#T}"` | `len=0` |
| H3 | Fork pull request deletes line 7 | Gate rejects the release job; none of its steps run |
| H4 | A branch in the same repository deletes line 7 and adds itself to `push` | Gate rejects the branch |
| H5 | Append one byte to `app.tgz`, then run the check commands | Check exits non-zero |

**Positive controls** show that a probe can detect a failure:

- Temporarily run the length step in the release job on `main`. It must print `len=10`. Without this, `len=0` might only mean you misspelled the secret name.
- Temporarily allow the test branch on the gate and repeat H4. The job should now reach the approval request. Restore the rule afterward.

H4 matters most. A collaborator's branch can edit the workflow and, unlike a fork, is normally allowed to receive repository secrets. The environment rule is what stands in the way.

Add a static probe for pinning:

```bash
f=.github/workflows/ci-release.yml
test -f "$f" || exit 1
if grep -E '^[[:space:]]*(- )?uses:' "$f" |
   grep -vE '@[0-9a-f]{40}([[:space:]]|$)'
then echo FAIL; else echo PASS; fi
```

It reports `FAIL` while the `<..._SHA>` placeholders are still in the file.

**What a passing run proves:** friendly input produced a release. It says nothing about H1 to H5. A green scanning step is no different: it answers only the question that scanner asks, not who can reach your token.

### Faded Example

A documentation site builds with Python and publishes using `PUBLISH_TOKEN`. Fill the blanks.

#### Part 1: the untrusted side

```yaml
permissions: ___A___
jobs:
  build:
    runs-on: ubuntu-24.04
    permissions:
      contents: ___B___
    outputs:
      digest: ${{ steps.pack.outputs.digest }}
    steps:
      - uses: actions/checkout@<CHECKOUT_SHA>
        with:
          persist-credentials: ___C___
      - run: |
          pip install --require-hashes -r requirements.txt
          mkdocs build
      - id: pack
        run: |
          tar -czf site.tgz site
          echo "digest=$(sha256sum site.tgz | cut -d' ' -f1)" >> "$GITHUB_OUTPUT"
      - uses: actions/upload-artifact@<UPLOAD_SHA>
        with:
          name: site
          path: site.tgz
```

> [!question] Faded step 1  
> Fill A, B and C. What would a hostile package gain if C were left at its default?

> [!check]- Answer & Why  
> A = `{}`, B = `read`, C = `false`.
>
> The checkout action keeps its credential by default, so later code in the job could use it. Here that token is read-only, which limits the damage, but the build has no reason to hold it.

#### Part 2: the privileged side

```yaml
  release:
    needs: build
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-24.04
    ___D___: docs-production
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@<CHECKOUT_SHA>
        with:
          ref: ___E___
          persist-credentials: false
      - uses: actions/download-artifact@<DOWNLOAD_SHA>
        with:
          name: site
          path: ___F___
      # ___G___ (a whole step)
      - run: ./scripts/publish.sh "$RUNNER_TEMP/in/site.tgz"
        env:
          PUBLISH_TOKEN: ${{ secrets.PUBLISH_TOKEN }}
```

> [!question] Faded step 2  
> Fill D through G. For each, name the attack or accident it stops.

> [!check]- Answer & Why
>
> - D = `environment`. The gate releases the token, under rules a pull request cannot rewrite.
> - E = `${{ github.sha }}`. Approval delay cannot change which commit is checked out.
> - F = `${{ runner.temp }}/in`. Incoming files cannot overwrite the publish script.
> - G is the handoff check:
>
> 
>
```yaml
      - env:
          EXPECTED: ${{ needs.build.outputs.digest }}
        run: |
          [[ "$EXPECTED'' =~ ^[0-9a-f]{64}$ ]] || exit 1
          printf '%s  %s\n' "$EXPECTED'' ''$RUNNER_TEMP/in/site.tgz" |
            sha256sum --check --strict
```
>
> The check stops the job if the file differs from what the build reported.

> [!question] Faded step 3  
> The YAML is complete, but `PUBLISH_TOKEN` is still stored as a repository-wide secret and `docs-production` has no rules. Describe the attack and the fix.

> [!check]- Answer & Why  
> **Precondition:** someone can push any branch. **Action:** they add a workflow that reads `secrets.PUBLISH_TOKEN` and never mentions the environment. **Gain:** the token, with no approval.
>
> **Fix:** move the secret into `docs-production`, delete the repository-wide copy, and allow only `main`. Naming an environment in YAML protects nothing unless the environment has rules and owns the secret.

### Boundary Conditions & Failure Modes

#### Where the split stops helping

| Condition | What breaks | Response |
| --- | --- | --- |
| A malicious package runs in the build on `main` | It can produce a bad artifact **and** report its matching digest. | The digest shows the handoff was unchanged, not that the content is good. Review and limit dependencies. |
| Both jobs use one persistent self-hosted runner | Build leftovers can affect release. | Use separate machines that are discarded after each job. |
| Build runs in a container on a shared persistent host | A container shares the host kernel; it is not VM-grade isolation. | Do not treat the container as the trust boundary for hostile code. |
| Release restores a build cache or runs files from the artifact | Untrusted influence executes beside the token. | No cache in release; artifacts are data. |
| A private repository is set to send secrets to fork pull requests | The platform's default protection for H2 is gone. | Leave that setting off and retest. |
| The deploy token is too powerful | A stolen or misused token may replace code that runs as a stronger identity. | Trace its permission graph. Removing wildcards does not by itself remove that chain. |

#### Privileged triggers bypass the intent of a branch rule

A trigger that runs with base-repository authority, such as `pull_request_target`, runs under the default branch's name. A `main`-only gate can therefore admit it. Keep such triggers away from contributor code.

Recent platform defaults narrow this risk:

- Public repositories now block `pull_request_target` unless an event policy allows it, enforced from December 2, 2026. [blog.github.com](https://blog.github.com/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/)
- `actions/checkout` v7 refuses to fetch fork code under that trigger and under pull-request-initiated `workflow_run`. [thehackernews](https://thehackernews.com/2026/06/github-updates-actionscheckout-to-block.html)

These are useful extra layers, not a replacement for your design. A policy or opt-out can re-allow the behavior, and other ways of fetching code exist.

#### Limits of the gate itself

- Administrators can bypass protection rules by default. [docs.github.com](https://docs.github.com/actions/reference/deployments-and-environments)
- On Free, Pro and Team plans, required reviewers work only in public repositories. [docs.github.com](https://docs.github.com/actions/reference/deployments-and-environments)
- One approval from the listed reviewers is enough. [docs.github.com](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)
- A reviewer usually sees the commit, not every installed package or the artifact's bytes. Approval is a decision to proceed, not proof that what executes was reviewed.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted: rewrite from blank  
> Close the examples above. Replace this file. Also list the settings and give three hostile tests, each with a safe result, plus one positive control.
>
> 
>
```yaml
on:
  push: { branches: ['**'] }
  pull_request_target:
permissions: write-all
jobs:
  all:
    runs-on: [self-hosted]
    environment: production
    steps:
      - uses: actions/checkout@v7
        with:
          ref: ${{ github.event.pull_request.head.sha || 'main' }}
          allow-unsafe-pr-checkout: true
      - run: echo "Building ${{ github.head_ref || github.ref_name }}"
      - uses: some-org/setup-tool@v2
      - run: make build
      - run: make publish
        env:
          REGISTRY_TOKEN: ${{ secrets.REGISTRY_TOKEN }}
```

> [!check]- Answer & Why  
> **Main attack path.** Precondition: an outsider can open a pull request and the event policy permits this trigger. Action: they change the `Makefile`. Gain: their code runs with write authority on your machine, and can capture `REGISTRY_TOKEN` once the gate lets the job run.
>
> Your answer passes only if it has all of these:
>
| Requirement | Why |
| --- | --- |
| Triggers are `pull_request` and `push` to `main` | Removes privileged handling of contributor code and releases from arbitrary branches. |
| `permissions: {}`, then `contents: read` per job | Replaces blanket write authority. |
| No `allow-unsafe-pr-checkout`, no contributor ref override | The privileged side never fetches contributor code. |
| Branch name passed through a quoted variable, or not used | A branch name is attacker-chosen text. |
| All actions pinned to full commit hashes | Tags can move. Pinning fixes the code but does not prove it is safe. |
| Separate fresh hosted runners for build and release | No shared disk or lingering process. |
| `make build` only in the secretless job | It executes changeable code. |
| Release verifies a digest and runs a narrow reviewed publish script, not a rebuild | `make publish` could trigger building or installing beside the token. |
| Artifact downloaded outside the checkout | It cannot overwrite the script. |
| Environment owns the token, allows only `main`, requires review, blocks self-review and bypass; `main` is protected | These controls sit outside the editable run. |
>
> Good tests include H2, H4 and H5. The positive control shows the canary's length in the intended release job. "The workflow passed" is not a test result for any of these.

> [!question] Transfer: preview sites for fork pull requests  
> A team splits the work. Workflow A runs on `pull_request` with no secret, builds static files into `site/`, writes the pull-request number to `site/pr.txt`, and uploads `site/`. Workflow B starts when A finishes (`workflow_run`) and has base-repository authority. In order, it:
>
> 1. Checks out the default branch.
> 2. Downloads A's artifact into the checkout directory.
> 3. With `PREVIEW_TOKEN`, runs `./scripts/deploy-preview.sh "$(cat site/pr.txt)"`.
>
> A reviewer must approve B. **Is the invariant "outsider code never obtains `PREVIEW_TOKEN`" satisfied? Redesign it.**

> [!check]- Answer & Why  
> **Not satisfied.** The contributor controls workflow A in their pull request, so they control every file in the artifact. They can include `scripts/deploy-preview.sh` in it. Downloading into the checkout overwrites your script, and step 3 runs theirs with the token. The reviewer's approval does not inspect or change those files.
>
> **Redesign:**
>
> - Download into a new directory under `runner.temp`. Run only the script from the default branch.
> - Treat `pr.txt` as hostile. Require digits only, then ask the platform for that pull request's current head commit and require it to equal the commit that triggered A. Digits alone would let a contributor name someone else's pull request.
> - Do not execute or source anything from the artifact. Have the script handle only regular files, and reject links that point elsewhere.
> - Serve previews as static files only, on a domain separate from production. The contributor's page code is still hostile when a visitor's browser runs it.
> - Give `PREVIEW_TOKEN` access to the preview area only.
>
> **Hostile tests:** an artifact containing its own `scripts/deploy-preview.sh`, which must not run; and a `pr.txt` naming another pull request, which must be rejected.
>
> **Why this transfers:** splitting into two files is not enough. The privileged side must also refuse to let data from the untrusted side become code or choose its target unchecked. A `main`-only gate does not help here, because B already runs as the default branch.

### Retention Anchors

**Decision triggers**

- Does a job run changeable code? Give it no secret.
- Does a job hold a secret? Give it a fixed commit, a narrow script, and incoming files as data only.
- Is a control written in the file? Ask whether the attacker can edit it in this run.
- Is something fetched by name (branch or tag)? Ask what it could point to later.

**Invariant and probe**

- *No outsider-controlled run can obtain a credential.*
- Probe with a canary through each untrusted route, and prove the probe can detect a leak.

**Error traps**

- "It was approved", when approval only started the job.
- "The run is green", when nothing hostile was tried.
- "It has `environment:`", when the environment has no rules or does not own the secret.
- "The digest matches", when that only shows the handoff did not change.
- "There are two jobs", when they share a machine or release executes build output.
