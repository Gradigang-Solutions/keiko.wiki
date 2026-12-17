Keiko is an offline-first spaced repetition app: Anki with a modern interface, running on the web. The [README](https://github.com/Gradigang-Solutions/keiko#readme) says what it does and how to run it locally; the [documentation](https://github.com/Gradigang-Solutions/keiko/tree/main/docs) how it's built.

## Trying Keiko on your computer

The web app works on its own, without an account or a server. With Docker:

```sh
docker run --rm -p 8080:80 ghcr.io/gradigang-solutions/keiko-web:latest
```

Open http://localhost:8080 and choose **Use offline, without an account**. Your library is kept by the browser for that address, so it outlasts the container but not clearing the site's data: export it from Keiko to keep a copy. Signing in and sync need the full instance below.

## Hosting Keiko

A Keiko instance is four pieces: the web app, the server, Postgres for accounts, and Garage for files. Users' libraries are a SQLite file each, on the server's disk. Two ways to run them are supported, and both are tested on every change:

- **[Hosting with Docker](Hosting-with-Docker)**: Docker Compose with the images each release publishes. The quickest start on any Linux host.
- **[Hosting with Nix](Hosting-with-Nix)**: a NixOS module from Keiko's flake, for hosts configured with NixOS.
