# Homelab Build Book — From Foundation to Finished Private Platform

**Revision:** 2026-11-11 (supply-chain CI pipeline live; Stage 20 policy gates enforced in CI and on the host; observability rebuilt on Netdata + OpenObserve + Alloy; Stage 27 Tetragon now enforces kernel APIs with kprobe Override plus BPF LSM host-integrity hooks, with no GRUB dependency; boot-safety check added; desktop-to-server cleanup completed)
**Target host:** `homelab`
**OS:** Ubuntu Server 26.04.1 LTS
**Architecture:** x86-64
**Runtime standard:** rootless Podman + systemd user Quadlet  
**Private domain:** `homelab.test`
**LAN IP:** `192.168.1.102`
**Primary interface:** `enp2s0`  
**Primary user:** `ipsix`  
**Image baseline:** pinned stable releases, verified 2026-11-09; observability pins verified 2026-11-10 (see §55)

## Current deployment status (reviewed 2026-12-18)

This plan is the original build sequence. The live source of truth for what is running now is `INFRASTRUCTURE-INVENTORY.md` and `HOME-SERVER-PLAYBOOK.md`. This section summarizes plan-vs-reality.

**Deployed / live (core platform):**
- Stage 0-7 host baseline, Podman, networks, dirs, Tailscale, Caddy, temporary name resolution
- Stage 8 Forgejo (`17.0.2-rootless`, SSH on `192.168.1.102:2222`)
- Stage 9 Zot (`v2.1.23`)
- Stage 10 Woodpecker CI (`v3.21.0` server+agent) — chosen over Actions runner
- Stage 12-17 supply-chain CI pipeline demo (Gitleaks, Semgrep, Trivy, Syft, cosign, policy gates) as Woodpecker pipeline; no always-on scanner services
- Stage 21 Netdata (`v2.13.0`)
- Stage 22 OpenObserve (`v1.2.0`)
- Stage 23 Alloy (`v1.22.0`)
- Stage 27 Tetragon (`v1.8.0`, rootful, enforcing)
- Stage 33 Local DNS (Technitium `15.6.2`)
- Stage 34/35 Authelia (`4.39.28`) + Forgejo OIDC
- Stage 36 Caddy internal CA trust distributed to clients/containers as needed
- Stage 37 Observability integration (Alloy -> OpenObserve, Caddy/Authelia logs)
- Supporting: PostgreSQL `18.7-trixie`, pgAdmin `9.19.0`

**Not deployed yet (services/components, in plan order):**
1. **Stage 11 Forgejo Actions runner** — optional alternative; Woodpecker is the active CI. Deploy only if Actions workflows are needed.
2. **Stage 21 Dependency-Track** — not deployed (no dedicated service). SBOMs exist from CI.
3. **Stage 22 GUAC** — not deployed.
4. **Stage 24 Policy (Kyverno)** — not deployed (Kubernetes-only; CI policy gates already exist).
5. **Stage 26 Availability monitoring (Uptime Kuma)** — not deployed.
6. **Stage 28 Metrics endpoints on the stack** — not deployed (config work: expose/scrape Caddy/Forgejo/Zot/Authelia/Podman metrics).
7. **Stage 29 Traces (Tempo)** — not deployed.
8. **Stage 32 Vaultwarden** — not deployed (personal services phase).
9. **Stage 33 Jellyfin** — not deployed.
10. **Stage 34 Nextcloud** — not deployed.
11. **Stage 35 Immich** — not deployed.
12. **Stage 36 Paperless-ngx** — not deployed.
13. **Stage 42 Backups** — not deployed (**critical gap given failing `/dev/sda` SMART**).
14. **Stage 43 Database backups** — not deployed.
15. **Stage 44 Disaster recovery drill** — not deployed.

**Explicitly not planned as active now:** Grype, CodeQL service, Kyverno runtime, Tracee, Falco, Harbor, Prometheus/Grafana/Loki/Tempo as a separate stack (OpenObserve/Alloy/Netdata cover current needs), any knowledge-base/LLM service on this host.

**Recommended next service deployments (priority order):**
- First: **Backups + DB backups + restore drill (Stages 42-44)** — the disk is marginal and no off-host copy exists.
- Then: **Uptime Kuma (Stage 26)** for simple availability visibility, and/or **Stage 28 metrics endpoints** to complete observability.
- Then: personal services (Vaultwarden first if passwords/secrets need a home, then others as needed).
- Defer: Dependency-Track/GUAC/Tempo until there is a concrete use; they add maintenance.

---

## 0. Purpose

This is the executable deployment companion to the Homelab Build Plan.

The objective is not to install a pile of unrelated applications. The finished system should form a coherent private platform containing:

- Tailscale private remote access
- Caddy edge/reverse proxy
- local HTTPS using Caddy's internal CA
- Forgejo source control
- CI/CD
- OCI image storage
- software supply-chain security
- SBOM generation and vulnerability analysis
- provenance and signing
- policy enforcement
- observability
- runtime security
- personal services
- backup and disaster recovery

The original architecture explicitly calls for rootless Podman, Quadlet, Caddy, Tailscale, Authelia, local DNS, Forgejo, CI/CD, supply-chain tooling, observability, runtime security, personal services, and recovery. This document preserves that architecture while changing the **deployment order** so that applications are made functional first; authentication and DNS are integrated after the application layer is stable.

The source plan also warns that the 500 GB HDD has previously reported ATA/UNC and CRC errors, so this machine must never be the only copy of important data.

---

# 1. Operating Rules

## 1.1 Runtime rule

Use:

```text
rootless Podman
    +
systemd --user
    +
Quadlet
```

Do not install Docker merely because an upstream project uses Docker examples.

Podman officially supports rootless Quadlet files under:

```text
~/.config/containers/systemd/
```

and Quadlet generates systemd units from those files.

Official reference:

https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html

## 1.2 Service rule

Every long-running service must have:

1. persistent data location
2. Quadlet definition or documented upstream deployment definition
3. network placement
4. health check
5. backup location
6. update procedure
7. rollback procedure
8. dependency list
9. documented host exposure

## 1.3 Security rule

Do not expose these directly to the LAN unless there is a deliberate administrative reason:

```text
9091  Authelia
3000  Forgejo
8000  CI
5432  PostgreSQL
6379  Redis
8080  internal application APIs
3100  Loki
3200  Tempo
```

The normal path is:

```text
client
  |
  v
Caddy :443
  |
  v
application container
```

## 1.4 Authentication rule

For the initial deployment phase:

```text
Applications work
        ↓
Caddy routing works
        ↓
local HTTPS works
        ↓
DNS works
        ↓
Authelia/SSO
        ↓
policy enforcement
```

Do not make every service depend on Authelia before the services themselves have been validated.

## 1.5 DNS rule

During application deployment, `/etc/hosts` is acceptable.

After all applications are reachable and tested, deploy local DNS and remove manual host entries.

## 1.6 Image pinning rule

Never deploy a service from a floating tag (`latest`, `main`, `stable`, or a bare major such as `12`).

Every Quadlet must reference an exact, immutable version tag:

```ini
Image=docker.io/library/caddy:2.11.9
```

Rules:

1. Pin the newest stable patch release of the newest stable major line, as recorded in §55.
2. Scan the image (Trivy and/or Grype) before adopting a new tag; do not pin to a release with known critical/high vulnerabilities that have a fixed successor.
3. Do not pin to a pre-release, nightly, RC, or `-alpine`/`-slim` variant unless the upstream documentation designates it as the supported production variant. The Forgejo `-rootless` variant is a supported production image and is required here because the whole homelab runs rootless Podman.
4. Do not pin by digest alone in this book. Tags are readable; when maximum immutability is required, append the digest (`image:tag@sha256:...`) and record it in the service entry.
5. Updating a pin is a deliberate, reviewed change with a backup and a rollback tag. See §48 and §55.

---

# 2. Hardware and Current State

The existing machine:

```text
Toshiba Satellite P750
Ubuntu Server 26.04.1 LTS
Intel Core i7-2630QM
4 cores / 8 threads
16 GiB RAM
500 GB HDD
hostname: homelab
LAN: 192.168.1.102
router: 192.168.1.1
interface: enp2s0
```

The original plan records storage health concerns. Treat this machine as a learning/lab platform, not the sole storage location for valuable data.

---

# 3. Final Architecture

```text
                         Trusted LAN / Tailscale
                                  |
                                  v
                           +-------------+
                           |    Caddy    |
                           |    :80/443  |
                           +------+------+
                                  |
          +-----------------------+------------------------+
          |                       |                        |
          v                       v                        v
       Forgejo                  CI/CD                  Applications
          |                       |                        |
          +-----------------------+------------------------+
                                  |
                             internal network
                                  |
             +--------------------+-------------------+
             |                    |                   |
          databases            caches             tooling
             |                    |                   |
             +--------------------+-------------------+
                                  |
                   +--------------+--------------+
                   |                             |
              Observability                 Supply Chain
                   |                             |
             Prometheus/Grafana              Syft
             Loki/Alloy                       Grype
             Tempo/OTel                        Trivy
             Uptime Kuma                       Gitleaks
                                              Semgrep
                                              Dependency-Track
                                              GUAC
                                              Cosign
```

Later:

```text
Caddy
  |
Authelia
  |
OIDC / forward-auth
  |
applications
```

and:

```text
clients
  |
local DNS / Tailscale DNS
  |
*.homelab.test
```

---

# 4. Stage 0 — Verify the Host

Run:

```bash
hostnamectl
uname -a
uname -m
nproc
free -h
df -h
ip -br addr
ip route
ethtool <wan-iface> | grep -E "Speed|Duplex|Link detected"
```

Expected important values:

```text
hostname = homelab
architecture = x86_64
LAN = 192.168.1.102
interface = enp2s0
```

Link speed matters here. The NIC is a gigabit Realtek RTL8111, so `ethtool` should
report `Speed: 1000Mb/s` and `Duplex: Full`. A `100Mb/s` result means the cable
or switch port is only using two pairs; image pushes and pulls then run ten times
slower than they should and the link is more prone to dropping. Replace the cable
before blaming software. See §56.

Check time:

```bash
timedatectl status
```

Install baseline packages:

```bash
sudo apt update
sudo apt install -y \
  curl \
  wget \
  git \
  jq \
  ca-certificates \
  gnupg \
  openssl \
  unzip \
  tar \
  gzip \
  rsync \
  sqlite3 \
  smartmontools \
  ufw \
  lsof \
  net-tools \
  dnsutils \
  tree
```

---

# 5. Stage 1 — Host Security Baseline

## 5.1 SSH

Required:

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
```

Validate:

```bash
sudo sshd -t
sudo systemctl restart ssh
sudo systemctl status ssh --no-pager
```

Do not close the current SSH session until a second SSH connection has been verified.

## 5.2 UFW

Baseline:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Allow LAN SSH:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp
```

Allow Caddy:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 80 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 443 proto tcp
```

If Tailscale traffic is explicitly managed through UFW, add the appropriate Tailscale interface rules after verifying the local policy.

Enable:

```bash
sudo ufw enable
sudo ufw status verbose
```

---

# 6. Stage 2 — Podman

Install:

```bash
sudo apt update
sudo apt install -y podman
```

Verify:

```bash
podman --version
podman info
```

Verify cgroup version:

```bash
podman info --format '{{.Host.CgroupsVersion}}'
```

Quadlet requires cgroup v2.

Test rootless operation:

```bash
podman run --rm docker.io/library/alpine:3.24.4 id
```

## 6.1 Enable lingering

For user `ipsix`:

```bash
loginctl enable-linger ipsix
```

Verify:

```bash
loginctl show-user ipsix -p Linger
```

Expected:

```text
Linger=yes
```

## 6.2 Quadlet directory

```bash
mkdir -p ~/.config/containers/systemd
```

Reload:

```bash
systemctl --user daemon-reload
```

Podman/Quadlet reference:

https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html

---

# 7. Stage 3 — Podman Networks

Create the two logical networks:

```bash
podman network create proxy
podman network create internal
```

If they already exist:

```bash
podman network ls
```

Do not recreate working networks unnecessarily.

Inspect:

```bash
podman network inspect proxy
podman network inspect internal
```

Target model:

```text
proxy
  Caddy
  public-facing applications

internal
  databases
  queues
  internal application communication
```

Applications may join both networks when necessary.

---

# 8. Stage 4 — Directory Layout

Create:

```bash
sudo mkdir -p /srv/homelab/data
sudo mkdir -p /srv/homelab/backups
sudo mkdir -p /srv/homelab/projects
```

Application directories:

```bash
sudo mkdir -p \
  /srv/homelab/data/caddy/{data,config} \
  /srv/homelab/data/forgejo \
  /srv/homelab/data/woodpecker \
  /srv/homelab/data/zot/registry \
  /srv/homelab/data/dependency-track \
  /srv/homelab/data/guac \
  /srv/homelab/data/vaultwarden \
  /srv/homelab/data/nextcloud \
  /srv/homelab/data/jellyfin/{config,cache} \
  /srv/homelab/data/immich \
  /srv/homelab/data/paperless \
  /srv/homelab/data/grafana \
  /srv/homelab/data/prometheus \
  /srv/homelab/data/loki \
  /srv/homelab/data/tempo \
  /srv/homelab/data/otel \
  /srv/homelab/data/uptime-kuma \
  /srv/homelab/data/adguard \
  /srv/homelab/data/technitium
```

The Quadlets remain:

```text
~/.config/containers/systemd/
```

---

# 9. Stage 5 — Tailscale

Tailscale is a host-level service, not a Podman application.

Official Linux installation:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

Verify:

```bash
tailscale status
tailscale ip
```

Do not expose SSH to the public Internet merely because Tailscale exists.

Official reference:

https://tailscale.com/docs/install/linux

---

# 10. Stage 6 — Caddy

## 10.1 Caddy directories

```bash
mkdir -p /srv/homelab/data/caddy/{data,config}
```

Create:

```bash
nano /srv/homelab/data/caddy/Caddyfile
```

Initial configuration:

```caddyfile
{
    local_certs
}

homelab.test {
    tls internal
    respond "Homelab is operational"
}

git.homelab.test {
    tls internal
    reverse_proxy forgejo:3000
}
```

Do not add Authelia forward-auth yet. It is added in Stage 34 after Authelia is independently verified; see §38.2 for the reusable snippet.

## 10.2 Caddy Quadlet

File:

```text
~/.config/containers/systemd/caddy.container
```

```ini
[Unit]
Description=Caddy Reverse Proxy
After=network-online.target
Wants=network-online.target

[Container]
Image=docker.io/library/caddy:2.11.9
ContainerName=caddy

PublishPort=80:80
PublishPort=443:443

Network=proxy

Volume=/srv/homelab/data/caddy/Caddyfile:/etc/caddy/Caddyfile:Z,ro
Volume=/srv/homelab/data/caddy/data:/data:Z
Volume=/srv/homelab/data/caddy/config:/config:Z

[Service]
Restart=always
TimeoutStartSec=300

[Install]
WantedBy=default.target
```

Official Caddy container and Caddyfile documentation should be consulted before changing major configuration.

## 10.3 Validate

```bash
podman pull docker.io/library/caddy:2.11.9
```

```bash
systemctl --user daemon-reload
systemctl --user enable --now caddy.service
```

Validate the Caddyfile:

```bash
podman exec caddy caddy validate --config /etc/caddy/Caddyfile
```

Logs:

```bash
journalctl --user -u caddy.service -f
```

---

# 11. Stage 7 — Temporary Hostname Resolution

Until local DNS exists, add to each client:

```text
192.168.1.102 homelab.test
192.168.1.102 git.homelab.test
192.168.1.102 ci.homelab.test
192.168.1.102 registry.homelab.test
192.168.1.102 deps.homelab.test
192.168.1.102 guac.homelab.test
192.168.1.102 grafana.homelab.test
192.168.1.102 prometheus.homelab.test
192.168.1.102 uptime.homelab.test
192.168.1.102 vault.homelab.test
192.168.1.102 media.homelab.test
192.168.1.102 cloud.homelab.test
192.168.1.102 photos.homelab.test
192.168.1.102 docs.homelab.test
```

Do not build the final DNS architecture yet.

---

# 12. Stage 8 — Forgejo

Forgejo is the Git foundation.

Target:

```text
https://git.homelab.test
```

Official Forgejo container documentation:

https://forgejo.org/docs/latest/admin/installation/

## 12.1 Persistent data

```bash
sudo mkdir -p /srv/homelab/data/forgejo
```

The official rootless Forgejo image runs as uid/gid `1000` (`git`) and uses:

```text
/var/lib/gitea          data, repositories, custom/conf/app.ini
/var/lib/gitea/custom   configuration
```

The rootless image does **not** use `/etc/gitea`; do not mount it. The effective config path is `GITEA_APP_INI=/var/lib/gitea/custom/conf/app.ini`.

Because the image runs rootless inside a rootless Podman user namespace, the container uid must map to the host owner of the bind mount:

```ini
UserNS=keep-id:uid=1000,gid=1000
```

Without `keep-id`, container uid 1000 maps to the host subuid range (for example `100000`), the bind mount is not writable, and the container fails with:

```text
chmod: /var/lib/gitea/git: Operation not permitted
/var/lib/gitea/git is not writable
docker setup failed
```

## 12.2 Quadlet

Applied rootless Forgejo deployment:

```ini
[Unit]
Description=Forgejo Git Service
After=network-online.target
Wants=network-online.target

[Container]
Image=codeberg.org/forgejo/forgejo:17.0.1-rootless
ContainerName=forgejo

# Rootless image runs as uid/gid 1000 inside. keep-id aligns that identity
# with host user ipsix (uid 1000) so bind mounts stay writable.
UserNS=keep-id:uid=1000,gid=1000
Environment=USER_UID=1000 USER_GID=1000

Network=proxy
Network=internal

Volume=/srv/homelab/data/forgejo:/var/lib/gitea:Z

# Caddy internal CA (needed later for OIDC TLS trust)
Volume=/srv/homelab/data/forgejo/ca/homelab-root-ca.crt:/usr/local/share/ca-certificates/homelab-root-ca.crt:ro,Z

AddHost=auth.homelab.test:192.168.1.102
AddHost=homelab.test:192.168.1.102

HealthCmd=wget -q --spider http://127.0.0.1:3000/
HealthInterval=30s
HealthTimeout=5s
HealthRetries=3
HealthStartPeriod=30s

[Service]
Restart=always
RestartSec=10
TimeoutStartSec=600

[Install]
WantedBy=default.target
```

Do not publish port 3000 to the host. Caddy reaches Forgejo over the `proxy` network. Publish `2222:22` only if git-over-SSH from the LAN is required.

**Important:** Forgejo publishes versioned images and major upgrades can require manual migration. This book pins `17.0.1-rootless` (latest stable patch at the 2026-11-09 baseline, rootless variant to match the rootless Podman model). Do not track `latest` for a long-lived instance. Forgejo major upgrades must be performed one major version at a time (for example `15.x → 16.x → 17.x`); read the release notes and back up `/var/lib/gitea` before each step.

A clean install starts in installation mode; the first visit to `https://git.homelab.test` shows the setup page. Set the base URL to `https://git.homelab.test/` and keep SQLite unless a managed database is deliberately introduced.

## 12.3 Start

```bash
systemctl --user daemon-reload
systemctl --user enable --now forgejo.service
```

Verify:

```bash
systemctl --user status forgejo.service --no-pager
podman logs --tail 100 forgejo
```

Verify network:

```bash
podman exec forgejo sh -c 'wget -qO- http://127.0.0.1:3000/ || true'
```

## 12.4 Caddy

```caddyfile
git.homelab.test {
    tls internal
    reverse_proxy forgejo:3000
}
```

Reload:

```bash
systemctl --user restart caddy.service
```

Test:

```bash
curl -kI https://git.homelab.test
```

Do not configure SSO yet.

---

# 13. Stage 9 — Zot OCI Registry

**Decision (2026-11-10): deploy Zot as the OCI-native registry.** Forgejo's built-in
package registry and Harbor are both rejected for the first implementation.

Rationale:

```text
OCI Distribution Spec conformant: podman, docker, containerd, kubelet all work
single distroless binary, no external database, no Java, no separate auth service
extensions cover what a homelab registry actually needs:
  ui, search, metrics, scrub, dedupe, garbage collection
Authelia OIDC for humans, htpasswd for machines
Forgejo keeps source control, Zot keeps artifacts
```

Do not deploy Harbor merely because a registry exists in the long-term plan.
Revisit only if replication, projects/quotas, or robot accounts become real needs.

## 13.1 Architecture

```text
podman / docker / CI  --HTTPS-->  Caddy (registry.homelab.test)
                                     |
                                     v
                                  Zot :5000
                                     |-- /v2/*        basic auth (htpasswd)
                                     |-- /zot/auth/*  OIDC login via Authelia
                                     `-- /var/lib/registry  (bind mount)

browser --HTTPS--> Caddy --> Zot UI --> redirect to Authelia --> back to
                                    /zot/auth/callback/oidc
```

The registry is **not** behind Authelia forward-auth. Zot enforces authentication
and authorization itself. See §13.8.

## 13.2 Directory layout

```bash
mkdir -p /srv/homelab/data/zot/registry
```

```text
/srv/homelab/data/zot/
  config.json             640  zot configuration
  htpasswd                640  bcrypt hashes for OCI clients
  oidc-credentials.json   600  Authelia client id + secret
  session-keys.json       600  stable UI session keys
  registry/               750  blob and manifest storage
  .registry_password      600  operator copy of the htpasswd password
```

## 13.3 Authelia OIDC client

Append a second client to the `clients:` list in
`/srv/homelab/data/authelia/config/configuration.yml` (§38). The secret must be a
PBKDF2 digest, generated with Authelia itself:

```bash
ZOT_OIDC_SECRET=$(openssl rand -hex 32)

podman exec authelia authelia crypto hash generate pbkdf2 \
  --variant sha512 --password "$ZOT_OIDC_SECRET" --no-confirm
