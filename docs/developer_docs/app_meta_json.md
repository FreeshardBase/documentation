---
title: The app_meta.json File
---

A shard must know a few things about your app that cannot be configured in the `docker-compose.yml.template` file
because they are specific to how the shard treats your app.
This is what the `app_meta.json` file is for.

---

{!developer_docs/includes/portal_name_info.md!}

## Full Example

This is a complete example of an `app_meta.json` file.
Click on the plus buttons for a description of each field.

```json
{
  "v": "1.3", // (1)!
  "app_version": "0.1.1", // (2)!
  "name": "my-app", // (3)!
  "pretty_name": "My App", // (10)!
  "icon": "icon.png", // (4)!
  "homepage": "https://myapp.com", // (12)!
  "upstream_repo": "https://github.com/namespace/myapp", // (11)!
  "entrypoints": [ // (5)!
    {
      "container_name": "my-app",
      "container_port": 8080,
      "entrypoint_port": "http"
    }
  ],
  "paths": { // (6)!
    "": {
      "access": "private"
    }
  },
  "oidc": { // (14)!
    "redirect_uris": [
      "https://my-app.{{ portal.domain }}/callback"
    ]
  },
  "lifecycle": { // (7)!
    "always_on": false,
    "idle_for_pause": 300,
    "idle_for_stop": 3600
  },
  "minimum_portal_size": "s", // (8)!
  "minimum_freeshard_version": ">=0.41.3", // (13)!
  "store_info": { // (9)!
    "description_short": "This is a very good app.",
    "description_long": [
      "This app is so good, you won't believe it.",
      "It is the best app ever."
    ],
    "hint": "Although this app is very good, you still have to create an account to use it.",
    "is_featured": true
  }
}
```

1. The version of the `app_meta.json` format. Should be "1.3".
2. The version of your app. This is used to determine if an update is available.
    It is recommended to match with your own versioning scheme.
3. The name of your app as seen in the URL.
    It must be unique across all apps in the app store.
    It can only contain lowercase letters, numbers, and dashes.
4. The name of the icon file that you must provide alongside the `app_meta.json` file.
    It may be a PNG or JPEG or SVG file of any size, but it would be best if it is not huge.
5. This is where you configure the ports that your app exposes to the internet.
    * The `container_name` is the name of the container that you defined in the `docker-compose.yml.template` file.
    * The `container_port` is the port that your app is listening on inside the container.
    * The `entrypoint_port` is the port that you want to expose to the internet.
        It can be `http` (mapped to 443) or `mqtt` (mapped to 8883).
6. Here you can configure the access control for your app.
    It is a mapping of path prefixes to access control settings.
    The empty string `""` is the default and will be used for all paths that are not explicitly configured.
    Read more about access control [here](routing_and_ac.md).
7. Most freeshard apps do not run continuously but are started on demand, and paused and stopped after an idle period.
    This is where you can configure this behavior. Read more about it [here](lifecycle.md).
8. This is the minimum size of a managed shard that is required to run your app 
    and should be set according to your app's CPU and memory requirements.
    Possible values are `xs`, `s`, `m`, `l` and `xl`.
    If you do not specify this, your app will be available on all VM sizes.
9. This is where you can configure the information that is displayed in the app store.
    See [Submitting to the App Store](submitting.md) for more information.
10. The name of your app as seen in the app store and below the icon on the shard home screen.
    It can be different from the `name` field and may include uppercase letters and spaces.
11. (Optional) The URL of the repository where the source code of your app is hosted.
    Right now, this is only used for automatically checking for updates.
    It only works with GitHub repositories which use the "Release" feature.
12. (Optional) The URL of the homepage of your app.
    This is where users can find more information about your app.
