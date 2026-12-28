# Helix — binary releases

This repository distributes compiled Helix binaries. Helix's source code is proprietary and is
**not** published here or in any release. Helix is developed and licensed by **合同会社ニュー・ワールド・イングリッシュ (New World English GK)**.

## Download

Open **Releases** and choose the latest `server-v*` release:

| Asset | What it is |
| --- | --- |
| `helix_linux_x86_64` | Helix server executable for Linux x86_64 (bundled Erlang runtime; no Elixir installation needed) |
| `sha256sums.txt` | SHA-256 checksums for the download |
| `sbom.json` | Software bill of materials for third-party components |

Verify after downloading:

```bash
sha256sum -c sha256sums.txt
chmod +x helix_linux_x86_64
```

## Requirements

- Linux x86_64, PostgreSQL 14+ (not bundled)
- Environment variables: `DATABASE_URL`, `SECRET_KEY_BASE`, `TOKEN_SIGNING_SECRET`,
  `ENCRYPTION_MASTER_KEY`, `PHX_HOST`, `PORT` (see your licence/onboarding pack)
- A TLS-terminating reverse proxy in front of the server port

First start:

```bash
export DATABASE_URL='ecto://user:password@db-host:5432/helix'
export SECRET_KEY_BASE="$(openssl rand -base64 48)"
export ENCRYPTION_MASTER_KEY="$(openssl rand -hex 32)"
export TOKEN_SIGNING_SECRET="$(openssl rand -hex 32)"
export PHX_HOST='rmm.example.com'
export PORT=4000
export HELIX_AUTO_MIGRATE=1
export LOG_FILE=/var/log/helix/helix.log
./helix_linux_x86_64
```

`HELIX_AUTO_MIGRATE=1` applies database migrations on boot. The process unpacks its runtime under
`$HOME/.burrito`; run it with a writable `HOME`. Health endpoint: `GET /api/health`.

The Helix agent installers are distributed separately by the Helix server (Deployment page) or by
your distributor.

## Licence

Use of these binaries is governed by the Helix End User Licence Agreement in
[`LICENSE.md`](LICENSE.md). By downloading, installing or using the binaries you accept that
agreement. Third-party components and their licences are listed in `sbom.json`.

Licensing and support enquiries: **helixrmm@gmail.com**.