```

Take only the hash after `Digest: ` and write:

```yaml
      - client_id: 'zot'
        client_name: 'Zot Registry'
        client_secret: '$pbkdf2-sha512$310000$...'
        public: false
        authorization_policy: 'two_factor'
        consent_mode: 'implicit'
        redirect_uris:
          - 'https://registry.homelab.test/zot/auth/callback/oidc'
        scopes:
          - 'openid'
          - 'profile'
          - 'email'
          - 'groups'
        userinfo_signed_response_alg: 'none'
        token_endpoint_auth_method: 'client_secret_basic'
```

`consent_mode: implicit` is deliberate. The registry is a first-party app; MFA is
still enforced by `authorization_policy: two_factor`. Forgejo keeps `explicit`
because it is the identity surface for source control.

Store the plaintext secret where Zot can read it:

```bash
python3 - <<'PY'
import json
json.dump({"clientid": "zot", "clientsecret": "<secret>"},
          open("/srv/homelab/data/zot/oidc-credentials.json", "w"))
PY
chmod 600 /srv/homelab/data/zot/oidc-credentials.json
```

Validate and restart Authelia:

```bash
podman exec authelia authelia validate-config --config /config/configuration.yml
systemctl --user restart authelia.service
```

The callback path is fixed by Zot: `/zot/auth/callback/<provider>`, where the
provider name is the key under `providers` (`oidc` here).

## 13.4 htpasswd credential

OCI clients cannot complete a browser OIDC flow, so they use basic auth. Zot
supports **bcrypt only**.

```bash
ZOT_PASSWORD=$(openssl rand -hex 16)
python3 - "$ZOT_PASSWORD" <<'PY'
import bcrypt, sys
print("ipsix:" + bcrypt.hashpw(sys.argv[1].encode(), bcrypt.gensalt(rounds=12)).decode())
PY
```

Write the single line to `/srv/homelab/data/zot/htpasswd` and `chmod 640`.
Keep the plaintext in `/srv/homelab/data/zot/.registry_password` (600) so CI can
be provisioned later, or delete it once every client has logged in and stored the
credential in its own auth file.

Zot watches the htpasswd file and reloads it without a restart.

## 13.5 Configuration

`/srv/homelab/data/zot/config.json`:

```json
{
  "distSpecVersion": "1.1.1",
  "storage": {
    "rootDirectory": "/var/lib/registry",
    "commit": true,
    "dedupe": true,
    "gc": true,
    "gcDelay": "1h",
    "gcInterval": "24h"
  },
  "http": {
    "address": "0.0.0.0",
    "port": "5000",
    "realm": "zot",
    "externalUrl": "https://registry.homelab.test",
    "compat": ["docker2s2"],
    "auth": {
      "failDelay": 3,
      "sessionKeysFile": "/etc/zot/session-keys.json",
      "htpasswd": {
        "path": "/etc/zot/htpasswd"
      },
      "openid": {
        "providers": {
          "oidc": {
            "credentialsFile": "/etc/zot/oidc-credentials.json",
            "issuer": "https://auth.homelab.test",
            "scopes": ["openid", "profile", "email", "groups"]
          }
        }
      }
    },
    "accessControl": {
      "repositories": {
        "**": {
          "policies": [
            {
              "users": ["ipsix"],
              "actions": ["read", "create", "update", "delete"]
            }
          ]
        }
      },
      "adminPolicy": {
        "users": ["ipsix"],
        "actions": ["read", "create", "update", "delete"]
      },
      "metrics": {
        "users": ["ipsix"]
      }
    }
  },
  "log": {
    "level": "info"
  },
  "extensions": {
    "metrics": {
      "prometheus": {
        "path": "/metrics"
      }
    },
    "search": {
      "enable": true
    },
    "scrub": {
      "enable": true,
      "interval": "24h"
    },
    "ui": {
      "enable": true
    }
  }
}
```

Notes that cost time if missed:

```text
distSpecVersion must be 1.1.1 for v2.1.23; 1.0.1 still loads but warns
extensions.metrics: {} enables the extension but mounts NO route; the
  prometheus.path block is what creates /metrics (otherwise 404)
sessionKeysFile is required, or Zot generates a random cookie key on every
  start and every UI login is invalidated by a restart
no anonymousPolicy and no defaultPolicy: authenticated-only, by design
adminPolicy is separate from repository policies; without it the trust-key
  and pprof routes are unusable
compat: ["docker2s2"] is required only for Docker schema 2 pushes; harmless
  otherwise and avoids surprising failures from docker clients
```

Session keys file:

```bash
python3 - <<'PY'
import json, secrets
json.dump({"hashKey": secrets.token_hex(32), "encryptKey": secrets.token_hex(16)},
          open("/srv/homelab/data/zot/session-keys.json", "w"))
PY
chmod 600 /srv/homelab/data/zot/session-keys.json
```

`encryptKey` must decode to 16, 24, or 32 bytes because it is an AES key. A
32-character hex string is 32 bytes and is what the file above produces.

Validate before starting:

```bash
podman run --rm \
  -v /srv/homelab/data/zot/config.json:/etc/zot/config.json:ro,Z \
  -v /srv/homelab/data/zot/htpasswd:/etc/zot/htpasswd:ro,Z \
  -v /srv/homelab/data/zot/oidc-credentials.json:/etc/zot/oidc-credentials.json:ro,Z \
  -v /srv/homelab/data/zot/session-keys.json:/etc/zot/session-keys.json:ro,Z \
  --entrypoint /usr/local/bin/zot-linux-amd64 \
  ghcr.io/project-zot/zot:v2.1.23 verify /etc/zot/config.json
```

## 13.6 Quadlet

`~/.config/containers/systemd/zot.container`:

```ini
[Unit]
Description=Zot OCI Registry
After=network-online.target
Wants=network-online.target

[Container]
Image=ghcr.io/project-zot/zot:v2.1.23
ContainerName=zot

Network=proxy

# Image ships a nonroot user (65532). keep-id maps host user ipsix (1000)
# onto that uid so bind-mounted storage stays writable without root in the container.
User=65532:65532
UserNS=keep-id:uid=65532,gid=65532

Volume=/srv/homelab/data/zot/config.json:/etc/zot/config.json:ro,Z
Volume=/srv/homelab/data/zot/htpasswd:/etc/zot/htpasswd:ro,Z
Volume=/srv/homelab/data/zot/session-keys.json:/etc/zot/session-keys.json:ro,Z
Volume=/srv/homelab/data/zot/oidc-credentials.json:/etc/zot/oidc-credentials.json:ro,Z
Volume=/srv/homelab/data/zot/registry:/var/lib/registry:Z
# Trust the Caddy internal CA for OIDC discovery against https://auth.homelab.test
Volume=/etc/ssl/certs/ca-certificates.crt:/etc/ssl/certs/ca-certificates.crt:ro

# The image is distroless: no shell, curl or wget, so no in-container HealthCmd.
# Liveness is checked against /v2/ through Caddy instead.

[Service]
Restart=always
RestartSec=10
TimeoutStartSec=300

