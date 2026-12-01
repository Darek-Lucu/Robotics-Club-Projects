# Robotics Club Projects

## Banana Pi M64 Home Lab

A sanitized documentation project for a Banana Pi M64 home lab, covering the hardware, operating system, service architecture, monitoring, notifications, and backup strategy.

### Contents

- `docs/` — redacted system, network, service, security, recovery, and architecture documentation.
- `images/` — screenshots illustrating the documented services.
- `docs/architecture.mmd` — Mermaid architecture diagram source.

### Public repository safety

This public version intentionally excludes service databases, Docker volume archives, runtime state, API tokens, TLS certificates, private keys, and timestamped backups. Local IP addresses, hostnames, and filesystem paths have also been redacted.

The source RAR archive contained a truncated `PortainerIo.png`; it was omitted rather than publishing a zero-byte image. The original archive should be retained privately if that asset needs to be recovered from another copy.

### Technologies

Armbian Linux, Docker, Nginx, Flask, Uptime Kuma, Gotify, Portainer, systemd, UFW, and Mermaid.
