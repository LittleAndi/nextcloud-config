# Nextcloud on Podman (Tailscale + Caddy)

Self-hosted Nextcloud reachable over a private Tailscale network, fronted by Caddy
(with the embedded [`caddy-tailscale`](https://github.com/tailscale/caddy-tailscale)
plugin for TLS + tailnet binding), backed by MariaDB, plus Grafana on a subpath.

## Architecture

```
Tailnet client ──HTTPS──> caddy-proxy (Tailscale node "nextcloud")
                              ├── /*         ──> nextcloud-app:80  ──> nextcloud-db:3306
                              └── /grafana/* ──> grafana:3000
```

- **caddy-proxy** — Caddy with Tailscale built in. Joins the tailnet as `${TS_HOSTNAME}`,
  fetches TLS certs from Tailscale's CA, and binds to the tailnet IP.
- **nextcloud-app** — Nextcloud (Apache/PHP).
- **nextcloud-db** — MariaDB.
- **grafana** — served from `/grafana/`.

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
