# Unbound

Unbound is a full recursive resolver — it resolves from root without forwarding to any upstream provider (e.g., no 8.8.8.8 or 1.1.1.1). Runs on port 5335 on each DNS host.

## Configuration

```conf
# /etc/unbound/unbound.conf
server:
    interface: 127.0.0.1
    port: 5335
    do-ip4: yes
    do-ip6: yes
    do-udp: yes
    do-tcp: yes

    # Allow queries from Pi-hole and CoreDNS (both on loopback)
    access-control: 127.0.0.0/8 allow

    # Minimal responses (don't send authority/additional sections)
    minimal-responses: yes

    # Cache settings
    cache-max-ttl: 86400
    cache-min-ttl: 0

    # DNSSEC validation
    auto-trust-anchor-file: "/etc/unbound/root.key"

    # Performance
    num-threads: 4
    so-reuseport: yes
```

## Why Unbound?

- **Privacy**: resolves directly from root servers — no DNS queries leave to a third-party resolver
- **No single point of failure**: each DNS host has its own recursive resolver
- **DNSSEC**: validates responses from authoritative servers
