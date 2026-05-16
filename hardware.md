# Hardware & Network

## DNS Hosts

Three Raspberry Pi nodes form the DNS cluster:

| Host | Role | IP | Notes |
|---|---|---|---|
| dns1 | **Leader** | `<DNS1_IP>` | Runs all base services + pihole-cluster-admin, auto-dns-webui, nebula-sync |
| dns2 | Follower | `<DNS2_IP>` | Runs base services only |
| dns3 | Follower | `<DNS3_IP>` | Runs base services only |

All hosts are ARM64 (Raspberry Pi). Docker images are built via GitHub Actions CI and pushed to `ghcr.io/auto-dns/*` — not built on the RPis themselves.

## Homelab Servers

Separate homelab servers (e.g., `homeserver` at `<HOMELAB_IP>`) run `docker-coredns-sync`, which connects to all three etcd nodes and registers DNS records for Docker containers that opt in.

## Architecture Decision: Leader

The leader distinction is purely for services that need one instance (pihole-cluster-admin, auto-dns-webui, nebula-sync). etcd is a 3-node Raft cluster; Pi-hole nodes are identical. If the leader fails, a follower can be promoted manually by adding `HOST_ROLE=leader` to its `.env` and running `make up`.
