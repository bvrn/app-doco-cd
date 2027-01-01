# BVRN migration plan: bind mounts to named volumes, manual Compose to Doco-CD

This is a plan, not a record of server changes. The repositories are prepared locally and on
GitHub; the server's actual project names, volumes, paths and versions must be checked before
cutover. Commands below run on the VPS in one `bash` shell. Set these first and adjust `OLD`:

```sh
set -o pipefail                         # fail if a database dump in a pipeline fails
export OLD=/path/to/old/compose-dirs     # parent of authentik/, monitoring/, ...
export CTRL=/opt/doco-cd/app-doco-cd     # controller checkout
export BACKUP=/root/bvrn-backup
export APPS="nginx-letsencrypt-proxy linkstack limesurvey authentik commusic-stats monitoring rocket-chat pretix jitsi-meet"
sudo install -d -m 700 $BACKUP
```

`install -d` creates a directory (like `mkdir -p`); `-m 700` makes the backup directory private.
The other `install -d` commands prepare directories, and `install -m 600` copies the GitHub App
private key so only its owner can read it. They do **not** install software.

The backup includes database dumps, snapshots of existing named volumes and old app directories.
It is a safety copy in case a copy, upgrade or rollback fails, not a move of the original data.
Check available disk space first and keep a separate off-server backup; a backup on the same
disk alone does not protect against disk loss. Test restores before relying on them.

**Rules:** one app at a time; never `down -v` or `docker volume prune`; keep the old
directories until the observation period ends; **add an app to the GitHub App installation only
at its cutover** (the webhook deploys every installed repo, even one that is commented out in
`poll-config.yml`).

## Phase 0: Repository readiness (before anything runs)

Already done in the app repositories: Authentik's `data`, `certs` and `custom_templates`, and
the nginx proxy's `conf`, `certs`, `htpasswd` and `acme`, are declared as named volumes. The
corresponding old bind-mounted data has **not** yet been copied on the server. Existing database
and application volumes are already declared in the new repositories; see Phase 1 before
assuming their actual names match.

The following changes are **still pending** in the repositories, not server commands:

### 0.1 commusic-stats: imports become a named volume

In `app-commusic-stats/compose.yml`:

```yaml
# importer, replaces /opt/commusic-stats/imports:/imports:ro
      - imports:/imports:ro

# top level
volumes:
  influxdb_data:
  imports:
```

### 0.2 jitsi-meet: `/etc/jitsi` becomes named volumes

Add to `app-jitsi-meet/docker-compose.override.yml`. Entries with the same container path replace
the upstream bind mounts.

```yaml
# below the matching services
  web:
    volumes:
      - web:/config
      - web_crontabs:/var/spool/cron/crontabs
      - transcripts:/usr/share/jitsi-meet/transcripts
  prosody:
    volumes:
      - prosody_config:/config
      - prosody_plugins:/prosody-plugins-custom
  jicofo:
    volumes:
      - jicofo:/config
  jvb:
    volumes:
      - jvb:/config

# top level
volumes:
  web:
  web_crontabs:
  transcripts:
  prosody_config:
  prosody_plugins:
  jicofo:
  jvb:
```

Keep `CONFIG` in `.doco-cd.yml`; the upstream file still references it.

### 0.3 pretix: allow time for the image build

The default deployment timeout is 180 s. Add to `app-pretix/.doco-cd.yml`:

```yaml
timeout: 900
```

### 0.4 Commit and push

Commit and push the three changed app repositories before migration. Until then, the ComMusic
and Jitsi volume-copy instructions in Phase 4 will not match what their Compose files mount.

## Phase 1: Inventory the server (read-only)

```sh
docker compose ls -a
docker volume ls
for c in $(docker ps -q); do
  docker inspect $c --format '{{.Name}}{{range .Mounts}}{{println}}  {{.Type}} {{if .Name}}{{.Name}}{{else}}{{.Source}}{{end}} -> {{.Destination}}{{end}}'
done | sudo tee $BACKUP/mounts-before.txt
```

Stop and fix the repository if any of these differ:

