# account-pages

The Wire account pages: email verification, password reset, account deletion, invitations, conversation and meeting join links. The chart runs the `quay.io/wire/account` image; the Service and the ingress come from the ingress chart of the deployment.

Required values:

- `config.externalUrls.backendRest`: the host of the backend REST API, without `https://`.
- `config.externalUrls.appHost`: the host these pages are served on, without `https://`.

Every other setting is an environment variable in `envVars`: see [`values.yaml`](values.yaml) and the full list with defaults in [`server/.env.defaults`](https://github.com/wireapp/wire-account/blob/dev/server/.env.defaults).
