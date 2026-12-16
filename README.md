# zw-transfer

Opinionated, SSO-only Docker Compose deployment of [Pingvin Share X](https://github.com/smp46/pingvin-share-x), pre-configured as **ZuidWest Transfer** (Dutch e-mail templates, password login disabled, registration off, 1 TB share size). Defaults can be overridden via `.env`.

## How to use

### Guided install

On a fresh Debian/Ubuntu server with Docker and Docker Compose, pointing DNS for the public hostname at the host, run as `root`:

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/oszuidwest/zw-transfer/main/install.sh)"
```

The installer writes to `/opt/zw-transfer`, prompts for hostname / SMTP / OIDC, starts the stack, and preserves `.env` on re-runs.

### Manual install

```sh
cp .env.example .env
$EDITOR .env
docker compose --env-file .env config
docker compose --env-file .env up -d
```

Fill all blank values in `.env`. For SSO, register an OIDC client with redirect URI `https://<APP_HOSTNAME>/api/oauth/callback/oidc`.

## Conventions

- Working directory: `/opt/zw-transfer/`.
- `docker-compose.yml` is the source of truth: it renders the Pingvin YAML config that Pingvin reads via `CONFIG_FILE` (env vars alone are not enough).
- `.env` carries deployment-specific values (hostname, SMTP, OIDC). To override another default, find its `${VAR:-default}` in `docker-compose.yml` and add `VAR=...` to `.env`. Do not hand-edit `docker-compose.yml`; the installer refreshes it on update.
- Shares expire after at most 3 months (`SHARE_MAX_EXPIRATION`), so "never expires" is not offered. Existing shares keep their expiry.
- Persistent state: `zw-transfer-pingvin-data`, `zw-transfer-caddy-data`, `zw-transfer-caddy-config`.
- Caddy terminates TLS (Let's Encrypt) on 80/443 and proxies to Pingvin on `127.0.0.1:3000`.
- Backend language is Dutch (`general.defaultLanguage`). `patches/email.service.js` (bind-mounted) adds a `{descBlock}` placeholder for the share-recipient e-mail and renders no-expiry shares as `nooit`. It is generated from `patches/email.service.patch` by `scripts/regenerate-email-patch.sh` and refreshed by CI on image bumps.

## Operations

```sh
docker compose ps
docker compose logs -f pingvin
docker compose logs -f caddy
docker compose pull && docker compose up -d
```

Changes to the inline `pingvin_config` in `docker-compose.yml` only take effect on full recreate. Run `docker compose --env-file .env up -d --force-recreate pingvin`; a plain `restart` reuses the previously rendered config file.

Caddy reads `Caddyfile` only at startup, and Compose does not recreate it when only that bind-mounted file changes. After a `Caddyfile` change, run `docker compose --env-file .env up -d --force-recreate caddy`. The installer runs a full `down` and `up`, so a re-run applies both.

Validate before deploying:

```sh
docker compose --env-file .env config
./scripts/validate-pingvin-config.sh .env
```

The validator renders Compose, parses the embedded Pingvin YAML, and checks the type rules that are easy to break: app booleans must stay quoted strings, but `initUser.enabled` / `initUser.isAdmin` must stay real booleans.

## Storage

Uploads land in the `pingvin_data` volume by default. To use S3-compatible storage, set `S3_ENABLED=true` plus the values in `.env.example`. `S3_ENDPOINT` must be a full URL (e.g. `https://s3.eu-central-1.amazonaws.com`). The SQLite database and session state always stay in `pingvin_data`.

Caveats:

- Before upgrading an S3-backed deployment to v2, configure [bucket CORS](https://smp46.github.io/pingvin-share-x/setup/s3/#cors-configuration) for the site's origin. Individual uploads and downloads now use short-lived presigned URLs directly from the browser; ZIP downloads are assembled by the backend.
- Keep the bucket private; public reads would bypass share authorization.
- Enabling S3 does not migrate existing files.
- For Backblaze B2 and some non-AWS providers, set `S3_USE_CHECKSUM=false`.

## Version updates

`.github/workflows/check-pingvin-release.yml` checks for new stable Pingvin Share X **2.x** releases, updates the Compose tag, regenerates `patches/email.service.js`, validates the rendered config, and opens a PR. Major version upgrades are deferred until the deployment and email patch are ready for them.

Regeneration runs `scripts/test-email-patch.cjs` inside the pinned image, without network access, and only replaces the generated file when the tests pass.

## Security

- Containers run with `no-new-privileges`; Caddy drops all capabilities except `NET_BIND_SERVICE`.
- The `Docker Security` workflow scans both images with Trivy (Pingvin: OS + app deps; Caddy: OS only) and uploads SARIF to GitHub Security. Findings are surfaced for review and do not block deployments.
- SSO-only is enforced at both layers: app (`OAUTH_DISABLE_PASSWORD=true`, `SHARE_ALLOW_REGISTRATION=false`, `OAUTH_IGNORE_TOTP=true`) and proxy (Caddy redirects `/auth/signIn` to OIDC, blocks OAuth unlink, TOTP and self-service account edits (`PATCH /api/users/me`, so users cannot change their own display name, username or email; Pingvin sets username and email at the first SSO login and does not sync them afterwards, so only an administrator can change them), adds `X-Robots-Tag: noindex`). Do not change password/registration/TOTP defaults without updating the Caddy policy.
- For mail deliverability, keep DKIM on at the provider and use a strict SPF record (e.g. `v=spf1 mx -all`) for the sending domain.
