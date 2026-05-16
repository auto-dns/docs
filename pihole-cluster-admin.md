# pihole-cluster-admin

[Source](https://github.com/auto-dns/pihole-cluster-admin) | [Docker image](https://ghcr.io/auto-dns/pihole-cluster-admin)

Web UI for managing multiple Pi-hole v6 instances as a single cluster. Runs on the leader node only.

## Setup

1. Add to `docker-compose.leader.yaml` (see [Sample docker-compose](docker-compose-sample.md))
2. Run `make up` on the leader
3. Open `https://pihole-admin.<YOUR_DOMAIN>` (or `http://<LEADER_IP>:8091`)
4. Complete the first-run setup: create an admin account, then add your Pi-hole nodes (URL + Pi-hole password)

Pi-hole node credentials are stored encrypted in SQLite — **not** in a config file. The `PIHOLE_CLUSTER_ADMIN_ENCRYPTION_KEY` env var is the only required secret.

## Key Config

| Env Var | Description |
|---|---|
| `PIHOLE_CLUSTER_ADMIN_ENCRYPTION_KEY` | AES-256 key for node credentials (≥ 32 chars, required) |
| `PIHOLE_CLUSTER_ADMIN_SERVER_PORT` | HTTP port (default 8081) |
| `PIHOLE_CLUSTER_ADMIN_MCP_ENABLED` | Enable MCP server (`true`/`false`) |
| `PIHOLE_CLUSTER_ADMIN_MCP_PORT` | MCP server port (required if enabled) |

See the [full README](https://github.com/auto-dns/pihole-cluster-admin) for the complete config reference.

## MCP

When `MCP_ENABLED=true`, Claude (or any MCP client) can manage the cluster:

```
http://<leader-ip>:<mcp-port>/mcp
```

Tools: `get_cluster_health`, `get_blocking_status`, `set_cluster_blocking`, `set_node_blocking`, `get_query_logs`, `list_domain_rules`, `add_domain_rule`, `remove_domain_rule`.
