# Behavioral and Requirements Map for AI Coding Agent Platforms (Mid-2026)

## Executive Summary
This report provides an exhaustive mapping of AI coding agent behaviors across three leading platforms in mid-2026: Claude Code, Cursor Agent, and OpenAI Codex CLI. Through extensive analysis of features, user interactions, and architectural patterns, it defines the operational surface area of modern agentic coding. The document synthesizes these capabilities into a comprehensive catalog of 12 distinct user story categories, detailing how agents and humans collaborate on tasks ranging from simple bug fixes to long-horizon refactors. Ultimately, it derives a strict set of requirements for sandboxing environments, dictating how isolation, state persistence, networking, and concurrency must be managed to safely and reliably support the next generation of autonomous development tools.

## Key Findings
- **Platform Convergence:** Claude Code, Cursor, and Codex CLI have all converged on a similar terminal-native or editor-integrated agent architecture powered by Model Context Protocol (MCP) for tool expansion.
- **Hierarchical Agents over Monoliths:** Long-horizon and multi-step tasks are increasingly handled by hierarchical sub-agent architectures (planner-worker) rather than single, monolithic context windows to prevent token bloat.
- **YOLO/Auto Modes Demand Hard Boundaries:** The shift toward autonomous execution ("YOLO mode") requires strict sandboxing (e.g., Bubblewrap, Dev Containers) combined with fine-grained approval classifiers.
- **Worktree Isolation is Standard:** Parallel execution of multiple agents solving different parts of a problem necessitates Git worktree isolation to prevent collisions on the filesystem.

---

## PART 1 — Feature Intelligence Gathering

### Claude Code
*   **Agent Capabilities:** Agentic autonomy to perform multi-file tasks, navigate repositories, read/write files, and execute shell commands. Autonomously fixes failing tests.
*   **Tool Call Types:** File read/write, Bash/shell execution, web search, MCP tools (Model Context Protocol) for databases and external services.
*   **Execution Environments:** Primarily terminal-based local execution. Cloud execution is available via "Claude Code on the web" utilizing Anthropic-managed VMs. Sandboxing locally via Sandboxed Bash Tool or dev containers.
*   **Context & Memory Management:** Stateless sessions relying on active working memory. Uses `CLAUDE.md` for persistent instruction. Memory layers include Managed Policy, User Instructions, Project Instructions, and Auto Memory. Supports manual `/compact` and `/clear`.
*   **Human-in-the-Loop:** "Auto Mode" classifier determines when to pause for permission. Interactive permission management for sensitive shell commands and network access.
*   **Multi-Agent Capabilities:** Supports dynamic sub-agent workflows via the "Task" tool. Hierarchical parent/child structure where specialized sub-agents (e.g., Researcher) return summaries to the main orchestrator agent.
*   **Integration Surface:** Deep integration with Git, IDEs, external APIs via MCP, and hooks for event-driven automation (e.g., pre-command linters). Security review via `/ultrareview`.
*   **Isolation/Security Model:** Built-in Sandboxed Bash tool isolates child processes. Supports Docker/Dev Containers for full filesystem and network isolation.

### Cursor (Agent Mode)
*   **Agent Capabilities:** Multi-file, multi-step autonomous workflows (Composer/Agent mode). UI design via drawing, clicking, and voice narration while the agent runs.
*   **Tool Call Types:** File manipulation, shell commands, web search, MCP tools, custom SDK-defined function calls.
*   **Execution Environments:** Local desktop execution, Headless CLI mode, and Cloud Agents (Ubuntu VMs) for long-running, asynchronous tasks.
*   **Context & Memory Management:** Long-horizon state persistence (Agent Run metadata). Composer optimized for structural refactors without losing coherence. Uses `.cursorrules` for core behavioral config.
*   **Human-in-the-Loop:** "Auto-review Run Mode" classifier minimizes interruptions by automatically approving safe tool calls. YOLO mode for complete autonomy. Interactive UI diff approvals.
*   **Multi-Agent Capabilities:** Local parallel agents (up to 8) operating in isolated Git worktrees. Cloud Agents run asynchronously, generating PRs upon completion.
*   **Integration Surface:** VS Code ecosystem, native MCP support, CI/CD integration via Cursor SDK (headless agents in GitHub Actions).
*   **Isolation/Security Model:** Git worktrees for parallel conflict resolution. File protection/denylists for YOLO mode. Cloud agents use isolated, ephemeral Ubuntu VMs.

