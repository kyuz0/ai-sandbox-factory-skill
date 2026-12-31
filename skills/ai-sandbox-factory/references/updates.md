# Factory and sandbox updates

For a **check**, report what’s available and stop. If scope is unclear, check first and clarify before changing anything. Use the same host, owner, installation and state directory throughout. Put `--state-dir "$state"` before the subcommand when needed.

| Request | What to update |
| --- | --- |
| Upgrade Factory | The host application. Containers stay on their current versions. |
| Update gateways, model connections, advisors or SSH & Git | Use `--scope factory`. Workspaces and profile services stay in place, even on custom and editable profiles. |
| Update a workspace | Review that sandbox separately. The plan can replace its workspace container and restart profile services. |
| Change settings | Use [Edit](lifecycle.md#edit). |

## Upgrade Factory

1. Run `ai-sandbox-factory self-update --check` and read the release instructions.
2. Run `ai-sandbox-factory web status`. Record the port if the manager is running.
3. For pipx, run `ai-sandbox-factory self-update` (add `--yes` for an authorized unattended upgrade). For other installs use the original installation method. Verify with `ai-sandbox-factory --version`.
4. Restart a running web manager with `ai-sandbox-factory web` and its usual options. Confirm the restart. Open tabs disconnect. Running sandboxes and saved drafts remain. Verify `web status` and reopen the dashboard. Relaunch any open terminal UI.

If sandbox updates are also requested, run `ai-sandbox-factory list --updates` and get a new preview after upgrading.

### Remote restart without a prompt

Use the original state directory and port. The manager starts in the background. Keep the pairing link private.

```sh
ai-sandbox-factory --state-dir "$state" web stop &&
ai-sandbox-factory --state-dir "$state" web --port "$port" --no-browser
```

## Update containers

Check `ai-sandbox-factory update-containers --help`. If factory scope is missing, explain that the CLI needs upgrading. Never substitute a wider update.

Choose one preview. Read the changes, effects and notes. Mention interruptions and keys that need unlocking when listed. **Each sandbox’s plan applies as a unit.** If the user wants only the gateway and the plan includes the model connection too, explain the extra change and get approval before applying.

**One sandbox** — use the exact name. Only for an authorized wider update that includes the workspace, omit `--scope factory` from both commands. Review all changes before applying.

```sh
ai-sandbox-factory update-containers "$name" --scope factory --preview --json
```

Only for `status` of `available`, use that preview’s `revision` as `$revision` to apply.

```sh
ai-sandbox-factory update-containers "$name" --scope factory --revision "$revision" --json
```

**Across sandboxes** — equivalent to **Review across all sandboxes** on the dashboard. Includes stopped and filtered-out sandboxes.

```sh
ai-sandbox-factory update-containers --all --scope factory --preview --json
```

Review `items` and report unknown results separately. Only `selected` names will change. Use this batch’s `revision`. Append `--exclude "$name"` once per selected sandbox outside the authorized set. Skip apply if no targets remain.

```sh
ai-sandbox-factory update-containers --all --scope factory --revision "$revision" --json
```

## Verify and recover

- Check the result for each target. A successful single update reports `complete`. A successful batch reports `succeeded` with `completed` steps.
- Repeat the same preview. Verify running or stopped state and separate workspace updates via `ai-sandbox-factory list --updates --json`. Custom profile software stays owner-managed. A `custom` result can include a note confirming the Factory containers are current.
- For a stale review, preview again and compare. For a partial or interrupted job, check Jobs and actual state before retrying only unfinished work.
- If the manager socket is missing, check the state directory. Leave a closed manager closed.
- For release links use `self-update --notes` only if listed in `self-update --help`. Older versions show links in the check itself. An offline check can look like no update was found.
