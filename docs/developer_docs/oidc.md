---
title: OIDC Login
---

If your app can sign users in through an external OIDC/OAuth2 provider, you can register it
with the shard's own identity provider instead of asking the owner to create and manage a
separate account. The shard becomes your app's authorization server, and the owner's existing
shard identity becomes your app's login.

---

## Declaring a Client

Add an `oidc` section to your `app_meta.json` to get one:

```json
"oidc": {
  "redirect_uris": [
    "https://my-app.{{ portal.domain }}/callback"
  ]
}
```

!!! info "Requires freeshard 0.42.0"
    The shard's identity provider is available from freeshard version 0.42.0.
    Declare `"minimum_freeshard_version": ">=0.42.0"` if your app has no way to fall back to a
    non-OIDC login. Read more in the section on
    [the minimum freeshard version](app_meta_json.md#minimum-freeshard-version).

| field | required | description |
|---|---|---|
| `redirect_uris` | yes | The callback URLs your app's client may redirect to after login. May reference `{{ portal.domain }}`, since the shard's domain is only known at install time. |
| `public_client` | no | Set to `true` for a client that cannot keep a secret, such as a mobile app using PKCE. Default `false`. No `client_secret` is issued when `true`. |
| `scope` | no | Space-separated OIDC scopes to request. Default `"openid profile email"`. |
| `backchannel_logout_uri` | no | An [OIDC Back-Channel Logout 1.0](https://openid.net/specs/openid-connect-backchannel-1_0.html) endpoint. Omit it if your app has no way to receive one — it can then only be signed out from its own UI, not when the owner unpairs the device that is signed in. |

## Registration

The shard registers (or refreshes) your app's client every time its `docker-compose.yml.template`
is rendered, which happens at install, reinstall, and every startup. This means the registered
client always matches whatever your `app_meta.json`'s `oidc` section currently says: if a new
version of your app adds or changes a `redirect_uris` entry, it takes effect on the next
install/update, with no separate registration step. Client credentials (`client_id` and
`client_secret`) stay the same across all of these renders; uninstalling the app removes the
client.

## Template Variables

Once registered, the client's credentials and the shard's issuer URL reach your
`docker-compose.yml.template` as:

{!developer_docs/includes/template_vars_oidc.md!}

!!! info "Requires an `oidc` section and an enabled provider"
    These variables are only populated while the `oidc` section above is declared and the
    shard's identity provider is enabled. Otherwise they render as empty strings, so design
    your template, and your app's login, to tolerate that rather than assuming they are always
    set.

## Access Control

Signing in through the shard's own provider establishes identity, not access.
[Access control](routing_and_ac.md) still decides who can reach your app at all. Keeping the
default path `private` and layering OIDC login on top, rather than switching it to `public`, is
the pattern every current app built this way uses, since pairing already keeps unpaired devices
out before OIDC ever runs.
