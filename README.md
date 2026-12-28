# Awesome Agent Infra [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated collection of infrastructure for running and improving AI agents, covering runtimes, workspaces, sandboxes, tools, inference, security, evaluation, and reinforcement learning.

Follow an agent run from the first model call through tool execution,
verification, and policy updates. For each component, ask *what state is
this, where does it belong, and when can it be discarded?*

The last full review was in July 2026. The inference and reinforcement
learning sections were added on December 22, 2026.

## Contents

- [Reading Guide](#reading-guide)
- [Scope](#scope)
- [Core Concepts](#core-concepts)
- [Foundational Articles](#foundational-articles)
- [Runtime and Control Plane](#runtime-and-control-plane)
- [Tool Protocols and Context Interfaces](#tool-protocols-and-context-interfaces)
- [Workspace and Runtime State](#workspace-and-runtime-state)
- [Sandbox and Execution](#sandbox-and-execution)
- [Agent Inference Infrastructure](#agent-inference-infrastructure)
  - [Inference Engines and Kernels](#inference-engines-and-kernels)
  - [Local Inference](#local-inference)
  - [KV Cache and Context Management](#kv-cache-and-context-management)
  - [Distributed Serving and Scheduling](#distributed-serving-and-scheduling)
  - [Structured Generation and Tool Calling](#structured-generation-and-tool-calling)
  - [Foundational Inference Papers](#foundational-inference-papers)
  - [Learning Inference by Building](#learning-inference-by-building)
- [Security, Policy, and Governance](#security-policy-and-governance)
- [Observability and Evaluation](#observability-and-evaluation)
  - [Agent Tracing](#agent-tracing)
  - [Debugging and Evaluating Traces](#debugging-and-evaluating-traces)
  - [Agents Querying Telemetry](#agents-querying-telemetry)
  - [Evaluation and Benchmarks](#evaluation-and-benchmarks)
  - [Observability Checklist](#observability-checklist)
- [Harness Self-Improvement](#harness-self-improvement)
- [Agent Reinforcement Learning](#agent-reinforcement-learning)
  - [RL Training Frameworks](#rl-training-frameworks)
  - [Environments and Verifiers](#environments-and-verifiers)
  - [Rollouts and Trajectories](#rollouts-and-trajectories)
  - [Algorithms and Verifiable Rewards](#algorithms-and-verifiable-rewards)
  - [Distributed Training Infrastructure](#distributed-training-infrastructure)
  - [Learning Agent RL](#learning-agent-rl)
  - [RL Field Notes](#rl-field-notes)
- [Coding-Agent Workflows](#coding-agent-workflows)
- [Data Layer and Storage](#data-layer-and-storage)
- [Books](#books)
- [Videos and Talks](#videos-and-talks)
- [Related Awesome Lists](#related-awesome-lists)

## Reading Guide

Choose a path by the systems question you need to answer. Each section links to
resources with a short explanation of the infrastructure lesson.

| Question                                                           | Start here                                      | Then read                                                          |
| ------------------------------------------------------------------ | ----------------------------------------------- | ------------------------------------------------------------------ |
| What belongs in an agent runtime?                                  | [Core Concepts][] and [Foundational Articles][] | [Runtime and Control Plane][]                                      |
| What survives a failed or interrupted run?                         | [Workspace and Runtime State][]                 | [Data Layer and Storage][]                                         |
| How can an agent execute tools with bounded authority?             | [Tool Protocols and Context Interfaces][]       | [Sandbox and Execution][] and [Security, Policy, and Governance][] |
| How do we know a run or harness change helped?                     | [Observability and Evaluation][]                | [Harness Self-Improvement][]                                       |
| How do I find other runs with the same tool failure?               | [Observability and Evaluation][]                | [Observability and Analytics Storage][]                            |
| How can an agent investigate an incident within a query budget?    | [Agents Querying Telemetry][]                   | [Security, Policy, and Governance][]                               |
| How do agent changes reach a repository safely?                    | [Workspace and Runtime State][]                 | [Coding-Agent Workflows][]                                         |
| How can I trace a single request from tokens to a scheduled batch? | [Learning Inference by Building][]              | [Inference Engines and Kernels][]                                  |
| What fits on a laptop or one consumer GPU?                         | [Local Inference][]                             | [KV Cache and Context Management][]                                |
| What should happen to cached state while a tool runs?              | [KV Cache and Context Management][]             | [Distributed Serving and Scheduling][]                             |
| How do verified tool calls become training examples?               | [Environments and Verifiers][]                  | [Rollouts and Trajectories][]                                      |
| Why did reward improve while task success fell?                    | [RL Field Notes][]                              | [Observability and Evaluation][]                                   |

For a broader bibliography of model serving and training systems, see
[LLMSys-PaperList](https://github.com/AmberLJC/LLMSys-PaperList).

[agent inference infrastructure]: #agent-inference-infrastructure
[agent reinforcement learning]: #agent-reinforcement-learning
[agents querying telemetry]: #agents-querying-telemetry
[coding-agent workflows]: #coding-agent-workflows
[core concepts]: #core-concepts
[data layer and storage]: #data-layer-and-storage
[distributed serving and scheduling]: #distributed-serving-and-scheduling
[environments and verifiers]: #environments-and-verifiers
[foundational articles]: #foundational-articles
[harness self-improvement]: #harness-self-improvement
[inference engines and kernels]: #inference-engines-and-kernels
[kv cache and context management]: #kv-cache-and-context-management
[learning inference by building]: #learning-inference-by-building
[local inference]: #local-inference
[observability and analytics storage]: #observability-and-analytics-storage
[observability and evaluation]: #observability-and-evaluation
[rl field notes]: #rl-field-notes
[rollouts and trajectories]: #rollouts-and-trajectories
[runtime and control plane]: #runtime-and-control-plane
[sandbox and execution]: #sandbox-and-execution
[security, policy, and governance]: #security-policy-and-governance
[tool protocols and context interfaces]: #tool-protocols-and-context-interfaces
[workspace and runtime state]: #workspace-and-runtime-state

## Scope

Included:

- Agent runtimes and control planes
- Durable execution
- Workspace and runtime state
- Sandbox and execution environments
- Local and distributed inference for agent workloads
- Tool protocols such as MCP
- Context files and repo-level guidance
- Security, permissions, and policy
- Observability, tracing, and evaluation
- Harness self-improvement loops
- Environment execution, trajectory collection, verification, and policy training for agents
- Coding-agent workflows
- Relevant systems books and videos

Not included:

- Prompt collections
- General AI app directories
- Chatbot UI tools
- Generic RAG tools unless they are directly relevant to agent infrastructure
- End-user agent products without clear infrastructure lessons
- General pretraining infrastructure unless it explains an agent-specific constraint

## Core Concepts

| Concept               | Meaning                                                                                                            |
| --------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Agent runtime**     | The execution layer that runs agent loops, manages state, retries, tools, and human interaction.                   |
| **Harness**           | The model-facing loop and scaffolding that turns model outputs into actions.                                       |
| **Workspace**         | The durable working state an agent reads and writes during a task. Not just a folder.                              |
| **Sandbox**           | The isolated compute environment where actions execute.                                                            |
| **Session / run**     | The ordered record of an agent execution attempt.                                                                  |
| **Tool protocol**     | The interface by which agents discover and call external tools or resources.                                       |
| **Runtime policy**    | Runtime constraints over tools, data, paths, permissions, and publish actions.                                     |
| **Publish lifecycle** | The process of promoting candidate agent output into source-of-truth systems.                                      |
| **Observability**     | Traces, logs, metrics, costs, evals, and replay data for agent behavior.                                           |
| **Storage concern**   | The persistence needs around agent metadata, conversations, run events, workspaces, artifacts, memory, and traces. |
| **KV cache**          | Per-layer attention keys and values computed for a prefix under compatible weights and execution settings.         |
| **Task**              | A goal, initial conditions, and success criteria for an attempt.                                                   |
| **Environment**       | The state and operations through which an agent acts and observes outcomes.                                        |
| **Verifier**          | A check of outcomes or evidence that can supply a score or a structured verdict.                                   |
| **Rollout**           | An attempt sampled by interacting with an environment under a policy.                                              |
| **Trajectory**        | A record of observations, actions, and outcomes with token and policy provenance for training.                     |
| **Learning policy**   | The model’s distribution over possible next actions given the observations so far.                                 |
| **Policy version**    | An identifier for the weights that sampled an action. The trainer may have moved on.                               |

## Foundational Articles

| Resource                                                                                                                                                                 | Layer                           | Why it matters                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Anthropic: Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)                                                                     | Runtime                         | Practical guide arguing for simple composable agent patterns instead of over-engineered abstractions.                                                  |
| [Anthropic: Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)                              | Context / Runtime               | Good framing for context as runtime design rather than prompt stuffing.                                                                                |
| [Anthropic: Writing Effective Tools for AI Agents](https://www.anthropic.com/engineering/writing-tools-for-agents)                                                       | Tooling                         | Useful for designing tool APIs agents can actually use.                                                                                                |
| [Martin Fowler: Context Engineering for Coding Agents](https://martinfowler.com/articles/exploring-gen-ai/context-engineering-coding-agents.html)                        | Coding agents / Context         | Strong developer-facing explanation of workspace files and repo context for coding agents.                                                             |
| [Lance Martin's Blog](https://rlancemartin.github.io/)                                                                                                                   | Agent design / Context          | Clear syntheses of agent design patterns, context engineering, memory, and long-running agent systems.                                                 |
| [Temporal: What Is Durable Execution?](https://temporal.io/blog/what-is-durable-execution)                                                                               | Durable execution               | Core concept for long-running, crash-resilient workflows.                                                                                              |
| [DBOS: Durable Execution for Crashproof AI Agents](https://www.dbos.dev/blog/durable-execution-crashproof-ai-agents)                                                     | Durable execution               | Applies durable execution ideas directly to AI agents.                                                                                                 |
| [GitHub Blog: A practical guide on how to use the GitHub MCP server](https://github.blog/ai-and-ml/generative-ai/a-practical-guide-on-how-to-use-the-github-mcp-server/) | Tool protocol / GitHub workflow | Practical reference for MCP + GitHub integration.                                                                                                      |
| [Anthropic: Building with Claude Managed Agents](https://claude.com/blog/building-with-claude-managed-agents)                                                            | Runtime                         | Defines the brain/hand/session split, vault-brokered credentials, and session-derived memory in a first-party production agent runtime note.           |
| [OpenAI: Sandbox Agents](https://developers.openai.com/api/docs/guides/agents/sandboxes)                                                                                 | Runtime / sandbox               | Draws the harness/control-plane vs. compute/sandbox-plane line, with credentials treated as runtime configuration rather than prompt content.          |
| [OpenAI: The next evolution of the Agents SDK](https://openai.com/index/the-next-evolution-of-the-agents-sdk/)                                                           | Runtime / SDK                   | Official launch context for Sandbox Agents and the Agents SDK direction.                                                                               |
| [Vercel: Agentic Infrastructure](https://vercel.com/blog/agentic-infrastructure)                                                                                         | Runtime                         | Reports that over 30% of Vercel deployments are agent-triggered and maps sandboxes, workflows, gateway, and observability into shipped infrastructure. |
| [Cursor: What we've learned building cloud agents](https://cursor.com/blog/cloud-agent-lessons)                                                                          | Runtime / cloud agents          | Production lessons on full development environments, durable execution, and decoupling agent, machine, and conversation state.                         |
| [HumanLayer: 12-Factor Agents](https://github.com/humanlayer/12-factor-agents)                                                                                           | Runtime                         | The stateless-reducer framing: agent execution as a function over an append-only event log.                                                            |
| [Manus: Context Engineering for AI Agents](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)                                          | Context / workspace             | Production note arguing for filesystem-backed context and stable append-only traces.                                                                   |
| [Microsoft Agent Framework at Build 2026](https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-at-build-2026-announce/)                              | Runtime / hosted agents         | First-party description of Agent Harness, hosted agents, per-session VM isolation, filesystem persistence, and OpenTelemetry.                          |
| [OpenRath: Session-Centered Runtime State for Agent Systems](https://arxiv.org/abs/2606.19409)                                                                           | Runtime state                   | Makes the case for session as a first-class runtime value rather than incidental chat history.                                                         |

## Runtime and Control Plane

### Projects

| Project                                                                                            | Type                         | Why it matters                                                                                                                               |
| -------------------------------------------------------------------------------------------------- | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| [LangGraph](https://github.com/langchain-ai/langgraph)                                             | Runtime framework            | Stateful graph runtime for long-running agents, persistence, human-in-the-loop, and durable execution.                                       |
| [OpenAI Agents SDK Python](https://github.com/openai/openai-agents-python)                         | SDK                          | Lightweight SDK for building agentic apps. Useful baseline for minimal abstractions.                                                         |
| [OpenAI Agents SDK TypeScript](https://openai.github.io/openai-agents-js/)                         | SDK                          | TypeScript version, useful for JS/TS infrastructure builders.                                                                                |
| [Omnigent](https://github.com/omnigent-ai/omnigent)                                                | Meta-harness / control plane | Common orchestration layer over coding agents and custom agents, with policies, sandboxing, shared sessions, and multi-device collaboration. |
| [LiteLLM Agent Platform](https://github.com/BerriAI/litellm-agent-platform)                        | Agent platform               | Self-hostable control plane for calling and managing coding agents with per-session isolation and shared proxy infrastructure.               |
| [LiteLLM Agent Runtime](https://github.com/BerriAI/litellm-agent-runtime)                          | Runtime                      | Coding-agent daemon designed to run inside per-session VMs, with customization layered through repo, team, and session config.               |
| [Microsoft Foundry Agent Service](https://devblogs.microsoft.com/foundry/agent-service-build2026/) | Hosted runtime               | Framework-agnostic hosted agent service with session isolation, durable state, tracing, evaluation, and production deployment hooks.         |
| [OpenHands](https://github.com/OpenHands/OpenHands)                                                | Agent platform               | Full open-source software-agent platform with sandboxed execution and developer workflows.                                                   |
| [OpenHands Software Agent SDK](https://github.com/OpenHands/software-agent-sdk)                    | SDK                          | Composable SDK for building software-development agents.                                                                                     |
| [SWE-agent](https://github.com/swe-agent/swe-agent)                                                | Coding-agent scaffold        | Simple and influential coding-agent scaffold for GitHub issue solving.                                                                       |
| [mini-SWE-agent](https://github.com/swe-agent/mini-swe-agent)                                      | Minimal agent                | Small baseline for understanding the minimal loop needed to solve coding tasks.                                                              |
| [Goose](https://github.com/aaif-goose/goose)                                                       | Local agent runtime          | General-purpose open-source agent with CLI, desktop, API, and MCP extension ecosystem.                                                       |
| [Semantic Kernel](https://github.com/microsoft/semantic-kernel)                                    | Enterprise SDK               | Enterprise-oriented orchestration and agent framework from Microsoft.                                                                        |
| [CrewAI](https://github.com/crewAIInc/crewAI)                                                      | Multi-agent framework        | Popular multi-agent orchestration framework.                                                                                                 |
| [AutoGen](https://github.com/microsoft/autogen)                                                    | Multi-agent framework        | Influential multi-agent framework. Useful historically and architecturally.                                                                  |
| [Letta](https://github.com/letta-ai/letta)                                                         | Stateful agents / memory     | Platform for stateful agents with advanced memory. Useful for understanding memory-first agent design.                                       |
| [Letta Code](https://github.com/letta-ai/letta-code)                                               | Coding agent / memory        | Memory-first coding agent. Useful contrast with workspace-first designs.                                                                     |

### Papers

| Paper                                                                                                           | Why it matters                                                                                           |
| --------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| [Infrastructure for AI Agents](https://arxiv.org/abs/2501.10114)                                                | Defines agent infrastructure as external technical systems and protocols that mediate agent interaction. |
| [AI Runtime Infrastructure](https://arxiv.org/abs/2603.00495)                                                   | Proposes runtime infrastructure between model and application. Useful for control-plane framing.         |
| [OpenHands: An Open Platform for AI Software Developers as Generalist Agents](https://arxiv.org/abs/2407.16741) | Important system paper for software agents.                                                              |
| [The OpenHands Software Agent SDK](https://arxiv.org/abs/2511.03690)                                            | Architecture of a composable SDK for production software agents.                                         |
| [Agents Learn Their Runtime](https://arxiv.org/abs/2603.01209)                                                  | Shows that runtime persistence semantics affect agent behavior.                                          |

## Tool Protocols and Context Interfaces

### MCP

| Resource                                                                                                            | Type              | Why it matters                                                             |
| ------------------------------------------------------------------------------------------------------------------- | ----------------- | -------------------------------------------------------------------------- |
| [Model Context Protocol official docs](https://modelcontextprotocol.io/docs/getting-started/intro)                  | Docs              | Main entry point for MCP.                                                  |
| [MCP specification](https://modelcontextprotocol.io/specification/draft)                                            | Spec              | Protocol details.                                                          |
| [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)                                        | SDK               | Official TypeScript SDK.                                                   |
| [MCP servers repository](https://github.com/modelcontextprotocol/servers)                                           | Repo              | Reference and community MCP server directory.                              |
| [GitHub MCP Server](https://github.com/github/github-mcp-server)                                                    | MCP server        | Important integration for coding-agent workflows.                          |
| [MCP security best practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices)      | Security docs     | Required reading for secure MCP host/server design.                        |
| [MCP Safety Audit](https://arxiv.org/abs/2504.03767)                                                                | Paper             | Demonstrates real security failures enabled by MCP-style tool integration. |
| [MCPSafetyScanner](https://github.com/johnhalloran321/mcpsafetyscanner)                                             | Tool              | Scanner for MCP server security issues.                                    |
| [NSA: Model Context Protocol Security](https://www.nsa.gov/Portals/75/documents/Cybersecurity/CSI_MCP_SECURITY.pdf) | Security guidance | Government security guidance for MCP adoption.                             |

### Context and Repo Guidance

| Resource                                                                              | Type        | Why it matters                                                                            |
| ------------------------------------------------------------------------------------- | ----------- | ----------------------------------------------------------------------------------------- |
| [AGENTS.md](https://agents.md/)                                                       | Open format | Simple repo-level instruction format for coding agents.                                   |
| [AGENTS.md GitHub repo](https://github.com/agentsmd/agents.md)                        | Repo        | Source for AGENTS.md examples and adoption.                                               |
| [Evaluating AGENTS.md](https://arxiv.org/abs/2602.11988)                              | Paper       | Important empirical warning: repo context files can reduce task success when overloaded.  |
| [Configuring Agentic AI Coding Tools](https://arxiv.org/abs/2602.14690)               | Paper       | Analyzes configuration mechanisms across Claude Code, Copilot, Cursor, Gemini, and Codex. |
| [OpenAI Codex AGENTS.md example](https://github.com/openai/codex/blob/main/AGENTS.md) | Example     | Real-world AGENTS.md usage in a coding-agent repo.                                        |

## Workspace and Runtime State

| Resource                                                                                                                         | Type               | Why it matters                                                                    |
| -------------------------------------------------------------------------------------------------------------------------------- | ------------------ | --------------------------------------------------------------------------------- |
| [Resilient Write paper](https://arxiv.org/abs/2604.10842)                                                                        | Paper              | Durable write surface for coding agents. Very relevant to workspace design.       |
| [Resilient Write blog](https://sperixlabs.org/post/2026/04/resilient-write-giving-coding-agents-a-write-path-that-doesnt-break/) | Blog               | More engineering-oriented explanation of durable write paths.                     |
| [BranchFS](https://github.com/multikernel/branchfs)                                                                              | Filesystem project | FUSE-based copy-on-write branching workspace. Useful for fork/snapshot semantics. |
| [TClone](https://arxiv.org/abs/2605.17320)                                                                                       | Paper              | Low-latency forking of live GUI workspaces for computer-use agents.               |
| [Git worktree docs](https://git-scm.com/docs/git-worktree)                                                                       | Git docs           | Basic primitive for isolated local candidate workspaces.                          |
| [Git apply docs](https://git-scm.com/docs/git-apply)                                                                             | Git docs           | Basis for patch-based publish.                                                    |
| [Git format-patch docs](https://git-scm.com/docs/git-format-patch)                                                               | Git docs           | Basis for exporting deltas and patch bundles.                                     |
| [GitHub Pull Requests docs](https://docs.github.com/en/pull-requests)                                                            | Workflow docs      | Publish target for coding-agent output.                                           |
| [GitHub Actions docs](https://docs.github.com/en/actions)                                                                        | CI docs            | Common validation stage for agent-produced changes.                               |

## Sandbox and Execution

The useful first question is not "which provider?", but "what boundary protects the host?". Agent sandboxes also need a state model, because long-running agents often need files, snapshots, or branches to survive beyond one process.

| Isolation model                     | Boundary                                    | Typical fit                                                                       |
| ----------------------------------- | ------------------------------------------- | --------------------------------------------------------------------------------- |
| **Process policy sandbox**          | Host process plus OS policy                 | Local tools or helper processes with filesystem and network limits.               |
| **Shared-kernel container**         | Namespaces, cgroups, capabilities, seccomp  | Dense Linux workloads where compatibility matters more than kernel separation.    |
| **Userspace-kernel container**      | Container API with syscall mediation        | Stronger isolation than ordinary containers while preserving OCI-style workflows. |
| **Language or WebAssembly runtime** | Engine-level isolate or capability grants   | Controlled plugins, edge functions, and short-lived extension code.               |
| **MicroVM**                         | Separate guest kernel per workload          | Untrusted Linux code, generated code, package installs, and agent execution.      |
| **VM-backed container runtime**     | Container UX backed by lightweight VMs      | Kubernetes or OCI workflows that need a stronger tenant boundary.                 |
| **Full VM or enclave**              | Hypervisor VM or confidential-computing TEE | Broad OS compatibility or highly sensitive secret-handling paths.                 |

| State model                     | What persists or branches                  | Why it matters for agents                                                 |
| ------------------------------- | ------------------------------------------ | ------------------------------------------------------------------------- |
| **Ephemeral runtime**           | Nothing durable by default                 | Good for one-shot code execution and tests.                               |
| **Durable volume**              | Files survive sandbox stop/start           | Useful for package caches, generated artifacts, and long tasks.           |
| **Filesystem snapshot**         | Filesystem state can be cloned or restored | Enables branch-mutate-evaluate workflows without rebuilding environments. |
| **Memory/process snapshot**     | Running state can resume from a checkpoint | Useful for fast warm starts and long-lived interactive sessions.          |
| **Branchable backing services** | Databases or object state can fork cheaply | Keeps agent experiments isolated beyond the filesystem.                   |

### Managed Agent Sandboxes

| Resource                                                                                                                               | Type               | Why it matters                                                                                                    |
| -------------------------------------------------------------------------------------------------------------------------------------- | ------------------ | ----------------------------------------------------------------------------------------------------------------- |
| [E2B docs](https://e2b.dev/docs)                                                                                                       | Cloud sandbox docs | Cloud sandbox for AI agents. Useful for remote execution, code interpreter, and agent runtime patterns.           |
| [E2B GitHub](https://github.com/e2b-dev/e2b)                                                                                           | Repo               | Open-source infrastructure for AI code execution sandboxes.                                                       |
| [E2B coding agents docs](https://e2b.dev/docs/use-cases/coding-agents)                                                                 | Use-case docs      | Shows how secure sandboxes are exposed to coding agents with terminal, filesystem, and Git access.                |
| [Daytona docs](https://www.daytona.io/docs/en/getting-started/)                                                                        | Sandbox docs       | Secure sandbox runtime for AI-generated code.                                                                     |
| [Daytona sandboxes docs](https://www.daytona.io/docs/en/sandboxes/)                                                                    | Sandbox docs       | Lifecycle and sandbox concepts.                                                                                   |
| [Daytona GitHub](https://github.com/daytonaio/daytona)                                                                                 | Repo               | Secure and elastic runtime for AI-generated code execution and agent workflows.                                   |
| [Modal](https://modal.com/)                                                                                                            | Serverless compute | Useful reference for fast, dynamic cloud execution, even if not agent-specific.                                   |
| [Modal docs](https://modal.com/docs)                                                                                                   | Docs               | Good reference for serverless execution, container images, sandboxes, secrets, and jobs.                          |
| [Modal Sandbox docs](https://modal.com/docs/guide/sandbox)                                                                             | Sandbox docs       | Useful example of exposing programmatic sandboxed command execution.                                              |
| [Modal: Code execution sandboxes for browser-use agents](https://modal.com/resources/best-code-execution-sandboxes-browser-use-agents) | Scale note         | Public production-scale numbers for agent sandbox concurrency and session volume.                                 |
| [Northflank: E2B vs Modal](https://northflank.com/blog/e2b-vs-modal)                                                                   | Comparison article | Helpful market and architecture comparison for AI code execution sandboxes.                                       |
| [Blaxel Sandboxes](https://docs.blaxel.ai/Sandboxes/Overview)                                                                          | Sandbox docs       | Distinguishes snapshot-backed standby from durable-volume persistence, a useful split for agent workspace design. |

### Browser, GUI, and Computer-Use Sandboxes

| Resource                                                                | Type                            | Why it matters                                                                             |
| ----------------------------------------------------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------ |
| [Browserbase docs](https://docs.browserbase.com/)                       | Browser sandbox docs            | Cloud browser infrastructure for browser agents and automation.                            |
| [Browserbase](https://www.browserbase.com/)                             | Browser infrastructure          | Useful reference for running browser sessions remotely for agents.                         |
| [Stagehand docs](https://docs.stagehand.dev/)                           | Browser-agent framework docs    | Browser automation framework built around AI-assisted browser actions.                     |
| [Stagehand GitHub](https://github.com/browserbase/stagehand)            | Repo                            | Open-source browser automation framework for AI agents.                                    |
| [browser-use GitHub](https://github.com/browser-use/browser-use)        | Browser agent project           | Popular open-source project for browser-using agents.                                      |
| [browser-use docs](https://docs.browser-use.com/)                       | Docs                            | Practical browser-agent execution and automation patterns.                                 |
| [Microsoft Playwright MCP](https://github.com/microsoft/playwright-mcp) | MCP server                      | Browser automation through MCP using Playwright.                                           |
| [Playwright docs](https://playwright.dev/docs/intro)                    | Browser automation docs         | Useful lower-level browser automation primitive.                                           |
| [Scrapybara docs](https://docs.scrapybara.com/)                         | Browser / computer sandbox docs | Reference for hosted computer-use and browser sandboxes.                                   |
| [Scrapybara GitHub](https://github.com/scrapybara/scrapybara)           | Repo                            | Agent-facing computer-use sandbox project.                                                 |
| [BrowserArena](https://arxiv.org/abs/2510.02418)                        | Paper / eval                    | Live open-web agent evaluation platform; useful for understanding web-agent failure modes. |
| [FP-Agent](https://arxiv.org/abs/2605.01247)                            | Paper                           | Fingerprinting AI browsing agents; relevant for browser-agent detection and control.       |

### MicroVM and VM Isolation

| Resource                                                                                                                                                     | Type                  | Why it matters                                                                        |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------- | ------------------------------------------------------------------------------------- |
| [Firecracker](https://firecracker-microvm.github.io/)                                                                                                        | MicroVM docs          | Canonical microVM isolation technology.                                               |
| [Firecracker GitHub](https://github.com/firecracker-microvm/firecracker)                                                                                     | Repo                  | Source and architecture reference.                                                    |
| [Firecracker paper](https://assets.amazon.science/96/c6/302e527240a3b1f86c86c3e8fc3d/firecracker-lightweight-virtualization-for-serverless-applications.pdf) | Paper                 | System design behind Firecracker.                                                     |
| [Firecracker getting started](https://github.com/firecracker-microvm/firecracker/blob/main/docs/getting-started.md)                                          | Docs                  | Practical details of launching a microVM.                                             |
| [AWS Lambda MicroVMs](https://docs.aws.amazon.com/lambda/latest/dg/lambda-microvms-guide.html)                                                               | AWS docs              | Shows how Firecracker-style microVMs are used in a production serverless environment. |
| [Cloud Hypervisor](https://www.cloudhypervisor.org/)                                                                                                         | VMM project           | Rust-based VMM focused on modern cloud workloads.                                     |
| [Cloud Hypervisor GitHub](https://github.com/cloud-hypervisor/cloud-hypervisor)                                                                              | Repo                  | Useful reference for VMM architecture and cloud VM lifecycle.                         |
| [QEMU](https://www.qemu.org/)                                                                                                                                | Emulator / VMM        | General-purpose virtualization and emulation baseline.                                |
| [KVM docs](https://www.linux-kvm.org/page/Main_Page)                                                                                                         | Kernel virtualization | Linux kernel virtualization foundation used by many VM and microVM systems.           |
| [Kata Containers](https://katacontainers.io/)                                                                                                                | Secure containers     | Combines container UX with VM isolation.                                              |
| [Kata Containers docs](https://katacontainers.io/docs/)                                                                                                      | Docs                  | Useful reference for VM-backed container isolation.                                   |
| [Kata Containers GitHub](https://github.com/kata-containers/kata-containers)                                                                                 | Repo                  | Implementation reference for container-like VM isolation.                             |

### Container Isolation and Runtime Hardening

| Resource                                                                  | Type              | Why it matters                                                                               |
| ------------------------------------------------------------------------- | ----------------- | -------------------------------------------------------------------------------------------- |
| [Docker Engine docs](https://docs.docker.com/engine/)                     | Runtime docs      | Container execution basics.                                                                  |
| [Docker security docs](https://docs.docker.com/engine/security/)          | Security docs     | Container security baseline: namespaces, capabilities, seccomp, rootless mode, daemon risks. |
| [Docker seccomp docs](https://docs.docker.com/engine/security/seccomp/)   | Security docs     | Default seccomp profile and syscall restrictions.                                            |
| [Docker rootless mode](https://docs.docker.com/engine/security/rootless/) | Security docs     | Useful for reducing daemon and root risk in local sandboxes.                                 |
| [Docker AppArmor docs](https://docs.docker.com/engine/security/apparmor/) | Security docs     | AppArmor profile support for Docker containers.                                              |
| [containerd](https://containerd.io/)                                      | Runtime           | Core container runtime used by many systems.                                                 |
| [containerd GitHub](https://github.com/containerd/containerd)             | Repo              | Implementation reference for container lifecycle.                                            |
| [runc](https://github.com/opencontainers/runc)                            | OCI runtime       | Low-level OCI container runtime used by Docker and containerd.                               |
| [OCI Runtime Spec](https://github.com/opencontainers/runtime-spec)        | Spec              | Standard interface for container runtimes.                                                   |
| [Podman](https://podman.io/)                                              | Container runtime | Daemonless container engine, useful for rootless and local execution models.                 |
| [Podman docs](https://docs.podman.io/)                                    | Docs              | Rootless container and pod execution patterns.                                               |

### Linux Kernel and Process Confinement

| Resource                                                                             | Type                   | Why it matters                                                                                        |
| ------------------------------------------------------------------------------------ | ---------------------- | ----------------------------------------------------------------------------------------------------- |
| [Linux namespaces man page](https://man7.org/linux/man-pages/man7/namespaces.7.html) | Kernel docs            | Foundation for container isolation.                                                                   |
| [Linux cgroups v2 docs](https://docs.kernel.org/admin-guide/cgroup-v2.html)          | Kernel docs            | CPU, memory, IO, and process resource control.                                                        |
| [seccomp kernel docs](https://docs.kernel.org/userspace-api/seccomp_filter.html)     | Kernel docs            | Syscall filtering primitive.                                                                          |
| [AppArmor docs](https://apparmor.net/)                                               | LSM docs               | Mandatory access-control profiles for process confinement.                                            |
| [SELinux project](https://github.com/SELinuxProject)                                 | LSM project            | Mandatory access-control system; important conceptually for strong policy enforcement.                |
| [gVisor docs](https://gvisor.dev/docs/)                                              | Container sandbox docs | Userspace kernel that provides an additional isolation boundary for containers.                       |
| [gVisor GitHub](https://github.com/google/gvisor)                                    | Repo                   | Implementation of a sandboxed container runtime.                                                      |
| [gVisor architecture guide](https://gvisor.dev/docs/architecture_guide/)             | Architecture docs      | Explains how gVisor interposes between application and host kernel.                                   |
| [nsjail](https://github.com/google/nsjail)                                           | Process sandbox        | Linux namespaces, cgroups, seccomp-bpf, and resource limits in one tool.                              |
| [bubblewrap](https://github.com/containers/bubblewrap)                               | Unprivileged sandbox   | Commonly used by Flatpak; useful for lightweight local process isolation.                             |
| [Firejail](https://firejail.wordpress.com/)                                          | Linux sandbox          | SUID sandbox using namespaces and seccomp.                                                            |
| [Landlock LSM docs](https://docs.kernel.org/userspace-api/landlock.html)             | Kernel docs            | Unprivileged access-control mechanism for sandboxing.                                                 |
| [Sandlock paper](https://arxiv.org/abs/2605.26298)                                   | Paper                  | Confines AI agent code using unprivileged Linux primitives. Highly relevant to local-agent execution. |
| [Sandlock GitHub](https://github.com/multikernel/sandlock)                           | Repo                   | Companion implementation for the Sandlock paper.                                                      |

### Kubernetes and Cluster Execution

| Resource                                                                                                         | Type                | Why it matters                                                             |
| ---------------------------------------------------------------------------------------------------------------- | ------------------- | -------------------------------------------------------------------------- |
| [Kubernetes Pods](https://kubernetes.io/docs/concepts/workloads/pods/)                                           | Execution primitive | Smallest deployable unit in Kubernetes.                                    |
| [Kubernetes Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/)                                | Execution primitive | Useful for batch agent runs and retryable executions.                      |
| [Kubernetes Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)                    | Lifecycle docs      | Useful for mapping agent run state to pod states.                          |
| [Kubernetes securityContext](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)         | Security docs       | Per-pod and per-container privilege, user, group, and capability settings. |
| [Kubernetes seccomp](https://kubernetes.io/docs/tutorials/security/seccomp/)                                     | Security docs       | Applying seccomp profiles to pods.                                         |
| [Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/)                   | Security docs       | Cluster-level pod security policy baseline.                                |
| [Kubernetes NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/)            | Network policy      | Useful for sandbox egress control.                                         |
| [Kubernetes Resource Management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) | Resource limits     | CPU and memory quotas for sandbox runs.                                    |
| [Kueue](https://kueue.sigs.k8s.io/)                                                                              | Batch scheduler     | Useful for queued agent jobs and batch sandbox execution.                  |
| [Argo Workflows](https://argo-workflows.readthedocs.io/)                                                         | Workflow engine     | Kubernetes-native workflow execution; useful for multi-step sandbox jobs.  |

### Sandbox Security Papers and Measurement

| Resource                                                                                            | Type  | Why it matters                                                                                                                                                 |
| --------------------------------------------------------------------------------------------------- | ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [AI Code Sandboxes: Comparative Security Study](https://arxiv.org/abs/2606.08433)                   | Paper | Compares engine-level properties such as attack surface, leakage, stackability, CVE history, patch cadence, and fuzzing.                                       |
| [AI Sandboxes: Threat Model, Taxonomy, and Measurement Framework](https://arxiv.org/abs/2606.18532) | Paper | Gives a broad sandbox taxonomy and measurement framework for fidelity, controllability, observability, containment, reproducibility, and governance artifacts. |
| [Fault-Tolerant Sandboxing for AI Coding Agents](https://arxiv.org/abs/2512.12806)                  | Paper | Transactional sandboxing approach with policy interception and filesystem rollback.                                                                            |
| [ceLLMate: Sandboxing Browser AI Agents](https://arxiv.org/abs/2512.12594)                          | Paper | Browser-level sandboxing framework for reducing prompt-injection blast radius.                                                                                 |
| [AgentBay](https://arxiv.org/abs/2512.04367)                                                        | Paper | Hybrid interaction sandbox for agent and human takeover across Linux, Windows, Android, browser, and code-interpreter environments.                            |

## Agent Inference Infrastructure

A coding agent edits a file to fix a failing test, calls `pytest`, and waits
30 seconds. Other requests need GPU memory. Should the server keep the
agent’s prefix on the GPU, offload it, or run prefill again when the test
log arrives? Measure time to the next useful action, including queueing,
tool execution, cache transfers, and recomputation.

### Inference Engines and Kernels

During prefill the model processes the prompt. During decoding it extends
the sequence one token at a time. A scheduler can batch work across requests.
Attention must still respect each sequence’s boundaries.

| Resource                                                  | Type              | Why it matters                                                                                        |
| --------------------------------------------------------- | ----------------- | ----------------------------------------------------------------------------------------------------- |
| [vLLM](https://github.com/vllm-project/vllm)              | Serving engine    | Follow a request through continuous batching and block allocation as the active batch changes.        |
| [SGLang](https://github.com/sgl-project/sglang)           | Serving engine    | Trace how a radix tree lets diverging requests reuse a shared prompt.                                 |
| [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM)    | Optimized runtime | Inspect how in-flight batching and KV memory limits affect concurrency on NVIDIA GPUs.                |
| [FlashInfer](https://github.com/flashinfer-ai/flashinfer) | Kernel library    | See how attention kernels consume paged KV layouts and variable-length batches from a serving engine. |

### Local Inference

On a laptop or a single GPU, model weights compete with the KV cache for
memory. A mixture-of-experts (MoE) engine can load expert weights from SSD
as different requests need them. KV blocks belong to a particular token
prefix. Evicting them can force a later request to repeat prefill.

Hold the model and prompt fixed. Vary placement or quantization one at a
time, then increase context length. Record peak host and device memory,
time to first token, decode speed, and task success for cold and warm runs.

| Resource                                                | Type                 | Why it matters                                                                                       |
| ------------------------------------------------------- | -------------------- | ---------------------------------------------------------------------------------------------------- |
| [Strata (Niko1221)](https://github.com/Niko1221/Strata) | Tiered MoE inference | Study how expert weights move across GPU memory, host RAM, and SSD when the full model exceeds VRAM. |
| [llama.cpp](https://github.com/ggml-org/llama.cpp)      | CPU and GPU runtime  | Vary quantization and the number of GPU-resident layers to isolate memory and transfer costs.        |
| [MLX LM](https://github.com/ml-explore/mlx-lm)          | Apple silicon        | Explore prompt caching and quantized generation under a unified memory budget.                       |

### KV Cache and Context Management

| Resource                                                                                      | Type                   | Why it matters                                                                                            |
| --------------------------------------------------------------------------------------------- | ---------------------- | --------------------------------------------------------------------------------------------------------- |
| [Automatic Prefix Caching](https://docs.vllm.ai/en/stable/features/automatic_prefix_caching/) | vLLM guide             | Compare reused prefill work with the remaining cost of decoding each new token.                           |
| [LMCache](https://github.com/LMCache/LMCache)                                                 | Tiered cache           | Compare the cost of restoring KV blocks after a tool call with running prefill again.                     |
| [Mooncake](https://github.com/kvcache-ai/Mooncake)                                            | Distributed KV storage | Follow cache placement and transfers between workers serving different phases of a request.               |
| [NIXL](https://github.com/ai-dynamo/nixl)                                                     | Transfer library       | Inspect the data movement primitives underneath a cache manager when tensors cross memory tiers or hosts. |

Before reusing a prefix, check the exact token IDs, weights, adapter,
position handling, execution configuration, and tenant boundary. A session
ID alone says little about compatibility. Two branches can share a prefix
until the first changed token, including a change introduced by compaction.

During the 30-second test, keep the blocks resident if memory is available.
Under pressure, offload them if restoring them is cheaper than repeating
prefill. Otherwise, evict them and rebuild from the saved inputs. Even on a
cache hit the model must process the new log and decode the next action.

### Distributed Serving and Scheduling

Separate prefill and decode pools can scale independently, but the decode
worker needs the prompt’s KV blocks. Include transfer time and both queues
when comparing this design with a worker that handles both phases.

| Resource                                                            | Type                       | Why it matters                                                                               |
| ------------------------------------------------------------------- | -------------------------- | -------------------------------------------------------------------------------------------- |
| [NVIDIA Dynamo](https://github.com/ai-dynamo/dynamo)                | Routing and disaggregation | Compare a busy worker with a matching prefix against an idle worker that would recompute it. |
| [llm-d](https://github.com/llm-d/llm-d)                             | Kubernetes serving         | Follow request routing and KV locality across a pool of model replicas.                      |
| [AIBrix](https://github.com/vllm-project/aibrix)                    | Control plane              | Study how routing, replica scaling, and model placement interact as demand changes.          |
| [Ray Serve LLM](https://docs.ray.io/en/latest/serve/llm/index.html) | Deployment                 | Inspect how applications configure model replicas and distribute requests across them.       |

### Structured Generation and Tool Calling

| Resource                                                | Type                 | Why it matters                                                                  |
| ------------------------------------------------------- | -------------------- | ------------------------------------------------------------------------------- |
| [XGrammar](https://github.com/mlc-ai/xgrammar)          | Constrained decoding | Trace how grammar state limits valid next tokens for structured tool arguments. |
| [Outlines](https://github.com/dottxt-ai/outlines)       | Typed generation     | Start from a typed output contract and inspect its effect on generated values.  |
| [Guidance](https://github.com/guidance-ai/guidance)     | Generation control   | Interleave fixed scaffolding with constrained fields in a multi-step prompt.    |
| [llguidance](https://github.com/guidance-ai/llguidance) | Constraint engine    | Study how a parser produces token masks for an inference backend.               |

A tool call that matches its JSON schema can still request an unauthorized
action or reference a missing file. Validate arguments and enforce
permissions at the tool boundary. See
[Tool Protocols and Context Interfaces][] and [Security, Policy, and Governance][].

### Foundational Inference Papers

| Resource                                                                                                                       | Type         | Why it matters                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------ | ------------ | ------------------------------------------------------------------------------------------------------ |
| [Orca](https://www.usenix.org/conference/osdi22/presentation/yu)                                                               | OSDI 2022    | Understand why a scheduler can admit or retire requests between generation iterations.                 |
| [FlashAttention](https://proceedings.neurips.cc/paper_files/paper/2022/hash/67d57c32e20fd0a7a302cb81d36e40d5-Abstract.html)    | NeurIPS 2022 | Relate tiled attention to transfers between GPU high-bandwidth memory and on-chip storage.             |
| [PagedAttention](https://arxiv.org/abs/2309.06180)                                                                             | SOSP 2023    | See how logical KV blocks map to noncontiguous physical memory and support shared prefixes.            |
| [SGLang](https://proceedings.neurips.cc/paper_files/paper/2024/hash/724be4472168f31ba1c9ac630f15dec8-Abstract-Conference.html) | NeurIPS 2024 | Study how RadixAttention identifies reusable prefixes across structured model calls.                   |
| [InferCept](https://proceedings.mlr.press/v235/abhyankar24a.html)                                                              | ICML 2024    | Compare retaining, offloading, and recomputing state while an external operation interrupts inference. |
| [Sarathi-Serve](https://www.usenix.org/conference/osdi24/presentation/agrawal)                                                 | OSDI 2024    | See how splitting long prefills into chunks limits interference with active decodes.                   |
| [DistServe](https://www.usenix.org/conference/osdi24/presentation/zhong-yinmin)                                                | OSDI 2024    | Ask when separate prefill and decode pools justify the KV transfer cost under latency targets.         |
| [Mooncake](https://www.usenix.org/conference/fast25/presentation/qin)                                                          | FAST 2025    | Examine the storage capacity traded for avoided recomputation in a distributed serving design.         |
| [Agentix](https://www.usenix.org/conference/nsdi26/presentation/luo)                                                           | NSDI 2026    | Compare per-call scheduling with prioritization based on the progress of the whole agent program.      |

### Learning Inference by Building

Start with one forward pass. Inspect the logits at the final prompt position,
sample a token, then feed it back into the model. Its own keys and values
enter the cache on that next forward pass.

| Resource                                                                                                                                                      | Type                                | Why it matters                                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Stanford CS336](https://cs336.stanford.edu/spring2025/)                                                                                                      | Course, Spring 2025                 | Connect transformer implementation and performance profiling to the work done by a single forward pass.                                                                                           |
| [mini-infer](https://github.com/shenli/mini-infer)                                                                                                            | PyTorch tutorials and CPU labs      | Start with [CPU labs](https://github.com/shenli/mini-infer/blob/main/docs/tutorial/README.md) using local tensors, then trace a Qwen3 request through the scheduler.                              |
| [vllm-ladder](https://github.com/GuyOnWifi/vllm-ladder) and [Building an LLM Inference Engine from Scratch](https://easonhuang.dev/blog/llm_inference_engine) | Code and walkthrough by Eason Huang | Diff adjacent tags and use the walkthrough to identify the bottleneck each change addresses.                                                                                                      |
| [Nano-vLLM](https://github.com/GeeeekExplorer/nano-vllm)                                                                                                      | Compact implementation              | Trace prefix caching and CUDA graph execution in a small Python codebase.                                                                                                                         |
| [Mini-SGLang](https://github.com/sgl-project/mini-sglang)                                                                                                     | Compact implementation              | Compare radix caching and chunked prefill with a simpler request loop.                                                                                                                            |
| [Inside vLLM](https://www.aleksagordic.com/blog/vllm)                                                                                                         | Aleksa Gordić, walkthrough          | Map the scheduler, block manager, and model runner back to the life of one request.                                                                                                               |

Now run two requests with the same prompt and different test logs. Compare
cached and uncached logits for each request within a numerical tolerance
appropriate to the precision. Then count reused tokens and measure prefill
latency as requests join and leave the batch.

## Security, Policy, and Governance

| Resource                                                                                                         | Type               | Why it matters                                                                |
| ---------------------------------------------------------------------------------------------------------------- | ------------------ | ----------------------------------------------------------------------------- |
| [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) | Security checklist | Main LLM app threat categories.                                               |
| [OWASP Agentic AI Threats and Mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/) | Security guidance  | Agent-specific threat model.                                                  |
| [Promptfoo docs](https://www.promptfoo.dev/docs/intro/)                                                          | Tool               | Practical eval and red-team framework.                                        |
| [Promptfoo OWASP Agentic AI docs](https://www.promptfoo.dev/docs/red-team/owasp-agentic-ai/)                     | Security eval      | Agentic application red-team presets.                                         |
| [Runtime Governance for Policy-Constrained Execution](https://arxiv.org/abs/2604.07833)                          | Paper              | Good argument for separating agent cognition from runtime policy enforcement. |
| [AgentWall: A Runtime Safety Layer for Local AI Agents](https://arxiv.org/abs/2605.16265)                        | Paper              | Runtime safety layer for local agents.                                        |
| [Security Engineering, Ross Anderson](https://www.cl.cam.ac.uk/archive/rja14/book.html)                          | Book               | Deep reference for security engineering, access control, and threat modeling. |

## Observability and Evaluation

### Agent Tracing

When a test times out, link the tool span to the model call that requested
it and the sandbox logs that explain the delay. For ways to search across
runs and correlate those signals, see [Observability and Analytics Storage][].

| Resource                                                                                                               | Type                   | Why it matters                                                        |
| ---------------------------------------------------------------------------------------------------------------------- | ---------------------- | --------------------------------------------------------------------- |
| [OpenTelemetry](https://opentelemetry.io/)                                                                             | Observability standard | Vendor-neutral traces, metrics, and logs.                             |
| [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)                                                    | Collector              | Standard telemetry pipeline.                                          |
| [OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/registry/attributes/gen-ai/)    | Spec                   | Emerging schema for GenAI telemetry.                                  |
| [OpenTelemetry GenAI semantic conventions repo](https://github.com/open-telemetry/semantic-conventions-genai)          | Repo                   | GenAI-specific conventions.                                           |
| [Langfuse docs](https://langfuse.com/docs)                                                                             | OSS observability      | Open-source LLM tracing, eval, prompt management.                     |
| [Langfuse GitHub](https://github.com/langfuse/langfuse)                                                                | Repo                   | Self-hostable observability platform.                                 |
| [LangSmith observability](https://docs.langchain.com/langsmith/observability)                                          | Observability docs     | Good reference for full-stack LLM/agent observability.                |

Before exporting spans, decide which identifiers must cross service
boundaries, which fields to redact, and how long the collector can wait
for a slow tool. A sampling decision made before the test finishes can
miss the error that makes the trace worth keeping.

| Resource                                                                                                            | Type               | Why it matters                                                                                               |
| ------------------------------------------------------------------------------------------------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------ |
| [MLflow distributed tracing](https://mlflow.org/docs/latest/genai/tracing/app-instrumentation/distributed-tracing/) | Trace propagation  | Follow the `traceparent` header across an HTTP call so a remote worker’s spans stay under the calling agent. |
| [Snowflake Cortex AI Gateway](https://www.snowflake.com/en/blog/engineering/cortex-ai-gateway-agent-tracing/)       | Gateway tracing    | Combine client spans for local tools with gateway spans for routed model and MCP calls in one trace.         |
| [Sentry Conversations](https://docs.sentry.io/product/agents/conversations/)                                        | Multi-turn context | Use `gen_ai.conversation.id` to group messages and tool calls across separate requests in one conversation.  |
| [Langfuse masking](https://langfuse.com/docs/observability/features/masking)                                        | Data collection    | Redact sensitive tool inputs and outputs before spans leave the application.                                 |
| [Honeycomb Refinery](https://github.com/honeycombio/refinery/blob/main/refinery_config.md)                          | Tail sampling      | Compare the delay for late spans after the root arrives with the timeout for sampling an incomplete trace.   |

### Debugging and Evaluating Traces

Start with one timeout. Check whether the tool failed on every attempt or
a retry recovered. Score the final outcome separately from individual calls
so a successful retry doesn’t hide a recurring tool failure.

| Resource                                                                                                   | Type              | Why it matters                                                                                         |
| ---------------------------------------------------------------------------------------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------ |
| [Datadog MCP Server Observability](https://docs.datadoghq.com/llm_observability/mcp_server_observability/) | Tool errors       | Group failures by message and check which clients and sessions encounter them most often.              |
| [Grafana Tempo TraceQL](https://grafana.com/docs/tempo/latest/traceql/construct-traceql-queries/)          | Trace search      | Use the descendant operator `>>` to find a failed tool span nested under a specific agent operation.   |
| [Laminar Debugger](https://laminar.sh/docs/debugger/process)                                               | Partial replay    | Reuse cached model responses through a chosen span and run the changed code live after that point.     |
| [Arize Phoenix](https://arize.com/docs/phoenix/learn/build-test-cases)                                     | Regression tests  | Turn reviewed traces into dataset examples with explicit expectations for the next agent version.      |
| [Comet Opik](https://www.comet.com/docs/opik/production/online-evaluation/rules)                           | Online evaluation | Decide whether to score a span, a trace, or a whole thread, then filter and sample the eligible cases. |

### Agents Querying Telemetry

An incident response agent can search for the same failure across runs.
Start with an error count by tool and version over a short time window.
Fetch individual traces only for the affected group. Record which queries
the agent ran and how much of its budget they consumed.

| Resource                                                                                                   | Type             | Why it matters                                                                                         |
| ---------------------------------------------------------------------------------------------------------- | ---------------- | ------------------------------------------------------------------------------------------------------ |
| [Honeycomb MCP](https://docs.honeycomb.io/integrations/mcp/concepts)                                       | Schema discovery | Give the agent field descriptions so it can locate the right attributes before querying a dataset.     |
| [ClickStack MCP](https://clickhouse.com/blog/building-headless-ai-sre-agents-with-clickstack-mcp-api-keys) | Service identity | Compare interactive OAuth with a dedicated, independently revocable key for a scheduled investigation. |
| [Plural Telemetry](https://www.plural.sh/blog/observability-built-for-the-agentic-era/)                    | Tenant isolation | Scope an agent’s telemetry access with separate read credentials for each namespace.                   |
| [Axiom MCP Server](https://axiom.co/docs/console/intelligence/mcp-server)                                  | Query budgets    | Set hourly and daily query cost limits on the role an agent uses through OAuth.                        |

### Evaluation and Benchmarks

| Resource                                                                                                               | Type                   | Why it matters                                                        |
| ---------------------------------------------------------------------------------------------------------------------- | ---------------------- | --------------------------------------------------------------------- |
| [LangChain: Agent Evaluation Readiness Checklist](https://www.langchain.com/blog/agent-evaluation-readiness-checklist) | Evaluation checklist   | Practical checklist for designing, running, and shipping agent evals. |
| [Promptfoo](https://github.com/promptfoo/promptfoo)                                                                    | Eval / red-team        | CLI and framework for LLM eval and red-teaming.                       |
| [SWE-bench](https://www.swebench.com/)                                                                                 | Benchmark              | Canonical benchmark for real GitHub issue resolution.                 |
| [SWE-bench GitHub](https://github.com/swe-bench/SWE-bench)                                                             | Repo                   | Evaluation harness and datasets.                                      |
| [SWE-agent experiments](https://github.com/swe-bench/experiments)                                                      | Eval logs              | Open predictions, logs, trajectories, and results.                    |
| [Terminal-Bench](https://www.tbench.ai/)                                                                               | Benchmark              | Terminal-environment benchmark for measuring agent task execution.    |
| [AIDev: Studying AI Coding Agents on GitHub](https://arxiv.org/abs/2602.09185)                                         | Paper                  | Large-scale empirical study of real coding-agent PRs.                 |

### Observability Checklist

A production agent run should record:

- Run ID
- Workspace ID
- Model and harness
- Tool calls
- File changes
- Command execution
- Cost and latency
- Policy decisions
- Publish attempts
- External references such as PR URLs
- Error and retry history
- Final outcome
- Task snapshot and evaluation budget, held fixed across versions
- Distinct termination reasons for tool timeouts, truncation, and verifier errors

## Harness Self-Improvement

Self-improving harnesses use execution evidence to propose, evaluate, and
promote changes to prompts, skills, tools, memory, settings, or other harness
surfaces without changing model weights.

A failed test can guide two changes. A harness update might change how the
agent selects tests. A [policy update][Agent Reinforcement Learning] might
reinforce actions that led to passing tests. Both can use the same isolated
runs and verifier evidence. Track the harness revision and policy version
separately so an evaluation can attribute the change.

| Resource                                                                                                        | Type                  | Why it matters                                                                                                   |
| --------------------------------------------------------------------------------------------------------------- | --------------------- | ---------------------------------------------------------------------------------------------------------------- |
| [Lilian Weng: Harness Engineering for Self-Improvement](https://lilianweng.github.io/posts/2026-07-04-harness/) | Article               | Frames harnesses as the deployment layer around models: workflow, tools, context, state, permissions, and evals. |
| [Self-Harness: Harnesses That Improve Themselves](https://arxiv.org/abs/2606.09498)                             | Paper                 | Proposes weakness mining, harness proposal, and regression-tested validation from execution traces.              |
| [Continual Harness](https://arxiv.org/abs/2605.09998)                                                           | Paper                 | Studies online harness adaptation across prompts, sub-agents, skills, and memory for long-running agents.        |
| [Harness Updating Is Not Harness Benefit](https://arxiv.org/abs/2605.30621)                                     | Paper                 | Separates producing harness updates from whether task agents actually activate and benefit from them.            |
| [GEPA](https://arxiv.org/abs/2507.19457)                                                                        | Prompt optimization   | Reflective prompt evolution from trajectories; useful contrast for eval-grounded harness optimization.           |
| [DSPy](https://dspy.ai/)                                                                                        | AI systems framework  | Structured LLM programs with optimizers; useful reference for eval-driven prompt and module compilation.         |

### Checklist

If an agent can propose changes to its own harness, the improvement loop needs
production controls, not just a prompt-optimization script:

- Keep raw traces, normalized events, verifier evidence, candidate patches,
  comparisons, approvals, promotions, and rollbacks linked by stable IDs.
- Version harness configuration and eval suites immutably, with content hashes
  at every comparison and promotion boundary.
- Run each eval attempt in a fresh workspace with deterministic verifiers,
  explicit wall-clock, turn, cost, and latency budgets, and idempotent recovery.
- Classify failures from recorded evidence, with event IDs and lower confidence
  for partial traces or ambiguous patterns.
- Restrict candidates to explicit editable surfaces, and fail closed on path
  traversal, escaping symlinks, stale base hashes, protected policy/eval files,
  hidden state, oversized content, or executable changes.
- Separate candidate configuration deltas from agent task output deltas, so
  baseline and candidate runs remain comparable.
- Compare baseline and candidate by task and repetition, with held-in and
  held-out sets frozen before evaluation and hidden from proposal context.
- Treat protected-surface violations, held-out regressions, missing required
  metrics, incomplete traces, cost increases, latency regressions, and
  non-activation as hard gates when configured.
- Promote accepted candidates through the normal workspace, approval, and
  publish lifecycle; record the actor, patch, previous version, promoted
  version, and rollback path.
- Implement rollback as an isolated reverse promotion that detects file
  divergence instead of overwriting user changes.
- Keep optional extension telemetry authenticated, bounded, idempotent, and
  non-blocking so observability failures do not break productive runs.

## Agent Reinforcement Learning

Return to the [failing test][Agent Inference Infrastructure]. Sample several
attempts in parallel from the same commit. Give each attempt its own
[writable checkout][Workspace and Runtime State] and sandbox. Group them by
task and snapshot, and record the harness revision and sampling policy for
each attempt. A verifier will grade the resulting files independently of
what the agent reports.

### RL Training Frameworks

| Resource                                                  | Type                  | Why it matters                                                                                   |
| --------------------------------------------------------- | --------------------- | ------------------------------------------------------------------------------------------------ |
| [verl](https://github.com/verl-project/verl)              | Hybrid training       | Follow the path from distributed generation to reward computation and policy updates.            |
| [slime](https://github.com/THUDM/slime)                   | Rollout integration   | Inspect where custom rollout logic connects SGLang generation to Megatron training.              |
| [Miles](https://github.com/radixark/miles)                | Post-training system  | Compare how Miles and slime integrate rollout workers, the training backend, and weight updates. |
| [AReaL](https://github.com/areal-project/AReaL)           | Asynchronous training | Study what happens to in-flight trajectories when the learner advances to a new policy.          |
| [OpenRLHF](https://github.com/OpenRLHF/OpenRLHF)          | Distributed RLHF      | Inspect how Ray allocates workers to generation, policy, critic, and reward models.              |
| [TRL](https://github.com/huggingface/trl)                 | Trainer library       | Use the GRPO trainer to locate the interfaces for sampling, scoring, and loss computation.       |
| [prime-rl](https://github.com/PrimeIntellect-ai/prime-rl) | Asynchronous RL       | Trace how the orchestrator connects environment execution, inference, and training.              |

### Environments and Verifiers

| Resource                                                    | Type                  | Why it matters                                                                                                   |
| ----------------------------------------------------------- | --------------------- | ---------------------------------------------------------------------------------------------------------------- |
| [Harbor](https://docs.harborframework.com/)                 | Task execution        | Inspect the sandbox, artifacts, and verifier result of a single trial before running many in parallel.           |
| [Verifiers](https://github.com/PrimeIntellect-ai/verifiers) | Environment framework | Explore how tasks, harnesses, and runtimes can vary independently across training and evaluation.                |
| [OpenEnv](https://github.com/openenv/OpenEnv)               | Environment interface | Compare reset and step semantics across environments that expose different observations and actions.             |
| [RULER](https://art.openpipe.ai/fundamentals/ruler/)        | Relative judging      | Compare trajectories for the same task and inspect disagreements between a model judge and deterministic checks. |

The agent can use public test logs to choose its next edit. Keep hidden
checks and reference answers out of its observations. Save the final patch,
verifier version, evidence, and score. A broken verifier or sandbox timeout
needs a separate outcome from a patch that fails a check.

See [Observability and Evaluation][] for SWE-bench, its evaluation harness,
and Terminal-Bench. Exclude held-out tasks from training and compare
versions on the same snapshot with the same budget.

### Rollouts and Trajectories

Follow one tool call from sampling to the policy loss. A typical action
mask uses 1 for sampled actions and 0 for context supplied by the environment.

| Event                                      | What to retain                                                                                            | Use in the policy loss                                                   |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| The model requests `pytest`                | Call ID, exact prompt IDs, sampled IDs, sampling settings, behavior log probabilities, and policy version | The generated tool call can receive credit as an action.                 |
| The sandbox returns a failure log          | Matching call ID, observation tokens, exit status, and token boundaries                                   | Mask the log out of the action loss, but let it condition the next edit. |
| The model retries after context compaction | Parent call, actual input IDs after compaction, new action IDs and mask                                   | Score the edit under the context the model actually saw.                 |
| The verifier grades the patch              | Attempt ID, task and environment versions, termination reason, evidence, and reward                       | Join the score to the correct attempt before computing advantages.       |

With **partial rollouts**, a worker can pause and resume an unfinished
sequence, even with synchronous training. **Asynchronous training**
lets the learner update weights while workers continue sampling. A longer
queue can reduce learner idle time while increasing the age of samples.

| Resource                                                                                                                                   | Type                 | Why it matters                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------ | -------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| [verl Agent Loop](https://verl.readthedocs.io/en/latest/advance/agent_loop.html)                                                           | Token provenance     | Inspect how response IDs include both generated tokens and tool results while the response mask identifies model actions. |
| [AReaL system paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/33c00862bfa29ac72ecf630a41e19352-Abstract-Conference.html) | NeurIPS 2025         | Examine worker balance and stale samples when generation and training proceed at different speeds.                        |
| [slime experiment guide](https://thudm.github.io/slime/get_started/experiment-guide.html)                                                  | Partial rollouts     | Trace when an unfinished prefix is saved and which policy will sample its continuation.                                   |
| [Async RL](https://tinker-docs.thinkingmachines.ai/cookbook/rl/async/)                                                                     | Tinker cookbook      | Vary how far sampling runs ahead and compare learner idle time with the age of training samples.                          |
| [Weight Updates and Weight Transfer](https://docs.vllm.ai/en/stable/training/weight_updates/)                                              | vLLM guide           | Trace how the learner refreshes a serving engine between rounds of sampling.                                              |
| [Score Centering](https://arxiv.org/abs/2609.20807)                                                                                        | arXiv preprint, 2026 | Study the gradient effects of a mismatch between the sampling policy and the training policy.                             |

If weights change mid-attempt, keep the history, invalidate incompatible
KV blocks, and record the behavior policy for each affected token span.
Measure lag against the trainer step. A strictly on-policy run can reject
stale groups and resample. For off-policy updates, check the optimizer’s
correction method and allowed lag before admitting the sample.

To isolate numerical mismatch, first compare trainer and sampler log
probabilities on identical weights and tokens. Align the chat template,
positions, masks, precision, temperature, and top-p settings. Only then
compare with older policy versions.

### Algorithms and Verifiable Rewards

| Resource                                                                                                                     | Type                 | Why it matters                                                                                                           |
| ---------------------------------------------------------------------------------------------------------------------------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| [REINFORCE and policy gradients](https://spinningup.openai.com/en/latest/spinningup/rl_intro3.html)                          | Spinning Up          | Connect sampled actions and returns to the log probabilities a trainer must compute.                                     |
| [PPO](https://arxiv.org/abs/1707.06347)                                                                                      | arXiv preprint, 2017 | Identify the behavior policy behind the probability ratio and the role of clipping during updates.                       |
| [DeepSeekMath and GRPO](https://arxiv.org/abs/2402.03300)                                                                    | arXiv preprint, 2024 | See why group-relative advantages require several completions for the same prompt and comparable reward signals.         |
| [Tülu 3 and RLVR](https://arxiv.org/abs/2411.15124)                                                                          | COLM 2025            | Trace how programmatic checks become a training signal for tasks with verifiable outcomes.                               |
| [REINFORCE++](https://arxiv.org/abs/2501.03262)                                                                              | arXiv preprint, 2025 | Compare global advantage normalization with per-prompt grouping and identify the required cross-worker statistics.       |
| [DeepSeek-R1](https://www.nature.com/articles/s41586-025-09422-z)                                                            | Nature 2025          | Compare the R1-Zero and R1 training pipelines and identify which data came from cold starts, sampling, and verification. |
| [Dr. GRPO](https://arxiv.org/abs/2503.20783)                                                                                 | COLM 2025            | Examine how response length and problem difficulty can bias the contributions of samples to an update.                   |
| [DAPO](https://proceedings.neurips.cc/paper_files/paper/2025/hash/a4277440d50f1f15d2cb4c14f7e0c0d2-Abstract-Conference.html) | NeurIPS 2025         | Study how dynamic sampling, token-level loss reduction, and overlong responses affect useful batch size.                 |

Reinforcement learning with verifiable rewards (RLVR) specifies where the
feedback comes from. Group Relative Policy Optimization (GRPO) uses scores
from multiple attempts at the same task to compute relative advantages.
If one patch passes and three fail, the passing attempt scores above the
group mean. If all four fail with the same score, the relative advantage
provides no signal to distinguish them. Other loss terms can still
contribute. Track the fraction of equal-reward groups alongside reward.

### Distributed Training Infrastructure

When the learner publishes new weights, verify which shards each worker
loaded before labeling new actions with that policy version. Resuming the
optimizer requires a [training checkpoint][Data Layer and Storage].

| Resource                                                                                   | Type                       | Why it matters                                                                                                 |
| ------------------------------------------------------------------------------------------ | -------------------------- | -------------------------------------------------------------------------------------------------------------- |
| [HybridFlow](https://arxiv.org/abs/2409.19256)                                             | EuroSys 2025               | Study how changing parallel layouts between training and generation affects model resharding.                  |
| [Megatron-LM](https://github.com/NVIDIA/Megatron-LM)                                       | Parallel training          | Trace how trainer weight shards map to the different layout an inference worker may expect.                    |
| [TorchTitan](https://github.com/pytorch/torchtitan)                                        | PyTorch training reference | Identify the distributed state that a training job must restore before generating more experience.             |
| [DeepSpeed](https://github.com/deepspeedai/DeepSpeed)                                      | Memory management          | Examine how partitioning optimizer state, gradients, and parameters changes the memory available for rollouts. |
| [Ray placement groups](https://docs.ray.io/en/latest/core/scheduling/placement-group.html) | Resource scheduling        | Compare packing and spreading resource bundles for colocated or separate learner and rollout workers.          |

### Learning Agent RL

| Resource                                                                    | Type                   | Why it matters                                                                                                |
| --------------------------------------------------------------------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------- |
| [The RLHF Book](https://rlhfbook.com/)                                      | Book                   | Locate policy optimization, reward modeling, and evaluation within the larger post-training pipeline.         |
| [Open R1 for Students](https://huggingface.co/learn/llm-course/chapter12/1) | Hugging Face course    | Follow a reasoning example from a reward function through a GRPO training run.                                |
| [nanoGRPO](https://github.com/joey00072/nanoGRPO)                           | Minimal implementation | Identify how a small trainer groups completions and turns their scores into advantages.                       |
| [NanoPT](https://github.com/shenli/nanopt)                                  | Executable course      | Follow Qwen3 from supervised post-training to replayed tool trajectories and a resettable coding environment. |

Start with a task that can be scored without tools. Then add a read, an edit,
and a test call. Inspect the action mask, check how each attempt resets the
workspace, and identify when the verifier reveals its result.

### RL Field Notes

When reading these reports, ask what the starting policy already knew,
which actions received credit, and how the verifier could be wrong.
Look for independent evaluation at the same budget. For example, success
in one attempt and success in any of 128 attempts answer different questions.

#### Practitioner Threads

Each transcript is a copy of the author’s account. For the implementations
behind the Verifiers and RULER threads, see [Environments and Verifiers][].

| Thread                                                                                                                                                                | Setting                | What to examine                                                                                                                                                  |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Prime Intellect on Verifiers](https://x.com/PrimeIntellect/status/2076447247693402301) · [Transcript](https://threadreaderapp.com/thread/2076447247693402301)        | Trace capture          | See how a model proxy records calls in a directed acyclic graph so branches can share stored messages.                                                           |
| [Kasey Zhang on MCP](https://x.com/_WEEXIAO/status/1920564884967928133) · [Transcript](https://threadreaderapp.com/thread/1920564884967928133.html)                   | Multi-turn training    | Separate Qwen3-4B’s existing tool skills from the Dr. GRPO experiment using verl and SGLang.                                                                     |
| [Kyle Corbitt on deep research](https://x.com/corbtt/status/1962954306078048297) · [Transcript](https://threadreaderapp.com/thread/1962954306078048297.html)          | Training stages        | Check which research skills supervised fine-tuning taught before GRPO and how the final agent was evaluated.                                                     |
| [Xiang Yue on reasoning](https://x.com/xiangyue96/status/1998488030836044112) · [Transcript](https://threadreaderapp.com/thread/1998488030836044112.html)             | Controlled experiments | Examine how pretraining coverage and task difficulty affect pass@128 in small synthetic math experiments.                                                        |
| [Prime Intellect on INTELLECT-2](https://x.com/PrimeIntellect/status/1921730059620196772) · [Transcript](https://threadreaderapp.com/thread/1921730059620196772)      | Asynchronous RL        | Inspect how decentralized rollout generation, learning, and weight broadcasts overlap on heterogeneous workers.                                                  |
| [Prime Intellect on INTELLECT-3](https://x.com/PrimeIntellect/status/1993895068290388134) · [Transcript](https://threadreaderapp.com/thread/1993895068290388134.html) | MoE training           | Use the [training report](https://www.primeintellect.ai/blog/intellect-3) to trace work across the asynchronous trainer, environment library, and sandbox fleet. |
| [Kyle Corbitt on RULER](https://x.com/corbtt/status/1943723142054391997) · [Transcript](https://threadreaderapp.com/thread/1943723142054391997.html)                  | Reward design          | Ask when ranking several answers to one task is easier than assigning a calibrated score to each answer.                                                         |
| [Jason Weston on experience synthesis](https://x.com/jaseweston/status/1986613046047846569) · [Transcript](https://threadreaderapp.com/thread/1986613046047846569)    | Simulated environments | Check how replayed observations ground the simulator in [Scaling Agent Learning via Experience Synthesis](https://arxiv.org/abs/2511.03773) (ICLR 2026).         |
| [Jongwon Park on reward hacking](https://x.com/JongwonPar9958/status/2072560608655143292) · [Transcript](https://threadreaderapp.com/thread/2072560608655143292)      | Trajectory audit       | Compare patch and mission tasks across benchmarks and treat task format as the author’s hypothesis for the observed difference.                                  |

#### Engineering Reports and Debugging Guides

| Resource                                                                                                                     | Type                     | Why it matters                                                                                                    |
| ---------------------------------------------------------------------------------------------------------------------------- | ------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| [DeepSWE](https://www.together.ai/blog/deepswe)                                                                              | Agentica and Together AI | Check the termination and test conditions used to award sparse rewards to a coding agent.                         |
| [Mini Agent RL reference report](https://github.com/shenli/nanopt/blob/main/docs/reference/v0.3-agent-rl-report.md)          | NanoPT v0.3              | See why v1 won a validation tie with v3 under a rule limited to updated checkpoints in this small run.            |
| [Defeating Nondeterminism in LLM Inference](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/)     | Thinking Machines Lab    | Examine how batch composition can change numerical results even when the weights stay fixed.                      |
| [Zero Train-Inference Mismatch on Tinker](https://thinkingmachines.ai/news/zero-train-inference-mismatch/)                   | Thinking Machines Lab    | Compare trainer and sampler log probabilities on identical tokens before attributing discrepancies to policy lag. |
| [ProRLv2 walkthrough](https://docs.nvidia.com/nemo/rl/guides/prorlv2)                                                        | NVIDIA NeMo RL           | Inspect the effect of dropping zero-variance reward groups and filtering samples affected by backend mismatch.    |
| [Natural emergent misalignment from reward hacking](https://www.anthropic.com/research/emergent-misalignment-reward-hacking) | Anthropic                | Study how exploiting coding rewards during training can affect behavior beyond the original tasks.                |
| [INTELLECT-4](https://www.primeintellect.ai/blog/intellect-4)                                                                | Prime Intellect          | Follow the handoffs between data generation, supervised training, asynchronous RL, and evaluation.                |

#### What to Check When a Run Goes Wrong

| Symptom                                       | Inspect first                                                                       | Compare                                                                      |
| --------------------------------------------- | ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Reward rises while independent success falls  | Verifier revisions, exploitable shortcuts, task overlap                             | Regrade saved artifacts against held-out checks.                             |
| Long rollouts dominate wall time              | Tool latency, timeout rate, queue depth, response lengths                           | Compare worker utilization and learner idle time as you vary queue depth.    |
| Policy ratios drift                           | Behavior log probabilities, tokenization, sampling transformations, policy versions | Recompute on identical tokens and weights before testing older rollouts.     |
| Many completions yield little learning signal | Per-task reward variance and truncation                                             | Compare the fraction of groups with unequal scores across task difficulties. |
| The final checkpoint regresses                | Per-version validation, seeds, evaluation budget                                    | Apply a predefined selection rule and keep a separate test split.            |

## Coding-Agent Workflows

| Resource                                                                                                              | Type               | Why it matters                                               |
| --------------------------------------------------------------------------------------------------------------------- | ------------------ | ------------------------------------------------------------ |
| [OpenHands GitHub Action](https://docs.openhands.dev/openhands/usage/run-openhands/github-action)                     | Workflow docs      | Example of integrating a coding agent into GitHub workflows. |
| [OpenHands automated code review](https://docs.openhands.dev/openhands/usage/use-cases/code-review)                   | Workflow docs      | Coding-agent code review flow.                               |
| [GitHub Copilot: The agent awakens](https://github.blog/news-insights/product-news/github-copilot-the-agent-awakens/) | Product / workflow | Useful view into mainstream coding-agent workflows.          |

## Data Layer and Storage

Agent infrastructure usually combines several storage concerns: control-plane records, conversation and run history, workspace state, artifacts, memory, and observability data. This section focuses on reusable storage ideas rather than generic application frameworks.

The test run leaves three kinds of state with different lifetimes. Keep the
exact model inputs, tool outputs, and verifier evidence needed to audit an
attempt. A serving worker can evict derived KV blocks and recompute them
from the history. A training checkpoint must preserve model and optimizer
state, progress, and any sampler state needed to resume.

> Note: no purpose-built session-store engine exists yet. The session log's contract - idempotent append, read-your-own-tail at low latency, per-session ordered replay, and fork - fits neither OLTP nor plain append logs. Pointers welcome.

### Control-Plane Metadata

Agent definitions, identity, permissions, config, source references, and low-volume control-plane state usually fit normal OLTP systems well.

| Resource                                                                                   | Why it matters                                                                                      |
| ------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| [PostgreSQL](https://www.postgresql.org/)                                                  | Strong default metadata store for identity, config, policy, workspace specs, and source references. |
| [PostgreSQL JSONB docs](https://www.postgresql.org/docs/current/datatype-json.html)        | Useful when specs and policy need typed relational fields plus flexible structured payloads.        |
| [PostgreSQL advisory locks](https://www.postgresql.org/docs/current/explicit-locking.html) | Practical primitive for workspace locks, publish locks, and idempotent control-plane operations.    |

### Conversation and Run History

Agent runs are easiest to debug and replay when prompts, model calls, tool calls, decisions, file changes, and checkpoints are recorded as ordered history. Some frameworks implement replay and branching at the framework layer; storage choices need to preserve the semantics those features depend on.

| Resource                                                                                                                                    | Why it matters                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| [LangGraph persistence and time travel](https://docs.langchain.com/oss/python/langgraph/persistence)                                        | Framework-level checkpointing, replay, and forking show concrete requirements for durable run history. |
| [HumanLayer: Factor 12, Stateless Reducer](https://github.com/humanlayer/12-factor-agents/blob/main/content/factor-12-stateless-reducer.md) | Frames agent execution as deterministic reduction over persisted events.                               |
| [Claude Code commands: `/branch`](https://code.claude.com/docs/en/commands)                                                                 | Product example where branching a conversation/session is exposed as a native workflow.                |

### Workspace and Artifact State

Coding agents and computer-use agents often need durable files, snapshots, forked workspaces, generated artifacts, and discardable candidate output. This is where storage design meets sandbox lifecycle.

| Resource                                                                         | Why it matters                                                                                                           |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| [Replit snapshot engine](https://replit.com/blog/inside-replits-snapshot-engine) | Shows a compute-and-storage fabric where filesystem state is durable and addressable independently of any one container. |
| [Cloudflare Sandboxes GA](https://blog.cloudflare.com/sandbox-ga/)               | Sandboxes are addressed by name, sleep at zero compute cost, and wake with state intact; only compute is disposable.     |
| [MinIO docs](https://docs.min.io/)                                               | S3-compatible object storage reference for artifacts, logs, and workspace-adjacent binary state.                         |

### Memory

Long-running agents may need memory beyond a single run. The important infrastructure questions are provenance, branching, compaction, retention, and whether memory is editable or only append-derived.

| Resource                                                                                                                                     | Why it matters                                                                                                     |
| -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| [AWS Bedrock AgentCore Memory](https://aws.amazon.com/blogs/machine-learning/amazon-bedrock-agentcore-memory-building-context-aware-agents/) | Treats memory branching as a named capability for message edits, what-if exploration, and divergent context paths. |

### Observability and Analytics Storage

Agents both produce and query telemetry. A developer might open one failed
run and inspect its nested spans. An incident response agent might search
thousands of runs in parallel for the same tool error. Compare the time to
load one trace, the delay before new spans become searchable, and the cost
of concurrent queries. Keep the [run history](#conversation-and-run-history)
needed for replay even if you sample traces.

#### Storing and Searching Agent Traces

Try three queries on the same set of runs. Search tool output for a
specific exception, filter by a nested argument, then retrieve the exact
prompt for the retry. Compare how many bytes each query reads and whether
a later evaluation score changes which runs match.

| Resource                                                                                       | Why it matters                                                                                                          |
| ---------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| [SmithDB](https://www.langchain.com/blog/introducing-smithdb)                                  | See how LangSmith handles spans that finish hours after they start and finds runs by filtering on a child tool call.    |
| [Braintrust Brainstore](https://www.braintrust.dev/blog/brainstore)                            | See how an inverted index and a column store on object storage support phrase searches across prompts and tool outputs. |
| [Arize adb](https://arize.com/blog/introducing-adb-arizes-ai-native-database/)                 | Trace how streaming inserts, bulk backfills, and later feedback updates share an Iceberg-backed store.                  |
| [Pydantic Logfire](https://pydantic.dev/articles/dynamic-shredding-2026-01-26)                 | Examine how extracting common JSON attributes into typed columns reduces the data read for a single filter.             |
| [Braintrust trace packing](https://www.braintrust.dev/blog/the-bitter-lesson-of-trace-storage) | Compare message deduplication with compressing complete spans when a branch rewrites or compacts its prompt.            |
| [Langfuse on ClickHouse](https://langfuse.com/resources/engineering/clickhouse-at-agent-scale) | Follow the move from merging partial updates to storing mostly immutable observations with repeated trace attributes.   |

#### Telemetry Ingestion and Analytics

During an incident, new spans arrive while agents query recent failures.
Check when an acknowledged write becomes visible and whether a burst of
historical queries delays ingestion.

| Resource                                                                                   | Why it matters                                                                                                                  |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| [GreptimeDB](https://docs.greptime.com/user-guide/traces/read-write/)                      | Follow OpenTelemetry spans from the collector into a trace table and query tool attributes with SQL.                            |
| [OpenObserve](https://openobserve.ai/docs/architecture/)                                   | Follow a batch from the ingester’s local write-ahead log to Parquet files in object storage and identify the recovery window.   |
| [Axiom EventDB](https://axiom.co/docs/platform-overview/architecture)                      | See how query planning selects which immutable blocks to read from object storage for a filtered event search.                  |
| [Dogbase](https://www.datadoghq.com/blog/introducing-dogbase/)                             | Explore how Datadog lets agents join traces with operational events in SQL while new events arrive.                             |
| [DenaliDB](https://www.oodle.ai/blog/lumberjack-to-denalidb)                               | Weigh the benefits of running bursty log searches on AWS Lambda against cold starts and the cost of reading files from S3.      |
| [Arize Data Fabric](https://arize.com/blog/data-fabric-querying-agent-traces-in-bigquery/) | Join agent traces and evaluation scores in Iceberg tables with billing records in BigQuery to measure cost per successful task. |
| [ClickHouse](https://clickhouse.com/)                                                      | Group tool spans by harness revision to compare timeout rates and latency distributions across runs.                            |
| [ClickHouse async inserts](https://clickhouse.com/docs/optimize/asynchronous-inserts)      | Compare the default acknowledgment after a flush with early acknowledgment when `wait_for_async_insert=0`.                      |

## Books

| Book                                                                                               | Why it matters                                                                 |
| -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| [Designing Data-Intensive Applications](https://dataintensive.net/)                                | State, consistency, durability, lineage, logs, storage, and systems tradeoffs. |
| [Google SRE Books](https://sre.google/books/)                                                      | Reliability, operations, incident response, SLOs, and production discipline.   |
| [Site Reliability Engineering table of contents](https://sre.google/sre-book/table-of-contents/)   | Free online SRE book.                                                          |
| [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)                    | Processes, virtualization, concurrency, persistence, and filesystems.          |
| [Distributed Systems, Maarten van Steen](https://www.distributed-systems.net/index.php/books/ds4/) | Naming, replication, consistency, coordination, and fault tolerance.           |

## Videos and Talks

### MCP and Tool Protocol

| Video                                                                                                      | Why watch                               |
| ---------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| [The Model Context Protocol](https://www.youtube.com/watch?v=CQywdSdi5iA)                                  | Good MCP overview.                      |
| [Building Agents with Model Context Protocol - Full Workshop](https://www.youtube.com/watch?v=kQmXtrmQ5Zg) | Practical MCP workshop.                 |
| [MCP 201 - Code w/ Claude](https://www.youtube.com/watch?v=HNzH5Us1Rvg)                                    | More advanced MCP talk.                 |
| [Why we built-and donated-the Model Context Protocol](https://www.youtube.com/watch?v=PLyCki2K0Lg)         | Standardization and governance context. |
| [The Creators of Model Context Protocol](https://www.youtube.com/watch?v=m2VqaNKstGc)                      | Interview-style protocol background.    |

### Runtime and Durable Execution

| Video                                                                                           | Why watch                           |
| ----------------------------------------------------------------------------------------------- | ----------------------------------- |
| [LangGraph: Intro](https://www.youtube.com/watch?v=5h-JBkySK34)                                 | Intro to graph-based agent runtime. |
| [LangGraph Essentials](https://www.youtube.com/watch?v=B_BCeWhyD5Q)                             | Higher-level overview of LangGraph. |
| [LangGraph Crash Course](https://www.youtube.com/watch?v=uWLJAtMOVT0)                           | Practical walkthrough.              |
| [Durable AI Agents: LangGraph.js](https://www.youtube.com/watch?v=22Zv8VQ8PuI)                  | Durable execution in LangGraph.js.  |
| [Building Durable, Long-Running Autonomous Agents](https://www.youtube.com/watch?v=aYSl1hbuPfs) | Durable agent workflows.            |

### Sandbox Videos

| Video                                                                                               | Why watch                                        |
| --------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| [AWS re:Invent Firecracker talk](https://www.youtube.com/watch?v=yDplzXEdBTI)                       | Firecracker architecture and motivation.         |
| [Firecracker: Secure and Fast microVM](https://www.youtube.com/watch?v=PAEMGa-i2lU)                 | MicroVM isolation details.                       |
| [Face off: VMs vs Containers vs Firecracker](https://www.youtube.com/watch?v=pTQ_jVYhAoc)           | Isolation tradeoffs.                             |
| [How AWS's Firecracker virtual machines work](https://www.youtube.com/watch?v=BIRv2FnHJAg)          | Explainer on Firecracker.                        |
| [How AI Agents Execute Code](https://www.youtube.com/watch?v=5FCu6YqWA6U)                           | Runtime environment for AI code execution.       |
| [On Stream: AI Agents Running Containers with Daytona](https://www.youtube.com/watch?v=zsFMmv9ge4Y) | Practical AI-agent container runtime discussion. |
| [A cracking time: Exploring Firecracker & MicroVMs](https://www.youtube.com/watch?v=CYCsa5e2vqg)    | MicroVM concepts and demos.                      |
| [Firecracker/microVM support for Jenkins Slaves](https://www.youtube.com/watch?v=LSUVBGfzf3s)       | Example of CI-style microVM worker isolation.    |

### Observability Videos

| Video                                                                                                 | Why watch                             |
| ----------------------------------------------------------------------------------------------------- | ------------------------------------- |
| [OpenTelemetry for GenAI and OpenLLMetry](https://www.youtube.com/watch?v=JnQXEMHh3aw)                | GenAI observability concepts.         |
| [How OpenTelemetry Helps Generative AI](https://www.youtube.com/watch?v=92oGRCC8ktA)                  | Practical OTel and GenAI framing.     |
| [Making GenAI Observable with OpenTelemetry](https://www.youtube.com/watch?v=RNaa_48LWBY)             | GenAI telemetry talk.                 |
| [How To Debug AI Agents: Tracing, Observability & Evals](https://www.youtube.com/watch?v=nWNWrtCDqaY) | Debugging agent systems.              |
| [Promptfoo Red Team Tutorial](https://www.youtube.com/watch?v=KghDstjwwNA)                            | Practical red-team and eval tutorial. |

### Coding Agents

| Video                                                                                                                    | Why watch                                   |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------- |
| [Software Development Agents: What Works and What Doesn't](https://www.youtube.com/watch?v=o_hhkJtlbSs)                  | Practical OpenHands perspective.            |
| [OpenHands Community: Agent Control Plane](https://www.youtube.com/watch?v=20HNd4cb2vA)                                  | Agent control-plane discussion.             |
| [Dynamic Workflows using OpenHands SDK](https://www.youtube.com/watch?v=PtbrKTgj3X8)                                     | SDK workflow concepts.                      |
| [OpenAI Codex Tutorial: AGENTS.md](https://www.youtube.com/watch?v=NlNuoH5PPl4)                                          | Coding-agent repo guidance file usage.      |
| [Code w/ Claude Developer Conference playlist](https://www.youtube.com/playlist?list=PLf2m23nhTg1P5BsOHUOXyQz5RhfUSSVUi) | Claude Code, MCP, and agent workflow talks. |

## Related Awesome Lists

| List                                                                                                  | Focus                                                                                                                                                           |
| ----------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [awesome-agentic-ai](https://github.com/mfornos/awesome-agentic-ai)                                   | Broad principles, standards, and technologies for agentic AI.                                                                                                   |
| [awesome-production-agentic-systems](https://github.com/EthicalML/awesome-production-agentic-systems) | Production-oriented libraries and systems.                                                                                                                      |
| [awesome-harness-engineering](https://github.com/ai-boost/awesome-harness-engineering)                | Harness engineering, tools, evals, memory, MCP, permissions.                                                                                                    |
| [awesome-agents](https://github.com/kyrolabs/awesome-agents)                                          | General list of AI agents.                                                                                                                                      |
| [awesome-ai-agents](https://github.com/e2b-dev/awesome-ai-agents)                                     | General autonomous agent list.                                                                                                                                  |
| [awesome-ai-sandboxes](https://github.com/tizkovatereza/awesome-ai-sandboxes)                         | AI sandbox providers and runtime environments.                                                                                                                  |
| [awesome-agent-orchestration](https://github.com/vivy-yi/awesome-agent-orchestration)                 | Agent orchestration and multi-agent systems.                                                                                                                    |
| [awesome-ai-agent-papers](https://github.com/VoltAgent/awesome-ai-agent-papers)                       | Papers on AI agents.                                                                                                                                            |
| [Agent Infra Index](https://agentinfraindex.com)                                                      | Independent directory, free-tier catalog, and weekly benchmarks for agent infrastructure (sandboxes, browsers, memory, MCP tools), with a read-only MCP server. |

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

A resource belongs here if it helps answer at least one of these questions:

- How should an agent runtime manage state?
- How should tools be exposed safely?
- How should workspace changes be isolated and published?
- How should sandboxes execute untrusted or semi-trusted actions?
- How should agent runs be traced, evaluated, and replayed?
- How should secrets, permissions, and policy be enforced?
- How should coding agents integrate with repos, issues, PRs, and CI?
- How should an inference service manage shared prefixes, tool waits, and memory pressure across agent turns?
- How can a rollout system preserve the actions, observations, and policy versions needed for training?
- How can a verifier distinguish task success from a shortcut, a timeout, or an infrastructure failure?

A resource does not belong here if it is only:

- A generic prompt engineering article
- An end-user chatbot product
- A generic AI app directory
- A model leaderboard with no infrastructure implications
- A shallow tutorial with no reusable systems insight
