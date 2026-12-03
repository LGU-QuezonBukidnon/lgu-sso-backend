# lgu-sso-backend

Laravel 12 authentication API for the LGU platform. It owns employee accounts, application access, and single sign-on (SSO). Public registration grants only Standard access to LGU Connect and Guest access to other selected public applications. Super administrators manage elevated access.

## Request accounting and optional counter storage

The optional [bounded batch authorization contract](docs/batch-authorization.md)
adds fresh per-item decisions and a successful client-secret comparison memo.
Both features default off and require explicit application and work budgets.

Successful `/api/v1/sso/authorize` and `/api/v1/sso/validate` requests produce one audit event with the verified employee, application, method, path and response status. Rejected checks remain audited without trusting a submitted employee identity. Tokens and client secrets are not audit metadata. Current token, employee, password-setup and application-grant checks still run on every request; an audit event is not an authorization cache.

`SSO_APP_RATE_LIMIT_STORE` optionally selects a configured Laravel cache store for **application rate counters only**. When unset, the original framework limiter and existing counters are used. For example, `SSO_APP_RATE_LIMIT_STORE=redis` selects `cache.stores.redis`. Login and registration continue using their original framework limiter; setting this option does not change their store, thresholds or counter state. A selected store failure is not allowed to fall back to an empty budget or grant access.

This selector does not provision Redis or install a client. Before enabling Redis, supply a compatible PhpRedis extension (or explicitly installed/configured Predis), a dedicated secured Redis connection/key namespace, and an appropriate memory/persistence policy. The current Dockerfile does not install PhpRedis. Keep the option unset until a separately validated runtime supports it. Do not point SSO at a consumer's Redis without isolation and capacity planning.

Changing stores does not migrate counters. A future approved cutover must preserve active counters and remaining TTLs or drain the existing 60-second application window before accepting traffic on the new store. Rollback has the same consideration. Do not clear the default cache or login counters. Moving counters does not raise per-application limits, cache authorization, or guarantee strict atomic admission: the existing check-and-hit framework behavior remains unchanged. Capacity and concurrency must be measured before changing production limits.

Registration choices and submissions have distinct throttle keys: 60 choice loads/minute and five submissions/minute. Loading choices no longer consumes submission attempts. Both limits remain scoped by the framework's request identity. Introducing these prefixes creates new registration keys; an approved release must account for the old one-minute window when switching. Account login protection remains five failed attempts/account and twenty/IP within fifteen minutes, and is independent of these keys and application budgets.

Employee creation requires region, province, city/municipality and barangay names. Street address (`residence`), house/lot number, block and building/floor are optional; omitted or cleared street details are returned as `null`. Administrative partial updates preserve omitted location fields and reject blank supplied location names. The October 15 nullable-residence migration preserves existing data. An image rollback retains that permissive column; do not reverse the migration without reviewing null or long addresses first.

The companion [lgu-sso-portal](../lgu-sso-portal/README.md) provides login and administration. Both repositories are built from the [workspace Compose files](../docker-compose.yml).

## Local Docker stack

Run these commands from the `lgu-dev` workspace root. The current `docker-compose.yml` uses the renamed repository directories. Its service names remain `lgu-sso` and `lgu-sso-ui` for compatibility.

| Service | Local HTTPS URL | Purpose |
| --- | --- | --- |
| `lgu-sso` | `https://sso.lgu.lan` | Laravel API |
| `lgu-sso-ui` | `https://sso-portal.lgu.lan` | Next.js portal |

The local stack requires its existing Traefik proxy, `dev-net` network, MySQL service, DNS entries, and a trusted certificate covering these hosts. Laravel reaches MySQL at `mysql:3306`. The portal reaches the API at `http://lgu-sso:8000/api/v1` inside Docker.

```sh
docker compose build lgu-sso lgu-sso-ui
docker compose up -d --no-build lgu-sso lgu-sso-ui
docker compose ps lgu-sso lgu-sso-ui
curl --fail --silent --show-error https://sso.lgu.lan/up
curl --fail --silent --show-error https://sso-portal.lgu.lan/login > /dev/null
```

The backend loads `lgu-sso-backend/.env`, then Compose overrides local URL, database, session, and cookie settings. Its entrypoint runs migrations. It seeds only when `SSO_AUTO_SEED=true` is set in that local file and the employee table is empty. That seed contains demo credentials, so use it only with disposable local data. Leave automatic seeding off for an existing database.

Central cookies are host-only, Secure, and HttpOnly. The production portal uses `__Host-portal_session`. Consumers use authorization-code exchange and do not receive central cookies. OPTS and Chat are retired from the active stack; their source/data remain available for rebuilding. See the [integration contract](../lgu-sso-portal/LGU-SSO-INTEGRATION-GUIDE.md).