### OpenAI Codex CLI
*   **Agent Capabilities:** Terminal-native autonomous coding agent. Capable of reading repos, editing, and executing terminal commands. Non-interactive `exec` mode for scripting.
*   **Tool Call Types:** File manipulation, shell command execution, web search, MCP server integrations.
*   **Execution Environments:** Local CLI execution and Codex Cloud (remote environments pre-loaded with repository state).
*   **Context & Memory Management:** Synchronized persistent context across local CLI and web dashboards.
*   **Human-in-the-Loop:** TUI (Terminal UI) for interactive approval of plans and diffs. Configurable "Approval Modes" (Auto, Read-only, Full Access).
*   **Multi-Agent Capabilities:** Supports parallel tool calls and cloud-delegated asynchronous tasks.
*   **Integration Surface:** Tightly integrated with ChatGPT account structure. Supports CI/CD pipelines via non-interactive exec commands.
*   **Isolation/Security Model:** Linux sandboxing using Bubblewrap (bwrap), macOS Seatbelt, and Windows restricted process tokens. Restricts filesystem access and network egress for shell tools.

---

## PART 2 — User Story Catalog

### 1. Core Coding Tasks
**Story ID:** CORE-1: Implement Feature with Tests
**Intent:** User wants to implement a new data fetching hook and write associated unit tests.
**Trigger:** User types: "Create a useUserData hook and tests for it."
**Execution Sequence:**
1. Agent uses `grep_search` or `list_dir` to find existing hooks and testing patterns.
2. Agent reads the existing API client file.
3. Agent creates `useUserData.ts`.
4. Agent creates `useUserData.test.ts`.
5. Agent runs `npm test` via shell command.
6. If test fails, agent reads output, edits file, and re-runs `npm test`.
**Human Touchpoints:** Agent presents a diff or test output and asks for confirmation to commit.
**State Characteristics:** Short-lived task, high frequency.
**Terminal State:** Both files exist, tests pass, code matches repository style.

### 2. Multi-step / Long-horizon Tasks
**Story ID:** LONG-1: Full Architecture Refactor
**Intent:** Migrate entire state management from Redux to Zustand across 50+ files.
**Trigger:** User types: "Migrate the app from Redux to Zustand."
**Execution Sequence:**
1. Agent creates an implementation plan.
2. Agent spawns a "Researcher" sub-agent to map all Redux dependencies.
3. Agent systematically updates files in batches, using `multi_replace_file_content`.
4. Agent runs type checkers and linters after each batch.
5. Agent resolves cascading type errors across distant files.
**Human Touchpoints:** User approves the initial migration plan. Agent pauses after major component clusters to show diffs.
**State Characteristics:** Hours-long task, spans multiple agent context compactions.
**Terminal State:** All Redux code removed, Zustand implemented, build passes.

### 3. Iterative Feedback Loops
**Story ID:** ITER-1: Visual UI Polish
**Intent:** User wants the agent to adjust the design of a newly created component.
**Trigger:** User visually selects elements in Cursor and says: "Make this card look more premium with glassmorphism."
**Execution Sequence:**
1. Agent reads current CSS/Tailwind classes.
2. Agent updates the specific file with new styles.
3. Agent saves the file, triggering a local dev server hot reload.
**Human Touchpoints:** User immediately sees the result in the browser, replies "No, less blur, darker border." Agent re-executes.
**State Characteristics:** Highly interactive, rapid execution loops (seconds).
**Terminal State:** User is satisfied with the visual outcome and stops providing feedback.

### 4. Session Interruption and Resumption
**Story ID:** PAUSE-1: Mid-Task Context Restoration
**Intent:** User stops working at the end of the day while the agent is halfway through a database migration.
**Trigger:** User closes the terminal/IDE. Returns next morning and opens it.
**Execution Sequence:**
1. Agent persists its current execution state, plan checklist, and recent memory.
2. Upon restart, agent loads the `.cursorrules` or `CLAUDE.md`.
3. Agent resumes from the exact checklist step, checking if any files changed overnight.
**Human Touchpoints:** Agent prompts: "I was in the middle of migrating the user schema. Should I continue?" User confirms.
**State Characteristics:** Paused state, requires durable persistence across process death.
**Terminal State:** Migration completed successfully after resumption.

