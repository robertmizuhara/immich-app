# Immich Backup with Restic

Automated backup solution for Immich using [restic](https://restic.net/) backup software.

## Architecture

![Architecture](diagram.png)

## Prerequisites

- Docker and Docker Compose
- A restic repository server (e.g., [rest-server](https://github.com/restic/rest-server))
- Restic repository configured and accessible
- `socat` (for the trigger listener)

## Quick Start

1. Copy the environment template:
   ```bash
   cp .env.example .env
   ```

2. Edit `.env` with your configuration:
   - `UPLOAD_LOCATION` - Path to your Immich media storage
   - `DB_DATA_LOCATION` - Path to your PostgreSQL database
   - `RESTIC_*` - Your restic repository credentials and server details

3. Install the systemd user units (the backup runs on the Linux machine,
   triggered by the Windows PC and by a nightly timer):
   ```bash
   mkdir -p ~/.config/systemd/user
   cp systemd/immich-backup-trigger.service systemd/immich-backup.service systemd/immich-backup.timer ~/.config/systemd/user/
   systemctl --user daemon-reload
   systemctl --user enable --now immich-backup-trigger.service immich-backup.timer
   ```

4. The Windows PC triggers snapshots via `start_vault.bat`:
   ```bat
   curl http://<linux-tailscale-ip>:2285/
   ```
   This hits the socat listener (port 2285, bound to the tailscale IP),
   which fires `docker compose run --rm backup`.

## Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| `UPLOAD_LOCATION` | Path to Immich media storage | - |
| `DB_DATA_LOCATION` | Path to PostgreSQL database | `./postgres` |
| `TZ` | Timezone | `America/Los_Angeles` |
| `IMMICH_VERSION` | Immich version tag | `v2` |
| `DB_PASSWORD` | PostgreSQL password | - |
| `RESTIC_HOST` | Restic server IP/hostname | - |
| `RESTIC_PORT` | Restic server port | `8000` |
| `RESTIC_USER` | Restic server username | - |
| `RESTIC_PASSWORD` | Restic server password | - |
| `RESTIC_REPO` | Restic repository URL | - |

## How it works

- **Nightly backup** (`immich-backup.timer`): every night at 03:00,
  `Persistent=true` so a sleeping machine runs it on wake.
- **Trigger from Windows PC** (`immich-backup-trigger.service`):
  `start_vault.bat` runs `curl http://<tailscale-ip>:2285/`. The socat
  listener on this machine receives it and fires the backup container.
- **Mutual exclusion** (`flock`): the timer and the trigger share
  `/tmp/immich-backup.lock`, so only one backup runs at a time
  (restic would refuse the second with a lock error).
- The backup goes to the restic repository `robert` on the Windows PC
  (`D:\ResticVault\data\robert`), served by `restic/rest-server:latest`
  with `--append-only --private-repos`.

## Troubleshooting

### Backup fails with "dial tcp i/o timeout"
The restic server is unreachable. Check:
- `RESTIC_HOST` and `RESTIC_PORT` are correct
- Network connectivity from the backup container
- The restic server is running

### Trigger fails with "connection refused"
- The socat listener is not running: `systemctl --user status immich-backup-trigger.service`
- The tailscale IP in the service file (`bind=...`) does not match
  `tailscale ip -4` on this machine.

### socat not installed
```bash
sudo apt-get update && sudo apt-get install -y socat
```

### First time setup
Ensure your restic repository server is running and accessible before
starting the backup container. You can test connectivity:
```bash
curl http://your_restic_host:your_restic_port/
```