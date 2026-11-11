# Home Server Setup, Operations, and Reprovisioning Playbook

**Target:** `homelab`  
**Audit date:** 2026-11-11  
**Evidence:** live read-only SSH audit of `ssh homelab`, [homelab-master-build-plan.md](/home/ipsix/Desktop/homelab/homelab-master-build-plan.md), and [homelab-session-so-far.json](/home/ipsix/Desktop/homelab/homelab-session-so-far.json)

> This is an implementation record, not a replacement architecture proposal. It separates facts observed on the server from historical records and unknowns. Secrets, password hashes, private keys, and bearer credentials are intentionally omitted.

## Contents

1. [Evidence and status conventions](#1-evidence-and-status-conventions)
2. [Chronological implementation record](#2-chronological-implementation-record)
3. [Current host baseline](#3-current-host-baseline)
4. [Runtime and storage](#4-runtime-and-storage)
5. [Services](#5-services)
6. [Proxy, TLS, and authentication](#6-proxy-tls-and-authentication)
7. [Networking and hardening](#7-networking-and-hardening)
8. [Observability and runtime security](#8-observability-and-runtime-security)
9. [Operations](#9-operations)
10. [Reprovisioning procedure](#10-reprovisioning-procedure)
11. [Troubleshooting and recovery](#11-troubleshooting-and-recovery)
12. [Known gaps and verification queue](#12-known-gaps-and-verification-queue)

## 1. Evidence and status conventions

- **Verified current:** observed during the 2026-11-11 read-only SSH audit.
- **Historical:** stated in the supplied session export or build book, but not necessarily still present.
- **Superseded:** a historical state replaced by a later state.
- **Unknown:** not available in the supplied records and not safely inferable.
- Commands below are either observed in the session history, directly reproduce the current configuration, or are clearly labelled as a recommended verification command. They are not claims that every command was historically executed.

The local shell used for this audit was a different computer (`silk-dome`, Dell Latitude E5540). All server facts in this book come from the explicit `ssh homelab` audit, not from that workstation.

## 2. Chronological implementation record

The session export gives UTC timestamps for the following user-requested milestones. It does not contain a complete, reliable shell transcript for every command, so exact historical command lines are only reproduced where the current files or export support them.

### 2.1 2026-11-09: baseline and image policy

The build book was reviewed and updated to require immutable, readable image tags rather than floating tags such as `latest`. The recorded policy is:

1. choose a current stable patch release;
2. scan it before adoption;
3. use a supported production variant;
4. record a deliberate update and rollback tag.

The current Quadlets verify this policy for the running application containers. The old stopped Authelia containers still use `authelia:latest`; they are historical leftovers and should not be used for deployment.

### 2.2 2026-11-09: Caddy

Caddy was deployed as a rootless Quadlet on the `proxy` network. It owns host ports 80 and 443, uses its internal CA (`tls internal`), persists data/configuration/logs under `/srv/homelab/data/caddy`, and has a health check against its local admin API.

### 2.3 2026-11-09: Syncthing removal and Authelia

The user requested complete Syncthing removal and Authelia in front of hosted services where appropriate. No Syncthing container or current Quadlet was found in the audited state. Authelia is rootless, bound to `127.0.0.1:9091`, and reachable to Caddy over `proxy`.

The live configuration uses file authentication, Argon2id password storage, two-factor default access control, a bypass for `auth.homelab.test`, filesystem notifications, SQLite storage, and OIDC clients for Forgejo and Zot. This OIDC configuration supersedes the older in-file comment saying that OIDC was not yet configured.

### 2.4 2026-11-09: Forgejo replacement and OIDC

The old Forgejo version and data were removed without a backup at the user's direction, then Forgejo was redeployed as the pinned `17.0.1-rootless` image. The current Quadlet uses `UserNS=keep-id:uid=1000,gid=1000`, binds `/srv/homelab/data/forgejo`, joins `proxy` and `internal`, and trusts the Caddy internal CA.

Authelia OIDC was then integrated with Forgejo. The live Authelia configuration contains the Forgejo redirect URI `https://git.homelab.test/user/oauth2/authelia/callback`; the actual client secret is deliberately not recorded here.

### 2.5 2026-11-10: Woodpecker CI

Woodpecker server and agent were added as pinned `v3.20.1` rootless Quadlets. The server uses SQLite, Forgejo integration, a gRPC endpoint on the `ci` network, and a secret file for the agent and gRPC credentials. The agent talks to the rootless Podman socket at `/run/user/1000/podman/podman.sock`.

### 2.6 2026-11-10: Zot registry

Zot was added as `ghcr.io/project-zot/zot:v2.1.23`. It persists registry content and configuration under `/srv/homelab/data/zot`, uses its own OCI challenge/authentication, and has an Authelia OIDC provider. Caddy intentionally does not apply forward-auth to the registry route because OCI clients need a `401` challenge rather than an HTML redirect.

### 2.7 2026-11-10: connectivity and observability

The session records an Ethernet reconnection followed by successful Zot operation. The chosen observability stack became Netdata plus OpenObserve plus Grafana Alloy. OpenObserve initially was reachable directly; the later live Caddyfile now imports Authelia forward-auth for `observe.homelab.test`, while OpenObserve retains its own login.

Alloy currently ships Caddy access logs and Tetragon JSON logs to separate OpenObserve streams. The historical plan mentions Prometheus, Grafana, Loki, Tempo, Uptime Kuma, and other tools, but none of those containers was present in the current container inventory; they are not documented as installed.

### 2.8 2026-11-10 to 2026-11-11: runtime security and boot recovery

Falco was evaluated for prevention and blocking. The session then moved toward Tetragon for kernel-level enforcement. A kernel panic was reported. The user later verified from a Live USB that the newest kernel lacked its initramfs and required modules; restoring them and regenerating GRUB resolved booting.

The user explicitly requested that Tetragon runtime security remain separate from GRUB and avoid unnecessary LSM changes. The current host has a rootful `/etc/containers/systemd/tetragon.container` file, but no running Tetragon container appeared in the rootless user container list and no generated user unit was found. The exact current enforcement state requires further verification and is therefore not asserted here.

## 3. Current host baseline

Verified:

```text
hostname: homelab
model: Toshiba Satellite P750
OS: Ubuntu 26.04.1 LTS (Resolute Raccoon)
kernel: 7.0.0-42-generic
architecture: x86_64
user: ipsix (uid/gid 1000)
LAN: 192.168.1.102/24
interface: enp2s0
gateway: 192.168.1.1
Tailscale: tailscale0, 100.117.235.97/32
```

The build book records an Intel Core i7-2630QM, 4 cores/8 threads, 16 GiB RAM, and a 500 GB HDD. CPU and memory were not re-read in the final SSH command; retain those values as historical until reverified with `lscpu`, `nproc`, and `free -h`.

Storage is one 465.8 GB disk, with an ext4 root filesystem also backing `/var/lib/containers/storage/overlay`. The audited filesystem reported 458 GB total, 51 GB used, and 384 GB free. SMART overall health passed, with a historical airflow-temperature attribute warning. The build book separately warns about prior ATA/UNC and CRC errors; keep off-host backups.

## 4. Runtime and storage

### 4.1 Rootless Podman and Quadlet

Podman 5.7.0 is installed. The application containers run as user `ipsix`; generated user units are active under `systemd --user`. `loginctl` reports `Linger=yes`, allowing the user service manager to remain active without an interactive login.

Quadlet source files are under:

```text
/home/ipsix/.config/containers/systemd/
```

Persistent application state is under:

```text
/srv/homelab/data/
```

The normal lifecycle is:

```bash
systemctl --user daemon-reload
systemctl --user start <service>.service
systemctl --user enable <service>.service
systemctl --user restart <service>.service
systemctl --user status <service>.service
journalctl --user -u <service>.service -e --no-pager
```

After changing a Quadlet, reload the user manager and restart the generated unit. Use `podman inspect`, `podman logs`, and the service health state to verify the result.

### 4.2 Networks

Verified Podman networks:

| Network | Purpose | Members observed |
|---|---|---|
| `proxy` | Caddy-facing service network | Caddy, Authelia, Forgejo, Netdata, OpenObserve, Woodpecker server, Zot, Alloy |
| `ci` | CI server/agent and pipeline network | Woodpecker server and agent |
| `internal` | Forgejo internal segmentation | Forgejo |
| `podman` | Default Podman bridge | runtime default |

### 4.3 Directory and permission rules

The audited service tree is `/srv/homelab/data`. Secret files are generally `0600` and owned by `ipsix`; public configuration is owned by `ipsix` with restrictive group permissions where appropriate. Examples verified:

```text
authelia/secrets/*                 0600
woodpecker/*_secret                0600
zot/oidc-credentials.json         0600
zot/session-keys.json              0600
zot/htpasswd                       0640
zot/config.json                    0640
```

Do not copy secret files into Git, this documentation, container arguments, or shell history. Generate new secrets during reprovisioning.

## 5. Services

### 5.1 Caddy

- Image: `docker.io/library/caddy:2.11.9`
- Networks: `proxy`
- Host exposure: `0.0.0.0:80`, `0.0.0.0:443`
- Data: `/srv/homelab/data/caddy/{Caddyfile,data,config,logs}`
- Health: `http://127.0.0.1:2019/config/`

The complete live routing policy is in `/srv/homelab/data/caddy/Caddyfile` on the server. Its routes are summarized in [INFRASTRUCTURE-INVENTORY.md](/home/ipsix/Desktop/homelab/INFRASTRUCTURE-INVENTORY.md). The Caddyfile uses `tls internal`, JSON access logging, rolling logs (10 MiB, five files, seven days), and a forward-auth snippet pointing to `authelia:9091`.

### 5.2 Authelia

- Image: `docker.io/authelia/authelia:4.39.28`
- Network: `proxy`
- Host exposure: `127.0.0.1:9091`
- Data/config: `/srv/homelab/data/authelia/{config,data,secrets}`
- Health: `/api/health`

The live configuration is `/srv/homelab/data/authelia/config/configuration.yml`, with users in `users_database.yml`. It uses a templated configuration and secret files for session, storage encryption, and reset-password JWT secrets. The OIDC private key, OIDC HMAC secret, user password hash, and client hashes are not reproduced.

To reset a password, use the supported Authelia CLI command inside the pinned container and write the resulting hash to the user database, preserving its ownership and permissions. Verify with a test login; do not record the plaintext password or hash in this repository.

### 5.3 Forgejo

- Image: `codeberg.org/forgejo/forgejo:17.0.1-rootless`
- Networks: `proxy`, `internal`
- Data: `/srv/homelab/data/forgejo`
- Native application port: 3000; SSH port is exposed by the image but no host publish was present in the Quadlet
- Health: `http://127.0.0.1:3000/`

The container uses keep-id mapping to host uid/gid 1000, mounts the Caddy root CA, and adds `/etc/hosts` entries for the internal homelab names. Public access is through `https://git.homelab.test`; Forgejo retains native login while OIDC is configured as an identity provider.

### 5.4 Woodpecker

Server and agent both use `v3.20.1`.

Server:

- Networks: `ci`, `proxy`
- UI: `:8000`
- gRPC: `:9000` inside `ci`
- State: `/srv/homelab/data/woodpecker/server`
- Database: SQLite at `/var/lib/woodpecker/woodpecker.sqlite`
- Forgejo URL: `https://git.homelab.test`

Agent:

- Network: `ci`
- State: `/srv/homelab/data/woodpecker/agent`
- Secret: `/srv/homelab/data/woodpecker/agent_secret`
- Podman socket: `/run/user/1000/podman/podman.sock`
- Pipeline network: `ci`
- Workflow limit: 2, as recorded in the Quadlet

The server uses a Forgejo OAuth client secret and agent/gRPC secret files. Regenerate these for a new machine.

### 5.5 Zot

- Image: `ghcr.io/project-zot/zot:v2.1.23`
- Network: `proxy`
- Native port: 5000
- Data: `/srv/homelab/data/zot/registry`
- Config: `/srv/homelab/data/zot/config.json`
- Route: `https://registry.homelab.test`

The current JSON enables deduplicated storage, garbage collection, search, UI, Prometheus metrics, htpasswd, and an Authelia OIDC provider. The live repository policy grants user `ipsix` read/create/update/delete. The registry route must remain OCI-challenge-compatible; do not put Caddy forward-auth in front of it.

### 5.6 Netdata

- Image: `docker.io/netdata/netdata:v2.12.3`
- Network: `proxy`
- Route: `https://netdata.homelab.test`
- State: `/srv/homelab/data/netdata/{config,lib,cache}`
- Host visibility: host PID and cgroup namespaces; read-only `/proc`, `/sys`, `/`, and identity/time files

It is not published directly on a host port. Caddy and Authelia provide the access boundary.

### 5.7 OpenObserve

- Image: `public.ecr.aws/zinclabs/openobserve:v1.1.2`
- Network: `proxy`
- Native port: 5080
- Data: `/srv/homelab/data/openobserve`
- Retention: seven days
- Mode: single-node local mode; telemetry disabled; Prometheus enabled

Credentials are supplied with `openobserve.env`, which is not reproduced. The current route is protected by Caddy forward-auth and OpenObserve's own login.

### 5.8 Grafana Alloy

- Image: `docker.io/grafana/alloy:v1.21.3`
- Network: `proxy`
- Config: `/srv/homelab/data/alloy/config.alloy`
- State: `/srv/homelab/data/alloy/data`
- Sources: Caddy access logs and Tetragon JSON logs
- Destination: OpenObserve OTLP/HTTP, streams `caddy_access` and `tetragon`

The live config contains an encoded authorization value. It is not copied here; rotate it if it was ever exposed outside the server.

### 5.9 Tetragon and Falco

Falco was a historical evaluation/replacement candidate. No Falco container was present in the current rootless list. A rootful Tetragon Quadlet exists at `/etc/containers/systemd/tetragon.container`, but the final running/enforcement state was not established by the audit. Verify it separately before claiming active blocking.

## 6. Proxy, TLS, and authentication

Current routes:

| Hostname | Backend | Auth behavior |
|---|---|---|
| `auth.homelab.test` | Authelia | bypass; portal must remain reachable |
| `homelab.test` | Caddy response | Authelia forward-auth |
| `test.homelab.test` | Caddy response | Authelia forward-auth |
| `git.homelab.test` | Forgejo | native/OIDC application login; no Caddy forward-auth in current file |
| `ci.homelab.test` | Woodpecker | forward-auth except `/api/hook*` and `/healthz` |
| `registry.homelab.test` | Zot | Zot's own 401/OIDC/htpasswd auth |
| `netdata.homelab.test` | Netdata | Authelia forward-auth |
| `observe.homelab.test` | OpenObserve | Authelia forward-auth plus OpenObserve login |

TLS is local-only Caddy internal CA. A client such as the user's laptop (`ip6`) must trust the exported Caddy root CA to avoid browser warnings. Never distribute a private key; distribute only the CA certificate through a trusted channel.

## 7. Networking and hardening

### 7.1 SSH

Verified effective SSH settings:

```text
port 22
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
kbdinteractiveauthentication no
maxauthtries 6
```

`x11forwarding yes` and `allowtcpforwarding yes` remain enabled. They are not stronger hardening defaults and should be reviewed if tunnelling/X11 are not required.

### 7.2 UFW

Verified state: active, default incoming deny, outgoing allow, routed deny, logging low.

LAN-only inbound rules:

```text
22/tcp
80/tcp
443/tcp
192.168.1.102:53/tcp and udp
8443/tcp
8445/tcp
2222/tcp
8000/tcp
```

The purpose of 8443, 8445, and some direct application ports is not established by the supplied records. Verify their consumers before retaining them. The 2222 rule is documented as Forgejo SSH, although the current Forgejo Quadlet does not publish a host port; this is a current-state discrepancy.

### 7.3 Tailscale and DNS

Tailscale is present with `tailscale0`. The build book describes local DNS/Tailscale DNS and `/etc/hosts` as transitional mechanisms. The audited host has LAN DNS firewall rules, but the active DNS service and its configuration were not identified; treat DNS implementation as unknown until inspected.

## 8. Observability and runtime security

The implemented observability path is:

```text
Caddy JSON logs ─┐
                 ├─ Alloy ── OTLP/HTTP ── OpenObserve
Tetragon JSON ───┘
```

Netdata separately reads host metrics through read-only host mounts and host PID/cgroup namespaces.

The boot recovery is a critical operational record: missing initramfs/modules for the newest kernel caused the boot failure according to the user's investigation, not a verified Tetragon causality finding. Recovery involved a Live USB, restoring the missing components, and regenerating GRUB. The exact commands were not preserved in the supplied records and must not be invented.

## 9. Operations

### 9.1 Daily status

```bash
ssh homelab
podman ps -a
systemctl --user --failed
systemctl --user list-units --type=service --state=running
sudo ufw status verbose
df -hT
```

### 9.2 Logs and health

```bash
systemctl --user status caddy.service
journalctl --user -u caddy.service -e --no-pager
podman logs --tail 200 caddy
podman healthcheck run caddy
```

Repeat for the affected service. Prefer the systemd unit as the lifecycle authority and Podman for container-level inspection.

### 9.3 Safe image update

1. Select and record a new exact stable tag.
2. Scan it with the repository's approved vulnerability/SBOM tooling.
3. Back up the service data and copy the current Quadlet to a dated file.
4. Change only the image pin.
5. `systemctl --user daemon-reload && systemctl --user restart <unit>`.
6. Verify health, route, authentication, logs, and dependent services.
7. Roll back to the recorded tag if validation fails.

Never use `latest` for a production Quadlet.

### 9.4 Backups

The supplied records do not show a completed backup system. Back up `/srv/homelab/data` to an independent device, especially Authelia secrets, Forgejo, Woodpecker SQLite/state, Zot registry content/configuration, Caddy CA data, and OpenObserve data. Test restoration, not merely file copying. The single HDD is not a sufficient backup target.

## 10. Reprovisioning procedure

This sequence is reproducible from verified current state while leaving secret values and undocumented historical commands as explicit inputs.

1. Install Ubuntu Server 26.04.1 LTS on the target machine; set hostname `homelab`, a static/reserved LAN address, and an administrative user with uid/gid 1000 where possible.
2. Update the OS, install `podman`, `uidmap`, `slirp4netns`/the distro rootless networking helpers, `crun`, `systemd-container` as required by the release, `ufw`, `openssh-server`, `smartmontools`, and Tailscale. Confirm exact package names on the chosen Ubuntu release.
3. Apply SSH public-key access and verify `sshd -t` before restarting SSH. Disable root/password/keyboard-interactive authentication only after a second key session works.
4. Enable UFW with default deny incoming/allow outgoing. Add only the required LAN rules; do not blindly copy unexplained 8443/8445/8000 rules.
5. Enable rootless user lingering: `sudo loginctl enable-linger ipsix`.
6. Create `/srv/homelab/data` and service subdirectories owned by `ipsix`. Apply `0700`/`0600` to secret directories/files.
7. Create the Podman networks `proxy`, `ci`, and `internal`.
8. Create fresh secrets for Authelia, Woodpecker, Zot, OpenObserve, and OIDC. Do not reuse the values from the original server unless a deliberate recovery requires it.
9. Install the Quadlet files from the audited source pattern under `~/.config/containers/systemd/`. Use the exact image pins listed in the inventory after independently checking that they remain supported and secure.
10. Deploy Authelia and Caddy first. Import the Caddy root CA to clients through a trusted process. Verify `auth.homelab.test` and a protected test route.
11. Deploy Forgejo, configure its URL and OIDC redirect URI, and verify repository creation and clone/push.
12. Deploy Woodpecker server and agent; create the Forgejo OAuth client, install fresh secrets, and run a test pipeline.
13. Deploy Zot; configure htpasswd/OIDC and verify login, push, pull, garbage collection, and registry challenge behavior.
14. Deploy Netdata, OpenObserve, and Alloy. Verify the Caddy and Tetragon streams and seven-day retention.
15. Treat Tetragon as a separate security change. Validate kernel compatibility and boot recovery first; do not couple its deployment to GRUB or unrequested LSM boot parameters.
16. Run the verification checklist below, then update this playbook, [CHANGELOG.md](/home/ipsix/Desktop/homelab/CHANGELOG.md), and [INFRASTRUCTURE-INVENTORY.md](/home/ipsix/Desktop/homelab/INFRASTRUCTURE-INVENTORY.md) with the actual results.

### Reprovisioning verification checklist

- [ ] Hostname, OS, kernel, CPU, RAM, disk, interface, and address recorded.
- [ ] SSH second-session test passed before hardening.
- [ ] UFW rules are minimal and documented.
- [ ] `loginctl` reports `Linger=yes`.
- [ ] All Quadlets use exact image tags.
- [ ] All expected generated user units are active.
- [ ] Caddy health and local CA trust verified.
- [ ] Authelia login and two-factor flow verified.
- [ ] Forgejo native login/OIDC and Git SSH/HTTPS verified.
- [ ] Woodpecker Forgejo webhook and pipeline verified.
- [ ] Zot OCI login/push/pull verified.
- [ ] Netdata and OpenObserve routes require the intended authentication.
- [ ] Alloy receives logs.
- [ ] Backups and a restore test completed.
- [ ] Documentation updated from the final live state.

## 11. Troubleshooting and recovery

### Service will not start

```bash
systemctl --user status <unit>.service
journalctl --user -u <unit>.service -b --no-pager
podman ps -a
podman inspect <container>
```

Check file ownership, secret-file readability, image tag availability, network names, and port conflicts.

### Caddy route returns an error

Check Caddy syntax and logs, then verify the backend is on `proxy` and resolves by container name:

```bash
podman exec caddy caddy validate --config /etc/caddy/Caddyfile
podman logs --tail 200 caddy
podman network inspect proxy
```

For a protected route, test Authelia separately. For Zot, confirm that Caddy is not converting the registry's `401` challenge into forward-auth behavior.

### Browser warns about TLS

Install the Caddy internal root CA on the client OS/browser trust store. Do not bypass the warning permanently and do not install a server private key.

### CI cannot launch pipeline steps

Verify the rootless socket exists and is mounted, the agent is on `ci`, the agent secret matches the server, and the agent can create a test container through the Podman API. Do not expose the Podman socket beyond the intended user.

### Kernel boot failure

Use the Live USB recovery process recorded by the user: inspect the installed kernel and `/boot`, restore the missing initramfs/modules from the installed package state, regenerate boot metadata, and reboot only after verifying the generated files. The exact original commands are not available in the export, so validate each command against the installed kernel rather than copying an unverified recipe.

## 12. Known gaps and verification queue

1. Re-read CPU/RAM and SMART history; the current audit did not re-run all hardware probes.
2. Identify the service behind UFW 8443/8445 and confirm whether 2222/8000 are still needed.
3. Verify whether rootful Tetragon is active and whether it is enforcing or observing only.
4. Inspect the active DNS service and its persistence.
5. Confirm whether Forgejo host SSH is intended; the firewall rule and Quadlet currently disagree.
6. Establish and test off-host backups.
7. Replace any secret or encoded authorization value that may have been exposed in logs, exported history, or source files.
8. Capture exact installation/removal commands for future changes immediately after execution; the supplied history is incomplete for this purpose.