[Install]
WantedBy=default.target
```

Do not publish port 5000. Caddy reaches Zot over the `proxy` network.

The full image is required. `zot-minimal` has no `ui`, `search`, `metrics`, or
`scrub`, and would silently ignore the `extensions` block.

## 13.7 Caddy vhost

```caddyfile
# Zot OCI registry - owns its own authentication and authorization.
# No forward-auth: OCI clients need a 401 challenge, not a 302 to the Authelia portal.
registry.homelab.test {
	tls internal
	reverse_proxy zot:5000
}
```

Add the hostname to `/etc/hosts` (§11) and reload Caddy:

```bash
systemctl --user reload-or-restart caddy.service
```

## 13.8 Why the registry is not behind forward-auth

`podman`, `docker`, and `containerd` expect a `401` with a `WWW-Authenticate`
challenge and then retry with credentials. `forward_auth` answers `302` to the
Authelia portal instead, which every OCI client treats as an error. Protecting
only `/` and bypassing `/v2/*` does not help either: the UI's own API calls then
run unauthenticated, and anything on the LAN can reach the API directly.

So Zot owns authn/authz, exactly like Forgejo (§39). Authelia still participates
as the OIDC identity provider for the browser UI.

## 13.9 Verification

```bash
# challenge, not redirect
curl -s -o /dev/null -D - https://registry.homelab.test/v2/ | grep -i www-authenticate

# anonymous is denied
curl -s -o /dev/null -w "%{http_code}\n" https://registry.homelab.test/v2/_catalog      # 401

# CLI login, push, pull
printf "%s" "$(cat /srv/homelab/data/zot/.registry_password)" \
  | podman login registry.homelab.test -u ipsix --password-stdin
podman tag docker.io/library/alpine:3.22 registry.homelab.test/ipsix/alpine:smoke
podman push registry.homelab.test/ipsix/alpine:smoke
podman rmi registry.homelab.test/ipsix/alpine:smoke
podman pull registry.homelab.test/ipsix/alpine:smoke

# authenticated catalog
curl -s -u "ipsix:$PW" https://registry.homelab.test/v2/_catalog

# metrics
curl -s -o /dev/null -w "%{http_code}\n" https://registry.homelab.test/metrics          # 401
curl -s -u "ipsix:$PW" https://registry.homelab.test/metrics | head                   # 200

# OIDC login redirect must carry client_id=zot and the callback
curl -s -o /dev/null -D - \
  "https://registry.homelab.test/zot/auth/login?provider=oidc&callback_ui=/" \
  | grep -i '^location'
```

Browser flow, once TOTP is enrolled at `https://auth.homelab.test`:

```text
1. open https://registry.homelab.test
2. UI redirects to Authelia -> password + TOTP
3. back to /zot/auth/callback/oidc -> signed-in UI
4. API keys for CLI clients are created from the UI (v2.1.23+), htpasswd also works
```

## 13.10 CI integration

A pipeline that pushes to Zot needs the registry credential as a Woodpecker
secret, for example `zot_user` / `zot_password`, then:

```bash
podman login registry.homelab.test -u "$ZOT_USER" --password-stdin <<< "$ZOT_PASSWORD"
podman push registry.homelab.test/<namespace>/<image>:<tag>
```

Build steps reach `registry.homelab.test` through Caddy over the `ci` network,
using the host `/etc/hosts` entry. Do not publish the registry port and do not
join Zot to the `ci` network; the Caddy edge is the single entry point.

---

# 14. Stage 10 — CI/CD Decision

The original plan evaluates:

1. Woodpecker CI + Podman socket
2. Forgejo Actions + Forgejo Runner
3. dedicated CI execution environment

**Decision (2026-11-10): Woodpecker CI, Docker backend, rootless Podman socket.**

Rationale:

```text
real per-step containers (Dockerfiles, service containers, arbitrary images)
control plane independent of Forgejo release cycle
rootless Podman contains the blast radius to user ipsix
Forgejo stays the single source of truth for identity and repositories
```

Forgejo Actions + Forgejo Runner remains documented as the alternative in §15.

## 14.1 Architecture

```text
browser -> Caddy (ci.homelab.test)
             |-- /api/hook*, /healthz -> Woodpecker server (bypass Authelia)
             `-- everything else      -> forward_auth Authelia -> Woodpecker server
Woodpecker server --gRPC--> Woodpecker agent
Woodpecker agent  --podman socket--> step containers on the `ci` network
Woodpecker server --HTTPS--> Forgejo API (git.homelab.test)
step containers   --HTTPS--> Forgejo (clone) over the `ci` network
```

Ports are never published. Caddy reaches the server over the `proxy` network; the agent reaches the server over `ci`.

## 14.2 Prerequisites

The Podman socket must be running as the user, not root:

```bash
systemctl --user enable --now podman.socket
ls -l /run/user/1000/podman/podman.sock
```

Create the CI network and directories:

```bash
podman network create ci
mkdir -p /srv/homelab/data/woodpecker/server /srv/homelab/data/woodpecker/agent
```

Generate the two shared secrets and store them as files, never in the Quadlet:

```bash
openssl rand -hex 32 > /srv/homelab/data/woodpecker/agent_secret   # server <-> agent
openssl rand -hex 32 > /srv/homelab/data/woodpecker/grpc_secret    # gRPC JWT signing
chmod 600 /srv/homelab/data/woodpecker/agent_secret /srv/homelab/data/woodpecker/grpc_secret
```

`WOODPECKER_GRPC_SECRET` is optional but without it the server regenerates a random value on every start.

## 14.3 Forgejo OAuth2 application

Woodpecker authenticates users against Forgejo. Create a confidential OAuth2 application as the Forgejo admin:

```bash
TOKEN=$(podman exec -u git forgejo gitea admin user generate-access-token \
  --username BM6 --token-name woodpecker-setup --scopes all --raw)

curl -s -X POST https://git.homelab.test/api/v1/user/applications/oauth2 \
  -H "Authorization: token $TOKEN" -H "Content-Type: application/json" \
  -d '{"name":"Woodpecker CI",
       "redirect_uris":["https://ci.homelab.test/authorize"],
       "confidential_client":true}'
```

The response contains `client_id` and `client_secret`. Store the secret in a file:

```bash
printf "%s" '<client_secret>' > /srv/homelab/data/woodpecker/forgejo_client_secret
chmod 600 /srv/homelab/data/woodpecker/forgejo_client_secret
```

The redirect URI must match `WOODPECKER_HOST` plus `/authorize` exactly.

## 14.4 Server Quadlet

`~/.config/containers/systemd/woodpecker-server.container`:

```ini
[Unit]
Description=Woodpecker CI Server
After=network-online.target
Wants=network-online.target

[Container]
Image=docker.io/woodpeckerci/woodpecker-server:v3.20.1
ContainerName=woodpecker-server

Network=ci
Network=proxy

# Image runs as uid/gid 1000; keep-id aligns it with host user ipsix
UserNS=keep-id:uid=1000,gid=1000

Volume=/srv/homelab/data/woodpecker/server:/var/lib/woodpecker:Z
Volume=/srv/homelab/data/woodpecker/agent_secret:/etc/woodpecker/agent-secret:ro,Z
Volume=/srv/homelab/data/woodpecker/grpc_secret:/etc/woodpecker/grpc-secret:ro,Z
Volume=/srv/homelab/data/woodpecker/forgejo_client_secret:/etc/woodpecker/forgejo-client-secret:ro,Z
Volume=/etc/ssl/certs/ca-certificates.crt:/etc/ssl/certs/ca-certificates.crt:ro

Environment=WOODPECKER_HOST=https://ci.homelab.test
Environment=WOODPECKER_SERVER_ADDR=:8000
Environment=WOODPECKER_GRPC_ADDR=:9000
Environment=WOODPECKER_OPEN=true
Environment=WOODPECKER_ADMIN=BM6
Environment=WOODPECKER_DATABASE_DRIVER=sqlite3
Environment=WOODPECKER_DATABASE_DATASOURCE=/var/lib/woodpecker/woodpecker.sqlite
Environment=WOODPECKER_AGENT_SECRET_FILE=/etc/woodpecker/agent-secret
Environment=WOODPECKER_GRPC_SECRET_FILE=/etc/woodpecker/grpc-secret
Environment=WOODPECKER_FORGEJO=true
Environment=WOODPECKER_FORGEJO_URL=https://git.homelab.test
Environment=WOODPECKER_FORGEJO_CLIENT=<client_id>
Environment=WOODPECKER_FORGEJO_SECRET_FILE=/etc/woodpecker/forgejo-client-secret
Environment=WOODPECKER_DEFAULT_CLONE_PLUGIN=docker.io/woodpeckerci/plugin-git:2.11.0
Environment=WOODPECKER_LOG_LEVEL=info

[Service]
Restart=always
RestartSec=10
TimeoutStartSec=300

[Install]
WantedBy=default.target
```

Notes:

```text
WOODPECKER_OPEN=true lets the Forgejo-authenticated admin log in on first attempt
WOODPECKER_ADMIN is a comma-separated Forgejo login list
the mounted ca-certificates.crt is what lets the server call https://git.homelab.test
WOODPECKER_DEFAULT_CLONE_PLUGIN is pinned; the default value is an unpinned image
```

### Clone plugin must be 2.x

Woodpecker v3.20.1 generates the clone step with only `depth`/`tags` settings and
expects the clone plugin to read `CI_REPO_CLONE_URL`. `plugin-git:2.11.0` does.

Pinning `plugin-git:v1.6.1` silently breaks every pipeline. The 1.x plugin only
reads `PLUGIN_REMOTE`, which v3 no longer sets, so the clone step runs:

```text
+ git remote add origin
+ git fetch --no-tags origin +refs/heads/main:
fatal: no path specified; see 'git help pull' for valid url syntax
exit status 128
```

The repo's `clone_url` in the Woodpecker database is correct; the failure is
purely the plugin/server version mismatch. Never pin a 1.x clone plugin to a 3.x
server.

## 14.5 Agent Quadlet

`~/.config/containers/systemd/woodpecker-agent.container`:

```ini
[Unit]
Description=Woodpecker CI Agent
After=network-online.target woodpecker-server.service
Wants=network-online.target

[Container]
Image=docker.io/woodpeckerci/woodpecker-agent:v3.20.1
ContainerName=woodpecker-agent

Network=ci

# Agent runs as root in the container; under rootless Podman that is host uid 1000,
# which owns the Podman socket.
Volume=/srv/homelab/data/woodpecker/agent:/var/lib/woodpecker:Z
Volume=/srv/homelab/data/woodpecker/agent_secret:/etc/woodpecker/agent-secret:ro,Z
Volume=/run/user/1000/podman/podman.sock:/run/podman/podman.sock
Volume=/etc/ssl/certs/ca-certificates.crt:/etc/ssl/certs/ca-certificates.crt:ro

Environment=WOODPECKER_SERVER=passthrough:///woodpecker-server:9000
Environment=WOODPECKER_AGENT_SECRET_FILE=/etc/woodpecker/agent-secret
Environment=WOODPECKER_AGENT_CONFIG_FILE=/var/lib/woodpecker/agent.conf
Environment=WOODPECKER_BACKEND=docker
Environment=WOODPECKER_BACKEND_DOCKER_HOST=unix:///run/podman/podman.sock
Environment=WOODPECKER_BACKEND_DOCKER_NETWORK=ci
Environment=WOODPECKER_BACKEND_DOCKER_VOLUMES=/etc/ssl/certs:/etc/ssl/certs:ro,/run/user/1000/podman/podman.sock:/run/podman/podman.sock
Environment=WOODPECKER_MAX_WORKFLOWS=2
Environment=WOODPECKER_LOG_LEVEL=info

[Service]
Restart=always
RestartSec=10
TimeoutStartSec=300

[Install]
WantedBy=default.target
```

Notes:

```text
WOODPECKER_AGENT_CONFIG_FILE persists the agent ID; without it every restart
  registers a duplicate agent in the server database
WOODPECKER_BACKEND_DOCKER_VOLUMES mounts the host trust store into every step,
  which is how pipeline containers trust Caddy's internal CA, and mounts the
  rootless Podman socket into every step so a step can run `podman --remote`
  (image build/push) through the same socket the agent uses
the agent data directory must not be mounted over /etc/woodpecker, or Podman
  creates a zero-byte mount-point file next to the real secret
```

### The `passthrough:///` requirement

With a plain `WOODPECKER_SERVER=woodpecker-server:9000`, the agent fails with:

```text
authenticate with server: rpc error: code = DeadlineExceeded
```

The container name resolves correctly (`getent hosts` and `nslookup` against
aardvark-dns both answer), and TCP/HTTP2 to `:9000` works from other containers.
The failure is grpc-go's own DNS resolver, which does not resolve container names
the way libc does. Forcing the passthrough resolver makes gRPC dial the literal
target through the normal Go dialer, which does resolve the name:

```text
WOODPECKER_SERVER=passthrough:///woodpecker-server:9000
```

Do not work around this by pinning a container IP or by disabling TLS.

## 14.6 Caddy vhost

```caddyfile
ci.homelab.test {
	tls internal

	# Forge webhooks and the health endpoint must not require an Authelia session
	@bypass path /api/hook* /healthz
	handle @bypass {
		reverse_proxy woodpecker-server:8000
	}

	handle {
		import authelia
		reverse_proxy woodpecker-server:8000
	}
}
```

Two paths bypass forward-auth and must stay that way:

```text
/api/hook*  Forgejo webhook delivery, carries its own shared secret
/healthz    unauthenticated liveness probe, returns 204
```

The OAuth callback `/authorize` deliberately stays behind forward-auth. The browser
already holds an Authelia session by the time it reaches that redirect.

## 14.7 Forgejo must be able to deliver webhooks

Forgejo resolves `ci.homelab.test` to a private address, which Forgejo blocks by default:

```ini
[webhook]
ALLOWED_HOST_LIST = external,loopback,private
```

Add the address to the Forgejo Quadlet so it does not depend on host DNS:

```ini
AddHost=ci.homelab.test:192.168.1.102
```

## 14.8 Security boundary

The agent holds the rootless Podman socket. Every pipeline step therefore runs as
user `ipsix` and can reach anything that user can reach, including
`/srv/homelab/data/*`.

Mitigations currently in place:

```text
everything is rootless; no rootful Podman or Docker daemon exists
step containers join only the `ci` network
no host directories are mounted into steps except the read-only trust store
the agent is pinned and versions must match the server
```

Do not add privileged plugins, `WOODPECKER_PLUGINS_PRIVILEGED`, or host mounts
without revisiting this section.

## 14.9 Verification

```bash
systemctl --user is-active woodpecker-server.service woodpecker-agent.service
curl -s -o /dev/null -w "%{http_code}\n" https://ci.homelab.test/           # 302 -> Authelia
curl -s -o /dev/null -w "%{http_code}\n" https://ci.homelab.test/healthz    # 204
curl -s -o /dev/null -w "%{http_code}\n" -X POST https://ci.homelab.test/api/hook  # 400, not 302
```

The agent row must show a recent `last_contact`:

```bash
python3 -c "
import sqlite3
con=sqlite3.connect('/srv/homelab/data/woodpecker/server/woodpecker.sqlite')
for r in con.execute('select id,name,backend,platform,last_contact from agents'): print(r)
"
```

Prove the clone path the agent uses (network, DNS, internal CA, credentials):

```bash
podman run --rm --network ci -v /etc/ssl/certs:/etc/ssl/certs:ro \
  docker.io/library/alpine:3.22 sh -c '
    apk add -q --no-cache git
    git clone https://<user>:<token>@git.homelab.test/<owner>/<repo>.git /tmp/r
    wget -qO- https://git.homelab.test/api/healthz'
```

First pipeline, once TOTP is enrolled:

```text
1. open https://ci.homelab.test  -> Authelia password + TOTP (forward-auth)
2. click Login with Forgejo      -> Forgejo OAuth -> Authelia consent -> session
3. activate the repository
4. Run pipeline
```

Activation registers the webhook `https://ci.homelab.test/api/hook` in Forgejo.

---

# 15. Stage 11 — Forgejo Actions Runner

The runner is an execution component and therefore should be isolated from the rest of the homelab.

Do not give it unrestricted host privileges.

Before deploying the runner:

```bash
podman network create ci
```

Create:

```text
/srv/homelab/data/forgejo-runner
```

Runner image (pinned at the 2026-11-09 baseline):

```text
code.forgejo.org/forgejo/runner:13.2.1
```

Do not use the floating `:latest` or bare-major `:13` tag in the Quadlet.

The runner configuration and registration token must come from the Forgejo administrator interface for the installed Forgejo release.

Because runner configuration is release-sensitive, do not invent registration flags. Use the exact command generated by Forgejo's current administration UI/documentation.

The resulting service must have:

```text
persistent configuration
isolated network
limited filesystem access
no unnecessary host mounts
no host SSH keys
no access to /etc
no access to arbitrary secrets
```

---

# 16. Stage 12 — Supply-Chain CLI Toolkit

The supply-chain tools are CI steps, not permanent services. No Quadlet is created
for any of them. Each step pulls a pinned image, runs, and exits.

Implemented toolkit (2026-11-10 baseline, tags verified against the registries):

```text
tool          image                                             role
gitleaks      ghcr.io/gitleaks/gitleaks:v8.30.1                 secret scanning
semgrep       docker.io/semgrep/semgrep:1.184.0                 SAST
osv-scanner   ghcr.io/google/osv-scanner:v2.7.1                 dependency CVEs
syft          docker.io/anchore/syft:v1.57.1                    SBOM
trivy         docker.io/aquasec/trivy:0.76.2                    image CVEs
oras          ghcr.io/oras-project/oras:v1.3.6                 OCI artifact attach/discover
cosign        ghcr.io/sigstore/cosign/cosign:v3.1.4            signing
conftest      docker.io/openpolicyagent/conftest:v0.71.1       policy gate (§24)
podman        quay.io/podman/stable:v5.7.1                     build/push
```

Grype and OpenSSF Scorecard are deliberately not in the pipeline yet. Trivy plus
OSV already cover image and dependency CVEs; adding Grype would duplicate Trivy
without a distinct data source. Scorecard is an external-repo reputation tool and
has no useful target in a private homelab.

## 16.1 Two image-shape rules

Woodpecker executes a step with `commands:` by generating a POSIX script and
running it through `/bin/sh`. Two consequences:

```text
1. distroless images (no /bin/sh) cannot use commands:
     syft, cosign
   Their arguments must be placed directly in `entrypoint:`.
2. the tool binary must be on PATH for commands steps:
     osv-scanner lives at /osv-scanner, so call /osv-scanner explicitly
     trivy, oras, gitleaks, semgrep are on PATH
```

`syft` and `cosign` are run as entrypoint steps:

```yaml
entrypoint:
  - /syft
  - scan
  - registry:registry.homelab.test/ipsix/supply-chain-demo:${CI_COMMIT_SHA}
  - -o
  - spdx-json=sbom.spdx.json
```

The whole pipeline YAML is run through `envsubst` before parsing, so
`${CI_COMMIT_SHA}` is substituted at compile time. Secrets are not in the
substitution environment; inside `commands:` use `$${VAR}` so the shell expands
it at runtime instead.

## 16.2 Implemented pipeline

Repository: `BM6/supply-chain-demo` (Forgejo id 3).

`.woodpecker.yml`:

```yaml
when:
  - event: [push, tag, manual]

steps:
  - name: secret-scan
    image: ghcr.io/gitleaks/gitleaks:v8.30.1
    commands:
      - gitleaks detect --source . --no-git --redact --verbose --exit-code 1

  - name: sast
    image: docker.io/semgrep/semgrep:1.184.0
    depends_on: [secret-scan]
    commands:
      - semgrep scan --config p/default --metrics=off --error --sarif --output semgrep.sarif .

  - name: dependencies
    image: ghcr.io/google/osv-scanner:v2.7.1
    depends_on: [sast]
    commands:
      # the binary is /osv-scanner and is not on PATH
      - /osv-scanner scan source --recursive --format table .

  - name: build
    image: quay.io/podman/stable:v5.7.1
    depends_on: [dependencies]
    environment:
      CONTAINER_HOST: unix:///run/podman/podman.sock
      ZOT_USER:
        from_secret: zot_user
      ZOT_PASSWORD:
        from_secret: zot_password
    commands:
      - podman --remote build --tag "registry.homelab.test/ipsix/supply-chain-demo:$${CI_COMMIT_SHA}" .
      - podman --remote push --creds "$${ZOT_USER}:$${ZOT_PASSWORD}" "registry.homelab.test/ipsix/supply-chain-demo:$${CI_COMMIT_SHA}"
      # cosign (distroless, non-root) reads registry auth from DOCKER_CONFIG.
      # Written after the build so credentials never enter the build context.
      - mkdir -p .docker
      - printf '{"auths":{"registry.homelab.test":{"auth":"%s"}}}' "$(printf '%s:%s' "$${ZOT_USER}" "$${ZOT_PASSWORD}" | base64 -w0)" > .docker/config.json

  - name: sbom
    image: docker.io/anchore/syft:v1.57.1
    depends_on: [build]
    environment:
      SYFT_REGISTRY_AUTH_USERNAME:
        from_secret: zot_user
      SYFT_REGISTRY_AUTH_PASSWORD:
        from_secret: zot_password
    # distroless image (no /bin/sh); arguments are passed via entrypoint
    entrypoint:
      - /syft
      - scan
      - registry:registry.homelab.test/ipsix/supply-chain-demo:${CI_COMMIT_SHA}
      - -o
      - spdx-json=sbom.spdx.json

  - name: vulnerability-scan
    image: docker.io/aquasec/trivy:0.76.2
    depends_on: [build]
    environment:
      TRIVY_USERNAME:
        from_secret: zot_user
      TRIVY_PASSWORD:
        from_secret: zot_password
    commands:
      # full report kept as an artifact; only unfixed CRITICAL findings gate
      - trivy image --quiet --format json --output trivy.json "registry.homelab.test/ipsix/supply-chain-demo:$${CI_COMMIT_SHA}"
      - trivy image --quiet --severity CRITICAL --ignore-unfixed --exit-code 1 "registry.homelab.test/ipsix/supply-chain-demo:$${CI_COMMIT_SHA}"

  - name: publish-sbom
    image: ghcr.io/oras-project/oras:v1.3.6
    depends_on: [sbom]
    environment:
      ZOT_USER:
        from_secret: zot_user
      ZOT_PASSWORD:
        from_secret: zot_password
    commands:
      # attach, not push: this makes the SBOM an OCI 1.1 referrer of the image
      # digest, so `oras discover` finds it and the policy step can require it
      - oras attach --artifact-type application/spdx+json -u "$${ZOT_USER}" -p "$${ZOT_PASSWORD}" "registry.homelab.test/ipsix/supply-chain-demo:$${CI_COMMIT_SHA}" sbom.spdx.json

  - name: sign
    image: ghcr.io/sigstore/cosign/cosign:v3.1.4
    depends_on: [build, publish-sbom]
    environment:
      COSIGN_PASSWORD:
        from_secret: cosign_password
      COSIGN_KEY:
        from_secret: cosign_key
      DOCKER_CONFIG: .docker
    # distroless image (no /bin/sh); arguments are passed via entrypoint
    entrypoint:
      - /ko-app/cosign
      - sign
      - --yes
      - --key
      - env://COSIGN_KEY
      - --use-signing-config=false
      - --tlog-upload=false
      - registry.homelab.test/ipsix/supply-chain-demo:${CI_COMMIT_SHA}

  - name: verify
    image: ghcr.io/sigstore/cosign/cosign:v3.1.4
    depends_on: [sign]
    environment:
      DOCKER_CONFIG: .docker
    entrypoint:
      - /ko-app/cosign
      - verify
      - --key
      - cosign.pub
      - --insecure-ignore-tlog
      - registry.homelab.test/ipsix/supply-chain-demo:${CI_COMMIT_SHA}

  - name: policy-data
    image: ghcr.io/oras-project/oras:v1.3.6
    depends_on: [verify]
    environment:
      DOCKER_CONFIG: .docker
    commands:
      # one query answers both "is it signed" and "does it have an SBOM"
      - oras discover --format json "registry.homelab.test/ipsix/supply-chain-demo:$${CI_COMMIT_SHA}" > referrers.json

  - name: policy
    image: docker.io/openpolicyagent/conftest:v0.71.1
    depends_on: [policy-data]
    commands:
      # every rule is evaluated in its own conftest run so a failure names the
      # concern; see policy/check.sh
      - sh policy/check.sh
```

## 16.3 Repository secrets

Four repo secrets, created through the Woodpecker API (events push/tag/manual,
no image filter):

```text
zot_user          registry username (ipsix)
zot_password      Zot password
cosign_key        cosign encrypted private key (PEM)
cosign_password   passphrase for cosign_key
```

The private key is never committed. `cosign.key` is gitignored; `cosign.pub` is
committed so the verify step can read it from the workspace.

## 16.4 Why the build writes a Docker config

Cosign's `--registry-username`/`--registry-password` are plain strings and do not
support `env://`. The image is distroless, so a shell cannot read a secret into the
flag. Instead the build step writes a Docker auth file into the workspace:

```text
.docker/config.json  {"auths":{"registry.homelab.test":{"auth":"<base64 user:pass>"}}}
```

and the cosign steps set `DOCKER_CONFIG=.docker`. Cosign's default keychain then
authenticates without any registry flags. The file is written after `podman push`,
so credentials never enter the build context, and `.docker/` is gitignored.

Signing is by tag, not by local digest. Cosign resolves the tag to the manifest
digest stored by the registry, which is what it signs and what verify checks. The
local Podman digest differs because Podman rewrites the manifest on push.

---

# 17. Stage 13 — SBOM

Implemented with Syft as the `sbom` step.

```text
clone -> build -> podman push :<sha>
                        |
                      syft scan registry:<repo>:<sha>
                        |
                  spdx-json -> sbom.spdx.json
                        |
                  oras attach --artifact-type application/spdx+json <repo>:<sha>
```

The SBOM is generated from the pushed image, not the local build, so it describes
exactly what the registry serves.

It is **attached** to the image rather than pushed as a separate tag. `oras
attach` creates an OCI 1.1 referrer whose subject is the image manifest digest,
so the SBOM is discoverable from the image itself:

```bash
oras discover --format json registry.homelab.test/ipsix/supply-chain-demo:<sha>
```

```json
{
  "digest": "sha256:7a2b07f317925f5b59a8be0de309247982b0ca4ef40b5458497bc4498ec32446",
  "referrers": [
    {
      "artifactType": "application/vnd.dev.sigstore.bundle.v0.3+json",
      "digest": "sha256:2d8240af651eaa3062bc3c613eb804f76353b3540cef9f6fbebbdcc2c18559c3",
      "size": 1015
    },
    {
      "artifactType": "application/spdx+json",
      "digest": "sha256:3dd316fae47e8ec50347f3287ea5ae3ddaeea52ae5b462682f75d31b4da2ec73",
      "size": 748
    }
  ]
}
```

This is why the policy step (§24) can ask one question — "what referrers does
this digest have?" — and answer both "is it signed" and "does it have an SBOM".

An earlier revision pushed the SBOM to a `sbom-<sha>` tag. That worked, but a tag
is not a relationship: nothing links it to the image, and a policy engine has to
be told the naming convention. The referrer model makes the link explicit and
registry-native.

Verification:

```bash
curl -s -u "$ZOT_USER:$ZOT_PASSWORD" \
  -H 'Accept: application/vnd.oci.image.index.v1+json' \
  "https://registry.homelab.test/v2/ipsix/supply-chain-demo/referrers/sha256:<image-digest>"
```

CycloneDX can be added later with `-o cyclonedx-json`; SPDX is the current format.

---

# 18. Stage 14 — Vulnerability Scanning

Implemented with two scanners:

```text
trivy image   OS packages and language libraries in the built image
osv-scanner   dependency vulnerabilities in the source tree
```

Policy (deliberate, based on the measured baseline):

```text
HIGH      report only; do not gate
CRITICAL  gate only when a fix exists (--ignore-unfixed --exit-code 1)
```

The slim Python base carries a large, mostly unfixed HIGH count; gating on it
would make the pipeline permanently red for reasons outside the application. The
gate is therefore narrow and honest.

The base image's three CRITICAL `perl-base` findings have published Debian fixes.
The Dockerfile pulls `perl-base` forward, which brings CRITICAL to zero so the
gate is meaningful rather than cosmetic. The full report is written to
`trivy.json`; wire it to an artifact store when one exists.

Grype is intentionally not deployed; it duplicates Trivy's package data without a
distinct signal.

---

# 19. Stage 15 — Secret Scanning

Implemented with Gitleaks:

```bash
gitleaks detect --source . --no-git --redact --verbose --exit-code 1
```

`--no-git` scans the working tree, which is what the CI clone provides. `--redact`
keeps findings out of logs. The step fails the pipeline on any finding.

The signing key is delivered as a Woodpecker secret and is gitignored. Never commit
passwords, API keys, client secrets, signing keys, or database credentials.

---

# 20. Stage 16 — SAST

Implemented with Semgrep using the community default ruleset:

```bash
semgrep scan --config p/default --metrics=off --error --sarif --output semgrep.sarif .
```

`--metrics=off` prevents telemetry from a private repo. `--error` makes findings
blocking. SARIF is produced for a future code-scanning view.

The first real run found Flask's development server binding `0.0.0.0`. The fix was
to serve with Gunicorn, not to suppress the rule. CodeQL is not deployed.

---

# 21. Stage 17 — Dependency-Track

Not deployed yet. Dependency-Track is a persistent application and is more
resource-intensive than a CLI scanner. It becomes worthwhile once SBOMs are
accumulated over time and a continuous component inventory is wanted.

Official reference:

https://docs.dependencytrack.org/getting-started/deploy-docker/

Target:

```text
https://deps.homelab.test
```

Architecture:

```text
Dependency-Track frontend/API
          |
       PostgreSQL
```

Pinned application images at the 2026-11-09 baseline:

```text
docker.io/dependencytrack/apiserver:5.2.1
docker.io/dependencytrack/frontend:5.2.1
```

Pin PostgreSQL to the major version the selected Dependency-Track release documents
as supported; do not assume the newest PostgreSQL major is compatible. Never use
`latest` for either Dependency-Track container.

### Important Quadlet rule

Do not fabricate a single-container Quadlet for the full production
Dependency-Track stack.

Instead:

1. obtain the current official deployment definition
2. identify every required container
3. translate each container into a separate Quadlet
4. place PostgreSQL on `internal`
5. place Dependency-Track application on `proxy` + `internal`
6. expose only through Caddy

This is deliberate: the upstream deployment has multiple components and its
database/resource requirements change between releases.

Minimum current resource guidance from upstream:

```text
API minimum: 2 GB RAM
API recommended: 8 GB RAM
API minimum CPU: 2 cores
API recommended CPU: 4 cores
```

On this 16 GB / 4-core host, resource budgeting matters.

---

# 22. Stage 18 — GUAC

Not deployed yet. GUAC provides software supply-chain graph/query functionality
over the SBOMs produced by the pipeline.

Official persistent PostgreSQL deployment:

```text
GUAC
  |
PostgreSQL
```

Official documentation uses a multi-container Compose deployment.

Official reference:

https://docs.guac.sh/guac/setup-postgres/

Target:

```text
https://guac.homelab.test
```

Pinned GUAC image at the 2026-11-09 baseline:

```text
ghcr.io/guacsec/guac:v0.8.4
```

Pin the PostgreSQL image to the major version used by the matching GUAC release
Compose file.

Do not invent a one-container Quadlet.

Use the current upstream `guac-postgres-compose.yaml` as the deployment
specification, then translate its containers into Quadlet units if maintaining the
pure-Quadlet standard.

Required components and ports must be taken from the release's current Compose
definition.

---

# 23. Stage 19 — Signing and Provenance

Implemented with Cosign v3 and a local keypair.

```text
cosign generate-key-pair
  -> cosign.key (encrypted, Woodpecker secret)
  -> cosign.pub (committed)
```

Cosign v3 specifics that matter here:

```text
--use-signing-config=false   do not load the public Sigstore signing config
--tlog-upload=false          no Rekor upload; this is an offline homelab
--key env://COSIGN_KEY       read the private key from the secret env var
--insecure-ignore-tlog       verify without a transparency log
DOCKER_CONFIG=.docker        registry auth from the workspace auth file
```

The signature is stored in Zot as an OCI referrer with
`artifactType application/vnd.dev.sigstore.bundle.v0.3+json`. The `verify` step
runs in the same pipeline, so a broken signature fails the build immediately.

## 23.1 Where the signing key lives

The private key exists in exactly two places, and never in Git:

```text
/srv/homelab/data/signing/cosign.key        0600, dir 0700
/srv/homelab/data/signing/cosign.password   0600
/srv/homelab/data/signing/cosign.pub        0644 (same file is committed in the repo)
Woodpecker repo secret cosign_key / cosign_password
```

The on-disk copy is the recovery source when the secret has to be re-created or
the CI database is lost. Losing both the secret and this directory means every
existing signature can no longer be reproduced by a new build; the public key is
still committed, so old signatures remain verifiable, but re-signing requires a
new keypair.

Reading the key from the container requires root inside the user namespace,
because the image runs as uid 65532 and the file is `0600`:

```bash
podman run --rm --user 0 \
  -v /srv/homelab/data/signing:/k:ro \
  -e COSIGN_PASSWORD \
  --entrypoint /ko-app/cosign ghcr.io/sigstore/cosign/cosign:v3.1.4 \
  public-key --key /k/cosign.key
```

That command must print exactly the contents of `cosign.pub`. It is the fastest
way to confirm the stored secret and the on-disk key are still the same pair.

Provenance and SLSA attestations are not implemented. They need a build platform
that emits attestations; adding `cosign attest` without a trusted builder would be
theater. Revisit with a dedicated signing/KMS solution.

Do not store long-lived signing private keys in the repository.

---


# 24. Stage 20 — Policy

Policy only makes sense once there is metadata to judge. That now exists:
signature, SBOM, vulnerability report. This stage turns those facts into gates.

Implemented with **Conftest** (OPA + Rego). No policy engine runs as a service:
`conftest` is a CLI step in the pipeline and a CLI check on the host, so the
cost is one container per run rather than a resident API server.

Kyverno is not deployed. It is a Kubernetes admission controller; there is no
Kubernetes here, so it has nothing to admit.

## 24.1 Where policy runs

```text
CI (supply-chain-demo)                host
  Dockerfile pinning                    live Quadlets pinning
  .woodpecker.yml pinning               ~/bin/check-pins.sh
  signature present
  SBOM present
  SBOM content sane
  vulnerability thresholds
```

The two pinning checks use the **same Rego file** (`policy/pinning.rego`). Only
the parser and the input differ: `--parser dockerfile` for the Dockerfile,
`--parser yaml` for the CI config, `--parser ini` for the Quadlets.

## 24.2 The rules

`policy/pinning.rego` — the mechanical form of §55:

```text
every image has a tag
no floating tag (latest, main, stable, nightly, edge, dev, rolling, current)
tag is an exact version: major.minor[.patch][-variant], optional v prefix
Dockerfile FROM images must be on the approved list in policy/pins.json
multi-stage aliases and `scratch` are not treated as images
```

`policy/referrers.rego` — first two policies from the original plan:

```text
reject unsigned artifact   no sigstore bundle referrer        -> deny
reject missing SBOM        no application/spdx+json referrer  -> deny
duplicate referrers                                           -> warn
```

`policy/sbom.rego`:

```text
SBOM has name and documentNamespace
SBOM lists at least one package
every package has a name and an SPDXID
fewer than 10 packages                                        -> warn
```

`policy/vuln.rego` — mirrors §18:

```text
CRITICAL with a published fix   -> deny
HIGH with a published fix       -> warn
CRITICAL with no fix            -> report only
```

## 24.3 Why duplicates warn instead of failing

`oras attach` stamps `org.opencontainers.image.created` on the artifact
manifest, so every attach produces a distinct referrer digest. Rebuilding a
commit whose image content did not change (a CI-only change) therefore adds a
second SBOM and a second signature to the *same* image digest.

That is untidy, not unsafe. Making it a `deny` would turn a green pipeline red
for a benign reason, so it is a warning. Prune stale referrers with:

```bash
oras manifest delete registry.homelab.test/ipsix/supply-chain-demo@<referrer-digest>
```

## 24.4 Pipeline steps

```yaml
  - name: policy-data
    image: ghcr.io/oras-project/oras:v1.3.6
    depends_on: [verify]
    environment:
      DOCKER_CONFIG: .docker
    commands:
      # one query answers both "is it signed" and "does it have an SBOM"
      - oras discover --format json "registry.homelab.test/ipsix/supply-chain-demo:$${CI_COMMIT_SHA}" > referrers.json

  - name: policy
    image: docker.io/openpolicyagent/conftest:v0.71.1
    depends_on: [policy-data]
    commands:
      # every rule is evaluated in its own conftest run so a failure names the
      # concern; see policy/check.sh
      - sh policy/check.sh
```

`policy-data` reduces the signature and SBOM question to one query: the OCI 1.1
referrers of the image digest. `policy/check.sh` then runs each ruleset in its
own `conftest test`, so a failure names the concern instead of printing one
undifferentiated blob.

## 24.5 Parser gotchas

```text
conftest has no quadlet parser and infers "container" from the filename -> fails
  always pass --parser ini for *.container
the dockerfile parser returns an array of instructions, not an object
  FROM is  {Cmd: "from", Value: [image, "AS", name]}
yaml/json are detected by extension; .woodpecker.yml is fine
```

## 24.6 Host check

`~/bin/check-pins.sh` runs the pinning rules against the live units in both
Quadlet directories — rootless user units and the rootful system units:

```bash
~/bin/check-pins.sh
# == rootless Quadlets: /home/ipsix/.config/containers/systemd
# 45 tests, 45 passed, 0 warnings, 0 failures, 0 exceptions
# == rootful Quadlets: /etc/containers/systemd
# 5 tests, 5 passed, 0 warnings, 0 failures, 0 exceptions
```

It exits non-zero on any violation, so it can be wired into a timer or a
pre-change hook later. The count tracks the number of live Quadlets and grows as
services are added; it is now 50 tests over ten units, and was 30 when the gate
covered six. The policy files it reads are a snapshot of the repo:

```text
/srv/homelab/data/policy/pinning.rego
/srv/homelab/data/policy/pins.json
```

Refresh them after editing the rules:

```bash
cp policy/pinning.rego policy/pins.json /srv/homelab/data/policy/
```

Run it after any Quadlet edit, and as part of the monthly pin review in §55.4.

## 24.7 Not implemented

```text
reject missing provenance   no provenance is generated yet (§23)
admission-time enforcement  needs Kubernetes; Kyverno has no target here
image-signature policy at pull time
  Podman has no admission controller. Verification stays a CI gate plus a
  manual `cosign verify` before deploying an image.
```

---

# 25. Stage 21 — Netdata

## 25.1 Decision

The earlier revision of this book prescribed Prometheus + Grafana + node_exporter
+ blackbox_exporter for metrics. That is four more containers and a time-series
database to answer a question Netdata answers with one. The measured constraints
on this host decided it:

```text
15 GiB RAM, 13 GiB available      RAM is not the constraint
8 threads @ 2.0 GHz (i7-2630QM)   CPU headroom is real but small
370 GB free on ST500LM021         a 2.5" spinning HDD — the actual constraint
```

Every candidate was tested against the live host rather than assumed:

| Option | Containers | Storage | Fits this host |
|---|---|---|---|
| **Netdata** `v2.12.3` | 1 | own dbengine (sequential writes) | yes, verified rootless |
| **OpenObserve** `v1.1.2` | 1 | Parquet (columnar, compressed) | yes, acceptable on HDD |
| SigNoz `v0.149.0` | 5–6 | ClickHouse | no: 4 GB minimum, random IO + merges on a platter |
| Coroot `0.28.0` | 4 | ClickHouse | no: needs eBPF, blocked by the kernel settings below |

Coroot is not a matter of taste. It requires a privileged node agent that can
write tracefs, and this host has:

```text
/proc/sys/kernel/unprivileged_bpf_disabled = 2      eBPF cannot be loaded rootless
/sys/kernel/tracing                          not writable by the user
```

Running it would require a root systemd unit, which breaks the rootless-Quadlet
rule the whole build is founded on. It is recorded here as rejected, not pending.

Netdata was chosen because it is the only candidate that collects, stores and
displays in a single container, and because the things that have actually bitten
this host are host-level: a drive with thermal history (SMART attribute 190
peaked at 49 °C), a NIC negotiating 100 Mb/s, and disk IO on a laptop HDD.

## 25.2 Directories and configuration

Create:

```text
/srv/homelab/data/netdata/config
/srv/homelab/data/netdata/lib
/srv/homelab/data/netdata/cache
```

Create `/srv/homelab/data/netdata/config/netdata.conf`:

```ini
[global]
    hostname = homelab
    update every = 1

[db]
    mode = dbengine
    # 7 days of per-second data. dbengine compresses samples.
    retention = 604800
    dbengine page cache size = 64MiB
    dbengine multihost disk space = 2048

[plugins]
    apps = no
    slabinfo = no
    tc = no

[web]
    bind to = *
    allow connections from = *
    allow dashboard from = *

[health]
    enabled = yes
```

The three disabled plugins are disabled because they cannot work rootless, not
to save memory. See §25.6.

Retention is set explicitly. Netdata's default retention is short, and a monitor
that forgets last week is not a monitor.

## 25.3 Quadlet

`~/.config/containers/systemd/netdata.container`:

```ini
[Unit]
Description=Netdata Host Monitoring
After=network-online.target
Wants=network-online.target

[Container]
Image=docker.io/netdata/netdata:v2.12.3
ContainerName=netdata

# Only the proxy network: the UI is reached from Caddy by name and is never
# published on the host. TLS and Authelia forward-auth sit in front of it.
Network=proxy

# Host PID and cgroup namespaces so the collectors see the host rather than
# the container. Verified working rootless with podman 5.7 on this kernel.
PodmanArgs=--pid=host --cgroupns=host

# Host data, read-only. /host/root is required for per-mount disk usage charts;
# /host/proc and /host/sys supply CPU, memory, network, disk IO and sensors.
Volume=/proc:/host/proc:ro
Volume=/sys:/host/sys:ro
Volume=/:/host/root:ro
Volume=/etc/os-release:/host/etc/os-release:ro
Volume=/etc/passwd:/host/etc/passwd:ro
Volume=/etc/group:/host/etc/group:ro
Volume=/etc/localtime:/etc/localtime:ro

Volume=/srv/homelab/data/netdata/config:/etc/netdata:Z
Volume=/srv/homelab/data/netdata/lib:/var/lib/netdata:Z
Volume=/srv/homelab/data/netdata/cache:/var/cache/netdata:Z

Environment=DO_NOT_TRACK=1

HealthCmd=curl -sf http://127.0.0.1:19999/api/v1/info
HealthInterval=30s
HealthTimeout=5s
HealthRetries=3
HealthStartPeriod=60s

[Service]
Restart=always
RestartSec=10
TimeoutStartSec=300

[Install]
WantedBy=default.target
```

Start:

```bash
systemctl --user daemon-reload
systemctl --user start netdata.service
```

`systemctl --user enable` fails on generated Quadlet units; boot start is handled
by the Quadlet generator, and lingering is already enabled.

## 25.4 Edge

Append to `/srv/homelab/data/caddy/Caddyfile`:

```caddyfile
# Netdata host monitoring - web UI behind Authelia, never published on the host.
netdata.homelab.test {
	tls internal
	log access
	import authelia
	reverse_proxy netdata:19999
}
```

Add the hosts entry:

```text
192.168.1.102 netdata.homelab.test
```

Reload:

```bash
podman exec caddy caddy validate --config /etc/caddy/Caddyfile
podman exec caddy caddy reload --config /etc/caddy/Caddyfile
```

Netdata's own web server has no authentication. It is safe only because it is
never published on the host and because Authelia enforces two-factor before the
request reaches port 19999.

`log access` refers to the named logger defined in §27.1. Until that block
exists, Caddy creates the logger with its default output, so access lines go to
the container log (journald). The line is present from the first vhost so the
Caddyfile does not need editing twice.

## 25.5 Verification

```bash
podman healthcheck run netdata
podman run --rm --network proxy docker.io/curlimages/curl:8.16.0 \
  -s http://netdata:19999/api/v1/charts
curl -sk -o /dev/null -w '%{http_code} %{redirect_url}\n' https://netdata.homelab.test/
```

The last command must return `302` and a redirect to
`https://auth.homelab.test/?rd=...`.

`curl` sends no cookies, so this check always exercises the unauthenticated path.
A `200` from a *browser* is not proof that forward-auth is missing: if the browser
holds a live `authelia_session` cookie (domain `.homelab.test`), Authelia answers
`200` and Caddy proxies the request. That is SSO passthrough working as intended.
Only a cookie-less request can distinguish the two cases.

`/api/v1/info` does not expose a `hostname` key in this release. Use
`/api/v1/charts` to confirm which collectors loaded. A healthy deployment on this
host reports roughly 700 charts, including:

```text
system.cpu, system.ram, system.io_*
net.enp2s0, net.wlp3s0, net.tailscale0
disk.sda, disk_space./
sensors.temperature_coretemp-isa-0000_temp1_Package_id_0_input
```

## 25.6 Rootless limits, measured

These are not configuration mistakes. They are what a rootless container can see
on this kernel, and the book records them so nobody hunts them later:

```text
apps.plugin        errno=13 reading /proc/<pid>/io of other users' processes
                   -> per-process attribution unavailable; disabled
cgroup charts      none appear even with --cgroupns=host and cgroup delegation
                   -> per-container CPU/IO is NOT provided by Netdata here
systemd-journal    needs host journal access
                   -> no journal browsing from the dashboard
slabinfo, tc       disabled rather than left logging permission errors
```

The practical consequence: **Netdata here is a host monitor, not a container
monitor.** Container-level resource use must come from `podman stats` or from
the metrics endpoints in §28. Do not describe this deployment as per-container
monitoring.

What it does provide, and what the host needs, is complete: CPU, memory, pressure
stalls, per-disk IO, filesystem usage, NIC throughput and link state, and hwmon
temperatures with the kernel's own thresholds.

---

# 26. Stage 22 — OpenObserve

## 26.1 Decision

OpenObserve is a single Rust binary that ingests logs, metrics and traces and
stores them as compressed Parquet. There is no JVM, no ClickHouse, no separate
metadata database, and no shard cluster. On a 2.5" spinning HDD that write
pattern is the difference between usable and not.

It does not collect anything by itself. That is deliberate: collection is Alloy's
job (§27), and separating them means the backend can be replaced without
rewiring the collectors.

The one real gap is authentication. **OIDC, SAML and RBAC are Enterprise-only in
the OSS build.** This build already has Authelia forward-auth, so the gap is
closed at the edge: Authelia enforces two-factor first, then OpenObserve asks for
its own login. That is two logins, and it is the honest cost of using the OSS
build. Record it rather than pretend otherwise.

What this looks like in practice, because it reads like a bypass and is not one:

```text
no authelia_session cookie   -> 302 to https://auth.homelab.test/?rd=...
live authelia_session cookie -> 200, Caddy proxies to OpenObserve
                                -> OpenObserve's own /web/login (no OO session)
                                -> OpenObserve UI (valid OO session)
```

The Authelia session lives 12h with a 1h inactivity window and is scoped to
`.homelab.test`, so logging in for *any* protected vhost also satisfies the edge
check for `observe.homelab.test` for as long as that session stays active.
Clicking the OpenObserve link after signing into Netdata therefore skips the
Authelia prompt entirely; you get OpenObserve's own login, or its UI directly if
an OpenObserve session is also still valid. That is single sign-on at the edge,
not an unprotected vhost.

To see the gate, use a private window, clear cookies for `homelab.test`, or send
a cookie-less request:

```bash
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' https://observe.homelab.test/
```

Successful forward-auth decisions are not logged at `level: info`; only denials
and redirects are. An empty `forward-auth` grep in the Authelia log while the UI
loads is expected, and is not evidence that the check was skipped. The reliable
audit trail is the `authentication_logs` table (a `1FA` row followed by a `TOTP`
row means a session was minted) plus the Caddy access log.

## 26.2 Directories and credentials

Create:

```text
/srv/homelab/data/openobserve
```

OpenObserve enforces a password policy on the root user and **panics at startup**
if it is not met:

```text
8-128 characters, at least one lowercase, one uppercase, one digit,
and one special character
```

A 32-character hex secret fails this. Generate one that satisfies it:

```bash
OOPASS="$(openssl rand -hex 10)Aa1!"
```

Store credentials in a `0600` environment file, never inline in the unit.
`Environment=` values appear in the generated `podman run` command line and are
therefore copied into journald:

```bash
cat > /srv/homelab/data/openobserve/openobserve.env <<EOF
ZO_ROOT_USER_EMAIL=admin@homelab.test
ZO_ROOT_USER_PASSWORD=${OOPASS}
EOF
chmod 600 /srv/homelab/data/openobserve/openobserve.env
```

## 26.3 Quadlet

`~/.config/containers/systemd/openobserve.container`:

```ini
[Unit]
Description=OpenObserve Observability Backend
After=network-online.target
Wants=network-online.target

[Container]
Image=public.ecr.aws/zinclabs/openobserve:v1.1.2
ContainerName=openobserve

# Only the proxy network: the UI is reached through Caddy by name and is never
# published on the host. Authelia forward-auth covers the missing OSS SSO.
Network=proxy

Volume=/srv/homelab/data/openobserve:/data:Z

# Credentials live in a 0600 file so they never appear in the generated
# podman command line or in journald.
EnvironmentFile=/srv/homelab/data/openobserve/openobserve.env

# Single node, local disk storage. Retention is capped at 7 days because /data
# lives on a 2.5" spinning HDD shared with everything else.
Environment=ZO_DATA_DIR=/data
Environment=ZO_HTTP_PORT=5080
Environment=ZO_LOCAL_MODE=true
Environment=ZO_TELEMETRY=false
Environment=ZO_COMPACT_DATA_RETENTION_DAYS=7
# Accept Prometheus remote-write as well as OTLP, so either an Alloy exporter or
# a Prometheus server can push later without reconfiguring this unit.
Environment=ZO_PROMETHEUS_ENABLED=true

# The image is distroless: no shell, no curl. Liveness is checked through Caddy.

[Service]
Restart=always
RestartSec=10
TimeoutStartSec=300

[Install]
WantedBy=default.target
```

`ZO_COMPACT_DATA_RETENTION_DAYS` has a minimum of 3. Seven days is a deliberate
cap, not a default.

Start:

```bash
systemctl --user daemon-reload
systemctl --user start openobserve.service
```

## 26.4 Edge

Append to the Caddyfile:

```caddyfile
# OpenObserve - logs, metrics and traces. Authelia forward-auth compensates for
# the missing SSO in the OSS build; OpenObserve then asks for its own login.
observe.homelab.test {
	tls internal
	log access
	import authelia
	reverse_proxy openobserve:5080
}
```

Add:

```text
192.168.1.102 observe.homelab.test
```

## 26.5 Verification

The image has no shell and no HTTP client, so every check runs from another
container on the proxy network:

```bash
podman run --rm --network proxy docker.io/curlimages/curl:8.16.0 \
  -s -o /dev/null -w '%{http_code}\n' http://openobserve:5080/healthz

podman run --rm --network proxy docker.io/curlimages/curl:8.16.0 \
  -s -u "admin@homelab.test:$(cat /srv/homelab/data/openobserve/.root_password)" \
  http://openobserve:5080/api/default/streams
```

The first must return `200`. The second must return a JSON stream list rather
than `401`.

A stream is queryable before its `stats.doc_num` updates. Those counters track
flushed Parquet files, not WAL contents; use `_search` to prove ingestion:

```bash
END=$(( $(date +%s) * 1000000 )); START=$(( END - 600000000 ))
podman run --rm --network proxy docker.io/curlimages/curl:8.16.0 \
  -s -u "admin@homelab.test:$(cat /srv/homelab/data/openobserve/.root_password)" \
  -H 'Content-Type: application/json' \
  -X POST 'http://openobserve:5080/api/default/_search?type=logs' \
  -d "{\"query\":{\"sql\":\"select * from caddy_access limit 1\",\"start_time\":$START,\"end_time\":$END}}"
```

The `_search` API rejects an open-ended range with `[file_list] invalid time
range`. Always pass explicit microsecond `start_time` and `end_time`.

---

# 27. Stage 23 — Alloy log shipping

## 27.1 Caddy access logs

Caddy has two different things called `log`, and confusing them is the trap:

```text
global options  log <name> { ... }   configures a named RUNTIME logger
site block      log <name>           writes ACCESS logs to that logger
```

An unnamed global `log` block redirects Caddy's runtime log (startup, admin API,
TLS maintenance) and does **not** create access logs. Access logging must be
requested per site.

Define one named logger in the global options block:

```caddyfile
{
	local_certs

	# Access logs for every site, shipped to OpenObserve by Alloy.
	# Rotation is capped so a busy day cannot fill the spinning HDD.
	log access {
		include http.log.access
		output file /var/log/caddy/access.log {
			roll_size 10MiB
			roll_keep 5
			roll_keep_for 168h
		}
		format json
	}
}
```

`include http.log.access` keeps runtime lines out of the access file. Then add
`log access` to every site block, next to `tls internal`.

Caddy needs a writable mount for the log directory. Add to
`~/.config/containers/systemd/caddy.container`:

```ini
Volume=/srv/homelab/data/caddy/logs:/var/log/caddy:Z
```

Create the host directory and recreate the unit:

```bash
install -d -m 755 /srv/homelab/data/caddy/logs
systemctl --user daemon-reload
systemctl --user restart caddy.service
```

Verify that access lines appear, and that they are access lines:

```bash
tail -1 /srv/homelab/data/caddy/logs/access.log
# "logger":"http.log.access.default","msg":"handled request"
```

## 27.2 Alloy configuration

Create `/srv/homelab/data/alloy/config.alloy`. The Authorization value is
`Basic <base64(email:password)>`; generate it on the host rather than pasting a
secret into the book:

```bash
AUTH=$(printf '%s' "admin@homelab.test:$(cat /srv/homelab/data/openobserve/.root_password)" \
  | base64 | tr -d '\n')
```

```alloy
// Ship Caddy access logs to OpenObserve over OTLP/HTTP.

local.file_match "caddy" {
  path_targets = [{
    __path__ = "/var/log/caddy/*.log",
    job      = "caddy",
    host     = "homelab",
  }]
}

loki.source.file "caddy" {
  targets    = local.file_match.caddy.targets
  forward_to = [otelcol.receiver.loki.default.receiver]
}

otelcol.receiver.loki "default" {
  output {
    logs = [otelcol.exporter.otlphttp.openobserve.input]
  }
}

otelcol.exporter.otlphttp "openobserve" {
  client {
    // No trailing slash: the exporter appends /v1/logs itself.
    endpoint = "http://openobserve:5080/api/default"
    headers = {
      "Authorization" = "Basic <base64 from above>",
      "stream-name"   = "caddy_access",
    }
  }
}
```

The endpoint must not end in `/`. OpenObserve's OTLP paths are
`/api/<org>/v1/logs`, `/v1/metrics` and `/v1/traces`, and the exporter appends
the signal path. A trailing slash produces a doubled path and a 404.

The config contains a credential. Set it `0600`.

## 27.3 Quadlet

`~/.config/containers/systemd/alloy.container`:

```ini
[Unit]
Description=Grafana Alloy Log Shipper
After=network-online.target openobserve.service
Wants=network-online.target

[Container]
Image=docker.io/grafana/alloy:v1.21.3
ContainerName=alloy

Network=proxy

Volume=/srv/homelab/data/alloy/config.alloy:/etc/alloy/config.alloy:ro,Z
Volume=/srv/homelab/data/alloy/data:/var/lib/alloy/data:Z
# Caddy access logs, read-only. Alloy keeps its read positions in /var/lib/alloy/data.
Volume=/srv/homelab/data/caddy/logs:/var/log/caddy:ro

Exec=run --server.http.listen-addr=127.0.0.1:12345 --storage.path=/var/lib/alloy/data /etc/alloy/config.alloy

[Service]
Restart=always
RestartSec=10
TimeoutStartSec=300

[Install]
WantedBy=default.target
```

Start:

```bash
systemctl --user daemon-reload
systemctl --user start alloy.service
podman logs alloy | grep 'start tailing file'
```

## 27.4 Verification

Prove the whole path with one request and one query:

```bash
curl -sk -o /dev/null "https://netdata.homelab.test/api/v1/info?e2e=marker"
```

Then query `caddy_access` for that URI. The record must contain the host, the
URI, the status and the Caddy logger. If the stream exists but is empty, the
problem is on the Alloy side; if the stream does not exist, the problem is the
endpoint or the Authorization header.

A stream is created by the first accepted request even if no records are stored,
so "the stream exists" is not proof of ingestion. Only `_search` is.

---

# 28. Stage 24 — Metrics endpoints on the stack

This stage is **not deployed yet**. It is recorded because it is the next
increment and because each service needs a different switch. None of these
endpoints are enabled today, so the only metrics available are Netdata's
host-level charts.

Every service below already runs. Enabling its metrics endpoint adds no
containers:

| Service | Switch | Endpoint |
|---|---|---|
| Caddy | `servers { metrics }` in global options | `caddy:2019/metrics` |
| Zot | already enabled in `config.json` | `zot:5000/metrics`, auth-gated |
| Woodpecker server | `WOODPECKER_PROMETHEUS_AUTH_TOKEN` | `woodpecker-server:9000/metrics` |
| Forgejo | `[metrics] ENABLED = true` in `app.ini` | `forgejo:3000/metrics` |
| Authelia | `telemetry.metrics` in `configuration.yml` | `authelia:9959/metrics` |

Caddy's metrics live on its admin API. That API is unauthenticated and can
reconfigure the server, so it must never be published on the host. It is
reachable only across the `proxy` network.

Two collection paths are available and both are already supported by the
deployed units:

```text
Prometheus server        scrape directly, remote-write to OpenObserve
                         (ZO_PROMETHEUS_ENABLED=true is set)
Alloy                    prometheus.scrape -> otelcol.receiver.prometheus
                         -> otelcol.exporter.otlphttp (metrics)
```

For a single host, Alloy is the smaller addition: it is already deployed for
logs, so metrics cost a scrape block and an exporter, not a new service. The
Prometheus path stays open for later because the remote-write endpoint is
enabled.

Do not enable every endpoint at once. Enable one, confirm the series arrive in
OpenObserve, then move on.

---

# 29. Stage 25 — Traces

Tempo is **removed from this design**. It existed to store traces for Grafana,
and neither Grafana nor Tempo is deployed now. OpenObserve accepts OTLP traces
natively at:

```text
POST /api/default/v1/traces
```

so a separate trace backend would be a second copy of the same data on the same
spinning disk.

More importantly: **nothing in this homelab emits traces.** Caddy, Forgejo,
Authelia, Woodpecker and Zot do not produce OTel spans out of the box. Deploying
a trace pipeline now would create an empty screen and a retention cost.

The order is deliberate:

```text
1. instrument one service that actually has a request path worth tracing
2. point its OTLP exporter at http://openobserve:5080/api/default
3. confirm spans with _search on the traces stream
4. only then decide whether a collector is needed
```

If an intermediary is needed later, Alloy already has the components:

```alloy
otelcol.receiver.otlp "default" {
  grpc { endpoint = "0.0.0.0:4317" }
  http { endpoint = "0.0.0.0:4318" }
  output {
    traces = [otelcol.exporter.otlphttp.openobserve.input]
  }
}
```

Do not expose 4317/tcp or 4318/tcp on the host. Only containers on the `proxy`
network should reach them.

---

# 30. Stage 26 — Availability monitoring

This stage is **not deployed yet**. Two options fit, and they answer different
questions.

**Blackbox-style probing** checks that each vhost answers, that TLS is valid, and
that forward-auth still redirects. It produces metrics and integrates with the
existing stack. It requires either `blackbox_exporter` or Alloy's
`prometheus.exporter.blackbox` plus a scrape configuration, and it has no UI of
its own.

**Uptime Kuma** is one container with its own UI, status page and notifications.
It duplicates the probing logic but requires no dashboards and no query
language.

```ini
[Unit]
Description=Uptime Kuma
After=network-online.target
Wants=network-online.target

[Container]
Image=docker.io/louislam/uptime-kuma:2.5.9
ContainerName=uptime-kuma

Network=proxy

Volume=/srv/homelab/data/uptime-kuma:/app/data:Z

[Service]
Restart=always
TimeoutStartSec=300

[Install]
WantedBy=default.target
```

```caddyfile
uptime.homelab.test {
	tls internal
	log access
	import authelia
	reverse_proxy uptime-kuma:3001
}
```

Pick one. Running both means two systems independently deciding whether the
same URL is up, and two places to look when they disagree.

Targets, once the services exist:

```text
https://git.homelab.test        native login, no forward-auth
https://registry.homelab.test   401 challenge is the healthy response
https://ci.homelab.test         forward-auth redirect
https://netdata.homelab.test    forward-auth redirect
https://observe.homelab.test    forward-auth redirect
https://auth.homelab.test       200, must never be protected
```

The check for a forward-auth vhost is not "200". It is "302 to
`auth.homelab.test`". A monitoring rule that expects 200 will mark every
protected service down. A browser that already holds a live `authelia_session`
will see `200`, so probe with a client that sends no cookies.

---

# 31. Stage 27 — Runtime Security

Runtime security here is **in-line prevention**, not detection followed by a
notification. The tool is Tetragon v1.8.0, and it decides inside the kernel at
the hook point.

## 31.1 Why Tetragon instead of Falco

Falco was deployed first, measured, and removed. Two findings decided it:

```text
out-of-band evaluation   a rule match produces an alert in a userspace daemon;
                         any response (kill, pause) is a second, asynchronous
                         action. Between the syscall and the response the
                         operation has already run.
empty container.id       Falco's custom tmpfs rule never fired: upper-layer
                         execve events carry no container.id, so the rule
                         matched nothing.
```

That is detection that cannot be relied on and prevention that cannot be
claimed. Tetragon attaches a BPF program at the hook and can return an error to
the caller from inside the kernel:

```text
kprobe Override    rewrite the syscall return value through the kernel
                   error-injection framework -> the syscall never executes
LSM Override       fmodify_return on a security_* hook through BPF LSM
                   -> the operation is denied before it happens
                   (used for host-integrity writes; see §31.3/§31.4)
Sigkill            signal the process from the hook, also in-kernel
```

There is no userspace round-trip, no race to lose, and no responder to
misconfigure. The cost is that Tetragon must run rootful and privileged: loading
BPF programs, reading host `task_struct`/cgroup state, and attaching kernel
probes cannot be delegated to a rootless user namespace.

## 31.2 Deliberate rootful exception

Every other workload in this book is a rootless user Quadlet. Tetragon is the
one documented exception, for the reason above. It is a system unit at
`/etc/containers/systemd/tetragon.container`, it uses `Network=none`, and it
exposes only a unix socket plus a JSON log. The rootless services it protects
are unchanged.

```ini
# /etc/containers/systemd/tetragon.container
[Unit]
Description=Tetragon eBPF Runtime Security (rootful, privileged)
Documentation=https://tetragon.io/docs/
After=network-online.target
Wants=network-online.target

[Container]
Image=quay.io/cilium/tetragon:v1.8.0
ContainerName=tetragon

# No network at all. Events leave through the bind-mounted JSON log; the gRPC
# API is a unix socket.
Network=none

# Host PID and cgroup namespaces so process events carry real host PIDs and
# container identity, and so matchNamespaces can tell host from container.
# Quadlet has no Pid= / Cgroupns= key; these are the supported spellings.
PodmanArgs=--privileged
PodmanArgs=--pid=host
PodmanArgs=--cgroupns=host

# Kernel BTF: Tetragon compiles/loads CO-RE programs against this.
Volume=/sys/kernel/btf/vmlinux:/var/lib/tetragon/btf:ro
# securityfs, read-only: feature detection and the BPF LSM hook path used by
# the host-integrity policy. `bpf` is in the kernel's default LSM list, so
# this adds no GRUB or boot dependency.
Volume=/sys/kernel/security:/sys/kernel/security:ro

# TracingPolicies are data, not code in the image. Editing one and restarting
# tetragon.service is the whole deploy loop.
Volume=/srv/homelab/data/tetragon/policies:/etc/tetragon/tetragon.tp.d:ro,Z
# JSON event sink, read by the rootless Alloy unit.
Volume=/srv/homelab/data/tetragon/logs:/var/log/tetragon:Z
# gRPC unix socket for `tetra` on the host.
Volume=/srv/homelab/data/tetragon/run:/var/run/tetragon:Z

# The image entrypoint is /usr/bin/tetragon; Exec supplies its arguments.
#   --enable-k8s-api=false        standalone host, no Kubernetes API
#   --server-address=unix://...   never a TCP listener
#   --export-filename=...         JSON lines for Alloy
#   --export-allowlist            policy events only (kprobe + LSM). Raw
#                                 exec/exit is not exported; it would flood the
#                                 stream and is not what the security record is
#                                 for.
#   --export-file-*               bounded rotation, no unbounded disk growth
#   --enable-process-ns=true      namespace info needed by matchNamespaces
Exec=--enable-k8s-api=false \
     --server-address=unix:///var/run/tetragon/tetragon.sock \
     --export-filename=/var/log/tetragon/tetragon.log \
     --export-allowlist='{"event_set":["PROCESS_KPROBE","PROCESS_LSM"]}' \
     --export-file-perm=0644 \
     --export-file-max-size-mb=25 \
     --export-file-max-backups=2 \
     --log-level=info \
     --enable-process-ns=true \
     --tracing-policy-dir=/etc/tetragon/tetragon.tp.d

ReadOnly=true
NoNewPrivileges=true
Tmpfs=/tmp:size=64M,mode=1777

[Service]
Restart=always
RestartSec=10s
TimeoutStartSec=300

[Install]
WantedBy=multi-user.target
```

`NoNewPrivileges` is compatible with `--privileged` here because the container
never needs to gain privilege after start; it is already privileged at start.

## 31.3 Kernel prerequisites (kprobe + BPF LSM, no GRUB change)

Enforcement uses two in-kernel mechanisms, both available on the stock kernel:

```text
CONFIG_BPF_KPROBE_OVERRIDE=y    kprobe Override works
CONFIG_DEBUG_INFO_BTF=y         CO-RE programs load
CONFIG_BPF_LSM=y                LSM hooks attach (bpf is in the default list)
```

The error-injection list decides which kprobe Overrides are possible. The
policies use only syscalls present in it:

```bash
sudo cat /sys/kernel/debug/error_injection/list
# includes
#   __x64_sys_execve  __x64_sys_execveat
#   __x64_sys_init_module  __x64_sys_finit_module  __x64_sys_bpf
#   __x64_sys_ptrace  __x64_sys_kexec_load  __x64_sys_reboot
#   __x64_sys_perf_event_open  __x64_sys_open_by_handle_at
#   __x64_sys_swapon  __x64_sys_add_key  __x64_sys_keyctl
```

BPF LSM is the one kernel capability used directly, and it is already in the
kernel's default LSM list:

```bash
cat /sys/kernel/security/lsm
# lockdown,capability,landlock,yama,apparmor,bpf,ima,evm
grep -E '^GRUB_CMDLINE_LINUX' /etc/default/grub
# GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
# GRUB_CMDLINE_LINUX=""
sudo grep -c 'lsm=' /boot/grub/grub.cfg
# 0
```

There is still **no `lsm=` parameter**. The kernel loads `bpf` on its own, so
Tetragon attaches the `file_permission` hooks at service start. The boot path
is unchanged; if the LSM policy fails to load, Tetragon logs the error and the
host still boots.

Why this is safe after the 2026-11 boot scare:

```text
no hand-written list    the kernel keeps its compiled-in LSM order; nothing
                        in GRUB can be mistyped or go stale
no initramfs coupling   Tetragon starts after boot; it cannot affect the
                        initramfs that the 2026-11 failure was missing
load is observable      `Added TracingPolicy with success` and the LSM
                        `file_permission` hook line appear in the journal
failure is contained    a policy that does not load leaves kprobe enforcement
                        and the rest of the host running
```

The earlier decision to archive the LSM policy was correct for the incident it
was made during: it removed an unnecessary boot-time variable while the host
was being recovered. The policy is re-enabled now because `bpf` is default-on
and the enforcement value is real; §31.9 records the comparison.

## 31.4 Enforcement policies

Four TracingPolicies are active in `/srv/homelab/data/tetragon/policies/` and
are auto-loaded from `/etc/tetragon/tetragon.tp.d`. Every selector that targets
containers uses `matchNamespaces: Pid NotIn ["host_ns"]`, which excludes the
host and Tetragon itself (`--pid=host`). The host-integrity policy has no
namespace filter: it must also stop host-root writes to the same knobs.

An experimental namespace policy is archived in
`/srv/homelab/data/tetragon/optional/`; it is not loaded because the container
runtime itself needs those syscalls (see "16 — namespace APIs" below).

### 10 — container execution and kernel extension

```yaml
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: "homelab-enforce-container-exec"
spec:
  kprobes:
  # Execute from writable tmpfs inside a container -> EACCES.
  - call: "sys_execve"
    syscall: true
    args:
    - index: 0
      type: "string"
      label: "filename"
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values: ["host_ns"]
      matchArgs:
      - index: 0
        operator: "Prefix"
        values: ["/tmp/", "/dev/shm/", "/var/tmp/", "/run/shm/"]
      matchActions:
      - action: Override
        argError: -13          # -EACCES
  - call: "sys_execveat"
    syscall: true
    args:
    - index: 1
      type: "string"
      label: "filename"
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values: ["host_ns"]
      matchArgs:
      - index: 1
        operator: "Prefix"
        values: ["/tmp/", "/dev/shm/", "/var/tmp/", "/run/shm/"]
      matchActions:
      - action: Override
        argError: -13          # -EACCES
  # Kernel module loading inside a container -> EPERM.
  - call: "sys_init_module"
    syscall: true
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values: ["host_ns"]
      matchActions:
      - action: Override
        argError: -1           # -EPERM
  - call: "sys_finit_module"
    syscall: true
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values: ["host_ns"]
      matchActions:
      - action: Override
        argError: -1           # -EPERM
  # eBPF program/map loading inside a container -> EPERM.
  # A container that can call bpf(2) can hide code in the kernel and blind the
  # sensors watching it.
  - call: "sys_bpf"
    syscall: true
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values: ["host_ns"]
      matchActions:
      - action: Override
        argError: -1           # -EPERM
```

### 15 — container kernel APIs

`15-enforce-container-kernel-apis.yaml` closes syscalls that grant a container
power over the kernel or another process and that no workload here needs. All
selectors are container-scoped, so the host is unaffected.

```yaml
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: "homelab-enforce-container-kernel-apis"
spec:
  kprobes:
  - call: "sys_ptrace"            # debugger / process injection
    syscall: true
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values: ["host_ns"]
      matchActions:
      - action: Override
        argError: -1              # -EPERM
  - call: "sys_kexec_load"        # replace the running kernel
    syscall: true
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values: ["host_ns"]
      matchActions:
      - action: Override
        argError: -1
  - call: "sys_reboot"            # reboot the host
    syscall: true
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values: ["host_ns"]
      matchActions:
      - action: Override
        argError: -1
  - call: "sys_perf_event_open"   # side channel / extra kernel surface
    syscall: true
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values: ["host_ns"]
      matchActions:
      - action: Override
        argError: -1
  - call: "sys_open_by_handle_at" # classic file-handle escape
    syscall: true
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values: ["host_ns"]
      matchActions:
      - action: Override
        argError: -1
  - call: "sys_swapon"            # swap on the host
    syscall: true
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values: ["host_ns"]
      matchActions:
      - action: Override
        argError: -1
  - call: "sys_add_key"           # kernel keyring persistence
    syscall: true
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values: ["host_ns"]
      matchActions:
      - action: Override
        argError: -1
  - call: "sys_keyctl"
    syscall: true
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values: ["host_ns"]
      matchActions:
      - action: Override
        argError: -1
```

### 16 — namespace APIs (archived, not loaded)

`optional/16-enforce-container-namespace-apis.yaml` would block `mount(2)`,
`unshare(2)` and `setns(2)` inside containers. It is **not** loaded: the OCI
runtime makes those calls after it has entered the container PID namespace, so
`Pid NotIn host_ns` cannot separate the runtime from the workload. Each was
tested on 2026-11-11 and broke every container start:

```text
setns    crun: cannot setns ...netns...: Operation not permitted
mount    crun: set propagation for `/`: Operation not permitted
unshare  crun: unshare (CLONE_NEWCGROUP): Operation not permitted
```

They are runtime prerequisites, not workload attack surface, and are not
enforceable at this hook with this selector. The file is kept for re-testing on
a future kernel or runtime.

### 20 — host integrity (LSM, active)

`20-enforce-host-integrity.yaml` is loaded from the active policy directory.
These are `security_*` hooks, so they are LSM Overrides. The kernel's default
LSM list already contains `bpf`, so this needs no GRUB change and no reboot. A
denied write returns `-EACCES` and the file is not modified.

```yaml
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: "homelab-enforce-host-integrity"
spec:
  lsmhooks:
  - hook: "file_permission"
    args:
    - index: 0
      type: "file"
      label: "file"
    - index: 1
      type: "int"
      label: "mask"
    selectors:
    # core_pattern: a userland crash handler executes on the next segfault.
    # modprobe: module auto-load path hijack.
    # uevent_helper: the classic container/host escape helper.
    - matchArgs:
      - index: 0
        operator: "Equal"
        values:
        - "/proc/sys/kernel/core_pattern"
        - "/proc/sys/kernel/modprobe"
        - "/sys/kernel/uevent_helper"
      - index: 1
        operator: "Mask"
        values: ["2"]          # MAY_WRITE
      matchActions:
      - action: Override
        argError: -13          # -EACCES
    # cgroup v1 release_agent: write a path, then let the kernel execute it as
    # root on cgroup teardown.
    - matchArgs:
      - index: 0
        operator: "Postfix"
        values: ["release_agent"]
      - index: 1
        operator: "Mask"
        values: ["2"]          # MAY_WRITE
      matchActions:
      - action: Override
        argError: -13          # -EACCES
```

### 30 — audit trail (monitor only)

```yaml
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: "homelab-monitor-sensitive-access"
spec:
  kprobes:
  - call: "security_file_open"
    syscall: false
    args:
    - index: 0
      type: "file"
      label: "file"
    selectors:
    - matchArgs:
      - index: 0
        operator: "Prefix"
        values:
        - "/etc/containers/systemd"
        - "/etc/tetragon"
        - "/srv/homelab/data/caddy/Caddyfile"
        - "/srv/homelab/data/authelia/config"
        - "/srv/homelab/data/tetragon/policies"
        - "/srv/homelab/data/policy"
        - "/srv/homelab/data/signing"
      matchActions:
      - action: Post
    - matchArgs:
      - index: 0
        operator: "Equal"
        values:
        - "/srv/homelab/data/openobserve/.root_password"
        - "/srv/homelab/data/zot/.registry_password"
        - "/etc/shadow"
        - "/etc/gshadow"
        - "/etc/sudoers"
        - "/etc/ssh/sshd_config"
      matchActions:
      - action: Post
```

`security_file_open` is a kprobe, not an LSM hook: it works without BPF LSM,
fires once per open rather than per read/write, and reports the resolved kernel
path. It is deliberately monitor-only, so an operator edit is recorded rather
than blocked.

## 31.5 Deploy and verify

```bash
sudo install -d -m 0755 /srv/homelab/data/tetragon/{logs,run}
sudo install -d -m 0755 -o ipsix -g ipsix /srv/homelab/data/tetragon/policies
sudo install -d -m 0750 /srv/homelab/data/tetragon/run
sudo touch /srv/homelab/data/tetragon/logs/tetragon.log

sudo systemctl daemon-reload
sudo systemctl start tetragon.service
systemctl is-active tetragon.service
systemctl show tetragon.service -p NRestarts --value   # 0

# feature line: override_return, fmodret, lsm and signal must be true
sudo journalctl -u tetragon.service -n 200 | grep 'BPF detected features'
# "Added TracingPolicy with success" once per file
sudo journalctl -u tetragon.service -n 200 | grep 'Added TracingPolicy'
```

### Syscall-level enforcement (verified)

```bash
# container exec from /tmp -> denied
podman run --rm docker.io/library/caddy:2.11.9 sh -c \
  'cp /bin/busybox /tmp/bb && /tmp/bb true; echo rc=$?'
# sh: /tmp/bb: Permission denied
# rc=126

# container exec from /dev/shm -> denied
podman run --rm docker.io/library/caddy:2.11.9 sh -c \
  'cp /bin/busybox /dev/shm/bb && /dev/shm/bb true; echo rc=$?'
# rc=126

# container exec from /root -> allowed (negative control)
podman run --rm docker.io/library/caddy:2.11.9 sh -c \
  'cp /bin/busybox /root/bb && /root/bb -c "echo exec-from-root-OK"; echo rc=$?'
# exec-from-root-OK

# host exec from /tmp -> allowed (host_ns is excluded)
cp /bin/true /tmp/host-exec-test && /tmp/host-exec-test && echo "host exec OK"

# bpf(2) in a privileged container -> EPERM
sudo podman run --rm --privileged --entrypoint bpftool \
  quay.io/cilium/tetragon:v1.8.0 prog show
# Error: can't get next program: Operation not permitted

# finit_module in a privileged container -> EPERM
sudo podman run --rm --privileged --entrypoint sh \
  -v /etc/hostname:/m.ko:ro quay.io/cilium/tetragon:v1.8.0 -c 'insmod /m.ko; echo rc=$?'
# insmod: can't insert '/m.ko': Operation not permitted
# rc=1

# the same insmod on the host is not restricted by this policy
sudo insmod /etc/hostname
# insmod: ERROR: could not insert module /etc/hostname: Invalid module format
```

The last line matters: the host gets `EINVAL` from the module loader, not
`EPERM` from Tetragon, which proves the `NotIn host_ns` selector is doing its
job.

### Host-integrity and kernel-API enforcement (verified)

The LSM policy denies the host knobs regardless of UID. A write returns
`EACCES` and the value is unchanged:

```bash
cat /proc/sys/kernel/core_pattern
# core
printf 'x' | sudo tee /proc/sys/kernel/core_pattern
# tee: /proc/sys/kernel/core_pattern: Permission denied
printf 'x' | sudo tee /proc/sys/kernel/modprobe
# tee: /proc/sys/kernel/modprobe: Permission denied
```

A static syscall probe compiled on the host and bind-mounted at `/root/t`
proves the `15` policy is container-scoped. The host sees normal kernel
results; the container sees `EPERM` from Tetragon:

```bash
# host (host_ns excluded)
sudo /tmp/tetragon-syscall-test
# ptrace(PTRACE_TRACEME)             = 0    errno=0 (Success)
# kexec_load(0,NULL,0)               = 0    errno=0 (Success)
# reboot(magic=0)                    = -1   errno=22 (Invalid argument)
# perf_event_open(NULL,...)          = -1   errno=14 (Bad address)
# open_by_handle_at(-1,NULL)         = -1   errno=14 (Bad address)
# swapon(/nonexistent)               = -1   errno=2 (No such file or directory)
# add_key(user,...)                  = ...  errno=0 (Success)
# keyctl(GET_KEYRING_ID)             = ...  errno=0 (Success)

# privileged container
sudo podman run --rm --privileged \
  -v /tmp/tetragon-syscall-test:/root/t:ro --entrypoint /root/t \
  quay.io/cilium/tetragon:v1.8.0
# ptrace(PTRACE_TRACEME)             = -1   errno=1 (Operation not permitted)
# kexec_load(0,NULL,0)               = -1   errno=1 (Operation not permitted)
# reboot(magic=0)                    = -1   errno=1 (Operation not permitted)
# perf_event_open(NULL,...)          = -1   errno=1 (Operation not permitted)
# open_by_handle_at(-1,NULL)         = -1   errno=1 (Operation not permitted)
# swapon(/nonexistent)               = -1   errno=1 (Operation not permitted)
# add_key(user,...)                  = -1   errno=1 (Operation not permitted)
# keyctl(GET_KEYRING_ID)             = -1   errno=1 (Operation not permitted)
```

`perf_event_open` is a useful control: the host returns `EFAULT` for a NULL
attribute, which is the kernel's normal answer. Only the override turns it into
`EPERM`.

Event evidence from the JSON sink:

```text
policy_name                            action
homelab-monitor-sensitive-access       KPROBE_ACTION_POST
homelab-enforce-container-exec         KPROBE_ACTION_OVERRIDE
homelab-enforce-container-kernel-apis  KPROBE_ACTION_OVERRIDE (ptrace, kexec_load,
                                       perf_event_open, open_by_handle_at,
                                       swapon, add_key, keyctl)
homelab-enforce-host-integrity         PROCESS_LSM (file_permission)
```

A sample override event (abridged):

```json
{
  "process_kprobe": {
    "process": {"binary": "/root/t", "pid": 324072},
    "function_name": "__x64_sys_swapon",
    "action": "KPROBE_ACTION_OVERRIDE",
    "policy_name": "homelab-enforce-container-kernel-apis"
  }
}
```

### LSM policy is loaded (verified)

All four policies appear in the journal, including the LSM hook. `PROCESS_LSM`
is exported alongside `PROCESS_KPROBE`:

```bash
ls -1 /srv/homelab/data/tetragon/policies/
# 10-enforce-container-exec.yaml
# 15-enforce-container-kernel-apis.yaml
# 20-enforce-host-integrity.yaml
# 30-monitor-homelab.yaml
ls -1 /srv/homelab/data/tetragon/optional/
# 16-enforce-container-namespace-apis.yaml

# bpf is already in the kernel's default LSM list; no lsm= parameter exists
cat /sys/kernel/security/lsm
# lockdown,capability,landlock,yama,apparmor,bpf,ima,evm
grep -c 'lsm=' /boot/grub/grub.cfg
# 0
```

The load line to look for is:

```text
msg="Added lsm Hook" hook=file_permission
msg="Added TracingPolicy with success" ... metadata.name=homelab-enforce-host-integrity
```

This was re-verified after the 2026-11-12 reboot: the four policies auto-loaded
with `NRestarts=0`, the `core_pattern` write was denied, and the container
syscall probe still returned `EPERM` for all eight calls. The state comes from
the policy directory and the Quadlet, not from a hand-applied runtime change.

### Boot safety check

The 2026-11 boot failure was a missing initramfs, not an LSM problem. Before any
reboot after a kernel or package change, run:

```bash
~/bin/check-boot.sh
# PASS: 0 warning(s). Safe to reboot.
```

It fails if `dpkg --audit` is non-empty, if any installed `linux-image-*-generic`
lacks `/boot/vmlinuz-*` or `/boot/initrd.img-*`, if the initramfs is missing the
`ahci`/`libahci` storage driver, if a GRUB entry is absent, or if the boot
symlinks are broken. It also confirms there is no `lsm=` override and reports
whether `bpf` is in the LSM list. The LSM line is informational: a missing `bpf`
disables the host-integrity policy but does not affect boot.

## 31.6 Export pipeline

Tetragon writes JSON lines to `/srv/homelab/data/tetragon/logs/tetragon.log`
(25 MB, two backups). Alloy, which is rootless, reads the same directory through
a read-only bind mount and ships only the policy events to OpenObserve:

```text
tetragon (rootful)  ->  /srv/homelab/data/tetragon/logs/tetragon.log
                    ->  alloy (rootless, read-only mount)
                    ->  OTLP/HTTP  ->  OpenObserve stream "tetragon"
```

The allowlist matters. Only `PROCESS_KPROBE` and `PROCESS_LSM` are exported; raw
`process_exec`/`process_exit` would flood the stream and fill the exporter
queue. The historical cause was the host's udev/nvidia-modprobe retry loop
(~5,000 events/min); the NVIDIA packages were removed on 2026-11-11, but the
allowlist is kept as a deliberate bound on export volume. `PROCESS_LSM` is
needed so a denied host-integrity write is visible in OpenObserve, not just in
the kernel's return value.

Operational notes learned during bring-up:

```text
batch before OTLP export      no batching -> "sending queue is full" on backlog
                              otelcol.processor.batch (2s, 512) + queue 8192
truncate + stale positions    Alloy resumes at the old byte offset and waits;
                              delete data/loki.source.file.tetragon and restart
doc_num in the streams API    counts flushed Parquet, not WAL; use _search
event body                    stored as raw JSON in `body`, query full-text
```

## 31.7 Pin gate now covers the rootful half

Because Tetragon is the first root-owned unit, `~/bin/check-pins.sh` checks both
Quadlet directories with the same policy:

```bash
~/bin/check-pins.sh
# == rootless Quadlets: /home/ipsix/.config/containers/systemd
# 45 tests, 45 passed, 0 warnings, 0 failures, 0 exceptions
# == rootful Quadlets: /etc/containers/systemd
# 5 tests, 5 passed, 0 warnings, 0 failures, 0 exceptions
```

It was negative-tested by dropping `redis:latest` into `/etc/containers/systemd`;
the script exits 1 with `uses floating tag "latest"`.

## 31.8 What this stage does and does not do

```text
does    deny container exec from writable tmpfs
        deny module loading and bpf(2) inside containers
        deny ptrace, kexec_load, reboot, perf_event_open,
        open_by_handle_at, swapon, add_key and keyctl inside containers
        deny writes to core_pattern/modprobe/uevent_helper/release_agent
        record every open of control-plane config and key secrets
does not  deny mount/unshare/setns inside containers
          (the OCI runtime needs them; archived in §31.4)
          replace host hardening (SSH, UFW, least privilege)
          protect against a compromised root on the host
          provide network-layer detection (out of scope for Stage 27)
```

Runtime security is introduced only after the container topology has stabilized,
which is why this stage comes after observability and the supply-chain gates.

## 31.9 Alternatives considered

The requirement is in-line prevention with the smallest possible boot risk.
This is the comparison that led to kprobe Override plus default-on BPF LSM:

| Option | In-line prevention | Boot/GRUB risk | Verdict |
|---|---|---|---|
| Tetragon kprobe-only | Yes: `Override` on exec, module and bpf syscalls | None; no `lsm=` | **Chosen for syscalls** |
| Tetragon + BPF LSM | Yes: `file_permission` on proc knobs | None when `bpf` is already in the default LSM list; no `lsm=` | **Chosen for host integrity** |
| Tetragon + `lsm=` in GRUB | Yes, same as above | Hand-written list can break boot | Rejected |
| Falco | No: userspace, asynchronous responders | Low | Removed; detection only |
| Tracee | Detection with limited enforcement | Low–medium; a second eBPF agent | No gain over Tetragon |
| Podman seccomp + AppArmor | Syscall/path policy per container | None | Useful defense-in-depth, not a replacement |
| auditd / AIDE | No | None | Detection only |

The decision rule is simple: use the narrowest in-kernel hook that can express
the control, and never put a hand-written LSM list in GRUB. kprobe `Override`
covers syscalls; BPF LSM covers `security_*` hooks; both attach when Tetragon
starts, after boot. Controls that only need detection stay in the monitor
policy.

---

# 32. Stage 28 — Vaultwarden

Vaultwarden supports Docker and Podman.

Official reference:

https://github.com/dani-garcia/vaultwarden

Create:

```text
/srv/homelab/data/vaultwarden
```

Quadlet:

```ini
[Unit]
Description=Vaultwarden
After=network-online.target
Wants=network-online.target

[Container]
Image=docker.io/vaultwarden/server:1.37.5
ContainerName=vaultwarden

Network=proxy

Volume=/srv/homelab/data/vaultwarden:/data:Z

Environment=DOMAIN=https://vault.homelab.test

[Service]
Restart=always
TimeoutStartSec=300

[Install]
WantedBy=default.target
```

Caddy:

```caddyfile
vault.homelab.test {
    tls internal
    reverse_proxy vaultwarden:80
}
```

Do not expose Vaultwarden directly on a host port.

Treat its data as highly sensitive and back it up before using it for real credentials.

---

# 33. Stage 29 — Jellyfin

Jellyfin officially documents Podman and Quadlet.

Official reference:

https://jellyfin.org/docs/general/installation/container/

Create:

```text
/srv/homelab/data/jellyfin/config
/srv/homelab/data/jellyfin/cache
```

Media directory:

```text
/srv/homelab/media
```

Quadlet:

```ini
[Unit]
Description=Jellyfin
After=network-online.target
Wants=network-online.target

[Container]
Image=docker.io/jellyfin/jellyfin:10.11.11
ContainerName=jellyfin

Network=proxy

UserNS=keep-id

Volume=/srv/homelab/data/jellyfin/config:/config:Z
Volume=/srv/homelab/data/jellyfin/cache:/cache:Z
Volume=/srv/homelab/media:/media:Z,ro

PublishPort=8096:8096

[Service]
Restart=always
TimeoutStartSec=300
SuccessExitStatus=0 143

[Install]
WantedBy=default.target
```

For normal web access, prefer:

```text
Caddy → Jellyfin
```

rather than exposing 8096 to the LAN.

Hardware acceleration requires separate device configuration and should be added only after verifying the host's available GPU devices.

---

# 34. Stage 30 — Nextcloud

Nextcloud is a multi-component application.

Do not treat it as a single-container application.

Typical architecture:

```text
Caddy
  |
Nextcloud
  |
PostgreSQL
  |
Redis
```

The database and Redis belong on `internal`.

Nextcloud itself belongs on:

```text
proxy
internal
```

Before deployment:

```bash
mkdir -p /srv/homelab/data/nextcloud
```

Pinned Nextcloud image at the 2026-11-09 baseline:

```text
docker.io/library/nextcloud:35.0.2-apache
```

Pin PostgreSQL and Redis to the majors the selected Nextcloud release documents as supported (patches available at the baseline are `postgres:18.6` and `redis:8.10.3`, but compatibility takes precedence over recency).

Use the current official Nextcloud container/deployment documentation for the exact release and database configuration.

Do not copy an old Compose file into Quadlet blindly.

Translate the current upstream components into separate Quadlets only after verifying the image tags, environment variables, health checks and required dependencies.

---

# 35. Stage 31 — Immich

Immich is also a multi-container system.

Current Immich documentation recommends Docker Compose for production.

Official documentation:

https://docs.immich.app/install/docker-compose

Current architecture includes:

```text
immich-server
immich-machine-learning
PostgreSQL
Redis
```

Pinned Immich images at the 2026-11-09 baseline:

```text
ghcr.io/immich-app/immich-server:v3.3.6
ghcr.io/immich-app/immich-machine-learning:v3.3.6
```

Immich requires its own PostgreSQL image with the vector extension. Pin the exact image tag from the release Compose file; do not substitute stock `postgres` or `redis` tags. Pin the Redis image tag from the same release definition.

Immich's current requirements explicitly call out Docker Compose and recommend local storage for PostgreSQL rather than network shares.

Because this host has a 500 GB HDD and only 16 GB RAM, Immich should be delayed until:

1. the infrastructure services work
2. storage backup exists
3. resource usage has been measured

Use the current release Compose definition as the source of truth and translate it into Quadlet only after confirming all components.

Do not use an old `main` branch Compose file as a production definition.

---

# 36. Stage 32 — Paperless-ngx

Paperless is another multi-container application.

Target:

```text
https://docs.homelab.test
```

Expected architecture:

```text
Caddy
  |
Paperless
  |
PostgreSQL
  |
Redis
```

Pinned Paperless image at the 2026-11-09 baseline:

```text
ghcr.io/paperless-ngx/paperless-ngx:3.4.2
```

Pin PostgreSQL and Redis to the majors named in the matching Paperless release documentation.

Deploy after the core platform is stable.

Keep:

```text
database
redis
```

off the proxy network.

---

# 37. Stage 33 — Local DNS

Only after all applications are functional.

Candidates from the original plan:

```text
Technitium DNS
AdGuard Home
```

Evaluate them against:

```text
authoritative local zone
homelab.test
A records
Tailscale compatibility
split DNS
administration
backup
```

The final DNS service should provide:

```text
homelab.test          → 192.168.1.102
git.homelab.test      → 192.168.1.102
ci.homelab.test       → 192.168.1.102
registry.homelab.test → 192.168.1.102
grafana.homelab.test  → 192.168.1.102
```

AdGuard Home has an official container image, but its official installation documentation also supports a native service.

Official reference:

https://adguard-dns.io/kb/adguard-home/getting-started/

Do not run both AdGuard Home and Technitium as the authoritative DNS server.

Choose one.

After DNS works:

1. configure LAN clients
2. configure Tailscale DNS/split DNS
3. verify resolution
4. remove `/etc/hosts` entries
5. verify every hostname

---

# 38. Stage 34 — Authelia

Authelia comes **after the application layer**.

The current architecture remains:

```text
Caddy
  |
Authelia
  |
application
```

Authelia provides:

```text
authentication
TOTP
forward-auth
OIDC
```

Its deployment should use:

```text
YAML authentication backend
SQLite initially
TOTP
session secret
storage encryption key
```

Secrets remain outside Git.

Your existing Authelia Quadlet is structurally appropriate:

```ini
[Unit]
Description=Authelia Authentication Server
After=network-online.target
Wants=network-online.target

[Container]
Image=docker.io/authelia/authelia:4.39.28
ContainerName=authelia

Network=proxy

Volume=/srv/homelab/data/authelia/config:/config:Z
Volume=/srv/homelab/data/authelia/data:/data:Z
Volume=/srv/homelab/data/authelia/secrets:/secrets:Z,ro

Environment=AUTHELIA_SESSION_SECRET_FILE=/secrets/session_secret
Environment=AUTHELIA_STORAGE_ENCRYPTION_KEY_FILE=/secrets/storage_encryption_key
Environment=AUTHELIA_IDENTITY_VALIDATION_RESET_PASSWORD_JWT_SECRET_FILE=/secrets/jwt_secret
Environment=X_AUTHELIA_CONFIG_FILTERS=template

PublishPort=127.0.0.1:9091:9091

HealthCmd=wget -q --spider http://127.0.0.1:9091/api/health
HealthInterval=30s
HealthTimeout=5s
HealthRetries=3
HealthStartPeriod=15s

[Service]
Restart=always
TimeoutStartSec=360

[Install]
WantedBy=default.target
```

After application deployment:

```text
auth.homelab.test
```

becomes the Authelia portal.

Then integrate applications individually.

Do not protect everything with forward-auth at once.

## 38.1 Minimum working configuration

The applied `configuration.yml` uses:

```text
YAML file authentication backend
SQLite storage at /data/db.sqlite3
TOTP enabled (issuer homelab.test)
filesystem notifier at /data/notification.txt
session cookie scoped to homelab.test
session expiration 12h, inactivity 1h
default_policy: two_factor
bypass rule for auth.homelab.test
no identity_providers block until OIDC is needed
```

The portal hostname must always be reachable without authentication. If the default policy is `two_factor` or `one_factor`, add an explicit `bypass` rule for the portal domain, or the login page will redirect to itself.

Validate before starting:

```bash
podman run --rm \
  -v /srv/homelab/data/authelia/config:/config:ro \
  -v /srv/homelab/data/authelia/data:/data \
  -v /srv/homelab/data/authelia/secrets:/secrets:ro \
  -e AUTHELIA_SESSION_SECRET_FILE=/secrets/session_secret \
  -e AUTHELIA_STORAGE_ENCRYPTION_KEY_FILE=/secrets/storage_encryption_key \
  -e AUTHELIA_IDENTITY_VALIDATION_RESET_PASSWORD_JWT_SECRET_FILE=/secrets/jwt_secret \
  -e X_AUTHELIA_CONFIG_FILTERS=template \
  docker.io/authelia/authelia:4.39.28 \
  authelia config validate --config /config/configuration.yml
```

If the storage encryption key is lost or changed, Authelia refuses to start with:

```text
the configured encryption key does not appear to be valid for this database
```

There is no recovery for that database. Back it up and start from an empty `db.sqlite3`; users re-register TOTP on next login.

## 38.2 Caddy forward-auth snippet

Define one reusable snippet and import it per vhost:

```caddyfile
(authelia) {
    forward_auth authelia:9091 {
        uri /api/authz/forward-auth
        copy_headers Remote-User Remote-Groups Remote-Name Remote-Email
    }
}
```

Apply it to protected hosts only:

```caddyfile
auth.homelab.test {
    tls internal
    reverse_proxy authelia:9091
}

homelab.test {
    tls internal
    import authelia
    respond "Welcome to the Homelab Private DevSecOps Core Hub!"
}

test.homelab.test {
    tls internal
    import authelia
    respond "Protected test service"
}
```

Rules:

```text
portal vhost      -> never imports authelia
application vhost -> imports authelia
Forgejo           -> stays on native login until OIDC works
```

Expected verification:

```bash
curl -s -o /dev/null -w "%{http_code} %{redirect_url}\n" https://homelab.test/
# 302 https://auth.homelab.test/?rd=...
```

An unprotected host returns its own content instead of a `302`.

Do not add a second `forward_auth` block inline when the snippet is imported; one directive per vhost.

---

# 39. Stage 35 — Forgejo OIDC

After Authelia works independently, integrate Forgejo using OIDC.

Conceptual flow:

```text
Forgejo
   |
   | OIDC
   v
Authelia
   |
   | authentication + TOTP
   v
Forgejo callback
```

Do not disable Forgejo's local authentication until OIDC has been tested successfully. Keep the local admin account as break-glass access.

## 39.1 Generate OIDC secrets

Authelia needs an HMAC secret, an RSA signing key, and a hashed client secret.

```bash
cd /srv/homelab/data/authelia/secrets

podman run --rm docker.io/authelia/authelia:4.39.28 \
  authelia crypto rand --length 64 --charset alphanumeric

podman run --rm -v /srv/homelab/data/authelia/secrets:/out \
  docker.io/authelia/authelia:4.39.28 \
  authelia crypto pair rsa generate \
  --directory /out --file.private-key oidc_jwks.pem \
  --file.public-key oidc_jwks.pub.pem --bits 2048

podman run --rm docker.io/authelia/authelia:4.39.28 \
  authelia crypto hash generate pbkdf2 --variant sha512 \
  --random --random.length 64 --random.charset alphanumeric --no-confirm
```

The last command prints both the plaintext client secret and the digest. Give the plaintext to Forgejo; store the digest in Authelia.

Store the HMAC value without the `Random Value: ` prefix:

```bash
printf "%s" '<value>' > /srv/homelab/data/authelia/secrets/oidc_hmac_secret
chmod 600 /srv/homelab/data/authelia/secrets/oidc_hmac_secret \
  /srv/homelab/data/authelia/secrets/oidc_jwks.pem
```

Verify a client secret against its digest with Authelia's own CLI:

```bash
podman run --rm docker.io/authelia/authelia:4.39.28 \
  authelia crypto hash validate --password '<plaintext>' -- '<digest>'
```

## 39.2 Enable the template filter

The JWKS private key is a multi-line PEM. Authelia's documented pattern is:

```yaml
key: {{ secret "/secrets/oidc_jwks.pem" | mindent 10 "|" | msquote }}
```

This requires the template file filter, which is **not enabled by default**. Add it to the Authelia Quadlet:

```ini
Environment=X_AUTHELIA_CONFIG_FILTERS=template
```

Render and inspect the result before starting:

```bash
podman run --rm -e X_AUTHELIA_CONFIG_FILTERS=template \
  -v /srv/homelab/data/authelia/config:/config:ro \
  -v /srv/homelab/data/authelia/secrets:/secrets:ro \
  docker.io/authelia/authelia:4.39.28 \
  authelia config template --config /config/configuration.yml
```

The rendered output must show `key: |` followed by an indented PEM block.

## 39.3 Authelia provider configuration

```yaml
identity_providers:
  oidc:
    hmac_secret: '{{ secret "/secrets/oidc_hmac_secret" }}'
    jwks:
      - key_id: 'homelab'
        algorithm: 'RS256'
        use: 'sig'
        key: {{ secret "/secrets/oidc_jwks.pem" | mindent 10 "|" | msquote }}
    enforce_pkce: 'public_clients_only'
    clients:
      - client_id: 'forgejo'
        client_name: 'Forgejo'
        client_secret: '<pbkdf2 digest>'
        public: false
        authorization_policy: 'two_factor'
        consent_mode: 'explicit'
        redirect_uris:
          - 'https://git.homelab.test/user/oauth2/authelia/callback'
        scopes:
          - 'openid'
          - 'profile'
          - 'email'
          - 'groups'
        userinfo_signed_response_alg: 'none'
        token_endpoint_auth_method: 'client_secret_basic'
```

Rules:

```text
client_id must match the Forgejo source key
redirect_uri must match exactly, including the source name in the path
authorization_policy two_factor means the user must pass TOTP before consent
scopes must include groups if group mapping is used
```

Verify discovery:

```bash
curl -s https://auth.homelab.test/.well-known/openid-configuration | jq -r '.issuer'
# https://auth.homelab.test
```

Additional OIDC clients are appended to the same `clients:` list. The registry
client (`zot`) is documented in §13.3; each client has its own redirect URI and
secret hash, and Authelia must be restarted after the list changes.

## 39.4 Forgejo CA trust

Forgejo fetches the discovery document over HTTPS from `auth.homelab.test`, so it must trust Caddy's internal CA. Mount the CA and run `update-ca-certificates` inside the container as root.

Mount (already in the Quadlet):

```ini
Volume=/srv/homelab/data/forgejo/ca/homelab-root-ca.crt:/usr/local/share/ca-certificates/homelab-root-ca.crt:ro,Z
```

Drop-in at `~/.config/systemd/user/forgejo.service.d/10-ca-trust.conf`:

```ini
[Service]
ExecStartPost=-/usr/bin/podman exec -u 0 forgejo /usr/sbin/update-ca-certificates
```

The `-` prefix keeps a failed cert refresh from taking down Forgejo. Verify after restart:

```bash
podman exec forgejo wget -qO- https://auth.homelab.test/api/health
```

Never solve CA problems with `GITEA__...__SKIP_VERIFY` or equivalent.

## 39.5 Register the Forgejo authentication source

```bash
podman exec -u git forgejo gitea admin auth add-oauth \
  --name authelia \
  --provider openidConnect \
  --key forgejo \
  --secret '<plaintext client secret>' \
  --auto-discover-url 'https://auth.homelab.test/.well-known/openid-configuration' \
  --scopes 'openid email profile groups' \
  --group-claim-name 'groups' \
  --admin-group 'admins'
```

The source name determines the callback path:

```text
--name authelia  ->  /user/oauth2/authelia/callback
```

If the name and the Authelia `redirect_uris` entry disagree, the flow fails with `redirect_uri` mismatch.

Add to `/srv/homelab/data/forgejo/custom/conf/app.ini`:

```ini
[oauth2_client]
ENABLE_AUTO_REGISTRATION = true
ACCOUNT_LINKING = auto
UPDATE_AVATAR = true
```

`ACCOUNT_LINKING = auto` links an OIDC identity to an existing local account with the same verified email. This is safe here because the email comes from Authelia's trusted user database, and it lets the existing admin account keep its identity.

Restart Forgejo and verify the redirect:

```bash
curl -s -o /dev/null -D - https://git.homelab.test/user/oauth2/authelia | grep -i '^location'
```

Expected:

```text
https://auth.homelab.test/api/oidc/authorization?client_id=forgejo&redirect_uri=...
```

## 39.6 Verification checklist

```text
[ ] authelia config validate passes with the template filter enabled
[ ] discovery endpoint returns issuer https://auth.homelab.test
[ ] authelia crypto hash validate confirms the client secret
[ ] Forgejo container can fetch https://auth.homelab.test over TLS
[ ] login page shows the Authelia button
[ ] /user/oauth2/authelia redirects to the Authelia authorization endpoint
[ ] full browser login: password -> TOTP -> consent -> Forgejo session
[ ] local admin login still works as break-glass
```

The full browser flow requires an enrolled TOTP device. Register it at `https://auth.homelab.test` before testing OIDC.

---

# 40. Stage 36 — Caddy Internal CA Trust

Caddy stores its local CA here:

```text
/srv/homelab/data/caddy/data/caddy/pki/authorities/local/root.crt
```

Container path:

```text
/data/caddy/pki/authorities/local/root.crt
```

Client devices that access:

```text
*.homelab.test
```

must trust this root CA.

For server-to-server HTTPS, the calling container must also trust it.

Do not disable certificate verification merely to make internal HTTPS work.

---

# 41. Stage 37 — Observability Integration

After Prometheus, Grafana, Loki and Tempo work independently:

```text
applications
   |
   +---- metrics ----> Prometheus
   |
   +---- logs -------> Loki
   |
   +---- traces -----> Tempo
   |
   +---- telemetry --> OpenTelemetry
```

Grafana becomes the central visualization layer.

Create dashboards for:

```text
host CPU
host memory
disk usage
Podman containers
Caddy
Forgejo
CI
Prometheus
Loki
Tempo
```

---

# 42. Stage 38 — Backups

Before storing important data:

```text
primary homelab
       |
       +---- external backup
       |
       +---- off-site backup
```

Back up:

```text
/srv/homelab/data
~/.config/containers/systemd
/srv/homelab/projects
configuration
database dumps
secrets through a protected mechanism
```

Do not blindly back up transient container layers.

Back up persistent application state.

---

# 43. Stage 39 — Database Backups

For PostgreSQL:

```bash
pg_dump
```

or the PostgreSQL container's documented dump procedure.

For SQLite:

```bash
sqlite3 database.db ".backup backup.db"
```

Never copy a live SQLite database while relying on filesystem copying alone unless the application/database documentation guarantees consistency.

Authelia SQLite should be backed up as application data with the service stopped or using a consistent SQLite backup mechanism.

---

# 44. Stage 40 — Disaster Recovery

The final rebuild procedure must be:

```text
Ubuntu
  |
SSH
  |
UFW
  |
Podman
  |
rootless user
  |
Quadlet
  |
networks
  |
Caddy
  |
DNS
  |
Forgejo
  |
CI
  |
registry
  |
supply chain
  |
observability
  |
personal services
  |
Authelia
```

Every service must document:

```text
name
hostname
image
version
Quadlet
data directory
networks
host ports
container ports
secrets
dependencies
health check
backup
restore
upgrade
rollback
```

---

# 45. Standard Quadlet Deployment Procedure

For every new single-container service:

## Step 1 — create data

```bash
sudo mkdir -p /srv/homelab/data/<service>
```

## Step 2 — fix ownership

Use the UID/GID required by the image.

Do not guess.

Determine it with:

```bash
podman run --rm <image> id
```

when the image supports that operation.

## Step 3 — create Quadlet

```bash
nano ~/.config/containers/systemd/<service>.container
```

## Step 4 — pull image

```bash
podman pull <image>:<version>
```

## Step 5 — reload systemd

```bash
systemctl --user daemon-reload
```

## Step 6 — start

```bash
systemctl --user enable --now <service>.service
```

## Step 7 — status

```bash
systemctl --user status <service>.service --no-pager -l
```

## Step 8 — logs

```bash
journalctl --user -u <service>.service -n 100 --no-pager
```

## Step 9 — container state

```bash
podman ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"
```

## Step 10 — test

Test the service before adding it to Caddy.

## Step 11 — Caddy

Add:

```caddyfile
service.homelab.test {
    tls internal
    reverse_proxy service:<port>
}
```

## Step 12 — validate

```bash
podman exec caddy caddy validate --config /etc/caddy/Caddyfile
```

## Step 13 — reload Caddy

```bash
systemctl --user restart caddy.service
```

## Step 14 — browser/API test

```bash
curl -kI https://service.homelab.test
```

Only after this succeeds should authentication be added.

---

# 46. Standard Service Validation Checklist

A service is not considered deployed merely because its container says `Up`.

Verify:

```text
[ ] image pulled
[ ] Quadlet generated
[ ] systemd service active
[ ] container healthy
[ ] persistent data created
[ ] permissions correct
[ ] application responds locally
[ ] application responds through Caddy
[ ] HTTPS works
[ ] logs contain no startup errors
[ ] no unnecessary host port
[ ] backup path documented
[ ] restore procedure documented
```

---

# 47. Standard Failure Procedure

If a service fails:

```bash
systemctl --user status <service>.service --no-pager -l
```

Then:

```bash
journalctl --user -u <service>.service -n 200 --no-pager
```

Then:

```bash
podman logs <container>
```

Then:

```bash
podman inspect <container>
```

Do not immediately delete the container or data.

First identify:

```text
image error
permission error
network error
configuration error
dependency error
port collision
database error
certificate error
```

Only then change one variable.

---

# 48. Standard Update Procedure

Before updating:

```bash
podman ps
```

1. Record the currently pinned tag. That tag is the rollback target.
2. Back up persistent data.
3. Read the release and upgrade notes for the target version.
4. Scan the target image before adopting it:

```bash
trivy image <image>:<new-version>
```

5. Pull the new image:

```bash
podman pull <image>:<new-version>
```

6. Change the `Image=` line in the Quadlet to the new pinned tag.
7. Reload and restart:

```bash
systemctl --user daemon-reload
systemctl --user restart <service>.service
```

Verify:

```bash
systemctl --user status <service>.service --no-pager
```

Then test the application.

Rollback:

```text
restore the previous Image= tag in the Quadlet
  |
systemctl --user daemon-reload
  |
systemctl --user restart <service>.service
  |
restore the data backup if the new version migrated the schema
```

Do not automatically update stateful services without reading their upgrade notes.

For Forgejo, major-version upgrades require particular care and must be performed one major at a time.

---

# 49. Resource Budget

Host:

```text
16 GiB RAM
4 CPU cores
500 GB HDD
```

Therefore avoid running every component simultaneously.

Recommended priority:

## Tier 1 — always running

```text
Caddy
Forgejo
core CI
Prometheus
Grafana
Uptime Kuma
```

## Tier 2 — run after Tier 1

```text
Loki
Tempo
OpenTelemetry
Dependency-Track
GUAC
```

## Tier 3 — heavier personal services

```text
Nextcloud
Immich
Jellyfin
Paperless
```

## Tier 4 — advanced security

```text
Tetragon          deployed (Stage 27); in-kernel enforcement, rootful by design
Falco             evaluated and removed: out-of-band, async response
Tracee            not deployed; one runtime tool is enough
```

Measure RAM before adding each Tier 3/4 component. Tetragon holds roughly
210 MB RSS on this host.

---

# 50. Final Deployment Order

This is the authoritative order for this rebuild:

```text
A. HOST
   |
   +-- Ubuntu
   +-- SSH
   +-- UFW
   +-- storage checks
   |
   v
B. CONTAINER FOUNDATION
   |
   +-- Podman
   +-- rootless
   +-- lingering
   +-- Quadlet
   +-- proxy network
   +-- internal network
   |
   v
C. EDGE
   |
   +-- Caddy
   +-- internal TLS
   +-- client CA trust
   |
   v
D. APPLICATIONS
   |
   +-- Forgejo
   +-- Zot registry
   +-- CI
   |
   v
E. SUPPLY CHAIN
   |
   +-- Gitleaks
   +-- Semgrep
   +-- OSV-Scanner
   +-- Trivy
   +-- Grype
   +-- Syft
   +-- Cosign
   +-- provenance
   +-- Dependency-Track
   +-- GUAC
   |
   v
F. POLICY
   |
   +-- OPA
   +-- Conftest
   |
   v
G. OBSERVABILITY
   |
   +-- Netdata              host metrics (Stage 21)
   +-- OpenObserve          logs, metrics, traces (Stage 22)
   +-- Alloy                log shipping (Stage 23)
   +-- service metrics      endpoints on the existing stack (Stage 24)
   +-- traces               only when something emits them (Stage 25)
   +-- availability         blackbox OR Uptime Kuma (Stage 26)
   |
   v
H. RUNTIME SECURITY
   |
   +-- Tetragon            rootful, in-kernel kprobe Override (no LSM/GRUB dep)
   +-- (Falco removed; Tracee not deployed)
   |
   v
I. PERSONAL SERVICES
   |
   +-- Vaultwarden
   +-- Jellyfin
   +-- Nextcloud
   +-- Immich
   +-- Paperless
   |
   v
J. DNS
   |
   +-- Technitium OR AdGuard Home
   +-- homelab.test zone
   +-- Tailscale split DNS
   |
   v
K. IDENTITY
   |
   +-- Authelia
   +-- TOTP
   +-- forward-auth
   +-- OIDC
   |
   v
L. RECOVERY
   |
   +-- backups
   +-- restore test
   +-- disaster recovery
```

---

# 51. Completion Criteria

The homelab is complete only when the following is true.

## Foundation

```text
[ ] SSH hardened
[ ] UFW active
[x] Podman rootless
[x] systemd lingering
[x] Quadlet working
[x] proxy network working
[x] internal network working
[ ] Tailscale working
[x] all images pinned to exact versions (no `latest`, no bare majors)
[x] pinned image table current (see §55)
```

## Edge

```text
[x] Caddy running
[x] internal TLS working
[x] Caddy root CA trusted by clients
[x] application routing working
```

## Development

```text
[x] Forgejo working
[x] Git push/pull working
[x] registry working
[x] CI runner working
[x] test pipeline passing
```

## Supply chain

```text
[x] secret scanning
[x] SAST
[x] dependency scanning
[x] image scanning
[x] SBOM generation
[x] SBOM storage
[ ] vulnerability management
[ ] provenance
[x] artifact signing
[x] artifact verification
[ ] GUAC graph
```

## Policy

```text
[x] unsigned artifacts rejected
[x] missing SBOM rejected
[ ] missing provenance rejected
[x] vulnerability policy enforced
```

Implemented in §24 as a Conftest gate in the pipeline plus `~/bin/check-pins.sh`
on the host. All rules were negative-tested: an unsigned artifact, a missing
SBOM, a floating tag, a bare major, an unapproved base image, and an empty SBOM
each make the gate exit non-zero.

Provenance is the one box left open because no provenance is generated yet
(§23); the rule exists in the plan but has no input to judge.

## Observability

```text
[x] Netdata host metrics
[x] OpenObserve logs
[x] Alloy log shipping
[ ] service metrics endpoints (Caddy, Zot, Woodpecker, Forgejo, Authelia)
[ ] traces
[ ] availability monitoring
```

Netdata, OpenObserve and Alloy are running rootless and are reachable only
through Caddy. Both new vhosts were verified at the HTTP level: they return
`302` to `auth.homelab.test` rather than `200`. Interactive verification beyond
that redirect is blocked by the unenrolled TOTP device, the same blocker noted
under Identity.

The log path was verified end-to-end: a request to `netdata.homelab.test` was
retrieved from the `caddy_access` stream in OpenObserve with its host, URI and
status intact.

SigNoz and Coroot were evaluated and rejected on measured host constraints, not
preference; the evidence is recorded in §25.1. Prometheus, Grafana, Loki, Tempo
and Uptime Kuma are no longer part of this design.

## Runtime

```text
[x] runtime security tool          Tetragon v1.8.0, rootful Quadlet, Network=none
[x] useful detection rules         four active TracingPolicies; kprobe + LSM denial verified
[x] event investigation workflow   JSON sink -> Alloy -> OpenObserve `tetragon`
[x] no GRUB dependency             no `lsm=` parameter; `bpf` is in the kernel default list
[x] boot-safety check              ~/bin/check-boot.sh verifies initramfs + dpkg
```

Syscall-level prevention is live and negative-tested (§31.5). The LSM policy
(`20-enforce-host-integrity.yaml`) is loaded from the active directory and
denies host-root writes to `core_pattern`, `modprobe`, `uevent_helper` and
`*release_agent`; `PROCESS_LSM` events are exported. The only archived policy
is the namespace experiment (`16-...`), because `mount`/`unshare`/`setns` are
required by the container runtime. Runtime security still depends on no GRUB
parameter: `bpf` is default-on, and Tetragon attaches both hook types at
service start.

## Personal services

```text
[ ] Vaultwarden
[ ] Jellyfin
[ ] Nextcloud
[ ] Immich
[ ] Paperless
```

## DNS

```text
[ ] local authoritative DNS
[ ] homelab.test zone
[ ] LAN resolution
[ ] Tailscale resolution
[ ] hosts-file entries removed
```

## Identity

```text
[x] Authelia
[ ] TOTP
[x] forward-auth
[x] Forgejo OIDC
[x] application SSO
```

Pending: the `ipsix` TOTP device has not been enrolled yet, so a browser login
cannot complete. Forward-auth and OIDC are configured and verified at the HTTP
level (302 to `auth.homelab.test`, correct client redirects); enrollment is the
only remaining step before interactive login works.

## Recovery

```text
[ ] external backup
[ ] off-site backup
[ ] database backup
[ ] restore test
[ ] complete rebuild procedure
```

---

# 52. Research / Source-of-Truth Rule

This document deliberately distinguishes between:

### Directly documented upstream deployments

These can be represented directly as Quadlets when the upstream project documents container execution and the parameters are stable.

Examples:

```text
Podman
Caddy
Forgejo
Jellyfin
Vaultwarden
Prometheus
Grafana
OpenTelemetry Collector
```

### Multi-container applications

For these, the upstream deployment definition is the source of truth:

```text
Dependency-Track
GUAC
Nextcloud
Immich
Paperless-ngx
Tempo
Loki multi-component deployments
```

Do not invent environment variables, database schemas, ports, health checks, or startup commands when an upstream release has changed them.

When translating a Compose file into Quadlets, replace every floating image reference (`latest`, `main`, `stable`, bare major) with the exact tag from the release. For single-container services, use the pins in §55. For multi-container services, use the tags in the release's own Compose file and record them in the service entry.

The correct procedure is:

```text
current upstream release
        |
official deployment definition
        |
verify image/version/config
        |
translate into Quadlet
        |
validate
        |
deploy
```

This is especially important for security tooling and stateful applications.

---

# 53. Official References

Podman Quadlet:

https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html

Tailscale Linux:

https://tailscale.com/docs/install/linux

Forgejo installation:

https://forgejo.org/docs/latest/admin/installation/

Forgejo Actions runner:

https://forgejo.org/docs/latest/admin/actions/installation/docker/

Woodpecker Forgejo integration:

https://woodpecker-ci.org/docs/administration/configuration/forges/forgejo

Woodpecker server:

https://woodpecker-ci.org/docs/administration/configuration/server

Woodpecker agent:

https://woodpecker-ci.org/docs/administration/configuration/agent

Zot registry configuration:

https://zotregistry.dev/v2.1.23/admin-guide/admin-configuration/

Zot authentication and authorization:

https://zotregistry.dev/v2.1.23/articles/authn-authz/

Zot released images and variants:

https://zotregistry.dev/v2.1.23/general/releases/

Dependency-Track:

https://docs.dependencytrack.org/getting-started/deploy-docker/

GUAC:

https://docs.guac.sh/guac/setup-postgres/

Prometheus:

https://prometheus.io/docs/prometheus/latest/installation/

Grafana Loki:

https://grafana.com/docs/loki/latest/setup/install/

Grafana Tempo:

https://grafana.com/docs/tempo/latest/docker-example/

OpenTelemetry Collector:

https://opentelemetry.io/docs/collector/install/docker/

Jellyfin containers:

https://jellyfin.org/docs/general/installation/container/

Vaultwarden:

https://github.com/dani-garcia/vaultwarden

AdGuard Home:

https://adguard-dns.io/kb/adguard-home/getting-started/

Immich:

https://docs.immich.app/install/docker-compose

---

# 54. Relationship to the Original Homelab Plan

The original plan remains the architectural source.

This document changes one operational decision:

> **Do not make Authelia and DNS prerequisites for deploying and testing every application.**

Instead:

```text
deploy
  ↓
test
  ↓
route through Caddy
  ↓
observe
  ↓
secure
  ↓
authenticate
  ↓
automate
  ↓
back up
```

This prevents a broken identity or DNS layer from making unrelated application debugging difficult.

The final target is still the same integrated private DevSecOps platform:

```text
identity
+
network security
+
container isolation
+
source control
+
CI/CD
+
artifact management
+
SBOM
+
vulnerability intelligence
+
provenance
+
signing
+
policy
+
observability
+
runtime security
+
backup/recovery
```

The system should be built in dependency order and each layer should be verified before moving forward.

---

# 55. Image Version Pinning Policy

## 55.1 Baseline

Every image version in this book was resolved against the upstream registry and verified to exist with `podman manifest inspect` on **2026-11-09**. The observability pins added on 2026-11-10 (Netdata, OpenObserve, Alloy) and the runtime-security pin (Tetragon) were verified the same way on that date.

"Latest stable and secure" here means:

```text
newest non-pre-release patch
        of the newest stable major line
        that the application supports
        with no known critical/high vulnerability
        that has a fixed successor
```

A pin may deliberately stay on an older major when the application's compatibility matrix requires it (PostgreSQL, Redis, Immich's PostgreSQL, and similar). Compatibility wins over recency; `latest` never wins.

## 55.2 Pinned image table

| Service | Image | Pinned tag | Notes |
|---|---|---|---|
| Caddy | `docker.io/library/caddy` | `2.11.9` | Edge proxy, TLS |
| Forgejo | `codeberg.org/forgejo/forgejo` | `17.0.1-rootless` | Upgrade one major at a time |
| Forgejo Runner | `code.forgejo.org/forgejo/runner` | `13.2.1` | Replace bare-major `:13` |
| Netdata | `docker.io/netdata/netdata` | `v2.12.3` | Host metrics (§25); rootless-capable |
| OpenObserve | `public.ecr.aws/zinclabs/openobserve` | `v1.1.2` | Logs/metrics/traces (§26); OSS has no OIDC |
| Alloy | `docker.io/grafana/alloy` | `v1.21.3` | Log shipping (§27) |
| Tetragon | `quay.io/cilium/tetragon` | `v1.8.0` | Runtime security (§31); **rootful** Quadlet, the one documented exception |
| Uptime Kuma | `docker.io/louislam/uptime-kuma` | `2.5.9` | Optional availability UI (§30); not deployed |
| Vaultwarden | `docker.io/vaultwarden/server` | `1.37.5` | |
| Jellyfin | `docker.io/jellyfin/jellyfin` | `10.11.11` | |
| Authelia | `docker.io/authelia/authelia` | `4.39.28` | |
| Dependency-Track API | `docker.io/dependencytrack/apiserver` | `5.2.1` | |
| Dependency-Track Frontend | `docker.io/dependencytrack/frontend` | `5.2.1` | |
| GUAC | `ghcr.io/guacsec/guac` | `v0.8.4` | |
| Woodpecker Server | `docker.io/woodpeckerci/woodpecker-server` | `v3.20.1` | Selected CI (§14) |
| Woodpecker Agent | `docker.io/woodpeckerci/woodpecker-agent` | `v3.20.1` | Must match server version |
| Woodpecker clone plugin | `docker.io/woodpeckerci/plugin-git` | `2.11.0` | Set via `WOODPECKER_DEFAULT_CLONE_PLUGIN`; upstream default is unpinned. Must be 2.x on a 3.x server (§14.4) |
| Zot registry | `ghcr.io/project-zot/zot` | `v2.1.23` | Full image; `zot-minimal` has no ui/search/metrics/scrub |
| Nextcloud | `docker.io/library/nextcloud` | `35.0.2-apache` | |
| Immich Server | `ghcr.io/immich-app/immich-server` | `v3.3.6` | |
| Immich ML | `ghcr.io/immich-app/immich-machine-learning` | `v3.3.6` | |
| Paperless-ngx | `ghcr.io/paperless-ngx/paperless-ngx` | `3.4.2` | |
| Alpine (tests) | `docker.io/library/alpine` | `3.24.4` | Smoke tests and registry proof only |
| PostgreSQL | `docker.io/library/postgres` | `18.6` | Only where the app supports major 18 |
| Redis | `docker.io/library/redis` | `8.10.3` | Only where the app supports major 8 |
| CI: gitleaks | `ghcr.io/gitleaks/gitleaks` | `v8.30.1` | Pipeline step, not a service (§16) |
| CI: semgrep | `docker.io/semgrep/semgrep` | `1.184.0` | Pipeline step |
| CI: osv-scanner | `ghcr.io/google/osv-scanner` | `v2.7.1` | Binary is `/osv-scanner`, not on PATH |
| CI: syft | `docker.io/anchore/syft` | `v1.57.1` | Distroless; run as `entrypoint:` |
| CI: trivy | `docker.io/aquasec/trivy` | `0.76.2` | Pipeline step |
| CI: oras | `ghcr.io/oras-project/oras` | `v1.3.6` | Pipeline step |
| CI: cosign | `ghcr.io/sigstore/cosign/cosign` | `v3.1.4` | Distroless, runs as uid 65532 |
| CI: conftest | `docker.io/openpolicyagent/conftest` | `v0.71.1` | Policy gate (§24); bundles OPA 1.21.1 |
| CI: opa | `docker.io/openpolicyagent/opa` | `1.22.2` | Only if the OPA server/API is needed; conftest already embeds OPA |
| CI: podman | `quay.io/podman/stable` | `v5.7.1` | Build/push via `podman --remote`; no skopeo inside |
| CI: curl | `docker.io/curlimages/curl` | `8.16.0` | Pipeline API/admin helper only |

For any service not listed, the pin comes from the exact release Compose file or upstream documentation, and it is recorded in that service's entry before deployment.

## 55.3 Mandatory rules

```text
[x] no `latest` anywhere in a Quadlet
[x] no `main`, `stable`, `nightly`, `edge`, or RC tags
[x] no bare-major tags in a Quadlet
[x] every pin exists in the registry
[x] every new pin scanned before adoption
[ ] every pin change has a recorded rollback tag
```

The first four are enforced mechanically, not by memory. `~/bin/check-pins.sh`
runs the same Rego ruleset the CI gate uses (§24) against every live Quadlet —
both the rootless user units and the rootful system units:

```bash
~/bin/check-pins.sh
# == rootless Quadlets: /home/ipsix/.config/containers/systemd
# 45 tests, 45 passed, 0 warnings, 0 failures, 0 exceptions
# == rootful Quadlets: /etc/containers/systemd
# 5 tests, 5 passed, 0 warnings, 0 failures, 0 exceptions
```

It exits non-zero on a floating tag, a bare major, an untagged image, or a base
image outside the approved list, so it can be run before restarting a unit and
wired into a timer later. The count is now 50 tests over ten units (nine
rootless, one rootful); it was 30 over six before observability and Tetragon
were added. The policy files it reads are a snapshot of the repo:

```text
/srv/homelab/data/policy/pinning.rego
/srv/homelab/data/policy/pins.json
```

Refresh after editing the rules:

```bash
cp policy/pinning.rego policy/pins.json /srv/homelab/data/policy/
```

"Every pin exists in the registry" is verified at adoption time with
`podman manifest inspect` (§55.5). Recording a rollback tag remains manual and
is the one box still open.

## 55.4 Review cadence

```text
security patch released
        -> adopt promptly after scan

patch release available
        -> monthly review

new major release
        -> deliberate migration with backup and release notes

pre-release / nightly
        -> never in this homelab
```

Do not bulk-update every service at once. One service, one change, verify, then proceed.

## 55.5 Verifying and refreshing a pin

Confirm a tag exists:

```bash
podman manifest inspect docker.io/library/caddy:2.11.9 >/dev/null && echo "tag exists"
```

Scan before adopting:

```bash
trivy image --severity HIGH,CRITICAL docker.io/library/caddy:2.11.9
```

Record the digest for the service entry:

```bash
podman manifest inspect docker.io/library/caddy:2.11.9 \
  | jq -r '.manifests[] | select(.platform.architecture == "amd64") | .digest'
```

For a single-architecture image, pull it and use:

```bash
podman image inspect --format '{{index .RepoDigests 0}}' <image>:<tag>
```

## 55.6 Optional digest pinning

For maximum immutability, append the digest to the tag:

```ini
Image=docker.io/library/caddy:2.11.9@sha256:<digest>
```

This book keeps readable tags so updates remain obvious. If digest pinning is used, the digest and the tag must both be updated together, and the previous digest recorded as the rollback target.

## 55.7 Relationship to the upstream rule

§52 requires that multi-container applications be translated from the current upstream release definition. This section adds one constraint: the translation must carry exact version tags, not the floating tags that some upstream Compose files use.

```text
upstream release
        |
read Compose file
        |
replace floating tags with exact release tags
        |
record pins in service entry and this table
        |
deploy
```

---

# 56. Host Network Link Failure

## 56.1 Symptom

The host disappears from the LAN and from Tailscale at the same time. Clients see:

```text
ping: 100% packet loss
arp: 192.168.1.102 dev eno1 INCOMPLETE
ssh: connect to host 192.168.1.102 port 22: No route to host
```

Because ARP cannot resolve, the failure is at or below layer 2. It is not a
container, Caddy, UFW, or systemd problem.

## 56.2 Diagnose

On a working machine on the same LAN:

```bash
ip neigh show 192.168.1.102
arp-scan --localnet
nmap -Pn -p 22,80,443 192.168.1.102
```

If the host is absent from `arp-scan` and every other LAN device still answers,
the host is offline. Do not restart containers; they are not the cause.

On the host (console, or once it returns), the kernel log names the real fault:

```bash
journalctl -k --since "-1h" | grep -E "Link is (Up|Down)|carrier"
journalctl --since "-1h" | grep -E "Lost carrier|Gained carrier|DHCP lease"
ethtool enp2s0 | grep -E "Speed|Duplex|Link detected|Supported link modes|Advertised link modes"
```

A flap looks like this:

```text
01:03:44 enp2s0: Lost carrier / Link is Down / DHCP lease lost
01:11:50 enp2s0: Gained carrier / Link is Up - 100Mbps/Full
01:11:50 enp2s0: DHCPv4 address 192.168.1.102/24 acquired from 192.168.1.1
```

The host did not reboot. `uptime` keeps counting through the outage, and every
Quadlet comes back by itself once the carrier returns.

## 56.3 Interpret link speed

`Supported link modes` lists what the NIC can do. `Advertised link modes` lists
what it is actually offering after autonegotiation, and the `Link partner
advertised link modes` block shows the switch side.

```text
Supported:  10/100/1000baseT
Advertised: 10/100baseT only
Partner:    10/100baseT only
Speed:      100Mb/s
```

Both ends offering only 10/100 while the NIC supports 1000 means the cable is
using two pairs instead of four, or the switch port is 100 Mbit. This is a
physical fault. Replace the cable with a full four-pair Cat5e/Cat6 patch lead,
then confirm:

```bash
ethtool enp2s0 | grep -E "Speed|Duplex"
# Speed: 1000Mb/s
# Duplex: Full
```

A marginal cable explains both the 100 Mbit negotiation and an occasional link
flap, so fix the cable before investigating anything else.

## 56.4 Rules

```text
do not reboot or restart services while the link is down; wait for carrier
do not assume a container restart caused the outage; check the kernel log
if ARP is INCOMPLETE, the problem is physical or the host is powered off
if the host is a VM, use the hypervisor console instead of the LAN
record the flap window in the change log so unrelated restarts are not blamed
```

After the carrier returns, re-run the §46 validation checklist. All units should
report `active` with `RestartCount=0` and the Woodpecker agent should re-register
with the same agent ID.

## 56.5 Incident 2026-11-10

```text
01:03:44  enp2s0 lost carrier, DHCP lease lost, host vanished from LAN and tailnet
01:11:50  carrier regained after the Ethernet cable was reseated
          DHCP re-acquired 192.168.1.102/24
          all six Quadlets active, RestartCount=0
          Woodpecker agent re-registered as agent ID 4
          Zot: /v2/ 401 anonymous, catalog 200 authenticated, data intact
```

Cause: loose Ethernet cable. Nothing in the service restart caused it, and no
service needed manual recovery.

Open item: the link still negotiates 100Mb/s because both ends advertise only
10/100 while the RTL8111 supports 1000baseT. The installed cable is a two-pair
lead. Replace it with a full four-pair Cat5e/Cat6 cable to reach 1Gb/s and to
remove the remaining marginal-cable risk.

## 56.6 Thermal headroom

Netdata's first hour on the host recorded a package temperature of 91 °C against
a kernel-declared maximum of 86 °C, with idle readings of 75–80 °C. The hwmon
collector raised the warning itself:

```text
temperature_coretemp-isa-0000_temp1_Package_id_0
  transitioned from 'clear' to 'warning'
  input 91.000000 > maximum 86.000000
```

At idle on an i7-2630QM this is not normal. It points at dried thermal paste, a
blocked fan or a dust-clogged heatsink in a 2011 laptop chassis. Resolve it
before adding workloads that sustain load (Immich ML inference, Jellyfin
transcoding). Check with:

```bash
for f in /sys/class/hwmon/hwmon*/temp*_input; do
  printf '%s %s\n' "$f" "$(cat "$f")"