The authorization-code exchange returns `expires_in` as seconds for a finite token lifetime, or JSON `null` when the configured JWT lifetime is unlimited and the token has no `exp` claim. A null lifetime does not grant indefinite application access: consumers must enforce their own bounded sessions and continue checking current authorization and revocation. Missing, zero, negative, or malformed expiry values are not the null contract.

The September 29 migration revokes old sessions once to retire the shared-cookie contract. Users must sign in again. This is an intentional migration effect and cannot be reversed by restoring revoked credentials.

Connect desktop sessions can use a scoped SSO grant. Each edition requires a separate authority installation. See [Connect desktop authorization](docs/developer-desktop-authority.md).

## Production Docker stack

Production uses [docker-compose.prod.yml](../docker-compose.prod.yml), separately from the local stack and its volumes. It includes MySQL 8.4, PHP-FPM, Nginx, the portal, a TLS proxy, and a scheduled database and storage backup service. The application images use non-root users. MySQL uses a restricted `lgu_sso` account. The backend runs with `APP_ENV=production`, `APP_DEBUG=false`, and `SSO_AUTO_SEED=false`.

Choose real, trusted hostnames before deploying. Set `SSO_API_HOST` and `SSO_PORTAL_HOST`. Central cookies remain host-only; a shared parent domain is not required. Include the portal in `SSO_ALLOWED_ORIGINS`. Supply a certificate covering the API and portal hosts. Do not reuse the `.lan` hosts or development certificate in a shared deployment.

Create a private Compose environment file outside the repositories. Replace every placeholder with the deployment's actual value. Paths must be absolute and point to readable files. Generate independent random values for the Laravel `APP_KEY`, JWT secret, database passwords, and TLS key. Restrict the environment and secret files to authorized operators.

```dotenv
SSO_STACK_NAME=lgu-sso-production
SSO_API_HOST=<api-host>
SSO_PORTAL_HOST=<portal-host>
SSO_ALLOWED_ORIGINS=https://<portal-host>
# Only when migrating old shared cookies:
SSO_LEGACY_COOKIE_DOMAIN=.<former-shared-parent-domain>
SSO_APP_KEY_FILE=/secure/path/app-key
SSO_JWT_SECRET_FILE=/secure/path/jwt-secret
SSO_DB_PASSWORD_FILE=/secure/path/db-password
SSO_DB_ROOT_PASSWORD_FILE=/secure/path/db-root-password
SSO_TLS_CERT_FILE=/secure/path/tls-cert.pem
SSO_TLS_KEY_FILE=/secure/path/tls-key.pem
```

The `APP_KEY` file must contain a Laravel key in `base64:` format. The TLS certificate and key must match. HTTPS binds to port 443 by default; set `SSO_HTTPS_BIND_IP` and `SSO_HTTPS_PORT` if needed. Retain the `APP_KEY` and JWT secret securely for restores. Changing them invalidates encrypted values and active sessions.

Set `env_file` to the absolute path of your private environment file:

```sh
env_file=/secure/path/sso-production.env
docker compose --env-file "$env_file" -f docker-compose.prod.yml config --quiet
docker compose --env-file "$env_file" -f docker-compose.prod.yml build
docker compose --env-file "$env_file" -f docker-compose.prod.yml up -d --no-build
docker compose --env-file "$env_file" -f docker-compose.prod.yml ps
```

The backend migrates on startup. Take a verified backup before applying an image with migrations. For repeatable deployments and rollbacks, pin `SSO_BACKEND_IMAGE`, `SSO_WEB_IMAGE`, and `SSO_PORTAL_IMAGE` to immutable, tested image tags. The portal's browser requests use a same-origin server route; its server receives `SSO_API_URL` at runtime.

### First administrator and credential rotation

Production never runs demo seeders. `sso:bootstrap-admin` works only when both employee and application tables are empty. Store a new administrator password and a distinct portal client secret in files under a private host directory. The password must be 20 to 72 bytes; the client secret must be 32 to 72 bytes. Do not put either value on the command line.

This shell helper mounts that directory read-only for a one-shot PHP process. It loads the Compose secrets without printing them:

