# Homelab Infrastructure Changelog

Dates below are UTC dates from the supplied session history or the 2026-11-11 live audit. No date is invented where the record did not provide one.

## 2026-11-11

- Audited the live host over `ssh homelab` without changing the server.
- Confirmed `homelab` is a Toshiba Satellite P750 running Ubuntu 26.04.1 with kernel `7.0.0-42-generic`.
- Confirmed rootless Podman 5.7.0, four Podman networks, nine active application containers, and generated user Quadlet units.
- Confirmed UFW is active with default incoming deny and LAN-scoped rules.
- Recorded the kernel recovery history: the user restored a missing initramfs and kernel modules from Live USB and regenerated GRUB.
- Recorded the discrepancy between the older Authelia comment and the live configuration: Forgejo and Zot OIDC clients are present.
- Added the implementation playbook and current infrastructure inventory.

## 2026-11-10

- Woodpecker CI server and agent were provisioned at pinned version `v3.20.1`.
- Zot registry was provisioned at pinned version `v2.1.23`.
- Ethernet connectivity was restored; Zot was reported working.
- Observability was selected and provisioned as Netdata, OpenObserve, and Grafana Alloy.
- OpenObserve access was subsequently placed behind Caddy/Authelia forward-auth while retaining OpenObserve's application login.
- Firefox client trust for the Caddy internal CA was configured by the user on the laptop named `ip6`.
- Falco was evaluated; Tetragon was selected for stronger runtime enforcement evaluation.
- A kernel panic/boot failure was investigated with a Live USB.

## 2026-11-09

- Reviewed the homelab build book and changed the image policy to require pinned stable tags.
- Deployed Caddy as a rootless Quadlet with internal TLS and persistent data/logs.
- Removed Syncthing as requested; no Syncthing service remains in the audited current state.
- Deployed Authelia as a rootless Quadlet and placed it before applicable services.
- Removed the previous Forgejo version and data without backup at the user's direction.
- Deployed Forgejo `17.0.1-rootless`.
- Added Authelia OIDC integration for Forgejo; Zot OIDC was later present in the live configuration.

## Earlier history

The supplied session export begins with the build-book review and does not provide a complete earlier installation chronology. Hardware, OS, host address, rootless Podman/Quadlet architecture, and intended service topology are recorded in [homelab-master-build-plan.md](/home/ipsix/Desktop/homelab/homelab-master-build-plan.md), but their original installation dates and exact commands are unknown.

## Superseded or removed

- Syncthing: removed; no current container/Quadlet found.
- Floating Authelia `latest` containers: four stopped containers remain as historical leftovers, but the active service is pinned `4.39.28`.
- Earlier Forgejo version and data: removed without backup before the current `17.0.1-rootless` deployment.
- Falco: evaluated but not present in the current container inventory.
- Prometheus/Grafana/Loki/Tempo/Uptime Kuma and other planned tools: not verified as installed; do not describe them as active.
