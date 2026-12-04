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

## Getting Live Shard Data

The owner information behind the email-sync example above is available live at
[`GET http://shard_core/internal/owner`](internal_services.md), unlike the
[`owner_email` variable](docker_compose_template.md#owner-variable), which is only ever as
fresh as the last render. A long-lived sidecar can poll it and react the moment the owner's
email becomes available or changes, without waiting for the app to restart.

## Examples

There is no required framework or base image for a sidecar — it is a plain container like any
other service in your template. For a concrete model, look at the sidecars already shipping in
the app store:
[`paperless-ngx`](https://github.com/FreeshardBase/app-repository/tree/main/apps/paperless-ngx/sidecar)
and [`immich`](https://github.com/FreeshardBase/app-repository/tree/main/apps/immich/sidecar).