done
```

SMART attribute 190 (Airflow_Temperature_Cel) peaked at 49 °C, which is warm but
inside the drive's own thresholds. The CPU is the component at risk, not the disk.

---

# 57. Change Log

## 2026-11-11 — Kernel-level enforcement enabled (BPF LSM + kprobe APIs)

Stage 27 was expanded from kprobe-only to two in-kernel enforcement layers.
The constraint from the morning still holds: **no GRUB change**.

```text
LSM             20-enforce-host-integrity.yaml moved from optional/ back to
                policies/; bpf is already in /sys/kernel/security/lsm on the
                stock kernel, so no lsm= parameter and no reboot
kprobe          15-enforce-container-kernel-apis.yaml adds container-scoped
                EPERM for ptrace, kexec_load, reboot, perf_event_open,
                open_by_handle_at, swapon, add_key, keyctl
allowlist       PROCESS_KPROBE + PROCESS_LSM
GRUB            still 0 lsm= occurrences in grub.cfg
```

Verified:

```text
LSM              printf 'x' | sudo tee /proc/sys/kernel/core_pattern -> EACCES
                 printf 'x' | sudo tee /proc/sys/kernel/modprobe     -> EACCES
                 PROCESS_LSM events in the JSON sink
kprobe host      ptrace/kexec_load/add_key/keyctl succeed; perf_event_open
                 and open_by_handle_at return EFAULT; swapon returns ENOENT