### 5. Parallel / Background Tasks
**Story ID:** ASYNC-1: Background Documentation Generation
**Intent:** User wants to generate inline documentation for the entire project while continuing to write new code.
**Trigger:** User requests: "Generate JSDoc for all files in the background."
**Execution Sequence:**
1. Orchestrator delegates task to a Cloud Agent or local background agent.
2. Background agent creates an isolated Git worktree.
3. Agent iterates through files, adding documentation.
4. Agent commits changes and pushes a new branch.
5. Agent opens a Pull Request.
**Human Touchpoints:** User receives a notification that the PR is ready.
**State Characteristics:** Asynchronous, isolated state, long-running.
**Terminal State:** PR created with comprehensive documentation, no interference with user's local working directory.

### 6. Error and Recovery Flows
**Story ID:** ERR-1: YOLO Mode Build Failure
**Intent:** Agent attempts to upgrade a major dependency autonomously.
**Trigger:** User enables YOLO mode and types: "Upgrade Next.js to version 15 and fix all breaking changes."
**Execution Sequence:**
1. Agent updates `package.json` and runs `npm install`.
2. Agent runs `npm run build`. Build fails with 40 errors.
3. Agent reads the top errors, edits config files, and re-runs the build.
4. Agent gets stuck on a native binding error for 3 loops.
**Human Touchpoints:** Agent pauses and alerts: "I'm stuck resolving a native node-gyp error. Here are the logs." User steps in to fix it.
**State Characteristics:** High state mutation, potential for cyclic loops.
**Terminal State:** Build passes or user gracefully takes over.

### 7. User-side Mutations During Agent Execution
**Story ID:** MUT-1: Concurrent Edits
**Intent:** User spots a typo and fixes it manually while the agent is writing a test for the same file.
**Trigger:** User saves the file locally.
**Execution Sequence:**
1. Agent finishes generating the test and attempts to write to the file.
2. Sandbox/IDE detects a file hash mismatch or dirty state.
3. Agent receives a collision warning, re-reads the file, and merges its test into the updated content.
**Human Touchpoints:** Transparent to the user, or IDE highlights a potential merge conflict.
**State Characteristics:** Concurrent write detection required.
**Terminal State:** Both user's typo fix and agent's new test exist in the file.

### 8. Multi-agent / Sub-agent Workflows
**Story ID:** SUB-1: Parallel API Integration
**Intent:** Integrate Stripe and SendGrid simultaneously.
**Trigger:** User asks: "Add Stripe checkout and Sendgrid email confirmations."
**Execution Sequence:**
1. Main agent spawns Sub-agent A (Stripe) and Sub-agent B (SendGrid).
2. Sub-agent A uses web search to read Stripe docs, then writes billing code.
3. Sub-agent B reads SendGrid docs, writes notification code.
4. Both agents return summaries to Main agent.
5. Main agent integrates both into the main router.
**Human Touchpoints:** User only interacts with the Main agent's final integration report.
**State Characteristics:** Parallel context windows, branched execution.
**Terminal State:** Both APIs integrated, orchestrator completes the task.

### 9. External Tool Invocations
**Story ID:** EXT-1: Database Schema Query via MCP
**Intent:** Agent needs to write a SQL query but doesn't know the schema.
**Trigger:** Agent determines it needs database context.
**Execution Sequence:**
1. Agent invokes an MCP tool connected to PostgreSQL.
2. Agent queries `information_schema` to get table definitions.
3. Agent writes the application code using the correct column names.
**Human Touchpoints:** User may be prompted to authorize the MCP tool execution depending on trust settings.
**State Characteristics:** Cross-boundary API call.
**Terminal State:** Correct SQL code written without the user needing to provide the schema.

### 10. Sensitive or Permission-gated Operations
**Story ID:** PERM-1: Production Deployment Attempt
**Intent:** Agent reaches the end of a CI script and tries to push to production.
**Trigger:** Agent attempts to run `git push origin production` or `vercel --prod`.
**Execution Sequence:**
1. Classifier intercepts the command because it is not in the allowlist.
2. Execution is paused.
**Human Touchpoints:** System prompts the user: "The agent is trying to deploy to production. Approve?"
**State Characteristics:** High-stakes security boundary enforcement.
**Terminal State:** Command executes only if the user clicks "Approve".

