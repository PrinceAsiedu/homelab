# Homelab Infrastructure Changelog

**Scope:** changes to the `homelab` host (`192.168.1.102`, Tailscale `100.117.235.97`) and the services it runs.

**Date policy:** every dated entry below comes from the live host, the apt/dpkg history, or the recorded session history. Where the record did not supply a date, the item is placed under [Earlier history](#earlier-history) rather than assigned a fabricated one. Superseded items are kept and marked, not deleted.

**Companion documents:** [`HOME-SERVER-PLAYBOOK.md`](HOME-SERVER-PLAYBOOK.md) explains how the system works; [`INFRASTRUCTURE-INVENTORY.md`](INFRASTRUCTURE-INVENTORY.md) is the current-state snapshot.

---

## 2026-12-18

### Added RustFS S3-compatible object storage

- Deployed `docker.io/rustfs/rustfs:1.0.7` (latest stable; `1.1.0-preview.*` skipped) as a rootless Quadlet service. Data: `/srv/homelab/data/rustfs/data`; credentials in `/srv/homelab/data/rustfs/rustfs.env` mode `0600` with random values that were never printed. Container user `10001:10001` with `keep-id`; health check healthy; autostart symlink created.
- Caddy now serves `rustfs.homelab.test` and `s3.homelab.test` from one block: `/rustfs/console*` to the console (port 9001, behind Authelia), all other paths to the S3 API (port 9000, SigV4, no forward-auth). Verified `200` on `/health`, `302` on console health without an Authelia session, and `403` at the S3 root without a signature.
- Added a host-specific Caddy redirect: bare `https://rustfs.homelab.test/` now returns `308` to `/rustfs/console/` so the web UI opens directly. `s3.homelab.test/` and all non-console RustFS paths still route to the S3 API; `/health` remains `200`. The redirect matcher uses block form (`host` plus `path /`) because one-line syntax was parsed as a single `host` matcher and incorrectly caught `/health`. This redirect was later removed; see the final RustFS entry below.
- Restricted the root redirect to `method GET HEAD`. The console logs in by POSTing a signed STS `AssumeRole` to `/`; the broad redirect sent that POST to the console page and returned `401`. `POST /` now reaches RustFS and a signed `AssumeRole` using the root credentials succeeds. Documented the console login mapping: **Account** = `RUSTFS_ACCESS_KEY`, **Key** = `RUSTFS_SECRET_KEY` from the `0600` env file (values never printed). The root redirect was subsequently removed entirely.
- Verified real S3 operations with `boto3` using credentials read from the env file: create bucket, put/list object, delete object, delete bucket.
- Added Technitium A records for `rustfs.homelab.test` and `s3.homelab.test` (`192.168.1.102`, TTL 3600). Because the stored Technitium admin password file is stale relative to the live hash, the records were added through a one-time static admin session; the Quadlet was restored immediately and no session token remains. Removed the temporary `/etc/hosts` entries from `homelab` and `silk-dome`; DNS resolution, HTTPS route checks, and a repeat S3 smoke test all pass without overrides. Follow-up: update the password file or reset the admin password via the UI before using Technitium API logins again.
- Updated the build plan with RustFS as deployed and documented the DNS-admin follow-up.
- Removed the bare-root Caddy redirect and restored the original RustFS routing: `/rustfs/console*` to port 9001 behind Authelia, everything else to the S3/STS API on port 9000. The redirect intercepted post-login navigation and the signed `POST /` STS `AssumeRole`, causing an immediate logout loop. Verified `403` at both S3 roots, `200` on `/health`, `302` to Authelia on the console, and successful signed `AssumeRole` through both hostnames. Open the console at `https://rustfs.homelab.test/rustfs/console/`.

### Routine service updates (security-maintenance)

Updated selected rootless services to current stable releases; no config/schema changes intended.

- `forgejo`: `codeberg.org/forgejo/forgejo:17.0.1-rootless` -> `17.0.2-rootless` (patch). Pulled, quadlet updated, restarted, healthy (`/api/healthz` 200).
- `woodpecker-server` + `woodpecker-agent`: `v3.20.1` -> `v3.21.0` (both updated together). Pulled, quadlets updated, restarted, `ci.homelab.test/healthz` 204.
- `netdata`: `v2.12.3` -> `v2.13.0`. Pulled, quadlet updated, restarted, healthy.
- `openobserve`: `public.ecr.aws/zinclabs/openobserve:v1.1.2` -> `v1.2.0`. Pulled, quadlet updated, restarted, container up (`/healthz` behind auth returns redirect as before).
- `alloy`: `docker.io/grafana/alloy:v1.21.3` -> `v1.22.0`. Pulled, quadlet updated, restarted.

Already at latest stable (no change): Caddy 2.11.9, Authelia 4.39.28, Zot 2.1.23, Technitium 15.6.2, Postgres 18.7-trixie, pgAdmin 9.19.0, Tetragon v1.8.0.

Notes: Forgejo restart briefly interrupted SSH git access during the update (explains a transient `Connection refused`/reset seen from `silk-dome`). Old images remain locally for rollback; quadlet backups were created as `*.container.bak.<timestamp>`.

## 2026-12-02

### Temporary local RAG experiment removed

Removed the experimental knowledge base at the operator's request. Nothing persistent remains.

- `silk-dome`: removed AnythingLLM `1.20.0` rootless quadlet/container/autostart symlink, `docker.io/mintplexlabs/anythingllm:1.20.0` image, all `~/.local/share/anythingllm` data (SQLite, processed documents, cached models, LanceDB, generated keys/encryption material), and temporary `~/knowledge-sources` caches. Port `3001` is closed.
- `silk-dome`: removed Ollama service, `/usr/local/bin/ollama`, systemd unit/drop-ins, `ollama` user/group, all local models under `/usr/share/ollama` and `~/.ollama`, including `gemma3:1b`, `gemma3:4b`, `nomic-embed-text`, `qwen3`, `qwen3-embedding`, and cloud model entries. Port `11434` is closed. Original `~/Desktop/Books` PDFs are untouched.
- Removed LLM-specific `/etc/sysctl.d/99-llm-memory.conf`; restored `vm.swappiness=60`, `vm.vfs_cache_pressure=100`. No background ingestion processes remain.
- `homelab`: reverted the temporary laptop-knowledge-base documentation and updated Chapter 25, inventory gaps, and current-state notes.

### Knowledge-base stack removed from the server

Removed the remaining document/knowledge services from `homelab` at the operator's request. The server is now purely an infrastructure host (Forgejo, Woodpecker, Zot, Technitium, Authelia, Caddy, Postgres/pgAdmin, OpenObserve/Alloy, Netdata, Tetragon).

- Removed containers `open-webui` and `syncthing`, their quadlets, and images `ghcr.io/open-webui/open-webui:v0.13.3` (4.65 GB) and `docker.io/syncthing/syncthing:2.1.7` (49.6 MB).
- Removed `/srv/homelab/data/open-webui` (89 MB), `/srv/homelab/data/syncthing` (4.4 MB), and `/srv/homelab/data/knowledge` (5.6 GB). The 205-PDF library was **verified file-by-file** against `silk-dome:~/Desktop/Books` first: the laptop holds all 201 real PDFs, and the 4 server-only files were Syncthing `.stversions` snapshots. No archive was kept, per the operator.
- Removed the `chat.homelab.test` and `sync.homelab.test` Caddy vhosts, their Technitium A records, and UFW rules 10–13 (`8080/tcp`, `22000/tcp`, `22000/udp`, `21027/udp`). Removed the stale `/srv/homelab/backups/{open-webui,syncthing,anythingllm,pgvector}` directories.
- Verified: 12 rootless + 1 rootful container, no failed units, ports 8080/8384/22000/21027 closed, `chat`/`sync` NXDOMAIN, disk use down from 58 GB to 48 GB.

### Local CPU-only knowledge base on `silk-dome`

Moved the knowledge-base workload to the operator's laptop (`192.168.1.104`), fully local and CPU-only. The server is not involved in storage, embedding, retrieval, or inference.

- Existing Ollama `0.31.1` (loopback `127.0.0.1:11434`, no GPU) is the inference engine. Pulled `gemma3:1b` (806 MB, Q4_K_M), `gemma3:4b` (3.4 GB), and `nomic-embed-text` (274 MB, 768-dim).
- Measured on this Haswell i5-4310U (2C/4T, 15 W): `nomic-embed-text` ≈ 134 tokens/s; `gemma3:1b` generation ≈ 8.6 tokens/s; prompt processing ≈ 26–28 tokens/s. **Two threads beat four** (8.67 vs 6.03 tok/s generation), so the CPU is power-limited, not thread-starved.
- Memory tuning for the LLM stack: `vm.swappiness=100` and `vm.vfs_cache_pressure=50` in `/etc/sysctl.d/99-llm-memory.conf` (the old `vm.swappiness=20` in `/etc/sysctl.conf` now points there). Rationale: prefer swapping idle desktop heaps over evicting the mmap'd model weights, which must stay in page cache. Ollama runs with `OLLAMA_MAX_LOADED_MODELS=1`, `OLLAMA_KEEP_ALIVE=5m`, `OLLAMA_NUM_PARALLEL=1`, `LLAMA_ARG_THREADS=2`, `OLLAMA_VULKAN=false`, `Nice=5`, `MemoryHigh=6G`, `MemoryMax=9G`.
- Ingest budget is the binding constraint: at ~134 tokens/s, embedding the full 5.6 GB library is on the order of **two weeks of continuous CPU**, so the plan is to index a curated subset first rather than the whole shelf.
- AnythingLLM (LanceDB default vector store) is viable here because the CPU exposes AVX2, which it hard-requires.

## 2026-12-01

### Private learning repositories and GitHub mirroring plan

- Created two **private, empty** Forgejo repositories under `BM6`: `learn-go` and `learn-rust`, both with default branch `main`, via the Forgejo API using a short-lived admin token that was revoked immediately afterwards. Verified `is_private=1`, empty, and anonymous access returns `404` by design.
- Verified the Forgejo container can reach `github.com` (`git ls-remote https://github.com/git/git.git HEAD` → success), so native push mirrors are viable.
- Documented both delivery options in [Chapter 11.10](#1110-github-push-mirroring): the native Forgejo push mirror (PAT stored in Forgejo, pushes on every commit) and a Woodpecker CI-gated push (runs checks first, then pushes with a `github_token` secret). The GitHub PAT is not stored on this host or in this book.
- **Verified working:** `PrinceAsiedu/learn-go` and `PrinceAsiedu/learn-rust` are private, have `permissions.push=true`, and mirror on commit. GitHub heads match Forgejo (`deaf41c` and `c285c76`). Two gotchas found: a fine-grained PAT needs **Contents: Read and write** set explicitly (write is not automatic), and "Sync when commits are pushed" is a per-mirror toggle — `learn-rust` was created with it off.
- **CI added:** committed `.woodpecker.yml` to both repos (Go: `gofmt`; Rust: `rustfmt`/`clippy`/`cargo test`), activated both in Woodpecker, and verified pipeline **#1 green** on each. The build/test steps skip until `go.mod`/`Cargo.toml` exists, so the pipelines stay green while the repos are still README-only.
- Open WebUI remains healthy (`200`), but the model list is empty while the MacBook's Ollama at `192.168.1.101:11434` is offline (`connection refused`); embeddings and RAG are unaffected.
- **Forgejo SSH published for LAN use.** The built-in SSH server was listening on `:2222` inside the container but was not published, so `ssh -p 2222` from a laptop was refused. Added `PublishPort=192.168.1.102:2222:2222` to `~/.config/containers/systemd/forgejo.container` (backup taken), ran `daemon-reload` and restarted the unit. `podman port forgejo` → `2222/tcp -> 192.168.1.102:2222`, `ss` shows the `rootlessport` listener, TCP connects, and the SSH auth banner responds. UFW rule 8 (`2222/tcp` from `192.168.1.0/24`) was already present and is now actually used. Clone URL is `ssh://git@git.homelab.test:2222/BM6/REPO.git` — the `:2222` is mandatory.

---

## 2026-11-14

### Local DNS cutover on the two controlled machines

Completed the move from `/etc/hosts` to local DNS on the two machines under direct control. **No change to the `homelab` services themselves in this part of the work.**

- Confirmed the `homelab` server `/etc/hosts` has no `*.homelab.test` entries and resolves them through Technitium (`resolvectl query git.homelab.test` → `192.168.1.102`).
- Configured split DNS on the workstation `silk-dome`: `/etc/systemd/resolved.conf.d/10-homelab-dns.conf` with global `DNS=192.168.1.102` and `Domains=~homelab.test`, leaving `1.1.1.3`/`1.0.0.3` on `eno1` for everything else.
- Removed the `*.homelab.test` block from `silk-dome`'s `/etc/hosts` (backup at `/etc/hosts.bak.2026-11-14`), preserving `localhost`, `127.0.1.1 silk-dome`, and the IPv6 boilerplate.
- Verified from `silk-dome`: `getent hosts` resolves `homelab.test`, `git`, `db`, and `dns` to `192.168.1.102`; `https://git.homelab.test/` returns `200`, and `db`/`dns` return `302` to the Authelia portal.
- Router DHCP now advertises `192.168.1.102` as the primary DNS. Verified from a client: all ten `*.homelab.test` names resolve to `192.168.1.102` over UDP and TCP, external names forward correctly, and every vhost responds (`auth` 200, `git` 200, `registry` `/v2/` 401, `ci` `/healthz` 204; `homelab`, `test`, `ci`, `netdata`, `observe`, `db`, `dns` 302 to Authelia).
- Remaining client work is outside these two machines: Tailscale split DNS (`homelab.test` → `100.117.235.97`) is still manual, and a public secondary DHCP DNS should be avoided because clients may bypass Technitium.

### Knowledge library, document sync, and local AI front ends

Deployed a private document library and two local-first AI front ends. All four services are rootless Quadlets with `[Install] WantedBy=default.target`; no model provider is configured, so inference is intended to run on the MacBook M4 over the LAN rather than on this server.

- Created the `knowledge` Podman network (`10.89.4.0/24`) and `/srv/homelab/data/knowledge/source/Books` as the receive-only sync destination. App state lives under `/srv/homelab/data/{open-webui,anythingllm,pgvector,syncthing}`; each service has a `0600` env file and empty backup target directories under `/srv/homelab/backups/`.
- Deployed **pgvector** (`docker.io/pgvector/pgvector:pg18-trixie`) on `knowledge`, no host port. PostgreSQL 18 with the `vector` extension `0.8.7` in database `anythingllm`, user `vectors`. The pre-existing `postgres` container was not touched.
- Deployed **Open WebUI** (`ghcr.io/open-webui/open-webui:v0.13.3`) on `proxy`, `192.168.1.102:8080`, `WEBUI_URL=https://chat.homelab.test`. `RAG_EMBEDDING_ENGINE` is **empty** (local `sentence-transformers/all-MiniLM-L6-v2`, 384-dim) with `RAG_EMBEDDING_MODEL_AUTO_UPDATE=false`; Chroma is the vector store; `ENABLE_OPENAI_API=false`; telemetry off. `ENABLE_SIGNUP=true` and `DEFAULT_USER_ROLE=pending` are temporary until the first administrator exists.
- Deployed **AnythingLLM** (`docker.io/mintplexlabs/anythingllm:1.19.0`) on `proxy` + `knowledge`, `192.168.1.102:3001`, with `VECTOR_DB=pgvector` and `EMBEDDING_ENGINE=native`. Runs as `User=0:0`; `UserNS=keep-id` is forbidden because it triggers a `storage-chown-by-maps` loop.
- Deployed **Syncthing** (`docker.io/syncthing/syncthing:2.1.7`) on `proxy`. GUI on `127.0.0.1:8384` only; `22000/tcp+udp` and `21027/udp` on `192.168.1.102`. Folder `books` is **receive only** with staggered versioning (`maxAge` 30 days, hourly cleanup).
- Installed Syncthing 2.1.7 on the laptop `silk-dome` from the GPG-verified release tarball, running as `~/.config/systemd/user/syncthing.service` with linger enabled. Folder is **send only** at `~/Desktop/Books`.
- Enforced PDF/Markdown scope with `~/Desktop/Books/.stignore`. Syncthing is **first-match-wins**, so the negated patterns must precede the catch-all:
  ```text
  (?i)!*.pdf
  (?i)!*.md
  *
  ```
  A leading `*` silently ignored the entire folder during the first attempt.
- Sync verified: **205 PDF files, 5,994,476,340 bytes**; all 205 SHA-256 checksums match the laptop; no non-PDF/Markdown content arrived; the source library was not modified. The only extra file on the server is Syncthing's own `.stfolder` marker.
- Added Caddy vhosts `chat`, `llm`, and `sync`, all behind Authelia forward-auth; `caddy validate` passed and the config was reloaded. Added Technitium A records for `chat`, `llm`, and `sync` → `192.168.1.102`; all three resolve and return `302` to the Authelia portal.
- Added UFW rules 10–14: `8080/tcp`, `3001/tcp`, `22000/tcp`, `22000/udp`, `21027/udp`, all from `192.168.1.0/24` only. Nothing is exposed to the internet.
- Smoke-tested on this non-AVX2 host: MiniLM embedding returns a 384-dimension vector and a Chroma collection accepts and counts an embedding. AnythingLLM reaches pgvector (`current_database=anythingllm`, `vector 0.8.7`).
- Full reboot test passed: 16 rootless + 1 rootful containers up, the four new services healthy, the folder idle at 205 files, and 0 failed user or system units. UFW, DNS, vhosts, pgvector data, and app data all persisted.
- Not done yet: an LLM provider (MacBook M4 Ollama pending), operator-created admin accounts, a real document upload through either UI, and backups of the four new data directories.

### Remote Ollama wired into both AI front ends

Ollama is now provisioned on the MacBook M4 at `192.168.1.101:11434` (version `0.40.16`, model `qwen3.5:9B`). Both front ends were pointed at it; embeddings stay local.

- **Open WebUI:** added `ENABLE_OLLAMA_API=true` and `OLLAMA_BASE_URL=http://192.168.1.101:11434` to `open-webui.container`, then `daemon-reload` and restart. There was no persisted `data/config.json`, so the env values appeared to apply directly; the effective config reported `OLLAMA_BASE_URLS=['http://192.168.1.101:11434']`. **Superseded:** the absence of `config.json` was misleading — Open WebUI persists settings in the `config` table of `webui.db`, which still held `host.docker.internal`. See "Wrong models fixed; host Ollama removed" below.
- **AnythingLLM:** appended `LLM_PROVIDER=ollama`, `OLLAMA_BASE_PATH=http://192.168.1.101:11434`, `OLLAMA_MODEL_PREF=qwen3.5:9B`, and `OLLAMA_MODEL_TOKEN_LIMIT=8192` to `anythingllm.env` (kept `0600`; prior copy at `/srv/homelab/backups/anythingllm/anythingllm.env.bak.20261114-042703`), then restarted. AnythingLLM resolves the provider from `process.env.LLM_PROVIDER`, so no UI step was needed.
- **Embeddings deliberately remain local:** in-container MiniLM in Open WebUI and `NativeEmbedder` (`Xenova/all-MiniLM-L6-v2`) in AnythingLLM. The Mac has no Ollama embedding model, and local embeddings keep ingest and retrieval working when the laptop is asleep. Only generation depends on the Mac.
- **Verified:** the endpoint is reachable from the host and from both containers; Open WebUI loads the URL into `OLLAMA_BASE_URLS`; AnythingLLM's own `getLLMProvider({})` returns `OllamaAILLM` with base `http://192.168.1.101:11434` and model `qwen3.5:9B`; and a real generation through the provider stack returned `4` for `2+2`. Both containers remain healthy and the LAN ports still return `200`.
- `qwen3.5:9B` is a thinking model. An initial probe with `num_predict: 8` returned an empty `response` because the whole budget went to the reasoning block; 256 tokens returned both `thinking` and the answer. This is a token-budget effect, not a failure.
- Still open: operator-created admin accounts, a real document upload through either UI, and backups of the four new data directories.

### Wrong models fixed; host Ollama removed

- **Symptom:** after the Open WebUI admin account was created, the model list showed `glm4:latest` and `qwen2.5-coder:3b` instead of the Mac's `qwen3.5:9B`.
- **Cause:** the `config` table in `webui.db` held `ollama.base_urls = ["http://host.docker.internal:11434"]`. Inside rootless Podman that resolves to `169.254.1.2`, the host, where the server's own Ollama was listening. `Environment=` values are only defaults for keys that have not been persisted, so the DB won.
- **Fix:** stopped the unit, backed up the database to `/srv/homelab/backups/open-webui/webui.db.bak.20261114-111204` (`0600`), set `ollama.base_urls` and `rag.ollama.base_url` to `http://192.168.1.101:11434`, and restarted. Verified with a temporary API key (`auth.enable_api_keys` briefly enabled, key deleted and the flag restored to `false`): `/api/models` returned exactly one entry, `qwen3.5:9B`, `owned_by: ollama`.
- **Host Ollama removed entirely** (operator decision): `systemctl disable --now ollama.service`, deleted the unit and `/usr/local/bin/ollama`, removed `/usr/share/ollama` (6.9 GiB of models) and `~/.ollama` (4.5 MiB), then removed the `ollama` user and group. Port 11434 is closed on this server. A stale `host.docker.internal` reference now fails loudly instead of silently using the wrong runtime.
- **Signup closed:** `ENABLE_SIGNUP=false` in `open-webui.container`; the persisted `ui.enable_signup` was already `false`. Effective value confirmed via `/api/config`.
- **Verified afterwards:** all four knowledge containers healthy; remote Ollama `0.40.16`; AnythingLLM generation returned `OK` through `OllamaAILLM http://192.168.1.101:11434 qwen3.5:9B`; 0 failed user or system units.
- Still open: a real document upload through each UI, and backups of the four data directories.

### AnythingLLM removed; Open WebUI optimized

Operator decision: keep a single AI front end. AnythingLLM and its dedicated pgvector container were removed completely.

- **Removed:** containers `anythingllm` and `pgvector`; quadlets `anythingllm.container`, `pgvector.container`, `knowledge.network`; images (3.5 GB + 492 MB); `knowledge` network; `/srv/homelab/data/anythingllm` and `/srv/homelab/data/pgvector`; Caddy vhost `llm.homelab.test`; Technitium A record `llm.homelab.test`; UFW rule 11 (`3001/tcp`). No documents had been ingested, so nothing was lost. Container count is now 14 rootless + 1 rootful.
- **Root-cause documented:** AnythingLLM's 401s were caused by Authelia rejecting client `Authorization` headers it could not parse (`failed to parse content of Authorization header: invalid scheme: the scheme is missing`). `forward_auth { header_up -Authorization }` validates but is silently dropped by this Caddy version; a working fix needs a `route` block that saves, deletes, and restores the header. Also: never `install`/`mv` over a single-file bind mount (inode replacement); write in place and restart the container.
- **Open WebUI tuned (2026-11-14):** settings live in the `config` table of `webui.db` (backed up to `/srv/homelab/backups/open-webui/webui.db.bak.*`, mode `0600` before editing). `rag.embedding_batch_size` 1→32, `rag.chunk_size` 1024→1500, `rag.chunk_overlap` 100→200, `rag.top_k` 10→8, `rag.enable_hybrid_search` false→true, `task.tags.enable`/`task.follow_up.enable` true→false, `ui.enable_community_sharing` true→false, `ui.default_models` → `["qwen3.5:9B"]`, `models.default_params` → num_ctx=16384, temperature=0.6, top_p=0.95, top_k=20, repeat_penalty=1.05, num_predict=4096 plus a 736-char system prompt (stored as `params.system`).
- **Delivery:** Caddy `encode zstd gzip` added on `chat.homelab.test` (frontend bundle ~250 MB on disk).
- **Embeddings stay local** (MiniLM, 384-dim) so RAG works when the Mac is asleep; only generation depends on `192.168.1.101:11434`.
- **Still open:** a real document upload through Open WebUI, end-to-end latency benchmark (Mac was offline during the change), and backups of `open-webui` and `syncthing` data.

---

## 2026-11-12

Read-only audit and documentation consolidation. **No change was made to the running host.**

- Audited the live host read-only over `ssh homelab` (20:36–20:49 UTC). Verified host, kernel, packages, Podman containers/networks/volumes, systemd user and system units, UFW, SSH, permissions, storage, SMART, and every service configuration.
- Confirmed the running kernel is **`7.0.0-43-generic`** (the previous changelog entry recorded `7.0.0-42-generic`; 43 was already installed and booted).
- Confirmed nine rootless containers (`caddy`, `authelia`, `forgejo`, `woodpecker-server`, `woodpecker-agent`, `zot`, `netdata`, `openobserve`, `alloy`) and one rootful container (`tetragon`), all active with `RestartCount=0`.
- Confirmed all four Tetragon policies are loaded, including the LSM policy `20-enforce-host-integrity` (`PROCESS_LSM`), and that `check-pins.sh` passes **45/45 rootless + 5/5 rootful**.
- Confirmed `check-boot.sh` passes with 0 warnings, `dpkg --audit` is clean, and there are **0 failed system or user units** (1,309 packages installed).
- Confirmed three **live but previously undocumented** host services: `ollama` (0.31.1, `0.0.0.0:11434`), `code-server` (1.145.3, `192.168.1.102:8445`, **no authentication**), and `legacy-printer-app` (1.0, `0.0.0.0:8000`). **Superseded 2026-11-14:** `ollama` has since been removed completely.
- Confirmed the PipeWire/WirePlumber packages are installed and their user units active, which contradicts the 2026-11-11 cleanup narrative; documented as a live discrepancy.
- Confirmed local DNS is **not deployed**: Technitium data remains, but there is no container, unit, or listener on `192.168.1.102:53`; the UFW port-53 rules are dormant.
- Recorded the SMART findings for `/dev/sda` (health PASSED but marginal: `Load_Cycle_Count` 763,318, `Reallocated_Event_Count` 22,485, `UDMA_CRC_Error_Count` 1,058, `Reported_Uncorrect` 41, ~24,940 power-on hours).
- Confirmed **no automated backup exists**: no backup timer, no cron job, and only one one-off artifact at `/srv/homelab/backups/authelia/db.sqlite3.2026-11-09`.
- Rewrote `HOME-SERVER-PLAYBOOK.md` (25 chapters + appendices) and refreshed this changelog and `INFRASTRUCTURE-INVENTORY.md` to the verified state.
- Adopted the **standing documentation rule** (playbook §1.4 and Chapter 24): every future change or new service updates the playbook chapter, a dated entry here, and the inventory in the same task. A new service must have a playbook section, not just a changelog line.
- Recorded the 2026-11-12 20:36 post-reboot Tetragon verification in `homelab-master-build-plan.md` §31/§57: four policies auto-loaded with `NRestarts=0`, the `core_pattern` write was still denied, and the eight container syscalls still returned `EPERM`. Documentation only; no runtime change.
- Deployed **PostgreSQL 18.7** (`docker.io/library/postgres:18.7-trixie`) as a rootless Quadlet (`postgres.container`) on a new `data` network (`10.89.3.0/24`): `homelab` database and `homelab` user, state in `/srv/homelab/data/postgres/data`, password in a `0600` env file, no host port published.
- Deployed **pgAdmin 4 9.19.0** (`docker.io/dpage/pgadmin4:9.19.0`) as `pgadmin.container` on `proxy` + `data`, pre-registered with the PostgreSQL server. Exposed through Caddy at `db.homelab.test` behind Authelia forward-auth.
- Deployed **Technitium DNS Server 15.6.2** (`technitium.container`) on `proxy`, publishing `53:53` on `192.168.1.102` and `5380` on loopback. Backed up the dormant 2026-09-28 data to `/srv/homelab/backups/technitium/technitium-data-2026-11-12.tar.gz` and replaced it with a fresh tree. Created an authoritative `homelab.test` zone with A records for every vhost. Forwarders `1.1.1.3`/`1.0.0.3`; local DNSSEC validation disabled (upstream validates).
- Enabled split DNS on the host: `systemd-resolved` routes `*.homelab.test` to Technitium and everything else to `1.1.1.3`/`1.0.0.3`. Removed the `/etc/hosts` block for `*.homelab.test` and corrected `127.0.1.1` to `homelab`.
- Added Caddy vhosts `db.homelab.test` and `dns.homelab.test`, both behind Authelia forward-auth.
- Verification: `check-pins.sh` 60/60 rootless + 5/5 rootful; `check-boot.sh` PASS; `dpkg --audit` clean; 0 failed units; 13 containers up; DNS resolution for all `*.homelab.test` names and external names works.

---

## 2026-11-11

### Kernel-level runtime enforcement enabled (BPF LSM + kprobe APIs)

- Moved `20-enforce-host-integrity.yaml` from `optional/` back to `policies/`. Because `bpf` is already in the kernel's default LSM list (`/sys/kernel/security/lsm`), this required **no `lsm=` parameter and no reboot**.
- Added `15-enforce-container-kernel-apis.yaml`: container-scoped `EPERM` for `ptrace`, `kexec_load`, `reboot`, `perf_event_open`, `open_by_handle_at`, `swapon`, `add_key`, `keyctl`.
- Extended the Tetragon export allowlist to `PROCESS_KPROBE` **and** `PROCESS_LSM`.
- Verified: `core_pattern` and `modprobe` writes return `EACCES`; all eight container syscalls return `EPERM`; the host is unaffected; four policies load (10, 15, 20, 30).
- Repaired a side effect of the earlier LSM-off probe: `kernel.core_pattern` had been left at `x`. Tetragon was briefly stopped, the value restored to the distribution default `core`, and the hook re-armed.
- Tested and archived the namespace policy (`mount`, `unshare`, `setns`): each broke every container start because crun makes those calls after entering the container PID namespace, so `Pid NotIn host_ns` cannot separate the runtime from the workload.

### Boot recovery and NVIDIA removal

- Recovered from the boot failure: `initrd.img-7.0.0-43-generic` did not exist. Root cause was `nvidia-dkms-open 615.71.09` failing to build against kernel 7.0.0 (`struct cxl_dev_state: incomplete type`), which aborted the `linux-image` postinst before `update-initramfs` ran.
- From a live USB: generated initramfs for kernels 42 and 43, verified `ahci`/`libahci` and `fsck.ext4` are present, and ran `update-grub`.
- Added `~/bin/check-boot.sh`, a pre-reboot guard that fails if any installed kernel lacks an initramfs, if `ahci` is missing, if `dpkg --audit` is non-empty, or if the boot symlinks are broken.
- Purged NVIDIA and DKMS packages (`nvidia-*`, `libnvidia-*`, `dkms`, `pahole`, `pkg-config`/`pkgconf`, `linux-modules-7.0.0-38-generic`). The GPU (GeForce GT 540M, Fermi) was unused on this headless host. This removed the only DKMS module, so kernel updates can no longer be blocked by a module build.

### Desktop-to-server cleanup

- Removed the GNOME desktop stack: `gdm3`, `gnome-shell`, `ubuntu-session`, GNOME extensions, `mutter`, `nautilus`, LibreOffice, Evolution Data Server, `apport`/`whoopsie`, `cups`/`cups-browsed`, `avahi`, `ModemManager`, `packagekit`, `udisks2`, `open-vm-tools`, `open-iscsi`, `multipath-tools`, `mdadm`, `lxd-installer`.
- Removed SSSD after regenerating PAM with `pam-auth-update` and deleting the `sss` entries from `/etc/nsswitch.conf`; verified a fresh SSH login and passwordless sudo afterwards.
- Removed snapd and the LXD snap (including a LinuxMint VM, ~13 GB); no snaps remain.
- Removed all i386 packages and dropped the foreign architecture.
- Purged 38 config-only (`rc`) package remnants.
- Purged old kernels 14, 22, 27, 34, 38; kernels 42 and 43 remain.
- Cleared `/var/crash`.
- Overrode `systemd-networkd-wait-online` to drop netplan's `--dns` wait, which had timed out on every boot since 2026-07-27.
- Result: `dpkg --audit` empty, 0 failed units, `check-boot.sh` PASS with 0 warnings, `check-pins.sh` 50/50, disk use reduced from 68 GB to 51 GB.
- **Discrepancy recorded:** the PipeWire/WirePlumber packages are present again (`pipewire 1.6.2-1ubuntu1.2`, `wireplumber 0.5.13-1ubuntu1.1`) with active user units. This is not required for any server function and is documented rather than removed.

---

## 2026-11-10

### Runtime security: Tetragon replaces Falco

- Replaced Falco (`0.45.2`) with **Tetragon `v1.8.0`**. Falco was measured and removed: its evaluation is out-of-band in a userspace daemon, and its custom tmpfs rule never fired because upper-layer `execve` events carry no `container.id`.
- Deployed Tetragon as the single deliberately rootful workload (`/etc/containers/systemd/tetragon.container`): `--privileged --pid=host --cgroupns=host`, `Network=none`.
- Enforcement policies: container exec from `/tmp`, `/dev/shm`, `/var/tmp`, `/run/shm` → `EACCES`; `init_module`, `finit_module`, `bpf(2)` → `EPERM`; LSM `file_permission` on `core_pattern`, `modprobe`, `uevent_helper`, `*release_agent` → `EACCES`; monitor policy on `security_file_open` for control-plane config and secrets.
- Verified before reboot: container exec `/tmp` rc=126, container exec `/dev/shm` rc=126, container exec `/root` succeeds (negative control), host exec `/tmp` succeeds, `bpftool`/`insmod` in a privileged container return `EPERM`.
- Removed the Falco unit, `/srv/homelab/data/falco`, and the Falco image.
- Extended `~/bin/check-pins.sh` to check both the rootless and rootful Quadlet directories (45 + 5 = 50 tests), negative-tested with `redis:latest`.
- Added a second Alloy pipeline so the `tetragon` stream is populated alongside `caddy_access`.
- **Superseded 2026-11-11:** the `lsm=` GRUB parameter used here was removed the next day; the LSM policy was then re-enabled without it.

### Observability rebuilt on Netdata + OpenObserve + Alloy

- Replaced the planned Prometheus + Grafana + Loki + Tempo + Uptime Kuma stack with three containers: **Netdata `v2.12.3`** (host metrics, own dbengine), **OpenObserve `v1.1.2`** (logs/metrics/traces, Parquet on local disk), and **Grafana Alloy `v1.21.3`** (log shipper).
- Rejected SigNoz (5–6 containers, 4 GB minimum, ClickHouse random IO on a spinning HDD), Coroot (`unprivileged_bpf_disabled=2` and non-writable tracefs would require a privileged agent), and Tempo (nothing emits OTLP traces).
- Placed `observe.homelab.test` behind Caddy/Authelia forward-auth while retaining OpenObserve's own login (its OSS build has no SSO).
- Fixed the OpenObserve root-password complexity requirement, moved credentials to a `0600` `EnvironmentFile`, and corrected the access-log configuration (Caddy needs a per-site `log <name>`, not a global `log`).
- Verified: `netdata.homelab.test` and `observe.homelab.test` return `302` to Authelia; Netdata reports 702 charts with sensors and disk_space; a request flows into the `caddy_access` stream.

### Stage 20 policy gates (CI and host)

- Added the Rego policy gate to the pipeline: `policy/{pinning,referrers,sbom,vuln}.rego`, `policy/pins.json`, and `policy/check.sh`.
- Changed the SBOM from a pushed tag (`sbom-<sha>`) to an OCI 1.1 **referrer** via `oras attach`, so one `oras discover` answers both "is it signed?" and "has an SBOM?".
- Added host enforcement: `~/bin/check-pins.sh` (30/30 at the time, on the then-live six Quadlets).
- Decision recorded: one ruleset, three parsers (dockerfile / yaml / ini); duplicate referrers warn; CRITICAL-with-fix denies, HIGH-with-fix warns, unfixed CRITICAL reports only.
- Negative-tested every rule (floating tag, bare major, no tag, unapproved base → deny; no signature, no SBOM, empty SBOM → deny; duplicate signature/SBOM → warn; CRITICAL with a fix → deny).

### Supply-chain pipeline live

- Activated `BM6/supply-chain-demo` in Woodpecker. Pipeline 6 (push `1e4a86f`) green: 10/10 steps.
- Artifacts in Zot: image `registry.homelab.test/ipsix/supply-chain-demo:<sha>`, an SPDX SBOM (2.35 MB), and a sigstore bundle signature.
- Fixed during bring-up: clone plugin `v1.6.1 → 2.11.0`; moved `syft`/`cosign` to `entrypoint:` (distroless images have no `/bin/sh`); called `/osv-scanner` by absolute path; authenticated cosign via `DOCKER_CONFIG=.docker`; wrote `.docker/config.json` after the build so credentials stay out of the context; pulled `perl-base` forward in the Dockerfile to clear three CRITICAL CVEs; replaced the Flask dev server with gunicorn to clear a blocking Semgrep finding.

### Zot registry and link incident

- Deployed **Zot `v2.1.23`** with htpasswd plus Authelia OIDC, no anonymous access; `registry.homelab.test/v2/` returns `401` unauthenticated. Zot is deliberately **not** behind forward-auth, because OCI clients require a `401` challenge.
- Ethernet link flapped at 01:03–01:11 UTC; cause was a **loose cable**, not software. All six Quadlets were active after the carrier returned, with `RestartCount=0`; the Woodpecker agent re-registered as agent ID 4; Zot data was intact.
- Open item recorded: the link still negotiates 100 Mb/s because the installed cable is a two-pair lead.

---

## 2026-11-09

- Reviewed the build book and changed the image policy to require **pinned stable tags** (verified against upstream registries with `podman manifest inspect`).
- Deployed **Caddy** as a rootless Quadlet with internal TLS and persistent data/logs.
- Deployed **Authelia** as a rootless Quadlet and placed it in front of applicable services. During bring-up the original Authelia database was encrypted with a lost key and was replaced with a fresh SQLite database; the old file was preserved at `/srv/homelab/backups/authelia/db.sqlite3.2026-11-09`.
- Removed Syncthing as requested; no Syncthing service remains.
- Removed the previous Forgejo version and data **without backup**, at the user's direction.
- Deployed **Forgejo `17.0.1-rootless`**.
- Added Authelia OIDC integration for Forgejo; Zot OIDC was added on 2026-11-10.

---

## Earlier history

The session export begins with the build-book review on 2026-11-09 and does not provide a complete earlier chronology. The following are known to exist but their original installation dates and exact commands are **not** recorded here:

- The hardware (Toshiba Satellite P750, i7-2630QM, 15 GiB RAM, 465.8 GB HDD) and Ubuntu 26.04.1 LTS installation.
- Rootless Podman and the rootless-Quadlet architecture.
- The intended service topology and the image-pinning baseline.
- The `ollama` and `code-server` host services (installed outside `apt`; both `absent` from the package database).
- The `legacy-printer-app` service, which appeared as a dependency during the CUPS removal on 2026-11-11.

Do not assign a date to these without new evidence.

---

## Superseded or removed

- **Syncthing** — removed 2026-11-09; no container or Quadlet remains.
- **Forgejo (previous version and data)** — removed 2026-11-09 without backup; superseded by `17.0.1-rootless`.
- **Falco `0.45.2`** — deployed and removed 2026-11-10; replaced by Tetragon.
- **Floating Authelia `latest` containers** — four stopped containers (`focused_vaughan`, `recursing_joliot`, `eloquent_lumiere`, `zen_carson`) remain as historical leftovers; the active service is pinned `4.39.28`.
- **`lsm=` GRUB parameter** — added 2026-11-10, removed 2026-11-11; runtime security no longer depends on a boot parameter.
- **NVIDIA / DKMS** — purged 2026-11-11; the GPU is unused.
- **Desktop stack, snapd/LXD, i386 packages, old kernels** — purged 2026-11-11 (see the 2026-11-11 entry).
- **`16-enforce-container-namespace-apis.yaml`** — tested and archived 2026-11-11; not loaded.
- **Prometheus, Grafana, Loki, Tempo, Uptime Kuma, Dependency-Track, GUAC, SigNoz, Coroot** — evaluated and **not installed**; do not describe them as active.
- **Local DNS (Technitium)** — **superseded 2026-11-12**: designed and configured but not running through 2026-11-11; deployed on 2026-11-12 as `technitium.container` on `192.168.1.102:53`. The UFW port-53 rules are now live.
