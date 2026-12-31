# Sandbox lifecycle

## Create

Check inventory for name conflicts, confirm the absolute host workspace exists and inspect `ai-sandbox-factory profiles`. Choose the agent and profile independently. This example uses a local model port and avoids copying host sign-ins.

```sh
ai-sandbox-factory create "$name" --primary-agent "$agent" --primary-auth login \
  --profile base --workspace "$workspace" --engine podman --image-source prebuilt \
  --local-model-ports 8000 --allow-domain local-model.internal:8000 --json
```

For Pi, Hermes or OpenCode set `agent` to `pi`, `hermes` or `opencode`. Omit both port flags for hosted-only use. Add `--start` to build and start during creation, plus `--open` to launch the client. Otherwise the command only saves configuration.

For Hermes, `--hermes-mobile-port PORT` enables a signed-in loopback gateway. Use a free port per instance and an approved private HTTPS route for phone access. Keep hosted connectors off unless explicitly requested.

## Run

```sh
ai-sandbox-factory build "$name"
ai-sandbox-factory up "$name"
ai-sandbox-factory show "$name" --section containers --json
```

Build when images are needed. For an existing sandbox use `up "$name"` to start or `open "$name"` to launch the saved client. Use `down "$name"` to stop. This also stops its [Scratch VM](scratch.md). Start the VM separately when needed. Check state after each operation.

## Edit

Use a private working directory on the target host (`umask 077`, `work=$(mktemp -d)`). Inspect `show "$name" --section settings --json` and `show "$name" --section controls --json`. Write only intended fields to `"$work/change.json"`, e.g. `{"working_directory":"src"}` for an existing workspace subdirectory. Preserve existing entries when changing collections or nested options.

```sh
ai-sandbox-factory update "$name" --settings-file "$work/change.json" --preview --json > "$work/review.json"
jq '{changes,runtime_effect,notes,validation}' "$work/review.json"
```

Review scope and disruption. If authorized, apply the identical input against that revision.

```sh
revision=$(jq -er '.revision' "$work/review.json") &&
ai-sandbox-factory update "$name" --settings-file "$work/change.json" --revision "$revision" --json
ai-sandbox-factory show "$name" --section settings --json
ai-sandbox-factory show "$name" --section containers --json
```

Compare affected fields privately. Remove only your temporary files. For application or container upgrades, follow [Updates](updates.md).

## Delete

Only after explicit deletion instructions for the exact target, check ownership, mounts and active work. `ai-sandbox-factory delete "$name"` removes sandbox state including the private home. **It also erases the Scratch VM and its disk.** Check for a VM first and flag this consequence before deletion. Keep host workspaces and shared resources intact. Verify inventory.
