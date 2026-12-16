# account-pages 2.12.0

Meeting links get their own landing page. Nothing to do before upgrading.

- Opening a meeting link now lands on a page that checks the link, then offers to join in the Wire app or in the browser. Someone without an account is told they can join as a temporary guest. On a phone, the page asks them to switch to a desktop.
- An expired or unknown link says so plainly, and a check that fails on a network error can be retried from the page.
- Meeting links need a backend that offers API version 19. On an older backend the page says that meeting links are unavailable; password reset, account deletion and the other pages behave as before.

---

## Details

### Features

- Meeting join landing page at `/meeting-join`: [#6531](https://github.com/wireapp/wire-account/pull/6531), [`3d7e93b`](https://github.com/wireapp/wire-account/commit/3d7e93b14e1068c1d1046d7f248f2006970e3c7a), [`dd40374`](https://github.com/wireapp/wire-account/commit/dd403742dd6dfa6b583b86054b9ff6823a5add4c), [`1740cc0`](https://github.com/wireapp/wire-account/commit/1740cc0cfbceadf1fecf6c513b9301c197dae193), [`c9fdcfa`](https://github.com/wireapp/wire-account/commit/c9fdcfade8c3a9ddc2c085eafd66b9606b55703e), WPB-28393

### Compatibility

- The client accepts backend API versions 1 to 19 (it stopped at 12); `publication/compatibility.yaml` lists the same range: [#6531](https://github.com/wireapp/wire-account/pull/6531), [`dd40374`](https://github.com/wireapp/wire-account/commit/dd403742dd6dfa6b583b86054b9ff6823a5add4c)

### Configuration

None.

### Migrations

None.
