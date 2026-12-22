# EtherEdge RPC

[Louis-HK/Ethereedge-Node-Service](https://github.com/Louis-HK/Ethereedge-Node-Service) contains two Linux provisioning examples and outreach text under `templates/`. No managed RPC service or active domain was verified.

## What the scripts do

- `provisioning/install_geth.sh` uses apt and the Ethereum PPA, then starts Geth with nohup. It writes data under `$HOME/.ethereum` and logs to `geth.log`. Review the legacy sync flag against the selected Geth release.
- `provisioning/setup_rpc.sh` accepts `--domain` and `--key`. It writes an Nginx site, checks the configuration and reloads Nginx. Its HTTP listener compares the `X-API-Key` header and proxies to port 8545.

## Review before installation

Use a disposable Debian or Ubuntu environment with Bash. Inspect both scripts before granting administrative access. Syntax checks from the repository root require no service changes.

```sh
bash -n provisioning/install_geth.sh
bash -n provisioning/setup_rpc.sh
```

The examples contain no application environment file. The domain defaults to localhost. Avoid passing real credentials through command arguments. The Geth example listens on all interfaces, which can bypass the proxy. Restrict RPC to loopback before use. The proxy template provides HTTP only. A consensus client, authenticated engine connection, TLS and process supervision must be provisioned separately.

## Maintenance

There is no complete production deployment command. Check Geth logs, peer connectivity and both clients’ sync status before routing requests. Preserve the previous Nginx site and data directory before changes. Restore the prior site after configuration validation and check the local JSON-RPC response before allowing traffic.

See [LICENSE](LICENSE).
