# Local chat models · Pi, Hermes, OpenCode

## Refresh an existing port

Host-loopback models require rootless Podman. Check `show "$name" --section settings --json` for `local_model_ports` (including ranges). Use the running sandbox. After a server swap or context change, refresh each requested sandbox separately. A list without `--refresh` reads the saved catalogue.

```sh
ai-sandbox-factory models list "$name" --local --refresh --json
```

Check `.models[]` for `provider`, `id`, `contextWindow`, `maxTokens`, `reasoning` and `input`. Compare the requested limit with the server’s advertised per-request context. Output tokens and context are different limits. For refresh alone, stop here. Report a missing previous model instead of choosing a substitute.

## Switch the default

Use the exact provider and ID from the same result row. `local-8000` is a credential scope. Never derive the provider ID from the port.

```sh
ai-sandbox-factory models select "$name" --local --provider "$provider" --model "$model" --json
```

Match the returned `provider` and `model`. An active Pi session keeps its selection until `/model`. Reopen Hermes or OpenCode to load the default when safe. Verify the effective model in the client. For a live check, use a harmless fresh turn and check the response and model identity. `models test` is hosted-only.

## Add a server

Check the host listener and `/v1/models` for an OpenAI-compatible endpoint. If the port is already configured, use refresh above. Otherwise set `port` to the confirmed port number. Merge into the saved settings without dropping other providers, ports or rules.

```sh
set -eu
umask 077
work=$(mktemp -d)
ai-sandbox-factory show "$name" --section settings --json > "$work/current.json"
jq -e --arg port "$port" '
  def add_once($v): if index($v) then . else . + [$v] end;
  (.local_model_ports // "" | split(",") | map(select(length > 0))) as $ports
  | ($port | tonumber) as $p
  | if any($ports[]; split("-") | map(tonumber) | .[0] <= $p and $p <= .[-1])
    then error("Port already configured. Refresh instead.") else . end
  | {local_model_ports: (($ports + [$port]) | join(","))}
  + (if .network == "allowlist" then
       {allowlist: ((.allowlist // "" | split("\n") | map(select(length > 0)))
         | add_once("local-model.internal:" + $port) | join("\n"))}
     else {} end)
  + (if (.model_providers // {} | has("local")) then {}
     else {model_providers: ((.model_providers // {}) + {local:{}})} end)
' "$work/current.json" > "$work/change.json"
```

Continue at the preview in [Edit](lifecycle.md#edit) using this same directory and file. Expect possible container replacement. Recheck the port, then refresh and select only as requested. For a protected local server, check `credentials status "$name" --local --json` and see [Providers](providers.md).

## Separate media endpoints

Check installed support first. Keep media ports out of the chat catalogue.

```sh
ai-sandbox-factory models speech --source local --port "$asr" --json
ai-sandbox-factory models speech --source local --port "$tts" --output --json
ai-sandbox-factory models images --port "$images" --json
ai-sandbox-factory update "$name" --hermes-images "$images" "$image_model" --preview --json
```

For voice, inspect `show "$name" --section controls --json` and merge the selected voice fields into the complete saved `options` before [previewing](lifecycle.md#edit).

For Hermes image generation, apply the reviewed flags with `--revision "$revision"` in place of `--preview`. Verify generation and editing separately when requested. An image-capable chat model accepts pictures as input.
