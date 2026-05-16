# auto-dns-webui

[Source](https://github.com/auto-dns/auto-dns-webui) | [Docker image](https://ghcr.io/auto-dns/auto-dns-webui)

Read-only web UI for browsing DNS records stored in etcd. Runs on the leader node only.

## What it shows

All A/AAAA/CNAME records registered by `docker-coredns-sync` across homelab servers. Searchable/filterable by name, type, and source host.

## Key Config

| Env Var | Description |
|---|---|
| `AUTO_DNS_WEBUI_APP_HOSTNAME` | Logical hostname for this node (required) |
| `AUTO_DNS_WEBUI_ETCD_HOST` | etcd host (default `localhost`) |
| `AUTO_DNS_WEBUI_ETCD_PORT` | etcd port (default `2379`) |
| `AUTO_DNS_WEBUI_SERVER_PORT` | HTTP port (default `8080`) |
| `AUTO_DNS_WEBUI_MCP_ENABLED` | Enable MCP server (`true`/`false`) |
| `AUTO_DNS_WEBUI_MCP_PORT` | MCP server port |

See the [full README](https://github.com/auto-dns/auto-dns-webui) for all config options.

## MCP

When `MCP_ENABLED=true`, Claude can query the live DNS record set:

```
http://<leader-ip>:<mcp-port>/mcp
```

Tools: `list_dns_records`, `get_dns_record`, `get_records_by_host`.
