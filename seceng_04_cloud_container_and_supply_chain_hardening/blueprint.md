# Course Blueprint: SecEng 04 — Cloud Container and Supply Chain Hardening

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen cloud deployment bundle (containerfiles, orchestrator manifests, IAM policy documents, and CI/CD workflow YAML), trace end-to-end container-breakout, IAM privilege-escalation, and build-pipeline compromise paths, and produce hardened least-privilege configurations with verifiable isolation invariants unaided, without vendor security-posture scanners.
- **Assumed Prerequisites:** Creating, editing, and saving plain-text files, Reading technical English, Basic whole-number arithmetic, Everyday reasoning with and, or, not
- **Detected Pre-Training Gaps:** Processes, the kernel, and system calls, Linux users, groups, and file permission checks, Filesystem paths and mounts, Reading and writing JSON and YAML, IP addresses, ports, and API requests, Authentication, authorization, credentials, and least privilege, Attack paths and testable security invariants

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Processes, the Kernel, and System Calls"]
    ch00_it02["ch00.it02: Users, Groups, and Permission Checks"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: The Filesystem Tree and Mounts"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Writing JSON and YAML by Hand"]
    ch00_it05["ch00.it05: Addresses, Ports, and API Requests"]
    ch00_it01 --> ch00_it05
    ch00_it06["ch00.it06: Identity, Permission, and Credentials"]
    ch00_it02 --> ch00_it06
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: Attack Paths and Testable Invariants"]
    ch00_it03 --> ch00_it07
    ch00_it06 --> ch00_it07
    ch01_it01["ch01.it01: One Process, Two Views"]
    ch00_it01 --> ch01_it01
    ch00_it03 --> ch01_it01
    ch01_it02["ch01.it02: Reading Namespace Identifiers"]
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: PID Namespaces and One-Way Visibility"]
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Mount Namespaces and the Container Root"]
    ch00_it03 --> ch01_it04
    ch01_it02 --> ch01_it04
    ch01_it05["ch01.it05: Network, IPC, and Hostname Namespaces"]
    ch00_it05 --> ch01_it05
    ch01_it02 --> ch01_it05
    ch01_it06["ch01.it06: User Namespaces and UID Mapping"]
    ch00_it02 --> ch01_it06
    ch01_it02 --> ch01_it06
    ch01_it07["ch01.it07: Build Isolation by Hand"]
    ch00_it07 --> ch01_it07
    ch01_it03 --> ch01_it07
    ch01_it04 --> ch01_it07
    ch01_it05 --> ch01_it07
    ch01_it06 --> ch01_it07
    ch01_it08["ch01.it08: One Kernel: Why a Container Is Not a VM"]
    ch01_it07 --> ch01_it08
    ch02_it01["ch02.it01: Capabilities: Root in Pieces"]
    ch00_it02 --> ch02_it01
    ch01_it01 --> ch02_it01
    ch02_it02["ch02.it02: Decoding a Capability Mask"]
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: The Five Capability Sets"]
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Gaining Privilege at Program Launch"]
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: Reading a Seccomp Profile"]
    ch00_it01 --> ch02_it05
    ch00_it04 --> ch02_it05
    ch02_it06["ch02.it06: Writing a Deny-by-Default Profile From a Trace"]
    ch00_it07 --> ch02_it06
    ch02_it05 --> ch02_it06
    ch02_it07["ch02.it07: Mandatory Access Control Profiles"]
    ch00_it03 --> ch02_it07
    ch02_it01 --> ch02_it07
    ch02_it08["ch02.it08: Which Layer Said No?"]
    ch02_it04 --> ch02_it08
    ch02_it06 --> ch02_it08
    ch02_it07 --> ch02_it08
    ch03_it01["ch03.it01: Tracing a Breakout Path"]
    ch00_it07 --> ch03_it01
    ch01_it08 --> ch03_it01
    ch02_it08 --> ch03_it01
    ch03_it02["ch03.it02: Host Mounts and Control Sockets"]
    ch01_it04 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Dangerous Capabilities and Shared Host Namespaces"]
    ch01_it03 --> ch03_it03
    ch01_it05 --> ch03_it03
    ch02_it03 --> ch03_it03
    ch03_it01 --> ch03_it03
    ch03_it04["ch03.it04: Privileged Mode: Many Guards Off at Once"]
    ch02_it05 --> ch03_it04
    ch02_it07 --> ch03_it04
    ch03_it02 --> ch03_it04
    ch03_it03 --> ch03_it04
    ch03_it05["ch03.it05: Containerfiles, Layers, and Build Context"]
    ch00_it02 --> ch03_it05
    ch00_it04 --> ch03_it05
    ch01_it01 --> ch03_it05
    ch03_it06["ch03.it06: Secrets That Survive in Layers"]
    ch00_it06 --> ch03_it06
    ch03_it05 --> ch03_it06
    ch03_it07["ch03.it07: Tags Move, Digests Do Not"]
    ch03_it05 --> ch03_it07
    ch03_it08["ch03.it08: Build and Run a Hardened Container"]
    ch02_it04 --> ch03_it08
    ch02_it06 --> ch03_it08
    ch03_it04 --> ch03_it08
    ch03_it06 --> ch03_it08
    ch03_it07 --> ch03_it08
    ch04_it01["ch04.it01: Reading a PodSpec"]
    ch00_it04 --> ch04_it01
    ch00_it05 --> ch04_it01
    ch01_it01 --> ch04_it01
    ch04_it02["ch04.it02: securityContext as Kernel Controls"]
    ch01_it06 --> ch04_it02
    ch02_it04 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Seccomp and Access Profiles in Manifests"]
    ch02_it06 --> ch04_it03
    ch02_it07 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Fields That Reach Into the Node"]
    ch03_it02 --> ch04_it04
    ch03_it03 --> ch04_it04
    ch03_it04 --> ch04_it04
    ch04_it02 --> ch04_it04
    ch04_it05["ch04.it05: Service Accounts and Mounted Tokens"]
    ch00_it06 --> ch04_it05
    ch04_it01 --> ch04_it05
    ch04_it06["ch04.it06: RBAC as a Permission Graph"]
    ch04_it05 --> ch04_it06
    ch04_it07["ch04.it07: Escalation Inside Ordinary Cluster Permissions"]
    ch03_it01 --> ch04_it07
    ch04_it04 --> ch04_it07
    ch04_it06 --> ch04_it07
    ch04_it08["ch04.it08: Admission Control and Pod Security Levels"]
    ch04_it03 --> ch04_it08
    ch04_it04 --> ch04_it08
    ch04_it09["ch04.it09: Network Policy and the Metadata Endpoint"]
    ch00_it06 --> ch04_it09
    ch04_it01 --> ch04_it09
    ch04_it10["ch04.it10: Harden a Workload End to End"]
    ch03_it08 --> ch04_it10
    ch04_it07 --> ch04_it10
    ch04_it08 --> ch04_it10
    ch04_it09 --> ch04_it10
    ch05_it01["ch05.it01: Anatomy of an Authorization Request"]
    ch00_it05 --> ch05_it01
    ch00_it06 --> ch05_it01
    ch05_it02["ch05.it02: Writing a Policy Statement"]
    ch00_it04 --> ch05_it02
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Default Deny, Allow, and Explicit Deny"]
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Wildcards and Negated Matches"]
    ch05_it03 --> ch05_it04
    ch05_it05["ch05.it05: Conditions and Missing Context"]
    ch05_it03 --> ch05_it05
    ch05_it06["ch05.it06: Identity, Resource, and Trust Policies"]
    ch05_it04 --> ch05_it06
    ch05_it05 --> ch05_it06
    ch05_it07["ch05.it07: Ceilings That Never Grant"]
    ch05_it06 --> ch05_it07
    ch05_it08["ch05.it08: Full Decision Traces by Hand"]
    ch00_it07 --> ch05_it08
    ch05_it07 --> ch05_it08
    ch06_it01["ch06.it01: Drawing the Policy Graph"]
    ch05_it08 --> ch06_it01
    ch06_it02["ch06.it02: Role Chains and Reachability"]
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Edges Through Compute"]
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Edges That Rewrite the Rules"]
    ch06_it02 --> ch06_it04
    ch06_it05["ch06.it05: Cross-Account Trust and the Confused Deputy"]
    ch05_it05 --> ch06_it05
    ch06_it02 --> ch06_it05
    ch06_it06["ch06.it06: From Pod and Node to Cloud Role"]
    ch04_it05 --> ch06_it06
    ch04_it09 --> ch06_it06
    ch06_it02 --> ch06_it06
    ch06_it07["ch06.it07: No Wildcards, Still Administrator"]
    ch06_it03 --> ch06_it07
    ch06_it04 --> ch06_it07
    ch06_it08["ch06.it08: Cut Paths and State the Invariant"]
    ch06_it05 --> ch06_it08
    ch06_it06 --> ch06_it08
    ch06_it07 --> ch06_it08
    ch07_it01["ch07.it01: Commits, Pull Requests, and Forks"]
    ch00_it06 --> ch07_it01
    ch03_it07 --> ch07_it01
    ch07_it02["ch07.it02: Anatomy of a Workflow File"]
    ch00_it04 --> ch07_it02
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Pipeline Tokens and Secrets"]
    ch00_it06 --> ch07_it03
    ch07_it02 --> ch07_it03
    ch07_it04["ch07.it04: Privileged Triggers Meet Untrusted Code"]
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: Script Injection Through Event Fields"]
    ch07_it03 --> ch07_it05
    ch07_it06["ch07.it06: Borrowed Code: Actions and Dependencies"]
    ch03_it07 --> ch07_it06
    ch07_it02 --> ch07_it06
    ch07_it07["ch07.it07: Channels Between Trust Levels"]
    ch07_it04 --> ch07_it07
    ch07_it06 --> ch07_it07
    ch07_it08["ch07.it08: Harden a Workflow From Blank"]
    ch07_it05 --> ch07_it08
    ch07_it07 --> ch07_it08
    ch08_it01["ch08.it01: Signatures and Signed Claims"]
    ch00_it06 --> ch08_it01
    ch03_it07 --> ch08_it01
    ch08_it02["ch08.it02: Federated Pipeline Identity With OIDC"]
    ch05_it06 --> ch08_it02
    ch07_it03 --> ch08_it02
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Writing OIDC Trust Conditions"]
    ch06_it05 --> ch08_it03
    ch07_it04 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: What a Vulnerability Scan Compares"]
    ch03_it05 --> ch08_it04
    ch07_it06 --> ch08_it04
    ch08_it05["ch08.it05: Clean Scan, Compromised Build"]
    ch07_it07 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch08_it06["ch08.it06: Signing an Artifact by Digest"]
    ch08_it03 --> ch08_it06
    ch08_it07["ch08.it07: Provenance Attestations"]
    ch08_it05 --> ch08_it07
    ch08_it06 --> ch08_it07
    ch08_it08["ch08.it08: Verify at Deploy: Closing the Chain"]
    ch04_it08 --> ch08_it08
    ch08_it07 --> ch08_it08
    ch09_it01["ch09.it01: Zero Trust, Named After the Fact"]
    ch04_it09 --> ch09_it01
    ch06_it08 --> ch09_it01
    ch08_it08 --> ch09_it01
    ch09_it02["ch09.it02: SLSA as Graded Build Guarantees"]
    ch08_it08 --> ch09_it02
    ch09_it03["ch09.it03: Inventory an Unseen Bundle"]
    ch04_it10 --> ch09_it03
    ch06_it08 --> ch09_it03
    ch07_it08 --> ch09_it03
    ch08_it08 --> ch09_it03
    ch09_it04["ch09.it04: Chaining Paths Across Layers"]
    ch09_it03 --> ch09_it04
    ch09_it05["ch09.it05: Choose the Cuts and Test Them"]
    ch09_it01 --> ch09_it05
    ch09_it04 --> ch09_it05
    ch09_it06["ch09.it06: Capstone: Trace an Unseen Deployment"]
    ch09_it02 --> ch09_it06
    ch09_it05 --> ch09_it06
    ch09_it07["ch09.it07: Capstone: Harden and Verify the Bundle"]
    ch09_it06 --> ch09_it07
