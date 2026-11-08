# Application data permissions audit — 2026-11-08

Reviewed all 268 application manifests and Compose templates. Standardized 437
private data bind mounts under `${APP_DATA_DIR}/data`; corrected 38 app templates.

## Storage and runtime-user rules

- Private persistent files belong in `${APP_DATA_DIR}/data/`, with separate
  subdirectories for services with different owners. Installation files such as
  Compose and `.env` stay outside the data tree.
- Shared libraries and media remain explicit external mounts. Never recursively
  change their ownership as part of installing an app.
- Preserve each image's intended user and root-to-unprivileged startup flow.
  Do not globally force root or UID 1000, and do not use mode 777 as a fix.
- Manifest `uid` and `gid` prepare the private data tree when an app has a fixed
  owner. Database images that initialize as root retain their own ownership setup.
- Named image accounts and configurable user IDs use a short-lived permission
  service on the affected private mount, followed by `service_completed_successfully`.

## Fixed numeric owners

Image-config user declarations and build history were checked for the exact
catalog tags; Outline and Semaphore were also checked against their release Dockerfiles.

| App | UID:GID |
| --- | --- |
| authentik-1 | 1000:1000 |
| autobrr | 1000:1000 |
| bewcloud | 1993:1993 |
| ctfd | 1001:1001 |
| dashy | 1000:1000 |
| ddns-updater | 1000:1000 |
| docmost | 1000:1000 |
| emqx | 1000:1000 |
| grafana | 472:0 |
| homer | 1000:1000 |
| inspircd | 10000:10000 |
| maintainerr | 1000:1000 |
| nodered | 1000:1000 |
| outline | 1001:1001 |
| planka | 1000:1000 |
| seerr | 1000:1000 |
| semaphore | 1001:0 |
| stalwart-mail | 2000:2000 |
| suwayomi | 1000:1000 |
| tubearchivist | 1000:0 |

## Other fixes

- OpenClaw and DDNS Updater now keep their private directories under `data/`,
  where their declared ownership is applied before startup.
- Filestash, LinkStack and Wekan resolve the image's own account names when
  preparing the exact private mount; no numeric account IDs are guessed.
- SeedSync prepares its config using the same configurable UID/GID as its service.
- Nextcloud's Redis uses the official entrypoint to prepare data and drop privileges;
  the former forced user bypassed that preparation.
- Wekan declares the `default_network` its main service already referenced.
- Existing initialization in n8n and Invoice Ninja is retained.
- Templates that mounted the entire application directory (Budibase, Halo, slskd)
  now mount only private data. Halo's app and database use separate directories.

## Validation and limits

- Parsed every catalog manifest and Compose template; checked all 38 modified
  applications with Docker Compose config validation.
- Catalog normalization check reports zero pending changes; all seven existing
  normalization tests pass.
- Inspected 277 distinct bound-volume image references. Config metadata was
  obtained for 183; 94 were unavailable due to registry rate limits, missing tags
  or connectivity errors. Selected unavailable images were additionally reviewed
  using upstream Dockerfiles. An unavailable image is **not** classified as safe.
- This is a configuration and permissions review, not a successful installation
  test of all 268 applications. Shared external storage permissions remain a host policy.
- Data paths are intentionally standardized without preserving the previous bind
  paths. Publishing/syncing the catalog does not redeploy installed applications.

## Upstream checks

- [Outline 1.7.0 Dockerfile](https://github.com/outline/outline/blob/v1.7.0/Dockerfile)
- [Semaphore 2.17.38 Dockerfile](https://github.com/semaphoreui/semaphore/blob/v2.17.38/deployment/docker/server/Dockerfile)
- [DDNS Updater 2.9.0 Dockerfile](https://github.com/qdm12/ddns-updater/blob/v2.9.0/Dockerfile)
- [Redis entrypoint](https://github.com/redis/docker-library-redis/blob/master/docker-entrypoint.sh)
