## Borrowed Code: Actions and Dependencies

### Advance Organizer

**Where you are:** Chapter 7, how CI/CD pipelines get compromised. You have seen untrusted *input* reach a shell. This unit covers untrusted *code* that your pipeline downloads and runs on purpose.

**Two refreshers:**

- **Tags Move, Digests Do Not:** a tag is a name that can be re-pointed, while a content digest is computed from the bytes, so different bytes give a different digest.
- **Anatomy of a Workflow File:** a workflow is a list of jobs made of steps, where `run:` executes shell commands and `uses:` executes an action, often from someone else's repository.

**Problem solved:** you will be able to list every outside code source in a build, say which ones can change without any commit to your repository, and fix them in place. Examples use GitHub-style syntax, current as of December 2026.

> [!question] Entry Prediction  
> Your repository has had no commits for three weeks. Yesterday's run was clean. Today's run of the same workflow sends your deploy token to a stranger.
>
> 
>
```yaml
env:
  DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
steps:
  - uses: example-org/setup-tool@v2
```
>
> 1. How is this possible?
> 2. If you replace `v2` with a full commit hash, is it now impossible?

> [!check]- Answer & Why
>
> 1. `v2` is a tag in **their** repository. Whoever controls that repository can point it at new code, and your next run fetches that code. No commit of yours is needed.
> 2. Not necessarily. The hash freezes the files of that action. If those files say "download the latest installer", that download can still change.

---

### Concrete-to-Abstract Model

#### A grounded case: one name, two different programs

`git ls-remote` asks a remote repository what its names currently point to. All hashes in this unit are made up for illustration.

```text
# Monday
$ git ls-remote https://github.com/example-org/setup-tool 'refs/tags/v2*'
3f1c9a7e5b2d4806c1e9f0a3b7d5c2e8f4a6019b  refs/tags/v2
8b27e4d0c9a1f6352e7d8b04a9c1f3e6d2507a4c  refs/tags/v2.3.0
3f1c9a7e5b2d4806c1e9f0a3b7d5c2e8f4a6019b  refs/tags/v2.3.0^{}

# Thursday, same command
d90e2b61a4c87f35e0b19d2c6a8f4753be01c9da  refs/tags/v2
d90e2b61a4c87f35e0b19d2c6a8f4753be01c9da  refs/tags/v2.3.0
```

Your workflow text `@v2` is identical on both days. The program it selects is not.

This has happened in practice. In March 2025, attackers re-pointed version tags of the widely used action `tj-actions/changed-files` to a malicious commit that exposed CI secrets in build logs.

#### Four ideas you need

A **dependency** is outside code your build needs. A **package** is a dependency distributed through a download server (a **registry**) and fetched by a **package manager** such as `npm` (JavaScript) or `pip` (Python).

| New concept | Plain meaning | Concrete form |
| --- | --- | --- |
| **Full commit-hash pinning** | Select an action by all 40 characters of one commit, not by a tag or branch | `uses: org/act@3f1c…019b` (written in full) |
| **Dependency lockfile with hashes** | A committed file recording exactly which version of everything to fetch, plus a hash to check it | `package-lock.json`, hashed `requirements.txt`, `actions.lock` |
| **Install-time script** | Code a package runs automatically while it is being installed, before your code ever calls it | a `postinstall` entry in an npm package |
| **Transitive third-party code** | Code fetched by the code you fetched | an action that calls another action or downloads a file |

#### What the lockfiles look like

An npm lockfile entry records an `integrity` hash. `npm ci` installs what the lockfile says and rejects a download whose hash does not match.

```json
"node_modules/tiny-colors": {
  "version": "1.4.2",
  "integrity": "sha512-<base64 hash of the package file>",
  "hasInstallScript": true
}
```

