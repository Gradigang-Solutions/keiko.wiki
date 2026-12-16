Keiko's flake provides a NixOS module, `services.keiko`, that runs an instance on a NixOS host:

- **the server**, as a system user named after the instance, with its state in `/var/lib/<name>`;
- **a Postgres database and role** of the same name, reached by peer authentication;
- **a bucket and key** in a single-node Garage on the host, for the files;
- **an nginx site** on the instance's domain: the app at `/`, the server at `/api/`, files at `/files/`.

TLS, the firewall and backups stay your configuration's.

## 1. Add Keiko's flake

In your system's `flake.nix`, pin a release:

```nix
{
  inputs.keiko.url = "github:Gradigang-Solutions/keiko/v0.3.0";

  outputs = { nixpkgs, keiko, ... }: {
    nixosConfigurations.myhost = nixpkgs.lib.nixosSystem {
      modules = [
        keiko.nixosModules.default
        ./configuration.nix
      ];
    };
  };
}
```

Pinning a tag means updates happen when you change it (see [Releases](https://github.com/Gradigang-Solutions/keiko/releases)).

## 2. Secrets

Two env files, kept out of the Nix store (with [sops-nix](https://github.com/Mic92/sops-nix), [agenix](https://github.com/ryantm/agenix) or by hand):

**The instance's**, e.g. `/run/secrets/keiko.env`:

```sh
BETTER_AUTH_SECRET=...      # openssl rand -base64 32
S3_ACCESS_KEY_ID=GK...      # echo GK$(openssl rand -hex 12)
S3_SECRET_ACCESS_KEY=...    # openssl rand -hex 32
```

Optionally `GOOGLE_CLIENT_ID`/`GOOGLE_CLIENT_SECRET`, `GITHUB_…`, `DISCORD_…` (OAuth apps with the callback URL `https://<domain>/api/auth/callback/<provider>`), and `VAPID_PUBLIC_KEY`/`VAPID_PRIVATE_KEY` for reminders (`npx web-push generate-vapid-keys`, made once and kept).

**Garage's**, e.g. `/run/secrets/garage.env`:

```sh
GARAGE_RPC_SECRET=...       # openssl rand -hex 32
```

## 3. Configure the instance

```nix
{
  services.keiko = {
    garage.environmentFile = "/run/secrets/garage.env";
    instances.keiko = {
      domain = "keiko.example.org";
      environmentFile = "/run/secrets/keiko.env";
    };
  };

  services.nginx.virtualHosts."keiko.example.org" = {
    enableACME = true;
    forceSSL = true;
  };
  security.acme = {
    acceptTerms = true;
    defaults.email = "you@example.org";
  };
  networking.firewall.allowedTCPPorts = [ 80 443 ];
}
```

Rebuild, and Keiko is at `https://keiko.example.org`. Passkeys belong to the domain: changing it later makes them stop working.

### Options

Each instance, under `services.keiko.instances.<name>`:

| Option | Default | What |
|---|---|---|
| `domain` | | The nginx virtual host's name. |
| `url` | `https://<domain>` | Where people open Keiko. |
| `port` | `3000` | The server's loopback port; each instance needs its own. |
| `environmentFile` | | The instance's secrets. |
| `settings` | `{ }` | More environment for the server, e.g. `FILES_MAX_SIZE` (bytes, 200 MB by default). |
| `snapshots` | `true` | Hourly consistent copies of every library in `/var/lib/<name>/snapshots`, for backups. |
| `nginx` | `true` | Whether to set up the nginx site. |
| `maxBodySize` | `"210M"` | Largest request nginx accepts. |
| `database.createLocally` | `true` | Otherwise set `DATABASE_URL` in the env file. |
| `garage.createLocally` | `true` | Otherwise set `S3_ENDPOINT`, `S3_PUBLIC_ENDPOINT`, `S3_REGION` and `S3_BUCKET` in `settings` for another S3 service. |
| `package`, `webPackage` | the flake's | The server and the web app, e.g. from another revision of Keiko. |

### Several instances

Each instance is independent: its own user, database, bucket, state and site. For example a preview of Keiko's `main` branch next to a release:

```nix
{
  inputs.keiko-main.url = "github:Gradigang-Solutions/keiko";
}
```

```nix
services.keiko.instances.keiko-preview = {
  domain = "preview.keiko.example.org";
  port = 3002;
  environmentFile = "/run/secrets/keiko-preview.env";
  package = inputs.keiko-main.packages.${pkgs.system}.server;
  webPackage = inputs.keiko-main.packages.${pkgs.system}.web;
};
```

## Updating

Read the [release notes](https://github.com/Gradigang-Solutions/keiko/releases) first: a release that changes stored data says so, and can't be rolled back once devices have opened it. Then change the tag in the input's URL, run `nix flake update keiko` and rebuild. The server migrates its database when it starts.

## Backups

- `/var/lib/<name>/snapshots`: every library, copied safely each hour. Back up this directory, not `libraries/`: a live library copied as it is can be torn.
- The Postgres database `<name>`, e.g. with `services.postgresqlBackup`.
- Garage's state, `/var/lib/private/garage`.

## When something is wrong

- `systemctl status <name> <name>-bucket garage` and `journalctl -u <name>`. The server refuses to start without a required value and says which.
- `curl https://<domain>/api/health` answers `{"ok":true}` when the server reaches Postgres and Garage.