- [ ] Project names equal the `name` in each `.doco-cd.yml` (same as `$APPS`).
- [ ] The config files listed by `docker compose ls` match what the repo deploys. Jitsi must
      include `etherpad.yml`.
- [ ] Every writable bind mount appears in the table in Phase 4.
- [ ] Inspect each running container's actual volume **name and destination** in
      `$BACKUP/mounts-before.txt`, then compare with the target Compose configuration. Do not
      infer the name solely from the old directory or from a Compose project's label.
- [ ] Server copies of Compose files, `nginx.tmpl`, `vhost.d/*`, Grafana/Prometheus/Promtail
      config and pretix config contain nothing that is missing from the repos.

### Existing named volumes: reuse, do not rename

Docker has no volume-rename operation. The intended migration keeps each existing named volume
in place; stopping a stack with `down` (without `-v`) does not delete it. With the same Compose
project name and volume key, Compose normally selects the same `<project>_<key>` volume even
when the Compose files are in a different directory.

| App | Existing keys expected to be reused |
| --- | --- |
| authentik | `database` |
| commusic-stats | `influxdb_data` |
| limesurvey | `db`, `plugins`, `upload`, `config` |
| linkstack | `linkstack_data` |
| monitoring | `grafana-data`, `prometheus-data`; external `nextcloud_nextcloud` |
| pretix | `db`, `app` |
| rocket-chat | `mongodb_data` |

The usual names for the first two are `authentik_database` and
`commusic-stats_influxdb_data`, but verify every actual name and mount destination. The external
`nextcloud_nextcloud` is shared with Nextcloud and must already exist; do not move or delete it.
Jitsi's bind-mounted data and the other paths in Phase 4 are different: those are copied into
**new** named volumes.

If any existing name differs, **stop before cutover**. Either keep the old project name in the
app's Doco-CD configuration, or explicitly map each affected Compose volume to its exact old
name (using `name:` and, where appropriate, `external: true`) and validate the resulting
configuration. If the owner or Compose labels differ, resolve those deliberately before
deployment. Copy into a differently named volume only as a separately planned, stopped-stack
migration with a verified backup. Never start against an accidentally created empty volume.

Check running versions. The repos pin images, and **an older pin than the running version is a
downgrade** that can break the data. Raise the pin in the repo first.

```sh
docker compose -p monitoring exec grafana grafana server -v            # pin 13.4.1
docker compose -p monitoring exec prometheus prometheus --version      # pin v3.17.0
docker compose -p monitoring exec loki loki -version                   # pin 3.7.11
docker compose -p pretix exec app python3 -c 'import pretix; print(pretix.__version__)'  # pin 2026.10.2
docker compose -p linkstack exec linkstack cat /htdocs/version.json    # pin v4.8.8
docker compose -p rocket-chat exec mongodb mongod --version            # bitnamilegacy 6.0
docker compose -p authentik images                                     # pin 2026.8.2
```

## Phase 2: Configure Doco-CD

### 2.1 GitHub and DNS

1. Verify `server01.bvrn.de` already points to this VPS, its HTTPS certificate is valid, and
   `/doco-cd/` is not already in use. Inspect the live nginx configuration: this workspace
   cannot establish what currently serves that hostname. The live proxy must use an nginx
   template supporting `VIRTUAL_PATH` and `VIRTUAL_DEST`; the checked-in template does.
   If this hostname already serves a site, verify that nginx-proxy explicitly routes its `/`
   path to the intended service, rather than relying on a default server. Adding a
   host-specific route can otherwise replace the default handling and break the existing site.
   Resolve that before starting the gateway.
2. Create a GitHub App in the `bvrn` org:
   - Permissions: Contents read, Metadata read, Checks read and write (for `GIT_COMMIT_STATUS`).
   - Webhook URL `https://server01.bvrn.de/doco-cd/v1/webhook`, **Active**, subscribed to push events.
   - Generate a private key.
   - **Do not install it yet.** Each app repo is added to the installation at its cutover
     (Phase 4). Never add `app-doco-cd`, so the controller cannot deploy itself.
3. Create a fine-grained token (owner `bvrn`, Contents read-only, nine app repos). Note its expiry.
4. No per-repository webhooks: the App has one webhook, which covers every repo it is installed on.