```sh
bootstrap_dir=/secure/path/sso-bootstrap
sso_cli() {
  docker compose --env-file "$env_file" -f docker-compose.prod.yml run --rm --no-deps \
    --user 0 -v "$bootstrap_dir:/run/bootstrap:ro" --entrypoint sh \
    sso-backend -lc '
      export APP_KEY="$(cat /run/secrets/app_key)"
      export JWT_SECRET="$(cat /run/secrets/jwt_secret)"
      export DB_PASSWORD="$(cat /run/secrets/db_password)"
      exec php artisan "$@"
    ' sh "$@"
}

sso_cli sso:bootstrap-admin \
  --first-name='<first-name>' --last-name='<last-name>' \
  --email='<email-address>' --birthday='YYYY-MM-DD' \
  --civil-status='single' --residence='<residence>' \
  --nationality='<nationality>' \
  --portal-redirect-uri='https://<portal-host>/login' \
  --password-file=/run/bootstrap/admin-password \
  --client-secret-file=/run/bootstrap/portal-client-secret
```

Replace the identity fields and HTTPS portal host before running the command. Record the returned username and client ID. At first login, the administrator must change the initial password. Administrators can create accounts in the portal. Public self-registration also lets anyone who can reach the registration page create an account and select applications. The backend assigns LGU Connect Standard and other selected applications Guest; Admin App Management System is never selectable. Only a superadministrator can change application roles.

Rotate any administrator password or client secret carried forward from local seed data before sharing that environment. These commands read replacement values from files and do not print them:

```sh
sso_cli sso:rotate-admin-password '<admin-username>' \
  --password-file=/run/bootstrap/new-admin-password
sso_cli sso:rotate-app-secret '<client-id>' \
  --secret-file=/run/bootstrap/new-client-secret
```

Password rotation revokes the administrator's sessions. After rotating an application secret, update the matching consumer configuration and restart it. Keep separate credentials for each rebuilt consumer. Register each consumer's exact HTTPS callback before testing browser redirects.

### Backup, restore, and rollback

The `backup` service writes a compressed MySQL dump and matching `storage/app` archive on startup. It repeats at `SSO_BACKUP_INTERVAL_SECONDS`, which defaults to one day. The `mysql-backups` volume is separate from database and application storage. Retention defaults to 14 days. Check service health and logs. Copy a chosen SQL and storage pair to protected storage outside this Docker host. An on-host volume alone is not a disaster recovery copy.

```sh
dc() { docker compose --env-file "$env_file" -f docker-compose.prod.yml "$@"; }
dc ps backup
dc logs --tail=30 backup
dc exec -T backup sh -lc 'ls -lh /backups/lgu-sso-*.sql.gz /backups/lgu-sso-storage-*.tar.gz'
```

Restore a SQL and storage pair with the same timestamp. Verify the archives first and restore them to an isolated stack as a rehearsal. To replace production data, keep MySQL running but stop the writer services. The following commands delete the current database and `storage/app`. Set `stamp` to an existing backup timestamp and `restore_dir` to a private host directory.

```sh
stamp=YYYYMMDDTHHMMSSZ
restore_dir=/secure/path/sso-restore
mkdir -p "$restore_dir"
dc cp "backup:/backups/lgu-sso-${stamp}.sql.gz" "$restore_dir/"
dc cp "backup:/backups/lgu-sso-storage-${stamp}.tar.gz" "$restore_dir/"
gzip -t "$restore_dir/lgu-sso-${stamp}.sql.gz"
tar -tzf "$restore_dir/lgu-sso-storage-${stamp}.tar.gz" > /dev/null
dc stop backup sso-portal sso-web sso-backend
dc exec -T mysql sh -lc '
  export MYSQL_PWD="$(cat /run/secrets/db_root_password)"
  mysql -h 127.0.0.1 -u root -e "DROP DATABASE IF EXISTS lgu_sso; CREATE DATABASE lgu_sso;"
'
set -o pipefail
gzip -dc "$restore_dir/lgu-sso-${stamp}.sql.gz" |
  dc exec -T mysql sh -lc '
    export MYSQL_PWD="$(cat /run/secrets/db_root_password)"
    exec mysql -h 127.0.0.1 -u root lgu_sso
  '
dc run --rm --no-deps --user 0 \
  -v "$restore_dir/lgu-sso-storage-${stamp}.tar.gz:/run/restore/storage.tar.gz:ro" \
  --entrypoint sh sso-backend -lc '
    rm -rf /app/storage/app
    tar -xzf /run/restore/storage.tar.gz -C /app/storage
    chown -R laravel:laravel /app/storage/app
  '
dc up -d --no-build
dc ps
```

Use the same image versions that produced the backup when restarting. Check service health, login, and consumer callbacks after the restore. Do not start a newer image that would migrate the restored schema until its release is intended.

For an image rollback without restoring data, set the three image variables to the previous immutable tags and run `dc up -d --no-build`. If the release changed the schema, restore its matching SQL and storage backup before starting those images. A code-only rollback does not reverse migrations.

