# Nextcloud on Podman (Tailscale + Caddy)

Self-hosted Nextcloud reachable over a private Tailscale network, fronted by Caddy
(with the embedded [`caddy-tailscale`](https://github.com/tailscale/caddy-tailscale)
plugin for TLS + tailnet binding), backed by MariaDB, plus Grafana on a subpath.

## Architecture

```
Tailnet client ──HTTPS──> caddy-proxy (Tailscale node "nextcloud")
                              ├── /*         ──> nextcloud-app:80  ──> nextcloud-db:3306
                              └── /grafana/* ──> grafana:3000

Observability (internal compose network only, nothing published to the tailnet):
  logs     containers' stdout/stderr + nextcloud.log ──Alloy──> Loki (24h) ─┐
  metrics  cadvisor / node / mariadb / nextcloud exporters ──> Prometheus (30d) ─┤
                                                                        grafana ◄─┘
```

- **caddy-proxy** — Caddy with Tailscale built in. Joins the tailnet as `${TS_HOSTNAME}`,
  fetches TLS certs from Tailscale's CA, and binds to the tailnet IP.
- **nextcloud-app** — Nextcloud (Apache/PHP).
- **nextcloud-db** — MariaDB.
- **grafana** — served from `/grafana/`; reads Loki (logs) + Prometheus (metrics).
- **loki** + **alloy** — log store (24h) and collector.
- **prometheus** + **cadvisor** / **node-exporter** / **mysqld-exporter** / **nextcloud-exporter**
  — metric store (30d) and exporters.

## Prerequisites

- Podman + `podman compose` (running under WSL on Windows).
- A [Tailscale](https://tailscale.com) account and tailnet.
- Host directories under `${DATA_ROOT}` (default `/mnt/f/nextcloud`):
  `config/` (holds the `Caddyfile`), `data/`, `db/`.

## Configuration

All secrets and environment-specific values live in `.env` (gitignored). Copy the
template and fill it in:

```powershell
Copy-Item .env.example .env
```

| Variable              | Description                                                            |
| --------------------- | ---------------------------------------------------------------------- |
| `TS_AUTHKEY`          | Tailscale auth key. Use a **reusable** key (see notes below).          |
| `TS_HOSTNAME`         | Tailnet node name and Caddy bind target (e.g. `nextcloud`).            |
| `NC_DOMAIN`           | Full MagicDNS name, e.g. `nextcloud.tailXXXXXX.ts.net`.                |
| `MYSQL_ROOT_PASSWORD` | MariaDB root password.                                                 |
| `MYSQL_PASSWORD`      | MariaDB password for the Nextcloud user.                               |
| `MYSQL_DATABASE`      | Database name (`nextcloud`).                                           |
| `MYSQL_USER`          | Database user (`nextcloud`).                                           |
| `DATA_ROOT`           | Host path holding `config/`, `data/`, `db/` (e.g. `/mnt/f/nextcloud`). |
| `MYSQL_EXPORTER_PASSWORD` | Password for the read-only MariaDB `exporter` user (see [Monitoring](#monitoring--logging)). |
| `NC_EXPORTER_TOKEN`   | Random token for the Nextcloud metrics exporter (see [Monitoring](#monitoring--logging)). |
| `PODMAN_SOCK`         | Host path to the podman socket, mounted into Alloy for container logs. Rootless: `/run/user/1000/podman/podman.sock`; rootful: `/run/podman/podman.sock`. |

`NC_DOMAIN` and `TS_HOSTNAME` are also consumed by the `Caddyfile` via Caddy's
`{$VAR}` substitution.

## First run

1. Delete any stale `nextcloud` machine in the
   [Tailscale admin console](https://login.tailscale.com/admin/machines) so the node
   name is free (otherwise you get `nextcloud-1` and the domain won't match `NC_DOMAIN`).
2. Generate a **reusable** auth key in
   [Admin → Settings → Keys](https://login.tailscale.com/admin/settings/keys) and put it
   in `.env` as `TS_AUTHKEY`.
3. Sanity-check the rendered config (no leftover `${...}`, correct domain/paths):
   ```powershell
   podman compose config
   ```
4. Bring the stack up:
   ```powershell
   podman compose up -d
   ```
5. Watch Caddy register on the tailnet as `${TS_HOSTNAME}` (no `-1` suffix):
   ```powershell
   podman logs -f caddy-proxy
   ```
6. Browse to `https://<NC_DOMAIN>` and complete the Nextcloud setup wizard.

## Grafana first-time setup

Grafana is served on the `/grafana/` subpath and is reachable only over the tailnet:
`https://<NC_DOMAIN>/grafana/`.

1. Open `https://<NC_DOMAIN>/grafana/`.
2. Log in with the default credentials:
   - **Username:** `admin`
   - **Password:** `admin`
3. Grafana immediately prompts you to set a new admin password — do this now, even
   though the instance is tailnet-only.
4. (Optional) Add data sources and dashboards under **Connections** / **Dashboards**.
   All Grafana state lives in the `grafana-storage` volume, so it survives recreates.

> To set the initial admin password declaratively instead, add
> `GF_SECURITY_ADMIN_PASSWORD=${GF_ADMIN_PASSWORD}` to the `grafana` service's
> `environment` and put `GF_ADMIN_PASSWORD` in `.env`. This only applies on the **first**
> startup (before the Grafana DB is created); afterwards, change it in the UI.

## Monitoring & logging

The stack ships **logs to Loki** (24h retention) and **metrics to Prometheus**
(30d retention); Grafana reads both. Everything runs over the internal compose
network — no monitoring port is published to the host or the tailnet. Grafana's
two datasources are provisioned automatically from `grafana-datasources.yaml`.

**What gets collected**

- **Container console logs** (all services — Caddy, MariaDB, Nextcloud/Apache,
  Grafana, exporters). Alloy reads them via the podman socket. The
  `nextcloud:apache` image symlinks Apache's access + error logs to stdout/stderr,
  so those come through here too.
- **`nextcloud.log`** — the structured JSON app log, tailed by Alloy and parsed so
  you can filter by `level` and `app` in Grafana.
- **Metrics** — per-container CPU/mem/disk/net (cAdvisor), host (node-exporter),
  MariaDB (mysqld-exporter), and Nextcloud app stats (nextcloud-exporter).

### Config files

These live in `${DATA_ROOT}/config/` alongside the `Caddyfile` (copy them there
from the repo, same as the other config files):

| File                        | Used by      |
| --------------------------- | ------------ |
| `loki-config.yaml`          | loki         |
| `config.alloy`              | alloy        |
| `prometheus.yml`            | prometheus   |
| `grafana-datasources.yaml`  | grafana      |
| `grafana-dashboards.yaml`   | grafana (dashboard provider config) |
| `dashboards/*.json`         | grafana (the dashboards themselves)  |

### One-time setup

Most of this is automated by two one-shot init services (`db-init`, `nc-init`)
that run on `up` and exit. You only do two things by hand: fill in `.env` and
enable the podman socket (a host-level thing compose can't do for you).

**1. `.env`** — add the three monitoring variables (see the table above):

```dotenv
MYSQL_EXPORTER_PASSWORD=<random password>   # e.g. openssl rand -base64 24
NC_EXPORTER_TOKEN=<random token>            # e.g. openssl rand -hex 32
PODMAN_SOCK=/run/user/1000/podman/podman.sock   # rootless; use /run/podman/podman.sock if rootful
```

> Avoid `'` and `"` in `MYSQL_EXPORTER_PASSWORD` — it's injected into SQL by `db-init`.

**2. Enable the podman socket** (so Alloy can read container logs). Rootless:

```bash
systemctl --user enable --now podman.socket
systemctl --user status podman.socket        # confirm it's active
```

> If your WSL distro isn't running systemd (`systemctl` errors), enable systemd in
> `/etc/wsl.conf` (`[boot]\nsystemd=true`) and `wsl --shutdown`, or run the socket
> manually with `podman system service --time=0 unix://$PODMAN_SOCK &`.

**3. Bring it up** — the init services do the rest automatically:

```powershell
podman compose up -d
```

On startup:

- **`db-init`** waits for MariaDB to accept connections, then creates/refreshes
  the read-only `exporter` DB user from `MYSQL_EXPORTER_PASSWORD` (idempotent).
- **`nc-init`** waits for Nextcloud to report installed, ensures `nextcloud.log`
  exists (so Alloy tails a file, not an auto-created dir), enables `serverinfo`,
  and sets its token from `NC_EXPORTER_TOKEN` (idempotent). It runs `occ` as
  uid 1000 — the `config.php` owner on the drvfs mount.

> **Fresh install:** if you haven't finished the Nextcloud setup wizard yet,
> `nc-init` can't set the token (no install to configure). It exits cleanly with
> a note; just re-run `podman compose up -d nc-init` once the wizard is done.

> **Requires a compose provider that supports `depends_on` conditions**
> (`service_healthy` / `service_completed_successfully`) — modern `podman compose`
> (docker-compose v2 provider, or podman-compose ≥ 1.0.6). If yours doesn't, the
> equivalent manual commands are in [Re-running the init steps manually](#re-running-the-init-steps-manually).

**4. Verify:**

```powershell
podman logs nextcloud-db-init         # should end "exporter'@'%' ready."
podman logs nextcloud-app-init        # should end "serverinfo token set..."
# Prometheus scrape health — every target should be "up":
#   https://<NC_DOMAIN>/grafana/  ->  Explore -> Prometheus -> `up`
# Logs flowing — pick a container:
#   Explore -> Loki -> {container="nextcloud-app"}
```

### Re-running the init steps manually

The init containers are just running these; use them if your compose provider
doesn't support `depends_on` conditions, or to fix things without a full `up`:

```powershell
# DB exporter user (equivalent of db-init). Use your MYSQL_EXPORTER_PASSWORD:
podman exec -i nextcloud-db sh -c 'exec mariadb -u root -p"$MYSQL_ROOT_PASSWORD"' <<'SQL'
CREATE USER IF NOT EXISTS 'exporter'@'%' IDENTIFIED BY '<MYSQL_EXPORTER_PASSWORD>' WITH MAX_USER_CONNECTIONS 3;
ALTER USER 'exporter'@'%' IDENTIFIED BY '<MYSQL_EXPORTER_PASSWORD>';
GRANT PROCESS, REPLICATION CLIENT, SLAVE MONITOR, SELECT ON *.* TO 'exporter'@'%';
FLUSH PRIVILEGES;
SQL

# Nextcloud serverinfo token (equivalent of nc-init). Use your NC_EXPORTER_TOKEN:
podman exec --user 1000 nextcloud-app php occ config:app:set serverinfo token --value "<NC_EXPORTER_TOKEN>"
podman exec --user 1000 nextcloud-app sh -c 'touch /var/www/html/nextcloud.log'
```

Or just re-run a single init service: `podman compose up -d db-init nc-init`.

### Dashboards

Five dashboards are **provisioned automatically** (Grafana → Dashboards →
**Nextcloud** folder) — no manual import, and they survive recreates because the
JSON files are the source of truth:

| Dashboard              | UID             | Shows                                                        |
| ---------------------- | --------------- | ----------------------------------------------------------- |
| Containers (cAdvisor)  | `nc-containers` | Per-container CPU / memory / network / disk — bottleneck lens |
| Host (node-exporter)   | `nc-host`       | Host CPU, memory, load, disk I/O, filesystem usage           |
| MariaDB                | `nc-mariadb`    | Connections, query & slow-query rate, InnoDB buffer pool     |
| Nextcloud (app)        | `nc-nextcloud`  | Users, active users, files, shares, free space, app updates  |
| Logs (Loki)            | `nc-logs`       | Log volume by container, Nextcloud errors, live log tail     |

You can edit them in the UI, but changes revert on restart unless you also update
the JSON in `dashboards/` (edit → dashboard **Settings → JSON Model** → copy back
into the file). To tweak a panel permanently, change the JSON.

> The dashboards reference the datasources by fixed UID (`prometheus`, `loki`,
> set in `grafana-datasources.yaml`) — keep those UIDs stable or the panels break.

### Retention & tuning

- **Logs = 24h**: `retention_period` in `loki-config.yaml` (compactor enforces it).
- **Metrics = 30d**: `--storage.tsdb.retention.time=30d` on the `prometheus`
  service in `compose.yaml`. Bump it for longer bottleneck/capacity history.
- Images are pinned to `:latest` to match the existing `grafana-oss` line; pin to
  explicit versions before this leaves "works on my box" territory.

### Troubleshooting monitoring

| Symptom                                                    | Likely cause / fix                                                                                                   |
| --------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Loki target/logs empty, Alloy restarting                  | Podman socket not reachable. Check `PODMAN_SOCK` path and that `podman.socket` is active (step 2).                    |
| Alloy created a **directory** named `nextcloud.log`       | The file didn't exist at first `up`. Remove the dir, `touch` the file (step 5), `podman compose up -d alloy`.        |
| `mariadb` target down, `Access denied for 'exporter'`     | DB user missing or password mismatch. Re-run step 3; ensure it matches `MYSQL_EXPORTER_PASSWORD`.                     |
| `nextcloud` target down, 401/403                          | Token mismatch. Re-run step 4 so `serverinfo token` equals `NC_EXPORTER_TOKEN`.                                       |
| `nextcloud` target error about trusted domain             | Add `'nextcloud-app'` to `trusted_domains` in `config.php`, or the exporter can't reach the app by service name.      |
| `cadvisor` metrics sparse under rootless podman           | Known rootless limitation; node/mariadb/nextcloud exporters still cover the important numbers.                        |

## Everyday operations

```powershell
podman compose up -d                 # start (or apply changes)
podman compose down                  # stop and remove containers (volumes kept)
podman compose ps                    # status
podman compose pull; podman compose up -d   # update images
podman logs -f nextcloud-app         # follow app logs
podman logs -f caddy-proxy           # follow proxy/tailscale logs
```

### Running `occ` (Nextcloud admin CLI)

`occ` refuses to run unless it is executed as **the user that owns
`config/config.php`**. Which uid that is depends on the storage:

- **Current `/mnt/f` (drvfs) setup:** the Windows mount stamps every file as owned by
  the WSL user, uid **`1000`**, regardless of who wrote it — so run `occ` with
  **`--user 1000`**.
- **Future Linux-attached drive:** files are owned by `www-data` (named volumes, or a
  bind mount with `keep-id:uid=33,gid=33`) — so it becomes **`--user www-data`**.

If you get `Console has to be executed with the user that owns the file config/config.php`,
the message prints the correct owner id — use that. All examples below use `--user 1000`
for the current setup; swap to `--user www-data` after migrating.

```powershell
podman exec --user 1000 nextcloud-app php occ status
podman exec --user 1000 nextcloud-app php occ app:list
```

## Maintenance mode

Enable maintenance mode before upgrades, backups, or DB surgery. It blocks all
client access and shows a maintenance page.

**Enter maintenance mode:**

```powershell
podman exec --user 1000 nextcloud-app php occ maintenance:mode --on
```

**Exit maintenance mode:**

```powershell
podman exec --user 1000 nextcloud-app php occ maintenance:mode --off
```

**Check current state:**

```powershell
podman exec --user 1000 nextcloud-app php occ maintenance:mode
```

> If Nextcloud is stuck in maintenance mode and `occ` is unavailable, set
> `'maintenance' => false,` directly in `${DATA_ROOT}/data/config/config.php`.

### Related maintenance commands

```powershell
# After restoring files or editing on disk, rescan the file cache:
podman exec --user 1000 nextcloud-app php occ files:scan --all

# Apply pending DB schema changes / add missing indices:
podman exec --user 1000 nextcloud-app php occ db:add-missing-indices
podman exec --user 1000 nextcloud-app php occ maintenance:repair
```

## Backups

Do backups with maintenance mode **on** for consistency.

```powershell
# 1. Enter maintenance mode
podman exec --user 1000 nextcloud-app php occ maintenance:mode --on

# 2. Dump the database
podman exec nextcloud-db sh -c 'exec mariadb-dump -u root -p"$MYSQL_ROOT_PASSWORD" nextcloud' > backup-nextcloud-db.sql

# 3. Back up the data dir (host side): copy ${DATA_ROOT}/data elsewhere

# 4. Exit maintenance mode
podman exec --user 1000 nextcloud-app php occ maintenance:mode --off
```

## Notes & gotchas

- **Tailscale node identity is persisted in the `caddy-config` volume** (`/config`).
  Do not delete it, or Caddy re-logs into the tailnet and consumes the auth key again.
  Prefer a **reusable** auth key so a re-login can't brick the stack.
- **`config.php` is written once, at install.** Changing `MYSQL_HOST`, `NC_DOMAIN`,
  trusted domains, etc. in `.env` afterwards has no effect — edit
  `${DATA_ROOT}/data/config/config.php` instead (`dbhost`, `trusted_domains`,
  `overwrite.cli.url`, `overwritehost`).
- **`TRUSTED_PROXIES=10.0.0.0/8`** matches Podman's network range (Podman uses `10.x`,
  not Docker's `172.16/12`). If Nextcloud shows wrong URLs or redirect loops, verify
  Caddy's container IP falls in this range (`podman inspect caddy-proxy`).
- **MariaDB on the Windows drive** (`${DATA_ROOT}/db`) can be fragile under load; a
  Linux-side named volume is safer if you hit corruption.
- **`occ` user is a drvfs artifact.** On `/mnt/f`, files are owned by uid `1000` (the WSL
  mount user), not `www-data` (33), so `occ` must run as `--user 1000`. Apache still
  serves fine as `www-data` because drvfs fakes permissions. After moving to a Linux
  filesystem this reverts to `--user www-data`. See [Migrating to a Linux drive](#running-occ-nextcloud-admin-cli).

## Troubleshooting

| Symptom                                                                                | Likely cause / fix                                                                                                                    |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `500 Internal Server Error` on every page                                              | Check `${DATA_ROOT}/data/nextcloud.log`. Common: DB unreachable — verify `dbhost` in `config.php` is `nextcloud-db`.                  |
| `getaddrinfo for db failed`                                                            | Stale `'dbhost' => 'db'` in `config.php`; change to `nextcloud-db`.                                                                   |
| `tsnet.Up: invalid key ... not valid`                                                  | Auth key expired/consumed. Delete the stale node, generate a new **reusable** key, ensure `/config` (`caddy-config` volume) persists. |
| Node registers as `nextcloud-1`                                                        | Old `nextcloud` machine still exists in the tailnet — delete it in the admin console.                                                 |
| Caddy: `module not registered: tls.get_certificate.tailscale`                          | Wrong image — must be `ghcr.io/tailscale/caddy-tailscale`, not stock `caddy`.                                                         |
| `occ`: `Console has to be executed with the user that owns the file config/config.php` | Run `occ` as the owner uid the message reports — `--user 1000` on `/mnt/f`, `--user www-data` on a Linux fs.                          |
