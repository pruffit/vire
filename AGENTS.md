<!-- BEGIN:turborepo-agent-rules -->

# This is NOT the Turborepo you know

Turborepo configuration, task behavior, and CLI commands can vary between installed versions and may differ from your training data. Resolve the `turbo` package from this file's directory or relevant workspace; in monorepos, it may not be visible from the repository root. For example, run `node -p "require.resolve('turbo/package.json')"` from a workspace that depends on `turbo`.

Read `docs/README.md` inside that installed package first, then read the relevant pages from its `docs/` directory before changing Turborepo configuration or commands. Heed deprecation notices. These bundled docs match the installed package version and are available without network access.

This block is written and re-added by `turbo` before repository-scoped commands when an AI agent is detected. In the Turborepo source repository, its template is defined in `crates/turborepo-cli/src/cli/agent_guidance.rs`. Removing the managed block while updates are enabled means a later qualifying invocation will add it again. Set `"agentGuidance": false` in the root `turbo.json` or `turbo.jsonc` to opt out; this does not remove an existing block. Keep the block committed with your work to avoid an uncommitted change on the next agent invocation.
<!-- END:turborepo-agent-rules -->

# VireMusic

For Vire team tasks load codex-workflow.md and codex-handoff.md from the trusted primary HQ checkout (normally ~/hq). Resolve missing context before team changes. External contributors can use the repo rules below. Follow SECURITY.md for sensitive reports. Use the actual worktree's scripts, CI and nested guidance.

- Read [technical notes](docs/agent-notes.md) by affected topic. Use [architecture](docs/architecture.md) and [platform boundaries](docs/platform-core.md) for design questions. Preserve caller authorization, shared contracts and the platform → music import ban.
- Domain references under .claude/skills are shared technical notes. Pick the relevant SKILL.md from vire-architecture (writes and queries), vire-queues (jobs and Drizzle), vire-media (transcoding) and vire-testing (regression patterns).
- The retired apps/mobile tree is historical. The native kit lives in VireUIKit. For substantial monorepo changes use the Vire team vire-loop procedure when available. Run applicable gates even if local hooks are absent. A release tag can trigger production.
