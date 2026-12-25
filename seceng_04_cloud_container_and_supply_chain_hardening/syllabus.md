## Table of Contents: SecEng 04 — Cloud Container and Supply Chain Hardening

### Pre-Training: The Machine, Its Config Files, and the Security Questions

- Processes, the Kernel, and System Calls
- Users, Groups, and Permission Checks
- The Filesystem Tree and Mounts
- Writing JSON and YAML by Hand
- Addresses, Ports, and API Requests
- Identity, Permission, and Credentials
- Attack Paths and Testable Invariants

### A Container Is a Process: Namespaces and the Shared Kernel

- One Process, Two Views
- Reading Namespace Identifiers
- PID Namespaces and One-Way Visibility
- Mount Namespaces and the Container Root
- Network, IPC, and Hostname Namespaces
- User Namespaces and UID Mapping
- Build Isolation by Hand
- One Kernel: Why a Container Is Not a VM

### Taking Privilege Apart: Capabilities, Seccomp, and Mandatory Access Control

- Capabilities: Root in Pieces
- Decoding a Capability Mask
- The Five Capability Sets
- Gaining Privilege at Program Launch
- Reading a Seccomp Profile
- Writing a Deny-by-Default Profile From a Trace
- Mandatory Access Control Profiles
- Which Layer Said No?

### Breaking Out, and Building Images That Resist

- Tracing a Breakout Path
- Host Mounts and Control Sockets
- Dangerous Capabilities and Shared Host Namespaces
- Privileged Mode: Many Guards Off at Once
- Containerfiles, Layers, and Build Context
- Secrets That Survive in Layers
- Tags Move, Digests Do Not
- Build and Run a Hardened Container

### Orchestrator Manifests: From PodSpec to Cluster Blast Radius

- Reading a PodSpec
- securityContext as Kernel Controls
- Seccomp and Access Profiles in Manifests
- Fields That Reach Into the Node
- Service Accounts and Mounted Tokens
- RBAC as a Permission Graph
- Escalation Inside Ordinary Cluster Permissions
- Admission Control and Pod Security Levels
- Network Policy and the Metadata Endpoint
- Harden a Workload End to End

### IAM Evaluation: A Policy Engine You Run by Hand

- Anatomy of an Authorization Request
- Writing a Policy Statement
- Default Deny, Allow, and Explicit Deny
- Wildcards and Negated Matches
- Conditions and Missing Context
- Identity, Resource, and Trust Policies
- Ceilings That Never Grant
- Full Decision Traces by Hand

### IAM Policy Graphs and Transitive Escalation

- Drawing the Policy Graph
- Role Chains and Reachability
- Edges Through Compute
- Edges That Rewrite the Rules
- Cross-Account Trust and the Confused Deputy
- From Pod and Node to Cloud Role
- No Wildcards, Still Administrator
- Cut Paths and State the Invariant

### CI/CD Workflows: How Pipelines Get Compromised

- Commits, Pull Requests, and Forks
- Anatomy of a Workflow File
- Pipeline Tokens and Secrets
- Privileged Triggers Meet Untrusted Code
- Script Injection Through Event Fields
- Borrowed Code: Actions and Dependencies
- Channels Between Trust Levels
- Harden a Workflow From Blank

### Pipeline Identity and Artifact Provenance

- Signatures and Signed Claims
- Federated Pipeline Identity With OIDC
- Writing OIDC Trust Conditions
- What a Vulnerability Scan Compares
- Clean Scan, Compromised Build
- Signing an Artifact by Digest
- Provenance Attestations
- Verify at Deploy: Closing the Chain

### Frameworks and the Unseen Bundle

- Zero Trust, Named After the Fact
- SLSA as Graded Build Guarantees
- Inventory an Unseen Bundle
- Chaining Paths Across Layers
- Choose the Cuts and Test Them
- Capstone: Trace an Unseen Deployment
- Capstone: Harden and Verify the Bundle
