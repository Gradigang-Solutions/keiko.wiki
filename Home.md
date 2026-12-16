Keiko is an offline-first spaced repetition app: Anki with a modern interface, running on the web. The [README](https://github.com/Gradigang-Solutions/keiko#readme) says what it does and how to run it locally; the [documentation](https://github.com/Gradigang-Solutions/keiko/tree/main/docs) how it's built.

## Hosting Keiko

A Keiko instance is four pieces: the web app, the server, Postgres for accounts, and Garage for files. Users' libraries are a SQLite file each, on the server's disk. Two ways to run them are supported, and both are tested on every change:

- **[Hosting with Docker](Hosting-with-Docker)**: Docker Compose with the images each release publishes. The quickest start on any Linux host.
- **[Hosting with Nix](Hosting-with-Nix)**: a NixOS module from Keiko's flake, for hosts configured with NixOS.