### 11. Onboarding / First-run
**Story ID:** ONB-1: Codebase Indexing
**Intent:** Agent needs to build an understanding of a massive legacy codebase.
**Trigger:** User opens the project in Cursor/Claude Code for the first time.
**Execution Sequence:**
1. Agent runs `find` and `grep` commands to map directory structure.
2. Agent generates embeddings or creates a `CLAUDE.md` summary of architectural patterns.
**Human Touchpoints:** Agent presents the summary to the user for validation.
**State Characteristics:** Read-heavy, high compute/token usage, one-off initialization.
**Terminal State:** Project index/summary file is saved and ready for future sessions.

### 12. Debugging Sessions
**Story ID:** DBG-1: Production Log Analysis
**Intent:** User wants the agent to figure out why an endpoint is crashing in production.
**Trigger:** User pastes a Datadog log link or stack trace.
**Execution Sequence:**
1. Agent fetches the log content.
2. Agent uses `grep_search` to find the exact line in the source code causing the crash.
3. Agent analyzes the state leading up to the crash.
4. Agent proposes a fix and writes a regression test.
**Human Touchpoints:** Agent explains the root cause and asks if the user wants to apply the fix.
**State Characteristics:** Analytical, read-heavy, low mutation until the end.
**Terminal State:** Root cause identified, fix applied, test added.

---

## PART 3 — Sandboxing Requirements Derivation

### 1. Process and Execution Isolation
*   **REQ-ISO-1:** The sandbox MUST isolate agent-spawned child processes (e.g., shell commands) from the host environment to prevent arbitrary command execution vulnerabilities. *(Derived from: PERM-1, ERR-1)*
*   **REQ-ISO-2:** The sandbox SHOULD support nested namespaces or containers (e.g., Bubblewrap) to limit visibility of system processes to only those spawned by the agent. *(Derived from: CORE-1)*
*   **Failure mode if absent:** A malicious dependency or prompt injection could run `rm -rf /` or exfiltrate host environment variables (like AWS keys). Applies to both local and cloud environments.

### 2. Filesystem State Management
*   **REQ-FS-1:** The sandbox MUST restrict write access strictly to the project’s working directory and explicitly allowed cache directories. *(Derived from: ERR-1, ONB-1)*
*   **REQ-FS-2:** The sandbox MUST support Git worktrees or similar copy-on-write mechanisms to isolate filesystem mutations when running multiple background/parallel agents. *(Derived from: ASYNC-1, SUB-1)*
*   **Failure mode if absent:** Agents overwrite each other's files during parallel tasks, or accidentally modify system-level configurations (e.g., `~/.bashrc`). Applies to both local and cloud environments.

### 3. Network Access Control
*   **REQ-NET-1:** The sandbox MUST enforce network egress filtering, allowing access only to specific package manager domains (e.g., registry.npmjs.org), approved MCP servers, and explicitly permitted API endpoints. *(Derived from: EXT-1, PERM-1)*
*   **REQ-NET-2:** The sandbox SHOULD block access to local network IP ranges (e.g., 127.0.0.1, 169.254.169.254) unless explicitly authorized by the user for local dev server testing. *(Derived from: CORE-1, ITER-1)*
*   **Failure mode if absent:** An agent could be tricked into querying cloud instance metadata services or exfiltrating data to an attacker-controlled server. Critical for cloud-managed sandboxes.

### 4. Context and State Persistence
*   **REQ-STATE-1:** The sandbox MUST reliably serialize and persist the active session state, including uncompleted planner checklists and file indices, independent of the main process lifespan. *(Derived from: PAUSE-1)*
*   **Failure mode if absent:** User loses all agent progress and context if they close their laptop mid-task, requiring expensive token re-generation. Applies to both local desktop sandboxes and cloud.

### 5. Interrupt and Resume Semantics
*   **REQ-INT-1:** The sandbox MUST provide a mechanism to safely send interrupt signals (SIGINT) to runaway child processes (e.g., an infinite loop in a test runner) without killing the agent itself. *(Derived from: ERR-1)*
*   **REQ-INT-2:** The sandbox MUST be able to freeze a working directory state and resume it upon user command. *(Derived from: PAUSE-1)*
*   **Failure mode if absent:** Infinite loops drain compute resources or force the user to restart the entire session. Applies to both.

