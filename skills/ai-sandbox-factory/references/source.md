# Source map

Prefer the installed CLI’s help. For version-specific behavior use the corresponding [Factory release](https://github.com/kyuz0/ai-sandbox-factory/releases) or the optional pinned checkout. For copied installs use the links below. In a clone, resolve the skill directory through any symlink. From the repository root two levels above it, run `git submodule update --init --depth 1` then `git -C upstream/ai-sandbox-factory describe --tags --always`. Skip this for routine operations.

[CLI examples](https://github.com/kyuz0/ai-sandbox-factory/blob/main/docs/cli.md) · [Hosted models](https://github.com/kyuz0/ai-sandbox-factory/blob/main/docs/hosted-models.md) · [Providers](https://github.com/kyuz0/ai-sandbox-factory/blob/main/docs/providers.md)

Paths below start in [ai_sandbox_factory/](https://github.com/kyuz0/ai-sandbox-factory/tree/main/ai_sandbox_factory). Search by symbol and read only the relevant block.

| Question | Files and anchors |
| --- | --- |
| Scratch support and lifecycle | `host_platform.py` → `SCRATCH_PROVIDERS`, `scratch.py` → `Driver`, [driver guide](scratch-driver.md) |
| Start, open or delete | `cli_lifecycle.py`, `sandbox.py`, `operations.py` |
| Upgrade Factory or update containers | `updates.py`, `manager.py`, `container_updates.py`, `container_batch.py` |
| Which settings change or replace containers? | `cli_management.py`, `settings_plan.py`, `operations.py` → `preview_settings` |
| Why did refresh miss a model? | `cli_models.py` → `list_models`, `operations.py` → `local_models`, `model_providers.py` → `configure` |
| Which ID gets saved? | `operations.py` → `local_select`, `providers/hosted-models.mjs` → `localProviders`, `setDefaultModelAndProvider` |
| What does the client load? | `containers/hermes/launch.py` → `model`, `containers/opencode/launch.py` → `configuration` |
| Hosted keys and routing | `hosted_models.py` → `save`, `provider_credentials.py`, `inference.py` |
| Recovery | `diagnose.py`, `operation_locks.py`, `manager_jobs.py` |

Runnable CLI examples at the Factory root live in `tests/test_cli_local_models.py`, `tests/test_cli_models.py` and `tests/test_cli_management.py`.