kprobe container all eight return EPERM (privileged container, /root/t probe)
policies         four loaded: 10, 15, 20, 30
containers       9 rootless + tetragon all up; a fresh `podman run` succeeds
checks           check-pins 50/50, check-boot PASS 0 warnings, dpkg clean,
                 0 failed units, tetragon NRestarts=0
```

The namespace policy (`mount`, `unshare`, `setns`) was tested and archived. Each
one broke every container start because crun makes those calls after entering
the container PID namespace, so `Pid NotIn host_ns` cannot separate the runtime
from the workload. Evidence and the archived file are in §31.4.

A side effect of the earlier LSM-off probe was repaired: `kernel.core_pattern`
had been left at `x`. Tetragon was stopped briefly, the value restored to the
distribution default `core`, and the LSM hook re-armed. The new policy now makes
that knob read-only to everyone, root included.

Reboot verification (2026-11-12 20:36): all four policies auto-loaded with
`NRestarts=0`; a `core_pattern` write still returned `EACCES`; and the container
syscall probe still returned `EPERM` for all eight calls. The enforcement is
persistent configuration, not a hand-applied runtime state.

## 2026-11-11 — Boot recovery, kprobe-only Tetragon, desktop-to-server cleanup

The host had panicked on boot because `initrd.img-7.0.0-43-generic` did not
exist. Root cause and fix:

```text
root cause    nvidia-dkms-open 615.71.09 failed to build against kernel 7.0.0
              (struct cxl_dev_state incomplete type). The linux-image postinst
              runs /etc/kernel/postinst.d/dkms, which exited 1, so the image
              postinst aborted before update-initramfs. /boot/vmlinuz-7.0.0-43
              existed with no matching initrd, and /boot/initrd.img pointed at
              the missing file.
