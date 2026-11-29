# Optional document and image directory on one Ubuntu host

The default `compose.yaml` continues storing new file bytes in SQL Server.
Use `compose.storage.yaml` only when you want filesystem uploads. No NFS, extra
container or external storage service is needed on a single host.

## Requirements

Use updated UpTextAPI and UpTextCRM images containing the filesystem feature.
The database package in this repository includes the required metadata columns
and file procedures. Deploy the database and new app versions before enabling
the overlay. `docker compose up --build` builds the database initializer; it does
not rebuild the application images, which are selected by `UPAPI_IMAGE` and
`UPCRM_IMAGE`.

## Enable filesystem uploads

1. Choose an absolute host directory, for example `/srv/uptextcrm/attachments`.
2. Create it and grant the API container's non-root UID/GID read/write access.
   You can inspect the image's user with:

   ```sh
   docker compose run --rm --no-deps --entrypoint id uptextapi
   ```

   If it reports UID/GID 1654, for example:

   ```sh
   sudo install -d -m 0750 -o 1654 -g 1654 /srv/uptextcrm/attachments
   ```

3. Set this in `.env`:

   ```dotenv
   SHARED_STORAGE_PATH=/srv/uptextcrm/attachments
   ```

4. Start with the optional overlay:

   ```sh
   docker compose -f compose.yaml -f compose.storage.yaml up --build -d
   ```

Only `uptextapi` receives the directory at `/data/attachments`. The SQL Server and
frontend containers do not need it. Additional API containers on the same host
can mount the same host directory and use the same signing key. File paths in SQL
are logical references; browsers continue using short-lived signed API URLs.

The source directory must already exist. The overlay disables automatic host
path creation, and the API checks that its root exists and is writable. An
unavailable configured directory fails uploads with 503 and readiness with an
unhealthy status; it never silently writes to SQL or a different local directory.
The default upload size limit is 100 MiB; it can be changed using
`Services__crmapi__FileStorage__MaxUploadBytes` on the API service, subject to any
reverse-proxy limit.

## Keep or return to SQL uploads

Start with the base file alone:

```sh
docker compose -f compose.yaml up --build -d
```

Without a root setting, new uploads use SQL. Existing filesystem files still need
their original mounted/configured root to be downloaded: removing the setting
is not a migration back into SQL. In normal operation, keep the root configured
for as long as those files exist. Existing SQL files remain readable with the
filesystem overlay enabled.

New files use `<service>/<tenant-name>/<bucket>/<document-id>.<extension>` inside
the mount. Existing hashed paths remain readable without moving files. Tenant
names are immutable; the tenant display name can still be edited.

The host directory survives container replacement and must be backed up together
with SQL metadata. It must stay outside any web server's public directories.
There is no automatic migration, orphan-file purge or physical file deletion on
note/tenant removal in this phase. The API uses the SQL EXECUTE-only account for
metadata and uses the filesystem for bytes; table SELECT grants are unnecessary.
