# Add a Scratch VM driver

Work in Factory’s Python source. A driver runs on the **Factory host** and controls a private VM. It is a trusted part of Factory, separate from a profile, model provider or guest image.

## Check the target first

1. On the machine running Factory, check `ai-sandbox-factory --version`, `ai-sandbox-factory scratch --help` and, when available, `ai-sandbox-factory scratch doctor --json`. Keep the JSON even on exit 1. Distinguish a missing command, an unsupported host and a driver with missing prerequisites. For setup only, follow [Scratch VM](scratch.md).
2. Inspect the target branch and `ai_sandbox_factory/host_platform.py`. Compare `scratch_host()`, `platform.machine()` and `SCRATCH_PROVIDERS` with the actual host. Linux x86_64 and aarch64 currently select Microsandbox. WSL is distinct from native Linux. Check the host outside the container.
3. Check installed runtimes, privileges and networking against the runtime’s documentation. On a Mac check `uname -sm`, [`sysctl -n kern.hv_support`](https://developer.apple.com/documentation/Hypervisor) and, for Podman, `podman machine list`. If using Apple’s Virtualization framework, check [VZVirtualMachine.isSupported](https://developer.apple.com/documentation/virtualization/vzvirtualmachine/issupported) and validate the guest configuration. Identify where the engine, mounts and guest actually live.
4. Prove the smallest uncertain part on a disposable guest first. Can it boot a Linux guest with Docker, keep its disk, disable direct networking and provide a private transport to the actual workspace? If a requirement is missing, identify it. Keep ordinary Factory operations working.

For the contract below see [the Scratch source](https://github.com/kyuz0/ai-sandbox-factory/tree/eeaabc69fbf89656434a9e113cb6ea3ae7d2d334/ai_sandbox_factory) or the [optional checkout](source.md). Check the target revision before editing.

## Implement the host adapter

Start from `scratch.Driver` in `scratch.py` and its callers. Use `scratch_linux.Microsandbox` as a working example. Put the new driver in its own module. Register a zero-argument class in `host_platform.SCRATCH_PROVIDERS` with a `ScratchProvider` using the target OS and architecture. Here is an example for a fictional OS.

```python
ScratchProvider("Example", "ExampleOS", ("arm64",), ".scratch_example",
                "ExampleDriver", SCRATCH_DOCS, guest="root, Linux, Docker Compose")
```

Update the unsupported-host message in `scratch_doctor()` and document setup. Leave `msb` discovery to the Linux driver. Load optional dependencies lazily. Never import code named by a sandbox. The selector takes the first match. For competing drivers on one OS, define how the host selects one and persist the owner of existing disks before enabling another match. Existing slots lack a driver ID. Never switch a saved VM to a different runtime implicitly.

| Methods | Contract to verify |
| --- | --- |
| `doctor(*, probe)` | Return a list of actionable issues. Passive checks must not run the backend executable. Explicit checks may probe it. |
| `capacity()`, `free_disk_bytes(state)`, `host_addresses()` | Return effective CPU count, total and available RAM in GiB as a tuple, free bytes on guest storage, and the host addresses the gateway must exclude. |
| `inspect` | Verify ownership, generation, isolation and actual resources. Return `state` (running or stopped), `size` (cpus, memory_gib, disk_gib), `ready` and, when running, `connected` (internet and ports). Surface uncertainty if inspection fails. |
| `prepare`, `boot`, `connect` | Stage a new generation privately. For `fresh=True`, Factory records it before calling `connect`. For `fresh=False`, boot the saved disk and reconnect before returning. Verify Docker, Compose and the reviewed limits. |
| `ssh_target`, `disconnect` | Validate the current private route and return the **workspace container ID** for host SSH. Support withdrawing services and reconnecting after a network or gateway change. |
| `stop`, `resize` | Close sessions and previews on stop, preserving the disk. Apply reviewed changes to a stopped guest and verify them at boot. Never shrink a disk. |
| `remove`, `removed` | Delete only the named generation. Support cleanup of incomplete staging with `staged=True`. Distinguish confirmed removal from a backend error during recovery. |

Keep approvals, lifecycle locks, generation changes and recovery in `scratch.py` and policy in `scratch_policy.py`. Check `mounts()`, `ssh()`, `admit()` and `_reserve()` for Linux-specific assumptions. Adapt transport and storage estimates where they differ. The Linux relay uses Unix sockets and vsock. Test mount visibility across engine machines before reusing it. Preserve `ssh scratch`, the preview helper, gateway-only web traffic and explicitly shared workspace ports. Keep host credentials, projects, engine sockets and hypervisor devices out of the guest.

## Verify the port

- Extend `tests/test_scratch_providers.py` for selection, unsupported architectures, missing dependencies and recovery. Confirm ordinary sandboxes work with Scratch off. Exercise shared lifecycle and failure handling with the new driver. Run the project’s geometry runner from the Factory root in its test environment.

```sh
python tests/check_button_heights.py --preflight
python tests/check_button_heights.py test_scratch_providers test_scratch test_scratch_ui test_manager_scratch test_settings_requests_contract
```

- Follow `TESTING.md` for the full suites and installed wheel. Adapt the platform-specific setup in `tests/scratch_linux_live.py` and `tests/browser_manager_scratch_live.py` for the target. On Linux, run these in sequence with the installed CLI, using a fresh output directory and a Playwright environment for the browser test.

```sh
python tests/scratch_linux_live.py --cli "$cli"
python tests/browser_manager_scratch_live.py --cli "$cli" --output "$report"
```

- Use a disposable sandbox created through the shipped interface on the real target.
- Test approval and denial, root SSH, copying files, Docker Hub and npm with **Developer sites**, a live site, a denied destination and approval on retry. Verify offline previews and only the permitted VM-to-workspace ports. Check FrostPi and Hermes from the user's client.
- Exercise gateway replacement and rollback, failed boot, interrupted recovery and stale reviews. Check restart and growth preserve a marker. Verify reset erases it and deletion removes only the owned disk, even with SSH and previews open. Reopen the manager and check saved state.
- Report which OS, architecture, engine and runtime actually passed. Without a target host, identify untested steps explicitly. Mock selection or a Linux pass cannot establish support on another OS.
