# Cloudflare Tunnel

The DNS stack services on the leader are exposed externally via a Cloudflare Tunnel — no open firewall ports or port-forwarding required.

## How it works

1. A `cloudflared` container runs on the leader and establishes an outbound connection to Cloudflare's network.
2. Cloudflare routes HTTPS requests for `*.home.example.com` (and `*.lan.example.com`) through the tunnel to the leader.
3. Traefik acts as the local reverse proxy on the leader, routing by hostname to the appropriate service.

## What's exposed

| URL | Service |
|---|---|
| `https://pihole-admin.home.example.com` | pihole-cluster-admin |
| `https://dns-ui.home.example.com` | auto-dns-webui |
| `https://pihole1.home.example.com` | Pi-hole UI (dns1) |
| `https://pihole2.home.example.com` | Pi-hole UI (dns2) |
| `https://pihole3.home.example.com` | Pi-hole UI (dns3) |

## Configuration

The `cloudflared` service is configured with a tunnel token from the Cloudflare Zero Trust dashboard. The ingress rules there map hostnames to the local Traefik address.

```yaml
cloudflared:
  image: cloudflare/cloudflared:latest
  restart: unless-stopped
  command: tunnel run
  environment:
    TUNNEL_TOKEN: <CLOUDFLARE_TUNNEL_TOKEN>
```

## MCP endpoints

The MCP servers (pihole-cluster-admin and auto-dns-webui) are intentionally NOT exposed via the Cloudflare Tunnel — they're accessible only from the local network (or via local Cloudflare Access policies if needed). This limits their attack surface.
