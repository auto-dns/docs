# Architecture Overview

## DNS Resolution Flow

```
VLAN clients
    ↓ UDP/TCP port 53
Pi-hole (Pi-hole v6, network_mode: host)
    │
    ├── *.home.example.com / *.lan.example.com
    │       ↓ dnsmasq override → 127.0.0.1#5336
    │   CoreDNS (port 5336)
    │       │
    │       ├── record found in etcd → return A/CNAME
    │       └── not in etcd → fallthrough to Unbound :5335
    │
    └── everything else
            ↓
        Unbound (port 5335, recursive, no forwarders)
```

1. **Pi-hole** is each VLAN's DNS server (port 53). It blocks ad/tracking domains and uses a dnsmasq override (`99-disable-0x20.conf`) to route `*.home.example.com` and `*.lan.example.com` to CoreDNS. All other queries go to Unbound. 0x20 encoding is disabled because Unbound strips it from responses, which confuses Pi-hole's cache.

2. **CoreDNS** is authoritative for `home.example.com` and `lan.example.com`. It reads records from etcd using the SkyDNS etcd plugin (prefix `/skydns`). Unresolved names fall through to Unbound.

3. **Unbound** is a full recursive resolver (resolves from root, no forwarders). Used by both Pi-hole (for general queries) and CoreDNS (fallthrough).

4. **etcd** is a 3-node Raft cluster. Records are stored at `/skydns/{reversed-domain-parts}/{uuid}` as JSON with host, type, owner metadata. Written by `docker-coredns-sync` instances running on homelab servers.

## Components per Host

All three nodes (dns1/dns2/dns3) run:
- `pihole` — Pi-hole v6, `network_mode: host`, port 53
- `coredns` — CoreDNS 1.12.x, `network_mode: host`, port 5336, reads `./coredns/Corefile`
- `etcd` — coreos/etcd, `network_mode: host`, port 2379, 3-node Raft cluster
- `unbound` — klutchell/unbound, `network_mode: host`, port 5335
- `pihole-exporter` + `unbound-exporter` — Prometheus exporters

**Leader only** additionally runs:
- `pihole-cluster-admin` — cluster management UI (port 8091), fronted by Traefik
- `auto-dns-webui` — DNS record browser (port 8092), fronted by Traefik

## External Access

Services on the leader are exposed externally via a Cloudflare Tunnel (no open ports or port-forwarding required). Traefik acts as the local reverse proxy; the CF tunnel connects to Traefik.

Accessible URLs (when CF tunnel is running):
- `https://pihole-admin.home.example.com` / `pihole-admin.lan.example.com` → pihole-cluster-admin
- `https://dns-ui.home.example.com` / `dns-ui.lan.example.com` → auto-dns-webui
- `https://pihole1.home.example.com` / `pihole2.home.example.com` / `pihole3.home.example.com` → individual Pi-hole UIs

## docker-coredns-sync Placement

`docker-coredns-sync` runs on **homelab servers** (not the DNS hosts). Each server instance:
- Mounts `/var/run/docker.sock` to watch container events
- Connects to all three etcd nodes
- Registers/deregisters DNS records for containers that opt in via Docker labels

This separation keeps the DNS infrastructure isolated from the homelab Docker daemons.
