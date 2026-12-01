# account-pages 2.11.4

A patch release: third-party libraries are updated, and the compatibility file no longer lists nginx-ingress-services as a required component. No configuration change since 2.11.3.

- react-router moves from 7.18.2 to 7.18.5, webpack-dev-middleware from 7.4.5 to 7.4.6 and cross-spawn from 7.0.5 to 7.1.2.
- The ingress of the account host can be provided by any component, so the compatibility file does not name one any more.

---

## Details

### Changes

- Dependency updates: [#6607](https://github.com/wireapp/wire-account/pull/6607), [#6609](https://github.com/wireapp/wire-account/pull/6609), [#6608](https://github.com/wireapp/wire-account/pull/6608)
- The compatibility file drops its `nginx-ingress-services` entry: [#6615](https://github.com/wireapp/wire-account/pull/6615)

### Configuration

None.

### Migrations

None.
