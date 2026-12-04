| variable             | description                                                                                                  | example                                      |
|----------------------|----------------------------------------------------------------------------------------------------------------|-----------------------------------------------|
| `oidc.client_id`     | Your app's OIDC client ID, registered with the shard's own identity provider                                   | `my-app-3xK9pQ7h`                            |
| `oidc.client_secret` | Your app's OIDC client secret. Empty if `public_client` is `true` in `app_meta.json`                           | `aB3fK...` (43 chars)                        |
| `oidc.issuer`        | The shard's OIDC issuer URL. Its discovery document is at `<issuer>/.well-known/openid-configuration`          | `https://8271dd.<domain>/core/public/oidc`   |
