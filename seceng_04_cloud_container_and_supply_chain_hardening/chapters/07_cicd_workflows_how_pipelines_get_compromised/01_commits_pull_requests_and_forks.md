## Commits, Pull Requests, and Forks

### Advance Organizer

So far you have traced attacks through containers, cluster manifests, and cloud permissions. All of those files have to come from somewhere. A **pipeline** is an automated program that builds, tests, or ships a project's code. Whoever can get code in front of it may be able to influence what gets deployed.

This unit answers one question: **who can change which code, and what review stands between a stranger's commit and the main branch?**

Two refreshers:

- **Identity, permission, credential (ch00.it06):** who is asking, what they may do, and the proof they present.
- **Tags move, digests do not (ch03.it07):** a tag is a name that can be re-pointed. A digest is computed from content, so different content gets a different digest.

Terms you need:

| Term | Plain meaning |
| --- | --- |
| **Git** | A program that records the history of a folder of files |
| **Repository** | That folder plus its recorded history |
| **Hosting service** | A server that holds the shared repository and controls who may change it (GitHub is one) |
| **Push** | Send your recorded changes to a repository on a server |
| **Merge** | Bring one line of changes into another |
| **Write access** | Permission to push to a repository |
| **Diff** | A line-by-line list of what changed |

> [!question] Entry Prediction  
> Kit is a stranger with no write access to Mara's public repository, `billing-api`. Kit proposes a change. Mara has not looked at it yet.
>
> 1. Is any of Kit's content now held by Mara's repository?
> 2. Could any of it already have run on a machine?
>
> Write down yes or no for each, with one reason.

> [!check]- Answer & Why  
> **1. Yes.** The hosting service makes the proposed commits available inside Mara's repository, under a name separate from `main`.
>
> **2. It can have.** That depends on how the project's pipeline is set up, not on whether anyone merged. The rest of the unit shows both mechanisms.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete 1: what a commit is

Mara's repository has one saved snapshot. This asks Git to print it:

```console
$ git cat-file -p HEAD
tree facbadbd05856501f53c0bec858383607a0e93cd
author Mara Cruz <mara@example.org> 1797814800 +0800
committer Mara Cruz <mara@example.org> 1797814800 +0800

Add service with non-root pod settings
```

This record is a **commit**. It contains:

- `tree`: a hash that stands for the contents of every file at that moment
- `author` and `committer`: names, emails, and times (the long number counts seconds since 1970)
- a message
- `parent`: the hash of the previous commit (absent here because this is the first one)

The **commit hash** is a cryptographic hash of this whole record. Here it is `7d420f9c…`, usually shortened to `7d420f9`.

Now someone who is **not** Mara, working in their own copy, types her name and email into Git's settings and commits. They then change only the message, adding a period:

```console
4509368 Mara Cruz <mara@example.org> Routine cleanup
e920452 Mara Cruz <mara@example.org> Routine cleanup.
```

Two lessons follow:

1. **The hash follows the content.** One added character gives an unrelated-looking hash.
2. **The author line is only a claim.** Git accepted Mara's name without checking it. A commit can carry a signature (proof made with a private key), but it helps only if something verifies it.

The 40-character hashes use an older method called SHA-1. Git plans to make SHA-256 the default for newly created repositories in version 3.0, which had no planned release date in the project's documentation.

#### Concrete 2: what a branch is

A **branch** is a name that points to one commit hash. When you add a commit on a branch, the name moves to the new commit. The usual primary branch is called `main`.

| Container images (ch03.it07) | Git | Can it be re-pointed? |
| --- | --- | --- |
| Tag | Branch name | Yes |
| Digest | Commit hash | No, new content means a new hash |

#### Concrete 3: a pull request from a fork

A **fork** is your own copy of someone's repository, stored on the hosting service under your account. You have write access to *your copy*.

A **pull request** asks the original (**base**) repository to merge a branch into one of its branches.

Kit forks `billing-api`, creates a branch `fix-typo`, fixes a spelling error, and opens pull request number 7. A day later Kit pushes one more commit to the same branch:

