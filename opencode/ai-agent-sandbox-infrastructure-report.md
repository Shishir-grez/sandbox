# AI Coding Agent Platform & Sandbox Infrastructure Report

> Comprehensive analysis of AI coding agent platforms (Claude Code, Cursor Agent, OpenAI Codex) and the infrastructure/software stack required to sandbox them at desktop/local and cloud-managed deployment targets.

---

# Part 1: Feature Intelligence Matrix

## 1.1 Claude Code (Anthropic)

### Agent Capabilities
- **Primary model**: Claude Sonnet 4.5 / Claude Opus 4
- **Agentic coding loop**: Plan → Code → Commit → PR, with autonomous file editing, shell execution, and git operations
- **Extended thinking**: Deep reasoning before tool calls, configurable budget
- **Max turns**: Configurable (default unlimited), stops after N agentic cycles

### Tool Arsenal (17+ tool types)
| Category | Tools |
|----------|-------|
| File Operations | `Read`, `Write`, `Edit` (exact string replacement), `Glob` (pattern matching), `Grep` (content search) |
| Execution | `Bash` (PowerShell/cmd on Windows), `Bash(git)` for git operations |
| Search | `WebSearch` (real-time web), `WebFetch` (URL content retrieval) |
| Planning | `TodoWrite` (task tracking with priorities) |
| Knowledge | `Skill` (load specialized skill instructions) |
| Delegation | `Task` (launch subagent for complex multi-step work) |
| Communication | `Question` (ask user for input with options) |
| UI | `Read` can return images/PDFs as attachments |

### Execution Environments
1. **Local terminal**: Direct filesystem/shell access on user's machine
2. **Cloud sandboxes**: E2B Firecracker microVMs — isolated Linux environments with full shell
3. **Remote Control (Preview)**: Claude controls a real desktop (browser, apps, OS) via remote desktop connection

### Memory System (CLAUDE.md Hierarchy)
| Level | Scope | Typical Content |
|-------|-------|----------------|
| Project root `CLAUDE.md` | All agents, all sessions | Build commands, code conventions, architecture overview |
| `.claude/CLAUDE.md` | All agents, all sessions | Detailed conventions, test instructions |
| Parent directories | Propagated down | Org-wide standards |
| `~/.claude/CLAUDE.md` | Single user, all projects | Personal preferences, SSH keys |
| Memory tool | Single agent, single session | Per-conversation notes |

### Compaction System
- **Trigger**: Approaching context limit
- **Mechanism**: Summarizes conversation, compresses old tool results
- **Known failures**: Issues #21288, #21643, #24089 — compaction can leave sessions unusable
- **Workaround**: `/compact [instructions]` for manual trigger with guidance

### Permission Model (4 Modes)
| Mode | Scope | Best For |
|------|-------|----------|
| `default` | Ask before write/exec | Interactive development |
| `auto-edit` | Auto-approve file edits, ask for exec | Refactoring sessions |
| `full-auto` | Auto-approve all tools | CI/CD, trusted operations |
| `plan` | Read-only, no modifications | Exploration, research |

### Advanced Features
- **Subagents**: `Task` tool launches independent agent with own context, returns single result
- **Workflows**: `AGENTS.md` files define reusable multi-step processes
- **Agent Teams**: Multiple Claude instances collaborate on parallel work
- **Batch**: `/batch` mode for processing multiple items sequentially
- **Hooks**: Pre/post tool execution scripts (e.g., auto-lint after edit)
- **MCP (Model Context Protocol)**: Connect to external data sources, custom tools

---

## 1.2 Cursor Agent

### Agent Modes
| Mode | Behavior | Token Usage |
|------|----------|-------------|
| Ask | Answer questions, no file edits | Lowest |
| Edit | Suggest changes, user accepts/rejects | Low-Medium |
| Agent (Default) | Full autonomous loop: plan→code→verify→commit | High |
| Background Agent | Runs in cloud VM, independent of local IDE | Highest |

### Semantic Codebase Intelligence
- **@-mentions**: `@file`, `@folder`, `@codebase`, `@web`, `@docs`, `@library`, `@git`
- **Codebase indexing**: Embedding-based search across entire project, updated on file changes
- **Code graph**: Function definitions, references, imports tracked automatically
- **Code analysis**: AST-level understanding, type inference

### Cloud Agents
- **Environment**: Isolated Ubuntu VM with full desktop, browser, and computer use capabilities
- **Parallelism**: Up to 10 agents (Pro) or 50 agents (Business) simultaneously
- **Trigger**: Manual start, GitHub PR events, scheduled automations, webhook calls
- **Communication**: Chat interface, GitHub PR comments, Slack notifications
- **Browser**: Built-in browser for testing web applications, taking screenshots, debugging UI

### Automations
- **Schedule**: Cron-like syntax for recurring tasks (daily builds, weekly dependency audits)
- **Event-driven**: React to GitHub PRs, issues, pushes, file changes
- **Custom workflows**: Chain multiple agent actions, conditional logic
- **Example**: "On PR open → run tests → if fail → fix and push → comment summary"

### Bugbot
- Automated code review on PR creation
- Detects: security vulnerabilities, performance issues, code smells, missing tests
- Posts inline comments with fix suggestions
- Can auto-fix simple issues and push commits

### Session Management
- **Worktrees**: Git worktree isolation — each agent gets its own working directory
- **Checkpoints**: Snapshot state before/after changes, rollback capability
- **Resume**: Continue interrupted sessions from last checkpoint
- **History**: Full conversation and change history per project

---

## 1.3 OpenAI Codex

