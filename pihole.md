# Pi-hole

Pi-hole v6 acts as the DNS server for each VLAN (port 53). All VLAN clients point to their respective Pi-hole as their DNS server.

## dnsmasq Configuration

`99-disable-0x20.conf` does two things:

1. **Routes local domain queries to CoreDNS**: sends `*.home.example.com` and `*.lan.example.com` to `127.0.0.1#5336` (CoreDNS) instead of upstream resolvers.

2. **Disables 0x20 encoding**: Pi-hole uses 0x20 bit randomization for DNS cache poisoning resistance, but Unbound strips it from responses, which causes cache failures. Disabled for the Unbound forwarder address.

```conf
# /etc/dnsmasq.d/99-disable-0x20.conf
server=/home.example.com/127.0.0.1#5336
server=/lan.example.com/127.0.0.1#5336
# Disable 0x20 for unbound (it strips the encoding)
server=127.0.0.1#5335
no-rebind-localhost=127.0.0.1#5335
```

## Upstream DNS

Pi-hole's upstream DNS resolver is `127.0.0.1#5335` (Unbound) for all queries that don't match the local domain overrides.

## Blocklist Sync

Pi-hole gravity/blocklists are synced from the leader to followers every 5 minutes by [nebula-sync](https://github.com/lovelaze/nebula-sync). This ensures all nodes block the same domains. The custom allow/block rules (managed by pihole-cluster-admin) are synced separately and immediately cluster-wide.
