# etcd

etcd forms a 3-node Raft cluster across all three DNS hosts. It stores DNS records in SkyDNS format for CoreDNS to read.

## Cluster

- Port 2379 (client), 2380 (peer)
- Each node connects to all three peer addresses at startup
- No TLS in the home network deployment (internal VLAN only)

## Key format (SkyDNS)

```
/skydns/{zone-reversed}/{name-reversed}/{uuid}
```

Example: `foo.home.example.com` → `/skydns/com/example/home/foo/x1`

Value JSON:
```json
{
  "host": "192.168.2.10",
  "type": "A",
  "ttl": 300,
  "owner_hostname": "homeserver",
  "owner_container_id": "abc123",
  "owner_container_name": "myapp"
}
```

## Useful commands

```bash
# Inside a container with etcdctl
etcdctl --endpoints http://localhost:2379 get --prefix /skydns
etcdctl --endpoints http://localhost:2379 endpoint status
etcdctl --endpoints http://localhost:2379 member list
```

## Who writes to etcd

Only `docker-coredns-sync` instances (running on homelab servers) write to etcd. The DNS hosts themselves are read-only consumers. This is intentional — the homelab servers know which containers are running and what IPs they're on.