recovery      generated initramfs for 42 and 43, verified ahci/libahci and
              fsck.ext4 are present, ran update-grub. GRUB now has a 43 entry.
prevention    ~/bin/check-boot.sh fails if any installed kernel lacks an
              initramfs, if ahci is missing, if dpkg --audit is non-empty, or if
              the boot symlinks are broken.
```

NVIDIA was removed rather than repaired. The GPU is a GeForce GT 540M (Fermi,
2011); Fermi is unsupported by NVIDIA's open kernel modules, and the driver was
not loaded (the Intel iGPU drives the display). Purging `nvidia-*`, `libnvidia-*`
and `dkms` removed the only DKMS module on the host, so kernel updates can no
longer be blocked by a module build.

Runtime security was reduced to kprobe-only:

```text
active policies   10-enforce-container-exec, 30-monitor-homelab
archived          20-enforce-host-integrity -> /srv/homelab/data/tetragon/optional/
GRUB              no lsm= parameter (0 occurrences in grub.cfg)
allowlist         PROCESS_KPROBE only
enforcement       container exec /tmp -> rc=126; host exec /tmp -> OK;
                  bpftool in privileged container -> EPERM
```

The LSM policy was dropped because it coupled runtime security to a hand-written
`lsm=` list. The boot failure was unrelated to LSM, but removing that coupling
removes a second boot-time failure mode. The comparison is in §31.9.

**Superseded later the same day:** the LSM policy was re-enabled without a
`lsm=` parameter after `bpf` was confirmed to be in the kernel's default LSM
list, and a second kprobe policy added the remaining kernel-API denials. See the
entry above.

Desktop-to-server cleanup (this host was previously a desktop):

```text
removed        gdm3, gnome-shell, ubuntu-session, GNOME extensions, mutter,
               nautilus, LibreOffice, Evolution Data Server, PipeWire/PulseAudio,
               apport/whoopsie, cups/cups-browsed, avahi, ModemManager,
               packagekit, udisks2, open-vm-tools, open-iscsi, multipath-tools,
               mdadm, lxd-installer