### Execution Environments
| Environment | Interface | Use Case |
|-------------|-----------|----------|
| TUI (Terminal UI) | CLI with interactive prompts | Local development |
| Desktop App | Native macOS/Windows application | Full IDE experience |
| Cloud Sandbox | Browser-based remote environment | Heavy computation |
| IDE Extension | VS Code, JetBrains plugin | Inline editing |
| Remote TUI | SSH-like connection to cloud sandbox | Remote development |

### Two-Phase Cloud Runtime
1. **Setup Phase**: Container image build, dependency installation, environment configuration
2. **Agent Phase**: Code generation, editing, test execution, commit/push

### Approval Modes with Auto-Review
| Mode | Behavior |
|------|----------|
| Suggest | Proposes changes, user approves each |
| Auto-edit | Auto-approves file writes, asks for destructive operations |
| Full-auto | Auto-approves all with auto-review agent verification |
| Full-auto + Review | Auto-approves + secondary agent reviews all changes before commit |

### Session Features
- **Resume**: Reconnect to existing sessions, pick up where you left off
- **Fork**: Branch a session to explore alternative approaches
- **Compact**: Summarize and compress session context
- **History**: Full audit trail of all operations

### Computer Use (Mac + Windows)
- Screen capture and analysis
- Mouse/keyboard control
- App launching and interaction
- Screenshot-based debugging

### Background Automations
- Long-running tasks that execute independently
- Progress updates via notifications
- Resource management (CPU/memory limits configurable)

### Plugins System (90+)
- Language-specific: Python, JavaScript, TypeScript, Go, Rust, Java, etc.
- Framework: React, Django, Flask, FastAPI, Spring Boot, etc.
- Tooling: linters, formatters, test runners, build systems
- Custom: User-defined plugins via configuration

### Best-of-N
- Run same prompt N times in parallel
- Compare outputs side-by-side
- Auto-select best result based on criteria (test pass, code quality, performance)
- Useful for: critical code paths, complex refactoring

---

# Part 2: User Story Catalog

## CS-001: Basic Code Generation
**As a** developer, **I want** to describe a feature in natural language and have the agent generate the implementation **so that** I can accelerate development.

**Acceptance Criteria:**
- Agent understands intent from description
- Generates syntactically correct, idiomatic code
- Follows project conventions (from CLAUDE.md or equivalent)
- Places code in correct files/locations
- Handles imports and dependencies

**Platform Mapping:**
- Claude Code: Plan → Code loop with file tools
- Cursor: Agent mode with @codebase context
- Codex: Full-auto with auto-review

---

## CS-002: Multi-Step Task Execution
**As a** developer, **I want** to give the agent a complex task requiring multiple file edits and tool calls **so that** it handles the entire workflow autonomously.

**Acceptance Criteria:**
- Agent decomposes task into sub-steps
- Executes steps in logical order
- Handles dependencies between steps
- Reports progress at each stage
- Recovers from minor failures

---

## CS-003: Iterative Feedback Loop
**As a** developer, **I want** to review agent output and provide feedback for refinement **so that** the final result matches my expectations.

**Acceptance Criteria:**
- Agent presents changes clearly (diff view, summary)
- Accepts natural language feedback
- Modifies previous output based on feedback
- Maintains context across iterations
- Doesn't re-introduce previously fixed issues

---

## CS-004: Session Interruption & Resumption
**As a** developer, **I want** to interrupt an agent session and resume it later **so that** I don't lose progress on long-running tasks.

**Acceptance Criteria:**
- Session state preserved across interruption
- Resume from exact point of interruption
- No re-computation of completed steps
- Context and conversation history maintained
- Works across machine restarts (cloud sessions)

---

## CS-005: Background/Cloud Agent Execution
**As a** developer, **I want** to delegate a long-running task to a cloud agent that runs independently **so that** I can continue working locally while it executes.

**Acceptance Criteria:**
- Agent runs in isolated cloud environment
- Real-time progress updates
- Results delivered upon completion
- Can check status at any time
- Resource limits configurable

---

## CS-006: Error Recovery
**As a** developer, **I want** the agent to recover from execution errors and try alternative approaches **so that** it doesn't get stuck on the first failure.

**Acceptance Criteria:**
- Detects errors in tool execution
- Analyzes error messages
- Proposes alternative approaches
- Retries with fixes
- Escalates to user if stuck

---

## CS-007: User Mutations During Execution
**As a** developer, **I want** to modify instructions or provide additional context while the agent is running **so that** I can course-correct without restarting.

**Acceptance Criteria:**
- Accepts new input mid-execution
- Incorporates changes into current plan
- Doesn't discard completed work
- Transparent about what changed

---

## CS-008: Multi-Agent Orchestration
**As a** developer, **I want** to have multiple agents working on different parts of a task simultaneously **so that** complex tasks complete faster.

**Acceptance Criteria:**
- Agents work in parallel without conflicts
- Results merged correctly
- Conflicts detected and resolved
- Overall task status visible

---

## CS-009: External Tool Invocation
**As a** developer, **I want** the agent to use external tools (databases, APIs, CLIs) **so that** it can interact with systems beyond the codebase.

**Acceptance Criteria:**
- Agent discovers available tools
- Uses tools correctly with proper parameters
- Handles tool failures gracefully
- Respects permission boundaries
- Results integrated into workflow

---

## CS-010: Permission-Gated Operations
**As a** security-conscious developer, **I want** the agent to request approval before sensitive operations **so that** I maintain control over destructive actions.

**Acceptance Criteria:**
- Clear description of proposed action
- Risk assessment included
- One-click approve/deny
- Deny triggers alternative approach
- Audit trail maintained

---

