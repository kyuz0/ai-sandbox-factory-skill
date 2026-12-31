# AI Sandbox Factory skill

Tell your coding agent what you want to run and where. It uses [AI Sandbox Factory](https://github.com/kyuz0/ai-sandbox-factory) to manage sandboxes on your machine or on a server you can reach over SSH.

> I’ve swapped the model on port 8000 on my GPU server. Refresh the models in `dev` and `research`. Tell me which model each sandbox can see and how much context it has. Leave the defaults alone.

If the new model looks right, follow up with “Use it in `research` and leave `dev` as it is.” The agent can check the model ID, change the saved default and tell you whether an open client needs to reload.

## What you can ask for

| Task | Example |
| --- | --- |
| Create a sandbox | “Create a Pi sandbox called `docs` for this checkout. Use the local model on port 8000 and open it.” |
| Work over SSH | “On `gpu-box`, show me which sandboxes are running and which have container updates.” |
| Edit settings | “Give `dev` 8 GB of memory. Check whether that will interrupt my work before applying it.” |
| Connect a model | “Add port 8081 to my OpenCode sandbox. Keep the existing servers and show me the new models.” |
| Use OpenRouter | “Connect my saved OpenRouter key to `research`. List available models without changing the default or sending a paid request.” |
| [Use a Scratch VM](skills/ai-sandbox-factory/references/scratch.md) | “Check whether the server running Factory supports Scratch. If it does, show me how to test my Compose app in `dev`.” |
| [Develop a Scratch driver](skills/ai-sandbox-factory/references/scratch-driver.md) | “Check what virtualization is available on this Mac and which parts of a Factory driver I can test here.” |
| Troubleshoot | “Hermes still shows the old context window. Check what the server advertises and what Factory discovered.” |

## Install

Install the skill where your **coding agent** runs. Install [Factory](https://github.com/kyuz0/ai-sandbox-factory#readme) where the **sandboxes** run. For a remote server, use an SSH account that can run `ai-sandbox-factory list` and see the right sandboxes.

### Pi Coding Agent

[Pi](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/packages.md) can install the skill directly.

```sh
pi install git:github.com/kyuz0/ai-sandbox-factory-skill
```

Open Pi or run `/reload`, then try `/skill:ai-sandbox-factory List my sandboxes`.

### Claude Code, Antigravity and Codex

Clone once in a directory you plan to keep. Run the block for your agent from the checkout. These commands work in a Unix shell, including WSL. Start a fresh session after installing.

```sh
git clone https://github.com/kyuz0/ai-sandbox-factory-skill.git
cd ai-sandbox-factory-skill
```

#### Claude Code

```sh
mkdir -p "$HOME/.claude/skills"
dest="$HOME/.claude/skills/ai-sandbox-factory"
[ -e "$dest" ] || ln -s "$PWD/skills/ai-sandbox-factory" "$dest"
```

In [Claude Code](https://code.claude.com/docs/en/skills), try `/ai-sandbox-factory List my sandboxes`.

#### Antigravity CLI (agy)

```sh
mkdir -p "$HOME/.gemini/config/skills"
cp -R skills/ai-sandbox-factory "$HOME/.gemini/config/skills/"
```

Open [Antigravity CLI](https://antigravity.google/docs/skills/) and type `/ai-sandbox-factory List my sandboxes`. Use a real directory here. Keep this copy even if you also use the Codex symlink.

#### Codex

```sh
mkdir -p "$HOME/.agents/skills"
dest="$HOME/.agents/skills/ai-sandbox-factory"
[ -e "$dest" ] || ln -s "$PWD/skills/ai-sandbox-factory" "$dest"
```

In [Codex](https://developers.openai.com/codex/skills/), try `$ai-sandbox-factory List my sandboxes`. Pi also checks this location, so choose one installation if you use both.

## Update the skill

For a Pi package, run `pi update git:github.com/kyuz0/ai-sandbox-factory-skill`. For a checkout, run `git pull --ff-only` from the repository root. Linked installations pick up changes directly. For Antigravity, move the previous copy outside the skills directory and repeat the copy command. Start a fresh session to load the changes.

## How the skill works

[SKILL.md](skills/ai-sandbox-factory/SKILL.md) directs the agent to a short guide for the task at hand. Each guide includes the commands to run and what to check.

[Sandbox lifecycle](skills/ai-sandbox-factory/references/lifecycle.md) · [Factory and container updates](skills/ai-sandbox-factory/references/updates.md) · [Local models](skills/ai-sandbox-factory/references/local.md) · [Hosted providers](skills/ai-sandbox-factory/references/providers.md) · [Remote access](skills/ai-sandbox-factory/references/remote.md) · [Troubleshooting](skills/ai-sandbox-factory/references/troubleshooting.md) · [Source map](skills/ai-sandbox-factory/references/source.md)

If you cloned this repository and want an offline reference, run `git submodule update --init --depth 1` from the repository root. This checks out Factory’s source and docs under `upstream/ai-sandbox-factory`. Factory 2026.12.31.233517 added Scratch VMs on Linux. Check `ai-sandbox-factory scratch --help` on the Factory host to see whether your installation supports it.
