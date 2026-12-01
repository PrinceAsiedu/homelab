# Homelab Operations Manual

## Building, Operating, and Reprovisioning the `homelab` Server

**Document type:** implementation record, operations runbook, and reprovisioning guide  
**Target host:** `homelab` (`192.168.1.102`, Tailscale `100.117.235.97`)  
**Live audit:** 2026-11-12, 20:36–20:49 UTC, read-only over `ssh homelab`  
**Historical evidence:** `homelab-session-so-far.json` (2026-11-09 → 2026-11-11) and `homelab-master-build-plan.md`  
**Companion documents:** [`CHANGELOG.md`](CHANGELOG.md), [`INFRASTRUCTURE-INVENTORY.md`](INFRASTRUCTURE-INVENTORY.md)

> This is not a new architecture proposal. It reconstructs what was actually built, separates live facts from historical claims, and explains how to rebuild the environment on another machine. Secret values, password hashes, private keys, tokens, and credentials are deliberately replaced with `<REDACTED>` or omitted. The originals remain only on the server.

---

## Contents

1. [How to use this book](#1-how-to-use-this-book)
2. [Architecture at a glance](#2-architecture-at-a-glance)
3. [Chronological implementation record](#3-chronological-implementation-record)
4. [Host baseline and storage](#4-host-baseline-and-storage)
5. [Operating system and package policy](#5-operating-system-and-package-policy)
6. [Host hardening](#6-host-hardening)
7. [Rootless Podman and Quadlet platform](#7-rootless-podman-and-quadlet-platform)
8. [Networking, DNS, and name resolution](#8-networking-dns-and-name-resolution)
9. [Reverse proxy, TLS, and authentication](#9-reverse-proxy-tls-and-authentication)
10. [Forgejo](#10-forgejo)
11. [Woodpecker CI](#11-woodpecker-ci)
12. [Zot OCI registry](#12-zot-oci-registry)
13. [CI/CD supply-chain pipeline](#13-cicd-supply-chain-pipeline)
14. [Observability](#14-observability)
15. [Runtime security with Tetragon](#15-runtime-security-with-tetragon)
16. [Boot integrity and kernel recovery](#16-boot-integrity-and-kernel-recovery)
17. [Auxiliary and undocumented host services](#17-auxiliary-and-undocumented-host-services)
18. [Operations runbook](#18-operations-runbook)
19. [Backup, restore, and disaster recovery](#19-backup-restore-and-disaster-recovery)
20. [Security model and known risks](#20-security-model-and-known-risks)
21. [Technical decisions and trade-offs](#21-technical-decisions-and-trade-offs)
22. [Reprovisioning guide](#22-reprovisioning-guide)
23. [Troubleshooting catalogue](#23-troubleshooting-catalogue)
24. [Living documentation and change control](#24-living-documentation-and-change-control)
25. [Knowledge, documents, and local AI](#25-knowledge-documents-and-local-ai)
26. [Appendices](#26-appendices)

---

## 1. How to use this book

### 1.1 Purpose and scope

This book documents a single physical host that was converted from a laptop into a private DevSecOps platform. It covers:

- the host, its operating system, storage, and hardening;
- the rootless Podman/Quadlet runtime;
- every containerised service and the integrations between them;
- the host services that run outside Podman;
- the CI/CD and supply-chain pipeline;
- observability and runtime security;
- operations, recovery, backups, and reprovisioning.

It does not invent a roadmap. Planned or evaluated components that are not installed (Prometheus, Grafana, Loki, Tempo, Uptime Kuma, Dependency-Track, GUAC, SigNoz, Coroot) are labelled as such and are not described as active.

### 1.2 Evidence and status conventions

Every material statement is tagged in prose or tables using these conventions:

| Tag | Meaning |
|---|---|
| **Verified current** | Observed directly on the live host during the 2026-11-12 audit. |
| **Historical** | Recorded in the session export or build book, but not necessarily present now. |
| **Superseded** | A historical state that was later replaced. Kept for the record, never presented as current. |
| **Unknown / unverified** | The records do not support a claim, or the fact was not re-probed. Do not treat it as true. |
| **Recommended** | A proposed action that has **not** been implemented. |

Exact commands in this book are one of three things:

1. commands recorded in the session history;
2. commands that reproduce the verified current configuration;
3. explicitly labelled verification or recommended commands.

They are not a claim that every line was executed historically in that exact form.

### 1.3 Secret-handling rule

- Never copy secrets, hashes, private keys, tokens, or bearer values into Git, Markdown, chat, shell history, or container arguments.
- Secret material lives in `0600` files or `0700` directories under `/srv/homelab/data`, and is injected through files or `EnvironmentFile=`.
- During reprovisioning, generate **new** secrets. Do not reuse the originals unless you are performing a deliberate disaster recovery.
- Rotating a secret is an infrastructure change: update the consumer and this documentation in the same task.

### 1.4 Documentation is part of the task

A change is not complete until the playbook, changelog, and inventory reflect the verified result. This is the standing rule for this host, not a one-off cleanup:

1. **Before** the change, write down what will change and the rollback target.
2. **After** the change, verify it on the host.
3. **In the same task**, update all three documents:
   - `CHANGELOG.md` — a dated entry: what changed, why, verification performed, rollback target.
   - `HOME-SERVER-PLAYBOOK.md` — the chapter that explains the service or procedure.
   - `INFRASTRUCTURE-INVENTORY.md` — the current-state tables, whenever state changed.

A new service gets a playbook chapter or a clearly marked section in an existing chapter; it never appears only in the changelog. The full process and the review checklist are in [Chapter 24](#24-living-documentation-and-change-control).

---

## 2. Architecture at a glance

### 2.1 Physical and network identity

| Item | Value | Status |
|---|---|---|
| Hostname | `homelab` | verified |
| Hardware | Toshiba Satellite P750, SKU `PSAY3A-02T001` | verified |
| Firmware | BIOS `2.40`, dated 2011-12-15 | verified |
| CPU | Intel Core i7-2630QM, 4 cores / 8 threads, 2.00 GHz | verified |
| Memory | 15 GiB usable RAM | verified |
| Swap | 19 GiB total (`/swap.img` 4 GiB + `/swapfile2` 16 GiB) | verified |
| Disk | `ST500LM021-1KJ152`, 465.8 GB spinning HDD | verified |
| OS | Ubuntu 26.04.1 LTS, x86-64 | verified |
| Kernel | `7.0.0-43-generic` | verified |
| Primary user | `ipsix`, uid/gid 1000 | verified |
| LAN | `enp2s0`, `192.168.1.102/24`, DHCP lease | verified |
| Gateway | `192.168.1.1` | verified |
| Link speed | 100 Mb/s (cable/port limitation, not a driver failure) | verified |
| Tailscale | `tailscale0`, `100.117.235.97/32` | verified |
| Time zone | `Africa/Accra` (GMT, UTC+0) | verified |

### 2.2 Service topology

```text
LAN 192.168.1.0/24                     Tailscale tailnet
        |                                    |
        +---------------+--------------------+
                        |
                 UFW (default deny inbound)
                        |
        +---------------+-------------------------------+
        |                                               |
   Caddy :80/:443 (rootless)                 Host services (not Podman)
        |                                      sshd :22
        +-- auth.homelab.test  -> Authelia :9091 (loopback publish)
        +-- homelab.test       -> static Caddy response (forward-auth)
        +-- test.homelab.test  -> static Caddy response (forward-auth)
        +-- git.homelab.test   -> Forgejo :3000 (native login/OIDC)
        +-- ci.homelab.test    -> Woodpecker server :8000
        |                          (webhook/health paths bypass auth)
        +-- registry.homelab.test -> Zot :5000 (own 401/OIDC/htpasswd)
        +-- netdata.homelab.test  -> Netdata :19999 (forward-auth)
        +-- observe.homelab.test  -> OpenObserve :5080
                                      (forward-auth + native login)
        +-- db.homelab.test       -> pgAdmin :80 (forward-auth, pgAdmin login behind it)
        +-- dns.homelab.test      -> Technitium :5380 (forward-auth, Technitium login behind it)
        +-- chat.homelab.test     -> Open WebUI :8080 (forward-auth)
        +-- sync.homelab.test     -> Syncthing :8384 (forward-auth)

   Laptop silk-dome 192.168.1.104
        +-- Syncthing send-only  ~/Desktop/Books (PDF/Markdown only)
        +-- 22000 tcp/udp, 21027/udp --> Syncthing receive-only
             /srv/homelab/data/knowledge/source/Books

   MacBook M4 192.168.1.101
        +-- Ollama :11434 (qwen3.5:9B) <--- Open WebUI
             generation only; embeddings stay on the server

   DNS :53 on 192.168.1.102 is served by the Technitium container
         (UDP+TCP). Host name resolution uses split DNS: Technitium for
         *.homelab.test, 1.1.1.3/1.0.0.3 for everything else.
                                               |
   Woodpecker agent  <--- gRPC 9000 ---> Woodpecker server
        |
        +--> rootless Podman socket /run/user/1000/podman/podman.sock
        +--> builds and pushes to Zot over the `ci` network

   Caddy JSON access log ----+
   Tetragon JSON event log --+--> Alloy --> OTLP/HTTP --> OpenObserve
```

### 2.3 Container inventory

Fourteen rootless containers run under `ipsix`; one rootful container runs as a deliberate security exception.

| Container | Image pin | Networks | Host exposure | Current state |
|---|---|---|---|---|
| `caddy` | `docker.io/library/caddy:2.11.9` | `proxy` | `0.0.0.0:80`, `0.0.0.0:443` | Up, healthy |
| `authelia` | `docker.io/authelia/authelia:4.39.28` | `proxy` | `127.0.0.1:9091` | Up, healthy |
| `forgejo` | `codeberg.org/forgejo/forgejo:17.0.1-rootless` | `proxy`, `internal` | `192.168.1.102:2222` (SSH) | Up, healthy |
| `woodpecker-server` | `docker.io/woodpeckerci/woodpecker-server:v3.20.1` | `ci`, `proxy` | none published | Up |
| `woodpecker-agent` | `docker.io/woodpeckerci/woodpecker-agent:v3.20.1` | `ci` | none published | Up |
| `zot` | `ghcr.io/project-zot/zot:v2.1.23` | `proxy` | none published | Up |
| `netdata` | `docker.io/netdata/netdata:v2.12.3` | `proxy` | none published | Up, healthy |
| `openobserve` | `public.ecr.aws/zinclabs/openobserve:v1.1.2` | `proxy` | none published | Up |
| `alloy` | `docker.io/grafana/alloy:v1.21.3` | `proxy` | none published | Up |
| `pgadmin` | `docker.io/dpage/pgadmin4:9.19.0` | `proxy`, `data` | none published (behind Caddy) | Up |
| `postgres` | `docker.io/library/postgres:18.7-trixie` | `data` | none published | Up, healthy |
| `technitium` | `docker.io/technitium/dns-server:15.6.2` | `proxy` | `192.168.1.102:53` (tcp+udp), `127.0.0.1:5380` | Up, healthy |
| `open-webui` | `ghcr.io/open-webui/open-webui:v0.13.3` | `proxy` | `192.168.1.102:8080` | Up, healthy |
| `syncthing` | `docker.io/syncthing/syncthing:2.1.7` | `proxy` | `127.0.0.1:8384`, `192.168.1.102:22000` (tcp+udp), `192.168.1.102:21027/udp` | Up, healthy |
| `tetragon` | `quay.io/cilium/tetragon:v1.8.0` | `none` | none; unix socket only | Up (rootful) |

No named Podman volumes exist. All persistent state is bind-mounted from `/srv/homelab/data`.

### 2.4 Dependency summary

| Consumer | Depends on |
|---|---|
| Every vhost | Caddy, Authelia (except Forgejo, Zot, webhook paths) |
| Caddy | `proxy` network, Authelia for forward-auth |
| Authelia | `proxy`, local SQLite, secret files, Caddy CA on clients |
| Forgejo | `proxy` + `internal`, Caddy CA trust, `/srv/homelab/data/forgejo` |
| Woodpecker server | Forgejo OAuth app, SQLite, `ci` + `proxy` |
| Woodpecker agent | server gRPC `:9000`, rootless Podman socket, `ci` |
| Zot | `proxy`, Authelia OIDC discovery, Caddy CA trust, registry storage |
| Alloy | Caddy log directory, Tetragon log directory, OpenObserve |
| OpenObserve | `proxy`, `/srv/homelab/data/openobserve` |
| Netdata | `proxy`, host `/proc`, `/sys`, `/` read-only |
| Open WebUI | `proxy`, local embedding model, remote Ollama `192.168.1.101:11434`, `/srv/homelab/data/open-webui` |
| Syncthing | `proxy`, `/srv/homelab/data/syncthing`, `/srv/homelab/data/knowledge/source/Books` |
| Tetragon | host kernel BTF, securityfs, policy directory, log directory |
| Host services | OS packages and local configuration only |

### 2.5 Trust boundaries

1. **LAN and tailnet are trusted transport, not trusted users.** Administrative UIs are still authenticated.
2. **Caddy is the only public HTTP entry point.** Backends are reachable by container name on `proxy` and are not published on host ports.
3. **Authelia is the human authentication boundary**, implemented as forward-auth plus OIDC.
4. **Zot authenticates machines**, not browsers, using OCI `401` challenges; it must never sit behind forward-auth.
5. **Tetragon is the kernel enforcement boundary**, rootful by design, with no network interface.
6. **Host services bypass Caddy and Authelia** (`code-server`, `legacy-printer-app`). This is the largest current architectural inconsistency; see [Chapter 20](#20-security-model-and-known-risks). The host's own `ollama` was removed on 2026-11-14 ([17.1](#171-ollama--removed-2026-11-14)).

---

## 3. Chronological implementation record

The session export begins on **2026-11-09** and ends on **2026-11-11 12:43 UTC**. The live audit on **2026-11-12** is the source for current state; later entries record changes made directly on the live host. All times below are UTC.

### 3.1 Before 2026-11-09 — foundation (historical, dates unknown)

The build book records earlier stages that are present but whose original execution dates are not in this session export:

- installation of Ubuntu 26.04.1 LTS on the Toshiba laptop;
- host verification (CPU, memory, disk, network, firmware);
- SSH baseline and UFW enablement;
- Podman installation and rootless configuration, including `uidmap`, `slirp4netns`, `crun`, and user lingering;
- creation of the `proxy`, `ci`, and `internal` networks;
- creation of `/srv/homelab/data` and its service subdirectories;
- Tailscale enrollment;
- temporary `*.homelab.test` resolution through `/etc/hosts`.

**Status:** historical. The resulting state is verified; the original dates and exact command lines are unknown. Do not assign dates to these steps.

### 3.2 2026-11-09 — image policy, Caddy, Syncthing removal, Authelia, Forgejo

| Time | Change | Evidence |
|---|---|---|
| 22:09 | Session opened; build book read. | session |
| 22:12 | Image policy changed to pinned, exact stable versions. | session |
| 22:26 | Caddy deployed as a rootless Quadlet. | session |
| 22:34 | Syncthing removed completely; Authelia deployed in front of applicable vhosts. | session |
| 22:45 | Rootless-Quadlet requirement confirmed by the user. | session |
| 22:49 | Forgejo replaced with pinned `17.0.1-rootless`; old version and data removed without backup at the user's direction. | session |
| 23:06 | Authelia OIDC provider and Forgejo client integrated. | session |
| 23:19 | Authelia `ipsix` password reset confirmed. | session |

Key outcomes:

- Caddy `2.11.9` became the only host process on ports 80/443, using `tls internal` and a persistent data directory.
- The old Syncthing unit, Quadlets, container, image, volume, and `/srv/homelab/data/syncthing` were removed. No Syncthing component remains.
- Authelia `4.39.28` became a rootless forward-auth provider with a file user backend, Argon2id hashes, SQLite storage, TOTP, and a `two_factor` default policy.
- The Authelia database was recreated because the previous database was encrypted with a lost key; the old file was backed up first.
- Forgejo was rebuilt from scratch at `17.0.1-rootless` and kept outside forward-auth, using native login plus OIDC.

### 3.3 2026-11-10 — CI, registry, supply chain, observability, Tetragon, boot failure

| Time | Change | Evidence |
|---|---|---|
| 00:11 | Woodpecker CI work started. | session |
| 00:32 | Server and agent deployed; `ci` network; Podman-socket backend; Forgejo OAuth app. | session |
| 00:49 | Zot work started. | session |
| 01:03–01:11 | Host link flap caused by a loose Ethernet cable; no reboot; user reseated it. | session |
| 01:19 | Zot verified working. | session |
| 01:43 | Supply-chain pipeline scaffolding and first green pipeline. | session |
| 02:10 | Policy gate implemented; pipeline 6/7 green; clone-plugin bug fixed. | session |
| 06:51 | Next-stage review. | session |
| 07:19 | Observability options compared. | session |
| 07:44 | Netdata deployed. | session |
| 08:45 | Netdata/OpenObserve access discussion. | session |
| 09:24 | OpenObserve forward-auth behaviour investigated and confirmed working. | session |
| 09:26 | OpenObserve/Alloy path verified end to end. | session |
| 10:10 | Caddy internal CA installed in Firefox on the user's laptop (`ip6`), not on the server. | session |
| 10:27 | Falco deployed and tested. | session |
| 10:42 | User asked for in-line kernel-level blocking; Falco replaced by Tetragon. | session |
| 10:57 | Tetragon deployed rootful with kprobe enforcement. | session |
| 11:23 | BPF LSM boot parameter added; host rebooted and did not return. | session |
| 11:55 | User reported a kernel panic on the physical console. | session |
| 12:03 | Live USB available. | session |
| 14:43 | Live-USB troubleshooting continued. | session |

Key outcomes:

- **Woodpecker** server and agent run at `v3.20.1`, backed by SQLite, with the agent using the rootless Podman socket as its Docker-compatible backend. The agent registers as id 4 with capacity 2.
- **Zot** runs at `v2.1.23` with htpasswd plus Authelia OIDC, no anonymous access, no forward-auth, deduplicated storage, GC, search, UI, and Prometheus metrics.
- **Supply chain:** Forgejo repository `BM6/supply-chain-demo` runs a 12-step Woodpecker pipeline: secret scan, SAST, dependency scan, image build/push, SBOM, vulnerability scan, SBOM publication as an OCI referrer, cosign signing, verification, referrer discovery, and policy gates.
- **Policy gate:** Conftest with four Rego rulesets (pinning, referrers, SBOM content, vulnerability thresholds) plus a host-side Quadlet pin check.
- **Observability:** Netdata for host health, OpenObserve for logs/metrics/traces, Grafana Alloy for shipping Caddy and Tetragon logs over OTLP/HTTP.
- **Falco** was deployed rootful, validated with positive and negative tests, then removed after the user required true in-kernel prevention. Its asynchronous userspace response model could not satisfy that requirement.
- **Tetragon** was deployed rootful with kprobe `Override` enforcement and monitor-only auditing.
- **Boot failure:** after adding `lsm=...` and rebooting, the host did not return.

### 3.4 2026-11-11 — recovery, NVIDIA removal, desktop cleanup, LSM enablement

| Time | Change | Evidence |
|---|---|---|
| 10:34 | User recovered the host from a Live USB and reported the root cause. | session |
| 10:46 | Recovery and cleanup work resumed; `apt upgrade` was blocked on NVIDIA DKMS. | session, `apt` logs |
| 11:12–11:14 | NVIDIA driver/DKMS packages purged. | `apt` history |
| 11:17–11:27 | GNOME, LibreOffice, PipeWire, Nautilus, apport, and related desktop packages purged. | `apt` history |
| 11:27–11:33 | Old kernels and i386 packages removed. | `apt` history |
| 11:45–11:50 | snapd, LXD installer, cups, avahi, ModemManager, packagekit, udisks2, open-vm-tools, iSCSI/multipath/mdadm purged. | `apt` history |
| 12:00 | `lxd-agent-loader` purged. | `apt` history |
| 12:23 | User asked whether the boot failure was Tetragon/LSM or NVIDIA. Answer: NVIDIA DKMS. | session |
| 12:25 | User asked to enable Tetragon's kernel-level protections. | session |

Recovery findings, verified from logs and package state:

- NVIDIA DKMS **615.71.09** failed to build against kernel `7.0.0` because `struct cxl_dev_state` was an incomplete type.
- The `linux-image` post-install script aborted at `/etc/kernel/postinst.d/dkms` **before** `update-initramfs`, leaving `/boot/initrd.img-7.0.0-43-generic` missing.
- The missing initramfs, not Tetragon or BPF LSM, caused the unbootable system.
- After recovery, both kernels 42 and 43 have 67 MiB initramfs images containing `ahci`/`libahci` and `fsck.ext4`.
- GRUB now defaults to kernel 43 with kernel 42 available as fallback.
- The NVIDIA hardware is a Fermi-era GT 540M, unsupported by the open driver; the driver was never loaded because the Intel integrated GPU drives the display. Removal was chosen over repair.

Cleanup outcomes (verified in `apt` history and current package state):

- GNOME/gdm3/session/extensions, mutter, Nautilus, LibreOffice, Evolution Data Server, PipeWire/PulseAudio, apport/whoopsie, cups, avahi, ModemManager, packagekit, udisks2, open-vm-tools, open-iscsi, multipath-tools, mdadm, LXD, snapd, i386 packages, and old kernels 14/22/27/34/38 removed.
- SSSD removed after cleaning PAM and `/etc/nsswitch.conf`; a fresh SSH login and passwordless sudo were verified.
- Root filesystem usage fell from about 68 GB to 51 GB.
- `systemd-networkd-wait-online` fixed with a drop-in that stops waiting for DNS.
- `~/bin/check-boot.sh` added as a mandatory pre-reboot gate.

At 12:25 the user requested enabling Tetragon's kernel-level protection mechanisms. The current audit proves this was completed: the LSM policy is loaded and enforcing.

### 3.5 2026-11-12 — live verification and documentation audit

Read-only audit performed over SSH. Confirmed:

- kernel `7.0.0-43-generic`, boot 20:36 UTC, LSM list includes `bpf`, no `lsm=` in GRUB;
- 10 containers (9 rootless + Tetragon) healthy or running with zero restarts;
- all Quadlet pins pass Conftest (45 rootless + 5 rootful);
- `check-boot.sh` PASS with zero warnings;
- `dpkg --audit` clean; 1,309 packages;
- four Tetragon policies loaded, including the LSM host-integrity policy;
- HTTP route matrix and UFW rules as documented in this book;
- DNS is **not** deployed despite port-53 firewall rules; Technitium data remains from 2026-09-28;
- `code-server` and `legacy-printer-app` are active host services (`ollama` was removed on 2026-11-14);
- PipeWire/WirePlumber packages remain installed and their user units are active again;
- SMART reports `PASSED` but with a high reallocated-event count and CRC errors;
- no automated off-host backup exists.

### 3.6 State transitions that must not be confused

| Topic | Historical state | Current state |
|---|---|---|
| Kernel | `7.0.0-42-generic` during the 2026-11-11 audit | `7.0.0-43-generic` |
| Tetragon | kprobe-only; LSM policy archived; no `lsm=` in GRUB | kprobe **and** LSM enforcement; 4 policies loaded; still no `lsm=` in GRUB because `bpf` is default-on |
| DNS | Technitium designed and configured | **Live**: Technitium 15.6.2 authoritative for `homelab.test`; split DNS on the host and laptop |
| PipeWire | Purged in the 2026-11-11 cleanup narrative | Packages are installed and user units are active |
| Desktop stack | Present at the start of 2026-11-11 | Removed |
| Authelia OIDC | In-file comment says "not configured yet" | OIDC clients `forgejo` and `zot` are live |
| Forgejo | Older version/data removed without backup | `17.0.1-rootless` with native login + OIDC |
| Falco | Deployed and validated | Removed; Tetragon replaced it |

---

### 3.7 2026-11-12 — PostgreSQL and local DNS

- Deployed **PostgreSQL 18.7** (`docker.io/library/postgres:18.7-trixie`) as a rootless Quadlet (`postgres.container`) on a new `data` network (`10.89.3.0/24`), with a `homelab` database and `homelab` user. State lives in `/srv/homelab/data/postgres/data`; the password is in a `0600` env file. No host port is published.
- Deployed **pgAdmin 4 9.19.0** (`docker.io/dpage/pgadmin4:9.19.0`) as `pgadmin.container` on `proxy` + `data`, pre-registered with the PostgreSQL server. Exposed through Caddy at `db.homelab.test` behind Authelia forward-auth.
- Deployed **Technitium DNS Server 15.6.2** (`technitium.container`) on `proxy`, publishing `53:53` on `192.168.1.102` and `5380` on loopback. Replaced the dormant 2026-09-28 data with a fresh tree (old data backed up). Created an authoritative `homelab.test` zone with A records for every vhost. Forwarders `1.1.1.3`/`1.0.0.3`; local DNSSEC validation disabled (upstream validates).
- Enabled split DNS on the host: `systemd-resolved` routes `*.homelab.test` to Technitium and everything else to `1.1.1.3`/`1.0.0.3`. Removed the `/etc/hosts` block for `*.homelab.test` and corrected `127.0.1.1` to `homelab`.
- Added Caddy vhosts `db.homelab.test` and `dns.homelab.test`, both behind Authelia forward-auth.
- Verified: `check-pins.sh` 60/60 rootless + 5/5 rootful; `check-boot.sh` PASS; `dpkg --audit` clean; 0 failed units; 13 containers up; DNS resolution for all `*.homelab.test` names and external names works.

---

### 3.8 2026-11-14 — Knowledge library and local AI front ends

- Deployed four rootless containers on the `knowledge` network (`10.89.4.0/24`): **pgvector** (`pgvector/pgvector:pg18-trixie`), **Open WebUI** (`ghcr.io/open-webui/open-webui:v0.13.3`), **AnythingLLM** (`mintplexlabs/anythingllm:1.19.0`), and **Syncthing** (`syncthing/syncthing:2.1.7`). See [Chapter 25](#25-knowledge-documents-and-local-ai).
- Created `/srv/homelab/data/knowledge/source/Books` as the receive-only sync destination and a new `knowledge` Podman network. App state lives under `/srv/homelab/data/{open-webui,anythingllm,pgvector,syncthing}`; secrets are `0600` env files.
- Paired Syncthing 2.1.7 on `homelab` (receive only, staggered versioning 30 days) with the laptop `silk-dome` (send only). Scope is PDF and Markdown only, enforced by `.stignore` on the laptop. Verified 205 PDFs / 5,994,476,340 bytes with matching SHA-256 checksums and no source modification.
- Added Caddy vhosts `chat`, `llm`, and `sync` behind Authelia forward-auth, plus Technitium A records. Added UFW rules for `8080/tcp`, `3001/tcp`, `22000/tcp+udp`, and `21027/udp`, LAN-only.
- Verified CPU-only embedding (384-dim MiniLM) and Chroma on the non-AVX2 host, pgvector connectivity from AnythingLLM, a full reboot with all 17 containers returning healthy, and the three new HTTPS names resolving and redirecting to the Authelia portal.
- Wired both front ends to the MacBook M4 Ollama at `192.168.1.101:11434` (Ollama `0.40.16`, model `qwen3.5:9B`). Open WebUI uses `OLLAMA_BASE_URL`; AnythingLLM uses `LLM_PROVIDER=ollama` plus `OLLAMA_BASE_PATH`/`OLLAMA_MODEL_PREF`/`OLLAMA_MODEL_TOKEN_LIMIT` in its env file. Embeddings stay local. Verified a real generation through the AnythingLLM provider stack and the effective config in both apps.
- Not yet done: administrator accounts (operator-created) and a real document upload through either UI.

**Superseded 2026-11-14 (same day):** AnythingLLM and pgvector were removed entirely; see [25.5](#255-anythingllm-removal-record). Open WebUI was then tuned for speed (system prompt, model params, RAG, delivery); see [25.4](#254-open-webui). The `llm` vhost, `3001` UFW rule, and `llm.homelab.test` DNS record are gone.
- Fixed the wrong-model report: Open WebUI had a persisted `ollama.base_urls = ["http://host.docker.internal:11434"]` in `webui.db`, which resolves to this host (`169.254.1.2`) and listed the host's `glm4`/`qwen2.5-coder` models. Corrected both `ollama.base_urls` and `rag.ollama.base_url` to `http://192.168.1.101:11434`; an authenticated `/api/models` call then returned exactly one model, `qwen3.5:9B`.
- Removed the host's own Ollama completely — unit, binary, user, group, `~/.ollama`, and 6.9 GiB of models under `/usr/share/ollama`. Port 11434 is now closed on this server, so a stale `host.docker.internal` reference fails loudly instead of silently serving the wrong models. See [17.1](#171-ollama--removed-2026-11-14).
- Set `ENABLE_SIGNUP=false` in `open-webui.container` now that the administrator account exists; the effective value was already `false` in the persisted config.

---

## 4. Host baseline and storage

### 4.1 Hardware

| Component | Verified value | Implication |
|---|---|---|
| Model | Toshiba Satellite P750 (`PSAY3A-02T001`) | Consumer laptop, not server hardware |
| Firmware | BIOS 2.40 (2011-12-15), legacy BIOS | No UEFI Secure Boot assumptions; GRUB is BIOS-style |
| CPU | Intel i7-2630QM, 4C/8T, 2.00 GHz | Adequate for the stack; CI builds are CPU-heavy |
| RAM | 15 GiB usable | Comfortable; peak pressure comes from builds and OpenObserve |
| Swap | 19 GiB total: `/swap.img` 4 GiB, `/swapfile2` 16 GiB | Prevents OOM during builds, but swapping on a failing HDD is slow |
| Disk | `ST500LM021-1KJ152`, 465.8 GB HDD | Single point of failure; no redundancy |
| NIC | `enp2s0`, 100 Mb/s negotiated | Limits image pulls/pushes and backup throughput |
| Thermal | CPU package has peaked at 91 °C against an 86 °C threshold (historical) | Cooling maintenance is a real operational risk |

The host is a laptop. Lid-close, suspend, battery, and thermal behaviour matter. The current power/lid policy was not re-probed in the 2026-11-12 audit; verify it before relying on unattended uptime.

### 4.2 Storage layout

```text
/dev/sda  465.8G  ST500LM021-1KJ152 (rotational)
├─/dev/sda1   1M  BIOS boot partition
└─/dev/sda2 465.8G ext4  mounted at /
```

Verified:

```text
Filesystem     Type  Size  Used Avail Use% Mounted on
/dev/sda2      ext4  458G   51G  384G  12% /
```

There is **no separate `/boot` partition**. `/boot` lives on the root filesystem. This is why `check-boot.sh` reports `/boot has 392435 MiB free`: it is measuring the root filesystem. Do not interpret that number as a boot-partition size.

Podman's overlay storage also lives on `/dev/sda2`:

```text
/dev/sda2  ext4  /var/lib/containers/storage/overlay
/dev/sda2  ext4  /
```

### 4.3 SMART health

`smartctl` reports overall `PASSED`, but the attributes are not healthy:

| Attribute | Raw value | Interpretation |
|---|---|---|
| `Reallocated_Sector_Ct` | 0 | No currently remapped sectors reported |
| `Reallocated_Event_Count` | 22,486 | Many historical remap events; strong wear signal |
| `UDMA_CRC_Error_Count` | 1,058 | Cable/controller/link errors; investigate cabling |
| `Reported_Uncorrect` | 41 | Historical uncorrectable events |
| `Power_On_Hours` | 24,940 | About 2.8 years of power-on time |
| `Temperature_Celsius` | 43 °C during audit | Within range, but the laptop runs hot |
| `Airflow_Temperature_Cel` | 42 °C, historically failed threshold | Cooling is marginal |
| `Load_Cycle_Count` | 763,318 | Very high head-load cycling |

**Conclusion:** the disk is not trustworthy as the only copy of anything. Off-host backups are mandatory, and replacements should be planned. SMART trends should be recorded weekly.

Verification:

```bash
sudo smartctl -H /dev/sda
sudo smartctl -A /dev/sda
sudo smartctl -l selftest /dev/sda
```

### 4.4 Verification commands

```bash
hostnamectl
lscpu
free -h
swapon --show
lsblk -o NAME,MODEL,SIZE,FSTYPE,MOUNTPOINTS
df -hT
ip -4 -br addr
cat /sys/class/net/enp2s0/speed
sensors            # if lm-sensors is installed
```

---

## 5. Operating system and package policy

### 5.1 Base OS

| Item | Value | Status |
|---|---|---|
| Distribution | Ubuntu 26.04.1 LTS ("Resolute Raccoon") | verified |
| Architecture | x86-64 | verified |
| Installed kernel packages | `linux-image-7.0.0-42-generic` and `linux-image-7.0.0-43-generic` | verified |
| Running kernel | `7.0.0-43-generic` (`#43-Ubuntu SMP PREEMPT_DYNAMIC`) | verified |
| Default target | `multi-user.target` | verified |
| Initramfs tooling | `update-initramfs` works; tooling is dracut-backed on this release | verified by successful regeneration |
| Package count | 1,309 | verified |
| `dpkg --audit` | clean | verified |
| Unattended upgrades | installed `2.12ubuntu9`, service enabled | verified |
| Time sync | `chrony` active; clock synchronized | verified |

### 5.2 Packages that matter to the platform

| Package | Version | Why it matters |
|---|---|---|
| `podman` | `5.7.0+ds2-3build1` | Rootless container runtime |
| `uidmap` | `1:4.17.4-2ubuntu3` | Provides `newuidmap`/`newgidmap` for rootless namespaces |
| `slirp4netns` | `1.3.3-1` | Rootless networking fallback |
| `crun` | `1.21-1ubuntu3` | OCI runtime used by Podman |
| `ufw` | `0.36.2-9build1` | Host firewall front end |
| `openssh-server` | `1:10.2p1-2ubuntu3.8` | Remote administration |
| `smartmontools` | `7.5-2` | Disk health |
| `tailscale` | `1.104.6` | Overlay network |
| `legacy-printer-app` | `1.0~b2-0ubuntu8` | Leftover print service on port 8000 |

Absent by design or cleanup: `docker`, `snapd`, `lxd`, `dkms`, `nvidia-driver-open`, `gdm3`, `cups`, `avahi-daemon`, `modemmanager`, `packagekit`, `udisks2`, `open-iscsi`, `multipath-tools`, `mdadm`.

### 5.3 Package policy

- Install from Ubuntu repositories unless a service requires an upstream binary or a container image. (The only historical upstream-binary exception, `ollama`, was removed on 2026-11-14.)
- Every container image must use an exact, readable version tag. Floating tags (`latest`, `main`, `stable`, `nightly`, `edge`, `dev`, `rolling`, `current`) are rejected by policy.
- A digest may be added for immutability, but a readable tag must remain.
- Record the chosen version in this book, the inventory, and the changelog.
- Scan an image before adoption and after upgrades.
- Keep a rollback tag for at least one previous version.

### 5.4 Update procedure (OS and packages)

```bash
sudo apt update
sudo apt --simulate upgrade          # review what will change
sudo apt upgrade
sudo dpkg --audit
sudo apt --purge autoremove
```

Before rebooting after a kernel or initramfs change:

```bash
~/bin/check-boot.sh
```

The script must print `PASS: 0 warning(s). Safe to reboot.` Do not reboot on `FAIL`.

### 5.5 Removed desktop stack (historical)

The following were removed on 2026-11-11 to reduce attack surface and disk use. They must not be reinstalled on a server rebuild:

- GNOME desktop: `gdm3`, `ubuntu-session`, `gnome-shell`, `gnome-shell-ubuntu-extensions`, `mutter`, `nautilus`, `gnome-control-center`, accessibility tools;
- office: LibreOffice core/writer/math/base, help packs, language packs;
- audio/desktop: PipeWire, PipeWire-Pulse, WirePlumber, PulseAudio, ALSA base, sound themes;
- crash/telemetry: `apport`, `apport-gtk`, `whoopsie`;
- peripherals: `cups`, `cups-browsed`, `cups-daemon`, `ipp-usb`, `avahi-daemon`, `ModemManager`, `packagekit`, `udisks2`;
- virtualization/cloud: LXD, snapd, `lxd-agent-loader`, `open-vm-tools`, `cloud-init`;
- storage fabric: `open-iscsi`, `multipath-tools`, `mdadm`;
- old kernels 14, 22, 27, 34, 38 and i386 packages;
- NVIDIA driver, DKMS, CUDA driver, and firmware packages.

**Current discrepancy:** the PipeWire/WirePlumber **packages are installed again** (`pipewire 1.6.2-1ubuntu1.2`, `wireplumber 0.5.13-1ubuntu1.1`), and their user units are active. This contradicts the cleanup narrative. They are not required for any server function, and the discrepancy is recorded here rather than glossed over. See also the per-service notes in [Chapter 17](#17-auxiliary-and-undocumented-host-services).

### 5.6 Kernel package behaviour and initramfs

The kernel package post-install sequence runs DKMS hooks before initramfs generation. If a DKMS module fails, the initramfs can be left missing even though the kernel package is marked installed. This is exactly what caused the 2026-11 boot failure. Always run `check-boot.sh`; never trust `dpkg -l` alone.

---

## 6. Host hardening

### 6.1 SSH

Verified effective configuration from `sshd -T`:

```text
port 22
maxauthtries 6
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
kbdinteractiveauthentication no
x11forwarding yes
allowtcpforwarding yes
usepam yes
```

Configuration source: `/etc/ssh/sshd_config` plus `/etc/ssh/sshd_config.d/*.conf`.

Assessment:

- Key-only authentication is correct.
- Root login and password login are disabled.
- `X11Forwarding yes` and `AllowTcpForwarding yes` are not server-hardening defaults. Keep them only if tunnelling is genuinely needed; otherwise set both to `no`. They are currently enabled.
- UFW restricts SSH to `192.168.1.0/24`, but Tailscale access still works through `tailscale0`.

Verification:

```bash
sudo sshd -t
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractive|x11forwarding|allowtcpforwarding|maxauthtries'
```

Safe change procedure:

1. Open a second SSH session and keep it open.
2. Edit the configuration.
3. Run `sudo sshd -t`.
4. Reload, not restart: `sudo systemctl reload ssh`.
5. Confirm the second session still works and a new login succeeds.
6. Only then close the original session.

### 6.2 UFW

Verified state:

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip
```

Rules (all LAN-scoped):

| Port | Proto | Source | Purpose | Status |
|---|---|---|---|---|
| 22 | TCP | `192.168.1.0/24` | SSH | required |
| 80 | TCP | `192.168.1.0/24` | Caddy HTTP (redirect/ACME-less local) | required |
| 443 | TCP | `192.168.1.0/24` | Caddy HTTPS | required |
| 53 | UDP/TCP | `192.168.1.0/24` | Intended local DNS on `192.168.1.102` | **no listener**; dormant |
| 8443 | TCP | `192.168.1.0/24` | Unknown historical service | **no listener**; stale |
| 8445 | TCP | `192.168.1.0/24` | `code-server` web UI | active but unauthenticated |
| 2222 | TCP | `192.168.1.0/24` | Forgejo SSH | active, published on `192.168.1.102` |
| 8000 | TCP | `192.168.1.0/24` | `legacy-printer-app` | active, unintended |

Verification and cleanup:

```bash
sudo ufw status numbered
sudo ss -lntup
```

Remove a rule only after confirming nothing depends on it:

```bash
sudo ufw delete <rule-number>
```

Do not delete the 8443/2222/53 rules blindly; first confirm the historical intent with the owner. This book records them as stale but does not claim they are safe to remove without review.

### 6.3 User, group, and privilege model

- `ipsix` (uid/gid 1000) owns the rootless containers and most service data.
- `root` is the only other login-capable account (`/bin/bash`); `sync` is a non-login system account.
- `sudo` is passwordless for `ipsix`:

```text
/etc/sudoers: ipsix ALL=(ALL:ALL) NOPASSWD:ALL
```

This is convenient and risky. Anyone who obtains the `ipsix` key or a shell gets full root without a second factor. Recommended: require a password for sudo, or restrict NOPASSWD to the specific commands used by maintenance scripts.

- Subordinate UID/GID ranges are configured:

```text
/etc/subuid: ipsix:100000:65536
/etc/subgid: ipsix:100000:65536
```

### 6.4 Firewall and service exposure outside UFW

UFW filters host ingress, but it does not stop a process from binding `0.0.0.0`. Current listeners include:

- `sshd` on `0.0.0.0:22` (restricted by UFW);
- Caddy on `*:80` and `*:443` (restricted by UFW);
- `legacy-printer-app` on `0.0.0.0:8000` and `[::]:8000`;
- `code-server` on `192.168.1.102:8445`;
- `systemd-resolved` on `127.0.0.53:53` and `127.0.0.54:53`.

Recommended defence in depth: bind host-only services to `127.0.0.1` or a specific LAN address, and put them behind Caddy/Authelia where a browser UI exists.

### 6.5 Secrets and file permissions

Verified ownership and modes:

```text
/srv/homelab/data/authelia/secrets/                 0700
/srv/homelab/data/signing/                          0700
/srv/homelab/data/forgejo/{custom,git,indexers}     0700
/srv/homelab/data/zot/registry                      0750
/srv/homelab/data/tetragon/run                      0750 root:root

/srv/homelab/data/authelia/secrets/*                0600
/srv/homelab/data/signing/cosign.key                0600
/srv/homelab/data/signing/cosign.password           0600
/srv/homelab/data/woodpecker/*_secret               0600
/srv/homelab/data/zot/.registry_password            0600
/srv/homelab/data/zot/oidc-credentials.json         0600
/srv/homelab/data/zot/session-keys.json             0600
/srv/homelab/data/openobserve/openobserve.env       0600
/srv/homelab/data/openobserve/.root_password        0600
/srv/homelab/data/alloy/config.alloy                0600
/srv/homelab/data/zot/config.json                   0640
/srv/homelab/data/zot/htpasswd                      0640
/srv/homelab/data/signing/cosign.pub                0644
```

Creation pattern for a new secret directory:

```bash
sudo install -d -o ipsix -g ipsix -m 0700 /srv/homelab/data/<service>/secrets
sudo -u ipsix install -m 0600 /dev/null /srv/homelab/data/<service>/secrets/<name>
# write the value without putting it on the command line:
sudo -u ipsix sh -c 'head -c 48 /dev/urandom | base64 > /srv/homelab/data/<service>/secrets/<name>'
```

Do not pass secrets as `podman run -e SECRET=value`; they become visible in the process table and generated unit. Use `EnvironmentFile=` or a read-only secret file mount.

---

## 7. Rootless Podman and Quadlet platform

### 7.1 Why rootless

Every application container runs as the unprivileged user `ipsix`. Rootless Podman was chosen over Docker and rootful Podman for three reasons:

1. **Blast radius.** A container escape lands in a user namespace, not as host root.
2. **No daemon.** Podman is daemonless; Quadlet turns declarative unit files into ordinary user systemd services.
3. **Lifecycle consistency.** The same `systemctl --user` and `journalctl --user` model covers every service, including the CI agent.

One workload is deliberately rootful: Tetragon. It needs to load BPF programs and attach LSM hooks, which cannot be delegated to a rootless user namespace. It has no network interface and is documented separately in [Chapter 15](#15-runtime-security-with-tetragon).

### 7.2 Installed components

| Component | Version | Role |
|---|---|---|
| `podman` | `5.7.0+ds2-3build1` | Container engine |
| `uidmap` | `1:4.17.4-2ubuntu3` | `newuidmap` / `newgidmap` for user namespaces |
| `slirp4netns` | `1.3.3-1` | Rootless networking fallback |
| `crun` | `1.21-1ubuntu3` | OCI runtime |
| `conmon` | pulled in by Podman | Container monitor |
| `netavark` / `aardvark-dns` | pulled in by Podman | Bridge networking and container DNS |
| `systemd` | 259.x | Service manager and Quadlet generator |

Storage driver is `overlay` and the runtime reports `rootless=true`:

```bash
podman info --format '{{.Host.Security.Rootless}} {{.Store.GraphDriverName}}'
```

### 7.3 User namespace and subordinate IDs

```text
/etc/subuid: ipsix:100000:65536
/etc/subgid: ipsix:100000:65536
```

`ipsix` is uid/gid 1000. Containers can therefore map up to 65,536 subordinate IDs starting at 100000. Verify:

```bash
grep '^ipsix:' /etc/subuid /etc/subgid
podman unshare cat /proc/self/uid_map
```

`podman unshare` opens a shell inside the same user namespace Podman uses. It is the correct place to inspect or repair bind-mount permissions without becoming root.

### 7.4 Lingering and socket activation

User services must survive logout and start at boot. Lingering is enabled:

```bash
loginctl show-user ipsix -p Linger
# Linger=yes
```

The rootless Podman API socket is active:

```bash
systemctl --user is-active podman.socket
```

The system-wide `podman.socket` is **disabled**; it is not needed because nothing runs rootful except Tetragon, which does not use the Docker API. The Woodpecker agent talks to `/run/user/1000/podman/podman.sock`.

If lingering is ever disabled accidentally, all containers stop when the last SSH session closes. Re-enable with:

```bash
sudo loginctl enable-linger ipsix
```

### 7.5 Quadlet model

Quadlet reads unit files from:

| Scope | Directory | Units |
|---|---|---|
| Rootless | `/home/ipsix/.config/containers/systemd/` | 9 application containers |
| Rootful | `/etc/containers/systemd/` | `tetragon.container` |

A `.container` file is not a systemd unit. The generator turns it into a transient service under `systemctl --user` (or the system manager) when systemd reloads. The generated unit is named after the file, for example `caddy.container` → `caddy.service`.

Key behaviours:

- `systemctl --user daemon-reload` regenerates units after editing `.container` files.
- `systemctl --user start|stop|restart <name>.service` manages the container.
- `systemctl --user enable <name>.service` is **not** how Quadlet units are enabled. The `[Install] WantedBy=default.target` section is honoured by the generator; units start with the user manager when lingering is on. Do not run `systemctl --user enable` on a generated unit; it can create a broken symlink.
- `podman ps` shows the containers, but systemd is the source of truth for lifecycle.
- Editing a Quadlet does not touch the running container until `daemon-reload` plus `restart`.

Deployment pattern used for every service:

```bash
# 1. write or edit the unit
$EDITOR ~/.config/containers/systemd/<service>.container

# 2. regenerate
systemctl --user daemon-reload

# 3. restart
systemctl --user restart <service>.service

# 4. verify
systemctl --user status <service>.service --no-pager
podman ps --filter name=<service>
journalctl --user -u <service>.service -n 100 --no-pager
```

### 7.6 Current unit inventory

| Unit | Image pin | Container name | Networks | Published ports |
|---|---|---|---|---|
| `caddy.service` | `docker.io/library/caddy:2.11.9` | `caddy` | `proxy` | `80:80`, `443:443` |
| `authelia.service` | `docker.io/authelia/authelia:4.39.28` | `authelia` | `proxy` | `127.0.0.1:9091:9091` |
| `forgejo.service` | `codeberg.org/forgejo/forgejo:17.0.1-rootless` | `forgejo` | `proxy`, `internal` | none |
| `woodpecker-server.service` | `docker.io/woodpeckerci/woodpecker-server:v3.20.1` | `woodpecker-server` | `ci`, `proxy` | none |
| `woodpecker-agent.service` | `docker.io/woodpeckerci/woodpecker-agent:v3.20.1` | `woodpecker-agent` | `ci` | none |
| `zot.service` | `ghcr.io/project-zot/zot:v2.1.23` | `zot` | `proxy` | none |
| `netdata.service` | `docker.io/netdata/netdata:v2.12.3` | `netdata` | `proxy` | none |
| `openobserve.service` | `public.ecr.aws/zinclabs/openobserve:v1.1.2` | `openobserve` | `proxy` | none |
| `alloy.service` | `docker.io/grafana/alloy:v1.21.3` | `alloy` | `proxy` | none |
| `tetragon.service` (rootful) | `quay.io/cilium/tetragon:v1.8.0` | `tetragon` | `none` | none |

Backup copies of earlier unit revisions exist alongside the live files, for example `caddy.container.bak.2026-11-09`. They are inactive because their names do not end in `.container`.

### 7.7 Canonical unit: Caddy

This unit demonstrates every construct used elsewhere: pinned image, network attachment, SELinux-style relabel suffix, read-only config, read-write state, and a health check.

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
Volume=/srv/homelab/data/caddy/logs:/var/log/caddy:Z

HealthCmd=wget -q --spider http://127.0.0.1:2019/config/
HealthInterval=30s
HealthTimeout=5s
HealthRetries=3
HealthStartPeriod=10s

[Service]
Restart=always
TimeoutStartSec=300

[Install]
WantedBy=default.target
```

Notes:

- `:Z` requests an SELinux label. Ubuntu runs AppArmor, not SELinux, so the suffix is effectively ignored. It is kept because it makes the intent explicit and the units remain portable.
- `HealthCmd` runs inside the container. Images without a shell or HTTP client (Zot, OpenObserve) have no health check; their availability is tested through Caddy instead.
- `Restart=always` plus `RestartSec` is set per unit. The observed restart count on all sixteen rootless containers is 0.

### 7.8 Podman networks

| Network | Subnet | Gateway | Members | Purpose |
|---|---|---|---|---|
| `proxy` | `10.89.0.0/24` | `10.89.0.1` | Caddy, Authelia, Forgejo, Woodpecker server, Zot, Netdata, OpenObserve, Alloy, pgAdmin, Technitium, Open WebUI, Syncthing | HTTP ingress path |
| `ci` | `10.89.2.0/24` | `10.89.2.1` | Woodpecker server, Woodpecker agent, CI step containers | Build traffic |
| `internal` | `10.89.1.0/24` | `10.89.1.1` | Forgejo | Reserved for backend-only traffic |
| `data` | `10.89.3.0/24` | `10.89.3.1` | PostgreSQL, pgAdmin | Database traffic, off the `proxy` network |
*(The `knowledge` network, `10.89.4.0/24`, was removed on 2026-11-14 together with AnythingLLM and pgvector.)*
| `podman` | `10.88.0.0/16` | `10.88.0.1` | default bridge; no service depends on it | Podman default |

Creation commands (historical; the networks already exist and must not be recreated):

```bash
podman network create proxy
podman network create internal
podman network create ci
podman network create --subnet 10.89.3.0/24 data
podman network create --subnet 10.89.4.0/24 knowledge
```

Verification:

```bash
podman network ls
podman network inspect proxy --format '{{range .Subnets}}{{.Subnet}}{{end}}'
podman inspect caddy --format '{{range $k,$v := .NetworkSettings.Networks}}{{$k}} {{end}}'
```

Container name resolution works on a shared network through aardvark-dns. That is why Caddy can proxy to `authelia:9091` and `woodpecker-server:8000` without host DNS. A container on only one network cannot resolve names on another; Forgejo joins both `proxy` and `internal` for that reason.

### 7.9 Storage model

There are **no named Podman volumes**:

```bash
podman volume ls
# empty
```

All persistent state is a bind mount under `/srv/homelab/data/<service>`. This makes backup, inspection, and migration simple. The trade-off is that ownership must be managed by hand. General rules:

- The host directory must be writable by the UID that the container process uses after mapping.
- `UserNS=keep-id:uid=X,gid=X` aligns a container user with host uid 1000. Forgejo and Woodpecker server use `uid=1000`; Zot uses `uid=65532`.
- Rootless containers writing as container root land on a subordinate UID. That is acceptable for isolated state, but it makes host-side editing awkward. Prefer explicit `keep-id` mappings.
- Never store secrets in a Quadlet `Environment=` line. Use `EnvironmentFile=` or a read-only file mount.

Inspect the effective mount and user mapping:

```bash
podman inspect forgejo --format '{{.HostConfig.UsernsMode}}'
podman inspect forgejo --format '{{range .Mounts}}{{.Source}} -> {{.Destination}} ({{.RW}}){{"\n"}}{{end}}'
podman exec forgejo id
```

### 7.10 Lifecycle and inspection commands

```bash
# all rootless containers
podman ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}'

# all units, including inactive generated ones
systemctl --user list-units --type=service --all --no-pager

# one service
systemctl --user status caddy.service --no-pager
journalctl --user -u caddy.service --since '1 hour ago' --no-pager

# exec into a container
podman exec -it authelia /bin/sh

# resource use
podman stats --no-stream

# container metadata
podman inspect authelia --format '{{.State.Health.Status}} {{.RestartCount}}'
```

Rootful Tetragon needs `sudo`:

```bash
sudo systemctl status tetragon --no-pager
sudo podman logs --tail 50 tetragon
sudo podman exec tetragon tetra version
```

### 7.11 Health checks and restart policy

Health checks exist for Caddy, Authelia, Forgejo, Netdata, Woodpecker server/agent, and Alloy. They return `healthy` in `podman ps` and are the first signal to check after a restart.

Important: a `healthy` container can still serve a broken application. Health checks only prove the process answers a local probe. Always verify the external route through Caddy as well.

All units use `Restart=always`. A crash loop is visible as a rising restart count:

```bash
podman inspect <name> --format '{{.RestartCount}}'
```

### 7.12 Pin enforcement

`/home/ipsix/bin/check-pins.sh` runs the same Rego policy used by CI against both Quadlet directories:

```bash
~/bin/check-pins.sh
```

Verified output on 2026-11-12:

```text
== rootless Quadlets: /home/ipsix/.config/containers/systemd
45 tests, 45 passed, 0 warnings, 0 failures, 0 exceptions
== rootful Quadlets: /etc/containers/systemd
5 tests, 5 passed, 0 warnings, 0 failures, 0 exceptions
```

The policy rejects `latest`, `main`, `stable`, `nightly`, `edge`, `dev`, `rolling`, `current`, untagged images, and bare-major tags. It also restricts Dockerfile base images to the allow-list in `/srv/homelab/data/policy/pins.json`.

Run it after every image change and before every reboot.

### 7.13 Failure modes and fixes

| Symptom | Cause | Fix |
|---|---|---|
| `chmod: ... Operation not permitted` / `is not writable` | Container UID not mapped to the bind-mount owner | Add `UserNS=keep-id:uid=<uid>,gid=<gid>` or fix ownership with `podman unshare chown` |
| Unit missing after edit | `daemon-reload` not run, or filename lacks `.container` | `systemctl --user daemon-reload`; check filename |
| Unit is `not-found` | Generator rejected the file | `journalctl --user -u <name>.service`; test syntax with `podman run` first |
| Container starts but route is 502 | Backend name/port wrong, or containers are on different networks | `podman inspect` networks; `podman exec caddy wget -qO- http://<name>:<port>/` |
| Port already in use | Another process bound the port | `sudo ss -lntup`; stop the conflicting unit |
| Containers vanish after logout | Lingering disabled | `sudo loginctl enable-linger ipsix` |
| Socket permission denied in CI | Agent mounted the wrong socket path | Confirm `/run/user/1000/podman/podman.sock` exists and is mounted at `/run/podman/podman.sock` |

---

## 8. Networking, DNS, and name resolution

### 8.1 Interfaces and addresses

| Interface | Address | Role | Status |
|---|---|---|---|
| `lo` | `127.0.0.1/8`, `::1/128` | Loopback | up |
| `enp2s0` | `192.168.1.102/24` (DHCP) | Primary LAN | up, 100 Mb/s |
| `wlp3s0` | no address | Wi-Fi, unused | down/not configured |
| `tailscale0` | `100.117.235.97/32` | Tailscale overlay | up |
| `podman0`-style bridges | `10.89.0.1`, `10.89.1.1`, `10.89.2.1`, `10.89.3.1`, `10.89.4.1` | Container networks | up |

Gateway: `192.168.1.1`. DNS servers from DHCP are deliberately ignored; netplan pins upstream resolvers.

```bash
ip -4 -br addr show
ip route show default
cat /sys/class/net/enp2s0/speed
```

The link negotiates **100 Mb/s**, not 1 Gb/s. This is a cable/port limitation on this hardware, not a driver fault. It caps image pulls, registry pushes, and backup throughput. The 2026-11-10 outage was a loose Ethernet cable, not a software failure; reseating it restored the link without a reboot.

### 8.2 Netplan configuration

Effective configuration (read from `/etc/netplan/`):

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp2s0:
      match:
        macaddress: "b8:70:f4:59:95:5a"
      dhcp4: true
      dhcp4-overrides:
        use-dns: false
      dhcp6: true
      dhcp6-overrides:
        use-dns: false
      set-name: "enp2s0"
      nameservers:
        addresses:
          - 1.1.1.3
          - 1.0.0.3
```

Characteristics:

- `systemd-networkd` is the renderer, not NetworkManager.
- DHCP supplies the address and route; DNS is explicitly **not** taken from DHCP.
- Upstream DNS is Cloudflare's malware-blocking resolver (`1.1.1.3`, `1.0.0.3`).
- The MAC match is the current NIC. Replacing hardware requires updating this file.

Apply and verify:

```bash
sudo netplan try        # auto-reverts if connectivity is lost
sudo netplan apply
networkctl status enp2s0
resolvectl status
```

### 8.3 DNS path

```text
application
    |
    v
/etc/resolv.conf -> /run/systemd/resolve/stub-resolv.conf
    |
    v
systemd-resolved 127.0.0.53:53
    |
    +--> enp2s0 upstream: 1.1.1.3, 1.0.0.3
    +--> /etc/hosts (local overrides)
```

There is **no local authoritative DNS server running**. `systemd-resolved` listens only on loopback:

```text
127.0.0.53:53  systemd-resolved
127.0.0.54:53  systemd-resolved (DNS stub for other local consumers)
```

Port 53 now listens on `192.168.1.102` (Technitium, UDP and TCP). The loopback listeners above are unchanged. The UFW rules for port 53 are live.

### 8.4 Name resolution for `*.homelab.test`

As of 2026-11-12, `*.homelab.test` is served by the local Technitium instance (see §8.5). The `/etc/hosts` block that previously carried these names has been removed; resolution now comes from DNS.

Consequences and caveats:

- Clients must use `192.168.1.102` as their DNS server (or a split-DNS rule for `homelab.test`) to resolve the vhosts. `/etc/hosts` is no longer the source of truth.
- The server itself uses split DNS: `systemd-resolved` routes `*.homelab.test` to Technitium and everything else to `1.1.1.3`/`1.0.0.3`.
- `homelab.homelab.test` is **not** defined. The canonical name is `homelab.test`.
- `/etc/hosts` now maps `127.0.1.1` to `homelab` (corrected from the historical `ip6`).

Verification:

```bash
resolvectl query git.homelab.test
dig +short @192.168.1.102 db.homelab.test A
```

### 8.5 Local DNS: current status and history

**Current status: deployed (2026-11-12).** Technitium DNS Server `15.6.2` runs as a rootless Quadlet (`technitium.container`) on the `proxy` network, publishing `53:53` (UDP and TCP) on `192.168.1.102` only and `5380` on loopback. Its admin console is exposed through Caddy at `dns.homelab.test` behind Authelia forward-auth.

Deployment details:

- Image: `docker.io/technitium/dns-server:15.6.2`, pinned.
- Data directory: `/srv/homelab/data/technitium/dns` (bind-mounted to `/etc/dns` in the container); secrets at `/srv/homelab/data/technitium/secrets/` (mode `0700`/`0600`).
- Admin account: `admin`, password in `/srv/homelab/data/technitium/secrets/admin_password` (mode `0600`). The value is set through `DNS_SERVER_ADMIN_PASSWORD_FILE` on first start only.
- Authoritative zone: `homelab.test` (Primary), with A records for `homelab.test`, `auth`, `git`, `test`, `ci`, `registry`, `netdata`, `observe`, `db`, `dns`, `chat`, `llm`, and `sync`, all pointing at `192.168.1.102`.
- Forwarders: `1.1.1.3`, `1.0.0.3` over UDP, with concurrent forwarding enabled. Local DNSSEC validation is **disabled** because the container cannot complete the recursive chain validation over the available path; the forwarders validate upstream.
- Query logging is enabled; logs live under `/srv/homelab/data/technitium/dns/logs/` with 365-day retention.
- Reverse proxy: `dns.homelab.test` -> `technitium:5380`, with `X-Real-IP` forwarded.

Host name resolution:

- `/etc/systemd/resolved.conf.d/10-homelab-dns.conf` routes `*.homelab.test` to `192.168.1.102` (Technitium) and keeps `1.1.1.3`/`1.0.0.3` on `enp2s0` for everything else.
- The `/etc/hosts` block for `*.homelab.test` was removed; `127.0.1.1` now maps to `homelab`.
- The same split-DNS pattern is used on the workstation `silk-dome` (`/etc/systemd/resolved.conf.d/10-homelab-dns.conf`, global `DNS=192.168.1.102`, `Domains=~homelab.test`). Its `/etc/hosts` block was removed on 2026-11-14.
- Clients resolve the vhosts only when they use `192.168.1.102` as DNS, or a split-DNS rule for `homelab.test`. As of 2026-11-14 the router advertises `192.168.1.102` as the primary DHCP DNS; Tailscale split DNS (`homelab.test` → `100.117.235.97`) is still a manual follow-up.
- Do **not** advertise a public resolver as a secondary DHCP DNS. Some clients bypass the primary and then fail `*.homelab.test`; Technitium already forwards external names.

Historical note: the data directory at `/srv/homelab/data/technitium/` previously held a Technitium configuration from 2026-09-28. It was backed up to `/srv/homelab/backups/technitium/technitium-data-2026-11-12.tar.gz` and replaced with a fresh data tree during this deployment.

Do **not** run two authoritative DNS servers for the same zone.

### 8.6 TLS name resolution inside containers

Caddy terminates TLS for all vhosts using its internal CA. Backends that call `https://auth.homelab.test` (Forgejo, Woodpecker, Zot, Alloy indirectly) need two things:

1. the Caddy root CA in their trust store;
2. a route to `192.168.1.102:443`.

Forgejo and Woodpecker server mount the host trust bundle read-only. Forgejo additionally uses `AddHost=` to map `auth.homelab.test`, `ci.homelab.test`, and `homelab.test` to `192.168.1.102` inside the container. Zot and Woodpecker server mount `/etc/ssl/certs/ca-certificates.crt` from the host; that bundle must contain the Caddy root CA (see [§9.6](#96-trusting-the-internal-ca)).

### 8.7 Tailscale

```text
100.117.235.97  homelab   linux   active
```

Tailscale provides out-of-band access for administration and is independent of the LAN address. The tailnet also contains two offline devices. UFW rules are LAN-scoped, but traffic arriving on `tailscale0` is accepted by the default tailnet policy in this setup; verify with `sudo ufw status verbose` before assuming otherwise.

Useful checks:

```bash
tailscale status
tailscale ip -4
tailscale netcheck
```

Do not expose SSH or Caddy directly to the public Internet because Tailscale exists. The current design keeps ingress on the LAN and tailnet only.

### 8.8 Listening ports and ownership

| Port | Proto | Bind | Process | Notes |
|---|---|---|---|---|
| 22 | TCP | `0.0.0.0`, `[::]` | `sshd` | UFW LAN-only |
| 53 | UDP/TCP | `127.0.0.53`, `127.0.0.54` | `systemd-resolved` | loopback only |
| 80 | TCP | `*` | `rootlessport` (Caddy) | UFW LAN-only |
| 443 | TCP | `*` | `rootlessport` (Caddy) | UFW LAN-only |
| 9091 | TCP | `127.0.0.1` | `rootlessport` (Authelia) | loopback only |
| 8000 | TCP | `0.0.0.0`, `[::]` | `legacy-printer-app` | unintended exposure |
| 8445 | TCP | `192.168.1.102` | `code-server` | tokenless web IDE |
| 41641 | UDP | `0.0.0.0`, `[::]` | `tailscaled` | Tailscale |
| 323 | UDP | loopback | `chronyd` | time sync |

Port 8443 is allowed by UFW but has no listener. Port 2222 is now Forgejo's published SSH port on `192.168.1.102` (see [Chapter 10](#10-forgejo-git-service)).

```bash
sudo ss -lntup
sudo ufw status numbered
```

---

## 9. Reverse proxy, TLS, and authentication

### 9.1 Role of Caddy

Caddy is the only host process listening on 80/443. It provides:

- local TLS certificates from its internal CA for every `*.homelab.test` name;
- HTTP reverse proxying to containers by name on the `proxy` network;
- Authelia forward-auth for browser-facing services;
- a JSON access log consumed by Alloy.

Caddy is rootless, version `2.11.9`, and mounts its configuration read-only from `/srv/homelab/data/caddy/Caddyfile`.

### 9.2 Route matrix

| Hostname | Backend | Authentication | Observed response (unauthenticated) |
|---|---|---|---|
| `auth.homelab.test` | `authelia:9091` | none (portal) | `200` |
| `homelab.test` | static response | Authelia forward-auth | `302` to portal |
| `test.homelab.test` | static response | Authelia forward-auth | `302` to portal |
| `git.homelab.test` | `forgejo:3000` | Forgejo native login + OIDC | `200` |
| `ci.homelab.test` | `woodpecker-server:8000` | Authelia, except webhook/health | `302` to portal |
| `registry.homelab.test` | `zot:5000` | Zot own `401` + OIDC/htpasswd | `200` |
| `netdata.homelab.test` | `netdata:19999` | Authelia forward-auth | `302` to portal |
| `observe.homelab.test` | `openobserve:5080` | Authelia + OpenObserve login | `302` to portal |
| `db.homelab.test` | `pgadmin:80` | Authelia forward-auth, then pgAdmin login | `302` to portal |
| `dns.homelab.test` | `technitium:5380` | Authelia forward-auth, then Technitium login | `302` to portal |
| `chat.homelab.test` | `open-webui:8080` | Authelia forward-auth | `302` to portal |
*(removed with AnythingLLM: `llm.homelab.test` / `3001`)*
| `sync.homelab.test` | `syncthing:8384` | Authelia forward-auth | `302` to portal |

`registry.homelab.test/v2/` returns `401` without credentials, which is the correct OCI challenge, not an error.

Verification:

```bash
for h in auth homelab test git ci registry netdata observe db dns chat llm sync; do
  printf '%-24s ' "$h.homelab.test"
  curl -sk -o /dev/null -w '%{http_code} %{redirect_url}\n' "https://$h.homelab.test/"
done
curl -sk -o /dev/null -w '%{http_code}\n' https://registry.homelab.test/v2/
```

### 9.3 Caddyfile

```caddyfile
{
	local_certs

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

(authelia) {
	forward_auth authelia:9091 {
		uri /api/authz/forward-auth
		copy_headers Remote-User Remote-Groups Remote-Name Remote-Email
	}
}

auth.homelab.test {
	tls internal
	log access
	reverse_proxy authelia:9091
}

homelab.test {
	tls internal
	log access
	import authelia
	respond "Welcome to the Homelab Private DevSecOps Core Hub!"
}

test.homelab.test {
	tls internal
	log access
	import authelia
	respond "Protected test service - DevSecOps Pipeline Operational!"
}

git.homelab.test {
	tls internal
	log access
	reverse_proxy forgejo:3000
}

ci.homelab.test {
	tls internal
	log access

	@bypass path /api/hook* /healthz
	handle @bypass {
		reverse_proxy woodpecker-server:8000
	}

	handle {
		import authelia
		reverse_proxy woodpecker-server:8000
	}
}

registry.homelab.test {
	tls internal
	log access
	reverse_proxy zot:5000
}

netdata.homelab.test {
	tls internal
	log access
	import authelia
	reverse_proxy netdata:19999
}

observe.homelab.test {
	tls internal
	log access
	import authelia
	reverse_proxy openobserve:5080
}
```

Design notes:

- `local_certs` is a global option. `tls internal` is repeated per site for clarity.
- The comment above the Forgejo site still says "stays on native login until OIDC is configured". OIDC **is** configured. The comment is stale; the behaviour is native login plus OIDC.
- `/api/hook*` and `/healthz` on the CI vhost bypass Authelia because Forgejo must deliver webhooks without a browser session. This is an intentional, narrow exception. Do not broaden it to all of `/api/`.
- Zot is deliberately not behind forward-auth. OCI clients require a `401` challenge; a `302` to a login page breaks `podman push`.
- OpenObserve is behind both forward-auth and its own login. The double prompt is expected in the OSS build.

### 9.4 TLS and the internal CA

Caddy's local CA and certificates live under:

```text
/srv/homelab/data/caddy/data/caddy/pki/authorities/local/root.crt
/srv/homelab/data/caddy/data/caddy/pki/authorities/local/root.key
/srv/homelab/data/caddy/data/caddy/certificates/local/<hostname>/
```

The root private key is `0600` and must be treated as a secret. The root certificate is public and is what clients trust.

Server-side validation:

```bash
podman exec caddy caddy validate --config /etc/caddy/Caddyfile
podman exec caddy caddy list-modules | head
curl -vk https://homelab.test/ 2>&1 | grep -E 'subject|issuer|SSL'
```

### 9.5 Authelia

Authelia `4.39.28` is the human identity provider. It is rootless, listens on `0.0.0.0:9091` inside the container, and is published only on `127.0.0.1:9091` for host-local troubleshooting. Caddy reaches it as `authelia:9091` on `proxy`.

Two mechanisms are active:

1. **Forward-auth** for Caddy vhosts. Caddy calls `/api/authz/forward-auth` and receives `Remote-User`, `Remote-Groups`, `Remote-Name`, `Remote-Email` headers on success.
2. **OIDC provider** for Forgejo and Zot. Clients redirect to `auth.homelab.test`, authenticate, and receive tokens.

### 9.6 Trusting the internal CA

Browsers and non-container clients must trust Caddy's root certificate or every page shows a warning. The historical setup installed the CA in Firefox on the user's laptop (hostname `ip6`), not on the server.

General procedure:

1. Copy `/srv/homelab/data/caddy/data/caddy/pki/authorities/local/root.crt` from the server.
2. Import it into the client trust store as a trusted root CA.
3. Restart the browser.
4. Verify the padlock and issuer.

Containerised clients use the host bundle at `/etc/ssl/certs/ca-certificates.crt`. That bundle must include the Caddy root. If it does not, OIDC discovery fails with `x509: certificate signed by unknown authority`.

Check inside a container:

```bash
podman exec forgejo sh -c 'grep -c "BEGIN CERTIFICATE" /etc/ssl/certs/ca-certificates.crt'
podman exec forgejo sh -c 'wget -qO- https://auth.homelab.test/.well-known/openid-configuration | head -c 200'
```

### 9.7 Authelia configuration (secrets redacted)

```yaml
---
theme: dark

server:
  address: 'tcp://0.0.0.0:9091'
  endpoints:
    authz:
      forward-auth:
        implementation: 'ForwardAuth'

log:
  level: info

totp:
  disable: false
  issuer: 'homelab.test'
  period: 30
  skew: 1
  algorithm: sha1
  digits: 6

authentication_backend:
  file:
    path: '/config/users_database.yml'
    password:
      algorithm: 'argon2id'
      iterations: 3
      memory: 65536
      parallelism: 4
      key_length: <REDACTED>
      salt_length: 16

access_control:
  default_policy: 'two_factor'
  rules:
    - domain: 'auth.homelab.test'
      policy: 'bypass'

session:
  name: 'authelia_session'
  expiration: '12h'
  inactivity: '1h'
  cookies:
    - domain: 'homelab.test'
      authelia_url: 'https://auth.homelab.test'
      default_redirection_url: 'https://homelab.test'

regulation:
  max_retries: 5
  find_time: '2m'
  ban_time: '5m'

storage:
  local:
    path: '/data/db.sqlite3'

notifier:
  filesystem:
    filename: '/data/notification.txt'

identity_providers:
  oidc:
    hmac_secret: <REDACTED>
    jwks:
      - key_id: <REDACTED>
        algorithm: 'RS256'
        use: 'sig'
        key: <REDACTED>
    enforce_pkce: 'public_clients_only'
    clients:
      - client_id: 'forgejo'
        client_name: 'Forgejo'
        client_secret: <REDACTED>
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
        token_endpoint_auth_method: <REDACTED>
      - client_id: 'zot'
        client_name: 'Zot Registry'
        client_secret: <REDACTED>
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
        token_endpoint_auth_method: <REDACTED>
```

**Documentation discrepancy:** the file header says "Forward-auth only. OIDC is intentionally not configured yet." That comment is outdated. The `identity_providers.oidc` block is live and both clients work. Trust the configuration, not the comment.

### 9.8 Users database

The file backend contains one account:

```yaml
---
users:
  ipsix:
    displayname: <REDACTED>
    password: <REDACTED>          # Argon2id digest
    email: <REDACTED>
    groups:
      - admins
```

The password line is an Argon2id hash, not plaintext. Never copy it into documentation or tickets.

Password reset pattern (the plaintext password is never passed on the command line in the recommended form):

```bash
podman run --rm -it \
  -v /srv/homelab/data/authelia/secrets:/secrets \
  docker.io/authelia/authelia:4.39.28 \
  authelia crypto hash generate argon2 --no-confirm
```

Then edit only the `password:` value in `users_database.yml` and restart:

```bash
systemctl --user restart authelia.service
podman exec authelia authelia validate-config --config /config/configuration.yml
```

Historical note: the original Authelia database was encrypted with a key that had been lost. It was backed up and replaced with a fresh database during the 2026-11-09 work. The current database is `/srv/homelab/data/authelia/data/db.sqlite3`.

### 9.9 Secrets layout

```text
/srv/homelab/data/authelia/secrets/                 0700
  session_secret                                    0600
  storage_encryption_key                            0600
  jwt_secret                                        0600
  oidc_hmac_secret                                  0600
```

The unit injects them as `*_FILE` variables:

```ini
Environment=AUTHELIA_SESSION_SECRET_FILE=/secrets/session_secret
Environment=AUTHELIA_STORAGE_ENCRYPTION_KEY_FILE=/secrets/storage_encryption_key
Environment=AUTHELIA_IDENTITY_VALIDATION_RESET_PASSWORD_JWT_SECRET_FILE=/secrets/jwt_secret
Environment=X_AUTHELIA_CONFIG_FILTERS=template
```

This keeps secret values out of the generated `podman run` command and out of `journalctl`.

### 9.10 Forward-auth flow

```text
browser -> Caddy (https://netdata.homelab.test)
             |
             +-- forward_auth -> authelia:9091 /api/authz/forward-auth
             |                      |
             |                      +-- no session -> 302 to auth.homelab.test
             |                      +-- session     -> 200 + Remote-User headers
             |
             +-- proxy -> netdata:19999
```

The cookie domain is `homelab.test`, so one successful login covers every protected vhost. Session lifetime is 12 hours, inactivity timeout 1 hour. Five failed attempts in two minutes ban the source for five minutes.

### 9.11 OIDC flow

```text
Forgejo/Zot -> https://auth.homelab.test/.well-known/openid-configuration
            -> authorization request
            -> user logs in + TOTP
            -> callback with code
            -> token exchange (client_id + client_secret)
            -> userinfo
```

Forgejo's client uses `consent_mode: explicit`; Zot's uses `implicit`. Both require two-factor authorization. Forgejo auto-registers OIDC users and links accounts by email (`ACCOUNT_LINKING=auto`), so the existing admin account is matched to the Authelia identity.

### 9.12 Verification and troubleshooting

```bash
# portal
curl -sk -o /dev/null -w '%{http_code}\n' https://auth.homelab.test/

# discovery document
curl -sk https://auth.homelab.test/.well-known/openid-configuration | head -c 400

# protected route must redirect
curl -sk -o /dev/null -w '%{http_code} %{redirect_url}\n' https://netdata.homelab.test/

# container health and logs
podman inspect authelia --format '{{.State.Health.Status}}'
journalctl --user -u authelia.service -n 100 --no-pager

# Caddy's view of the backend
podman exec caddy wget -qO- http://authelia:9091/api/health
```

| Symptom | Likely cause | Check |
|---|---|---|
| Redirect loop on a protected site | Cookie domain mismatch or clock skew | Browser cookies for `homelab.test`; `timedatectl` |
| `401` from forward-auth for a valid session | Authelia cannot read its storage or secrets | `journalctl --user -u authelia`, file modes |
| `502` from Caddy | Backend container down or on another network | `podman ps`, `podman inspect ... Networks` |
| OIDC `x509: unknown authority` | Caddy root CA missing from client trust bundle | §9.6 |
| OIDC `invalid_client` | Client secret mismatch after rotation | Authelia client block vs. Forgejo auth source |
| TOTP rejected | Clock drift | `chronyc tracking`, `timedatectl` |
| Browser certificate warning | Internal CA not trusted on the client | import `root.crt` |

---

## 10. Forgejo

### 10.1 Purpose

Forgejo is the source-control foundation. It hosts the repositories that Woodpecker builds and stores the OAuth application that authorises CI. It is the only service that keeps a native login form in addition to OIDC, so it remains usable if Authelia is unavailable.

| Item | Value |
|---|---|
| URL | `https://git.homelab.test` |
| Version | `17.0.1-rootless` |
| Image | `codeberg.org/forgejo/forgejo:17.0.1-rootless` |
| Container user | uid/gid 1000 inside, mapped to host `ipsix` |
| Database | SQLite at `/var/lib/gitea/data/gitea.db` |
| Data root | `/srv/homelab/data/forgejo` |
| Networks | `proxy`, `internal` |
| Host ports | `192.168.1.102:2222` (SSH) |
| SSH | `2222` inside the container, published on the LAN IP |
| Authentication | native password + Authelia OIDC |
| Health | `wget -q --spider http://127.0.0.1:3000/` |

### 10.2 Quadlet

```ini
[Unit]
Description=Forgejo Git Service (Phase 3)
After=network-online.target
Wants=network-online.target

[Container]
Image=codeberg.org/forgejo/forgejo:17.0.1-rootless
ContainerName=forgejo

# Rootless image runs as uid/gid 1000 inside. keep-id keeps that identity
# aligned with host user ipsix (uid 1000) so bind mounts stay writable.
UserNS=keep-id:uid=1000,gid=1000
Environment=USER_UID=1000 USER_GID=1000

# Network Segmentation
Network=proxy
Network=internal

# Built-in SSH for git over SSH (LAN only)
PublishPort=192.168.1.102:2222:2222

# Data and configuration
Volume=/srv/homelab/data/forgejo:/var/lib/gitea:Z

# Caddy internal CA (needed later for OIDC TLS trust)
Volume=/srv/homelab/data/forgejo/ca/homelab-root-ca.crt:/usr/local/share/ca-certificates/homelab-root-ca.crt:ro,Z

# Internal hostname mapping for Authelia OIDC validation
AddHost=auth.homelab.test:192.168.1.102
AddHost=ci.homelab.test:192.168.1.102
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

A user-level drop-in installs the CA into the container trust store after start:

```ini
# /home/ipsix/.config/systemd/user/forgejo.service.d/10-ca-trust.conf
[Service]
ExecStartPost=-/usr/bin/podman exec -u 0 forgejo /usr/sbin/update-ca-certificates
```

The `-` prefix means a trust-store refresh failure does not stop Forgejo. The unit still starts, and the failure is visible in the journal.

### 10.3 Why `keep-id` is mandatory

The rootless image runs as uid 1000 (`git`). Rootless Podman normally maps container uid 1000 to a subordinate host UID such as 100000, which cannot write a directory owned by host uid 1000. Without the mapping the container fails with:

```text
chmod: /var/lib/gitea/git: Operation not permitted
/var/lib/gitea/git is not writable
docker setup failed
```

`UserNS=keep-id:uid=1000,gid=1000` pins the mapping. A fresh deployment must create the data directory owned by `ipsix`:

```bash
sudo install -d -o ipsix -g ipsix -m 0755 /srv/homelab/data/forgejo
```

### 10.4 Configuration

The effective file is `/srv/homelab/data/forgejo/custom/conf/app.ini`. Secrets are redacted below.

```ini
APP_NAME = IPSix's Forge
RUN_USER = git
RUN_MODE = prod
APP_SLOGAN = <REDACTED>
WORK_PATH = /var/lib/gitea

[repository]
ROOT = /var/lib/gitea/git/repositories

[repository.local]
LOCAL_COPY_PATH = /tmp/gitea/local-repo

[repository.upload]
TEMP_PATH = /tmp/gitea/uploads

[server]
APP_DATA_PATH = /var/lib/gitea
SSH_DOMAIN = git.homelab.test
HTTP_PORT = 3000
ROOT_URL = https://git.homelab.test/
DISABLE_SSH = false
START_SSH_SERVER = true
SSH_PORT = 2222
SSH_LISTEN_PORT = 2222
BUILTIN_SSH_SERVER_USER = git
LFS_START_SERVER = true
DOMAIN = git.homelab.test
LFS_JWT_SECRET = <REDACTED>
OFFLINE_MODE = true

[database]
PATH = /var/lib/gitea/data/gitea.db
DB_TYPE = sqlite3
HOST = localhost:3306
NAME = gitea
USER = root
PASSWD = <REDACTED>
SCHEMA =
SSL_MODE = disable
LOG_SQL = false

[session]
PROVIDER_CONFIG = /var/lib/gitea/data/sessions
PROVIDER = file

[picture]
AVATAR_UPLOAD_PATH = /var/lib/gitea/data/avatars
REPOSITORY_AVATAR_UPLOAD_PATH = /var/lib/gitea/data/repo-avatars

[attachment]
PATH = /var/lib/gitea/data/attachments

[log]
ROOT_PATH = /var/lib/gitea/data/log
MODE = console
LEVEL = info

[security]
INSTALL_LOCK = true
SECRET_KEY = <REDACTED>
REVERSE_PROXY_LIMIT = 1
INTERNAL_TOKEN = <REDACTED>
PASSWORD_HASH_ALGO = <REDACTED>

[service]
DISABLE_REGISTRATION = true
REQUIRE_SIGNIN_VIEW = false
REGISTER_EMAIL_CONFIRM = false
ENABLE_NOTIFY_MAIL = false
ALLOW_ONLY_EXTERNAL_REGISTRATION = false
ENABLE_CAPTCHA = false
DEFAULT_KEEP_EMAIL_PRIVATE = false
DEFAULT_ALLOW_CREATE_ORGANIZATION = true
DEFAULT_ENABLE_TIMETRACKING = true
NO_REPLY_ADDRESS = noreply.localhost

[lfs]
PATH = /var/lib/gitea/git/lfs

[mailer]
ENABLED = false

[openid]
ENABLE_OPENID_SIGNIN = false
ENABLE_OPENID_SIGNUP = false

[cron.update_checker]
ENABLED = true

[repository.pull-request]
DEFAULT_MERGE_STYLE = merge

[repository.signing]
DEFAULT_TRUST_MODEL = committer

[oauth2]
JWT_SECRET = <REDACTED>

[oauth2_client]
ENABLE_AUTO_REGISTRATION = true
ACCOUNT_LINKING = auto
UPDATE_AVATAR = true

[webhook]
ALLOWED_HOST_LIST = external,loopback,private
```

Key decisions:

- **SQLite**, not PostgreSQL. Adequate for a single user and a handful of repositories. Backups must use a consistent SQLite copy.
- **`OFFLINE_MODE = true`** prevents outbound asset fetches. The instance is self-contained.
- **Registration disabled.** Accounts arrive through OIDC or are created by an admin.
- **`REVERSE_PROXY_LIMIT = 1`** because exactly one proxy (Caddy) sits in front.
- **`ALLOWED_HOST_LIST = external,loopback,private`** lets Forgejo deliver webhooks to Woodpecker over the private `proxy` network.
- **`START_SSH_SERVER = true`** with internal port 2222, published to the host as `192.168.1.102:2222` via the Quadlet's `PublishPort`. Use `ssh://git@git.homelab.test:2222/OWNER/REPO.git`.

### 10.5 Data layout

```text
/srv/homelab/data/forgejo/                 0755 ipsix:ipsix
├── custom/conf/app.ini                    configuration
├── data/gitea.db                          SQLite database
├── git/repositories/                      bare repositories
├── git/lfs/                               LFS objects
├── ssh/gitea.rsa                          internal SSH host key (0600)
├── jwt/private.pem                        JWT signing key (0600)
├── actions_id_token/private.pem           Actions token key (0600)
├── indexers/                              issue search index
├── log/                                   application log
├── ca/homelab-root-ca.crt                 Caddy root CA copy
└── tmp/, queues/, repo-archive/, packages/
```

`custom`, `git`, and `indexers` are `0700`. The `forgejo_config` directory at `/srv/homelab/data/forgejo_config` is an empty historical leftover from an earlier mount; nothing uses it now. It can be archived or removed after confirming it is empty.

### 10.6 Repositories and identities

Verified in the live database and on disk:

| Item | Value |
|---|---|
| Admin user | `BM6` |
| Repositories | `BM6/ci-smoke`, `BM6/bumba`, `BM6/supply-chain-demo` |
| OAuth applications | includes Woodpecker |
| Authentication sources | `authelia` (OIDC) |
| Access tokens | none |
| Registration | disabled |

`BM6/bumba` is a minimal repository. `BM6/ci-smoke` exercises the pipeline and has a fixed health path. `BM6/supply-chain-demo` is the full supply-chain demonstration described in [Chapter 13](#13-cicd-supply-chain-pipeline).

### 10.7 OIDC integration

Authelia hosts the client `forgejo`. Forgejo stores the matching authentication source:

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

The source name defines the callback path:

```text
--name authelia  ->  /user/oauth2/authelia/callback
```

This must exactly match the redirect URI in Authelia. A mismatch produces `redirect_uri` errors.

`ACCOUNT_LINKING = auto` links the OIDC identity to the existing local account with the same email. This is acceptable because the email claim comes from Authelia's trusted user database, not from an arbitrary provider.

Verify the redirect without completing a login:

```bash
curl -sk -o /dev/null -D - https://git.homelab.test/user/oauth2/authelia \
  | grep -i '^location'
```

Expected prefix:

```text
https://auth.homelab.test/api/oidc/authorization?client_id=forgejo&redirect_uri=...
```

### 10.8 Install and first-run procedure (reprovisioning)

1. Create the data directory owned by uid 1000:

```bash
sudo install -d -o ipsix -g ipsix -m 0755 /srv/homelab/data/forgejo
```

2. Copy the Caddy root certificate:

```bash
sudo install -d -o ipsix -g ipsix -m 0755 /srv/homelab/data/forgejo/ca
sudo install -o ipsix -g ipsix -m 0644 \
  /srv/homelab/data/caddy/data/caddy/pki/authorities/local/root.crt \
  /srv/homelab/data/forgejo/ca/homelab-root-ca.crt
```

3. Write the Quadlet and drop-in, then:

```bash
systemctl --user daemon-reload
systemctl --user start forgejo.service
```

4. Visit `https://git.homelab.test/` and complete the installer:
   - database: SQLite, path `/var/lib/gitea/data/gitea.db`;
   - application URL: `https://git.homelab.test/`;
   - SSH server: built-in, port 2222;
   - admin account: choose a new name and password.

5. Add the OIDC source and the `[oauth2_client]` block.

6. Restart and verify.

The installer writes `INSTALL_LOCK = true`; after that the web installer is unavailable.

### 10.9 Verification

```bash
systemctl --user status forgejo.service --no-pager
podman inspect forgejo --format '{{.State.Health.Status}} restarts={{.RestartCount}}'
podman exec forgejo sh -c 'wget -qO- http://127.0.0.1:3000/ | head -c 100'
curl -sk -o /dev/null -w '%{http_code}\n' https://git.homelab.test/
podman exec -u git forgejo gitea admin user list
podman exec -u git forgejo forgejo --version
```

### 10.10 Backup, upgrade, rollback

**Backup.** Stop the service or use SQLite's backup API, then copy the whole data tree; repositories, LFS objects, and the database must stay consistent.

```bash
systemctl --user stop forgejo.service
sudo tar -C /srv/homelab/data -czf /srv/homelab/backups/forgejo-$(date +%F).tar.gz forgejo
systemctl --user start forgejo.service
```

A live filesystem copy of `gitea.db` can be inconsistent. Prefer stop-copy-start or:

```bash
podman exec forgejo sh -c 'sqlite3 /var/lib/gitea/data/gitea.db ".backup /var/lib/gitea/data/backup.db"'
```

Only the second form is safe while the service runs, and the backup file must then be copied out.

**Upgrade.** Forgejo major upgrades are sequential: never jump from 16 to 18. Read the release notes, back up, bump the image tag in the Quadlet, `daemon-reload`, restart, and verify the migration in the logs.

**Rollback.** Keep the previous image tag and a matching data backup. A downgrade after a schema migration may not work; the backup is the real rollback.

### 10.11 Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `is not writable` at start | Missing `keep-id` or wrong ownership | Add `UserNS=keep-id:uid=1000,gid=1000`; `chown -R ipsix:ipsix` |
| `502` from Caddy | Forgejo down or not on `proxy` | `podman ps`; `podman inspect forgejo` networks |
| OIDC discovery fails with x509 error | Caddy CA not trusted | Check the mounted CA and `update-ca-certificates` drop-in |
| `redirect_uri` mismatch | Auth source name differs from Authelia URI | Rename source or fix Authelia client |
| Webhook not delivered | `ALLOWED_HOST_LIST` too restrictive | Add `private`; verify Woodpecker URL |
| Login works but no admin rights | Group claim not mapped | Check `--group-claim-name groups --admin-group admins` |
| SSH clone fails | Port 2222 not reachable | Check `podman port forgejo` shows `2222/tcp -> 192.168.1.102:2222`, UFW rule 8 is present, and the URL includes `:2222` |

---

## 11. Woodpecker CI

### 11.1 Purpose and architecture

Woodpecker runs pipelines for Forgejo repositories. It is split into a server (UI, API, scheduler, database) and an agent (executes steps). The agent uses the rootless Podman socket as a Docker-compatible backend, so each pipeline step is a sibling container on the `ci` network.

```text
Forgejo --webhook--> Caddy (ci.homelab.test/api/hook)
                          |
                          v
                   woodpecker-server :8000/:9000
                          |            |
                          |            +--> SQLite
                          |
                     gRPC :9000
                          |
                          v
                   woodpecker-agent
                          |
                          +--> /run/user/1000/podman/podman.sock
                          |
                          +--> step containers on `ci`
                          |
                          +--> Zot over `proxy`/LAN
```

| Item | Server | Agent |
|---|---|---|
| Version | `v3.20.1` | `v3.20.1` |
| Image | `docker.io/woodpeckerci/woodpecker-server:v3.20.1` | `docker.io/woodpeckerci/woodpecker-agent:v3.20.1` |
| Networks | `ci`, `proxy` | `ci` |
| Host ports | none | none |
| Data | `/srv/homelab/data/woodpecker/server` | `/srv/homelab/data/woodpecker/agent` |
| Database | SQLite `woodpecker.sqlite` | n/a |
| Backend | n/a | Docker API over Podman socket |
| Concurrency | n/a | 2 workflows |

### 11.2 Server Quadlet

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

# The server image runs as uid/gid 1000 (woodpecker). keep-id aligns that
# with host user ipsix (uid 1000) so the SQLite data directory stays writable.
UserNS=keep-id:uid=1000,gid=1000

Volume=/srv/homelab/data/woodpecker/server:/var/lib/woodpecker:Z
Volume=/srv/homelab/data/woodpecker/agent_secret:/etc/woodpecker/agent-secret:ro,Z
Volume=/srv/homelab/data/woodpecker/grpc_secret:/etc/woodpecker/grpc-secret:ro,Z
Volume=/srv/homelab/data/woodpecker/forgejo_client_secret:/etc/woodpecker/forgejo-client-secret:ro,Z
# Trust Caddy internal CA when calling https://git.homelab.test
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
Environment=WOODPECKER_FORGEJO_CLIENT=<REDACTED_CLIENT_ID>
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

The Forgejo OAuth **client ID** is not a secret and is visible in the live unit. Its **secret** is stored at `/srv/homelab/data/woodpecker/forgejo_client_secret` with mode `0600`.

`WOODPECKER_DEFAULT_CLONE_PLUGIN=docker.io/woodpeckerci/plugin-git:2.11.0` fixes a real failure: the clone plugin shipped with the server was incompatible with the repository clone path, producing a pipeline that never started. Pinning the newer plugin resolved it.

### 11.3 Agent Quadlet

```ini
[Unit]
Description=Woodpecker CI Agent
After=network-online.target woodpecker-server.service podman.socket
Requires=podman.socket
Wants=network-online.target

[Container]
Image=docker.io/woodpeckerci/woodpecker-agent:v3.20.1
ContainerName=woodpecker-agent

Network=ci

# Agent runs as root inside the container. Under rootless Podman that maps to
# host uid 1000, which is exactly who owns the Podman socket.
Volume=/srv/homelab/data/woodpecker/agent:/var/lib/woodpecker:Z
Volume=/srv/homelab/data/woodpecker/agent_secret:/etc/woodpecker/agent-secret:ro,Z
Volume=/run/user/1000/podman/podman.sock:/run/podman/podman.sock
# Give every pipeline step container the host trust store (Caddy internal CA)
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

Why each unusual value exists:

- `passthrough:///woodpecker-server:9000` avoids gRPC's own DNS resolver. The container-name resolver in this environment failed for plain `woodpecker-server:9000`, producing `name resolver error`. `passthrough` passes the address directly.
- The Podman socket is mounted at `/run/podman/podman.sock`, and every step container receives the same socket. This is what makes docker-in-docker-style steps work without a Docker daemon.
- `WOODPECKER_BACKEND_DOCKER_VOLUMES` injects the host CA bundle and socket into every step container, so steps can reach `registry.homelab.test` over TLS.
- `Requires=podman.socket` makes the agent fail fast if the user socket is missing.
- Concurrency is 2. More parallel workflows on a 4-core laptop with a spinning disk cause I/O contention.

### 11.4 Secrets

```text
/srv/homelab/data/woodpecker/
├── agent_secret                 0600
├── grpc_secret                  0600
├── forgejo_client_secret        0600
├── server/                      server state and SQLite
└── agent/                       agent state and agent.conf
```

Repository-level secrets defined in Woodpecker:

| Secret | Used by |
|---|---|
| `zot_user` | build, SBOM, vulnerability scan, SBOM publication |
| `zot_password` | same |
| `cosign_password` | signing |
| `cosign_key` | signing |

Secrets are injected as environment variables into the step that declares them. They must never be echoed or written into an artifact.

### 11.5 Forgejo integration

A Forgejo OAuth application authorises Woodpecker. The OAuth app exists in Forgejo, and Woodpecker is configured with:

```text
WOODPECKER_FORGEJO=true
WOODPECKER_FORGEJO_URL=https://git.homelab.test
WOODPECKER_FORGEJO_CLIENT=<client id>
WOODPECKER_FORGEJO_SECRET_FILE=/etc/woodpecker/forgejo-client-secret
```

`WOODPECKER_OPEN=true` allows any Forgejo user to log in to Woodpecker; `WOODPECKER_ADMIN=BM6` grants the admin role. This is acceptable on a single-user instance but is a risk if more Forgejo accounts are created.

Forgejo delivers webhooks to `https://ci.homelab.test/api/hook...`. Caddy bypasses Authelia only for `/api/hook*` and `/healthz`; everything else requires a session.

### 11.6 Activated repositories and pipeline history

| Repository | Pipelines | Final state |
|---|---|---|
| `BM6/ci-smoke` | early smoke pipelines | green |
| `BM6/Bumba` | early pipelines | green |
| `BM6/supply-chain-demo` | 1–7 | 6 and 7 green |
| `BM6/learn-go` | #1 | green (fmt; vet/test skipped until `go.mod` exists) |
| `BM6/learn-rust` | #1 | green (fmt; clippy/test skipped until `Cargo.toml` exists) |

The agent registers itself as agent id 4 with backend `docker` and capacity 2. This is normal after recreating the agent container; the registration is keyed by the agent secret, not by container identity.

### 11.7 Verification

```bash
systemctl --user status woodpecker-server.service woodpecker-agent.service --no-pager
podman logs --tail 100 woodpecker-server
podman logs --tail 100 woodpecker-agent
curl -sk -o /dev/null -w '%{http_code}\n' https://ci.homelab.test/healthz
curl -sk -o /dev/null -w '%{http_code}\n' https://ci.homelab.test/
```

End-to-end test: push a commit to `BM6/ci-smoke`, open the Woodpecker UI, and confirm a new pipeline appears and completes. A webhook failure is visible in Forgejo's repository settings under Webhooks → Recent Deliveries.

### 11.8 Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Agent logs `name resolver error` / `connection refused` to server | gRPC DNS resolution | Keep `passthrough:///woodpecker-server:9000` |
| Pipeline never starts, no steps | Clone plugin incompatibility | Keep `WOODPECKER_DEFAULT_CLONE_PLUGIN=...plugin-git:2.11.0` |
| Steps cannot reach the registry | CA bundle missing in step container | Mount `/etc/ssl/certs` into steps via backend volumes |
| `permission denied` on Podman socket | Agent not mapped to uid 1000 or socket absent | Check `podman.socket` and the socket mount |
| Webhook returns 302 | Caddy forward-auth intercepted `/api/hook` | Keep the `@bypass` matcher; verify path |
| Pipeline hangs during build | Disk I/O saturation or concurrency too high | Reduce `WOODPECKER_MAX_WORKFLOWS`; check `iostat` |
| Agent not listed | Agent secret mismatch | Compare `/srv/homelab/data/woodpecker/agent_secret` with server config |

### 11.9 Backup, upgrade, rollback

The state is small: the SQLite database, `agent.conf`, and the secrets. Stop both units before copying:

```bash
systemctl --user stop woodpecker-agent.service woodpecker-server.service
sudo tar -C /srv/homelab/data -czf /srv/homelab/backups/woodpecker-$(date +%F).tar.gz woodpecker
systemctl --user start woodpecker-server.service woodpecker-agent.service
```

Upgrade server and agent **together** to the same version. Mixed versions can break the gRPC protocol. Bump both image tags, `daemon-reload`, restart server then agent, and verify a pipeline. Keep the prior tags for rollback.

### 11.10 GitHub push mirroring

Two private learning repositories exist in Forgejo: `BM6/learn-go` and `BM6/learn-rust` (created 2026-12-01, empty, default branch `main`). Each is meant to be copied to a same-named **empty** GitHub repository on every push.

Use one of two delivery models; do not enable both at once.

**A. Forgejo native push mirror (simple, recommended).** Forgejo pushes to GitHub itself on every commit. The GitHub side needs a fine-grained PAT restricted to the two repositories with **Contents: read and write**. In Forgejo: repository → **Settings → Repository → Push Mirrors → Add Push Mirror**:

| Field | Value |
|---|---|
| Git remote URL | `https://github.com/<github-user>/learn-go.git` |
| Username | GitHub username |
| Password | the PAT (entered in the UI; never written down here) |
| Sync when commits are pushed | on |

The token is stored encrypted in Forgejo's database. Do not put it in a shell command, a doc, or chat. Because this host is LAN-only, GitHub cannot call back; the mirror is outbound only, which is all that is needed.

Two settings are easy to miss and both cause `403 Write access to repository not granted`:

- A fine-grained PAT does **not** inherit write access. **Contents: Read and write** must be set explicitly on the token, and the two repositories must be listed under "Only select repositories". Editing the token later is enough; the string does not change.
- **"Sync when commits are pushed" is per mirror**, not global. Enable it on each repository's mirror, otherwise it only runs on the interval.

Verified 2026-12-01: both mirrors push successfully and the GitHub commits match Forgejo (`learn-go` `deaf41c`, `learn-rust` `c285c76`).

**B. CI-gated push (checks must pass first).** Skip the push mirror and add a Woodpecker secret named `github_token`, then a final pipeline step that pushes only after the test steps succeed:

```yaml
when:
  - event: push
    branch: main

steps:
  - name: checks
    image: golang:1.24
    commands:
      - test -z "$(gofmt -l .)"
      - go vet ./...
      - go test ./...

  - name: push-to-github
    image: alpine/git:2.45.2
    environment:
      GITHUB_TOKEN:
        from_secret: github_token
    commands:
      - git config --global credential.helper store
      - printf 'https://x-access-token:%s@github.com\n' "$${GITHUB_TOKEN}" > "$${HOME}/.git-credentials"
      - git remote add github https://github.com/<github-user>/learn-go.git
      - git push github "HEAD:refs/heads/$${CI_COMMIT_BRANCH}"
      - git push github --tags
```

Woodpecker aborts the pipeline when a step fails, so a red build never reaches GitHub. Verified: the `ci` network can reach `github.com`, and the Forgejo container can `git ls-remote` it.

**Verification:** `git ls-remote` from the server for reachability, and a test commit for delivery:

```bash
podman exec forgejo sh -c 'git ls-remote https://github.com/<github-user>/learn-go.git HEAD'
# after a push to Forgejo, the GitHub repo should show the same commit
```

Anonymous access to `https://git.homelab.test/BM6/learn-go` returns `404` by design: Forgejo hides private repositories.

**Cloning and pushing from a workstation.** Git over HTTPS has no credential cache by default, so it prompts on every push. Choose one:

- **SSH (recommended).** Forgejo's built-in SSH is published at `192.168.1.102:2222`, so the URL must include the port: `ssh://git@git.homelab.test:2222/BM6/learn-go.git`. Add the workstation's public key under Forgejo → **Settings → SSH / GPG Keys**, then `ssh -p 2222 -T git@git.homelab.test` should answer `Hi BM6!`. An optional `~/.ssh/config` block (`Host git.homelab.test` / `Port 2222` / `User git`) allows the short `git@git.homelab.test:BM6/learn-go.git`.
- **HTTPS with a credential helper.** Create an access token in Forgejo (**Settings → Applications**), then set `git config --global credential.helper store` (writes `~/.git-credentials`, mode `0600`) or `cache --timeout=86400` (memory only). Use the token as the password, not the login password. On a desktop, `libsecret` (Linux) or `osxkeychain` (macOS) keeps it encrypted instead of plaintext.

CI runs on **Forgejo** pushes only; the GitHub mirror never triggers Woodpecker, because GitHub cannot reach this LAN.

---

## 12. Zot OCI registry

### 12.1 Purpose and design

Zot is the private OCI registry. It stores the images built by CI and serves them to Podman clients. It implements the OCI Distribution Spec, exposes a UI, search, Prometheus metrics, deduplication, scrubbing, and garbage collection, and uses no external database.

| Item | Value |
|---|---|
| URL | `https://registry.homelab.test` |
| Version | `v2.1.23` |
| Image | `ghcr.io/project-zot/zot:v2.1.23` |
| Container user | uid/gid 65532, mapped to host `ipsix` |
| Network | `proxy` |
| Host ports | none |
| Storage | `/srv/homelab/data/zot/registry` |
| Auth | htpasswd for machines, Authelia OIDC for browsers |
| Forward-auth | **none, by design** |

Zot is not behind Caddy forward-auth. OCI clients expect a `401` challenge and then retry with credentials; a `302` to an HTML login page breaks the protocol. Zot therefore enforces authentication itself and returns the correct challenge.

### 12.2 Quadlet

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

[Service]
Restart=always
RestartSec=10
TimeoutStartSec=300

[Install]
WantedBy=default.target
```

Zot is distroless: there is no shell, `curl`, or `wget`, so no in-container health check is possible. Liveness is tested through Caddy with `curl https://registry.homelab.test/v2/` expecting `401`.

### 12.3 Configuration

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

Design notes:

- `externalUrl` must match the public hostname, or OIDC redirects and token audience checks fail.
- `dedupe` plus `gc` saves space on a small disk. GC runs daily with a one-hour delay.
- `scrub` verifies blob integrity daily. On a failing HDD this is valuable, but it adds I/O.
- Access control grants everything to the single user `ipsix`. There is no anonymous read. This is intentional.
- `failDelay: 3` slows brute-force attempts against htpasswd.

### 12.4 Credentials

```text
/srv/homelab/data/zot/
├── config.json                0640
├── htpasswd                   0640 (bcrypt entry for ipsix)
├── .registry_password         0600 (plaintext for automation)
├── session-keys.json          0600
├── oidc-credentials.json      0600
└── registry/                  0750 (blob store)
```

Create or rotate the htpasswd entry without putting the password in shell history:

```bash
podman run --rm -it docker.io/library/httpd:2.4-alpine \
  htpasswd -Bc /tmp/htpasswd ipsix
# then install the generated file with correct ownership
```

The htpasswd file must contain a bcrypt hash. Zot does not accept plaintext entries.

The OIDC credentials file contains a JSON object with the client ID and secret issued by Authelia for the `zot` client. It is `0600` and mounted read-only.

### 12.5 Registry contents

```text
ipsix/alpine:smoke
ipsix/supply-chain-demo:1e4a86fd5bf8beb3ca965051e452a689452fc071
ipsix/supply-chain-demo:a2af825ca98e9f2d1396a373ec15c31de886e7d7
ipsix/supply-chain-demo:sbom-1e4a86fd5bf8beb3ca965051e452a689452fc071
```

`ipsix/alpine:smoke` is a connectivity test. The `supply-chain-demo` tags are real CI outputs; the `sbom-...` tag is an explicit SBOM-bearing tag from an earlier pipeline revision. Current pipeline SBOMs are attached as OCI referrers rather than pushed as tags.

### 12.6 Client configuration

Podman clients must trust the Caddy internal CA for `registry.homelab.test`:

```bash
sudo mkdir -p /etc/containers/certs.d/registry.homelab.test
sudo cp root.crt /etc/containers/certs.d/registry.homelab.test/ca.crt
```

Then:

```bash
podman login registry.homelab.test
podman pull registry.homelab.test/ipsix/alpine:smoke
podman push <local-image> registry.homelab.test/ipsix/<name>:<tag>
```

For non-interactive use, `--password-stdin` avoids shell history:

```bash
printf '%s' "$ZOT_PASSWORD" | podman login --username ipsix --password-stdin registry.homelab.test
```

### 12.7 Verification

```bash
# unauthenticated must be 401
curl -sk -o /dev/null -w '%{http_code}\n' https://registry.homelab.test/v2/

# authenticated catalogue
curl -sk -u ipsix:"$ZOT_PASSWORD" https://registry.homelab.test/v2/_catalog
curl -sk -u ipsix:"$ZOT_PASSWORD" https://registry.homelab.test/v2/ipsix/supply-chain-demo/tags/list

# UI and OIDC discovery
curl -sk -o /dev/null -w '%{http_code}\n' https://registry.homelab.test/
curl -sk https://auth.homelab.test/.well-known/openid-configuration | head -c 200
```

From the host, `podman login` may need `--tls-verify=false` only if the CA is not installed. Prefer installing the CA; do not normalise insecure flags.

### 12.8 Backup, garbage collection, recovery

The registry is content-addressed. A consistent backup requires stopping Zot or using its scrub/GC state:

```bash
systemctl --user stop zot.service
sudo tar -C /srv/homelab/data -czf /srv/homelab/backups/zot-$(date +%F).tar.gz zot
systemctl --user start zot.service
```

Losing the registry is recoverable: CI can rebuild images from source. Losing the signing key is not recoverable for old signatures; back up `/srv/homelab/data/signing` separately and securely.

Manual GC is not normally needed because `gc: true` runs every 24 hours. If the disk fills, inspect first:

```bash
du -sh /srv/homelab/data/zot/registry
podman logs --tail 100 zot
```

Do not delete blob directories by hand. Use the Zot API or a tested GC procedure.

### 12.9 Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `401` on every request, even with credentials | htpasswd not bcrypt, or user mismatch | Regenerate with `htpasswd -B` |
| `x509: certificate signed by unknown authority` | CA not trusted by client or Zot | Install CA in client certs.d and host bundle |
| OIDC login redirects to wrong host | `externalUrl` mismatch | Set `https://registry.homelab.test` |
| `blob upload unknown` | Interrupted upload or storage permissions | Check `0600`/`0750` modes and free space |
| Disk fills repeatedly | Dedupe/GC not running or many tags | Inspect GC logs; remove unused tags via API |
| UI loads but push fails | Forward-auth accidentally added | Remove Authelia from the Zot vhost |
| `413` on large layers | Proxy limit | Caddy does not limit by default; check client and disk |

---
## 13. CI/CD supply-chain pipeline

### 13.1 Purpose

The pipeline turns a source commit into a signed, SBOM-bearing container image and refuses to accept an artifact that fails a policy gate. It is a Woodpecker pipeline defined entirely in the repository's `.woodpecker.yml`; there is no Jenkins, GitLab, or GitHub Actions component.

The reference repository is `BM6/supply-chain-demo`. The pipeline is a **software supply-chain demonstration**, not the build system for the homelab's own services. The homelab's containers are deployed from upstream images by Quadlet, not built here.

### 13.2 The demonstration application

The repository builds a tiny Flask service. Three files matter:

`Dockerfile`:

```dockerfile
FROM python:3.13.13-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

# The slim base ships an outdated perl-base with three CRITICAL CVEs that have
# published Debian fixes. Pull only that package forward, then drop the lists.
RUN apt-get update \
 && apt-get install -y --no-install-recommends perl-base \
 && rm -rf /var/lib/apt/lists/*

COPY requirements.txt ./
RUN pip install --no-cache-dir --requirement requirements.txt

COPY app.py ./

RUN useradd --uid 10001 --no-create-home --shell /usr/sbin/nologin app
USER 10001

EXPOSE 8000

# Production WSGI server instead of Flask's development server.
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "app:app"]
```

`app.py`:

```python
from flask import Flask, jsonify

app = Flask(__name__)


@app.get("/")
def index():
    return jsonify(service="supply-chain-demo", status="ok")


@app.get("/healthz")
def healthz():
    return jsonify(status="pass")
```

Two decisions in the Dockerfile are deliberate and documented in build history:

- **`perl-base` pulled forward.** The `python:3.13-slim` base carried three CRITICAL CVEs in `perl-base` with published Debian fixes. Installing the current `perl-base` removed them so the vulnerability gate is honest rather than permanently red.
- **`gunicorn`, not the Flask dev server.** Semgrep flagged the development server as a blocking finding. A production WSGI server clears it.
- **`USER 10001`.** The image does not run as root.

### 13.3 Pipeline steps

The pipeline runs on `push`, `tag`, and `manual` events and has ten steps. Order is enforced with `depends_on`.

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

### 13.4 The two image-shape rules

Woodpecker runs a `commands:` step by generating a POSIX script and executing it through `/bin/sh`. Two consequences shaped the pipeline:

1. **Distroless images have no `/bin/sh`.** `syft` and `cosign` are distroless. Their arguments must be passed directly through `entrypoint:`, not `commands:`.
2. **The tool binary must be on `PATH` for `commands:` steps.** `osv-scanner` lives at `/osv-scanner` and is not on `PATH`, so it is invoked with the absolute path. `gitleaks`, `semgrep`, `trivy`, `oras`, `podman` are on `PATH`.

Woodpecker substitutes `${VAR}` in the YAML at parse time (the pipeline is run through an environment-substitution pass). Secrets are not in that substitution environment, so inside `commands:` the shell form `$${VAR}` is used to defer expansion to runtime.

### 13.5 Policy gate

The final step runs five Rego rulesets through `conftest`. Each is a separate invocation so a failure names the concern.

`policy/check.sh`:

```sh
#!/bin/sh
# Policy gate. Runs every ruleset against the file it was written for.
#
# Each check is a separate conftest invocation so a failure names the concern
# directly, and so the parser is explicit: conftest guesses "container" from a
# *.container filename and fails, so Quadlets must pass --parser ini.
set -eu

status=0

check() {
	label=$1
	shift
	printf '\n== %s\n' "$label"
	if ! conftest test "$@"; then
		status=1
	fi
}

check "Dockerfile base image pinning" \
	--policy policy/pinning.rego --parser dockerfile --data policy/pins.json Dockerfile

check "CI config image pinning" \
	--policy policy/pinning.rego --parser yaml --data policy/pins.json .woodpecker.yml

check "artifact signed and SBOM attached" \
	--policy policy/referrers.rego referrers.json

check "SBOM content" \
	--policy policy/sbom.rego sbom.spdx.json

check "vulnerability thresholds" \
	--policy policy/vuln.rego trivy.json

printf '\n== policy gate: %s\n' "$([ "$status" -eq 0 ] && echo PASS || echo FAIL)"
exit "$status"
```

#### 13.5.1 `policy/pinning.rego`

One ruleset governs three input shapes: the Dockerfile (dockerfile parser → array of instructions), `.woodpecker.yml` (yaml parser → `input.steps[].image`), and Quadlets (ini parser → `input.Container.Image`).

```rego
# Image pinning policy — the mechanical form of build book §55.
#
# One ruleset, three input shapes, so the same rule governs the Dockerfile, the
# CI config, and the Quadlets:
#
#   Dockerfile        dockerfile parser -> array of instructions (Cmd == "from")
#   .woodpecker.yml   yaml parser       -> input.steps[].image
#   *.container       ini parser        -> input.Container.Image
#
# Quadlets must be read with --parser ini; conftest has no quadlet parser and
# guesses "container" from the filename, which fails.
package main

import rego.v1

# Tags that move. None of these may appear anywhere.
floating := {"latest", "main", "master", "stable", "nightly", "edge", "dev", "rolling", "current"}

# --------------------------------------------------------------------------
# Reference collection
# --------------------------------------------------------------------------

# FROM lines. A reference that matches a stage declared earlier with `AS` is a
# stage alias (`FROM builder`), not an image. Anything else must be an image,
# including an untagged one like `FROM python`, which is a real violation.
base_refs contains r if {
	is_array(input)
	some instruction in input
	instruction.Cmd == "from"
	r := instruction.Value[0]
	not is_alias(r)
}

stage_names contains name if {
	is_array(input)
	some instruction in input
	instruction.Cmd == "from"
	count(instruction.Value) >= 3
	lower(instruction.Value[1]) == "as"
	name := instruction.Value[2]
}

ci_refs contains r if {
	is_object(input)
	some step in input.steps
	step.image
	r := step.image
}

quadlet_refs contains r if {
	is_object(input)
	input.Container.Image
	r := input.Container.Image
}

all_refs contains r if base_refs[r]
all_refs contains r if ci_refs[r]
all_refs contains r if quadlet_refs[r]

is_alias(r) if stage_names[r]
is_alias(r) if r == "scratch"

# --------------------------------------------------------------------------
# Reference parsing
# --------------------------------------------------------------------------

tag_of(r) := t if {
	not contains(r, "@")
	i := indexof(r, ":")
	i > 0
	t := substring(r, i + 1, -1)
}

repo_of(r) := p if {
	not contains(r, "@")
	contains(r, ":")
	p := substring(r, 0, indexof(r, ":"))
}

repo_of(r) := p if {
	contains(r, "@")
	p := substring(r, 0, indexof(r, "@"))
}

repo_of(r) := r if {
	not contains(r, "@")
	not contains(r, ":")
}

# An exact pin is major.minor or major.minor.patch, optionally followed by a
# variant suffix (3.13.13-slim, 17.0.1-rootless, 2.11.9) and optionally
# prefixed with v (v3.20.1). A bare major (3) is not an exact pin.
is_exact(t) if regex.match(`^v?[0-9]+\.[0-9]+(\.[0-9]+)?([-._][A-Za-z0-9._-]+)*$`, t)

# --------------------------------------------------------------------------
# Violations
# --------------------------------------------------------------------------

deny contains msg if {
	some r in all_refs
	not contains(r, "@")
	not contains(r, ":")
	msg := sprintf("image %q has no tag; pin an exact version", [r])
}

deny contains msg if {
	some r in all_refs
	tag := tag_of(r)
	floating[tag]
	msg := sprintf("image %q uses floating tag %q", [r, tag])
}

deny contains msg if {
	some r in all_refs
	tag := tag_of(r)
	not floating[tag]
	not is_exact(tag)
	msg := sprintf("image %q uses tag %q, which is not an exact version (bare major or branch)", [r, tag])
}

deny contains msg if {
	some r in base_refs
	repo := repo_of(r)
	not allowed_base[repo]
	msg := sprintf("base image %q is not in the approved base-image list (policy/pins.json)", [r])
}

allowed_base[repo] if {
	some repo in data.allowed_base_images
}

warn contains msg if {
	some r in all_refs
	contains(r, "@")
	msg := sprintf("image %q is digest-pinned; also keep a readable tag for reviewability", [r])
}
```

`policy/pins.json`:

```json
{
  "allowed_base_images": [
    "python",
    "docker.io/library/python"
  ]
}
```

#### 13.5.2 `policy/referrers.rego`

Input is `oras discover --format json <repo>:<tag>`, which lists the OCI 1.1 referrers of the image manifest digest. Cosign writes the signature as a referrer and `oras attach` writes the SBOM as a referrer, so one query answers both "is it signed" and "does it have an SBOM".

```rego
# Artifact policy — the first two rules from build book §24:
#   reject unsigned artifact
#   reject missing SBOM
#
# Input is `oras discover --format json <repo>:<tag>`, which lists the OCI 1.1
# referrers of the image manifest digest. Cosign writes the signature as a
# referrer and `oras attach` writes the SBOM as a referrer, so one query answers
# both questions.
package main

import rego.v1

sigstore_bundle := "application/vnd.dev.sigstore.bundle.v0.3+json"
spdx_json := "application/spdx+json"

has_type(t) if {
	some referrer in input.referrers
	referrer.artifactType == t
}

count_type(t) := n if {
	n := count([r | some r in input.referrers; r.artifactType == t])
}

deny contains msg if {
	input.referrers
	not has_type(sigstore_bundle)
	msg := "artifact is not signed: no sigstore bundle referrer found"
}

deny contains msg if {
	input.referrers
	not has_type(spdx_json)
	msg := "artifact has no SBOM: no application/spdx+json referrer found"
}

deny contains msg if {
	input.referrers
	count_type(sigstore_bundle) > 1
	msg := sprintf("artifact carries %d signature bundles; expected exactly 1", [count_type(sigstore_bundle)])
}

deny contains msg if {
	input.referrers
	count_type(spdx_json) > 1
	msg := sprintf("artifact carries %d SBOMs; expected exactly 1", [count_type(spdx_json)])
}

deny contains msg if {
	input.referrers
	not startswith(input.digest, "sha256:")
	msg := "referrers response has no sha256 subject digest"
}
```

#### 13.5.3 `policy/sbom.rego`

Input is the SPDX document produced by Syft. An SBOM that exists but is empty satisfies nobody.

```rego
# SBOM content policy — an SBOM that exists but is empty satisfies nobody.
# Input is the SPDX document produced by Syft (sbom.spdx.json).
package main

import rego.v1

deny contains msg if {
	input.spdxVersion
	not input.name
	msg := "SBOM has no name"
}

deny contains msg if {
	input.spdxVersion
	not input.documentNamespace
	msg := "SBOM has no documentNamespace"
}

deny contains msg if {
	input.spdxVersion
	count(input.packages) == 0
	msg := "SBOM lists no packages"
}

deny contains msg if {
	input.spdxVersion
	some pkg in input.packages
	not pkg.name
	msg := sprintf("SBOM package %q has no name", [object.get(pkg, "SPDXID", "?")])
}

deny contains msg if {
	input.spdxVersion
	some pkg in input.packages
	not pkg.SPDXID
	msg := sprintf("SBOM package %q has no SPDXID", [pkg.name])
}

warn contains msg if {
	input.spdxVersion
	count(input.packages) < 10
	msg := sprintf("SBOM lists only %d packages; verify the scan targeted the image and not an empty layer", [count(input.packages)])
}
```

#### 13.5.4 `policy/vuln.rego`

Input is the full Trivy JSON report. The thresholds mirror the policy decision recorded during bring-up:

```text
CRITICAL with a published fix   -> deny  (actionable, so it must be fixed)
CRITICAL with no fix            -> report only
HIGH with a published fix       -> warn  (visible, not blocking)
```

```rego
# Vulnerability policy — mirrors build book §18.
#
#   CRITICAL with a published fix   -> deny  (actionable, so it must be fixed)
#   CRITICAL with no fix            -> report only
#   HIGH with a published fix       -> warn  (visible, not blocking)
#
# Input is the full Trivy JSON report (trivy.json) produced by the scan step.
package main

import rego.v1

deny contains msg if {
	input.Results
	some result in input.Results
	some vuln in result.Vulnerabilities
	vuln.Severity == "CRITICAL"
	vuln.FixedVersion != ""
	msg := sprintf("%s: CRITICAL %s has a fix in %s", [result.Target, vuln.VulnerabilityID, vuln.FixedVersion])
}

warn contains msg if {
	input.Results
	some result in input.Results
	some vuln in result.Vulnerabilities
	vuln.Severity == "HIGH"
	vuln.FixedVersion != ""
	msg := sprintf("%s: HIGH %s has a fix in %s", [result.Target, vuln.VulnerabilityID, vuln.FixedVersion])
}
```

**Discrepancy to know about.** The host snapshot `/srv/homelab/data/policy/pinning.rego` (used by `check-pins.sh`) is a copy of the repository version. If the repository ruleset is edited, the host copy must be refreshed with:

```bash
cp policy/pinning.rego policy/pins.json /srv/homelab/data/policy/
```

The two files can drift. When the pin gate and the CI gate disagree, the repository is authoritative.

### 13.6 Secrets

Four repository-level secrets are defined in Woodpecker (events: push, tag, manual):

| Secret | Consumed by |
|---|---|
| `zot_user` | build, SBOM, vulnerability scan, publish-sbom |
| `zot_password` | build, SBOM, vulnerability scan, publish-sbom |
| `cosign_password` | sign |
| `cosign_key` | sign |

They are injected only into the steps that declare them. They are never echoed and never written into an artifact. The build step writes a registry `DOCKER_CONFIG` file **after** the image is built, so credentials never enter the build context.

The signing key lives on the host at `/srv/homelab/data/signing/` (`cosign.key` and `cosign.password` at `0600`, `cosign.pub` at `0644`) and is injected into the pipeline as a secret. The public key `cosign.pub` is committed to the repository so the `verify` step can check the signature.

### 13.7 Pipeline history

| Pipeline | Result |
|---|---|
| 1–5 | bring-up iterations, failures documented below |
| 6 | green, 10/10 steps, push `1e4a86f` |
| 7 | green (policy gate and referrer-based SBOM publication) |

Failures fixed during bring-up, all now encoded in the pipeline:

```text
clone plugin v1.6.1 -> 2.11.0          v1.x does not read CI_REPO_CLONE_URL
syft/cosign moved to entrypoint:       distroless images have no /bin/sh
osv-scanner called as /osv-scanner     not on PATH in its image
cosign auth via DOCKER_CONFIG=.docker  registry flags do not accept env://
build step writes .docker/config.json  after push, so creds stay out of context
Dockerfile pulls perl-base forward     removes 3 CRITICAL CVEs, gate now honest
Flask dev server -> gunicorn           clears the blocking Semgrep finding
```

The SBOM moved from a pushed tag (`:sbom-<sha>`) to an OCI 1.1 **referrer** via `oras attach`, so `oras discover` finds it and the referrers policy can require it. Older registry tags `sbom-1e4a86f…` remain as historical artifacts.

### 13.8 Negative tests (proving the gate bites)

The policy rulesets were tested against deliberately broken inputs, not just the happy path:

```text
referrers.json (real)    6 tests, 6 passed
no-sbom                  artifact has no SBOM: no application/spdx+json referrer found
no-sig                   artifact is not signed: no sigstore bundle referrer found
dup-sig                  artifact carries 2 signature bundles; expected exactly 1
empty-refs               artifact has no SBOM: no application/spdx+json referrer found
sbom.spdx.json (real)    6 tests, 6 passed
sbom-empty               SBOM lists no packages
trivy.json (real)        pass
vuln-critical            CRITICAL CVE-2099-0001 has a fix in 1.2.3-1
```

These tests are the evidence that the gate is functional. A policy step that only ever passes on good input proves nothing.

### 13.9 Verification

```bash
# last pipeline state (via the UI or the Woodpecker API)
curl -sk https://ci.homelab.test/api/repos/BM6/supply-chain-demo/pipelines | head -c 400

# registry contents
curl -sk -u ipsix:"$ZOT_PASSWORD" \
  https://registry.homelab.test/v2/ipsix/supply-chain-demo/tags/list

# referrers for a tag (signature + SBOM)
oras discover --format json \
  registry.homelab.test/ipsix/supply-chain-demo:<sha>

# verify a signature
cosign verify --key cosign.pub --insecure-ignore-tlog \
  registry.homelab.test/ipsix/supply-chain-demo:<sha>
```

A pipeline is considered healthy only when the `policy` step passes on a freshly built image.

### 13.10 Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Pipeline never starts, no steps | Clone plugin incompatibility | `WOODPECKER_DEFAULT_CLONE_PLUGIN=...plugin-git:2.11.0` |
| `exec: "/bin/sh": not found` | Distroless image used with `commands:` | Move arguments to `entrypoint:` |
| `osv-scanner: not found` | Not on `PATH` | Call `/osv-scanner` |
| `cosign` cannot authenticate to Zot | Registry flags do not accept `env://` | Write `.docker/config.json` and set `DOCKER_CONFIG` |
| SBOM missing from `oras discover` | SBOM pushed as a tag instead of attached | Use `oras attach` |
| Trivy gate always red | Base image has unfixed CRITICAL CVEs | Pull the fixed package forward in the Dockerfile, or document the exception |
| Pin policy fails on a new step | New image tag is floating or bare-major | Pin an exact version |
| Secrets appear in build layers | Credentials written before the build | Write `DOCKER_CONFIG` after the build |

---

## 14. Observability

### 14.1 Overview

Three containers form the observability stack:

```text
Netdata  (metrics, host monitoring)      netdata.homelab.test
OpenObserve (logs; metrics/traces ready) observe.homelab.test
Alloy    (log shipper, no UI exposure)   internal only
```

```text
Caddy access log  ──┐
                    ├──> Alloy ──OTLP/HTTP──> OpenObserve ──> browser (via Caddy + Authelia)
Tetragon event log ─┘

Netdata ──> browser (via Caddy + Authelia)
```

There is **no Prometheus, Grafana, Loki, or Tempo**. OpenObserve is the single backend for logs, and it is configured to accept metrics and traces later. Netdata runs its own agent and stores its own history. These substitutions were deliberate choices to fit a 15 GiB host with a 2.5″ HDD; the larger stack was evaluated and not deployed.

### 14.2 Netdata

| Item | Value |
|---|---|
| URL | `https://netdata.homelab.test` |
| Version | `v2.12.3` |
| Image | `docker.io/netdata/netdata:v2.12.3` |
| Network | `proxy` |
| Host ports | none |
| Auth | Caddy forward-auth (Authelia) |
| Data | `/srv/homelab/data/netdata/{config,lib,cache}` |

Netdata runs in host PID and cgroup namespaces so its `proc` and `cgroup` collectors see the host rather than the container.

Quadlet:

```ini
[Unit]
Description=Netdata Host Monitoring
After=network-online.target
Wants=network-online.target

[Container]
Image=docker.io/netdata/netdata:v2.12.3
ContainerName=netdata

# Only the proxy network: the web UI is reachable from Caddy by name and is
# never published on the host. TLS and Authelia forward-auth sit in front of it.
Network=proxy

# Host PID and cgroup namespaces so the proc and cgroup collectors see the host
# rather than the container. Verified working rootless here (podman 5.7).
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

Notes:

- **`PodmanArgs=--pid=host --cgroupns=host`** is what makes the collector output meaningful. Quadlet has no `Pid=`/`Cgroupns=` key; `PodmanArgs` is the supported spelling.
- **`/` mounted read-only at `/host/root`** gives per-mount disk usage. It does not grant write access.
- Netdata's cloud integration is disabled (`DO_NOT_TRACK=1`); nothing leaves the host.
- The health check hits `/api/v1/info` on loopback inside the container.

Verify:

```bash
systemctl --user status netdata.service --no-pager
podman inspect netdata --format '{{.State.Health.Status}}'
podman exec netdata curl -sf http://127.0.0.1:19999/api/v1/info | head -c 200
curl -sk -o /dev/null -w '%{http_code}\n' https://netdata.homelab.test/   # expect 302
```

### 14.3 OpenObserve

| Item | Value |
|---|---|
| URL | `https://observe.homelab.test` |
| Version | `v1.1.2` |
| Image | `public.ecr.aws/zinclabs/openobserve:v1.1.2` |
| Network | `proxy` |
| Host ports | none |
| Auth | Caddy forward-auth (Authelia) + OpenObserve's own login |
| Data | `/srv/homelab/data/openobserve` |
| Retention | 7 days |

Quadlet:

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

The credentials file `/srv/homelab/data/openobserve/openobserve.env` is `0600` and contains:

```text
ZO_ROOT_USER_EMAIL=<REDACTED>
ZO_ROOT_USER_PASSWORD=<REDACTED>
```

`EnvironmentFile=` keeps the values out of the generated `podman run` line and out of `journalctl`. OpenObserve is distroless, so there is no in-container health check; liveness is confirmed through Caddy.

The OSS build has no SSO integration, which is why the vhost is behind Authelia **and** still prompts for OpenObserve's own login. The double prompt is expected, not a misconfiguration.

Verify:

```bash
systemctl --user status openobserve.service --no-pager
podman logs --tail 50 openobserve
curl -sk -o /dev/null -w '%{http_code}\n' https://observe.homelab.test/   # expect 302
```

### 14.4 Alloy

Alloy is the log shipper. It tails two JSON logs and forwards them to OpenObserve over OTLP/HTTP. It has no user interface and is not exposed through Caddy.

| Item | Value |
|---|---|
| Version | `v1.21.3` |
| Image | `docker.io/grafana/alloy:v1.21.3` |
| Network | `proxy` |
| Host ports | none |
| Config | `/srv/homelab/data/alloy/config.alloy` |
| State | `/srv/homelab/data/alloy/data` |

Quadlet:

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
# Tetragon JSON events, read-only. Written by the rootful tetragon unit.
Volume=/srv/homelab/data/tetragon/logs:/var/log/tetragon:ro

# The image entrypoint is /bin/alloy, so the default Cmd already runs the config.
Exec=run --server.http.listen-addr=127.0.0.1:12345 --storage.path=/var/lib/alloy/data /etc/alloy/config.alloy

[Service]
Restart=always
RestartSec=10
TimeoutStartSec=300

[Install]
WantedBy=default.target
```

Config (`/srv/homelab/data/alloy/config.alloy`, Authorization header redacted):

```alloy
// Ship homelab logs to OpenObserve over OTLP/HTTP.
//
// Two independent pipelines. The OpenObserve stream name is an exporter
// header, so it cannot be varied per record; each source therefore gets its
// own file match -> Loki receiver -> batch -> OTLP exporter chain.
//
//   caddy_access : Caddy JSON access log, one line per request
//   tetragon     : Tetragon JSON event log, one line per process/kprobe event

// ---------------------------------------------------------------- Caddy ----
local.file_match "caddy" {
  path_targets = [{
    __path__ = "/var/log/caddy/*.log",
    job      = "caddy",
    host     = "homelab",
  }]
}

loki.source.file "caddy" {
  targets    = local.file_match.caddy.targets
  forward_to = [otelcol.receiver.loki.caddy.receiver]
}

otelcol.receiver.loki "caddy" {
  output {
    logs = [otelcol.processor.batch.caddy.input]
  }
}

otelcol.processor.batch "caddy" {
  timeout = "2s"
  send_batch_size = 512
  output {
    logs = [otelcol.exporter.otlphttp.caddy.input]
  }
}

otelcol.exporter.otlphttp "caddy" {
  client {
    // No trailing slash: the exporter appends /v1/logs.
    endpoint = "http://openobserve:5080/api/default"
    headers = {
      "Authorization" = <REDACTED>
      "stream-name"   = "caddy_access",
    }
  }
  sending_queue {
    enabled      = true
    num_consumers = 4
    queue_size   = 8192
  }
}

// ------------------------------------------------------------- Tetragon ----
local.file_match "tetragon" {
  path_targets = [{
    __path__ = "/var/log/tetragon/*.log",
    job      = "tetragon",
    host     = "homelab",
  }]
}

loki.source.file "tetragon" {
  targets    = local.file_match.tetragon.targets
  forward_to = [otelcol.receiver.loki.tetragon.receiver]
}

otelcol.receiver.loki "tetragon" {
  output {
    logs = [otelcol.processor.batch.tetragon.input]
  }
}

otelcol.processor.batch "tetragon" {
  timeout         = "2s"
  send_batch_size = 512
  output {
    logs = [otelcol.exporter.otlphttp.tetragon.input]
  }
}

otelcol.exporter.otlphttp "tetragon" {
  client {
    endpoint = "http://openobserve:5080/api/default"
    headers = {
      "Authorization" = <REDACTED>
      "stream-name"   = "tetragon",
    }
  }
  sending_queue {
    enabled      = true
    num_consumers = 4
    queue_size   = 8192
  }
}
```

Design notes:

- **Two independent pipelines.** The OpenObserve stream name is an exporter header, so it cannot vary per record. Each source therefore gets its own `file_match → loki.source.file → otelcol.receiver.loki → batch → otlphttp` chain.
- **The `Authorization` header** contains the OpenObserve basic-auth credential. It is the only secret in the config; the file is mounted read-only and should be treated as sensitive.
- **State is persisted** in `/var/lib/alloy/data` (read positions), so a restart does not re-ship the whole log.
- The internal Alloy UI/API listens on `127.0.0.1:12345` inside the container and is not published.

Verify:

```bash
systemctl --user status alloy.service --no-pager
podman logs --tail 50 alloy
podman exec alloy wget -qO- http://127.0.0.1:12345/-/ready
```

End-to-end check: make a request to any Caddy vhost, then query the `caddy_access` stream in OpenObserve and confirm a new record appears within a few seconds.

### 14.5 Log rotation and retention

Disk growth is bounded at every layer:

| Layer | Bound |
|---|---|
| Caddy access log | `roll_size 10MiB`, `roll_keep 5`, `roll_keep_for 168h` |
| Tetragon event log | `--export-file-max-size-mb=25`, `--export-file-max-backups=2` |
| Alloy read state | bounded position file |
| OpenObserve | `ZO_COMPACT_DATA_RETENTION_DAYS=7` |

This matters because the single disk is a failing 2.5″ HDD. See [Chapter 20](#20-security-model-and-known-risks) for the disk-health findings.

### 14.6 Not deployed

The following were evaluated and are **not** installed. They must not be described as active:

```text
Prometheus      metrics scraping
Grafana         dashboards
Loki            log store (replaced by OpenObserve)
Tempo           traces
Uptime Kuma     availability checks
Dependency-Track  SCA dashboard
GUAC            supply-chain graph
SigNoz / Coroot observability platforms
```

Netdata provides host metrics and OpenObserve provides logs; that combination was chosen as sufficient for a single host.

### 14.7 Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `netdata.homelab.test` shows container-only metrics | Missing host namespaces | Keep `PodmanArgs=--pid=host --cgroupns=host` and the `/host/*` mounts |
| OpenObserve returns 502 | Container down or not on `proxy` | `podman ps`; `podman inspect openobserve` networks |
| Logs do not appear in OpenObserve | Alloy cannot authenticate or reach the backend | Check `podman logs alloy`; verify the `Authorization` header and endpoint |
| Duplicate log lines after restart | Alloy state directory lost | Confirm `/var/lib/alloy/data` is mounted and writable |
| Disk fills | Retention or rotation disabled | Verify the Caddy/Tetragon/OpenObserve bounds above |
| Netdata page returns 302 loop | Authelia session or cookie issue | See [Chapter 9](#9-reverse-proxy-tls-and-authentication) |

---

## 15. Runtime security with Tetragon

### 15.1 Purpose

Tetragon is an eBPF runtime-security agent. It is the one deliberately **rootful** workload in the homelab. It observes process execution and enforces policy **inside the kernel** at the hook point. A denied operation never completes, and a `Sigkill`/`Override` never round-trips through a userspace agent, so there is no race to lose.

Two independent capabilities are in use:

1. **kprobe `Override`** — rewrites the syscall return value through the kernel error-injection framework. Used for container syscall denial.
2. **LSM `Override`** — an `fmodify_return` BPF program attached through BPF LSM. Used to deny writes to host-integrity files.

The host has `bpf` in `/sys/kernel/security/lsm` **by default** on kernel 7.0.x, so the LSM policy needs no `lsm=` GRUB change and no reboot. Verified: `cat /sys/kernel/security/lsm` → `lockdown,capability,landlock,yama,apparmor,bpf,ima,evm`, and `/boot/grub/grub.cfg` contains no `lsm=`.

| Item | Value |
|---|---|
| Version | `v1.8.0` |
| Image | `quay.io/cilium/tetragon:v1.8.0` |
| Scope | rootful system unit `/etc/containers/systemd/tetragon.container` |
| Network | `none` |
| Data | `/srv/homelab/data/tetragon/{policies,logs,run}` |
| Event sink | JSON log read by Alloy → OpenObserve |

### 15.2 Why rootful, and why it is safe to allow

Loading BPF programs, reading host `task_struct`/cgroup state, and attaching LSM hooks cannot be delegated to a rootless user namespace. Tetragon therefore runs as a rootful system Quadlet. The compensating controls are:

- **No network.** `Network=none`; events leave through a bind-mounted JSON log, and the gRPC API is a unix socket.
- **Read-only root filesystem.** `ReadOnly=true`.
- **`NoNewPrivileges=true`**.
- **Bounded tmpfs** for `/tmp`.
- **Privileged + host PID/cgroup namespaces** are required and are the reason for the rootful exception.

`--privileged` is needed for the BPF programs. This is the only container in the homelab that runs privileged and rootful, and it is the reason `check-pins.sh` scans **two** Quadlet directories.

### 15.3 Quadlet

```ini
# Stage 27 — Tetragon: eBPF runtime security with in-kernel enforcement.
#
# Rootful on purpose. This is the one deliberately root-owned workload in the
# homelab: loading BPF programs, reading host task_struct/cgroup state and
# attaching LSM hooks cannot be delegated to a rootless user namespace. The
# rootless services it protects are unchanged.
#
# Tetragon decides inside the kernel at the hook point. Sigkill and Override
# never round-trip through a userspace agent, so there is no race to lose.
[Unit]
Description=Tetragon eBPF Runtime Security (rootful, privileged)
Documentation=https://tetragon.io/docs/
After=network-online.target
Wants=network-online.target

[Container]
Image=quay.io/cilium/tetragon:v1.8.0
ContainerName=tetragon

# No network at all. Events leave through the bind-mounted JSON log; the gRPC
# API is a unix socket. Nothing to expose, nothing to firewall.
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

### 15.4 Active policies

Policies live in `/srv/homelab/data/tetragon/policies/` and are mounted read-only at the container's policy directory. Adding or editing a policy requires only a restart of `tetragon.service` — no rebuild, because policies are data.

| File | Policy name | Hook type | Action |
|---|---|---|---|
| `10-enforce-container-exec.yaml` | `homelab-enforce-container-exec` | kprobe (`sys_execve`, `sys_execveat`, `sys_init_module`, `sys_finit_module`, `sys_bpf`) | `Override` (EACCES / EPERM) |
| `15-enforce-container-kernel-apis.yaml` | `homelab-enforce-container-kernel-apis` | kprobe (ptrace, kexec_load, reboot, perf_event_open, open_by_handle_at, swapon, add_key, keyctl) | `Override` (EPERM) |
| `20-enforce-host-integrity.yaml` | `homelab-enforce-host-integrity` | LSM (`file_permission`) | `Override` (EACCES) |
| `30-monitor-homelab.yaml` | `homelab-monitor-sensitive-access` | kprobe (`security_file_open`) | `Post` (monitor only) |

An archived policy, `16-enforce-container-namespace-apis.yaml`, sits in `/srv/homelab/data/tetragon/optional/` and is **not loaded**. The full YAML for all four active policies is reproduced in [Appendix D](#appendix-d-tetragon-policies).

### 15.5 Policy 10 — container execution and kernel extension

Blocks, for any process **not** in the host PID namespace:

- `execve`/`execveat` from `/tmp/`, `/dev/shm/`, `/var/tmp/`, `/run/shm/` → `EACCES`. Malware dropped over a network or file-write path lands in writable tmpfs; the exec is refused.
- `init_module`/`finit_module` (module load) → `EPERM`. Containers must never extend the host kernel.
- `bpf` → `EPERM`. A container that can call `bpf(2)` can hide code in the kernel and blind the sensors watching it.

Key excerpt:

```yaml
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
        values:
        - "host_ns"
      matchArgs:
      - index: 0
        operator: "Prefix"
        values:
        - "/tmp/"
        - "/dev/shm/"
        - "/var/tmp/"
        - "/run/shm/"
      matchActions:
      - action: Override
        argError: -13          # -EACCES
```

### 15.6 Policy 15 — container kernel APIs

Each syscall below grants a container power over the kernel or another process that no workload here needs, and none is used during normal container startup. All return `EPERM`:

| Syscall | Risk it removes |
|---|---|
| `ptrace` | debugger / process injection |
| `kexec_load` | replace the running kernel |
| `reboot` | reboot the host |
| `perf_event_open` | side channel and extra kernel attack surface |
| `open_by_handle_at` | classic file-handle container escape |
| `swapon` | swap on the host |
| `add_key`, `keyctl` | kernel keyring persistence outside the container |

### 15.7 Policy 20 — host integrity (LSM)

Denies writes (MAY_WRITE mask) to host-integrity files, returning `EACCES` and leaving the file unmodified:

| Target | Risk it removes |
|---|---|
| `/proc/sys/kernel/core_pattern` | userland crash handler runs on the next segfault |
| `/proc/sys/kernel/modprobe` | module auto-load path hijack |
| `/sys/kernel/uevent_helper` | the classic 2009 container/host escape helper |
| any path ending `release_agent` | cgroup v1 `release_agent` runs a path as root on teardown |

This is the policy that requires BPF LSM. It is the reason the host must list `bpf` in the LSM stack. Verified present.

### 15.8 Policy 30 — audit trail (monitor only)

Every matching open of a control-plane file is exported as a `PROCESS_KPROBE` event and shipped to OpenObserve. No action is taken, so a legitimate operator edit is recorded rather than blocked. Monitored prefixes:

```text
/etc/containers/systemd
/etc/tetragon
/srv/homelab/data/caddy/Caddyfile
/srv/homelab/data/authelia/config
/srv/homelab/data/tetragon/policies
/srv/homelab/data/policy
/srv/homelab/data/signing
```

And these individual high-value files:

```text
/srv/homelab/data/openobserve/.root_password
/srv/homelab/data/zot/.registry_password
/etc/shadow
/etc/gshadow
/etc/sudoers
/etc/ssh/sshd_config
```

It uses a kprobe on `security_file_open` rather than an LSM hook so it works without BPF LSM, fires once per open (not per read/write), and reports the resolved kernel path.

### 15.9 Export allowlist and disk bound

```text
--export-allowlist='{"event_set":["PROCESS_KPROBE","PROCESS_LSM"]}'
```

Only policy events are exported. Raw exec/exit events are deliberately excluded: they would flood the stream and are not what the security record is for. The JSON sink rotates at 25 MiB with 2 backups, so it cannot grow without bound.

### 15.10 Deploy and verify

Deploy loop:

```bash
sudo cp <policy>.yaml /srv/homelab/data/tetragon/policies/
sudo systemctl restart tetragon.service
sudo systemctl status tetragon.service --no-pager
```

Verification performed on 2026-11-12:

**Policy load.** All four policies appear in the journal, including the LSM hook:

```text
homelab-enforce-container-exec
homelab-enforce-container-kernel-apis
homelab-enforce-host-integrity         PROCESS_LSM (file_permission)
homelab-monitor-sensitive-access
```

**Syscall enforcement (kprobe).** A static test binary run on the host succeeds, but the same binary in a privileged container sees `EPERM`:

```text
=== host control ===
ptrace(PTRACE_TRACEME)             = 0    errno=0 (Success)
kexec_load(0,NULL,0)               = 0    errno=0 (Success)
reboot(magic=0)                    = -1   errno=22 (Invalid argument)
perf_event_open(NULL,...)          = -1   errno=14 (Bad address)
open_by_handle_at(-1,NULL)         = -1   errno=14 (Bad address)
swapon(/nonexistent)               = -1   errno=2 (No such file or directory)
add_key(user,...)                  = ...  errno=0 (Success)
keyctl(GET_KEYRING_ID)             = ...  errno=0 (Success)

=== privileged container ===
ptrace(PTRACE_TRACEME)             = -1   errno=1 (Operation not permitted)
kexec_load(0,NULL,0)               = -1   errno=1 (Operation not permitted)
reboot(magic=0)                    = -1   errno=1 (Operation not permitted)
perf_event_open(NULL,...)          = -1   errno=1 (Operation not permitted)
```

`reboot` uses magic `0`, which is invalid, so even an unblocked call can never reboot. The host control results prove the `NotIn host_ns` selector is doing its job: the host is untouched.

**Host integrity (LSM).**

```bash
printf 'x' | sudo tee /proc/sys/kernel/core_pattern
# DENIED (good)
cat /proc/sys/kernel/core_pattern
# core
```

The write is refused with `EACCES` and the value is unchanged. `core_pattern` was restored to the default from `/usr/lib/sysctl.d/10-coredump-debian.conf`.

**Rootful pin coverage.** `check-pins.sh` checks both Quadlet directories:

```text
== rootless Quadlets: /home/ipsix/.config/containers/systemd
45 tests, 45 passed, 0 warnings, 0 failures, 0 exceptions
== rootful Quadlets: /etc/containers/systemd
5 tests, 5 passed, 0 warnings, 0 failures, 0 exceptions
```

Routine checks:

```bash
sudo systemctl status tetragon.service --no-pager
systemctl show tetragon.service -p NRestarts --value
sudo podman logs --tail 50 tetragon
sudo podman exec tetragon tetra version
sudo podman exec tetragon tetra tracingpolicy list
ls -1 /srv/homelab/data/tetragon/policies/ /srv/homelab/data/tetragon/optional/
```

### 15.11 What this does and does not do

**Does:**

- prevents a container from executing from writable tmpfs, loading kernel modules, or calling `bpf(2)`;
- denies eight container kernel/host syscalls with `EPERM`;
- denies writes to host-integrity sysctls and cgroup helpers with `EACCES`;
- records every open of a control-plane or high-value file.

**Does not:**

- replace image pinning, SBOMs, or vulnerability scanning — those are in [Chapter 13](#13-cicd-supply-chain-pipeline);
- restrict the host's own processes (the host PID namespace is excluded by design);
- encrypt secrets at rest or rotate credentials;
- guarantee that an attacker cannot abuse an allowed syscall. It narrows the surface, it does not close it.

### 15.12 Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| LSM policy does not load | `bpf` missing from the LSM stack | `cat /sys/kernel/security/lsm`; verify `bpf` is present |
| Host is also blocked | `NotIn host_ns` selector missing | Restore the `matchNamespaces` block |
| Policy change has no effect | File not in the mounted policy dir, or no restart | Copy into `policies/`, `systemctl restart tetragon` |
| Event log grows | Rotation flags removed | Restore `--export-file-max-size-mb` / `--export-file-max-backups` |
| Too much log noise | Raw exec/exit events exported | Keep the `PROCESS_KPROBE`/`PROCESS_LSM` allowlist |
| `tetra` cannot connect | Wrong socket path | `--server-address=unix:///var/run/tetragon/tetragon.sock` |
| Boot hangs after enabling LSM | `lsm=` mis-set in GRUB | Do not set `lsm=`; `bpf` is default-on. `check-boot.sh` flags any `lsm=` |

---

## 16. Boot integrity and kernel recovery

### 16.1 Why this chapter exists

On 2026-11-10 the host failed to boot after a planned reboot. It was recovered from a live USB, and the investigation changed how runtime security and kernel updates are handled. This chapter records the root cause, the recovery, and the guard that now prevents a repeat. It is the single most important operational lesson in this book: **a kernel package that installs without a matching initramfs is a machine that will not come back.**

### 16.2 The failure

The reboot was intended to activate BPF LSM for Tetragon. Before rebooting, GRUB had been edited:

```text
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash lsm=lockdown,capability,landlock,yama,apparmor,ima,evm,bpf"
backup at /etc/default/grub.bak.2026-11-10
```

The machine did not come back. From a live USB, the state was:

```text
/boot/vmlinuz-7.0.0-43-generic        present
/boot/initrd.img-7.0.0-43-generic     MISSING
/boot/initrd.img                      -> initrd.img-7.0.0-43-generic (broken symlink)
```

The kernel package `linux-image-7.0.0-43-generic` was in a **half-configured** state (`iF`), and the HWE meta-packages were unpacked but not configured (`iU`).

### 16.3 Root cause

The actual blocker was **not** the LSM parameter. It was NVIDIA DKMS:

```text
nvidia/615.71.09 fails to build against kernel 7.0.0
  (struct cxl_dev_state: incomplete type)
Autoinstall on 7.0.0-42-generic failed for module(s) nvidia(10).
Autoinstall on 7.0.0-43-generic failed for module(s) nvidia(10).
```

The `linux-image` postinst runs DKMS, then `update-initramfs`. When DKMS failed, the postinst aborted **before** `update-initramfs` ran, so kernel 43 never received an initramfs. The symlink was updated anyway, pointing the bootloader at a file that did not exist.

Two facts made this recoverable and worth documenting:

1. The GPU module was not even loaded on the running kernel; the system was already running without it. NVIDIA was dead weight on a headless server.
2. The failure was latent and silent. Nothing in a normal `apt upgrade` output said "this kernel has no initramfs."

### 16.4 Recovery

Performed from a live USB, then verified over SSH after boot:

1. Mount the root filesystem and chroot in.
2. Generate the missing initramfs for both affected kernels:

```bash
sudo update-initramfs -c -k 7.0.0-42-generic
sudo update-initramfs -c -k 7.0.0-43-generic
```

3. Regenerate GRUB so the menu entries point at the new initramfs:

```bash
sudo update-grub
```

4. Revert the GRUB LSM parameter (the boot change was not needed):

```bash
sudo sed -i 's/ lsm=lockdown,capability,landlock,yama,apparmor,ima,evm,bpf//g' /boot/grub/grub.cfg
sudo grep -c 'lsm=' /boot/grub/grub.cfg   # should be 0
```

If `update-grub` inside the chroot cannot probe devices, editing the generated `grub.cfg` directly is the fallback.

5. Reboot and verify:

```bash
uname -r
ls -lh /boot/vmlinuz-* /boot/initrd.img-*
```

### 16.5 Removing the NVIDIA dependency

On 2026-11-11 the NVIDIA and DKMS packages were purged, which removes the component that broke the kernel install:

```bash
sudo apt-get purge -y --auto-remove \
  nvidia-dkms-open nvidia-driver-open nvidia-kernel-source-open \
  nvidia-kernel-common nvidia-modprobe nvidia-open nvidia-persistenced \
  nvidia-settings nvidia-firmware screen-resolution-extra \
  libnvidia-cfg1 libnvidia-compute libnvidia-decode libnvidia-egl-gbm1 \
  libnvidia-egl-wayland21 libnvidia-egl-xcb1 libnvidia-egl-xlib1 \
  libnvidia-encode libnvidia-fbc1 libnvidia-gl libnvidia-gpucomp
```

`dkms`, `pahole`, `pkg-config`/`pkgconf`, and `linux-modules-7.0.0-38-generic` were removed along with them. This is a headless server; the GPU is unused.

### 16.6 Separating runtime security from GRUB

The decision that followed: **runtime security must not depend on a boot parameter.** The `20-enforce-host-integrity.yaml` LSM policy was originally gated behind `lsm=...,bpf`. Kernel 7.0.x already lists `bpf` in the default LSM stack, so the GRUB change was unnecessary.

Current state (verified 2026-11-12):

```bash
grep GRUB_CMDLINE_LINUX_DEFAULT /etc/default/grub
# GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"

cat /sys/kernel/security/lsm
# lockdown,capability,landlock,yama,apparmor,bpf,ima,evm

sudo grep -c 'lsm=' /boot/grub/grub.cfg
# 0
```

The LSM policy loads and denies `core_pattern` writes with no boot-parameter dependency at all.

### 16.7 The `check-boot.sh` guard

`/home/ipsix/bin/check-boot.sh` runs before any reboot after a kernel or package change. It fails hard if a kernel image exists without a matching initramfs, which is exactly the 2026-11 condition.

```bash
#!/usr/bin/env bash
# check-boot.sh - pre-reboot sanity checks for the homelab host.
# Guards against the 2026-11 boot failure: a kernel image installed without a
# matching initramfs. Run before rebooting after any kernel/package change.
set -uo pipefail

if [ "$(id -u)" -ne 0 ]; then
  exec sudo -- "$0" "$@"
fi

initrd_list() {
  if command -v lsinitrd >/dev/null 2>&1; then lsinitrd "$1"
  elif command -v lsinitramfs >/dev/null 2>&1; then lsinitramfs "$1"
  else return 1; fi
}

fail=0
warn=0
ok()  { printf '  OK   %s\n' "$*"; }
bad() { printf '  FAIL %s\n' "$*"; fail=$((fail+1)); }
wrn() { printf '  WARN %s\n' "$*"; warn=$((warn+1)); }

echo "== dpkg database =="
audit=$(dpkg --audit 2>/dev/null)
if [ -z "$audit" ]; then
  ok "dpkg --audit is clean"
else
  bad "dpkg --audit reports problems:"
  printf '%s\n' "$audit" | sed 's/^/       /'
fi

echo "== installed kernels =="
kernels=$(dpkg-query -W -f='${Package}\n' 'linux-image-[0-9]*-generic' 2>/dev/null | sed 's/^linux-image-//')
[ -n "$kernels" ] || bad "no linux-image-*-generic packages found"

for k in $kernels; do
  vmlinuz="/boot/vmlinuz-$k"
  initrd="/boot/initrd.img-$k"
  if [ -s "$vmlinuz" ]; then ok "kernel image $k"; else bad "missing $vmlinuz"; fi
  if [ -s "$initrd" ]; then
    ok "initramfs $k ($(du -h "$initrd" | cut -f1))"
    if { initrd_list "$initrd" 2>/dev/null || true; } | grep -qE 'ahci\.ko|libahci\.ko'; then
      ok "  storage driver (ahci) present"
    else
      wrn "  ahci not found in initramfs (check root disk driver)"
    fi
  else
    bad "missing/empty $initrd"
  fi
  if grep -q "linux[[:space:]]*/boot/vmlinuz-$k[[:space:]]" /boot/grub/grub.cfg 2>/dev/null; then
    ok "GRUB entry for $k"
  else
    bad "no GRUB entry for $k"
  fi
done

echo "== boot symlinks =="
for link in /boot/vmlinuz /boot/initrd.img; do
  if [ -e "$link" ]; then ok "$link -> $(readlink -f "$link")"; else bad "$link is broken"; fi
done

echo "== boot partition space =="
avail=$(df -Pk /boot | awk 'NR==2{print $4}')
if [ "${avail:-0}" -gt 102400 ]; then ok "/boot has $((avail/1024)) MiB free"; else wrn "/boot has only $((avail/1024)) MiB free"; fi

echo "== GRUB / LSM independence =="
if grep -q 'lsm=' /boot/grub/grub.cfg 2>/dev/null; then
  wrn "grub.cfg contains an lsm= parameter (runtime security should not depend on it)"
else
  ok "no lsm= override in grub.cfg"
fi
if grep -qE '^GRUB_CMDLINE_LINUX(_DEFAULT)?=.*lsm=' /etc/default/grub 2>/dev/null; then
  wrn "/etc/default/grub sets lsm="
else
  ok "/etc/default/grub has no lsm= override"
fi

echo "== runtime security capability =="
if grep -qw bpf /sys/kernel/security/lsm 2>/dev/null; then
  ok "bpf LSM present (Tetragon host-integrity hooks can attach)"
else
  wrn "bpf LSM absent (Tetragon LSM policy will not load; host still boots)"
fi

echo "== summary =="
if [ "$fail" -eq 0 ]; then
  echo "PASS: $warn warning(s). Safe to reboot."
  exit 0
else
  echo "FAIL: $fail problem(s), $warn warning(s). Do NOT reboot until fixed."
  exit 1
fi
```

It must run as root (it re-execs itself through `sudo`). Verified output on 2026-11-12:

```text
PASS: 0 warning(s). Safe to reboot.
```

The `/boot has 392435 MiB free` line is not a bug: `/boot` is a directory on the root filesystem, not a separate partition, so `df` reports the whole ext4 volume.

### 16.8 Current kernel state

```text
running:           7.0.0-43-generic
installed images:  7.0.0-42-generic, 7.0.0-43-generic
initramfs:         both present (67 MiB each)
/boot/vmlinuz      -> vmlinuz-7.0.0-43-generic
/boot/initrd.img   -> initrd.img-7.0.0-43-generic
GRUB entries:      both kernels
/boot location:    root filesystem (no separate boot partition)
```

### 16.9 The safe kernel-update procedure

1. Read what `apt` intends to do; do not blind-upgrade kernels.
2. Run the upgrade.
3. Run `~/bin/check-boot.sh`.
4. Only if it prints `PASS`, reboot.
5. After reboot, verify `uname -r`, container health, and `systemctl --failed`.

```bash
sudo apt update
sudo apt full-upgrade
~/bin/check-boot.sh
# if PASS:
sudo reboot
# after reconnect:
uname -r
podman ps --format '{{.Names}}\t{{.Status}}'
systemctl --failed --no-pager
systemctl --user --failed --no-pager
```

If `check-boot.sh` reports a missing initramfs, **do not reboot**. Regenerate it first:

```bash
sudo update-initramfs -c -k "$(uname -r)"
sudo update-grub
~/bin/check-boot.sh
```

### 16.10 Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Host does not boot after a kernel upgrade | Kernel installed without an initramfs (DKMS/postinst abort) | Live USB → chroot → `update-initramfs -c -k <ver>` → `update-grub` |
| `dpkg --audit` shows half-configured kernel | postinst aborted | Fix the underlying hook (usually DKMS), then `sudo dpkg --configure -a` |
| DKMS module fails to build | Out-of-tree driver incompatible with new kernel | Remove the driver if unused, or pin a compatible kernel |
| `check-boot.sh` fails on a kernel | Missing image/initramfs/GRUB entry | Fix before rebooting |
| LSM policy does not load after a reboot | `bpf` not in the LSM stack | Verify `cat /sys/kernel/security/lsm`; do **not** re-add `lsm=` unless required |
| `/boot` reports a huge free space | `/boot` is on the root filesystem | Expected; no action |

---

## 17. Auxiliary and undocumented host services

Three services run on the host **outside** Podman and outside the `*.homelab.test` reverse-proxy design. None is documented in the original build plan, and all three are reachable on the LAN. They are recorded here because they are live, they consume resources, and two of them widen the attack surface.

### 17.1 Ollama — removed 2026-11-14

**This service no longer exists on the host.** It was a locally installed CPU-only LLM runtime (`0.31.1`, `glm4:latest` and `qwen2.5-coder:3b`, bound to `0.0.0.0:11434`). It was removed when the knowledge stack moved to the MacBook M4's Ollama, for two reasons:

1. The architecture decision is that **inference runs off-box**; a second runtime on this host contradicted it.
2. It was a silent trap. Open WebUI's persisted default `ollama.base_urls` was `["http://host.docker.internal:11434"]`, which resolves to the host (`169.254.1.2`) inside rootless Podman. The UI therefore listed this server's `glm4`/`qwen2.5-coder` models while the environment pointed at the Mac. With the service gone, a stale reference now fails loudly instead of serving the wrong models.

What was removed:

| Item | Path / name |
|---|---|
| Binary | `/usr/local/bin/ollama` |
| System unit | `/etc/systemd/system/ollama.service` (disabled, deleted, `daemon-reload`) |
| Models | `/usr/share/ollama` (6.9 GiB) |
| CLI cache | `~/.ollama` (4.5 MiB) |
| User and group | `ollama` |

Verify the removal:

```bash
command -v ollama || echo "binary: removed"
systemctl cat ollama.service 2>/dev/null || echo "unit: gone"
getent passwd ollama || echo "user: gone"
ss -ltn | grep 11434 || echo "port 11434: closed"
```

Reinstalling would mean re-running the upstream install script and re-pulling models. Do not do that while the knowledge stack is configured for remote Ollama; see [25.6](#256-model-provider-remote-ollama).

### 17.2 code-server (VS Code Web)

`code-server` provides a browser IDE. It was installed directly (package database: `absent`) and kept because it is useful for editing files on the host.

| Item | Value |
|---|---|
| Version | `1.145.3` |
| Unit | `/etc/systemd/system/code-server.service` (system) |
| User | `ipsix` |
| Bind | `192.168.1.102:8445` |
| Auth | **none** (`--without-connection-token`) |
| UFW | port 8445 allowed from `192.168.1.0/24` |

Unit:

```ini
# /etc/systemd/system/code-server.service
[Unit]
Description=VS Code Web Server
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
# Replace 'ubuntu' with your actual server username
User=ipsix
ExecStart=/usr/bin/code serve-web --host 192.168.1.102 --port 8445 --without-connection-token --accept-server-license-terms
# This discards standard output logs, matching your "> /dev/null"
StandardOutput=journal
StandardError=journal
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Notes and risks:

- **No authentication.** `--without-connection-token` means anyone who can reach `192.168.1.102:8445` gets a full IDE running as `ipsix`, including a terminal. UFW limits this to the LAN and the service binds to the LAN address (not `0.0.0.0`), but any LAN host — or anything that can reach the LAN — has shell access as `ipsix`. This is the single largest exposure on the host.
- **Not behind Caddy or Authelia.** It is a direct host port, so TLS and forward-auth do not apply.
- **Remediation options**, in order of preference:
  1. Stop and disable the unit if it is no longer needed.
  2. Bind to `127.0.0.1` and reach it through an SSH tunnel.
  3. Put it behind Caddy with Authelia forward-auth and remove the direct port.
  4. At minimum, add `--connection-token-file` so access requires a token.

Inspect:

```bash
systemctl status code-server.service --no-pager
ss -lntp | grep 8445
journalctl -u code-server.service -n 50 --no-pager
```

### 17.3 legacy-printer-app

`legacy-printer-app` is a PAPPL-based printer application. It was pulled in **automatically** when the CUPS stack was purged on 2026-11-11 (the apt log shows it installed as a dependency during `apt-get purge cups ...`). It was then left enabled and listening.

| Item | Value |
|---|---|
| Version | `1.0~b2-0ubuntu8` (`legacy-printer-app 1.0`) |
| Unit | `/usr/lib/systemd/system/legacy-printer-app.service` (vendor) |
| Bind | `0.0.0.0:8000` and `[::]:8000` (all interfaces) |
| UFW | port 8000 allowed from `192.168.1.0/24` |

Unit:

```ini
# /usr/lib/systemd/system/legacy-printer-app.service
[Unit]
Description=Legacy Printer Application

[Service]
ExecStart=legacy-printer-app server
ExecStop=legacy-printer-app shutdown
Type=simple

[Install]
WantedBy=multi-user.target
```

Notes and risks:

- This service has **no purpose** on a headless server that has no printer. It exists only because it was a dependency of the CUPS removal.
- It listens on **all interfaces** on port 8000, which is allowed from the LAN.
- It is a web application with a management interface; its own authentication model is minimal.

Recommended action: disable and mask it, then confirm nothing depends on it.

```bash
sudo systemctl disable --now legacy-printer-app.service
sudo systemctl mask legacy-printer-app.service
# then remove the UFW rule if it is no longer needed
sudo ufw delete allow from 192.168.1.0/24 to any port 8000 proto tcp
```

If CUPS is ever reinstalled, this decision should be revisited.

### 17.4 UFW ports with these services

```text
8443/tcp   ALLOW IN   192.168.1.0/24     no listener (dormant)
8445/tcp   ALLOW IN   192.168.1.0/24     code-server
8000/tcp   ALLOW IN   192.168.1.0/24     legacy-printer-app
```

### 17.5 What the original documentation said

The build plan and earlier cleanup notes treated these as either pre-existing or incidental. The session history shows explicit decisions to **keep** `ollama` and `code-server` ("user installed it; keep", "useful for editing"). `legacy-printer-app` was never a deliberate decision; it appeared as a side effect of the CUPS purge and was left running. This chapter records them as **live, currently-unmanaged** services so they are not mistaken for part of the designed platform.

That position changed on 2026-11-14: `ollama` was removed outright ([17.1](#171-ollama--removed-2026-11-14)) once inference moved to the MacBook M4, and `code-server` and `legacy-printer-app` remain the only unmanaged host listeners.

---

## 18. Operations runbook

### 18.1 Access

```bash
ssh homelab                 # ipsix@192.168.1.102, key-based only
sudo -i                     # passwordless sudo for ipsix
```

- SSH is key-only. `PasswordAuthentication no`, `PermitRootLogin no`, `KbdInteractiveAuthentication no`.
- The user manager is not the same as the system manager. Rootless containers use `systemctl --user`; Tetragon uses `sudo systemctl`.
- Lingering is enabled, so `systemctl --user` services survive logout.

### 18.2 Daily / after-reboot health check

Run this after every reboot and whenever something looks wrong:

```bash
# 1. host
uptime
uname -r
systemctl --failed --no-pager
systemctl --user --failed --no-pager

# 2. containers
podman ps --format 'table {{.Names}}\t{{.Status}}'
sudo podman ps --format 'table {{.Names}}\t{{.Status}}'

# 3. restart counts (a rising count means a crash loop)
for c in caddy authelia forgejo woodpecker-server woodpecker-agent zot netdata openobserve alloy; do
  printf '%-20s %s restarts=%s\n' "$c" \
    "$(podman inspect "$c" --format '{{.State.Health.Status}}' 2>/dev/null || echo n/a)" \
    "$(podman inspect "$c" --format '{{.RestartCount}}' 2>/dev/null || echo '?')"
done
sudo podman inspect tetragon --format 'tetragon restarts={{.RestartCount}}'

# 4. routes
for h in auth homelab test git ci registry netdata observe; do
  printf '%-24s ' "$h.homelab.test"
  curl -sk -o /dev/null -w '%{http_code}\n' "https://$h.homelab.test/"
done

# 5. guards
~/bin/check-boot.sh
~/bin/check-pins.sh
```

Expected baseline:

```text
systemctl --failed          : 0 units listed
systemctl --user --failed   : 0 units listed
containers                  : all Up, health healthy, restarts 0
auth                        : 200
homelab/test/ci/netdata/observe : 302 to Authelia
git / registry              : 200
registry /v2/               : 401 (unauthenticated)
check-boot.sh               : PASS: 0 warning(s). Safe to reboot.
check-pins.sh               : 45/45 rootless, 5/5 rootful
```

### 18.3 Service lifecycle

Rootless application (example: Caddy):

```bash
systemctl --user status caddy.service --no-pager
systemctl --user restart caddy.service
systemctl --user stop caddy.service
systemctl --user start caddy.service
journalctl --user -u caddy.service -n 100 --no-pager
journalctl --user -u caddy.service --since '30 min ago' --no-pager
```

Rootful Tetragon:

```bash
sudo systemctl status tetragon.service --no-pager
sudo systemctl restart tetragon.service
sudo journalctl -u tetragon.service -n 100 --no-pager
```

After editing any Quadlet file:

```bash
systemctl --user daemon-reload       # rootless
sudo systemctl daemon-reload         # rootful
systemctl --user restart <name>.service
```

**Never** run `systemctl --user enable <name>.service` on a Quadlet-generated unit. The `[Install]` section is handled by the generator; a manual `enable` can create a broken symlink. Use `daemon-reload` and the generator's `WantedBy` behaviour.

### 18.4 Container inspection

```bash
podman ps -a
podman inspect <name> --format '{{.State.Health.Status}} {{.RestartCount}}'
podman inspect <name> --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{"\n"}}{{end}}'
podman inspect <name> --format '{{range $k,$v := .NetworkSettings.Networks}}{{$k}} {{end}}'
podman logs --tail 100 <name>
podman exec -it <name> /bin/sh          # if the image has a shell
podman stats --no-stream
```

### 18.5 Network inspection

```bash
podman network ls
podman network inspect proxy
ip -4 -br addr show
ip route show default
sudo ss -lntup
sudo ufw status numbered
```

### 18.6 Storage and disk health

```bash
df -h /
du -sh /srv/homelab/data/*
du -sh /var/lib/containers/storage
sudo smartctl -a /dev/sda | grep -E 'SMART overall|Reallocated|Reported_Uncorrect|UDMA_CRC|Load_Cycle|Temperature'
```

The disk is failing (see [Chapter 20](#20-security-model-and-known-risks)). Watch `Reallocated_Event_Count`, `Reported_Uncorrect`, and `UDMA_CRC_Error_Count`. Rising values mean imminent risk.

### 18.7 Package management

```bash
sudo apt update
apt list --upgradable
sudo apt full-upgrade
~/bin/check-boot.sh          # before any reboot
sudo dpkg --audit            # must be empty
```

- Unattended-upgrades is installed and enabled for security updates.
- Kernel upgrades require `check-boot.sh` before rebooting.
- Do not bulk-upgrade every service at once. One change, verify, then proceed.

### 18.8 Image pin changes

1. Confirm the tag exists:

```bash
podman manifest inspect docker.io/library/caddy:<version> >/dev/null && echo "tag exists"
```

2. Scan before adopting:

```bash
podman run --rm docker.io/aquasec/trivy:0.76.2 image --severity HIGH,CRITICAL <image>:<version>
```

3. Edit the Quadlet `Image=` line.
4. `daemon-reload`, restart, verify the route and health.
5. Run `~/bin/check-pins.sh`.
6. Record the previous tag as the rollback target.

### 18.9 Log inspection

```bash
# Caddy access log (also shipped to OpenObserve)
tail -f /srv/homelab/data/caddy/logs/access.log

# Tetragon events
sudo tail -f /srv/homelab/data/tetragon/logs/tetragon.log

# per-unit journal
journalctl --user -u forgejo.service --since today --no-pager
sudo journalctl -u tetragon.service --since today --no-pager

# kernel / boot
sudo journalctl -k -b
```

### 18.10 Backup and restore

Backups are not automated (see [Chapter 19](#19-backup-restore-and-disaster-recovery)). The manual pattern is stop-copy-start, or a database-consistent dump. Never copy a live SQLite database with `cp` alone.

### 18.11 Incident response sequence

1. **Triage.** `systemctl --failed`, `podman ps`, `df -h /`, `uptime`.
2. **Contain.** If a container is misbehaving, `systemctl --user stop <name>.service`. If the host is compromised, disconnect the network (`sudo ip link set enp2s0 down` or unplug) and use Tailscale/physical console.
3. **Preserve evidence.** Copy relevant journals and the Tetragon log before restarting anything:

```bash
sudo journalctl --since '-1 hour' > /tmp/incident-journal.txt
sudo cp /srv/homelab/data/tetragon/logs/tetragon.log /tmp/incident-tetragon.log
```

4. **Diagnose.** Use [Chapter 23](#23-troubleshooting-catalogue).
5. **Remediate.** One change at a time; verify after each.
6. **Document.** Update [`CHANGELOG.md`](CHANGELOG.md) and the affected chapter. See [Chapter 24](#24-living-documentation-and-change-control).

### 18.12 Do / do not

**Do**

- Run `check-boot.sh` before every reboot.
- Run `check-pins.sh` after every image change.
- Keep secrets in `0600` files, not in `Environment=` lines.
- Change one service at a time.
- Update the docs in the same change as the system.

**Do not**

- Run `systemctl --user enable` on a generated Quadlet unit.
- Bind a service to `0.0.0.0` when only the host needs it.
- Recreate Podman networks that already work.
- Add Authelia forward-auth in front of Zot (`/v2/` needs a `401`).
- Put credentials on a command line where `ps` or shell history can see them.
- Assume a reboot is safe because `apt` said it succeeded.

---

## 19. Backup, restore, and disaster recovery

### 19.1 Current reality

**There is no automated backup system.** The live audit found:

```text
systemd timers      : no backup timer (the timer list is stock Ubuntu: apt, logrotate,
                      fwupd, sysstat, man-db, fstrim, e2scrub, tmpfiles, anacron)
cron                : no homelab backup job
backup destination  : no off-host target configured
/root, /srv/homelab/backups: one one-off directory only
```

The only backup artifacts on the host are two manual copies:

```text
/srv/homelab/backups/authelia/db.sqlite3.2026-11-09
/srv/homelab/backups/technitium/technitium-data-2026-11-12.tar.gz
```

The Authelia copy exists because the original Authelia database was encrypted with a lost key and had to be replaced; it is a recovery artifact, not a scheduled backup. The Technitium copy was taken before replacing the dormant 2026-09-28 data tree. Treat the current state as **no automated backups**.

### 19.2 What is stateful and must be preserved

Everything under `/srv/homelab/data/` is state. The Quadlet files describe *how* to run a service; the data directory is *what the service knows*.

| Path | Contents | If lost |
|---|---|---|
| `/srv/homelab/data/caddy/data` | Internal CA root + intermediate keys, issued certs | All clients must re-trust a new CA |
| `/srv/homelab/data/caddy/Caddyfile` | Routing, TLS, forward-auth config | Recoverable from docs, but must be re-authored |
| `/srv/homelab/data/caddy/logs` | Access logs | Historical only |
| `/srv/homelab/data/authelia/config` | `configuration.yml`, `users_database.yml` | Recoverable from docs; user hashes are in the file |
| `/srv/homelab/data/authelia/data` | `db.sqlite3` (sessions, TOTP, OIDC grants) | Users re-enrol MFA; OIDC clients re-authorise |
| `/srv/homelab/data/authelia/secrets` | `jwt_secret`, `session_secret`, `oidc_hmac_secret` | All sessions and OIDC tokens invalid |
| `/srv/homelab/data/forgejo` | Repositories (`git`), users, issues, packages, LFS | **Irreplaceable** — this is the crown jewel |
| `/srv/homelab/data/forgejo_config` | `app.ini` | Recoverable; contains secrets |
| `/srv/homelab/data/woodpecker/server` | Woodpecker SQLite (users, repos, builds, secrets) | Pipelines and repository secrets lost |
| `/srv/homelab/data/woodpecker/agent` | Agent state | Agent re-registers |
| `/srv/homelab/data/woodpecker/*_secret` | `agent_secret`, `grpc_secret`, `forgejo_client_secret` | Agent and OAuth break; re-create |
| `/srv/homelab/data/zot` | Registry blobs (`registry/`), `config.json`, `htpasswd`, `oidc-credentials.json`, `session-keys.json` | Images rebuildable; **signing trust keys are not** |
| `/srv/homelab/data/netdata` | Config, cache, historical metric database | History lost; service restarts clean |
| `/srv/homelab/data/openobserve` | Log/metric store, `openobserve.env` | Historical logs lost |
| `/srv/homelab/data/alloy` | Config + read positions | Re-ships logs from the current file position |
| `/srv/homelab/data/signing` | `cosign.key`, `cosign.password`, `cosign.pub` | **Irreplaceable for old signatures** |
| `/srv/homelab/data/policy` | `pinning.rego`, `pins.json` (host copy of the CI gate) | Recoverable from the repository |
| `/srv/homelab/data/tetragon/policies` | TracingPolicies | Recoverable from [Appendix D](#appendix-d-tetragon-policies) |
| `/srv/homelab/data/technitium/dns` | Technitium zones, settings, cache | DNS service down; restore from backup or recreate |
| `/srv/homelab/data/postgres/data` | PostgreSQL cluster (`homelab` database) | All database contents lost |
| `/srv/homelab/data/pgadmin/data` | pgAdmin state and saved servers | Reconfigure; low value |
| `/srv/homelab/data/pgvector/data` | (removed 2026-11-14 with AnythingLLM) | - |
| `/srv/homelab/data/open-webui` | Open WebUI SQLite, uploads, Chroma, `webui.env` | Accounts, chats, and knowledge bases lost |
| `/srv/homelab/data/anythingllm` | (removed 2026-11-14 with AnythingLLM) | - |
| `/srv/homelab/data/syncthing/config` | Syncthing identity, config, index | Re-pair the laptop; rescan |
| `/srv/homelab/data/knowledge/source/Books` | Synced PDF/Markdown library (receive only) | Re-sync from the laptop |

### 19.3 What is reproducible

These can be rebuilt from the repository and the documented commands, so they do not need a byte-for-byte backup:

- **Quadlet files** — all sixteen rootless units plus the rootful Tetragon unit. Re-create from the chapters in this book or from a copy of the two Quadlet directories.
- **Container images** — pulled by pinned tag from upstream registries. Re-pull; do not archive image layers.
- **Registry blobs** — rebuildable by re-running the CI pipeline, except the historical `sbom-*` tags.
- **The `/etc/hosts` block, netplan config, UFW rules, SSH config** — re-create from [Chapter 8](#8-networking-dns-and-name-resolution), [Chapter 6](#6-host-hardening), and [Chapter 7](#7-rootless-podman-and-quadlet-platform).
- **TracingPolicies and Rego policy** — verbatim in this book.

### 19.4 Backup strategy that fits this host

The single disk is failing (see [Chapter 20](#20-security-model-and-known-risks)). A backup that lives on the same disk is not a backup. The minimum viable strategy:

1. **Copy the two Quadlet directories** (tiny, and they are the whole deployment definition):

```bash
tar -C /home/ipsix/.config/containers -czf quadlets-rootless.tar.gz systemd
sudo tar -C /etc/containers -czf quadlets-rootful.tar.gz systemd
```

2. **Dump the databases consistently.** Never `cp` a live SQLite file. Use the SQLite `.backup` command, or stop the unit first.

```bash
# Authelia
sqlite3 /srv/homelab/data/authelia/data/db.sqlite3 \
  ".backup '/srv/homelab/backups/authelia/db.sqlite3.$(date +%F)'"

# Woodpecker (server database; check the actual filename under the volume)
sqlite3 /srv/homelab/data/woodpecker/server/woodpecker.sqlite \
  ".backup '/srv/homelab/backups/woodpecker/woodpecker.sqlite.$(date +%F)'"
```

If `sqlite3` is unavailable, stop the unit, copy the file plus its `-wal` and `-shm` companions, then start it:

```bash
systemctl --user stop authelia.service
cp -a /srv/homelab/data/authelia/data/db.sqlite3* /srv/homelab/backups/authelia/
systemctl --user start authelia.service
```

3. **Archive Forgejo and the secrets.** Forgejo has a built-in dump that is safer than a filesystem copy while it is running:

```bash
podman exec -u git forgejo forgejo dump \
  -c /data/gitea/conf/app.ini --file /data/gitea-dump.zip --type tar.gz
```

Confirm the actual container user and config path from `podman inspect forgejo` before running this; the rootless image may use `git` or another uid. A filesystem-level copy of `/srv/homelab/data/forgejo` with the container stopped is the fallback.

4. **Copy secrets, separately and carefully.** These are small but irreplaceable:

```text
/srv/homelab/data/signing/            cosign key + password
/srv/homelab/data/authelia/secrets/   jwt, session, oidc secrets
/srv/homelab/data/zot/oidc-credentials.json, session-keys.json, htpasswd
/srv/homelab/data/woodpecker/*_secret
/srv/homelab/data/openobserve/openobserve.env, .root_password
/srv/homelab/data/zot/.registry_password
```

5. **Move the copy off the host.** A copy on `/dev/sda2` protects against operator error but not against disk failure. The realistic off-host targets here are the Tailscale network or a LAN share. Do not leave secret archives on a shared drive unencrypted.

6. **Test the restore.** An untested backup is a guess. The restore test is the deliverable, not the archive. See [19.6](#196-restore-procedure).

### 19.5 Suggested backup script shape

This is a template to be adapted, not a deployed unit. It stops nothing, so it only covers files that tolerate a live read; databases use `.backup`.

```bash
#!/usr/bin/env bash
# homelab-backup.sh — manual, run as ipsix. Not currently scheduled.
set -euo pipefail

stamp=$(date +%F)
dest=/srv/homelab/backups/$stamp
mkdir -p "$dest"/{quadlets,configs,secrets,db}

# Deployment definition
tar -C /home/ipsix/.config/containers -czf "$dest/quadlets/rootless.tar.gz" systemd
sudo tar -C /etc/containers -czf "$dest/quadlets/rootful.tar.gz" systemd

# Configs and policies
cp -a /srv/homelab/data/caddy/Caddyfile "$dest/configs/"
cp -a /srv/homelab/data/authelia/config "$dest/configs/authelia-config"
cp -a /srv/homelab/data/policy "$dest/configs/policy"
cp -a /srv/homelab/data/tetragon/policies "$dest/configs/tetragon-policies"

# Secrets (restrict permissions on the destination)
install -m 600 /dev/null "$dest/secrets/signing.tar.gz"
tar -C /srv/homelab/data -czf "$dest/secrets/signing.tar.gz" signing

# Databases (consistent)
sqlite3 /srv/homelab/data/authelia/data/db.sqlite3 \
  ".backup '$dest/db/authelia.sqlite3'"

echo "backup written to $dest"
```

Then copy `$dest` to the off-host target with `rsync` or `scp`. Nothing in this book currently performs that step; it is a documented gap.

### 19.6 Restore procedure

**Rebuild the host (bare metal / new machine).** Follow [Chapter 22](#22-reprovisioning-guide) to install Ubuntu, Podman, and the Quadlets. Then restore data before starting the affected units.

**Restore a single service.** The pattern is always: stop the unit, replace the data, start the unit.

```bash
# Example: restore Authelia
systemctl --user stop authelia.service
cp -a /srv/homelab/backups/<stamp>/db/authelia.sqlite3 \
      /srv/homelab/data/authelia/data/db.sqlite3
chmod 600 /srv/homelab/data/authelia/data/db.sqlite3
systemctl --user start authelia.service
systemctl --user status authelia.service --no-pager
podman inspect authelia --format '{{.State.Health.Status}}'
```

**Restore Forgejo.** Stop the container, restore `/srv/homelab/data/forgejo` (and `forgejo_config`), fix ownership back to the uid/gid the rootless image expects, then start.

```bash
systemctl --user stop forgejo.service
sudo rsync -a --delete /srv/homelab/backups/<stamp>/forgejo/ /srv/homelab/data/forgejo/
systemctl --user start forgejo.service
```

**Restore the CA.** Restoring `/srv/homelab/data/caddy/data` keeps the existing CA, so clients that already trust it stay valid. If the CA is *not* restored, every client must trust the new CA again.

### 19.7 Disaster scenarios

| Scenario | Impact | Recovery |
|---|---|---|
| Container crashed | One service down | `systemctl --user restart <name>.service`; read the journal |
| Data volume corrupted | One service's state lost | Restore that service's data from the last backup |
| Authelia secrets lost | All sessions/OIDC invalid | Re-generate secrets, restart, re-enrol users |
| Caddy CA lost | Clients see new certs | Re-install the new CA on every client |
| Signing key lost | Old signatures unverifiable | Unrecoverable; rotate to a new key and re-sign future images |
| Forgejo data lost with no backup | **All repositories gone** | Unrecoverable — this is why Forgejo is backed up first |
| Disk fails | Whole host down | New disk/VM, restore from off-host backup, follow [Chapter 22](#22-reprovisioning-guide) |
| Host compromised | Trust in all state | Rebuild from scratch; treat all secrets as burned |

### 19.8 What is not implemented (be honest)

```text
Off-host backup destination      : not configured
Scheduled backup timer/cron      : does not exist
Restore test                     : not performed
Encrypted backup at rest         : not implemented
Backup retention policy          : not defined
```

These are the largest operational gaps in the environment. They are documented rather than glossed over. Until an off-host, tested backup exists, the honest statement is: **this homelab is not backed up.**

### 19.9 Verification

```bash
# Prove there is no scheduled backup
systemctl list-timers --all --no-pager | grep -i backup || echo "no backup timer"
crontab -l 2>/dev/null | grep -i backup || echo "no user backup cron"
sudo crontab -l 2>/dev/null | grep -i backup || echo "no root backup cron"

# List whatever backup artifacts exist
ls -la /srv/homelab/backups/ 2>/dev/null || echo "no backups directory"
```

---

## 20. Security model and known risks

### 20.1 What is being defended

This is a single-tenant home server on a flat home LAN. There is no multi-tenant boundary and no hostile insider. The realistic threats, in order:

1. **Opportunistic LAN or internet-exposed service exploitation** — an unauthenticated or weakly authenticated listener is found by a scanner.
2. **A compromised container reaching the host** — a malicious image or a runtime bug escaping the user namespace.
3. **A supply-chain compromise** — a poisoned base image or dependency shipping a backdoor.
4. **Data loss** — the failing disk (see [20.6](#206-disk-health--the-most-urgent-risk)).
5. **Credential compromise** — a secret read off the host or replayed from history.

The design answers (2) with rootless Podman and Tetragon, (3) with the pinned-image/CI policy gate, and (1) with UFW + Caddy + Authelia. It answers (4) and (5) poorly — see the gap list in [20.9](#209-risk-register).

### 20.2 Trust boundaries

```text
Internet / Tailscale / LAN
        |
        |  (1) UFW: default deny; only 22,80,443,53,2222,8000,8443,8445 from 192.168.1.0/24
        v
Host ports 80/443  ->  Caddy (rootless container)
        |                    |
        |                    |  (2) forward-auth -> Authelia (only reachable on loopback 9091)
        |                    v
        |             protected vhosts
        v
Other host listeners (bypass Caddy): code-server :8445, legacy-printer-app :8000,
sshd :22, Forgejo SSH 2222 (published on 192.168.1.102)
        |
        v
Rootless Podman user namespace (uid 1000 -> 100000:65536)
        |
        |  (3) Tetragon rootful, privileged, Network=none: in-kernel enforcement
        v
Host kernel
```

Two boundaries are weak:

- **Anything that bypasses Caddy is outside the Authelia boundary.** `code-server` and `legacy-printer-app` are direct host listeners. UFW is the only control in front of them.
- **The rootless user namespace is shared by every application container.** All nine run as `ipsix`. They are on separated networks (`proxy`, `ci`, `internal`), but a container escape lands in the same user namespace as the others.

### 20.3 Authentication and authorization

| Surface | Mechanism | Strength |
|---|---|---|
| `auth.homelab.test` | Authelia portal | Strong (TOTP-capable, file-backed user DB) |
| `homelab.test`, `test.homelab.test` | Authelia forward-auth | Strong |
| `netdata.homelab.test` | Authelia forward-auth | Strong |
| `observe.homelab.test` | Authelia forward-auth **plus** OpenObserve login | Strong (double prompt expected) |
| `ci.homelab.test` | Authelia except webhook/health paths | Strong, with a deliberate carve-out |
| `git.homelab.test` | Forgejo native login / OIDC via Authelia | Strong |
| `registry.homelab.test` | Zot own 401 + htpasswd + OIDC | Moderate — **not** behind forward-auth by design |
| `code-server :8445` | **None** (`--without-connection-token`) | **None** |
| `legacy-printer-app :8000` | Its own minimal web auth | Weak |
| SSH :22 | Public key only | Strong |

The Zot carve-out is intentional: Docker/OCI clients send a `401` challenge and then authenticate; forward-auth in front of `/v2/` breaks the registry protocol. This is why `registry.homelab.test/v2/` must return `401` unauthenticated. It is verified to do so.

### 20.4 Secrets management

Secrets are stored as files, not in unit files:

- `0600` files under `/srv/homelab/data/` for Authelia, signing, Woodpecker, Zot, OpenObserve, and Alloy.
- `0700` directories for the most sensitive trees (`authelia/secrets`, `signing`, `forgejo/{git,custom,indexers}`).
- `EnvironmentFile=` for OpenObserve so credentials never appear in the generated `podman run` line or in `journald`.
- The Alloy `Authorization` header is the one secret embedded in a config file; that file is `0600`.

Rules enforced by convention:

- Never pass a secret as `podman run -e SECRET=value`.
- Never echo a secret into an artifact; the CI build step writes its registry `DOCKER_CONFIG` **after** the image build so credentials stay out of the build context.
- Never commit `cosign.key`, `cosign.password`, or any `*_secret` file.

The one secret *deliberately* committed is `cosign.pub` — a public key is not a secret.

### 20.5 Runtime security (Tetragon)

[Chapter 15](#15-runtime-security-with-tetragon) covers the mechanism. The security-relevant summary:

- Containers cannot exec from `/tmp`, `/dev/shm`, `/var/tmp`, `/run/shm` (EACCES).
- Containers cannot load kernel modules or call `bpf(2)` (EPERM).
- Containers cannot `ptrace`, `kexec_load`, `reboot`, `perf_event_open`, `open_by_handle_at`, `swapon`, `add_key`, `keyctl` (EPERM).
- Writes to `core_pattern`, `modprobe`, `uevent_helper`, and `release_agent` are denied (EACCES).
- Every open of a control-plane or high-value file is recorded.

What it does **not** do: it does not restrict the host's own processes, does not encrypt secrets, and does not close every abuse path for allowed syscalls.

### 20.6 Disk health — the most urgent risk

The single disk (`/dev/sda`, a 2.5″ HDD) reports **SMART overall health PASSED** but the raw attributes are marginal:

| ID | Attribute | Value | Raw | Reading |
|---|---|---|---|---|
| 5 | Reallocated_Sector_Ct | 100 | **0** | No sectors remapped yet |
| 9 | Power_On_Hours | 072 | 24940 | ~2.85 years of runtime |
| 187 | Reported_Uncorrect | 059 | **41** | 41 uncorrectable errors seen |
| 193 | Load_Cycle_Count | 001 | **763318** | Extreme head-load cycling |
| 194 | Temperature_Celsius | 041 | 41 °C | Warm but within range |
| 196 | Reallocated_Event_Count | 075 | **22485** | 22,485 remap events (worst value 75) |
| 197 | Current_Pending_Sector | 100 | 0 | No sectors pending remap right now |
| 199 | UDMA_CRC_Error_Count | 200 | **1058** | 1,058 interface CRC errors |

Interpretation:

- **`Load_Cycle_Count` of 763,318 with a normalized value of 001** is the loudest warning. The head has parked and unparked an extreme number of times; the drive is far past its design life on that axis.
- **`Reallocated_Event_Count` 22,485** with `Reallocated_Sector_Ct` 0 is contradictory on its face; the drive is reporting a very large number of remap *events* while the spare-sector counter has not yet decremented. Either way, it indicates a drive that has been doing a great deal of internal error handling.
- **`UDMA_CRC_Error_Count` 1058** points at the SATA cable or controller as well as the drive. A CRC error is a transmission error, not a media error — reseating or replacing the cable is cheap and worth doing.
- **`Reported_Uncorrect` 41** means real uncorrectable reads have occurred.

The disk is on borrowed time. This is the highest-priority risk in the environment, and it is the direct motivation for [Chapter 19](#19-backup-restore-and-disaster-recovery). **Back up before doing anything else.**

### 20.7 Exposure beyond UFW

UFW filters host ingress, but a process binding `0.0.0.0` is reachable from any process on the host and from the tailnet if the tailnet ACL permits:

```text
sshd              0.0.0.0:22        restricted by UFW
Caddy             *:80, *:443       restricted by UFW
legacy-printer-app 0.0.0.0:8000     allowed from LAN
code-server       192.168.1.102:8445 allowed from LAN; no auth
Technitium        192.168.1.102:53  DNS service; admin UI on loopback + Caddy
PostgreSQL        (none)            only on the `data` network; no host port
pgvector          (none)            (removed 2026-11-14 with AnythingLLM)
Open WebUI        192.168.1.102:8080 LAN-only UFW rule; also chat.homelab.test
AnythingLLM       192.168.1.102:3001 (removed 2026-11-14; port closed)
Syncthing         192.168.1.102:22000 (tcp+udp), 21027/udp  LAN-only; GUI on loopback + Caddy
```

Binding host-only services to `127.0.0.1` is the recommended defence in depth.

### 20.8 Supply chain

- Every image is pinned to an exact tag; `check-pins.sh` enforces this on the host and the CI `pinning.rego` policy enforces it in the pipeline.
- The CI pipeline scans for secrets (gitleaks), static-analysis issues (Semgrep), known dependency vulnerabilities (OSV-Scanner), and image CVEs (Trivy), then signs the image with cosign and attaches an SPDX SBOM as an OCI 1.1 referrer.
- The policy gate refuses an unsigned artifact, an artifact with no SBOM, an SBOM with no packages, and any CRITICAL CVE that has a published fix.

The gate is a *demonstration* for the demo application; the homelab's own service images are pulled from upstream, not built by this pipeline. The homelab therefore benefits from the pinning policy but not from the SBOM/signing gate for its production containers.

### 20.9 Risk register

| # | Risk | Severity | Current state | Recommended action |
|---|---|---|---|---|
| R1 | Failing disk, no off-host backup | **Critical** | SMART marginal; no backup timer or destination | Off-host, tested backup immediately |
| R2 | `code-server` unauthenticated on the LAN | **High** | `--without-connection-token`, full IDE as `ipsix` | Disable, or bind loopback, or token, or behind Authelia |
| R3 | Passwordless sudo for `ipsix` | **High** | `NOPASSWD:ALL` | Require password or scope NOPASSWD |
| R4 | `ollama` bound to `0.0.0.0:11434` | **Resolved** (2026-11-14) | Service removed entirely; port closed | — |
| R5 | `legacy-printer-app` on `0.0.0.0:8000` | Medium | Allowed from LAN, no purpose | Disable, mask, remove rule |
| R6 | Zot not behind forward-auth | Low (by design) | `/v2/` returns 401 | Keep; do not add forward-auth |
| R7 | Stale UFW rule for 8443 | Low | No listener | Confirm intent, then remove; 2222 is now active for Forgejo SSH |
| R8 | X11/TCP forwarding enabled in sshd | Low | Enabled | Disable if not tunnelling |
| R9 | Local DNS now deployed | Low | Technitium live on `192.168.1.102:53` | Keep forwarders healthy; document client DNS settings |
| R13 | DNSSEC validation disabled in Technitium | Low | Forwarders validate upstream | Re-enable if UDP 53 egress to authorities is fixed |
| R10 | Secrets present in shell/session history | Medium | History exists | Treat as sensitive; rotate if leaked |
| R11 | Single disk, single point of failure | **Critical** | One `/dev/sda2` | Off-host backup + replacement disk |
| R12 | No restore test ever performed | **High** | Never done | Perform and record a restore test |

### 20.10 Verification commands

```bash
# Listeners and who owns them
sudo ss -lntup

# Firewall
sudo ufw status numbered

# SSH effective policy
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|kbdinteractive|pubkeyauth|x11forwarding|allowtcpforwarding'

# Disk health
sudo smartctl -a /dev/sda | grep -E 'SMART overall|Reallocated|Reported_Uncorrect|UDMA_CRC|Load_Cycle|Temperature'

# Secret file modes
find /srv/homelab/data -maxdepth 2 -type f \( -name '*secret*' -o -name '*.key' -o -name '*.env' -o -name 'htpasswd' \) \
  -printf '%m %u:%g %p\n' 2>/dev/null | sort

# Runtime enforcement
sudo podman exec tetragon tetra tracingpolicy list
```

---

## 21. Technical decisions and trade-offs

Every decision below was made against the real constraints of the host: 15 GiB RAM, an 8-thread i7-2630QM, a single failing 2.5″ HDD, and a home LAN. The recurring principle is *fit the hardware*, and the recurring tension is *rootless by default* versus the few things that genuinely need root.

### 21.1 Rootless Podman + Quadlet, not Docker or rootful Podman

| Option | Why it was rejected |
|---|---|
| Docker + Compose | A root daemon; a container escape is host root |
| Rootful Podman | Same blast radius as Docker without the tooling familiarity |
| **Rootless Podman + Quadlet** | Chosen: user namespace, daemonless, `systemctl --user` lifecycle |

Cost: one deliberate rootful exception (Tetragon), and the need to understand subordinate UIDs. Benefit: nine of ten workloads cannot touch host root even on escape.

### 21.2 Caddy, not nginx or Traefik

- Automatic internal-CA TLS for every `*.homelab.test` vhost with no certbot and no external DNS.
- `forward_auth` is a first-class directive, so Authelia integration is a few lines, not a Lua/nginx module.
- A single Caddyfile is the entire routing table.

Cost: Caddy's config language is opinionated. Benefit: TLS and auth are declarative.

### 21.3 Authelia, not a simpler auth proxy

- Forward-auth with an OIDC provider, so Forgejo and Zot get real OIDC without a second identity system.
- File-backed user database; no external LDAP or database to run.
- TOTP-capable, which is the point of putting auth in front of a single-user service.

Cost: one more stateful service (SQLite) and a set of secret files. Benefit: one identity plane for the whole host.

### 21.4 Zot, not Harbor or Forgejo's registry

```text
OCI Distribution Spec conformant: podman, docker, containerd, kubelet all work
single distroless binary, no external database, no Java, no separate auth service
extensions cover what a homelab registry needs: ui, search, metrics, scrub, dedupe, GC
Authelia OIDC for humans, htpasswd for machines
Forgejo keeps source control, Zot keeps artifacts
```

Harbor is the documented "revisit if" option — only if replication, quotas, or robot accounts become real needs.

### 21.5 Woodpecker, not Forgejo Actions

- Real per-step containers with arbitrary images and service containers.
- A control plane independent of Forgejo's release cycle.
- The agent runs steps through the rootless Podman socket, so the blast radius stays inside `ipsix`.
- Forgejo remains the single source of truth for identity and repositories.

Forgejo Actions + Runner stays documented as the alternative.

### 21.6 Zot deliberately not behind forward-auth

OCI clients expect a `401` challenge and a credential retry. `forward_auth` answers `302` to Authelia, which every OCI client treats as an error. Protecting only `/` and bypassing `/v2/*` also fails, because the UI's API calls then run unauthenticated. So Zot owns its own authn/authz, and Authelia is only the OIDC identity provider for the browser UI. `registry.homelab.test/v2/` returning `401` is a feature, not a bug.

### 21.7 Netdata + OpenObserve, not Prometheus + Grafana + Loki

The original plan prescribed Prometheus + Grafana + node_exporter + blackbox_exporter. That is four more containers and a time-series database to answer a question Netdata answers with one.

| Option | Containers | Storage | Fits |
|---|---|---|---|
| **Netdata** `v2.12.3` | 1 | own dbengine, sequential writes | yes, verified rootless |
| **OpenObserve** `v1.1.2` | 1 | Parquet, columnar/compressed | yes |
| SigNoz `v0.149.0` | 5–6 | ClickHouse | no: 4 GB minimum, random IO + merges on a platter |
| Coroot `0.28.0` | 4 | ClickHouse | no: needs eBPF and tracefs writes, blocked rootless |

Coroot was rejected for a concrete reason, not taste: it needs a privileged node agent that can write tracefs, and this host has `unprivileged_bpf_disabled=2` and a non-writable `/sys/kernel/tracing`. Running it would require a root unit, breaking the rootless rule.

OpenObserve is one Rust binary; no JVM, no ClickHouse, no metadata DB, no cluster. Its one gap is authentication — OIDC/RBAC are Enterprise-only — closed at the edge by Authelia plus OpenObserve's own login. The double prompt is the honest cost of the OSS build.

### 21.8 Tetragon, not Falco

Falco was deployed first, measured, and removed:

```text
out-of-band evaluation   a rule match alerts a userspace daemon; the response
                         (kill, pause) is a second, asynchronous action
empty container.id       Falco's custom tmpfs rule never fired: upper-layer
                         execve events carry no container.id
```

That is detection that cannot be relied on and prevention that cannot be claimed. Tetragon attaches a BPF program at the hook and returns an error from inside the kernel — kprobe `Override`, LSM `Override`, or `Sigkill`. No userspace round-trip, no race. Cost: it must run rootful and privileged.

### 21.9 LSM policy without a GRUB parameter

The `20-enforce-host-integrity` LSM policy was originally gated behind `lsm=...,bpf` in GRUB. That is exactly the boot dependency that caused the 2026-11-10 failure ([Chapter 16](#16-boot-integrity-and-kernel-recovery)). Kernel 7.0.x already lists `bpf` in the default LSM stack, so the GRUB edit was removed and the policy now loads with no boot-parameter dependency. **Runtime security must not depend on a boot parameter.**

### 21.10 NVIDIA removed, not repaired

The GPU is a GeForce GT 540M (Fermi), unused on a headless server. Its DKMS module failed to build against kernel 7.0.0 and broke the kernel install. Purging NVIDIA removed the component that broke the machine and eliminated a whole class of kernel-update failures. The cost — no GPU — is not a cost on this host.

### 21.11 Ollama removed; code-server kept

`ollama` was installed outside `apt` and had been kept because the session history records an explicit decision to keep it. On 2026-11-14 it was removed completely — binary, unit, user, group, and 6.9 GiB of models — once inference moved to the MacBook M4's Ollama. The removal also eliminated a silent misconfiguration trap: Open WebUI's persisted `host.docker.internal:11434` default resolved to this host and listed the wrong models. See [17.1](#171-ollama--removed-2026-11-14).

`code-server` remains installed and unmanaged. Being unauthenticated is flagged as the single largest exposure.

### 21.12 Local DNS designed but not deployed

Technitium was designed and configured, and UFW still carries port-53 rules, but **no DNS service is running**; `systemd-resolved` handles loopback and `/etc/hosts` provides `*.homelab.test` names. The trade-off recorded here is honest: name resolution works only for clients whose hosts file has been edited. This is a known gap, not a design win.

### 21.13 Open questions still open

```text
Local DNS            : deploy Technitium, or formalise /etc/hosts management?
code-server          : disable, tunnel, token, or proxy behind Authelia?
legacy-printer-app   : disable and mask (recommended) or leave?
Stale UFW rule       : remove 8443 after confirming intent? (2222 is now in use)
Backups              : choose an off-host target and schedule it
Disk                 : replace /dev/sda before it fails
```

---

## 22. Reprovisioning guide

### 22.1 Scope and assumptions

This chapter rebuilds the environment on a clean Ubuntu host. It is written from the verified current state, not from the original plan, so following it produces the machine that exists today. It assumes:

- One Ubuntu 26.04.x LTS host with a single ext4 root disk.
- A reachable LAN gateway and a fixed LAN address (here `192.168.1.102`).
- An operator who can edit `/etc/hosts` on client machines.
- A copy of the secrets (see [19.2](#192-what-is-stateful-and-must-be-preserved)). **Without the secrets, this is a rebuild, not a restore** — you will get new CAs, new session keys, and new signing keys.

Nothing here is a substitute for restoring data. Rebuilding the services without the data gives a working but empty environment.

### 22.2 Phase 0 — Prepare

1. Install Ubuntu Server 26.04.x LTS, create user `ipsix` (uid/gid 1000), set the hostname to `homelab`.
2. Set the timezone and confirm the clock:

```bash
timedatectl status
```

3. Install the baseline packages:

```bash
sudo apt update
sudo apt install -y \
  curl wget git jq ca-certificates gnupg openssl unzip tar gzip \
  rsync sqlite3 smartmontools ufw lsof net-tools dnsutils tree
```

### 22.3 Phase 1 — Host baseline

**SSH** (`/etc/ssh/sshd_config.d/` drop-in):

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
```

```bash
sudo sshd -t && sudo systemctl restart ssh
# verify a SECOND session works before closing the first
```

**UFW:**

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 80 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 443 proto tcp
sudo ufw enable
sudo ufw status verbose
```

Add the other rules (53, 8000, 8443, 8445) only as the services that need them are deployed. Rule 2222 is in use by Forgejo SSH. Do not copy the stale rules wholesale.

**Networking** (`/etc/netplan/*.yaml`), `networkd` renderer, DHCP with DNS disabled:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp2s0:
      match:
        macaddress: "b8:70:f4:59:95:5a"
      dhcp4: true
      dhcp4-overrides:
        use-dns: false
      dhcp6: true
      dhcp6-overrides:
        use-dns: false
      set-name: "enp2s0"
      nameservers:
        addresses:
          - 1.1.1.3
          - 1.0.0.3
```

Update the MAC for the new NIC. Then:

```bash
sudo netplan try
sudo netplan apply
```

If `systemd-networkd-wait-online` hangs waiting for DNS, add the drop-in used on this host (see [Chapter 8](#8-networking-dns-and-name-resolution)).

**`/etc/hosts`** — add the vhost block and correct the hostname line:

```text
127.0.0.1   localhost
127.0.1.1   homelab
192.168.1.102 homelab.test
192.168.1.102 git.homelab.test
192.168.1.102 auth.homelab.test
192.168.1.102 test.homelab.test
192.168.1.102 ci.homelab.test
192.168.1.102 registry.homelab.test
192.168.1.102 netdata.homelab.test
192.168.1.102 observe.homelab.test
```

### 22.4 Phase 2 — Podman and the rootless platform

```bash
sudo apt install -y podman
podman --version
podman info --format '{{.Host.CgroupsVersion}}'   # must be v2
loginctl enable-linger ipsix
loginctl show-user ipsix -p Linger                 # Linger=yes
grep '^ipsix:' /etc/subuid /etc/subgid
```

Confirm `podman.socket` (user) is active and the system-wide socket is disabled:

```bash
systemctl --user is-active podman.socket
systemctl is-enabled podman.socket 2>/dev/null || echo "system socket disabled"
```

Create the data root and networks:

```bash
sudo install -d -o ipsix -g ipsix -m 0755 /srv/homelab/data
podman network create proxy
podman network create ci
podman network create internal
```

Subnets are assigned by Podman (verified: `proxy 10.89.0.0/24`, `internal 10.89.1.0/24`, `ci 10.89.2.0/24`). Do not hard-code them; use container names for service-to-service traffic.

### 22.5 Phase 3 — Services in dependency order

Deploy one layer at a time and verify before moving on. Each item below is fully specified in its chapter.

| Order | Service | Chapter | Depends on |
|---|---|---|---|
| 1 | Caddy | [9](#9-reverse-proxy-tls-and-authentication) | `proxy` network |
| 2 | Authelia | [9](#9-reverse-proxy-tls-and-authentication) | Caddy for the `auth` vhost |
| 3 | Forgejo | [10](#10-forgejo) | `proxy` + `internal`, Authelia OIDC |
| 4 | Zot | [12](#12-zot-oci-registry) | `proxy`, Authelia OIDC, htpasswd |
| 5 | Woodpecker server + agent | [11](#11-woodpecker-ci) | Forgejo OAuth, Podman socket, `ci` + `proxy` |
| 6 | Netdata | [14](#14-observability) | `proxy`, Caddy |
| 7 | OpenObserve | [14](#14-observability) | `proxy`, Caddy |
| 8 | Alloy | [14](#14-observability) | OpenObserve, Caddy logs |
| 9 | Tetragon | [15](#15-runtime-security-with-tetragon) | rootful, kernel BTF/securityfs |
| 10 | CI repository + pipeline | [13](#13-cicd-supply-chain-pipeline) | Zot, Woodpecker, signing key |

For each service:

1. Create the data directories with the correct owner and mode.
2. Write the Quadlet under `~/.config/containers/systemd/` (or `/etc/containers/systemd/` for Tetragon).
3. Write the config and secret files with the modes from [Chapter 6](#6-host-hardening).
4. `systemctl --user daemon-reload` then `systemctl --user start <name>.service`.
5. Verify health and the route.

### 22.6 Phase 4 — Restore data

If restoring from backup, stop each unit and replace its data directory **before** starting it (see [19.6](#196-restore-procedure)). Restore order: secrets first, then Authelia data, then Forgejo, then the rest. Restoring the Caddy CA before first start avoids re-trusting clients.

### 22.7 Phase 5 — Operational gates

Recreate the two guard scripts (verbatim in [Chapter 15](#15-runtime-security-with-tetragon) and [Chapter 16](#16-boot-integrity-and-kernel-recovery)):

```text
/home/ipsix/bin/check-pins.sh    image pinning across both Quadlet dirs
/home/ipsix/bin/check-boot.sh    pre-reboot kernel/initramfs integrity
```

Then run the full health check from [18.2](#182-daily--after-reboot-health-check).

### 22.8 Phase 6 — Clients

- Install the Caddy internal CA root certificate on every client that must reach the vhosts without warnings.
- Add the `*.homelab.test` entries to every client's hosts file (or deploy local DNS).
- Confirm each route returns the expected code from a client, not just from the host.

### 22.9 What cannot be restored

```text
Old cosign signatures        need the old cosign.key
Old Authelia sessions/TOTP   need the old secrets + db
Old registry SBOM tags       only the ones still in Zot storage
Old access/metric/log history only if OpenObserve/Netdata data was backed up
```

If the signing key is lost, future images can be signed with a new key, but old signatures cannot be verified.

### 22.10 Reprovision checklist

```text
[ ] Ubuntu installed, hostname homelab, user ipsix uid/gid 1000
[ ] timezone and clock correct
[ ] baseline packages installed
[ ] SSH key-only, second session verified
[ ] UFW default-deny + LAN rules
[ ] netplan DNS override, 100 Mb/s link confirmed
[ ] /etc/hosts vhost block
[ ] podman installed, cgroup v2, linger enabled
[ ] proxy/ci/internal/data/knowledge networks created
[ ] Caddy running, internal CA issued
[ ] Authelia running, auth vhost 200
[ ] Forgejo running, git vhost 200
[ ] Zot running, /v2/ returns 401
[ ] Woodpecker server + agent running
[ ] Netdata, OpenObserve, Alloy running
[ ] Tetragon rootful running, four policies loaded
[ ] CI pipeline green, image signed with SBOM
[ ] check-pins.sh 45/45 rootless + 5/5 rootful
[ ] check-boot.sh PASS 0 warnings
[ ] Open WebUI + Syncthing running (AnythingLLM removed 2026-11-14)
[ ] Syncthing paired, PDF/Markdown scope verified, receive-only on the server
[ ] chat/llm/sync vhosts + DNS records behind Authelia
[ ] remote Ollama reachable at 192.168.1.101:11434; both apps list the model
[ ] client CA + hosts entries
[ ] backup destination configured and restore tested
```

---

## 23. Troubleshooting catalogue

This chapter consolidates the failure modes documented across the build and the per-chapter troubleshooting tables. It is organised by layer. Each row names a symptom, the cause, and the fix.

### 23.1 Boot, kernel, and packages

| Symptom | Cause | Fix |
|---|---|---|
| Host does not boot after a kernel upgrade | Kernel installed without an initramfs (DKMS/postinst abort) | Live USB → chroot → `update-initramfs -c -k <ver>` → `update-grub` |
| `dpkg --audit` shows a half-configured kernel | postinst aborted mid-install | Fix the hook (usually DKMS), then `sudo dpkg --configure -a` |
| DKMS module fails to build | Out-of-tree driver incompatible with the new kernel | Remove the driver if unused, or pin a compatible kernel |
| `check-boot.sh` fails on a kernel | Missing image/initramfs/GRUB entry | Fix before rebooting; never reboot on FAIL |
| LSM policy does not load after reboot | `bpf` absent from the LSM stack | `cat /sys/kernel/security/lsm`; do **not** re-add `lsm=` unless required |
| `/boot` shows huge free space | `/boot` is on the root filesystem | Expected; no action |
| Clock drift | Timezone/NTP | `timedatectl status`; ensure `chrony` is active |

### 23.2 Networking and DNS

| Symptom | Cause | Fix |
|---|---|---|
| `systemd-networkd-wait-online` hangs | It waits for DNS that netplan disabled | Add the drop-in that drops netplan's `--dns` |
| `*.homelab.test` does not resolve on a client | No local DNS; `/etc/hosts` missing entries | Add the vhost block to the client's hosts file |
| `homelab.homelab.test` fails | Not defined; canonical name is `homelab.test` | Use `homelab.test` |
| Image pulls/pushes are slow | Link negotiated at 100 Mb/s | Replace the cable/port; check `/sys/class/net/enp2s0/speed` |
| Link flaps | Loose Ethernet cable | Reseat; the 2026-11-10 outage was exactly this |
| Port 53 has a UFW rule but nothing answers | Local DNS not deployed | Expected; `systemd-resolved` only |

### 23.3 Podman and Quadlet

| Symptom | Cause | Fix |
|---|---|---|
| A container cannot write its bind mount | Missing `:Z`/`:z`, or uid mapping | Add the SELinux label or `--userns=keep-id` as appropriate |
| Container uid maps to `100000`, mount not writable | No `keep-id` | Use `--userns=keep-id` in the Quadlet |
| A new Quadlet does not appear | Generator not re-run | `systemctl --user daemon-reload` |
| `systemctl --user enable` creates a broken unit | Quadlet units are generated | Never `enable`; rely on the generator + `WantedBy` |
| Containers stop when SSH closes | Lingering disabled | `loginctl enable-linger ipsix` |
| Container cannot resolve another container by name | Different networks | Attach both to the same network (e.g. Forgejo on `proxy` + `internal`) |
| Rootless container cannot bind a low port | Unprivileged port range | Caddy binds 80/443 through Podman's port mapping; verify mapping |
| Disk fills with image layers | Old images/tags | `podman image prune`; check `/var/lib/containers/storage` |

### 23.4 Caddy, TLS, and Authelia

| Symptom | Cause | Fix |
|---|---|---|
| Client shows a TLS warning | Caddy internal CA not trusted | Install the CA root on the client |
| A protected vhost returns `200` with no login | Live `authelia_session` cookie (SSO passthrough) | Probe with no cookies or a private window |
| A protected vhost returns `302` in a loop | Authelia session/cookie problem | Check Authelia health, secrets, and clock skew |
| Registry clients fail against `registry.homelab.test` | Forward-auth was added in front of Zot | Remove forward-auth; Zot must return its own `401` |
| Caddy has no access log | Global `log` configures a runtime logger, not access logs | Add `log <name>` per site |
| `ci.homelab.test` webhooks fail | Authelia applied to webhook paths | Keep `/api/hook*` and `/healthz` on the bypass list |
| `auth.homelab.test` is behind forward-auth | Portal must be a bypass | Exclude the auth vhost from forward-auth |
| Forgejo cannot trust the Caddy CA | CA not in the container trust store | `ExecStartPost` runs `update-ca-certificates` in the container as uid 0 |

### 23.5 Forgejo

| Symptom | Cause | Fix |
|---|---|---|
| Forgejo healthcheck red | Wrong health path or startup still running | Check `podman logs forgejo`; allow start period |
| OIDC login fails | Authelia client secret or redirect mismatch | Re-check the OIDC client config on both sides |
| Repository clone over SSH fails | Port 2222 not reachable | Confirm `podman port forgejo` shows `2222/tcp -> 192.168.1.102:2222`, UFW rule 8 is present, and the URL includes `:2222` |
| Cannot write git data | Wrong owner/mode on `/srv/homelab/data/forgejo/{git,custom,indexers}` | Restore `0700` and the expected uid/gid |

### 23.6 Woodpecker CI

| Symptom | Cause | Fix |
|---|---|---|
| Pipeline never starts, no steps | Clone plugin incompatibility | `WOODPECKER_DEFAULT_CLONE_PLUGIN=...plugin-git:2.11.0` |
| `exec: "/bin/sh": not found` | Distroless image used with `commands:` | Move arguments to `entrypoint:` |
| `osv-scanner: not found` | Not on `PATH` | Call `/osv-scanner` |
| `cosign` cannot authenticate to Zot | Registry flags do not accept `env://` | Write `.docker/config.json`, set `DOCKER_CONFIG` |
| SBOM missing from `oras discover` | SBOM pushed as a tag, not attached | Use `oras attach` |
| Agent does not pick up jobs | Agent not registered or socket unreachable | Check `woodpecker-agent` logs and `/run/user/1000/podman/podman.sock` |
| Agent re-registered with a new id | Socket/secret changed | Expected after a restart; verify the server sees one agent |

### 23.7 Zot registry

| Symptom | Cause | Fix |
|---|---|---|
| `/v2/` returns `302` instead of `401` | Forward-auth in front of the registry | Remove it; Zot owns auth |
| Push denied | Not authenticated or not authorized | Use htpasswd creds or an OIDC token; check `accessControl` |
| Storage grows without bound | GC/dedupe disabled | Keep `gc`, `dedupe`, `gcInterval` in `config.json` |
| OIDC login fails in the UI | Wrong issuer/credentials file | Verify `oidc-credentials.json` and `issuer: https://auth.homelab.test` |

### 23.8 Observability

| Symptom | Cause | Fix |
|---|---|---|
| Netdata shows container-only metrics | Missing host namespaces | Keep `PodmanArgs=--pid=host --cgroupns=host` and `/host/*` mounts |
| OpenObserve returns `502` | Container down or not on `proxy` | `podman ps`; check networks |
| Logs never appear in OpenObserve | Alloy cannot authenticate/reach the backend | Check `podman logs alloy`; verify the `Authorization` header and endpoint |
| Duplicate log lines after restart | Alloy state directory lost | Confirm `/var/lib/alloy/data` is mounted and writable |
| OpenObserve panics on start | Root password fails its complexity policy | Set upper+lower+digit+special in `openobserve.env` |
| `stats.doc_num` stays 0 | It counts flushed Parquet, not WAL | Query with `_search` instead |
| `_search` rejects a query | Open-ended time range | Pass explicit `start`/`end` |
| Disk fills | Retention/rotation disabled | Verify the Caddy/Tetragon/OpenObserve bounds |

### 23.9 Tetragon

| Symptom | Cause | Fix |
|---|---|---|
| LSM policy does not load | `bpf` missing from the LSM stack | `cat /sys/kernel/security/lsm`; verify `bpf` present |
| Host processes are also blocked | `NotIn host_ns` selector missing | Restore the `matchNamespaces` block |
| A policy change has no effect | File not in the mounted dir, or no restart | Copy into `policies/`, `systemctl restart tetragon` |
| Event log grows | Rotation flags removed | Restore `--export-file-max-size-mb` / `--export-file-max-backups` |
| Too much log noise | Raw exec/exit exported | Keep the `PROCESS_KPROBE`/`PROCESS_LSM` allowlist |
| `tetra` cannot connect | Wrong socket path | `--server-address=unix:///var/run/tetragon/tetragon.sock` |
| Boot hangs after enabling LSM | `lsm=` mis-set in GRUB | Do not set `lsm=`; `bpf` is default-on |

### 23.10 Auxiliary host services

| Symptom | Cause | Fix |
|---|---|---|
| `code-server` reachable with no login | `--without-connection-token` | Disable, bind loopback, add a token, or proxy behind Authelia |
| `legacy-printer-app` listening with no purpose | Installed as a CUPS-removal dependency | `systemctl disable --now` then `mask` |
| `ollama` still listening on `:11434` | Removal was incomplete (unit or binary left behind) | `systemctl disable --now ollama.service`; delete the unit and `/usr/local/bin/ollama`; `daemon-reload` |

### 23.11 Knowledge, sync, and AI front ends

| Symptom | Cause | Fix |
|---|---|---|
| Open WebUI crash-loops with `ValueError: Unknown embedding engine` | `RAG_EMBEDDING_ENGINE=sentence-transformers` | Set it to **empty**; if the bad value persisted in `webui.db`, stop the unit and clear the data directory |
| Syncthing reports 0 files although the folder is full | `.stignore` starts with `*` | Put the negated patterns first; Syncthing is first-match-wins |
| Syncthing cannot reach the peer | UFW, wrong device ID, or the peer has not added this device | Check `22000/tcp+udp` from the LAN; verify both device IDs; `podman logs syncthing` |

| `sync.homelab.test` returns `502` | Caddy cannot reach `syncthing:8384` | `podman exec caddy wget -qO- http://syncthing:8384/`; verify the `proxy` network |
| Syncthing GUI rejects the proxied Host header | Host check failed | The vhost must forward `Host: sync.homelab.test`; verify with `curl -H 'Host: sync.homelab.test'` inside Caddy |
| Chat has no model | No provider configured or the Mac is offline | Check `curl http://192.168.1.101:11434/api/tags`; verify `OLLAMA_BASE_URL` in `open-webui.container` |
| Open WebUI lists the wrong models | A persisted value in `webui.db` (`config` table, `ollama.base_urls`) overrides the env default — env vars are only defaults | Stop the unit, set `ollama.base_urls` to `["http://192.168.1.101:11434"]`, start; or change it in Admin → Settings → Connections |
| Open WebUI silently reaches this host instead of the Mac | `host.docker.internal` resolves to `169.254.1.2` (the host) inside rootless Podman | Use the explicit LAN URL; the host's own Ollama was removed on 2026-11-14 |
| Chat replies are empty | Thinking model consumed a tiny `num_predict` budget | Raise the token limit; `qwen3.5:9B` reasons before answering |
| `chat`/`llm`/`sync` do not resolve | Missing Technitium A records | Add them to the `homelab.test` zone |

### 23.12 Universal first response

When something is wrong and the cause is not obvious:

```bash
systemctl --failed --no-pager
systemctl --user --failed --no-pager
podman ps -a --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
sudo podman ps -a --format 'table {{.Names}}\t{{.Status}}'
df -h /; free -h; uptime
sudo ss -lntup
sudo journalctl -p err -b --no-pager | tail -50
```

Then go to the layer-specific table above. Preserve evidence before restarting anything ([18.11](#1811-incident-response-sequence)).

---

## 24. Living documentation and change control

### 24.1 Documentation is part of the change

A change to the server is not finished when the service works. It is finished when the service works **and** this documentation matches it. An undocumented change is a future outage, because the next operator (often the same person, months later) has no way to know what is real.

The rule, stated plainly:

> **Every infrastructure change updates the documentation in the same change.** No exceptions for "small" edits.

### 24.2 The three documents and what each is for

| Document | Purpose | Audience | Update trigger |
|---|---|---|---|
| `HOME-SERVER-PLAYBOOK.md` (this book) | How the system works, why, and how to rebuild it | An operator rebuilding or debugging | Any change to architecture, config, or procedure |
| `CHANGELOG.md` | What changed, when, and why | Anyone asking "when did this happen?" | Every change, with a date |
| `INFRASTRUCTURE-INVENTORY.md` | The current verified state at a glance | Anyone asking "what is running right now?" | Any change that alters current state |

They are complementary, not redundant. The playbook explains; the changelog narrates; the inventory snapshots.

### 24.3 Change control process

1. **State the change** in one sentence before doing it.
2. **Check dependencies.** Use the dependency table in [22.5](#225-phase-3--services-in-dependency-order) and the network diagram in [Chapter 2](#2-architecture-at-a-glance).
3. **Make one change.** Do not batch unrelated edits.
4. **Verify.** Run the relevant checks — `check-boot.sh` before a reboot, `check-pins.sh` after an image change, the route checks after a proxy/auth change.
5. **Record.** Add a dated `CHANGELOG.md` entry; update the affected playbook chapter; update `INFRASTRUCTURE-INVENTORY.md` if current state changed.
6. **Keep the rollback target.** Note the previous image tag, config path, or unit state before overwriting it.

### 24.4 Recording a change — changelog entry format

Use real UTC dates only. Never invent a date. Never write a date you cannot source.

```markdown
## YYYY-MM-DD

- What changed (service, file, or unit).
- Why it changed (one line).
- Verification performed and its result.
- Rollback target if relevant.
```

If the exact date is unknown, put the entry under `Earlier history` and say so. Marking uncertainty is better than fabricating precision.

### 24.5 Separating fact from history

Every statement in this book belongs to exactly one category:

| Category | Meaning | How it is written |
|---|---|---|
| **Verified** | Seen in the live read-only audit | Stated plainly, with the audit date |
| **Historical** | Recorded in session history or the build plan | Attributed to its source, not to "now" |
| **Superseded** | Was true, has been replaced | Marked as superseded, kept for history |
| **Assumption** | Reasonable inference, not confirmed | Marked "assumed" or "unverified" |
| **Unknown** | No evidence either way | Marked "unknown" |

Never promote an assumption to a fact by repetition. When in doubt, re-verify with a read-only command and cite it.

### 24.6 Secrets policy for documentation

- Never write a secret value, hash, private key, password, or token into any document.
- Replace values with `<REDACTED>`.
- It is fine to document **that** a secret exists, **where** it lives, and its **file mode**.
- It is fine to publish public keys (`cosign.pub`).
- If a secret is ever suspected to have leaked (including into shell history or a session export), rotate it and record the rotation in the changelog without recording the value.

### 24.7 Verification-before-documentation rule

Do not document a service as active because it was configured. Document it as active only after observing it active. The audit that produced this book is the model:

- Every container status came from `podman ps`.
- Every unit status came from `systemctl`.
- Every route came from an HTTP probe.
- Every version came from the binary's own `--version`.

Where the docs contradict earlier claims (for example, PipeWire packages remaining installed, or local DNS being absent despite UFW rules), the docs record the observed reality and note the contradiction.

### 24.8 When to re-audit

Re-run the read-only audit and refresh `INFRASTRUCTURE-INVENTORY.md`:

- after any reboot;
- after any package or kernel upgrade;
- after adding, removing, or re-pinning a service;
- before handing the system to another operator;
- at least quarterly, because drift is silent.

### 24.9 Documentation review checklist

```text
[ ] Every new/changed service has a chapter or a chapter update
[ ] Every command shown is one that was actually run, or is clearly labelled as a template
[ ] No secret, hash, key, or credential appears anywhere
[ ] Dates are real and sourced
[ ] Historical, superseded, assumed, and unknown items are marked as such
[ ] CHANGELOG.md has a dated entry for the change
[ ] INFRASTRUCTURE-INVENTORY.md matches current state
[ ] Internal links and the table of contents resolve
[ ] Code fences are balanced
[ ] Rollback path is recorded
```

### 24.10 Why this matters here

This environment already contains one silent, latent failure that took the machine down: a kernel with no initramfs ([Chapter 16](#16-boot-integrity-and-kernel-recovery)). It was invisible in normal output. The only thing that prevents a repeat is a written guard (`check-boot.sh`) and a written rule to run it. Documentation is not overhead on this host; it is the control that turns a one-time recovery into a permanent safeguard.

---

## 25. Knowledge, documents, and local AI

**Current status: deployed (2026-11-14), AnythingLLM removed (2026-11-14).** Two rootless containers provide a private document library and a local-first AI front end: **Syncthing** replicates the laptop library to the server, and **Open WebUI** provides chat and document RAG. Generation runs on the **MacBook M4 at `192.168.1.101:11434`** (Ollama, `qwen3.5:9B`); embeddings stay on this server. Nothing here uses a cloud provider. AnythingLLM and its dedicated pgvector container were removed on 2026-11-14; see [25.5](#255-anythingllm-removal-record).

### 25.1 Components

| Container | Image pin | Networks | Host exposure | Role |
|---|---|---|---|---|
| `open-webui` | `ghcr.io/open-webui/open-webui:v0.13.3` | `proxy` | `192.168.1.102:8080` | Chat UI, Chroma-backed RAG |
| `syncthing` | `docker.io/syncthing/syncthing:2.1.7` | `proxy` | `127.0.0.1:8384`, `192.168.1.102:22000` (tcp+udp), `192.168.1.102:21027/udp` | Laptop to server document sync |

Both containers stay on the shared `proxy` network (`10.89.0.0/24`). The former dedicated `knowledge` network (`10.89.4.0/24`) was removed together with AnythingLLM and pgvector.

Quadlets live in `~/.config/containers/systemd/`: `open-webui.container` and `syncthing.container`. Both carry `[Install] WantedBy=default.target` and restart automatically after reboot.

### 25.2 Storage layout

| Path | Mode | Purpose |
|---|---|---|
| `/srv/homelab/data/knowledge/source/Books` | `0750` | Receive-only sync destination for the laptop library |
| `/srv/homelab/data/open-webui/data` | `0750` | Open WebUI SQLite, uploads, Chroma, model cache |
| `/srv/homelab/data/open-webui/secrets/webui.env` | `0600` | `WEBUI_SECRET_KEY` |
| `/srv/homelab/data/syncthing/config` | `0750` | Syncthing config, keys, index |
| `/srv/homelab/backups/{open-webui,syncthing}` | `0750` | Manual backup targets |

Secret values are never recorded in this book. Read them from the `0600` files when needed; do not copy them into shell history or chat.

The document library is **only** under `knowledge/`. Open WebUI does not mount the sync source, so it cannot write into it; uploads stay under its own data directory.

### 25.3 Syncthing: pairing and scope

| Side | Host | Folder | Type | Path |
|---|---|---|---|---|
| Laptop `silk-dome` | `192.168.1.104` | `books` | `sendonly` | `/home/ipsix/Desktop/Books` |
| Server `homelab` | `192.168.1.102` | `books` | `receiveonly` | `/data/Books` (container) |

- Device IDs are exchanged once and stored in each side's `config.xml`. They are public identifiers, but they are not reproduced here; read them from the config files.
- The server folder uses **staggered versioning** with `maxAge` 30 days and hourly cleanup. Deletions and overwrites from the laptop are recoverable from `.stversions` for 30 days.
- Server GUI: `https://sync.homelab.test` (Authelia), loopback break-glass `http://127.0.0.1:8384`.
- The server publishes `22000/tcp`, `22000/udp` (QUIC) and `21027/udp` (local discovery) on `192.168.1.102`; UFW allows them from `192.168.1.0/24` only.
- The laptop runs the official 2.1.7 tarball at `~/.local/bin/syncthing` under `~/.config/systemd/user/syncthing.service` (GPG-verified release checksum, linger enabled).

**Scope is PDF and Markdown only.** This is enforced on the laptop with `.stignore`:

```text
(?i)!*.pdf
(?i)!*.md
*
```

Syncthing uses **first-match-wins**, and a negated pattern makes it traverse otherwise ignored subdirectories. Putting `*` first would ignore everything, including PDFs. The file itself is never synced.

Both sides carry a `.stfolder` marker (plus a small marker file on the server). These are Syncthing metadata, not library content. The server is receive-only, so it never pushes changes back to the laptop.

**Verified 2026-11-14:** 205 PDF files, 5,994,476,340 bytes transferred; all 205 SHA-256 checksums match the laptop; no non-PDF/Markdown content arrived; source files were not modified.

To add another peer: add the device on both sides, share folder `books`, and keep the same `.stignore` on any send-only side.

### 25.4 Open WebUI

- `ghcr.io/open-webui/open-webui:v0.13.3`, published on `192.168.1.102:8080`, `WEBUI_URL=https://chat.homelab.test`.
- RAG embeddings run **locally in the container**: `RAG_EMBEDDING_ENGINE` is **empty** (not `sentence-transformers`), model `sentence-transformers/all-MiniLM-L6-v2`, 384 dimensions, `RAG_EMBEDDING_MODEL_AUTO_UPDATE=false`.
- Vector store is Chroma at `/app/backend/data/vector_db`.
- `ENABLE_OLLAMA_API=true` and `OLLAMA_BASE_URL=http://192.168.1.101:11434` point chat at the MacBook's Ollama. Embeddings stay local (see 25.6).
- `ENABLE_OPENAI_API=false`; telemetry disabled.
- `ENABLE_SIGNUP=false`. The first administrator account exists, so self-registration is closed; `DEFAULT_USER_ROLE=pending` remains as a fallback if signup is ever re-opened.
- Accounts are created in the web UI by the operator. No password is set or recorded by automation.

**Settings persist in SQLite, not in the environment.** Open WebUI writes every setting to the `config` table of `webui.db` and loads it at startup; the `Environment=` values are only defaults for keys that do not exist yet. A value changed in Admin → Settings stays changed across restarts even if the quadlet says otherwise. This is what caused the wrong-model incident: the persisted `ollama.base_urls` was `["http://host.docker.internal:11434"]` (which resolves to `169.254.1.2`, this host), overriding `OLLAMA_BASE_URL`. When env and UI disagree, the DB wins.

Inspect or correct persisted settings:

```bash
# stop the unit first so the running app cannot rewrite the row
systemctl --user stop open-webui.service
python3 - <<'PY'
import sqlite3
p = "/srv/homelab/data/open-webui/data/webui.db"
c = sqlite3.connect(p)
c.execute("update config set value=? where key=?",
          ('["http://192.168.1.101:11434"]', "ollama.base_urls"))
c.execute("update config set value=? where key=?",
          ('"http://192.168.1.101:11434"', "rag.ollama.base_url"))
c.commit()
for k, v in c.execute("select key,value from config where key like '%ollama%'"):
    print(k, "=", v)
PY
systemctl --user start open-webui.service
```

The equivalent UI path is Admin → Settings → Connections → Ollama Base URL. Either way, restart afterwards and confirm only `qwen3.5:9B` is listed.

`RAG_EMBEDDING_ENGINE` accepts only `''`, `ollama`, `openai`, `azure_openai`. A value of `sentence-transformers` raises `ValueError: Unknown embedding engine` at startup and the container crash-loops; the bad value can also persist in SQLite, in which case the data directory must be cleared if it was stored.

CPU-only embedding and Chroma were smoke-tested on this host (no AVX2): `SentenceTransformer(...).encode()` returns a 384-dimension vector, and a Chroma collection accepts and counts an embedding.

**Tuning applied 2026-11-14 (speed-focused).** These live in the `config` table of `webui.db`, so they survive restarts and override the quadlet defaults:

| Key | Value | Why |
|---|---|---|
| `models.default_params` | `num_ctx=16384`, `temperature=0.6`, `top_p=0.95`, `top_k=20`, `repeat_penalty=1.05`, `num_predict=4096`, plus the `system` prompt below | Bounds the KV cache and decoding; caps runaway generations |
| `rag.embedding_batch_size` | `32` (was `1`) | The single biggest ingest speedup on a CPU-only host |
| `rag.chunk_size` / `rag.chunk_overlap` | `1500` / `200` | Book-sized prose chunks; nothing had been ingested yet, so no re-embed was needed |
| `rag.top_k` | `8` (was `10`) | About 3k tokens of context per turn instead of 3.7k |
| `rag.enable_hybrid_search` | `true` | BM25 plus vector recall for names and technical terms |
| `task.tags.enable`, `task.follow_up.enable` | `false` | Each was an extra LLM round-trip to the Mac after every answer |
| `ui.enable_community_sharing` | `false` | No outbound calls on a private instance |
| `ui.default_models` | `["qwen3.5:9B"]` | Chat opens on the only model instead of resolving it first |

The default system prompt (model-level, applied to every chat) is:

```text
You are a precise, helpful assistant on a private homelab. The user's library of books and notes is available as retrieved context.

- When context is provided, ground the answer in it and cite sources inline as [id].
- If the context does not answer the question, say so in one sentence, then answer from general knowledge and label it as general knowledge.
- Lead with the answer, then give the shortest supporting detail. Skip preambles, apologies, and restating the question.
- Use Markdown lightly: short paragraphs, flat bullet lists, and fenced code blocks with a language tag.
- Never invent citations, quotations, page numbers, or file names.
- If a request is genuinely ambiguous, ask one focused question instead of guessing.
```

Edit it in Workspace → Models → `qwen3.5:9B` → System Prompt (stored as `params.system`). A per-chat system prompt still wins over this default.

Caddy compresses the SPA with `encode zstd gzip` on `chat.homelab.test`. The frontend bundle is ~250 MB on disk with individual chunks over 2 MB, so compression is a large first-load win.

### 25.5 AnythingLLM removal record

AnythingLLM and its dedicated pgvector container were **removed on 2026-11-14** at the operator's request, to keep a single AI front end. Removed: containers `anythingllm` and `pgvector`, their quadlets, both images (3.5 GB and 492 MB), the `knowledge` network, `/srv/homelab/data/anythingllm`, `/srv/homelab/data/pgvector`, the `llm.homelab.test` Caddy vhost, its Technitium A record, and UFW rule 11 (`3001/tcp`). No documents had been ingested, so nothing was lost.

Two failures found while diagnosing it are worth keeping:

1. **Authelia rejects any client `Authorization` header it cannot parse.** AnythingLLM's SPA sends its own `Authorization` header; Authelia tried to read it as an Authelia credential and answered `401` with a 16-byte `text/plain` body `401 Unauthorized` and `WWW-Authenticate: Basic realm="Authorization Required"`. This happened on *every* `/api/*` call, including routes with no app-side auth, which made it look like an AnythingLLM bug. The log line to look for is `failed to parse content of Authorization header: invalid scheme: the scheme is missing`. `forward_auth { header_up -Authorization }` is **not** honoured by this Caddy version: it validates but is silently dropped from the adapted config. A working fix would need a `route` block that saves the header in a variable, deletes it for the auth subrequest, and restores it before `reverse_proxy`.
2. **Never `install` or `mv` over a single-file bind mount.** `install` replaces the inode, while the container's bind mount stays pinned to the old one: the host file changed, `podman exec caddy grep` still showed the old content, and `caddy reload` kept loading the old config. Write in place (`cp new old`), and restart the container if the inode was already replaced.

### 25.6 Model provider: remote Ollama

Inference runs on the **MacBook M4 at `192.168.1.101:11434`**, not on this server. The server only hosts the front ends.

| Item | Value |
|---|---|
| Endpoint | `http://192.168.1.101:11434` |
| Ollama version | `0.40.16` (verified 2026-11-14) |
| Model | `qwen3.5:9B` — 9.7B parameters, `nvfp4`/MLX, 262,144-token context |
| Capabilities | completion, vision, tools, thinking |

The Mac's address is **DHCP-reserved on the router**, so it should stay at `192.168.1.101`. If it ever changes, update `OLLAMA_BASE_URL` in Open WebUI and restart. A sleeping or firewalled Mac presents as `connection refused` on `11434` even though the host still answers ping.

Wiring:

| App | Variables | Where |
|---|---|---|
| Open WebUI | `ENABLE_OLLAMA_API=true`, `OLLAMA_BASE_URL=http://192.168.1.101:11434` | `open-webui.container` |

Open WebUI reads `OLLAMA_BASE_URL` and falls back to it when `OLLAMA_BASE_URLS` is empty. The container reaches the endpoint directly over the LAN; no `host.docker.internal` shim is needed.

**Embeddings deliberately stay local.** Open WebUI uses in-container MiniLM (384-dim). Local embeddings keep ingestion and retrieval working when the Mac is asleep or away; only generation depends on the Mac being reachable. Nothing was ingested before the 2026-11-14 tuning, so the embedder could still be changed later without re-embedding; after the first ingest, switching invalidates every vector.

`qwen3.5:9B` is a **thinking** model: responses include a reasoning block before the answer. A very low token budget (`num_predict` around 8) can be consumed entirely by reasoning and return an empty `response`, which looks like a failure but is not.

Verification (run from the server):

```bash
# reachability from the host and from the container
curl -s http://192.168.1.101:11434/api/tags
podman exec open-webui python -c "import urllib.request,json;print([m['name'] for m in json.load(urllib.request.urlopen('http://192.168.1.101:11434/api/tags'))['models']])"

# Open WebUI effective config
podman exec -w /app/backend open-webui python -c "from open_webui.config import OLLAMA_BASE_URLS; print(OLLAMA_BASE_URLS)"
```

A quick generation benchmark (the Mac must be awake and serving):

```bash
/usr/bin/time -f 'wall=%es' curl -s --max-time 170 -X POST http://192.168.1.101:11434/api/chat \
  -d '{"model":"qwen3.5:9B","messages":[{"role":"user","content":"List three uses of a vector database."}],"stream":false,"options":{"num_predict":256}}' \
  | python3 -c "import json,sys;d=json.load(sys.stdin);print('tps',round(d['eval_count']/(d['eval_duration']/1e9),1),'| prompt_ms',round(d['prompt_eval_duration']/1e6))"
```

If the Mac is offline, chat returns a connection error; documents, embeddings, and the sync library are unaffected. Do not add a cloud fallback.

### 25.7 Access and firewall

| Name | LAN URL | HTTPS (Authelia) | Backend |
|---|---|---|---|
| Open WebUI | `http://192.168.1.102:8080` | `https://chat.homelab.test` | `open-webui:8080` |
| Syncthing | `http://127.0.0.1:8384` (server only) | `https://sync.homelab.test` | `syncthing:8384` |

Both HTTPS names sit behind Authelia forward-auth (`default_policy: two_factor`). DNS A records for `chat` and `sync` live in the `homelab.test` zone in Technitium; the former `llm` record was deleted with AnythingLLM.

UFW allows `8080/tcp`, `22000/tcp`, `22000/udp`, and `21027/udp` from `192.168.1.0/24` only. Nothing is exposed to the internet. The Syncthing GUI is published on loopback only. Port `3001/tcp` is closed again now that AnythingLLM is gone.

### 25.8 Operations

```bash
# status
systemctl --user status open-webui syncthing

# logs
podman logs --tail 50 open-webui
podman logs --tail 50 syncthing

# restart one service
systemctl --user restart open-webui.service

# Syncthing folder status (server)
KEY=$(grep -o '<apikey>[^<]*' /srv/homelab/data/syncthing/config/config/config.xml | sed 's/<apikey>//')
curl -fsS -H "X-API-Key: $KEY" 'http://127.0.0.1:8384/rest/db/status?folder=books'

# force a rescan on the laptop
KEY=$(grep -o '<apikey>[^<]*' ~/.local/state/syncthing/config.xml | sed 's/<apikey>//')
curl -fsS -X POST -H "X-API-Key: $KEY" 'http://127.0.0.1:8384/rest/db/scan?folder=books'

# remote Ollama reachability and model
curl -s http://192.168.1.101:11434/api/tags
curl -s http://192.168.1.101:11434/api/ps
```

Adding documents: upload them through the Open WebUI UI into the operator's own knowledge collection. Bulk ingestion is a manual, deliberate step; the sync destination is not mounted into the app.

### 25.9 Known limitations

1. **Chat depends on the MacBook.** If `192.168.1.101:11434` is unreachable, generation fails with `connection refused`. Embeddings, document storage, and sync stay local and keep working.
2. **Switching embedders re-embeds everything.** Moving from the local MiniLM embedder to an Ollama embedding model (e.g. after `ollama pull nomic-embed-text`) invalidates existing vectors; plan a full re-ingest.
3. **Settings live in SQLite, not the quadlet.** Changing an `Environment=` value does not override a setting the admin UI has already persisted in `webui.db`. Change it in the UI (or the DB) and restart; see [25.4](#254-open-webui).
4. **Chroma is smoke-tested, not load-tested.** A real document upload through the UI is still the acceptance test.
5. **The 2026-11-14 tuning is unbenchmarked end to end.** The Mac was offline during the change, so no generation or ingest timing exists yet; the first real upload and chat will establish the baseline.
6. **No automated backups.** The directories above are copy targets for a manual stop-copy-start or database dump.
7. **Single failing HDD.** See [Chapter 20](#20-security-model-and-known-risks).

---

## 26. Appendices

### Appendix A: Read-only verification script

This script reproduces the audit that produced this book. It changes nothing. Run it over SSH.

```bash
#!/usr/bin/env bash
# homelab-audit.sh — read-only verification of the current state.
set -uo pipefail

echo "===== host ====="
hostnamectl
echo "--- kernel ---"; uname -r
echo "--- lsm ---"; cat /sys/kernel/security/lsm; echo
echo "--- uptime ---"; uptime

echo "===== podman ====="
podman version --format '{{.Client.Version}} {{.Host.Security.Rootless}} {{.Store.GraphDriverName}}'
echo "--- rootless ps ---"
podman ps --format '{{.Names}}|{{.Image}}|{{.Status}}|{{.Ports}}'
echo "--- rootful ps ---"
sudo podman ps --format '{{.Names}}|{{.Image}}|{{.Status}}'
echo "--- networks ---"
podman network ls
echo "--- containers inspect ---"
for c in caddy authelia forgejo woodpecker-server woodpecker-agent zot netdata openobserve alloy; do
  printf '%s restarts=%s nets=%s\n' "$c" \
    "$(podman inspect "$c" --format '{{.RestartCount}}' 2>/dev/null || echo '?')" \
    "$(podman inspect "$c" --format '{{range $k,$v := .NetworkSettings.Networks}}{{$k}} {{end}}' 2>/dev/null)"
done

echo "===== units ====="
systemctl --user list-units --type=service --no-pager --no-legend | awk '{print $1,$3,$4}'
echo "--- failed ---"
systemctl --failed --no-pager
systemctl --user --failed --no-pager
echo "--- linger ---"
loginctl show-user ipsix -p Linger

echo "===== quadlets ====="
ls -la /home/ipsix/.config/containers/systemd/
ls -la /etc/containers/systemd/

echo "===== tetragon ====="
systemctl is-active tetragon.service
sudo podman exec tetragon tetra tracingpolicy list 2>/dev/null || true
ls -la /srv/homelab/data/tetragon/policies/ /srv/homelab/data/tetragon/optional/

echo "===== routes ====="
for h in auth homelab test git ci registry netdata observe; do
  printf '%-24s ' "$h.homelab.test"
  curl -sk -o /dev/null -w '%{http_code}\n' "https://$h.homelab.test/"
done
printf 'registry /v2/ (want 401)  '
curl -sk -o /dev/null -w '%{http_code}\n' https://registry.homelab.test/v2/

echo "===== firewall and listeners ====="
sudo ufw status numbered
sudo ss -lntup

echo "===== storage ====="
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
df -h /
echo "--- smart ---"
sudo smartctl -a /dev/sda | grep -E 'SMART overall|Reallocated|Reported_Uncorrect|UDMA_CRC|Load_Cycle|Temperature'

echo "===== guards ====="
~/bin/check-boot.sh
~/bin/check-pins.sh
```

### Appendix B: Port, route, and network matrix

**Host listeners (verified):**

| Port | Proto | Bind | Owner | UFW | Notes |
|---|---|---|---|---|---|
| 22 | TCP | `0.0.0.0`, `[::]` | `sshd` | LAN | key-only |
| 80 | TCP | `*` | Caddy (rootlessport) | LAN | redirect/serve |
| 443 | TCP | `*` | Caddy (rootlessport) | LAN | TLS |
| 53 | UDP/TCP | `127.0.0.53`, `127.0.0.54` | `systemd-resolved` | rule present, no `192.168.1.102` listener | dormant |
| 8000 | TCP | `0.0.0.0`, `[::]` | `legacy-printer-app` | LAN | unintended |
| 8445 | TCP | `192.168.1.102` | `code-server` | LAN | **no auth** |
| 9091 | TCP | `127.0.0.1` | Authelia (rootlessport) | loopback only | behind Caddy |
| 41641 | UDP | `0.0.0.0`, `[::]` | `tailscaled` | — | Tailscale |
| 34880/64742 | TCP | `tailscale0` | `tailscaled` | — | Tailscale |
| 2222 | TCP | `192.168.1.102` | Forgejo SSH (rootlessport) | LAN | `ssh://git@git.homelab.test:2222` |
| 8443 | TCP | — | none | rule present | stale; no listener |

**Reverse-proxy routes (verified):**

| Vhost | Backend | Boundary | Expected unauth code |
|---|---|---|---|
| `auth.homelab.test` | `authelia:9091` | portal (bypass) | 200 |
| `homelab.test` | static Caddy | Authelia | 302 |
| `test.homelab.test` | static Caddy | Authelia | 302 |
| `git.homelab.test` | `forgejo:3000` | Forgejo native/OIDC | 200 |
| `ci.homelab.test` | `woodpecker-server:8000` | Authelia (except hooks/health) | 302 |
| `registry.homelab.test` | `zot:5000` | Zot own auth | 200 (`/`), 401 (`/v2/`) |
| `netdata.homelab.test` | `netdata:19999` | Authelia | 302 |
| `observe.homelab.test` | `openobserve:5080` | Authelia + OO login | 302 |

**Podman networks:**

| Network | Subnet | Members |
|---|---|---|
| `proxy` | `10.89.0.0/24` | caddy, authelia, forgejo, woodpecker-server, zot, netdata, openobserve, alloy, pgadmin, technitium, open-webui, syncthing |
| `ci` | `10.89.2.0/24` | woodpecker-server, woodpecker-agent |
| `internal` | `10.89.1.0/24` | forgejo |
| `data` | `10.89.3.0/24` | postgres, pgadmin |
*(removed 2026-11-14)*
| `podman` | `10.88.0.0/16` | default (unused by these services) |

### Appendix C: File, directory, and permission map

**Quadlet sources:**

```text
/home/ipsix/.config/containers/systemd/
  alloy.container
  authelia.container
  caddy.container
  forgejo.container
  netdata.container
  openobserve.container
  woodpecker-agent.container
  woodpecker-server.container
  zot.container
  (+ .bak.2026-11-09 / .bak.2026-11-10 backups of some)

/etc/containers/systemd/
  tetragon.container
```

**Data tree (owner, mode where notable):**

```text
/srv/homelab/data/                               ipsix:ipsix   0755
  alloy/config.alloy                             ipsix:ipsix   0600
  alloy/data/                                    ipsix:ipsix   0755
  authelia/config/                               ipsix:ipsix   0755
  authelia/data/                                 ipsix:ipsix   0755
  authelia/secrets/                              ipsix:ipsix   0700
  caddy/Caddyfile                                ipsix:ipsix   0664
  caddy/logs/                                    ipsix:ipsix   0755
  caddy/data/ (CA keys, certs)                   ipsix:ipsix   keys 0600
  forgejo/                                       ipsix:ipsix   0775
  forgejo/{custom,git,indexers}/                 ipsix:ipsix   0700
  forgejo_config/                                ipsix:ipsix   0775
  netdata/{config,lib,cache}/                    100200:100200 (lib/cache)
  openobserve/                                   ipsix:ipsix   0755
  openobserve/openobserve.env                    ipsix:ipsix   0600
  openobserve/.root_password                     ipsix:ipsix   0600
  policy/{pinning.rego,pins.json}                ipsix:ipsix   0664
  signing/                                       ipsix:ipsix   0700
  signing/cosign.key                             ipsix:ipsix   0600
  signing/cosign.password                        ipsix:ipsix   0600
  signing/cosign.pub                             ipsix:ipsix   0644
  technitium/ (dormant)                          ipsix:ipsix   0775
  tetragon/                                      root:root     0755
  tetragon/policies/                             ipsix:ipsix   0755
  tetragon/logs/                                 root:root     0755
  tetragon/optional/                             root:root     0755
  tetragon/run/                                  root:root     0750
  woodpecker/                                    ipsix:ipsix   0775
  woodpecker/*_secret                            ipsix:ipsix   0600
  zot/                                           ipsix:ipsix   0775
  zot/.registry_password                         ipsix:ipsix   0600
  zot/oidc-credentials.json                      ipsix:ipsix   0600
  zot/session-keys.json                          ipsix:ipsix   0600
  zot/config.json                                ipsix:ipsix   0640
  zot/htpasswd                                   ipsix:ipsix   0640
  zot/registry/                                  ipsix:ipsix   0750

/srv/homelab/backups/authelia/db.sqlite3.2026-11-09   one-off recovery artifact
```

**System units and drop-ins:**

```text
/etc/systemd/system/code-server.service           code-server (auxiliary)
/usr/lib/systemd/system/legacy-printer-app.service (vendor, unintended)
/home/ipsix/.config/systemd/user/forgejo.service.d/10-ca-trust.conf
```

### Appendix D: Tetragon policies

Four active policies live in `/srv/homelab/data/tetragon/policies/`; one archived policy lives in `/srv/homelab/data/tetragon/optional/`. The YAML below is reproduced verbatim.

#### D.1 `10-enforce-container-exec.yaml`

```yaml
# Stage 27 — in-kernel prevention for container workloads.
#
# Every action below is an Override, not a notification: Tetragon's BPF program
# rewrites the syscall return value through the kernel error-injection
# framework, so the operation never executes. This is prevention, not
# detection-after-the-fact.
#
# Scope: only processes whose PID namespace is *not* the host's. The host
# itself, Tetragon (which runs with --pid=host) and podman/crun before they
# enter the container namespaces are untouched.
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: "homelab-enforce-container-exec"
  annotations:
    homelab.test/stage: "27"
    homelab.test/owner: "runtime-security"
spec:
  kprobes:
  # --- execute from writable tmpfs inside a container ---------------------
  # Malware dropped over a network or file-write path lands in /tmp,
  # /dev/shm, /var/tmp or /run/shm. Refuse the exec with EACCES.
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
        values:
        - "host_ns"
      matchArgs:
      - index: 0
        operator: "Prefix"
        values:
        - "/tmp/"
        - "/dev/shm/"
        - "/var/tmp/"
        - "/run/shm/"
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
        values:
        - "host_ns"
      matchArgs:
      - index: 1
        operator: "Prefix"
        values:
        - "/tmp/"
        - "/dev/shm/"
        - "/var/tmp/"
        - "/run/shm/"
      matchActions:
      - action: Override
        argError: -13          # -EACCES

  # --- kernel module loading inside a container ---------------------------
  # Containers must never extend the host kernel. No argument filter: any
  # attempt is refused with EPERM.
  - call: "sys_init_module"
    syscall: true
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values:
        - "host_ns"
      matchActions:
      - action: Override
        argError: -1           # -EPERM
  - call: "sys_finit_module"
    syscall: true
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values:
        - "host_ns"
      matchActions:
      - action: Override
        argError: -1           # -EPERM

  # --- eBPF program/map loading inside a container ------------------------
  # A container that can call bpf(2) can hide code in the kernel and blind the
  # very sensors watching it. Refuse with EPERM.
  - call: "sys_bpf"
    syscall: true
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values:
        - "host_ns"
      matchActions:
      - action: Override
        argError: -1           # -EPERM
```

#### D.2 `15-enforce-container-kernel-apis.yaml`

```yaml
# Stage 27 — in-kernel denial of container kernel/host attack surfaces.
#
# These are kprobe Overrides: the kernel returns the configured errno to the
# caller before the syscall body runs. Every selector excludes the host PID
# namespace, so the host and Tetragon itself (--pid=host) are unaffected.
#
# Scope is deliberately narrow. Each syscall below grants a container power
# over the kernel or over another process that no workload in this homelab
# needs, and none of them is used during normal container startup.
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: "homelab-enforce-container-kernel-apis"
  annotations:
    homelab.test/stage: "27"
    homelab.test/owner: "runtime-security"
spec:
  kprobes:
  # Debugger / process injection.
  - call: "sys_ptrace"
    syscall: true
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values: ["host_ns"]
      matchActions:
      - action: Override
        argError: -1           # -EPERM

  # Replace the running kernel.
  - call: "sys_kexec_load"
    syscall: true
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values: ["host_ns"]
      matchActions:
      - action: Override
        argError: -1           # -EPERM

  # Reboot the host.
  - call: "sys_reboot"
    syscall: true
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values: ["host_ns"]
      matchActions:
      - action: Override
        argError: -1           # -EPERM

  # Performance counters: side channel and extra kernel attack surface.
  - call: "sys_perf_event_open"
    syscall: true
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values: ["host_ns"]
      matchActions:
      - action: Override
        argError: -1           # -EPERM

  # open_by_handle_at: the classic file-handle container escape.
  - call: "sys_open_by_handle_at"
    syscall: true
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values: ["host_ns"]
      matchActions:
      - action: Override
        argError: -1           # -EPERM

  # Swap on the host.
  - call: "sys_swapon"
    syscall: true
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values: ["host_ns"]
      matchActions:
      - action: Override
        argError: -1           # -EPERM

  # Kernel keyring: persistence and credential material outside the container.
  - call: "sys_add_key"
    syscall: true
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values: ["host_ns"]
      matchActions:
      - action: Override
        argError: -1           # -EPERM
  - call: "sys_keyctl"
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

#### D.3 `20-enforce-host-integrity.yaml` (LSM)

```yaml
# Stage 27 — in-kernel denial of host-integrity tampering.
#
# These are LSM-hook Overrides. Unlike kprobe Override, security_* hooks are
# not in the kernel error-injection list, so Tetragon implements this with an
# fmodify_return BPF program attached through BPF LSM. Kernel 7.0.x lists
# `bpf` in /sys/kernel/security/lsm by default, so no GRUB change is needed.
#
# A denied write returns -EACCES to the caller; the file is never modified.
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: "homelab-enforce-host-integrity"
  annotations:
    homelab.test/stage: "27"
    homelab.test/owner: "runtime-security"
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
    # uevent_helper: the classic 2009 container/host escape helper.
    - matchArgs:
      - index: 0
        operator: "Equal"
        values:
        - "/proc/sys/kernel/core_pattern"
        - "/proc/sys/kernel/modprobe"
        - "/sys/kernel/uevent_helper"
      - index: 1
        operator: "Mask"
        values:
        - "2"                  # MAY_WRITE
      matchActions:
      - action: Override
        argError: -13          # -EACCES
    # cgroup v1 release_agent: write a path, then let the kernel execute it as
    # root on cgroup teardown. Block any file ending in release_agent.
    - matchArgs:
      - index: 0
        operator: "Postfix"
        values:
        - "release_agent"
      - index: 1
        operator: "Mask"
        values:
        - "2"                  # MAY_WRITE
      matchActions:
      - action: Override
        argError: -13          # -EACCES
```

#### D.4 `30-monitor-homelab.yaml`

```yaml
# Stage 27 — audit trail for the files that define this homelab.
#
# Monitor-only (Post): every matching open is exported as a PROCESS_KPROBE
# event and shipped to OpenObserve. No action is taken, so a legitimate
# operator edit is recorded rather than blocked. Enforcement for the dangerous
# host paths lives in 20-enforce-host-integrity.yaml.
#
# kprobe on security_file_open rather than an LSM hook: this works without BPF
# LSM, fires once per open (not per read/write), and reports the resolved
# kernel path, which is what we want to audit.
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: "homelab-monitor-sensitive-access"
  annotations:
    homelab.test/stage: "27"
    homelab.test/owner: "runtime-security"
spec:
  kprobes:
  - call: "security_file_open"
    syscall: false
    args:
    - index: 0
      type: "file"
      label: "file"
    selectors:
    # Control-plane configuration: Quadlets, Caddy, Authelia, Tetragon, the
    # pinning policy and the signing key material.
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
    # Individual high-value secrets.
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

#### D.5 `optional/16-enforce-container-namespace-apis.yaml` (archived, NOT loaded)

```yaml
# Stage 27 — container namespace/mount escape surfaces. ARCHIVED, NOT LOADED.
#
# Tested on 2026-11-11 with Tetragon v1.8.0 / crun on kernel 7.0.14. A
# container-PID-namespace Override on any of these three syscalls prevents
# crun from starting *any* container:
#
#   setns    crun: cannot setns ...netns...: Operation not permitted
#   mount    crun: set propagation for `/`: Operation not permitted
#   unshare  crun: unshare (CLONE_NEWCGROUP): Operation not permitted
#
# The OCI runtime performs these calls after it has entered the container's
# PID namespace, so `Pid NotIn host_ns` cannot separate the runtime from the
# workload. They are therefore runtime prerequisites, not workload attack
# surface, and are not enforceable at this hook. The safe subset of kernel
# APIs (ptrace, kexec_load, reboot, perf_event_open, open_by_handle_at,
# swapon, add_key, keyctl) lives in 15-enforce-container-kernel-apis.yaml.
#
# Kept for reference and for re-testing on a future runtime/kernel.
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: "homelab-enforce-container-namespace-apis"
  annotations:
    homelab.test/stage: "27"
    homelab.test/owner: "runtime-security"
    homelab.test/status: "archived-runtime-required"
spec:
  kprobes:
  - call: "sys_mount"
    syscall: true
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values: ["host_ns"]
      matchActions:
      - action: Override
        argError: -1           # -EPERM
  - call: "sys_unshare"
    syscall: true
    selectors:
    - matchNamespaces:
      - namespace: Pid
        operator: NotIn
        values: ["host_ns"]
      matchActions:
      - action: Override
        argError: -1           # -EPERM
  - call: "sys_setns"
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

---

*End of document.*
