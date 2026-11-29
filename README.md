# UpCrm Compose

This repo starts the full local stack with Docker Compose:

- SQL Server
- a one-shot database initializer that publishes the bundled CRM `dacpac`
- `uptext/uptextapi`
- `uptext/uptextcrm`

It is designed to work on a new Windows or Linux machine with Docker installed.
Git is only needed if you want to clone the repository. Once you have the files locally, running the stack only requires Docker.

## What is included

- [`compose.yaml`](/Users/ole/UpText/Repos/UpCrmCompose/compose.yaml)
- [`compose.external-sql.yaml`](/Users/ole/UpText/Repos/UpCrmCompose/compose.external-sql.yaml)
- [`db/DbProjAtomicCrm.dacpac`](/Users/ole/UpText/Repos/UpCrmCompose/db/DbProjAtomicCrm.dacpac)
- [`db/init-image/Dockerfile`](/Users/ole/UpText/Repos/UpCrmCompose/db/init-image/Dockerfile)
- [`db/init-image/init-db.sh`](/Users/ole/UpText/Repos/UpCrmCompose/db/init-image/init-db.sh)

The `db-init` helper image is built locally. The app containers are pulled from Docker Hub.

## Quick start

1. Copy `.env.example` to `.env`
2. Change at least `MSSQL_SA_PASSWORD`, `ADMIN_TENANT_PASSWORD`, `UPAPI_SQL_PASSWORD`, and `JWT_SECRET`
3. Start the stack:

```bash
docker compose up --build -d
```

4. Open:

