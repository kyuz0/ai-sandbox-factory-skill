# OpenRouter and other providers

Factory routes hosted requests through its inference companion and updates the allowlist. Keep general web access unchanged. For a running sandbox, inspect existing connections and matching saved key references on the owning host.

```sh
ai-sandbox-factory models connections "$name" --json
ai-sandbox-factory credentials list --json
ai-sandbox-factory credentials status "$name" --json
```

## Connect OpenRouter

Reuse an existing configured connection if possible. To add one, match provider and endpoint before using the requested saved key. Model management here covers Pi, Hermes and OpenCode. For agents with native sign-in, check `primary-login --help`.

```sh
umask 077
work=$(mktemp -d)
printf '%s\n' '{"provider":"openrouter"}' > "$work/connection.json"
ai-sandbox-factory models connect "$name" --settings-file "$work/connection.json" --saved-key "$ref" --json
```

Alternatively use `--key-stdin < "$private_key_file"` in place of `--saved-key "$ref"` with a key-only file on the target host. Run `set +x` before handling credentials. Use `--remember "$label"` only when asked to save for reuse. Keep raw credentials out of argv, settings, logs and chat. Recheck connection and key status. Remove your temporary connection file.

## Discover, test, select

```sh
ai-sandbox-factory models list "$name" --provider openrouter --refresh --json
```

Check `.warning` for fallback to saved results. Choose an exact `.models[].id` including its vendor prefix. Only test with authorization for a potentially billable request. Selection and testing are independent.

```sh
ai-sandbox-factory models test "$name" --provider openrouter --model "$model" --json
ai-sandbox-factory models select "$name" --provider openrouter --model "$model" --json
```

Verify the returned pair and [client selection](local.md#switch-the-default). An OpenCode provider needs catalogue entries on launch. Confirm the model is visible before claiming success.

## Other routes

- Together uses `{"provider":"together"}`. For Azure deployments and Bedrock profiles see [Factory CLI](https://github.com/kyuz0/ai-sandbox-factory/blob/main/docs/cli.md). Match endpoint, region and authentication method.
- Installed adapters use `provider list`, `model_providers` settings and `models list` / `models select` with `--provider "$provider" --plugin`.
- For a local server with a saved key use `ai-sandbox-factory credentials assign "$name" --provider "local-$port" --ref "$ref"`, then [refresh](local.md).
