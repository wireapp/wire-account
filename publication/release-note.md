# account-pages 2.11.4

A patch release: third-party libraries are updated, and the compatibility file no longer lists nginx-ingress-services as a required component. No configuration change since 2.11.3.

- cross-spawn moves from 7.0.5 to 7.1.2.
- The ingress of the account host can be provided by any component, so the compatibility file does not name one any more.

---

## Details

### Changes

- Dependency update: [#6608](https://github.com/wireapp/wire-account/pull/6608), [`6482fa0b`](https://github.com/wireapp/wire-account/commit/6482fa0b)
- The compatibility file drops its `nginx-ingress-services` entry: [#6615](https://github.com/wireapp/wire-account/pull/6615)

### Configuration

None.

### Migrations

None.
