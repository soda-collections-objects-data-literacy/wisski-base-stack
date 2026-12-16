# WissKI Base stack

Compose template for a WissKI instance configured for the SCS Manager deployment
environment (WissKI Base image).

## Nextcloud private files (`private://project_files`)

The Drupal service bind-mounts the **project Team Folder** (not the owner's
whole Drive) into the container as `private://project_files`:

| Host (`NEXTCLOUD_USER_MOUNT_SOURCE`) | Container |
| --- | --- |
| `/var/lib/scs/nextcloud-mounts/<owner>/<project-label>` (set by SCS Manager) | `/opt/drupal/private-files/project_files` |

- Propagation is `rslave`: mounts created or renewed by the host sidecar after
  the container starts appear inside the container; the container cannot
  propagate mounts back to the host.
- Default source is `/var/lib/scs/nextcloud-mounts/_disabled` (empty directory)
  so instances without Nextcloud still start.
- No `cap_add`, `/dev/fuse`, or FUSE privileges are required in this stack; the
  sidecar owns the mount.

### Environment variables

| Variable | SCS default | Purpose |
| --- | --- | --- |
| `NEXTCLOUD_USER_MOUNT_SOURCE` | `/var/lib/scs/nextcloud-mounts/_disabled` | Host path bound into the container |
| `NEXTCLOUD_MOUNT_MODE` | `external` | `external` = consume sidecar mount; `sync` = legacy WebDAV sync; `none` = off |

`NEXTCLOUD_BASE_URL`, `NEXTCLOUD_LOGIN_NAME`, and `NEXTCLOUD_APP_PASSWORD` remain
for `NEXTCLOUD_MOUNT_MODE=sync` only. They are not needed for `external`.

### Operations note

If the container reports `Transport endpoint is not connected` under
`/opt/drupal/private-files/project_files`, the sidecar FUSE mount is broken.
Recovery is handled centrally by the Nextcloud mount reconciler; the WissKI
instance itself must not remount or repair it.

## Code of one instance on the host (dev)

The image holds the codebase, so changes to it are lost when the container is
rebuilt. For one instance that is developed in place (for example a WissKI
module worked on with git), load `docker-compose.dev.yml` after
`docker-compose.yml`. In Portainer, add it to the git stack as an additional
file and set `DEV_CODE_DIR` in the stack's environment variables:

```bash
DEV_CODE_DIR=/var/lib/scs/dev/my-instance
```

The file bind-mounts two directories of the host into the `drupal` service:

- `${DEV_CODE_DIR}/wisski` over `/opt/drupal/web/modules/contrib/wisski`
- `${DEV_CODE_DIR}/custom` over `/opt/drupal/web/modules/custom`

Both must exist and hold the code before the stack starts: a bind mount hides
what the image has there. Copy the module out of the running container first
(`docker cp <container>:/opt/drupal/web/modules/contrib/wisski/. <dir>/wisski/`),
and make the directories writable for `www-data` (the container) and for the
developers' group. The mounted module no longer follows the image: update it with
git. Stacks that do not load the file are unchanged.

## Without Nextcloud

For an SCS without Nextcloud, load `docker-compose.no-nextcloud.yml` after
`docker-compose.yml`. Outside Portainer, set both in `.env`, so every
`docker compose` command loads them:

```bash
COMPOSE_FILE=docker-compose.yml:docker-compose.no-nextcloud.yml
```

A command without the second file brings the bind back.

In Portainer, add it to the git stack as an additional file
(`"additionalFiles": ["docker-compose.no-nextcloud.yml"]` in the API).

The file uses `!override`, which needs Docker Compose 2.24.4 or later.
Portainer uses the Compose it bundles.

The file:

- drops the bind on `private://project_files`, so the host needs no directory
  under `/var/lib/scs/nextcloud-mounts`. WissKI keeps its private files in the
  volume `<SERVICE_NAME>--drupal-private-files`.
- sets `NEXTCLOUD_MOUNT_MODE=none`. `NEXTCLOUD_USER_MOUNT_SOURCE`,
  `NEXTCLOUD_BASE_URL`, `NEXTCLOUD_LOGIN_NAME` and `NEXTCLOUD_APP_PASSWORD` are
  not needed.

Use wisski-base-image 5.11.1 or later: older images still create an empty
`project_files` folder in `none` mode.
