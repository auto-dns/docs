# CoreDNS

CoreDNS is authoritative for `home.example.com` and `lan.example.com`. It runs on port 5336 (not 53) to avoid conflict with Pi-hole.

## Corefile

```
home.example.com lan.example.com {
    etcd {
        path /skydns
        endpoint http://localhost:2379
        fallthrough
    }
    forward . 127.0.0.1:5335
    cache
    log
    errors
}

. {
    forward . 127.0.0.1:5335
    cache
    log
    errors
}
```

- The `etcd` plugin reads records from the local etcd node at the `/skydns` prefix.
- `fallthrough` passes unresolved names within `home.example.com`/`lan.example.com` down to the `forward` block (Unbound).
- All other names (`.`) are forwarded directly to Unbound.

## Record Format (SkyDNS)

Records are stored in etcd as JSON at `/skydns/{reversed-domain-parts}/{uuid}`:

```
Key:   /skydns/com/example/home/myapp/x1a2b3
Value: {"host":"192.168.2.10","type":"A","ttl":300}
```

The etcd plugin reconstructs the FQDN from the reversed path. `docker-coredns-sync` writes and maintains these records automatically.
