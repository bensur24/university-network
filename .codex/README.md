# Codex project agents

The eight specialist profiles are in `agents/*.toml`, using the Codex custom-agent TOML convention (`name`, `description`, `developer_instructions`). The installed CLI is `codex-cli 0.171.0-alpha.13`. Project config explicitly enables agents and sets `max_threads = 4`, the documented legacy alias for the maximum concurrent spawned-agent threads. Four spawned agents plus the Lead Orchestrator means five agents total.

The current Codex documentation supports this project-scoped layout and these required agent fields. The local feature listing reports the legacy `multi_agent` feature enabled and `multi_agent_v2` disabled; no `multi_agent_v2` override is configured because current documentation does not require it. Project-scoped settings apply only when the project is trusted. **Actual discovery of these eight profiles by this installed CLI has not been runtime-verified.** Verify by opening a fresh trusted project session, explicitly spawning a named specialist for a harmless read-only task, and confirming the spawned thread identity and behavior. TOML parsing alone is not proof of discovery.

The Lead Orchestrator is the primary Codex agent, guided by root `AGENTS.md`; there is no separate duplicate Lead profile. Keep file ownership disjoint even when the configured concurrency limit permits parallel work.
