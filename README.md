# AI Sandbox Factory skill

A coding agent can use [AI Sandbox Factory](https://github.com/kyuz0/ai-sandbox-factory) on the current machine or over SSH. It needs the Factory CLI on the machine that owns the sandboxes.

## Install

For Codex, run from a directory where you want to keep the checkout.

```sh
git clone https://github.com/kyuz0/ai-sandbox-factory-skill.git
cd ai-sandbox-factory-skill
mkdir -p "$HOME/.agents/skills"
ln -s "$PWD/skills/ai-sandbox-factory" "$HOME/.agents/skills/ai-sandbox-factory"
```

Other [Agent Skills](https://agentskills.io/specification) clients can load [the skill directory](skills/ai-sandbox-factory). The optional Factory source stays outside it. Run `git submodule update --init --depth 1` from this checkout to enable offline source lookup.

## Try it

- “Use $ai-sandbox-factory to create a Pi sandbox for this project on the build host. Use its local server on port 8000.”
- “I reduced the context window. Refresh the models in my Hermes and OpenCode sandboxes and verify the new limit. Keep the current selection.”
- “Connect OpenRouter to dev with my saved key and list the available models.”

See [SKILL.md](skills/ai-sandbox-factory/SKILL.md) for the workflow index.
