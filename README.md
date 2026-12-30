# backbar-run-server

[![CI](https://github.com/backbar-dev/backbar-run-server/actions/workflows/ci.yml/badge.svg)](https://github.com/backbar-dev/backbar-run-server/actions/workflows/ci.yml)

This repository runs [backbar.run](https://backbar.run), the public demonstration
of Backbar. Backbar is a platform that lets small organisations run small, secure
and inexpensive apps built largely with AI help.
[How it fits together](https://github.com/backbar-dev/machine/blob/main/design-docs/how-it-fits-together.md)
describes the whole platform, and [Monitor](https://monitor.backbar.run) shows how
this server is built, updated and checked. The people and organisations on the
demonstration sites are fictional.

To set up a server of your own, start from
[Theatre](https://github.com/backbar-dev/theatre), the template that this
repository was made from. `SETTING-UP.md` and `RUNBOOK.md` are Theatre's guides,
and describe a new server rather than this one.

## What is here

| Path | Contents |
|---|---|
| `apps/` | One folder for each app and site, with its Compose file and its Caddy routes |
| `apps/website/` | The pages of backbar.run and the demonstration sites |
| `ansible/inventory.yml` | The settings of the host |
| `secrets/` | Every secret, encrypted with SOPS and age ([secrets/README.md](secrets/README.md)) |
| `.generated/caddy/` | The routes and networks that `scaffold/docker/render-caddy-routes.sh` writes |
| `scaffold/` | [Machine](https://github.com/backbar-dev/machine), which provides the hardening, the deploys, the shared checks and the reference manual in `scaffold/docs/` |

## How a change reaches the server

1. A signed commit reaches `main`. CI checks every pull request, and an update
   that Renovate opens and marks for automatic merging merges once those checks
   pass.
2. The server looks for a new commit about every five minutes. It verifies the
   signature, checks the release and recreates only the services that changed.
3. The server applies changes to the host itself at night, and undoes them if they
   would close its administrators out.

`CLAUDE.md` holds the rules for a change to this repository, and `SECURITY.md`
says how to report a vulnerability.