SSSD           removed after regenerating PAM with pam-auth-update and deleting
               the `sss` entries from /etc/nsswitch.conf; fresh SSH login and
               passwordless sudo verified afterwards
snapd + LXD    LinuxMin VM and the LXD snap removed (~13 GB), then snapd and
               core26 removed; no snaps remain
i386           all i386 packages removed and the foreign architecture dropped
rc packages    38 config-only remnants purged
kernels        old 14/22/27/34/38 packages purged; 42 and 43 remain
crash dumps    /var/crash cleared
network        systemd-networkd-wait-online overridden to drop netplan's `--dns`
               wait, which timed out on every boot since 2026-07-27
```

Result: `dpkg --audit` empty, no failed units, `~/bin/check-boot.sh` passes with
0 warnings, `~/bin/check-pins.sh` is 50/50, and disk use dropped from 68 GB to
51 GB.

## 2026-11-10 — Runtime security: Tetragon replaces Falco

Stage 27 was rebuilt around Tetragon v1.8.0. Falco was deployed, measured, and
removed:

```text
Falco 0.45.2            out-of-band userspace evaluation; async responders
                        custom tmpfs rule never fired: container.id is empty on
                        upper-layer execve events
Tetragon v1.8.0         BPF at the hook point; Override returns an error to the
                        caller from inside the kernel