13. (Optional) The freeshard version your app needs.
    Read more in the section on [the minimum freeshard version](#minimum-freeshard-version).
14. (Optional) Registers your app with the shard's own identity provider.
    Read more in the section on [OIDC](#oidc).

## Minimum Freeshard Version

Some template features and platform behavior only exist from a certain freeshard version on,
for example the [`secret()` helper](docker_compose_template.md#secrets), which needs 0.41.3.
If your app depends on such a feature, declare it with `minimum_freeshard_version`:

```json
"minimum_freeshard_version": ">=0.41.3"
```

The value is a [PEP 440 version specifier](https://packaging.python.org/en/latest/specifications/version-specifiers/){target=blank},
so it needs an operator: write `">=0.41.3"`, not `"0.41.3"`.
A value that is not a valid specifier makes the `app_meta.json` invalid, and the app cannot be installed.
If you do not specify this, your app is available on all freeshard versions.

The shard compares the requirement against the freeshard version it is running.
An installed app on a shard that does not satisfy the requirement is not started.
Instead of the app, the owner sees a "Shard too old" page naming the required version.
As soon as the shard is updated to a matching version, the app starts normally.

Note that this check only exists from freeshard 0.41.3 on.
Older shards do not know the field and ignore it.

!!! warning "Upcoming Feature"
    Hiding apps in the app store is not yet implemented.
    Once it is, the app store will not show an app to owners whose shard does not satisfy its requirement,
    so they cannot install it in the first place.
    Until then, the app store shows every app on every shard.

## OIDC

If your app can sign users in through an external OIDC/OAuth2 provider, you can register it
with the shard's own identity provider instead of asking the owner to create and manage a
separate account. Declare an `oidc` section to get one:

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
    non-OIDC login. Read more in the section on [the minimum freeshard version](#minimum-freeshard-version).

The shard registers (or refreshes) your app's client every time its `docker-compose.yml.template`
is rendered, which happens at install, reinstall, and every startup. This means redirect URIs
heal automatically after something like a domain change, with no extra step on your side.
Client credentials stay the same across all of these renders; uninstalling the app removes the
client.

| field | required | description |
|---|---|---|
| `redirect_uris` | yes | The callback URLs your app's client may redirect to after login. May reference `{{ portal.domain }}`, since the shard's domain is only known at install time. |
| `public_client` | no | Set to `true` for a client that cannot keep a secret, such as a mobile app using PKCE. Default `false`. No `client_secret` is issued when `true`. |
| `scope` | no | Space-separated OIDC scopes to request. Default `"openid profile email"`. |
| `backchannel_logout_uri` | no | An [OIDC Back-Channel Logout 1.0](https://openid.net/specs/openid-connect-backchannel-1_0.html) endpoint. Omit it if your app has no way to receive one — it can then only be signed out from its own UI, not when the owner unpairs the device that is signed in. |

Once registered, the client's credentials and the shard's issuer URL reach your
`docker-compose.yml.template` as the [OIDC variables](docker_compose_template.md#oidc-variables) —
but only while the `oidc` section above is declared and the shard's identity provider is enabled.
Otherwise they render as empty strings, so design your template, and your app's login, to tolerate
that rather than assuming they are always set.

Signing in through the shard's own provider establishes identity, not access.
[Access control](routing_and_ac.md) still decides who can reach your app at all. Keeping the
default path `private` and layering OIDC login on top, rather than switching it to `public`, is
the pattern every current app built this way uses, since pairing already keeps unpaired devices
out before OIDC ever runs.

## Schema

To help you write your `app_meta.json` file, we publish a JSON schema that describes the format 
[here](https://storageaccountportab0da.blob.core.windows.net/json-schema/0-30-2/schema_app_meta_1.2.json).
Note that this schema still describes version 1.2, so it does not know the version 1.3 lifecycle fields
or `minimum_freeshard_version`.
Add it to your IDE to get auto-completion and validation.
Here is a guide for [Visual Studio Code](https://code.visualstudio.com/docs/languages/json#_json-schemas-and-settings){target=blank}
and one for [PyCharm](https://www.jetbrains.com/help/pycharm/json.html#ws_json_schema_add_custom){target=blank}.

## Versioning

Since the format of the `app_meta.json` evolves over time,
it is important to include the version of the format in which it is written.
It is contained in the `v` attribute.
The current version is `1.3`.

When new versions are released, we will attempt to make them backwards compatible.
That means that freeshard still can process the previous version
and translate it to the current one.

### Past Updates

#### Version 1.3

* Replaced `idle_time_for_shutdown` in `lifecycle` with `idle_for_pause`, `idle_for_stop` and `skip_pause`.
  See [The App Lifecycle](lifecycle.md#configuration).
  When freeshard translates an older file, `idle_time_for_shutdown` becomes `idle_for_pause`.
* Shards older than freeshard 0.40.0 cannot read version 1.3 files.

#### Version 1.2

* Added the `homepage` and `upstream_repo` fields.

#### Version 1.1

* Added the `pretty_name` field.
