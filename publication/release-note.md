# account-pages 2.11.3

One bug fix, a round of dependency updates that closes known vulnerabilities, and the first release cut with the new release pipeline. The image no longer carries Wire cloud configuration defaults.

**Before upgrading**, check that your values set `URL_WEBAPP_BASE`, `URL_TEAMS_BASE` and `URL_WEBSITE_BASE` in `envVars`. The image used to fall back to Wire cloud addresses for them; they are now empty by default, and the links to the web application, to team settings and to the website are broken until they are set. See [Configuration](#configuration).

- The Delete account button no longer looks disabled while it is active: it now uses the red cancel style.
- Third-party libraries are updated in the web app and in the server, including express, body-parser and handlebars, to close known vulnerabilities.
- The configuration defaults live in this repository, in `server/.env.defaults`, and are the same in every artifact. Nothing is copied from the Wire cloud configuration repositories at build time any more.
- Releases are now prepared from the files in `publication/`, built once, published after an approval and declared to the release managers.
- The chart states Kubernetes 1.24 as its minimum version.

---

## Details

### Fixes

- The Delete account button looked disabled while it was active: [#6510](https://github.com/wireapp/wire-account/pull/6510), [`8305fc43`](https://github.com/wireapp/wire-account/commit/8305fc43), [WPB-23643](https://wearezeta.atlassian.net/browse/WPB-23643)

### Security

Dependency updates for known vulnerabilities in third-party packages. The history names no advisory id.

- Critical, high and medium alerts, mostly transitive: [#6591](https://github.com/wireapp/wire-account/pull/6591), [#6592](https://github.com/wireapp/wire-account/pull/6592)
- `socks` and `@babel/core` in the lockfile: [#6595](https://github.com/wireapp/wire-account/pull/6595)
- `simple-git` 4.1.0 and `jsdoc`: [#6596](https://github.com/wireapp/wire-account/pull/6596)

### Changes

- Configuration defaults: [`server/.env.defaults`](https://github.com/wireapp/wire-account/blob/dev/server/.env.defaults) is now a file of this repository, shipped as is in the image and in the deployment bundle. The values that depend on the environment are empty in it. The server no longer starts in production without `APP_BASE` and `BACKEND_REST`.
- Content-Security-Policy: `connect-src` no longer allows `https://*.wire.com` and `https://*.zinfra.io` on its own. It holds the origin of the pages, `BACKEND_REST` and `CSP_EXTRA_CONNECT_SRC`.
- The server's process manager `pm2`, used by `start:prod`, moves from 6 to 7, and express from 4.21 to 4.22: [#6591](https://github.com/wireapp/wire-account/pull/6591)
- The chart is now `apiVersion: v2` and sets `kubeVersion` to `>=1.24.0-0`; its version is set at release time: [`2a2068c5`](https://github.com/wireapp/wire-account/commit/2a2068c5)
- New release pipeline: prepare, approve, publish. The old test environment deployment is removed: [#6582](https://github.com/wireapp/wire-account/pull/6582), [#6581](https://github.com/wireapp/wire-account/pull/6581), [#6599](https://github.com/wireapp/wire-account/pull/6599)
- Dependabot waits 7 days before proposing a release and groups major updates: [#6585](https://github.com/wireapp/wire-account/pull/6585)

### Configuration

The defaults below changed. A deployment that already sets these keys is not affected.

| Key | Default | What to do |
| --- | --- | --- |
| `APP_BASE`, `BACKEND_REST` | none, required | Nothing with the Helm chart, which sets both from `config.externalUrls`. Any other deployment has to set them: the server refuses to start in production without them. |
| `URL_WEBAPP_BASE` | empty | Set it to the URL of your web application. The links that open a conversation in the browser or go back to the login page are built from it. |
| `URL_TEAMS_BASE` | empty | Set it to the URL of your team settings. |
| `URL_WEBSITE_BASE` | empty | Set it to the URL of your website. The home page of the account pages redirects there; when it is empty the page stays in place. |
| `URL_IMPRINT` | empty | Optional. Set it to show a link to your imprint in the footer. |
| `IS_SELF_HOSTED` | `true` | Nothing for a self-hosted installation. |
| `CSP_EXTRA_CONNECT_SRC`, `CSP_EXTRA_IMG_SRC`, `CSP_EXTRA_SCRIPT_SRC` | empty | Keep the values of your installation. The Wire cloud sources that some images allowed by default are gone. |

With the Helm chart:

```yaml
envVars:
  URL_WEBAPP_BASE: 'https://webapp.wire.example'
  URL_TEAMS_BASE: 'https://teams.wire.example'
  URL_WEBSITE_BASE: 'https://www.wire.example'
```

### Migrations

None.