The proxy strips `/doco-cd/` and forwards the remaining path to the gateway. Doco-CD receives its
normal `/v1/webhook` endpoint; it does not need a base-path setting for this endpoint. API calls
can similarly use `/doco-cd/v1/api/...`. The optional upstream Swagger UI uses root-relative
paths and is not configured or verified for this prefix.

### 2.2 Host files

```sh
sudo install -d /opt/doco-cd
sudo git clone https://github.com/bvrn/app-doco-cd.git $CTRL
sudo install -m 600 /path/to/app.private-key.pem /opt/doco-cd/doco-cd.private-key.pem
for n in proxy grafana prometheus; do docker network inspect $n >/dev/null 2>&1 || docker network create $n; done
```

The controller container must be able to read the key. It runs as root without capabilities, so a
root-owned file with mode `600` works.

### 2.3 Generate `secrets.env`

This copies the values from the old `.env` files without printing them.

```sh
sudo OLD="$OLD" python3 - <<'EOF'
import os, re, secrets
old, out = os.environ["OLD"], "/opt/doco-cd/secrets.env"

def env(app):
    result = {}
    for line in open(f"{old}/{app}/.env"):
        m = re.match(r"\s*([A-Za-z_]\w*)=(.*)", line.rstrip("\n"))
        if m:
            v = m[2].strip()
            if len(v) > 1 and v[0] == v[-1] and v[0] in "\"'":
                v = v[1:-1]
            result[m[1]] = v
    return result

values = {
    "GITHUB_APP_ID": "",
    "GITHUB_APP_PRIVATE_KEY_FILE": "/run/secrets/doco-cd.private-key.pem",
    "GIT_ACCESS_TOKEN": "",
    "WEBHOOK_SECRET": secrets.token_hex(32),
    "GIT_COMMIT_STATUS": "true",
    "API_KEYS": '[{"key":"%s","role":"full"}]' % secrets.token_hex(32),
    "APPRISE_NOTIFY_URLS": "",
    "ROCKET_CHAT_REG_TOKEN": "",
}
mapping = {
    "authentik": {"PG_PASS": "AUTHENTIK_PG_PASS", "AUTHENTIK_SECRET_KEY": None, "AUTHENTIK_EMAIL__PASSWORD": None},
    "commusic-stats": {k: "COMMUSIC_" + k for k in ("INFLUXDB_PASSWORD", "INFLUXDB_TOKEN")},
    "monitoring": {k: "MONITORING_" + k for k in ("GF_AUTH_GENERIC_OAUTH_CLIENT_SECRET", "COMMUSIC_INFLUXDB_TOKEN", "NEXTCLOUD_AUTH_TOKEN")},
    "limesurvey": {"LIMESURVEY_DB_PASSWORD": None, "LIMESURVEY_ADMIN_PASSWORD": None, "MYSQL_ROOT_PASSWORD": "LIMESURVEY_MYSQL_ROOT_PASSWORD"},
    "pretix": {"POSTGRES_PASSWORD": "PRETIX_POSTGRES_PASSWORD", "PRETIX_MAIL_PASSWORD": None},
    "jitsi-meet": {k + "_PASSWORD": f"JITSI_{k}_PASSWORD" for k in ("JICOFO_AUTH", "JVB_AUTH", "JIGASI_XMPP", "JIBRI_RECORDER", "JIBRI_XMPP")},
}
for app, keys in mapping.items():
    source = env(app)
    for key, new in keys.items():
        if not source.get(key):
            print(f"MISSING: {app}/.env {key}")
        values[new or key] = source.get(key, "")

with os.fdopen(os.open(out, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o600), "w") as f:
    for k, v in values.items():
        if "'" in v:
            print(f"CHECK BY HAND: {k} contains a single quote")
        f.write(f"{k}='{v}'\n" if v else f"{k}=\n")
EOF
sudoedit /opt/doco-cd/secrets.env
```

Then fill in by hand:

