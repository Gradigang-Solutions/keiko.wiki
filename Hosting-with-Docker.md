Keiko runs with Docker Compose from the images each release publishes, `ghcr.io/gradigang-solutions/keiko-web` and `keiko-server`, for amd64 and arm64. The stack has four containers:

- **web**: Caddy, serving the app on your domain with its own TLS certificate, and routing `/api` to the server and `/files` to Garage;
- **server**: the sync API, accounts and files;
- **postgres**: accounts, sessions and devices;
- **garage**: the files (images, audio, documents), S3-compatible.

## What you need

- A Linux host with Docker and Docker Compose v2.
- A domain (or subdomain) pointing at the host, with ports 80 and 443 open: Caddy needs them to get its certificate.

## 1. Get the files

```sh
mkdir keiko && cd keiko
curl -fsSLO https://raw.githubusercontent.com/Gradigang-Solutions/keiko/main/deploy/compose.yaml
curl -fsSL -o .env https://raw.githubusercontent.com/Gradigang-Solutions/keiko/main/deploy/.env.example
```

## 2. Fill in `.env`

| Variable | What |
|---|---|
| `KEIKO_DOMAIN` | Your domain, e.g. `keiko.example.org`. People open Keiko at `https://<domain>`, and passkeys belong to it: changing it later makes passkeys stop working. |
| `KEIKO_VERSION` | The version to run, e.g. `0.3.0` (see [Releases](https://github.com/Gradigang-Solutions/keiko/releases)), or `latest`. Pinning one means updates happen when you choose. |
| `POSTGRES_PASSWORD` | `openssl rand -hex 16` |
| `BETTER_AUTH_SECRET` | Signs sessions: `openssl rand -base64 32` |
| `GARAGE_RPC_SECRET` | `openssl rand -hex 32` |
| `GARAGE_ADMIN_TOKEN` | `openssl rand -base64 32` |
| `GARAGE_ACCESS_KEY` | `echo GK$(openssl rand -hex 12)` (`GK` and 24 hex characters) |
| `GARAGE_SECRET_KEY` | `openssl rand -hex 32` |

Keep `.env` private and backed up: Garage's keys and the auth secret can't be changed once the instance is in use without signing everyone out or losing access to the files.

The rest is optional:

- **Sign-in with Google, GitHub or Discord**: create an OAuth app with the provider, with the callback URL `https://<domain>/api/auth/callback/<provider>` (`google`, `github` or `discord`), and set its `<PROVIDER>_CLIENT_ID` and `<PROVIDER>_CLIENT_SECRET`. A provider without them is left off; passkeys always work.
- **Reminders** (push notifications): generate keys once with `npx web-push generate-vapid-keys` and set `VAPID_PUBLIC_KEY` and `VAPID_PRIVATE_KEY`. Keep them: new keys break existing subscriptions.

## 3. Start it

```sh
docker compose up -d
```

On the first start, Garage creates the bucket, the server its database tables, and Caddy gets the certificate. Keiko is then at `https://<domain>`: create an account with a passkey, or sign in with a provider you set up.

## Behind your own reverse proxy

To put Keiko behind a proxy that already handles TLS, leave `KEIKO_DOMAIN` out, set `KEIKO_URL=https://<domain>`, and `KEIKO_HTTP_PORT` to a free port (e.g. `8080`); then send all of the domain's traffic to that port, keeping the `Host` header. Caddy serves plain HTTP there. The server then sees the proxy's address as every client's, so its rate limits (sign-ups and recovery per address) count everyone together.

## Updating

Read the [release notes](https://github.com/Gradigang-Solutions/keiko/releases) first: a release that changes stored data says so, and can't be rolled back once devices have opened it. Then set `KEIKO_VERSION` to the new version and:

```sh
docker compose pull
docker compose up -d
```

The server migrates its database when it starts.

## Backups

The data is in four Docker volumes:

| Volume | What | How to back it up |
|---|---|---|
| `keiko_server-data` | Every user's library, a SQLite file each, and `snapshots/` | Back up `snapshots/`: the server copies every library there each hour, safely. A live library copied as it is can be torn. |
| `keiko_postgres-data` | Accounts, sessions, devices | `docker compose exec postgres pg_dump -U keiko keiko > keiko.sql` |
| `keiko_garage-meta`, `keiko_garage-data` | The files | Copy both, ideally with Garage stopped, or at the same time as the rest. |

## When something is wrong

- `docker compose ps` shows each container's state; `docker compose logs server` the server's. The server refuses to start without a required value and says which.
- `curl https://<domain>/api/health` answers `{"ok":true}` when the server reaches Postgres and Garage.
