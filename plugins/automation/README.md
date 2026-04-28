# Automation

Automation is a Codex plugin for creating, inspecting, updating, deleting, and troubleshooting Codex desktop automations.

It helps agents turn plain-English automation requests into concrete automation specs with schedule, prompt, workspace, execution environment, model, reasoning effort, storage behavior, and run-memory guidance.

## What It Covers

- Prefer the native `automation_update` tool when it is available.
- Explain the local fallback storage shape for `automation.toml`.
- Document Windows UTF-8-without-BOM requirements for fallback TOML files.
- Distinguish `automation.toml` from optional automation run memory at `$CODEX_HOME/automations/<automation_id>/memory.md`.
- Explain local marketplace visibility and composer `@automation` picker troubleshooting.

## Use

Invoke the plugin as `@automation` when asking Codex to create, inspect, update, delete, explain, or troubleshoot automations.