GitHub also has a lockfile for actions, generally available since October 28, 2026. A tool writes `.github/workflows/actions.lock`, and for onboarded workflows the recorded commit is what runs, so your YAML may keep readable tags. A full hash written in the YAML and an entry in this lockfile both fix an action to one commit. [blog.github.com](https://blog.github.com/changelog/2026-10-28-github-actions-workflow-lockfiles-are-generally-available/)[docs.github.com](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles)

#### Structure: each arrow is frozen or moving

```mermaid
flowchart TD
    R["Your repository (reviewed files)"]
    R -->|"uses: full commit hash (FROZEN)"| A["setup-tool action files"]
    A -->|"uses: log-helper@v1 (MOVES)"| B["log-helper code"]
    A -->|"curl .../latest (MOVES)"| C["installer script"]
    R -->|"lockfile + integrity hash (FROZEN)"| P["direct packages"]
    P -->|"also in lockfile (FROZEN)"| Q["packages of packages"]
    P -->|"install script downloads a file (MOVES)"| S["remote program"]
    R -->|"FROM image@sha256 (FROZEN)"| I["base image"]
```

#### The invariant

A source is **fixed** when something stored in your repository determines its exact content. It is **frozen** only when it is fixed *and* everything it fetches is frozen too:

$$
\text{frozen}(s) = \text{fixed}(s) \;\wedge\; \text{frozen}(t)\ \text{for every } t \text{ that } s \text{ fetches}
$$

**Invariant:** every piece of outside code that runs in the build is frozen, so it can change only through a commit to this repository.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: harden a release workflow

```yaml
name: release
on:
  push:
    branches: [main]
permissions: write-all
jobs:
  release:
    runs-on: ubuntu-latest
    env:
      DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
    steps:
      - uses: example-org/checkout-code@v4
      - uses: example-org/setup-tool@v2
      - run: npm install
      - run: npm run build
      - run: ./deploy.sh
```

**Step 1: Inventory, then ask "can this change without my commit?"**

| Outside source | Selected by | Moves? |
| --- | --- | --- |
| `checkout-code` | tag `v4` | Yes |
| `setup-tool` | tag `v2` | Yes |
| npm packages | `npm install`, which may update the lockfile | Possibly |
| Runner's preinstalled software | `ubuntu-latest` | Yes |

*Why first:* you cannot pin a source you have not listed.

**Step 2: Write the attack path.**

| Precondition | Action | Gain |
| --- | --- | --- |
| Attacker controls the action's repository | Moves `v2` | Their code runs in your next job |
| Token is in job-wide `env` | Code reads its environment | Deploy credential |
| Job token is `write-all` | Code uses the automatic repository token | Write access to your repository |

An action can use the automatic token even if you never pass it in. *Why this step:* it shows that pinning cuts the first link, while narrower secrets and permissions limit the damage if a pinned action is bad.

**Step 3: Resolve each tag to a commit, review it, pin it.**

In the Monday output, the line ending `^{}` is the **commit** behind `v2.3.0`. The other `v2.3.0` line identifies the tag record itself, so do not pin that one. Confirm the hash comes from the action's own repository (not someone's copy of it, called a fork), read the code at that commit, then write:

```yaml
- uses: example-org/setup-tool@3f1c9a7e5b2d4806c1e9f0a3b7d5c2e8f4a6019b # v2.3.0
```

*Why the comment:* people read the version, the machine uses the hash.

**Step 4: Open what you pinned.** The file `action.yml` at that commit shows a **composite action**, meaning an action made of its own list of steps:

```yaml
runs:
  using: composite
  steps:
    - uses: other-org/log-helper@v1
    - shell: bash
      run: curl -sSfL https://downloads.example.com/tool/latest/install.sh | bash
```

Two moving arrows sit under your frozen one. The actions lockfile would record the commit for `log-helper`, but it controls only which action code runs, not other build inputs. The `curl … latest` download stays moving. The fix here is to stop using the action and do its one needed job yourself: [docs.github.com](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles)

```yaml
- name: Install tool 5.2.1, checked
  run: |
    curl -sSfLo tool.tar.gz https://downloads.example.com/tool/5.2.1/tool-linux-x64.tar.gz
    echo "<64-hex-sha256-you-recorded>  tool.tar.gz" | sha256sum --check
    tar -xzf tool.tar.gz
```

*Why the hash lives in your file:* a version number in a web address is only a name. If the hash came from the same server as the download, an attacker could replace both.

**Step 5: Lock the packages and control install scripts.**

- Commit `package-lock.json` and use `npm ci`, which fails if the lockfile and `package.json` disagree.
- Search the lockfile for `hasInstallScript`. npm 12 does not run dependency install scripts unless you allow them, so approve only those you have reviewed. On older versions, `npm ci --ignore-scripts` turns scripts off, including your own project's lifecycle scripts. [thehackernews](https://thehackernews.com/2026/07/npm-12-disables-install-scripts-by.html)
- Blocking install scripts does not make a package safe. Its code still runs when your build or tests call it.