### Validation

```sh
dc ps
curl --fail --silent --show-error 'https://<api-host>/up'
curl --fail --silent --show-error 'https://<portal-host>/login' > /dev/null
dc logs --tail=50 sso-backend sso-web sso-portal tls backup
```

With an administrator account, verify login, forced first password change, employee creation, application grants, and logout. For each consumer, verify that the portal returns a short-lived `code` and original `state` to the exact callback. The consumer server must exchange the code once through `POST /api/v1/sso/exchange` with its client ID and secret. A consumed or expired code must fail. Verify sign-in through the portal with two separately registered clients, token isolation, grant revocation, and both logout actions.

## Office server deployment

The office server at `192.168.32.15` uses the existing Nginx ingress with a separate SSO Compose project. The Portal is `https://sso.lguquezon.local`; the API is `https://api.sso.lguquezon.local`. Both DNS records must point to the office server. The API hostname requires the dedicated certificate generated by `docker/issue-office-certificate.sh`; the existing `*.lguquezon.local` certificate does not cover it.

Copy `docker/office-compose.yml` as `/home/mis-ubuntu-1/lguquezon/sso/docker-compose.yml` and copy `docker/backup.sh` alongside it. Keep `.env` image selections, `secrets/`, `backups/`, and `tls/` in that private directory. Set `SSO_BACKEND_IMAGE`, `SSO_WEB_IMAGE`, and `SSO_PORTAL_IMAGE` to images built from recorded full commit SHAs. The Dockerfiles provide `production-app`, `production-web`, and the portal's default target. Build the portal with its API URL set to `https://api.sso.lguquezon.local/api/v1` and mock mode disabled.

Use independent secret files named `app-key`, `jwt-secret`, `db-password`, and `db-root-password`. Keep the deployment and secrets directories mode `0700`. Compose mounts the secret files read-only; mode `0444` on each file inside that private directory lets the non-root PHP process read its explicitly mounted secrets. Never copy local credentials. Bootstrap the first administrator using the command above, with the portal callback `https://sso.lguquezon.local/login`.

Create `lgu-sso-ingress`, attach the existing proxy to it, and persist that network attachment in the proxy's Compose file. Only `sso-web` and `sso-portal` join this ingress. SSO's MySQL stays on its own internal network and volume. After the new services are healthy, install the certificate and append `docker/office-proxy.conf` to the existing Nginx configuration. Run `nginx -t` before a graceful reload. Existing application services do not need recreation. Reload Nginx after later SSO service recreations so it resolves their current container addresses.

Before activation, retain an off-host copy of the original proxy configuration, its Compose file, and the SSO release manifest. After bootstrap, copy the SQL/storage backup and recovery secrets to private off-host storage and rehearse restoration in a disposable database. Daily backups remain in the server's private `backups/` directory; an operator must also copy backups off-host. A manual release is supported; no CI job is given production Docker access.

To roll back this initial installation, restore the saved proxy configuration and reload Nginx, then stop the SSO Compose project without deleting its volumes. For later releases, select the previous immutable images, restore the matching database/storage backup when required, and verify the authentication contract before activation.

## API overview

| Area | Main routes |
| --- | --- |
| Authentication | `POST /api/v1/auth/login`, `GET /api/v1/auth/me`, `POST /api/v1/auth/logout`, `POST /api/v1/auth/change-password` |
| Administration | `/api/v1/employees`, `/api/v1/applications`, `/api/v1/audit`, `/api/v1/stats/dashboard` |
| SSO | `POST /api/v1/sso/validate-redirect`, `POST /api/v1/sso/code`, `POST /api/v1/sso/exchange`, `POST /api/v1/sso/validate`, `POST /api/v1/sso/authorize` |

The portal sends authenticated API requests through its same-origin `/api/sso-backend/*` route. Consumer servers use the internal Docker API URL or the trusted public API URL. See the [portal runbook](../lgu-sso-portal/README.md) for browser session details.

## Consumer directory

Directory lists support optional `office_id` and `position_id` filters before pagination. Search matches name parts, office names/abbreviations and position titles within the requesting application's current grants. Filtered responses acknowledge ID filters with `meta.filters_applied: true`; consumers must verify that acknowledgment before displaying filtered results. See the contract below for validation and compatibility behavior.

Role-aware colleague discovery uses `GET /api/v1/sso/directory` and current recipient lookup uses `GET /api/v1/sso/directory/{uuid}`. Both require confidential application credentials and explicit role filters. See the [directory contract](docs/consumer-directory.md) for search, pagination, response fields, and revocation boundaries. The legacy `/sso/employees` response remains unchanged. Directory users include stable office and position references plus the current position title. `GET /api/v1/sso/offices` and `/api/v1/sso/positions` provide searchable, paginated active reference lists; append `/{id}` for current or historical metadata. Names and abbreviations stay separate. Apply the October 14 reference seeders explicitly after a backup; see the contract for local curl examples and data reconciliation.