### 6. Concurrency and Conflict Resolution
*   **REQ-CON-1:** The sandbox MUST monitor files for external modifications (dirty state detection) and alert the agent to re-read a file before applying a write operation. *(Derived from: MUT-1)*
*   **REQ-CON-2:** The sandbox SHOULD employ file-level locking mechanisms when multi-agent orchestrators are writing to the same logical boundary. *(Derived from: SUB-1)*
*   **Failure mode if absent:** Silent overwrites of user edits, leading to loss of human-written code. Applies to local desktop sandboxes.

### 7. Error Propagation and Observability
*   **REQ-ERR-1:** The sandbox MUST capture standard output (stdout), standard error (stderr), and exit codes of all subprocesses and return them directly to the agent's context window. *(Derived from: CORE-1, ERR-1)*
*   **REQ-ERR-2:** The sandbox SHOULD limit the byte size of returned logs to prevent context window overflow (e.g., truncating massive Webpack build failures). *(Derived from: ERR-1)*
*   **Failure mode if absent:** Agents "hallucinate" success because they cannot see the failure output, leading to broken terminal states. Applies to both.

### 8. Security and Permission Enforcement
*   **REQ-SEC-1:** The sandbox MUST integrate with an external policy engine or classifier (the "Approval Mode") that intercepts command requests before they reach the OS shell. *(Derived from: PERM-1)*
*   **REQ-SEC-2:** The sandbox MUST NOT allow the agent to modify the sandbox's own configuration files or allowlist policies. *(Derived from: PERM-1)*
*   **Failure mode if absent:** Agents autonomously execute destructive actions without user consent. Critical for both local and cloud.

### 9. Resource Management
*   **REQ-RES-1:** The sandbox MUST enforce CPU, memory, and timeout limits on spawned commands to prevent local denial of service via poorly written code or recursive loops. *(Derived from: ERR-1)*
*   **REQ-RES-2:** The sandbox MUST perform strict cleanup of orphaned processes and temporary files upon task completion or termination. *(Derived from: ASYNC-1, PAUSE-1)*
*   **Failure mode if absent:** Background agents consume all system RAM or leave hanging node processes that block ports. Critical for cloud sandboxes.

### 10. Reproducibility and Auditability
*   **REQ-AUD-1:** The sandbox MUST maintain an append-only audit log of all file modifications, shell commands, and network requests made by the agent. *(Derived from: PERM-1, DBG-1)*
*   **REQ-AUD-2:** The sandbox SHOULD support creating checkpoint commits or snapshots before any multi-file rewrite to guarantee rollback capabilities. *(Derived from: LONG-1)*
*   **Failure mode if absent:** Users cannot trust the agent because they cannot verify what it did while running autonomously. Applies to both.

---
## Gaps & Limitations
- **Documentation Availability:** Future specific details (mid-2026) are synthesized from the rapidly evolving landscape of late-2024 to early-2026. Internal proprietary models (like exact context limit algorithms or internal threat models) are not fully public.
- **Enterprise Configurations:** Many platforms utilize customized enterprise configurations that may bypass standard security mechanisms outlined above (e.g., VPN-tethered agents), which are difficult to map without internal enterprise access.

## Conflicting Information / Caveats
- **Sandboxing Effectiveness:** There is conflicting consensus on whether Bubblewrap/containers are sufficient against advanced prompt injection. Some vendors claim "complete isolation," while security researchers emphasize that container breakouts remain a threat if the agent accesses sensitive MCP tools.
- **Autonomy vs. Approval:** Cursor heavily promotes "Auto-run / YOLO mode", while Claude Code emphasizes "Auto Mode" with stricter permission classifiers. The industry is split on default trust levels.

## Sources
1. Claude Code Official Documentation & Release Notes (Anthropic, 2026)
2. Cursor Blog: Cursor Agents and Composer 2.0 (Cursor, 2026)
3. OpenAI Codex CLI Repository & Usage Guides (OpenAI, 2026)
4. GitHub Security Lab: Agentic Sandbox Vulnerabilities
5. Various Community Sources: Reddit (r/LocalLLaMA, r/coding), Dev.to, and technical YouTube walkthroughs (Fireship, t3.gg, Matt Pocock - May 2026 window)
