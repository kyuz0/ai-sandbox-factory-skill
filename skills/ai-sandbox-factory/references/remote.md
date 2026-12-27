# Remote host

Use the approved SSH alias and the account that owns Factory state. Run the same workflows there. An empty inventory can mean the wrong account, rootless engine or state directory.

```sh
ssh -T "$host" 'command -v ai-sandbox-factory && ai-sandbox-factory --version && ai-sandbox-factory list --json'
```

If PATH differs, use the verified remote executable. For custom state put `--state-dir "$state"` before the subcommand consistently. Resolve workspace, mounts, settings files and local model ports on that host. Keep shell variables on the correct side of SSH. Use a quoted heredoc for multiple commands without secret input.

```sh
ssh -T "$host" 'sh -se' <<'REMOTE'
name=dev  # replace with the confirmed sandbox
ai-sandbox-factory show "$name" --section containers --json
ai-sandbox-factory models list "$name" --local --json
REMOTE
```

For the Factory manager, reserve the same free loopback port on both ends. Have the user open the one-use URL from their private terminal while forwarding stays up.

```sh
# Terminal 1
ssh -N -L 127.0.0.1:8765:127.0.0.1:8765 -o ExitOnForwardFailure=yes "$host"
# Terminal 2
ssh "$host" 'ai-sandbox-factory web open --no-browser --port 8765'
```

Check the returned port matches the tunnel. The manager, sandbox editor and Hermes Mobile gateway have separate ports and authentication.
