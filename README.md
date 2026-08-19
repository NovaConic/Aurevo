# Aurevo

> A self-hostable personal-finance application, built as an independent AGPLv3 fork of [Maybe](https://github.com/maybe-finance/maybe).

> [!WARNING]
> **Early project stage.** Aurevo is beginning its independent rebrand and maintenance work. Do not use it in production until a release is published and deployment documentation is validated.

## Origin, license, and attribution

Aurevo is based on Maybe, originally developed by Maybe Finance, Inc., at upstream revision [`77b54698`](https://github.com/maybe-finance/maybe/commit/77b54698). It is a modified work distributed under the **GNU Affero General Public License v3.0 only (AGPL-3.0-only)**.

- The complete license is in [`LICENSE`](./LICENSE).
- Attribution, trademark, modification, and source-availability notices are in [`NOTICE`](./NOTICE).
- The corresponding source code for Aurevo is available at: https://github.com/NovaConic/Aurevo
- If you operate a modified Aurevo instance for users over a network, AGPLv3 section 13 requires offering those users the corresponding source code of the version you run.

**Trademark disclaimer:** “Maybe” is a trademark of Maybe Finance, Inc. Aurevo is not affiliated with, endorsed by, or sponsored by Maybe Finance, Inc. Do not use the Maybe name or logo to identify Aurevo or derivative deployments.

## Project status

The initial foundation preserves upstream history and licensing while replacing public Aurevo identity assets and legal notices. Technical identifiers inherited from the upstream codebase may remain during the staged rebrand; they do not indicate affiliation with Maybe Finance.

## Development

Aurevo currently retains the upstream Rails development workflow.

### Requirements

- Ruby version in [`.ruby-version`](./.ruby-version)
- PostgreSQL (latest stable recommended)
- Redis

```sh
cp .env.local.example .env.local
bin/setup
bin/dev
```

For self-hosting, start from [`docs/hosting/docker.md`](./docs/hosting/docker.md). The upstream deployment guide is being reviewed for Aurevo-specific image names, configuration, and release instructions before it is recommended for production.

## Contributing

See [`CONTRIBUTING.md`](./CONTRIBUTING.md). By contributing, you agree that your contribution is licensed under AGPL-3.0-only.

## Security and financial-data caution

Aurevo processes sensitive financial information. Before any deployment, use strong secrets, TLS, backups, restricted database access, and a review of third-party service credentials. This project does not provide financial advice.