```console
$ git log --oneline
5d15dcd Fix another typo
3904ea6 Fix typo in README
7d420f9 Add service with non-root pod settings
```

The message says "typo". The diff of that last commit says otherwise:

```diff
--- a/deploy/pod.yaml
-  privileged: false
+  privileged: true
--- a/test.sh
 echo "running unit tests"
+id
```

One line turns on the privileged field, which strips away most of the container's isolation from its host. The other adds a command to the test script. Here `id` is harmless (it prints the current user), but it stands for any command.

The base repository now lists these pointers:

```console
$ git for-each-ref
7d420f9c0a9ad7706f3ff71c9a7db1dc6540171d commit  refs/heads/main
5d15dcdf4bad5497569d6e6294162211622f2d88 commit  refs/pull/7/head
```

(This output comes from a local reconstruction. GitHub uses the same `refs/pull/7/head` naming.) `main` has not moved. A second pointer in the base repository follows the newest commit of Kit's proposal.

#### Representational: the picture

```mermaid
flowchart LR
    subgraph fork["Kit's fork: Kit can write"]
        F["branch fix-typo"]
    end
    subgraph base["Base repository: Kit cannot write"]
        P["refs/pull/7/head"] --> C2["5d15dcd<br/>privileged: true"]
        C2 -->|parent| C1["3904ea6<br/>README typo"]
        C1 -->|parent| A["7d420f9<br/>non-root pod"]
        M["branch main"] --> A
    end
    F -->|"same commit hash"| C2
```

| Who | Kit's `fix-typo` | Base `refs/pull/7/head` | Base `main` |
| --- | --- | --- | --- |
| Kit (stranger) | Writes directly | Changes it **indirectly**, by pushing to the fork | Cannot write |
| Mara (maintainer) | Only if the fork allows her edits | The service maintains it | Writes, subject to protection rules |

#### Abstract: the rule

> A branch is a movable pointer. A commit hash names exact content. A pull request lets someone **without** write access present commits to a repository, and it follows their branch as that branch changes.

---

### First-Principles Mechanism & Misconceptions

#### Why a gate is possible at all

Your own copy of Git has no idea who your reviewers are. The hosting service does. When a request arrives to move a branch, the service can check rules before accepting it, much like the cluster's admission check before an object is stored.

**Branch protection** is that set of rules on named branches. Below it is written as a key-value map. This is illustrative notation, not a real file format.

```yaml
protected_branches: [main]
require_pull_request: true
required_approvals: 1
dismiss_approvals_on_new_commits: false
block_force_push: true
apply_to_admins: false
```

A **force push** overwrites a branch pointer in a way that discards existing history.

Boundary conditions on GitHub (other hosts differ):

- Required approvals come from people with write permissions. An author cannot approve their own pull request.
- Admins and roles allowed to bypass are not bound by the rule by default.
- A new protection rule blocks force pushes and deletion by default.
- Dropping old approvals after new commits is a setting you choose. GitHub's documentation advises it if you worry about unapproved content entering approved pull requests.
- Protection covers only the branch names or patterns it lists.
- GitHub also has a second mechanism called rulesets, so an audit should read both.

#### Worked example: can `privileged: true` reach `main`?

Use the map above. Mara reviewed the pull request when it held only the typo fix.

| Move | Precondition | Action | Gain | Why it works |
| --- | --- | --- | --- | --- |
| 1 | Repository is public and allows forks | Kit forks, pushes `3904ea6`, opens PR 7 | A proposal exists in the base repository | Opening a proposal needs no write access to the base |
| 2 | Change looks harmless | Mara approves | One approval recorded | She judged the content at `3904ea6` |
| 3 | Kit can write to the fork | Kit pushes `5d15dcd` | The PR now holds the bad lines | A pull request follows the branch, not the reviewed hash |
| 4 | `dismiss_approvals_on_new_commits: false` | Mara clicks merge | `main` contains `privileged: true` | The old approval still counts for content she never saw |

**Cut point:** set `dismiss_approvals_on_new_commits: true`. The approval is then dropped at move 3, and move 4 is refused until someone approves again.

