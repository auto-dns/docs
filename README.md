# auto-dns Documentation

Deployment and architecture reference for the home DNS stack running on three Raspberry Pi nodes.

## Pages

- [Architecture Overview](architecture.md) — full stack diagram, DNS resolution flow, components
- [Hardware & Network](hardware.md) — Raspberry Pi hosts, roles, network topology
- [Pi-hole](pihole.md) — DNS server, dnsmasq configuration
- [CoreDNS](coredns.md) — authoritative DNS for local domains, etcd plugin
- [etcd](etcd.md) — distributed key-value store for DNS records (SkyDNS format)
- [Unbound](unbound.md) — recursive resolver (no forwarders)
- [docker-coredns-sync](docker-coredns-sync.md) — automatic DNS registration from Docker labels
- [pihole-cluster-admin](pihole-cluster-admin.md) — cluster management UI + MCP
- [auto-dns-webui](auto-dns-webui.md) — DNS record browser UI + MCP
- [Cloudflare Tunnel](cloudflare-tunnel.md) — secure external access without port-forwarding
- [Sample docker-compose](docker-compose-sample.md) — anonymized reference deployment

## Stack at a glance

```
VLAN clients
    ↓ :53
Pi-hole ── *.home.example.com / *.lan.example.com ──→ CoreDNS :5336
    │                                               │
    │                                           etcd cluster
    │                                               │
    └──── everything else ──────────────────→ Unbound :5335
```

Each DNS host (dns1/dns2/dns3) runs Pi-hole, CoreDNS, etcd, and Unbound.
The leader additionally runs pihole-cluster-admin and auto-dns-webui.
docker-coredns-sync runs on homelab servers (not on DNS hosts) and writes records to etcd.