```

Design recorded in §31:

```text
rootful exception       /etc/containers/systemd/tetragon.container
                        --privileged --pid=host --cgroupns=host, Network=none
kprobe Override         exec from /tmp, /dev/shm, /var/tmp, /run/shm -> EACCES
                        init_module, finit_module, bpf(2) -> EPERM
LSM Override            file_permission on core_pattern, modprobe,
                        uevent_helper, *release_agent -> EACCES
monitor policy          security_file_open on control-plane config and secrets
export allowlist        PROCESS_KPROBE + PROCESS_LSM only (host exec noise is
                        ~5k/min from a udev/nvidia-modprobe retry loop)
```

Verified before the reboot:

```text
container exec /tmp        rc=126 Permission denied
container exec /dev/shm    rc=126 Permission denied
container exec /root       succeeds (negative control)
host exec /tmp             succeeds (host_ns excluded)
bpftool in privileged ctr  Operation not permitted
insmod in privileged ctr   Operation not permitted
host insmod                Invalid module format (EINVAL, not EPERM)
event sink                 57 KPROBE_ACTION_OVERRIDE, 54 KPROBE_ACTION_POST
```

BPF LSM activation is one GRUB change plus one reboot:

```text
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash lsm=lockdown,capability,landlock,yama,apparmor,ima,evm,bpf"
backup at /etc/default/grub.bak.2026-11-10
```

After the reboot, `cat /sys/kernel/security/lsm` must contain `bpf`;
`20-enforce-host-integrity.yaml` then loads and a write to
`/proc/sys/kernel/core_pattern` returns `Permission denied`.

**Superseded 2026-11-11:** the `lsm=` parameter was removed to decouple runtime
security from the boot path. The LSM policy itself was later re-enabled without
the parameter, because `bpf` is already in the kernel's default LSM list; see the
two 2026-11-11 entries and §31.3/§31.9.

Also in this change:

```text
Falco removed          unit, /srv/homelab/data/falco, image
pin gate                ~/bin/check-pins.sh now checks rootless + rootful
                        45 + 5 = 50 tests, negative-tested with redis:latest
Alloy                   two batched pipelines: caddy_access, tetragon
OpenObserve             `tetragon` stream populated; query via _search
```

## 2026-11-10 — Observability rebuilt

The book previously prescribed Prometheus + Grafana + Loki + Tempo + Uptime
Kuma. That stack was replaced after measuring the host and testing each
alternative against it:

```text
Netdata v2.12.3        1 container   host metrics, own dbengine
OpenObserve v1.1.2     1 container   logs, metrics, traces; Parquet on local disk
Alloy v1.21.3          1 container   Caddy access logs -> OTLP/HTTP
```

Rejected, with the evidence recorded in §25.1:

```text
SigNoz    5-6 containers, 4 GB minimum, ClickHouse random IO on a spinning HDD
Coroot    unprivileged_bpf_disabled=2 and non-writable tracefs
          -> a privileged agent, which cannot be rootless
Tempo     nothing in this homelab emits OTLP traces yet
```

Verified state:

```text
netdata.homelab.test   302 -> auth.homelab.test   (forward-auth applied)
observe.homelab.test   302 -> auth.homelab.test   (forward-auth applied)
netdata health         healthy, 702 charts, sensors and disk_space present
openobserve            /healthz 200, authenticated streams API 200
alloy                  tailing /var/log/caddy/access.log
log path               request -> caddy_access stream, retrieved via _search
~/bin/check-pins.sh    45 tests, 45 passed (eight Quadlets)
```

Failure modes found during bring-up, now documented rather than rediscovered:

```text
OpenObserve root password policy   upper+lower+digit+special, or it panics
Environment= in a Quadlet          appears in journald -> EnvironmentFile 0600
Caddy global `log`                 configures a runtime logger, not access logs
                                   access logs need `log <name>` per site
OpenObserve stats.doc_num          counts flushed Parquet, not WAL -> use _search
OpenObserve _search                rejects open-ended ranges -> pass start/end
Netdata rootless                   no apps.plugin, no cgroup charts
                                   -> host metrics only, not per-container
forward-auth 200 from a browser    live authelia_session cookie -> SSO passthrough
                                   not a missing gate; probe with no cookies
```

§25–§30, §50, §51 and §55 were rewritten to match. §56.6 records the 91 °C CPU
package temperature observed during the first hour of monitoring.

## 2026-11-10 — Stage 20 policy gates

```text
pipeline 7 (push, a2af825) green: 12/12 steps
  new steps: policy-data, policy
  new files: policy/{pinning,referrers,sbom,vuln}.rego, policy/pins.json,
             policy/check.sh
SBOM model changed: pushed tag sbom-<sha> -> OCI 1.1 referrer via `oras attach`
  one `oras discover` now answers both "signed?" and "has SBOM?"
host enforcement: ~/bin/check-pins.sh, 30/30 on the six live Quadlets
```

Design decisions, recorded in §24:

```text
Conftest only                     no Kubernetes, so Kyverno has no target
one ruleset, three parsers        dockerfile / yaml / ini for the same pin rules
duplicate referrers warn          rebuilds of an unchanged digest accumulate them
CRITICAL-with-fix denies          HIGH-with-fix warns; unfixed CRITICAL reports
```

Every rule was negative-tested before it was trusted:

```text
floating tag, bare major, no tag, unapproved base   -> deny
no signature, no SBOM, empty SBOM                   -> deny
duplicate signature or SBOM                         -> warn
CRITICAL with a fixed version                       -> deny
```

The host check was also negative-tested: injecting `caddy:latest` and
`redis:7` into a scratch unit directory makes it exit 1.

## 2026-11-10 — Supply-chain pipeline

```text
BM6/supply-chain-demo (Forgejo id 3) activated in Woodpecker
pipeline 6 (push, 1e4a86f) green: 10/10 steps
artifacts in Zot:
  image    registry.homelab.test/ipsix/supply-chain-demo:<sha>
           sha256:7a2b07f317925f5b59a8be0de309247982b0ca4ef40b5458497bc4498ec32446
  SBOM     <repo>:sbom-<sha>  artifactType application/spdx+json, 2.35 MB
           (superseded: now an OCI 1.1 referrer, see the Stage 20 entry above)
  signature sigstore bundle referrer application/vnd.dev.sigstore.bundle.v0.3+json
```

Fixes made during bring-up, all now encoded in §16–§23:

```text
clone plugin pinned v1.6.1 -> 2.11.0     v1.x does not read CI_REPO_CLONE_URL
syft/cosign moved to entrypoint:         distroless images have no /bin/sh
osv-scanner called as /osv-scanner       not on PATH in its image
cosign auth via DOCKER_CONFIG=.docker    registry flags do not accept env://
build step writes .docker/config.json    after push, so creds stay out of context
Dockerfile pulls perl-base forward       removes 3 CRITICAL CVEs, gate now honest
Flask dev server -> gunicorn             clears the blocking Semgrep finding
```

Policy recorded in §18: HIGH is report-only, and only unfixed CRITICAL gates the
pipeline. Trivy currently reports zero unfixed CRITICAL, so the gate is live
rather than cosmetic.

## 2026-11-10 — Zot registry and link failure

```text
Zot v2.1.23 deployed, htpasswd + Authelia OIDC, no anonymous access
build book §13 rewritten for Zot
host link flap traced to a loose Ethernet cable (§56)
all six Quadlets active after carrier returned, agent re-registered as id 4
```
