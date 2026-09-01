# AI Agent Sandbox Infrastructure: Concrete Implementation Map

This document maps the theoretical requirements for AI coding agent execution environments (Claude Code, Cursor, Codex) to the concrete infrastructure and software stacks utilized by leading sandbox providers in mid-2026.

---

## Section 1: Desktop / Local Sandbox Stack

The local desktop sandbox stack relies heavily on OS-native hypervisors and containerization runtimes to isolate agent execution without requiring significant remote infrastructure.

*   **Process and Execution Isolation:**
    *   **Primitives:** OS-level containerization namespaces, lightweight virtual machines.
    *   **Implementation:** On Linux, **Bubblewrap (bwrap)** (used natively by OpenAI Codex CLI) provides user-namespace containment for shell executions. On macOS, Apple's **Virtualization.framework** (utilized by tools like Cua/Lume, Shuru, and AppSandbox) is the gold standard for creating near-native speed, isolated environments without full hypervisor overhead. Windows utilizes restricted process tokens and **WSL2** (Windows Subsystem for Linux). Alternatively, **Sysbox** is used for running system-level Docker containers with enhanced isolation.
    *   **Tradeoffs:** Bubblewrap is incredibly fast but Linux-only. Virtualization.framework offers excellent isolation but lacks direct GPU passthrough for heavy local LLM inference.
*   **Filesystem State Management:**
    *   **Primitives:** Copy-on-write filesystems and bind mounts.
    *   **Implementation:** Docker's default **overlayfs** is standard for separating base images from agent modifications. For native macOS isolation, **APFS snapshots** and highly restricted read-only bind mounts expose only the working directory to the agent's VM.
*   **Network Access Control:**
    *   **Primitives:** Host-based firewalls, container network bridging.
    *   **Implementation:** Tools often interface programmatically with OS-level firewalls (like **Little Snitch** APIs on macOS, or `netsh`/Windows Defender APIs on Windows). For containerized local agents, **iptables** or **nftables** rules are applied to the Docker bridge to drop unapproved egress traffic.
*   **Context and State Persistence:**
    *   **Implementation:** The agent's control process (e.g., the Cursor IDE or Claude CLI) maintains state in local **SQLite** databases or JSON files. For deeper VM state persistence, the stack leverages OS-native VM snapshot APIs (e.g., macOS `VZVirtualMachine.saveMachineStateToURL()`).
*   **Interrupt and Resume Semantics:**
    *   **Implementation:** Managed via host-level process signaling (e.g., `SIGKILL`, `SIGINT`) orchestrated by Node-PTY or Rust's `std::process::Command` wrappers. If the agent runs amok, the local PTY interface terminates the child process tree.
*   **Concurrency and Conflict Resolution:**
    *   **Primitives:** OS-level file watcher APIs.
    *   **Implementation:** **inotify** (Linux) or **FSEvents** (macOS). The IDE or CLI continuously watches the project tree; if a human modifies a file, it interrupts the agent's state machine, triggering a file re-read.
*   **Error Propagation and Observability:**
    *   **Implementation:** Standard streams (`stdout`/`stderr`) are multiplexed and captured via pseudo-terminals (PTYs). Structured logging libraries (like Pino or Winston in Node.js) format the output and write to local `~/.claude/logs` or `~/.cursor/logs`.
*   **Security and Permission Enforcement:**
    *   **Implementation:** Implemented as a **TUI (Terminal User Interface)** interceptor. Before executing a risky subprocess (e.g., `npm publish`), the local CLI process pauses the execution thread and renders an interactive prompt to the user.
*   **Resource Management:**
    *   **Implementation:** **cgroups v2** (Linux/WSL2) to restrict CPU and RAM per container. For macOS Virtualization.framework, strict memory allocations are defined when instantiating the `VZVirtualMachineConfiguration`.
*   **Reproducibility and Auditability:**
    *   **Implementation:** Automatic, periodic local `git commit` snapshots (often to a hidden `.cursor-agent` branch) and local append-only JSONL event logs.

---

## Section 2: Cloud-Managed Sandbox Stack

