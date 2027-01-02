# BVRN Doco-CD controller

One controller for the BVRN VPS, one `app-*` repository per application. The model, secret
handling, cutover and rollback steps are described in the [migration plan](MIGRATION-PLAN.md).

## Host prerequisites

```sh
docker network create proxy       # skip networks that already exist
docker network create prometheus
docker network create grafana
docker volume create doco-cd_data
sudo install -d /opt/doco-cd
sudo install -m 600 secrets.env.example /opt/doco-cd/secrets.env   # first setup only, then fill in
```

- GitHub App key at `/opt/doco-cd/doco-cd.private-key.pem` and `GITHUB_APP_ID` in `secrets.env`.
  Do not also set `GIT_ACCESS_TOKEN`: Doco-CD refuses to start with both.
- Existing HTTPS access to `server01.bvrn.de`; the proxy routes `/doco-cd/` to the gateway.
  Verify the live proxy template supports `VIRTUAL_PATH` and `VIRTUAL_DEST`, the certificate is
  valid and the path is unused before starting. If the hostname already serves a site, confirm
  it has an explicit root route rather than relying on the default server; otherwise adding it
  may break that site. The App webhook URL is
  `https://server01.bvrn.de/doco-cd/v1/webhook`.
- The external volume `nextcloud_nextcloud` must exist (used by monitoring).

Start the first time with `sudo docker compose up -d` in the checkout.

## Updates

Doco-CD updates itself: a change merged into `main` of this repository (for example a Renovate
image bump) is deployed like any app, with a short restart and a rollback if the new version is
unhealthy. This needs the repository in the GitHub App installation and in `poll-config.yml`.
Changes to `/opt/doco-cd/secrets.env` are not in git; apply them with
`sudo git pull && sudo docker compose up -d` in the checkout.

## Secrets mapping

Copy values from the old `.env` files. Single-quote values containing `$` or `#`.

| Old directory / variable | New variable in `secrets.env` |
| --- | --- |
| authentik `PG_PASS` | `AUTHENTIK_PG_PASS` |
| authentik `AUTHENTIK_SECRET_KEY`, `AUTHENTIK_EMAIL__PASSWORD` | unchanged |
| monitoring `GF_AUTH_GENERIC_OAUTH_CLIENT_SECRET`, `COMMUSIC_INFLUXDB_TOKEN`, `NEXTCLOUD_AUTH_TOKEN` | prefixed `MONITORING_` |
| commusic-stats `INFLUXDB_PASSWORD`, `INFLUXDB_TOKEN` | prefixed `COMMUSIC_` |
| limesurvey `LIMESURVEY_DB_PASSWORD`, `LIMESURVEY_ADMIN_PASSWORD` | unchanged |
| limesurvey `MYSQL_ROOT_PASSWORD` | `LIMESURVEY_MYSQL_ROOT_PASSWORD` |
| pretix `POSTGRES_PASSWORD` | `PRETIX_POSTGRES_PASSWORD` |
| pretix `PRETIX_MAIL_PASSWORD` | unchanged |

## Cutover

All entries in `poll-config.yml` start commented out. Migrate one app at a time,
`nginx-letsencrypt-proxy` first: add its repository to the GitHub App installation, deploy it,
then uncomment its entry. The webhook deploys every installed repository, so do not add one
before its cutover. No per-repository webhooks are needed. Check `docker compose ls`: each old project name must equal
`name` in the app's `.doco-cd.yml`, otherwise new, empty volumes are created. Back up first and
never use `down -v`.

Existing named volumes are reused, not renamed or copied, if their actual names match the
target Compose project and volume names. Inspect the running mounts first; see the
[migration plan](MIGRATION-PLAN.md) if names differ. Copy these bind-mounted data directories
into new named volumes before the first deployment:

| Old path | Volume |
| --- | --- |
| `authentik/data` | `authentik_data` |
| `authentik/certs` | `authentik_certs` |
| `authentik/custom-templates` | `authentik_custom_templates` |
| `nginx-letsencrypt-proxy/data/conf.d` | `nginx-letsencrypt-proxy_conf` |
| `nginx-letsencrypt-proxy/data/certs` | `nginx-letsencrypt-proxy_certs` |
| `nginx-letsencrypt-proxy/data/htpasswd` | `nginx-letsencrypt-proxy_htpasswd` |
| `nginx-letsencrypt-proxy/data/acme.sh` | `nginx-letsencrypt-proxy_acme` |

```sh
docker volume create <volume>
docker run --rm -v <volume>:/target -v /old/path:/source:ro alpine cp -a /source/. /target/
```

The ComMusic CSV files also move into a volume, see the
[migration plan](MIGRATION-PLAN.md).

## Notes

- Rocket.Chat uses `bitnamilegacy/mongodb`, as `bitnami/mongodb:6.0` is no longer published.
  It receives no updates; plan a move to the official `mongo` image.
