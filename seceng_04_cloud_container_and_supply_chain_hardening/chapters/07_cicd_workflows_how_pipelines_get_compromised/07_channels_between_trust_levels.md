## Channels Between Trust Levels

### Advance Organizer

You can already spot a privileged job that directly runs a stranger's code. This unit covers the indirect version, where a low-trust job **leaves something behind** and a privileged job later **picks it up**.

Two quick refreshers:

- **ch07.it04:** Some triggers run with the base repository's authority, so running contributor code under them hands that authority to the contributor.
- **ch07.it06:** Pinning actions and lockfiles fixes *which* borrowed code runs, but that code still runs with whatever its job can do.

There are three ways to leave something behind:

| New term | Plain meaning | What carries over |
| --- | --- | --- |
| **Shared build cache** | Storage where one job saves files so later jobs can skip re-creating them | Dependencies, tools, compiled output |
| **Artifact handed between jobs** | Files one job uploads so another job can download them | Builds, reports, small text files |
| **Persistent self-hosted runner** | A machine you operate that runs job after job without being wiped | Disk contents, running processes, local container images |

In this unit, a job's **trust level** depends on who can influence the code or data that steers it. Its **authority** is what it holds, such as secrets, write tokens, or deploy access. Trouble starts when low trust flows into high authority.

> [!question] Entry Prediction  
> A `test` job runs on every push to `main`. It has no secrets and `permissions: contents: read`. A separate `publish` job holds a deploy token. Each runs on a brand-new machine. One test-only library turns out to be malicious.
>
> Can it reach the deploy token? Commit to **yes** or **no**, and name the route.

> [!check]- Answer & Why  
> **It can, if the two jobs share a cache.** The test job saves files, and the publish job restores and runs them. A new machine removes old *disk* contents, but the publish job then downloads the planted files onto that new machine. A read-only repository token does not by itself stop a cache save.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two workflow files

`hashFiles(...)` below computes a hash of a file's contents. The cache **key** is the name a job uses to save and find an entry. A **devDependency** is a library used for development or testing and not shipped in the product.

```yaml
# .github/workflows/ci.yml
on:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<full-commit-hash>
      - uses: actions/cache@<full-commit-hash>
        with:
          path: node_modules
          key: deps-${{ hashFiles('package-lock.json') }}
      - run: test -d node_modules || npm ci
      - run: npm test            # runs devDependency code
```

```yaml
# .github/workflows/release.yml
on:
  push:
    tags: ['v*']                 # a release tag such as v1.4
permissions:
  contents: read
jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<full-commit-hash>
      - uses: actions/cache@<full-commit-hash>
        with:
          path: node_modules
          key: deps-${{ hashFiles('package-lock.json') }}
      - run: test -d node_modules || npm ci --omit=dev
      - run: npm run publish-site
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

#### Worked example: trace the path

A merged version update brings in a malicious test library. The lockfile changes, so the cache key is new and no entry exists yet.

| # | Precondition | Action | Gain | Evidence |
| --- | --- | --- | --- | --- |
| 1 | Attacker controls a devDependency | `npm test` loads it | Code runs in `test` | `npm test` line |
| 2 | `test` can save to the cache | Code edits a shipped library inside `node_modules`; the cache step saves the folder when the job ends | Altered files stored under `deps-<hash>` | Cache step; a `push` job may write by default |
| 3 | Same key, and the tag run can read `main`'s cache | `publish` restores the folder, so `npm ci` is skipped | Altered library on the new machine | Identical `key` and `path` |
| 4 | `publish-site` loads that library | Altered code runs | **Deploy token** | `env:` block |

Notice step 3. `publish` uses `--omit=dev`, so it would never have installed the test library. **The cache carried its effect into a job where the library itself never appears.**

#### Cut the path, then test the cut

```yaml
jobs:
  publish:
    runs-on: ubuntu-latest
    cache-mode: none             # the cache service refuses read and write
    steps:
      - uses: actions/checkout@<full-commit-hash>
      - run: npm ci --omit=dev   # fresh install, checked against lockfile hashes
      - run: npm run publish-site
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

Why each change matters:

