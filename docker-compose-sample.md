# Sample docker-compose

Anonymized reference for the full DNS stack. Replace all `<PLACEHOLDER>` values with your actual configuration.

## Base stack (`docker-compose.yaml`) — all three nodes

```yaml
version: "3.8"

services:

  pihole:
    image: pihole/pihole:latest
    container_name: pihole
    network_mode: host
    restart: unless-stopped
    environment:
      TZ: <YOUR_TIMEZONE>             # e.g. America/Chicago
      WEBPASSWORD: <PIHOLE_PASSWORD>
      FTLCONF_LOCAL_IPV4: <HOST_IP>
    volumes:
      - ./pihole/etc-pihole:/etc/pihole
      - ./pihole/etc-dnsmasq.d:/etc/dnsmasq.d
    labels:
      # docker-coredns-sync will register pihole<N>.home.example.com → <HOST_IP>
      coredns.enabled: "true"
      coredns.a.name: pihole<NODE_INDEX>.<YOUR_DOMAIN>
      coredns.a.value: <HOST_IP>

  coredns:
    image: coredns/coredns:1.12.1
    container_name: coredns
    network_mode: host
    restart: unless-stopped
    command: -conf /etc/coredns/Corefile
    volumes:
      - ./coredns:/etc/coredns:ro

  etcd:
    image: quay.io/coreos/etcd:v3.6.5
    container_name: etcd
    network_mode: host
    restart: unless-stopped
    command: >
      etcd
      --name <NODE_NAME>
      --data-dir /etcd-data
      --listen-client-urls http://0.0.0.0:2379
      --advertise-client-urls http://<HOST_IP>:2379
      --listen-peer-urls http://0.0.0.0:2380
      --initial-advertise-peer-urls http://<HOST_IP>:2380
      --initial-cluster-token <CLUSTER_TOKEN>
      --initial-cluster
        dns1=http://<DNS1_IP>:2380,dns2=http://<DNS2_IP>:2380,dns3=http://<DNS3_IP>:2380
      --initial-cluster-state new
    volumes:
      - etcd_data:/etcd-data

  unbound:
    image: klutchell/unbound:latest
    container_name: unbound
    network_mode: host
    restart: unless-stopped
    volumes:
      - ./unbound/etc/unbound.conf:/opt/unbound/etc/unbound/unbound.conf:ro

  pihole-exporter:
    image: ekofr/pihole-exporter:latest
    container_name: pihole-exporter
    restart: unless-stopped
    environment:
      PIHOLE_HOSTNAME: 127.0.0.1
      PIHOLE_PASSWORD: <PIHOLE_PASSWORD>
      PORT: 9617
    networks:
      - dns-exporter-net

  unbound-exporter:
    image: ghcr.io/letscontrolit/unbound-exporter:latest
    container_name: unbound-exporter
    restart: unless-stopped
    command: -unbound.host 127.0.0.1:8953
    network_mode: host

networks:
  dns-exporter-net:

volumes:
  etcd_data:
```

## Leader-only additions (`docker-compose.leader.yaml`)

```yaml
version: "3.8"

services:

  pihole-cluster-admin:
    image: ghcr.io/auto-dns/pihole-cluster-admin:latest
    container_name: pihole-cluster-admin
    restart: unless-stopped
    ports:
      - "8091:8081"
    env_file:
      - ./env/pihole-cluster-admin.env
    volumes:
      - pihole_cluster_admin_data:/var/lib/pihole-cluster-admin
    labels:
      traefik.enable: "true"
      traefik.http.routers.pihole-admin.rule: >
        Host(`pihole-admin.<YOUR_DOMAIN>`) || Host(`pihole-admin.<YOUR_ALT_DOMAIN>`)
      traefik.http.routers.pihole-admin.entrypoints: websecure
      traefik.http.services.pihole-admin.loadbalancer.server.port: "8081"

  auto-dns-webui:
    image: ghcr.io/auto-dns/auto-dns-webui:latest
    container_name: auto-dns-webui
    restart: unless-stopped
    network_mode: host
    environment:
      AUTO_DNS_WEBUI_APP_HOSTNAME: <LEADER_HOSTNAME>
      AUTO_DNS_WEBUI_ETCD_HOST: localhost
      AUTO_DNS_WEBUI_ETCD_PORT: 2379
      AUTO_DNS_WEBUI_SERVER_PORT: 8092
      AUTO_DNS_WEBUI_MCP_ENABLED: "true"
      AUTO_DNS_WEBUI_MCP_PORT: 8094
    labels:
      coredns.enabled: "true"
      coredns.a.dns-ui.name: dns-ui.<YOUR_DOMAIN>
      coredns.a.dns-ui.value: <LEADER_IP>

  nebula-sync:
    image: ghcr.io/lovelaze/nebula-sync:latest
    container_name: nebula-sync
    restart: unless-stopped
    environment:
      PRIMARY: http://127.0.0.1:80|<PIHOLE_PASSWORD>
      REPLICAS: >
        http://<DNS2_IP>:80|<PIHOLE_PASSWORD>,
        http://<DNS3_IP>:80|<PIHOLE_PASSWORD>
      FULL_SYNC: "false"
      RUN_GRAVITY: "true"
      CRON: "*/5 * * * *"

volumes:
  pihole_cluster_admin_data:
```

## env/pihole-cluster-admin.env.example

```bash
PIHOLE_CLUSTER_ADMIN_ENCRYPTION_KEY=<at-least-32-char-random-string>
PIHOLE_CLUSTER_ADMIN_SERVER_PORT=8081
PIHOLE_CLUSTER_ADMIN_SERVER_SESSION_SECURE=true
PIHOLE_CLUSTER_ADMIN_SERVER_SESSION_ALLOW_INSECURE_COOKIE=true
PIHOLE_CLUSTER_ADMIN_MCP_ENABLED=true
PIHOLE_CLUSTER_ADMIN_MCP_PORT=8093
```

## CoreDNS Corefile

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

## Makefile

The dns repo uses a `HOST_ROLE` env var to select which compose files to merge:

```makefile
include .env

ifeq ($(HOST_ROLE),leader)
  COMPOSE_FILES=-f docker-compose.yaml -f docker-compose.leader.yaml
else
  COMPOSE_FILES=-f docker-compose.yaml
endif

up:
	docker compose $(COMPOSE_FILES) up -d

down:
	docker compose $(COMPOSE_FILES) down

pull:
	docker compose $(COMPOSE_FILES) pull

logs:
	docker compose $(COMPOSE_FILES) logs -f
```

`.env` on each host contains `HOST_ROLE=leader` or `HOST_ROLE=follower`.