**Step 6: Shrink what borrowed code can reach.**

```yaml
name: release
on:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  release:
    runs-on: ubuntu-24.04
    steps:
      - uses: example-org/checkout-code@5e0a7c3d1b9f2468ac0e13579bdf02468ace1357 # v4.2.0
      - name: Install tool 5.2.1, checked
        run: |
          curl -sSfLo tool.tar.gz https://downloads.example.com/tool/5.2.1/tool-linux-x64.tar.gz
          echo "<64-hex-sha256-you-recorded>  tool.tar.gz" | sha256sum --check
          tar -xzf tool.tar.gz
      - run: npm ci
      - run: npm run build
      - run: ./deploy.sh
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

Moving the token to one step keeps it out of earlier steps' environments. It is damage reduction, not a wall, because all steps still share one runner. `ubuntu-24.04` narrows the operating system version, but the provider still updates that machine image. Record it as trusted and not pinned by you.

**Step 7: Add a probe that can fail.** It should print nothing:

```bash
grep -rnE 'uses:' .github/ |
  grep -vE '@[0-9a-f]{40}([[:space:]]|$)|uses:[[:space:]]+\./'
```

Add a temporary `@v2` line and confirm the probe reports it. The probe reads only your files, so it cannot see arrows inside other people's actions. That still takes Step 4. If you use `actions.lock` instead of hashes in YAML, check with the lock tool's read-only verification and require lockfiles in repository policy.

#### Faded practice: you finish it

> [!question] Complete the hardening
>
> 
>
```yaml
jobs:
  lint:
    runs-on: ubuntu-24.04
    env:
      PUBLISH_TOKEN: ${{ secrets.PUBLISH_TOKEN }}
    steps:
      - uses: example-org/checkout-code@5e0a7c3d1b9f2468ac0e13579bdf02468ace1357 # v4.2.0
      - uses: example-org/report@v4
      - run: pip install -r requirements.txt
      - run: ./publish.sh
```
>
> `requirements.txt` contains `webkit-mini>=2.0`. Inside `report`, one step is `uses: other-org/upload@main`.
>
> 1. Name the moving sources.
> 2. Write the changes for `report`, the requirements file, the install command, and the token.
> 3. You add a hash for `webkit-mini` only, but it depends on another package. What happens in hash-checking mode?

> [!check]- Answer & Why
>
> 1. `report@v4`, `upload@main` beneath it, `webkit-mini>=2.0`, and every package it pulls in. The runner image also changes, but you have no pin for it here.
> 2. Changes:
>    - Pin `report` to a reviewed full commit hash. This freezes its files but not `upload@main`, so also cover it with `actions.lock`, or replace `report` with steps you control.
>    - List every package with an exact version and hash, for example `webkit-mini==2.0.3 --hash=sha256:<64-hex>`.
>    - Install with `pip install --require-hashes --only-binary :all: -r requirements.txt`. The second option accepts only prebuilt packages, so package build code does not run during installation. The install fails if no prebuilt file exists.
>    - Move `PUBLISH_TOKEN` to an `env:` block on the `./publish.sh` step only.
> 3. The install **fails**. Hash-checking mode requires every package, including transitive ones, to be listed with a version and hash. The failure is useful because an unlisted package would otherwise float.

#### Misconception repair

**"A version tag on a third-party action never moves."**  
It can. A tag is a pointer the repository's controller may change, and tags such as `v2` are commonly moved on purpose to deliver updates. The exception is a release its publisher has made immutable: such a release's tag, like a commit hash, is an immutable reference. Do not assume that protection from how a version number looks. Check it. [learn.github.com](https://learn.github.com/well-architected/library/application-security/recommendations/actions-security/)

**"Pinning the top-level action fixes everything it fetches."**  
A pin freezes the *instructions*, not what those instructions download. A frozen file that says `@v1` or `latest` still says it every run, and the answer can differ each time. The actions lockfile reaches further, because it covers actions used by your actions. It has limits: calls to **reusable workflows** (a whole job borrowed from another workflow file, written as `uses:` directly under the job) need their own full-hash pin. Arbitrary downloads made by scripts are also outside it. [docs.github.com](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles)

A pin also says nothing about whether the frozen code is **safe**. It only says the code is the same code. Review before you pin, and review again when you update.

---

### Exit Check (Production & Transfer)

> [!question] Part A: Explain the cause  
> Why does a full commit hash stop a moved-tag attack on an action, yet fail to stop a moved-tag attack on something that action calls? Answer in two or three sentences.

> [!check]- Answer & Why  
> The hash is computed from the commit's content, including its files, so your run cannot be handed different action files under that hash (short of breaking the hash function). Those files may contain a *name* such as `@v1` or `:latest`, which is looked up later, at run time. The hash preserves the name exactly and has no control over what the name points to.

> [!question] Part B: New bundle  
> Workflow:
>
> 
>
```yaml
jobs:
  image:
    runs-on: ubuntu-24.04
    steps:
      - uses: example-org/checkout-code@5e0a7c3d1b9f2468ac0e13579bdf02468ace1357 # v4.2.0
      - uses: example-org/notify@c7b2f19a0d4e8635b1a9c2f7e0d3648a5b9c1f02 # v1.0.0
        env:
          REGISTRY_PASSWORD: ${{ secrets.REGISTRY_PASSWORD }}
      - run: docker build -f Containerfile -t app .
