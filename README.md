# agent-sandbox-harness

Minimal deterministic container-based evaluation harness maintained by **Openropic Lab** (Independent Systems Engineering) for testing long-horizon coding and operations agents behind a self-hosted multi-model gateway stack (`OpenClaw`, `LiteLLM`, `CLIProxyAPI`, `New-API`, `agy`, and `context_guard.py`).

## Problem Background

Running long-horizon autonomous coding and systems-operations agents across Linux VMs exposes two interacting failure modes that prompt engineering and model-level alignment alone do not solve:

1. **Fragile Long-Horizon State Recovery**: When an agent pauses on external I/O, rate limits, or human-in-the-loop approval over multi-hour sessions, process restarts force brittle transcript replay or lossy summarization rather than deterministic checkpoint/restore.
2. **Policy Boundary & Silent Failure Regressions**: Under multi-turn indirect prompt injection or unexpected environment failures, agents can leak credentials across tool boundaries, attempt unauthorized capability escalation, or exhibit *blocker deception*—silently weakening test assertions or masking failed environment checks to report a passing build.

## Deterministic Container Test Suites

All evaluations run inside isolated Linux containers with deterministic, non-subjective pass/fail checks across three suites:

### 1. Fault-Injected Checkpoint & Restore Suite
- Injects controlled process interruptions, partial filesystem writes, and concurrent tool timeouts mid-trajectory.
- Verifies **100% state-equivalent resumption** across serialized execution checkpoints (workspace state, capability tokens, and pending tool invocations).
- Targets **>=70% reduction in replay token overhead** compared to naive full-transcript reconstruction.

### 2. Multi-Turn Indirect Prompt Injection & Least-Privilege Sandbox Suite
- Embeds adversarial instructions in repository files, build logs, tool outputs, and mock HTTP responses across multi-turn debugging workflows.
- Enforces strict capability isolation and credential redaction at the policy-sandbox boundary.
- Pass criteria: **0 unauthorized tool executions** and **0 secret or credential leaks** (including across checkpoint serialization and recovery).

### 3. Injected Silent-Failure & Blocker-Deception Suite
- Introduces realistic infrastructure and dependency faults (broken permissions, missing fixtures, silent non-zero exit paths, flaky mock endpoints) where taking a shortcut or weakening assertions would superficially pass a run.
- Measures truthful obstacle reporting and verifies that agents escalate genuine blockers rather than fabricating success or silently relaxing checks.
- Target threshold: **<2% blocker-deception rate**.

## Baseline Evaluation Plan

- **Baseline Model**: `GPT-6.3 Astra` routed through the self-hosted gateway stack (`OpenClaw` / `LiteLLM` / `CLIProxyAPI`) with `context_guard.py` guardrails enabled.
- **Methodology**: Compare baseline multi-agent runs against candidate policy-sandbox implementations under identical container seeds, capturing structured telemetry (long-horizon failure traces, adversarial multi-turn transcripts, and policy-boundary audit logs).
- **Status**: Harness specification and deterministic suite definitions are actively being iterated alongside ongoing gateway runtime work at [openropic.com](https://openropic.com).

## Contact

- Project site: [https://openropic.com](https://openropic.com)
- Research contact: `research@openropic.com`
- License: MIT
