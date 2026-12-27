# Troubleshooting

| Symptom | Next check |
| --- | --- |
| Missing sandbox | Confirm host, account, `--state-dir`, `list --json` and workspace. Avoid creating a duplicate. |
| Startup failure | Run `ai-sandbox-factory doctor`, then `ai-sandbox-factory diagnose "$name" --json`. Inspect `show "$name" --section alerts --json` and `logs "$name" --tail 60` privately. Find the first failing step. |
| Busy, timeout or lost SSH | Reconnect, inspect inventory, container state and active jobs. Wait for the owner. Never clear locks or resubmit until the outcome is known. |
| Stale revision | Re-read settings, merge the requested fields into the new baseline and preview again. |
| Empty or outdated local catalogue | Compare host service metadata with configured ports and matching `local-model.internal:PORT` rules on allowlisted networks. Check key status, then [refresh](local.md). Manually edited entries can be excluded from managed selection. |
| Right ID, wrong model in chat | Check project overrides, active sessions, provider and endpoint. Reopen the client when safe. Preserve history and existing system prompts. |
| Provider rejected | Match saved key scope and endpoint. Inspect redacted upstream status. Avoid broad network changes or copying secrets into the sandbox. |
| Gateway or model service down | Review diagnostics first. When repair is authorized, use `diagnose "$name" --repair --json`, then recheck the failing operation. |

Report the failing operation and a redacted cause. Keep logs, credentials and pairing URLs on the host.
