---
name: ai-sandbox-factory
description: Manage AI Sandbox Factory sandboxes on the host or over SSH. Use to upgrade Factory, restart the web manager, review or apply container updates across sandboxes, create, inspect, edit, start, open, stop, update, troubleshoot or delete a sandbox, refresh local models and context limits, switch models in Pi, Hermes or OpenCode, or connect OpenRouter and other providers.
---

# AI Sandbox Factory

Run the installed CLI as the sandbox owner on the target host. Resolve the host, state directory and exact sandbox name before making changes.

```sh
ai-sandbox-factory --version
ai-sandbox-factory list --json
```

Read only the relevant guide. Examples use shell variables for confirmed values and `jq` for JSON.

| Request | Guide |
| --- | --- |
| SSH, remote paths, private browser access | [Remote](references/remote.md) |
| Create, open, edit settings, stop, delete | [Lifecycle](references/lifecycle.md) |
| Upgrade Factory, restart the manager, update containers or workspaces | [Updates](references/updates.md) |
| Refresh, switch model, add port, check context or reasoning | [Local models](references/local.md) |
| OpenRouter, saved keys, hosted providers, plugins | [Providers](references/providers.md) |
| Failed start, missing model, stale settings, interrupted job | [Troubleshooting](references/troubleshooting.md) |
| Version differences, implementation, tests | [Source map](references/source.md) |

Use the installed command’s `--help` if versions differ. Work through Factory. Keep secrets, login links and raw diagnostics out of chat. Preview changes and check for active work before any interruption. Never repeat an uncertain operation blindly.

Verify the requested outcome on each target. Report saved configuration, running state and live checks separately. Flag anything still pending.
