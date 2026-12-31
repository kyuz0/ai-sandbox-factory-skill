---
name: ai-sandbox-factory
description: Manage AI Sandbox Factory locally or over SSH. Use for sandbox setup, lifecycle and troubleshooting, Factory upgrades, manager restarts, container updates, model discovery and provider settings in Pi, Hermes or OpenCode. Check Scratch VM support, run Docker and preview sites, or build and test a Scratch driver for another OS or hypervisor.
---

# AI Sandbox Factory

For sandbox operations, run the installed CLI as the sandbox owner on the target host. Resolve the host, state directory and exact sandbox name before making changes.

```sh
ai-sandbox-factory --version
ai-sandbox-factory list --json
```

Read only the relevant guide. Examples use shell variables for confirmed values and `jq` for JSON.

| Request | Guide |
| --- | --- |
| SSH, remote paths, private browser access | [Remote](references/remote.md) |
| Create, open, edit settings, stop, delete | [Lifecycle](references/lifecycle.md) |
| Check Scratch support, use a VM, preview a site or recover a VM | [Scratch VM](references/scratch.md) |
| Port Scratch to another OS or hypervisor | [Build and test a driver](references/scratch-driver.md) |
| Upgrade Factory, restart the manager, update containers or workspaces | [Updates](references/updates.md) |
| Refresh, switch model, add port, check context or reasoning | [Local models](references/local.md) |
| OpenRouter, saved keys, hosted providers, plugins | [Providers](references/providers.md) |
| Failed start, missing model, stale settings, interrupted job | [Troubleshooting](references/troubleshooting.md) |
| Version differences, implementation, tests | [Source map](references/source.md) |

Use the installed command’s `--help` if versions differ. Work through Factory. Keep secrets, login links and raw diagnostics out of chat. Preview changes and check for active work before any interruption. Never repeat an uncertain operation blindly.

Verify the requested outcome on each target. Report saved configuration, running state and live checks separately. Flag anything still pending.
