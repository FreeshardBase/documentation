---
title: A Shard's Internal Services
---

The core software stack that manages a shard offers several services to installed apps.
Use them by making REST requests against their APIs.

---

!!! danger "Unsafe API"
    Right now, the APIs described here are accessible without any checks.
    Your app can view, modify, and delete critical information about the shard
    and even completely break it.
    This will of course be locked down in the future, but for now: be careful what you do!

## Shard Core

The shard core software stack is what manages all of a shard's operations
like its identities, terminals, peers or apps.
It provides a REST API that your app may use.
Its base URL is `http://shard_core`. For example, you can list all apps by calling
`GET http://shard_core/protected/apps`, or look up the shard's owner with
`GET http://shard_core/internal/owner` (404 if the shard has no owner yet). The owner endpoint is
handy for a [sidecar container](docker_compose_template.md#sidecar-containers) that needs to
react to the owner's email as soon as it is set, since it always returns live data rather than
what was true the last time your `docker-compose.yml.template` was rendered.

Find the full API documentation [here](https://ptl.gitlab.io/portal_core/){target=_blank}.

## Other Apps

Your app can contact other apps that are installed on the same shard
if they offer an API for this.

!!! warning "Upcoming Feature"
    Inter-App APIs are not yet implemented.
    You cannot use it yet and its implementation - when completed - might differ from this description.
