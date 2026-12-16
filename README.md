# Google IAP authorization plugin for GoCD

This [GoCD authorization plugin](https://plugin-api.gocd.org/current/authorization/) signs users in to a GoCD server that runs behind [Google Cloud Identity-Aware Proxy (IAP)](https://cloud.google.com/iap/docs/concepts-overview). It reads the `X-Goog-IAP-JWT-Assertion` header that IAP adds to each request, verifies the signed JWT, and signs the user in with the email address in the token. The plugin id is `net.getsentry.gocd.google-iap-authorization`.

## Install the plugin

The plugin needs GoCD 20.9.0 or later. Download `google-iap-authorization-plugin-VERSION.jar` from a [release](https://github.com/getsentry/gocd-google-iap-authorization-plugin/releases), copy it to `${GO_SERVER_DIR}/plugins/external` on the GoCD server, and restart the server.

## Configure the plugin

1. In GoCD, go to **Admin** > **Security** > **Authorization Configuration** and click **Add**.
1. Select **Google IAP authorization** as the plugin.
1. In **GCP Project Number** (the `Audience` property), enter the audience that IAP puts in the `aud` claim of its JWT for the GoCD backend. See [Securing your app with signed headers](https://cloud.google.com/iap/docs/signed-headers-howto). The plugin rejects a token with any other audience.
1. Save the configuration.

## Build the plugin

Install [mise](https://mise.jdx.dev/), then run these commands from the repository root:

- `mise run setup`: install the JDK and Gradle pinned in `mise.toml`.
- `mise run test`: run the unit tests.
- `mise run build`: run the tests and build the jar in `build/libs/`.

The Release workflow builds the jar for a version and attaches it to a GitHub release.