Cloud-managed stacks (used by providers like E2B, Modal, Fly.io, CodeSandbox, and Daytona) focus heavily on sub-second cold starts, multi-tenant hardware isolation, and scalable state persistence.

*   **Process and Execution Isolation:**
    *   **Primitives:** MicroVMs and Userspace Kernels.
    *   **Implementation:** **Firecracker microVMs** (used by E2B, Fly.io, CodeSandbox) are the industry standard for hardware-enforced, KVM-backed isolation with minimal attack surfaces. Alternatively, **gVisor** (`runsc`, used by Modal) provides software-level isolation by intercepting system calls via a userspace Sentry process. **Kata Containers** are often used as the runtime layer over Firecracker for Kubernetes integration (e.g., Daytona's secure tier).
*   **Filesystem State Management:**
    *   **Primitives:** Remote block devices, virtual filesystems.
    *   **Implementation:** Replit uses a "Bottomless Storage" approach, combining **Google Cloud Storage (GCS) backed virtual block devices** with **OverlayFS** for fast, revertible scratch layers. Modal uses a custom, lazy-loading filesystem that only fetches files as accessed. Firecracker environments heavily utilize `io_uring` for high-performance I/O and memory ballooning to manage density.
*   **Network Access Control:**
    *   **Primitives:** Network namespaces, VPC peering, eBPF filtering.
    *   **Implementation:** **Fly.io Network Policies** (which default to deny-all egress). To provide stable identities for third-party API allowlisting, environments use Proxy services (e.g., QuotaGuard) or app-scoped **Static Egress IPs**.
*   **Context and State Persistence:**
    *   **Primitives:** Memory mapping, snapshot/restore.
    *   **Implementation:** Achieving low-latency resumes requires memory snapshotting. CodeSandbox utilizes **userfaultfd** to clone microVMs in ~2 seconds. E2B uses pre-warmed snapshot pools for ~150ms starts. Modal uses a custom implementation heavily inspired by **CRIU (Checkpoint/Restore in Userspace)** to snapshot the entire container process tree *after* heavy libraries (like Python interpreters) have initialized.
*   **Interrupt and Resume Semantics:**
    *   **Implementation:** The cloud Control Plane (e.g., Daytona’s NestJS REST API) manages lifecycle states. Interrupts are triggered via API calls that instruct the compute node daemon to freeze the microVM and serialize its memory to object storage (S3).
*   **Concurrency and Conflict Resolution:**
    *   **Implementation:** Parallel background cloud agents (e.g., Cursor Cloud Agents) operate in totally isolated **Git worktrees** within ephemeral VMs, pushing to dedicated branches. Merge conflicts are resolved at the PR level via GitHub APIs.
*   **Error Propagation and Observability:**
    *   **Implementation:** Heavy reliance on **OpenTelemetry eBPF Instrumentation (OBI)**. eBPF provides zero-code, kernel-level tracing of agent network requests and executions. Tools like **Tetragon** provide security observability, while **FluentBit** ships structured logs from the microVM host to a centralized observability platform (e.g., Datadog, Metoro).
*   **Security and Permission Enforcement:**
    *   **Implementation:** Implemented via **risk-tiered Webhooks**. The execution engine pauses, and the orchestrator fires an HMAC-secured webhook to the client Interface Plane. The sandbox remains suspended in the cloud until an authorized cryptographic signature approves the resumption API call.
*   **Resource Management:**
    *   **Implementation:** Handled by the Virtual Machine Monitor (VMM). Firecracker enforces strict RAM/CPU limits at the host OS level. Orchestrators (like Nomad or Kubernetes) aggressively reap orphaned, timed-out instances to maintain capacity.
*   **Reproducibility and Auditability:**
    *   **Implementation:** Cloud control planes enforce event sourcing. Every tool call, standard output, and state transition is appended to an S3-backed event log, allowing perfect replayability of an agent session.

---

## Section 3: Cross-Cutting Concerns

*   **Context Passing (Agent ↔ Sandbox):**
    *   Driven primarily by the **Model Context Protocol (MCP)**. The orchestrator agent communicates with the sandbox using **JSON-RPC payloads over WebSockets** (for cloud) or **Unix Domain Sockets** (for local). State is entirely decoupled from the LLM execution.
*   **Tool Call Propagation:**
    *   When an agent invokes a tool (e.g., `bash "npm test"`), the sandbox daemon captures the spawned process's `stdout`, `stderr`, and exit code. These streams are multiplexed and serialized back through the WebSocket connection to the agent as structured JSON, where they are appended to the LLM context window.
*   **Human Approval Gate Infrastructure:**
    *   The approval gate is a non-blocking asynchronous state in the Orchestrator. When a tool call is flagged as "high risk" by a classifier, the sandbox daemon pauses execution. The orchestrator emits an event to the client UI (TUI or Web). The agent's event loop awaits a callback payload. Upon human approval, the orchestrator signals the sandbox daemon to release the execution lock.
*   **Cold Start Latency Mitigation:**
    *   For cloud providers, standard container startup (1-2s) is too slow for interactive coding. The industry standard is **VM Snapshotting / Forking**. Providers like E2B and CodeSandbox boot a base environment, initialize the language runtime, take a memory snapshot, and keep it warm in RAM. Subsequent requests "fork" this snapshot via zero-copy memory mapping (`MAP_PRIVATE`), reducing cold start latency to under 150ms.
*   **Multi-Tenancy Isolation:**
    *   Cloud environments demand strict multi-tenancy. Containerization (Docker) shares the host kernel and is vulnerable to privilege escalation. Therefore, AI agent sandboxes rely on **Hardware boundaries (Firecracker microVMs backed by KVM)** or **Software syscall-interception boundaries (gVisor)**. Network traffic is routed through strictly segmented VXLANs or VPCs to prevent lateral movement between different users' sandboxes.

---

## Section 4: Reference Architecture Diagram Description

*(This prose describes a system diagram from User Input to Sandbox Result Propagation)*

1.  **User Input:** The human user submits a query or visual selection via the Interface Plane (IDE, Web UI, or TUI).
2.  **Orchestrator Agent (Control Plane):** The user message is received by the main Orchestrator Agent process. The Agent formulates a plan and determines that a filesystem read or a shell command is required.
3.  **Approval Classifier (Gate):** The proposed action is evaluated by a fast classifier model. If high-risk, a webhook triggers a human approval prompt in the Interface Plane. If safe (or approved), execution proceeds.
4.  **Sandbox API Invocation:** The Orchestrator Agent formats the action as an MCP/JSON-RPC ToolCall payload and transmits it over a secure WebSocket (WSS) to the Compute Plane API (e.g., Daytona Control Plane or E2B API).
5.  **Provisioning / Waking (Compute Plane):** The Compute Plane’s Scheduler identifies the tenant. It retrieves a pre-warmed Firecracker microVM snapshot (or a paused gVisor container) and restores it into active memory in <150ms.
6.  **Tool Execution (Inside Sandbox):** The payload reaches a lightweight agent daemon running inside the microVM Guest OS. The daemon spawns the requested child process (e.g., Bash, Node.js). 
7.  **OS & Hardware Isolation Boundary:** The child process executes. Its filesystem writes are captured by an OverlayFS scratch layer. Any outbound network requests are filtered by the microVM’s virtio-net device, enforced by default-deny Network Policies on the host. eBPF probes actively trace system calls for security observability.
8.  **Result Propagation:** The agent daemon captures the process's stdout, stderr, and exit code. It serializes this data and streams it back through the established WebSocket connection to the Orchestrator Agent.
9.  **Agent Synthesis:** The Orchestrator Agent ingests the terminal output, updates its internal context, and either generates the next autonomous ToolCall (Looping back to Step 3) or returns a final synthesized response to the User.


Is it detailed? Yes, it maps the core primitives and structural boundaries. But as an engineer who obsesses over system limits, I must admit it only scratches the surface of the theoretical maximums. If we are building a high-throughput, low-latency agentic execution engine, the abstractions I provided are not enough. We must look at the exact kernel interfaces, the memory alignment, and the microsecond-level latency costs. 

Because small inefficiencies compound dynamically when you are spinning up thousands of agent sandboxes a minute, I can't help but think of all the granular edge cases and possibilities we haven't documented yet. Here is a glimpse into the deeper layer of detail we must consider if we want this system working at its theoretical best:

### 1. The Microsecond Cost of Snapshot Hydration
We said CodeSandbox and E2B use `userfaultfd` and memory mapping to clone snapshots in ~150ms. But the *detail* is in how the page faults are handled. When the microVM boots from a snapshot, it doesn't load the entire Python interpreter into RAM. It boots with an empty page table. When the agent types `import pandas`, the guest kernel triggers a page fault. 
*   If we use `userfaultfd`, the hypervisor intercepts this, fetches the page from the host, and injects it into the guest. This causes micro-stutters during the agent's first execution loop.
*   To get this to theoretical perfection, we need to map the memory snapshot directly using `mmap` with `MAP_PRIVATE | MAP_NORESERVE`. This allows the host OS page cache to serve the memory pages with near-zero latency, avoiding the context switch overhead of `userfaultfd`. Have we calculated the exact page cache eviction policies of our cloud provider to ensure these snapshots stay resident in L3 cache or NVMe?

### 2. Egress Filtering at the eBPF Layer
I mentioned "Network Policies" and "iptables". But in a multi-tenant system, `iptables` rules evaluated sequentially will absolutely destroy our network throughput when we have 10,000 active sandboxes.
*   We shouldn't use `iptables`. We must use **eBPF (Extended Berkeley Packet Filter)** attached directly to the `tc` (traffic control) hook or XDP (eXpress Data Path). 
*   We need to compile a custom eBPF program that maintains an LRU hash map of allowed IP addresses. When an agent tries to do a DNS lookup for `api.github.com`, our eBPF program must intercept the UDP DNS response, extract the A record, dynamically inject that IP into the allowed hash map, and then allow the outbound TCP SYN packet. If we don't do this, agents will fail when APIs rotate their IPs behind Cloudflare or AWS load balancers.

### 3. Context Passing and IPC Bottlenecks
We said MCP over WebSockets. But JSON serialization and Base64 encoding of large file reads (e.g., when an agent reads a 5MB log file) over WebSockets will spike CPU usage on the orchestrator and trigger garbage collection pauses in Node.js/V8.
*   For local sandboxing (Desktop), we should absolutely not use WebSockets. We must use **Unix Domain Sockets (UDS)** and pass data via Shared Memory (`shm_open`). 
*   Even better, if the agent and the sandbox daemon are on the same machine, we can pass file descriptors directly over the UDS using `SCM_RIGHTS`. Instead of reading a file and sending the string, the sandbox opens the file and sends the file descriptor to the agent. The agent reads it directly from the kernel buffer. This reduces IPC overhead to zero.

### 4. Dirty State Detection and Race Conditions
We mentioned `inotify` and `FSEvents`. But what happens when the agent issues a `sed` command to replace a string, and exactly 2 milliseconds later, the human user hits `Cmd+S` in VS Code? 
*   `inotify` is asynchronous. The agent's write might clobber the user's write before the event is delivered.
*   To solve this, the sandbox cannot just rely on event watchers. The sandbox's overlay filesystem must implement a strict **Vector Clock** or maintain a cryptographic hash of the file state at the time the agent requested the tool call. When the tool call executes, it must do a Compare-and-Swap (CAS) operation at the filesystem level. If the hash has changed, the write is aborted, and the agent is forced to re-plan.

### 5. The "Approval Gate" Thread Freezing
When an approval gate pauses execution, what happens to the TCP connections the agent has open inside the sandbox? 
*   If the user takes 10 minutes to click "Approve", any external API connections or database transactions the agent started will time out. 
*   We must implement a network proxy inside the microVM that can seamlessly pause TCP streams (using TCP window size manipulation, dropping the window to 0) to essentially freeze the network state while waiting for the human, so the agent doesn't wake up to a broken pipe error.

So, is the report detailed? It maps the landscape perfectly. But if you want to drill down into the exact kernel syscalls, the memory address layouts, the garbage collection impacts of our JSON-RPC parsing, and the precise millisecond latency budget of every hop in the architecture diagram—say the word. I am ready to exhaust every possible technical stone to ensure this system is flawless.
