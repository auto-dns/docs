# docker-coredns-sync

[Source](https://github.com/auto-dns/docker-coredns-sync) | [Docker image](https://ghcr.io/auto-dns/docker-coredns-sync)

Watches Docker container events on a homelab server and automatically registers/deregisters A and CNAME records in etcd (SkyDNS format) so CoreDNS can resolve them.

## How it works

1. Subscribes to Docker events (start/stop/die)
2. On each event, scans running containers for `coredns.enabled=true` label
3. Parses DNS record labels (`coredns.a.name`, `coredns.cname.name`, etc.)
4. On each poll interval, acquires an etcd distributed lock and reconciles desired vs actual records

## Container Label Format

Opt a container in with `coredns.enabled: "true"`, then add record labels:

```yaml
labels:
  coredns.enabled: "true"

  # A record: myapp.home.example.com → <HOST_IP> (defaults to DOCKER_COREDNS_SYNC_APP_HOST_IPV4)
  coredns.a.name: myapp.home.example.com

  # A record with explicit value
  coredns.a.name: myapp.home.example.com
  coredns.a.value: 192.168.2.10

  # CNAME record
  coredns.cname.name: alias.home.example.com
  coredns.cname.value: myapp.home.example.com

  # Aliased records (multiple A or CNAME on the same container)
  coredns.a.web.name: web.home.example.com
  coredns.a.api.name: api.home.example.com
  coredns.a.api.value: 192.168.2.20
```

## Deployment

Runs on homelab servers (not DNS hosts). One instance per Docker daemon.

```yaml
docker-coredns-sync:
  image: ghcr.io/auto-dns/docker-coredns-sync:latest
  restart: unless-stopped
  volumes:
    - /var/run/docker.sock:/var/run/docker.sock:ro
  environment:
    DOCKER_COREDNS_SYNC_APP_HOSTNAME: homeserver
    DOCKER_COREDNS_SYNC_APP_HOST_IPV4: 192.168.2.10
    DOCKER_COREDNS_SYNC_ETCD_ENDPOINTS: >
      http://<DNS1_IP>:2379,http://<DNS2_IP>:2379,http://<DNS3_IP>:2379
```

See the [full README](https://github.com/auto-dns/docker-coredns-sync) for all config options.