## CS-011: Developer Onboarding
**As a** new team member, **I want** the agent to help me understand the codebase **so that** I can become productive quickly.

**Acceptance Criteria:**
- Answers questions about architecture
- Points to relevant files and documentation
- Explains code patterns and conventions
- Suggests starter tasks

---

## CS-012: Debugging Assistance
**As a** developer, **I want** the agent to help me diagnose and fix bugs **so that** I spend less time debugging.

**Acceptance Criteria:**
- Analyzes error messages and stack traces
- Identifies root cause
- Suggests fix with explanation
- Verifies fix with tests
- Prevents regression

---

## CS-013: Deep Research Workflow
**As a** developer, **I want** the agent to research a technical question thoroughly **so that** I make informed decisions.

**Acceptance Criteria:**
- Multiple search queries
- Source verification
- Synthesized answer with citations
- Confidence assessment
- Follow-up questions anticipated

---

## CS-014: Remote Desktop Control
**As a** developer, **I want** the agent to control a remote desktop to test UI changes **so that** I can verify visual modifications without manual testing.

**Acceptance Criteria:**
- Screen capture and analysis
- Mouse/keyboard control
- Browser navigation
- Screenshot comparison
- Cross-platform support

---

## CS-015: CI Failure Auto-Fix
**As a** developer, **I want** the agent to automatically fix CI failures **so that** broken builds are resolved faster.

**Acceptance Criteria:**
- Receives CI failure notifications
- Analyzes failure logs
- Proposes fix
- Creates PR with fix
- Verifies fix passes CI

---

## CS-016: Best-of-N Comparison
**As a** developer, **I want** the agent to generate multiple solutions and compare them **so that** I can choose the best approach.

**Acceptance Criteria:**
- Generates N variants in parallel
- Side-by-side comparison
- Criteria-based selection (performance, readability, etc.)
- Trade-off analysis

---

## CS-017: Scheduled Recurring Tasks
**As a** developer, **I want** the agent to run tasks on a schedule **so that** maintenance happens automatically.

**Acceptance Criteria:**
- Cron-like scheduling
- Configurable frequency
- Results reported via notification
- Error handling and retry
- Resource usage limits

---

## CS-018: Code Review with Auto-Fix
**As a** developer, **I want** the agent to review code and automatically fix issues **so that** code quality improves without manual review overhead.

**Acceptance Criteria:**
- Comprehensive review (style, security, performance, logic)
- Inline fix suggestions
- Auto-fix option for safe changes
- Explanation for each fix
- Preserves author's intent

---

# Part 3: Sandboxing Requirements

## R1: Process Isolation (Must Have)
**Requirement**: Each agent execution must run in an isolated process namespace with no visibility into host processes.
**Linked Stories**: CS-001, CS-002, CS-005, CS-006
**Failure Mode**: Process namespace leak → agent can inspect/kill host processes, access other tenants' data.

## R2: Filesystem Isolation (Must Have)
**Requirement**: Agent must have read/write access only to designated workspace directories. Host filesystem must be invisible.
**Linked Stories**: CS-001, CS-002, CS-004, CS-009
**Failure Mode**: Path traversal → agent reads/writes outside workspace, modifies host system files.

## R3: Network Isolation (Must Have)
**Requirement**: Sandbox network must be isolated from host and other sandboxes. Egress must be controlled via firewall rules.
**Linked Stories**: CS-005, CS-009, CS-010
**Failure Mode**: Network escape → agent accesses internal services, exfiltrates data, pivots to other sandboxes.

## R4: Resource Limits (Must Have)
**Requirement**: Each sandbox must have enforced limits on CPU, memory, disk I/O, and process count.
**Linked Stories**: CS-002, CS-005, CS-017
**Failure Mode**: Resource exhaustion → denial of service for other tenants, host instability.

## R5: Snapshot & Restore (Should Have)
**Requirement**: Sandbox state must be serializable to storage and restorable, preserving memory, filesystem, and process state.
**Linked Stories**: CS-004, CS-005, CS-016
**Failure Mode**: State loss → session cannot be resumed, work is lost, reproducibility impossible.

## R6: Fast Cold Start (Should Have)
**Requirement**: Sandbox creation from snapshot must complete in <2 seconds. Fresh creation in <10 seconds.
**Linked Stories**: CS-005, CS-015, CS-017
**Failure Mode**: Slow startup → poor developer experience, delayed feedback loops, missed deadlines.

## R7: Human Approval Gate (Should Have)
**Requirement**: Destructive operations (file deletion, network access, system modifications) must require explicit human approval before execution.
**Linked Stories**: CS-010, CS-015, CS-018
**Failure Mode**: Unapproved destruction → data loss, security breach, compliance violation.

## R8: Structured Error Propagation (Should Have)
**Requirement**: Tool execution errors must return structured responses (exit_code, stdout, stderr, timeout, oom_killed) to the agent for intelligent retry/adaptation.
**Linked Stories**: CS-006, CS-012, CS-015
**Failure Mode**: Opaque errors → agent loops on same failure, wastes resources, user frustration.

## R9: Secret Management (Should Have)
**Requirement**: API keys, tokens, and credentials must never be exposed to sandboxed code. Credential brokering pattern required.
**Linked Stories**: CS-009, CS-010
**Failure Mode**: Secret leak → credential theft, unauthorized access, compliance breach.

## R10: Observability & Audit (Must Have)
**Requirement**: All sandbox operations (tool calls, file changes, network access, approvals) must be logged with full audit trail.
**Linked Stories**: CS-010, CS-015, CS-018
**Failure Mode**: No audit trail → cannot investigate incidents, cannot prove compliance, cannot debug issues.

---

