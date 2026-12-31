# Scratch VM

Run these checks **where Factory runs**, even when the user connects from a Mac or phone. For a [remote host](remote.md), use SSH with a TTY for interactive shells. Keep the same owner and global `--state-dir` option throughout. Use the confirmed sandbox name in `$name`.

```sh
ai-sandbox-factory scratch --help
ai-sandbox-factory scratch doctor --json
```

- **No Scratch command** — Check the installed version and [available updates](updates.md). An older release can lack Scratch even on Linux.
- **Unsupported** — Report the detected system and architecture. The first driver supports native Linux on x86_64 and aarch64. Windows, WSL and macOS have no driver in that version. Offer a supported Factory host or, for development, the [driver guide](scratch-driver.md).
- **Not ready** — Explain the specific issue in `issues`. Linux needs KVM access and Microsandbox 0.8.7. If missing, the documented install is `pipx install microsandbox==0.8.7`. Reopen Factory after setup and rerun doctor. Doctor exits nonzero for both unsupported and incomplete setups.
- **Ready** — Check the sandbox below. Factory checks available RAM and disk when creating the VM.

## Use the existing VM first

```sh
ai-sandbox-factory scratch list --json
ai-sandbox-factory scratch status "$name" --json
```

Read `policy.enabled`, `state`, `ready` and `error`. A sandbox can have one VM. Enabling Scratch does not create one.

Before enabling Scratch, **save active work**. Enabling Scratch replaces an existing main container and interrupts tasks. In Settings open **Resources & environment → Scratch VM**, or review on the host.

```sh
ai-sandbox-factory scratch configure "$name" --enabled on --json
```

Always specify `--enabled` when configuring Scratch. Omitting it enables Scratch on apply. Read the summary. When authorized, use the returned `review` value as `$review` for that exact change.

```sh
ai-sandbox-factory scratch apply "$name" --review "$review" --json
```

Configure, resize, recover, reset and delete all use this review step. Preview again if the review expired or the state changed. For other changes add `--preview` to review first.

With the parent sandbox running, choose the action matching its VM state.

| State | Factory host command |
| --- | --- |
| Absent, creation requested | `ai-sandbox-factory scratch create "$name"` |
| Stopped | `ai-sandbox-factory scratch start "$name"` |
| Running and ready | `ai-sandbox-factory scratch ssh "$name"` in an interactive terminal |
| Interrupted operation | `ai-sandbox-factory scratch recover "$name"` to see the proposed recovery |

Recheck status before connecting. For an error, report the cause and next step. Recovery can discard an incomplete guest or finish erasing an old disk. Never replay an uncertain operation.

## Test a Compose app

Select **Developer sites** for Docker Hub and npm. The VM uses the sandbox gateway for web access. The first build also needs registry and package access from the Factory host.

From the **main sandbox**, copy a project that contains a Compose file, then run it in the guest. Check the files first and leave secrets out. Use an unused destination.

```sh
scp -O -r ./demo scratch:/work/
ssh scratch 'cd /work/demo && docker compose up -d && docker compose ps'
```

For a web app published on VM port 8080, run `/run/factory-scratch/preview 8080` in the **main sandbox**. Open the returned address in the **sandbox browser** and check the page. In FrostPi focus that tab and share the private link from `browser_viewer`. If Factory is remote, check that the viewer is reachable through the user’s private connection. In Hermes Webapp show a screenshot. The sandbox address will not work on the user's device.

Only use **Workspace ports** when the VM needs a service in the main sandbox. For example, allow port 3000 to open `http://workspace:3000` from the VM. Internet off still allows SSH into the VM and previews.

## Keep or discard work

- Start with the defaults for ordinary tasks. If resources are insufficient, explain why. Set the size before creation or stop the VM to resize it. For example, `ai-sandbox-factory scratch resize "$name" --disk-gib 20` proposes growing a 16 GiB disk to 20 GiB. Disks cannot shrink.
- To keep the disk, use `ai-sandbox-factory scratch stop "$name"`. Stopping closes SSH and previews automatically. Generate a new preview after restart.
- **Reset and delete erase the VM disk.** Copy wanted files back first, for example `scp -O scratch:/work/result.txt ./` in the sandbox. Reset starts a fresh VM. Deleting the parent also deletes its VM.

## Request a VM from inside the sandbox

Use the current `scratch.revision` from `sandbox_request` status. Use the [request example](https://github.com/kyuz0/ai-sandbox-factory/blob/eeaabc69fbf89656434a9e113cb6ea3ae7d2d334/docs/settings-requests.md#scratch-vm-requests) with the installed schema. Wait for `scratch.ready` before using SSH. Leave approvals at their defaults unless the owner requested delegation. Size changes always require review.

Try this in FrostPi or Hermes with Developer sites selected.

> Use the Scratch VM to run the Compose app in `demo`. If there is no VM, request one. Check the homepage on port 8080 and show me the result. Keep the VM running.
