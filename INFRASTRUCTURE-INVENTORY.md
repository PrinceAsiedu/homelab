# Homelab Architecture and Infrastructure Inventory

**Verified:** 2026-11-11 over `ssh homelab`  
**Authoritative scope:** current observed state only; historical or planned components are labelled.

## Host

| Item | Value | Status |
|---|---|---|
| Hostname | `homelab` | verified |
| Hardware | Toshiba Satellite P750 | verified |
| OS | Ubuntu 26.04.1 LTS | verified |
| Kernel | Linux 7.0.0-42-generic | verified |
| Architecture | x86_64 | verified |
| Primary user | `ipsix`, uid/gid 1000 | verified |
| LAN | `enp2s0`, `192.168.1.102/24` | verified |
| Gateway | `192.168.1.1` | verified |
| Tailscale | `tailscale0`, `100.117.235.97/32` | verified |
| Storage | `/dev/sda2`, ext4, 458G, 51G used, 384G free | verified |
| SMART | overall health passed; historical temperature attribute warning | verified |
| CPU/RAM | i7-2630QM, 4c/8t, 16 GiB | historical build-book record; reverify |

## Runtime

| Component | Current state |
|---|---|
| Podman | 5.7.0 |
| Rootless user | `ipsix` |
| User lingering | enabled (`Linger=yes`) |
| Quadlet source | `/home/ipsix/.config/containers/systemd/` |
| Persistent data | `/srv/homelab/data/` |
| Rootful Tetragon source | `/etc/containers/systemd/tetragon.container`; active state unverified |

## Containers

| Name | Image | Networks | Exposure/state |
|---|---|---|---|
| `caddy` | `docker.io/library/caddy:2.11.9` | proxy | host 80/443; active healthy |
| `authelia` | `docker.io/authelia/authelia:4.39.28` | proxy | host loopback 9091; active healthy |
| `forgejo` | `codeberg.org/forgejo/forgejo:17.0.1-rootless` | proxy, internal | native 3000; active healthy |
| `woodpecker-server` | `docker.io/woodpeckerci/woodpecker-server:v3.20.1` | ci, proxy | internal 8000/9000; active |
| `woodpecker-agent` | `docker.io/woodpeckerci/woodpecker-agent:v3.20.1` | ci | Podman socket; active |
| `zot` | `ghcr.io/project-zot/zot:v2.1.23` | proxy | native 5000; active |
| `netdata` | `docker.io/netdata/netdata:v2.12.3` | proxy | native 19999; active healthy |
| `openobserve` | `public.ecr.aws/zinclabs/openobserve:v1.1.2` | proxy | native 5080; active |
| `alloy` | `docker.io/grafana/alloy:v1.21.3` | proxy | local admin 127.0.0.1:12345; active |

Stopped historical containers named `focused_vaughan`, `recursing_joliot`, `eloquent_lumiere`, and `zen_carson` use floating Authelia `latest` images and exited weeks earlier. They are not part of the active architecture.

## Networks and dependencies

```text
LAN/Tailscale
    -> Caddy :80/:443
        -> Authelia (forward-auth)
        -> Forgejo
        -> Woodpecker server
        -> Zot
        -> Netdata
        -> OpenObserve

Woodpecker server <-> Woodpecker agent
    -> rootless Podman socket
    -> CI network

Caddy logs + Tetragon logs
    -> Alloy
    -> OpenObserve
```

## Persistent paths

| Path | Purpose |
|---|---|
| `/srv/homelab/data/caddy` | Caddyfile, CA data/config, access logs |
| `/srv/homelab/data/authelia` | Authelia configuration, SQLite data, secret files |
| `/srv/homelab/data/forgejo` | Forgejo application/repository data and CA certificate |
| `/srv/homelab/data/woodpecker/server` | Woodpecker server state/SQLite |
| `/srv/homelab/data/woodpecker/agent` | agent state |
| `/srv/homelab/data/woodpecker/*_secret` | agent, gRPC, and Forgejo client secrets |
| `/srv/homelab/data/zot` | registry data, config, auth, OIDC credentials |
| `/srv/homelab/data/netdata` | Netdata config/cache/database |
| `/srv/homelab/data/openobserve` | OpenObserve data and environment file |
| `/srv/homelab/data/alloy` | Alloy configuration and read-position state |
| `/srv/homelab/data/tetragon/logs` | Tetragon log input expected by Alloy; producer state unverified |

## Reverse proxy routes

| Host | Backend | Boundary |
|---|---|---|
| `auth.homelab.test` | `authelia:9091` | portal bypass |
| `homelab.test` | Caddy response | Authelia |
| `test.homelab.test` | Caddy response | Authelia |
| `git.homelab.test` | `forgejo:3000` | Forgejo native/OIDC |
| `ci.homelab.test` | `woodpecker-server:8000` | Authelia except webhook/health paths |
| `registry.homelab.test` | `zot:5000` | Zot 401/OIDC/htpasswd |
| `netdata.homelab.test` | `netdata:19999` | Authelia |
| `observe.homelab.test` | `openobserve:5080` | Authelia plus OpenObserve login |

TLS is Caddy internal CA. The CA certificate may be installed on trusted clients; server private keys and secret files must not leave the host.

## Firewall and SSH

UFW is active:

```text
default deny incoming
default allow outgoing
default deny routed
22/tcp from 192.168.1.0/24
80/tcp from 192.168.1.0/24
443/tcp from 192.168.1.0/24
192.168.1.102:53/tcp and udp from 192.168.1.0/24
8443/tcp from 192.168.1.0/24
8445/tcp from 192.168.1.0/24
2222/tcp from 192.168.1.0/24
8000/tcp from 192.168.1.0/24
```

SSH effective policy disables root, password, and keyboard-interactive authentication and permits public-key authentication. X11 and TCP forwarding remain enabled. The purpose of 8443/8445 and the continued need for 2222/8000 require follow-up.

## Systemd units

Generated user units verified:

```text
alloy.service
authelia.service
caddy.service
forgejo.service
netdata.service
openobserve.service
woodpecker-agent.service
woodpecker-server.service
zot.service
```

All are generated from rootless Quadlets under the `ipsix` user manager. System-level DNS, Tailscale, UFW, SSH, and any rootful Tetragon units require a separate `systemctl` audit before being listed as active.

## External dependencies

- Ubuntu repositories and kernel/initramfs packages.
- Container registries: Docker Hub, Codeberg, Amazon ECR Public, and GHCR.
- LAN router at `192.168.1.1`.
- Tailscale control plane.
- Client trust stores for the Caddy internal CA.
- Forgejo OAuth/OIDC relationship with Authelia.
- Woodpecker Forgejo OAuth relationship and rootless Podman socket.

## Current gaps

- Backup destination and restore test are not verified.
- DNS implementation behind the firewall's port 53 rules is unknown.
- Rootful Tetragon enforcement state is unknown.
- The consumers of ports 8443, 8445, 2222, and 8000 are not fully reconciled with current container publishing.
- CPU/RAM and historical disk error details need a fresh recorded probe.
