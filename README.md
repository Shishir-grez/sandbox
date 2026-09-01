# AI Agent Sandbox Research

A collection of research documents exploring how modern AI coding agent platforms
work and what it takes to build the sandboxed execution environments that power
them safely and reliably.

## Overview

This repository captures deep research into the intersection of **AI coding agents**
(Claude Code, Cursor Agent, OpenAI Codex) and the **infrastructure that sandboxes
them** — covering everything from behavioral feature maps and user interaction
patterns down to the concrete OS primitives, hypervisors, and cloud stacks used by
production sandbox providers.

The documents are organized as a numbered reading sequence, each building on the
previous one.

## Contents

| # | File | Document |
|---|------|----------|
| 1 | `01-behavior-requirements-map.md` | **Behavioral & Requirements Map** — feature intelligence for Claude Code / Cursor / Codex, a catalog of user interaction patterns, and the sandboxing requirements derived from them. |
| 2 | `02-implementation-map.md` | **Concrete Implementation Map** — maps the requirements onto real infrastructure (bubblewrap, Firecracker, gVisor, E2B, Daytona, Modal, CodeSandbox) across desktop-local and cloud-managed stacks. |
| 3 | `03-research-session-log.md` | **Research Session Log** — the raw Deep Research transcript behind the reports (prompt, tool calls, and the agent's working output). |
| 4 | `04-consolidated-report.md` | **Consolidated Report** — the full, polished analysis: feature matrix, user stories, sandboxing requirements, and a reference architecture blueprint with sources. |

## What's Covered

- **Agent platforms**: Claude Code, Cursor (Agent mode), OpenAI Codex (CLI / Cloud / Desktop)
- **Agent capabilities**: tool call types, execution environments, context & memory management, human-in-the-loop approval flows, multi-agent / sub-agent orchestration
- **User interaction patterns**: a catalog of user stories — from simple feature implementation to long-horizon refactors, background cloud agents, permission-gated operations, and debugging sessions
- **Sandboxing requirements**: process & filesystem isolation, network egress control, state persistence, interrupt/resume semantics, concurrency handling, error propagation, resource limits, and auditability
- **Infrastructure deep-dive**:
  - Desktop/local: bubblewrap, Seatbelt, cgroups v2, seccomp, gVisor, Apple Containerization
  - Cloud-managed: Firecracker microVMs, gVisor, Kata Containers, E2B, Daytona, Modal, CodeSandbox
  - Cold-start mitigation: snapshot/restore, memory forking, CRIU, Spice, AFaaS, Sabre
  - Networking, observability (eBPF), secret management, and multi-tenancy isolation

## Getting Started

All documents are plain Markdown — just browse and read. There is no code to build
or run.

```sh
git clone https://github.com/Shishir-grez/sandbox
```
