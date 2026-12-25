---
deck: Learning::seceng_04_cloud_container_and_supply_chain_hardening
tags: [weave, ch07]
status: draft
---

Q: [CI/CD Compromise / Commits] Why does editing a file in an old commit also change the hashes of all its descendants?
A: The new content changes the tree hash and therefore the commit hash. Each child names its parent by hash, so the change cascades forward.
Extra: A rewritten child is a new commit, even if its own file changes are the same.

---

Q: [CI/CD Compromise / Commit identity] A commit's author line shows a trusted maintainer. Why is this not proof they wrote it?
A: The author field is typed text chosen by whoever creates the commit.
Extra: A commit hash fixes what the field says, not whether it is true. Identity needs verification, such as a checked signature.

---

Q: [CI/CD Compromise / Stale approval] A reviewer approves a fork pull request, then the contributor pushes again. What setup lets unreviewed code merge?
A: Branch protection that keeps the old approval valid after new commits.
Extra: A push to the fork branch updates the open pull request, so what was reviewed and what merges can differ.

---

Q: [CI/CD Compromise / Merge vs execution] Why can a malicious pull request cause harm even if it is never merged?
A: A pipeline or person may run the proposed files, which executes the contributor's code.
Extra: Merge and execution have separate gates, so branch protection alone does not control what runs.

---

Q: [CI/CD Compromise / `needs:`] Job B declares `needs: A`. Can B read a file that A wrote to disk, assuming GitHub-hosted runners?
A: No. `needs:` sets ordering and dependency, but does not move files.
Extra: Each job gets a fresh VM, so data must be passed explicitly, for example as an artifact or a job output.

---

Q: [CI/CD Compromise / Step state] One step runs `export MODE=release`. Why does the next `run:` step in the same job not see `MODE`?
A: A plain `export` changes only that step's shell process.
Extra: Files do persist between steps in the job, including `$GITHUB_ENV`, which can set variables for later steps.

---

Q: [CI/CD Compromise / Isolation boundary] Which is the isolation boundary on a GitHub-hosted runner, the step or the job?
A: The job.
Extra: Steps share a machine, so a hostile earlier step can alter files or tools that a later step uses.

---

Q: [CI/CD Compromise / Reading `uses:`] You review an action's main entry script and find it clean. Why is the review of that `uses:` line still incomplete?
A: `action.yml` can declare other code, such as a `post` script or inner steps.
Extra: A visible workflow line can also lead to further scripts, actions, and downloads.

---

Q: [CI/CD Compromise / Automatic token] No step in a job mentions the repository token. Can a malicious dependency in that job still be a token risk?
A: Yes. The token is created for the job and should be treated as reachable by code running in it.
Extra: What the attacker gains depends on the job's permissions, not on whether your script names the token.

---

Q: [CI/CD Compromise / `permissions:`] A job's permissions block names only `issues: write`. What happens to its unlisted `contents` permission?
A: It becomes `none`.
Extra: Naming any permission turns off unlisted ones, apart from the basic metadata read access GitHub always grants.

---

Q: [CI/CD Compromise / Token vs secrets] A job has `permissions: {}` but references a stored cloud key. What does the empty block do to that key's authority?
A: Nothing. The block limits only the automatic repository token.
Extra: A stored secret's authority is set where that credential was issued.

---

Q: [CI/CD Compromise / Secret scope] A secret is passed as an environment variable to one step only. Why should you still assume other steps in the job can reach it?
A: The runner has received the secret, and steps in a job are not isolated from one another.
Extra: Environment variables are a delivery method, not a security boundary.

---

Q: [CI/CD Compromise / Masking] What is the difference between what log masking does and what it fails to do?
A: It reduces accidental exposure in logs, but does not stop deliberate exfiltration.
Extra: Hostile code can transform the value or send it somewhere other than the log.

---

Q: [CI/CD Compromise / Token escalation] A hostile step has `contents: write` and `main` is unprotected. How can this reach secrets the current job never received?
A: It can alter code on `main` that a later, more privileged job runs.
Extra: The later job hands its secrets to the altered code, so write access now becomes secret access later.

---

Q: [CI/CD Compromise / Privileged triggers] How does a fork's `pull_request` run differ in trust from a `pull_request_target` run?
A: The fork `pull_request` run normally has restricted authority, while `pull_request_target` runs with the base repository's authority although outsiders can trigger it.
Extra: Repository settings can widen the restricted case, especially in private repositories.

---

Q: [CI/CD Compromise / Trusted workflow file] A privileged workflow comes from the base branch but runs `npm install` on a fork checkout. Why is it unsafe?
A: Installation can execute contributor-controlled scripts and configuration with the job's authority.
Extra: A trusted workflow file does not make the files it operates on trusted.

