# Homelab Infrastructure Inventory

**Verified:** 2026-11-14 04:05–04:30 UTC after a full reboot (kernel `7.0.0-43-generic`). The 2026-11-12 read-only audit remains the baseline for host, SMART, and security findings that did not change.
**Scope:** the current observed state only. Historical, superseded, assumed, and unknown items are labelled and never presented as current.
**Companions:** [`HOME-SERVER-PLAYBOOK.md`](HOME-SERVER-PLAYBOOK.md) explains how everything works and how to rebuild it; [`CHANGELOG.md`](CHANGELOG.md) records how it got here.
**Update rule:** refresh this file whenever a change alters current state, in the same task as the change; see [playbook §1.4](HOME-SERVER-PLAYBOOK.md#14-documentation-is-part-of-the-task) and [Chapter 24](HOME-SERVER-PLAYBOOK.md#24-living-documentation-and-change-control).
**Reproduce this snapshot:** run the read-only script in [Appendix A of the playbook](HOME-SERVER-PLAYBOOK.md#appendix-a-read-only-verification-script).

> Secrets are never reproduced here. Only the **existence**, **path**, and **file mode** of secret material is recorded. Values, hashes, private keys, and credentials are omitted or written as `<REDACTED>`.

---

## 1. Host

| Item | Value | Status |
|---|---|---|
| Hostname | `homelab` | verified |
| Hardware vendor / model | TOSHIBA / Satellite P750 (laptop) | verified |
| Hardware SKU | `PSAY3A-02T001` | verified |
| Firmware | BIOS `2.40`, dated 2011-12-15 (age ≈14y 11m) | verified |
| CPU | Intel Core i7-2630QM @ 2.00 GHz, 1 socket, 4 cores, 8 threads | verified |
| Memory | 15 GiB total; 1.6 GiB used, 13 GiB available at audit | verified |
| Swap | 19 GiB total; 0 B used | verified |
| Disk | `ST500LM021-1KJ152`, 465.8 GB 2.5″ HDD, `/dev/sda` | verified |
| Root filesystem | `/dev/sda2`, ext4, 458 G total, 51 G used, 384 G free (12%) | verified |
| Partitioning | `sda1` 1 M (BIOS boot), `sda2` 465.8 G ext4 `/` (no separate `/boot`) | verified |
| Optical | `sr0`, 1024 M (unused) | verified |
| OS | Ubuntu 26.04.1 LTS, x86-64 | verified |
| Kernel (running) | `7.0.0-43-generic` | verified |
| Kernels installed | `7.0.0-42-generic`, `7.0.0-43-generic` (each with image + 67 M initramfs) | verified |
| Boot symlinks | `/boot/vmlinuz → vmlinuz-7.0.0-43-generic`, `/boot/initrd.img → initrd.img-7.0.0-43-generic` | verified |
| LSM stack | `lockdown,capability,landlock,yama,apparmor,bpf,ima,evm` (`bpf` present) | verified |
| Primary user | `ipsix`, uid/gid 1000 | verified |
| Time zone | `Africa/Accra` (GMT, UTC+0) | verified |
| Uptime at audit | 9 min (host had just rebooted) | verified |

**CPU/RAM note:** the previous inventory listed these as "historical, reverify". They are now verified from `lscpu`/`free`.

---

## 2. Networking

| Interface | Address | Role | Status |
|---|---|---|---|
| `lo` | `127.0.0.1/8`, `::1/128` | Loopback | up |
| `enp2s0` | `192.168.1.102/24` (DHCP lease) | Primary LAN | up, **100 Mb/s** |
| `wlp3s0` | none | Wi-Fi, unused | down / not configured |
| `tailscale0` | `100.117.235.97/32` | Tailscale overlay | up |
| `ci` bridge | `10.89.2.1/24` | Podman network | up |
| `internal` bridge | `10.89.1.1/24` | Podman network | up |
| `podman` bridge | `10.88.0.1/16` | Podman default | up |
| `proxy` bridge | `10.89.0.1/24` | Podman network | up |
| `data` bridge | `10.89.3.1/24` | Podman network | up |

- Gateway: `192.168.1.1`.
- DNS: `systemd-resolved` stub on `127.0.0.53:53` and `127.0.0.54:53`; upstreams `1.1.1.3`, `1.0.0.3` (netplan disables DHCP-provided DNS).
- The `enp2s0` link negotiates **100 Mb/s**, not 1 Gb/s — a cable/port limitation, not a driver fault. The installed cable is a two-pair lead.
- `enp2s0` MAC: `b8:70:f4:59:95:5a`.

**Tailscale peers (verified):**

| Node | Tailscale IP | OS | State |
|---|---|---|---|
| `homelab` | `100.117.235.97` | linux | online |
| `ipsix` | `100.92.132.33` | android | offline, last seen 47 d ago |
| `silk-dome` | `100.82.215.53` | linux | offline, last seen 3 h ago |

**Name resolution:** `*.homelab.test` is served by the local Technitium zone through split DNS; the legacy `/etc/hosts` blocks have been removed. See §10.

---

## 3. Container runtime

| Component | Value |
|---|---|
| Podman | `5.7.0+ds2-3build1` |
| Rootless | yes (`true`) |
| Storage driver | `overlay` |
| OCI runtime | `crun 1.21-1ubuntu3` |
| Rootless user | `ipsix` |
| User lingering | enabled (`Linger=yes`) |
| Rootless Quadlet source | `/home/ipsix/.config/containers/systemd/` |
| Rootful Quadlet source | `/etc/containers/systemd/` |
| Persistent data root | `/srv/homelab/data/` |
| Named Podman volumes | **none** — all state is bind-mounted |
| `podman.socket` (system) | disabled (rootless socket is used) |

Supporting packages: `uidmap 1:4.17.4-2ubuntu3`, `slirp4netns 1.3.3-1`.

---

## 4. Containers

Thirteen rootless containers run under `ipsix`; one rootful container runs as a deliberate security exception. All fourteen are `Up`. AnythingLLM and pgvector were removed 2026-11-14; Open WebUI and Syncthing were removed 2026-12-02.

| Container | Image (pin) | Networks | Host exposure | State |
|---|---|---|---|---|
| `caddy` | `docker.io/library/caddy:2.11.9` | `proxy` | `0.0.0.0:80`, `0.0.0.0:443` | Up, **healthy** |
| `authelia` | `docker.io/authelia/authelia:4.39.28` | `proxy` | `127.0.0.1:9091` | Up, **healthy** |
| `forgejo` | `codeberg.org/forgejo/forgejo:17.0.2-rootless` | `proxy`, `internal` | `192.168.1.102:2222` (SSH) | Up, **healthy** |
| `woodpecker-server` | `docker.io/woodpeckerci/woodpecker-server:v3.21.0` | `ci`, `proxy` | none published | Up |
| `woodpecker-agent` | `docker.io/woodpeckerci/woodpecker-agent:v3.21.0` | `ci` | none published | Up |
| `zot` | `ghcr.io/project-zot/zot:v2.1.23` | `proxy` | none published | Up |
| `netdata` | `docker.io/netdata/netdata:v2.13.0` | `proxy` | none published | Up, **healthy** |
| `openobserve` | `public.ecr.aws/zinclabs/openobserve:v1.2.0` | `proxy` | none published | Up |
| `alloy` | `docker.io/grafana/alloy:v1.22.0` | `proxy` | none published | Up |
| `pgadmin` | `docker.io/dpage/pgadmin4:9.19.0` | `proxy`, `data` | none published (behind Caddy) | Up |
| `postgres` | `docker.io/library/postgres:18.7-trixie` | `data` | none published | Up, **healthy** |
| `technitium` | `docker.io/technitium/dns-server:15.6.2` | `proxy` | `192.168.1.102:53` (tcp+udp), `127.0.0.1:5380` | Up, **healthy** |
| `rustfs` | `docker.io/rustfs/rustfs:1.0.7` | `proxy` | none published (`rustfs.homelab.test`, `s3.homelab.test` via Caddy) | Up, **healthy** |
| `tetragon` | `quay.io/cilium/tetragon:v1.8.0` | `none` | none (unix socket only) | Up (**rootful**) |

Notable container settings (from the Quadlets):

- `forgejo` and `woodpecker-server` use `UserNS=keep-id:uid=1000,gid=1000`; `zot` uses `UserNS=keep-id:uid=65532,gid=65532` with `User=65532:65532`.
- `netdata` uses `PodmanArgs=--pid=host --cgroupns=host` and read-only `/proc`, `/sys`, `/` mounts.
- `tetragon` uses `PodmanArgs=--privileged --pid=host --cgroupns=host` and `Network=none`.
- `openobserve` takes credentials via `EnvironmentFile=/srv/homelab/data/openobserve/openobserve.env` (mode `0600`), not `Environment=`.
- `alloy` exposes its own admin UI only on `127.0.0.1:12345` inside the container.
- `postgres` uses `UserNS=keep-id:uid=999,gid=999` and stores state in `/srv/homelab/data/postgres/data`; no host port is published.
- `pgadmin` uses `UserNS=keep-id:uid=5050,gid=5050` and is pre-registered with the `postgres` server via `servers.json`.
- `technitium` publishes `53` on `192.168.1.102` (tcp+udp) and `5380` on loopback; config lives in `/srv/homelab/data/technitium/dns`.
**Knowledge services removed 2026-12-02.** `open-webui` and `syncthing` are gone, with their quadlets, images, data directories, vhosts, DNS records and UFW rules. The temporary knowledge-base stack on `silk-dome` was also removed: no AnythingLLM, Ollama, or local LLM models remain. See playbook Chapter 25.

**Historical leftovers (not part of the architecture):** four stopped containers using floating Authelia `latest` images — `focused_vaughan`, `recursing_joliot`, `eloquent_lumiere`, `zen_carson`. They exited weeks before the audit and publish nothing.

**Forgejo repositories:** `BM6/ci-smoke`, `BM6/Bumba`, `BM6/supply-chain-demo`, plus private `BM6/learn-go` and `BM6/learn-rust` (created 2026-12-01, default branch `main`). Both learning repos push-mirror to private GitHub repos `PrinceAsiedu/learn-go` and `PrinceAsiedu/learn-rust` on every commit, verified 2026-12-01. Both are activated in Woodpecker and running `.woodpecker.yml` (Go fmt/vet/test; Rust fmt/clippy/test); pipeline #1 is green on each, with build steps skipped until a module manifest exists. The fine-grained PAT is stored encrypted in Forgejo's database and is not recorded on this host or in this document.

---

## 5. Podman networks

| Network | Subnet | Members |
|---|---|---|
| `proxy` | `10.89.0.0/24` | caddy, authelia, forgejo, woodpecker-server, zot, netdata, openobserve, alloy, pgadmin, technitium |
| `internal` | `10.89.1.0/24` | forgejo |
| `ci` | `10.89.2.0/24` | woodpecker-server, woodpecker-agent |
| `data` | `10.89.3.0/24` | postgres, pgadmin |
*(removed 2026-11-14 with AnythingLLM and pgvector)*
| `podman` | `10.88.0.0/16` | default; unused by these services |

Service-to-service traffic uses container names on these networks; no subnet is hard-coded in configuration.

---

## 6. Reverse proxy routes

TLS is the Caddy **internal CA**. Expected unauthenticated response codes are the contract for the access boundary.

| Vhost | Backend | Auth boundary | Unauth code (verified) |
|---|---|---|---|
| `auth.homelab.test` | `authelia:9091` | Authelia portal (bypass) | **200** |
| `homelab.test` | static Caddy response | Authelia forward-auth | 302 → `auth.homelab.test` |
| `test.homelab.test` | static Caddy response | Authelia forward-auth | 302 → `auth.homelab.test` |
| `git.homelab.test` | `forgejo:3000` | Forgejo native login / OIDC | **200** |
| `ci.homelab.test` | `woodpecker-server:8000` | Authelia, **except** webhook/health paths | 302 → `auth.homelab.test` |
| `registry.homelab.test` | `zot:5000` | Zot own `401` / htpasswd / OIDC | **200** (`/`), **401** (`/v2/`) |
| `netdata.homelab.test` | `netdata:19999` | Authelia forward-auth | 302 → `auth.homelab.test` |
| `observe.homelab.test` | `openobserve:5080` | Authelia forward-auth **plus** OpenObserve login | 302 → `auth.homelab.test` |
| `db.homelab.test` | `pgadmin:80` | Authelia forward-auth **plus** pgAdmin login | 302 → `auth.homelab.test` |
| `dns.homelab.test` | `technitium:5380` | Authelia forward-auth **plus** Technitium login | 302 → `auth.homelab.test` |
| `rustfs.homelab.test` | `rustfs:9001` on `/rustfs/console*`, `rustfs:9000` elsewhere | Authelia for console only; S3/STS uses SigV4 | 302 (console), 403 (S3 root), 200 (`/health`) |
| `s3.homelab.test` | `rustfs:9000` | SigV4, no forward-auth | 403 (S3 root), 200 (`/health`) |

Open the console explicitly at `https://rustfs.homelab.test/rustfs/console/`. There is no bare-root redirect: `rustfs.homelab.test/` and `s3.homelab.test/` are S3/STS endpoints and return `403` without SigV4. `POST /` is the console's signed STS `AssumeRole` login and reaches RustFS directly. Console login fields: **Account** = `RUSTFS_ACCESS_KEY`, **Key** = `RUSTFS_SECRET_KEY` from `/srv/homelab/data/rustfs/rustfs.env` (`0600`, never printed). A signed `AssumeRole` through both hostnames succeeds with those values.

*(removed: `llm.homelab.test` with AnythingLLM 2026-11-14; `chat.homelab.test` and `sync.homelab.test` with Open WebUI and Syncthing 2026-12-02)*

`homelab.homelab.test` does **not** resolve (canonical name is `homelab.test`). `registry.homelab.test/v2/` returning `401` unauthenticated is the intended OCI behaviour, not a fault.

---

## 7. Host listeners and firewall

**Host listeners (verified with `ss -lntup`):**

| Port | Proto | Bind | Owner | UFW | Notes |
|---|---|---|---|---|---|
| 22 | TCP | `0.0.0.0`, `[::]` | `sshd` | LAN | key-only |
| 80 | TCP | `*` | Caddy (`rootlessport`) | LAN | HTTP |
| 443 | TCP | `*` | Caddy (`rootlessport`) | LAN | TLS |
| 53 | UDP/TCP | `127.0.0.53`, `127.0.0.54`, `192.168.1.102` | `systemd-resolved` (loopback), `technitium` (LAN) | LAN | live; Technitium authoritative |
| 8000 | TCP | `0.0.0.0`, `[::]` | `legacy-printer-app` | LAN | unintended |
| 8445 | TCP | `192.168.1.102` | `code-server` | LAN | **no authentication** |
| 5380 | TCP | `127.0.0.1` | Technitium (`rootlessport`) | loopback only | behind Caddy at `dns.homelab.test` |
*(removed and closed: `3001` with AnythingLLM 2026-11-14; `8080`, `8384`, `22000`, `21027` with Open WebUI and Syncthing 2026-12-02)*
| 9091 | TCP | `127.0.0.1` | Authelia (`rootlessport`) | loopback only | behind Caddy |
| 41641 | UDP | `0.0.0.0`, `[::]` | `tailscaled` | — | Tailscale |
| 34880 | TCP | `100.117.235.97%tailscale0` | `tailscaled` | — | Tailscale |
| 323 | UDP | `127.0.0.1`, `[::1]` | `chronyd` | — | NTP |
| 68 | UDP | `192.168.1.102%enp2s0` | `systemd-networkd` | — | DHCP client |
| 2222 | TCP | `192.168.1.102` | Forgejo SSH (`rootlessport`) | LAN only | `ssh://git@git.homelab.test:2222` |
| 8443 | TCP | — | none | rule present | **stale**, no listener |

**UFW (`Status: active`, logging on/low):**

```text
Default: deny (incoming), allow (outgoing), deny (routed)
[ 1] 22/tcp                ALLOW IN  192.168.1.0/24
[ 2] 80/tcp                ALLOW IN  192.168.1.0/24
[ 3] 443/tcp               ALLOW IN  192.168.1.0/24
[ 4] 192.168.1.102 53/udp  ALLOW IN  192.168.1.0/24
[ 5] 192.168.1.102 53/tcp  ALLOW IN  192.168.1.0/24
[ 6] 8443/tcp              ALLOW IN  192.168.1.0/24
[ 7] 8445/tcp              ALLOW IN  192.168.1.0/24
[ 8] 2222/tcp              ALLOW IN  192.168.1.0/24   # Forgejo SSH for local LAN
[ 9] 8000/tcp              ALLOW IN  192.168.1.0/24
*(rules 10-14 removed 2026-12-02 with Open WebUI and Syncthing; 3001 was removed 2026-11-14)*
```

Rule 6 has no matching listener. Rules 4–5 are live (Technitium on `192.168.1.102:53`) and rule 8 is live (Forgejo SSH on `2222`). Stale/dormant rules are documented rather than assumed useful.

**SSH (`openssh-server 1:10.2p1-2ubuntu3.8`):**

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
X11Forwarding yes          # enabled
AllowTcpForwarding yes     # enabled
```

Passwordless sudo: `/etc/sudoers` grants `ipsix ALL=(ALL:ALL) NOPASSWD:ALL`.

---

## 8. Systemd units

**Rootless user units (generated from Quadlets; all active):**

```text
alloy.service            authelia.service         caddy.service
forgejo.service          netdata.service          openobserve.service
pgadmin.service          postgres.service         technitium.service
woodpecker-agent.service woodpecker-server.service zot.service
```

Also active under the user manager but not service units of interest: `dbus.service`, `pipewire.service`, `pipewire-pulse.service`, `wireplumber.service`. `podman-user-wait-network-online.service` exited successfully; `podman.service` is inactive (rootless).

**Rootful units:**

```text
tetragon.service                     active (rootful Quadlet)
/etc/systemd/system/code-server.service     enabled, active (auxiliary)
/usr/lib/systemd/system/legacy-printer-app.service  enabled, active (vendor)
```

**Host services:** `podman.socket` disabled, `tailscaled` enabled, `systemd-resolved` enabled, `ufw` enabled, `ssh` enabled.

**Drop-ins:**

```text
/home/ipsix/.config/systemd/user/forgejo.service.d/10-ca-trust.conf
```

**Failed units:** **0** (both `systemctl --failed` and `systemctl --user --failed` are empty).

**Guard scripts:**

```text
/home/ipsix/bin/check-boot.sh    pre-reboot kernel/initramfs integrity
/home/ipsix/bin/check-pins.sh    image-pinning gate over both Quadlet dirs
```

**Latest guard results (verified):**

```text
check-pins.sh rootless : 45 tests, 45 passed, 0 warnings, 0 failures
check-pins.sh rootful  :  5 tests,  5 passed, 0 warnings, 0 failures
check-boot.sh          : PASS: 0 warning(s). Safe to reboot.
dpkg --audit           : clean (rc=0)
installed packages     : 1309
```

---

## 9. Runtime security (Tetragon)

`tetragon` runs rootful (`quay.io/cilium/tetragon:v1.8.0`) with `--privileged --pid=host --cgroupns=host`, `Network=none`.

**Loaded TracingPolicies (verified via `tetra tracingpolicy list`):**

| ID | Name | Sensor | Mode | Enforcement |
|---|---|---|---|---|
| 2 | `homelab-enforce-container-exec` | `generic_kprobe` | enforce | exec from `/tmp`, `/dev/shm`, `/var/tmp`, `/run/shm` in a container → `EACCES`; `init_module`, `finit_module`, `bpf(2)` → `EPERM` |
| 3 | `homelab-enforce-container-kernel-apis` | `generic_kprobe` | enforce | container `ptrace`, `kexec_load`, `reboot`, `perf_event_open`, `open_by_handle_at`, `swapon`, `add_key`, `keyctl` → `EPERM` |
| 4 | `homelab-enforce-host-integrity` | `generic_lsm` | enforce | LSM `file_permission` denies writes to `core_pattern`, `modprobe`, `uevent_helper`, `*release_agent` → `EACCES` |
| 5 | `homelab-monitor-sensitive-access` | `generic_kprobe` | monitor_only | records opens of control-plane config and high-value secret files |

**Archived (not loaded):** `/srv/homelab/data/tetragon/optional/16-enforce-container-namespace-apis.yaml` — tested and rejected because overriding `mount`/`unshare`/`setns` prevents crun from starting any container.

**Policy and log paths:**

```text
/srv/homelab/data/tetragon/policies/   root:root   0755   4 active policies
/srv/homelab/data/tetragon/optional/   root:root   0755   1 archived policy
/srv/homelab/data/tetragon/logs/       root:root   0755   tetragon.log (Alloy input)
/srv/homelab/data/tetragon/run/        root:root   0750   gRPC unix socket
```

The full policy YAML is reproduced in [Appendix D of the playbook](HOME-SERVER-PLAYBOOK.md#appendix-d-tetragon-policies).

---

## 10. DNS

**Local DNS is deployed (2026-11-12).**

- `technitium` container (`docker.io/technitium/dns-server:15.6.2`) listens on `192.168.1.102:53` (UDP+TCP) and `127.0.0.1:5380` (web console).
- `systemd-resolved` still answers on `127.0.0.53`/`127.0.0.54` for the host; split DNS routes `*.homelab.test` to Technitium and everything else to `1.1.1.3`/`1.0.0.3`.
- Authoritative zone `homelab.test` (Primary) contains A records for `homelab.test`, `auth`, `git`, `test`, `ci`, `registry`, `netdata`, `observe`, `db`, `dns`, `chat`, `llm`, and `sync`, all pointing at `192.168.1.102`.
- Forwarders: `1.1.1.3`, `1.0.0.3` (UDP, concurrent). Local DNSSEC validation is disabled; the forwarders validate upstream.
- The UFW port-53 rules for `192.168.1.102` are **live**.
- Admin console: `dns.homelab.test` (Caddy, Authelia forward-auth, then Technitium login). Loopback break-glass: `http://127.0.0.1:5380`.
- The legacy `/etc/hosts` block for `*.homelab.test` has been removed from the host and from the workstation `silk-dome` (2026-11-14). Both use split DNS; the router advertises `192.168.1.102` as the primary DHCP DNS for other LAN clients.
- All thirteen `*.homelab.test` names answer over UDP and TCP from `192.168.1.102`; external names forward correctly. A public secondary DHCP DNS would let clients bypass Technitium and fail local names.
- Old Technitium data from 2026-09-28 was backed up to `/srv/homelab/backups/technitium/technitium-data-2026-11-12.tar.gz`.

---

## 11. Persistent state and permissions

All state is bind-mounted from `/srv/homelab/data/` (owner `ipsix:ipsix`, mode `0755`). No named volumes exist.

**Secrets and sensitive files (paths and modes only — no values):**

| Path | Owner:group | Mode |
|---|---|---|
| `/srv/homelab/data/authelia/secrets/jwt_secret` | ipsix:ipsix | 0600 |
| `/srv/homelab/data/authelia/secrets/session_secret` | ipsix:ipsix | 0600 |
| `/srv/homelab/data/authelia/secrets/oidc_hmac_secret` | ipsix:ipsix | 0600 |
| `/srv/homelab/data/signing/cosign.key` | ipsix:ipsix | 0600 |
| `/srv/homelab/data/signing/cosign.password` | ipsix:ipsix | 0600 |
| `/srv/homelab/data/signing/cosign.pub` | ipsix:ipsix | 0644 (public) |
| `/srv/homelab/data/woodpecker/agent_secret` | ipsix:ipsix | 0600 |
| `/srv/homelab/data/woodpecker/grpc_secret` | ipsix:ipsix | 0600 |
| `/srv/homelab/data/woodpecker/forgejo_client_secret` | ipsix:ipsix | 0600 |
| `/srv/homelab/data/zot/.registry_password` | ipsix:ipsix | 0600 |
| `/srv/homelab/data/zot/oidc-credentials.json` | ipsix:ipsix | 0600 |
| `/srv/homelab/data/zot/session-keys.json` | ipsix:ipsix | 0600 |
| `/srv/homelab/data/zot/htpasswd` | ipsix:ipsix | 0640 |
| `/srv/homelab/data/zot/config.json` | ipsix:ipsix | 0640 |
| `/srv/homelab/data/openobserve/openobserve.env` | ipsix:ipsix | 0600 |
| `/srv/homelab/data/openobserve/.root_password` | ipsix:ipsix | 0600 |
| `/srv/homelab/data/alloy/config.alloy` | ipsix:ipsix | 0600 (contains an auth header) |
| `/srv/homelab/data/netdata/lib/netdata.api.key` | 100200:100200 | 0600 |
| `/srv/homelab/data/postgres/secrets/postgres.env` | ipsix:ipsix | 0600 |
| `/srv/homelab/data/pgadmin/secrets/pgadmin.env` | ipsix:ipsix | 0600 |
| `/srv/homelab/data/pgadmin/servers.json` | ipsix:ipsix | 0600 (contains DB password) |
| `/srv/homelab/data/technitium/secrets/admin_password` | ipsix:ipsix | 0600 |
| `/srv/homelab/data/rustfs/rustfs.env` | ipsix:ipsix | 0600 (S3 access/secret keys; values never printed) |
| Caddy CA private keys (`caddy/pki/authorities/local/*.key`) | ipsix:ipsix | 0600 |
| Caddy per-vhost cert keys (`caddy/data/.../certificates/local/*/*.key`) | ipsix:ipsix | 0600 |

**Sensitive directories:**

```text
/srv/homelab/data/authelia/secrets/      ipsix:ipsix   0700
/srv/homelab/data/signing/               ipsix:ipsix   0700
/srv/homelab/data/forgejo/{custom,git,indexers}/   ipsix:ipsix   0700
/srv/homelab/data/zot/registry/          ipsix:ipsix   0750
/srv/homelab/data/tetragon/run/          root:root     0750
```

**Service data trees:**

| Path | Purpose |
|---|---|
| `/srv/homelab/data/caddy/{Caddyfile,data,config,logs}` | Routing/TLS config, CA + certs, runtime config, access logs |
| `/srv/homelab/data/authelia/{config,data,secrets}` | Config, SQLite session/OIDC DB, secrets |
| `/srv/homelab/data/forgejo/` | Repositories, users, packages, LFS, CA trust file |
| `/srv/homelab/data/forgejo_config/` | Forgejo `app.ini` |
| `/srv/homelab/data/woodpecker/{server,agent}` | Server SQLite/state, agent state |
| `/srv/homelab/data/zot/` | Registry blobs, config, htpasswd, OIDC/session keys |
| `/srv/homelab/data/netdata/{config,lib,cache}` | Config; `lib`/`cache` owned `100200:100200` |
| `/srv/homelab/data/openobserve/` | Parquet/WAL store, env file |
| `/srv/homelab/data/alloy/{config.alloy,data}` | Shipper config and read-position state |
| `/srv/homelab/data/policy/{pinning.rego,pins.json}` | Host copy of the CI pinning gate |
| `/srv/homelab/data/signing/` | cosign key material |
| `/srv/homelab/data/tetragon/` | Policies, logs, socket, archive |
| `/srv/homelab/data/postgres/` | PostgreSQL data + secrets |
| `/srv/homelab/data/pgadmin/` | pgAdmin state + servers.json + secrets |
| `/srv/homelab/data/technitium/dns/` | Technitium zones, settings, cache, logs |
| `/srv/homelab/data/technitium/secrets/` | Technitium admin password |

**Quadlet sources (with historical `.bak` copies):**

```text
/home/ipsix/.config/containers/systemd/
  alloy.container            authelia.container          caddy.container
  forgejo.container          netdata.container           openobserve.container
  woodpecker-agent.container woodpecker-server.container zot.container
  pgadmin.container          postgres.container          technitium.container
  *.container.bak.2026-11-09 / .bak.2026-11-10   (superseded copies, kept)
/etc/containers/systemd/
  tetragon.container
```

`Caddyfile` also has `.bak.2026-11-09` and `.bak.2026-11-10` copies under `/srv/homelab/data/caddy/`.

---

## 12. Backups

**No automated backup exists.** Verified:

```text
systemd timers     : none related to backup (stock Ubuntu timers only)
cron (user/root)   : no backup job
off-host destination: not configured
```

The backup artifacts on the host are two manual copies plus empty target directories for the new services:

```text
/srv/homelab/backups/authelia/db.sqlite3.2026-11-09
/srv/homelab/backups/technitium/technitium-data-2026-11-12.tar.gz
```

The Authelia copy exists because the original Authelia database was encrypted with a lost key and had to be replaced. Treat the environment as **not backed up**. Backup strategy, restore procedure, and disaster scenarios are in [Chapter 19 of the playbook](HOME-SERVER-PLAYBOOK.md#19-backup-restore-and-disaster-recovery).

---

## 13. Disk health (SMART)

`/dev/sda` reports **SMART overall-health PASSED**, but several raw attributes are marginal and one attribute (`Airflow_Temperature_Cel`) is flagged `In_the_past`.

| ID | Attribute | Norm (Worst/Thresh) | Raw | Reading |
|---|---|---|---|---|
| 5 | Reallocated_Sector_Ct | 100 / 100 / 036 | 0 | No sectors remapped yet |
| 9 | Power_On_Hours | 072 / 072 / 000 | 24940 | ≈2.85 years of runtime |
| 187 | Reported_Uncorrect | 059 / 059 / 000 | 41 | 41 uncorrectable errors seen |
| 190 | Airflow_Temperature_Cel | 059 / 028 / 045 | 41–42 °C | **Flagged In_the_past** (max 42 vs 45) |
| 193 | Load_Cycle_Count | **001** / 001 / 000 | **763318** | Extreme head-load cycling |
| 194 | Temperature_Celsius | 041 / 072 / 000 | 41 °C | Warm, within range |
| 196 | Reallocated_Event_Count | 075 / 075 / 030 | **22485** | ≈22,485 remap events (counter climbing) |
| 197 | Current_Pending_Sector | 100 / 100 / 000 | 0 | None pending right now |
| 199 | UDMA_CRC_Error_Count | 200 / 198 / 000 | **1058** | 1,058 interface CRC errors |

Other values of note: `Start_Stop_Count` 5101, `Power_Cycle_Count` 3934, `G-Sense_Error_Rate` 250, `Command_Timeout` raw `103080787995`, `Raw_Read_Error_Rate` `10734376`, `Seek_Error_Rate` `13394230576`.

**Interpretation:** the drive is on borrowed time. `Load_Cycle_Count` and `Reallocated_Event_Count` are the loudest warnings; `UDMA_CRC_Error_Count` also points at the SATA cable. This is the highest-priority risk and the direct motivation for backups. See [Chapter 20.6 of the playbook](HOME-SERVER-PLAYBOOK.md#206-disk-health--the-most-urgent-risk).

---

## 14. Host services outside Podman

Two services run directly on the host, outside Caddy/Authelia:

| Service | Version | Package source | Bind | Auth | Unit |
|---|---|---|---|---|---|
| `code-server` | 1.145.3 | `absent` from dpkg | `192.168.1.102:8445` | **none** (`--without-connection-token`) | `/etc/systemd/system/code-server.service` (enabled) |
| `legacy-printer-app` | `1.0~b2-0ubuntu8` | apt (pulled in during CUPS removal) | `0.0.0.0:8000`, `[::]:8000` | its own minimal web auth | vendor unit (enabled) |

A third, `ollama` (`0.31.1`, `*:11434`, models `glm4:latest` and `qwen2.5-coder:3b`), was **removed completely on 2026-11-14**: unit, binary, user, group, `~/.ollama`, and 6.9 GiB under `/usr/share/ollama`. Port 11434 is closed. It had been the accidental target of Open WebUI's persisted `host.docker.internal:11434` default.

`code-server` is the single largest exposure: a full IDE as `ipsix` with no authentication, reachable from the LAN. See [Chapter 17 of the playbook](HOME-SERVER-PLAYBOOK.md#17-auxiliary-and-undocumented-host-services).

---

## 15. Package and version baseline

- Total installed packages: **1309**. `dpkg --audit` clean.
- Key packages:

```text
podman            5.7.0+ds2-3build1
crun              1.21-1ubuntu3
uidmap            1:4.17.4-2ubuntu3
slirp4netns       1.3.3-1
ufw               0.36.2-9build1
openssh-server    1:10.2p1-2ubuntu3.8
smartmontools     7.5-2
tailscale         1.104.6
legacy-printer-app 1.0~b2-0ubuntu8
pipewire          1.6.2-1ubuntu1.2       # present again; contradicts 2026-11-11 cleanup
wireplumber       0.5.13-1ubuntu1.1      # present again; user units active
```

- Confirmed **absent / not installed**: `ollama`, `code-server` (both absent from dpkg), `cups`, `snapd`, `dkms`, `nvidia-driver-open`, `gdm3`.
- Local image pins across both Quadlet directories pass the pinning gate (45/45 rootless, 5/5 rootful).

---

## 16. External dependencies

- Ubuntu repositories (kernel, initramfs, and package updates).
- Container registries: Docker Hub, Codeberg, GHCR, Amazon ECR Public, Quay.
- LAN router/DHCP at `192.168.1.1`.
- Tailscale control plane.
- Client trust stores for the Caddy internal CA.
- Forgejo OAuth/OIDC relationship with Authelia.
- Woodpecker ↔ Forgejo OAuth app, and the rootless Podman socket.
- Zot OIDC discovery against `https://auth.homelab.test`.

---

## 17. Current gaps and unknowns

| # | Item | State | Owner action |
|---|---|---|---|
| G1 | Off-host backup + restore test | **None** | Configure a destination and test a restore |
| G2 | Failing disk (`/dev/sda`) | Marginal SMART | Replace the disk |
| G3 | `code-server` unauthenticated on the LAN | Live | Disable, bind loopback, add a token, or proxy behind Authelia |
| G4 | `ollama` bound to `0.0.0.0:11434` | **Resolved** (2026-11-14): service removed entirely | Port closed; no cloud fallback |
| G5 | `legacy-printer-app` on `0.0.0.0:8000` | Live, unintended | Disable and mask |
| G6 | Passwordless sudo for `ipsix` | `NOPASSWD:ALL` | Require a password or scope the rule |
| G7 | Stale UFW rules (53, 8443) | No listeners | Confirm intent, then remove (2222 is now in use by Forgejo SSH) |
| G8 | Local DNS | **Deployed** (2026-11-12) | Technitium live; client DNS settings remain manual |
| G13 | DNSSEC validation in Technitium | Disabled | Forwarders validate upstream; re-enable if UDP 53 egress to authorities is fixed |
| G9 | `X11Forwarding`/`AllowTcpForwarding` enabled | Live | Disable if no tunnelling is needed |
| G10 | 100 Mb/s link | Two-pair cable | Replace with four-pair Cat5e/Cat6 |
| G11 | PipeWire/WirePlumber present despite cleanup | Live | Decide whether to remove again |
| G12 | Thermal headroom (idle 75–80 °C, one 91 °C reading) | Historical record | Monitor; clean/repaste if needed |
| G14 | LLM provider for Open WebUI | **Closed** (2026-12-02): service removed; knowledge base runs on `silk-dome` | — |
| G15 | Open WebUI signup open | **Closed** (2026-12-02): service removed | — |
| G19 | Open WebUI settings persisted in `webui.db` override quadlet `Environment=` | **Closed** (2026-12-02): service removed; lesson kept in playbook 25.4 | — |
| G16 | No real document ingest through either UI | **Closed** (2026-12-02): no knowledge-base service remains | Not applicable; original PDFs remain in `~/Desktop/Books` on `silk-dome` |
| G18 | Switching embedders invalidates stored vectors | **Closed** (2026-12-02): no vector store remains | Not applicable; recreate and re-ingest only if a knowledge base is recreated |

**Explicitly not installed** (do not describe as active): Prometheus, Grafana, Loki, Tempo, Uptime Kuma, Dependency-Track, GUAC, SigNoz, Coroot, Harbor, Falco. No knowledge-base, document-sync, or LLM service is installed on this host or on `silk-dome`.

---

## 18. Change log of this document

| Date | Change |
|---|---|
| 2026-12-18 | Added RustFS `1.0.7` (latest stable; 1.1.x are previews) as an S3-compatible object store: rootless quadlet on `proxy`, data `/srv/homelab/data/rustfs/data`, credentials in `0600` env file, autostart symlink, health check healthy. Caddy serves `rustfs.homelab.test` and `s3.homelab.test` from one block: `/rustfs/console*` -> console 9001 behind Authelia, everything else -> S3 API 9000 with SigV4. Verified with a create/put/list/delete/delete-bucket smoke test. Added Technitium A records for both names (`192.168.1.102`, TTL 3600) using a one-time static admin session because the stored password file is stale relative to the live admin hash; temporary `/etc/hosts` entries were removed from `homelab` and `silk-dome`, and DNS/HTTPS/S3 checks pass without overrides. The static-session token was removed from the Quadlet and the DNS service restarted. Added a host-specific Caddy redirect so bare `rustfs.homelab.test/` opens `/rustfs/console/`; `s3.homelab.test/` remains the S3 API. The redirect was removed the same day after it broke console login; the original routing was restored. |
| 2026-12-18 | Routine security-maintenance updates (rootless services): Forgejo 17.0.1-rootless -> 17.0.2-rootless; Woodpecker server+agent v3.20.1 -> v3.21.0; Netdata v2.12.3 -> v2.13.0; OpenObserve v1.1.2 -> v1.2.0; Alloy v1.21.3 -> v1.22.0. Quadlets updated, images pulled, services restarted and verified. Caddy/Authelia/Zot/Technitium/Postgres/pgAdmin/Tetragon already latest. Old images retained for rollback. |
| 2026-12-02 | Removed the temporary local RAG experiment from `silk-dome`: AnythingLLM 1.20.0 quadlet/container/image, all `~/.local/share/anythingllm` data, autostart symlink, Ollama service/binary/systemd units, `ollama` user/group, local models under `/usr/share/ollama` and `~/.ollama`, `~/knowledge-sources`, and `/etc/sysctl.d/99-llm-memory.conf`. Restored `vm.swappiness=60`, `vm.vfs_cache_pressure=100`; ports 3001/11434 closed; `~/Desktop/Books` untouched. |
| 2026-12-02 | Removed the remaining knowledge-base stack from this host at the operator's request: containers `open-webui` and `syncthing`, their quadlets, images (4.65 GB + 49.6 MB), data trees `/srv/homelab/data/{open-webui,syncthing,knowledge}` (5.6 GB of PDFs), the `chat`/`sync` Caddy vhosts and Technitium records, UFW rules 10-13 (8080, 22000 tcp/udp, 21027), and the leftover backup directories. The 205 PDFs were verified present on `silk-dome` before deletion. Container count is now 12 rootless + 1 rootful; disk use fell from 58 GB to 48 GB. The knowledge base now runs entirely on the laptop. |
| 2026-12-01 | Published Forgejo's built-in SSH server on `192.168.1.102:2222` by adding `PublishPort=192.168.1.102:2222:2222` to the Forgejo Quadlet (`START_SSH_SERVER=true`, `SSH_PORT`/`SSH_LISTEN_PORT=2222` were already set). `podman port forgejo` now shows `2222/tcp -> 192.168.1.102:2222`, `ss` confirms the listener, TCP is open and the SSH banner/auth responds (`Permission denied (publickey)` without a key is expected). SSH key `GitOps` is added and verified. Clone URL is `ssh://git@git.homelab.test:2222/BM6/REPO.git`. Repos are now documented as private, mirroring, and CI-green. |
| 2026-12-01 | Created private, empty Forgejo repositories `BM6/learn-go` and `BM6/learn-rust` (default branch `main`) via the API with a short-lived token that was revoked immediately. Anonymous access returns `404` by design. Verified outbound `git ls-remote` to GitHub from the Forgejo container. Documented native push-mirror and CI-gated push options in playbook 11.10; no PAT is stored on this host or in this document. |
| 2026-11-14 | Added the `knowledge` network (`10.89.4.0/24`) and four rootless services: `pgvector` (`pgvector/pgvector:pg18-trixie`), `open-webui` (`ghcr.io/open-webui/open-webui:v0.13.3`), `anythingllm` (`mintplexlabs/anythingllm:1.19.0`), and `syncthing` (`syncthing/syncthing:2.1.7`). Documented `/srv/homelab/data/knowledge/source/Books` (receive-only, 205 PDFs / 5,994,476,340 bytes) and the three new `0600` env files. Added vhosts `chat`, `llm`, `sync`; A records `chat`, `llm`, `sync`; UFW rules 10–14 (8080, 3001, 22000 tcp+udp, 21027/udp, LAN-only). Container count is now 16 rootless + 1 rootful. Recorded gaps G14–G18 (no LLM provider, open signup, no real ingest, no backups, embedder switch cost). Same day, wired both front ends to remote Ollama `192.168.1.101:11434` (`qwen3.5:9B`) for generation while keeping embeddings local; G14 is now resolved. Then fixed a wrong-model report: Open WebUI's persisted `ollama.base_urls` was `["http://host.docker.internal:11434"]`, which resolves to this host (`169.254.1.2`) and listed the local `glm4`/`qwen2.5-coder` models; corrected to the Mac URL (G19). Finally removed the host's own Ollama entirely (unit, binary, user, group, 6.9 GiB of models; port 11434 closed), resolving G4, and set `ENABLE_SIGNUP=false`, resolving G15. |
| 2026-11-14 (later) | Removed AnythingLLM and pgvector entirely: containers, quadlets, images (3.5 GB + 492 MB), the `knowledge` network, data dirs, the `llm.homelab.test` vhost, its Technitium A record, and UFW rule 11 (3001). Open WebUI tuned for speed: `rag.embedding_batch_size` 1→32, `rag.chunk_size` 1024→1500, `rag.chunk_overlap` 100→200, `rag.top_k` 10→8, `rag.enable_hybrid_search` false→true, `task.tags.enable`/`task.follow_up.enable` true→false, `ui.enable_community_sharing` true→false, `ui.default_models` → `["qwen3.5:9B"]`, `models.default_params` → num_ctx=16384, temperature=0.6, top_p=0.95, top_k=20, repeat_penalty=1.05, num_predict=4096 plus a 736-char system prompt. Caddy `encode zstd gzip` added on `chat.homelab.test`. Container count is now 14 rootless + 1 rootful. |
| 2026-11-12 | Rewritten from the verified read-only audit. Kernel `7.0.0-43-generic`; rootful Tetragon confirmed active with four policies; host services `ollama`/`code-server`/`legacy-printer-app` documented; SMART attributes recorded; local-DNS and backup gaps stated explicitly. Standing documentation rule adopted (playbook §1.4, Chapter 24). PostgreSQL 18.7, pgAdmin 9.19.0, and Technitium 15.6.2 deployed; local DNS live with split DNS; `*.homelab.test` now served by Technitium. |
| 2026-11-11 | Initial inventory (kernel `7.0.0-42-generic`); several items marked "reverify". |

*Superseded statements from the 2026-11-11 revision are retained in [`CHANGELOG.md`](CHANGELOG.md), not silently overwritten here.*
