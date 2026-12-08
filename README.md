# Baserow for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Baserow](https://github.com/baserow/baserow) — an open-source
no-code database platform: build databases, tables and views,
collaborate with your team and automate workflows from the web UI —
for TerraMaster NAS devices running TOS 7.0+.

Single container. Packaged from the official Baserow Docker image on
Docker Hub, `baserow/baserow:3.0.0` (all-in-one: embedded PostgreSQL
15 + Redis, Django backend, Celery workers, Nuxt web frontend and
Caddy in one container).

## License

Baserow is **MIT licensed for the open source edition** (see
`upstream-LICENSE.txt`, the project's own LICENSE file at the v3.0.0
tag). The same file states that the `premium/` and `enterprise/`
directories are under separate subscription-gated licenses, and that
**premium and enterprise features need a Baserow subscription for
production use**. The shipped image does contain that
premium/enterprise code, so premium features must not be presented
as free. The open source edition itself runs without a license key.

## First run

Baserow has **no default password and no pre-created account**. On
first run, sign up in the web UI to create your administrator
account — the first account created becomes the instance admin. Until
the admin switches off new sign-ups (Admin → Settings), anyone who
can reach the port can create an account, so keep the app on the
local network and switch sign-ups off right after creating your
account. All data (embedded PostgreSQL data, media, backups,
plugins) is stored in the TOS data folder — back it up with the rest
of the NAS data.

Only the Web UI port is published; the bundled inbound-mail receiver
(25/tcp) stays container-internal. First boot runs database
migrations and can take a few minutes.

## Package contents

The submitted package (`baserow-fe2131art.tar.gz`, attached to
this repository's Releases) follows the TOS 7 Application
Development Guide, Chapter 9 (Docker Development) and contains
exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `baserow-fe2131art.lang` | Multilingual listing text (26 languages) |
| `baserow-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`baserow/baserow:3.0.0` (multi-architecture:
`linux/amd64` + `linux/arm64`), pinned to a fixed version tag.
Only the Web UI port is published (18119 → 80). The image ships
its own healthcheck, a probe of the backend's `/api/_health/`
endpoint, which the compose repeats.

## Rebuilding

`build_packages.py` rebuilds the submitted package deterministically
from `src/baserow/` — rebuilding the same sources reproduces the
same sha256 for both archives:

```sh
python3 build_packages.py
```

Submitted digests:

- x86_64: `f27ab1b9a802aa555877b127794e51fe3e22b8af626b49ff637794a9427f0f9e`
- aarch64: `05f6595398f416c440dd392f3d7c3039b1b4014e62bd18fd53ed6a8978599a82`