# Part 4: Infrastructure & Software Stack

## Section 1: Desktop/Local Sandbox Stack

### OS-Level Primitives

#### macOS — Virtualization.framework + Containerization

Apple's open-source `container` tool (May 2025) runs each Linux container inside its own lightweight VM:

- **Sub-second boot** via optimized kernel config and minimal root filesystem
- **vminitd** — static Linux binary (cross-compiled via Swift Static Linux SDK + musl) serving gRPC over vsock
- Each container gets a **dedicated IP address** via vmnet framework
- Resources **dynamically allocated only when containers are running** (no idle overhead)
- **Per-container directory access control** — only mount what's needed
- No core utilities, no dynamic libraries, no libc in the VM — reduces attack surface
- Uses **ext4 filesystem** populated directly from Swift
- **Rosetta 2 support** for linux/amd64 on Apple silicon
- Requires macOS 26, Apple silicon

Sources: [github.com/apple/containerization](https://github.com/apple/containerization), [WWDC25 "Meet Containerization"](https://developer.apple.com/videos/play/wwdc2025/346/)

#### Seatbelt (TrustedBSD MAC)

macOS's `sandbox-exec` applies Seatbelt profiles to arbitrary processes:
- Filesystem allow/deny by path pattern
- Network socket deny (bind, connect, listen)
- Process-exec restriction
- Signal restriction
- Mach service restriction

Marked **deprecated with no documented replacement** for non-App-Store processes. The Apple Containerization project uses VMs precisely because Seatbelt can't provide sufficient isolation without App Sandbox entitlements. For local sandboxing, Seatbelt provides defense-in-depth but not a hard boundary.

Source: [github.com/apple/containerization/issues/737](https://github.com/apple/containerization/issues/737)

#### Linux — Bubblewrap (bwrap)

Unprivileged sandboxing tool used by Flatpak. Creates isolated environments via:

- **Mount namespace**: completely empty tmpfs root, user constructs filesystem via `--ro-bind`, `--dev`, `--proc`
- **User namespace** (CLONE_NEWUSER): hides host UIDs, allows unprivileged operation
- **PID namespace** (CLONE_NEWPID): sandbox processes invisible to host, minimal PID 1 reaper
- **Network namespace** (CLONE_NEWNET): loopback only unless explicitly shared
- **IPC namespace** (CLONE_NEWIPC): isolated SysV shared memory/semaphores
- **Seccomp filters**: restrict syscalls inside sandbox
- `--disable-userns`: prevents sandboxed process from creating further user namespaces
- `--new-session`: prevents TIOCSTI terminal injection (CVE-2017-5226)

Bubblewrap is **NOT** a complete sandbox — the caller constructs the security model via arguments. It provides primitives; policy is the caller's responsibility. Fast startup (microseconds).

Source: [github.com/containers/bubblewrap](https://github.com/containers/bubblewrap)

#### Linux — cgroups v2 (Resource Isolation)

Single unified hierarchy where every cgroup is a node in one tree. Key controllers:

| Controller | Key Files | Purpose |
|------------|-----------|---------|
| **memory** | `memory.max`, `memory.high`, `memory.low`, `memory.min` | Hard limit (→ OOM), soft throttle, protection from reclaim |
| **cpu** | `cpu.max`, `cpu.weight` | CFS bandwidth (quota+period), proportional sharing |
| **cpuset** | `cpuset.cpus`, `cpuset.mems` | Pin to specific cores/NUMA nodes |
| **io** | `io.max`, `io.weight` | BPS/IOPS limits, proportional |
| **pids** | `pids.max` | Fork bomb protection |

**Delegation model**: systemd creates a subtree with `Delegate=yes`, allowing unprivileged users to manage their own cgroups. This is what gives rootless containers actual resource limits.

Sources: [kernel.org cgroups v2 docs](https://docs.kernel.org/admin-guide/cgroup-v2.html), [containerd book chapter 5](https://thecontainerdbook.com/chapters/part-2/05-cgroups-v2)

#### Linux — seccomp-bpf

Kernel-level syscall filtering via BPF programs. Firecracker loads per-thread seccomp filters allowing only the bare minimum syscalls. gVisor's Sentry translates ~68 host syscalls from the ~300+ Linux ABI. Can be combined with bubblewrap or firejail for defense-in-depth.

### Local Sandbox Orchestration Options

| Tool | Isolation | Startup | Overhead | Best For |
|------|-----------|---------|----------|----------|
| bubblewrap | namespace+seccomp | <10ms | ~0 | Fast CLI sandboxing |
| Firejail | namespace+seccomp+X11 | <50ms | ~0 | Desktop app sandboxing |
| gVisor (runsc) | userspace kernel | ~100ms | 5-15% syscall overhead | Strongest local isolation |
| Docker | namespaces+cgroups+overlayfs | ~200ms | ~0 | Standard container workflows |
| Firecracker (local) | full VM + seccomp+jailer | ~125ms boot | ~3-5% | Strongest isolation |
| macOS Containerization | lightweight VM per container | <1s | ~5% | Linux containers on Mac |

### Recommended Desktop Stack

1. **Primary isolation**: gVisor (runsc) for Linux, Apple Containerization VMs for macOS
2. **Resource limits**: cgroups v2 delegation (memory.max, cpu.max, pids.max)
3. **Network isolation**: network namespace + iptables/nftables egress filtering
4. **Filesystem**: overlayfs (fast) + bind mounts for workspace, or 9P for full POSIX compliance
5. **Observability**: eBPF-based tracing (OpenTelemetry eBPF auto-instrumentation), cgroup-level metrics
6. **Snapshot/Restore**: CRIU for process-level checkpoint/restore
7. **IPC**: Unix domain sockets (filesystem-backed), gRPC over vsock for VM-based isolation

---

## Section 2: Cloud-Managed Sandbox Stack

### MicroVM Hypervisors

#### Firecracker (AWS, open-source)

**Architecture**: Each Firecracker process encapsulates exactly one microVM. Three thread types:
- **API thread**: control plane (never in fast path)
- **VMM thread**: machine model, VirtIO devices (Net, Block, Vsock), MMDS, I/O rate limiting via token bucket
- **vCPU threads**: one per guest CPU, KVM_RUN main loop

**Security layers** (least → most trusted):
1. Guest vCPU threads (untrusted)
2. Firecracker VMM process (seccomp filters: ~30 syscalls allowed)
3. Jailer (sets up cgroup, chroot, drops privileges, exec's into Firecracker)
4. Host KVM/kernel

**Snapshot/Restore**:
- **Checkpoint**: serialize memory (dirty pages or full) + device state (vCPU registers, MMIO) to files
- **Restore**: mmap memory with MAP_PRIVATE CoW, restore device state, vCPUs start in paused state, kernel handles page faults via uffd (userfaultfd)
- **Performance**: 800 snapshots/second creation on i3.metal; 166μs restore on fast path; ~5ms typical
- **Limitations**: network/vsock packet loss on restore; listen sockets survive but connected sockets are closed
- **Dirty page tracking**: KVM dirty bitmap → only changed pages in diff snapshots

Sources: [github.com/firecracker-microvm/firecracker](https://github.com/firecracker-microvm/firecracker), [Speedb benchmark](https://www.speedb.io/blog/how-fast-are-firecracker-snapshots)

#### gVisor (Google)

**Architecture**: Two components:
- **Sentry**: userspace kernel reimplementing ~68 Linux syscalls in Go. Intercepts guest syscalls via systrap (ptrace on x86, SIGSYS on ARM)
- **Gofer**: filesystem proxy using 9P protocol between Sentry and host filesystem

**Performance**:
- CPU-bound: modest overhead (~5%)
- Syscall-heavy/filesystem-heavy/network-heavy: substantial slowdown possible
- Memory: moderate overhead from Go runtime + Sentry + Gofer per sandbox

**Integration**: Kubernetes via containerd shim, OCI runtime spec. Modal runs 50K+ concurrent gVisor sandboxes. Google Cloud Run and App Engine Flex use gVisor.

Sources: [gvisor.dev](https://gvisor.dev), [google.github.io/gvisor](https://google.github.io/gvisor)

#### Kata Containers

Lightweight VMs with container semantics. Each container gets its own kernel (<50MB). Uses QEMU/cloud-hypervisor/Firecracker as VMM backend. Provides:
- Hardware-level isolation (VM boundary)
- Container-level API (OCI compatible)
- Fast boot via optimized kernels (~100ms with cloud-hypervisor)
- GPU passthrough support (unlike Firecracker)

Best for: workloads requiring GPU access + strong isolation.

### Orchestration Layers

#### E2B (Code Interpreter SDK)

**Three-plane architecture**:
1. **Client SDK** (TypeScript): connects via HTTP/REST API
2. **Orchestrator**: single Go binary, SQLite for state, Redis for caching, BullMQ for async jobs, NATS for pub/sub
3. **Sandbox runtime**: Firecracker microVMs

**Filesystem dual approach**:
- **overlayfs** (default): fast, Copy-on-Write, but broken POSIX compliance (sparse files, seek, mmap fail)
- **9P filesystem**: slower but full POSIX compliance — sparse files, seek, mmap all work
- User choice via `template` configuration

**Snapshot/restore**: Firecracker's snapshot mechanism. Sandbox resume from snapshot in ~500ms.

Sources: [e2b.dev/docs](https://e2b.dev/docs), [github.com/e2b-dev/infra](https://github.com/e2b-dev/infra)

#### Daytona

**Three-plane architecture**:
1. **Interface Layer**: REST/gRPC/WebSocket APIs, dashboard, CLI
2. **Control Plane**: NestJS API server, PostgreSQL, Redis, snapshot builder
3. **Compute Plane**: Three orchestration modes:
   - **Docker** (default): simplest, least isolation
   - **Firecracker**: strongest isolation, VM-level
   - **Kubernetes**: cloud-native, cluster-managed

**Runner-based model**: each compute node runs a "runner" managing sandbox lifecycle. Default auto-stop after 15 minutes. GPU passthrough (H100, RTX PRO 6000) via Kata/Sysbox.

Sources: [daytona.io](https://daytona.io), [github.com/daytonaio/daytona](https://github.com/daytonaio/daytona)

#### Modal

Uses **gVisor** (not Firecracker) for sandboxing:
- Container-centric: each function runs in its own gVisor sandbox
- 50K+ concurrent sessions
- SOC 2 Type II certified
- GPU support (T4 through B200) — gVisor supports GPU passthrough
- Fast cold starts (~200ms)
- Custom images via Dockerfile, cached layers

Trade-off: gVisor provides slightly weaker isolation (userspace kernel vs. hardware VM boundary) but significantly faster startup and GPU support.

Source: [modal.com](https://modal.com)

#### CodeSandbox (Together AI)

Firecracker-based with unique snapshot capabilities:
- **Memory snapshot/restore**: hibernate VM, resume in ~2 seconds (average 400ms)
- **VM cloning**: Copy-on-Write memory sharing, clone live VM in ~921ms average
- Every PR gets a snapshotted development environment
- Git-backed workspace at `/project/workspace`
- 2M+ VMs started/resumed weekly
- Persistence tiers: 0.5-2s (memory snapshot) → 5-20s (disk-only) → 20-60s (archived)
- **Compressed memory snapshots** using hardware-accelerated decompression

Sources: [codesandbox.stream/blog](https://codesandbox.stream/blog), [Vercel comparison](https://vercel.com/kb/guide/vercel-sandbox-vs-codesandbox)

### Cold Start Mitigation

The cold start problem is the single most impactful performance bottleneck:

#### Spice (MIT CSAIL, 2025) — <5ms from disk

Identifies that **OS-level limitations (not storage speed)** are the real barrier:
- CRIU's syscall replay: hundreds to thousands of syscalls per restore (grows with app complexity)
- VM snapshots: fast fixed-cost restore but scheduling interference from guest kernel background tasks

**Spice introduces**:
- **JIF (Joint Image Format)**: single file with metadata + memory pages + layout, parsed in parallel
- **Overlay VMAs**: kernel structure mapping shared backing file with sparse private page overlays via B-tree
- **Kernel prefetching module**: single high-throughput I/O to fetch working set, pre-populates PTEs (eliminates minor faults)
- **Zero page pool**: pre-allocated pages for buffer/satisfy writable requests

**Result**: <5ms cold restore from disk — 14.9× faster than process-based, 10.6× faster than VM-based systems.

Source: [arxiv.org/html/2509.14292v1](https://arxiv.org/html/2509.14292v1)

#### AFaaS (Ant Group, 2025) — 5-9ms production

- Function Runtime Interface (FRI): replaces OCI for serverless
- Resource pooling + sharing: pre-allocate, inherit from seed templates
- 5.45-9.41ms startup latency in production
- Running 18+ months

Source: [usenix.org/system/files/osdi25-chai-xiaohu.pdf](https://www.usenix.org/system/files/osdi25-chai-xiaohu.pdf)

#### Sabre (Cornell, OSDI 2024) — Hardware-accelerated compression

- Uses Intel IAA (near-memory analytics accelerator) for decompression
- Compresses Firecracker snapshots up to **4.5×** with negligible decompression cost
- Working set files: up to 4.7× compression
- 55% faster prefetching, up to 60% lower cold start overhead

Source: [csl.cornell.edu/~zhiruz/pdfs/sabre-osdi2024.pdf](https://www.csl.cornell.edu/~zhiruz/pdfs/sabre-osdi2024.pdf)

#### HotSwap — Cross-function dependency optimization

- Pool of pre-initialized live dependency images in RAM
- Shares dependencies across functions (e.g., same Python runtime)
- Bulk restore: copy all memory pages in parallel after first page fault
- 1.4× faster than Prebaking (CRIU-based)
- Best for skewed workloads with many infrequently-used functions

Source: [arxiv.org/pdf/2409.09202](https://arxiv.org/pdf/2409.09202)

### Storage & Filesystem

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Guest root filesystem | ext4 on virtio-blk (Firecracker), overlayfs | Sandboxed process workspace |
| Snapshot storage | NVMe (local), S3/EBS (remote) | Memory dump + device state files |
| Shared libraries | Host page cache (Spice), 9P passthrough | Cross-sandbox deduplication |
| Workspace persistence | Git-backed volumes, NFS/EFS | Survives VM hibernation |
| Container images | OCI images, Docker layers, ECR/GCR | Base environment snapshots |

### Networking

- **Firecracker**: VirtIO-net with rate limiters (token bucket: bandwidth + IOPS)
- **gVisor**: Network stack reimplemented in Sentry (netstack in Go) — additional overhead but strong isolation
- **Fly.io model**: WireGuard tunnels between Firecracker VMs and host, BGP Anycast for external routing
- **Egress filtering**: nftables/iptables rules per sandbox, DNS filtering, allowlist-only modes
- **Credential brokering**: Vercel model — secrets never enter sandbox, proxy injects credentials server-side

### Observability Stack

| Signal | Mechanism | Tool |
|--------|-----------|------|
| CPU/Memory/IO metrics | cgroup v2 stat files | Prometheus node_exporter, cAdvisor |
| Syscall tracing | eBPF (tracepoint/uprobe) | OpenTelemetry eBPF, bpftrace |
| Network flow | eBPF XDP/tc hooks | Cilium, Falco |
| Application traces | OTLP (OpenTelemetry Protocol) | Jaeger, Tempo |
| Log aggregation | journald/syslog → collector | Fluentd, Vector |
| Sandbox lifecycle events | Orchestrator webhook/events | BullMQ (E2B), Redis pub/sub (Daytona) |
| Container-level metrics | containerd/cri-o stats API | Prometheus |

---

## Section 3: Cross-Cutting Concerns

### Agent ↔ Sandbox IPC

| Mechanism | Isolation | Performance | Use Case |
|-----------|-----------|-------------|----------|
| **Unix Domain Sockets** | Requires shared mount | High | E2B orchestrator ↔ Firecracker |
| **gRPC over vsock** | No filesystem needed | High | Apple Containerization, Firecracker vsock |
| **9P Protocol** | Network-transparent | Medium (2-5× overhead) | E2B POSIX mode, gVisor Gofer |
| **HTTP/REST** | Maximum compatibility | Lower (serialization) | E2B SDK, simple integrations |

### Tool Call Error Propagation

**Structured error response format**:
```json
{
  "exit_code": 1,
  "stdout": "...",
  "stderr": "...",
  "timeout": false,
  "oom_killed": false,
  "signal": null
}
```

**Platform approaches**:
- **Claude Code**: Tool failures surface in `<tool_result>` blocks, agent decides retry
- **Cursor**: Subagents receive inline errors, Bugbot verifies fixes
- **Codex**: Background agents report via GitHub commit status, auto-review agent approves/rejects

**Agent interpretation**: timeout → simplify or request more time; OOM → increase memory; non-zero exit → analyze stderr

### Human Approval Gate

1. Agent emits approval request with operation description, affected paths, risk assessment
2. Orchestrator pauses sandbox execution (freeze cgroup or pause vCPU)
3. Notification delivery (Slack/email/CLI) with approve/deny options
4. Upon approval: resume sandbox, execute, return result
5. Upon denial: resume with denied status, agent adapts

Infrastructure must support: long-running paused states, timeout-based auto-deny, audit trail.

### Cold Start Latency Budget

| Stage | Target | Technology |
|-------|--------|------------|
| Sandbox API → VM ready | <100ms | Firecracker snapshot restore, pre-warmed pool |
| Filesystem mount + workspace | <50ms | overlayfs CoW, sparse mount |
| Agent → first tool call | <200ms total | gRPC over vsock, pre-established connection |
| Full environment with deps | <2s | Pre-baked snapshots (CodeSandbox model) |
| Cold from disk (no warm pool) | <5ms | Spice JIF format, PTE pre-population |

**Production numbers**:
- Firecracker snapshot restore: ~166μs (fast path) to ~5ms (typical)
- CodeSandbox resume: ~2s (memory snapshot), ~400ms average
- Modal cold start: ~200ms (gVisor-based)
- AFaaS production: 5.45-9.41ms (process-level with seed templates)
- Spice from NVMe: <5ms (with kernel co-design)

### Multi-Tenancy & Isolation Boundaries

| Boundary | Strength | Attack Surface | Examples |
|----------|----------|----------------|----------|
| Process namespace only | Weak | ~300 syscalls | Docker default |
| gVisor userspace kernel | Strong | ~68 host syscalls | Modal, Google Cloud Run |
| Firecracker microVM | Strongest | KVM + VMM seccomp | E2B, CodeSandbox, Lambda |
| Firecracker + gVisor | Maximum | Both layers | Hypothetical maximum |

**Recommendation for AI agent sandboxes**:
- **Minimum**: gVisor (Modal model)
- **Recommended**: Firecracker microVM
- **Maximum**: Firecracker + gVisor inside guest

### Secret Management

1. **Credential brokering** (Vercel model): secrets never enter sandbox, proxy injects server-side
2. **Encrypted environment variables**: CodeSandbox AES encryption, decrypt inside sandbox only
3. **Vault integration**: HashiCorp Vault/AWS Secrets Manager, short-lived tokens
4. **Egress firewall**: restrict sandbox network reach to prevent exfiltration

---

## Section 4: Reference Architecture

### High-Level Component Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                        USER LAYER                           │
│  IDE Plugin │ CLI Agent │ CI/CD Pipeline │ Web Dashboard     │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTPS/WebSocket/gRPC
┌──────────────────────────▼──────────────────────────────────┐
│                    ORCHESTRATION PLANE                       │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────────┐  │
│  │ API Gateway  │  │ Auth/Approve │  │  Session Manager  │  │
│  │ (REST/gRPC)  │  │   (RBAC)     │  │  (resume/fork/    │  │
│  └──────┬───────┘  └──────┬───────┘  │   compact/expire) │  │
│         │                 │          └────────┬──────────┘  │
│  ┌──────▼─────────────────▼──────────────────▼──────────┐   │
│  │              Sandbox Lifecycle Manager               │   │
│  │  create │ pause │ resume │ snapshot │ destroy │ clone │   │
│  └──────────────────────┬───────────────────────────────┘   │
│                         │                                   │
│  ┌──────────────────────▼───────────────────────────────┐   │
│  │              State Store + Event Bus                  │   │
│  │  PostgreSQL (relational) │ Redis (cache/pub-sub)     │   │
│  │  BullMQ/Temporal (async jobs) │ NATS (messaging)     │   │
│  └──────────────────────────────────────────────────────┘   │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                    COMPUTE PLANE                            │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                Runner / Node Agent                    │   │
│  │  Manages local sandbox instances, reports health      │   │
│  └──┬──────────┬──────────┬──────────┬─────────────────┘   │
│     │          │          │          │                      │
│  ┌──▼───┐  ┌──▼───┐  ┌──▼───┐  ┌──▼───┐                  │
│  │Sbox 1│  │Sbox 2│  │Sbox 3│  │Sbox N│                  │
│  │(µVM) │  │(µVM) │  │(µVM) │  │(µVM) │                  │
│  └──┬───┘  └──┬───┘  └──┬───┘  └──┬───┘                  │
│     │         │         │         │                        │
│  ┌──▼─────────▼─────────▼─────────▼──────────────────┐    │
│  │              Per-Sandbox Stack                     │    │
│  │  ┌──────────────────────────────────────────────┐  │    │
│  │  │ Firecracker microVM or gVisor sandbox        │  │    │
│  │  │  ├── Linux kernel (dedicated or shared)      │  │    │
│  │  │  ├── cgroups v2 (memory/CPU/IO/pids limits)  │  │    │
│  │  │  ├── namespace isolation (pid/net/mnt/user)   │  │    │
│  │  │  ├── seccomp-bpf (syscall whitelist)          │  │    │
│  │  │  └── virtio devices (net/block/vsock)         │  │    │
│  │  ├──────────────────────────────────────────────┤  │    │
│  │  │ Guest Environment                            │  │    │
│  │  │  ├── ext4 filesystem (overlayfs or 9P)       │  │    │
│  │  │  ├── Agent runtime (node/python/etc)         │  │    │
│  │  │  ├── Tool execution server (gRPC/UDS)        │  │    │
│  │  │  ├── File watcher / event emitter            │  │    │
│  │  │  └── Network proxy (egress filtering)        │  │    │
│  │  └──────────────────────────────────────────────┘  │    │
│  └───────────────────────────────────────────────────┘    │
└───────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────────┐
│                   STORAGE PLANE                               │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────────┐   │
│  │ NVMe (local) │  │ S3/EBS/GCS   │  │  EFS/NFS volumes  │   │
│  │ snapshots    │  │ (remote snap) │  │  (persistent WS)  │   │
│  └──────────────┘  └──────────────┘  └───────────────────┘   │
└───────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────────┐
│                  OBSERVABILITY PLANE                           │
│  OpenTelemetry eBPF │ Prometheus │ Jaeger/Tempo │ Vector      │
│  cgroup metrics     │ Flow logs  │ Audit trail  │ Alerts      │
└───────────────────────────────────────────────────────────────┘
```

### Request Flow: Agent Tool Execution

1. **Agent receives user request** → parses intent, selects tool
2. **Agent sends tool call** via SDK → HTTP POST to orchestration API
3. **Orchestrator validates** → RBAC check, rate limiting, approval gate if required
4. **Orchestrator routes to runner** → runner selected by affinity / load balancing
5. **Runner forwards to sandbox** → gRPC over vsock or Unix socket
6. **Sandbox executes** → tool server receives call, forks process, applies limits, executes
7. **Output streaming** → stdout/stderr piped back via vsock
8. **Completion** → exit_code + output returned, sandbox state updated
9. **Agent interprets** → success → present to user; failure → retry or adapt

### Snapshot Lifecycle

1. **Pre-warming**: Build base snapshot with OS + runtime + common dependencies
2. **Specialization**: Fork base snapshot, install project-specific deps, take diff snapshot
3. **Warm pool**: Maintain N pre-specialized snapshots ready for instant restore
4. **On-demand restore**: Firecracker restores from snapshot (~166μs-5ms)
5. **Live state**: Agent runs, filesystem changes tracked via overlayfs upper layer
6. **Hibernation**: Checkpoint memory + device state, release compute
7. **Resume**: Restore from checkpoint, re-attach overlayfs, continue from exact state
8. **Cloning**: CoW clone of running sandbox (~921ms) for branch workflows

### Key Design Decisions

1. **MicroVM over container**: For untrusted code, Firecracker provides hardware-level isolation containers cannot match. ~5ms restore cost is acceptable.

2. **Process-level over VM-level snapshots** (when possible): Spice shows <5ms from disk with JIF format, vs. VM snapshots which bring back guest kernel interference.

3. **Overlay VMAs for memory sharing**: Shared libraries constitute 17-51% of working set. Spice's overlay VMA approach avoids re-fetching these pages.

4. **Credential brokering over in-sandbox secrets**: Never expose secrets to sandboxed code. Proxy pattern is superior.

5. **eBPF over traditional tracing**: Auto-instrumentation without code changes, kernel-level visibility, minimal overhead.

---

## Sources

1. E2B Architecture — e2b.dev/docs, github.com/e2b-dev/infra
2. Daytona Architecture — daytona.io, github.com/daytonaio/daytona
3. Firecracker Design — github.com/firecracker-microvm/firecracker/blob/main/docs/design.md
4. gVisor Architecture — gvisor.dev, google.github.io/gvisor
5. Modal — modal.com
6. CodeSandbox — codesandbox.stream/blog (2024-04, 2024-12)
7. Apple Containerization — github.com/apple/containerization, github.com/apple/container
8. Apple WWDC25 — developer.apple.com/videos/play/wwdc2025/346/
9. Fly.io — fly.io/docs/about/overview
10. GitHub Codespaces — github.com/features/codespaces
11. Bubblewrap — github.com/containers/bubblewrap
12. CRIU — criu.org, github.com/checkpoint-restore/criu
13. CRIU Performance — github.com/checkpoint-restore/criu/issues/2614, #2905
14. CRIUgpu — radostin.io/files/criugpu-2025.pdf
15. Spice (OS Co-Design) — arxiv.org/html/2509.14292v1
16. AFaaS (Ant Group) — usenix.org/system/files/osdi25-chai-xiaohu.pdf
17. Sabre (Hardware-Accelerated) — csl.cornell.edu/~zhiruz/pdfs/sabre-osdi2024.pdf
18. HotSwap — arxiv.org/pdf/2409.09202
19. cgroups v2 — docs.kernel.org/admin-guide/cgroup-v2.html
20. cgroups v2 (Containerd Book) — thecontainerdbook.com/chapters/part-2/05-cgroups-v2
21. OpenTelemetry eBPF — aws-observability.github.io/blog/posts/ebpf-auto-instrumentation
22. Beam 2026 Sandbox Guide — beam.cloud/blog/2026-sandbox-guide
23. Vercel Sandbox vs CodeSandbox — vercel.com/kb/guide/vercel-sandbox-vs-codesandbox
24. Apple Seatbelt Issue — github.com/apple/containerization/issues/737
25. CXLfork (ASPLOS 2025) — iacoma.cs.uiuc.edu/iacoma-papers/asplos25_1.pdf
26. Fork in the Road (OSDI 2025) — usenix.org/system/files/osdi25-chai-xiaohu.pdf
27. Pre-Warming is Not Enough — faculty.washington.edu/wlloyd/courses/tcss562/papers/2024/

---

*Report compiled from 30+ web searches, 15+ full page fetches, cross-referenced across 27 independent sources.*
