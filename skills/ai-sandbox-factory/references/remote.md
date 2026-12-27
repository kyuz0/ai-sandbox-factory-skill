# Remote host

Use the approved SSH alias and the account that owns Factory state. Run the same workflows there. An empty inventory can mean the wrong account, rootless engine or state directory.

```sh
ssh -T "$host" 'command -v ai-sandbox-factory && ai-sandbox-factory --version && ai-sandbox-factory list --json'
```

If PATH differs, use the verified remote executable. For custom state put `--state-dir "$state"` before the subcommand consistently. Resolve workspace, mounts, settings files and local model ports on that host. Keep shell variables on the correct side of SSH. Pass a confirmed inventory name using Factory’s restricted name alphabet. Keep the remote command simple. You can parse JSON locally if the remote host lacks `jq`.

```sh
case "$name" in
  ''|*[!a-z0-9-]*|-*) exit 1 ;;
esac
ssh -T "$host" "ai-sandbox-factory show $name --section containers --json"
```

For the Factory manager, reserve the same free loopback port on both ends. Have the user run the second command in a private terminal and open the one-use URL while forwarding stays up. Avoid launching a desktop client on a headless server.

```sh
# Terminal 1
ssh -N -L 127.0.0.1:8765:127.0.0.1:8765 -o ExitOnForwardFailure=yes "$host"
# Terminal 2
ssh "$host" 'ai-sandbox-factory web open --no-browser --port 8765'
```

Check the returned port matches the tunnel. The manager, sandbox editor and Hermes Mobile gateway have separate ports and authentication.