```

## Chapter 0: Pre-Training: The Machine, Its Config Files, and the Security Questions *(Pre-Training)*

Builds from zero the process, permission, filesystem, config, network, and identity basics that namespaces, capabilities, and policy evaluation rest on, so none is assumed from earlier study.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Processes, the Kernel, and System Calls | `mixed` | Process and process ID, Kernel, System call, Shell commands and the /proc view | Creating, editing, and saving plain-text files | A program touches files and the network directly, with no kernel in between; A program on disk and a running process are the same thing |
| `ch00.it02` | Users, Groups, and Permission Checks | `procedural` | Numeric user and group IDs, Owner, group, and other permission bits, Root (UID 0) | ch00.it01 | The kernel checks usernames rather than numeric IDs; The owner also receives whatever the group and other bits allow |
| `ch00.it03` | The Filesystem Tree and Mounts | `mixed` | Path lookup from the root directory, Mount point and mount table, Read-only mount | ch00.it02 | Every path lives on one disk; Root's file permissions let it write through a read-only mount |
| `ch00.it04` | Writing JSON and YAML by Hand | `procedural` | Key-value map, List, Nesting and indentation | Creating, editing, and saving plain-text files | YAML indentation is only cosmetic; A field under the wrong parent is always rejected by the tool reading it |
| `ch00.it05` | Addresses, Ports, and API Requests | `conceptual` | IP address and port, Client and server, API request and response | ch00.it01 | A service on a private or local address is unreachable to attackers; Only separate computers can send requests to a server |
| `ch00.it06` | Identity, Permission, and Credentials | `conceptual` | Authentication, Authorization, Bearer credential, Least privilege | ch00.it02, ch00.it05 | A stolen token is useless outside the program it was issued to; Proving identity is the same as being allowed |
| `ch00.it07` | Attack Paths and Testable Invariants | `mixed` | Foothold and trust boundary, Attack path as chained preconditions, Invariant paired with a probe that can fail | ch00.it03, ch00.it06 | A control is verified because it appears in a config file; One failed attack attempt shows that no path exists |

## Chapter 1: A Container Is a Process: Namespaces and the Shared Kernel

Host-side and container-side inspect output shows that a container is an ordinary process given restricted views of one shared kernel.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | One Process, Two Views | `conceptual` | Container as an ordinary host process, Image versus running container, Container runtime | ch00.it01, ch00.it03 | A container is a small virtual machine that boots its own operating system; The image and the running container are the same thing |
| `ch01.it02` | Reading Namespace Identifiers | `procedural` | Kernel namespace, Namespace links under /proc/<pid>/ns, Shared versus separate view | ch01.it01 | A container is one single namespace; A container is separated from the host in every namespace type by default |
| `ch01.it03` | PID Namespaces and One-Way Visibility | `conceptual` | Nested PID numbering, One-way visibility, Namespace init (PID 1) | ch01.it02 | Parent and child namespaces see each other equally; PID 1 in a container is the host's init process |
| `ch01.it04` | Mount Namespaces and the Container Root | `mixed` | Private mount table, Root filesystem switch, Bind mount | ch00.it03, ch01.it02 | A new mount namespace starts out empty; Writes through a bind mount stay inside the container |
| `ch01.it05` | Network, IPC, and Hostname Namespaces | `conceptual` | Network namespace, Inter-process communication (IPC) namespace, Hostname (UTS) namespace | ch00.it05, ch01.it02 | A private network namespace means no network access; localhost inside a container means the host machine |
| `ch01.it06` | User Namespaces and UID Mapping | `mixed` | User namespace, UID map range, Privilege relative to a namespace | ch00.it02, ch01.it02 | Root inside a container is automatically unprivileged on the host; A user namespace makes running as root inside entirely risk-free |
| `ch01.it07` | Build Isolation by Hand | `procedural` | Creating namespaces with unshare, Mounting a fresh /proc, Control group (cgroup) resource limit | ch00.it07, ch01.it03, ch01.it04, ch01.it05, ch01.it06 | A new PID namespace alone makes ps show only its own processes; Resource limits hide other processes and files from a container |
| `ch01.it08` | One Kernel: Why a Container Is Not a VM | `conceptual` | Shared-kernel attack surface, Virtual machine with its own guest kernel, Sandboxed runtime | ch01.it07 | Containers provide VM-grade kernel isolation; With every namespace in place, a kernel vulnerability stays inside the container |

## Chapter 2: Taking Privilege Apart: Capabilities, Seccomp, and Mandatory Access Control

Root is decomposed into capabilities, system calls, and access profiles, each read from real output and then constrained by the learner.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Capabilities: Root in Pieces | `conceptual` | Linux capability, Capability check on a privileged operation, Dropping and adding capabilities | ch00.it02, ch01.it01 | A non-root process can never hold a capability; UID 0 always holds every capability |
| `ch02.it02` | Decoding a Capability Mask | `procedural` | Hexadecimal digit as four bits, Bit position as capability number, Capability lines in process status | ch02.it01, Basic whole-number arithmetic | The hex value counts how many capabilities are held; Bit positions are numbered from the left |
| `ch02.it03` | The Five Capability Sets | `conceptual` | Permitted set, Effective set, Bounding set, Inheritable and ambient sets | ch02.it02 | Only the effective set matters for risk; Lowering a capability from the effective set removes it permanently |
| `ch02.it04` | Gaining Privilege at Program Launch | `mixed` | Set-user-ID root binary, File capabilities, no_new_privs flag | ch02.it03 | Running as non-root guarantees there is no way back to root; no_new_privs strips privileges the process already holds |
| `ch02.it05` | Reading a Seccomp Profile | `mixed` | System-call filter (seccomp), Default action, Per-call rule, Argument condition | ch00.it01, ch00.it04 | Seccomp can restrict which file paths a program opens; A call the filter allows is thereby guaranteed to be permitted |
| `ch02.it06` | Writing a Deny-by-Default Profile From a Trace | `procedural` | System-call tracing, Allowlist construction, Code-path coverage gap | ch00.it07, ch02.it05 | One successful run reveals every call a program needs; Blocking known dangerous calls is equivalent to allowing only needed ones |
| `ch02.it07` | Mandatory Access Control Profiles | `conceptual` | Linux Security Module policy, Path-based and label-based rules, Denial audit log | ch00.it03, ch02.it01 | A file's owner can relax a mandatory policy; A mandatory access profile replaces capability and permission checks |
| `ch02.it08` | Which Layer Said No? | `mixed` | Layered refusal: every check must pass, Error code as a partial clue, Isolation boundary inventory | ch02.it04, ch02.it06, ch02.it07 | 'Operation not permitted' identifies which control blocked the call; Loosening one layer is safe because the other layers are redundant |

## Chapter 3: Breaking Out, and Building Images That Resist

Each breakout path is traced from a concrete setting to host control, then severed by images and run settings the learner writes.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Tracing a Breakout Path | `procedural` | Precondition-action-gain notation, Evidence for each step, Cut point | ch00.it07, ch01.it08, ch02.it08 | Breakout always requires a software vulnerability; Removing a tool the attacker might use removes the path |
| `ch03.it02` | Host Mounts and Control Sockets | `conceptual` | Writable host path, Sensitive host locations, Runtime control socket | ch01.it04, ch03.it01 | Mounting the runtime socket read-only stops requests to its API; A read-only host mount is harmless |
| `ch03.it03` | Dangerous Capabilities and Shared Host Namespaces | `conceptual` | Administration and kernel-module capabilities, Process tracing across shared host PIDs, Capability-namespace combination | ch01.it03, ch01.it05, ch02.it03, ch03.it01 | Each setting can be judged on its own; Adding one capability is always a small, contained change |
| `ch03.it04` | Privileged Mode: Many Guards Off at Once | `mixed` | Privileged container, Host device access, Writable kernel interface | ch02.it05, ch02.it07, ch03.it02, ch03.it03 | Privileged only means running as root; Default seccomp and access profiles still confine a privileged container |
| `ch03.it05` | Containerfiles, Layers, and Build Context | `procedural` | Build instruction, Image layer, Build context, Runtime user instruction (USER) | ch00.it02, ch00.it04, ch01.it01 | Copying the whole build context picks up only source code; A container runs as an unprivileged user unless told otherwise |
| `ch03.it06` | Secrets That Survive in Layers | `mixed` | Layer history, Build-argument exposure, Build-time secret mount | ch00.it06, ch03.it05 | Deleting a file in a later instruction removes it from the image; Build arguments are private to the build |
| `ch03.it07` | Tags Move, Digests Do Not | `conceptual` | Cryptographic hash, Content digest, Mutable tag | ch03.it05 | The same tag always names the same image; Pinning a digest shows that the image is safe |
| `ch03.it08` | Build and Run a Hardened Container | `procedural` | Multi-stage build, Minimal non-root runtime image, Runtime restriction flags | ch02.it04, ch02.it06, ch03.it04, ch03.it06, ch03.it07 | A minimal image prevents breakout; A non-root user set in the image cannot be overridden at run time |

## Chapter 4: Orchestrator Manifests: From PodSpec to Cluster Blast Radius

Manifests are read as kernel settings, identities, and network reach, then hardened and enforced at admission.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Reading a PodSpec | `conceptual` | Cluster, node, and pod, Declarative manifest, Cluster API server, Cluster namespace, distinct from kernel namespaces | ch00.it04, ch00.it05, ch01.it01 | A cluster namespace isolates workloads the way kernel namespaces do; A pod and a container are the same thing |
| `ch04.it02` | securityContext as Kernel Controls | `mixed` | Pod-level and container-level securityContext, Non-root and UID fields, Capability and privilege-escalation fields, Read-only root filesystem field | ch01.it06, ch02.it04, ch04.it01 | runAsNonRoot converts a root image into a non-root one; allowPrivilegeEscalation: false drops all capabilities |
| `ch04.it03` | Seccomp and Access Profiles in Manifests | `mixed` | Runtime default profile, Node-local custom profile, Behavior when the profile field is absent | ch02.it06, ch02.it07, ch04.it02 | Every pod gets a default seccomp profile without any configuration; A custom profile named in a manifest is copied to nodes automatically |
| `ch04.it04` | Fields That Reach Into the Node | `conceptual` | hostPath volume, Host PID, network, and IPC flags, Privileged field | ch03.it02, ch03.it03, ch03.it04, ch04.it02 | Pod boundaries still hold when a host namespace is shared; A non-root pod can safely mount any host path |
| `ch04.it05` | Service Accounts and Mounted Tokens | `mixed` | Service account identity, Token file inside the pod, Token automount setting | ch00.it06, ch04.it01 | A pod with no service account listed has no identity; Only software written to call the cluster API can use the token |
| `ch04.it06` | RBAC as a Permission Graph | `procedural` | Role and ClusterRole, Binding and its scope, Verb-resource rule | ch04.it05 | One RBAC rule can deny what another binding grants; A ClusterRole always grants access across the whole cluster |
| `ch04.it07` | Escalation Inside Ordinary Cluster Permissions | `conceptual` | Workload creation as indirect access, Secret reading as credential theft, Bind, escalate, and impersonate verbs | ch03.it01, ch04.it04, ch04.it06 | A role without wildcards cannot lead to escalation; Permission to create pods only lets you run code with your own rights |
| `ch04.it08` | Admission Control and Pod Security Levels | `mixed` | Admission check before an object is stored, Privileged, baseline, and restricted levels, Policy rule as a true-or-false test on a manifest | ch04.it03, ch04.it04 | Tightening admission repairs workloads already running; The restricted level also vets RBAC and image origin |
| `ch04.it09` | Network Policy and the Metadata Endpoint | `mixed` | Default-deny network policy, Explicit ingress and egress allows, Instance metadata endpoint | ch00.it06, ch04.it01 | Pods are isolated from each other by default; Creating a network policy guarantees that something enforces it |
| `ch04.it10` | Harden a Workload End to End | `procedural` | Least-privilege manifest set, Permission query for a given identity, In-pod negative probe | ch03.it08, ch04.it07, ch04.it08, ch04.it09 | A manifest that applies cleanly is hardened; Confirming the app still works verifies the hardening |

## Chapter 5: IAM Evaluation: A Policy Engine You Run by Hand

A vendor-neutral evaluator is assembled one request at a time from JSON statements until every allow or deny can be derived by hand.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Anatomy of an Authorization Request | `conceptual` | Cloud provider API, Principal, Action and resource, Request context | ch00.it05, ch00.it06 | Permissions attach to a console or tool rather than to API requests; The machine making a call and the principal are the same thing |
| `ch05.it02` | Writing a Policy Statement | `procedural` | Policy statement, Effect field, Action and resource lists | ch00.it04, ch05.it01 | A policy describes a person rather than a set of matching requests; Every action can be narrowed to a specific resource |
| `ch05.it03` | Default Deny, Allow, and Explicit Deny | `conceptual` | Implicit deny, Explicit allow, Explicit deny precedence | ch05.it02 | The last or most specific statement wins; A request with no matching deny is allowed |
| `ch05.it04` | Wildcards and Negated Matches | `procedural` | Pattern matching on names, Negated element (NotAction style), Match-set drift as services add actions | ch05.it03 | An allow-everything-except statement denies the excluded actions; A wildcard covers only the actions that existed when it was written |
| `ch05.it05` | Conditions and Missing Context | `mixed` | Condition operator, Context key, Behavior when a key is absent | ch05.it03 | A condition on one allow also restricts the other allows; A condition on a missing key is simply ignored |
| `ch05.it06` | Identity, Resource, and Trust Policies | `conceptual` | Identity-attached policy, Resource-attached policy, Role trust policy, Temporary role session | ch05.it04, ch05.it05 | A principal's own policies reveal everything it can access; Permission to assume a role works even if the role does not trust the caller |
| `ch05.it07` | Ceilings That Never Grant | `mixed` | Permission boundary, Organization guardrail, Session restriction, Effective set: grants within ceilings, minus denies | ch05.it06 | A boundary or organization policy that lists an action grants it; Each ceiling limits every grant path identically on every provider |
| `ch05.it08` | Full Decision Traces by Hand | `procedural` | Ordered evaluation checklist, Decision test table, Expected-deny case | ch00.it07, ch05.it07 | A policy is correct once the intended action succeeds; A policy's name tells you what it permits |

## Chapter 6: IAM Policy Graphs and Transitive Escalation

Individual decisions become a reachability graph showing how narrow-looking grants compose into administrator access and where to cut them.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Drawing the Policy Graph | `procedural` | Identity and resource nodes, Can-become edge, Can-control edge | ch05.it08 | A principal's risk equals its directly listed permissions; Access follows the organization chart rather than the documents |
| `ch06.it02` | Role Chains and Reachability | `procedural` | Transitive reachability, Worklist search, High-value target nodes | ch06.it01 | A role two hops away is out of reach; Finding one path completes the search |
| `ch06.it03` | Edges Through Compute | `conceptual` | Passing a role to a service, Launching compute that runs as that role, Replacing code that already runs as a role | ch06.it02 | A role's trust policy must name you before you can wield its permissions; Deployment permissions are harmless operational access |
| `ch06.it04` | Edges That Rewrite the Rules | `conceptual` | Policy creation, versioning, or attachment, Trust policy modification, Credential creation for another principal | ch06.it02 | Write access limited to one named policy is always safe; Creating a credential for another user gives no new power |
| `ch06.it05` | Cross-Account Trust and the Confused Deputy | `conceptual` | External principal trust, Confused deputy, Caller-binding condition | ch05.it05, ch06.it02 | Trusting a vendor's account admits only the vendor's intended use; A hard-to-guess role name is access control |
| `ch06.it06` | From Pod and Node to Cloud Role | `mixed` | Node instance role, Credentials served by the metadata endpoint, Per-workload cloud identity mapping | ch04.it05, ch04.it09, ch06.it02 | Cluster RBAC limits what stolen cloud credentials can do; A pod can use only the cloud permissions assigned to it |
| `ch06.it07` | No Wildcards, Still Administrator | `conceptual` | Composite escalation, Harmful permission combination, Conditional edge | ch06.it03, ch06.it04 | Removing wildcards eliminates transitive escalation; Reviewing permissions one at a time is enough |
| `ch06.it08` | Cut Paths and State the Invariant | `procedural` | Permission set derived from required calls, Edge cut by scoping or guardrail, Non-reachability invariant | ch06.it05, ch06.it06, ch06.it07 | One explicit deny on the final action closes every route; Least privilege means deleting permissions until something breaks |

## Chapter 7: CI/CD Workflows: How Pipelines Get Compromised

GitHub-style workflow files are read as programs that can mix untrusted input, borrowed code, and credentials, which hardening must keep apart.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Commits, Pull Requests, and Forks | `conceptual` | Commit and commit hash, Branch and branch protection, Pull request from a fork | ch00.it06, ch03.it07 | Only people with write access can put code in front of the pipeline; Nothing from a contribution can run until it is merged |
| `ch07.it02` | Anatomy of a Workflow File | `procedural` | Event trigger, Job and step, Runner, Reusable action | ch00.it04, ch07.it01 | All jobs share one filesystem and environment; A workflow runs only the commands visibly written in it |
| `ch07.it03` | Pipeline Tokens and Secrets | `mixed` | Automatic repository token, Permissions block, Secrets passed as environment variables | ch00.it06, ch07.it02 | Log masking stops a malicious step from sending a secret elsewhere; A secret given to one step is safe from all other steps in the job |
| `ch07.it04` | Privileged Triggers Meet Untrusted Code | `conceptual` | Restricted pull-request run, Trigger that runs with base-repository authority, Checkout of contributor-controlled code | ch07.it03 | A trusted workflow file means only trusted code executes; Fork pull requests can never reach secrets |
| `ch07.it05` | Script Injection Through Event Fields | `mixed` | Expression substitution before the shell runs, Attacker-controlled event field, Quoted environment-variable pass-through | ch07.it03 | Putting quotes around the substituted expression makes it safe; Titles and branch names are harmless metadata |
| `ch07.it06` | Borrowed Code: Actions and Dependencies | `mixed` | Full commit-hash pinning, Dependency lockfile with hashes, Install-time script, Transitive third-party code | ch03.it07, ch07.it02 | A version tag on a third-party action never moves; Pinning the top-level action fixes everything it fetches |
| `ch07.it07` | Channels Between Trust Levels | `conceptual` | Shared build cache, Artifact handed between jobs, Persistent self-hosted runner | ch07.it04, ch07.it06 | Fresh machines mean nothing carries over between runs; Files produced by our own pipeline are automatically trustworthy |
| `ch07.it08` | Harden a Workflow From Blank | `procedural` | Split of untrusted build and privileged release, Protected deployment environment, Hostile-input test | ch07.it05, ch07.it07 | A manual approval guarantees that what executes was reviewed; A passing pipeline run shows the pipeline is secure |

## Chapter 8: Pipeline Identity and Artifact Provenance

One artifact is followed from source commit to running pod, asking who vouches for each link and what a vulnerability scan cannot see.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Signatures and Signed Claims | `conceptual` | Private and public key pair, Signature verification, Signed claims token | ch00.it06, ch03.it07 | Signing something hides its contents; A valid signature means the content is safe |
| `ch08.it02` | Federated Pipeline Identity With OIDC | `mixed` | Identity provider and issuer, Subject and audience claims, Exchange for short-lived credentials | ch05.it06, ch07.it03, ch08.it01 | Any token signed by the right issuer belongs to our repository; Short-lived credentials cannot do real damage |
| `ch08.it03` | Writing OIDC Trust Conditions | `procedural` | Exact subject match, Audience restriction, Branch or environment binding | ch06.it05, ch07.it04, ch08.it02 | Replacing stored keys with OIDC is secure by default; A trailing wildcard in the subject condition widens access only slightly |
| `ch08.it04` | What a Vulnerability Scan Compares | `conceptual` | Software bill of materials (SBOM), Matching against a known-vulnerability database, Vulnerability identifier (CVE) | ch03.it05, ch07.it06 | Zero reported CVEs means the image has no vulnerabilities; A bill of materials shows where the software came from |
| `ch08.it05` | Clean Scan, Compromised Build | `conceptual` | Payload injected by a build step, Source-to-artifact gap, Dependency substitution | ch07.it07, ch08.it04 | Base-image CVE scanning secures the build supply chain; A clean source repository means a clean artifact |
| `ch08.it06` | Signing an Artifact by Digest | `mixed` | Signature bound to a digest, Expected-signer policy, Keyless signing with a workflow identity | ch08.it03 | Signing a tag protects the image behind it; Any valid signature is good enough to deploy |
| `ch08.it07` | Provenance Attestations | `conceptual` | Provenance statement, Builder identity, Source and build-input references | ch08.it05, ch08.it06 | Provenance written by the build script is as trustworthy as provenance from an isolated builder; Provenance shows the source code is free of flaws |
| `ch08.it08` | Verify at Deploy: Closing the Chain | `procedural` | Admission-time signature and provenance rule, Chain of custody from commit to pod, Fail-closed verification | ch04.it08, ch08.it07 | Verifying inside the pipeline is enough because only the pipeline deploys; Letting deployments through when the verifier is down is a safe default |

## Chapter 9: Frameworks and the Unseen Bundle

Zero-trust and SLSA abstractions are named only after the mechanics are familiar, then every layer is integrated in unaided tracing, hardening, and verification.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch09.it01` | Zero Trust, Named After the Fact | `conceptual` | Explicit verification of every request, Assume breach and limit blast radius, Identity rather than network location as the boundary | ch04.it09, ch06.it08, ch08.it08 | Zero trust is a product you install; Traffic inside a cluster or private network is trustworthy |
| `ch09.it02` | SLSA as Graded Build Guarantees | `factual` | Supply-chain integrity framework, Build level, Threats outside a level's scope | ch08.it08 | A higher level certifies that the code is secure; Producing any provenance reaches the highest level |
| `ch09.it03` | Inventory an Unseen Bundle | `procedural` | Identity and credential inventory, Cross-file trust reference, Translating an unfamiliar dialect into reference terms | ch04.it10, ch06.it08, ch07.it08, ch08.it08 | Each file can be reviewed on its own; Unfamiliar syntax implies an entirely different security model |
| `ch09.it04` | Chaining Paths Across Layers | `procedural` | Unified attack graph, Layer-crossing edge, Path ranking by effort and damage | ch09.it03 | Pipeline, cluster, and cloud findings are separate problems; A chain of individually minor settings is low risk |
| `ch09.it05` | Choose the Cuts and Test Them | `mixed` | Small cut set covering all paths, Second barrier on severe paths, Invariant-to-probe traceability | ch09.it01, ch09.it04 | Fixing the first link of a chain is always sufficient; An added control counts even if it was never tested |
| `ch09.it06` | Capstone: Trace an Unseen Deployment | `procedural` | Unaided end-to-end review procedure, Residual-risk statement | ch09.it02, ch09.it05 | Finding one critical path completes the review; Finding no path shows that none exists |
| `ch09.it07` | Capstone: Harden and Verify the Bundle | `procedural` | Coordinated least-privilege rewrite, Function-preserving change, Verification evidence record | ch09.it06 | Hardening is done when attacks fail, even if the service breaks; Invariants checked once stay true without rechecking |