| Variable | Value |
| --- | --- |
| `GITHUB_APP_ID` | App ID from the app's settings page |
| `GIT_ACCESS_TOKEN` | Token from 2.1 |
| `WEBHOOK_SECRET` | Generated; paste the same value into the GitHub App |
| `API_KEYS` | Generated; its `key` is used to trigger deployments |
| `APPRISE_NOTIFY_URLS` | Optional, e.g. a `mailtos://` URL |
| `ROCKET_CHAT_REG_TOKEN` | Optional, normally empty |

Store a copy of `secrets.env` in your password manager.

### 2.4 Start the controller

All entries in `poll-config.yml` are commented out and the App is not installed, so this deploys
nothing.

```sh
cd $CTRL
sudo docker compose -p doco-cd config -q
sudo docker compose -p doco-cd up -d
sudo docker compose -p doco-cd ps
sudo docker logs --tail 50 doco-cd
curl -i https://server01.bvrn.de/doco-cd/v1/webhook  # expect 202 "Webhook ignored"
```

Also verify any existing service at `https://server01.bvrn.de/` and its other paths still work.
If the proxy template, host ownership, certificate or route conflicts differ from the
assumptions above, stop and resolve them before enabling the App webhook.

### 2.5 Deploy helper

```sh
read -rsp "Doco-CD API key: " API_KEY; export API_KEY; echo
deploy() {
  sudo docker exec -e API_KEY="$API_KEY" -e APP="$1" doco-cd-webhook-gateway-1 node -e '
    fetch("http://doco-cd:80/v1/api/poll/run?wait=false", {method: "POST",
      headers: {"x-api-key": process.env.API_KEY, "content-type": "application/json"},
      body: JSON.stringify([{url: `https://github.com/bvrn/app-${process.env.APP}.git`, reference: "main"}])
    }).then(async r => console.log(r.status, await r.text()))'
  sudo docker logs -f --since 5s doco-cd    # Ctrl-C when the job has finished
}
```

It uses the internal Docker network, so it also works while the proxy is down.

## Phase 3: Preparation (no downtime)

```sh
sudo install -d /opt/doco-cd/preflight
for a in $APPS; do sudo git clone -q https://github.com/bvrn/app-$a.git /opt/doco-cd/preflight/$a; done

# keep the old locally built images for rollback
docker tag pretix-app pretix-app:pre-migration
docker tag commusic-stats-importer commusic-stats-importer:pre-migration

# validate with the real secrets, then pull and build ahead of time
for a in $APPS; do
  ( cd /opt/doco-cd/preflight/$a
    files=$(sed -n '/^compose_files:/,/^[a-z_]*:/s/^  - /-f /p' .doco-cd.yml)
    c="sudo env CONFIG=/etc/jitsi HTTP_PORT=127.0.0.200:1234 HTTPS_PORT=127.0.0.200:1235 docker compose -p $a --env-file /opt/doco-cd/secrets.env $files"
    echo "== $a"; $c config -q && $c pull --ignore-buildable && $c build )
