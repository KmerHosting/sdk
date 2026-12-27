<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-inline-white.png">
  <img src=".github/assets/logo-inline-blue.png" alt="KmerHosting" height="56">
</picture>

# KmerHosting SDKs

**The official clients of the KmerHosting API, in five languages.**

[![Catalog CI](https://github.com/KmerHosting/sdk/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/KmerHosting/sdk/actions/workflows/ci.yml)
[![Smoke](https://github.com/KmerHosting/sdk/actions/workflows/smoke.yml/badge.svg?branch=main)](https://github.com/KmerHosting/sdk/actions/workflows/smoke.yml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1-6ba539.svg?logo=openapiinitiative&logoColor=white)](openapi/openapi.json)

[API reference](https://api.kmerhosting.com/docs) · [OpenAPI](openapi/openapi.json)

</div>

---

The SDKs manage the KmerHosting services you already have: domains, DNS, email, hosting, VPS,
billing and support. Some actions stay in the Dashboard on purpose: account security, free plans,
refund requests, payouts, referrals and partner agreements. Each SDK is maintained and released from
its own repository.

## Languages

| Language | Repository | Install |
| --- | --- | --- |
| TypeScript | [KmerHosting/typescript-sdk](https://github.com/KmerHosting/typescript-sdk) | `npm install @kmerhosting/sdk` |
| Python | [KmerHosting/python-sdk](https://github.com/KmerHosting/python-sdk) | `pip install kmerhosting-sdk` |
| PHP | [KmerHosting/php-sdk](https://github.com/KmerHosting/php-sdk) | `composer require kmerhosting/sdk` |
| Java | [KmerHosting/java-sdk](https://github.com/KmerHosting/java-sdk) | `com.kmerhosting:kmerhosting-sdk` |
| Rust | [KmerHosting/rust-sdk](https://github.com/KmerHosting/rust-sdk) | `kmerhosting = { git = "https://github.com/KmerHosting/rust-sdk" }` |

The [CLI](https://github.com/KmerHosting/cli) and the [MCP server](https://github.com/KmerHosting/mcp)
reach the same API from a terminal and from AI assistants.

## Use

- **Typed methods** for the common tasks, and **`call(name, …)`** for any operation by its name, such
  as `billing.orders.list`. The full list of operations, with their fields and scopes, is in the
  [API reference](https://api.kmerhosting.com/docs).
- **Keys:** every client reads `KMERHOSTING_API_KEY` from the server environment. Keep API keys in
  trusted server-side code, out of browser code, mobile apps, repositories and logs.
- **Purchases:** anything paid from the account credit needs the `orders:write` scope, used only from
  the key's allowed IPv4 addresses.
- **Pending orders and recharges:** list pending orders with their payment link and pay one from the
  credit; list credit recharges, retry a failed one (`retryOf`) or mark it abandoned.
- **Safe retries:** changes carry an `Idempotency-Key`; `429`, `502`, `503` and `504` are retried with
  backoff.
- **Limits:** an account on a free plan gets `403 free_plan_dashboard_only`, and free hosting or a
  Free VPS can be read but not changed through the API. Some operations are capped per account and
  answer `429 operation_quota_exceeded` once the cap is reached: try again later, not in a loop.

## API contract

[`openapi/openapi.json`](openapi/openapi.json) is the canonical copy for the language SDKs and must
match what <https://api.kmerhosting.com/openapi.json> serves. It describes 231 operations. Each SDK
generates its operation table from its copy with `scripts/sync-operations.py`.

```bash
scripts/check-spec-drift.sh                   # fail (exit 1) if the live API differs from this repo's copy
scripts/sync-spec.sh --from-live              # pull the live spec, copy it to the sibling clones, regenerate their tables
scripts/sync-spec.sh --check                  # report sibling clones that are out of date
scripts/sync-spec.sh --repos-dir ~/src        # clones live somewhere other than next to this repo
```

- **Tools:** both scripts need only `curl` and `python3`, on a laptop as well as in CI.
- **Drift check:** the `Spec drift` workflow runs daily and on demand. It is not a pull-request gate,
  because a spec change legitimately comes before the API deploy; a failure straight after an API
  change is expected until the API is deployed. Without GitHub Actions minutes, run it locally before
  each release.
- **After a sync:** commit and open a pull request in each target repository (`typescript-sdk`,
  `python-sdk`, `php-sdk`, `java-sdk`, `docs`). The Rust SDK, CLI and MCP server read the live
  document with their own `scripts/sync-operations.py`.

## Support

Report SDK issues in the repository of the language SDK you use.

## License

[Apache License 2.0](LICENSE). KmerHosting trademarks are not granted by the license.