```
>
> `action.yml` of `notify`, at that commit (an action that runs as a container):
>
> 
>
```yaml
runs:
  using: docker
  image: 'docker://other-org/notify:latest'
```
>
> `Containerfile`:
>
> 
>
```dockerfile
FROM python:3.13-slim
RUN curl -sSf https://get.example.net/agent.sh | sh
COPY requirements.txt .
RUN pip install -r requirements.txt
```
>
> `requirements.txt` contains only `somelib==3.1.0`.
>
> List every moving source, say which can directly read `REGISTRY_PASSWORD`, give a fix for each, and state one check that could fail.

> [!check]- Answer & Why
>
| Moving source | Why it moves | Fix |
| --- | --- | --- |
| `notify:latest` | Mutable image tag inside a pinned action | Replace the action with your own step that runs a reviewed image by digest |
| `python:3.13-slim` | Mutable tag | `FROM python:3.13-slim@sha256:<digest>` |
| `agent.sh` | Server can return new content at the same address | Download a specific version and check its hash before running it, or remove it |
| `somelib` and its dependencies | No hashes, and transitive packages are unlisted | Fully hashed requirements with `--require-hashes` |
>
> **Direct reader of the password:** the `notify` container, because the step's `env` is passed to it. The action is pinned correctly and is still exposed. The actions lockfile would not fix an image tag, since it records commits of action code.
>
> **The build steps:** the password is not passed into `docker build`, so `agent.sh` cannot read it from there. It still runs inside the build, and its file changes become image layers that run wherever you deploy the image.
>
> **The registry may also matter:** an exact version such as `==3.1.0` narrows the choice, but it does not check the bytes and does not cover the packages `somelib` pulls in.
>
> **A check that can fail:** `grep -nE '^FROM ' Containerfile | grep -v '@sha256:'` should print nothing for this single-stage file. It currently prints the `FROM` line. It covers only that one kind of source, so the other rows need their own checks. Fixing the base image alone would leave three rows open.

---

### Retention Anchors

**Core primitives**

- **Full commit hash:** freezes an action's own files.
- **Lockfile with hashes:** freezes what is listed and checks what arrives.
- **Install-time script:** borrowed code that runs during installation.
- **Transitive code:** what your borrowed code borrows.

**Causal edges**

- Mutable name → publisher or attacker re-points it → next run executes new code with no commit from you.
- Borrowed code runs in your job → it can reach what the job exposes → secrets and permissions set the damage.
- Pinned parent + floating child → the chain still moves.

**Boundary conditions**

- Frozen does not mean safe.
- `actions.lock` covers action code, not arbitrary downloads, and not reusable workflow calls from your lockfile.
- An exact version number without a hash is weaker than a content check.
- Pins do not update themselves. Each update should arrive as a reviewed commit.

**The three-question habit:** *What outside code runs here? Can it change without my commit? What does it fetch next?*