1. Removing the cache step cuts step 3 of the trace.
2. `cache-mode: none` also covers actions that use the cache without a visible cache step, and code that calls the cache service directly. GitHub offers `read`, `write`, `write-only`, and `none`, set per workflow or per job. [github](https://github.blog/changelog/2026-09-10-control-github-actions-cache-access-with-cache-mode)
3. The fresh `npm ci` rebuilds the folder from the reviewed lockfile.

This cut removes the cache route only. A malicious *shipped* dependency would still run in `publish`.

**Invariant:** no file written by `test` appears in `publish`.  
**Probe:** in a scratch copy of the repository, have `test` write `node_modules/.canary`. Then add `test ! -e node_modules/.canary` to `publish`, right before publishing. The original files fail this probe, and the hardened job passes it.

#### Representational: the three channels

```mermaid
flowchart LR
  L["Lower-trust job"]
  C[("Shared build cache")]
  A[("Artifact store")]
  D[("Persistent runner: disk, processes, images")]
  H["Privileged job"]
  L -->|save| C
  C -->|restore| H
  L -->|upload| A
  A -->|download| H
  L -->|leave behind| D
  D -->|next job starts on it| H
```

#### Abstract: the channel rule

A **channel** is any storage that one job can write and a later job reads. For a channel $C$ from job $A$ to job $B$:

$$
\text{hazard} = \text{writes}(A,C) \wedge \text{reads}(B,C) \wedge \text{lessTrusted}(A,B) \wedge \neg\,\text{checked}(B,C)
$$

You break a hazard in one of two ways:

- **Separation:** $A$ cannot write what $B$ reads, or $B$ does not read it.
- **Check:** before any use, $B$ tests the data against a rule or reference that $A$ cannot change.

The hazard also **spreads**. If $B$ consumes unchecked data from $A$, treat everything $B$ writes afterwards as being at $A$'s trust level. Follow those edges with the same worklist search you used for IAM graphs.

### First-Principles Mechanism & Misconceptions

#### Cache: a name is not a check

A restore asks, "Is there an entry under this key?" It does not ask who made the bytes or whether they are right. Cache contents are neither signed nor verified. A lockfile hash inside the key describes the **lockfile**, not the stored files. Some setups also allow a partial-name fallback (`restore-keys`), which widens what a job will accept. [nhimg](https://nhimg.org/github-actions-cache-poisoning-guide)

Treat a restore as unpacking an untrusted archive that might overwrite any file the job's user can write. A check run *after* restoring may itself have been replaced, so privileged jobs are safest with no cache at all.

Where a write lands decides who can read it. On github.com:

- A `pull_request` run saves under its own temporary merge branch, so the base branch and other pull requests cannot restore that entry. [docs.github.com](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching)
- Since June 2026, events that people without write access can trigger get read-only cache tokens in the default branch's scope by default. [github](https://github.blog/changelog/2026-06-26-read-only-actions-cache-for-untrusted-triggers/)
- An explicit write-capable `cache-mode` overrides that default. [github](https://github.blog/changelog/2026-09-10-control-github-actions-cache-access-with-cache-mode)
- A `push` job can still write by default, even when it runs third-party code, as in the worked example.

Other platforms and self-managed installations may behave differently, so check their scoping rules.

Note also that `permissions:` limits the repository token, not the cache. Published research showed that a job with a read-only token and no secrets could still poison the cache. [dev](https://dev.to/jessehouwing/keep-the-creepy-crawlies-out-of-you-workflows-securing-github-actions-in-2026-2np0)

#### Misconception 1: "Fresh machines mean nothing carries over"

> [!question] Predict  
> Every job gets a new virtual machine. Which of the three channels does this close?

> [!check]- Answer & Why  
> **Only the runner's own disk, processes, and local images.**
>
> **Refute:** the cache and artifact store live *outside* the machine. A new machine downloads from them on request.
>
> **Repair:** "A fresh machine clears local state. I still have to list everything the job fetches."

#### Persistent runner: the machine is the channel

Here is evidence from a self-hosted runner, taken during a release job that started 40 seconds ago:

```text
$ ps -eo pid,ppid,user,etime,cmd | grep watch.sh
 4312     1 runner  02:14:09 bash /home/runner/.cache/watch.sh
```

The process is over two hours old, and its parent is now PID 1. It outlived the job that started it and runs as the same user as your release job. The runner's end-of-job cleanup is not a security boundary.

Local container images carry over too:

```yaml
# pull request workflow
- run: docker build -t builder:latest .
# release workflow, same machine, later
- run: docker run --rm -e DEPLOY_TOKEN builder:latest
```

`latest` is a mutable tag. The release job finds the local image and runs what the pull request built.

Running each job in a container does not automatically give you a fresh machine. Containers share the host kernel. A job that gets the runtime control socket or a privileged container can change the host that the next job uses.

GitHub advises that self-hosted runners used with privileged triggers be isolated from internal resources and not reused across runs. To apply this: [docs.github.com](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target)

- Keep untrusted and privileged jobs in **separate runner pools** that the platform enforces. A label in `runs-on` only selects a machine, and a changed workflow file can select a different label.
- Use one job per machine, then **destroy the machine**. An ephemeral runner is assigned only one job, but your automation still has to wipe or delete what it ran on. [docs.github.com](https://docs.github.com/en/actions/reference/self-hosted-runners-reference)
- Avoid self-hosted runners for public repositories.

#### Artifact: "we made it" is not "we can trust it"

> [!question] Predict  
> Your repository's workflow builds a fork's pull request and uploads `report.txt`. A privileged job downloads it. Who decided what is in the file?

> [!check]- Answer & Why  
> **The fork's author can.**
>
> **Refute:** your pipeline moved the file, but contributor code produced it. For a `pull_request` run, the contributor can even edit the workflow file that does the upload.
>
> **Repair:** "An artifact has the trust level of everything that could steer its producer." This also applies to your own `main` builds if they run unreviewed third-party code.

#### Faded example: finish the trace

A **`workflow_run`** trigger starts a privileged workflow after another one finishes. `$GITHUB_ENV` is a file whose `NAME=value` lines become environment variables for later steps. The first workflow, `pr-build`, runs on fork pull requests and uploads an artifact named `site`.

```yaml
on:
  workflow_run:
    workflows: [pr-build]
    types: [completed]
permissions:
  actions: read
  pull-requests: write
jobs:
  preview:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@<full-commit-hash>
        with:
          name: site
          run-id: ${{ github.event.workflow_run.id }}
          github-token: ${{ github.token }}
      - run: echo "PR=$(cat pr-number.txt)" >> "$GITHUB_ENV"
      - run: bash deploy-preview.sh
        env:
          PREVIEW_TOKEN: ${{ secrets.PREVIEW_TOKEN }}
```

| # | Precondition | Action | Gain |
| --- | --- | --- | --- |
| 1 | Anyone can open a fork pull request | `pr-build` runs their code | Control of the artifact |
| 2 | `preview` downloads from that run into its working folder | Attacker's files arrive | Files in a privileged job |
| 3 | *you fill in* | *you fill in* | *you fill in* |
| 4 | *you fill in* | *you fill in* | *you fill in* |

> [!question] Complete steps 3 and 4, then write the fix  
> Find **two** separate ways the downloaded data becomes control.

> [!check]- Answer & Why  
> **Step 3:** `pr-number.txt` can hold several lines. The extra lines define more variables, such as `BASH_ENV`, which makes later bash steps run a chosen file first. A "number file" becomes control over execution.
>
> **Step 4:** `deploy-preview.sh` can come from the artifact. Running it gives the attacker `PREVIEW_TOKEN` and the job's pull-request write access.
>
> **Fix:**
>
> 
>
```yaml
steps:
  - uses: actions/checkout@<full-commit-hash>   # default branch: our reviewed script
  - uses: actions/download-artifact@<full-commit-hash>
    with:
      name: site
      path: ${{ runner.temp }}/incoming          # away from trusted files
      run-id: ${{ github.event.workflow_run.id }}
      github-token: ${{ github.token }}
  - env:
      GH_TOKEN: ${{ github.token }}
      RUN_SHA: ${{ github.event.workflow_run.head_sha }}
    run: |
      n="$(cat ''$RUNNER_TEMP/incoming/pr-number.txt")"
      [[ "$n'' =~ ^[0-9]{1,7}$ ]] || exit 1
      sha="$(gh api ''repos/$GITHUB_REPOSITORY/pulls/$n" --jq .head.sha)"
      [[ "$sha'' == ''$RUN_SHA" ]] || exit 1
      echo "PR=$n'' >> ''$GITHUB_ENV"
  - run: bash ./deploy-preview.sh "$RUNNER_TEMP/incoming"
    env:
      PREVIEW_TOKEN: ${{ secrets.PREVIEW_TOKEN }}
```
>
> **Why:** the script now comes from reviewed code. The format check rejects extra lines. The commit comparison stops a valid-looking number that points at someone else's pull request, because `head_sha` comes from the platform and not from the artifact.
>
> **Remaining condition:** the script must treat the site files only as content to upload. It must not execute them or load configuration from them. The preview site is still attacker-written, so host it on a domain that holds no sensitive logins.
>
> **Probe:** upload a `pr-number.txt` containing `7`, a new line, then `CANARY=1`. The validation step must fail.

### Contrasting Cases

| Case | Hazard? | Deciding reason |
| --- | --- | --- |
| Fork `pull_request` run saves `deps-abc`; a release from `main` asks for `deps-abc` | **No** (non-example) | The entry is scoped to the pull request's merge branch |
| `pull_request_target` job runs the fork's code and declares `cache-mode: write` | **Yes** | It writes into the default branch's cache |
| Same job with no `cache-mode` line | **Not through the cache** | Default is read-only, but running fork code under this trigger still exposes the job's own authority |
| Pull request and release jobs share one persistent runner, with caching disabled | **Yes** | Disk, processes, and images remain |

#### A check that works and one that cannot fail

Here a `build` job produces a file. Another job in the same run executes a third-party tool and could replace the artifact before `deploy` reads it.

**Broken:** the file and its hash travel together.

```yaml
- run: sha256sum -c SHA256SUMS && ./app    # both came from the artifact
```

Whoever replaces `app` also replaces `SHA256SUMS`.

**Working:** the digest travels separately. `needs` makes a job wait for another, and `outputs` are small values that the named job itself sets.

```yaml
jobs:
  build:
    outputs:
      digest: ${{ steps.h.outputs.digest }}
    steps:
      # ...build ./app...
      - id: h
        run: echo "digest=$(sha256sum app | cut -d' ' -f1)" >> "$GITHUB_OUTPUT"
      # ...upload app...
  deploy:
    needs: [build]     # plus any other jobs it waits for
    steps:
      # ...download app...
      - env:
          WANT: ${{ needs.build.outputs.digest }}
        run: echo "$WANT  app" | sha256sum -c -
```

The other job cannot set `build`'s output, so a swapped file fails the check. (This excerpt omits lines such as `runs-on`.)

The check's limit matters. It shows that these are **the bytes `build` hashed**. It does not show that `build` was honest. If malicious code ran inside `build`, the digest faithfully matches a bad file.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why does a cache key containing the lockfile's hash not protect a release job?

> [!check]- Answer & Why  
> The hash identifies the lockfile used to **name** the entry. Nothing compares the stored bytes with a trusted reference. Any job allowed to create that entry first chooses its contents.

> [!question] 2. Discrimination  
> Which is the bigger hazard for a privileged release job?  
> **(a)** It downloads an artifact built from a fork and only counts the lines in it, using a fixed command from the base repository.  
> **(b)** It restores a tool folder, saved by a lower-trust job, and runs a tool from it.

> [!check]- Answer & Why  
> **(b).** The planted data is executed with release authority. In (a), the data stays data, as long as the counting tool handles it safely and the output is not fed into a command or `$GITHUB_ENV`. The test is what the reader *does* with the input, not only where it came from.

> [!question] 3. Novel transfer  
> A pipeline stores container layer cache in a registry. Pull request and release builds both run this, and both hold registry push access:
>
> 
>
```bash
docker buildx build \
  --cache-from type=registry,ref=registry.example/app:cache \
  --cache-to   type=registry,ref=registry.example/app:cache .
```
>
> Release builds run on fresh machines. State the hazard, the fix, and one probe.

> [!check]- Answer & Why  
> **Hazard:** the registry reference is a shared build cache. A pull request build can write entries that a release build later reuses in place of running a build step. The fresh machine pulls them in.
>
> **Fix:** the release build uses no shared cache (drop both flags and pass `--no-cache`). Pull request jobs also get no write access to anything that release builds read, enforced by **registry permissions**. Different reference names alone are not enough if the same credential can write both.
>
> **Probe:** using the pull request job's credential, attempt to push to any location the release build reads. It must be refused. A successful push means the invariant fails.

> [!question] 4. Spiral link: trace a breakout into the channel  
> A self-hosted runner executes pull request tests inside a container started with the runtime control socket mounted. Release jobs later run on the same machine. Write the path as precondition, action, gain, and name the best cut.

> [!check]- Answer & Why
>
> 1. Contributor controls test code → it runs in the job container → code execution in the container.
> 2. The control socket is mounted → the code asks the runtime for a privileged container with the host filesystem mounted → control of the host.
> 3. The host persists → the code alters a tool or leaves a process behind → planted state.
> 4. A release job starts on that host → it uses the altered tool or is observed by the process → release secrets.
>
> **Best cut:** never place untrusted and release jobs on the same machine, using separate platform-enforced pools and destroying machines after use. Also remove the socket mount. Removing only the socket closes this breakout but leaves a reused machine that other weaknesses could reach.

### Retention Anchors

**Primitives**

- **Shared build cache:** restored by name, not verified by content.
- **Artifact:** carries the trust level of whatever could steer its producer.
- **Persistent self-hosted runner:** the whole machine is a channel.

**Causal edges**

- Lower-trust write → shared storage → privileged read and use → privileged compromise.
- Unchecked input → the consuming job's later outputs are suspect too.
- Separation removes the edge. A check guards it only if the writer cannot control the check or its reference.

**Refuted misconceptions**

- "Fresh machines mean nothing carries over." Caches and artifacts are downloaded onto them.
- "Our pipeline made it, so it is safe." Your pipeline may have run someone else's code to make it.
- "A read-only repository token protects the cache." Cache access is controlled separately.

**Question to ask of every privileged job:** *What does it read, who could have written it, and what stops a bad value?*