- UpTextCRM: [http://localhost:8080](http://localhost:8080)
- UpTextApi home: [http://localhost:8880](http://localhost:8880)
- UpTextApi docs: [http://localhost:8880/docs](http://localhost:8880/docs)
- UpTextApi SQL log UI: [http://localhost:8880/sql-log-view](http://localhost:8880/sql-log-view)
- SQL Server: `localhost,1433`

Seeded tenant users:

- `default`: `admin@default.local` / `default123+`
- `admin`: `admin@admin.local` / value of `ADMIN_TENANT_PASSWORD`
- `demo`: `demo@local.com` / `demo123+`

The `demo` tenant is also seeded with sample companies, contacts, and sales records.
All three seeded tenants also get baseline configuration and an `attachments` bucket.
The `demo` tenant also gets an initial contact note so it opens on the dashboard instead of the onboarding stepper after login.
The stack also enables UpTextApi's SQL log feature. By default, `db-init` creates `dbo.log`, grants the `upservice` login `SELECT`, `INSERT`, and `DELETE` on that table, and UpTextApi writes log entries there.

If you change `UPAPI_PORT` or `UPCRM_PORT`, the default browser-facing URLs now follow those ports automatically. You only need to set `UPAPI_PUBLIC_URL` or `UPCRM_PUBLIC_URL` yourself if you want a different hostname than `localhost`.
 
UpTextApi CORS origins are configured from `.env` with `UPAPI_CORS_ALLOWED_ORIGIN_0`, `UPAPI_CORS_ALLOWED_ORIGIN_1`, and `UPAPI_CORS_ALLOWED_ORIGIN_2`. For hosted installs, set origin 0 to the public UpTextCRM URL and leave unused origins blank.

## Reset the demo tenant on Ubuntu

From this repository, with Docker Compose installed and SQL Server running:

```bash
bash ./reset-demo-tenant.sh
```

This permanently replaces all `demo` data with the bundled demo seed. It first
sets `crm.tenants.active = 0` for `demo`, then calls
`crmapi.tenants_delete @id = 'demo', @auth_tenant = N'admin'` and reinstalls the
demo records, configuration, attachments, and welcome note in one transaction.
SQL errors roll back the reset. The script refuses seed ID conflicts with other
tenants. Login afterward with tenant `demo`, `demo@local.com` / `demo123+`.

The script uses the `db-init` service and your `.env`; Ubuntu needs no local SQL
or .NET tools. Include your usual Compose options for external SQL:

```bash
bash ./reset-demo-tenant.sh -f compose.yaml -f compose.external-sql.yaml
```

## Workstation Install

For a workstation install, keep these values in `.env` so the user starts the app at [http://localhost:8080](http://localhost:8080):

```env
UPCRM_PORT=8080
UPAPI_PORT=8880
UPCRM_PUBLIC_URL=http://localhost:8080
UPAPI_PUBLIC_URL=http://localhost:8880
UPAPI_CORS_ALLOWED_ORIGIN_0=http://localhost:8080
```

## Caddy Reverse Proxy

Caddy is intentionally not part of this Compose project. To run Caddy separately on the Ubuntu host and proxy public HTTPS traffic to UpTextCRM on `8080` and UpTextApi on `8880`, see [`docs/caddy-ubuntu-docker.md`](/Users/ole/UpText/Repos/UpCrmCompose/docs/caddy-ubuntu-docker.md).

## Secrets

Local secret values are set in `.env`. Compose exposes them to containers as Docker secrets instead of passing them directly as application environment values, so no separate `secrets/` directory is required.

- `sqlserver` reads `mssql_sa_password` from `/run/secrets/mssql_sa_password` before starting SQL Server.
- `db-init` reads `SQL_ADMIN_PASSWORD_FILE`, `ADMIN_TENANT_PASSWORD_FILE`, and `SERVICE_SQL_PASSWORD_FILE`.
- `uptextapi` reads `jwt_secret` from `/run/secrets/jwt_secret` before starting, and uses its secret resolver with `{{secret:upapi_sql_password}}` for SQL connection strings.

The top-level Compose secrets are sourced directly from these `.env` variables:

```env
MSSQL_SA_PASSWORD=...
ADMIN_TENANT_PASSWORD=...
UPAPI_SQL_PASSWORD=...
JWT_SECRET=...
EXTERNAL_SQL_ADMIN_PASSWORD=...
```

## UpTextApi SQL Log

The compose stack enables SqlLog through these UpTextApi settings:

```env
UPAPI_SQLLOG_SCHEMA=dbo
UPAPI_SQLLOG_TABLE=log
UPAPI_SQLLOG_RETENTION_DAYS=30
```

By default, the SQL log connection uses the same SQL Server, database, service login, and Docker secret-backed service password as `crmapi`.

Open the log UI at [http://localhost:8880/sql-log-view](http://localhost:8880/sql-log-view), or query the API directly:

```bash
curl "http://localhost:8880/SqlLog?service=crmapi&maxHours=24&FromRow=0&ToRow=100"
```

## Local UpTextApi Source Override

If you want the running `uptextapi` container to match your local source code instead of `docker.io/uptext/uptextapi:latest`, use the override file:

```bash
docker compose -f compose.yaml -f compose.local-uptextapi.yaml up --build -d
```

This builds `uptextapi` from your local repo at:

- `/Users/ole/UpText/Repos/UpTextApi/src`

That is useful when you want behavior such as the homepage in [`Home.cs`](/Users/ole/UpText/Repos/UpTextApi/src/UpTextApi/Endpoints/Home.cs) to match exactly what the container is serving.

## Use An Existing SQL Server

If you already have SQL Server installed and want to use that instead of the bundled `sqlserver` container, use the external-SQL override.

1. Copy `.env.example` to `.env` if you have not already done so.
2. Set at least these values in `.env`:

```env
EXTERNAL_SQL_SERVER=host.docker.internal
EXTERNAL_SQL_PORT=1433
EXTERNAL_SQL_ADMIN_USER=sa
EXTERNAL_SQL_ADMIN_PASSWORD=YourExistingSqlAdminPassword123!

MSSQL_DB=UpCrm
UPAPI_SQL_USER=upservice
UPAPI_SQL_PASSWORD=CrmExec_42!BlueStone
JWT_SECRET=YourLongRandomJwtSecretHere
UPAPI_PORT=8880
UPCRM_PORT=8080
UPAPI_PUBLIC_URL=http://localhost:8880
UPCRM_PUBLIC_URL=http://localhost:8080
UPAPI_CORS_ALLOWED_ORIGIN_0=http://localhost:8080
UPAPI_CORS_ALLOWED_ORIGIN_1=
UPAPI_CORS_ALLOWED_ORIGIN_2=
```

3. Start only the app services with the external-SQL override:

```bash
docker compose -f compose.yaml -f compose.external-sql.yaml up --build -d db-init uptextapi uptextcrm
```

This does three things:

- `db-init` connects to the existing SQL Server and publishes the bundled `dacpac`
- `db-init` creates or updates the dedicated `upservice` login, grants it `EXECUTE` on the `crmapi` schema, and grants metadata visibility on the `crm` table schema for SQL generation
- `uptextapi` uses that `upservice` login instead of `sa`
- `db-init` creates and grants access to the configured SQL log table

Platform notes:

- Docker Desktop on Windows or Mac: `host.docker.internal` usually reaches SQL Server running on the host machine.
- Linux: `host.docker.internal` may not exist by default. Use the host machine IP address instead if needed.
- Remote SQL Server on another machine: set `EXTERNAL_SQL_SERVER` to that host name or IP.

Requirements for the existing SQL Server:

- SQL Server must accept TCP connections on the configured port
- SQL authentication must be enabled if you use `sa` or another SQL login
- the admin login in `EXTERNAL_SQL_ADMIN_USER` / `EXTERNAL_SQL_ADMIN_PASSWORD` must be allowed to create the database, publish schema changes, and create the `upservice` login
- the service password in `UPAPI_SQL_PASSWORD` must satisfy SQL Server password policy and must not contain the login name `upservice`

## Notes

- `UpTextCRM` is configured with `VITE_SQLWEBAPI_URL=http://localhost:8880`, not `http://uptextapi:8080`, because that setting runs in the browser.
- The published runtime images are currently used as `linux/amd64`. On ARM hosts, Docker will run them through emulation.
- SQL Server still listens on `1433` inside the Docker network. If `1433` is busy on the host, set `SQL_PORT=1434` in `.env`; `db-init` and `uptextapi` will still use the internal `sqlserver:1433` address.
- If `db-init` waits for SQL Server and then reports login failure for user `sa`, the existing `sqlserver-data` volume was probably created with a different `MSSQL_SA_PASSWORD`. Either restore the old password in `.env`, or rebuild the local database from scratch with `docker compose down -v` followed by `docker compose up --build -d`.
- `uptextapi` connects with the dedicated SQL login from `UPAPI_SQL_USER` / `UPAPI_SQL_PASSWORD`. The bootstrap creates that login, grants it `EXECUTE` on the `crmapi` schema, and grants metadata visibility on the `crm` table schema for SQL generation.
- SQL data is persisted in the named Docker volume `sqlserver-data`.
- If `1433`, `8880`, or `8080` is already in use on the host, change `SQL_PORT`, `UPAPI_PORT`, or `UPCRM_PORT` in `.env`.
- To rebuild the database from scratch, run:

```bash
docker compose down -v
docker compose up --build -d
```

## Password storage upgrade

The initializer now generates salted Argon2id hashes using the same profile as
UpTextApi (v19, 19456 KiB memory, 2 iterations, parallelism 1). The bundled DACPAC includes `crm.sales.PasswordHash` as `nvarchar(256)` and
the updated tenant creation, sales creation, password change, and login procedures.
The initializer also reapplies the compatibility migration after publishing. Login
returns the hash only through an output parameter for verification by the API.

Deploy with an UpTextApi image containing the Argon2id password changes and
`UpTextApi.dll`, or use `compose.local-uptextapi.yaml` to build the sibling source.
Update `UPAPI_IMAGE` in existing `.env` files to the compatible image tag.
Stop the API before upgrading the database:

```bash
docker compose stop uptextapi
docker compose -f compose.yaml -f compose.local-uptextapi.yaml up --build -d
```

All three seeded admin passwords remain as documented above and are rehashed
on initialization. Other existing SHA-256 hashes are preserved but cannot log
in with the new API; reset those passwords through a trusted administrator flow.
The old API is incompatible with the new login procedure. The SQL migration is
reapplied after each DACPAC publish to enforce the API login contract.

The bundled DACPAC is built from UpTextCrm commit `35f097940c94bf5b14971810072b082683ca6907` and
includes the optional filesystem metadata, internal file procedures and read-only
tenant-name trigger.
The supported Argon2id profile produces 97-character hashes.
Keep `db/init-image/PasswordHasher/UpHasher.cs` in sync with UpTextApi's
`Services/UpHasher.cs` when changing the password profile.

To check db-init hashes against the current sibling UpTextApi source, run:

```bash
dotnet build db/init-image/PasswordHasher/UpCrm.PasswordHasher.csproj
dotnet run --project db/tests/PasswordCompatibility -- db/init-image/PasswordHasher/bin/Debug/net8.0/UpCrm.PasswordHasher.dll
```

The check covers seeded passwords, Unicode and special characters, random salts,
wrong-password rejection, and empty input. Override `ApiHasherSource` with an
MSBuild property if the API repository is elsewhere.

## Application name migration

The Compose services are now `uptextapi` and `uptextcrm`, using the images
`docker.io/uptext/uptextapi:latest` and `docker.io/uptext/uptextcrm:latest`.
The local overrides are `compose.local-uptextapi.yaml` and
`compose.local-uptextcrm.yaml`. Update any scripts that use the old service or
override names.

Existing `UPAPI_*` and `UPCRM_*` environment variable names, SQL secret names,
the `UpCrm` database name, and JWT issuer/audience values are retained for
compatibility. In existing `.env` files, update `UPAPI_IMAGE` and `UPCRM_IMAGE`
if they still point at the old image repositories. Recreate the stack and
remove the old service containers with:

```bash
docker compose up -d --remove-orphans
```

Include your usual override files with `-f` when running this command.

## Optional filesystem document storage

SQL Server remains the default for file bytes. To store new documents and images
in a persistent directory on one Ubuntu host, use the optional
[`compose.storage.yaml`](compose.storage.yaml) overlay. See
[FILESYSTEM_STORAGE.md](FILESYSTEM_STORAGE.md) for directory ownership, the
`SHARED_STORAGE_PATH` setting, updated image requirements and backup guidance.
The bundled DACPAC includes the SQL/filesystem metadata and file procedures.