GitHub also offers a setting that requires the most recent push to be approved by someone other than the pusher.

#### Faded example

> [!question] Complete the trace  
> Settings: `protected_branches: [main]`, one approval required, old approvals dismissed. The pipeline ships whatever is on a branch named `release`. Lee has write access, and an attacker has stolen Lee's credential.
>
| Precondition | Action | Gain |
| --- | --- | --- |
| Attacker holds Lee's credential | ______ | ______ |
>
> Where is the cut point?

> [!check]- Answer & Why  
> **Action:** push a commit directly to `release`.
>
> **Gain:** attacker-chosen code is shipped, with no pull request and no second person.
>
> **Cut:** add `release` to the protected branches with the same review rules.
>
> **Why:** protection attaches to branch names. Strict rules on `main` say nothing about another branch. Protect every branch that the pipeline ships from.

#### Misconception 1: "Only people with write access can put code in front of the pipeline"

> [!question] Predict  
> Kit's write access to `billing-api` is none. If the project tests every pull request, whose `test.sh` gets tested for PR 7?

> [!check]- Answer & Why  
> **Kit's.** Testing a proposal means testing the proposed files. Testing the old `main` would tell the maintainer nothing about the change.

**Refute.** On GitHub, anyone can fork a public repository and open a pull request, including one that changes the pipeline's own instruction files (GitHub calls them workflows).

**Repair.** Write access controls who can move the base repository's branches. It does not control who can **propose** content that the pipeline reads.

#### Misconception 2: "Nothing from a contribution can run until it is merged"

Suppose the pipeline copies each proposal's files to a machine and runs `sh test.sh`.

> [!question] Predict  
> PR 7 is open and unmerged. Does `id` run?

> [!check]- Answer & Why  
> **Yes, if the pipeline is allowed to run for this pull request.** Running tests is executing code. Merging changes where a branch points. It is not what makes a file executable.

**Refute.** Some hosts hold a stranger's run until a maintainer approves it, but check exactly who is held. On GitHub, by default, all first-time contributors require approval before the pipeline runs on public repositories. Under the first-time-contributor settings, anyone with a previously merged commit or pull request no longer needs it.

So a real typo fix, once merged, can remove that hold from the same person's next proposal.

There is also a route with no pipeline at all: a reviewer downloads the branch and runs `sh test.sh` on their own laptop.

**Repair.** Keep two separate questions. What powers a pipeline run receives is a third question that this unit does not settle.

```mermaid
flowchart LR
    K["Stranger pushes to own fork"] --> PR["Pull request on base"]
    PR --> R{"Run gate:<br/>may the pipeline run it?"}
    R -->|yes| X["Unmerged code executes"]
    PR --> V{"Merge gate:<br/>protection satisfied?"}
    V -->|yes| M["main changes"]
    PR --> L["Reviewer runs it locally:<br/>code executes"]
```

> **Invariant:** `main` changes only to content that someone with write access, other than the person who last pushed it, approved in its final form.
>
> **Limit:** this invariant guards the merge. It says nothing about execution.

**A probe that can fail:** as a non-admin collaborator, make an empty commit (`git commit --allow-empty -m probe`) and run `git push origin HEAD:main`. A rejection is the pass result. Acceptance means the invariant is false. Repeat with an admin account, because admins may be exempt.

---

### Contrasting Cases

|  | A. Stranger via fork | B. Collaborator's branch in the base repo | C. Stale approval | Non-example: private local commit |
| --- | --- | --- | --- | --- |
| Write access to base? | No | Yes | No | No |
| What happens | Kit opens a PR | Lee pushes a branch and opens a PR | New commit follows an approval | Kit commits and never pushes |
| Base repository holds it? | Yes | Yes | Yes | **No** |
| Can reach `main`? | After the merge gate | After the merge gate | Yes, if old approvals still count | No |
| Can run unmerged? | If the run gate allows | Depends on pipeline setup | Same as A | Only on Kit's own machine |