done
```

Check the image names with `docker image ls` if a `docker tag` fails. Jitsi may warn about unset
`ETHERPAD_*` variables here; Doco-CD gets them from `.doco-cd.yml`.

## Phase 4: Per-app cutover

### What moves

| App | Old path | New volume |
| --- | --- | --- |
| nginx-letsencrypt-proxy | `data/certs` | `nginx-letsencrypt-proxy_certs` |
| nginx-letsencrypt-proxy | `data/acme.sh` | `nginx-letsencrypt-proxy_acme` |
| nginx-letsencrypt-proxy | `data/htpasswd` | `nginx-letsencrypt-proxy_htpasswd` |
| nginx-letsencrypt-proxy | `data/conf.d` | `nginx-letsencrypt-proxy_conf` |
| authentik | `data` | `authentik_data` |
| authentik | `certs` | `authentik_certs` |
| authentik | `custom-templates` | `authentik_custom_templates` |
| commusic-stats | `imports` | `commusic-stats_imports` |
| jitsi-meet | `/etc/jitsi/web` | `jitsi-meet_web` |
| jitsi-meet | `/etc/jitsi/web/crontabs` | `jitsi-meet_web_crontabs` |
| jitsi-meet | `/etc/jitsi/transcripts` | `jitsi-meet_transcripts` |
| jitsi-meet | `/etc/jitsi/prosody/config` | `jitsi-meet_prosody_config` |
| jitsi-meet | `/etc/jitsi/prosody/prosody-plugins-custom` | `jitsi-meet_prosody_plugins` |
| jitsi-meet | `/etc/jitsi/jicofo` | `jitsi-meet_jicofo` |
| jitsi-meet | `/etc/jitsi/jvb` | `jitsi-meet_jvb` |

Not moved: config files that live in git, Docker sockets and the host paths used by monitoring
(`/proc`, `/sys`, `/`, `/var/run`, `/var/lib/docker`). linkstack, limesurvey, pretix,
rocket-chat and monitoring already keep their data in named volumes, which should be reused
without copying or renaming after the Phase 1 checks.

### Helper functions

```sh
# migrate <project> <volume> <absolute source dir>
migrate() {
  local vol="$1_$2"
  sudo test -d "$3" || { echo "missing source $3"; return 1; }
  docker volume inspect $vol >/dev/null 2>&1 && { echo "$vol already exists, check it first"; return 1; }
  docker volume create --label com.docker.compose.project=$1 --label com.docker.compose.volume=$2 $vol >/dev/null
  docker run --rm -v $vol:/target -v "$3":/source:ro alpine sh -ec '
    cp -a /source/. /target/
    sum() { cd $1; find . -type f -exec sha256sum {} + | sort -k2; find . -type l | sort; }
    sum /source >/tmp/a; sum /target >/tmp/b; cmp /tmp/a /tmp/b' && echo "OK $vol"
}

# archive every volume of a stopped project
backup_volumes() {
  for v in $(docker volume ls -q --filter label=com.docker.compose.project=$1); do
    docker run --rm -v $v:/v:ro -v $BACKUP:/b alpine tar czf /b/$v.tar.gz -C /v . && echo "saved $v"
  done
}
```

### Procedure for every app

1. Take the database dump (table below) while the old stack is running.
2. From the old app directory, stop the old stack using its **actual** verified project name
   and Compose file list (never `-v`).
3. `backup_volumes <app>` and `sudo tar czf $BACKUP/<app>-dir.tar.gz -C $OLD <app>`.
   Compare the archived volume names against the inventory: the helper selects volumes by their
   Compose project label, so it does not necessarily include external or differently labelled
   volumes. Back up any missing app-owned volumes explicitly while their writers are stopped;
   coordinate separately with the owner of any shared volume.
4. Run the `migrate` commands for the app.
5. Add `app-<app>` to the GitHub App installation ("Only select repositories"; the first one
   installs the App), then `deploy <app>`.
6. Verify (below). On failure, roll back.
7. Uncomment this app in `poll-config.yml` (Phase 5).

For each dump below, first change into the corresponding old app directory so Compose loads its
original files and `.env`; use the actual project name and any required `-f` options from the
inventory. `sudo tee` writes into the root-only `$BACKUP`. With `pipefail` set as above, stop if
any command fails.

```sh
# authentik
docker compose -p authentik exec -T postgresql sh -c 'pg_dumpall -U "$POSTGRES_USER"' | sudo tee $BACKUP/authentik.sql >/dev/null
# pretix
docker compose -p pretix exec -T db sh -c 'pg_dumpall -U "$POSTGRES_USER"' | sudo tee $BACKUP/pretix.sql >/dev/null
# limesurvey
docker compose -p limesurvey exec -T mysql sh -c 'mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --all-databases' | sudo tee $BACKUP/limesurvey.sql >/dev/null
# rocket-chat
docker compose -p rocket-chat exec -T mongodb mongodump --archive --gzip | sudo tee $BACKUP/rocketchat.archive.gz >/dev/null
# commusic-stats
docker compose -p commusic-stats exec influxdb sh -c 'influx backup /tmp/bk -t "$DOCKER_INFLUXDB_INIT_ADMIN_TOKEN"'
docker compose -p commusic-stats cp influxdb:/tmp/bk ./influx-backup && sudo mv influx-backup $BACKUP/
```

Check that every dump is non-empty before running `down`.

### Order, commands and checks

| # | App | `migrate` commands | Verify |
| --- | --- | --- | --- |
| 1 | nginx-letsencrypt-proxy | see below | All sites answer with the existing certificates; acme-companion log has no errors |
| 2 | linkstack | none | `verein.contact` loads, login works, links present |
| 3 | limesurvey | none | Admin login, surveys and uploads present |
| 4 | authentik | see below | Login, media/logos, LDAP and OAuth clients |
| 5 | commusic-stats | see below | Importer log, data visible in InfluxDB |
| 6 | monitoring | none | Grafana SSO, dashboards, all Prometheus targets up, ComMusic datasource |
| 7 | rocket-chat | none | Login, history, file uploads, send a message |
| 8 | pretix | none | Login with 2FA, events, PDF ticket download, test mail |
| 9 | jitsi-meet | see below | Three participants from different networks, audio/video, Etherpad |

```sh
# 1 nginx (all sites are down until the deploy finishes)
P=nginx-letsencrypt-proxy; D=$OLD/$P/data
migrate $P certs $D/certs; migrate $P acme $D/acme.sh; migrate $P htpasswd $D/htpasswd; migrate $P conf $D/conf.d

