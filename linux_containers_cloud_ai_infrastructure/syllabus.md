## Table of Contents: Linux, Containers, Cloud & AI Infrastructure

### Pre-training: The Linux, Code, and Network Floor

- A Disposable Linux Lab and the Shell
- One Directory Tree, Users, and Permissions
- Processes, Signals, and Exit Status
- File Descriptors, Pipes, and /proc
- Shell Scripts from a Blank File
- What a Process Consumes: CPU and Memory
- Addresses, Routes, and Listening Sockets
- Names and Requests: DNS, TCP, and HTTP
- Minimal Python from a Blank File
- A Small HTTP Service You Write Yourself
- YAML and JSON by Hand
- Units, Rates, Latency, and Throughput
- Partial Failure, Timeouts, and Safe Retries
- Keeping a Service Running: systemd and the Journal

### Kernel Isolation: Namespaces and cgroups

- A Container Is a Process
- Your First Namespace: Hostnames with unshare
- Mount Namespaces
- Swapping the Root Filesystem
- PID Namespaces and PID 1
- Network Namespaces and veth Pairs
- Bridges, NAT, and Published Ports
- User Namespaces and UID Mapping
- cgroups v2: Grouping and Accounting
- Memory Limits and OOM Kills
- CPU Weights, Quotas, and Throttling

### From Kernel Primitives to Production Images

- Capabilities and System Call Filters
- overlayfs: Layers and Copy-on-Write
- Build a Container by Hand
- What docker run Actually Does
- Your First Dockerfile from Blank
- Build Cache and Multi-Stage Builds
- Signals and Graceful Shutdown
- Configuration, Volumes, and Container Networks
- Hardening a Production Image

### Kubernetes Core: Desired State and Scheduling

- Reconciliation: Write a Tiny Control Loop
- Control Plane and Node Components
- Quorum: Why etcd Needs a Majority
- Pods, Deployments, and Labels
- Requests, Limits, and QoS Classes
- How the Scheduler Picks a Node
- Steering Placement

### Kubernetes Networking and Day-2 Operations

- The Pod Network Model
- Services and Cluster DNS
- Traffic from Outside: Load Balancers, Gateways, and TLS
- Network Policies
- Readiness, Liveness, and Startup Probes
- Rollouts, Rollbacks, and Graceful Termination
- Configuration, Secrets, and Permissions
- State: Persistent Volumes and StatefulSets
- Diagnosing a Broken Workload
- Node Failure, Drains, and Disruption Budgets

### Cloud Primitives and Terraform

- Cloud Building Blocks
- Cloud Identity and Access
- Declaring Infrastructure with Terraform
- State, Drift, and Reading a Plan
- Shared State, Locking, and Secrets
- Variables, Modules, and Environments
- Provisioning a Cluster with Node Pools

### Observability and SLOs with Prometheus

- Instrumenting Your Service
- PromQL: Rates and Aggregation
- Percentiles and Histograms
- Observing a Cluster
- Golden Signals, Logs, and Traces
- SLIs, SLOs, and Error Budgets
- Alerting on Burn Rate
- Incident Response and Recovery

### GPUs and Model-Serving Mechanics

- What a GPU Is Good At
- Inside an Inference Request
- Fitting a Model in GPU Memory
- Batching, Latency, and Throughput
- Queues, Concurrency, and Capacity
- GPUs in Containers and Kubernetes
- Packaging a Model Server and Its Cold Start

### Reliable GPU Serving: SLOs, Scaling, and Recovery

- SLOs for Model Serving
- Telemetry for GPU Serving
- Routing Requests Across Replicas
- Autoscaling, Warm Capacity, and Cost
- Failure Modes and Detection
- Recovery and Graceful Degradation
- Releasing New Models Safely
- Capstone: Design, Defend, and Break It
