---
title: Sidecar Containers
---

For setup or sync work that your app's own image does not do on its own, add a small extra
container to your template rather than patching the app's image. A good example: keeping a
built-in admin account's email in sync with the shard owner's, so the app's own OIDC login can
auto-link to it on first sign-in. This kind of helper container is called a *sidecar*: it talks
only to your app's own API (never its database directly) to bring the app's state in line with
what the shard knows.

---

## Files and Location

A sidecar's code lives next to your app's own files, not in a separate repo:

```
apps/<your-app>/
  app_meta.json
  docker-compose.yml.template
  icon.svg
  sidecar/
    Dockerfile
    VERSION
    <your script(s)>
```

Don't start from scratch: copy
[`sidecar-template/sidecar/`](https://github.com/FreeshardBase/app-repository/tree/main/sidecar-template/sidecar)
as your starting point. It's a minimal, no-op sidecar that already follows the contract below
(GET-compare-PATCH, the exit/log rules) and exists specifically so you have something working to
copy rather than writing the scaffolding yourself.

Stick to Python, standard library only (`urllib`, `json` — no `requests` or other pip
dependencies), on `python:3.13-alpine`. This isn't a hard technical requirement, but it's the
convention every sidecar in the store follows, chosen because these containers run unattended on
customer shards: a failed one-shot sidecar needs `docker exec`-level debuggability (a shell,
`python3` on `PATH`) more than the disk space a slimmer base image would save. If you're building
a long-lived sidecar instead, its dominant cost is resident memory, not image size — worth
checking before assuming the same base image choice still makes sense.

## The Pattern

A sidecar is usually:

- **Idempotent.** On each run it reads the app's current state, compares it to the desired
  state, and only calls the app's API if something is actually out of sync. A run that finds
  nothing to do is a success, not an error — this is what makes it safe to run again and again.
- Either **one-shot** (`restart: "no"`, runs once per app start/install/reinstall and exits) or
  **long-lived** (`restart: always`, keeps running and re-checks on its own schedule), depending
  on whether whatever it reacts to can change while your app is already running.
- Wired with `depends_on: { <your-app>: { condition: service_healthy } }`, so it never touches
  the app before the app is ready — which means your app needs a `healthcheck` defined before a
  sidecar can depend on it.

## Exit and Log Contract

Every reconcile pass — the whole lifetime of a one-shot run, or one iteration of a long-lived
sidecar's loop — has exactly three possible outcomes, and your sidecar should log accordingly:

| Outcome | Log level | One-shot process | Long-lived process |
|---|---|---|---|
| Nothing to do yet (already correct, or precondition not met) | `INFO` | exit `0` | loop continues |
| Applied a change | `INFO` | exit `0` | loop continues |
| Real failure (couldn't reach the app, patch rejected, etc.) | `ERROR` | exit non-zero | your call: retry next pass for something transient, or exit and let `restart: always` give the container a clean slate |

Log to stdout/stderr only (no file logging), so `docker logs` shows the outcome directly.

## Versioning and Publishing

Your sidecar's own `VERSION` file holds its current version, e.g. `0.1.0`. When your PR changes
anything under `apps/<your-app>/sidecar/`, CI builds and publishes
`ghcr.io/freeshardbase/<your-app>-sidecar:<version>` automatically — on the PR itself (so you can
install your app as a custom app and smoke-test the real image before merging) and again on
merge to `main`. There's no floating `latest` tag; every published version is a deliberate bump.

Bump `VERSION` in the same PR that changes the sidecar's files — CI refuses to republish an
existing version tag with different content, so if you push a follow-up commit to an open PR
that touches the sidecar again, bump `VERSION` again too. Reference the resulting image tag from
your `docker-compose.yml.template` like any other pinned image.

## Getting Live Shard Data

The owner information behind the email-sync example above is available live at
[`GET http://shard_core/internal/owner`](internal_services.md), unlike the
[`owner_email` variable](docker_compose_template.md#owner-variable), which is only ever as
fresh as the last render. A long-lived sidecar can poll it and react the moment the owner's
email becomes available or changes, without waiting for the app to restart.

## Examples

Beyond the template, look at the sidecars already shipping in the app store for a concrete,
real-world model:
[`paperless-ngx`](https://github.com/FreeshardBase/app-repository/tree/main/apps/paperless-ngx/sidecar)
and [`immich`](https://github.com/FreeshardBase/app-repository/tree/main/apps/immich/sidecar).