# 4 authentik
migrate authentik data $OLD/authentik/data
migrate authentik certs $OLD/authentik/certs
migrate authentik custom_templates $OLD/authentik/custom-templates

# 5 commusic-stats
migrate commusic-stats imports $OLD/commusic-stats/imports

# 9 jitsi-meet (skip a line only if the source directory never existed)
J=jitsi-meet; S=/etc/jitsi
migrate $J web $S/web
migrate $J web_crontabs $S/web/crontabs
migrate $J transcripts $S/transcripts
migrate $J prosody_config $S/prosody/config
migrate $J prosody_plugins $S/prosody/prosody-plugins-custom
migrate $J jicofo $S/jicofo
migrate $J jvb $S/jvb
```

After step 4 or 9 check that nothing still uses a bind mount for data:

```sh
docker ps -q | xargs docker inspect --format '{{.Name}}{{range .Mounts}}{{if eq .Type "bind"}} {{.Source}}{{end}}{{end}}'
```

Expected side effects: pretix users are logged out (Redis is not preserved). The ComMusic
importer re-imports all CSV files on start.

New ComMusic files are added like this from now on:

```sh
docker run --rm -v commusic-stats_imports:/t -v "$PWD":/s:ro alpine cp /s/vereinsstatistik_YYYY-MM-DD.csv /t/
```

## Phase 5: Turn on automation

After each verified app, uncomment its three lines in `poll-config.yml` (polling every 300 s is
the fallback for a missed webhook), commit, push, then:

```sh
cd $CTRL && sudo git pull --ff-only
sudo docker compose -p doco-cd up -d --force-recreate doco-cd
```

`--force-recreate` is needed because the single-file mount otherwise keeps the old file.

The webhook already works for this app since it was added to the installation. Check it on the
first one: push a harmless change and check the App's recent deliveries, the Doco-CD log and the
check run. When all nine apps are migrated, reboot once in a maintenance window and verify all
sites.

## Rollback

```sh
sudo docker compose -p doco-cd stop doco-cd        # stops redeploys
docker compose -p <app> down                       # never -v
# only pretix / commusic-stats:
docker tag pretix-app:pre-migration pretix-app
docker tag commusic-stats-importer:pre-migration commusic-stats-importer
cd $OLD/<app> && docker compose up -d
```

For jitsi add `-f docker-compose.yml -f docker-compose.override.yml -f etherpad.yml`. Before
starting Doco-CD again, remove the repo from the GitHub App installation (suspend the App if it is
the only one) and comment the app out in `poll-config.yml`.

- The old stack reads the old directories. Changes written to the new volumes after cutover
  (uploads, renewed certificates, meeting accounts, CSV files) must be copied back.
- Database volumes are shared by old and new stacks. If a newer image migrated the schema,
  restore the dump or volume archive from `$BACKUP`.

## Cleanup (after two to four weeks)

- Copy `$BACKUP` off the server first, then delete it when no longer needed.
- Remove the old directories, `/etc/jitsi`, `/opt/doco-cd/preflight` and the
  `*:pre-migration` image tags.
- Add regular backups for the named volumes and databases.