---

Q: [CI/CD Compromise / Contributor checkout] A privileged job avoids `actions/checkout` and fetches the pull request with `gh pr checkout`, then builds it. Is the risk removed?
A: No. Fork content has still arrived and is being executed with base authority.
Extra: Guardrails on one checkout route do not cover every route, including `git` and `gh`.

---

Q: [CI/CD Compromise / Job split] You must test fork code and also perform a privileged action. How should authority be divided?
A: The testing job runs contributor code with no keys. The privileged job holds the keys and runs no contributor code.
Extra: The split fails if the privileged job later executes something the testing job produced.

---

Q: [CI/CD Compromise / Script injection] Why can a pull request title placed in `run:` through `${{ }}` execute commands?
A: The expression is substituted into the script text before the shell reads it, so the title can be parsed as code.
Extra: No checkout of outsider code is needed, because the text field itself carries the payload.

---

Q: [CI/CD Compromise / Injection fix] A step runs `echo "${{ github.event.issue.title }}"`. How should the title reach the shell safely?
A: Assign the expression to `TITLE` under `env:`, then use `"$TITLE"` in the script.
Extra: Quotes around `${{ }}` do not help, because the pasted text can close them.

---

Q: [CI/CD Compromise / Injection boundary] An outsider's title is stored in `env.TITLE`. Why is using `${{ env.TITLE }}` inside `run:` still unsafe?
A: `${{ }}` pastes the value back into the script before execution. Use `"$TITLE"` instead.
Extra: The same rule covers JavaScript script blocks, where the value should be read from `process.env`.

---

Q: [CI/CD Compromise / Mutable references] Why can an action referenced by tag run different code tomorrow with no commit in your repository?
A: The publisher, or an attacker controlling the action's repository, can move the tag.
Extra: A full commit hash freezes the action's own files.

---

Q: [CI/CD Compromise / Transitive code] An action is pinned to a full commit hash, but it downloads a `latest` tool at runtime. What remains exposed?
A: The downloaded tool can change and run with whatever the job exposes.
Extra: Pinning a parent does not freeze its children, and `actions.lock` does not cover arbitrary downloads.

---

Q: [CI/CD Compromise / Lockfile integrity] What protection does a lockfile hash add beyond an exact version number?
A: It checks that the content received matches the content that was locked.
Extra: A matching hash shows sameness, not safety, since malicious code can be locked too.

---

Q: [CI/CD Compromise / Cache trust] A release job restores a cache by its expected name. Why does the name not establish that the content is safe?
A: A name selects the cache but does not verify what is in it or who influenced it.
Extra: A lower-trust writer plus privileged use creates a path to privileged compromise.

---

Q: [CI/CD Compromise / Cache vs token] A low-trust job has a read-only repository token. Why does that not show it cannot poison a cache?
A: Cache access is controlled separately from repository token permissions.
Extra: Check which runs can write each cache that a privileged job reads.

---

Q: [CI/CD Compromise / Artifacts] Your own pipeline produced an artifact. What determines how far a privileged job should trust it?
A: The trust level of everything that could steer its producer.
Extra: If the producer ran outsider code, treat the artifact as outsider-controlled data.

---

Q: [CI/CD Compromise / Self-hosted runners] Why is a persistent self-hosted runner riskier for untrusted jobs than a fresh hosted VM?
A: State or processes left by one job can affect later jobs on the same machine.
Extra: A fresh VM removes this route, but caches and artifacts can still carry data onto it.

---

Q: [CI/CD Compromise / Digest checks] A downloaded artifact matches the digest recorded by the build job. What has this not proved if the build was compromised?
A: That the artifact is safe. The match shows only that it did not change during the handoff.
Extra: A check helps against a writer only when that writer cannot control the check or its reference value.

---

Q: [CI/CD Compromise / Environments] A deploy job has `environment: production`. Why is that line alone not evidence of a protected secret?
A: The environment may have no protection rules, or the secret may not be stored in that environment.
Extra: Verify both the gate and where the secret lives.

---

Q: [CI/CD Compromise / Editable controls] When reviewing a safety check written in a repository file, what must you ask about the attacker?
A: Whether the attacker can edit or bypass that check in the same run.
Extra: A control the attacker can rewrite does not constrain them.

---

Q: [CI/CD Compromise / Canary testing] A canary probe through an untrusted route reports no leak. What must be shown before this counts as evidence?
A: That the probe can detect a leak when one exists.
Extra: A green run means little if the test could not fail or nothing hostile was tried.
