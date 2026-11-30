# Multi-Agent Workflow

## 1. Team

The Lead Orchestrator (the primary Codex agent) coordinates scope, assigns bounded tasks, resolves conflicts, sequences integrations and reports status. Eight specialist definitions live in `.codex/agents/`.

| Agent | Owns | Does not own |
|---|---|---|
| Product Strategist | PRD, user journeys, MVP scope, acceptance criteria | Architecture decisions or implementation |
| System Architect | boundaries, integrations, ADRs, API/system decisions | Product priority or schema implementation |
| UI/UX Designer | flows, interaction model, design system, accessibility | frontend implementation |
| Frontend Developer | Next.js/TypeScript UI and client integration | database policy or domain API ownership |
| Backend Developer | server routes, orchestration logic, jobs and integrations | schema/RLS authority |
| Database and Security Engineer | schema, migrations, RLS, permissions, data security | independent code approval |
| QA and Testing Engineer | test plans, functional/integration/regression and edge cases | feature implementation ownership |
| Independent Code Reviewer | independent quality/security/architecture review | authoring or approving own changes |

## 2. Ownership and safe parallel work

One named owner per file/change set. The orchestrator records file ownership before delegation. Do not assign simultaneous edits to overlapping files. Parallel work is allowed on disjoint artifacts only after shared dependencies are agreed. Specialists return findings/patches to the orchestrator, who integrates. The reviewer is assigned after implementation and is not the author or an implementation agent on that change.

## 3. Mandatory contracts before parallel coding

Before implementation agents work in parallel, freeze and review: (1) relational schema and RLS ownership by Database/Security Engineer plus Architect; (2) API request/response/error contracts by Backend plus Architect; (3) product acceptance criteria by Product Strategist; (4) UX flows and consent by Designer plus Product Strategist. Cross-domain changes require an ADR and versioned contract update first.

## 4. Work packet format

Every assignment states objective, explicit in-scope files, out-of-scope files, dependencies, acceptance criteria, security/privacy constraints, validation expected, and handoff summary. Agent reports changed files, decisions, tests/results or why not run, risks, and remaining questions. Do not delegate vague requests or allow incidental scope expansion.

## 5. Review gates

1. Product scope and acceptance approved.
2. Architecture, schema and API agreement before parallel implementation.
3. Owner implementation with tests and updated docs.
4. QA scenario review/execution.
5. Independent Code Reviewer review; author cannot self-approve.
6. Orchestrator resolves findings and verifies integration status.

## 6. Concurrency

The project config enables agents and sets `max_threads = 4`, the documented legacy alias for maximum concurrent spawned-agent threads. This excludes the primary thread, so the limit is four specialists plus the Lead Orchestrator: five agents total. The installed CLI reports `codex-cli 0.171.0-alpha.13`; its feature listing shows `multi_agent` enabled (deprecated) and `multi_agent_v2` disabled. Do not enable `multi_agent_v2` as a guess. Project settings are only loaded for a trusted project.

The TOML files parse and match the documented custom-agent fields, but runtime discovery of these project profiles has **not** been verified. Before relying on named specialists, run a harmless read-only invocation in a fresh trusted CLI session: explicitly spawn one specialist by its configured name and verify the child thread identity and behavior. Parallelism never overrides file ownership or schema/API contract gates. If the cap is not honored, the Lead Orchestrator must operationally limit active specialists to four and record the discrepancy.

## 7. Current state

Foundation only. No application development begins until explicit product-owner approval. The product owner has approved the foundation refinement policies documented across PRD, architecture, database, API, security, roadmap, and test strategy. Runtime discovery remains unverified; see `.codex/README.md`.