### Office administration

The portal's Offices page uses the same office records as consumer reference and employee endpoints. All management routes require an active central SSO session, completed password setup, and a current `super_administrator` grant on the active **Admin App Management System** application. Application credentials or consumer bearer tokens cannot administer offices.

| Method and route | Behavior |
| --- | --- |
| `GET /api/v1/offices` | Active offices by default; `include_inactive=1` includes inactive offices for administration. |
| `GET /api/v1/offices/{id}` | Office details, including inactive offices. |
| `POST /api/v1/offices` | Creates an active office from `name` and `abbreviation`; returns 201. |
| `PUT /api/v1/offices/{id}` | Updates supplied `name`, `abbreviation`, or boolean `is_active`; returns 200. Omitted fields stay unchanged. |

Responses contain `data: {id, name, abbreviation, is_active}`. Names and abbreviations are trimmed, required when supplied, and unique without regard to case, including inactive offices. Maximum lengths are 255 and 20 characters respectively. Invalid fields return 422 with field errors. New offices start active; omit `is_active` from creation requests. Successful mutations and their audit records are committed together.

`/portal/offices` always remains active-only, even with `include_inactive=1`. After a management update, subsequent `/sso/offices` and employee-directory reads return current names and abbreviations. Deactivation removes an office from active lists while preserving its ID, assigned employees, and `/sso/offices/{id}` historical lookup. Reactivation returns it to active lists. Consumers that copy directory data must refresh their local copies; no synchronization push is sent. This feature requires no schema change or seeder run. Do not rerun the canonical office seeder to deploy office administration because it can overwrite managed office data.

### Position administration

The portal's Positions page manages the same records used by `GET /api/v1/sso/positions`, its historical detail route, and employee position references. It requires the same current central SSO super-administrator boundary as Offices. Application credentials and consumer bearers cannot write.

| Method and route | Behavior |
| --- | --- |
| `GET /api/v1/positions` | Active positions by default; `include_inactive=1` includes inactive positions. |
| `GET /api/v1/positions/{id}` | Position details, including inactive records. |
| `POST /api/v1/positions` | Creates an active position from `title`; returns 201. |
| `PUT /api/v1/positions/{id}` | Updates supplied `title` or boolean `is_active`; returns 200. |

Responses contain `data: {id, title, is_active}`. The title is trimmed, required when supplied, case-insensitively unique including inactive positions, and at most 255 characters. Invalid values return 422 with field errors. Creation omits `is_active`; new positions start active. Writes and audit records commit together. Self-service `/portal/positions` always remains active-only even when a caller supplies `include_inactive=1`. Deactivation preserves the ID, employee assignments, and consumer historical detail lookup. Subsequent consumer and employee-directory reads show current titles and status. No schema migration, import, or seeder run is needed. The supplied October 8 export's 306 decoded titles match the existing seeder exactly.

The administration pages export current Offices and Positions records to CSV, including inactive rows and stable IDs. Search and status filters do not narrow export. The CSVs contain reference metadata, not the dated employee counts from the supplied position export.

### Shared profile photos

Employees and SSO super administrators can upload, replace and remove the shared default photo. Applications read it through the confidential directory photo endpoint and may keep a local override. See [photo contract](docs/profile-photos.md).


## Self-registration and password recovery

- `GET /api/v1/auth/registration-options` returns a minimal public catalog of active applications, offices and positions. It excludes credentials, redirects and memberships.
- `POST /api/v1/auth/register` accepts personal/address details, a unique email, a chosen password with confirmation, an optional birthday, optional active office/position and distinct application UUIDs. If supplied, the birthday must be in the past. The password must contain letters and numbers, have at least 8 characters, and fit within 72 UTF-8 bytes. Registration is limited to 5 attempts per minute. It returns the generated username and default grants, without creating a session.
- `POST /api/v1/employees/{uuid}/reset-password` requires a current central superadministrator session. It returns a temporary password once, revokes the employee's existing sessions/codes, and requires a different personal password before protected access. It cannot reset the acting administrator's own account or reactivate an inactive account. Generic employee updates cannot set passwords or the setup flag.

Open self-registration does not verify identity, email ownership or employment. Office and position are self-reported. Consumers continue enforcing their own business permissions. Credentials are excluded from audit metadata; registration and recovery responses are not cacheable.