**What separates them:** A and B use the same review feature, but B's author can already write to unprotected branches. C shows that "approved" must refer to specific content. The non-example is a commit, even one bearing Mara's name, that never reaches the shared repository.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why does changing one line of `deploy/pod.yaml` in an old commit change that commit's hash **and** the hashes of all commits built on it?

> [!check]- Answer & Why  
> The line changes the `tree` hash. The commit record contains the tree hash, so the commit hash changes. Each child records its parent's hash, so a rebuilt child has a different record and a different hash, and so on down the chain. History cannot be altered while keeping the same names, although a branch pointer can still be moved to the altered history if the rules allow a force push.

> [!question] 2. Discrimination  
> `main` is protected: pull request required, one approval, old approvals dismissed, `apply_to_admins: false`. Which succeed?
>
> - (a) A stranger pushes directly to base `main`.
> - (b) A stranger opens a PR from a fork that edits `deploy/pod.yaml`.
> - (c) A collaborator merges their own PR with no other approval.
> - (d) An admin pushes directly to `main`.

> [!check]- Answer & Why
>
> - **(a) Fails.** The stranger has no write access, so this is refused before protection rules matter.
> - **(b) Succeeds.** Opening a proposal is not writing to `main`.
> - **(c) Fails.** An approval is required and authors cannot approve themselves.
> - **(d) Succeeds.** Admins are exempt under this setting. A stolen admin credential therefore skips review.

> [!question] 3. Novel transfer  
> A public repository holds cloud permission policies. A stranger's PR makes two changes. First:
>
> 
>
```diff
- "Action": ["storage:ReadObject"]
+ "Action": ["storage:ReadObject", "identity:PassRole"]
```
>
> Second, it edits `validate.sh`. A maintainer downloads the branch and runs `sh validate.sh` on a laptop that holds cloud admin credentials. Nothing is merged. Trace what is exposed, and name what branch protection does and does not stop.

> [!check]- Answer & Why  
> **Path 1, execution:** the stranger controls `validate.sh`. The maintainer runs it, so the stranger's commands run with the maintainer's files and credentials. The gain is cloud admin access. No merge is needed, so branch protection does nothing here.
>
> **Path 2, merge:** the added action would let its holder hand a role to a service, a known escalation ingredient. It reaches `main` only through the merge gate, where review can stop it.
>
> **Cut for path 1:** read the diff first, and run unreviewed code only in an isolated environment that holds no credentials.

> [!question] 4. Spiral link  
> A change ticket says: "Security approved branch `fix-typo`." Why is this weak evidence, and what should it record?

> [!check]- Answer & Why  
> A branch name is movable, like an image tag. It pointed to `3904ea6` on one day and `5d15dcd` the next, so the sentence does not say which content was approved. Record the full commit hash, which is fixed to content in the way a digest is. The record still needs a trustworthy source showing **who** approved, because a name typed into a commit proves nothing.

---

### Retention Anchors

**Primitives**

- **Commit:** snapshot, parent, claimed author, message, all named by one hash.
- **Branch:** a movable pointer to a commit.
- **Branch protection:** rules the host checks before a named branch moves.
- **Fork pull request:** a proposal from someone who can write to their copy but not to yours.

**Causal edges**

- Changed content → new tree hash → new commit hash → new descendant hashes.
- Push to a fork branch → open pull request updates.
- Old approval kept + new commit → unreviewed content can merge.
- Pipeline or person runs proposed files → code executes before any merge.
- Admin exemption + stolen admin credential → review skipped.

**Refuted**

- ~~Only people with write access can put code in front of the pipeline.~~ Anyone who can open a pull request can propose content for it.
- ~~Nothing runs until merge.~~ Merge and execution have separate gates.
- ~~The author line shows who wrote it.~~ It is typed text until verified.

**Sources:** [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) · [Approving workflow runs from public forks](https://docs.GitHub.com/en/actions/managing-workflow-runs/approving-workflow-runs-from-public-forks) · [GitHub Actions repository settings](https://docs.github.com/enterprise-cloud@latest/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository) · [Git breaking changes](https://git-scm.com/docs/BreakingChanges)
